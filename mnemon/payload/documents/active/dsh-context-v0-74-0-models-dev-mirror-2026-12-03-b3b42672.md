---
id: "b3b42672-0108-4fb4-a369-2473e5c8c0eb"
title: "dsh-context v0.74.0 计价整体归零取证与 models.dev mirror 方案（2026-12-03）"
description: "dsh-context 面板「费用 —、已计价 0/153」的全量归零根因：插件 10-23 升 v0.74.0 full-minify 使 2026-10-02 的注入式 patch 三 anchor 全失效；真因是 models.dev 无 commandcode-goat 这个 provider（真名 commandcode）且内置别名表 5 条无 goat ⇒ resolveRate 去歧义失败返回 null。含被推翻的「book 拉不下来」假设、改用 host 插件 @local/modelsdev-mirror 在 <head> 包 globalThis.fetch 的跨版本修法、na() 四字段必填约束、pnpm store 硬链接禁区与双机验收口径。"
status: "active"
created_at: "2026-12-03T13:19:14.308Z"
updated_at: "2026-12-03T13:19:14.308Z"
content_hash: "204b751d5115d5963bb73cbb92f65f6214ad5ebe965cd22566e0f5b8dd4556d6"
source_paths:
  - ".dsh/profiles/desktop/node_modules/dsh-context/lib/client.js"
  - ".dsh/storages/dsh-context-price-overlay.json"
  - ".dsh/storages/tools/patch-dsh-context-pricing.mjs"
  - ".dsh/profiles/desktop/package.json"
  - ".dsh/patches/README-dsh-context-pricing.md"
session_ids:
  - "658e731e-6f56-4b02-9d45-ec873696b1d9"
memory_body_ids:
  []
---

# dsh-context v0.74.0 计价整体归零：取证与 models.dev mirror 方案（2026-12-03）

前置文档（2026-10-02 阶段，旧未 minify 版 `client.js` 的注入式 patch 与三关机制）：id `25bec28c-5934-41d8-b8f9-619d3f92824c`。
本文是它的**版本升级后续**：同一面板、同一症状，但根因层与修法都已不同，不能沿用旧结论。

## 现象

上下文洞察面板：费用显示 `—`，`已计价 0/153`，全量归零（不是「只丢了 goat 那部分」）。

## 两层根因（必须分开修，只有第二层是真因）

### 第一层：旧本地价目 patch 因插件升级整体失效

- `dsh-context` 于 2026-10-23 升到 **v0.74.0**，`lib/client.js` 由 618351 B 未压缩版变成 **484194 B 的 full-minify 21 行 bundle**（两侧机器 md5 均为 `d32f695b…`，同一 `@built 2026-10-21` / `@commit 7774965`）。
- mangle 后 `priceFaceOf → Wi`、`isDeepSeekProvider → Pi`、`MODELS_DEV_PROVIDER_IDS → Mi`，`USD_PER_CNY` 被内联成 `.15`。旧补丁的三个 anchor 依赖「函数原名 + tab 缩进 + 换行」，两种特征同时消失 ⇒ `--check` 三个锚点各 0 命中、`已打补丁 = false`。价目表 JSON 仍在，只是没有任何东西注入它。
- 新版 cost 乘算 `Ki(e,t,n)` 第一句是 `if (e == null || t == null) return null;`（`e` = price book）⇒ book 为空则**每个** session 的 cost 都是 `—`。

### 第二层（真因）：provider 名对不上，一条别名就能救回 100%

models.dev 里**不存在 `commandcode-goat` 这个 provider，真名是 `commandcode`**。而 client 内置别名表只有五条：

```
Mi = {"deepseek-official":"deepseek","deepseek-account":"deepseek",
      "kimi-coding":"moonshotai","minimax-cn":"minimax","zai-coding-cn":"zhipuai"}
```

没有 goat。于是 `priceFaceOf` 跳过 ①，② 因 model id 是 `deepseek/deepseek-v4.1-flash`（以 `deepseek/` 而非 `deepseek-` 开头）被跳过，落到 ③ `resolveRate(book.index, "deepseek/deepseek-v4.1-flash")`：候选 provider 22 个、primary 0 个（`commandcode` 的 npm 字段是 `@ai-sdk/openai-compatible`，与 provider 名不同 ⇒ primary 恒 false），并列候选去歧义失败 ⇒ 返回 null。

用真实 `api.json` 逐字切片重建源码后复算的账：

| 范围 | 有 cost 的 session | 当前已计价 | 补一条别名后 |
|---|---|---|---|
| 最近 153 | 140 | **0**（$0.00） | 140（$13.65） |
| 最近 1000 | 961 | 0 | 961（$80.42） |
| 全部 3408 | 3267 | 154 | 3267（$209.89） |

那 154 个能计价的全是 10 月及更早用 `deepseek-v4-pro` / `deepseek-flash` 的旧会话。

## 被推翻的假设（留档，避免重走）

- **「book 拉不下来 / 6.7 MB 要 150 s」不成立。** 插件侧 fetch 无任何超时：调用点是 `o = await i(e,{method:"GET",headers:a,signal:r?.signal})`，`providers: e => r("api.json", e)` 不传第二参 ⇒ `signal === undefined`；全文件 `AbortSignal` 0 次命中，`AbortController` 那 1 次属于 session history RPC。退避只在抛错时启动。
- 旁证：`~/.dev-sidecar/logs/server.log` 中 desktop renderer 在 20:23:42 发起一次 models.dev CONNECT，其后 46 分钟仅此 1 条；若失败，30/60/120/240 s 退避至少产生 10 次 ⇒ 首次请求成功。
- 计时：curl 实测 6.7 MB ≈ 53.9 s（122 KB/s，走 dev-sidecar 隧道 `127.0.0.1:31181`）；对端 27 s、字节数完全一致。之前那条 45 KB/s 只是慢路径，不是故障。
- 顺带：book **完全不落盘**（`localStorage` 全文件仅 1 处，key 为 `dsh-context:platform-balance` 余额）⇒ 每次刷新面板都回源协商 6.7 MB。

## 修法：换注入层次，不碰 client.js 任何字节

写一个 host 插件 `@local/modelsdev-mirror`：

1. 监听 `webserver/index-inject`（dsh 官方早期注入点，`dsh-client-modules` 自身也在用），`table.push({kind:"script", placement:"head", text: ...})` 往 `<head>` 正后方插 inline script；
2. 该 script 包装 `globalThis.fetch`，把 `https://models.dev/` 前缀改写到同源 `/models-dev/`；
3. host 路由 `/models-dev/api.json` 返回「真 api.json ⊕ 追加的 `commandcode-goat` provider」，内容由 overlay 的 `{hit, miss, write, out}` 映射为 models.dev 的 `cost` 结构。

为什么这层最省事：`ea()` 里是 `let i = e.fetch ?? globalThis.fetch` —— **每次请求时才求值**，唯一调用点 `ra = () => ea().providers()` 不传参 ⇒ 脚本只要在 `<head>` 最先执行即可，**插件升级 / 重新 minify 完全影响不到它**。而让镜像 JSON 顶层直接出现 `commandcode-goat` 键，`priceFaceOf` 第 ① 步 `Hi(e.prices,"commandcode-goat")` 直接命中返回 rate，②③ 与旧的 `direct-break` 陷阱全部不执行，`Mi` 一个字节都不用动。

## 排除的两条路（硬伤）

- **wrapper 指向自写文件 + `export * from './lib/client.js'`**：client bundle 不是 ESM。入口是 `exports["./client"]`（`main` 只给 host 半），`dsh-client-modules` 的 `clientExportOf()` 读原始文本、剥 sourcemap trailer 后用 `;` 拼成 combo script，注册方式 `window.__ModuleLoader__.load({id:"dsh-context", factory:...})`。写 `export` 直接语法错；改 `<script src>` 二次加载会撞同一 id 触发重复注册被丢弃。
- **改 client.js 里的 URL 字面量**（terser 不动字符串，本来最省事）：该文件是 **pnpm store 硬链接**（`fsutil hardlink list`，link count = 2，指向 `AppData\Local\pnpm\store\v11\files\...`）。原地改写即篡改 content-addressed store 的 blob，pnpm 不回头校验既有 blob integrity ⇒ 以后任何项目装 `dsh-context@0.74.0` 都会拿到被改字节；「重装能还原」是错的，需 `pnpm store prune` 后才会重下。
- asar 全盘搜 `transformClient` / `bundleTransform` / `postprocessBundle` 各 0 命中，不存在 bundle 后处理钩子；`patchReload` 也只是 profile `package.json` 的 userland 键，管 `cordis.patch.yml` 重载时机，不管 client bundle。

## 实施约束（一错就静默失效）

- **注入文本不转义**：`script` 行的 `text` 原样输出（只有 `global` 行会把 `<` 转成 `\u003c`）⇒ shim 里绝不能出现 `</script>` 字面量。
- **不能用相对 URL**：`<base href="./">` 是 `tapIndex` 后置插入、位置在注入内容之前 ⇒ shim 必须用 `location.origin + '/models-dev/'` 拼绝对路径。
- **`na()` 的四字段必填**：`cost.input` 与 `cost.output` 缺一个，整条 model 直接被丢；`cache_read` / `cache_write` 缺省时**回退成 `input` 价（不是 0）**，会把 hit 和 write 都按 miss 价算。映射关系：`cache_read ← hit` / `input ← miss` / `cache_write ← write` / `output ← out`。
- **必须重启 dsh 进程**：Electron 主进程只在 Host 启动时取一次 injections，`patchReload: live` 不重建 page head。
- 新 entry 进 `cordis.patch.yml` 必须用 `- insert:`；同时接进 profile 的 `dependencies` 与 `dsh.profile.bundles`。
- `~/.dsh/profiles/desktop/package.json` 把 `"dsh-context": "0.74.0"` **精确固定**（无 `^`），升级必须手动改 —— 对补丁反而是好事，不会因一次 `pnpm install` 悄悄失效。

## 双机状态与验收口径

- 两台（Windows `win-jiuquan` / Linux `linux-tianque`）`client.js` 字节完全相同、都**从未**成功打过价目补丁 ⇒ 不是单机丢失，是同一次插件升级导致两台一起失效（本机 10-23、对端 10-26）。
- 对端 overlay 仍是旧近似价（hit 0.003 / miss 0.15 / write 0.15 / out 0.6），本机已是 reasonix 自报成本反解的精确价（0.0030285 / 0.151425 / 0.151425 / 0.6057；依据：config.toml 的 CNY 价 ÷ 1.15，误差 4e-7 量级验算）。`patch-dsh-context-pricing.mjs` 两侧 md5 相同，工具不用传，overlay 要同步。
- **对端 `dsh web` 实际监听 `127.0.0.1:3080`（不是 3081）**，且已跑 1 天 5 小时 —— 重启会打断在用的 web 会话，同步前须先问。
- 验收硬指标：改完 `client.js` 的 md5 必须仍是 `d32f695b…`（一个字节都不许动）。

## 已证伪的「顺手修」（不要再提）

- 「缓存在中」是看错：源码 i18n 为 `"stats.cacheHit": \`缓存命中\``，`缓存在中` 全文件 0 命中。
- 两个「活跃时长」不是 bug 而是两个口径：卡片的是 `q.wallMs`（筛选范围内全部 session，含 family 展开的子 agent），饼图中心是当前这一条 session 的 `timing.wallMs`；`wallMs` 本身是各 step 墙钟跨度累加，不扣审批/等待（扣掉的那份叫 `requests[].activeMs`）。要动就加副标题写口径，不要改数——而动 i18n 会重新落回 minified + pnpm store 硬链接的坑。
