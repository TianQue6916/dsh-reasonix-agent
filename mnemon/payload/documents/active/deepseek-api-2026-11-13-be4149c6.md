---
id: "be4149c6-06c2-4cb1-af62-89db15f46ba3"
title: "DeepSeek 全家桶应用 API（2026-11-13）能力盘点与搜索计费口径变更"
description: "2026-11-20 调研：DeepSeek 于 2026-11-13 开放「全家桶应用 API」（联网工具/文件输入/阅读链接/OCR/ASR/TTS/Search/Fetch），以及 2026-11-18 12:00 起的计费口径——模型触发的服务端搜索工具免费、独立 Search/Fetch API 仍按次收费。含 dsh web_search 走哪条计费路径的代码证据、OCR 对用户手写笔记扫描件的可行性评估与限制、Files API 永久有效陷阱。"
status: "active"
created_at: "2026-11-20T06:23:16.052Z"
updated_at: "2026-11-20T06:23:16.052Z"
content_hash: "66162b24c4a6630ece224b9fddedbddb096bc107a6d422987f6344d064f6e233"
source_paths:
  - ".dsh/.learn/run/dsdoc"
  - ".dsh/.env"
  - ".dsh/.learn/run/dsdoc/pricing.md"
  - ".dsh/.learn/run/dsdoc/search.md"
  - ".dsh/.learn/run/dsdoc/web_tools.md"
  - ".dsh/.learn/run/dsdoc/ocr.md"
  - ".dsh/.learn/run/dsdoc/files_api.md"
  - ".dsh/.learn/run/dsdoc/news261113.md"
session_ids:
  - "ff4e0fe2-4792-4be0-82b9-6f726b3012b5"
memory_body_ids:
  []
---

# DeepSeek 全家桶应用 API（2026-11-13）与搜索计费口径变更

调研时间 2026-11-20。触发问题是用户看到 DeepSeek 官网列出的约 20 项能力，问「这些是什么、有没有我能用的、搜索是不是不计费了、我的 websearch 还用不用付费」。

六个官方页面已抓取到本地可复查：`C:\Users\27063\.dsh\.learn\run\dsdoc\`（`news261113.md`、`pricing.md`、`search.md`、`web_tools.md`、`ocr.md`、`files_api.md`）。

## 本质：不是新模型，是把 App 的工具层开成 API

公告原文 <https://api-docs.deepseek.com/zh-cn/news/news261113/>。发布前若要在程序里做「搜索 + 读链接 + 读 PDF + 语音」，需自行对接一堆第三方；现在这些能力要么是模型请求里的一个 `tools` 声明（服务端执行，客户端不跑工具），要么是一个独立 HTTP 端点。官方同时开源了前端 Demo（<https://cdn.deepseek.com/chat-demo>、<https://github.com/deepseek-ai/chat-demo>）。

按**收费方式**分类才是关键判据（而非按功能分类）：

| 组 | 条目 | 收费方式 |
|---|---|---|
| 模型侧参数 | FIM 补全（Beta）、JSON Output、Tool Calls、图像理解 | 仅 token |
| 服务端工具 | `deepseek_web_search`、`deepseek_read_url` | 2026-11-18 12:00 起工具调用本身免费，结果拼入 context 按 token 计 |
| 独立工具 API | Search、Fetch、OCR、TTS、ASR | 按次 / 按页 / 按字符计费 |
| Chatbot 参数 | 会话标题、用户元信息标记、模型内容安全 `safety_check`、文件解析 | 多为 token；文件解析按页 |
| 兼容协议 | Responses API、Anthropic API | 同能力不同协议壳 |

「上下文硬盘缓存」是既有能力（Context Caching on Disk，自动生效，命中前缀按 flash 谷时 0.02 元/M 计），不是本次新增。

## 搜索计费：不是「免费了」，是「计费口径换了」

`pricing.md` 原文：自北京时间 2026-11-18 12:00 起，**调用模型时触发的**服务端搜索、网页抓取，其**工具调用本身**不再计费；结果拼接到上下文参与推理，**按 model token 用量**计费。触发口径明确列了三项：联网工具、Anthropic API 的 `web_search`、Responses API 的 `web_search`。

同页未被取消的对照表：Search API（文字）¥5 / 1000 次**成功**请求；Fetch API ¥5 / 1000 次成功请求。

所以：**「模型自己搜」取消工具费、改由 token 承担；「程序直接搜」照旧按次收钱。** 11-13 发布到 11-18 之间服务端工具是收费的，五天后官方才把这一笔取消——这解释了「听说免费了」与旧文档 ¥5/1000 的冲突。

## dsh 的 web_search 花谁的钱（代码证据）

走的是 `@deepseek-ai/dsh-web-search-deepseek`，不是自研实现：

- `lib/index.js:20` `DEEPSEEK_DEFAULT_BASE_URL = "https://api.deepseek.com/anthropic/v1"`
- `lib/index.js:22` `DEEPSEEK_DEFAULT_MODEL = "deepseek-v4-flash"`
- `lib/index.js:119` `{ type: "web_search_20250305", name: "web_search" }`

凭证在 `~/.dsh/.env` 的 `DEEPSEEK_SEARCH_API_KEY`（与主对话 key 隔离，见文档 `5acefe56-e36f-41cf-af47-8c66326900ad`）。

**结论：dsh 的 deepseek 源正落在豁免条款点名的「Anthropic API 的 `web_search` 工具」上，2026-11-18 12:00 起无工具费，只剩 token。** 但「只剩 token」不等于免费——每次搜索是一次完整 model turn，搜索结果块回灌 context 按 input 计价：单 query 约 10–20k input ≈ 0.01–0.02 元（flash 谷时 1 元/M 未命中输入）；`searchMaxQueries: 4` 打满 ≈ 0.04–0.08 元/次，峰时翻倍。对照 2026-10-01 关掉的 goat 源实测 $0.0383/次 ≈ 0.27 元，贵 10–20 倍——关掉它的理由未变。

注意这是估算而非账本读数。直连 Search API 的历史方案与 key 隔离细节见 `3e3eb62f-f0b9-4b6d-a2e3-42b14e65916b`，本文与其不冲突：那条路仍按次收费，只是现在有了更便宜的服务端工具路径。

## 对用户真正可用的只有 OCR 一条

判据：解决当前真实卡点，且比现有替代便宜。

**OCR**：`POST https://api.deepseek.com/v1/tools/ocr`，multipart 传 `file` + `purpose`（`text_recognition` | `rich_layout_recognition`）。¥1.5 / 1000 页 ≈ 0.0015 元/页，Strang 那本 600 页约 0.9 元。限制：文件 ≤100 MiB、≤1000 页、上传需 120 秒内且停顿不超 30 秒、从上传起总时长 180 秒（超时分别 413/408）。支持 PDF/Word/PPT 与 PNG/JPEG/WebP/GIF/BMP/TIFF，格式按内容判断。

用户的学习笔记是手写批注扫描件且无文本层，所以这是唯一有刚需的能力。**但手写体识别率是未验证结论**——官方文档通篇未提手写，服务目标是 App 文档场景。验证动作：先拿一页真实扫描件跑通，成本不到 1 分钱，跑不通则整条路对用户不成立。

**不该用的四条：**
- 独立 Search/Fetch API（0.005 元/次）：已有 dsh 三源聚合 `web_search`，更便宜，无替换理由。
- 图像理解：仅 `deepseek-flash` 支持，`deepseek-v4-pro` **不支持**（pricing 页功能表原文），用 pro 读公式截图会直接报错。
- TTS / ASR（限时 5 折：ASR 0.39 元/小时、TTS 1.5 元/万字）：尚无载体。
- 构建 Chatbot 那组（会话标题、`safety_check`）：只对**对外发布的产品**有意义；官方写明对外提供服务务必开启该参数，属合规义务。`bilingual-ocw-translator` 若将来公开给别人用则不可省，自用则完全不用碰。

## 两个容易踩的坑

1. **Files API 上传的文件默认永久有效**：只有传 `expires_after[seconds]`（3600–2592000，1 小时到 30 天，且 `anchor` 必须为 `created_at`）才过期。走 OCR 端点不落 Files API（文档明说文件不入库、不交给对话模型），走 Files API 则留下。
2. **`deepseek-v4-flash` 已是旧名**：pricing 页脚注说明请求仍可用，实际由 `DeepSeek-V4.1-Flash-1017` 提供服务并按 Flash 计价；dsh 插件里写死旧名，暂不吃亏，但这是插件替用户做的兼容决定。

## 下一步

用一页真实手写批注扫描件跑通 OCR，验证识别率；成功再谈整本教材，失败则放弃该路径。
