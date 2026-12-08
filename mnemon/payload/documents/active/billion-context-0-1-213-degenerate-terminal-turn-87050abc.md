---
id: "87050abc-ff13-46c1-abd7-0112420f19d7"
title: "billion-context 0.1.213 degenerate terminal turn：社区 issue 结论、根因层次与本地 patch 方案（2026-11-12）"
description: "bili/billion-context 0.1.213（openai chat wire + deepseek-v4.1-flash + 大上下文）上 thinking-only 空 turn 的完整取证：本地 21/6/0 与社区 13/4/0 同构数据、#732/#734/#821/#822/#870 已合并部分、#4913/#5897/#6034 未修部分、重试只重发原 body 的结构性根因、A/B/C/D 方案对比与推荐 B（patch dist 致命分支为透传）+ C（降上下文）；附 TPOT 逐条法与最小二乘互校。"
status: "active"
created_at: "2026-11-11T18:15:01.574Z"
updated_at: "2026-11-11T18:15:01.574Z"
content_hash: "13edb201422f0b5872943ec8b6390432963e7e70397d90006a5181f94a62e70c"
source_paths:
  []
session_ids:
  - "faf74707-b7bc-40fd-8fc0-fb8b0e613e25"
memory_body_ids:
  []
---

# billion-context 0.1.213 degenerate terminal turn 取证与修法（2026-11-12）

会话 `faf74707-b7bc-40fd-8fc0-fb8b0e613e25`。bili 代理版本 **0.1.213（= npm latest）**，plugin lane，openai chat wire，模型 `deepseek-v4.1-flash`，会话体量 218k+ tokens。上游仓库 `ranxianglei/billion-context`。

## 一、现象

模型回合以 `completed` 正常收尾，但**零可见文本、零 tool call、只有 thinking**。客户端收到空 turn 后空转，或代理在「续写 nudge 重试后再次退化」时抛出致命 in-band stream error：

```
❌ [ACP] stream error: the turn degenerated again after the continuation nudge
```

社区同一形状的报错文案还包括 `Empty stream: upstream gateway sent only placeholder chunks without any model output`。

## 二、本地与社区数据同构

| 指标 | 本地（2026-11-11 夜） | 社区 0.1.212 用户 |
|---|---|---|
| degenerate 重试触发 | 21 | 13 |
| 重试后再退化 → 致命 | 6 | 4 |
| `bare:` 豁免命中 | **0** | **0** |
| 非 clean stop 不重试 | — | 4 |

`bare:` 恒为 0 说明每次 gate 都满足 `sawThinking=true`：**不是「模型没响应」，而是「只推理、在任何 content 或 tool call 之前就终止了」**。这是对该现象的准确定性，不是空响应。

## 三、社区对应（按状态分层）

### 已合并、0.1.213 已带

| 编号 | 时间 | 结论 |
|---|---|---|
| **#732** | 09-12 报告 | 压缩后重请求，deepseek-flash 返回纯思考 `completed`，客户端空转 |
| **PR #734** | 09-14 merged | 首次实现「空 turn 自动重试一次」 |
| **#821** | 09-15 报告 | `Empty stream`，环境 WorkBuddy + deepseek-v4.1-flash + OpenAI-chat gateway |
| **PR #822** | 09-16 merged | **关键修复**：原 gate 要求 `!forwardedAny`，但 openai/anthropic wire 上 reasoning delta 逐字转发给 client，于是 `forwardedAny` 恒 true 而 `sawThinking` 又必须 true，二者互斥 → 重试在这两条 wire 上永远不可达，只有 Responses wire 能触发。改为标志 `forwardedVisible`（只在转发可见 text 时置位） |
| **#870** | 09-16 closed | 另一条成因：render tag 回显被 tag filter 删空后成为空 turn；不是我们这次的路径 |

`#822` 的语义结论：thinking 前缀对宿主 turn 语义不可见，重试内容追加进同一条 SSE 流是安全的（client 看到 `[thinking][重试文本][completion]`）。

### 未修（当前仍 open）

| 编号 | 状态 | 内容 |
|---|---|---|
| **#4913** | open, p1 | 「续写重试后的退化回合**必然**变成致命 in-band stream error —— 无任何开关」。并指出 #2756 的 `bare:` 豁免被写在致命分支**下面**，重试那一趟执行不到 → 第二次退化必死 |
| 决策 issue（web tracker #4918，与 GitHub PR #4918 同号但不同物） | 待拍板 | 给了 A/A2/B/C 四选项，**推荐 A**（改为透传空 turn）；维护者称定了立即实现，至今未落 |
| **#5897** | open PR | 把空 turn 重试改成**默认关闭（opt-in）** + 中性化 nudge 文案 |
| **#6034** | open | transport connect-timeout 被误判成 degenerate turn（另一种误报） |

维护者对着 `master @0aace2f20` 核过代码后的判定（#4913 线程，2026-11-06）：

- `makeContinuationRefetch` 重发的是 `opts.body` + `opts.reqHeaders`，**唯一改动是把 nudge 作为末尾 user 消息追加**（`src/degenerate-retry.ts:129,163-173`，nudge 文本在 `:43-44`）。
- 因此**如果退化由历史本身引起（fold / `reasoning_content` 相关性），重试在结构上不可能修好，只是一次纯延迟的采样重掷**。13 次里 9 次成功，符合边界/采样性原因而非确定性原因。
- 非 clean reason（`{stop, end_turn, stop_sequence}` 之外，含 `error`）走 `src/plugin.ts:2731-2734` 拒绝重试并只落 `(#2756)` 日志，bili 自身不再发任何信号。

现有 nudge 文本（dist 内可搜到）：

```
[billion-context] Your previous response ended without a tool call. Continue now:
take your next concrete action — issue the tool call you were about to make, or state your final answer explicitly.
```

`#5897` 认为这文案本身诱导模型「尽快收尾」（"final answer explicitly"），对 mid-task 回合是反向的。

## 四、方案对比（四条路）

| 方案 | 做法 | 代价 | 判断 |
|---|---|---|---|
| **A 等上游** | 等 #4913 拍板 + #5897 合并 | 零成本，但 0.1.213 已是 latest，遥遥无期 | 不能指望 |
| **B 本地 patch dist** | 改 `dist/index.js`：致命分支由 `emitStreamError(...)` 改为「透传空 turn + 记 warn」，并把 `bare:` 豁免提到致命分支之前（即实现 #4913 方案 A） | 一次 ~6 MB 文件的字符串替换；npm 升级会被覆盖（保留 `.bak`） | **推荐**，见效最快 |
| **C 降上下文** | 弃掉 218k+ 老会话重开 | 丢历史 | 数据支持：`pt<54k` 零退化；推荐与 B 并用 |
| **D 切 responses wire** | `api: openai-responses` | reasoning 不可见，面板 speed 口径退化 | 应急可用 |

推荐 **B + C**：B 保证「再退化也不会变成红叉阻断整个 turn」，C 让退化本身少发生。

方案 B 的落地细节：先备份 `dist/index.js.bak-20261112-pre-degenerate-passthrough`；改完用 `node -e "require('./dist/index.js')"` 验证可加载；必须**重启 dsh 进程**才加载新 dist；然后新开会话跑几轮观察。

## 五、附带：speed 口径校验（同 session 另一条线）

84 条样本上，TPOT 逐条法与最小二乘法互校一致：

- 逐条：p50 7.16 ms/tok，p90 8.49 ms/tok → p50 139.7 tok/s，e2e p50 99.5
- 最小二乘（同 subset）：`fixed=2877ms`、`msPerTok=7.11` → decode **140.6 tok/s**
- 两条独立路径差 0.7%，可视为该口径已验证
- 样本 `ct` 范围 119–3960，`text0` share 71%

另：`loop-guard.mjs` 相对 `.bak-20261112-pre-ttft` 的 diff 只新增 `ttftMs` 指标、不碰转发路径，**不是它误杀**；`mode: abort` 仍在，但该窗口内无 abort 记录造成空 turn。

## 六、未决 / 下一步

1. 等用户拍板是否落地方案 B；落地后需重启 dsh 并连续几轮验证不再出现致命 stream error。
2. 若要复现对照：把 `api:` 切回 `openai-responses` 建新会话，跑几轮后看 `logs/loop-guard.jsonl` 里 `reasoning_tokens` 是否回到 0、`bili.log` 是否还有 `degenerate terminal turn`。
3. 上游若合并 #4913 方案 A 或 #5897，本地 patch 应撤销并回到 npm 包。
