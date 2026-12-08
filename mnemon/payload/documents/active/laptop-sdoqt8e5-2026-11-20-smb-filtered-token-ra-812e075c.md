---
id: "812e075c-8682-4cea-bd20-a235b5ea1776"
title: "弟弟机 LAPTOP-SDOQT8E5 远程执行面排查定案（2026-11-20）：SMB filtered token、Radmin v3 独立认证、一键 HTTP 落地通道"
description: "对工作组机器 26.222.168.225 的一次全端口 + 多通道实测：SSH/RDP/WinRM/SCM/SMB 写全部封死（OpenSCManager=5 filtered token、C$/ADMIN$ error 67），唯一活口是 Radmin 4899 且走 Radmin Authentication v3 独立账号；附一键 HTTP+PowerShell 落地壁纸的可复用做法与后续 sshd 加固建议。承接 b7c08f4b 的通道史。"
status: "active"
created_at: "2026-11-19T17:34:44.933Z"
updated_at: "2026-11-19T17:34:44.933Z"
content_hash: "2472f11aae91fec957a9a47148cc7b8116b652795c2add0456c1eb2e11ac4fa3"
source_paths:
  - ".dsh/.learn/run/fill-1920x1080.jpg"
  - ".dsh/.learn/run/wallpaper-1920x1080.jpg"
  - ".dsh/.learn/run/Radmin_Viewer.msi"
session_ids:
  - "9ec38377-1d78-42f3-9861-f1494ee5f6db"
memory_body_ids:
  []
---

# 弟弟机远程执行面排查（2026-11-20）

场景：在 Windows 主力机（27063，Radmin VPN 侧 26.248.141.36）上改弟弟笔记本的桌面壁纸，要求"不碰弟弟机"。
前置通道史见 `b7c08f4b-9084-4143-90cd-23b70dc33166`（同一台机器 LAPTOP-SDOQT8E5，曾用 192.168.1.8/.10 与 Radmin 26.222.168.225）。

## 结论：远程执行面为零，"不能用"是 Windows 安全边界而不是工具不足

| 路径 | 实测结果 | 卡点 |
|---|---|---|
| SSH 22（Radmin 侧 / LAN 侧） | `Connection timed out` | 防火墙 **drop**（非服务拒绝），端口不存在 |
| RDP 3389 | TimeoutError | 同上 |
| WinRM / 5040 / 7680(Delivery Optimization) / 11200 / 16422 | 无 HTTP 响应 | 不是 HTTP；早期看到的 `HTTP/1.1 500` 是本机代理（127.0.0.1:31181）伪造的假响应，`curl --noproxy '*'` 后全空 |
| SMB 445 认证 | ✅ `New-SmbMapping \\26.222.168.225\IPC$` Status OK | 认证本身没问题 |
| SMB 管理共享 | `C$` / `ADMIN$` / `Users` / `Public` 全部 `System error 67` | 默认管理共享被关 |
| SCM（`sc \\host query`） | `OpenSCManager FAILED 5: Access is denied` | **filtered token**（关键判据） |
| 内置 `Administrator`（三种写法 `Administrator` / `.\Administrator` / `host\Administrator`） | 全部 `System error 67` | 账号被禁用或密码不同 |
| RPC 135 / `net view` | `System error 1702` | 随 135 一起被封 |
| **Radmin 4899** | **活**：TCP 起到认证层 | `Radmin Authentication v3: Incorrect password` |

1-65535 全端口扫描（80s）后对外可见服务：`25, 110, 135, 139, 143, 445, 4899, 5040, 7680, 11200, 16422, 49664-49693`。其中 25/110/143 静默无 banner；49664-49693 是随 135 一起被过滤的动态 RPC 端口。**没有** SSH、RDP、VNC、向日葵/ToDesk/AnyDesk/Parsec。

三个原因叠加：工作组机器（无域）+ TQJQ6 非内置管理员 + 默认管理共享关闭。工作组机器上即便目标是管理员，经 SMB 连过去拿到的是剥离了管理员权限的 filtered token，所以 `OpenSCManager` 返回 5；标准解法是在**目标机本地**改 `LocalAccountTokenFilterPolicy=1` 再重启，`PsExec`/`SMBExec` 那条路也要求 `ADMIN$` 可写，此处不成立。

## 关键新发现：Radmin 有独立认证体系

用 `msiexec /a` 解包（`Radmin_Viewer.msi` → `radmin_x` 目录，**未**往本机系统安装；直接 `/i` 安装返回 1603，winget 搜不到包，官网下载页 `download/radmin-viewer/` 是 404，真地址在 `download/` 页面的 `https://download.radmin.com/download/files/Radmin_Viewer_3.5.2.1_EN.msi`），再 `/connect:26.222.168.225:4899 /telnet` 跑起来，日志：

```
Connecting to 26.222.168.225
Server version is 3
Radmin Authentication v3: Using entered username/password
Incorrect password
```

登录框标题是 `Radmin security: 26.222.168.225`，要的是 **Radmin 自己那套账号密码**，与 Windows 账号无关。所以"Radmin 能不能用"要拆成两件：Radmin VPN（虚拟网卡，26.x 网段，一直在用）与 Radmin Remote Control（4899，通到认证层但缺 Radmin 口令）。装 Viewer 需要在**本机**（win32 桌面 UIA 通道，`uia:hwnd:` 元素）操作，不是浏览器端能解决的。

## 可复用的落地通道（一行命令）

目标机上执行，走 Radmin VPN：

```powershell
iex(irm http://26.248.141.36:8000/set.ps1)
```

LAN 备选 `http://192.168.0.105:8000/set.ps1`。`set.ps1` 做四件事：下载 jpg → 写 `HKCU\Control Panel\Desktop` → `SystemParametersInfo` 立即刷新（无需注销）→ 打印落盘路径。本机静态 HTTP 服务跑 8000，`/wall.jpg` 实测 200 / 226876B。

产物（本机）：`.dsh/.learn/run/fill-1920x1080.jpg`（铺满裁切）、`.dsh/.learn/run/wallpaper-1920x1080.jpg`（完整人像 + 模糊底）。

## 给下一次的判据与建议

- 判断"能不能远程执行"先看 `OpenSCManager`：返回 5 就是 filtered token 死路，不用再试 SCM/SMBExec。
- 判断 SMB 可用性先摸管理共享：共享列表只有 `IPC$` 且 `C$` 报 67，等于没有远程写文件面。
- 想长期遥控这台机器：在弟弟机上一次性开 `LocalAccountTokenFilterPolicy=1` 并起 sshd，之后所有操作收敛到一条 `ssh`，不必每次重走端口普查。
- curl/HTTP 排查前先 `curl --noproxy '*'`，否则本机代理会伪造 500/空响应误导结论。
