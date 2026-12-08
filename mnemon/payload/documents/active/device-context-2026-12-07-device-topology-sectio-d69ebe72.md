---
id: "d69ebe72-2e59-4e72-85f9-fde0dc1514f4"
title: "device-context 2026-12-07：独立 device-topology section + nudge 放宽到 depth<3，以及「派发决策写进 plan 文件」的设计（实测 module 缓存使改动未生效）"
description: "2026-12-07 device-context 改用独立 deployment:device-topology section、nudge 放宽到 depth<3；实测证明模块被进程缓存导致新会话不生效（system prompt 仍 6012 字、nudge 0）；含 L1–L4 分层与「派发决策写入 plan 文件」的待实施设计。"
status: "active"
created_at: "2026-12-07T07:49:29.905Z"
updated_at: "2026-12-07T07:49:29.905Z"
content_hash: "d88a8c773d19653ac44c9cbf228c1f5a4d4c23b3360d6f2666b25d7cd89a3868"
source_paths:
  - ".dsh/.agent-presets/anchored-standard/device-context.mjs"
  - ".dsh/.agent-presets/anchored-standard/plan-anchor.mjs"
  - ".dsh/.learn/run/test-device-context.mjs"
  - ".dsh/plans"
session_ids:
  - "22fd0cdf-4632-4bd6-a508-6710272a5b00"
memory_body_ids:
  []
---

# device-context 2026-12-07 改动与派发决策设计

承前：
- `7c0fad1c-d5aa-4f68-8fdc-1879b5587123`（dispatch(depth) 分流与四道闸的实现交接）
- `4ce5bec6-ea9d-41a3-ac58-7b068be7d4df`（system prompt 注入对无 persona-prefix 的 preset 整块跳过）
- `7ffee013-e0cd-425c-9209-1bce9cc84239`（plan-anchor.mjs 实现交接）

## 本轮起因

用户两连问：①「仅仅是开头一段初始提示词的约束不够吧？」②「每一步提示词里有一个任务规划，能不能把派发决策写进任务文件（模型必须回答），变成任务规划的一部分，约束力会更强么？」

## 已实施的两处改动（`~/.dsh/.agent-presets/anchored-standard/device-context.mjs`）

1. **A1 独立 section**：拓扑块不再附加到 `deployment:persona-prefix`，改用 `TOPOLOGY_SECTION = 'deployment:device-topology'`（line 61），order `1`，紧跟 persona、早于 `PLAN_POLICY:500`。理由：`dsh-subagent` 会给每个 child 重写同名 persona section，共用名字会互相覆盖；幂等判据改为 `sections.some(name === TOPOLOGY_SECTION)`（line 369-371）。
2. **A2 nudge 放宽**：`dispatchNudge` 的 `if (depth !== 0 …)` 改为 `if (depth >= HARD_MAX_DEPTH …)`（line 259），使 depth 1–2 跑满 8 次调用也收到 `<dispatch-nudge>`，文案带当前层数与剩余层数（line 303-305）。

备份：`device-context.mjs.bak-20261207-pre-dispatch-fix`。曾出现 `PERSONA_PREFIX_SECTION has already been declared` 重复声明错误，已修。

## 关键实测：代码改对 ≠ 生效（module 级缓存）

离线 fake-ctx 全绿（`~/.dsh/.learn/run/test-device-context.mjs`）：

```
assemble depth=0/1/2/3 OK, sections= deployment:persona-prefix,deployment:device-topology
idempotence OK
nudge depth=0/1/2 OK
nudge depth=3 correctly suppressed (hard cap)
ALL PASS
```

但真实 spawn 的 probe 子代理（session `89ec8a07-6583-4e7e-a067-48ca2c54ffb1`，depth 1，`verify.py` 读数）：

```
system prompt chars: 6012          # 旧长度，不含「你的工作范围」「你的分工」
sys contains '还能往下派': False
dispatch-nudge msgs: 0
tool calls: {'bash': 9, 'dev_tool_search': 1, 'web_search': 1}
```

`host-stdio.log` 里 `[device-context] injected block (3341 chars)` 最近一次 07:15，改动在 07:37，之后无新记录 ⇒ **插件模块在 host 进程内被缓存，新会话不会重跑模块顶层**。此结论推翻了「改完开新会话就生效」的旧说法。生效条件：重启 `DeepSeek Harness.exe` 后开新会话（旧会话 system prompt 不重算）。

双机同步已做：md5 `40ba9aed2ac498c11002d2c513a8c14d`（Windows 与 `/home/tianque/.dsh/.agent-presets/anchored-standard/device-context.mjs` 一致），Linux 侧 `node --check` 通过。

## 分层判断：prompt 是必要不充分

| 层 | 机制 | 保什么 | 社区对应 |
|---|---|---|---|
| L1 | system prompt 声明门槛 | 模型**知道**规则 | hermes-agent 把 nesting 写进 child persona |
| L2 | nudge（跑满 N 次打断） | 模型**被提醒** | RavenClaude per-turn nudge counter |
| L3 | 门禁/撤权（工具层拦截） | 不派就过不去 | Claude Code 到 depth 上限撤 `Agent` 工具；kit depth≥2 strip `subagent` |
| L4 | 外部编排（workflow 脚本） | 拆分不归模型决定 | Anthropic research: orchestrator + 计划文件 |

A1+A2 只到 L2。L3 在 dsh 可行的做法：`depth < 3` 且本轮 tool call ≥ 8 且未派过 `subagent` 时拦截下一个非派活工具调用，返回 tool error 提示先拆或直调 `subagent`/`workflow`；`dsh-subagent` 自身用 `childCtx.tools.guard(...)` 做 structured-output 门禁，说明该 API 存在，待确认 preset 插件能否拿到同一注入点（估 ~1h）。代价是误伤单点任务，需放行 `read`/`glob` 等原子工具。L4 已有但未用：历史 278 次 subagent 全为手派，0 次 workflow。

## 待实施设计：派发决策写进 per-session plan 文件（L2.5）

前提（已核实）：`plan-anchor` 的 `subagents: 'own'` 是默认值，child 也有自己的 plan 文件（`~/.dsh/plans/349a8c97….md`、`89ec8a07….md` 均存在），因此同一问对 root 与 child 同时成立，无需两套机制。

模板段（**必须落在前 30 行**，否则每步重注入时被截掉，等于没写；建议放「目标」之后、「下一步」之前）：

```markdown
## 派发决策（改任务时必须回答；空着 = 未决策）

- 能否切成 ≥2 个独立可验收部分：是 / 否
- 若「否」：为什么拆不开（≥20 字，写清耦合点）
- 若「是」：
  | # | 子任务 | 派给谁 | 产出 / 验收 | 依赖 |
```

`plan-anchor.mjs` 增两条校验：
1. 每步 `agent/pre-step`：若无该段、或段内没有「是/否」→ 注入 50 字提醒，同文本只注入一次（幂等）。
2. 写了「是」但表格无 `done`/`已派` 且本轮 tool call ≥ 8 → 复用 `dispatchNudge`（条件从「没派过」改为「承诺了但没派」）。

两个必须修的退化点：
- **「否」太便宜**：必须强制写耦合点并校验长度/格式，提高敷衍成本。
- **位置退化**：段落在文件末尾会被 head-30 截断。

局限：模型仍可写「否」敷衍，但产生的数据可审计（「否」的比例、是否真拆不开）。这是 L2.5，不是硬约束。代价约 1h，双机同步，可继续用 fake-ctx 离线测。

实施顺序（用户待决定）：改模板 → 加校验 → 离线测 → 重启 → 用真实任务检查 plan 文件是否出现切分表。
