---
id: "10bfa8f9-f824-4ff7-bcdd-d05dffd2da6b"
title: "bili 断流诊断（2026-11-23）：`upstream stream ended before a completion event` 的抛出点、证据链与处置"
description: "会话 session-dee13e7c 的 TRANSPORT 重试取证：错误由 billion-context dist 的 emitUpstreamTruncation 合成（no-terminal-seen / read-error / UND_ERR_SOCKET），非「写入过大」；含三源时间对齐证据、四条排除判据、A/B/C 处置与可复现 grep 计数。关联 bili 系列：87050abc（degenerate terminal turn）、784243df（cache 归因）。"
status: "active"
created_at: "2026-11-22T17:07:29.765Z"
updated_at: "2026-11-22T17:07:29.765Z"
content_hash: "e61f5e3d318ea75d5f19fafa95652dd7394e413201762c38190b6f476e386d72"
source_paths:
  - ".dsh/profiles/desktop/node_modules/billion-context/dist/index.js"
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".local/state/billion-context/bili.log"
session_ids:
  - "5c225cb0-13cf-431b-99d1-82c3b3bfe1e1"
memory_body_ids:
  []
---

# bili 断流诊断：`upstream stream ended before a completion event`

**日期**：2026-11-23（会话内时间 00:42–00:49）
**被查会话**：`session-dee13e7c-8cd4-4d01-9692-59ed328e97b1`（不是发起调查的会话）
**关联文档**：`87050abc-ff13-46c1-abd7-0112420f19d7`（bili 0.1.213 degenerate terminal turn，同为 bili 终态质量问题的另一分支）；`784243df-dd9c-413a-b220-7a5c3a5bd207`（bili 前缀缓存归因）

## 结论

不是「写入太大」。是响应 SSE 流在上游某一跳被对端关闭、bili 未见到终态事件，于是把事实降级为一条 in-band error 交给 DSH，DSH 按 `TRANSPORT` 类错误重试（`1/8`，delayMs≈1182ms）。

## 链路

```
DSH ──► http://127.0.0.1:8788/v1 (bili / billion-context 代理)
    ──► Command Code GOAT 中转 (CF 边缘，ray 尾部 -FRA)
    ──► deepseek/deepseek-v4.1-flash
```

## 抛出点与语义

错误文本不在 asar、也不在 DSH i18n 字典（全局搜 `upstream stream` = 0 命中），在插件里：

`C:/Users/27063/.dsh/profiles/desktop/node_modules/billion-context/dist/index.js:1242` → `emitUpstreamTruncation(res, protocol, finished, log2, diag, transparent)`

openai 协议且 `finished=false` 时写入：
`data: {"error":{"type":"server_error","code":"upstream_stream_truncated","message":...}}`

语义：上游 SSE 流结束但从未出现 `finish_reason` / `[DONE]`。`this turn may be incomplete` 指「这一轮模型输出不完整」，与文件写入无关。

## 证据链（三源时间戳对齐，00:47:49）

1. **客户端**：session 存档 `llm/retry` 事件 — `provider=commandcode-goat`, `retry=1`, `maxRetries=8`, `delayMs=1182.0641959876127`, `failure={message:"upstream stream ended before a completion event; this turn may be incomplete", code:"TRANSPORT"}`。重试策略来自 `C:/Users/27063/.dsh/profiles/desktop/cordis.patch.yml:1442`（8 次 / 1000ms 起 / 30000ms 上限 / jitter 0.2）。
2. **代理侧**：`C:/Users/27063/.local/state/billion-context/bili.log` 同秒 — `upstream stream truncated (openai) — emitting in-band error; classification=no-terminal-seen cause=read-error`，`diag={events:269, bytes:67813, lastEventTypes:["chunk"×5], readError:"TypeError: terminated", readErrorCause:[{name:"SocketError",code:"UND_ERR_SOCKET"}], upstreamStatus:200, upstreamContentType:"text/event-stream", upstreamCfRay:"a5e9682c2b0965bf-FRA", replay:{sawThinking:true, sawToolUse:false, proseChars:7067, answerProseChars:0}}`。
3. **会话病态度**（bili context-analysis）：request 1578 msgs / inbound 2.7MiB / outbound 1.5MiB；usage 58% (500784/868928)；19 aborts 累计；`stream silent 15000ms`（靠 SSE keep-alive 注释撑过客户端 undici body timeout，#1647）。

## 排除「写入太大」的四条独立判据

1. `upstreamStatus: 200` — 请求已被接受并进入流式生成；超限会直接 413/400 且无 chunk。
2. `bytes: 67813` / `events: 269` — 已吐出 66KB、269 个事件后才断。
3. `cause=read-error` + `TypeError: terminated` + `UND_ERR_SOCKET` — undici 读 body 时发现 socket 被对端关闭（RST/EOF），属传输层断连而非 HTTP 语义拒绝。
4. `answerProseChars: 0`、`sawThinking: true` — 断流时仍在推理阶段，正文零字符；与输出超长、请求体积均无因果。

另：存档解压统计 3227 条记录 / 6.2MB，单条最大 84KB（`request/header` 的工具 schema），无「一次写 N MB」记录。2.7MiB 请求体是 1578 条历史消息运行时拼出的。

## 判定边界

- **确证**：socket 被对端关闭；长静默真实存在（`stream silent 15000ms`）。
- **强相关非因果**：1578–1599 条消息 / ~500K tokens / 每次重发 2.7MiB 同时放大了 idle-timeout 撞窗概率与重试代价；`reasoningEffort: high` 拉长首包静默。
- **未确证**：具体哪一跳先掐、其 idle 阈值——需服务端日志，本地不可见。

## 处置

- **A（推荐，代价最低）**：该会话已属应重建形态（~500K tok / 1600 msgs / 19 abort）。新会话续做，把每次请求压回 100–150K token，重试代价与撞断概率同步下降。
- **B**：`reasoningEffort` 降一档，缩短静默窗口，降低被中间层判 idle 的概率。
- **C**：若 2–3 个新会话仍复现，抓 `bili.log` 的 `upstreamCfRay` + 时间点报给 Command Code GOAT；并可临时切同 baseURL 的 `commandcode-goat-anthropic` 通道对照（同 CF 边缘、不同协议，可区分网络跳 vs 协议解析跳）。

## 可复现判据

```
grep -c "upstream stream truncated" ~/.local/state/billion-context/bili.log   # 当时 = 3，全在 00:42–00:49 同一会话
grep -c "client aborted mid-stream"  ~/.local/state/billion-context/bili.log   # 95
grep -c "stream silent"              ~/.local/state/billion-context/bili.log   # 57
```

新会话中三个计数继续增长 ⇒ 链路侧稳定行为，非偶发。

## 概念坐标

TCP 半开与 EOF/RST 语义（CSAPP 第 11 章网络编程）：`read()` 返回 0 与 `ECONNRESET` 是两件事；SSE 客户端必须区分「正常流结束」与「连接断了但流没结束」，`classification=no-terminal-seen` 正是这个区分。
