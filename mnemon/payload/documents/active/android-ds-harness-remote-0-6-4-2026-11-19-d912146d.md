---
id: "d912146d-9d3e-409b-91d9-2b634d44ad4f"
title: "移动端（Android ds-harness-remote 0.6.4）公式不渲染与远程延迟：根因、实测与处置（2026-11-19）"
description: "手机端公式显示成灰底代码的根因是模型把公式写进 ```latex 代码块而非 $...$（渲染器本身有 KaTeX）；同文记录跨网远程连接实测 70% Relay / 16% TURN / 14% LAN、单次 RPC 1.4–2.2s 的物理下限，以及 S0ix/USB selective suspend 断线处置结论。"
status: "active"
created_at: "2026-11-18T16:44:05.439Z"
updated_at: "2026-11-18T16:44:05.439Z"
content_hash: "1208ad69938c8a906dfdef6f1eeb4a801e3f9dca904aa28f9e1385b4d2c6c48f"
source_paths:
  - ".dsh/AGENTS.md"
session_ids:
  - "56ad6e84-d6a3-4f25-b097-9cec65e805c0"
memory_body_ids:
  []
---

# 移动端公式不渲染与远程延迟（2026-11-19）

承接会话：远程接入类问题。相关既有文档：手机/网页端远程三方案与 Tailscale 阻塞点 `d70b9f7e-2ef1-4944-ba50-b9a4ed344087`；远程端 session/control 取证 `add11da1-8414-41eb-a415-34c4e484a52a`。

## 一、公式在 Android App 里显示成「灰底代码」

**症状**：手机端对话页里 `\LaTeX` / markdown 公式原样显示为代码块，不渲染。

**根因（不是渲染能力缺失）**：DSH 前端 `MarkdownText`（`@deepseek-ai/dsh-client-ui-primitives`）本来就用 KaTeX 渲染；Android App 自 `ds-harness-remote` v0.5.19 起也有「离线 LaTeX 公式显示」。但两端都只对 `$...$` / `$$...$$` / ```` ```math ```` 走公式分支——**模型若把公式写进 ```` ```latex ```` / ```` ```tex ```` 代码块，就会被当普通代码渲染**。社区插件 `sbVAN/dsh-latex` 的 README 对同一现象给出的结论与此一致（它同时会往 system prompt 注入「用 `$...$`」的规范）。

**本机基础能力已确认存在**（非缺失）：`~/.dsh/profiles/desktop/node_modules/katex`、`./marked`。

**处置**：`dsh-latex` 是 Web 前端插件，改的是浏览器渲染链，**对 Android App 无效**，故未安装。改为在 `~/.dsh/AGENTS.md` 追加「数学公式输出格式」约定（2026-11-19 段）：一律 `$...$` / `$$...$$`，禁用 ```latex / ```tex 代码块；多行推导用 `$$` 包块，**不用 `\[ ... \]`**（Pandoc 风格会让 DSH grammar 误解析，社区侧对应 `TianzeLuo/dsh-tex-block-normalizer`）。

**已知边界**：AGENTS.md 每会话注入 system prompt，因此**只对新消息生效**；历史消息里的 `latex` 代码块不会追认，除非重写。

## 二、远程连接慢：86% 走中继

统计方式：从 session 日志里聚合 `transport`/`mode` 字段与 `transport.describe` 的 `durationMs`。

| transport / mode | 占比 | 单次 RPC 耗时 |
|---|---|---|
| Relay | 70% | 1.4–2.2 s |
| TURN | 16% | 1.4–2.8 s |
| LAN | 14% | ~1 ms（偶发同网）|

**判定**：用户明确表示手机在别的 WiFi、会自动切换、无法强制固定 → `mode: LAN` 属偶然碰撞，**不能作为设计前提**；剩下是纯中继路径，1.4–2.2 s 属物理距离 + 转发开销的下限。

**可做但治标**：加大 RPC 超时（默认 `RemoteClientCore` timeoutMs 60 s，`callTimeoutMs` 允许 per-call 覆盖）；继续压缩传输数据量（远程端已把 `session/list` 从 9.7 MB 压到几百 KB）。**治本只能换通道**：Tailscale 的 WireGuard 不依赖 ICE 打洞，但需手机装客户端并登录一次，用户侧不可行，已搁置。

## 三、熄屏断线（S0ix）

两项置已在当时验证生效：

- USB selective suspend 关闭并确认：AC/DC 索引均为 `0x00000000`。
- `keep-awake` 持锁：之后 S0ix 事件（Power-Troubleshooter 506 进入 / 507 退出）停止出现。

结论：S0ix 与 USB selective suspend 可解决「熄屏后彻底断线」；但它与「为何走中继」是两个独立问题，后者不改传输层无解。

## 遗留

- Android App 侧渲染链不可由本机 profile 修改；只能靠输出格式约定（已写入 AGENTS.md）。
- 若将来手机端条件允许，Tailscale 是唯一能绕开 ICE/NAT 的通道。
