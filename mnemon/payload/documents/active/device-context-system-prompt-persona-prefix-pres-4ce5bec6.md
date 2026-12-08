---
id: "4ce5bec6-ea9d-41a3-ac58-7b068be7d4df"
title: "device-context 两个注入点覆盖面不一致：system prompt 对无 persona-prefix 的 preset 整块跳过（2026-11-28）"
description: "2026-11-28 取证「子 agent 读不到完整分工规则」：anchor 覆盖率 100%（steps==anchors）但 system prompt 注入为 0，根因是 sections 里找不到 deployment:persona-prefix 就 return；修法为 index<0 时把块 push 到末尾，含 mock 验证、双机 md5 与「注入是必要非充分条件」的结论。"
status: "active"
created_at: "2026-11-27T18:28:31.534Z"
updated_at: "2026-11-27T18:28:31.534Z"
content_hash: "cf54ce48d3bec043bd72c68ff89dcb3c3871d4147e9797d7fb0337923eb41b47"
source_paths:
  - ".dsh/.agent-presets/anchored-standard/device-context.mjs"
  - ".dsh/AGENTS.md"
  - ".dsh/.learn/run/probe-anchor.mjs"
session_ids:
  - "7e26af08-020e-454f-8271-5a72804dd02d"
memory_body_ids:
  []
---

# device-context 两个注入点覆盖面不一致（2026-11-28）

承接 [[agent-agent-prompt-2026-11-27-2b4ac04d]]（派发 prompt 禁令取证）与 [[device-context-linux-2026-11-27-a9e77058]]（双机注入一致性）。本篇解决的是另一个问题：**子 agent 到底有没有读到「你的分工」那 5 条完整规则。**

## 现象与误判链

会话 `1115f495` 派出 10 个子 agent，全部 0 次再派。三次取证依次纠正：

1. 字符串匹配 `"name":"subagent"` → 假阳性「再派=1」：把 tool 定义里的名字也数进去了。
2. 改为只数 `type == 'tool/call'` 且 `name == 'subagent'` → **10 个子会话合计再派 0**。
3. 三条闸门其实全开（主对话 10 次派发全 allow、anchor 写着「还能往下派 2 层」、`maxDepth: 3` 已有 depth=2 跑通样本），于是转向「规则有没有送达」。

## 关键证据：两个注入点表现相反

| 注入点 | 主对话 | 子 agent |
|---|---|---|
| `agent/pre-step` 的 `<device-anchor>`（3 行摘要） | ✔ | ✔ **steps == anchors，一次不落**（9e72e96a 33/33、36c5583d 47/47、816223b9 93/93） |
| `system-prompt/assemble` 的 `## 你的工作范围`（5 条完整规则） | ✔ | ✘ **完全为空** |

子会话 `9e72e96a` 的 `system/message` 全文 6012 字符，关键词计数全为 0：`你的工作范围` 0、`两台物理机` 0、`delegationDepth` 0、`子 agent` 0、`##` 0。开头是另一个 preset 的 persona（"You are the personal AI assistant of a Chinese undergraduate…"）——该 preset 里没有 `deployment:persona-prefix` 这个 section。

## 根因（`device-context.mjs` 的 assemble hook）

```js
const index = sections.findIndex((s) => s?.name === PERSONA_PREFIX_SECTION)
// No persona prefix section means no persona row in this preset; appending at
// a guessed order would be worse than doing nothing.
if (index < 0) return assembled
```

「猜顺序比不做事更糟」的判断在只有主对话时成立，但代价是**换 preset 的子 agent 整块规则拿不到**：它只有每步那 3 行摘要，看不到「禁止纯传话」「拆不动就自己做」「≥2 个独立可验收部分才拆」这些限定条款。

注意：这不是「上次改坏了」。22:51 那次验证看到的「delegationDepth = 1 … 还能往下派 2 层」来自 anchor，不是 system prompt；当时把两个注入点当成一个，是验证方法的误判。

## 修法与验证

`index < 0` 不再早退：

```js
const section = index >= 0 ? sections[index] : null
// ...
if (index >= 0) nextSections[index] = { ...section, text: `${text}${block}`, interpolate: false }
else nextSections.push({ name: PERSONA_PREFIX_SECTION, text: block, interpolate: false })
```

mock 两种 preset 都跑过：

```
无 persona-prefix: sections = ['other-preset', 'deployment:persona-prefix'] → 追加成功，含 child 版 true
有 persona-prefix: sections = 1 → 含 root 版 true（原路径未受影响）
```

落盘状态：`device-context.mjs` md5 `83b8239fe170fe043ed959047db5d9dd`，Windows / Linux 两侧一致，`node --check` 通过；`AGENTS.md` 新增「注入点的覆盖面」一节（md5 `25775ae39d0da5534fe23ff7b8e27024`）。mjs 是进程内缓存，**必须重启 dsh 才生效**，且只影响重启后新派的子 agent。

## 可复用的排查手法

- 判断某个子会话有没有吃到 system prompt：读它的 `system/message`，取 `data.message.content[].text`，数字符串 `你的分工` / `delegationDepth` / `你的工作范围`；全 0 即未注入。别只看 anchor。
- 判断 anchor 覆盖率：比较该会话的 `steps` 与 `<device-anchor>` 出现次数，相等即每步都有。
- 统计「有没有派 subagent」必须过滤 `type == 'tool/call'`，裸字符串匹配会命中 tool 定义；统计拒绝还要看 `tool/result` 的 error（`exceeds maxDepth`）。

## 未决

注入只是**必要条件**。10 个子 agent 0 再派的直接原因是任务已被主对话切到「一个 part / 一个区块」粒度，子 agent 写脚本批量刷（bash×32 / ×45 / ×93）是合理反应。要让它真往下拆，需在派发 prompt 里点名要求切块（写明块数与验收口径），而非指望它自行发现可切。
