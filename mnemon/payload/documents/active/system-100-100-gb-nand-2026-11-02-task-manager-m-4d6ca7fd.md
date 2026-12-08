---
id: "4d6ca7fd-314e-466b-86da-91d3a72eba5b"
title: "「System 100% 磁盘」与「100 GB/天 NAND 写入」分离定性（2026-11-02 晚）：Task Manager 百分比=响应时间、火绒 minifilter 单次写 7.7→0.5 ms、遥测早已关闭的负结果"
description: "2026-11-02 晚在 io-trace 采集器上线后的定性：用卷级/进程级/延迟三口径把「System 高磁盘」拆成延迟问题而非吞吐问题；退出火绒后 Avg Disk sec/Write 7.7ms→0.5–1.1ms（7–15×）锁定 minifilter；DiagTrack/AllowTelemetry 本就关闭，撤回 CompatTelRunner 归因；含 4 小时数据（83.4 vs 103.9 GB/天）与社区证据、待验证判据。延续 9e29dafc / 863dee8c / 63c87fcc / d3928ecf。"
status: "active"
created_at: "2026-11-02T14:28:14.171Z"
updated_at: "2026-11-02T14:28:14.171Z"
content_hash: "74b2bb51ae6ca607e6bce16796203fcc2d74343555e45e56aaf4fc3c4b74243d"
source_paths:
  - ".dsh-lab/tools/io-trace-tick.ps1"
  - ".dsh-lab/tools/disable-telemetry.ps1"
  - ".dsh-lab/logs/io-trace.csv"
  - ".dsh-lab/logs/disable-telemetry.log"
session_ids:
  - "a66b1bc0-a85f-4c12-ae76-df0d55ddc147"
memory_body_ids:
  []
---

# 「System 100% 磁盘」与「100 GB/天 NAND 写入」分离定性（2026-11-02 晚）

> 承接第四轮排查（文档 `9e29dafc-0a97-46ef-9175-08c236089ff4`）。该轮已建立「覆盖写不留尺寸/mtime 痕迹」盲区判据并上线 io-trace 采集器。本轮在采集器有了 4 小时真实数据后，把用户提出的「任务管理器里 System 总是高磁盘 / 社区难道毫无办法」拆成**两个互相独立的问题**，并对其中一个给出了对照实验级的结论。

## 0. 结论先行

| 症状 | 真正原因 | 证据强度 |
|---|---|---|
| 任务管理器「System 100% 磁盘」，卡顿 | **单次写延迟被第三方 minifilter 抬高**（火绒 HipsDaemon），不是写入量大 | 对照实验：7.7 ms → 0.5–1.1 ms |
| ~104 GB/天 的 NAND 写入 | 多来源叠加（系统/Office 更新、浏览器缓存、手柄驱动、内核无归属写），**不是遥测** | 双口径互证 + 负结果实验 |

**方法论要点：任务管理器的「磁盘 %」是 `% Disk Time`（响应时间/活动时间占比），不是吞吐量。** 几十个小 IO 排队就能把它顶到 100%，而实际字节数可能只有几百 KB～几 MB。用吞吐口径（`Disk Bytes/sec`、卷级累计量）和延迟口径（`Avg. Disk sec/Write`）分开看，是本次能定性的关键。

## 1. io-trace 首日 4 小时：两条独立口径互证

采集器 `C:\Users\27063\.dsh-lab\tools\io-trace-tick.ps1`，计划任务 `dsh-IoTrace`，每 5 分钟一行落 `C:\Users\27063\.dsh-lab\logs\io-trace.csv`（一天 288 行；`nand_TB` 因 smartctl 耗时约 1 s，设计上每小时才填一次，中间行为空是预期不是 bug）。

50 行数据（17:52:49 → 21:53:33）：

| 口径 | 计算 | 折算 |
|---|---|---|
| 卷级累计 `c_MB` 求和（`Win32_PerfRawData_PerfDisk_LogicalDisk` 的 `PERF_COUNTER_BULK_COUNT` 差分） | 1.49 GB / 0.43 h 实际采样时长 | **83.4 GB/天** |
| NAND 真值（25 个 smartctl 采样点） | 25.096 → 25.113 TB，17.0 GB / 3.93 h | **103.9 GB/天** |

**差 24%**，量级恰为 WAF（约 1.07）+ NTFS 元数据。⇒ 卷级采集器可信，日增量从此有实测基线，不必再靠 SMART 差值猜。用户的终身均值约 58 GB/天，当前基线高约 80%。

按小时波动 **6.7 倍**：20 点 885 MB/h（最低）→ 21 点 5,899 MB/h（最高）。峰值窗口：`OfficeClickToRun` 两次约 180 MB（21:03、21:13）、`svchost` 139 MB（21:08）、`CompatTelRunner` 119 MB（19:48）、`chrome` 102 MB（17:52）。

进程出现频次（50 行 × 3 槽位）：`Flydigi Space Station` 53 次（约 35%，手柄驱动持续轮询/写日志）、`msedgewebview2` 42、`DeepSeek Harness` 11、`node` 10、`chrome` 9。

**已知缺陷（沿用上一轮结论）**：进程级 `IO Write Bytes` 会把管道与缓存回写算进去，约 **10× 高估**（如 DeepSeek Harness 记 8.614 MB/s 而整盘仅 0.837 MB/s）。进程名只作「当时谁排第一」的线索，量级一律以 `c_MB` / NAND 真值为准。

## 2. 延迟口径：System 并不是写入发起者

实测同一时刻：

```
\Process(System)\IO Data Bytes/sec          49,899   ≈ 48.7 KB/s
\PhysicalDisk(_Total)\Disk Bytes/sec    2,543,139   ≈ 2.43 MB/s
\PhysicalDisk(_Total)\% Disk Time            17.75 %
\PhysicalDisk(_Total)\Avg. Disk Queue Length  0.18
\PhysicalDisk(_Total)\Avg. Disk sec/Write   0.0039 → 0.0077 s
```

**System 只写 48.7 KB/s，整盘却写 2.43 MB/s，差 50 倍** ⇒ 那 2.4 MB/s 不是 System 发起的；System 只是把别人产生的脏页刷出去的执行者，任务管理器把功劳和骂名都记在它头上。

真正异常的是 **`Avg. Disk sec/Write = 7.7 ms`**，NVMe 正常应 < 1 ms。

## 3. 对照实验：退出火绒 → 写延迟降 7–15 倍

唯一变量控制：退出火绒托盘程序后立即以 5 × 3 s 采样。

| 指标 | 火绒运行时（22:14） | 退出后（22:21） | 变化 |
|---|---|---|---|
| `Avg. Disk sec/Write` | 0.0077 s | 0.0005–0.0011 s | **↓ 7–15×** |
| `Avg. Disk sec/Read` | 0.0039 s | 0.0019–0.0042 s | 略降 |
| `% Disk Time` | 17.75 % | 91.5 / 13.6 / 6.8 / 2.7 / 17.1 | 波动极大 |
| `Disk Bytes/sec` | 2.43 MB/s | 7.68 / 1.29 / 4.82 / 0.36 / 0.75 MB/s | 波动极大 |

**结论：火绒的 minifilter 拦截每一次文件 I/O，每次多花数毫秒；几十个写叠加就把「磁盘利用率」顶到 100%，而实际吞吐只有几 MB。** 这条同时解释了「关服务、关遥测、换驱动全都无效」——那些手段都不在 I/O 路径上。

**重要边界**：退出托盘后 `HipsDaemon`（pid 31144）仍在运行，驱动与后台服务未退。所以 0.5 ms 是「火绒在但不扫描」的状态，不是「完全卸载」；要彻底验证需关掉火绒自我保护后 `sc stop`，但会失去它对新下载文件的实时防护（当天下午的 pvz_scan 正说明仍需防护）。

⇒ **只改善延迟，不减少写入量。** 这是两个独立问题，不能互相代替。

## 4. 负结果：遥测处置大概率无效，撤回一个归因

用户在 22:13 执行 `C:\Users\27063\.dsh-lab\tools\disable-telemetry.ps1`（有 `-Rollback`，日志 `C:\Users\27063\.dsh-lab\logs\disable-telemetry.log`，每次改动前后记录原始状态）。结果：

```
DiagTrack          : Disabled -> Disabled   （本来就是）
AllowTelemetry     : 0 -> 0                 （本来就是）
dmwappushservice   : Manual -> Disabled     （本次唯一实质服务变更）
StartupAppTask / UsbCeip / Proxy : Ready -> Disabled
Consolidator / DiskDiagnosticDataCollector : 本来就是 Disabled
Microsoft Compatibility Appraiser / ProgramDataUpdater : 任务不存在，skip
```

这台机器此前已被优化过一轮（用户自述或装机工具所致，未确认）。本轮实际改动只有 `dmwappushservice` 与三个计划任务。

**必须撤回的归因**：上一轮把 19:48 的 119.6 MB 窗口算给 `CompatTelRunner` 是错的——该窗口 C 盘 3.92 MB/s，排第一的进程只占 0.085 MB/s，**剩余 3.8 MB/s 无任何用户态进程认领**，且 `Microsoft Compatibility Appraiser` 任务根本不存在。这类大块写入属内核侧（Windows Update 解压、应用更新等），符合第 2 节「System 是执行者不是发起者」的画像。

## 5. 社区证据（可复用的判据来源）

1. Microsoft Q&A 中文区「system一直让磁盘100%占用」：用户描述 **1–3 MB/s 写入即 100% 占用**，与本机数字一致；官方答复为 SFC + DISM 修系统文件。
2. 「System 进程疯狂读写磁盘」：用户已试过关 SysMain / Windows Update / Windows Modules Installer / DiagTrack / 家庭组、更新 AHCI 驱动、关磁盘缓存、退全部杀软，**全部无效**——这是「关服务路线」的公开反证。
3. CSDN 问答点破本质：**「实际并非 System 进程本身在读写，而是其承载的内核驱动」**——存储控制器、**杀毒钩子**、第三方过滤驱动、坏块重映射、SysMain、NTFS 日志、BitLocker；传统工具（Process Explorer）只显示 "System" 无堆栈，需配合 Resource Monitor 的 Disk Activity 与 perfmon 队列。
4. 「三个房客打架」比喻：内存管理器修剪工作集、存储过滤驱动（杀软/备份代理）拦截 I/O、Windows Update 后台部署。

⇒ 第 3 条把「杀毒钩子」列在首位，与本轮实验吻合；第 2 条解释了为什么此前的服务层处置注定无效。

## 6. 下一步判据（未完成项）

- **验证遥测改动是否影响日增量**：22 点后小时均值若与 20 点（885 MB/h）持平 ⇒ 遥测不是主因，104 GB/天 是真实基线；若掉到 400 MB/h 以下 ⇒ 改动有效。
- **火绒白名单（推荐路径，替代停驱动）**：把 `C:\Users\27063\.dsh`、`C:\Users\27063\.dsh-lab`、`C:\Users\27063\tmp`、Edge 缓存目录、`D:\50-游戏\MINECRAFT` 加入「文件实时监控 → 排除项」。这些是高频率小写位置，实时扫描收益最低。排除项存放位置需先在 `HKLM\SOFTWARE\Huorong\Sysdiag\...` 精确定位后再动手（未验证）。
- **无归属的内核写入（3.8 MB/s 那一类）**：进程级采集抓不到，需 ETW `wpr -start FileIO -filemode` 十分钟，用 WPA 的 Utilization by Process + Path Name + Stack 定位；代价是日志数百 MB 且需提权。
- **数据成熟度**：io-trace 需跑满 24 h（288 行），把 `c_MB` 按小时求和与 `smart-history.csv` 日增量对齐，才能回答「10-30 → 11-01 那 268 GB 尖峰是谁」。

## 7. 关联

- `9e29dafc-0a97-46ef-9175-08c236089ff4` — 第四轮：覆盖写盲区、msiexec/Defender 事务归因、io-trace 上线与三个口径陷阱（本文的直接前作）
- `863dee8c-*` / `63c87fcc-77fb-49ae-814c-3b07b3b709ab` — 双机 SMART 基线与 QLC 额度量化
- `d3928ecf-83d7-41a1-81bc-0fb8b52b0101` — Minecraft journeymap.log 单会话 25.36 GiB（白名单里 MINECRAFT 目录的历史依据）
