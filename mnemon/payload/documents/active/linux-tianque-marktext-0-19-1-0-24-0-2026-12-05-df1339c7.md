---
id: "df1339c7-ede6-4749-b2fc-8e7a84ec466a"
title: "Linux TianQue 上 MarkText 0.19.1 → 0.24.0 升级与本地链接能力验证（2026-12-05）"
description: "2026-12-05 在 Linux TianQue(X1C7) 把 MarkText 0.19.1 升到 0.24.0 的完整过程：deb/sha256、dpkg 安装与验证、asar 代码级取证（resolveLocalLinkTarget 0→17、SCROLL_TO_ANCHOR 0→4）、Electron 45 + Node 24 内置、pkill 后 SingletonLock 残留导致新进程退出的坑、Wayland 必须加 --ozone-platform=wayland、无 tty/pkexec 认证 agent 下用 gnome-terminal 提权装包、4 条退化候选与风险、回滚方式。适用于「这台机器怎么升 MarkText / Electron 应用起了就退 / 无 tty 怎么 apt 提权」这类问题。"
status: "active"
created_at: "2026-12-05T14:05:56.550Z"
updated_at: "2026-12-05T14:05:56.550Z"
content_hash: "f3e41b34e7cd856914f11d24f1c526247af938588175c7d77f84b69c26515eca"
source_paths:
  - ".dsh/.learn/run/marktext-0.24.0-upgrade-report.md"
  - ".dsh/.learn/run/marktext-link-demo/00-index.md"
  - ".dsh/.learn/run/marktext-link-demo/01-target.md"
  - ".dsh/.learn/run/search_removed.json"
  - ".dsh/.learn/run/search_missing.json"
session_ids:
  - "341200bc-61a8-46d8-b57b-f48811d063d9"
memory_body_ids:
  []
---

# Linux TianQue 上 MarkText 0.19.1 → 0.24.0 升级与本地链接能力验证

> 2026-12-05 一轮完成。完整报告（206 行，双机一致，md5 `ecf93890957589cfa5cc6a951d8efdc8`）：
> - Windows `C:/Users/27063/.dsh/.learn/run/marktext-0.24.0-upgrade-report.md`
> - Linux `/home/tianque/.dsh/.learn/run/marktext-0.24.0-upgrade-report.md`
>
> 本文只保留可复用的判断与坑；命令输出与实验表在报告里。

## 1. 结论

- 升级目标机：Linux TianQue（X1C7，`ssh tianque`，Wayland 会话），不是 Windows 那份。
- 0.24.0 装好并可用：`marktext --version` → `v0.24.0` / Electron `45.0.0` / Node `24.22.0`（Node/Electron 是 Electron 自带，与系统 apt 的 node 无关）。
- 升级动机是 PR #5298 的**相对本地链接跳转**能力。代码级取证成立：旧 asar 里 `resolveLocalLinkTarget` 0 处、`SCROLL_TO_ANCHOR` 0 处；新 asar 分别是 **17 处 / 4 处**。
- 同时带进一批功能开关计数（旧→新）：`typewriter` 15→81、`focus-mode` 5→37、`source-code` 6→127、`spellcheck` 26→322。
- 风险不在安装，在**上游稳定性**：0.24.0 发布后 4 天 28 条 issue；列出 4 条退化候选（大纲/ToC #5833、内联 HTML 高亮 #5635、DevTools #5629、复制到 Thunderbird #5786），以及 ibus 相关 #6190。

## 2. 安装步骤（可复用）

```bash
# 从 GitHub release 下载到 ~/.dsh/.learn/run，先校验
sha256sum marktext-linux-0.24.0.deb
# 3c668b582bc5f18686bf9b47879f3b3e93a41c5e154fb35e00ac85c4c68137ed  (139357244 bytes)
sudo dpkg -i /home/tianque/.dsh/.learn/run/marktext-linux-0.24.0.deb
```

- 安装后二进制在 `/opt/MarkText/marktext`，`/usr/bin/marktext -> /etc/alternatives/marktext`。
- **注意**：0.19.1 的路径是 `/opt/marktext/marktext`（小写目录），0.24.0 改成 `/opt/MarkText/`。按旧路径 `pkill -f '^/opt/marktext/marktext'` 匹配不到新进程，排查时容易误判「没起来」。

## 3. 必须记住的坑

### 3.1 SingletonLock 残留 → 新实例静默退出
`pkill` 掉 0.19.1 后，配置目录里的 `Singleton*` 没被清理，0.24.0 启动时判定「已有实例」，39 秒后自行退出，日志里只有一条看似无害的 mime 报错；`journalctl --user` 留下 `Consumed 2.158s CPU time / 27.8M memory peak`。现象就是用户说的「好像是坏的」。

处理：删除配置目录下 `SingletonCookie` / `SingletonLock` / `SingletonSocket`（`SingletonLock -> <hostname>-<pid>` 可直接看出指向已死 pid），再启动。启动正常时可见 `SingletonLock -> Linux-<pid>` 且主进程 RSS ~268MB、带 4 个子进程 + bwrap。

### 3.2 Wayland 会话必须显式指定 ozone platform
不加参数直接跑会报 `Missing X server or $DISPLAY`（`ui/ozone/platform/x11`）并退出。可用启动方式：

```bash
export XDG_RUNTIME_DIR=/run/user/1000 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus \
       WAYLAND_DISPLAY=wayland-0 XDG_SESSION_TYPE=wayland
ELECTRON_OZONE_PLATFORM_HINT=wayland setsid marktext --ozone-platform=wayland <file> &
```

`Invalid mime.cache file does not contain null prior to ALIAS_LIST_OFFSET=44` 是无害噪音，不代表启动失败。

### 3.3 无人 tty 时的提权安装
该机器 `sudo -n` 不可用（interactive authentication is required），`pkexec` 存在但无认证 agent（`Error opening current controlling terminal ... /dev/tty`）。可行路径：用已有图形会话里的终端开一个可见窗口让用户输密码，例如 `setsid gnome-terminal -- bash -lc 'sudo dpkg -i <deb>'`（该机只有 gnome-terminal / x-terminal-emulator，无 konsole/xfce4-terminal/gdebi）。**不要**假设可以非交互 sudo。

## 4. 回滚

- 旧 deb 未留档；配置有备份 `marktext-config-backup-0.19.1`（7.0M）。
- 真要回滚需重新下载 0.19.1 的 deb，并在装回前清掉 0.24.0 留下的 `Singleton*`。

## 5. 演示/验收资产

`/home/tianque/.dsh/.learn/run/marktext-link-demo/`：`00-index.md`（6 条相对链接判定用例）+ `01-target.md`（对应落点）。第 3、5、6 条（相对路径、中文标题、`<a id="custom-anchor">` 元素级锚点）是 0.19.1 上不存在、0.24.0 上应可用的用例。
