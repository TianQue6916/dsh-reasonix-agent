---
id: "515b3ba3-accd-4396-b6bb-09da3224e6a4"
title: "Windows 天阙九泉：Start-Process 报「Item has already been added」根因（PowerShell 5.1 大小写不敏感环境字典）与火绒「隐藏执行PowerShell」拦截的区分（2026-12-08）"
description: "2026-12-08 排查：winget 安装失败日志实为火绒敏感动作防护拦截 timeout→powershell；同时用最小复现证明本机 Windows PowerShell 5.1 的 Start-Process 因 Git Bash 导出 no_proxy/NO_PROXY 两份大小写重复环境变量而抛 ArgumentException，pwsh 7 无此问题。含证据链、已证伪方向、三种修法与推荐顺序。"
status: "active"
created_at: "2026-12-08T15:40:14.922Z"
updated_at: "2026-12-08T15:40:14.922Z"
content_hash: "cee4b72904a2b2b8a4fe06df30548dc00cb72fcab8f8f35209fa9def2d6c292b"
source_paths:
  - ".dsh/plans/eae01d93-8b11-41c7-96ad-dbc8d5d157d6.md"
session_ids:
  - "eae01d93-8b11-41c7-96ad-dbc8d5d157d6"
memory_body_ids:
  []
---

# Start-Process「Item has already been added」与火绒拦截：两个独立故障叠在一条日志里

排查对象：`winget install` 失败、同时火绒告警日志里出现 `powershell.exe` 被拦截。结论是**两个互不相干的故障**，必须分开修。

## 一、火绒这条日志拦截了什么

日志字段：
- 防护项目 `隐藏执行PowerShell`（系统防御 → 系统加固 → 敏感动作防护）
- 执行文件 `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`
- 操作进程 / 父进程 均为 `C:\Git\usr\bin\timeout.exe`（Git for Windows 自带的 coreutils `timeout`）
- 操作结果 `已阻止` —— winget 那条命令**没有执行**

判据是行为特征而非意图：「非用户在当前前台窗口手动启动的 powershell」即命中，用来防银狐 / 挖矿木马的横向移动（svchost / explorer 静默拉起 powershell 是典型手法）。**信任区对此规则无效**：信任区只管「报毒」，不管「敏感动作」（火绒论坛同类日志与官方回复口径）。要豁免只能在 `系统加固 → 敏感动作防护 → 隐藏执行PowerShell` 关规则或加自动处理规则。

注意：这里的「隐藏」不等于用了 `-WindowStyle Hidden`；`timeout.exe` 派生的子进程没有 attach 到用户可见控制台，即被判为非交互式拉起。

## 二、真根因：Windows PowerShell 5.1 的环境变量字典大小写不敏感

最小复现（只留一对大小写重复变量）：
```
Start-Process : Item has already been added. Key in dictionary: 'https_proxy'  Key being added: 'HTTPS_PROXY'
```
同样报错也出现在 `no_proxy` / `NO_PROXY` 上。

机制：`Start-Process` 要把父进程环境块复制给子进程，**Windows PowerShell 5.1 底层 `ProcessStartInfo.EnvironmentVariables` 是大小写不敏感的 `StringDictionary`**（.NET Framework 遗留设计，因 Win32 环境块本身按大小写不敏感语义只有一个 `PATH`）。Git Bash 同时导出 `no_proxy` 与 `NO_PROXY`（内容相同、大小写不同），插入即抛 `Item has already been added`，**整个 `Start-Process` 调用未执行**。pwsh 7 换成大小写敏感的 `Dictionary`，因此无此问题。

对照证据：
- `Start-Process cmd -ArgumentList '/c','exit'` 同样报错 → 与 winget 无关，任何目标都失败
- Windows PowerShell 5.1 用 `-Command` 直接跑 `winget --version` → `v1.29.380`，成功
- 纯 pwsh 7（从 git-bash 进入）里 `Start-Process winget --version` → 成功
- 注册表 `HKCU:\Environment` 只有大写 `HTTP_PROXY` / `HTTPS_PROXY`，小写版是 shell（bash）注入的，不是持久值
- 版本：powershell.exe `5.1.26100.10068`；pwsh `7.6.10`；winget `v1.29.380`

**与火绒无关**：即使关掉火绒，这段 `Start-Process` 照样抛 `ArgumentException`。

## 三、修法（推荐顺序 A → B 视情况 → C 不动）

**A. 不要用 powershell 包 winget（无副作用，推荐）**
`winget` 是原生 exe（`C:\Users\27063\AppData\Local\Microsoft\WindowsApps\winget.exe`），直接调：
```
timeout 30 winget install --id <包 ID> --silent --accept-package-agreements --accept-source-agreements
```
`timeout → powershell → Start-Process → winget` 三层包装没有收益，还多触发一条 HIPS 规则。已实测 `winget --version`、`winget list --name Git` 均 exit=0（后者打印 msstore 源协议确认，属正常输出非报错）。走 `timeout → powershell → Start-Process winget` 全链在环境变量去重后也验证通过（`chain-ok`、`exitChain=0`）。

**B. 清掉 bash 侧的小写 proxy 重复（可选，修根因）**
在 `~/.bashrc` 或 DSH 的 spawn env 里只保留大写一套。代价：`curl`/`wget` 等 Linux 风格工具读小写版，删除后可能走不通代理 —— 动之前先确认代理链配置，不要盲改。

**C. 给火绒规则加豁免（不推荐）**
关闭该规则等于主动削掉一层行为防御（银狐/挖矿木马核心拦截点之一）。仅在确认所有 powershell 调用都是自写脚本时才考虑。

## 四、边界与后续

- 纯 Windows 侧问题：火绒与 Windows PowerShell 5.1 都是 Windows 特有，Linux 对端（`ssh tianque`）无对应问题，**不需要双机同步**。
- 通用教训：从 Git Bash 拉起 Windows 程序优先直接调用 exe，别让 shell 当中间层 —— bash 的小写约定（`http_proxy`/`no_proxy`）与 Win32 大小写不敏感环境块在同一进程树相遇就会撞车，`Start-Process` 只是最显眼的症状。
- 相关但不同的问题：双机代理栈冲突（Node 24 `NODE_USE_ENV_PROXY` 把内网请求送进 127.0.0.1 代理）见文档 `98778ce8-34a1-4a13-9d4e-3a58cec896c4`；低完整性令牌下 `Start-Process` 重定向致 pwsh 静默死亡见 `ae779383-9df9-41c2-b02e-b13c711b17e1`。
