---
id: "f27fb7fb-d7b1-46f7-9148-abe8605a9eb1"
title: "/media/OS（X1C7 内置 NTFS）盘查判据：df/du 口径差、junction、17 GiB .Trash-1000 与 sync_dsh 的 tmp 回灌隐患"
description: "Linux 侧 /media/OS 这块 NTFS 分区的可复用盘查方法：df 与 du -sb 差 0.91 GiB 的成因、Documents and Settings junction 去重、Windows 侧看不见的 .Trash-1000 17.04 GiB、hiberfil 头全 0x00 失效判据、课程文件 42 GiB 冗余分类，以及 sync_dsh.py EXCLUDE_DIRS 缺 tmp 导致每小时回灌的隐患与修法。"
status: "active"
created_at: "2026-12-06T17:34:42.094Z"
updated_at: "2026-12-06T17:34:42.094Z"
content_hash: "52c5840f682c99d20f3373d63eb1a9a5948c37babd82e19b9989c86265cfa066"
source_paths:
  - ".dsh-lab/ioaudit/DELETE-LEDGER.md"
  - ".dsh/storages/tools/sync_dsh.py"
session_ids:
  - "c3d9a249-e449-4058-8885-190c7ba445d4"
memory_body_ids:
  []
---

# /media/OS 盘查判据（2026-12-07）

对象：`/media/OS`，即 X1C7 内置 NVMe 上的 NTFS 分区（就是这台机器的 Windows C 盘，不是 USB 盘；`df -B1` + mount 已确认）。从 Ubuntu 侧可读写挂载，因此在 Linux 上删 Windows 系统文件会只更新 NTFS 目录项、让 Windows 下次启动时状态不一致。

关联文档：[[20737538-bf78-440a-aa2a-0a2b75a28316]]（Linux 根分区 A 档 4.96 GB 实测、/media/OS 归属更正）、[[1c1ebdaf-ffa8-4f2f-8a76-b7808f81690a]]（2026-10-05 Linux 根分区账本）。
台账：`.dsh-lab/ioaudit/DELETE-LEDGER.md`（先记账再删的制度来源见 [[d1e72cc2-abb9-48cb-a50f-6c79b4461475]]）。

## 1. df 与 du 的差额不是"隐藏占用"

先前把 `du -sb`（apparent size）直接和 `df`（allocated）比较，得出"14 GB 未定位"，是错误的。正确口径：

| 口径 | 字节 |
|---|---|
| `df` used | 508,689,469,440（473.75 GiB）|
| `du -sx` 合计 | 507,906,941,952（473.02 GiB）|
| 文件 inode 去重 alloc | 507,714,384,896（472.85 GiB）|

**差 0.91 GiB**：NTFS 元数据 0.73 + 94,432 个目录自身的 alloc 0.18。⇒ 该盘没有隐藏巨量占用，VSS / hiberfil / 回收站都已计入。做磁盘账务时一律用 allocated，不用 apparent。

## 2. `Documents and Settings` 是指向 `./Users` 的 junction

`du` 下两项都是 16.83 GiB，是同一个目标算了两遍。一级目录汇总表必须先识别 junction / symlink 并去重，否则总量虚高。

## 3. 17 GiB 回收站：Linux 侧 `.Trash-1000`，**Windows 侧看不见**

`/media/OS/.Trash-1000` = 18,295,884,077 B（17.04 GiB），3,242 个文件，NTFS 上，Windows 资源管理器不显示。一级目录表曾完全漏掉它。按 `trashinfo` 分桶（Path 字段是 UTF-8 字节转义成 `xE6xA1...` 形式，需解码）：

| 条目 | 原路径 | 删除时间 | 字节 |
|---|---|---|---|
| `算法进阶.2` | `算法进阶` | 2026-08-18 01:50:04 | 18,173,605,813 |
| `算法进阶` | `课程文件/算法进阶/算法进阶` | 2026-08-18 01:49:41 | 120,578,766 |
| `待处理文件夹` | `linux-home/桌面-课程文件/待处理文件夹` | 2026-11-19 01:17:12 | 1,699,075 |

判重方法：抽同基名文件的**头部 8 MB md5**（整盘 md5 太慢）。实测 `Lec 06 - Randomization … .realcugan.mkv` 与现役同名 `.mkv` 都是 `4b121fc8927c200ac2f45a55c4475239`、size 都是 2,991,670,244 B ⇒ 真重复。

⚠️ 跨机判断"唯一副本"时不能只看本机一侧：`sync_dsh.py` 是并集语义，另一台可能有副本；反之本机"现役"目录里也可能已有一份。

## 4. hiberfil.sys：头部全 0x00 即失效

`hiberfil.sys` 6.30 GiB。判据：读头部 64 字节**全 0x00** ⇒ 镜像已失效，不是真休眠数据。`hiberfil / RAM = 0.426` 是 reduced fast-startup 尺寸，不能据此认为它有内容。释放必须在 Windows 管理员 PowerShell 里 `powercfg /h off`。

## 5. /media/OS 分档

- **A 档 2.04 GiB（零风险，Windows 自己也会清）**：`Windows/LiveKernelReports/DripsWatchdog-*.dmp` 1.20、`Users/Admin1/AppData/Local/Temp/` 0.32、`Windows/SoftwareDistribution/Download/` 0.27、`Windows/Temp`+`Logs`+`SystemTemp`+`Prefetch` 0.25。**删内容、保留目录本身**——这些都是 Windows 约定路径，整目录删掉可能让系统行为异常。
- **B 档 30.68 GiB**：`.Trash-1000` 17.04（大头）、`drivers/` 3.54、`linux-home/大文件归档/` 3.68、`drivers.7z` 1.13（与 `drivers/` 同源，二选一）、`win-ia32-unpacked/` ×2 1.74、`迅雷下载/` 0.85、课程备份二选一 0.70、`PCL/`+`图吧工具箱/`+`迅雷云盘/`+`虫虫钢琴谱/` 1.27。
- **C 档 9.63 GiB，只能在 Windows 里做**：`hiberfil.sys` 6.30（`powercfg /h off`）、`System Volume Information` 2.31（`vssadmin delete shadows`，单一 VSS store blob）、`pagefile.sys`+`swapfile.sys` 1.02。Linux 侧不动，理由见开头。

## 6. 「课程文件」300.76 GiB：91.4% 是视频，内部无同名同 size 重复

- 视频 294.29 GiB（91.4%），非视频 26,412 个文件仅 6.42 GiB。
- **同基名同 size 重复 0 组** —— 盘是干净的。
- 冗余分类：同基名多变体（`.1` `.4` `.7` 多轮重试残骸）**22.44 GiB**；低码率 mp4（存在同基名且 ≥1.5× 更大的 mkv）**19.52 GiB**。
- **但 216 个 mp4（45.04 GiB）是唯一副本**：`凸优化-EE364a-Boyd`、`信息论-MacKay` 全库只有 mp4，删了就没有。⇒ 低码率 mp4 不能批量删，必须逐组确认存在更大 mkv。
- 这是用户的**学习资料**，即使标着"可回收"也只做清单，不动手。

## 7. sync_dsh.py 的 `tmp` 回灌隐患（未修，待用户点头）

- `~/.dsh/storages/tools/sync_dsh.py:102` 的 `R.EXCLUDE_DIRS` 共 29 项，含 `scratch`、`tmp-probe`，**不含 `tmp`**。
- 同步策略是纯并集（一方独有 → 复制到另一方），crontab `15 * * * *` 每小时跑一轮。
- 后果：Linux 侧 `~/.dsh/tmp` 已删（1.76 GB），**Windows 侧 `C:\Users\27063\.dsh\tmp` 仍在（实测 7,036 文件 / 1.65 GB）** ⇒ 下一轮会被复制回 Linux。
- 且 `tmp` 下 408 个文件在 git 索引里，删除只留下 408 条 ` D ` 未提交。
- 修法两处：`R.EXCLUDE_DIRS` 加 `'tmp'`；`git rm -r --cached tmp`。注意 `EXCLUDE_DIRS` 是**目录名**匹配（不是路径），加 `'tmp'` 会排除全盘所有名为 tmp 的目录。
- 两侧脚本当时 md5 一致（`8a8bddca91e49ce5cea003ff20ffb34e`，323 行）⇒ 修了要双机各一份。

## 8. 两处子代理误判的教训（可复用到任何"清理/审计"派活）

1. **「原本就没有」与「我刚删完」呈现相同的输出状态。** 派活时必须把时间戳写进 prompt（要求每项记录 `date -Is` + 当前字节数，做完再记一次），否则子代理会把主代理刚执行完的成果读成"前提不成立"，进而判定整笔清理无收益。同理，主代理也不该把子代理会亲自处理的项抢先做掉。
2. **子代理报的"唯一副本"要自己复核再采信。** 本轮两处"唯一副本"（`Lec 07 … realcugan.mkv`、`dp-mathematical-correctness.md`）经复查现役里都有，结论反转。抽 1 个文件的信号强度不足以否掉子代理扫全盘的结论，也不足以替代它的判断——正确做法是两边都留证据再裁决。
