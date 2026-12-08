---
id: "35a8fdea-a09c-4b14-909e-31be5e4a68af"
title: "手机同一 WiFi 直连本机 dsh Web：局域网 HTTPS + 自签 CA 的落地过程与四个实测约束（2026-11-14）"
description: "2026-11-14 晚：用户手机不能翻墙且要求「同一 WiFi、打开网页即用」后，dsh Web 从 tailnet 方案切到局域网 HTTPS 的完整落地记录。含本地 CA/证书链生成、dsh tls.certFile 配置、证书链顺序导致的 key values mismatch、Windows curl schannel 对 IP SAN 自签证书 HTTP=000 的假阴性、tailscale serve 502 的 SYSTEM/CurrentUser 证书库根因、以及 watcher 改判据为 127.0.0.1:3080 存活与 .no-mobile-serve 暂停开关。配套前序文档 d70b9f7e。"
status: "active"
created_at: "2026-11-14T11:04:16.407Z"
updated_at: "2026-11-14T11:04:16.407Z"
content_hash: "33fd98c43e87f5337446e15e2eaf78c713c448fc52de34c65ebbf0859e46d259"
source_paths:
  - ".dsh/tools/dsh-mobile-serve-watch.py"
  - ".dsh/launch-web-tailnet.ps1"
  - ".dsh/certs/server-chain.crt"
  - ".dsh/logs/dsh-web-tailnet.out.log"
session_ids:
  - "0d7b79e0-0e3c-4333-a949-fee9fd735f4a"
memory_body_ids:
  []
---

# 手机同一 WiFi 直连本机 dsh Web：局域网 HTTPS 落地记录（2026-11-14 晚）

> 前序：[手机/网页端远程使用本机 dsh：三方案对比、三个实测硬约束与 Tailscale HTTPS 阻塞点](d70b9f7e-2ef1-4944-ba50-b9a4ed344087) 记录的是 tailnet 路线与阻塞。本文记录需求变更后的局域网路线及其可复用结论。

## 需求变更（用户原话要点）

- 手机**不能翻墙**，要求「同一 WiFi 下开通、最好直接打开一个网页就能用」。
- 据此判定：tailnet 的 Tailscale 客户端安装/登录（含 GitHub 下载、Play 商店、账号登录）不再是必经路径；改走**局域网 HTTPS 直连 `https://192.168.0.100:3080`**。Tailscale 变为可选备用通道。

## 最终可用形态

```
手机（同一 WiFi）浏览器 → https://192.168.0.100:3080/?token=<一次性 token>
                         → 证书警告「高级 → 继续前往」一次
                         → 完整 dsh Web UI（cookie 已种，之后免 token）
```

本机侧已验证：`TCP 192.168.0.100:3080 LISTENING`；无 cookie `GET /` → 401；带 token → 200 / 41410 B / `<title>DeepSeek Harness</title>`。

## 实施要点

1. **证书**：用 openssl（本机 `/ucrt64/bin/openssl`，OpenSSL 3.5.9）生成 `CN=dsh-local` 的本地 CA + server 证书，SAN 覆盖 `IP:192.168.0.100, IP:127.0.0.1, DNS:localhost, DNS:node.tailc3af92.ts.net`，文件放在 `~/.dsh/certs/`（`ca.crt` / `server-chain.crt` / `server.key`）。
2. **dsh 侧**：在 web profile 配置 `tls.certFile` / `tls.keyFile` 指向 server-chain.crt / server.key；启动失败会明确报 `webserver (required)` 未激活，可直接从 `~/.dsh/logs/startup-*.log` 定位。
3. **本机信任**：以 `certutil -user -addstore Root ca.crt` 把 CA 装进 **CurrentUser** 根库（会弹 UAC/确认框，属正常设计）。装后 python 不带 `-k` 即可 `verify=0`，即链验证通过。
4. **手机侧**：不装 CA 也能用，只需一次「高级 → 继续前往」；`isSecureContext` 仍为 true（这是 `crypto.randomUUID` 之类 API 可用的前提）。

## 四个实测约束（都是踩过才确认的）

1. **证书链顺序必须 leaf 在前、CA 在后。** 首次把 CA 拼在前面，dsh 直接起不来：`tls.certFile ... and tls.keyFile ... are not a usable certificate and key pair: error:05800074:x509 certificate routines::key values mismatch`。重排后 `pair ok`，正常监听。
2. **Windows 自带 curl（schannel）对「IP SAN 的自签证书」会握完手就不回 HTTP**：`HTTP=000`、`size=0`、无 `/tmp/lan.html`。这是**假阴性**，不是服务端故障 —— 换 python `urllib` 立刻得到正常的 401/200。**不要把 curl 当唯一判据**，至少用第二种客户端复核。
3. **`tailscale serve` 反代到自签 https 上游会 502，是因为账户上下文不同**：`tailscaled` 以 SYSTEM 运行，只读 `LocalMachine` 根库；CA 装在 `CurrentUser` 库它看不见，于是上游校验失败。修法只有把 CA 也装进 `LocalMachine`（需 UAC 提权、影响全机用户）。局域网路线不需要这一步，tailnet 留在 502 是已知且可接受的中间态。
4. **watcher 的判据应当是「端口活着」而不是「进程存在」。** 第一版按字面检测 `DeepSeek Harness.exe` 进程失败：受限 token 下 `Toolhelp32` 快照只枚举到 42 个进程，看不到桌面端。改为 5s 轮询 `127.0.0.1:3080`：不在就拉 web，实测 kill 后约 10s 自愈；拉起目标幂等（3080 已在则直接退出）。

## 运维开关与已知限制

- 自启链路：`~/.dsh/tools/dsh-mobile-serve-watch.py`（轮询/自愈）+ Startup 里的 `.vbs`（WScript 隐藏窗口 + `pythonw` 双保险，不闪黑框）+ `~/.dsh/launch-web-tailnet.ps1`（幂等拉起）。
- 暂停：创建 `~/.dsh/logs/.no-mobile-serve` 即停拉，删除恢复。
- watcher 以非管理员 `pythonw` 运行，调 `tailscale serve` 会被 `\\.\pipe\ProtectedPrefix\Administrators\Tailscale\tailscaled` 拒（`Access is denied`），所以它只负责拉 web；serve 配置靠 tailscaled 自身持久化，仅在配置丢失时才需提权重跑 `tailscale serve --bg --https=443 ...`。
- token 取值（不要写进文档/日志正文）：`grep -o "https://192.168.0.100:3080/?token=[^ ]*" ~/.dsh/logs/dsh-web-tailnet.out.log | tail -1`。

## 待确认

- 用户尚未在手机上完成首次打开；若失败按「超时→防火墙/3080」「白屏→secure context」「登录不了→token 过期重取」三路排查。
- 是否把 CA 提权装进 `LocalMachine` 以救活 tailnet 502，用户未定。
