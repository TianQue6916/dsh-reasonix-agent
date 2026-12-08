---
id: "01ca5a77-edcc-4dba-9496-2f8512e011de"
title: "dsh remote 手机断连真因修正：USB selective suspend 挂起 RNDIS 随身 WiFi（附带 Radmin VPN 抢默认路由）（2026-11-18/19）"
description: "对 4df4c513「S0ix 是根因」的修正：keep-awake 全程持有 ES_SYSTEM_REQUIRED 仍未解决，改用「打开电脑 UI 就好」这条现象定层到 USB 选择性暂停挂起中兴 RNDIS 设备；含 powercfg 关闭命令、Radmin metric 1→9999 的独立修复与游戏联机不受影响的判据、三次误判清单及下一层待查项。"
status: "active"
created_at: "2026-11-18T16:23:03.977Z"
updated_at: "2026-11-18T16:23:03.977Z"
content_hash: "f18d90628612167152a529180337f29dbf6d3f10912b355d499d2b17539d503e"
source_paths:
  - ".dsh/tools/keep-awake.py"
  - ".dsh/tools/set-radmin-metric.ps1"
  - ".dsh/logs/keep-awake.log"
  - ".dsh/logs/host-stdio.log"
  - ".dsh/logs/set-metric-out.txt"
session_ids:
  - "96bb1d40-ce51-45f5-8657-41e23edaf496"
memory_body_ids:
  []
---

# dsh remote 移动端断连：真因修正与定层方法（Windows，2026-11-18/19）

本文修正 [4df4c513](documents/active/dsh-remote-s0-modern-standby-s0ix-keep-awake-pow-4df4c513.md) 的定层结论：**S0ix 不是本次「又连不上」的根因**。keep-awake 方案本身有效并仍在跑，但它挡的是系统级待机，不是 USB 设备级挂起。

## 1. 现象与错误码

- 移动端时不时连不上；发消息/打开电脑 UI 后又能连上（高频复现）。
- `~/.dsh/logs/host-stdio.log` 中的形状：

```
[err] host rpc failed {"method":"harness.transport.describe","durationMs":5003,"code":"CONNECTION_FAILED","retryable":true}
[err] webrtc data channel failed ... "reason":"WebRTC data channel closed."
[out] peer connection disconnected {...,"closedBy":"host"}
```

- 关键反直觉现象 1：**LAN 直连 5 s 超时，TURN/Relay 反而通**（Relay `durationMs` 1.4–4.7 s）。
- 关键反直觉现象 2：**「一打开电脑 UI 界面就好」** —— 只有「设备被唤醒」能解释这种由本机人为活动触发的恢复。

## 2. 已排除项（均有取证，不是推测）

| 假设 | 取证 | 结论 |
|---|---|---|
| 流槽位溢出 / 限流 | 错误码是 `CONNECTION_FAILED`，从未出现 `RATE_LIMITED` | 错 |
| S0ix / Modern Standby 节流 DAM | keep-awake 进程 PID 存活（`pythonw.exe`），日志仅一条 started；`CallNtPowerInformation(SystemExecutionState=16)` → `status 0, raw 0x1`＝`ES_SYSTEM_REQUIRED` 持续在册 | 错（该修复必要但非本次根因） |
| Radmin VPN 抢默认路由 | `Radmin VPN InterfaceMetric=1`（全机最小，Tailscale 5 / 以太网 25 / 以太网 2 为 90），默认路由确实指向 26.0.0.1 | **真问题，但不是「又断」的原因**（已修） |

## 3. 真因：USB selective suspend 挂起 RNDIS 网卡

网卡不是板载以太网，而是 USB 设备：

```
FriendlyName : Remote NDIS based Internet Sharing Device
InstanceId   : USB\VID_19D2&PID_0558&MI_00\7&1A9AEAE7&0&0000
（VID_19D2 = 中兴随身 WiFi 模组；在"以太网 2"上 192.168.0.100/24）
```

USB 选择性暂停（`2a737441-1930-4402-8d77-b2bebba308a3` / `48e6b7a6-50f5-4782-a5d4-53bb8f07e226`）原本 AC/DC 均为 `0x1`（启用）：闲置数十秒后 USB 总线挂起该设备，`192.168.0.100` 从网络消失，手机侧发包无人应答 → 表现为 5 s 超时；本机一有活动设备被唤醒，链路恢复。

**两层电源管理互不覆盖**（这是上次判断失误的结构性原因）：

| 层面 | 管辖手段 | 状态 |
|---|---|---|
| 系统电源状态（S0ix/睡眠） | `PowerRequest` API（keep-awake） | 已生效，`raw=0x1` |
| USB 设备级挂起 | `powercfg` USB 选择性暂停 | 曾一直启用 |

## 4. 修复（已执行并验证）

```powershell
powercfg /setacvalueindex SCHEME_CURRENT 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226 0
powercfg /setdcvalueindex SCHEME_CURRENT 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226 0
powercfg /setactive SCHEME_CURRENT
```

生效判据：`powercfg /query` 中该设置 AC/DC 均为 `0x00000000`（已禁用）。立即生效，无需重启；代价是插着 USB 设备时待机功耗略升。

### 同一会话内独立修复的 Radmin metric 问题（保留，二者不冲突）

用户确认 Radmin 仍在用（**游戏联机**），因此只改 metric 不禁用适配器：

```powershell
Set-NetIPInterface -InterfaceAlias "Radmin VPN" -InterfaceMetric 9999
```

- 脚本：`~/.dsh/tools/set-radmin-metric.ps1`（输出到 `~/.dsh/logs/set-metric-out.txt`，需管理员）。
- 为何不影响游戏联机：Radmin 的 `26.0.0.0/8`、`26.248.141.36/32`、`26.255.255.255/32` 路由 `NextHop=0.0.0.0`（on-link），metric 只影响"不知往哪走"的流量；实测 `ping 26.248.141.36` 0% loss。
- 效果：默认路由回到 `以太网 2`（192.168.0.1，metric 90）；`https://dsh.r2049.cn/` HTTP 200 / 0.284 s。
- 回滚：`Set-NetIPInterface -InterfaceAlias "Radmin VPN" -InterfaceMetric 1`。

## 5. 下一层待查（未验证，若仍断才做）

RNDIS 常挂在某个 USB hub 下，**hub 自身的「允许计算机关闭此设备以节约电源」`powercfg` 关不掉**。届时方向：设备管理器 / 注册表 `EnhancedPowerManagementEnabled=0`。

## 6. 方法学教训

三次误判的共同点是「急着给出一个合理故事」。可用的定层判据是**互斥性检验**：

- 「更近的路不通、更远的路通」⇒ 只能指向近路发包没发到该去的地方（路由抢占的形状）。
- 「本机人为活动即恢复」⇒ 指向设备/链路被本机挂起，而非链路质量或系统待机。
- 先找只被一种假设解释的现象，再动手改配置。

## 7. 验证方法

观察 1–2 小时正常使用：`host-stdio.log` 中 `mode: "LAN"` 后的 `transport.describe` 是否从 `5003` 降到几十毫秒，以及是否仍频繁退回 `Relay`/`TURN`。两个判据任一不满足说明还有第二层问题（此时才考虑加大 5 s 客户端超时）。
