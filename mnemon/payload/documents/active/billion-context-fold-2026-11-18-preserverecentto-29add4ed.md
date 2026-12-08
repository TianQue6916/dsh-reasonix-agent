---
id: "29add4ed-c782-44c6-b3de-0f5be0a1e50c"
title: "billion-context fold 粒度三参数调优（2026-11-18）：preserveRecentTokens 80k / preserveRecentTools [read] / minSummaryLength 300"
description: "2026-11-18 对本机 bili(acp-proxy 18787) 压缩折叠粒度的实测调参：窗口解析 1M 但 nudge 分母 868928、index.db 真实用量分位（p90 23.4 万、≥52 万仅 6 个会话）、三处改动及理由（preserveRecentTokens 20k→80k、preserveRecentTools [\"read\"]、minSummaryLength 50→300）、刻意不动的六处、reload 验证与回滚，以及「84% 病态折叠根因是冷恢复陈旧 fold state 而非 nudge 参数」的区分。承接 784243df / 0bb2e36f / b9833dee。"
status: "active"
created_at: "2026-11-18T14:06:51.749Z"
updated_at: "2026-11-18T14:06:51.749Z"
content_hash: "36429485da45d27f11b2e328faab772f6a04a1b26d1f3642878ec7747a34dec5"
source_paths:
  - ".config/billion-context/billion-context.json"
  - ".local/share/billion-context/sessions/index.db"
  - ".dsh/plans/session-6643709e-519b-484e-9060-73d9ff9dea13.md"
session_ids:
  - "f71a7525-fbfa-4261-a417-26ac8df072af"
memory_body_ids:
  []
---

# billion-context 折叠粒度三参数调优（2026-11-18）

**触发**：用户问「这套压缩配置能不能改」。回答与否之前先测了一遍现实——结论是**大部分不该动，只动三处**，且这三处不是「更激进/更保守」，而是修「一旦真折就折得太狠」的量级失配。

**配置文件**：`~/.config/billion-context/billion-context.json`（另有 12 个 `.bak-*`，10-16 至 11-16 均为用户自己迭代，说明这些值不是默认值）。

## 一、现实坐标（实测，非文档推断）

```
[window] model=deepseek/deepseek-v4.1-flash source=plugin native=1000000
         base=1000000 launcher=none configured=none peek=1000000 fallback=false
```

- 窗口解析成 **1,000,000**，`source=plugin` 且 `fallback=false` ⇒ 可信，非兜底表。
- 但 nudge 日志里的 usage 分母是 **868,928**，不是 1,000,000。推理：kernel 侧另有可用量扣减。
- `maxContextLimit: "60%"` ⇒ 60% × 868928 ≈ **52.1 万** token 触发强制压缩提醒（是提醒阈值，非硬墙；硬墙是 `compress.modelContextLimit`，未设 = 原生窗口）。
- `nudgeGrowthTokens: 520000` 的 growth floor = 520000 × 0.45 = **23.4 万**。

实际 nudge 行（`session-d73d1bf0`）显示两条闸门几乎同点开启：

```
nudge idle: usage=23% (202891/868928), growth=2485/234000 (ref=200406, interval=520000),
            pendingT1=93955/520000 ... reason="max compressible 93955 < threshold 520000;
            growth 4810 + absorbed 103278 across 8 aborts < floor 234000"
```

## 二、真实用量分布（`~/.local/share/billion-context/sessions/index.db`）

759 个 session / 207,091 条 message，`contextTokens` 分布：

| 分位 | token |
|---|---|
| p90 | 234,171 |
| ≥ 200,000 | 114 个会话 |
| ≥ 520,000 | **6 个会话** |

⇒ 这套配置在约 90% 的会话里从不触发折叠。它不是错，只是为「跑 50 万 token 的长任务」这一种情形调的；1M 窗口 + DeepSeek 便宜 prefix cache，本就不该急着折。**真正的问题是折叠粒度，不是触发时机。**

## 三、改动的三处

| 字段 | 原值 | 新值 | 理由 |
|---|---|---|---|
| `compress.preserveRecentTokens` | 20000 | **80000** | 折叠点 52 万时保 2 万 = 折掉 96%，一次只剩摘要 |
| `compress.preserveRecentTools` | 未设（内核默认含 read） | **["read"]** | 刚读的文件立即可折 → 「折叠→重读」死循环 |
| `compress.minSummaryLength` | 未设（=50） | **300** | 50 字符 ≈ 25 个汉字，对 52 万 token 段落等于没摘要 |

**第一条的活体反例**（同一日志里的真实事故，非假想）：

```
[warn: degenerate-fold] covers 84% of the live context (~166421/198692 tok)
      leaving 2 active block(s), anchor≈1960 tok — the whole prefix rewrites
      and the prefix cache restarts from scratch on the next request
[acp-compress-obs] shrink 84% this-fold ... anchor≈1960 tok ... next-request cache ceiling ≥0%
```

18 万 token 上下文一次折掉 84%，只剩 2 个 active block、锚点 1960 token ⇒ 下次请求 prefix cache 从零开始。`preserveRecentTokens: 20000` 配 52 万折叠点，保护区与折叠量差一个数量级，这是必然结果。

**第二条是唯一有上游文档直接背书的改动**：`neverPreserveRecentTools` 留空 ⇒ 内核默认 `["decompress", "search_context", "read", "bash"]` 生效，即 read/bash 在最近区立即可压。billion-context 的 #1198/#1277 是两起「批量读文件 → 刚读的被折掉 → 重读」工单，官方解法是正向旋钮 `preserveRecentTools: ["read"]`，而非手写 `neverPreserveRecentTools` 逐字替换（那会冻结一份很快过时的内置列表）。

**第三条**：`minSummaryLength` 是合格线不是目标长度——短于它不算数。

## 四、刻意不动的六处

- `nudgeGrowthTokens: 520000` / `tierGrowthTokens.t1: 520000` / `maxContextLimit: "60%"` —— 三者自洽（都指向半个窗口）。调小 ⇒ 折叠变频繁，每次折叠都重写 prefix ⇒ cache 更常断。当前账本健康：cache hit **80.8%**（本会话 6 次请求）、`compress re-pay = 0`、`unattributed` 仅 286 token。不为「更激进」破坏它。
- `protectedTools` 留空 —— 正确。硬排除、全历史累积、不可寻址；read/bash 是流量大头，保护它们等于上下文无界增长。
- `preserveRecentMessages: 10` —— 已是内核默认。
- `emergencyThresholdPercent: "90%"` —— 需 ≥ maxContextLimit，60 < 90 合法，留 30% 余量。
- `storage.jsonWriter: "off"` —— 已迁 sqlite unified，不改（见 doc b9833dee）。

## 五、生效验证与回滚

```
POST /__bili/config/reload  →  {"ok":true,"count":0,"routes":[]}
GET  /__bili/config         →  preserveRecentTokens = 80000
                               preserveRecentTools = ['read']
                               minSummaryLength = 300
```

备份：`~/.config/billion-context/billion-context.json.bak-20261118-2200-pre-fold-quality`

```bash
cp ~/.config/billion-context/billion-context.json.bak-20261118-2200-pre-fold-quality \
   ~/.config/billion-context/billion-context.json
curl -X POST http://127.0.0.1:18787/__bili/config/reload -H 'Content-Type: application/json' -d '{}'
```

**本会话看不到效果**（仅约 4.8 万 token，够不到任何折叠线）。验证条件是跨过 50 万 token 的长会话：届时 `[acp-compress-obs]` 的 `shrink` 应从 84% 降到 60~70%，`next-request cache ceiling` 非 0%。

## 六、根因区分（重要，别再误诊）

那次 84% 折叠**不是参数造成的**。事故会话是 `session-d73d1bf0`，日志紧邻一条：

```
[persist] cold-loaded view is ~1306 min old (savedAt 2026-11-17T14:36:47.326Z)
          with 2 prior compression(s) — the served fold state predates unseen turns;
          expect preflight pressure to catch up sharply when traffic resumes
```

隔夜冷恢复时 fold 状态陈旧，preflight 追赶式地一刀切下去 ⇒ 属**恢复一致性**问题，改 nudge 参数治不了。两个问题要分开记：粒度失配（本次已改）vs 冷恢复陈旧（未解决，需要单独的 rebase/preflight 策略）。

## 七、与既有文档的关系

- 承接 [bili/billion-context 前缀缓存命中率归因（2026-10-13）](doc:784243df-dd9c-413a-b220-7a5c3a5bd207) 的 cache 经济学框架。
- 修正/演进 [bili 压缩策略定案（2026-10-16）](doc:0bb2e36f-ef0d-4ea1-b110-bc7f0e68eed8)：该文决策「关 injectNudge」，而本次快照中 `injectNudge: true` 已在后续改回并被保留——本次未动它，但结论不再沿用「关闭」。
- 与 [写入放大治理（2026-11-11）](doc:b9833dee-0d64-4002-9441-e4f6948b8a06) 的 `jsonWriter=off` 无冲突，保持。

## 八、下一步（未完成）

1. 长会话实测 `shrink` 与 `next-request cache ceiling`，验证 80k 保护区是否足够。
2. 「fold 的边际收益」定量模型：给定 hit/miss 单价比、剩余轮次、折叠后信息损失，算哪条折叠线是净收益为正——把 52 万 / 60% / 8 万从手感值推成解出来的数。
3. 冷恢复陈旧 fold state 的 preflight 收紧方案（与本次参数无关，独立问题）。
