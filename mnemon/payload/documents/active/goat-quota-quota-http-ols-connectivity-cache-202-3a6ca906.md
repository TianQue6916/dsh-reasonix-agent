---
id: "3a6ca906-39ca-4bc5-93f1-a43cbbdf59f8"
title: "goat quota 面板双机合并：quota-http 按 OLS 充分统计量合并 /connectivity 与 /cache（2026-11-23）"
description: "2026-11-23 给 goat-gateway quota-http 加「能连上就合并两台、连不上退回单源」：decode 用 OLS 充分统计量相加而非平均、mergeSpeed 四种结局、steps/失败率/缓存按桶相加、/quota 与 week 不合并、?peer=0 防环、1.5s 超时降级、面板「双机/单机」badge，含双向实测与配置落点。"
status: "active"
created_at: "2026-11-22T19:03:52.226Z"
updated_at: "2026-11-22T19:03:52.226Z"
content_hash: "c0ba6af4875fd446126b9f2c96bd6a6734af4edbe12e5466a5450b2e7b18183c"
source_paths:
  []
session_ids:
  - "30eaf761-e023-4b3f-a64d-81971086f12b"
memory_body_ids:
  []
---

# goat quota 双机合并（2026-11-23）

**性质**：已完成实现 + 实测记录，Windows 与 Linux 两侧同步落地。
**前置文档**：
- `88ab031b-aed1-42ff-a85b-0263c6ca5d22` —— 两端 quota-http 是两套实现、Windows 版覆盖到 Linux 的事故
- `3fbdd19f-ed63-4bca-bc23-5b23b022ac7d` —— `/connectivity` 端点与 zstd 多帧解压
- `15cf275f-838c-466f-899f-8004e4827df7` —— `/cache` 三层缓存 / SWR

## 目标

面板长期只看本机：Windows 只统计 Windows 的 steps/decode/缓存，Linux 只统计 Linux 的。两台共享同一个账号，所以用户想看到「两台合起来」的数，同时不能因为对端关机就整页报错。落点是 `D:\Toolbox\goat-gateway\quota-http.mjs`（`GET /connectivity`、`GET /cache`），Linux 侧对应 `~/goat-gateway/quota-http.mjs`。

## 核心设计：decode 不能平均，必须加 OLS 充分统计量

每台各有一批 `(ct, dur)` 样本，各拟合一条 `dur = a + b·ct`，`decode = 1000/b`（tok/s）。把两台合起来要有意义，只能把 **OLS 充分统计量**相加后重新解 β：

```
b = (N·Σxy − Σx·Σy) / (N·Σxx − (Σx)²)
```

平均两台的 `decode` 只有「两台 ct 分布完全相同」时才等于上式，否则系统性偏移。因此 `fitDecode()` 额外返回：

```js
sums: { n, sx, sy, sxx, sxy }   // 跨机合并用
```

## `mergeSpeed()` 的四种结局

| `merged` 值 | 条件 | 精确性 |
|---|---|---|
| `sums` | 两端都报 sums | 精确合并 |
| `local-only` / `peer-only` | 只有一边有样本 | 单源（当时 Linux 侧 0 条，就是这个状态） |
| `weighted` | 对端是旧版、只报 decode 不报 sums | 按拟合样本数加权，**不精确** |

`week`（一周均/峰/谷）不合并：它按「每天一个 TTFT 中位数」算，跨机合并需要逐条原始数据。有对端时取样本多的一台，并在 `speed.weekSrc` 标 `local` / `peer`。

## 合并范围

- **`/connectivity`**：steps / failSteps / retries / byCode 相加，`rate` 重算；buckets 按小时对齐相加、`rate` 重算、worst 从合并后的桶重排。
- **`/cache`**：requests / prompt / cached / completion 相加，hit 重算，byDay 按日期合并。
- **`/quota` 不合并**：两台查的是同一个账号，相加等于重复计数。若将来要「取最新」，应加「按 `ts` 取新」规则，不是相加。

## 降级与防环

```js
const PEER = String(process.env.QUOTA_PEER || '').replace(/\/+$/, '');
const PEER_TTL_MS = 5000;      // 对端结果缓存，避免 15s 轮询每次都打对端
const PEER_TIMEOUT_MS = 1500;  // 默认；可用 QUOTA_PEER_TIMEOUT_MS 覆盖
```

- 对端不可达 → 1.5s 超时后返回 `merged:false` + 单源统计，HTTP 仍 200，不报错。
- 请求带 `?peer=0` 只算本机 —— 否则 A 拉 B、B 又拉 A 成环。`?peer=0` 路径实测 1.7ms。

## 实测（2026-11-23）

双向可达：`Win → Linux http://192.168.243.2:8790/health 200 6ms`（网线直连）；`Linux → Win http://192.168.0.100:8790/health 200 4ms`（Wi-Fi 同网段）。

```
Win  /connectivity  merged=True sources={local:3443, peer:0}  decode 96.4  method local-only
Linux/connectivity  merged=True sources={local:0, peer:3426}  decode 96.4  method peer-only  weekSrc=peer
Win  /cache         merged=True files=76  today requests 3006 / hit 97.3  last7 requests 15736 / hit 96.4
```

降级（`QUOTA_PEER=http://10.255.255.1:8790` 黑洞）：

```
http=200 time=1.750377s
merged=False peer={ok:false, url:..., error:"This operation was aborted"}   stats 照常
```

Linux 侧 `steps=0` 是真实状态：`~/goat-gateway/logs/loop-guard.jsonl` 最后写入 11-22 03:29，三天没在 Linux 上跑过 dsh。用过一次就会从 `peer-only` 变成真正的 `sums`。

## 面板 badge

`client.js`（`.dsh/profiles/web/node_modules/@local/dsh-plugin-goat-panel/lib/client.js`）通连行末尾追加：

- 合并：`· 双机 3,434 + 0 步`（青色），前为本机、后为对端
- 对端连不上：`· 单机`（黄色）

用真实 `client.js` 跑组件体的 `render_probe2.mjs` 验了三种输入：`recent` 有值 → `· 近30m 101.3`；`recent.decode=null`（样本<40）→ `· 近30m —`；旧服务端无 `recent` 字段 → `· 近30m —`。三种都不崩。

## 配置落点

- **Windows**：`D:\Toolbox\goat-gateway\start-quota-http.vbs`
  `sh.Environment("PROCESS")("QUOTA_PEER") = "http://192.168.243.2:8790"`
  该 vbs 同时保留 2026-11-09 的 `cmd /c ... >> logs/quota-http.out.log 2>&1` 改动：原先 `sh.Run(node,0,False)` 丢弃 stdout/stderr，进程静默消失后无法查证。
- **Linux**：`~/.config/systemd/user/goat-quota-http.service`
  `Environment=QUOTA_PEER=http://192.168.0.100:8790`、`QUOTA_PEER_TIMEOUT_MS=1500`、`QUOTA_HTTP_PORT=8790`，`Restart=always`，`StandardOutput/Error=append:.../logs/quota-http.{out,err}.log`。

Linux 侧 `quota-http.mjs` 由 Windows 版转换而来：`SCRIPT` 默认改为同目录 `goat-usage.mjs`，`HITLOG` 用 `$HOME/goat-gateway/logs/balance-hits.log`，`import` / `LOG_DIR` / `SESS_ROOT` / `run` / `LAN` 五处做了 POSIX 适配，转换后做 `SYNTAX_OK` 校验。

## 备份与回滚

`quota-http.mjs.bak-20261123-02{51,56}-pre-*`、`start-quota-http.vbs.bak-20261123-0252-pre-peer`、`client.js.bak-20261123-0255-pre-merged`；Linux 侧 `goat-quota-http.service.bak-20261123-0254-pre-peer`。

## 教训

- 跨机合并「速率」类指标，先问它是不是回归斜率：是斜率就合并充分统计量，不要合并结果值。
- 互拉式 peer 必须自带单向开关（`?peer=0`），否则成环；两侧同时在线时若都去拉对方，会互相刷新缓存。
- 跨机适配要显式列出被替换的绑定（`SCRIPT`/`HITLOG`/`HOME`），并做语法校验，别整文件覆盖（见 `88ab031b` 的覆盖事故）。
