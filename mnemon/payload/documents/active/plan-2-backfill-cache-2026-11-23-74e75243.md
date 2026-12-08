---
id: "74e75243-a50e-43a4-ba76-26ade0e07db0"
title: "plan 骨架「环境 2 行」对老会话的 backfill 修法 + 注入频率的 cache 代价实测纠正（2026-11-23）"
description: "2026-11-23 续做：为什么老会话看不到 plan 骨架里的环境 2 行（flag:'wx' 只新建写一次 / system prompt 只在会话开头组装）、backfillEnvLines 的幂等补写设计、函数级与真 cordis 会话双路径验收证据，以及用 acp_cache 实测（141 req、命中 97.6%、mid-history 断裂 0 次）证伪「每次挪动注入就全量重算」并给出「不改」的结论。承接 7898795f / 0bb2e36f。"
status: "active"
created_at: "2026-11-23T11:12:35.282Z"
updated_at: "2026-11-23T11:12:35.282Z"
content_hash: "3ce9fc53e96fdbc42011a3d83dd7ee1799f6e5b695398b49906c00428200ed10"
source_paths:
  - ".agent-presets/anchored-standard/plan-anchor.mjs"
  - ".agent-presets/anchored-standard/device-context.mjs"
  - "profiles/headless/cordis.patch.yml"
session_ids:
  - "3a606bbd-0a7d-40cd-be80-e6e6f6d230f1"
memory_body_ids:
  []
---

# plan 骨架 backfill 与注入频率的 cache 代价（2026-11-23 续做）

**承接**：`7898795f-0e50-471b-862d-748f6ad24cd8`（2026-11-23 提示注入频率纪律：device-anchor 位置刷新 / plan 骨架只放 2 行指针的理由）、`0bb2e36f-ef0d-4ea1-b110-bc7f0e68eed8`（2026-10-16 plan-anchor `skipIdentical` 修复 prefix cache）。
本文只补那两份之后的新事实：**老会话为什么等不到骨架更新、怎么补、以及"挪位置"到底值多少钱**。

## 1. 现象与三处根因

18:45–18:50 那轮（commit `2ebf2365` / `70053da1` / `416ac293`）已把「环境（系统段）」2 行写进 `sessionTemplate`，但用户在自己会话里看不到。三处独立原因，都可实测：

1. **`flag: 'wx'` 只在新会话写一次**：`ensureSessionPlan` 建骨架用 `writeFileSync(..., { flag: 'wx' })`，撞 `EEXIST` 就什么都不做 ⇒ 老会话的 `plans/<id>.md` 永远等不到模板更新。这是用户看自己 plan 没有那 2 行的直接原因。
2. **system prompt 只在会话开头组装一次**：同一会话的两条 `system/message` 长度不同（turn=1 step=1 `len=12932` 不含 `## 你的工作范围`；turn=7 step=1 `len=16268` 含该块 1 次、`### 你的分工` 1 次、`改动 = 双机各一份` 1 次）。即：**重启后确实生效了**，但界面上从 turn 1 起的旧版本仍在 history 里，模型读 history 看到的是旧版。
3. **原 2 行写的是事实不是指针**：塞了 `ssh tianque` / `ssh tqjq` 这类具体别名，正是"放全文"而不是"放指针"。

## 2. 修法：`backfillEnvLines(file)`

`.agent-presets/anchored-standard/plan-anchor.mjs`：

- `ensureSessionPlan` 撞 `EEXIST`（文件已存在）时调用一次 `backfillEnvLines(file)`。
- 幂等：认 `ENV_MARK` 标记，已写过直接 `return false`。
- 落位：插在**第一个 `## ` 之前**（即元信息区末尾），不碰用户写的正文。
- 整段 `try/catch` 吞掉异常 ⇒ 补写失败不影响会话（fail-open，与注入主路径的 fail-closed 策略相反且刻意）。
- 2 行内容改为指针版：
  - `- **环境（系统段，勿删勿改）**：本机 = Windows 天阙九泉（win-jiuquan）；对端可达，但**必须显式 ssh**。`
  - `- 指针（只放指针不放全文）：拓扑 / 通道 / 不共享清单 → system prompt 的 ## 你的工作范围 块（源 ~/.dsh/.agent-presets/anchored-standard/device-context.mjs）；操作层约定 → ~/.dsh/AGENTS.md 的「双机」一节。不显式 ssh 的动作算本机执行，改动双机各一份。`

## 3. 双路径验收证据

| 路径 | 覆盖谁 | 证据 |
|---|---|---|
| `sessionTemplate` 建骨架 | 新会话 | 真 cordis 会话生成的 plan 第 11–12 行即那 2 行；`grep -c` 两个标记各 `1` |
| `backfillEnvLines` | 老会话 | 同一文件连调两次返回 `true` / `false`（幂等）；本会话 plan 注入里可见 |

- **函数级 probe**：`ensureSessionPlan({}, { sessionId: 'session-probe-…', cwd: 'C:/Users/27063' })` → 新文件前 13 行含 11–12 行；同次运行断言 `has ENV mark: true` / `same path: true`（同 session id 同路径）/ `用户笔记仍在: true`（`wx` 不覆盖）/ `env 行没有重复: true`（幂等）/ `清理: true`。
- **真会话级**：headless profile 没挂 plan-anchor（`grep -c plan-anchor profiles/headless/cordis.patch.yml` → `0`），用 overlay 叠上 `plan-anchor` + `device-context` 两 row，跑 `dsh --profile headless --patch <overlay> "只回答一个词：ok"`；stderr 打出 `[device-context] loaded platform=win32` / `injected block (3336 chars)`，`plans/` 自动多出文件且自带那 2 行 ⇒ 新会话不需要 backfill。
- **收尾**：probe plan / overlay / probe 脚本全删，`ls plans/*.md | wc -l` 回到 `927`。
- **双机**：两侧 md5 一致 `9275deefe56a237f998d8576cbaf9dcc`（Windows 与 `/home/tianque/.dsh/...`），Linux 侧 `node --check` 通过。

## 4. cache 代价：实测推翻"挪位置 = 每次大额 miss"

曾在对话里把"每次挪动注入后，它之后的历史全部失去 cache"说得像常态，随后被本会话 `acp_cache` 报告推翻：

```
141 requests
total input 28.36M tok / total cached 27.67M tok → hit 97.6%  HEALTHY
miss 689.6K = 新内容 372.5K + 重启重付 307.5K + 未归因 9.6K
  （307.5K 来自 #118 18:52:57 桌面重启，与注入无关）
BODY STABILITY: 139 pair(s) · 0 byte-identical · 139 diverged
  divergence class: head 0 · tail-append 0 · mid-history 0 · tail(params/notes) 139
  "shared history bytes untouched"
```

决定性的是 **`mid-history` 断裂 0 次**：百多次请求里从未出现"删掉历史中间消息导致后面全部重算"。全部差异在尾部。

机制表格（决定断不断的唯一变量是**删不删中间**）：

| 做法 | cache 影响 | 代价 |
|---|---|---|
| 每步尾部追加、不删旧 | 零影响 | 每步多付新增 token；几十步后堆几十份重复摘要 |
| 每步删旧 + 追加新（挪位置） | 从删除位置往后全部重算 | 一次大额 miss |
| 内容不变就完全不动 | 零 | 无 |
| 内容变了才删旧 + 重投 | 同上，仅在真变时付 | 只付改动步 |

现有三层插件（plan-anchor / device-context / thinking-anchor）都是「内容相同完全不动，变了才删旧+重投」，所以 `mid-history 0` 是该设计生效的证据，不是运气。

## 5. 结论与未做项

- **不改**：不要改成"每步删旧+追加"（真会每步付 prefix 重算）；也不要"每步纯追加永不删"（74 步会堆 ≈37 KB 重复摘要，且重复摘要是 distractor——Context Rot 实验里单个 distractor 就掉分）。
- **device-anchor 的 `STEP_REFRESH_GAP = 20` 不是 bug**：它是"挪位置代价 vs 重复摘要堆积"的权衡值；按实测把它调小到 10 也不会造成 cache 灾难，但收益低。
- 真正值得花的钱只有一处：**`<device-anchor>` 与 plan 里那 2 行功能重叠**（都在说"本机是哪台"）。若要精简，删 device-anchor 中重复的那两行、只留"你是主对话/子 agent（第几层）"更划算 —— 这是省 token，不是救 cache，优先级不高。

## 相关源文件

- `.agent-presets/anchored-standard/plan-anchor.mjs`（`sessionTemplate` / `plansDir` / `sessionPlanPath` / `SAFE_SESSION_ID` / `backfillEnvLines` / `agent/pre-step` / `system-prompt/assemble`）
- `.agent-presets/anchored-standard/device-context.mjs`
- `profiles/headless/cordis.patch.yml`（未挂 plan-anchor）
