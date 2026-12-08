---
id: "78529053-7014-4a12-a72e-69ef5f4b3005"
title: "2026-11-13 夜间「出字低」归因排查：relay 排队 + prefill + reasoningEffort，排除限速与账号（含 speed.fixedMs 负值指标 bug）"
description: "2026-11-13 23:10 起 commandcode-goat 链路 decode 从 ~140 掉到 30 tok/s 的完整归因：三处排除（本地 CPU / 单会话上下文 / 面板口径）、最小 probe 证明 40 token prompt 仍 7s TTFT、quota 与 429 数据否定限速、prompt 体积与并发分桶、以及 /connectivity speed 回归 fixedMs 为负应失效回落 TPOT 的指标修正建议。"
status: "active"
created_at: "2026-11-13T16:35:53.030Z"
updated_at: "2026-11-13T16:35:53.030Z"
content_hash: "2be3571f700b6920102b157fc6091945f321c43770d3024a2e7f02f41ffc5d18"
source_paths:
  - "goat-gateway/logs/loop-guard.jsonl"
  - "goat-gateway/logs/gateway-2026-11-13.log"
  - "goat-gateway/cordis.patch.yml"
  - "goat-gateway/quota-http.mjs"
session_ids:
  - "396b1d78-a901-41d8-810a-6263617d6f4e"
memory_body_ids:
  []
---

# 2026-11-13 夜间「出字低」归因排查

**性质**：一次带实测证据的故障归因 + 方法论纠错。承接 `996a9798-744b-4c3e-85ab-ae5f4d6ef26b`（协议取舍与 TTFT/TPOT 口径）、`bad9c4a5-21ee-4a4c-94bf-1312f166299d`（TTFT 基线），不重复其结论。

## 0. 先修掉的归因错误

第一轮把降速归为「DeepSeek 官方承认的 V4.1 Flash 性能下降」——**类比错误，已撤回**。实际链路不经 DeepSeek 官方：

```
dsh provider: commandcode-goat   (cordis.patch.yml:858-862, api: openai-completions)
  → http://127.0.0.1:8788/v1   (gateway.mjs 本地转发)
    → https://api.commandcode.ai/provider/v1/chat/completions
      model: deepseek/deepseek-v4.1-flash  ← commandcode 侧的别名
```

任何「上游官方公告」类推断在动这个 provider 之前都必须先确认链路归属。

## 1. 现象与实测曲线

从 `logs/loop-guard.jsonl` 逐条取 `ttftMs` 反算 `TPOT = (durMs - ttftMs) / (ct - 1)`，按本地时间（UTC+8）分桶：

| 时刻 | 纯 decode | TTFT |
|---|---|---|
| 18:50 | 141.9 tok/s | 2.3 s |
| 22:00 | 156.0 tok/s | 4.7 s |
| 22:50 | 156.3 tok/s | 7.1 s |
| 23:00 | 134.3 tok/s | 8.8 s |
| 23:10 | **68.0** | 5.7 s |
| 23:20 | 35.7 | 5.8 s |
| 23:40 | 37.6 | 6.8 s |
| 23:50 | 38.6 | 11.9 s |
| 00:00 | **30.0** | **12.8 s** |

判据：decode 掉到白天的 ~1/5，TTFT 涨 ~5 倍；在 23:10 一步从 140 掉到 68，属阶跃而非斜坡。

## 2. 三处排除

- **本地负载**：CPU 累计 top 是 `DeepSeek Harness`、`msedgewebview2`、`Taskmgr`、`CCUWinUI`，无编译/安装进程。且 decode 速率由上游决定，本地只影响 prefill/TTFT。
- **单会话上下文**：按 session 分组（`h:0d4df1` 33.4 / `h:546407` 39.3 / `h:15d954` 61.0 tok/s）三会话同时变慢。
- **面板口径**：`/connectivity` 的 `decode=33` 与独立算出的 30 tok/s 吻合，不是显示问题。

## 3. 关键判据：最小 probe

绕过 dsh，直接向 `127.0.0.1:8788` 发 40–50 token 的 prompt：

| probe | prompt | completion（含 reasoning） | TTFT | 纯 decode |
|---|---|---|---|---|
| 数到 40 | 44 | 120（rt 58） | 7426 ms | 119.2 tok/s |
| keep-alive 一句话 | 40 | 120（rt 109） | 7041 ms | 49.7 tok/s |
| 数到 100 | 50 | 200（rt 99） | 7062 ms | ≈121 tok/s |

**prompt 只有 40 token，TTFT 仍 7 秒** → 7 秒与上下文大小、本地 CPU、dsh 无关，是 commandcode relay 侧的排队/调度。对比 11-12 同一套日志 `ttft_p50 = 2022–2550 ms`，首包延迟约 3 倍。

## 4. 不是限速，也不是违规（用户关心的点）

- **429**：`gateway-2026-11-10~13.log` 精确匹配 `status=429|TOO_MANY|rate.?limit` → **0/0/0/0**；状态码分布 11-11 = 933×200、11-12 = 608×200、11-13 = 244×200，无 4xx/5xx。先前看到的「27/28 行命中」是搜索误报（命中的是 `id=429` 与 `cached_tokens":142976`）。
- **额度**：`/quota` 实测 5 小时 0.134/14（**1%**）、本周 6.00/35（17%）、本月 12.08/69.97（剩 57.90）；`requests 6008`、`failedCount 0`、`successRate 100`、`avgCost $0.0020`、`plan individual-goat`。
- **账号池**：`keys.json` 只有 2 条，`163` 为 `enabled: false`，实际仅 `qq`（weight 3）在跑 → 不存在「多号轮询刷额度」。用户明确表示只有这一个账号，故换号对照实验作废。
- **计费口径**：GOAT 按美元滚动窗口（5h/7d/月），与 token 量无直接冲突；本地 127.0.0.1 转发不等于条款所指的分发/共享式反代。

结论：慢 = **容量排队 + 超长 prompt 的 prefill + reasoningEffort 高** 三层叠加。

## 5. 为什么主观「半天不出字」

- **prefill**：gateway 日志近期 `pt = 224177 / 442305 / 443892 / 226555 / 228852 / 231099`（22–44 万 token），本身数秒，叠在 7 秒排队上 → TTFT 12.8 s。
- **reasoningEffort: high**（`cordis.patch.yml:834`）：probe 中 reasoning 占 58/120、109/120（50–90%），正文前要先想几百 token。
- **输入输出比**：`/quota` 的 `tokensIn 1,141,670,552` vs `tokensOut 5,635,921` ≈ **203 : 1**；长会话每 turn 重发 22–44 万历史。

分桶佐证（217 样本）：prompt <50k → 143.7 tok/s，50–150k → 136.0，150–250k → 118.1，250–350k → 56.9，>350k → 143.0（大桶反而快，说明主体瓶颈是排队抖动而非线性劣化）；并发 1/2/3/4 的 tpot_p50 = 7.36 / 11.72 / 7.21 / 6.67 ms，并发也不是主因。

## 6. 指标 bug：`speed.fixedMs` 可能为负

`/connectivity?hours=2` 的 `speed`：

```
fixedMs = -4690      ← 物理上不可能
msPerTok = 30.32     → decode = 1000/30.32 = 33
```

`fixedMs` 是 `dur = a + b·ct` 的截距，物理含义「排队 + prefill + TTFT」，**不可能为负**。负值说明该窗口回归已失效：整段持续降速、长短回答混杂时 `ct` 与 `dur` 的线性关系被破坏。这正是当初引入 TPOT 逐条法的场景——**回归失效时应以 TPOT 中位数为准**。

建议（一行，未落地）：在 `buildSpeed()` 中 `if (!(fit.fixedMs > 0)) fit = null;`，或把负截距直接视为无效，让 `decode` 回落 `1000/tpot`。落地方式：改后重启 quota-http（`Get-CimInstance` 找 pid → `cscript start-quota-http.vbs`），两分钟可验证。

## 7. 可复用的排查套路

1. 先确认链路归属（provider → baseURL → 真实上游域名），再谈上游公告。
2. 用 `loop-guard.jsonl` 的 `ttftMs` 逐条算 TPOT 并按时间分桶，比直接读聚合 speed 更能定位阶跃点。
3. 发**极小 prompt 的最小 probe**（直连 gateway，绕开 dsh 上下文）分离「排队」与「prefill」。
4. 用 `/quota` + 状态码分布一键排除限速/额度，避免把排队误判成封号。
5. 观察恢复：`curl -s "http://127.0.0.1:8790/connectivity?hours=1&bucket=15" | python -c "import sys,json;print(json.load(sys.stdin)['totals']['speed'])"`，`tpot_p50` 回到 ~7 ms 即恢复。
6. 唯一可控变量是上下文体积：调低折叠阈值或开新会话；避开自测的高峰时段。
