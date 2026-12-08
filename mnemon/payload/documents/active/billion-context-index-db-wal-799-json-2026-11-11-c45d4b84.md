---
id: "c45d4b84-c226-4f7e-9e7b-9107354671c6"
title: "billion-context 存储层磁盘写入定位：index.db-wal 799 次/秒、两个 JSON 全量原子写（2026-11-11"
description: "2026-11-11 实测定位「NAND 55 GB/天」的主因：billion-context 插件统一存储（1 GB index.db + 8 MB WAL 反复截断 + session-order/prefix-affinity 全量 JSON 原子写）占应用层写入 95%，含 Procmon/USN 测量方法、三个 storage.* 旋钮与风险、以及应用层 8.4 MB/s 与 NAND 55 GB/天 13 倍差距的解释。承接 edge-aigc/微软管家等小项排查。"
status: "active"
created_at: "2026-11-10T18:16:27.565Z"
updated_at: "2026-11-10T18:16:27.565Z"
content_hash: "2045517f6e5e7728b9a9e874ab51f63cbeacbdc3339e7465a617d30dbd2ad9e4"
source_paths:
  - ".dsh-lab/logs/w.csv"
  - ".dsh-lab/logs/w.pml"
  - ".local/share/billion-context/sessions/index.db"
  - ".local/state/billion-context/session-order.json"
  - ".local/state/billion-context/prefix-affinity.json"
  - ".config/billion-context/billion-context.json"
  - ".dsh/profiles/desktop/node_modules/billion-context"
session_ids:
  - "3a519867-d43c-4cbe-a2f1-f2369e5ffa19"
memory_body_ids:
  []
---

# billion-context 存储层写入定位（2026-11-11）

## 背景与问题

起点是「SSD 写入 55 GB/天，寿命在烧」。先排查的是零散小项（见文末「已被排除的小项」），用户明确否掉：**「这都是小玩意，先找大头」**。所以这一轮改成按「谁在写、写得是否重复」做全量取证，而不是继续逐文件优化。

## 测量方法（可复用）

1. **USN journal 全量导出**：C 盘 319,122 行 / 72 MB，D 盘 352,654 行 / 79 MB，耗时 135 s。
   按 `Reason` 取写入类：C 176,323 条、D 226,327 条。适合「次数/频次」排序（能抓到 journal、shm、tmp 这类高频小写），但不能给字节数。
2. **Procmon 45 秒抓取**（`w.pml` 1.47 GB → 导出 `w.csv` 365 MB / 2,259,263 行），只聚合 `Operation=WriteFile` 且带 `Length` 的事件（240,948 条），按进程和路径求和。
   - 陷阱一：**`w.pml` 自己占了 1369 MB / 5815 次**，必须第一个剔除。
   - 陷阱二：`\Device\NamedPipe\LOCAL\mojo.*` 530 MB / 39,527 次是 Chromium IPC 管道，不是磁盘。
3. 两口径交叉：USN 给频次排名，Procmon 给字节归因。只靠其中一个都会误判。

## 结论：95% 落在一个插件

剔除 procmon 自身和 mojo 管道后，45 秒内的写入分布：

| 文件 | 45 s 写入 | 次数 | 速率 |
|---|---|---|---|
| `~/.local/share/billion-context/sessions/index.db-wal` | 105.5 MB | 35,966（**799 次/s**） | 2.34 MB/s |
| `~/.local/share/billion-context/sessions/index.db` | 98.9 MB | 16,074（357 次/s） | 2.20 MB/s |
| `~/.local/state/billion-context/session-order.json.tmp` | 79.8 MB | 50（每次 **1.6 MB 全量**） | 1.77 MB/s |
| `~/.local/state/billion-context/prefix-affinity.json.tmp` | 30.0 MB | 25（每次 **1.2 MB 全量**） | 0.67 MB/s |
| `sessions/openai/.tmp-127.0.0.1_*-11536-9xx` ×10 | ≈66 MB | 130 | 1.5 MB/s |

合计 ≈ 380 MB / 45 s ≈ **8.4 MB/s**。同期其他一切（`git.exe` 3.2 MB、`HipsDaemon` 2.2 MB、`python.exe` 1.6 MB、`$Mft` 6.2 MB、`$LogFile` 6.1 MB）都是零头。

按进程：`System` 1396 MB（58.3%，含文件系统元数据与 svchost 归集）、`DeepSeek Harness.exe` 552 MB（23.1%）、`node.exe` 434 MB（18.1%）。

## 体积账

```
~/.local/share/billion-context/   1.3 GB
    sessions/index.db             1042 MB   ← 单个 SQLite 库
    sessions/index.db-wal            8 MB
~/.local/state/billion-context/   382 MB
    session-order.json            8.37 MB
    prefix-affinity.json          3.14 MB
    bili.log                      4.74 MB
~/.local/                          3.5 GB 合计
```

插件位置：`~/.dsh/profiles/desktop/node_modules/billion-context`（v0.1.213，即上下文压缩插件 `bili`）。

## 机制（为什么写得这么多）

- `storage.walJournalSizeLimitBytes` 默认 **8388608**（8 MB），文档 `CONFIGURATION.md:207` 原文：每次完成的 checkpoint 会把 WAL 截断回这个尺寸；**值越大 truncate IO 越少，但稳态磁盘占用和崩溃重放尾巴更长**。磁盘上 `index.db-wal` 恰好 8,388,608 字节 —— 即「写满 8 MB → checkpoint → 截断」的循环，一秒约 800 轮，写的是同一批页。
- `session-order.json`（8.37 MB）与 `prefix-affinity.json`（3.14 MB）是**整文件原子写**（写 `.tmp` 再 rename），是 fluxscope `agents.json`（doc `5e82f656`）那个反模式的量级放大版。
- 1 GB 的 `index.db` 让每次 checkpoint 要刷的脏页本身就很重。

## 现有配置（一个 `storage.*` 都没有）

`~/.config/billion-context/billion-context.json` 只有默认值：

```json
{
  "providers": {},
  "compress": {
    "nudgeGrowthTokens": 150000,
    "preserveRecentTokens": 20000,
    "preserveRecentMessages": 10,
    "injectNudge": false,
    "maxContextLimit": "50%",
    "emergencyThresholdPercent": "90%"
  }
}
```

目录下已有 8 个 `.bak-*`（2026-10-16 ~ 2026-10-23 的历史改动备份）。

## 可动的三个旋钮（含代价）

| 旋钮 | 默认 | 建议 | 收益 | 代价 |
|---|---|---|---|---|
| `storage.walJournalSizeLimitBytes` | 8388608 | **67108864**（64 MB） | checkpoint 频率降到 1/8，WAL 写入 2.34 → ~0.3 MB/s | 多占 56 MB；崩溃恢复要重放更长 WAL |
| `storage.archiveAfterDays` | 365 | **30** + `bili storage gc --days 30 --vacuum full` | index.db 1 GB → 估 200–300 MB，脏页少一个量级 | 30 天未动的 session 被归档（tombstone 保留标签，restore 是一次 POST，内容不丢） |
| `storage.jsonWriter` | on | **不要动** | — | 关了 index.db 成唯一副本，文档明说全新索引靠 JSON envelope 重建 = 拆安全网 |

配套操作要点：
- `bili storage gc` 先加 `--dry-run` 看归档量；`POST /__bili/storage/gc?vacuum=full` 等价；新写入默认 `auto_vacuum=INCREMENTAL`。
- `archiveAfterDays=0` 关闭年龄清扫，但显式 gc 仍会跑。
- 配置**在 boot 时读取，热改必须重启** bili（挂在 dsh 进程内，需确认最优重启方式）。
- 那两个 JSON 原子写的频率**没有公开开关**（`CONFIGURATION.md` 里 grep 不到），只能给上游提 issue。

## 必须说清的测量落差

Procmon 量的是**应用层写入**：8.4 MB/s ≈ 727 GB/天，而 NAND 硬数据（`smartctl` Data Units Written）是 55 GB/天，差 13 倍。两个原因：
1. `index.db-wal` 仅 8 MB 却被写 105 MB —— 反复覆盖同一批页，page cache 只落最后一次；
2. 抓取的 45 秒处于活跃期（正在对话 + 跑命令），不代表全天。

因此**调 WAL 上限的合理预期是 55 GB/天 里的 20–30 GB/天，不是等比例的 8 倍**。这是目前唯一「量级正确 + 有官方旋钮 + 风险可控」的目标；其余所有项合计不到 5%。验证方式：改完观察 24 小时 `smartctl` 的 `Data Units Written` 增量，再决定是否做归档+`vacuum`。

## 已被排除的小项（记录以免重复排查）

- **`edge-aigc/` 进了 `.dsh` 的 git 索引**：746 MB / 3056 文件（Edge 运行时 profile：`.ort` 177 MB、`component_crx_cache` 163 MB、`widevinecdm.dll` 23 MB），全部处于 `A`（已暂存未提交），`git log -- edge-aigc` 为空 → 689 MB loose objects 是孤儿，`git gc --prune=now` 可直接回收且不损失历史；同时应在 `.gitignore` 补 `edge-aigc/`（现有 ignore 已含 `sessions/ cache/ logs/ tmp-probe/ attachments/`，唯独漏它）。收益确定但只影响「未来每次 `git add -A` 写 460 MB」，不解决 55 GB/天 的主体。
- **`MSPCManagerService.exe`（微软电脑管家）** 的 `disk_analysis.db-journal` 每 3.6 s 一次事务（USN 28,268 次）；可 `Set-Service 'PCManager Service Store' -StartupType Manual` + `Stop-Service`。其 `MSPCManagerCore.log` 4 MB 轮转已生效。
- **goat-gateway**：`gateway-2026-11-*.log` 37k append/天（D 盘单文件 22k–27k 次）、`state.json.*.tmp` 13k 创建/天 —— 需改 `gateway.mjs`，属独立工作量。
- 11-07 的 3.4 GB 写入（`HYP`/`HYPHelper`）+ C 盘 1.9 GB 的 `setup` 是装机/更新，不可优化。

## 关联文档

- `5e82f656-4a06-47bd-9109-f77385c7c4ed` — fluxscope `agents.json` 每 2.5 s 全量重写（同一个「全量原子写」反模式的小号案例 + procmon/tracerpt 工具陷阱）
- `2bb56d7b-7c23-4366-8755-e0a3df00fa56` — Kingston OM8TAP41024K1-A00 耐久性诊断（NAND 口径、1011 GiB/1% 换算、POH 失真）
- `d3928ecf-83d7-41a1-81bc-0fb8b52b0101` — Minecraft journeymap.log 25.36 GiB/会话（日志刷屏类）

## 未决问题

- 归档 + vacuum 的具体回收量（需 `--dry-run`）。
- 两个 JSON 全量写的上游开关 / issue。
- `index.db` 1042 MB 里究竟多少 session 超 30 天 —— 决定 `archiveAfterDays=30` 是否过于激进。
