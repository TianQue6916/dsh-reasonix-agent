---
id: "d86480c4-08b7-4648-9a94-ffd991c7077b"
title: "GitHub 备份「推上去了但没有记录」的第二种真因：commit author 邮箱未绑定账号 → 不计入贡献图（2026-11-16）"
description: "reasonix 每日备份推送到 TianQue6916/dsh-reasonix-agent 一直成功，用户却在 GitHub 看不到记录；根因是 commit 用 backup@reasonix.local 作 author，GitHub 无法归属到账号，故 Commits 页有记录而主页贡献图/Activity 为空。含 noreply 邮箱修法、验证方法与回滚无关的边界（历史不可追溯）。"
status: "active"
created_at: "2026-11-16T09:43:54.051Z"
updated_at: "2026-11-16T09:43:54.051Z"
content_hash: "cf1aaadb3b5c70da2a70ccc70346d0103e72c58863f0b6d29da4e70c768cace5"
source_paths:
  - "reasonix-ops/backup-to-github.ps1"
  - ".dsh/logs/tool-calls.jsonl"
session_ids:
  - "2a00151b-36a2-4d15-8312-23dd532c5552"
memory_body_ids:
  []
---

# GitHub 备份「推上去了但没有记录」：commit author 未归属账号（2026-11-16）

## 症状与误判路径

用户两次反馈「提交到哪去了？GitHub 还是没有记录」，而备份脚本日志每次都显示
`已提交` → `已推送到 GitHub`，`git ls-remote` 的 `refs/heads/master` 与本地 HEAD 完全一致。

关键：**「推送成功」和「用户能看到」是两件事**。判断前先分清用户看的是哪个页面：

| 页面 | 旧 commit 的表现 |
|---|---|
| 仓库 Commits 列表 | 有记录，但作者显示成一串陌生名字 |
| 仓库 commit 详情 | 有，`author = Reasonix Backup <backup@reasonix.local>` |
| 用户主页贡献图 / Activity | **完全为空**，一条都不计入 |

所以在主页看就等于「没有记录」。这与另一份文档 `6b4e4352-1011-4be7-aa2a-c5fb1b1a5d11`
（`~/.dsh 卫生审计`）里的 robocopy 只增不删是**两个不同故障**：那次是仓里内容没变，这次是内容变了但归属不到人。

## 根因

`backup-to-github.ps1` 第 6 步（提交 + 推送）写死了与账号无关的 author：

```powershell
git -C $RepoDir -c user.name='Reasonix Backup' -c user.email='backup@reasonix.local' commit -q -m $msg
```

`backup@reasonix.local` 不是任何 GitHub 账号的已验证邮箱，GitHub 的 API 对该 commit 返回
`"author": null`（`gh_author = None`），贡献图统计只认归属成功的 commit。

## 修法

用账号的 **noreply 邮箱**，格式 `{user_id}+{login}@users.noreply.github.com`。
本机账号：`login=TianQue6916`，`id=276356153` → `276356153+TianQue6916@users.noreply.github.com`。

```powershell
git -C $RepoDir -c user.name='TianQue6916 (auto-backup)' `
    -c user.email='276356153+TianQue6916@users.noreply.github.com' commit -q -m $msg
```

选 noreply 而不是真实邮箱的理由：不在公开仓库泄露 `2706352190@qq.com`，且 noreply 天然与账号绑定。

改完 run 一次备份，验证：

- `api.github.com/repos/<owner>/<repo>/commits/master` 里 `author.login = TianQue6916`、`gh_author` 显示「关联成功」
- 实测首个归属 commit：`b50f9d285b6a`，`backup: 2026-11-16 17:37`

## 边界（别指望的）

- **不追溯**：此前当天 16:02→17:37 推的 commit author 仍是 `null`，贡献图不会补。重写历史只为一个备份仓不值得。
- 看列表空白时先 Ctrl+F5，GitHub commits 列表有缓存。
- 同类问题在其它机器/其它备份仓会原样复现，判据固定为「API 里 author 是否为 null」，不要靠肉眼看列表。

## 复用清单（排查「GitHub 上看不到」时按序）

1. `git ls-remote` 与本地 HEAD 是否一致 → 不一致才是推送问题
2. `api.github.com/.../commits?per_page=3` 看 `author.login` → null 即归属问题（本文）
3. 仓库内容是否根本没变（robocopy 只增不删）→ 见 `6b4e4352-1011-4be7-aa2a-c5fb1b1a5d11`
4. 计划任务是否根本没跑 → 见 `37e02e35-130b-4cd7-8fd2-9aec17f1f11e`
