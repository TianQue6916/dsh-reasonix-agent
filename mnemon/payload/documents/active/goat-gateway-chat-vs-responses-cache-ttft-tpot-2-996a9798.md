---
id: "996a9798-744b-4c3e-85ab-ae5f4d6ef26b"
title: "goat-gateway 协议取舍定论：chat vs responses（cache 实测、翻译层成本、社区 TTFT/TPOT 口径）2026-11-12"
description: "2026-11-12 在 c2480bb8 / d692277a 之上的协议决策收口：长上下文 cache 命中实测证明 wire format 不影响前缀缓存、网关双向协议翻译的成本与风险、vLLM/AA/HuggingFace 的 TTFT-TPOT 标准口径、最终切回 openai-completions 的理由，以及 HANDOVER.md 交接与遗留待办。"
status: "active"
created_at: "2026-11-11T18:01:25.548Z"
updated_at: "2026-11-11T18:01:25.548Z"
content_hash: "27637b467a88371dabbe68ed378b67e85edfec2785ab1e5c73cfeb4d380a77db"
source_paths:
  - "goat-gateway/loop-guard.mjs"
  - "goat-gateway/quota-http.mjs"
  - "goat-gateway/cordis.patch.yml"
  - "goat-gateway/HANDOVER.md"
  - "goat-gateway/logs/loop-guard.jsonl"
session_ids:
  - "1f3e4aa6-0578-4596-b14f-238ab94aa94e"
memory_body_ids:
  []
---

# 协议取舍定论：chat vs responses（2026-11-12）

**性质**：协议选型的决策记录 + 方法论纠错收尾。承接已有文档，不重复其内容：
- `c2480bb8-837c-48ef-8fb2-4a060f6abcd1`（切 responses 的实测对比与 loop-guard/quota-http 解析适配）
- `d692277a-af41-44bb-a724-9efb1f19ec6c`（端到端 tok/s vs 回归 decode 的口径纠错）
- `bad9c4a5-21ee-4a4c-94bf-1312f166299d`（TTFT 长尾基线）

落盘位置 `D:\Toolbox\goat-gateway`；交接文档 `D:\Toolbox\goat-gateway\HANDOVER.md`（约 7 KB，2026-11-12 01:55 写入）。

## 1. 结论：切回 `openai-completions`

`cordis.patch.yml:854` 的 `api:` 从 `openai-responses` 切回 `openai-completions`。理由不是「chat 一定更快」，而是**差异尚未被证实，且 chat 的固定开销明显更低**：

| | 今日 chat | 今日 resp |
|---|---|---|
| 端到端 p50（tok/s） | 63.3 | 50.7 |
| decode（回归斜率） | 92.8 | 80.1 |
| 固定开销 a | 4682 ms | 9045 ms |

固定开销即 TTFT 量级：chat ≈ 4.7 s，resp ≈ 9 s。这是用户最先感知的部分。但该对比跨时段，受 pt 分布污染，只能作方向判断——这也是必须先把 TTFT 落地的原因。

responses 的适配代码**全部保留**（loop-guard 双分支、quota-http 的 pickN），可随时切回做对照。

## 2. 关键反直觉证据：切协议不会毁掉 prompt cache

上游 prompt cache 按 **token 序列前缀**命中，与请求 JSON 的字节形态无关；`messages` 与 `input` 渲染成 token 后是同一串。实测（只看 pt > 50k 的长上下文请求）：

```
17h chat（切换前）      n=616  >50% 命中 590/616  加权 93.9%  cached=0 共 2 条
17h resp（切换后30min） n= 51  >50% 命中  49/51  加权 94.5%  cached=0 共 1 条
切换后第一条 resp 即命中 98.1%（pt=306010, cached=300288）
```

对照：`16h chat` 995 条中 cached=0 仅 1 条。出现的 4.1% / 0.0% 两条属于**新 session**（pt≈398k、399k，与 300k 一族不同会话），同现象在 chat 侧同样存在，不是协议切换导致的。

用途：任何「换协议/换 provider 会掉 cache」的担忧，先用 pt>50k 子集 + 加权命中率验证，不要用全量均值。

## 3. 网关自动双向协议翻译：可行，但当前不该做

要自动切换，gateway 必须做 chat ↔ responses 双向翻译：

```
dsh 发 responses → gateway 转 chat → 上游
上游 chat SSE    → gateway 转回 responses → dsh
```

难点不在文本，在这三块：

| 部分 | chat | responses |
|---|---|---|
| 工具调用 | `delta.tool_calls[]` | `response.output_item.added` + `response.function_call_arguments.delta` |
| 思考 | `reasoning_content` | `reasoning` output item |
| 事件顺序 | 线性 delta | 生命周期事件（created / in_progress / completed） |

loop-guard 里只做 usage 字段归一化就用了 43 行；完整翻译至少数百行且**难以验证**，一处译错即 tool call 损坏、agent 不可用。**在速度差异尚未证实前，做高风险翻译层是负收益**。

## 4. 方法论：社区标准口径（这才是「方法问题」的答案）

- vLLM per-request metrics 明确区分两个字段：`generation_time_ms` 从**第一个 output token** 到最后一个（不含队列等待/prefill），`tokens_per_second` 从调度开始算（含 prefill）。
- Artificial Analysis 的 performance benchmarking 同样从 first output token 起算。
- HuggingFace `hf-inference-endpoint-benchmarks` 的 METHODOLOGY 记录了一个同款错误：长上下文（~7K prompt / 100 token output）测出 vLLM「33.5 tok/s」，而真实 decode 为 ~75–85 tok/s——**不是 decode 慢，是 prefill 时间藏在分母里**，由此得出的「llama.cpp 长上下文胜过 vLLM」结论被撤回。

本项目的 `58.9 vs 85.9` 属同一模式。**回归法 `dur = TTFT + ct × TPOT` 在数学上正确**（斜率即 TPOT），但有两个局限：假设窗口内 TPOT 恒定、需要 n≥40 无法逐请求观测、且报不出 TTFT。

## 5. 落地：改为直接记录 TTFT

`SseDeltaParser.extract()` 已在逐 chunk 解析 SSE，首个产出 content/reasoning 的 chunk 到达时刻即 TTFT，原先没记。改法约 20 行：

```js
if (ttftMs == null) ttftMs = Date.now() - reqStart;   // 首个 content/reasoning chunk
// 落盘
{ ..., durMs, ttftMs, tpot: (durMs - ttftMs) / Math.max(1, ct - 1) }
```

`quota-http` 直接 `1000/tpot` 即可逐请求给出 decode，无需回归，并能分别报 TTFT 与出字速度，与 vLLM 口径对齐。

loop-guard 侧已完成并验证（`markers: begin ttftMs / feed ttft / sink ttftMs` 全中，`node --check` OK）。实测首两条带字段记录：`ct=2378 dur=19131 ttftMs=4136 → decode 158.5 tok/s`、`ct=567 dur=5768 ttftMs=2098 → decode 154.2 tok/s`。

**遗留**：`quota-http.mjs` 的 TTFT 补丁多次尝试仍 `grep -c ttftMs` = 0（需插三处：`durMs: d,` 之后加字段；`const fit = fitDecode(rows);` 之后加 `pct2/wt/tpotList/ttftList`；`decodeRatio:` 之后加 `ttftN/ttftP50/ttftP90/tpot/tpotP90/tpotRatio`）。这是 HANDOVER.md 待办第 1 条。

## 6. 面板验伪：分协议显示只能跨时段，不能做 A/B

在 `buildSpeed` 增加 `byProto: {chat:{n,decode}, resp:{n,decode}}`（usage 字段名天然可区分协议）成本约 20 行，但**同一时刻只跑一种协议**，只能做跨时段对比。严格 A/B 只有一条路：切回 `openai-completions` 跑一整晚，再取同一小时档对比 decode/TTFT。`GET /v1/models` 两者都能打，不走生成路径，测不出速度。

## 7. 期间踩到的坑（复用价值高）

1. **zstd 多帧**：Node 只解第一帧且不报错，357606 字节静默丢成 205 字节。
2. **`splitlines(True)` 在 bytes 上返回 bytes**，拿 str 比较永远为 False——补丁脚本反复「没打上」的根因之一。
3. 重启 quota-http 只能靠 `Get-CimInstance Win32_Process`，`Get-NetTCPConnection` 的 `OwningProcess` 恒为 0。
4. 长会话里大段日志 dump 会挤爆上下文，导致连续输出退化/空回复；此时应先压缩再做修改。

## 8. 未决

- TTFT 数据需积累数小时后，用 `TTFT` + `TPOT` 两个数正式比较两种协议，再定死用哪个（当前只是「先回 chat」）。
- 若最终证明 responses 更快，再评估翻译层；否则不作。
