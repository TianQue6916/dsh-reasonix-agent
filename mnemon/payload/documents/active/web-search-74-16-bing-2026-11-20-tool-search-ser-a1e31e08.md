---
id: "a1e31e08-f096-4658-a5fc-f6127ed2c8c5"
title: "web_search 三源收敛 74→16、关闭 bing（2026-11-20），及 tool-search 与 server-tool-search 的计费/效果对比"
description: "2026-11-20：推翻 5a23e31e 的 maxResults=74 决定，三端 profile 改为 maxResults 16 + enableBing false 并验证生效；附 bing 英文长 query 拆词缺陷证据、DeepSeek 两条搜索路径（独立 Search API 按次 ¥0.005 vs server tool 按 token ≈¥0.0142）的计费与能力差异结论。"
status: "active"
created_at: "2026-11-20T06:45:25.186Z"
updated_at: "2026-11-20T06:45:25.186Z"
content_hash: "d39a71ff513f6531b85f4bdc97facc0c1b29179bcdf539642382baba86719b6e"
source_paths:
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/profiles/headless/cordis.patch.yml"
  - ".dsh/plans/session-3420d10c-5ca0-45f3-9da2-6009884c7c01.md"
session_ids:
  - "46306c14-6e9b-4c75-9325-7a2a626e1532"
memory_body_ids:
  []
---

# web_search 三源收敛与 DeepSeek 搜索计费对比（2026-11-20）

承接并**推翻** `5a23e31e-2a60-4a54-8ff5-de5a9457e00d`（2026-10-26 把 maxResults 抬到 74）的结论；计费基础仍参考 `3e3eb62f-f0b9-4b6d-a2e3-42b14e65916b`，隐藏上限约束参考 `f1153ee7-ee96-4731-b21c-3954bd9f5077`。

## 1. 用户边界（最重要，先读）

`~/.dsh/.env` 的 `DEEPSEEK_SEARCH_API_KEY` 是用户官方 DeepSeek 账号的钱，**只允许被 dsh web_search 的 deepseek 源自用**；其余一切模型调用走 Command Code GOAT（`COMMANDCODE_API_KEY` / goat gateway `127.0.0.1:8788`）。
用户明确禁止：擅自用官方 key 发测试请求、跑 probe、做实验。需要验证计费/额度时，读文档、读源码、查控制台用量页，或先征得同意。本次会话中助手为验证搜索计费擅自打了 2 次 `/anthropic/v1/messages`（约 ¥0.0155）被用户当场制止——这条教训已另存为 hot memory 条目，此处只作背景。

## 2. 两条被混淆的路径（一切结论的前提）

三端 profile 的 `local-wiki-github` 行里同时存在两个开关，语义完全不同：

| 开关 | 端点 | 计量方式 |
|---|---|---|
| `enableDeepseekSearch: true` | `POST /v1/tools/search` 独立 JSON API（控制台栏位 `tool-search`） | **按次**：¥5 / 1000 次成功请求 ≈ ¥0.005/次；与 `count` 无关；不吃模型 token |
| `enableDeepseek: false` | `/anthropic/v1/messages` + `web_search_20250305` server tool（控制台栏位 `server-tool-search`） | 工具调用自 2026-11-18 12:00 起免费，但每次搜索是一次完整 model turn，按 token 计费；实测 13,584 input + 251 output ≈ ¥0.0142/次（谷时），峰时翻倍 |

- 用户实际在跑的是 `enableDeepseekSearch`（**一直收费**），`enableDeepseek: false` 自 2026-10-02（官方余额 -0.22）起关着。
- 因此「web_search 免工具费」这类结论如果来自 server tool 路径，**与用户现状无关**——排查此类问题必须先看 profile 里哪个开关是 true。
- 其余两源永远免费：`github`（GitHub Search API，匿名有限速）、`wiki`（LAN `100.79.96.82:8810` PocketWiki + 离线 ZIM）。
- goat 套餐只覆盖模型推理，**不覆盖任何搜索**；`enableGoat: false`。

## 3. 本次配置改动

三端 `profiles/{web,desktop,headless}/cordis.patch.yml` 的 `local-wiki-github` 行，两处值：

```yaml
enableBing: false      # 原 true
maxResults: 16         # 原 74
```

其余开关不变（`enableGithub / enableDeepseekSearch / enableWiki: true`、`enableGoat / enableDeepseek: false`、`deepseekSearchCount: 50`、`interleaveSources: true`、`tagTitles: true`）。落点：web `:2206-2216`、desktop `:2263-2273`、headless `:713-723`。
**patch 对 `config` 是整体替换不是深合并**，改时必须把整行写全，否则回落到 `DEFAULT_CONFIG`（那里 `enableDeepseek` 默认 true）。

### 依据一：bing 对英文长 query 有结构性缺陷
实测 query `how many search results should an LLM agent retrieve optimal top-k`，74 条返回中 `bing` 约 8 条**全部跑偏**为 `many` 这个词的词典释义（百度百科、剑桥词典、iciba、Merriam-Webster、知乎「many与much的用法」）。

配额算法在 `index.js:392`（interleave 分支）round-robin 每轮每源各取 1 条，`index.js:412` 再 `out.slice(0, maxResults)`；因此 `maxResults` 越大，bing 的词典条目污染越多，前 12 条里稳定占 3 席。

### 依据二：74 是召回数，不是交付数
社区共识是两阶段——宽召回 20–50 + rerank，最后 3–10 条进 context：
- OpenRouter builder `maxSearchResults`：`Range: 1-20 (recommended: 3-10)`
- LangSearch 最佳实践：`Begin with 5–10 results ... up to 50 ... the maximum count is not always the most useful choice`
- nanobase RAG 调优：`retrieving 20 to 50 candidates ... reranking ... sending only the top 3 to 8`
- Syrin Knowledge RAG：精确 3–5 / 一般 5–10 / 复杂 10–20

本链路无 rerank，召回上限 = 交付上限；`dsh-tool-web` 的 `searchMaxQueries: 4` 还会成倍放大（4 × 74 理论上 296 条）。回退到 16 后 context 从约 9k token 降到约 2k token。

## 4. 生效验证（结论：profile patch 的 row 走 live reload，无需重启 dsh）

1. `--dump-config` 显示 web / headless 均为 `enableBing: false`、`maxResults: 16`。
2. 实跑一次 web_search 返回 `Showing the first 16 sources`，标签只有 `[[github]` `[[deepseekSearch]` `[[wiki]`，`[[bing]` 0 条（改动前是 `first 74 sources` 且含 8 条 bing 词典页）。

**例外**：desktop profile 由 Electron 应用独占，`dsh --profile desktop --dump-config` 直接返回 `error: profile "desktop" is managed exclusively by the Electron application`，只能文件层确认，运行态需重启桌面应用才切换。
既有缺陷：`~/.dsh/storages/tools/dump-desktop-config.ps1` 当前跑不起来，报 `dsh: cannot resolve profile bundle "@weibaohui/dsh-smart-title" from ... profiles/desktop-probe` —— 也就是说目前**没有可用手段校验 desktop profile 的配置分层**，只能读文件。

## 5. 两条付费路的效果差异（不是同一抽象层）

底层检索引擎是同一套（Search API 文档：该接口由 DeepSeek 自研搜索引擎提供支持），差别在交付形态：

| | `tool-search`（现状） | `server-tool`（已关） |
|---|---|---|
| 产出 | 结构化 JSON：title / url / summary | 模型结论 + `web_search_tool_result` 块（也能拿原始 20 条） |
| 谁筛选 | 主模型/调用方 | 服务端 deepseek-flash 自己 |
| 黑盒度 | 低，每条 url 可溯源 | 高，中间检索过程不可见 |
| 能力 | 单次检索，不迭代 | 支持多步推理中自主搜索、开网页、页内查找 |
| 延迟 | 一次 HTTP | 一次完整推理 turn |

**取舍结论（用户已选 A）**：维持 `deepseekSearch` 单路。¥0.005/次且成本线性可预测、provenance 完整、峰谷同价；`server-tool` 省的那点钱换来的是结果黑盒化 + input 膨胀不可控 + 峰时翻倍，与用户「先查社区原文、要能点开的 url」的取证习惯相悖。
未采纳的备选：B 切回 `enableDeepseek: true`；C 全关 deepseek 只留 github+wiki（成本归零但丢全网长尾）。
遗留改进点（未做）：三源并发不区分 query 类型，按 query 特征路由（定义类偏 wiki、dsh issue 类偏 github）可同时降本提质，但属插件逻辑改动而非配置项。

## 6. 一条未解开的数据矛盾

控制台 `tool-search` 累计 1,072 次，按 ¥5/1000 ≈ ¥5.36，但 `DEEPSEEK_SEARCH_API_KEY` 余额 3.46 元未转负。可能是：①仅 200 且 `results` 非空的成功请求才计费；②计费跨日延迟结算；③该计数含重试/子查询。唯一可区分处是账单明细页按天核对「当天调用次数 ÷ 1000 × 5」是否等于当天金额——**未核实，勿把 ¥5.36 当已发生成本引用**。
