---
id: "d692277a-af41-44bb-a724-9efb1f19ec6c"
title: "tok/s 口径纠错：completion_tokens/durMs 是端到端吞吐，须用 dur=a+b*ct 回归取 decode（2026-11-11）"
description: "推翻 quota 面板原「输出速度 = completion_tokens/durMs」口径的实证记录与替代方案：最小二乘拟合 dur=a+b*ct 取 1000/b 作为 decode 速度，附 pt 分层/按日/按小时数据、面板峰谷门槛与排序键修正、基准线重定建议与未完成项。"
status: "active"
created_at: "2026-11-11T15:59:13.727Z"
updated_at: "2026-11-11T15:59:13.727Z"
content_hash: "c094b90f8f2668e3fc74f3b8e53d067c6cbc9cd4f761991021835ad09c66f6a6"
source_paths:
  - "goat-gateway/quota-http.mjs"
  - ".dsh/profiles/web/node_modules/@local/dsh-plugin-goat-panel/lib/client.js"
  - "goat-gateway/logs/loop-guard.jsonl"
session_ids:
  - "95568165-4d94-4c2d-9ded-282b53f6cf50"
memory_body_ids:
  []
---

# tok/s 口径纠错：端到端吞吐 vs 回归 decode（2026-11-11）

**性质**：指标口径调查 + 服务端/客户端改造记录。服务端 `D:\Toolbox\goat-gateway\quota-http.mjs`
（`buildSpeed` / `readSpeedRows`），客户端 `.dsh/profiles/web/node_modules/@local/dsh-plugin-goat-panel/lib/client.js`。
前作：文档 `c2480bb8-837c-48ef-8fb2-4a060f6abcd1`（协议切换后的 tok/s 实测）与本篇共同构成
「速度指标被协议切换 + 指标口径双重污染」的完整结论；面板初版速度指标见
`032cee67-f307-43f9-9250-c0a9b34f4a52`（其基准线 200 tok/s 与 `ct/durMs` 口径被本篇推翻）。

## 触发

用户质疑「你确定你的测速代码没问题？dsh 自带的测速很多都升高了」。核账后确认：**面板口径本身有缺陷，
此前几轮基于它的 A/B 结论全部作废**。

## 根因

原口径 `tok/s = completion_tokens / durMs` 里的 `durMs` 是**整个请求时长**（排队 + prefill + TTFT + decode）。
对 `dur = a + b*ct` 做最小二乘，2026-11-11 当日：

| 协议 | n | 固定开销 a | 斜率 b | 真实 decode |
|---|---|---|---|---|
| chat | 368 | 4682 ms | 10.77 ms/tok | 92.8 tok/s |
| resp | 343 | 9045 ms | 12.49 ms/tok | 80.1 tok/s |

每个请求先吃掉 4.7–9 秒固定开销，把它摊到每个 token 上，读数就只由回答长度和上下文长度决定：

- 同一模型同样速度，ct=377 显示 43.3，ct=2623 显示 79.5 —— **读数差一倍**。
- 按 pt 分层看端到端 tps：`0k–20k 59.1 / 20k–60k 76.0 / 300k+ 50.3`，**上下文增长被误读成「模型变慢」**。

因此 dsh 自带显示（decode 口径）在升、面板（端到端口径）在 32–48 之间 —— 两个数都对，说的不是同一件事。

## 该指标没有分辨力（关键结论）

按 pt 分层（0–60k / 60k–150k / 150k–300k / 300k+）比较 chat vs responses 的端到端 tps，差异为
`+6% / -12% / +19% / -35%` 来回跳。**端到端 tps 不能用来做协议或版本的 A/B 对比**，此前的
「17:30 responses 慢 15%」「23:45 responses 快 20%」都是 pt 分布混淆的产物，已作废。

## 降速本身是真的，但在恢复

按日拟合 decode（2026-10-02 → 11-11）：`152.2 / 179.3 / 197.5 / 191.1 / 186.1 / 172.1 / 143.4 /
106.9 / 95.8 / 122.8 / 80.6`，即 ~180 → 80（约 -55%）属实；但 11-11 23 点单小时已回到 145.6，
接近 10 月中旬水平。同日按小时 decode：`01h 95.3 / 02h 100.6 / 03h 66.8 / 17h 63.1 / 18h 75.6 / 23h 145.6`；
18h 端到端只有 32.2 而 a=15697ms，23h 端到端 91.1 而 a=5165ms —— **峰谷主要由固定开销摆动造成**。

## 采用的方案（A + D）

在 `quota-http.mjs` 内新增 `fitDecode(rows)`：最小二乘 `dur = a + b*ct`，返回
`{ fixedMs: a, msPerTok: b, decode: 1000/b, decodeN }`；`n < 40` 直接返回 `null`（斜率被噪声主导）。
`/connectivity` 的 `speed` 同时返回两套口径：`decode`（主，与 dsh 一致）与 `p50`（端到端，副）。

被否掉的备选：C「只统计 ct≥1000」仍偏差约 30%；B「loop-guard 记录 TTFT 用 ct/(dur-ttft)」最准，
但要改 loop-guard 并重放历史，成本高。

## 同时修掉的两个统计漏洞

1. **峰/谷排序键**统一为 `d.decode ?? d.p50` —— 原来按 p50 排序却展示 decode，出现排序与显示不一致。
2. **逐日样本门槛 5 → 40** —— 11-04 只有 17 条，`fitDecode` 返回 null，那天会掉回端到端口径而与别的日子不可比。

## 面板基准线

`SPEED_BASELINE` 原 100（`SPEED_BASELINE` 环境变量可覆盖），但换成 decode 口径后历史区间是 150–197，
**基准 100 会让读数长期停在 50–70%，同样失去区分度，需要重定**（尚未定案）。

## 实测落点

改造后 `/connectivity` 返回：`decode 85.9 / fixedMs 8632 / msPerTok 11.64 / n 391`，
端到端 p50 58.9；一周 `均 96.9 / 峰 11-09 122.8 / 谷 11-11 85.1`。配色阈值 `>=90 绿 / >=60 黄 / <60 橙`。

## 未完成 / 待验证

- 客户端「出字 X · 端到端 Y · 一周 …」速度行需用户 Ctrl+R 确认（本次只改了一个 IIFE，未碰 hooks）。
- 计划在速度行加「更新于 HH:MM:SS」时间戳，用来肉眼验证 60 秒心跳（`useConnectivity` 里的
  `setInterval(60000)` 递增 `beat`）是否真的在跑 —— **心跳是否生效目前无界面证据**。

## 复用要点

遇到「quota / 面板 / 采样统计类指标失真」时先问：这个分母里混进了多少与目标量无关的固定开销？
能用 `y = a + b*x` 回归把固定开销与边际成本分离时，优先报斜率倒数而不是平均值；
用聚合指标做 A/B 前，先按混杂变量（此处是 pt 分布）分层确认差异方向稳定。
