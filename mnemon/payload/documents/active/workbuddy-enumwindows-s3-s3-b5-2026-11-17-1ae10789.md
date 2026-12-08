---
id: "1ae10789-47de-4644-8cef-61db3f16b4a8"
title: "WorkBuddy 窗口层判据升级（EnumWindows）与 S3 修复模式、S3/B5 顺序约束（2026-11-17）"
description: "2026-11-17 续诊断：MainWindowHandle 判据对分层透明窗口可能假阴性，改用 EnumWindows 全量枚举后确认顶层窗口根本没创建；schtasks -LogonType Interactive 能进 SessionId=2 但拿不到窗口、0x80070534 与 267009 的正确读法；以及 S3 审计的两类真实模式（math 围栏末尾中文标点 / 未转义 $-货币符）与 S3 必须排在 B5 apply 之后的顺序约束。"
status: "active"
created_at: "2026-11-16T17:49:03.667Z"
updated_at: "2026-11-16T17:49:03.667Z"
content_hash: "84131cf1c041472bcbaee149f131a6eba88af9b85399fa77a2003430bc5abc73"
source_paths:
  - "_wb/lald/winprobe.ps1"
  - "_wb/lald/s3_fix_list.md"
  - "_wb/lald/s3_audit_full.txt"
  - "_wb/lald/dispatch_b5.sh"
  - "_wb/lald/fix_wb2.ps1"
  - "_wb/lald/apply_b4.py"
session_ids:
  - "f276c566-7bb7-4596-8e8b-90d0225fbdd6"
memory_body_ids:
  []
---

# WorkBuddy 窗口层判据升级与 S3 修复模式（2026-11-17 续）

**相关文档**
- `81179c3b-43b8-47c2-ae79-07c2c6218f6d` —— WorkBuddy 派发的五层信号衰减与「窗口消失」诊断。本文**取代**其中「两条已验证无效的恢复路径」一节：原文只覆盖 `Start-Process` 与 `schtasks /it` + 过期 `/st`，本次补齐第三条并把根因从判据假阴性推进到「窗口未创建」。
- `f5dd5f7f-4b08-46c5-bd08-587b01272387` —— GUI 队列派发的 6 路并发操作程序本身仍然有效，仅其 `FocusWB` 判据需要按本文 §3 改写。

## 1. 锁屏判据（先分辨这一层，再谈窗口）

`quser` 在目标机上不可用（非交互 PATH 缺失）。可靠替代：查 `SessionId=2` 上是否有 `LogonUI.exe` **与** `explorer.exe` 并存；`LogonUI` 在跑即屏幕锁定。锁屏时 GUI 自动化必然失效——进程能被塞进交互 session，但没有可注入的前台窗口，这是安全设计，无远程绕法。

## 2. `schtasks -LogonType Interactive`（第三条路径）实测

- 注册：`Register-ScheduledTask -LogonType Interactive`，`/st` 取将来时间。
- **`0x80070534` 的正确归因**：ssh 会话里 `USERDOMAIN=WORKGROUP`、`USERNAME=tqjq6`，`New-ScheduledTaskPrincipal` 拼出 `WORKGROUP\tqjq6`，该名无 SID 映射。改用 `COMPUTERNAME\user`（如 `LAPTOP-XXXX\tqjq6`）即注册成功。**不要**因这个错误就断言 `/it` 机制不可用。
- **`LastTaskResult=267009` = `0x00041301` = `SCHED_S_TASK_RUNNING`**，表示任务**正在运行**，不是失败。把它当错误会让后续所有判断跑偏。
- 结果：任务确实把进程起在了 `SessionId=2`，`Responding=True`，但 `MainWindowHandle` 持续为 0，等待（含冷启动 25s / 30s）不变。

结论：`/it` 是通的，它解决的是「进程进交互 session」；它不解决「Electron 是否 `show()` 出窗口」。

## 3. 判据升级：`MainWindowHandle` 可能是假阴性，必须用 `EnumWindows` 全量枚举

`Get-Process.MainWindowHandle` 依赖 `EnumWindows` 筛选「可见且属于主窗口」，对带 `--enable-features=EnableTransparentHwndEnlargement` 的分层透明窗口可能恒为 0。因此不能用它证明「窗口不存在」。

`winprobe.ps1` 的做法：
1. `EnumWindows` 遍历**所有**顶层窗口；
2. `GetWindowThreadProcessId` 反查是否属于目标 pid 集合；
3. 同时打印 `IsWindowVisible` 与 `IsIconic`，**隐藏窗口也计入**。

实测（用户手动双击、进程起齐后）：`--- top-level windows (EnumWindows) --- (none)`。
⇒ 不是判据假阴性，是**顶层窗口根本没被创建**。

对既有脚本的影响：`wbui.ps1` 的 `FocusWB` 用 `Get-Process WorkBuddy | ? MainWindowHandle -ne 0`，在 5.11.3 上不可靠，需改为 `EnumWindows` 按 `Chrome_WidgetWin_1` 类名找顶层可见窗口。同理 `dispatch_b5.sh` 的前置 `ABORT` 检查也应换判据。

## 4. Electron 进程构成可作为「有无窗口」的旁证

典型构成：`MAIN` + `renderer` + `gpu-process` + `utility` + `crashpad-handler`。存在 `renderer` 说明 `BrowserWindow` 逻辑运行过，却没有顶层窗口 ⇒ 窗口被 `hide()` 或从未 `show()`，符合「启动即缩托盘、需点托盘图标」。
另外实测三个 `MAIN` 并存 ⇒ **该版本没有单实例互斥**：多次双击会各起一套，且都不带窗口。想拿到干净状态必须先杀光全部进程再从零启动（否则只会激活那个无窗口的旧实例）。

## 5. S3 审计：两类真实模式（`audit_dollar.py` → `s3_audit_full.txt` / `s3_fix_list.md`）

交接文档只给了「20 处」这个数字，落到行号后只有两种模式：

1. **11 处同一 bug**：`TBB_part012_p551-600.bilingual.md` L132–L855，每个 ` ```math ` 围栏末尾带中文 `。` 或 `，`。公式本身正确，是标点跑进了围栏。**不要用 `\text{}` 兜**——中文句号在数学排版里没有字形，应移到围栏外。
2. **5 处未转义 `$` 货币符**：`$400 的服务器`、`$1M Millennium Prize`、`$10 voucher` 等，`$` 被当成 math 定界符。修法是 `\$`。

脚注块实为 **10 行**不该动，交接文档写的 8 行有误；多出的两处是 `prob_chunk08` L1756/L1758 与 `prob_chunk09` L2036。判定依据是「该行 `$` 数为奇数但位于 `<span style="color:#7f8c8d;">脚注：…` 块内，属于原文 OCR 损坏说明」，不是真违规。

## 6. S3 必须排在 B5 apply 之后（顺序约束，易踩）

`Introduction-to-Algorithms/02-lecture-notes/lec08-binary-heaps.bilingual.md` L127（`$\、parent(2)=\lfloor 1/2\rfloor=0$`）**同时**是 S3 修复点与 `B5_LEC08` 的原文块。先修 S3 会让 `p_b5/` 里已内嵌的 prompt 原文与磁盘不一致，`apply` 的「原块命中恰 1 次」校验直接失败。

⇒ 流水线顺序：B5 全部 apply 完成 → 再跑 S3。把 S3 当作「S0 之后的下一步」是错的。

## 7. 未决

- 窗口建不出来的根因未定（托盘未点 / 该版本行为 / 机器环境，三者之一）。下一步只能靠用户手动到托盘点击后重跑 `winprobe.ps1` 区分。
- 备选路线：同目录 `resources\app.asar.unpacked\cli\bin\codebuddy` 是命令行入口。GUI 通道已连续失败三次（B5 16 派 1 出、锁屏、窗口建不出），纯文本翻译本身不需要 GUI，值得评估用 CLI 直接跑以彻底绕开窗口层。
- WorkBuddy 实为腾讯 CodeBuddy 桌面版（Electron 37.10.3 / node 22.21.1 / appVersion 5.11.3），排障时可直接用 CodeBuddy 的关键词检索，不必被产品名束缚。
