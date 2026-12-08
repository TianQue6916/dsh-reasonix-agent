---
id: "bb3d8f2f-6ca4-4cd9-8040-6dd6ad85d55d"
title: "dsh-lag-guard 长会话卡顿插件：实测探查、伤害面与双机部署（2026-11-23）"
description: "对第三方客户端插件 dsh-lag-guard 的会话实测触发判定（只命中历史窗口收紧一项，schema 丢弃与 tool/result 截断均不触发）、可接受副作用清单、Linux 手工 clone 安装与 Windows desktop profile 被 Electron 独占无法安装的结论，以及回滚方式；含 remote 插件架构下「渲染在 Linux、Windows 只发事件流」的链路修正。"
status: "active"
created_at: "2026-11-23T10:05:32.372Z"
updated_at: "2026-11-23T10:05:32.372Z"
content_hash: "21479fe827204c07f4dab972df02e61a94609e09337b06ab6e3e0d383c9695be"
source_paths:
  - ".dsh/profiles/web/package.json"
  - ".dsh/.learn/run/lag-guard-README.md"
  - ".dsh/sessions/--C-Users-27063--/session-a2619716-6086-4cd5-b3d8-dee8ff576eae/session.v4.jsonl.zstd"
session_ids:
  - "3699e1d4-e6f4-45c7-9c59-aee4f2a96a52"
memory_body_ids:
  []
---

# dsh-lag-guard：长会话卡顿插件探查与部署

**结论先行**：对当前这条长会话，它**只有「历史窗口收紧」一项会真正生效**（是唯一对症状有效的机制），另两项防护机制实测零触发；伤害面小、可回滚。Linux（渲染端）已装，Windows desktop profile 被 Electron 独占无法用 CLI 安装。

相关前序归因见文档 `5ec283e9`（renderer 主线程饱和而非 GPU 合成）。

## 一、链路修正：渲染在哪台机器

早前按「Windows 桌面端 + RustDesk 投屏」推的结论需要按 remote 架构重读：

```
Linux Firefox ──HTTP──▶ dsh web(:3081) ──WebRTC(LAN)──▶ Windows host（跑 agent、发事件）
     ↑ 像素与 DOM 在这里                    ↑ 只发 JSON 事件流
```

- **Windows 侧的 GPU 偏好（`GpuPreference=2`）只影响 Windows 本机那个 DSH 窗口**，对 Linux 浏览器里的渲染零作用——用户手动点开 Windows 窗口才有意义。
- Windows 实测 `gpu-process` 3D 引擎 40.79% 落在 RTX 上（真渲染），但 Optimus 结构下显示器接在 iGPU，画面要经一次跨适配器拷贝，**Copy 引擎另吃 27%**：换独显不少干活，多一道搬运。
- 关键量仍是 `renderer`（JS 主线程）54.4% 单核 CPU —— React diff / markdown 解析 / 布局，**GPU 偏好够不到**。这与 `5ec283e9` 的 `c × f` 结论一致：c（每帧 DOM）随会话长度增长，本次会话从 11-21 06:52 持续写入至 03:53。

## 二、会话解剖（实测，非估计）

解开 `~/.dsh/sessions/--C-Users-27063--/session-a2619716-…/session.v4.jsonl.zstd`：

| 指标 | 值 |
|---|---|
| 解压后大小 / 事件数 | 3.57 MB / 1424 |
| user/message | 486 |
| assistant/message | 150 → 合计 636 条消息 |
| turn/start | 19 |
| `request/header` | 3 条 / 248.3 KB |
| 单条 `tools` 最大 | 89.6 KB（累计 268.7 KB） |
| 单条 `tool/result` 最大 | 54 KB，>128KB 的 0 条 |

对照 README 里作者的案例（4 条 header 占 2.5 MB、单条 tools 627 KB、201 个工具），**本机工具集只有几十个，schema 规模小一个数量级**。

## 三、触发判定

| 机制 | 阈值 | 本会话数据 | 是否触发 |
|---|---|---|---|
| 历史窗口 `maxMessages` 500 → 120 | 500 条 | 636 条 | **触发**，首屏从全部降到 120 条 |
| 丢超大 `request/header.tools` | > 200,000 字符 | 最大 91,750 字符 | 不触发 |
| 截断超大 `tool/result` | > 128 KB | 最大 54 KB | 不触发 |

预期收益是**间接的**：窗口内 DOM 从 1424 事件降到约 300，每帧重排节点少约四分之三，`c` 下降。但它修的是「打开会话 / 传输 + 首帧」这一层（作者自述），**不是流式输出不渲染的根因**，别指望把 67.7% 打到 20%。

## 四、伤害面

- **不丢数据**：会话日志、模型上下文、工具执行、Host 分页与校验均不受影响；只是首屏少取，更早内容点「加载更早」再取。
- 已知副作用（`tools` 变空数组导致）：「工具集已变更」徽标失效、Trajectory 页签工具列表/差异视图为空。**本会话两项丢弃机制都不触发，故这些副作用实际不会出现。**
- **上游一改即静默失效**：hook 依赖 `SessionEventStream.prototype.follow` / `.readPage`。在 0.2.2-rc.2 的 `@deepseek-ai/dsh-api-session-controller/lib/client.js` 中核对：`follow` 在 429 行、`readPage` 在 470 行、`HISTORY_PAGE_OPTIONS` 在 2177 行，**与 README 描述一致**，hook 点存在。失效时 `install()` 返回 false，不会弄崩 DSH。
- 第三方代码权限与用户同级；安装前已备份 `profiles/web/package.json` → `package.json.bak-pre-lagguard`。

## 五、部署结果（双机）

**Linux（`:3081`，渲染端，收益所在）：已装**
- `dsh plugin add` 走不通：该机 **无 pnpm**（`spawn pnpm ENOENT`，只有 `/usr/bin/corepack`），且 git 依赖会被 pnpm `allowBuilds` 拦。
- 改用手工路径：git clone 到 `~/.dsh/profiles/web/node_modules/dsh-lag-guard`（纯 JS，`lib/` 已提交，无需构建），并在 profile `package.json` 的 `dependencies`（16→18）与 `dsh.profile.bundles`（19→20）各加一项。
- 3000 秒级重启后验证点：日志出现 `[lag-guard] ... opened with N events, dropped X KB`；外观特征是首屏只显示最近 120 条消息。

**Windows（`desktop` profile）：装不了**
```
error: profile "desktop" is managed exclusively by the Electron application
```
desktop profile 依赖只能由桌面端自身改写；CLI 手工改 `~/.dsh/profiles/desktop/package.json` 可能被 Electron 下次写回覆盖。可行路径是 GUI 插件市场搜索 `lag-guard`。**且此机装了收益有限**——渲染在 Linux，Windows 侧只承担 host 读会话，不是瓶颈。

## 六、回滚

- 结构回滚：删除 `dependencies` 与 `dsh.profile.bundles` 中的 `dsh-lag-guard`，`pnpm install`（或删除 `node_modules` 下目录），重启。
- 运行时不落盘回滚（渲染进程控制台）：`globalThis.__DSH_LAG_GUARD__ = { maxMessages: 500, minMessages: 50, minTurns: 2, maxHeaderToolsChars: Infinity }`。
- 调参位置：profile 的 `cordis.patch.yml` 中 `- id: dsh-lag-guard` 的 `config`（整体替换，未写键回默认值）。

## 七、判定后续是否真的改善

观察顺序：① 重启后 `[lag-guard]` 日志是否出现（确认挂载）；② 重开该会话首屏是否只剩约 120 条消息（确认窗口生效）；③ 流式输出期间的 CPU 采样（`renderer` 单核百分比）是否下降。若仍卡，把 `maxMessages` 调到 50~80 再试；彻底解法仍是缩短会话（新会话 + 交接摘要），因为 `c` 的根因是会话长度本身。
