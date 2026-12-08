---
id: "2b4ac04d-2b10-4d81-ae78-59a8d5a7359a"
title: "「子 agent 不再派子 agent」取证：深度机制正常，卡在派发 prompt 写死的禁令（2026-11-27）"
description: "2026-11-27 对「子 agent 过难也不继续往下拆」的事后取证：用子会话自身的 anchor 行与派生出的第一条 user 消息做对照，证明 delegationDepth 分流已生效、真实卡点是 concurrency-discipline.mjs:52 的「默认写不准调用 subagent」被主对话照抄进派发 prompt；附「某进程到底加载了哪版 mjs」的可证伪判据与双机 sha 一致性校验法。"
status: "active"
created_at: "2026-11-27T14:15:07.412Z"
updated_at: "2026-11-27T14:15:07.412Z"
content_hash: "36989941a5aa1a0825dbe8878e10869e9c67d35ecadd03252f9219da710decbe"
source_paths:
  - ".dsh/.agent-presets/anchored-standard/concurrency-discipline.mjs"
  - ".dsh/.agent-presets/anchored-standard/device-context.mjs"
  - ".dsh/.learn/run/probe-anchor.mjs"
session_ids:
  - "61838084-236d-4b20-8554-0fd76ed21515"
memory_body_ids:
  []
---

# 「子 agent 不再派子 agent」取证（2026-11-27）

设计侧见 [[anchored-standard-dispatch-depth-delegationdepth-7c0fad1c]]（dispatch(depth) 分流 + 四道闸）。本文只记录**验证与取证结论**，以及可复用的诊断判据。

## 结论

1. **深度机制本身没坏**：子会话的 `<device-anchor>` 第二行正确显示「你是被派活的子 agent（delegationDepth = 1，还能往下派 2 层）」，depth 沿 session.header 传到位。
2. **真实卡点是派发 prompt 里的一句话**：`~/.dsh/.agent-presets/anchored-standard/concurrency-discipline.mjs:52` 的默认值是「默认写『不准调用 `subagent` / `subagent_fork` / `workflow`』」。这条规则每 12 步重注入，主对话照它写派发 prompt，子 agent 拿到更近、更具体的「禁令」覆盖了 system prompt 里的「可以再派」。
3. **两套指令打架时，赢的永远是 user message**：system prompt 允许、第一条 user message 禁止 ⇒ 子 agent 一律不派。改 system prompt 或改判据措辞都不解决问题，必须改**写 prompt 时的默认动作**。

## 证据（同一批 22:08 前后启动的会话）

| 会话 | 干什么 | steps | subagent | 第一条 user message 有无禁令 |
|---|---|---|---|---|
| `b994732b` | pairs.tsv | 65 | 0 | 有 |
| `86cb0cad` | 翻译 worker | 58 | 0 | 有 |
| `be58f2c8` | 术语总表 | 93 | 0 | 有 |
| `7df0d9cc` | 页级 manifest | 67 | 0 | 有 |
| `eb9aa1e8` | 批调度员 | 29 | 0 | 无 |
| `5d2e963c` | 批调度员 | 28 | **3** | 无 |
| `58a882d0` | 批调度员 | 23 | **2** | 无 |

规律：带禁令的 4 个一个都没派；没带的 3 个里 2 个真派了。唯一例外 `eb9aa1e8` 自判「我自己扫更快」——那属于软约束（「为凑并行数而拆」禁止）的正常代价，不是缺陷。

`306c7aa1`（主会话）自身 7 次派发中 6 次在 prompt 里写了禁令，明确允许 0 次。

## 判据一：某进程到底加载了哪一版 mjs（可证伪）

独立 `node` 脚本 `import` 磁盘上的 mjs 跑一遍（如 `~/.dsh/.learn/run/probe-anchor.mjs`）**只能证明「文件内容 + 逻辑正确」**，不能证明某个运行中的 dsh 进程内存里是这份。要证「实例生效」，只能看**该实例自己写出的 session**：

- 在 `session-<id>.json` 里按字节搜注入块的特征串（如 `默认派活`），命中偏移即证明该实例产出含新文本。
- 2026-11-27 实测：Linux `:3080` 实例（pid 294908，`node /home/tianque/.local/bin/dsh web`，启动 21:14:14，cwd `/home/tianque`）的 `session-e5616c2b` 在偏移 4219244 / 4470843 处含新判据与新 anchor。
- 辅证是启动时间：ESM 启动时读盘、之后不重读，`21:14:14 > 文件 mtime 20:50:28` ⇒ 进程用的是新版。这是推断，不是直接观测。

## 判据二：双机 preset 是否真一致

对同一份 mjs 在两侧跑同一 probe，比对：

- `sha`（dispatch 全文 sha256 前 12 位）必须**完全相同**——2026-11-27 两侧均为 `386a1acec631`，是「判据文本逐字节相同」的硬证据。
- `anchor` 必须**只差「本机 = 」那一行**（Windows「Windows 天阙九泉 / win-jiuquan」vs Linux「Linux TianQue / linux-tianque」）。若这行也相同即为分叉 bug。
- `dispatch` / `childDispatch` 逐行 diff 必须为空。
- `injected block` 字符数**本就应当不同**（3341 vs 3193）：拓扑表 Windows 侧多写网卡、ssh 别名、路径风格，长度差不是分叉。

## 教训

- 别把「文件一致」当成「实例生效」的证据，两件事要分开说。
- 用户说「我改掉了」时要核对**文件 mtime + `git diff HEAD`**：本轮 `concurrency-discipline.mjs` mtime 停在 2026-11-24 01:20、与 HEAD 无差异，说明改的不是这个文件（或另一份副本）。
- 修改只影响之后新派的子 agent；已发出的 prompt 躺在 session 里不会变，因此「改完还看不到效果」是预期行为。
