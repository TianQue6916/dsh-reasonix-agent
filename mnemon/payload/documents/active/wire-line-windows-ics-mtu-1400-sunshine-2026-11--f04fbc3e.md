---
id: "f04fbc3e-8d94-44ea-b0f0-cd688b5df6ba"
title: "Wire-line 出网落地：Windows ICS 生效 + MTU 1400 黑洞修复 + Sunshine 串流走线判决（2026-11-29 实测）"
description: "续 65064d3e 的实测收尾：ICS(SharedAccess/winnat) 实际生效并把 Linux 出网切到 enx 网线；诊断并修复 1400 的 MTU 黑洞；用端口监听/连接表判定 Moonlight 客户端在手机侧，243/24 对它不可路由，portproxy 无法转发 UDP 串流。"
status: "active"
created_at: "2026-11-29T15:37:58.272Z"
updated_at: "2026-11-29T15:37:58.272Z"
content_hash: "f79c27810fbdbdee65e57a83e582703aef80dbf59c09304a267254e179255a00"
source_paths:
  []
session_ids:
  - "2c21abb4-1a90-4fe9-a936-5aeb1f38968f"
memory_body_ids:
  []
---

# Wire-line 出网落地与 Sunshine 串流路径判决（2026-11-29）

前置：[65064d3e](documents/active/windows-26300-linux-netnat-ics-2026-11-29-65064d3e.md) 已判定 NetNat 在该 build 上此路不通、ICS 是退路。本文是**退路实际跑通**的记录与两个后续结论。

## 1. Linux 侧配置（nmcli，无需 sudo 到 root，走 polkit 会话）

连接名 `usb-link`（对端 USB 网卡 `enx00e04c074608` → Windows `192.168.243.1`）：

- `ipv4.gateway 192.168.243.1`
- `ipv4.dns 192.168.243.1`、`ipv4.ignore-auto-dns yes`
- `ipv4.route-metric 50`（低于 WiFi 的 600 ⇒ 默认路由优先走网线）
- `ipv4.never-default no`
- `802-3-ethernet.mtu 1400`（见 §2）

验收（WiFi 断开状态下）：`default via 192.168.243.1 dev enx… metric 50`；`ip route get 1.1.1.1` 显示 `src 192.168.243.2 … mtu 1400`；`ping 1.1.1.1` 3/3；`baidu=200`、`archive.ubuntu.com=200`。

注意：`nmcli` 改连接不需要 root，但 `sudo` 在无 TTY 的会话里一律失败（`interactive authentication is required`）；polkit 有活动 seat（seat0 / wayland / Active=yes）时普通用户即可改 NetworkManager 连接。**改用 nmcli 而不是直接 `ip route add`，是为了持久化到连接配置里，重启自恢复。**

## 2. 关键坑：MTU 黑洞（“能 ping 通但 HTTPS 全超时”）

症状：`ping 1.1.1.1` 通，`curl` 直连 IP 返回 404（说明 TCP 建起来了），但带较长报文的 TLS/HTTP 请求超时；`curl baidu` 时好时坏。

定层手法：`ping -M do -s <n>` 二分递推。实测 1472 / 1420 全丢（`+2 errors`），1400 通 ⇒ 链路真实 MTU 约 1400（对端上行是 USB 网卡 + 上游链路，不是干净 1500）。

结论：`ip link mtu 1400` 只治当前，必须写进 nmcli 配置（§1）。这是此类“直连共享上网”的固定排查项，先查 MTU 再怀疑 NAT/DNS。

## 3. Windows 侧：ICS 持久化

ICS 走 `SharedAccess` + `winnat` 两个服务（不是 NetNat）：

- 两者 `StartupType = Automatic`，当前 `SharedAccess=Running`、`ipnat=Running`
- `ScopeAddress = 192.168.243.1`（`ScopeAddressOffset 0`、`StandaloneDhcpAddress` 空）
- 监听归属：`192.168.243.1:67`（DHCP）与 `0.0.0.0:53`（DNS 代理）都是 pid 6160（svchost）⇒ ICS 的 DNS/DHCP 代理在正常工作，Linux 把 `192.168.243.1` 当 DNS 是有效配置。
- 设 Automatic 需要管理员；本机**会话内 UAC 提权不可用于无人值守**，无法自动完成，需要用户在有窗口的终端里执行一次。

## 4. Sunshine / Moonlight 串流为什么一断 WiFi 就掉

实测（Linux 侧，`ssh tianque`）：

- Sunshine 为**用户级** systemd 单元 `app-dev.lizardbyte.app.Sunshine.service`，17:34 起持续运行，`NRestarts=0`，没有崩溃。
- 监听全在 `0.0.0.0`：TCP 47984/47989/47990/48010，UDP 47998/48000 ⇒ 绑定所有网卡，`192.168.243.2` 天然可用；`ufw` 不活动；Windows 侧到四个 TCP 端口测试全 True。
- 日志 `Streaming bitrate is 102988000`（约 103 Mbps）证明当晚确实在串流，且走的是 WiFi 地址 `192.168.0.106`。
- Windows 侧**没有客户端**：Appx / 程序目录 / `HKCU\Software\Moonlight` / 进程四路都查过为空；Windows 只有 Sunshine 服务端（`sunshine_name = Windows`）。连接表里只有到 `192.168.243.2:4798x/48010` 的 TimeWait 残留。

⇒ 真因是**拓扑**：客户端（Moonlight）在手机/平板上，位于 `192.168.0.0/24`，该网段没有任何路由能到 `192.168.243.0/24` 的点对点链路。服务端配置一行都不用改。

可选路径与代价：
- **C（推荐）**：Windows 装 Moonlight，连 `192.168.243.2`，全程 1 Gbps 全双工，103 Mbps 只占约 10%；代价是重新配对一次 PIN。
- **A**：维持现状，串流走 WiFi，出网走网线。
- **B（不推荐）**：Windows 做中继给手机。TCP 四端口可用 `netsh interface portproxy`，但**视频流是 UDP 47998/48000，portproxy 不支持 UDP**，得额外用 `socat`；用户态转发 100 Mbps UDP 易丢帧且要长期维护。

## 5. 未验证 / 遗留

- Windows 侧 ICS 自动恢复只验证了“服务与配置状态”，未做重启实测。
- 手机侧能否通过 Windows 中继串流（方案 B）未实测，判断仅基于 portproxy 不支持 UDP 这一事实。
- `wlp0s20f3` 断开再恢复的自动化脚本（延时 2s 断 WiFi 做验证）未固化成工具。
