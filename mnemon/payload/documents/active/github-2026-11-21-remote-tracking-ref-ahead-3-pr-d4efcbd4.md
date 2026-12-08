---
id: "d4efcbd4-b8f3-40b8-902f-9c7c5574e5f6"
title: "GitHub 三条推送线体检（2026-11-21）：陈旧 remote-tracking ref 造出的假「ahead 3」、profile 仓库手工线停摆 8 天与 ghpxy 代理 403"
description: "2026-11-21 调查「GitHub 一周没提交」：逐条核对 dsh-reasonix-agent / diary / TianQue6916 profile 三条推送线的真实远端状态；根因是 origin/main 为 12 天未 fetch 的陈旧快照（ls-remote 显示早已推送）、profile 仓库本就是无自动化的手工线且 README 重构分片未拼接；附带 ghpxy 代理 403 与改 ssh 的修复及遗留 insteadOf 规则。"
status: "active"
created_at: "2026-11-20T22:05:54.234Z"
updated_at: "2026-11-20T22:05:54.234Z"
content_hash: "1350b68a33be8dcda915b67a71a899fb98f0bff3da8dad78f063590eebc98275"
source_paths:
  - "_gh_tmp/TianQue6916/README.md"
  - "_gh_tmp/TianQue6916/_part1.md"
  - "Desktop/reasonix-ops/backup-to-github.ps1"
  - "Desktop/reasonix-ops/backup-watchdog.ps1"
  - ".dsh/plans/session-78f9bc0f-8817-49b5-9b23-7b31a2f6cbe7.md"
session_ids:
  - "92a62250-5b5a-448b-87d4-271246c5a192"
memory_body_ids:
  []
---

# GitHub 三条推送线体检（2026-11-21）

> 触发：用户说「从 GitHub 记录来看，已经一周没有提交了」。上一轮误把 `~/.dsh` 本地 autocommit 仓库当成对象 —— **那个仓库没有 remote，从不推送**。本轮的结论是逐条核对三套真正的 GitHub 线之后得到的。

## 1. 三条线各自的真实状态

| 仓库 | 远端最新 commit | 本地 | 差距 | 机制 |
|---|---|---|---|---|
| `TianQue6916/dsh-reasonix-agent` | 2026-11-20 23:31 | 同 | 0 / 0 | `ReasonixGitHubBackup` 计划任务 Daily 23:30 跑 `backup-to-github.ps1` |
| `TianQue6916/diary` | 2026-11-21 00:01 | 同 | 0 / 0 | journal 流水线每日 00:01 commit + push |
| `TianQue6916/TianQue6916`（profile README） | **2026-11-13 00:18** | 同 | **0 / 0** | **纯手工，无任何自动化** |

结论：**两条自动线健康，掉队的是 profile 这条手工线**，而且它并没有「掉队」——远端与本地完全一致，只是**没有新内容可推**。

## 2. 关键教训：`origin/main` 是 fetch 时的快照，不是远端状态

第一次判断时 `git log origin/main` 显示停在 `6ca55af`（11-09），`git rev-list --left-right --count origin/main...HEAD` 得出「ahead 3」，于是误判为「3 个 commit 未推送」。

实际该仓库 **12 天没有执行过 fetch**，remote-tracking ref 早已陈旧。`git ls-remote origin main` 直接返回：

```
43f2f9e265193f3e9144058a1512c2fc99fed66e	refs/heads/main
```

`43f2f9e` 正是本地 HEAD —— 那三个 commit 在 11-13 当晚就已经推上去了。

**判据：想知道远端真实状态用 `git ls-remote`（或先 `git fetch` 再比）；`ahead/behind` 的数字在 ref 陈旧时完全不可信，`fatal: ambiguous argument 'origin/main'` 同理只是缺 ref，不代表远端异常。**

## 3. profile 仓库为什么停在 11-13

`C:\Users\27063\_gh_tmp\TianQue6916` 是 profile README 的手工工作副本，11-12 23:42 → 11-13 00:18 有三轮已提交的 README 改写（`6bff455` / `daae380` / `43f2f9e`），随后开始一次大重构：拆出未跟踪的 `_part1.md`(30 行) / `_part2.md`(20 行) / `_part3.md`(31 行)，合计 163 行，拟替换当时 82 行的 `README.md`。拆完没拼接、没提交，三个分片在 `git status` 里挂了 8 天。

对整个 home 做 `grep -rl "_gh_tmp"`（`*.ps1/*.py/*.mjs/*.md`）零命中，`schtasks` 里也没有指向它的任务 —— **这条线本就没有自动化，目录名本身即「临时」**。所以「一周没提交」是内容层面的事实，不是故障。

## 4. 环境事实：代理 403 与 ssh 通道

profile 仓库原 origin：

```
https://ghpxy.hwinzniej.top/https://github.com/TianQue6916/TianQue6916.git
```

`git ls-remote` 实测返回 **403**（代理层拒绝）。旁边的 `GitHub-Mirror-Agent` 任务（At logon，`watch-agent.ps1`）负责 watch dev-sidecar / proxy-on 后重挂镜像配置，说明这套加速层时序敏感。

已改为 ssh：

```
git remote set-url origin git@github.com:TianQue6916/TianQue6916.git
```

通道可行的既有证据：`diary` 每天 00:01 从同一台机器 ssh push 成功；`~/.ssh/config` 里 `Host github.com → ssh.github.com:443`，`IdentityFile ~/.ssh/id_ed25519`。改后 `fetch` / `push`（`Everything up-to-date`）/ `ls-remote` 三条均通，`0 0` 一致。

**遗留**：全局仍保留
```
url.https://ghpxy.hwinzniej.top/https://github.com/.insteadof https://github.com/
```
ssh 形式的 `git@github.com:` 不受影响，但任何 `git clone https://github.com/...` 仍会被改写到代理并可能 403。

## 5. 剩余待办（属用户判断，非技术阻塞）

`_part1.md` + `_part2.md` + `_part3.md` 拼接成新版 README 再 commit + push。拼接顺序与取舍是用户自己的文案判断；拼接完成后 commit / push / 校验可以直接接手。

## 6. 复用价值

- 诊断「某仓库多久没提交」前，先分清是**没有内容**、**调度挂了**、还是**只读了陈旧 ref**；三者修法完全不同。
- 本机 GitHub 推送线共三条，profile 一条永远需要人工介入，别在自动化日志里找它。
- 见到 `ghpxy.hwinzniej.top` 与 403 同时出现，优先怀疑代理而非凭据；ssh 是备用的稳定通道。

## 关联文档

- `37e02e35-130b-4cd7-8fd2-9aec17f1f11e1`（用户侧 id 见搜索结果 `37e02e35-130b-4cd7-8fd2-9aec17f1f11e`）：2026-10-22 备份静默断链 20 天，junction 断链根因与 watchdog 设计。
- `85170571-414b-4b3c-bc68-f2be7ff00363`：2026-11-01 备份 repo push 每天失败，robocopy 源端污染闭环。
- `9a379d5a-e0a5-47b5-926f-f876f7a1b3e6`：日记流水线与 `TianQue6916/diary` 自动 push 的实现。
