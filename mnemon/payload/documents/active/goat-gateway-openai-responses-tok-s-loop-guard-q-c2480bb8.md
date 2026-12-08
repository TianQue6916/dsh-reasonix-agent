---
id: "c2480bb8-837c-48ef-8fb2-4a060f6abcd1"
title: "goat-gateway 切 openai-responses 协议：tok/s 实测对比 + loop-guard/quota-http 解析适配（2026-11-11）"
description: "2026-11-11 把 gateway provider 从 chat.completions 切到 openai-responses 后的实测与排障：responses 扁平 SSE 事件使 loop-guard.jsonl 停写、usage 字段 output_tokens 使 quota-http 的 ct=0，两处均在解析层归一化修复；按 ct 分档对比显示 responses 慢 35–47%，其中约 -23% 是当天上游整体变慢、约 -15% 归协议；面板「像被回退」实为 speed.n=0 静默不渲染；含按小时 tok/s 基线表、采样判据与回滚点。"
status: "active"
created_at: "2026-11-11T09:37:18.964Z"
updated_at: "2026-11-11T09:37:18.964Z"
content_hash: "be4f37f6295f940714e523768492b9b8158b9233003504c3304f7830534548d8"
source_paths:
  - "goat-gateway/loop-guard.mjs"
  - "goat-gateway/quota-http.mjs"
  - "goat-gateway/cordis.patch.yml"
  - "goat-gateway/logs/loop-guard.jsonl"
  - ".dsh/profiles/web/node_modules/@local/dsh-plugin-goat-panel/lib/client.js"
session_ids:
  - "2cc0039f-ebf5-4cef-bd60-c2130914281b"
memory_body_ids:
  []
---

# goat-gateway 切 openai-responses：实测对比与两处解析适配

**性质**：协议切换试验 + 排障记录（2026-11-11）。落盘位置 `D:\Toolbox\goat-gateway`，客户端在
`.dsh/profiles/web/node_modules/@local/dsh-plugin-goat-panel/lib/client.js`。
**前置文档**：`032cee67-f307-43f9-9250-c0a9b34f4a52`（11-10 实现输出速度指标，读的是
`loop-guard.jsonl` 的 `completion_tokens`/`durMs`，基准线 200 tok/s）。本文是它在新协议下的延续，
不修改该文档的口径，只补充「换协议后哪些字段变了、结论怎么变」。

## 1. 试验目标与结论

起因是社区传言 responses 协议能到「140 → 200」水准。实测在本机**没有复现，反而更慢**，
但目前样本尚不足以定论，用户决定继续收集、暂不回滚。

| 口径 | 结果 |
|---|---|
| 当天 17:2x–17:3x responses | n=49，p50 **39.5**，p90 61.4，max 90.5 |
| 当天 chat.completions | n=368，p50 **63.4**，p90 86.5，max 161.3 |
| 历史 chat @17h 基线 | p50 **79.6**（n=1039） |

**方法教训（踩了两次同一个坑）**：直接比总 p50 会被 `ct` 分布污染 —— `tok/s = ct / durMs`，
ct 小时固定开销（TTFT）占比大，速度天然被拉低。必须**按 ct 分档**比：

```
ct 档        chat n   chat p50   resp n   resp p50   差异
250-500        4541      52.0        5      27.7    -47%
500-1000       6233      71.0       28      41.9    -41%
1000-2000      4855      94.0       17      61.4    -35%
```

再往下拆一层，把「当天上游整体慢」剥离：

```
历史 chat @1000-2000        94.0
今天凌晨 chat @1000-2000    72.4  (n=112)   ← 当天上游本身 -23%
今天傍晚 responses @1000-2000 61.4 (n=17)   ← 相对今天 chat 再 -15%
```

**归因**：约 -23% 是当天上游慢（与协议无关），约 -15% 归 responses 协议，合计 -35%。

**反证（重要）**：有一条 `ct=1943 / 21475ms / reasoning 64% / pt 41万 / cache 99%` 达到 **90.5 tok/s**，
超过历史 17h 基线 79.6 —— 说明**上限没被封死，不是硬限速**。更可能的机制：responses 下
reasoning token 与输出 token 一起计入 `output_tokens`，分母被撑大（样本里 reasoning 占 60–78% 的很多）。

## 2. 根因一：loop-guard 只认 chat 的 delta，responses 期间完全停写

`loop-guard.mjs` 的 `SseDeltaParser.extract()`（约 178–210 行）只解析 `json.choices[0].delta`。
responses 的 SSE 是**扁平事件**，没有 `choices`：

```
event: response.reasoning_text.delta
data: {"type":"response.reasoning_text.delta","delta":"We"}

event: response.completed
data: {"type":"response.completed","response":{"usage":{...}}}
```

于是 `extract` 恒返回 `null`，无 channel 产出，撞上第 356 行的不落盘条件：

```js
if (Object.keys(chans).length === 0 && st.hits.length === 0) return;
```

症状：`logs/loop-guard.jsonl` 的 mtime 停在 03:40，整段 responses 期间零写入。

**修复策略（关键设计点）**：在 `extract()` 里加 responses 分支，把字段**归一化回 chat.completions 形状**
（`content` / `reasoning` / `usage`），使下游 `readSpeedRows` 一行都不用改。已验证 5 个用例：

```
chat 兼容        -> {"content":"hi","reasoning":"",...}      ← 向后兼容
responses 文本    -> {"content":"hello"}
responses 思考    -> {"reasoning":"thinking"}
responses 完成    -> {"usage":{"prompt_tokens":100,"completion_tokens":20,...}}
response.created -> null                                      ← 正确跳过
```

变更 43 行纯新增，`node --check` 通过，备份 `loop-guard.mjs.bak-20261111-pre-responses`。

## 3. 根因二：usage 字段名不同，quota-http 里 ct=0 被跳过

responses 的 usage 用 `input_tokens` / `output_tokens` / `input_tokens_details.cached_tokens`，
而 `quota-http.mjs` 的 `readSpeedRows` 只认 `completion_tokens` / `prompt_tokens_details.cached_tokens`：

```js
const ct = Number(usage.completion_tokens) || 0;   // responses 下恒为 0
if (!(ct > 0) || !(d > 0)) continue;               // 于是整条记录被过滤
```

配合根因一，`speed.n` 长期为 0。

**第二处修复**：在写入侧把 responses usage 映射成 chat 字段名（同样不动下游读逻辑），
改后 `CRLF=861 / 裸LF=0`（与改前 852/0 同属全 CRLF 文件，行数增量符合预期）。

**顺带加的过滤规则**：只有 `ct >= 50` 才计入速度统计。原因：自检用的
`max_output_tokens=1` 请求（1 token / 7501ms）把 p50 从 68 硬拉到 34。
加过滤后 p50 恢复到 36.8（responses 真实样本），`week.n=2455 days=7 mean=66.9` 正常。

## 4. 「插件面板被回退」是一次误判

用户观察到面板少了东西。核查结论：**`client.js` 未被回退**（02:18，最新版，`hours=12` / `buckets=15` /
`connSpeedRow` / 一周峰谷全在，关键行 204/313/321/343/417）。真正原因是：

```js
const connSpeedRow = conn && conn.n ? (...) : null;   // speed.n === 0 → 整行静默消失
```

`: null` 分支**不报错、不打日志**，表现就是「一整块没了」。排查此类「像回退」现象的通用线索：
先查数据源 `n` 是否为 0，再查文件 mtime 与备份链，最后才怀疑代码被覆盖。
（备份链尚存：`client.js.bak-20261111-pre-week/pre-speed/pre-probe-fade`、`pre-20261109-pre-probe`、`pre-20261107-pre-12h`。）

## 5. 可复用基线：历史 chat.completions 按小时 tok/s 中位

23,966 条历史记录的每小时 p50，用于「同时段对照」，**比跨时段比较可靠**：

```
 0h 60.7 (2865)   2h 69.7 (1349)   9h 78.3 (42)   11h 88.8 (770)   13h 74.8 (1054)  15h 78.9 (1441)  17h 79.6 (1039)  19h 72.1 (1150)  21h 67.4 (620)  23h 66.5 (1688)
 1h 67.1 (2048)   3h 66.8 (1171)  10h 91.7 (302)  12h 80.1 (609)    14h 72.0 (1444)  16h 76.2 (1498)  18h 83.1 (808)   20h 66.4 (1035)  22h 76.6 (810)
```

读法：10–19 点稳定在 72–92，**不存在「白天掉一半」**；日内低点是 0h 的 60.7。

## 6. 采样判据（未完成，是下一步的完成条件）

- 按「小时 × 协议」分桶，**每组 n ≥ 100** 才下结论。
- 重点补 `ct 1000–2000` 档（responses 侧现只有 17 条），目标 ≥ 50 条。
- 三列对照：历史 chat / 今天 chat / 今天 responses。
- 判据：仍低 ~15% → 回滚；追平 → 保留。
- **忽略 pt 污染**：会话上下文已涨到 30–40 万，pt 越大 TTFT 占比越高，会系统性压低端到端 tok/s，
  所以样本必须是「同 ct 档」且不宜混用不同 pt 量级。

## 7. 回滚与保留边界

- 回滚点：`cordis.patch.yml:839` 把 provider 协议改回 `openai-completions`，然后重启 dsh。
  重启 gateway 用 `D:\Toolbox\goat-gateway\restart-gateway.ps1`（会先停旧 PID 再拉起，脚本自带存活检查）。
- **保留**：`loop-guard.mjs` 与 `quota-http.mjs` 的 responses 支持不随协议回滚 —— 再试时不必重踩。
- 当前状态：用户选择「先继续收集，不回滚」（理由：可能是白天上游慢）。面板速度数字偏低属数据真实反映，
  不是面板损坏（`speed.n`、`week.n` 均有值）。

## 8. 改这两个文件时的落盘纪律（两次假 diff 的教训）

两次用 `pathlib.write_text()` 写入，都因换行转换产生**全文件假 diff**：

- `cordis.patch.yml`：原本 449 CRLF + 1347 裸 LF 的**混合**文件 → 被写成全 CRLF，2701 行假 diff。
- `loop-guard.mjs`：424 行**纯 LF** → 被写成全 CRLF，整个文件判为不同。

`node --check` 与 YAML 解析**都不会报**这个问题，只有 `diff` 数行数（应为 43 行纯新增）才暴露。
**规则：Windows 上改这类文件走二进制** —— `open(p,'rb')` → `bytes.replace` → `open(p,'wb')`；
改完必须核对 `CRLF/裸LF` 计数与 diff 行数是否等于预期增量。
