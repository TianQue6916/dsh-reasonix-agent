---
id: "9e508f90-acb2-475c-bc61-e73c1f4fd5dd"
title: "2026-12-06 切断 reasonix 依赖 + 二轮磁盘回收：memory 迁入 ~/.dsh、故宫管线数据删 10.49 GB、D:\\mcopt 旧副本回收 13.44 GB"
description: "双机执行记录与证据：reasonix/memory → ~/.dsh/memory 的 8 处代码点（含 env 改名 DSH_MEMORY_ROOT 与 SCOPE_ONLY 防灌入）、故宫 Minecraft 数据删除而工具链保留的验收口径、D:\\mcopt 旧副本判定与移植删除流程、install-mca.ps1 替换/修日志路径、遗留的 mnemon.cmd 硬编码问题。承接 a3498cfb。"
status: "active"
created_at: "2026-12-06T10:56:14.311Z"
updated_at: "2026-12-06T10:56:14.311Z"
content_hash: "156d6e525ceec5ff14d85b9bc12454cc6964570860abb0e6e9e8d1d2abab4f70"
source_paths:
  - ".dsh/.agent-presets/anchored-standard/memory.mjs"
  - ".dsh/storages/tools/memory-to-mnemon.py"
  - ".dsh/storages/tools/sync_dsh.py"
session_ids:
  - "25229707-dcd2-4d57-b233-735ae4e3fb98"
memory_body_ids:
  []
---

# 2026-12-06：切断 reasonix 依赖 + 二轮磁盘回收

**性质**：双机（Windows `win-jiuquan` / Linux `linux-tianque`）执行记录 + 独立验收证据 + 遗留 handoff。
**承接**：`a3498cfb-c01e-4f44-8e4a-19f5f622e86a`（reasonix 沉积层盘点：dsh 只依赖 memory / global-workspace / ai-skills 三处，其余 ≈23.6 GB 为冻结沉积）、`ec78a1d0-3d09-481b-8393-d4467e989e67`（C→D 搬迁 19.5 GB、junction 套回、reasonix 源未收尾）、`ad6d091a-eaaf-4b78-8754-117b96d23c74`（C 盘 WizTree 审计口径）。

## A. memory 从 reasonix 迁到 `~/.dsh/memory`（已双机完成）

用户的判定条件是「dsh 彻底不再依赖一个名字叫 reasonix 的目录」。

| 项 | Windows | Linux |
|---|---|---|
| `~/.dsh/memory` 实体 | 552 文件 / 528 md | 755 文件 / 575 md |
| `~/.reasonix/memory` | **不存在** | **不存在** |
| `%APPDATA%\reasonix\memory` | **不存在** | — |
| `sync_dsh.py` md5 | `8a8bddca91e49ce5cea003ff20ffb34e` | 同 |

共改 **8 个代码点**。两个不显然的点：

1. **环境变量名也必须换**：`.dsh/.agent-presets/anchored-standard/memory.mjs:35-36` 把 `DSH_REASONIX_MEMORY` 改成 `DSH_MEMORY_ROOT`，默认值 `~/.dsh/memory`。只改默认路径不改变量名不够 —— 代码优先读 env，有地方设了就永远走旧路径。已确认全仓 `.mjs/.yml/.json/.ps1/.py` 无任何地方设置它。
2. **corpus scope 不能指到根**：`reasonix-root` scope 改指 `~/.dsh` 后，`AGENTS.md` 与 `PLAN.md` 正躺在根目录，`discover_scopes` 会把整目录 `.md` 当 fact 灌进 mnemon，而 `PLAN.md` 每个会话都在变 = 每天重喂。修法是 `SCOPE_ONLY = {"reasonix-root": {"REASONIX.md"}}` 白名单；已用 `mnemon-sync-state.json` 的 498 个 key 验证两者不在其中。

**验收（脚本实跑，非子代理描述）**：`memory-index-heal.mjs` → `扫描 476 个 fact，未被索引 0，索引已完整`。

**未完成验证**：`memory.mjs` 是 ESM，进行中的会话仍持有旧模块副本；需开新会话跑 `memory_search("bili 备份")` 命中才算端到端通过。

## B. 故宫 Minecraft 管线数据：数据删、工具链留

| 删除 | 10.486 GB / 883 文件 |
|---|---|
| `fg\out\mca` / `mca_d2` / `mca_d3` | 270 + 272 + 272 个 region |
| `gugong_s86*.npz` | 各 1.78 GB（全量 md5 验证互不重复） |
| `gugong_*.nbt` 各档蓝图 | 65 个 |
| `work.npz` + `work\` | 1.437 亿方块坐标 |

保留并逐项验收：31 个 `.py`、`README.md`（134 行说明书）、`height_probe.nbt`、`worldheight512\`、`mca_manifest.txt`、`forbidden_city.obj`（203 MB 源模型）。

删除安全判据：`reparse point` 全 False（5 个顶层 + 65 个文件逐个 + 4 目录递归内部），确认 `mcopt` junction 与 D 盘真身未被穿透删除。

## C. `D:\mcopt` 旧副本 13.44 GB 回收

**判定它是旧副本的证据**（不是靠目录名或直觉）：

- `C:\Users\27063\mcopt` 这个 junction 指向 `D:\80-系统\mcopt`（活跃版），不是 `D:\mcopt`。
- mtime：`D:\mcopt` 最新 2026-11-12 00:14；`D:\80-系统\mcopt` 最新 2026-12-06 03:22（`gc.log`）。
- 33 个 `.py` 中 31 个与活跃版 **md5 完全相同**，只有 `kiss.py`、`ridge.py` 是活跃版缺的；反向「80-系统 独有 py」= 0。
- 计划任务 / `AGENTS.md` / `storages/tools` 脚本引用数 **0**。
- 两者都是实体目录，不是 junction。

**执行顺序（先搬后删，不是整份覆盖）**：把 `kiss.py`（正脊「正吻」，含太和殿正吻高 3.40 m / 宽 2.68 m / 厚 0.32 m / 重 4.3 t / 13 块分件 / 「二样」琉璃的实测换算）与 `ridge.py`（高度场山脊检测，注释记录「不用每栋最高一圈」的理由：故宫 20+ 栋密集院落 2D 连通分量会糊成一片）搬进活跃版并核 md5；子代理另外补了 6 个 `gugong_s*.json`（各档 scale 的每块偏移与 tile 切分参数，活跃版缺失，占空间为零）。`py` 数 31 → 33，随后删旧副本。

**`install-mca.ps1` 被旧版替换**（子代理判断，主 agent 复核认可）：旧版 mtime 更晚（11-12 00:14 vs 11-11 23:27）、有 `-Version` 参数化、用 size 比对而非 mtime、用 `throw` 而非静默 `exit 0`。替换后修掉一处自己造成的问题：第 10 行日志路径原指向 `.dsh\scratch\gugong`（上一轮已删，`Start-Transcript` 会直接失败），改为 `.dsh\.learn\run\` 并自动建目录；实跑得到 `FAILED: source not found: D:\80-系统\mcopt\fg\out\mca_d5`（正确的业务失败），日志确认落到新位置。

## D. 遗留 / 待确认

- `install-mca.ps1` 默认 `-Version 'mca_d5'`，而 `mca_d5`/`mca_d3`/`mca` 三个目录都已删除 ⇒ 脚本**暂时没有数据源**，需先用 `batch_mca.py` 重新生成 `.mca`。不改默认值是刻意的（改了等于伪造一个不存在的默认档）。
- Linux 上 `memory-to-mnemon.py` 报 `rc=127 /bin/sh: 1: mnemon.cmd: not found`：`MNEMON_BIN` 未设，fallback 硬编码 Windows 的 `mnemon.cmd`。用迁移前备份对比确认**迁移之前既有**，非本次引入；未修，属另一个问题。
- D 盘完整盘查清单（米哈游 142 GB、MINECRAFT 86 GB、miniconda 13.85 GB 等）待用户逐项拍板，不擅自删。

## E. 盘位

| 盘 | 现在 | 起点 | 净回收 |
|---|---|---|---|
| C: | 86.26 GB | 60.39 GB | **+25.87 GB** |
| D: | 188.46 GB | 164.37 GB | **+24.09 GB**（10.49 故宫 + 13.44 mcopt 旧副本） |

## 方法论坑（可复用）

- `Copy-Item` 保留源 mtime ⇒ 任何「按最近 N 分钟判断是否写入成功」的校验都无效，必须比对 size（脚本注释已记为「坑 #7」）。
- 判断「某目录是不是另一处的副本」：junction/link 指向 + mtime + 全量 md5 抽样 + 引用计数，四项齐了才删；同目录名（`mcopt` 两处）和同设备名（Tailscale 的 `tianque` 其实是 Windows）都不能当身份。
- `sync_dsh.py` 是纯并集（只增不减、size 相同即判 same）：单侧删除不传播，结构性删除必须双机各做一遍。
