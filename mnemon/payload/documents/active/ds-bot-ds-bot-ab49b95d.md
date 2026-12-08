---
id: "ab49b95d-e9e3-4cda-af12-5bd567b51092"
title: "DS Bot（ds-bot 插件）对现有环境的适用性评估：调度层定位、三处真实新增、记忆分叉与数据目录冲突风险"
description: "2026-11-16 对第三方项目 Fei2411/DS-Bot（npm 包 ds-bot）的引入评估：它在 DSH 之上的调度层定位（bot=持久身份+独立记忆/工作目录/profile 浏览器）、与本机已有四条工作线（工具链、gateway 额度、记忆系统、学业）的匹配度、与自建 wechat-bridge 的 IM 冲突、插件版与桌面版数据目录二选一的理由，以及 A（只吸收设计）/B（插件版建两个 bot，先备份）/C（独立桌面版沙盒）三条走法与推荐。"
status: "active"
created_at: "2026-11-16T08:20:09.197Z"
updated_at: "2026-11-16T08:20:09.197Z"
content_hash: "b0672089beda4d3328dbd41f0843a2f27fa20dabba2269dc8510f913d9d79440"
source_paths:
  - "tmp/dsbot-README.zh.md"
  - "AGENTS.md"
session_ids:
  - "171cb6f1-b847-4edf-ac7e-b1a52ab39825"
memory_body_ids:
  []
---

# DS Bot 引入评估（2026-11-16）

## 状态

评估完成，未安装。结论：**推荐 B（插件版、只建两个 bot、关掉 IM），但 A 更省成本；C 不建议**。落地前需备份 `profiles/desktop/` 与 memory 目录。所有结论基于当时 README（`tmp/dsbot-README.zh.md`）与环境探测，未做安装实测。

## 一、项目定位（决定了「它是不是真新增能力」）

- 项目：`Fei2411/DS-Bot`，npm 包名 `ds-bot`；不是同名 Discord bot。
- README 第 138 行明确：**「每个 bot 都在 dsh 会话里工作，用的是 dsh 的工具和模型」** ⇒ 它不是新引擎，而是 DSH 之上的一层**调度/组织层**。
- 在 DSH 现有三个抽象（`session` / `subagent` 一次性 / `mnemon` 全局注入式记忆）之上新增第四个对象：
  **bot = 持久身份 + 自己的 Markdown 记忆 + 自己的工作文件夹与权限 + 自己的模型 + 自己的浏览器登录态**；
  再叠加 **群**（管理员先接话再派活、@ 接力、Goal 分阶段验收、群内独立记忆）与按 bot/模型统计的用量。
- 设计动机：不是「更强」，而是 **省 token + 常驻**——群聊里管理员先接话再决定调谁，是专门针对多 agent 成本结构的设计。
- 同期另一条路线（BotHarness/DeepSeekBot，即 Tobs：让 bot 走出窗口、Git 记忆、自带飞书/微信身份）**不是同一件事，不要混装**。

## 二、对本机环境的真实增量（三条）

1. **常驻身份 + 独立工作目录**。本机四条并行线（工具链维护、gateway 与额度、记忆系统改造、学业）现在要么挤在同一 session（记忆互扰、上下文膨胀即压缩），要么交给 subagent（做完即散）。per-bot 记忆 + 独立文件夹才让四条线各自积累。
2. **每 bot 独立浏览器 profile + Cookie 导入**。多账号场景（163/qq 两套 goat 额度、gateway 多 provider）与共享桌面的 `windows_computer_use` 相比，登录态不再互相覆盖。**仅桌面形态支持「退出后保留登录态 + 导入 Cookie」，dsh Web 没有**；Windows 上 Chrome/Edge v20 加密 Cookie 需先用扩展导出再导入。
3. **群聊的 Goal 分阶段验收**。`workflow` 是脚本一次跑完、结果只呈现一次；群聊是可返回、可插话、逐段验收、随时改派的持久协作面。迁移记忆系统、重构 gateway 这类多阶段工作，前者的反馈回路太长。

## 三、重复投入（三条）

1. **IM（微信）**：自建 `wechat-bridge` 已在运行（PID 30232，账号 `cf29d3b9eb6f@im.bot.json`，数据在 `~/.dsh/wechat-bridge`，无活跃会话）。DS Bot 的微信更弱：README 第 110 行——只支持扫码**私聊**、不支持群聊、且只在你发消息后一段时间内可回复。同号并装会**抢消息**。
2. **手机端**：已有 `dsh-remote-android-v0.6.4.apk` 与 tailnet 自建通道；对方是 QR 配对 + 中继。
3. **多 agent 编排**：`subagent` / `workflow` 脚本化更可控更便宜；README 自己承认群聊「费用问题非常明显」。

## 四、风险（按咬人程度排序）

- **记忆分成三套**：mnemon 是注入式（USER.md / MEMORY.md，405 facts 全进每个会话），DS Bot 的 bot 记忆是另一套 Markdown（参考 AgentMemoryRepo 格式）。装它 = 在长期治理「记忆分叉」的问题上再开一处分叉。
  **未验证项**：bot 会话里 mnemon 插件是否仍注入——安装前必须先实测，不要当成已知结论。
- **数据目录二选一**：README 第 130 行——插件版数据在 dsh 主目录（默认 `~/.dsh`）的 `bot/` 与 `sessions/`；只有**桌面应用**才是 `~/.ds-bot`（首次启动选定）。两种形态混用是最容易出事的组合（社区出现过互相争抢数据目录）。要么全插件版，要么全桌面版。
- **隐私 bot 不是沙箱**：README 第 86 行自述——只防团队内其他 bot 读取其文件夹/记忆/聊天记录；一旦给了终端或联网权限，照样能读写系统文件、模型服务商也会收到内容。类比 CSAPP 第 9 章：那是进程级页表隔离（硬件），这只是逻辑约定。
- **时间带宽（最硬）**：47 个主会话里 34 个纯工具链，学习 + 工具 9 个；装它 = 再开一条要维护的线，比上面所有技术风险都硬。

## 五、三条走法

| 走法 | 内容 | 代价 | 收益 |
|---|---|---|---|
| **A（只吸收设计）** | 不装；吸收 per-bot 记忆的 Markdown 格式、群聊「管理员先接话」的省 token 结构；用「独立 profile + 独立工作目录」在 `agent-preset` 体系里模拟常驻身份 | 0 | 拿到八成收益且不新增依赖 |
| **B（推荐）** | 插件版装进现有 `desktop` profile（不装桌面版），只建 `工具链` / `学业` 两个 bot，**关掉 IM** 避免与自建 bridge 抢微信，观察两周 | 一个插件成果 + 一条维护线 | 体验两条真新增：常驻身份、独立浏览器登录态 |
| **C（不建议）** | 桌面版独立装到 `~/.ds-bot` 当隔离沙盒 | 212MB + 两套内存/数据目录互相干扰 | 完全隔离，但 405 facts、gateway、bridge 都不在里面，等于从零 |

**推荐 B 的前提**：先备份 `~/.dsh/profiles/desktop/cordis.patch.yml` 与 memory 目录（见相关文档 dsh-desktop plugin bundles 事故的教训）。

## 六、历史坐标与真正的下一步

Grok Bot 是官方闭源、按量付费；2026-10 社区两条路线同时出现（DS Bot「把 DSH 变成聊天应用」、Tobs「让 bot 走出窗口」），共同前提是 DSH 插件系统已足够稳定、multi-agent 瓶颈从「模型强不强」转向「上下文与调度花不花得起」。这个转移本身比任一项目都重要——47 个主会话里 34 个在维护工具链就是它留下的痕迹。

**因此真正的下一步不是装不装 dsbot，而是先把「desktop profile 里的并行线各自独立上下文」做掉（独立 profile 或独立工作目录都行）**：它同时解决「记忆互相干扰」和「上下文一膨胀就压缩」，dsbot 只是这条路上的可选项。
