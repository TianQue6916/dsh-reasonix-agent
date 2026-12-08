---
id: "12c30954-b3b9-4313-a61c-baaf04a590c3"
title: "手机不装 CA 时的 dsh Web 局域网访问：纯 HTTP + randomUUID polyfill 路线与插件不兼容实测（2026-11-14）"
description: "2026-11-14 晚定案：用户手机无法安装 CA ⇒ 放弃自签 HTTPS，改走「纯 HTTP + crypto.randomUUID polyfill」。记录 dsh-web-lan-access@1.3.2 与 dsh 0.2.1-rc.2 的两处不兼容（webserver 拒绝 0.0.0.0、connection 行表达式缺 inject）、改用 dsh-lan-bridge@0.2.1 + 用户层 cordis.patch.yml 覆盖具体网卡地址的可用配置与验证结果。前序见 35a8fdea / d70b9f7e。"
status: "active"
created_at: "2026-11-14T12:14:54.898Z"
updated_at: "2026-11-14T12:14:54.898Z"
content_hash: "6f21f0c38d203dfc78e0f552dd0ffaa5f0e67141689aaef4be81494479566632"
source_paths:
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/profiles/web/node_modules/dsh-lan-bridge"
  - ".dsh/launch-web-tailnet.ps1"
  - ".dsh/tools/dsh-mobile-serve-watch.py"
  - ".dsh/logs/dsh-web-tailnet.out.log"
session_ids:
  - "7caf5780-c4c6-4767-ba46-72a5cd10471a"
memory_body_ids:
  []
---

# 手机不装 CA 时的 dsh Web 局域网访问（2026-11-14 晚定案）

> 前序：
> - [手机同一 WiFi 直连本机 dsh Web：局域网 HTTPS + 自签 CA 的落地过程与四个实测约束](35a8fdea-a09c-4b14-909e-31be5e4a68af) —— 自签 CA 路线的完整过程，本文件是它被否决后的替代方案
> - [手机/网页端远程使用本机 dsh：三方案对比与 Tailscale HTTPS 阻塞点](d70b9f7e-2ef1-4944-ba50-b9a4ed344087)

## 触发点

用户明确表示**手机装不了 CA 证书**（"我装不了CA，你看着办吧，注意社区经验"）。
自签 HTTPS 路线因此作废：每次访问都会弹证书警告，且不可信站点上 cookie / secure context 行为不可靠。

## 社区结论：正确解法是 HTTP + polyfill，不是自签 HTTPS

官方 Discussion [#514](https://github.com/deepseek-ai/deepseek-harness/discussions/514)、[#3443](https://github.com/deepseek-ai/deepseek-harness/discussions/3443) 处理的是同一个问题：
- 纯 HTTP 下浏览器不是 secure context，`crypto.randomUUID` 不存在 → Web 前端直接白屏/报错；
- 补法是在页面加载早期注入 `crypto.randomUUID` polyfill，而不是上 HTTPS。

因此判定顺序应是：**先 polyfill，再谈证书**。

## 插件不兼容实测（关键教训）

`dsh-web-lan-access@1.3.2` 与 **dsh 0.2.1-rc.2 不兼容**，两处独立失败：

1. 它的 bundle patch 把 webserver 配成 `host: '0.0.0.0'`，新版 `@deepseek-ai/dsh-host-webserver` 直接拒绝并 startup failed：
   ```
   webserver: host "0.0.0.0" is an unspecified (wildcard) address, which is not supported:
   binding every interface would expose remote code execution to the network;
   bind one concrete IPv4 or IPv6 address of a local interface instead
   ```
   （错误点：`@deepseek-ai/dsh-host-webserver/lib/index.js:255`）
2. 它改写的 `connection` 行表达式报 `cannot get property "webRuntime" without inject`（该行缺少 `inject`），导致 `connection` 这个 required 插件不激活。

**并且 `--host 192.168.0.100` 这类 CLI flag 覆盖不了插件的 bind host**：bundle patch 层在 CLI 之后应用，后写者胜。

## 实际可用配置

改用只注入 polyfill、不碰绑定地址的 `dsh-lan-bridge@0.2.1`（`profiles/web` 里 `dsh-lan-bridge` + `bin/dsh-bridge.cjs`、`dsh/index.js`），再由**用户层 patch** 收窄绑定地址：

`C:\Users\27063\.dsh\profiles\web\cordis.patch.yml` 末尾：

```yaml
# === [2026-11-14] 覆盖 dsh-web-lan-access 的 0.0.0.0 绑定 ===
# 用户层 patch 在 bundle 之后应用 ⇒ 这里把 host 收敛成具体网卡地址，polyfill 与 fence 仍由插件提供。
# replace 语义 ⇒ config 必须写全（照 dump-config 抄）。
- id: webserver
  name: '@deepseek-ai/dsh-host-webserver'
  config:
    host: 192.168.0.100
    port: !!js ctx.webStartup.port ?? 3080
    compression: gzip
    compressionLevel: 1
    compressionThresholdBytes: 1024
```

要点：
- **`replace` 语义 ⇒ config 必须写全**，不能用 `--dump-config` 之外的精简块，否则会丢掉 compression 等字段（漏写时表现为启动失败/异常，需回查 dump-config）。
- 先用 `--dump-config` 确认覆盖生效，再起服务。
- 绑定具体网卡地址后 `/api` trust fence 仍需覆盖 LAN IP 来源，polyfill 插件负责；`connection` 行不要再被第三方 patch 触碰。

## 验证结果（20:07）

```
TCP  192.168.0.100:3080   LISTENING  (pid 4980)
无 token 访问 → HTTP 401
```

- 401 说明 launch token 校验生效（`dsh-auth-*` cookie，`HttpOnly; SameSite=Strict`，HTTP 下不带 `Secure`）。
- 状态入口形如 `http://192.168.0.100:3080/?token=<launch-token>`；**token 是一次性/短时凭据，不要写进文档或截图外传**。
- 提醒：harness web UI 除 launch token 外**没有真正的认证**，绑到 LAN 地址等于把 RCE 暴露给同网段，只能在可信网络用。

## 排查方法（下次遇到白屏/401 先分流）

- 手机显示 `reopen the URL printed by dsh web` ⇒ token 未被消费（地址栏丢了 `?token=`，或被 `https://` 改写）。
- 手机白屏/JS 报错 ⇒ polyfill 未生效（插件没挂上，或页面在 polyfill 之前跑了）。
- `curl` 无 token 得 401 属正常；有 token 仍 403 ⇒ `/api` trust fence 没覆盖该来源 IP。
- 动手前先确认监听与进程，再改配置：`netstat -ano | findstr 3080`。

## 相关路径

- `C:\Users\27063\.dsh\profiles\web\cordis.patch.yml`（用户层覆盖）
- `C:\Users\27063\.dsh\profiles\web\node_modules\dsh-lan-bridge\`（polyfill 插件，0.2.1）
- `C:\Users\27063\.dsh\launch-web-tailnet.ps1`（拉起脚本，38 行；`--patch` 指向 `web-no-wechat.yml`）
- `C:\Users\27063\.dsh\tools\dsh-mobile-serve-watch.py`（探活/自动拉起，暂停标志 `.dsh/logs/.no-mobile-serve`；20:07 起探活地址已修正并重启）
- 日志：`C:\Users\27063\.dsh\logs\dsh-web-tailnet.out.log`
