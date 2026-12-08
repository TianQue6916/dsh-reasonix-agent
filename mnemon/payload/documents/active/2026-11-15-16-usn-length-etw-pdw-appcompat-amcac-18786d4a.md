---
id: "18786d4a-7039-47be-80df-71b15bf2722b"
title: "磁盘写入「字节数」归因（2026-11-15/16）：USN 无 Length、ETW 路线作废、pdW 差分校准法，以及 AppCompat/Amcache 占窗口 2 的 88.5%"
description: "回答「USN 只有次数没有写入量」的机制与替代方案：为什么 USN/ETW 都拿不到每文件字节数，改用「上界估算 × pdW_MB 物理盘差分校准 × 归一化」得出可信占比；两个观测窗口的结果（窗口1 MSPCManager disk_analysis.db-journal 68%、窗口2 AppCompat 家族 88.5%）；AppCompat 三个官方开关与本机现状（AeLookupSvc 已不存在、计划任务不频繁与 Amcache 36 次/分钟的矛盾）；下一步 Procmon 60 s 定论。"
status: "active"
created_at: "2026-11-15T17:58:55.027Z"
updated_at: "2026-11-15T17:58:55.027Z"
content_hash: "2ddea350d070df2282517423847aaf1f87fbb942d25d441e974e79253e61b955"
source_paths:
  - ".dsh-lab/tools/etw-probe.ps1"
  - ".dsh-lab/tools/launch-etw-probe.ps1"
  - ".dsh-lab/logs/etwtest.txt"
session_ids:
  - "e987b3fc-0ef1-4d60-8ece-0898246e6b5d"
memory_body_ids:
  []
---

# 磁盘写入「字节数」归因（2026-11-15 / 11-16）

承接另一条线：`5e82f656`（fluxscope agents.json，USN/SMART/psutil 三口径）与 `c45d4b84`（billion-context 存储层 index.db-wal）。本文只记录那次之后新增的东西：**为什么拿不到字节数、换什么办法拿到了、以及换来的结论指向谁**。

## 0. 一句话结论

- **USN 和 ETW 都拿不到「每个文件写了多少字节」**，这是机制限制，不是实现没做好；20 秒 ETW 的观测成本是 1.36 GB ETL / 12 GB dump。
- 替代方案是「**上界估算 → 用物理盘 `pdW_MB` 差分硬校准 → 归一化**」，代价是只有**占比**可信，绝对 GB 是分摊值。
- 校准后：**窗口 1 的 68% 是 MSPCManager 的一次全盘磁盘分析（`disk_analysis.db-journal` 17.44 GB / 5.92 h）**；**窗口 2 的 88.5% 是 AppCompat 家族（22.74 GB / 7.5 h）**，其中 `Amcache.hve` 一个 3 MB 文件被覆写 16,362 次，摊到 12.31 GB。
- 用户当轮要求：**「可以优化，但是要先搜集信息」** —— 所以本轮只做定性与信息搜集，没有改任何配置。

## 1. 为什么 USN 只有次数

`USN_RECORD` 里有 `Record length`（这条记录自身多少字节），**没有「这次写了多少字节」这个字段**。NTFS 的 `Write range tracking` 在本机是 `Disabled`，`Length` 全空。所以按次数排名永远是次数，换算不出写入量。

## 2. ETW / FileIO 路线：做完即作废

实测流程与代价（脚本 `~/.dsh-lab/tools/etw-probe.ps1`、`launch-etw-probe.ps1`，日志目录 `~/.dsh-lab/logs/`）：

| 步骤 | 结果 |
|---|---|
| `wpr -start FileIO -filemode`，抓 20 s | `etwtest.etl` **1.36 GB**，并自动派生巨型 `.NGENPDB` 目录 |
| `xperf -a dumper` | 文本 **12 GB**，机器需临时清理 13 GB |
| 解析内容 | `UnknownEvent/Classic` + `MofLength`，**既无文件路径也无写入字节数** |

算一下就知道这条路死了：**68 MB/s 的观测成本，跑 10 小时要写 2.4 TB** —— 观测本身成为写入源。附带教训：`xperf dumper` 的产物不能直接留在盘上，必须先确认磁盘余量；另外 PowerShell 里混用 bash 语法（`if` 被当成 cmdlet）会让整个采集脚本静默失败，只剩空目录。

## 3. 替代方法：三步法

1. **上界估算**：`max(extend, overwrite+truncate) × 文件当前大小`。journal / 临时类取最坏情况 = 每次全量重写；log 类按 `extend 次数 × 4 KB` 追加估算（无法从大小推断）。
2. **硬校准**：用 `pdW_MB`（物理盘累计写 MB）的时间差分作为真值。窗口 1 = **25.65 GB / 5.92 h**，窗口 2 = **25.69 GB / 7.5 h**。
3. **归一化**：`真实GB = 估算GB × (物理盘GB ÷ 估算总和)`，各文件之和正好等于物理盘实测。

本机两个窗口的校准系数差了一倍：**×0.552（窗口 1）vs ×0.269（窗口 2）**。说明上界估算的松散程度随文件类型结构变化，**系数不能跨窗口复用，必须每个窗口单独算**。

校准前的原始估算会给出 `disk_analysis.db-journal 17894 GB`、占比 69764% 这种数字 —— **未校准的上界估算单独拿出来是错误的，只能当权重用**。这是这条方法论唯一的规矩。

## 4. 结果

### 窗口 1（11-14 22:25 → 11-15 04:18，5.92 h，物理盘 25.65 GB）

| 文件 | 真实 GB | 占比 | 次数 |
|---|---|---|---|
| `disk_analysis.db-journal`（MSPCManager / `C:\ProgramData\Windows Master Store\Common`） | **17.44** | **68.0%** | 65,619 |
| `session-order.json.tmp` | 4.31 | 16.8% | 2,510 |
| `prefix-affinity.json.tmp` | 1.70 | 6.6% | 2,445 |
| `store.db-journal` | 0.97 | 3.8% | 1,872 |
| `InventoryApplicationShortcut.db-journal` | 0.58 | 2.3% | 6,813 |
| top9 合计 | 25.40 | 99.0% | |

### 窗口 2（11-15 18:09 → 11-16 01:37，7.5 h，物理盘 25.69 GB）

| 文件 | 真实 GB | 占比 | 次数 |
|---|---|---|---|
| `Amcache.hve` | **12.31** | **47.9%** | 16,362 |
| `InventoryApplicationFile.db-journal` | **8.26** | **32.1%** | 49,388 |
| `store.db-journal` | 1.92 | 7.5% | 7,596 |
| `Amcache.hve.LOG1` | 1.79 | 7.0% | 10,908 |
| `session-order.json.tmp` | 0.93 | 3.6% | 1,115 |
| `InventoryApplicationShortcut.db-journal` | 0.38 | 1.5% | 9,054 |
| top9 合计 | 25.66 | 99.9% | |

**AppCompat 家族 = 12.31 + 8.26 + 1.79 + 0.38 = 22.74 GB = 88.5%。**

写放大的形态值得记住：`Amcache.hve` 只有 ~3 MB，被整份覆写 16,362 次。**对 QLC 盘这是最坏的写放大形态** —— 大头不是「写了多少数据」，而是「同一个小文件被擦除多少次」。

总量口径：开机（11-15 17:37）以来 8.1 h 写了 **47.22 GB = 5.83 GB/h ≈ 140 GB/天**，高于此前 88–92 GB/天的基线，因为当晚 AppCompat 在爆发。

## 5. AppCompat 的三个官方开关与本机现状

| 开关 | 位置 | 作用 |
|---|---|---|
| `DisableInventory` = 1 | `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppCompat` | 停 Inventory Collector / PDU（`InventoryApplicationFile.db`、`InventoryApplicationShortcut.db`） |
| `AITEnable` = 0 | 同上 | 停 Application Impact Telemetry 引擎 |
| `PcaSvc` → Manual | 服务 | 程序兼容性助手不随开机启动 |

本机查证结果：

- `DiagTrack` 早已 Stopped/Disabled；`PcaSvc` Running/Automatic；`SysMain` Running/Automatic（老目标，一直没关）。
- **AppCompat 策略 key 根本不存在** —— 从未配置过。
- **`AeLookupSvc` 在 Win11 上已被删除**（`sc qc` 返回 1060）。社区里「禁用 AeLookupSvc 会让 Explorer 长持 exe 句柄锁」的警告在本机不适用。
- 计划任务：`Microsoft Compatibility Appraiser Exp` 上次运行 2025-07-31；`MareBackup` / `SdbinstMergeDbTask` 从未运行；`StartupAppTask` 已 Disabled；只有 `PcaPatchDbTask` 在跑，11-15 17:43 跑过，下次 11-16 03:06，**周期约 10 小时**。

## 6. 未解矛盾（下一步的判据）

**计划任务一个都不频繁，但 `Amcache.hve` 在窗口 2 里 36 次/分钟。** 所以写 Amcache 的不是这些任务。当前假设（来自 ANSSI《AmWhaaat?》与 windows-forensic-artifacts）：

- shim engine 在**每次 PE 执行**时检查是否需要 shim，需要就写 Amcache；
- installer 事件走 `PcaSvc`；
- `InventoryApplication` 的 `LastScanTime` 才对应 `compattelrunner.exe`。

若假设成立，36 次/分钟应与本机 pwsh / python 的进程 spawn 频率对得上（实测 pwsh 冷启动 ~200 ms、python ~21 ms，agent 每步都在 spawn）。**但这只是推论，无直接证据。**

因此 `DisableInventory` + `AITEnable` 有可能只砍掉 Inventory 那两个库（8.26 + 0.38 GB），`Amcache.hve` 的 12.31 GB 不受控，只降一半。

三个选项：**A** 先抓 Procmon 60 s（过滤 `Amcache.hve` 与 `InventoryApplicationFile.db`，看进程与间隔，会弹一次 UAC，不改配置）；**B** 直接改配置、次日看数据；**C** 先 Procmon 拿证据再改。用户「先搜集信息」的偏好指向 **C**，且 Procmon 60 s 成本远低于 ETW。

## 7. 复现要点

- 计数器采集脚本产出 CSV：`ts, dshW_MB, dshR_MB, pdW_MB, pdR_MB, index_db, index_wal, sessord, prefixaf, bililog`（`pdW_MB` 即物理盘写入真值来源）。
- USN 反查路径要用 parent file id（`fsutil usn readjournal` 只给 id），解析脚本按行读 JSONL，缺文件会直接 `FileNotFoundError` 终止。
- 权限拒绝是常态：`Amcache.hve` / `Amcache.hve.LOG1` 读不到大小，只能用 USN 里的记录长度与次数推断。
