---
id: "5e82f656-4a06-47bd-9109-f77385c7c4ed"
title: "fluxscope 磁盘写入归因：agents.json 每 2.5s 全量重写 7.73 MB（2026-11-05）"
description: "定案 fluxscope 的 extract_agents.py 全量重写 agents.json + 缓存 pkl 导致的高磁盘写：USN/SMART/psutil 三口径测量方法、server.mjs→extract 的完整链条、A/B/C 三档缓解与副作用、社区实践结论，以及 procmon/tracerpt/fsutil 的工具陷阱。承接 doc 06b2165d。"
status: "active"
created_at: "2026-11-04T16:06:21.343Z"
updated_at: "2026-11-04T16:06:21.343Z"
content_hash: "83a0d748fd54756dcd26a9d2d9f941b36d9cf4a6daa1cd6f91b225b1b12a83b9"
source_paths:
  - "fluxscope/server.mjs"
  - "fluxscope/extract_agents.py"
  - "fluxscope/watch_flow.py"
session_ids:
  - "0f400cf9-8ec3-4947-9063-b01a1bc94935"
memory_body_ids:
  []
---

# fluxscope 磁盘写入归因（2026-11-05）

## 结论

`agents.json` 的**全量重写**是这台机器最大的单一磁盘写入源，不是 System 进程、不是杀软、不是 SSD 故障。

链条（一次 `runExtractor` 产出两个 tmp 文件）：

```
server.mjs:385   setInterval(runExtractor, 2500)          ← 每 2.5 s 起一个 Python
  → extract_agents.py:356-358  tmp=OUT+'.tmp'; json.dump(7.73 MB); os.replace
  → extract_agents.py:336-338  pickle.dump(CACHE+'.tmp'); os.replace
```

对应 USN 里 `agents.json.tmp` 与 `agents.cache.pkl.tmp` 各 **26,727 次创建**（28 小时），中位间隔 **2.0 s**。
量级：7.73 MB ÷ 2.5 s = 3.1 MB/s = 11 GB/h（上限）；实测全盘物理写 1.22–2.97 MB/s。

## 先修正被高估 3 倍的前提

「每天写 100 GB」不成立。依据 NAND 的 `Data Units Written`（SMART 硬计数）：

```
2026-11-02 17:52   25.096 TB
2026-11-04 23:33   25.173 TB   → 2.24 天 +78.8 GB
```

但这 2.24 天里机器**实际只开机约 14 小时**，真实速率是 **5.6 GB/h**。前序会话的「83.4 / 103.9 GB/天」是「活跃时段速率 × 24」外推的产物，高估约 3 倍。**任何日速率结论都必须先乘以真实开机占比。**

## 测量方法（这台机器上验证可用的口径）

| 口径 | 命令/来源 | 给出什么 | 可信度 |
|---|---|---|---|
| SMART 硬计数 | `smartctl -a` 的 `Data Units Written` 小时采样 | 长期总量与真实日增量（唯一不受缓存影响的真值） | 高，最适合做基准 |
| USN journal | `fsutil usn readjournal C: csv` 全量导出（363,787 条 / 28 h；D: 385,133 条 / 4 天） | 每个文件的 create/rename/data-overwrite 次数与间隔分布 → 直接点名元凶 | 高，最适合归因 |
| psutil | `disk_io_counters` 两次采样 | 全盘 write/read MB/s 瞬时值 | 中，用于量级闭环 |
| 目录净增量 | `getsize` 前后差 | **会漏掉原子覆盖写**（旧 7.73 MB 释放、新 7.73 MB 建立，净值 872 字节） | 低，仅作对照 |

关键陷阱（本次的教科书实例）：`agents.json` 60 秒净增 872 字节，按大小/mtime 扫描「什么都没写」，实际每 2.5 秒重写 7.73 MB。**覆盖写只能靠 USN（create/rename 记录）或 ETW 看出来。**

理论 26,727 × 7.73 MB = 214 GB，同期 NAND 只增 45 GB，差 4.7 倍 —— `json.dump` 后没有 `fsync`，大量重写落在 page cache 被后续覆盖写吞掉。**所以「降频」的实际收益按 1–2 GB/h 起步估，不是 11 GB/h 一次清零。**

## 为什么任务管理器里 System 显得高磁盘

`System`（PID 4）本进程 `IO Write` 中位 40 KB/s、`IO Read` 恒 0；同刻 `PhysicalDisk(_Total)` 是 `% Disk Time 1.81%` / `% Idle Time 98.16%` / `Avg. Disk Queue Length 0.02` —— 盘基本闲。54 小时 `io-trace.csv` 里 System 进 top3 次数 = 0。

那个「System ~10 MB/s」是任务管理器性能页的**活动时间百分比**曲线（延迟驱动）：火绒 `HipsDaemon` 拦每个写，`Avg. Disk sec/Write` 7.7 ms ⇒ 百分比冲顶。**它是延迟指标，不是带宽。**

## 三档缓解与取舍

| | 改什么 | 写入量 | 副作用 | 工作量 |
|---|---|---|---|---|
| **A 降频** | `server.mjs:385` 的 `2500` → `15000`（并同步更新其注释） | 11 → 1.8 GB/h（-84%） | 大屏拓扑最多滞后 15 s；`broadcast('topo')` 挂同一 tick，刷新同步变慢 | 1 行 |
| **B 内容未变不写** | 输出层复用已有的 `signature(path)`（`extract_agents.py:193`，append-only 故 size+mtime 足够），存 `agents.sig`，一致则直接 `sys.exit(0)` | 无新 tool call 时 0 字节 | 无 | ~12 行 |
| **C 换存储** | SQLite 定点更新 / append-only JSONL | 只写增量 | 要改 dashboard 的 refetch 路径（现为整包 ~6 MB + 35 ms parse） | 半天 |

推荐 **A 先上、B 是正解、C 不需要**（单用户、数据量小、要文本可读 ⇒ 结论是改频率而不是换存储）。

不受影响：数据完整性（全量重建 + `os.replace` 原子替换，任何时刻文件完整，这个设计是对的，别动）、dashboard 正确性（每次都是完整快照）。
受影响：画面新鲜度、CPU（每 2.5 s spawn 一个跑 0.5 s 的 Python，长期占 ~20% 一个核 —— 这项收益其实比磁盘大）、`agents.cache.pkl` 的价值（降频后命中率更高）。

**SSD 寿命不是理由**：Kingston `OM8TAP41024K1-A00` 已写 25.17 TB，按 OEM 典型 336 TBW 算用了 7.5%；35 GB/天 ⇒ 每年 12.8 TB ⇒ 还能写 25 年。真正值得管的是发热、风扇和那 20% 的核。

## 社区口径（不是「全都不这么写」，而是原子写留、全量重写去掉）

- 原子写（tmp + `os.replace`）本身就是标准做法（odysseus `core/atomic_io.py` 注释：plain `open("w")+json.dump` 在 kill -9/power loss 时会产生截断文件）。
- 「每次 append 就全量重写」被当 perf bug 记录（JetBrains youtrackdb `issue-perf-store-cache-full-rewrite.md`：已做增量 tail-read，却仍重写整个 map —— 与本处结构相同）。
- 单个大 `agents.json` 被多个 action 写 = 公认的 God Object 反模式；但同串讨论也有人坚持 JSON 的 git-diffability 值这个钱，**取舍真实存在**。
- dsh 官方口径（`packages/storage/storage-sqlite/README.zh.md`）：SQLite 适合「高频定点写入」，需要纯文本可读时选 JSON 后端 —— 现状踩在两者交叉点，给了 JSON 的形态却不该给 JSON 的频率。
- 务实派：单用户、小数据、要从程序外改 ⇒ status.json；要跨工作复杂查询或多进程并发写 ⇒ 才上 SQLite。本场景是前者。

## 本次踩到并确认的工具坑

- `wpr -start FileIO` 出的 ETL 有 1 GB，`tracerpt` 只解出 423 行（Kernel-File manifest 解析不出）—— 这条路在这台机器上不通。
- `fsutil usn readjournal ... startusn=` 一律 Error 87，必须全量导出再过滤。
- `\Cache\Read Aheads/sec` 恒 0（NT4 老计数器，现代内核不更新）。
- procmon 抓取产物失踪：`~/.dsh-lab/logs/*.pml`、`procmon.csv` 均不存在（仅留有 `procmon.zip`，解包时曾报 Error 5: Access is denied）。
- 交接纠错：plan 里写的 `smart-history.csv` 不存在（`~/.dsh-lab/logs/` 只有 `io-trace.csv`）；`~/.dsh/PLAN.d/` 下没有该任务的目录，前序 plan 说的 `archive.md` 是空的。

## 相关

- 承接 [fluxscope：extract 增量缓存 15.1s→0.3s](06b2165d-4459-4fc5-808b-8e5e84b69d37) —— `signature()` 与可交换合并算子就来自那次改造，本方案的 B 档是同一个工具第二次被用。
- 拓扑与选样：[fluxscope v10–v11 WebGL2 环形拓扑](9996766a-350e-47fe-b820-c142820d52f8)。
- 同类归因范式（单文件日志 churn 主导磁盘写）：[Minecraft journeymap.log 25.36 GiB](d3928ecf-83d7-41a1-81bc-0fb8b52b0101)。
