---
id: "1eeaccff-6b06-45b2-b425-9ddc78849847"
title: "dsh 0.2.1-rc.2 → 0.2.2/0.2.3 升级评估（2026-11-23）：有实质改进但非空升级，破坏性迁移集中在 profile patch 与自建 mjs"
description: "本机 dsh 停在 0.2.1-rc.2，上游已到 0.2.3-alpha.2。记录版本序列取证、对自建 profile/preset 真正生效的修复与新增能力、必须迁移的破坏性接口（tools.mode、tools.resolve/executable、SSH 协议 2→3、PTC birpc）、三方案代价对比，以及 npm registry 未能验证的部分。与 196df70c 的 rc.2/rc.4「零改动故不升级」判定构成前后延续。"
status: "active"
created_at: "2026-11-23T11:09:40.624Z"
updated_at: "2026-11-23T11:09:40.624Z"
content_hash: "afce11eb3d8e9bffd3a3bf280626e9f5e2ead5cdd5a185264f18ea5580ec0a83"
source_paths:
  - ".dsh/.learn/run/nightly.yml"
  - ".dsh/.learn/run/gh-releases.json"
  - ".dsh/.learn/run/rel-dsh-v0.2.2-rc.2.md"
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/profiles/headless/cordis.patch.yml"
session_ids:
  - "b004099f-48e7-41e0-8a35-531cdc76b13b"
memory_body_ids:
  []
---

# dsh 升级评估：当前 0.2.1-rc.2 vs 上游 0.2.2 / 0.2.3（2026-11-23）

## 结论

**有实质改进，但当前不是升级窗口；应分两步走。** 与上一次 `rc.2 → rc.4` 的判定（见 `196df70c-aca7-4ce5-a93e-6458f31e0b40`：四个内核包逐字节仅差 version，故不值得升级）性质不同 —— 0.2.2 系列有 76 项以上改动，且其中多条**直接命中自建 profile patch 与 preset mjs**。

## 版本取证

```
$ dsh --version                    → 0.2.1-rc.2
$ app.asar 内 package.json:
  @deepseek-ai/dsh-desktop         0.2.1-rc.2
  @deepseek-ai/dsh-desktop-runtime 0.2.1-rc.2
```

官方桌面 nightly feed（`https://download.deepseek.com/dsh-desk/feeds/win-x64/nightly.yml`）：

```
version: 0.2.3-alpha.2
size: 301227624
releaseDate: '2026-11-23T03:03:15.954Z'
stagingPercentage: 10        ← 仅推 10% 机器，本机检查更新未必看得到
```

GitHub release 序列：`0.2.1-rc.5`(10-30) → `0.2.2-alpha.3`(11-03) → `0.2.2-rc.1`(11-04) → `rc.2`(11-11) → `rc.3`(11-13) → `rc.4`(11-17) → `rc.5`(11-18) → `0.2.3-alpha.1`(11-22) → `alpha.2`(11-22)。

对端：`ssh tianque 'node -v; dsh --version'` → `v22.22.1`、`no dsh cli`。即 Linux 侧无 CLI，且 node 22 < 新版要求的 24.x。

## 对本机自建配置真正生效的修复（最实在的收益）

| 修复项 | 对应的本机经历 |
|---|---|
| 管理员权限 / Windows Sandbox 下受限沙箱命令无法启动 | 排查过 `dsh-file-write` 的 `createRestrictedToken(currentToken, 13, ...)` |
| 可选插件加载失败不再拖垮整个 Web 页面 | 本机装了大量第三方插件（context / wincu / mnemon 线） |
| 加载更早的已压缩历史后聊天停止加载更新 | billion-context 压缩链老问题 |
| Web Fetch 不再拒绝非公网地址 | goat-gateway 走 localhost，旧版受限 |
| Windows 反斜杠路径的 Markdown 链接与图片正确解析 | 笔记与 `.dsh` 路径全是反斜杠 |
| 单个 `~` 保持字面量，仅双 `~` 为删除线 | 写中文与 LaTeX 常用双波浪线 |

## 结构性新增能力

- `subagent` 具名 + 多层协作，AgentTeam 可按会话开启；子代理等待由 `sleep` 轮询改为**事件驱动**（结果未返回就结束当前轮次等完成通知），降低并发空转。
- Node PTC 新增 VM Script 模式：顶层 `await`、动态 `import`、可选跨调用状态保留。
- 新增 `apply_patch`（默认关闭）：一次完成多文件增改删移，可在 Review 查看。
- 插件市场更名**插件索引**；插件可动态注册/移除 MCP 服务，无需手改配置。
- 0.2.3-alpha.1 引入时间线（任务树/阻塞项/进展）、会话状态区域、代码审阅页。

## 破坏性迁移（决定升级成本）

- **`tools.mode` / `DSH_TOOLS_MODE` 必须迁移**：原生与 PTC 工具执行被拆为按 Agent 作用域选择的插件，PTC 改为通过配置 overlay 启用。三份 profile patch 均显式依赖 `dsh-workflow-ptc`。
- **插件需迁移 `tools.resolve/executable` 与提示词组装接口**：preset 下自建 mjs（`tool-probe`、`stall-guard`、`context-gate`、`custom-bash`、`memory`、`git-context`、`plan-anchor`、`device-context`、`dev-tool-search`、`concurrency-discipline`）全在这一层。`profiles/desktop/cordis.patch.yml` 注释里记录的 `dsh-tools/lib/index.js:3427` `carrier = scopeTarget(this, exec.agent)` 分发点正是被拆的位置。
- **PTC Node 控制通道改 birpc**：自部署 bootstrap 与 SSH helper 必须同步升级，**SSH 协议 2 → 3**。
- PTC 按运行时限限制工具调用总量，超限终止并清空保留状态（长任务有硬上限）。
- 未声明容量的自定义模型默认变 1M/128K（goat 网关上的自定义 provider 受影响）。
- 网页搜索默认改用 DeepSeek Search API；读前写 / 外部修改防护默认关闭（需原行为要显式恢复）。
- 升 Zod 4.6.6、Stagehand 4.4.0（Stagehand 改自动发现扩展，`extensionId` 失效）。
- 归档会话默认清理 Git worktree；Office 改原生工具；Computer Use 默认不移动系统鼠标。

## 三条路线与代价

- **A（当时推荐）先 CLI 试探，不动桌面**：Linux 侧装 Node ≥ 24.9 + `npm i -g @deepseek-ai/dsh@0.2.2-rc.5`，用 `profiles/web/cordis.patch.yml` 实测。能一次性摸清 `tools.mode` 与自建 mjs 的真实兼容面，且不碰主力桌面端。代价约半个工作日。
- **B（保守）等 0.2.2 正式版整包升级桌面端**：桌面端是 301MB Electron 整包，内置 runtime，升级即重装，任何 asar 修补全丢；且 nightly 只推 10%。
- **C（不建议）立刻升 0.2.3-alpha.2**：发布 1 天、要求 Node 24.x、灰度 10%、自建 patch 会整体不可用。

## 未验证 / 待补

- npm `latest` 与 `next` 的实际指向**未证实**：访问 `registry.npmjs.org:443/-/package/@deepseek-ai/dsh/dist-tags` 被代理拒绝，报 `write EPROTO ... TLSV1_ALERT_PROTOCOL_VERSION (SSL alert 70)`；`C:\Users\27063\.dsh\.learn\run\npm-dist-tags.json` 抓取超时。
- `harness-feed-latest.yml` 返回 404，说明该 feed 路径不存在。
- 下一步唯一必读：`0.2.2-rc.1` 发布说明的 Chores / 迁移条目，它直接决定三份 `cordis.patch.yml` 要改几行。

## 证据文件（本机）

- `C:\Users\27063\.dsh\.learn\run\nightly.yml`（桌面 nightly feed，sha256 8b0c2b93…）
- `C:\Users\27063\.dsh\.learn\run\gh-releases.json`（GitHub releases API 落盘，0.1 MB）
- `C:\Users\27063\.dsh\.learn\run\rel-dsh-v0.2.2-rc.2.md` 等 `rel-*.md`（各版 release body）
- `C:\Users\27063\.dsh\profiles\{desktop,web,headless}\cordis.patch.yml`（迁移改造面）

## 定位

这是发布工程实例（semver + update feed + staged rollout），不是课程内容；最接近的锚点是 CSAPP 第 7 章「链接」：`app.asar` 是静态链接后的可执行体，升级 = 重新链接，自建补丁相当于 post-link patch，重新链接即失效。
