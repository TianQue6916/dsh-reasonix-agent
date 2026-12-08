---
id: "d489b3aa-a417-4fc6-90ab-5d5193be78b7"
title: "Windows 计划任务静默化 v2：run-hidden.exe（GUI subsystem 宿主）落地、VBScript 两条路线实测失效、DACL 权限边界（2026-11-11）"
description: "2026-11-11 调查与实施记录：本机 16 个 console 直连计划任务产生 conhost 黑窗；实测 WScript.Shell.Run 拆分嵌套引号、WMI Win32_Process.Create 报 0x80041001，故改用自编译 GUI subsystem run-hidden.exe 作唯一宿主；8 个任务已改并验证，9 个因 DACL 仅授权 Administrators 需管理员脚本；含备份回滚与验收判据。"
status: "active"
created_at: "2026-11-11T10:59:26.249Z"
updated_at: "2026-11-11T10:59:26.249Z"
content_hash: "5dfa3434e64b83a2cada54472a68a1d5b7188dd03dd3cbc9df8088066bbba8f1"
source_paths:
  - ".dsh/storages/tools/src/run-hidden.c"
  - ".dsh/backup/tasks"
  - ".dsh-lab/logs/bili-io.csv"
  - ".dsh/profiles/desktop/cordis.patch.yml"
session_ids:
  - "96d44086-261e-462f-9137-7c9ed02be367"
memory_body_ids:
  []
---

# Windows 计划任务静默化 v2（run-hidden.exe 宿主，2026-11-11）

**性质**：调查 + 落地 + 权限边界记录。前置文档：`40e85439-8d36-4514-a3e1-58044e241b25`（2026-11-01 的 `wscript.exe + run-hidden.vbs` 路线，含 XML 回滚做法），本文修正该路线在**嵌套引号**场景下的适用性。相邻：`37e02e35-130b-4cd7-8fd2-9aec17f1f11e`（watchdog 设计）。

**结论一句话**：console exe 直连 Task Scheduler 必然带出 conhost 黑窗；本机改用自编译的 GUI subsystem 宿主 `C:\Users\27063\.dsh\storages\tools\run-hidden.exe` 包一层，8 个任务已验证通过，9 个因任务 DACL 只给 Administrators 而必须由管理员执行脚本改。

## 1. 为什么没用现成的 VBScript 路线

本机原有 16 个任务已经套了 `wscript.exe + run-hidden.vbs`，看似照抄即可。A/B 实测发现两条 VBS 路线都会**静默**出错：

- **`WScript.Shell.Run` 会吃掉嵌套引号**。同一条命令行分别直接 `CreateProcess` 和经 `WshShell.Run` 传给子进程：
  - 直接传 `-Command "Set-Location 'C:\Users\27063'; & 'x.exe' 1> 'a.log'"` → python 侧收到 `-Command` 后面**一个**元素 ✓
  - 经 `WshShell.Run` → 被按空格拆成 `"Set-Location"` / `"'C:\Users\27063';"` / `"&"` / … 共 6 个元素 ✗
  - 现有 16 个 vbs 任务能活，是因为它们的参数里没有嵌套引号；`ocr_p002` 正是这种形态，套 vbs 会静默跑错。
- **WMI `Win32_Process.Create` 走不通**：本机 `GetObject("winmgmts:...")` 直接返回 `0x80041001`，且拿不到子进程退出码。

## 2. run-hidden.exe 的设计理由与安全论证

源码 `C:\Users\27063\.dsh\storages\tools\src\run-hidden.c`，62 行，编译产物 ~62 KB，`PE subsystem=2`（GUI）已验证。argv 形态：`run-hidden.exe <真实 exe> [args...]`，创建进程并等待，透传退出码。

**选择 C 的理由是正确性，不是性能**：需要可控的 argv 拼接与退出码透传，VBS/WMI 两条现成路线都做不到。针对「agent 写的 C 会静默内存破坏」的既有顾虑，代码面只有一次 `HeapAlloc` + 一次定长 `memcpy` + 一次 `HeapFree`，无缓冲区拼接、无格式化字符串、无指针算术；且它属于「一次性宿主、稳定后不再动」，不属于会被反复改写的那类代码。

**验证覆盖 4 种最难形态**：嵌套引号、中文路径带空格、`cmd /c` 重定向、退出码透传（`exit 42` → 宿主返回 42）。

## 3. 使用与验收判据

套宿主后的 argv 形状（以 `pvz-lab-ilfix` 为例，`cmd /c` + 重定向仍要显式写全 `C:\Windows\System32\cmd.exe`）：

```
run-hidden.exe  C:\Windows\System32\cmd.exe  /c icacls "D:\50-游戏\pvz_inst" /setintegritylevel "(OI)(CI)Low" /T > C:\Users\27063\pvz_lab\ilfix.log 2>&1
```

验收必须三件套齐，不能只看「看起来对了」：

1. 手动 `Start-ScheduledTask` 后 `LastTaskResult=0`；
2. 目标日志确实新增一行（例：`C:\Users\27063\.dsh-lab\logs\bili-io.csv` 在 18:45:10 新增一行）；
3. 无残留宿主进程（`run-hidden.exe` 已退出）；长期任务则核对进程树形如 `run-hidden.exe(ppid) → powershell.exe(child)`。

## 4. 权限边界：DACL 只给 Administrators 的 9 个任务

`Set-ScheduledTask` 对 9 个任务报「拒绝访问」——这些任务的 DACL 只授权 Administrators，普通用户（`天阙九泉\27063`，`admin=False`）改不动；agent 侧也已无法提权：UAC 拒绝，系统 `sudo.exe` 处于**已禁用**状态（`已在此计算机上禁用 Sudo`）。

- 已改并验证的 8 个：`dsh-bili-io`、`dsh-bili-backup`、`DshHostWatchdog`、`GitHub-Mirror-Agent`、`GitHub-Mirror-Probe`、`pvz-lab-ilfix`、`pvz-lab-probe`、`pvz-probe`。
- 待管理员执行的 9 个：`temp_http_8000`、`ocr_p002`、`ocr_p003`、`git_push`、`cleanup_gui`、`dsh-SmartSnapshot`、`ReasonixGitHubBackup`、`exe_uninstall`、`LeanToolchainInstall`。
- 交接方式：桌面脚本 `C:\Users\27063\Desktop\静默化计划任务-管理员运行.cmd`，**幂等**（已改的自动 SKIP），结尾打印 `ok=9 fail=0` 并 `pause`。
- 改后再跑一遍核对脚本，输出应为全部 `OK`（按宿主校验，不看脚本自身声明）。

**回滚**：每个任务的原始定义在 `C:\Users\27063\.dsh\backup\tasks\<任务名>.xml`，
`Register-ScheduledTask -Xml (Get-Content '<...>.xml' -Raw) -TaskName '<任务名>' -Force`。

## 5. 判据升级：`-WindowStyle Hidden` 不算隐藏

`powershell.exe -WindowStyle Hidden` 只是启动后 `ShowWindow(SW_HIDE)`，console 从创建到被隐藏之间必闪 1 帧，因此不能用来冒充静默。宿主必须是 GUI subsystem（`run-hidden.exe` / `pythonw.exe` / `wscript.exe`）。静默也不等于不可观测：输出必须落日志文件。

该判据已固化为 persona 第 12 条「程序默认后台静默运行」（2026-11-11 用户要求），写入 `C:\Users\27063\.dsh\profiles\desktop\cordis.patch.yml` 的 `- id: persona` → `prefix` block scalar（第 11 条之后），`yaml.compose` 结构校验通过、行数 +7、与 1–11 条同属一个 scalar node；备份 `cordis.patch.yml.bak-20261111-185100-pre-silent-rule`。`patchReload: live`，**新会话生效**，当前会话系统提示是创建时快照。

## 6. 未决 / 边界事项

- `profiles/web/cordis.patch.yml` 有自己的 persona row，未同步第 12 条；`headless` 无 persona row。
- subagent 不继承该 persona row：`dsh-subagent` 与 persona 写同一 section name（`deployment:persona-prefix`），被 `dsh-mnemon` 的 `subagents.start({ persona: completionPersona })` 覆盖（见 `cordis.patch.yml:295` 附近注释）。
- 第三方任务（NVIDIA App、WPS `ksolaunch`、Firefox updater、HDDog、Nahimic）同为 console 直连，未动。
- `cleanup_gui` / `exe_uninstall` / `git_push` 的脚本在 `C:\Windows\Temp\*.ps1` 且用 Windows PowerShell 5.1，与本机「只用 pwsh 7」判据冲突；`cleanup_gui.ps1` 无读权限，来历待查。
