---
id: "ac14ef1d-6193-4f70-b4a4-4125adc28277"
title: "quota 面板连通性空窗：/v1/models 零 token 探针填充 + 三态色带（2026-11-09）"
description: "goat-gateway quota 面板色带出现 10.5 小时连续灰格后，实测 GET /models 探针不产生费用并接入后台探针（每 15 分钟、PROBE_LOG ring 文件），客户端改为实心/半透明/灰三态；含零 token 的对照实验数据、能力边界、关断开关与 python 改写 JS 的 \\n 落盘陷阱。前置：quota-12h-15min-60s-2026-11-07。"
status: "active"
created_at: "2026-11-08T16:23:04.433Z"
updated_at: "2026-11-08T16:23:04.433Z"
content_hash: "9050abd94e23ec6639f7a784405cfb45e0e4af7cb2fee74924bc230c24484f39"
source_paths:
  - "goat-gateway/quota-http.mjs"
  - "goat-gateway/logs/conn-probe.jsonl"
  - ".dsh/profiles/web/node_modules/@local/dsh-plugin-goat-panel/lib/client.js"
  - ".dsh/profiles/web/node_modules/@local/dsh-plugin-goat-panel/lib/client.js.bak-20261109-pre-probe"
session_ids:
  - "5d27a602-b9a9-40cf-a2ef-2edb527014e1"
memory_body_ids:
  []
---

# quota 面板连通性空窗：零 token 探针填充（2026-11-09）

**性质**：实施 + 取证记录。前置：`14092964-97f3-41f4-9b0b-b3d6fe559590`（12h / 15min 窗口 + 60s 心跳），
更早的 `/connectivity` 端点与 zstd 多帧陷阱见 `3fbdd19f-ed63-4bca-bc23-5b23b022ac7d`。

## 1. 现象：色带出现大段连续的灰

12h/15min 改完之后，用户报「不点开就没有连通性记录，大片空白」。实测 49 个桶里 42 个连续 `n=0`：

```
12:00 n=8  12:15 n=21  12:30 n=19   → 12:45 起连续 42 桶 n=0（约 10.5h）→ 23:30 n=27
```

先排除误诊：`/connectivity` 扫的是磁盘上的 session 日志，与面板是否打开无关；
`CONN_TTL_MS` 默认 60000，且启动时 `setTimeout(refreshConnectivity(12,15), 3000)` 预热。
所以空白不是漏记，是那段时间确实没有 model 请求 —— 数据源本身是被动观测，不使用就没有样本。

**这条路必须承认的边界**：被动观测不花 token 的原因正是它只在真实请求上取数；
想要空窗期也有数据，只能主动发请求。

## 2. 选型证据：`GET /v1/models` 不产生费用（实测，非推断）

对照实验（`127.0.0.1:8790/quota?force=1` 前后对比）：

```
T0: requests 2637  tokens 427109235  tokensIn 424844622  tokensOut 2264613
    --- 手动打 3 次 GET /v1/models（200 / 0.86s, 0.24s, 0.25s）---
T1: requests 2637  tokens 427109235  tokensIn 424844622  tokensOut 2264613
```

`requests` 与三个 token 计数一位未动；gateway 日志对 `v1/models` 的 grep 计数为 0。
机制解释：计费发生在 completion 层，触发条件是请求带 `messages` 要求生成；
`/v1/models` 返回静态目录（56 个 model + context_length），无 `usage` 字段。
反例对照（2026-11-01 真实生成）确实带 `usage:{prompt_tokens:9, completion_tokens:1}` 并计费。

`/v1/models` 是**唯一**能真正打通上游又不产生 completion 的端点 —— `/user/balance`、`/health` 均 404，`/` 是 Cloudflare 403。
单次开销实测：冷连接 2.0s / 15.9 KB，热连接 0.24–0.43s。

**风险前提**：零费用依赖上游不把 `/models` 计费，这是外部策略，随时可能变。
已留关断开关 —— 环境变量 `PROBE_MS=0`。

## 3. 实现

服务端 `quota-http.mjs`：

- 后台探针按 `PROBE_MS`（默认 900000 = 15 min，与色带粒度对齐，保证每个格子至少一个采样点）打 `GET /v1/models`。
- 结果追加到 `goat-gateway/logs/conn-probe.jsonl`（单行 JSON：`{t, ok, status, ms, bytes}`），
  启动时 `loadProbeRing()` 回读 `PROBE_KEEP_MS` 窗口内的记录 —— 重启不丢。ring 保留 3 天。
- `buildConnectivity` 内 `n===0` 的桶用探针结果填充，并置 `probe: true`（附 `pn / prate / pmedMs`）；
  **真实数据优先**，有真实请求的桶不被探针覆盖。

客户端 `lib/client.js` 只改渲染：三态

| 样式 | 含义 |
|---|---|
| 实心 绿/黄/红 | 真实请求，按真实失败率分档 |
| 半透明 绿/红 | 该 15 分钟无真实请求，探针填充（绿=上游在线，红=探针失败） |
| 灰 | 两者都没有（探针上线前的历史） |

悬停 title 分开措辞，探针格明确写出「没有真实请求，用探针填充；零 token」。
回滚点：`lib/client.js.bak-20261109-pre-probe`（回滚=退回两态，服务端探针保留，数据照记不显示）。

**能力边界必须在 UI 上说清**：探针证明的是网络可达 / 上游在线 / 往返耗时，
**不能**证明模型能推理 —— 那必须生成输出，必然消耗 token。绿色不等于「当时能正常干活」。

**已知未做**：`conn-probe.jsonl` 只做内存 ring 裁剪，文件本身没有 compaction（约 300 KB/月）。
历史空窗无法回补 —— 探针上线前没人采集过，灰格是历史真实形状。

## 4. 踩坑：python 改写 JS 时 `'\n'` 落成真换行

用 `python3` 脚本 patch `quota-http.mjs` 时，`fs.readFileSync(PROBE_LOG,'utf8').split('\n')`
被写成了 `split('` + 真实换行 + `')`，`node --check` 报
`SyntaxError: Invalid or unexpected token`（报错位置在 424 行）。

两个成因都要防：

1. bash heredoc → python 三引号字符串里的 `\n` 会被解释成真换行，写进 JS 源码就断开了字符串字面量；
2. `re.sub` 的 replacement 参数也会把 `\n` 当换行解释 —— 必须传 `lambda m: ...` 返回要插入的文本。

修法：改写后立刻 `node --check`，并按 `split('\\n')` / `.split('" + 换行` 两种坏形态做 grep 计数验证为 0。
（另注：该环境 `python3` 不存在，需用 `python`。）

## 5. 当前实测状态

```
ok True probeN 0 probeFail 0 probeEveryMin 15
buckets 49  probe-filled 0  gray 44
conn-probe.jsonl: {"t":1794153947837,"ok":true,"status":200,"ms":1255,"bytes":15934}
process: node.exe "D:\Toolbox\goat-gateway\quota-http.mjs"
```

探针刚上线，历史桶仍为灰；验证方式是等待一个空闲 15 分钟以上的时段，
观察该格由灰转半透明绿，且面板静置一分钟时间戳自行前进（60s 心跳）。
