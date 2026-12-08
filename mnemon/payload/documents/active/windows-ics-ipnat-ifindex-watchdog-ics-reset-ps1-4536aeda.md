---
id: "4536aeda-2519-4392-9b62-92f517ac2560"
title: "网线断网根因：Windows ICS 的 ipnat 驱动停止（ifIndex 漂移 + watchdog 误判）与 ics-reset.ps1 恢复流程"
description: "2026-11-30 实测：网线优先方案突然失效，根因是 Windows 侧 ICS 的 ipnat 驱动 Stopped（不是开机自启坏了）；记录 ifIndex 由 10 漂到 9 导致 Set-NetIPInterface 误设到 Radmin VPN、以 ping 网关判断链路可用造成 watchdog 误判、以及 Stop/Start SharedAccess + HNetCfg.HNetShare 重新共享的修复步骤与验证证据。"
status: "active"
created_at: "2026-11-30T09:29:58.605Z"
updated_at: "2026-11-30T09:29:58.605Z"
content_hash: "ace6af4d4a54d1b7063367e0d4a916fc748c43f953a4323e5a8b1846790c05f6"
source_paths:
  - ".dsh/.learn/run/ics-reset.ps1"
session_ids:
  - "42087604-d3fd-4e85-9f69-d762d23a6814"
memory_body_ids:
  []
---

# ICS `ipnat` 停止：网线「通但出不了网」的根因与修复（2026-11-30 实测）

前置文档：[af3c584c](documents/active/linux-wifi-dns-dispatcher-2026-11-30-portproxy-u-af3c584c.md)（最终拓扑判决：Sunshine 走 WiFi、其余走网线、DNS 优先级）、[f04fbc3e](documents/active/wire-line-windows-ics-mtu-1400-sunshine-2026-11--f04fbc3e.md)（ICS 生效 + MTU 1400）、[65064d3e](documents/active/windows-26300-linux-netnat-ics-2026-11-29-65064d3e.md)（NetNat 在 build 26300 不可用的背景）。

## 症状

Linux 侧默认路由已指向 `192.168.243.1`（enx 网线），但：

| 检查 | 结果 |
|---|---|
| `ping 192.168.243.1` | 通，0.3 ms，carrier=1 |
| `ping 1.1.1.1` | 100% 丢包 |
| `dig @192.168.243.1` | timeout |
| `curl https://www.baidu.com`（经 enx） | `000`，6–8 s 超时 |
| Windows 侧 `Get-Service SharedAccess` | Running（所以「自启坏了」是误判） |
| Windows 侧 `Get-Service ipnat` | **Stopped** ← 根因 |

即：到 Windows 的链路完全正常，**从 Windows 出去的 NAT 转发断了**。

## 两个衍生坑（比根因本身更容易复发）

1. **ifIndex 漂移**：2.5GbE 网卡 ifIndex 从 10 变成 9（Radmin VPN 占了 10）。
   `Set-NetIPInterface -InterfaceIndex 10 -Forwarding Enabled` 于是设到了 Radmin VPN 上，看着成功其实无效。
   ⇒ 一律用 `Get-NetIPInterface` / `InterfaceAlias`（如 `以太网`）定位，**不要硬编码 ifIndex**；设完用 `Get-NetIPInterface -InterfaceIndex 9` 回读确认 `Forwarding=Enabled`。
2. **watchdog 健康判据不足**：兜底脚本只用 `carrier=1 && ping 243.1` 判断「网线可用」，链路通但 NAT 坏时它认为一切正常、不切换，用户就直接断网。
   ⇒ 判据必须是端到端：`ip route get 1.1.1.1` 的 dev/metric 正确 **且** 一次真实 `curl`（或 `ping 1.1.1.1`）成功，才认定网线可出网；失败即切 wlp 并把 DNS 指回 `192.168.0.1`。

## 修复步骤（管理员 PowerShell）

1. `Stop-Service SharedAccess` → `Start-Service SharedAccess`
2. 用 `HNetCfg.HNetShare` COM 对所有连接 `DisableSharing()` 清掉旧共享，再重做：
   - `以太网 2`（RNDIS，公网侧）→ public
   - `以太网`（2.5GbE，私有侧）→ private
3. 回读 `Get-Service ipnat` = **Running**，`Get-Service SharedAccess` = Running，`Get-NetIPInterface -InterfaceIndex <eth>` = Enabled

已固化为脚本：[ics-reset.ps1](.dsh/.learn/run/ics-reset.ps1)（Stop→Start + 重做共享，约 30 s 恢复）。**Windows 重启后 ipnat 有概率再次 Stopped**，届时右键管理员运行它即可，不必重启系统。

## 验证（修复后）

```
ip route get 1.1.1.1        → via 192.168.243.1 dev enx00e04c074608 metric 50
ping 1.1.1.1                → 2/2，145 ms
curl https://www.baidu.com  → 200，0.26 s
resolvectl query www.baidu.com → link: enx00e04c074608（DNS 也走网线）
```

## DNS 的连带结论（省掉一个转发器）

`ipnat` 恢复后，ICS 自带 DNS proxy（`192.168.243.1:53`）**自动跟着恢复**，`dig @192.168.243.1` 直接返回 `124.237.178.35/212`。
因此之前那套「Windows 上跑 5353 UDP 转发器 + Linux `resolvectl dns enx 243.1:5353`」**不再需要**：中转进程已停掉删除，Linux 侧 DNS 钉 `192.168.243.1`，由 watchdog 在断线时改回 `192.168.0.1`。
注意：此前（ipnat 挂掉期间）出现 UDP/53 不通但 TCP 正常，曾被误判为「ICS 只转 TCP 不转 UDP」——**那是 ipnat 停止的伴生现象，不是 ICS 的协议限制**。

## 最终状态

- 默认路由：`via 192.168.243.1 dev enx… metric 50`（主）/ `via 192.168.0.1 dev wlp0s20f3 metric 600`（备）
- DNS：`192.168.243.1`，走 enx
- Sunshine 仍走 WiFi：`https://192.168.0.106:47990` → 401
- Linux 兜底：`/usr/local/sbin/wire-failover.sh` + `wire-failover.timer`，每 3 s 一次（`enabled`+`active`）
