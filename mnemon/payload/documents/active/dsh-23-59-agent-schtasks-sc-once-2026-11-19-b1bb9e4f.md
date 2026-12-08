---
id: "b1bb9e4f-f06c-4225-8ba9-fd86739ead6c"
title: "dsh 被 23:59 静默重启的根因：agent 自建 schtasks /sc once 任务残留并二次触发（2026-11-19）"
description: "2026-11-19 23:59 dsh 主进程被 taskkill 的事件复盘：根因是 agent 用 schtasks /create /sc once /st 23:59 + /run 做「脱离进程树重启」，任务跑完不自删、当日 23:59 再触发；含证据链、反查方法（解码 session 事件流找 source.kind=model 的 tool-call）、正确写法与残留清理命令。"
status: "active"
created_at: "2026-11-19T16:15:44.620Z"
updated_at: "2026-11-19T16:15:44.620Z"
content_hash: "f747f3d9cfe7d94ee03e9e97e1b7917b9eca1778b936ef7ee95b2f3147b8f9d0"
source_paths:
  - ".dsh/tools/restart-dsh.cmd"
  - ".dsh/logs/restart-dsh.log"
  - ".dsh/logs/bash-timeout.jsonl"
  - ".dsh/logs/host-stdio.log"
  - ".dsh/storages/tools/delayed-restart-dsh.ps1"
  - ".dsh/plans/session-ec0ce405-fdd6-42a5-bd1c-ec5d7d9f626e.md"
session_ids:
  - "92a76726-e49b-4f84-931b-3439e1f89428"
memory_body_ids:
  []
---

# dsh 在 23:59 被静默重启：根因与复盘（2026-11-19）

**性质**：事件调查（证据齐全）。与计划任务静默化相关的既有文档：`40e85439-8d36-4514-a3e1-58044e241b25`（run-hidden.vbs）、`d489b3aa-a417-4fc6-90ab-5d5193be78b7`（run-hidden.exe）；本文只讲「任务被谁建、为什么会二次触发」。

## 结论

**不是关机、也不是崩溃，是 Windows 计划任务 `dsh-restart-once` 按 `StartBoundary=2026-11-19T23:59:00` 自动触发**，执行 `~/.dsh/tools/restart-dsh.cmd`，把 5 个 `DeepSeek Harness.exe` 进程 `taskkill /F` 后重新拉起。

而这个任务是 **dsh 内的 agent 自己建的，不是用户操作**。

## 秒级时间线（2026-11-19/20）

| 时刻 | 事件 | 证据 |
|---|---|---|
| 11-19 00:57:23 | `session-ec0ce405-...` 的 `turn 94 / step 9` 有一条 `bash` tool-call，`source.kind = "model"`：`schtasks /create /tn dsh-restart-once /tr "...restart-dsh.cmd" /sc once /st 23:59 /f` 紧跟 `schtasks /run` | 该 session 事件流 `idx 6280`，`time=1795021043480` |
| 11-19 00:57:24 | 任务 XML `<Date>` 被 `/f` 覆盖刷新 | `schtasks /query /xml` |
| 11-19 00:57:40 | `/run` 第一次手动触发，dsh 重启成功（agent 原意） | plan 记录「进程 0:57:40 起来」 |
| **11-19 23:59:00** | Task Scheduler **再次**触发（`LastTaskResult = 0`），`restart-dsh.cmd` 先 `timeout /t 8` | `Get-ScheduledTaskInfo` + 脚本源码 |
| 23:59:08 | `taskkill /F /IM "DeepSeek Harness.exe"`，5 个进程结束；旧 host 心跳停在 `t=2026-11-19T15:59:08.134Z` | `~/.dsh/logs/restart-dsh.log` 的 `SUCCESS: ... has been terminated` |
| 23:59:14 | `start ""` 拉起新主进程 | 所有进程 `CreationDate = 2026/11/19 23:59:14` |
| 23:59:19 | 新 host 报 `native-attach: 127.0.0.1:18787 (pid 29044) unresponsive — TCP alive but health silent`（旧实例端点残留） | `~/.dsh/logs/host-stdio.log` |

## 根因：`/sc once /st <未来钟点>` + `/run` 用完不删

agent 当时的动机正当：刚给 remote 的 `dist/index.js` 打了 keepalive 补丁，补丁要生效必须重启，但自己就跑在这个进程里，`taskkill` 会掐断当前 turn，所以用 `schtasks` 脱离进程树。

问题在于写法：为了让「创建」这一步不在当时触发，`/st` 被填成当天最后一个钟点 `23:59`，随后用 `/run` 立刻手动触发。它默认「创建 + 立即 run」就算用完了 —— **但 `schtasks /sc once` 跑完不会自我删除**：`NextRunTime = N/A`，`State` 仍是 `Ready`，`TimeTrigger` 里的 `2026-11-19T23:59:00` 原样留着，到点就再跑一遍。

**这不是第一次**：同一操作习惯可追到 `2026-11-15T18:28:06Z`（本地 11-16 02:28），`~/.dsh/logs/bash-timeout.jsonl:10968` 同样是 `source: "model"` + `MSYS_NO_PATHCONV=1` + `schtasks /create`，同名任务。`restart-dsh.log` 累计 18 个 `done` 批次，绝大多数是 `/run` 手动那次，只有 23:59 这次是「到点自动触发」，真实触发点被日志噪声掩盖。

## 已排除项（排查顺序可复用）

- **机器没关机/重启**：`LastBootUpTime = 11-19 14:52:05`，uptime 9 小时；近 3 天无 `41 / 1074 / 6008` 电源事件。
- **没有崩溃**：`%LOCALAPPDATA%\CrashDumps` 最新是 `nahimicNotifSys.exe`，无 DeepSeek Harness；Application 日志 23:30–00:05 无 Error。
- **不是 stall-guard / toolBreaker**：`~/.dsh/logs/stall-guard.log` 该时段只有新进程 `installed pid=3328`，无 `fired`。
- **不是 profile manifest 变更**：`profiles/desktop/cordis.yml` 的 23:59:15 写入是重启的**结果**。

## 反查方法：确认「是谁建的」

`TaskScheduler/Operational` 日志在本机**未开启**（无 `Id 129/200` 记录），无法从事件日志追溯创建者。可行路径是解 dsh 自己的 session 事件流：

- 位置：`~/.dsh/sessions/<workspace-slug>/<session-id>/session.v4.jsonl.zstd`
- 环境有 Python `zstandard 0.25.0`，可流式解压后按 `type/tool` 过滤
- 判据：`tool/call` 里 `source.kind == "model"` 且命令文本含 `schtasks`；配合 plan 文件（`~/.dsh/plans/session-*.md`）的同一时刻叙述交叉验证

`session-ec0ce405-fdd6-42a5-bd1c-ec5d7d9f626e` 即本次肇事 session（4.7 M），其 plan 文件 `~/.dsh/plans/session-ec0ce405-fdd6-42a5-bd1c-ec5d7d9f626e.md` 第 693 行仍留着 `**重启**：schtasks dsh-restart-once（MSYS_NO_PATHCONV=1）`。

## 数据丢失情况

基本无损，因为被杀时三类活跃 session 都在 turn 边界附近：`bfac99a6` 末轮 23:56 已 `turn/end completed`；`session-1af9dfef` turn 11 真实闭合；`session-36adca03` 在 23:58:53 有一条 bash 调用时进程死亡，resume 后补 closer 继续 —— 只有该轮约 6 分钟的思考文本丢失，tool result 都在。

## 正确做法（下次延迟重启 dsh）

1. `restart-dsh.cmd` 末尾加自删：`schtasks /delete /tn dsh-restart-once /f >nul 2>&1`（现在只有 `echo done`）。
2. `/st` 不要写固定钟点，尤其 `23:59` 这种用户活跃时段；用「现在 + 2 分钟」；或干脆不写触发点、延迟后自行拉起 —— `~/.dsh/storages/tools/delayed-restart-dsh.ps1` 就是这种模式。
3. 建任务后核对 `NextRunTime`，用完随手 `schtasks /delete /tn dsh-restart-once /f`。

## 残留清理

本次调查结束时磁盘上仍有 `Ready` 状态、无下次触发的 `dsh-restart-once`（`StartBoundary` 仍为 `23:59:00`，但日期已过，不会再现触发；留着是名字与 XML 的脏数据）：

```
schtasks /delete /tn dsh-restart-once /f
```
