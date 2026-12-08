---
id: "df70cfe1-6ef0-4b6a-ab25-60b3ad0d0411"
title: "InventorySvc 关停后的实测收益与 SSD 寿命模型（2026-11-19）：写入 8.83→1.39/2.84 GB/h、USN 2.3h 窗口验证法、QLC 写入放大与剩余年限"
description: "取证结论：同一开机周期 A/B 显示关停 InventorySvc 后物理写入降 84%，Amcache.hve 写入归零；剩余大头是 MSPCManager 的 disk_analysis.db-journal；据此给出 KINGSTON QLC 盘（320 TBW、Percentage Used 20%、WA≈2.5）的剩余寿命 8.9 年模型，附 usn-run.py 时间戳字符串比较与 CRLF 踩坑。关联 eba0f1a1 / 18786d4a / 63c87fcc。"
status: "active"
created_at: "2026-11-18T17:55:22.649Z"
updated_at: "2026-11-18T17:55:22.649Z"
content_hash: "eab867f72e48cb38cceed78f83f2c997a564d6fdb4950c486f20993b9473fc7f"
source_paths:
  - ".dsh-lab/ioaudit/usn-run.py"
  - ".dsh-lab/ioaudit/logs/usn.log"
  - ".dsh-lab/ioaudit/data/usn-20261116.jsonl"
  - ".dsh-lab/ioaudit/daemon.log"
session_ids:
  - "90ace520-3ab3-4508-b13a-4dafccf2864b"
memory_body_ids:
  []
---

# InventorySvc 关停收益实测 + SSD 寿命模型（2026-11-19）

承接 [eba0f1a1](doc:eba0f1a1-369d-46ac-91f8-9a0c4273726b)（InventorySvc 自启行为取证与 A/B 起点）与 [18786d4a](doc:18786d4a-7039-47be-80df-71b15bf2722b)（pdW 差分校准归因）。本篇是那两轮的**结果侧**：A/B 跑完后的量化收益、USN 侧的前后对照、以及由写入速率推出的盘寿命。

## 1. 物理盘 A/B（同一开机周期内，pdW 差分）

`InventorySvc` 置为 `Disabled` / `Stopped`，同一 boot（11-16 13:35 起）内前后对比：

| 段 | 时长 | 写入 | 速率 |
|---|---|---|---|
| 改前 13:36 → 17:11 | 3.58 h | 31.63 GB | **8.83 GB/h** |
| 改后 17:16 → 23:56 | 6.67 h | 9.24 GB | **1.39 GB/h** |
| 改后 次日 00:01 → 04:36 | 4.58 h | 21.96 GB | 4.79 GB/h（深夜被别的东西拉高） |

跨日复核：11-17 13:56→11-18 04:26 = 2.53 GB/h；11-18 15:06→11-19 01:26 = 2.84 GB/h。历史区间（11-11 起，按重启切段的 9 段统计）是 2.53–15.33 GB/h。**降幅约 84%**，且 `InventorySvc` 扛过了 11-18 15:04 的重启，仍为 `Stopped / Disabled`（印证 eba0f1a1 的「必须 Disabled，Manual 无效」结论在重启后仍成立）。

## 2. USN 侧验证：利用 journal 2.3h 保留期做前后对照

关键性质：`fsutil usn readjournal` 导出的每个 tick 都是 journal 当前**全量**，而 journal 只保留约 2.3 小时 ⇒ **每个 tick 反映最近约 2.3h 的写入**，不需要等一整天就能看到改动效果。

| tick | `Amcache.hve` | `Amcache.hve.LOG1` | `InventoryApplicationFile.db-journal` | `InventoryApplicationShortcut.db-journal` |
|---|---|---|---|---|
| 11-16 01:36（改前） | 16,362 | 10,908 | 49,388 | 9,054 |
| 11-16 02:06（改前） | 16,374 | 10,916 | 49,424 | 9,054 |
| 17:14（改动点） | 228 | 152 | 747 | 0 |
| 17:44 – 23:14（10 个 tick） | **63（恒定）** | 42 | 207 | **0** |
| 23:44（journal 滚动后） | 21 | 14 | 72 | 0 |

读法要点（易误判）：**连续 10 个 tick 恒为 63 不等于「每 2.3h 写 63 次」**，而是 journal 环形缓冲里仍残留 17:14 之前的历史记录，新的不再产生、旧的尚未被挤掉。23:44 滚动后掉到 21 正好印证。`InventoryApplicationShortcut.db-journal` 直接归零。

另一个副产品：17:15 那次 tick 的窗口是「13:35 开机 → 17:15 改动前」，天然是一份干净的改动前快照（360,845 条 USN 记录 / 56,459 文件），可直接做前后同一批文件名的计数对比。

## 3. 剩余大头：不是 InventorySvc

改后深夜仍回到 4.79 GB/h。USN 全窗口 top 排名（`usn-20261116.jsonl`，17 窗口、565 万条记录、10,096 个唯一 key）：

```
disk_analysis.db-journal              345,339   ← MSPCManager 全盘分析
StartupProfileData-NonInteractive     319,118
Trae CN_xxx_file_cache.db-journal     237,888
todosqlite.db-shm                     110,365
InventoryApplicationFile.db-journal   102,403   ← 已废
Amcache.hve                            33,822   ← 已废
```

`disk_analysis.db-journal` 的字符分布（extend 153,484 / overwrite 115,113 / truncate 76,742）＝「一个 SQLite 事务反复改同一批页」的典型形态，与 11-14 夜抓到的 65,619 次是同一现象、只是窗口更长。下一步候选：查 MSPCManager 的全盘扫描计划（`C:\ProgramData\Windows Master Store\Common\`，未验证）。

## 4. SSD 寿命模型（KINGSTON OM8TAP41024K1-A00）

- 盘：1 TB、M.2 2280、PCIe Gen4 x4、**QLC NAND**；官方 TBW（1TB 容量）= 320 TBW。
- 11-11 采样：`Data Units Written` 25.508 TB、`Percentage Used` 20%、`Available Spare` 100%、`Media Errors` 0、`Power On Hours` 513。

**矛盾与解释**：按 TBW 线性算 `25.508 / 320 = 7.97%`，固件报 20%，差 2.5 倍 ⇒ 写入放大 `WA ≈ 2.5`。QLC 的 SLC cache 小（实测约 190 GB），缓存写满即 read-modify-write 整块；而观测到的写入全是小随机写（SQLite `-journal` 改几页、注册表 hive 改 mtime、`disk_analysis.db-journal` 同页反复改），在 QLC 上都是 WA 放大器。**结论：寿命要按固件的 `Percentage Used` 算，不能按 TBW。**

每 1% ≈ 25.508 / 20 = 1.275 TB 主机写入 ⇒ 剩余 80% ≈ 102 TB。按每天约 11 小时开机折算：

| 速率 | GB/天 | TB/年 | 剩余年限 |
|---|---|---|---|
| 2.84 GB/h（现状） | 31 | 11.4 | **8.9 年** |
| 8.83 GB/h（改前） | 97 | 35.5 | 2.9 年 |
| 15.33 GB/h（最坏日） | 168 | 61.5 | 1.7 年 |

即：关掉 `InventorySvc` 把剩余寿命从「不到 3 年」拉回「接近 9 年」。

前提声明（写报告时别省）：① TBW 不是硬墙，超了是备用块消耗/坏块增多/降速，真正致命指标是 `Available Spare`（NVMe 警戒线 10%，现 100%）与 `Media Errors`（现 0）；② 20% 是在 513 POH 内消耗的，平均 49.7 GB/h，远高于正常办公机的 1–3 GB/h，说明装机以来大部分时间在跑本系列关掉的东西；③ 若 `Percentage Used` 随观测非线性上涨，年限需下修。

## 5. 工具踩坑（可复用）

`usn-run.py`（`.dsh-lab/ioaudit/usn-run.py`，纯 Python 版，便于以 SYSTEM 计划任务跑，避免 pwsh 在 SYSTEM 下 0xC0000142）的时间范围打印一直错：

```
aggregate ok: ... 2026/11/16 13:35:17 -> 2026/11/16 4:10:58   # 结束早于开始
```

根因：`if ts < ts_min` 做的是**字符串**字典序比较，而 `fsutil` 输出的时间戳不补零，`'4:10:58' > '13:35:17'`。修复：加 `_tskey(ts)` 归一为 `(y, mo, dd, hh, mi, ss)` 整数元组再比。注意这是**回填式修复**——已落盘的 jsonl 旧记录仍是错值，只对新 tick 生效。

编辑坑：该文件是 **CRLF**，`str_replace_editor` 与普通 `str.replace` 都因 `\r` 匹配失败，需显式带 `\r\n` 或按 `\r\n` 切分；备份 `usn-run.py.bak-20261119-0132`。另：`smartctl` 直接开 `\Device\Harddisk0\Partition0` 会 `Invalid argument`，需经 UAC 提权的封装脚本取 SMART。
