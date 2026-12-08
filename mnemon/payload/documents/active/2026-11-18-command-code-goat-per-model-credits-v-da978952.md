---
id: "da978952-ab9c-45ae-924e-1908afddf071"
title: "2026-11-18 时点比价：Command Code GOAT per-model credits vs OpenCode Go 比例 allowance（含 DeepSeek「1017」口径与 $500 未证实项）"
description: "2026-11-18 抓取一手文档得到的 CC GOAT 与 OpenCode Go 额度机制对比：GOAT per-model credits 表（DeepSeek V4.1 Flash/GLM-5.3 Flash $100）、CC 绝对金额窗口 vs OpenCode 比例窗口（5h=20%、周=50%）、DeepSeek 版本名是 (latest) 而非固定 1017、OpenCode「$500 GLM」三源冲突未证实、cache read 单价 10 倍差才是真实账单判据，以及取证路径与抓取障碍。"
status: "active"
created_at: "2026-11-18T13:14:33.368Z"
updated_at: "2026-11-18T13:14:33.368Z"
content_hash: "fc5990390a6a21df1ac32008bd426db756352b888006d16787573af8f4afb2e0"
source_paths:
  - ".dsh/.learn/run/cc-goat.html"
  - ".dsh/.learn/run/opencode-go.html"
  - ".dsh/.learn/run/opencode-go-plan.html"
  - ".dsh/.learn/run/cc-changelog.html"
  - ".dsh/.learn/run/cc-blog.html"
  - ".dsh/plans/session-10055f9d-0208-4988-9b8d-e46d16f5568e.md"
session_ids:
  - "b74747cf-9f2d-4558-a9a9-8808744c12cc"
memory_body_ids:
  []
---

# 2026-11-18 时点：CC GOAT vs OpenCode Go 额度机制比价

延续 [63f90728](documents/active/command-code-goat-goat-gateway-quota-priority-63f90728.md)（GOAT 额度窗口模型）与 [73752eae](documents/active/commandcode-openai-responses-2026-11-11-compat-g-73752eae.md)（同一通道的降速/compat 问题）。本文只记 **2026-11-18 当天抓到的一手数字、两侧机制差异、以及未能证实的部分**，价格类数字按快照理解，不要当作长期有效结论。

## 触发问题

用户三问：「DeepSeek 是不是 1017 版本」「额度会变化么」「opencode 说五百美元额度的 GLM，commandcode 怎么回应」。

## 1. DeepSeek 版本：目录里是 `(latest)` 滚动指针，不是固定 1017

GOAT 页静态 HTML 直读得到模型名 `DeepSeek V4.1 Flash (latest)`，1M context，$0.15 in / $0.60 out，cache read $0.003，monthly credits **$100**。

「1017」只出现在 10 月底那轮公告的**第三方转述**里（rss.bz、shaqiu 等写「DeepSeek V4.1 Flash 1017」），指当时为 10-17 快照固定了版本。结论：公告曾用 1017 作版本标识，目录当前显示 `(latest)`；要确认实际跑哪个 snapshot 必须看 `/usage` 的 model id 或 dsh 的 `llm-commandcode` 配置。尝试抓 `api.commandcode.ai/provider/v1/models` 失败，故该项**未经检验**。

## 2. GOAT 额度的真实粒度：每模型一张 credits 表（2026-11-18 快照）

| 模型 | 输入 $/M | 输出 $/M | cache read $/M | 月 credits |
|---|---|---|---|---|
| DeepSeek V4.1 Flash (latest) | 0.15 | 0.60 | **0.003** | **$100** |
| GLM-5.3 Flash | 0.15 | 0.50 | **0.03** | **$100** |
| DeepSeek V4 Flash (latest) | 0.15 | 0.60 | 0.003 | $60 |
| DeepSeek V4.1 Flash Fast (latest) | 0.16 | 0.58 | 0.016 | $60 |
| DeepSeek V4 Pro (latest) | 0.66 | 1.98 | 0.022 | $20 |
| Qwen 3.8 Max | 2.00 | 6.00 | 0.25 | $20 |
| 其余 premium 档 | — | — | — | $10（Claude Haiku 5.5 例外，$20） |

叠加上层滚动窗口：**5 小时上限 $20、每周上限 $50**（GOAT 档，来自 Usage Limits 页）——都是**绝对金额**。$10 月费最多换 $100 credits，即官方所称 10x multiplier。

额度**已经变过至少三次**（GLM-5.3 Flash 线）：8-26 上线 40 credits（4x）→ 10-01 提到 $60（6x）→ 10-30 提到 $100 并声明「永久化，不再是限时促销」。11-05 把 DeepSeek V4.1 Flash 设为默认模型，**不改变上限**，只改变消耗速度。

## 3. OpenCode Go 是同一池 + 比例窗口，机制与 CC 不同

一手来源 `opencode.ai/docs/go`：

- 所有模型共用一个 allowance 池；每个模型有自己的 monthly limit，用量按「占该模型月限额的百分比」计入——官方例：$1.50 用在 $15 限额模型 = 月额度 10%；$6 用在 $60 限额模型 = 同样 10%。
- **5 小时上限 = 月额度 20%**，窗口从首次使用起算；**每周上限 = 50%**，周一 00:00 UTC 重置。即 OpenCode 是**比例**，CC 是**绝对金额**。
- 触顶可走 Extra Usage（Console credits）而不是直接拒绝；Go Teams 默认开启。
- API 入口 `https://opencode.ai/inference/go`，模型列表 `curl https://opencode.ai/inference/go/v1/models`；在 opencode 里用 `opencode-go/<model-id>`。
- 数据保留按模型列：GLM-5.3-Flash / GLM-5.3 / GLM-5.2 / Kimi 系列 **0 天**，Grok/GPT/Claude 30 天，Gemini 4 Argon 55 天。

## 4. 「$500 GLM 额度」未证实，三源互相冲突

- smzdm（11-17）：11-18 官宣「Operation GLM 第二阶段」为 $10/月最高 **$200** 的 GLM-5.3。
- 微博（11-17）：**$500**。
- opencode 仓库 PR #64382（11-16）：GLM-5.3 在 Go 上 $15 → **$100**，Go Plus 从 $120 → **$200**。

官方表格是 JS 渲染，静态抓取拿不到数字。**按未确认处理，不作决策依据**；需要时用浏览器渲染后再取。

## 5. 真正决定账单的不是 credits 面值，而是 cache read 单价

DeepSeek V4.1 Flash $0.003/M vs GLM-5.3 Flash $0.03/M，**差 10 倍**。长会话 agent 的缓存命中率官方自报约 98%，这个量级下 10 倍缓存差价比 credits 面值差更有杀伤力。

判断框架：`per-model credits × 5h/周窗口 × 目标模型 cache read 单价` → 折成自己的等价 token 预算。CC 的 5h 是硬性 $20；若 OpenCode $200 档成立，其 5h 为 $40（更宽），但 cache read 贵 10 倍。**免费模型不可作长期依赖**：CC 的 Beam 1.0 上线 10-20、退役 11-13（仅 24 天）；OpenCode 的 GLM-5.3-Flash Free 也在 2026-11-18 退役（见其 deprecated models 表）。

## 6. 取证路径与抓取障碍（下次别再撞）

- 有效：`commandcode.ai` 的 GOAT 页、Usage Limits 页、Changelog 页静态 HTML 可直读；`opencode.ai/docs/go` 正文静态可读（275–400 行附近即额度与隐私表）。
- 失败：`api.commandcode.ai/provider/v1/models`、`cc-sitemap.xml`、`cc-rss.xml` 均报 `server ignored Range (status 200)`（分片下载器被拒）；`cc-models.json` 同因失败；`cc-models-doc.html` 404；`x-profile.html` 500；经代理抓 jina 出现 `Tunnel connection failed ... ETIMEDOUT`。
- 结论：这类站点要么整页单次抓取（mode=single），要么直接放弃分片；模型全表优先从 `/docs` 页面 grep，不要指望 JSON 端点。

## 下一步（未执行）

把「per-model credits × 5h/周窗口 × cache read 单价」做成等价 token 预算表，挂在 `goat-usage.ps1` 看板旁，便于任一方改价后十秒内算出对自己的实际影响。
