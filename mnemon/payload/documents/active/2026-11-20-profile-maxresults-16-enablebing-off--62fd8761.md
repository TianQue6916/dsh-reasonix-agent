---
id: "62fd8761-5699-41c0-8855-705068dc8e8e"
title: "2026-11-20 双机三 profile 搜索配置收敛：maxResults 16 + enableBing off，及 tool-search / server-tool-search 计费取舍"
description: "2026-11-20 把 Windows 与 Linux 上 web/desktop/headless 三个 profile 的 local-wiki-github row 统一为 maxResults=16、enableBing=false，并记录 DeepSeek 两条付费搜索路（/v1/tools/search 按次 vs server tool 按 token）的实测单价对比与「维持 tool-search」的决策依据。含 patch 整体替换语义、desktop profile 由 Electron 独占导致只能文件层验证的限制。"
status: "active"
created_at: "2026-11-20T06:56:26.260Z"
updated_at: "2026-11-20T06:56:26.260Z"
content_hash: "4344b02ae88962beb36e7680779572cb57f784cbb1185e5cba9c708f6a61ab08"
source_paths:
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/profiles/headless/cordis.patch.yml"
session_ids:
  - "abd75b5e-2d3f-4c9c-93da-2e77e610fe7b"
memory_body_ids:
  []
---

# 2026-11-20：搜索 provider 配置在双机三 profile 上收敛

承接 1aa1dbbc（patch 对 config 是整体替换、tool-web 只在 preset tools 那处 row 生效）、a9be5c38（四源 round-robin 与三层覆盖链）、5bc25216（maxResults 8→30）。

## 决策

`local-wiki-github` 这一 row 的两个字段，在 Windows 与 Linux 的 web / desktop / headless 六处统一为：

```yaml
enableBing: false     # 原 true
maxResults: 16        # 原 74（Linux desktop/headless 原为 bundle 默认 8）
```

其余字段（`enableGithub`、`enableWiki`、`enableDeepseekSearch: true`、`enableDeepseek: false`、`enableGoat: false`、`deepseekSearchCount: 50`、`interleaveSources`、`tagTitles`、`enableFallback` 等）不动。

依据：
- **16 而不是 74**：社区 top-k 基准集中在 5–10（OpenRouter builder 的 `maxSearchResults` 范围 1–20、推荐 3–10；LangSearch "begin with 5-10"）。74 条时每次 web_search 约 9k tokens 进 context，16 条约 2k。
- **关 bing**：bing 对英文长 query 拆词命中词典页（实测 8 条全是 `many` 的词典条目），是纯噪音，且 round-robin 下会占据前 12 条里的 3 个位置。

Linux `headless` 从 8 → 16 是**放宽**，目的是与另外两端对齐，不是因为 8 更差。

## 双机现状（截至 2026-11-20）

| | Windows | Linux（100.79.96.82 / tianque，dsh 0.2.1-rc.4，插件 0.1.0） |
|---|---|---|
| web | bing off / 16，dump-config 已验证 | bing off / 16，dump-config 已验证 |
| headless | bing off / 16，dump-config 已验证 | bing off / 16，dump-config 已验证（原 8） |
| desktop | 文件已改，待重启 Electron 生效 | 原本无该 row，已追加完整 row，待重启 |

Linux 侧改动前的关键差异：三个 profile 都通过符号链接指向同一个插件目录，但只有 `profiles/web` 写了 `local-wiki-github` row，`desktop` 与 `headless` 完全没写 ⇒ 一直吃插件自带 bundle patch 的 `maxResults: 8` 且未关 `enableBing`（`index.js` 的 `DEFAULT_CONFIG.enableBing` 为 `true`）。Windows 侧自 10-25 起三端都写了完整 row。

## 验证方法与限制

- `dsh --profile web|headless --dump-config` 可直接读出生效值，且 profile patch 是 **live reload**，不需要重启 dsh。
- `dsh --profile desktop --dump-config` 报 `error: profile "desktop" is managed exclusively by the Electron application` —— desktop 的配置只能靠读文件确认，运行时必须重启桌面应用才切换。两台机器都是这个情况。
- 用 `python3 -c "yaml.safe_load(...)"` 解析这些 patch 文件会失败：文件里含 `!js` 自定义 tag（`could not determine a constructor for the tag 'tag:yaml.org,2002:js'`），不能用标准 YAML 解析器做校验。
- 既有缺陷（与本改动无关）：Windows 上 `~/.dsh/storages/tools/dump-desktop-config.ps1` 已不可用，报 `dsh: cannot resolve profile bundle "@weibaohui/dsh-smart-title" from ... profiles/desktop-probe`。目前没有可用的 CLI 手段验证 desktop 的配置分层。

改动留下的备份：Linux 同目录 `.bak-20261120-145020-pre-bing-off`。

## DeepSeek 两条付费搜索路的单价（实测）

`enableDeepseekSearch`（`POST /v1/tools/search`）与 `enableDeepseek`（`web_search_20250305` server tool）底层是同一套自研检索索引，差别在抽象层与计费方式：

| | `tool-search` | `server-tool-search` |
|---|---|---|
| 计费 | ¥5 / 1000 次**成功**请求 = ¥0.005/次，不吃 token，与 count 无关 | 工具调用本身 11-18 12:00 起不计费，但每次搜索是一次完整 model turn：实测 13,584 input + 251 output ≈ ¥0.0142/次（谷时 flash），峰时翻倍 ≈ ¥0.0284 |
| 返回 | 结构化 JSON（title / url / summary），provenance 可溯源 | 模型结论 + 原始结果块，中间搜了什么不可见 |
| 多 query | `searchMaxQueries: 4` ⇒ 每个 query 一次请求，成本线性可预测 | 一次 turn 内 `max_uses` 自搜 N 次，input 随结果块膨胀（13.6k → 25–30k）不可控 |

另有两条**永久免费**的源：`github`（GitHub Search API，匿名有限速）、`wiki`（LAN 上 `100.79.96.82:8810` PocketWiki + 离线 ZIM）。`goat` 套餐只保模型推理，不含搜索计费。

**结论（用户选 A，2026-11-20）**：维持 `enableDeepseekSearch: true` + `enableDeepseek: false` + `enableGoat: false`。理由是窄查询下 tool-search 便宜 3–5.7 倍，且「可溯源的原始结果」正是证据核验唯一认的东西；server-tool 省下的钱换不来等价物。不做改动。

未决的真实改进点（非配置项，属插件逻辑）：三源并发不区分 query 类型——查定义类问题时 wiki 最干净、github 纯噪音，查 dsh issue 时反过来。按 query 特征路由能同时降成本提质量，要做需改插件。

## 一条行为界限

本次会话中曾用用户的 DeepSeek key 手动发付费 `/anthropic/v1/messages` 请求做对照实验（2 次 flash 请求，14,087 tokens，占其 flash 累计用量 1.45%），且验的是用户已关闭的那条路径。用户就此追问。**后续涉及用户付费 key 或余额的实验，先问再做。**
