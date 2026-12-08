---
id: "d1559c84-2ab4-4600-9db9-e164ebe79bba"
title: "GitHub 仅 ~20 KB/s 定案：手机 USB RNDIS 出口 + 8~17% 国际段丢包（Mathis 上界）与 dev-sidecar MITM 负收益（2026-11-11）"
description: "2026-11-11 对本机「GitHub 下载只有 ~20 KB/s、浏览器卡、dev-sidecar GUI 变灰」的实测定案：唯一出口是手机 USB RNDIS 共享，丢包只发生在国际段，单流吞吐被 Mathis 公式钉在 ~23 KB/s；dev-sidecar 因 MITM 多一次握手实测反而慢 17~28% 且自身有拦截器重复注册/日志暴涨；另含 MTU 1400 vs 1500 黑洞隐患、IPv6 只有 link-local、Tailscale/Radmin/ICS 三层虚拟网络叠加，以及 A/B/C/D 方案对比与验收判据。"
status: "active"
created_at: "2026-11-11T17:02:04.241Z"
updated_at: "2026-11-11T17:02:04.241Z"
content_hash: "a7a07a561faa8ef7aa53bfe076291fe2d64d468081df908c3c0b1ff078fba0c2"
source_paths:
  - ".dsh/plans/session-60f31913-1435-4b41-bd6c-6bf2f36309ad.md"
  - ".dev-sidecar/logs/server.log"
session_ids:
  - "e3f56de2-45bf-41ea-b6ad-053b52973f95"
memory_body_ids:
  []
---

# GitHub 仅 ~20 KB/s 定案（2026-11-11，主机 天阙九泉 / Windows）

## 1. 问题

用户报告：GitHub 下载/浏览极慢（20 KB/s 级别），浏览器卡顿，dev-sidecar（31181 端口代理）GUI 变灰无响应。初始假设是「代理有问题」，实测后假设方向反了。

## 2. 结论

1. 唯一出口是**手机 USB 共享（RNDIS）**，WLAN 处于 `Software Off`（硬件 On），有线口只在做 ICS，不承载出网。
2. 丢包**只发生在国际段**：网关 0%、阿里 DNS 0%、GitHub 8%~17%。国内镜像 2.29 MB/s，出境单流被 `Mathis` 公式钉在 ~23 KB/s，实测 20.5~23.1 KB/s。
3. dev-sidecar 在这条链路上是**净负收益**：MITM 把每条连接拆成两段 TLS，215 ms RTT 下多付一轮往返，实测比直连慢 17~28%，且 11 次取样里 3 次直接 timeout；它的 preSetIpList 5 个 IP 中 4 个已失效。
4. GUI 变灰不是被拖累，是 dev-sidecar **自己堵住事件循环**（拦截器重复注册 421 次、日志 24 MB/天压缩后、内存单调上涨）。
5. 真正能提速的只有**换出口**（降 RTT / 降丢包）；调代理、改 hosts、换 IP 都在同一上界之下。

## 3. 拓扑（实测 `Get-NetAdapter` / `Find-NetRoute`）

```
[手机 USB 共享 RNDIS]  ← 唯一出口
  以太网 2  192.168.0.100/24  GW 192.168.0.1  MTU 1500  metric 90（实际生效）
    └ USB\VID_19D2&PID_0558&MI_00  Remote NDIS based Internet Sharing Device
[以太网] Realtek Gaming 2.5GbE  192.168.243.1  无默认网关  1 Gbps  Up  ← 只做 ICS 内网侧
[WLAN]  Intel Wi-Fi 6 AX201  Software Off
[Tailscale] 100.84.67.49，RouteAll=true，MTU 1280；对端 100.79.96.82 (linux) active direct 192.168.0.106:41641
[Radmin VPN] 挂着 0.0.0.0/0 metric 1（当前未生效，但随时可能抢走默认路由）
[dev-sidecar] 系统代理 → 127.0.0.1:31181，MITM 签发证书
```

## 4. 关键证据（可直接复跑）

| 目标 | 丢包 | RTT | 吞吐 |
|---|---|---|---|
| 192.168.0.1（手机网关） | 0%（40 包），`ping -f -l 1472` 也通 | <1 ms | — |
| 223.5.5.5 | 0%（60 包） | avg 96 ms（36~541） | 阿里云镜像 2291 KB/s |
| 140.82.116.3 | 8%（5/60），另一轮 17%（7/40） | avg 215 ms（205~319） | 直连 20.5 / 23.1 KB/s |
| 20.205.243.166 | — | 建连 0.16~0.18 s | 唯一 3/3 建连成功的 GitHub IP |
| Cloudflare 104.16.132.229 | ~20% | 233 ms | 53 KB/s |

同一 URL（`codeload.github.com/git/git/tar.gz/refs/tags/v2.47.0`）交替取样：

```
direct   246066 B  20494 B/s
viaproxy 176088 B  14663 B/s   ← -28%
direct   276912 B  23065 B/s
viaproxy 229753 B  19125 B/s   ← -17%
```

TTFB 6 轮交叉取样（D=直连，P=经 31181）：代理 11 次中 3 次 TIMEOUT，直连 0 次超时。

并发：4 路合计 ~81 KB/s（12.7~29.9 KB/s 每路），说明单流受限而非带宽彻底打满；8 路实验返回 0 B/s（脚本失败），**该结论不采信**。

`netsh int tcp show global`：RSS enabled、autotuning normal、ECN disabled、Fast Open enabled、Congestion = default。都是默认值，不是瓶颈来源。

## 5. Mathis 上界（核心解释）

单条 TCP 吞吐上界（Mathis et al., 1997）：`B ≤ MSS / (RTT · √p)`

MSS=1460 B、RTT=0.215 s：

| 丢包率 | 理论上界 |
|---|---|
| 8% | 23.4 KB/s |
| 10% | 21.0 KB/s |
| 5% | 29.7 KB/s |
| 0.5% | 93.8 KB/s |

实测 20.5 / 23.1 KB/s 与 8% 行的 23.4 KB/s 吻合到一位有效数字。结论：**代理、MITM、SNI 改写、hosts 改 IP 都不能突破这个上界**，它们只改路径，不改丢包与 RTT。

## 6. dev-sidecar 取证

- MITM 确认：`curl -v` 出现 `Proxy-agent: dev-sidecar`，schannel 走代理证书 → 每连接两段 TLS。
- SNI 改写统计（`~/.dev-sidecar/logs/server.log`）：`github.githubassets.com→baidu.com` 444 次、`api.github.com→baidu.com` 64、`github.com→baidu.com` 33、`avatars.githubusercontent.com→baidu.com` 5。这是 2021 年的「骗 SNI 阻断」打法，现已被 TLS 指纹/证书一致性校验针对。
- 日志样本 940 条：中位 cost 1226，超时 222 条，最大 cost 2211082。
- `duplicate interceptor: sni` 出现 **421 次**（同一 host 拦截器重复注册 ⇒ 内部注册表泄漏）。
- 进程：PID 17892，6 秒内 76.8→84.6 MB，CPU 21.4 s，13 threads / 492 handles，`Responding=True`；日志压缩后 24 MB/天（`server.2026-11-11.1.log.gz` 24,166,013 B），00:09 一分钟写 1952 行，其中 209 行是同一个 host 的完整 interceptOpts JSON —— 主进程疯狂序列化+写盘，Electron 渲染进程等不到 IPC ⇒ 窗口灰掉。
- `running.json` 的 `preSetIpList` 实测：20.200.245.247 / 140.82.116.3 / 20.27.177.113 / 4.237.22.34 全部 0/3 建连失败，**只有 20.205.243.166 3/3 可用**；它仍按这份死名单做优选。
- 安装位置：`D:\20-工具\devsidecar\dev-sidecar\dev-sidecar.exe`。
- `hosts` 内有 GitHub520 段，但每条都被 `#` 注释掉，当前不生效（说明历史上试过改 hosts 路线）。

## 7. 附带隐患

- **MTU 黑洞**：`ping -f -l 1372` 通、`1380` 起 `Packet needs to be fragmented` ⇒ 路径 MTU=1400（1372+28），而 `以太网 2` 网卡是 1500。移动网络常过滤 ICMP frag-needed ⇒ 大段被静默丢弃，表现为「能建连、一大就卡死」。网关自身 1472 通，说明瓶颈在网关之外。
- **IPv6 有 AAAA 无路**：DNS 返回 4 个 `2606:50c0:*::215`，本机只有 `fe80::` link-local，`curl -6` 0.013 s 直接 code=000；Happy Eyeballs 每次新连接白付一次失败探测。
- **三层虚拟网络叠加**：Tailscale RouteAll、Radmin 的 `0.0.0.0/0 metric 1`、dev-sidecar 系统代理；当前 `Find-NetRoute` 确认走以太网 2，但任一 metric 重算都会改道。
- 有线口 `以太网` 是 `未识别的网络` + ICS（Dhcp Disabled，NlMtu 1500，SharedAccess 服务 Running/Manual），IPv4 192.168.243.1 无网关 ⇒ 不能当出口。
- MTU 改动需管理员：本会话 shell 在 Low Level IL，`netsh` 改 1400 被拦，事后确认 MTU 仍 1500（无副作用）。

## 8. 方案对比（当时交用户拍板）

| | 方案 | 预期收益 | 成本/风险 |
|---|---|---|---|
| A | 换出口：开 WiFi / 插网线 / 换位置的热点 | 唯一能破 20 KB/s 上界；丢包 8%→1% 即 3 倍以上 | 0，依赖现场网络 |
| B | 退出 dev-sidecar + MTU 降到 1400 | 直连已快 17~28%；MTU 对齐消掉大文件卡死 | 低，需一次 UAC |
| C | Linux 100.79.96.82 作 Tailscale exit node | 若它在宽带上，绕开手机链路 | 中，需先测其出境质量 |
| D | dev-sidecar 切「安全模式」（关拦截/增强，只留 DNS 优选） | 去掉 MITM 开销 | 低，但仍在同一烂链路 |

推荐 A+B；只有手机热点时退 B+C。

## 9. 待确认（下次接手先问）

1. WLAN 是手动关的还是附近无可用 WiFi（决定 A 是否可行）。
2. Linux 那台当前在什么网络（决定 C）。
3. 若走 B：是否启用 `hosts` 里 GitHub520 段并换成实测存活 IP（当时仅 `20.205.243.166` 可用）。

## 10. 相关文档

- `94d97a1a-bb18-4ec4-8dba-d50eaf88c7b3`：小米插座排查，含同一条拓扑约束（本机靠手机 USB 共享上网、有线口做 ICS）。
- `b454a116-f699-471b-982b-c57f31704689`：GitHub 同步失败的另一个独立根因（`~/.gitconfig` 全局 insteadOf 劫持到限流镜像）。两者叠加时容易互相误判，排查 GitHub 网络问题应同时排除该条。

## 11. 方法论沉淀

- 先分层测：网关 → 国内公网 → 国际目标，用丢包而非「感觉」定位瓶颈层。
- 丢包 + RTT 已知时先用 Mathis 算上界，再判断「优化代理」是否根本不可能。
- 代理类工具先确认是否 MITM（`curl -v` 看 `Proxy-agent`），MITM 在高 RTT 链路上必亏。
- 工具卡顿先看它自己的日志量与重复注册，别只怀疑下游网络。
- PowerShell 里 `-like 'USB\VID'` 会被当转义符解析，要用单引号或 `-match`。
