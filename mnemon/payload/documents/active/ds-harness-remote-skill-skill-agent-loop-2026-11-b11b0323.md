---
id: "b11b0323-9906-4ce6-8538-75b1585b9c16"
title: "ds-harness-remote 不搬运 skill：skill 归属 = agent loop 所在进程（2026-11-22）"
description: "2026-11-22 实测定论：/learn-translate 等 skill 由 host 进程读本地 ~/.dsh/skills 提供，remote 插件只转发 harness.remote.call、不传输 skill 字节；含判定规则表（手机经 relay / 本机当 client / Linux 本机）、rpc-router 入站方向误读的辨正、以及双机 ai-skills 靠 git 同步而非共享挂载。"
status: "active"
created_at: "2026-11-22T10:22:17.113Z"
updated_at: "2026-11-22T10:22:17.113Z"
content_hash: "7d5ce346c2522487d18cc214629c7d9a2e52a17334a847611c289622ed5fc202"
source_paths:
  - ".dsh/remote-entry.yml"
  - ".dsh/AGENTS.md"
  - ".dsh/skills"
  - "ai-skills/learn-translate/SKILL.md"
session_ids:
  - "4fbfb99b-c57f-4c75-96dc-68a0a5bc90b5"
memory_body_ids:
  []
---

# ds-harness-remote 不搬运 skill：归属只看 agent loop 在哪台进程

> 场景：用户问「手机/远端调的 `/learn-translate` 是哪个机子提供的」。2026-11-22 在本机（Windows，MINGW64_NT-10.0-26300 TianQue）实测取证后的定论。

## 结论

skill（技能）由 **agent loop 所在的那台进程** 提供，即该机本地的 `~/.dsh/skills`。`ds-harness-remote` 插件在这条链上**一个 skill 字节都不搬运**，只负责把远端发来的 `harness.remote.call` 转成 host 侧的入站 RPC。

## 机制（为什么必然如此）

1. skill 的本质是一份 Markdown 正文：dsh 的 skill tool 扫描 `~/.dsh/skills/` 下每个子目录的 `SKILL.md`，取 frontmatter 的 `name:` 建索引；调用 `/learn-translate` 时把该文件正文整段注入 prompt。因此「谁提供 skill」等价于「谁在组装 prompt」。
2. remote 的角色是写死的两端：`~/.dsh/remote-entry.yml` 中 `role: host` + `serverUrl: https://dsh.r2049.cn`，即本机是 host，该 URL 只是 relay（中继）。
3. 插件 README 第 7 行划定边界：Harness 仍跑在工作机上，带它自己的 workspaces / tools / permission controls；Remote 只是给授权设备**另一个窗口**。第 102 行封死幻想：`Remote does not expose general tool RPC, remote desktop, or file-mutation APIs.`
4. 权限判定留在 host 侧 ⇒ 若 skill 由远端提供，等于让 client 参与 prompt 组装，把 remote 变成远程注入通道，与该插件的权限模型直接冲突。这与 ssh 同形：远程跑 vim 读的是远端 `~/.vimrc`。

## 一个高频误读：`host rpc ok` 不是「本机在调远端」

`dist/rpc-router.js:111` 是**入站处理**：先 `this.invoke(request.payload.method, request.payload.params)` 处理远端请求，再 `createRpcResponse(request.id, result)` 回应。所以日志里满屏的

```
[INFO] [ds-harness-remote] host rpc ok {"method":"harness.remote.call","durationMs":1}
```

证明的是**本机正在当 host 伺候远端 client**，不是本机向远端发调用。

## 判定规则

| 用户从哪操作 | agent loop 在哪 | skill 来自 |
|---|---|---|
| 手机 App / 另一台机经 relay 连本机 | Windows（天阙九泉） | `C:\Users\27063\ai-skills` |
| 本机当 client 连 Linux 那台 host | 那台 Linux | 那台机的 `~/ai-skills`（独立副本） |
| 直接在 Linux 上开 dsh | 那台 Linux | 那台机的 `~/ai-skills`（独立副本） |

## 证据

- `~/.dsh/skills` 与 `~/.reasonix/skills` 均为 symlink，真身只有一份 `~/ai-skills` → 改那里即全端生效，不存在「同步三端」这个动作。
- 工具执行环境自带机器标识：`MINGW64_NT-10.0-26300 TianQue ... x86_64 Msys`；session 落在 `~/.dsh/sessions/--C-Users-27063--/`。不论消息从手机还是 `127.0.0.1:4065` 的 Web GUI 进来，bash 都是该机的 Git Bash。
- 反向证据：`~/.dsh/AGENTS.md:71-83` 记录「给 skill 目录改名不能停用它」，因为索引来自本地扫描 frontmatter 的 `name:`——文件系统健在才能解释这一行为。
- 「独立副本」而非共享挂载：`~/.dsh/peers/linux/PLAN.md` 表明 Linux 侧有自己一套 dsh 与 `~/.dsh`，两台 `ai-skills` 靠 git 同步（AGENTS.md 记录「现役双机各 99 项且内容一致」）。git 侧确已撞过冲突，留下 `SKILL.md.conflict.linux.<hash>.bak` 留存件。
- 该实例两种角色都登录过：host 侧与 client 侧各有独立 deviceId（**具体 id 与公钥不入档**），`trusted-peers.json` 里有三台 `platform: linux` 对端；`role: host` 只是当前生效的那一侧。

## 未检验 / 边界

- 未能把当时那条用户消息逐条对齐到 `host.log` 的具体 request id，因此「此刻是从手机还是从 Web GUI 发进来」只有时间吻合（同一分钟内连续入站 RPC），无 id 级证据。这不影响结论：两条通路的 agent loop 都在本机。
- CodeX / Cursor / Antigravity 的 ACP 域在本机启动时均报二进制不可用（`CODEX_BINARY_UNAVAILABLE`、`CURSOR_BINARY_UNAVAILABLE`、`agy ENOENT`），与 skill 归属无关，但说明这三条远端域在本机实际不可用。

## 下一步（当时未完成）

把两台机 `ai-skills` 的同步规则钉死（谁为主、冲突怎么解），让「双机各 99 项一致」从口头承诺变成可校验状态。冲突留存件的成因与 `sync_dsh.py` 的并集语义见相关文档。

## 相关文档

- `94e30a98-fb73-40e1-9bd2-696462bdbf1f`：dsh skills 根目录真身收敛与「技能删了又复活」根因（Windows 三入口 Junction、Linux 旧副本为复活源、EXTRA_PAIRS 指向旧副本、sync 无删除语义）。
- `1a58f1a4-be2d-4b56-8f98-d5c0887b5777`：sync_dsh.py 第二阶段（PLAN.md 各写各的、peers 只读镜像、冲突副本归档）。
