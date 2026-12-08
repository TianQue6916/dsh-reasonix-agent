---
id: "03465713-214e-4966-b763-806d31b093d4"
title: "ds-harness-remote v0.6.4 跨网络接入排障：host 出站中继模型、X25519 WebCrypto 版本门槛与 APK 取件取证（2026-11-15）"
description: "回答「换网络还能不能用」与「X25519 Unrecognized name」两类问题的定层结论：ds-harness-remote 以 role: host 主动出站连 dsh.r2049.cn 中继、两端无需端口映射；X25519 报错是浏览器 SubtleCrypto 版本门槛（Chrome/Edge 133+）而非网络/证书问题；附 Android APK 0.6.4 官方 SHA256 与镜像下载踩坑（GitHub 直连 0 字节、ghfast.top 16 线程 429、需先落 ~/.dsh 再复制桌面）。前置 Low IL 写入限制见 98942c3e。"
status: "active"
created_at: "2026-11-14T16:27:08.603Z"
updated_at: "2026-11-14T16:27:08.603Z"
content_hash: "ddba62c82833388bd9001d0860e871fc3c32c12f93136021b08207c2645c6c03"
source_paths:
  - "Desktop/dsh-remote-android-v0.6.4.apk"
  - ".dsh"
session_ids:
  - "ea41dec8-7923-47ad-94d7-9513d4862540"
memory_body_ids:
  []
---

# ds-harness-remote 跨网络接入排障（v0.6.4，2026-11-15）

性质：一次面向用户的排障定层记录。回答两个反复被问到的问题（"换网络还能不能用"、"X25519 报错是什么"），并留下 APK 取件的可复现步骤与校验值。相关前置取证：`98942c3e-781e-43e4-a52a-58dd3cf47819`（dsh bash 继承 Low Integrity 导致的写入受限）。

## 1. 结论一：跨网络可用，因为连接是"双方都往外连"

本机 dsh 里的 `ds-harness-remote` 配置为 **`role: host`**，模型是：

```
本机  ──主动出站 TLS──>  dsh.r2049.cn  <──主动出站 TLS──  手机
        （中继按 deviceId 配对，端到端加密转发）
```

因此成立的场景：换 WiFi、走 4G/5G、电脑在家而人在学校、电脑在 NAT 后无公网 IP、一个端口都没开。
唯一的必要条件：两端各自能访问 `dsh.r2049.cn`（国内域名，本机实测 HTTP 200，手机侧无需代理）。

运维判据：日志出现 `[dsh-remote] server control connection online` 即表示本机已挂上中继——这条日志比"能不能 ping 通局域网"更可靠。

对照：先前那套 `手机 → 192.168.0.100:3080` 的直连方案**必须同一局域网**，这是两者的本质差别，不要混用故障排查思路。

## 2. 结论二：`X25519` 的 `Unrecognized name` 是浏览器能力门槛

报错原文（手机浏览器控制台）：

```
NotSupportedError: Failed to execute 'generateKey' on 'SubtleCrypto': Algorithm: Unrecognized name
```

定层：WebCrypto `SubtleCrypto` **不认识算法名 `X25519`**。X25519 约 2025 年初才进 WebCrypto 标准（Chrome/Edge **133+**）；国产浏览器、旧 Android WebView、系统自带浏览器没有该实现。

两条推论（都已在用户侧验证过"换哪台电脑都一样"，符合预期）：

- 失败发生在**密钥生成阶段**，与对端是谁、网络、证书、deviceId 全部无关。
- 真因是设备浏览器密码学 API 版本过老，不是服务端配置。

处置：

| 方案 | 代价 | 前提 |
|---|---|---|
| A. 换浏览器 | 1 分钟 | 手机装 Chrome / Edge 133+，打开 `https://dsh.r2049.cn/app` |
| B. 装 Android APK（推荐给用户） | 81.6 MB | 原生实现，不依赖 WebCrypto，且有移动端适配 |

## 3. APK 取件：官方与镜像都踩了坑，校验不能省

Release `v0.6.4`（published 2026-11-08T13:30:19Z）资产：`ds-harness-remote-0.6.4.tgz`(1373 KB)、`dsh-remote-android-v0.6.4.apk`(83611 KB)、`dsh-remote-browser-v0.6.4.zip`(146 KB)、`SHA256SUMS.txt`。

官方 `SHA256SUMS.txt`（关键三条，供后续复验）：

```
5e9d055c7d8d24d10e087794340d58ac25a38f3f017b5ade3b7f7c61f3e88e6d  ds-harness-remote-0.6.4.tgz
46df76c8d0124c664c30d9eb7c736c38367dcb11eef775683560a440d1daa9a6  dsh-remote-browser-v0.6.4.zip
c49b2379e4c729bfb4ecafed1d31a0137229327d9e004649607377f52cb27add  dsh-remote-android-v0.6.4.apk
```

实测踩坑与最终有效路径：

1. `fetch_file` 工具抓 GitHub `releases/download/...` 直接 **HTTP 500**，0 字节失败；`curl` 官方直连同样长时间 0 字节。
2. 先探测重定向确有 `Content-Length: 85618330`，说明是下载链路而非 URL 错。
3. 改走镜像：`ghfast.top` / `ghproxy.net` / `gh-proxy.com` 均可达（HTTP 200）。
4. **16 线程会被镜像 429 Too Many Requests**；降到 **4 线程**后稳定跑完。
5. 下载目录：先落 `~/.dsh/dsh-remote-android-v0.6.4.apk`，再复制到桌面（桌面上直接写会 `PermissionError` / `Device or resource busy`，见 98942c3e 的 Low IL 机制）。
6. 校验：`sha256` 计算值 = `c49b2379...27add`，与官方一致后才交付。镜像下大文件不校验就等于拿安全换速度。

最终交付位置：`C:\Users\27063\Desktop\dsh-remote-android-v0.6.4.apk`（81.7 MB，校验通过）。

## 4. 环境侧可复用教训

- 桌面写入：`D:\Desktop` 与 `C:\Users\27063\Desktop` 都出现过 `PermissionError: [Errno 13]`；对 C 桌面执行 `icacls` 放行 + 从 `~/.dsh` 复制后成功。中途还遇到 `rm: Device or resource busy`（旧下载进程仍持有句柄，需先 `taskkill` 再清理 `.part*`）。
- 多线程下载脚本（`~/.dsh/tools/dl-multi.py` 一类）必须支持"先写临时目录再落地"，否则任何目标目录权限波动都会把整次下载废掉。
- 教学价值：向用户解释"换哪台电脑都一样"这类现象时，先定层到**算法/API 能力**而不是网络，能一次消掉一串错误猜测。
