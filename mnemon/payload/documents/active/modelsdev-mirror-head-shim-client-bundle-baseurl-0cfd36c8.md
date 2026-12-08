---
id: "0cfd36c8-b33a-4c00-abb3-99b4a81213ca"
title: "modelsdev-mirror 第二阶段：head shim 未生效实证，改 client bundle baseUrl 字面量（2026-12-06）"
description: "桌面端渲染页面 head shim 从未执行的实测证据（新增 __ping 路由返回 404 ⇒ host 模块不热重载）；放弃 shim，改为打破 pnpm 硬链接后直接改写 dsh-context/lib/client.js 里 baseUrl 字面量为 location.origin + /models-dev 的完整操作步骤、md5/inode 校验点、回滚备份与未决验证项。承接 b3b42672 的 mirror 方案设计。"
status: "active"
created_at: "2026-12-05T19:06:46.929Z"
updated_at: "2026-12-05T19:06:46.929Z"
content_hash: "7d0c86c5118e8a5c882b346b99264a2da01e24620061576cd649530f8ea54997"
source_paths:
  - ".dsh/plugins/dsh-plugin-modelsdev-mirror/lib/index.js"
  - ".dsh/profiles/desktop/node_modules/dsh-context/lib/client.js"
  - ".dsh/.learn/run/repatch-baseurl.mjs"
  - ".dsh/.learn/run/panel-count.mjs"
session_ids:
  - "206945ea-7dd0-416f-a5f9-6cd1fc748760"
memory_body_ids:
  []
---

# modelsdev-mirror 第二阶段：shim 未执行实证与 client bundle 直改（2026-12-06）

承接 `b3b42672-0108-4fb4-a369-2473e5c8c0eb`（dsh-context v0.74.0 归零取证 + models.dev mirror 方案，含 `na()` 四字段、pnpm store 硬链接禁区）。本文件记录该方案在 desktop 端落地时被实测推翻的部分，以及替代修法。

## 1. 现象与量化口径

面板显示「已计价 7/160」，但用**当前镜像目录**复算同一批会话应为 **145/160 有价、$13.84**。复算脚本 `~/.dsh/.learn/run/panel-count.mjs`：从 `~/.dsh/storages/session_projcache/sessions/*.json` 取 `record.rows.contextActivity.val.days[*].cost`，按 peak/off 汇总 uncached/cacheRead/cacheWrite/output，再调用从 `verify.mjs` 字节切片出来的 shipped `na()`/`Ki()`（client.js v0.74.0 原样），分别喂 raw `api.json` 与 mirror JSON 两套 catalog 做对比。全量样本（3643 个 session）：before priced=156 → after priced=3482，$11.38 → $223.14；未计价几乎全部来自 `commandcode-goat :: deepseek/deepseek-v4.1-flash` 一组。

结论：**数据侧与路由侧都没问题，差额完全来自页面是否走到镜像 URL。**

## 2. 关键实证：host 插件不热重载，head shim 从未执行

为区分「shim 没执行」与「shim 执行了但 rewrite 没命中」，在 `lib/index.js` 里加了一条 `__ping` 诊断路由后热更新，实测 `GET /models-dev/__ping` **三次都是 404**，而同一插件的 `/models-dev/api.json` 仍是 200（6.7 MB）。同一时刻 host 日志里 `[modelsdev-mirror] mounted ...` 在重复追加——是**旧模块重新 apply**，不是新代码被加载。

因此需要记住的边界（desktop 侧）：

- 所谓「插件热重载」只覆盖 **client bundle**：`artifactRevision()` 依据 `mtimeMs / ctimeMs / size` 判断是否重建 graph。
- **host 侧 ESM 模块（`lib/index.js`）在进程内被缓存，改动必须重启 app 才生效**；`patchReload: live` 也不会重建 page head。

排除项（都不成立，别再回头查）：响应头里**没有 CSP**（`/models-dev/api.json` 200 响应头只有 Connection/Date/Vary/cache-control 等，无 content-security-policy），不存在拦内联 script 的规则；shim 在 index.html 中偏移 42534，早于主 bundle 的 44469；host 日志不记录 HTTP 访问，所以「日志里没有 `/models-dev/api.json` 请求」不能作为 shim 未执行的证据；该 desktop 进程未开 CDP 端口（9222/9223/9229/8315 全 000），无法从外部读页面状态。

## 3. 替代修法：直改 client bundle 的 baseUrl 字面量

放弃 head shim（它在本机要等重启才可能生效，且挡不住后续脚本覆盖 `globalThis.fetch`）。改为修改 `~/.dsh/profiles/desktop/node_modules/dsh-context/lib/client.js` 中唯一一处：

```
- baseUrl??`https://models.dev`
+ baseUrl??(globalThis.location?.origin?globalThis.location.origin+`/models-dev`:`https://models.dev`)
```

用 `location.origin` 而非硬编码端口，因为 desktop 端口会漂移（同日出现过 12076 → 1164）。

### 3.1 必须先打破 pnpm 硬链接

`client.js` 是 pnpm store 的硬链接（link count 2），原地写会改坏 content-addressed store 里的 blob。正确顺序：

1. 记录原位 inode/md5 与 store blob md5；
2. `cp client.js client.js.bak-<ts>`，再 `rm client.js` + 写新文件（或等价地解除链接后重写），使 link count 变 1、inode 变化；
3. 写回后校验 store blob md5 **未变**。

本次实测轨迹：改前 inode `2533274791585376`、links=2、md5 `d32f695beb8acf49222020ed66750470`；改后 inode `6755399441937211`、links=1、md5 `8e811db8d07eb2772faa0541c6470701`，size 484194 → 484265；store blob 仍为 `d32f695b…`（未污染），`node --check` 通过。备份 `client.js.bak-mirror-20261206-030038`（484194 B，原样）。脚本：`~/.dsh/.learn/run/repatch-baseurl.mjs`（默认 dry run，`--apply` 才写，内置语法检查与残留计数）。改后 `https://models.dev` 字面量只剩 2 处：表达式前半段 fallback + 费用卡片 UI 外链，均为应保留项。

## 4. 未决 / 待验证

- 直改 client bundle 后需**刷新页面**才生效；判据是「已计价」从 7/160 抬到接近 160/160。若仍为 7/160，则用 `performance.getEntriesByType('resource')` 里 `models-dev` 条目确认实际请求 URL，再定 rewrite/大小写对齐问题。
- 对端 `linux-tianque` 的 `dsh web` 尚未重启：文件层已铺好但插件未加载，`curl :3080/models-dev/api.json` 仍 404。该侧需与本机逻辑确定后一起改、一起重启（双机各一份，勿只改单侧）。
