---
id: "b58e677f-9de2-4ac1-9655-fe1dc1594a01"
title: "Sunshine mDNS 主机不出现在 Moonlight 列表：非 ASCII 计算机名污染 SRV target（2026-11-20 定层与修复）"
description: "Windows 中文计算机名被 DnsServiceRegister 原样写入 mDNS SRV target（未经 IDNA 编码），导致 Moonlight 丢弃整条主机记录。含 mDNS 报文证据、只改 DNS Hostname 不动 ComputerName 的免重启修复、验证方法，以及 encoder 从 nvenc 改 quicksync 的并行结论。"
status: "active"
created_at: "2026-11-20T06:42:19.402Z"
updated_at: "2026-11-20T06:42:19.402Z"
content_hash: "77965ac8e4eabcb1e93c1844dacee473fac87113f2d67e028b2d6510ee300ae6"
source_paths:
  - ".dsh/.learn/run/mdns_probe.py"
  - ".dsh/.learn/run/mdns_probe2.py"
  - ".dsh/.learn/run/fix-mdns-hostname.ps1"
  - ".dsh/.learn/run/restart-sunshine-only.ps1"
  - ".dsh/.learn/run/fix-sunshine-encoder.ps1"
session_ids:
  - "e7a48975-f8c8-4c9e-b883-17cfac757bb0"
memory_body_ids:
  []
---

# Sunshine 主机不出现在 Moonlight 列表：非 ASCII 计算机名（2026-11-20）

性质：带抓包证据的根因定层 + 已落地的免重启修复。承接同机 Sunshine/Moonlight
部署线（`29b8359e-9b18-46e5-9707-37f952341304`、
`a78ca4cd-460d-47bb-b1de-8a1658fff137`）。本机：Windows 11，内屏挂在 Intel UHD，
NVIDIA RTX 5070 Laptop 在 DXGI 里有 adapter 但无 attached output。

## 一、先排除服务端故障（别在错误层挖）

实测全部正常，容易误判成防火墙/服务问题：

- `SunshineService` Running；进程与 21 条防火墙规则均针对 `sunshine.exe`，Any 协议 / Any 端口 / Any Profile。
- 端口在听：`::5353`、`0.0.0.0:5353`（svchost，即 Windows DNS-SD）、47989 / 47990。
- LAN IP 直连 `http://192.168.0.100:47989/serverinfo` → 200，耗时 3ms；47990 → 401（未认证，正常）。
- `serverinfo` 返回 `<state>SUNSHINE_SERVER_FREE</state>`。

结论：服务端、防火墙、端口链路都无故障，问题在**主机发现层**。

## 二、根因：中文计算机名进了 mDNS 的 SRV target

`$env:COMPUTERNAME` = 「天阙九泉」。抓包对比同网段两台 Sunset 注册结果：

```
=== responder 192.168.0.100（本机，故障）===
  PTR  _nvstream._tcp.local -> Sunshine._nvstream._tcp.local   ttl=4500
  SRV  Sunshine._nvstream._tcp.local -> 天阙九泉.local:47989    ttl=120   ← 非 ASCII label
  A    天阙九泉.local -> 192.168.0.100

=== responder 192.168.0.106（同网段另一台，正常）===
  SRV  Linux._nvstream._tcp.local -> Linux.local:47989         ttl=10    ← 合法
```

机理：Sunshine 在 Windows 上走 `DnsServiceRegister` 注册 mDNS，该 API 把计算机名
**原样**写进 SRV 记录的 target。DNS name 的 label 只接受 LDH（letter-digit-hyphen）
ASCII；非 ASCII 必须先 IDNA 编码成 `xn--...`，Windows 的 DNS-SD 没做这步。
Moonlight 收到 PTR 后必须解析 SRV 的 target 才能拿到 IP，target 因非法字符被丢弃时
**整条主机记录作废**，表现就是「列表里没有这台机器」或「点了连不上」。

排除项（都实测过）：`Windows.local` / `Linux.local` 这类 `.local` 名在 Windows 上
用 DNS 解析查不到是正常现象（走 mDNS 而非 DNS），不代表故障；本机与
192.168.0.106 互通（ping 1ms，ARP 表有表项），不是网络隔离。

## 三、修复：只改 DNS Hostname，不动 ComputerName（免重启）

ComputerName 改动需要重启，而 DNS-SD 读的是 Tcpip 参数里的 Hostname，所以改这里就够：

```powershell
# 管理员权限
$p = 'HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters'
Set-ItemProperty $p -Name Hostname    -Value TianQue
Set-ItemProperty $p -Name 'NV Hostname' -Value TianQue
Restart-Service SunshineService
```

生效更快的一条替代路径：`Hostname`/`NV Hostname` 更新后立即 `Restart-Service
SunshineService`，让它重新注册 mDNS（日志出现 `Info: Registered Sunshine mDNS service`）。

`Restart-Service Dnscache` 会报 `Cannot open Dnscache service on computer '.'`
（受保护服务），**不影响结果**，不必强行处理。

修复后同一探针的报文：

```
PTR  _nvstream._tcp.local -> TianQue._nvstream._tcp.local
SRV  TianQue._nvstream._tcp.local -> TianQue.local:47989      ← 纯 ASCII
A    TianQue.local -> 192.168.0.100
```

PTR 实例名也跟着从 `Sunshine` 变成 `TianQue`，客户端列表显示名会变，属预期。

## 四、验证与兜底

- 直接验证发现层：Moonlight → Add PC → 手输 `192.168.0.100`。能连上就证明是发现层问题，
  与网络/防火墙无关（30 秒，无需管理员权限）。
- 客户端侧仍需重新搜索一次主机；PTR 名已变。
- **回退风险**：`%COMPUTERNAME%` 仍是「天阙九泉」，Windows 不保证重启后不把
  `Hostname` 同步回 ComputerName。若开机后 mDNS 又变回中文，重跑修脚本即可；
  一劳永逸用 `Rename-Computer -NewName TianQue`，代价是重启 + NetBIOS 名一起改，
  且所有把中文名写死的路径/配对记录/脚本都受影响 —— 一次性手输 IP vs 永久性改名，代价不对等。

## 五、同批修掉的 encoder 配置

`sunshine.conf` 原 `encoder = nvenc`，每次启动报
`Encoder [nvenc] is not supported on this GPU`，实际回退 `h264_qsv`。
根因：内屏在 Intel UHD 上，`dxgi-info.exe` 显示 Intel adapter 有两个 attached output
（2560×1600 主屏 + 1920×1200），NVIDIA 卡枚举到但**零 attached output**；Sunshine
抓屏必须走有输出的 adapter（iGPU），iGPU 上没有 NVENC。故 `encoder = quicksync`
不是妥协而是唯一可行值。改后日志：
`Found H.264 encoder: h264_qsv [quicksync]` / `Found HEVC encoder: hevc_qsv [quicksync]`。
改动前备份 `sunshine.conf.<timestamp>.bak`。

## 六、仍未验证 / 未做

- 端到端只验证到「服务端 FREE + mDNS 名合法」，缺客户端 `CLIENT CONNECTED` 与证书配对确认；
  mDNS 名合法不代表配对记录仍在。
- Web UI 登录哈希与 `sunshine_state.json` 里的 username（旧中文名）不匹配，
  表现为 `Web UI: [127.0.0.1] -- not authorized`；重置需
  `sunshine.exe --creds <user> <pass>`，本次未执行。
- `serverinfo` 的 `<hostname>` 仍显示 `Windows`（来自 `sunshine_name` 配置项，与 mDNS 无关）。

## 关键脚本位置

- `C:\Users\27063\.dsh\.learn\run\mdns_probe.py`、`mdns_probe2.py`：自建 mDNS 查询探针，
  逐条打印 PTR/SRV/TXT/A/AAAA 与 responder IP，是本次定层的关键工具。
- `C:\Users\27063\.dsh\.learn\run\fix-sunshine-encoder.ps1`：备份 conf + 改 encoder + 重启服务，
  结果写 `fix-out.txt`。
- `C:\Users\27063\.dsh\.learn\run\fix-mdns-hostname.ps1`、`restart-sunshine-only.ps1`：Hostname 修复与单独重启服务。

## 环境备注

提权受限时 `Start-Process -Verb RunAs` 可能返回「操作已被用户取消」（`ELEVATION FAILED`），
那是策略自动拒绝而非用户点击；pwsh 会话为 SessionId 1（与桌面同会话）时 UAC 才能正常弹出，
否则需要考虑其它提权路径。
