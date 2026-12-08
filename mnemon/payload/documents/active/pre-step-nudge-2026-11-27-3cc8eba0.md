---
id: "3cc8eba0-363a-4c89-a9e5-bbb126242d3a"
title: "派活软约束被实证证伪：判据反转（默认派活）+ pre-step 越界 nudge（2026-11-27）"
description: "2026-11-27 在 anchored-standard 的 device-context.mjs 上做的第二轮改造交接：两个真会话 16/78 次工具调用、0 次 subagent 证明「满足条件才派」的白名单式门槛失效，于是把判据反转为「除非同时满足三条否则派」，并在 agent/pre-step 加 <dispatch-nudge> 越界提醒（≥8 次工具结果且本轮无 subagent 时触发一次，带用户豁免语）；含 mock 5 例矩阵、社区做法依据、生效边界与双机同步证据。承接 7c0fad1c。"
status: "active"
created_at: "2026-11-27T12:44:44.773Z"
updated_at: "2026-11-27T12:44:44.773Z"
content_hash: "0445dca3443f5acaef7bd14664b92728b52ae17d6c0f235a4ee1a6a79312b20e"
source_paths:
  - ".dsh/.agent-presets/anchored-standard/device-context.mjs"
  - ".dsh/.dsh/plans"
session_ids:
  - "d802f4ed-bab4-4221-8dec-61b63cff98f0"
memory_body_ids:
  []
---

# 派活软约束被证伪 → 判据反转 + 越界 nudge（2026-11-27）

## 1. 起点：软约束被实测数据打穿

上一轮（见 document `7c0fad1c-d5aa-4f68-8fdc-1879b5587123`）在 system prompt 里写了白名单式门槛：
「满足任一才派：≥2 个互不依赖可验收部分 / >12 次工具调用 / ≥5 个文件 / ≥2 个独立方向」。

两天后从 session 日志实测两个新会话：

| 会话 | steps | tool calls | subagent 调用 | 请求 |
|---|---|---|---|---|
| `249e7fc5` | 15 | 16 | **0** | 拉实分析第 12 课视频（高清） |
| `a8110441` | 63 | 78 | **0** | 拉线性代数第 42 节 SVD 视频 |

`a8110441` 越过「>12 次工具调用」门槛 **6 倍**，5 轮 turn 全部自己做；`subagent` 一词只出现在工具描述与 memory 文本里。

结论：**门槛不是没注入，是模型看到了不照做**。白名单式写法给了体面自辩出口（“这个其实拆不开”），而派活有成本（写自包含 prompt + 跟进结果），自己干更顺手。⇒ 该类行为上软约束确实不够。

## 2. 社区做法（不是原创，是主流同构）

- **Anthropic orchestrator-worker**：lead agent 拆任务 + 3–5 个并行 worker；官方数据比单 Opus 强约 90%，代价约 15× token。适用三信号：可拆、单上下文装不下、价值覆盖成本。
- **Claude Code**：把倾向写进 subagent 的 `description`（“Use proactively”），官方承认自然语言点名「几乎总被遵守，但仍只是 hint，不是保证」——与本项目观测一致。
- **dsh 生态已有同构件**：`@monotykamary/dsh-repeat-tool-reminder` 是 advisory loop-breaker：不进工具列表、不否决调用，只监视 tool call 流并在 run length 达标时注入提醒。同类：`agent-loop-runtime`（BeforeModel hook，触发时才调判定模型）、`turnwatch`。
- **边界共识**：只有 root agent 与用户对话；sub-agent 缺信息返回结构化 `needs_input` 而不阻塞提问。分工表（cheaplane）＝ delegate: boilerplate / mechanical refactors / translation / summarizing；keep: planning / architecture / trade-offs / final review —— 与项目既有的「判断 vs 生成」划分一致。

⇒ A 对齐 Claude Code 的 proactively；B 对齐 dsh 生态的 advisory loop-breaker。

## 3. A · 判据反转（改文案，零风险）

`dispatch(0)` 首条从「满足任一才派」改为：

```
- **默认派活**：除非**同时**满足 ① 单步可完成（≤3 次工具调用）② 只改 1 个文件
  ③ 不需要跨轮上下文，否则先派出去，再验收。这条是默认值，不是可选项。
- **你自己只做**：切分 / 验收 / 汇总 / 改一行字 / 与用户对话。
  超过 3 次工具调用还自己干，就是没按这条走。
```

关键差别：三条必须**同时**成立才能不派 —— 少一条就必须派（旧版是四条里满足一条才派，模型总能宣称都不满足）。

每步注入的 `<device-anchor>` 那行也同步换成同判据，一行承担三件事：身份（主对话 / 第几层）、判据、递归上限。

## 4. B · `<dispatch-nudge>` 越界提醒（已实现，mock 5/5）

位置：`device-context.mjs` 的 `agent/pre-step` hook 内，`dispatchNudge(messages, depth)`。

触发（缺一不响）：

1. `depth === 0`（子 agent 不提醒）；
2. 本轮工具结果累计 ≥ `NUDGE_AT`（当前 8）；
3. 本轮完全没动用 `subagent|subagent_fork|workflow|ralph`；
4. 本轮还没响过（每轮只一次）。

豁免：用户消息里出现「你自己做 / 不用派 / 别派 / 不要派 / 我自己来」即静音。

提醒文案：

```
<dispatch-nudge>
你已经在本轮自己做了 9 次工具调用，还没派过任何 subagent —— 越过派活门槛了。
停下来判断一次：剩下的活能不能切成 ≥2 个互不依赖、各自可验收的部分？
能 → 现在就派出去，你转做验收与汇总；不能 → 用一句话说明为什么拆不开，然后继续做完。
</dispatch-nudge>
```

mock 矩阵（实测）：depth0/9tool/无 subagent → nudge=true；有 subagent / 用户说你来做 / 仅 5 tool / depth1 → bool false。

已知不确定：阈值 8 是据此推断（「12 已太晚，8 是提前一次」），**未经真实会话实证**；调整只需改 `NUDGE_AT` 一个数。

## 5. 生效边界与坑

- **mjs 是进程内缓存**：改完必须重启 dsh 桌面进程才生效 —— 这是同一原因导致的第四次重启。
- **双机各一份**：`device-context.mjs` 改完 scp 到 Linux 侧 `/home/tianque/.dsh/.agent-presets/anchored-standard/`，两侧 md5 必须一致（本次 `18b9fad9…`），Linux 侧 `node --check` 通过。
- **成本**：anchor 行每步约多 60 字符（root 330 → 390 chars）；但 anchor 每 20 条消息才挪一次位置，中间步原地复用，不额外付 prefill。
- **风险**：A 会让「拉一个视频」这类轻任务也被派出去（多一层开销）；B 有误伤可能，靠豁免语兜底。C（depth=0 禁用重工具）被否 —— 会挡住必须自己做的工作。
- **未做**：B 只在 Windows 侧验证过 mock，真实会话触发日志尚未采集；A 的行为改变需在同一批会话类型上复测（对比 tool calls 与 subagent 调用数）才算闭环。

## 6. 验收口径（下轮该看的）

对一个 >12 次工具调用的新会话，看两件事：① 是否出现一次 `<dispatch-nudge>` 且有后续 `subagent` 调用；② 落盘 session 日志里 `subagent` 调用数 > 0。只有①没有②说明提醒被无视，需要再往前推（例如把提醒与验收话术绑成一条硬性 checklist）。
