---
id: "6b4e4352-1011-4be7-aa2a-c5fb1b1a5d11"
title: "~/.dsh 卫生审计（2026-11-16）：GitHub 备份仓 robocopy 只增不删的真因、插件裁剪的调用日志证据法、压缩插件分层"
description: "一轮 ~/.dsh 治理的可复用结论：备份仓「推送成功但仓里看不出变化」根因是 robocopy /E 只增不删及 Remove-Stale 修法；用 logs/tool-calls.jsonl 分三类（有工具/纯 UI/纯注入）裁插件的判据与不裁理由；dsh-headroom 压工具输出、billion-context 压会话历史块是分层而非重复；dsh-context 面板数字不可信（issue #2837）。"
status: "active"
created_at: "2026-11-16T09:06:00.659Z"
updated_at: "2026-11-16T09:06:00.659Z"
content_hash: "53b137c826a650a5d06e8935c47772ad21f8302d0acda0fe9c613074ec27c3a3"
source_paths:
  - ".dsh/profiles/desktop/package.json"
  - ".dsh/profiles/web/package.json"
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/logs/tool-calls.jsonl"
session_ids:
  - "5c65e28c-2f00-44c1-b732-9a44361f1ac4"
memory_body_ids:
  []
---

# ~/.dsh 卫生审计（2026-11-16）

维护性盘点的一轮结论。目的是记录**判断依据**，不是记录删了哪些文件（那些是一次性进度，已过时）。

## 1. 备份仓「推送成功但仓里看不出变化」的真因

**症状**：`git push` 每次 rc=0，commit sha 也在变，但从 GitHub API 看 `dsh/skills` 仍是 100 个目录——本地早已裁到 32 个。用户视角就是「只多了几个新文件，旧的一个没走」。

**根因**：`backup-to-github.ps1` 用 `robocopy /E` 同步。`/E` 只复制缺失文件，**从不删除目标端多出的文件**。源删了，仓里永远留着。

**取证方式（关键）**：不要用本地状态自证。直接拉公网：

- `https://api.github.com/repos/<owner>/<repo>/commits` — 核对推送时间线
- `https://api.github.com/repos/<owner>/<repo>/contents/<path>` — 数目录项数

**修法**：给备份脚本加 `Remove-Stale` 镜像纠偏，判据是「源里完全不存在」才删；被 robocopy 的 XD/XF 排除规则挡住、但源里仍然存在的，一律保留（否则会把有意排除的目录误删）。修复后一轮即删除 859 个陈旧文件。

> 教训：镜像同步工具的「成功」只保证不丢文件，不保证目标不脏。任何 `robocopy /E`、`rsync` 无 `--delete`、`cp -r` 式备份都有这个盲区。

## 2. 插件裁剪的判据：先分类，再谈删

插件清单来源：`~/.dsh/profiles/{desktop,web,headless}/package.json`，物化在各自 `node_modules`。是否「在用」用 `~/.dsh/logs/tool-calls.jsonl` 统计（该轮样本 29788 次调用 / 63 个工具；注意该文件是追加日志，会随使用增长）。

三类，处置完全不同：

| 类型 | 识别 | 处置 |
|---|---|---|
| 暴露工具的 | 能在 tool-calls 里按工具名计数 | 可实证：0 次且与他人功能重叠才删 |
| 纯 UI / 面板 | 无 tool，只渲染界面 | **不删**——不耗 token，删了只损失能力 |
| 纯注入（hook / patch） | 无 tool，日志里无痕 | **最不该盲删**——等于拆看不见的保险丝；只能靠「关一周对比故障率」验证 |

该轮据此只删了三类里的「0 调用 + 功能重叠」：`dsh-pilot`（CDP 浏览器，0 次，与 `dsh-computer-use-win` ≈100 次重叠）、`dsh-plugin-local-search`（0 次）、`@weibaohui/dsh-smart-title`（每轮对话后跑一次 LLM 摘要改标题，**纯 token 成本**）。结果 desktop 17→15、web 15→13、headless 2→1。

**两个操作陷阱**：

1. 删 `package.json` 依赖后 `node_modules` 可能留下 **dangling junction/symlink**（该轮 `node_modules/@weibaohui` 为 LinkType 空、TargetExists=False）。要显式检查 `LinkType` + `TargetExists`，别只看目录还在不在。
2. 改 `package.json` 后必须 **重启 dsh 进程**才生效，开新会话无效。

## 3. 上下文压缩：headroom 与 billion-context 是分层，不是二选一

曾经的误判是「两个压缩插件同时装着，同一段历史会被压两遍」。查证后否定：

| | 挂载点 | 压什么 | 可逆性 |
|---|---|---|---|
| `dsh-headroom` | `tools/post-execute`（工具结果物化前） | 工具输出：JSON 透视 `_keys/_rows`、grep 按文件折叠、日志重复行折叠、表格留首尾 | CCR store，`headroom_retrieve(id)` 逐字节取回 |
| `billion-context` | agent loop 的 seq 范围 | 会话历史块：模型主动调 `compress`，分层蒸馏 tier 2/3 | `decompress` + `search_context` 回查 |

一个是管道加压，一个是档案压缩，社区里本就是常见搭配。**两者都留。**

**真正的冲突在别处**：`billion-context` vs dsh 原生自动压缩。本机已各自处理——desktop 侧原生 `compaction-basic` 设 `auto: false`（`.dsh/profiles/desktop/cordis.patch.yml`，约 :713）；web 侧用 `bili-compaction-gate` 的 passthrough 顶掉 gate，使宿主 compaction-basic 正常加载（代价是 `biliBasicCompactionPolicy` 服务消失，standard/ptc/minimal preset 会 pending，本机只用 anchored-standard 故不受影响；回滚方式见该文件注释）。

**`dsh-context` 面板数字不可信**：上游 issue #2837 说明该面板识别不到 BC 的压缩，会显示未压缩的原始上下文量，用户看到「1M 上下文」属于误报，实际压缩正常。面板本身不耗 token，故保留，但读数不能作为决策依据。相关：`dsh-compaction-heuristic-vs-contextpressure-usag-55267ea6`（55267ea6）记录了同类「两套口径算同一个词」。

## 4. Windows 计划任务的死项判据

无需运行历史也能判死的三种：

- 一次性任务且启动时间已过（如升级/重启类，早跑完却仍是 Ready）
- `Disabled` 状态
- **无触发器且从未运行**（`schtasks /query /xml` 里 `<Triggers>` 为空）

另有两种需要人工看：无触发器但曾被终止（`rc=3221225786`）；以及「一次性任务却被反复重建」（说明有别的机制在造它，先找源头）。

处置顺序：先 `schtasks /query /xml` 导出留档，再 `/delete`；SYSTEM 身份的任务会「拒绝访问」，必须提权删除。

## 未闭环

- 上下文压缩「留一个」的实测（`acp_cache` 命中率 / token 对比）未做，结论上不成立该实验：见 §3，两者分层不冲突。
- `scratch/gugong` 7.9 G（故宫 Minecraft 地形 `.npz`，项目已归档进 `PLAN.d/gugong-minecraft/`）、`edge-aigc` 746 M、`tmp-probe` 615 M 的去留未定，等用户决定。
