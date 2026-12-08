---
id: "4db1edb9-55cb-448d-b9a8-f43c2bc69780"
title: "DSH desktop「插件全部消失」根因与排查法：dsh.profile.bundles 被重置为 2 项（2026-11-16）"
description: "2026-11-16 desktop profile 第三方插件全灭的完整根因链：bundles 数组被「禁用第三方插件」操作砍成 base+web-app，dependencies 完好故 pnpm ls 看不出问题；含依赖 vs bundles 的分层判断、__DSH_BOOT__ entries 取证法、import.meta.resolve 假阴性陷阱、恢复与验证步骤。"
status: "active"
created_at: "2026-11-16T07:50:44.737Z"
updated_at: "2026-11-16T07:50:44.737Z"
content_hash: "298dc3696f0f79a24999a4071b9b963fd9f5518dae738aa27557d8e3a4334455"
source_paths:
  - "profiles/desktop/package.json"
  - "profiles/desktop/cordis.patch.yml"
  - "profiles/desktop/package.json.bak-20261116-150756-pre062"
  - "profiles/desktop/package.json.bak-20261116-pre-bundles-restore"
session_ids:
  - "47e18ac7-b2fe-4f9d-92ae-04077c1c092a"
memory_body_ids:
  []
---

# DSH desktop 插件全灭：`dsh.profile.bundles` 被重置（2026-11-16）

状态：已定位并修复（bundles 由 2 恢复到 19，逐项 resolve 验证通过），**待用户重启桌面客户端确认**。

关联文档：
- `b028b5a5-54fd-4679-aeca-79e8b6d7958a`（desktop profile 手动装 bundle 型插件、bundles 补写、重启边界）
- `c81e9fe7-b108-4f68-a8b2-326a2b26935c`（patch entry 的 `name` 必须是真实包名，另一种 boot 失败形态）

## 现象

15:39 重启后「插件全部没有」：mnemon / dsh-context / dsh-deja / dsh-headroom / dshmarket / better-sidebar / quick-toc 等第三方插件全部不生效。

## 根因链（三段，缺一不可）

1. 15:12 执行「Disable third-party plugins, back up profile patch, and restart」：写 `cordis.patch.yml` 为 `[]`，**同时**把 `profiles/desktop/package.json` 里的 `dsh.profile.bundles` 从 21 项砍成 2 项（只剩 `@deepseek-ai/dsh-base`、`@deepseek-ai/dsh-web-app`）。
2. 上一轮只恢复了 patch、没恢复 bundles，于是 `cordis.patch.yml` 里 32 条顶层 `- id: xxx` 全部 `entry not found`——按 patch 自身注释，`- id:` 是**修改已存在 entry**，entry 必须由某个 bundle 提供。
3. 只剩 patch 中 4 条 `- insert:` 的裸 `.mjs` 插件还能挂上，所以 host 日志里恰好只有 `[tee]`、`[thinking-anchor]`、`[tool-probe]` 三条——**这个「只有 .mjs 生效、npm 包名那批全灭」的签名就是 bundles 丢失的判别特征**。

## 关键机制（排查时最容易走错的一层）

| 字段 | 作用 |
|---|---|
| `dependencies` | 只管**装包**，`pnpm ls` / `resolve` 都正常 |
| `dsh.profile.bundles` | 决定**加载哪个插件**，只在 host 启动时读取 |

所以 `pnpm ls` 显示 17 个依赖齐全 + 19 个包都能 resolve，**仍然可以一个插件都不加载**。判「插件丢没丢」不能看 dependencies，要看 bundles。

同款事故历史：`package.json.bak-20261002-1347-auto-reset` 也是 2 个 bundles。备份代际数量可直接当诊断读数用（`bak-20261116-150756-pre062` = 21）。

## 取证方法（不重启也能确认实际加载了什么）

1. 用 host token 换 session cookie（303 重定向带出 cookie），再请求 `http://127.0.0.1:7676` 取首页 HTML（~38 KB）。
2. 解析 `__DSH_BOOT__` 里的 `entries` 数组：这是**实际加载的客户端模块清单**（本次 71 条，全部 `@deepseek-ai/dsh-client-*`）。
3. 拿第三方插件名逐个 grep `entries`：全 NO ⇒ 确认未加载。
4. 解析 `cordis.patch.yml`：统计顶层 `- id:`（覆盖型，本次 32 条）与 `- insert:`（新增型，本次 4 条）的行号分布，即可判断是「entry 缺供给」还是「patch 没读到」。注意 `__DSH_BOOT__` 只反映**客户端**模块，host 侧插件（.mjs）要另看日志。

## 两个踩过的假信号（会误导诊断方向）

- **`import.meta.resolve` 是按脚本文件位置解析，不是 cwd**。把测试脚本写在 `$env:TEMP` 里跑，整列 `ERR_MODULE_NOT_FOUND` 是假阴性；脚本放进 profile 目录或用 `createRequire(profileDir)` 基准才是对的。
- **不要用 `Compare-Object` 比对 package.json 文本行**：缩进/换行差异会伪造出「少了 N 个依赖」的结论。

## 恢复步骤

1. `cp package.json package.json.bak-20261116-pre-bundles-restore`（保留损坏态以便回退）。
2. 从最近的正常备份（`bak-20261116-150756-pre062`，21 项）取 bundles 列表回填，只放**能 resolve 的**项。
3. 逐个验证 resolve，**基准必须是 profile 目录**，19/19 OK 才算完成。
4. 备份文件保持原样，不改 `.pnpm`、不重装——`node-linker=hoisted` 下 `node_modules/.pnpm` 为空是正常形态，不是损坏。

## 结果与遗留

- 恢复为 19 个 bundle：base、web-app、goat-panel、local-search、headroom、mnemon、dshmarket、wechat-bridge、thinking-language、fetch-file、context、billion-context、quick-toc、better-sidebar、message-edit、thinking-guard、ds-harness-remote(^0.6.5)、smart-title、computer-use-win。
- **未放** `@deepseek-ai/dsh-experimental-voice-input-bundle` 与 `@deepseek-ai/dsh-experimental-session-search`：包体（0.2.1-rc.2，main/exports 完整）只存在于 dsh 运行时目录，从 profile 侧 resolve 返回 `MODULE_NOT_FOUND`，需单独确认 loader 能否找到再加。
- bundles 只在 host 启动时读取，`patchReload: live` 管不到 ⇒ **必须重启桌面版**才能生效，没有热加载途径。
