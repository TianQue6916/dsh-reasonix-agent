---
id: "c82e575c-3a6a-48c7-9e9b-7c3979a65445"
title: "跨机双向 dsh web 访问机制定案：token 不绑 authority / loopback 免 trusted-host，与 Windows 侧 port:0 端口漂移病根（2026-11-17）"
description: "2026-11-17 Linux(TianQue)↔Windows(27063) 双向控制方案实测：跨机隧道 3089→Windows 8584 用本地 token 拿到 200，证明无需 --trusted-host；病根是 Windows profiles/desktop/cordis.patch.yml 的 port: 0 导致端口漂移、dsh-tunnel 仍指 -L 3082→Windows 3080 死端口；含三处不对齐与修复顺序（W1 固定 8584 / W2 另起常驻）、双开 storages 风险更正与 429 副作用。用户尚未选定 W1/W2。"
status: "active"
created_at: "2026-11-17T10:22:59.680Z"
updated_at: "2026-11-17T10:22:59.680Z"
content_hash: "9cb59b70155dc9e129e105f57fb054f3826f2656922f6c5c27e8a2e55bccbf56"
source_paths:
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/logs/host-stdio.log"
  - ".config/systemd/user/dsh-tunnel.service"
  - ".dsh/plans/session-cb36a56f-7a6c-4d17-9243-261e14cb906e.md"
session_ids:
  - "3ca3df02-4c7d-494c-b91d-7ac1ba383032"
memory_body_ids:
  []
---

# 跨机双向 dsh web：机制证据、端口病根、待定方案

场景：Windows 主机（27063 / 192.168.243.1）与 Linux 主机（tianque）各跑 dsh。用户目标分工是 **Linux 的 3080 → 远程控制 Windows 的 GUI，Linux 的 3081 → 本地 Linux 实例**（附带用途）。本文只记录有证据的部分；W1/W2 方案在本文写作时**用户尚未选定**。

关联文档：
- `cda4736b-c1bd-438d-86e2-bc0d1ca68c3b`（dsh-tunnel 抢 3080 的第一根因与 3081 修复）
- `8e950ea0-dbca-4fec-812f-0e222e53d92f`（2026-11-17 P1：取消 dsh-web 自启、dsh-local-gui 改法、dsh-tunnel 3082 死端口待办）
- `5cdda134-a2ba-4976-880e-893c9c31dd5d`（PATH 命中 node22 旧安装、3080/3081/3082 分工）

## 1. 可行性：跨机 + 跨端口号访问确实通（实测）

在 Linux 上临时起 `ssh -L 3089:127.0.0.1:8584 27063@192.168.243.1`，用 **Windows 当前实例的 token** 访问：

- `curl http://127.0.0.1:3089/` → `401`（无 token 仍拒，不是裸奔）
- `curl "http://127.0.0.1:3089/?token=<windows-token>"` → `http=200 bytes=43574`，`<title>DeepSeek Harness</title>`
- 返回的 cookie 名是 `dsh-auth-<base64url(sha256("127.0.0.1:3089"))>`，即**按本次请求的 authority 现签**的新 cookie

探针隧道已清理（3089 已关），Linux 侧 3080 上的本地实例始终未被动到。

## 2. 三个支撑机制（代码依据，可复核）

文件均为 Linux 安装路径下的 `@deepseek-ai/dsh/node_modules/...`：

| 机制 | 位置 | 语义 |
|---|---|---|
| token 只做值比较、不绑 authority | `dsh-client-connection/lib/index.js`：`tokenMatches(tokens.join(""), this.launchToken)` | 把 A 机的 token 用在 B 机的本地映射端口上，服务端照认 |
| cookie 按**请求** authority 现签 | 同文件 `cookieName(authority)` = `"dsh-auth-" + base64url(sha256(authority))`；cookie 载荷含 `authority` 字段 | 不需要「cookie 名对得上」；映射到 3080/3089/任意端口都发新 cookie |
| loopback 免 Host/Origin fence | 同文件 `isTrustedApiRequest`：`if (!isLoopbackHostname(hostUrl.hostname) && !isTrustedAuthority(...) && !isBindAddressAuthority(...)) return false` | Host 是 `127.0.0.1:<任意端口>` 直接放行，**不需要 `--trusted-host`**；`trustedHosts` 只对非 loopback authority 生效 |

配套 CLI 语义（`dsh-web-app/lib/startup.js`）：`--host` 只接受一个具体 IPv4/IPv6 字面量（拒绝 wildcard）；`--public-url` 只影响打印/打开/运行时上下文里的 URL，**不授予信任**；`--trusted-host <authority...>` 才是给 `/api` browser-trust fence 追加 authority。

补充实测：伪造 `Host: 127.0.0.1:3082` / `Host: 127.0.0.1:3080` 访问裸 3080，均返回 `401` + `dsh web authentication required`——说明 loopback 放行的是 fence，不是鉴权。

## 3. 现状三处不对齐

1. **Linux 3080 是本地实例，不是隧道**：pid 1004955（用户 17:42 手敲 `node /home/tianque/.local/bin/dsh web`，无 `--port`，ppid 为终端 shell）。隧道另在 3082。
2. **dsh-tunnel 目标写错**：unit 内为 `-L 3082:127.0.0.1:3080 27063@192.168.243.1`，指向 Windows 的 **3080**；而 Windows 上只有 **8584** 在听（`netstat`：`127.0.0.1:8584 LISTENING 14236`）。这条隧道当前转发到死端口，连上去会挂住。这也是 P1 文档里挂着的同一条待办。
3. **病根：Windows 侧端口不固定**。`~/.dsh/profiles/desktop/cordis.patch.yml:2096-2097`：

```yaml
    host: 127.0.0.1
    port: 0
```

`port: 0` = 让 OS 每次随机挑空闲端口。证据：`.dsh/logs/host-stdio.log` 里先后出现 `127.0.0.1:8985` 与 `127.0.0.1:8584`（token 各不同，每次启动都换）。所以任何「隧道写死一个 Windows 端口」的做法迟早失效——不是某行写错，是目标本身在漂。

## 4. 落地顺序（方案未定，二选一）

顺序不能颠倒：固定 Windows 端口 → 改隧道 → 挪 Linux 本地实例。

| | 做法 | 收益 | 代价 |
|---|---|---|---|
| **W1**（推荐过） | 改 `profiles/desktop/cordis.patch.yml:2097` 的 `port: 0` → `port: 8584` | 零新进程，Electron 就在 8584（当前 GUI 恰在此） | 该文件可能被 app 重写，需重启验证一次 |
| **W2** | Windows 上另跑 `dsh web --port 8584` 常驻，隧道指它 | 端口绝对可控，与 GUI 解耦 | 多一套 ~600MB 进程；与 Electron 共享 `~/.dsh`（同机双开风险面） |

第二步（Linux 侧）：`sed -i 's|-L 3082:127.0.0.1:3080|-L 3080:127.0.0.1:8584|' ~/.config/systemd/user/dsh-tunnel.service` 后 `daemon-reload && restart`；同时把本地实例从 3080 挪到 3081（`dsh-local-gui` 的 `PORT="${DSH_PORT:-3080}"` 改 3081），否则隧道与本地实例抢 3080。

第三步（token 自动取）：Windows token 落在 `~/.dsh/logs/host-stdio.log`，重启即变：
`grep -ao "http://127.0.0.1:8584/?token=[A-Za-z0-9_-]*" ~/.dsh/logs/host-stdio.log | tail -1`。Linux 侧要「点图标直接开 Windows 窗口」得写 wrapper（ssh 过去取最新 token 再拼 URL），不做就只能手贴。

## 5. 双开的真实代价（区分实测/未验证）

实测：两个 node 主进程各约 **530–590MB RSS**；`billion-context` **硬绑 `127.0.0.1:18788`，只有先起的实例能起来**，第二个实例的 bili 静默失败 ⇒ 第二窗口大概率没有「已消费对话段压缩」这层；每实例各自一套 `webServer` 依赖链。

更正上一轮的说法：**「共享 storages 互相覆盖」只适用于同一台机器两个实例共用 `~/.dsh`**。跨机（Linux 本地 + Windows 远程）各自写自己的 `~/.dsh`，天然隔离，不必担心。真要同机完全隔离，正路是换 home：`DSH_HOME=~/.dsh-3081 dsh web --port 3081`（需另备 profiles/node_modules，成本高）。

副作用：两实例共用同一 DeepSeek key 和同一 `ds-harness-remote` deviceId，服务端看到两路并发；Linux 日志出现过 `[ds-harness-remote] server control connection failed {"code":"RATE_LIMITED","status":429}`，双开会让这类 429 变密，不致命。

## 6. 结论

- 架构可行且**已实测**：不需要 `--trusted-host`、不需要改认证配置，只要能隧道到 + 拿到 token。
- 现有问题全部是端口/配置对齐，不是架构问题；病根是 Windows 的 `port: 0`。
- 待用户回 `W1` / `W2` 后才动手改 Windows 配置。
