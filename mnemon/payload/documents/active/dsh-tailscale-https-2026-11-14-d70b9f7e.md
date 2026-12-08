---
id: "d70b9f7e-2ef1-4944-ba50-b9a4ed344087"
title: "手机/网页端远程使用本机 dsh：三方案对比、三个实测硬约束与 Tailscale HTTPS 阻塞点（2026-11-14）"
description: "2026-11-14 实测：本机 dsh 已具备 desktop/web/微信 bridge 三形态；要让手机像网页端一样用 dsh，核心不是 provider 配置而是网络接入。记录官方 web flag 语义、/api browser-trust fence 与 secure context（crypto.randomUUID）两个硬坑、tailscale serve 保留 Host 的实测、以及 tailscale cert 因账户未开 HTTPS Certificates 而失败的阻塞与恢复步骤。含 A/B/C 三方案与微信 bridge autoStart 双实例冲突处理。"
status: "active"
created_at: "2026-11-14T06:11:02.880Z"
updated_at: "2026-11-14T06:11:02.880Z"
content_hash: "3cb673810d0b9b7cbd968aa2514bf4216b6d30c60f3f581e268449aafc4e8067"
source_paths:
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/profiles/desktop/cordis.patch.yml"
session_ids:
  - "86432b42-0335-4918-9d24-df0d012fe4fa"
memory_body_ids:
  []
---

# 手机/网页端远程使用本机 dsh（2026-11-14）

> 结论先行：**"三端共用 goat 套餐"是网络接入问题，不是配置问题。** provider 由服务端 `profiles/*/cordis.patch.yml` → `goat-gateway` (`127.0.0.1:8788`) 决定，手机只要能连进 Web UI 就自动用同一份配置，无需在手机上配置模型。
> 真正的阻塞不在 dsh，而在 **Tailscale 账户没开 HTTPS Certificates**。

## 1. 本机 dsh 形态盘点（实测）

| 形态 | 状态 |
|---|---|
| desktop | Electron `DeepSeek Harness.exe`（console session）正在运行，占 daemon 端口 3535 |
| web | `dsh --profile web` 可用；组合配置里 `host: 127.0.0.1`；3080 当时**未监听** |
| headless | `dsh headless "task"` 可用 |
| 微信 bridge | `@lanbaolu/dsh-wechat-bridge@0.9.1` 已装进 `profiles/web`，daemon 监听 `127.0.0.1:3535`，`autoStart: true`，面板路由 count=17 仍正常注册 |

- 版本：`@deepseek-ai/dsh v0.2.1-rc.2`（高于 billion-context 测过的 v0.2.0-rc.2，压缩可能不稳）。
- 网络：Tailscale 1.104.2 在跑，本机 DNSName `node.tailc3af92.ts.net`，MagicDNS 开，peer 里只有 `node`(win) 与 `linux`（**没有手机节点**）。`serve` 初始无配置。

## 2. 三个实测硬约束（社区反复踩的同一批坑）

1. **`/api` browser-trust fence**：dsh 校验 Host/Origin，非绑定地址直接 403。
   - 证据：`dsh-web-app/lib/startup.js:67` → `trustedHosts: options.trustedHost ?? []`，即 `--trusted-host` 直接喂这个列表。
2. **`crypto.randomUUID` 只在 secure context 存在**：用 `http://<tailnet-ip>:3080`（纯 HTTP 非回环）打开时它是 `undefined`，**所有 RPC 抛错，会话与模型列表全空**。
   - 推论：`--host 0.0.0.0` / 裸 HTTP 这条路走不通，必须 HTTPS（或注入 polyfill，社区 `dsh-web-lan-access` 就是干这个）。
3. **`--host` 拒绝 wildcard**：`dsh web --help` 只接受"一个具体的本地 interface IPv4/IPv6 literal"。同时提供 `--public-url` / `--trusted-host`（可重复）/ `--tls-cert` + `--tls-key`。

## 3. `tailscale serve` 反代的实测行为（关键判据）

- `tailscale serve --http=80 http://127.0.0.1:3099` 起后，上游收到 **`Host=node.tailc3af92.ts.net`** ⇒ **serve 原样保留 Host，不改写成 127.0.0.1**。
- 因此 fence 会看到 tailnet 域名 ⇒ `--trusted-host node.tailc3af92.ts.net` 是**必须项**，不是可选项。
- 用 `http://<100.x-ip>/` 直连返回 `404 page not found` ⇒ serve 按**域名**路由，IP 直连进不来。
- 要经 `https://` 反代则需 tailnet TLS 证书。

## 4. 当前阻塞点（唯一需要人工的一步）

```
$ tailscale cert node.tailc3af92.ts.net
500 Internal Server Error: your Tailscale account does not support getting TLS certs
```
`tailscale status` 的 `CertDomains: None` 印证：**tailnet HTTPS 证书功能未启用**。
A 方案的 secure context（即 `randomUUID` 可用）完全依赖它。

恢复步骤：
1. https://login.tailscale.com/admin/dns → **HTTPS Certificates → Enable HTTPS**（MagicDNS 已开）。
2. 手机装 Tailscale app 并登录同一账号（否则 peers 里永远没有手机节点）。
3. 回来验证：`tailscale cert node.tailc3af92.ts.net` 能签发。

## 5. 三方案对比（当时给出的推荐：C 试手感 → B 拿完整 UI，A 作退路）

**A｜官方 flag + tailnet HTTPS（零插件）**
```powershell
tailscale cert node.tailc3af92.ts.net
dsh --profile web --no-open --port 3080 --trusted-host node.tailc3af92.ts.net --public-url https://node.tailc3af92.ts.net/
tailscale serve --bg --https=443 http://127.0.0.1:3080
```
链路：手机浏览器 → `https://node.tailc3af92.ts.net/` → tailscaled(443, 终止 TLS, Host 原样透传) → dsh web `127.0.0.1:3080` → goat-gateway `127.0.0.1:8788` → GOAT。
优点 0 依赖、TLS 由 Tailscale 签发（顺带消掉 `randomUUID` 坑）；缺点 域名难记、手机换网需开 Tailscale、fence 接受规则需实测（可能要带 `:443`）。

**B｜Tailscale + 单插件（最快见效）**
`dsh plugin --profile web add <插件>`。候选：`dsh-on-phone`（0.8.16，无 app/二维码/登录页，复用手势适配 UI）、`dsh-mobile-remote`（1.10.3，扫码配对 + RSA + 防爆破 + 工作区/终端）、`dsh-remote-access-proxy`（1.5.2，README 明确要求 DSH ≥ 0.2.1-rc.2，与本机版本最匹配）。代价：第三方代码权限等同本人，需实测兼容。

**C｜现成微信 bridge（成本 0，已可运行）**
手机微信 → 本机 agent，走微信服务器中转，不需 Tailscale/公网/装任何东西。缺点只有对话，无 UI、无工具卡片与审批。价值是**先验证"手机控制 dsh"是否真刚需**。

另有一类不走 mesh 的公网 relay 方案（bridge 主动连 relay、E2EE），代价是链路上多一台第三方中继。

## 6. 起 web 实例前必须处理的冲突

`profiles/desktop/cordis.patch.yml` 与 `profiles/web/cordis.patch.yml` **都开了 `dsh-wechat-bridge` 的 `autoStart: true`**（desktop 的 PID 正占 3535）。两个 bridge 抢同一 daemon ⇒ 同一条微信回两次。
处理：用 `--patch` overlay 关掉 web 侧 `autoStart`。注意 **patch 对 config 是整体 replace 语义**，必须写全 `dataDir / host / port / autoStart / provider / model / workingDirectory`，漏字段会丢。
（该文件注释里另有约定：`reasonix` 侧与 dsh 侧两套 gateway 同机会双响应，切换顺序是先停 reasonix 侧再开 autoStart。）

## 7. 待办（resume 时从这里接）

- [ ] 用户在 Tailscale admin 开 HTTPS Certificates；`tailscale cert` 通过
- [ ] 手机加入 tailnet，`tailscale status` 出现手机节点
- [ ] 起 web 实例（带 `--trusted-host` / `--public-url`）+ `tailscale serve --bg --https=443`
- [ ] 实测 fence 是否接受 `node.tailc3af92.ts.net:443` 形式；确认手机端 RPC 正常（session/模型列表非空）
- [ ] 验证前先处理 wechat-bridge `autoStart` 冲突

## 参考文档

- Linux 端 `dsh web` 3080 端口被 `dsh-tunnel` 抢占的定案（同为 web 起不来的排查路径）：`cda4736b-c1bd-438d-86e2-bc0d1ca68c3b`
- profile patch 整体替换语义的再次验证：`1aa1dbbc-cdba-4143-8542-1fea85a19b12`
