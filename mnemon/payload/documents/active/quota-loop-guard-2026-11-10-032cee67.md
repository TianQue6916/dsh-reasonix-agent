---
id: "032cee67-f307-43f9-9250-c0a9b34f4a52"
title: "quota 面板色带二次校正 + 输出速度指标（探针降噪 / 延迟热力图 / loop-guard 日志，2026-11-10）"
description: "11-09 探针填充上线后，用户实测反馈「满屏绿、真实使用被淹没」：改探针桶为延迟热力图 + opacity 0.18，真实桶保持实心；并新增输出速度指标（读 loop-guard.jsonl 的 completion_tokens/durMs，零额外请求），基准线取用户指定的官方 200 tok/s，含实测分布与「35.7% 不可直接相信」的口径分析。"
status: "active"
created_at: "2026-11-10T17:34:57.386Z"
updated_at: "2026-11-10T17:34:57.386Z"
content_hash: "9ab44e7461bd4b78cc6e17dd5654507664b87fba45addb2a4d5bb7dab2264480"
source_paths:
  - ".dsh/profiles/web/node_modules/@local/dsh-plugin-goat-panel/lib/client.js"
  - "goat-gateway/quota-http.mjs"
  - "goat-gateway/logs/conn-probe.jsonl"
  - "goat-gateway/logs/loop-guard.jsonl"
session_ids:
  - "d9a5bc41-b85f-4935-84aa-867c7e212767"
memory_body_ids:
  []
---

# quota 面板：探针降噪 + 输出速度指标（2026-11-10）

**性质**：设计错误复盘 + 实施记录。前置文档：
- `ac14ef1d-6193-4f70-b4a4-4125adc28277`（零 token 探针填充 + 三态色带，本文修正其视觉层级）
- `14092964-97f3-41f4-9b0b-b3d6fe559590`（12h / 15min 窗口 + 60s 心跳）

## 一、用户实测：「很奇怪」= 探针把真实数据盖掉了

12 小时窗口 49 个桶的实测统计：`totals: steps 60, failSteps 0, probeN 44, probeEveryMin 15`；
色带呈现为 44 格 PROBE + 5 格 REAL + 0 格灰，全部恒绿（`prate=0`）。

用户当天真实只用过 5 个 15 分钟，却被色带告知「12 小时全程完美」。根因不是数据错，是**设计错**：
探针几乎永远成功 → 恒绿零信息量；而 0.45 opacity 的半透明绿仍然足够显眼，把仅有的真实桶淹没。

**教训**：为填补空白而铺满噪声，等于把「没有坏消息」伪装成「好消息」。视觉层级比颜色语义更关键。

## 二、修正（client.js 色带那几行）

三态语义不变（实心 = 真实使用 / 淡 = 探针填充 / 灰 = 都没有），只改探针桶的**色阶与不透明度**：

- 探针桶改为**延迟热力图**（保留真实信号：实测中位往返 634–3693 ms，波动 6 倍，此前全被恒绿吞掉）：
  - `prate >= 50` → `#ef4444`（红，opacity 0.85）
  - `pmedMs >= 3000` → `#f59e0b`（橙）
  - `>= 2000` → `#eab308`（黄）
  - `>= 1000` → `#84cc16`（黄绿）
  - 否则 → `#22c55e`（绿）
- 探针桶 `opacity` 0.45 → **0.18**，真实桶保持 1.0、无样本灰格 0.35。
- 实现方式：python 生成 patch 后落盘（注意：**不要用 `str.replace` 匹配跨行原文**，缩进不一致会报 `did not appear verbatim`；上次记录的 `\n` 落盘陷阱同样适用），改完跑 `SYNTAX OK` 检查并逐桶打印预期颜色自验。

## 三、输出速度指标（零额外请求）

需求原文：「有会话使用就顺手收集信息这样，不自己偷偷用 token」。数据本就存在：
`goat-gateway/logs/loop-guard.jsonl` 每条请求含 `durMs` + `outcome.usage`
（`prompt_tokens` / `completion_tokens` / `prompt_tokens_details.cached_tokens` / `completion_tokens_details.reasoning_tokens`）。

实现要点：
- 只读该日志**最后 12 MB**（实测 81 条 usage 记录仅 ~140 KB，余量很宽），按文件 `mtime` 缓存 60 秒。
- 指标：`p10 / p50 / p90 / max`、`baseline`、`ratio = p50/baseline*100`、`reasoningShare`（reasoning 占 completion 中位比例）、`cacheHit`（cached/prompt）。
- 面板一行：`速度 71.3 tok/s · 官方 200 的 35.7% · reasoning 57.7% · cache 98%`；配色 ≥70% 绿 / 40–70% 黄 / <40% 橙。
- **基准线 200 tok/s 由用户指定**（选方案 B：用官方公开数字对照，不做基准测试，不烧 token）。

实测（近 12h / 81 请求，单模型 `deepseek/deepseek-v4.1-flash`）：
`p10 54 / p50 71.3 / p90 85 / max 102.2`，ratio 35.7，reasoningShare 57.7%，cacheHit 98%。
早期一次样本（73 请求）：p50 69.9 / p90 83.6 / p10 53.8 / max 91.7，reasoning 61.6%，cache 97.7%。

## 四、口径警告（必须随指标一起保留）

1. **口径不同**：算的是 `completion_tokens / durMs`，即**端到端有效吞吐**（含 TTFT 与排队），
   不是纯解码速度（`completion_tokens / (durMs − ttft)`）。gateway 日志无 TTFT，无法算后者；
   session 日志的 `assistant/attempt.stream`（`time0` + `dt`）有逐 chunk 时间戳，但仅约 3.4% 的 step 落盘，不可作常规来源。
   官方 200 tok/s 多为短 prompt 纯生成标称值，直接相除只能当量级参考。
2. **请求极重**：单次 `prompt_tokens ≈ 466,598`、`cached 463,616`（98%），`completion 932`。即使 98% 命中 cache，
   剩余约 9000 个未命中 token 仍需预填充，生成时间被摊薄。
3. **reasoning 吃掉六成**：`completion 932` 中 685 是 reasoning；
   体感可见输出 ≈ `71.3 × (1 − 57.7%) ≈ 30 tok/s`。

## 五、顺带核实的两件事

- **探针健康**：`conn-probe.jsonl` 158 条 / 2 天，间隔中位 15.0 分钟（设计值）；`gaps>20min` 仅 2 个（34.4 min、596 min）；
  无 `logs/quota-http.fatal.log` → 自愈后未再崩。
- **596 分钟 gap 是休眠不是故障**：watchdog 日志中该时段**无** DOWN 记录（每分钟检查必有记录），
  说明电脑休眠、探针与 watchdog 一起停止；全量 DOWN 记录仅 11-09 01:15:50 一条（quota-http 重启后 4 秒 RECOVERED）。

## 六、待确认

- 速度是否要按 15 分钟分桶画第二条色带（当前是全窗口 p50，看不出「22 点那次特别慢」）。
- 阈值是否过苛（35.7% 会显示橙色）；备选 ≥50 绿 / 25–50 黄 / <25 橙。
