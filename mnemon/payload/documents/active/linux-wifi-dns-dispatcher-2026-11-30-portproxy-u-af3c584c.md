---
id: "af3c584c-65fd-4b43-b6aa-9d99362988b8"
title: "Linux 对端网络定型：网线优先 / WiFi 兜底 / DNS 优先级 dispatcher（2026-11-30，含 portproxy+UDP 中继方案回滚）"
description: "用户最终决定「WiFi 只用于 Sunshine 串流、其余流量走网线」，且要「网线优先、WiFi 兜底」。记录两条默认路由并存的正确配法、systemd-resolved 抢 DNS 的坑与 /etc/NetworkManager/dispatcher.d/90-dns-priority 修法，以及被放弃的 portproxy + Node UDP 中继方案为何回滚、Sunshine 多主机端口偏移的社区结论。"
status: "active"
created_at: "2026-11-29T16:27:04.806Z"
updated_at: "2026-11-29T16:27:04.806Z"
content_hash: "d14ec0295c73f72f791005a1303b34c4cd87a9be1849f711799b54efe7089878"
source_paths:
  []
session_ids:
  - "51080e9d-53cd-4ed1-a0d6-a2b6cafff487"
memory_body_ids:
  []
---

# Linux 对端网络定型（2026-11-30 实测）

前置：[f04fbc3e](documents/active/wire-line-windows-ics-mtu-1400-sunshine-2026-11--f04fbc3e.md)（Windows ICS 生效、MTU 1400 黑洞、Moonlight 在手机侧导致 UDP 不可转发的判定）。
本文记录**结论态**：用户拍板后的网络策略、落地配置、踩过的坑，以及被放弃的方案为什么该放弃。

## 1. 用户的两条口头决策（最终态）

1. 「保留 WiFi，但 WiFi 只用来做 Sunshine，其他网络连接都用网线。」
2. 追问后补：「要网线优先、WiFi 兜底。」——即不要 `never-default yes` 那种断线即断网的硬切法。

所以目标态是**两条默认路由并存**：网线 metric 50 主、WiFi metric 600 备；WiFi 仅承担平板串流（同 `192.168.0.0/24` link route，不走默认路由）。

## 2. 落地配置（Linux 侧，NetworkManager）

```bash
nmcli con mod "Tian Que Workspaces" ipv4.never-default no ipv4.ignore-auto-dns no
nmcli con up "Tian Que Workspaces"     # 重新 apply，不必 disconnect
```

验证判据（全部实测通过）：

| 项 | 期望 |
|---|---|
| `ip route show default` | `via 192.168.243.1 dev enx00e04c074608 metric 50` + `via 192.168.0.1 dev wlp0s20f3 metric 600` |
| `ip route get 1.1.1.1` | `via 192.168.243.1 dev enx00e04c074608`（内核选路，metric 小者胜） |
| `ip -6 route show default` | 空（WiFi 不会偷偷提供 IPv6 默认路由） |
| `nmcli` | `wlp0s20f3:connected:Tian Que Workspaces`，`192.168.0.106/24` |
| Windows → `192.168.0.106:{47984,47989,47990}` | 全可达（平板串流路径成立） |

## 3. 关键坑：路由对 ≠ DNS 对

只把两条默认路由配好**不够**。实测 `resolvectl query www.baidu.com` 返回 `-- link: wlp0s20f3`，
即 `systemd-resolved` 把 WiFi 的 `192.168.0.1` 选成了全局 DNS —— 表现是「网线在，但解析依赖 WiFi」。
`ipv4.ignore-auto-dns yes` 能压掉它，但会和「WiFi 兜底」冲突：拔网线后没有可用 DNS。

最终解：**NetworkManager dispatcher 脚本** `/etc/NetworkManager/dispatcher.d/90-dns-priority`（root:root 0755），
按网线 up/down 事件动态调优先级：

- 网线 up → DNS 钉在 `192.168.243.1`，把 `wlp0s20f3` 从默认 DNS 路由里摘掉
- 网线 down → 把 `wlp0s20f3` 恢复成默认 DNS 路由

生效后 `resolvectl query` 返回 `-- link: enx00e04c074608`，`curl` 百度 `200`、`dns≈0.005s`。
注意：该目录下脚本由 NM 以 root 调用，写入需要提权；非 TTY 下 sudo 交互密码会 `maximum 3 incorrect authentication attempts` 失败，
脚本写完后必须独立验证文件存在且 0755（`ls -l` 那次就是为空目录，返工过一轮）。

## 4. 被放弃并已回滚的方案：portproxy + Node UDP 中继

早前为「平板同时连两台、端口不冲突」做过一套：Windows `netsh interface portproxy` 四条 TCP
（`192.168.0.100:{48984,48989,48990,49010}` → `192.168.243.2` 同端口）+ Node UDP 中继
（`48998/48999/49000/49002/49010`，pid 9108，开机自启 `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\sunshine-udp-relay.vbs`），
Linux Sunshine 设 `port = 48989`。

回滚清单（已全部执行并验证）：

- portproxy 表清空（4 条全删，注册表不再保留）
- UDP 中继进程杀掉，48998–49010 占用归 0
- 启动项 `sunshine-udp-relay.vbs` 删除
- Linux `sunshine.conf` 移除 `port = 48989`，回到默认 `0.0.0.0:47984/47989/47990/48010`
- Windows Sunshine 全程未动，已配对客户端 `TianQue-Pad` 保持完好

**为什么该放弃**：同一 IP 同一端口只能有一个监听者（socket 硬约束）；且客户端从 `serverinfo` 学 HTTPS 端口，
会回头连到 Windows 那台的 47984，导致串台 —— 这正是第一版只偏移中继端口、没偏移 base port 所踩的坑。
社区做法（JimmyTheSquirrel/Dots `streaming.md`、hyper-converged-gaming-server 的 +1000 offset、Moonlight Ideas #74）
是把**新那台**的 Sunshine base port 整体偏移（如 48989），端口族 `base-5`（HTTPS）/`base`（HTTP）/`base+1`（UI）/`base+21`（RTSP）/`base+9+11`（视频音频 UDP）全跟着动；已配对的那台一个值都不改。
但用户最终需要只是「平板串流 Linux、走 WiFi」，不需要双主机并存于同一 IP，故偏移方案也一并撤销。

## 5. 留给下一次的判据

- 若要重开「双主机并存」：先偏移 Linux Sunshine base port，**不要**再走 portproxy/UDP 中继。
- 平板端：连 `192.168.0.106`，默认端口，串流流量天然走 WiFi link route，不经默认路由。
- 拔网线后 3 秒内应切到 `192.168.0.1 dev wlp0s20f3`；未切换则查 `journalctl -u NetworkManager` 看 dispatcher 是否被触发（脚本须 0755 且 root 属主）。
