---
id: "65064d3e-b830-4fdf-ac28-0ddc5c9c3c63"
title: "Windows 26300 让 Linux 经直连网线共享上网：NetNat 失效根因、提权限制与 ICS 退路（2026-11-29 实测）"
description: "需求：Linux（X1C7）断开 WiFi、改由 192.168.243.0/24 直连网线经 Windows 出网。实测确认需 Windows 侧 IP forwarding + NAT；本机 build 26300 家庭版 NetNat WMI provider（NetNat.mof）缺失导致 New-NetNat 永远「无效类」，且会话内 UAC 提权不可用。含方案 A/B/C 代价对比、网速分段结论、退路与未验证项。"
status: "active"
created_at: "2026-11-29T14:30:33.217Z"
updated_at: "2026-11-29T14:30:33.217Z"
content_hash: "655831e1949a8db57ee54e5e0ecd1281d2a1fff9d1b48c5cac17ded18cfe0c16"
source_paths:
  - ".dsh/.learn/run/nat-fix.ps1"
  - ".dsh/.learn/run/nat-fix.cmd"
  - ".dsh/.learn/run/nat-setup.log"
session_ids:
  - "6d063352-4169-4073-80c5-bf955c6d46cd"
memory_body_ids:
  []
---

# Windows 26300 让 Linux 经直连网线共享上网（2026-11-29 实测）

## 需求

用户问：Linux 机（X1C7）能否通过那条网线联网，而不是自己开 WiFi。选择方案 A（WinNAT，保留 192.168.243.x 整段）。

## 实测拓扑（决定方案的关键事实）

Windows 天阙九泉：
- `以太网` = Realtek 2.5GbE，ifIndex 10，192.168.243.1/24，**无默认网关**，只承载到 Linux 的直连链路。
- `以太网 2` = Remote NDIS（手机 USB 共享），ifIndex 23，192.168.0.100，GW 192.168.0.1，metric 90 —— 唯一可出互联网的路径。
- `WLAN` 已断开（169.254.x）。Tailscale 100.84.67.49。
- 所有接口 `Forwarding` 初始全为 `Disabled`；`SharedAccess` Running/Manual；`winnat` Stopped/Manual。

Linux TianQue：
- `enx00e04c074608`（USB 网卡）192.168.243.2/24，只有 243.0/24 的 link route，**没有 default**。
- `wlp0s20f3` 192.168.0.106/24，default via 192.168.0.1 metric 600，热点 `Tian Que Workspaces`（connection id `54234ca5-…` 为 usb-link，`8f9caadb-…` 为 WiFi）。
- 关键：两台机器**已共用同一出口 192.168.0.0/24**，Windows 走 USB RNDIS、Linux 走 WiFi。所以"改走网线"不是换出口，而是省掉一条无线链路并让 1 Gbps 有线顺带承载上网流量。

## 网速结论（分段算，避免误期待）

- 手机上行（20–100 Mbps 浮动）是真正的吞吐上限，两条路共用 ⇒ **出网不会更快**。
- RNDIS 名义 150 Mbps；Windows↔Linux 网线 1 Gbps 全双工（2.5GbE 对 USB 千兆，实协商 1G）。
- NAT 转发在 Windows 内核 WFP 层，1 Gbps 以内不是瓶颈。**机间流量（ssh / rsync / sync_dsh.py）是真提升**，抖动更小。

## 方案 A：WinNAT（选定）

Windows（管理员）：
```powershell
Start-Service winnat
Set-NetIPInterface -InterfaceIndex 10 -Forwarding Enabled -AddressFamily IPv4
New-NetNat -Name "LinuxShare" -InternalIPInterfaceAddressPrefix 192.168.243.0/24
```
Linux：
```bash
sudo nmcli con mod usb-link ipv4.gateway 192.168.243.1 ipv4.dns "223.5.5.5 1.1.1.1" \
     ipv4.ignore-auto-dns yes ipv4.route-metric 50
sudo nmcli con up usb-link
```
优点：243 网段与 `ssh tianque-lan` 别名全部不用改。改的是 Linux 侧 default，不影响 243 的 link route，ssh 会话应保得住。

## 卡点（本机硬事实，非配置错误）

- `New-NetNat` / `Get-NetNat` 一律返回 **「无效类」**。
- 证据链：`Get-CimClass MSFT_NetNat` → 「找不到」；`C:\Windows\System32\wbem\NetNat.mof` → 不存在；NetNat 的 **PowerShell 模块存在**（`New-NetNat` 命令可解析）。⇒ build 26300 家庭版把 ICS/NetNat 改成**按需功能（FoD）**，命令只是外壳，WMI provider 未安装。
- 已成功生效的两项（通过一次提权脚本）：`winnat` → Running/Automatic；ifIndex 10 `Forwarding` → Enabled。NAT 实例仍建不出来。
- 副作用记录：`Get-NetNat` 在 provider 缺失时抛的是「无效类」，容易被误判成权限或参数问题。
- 无 Hyper-V vSwitch 干扰；`winnat` 与 WSL2 / Docker Desktop 的 NAT 共用同一服务，启用前需确认不冲突（本机 docker0 在 Linux 侧，Windows 侧无 Hyper-V）。

## 提权通道限制（重要，会反复遇到）

- 从 DSH 会话内 `Start-Process -Verb RunAs` 三次连续失败：「操作已被用户取消」——即使已弹出 UAC 也不可靠。
- `C:\Windows\System32\sudo.exe` 存在（sudo 1.0.1），但 **Windows sudo 默认禁用**（需在 设置 → Developer Settings 开启）。
- `EnableLUA=1`、`ConsentPromptBehaviorAdmin=5`、`PromptOnSecureDesktop=1`；当前进程 Medium 完整性，`BUILTIN\Administrators` 为 deny-only。SessionId=1、Interactive=True（在交互桌面会话里，但仍不能免 UAC）。
- 结论：需要管理员权限的机器级改动，**交给用户手动双击 .cmd 比自己反复弹 UAC 更省时**。本次落地文件：`C:\Users\27063\.dsh\.learn\run\nat-fix.cmd`（内部调 `nat-fix.ps1`，日志 `nat-fix.log`），流程 = 装 ICS FoD → 重试 `New-NetNat` → 打印 `Get-NetNat`。

## 方案 B：ICS（退路，会改地址）

`网络连接 → 以太网 2（RNDIS）属性 → 共享 → 允许其他网络用户…→ 选 以太网`。
- 代价：ICS 把 `以太网` 强制改为 **192.168.137.1/24** 并起 DHCP；Linux 需改 192.168.137.2 或 DHCP，`tianque-lan`（192.168.243.2）失效，写死 243 的脚本 / saved session / rsync 全要跟着改。
- 优点：官方路径、自带 DNS 代理、不碰防火墙。
- 触发条件：若 `Add-WindowsCapability` 在 Insider build 上拉不到 FoD（日志 `install err:`），A 就此为止，整段一起改，不留半套。

## 方案 C：NDIS 桥接（不推荐）

把 RNDIS 与 2.5GbE 桥接让 Linux 直接从手机 DHCP 拿 192.168.0.x。USB RNDIS 桥接经常直接失败，失败会把 Windows 自身网络搞瘫，回滚要进设备管理器。

## 尚未验证的两项（实施时必须补）

1. Windows 防火墙是否拦 forwarding —— 若 Linux 能 ping 通 192.168.243.1 但出不去，先查这里。
2. MTU 黑洞（能 ping 通 IP 但 https 卡住）。
3. 切换后的三条验证：`ping 1.1.1.1`、`curl -I https://www.baidu.com`、`ssh tianque-lan true`；失败则 `Remove-NetNat` + `nmcli con mod` 复原。

## 与既有文档的关系

硬件与直连链路成因（1 Gbps 封顶、aTrust/TAP/Radmin 残留判决）见 `8f9e6c44-985a-4a0b-841c-d275aeb7da0e`；本文只补"共享上网"这一层。
