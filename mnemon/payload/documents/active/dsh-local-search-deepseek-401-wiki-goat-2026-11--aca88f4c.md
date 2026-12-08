---
id: "aca88f4c-4c08-4353-90a9-0f6d0c02818a"
title: "dsh local-search：DeepSeek 搜索 401 根因与 wiki 英译改走 goat 网关（2026-11-09）"
description: "排查 deepseek 搜索源消失（旧 env key 401 → 熔断 600s）的根因与四处修复；wiki 英译从 DeepSeek 官方 API 改走 goat 网关，含 reasoning_effort:\"off\" 坑与模型实测矩阵；网关 key 热重载与\"换 key 只换网关\"约定。"
status: "active"
created_at: "2026-11-08T16:12:22.607Z"
updated_at: "2026-11-08T16:12:22.607Z"
content_hash: "7d0c9e2e87c0714ef38d627909b1d850f4d239ad36ca8d86f1f92b51e5c2afa2"
source_paths:
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/profiles/headless/cordis.patch.yml"
session_ids:
  - "a629a266-ec21-4a30-a05f-1f000aba8a84"
memory_body_ids:
  []
---

# dsh local-search：DeepSeek 搜索 401 根因与 wiki 英译改走 goat 网关

完成时间：2026-11-09。关联文档：`5acefe56`（DeepSeek 官方 key 资金隔离三层）、`e1471ba1`（第五源 deepseekSearch 实现交接）。

## 1. 现象与根因：deepseek 搜索源整段消失

现象：web_search 只剩 github / bing / wiki，没有 `[deepseek]` 块。`~/.dsh/logs/host-stdio.log` 成片是：

```
[local-search] deepseekSearch source failed: DeepSeek search HTTP 401:
  {"error":{"message":"Authentication Fails, Your api key: ****5409 is invalid", ...}}
[local-search] deepseekSearch source paused for 600s: ...
```

尾号 `5409` 是旧 key。`[Environment]::GetEnvironmentVariable('DEEPSEEK_API_KEY','User')` 里仍挂着它 —— 此前只清了 `.env`，没清 shell 环境变量。

根因链：
1. 插件 key 解析中 `process.env[envName]` **优先于** `.env` 文件（`index.js:798-800`：`const fromEnv = process.env[envName]; if (fromEnv) return ...`）。
2. desktop 上 `deepseekSearchApiKeyEnv` 的 patch 覆盖没有进到插件实例（`--dump-config` 在 headless 看得见，desktop 拿不到运行态，无法直接证明），`envName` 回落默认 `DEEPSEEK_API_KEY` → 命中旧 key → 401 → 源熔断 600s。

## 2. 四处修复

1. 清 Windows User 环境变量 `DEEPSEEK_API_KEY`（清后 User / Machine 均为空）。
2. 插件默认值改用专用名（`index.js:98`）：`deepseekSearchApiKeyEnv: 'DEEPSEEK_SEARCH_API_KEY'`，这样即使 patch 覆盖传不进去，也不会回落到通用名。
3. 按用户约束禁用 base 两个 DeepSeek 搜索 provider：`profiles/{desktop,web,headless}` 的 `cordis.patch.yml` 均加 `web-search-deepseek` / `web-deepseek-api` 的 `disabled: true`。验证：`dsh --profile headless --dump-config` 里两个 id 合并进同一 row 且 `disabled: true`。
4. `enableWikiTranslate` 先按「除 search 外不许用 DeepSeek 官方 API」关闭，后按用户新指示恢复并改走 goat（见第 3 节）。

Linux 残留：`systemctl --user` 环境里藏着第三把旧 key（尾号 `8264`）→ `unset-environment`；`~/.profile:38-39` 的 `export DEEPSEEK_API_KEY=$(grep ... ~/.dsh/.env)` 已注释。`mnemon` 的 embedding 走本地 Ollama（`http://localhost:11434` + `nomic-embed-text`），不碰官方 API。

## 3. wiki 英译改走 goat 网关

用户约束（原话）：「如果你需要把搜索的东西翻译成英文来匹配wiki,请不要用这个key,而是用goat的」。

改动 `D:/Toolbox/goat-gateway/dsh-plugin-local-search/index.js`（备份 `index.js.bak-20261109-pre-goat-translate`）：

| 项 | 之前 | 现在 |
|---|---|---|
| key | `deepseekSearchApiKey()`（官方） | `this.goatApiKey()` → `COMMANDCODE_API_KEY` |
| endpoint | `https://api.deepseek.com/chat/completions` | `cfg.wikiTranslateBaseUrl \|\| cfg.goatBaseUrl` = `http://127.0.0.1:8788/v1/chat/completions` |
| 模型 | `deepseek-chat` | `deepseek/deepseek-v4.1-flash-fast`（网关模型 id 带前缀） |
| 开关 | `enableWikiTranslate: false` | `true` |

新增可覆盖 config：`wikiTranslateBaseUrl` / `wikiTranslateApiKeyEnv` / `wikiTranslateReasoningEffort`（留空即复用 goat 那套配置）。

### 关键坑：goat 上的 deepseek 模型默认开 reasoning

`max_tokens: 64` 会被 `reasoning_content` 吃光，`content` 返回空串：

```
{"choices":[{"message":{"content":"","reasoning_content":"We need answer...","finish_reason":"length"}}]}
```

请求必须带 `reasoning_effort: "off"`。实测（`curl 127.0.0.1:8788/v1/chat/completions`，翻译「拉格朗日乘子的几何意义」）：

| 模型 | 设置 | 结果 |
|---|---|---|
| `deepseek/deepseek-v4.1-flash-fast` | off | 1721ms · `The geometric meaning of Lagrange multipliers.` |
| `deepseek/deepseek-v4-flash` | off | 2056ms · 正常 |
| `deepseek/deepseek-v4-flash-fast` | off | 923ms · **返回空，弃用** |
| `gpt-6-luna` | 默认 | 2786ms · 正常 |
| 任意 | 无 off | content 为空 |

插件内验证 `buildWikiQueries`（走网关，不碰官方 API）：`"全局解释器锁"` → `["全局解释器锁","Global interpreter lock"]`（1547ms）；`"Python 全局解释器锁"` → 补 `"Python global interpreter lock"`（2016ms）；`"拉格朗日乘子"` → 补 `"Lagrange multiplier"`（1773ms）；`"Python GIL"` 无 CJK 不翻译（0ms）。`selftest` Windows + Linux 各跑一遍，14 组全过。

## 4. 网关 key 语义（用户约定）

用户原话：「注意,goat的意思是网关,我以后替换goat的key只替换网关的」。

- 网关**丢弃**客户端 `Authorization`，换成选中的 `keyEntry.key`（`gateway.mjs:1049` / `:1078`）。`keys.json` 现有两条：`{name:"163", weight:1, enabled:false}`、`{name:"qq", weight:3, enabled:true}`。
- 因此 dsh 侧 `.env` 里的 `COMMANDCODE_API_KEY` 只是「能连上网关」的占位符，值不被网关校验。
- 换上游 key 只改 `D:/Toolbox/goat-gateway/keys.json`（或 `key-set.mjs`）：`loadKeys()` 按 mtime 热重载，**不用重启进程**（`gateway.mjs:115` 注释、`:224`）。翻译链路自动跟随，插件与 dsh 配置无需改动。
- 换 DeepSeek Search key 仍需重启 dsh：`deepseekSearchKeyCache` / `goatKeyCache` 都是进程内永久缓存（`if (this.xxx !== undefined) return`）。可选改进（未实施）：给 cache 加 TTL 或 401/403 时失效重读。

## 5. 遗留项

- Windows dsh 需重启一次才加载上述四项（bundle 不参与 HMR）。
- Linux 3080 手动实例 `pid 1560321` 未重启；3081 已重启并加载新代码。
- 旧 key（尾号 `5409`、`8264` 等）建议去后台 revoke；revoke 后删除 `.env.bak-20261108-pre-ds-search-key`。
