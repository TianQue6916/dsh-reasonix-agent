---
id: "4497f59f-642d-4f1f-98ab-beafa80c5a20"
title: "dispatch-nudge 二轮改造（2026-12-09）：判据换到 turn/start + verdict 前缀闸门 + 升级质询"
description: "2026-12-09 对 anchored-standard device-context.mjs 的 dispatch-nudge 第三轮改造交接：用 3248 个 session 全量扫描证明「nudge 在 child 里 0 次触发」的根因是判据错位（turn/start 换成 session.log 切片后 child 触发率 0%→60%），并给出真实转化率（派活或写耦合点 31/56≈55%）；含社区五条依据、A（DECISION_PREFIX verdict 前缀接入控制流）+B（二级升级质询，非硬拦截）的实现与 13 例测试、双机同步 md5、以及未验证的 streaming 丢文本风险。承接 3cc8eba0 与 d69ebe72。"
status: "active"
created_at: "2026-12-08T16:32:44.398Z"
updated_at: "2026-12-08T16:32:44.398Z"
content_hash: "f74acfb1e1cd17587fbc55da862123a0dd2a29da8f29dc1b3bbe7c993741aca5"
source_paths:
  - ".dsh/.agent-presets/anchored-standard/device-context.mjs"
  - ".dsh/.learn/run/test-verdict-gate.mjs"
  - ".dsh/.learn/run/patch_verdict_gate.py"
  - ".dsh/plans"
session_ids:
  - "3150bf13-4398-43f7-98d2-c071f6dfeb0e"
memory_body_ids:
  []
---

# dispatch-nudge 二轮改造（2026-12-09）

承接 `3cc8eba0`（2026-11-27 判据反转 + pre-step nudge 首版）与 `d69ebe72`（2026-12-07 device-topology section，实测 module 缓存导致改动不生效）。本文只记录 12-09 这一轮：根因确诊、量化证据、社区依据、实现与未验证点。

## 1. 问题陈述（用户诉求）

用户要的原本是「大幅提高**派活**率」；上一轮改完之后怀疑设置没生效（"nudge 会每轮注入吗" 一类疑问）。因此先把「到底触发了几次」做成可数字化的判据，而不是靠读代码猜。

## 2. 全量扫描：把「有没有触发」变成硬数字

扫描对象是本机所有 session 日志（`nudge-scan.json`，592416 bytes，解析 3248 个 session）。

**关键指标不是「nudge 出现在哪个 session」，而是「nudge 是否出现在 child（delegationDepth>0）里」** —— 因为被派出去的活才是需要它判断「能不能再拆」的场合。

分界线取 2026-12-07 21:00（probe `d1e95430` 首次命中时刻，FIX = 1796648400000）：

| 指标 | 修复前 | 修复后 |
|---|---|---|
| session 数 | 3150 | 98 |
| 出现 `<dispatch-nudge>` | 6（0.2%） | 60（61.2%） |
| **child 里出现 nudge** | **0 / 1916** | **56 / 93（60.2%）** |
| 有 subagent 调用 | 80（2.5%） | 13（13.3%） |
| nudge→之后派活 | 4 | 12 |

逐日：`12-06 sess=27 nudge=1 child_nudge=0` → `12-07 sess=62 nudge=9 child_nudge=8` → `12-08 sess=86 nudge=52 child_nudge=48`。

**修复前 1916 个 child 里 nudge 出现 0 次**，这是机制确实死了的铁证。根因与 `d69ebe72` 记的一致：nudge 的历史判据让它实际上等于「永不触发」；换到 `session.log` 的 `turn/start` 切片后（本轮 `turn.slice(floor)`）才真正活。

> 教训（复用性强）：验证一个「提醒类」注入是否生效，**只看主对话不算**；必须按 `delegationDepth` 分层统计，且判据要精确到「child 里出现次数」。

## 3. 但转化率只到一半 —— 必须直说的部分

98 个修复后 session 中：

- 收到 nudge 后**真的派了活**：16（24%）
- child 收到 nudge 后未派活：47
- 其中写了「为什么拆不开」：22
- **既没派、也没写理由（沉默）**：25
- 「行为转化」= 派活 或 按 nudge 要求写明耦合点 = **31 / 56 ≈ 55%**

样本（合规）：`1199f81b` 回「拆不开：这是单点判断 + 单路径写（21 处术语方向裁决必须由一套规范统一执行；多 worker 写同一文件会静默覆盖）。自己做完。」——理由正好命中 `concurrency-discipline` 的硬规则，属正确豁免。
样本（沉默）：`0a95ddcb` 直接输出检查报告，一个字没提拆不拆。

结论：**机制层成功，效果层一半**。nudge 只是「问一句」，不是「强制派活」；22 个不派是合理的，真正要治的是那 25 个沉默案例。

## 4. 社区依据（按可信度）

1. **「自己说出前缀」是唯一可机器判定的信号** — repowise-bench 的验证表有专列 `naming its own prefix`：没说前缀 = 没做判断，无需语义判断即可验收。
2. **把判断变成结构化必填字段而非散文** — agent-glovebox 的 verdict tool 用 `required: ["decision","suspicion"]`，schema 约束不可绕过。
3. **反复问不会掉** — Claude Code hooks 的 Stop / SubagentStop 在 `ok:false` 时把 `reason` 当下一条指令喂回并让回合继续；`@hasna/hook-checktasks` 同理（有未完成项就 block stop）。前提：要有次数上限，否则变噪音。
4. **陷阱：streaming tool calling 会丢前置 assistant 文本** — vllm PR #43335 记录该 regression，"紧挨 tool call 之前的 assistant 文本被丢掉"，严重伤害 agentic 行为。**这解释了原措辞「用一句话说明为什么拆不开」为何无效**：若那句话与 tool call 同一条回复，文本可能根本没进下一轮上下文。
5. **显式拒绝 ≠ 沉默** — omnigent #1839 区分「显式 decline」与「超时/取消/畸形」，二者行为相反，不能合并统计。

## 5. 实现（A + B 都做了，但 B 不是硬拦截）

改动文件：`~/.dsh/.agent-presets/anchored-standard/device-context.mjs`（备份 `device-context.mjs.bak-20261209-pre-escalate`）。

新增常量：

```js
const DECISION_PREFIX = /^\s*(派|不派)[:：]/
const ESCALATE_AT = 16
```

### A —— verdict 前缀接进控制流（不只是口号）

首次提醒（`NUDGE_AT = 8` 次写类调用）正文改为要求：**下一条回复必须以 `派：` 或 `不派：` 开头**，并明确「不允许只写『继续做』—— 没有前缀就是在回避这个判断」。

前缀真正的作用是**关闸**：

```js
const answeredVerdict = (() => {
  if (priorNudgeCount === 0) return false
  let seenNudge = false
  for (const ev of turn) {
    if (ev?.type === 'user/message' && ev.data?.source?.kind === 'dispatch-nudge') { seenNudge = true; continue }
    if (!seenNudge || ev?.type !== 'assistant/message') continue
    const content = ev.data?.message?.content
    if (!Array.isArray(content)) continue
    for (const c of content) {
      if (c && typeof c === 'object' && c.type === 'text' && DECISION_PREFIX.test(String(c.text ?? ''))) return true
    }
  }
  return false
})()
if (answeredVerdict) return null
```

即：说出前缀 ⇒ 判断已发生 ⇒ 系统不再追问（社区依据 1 的落地）。

### B —— 二级「升级质询」，不是 tool-result 硬拦截

真正的硬拦截要改 hook 的 tool-result 路径（复杂、风险高），本轮没做。实际实现是 nudge 的第二级：

- 已提醒过却仍无 verdict（`priorNudgeCount >= 1`）或写类调用 ≥ 16（`ESCALATE_AT`）⇒ 升级文案：
  「第 N 次质询：本轮已 X 次写类工具调用，没有任何 subagent 调用，也没有给过 verdict。这条消息不撤销，直到你回答为止。下一条回复的**第一个词**必须是 `派：` 或 `不派：`……」
- `priorNudgeCount >= 2` 之后静默，避免死循环噪音（社区依据 3：反复问有效，但必须有上限）。

豁免条件保留：本轮已派过 `subagent|subagent_fork|workflow|ralph`；用户消息含 `你自己做|不用派|别派|不要派|我自己来`；`depth >= HARD_MAX_DEPTH`。

## 6. 验证与双机同步

- 测试脚本 `~/.dsh/.learn/run/test-verdict-gate.mjs`，13 个 case 全过：`ALL VERDICT-GATE CASES PASS (13)`。核心断言：收到 1 次 nudge 未作答 → 发升级质询且正文含「第一个词」；用 `派：`/`不派：` 作答 → 静默（gate 关闭）；只写「继续做」→ 继续质询（非 verdict 不算回答）；16 次写类调用 → 直接升级，不等第二轮。
- 双机：Windows 改完 → `scp` 到 `tianque:/home/tianque/.dsh/.agent-presets/anchored-standard/device-context.mjs`，两侧 md5 一致 `324950e826c7699c10df29b1fab7110d`，两侧 `node --check` 通过（`LINUX_CHECK_OK`）。
- 辅助脚本：`~/.dsh/.learn/run/patch_verdict.py`、`patch_verdict_gate.py`（生成/打补丁；注意其中 `<stdin>:29: SyntaxWarning: invalid escape sequence '\s'` 属 Python 正则字符串转义告警，不影响产物）。

## 7. 未验证点（下次 probe 必须验）

vllm 那条「streaming tool call 丢弃前置 assistant 文本」在本机会不会成立，**没验过**。当前证据：probe `d1e95430` 的 log 里 assistant 文本是存进 session 的（「说明：未派 subagent —— …」完整保留），但那次文本后面跟的是 `send_message`，不是 subagent 调用。

若模型把 `派：` 写在带 tool call 的同一条回复里而该路径丢文本，`answeredVerdict` 会读不到 ⇒ 一路升级到 `priorNudgeCount>=2` 静默。**不会出错，但闸门不会关**，表现为「每条回复都被质询两次」。

验收方式：重启 dsh 后跑一个 ≥8 次写类调用的 probe，断言（1）nudge 正文含「必须以 `派：` 或 `不派：` 开头」；（2）probe 回答以 `派：`/`不派：` 开头，且此后该会话 nudge 计数不再增加。

## 8. 后续可选方向（未实施）

- **硬拦截**：在 `agent/pre-step` 的 tool-result 路径追加警告文本（写类调用 ≥8 且无 verdict 前缀时）。代价明显高于改 nudge 文本。
- **降门槛**：8 → 5，或「首次写文件前」必答一次；代价是轻任务被打断的噪音上升。
