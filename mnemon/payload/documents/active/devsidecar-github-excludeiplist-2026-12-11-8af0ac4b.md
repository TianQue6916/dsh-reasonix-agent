---
id: "8af0ac4b-59d9-4392-8b3e-a9811231eb55"
title: "DevSidecar GitHub 优选失效的根因（excludeIpList 劫持）与双机修复流程（2026-12-11 实测）"
description: "2026-12-11 双机实测：GitHub 卡顿的根因是 config.json 的 proxy.excludeIpList 把 github 域名整段踢出代理管线，导致 preSetIpList/speedTest 根本没有生效机会；含 Windows 与 Linux 的改法、IP 吞吐测试判据（size_download 而非 http_code）、两台机器 IP 表不可互抄、Windows explorer-shell 启动与 Linux Wayland+Xwayland 启动的真实命令，以及 gsettings=manual 无 autostart 的断网风险。修正 2567d829 的旧结论。"
status: "active"
created_at: "2026-12-10T18:23:57.906Z"
updated_at: "2026-12-10T18:23:57.906Z"
content_hash: "65b8669dc98664ea973143318fd6f40559a40b94d9b413f8ad8c70de1e118ae8"
source_paths:
  - ".dsh/memory/global/dev-sidecar-github-优选失效-20261211.md"
  - ".dev-sidecar/config.json"
session_ids:
  - "29779f07-f928-4d2f-96fa-92f959b35a1d"
memory_body_ids:
  []
---

# DevSidecar GitHub 优选失效：根因与双机修复（2026-12-11）

关联并**修正** `2567d829-0938-4813-812f-97e1f18e854b`（2026-12-03 夜「preSetIpList 对 GitHub 主站无效」）。那次否证的成立前提是 GitHub 域名被 `proxy.excludeIpList` 整段排除在代理管线之外 —— 请求根本没进 fakeServer，`preSetIpList` / `dns.speedTest` 连执行机会都没有。删掉 excludeIpList 后，同一份机制在 Windows 与 Linux 上都实测生效。也关联 `6dfd342d-bde8-4c2c-bb9d-16d460829f28`（把优选收敛进 preSetIpList 的起因）与 `432c4d86-34ad-422b-9f56-2c0ec8a4e11f`（同类的分层定位法）。

## 根因链（Windows，按影响排序）

配置文件 `C:/Users/27063/.dev-sidecar/config.json`，备份 `config.json.bak-20261211-015839`：

1. **`proxy.excludeIpList` 13 条 github 条目** ——真正根因。命中即走直连，绕开整个加速管线。
2. `server.intercepts` 里 5 个 `null` 覆盖（github.com / api / githubassets / opengraph / gist），压掉了 `remote_config.json5` 的加速规则。
3. `dns.providers.local.server: 127.0.0.1` → 每次解析等 5 秒、测速拿不到候选；改 `223.5.5.5`。
4. `dns.familyMapping` 缺 github 条目 → 撞 `ENETUNREACH 2606:50c0:...`（IPv6 优先）；补 `github.githubassets.com` / `github.com` / `*.github.com` → `"4"`。
5. `preSetIpList["github.com"]` 里 13 个 IP 全 `true`（含大量不通的），收敛为单个实测可传的 IP。

修复后日志应出现 `use alive ip from dns '预设IP': <ip>`，这是"IP 替换环节真正接上了"的判据；修复前该行只出现在 SNI 改写路径上。

## 判据：只看 http_code 会误判

8 个候选 IP 里 7 个 `connect` 200–300ms 就成功，但 `size_download=0`、15 秒超时 —— TCP 握手过了，带 `github.com` SNI 的 TLS ClientHello 被掐。唯一可靠测法：

```
curl -r 0-409599 --resolve github.com:443:<ip> -o /dev/null \
  -w '%{http_code} %{size_download} %{speed_download}\n' https://github.com/
```

看 `size_download` / `speed_download`，不看 `http_code`。本会话曾据此先得出"八个 IP 全是好的"的错误结论。

## 两台机器的 IP 表不可互抄（同一时刻、同一份候选列表）

| | Windows（出口经 RNDIS 热点） | Linux（经 2.5GbE 直连 + NAT） |
|---|---|---|
| 能传数据 | 1/8（`20.26.156.215`，150KB/s） | 8/9（最快 `140.82.116.4` 242KB/s） |
| 其余表现 | connect 快但 0 字节、15s 超时 | 正常 |

结论：优选是**设备特定**的，必须每台机各自跑吞吐测试；把 Windows 的收敛结果 rsync 过去等于把病换个地方制造。

## Linux 侧（`/home/tianque/.dev-sidecar/config.json`，备份 `config.json.bak-20261211-021545`）

修复前它**根本没在跑**：无进程、无 6916/31181 监听、无 systemd unit、`gsettings get org.gnome.system.proxy mode` = `'none'`，GitHub 裸奔 10.84s（`getent hosts github.com` 首个返回 `20.205.243.166`，9 个候选里唯一不通的）。

改动与 Windows 同构，但有一处差异：`dns.speedTest.enabled` 由 `false` → `true`（Windows 那份本来就是开的）。

启动（Wayland 会话，直接 `DISPLAY=:0` 会 `Missing X server or $DISPLAY`，必须借 Xwayland 的 Xauthority）：

```sh
cd /opt/dev-sidecar
AUTH=$(ls /run/user/1000/.mutter-Xwaylandauth.* | head -1)
setsid nohup env DISPLAY=:0 XAUTHORITY=$AUTH XDG_RUNTIME_DIR=/run/user/1000 \
  XDG_SESSION_TYPE=wayland DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus \
  ./dev-sidecar-gui > /tmp/ds-start.log 2>&1 < /dev/null &
```

## 验收（走代理）

- Windows 31181：github.com 200 ×4，1.05–1.41s，完整 539KB；raw 200/2.24s；api 200/0.56s。
- Linux 6916：github.com 200 ×3，1.10/1.40/3.36s，539KB；raw 200/1.31s；api 200/0.84s。`gsettings` 已 `manual`，http/https 均指 `127.0.0.1:6916`。

## 操作坑

- **Windows 从 agent 会话 `Start-Process` 拉 `dev-sidecar.exe` 会秒退**（无进程、无日志、无 stdout）；必须走桌面 Shell（explorer-shell）。重启前先 `ProxyEnable=0` 并删 `~/.dev-sidecar/dev-sidecar.lock` 目录，否则短暂断网。
- **Linux 无 systemd unit / 无 autostart，但 gsettings 已被改成 `manual`** ⇒ 下次重启 DS 不在而代理仍指向 6916，等于整机断网。恢复单行：`gsettings set org.gnome.system.proxy mode none`；或加 `~/.config/autostart/dev-sidecar.desktop` 登录自启。
- 优选只活在 DS 进程内：`dns.speedTest`（约每 5 分钟测速）+ `preSetIpList` 的 IP 替换；**不写 hosts、不改系统 DNS**（7000 行日志里 `setHosts|writeHosts` 命中 0 次）。DS 关掉即退回系统 DNS 直连，副作用不带残留。
- `github.githubassets.com` 偶发 500/404，属镜像节点问题，与主站链路无关；症状是页面主体快但图标/头像空白，需单独处理。
