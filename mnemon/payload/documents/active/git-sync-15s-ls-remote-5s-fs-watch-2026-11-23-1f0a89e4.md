---
id: "1f0a89e4-e57c-47a4-98b7-800f46fce569"
title: "git-sync 双向自动同步守护：15s ls-remote 轮询 + 5s fs.watch 去抖的两机部署（2026-11-23）"
description: "替代「30 分钟定时拉取」的自研 Node 守护：入站 ls-remote 轮询 + 出站文件监视去抖，三条防护与安全边界，Windows/Linux 双机部署现状、踩坑与未完成项。"
status: "active"
created_at: "2026-11-23T12:06:55.934Z"
updated_at: "2026-11-23T12:06:55.934Z"
content_hash: "b567a0f026476affc83564b09adeb12e858e6c3bca2d858c4a32b8f96746a366"
source_paths:
  - ".dsh/tools/git-sync.mjs"
  - ".dsh/tools/start-git-sync.cmd"
session_ids:
  - "b556fb62-5257-43a8-b081-c049085f41b4"
memory_body_ids:
  []
---

# git-sync 双向自动同步守护（2026-11-23 落地）

**性质**：方案 A 的实现与运维规程。背景是用户要求「云端仓库或本地三个仓库任一有改动就自动拉取/上传，不必等 30 分钟窗口」。它**替代**了旧文档 `7e0ed29a-abcc-4a51-9d4d-7f0f00622bb1`（GitHub main + 三端 pull-only clone + 30 分钟 schtasks/cron）中的定时拉取部分；clone 拓扑与「main 为唯一真相源」的前提仍沿用。

## 为什么不用 Webhook

GitHub Webhook 只能投递到公网可达 URL，两机在 NAT 后、无公网 IP，故不可行。隧道（ngrok / Cloudflare Tunnel / Tailscale Funnel / smee.io）可行但要多一个常驻进程且域名会变。结论：**入站用 `git ls-remote origin <branch>` 自适应轮询**，单次往返几百字节、几十毫秒，NAT 后与无 hosted component 场景下的标准做法（参见 ADR 0008 — Adaptive ls-remote polling）。

## 架构

单一 Node 脚本 `~/.dsh/tools/git-sync.mjs`，两机共用同一份（scp 推送）。

- **入站**：每 15 秒对每个仓跑 `git ls-remote origin <branch>`；remote sha 与本地 HEAD 不同 → 先查 `git status --porcelain` 是否 dirty、`rev-list --count origin/<br>..HEAD` 是否 ahead；**只有干净且不 ahead** 才 `fetch --prune` + `pull --ff-only`。绝不自动 merge，pull 失败只记日志留人工处理。
- **出站**：`fs.watch(dir, {recursive: true})`（Node 在 Windows/Linux 均可用）+ **5 秒 debounce** → `git add -A` → 有变更才 `git commit -m "auto(sync): <时间> (N files)"` → push。
- **自推抑制**：记录本次 push 的 sha，轮询看到同名 sha 直接跳过，避免自己推完再拉自己。

## 必须的三条防护

1. **单实例锁**：pid 文件 + 僵尸锁自清，防两个守护同时跑。
2. **每仓串行队列**：同一仓的 add/commit/push 串行，防止两个 worker 抢 `index.lock`。
3. **排除目录**：`.git`、`node_modules`、`logs`、`sessions`、`cache`、`.learn` 不参与监视与提交。

此外**过滤无 origin 的仓**：`remote get-url origin` 失败的（如已删远端的退役副本 `信息论-旧副本IT-full`）直接排除，否则每轮刷屏报 `Repository not found`。

## 部署现状

| | Windows（win-jiuquan） | Linux（linux-tianque） |
|---|---|---|
| 脚本 | `~/.dsh/tools/git-sync.mjs` | 同（scp） |
| 守护 | node 后台进程 + `start-git-sync.cmd` | systemd **user** unit `git-sync.service`，`active`，`Restart=always` |
| 根目录 | `D:/gh-publish`（11 仓） | `~/桌面/课程文件`（11 仓） |
| 开机自启 | **未做**（待定：登录时计划任务） | 已做（`default.target.wants` symlink） |

轮询 15s、去抖 5s；监视/提交的仓以各机根目录下含 `.git` 的子目录为单位，跳过正在被批量任务改写的仓（如 workflow 期间的 `算法导论 6.006`）。

## 踩过的坑（复现就少走弯路）

- **并发限流**：13 个仓同时 `ls-remote` 会被 GitHub 拒绝，改成限流 **3 并发**。
- **变量未定义**：`filterWithRemote()` 末尾误写 `return out`（应为 `keep`），启动即 `ReferenceError` 崩溃 —— 改脚本后先 `node --check` 再起。
- **必须 DRY-RUN 预演**：先输出将执行的动作、不落盘，确认仓清单与分支探测正确后再切实盘。
- 远端分支名不统一（`main` vs `master`），按 `rev-parse --abbrev-ref HEAD` 取本仓实际分支。
- 网络抖动只记一次（300 秒内同类错误不重复刷日志）。

## 未完成项

- Windows 侧登录自启（Linux 已用 systemd 覆盖）。
- 自动 commit 会让提交历史变密，可考虑只 push 不 commit，或合并消息。

## 相关

- 前身方案：`7e0ed29a-abcc-4a51-9d4d-7f0f00622bb1`（GitHub main 单一真相源 + 30 分钟自动同步）
- gitconfig `insteadOf` 劫持导致的 ls-remote 失败排障：`b454a116-f699-471b-982b-c57f31704689`
