---
id: "6a00652f-150c-49f5-a8f6-495b0a3c279e"
title: "Firefox 内置翻译（Bergamot）模型下载停滞：根因与本地 CDN 镜像绕行方案（2026-11-12）"
description: "Windows 上 Firefox en→zh-Hans 内置翻译一直转圈的可复现根因：attachments CDN 限速约 11 KB/s + 本地 Remote Settings records 为空且 v2 collection 无离线 dump；附实测数据、base_attachments_url 重定向 pref 机制、本地镜像与 fix_prefs.py 的改造步骤和待确认前置条件。"
status: "active"
created_at: "2026-11-12T16:48:57.792Z"
updated_at: "2026-11-12T16:48:57.792Z"
content_hash: "196eaf0e46403feebc42a64740d88769bf024fef0f2147a5e2357263ea122daa"
source_paths:
  - ".dsh/PLAN.d/firefox-translations/fix_prefs.py"
  - ".dsh/scratch/rs-mirror"
session_ids:
  - "2dcd8670-9e56-426f-9e5b-75ee088f0652"
memory_body_ids:
  []
---

# Firefox 内置翻译模型下载停滞：根因与本地镜像绕行（2026-11-12）

会话：`2dcd8670-9e56-426f-9e5b-75ee088f0652`，工作目录 `C:\Users\27063`。

## 症状与结论

`about:translations` / 网页翻译选 `en→zh-Hans` 后只有 spinner、无进度、长时间无结果。结论：不是功能损坏，而是**模型附件下载被线路限速到几乎不动**，叠加**本地 Remote Settings records 为空且 v2 collection 无离线 dump 兜底**。

- Bergamot 不是云端 API，需先下载语言包：`en→zh-Hans` 合计约 37 MB（model 附件 32.9 MB / 解压 43.8 MB + lex 2.5 MB + srcvocab 0.35 MB + trgvocab 0.35 MB + wasm 1.2 MB）。
- Firefox 内置下载是**单流 + 串行**，UI 不显示字节进度，因此表现为"点了没反应"。

## 实测数据（同一网络环境）

| 测法 | 速度 | 结果 |
|---|---|---|
| curl 单流，60 s 上限 | ~10.9 KB/s | 654243 / 32923790 B，外推约 50 分钟 |
| 自研 `fetch_file` 17 路并发分片 | ~131 KB/s | 31.4 MB / 251.857 s |
| 附件中 1.2 MB 的 wasm，单流 | 0.011 MB/s | 114 s |
| 本地镜像 `http.server` 取 32.9 MB | — | 0.109 s（HTTP 200） |

并发把速度提高约 12 倍仍不够快，说明瓶颈在 CDN 侧对该链路的限速而非本机。

## attachment 记录（服务端 main-workspace，`translations-models-v2` / `translations-wasm-v2`）

| fileType | location | size | sha256 |
|---|---|---|---|
| lex | `main-workspace/translations-models-v2/900beaed-2dba-4a88-ad7c-852ec9e73f6a.zst` | 2499275 | `c7e4b2ee202e6cf526d07f9c5a47b759ba32b0b42a5353d3db4ee1ff3bfb5217` |
| srcvocab | `main-workspace/translations-models-v2/83278466-fec4-4944-a99d-c2372fa9de88.zst` | 348078 | `ec495ad8f0c80ba4eae5ac3b9a8e2ccb4a3a7becb1992efcfea5f4653ffdece1` |
| trgvocab | `main-workspace/translations-models-v2/84236654-1b66-42fc-9ba2-74c37f27e5eb.zst` | 354994 | `25c6c984a7556cb6478b9f1748ff68d8fd433c0e7d472bfdbd4d64a2dffa21f1` |
| model | `main-workspace/translations-models-v2/321191b6-2c42-4bca-84ec-b7b074b67bd6.zst` | 32923790 | `f0c96e546b0af7c1fe84647d450b1eba0b0591c167e1ead135b334e4b54f6e08` |
| wasm | `main-workspace/translations-wasm-v2/a76f9efe-b185-4a7f-9c3b-5f5d216d12e6.zst` | 1211955 | `327fcfc7b7e9d95f6fa0844ebf899cfc05469872ef02d3aef5783182839a6255` |

服务端根路径返回的 capabilities：`attachments.base_url = https://firefox-settings-attachments.cdn.mozilla.net/`。

已全部落地到 `C:\Users\27063\.dsh\scratch\rs-mirror\main-workspace/...`，目录结构与 `location` 一致，逐个 sha256 校验通过。

## 空 records 的第二层问题

- `%APPDATA%\Mozilla\Firefox\Profiles\ey75op29.default-release\settings\data.safe.bin` 仅 **1160 字节**，内容只有 `v1-settings-sync` 同步戳，**零条 records**，`models/` 目录不存在；服务端实际有 404 条 models record（`en→zh-Hans` 齐全，`filter_expression` 为空）。
- `omni.ja` 内只有 `defaults/settings/main/translations-models.json` 与 `translations-wasm.json`（**v1** 离线 dump），而 145+ 用的是 `translations-models-v2` / `translations-wasm-v2`（`TranslationsUtils.mjs:39-49` 硬编码）——**v2 没有离线 dump**，Remote Settings 一旦为空语言列表就空转。
- 与此相符的是 Bug 1815793 描述的行为：Remote Settings 出问题时 JS 客户端返回空列表、不报错，UI 只剩空状态。145 起切换到 `translations-wasm-v2` 见 Bug 1994209。

## 机制：唯一需要改的入口是 `services.settings.base_attachments_url`

`modules/services-settings/Utils.sys.mjs`（`omni.ja` 内）的 `baseAttachmentsURL()`：

- pref `services.settings.base_attachments_url`（默认 `""`）按 `server_url|attachments_url` 存储；
- 若 `server_url == Utils.SERVER_URL` 且 attachments 部分匹配 `^https?://(.+)/$`，则**跳过服务器 capabilities 探测直接使用第二段**；
- 否则回落到 `GET {SERVER_URL}/` 读取 capabilities。

`Attachments.sys.mjs` 的 `downloadAsBytes` 用 `baseAttachmentsURL() + record.attachment.location` 取文件，随后 `checkContentHash(buffer, size, hash)` 校验，hash 不符会重试。因此镜像只要字节完全一致即可无缝通过。

## 绕行方案（已备好，尚未执行）

1. 本地镜像：`.dsh/scratch/rs-mirror` 用 `python -m http.server 8765`（`pythonw` 后台）绑定 `127.0.0.1:8765`。
2. `C:\Users\27063\.dsh\PLAN.d\firefox-translations\fix_prefs.py` 做三件事（先备份 `prefs.js` 与 settings store）：
   - 清除 `services.settings.last_etag`（当前值导致持续 304、records 永不回填）；
   - 删除那个空的 settings store；
   - 设 `services.settings.base_attachments_url = "https://firefox.settings.services.mozilla.com/v2|http://127.0.0.1:8765/"`（单点改动、易回滚）。
3. 脚本前需**完全退出 Firefox**（`Ctrl+Shift+Q`，确认无 `firefox.exe`），因为运行中的浏览器会覆盖 `prefs.js`。
4. 之后模型走本地、Bergamot 本地推理，翻译不再依赖网络。

备选：B 换走云端的扩展（沉浸式翻译 / TWP）；C 给 Firefox 挂全局代理后重测 CDN 速度再决定。

## 待确认 / 风险

- pref 修改需浏览器完全退出，本次会话结束时该动作尚未发生；改完是否 304/记录回填正常仍需实测 `about:translations`。
- 若 Firefox 后续改用 v2 之外的 collection 名，pref 中的 `|` 前段 `SERVER_URL` 需同步。
- 本次未引入新依赖，因此没有记入 star-ledger。

## 证据来源

- `C:\Program Files\Mozilla Firefox\omni.ja` 内：`actors/TranslationsParent.sys.mjs`、`modules/services-settings/{Attachments,Utils,RemoteSettingsClient,Database}.sys.mjs`、`defaults/settings/main/translations-{models,wasm}.json`。
- `.dsh/PLAN.d/firefox-translations/fix_prefs.py`、`.dsh/scratch/rs-mirror/`、`.dsh/storages/tools/run-hidden.exe`。
- Bugzilla：1815793（Remote Settings 故障时翻译语言列表为空）、1994209（145 起切 `translations-wasm-v2`）。
