---
id: "96f54f75-ad5e-41cf-8f8e-fdd23ac7d168"
title: "jsonWriter=off 生效验证与写手归因：-86% 实测、采样器 perf 实例坑、NVIDIA/火绒更新风暴（2026-11-11）"
description: "2026-11-11 17:2x 对 A 档治理（storage.jsonWriter=\"off\"）的生效验证：信封 mtime 冻结 14.5h + index.db/WAL 仍在长 = 硬判据；dsh-bili-io 采样器在计划任务上下文取不到 perf 实例导致 5 小时全 0，改用 Win32_Process.WriteTransferCount（ratio 0.999）；按进程归因发现 NVDisplay 12.2 GB / 火绒 8.3 GB 实为 12:00 前后更新风暴，修正后真实降幅 -86% 而非 -29%。承接 doc b9833dee。"
status: "active"
created_at: "2026-11-11T09:35:54.776Z"
updated_at: "2026-11-11T09:35:54.776Z"
content_hash: "81a113ac0d333ae4c59b9799e752742721fab64b4b4bfe120391fca30d149d48"
source_paths:
  - ".config/billion-context/billion-context.json"
  - ".local/share/billion-context/sessions/index.db"
  - ".dsh-lab/logs/bili-io.csv"
session_ids:
  - "ddd8387b-3f5a-4c2a-bc95-e00f3c12d0ae"
memory_body_ids:
  []
---

# jsonWriter=off 生效验证与写手归因（2026-11-11）

承接 [billion-context 写入放大治理落地](doc:b9833dee-0d64-4002-9441-e4f6948b8a06)（A 档 = `storage.jsonWriter="off"`）与
[billion-context 存储层磁盘写入定位](doc:c45d4b84-c226-4f7e-9e7b-9107354671c6)（原始 55 GB/天 归因）。
本文只记录**改后验证**、**采样器 bug 与修法**、**写手归因**三件事。

## 1. 生效的硬判据（与速率无关，最可靠）

11:56 是 Windows 整机重启（`pdW` 计数器归零即为证），bili 带着新配置首次启动。17:13 时：

```
信封（JSON 全量原子写）总数: 726，最新 mtime: 2026-11-11 02:49  ← 冻结 14.5 小时
index.db  重启时 1,065,709,568  →  17:13  1,090,584,576      ← 长 25 MB
index.db-wal mtime: 17:13                                     ← 持续在写
```

**信封零写入 + index.db 与 WAL 仍在增长 ⇒ `jsonWriter: off` 确实生效。** 这条判据不依赖任何速率采样，
是判断「A 档是否上线」的首选方法；速率对比只用来量化收益。

## 2. 采样器 bug：计划任务里 perf 实例不可见

现象：`dsh-bili-io` 计划任务从 11:56 重启后，`dshW_MB` 连续 5 小时全部为 **0**，但**手动执行同一脚本有值**。

根因：在非交互 spawn 的计划任务上下文里，`Get-CimInstance Win32_PerfRawData_PerfProc_Process` 取不到
`DeepSeek Harness*` 这些实例。排除权限因素：任务 `UserId=27063 / LogonType=Interactive / RunLevel=Limited`、
`LastTaskResult=0`、`NumberOfMissedRuns=0`。

修法：改用 `Win32_Process.WriteTransferCount`，按 `ProcessId` 聚合，不依赖 perf 实例名。
同源性实测 **ratio 0.999**（Win32_Process 5,460 MB vs PerfRawData 5,464 MB），可放心替换。
17:18:59 之后曲线恢复。

> 教训：Windows 上「手动跑有数、计划任务跑没数」优先怀疑 perf 计数器实例可见性，而不是权限或脚本逻辑。

## 3. 按进程归因（本次开机 11:56 起 5.4 h，`WriteTransferCount`）

| 进程 | 累计写 | 占比 | 折算 |
|---|---|---|---|
| `NVDisplay.Container.exe` (pid 4272) | 12,224 MB | 33% | 2.26 GB/h |
| `HipsDaemon.exe`（火绒, pid 16592） | 8,275 MB | 22% | 1.54 GB/h（另读 32 GB） |
| `DeepSeek Harness.exe` (pid 4976) | 7,942 MB | 21% | 1.47 GB/h |
| `node.exe` = bili (pid 19532) | 811 MB | 2% | 0.15 GB/h |
| 进程合计 | 36,982 MB | — | 全盘 `pdW` 61,774 MB |

进程合计只占全盘 60%，剩余约 40% 是内核 I/O 无进程认领（与更早 Procmon 里 `System 74.9%` 的方向一致）。
bili 那 811 MB 是 17:10 重启后 11 分钟的量（旧 PID 11536 已退出、计数器归零），≈1.23 MB/s，
主体是 index.db 页重写 + WAL 循环 —— 与上游「剩余部分 98.6% 在 index.db 页级重写」吻合。

## 4. 两个「新大头」其实是更新风暴，不是持续写手

- **NVIDIA**：12:00 下载了 843 MB 驱动包
  `C:/ProgramData/NVIDIA Corporation/NVIDIA App/UpdateFramework/ota-artifacts/crd/a7c3816…/621.14-notebook-win10-win11-64bit-international-nsd-dch-whql-g.exe`
  （842,936,192 B）。`ota-artifacts` 存量 **8.5 GB**，是历次驱动更新下载缓存；其 hash 与 USN 里写了 7,905 次的
  `download-thread-a7c3816….json` 完全对应，即同一下载任务。10 分钟复测只有 `nvtopps/nct/nvlog.nvlgstg` 3 MB 在动
  ⇒ 12.2 GB 是「下载 843 MB → 解压 → 安装 → 写遥测库 nvtopps.db3 59 MB」的一次性开销，已结束。
- **火绒**：12:16 病毒库更新（`scenter.db` 32 MB、`virdb/ml.db` 19.9 MB、`virdb/crithash.db` 7 MB）。
  120 s 实测 `applog.db` / `applog.db-wal` / `user.db` 均 Δ=0，仅 `user.db-wal` +57,680 B
  ⇒ **0.5 KB/s ≈ 0.0018 GB/h**，也已停。8.3 GB 写 + 32 GB 读是更新 + 白天扫描的累计
  （目录 `C:/ProgramData/Huorong/Sysdiag`）。

## 5. 修正后的降幅：-86%，不是 -29%

原先「改前 4.37 MB/s → 改后 3.09 MB/s（−29%）」是**被污染的对比**：改后窗口里塞进了整场 NVIDIA 驱动更新。

改用同类负载（都是「对话 + 跑命令」，无更新风暴）：

```
改前  02:19:28 → 03:41:13   dshW +44,187 MB / 1.36 h = 9.0 MB/s  （7 个 DSH 进程合计，主体是 bili）
改后  17:10 → 17:21         bili node.exe 811 MB / 11 min = 1.23 MB/s
────────────────────────────────────────────────────────────
                                                       −86%
```

比上游 issue 的「A 一步砍 70–80%」更多，原因是本机信封规模更大（726 个 / 1.3 GB vs 上游 289 个 / 717 MB）。

## 6. 待办与后续判据

- NVIDIA `ota-artifacts` 8.5 GB 可清（清前先 `ls -R` 确认只是驱动包缓存）；同时关掉 NVIDIA App 自动
  检查/下载驱动，这是「开机自动下 843 MB」的根源。
- 火绒实时扫描白名单仍未加（plan 里躺了一周）：`~/.dsh-lab`、`~/.local/share/billion-context`、`~/.dsh/sessions`。
  火绒排除项只能从 UI 加（注册表加密）。
- 干净曲线的判据：`pdW_MB` 每小时增量（改前含采集开销约 15.7 GB/h）、`dshW_MB` 稳定在 1–1.5 MB/s 量级、
  NAND `Data Units Written` 24 h 增量从 55 GB/天 下掉。
