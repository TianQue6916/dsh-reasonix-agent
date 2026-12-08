---
id: "79313d67-9538-4df3-aba1-698706edeaa6"
title: "dsh-webui-perf 补丁在 rc.2 上无法应用（前端架构重写）与长会话渲染卡顿的最终归因、lag-guard 撤除依据（2026-11-23）"
description: "rc.2 上 dsh-webui-perf 源码补丁 git apply --check 全面失败的根因（ui-conversation 已改为 registry 驱动，补丁目标是 chat/ChatView + conversation-nodes 旧架构），线程级 CPU 证据（单线程饱和、12 核闲置），lag-guard 因阈值不命中且每帧 stringify 被撤除，以及\"只剩开新会话\"这一结论与三条可复跑判据。"
status: "active"
created_at: "2026-11-23T11:10:27.956Z"
updated_at: "2026-11-23T11:10:27.956Z"
content_hash: "94042177d3762db70ed7d3b67f6ee4827ca85c0921f72b50a131ee0e8ecd8948"
source_paths:
  - ".dsh/profiles/web/package.json"
  - ".dsh/sessions/--C-Users-27063--/session-a2619716-6086-4cd5-b3d8-dee8ff576eae/session.v4.jsonl.zstd"
  - ".dsh/logs/ds-harness-remote/host.log"
session_ids:
  - "231b67c7-f05f-4189-9deb-e59977b3adce"
memory_body_ids:
  []
---

# dsh-webui-perf 补丁闸门失败 + 长会话卡顿最终归因（2026-11-23）

对端 Linux（X1C7，Intel UHD Comet Lake，12 核）上 `dsh web`（Firefox 渲染）在超长会话流式输出时"仅记录区不刷新、UI/动画正常"的排查收尾。结论先行：**rc.2 上所有社区 patch 类性能优化都装不上；能立刻生效的只有开新会话。**

## 1. 闸门实验：dsh-webui-perf 的补丁在 rc.2 源码上对不上

判据是"补丁能否 `git apply --check` 通过"，直接跑：

```
$ cd /tmp/h && git apply --check /tmp/webui-perf/patches/dsh-webui-perf.patch
error: packages/client/ui-conversation/src/client/chat/ChatView.module.css: 没有那个文件或目录
error: packages/client/ui-conversation/src/client/chat/ReasoningRow.tsx: 没有那个文件或目录
error: packages/client/ui-conversation/src/client/conversation-nodes/assistant.ts: 没有那个文件或目录
error: packages/client/ui-primitives/src/markdown/CodeBlock.tsx:3 补丁未应用
error: packages/client/ui-primitives/src/markdown/MarkdownText.tsx:15 补丁未应用
error: packages/client/ui-attachment/src/MessageImage.tsx:1 补丁未应用
```

`find . -name "ChatView*" -o -name "ReasoningRow*" -o -name "conversation-nodes"` 零结果。rc.2 的
`packages/client/ui-conversation/src/client/` 实际为 `user-text/ skeleton/ settings/ queue/ input/ conversation/ contract/`，
`conversation/` 下是 `assembler.ts view-registry.ts event-registry.ts group-registry.ts group-store.ts location-index.ts definition-registry.ts`。

**这是两套前端架构，不是版本差几个 commit**：补丁假设组件树直连（`chat/ChatView.tsx`、`conversation-nodes/*`），
rc.2 用 **registry 模式**（view/event/group registry 驱动渲染）。DSH 中间做过一次前端重写，该插件针对重写后的版本。

推论链（B 方案 = 切源码模式）的真实成本：升到 ≥0.2.2-rc.x → 前端架构换掉 → 已打的 dsh-pilot 兼容补丁重做 →
17 个插件全部重新验证（rc.2 上已知 port 冲突、inject 修复）→ 才有资格谈打 webui-perf 补丁 → 重建前端 →
profile 从 asar 切到源码 checkout。任何一步翻车都会连"能跑但会顿"的现状一起失去，属"没把握不做"。

同时说明：官方修复 #7579（Chat 对已加载窗口逐个渲染 `ChatNodeSeat`，折叠只做 `hidden="until-found"`、子树不卸载）
同样依赖该架构，**不在 rc.2 上**。

## 2. 为什么 50% 就会顿：线程级证据

```
PID      %CPU  COMMAND
193472   49.5  Isolated Web Co   ← 页面进程
192831   44.1  firefox           ← 主进程（含 compositor）
loadavg  2.71 / 12 核            ← 整机约 22%，78% 闲置

该进程 threads：193472 30.0 R（主线程）；IPC I/O 0.0；StyleThread ×N 0.0 …
```

所有 JS 与 layout 挤在单个主线程上，12 核帮不上忙（浏览器 JS 单线程，结构性问题）。
"卡"看的是单次任务时长而非平均占用：60fps 帧预算 16.7ms，一次 commit/markdown 重解析就能吃掉若干帧预算，
于是 `top` 里 30–50% 的底下是"几十毫秒全速 + 几十毫秒空闲"的锯齿，人眼感知的是峰值。
合成层动画走 GPU 不占主线程 ⇒ 侧栏/按钮流畅，记录区要走 React 协调 + 重排 ⇒ 卡在 commit 之后。
对照：Windows（Electron）同一会话 renderer 54.4% + gpu 31.6%（合计 95.4%），跨内核同症状 ⇒ 排除 Firefox / Linux / 硬件，
剩下唯一变量是会话本身。

## 3. lag-guard 撤除（对 bb3d8f2f 结论的修正）

读源码后判定为**空转 + 轻微负优化**：`lib/client.js:110 slimEvent` 中 `request/header` 分支先 `JSON.stringify(header.tools)`
再与 `maxHeaderToolsChars`（200,000 字符）比较；实测单条 tools 89.6 KB ≈ 91,750 字符，**永不命中**，裁剪逻辑一次不执行，
而每个 `entry` 帧仍过一层 wrapper、每个 `request/header` 仍跑一次 stringify（该会话 150 step ⇒ 150 次 89.6KB stringify）。
已从 `~/.dsh/profiles/web/package.json` 摘除（deps 17 / bundles 19，`node_modules` 文件保留，重启后不再加载），
备份 `package.json.bak-lagguard-off`。此前"历史窗口收紧是唯一有效项"的判断在本会话不再成立。

## 4. 其他排除项与结论

- 字体/缩放不是重影原因：`fc-list :lang=zh | wc -l` → 94，`fc-match "sans-serif:lang=zh-cn"` → Noto Sans CJK SC，
  `text-scaling-factor` 1.0。半透明合成层动画会关掉次像素抗锯齿导致字发虚，属渲染路径特性。
- 已修/已排除：GPU 偏好（管不到 JS 主线程）、降版本 rc.4→rc.2（49.5% vs 64.8%，有效但不够）、
  开流风暴（266→2–8 次/分）、身份互踢（停 3080 后 `CONNECTION_REPLACED` 归 0）、lag-guard（撤）、webui-perf（架构不匹配）。
- 剩余成本模型：`O(已加载节点数)`（协调成本随会话单调增长） × 每个 delta 全量重解析（长思考/长代码越跑越贵），
  在 rc.2 封闭 bundle 内两者都改不了。
- 唯一零成本处方：**开新会话**，把 n 从 1424 事件 / 636 消息归零；替代方案是切源码模式（20–40 分钟 + 每次升级重跑
  `check-patches.mjs`，补丁与上游版本绑定）。

复跑判据：`git apply --check` 结果（补丁可应用性）、`top -H` 主线程是否单点饱和、`~/.dsh/profiles/web/package.json`
的 deps/bundles 计数（确认 lag-guard 已摘除）。

相关文档：`5ec283e9-1b7a-44d8-be51-c42e77a13dbc`（Windows 侧 renderer/GPU 归因）、
`85860d03-1a5c-4431-a405-cacca002b44c`（rc.2 cordis inject 补丁与 CPU 基线）、
`bb3d8f2f-6ca4-4cd9-8040-6dd6ad85d55d`（lag-guard 探查与部署，本文第 3 节修正其有效性判断）。
