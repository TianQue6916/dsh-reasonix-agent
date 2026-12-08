---
id: "baa65763-a8a8-428a-b1e3-5bc07e39532f"
title: "Linux 天阙 GitHub 写权限迁移：deploy key → 账号 key、ssh.github.com:443 keyscan 坑、gh CLI OAuth 被 DevSidecar 拦（2026-11-24）"
description: "2026-11-24 把 Linux 天阙的 GitHub 认证从 deploy key（只读）迁到账号 key（可写）：ssh.github.com:443 配置、keyscan 必须带 -t 类型、用公开 API 核对 key 是否已加、gh CLI 安装位置与 OAuth 被 DevSidecar 拦的结论。"
status: "active"
created_at: "2026-11-23T17:36:21.357Z"
updated_at: "2026-11-23T17:36:21.357Z"
content_hash: "242c84fc2ac3c8149f4e8b40f0fdbc1261410112f7218ffe6eb7ad9922c2e066"
source_paths:
  - ".ssh/config"
  - ".dsh/tools/gh/bin/gh.exe"
session_ids:
  - "18b00d0e-c7ae-4ca6-b692-f99083b663b7"
memory_body_ids:
  []
---

# Linux 天阙 GitHub 写权限迁移（2026-11-24）

**性质**：跨机认证排查 + 已落地配置变更。涉及 Linux TianQue（`linux-tianque`，id_ed25519 体系）与 Windows 侧的 `gh` CLI 安装尝试。

## 目标与结果

Linux 侧原本用 deploy key（仓库级、只读），导致 12 个课程仓无法 `git push`。改为**账号级 SSH key** 后写权限打通。

判据（关键，可复用）：

| `ssh -T git@github.com` 返回 | 含义 |
|---|---|
| `Hi <account>! You've successfully authenticated...` | 账号 key，可写 |
| `Hi <owner>/<repo>!` / 含 `inbox` | deploy key，只读、仅该仓 |

## 已落地配置

`~/.ssh/config` 的 github 段（Linux 侧）：

```
Host github.com
    HostName ssh.github.com
    Port 443
    User git
    IdentityFile ~/.ssh/id_ed25519_account
    IdentitiesOnly yes
```

- 走 `ssh.github.com:443` 是为绕开 22 端口封锁 / 代理干扰。
- 改前的原 config 备份在 `~/.ssh/config.bak-20261124-012032-pre-account-key`。
- 原 deploy key（`id_ed25519`）保留未动，供其他用途。

## 两个踩坑

**① `Host key verification failed`**

改用 `HostName ssh.github.com` + `Port 443` 后 known_hosts 无记录。`ssh-keyscan -p 443 ssh.github.com` 只回了注释行
（`# ssh.github.com:443 SSH-2.0-<banner>`），**没有拿到 host key**。必须显式指定类型：
`ssh-keyscan -p 443 -t ed25519,rsa,ecdsa ssh.github.com`，才会输出三行真实 key 并写入 known_hosts。

**② 「加了但测不通」= 测早了**

`ssh -T` 在 01:27:03 失败，GitHub 侧 key 的 `created_at` 是 `2026-11-23T17:27:28Z`（本地 01:27:28），**差 25 秒**。
`ssh -vT` 显示 `Offering public key: ... ED25519 SHA256:DmrIsiwl... explicit` 后仍 `Permission denied (publickey)` ——
这时的正确解读是「GitHub 还没收录这把 key」，而不是 key 配错。

**免认证的核对手段**（比反复 `ssh -T` 快）：

```
GET https://api.github.com/users/<login>/keys
```

返回每把 key 的 `id` / `key` / `created_at` / `last_used`。比对 `key` 前缀与创建时间即可确认「用户到底点没点 Add」。
本机实测：新增项 `id=170871682`，`ssh-ed25519 AAAA…3Btz`，`created_at 2026-11-23T17:27:28Z`，`last_used: null`。

## gh CLI（Windows 侧，暂不可用）

- `winget search gh`：源失败、无匹配包 ⇒ 改从 GitHub releases 直下 zip（14.5 MB，并行 17 分片，147 s）。
- 解压到 `C:\Users\27063\.dsh\tools\gh\bin\gh.exe`，`gh version 2.105.0 (2026-11-17)` 可执行。
- **OAuth 走不通**：`gh auth login --web --hostname github.com --git-protocol ssh` 报
  `failed to authenticate via web browser: The request failed to be processed, please try again (request_failed)`
  —— 判断为 DevSidecar 拦截 `POST api.github.com/login/device`（GET `api.github.com` 正常，POST 被拦）。见 `d2e14e8f-541d-4806-ae16-199a5560110c`（DevSidecar 破坏 GitHub 流）与 `d86480c4-08b7-4648-9a94-ffd991c7077b`。
- 结论：gh 二进制可留，但在解决 device flow 拦截前不要指望它做认证/建仓。

## 风险与边界

- `IdentitiesOnly yes` 把 github.com 钉死到单把 key：**公钥未添加到账号前，该机所有 github 操作都会认证失败**，包括 git-sync 守护的 fetch。改完要尽快完成 GitHub 侧 Add。
- 12 仓循环 `git push` 中 `Computer-Networking-CS144` 报 `Note about fast-forwards` —— 是**本地落后于远端**、需先 `git pull`，不是权限问题；其余仓未逐一跑（循环写法有问题），但 key/账号/remote 三要素相同，单仓 `git push --dry-run` → `Everything up-to-date` 即证写权限。
- 浏览器自动化路径在本机全断（`browserLane.browsers: []`、Firefox 页面在独立 compositor 致 UIA 只见标题栏、`printwindow` 抓静态帧），加公钥这一步只能人工 Ctrl+V。
