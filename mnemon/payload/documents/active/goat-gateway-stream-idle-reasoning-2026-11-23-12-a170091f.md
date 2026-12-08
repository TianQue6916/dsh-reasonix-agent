---
id: "a170091f-afbb-4283-b4e9-457ee26ccdc0"
title: "goat-gateway STREAM-IDLE 误杀长 reasoning 流（2026-11-23）：阈值放宽到 120s、gapMs 诊断字段与回滚/验证链"
description: "2026-11-23 goat-gateway 修复记录：30s stream idle 阈值误杀 deepseek-v4.1-flash + high effort 的 reasoning 中途静默（每天 100+ 次、每次触发 dsh 重发整套约 2.7MiB 上下文）。含 config 120000 改动、gateway.mjs 的 gapMs/chunks/bytes 诊断、为何拒绝对 idle 补 [DONE]、selftest 与隔离环境验证结果、.bak 回滚与后续 gapMs 分布判据。"
status: "active"
created_at: "2026-11-22T17:28:00.071Z"
updated_at: "2026-11-22T17:28:00.071Z"
content_hash: "b16a7c7ee88d22b3edd3e437c0a60dfa4db0c9f812b7337dfab304905256b548"
source_paths:
  []
session_ids:
  - "15752337-67e8-4f73-bb08-a63f3372abb5"
memory_body_ids:
  []
---

# goat-gateway STREAM-IDLE 误杀长 reasoning 流（2026-11-23）

**性质**：故障修复 + 运行参数决策记录（含验证链与回滚）。适用于「网关对 SSE 流设静默超时、又被上层 ACP 客户端当成 transport 错误重试」这类组合故障。
**关联**：多 upstream 池的设计与上线见 `d719aa02-0f0c-44f0-9480-4930f70bc058` 与 `dbffeb3a-718b-436e-b8f1-e4b9850f4b53`；key 级 failover 误报见 `84ef8002-3659-4b08-ba31-f622fbc184ba`。

## 症状与结论

- 现象：`deepseek-v4.1-flash` + `reasoningEffort=high` 在 reasoning 阶段会长时间不推 chunk；gateway 的 `streamIdleTimeoutMs`（原 30000）到点即 `upReq.destroy()`，日志出 `STREAM-IDLE ... where=stream-gap`。
- 代价：每次误杀都被 dsh 判为 `TRANSPORT` 并重试，重发整套约 **2.7MiB** 上下文（`prompt_tokens≈194k`，`cached_tokens≈194k`）；实测**每天 100+ 次**，全部落在 `key=qq`。
- 结论：不是上游故障，而是本地阈值相对「high effort 下的 reasoning 静默分布」定得太紧 —— 多等几十秒远比整套重发便宜。

## 代码与配置改动

- `D:/Toolbox/goat-gateway/config.json`：`upstream.streamIdleTimeoutMs` 30000 → **120000**；`firstChunkTimeoutMs` 保持 180000（首字节由 prefill 决定，无需改）。语义：该计时器只管「已经出过字之后的静默」，首字节另由 `firstChunkTimeoutMs` 管。
- `D:/Toolbox/goat-gateway/gateway.mjs`（`armStreamIdle()`）：新增 `lastChunkAt / chunkSeen / bytesSeen` 三个计数器，在成功流 `upRes.on('data')` 累加；触发时把真实数值写进日志与错误串：
  ```js
  const gapMs = lastChunkAt ? Date.now() - lastChunkAt : Date.now() - (upReq._startTs || Date.now());
  log(`STREAM-IDLE id=${reqId} key=${keyEntry.name} idle=${idleMs}ms where=stream-gap gapMs=${gapMs} chunks=${chunkSeen} bytes=${bytesSeen} sess=${sess} model=${model}`);
  upReq.destroy(new Error(`upstream stream idle timeout after ${idleMs}ms (gap=${gapMs}ms chunks=${chunkSeen} bytes=${bytesSeen})`));
  ```
  目的：下次不必再猜，能从日志直接量出静默分布。
- 文档同步：`README.md` 配置表、`HANDOVER.md` 追加「2026-11-23 · streamIdleTimeout 误杀」一节（证据表、取舍、回滚）。

## 刻意不做的决定

**不在 idle 命中时补一条 `data: [DONE]` 伪装成功。** 那会让 dsh 把半截 reasoning 当完整一轮收下，工具调用可能被静默截断且无任何告警 —— 比重试危险得多。只放宽阈值，保留失败语义（客户端连接被 destroy，读到 `terminated`）。

## 验证（真跑）

- `node --check gateway.mjs` → SYNTAX OK。
- `node selftest.mjs` 全部 PASS，含 `stream idle timeout transparent retry`、`quota-400 cools the exhausted key and switches transparently`、`plain 400 passes through verbatim without cooling or retrying`（400 + insufficient credits 才算额度耗尽，普通 400 原样透传）、`20 concurrent requests`、`prefix affinity soft cap`、config/keys 坏 JSON 回退。
- `restart-gateway.ps1` → 停 PID 21492、新 PID 3580；`/health` 200、`/v1/models` 200（1.43s）、`POST /_gateway/reload` 200；重启后首个真实请求 `OK id=1 ... finish=tool_calls`。
- 隔离环境（临时端口 18988 + mock 上游，脚本 `C:/Users/27063/.dsh/.learn/run/verify-idle-gap.mjs`，不碰生产配置）：idle=1200ms 时打出 `gapMs=1205 chunks=2 bytes=114`，客户端侧尾部为 `ERR:terminated` —— 与 bili 侧记录的 `TypeError: terminated` 同形，等于用回归用例钉住了「gateway 怎么掐断连接」。

## 回滚

```powershell
cd D:\Toolbox\goat-gateway
Copy-Item gateway.mjs.bak-20261123-011813-pre-idle-timeout gateway.mjs -Force
Copy-Item config.json.bak-20261123-011813-pre-idle-timeout config.json -Force
.\restart-gateway.ps1
```

## 待闭环的判据（120000 是 4 倍余量经验值，非实测）

```bash
grep "STREAM-IDLE" D:/Toolbox/goat-gateway/logs/gateway-*.log | grep -o "gapMs=[0-9]*" | sort -t= -k2 -n | tail -20
```

- 最大 `gapMs` 稳定在 30–60s → 可下调到 90000（保留更快故障发现）。
- 出现 >100s 样本 → high effort 确实有超长静默，120000 还需上调。
- 一条都没有、同时 bili 侧不再出现 `upstream stream truncated` → 120s 已把该类误杀挡住。
