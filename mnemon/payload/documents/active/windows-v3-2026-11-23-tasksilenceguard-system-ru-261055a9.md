---
id: "261055a9-ab2a-44ee-b2a1-ef23290d6cf5"
title: "Windows 计划任务黑窗收口 v3（2026-11-23）：TaskSilenceGuard 自愈守卫、SYSTEM 下 run-hidden 2 0xC0000142、SDDL 审计边界"
description: "2026-11-23 收口记录：定位 11 个 console-subsystem 直连计划任务（元凶 dsh-ioaudit-proc 每 1 分钟）；用 silence-console-tasks.ps1 + SYSTEM 身份 TaskSilenceGuard（每 10 分钟自愈）落地；A/B 采样 80/923 vs 0/923；实测 SYSTEM 身份下 run-hidden.exe 包任何 console 映像均 0xC0000142；Register-ScheduledTask 无 -SecurityDescriptor 导致审计只能走日志文件；遗留 dsh-ioaudit-usn 长期 0xC0000142。"
status: "active"
created_at: "2026-11-22T19:37:17.554Z"
updated_at: "2026-11-22T19:37:17.554Z"
content_hash: "04297de73c2b9e974262f78ff01b83230360b76f7af2e9fc4d69c5cc5099f22e"
source_paths:
  - ".dsh/storages/tools/silence-console-tasks.ps1"
  - ".dsh/storages/tools/install-silence-guard.ps1"
  - ".dsh/storages/tools/src/run-hidden.c"
  - ".dsh/.learn/run/ab-test.ps1"
  - ".dsh/.learn/run/test-system-console.ps1"
  - ".dsh/backup/tasks/silence-log.txt"
session_ids:
  - "ac5ea9aa-d0db-4ba5-8e67-40f982f1b0c7"
memory_body_ids:
  []
---

# Windows 计划任务黑窗收口 v3（2026-11-23）

**性质**：根因定位 + 落地 + 反例记录。前置文档：`d489b3aa-a417-4fc6-90ab-5d5193be78b7`（v2，run-hidden.exe 宿主与 DACL 边界）、`40e85439-8d36-4514-a3e1-58044e241b25`（v1，VBScript 路线）。
**范围**：本机 Windows 天阙九泉（win-jiuquan）。Linux 对端无关。

## 结论

桌面一秒闪过的黑窗口由 **11 个「console-subsystem 映像直连 Task Scheduler」的计划任务**产生，不是 dsh 进程本身在弹窗。高频三件：

| 任务 | 频率 | 原执行体 | 状态 |
|---|---|---|---|
| `dsh-ioaudit-proc` | 每 1 分钟 | 裸 `pwsh.exe` | 元凶 |
| `dsh-bili-io` | 每 5 分钟 | 裸 `pwsh.exe` | 次之 |
| `dsh-usn-aggregate` | 每 30 分钟 | 裸 `python.exe` | 偶发 |

## 为什么 `-WindowStyle Hidden` 无效（机制）

Windows 的 console 是「进程挂载 console」模型：`powershell.exe` / `pwsh.exe` / `python.exe` / `cmd.exe` 被创建时内核必须先分配 console，`conhost.exe` 随之建窗 **并完成首帧绘制**。`ShowWindow` 调用发生在这之后，因此 `-WindowStyle Hidden` 只能隐藏「之后自己调的那次」，管不到 conhost 建窗那一帧。`Settings.Hidden=True` 更无关——那只是 Task Scheduler 界面里的可见性标志。

唯一可靠路径：**父进程本身是 GUI subsystem**，用 `STARTF_USESHOWWINDOW + SW_HIDE` 启动子进程，子 console 窗口「生下来就是隐藏的」。本机现成工具 `C:\Users\27063\.dsh\storages\tools\run-hidden.exe`（源码 `.dsh/storages/tools/src/run-hidden.c`，PE Subsystem=2，`-mwindows` 编译）。

## 证据：A/B 对照采样

脚本 `C:\Users\27063\.dsh\.learn\run\ab-test.ps1`，枚举 `ConsoleWindowClass` / `CASCADIA_HOSTING_WINDOW_CLASS` / `PseudoConsoleWindow` 顶层窗口 + `IsWindowVisible`，923 次采样：

```
A 组：console 父进程启动 powershell（等价于 Task Scheduler 直连）→ 可见命中 80/923   ← 会闪
B 组：run-hidden.exe 启动同一条命令                          → 可见命中  0/923   ← 窗口存在但 hidden
```

改造后真实任务复核：`dsh-bili-io` / `dsh-ioaudit-proc` / `dsh-usn-aggregate` 的 `LastTaskResult` 全为 0，exec 均为 `run-hidden.exe`。

## 为什么问题拖了一个月（根因）

`C:\Users\27063\.dsh\storages\tools\apply-silent-tasks.ps1` 在 2026-11-11 运行过，但日志第一行是 `WhatIf=True`——**只演练，一行没落地**。同时 `dsh-bili-io` 后来被重建退回裸 `pwsh.exe`。所以 v2 的「已改 8 个」并不覆盖当前全集。

## 落地物

1. `C:\Users\27063\.dsh\storages\tools\silence-console-tasks.ps1`
   - 扫全部非 `\Microsoft\` 任务；按 **PE subsystem**（读映像头，判定 console 与否）+ `LogonType` 决定是否包装。
   - 命中则改成 `run-hidden.exe + 原执行体 + 原参数`；改前自动导出 XML 备份到 `C:\Users\27063\.dsh\backup\tasks\`。
   - 本轮结果：`patched=10 untouched=56 fail=0`（另一处统计 `untouched=81` 因扫描口径/时点差异）。
2. `TaskSilenceGuard`（`install-silence-guard.ps1` 注册）
   - Principal=`ServiceAccount`（SYSTEM）+ `RunLevel=Highest`；触发器每 10 分钟 + 登录。
   - 直接 `Exec=C:\Program Files\PowerShell\7\pwsh.exe`，**不包 run-hidden**（见下节反例）。
   - 已在 03:30:02 由调度器自行触发一次（`patched=0 untouched=81 fail=0`），非手动。
   - 作用：上游重建任务退回裸 console 执行体时，10 分钟内自动改回。
3. 启用 `Microsoft-Windows-TaskScheduler/Operational` 事件日志（此前是关的，查 3 小时返回「找不到与指定的选择条件匹配的事件」）。之后可精确回溯哪个任务、哪个 PID 弹窗。
4. 审计入口：`Get-Content C:\Users\27063\.dsh\backup\tasks\silence-log.txt`。

## 反例 / 坑（这是本轮最贵的部分）

**SYSTEM 身份下 `run-hidden.exe` 一律挂**。实测脚本 `C:\Users\27063\.dsh\.learn\run\test-system-console.ps1`：

```
SysT1_PS5      powershell.exe 直连        result=0x00000000
SysT2_PS7      pwsh.exe 直连              result=0x00000000
SysT3_Run_PS5  run-hidden → powershell    result=0xC0000142  (3221225794)
SysT4_Run_PS7  run-hidden → pwsh          result=0xC0000142
SysT5_Cmd      cmd.exe 直连               result=0x00000000
SysT6_Py       python.exe 直连            result=0xC0000142
```

第一次按常规把守卫也包成 run-hidden，结果**每 10 分钟静默失败**，只有查事件日志才看得出来。session 0 本来没有桌面，守卫直连 console 映像反而正确。

**`Register-ScheduledTask` 没有 `-SecurityDescriptor` 参数**（PS 7.6 与 5.1 都没有；`InvalidArgument / NamedParameterNotFound`）。想给 SYSTEM 任务写 SDDL 让当前用户 `schtasks /query` 可读的路走不通，只能回退。后果：`schtasks /query /tn TaskSilenceGuard` 以用户身份报 `Access denied`，**审计只能走 silence-log.txt + 事件日志**。

**命令行传参坑**：Windows 反斜杠路径塞进 bash heredoc / printf 会被吞（`missing unicode digit for \U`，`C:\Users�63\...`），用 .cmd 包一层再调，或改用 .ps1 文件而不是内联字符串。

## 遗留（未改，已知）

- **`dsh-ioaudit-usn` 是坏的**：`python.exe` + `ServiceAccount`，自建立起 `LastTaskResult` 恒为 `0xC0000142`，每 30 分钟失败一次，从未成功。不弹窗（session 0）但白跑。修法：Principal 改成当前用户 + 套 `run-hidden.exe`。
- **`扩展屏自启`**（`deviceinstaller64.exe enableidd 1`）也被包装；登录触发一次，若该程序需要真实控制台输出可能失败，概率低，回滚即可。
- **`Git for Windows Updater`** 用 `git-bash.exe --hide`，官方任务，未动；每周一次，mintty 可能仍闪一帧。

## 回滚

```powershell
# 看守卫动作
Get-Content C:\Users\27063\.dsh\backup\tasks\silence-log.txt
# 看最近谁启动过（需管理员）
Get-WinEvent -LogName 'Microsoft-Windows-TaskScheduler/Operational' -MaxEvents 200 |
  Where-Object Id -eq 100 | Select-Object TimeCreated, @{n='T';e={([xml]$_.ToXml()).Event.EventData.Data[0]}}
# 回滚单个任务
Register-ScheduledTask -Xml (Get-Content 'C:\Users\27063\.dsh\backup\tasks\dsh-ioaudit-proc.xml' -Raw) `
  -TaskName 'dsh-ioaudit-proc' -Force
```

## 判据（复用）

任务是否「已静默」的三个判据：① `Exec` 是 `run-hidden.exe` 且 `LastTaskResult=0`；② 触发窗口内 `ConsoleWindowClass` 采样可见命中为 0；③ `silence-log.txt` 有对应时间戳记录。三者同时满足才算，别只看 ①。
