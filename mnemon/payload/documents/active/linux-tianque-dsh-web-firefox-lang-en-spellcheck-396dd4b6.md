---
id: "396dd4b6-f640-4f03-a46a-29edc6b60272"
title: "Linux TianQue 上 DSH Web 中文输入被 Firefox 逐字标红：根因（lang=\"en\" + 无 spellcheck 声明）与 index.html 修法（升级会被覆盖）"
description: "Linux TianQue 上 DSH web 界面打中文被 Firefox 逐字标红的根因（index.html 缺 spellcheck 声明、lang=\"en\"、无中文词典）、已在 npm 包 dist/index.html 施加的 patch 与备份、升级覆盖代价、Firefox 层备用开关，以及排查手法要点。"
status: "active"
created_at: "2026-11-22T17:24:19.470Z"
updated_at: "2026-11-22T17:24:19.470Z"
content_hash: "16a9eac4f22ddb64f04cbd6dbc819ca22be1b042a47587a479909479d6ef5a8c"
source_paths:
  []
session_ids:
  - "5e395b6a-e2cf-46b1-9bc2-e10ce3004994"
memory_body_ids:
  []
---

# DSH Web 中文输入红波浪线：根因与修法（Linux 机，2026-11-23）

## 现象与定位边界

用户在 ThinkPad X1C7（Ubuntu，Tailscale 名 `linux`，`ssh tianque`）上用 **snap 版 Firefox** 打开 `http://127.0.0.1:3081` 的 DSH Web 界面，往 composer 里打中文时**每个汉字下面都有红波浪线**。

排查中先误判为 Windows 桌面版（Electron）问题，用户纠正后才确认真实环境是 Linux 那台：

- **Windows（win-jiuquan）无此问题**：Electron 版 `app.asar` 里 `InputBar` 组件本身就写了 `r.spellcheck = !1`；实测往本机 composer 输入中文并放大截图（`~/.dsh/.learn/run/composer_zoom.png`），确认无红线。
- 因此问题只在 **web 前端 + 浏览器原生 spellcheck** 这条路径上，与输入法、输入速度、DSH 的 composer 组件逻辑都无关。

## 根因

`dsh-web-frontend` 的 `dist/index.html` 第 2 行是 `<html lang="en">`：

1. `lang="en"` 让浏览器把整页判定为英文文档；
2. 页面任何一层都没有声明 `spellcheck="false"`；
3. Firefox 用自带 **en-US 词典** 检查多行文本框（默认 `layout.spellcheckDefault=1`，即只检查多行 textarea），且该 profile 里**没有装中文词典** —— `prefs.js` 中连一条 `spellcheck` / `dictionary` 记录都没有（DSH 设置页探针回读：`{"dictionaries":["en-US"],"dictionary":""}`）。

汉字在英文词典里一个都查不到，于是**逐字**标红。这是「每一个字都红」，不是「某些词红」——这个形态本身就是根因线索。

## 已施加的修改（Linux 机，Windows 那份一个字没动）

文件（`@deepseek-ai/dsh` npm 包内的构建产物，不是源码）：

```
/home/tianque/.local/lib/node_modules/@deepseek-ai/dsh/node_modules/@deepseek-ai/dsh-web-frontend/dist/index.html
```

```diff
-<html lang="en">
+<html lang="zh-CN" spellcheck="false">
```

- 备份：同目录 `index.html.bak-20261123-011806-pre-spellcheck`，回滚即 `cp` 回去。
- 选 `<html>` 而非逐个元素：`spellcheck` 是 **可继承的 enumerated global attribute**，写在根元素即对全页 `textarea` / `contenteditable` 生效。
- 顺带把 `lang` 改为 `zh-CN`，将来若装了中文词典，判定也正确。
- **验收需 Ctrl+Shift+R 强刷**（绕过缓存）后再打中文看红线是否消失。

## 关键代价：升级即失效

`dist/index.html` 是 **Vite 打包产物**，`npm i -g @deepseek-ai/dsh` 升级会整包覆盖 → 此 patch 必须重打。

- 正规修法是上游在 `dsh-web-frontend` 的 `index.html` 模板里加 `spellcheck="false"`（纯客户端行为，与其它功能不冲突），值得提 issue。
- 若红线仍在（或不想被升级冲掉），第二刀是 Firefox 层面总开关：在
  `/home/tianque/snap/firefox/common/.mozilla/firefox/85595rbo.default/user.js`
  写 `user_pref("layout.spellcheckDefault", 0);`。代价是**英文拼写检查一起停掉**，且需重启 Firefox。
- 注意 snap 版 Firefox 的 profile 在 `~/snap/firefox/common/.mozilla/firefox/...`，不在 `~/.mozilla`；在 `~/.mozilla/firefox/*/prefs.js` 里 grep 会一无所获（本次排查踩过）。

## 排查手法中可复用的几点

- 「哪台机器、哪个前端形态（Electron 桌面版 / dsh web + 浏览器）」必须在动手前钉死；同一份 DSH 代码在两条渲染路径上的 DOM 属性不同（桌面版 InputBar 写了 `spellcheck=!1`，web 前端靠 `index.html` 根属性兜底，而它没兜）。
- 判断前端产物位置：`@deepseek-ai/dsh` 包 `lib/` 下是服务端，`node_modules/@deepseek-ai/dsh-web-frontend/dist/` 才是浏览器加载的 `index.html` 与 asset bundle；web profile 的 `index.html` 只有一份，`find ... -name index.html` 比猜路径快。
- 「全都红」优先怀疑词典/语言判定，而不是特定词表。
