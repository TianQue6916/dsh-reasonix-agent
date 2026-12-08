---
id: "7290b1a9-87f3-4905-bf42-0925b57c410d"
title: "web_search 密钥隔离迁移：DEEPSEEK_SEARCH_API_KEY 专用变量（Windows + Linux 天阙机，含 profile patch 全量替换语义）"
description: "2026-11-08 把 dsh-plugin-local-search 的 deepseekSearch 源改用专用 env DEEPSEEK_SEARCH_API_KEY 的双机迁移交接：为何不能沿用 DEEPSEEK_API_KEY（base 两个官方 provider 同读）、profile patch 的 config 是整体替换而非深 merge、必须重启进程的两条理由、Linux 天阙机结构差异与遗留项。"
status: "active"
created_at: "2026-11-07T17:23:50.032Z"
updated_at: "2026-11-07T17:23:50.032Z"
content_hash: "2245deac90a41357762cf371338c5d5cf9b9eeb7d7a0b58c51a9453c7ad9b3b1"
source_paths:
  - ".dsh/.env"
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/profiles/headless/cordis.patch.yml"
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/profiles/web/package.json"
  - ".dsh/profiles/desktop/package.json"
session_ids:
  - "e405ba0b-5d21-4dc6-973c-ee638750dfa5"
memory_body_ids:
  []
---

# web_search 密钥隔离：专用 env `DEEPSEEK_SEARCH_API_KEY`

完成时间：2026-11-08。动机来自用户明确约束：

> search 工具只用新给的那把 key；这个工具是用户自定义过的，别搞错。

所以目标不是"换掉 `.env` 里那行的值"，而是让这把 key **在命名层面**就只能被 `dsh-plugin-local-search` 的 `deepseekSearch` 源读到。

## 1. 为什么不能沿用 `DEEPSEEK_API_KEY`

`dsh --profile headless --dump-config` 显示 `@deepseek-ai/dsh-base` 自带两个 consumer 读同一个变量：

```yaml
- id: web-search-deepseek   config: { apiKeyEnv: DEEPSEEK_API_KEY }
- id: web-deepseek-api      config: { apiKeyEnv: DEEPSEEK_API_KEY }
```

沿用旧变量名 ⇒ 官方两个 provider 天然共享这把 key，与"只给这个工具用"冲突。改名即可硬件级隔离：`~/.dsh/.env` 删除旧的 `DEEPSEEK_API_KEY` 行、只留 `DEEPSEEK_SEARCH_API_KEY`，官方两个 provider 从此拿不到任何 key。

**风险评估过**：它们缺 key 是 lazy 抛错（`@deepseek-ai/dsh-web-deepseek-api/lib/index.js` 约 `:159` → `WEB_PROVIDER_CREDENTIAL_MISSING`，只在调用时抛），不会让 dsh 启动失败。

## 2. 实际链路（活代码在哪）

`web_search` 的 provider 是 `local-wiki-github`（`dsh-plugin-local-search`），其中 `deepseekSearch` 源直连 `POST https://api.deepseek.com/v1/tools/search`，key 解析走：

- **活代码在 D 盘**，不是 `~/.dsh/plugins/...`（那是无人引用的孤儿副本）：desktop profile 的 `package.json` 用 `link:D:/Toolbox/goat-gateway/dsh-plugin-local-search`；
- `index.js:96` 默认 `deepseekSearchApiKeyEnv: 'DEEPSEEK_API_KEY'`，`:98` `deepseekSearchEnvFile: ${HOME}/.dsh/.env`；
- `index.js:796` 运行时读 `cfg.deepseekSearchApiKeyEnv`，先查 `process.env` 再按行解析 `.env`。也就是说**只需在 config 里改 env 名，插件逻辑一行都不用动**（用户自定义的聚合/rank/merge 全部保持原样）。

## 3. 关键机制：profile patch 的 `config` 是整体替换，不是深 merge

这是本次最容易踩的坑。在 profile 的 `cordis.patch.yml` 里给某个插件 id 写 `config`，会**整体覆盖** bundle patch 里的 `config`，不会逐键合并。

证据：第一次 dump 出来的 `local-wiki-github.config` 恰好只有 profile patch 列出的那 9 个键，bundle 里新加的 `deepseekSearchApiKeyEnv` 被吞掉。必须在每一处 profile 段里显式补该字段，dump 才会出现它。

由此推出的规则：

- 若某 profile 的 patch 里**没有**该插件 id 的行（走 bundle 值），**不要**为了加一个键而硬写一行 —— 那会把其它 config 键全部清空；
- 反过来，凡是有该 id 覆盖段的 profile，都要逐个补齐新字段。

## 4. 改动清单

Windows（`.dsh` 仓库，commit `02f0d75 config(search): DeepSeek Search key 迁移到专用 env DEEPSEEK_SEARCH_API_KEY`；`.env` 在 `.gitignore`，key 本体不入库）：

| 文件 | 改动 |
|---|---|
| `~/.dsh/.env` | 删 `DEEPSEEK_API_KEY` 行，写 `DEEPSEEK_SEARCH_API_KEY`（备份 `.env.bak-20261108-pre-ds-search-key`） |
| `D:/Toolbox/goat-gateway/dsh-plugin-local-search/cordis.patch.yml`（`enableDeepseekSearch: true` 之后一行） | 加 `deepseekSearchApiKeyEnv: "DEEPSEEK_SEARCH_API_KEY"` |
| `.dsh/profiles/web/cordis.patch.yml` 的 `local-wiki-github` 段 | 同上补字段 |
| `.dsh/profiles/headless/cordis.patch.yml` 的 `local-wiki-github` 段 | 同上补字段 |
| `.dsh/profiles/desktop/cordis.patch.yml` | **不动**（无该 id 覆盖段，见第 3 节） |

Linux 天阙机（`ssh tianque` → `100.79.96.82`，另有 `tianque-lan` 走 192.168.0.106 直连）：

| 文件 | 改动 |
|---|---|
| `/home/tianque/.dsh/.env` | 同样的变量改名（原为独立第三把 key） |
| `/home/tianque/goat-gateway/dsh-plugin-local-search/cordis.patch.yml:30` | 同上补字段 |
| `/home/tianque/.dsh/profiles/web/cordis.patch.yml`（`local-wiki-github` 段约 `:1423`） | 同上补字段 |

Linux 只有 `web` profile 带 `local-wiki-github` 覆盖段，`headless` / `desktop` 都没有 ⇒ 只改 web 一处即可。

## 5. 为什么必须重启进程（两条都不可绕过）

1. **bundle patch 不参与 HMR**：`patchReload: live` 只 watch profile patch 文件；
2. `deepseekSearchKeyCache` 是**进程内永久缓存**（`index.js` 约 `:414`），一旦命中永不过期。

所以改完配置后，当前进程里的 `web_search` 仍在用旧 key；必须重启，重启后搜一次、看结果里 `[deepseek]` 块是否有内容即闭环。

Linux 上 `dsh-web.service`（systemd user unit，端口 3081，3080 保留给手动的 `dsh web`）用 `systemctl --user restart dsh-web`。

## 6. 验证手段

- 直连验证：`POST https://api.deepseek.com/v1/tools/search` 返回 HTTP 200 且 results 有真实条目（Windows 侧 0.60s、Linux 侧同样 200）；
- 合成校验：`dsh --profile <p> --dump-config` 中 `local-wiki-github.config.deepseekSearchApiKeyEnv` 等于新变量名；
- 落点审计：`grep -rIl` 全盘确认新 key 只出现在 `~/.dsh/.env`、会话本体缓存 `storages/session_projcache/`（清不掉也不该清）与已脱敏的 `logs/bash-timeout.jsonl`。

**副产物教训**：用 curl 验证时把明文 key 写进了 `logs/bash-timeout.jsonl`，发现后立即脱敏（替换为 `sk-****`）。批量校验 key 一律用 python/urllib 走 stdin，不要拼进命令行参数。

## 7. 遗留与待确认（截至 2026-11-08）

1. **旧 key 仍有效**，是否去 DeepSeek 后台 revoke；revoke 后应删除明文备份 `.env.bak-20261108-pre-ds-search-key`；
2. **Linux 3080 手动实例未重启**（`node ~/.local/bin/dsh web --port 3080 --no-open`，非 systemd 管理，可能有活跃会话）；Linux `.dsh` 仓库中 `profiles/web/cordis.patch.yml` 仍是未提交 `M` 状态；
3. **Linux 侧既有问题**：`/home/tianque/.dsh/profiles/desktop/package.json` 里写的是 Windows 路径 `link:D:/Toolbox/goat-gateway/dsh-plugin-local-search`，导致 desktop profile 在 Linux 上根本加载不了该插件（从 Windows 同步的残留）；
4. `~/.dsh/plugins/dsh-plugin-local-search/` 是孤儿副本（比 D 盘版本新一点但无 profile 引用），用户要求先不动。

## 8. 相关文档

- `e1471ba1-1503-4003-b4de-a5d1ad89a3d3` —— 第五源 `deepseekSearch` 的接入实现与 `minRerankScore` / 熔断语义；
- `c6920883-b535-418c-afe8-68e83c7dfa0b` —— 三源并发聚合 provider 的 `mergeSources` / rank 配额设计；
- `158104d4-6a2a-4027-91a6-f3778daba823` —— 官方 `deepseek-official` provider（`dsh-web-search-deepseek`）的边界，与自建聚合器区分。

配套技能/记忆口径：`DEEPSEEK_API_KEY` 只服务 model provider；web 检索密钥一律走 `DEEPSEEK_SEARCH_API_KEY`，且只挂在 `local-wiki-github` 的 `deepseekSearch` 源上。
