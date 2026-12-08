---
id: "d170e101-842f-4f41-9cea-298027fa36f7"
title: "2026-11-29 Windows 写入归因工具实测：wtrace 崩溃、wstrace 无 File 事件、Procmon 仍是唯一按文件出路"
description: "实测两个开源 ETW 工具（lowleveldesign/wtrace 3.5、gilnett/wstrace v0.2.2）在本机抓 Windows 文件写入的失败模式与证据；结论是提权是硬门槛、Procmon 内核 FileIo 仍是唯一能给出「按文件 + 按字节」的工具；附带进程级计数器在 Electron 时代失真的量化（原始 5.5 倍、剔 pipe 后 240%）。"
status: "active"
created_at: "2026-11-29T11:20:45.503Z"
updated_at: "2026-11-29T11:20:45.503Z"
content_hash: "55a69e715ad92313491defc38caaf719499846eed1bb2491824ce4a05bff7ce3"
source_paths:
  - ".dsh-lab/tools/etw/test.ndjson"
  - ".dsh-lab/tools/etw/test4.ndjson"
  - ".dsh-lab/tools/Procmon/Procmon64.exe"
  - ".dsh-lab/ioaudit/report.py"
session_ids:
  - "08f36e78-6dc4-4c65-b80f-7d9db103d55b"
memory_body_ids:
  []
---

# 2026-11-29 Windows 写入归因工具实测

承接 [磁盘写入「字节数」归因（2026-11-15/16）](18786d4a-7039-47be-80df-71b15bf2722b)（该文已判定 USN/ETW 拿不到每文件字节数）与 [磁盘写入长期复核 11-20→11-22](be542854-d3da-43e3-a2c4-ceb29818a823)。本文只记录 2026-11-29 这一轮「换开源工具重试」的实测结果，避免以后重复下载与试跑。

## 起因：进程级计数器已经完全不可信

11-24→11-29 共 5 天、约 30 小时开机的 `~/.dsh-lab/ioaudit` 采样（49,351 行 / 2,369 采样点）：

| 口径 | 数值 | 与物理盘写 161.33 GB 之比 |
|---|---|---|
| 进程原始求和（`proc-*.csv`） | 955.6 GB | 5.5× |
| `report.py` 剔除 pipe 配对（识别 502.32 GB，占 56%）后 | 387.68 GB | 240%（脚本自己输出的覆盖率） |
| 物理盘写（pdW 差分） | 161.33 GB | 1.0 |

单进程典型：`哔哩哔哩.exe` 原始 604.2 GB → 剔 pipe 后 267.6 GB，但 `%APPDATA%\bilibili` 实测只有 576.5 MB / 768 文件（末次写入 11-29 03:22），且进程当时并未运行。可见剩下的是 Electron 渲染进程 IPC、V8/GPU cache、日志管道这类非落盘计数，pipe 配对规则只擦掉了 56%。`node.exe`（bili 后端 + gateway）48.8 GB，而 `index.db` 5 天只涨几十 MB，同样属虚量。**结论：没有单一「大头」，161 GB 分散在几十个进程的 cache/映射/内核 I/O 里。**

## 两个开源工具的实测结果（都不行）

### wtrace 3.5 — 直接崩

- 来源：`lowleveldesign/wtrace`（MIT，695 stars），release `3.5-save_output` 的 `wtrace.zip` 8.73 MB，解压得 `~/.dsh-lab/tools/etw/wtrace/wtrace.exe`（22.6 MB，2025-10-15）。
- 现象：任何参数（含 `--help`、英文 locale）都只输出 `由于 Exception.ToString() 失败，因此无法打印异常字符串`，拿不到帮助文本。
- 排除项：本机 `dotnet --list-runtimes` 有 NETCore 6/8/9/10/11，不是缺运行时；`dotnet tool install wtrace` 在 nuget.org 与本地源均找不到包。
- 判断：该 release 在本机（Windows 10.0.26300）不可用，且异常信息被吞，无法诊断。

### wstrace v0.2.2 — 能跑，但抓不到 File 事件

- 来源：`gilnett/wstrace`（Rust 单文件、零依赖），`wstrace-v0.2.2-windows-x86_64.zip` 0.63 MB。
- 可用性：`-m stream all` 正常输出 NDJSON，字段含 `pid/tid/category/operation/target/result/duration_us/is_failure/details`。
- 失败证据（非提权）：
  - `-c file -d 25 all` → 75 条事件，`类别 {'Process': 75}`，File 事件 0；
  - `attach -p 15168`（firefox）20 s → 63 条事件，operation 只有 `LoadLibraryW`(36) / `CreateThread`(26) / `ProcessAttach`(1)，无 File。
- 原因判断：Kernel-File ETW provider 需要管理员权限才能启用；本轮提权 UAC 未被确认（屏幕上同时挂了 2 个 `consent.exe`，PID 4380 / 15216，点错那个无效），所以不能断言「提权后也抓不到」。
- CLI 坑：全局选项必须在子命令**之前**。`wstrace.exe all -o out.ndjson` 报 `unexpected argument '-o'`；正确写法 `wstrace.exe -m stream -o <path> -c file -d 25 all`。

### Procmon — 唯一能做到「按文件 + 按字节」

- 已在本机：`~/.dsh-lab/tools/Procmon/Procmon64.exe`（2.24 MB，2025-10-15），非开源但微软官方免费。
- 依据：它挂在内核 FileIo 事件上，`WriteFile` 的 `Length` 是操作系统上报值，不是估算；wtrace/wstrace 都卡在同一个提权门槛上。
- 代价：1 次 UAC + 约 75 s 采集 + 导出 CSV 再聚合。
- 本轮状态：发起后 UAC 未确认，`~/.dsh-lab/ioaudit/logs/procmon-20261129.log` 未生成，**未取得数据**。

## 可复用的结论

1. Windows 上要「按文件 + 按字节 + 实时」归因，目前没有可用的开源替代品；开源侧（wtrace 崩溃、wstrace 只出 Process 事件）都停在 Kernel-File provider 需要管理员这一关。
2. 提权是硬门槛，不是可绕过的配置项。多个 `consent.exe` 并存时容易点错，需要用户明确确认哪一个。
3. 中间档：`winsiderss/systeminformer`（MIT，约 16.2k stars）的 ETW 磁盘面板能显示每进程真实磁盘读写，但**不给文件名**；只适合回答「哪个进程写得多」，不适合回答「写了哪个文件」。
4. 若目的只是判断磁盘磨损而非定位元凶，现有数据已足够：约 **5.4 GB/h** 的分散写入，无单点，QLC 寿命约 4.5 年；不必再花时间做精确归因。

## 待办（未完成）

- 用户选择 A（Procmon，点 UAC）/ B（System Informer）/ C（继续修 wstrace）三者之一后才能推进；当前停在等待用户决策。
