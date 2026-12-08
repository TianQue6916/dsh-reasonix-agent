---
id: "1d9ff299-2200-4b13-8fe1-96480ba9bc1f"
title: "dsh session 跨机不可共享：header.cwd 硬校验、多帧 zstd、lock，与 remote 插件的「切 host」正解（2026-12-03 实测）"
description: "Windows↔Linux 两台物理机之间 session 为何「不出现 / 不同步」的定层结论：不是 sync 漏配，是 session 属于进程运行态；含 B 路（搬文件）在 Windows→Linux 方向被 path.isAbsolute 判非法的证据与绕过法、多帧 zstd / flock 两个坑，以及三种解法的取舍与判据。"
status: "active"
created_at: "2026-12-03T14:08:38.535Z"
updated_at: "2026-12-03T14:08:38.535Z"
content_hash: "e239a4819ee3e676f852ad4f9381b001c4f95d09e87a96cfdd84878d36717181"
source_paths:
  - ".dsh/remote-entry.yml"
  - ".dsh/storages/tools/sync_dsh.py"
  - ".dsh/.agent-presets/anchored-standard/device-context.mjs"
  - ".dsh/launch-dsh.ps1"
session_ids:
  - "be1845a2-dc1f-4cd9-83dd-b8c2c4af9796"
memory_body_ids:
  []
---

# dsh session 跨机不可共享（2026-12-03 实测）

场景：用户发现 Windows 上新建/更新的 session 在 Linux 侧（或 remote client 里）「列表里不出现、内容不更新」，怀疑是 `sync_dsh.py` 同步没做到位。

**定性：不是同步漏配，是 session 本身就是进程运行态，两台机上不存在「同一个 session」。** remote 插件（`ds-harness-remote`）提供的不是 session 同步，而是把远端原生 UI 的请求改道到某一台 host 进程内的 gateway —— 连哪台 host，就只看得到那台进程里那套 session。

相关但不同层的边界：`b11b0323-9906-4ce6-8538-75b1585b9c16`（remote 也不搬运 skill，skill 归属 = agent loop 所在进程）。

## 一、现场三条硬事实（实测）

| 事实 | 证据 |
|---|---|
| Windows 只有一个 dsh 进程在服务 GUI，且只绑 loopback | `netstat` 仅 `127.0.0.1:12076 LISTENING pid 29068`（= DeepSeek Harness.exe）；`curl 127.0.0.1:12076` → 401（活着、要 token）；`100.84.67.49:12076` → 000（Tailscale 口上无监听） |
| Linux 是另一个进程、另一套 sessions | `ssh tianque` 上是 `node /home/tianque/.local/bin/dsh web`，绑 `127.0.0.1:3080`；`~/.dsh/sessions/` 下只有 `--home-tianque--`、`--tmp--` 等桶，**`--C-Users-27063--` 桶不存在** |
| session 文件带本机绝对路径，被同步脚本有意排除 | 解压真实 `session.v4.jsonl.zstd` 首行 `type=session`，keys = `cwd / id / createdAt / agentPreset / delegationDepth / version`；`.dsh/storages/tools/sync_dsh.py` 排除清单含 `'sessions'`（注释「核心排除：sessions / storages 运行态」） |

## 二、remote 插件到底做了什么（desktop 侧 0.6.5）

- `remote-entry.yml` 三个 role：`host` / `client` / `both`；两台都配成 `role: host`，连中继 `https://dsh.r2049.cn`。`hostControl: true` 只决定「是否与中继建出站连接」，即远端 client 能否看见这台机。
- host 侧：插件 `inject(["typertGateway"])`，把本机官方 gateway 包成 `localGateway`，按白名单直通；session 段白名单为 `session/list`、`session/follow`、`session/prompt`、`session/cancel`、`session/page`。远端原生 UI 被整体改道到 host gateway。
- 关键否定证据：全包 `grep zstd` 零命中、`grep session.v4` 零命中 ⇒ **插件从不读磁盘 session store**，列表来自 host 进程内 `session/list`。「当前进程不认识」的会话它给不出来。
- 列表是**拉取式**（`sessions.list` / `sessions.refresh` / `session/page`），非推送：host 上新开 session，client 不 refresh 就不出现。

## 三、B 路（搬文件）在 Windows→Linux 方向连「列出来」都过不去

不是「cwd 目录不存在跑不起来」，是**第一行 header 校验直接判非法**：

- `dsh-session-format-v3-to-v4/lib/index.js:970` 与 `dsh-session-persistence-jsonl/lib/index.js:845` 均用 `import { isAbsolute } from "node:path"` 校验 `header.cwd` —— 平台相关。
- node v24 实测：`posix.isAbsolute("C:\\Users\\27063")` = **false**；`win32.isAbsolute("/home/tianque")` = **true**。
- 后果两级：`readGenerationHeader` 见 `malformed` 即 `return undefined`，`listArtifacts` 再 `continue` ⇒ **列表里静默消失、不报错**（易误判文件没搬过去）；显式 `--resume` 则抛 `corrupt session log: first line is not a session header`。
- zstd 解码、事件重放、`interruptedTurnClosers` 修复都轮不到。反方向（Linux→Windows）能过校验，坏在后续工具执行。

**唯一低成本绕过**：改写第一帧 header 里的 `cwd` 为目标机合法且存在的绝对路径（如 `/home/tianque`）。其余不敏感 —— 目录分桶名无所谓（`listProjectDirs()` 全 root 扫描，与当前 cwd 无关），session 目录名只要等于 `encodeSegment(id)` 即可（`findLog` 只认这一层）。

## 四、两个会踩的坑

1. **`session.v4.jsonl.zstd` 是多帧 zstd，第一帧恰好一行 header**。node 的 `zlib.zstdDecompressSync` 与 `createZstdDecompress()` 流式解码**都只吐第一帧** —— 实测解 29267 B 只得 268 字符（1 行），极易误判为文件截断。正确做法：python `zstandard` + `stream_reader(..., read_across_frames=True)`（得 25 行 / 7 帧）；dsh 自身用 `scanZstdFrames()` 逐帧解。
2. **resume 会写盘**：`interruptedTurnClosers(persisted)` 生成的合成 closer 事件会 append 回文件（`dsh-agent-loop/lib/index.js:1992-1993`），所以只读挂载/无写权限的搬法必然失败；`session.lock` 用 `flock` / `LockFileEx` 独占，两边不能同时持有。另：同一磁盘上不要另起第二个 dsh 进程打开同一 session（`launch-dsh.ps1` 头注释已声明无跨进程锁）。

## 五、三种解法与取舍

| 路 | 做法 | 代价 / 判据 |
|---|---|---|
| **A（推荐）** | client 侧把 host 从 Linux 切到 Windows，再对 workspace refresh / 重进 | 零迁移，唯一「同一个会话」的形态。判据：切过去能看到 `--C-Users-27063--` 桶下刚建的 session 并能发消息。若 refresh 后仍不出现，说明 dsh 核心 `session/list` 对「跨进程创建但同磁盘」的会话不做重建，那才是要动的地方 |
| **B** | `scp -r` 到 Linux 的另一个桶后 `dsh tui --resume <id>` | 不改 header `cwd` 走不通；改了也只是**历史副本**，从此两份分叉；不可两边同时跑。适合翻历史/接着想，不适合「一边跑一边看」 |
| **C** | `remote-entry.yml` 里 `remoteTools.enabled` 置 true 并重启 | agent 侧注册 `remote_list_sessions` / `remote_read_session` / `remote_send_message` / `remote_wait_sessions` / `remote_interrupt_session`（幂等 `operationId` + receipt）。形态 = Linux 下指令、Windows 真跑。走工具面而非 UI，中继在中间 |

若真做 B，顺序：备份原文件 → 解多帧 → 改写第一行 `cwd` → 重压为多帧 → 先在目标机验证能列出 → 再 resume。

## 六、顺带纠正的环境事实

`device-anchor` 文案里 desktop 端口写的是 `127.0.0.1:4065`，**实测是 12076**。4065 只出现在 `.dsh/.agent-presets/anchored-standard/device-context.mjs:94` 的旧文案里，dsh 源码 `\b4065\b` 零命中。

## 七、仍未验证（不影响上述结论）

- 目标机缺 `agentPreset` 时的确切报错文本。
- 跨机残留 `session.lock` 的 takeover 语义。
