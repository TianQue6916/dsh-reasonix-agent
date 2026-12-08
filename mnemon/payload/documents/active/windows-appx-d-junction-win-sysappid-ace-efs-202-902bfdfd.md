---
id: "902bfdfd-7892-4404-b1b7-7d1e67f638a9"
title: "Windows Appx 默认卷迁 D 盘失败诊断：junction + WIN://SYSAPPID 条件 ACE ≠ EFS（2026-12-08）"
description: "2026-12-08 调查：D:\\WindowsApps junction 指向 D:\\80-系统\\WindowsApps，普通身份 Access denied 的真实根因是 AppModel package-identity 条件 ACE（Exists WIN://SYSAPPID），不是 EFS；含 winget source 0x87AF000E 的修复路径、EFS 假说的三条反证、提权链 quirk（火绒拦 timeout→powershell 5.1 + no_proxy/NO_PROXY 大小写冲突使 Start-Process 5.1 全废）与验收判据。"
status: "active"
created_at: "2026-12-08T15:57:27.225Z"
updated_at: "2026-12-08T15:57:27.225Z"
content_hash: "ebed7d3c4d0f183beb3e496a2cf82437d8507c43a09e27f2ba131a5e73239307"
source_paths:
  - ".dsh/.learn/run/env-audit/GAP-LIST.md"
  - ".dsh/.learn/run/env-audit/verify/page-1.png"
session_ids:
  - "50803ee2-68b7-4853-b2fb-1bca07ba4266"
memory_body_ids:
  []
---

# Windows Appx 默认卷迁 D 盘失败诊断（2026-12-08）

结论先行：`D:\WindowsApps` 上的 `Access denied` **不是 EFS 问题，也不是卷或 D 盘位置问题**，而是 AppModel 的 package-identity 条件 ACE（`WIN://SYSAPPID` claim）。因此「以后任何 MSIX 包落到 D 盘就会复现故障」这一担忧不成立，无需任何解密操作。

## 拓扑事实（实测）

- `D:\WindowsApps` 是一个 **junction**，Reparse Tag `0xa0000003`（Mount Point），
  `Substitute Name: \??\D:\80-系统\WindowsApps`，`Print Name: D:\80-系统\WindowsApps`。
  即它与 `D:\Toolbox` 同属 `D:\80-系统` 这一级（中文目录名在 reparse data 中以 UTF-16 存储，故十六进制 dump 里看到乱码字节，属正常）。
- 创建时间 2026-11-03 01:36:04，与 `Set-AppxDefaultVolume -Volume 'D:'` 实验同期。

## 为什么普通身份 `GetDirectories` 被拒，却能读包内文件

目录级 ACL 只给 `BUILTIN\Users:(Rc,S,RD,REA,X,RA)` —— 有 `RD`（列目录）但**没有 `FR`**；而包目录里的文件带上无条件 `(A;OICI;FR;;;BU)`，所以：

| 操作 | 结果 |
|---|---|
| `Get-ChildItem D:\WindowsApps`（普通身份） | `Access to the path ... is denied` |
| `Get-Item <包>\AppxManifest.xml` / 读内容 | **成功**（READ OK, 6358 bytes） |
| `icacls` / `fsutil reparsepoint`（普通身份） | 拒绝（连读 DACL 都不允许） |

⇒ **「枚举被拒」不等于「目录为空」也不等于「包坏了」。** 曾有一个 subagent 因普通身份枚举失败而误报「D:\WindowsApps 已空」，实际有 66 个包（Office.ActionsServer、OpenAI.Codex、StartExperiencesApp、WinML/WinAppRuntime EP、WeixinShare 等）。

## 推翻 EFS 假说的三条证据

1. **Encrypted 文件在 D 盘包里是常态且可读**：`D:\WindowsApps\Microsoft.Office.ActionsServer_16.0.20625.20174_neutral__8wekyb3d8bbwe\AppxManifest.xml` / `AppxBlockMap.xml` 属性为 `[Archive, Encrypted]`，普通身份直接读出 6358 字节。若 EFS 是根因，这些包应全部失效，实际全部正常。
2. **真正的开关是条件 ACE**：
   ```sddl
   (XA;OICI;0x1200a9;;;BU;(WIN://SYSAPPID Contains "Microsoft.Winget.Source_8wekyb3d8bbwe"))
   (A;OICI;FR;;;BU)          ; 无条件读
   ```
   `BUILTIN\Users` 只有在 token 携带对应 `WIN://SYSAPPID` claim 时才获得权限 —— 这是 AppModel 包隔离，不是普通 ACL，更不是加密。
3. **C 盘新装的对照结构一模一样**：`C:\Program Files\WindowsApps\Microsoft.Winget.Source_2026.1208.1433.27_...\Public\index.db` 的 SDDL 里同样出现 `(XA;...;BU;(WIN://SYSAPPID Contains "..."))` + `(A;ID;FR;;;BU)`。所以坏的是**那个具体 MSIX 包实例**，与盘符无关。

另：`cipher /c 'D:\WindowsApps'` 早先输出 `U WindowsApps`（U = Unencrypted），即目录本身未加密；`Get-Item` 的 `Attributes` 只有 `Directory, ReparsePoint`。

## winget 源故障（0x87AF000E）的处置与验收

- 现象：winget 源不可用 / 索引异常，旧 source 目录曾落在 D 盘 Appx 位置。
- 处置：卸载后重装到 C 盘默认位置；确认旧目录 `Test-Path → False`（卸载干净），`Appx 默认卷` 已设回 `C:`。
- 验收：新索引真实可用（429 行真实索引），`winget --version` → `v1.29.380`，`winget list --name Git` 正常（`msstore` 源的协议确认提示属正常，不是报错）。
- 双机工具清单终态：Windows `D:\Toolbox\bin` 18/18（pandoc rg jq yq fd bat fzf ffmpeg gh delta duckdb qpdf typst ddjvu djvudump …），Linux 对端 9/9，对端零新装。`pandoc → PDF` 默认模板直出中文与公式正常（MiKTeX 侧已装 `unicode-math`），已用 MiKTeX 自带 `pdftotext`（真 poppler）抽取验证 + 渲染成图目视复核；注意 Git 侧 xpdf 4.06 版 `pdftotext` 不支持 CJK，会给出「0 个中文字符」的假阴性。

## 提权链 quirk（本次两条真实故障的机制）

1. **火绒「系统加固 → 敏感动作防护 → 隐藏执行 PowerShell」会拦掉 `timeout.exe → powershell.exe(5.1)`**：判定依据是「非用户前台控制台拉起的 powershell」，与是否 `-WindowStyle Hidden` 无关；信任区对「敏感动作」无效，只能在规则层关闭或加自动处理规则。表现为外层 `exit code: 1 (no output)`，**但被拉起的脚本可能已经跑完并写盘**（本次日志 23:43:19 完整生成）。⇒ 报 exit 1 时先查产物/日志，不要直接假定失败。
2. **`no_proxy` / `NO_PROXY` 大小写重复会让 Windows PowerShell 5.1 的 `Start-Process` 全废**：`ProcessStartInfo.EnvironmentVariables` 是大小写不敏感的 `StringDictionary`，插入第二个同名异 case 键抛 `Item has already been added. Key in dictionary: 'NO_PROXY'`，整个 `Start-Process` 不执行；pwsh 7 换成大小写敏感 `Dictionary`，同环境正常（实测 `pwsh7 OK`）。与杀软无关，关掉火绒也照样报错。
3. **`timeout → powershell(5.1) → Start-Process winget` 是三层多余包装**：`winget` 是原生 exe（`C:\Users\27063\AppData\Local\Microsoft\WindowsApps\winget.exe`），直接 `winget install ...` 即可。

### 操作纪律（下次照做）

- 提权用 **pwsh 7 + 单个 .ps1 + 日志重定向**，不要 `timeout.exe` 包 `powershell.exe`(5.1)。
- 从 Git Bash 拉起 Windows 程序时优先直接调 exe，避免任何 shell 做中间层。
- **不要**再 `Set-AppxDefaultVolume -Volume 'D:'`；即使要用 D 盘，junction 与条件 ACE 结构本身不构成故障源，但要重新走一遍上面三条验证。
- 诊断脚本只读、结果写日志文件（路径如 `D:\Toolbox\logs\`），不要只依赖 stdout——杀软拦截会吞 stdout。
- `cipher /c /s <大目录>` 会挂住，用非递归 + 针对性 `Get-Item` 代替。

## 证据位置

- 诊断全文（管理员 high IL、reparsepoint、ACL/SDDL、枚举 66 包、文件级加密）：`D:\Toolbox\logs\windowsapps-diag.log`
- 只读诊断脚本：`D:\80-系统\Toolbox\tmp\diag-windowsapps.ps1`
- 环境缺口定稿清单（双机对照）：`C:\Users\27063\.dsh\.learn\run\env-audit\GAP-LIST.md`
- PDF 渲染核验产物：`C:\Users\27063\.dsh\.learn\run\env-audit\verify\page-1.png`

## 遗留

- `D:\Toolbox\bin` 的新 PATH 需重启 dsh 或重开终端才对已运行进程生效。
- 相关既有文档（junction 断链类问题，机制不同，勿混淆）：`37e02e35-130b-4cd7-8fd2-9aec17f1f11e`、`40e85439-8d36-4514-a3e1-58044e241b25`。
