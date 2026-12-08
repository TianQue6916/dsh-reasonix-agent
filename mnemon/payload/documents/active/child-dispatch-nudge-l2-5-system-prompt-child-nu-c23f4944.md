---
id: "c23f4944-0339-4dc1-9f19-9dbcfff24ee2"
title: "child 注入与 dispatch-nudge 实测：L2.5 派发决策生效、system prompt 段不进 child、nudge 判据失效（2026-12-07）"
description: "2026-12-07 重启后对 anchored-standard 注入链的实测调查：plan-anchor 的「## 派发决策」段在 root 与 child 都生效（含 indexOf 子串哨兵 bug 与 ^## 行首锚定修法）；child 的 system prompt 只有 6012 字、device-context 的「你的工作范围」段完全缺席（只靠 device-anchor user 消息每步重注入 6 条）；dispatch-nudge 在 400 个历史 session 里仅 2 次触发，根因是 `m.source?.kind === 'user'` 判据在 dsh-agent-loop pre-step 的真实 messages 上不成立，可靠替代是 session.log 的 turn/start 边界。含可复用的验证脚本思路与未完成项。"
status: "active"
created_at: "2026-12-07T12:52:03.951Z"
updated_at: "2026-12-07T12:52:03.951Z"
content_hash: "f5824319e7362409269bc60f73514fa55eadf77d272ffd1e9f9eeb3a9257378f"
source_paths:
  - ".dsh/.agent-presets/anchored-standard/plan-anchor.mjs"
  - ".dsh/.agent-presets/anchored-standard/device-context.mjs"
  - ".dsh/.agent-presets/anchored-standard/concurrency-discipline.mjs"
session_ids:
  - "c22c166b-0f60-4cb4-a60e-8f12684418b1"
memory_body_ids:
  []
---

# child 注入与 dispatch-nudge 实测（2026-12-07，重启后）

前序：`7ffee013`（plan-anchor.mjs 首轮实现交接）、`1d765fe9`（todo 投影与「陈旧提醒」的 turn/start 去重窗口）。
本轮是这两条链在 **重启后真实 child 会话**上的第一次验收，结论一好两坏。

## 1. L2.5「## 派发决策」段：生效（root + child）

child `131f881a`（depth=1，12 次 bash）的 `user/message` 按 `source.kind` 直方图：

```
{'plan-anchor': 4, 'thinking-anchor': 4, 'device-anchor': 4,
 'git-context': 3, 'user': 1, 'runtime-context': 1,
 'instruction-hint': 1, 'concurrency-discipline': 1}
```

每条 plan-anchor 正文都带「⚠️「## 派发决策」还没填 —— 先回答：能否切成 ≥2 个独立可验收部分（是 / 否）？」。
即模板段 + `backfillDispatchSection` + `dispatchGaps` + `render` 四段链路在 **每个 session 自己的 plan 文件**上都跑通。

### 附带的哨兵 bug（已修）

首版用 `text.indexOf('## 派发决策')` 判断「段是否存在」——子串匹配会被 plan 里**待办事项**提到的这句文本命中，于是在待办处截断，误报「没有明确回答『是 / 否』」（看起来像模型答得含糊，实为检查器错）。

- 修法：`/^##\s*派发决策/` 行首锚定，与 `sectionItems` 同一写法。
- 验收：修后对同一真实文件得到正确 gap「本文件没有「## 派发决策」段…」；对副本补段测试 `first: true / second: false / section line: 18 of 52 / before 下一步: true` ⇒ 幂等且落在注入窗口（前 30 行）内。
- 双机同步：`plan-anchor.mjs` md5 `8cac6e49d985b8d4acc774ce1148181b`，两侧 `node --check` 通过。

**可复用教训**：给 plan 文件做「段是否存在」检测时，绝不能用裸子串——plan 正文自身会引用小节名。

## 2. A1：system prompt 注入在 child 上完全失效

child `4c5cab6f`（depth=1，10 次 bash）session 文件解出的 system prompt **6012 字符**，且：

```
sys contains '你的工作范围': False
sys contains '你的分工': False
sys contains 'delegationDepth = 1': False
sys contains '还能往下派': False
sys contains '两台独立物理机': False
```

而同一 child 的 `device-anchor` user 消息有 **6 条**（每步重注入照常工作）。
⇒ 「防漂移摘要」在 child 上**只**通过 `device-anchor` user 消息生效，system prompt 侧那条独立 section 没有被组装进去。
未定：是 `system-prompt/assemble` 在 depth>0 时根本没被调用，还是调用了但 section 注册表在该 profile 下不含这一段。本轮派了子 agent 追此点，尚无结论。

## 3. A2：dispatch-nudge 从来几乎不触发（与 depth 无关）

- 放开门 `depth !== 0` 之后，两个 child probe 的 `dispatch-nudge` 消息数仍为 **0**（离线 fake-ctx 测试里 depth 1/2 能触发）。
- 关键统计：**扫 400 个历史 session，只有 2 个出现过 `<dispatch-nudge>`** ⇒ 这不是「child 特有失灵」，而是该机制在 root 上本就没在工作，放开 depth 门只是「门后没人」。

### 根因

`dispatchNudge` 找本轮起点用：

```js
m.role === 'user' && m.source?.kind === 'user'
```

真实 session log 里第一条 user 确实是 `source.kind='user'`，但**`dsh-agent-loop` 在 pre-step 交给 hook 的 messages 形状与 session log 不一致**：用 session log 复刻判据得到 `start: -1`、turn 内 tool results 只有 2（真实 10）。判据在真实数据上不成立。

### 修法方向（明确，本轮尚未落地）

改用 **`session.log` 的 `turn/start` 事件**做 turn 边界，不再依赖 messages 的 `source.kind` —— `plan-anchor.mjs` 的 `staleHint` 已经用这条可靠路径，直接对齐即可。

## 4. 验收方法可复用

- 解 session：`~/.dsh/sessions/<workspace>/<id>/session.v4.jsonl.zstd`，用 zstd 解后再按 `source.kind` 做直方图，比读 UI 更快定位「某类注入有没有出现」。
- system prompt 是否含某段：直接 `len(system) + '你的工作范围' in system`，两个数字一起看——child 与 parent 的差异一眼可见。
- 结论必须落到计数（`plan-anchor: 4`、`dispatch-nudge: 0`、`400 sessions / 2 命中`），不要写「看起来生效了」。

## 未完成项（下一步）

1. A2 按 `turn/start` 边界重写判据，再用 10 次 bash 的 child probe 验证 nudge 出现。
2. A1 等 `22ddcf92` 的诊断（`system-prompt/assemble` 是否被调用、section 在哪一层丢失）。
3. A1/A2 落地后按惯例双机各一份并双侧 `node --check`。
