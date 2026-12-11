---
id: "d46d00f2-fd06-4e66-86f2-d571815bf548"
title: "Steam 掉登录 / KARDS「没有 Steam 凭证」：DevSidecar SNI 伪装规则破坏 CM 连接的定位与修法（2026-12-12）"
description: "2026-12-12 实测：Steam 全部 CM 连接 timeout 在 127.0.0.1:31181，根因是 DevSidecar config 里 `*.steamserver.net` 的拦截规则把 TLS SNI 改写成 www.baidu.com → Steam 判定掉线 → Logged Off → token 耗尽 → 下游 KARDS 报「没有 steam 凭证」。含证据链（connection_log.txt 里括号中的代理地址是关键指纹）、删 intercepts + 加 proxy.excludeIpList + 必须完全重启客户端的修法、'ProxyEnable 被写回 1' 这一未定性观测，以及 IWR 继承会话代理环境变量导致的误判陷阱。"
status: "active"
created_at: "2026-12-11T16:18:06.446Z"
updated_at: "2026-12-11T16:18:06.446Z"
content_hash: "f7e92688457535aa4e0acc73185fa97bc055235275291e874e45edd2dc1220fd"
source_paths:
  - ".dev-sidecar/config.json"
  - "AppData/Roaming/io.github.clash-verge-rev.clash-verge-rev/verge.yaml"
session_ids:
  - "b1f5f06b-b356-497e-9a0e-96462ce87924"
memory_body_ids:
  []
---

# Steam 掉登录 / KARDS 无凭证：DevSidecar 的 SNI 伪装规则（2026-12-12）

**性质**：本机（Windows `win-jiuquan`）网络故障的根因调查与已落地修复。与 [432c4d86](documents/active/google-html-js-css-devsidecar-presetiplist-gstat-432c4d86.md)（DevSidecar `preSetIpList` 漏域名导致白屏）是**同一条故障谱系的两种不同机制**：那篇是"该拦的没拦"，本篇是"拦错了方式"。

## 结论先行

KARDS 启动报「没有 Steam 凭证」**不是 KARDS 的问题，也不是 UU 加速器的问题**，是 Steam 自己的登录连接被 DevSidecar 的一条本地规则打掉了：

```json
"*.steamserver.net": {
  ".*": { "sni": "www.baidu.com", "desc": "steam登录不稳定？无法复现先这么写" }
}
```

这条规则把发往 Steam CM（Connection Manager）的 TLS **SNI 重写成 `www.baidu.com`**。Steam CM 靠 SNI 认站，SNI 一改服务端直接不认 → 所有 CM 连接 timeout → Steam `Logged Off` → Connect Token 耗尽 → 变成未登录 → 游戏取票据失败。规则自带的注释写着"无法复现先这么写"，这次复现了。

## 证据链（可复用的定位顺序）

1. **先看下游游戏进程自己连去哪**：`netstat` 显示 `kards-Win64-Shipping.exe` 有 `LocalPort 12644 → 127.0.0.1:31181 CloseWait`。游戏进程主动在往 DevSidecar 的代理端口发请求，且连接停在半死状态 → 说明故障点在代理链路，不在游戏本身。
2. **再看上游客户端日志**：`D:\steam\logs\connection_log.txt` 里每一行 CM 失败都带着目标代理地址，这是全篇最关键的指纹：

```
PingWebSocketCM() (cmp2-hkg1.steamserver.net:443) failed talking to cm (timeout/neterror)
PingWebSocketCM() (cmp2-sgp1.steamserver.net:27020) failed talking to cm
ConnectFailed('Connection Failed':0) (0.0.0.0:0, WebSocket)
StartAutoReconnect() will start in 11.0 seconds (attempt 1)
IPv6 HTTP connectivity test (ipv6check-http.steamserver.net / 0.0.0.0:80 (127.0.0.1:31181)) - TIMEOUT
No Connect Tokens left available, waiting 211 seconds on tokens
```

括号里的 `(127.0.0.1:31181)` 证明 **Steam 客户端在读系统代理并走它**；`failed talking to cm` 紧接着 `Logged Off` → 可以确定是认证层的 TLS 被干扰，而不是"整个网络断了"（同一时刻 `https://www.baidu.com` 与 `api.steampowered.com` 都能 200）。
3. **最后才去读代理的规则文件**，在 `config.json` 的 `server.intercepts` 里找到那条 `sni` 伪装。

## 修法（两步都要做，顺序无所谓）

1. **删掉 `server.intercepts` 里 `*.steamserver.net` 的条目**（只删这一条，别清整个 intercepts）。
2. **把域名加进 `proxy.excludeIpList`**，让它彻底不走 DevSidecar 这条链路：`*.steamserver.net`、`steamserver.net`、`steamconnecttest.com`。
3. 重启 DevSidecar，再验证系统代理的 bypass 列表里确实出现了这些域名（`ProxyEnable=1` 且 bypass 含 `steam`），而不是只看 JSON 写成功了。
4. **必须完全退出并重启 Steam**（托盘 → 退出，确认 `steam.exe` 消失），然后等它显示"在线"再启动游戏。**Steam / UE4 在进程启动时就把代理配置与网络栈定死**，改注册表或改 DS 配置它读不到。

同一轮里对 KARDS 做了同类处置（`*.1939api.com`、`*.kards.com`、`kards.com` 进 `proxy.excludeIpList`），实测三条路径互通：`baidu`（系统代理）200、`kards api`（显式代理）401、`kards api`（直连）401 —— 401 是没带凭据的正常响应，可作"连接通"的判据。

## 未定性项（不要当事实引用）

**手动把 WinINet `ProxyEnable` 置 0 后会在 1 秒内被写回 1**，目标是 `127.0.0.1:31181`，连续 10 秒监控稳定为 1；同一时刻 `31181` 无监听 → 浏览器与 Steam 立刻报"目标计算机积极拒绝"。已排除的两条：Clash Verge（`verge.yaml` 里 `enable_system_proxy: false`，端口 7897/7898，不是 31181）与用户级环境变量（`HKCU\Environment` 无残留代理变量）。**写入者仍未定性**（候选：DevSidecar 的守护路径、UU 的网络助手 `uu_neths_helper`）。在此结论确定前，实用策略是：**不要让 31181 处于"代理开着但没人监听"的状态——要么 DevSidecar 常驻，要么先关系统代理再停它。**

## 方法论陷阱（这次踩到的）

诊断脚本里用 `Invoke-WebRequest` 测 WinINet 路径时，**它会继承本会话的 `HTTP_PROXY` / `HTTPS_PROXY` 环境变量**，于是明明注册表已清干净，仍然报错在 `127.0.0.1:31181`。判定方法：先 `Remove-Item Env:HTTP_PROXY,Env:HTTPS_PROXY,...` 再测一遍；若报错地址不变，才说明是 WinINet 注册表层真的还指着那个代理。这与 [bdfb4947](documents/active/windows-headless-2026-10-01-cli-dns-puppeteer-ed-bdfb4947.md) 里"curl / python-urllib 不读 WinINet、Edge 读"的路径不对称是同一类坑的镜像：**测哪条路径，必须先保证只有那条路径的配置在生效。**

## 复用检查清单（下次「某客户端连不上、但浏览器正常」）

1. `netstat -ano | findstr <该客户端的代理端口>` —— 客户端自己在往哪个本机端口发请求，连接是什么状态（`CloseWait` / `TimeWait` = 对端已断但没回收）。
2. 翻该客户端自己的连接日志，找括号里的 `127.0.0.1:<port>` —— 它到底走没走系统代理。
3. 读 `config.json` 的 `server.intercepts`，重点找 `sni` 伪装与被注释"临时"的规则。
4. 改完必须**重启该客户端进程**；只改配置不重启等于没改。
5. 收尾时把「哪些域名已从 DevSidecar 手里拿回来」记录下来，避免下次换网络环境时重新排查（DevSidecar 的远程规则库对 GitHub、Steam 都下过过激的手，且不是本机能控制的部分）。
