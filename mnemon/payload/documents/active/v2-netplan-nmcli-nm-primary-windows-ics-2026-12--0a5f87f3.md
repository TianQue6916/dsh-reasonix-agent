---
id: "0a5f87f3-c7f7-4a5c-8f73-4eaf64e58394"
title: "网线优先链路 v2 加固落地：netplan/nmcli 双写真相、NM primary 判定、Windows ICS 重启持久化与残余风险（2026-12-03 实测）"
description: "2026-12-03 实测补齐：Linux 侧 IP 持久化的真实机制（netplan YAML ← nmcli 双写，重启不丢，纠正「ip addr add 一次性」误判）、GNOME 网图标显示 Wi-Fi 的根因（NM primary 判定，ip route replace 绕过 NM）、v2 watchdog 三级探针与单 DNS controller、Windows ICS 重启持久化（EnableRebootPersistConnection=1）与 DSH-ICS-Guard 自愈，以及社区证据支撑的「不能保证 100% 稳定」结论与 A/B/C 方案取舍。前置：[68d4bc37] 根因定案、[4536aeda] ipnat 恢复流程。"
status: "active"
created_at: "2026-12-03T13:19:37.381Z"
updated_at: "2026-12-03T13:19:37.381Z"
content_hash: "ece4eecad1306131a8f65d08a458d316290a415a16addf5de14e5f31e928acde"
source_paths:
  - ".dsh/.learn/run/wire-failover.sh"
  - ".dsh/.learn/run/install-wire-failover.sh"
  - ".dsh/.learn/run/ics-guard.ps1"
  - ".dsh/.learn/run/setup-ics-guard.ps1"
  - ".dsh/.learn/run/ics-reset.ps1"
session_ids:
  - "06b2a8d6-dd60-47bc-8077-09fc1ed3dfda"
memory_body_ids:
  []
---

# 网线优先链路 v2 加固落地（2026-12-03）

前置文档（不重复其内容）：
- [68d4bc37](documents/active/watchdog-ics-ipnat-nm-ip-2026-12-03-68d4bc37.md) —— 四条根因定案、NAT 四件套验证法、修复顺序硬依赖、三级探针补丁与三项验收判据
- [4536aeda](documents/active/windows-ics-ipnat-ifindex-watchdog-ics-reset-ps1-4536aeda.md) —— ipnat 驱动停止与 ics-reset.ps1 恢复流程
- [65064d3e](documents/active/windows-26300-linux-netnat-ics-2026-11-29-65064d3e.md) —— 为何只能走 ICS 而非 NetNat

本文只记录 2026-12-03 21:00 之后新增的**持久化与判定层**结论。

## 一、Linux 侧 IP 到底存哪：三层栈与「双写」

```
/etc/netplan/90-NM-<uuid>.yaml            ← 持久，重启读这个
      ↓ netplan 生成
/run/NetworkManager/system-connections/    ← tmpfs 运行时副本，重启重建
      netplan-NM-<uuid>.nmconnection
      ↓ NM 应用
内核 ip addr / ip route                    ← 观测到的那一层
```

usb-link 的 UUID = `54234ca5-fe16-406b-9997-afd5fab4bb58`，落盘文件
`/etc/netplan/90-NM-54234ca5-fe16-406b-9997-afd5fab4bb58.yaml`（`renderer: NetworkManager`，含
`addresses: 192.168.243.2/24`、`gateway4: 192.168.243.1`、`dhcp4-overrides.route-metric: 50`、`mtu: 1400`、
`networkmanager.passthrough` 里的 `ipv4.dns-search: "~.;"` / `ipv4.ignore-auto-dns`）。

**机制结论（重要，纠正常见误判）**：Ubuntu 22.04+ 上 `nmcli con mod` 会**双写** —— 同一次修改既更新 netplan YAML，又让 NM 从 YAML 生成 profile。所以：
- `nmcli` 与 `netplan` 在 Ubuntu 上**不是二选一**，是同一栈的声明层与执行层；「必须二选一」的说法是错的。
- 「`ip addr add` 是一次性、重启就丢」这句话本身正确，但**对本链路不适用** —— 本链路从未用过 `ip addr add` 设地址，用的都是 `nmcli con mod`。因此「重启后 enx00e04c074608 会回到无 IP」的推断是错的。
- **真正会丢配置的场景**：手改 `/etc/netplan/*.yaml` 与 `nmcli con mod` 同时改同一属性，两边打架 —— 这才是社区实打实的坑。
- `/etc/NetworkManager/system-connections/` 为空是**正常的**（`plugins=ifupdown,keyfile` + netplan 托管），不代表没有持久配置。

验证方式：重启后 `ip -br a | grep enx` 应有 `192.168.243.2/24`，`ip route get 1.1.1.1` 应 `via 192.168.243.1 dev enx`。

## 二、GNOME 顶栏显示 Wi-Fi ≠ 流量走 Wi-Fi

**根因**：GNOME 指示器画的是 NetworkManager 的 **primary connection**，其判据是「有默认路由且 metric 最小」。默认路由若由 `ip route replace` 直接写进内核，NM 并不知道 → NM 认为 enx 没有默认路由 → primary 落到 wlp0s20f3 → 图标显示 Wi-Fi。

**修复（一条配置而非改图标）**：
```bash
nmcli con mod usb-link ipv4.gateway 192.168.243.1 ipv4.route-metric 50
nmcli con up usb-link
# 之后 NM 自己记录：IP4.GATEWAY: 192.168.243.1，IP4.ROUTE[2]: 0.0.0.0/0 nh=192.168.243.1 mt=50
```

**判读证据**（三层要一起看，只看路由表会误判）：
- 内核默认路由：`default via 192.168.243.1 dev enx00e04c074608 metric 50` 在主位
- NM primary：`python3 -c "import gi..."` → `NM.Client.new(None).get_primary_connection()` → `usb-link | enx00e04c074608`
- 设备态：`nmcli -t -f DEVICE,TYPE,STATE,CONNECTION device` → `enx00e04c074608:ethernet:connected:usb-link`

注意 `nmcli -f UUID con show <name>` 会报「无效字段 UUID」（该字段名在 `con show` 下不存在，属于 nmcli 字段集陷阱），别把它当成配置缺失的证据。

图标若仍不刷新，`systemctl --user restart org.gnome.Shell`（GNOME Shell 50.1 有缓存）。

## 三、v2 watchdog 的承重差异（相对 v1）

安装后状态：`systemctl status wire-failover.timer` = active（每 3 s 一次，`/usr/local/sbin/wire-failover.sh`）。

- **三级探针**：L1 `carrier`（链路层）→ L2 `ping -I $IF <Windows 本机IP>`（二层）→ L3 `ping -I $IF <公网IP>`（必须穿过 Windows NAT 才算通）。v1 只做到 L2，所以「可见链路、不见 NAT」时恒绿。
- **状态机**：`NONE → WIFI` / `NONE → WIRE`，**仅在状态变化时写日志**（不刷屏；排查时那几行就是完整转换轨迹）。实例：`20:36:39 NONE -> WIFI (l2=0 l3=0)`，`21:00:22 NONE -> WIRE (l2=1 l3=1)`。
- **自愈**：`carrier=1 but no IPv4 on enx00e04c074608 -> nmcli connection up usb-link`（20:36:38 触发并修复，即「有载波但无 IP 自锁」那条路径）。
- **单 DNS controller**：`/etc/NetworkManager/dispatcher.d/90-dns-priority` → `90-dns-priority.disabled`，DNS 决策交 watchdog 独占，避免两套 controller 互相覆盖。
- **状态文件**：watchdog 自维护，读到 `WIRE`/`WIFI` 即为当前决策结果。

**回滚**（备份目录 `/root/wire-failover-backup-20261203-210021/`）：
```bash
cp -a /root/wire-failover-backup-20261203-210021/wire-failover.sh /usr/local/sbin/wire-failover.sh
[ -f /root/wire-failover-backup-20261203-210021/90-dns-priority ] && mv /root/wire-failover-backup-20261203-210021/90-dns-priority /etc/NetworkManager/dispatcher.d/90-dns-priority
systemctl restart wire-failover.timer
```

## 四、Windows ICS 加固（补齐「重启后配置丢失」这一环）

Setup 脚本：`~/.dsh/.learn/run/setup-ics-guard.ps1`（step1 调 `ics-guard.ps1`，step2 注册计划任务）。

落地状态：
```
admin=True
Register-ScheduledTask DSH-ICS-Guard  → every 2 min, SYSTEM, state=Ready
final: ipnat=Running  SharedAccess=Running  dhcp67=True  fwd_eth2=Enabled  fwd_eth=Enabled
```

新增关键项（此前为空 —— 这是「重启后共享关系还在、NAT 没起来」的成因）：
```
EnableRebootPersistConnection: (空) → 1
ScopeAddress = 192.168.243.1
SharedAccess start=Automatic status=Running
```

Realtek 网卡省电四项全部关闭（减少 link flap）：节能乙太网路、环保节能、Gigabit Lite、Power Saving Mode。

**操作坑**：非提权 shell 里 `schtasks /query /tn DSH-ICS-Guard` 返回 `ERROR: Access is denied.`（exit 1）—— 这是**权限问题，不是任务不存在**；用 `Get-ScheduledTask` 或提权确认。

## 五、社区证据：为什么不能承诺「以后都稳定」

- 微软官方 [ICS doesn't work after computer or service restarts](https://learn.microsoft.com/troubleshoot/windows-client/networking/ics-not-work-after-computer-or-service-restart)：标题即结论，ICS 设置在重启服务/计算机后会**丢失**，属设计层面。
- Microsoft Q&A（2025-07）双网卡（1Gb+10Gb）用户报告 ICS 上线数周后出现**间歇性断连**，与本链路症状同型。
- [allthings.how](https://allthings.how/fix-internet-connection-sharing-ics-that-drops-after-reboot-on-windows-11/)：`EnableRebootPersistConnection` + SharedAccess Automatic 是社区公认的「重启后 ICS 不丢」组合。
- Windows 做软路由的天花板：无 OpenWrt 级桥接/策略路由/流控，NAT 转换不完整、缺 SNAT/DNAT 是常态。

**残余风险（不可消除，只能降级）**
1. Windows 大版本更新（26H1→26H2 等）可能重置 ICS 注册表项 → 更新后跑一次 `~/.dsh/.learn/run/ics-reset.ps1`。
2. Modern Standby（S0ix，4 天 43 次）下 USB/PCIe 掉电；网卡省电项已关，但 USB 控制器电源策略不在网卡属性内。
3. ICS 的 UDP 转发最脆，坏了表现为「能 ping 不能解析」。
4. **手机热点一断两条路一起死**：Windows RNDIS 与 Linux WiFi 都指向 `192.168.0.1`，不是冗余、是同一条命。

**方案取舍**：C（现状 + 定期 ics-reset）适合短期，已知失效模式已封；若要「不会断」，只有 A（30 元千兆路由器，硬件 NAT，把 NAT 移出 Windows 消费级功能）。B（Windows 上跑 OpenWrt/pfSense 虚拟机）稳定但重量级。

## 六、验收判据（三项）

1. 走网线 ≥3 分钟不断：`watch -n 5 'ip route get 1.1.1.1 | head -1'` 稳定为 `via 192.168.243.1 dev enx00e04c074608`。
2. 拔线回落：60 s 内变为 `via 192.168.0.1 dev wlp0s20f3`，`curl baidu` 仍 200。
3. 插回恢复无黑洞：30 s 内回到 `via 192.168.243.1 dev enx`，`resolvectl query www.baidu.com` 显示 `-- link: enx00e04c074608`。

失败时抓 `journalctl -u wire-failover -n 20`（因只在状态变化时写日志，20 行即完整轨迹）。

## 双机同步提醒

`wire-failover.sh` / `install-wire-failover.sh` / `ics-*.ps1` 都在 `~/.dsh/.learn/run/` 下，属「两台都会读的脚本」，改动需双机各一份（Windows 改 → `scp` 推对端；对端改 → `scp` 回 `C:/Users/27063/.dsh/...`），并 `md5sum` 校验。本文所述 Linux 侧改动（netplan YAML、dispatcher、systemd unit）只存在于 Linux 那份文件系统。
