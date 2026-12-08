---
id: "68d4bc37-e8c6-4d7e-bbf5-6191928e7bd3"
title: "网线优先链路「突然断网」定案：watchdog 探针盲区 + ICS ipnat 死亡 + NM 有载波无 IP（2026-12-03 实测与修复补丁）"
description: "2026-12-03 实测闭环：Linux 全量流量经 192.168.243.0/24 网线 → Windows ICS → RNDIS 的「突然断网」有四条并存根因（watchdog 只 ping Windows 本机 IP 恒绿、ipnat Stopped 而 SharedAccess 仍 Running、USB 网卡 UP 无 IPv4 且 NM 不再重连、dispatcher 与 watchdog 抢 ~. routing domain）；含 NAT 四件套验证法、修复顺序硬依赖、三级探针状态机补丁与三项验收判据，以及「Wi-Fi 与网线同源一台手机、并非冗余」的拓扑硬事实。"
status: "active"
created_at: "2026-12-03T12:48:34.364Z"
updated_at: "2026-12-03T12:48:34.364Z"
content_hash: "b1e7655678be6aac3a5224b9d1de8c5c343d54aed3448e231f85a550f8c01232"
source_paths:
  - ".dsh/.learn/run/wire-failover.sh"
  - ".dsh/.learn/run/install-wire-failover.sh"
  - ".dsh/.learn/run/ics-guard.ps1"
  - ".dsh/.learn/run/setup-ics-guard.ps1"
  - ".dsh/.learn/run/ics-reset.ps1"
session_ids:
  - "7b33dab4-bbf9-45ba-92ca-1c2148120215"
memory_body_ids:
  []
---

# 网线优先链路「突然断网」定案（2026-12-03 实测）

链路：Linux 全部出网 + DNS → 网线 `192.168.243.0/24` → Windows ICS → RNDIS（手机）出网。
现象：Linux 侧「突然断网」，但 `ssh tianque` 仍通。

前置文档：[4536aeda](documents/active/windows-ics-ipnat-ifindex-watchdog-ics-reset-ps1-4536aeda.md)（ipnat 停止 + `ics-reset.ps1`）、[65064d3e](documents/active/windows-26300-linux-netnat-ics-2026-11-29-65064d3e.md)（NetNat 不可用、走 ICS）、[f04fbc3e](documents/active/wire-line-windows-ics-mtu-1400-sunshine-2026-11--f04fbc3e.md)（ICS 生效 + MTU 1400）。

## 结论：四个失效点并存，缺一都不会全断

### A. watchdog 探针盲区（元凶）
`/usr/local/sbin/wire-failover.sh`（timer 每 3 s）判据只有一行：

```bash
carrier=1 && ping -c1 -W1 192.168.243.1
```

`192.168.243.1` 是 **Windows 自己的网卡 IP**，由 Windows 内核**本地应答**，不经过 ICS 转发/NAT。所以只要网线物理通、Windows 开机、该 IP 在，探针恒绿——**NAT 死了也绿**。脚本于是每 3 秒把默认路由与 DNS 重新钉回网线并清空 Wi-Fi 的 DNS。「突然断网」实际是「每 3 秒重新确认一次断网」。

⇒ 任何链路的健康探针必须是**穿透整条链路的目标**（公网 IP / 上游网关），不能是同网段的对端网卡 IP。

### B. NAT 引擎真死了（历史「最大坑」复发）
```
ipnat(KernelDriver) = Stopped     ← NAT 引擎死
SharedAccess        = Running     ← 服务活着，制造假象
以太网 收 89959 / 发 3100         ← 3.4%，转发形态旁证
```
`ScopeAddress` 仍固定 `192.168.243.1`。复位后必须验**四件套**才算真活：

| 检查项 | 期望 |
|---|---|
| `Get-CimInstance Win32_SystemDriver -Filter "Name='ipnat'"` | `Running` |
| `Get-NetTCPConnection`/netstat：`192.168.243.1:67` | ICS DHCP allocator 在听（UDP） |
| `0.0.0.0:53` | ICS DNS proxy 在听 |
| `Get-NetIPInterface` 两接口 `Forwarding` | `Enabled` |

只看到 `SharedAccess Running` 或只看到 `ipnat Running` 都不足以判定。

### C. 网线卡「有载波、没 IP」，且脚本不会救
```
enx00e04c074608  UP          ← 无 inet（连 fe80:: 都没有）
ethtool: Speed 1000Mb/s / Link detected: yes
nmcli device: 已断开   CARRIER: 开启   STATE 30
```
`usb-link` profile 本身正确（`ipv4.addresses 192.168.243.2/24`、`ipv4.dns 192.168.243.1`、`ipv4.ignore-auto-dns 是`、`autoconnect 是 / priority 100`），但 12-03 `11:54:28` 有一条 `reason 'user-requested'`（`uid=1000`）的断开，此后 NM 再未尝试。自锁：无 IP → ping 失败 → 脚本只切 Wi-Fi、不修复 → 永远无 IP。**旧脚本里没有一句 `nmcli connection up`。**

另注：对端板载口 `enp0s31f6` 为 DOWN（不可用），网线实际插在 USB 卡 `enx00e04c074608` 上，排查时别对着板载口改。

### D. 两套 controller 抢 DNS 所有权
`dispatcher.d/90-dns-priority`（事件驱动）与 watchdog（3 s 定时）互相设置对方的 `default-route`；`~.` routing domain 只能挂在**一个** link 上，打架结果是谁都不认。这正是「浏览器全挂、但 ssh 还通」：Tailscale 走 `table 52` + `100.100.100.100`，不经过 `~.`。

## 拓扑硬事实：Wi-Fi 与网线不是两条独立链路
- Linux `wlp0s20f3` = `192.168.0.106/24`，默认 `via 192.168.0.1 metric 600`
- Windows RNDIS 网关 = `192.168.0.1`
- Windows 自身 `WLAN` = **Disconnected**（本机出网正常：DNS 可解析、默认路由经 RNDIS）

⇒ 两条「备选路径」是**同一台手机的两个入口**，手机热点一断全灭。且 Windows 4 天内进入 Modern Standby **43 次**（`Idle Timeout`），每次待机 USB/PCIe 掉电——这是「突然」的另一半来源。真冗余需要 Windows `WLAN` 另接一个独立上游。

## 修复顺序有硬依赖
**必须先修通 Windows NAT，再激活 Linux `usb-link`。** 否则 Linux 一拿到 `192.168.243.2`，watcher 会在 3 s 内把默认路由切到网线；该默认路由是黑洞，会立刻断掉正在用的 ssh。

## 权限边界（决定修复怎么落地）
- Linux：`SUDO_NOPASSWD=no`；`nmcli connection up usb-link` → `Not authorized to control networking`（polkit）。**必须用户亲输 sudo 密码，agent 不可代输**，也不可用 `sudo -n` 绕。
- Windows：会话 `IsAdmin=False`；UAC 提权通道可用，但需用户点「是」。`Start-Process -Verb RunAs` 提交后要**等 30 s 以上再复查状态**，并核对日志 mtime —— `ics-reset.ps1` 曾出现「日志写着 ipnat=Running、但日志时间是 11-30 旧文件」的假成功，实测状态仍 Stopped。

## 修复补丁（本轮产出，均在 `C:\Users\27063\.dsh\.learn\run\`）
- [wire-failover.sh](C:\Users\27063\.dsh\.learn\run\wire-failover.sh) — 三级探针（物理 carrier / 二层 / **穿透 NAT 的公网探针**）+ 三态状态机（WIRE / WIFI / DEAD，DEAD 时不制造黑洞）+ 自动 `nmcli connection up` 破自锁 + 仅状态变化时写 journal；dry-run 已验证自愈分支与状态判定。
- [install-wire-failover.sh](C:\Users\27063\.dsh\.learn\run\install-wire-failover.sh) — 安装到 `/usr/local/sbin/` + timer，并把打架的 dispatcher 改名停用，打印回滚命令。
- [ics-guard.ps1](C:\Users\27063\.dsh\.learn\run\ics-guard.ps1) / [setup-ics-guard.ps1](C:\Users\27063\.dsh\.learn\run\setup-ics-guard.ps1) — 关 Realtek 三个省电项（`EnableGreenEthernet` / `GigaLite` / `PowerSavingMode` 当时均为 `{1}`，link flap 已知元凶）+ 注册 SYSTEM 计划任务每 2 min 检查 `ipnat`，坏了自动复位。
- Linux 补丁先 `scp` 到对端 `/tmp/` 并 `bash -n` 通过，再由用户执行 `sudo bash /tmp/install-wire-failover.sh`。

## 验收判据（三项，缺一不算修好）
1. 走网线时 Linux 有默认路由且能出网 ≥3 min 不断；
2. 拔网线 / down 直连口后 60 s 内默认路由回到 `wlp0s20f3` 且 `curl` 通；
3. 恢复网线后按策略重走网线，且无黑洞路由。

## 连带影响：大文件传输速率
网线通道不可用时退化到 `192.168.0.106` ↔ RNDIS，实测上限 **6–9 MB/s**（链路本身上限，改 tar 参数 / buffer / 多流无用）。样本：3,257,158,209 B 耗时 399 s = **7.78 MiB/s**；网线修好后同量约 30 s（历史 110 MB/s）。

## 操作层方法学
- 本机 bash 工具在长命令上会中途 abort（exit 1、stdout 被吞），但**不会杀掉 ssh 子进程**，文件可能仍在后台长。长传输一律 `nohup bash script.sh &` 后台化 + 轮询 `stat` 收口（本机无 `setsid`）。
- 传已压缩的 `.mkv` 加 `-o Compression=no` 省一遍无用 zlib CPU；加 `ServerAliveInterval=10 ServerAliveCountMax=12` 防断。
- 双机动作别串进同一个 `&&`（两个 shell）；先 `ssh <alias> true` 探活。
