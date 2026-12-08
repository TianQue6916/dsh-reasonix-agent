---
id: "f6a7f82c-f201-4e16-9bd7-47fc409a9232"
title: "磁盘写入归因（2026-11-29）：Procmon 78s + 全盘快照 diff 双实测，94–99% 落盘不可归因，每小时快照任务 dsh-iowatch-snap"
description: "用 Procmon（319 万事件）与 117.8 万文件全盘快照 diff 两种独立方法交叉验证「谁在写盘」：WriteFile 口径 5.93 MB、文件尺寸口径 6.6 MB，均只覆盖物理盘 1–5%，94–99% 落盘落在 NTFS 元数据/缓存刷盘/管道/SSD WA 上；并部署可复用的每小时 snapshot-diff 计划任务。承接 be542854 / 18786d4a。"
status: "active"
created_at: "2026-11-29T14:37:44.389Z"
updated_at: "2026-11-29T14:37:44.389Z"
content_hash: "66cf9fd17b3a4983f1303033931d6752641dbeb2ad706b46c29be682236fffa9"
source_paths:
  - ".dsh-lab/ioaudit/snap-diff.py"
  - ".dsh-lab/ioaudit/HANDOFF.md"
  - ".dsh/.learn/run/snap.py"
  - ".dsh/storages/tools/run-quiet.vbs"
session_ids:
  - "fb74b908-f80c-44e0-83f2-930e978c1399"
memory_body_ids:
  []
---

# 磁盘写入归因（2026-11-29）

承接 [be542854](doc:be542854-d3da-43e3-a2c4-ceb29818a823)（11-20→11-22 长期复核：速率 2.5–4.2 GB/h、进程仅认领 2%）与
[18786d4a](doc:18786d4a-7039-47be-80df-71b15bf2722b)（USN 无 Length、ETW 路线作废）。
本次换两条**新**路子正面回答「5 GB/h 到底是谁写的」，结论是：**没有大头**。

## 结论（三方法交叉，同一时段）

| 方法 | 时段 | 覆盖写入 | 占物理盘 |
|---|---|---|---|
| 进程计数器 `proc-*.csv` | 5 天 | 955 GB（含 NamedPipe） | 550%（口径错误，不可用作分母） |
| **Procmon**（3,188,790 事件） | 78 s | **5.93 MB**（WriteFile） | **5.5%** |
| **全盘快照 diff**（1,177,710 文件，s1→s2） | 7 min | **6.6 MB**（72 文件增长） | **1.1%** |

物理盘同期 108 MB / 583 MB。⇒ **94–99% 的落盘既不经过 WriteFile 调用，也不体现在任何文件大小变化上。**

## Procmon 78 秒完整分布（`data/pm-20261129.pml` 1.5 GB / `.csv` 543 MB）

- 总行 3,188,790；Operation top：`RegOpenKey` 563,429、`RegQueryValue` 373,176、`RegCloseKey` 356,064、`ReadFile` 283,921、`WriteFile` 213,760、`CreateFile` 184,358。
- 含 `Length:` 的写入类（按字节）：`RegQueryValue` 85.79 MB / `ReadFile` 55.10 MB / **`WriteFile` 5.93 MB** / `RegEnumKey` 3.56 MB / `UDP Send` 3.32 MB。**无 `IRP_MJ_WRITE`**。
- 文件尺寸变更类操作只有 `SetAllocationInformationFile` 6 次、0.00 MB。
- `WriteFile` 按进程：msedgewebview2 38.7%、DeepSeek Harness 30.6%、pwsh 8.5%、System 5.0%。
- `WriteFile` 按目标文件 top：绝大多数是 `\Device\NamedPipe\LOCAL\mojo.*`（Electron/B站 IPC，**不落盘**）；真实文件只有 `StartupProfileData-NonInteractive`、`pm-*.pml` 自己、`test3.log`。
- **最能对上号的一条**：`AppData\Local\Microsoft\PowerShell\StartupProfileData-NonInteractive` 86,859 次写入 / 0.43 MB —— 每次 pwsh 启动重写一次；两方法在此一致，证明工具链本身准。
- `CreateFileMapping` 使用者：`Procmon64.exe` 自身 60.4%、`System` 26.9% —— 说明 mmap 类写入大量归属 System。

## 94–99% 不可归因的四条来源

1. **NTFS 元数据**：`$LogFile` / `$MFT` / `$Bitmap` 每写一个文件就更新，量随文件数而非字节数走。
2. **缓存管理器后台刷盘**：`CcFlushCache` 把脏页写下去，源头是真凶，但刷盘时进程归属 `System`。
3. **Electron IPC**：`\Device\NamedPipe\mojo.*` 计入进程 WriteFile 计数但从不落盘（导致 proc 计数器虚高 5.5 倍）。
4. **SSD 自身**：WA 2.56，NAND 写入是逻辑写入 2.56 倍，FTL GC 在盘内完成，OS 完全不可见。

## 两方法各自能给出的排名

按文件增长（7 分钟 s1→s2，`、s2.json` 各 176 MB 全量快照）：

```
2.05 MB  AppData\Roaming\kingsoft\office6\log\wpsoffice\202611292217_kdevops_29612.klog
1.81 MB  .dsh\.learn\run\lalafg\term_audit_20261129\bare.json.conflict.linux.<hash>.bak
0.58 MB  AppData\Roaming\@deepseek-ai\dsh-desktop\Cache\Cache_Data\f_000206
0.52 MB  AppData\Local\Microsoft\Windows\WebCache\V0100A9E.log
0.47 MB  Mozilla\Firefox\...\cache2\doomed\26064
0.28 MB  .local\share\billion-context\sessions\index.db
```

按 `WriteFile` 次数：`StartupProfileData` 86,859 → `*-wal` 650 → `bili.log` 49。

**唯一持续 >1 MB 的具名文件**：`~/.local/share/billion-context/sessions/index.db`，1.67–2.04 MB / 5 min ≈ **20–24 MB/h**，但仍只占 5 GB/h 的 0.4%。

## 开源工具各自怎么死的（避免重走）

- `wstrace`（MIT，`~/.dsh-lab/tools/etw/wstrace/`）：v0.2.2 **没有 File 事件** —— 管理员权限下实测两次，1,959 事件里只有 `Process` 类（`LoadLibraryW` / `ProcessSpawn` / `ProcessExit`），File 事件 0。此路在字节归因上作废。
- 本地 ETW 脚本路线（`tools/etw/*.ndjson`）同样只出 Process 类。
- Procmon 需 UAC 提权；`.pml` 1.5 GB 属一次性取证产物。

## 部署：每小时快照 diff 任务 `dsh-iowatch-snap`

- Trigger：`CalendarTrigger(Daily) + Interval=PT1H + Duration 空`，单触发器（与 USN 链同一「稳形态」）；`next=2026/11/29 23:05:00`。
- Action：`wscript.exe run-quiet.vbs → python.exe snap-diff.py`（无窗口，避免 `run-hidden.exe` 那类可见性事故）。
- 脚本 `~/.dsh-lab/ioaudit/snap-diff.py`；日志 `~/.dsh-lab/ioaudit/logs/snap.log`。
- 存储按「只存增量」：`data/snap/baseline.json` 176 MB **每次 `os.replace` 原地覆盖，永远一份**；`data/snap/growth-YYYYMMDD.jsonl` 每天一个文件、每次最多 top 500 行。不是每小时 176 MB。
- 实测两轮：`scan 1177769 files in 124s` → `diff: 74 files grew, total 4.2 MB`；第二轮 `47 files grew, total 3.4 MB`，`task result=0`。
- 全盘扫描耗时约 124–192 s（1.17 M 文件），是本方案的固定成本。

## 相关路径

- `~/.dsh-lab/ioaudit/HANDOFF.md`（945 → 1073 行，新增 §20 记录本次三方法与结论）
- `~/.dsh-lab/ioaudit/data/pm-20261129.csv`（543 MB 完整事件）
- `~/.dsh-lab/ioaudit/data/snap/{baseline.json,s1.json,s2.json,growth-20261129.jsonl}`
- `~/.dsh/.learn/run/snap.py`（早期快照脚本）
- `~/.dsh/storages/tools/run-quiet.vbs`
