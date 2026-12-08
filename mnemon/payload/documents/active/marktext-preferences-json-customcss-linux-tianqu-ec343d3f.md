---
id: "ec343d3f-4020-4b7e-90c1-12cf7f73393c"
title: "MarkText 图片显示宽度总控：preferences.json 的 customCss 覆盖（Linux tianque / 0.19.1）"
description: "在 MarkText 0.19.1（Linux tianque，/opt/marktext，配置 ~/.config/marktext/preferences.json）上把 md 文档内图片显示宽度统一改成「填满页面宽度」的落地方案：为何选 customCss 而非改 PNG / HTML img / Obsidian 专有语法，实测 CSS 证据、最终规则串、备份文件名、重启生效条件与仅限 Linux 侧的边界。"
status: "active"
created_at: "2026-12-03T14:43:07.426Z"
updated_at: "2026-12-03T14:43:07.426Z"
content_hash: "9c1208f6aef4dbf102a32bec9ea0518e59beff7e80eba2e8b0980186189ad33f"
source_paths:
  []
session_ids:
  - "cdc4e8db-8f54-4be7-8b9f-82bb5ebbc614"
memory_body_ids:
  []
---

# MarkText 图片显示宽度总控：customCss 方案

## 需求（用户原话，2026-12-03）

「我要的是完全能够填充页边，意思就是图片的长就是我的页面的长。」前一轮给过的「缩到固定 640 px」方案被明确否决 —— 目标不是稳定像素，而是**占满阅读栏宽度**。

## 结论

用 MarkText 已有的 `customCss` 入口加一条 `img` 规则即可全库生效，**不需要改动任何一张 PNG，也不需要改 md 文件**。

最终写入 `~/.config/marktext/preferences.json` 的 `customCss` 值：

```css
.editor-component > div > * { content-visibility: auto; contain-intrinsic-size: auto 320px; }
.editor-component img { width: 100% !important; max-width: 100% !important; height: auto !important; display: block; margin: 0; }
```

第一行是用户原有的长文档滚动虚拟化规则（必须保留，只做追加）；第二行是本轮新增。

## 为什么是这个方案（四方案对比，D 胜）

1. **A 改 PNG 固有像素**：跨渲染器都认（尺寸写进 IHDR 头），但要重做全部图，且固定宽度后在窄窗口必出横向滚动条。
2. **B HTML `<img width=...>`**：违反「md 禁止 HTML 块」的既定约定，且 Obsidian 不认。
3. **C 渲染器专有语法**（如 Obsidian `![[x.png|600]]`）：换编辑器即失效，跨端/导 PDF 不通。
4. **D 主题 / `customCss`**：✅ 非破坏、✅ 全库统一、✅ 只在本机渲染层、✅ 用户本来就在用这个字段。

关键前提是 **D 的入口在本环境确实可用**，不是猜的：`~/.config/marktext/preferences.json` 里 `customCss` 已是非空（用户此前为 `content-visibility` 加过），且该字段在 MarkText 的 preferences schema 里明文存在（`customCss: ""`，描述为 "Custom CSS to apply to the current theme"）。

## 实测证据

- 版本/安装：`dpkg` 报 `marktext 0.19.1 amd64`，安装在 `/opt/marktext`；配置目录 `~/.config/marktext`。
- `preferences.json` 共 72 个字段，图片相关可调项只有 `customCss`（以及 `editorLineWidth`、`zoom`；后两者当前为 `100%` / `1`）。
- asar 内既有 img 样式实测为 `width:100%;height:100%` / `object-fit:contain` / `max-width:100%` 一类，这正是「图随窗口变」的来源：PNG 固有宽度（实测 6.006 图库 90 张宽 268–3926 px、中位 1546，18.065 78 张中位 1990）几乎都大于阅读栏，于是被 CSS 等比压缩，压缩比例随窗口变化。
- MarkText 进程重启前不会读新配置；改动需退出重开。

## 备份

`~/.config/marktext/preferences.json.bak-20261203-223212`（原文件逐字备份，回滚即覆盖回去）。

## 边界与待验证

- **只有 Linux 那份改了。** Windows 侧查过 `AppData`、`Program Files`、注册表均无 MarkText；用户只在 Linux tianque 用它，故不需要双机同步。
- **待验证**：用户尚未重启 MarkText 确认效果。验收方式是拖窄/拖宽窗口看图片是否始终贴合栏宽（`width:100%` 会随窗口缩放，这是本需求期望行为，与「固定 px」互斥）。
- 若要「不超过容器但有上限」，把 `width: 100%` 去掉只留 `max-width` 即可；两者语义不同，不要混写。

## 相关文档

- `65e2948c-0231-4eb7-9180-d00fa38b3326` —— 图片**存储**策略（交付版 base64 内嵌 + `.src.md` 源），与本篇的**显示**尺寸是两层，互不替代。
- `d42cd4e5-d2bd-437b-9da4-7bee812d9f33` —— MarkText 自带渲染链路导出横版 A4 PDF；改 `customCss` 后该导出链路同样吃这套 CSS，若导出尺寸异常先查这条规则。
