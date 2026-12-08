---
id: "c08ff0b2-8b52-42f7-9281-0e64dccd34bc"
title: "「记忆没被调用」根因与 learn persona 触发式检索改造（2026-11-15/16）：两套记忆机制、headless 盲区、--session-id 多轮验证"
description: "解释用户质疑「回答学术问题时看不到记忆调用迹象」的根因：自动注入 projection 与按需 memory_search 是两套机制；记录 learn preset 新增触发式检索规则、persona 压缩到 1978 chars 的实测证据、headless 工具面缺 memory_search 只能 fallback grep、以及 `dsh --profile headless --session-id` 多轮降维验证法。"
status: "active"
created_at: "2026-11-15T17:52:09.142Z"
updated_at: "2026-11-15T17:52:09.142Z"
content_hash: "98a13a48e3f880b92d1cade61e6b5621dbeb004eca1bb1b6299f311aa4c3e314"
source_paths:
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/.agent-presets/anchored-standard/memory.mjs"
  - ".dsh/.lab/learn-lab.patch.yml"
  - ".dsh/PLAN.d/dsh-learn-preset/archive.md"
session_ids:
  - "2c1b67b9-5e33-49f9-bb53-4b3357daf9c6"
memory_body_ids:
  []
---

# 「记忆没被调用」根因与 learn persona 触发式检索改造

## 用户问题与正确回答方向

用户问「我这么多记忆空间，为什么回答学术问题的时候我没有看到有调用的迹象」。
结论：**用户看到的「没有迹象」是对的，但不是记忆没生效，而是记忆分两套，只有自动注入那一套在每个 turn 都跑。**

| 层 | 内容 | 是否可见 |
|---|---|---|
| 自动注入 projection | `USER.md` / `MEMORY.md`，每轮以 `MNEMON RUNTIME MEMORY SNAPSHOT` 出现在对话顶部 | 不是工具调用 ⇒ 无「调用迹象」 |
| 按需检索 | `memory_search` / `memory_read` 扫 `~/.reasonix/memory/global/`（当时 393 个 .md）与 `~/.reasonix/memory/project/` | 有工具调用 |

第二套在讲 SVD / 凸优化 / 6.042J 的那些轮次**一次都没跑**，等于模型全靠预训练知识作答。实例：讲 SVD 时模型写「你已在 Strang 第 6 章用过 spectral theorem」——猜的；`学业进度-2026-09` 里明写 Strang 线代已完成，猜对了但无依据。

## 未触发的三个叠加原因

1. `learn` preset 的 persona 只写了「记卡点写 `.learn/gaps.md`」，**没写「讲之前查记忆库」**，是单向路。旁证：`~/.learn/gaps.md` 至今不存在（用户从未说过「没懂」），机制写了回路没通。
2. 模型默认判断「标准内容我自己会讲」，不觉得需要外部资料。
3. headless 工具面被收窄到少量工具，连 `memory_search` 都没有（独立问题）。

## 三个方案与选择

- **A 触发式检索（采纳）**：persona 加一行——涉及「他的具体课程进度 / 作业 / 旧笔记 / 以前问过的问题 / 他自己的项目」时先 `memory_search`，纯概念问题不查。
- B 每个学术问题都先检索：每次 +1–3 s，多数检索为空，且无关记忆干扰答案更难发现。
- C 只靠用户显式触发：等于维持现状。

选 A 的前提是**必须用可判定的题验**（此前一轮加三条规则，两条失效一条反噬）。验证题：「我大二上实分析讲到哪了？」——必须命中 `2026-大二上-课程与作业实况.md` 一类事实，若直接开讲实分析则 A 失败并回滚。

## 实测结果

- **意图层已通**：headless 跑验证题，reasoning 首句即「这是问他自己的课程进度，信息在本地某处（笔记 / 课程总结 / reasonix fact / PocketWiki）。需要先找」，并点名 reasonix fact。对比 SVD 那次零检索。
- **desktop 工具可用**：本会话直接调 `memory_search("大二上 实分析 课程 进度 作业")` → 命中 4/400，含 `学业进度-2026-09`（已完成 6.042J/CSAPP/6.006/Strang 线代；P0=6.431 概率论 + CS144；P1=Boyd 凸优化前 5 章 + Cover 信息论前 6 章；实分析 Thomson+Rudin 推进中）。
- **headless 硬盲区**：工具面仅 23 个（bash / pwsh / str_replace_editor / read / write / edit / glob / grep / skill / subagent / web_search / create_goal / mcp__goatquota__goat_quota …），**无 `memory_search`**；模型自述「工具列表里只有 bash、pwsh、str_replace_editor、goat_quota」，于是 fallback 用 `bash` + grep 全盘搜，真找到 `DS_实分析.md`（799 条对话记录，末次更新 2026-11-03）、`第二个天阙-大二上六个月学习战略-20260816.md`、`DS_课表周次整理.md`。**lab 局限，非产品缺陷**；查记忆这条只能验到「意图对」。

## persona 长度：退化线与安全线

- 加规则后 persona 曾到 2079 chars，超过此前观察到的退化线（2002 chars 时输出从 4.7K 暴涨到 16.5K 且结构散）。
- 压缩手段：删掉「查记忆」段里点名的 4 个 fact 名（`memory_search` 一搜就可见，写进 persona 是浪费），结构不动（硬约束 / 交付清单 8 项 / 查记忆 / 知识地图 / 其他）⇒ **1978 chars**，`查记忆: true`、rows 22/23。
- 判断：动作型规则（何时调什么工具）与输出格式要求风险性质不同，但仍以多轮实测复核结构是否变松。

## 多轮验证法（关键发现）

此前只有单轮验证手段。正确姿势：

```
dsh --profile headless --session-id session-<uuid> "这里没懂：…"     # 续用已持久化 Session
```

session id 取 `~/.dsh/sessions/--C-Users-27063--/` 下最新目录名；未知 id 会直接报错。多轮实测（SID `session-01b04fdb-0dea-4767-a8f6-def841c3353f`）：

- turn 1「什么是特征值？」→ 6.7K，答「线性变换在某个特定方向上产生的放大倍数」。
- turn 2「这里没懂：为什么特征值必须写成 `Av = λv` 这个形式？」→ 5.1K，**不重复原答案，先纠正提问框架**（「这是提问，不是定理」）、给出 eigen 德语词源、退到「共线」这一更底层直觉，并强调「同一条直线在代数里只有一种写法」。违禁 / 降维判据命中 0。⇒ 「降维重讲」铁律实测生效。

其余实测项：单轮 8 题（紧集 / √2 / Galois / float32 / DP / SVD / CLT / 进程线程）零违禁；真跑代码（float32 位模式 `0x3f800001`、进程线程真编译 C、SVD numpy 实测）；历史坐标（Eckart/Young/Golub/Kahan，Beltrami 1873）。

## 环境坑（复现时会踩）

- **lab overlay 相对路径失效**：`~/.agent-presets` 不存在 ⇒ overlay 里 `../../.agent-presets/anchored-standard/*.mjs` 解析到错误位置。解法不是在 lab 里造目录，而是往 `profiles/desktop/cordis.patch.yml`、`profiles/web/cordis.patch.yml` 各补最小 row（`tool-probe` / `preset-anchored-standard` / `preset-learn` / `mcp-goatquota` / `tm-usage-first` / `journal-hook`），再用 `--patch` 覆盖；overlay 刷新后 `查记忆: true | rows: 22`。
- **`--dump-config` 的节点结构**：不能直接 `L.config.plugins`（为 undefined，`TypeError: Cannot read properties of undefined (reading 'plugins')` 已实测）。导出对象的 config 是 list 根，须先定位含 `id/name/description/order/plugins` 的 entry 再取 `plugins`；`insert` 生效、改已存在 row 的 config 不生效（见文档 `45917384-f964-4658-a162-98ea335daeb9`）。
- **压缩 profile patch**：`dsh` 侧压缩 `profiles/{desktop,web}/cordis.patch.yml` 后需重新 `--patch` 起 lab，否则测的是旧合成结果。
- dsh 版本 `v0.2.1-rc.2` 高于上游测试覆盖的 `v0.2.0-rc.2`，压缩能力未验证，出现压缩冲突 / 历史丢失时回滚客户端。

## 相关文档

- `45917384-f964-4658-a162-98ea335daeb9` —— headless lab 回路、`insert` vs 改已有 row config、subagent 不继承 preset。
- `dd11fb13-3957-4f79-bf31-6aa5dd332cd3` —— learn preset 构建、分批减法、persona 替换、preset 静默失败机制。
- `7a4954ae-28b2-4180-bdb3-5d3d5cbc672f` —— persona prefix 条目三端注入点差异与验证链。
