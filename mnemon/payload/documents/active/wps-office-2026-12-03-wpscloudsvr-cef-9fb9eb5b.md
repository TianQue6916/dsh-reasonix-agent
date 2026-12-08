---
id: "9fb9eb5b-c3cc-433f-b528-7900059d6ea9"
title: "WPS Office 进程与内存治理（2026-12-03）：wpscloudsvr 守护链实测、CEF 杀不掉的真因、云备份开关全开却已停写"
description: "本机 WPS 12.1.0.29690 内存占用（7 进程 536 MB）治理实测：定位守护链 wpscloudsvr(11460)→kcef 宿主 wps.exe(17652)→CEF 子进程，证明只有无守护者的 aspcenter 能永久杀掉、其余 4 秒重建；计划任务 DACL 拒绝普通用户 DISABLE、GUI 输入桌面不可交互（COMPUTER_USE_INPUT_UNAVAILABLE）、注册表无可用关首页开关三条路全堵；云备份开关全开但产出最后写入 2026-10-07/11-02。含基线快照与 wps-slim.ps1 位置、待用户手点的三处 GUI 开关清单。"
status: "active"
created_at: "2026-12-03T14:05:05.022Z"
updated_at: "2026-12-03T14:05:05.022Z"
content_hash: "8816994792578cfe0bd2b6d594dc33ec3628e5d5e5d7afcf9c23a4dc98c3b3cb"
source_paths:
  - ".dsh/.learn/run/wps-audit/wps-slim.ps1"
  - ".dsh/.learn/run/wps-audit"
session_ids:
  - "d60e023f-ba6f-4967-a634-64225625278f"
memory_body_ids:
  []
---

# WPS Office 进程与内存治理（2026-12-03，12.1.0.29690）

**性质**：本机（Windows 天阙九泉，非管理员会话）实测调查报告。用户目标：压掉 WPS 后台常驻的一堆 CEF 进程内存，**同时保留「自动备份到云文档」功能**（用户原话：「不过我要保留自动备份到云文档功能」）。

**前置文档**：
- `a9f9dacf-b173-4755-8d10-b7541abb5e5b` —— 同机 WPS 从双版本地狱修到单版本 29161 的过程，含 `D:\wps\WPS Office\<ver>\office6\` 目录结构与 `ksomisc.exe` 用法。
- `d489b3aa-a417-4fc6-90ab-5d5193be78b7` —— 计划任务 DACL 权限边界的同源经验（本文的 `Access is denied` 是同一机制），以及 `run-hidden.exe` 宿主方案。
- `261055a9-ab2a-44ee-b2a1-ef23290d6cf5` —— 计划任务 SDDL 审计只能走日志文件的边界记录。

---

## 一、结论先行（核心机制）

**「这堆 WPS 后台进程」不是同一个东西，按能否杀掉分成两类，判别标准是「有没有活着的父进程守它」。**

实测守护链（`Get-CimInstance Win32_Process` 的 ParentProcessId 链 + 命令行签名）：

```
wpscloudsvr.exe (pid 11460, 12:09 开机起未死)
  └─ wps.exe (pid 17652, 12:09，kcef 宿主 / MainWindowTitle 为空)
       ├─ wps.exe ×2   CefRenderEntryPoint → Kingsoft.Office.cefhomepage   ← 首页/活动页 renderer
       ├─ promecefpluginhost  --type=gpu-process
       └─ promecefpluginhost  --type=utility --utility-sub-type=network.mojom.NetworkService
```

- **杀掉会被秒重建**：`cefhomepage` renderer ×2、`promecefpluginhost`（gpu + network）×2 —— 4 秒内以新 pid 复现。
- **杀掉永久消失**：`aspcenter_3.1`（办公助手，pid 25448，59.5 MB）—— 父进程 17648 早已退出，**没有守护者**。
- `11460` 与 `17652` 从当天 12:09 起从未变化，是母体；杀子进程等于触发重建。

⇒ **「保留云备份」⇔「保留 `wpscloudsvr`」⇔「CEF 子树杀而复生」**。这个等式是结构性矛盾，不是操作技巧问题。唯一能同时成立的解法是**让 cefhomepage 首页/活动页不再被需要**（关掉它的触发源），而触发源不在可写明文注册表里。

## 二、实测数据（2026-12-03，约 20 分钟跨度）

| 时点 | 进程数 | 合计 WS |
|---|---|---|
| 起点 | 7 | 536.7 MB |
| 杀一轮后立即 | 6 | 435.8 MB |
| 45 秒后（自愈完成） | 6 | 417.9 MB |
| 约 20 分钟后终态 | 6 | 403.0 MB（pid/启动时间完全一致，未再变动） |

净回收约 133.7 MB；其中 403 MB 里有 153+82+71+41+36 = 383 MB 仍是 CEF 相关。被杀的 renderer 回来的版本更瘦（485.9 → 403），但**会回来**。

## 三、三条路径全部堵死（都有实测反证）

1. **计划任务禁不掉**：`WpsUpdateLogonTask_27063` / `WpsUpdateTask_27063` 的 Principal 是 `UserId=27063, LogonType=Interactive, RunLevel=Limited`（看似本人），但 `Disable-ScheduledTask` 与 `schtasks /Change /TN ... /DISABLE` **两条路都返回 `Access is denied`** —— WPS 安装时给任务文件设了拒绝普通用户修改的 DACL。要动需管理员。两者命令行均为 `ksolaunch.exe /wpsupdate -from=task -source=task`，是**纯更新器、与云同步无关**，所以本来安全可禁。
2. **GUI 输入通道不可交互**：`SetCursorPos` 被系统拒绝（`COMPUTER_USE_INPUT_UNAVAILABLE: Windows rejected cursor positioning`，`click`/`move` 均失败）；`Alt+A`（`%a`）经 SendKeys 投递无效；绕过输入桌面 `PostMessage` 直投 Qt 主窗（hwnd 13372892）也被无视。**只读观测全部可用**（截图、窗口枚举、UIA 树、进程、注册表）。推断：dsh 进程所在 window station / desktop 不是 `WinSta0\Default`。修法方向 = 让 dsh 作为**当前登录用户的交互会话进程**启动。
   - 另注：`ksomisc.exe`（综合修复/配置工具，pid 12804）是 Qt 应用，UIA 只暴露标题栏，必须走 OCR + 坐标 —— 而坐标这条路本轮不可用。
3. **注册表里没有关首页/关推送的明文开关**：`HKCU\Software\Kingsoft\Office\6.0\{Common,wpsoffice,qing,wpscloudsvr}` 全量导出后确认，WPS 把这类开关放在云端下发 + 加密缓存里。可写键里只有噪音计数（见下）。

## 四、云备份现状：开关全开，但产出早已停止（关键发现）

要保留的配置本体（**全程未改一个字**）：

```
HKCU\Software\Kingsoft\wpscloud\backup
  uploadFile=true  fileTransfer=true  shareFile=true
  SpecifyFolderSync=true  DesktopSync=true  UploadSync=true
HKCU\Software\Kingsoft\wpscloud\shellext  → isLoggedIn=1, isSuperMember=0
wpscloudsvr (11460) 存活，119 线程
```

但备份目录的**实际写入时间**说明它在空转：

```
D:\wps\WPS Cloud   73 个文件 263.5 MB   最后写入 2026-11-02 18:18
D:\wps\backup       3 个文件   0.4 MB   最后写入 2026-10-07 12:44
```

⇒ 云备份当前真实提供的只有「登录态 + 托盘图标 + 一条生产 CEF 子进程的守护链」。这是用户在决定「保留云备份」时应知的代价。

**噪音账本**（证明后台一直在开窗口，也是 cefhomepage 存在的理由）：
`HKCU\Software\Kingsoft\Office\6.0\Common\PromeWindowCount = 262`、`WindowCount = 245`、`DcWindowCount = 245`。

## 五、可复用资产

- 清理脚本：`C:\Users\27063\.dsh\.learn\run\wps-audit\wps-slim.ps1`
  - 用法：`pwsh -File <path> -WhatIf` 先看会杀谁，再去掉 `-WhatIf` 执行。
  - 写死三条判据：`MainWindowTitle` 非空就跳过；命令行含 `.docx/.xlsx/.pptx/.pdf` 就跳过；`wpscloudsvr` 永不列入。
  - **治标不治本**：守护链在，被杀子进程会回来（只是更瘦）。
- 回滚基线：`C:\Users\27063\.dsh\.learn\run\wps-audit\` 下 `procs-before-*.csv`、`tasks-before-*.csv`、`svc-before-*.csv`。
- 高危辅助事实：`ksomisc.exe` 完整路径 `D:\wps\WPS Office\12.1.0.29690\office6\ksomisc.exe`；配置工具「高级(A)…」需 GUI 点击，自动化不可达。

## 六、待办（必须用户手点，三处按序）

1. 配置工具高级页：取消所有「广告 / 热点 / 推送 / 资讯 / 稻壳推荐 / 备份中心提示」；**凡含「云服务」「云同步」「备份」字样一律保留不勾**；升级设置改「有更新时提醒我」。
2. WPS `文件 → 选项 → 常规`：关「关闭时最小化到托盘」（决定按 × 后 17652 是否存活）；保留「显示系统托盘图标」「启用云服务」。
3. 托盘云盘图标 → 右键 → 设置：只取消「开机启动」，**不**取消「打开 WPS 时启动」（会断云备份触发时机）。

做完无需重启，复核进程表与 `wpscloudsvr` 存活即可出前后对比。

## 七、教训

- **父进程存活与否是杀进程效果的唯一判据**，不是进程名、不是内存大小。同名的「一堆 wps.exe」命运完全不同。
- Windows 上「进程以你的身份运行」≠「你有权改该对象」：权限挂在对象的 security descriptor / DACL 上。`Get-Acl`、`Get-ScheduledTask` 的 Principal、`icacls` 是观测入口。这与 `d489b3aa-...` 里 9 个任务需管理员脚本是同一根因。
- GUI 自动化失效时不要反复重试坐标：先用 `SetCursorPos`/`PostMessage` 做一次判别性实验，确认是输入桌面问题后立刻转只读通道（注册表 / 文件 / 进程），并如实报告「能看能改文件但点不了按钮」。
