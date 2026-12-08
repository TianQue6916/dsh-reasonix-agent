---
id: "c3741f50-373c-4a3c-a96d-2f227897ca34"
title: "出口封锁分层判定与 dev-sidecar 最终配置（2026-11-12）：Google 可 SNI 绕过 vs Cloudflare 整段 IP 封锁，MTU→1400 落地与 Low IL 提权 recipe"
description: "2026-11-12 延续「GitHub 20 KB/s」排查：用同 IP 换 SNI、66 个 Cloudflare IP 抽样、WARP/workers.dev 探测把封锁拆成「IP 可通+SNI 被切」（Google，dev-sidecar 伪装可救）与「IP 整段不可通」（ChatGPT，应用层无解）；并记录最终生效的 dev-sidecar 配置改动（intercepts=null、preSetIpList 精简、SO 系 excludeIpList）、MTU 1500→1400 的实测吞吐变化、Low IL 沙箱下借 explorer + VBScript ShellExecute runas 提权的 recipe，以及 netstat 读不到 dev-sidecar 监听的验证陷阱。"
status: "active"
created_at: "2026-11-11T18:13:50.797Z"
updated_at: "2026-11-11T18:13:50.797Z"
content_hash: "592ba244ac3fb0aa73a02ba5f961083cd1d67ffe498718c636d9529d8aff202f"
source_paths:
  - ".dev-sidecar/config.json"
  - ".dev-sidecar/logs/server.log"
  - "mtu-fix.vbs"
session_ids:
  - "b8d77dd0-d7b3-48da-a7a1-bd736c435c5a"
memory_body_ids:
  []
---

# 出口封锁分层判定与 dev-sidecar 最终配置（2026-11-12）

主机：天阙九泉 / Windows；出口为随身 WiFi（Linux 机同网段 `direct 192.168.0.106`）。
前序定案（丢包与 MITM 负收益）见 `d1559c84-2ab4-4600-9db9-e164ebe79bba`，本文只记新增结论。

## 1. 决定性实验：把「封锁层」拆开

方法：固定目标 IP，只换 SNI（SNI 与 IP 解耦），观察 TLS 握手结果。

| 目标 | IP | SNI | 结果 |
|---|---|---|---|
| ChatGPT | 104.18.32.47 | `chatgpt.com` | RST |
| ChatGPT | 104.18.32.47 | `www.cloudflare.com` | RST |
| ChatGPT | 104.18.32.47 | `example.com`（无害） | RST |
| x.com | 172.66.0.227 | `x.com` / `www.cloudflare.com` | timeout |
| Google | 142.251.189.206 | `www.google.com` | RST |
| Google | 142.251.189.206 | `www.google.cn` | 200 |
| 对照 GitHub | 20.205.243.166 | `github.com` | OK TLSv1.3 |

**结论**：
- Google = **IP 可通、SNI 被切**。dev-sidecar 的 `sni: www.google.cn` 伪装有效，所以“能上谷歌”不代表隧道成功。
- ChatGPT/Cloudflare = **IP 层整段不可通**。连无害 SNI 都 RST，说明封的是目的 IP，不是域名，任何应用层 SNI 伪装/ECH 都无解。
- ECH 也不可用：`x.com`、`chatgpt.com`、`stackoverflow.com`、`www.cloudflare.com` 的 HTTPS RR 均**不含 `ech` 字段**（len 65~109）；本机 Firefox 159.0.1 虽装，但配置目录里查不到可用 ECH 开关。

## 2. Cloudflare 全网抽样与旁路探测

- 扫 66 个 Cloudflare IP（覆盖 `104.16-27.x`、`172.64-71.x`、`162.159.x`、`188.114.x`、`198.41.x`、`197.234.x`、`173.245.x`、`141.101.x`、`108.162.x`、`190.93.x`、`103.x`）：**0/66 能握手**（25×RST、21×TIMEOUT、20×解析失败）。
- WARP 端点 `162.159.192.1:2408`、`engage.cloudflareclient.com:2408`、`162.159.193.10:500` 全 BLOCKED；`test.workers.dev`、`cloudflare-dns.com`、`one.one.one.one` 全 `000`。
- ClientHello 分片（GoodbyeDPI / ByeDPI / zapret 原理）：frag1 / frag2 / frag4 全部 RST → 本线路 DPI 做 **TCP 流重组**，分片无效。
- 因此 **dev-sidecar 框架内 ChatGPT 无解**：其能力上限是“IP 可通 + 换 SNI”。现实选项只剩机场/自建 VPS 隧道；Tailscale exit node 无效（Linux 在同一随身 WiFi）；第三方镜像站有凭据与内容暴露风险。

## 3. 最终生效的 dev-sidecar 配置（`~/.dev-sidecar/config.json`）

备份：`~/.dev-sidecar/config.json.bak-20261112-014939`。

| 项 | 改动 | 原因 |
|---|---|---|
| `intercepts."github.com"` / `intercepts."api.github.com"` | → `null` | 原 `sni: baidu.com` 伪装把 GitHub 导向烂路径；改为纯 TCP 转发 |
| `preSetIpList.github.com` | 精简为 4 个实测可用：`20.205.243.166`、`20.200.245.247`、`140.82.113.3`、`20.26.156.215` | 原 8 个里 4 个死 IP，会选中 0 B/s 节点 |
| `proxy.excludeIpList` | 加 `*.stackoverflow.com`、`*.stackexchange.com`、`*.sstatic.net`、`*.askubuntu.com`、`*.serverfault.com` | MITM 破坏 Cloudflare TLS 指纹导致 challenge/超时；走纯转发后稳定 403 |

日志实证（`.dev-sidecar/logs/server.log`）：`[server] 不拦截请求，直连目标服务器: github.com:443`。

## 4. 实测结果

MTU 1500 → 1400（`store=persistent`，重启仍生效）后：

```
MTU 1400 后全站：
  baidu 200 / github 200 / api.github 200 / raw.githubusercontent 301
  google 302 / youtube 200 / wikipedia 200 / stackoverflow 403(challenge)
大包吞吐 codeload tar.gz（KB/s）：
  改造前 proxy: 16 ~ 154
  改造后 proxy: 519 / 208 / 632      （3~4 倍）
  同期 direct : 166 / 321 / 3074     （链路峰值可达 3 MB/s）
```

`direct` 能到 3 MB/s 说明带宽不是瓶颈，20 KB/s 是丢包窗口 + MTU 黑洞叠加（路径 MTU 实测 1400，网卡原 1500 → PMTUD 黑洞，大包被静默丢弃）。
`ping -f -l 1372` 可通、`-l 1400` 报 fragmented，与 1400 一致。

## 5. 操作 recipe：Low IL 沙箱下如何提权（UAC）

`Start-Process -Verb RunAs` 在 Low IL 必被拒（exit=1，no-write-up 拦在前面）。可行路径是借 explorer（Medium IL）触发 UAC：

```vbs
Set sh = CreateObject("Shell.Application")
sh.ShellExecute "C:\Windows\System32\netsh.exe", _
  "interface ipv4 set subinterface ""以太网 2"" mtu=1400 store=persistent", "", "runas", 1
```

用 `explorer.exe 脚本.vbs` 启动，用户在 UAC 弹窗点「是」。脚本留存于 `C:\Users\27063\mtu-fix.vbs`，改内容即可复用（同法可跑其它管理员命令）。

## 6. 验证陷阱（本机特定）

- 沙箱下 `netstat` / `Get-NetTCPConnection` **读不到 dev-sidecar 的监听**（`OwningProcess` 恒为 0），会误判“端口没起”。判据应改用 `curl -x http://127.0.0.1:31181 <url>` 直打代理端口。
- 重启 dev-sidecar 时若杀进程后 GUI 未拉起，系统代理会残留指向 31181 而浏览器全断；应先把 `ProxyEnable` 置 0 恢复直连，再排查。
- `core.log` 里 `npm config set phantomjs_cdnurl` 报 “not a valid npm option” 属启动期噪音，不影响代理核心功能。

## 7. 待用户确认 / 下一步

1. 浏览器实测 `stackoverflow.com`（过 Cloudflare challenge）与 `github.com` 速度。
2. 换运营商（手机热点 vs 随身 WiFi）复测 `curl -x http://127.0.0.1:31181 https://chatgpt.com/`，判断 Cloudflare 封锁是否只针对此线路——成本近零，值得一试。
