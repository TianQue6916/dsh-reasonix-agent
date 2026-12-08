---
id: "a9e77058-9429-4563-bf37-5023c66f6ce5"
title: "device-context 双机注入一致性：复验基线、证据分层与 Linux 端口勘误（2026-11-27）"
description: "2026-11-27 实测 Windows/Linux 两侧 device-context.mjs 的注入产物：dispatch 逐字节相同（sha 386a1acec631）、anchor 六行仅「本机 = 」一行不同、injected block 3341 vs 3193 的长度差属正常。含「文件一致 ≠ 进程加载 ≠ 实例生效」的证据分层结论、Linux 实际监听 3080（非 3081）的勘误，以及 cordis.patch.yml 中 device-context 重复 row 的未处理隐患。"
status: "active"
created_at: "2026-11-27T13:47:01.748Z"
updated_at: "2026-11-27T13:47:01.748Z"
content_hash: "6fef24b2505101529dca86f3d0c6c51fd25bce5d4a9b2fe7cfa09988f8d38c0d"
source_paths:
  - ".dsh/.agent-presets/anchored-standard/device-context.mjs"
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/.learn/run/probe-anchor.mjs"
session_ids:
  - "1bffbd0d-e59a-4334-a8ea-9df458b68792"
memory_body_ids:
  []
---

# device-context 双机注入一致性：复验基线、证据分层与 Linux 端口勘误（2026-11-27）

**状态**：两侧文件已一致（md5 `3026671f…`），2026-11-27 的实测结论成立；`cordis.patch.yml` 中重复 row 的隐患**未处理**。

## 为什么做这件事

用户观察到「两台机器每步注入的提示词不一样」，要求实测而非解释。目标是把「两边文件是否一致」「某个进程是否加载了新版」「那个实例实际注入了什么」这三件事拆开分别给出证据——它们此前在汇报里被混为一谈。

## 实现位置

- 插件：`.agent-presets/anchored-standard/device-context.mjs`（Windows `C:/Users/27063/.dsh/…`，Linux `/home/tianque/.dsh/…`）
- 注册 hook：`system-prompt/assemble`（写 `## 你的工作范围` 块）+ `agent/pre-step`（写 `<device-anchor>`）
- patch：`profiles/web/cordis.patch.yml`
- 依赖 `process.platform` / `hostname` 现算，**不是同一份文本硬编码**——这是设计前提，否则 Linux 上会读到「本机 = Windows」。

## 复验基线（当时值，回归时两侧应相同）

| 字段 | Windows | Linux | 期望 |
|---|---|---|---|
| platform | win32 | linux | 异 |
| hostname | TianQue | Linux | 异 |
| dispatch sha256[:12] | `386a1acec631` | `386a1acec631` | **同** |
| dispatch 长度 | 437 | 437 | 同，diff 为空 |
| childDispatch 长度 | 397 | 397 | 同，diff 为空 |
| anchor 长度 | 312 | 315 | 差 3，仅第 4 行 |
| injected block | 3341 chars | 3193 chars | 差 148，**正常** |

`anchor` 六行中只有一行该不同：

```
- 本机 = Windows 天阙九泉（id `win-jiuquan`）；对端经 ssh 可达，**不显式 ssh 就是在这一台执行**。
- 本机 = Linux TianQue（id `linux-tianque`）；对端经 ssh 可达，**不显式 ssh 就是在这一台执行**。
```

其余五行（标题、delegationDepth 判据、文件系统不共享、闭合标签）必须逐字相同。**哪天这条规律被破坏，就是有人单边改了 mjs 或漏了同步**——比逐个翻 session 文件快得多。

`injected block` 的 148 字符差来自拓扑段：Windows 侧多写 2.5GbE 网卡、三个 ssh 别名、路径风格；Linux 侧对应行更短。长度差不等于内容分叉。

## 关键教训：证据分层

| 证据 | 能证明 | 不能证明 |
|---|---|---|
| 独立 node probe（`import` 磁盘 mjs、手工触发两个 hook） | 两侧**文件**一致、逻辑输出一致（dispatch sha 相同） | 某个具体进程内存里加载的是这份 |
| 进程 `lstart` 晚于文件 `mtime` | 大概率加载了新版（ESM 启动时读盘、之后不重读）——**推断** | 不是直接观测 |
| 该实例自己写进 session 的注入文本 | **该实例**运行时确实注入了新判据与新 anchor | 另一台机器如何 |

父会话最初用 probe 输出当「该实例已生效」的证据，被用户以「你确定是我 linux 端正在启用的这个实例?」当场否证——probe 是另一个 pid，与目标实例无关。正确做法：去 session 里按字节找 `默认派活`，确认它出现在 `user/message` 的 `text` 里，同时看该消息是否带 `<device-anchor>`。

因此**不要用一个新进程的输出证明另一个进程的行为**；要证「这个实例」，只能用这个实例自己产出的字节。

## 另一条：会话级缓存

system prompt 在会话创建时算一次，**旧会话永远不会重建**。判断「是否生效」必须开新会话；拿老会话的 anchor 说「没生效」是误判。典型表现：进程 21:14:14 重启、文件 20:50:28 改动，21:14 那条会话前半段跑了旧 module 实例，就永久停在旧文案上。

## Linux 端口勘误（实测，覆盖旧记录）

```
ss -ltnp | grep -E ':(3080|3081|18788)'
LISTEN 127.0.0.1:3080  users:(("MainThread",pid=294908,fd=32))
LISTEN 127.0.0.1:18788 users:(("MainThread",pid=80665,fd=32))
ps -p 294908 → node /home/tianque/.local/bin/dsh web   （lstart 五 11月 27 21:14:14 2026）
/proc/294908/cwd -> /home/tianque
```

- Linux 侧 `dsh web` 实际监听 **3080**，`billion-context` 在 **18788**；`3081` 当日无监听。
- 所以「3080 实例」= Linux 的 dsh web 主实例，不是别的旁路进程。引用端口前先 `ss -ltnp` 实测，不要照抄 system prompt 或旧文档里的数字。

## 未处理的隐患

`profiles/web/cordis.patch.yml` 中 `device-context` 出现**两次**（约 239 行与 806 行），注释措辞还不同（其一多一句「理由见该文件头注释」）。说明两段 preset 定义各挂了同一插件。当前 `<device-anchor>` 数量正常、未翻倍，但同一 hook 被注册两次是潜在重复注入源。处理方式：保留一条、双机同步、开新会话验证 anchor 仍只出现一次。

## 复跑

```bash
# Windows
node C:/Users/27063/.dsh/.learn/run/probe-anchor.mjs
# Linux（脚本需 scp 过去）
ssh tianque 'node /tmp/probe-anchor.mjs'
```

证据文件：`~/.dsh/.learn/run/probe-anchor.mjs`、`out-win.json`、`out-lin.json`。判定标准：两侧 sha 永远相同、anchor 永远只差「本机 = 」一行。

## 相关

- `7898795f-0e50-471b-862d-748f6ad24cd8`：注入频率纪律、plan-anchor 指针、custom-bash 静默执行（本文的实现背景与频率全貌）
- 双机改动规则：改一侧即推另一侧，`scp` + 两侧 `md5sum` 校验；跨机命令单独成一条 `ssh`，不要与本地命令串进同一个 `&&`。
