---
id: "a3498cfb-c01e-4f44-8e4a-19f5f622e86a"
title: "reasonix 沉积层盘点：dsh 的三处硬依赖边界与 8.2 GB 待清理清单（2026-12-05）"
description: "两台机器 reasonix 相关目录的全盘占用与归属调查：dsh 只依赖 memory junction / global-workspace/sync / ai-skills 三处（约 11.5 MB），其余 ≈23.6 GB 为冻结历史沉积；含 A/B 分档清理证据与「两份 global-workspace 是物理副本」的 inode+md5 判据。"
status: "active"
created_at: "2026-12-05T19:10:56.378Z"
updated_at: "2026-12-05T19:10:56.378Z"
content_hash: "d074f4050ddd3f1421736bdff97799460f753011fe5e9075009e811d73f10e74"
source_paths:
  - ".dsh/.agent-presets/anchored-standard/memory.mjs"
  - ".dsh/storages/tools/sync_dsh.py"
  - ".dsh/storages/tools/memory-to-mnemon.py"
  - ".dsh/AGENTS.md"
session_ids:
  - "1348fa6a-9e6a-43cb-9745-9b8d009d62d7"
memory_body_ids:
  []
---

# reasonix 沉积层盘点（2026-12-05）

**性质**：跨双机的占用普查 + 依赖归属判定 + 分档清理清单。相关文档：
`46fe5f9c-663f-494e-b248-c642a981352d`（sync_dsh.py 五项加固）、
`94e30a98-fb73-40e1-9bd2-696462bdbf1f`（skills 根目录真身与「删了又复活」根因）、
`e5bf259a-cb23-4a50-aa16-6cc6d202b4d6`（sync cron / paramiko 运维）。

## 定论一句话

reasonix 在 2026-09-30 把双机同步切到 dsh 之后**不再是活跃系统，是冻结的沉积层**。
它不再产出新内容（Roaming 侧 mtime 停在 9-30），但仍被 dsh **以三条细线借用**。
正确处置不是「搬给 dsh」，而是：只留 dsh 依赖的约 11.5 MB，其余按风险分档清。

总量：Windows 侧 reasonix 相关 ≈ 20.5 GB，Linux 侧 ≈ 3.1 GB，合计 ≈ 23.6 GB；
其中 dsh 真正在读写的只有 **≈ 11 MB（memory）+ 444 KB（sync/）**。

## dsh 的三处硬依赖（动了就断，不是「可能有用」）

| 路径 | 量 | 依赖点 |
|---|---|---|
| `%APPDATA%\reasonix\memory` | 11 MB / 496 fact | `.dsh/.agent-presets/anchored-standard/memory.mjs:36` 的 `MEMORY_ROOT` 默认 `~/.reasonix/memory`，而 `~/.reasonix/memory` 是 **JUNCTION → `C:\Users\27063\AppData\Roaming\reasonix\memory`**；`sync_dsh.py:76-77` 把它列入双机同步清单 |
| `~/.reasonix/global-workspace/sync/` | 444 KB | `sync_dsh.py:41` 定义 `REASONIX_SYNC`，`:57` **直接 `import sync_reasonix as R`**；删掉 = dsh 双机同步 ImportError |
| `C:\Users\27063\ai-skills` | 35 技能 | `~/.reasonix/skills` JUNCTION 指向它；与 `.dsh/skills` 35 个条目**同名同序完全同构** |

`memory-to-mnemon.py`（`.dsh/storages/tools/`）仍在跑：日志显示 2026-12-04 有一次成功同步、2026-12-05 增量判定「498 fact 全部未变」。即 memory 语料是**活的**，不是历史。

## 「能用的给 dsh」：结论是不用搬

对两台的 `memory/global/*.md` 做**文件名级差集**（不是比个数）：

- Windows 477 条 / Linux 468 条；**只在 Linux 有的：0 条**；只在 Windows 有的 9 条
  （含刚写的 `dsh-bili-backup-降频每3天.md`、`dsh-context-pricing-mirror-2026-12-03.md`、
  `gh-publish-write-perm-python-vs-bash.md`、`tianque-lan-千兆口缺IP.md` 等）
- project scope：Windows 14 / Linux 13，Windows 是超集

⇒ dsh 侧已是全集，没有需要从对端回收的 fact；反向 9 条等 `sync_dsh_cron.sh` 下一轮推过去即可。

## 关键判据：两份 `global-workspace` 是**物理副本**，不是软链

| 判据 | 结果 |
|---|---|
| inode | `.reasonix/global-workspace` = 10133099162119290；`AppData/Roaming/reasonix/global-workspace` = 2814749767898663 → **不同** |
| 内容 | `ccgp-download` 两侧各 15,951 个文件 / 1.4 GB；抽样 3 个同名文件 md5 全等 |
| mtime | `.reasonix` 侧 2026-11-08（有更新）；Roaming 侧 2026-09-30（同步停用那天起冻结） |
| dsh 指向 | `sync_dsh.py:41` 指向 `.reasonix` 侧 |

⇒ Roaming 那份 3.0 GB 是纯冗余，且是旧的那份。另外 `~/.reasonix` 下两个链接是 JUNCTION
（`memory`、`skills`），不是 Unix symlink —— 在 Git Bash 里 `ls -l` 显示的 `lrwxrwxrwx` 会误导。

## A 档：证据已足，可直接删（≈ 8.2 GB）

| 位置 | GB | 证据 |
|---|---|---|
| `%APPDATA%\reasonix\global-workspace` | 3.0 | 见上表：物理副本 + 旧 mtime |
| `%APPDATA%\reasonix\desktop-sessions-v5` | 2.5 | 164 个会话的 `.recovery-cache\*.bolt` 崩溃恢复缓存（1024+256+128 MB 三个占 1.4 GB），非会话本体 |
| `.reasonix-backup-desktop-20261108` 之外：8 个 `.reasonix-backup-20260731-*` 删 7 留 1 | 0.76 | 同一天连跑 8 次（41/41/113×5/118 MB），近重复 |
| `%LOCALAPPDATA%\reasonix\backups` | 0.69 | 9-21 的 global-workspace git 打包（两个 pack 376+311 MB） |
| Linux：两份 467 MB `reasonix-backup-20261108-*.tar.gz` 留 1 删 1 | 0.47 | 字节数完全相同（489,271,502），疑重复全量 |
| Linux：`.cache/reasonix` | 0.34 | 170.9 MB 安装包 + 33.9 MB deb + 可重建 FTS 索引 |
| `%LOCALAPPDATA%\reasonix\updates\*.exe` | 0.15 | 安装包 |
| Linux：`toolbox-mirror` 里的 Windows `.exe` | 0.10 | Linux 跑不了 |
| `skills.legacy-20261001` + `skills.mirror-legacy` + `memory-merge-backup-20260927` | 0.01 | 10-01 迁移前快照，技能已同构 |
| Linux：`global-workspace/re,datetime` | 0.02 | `>re,datetime` shell 重定向手误产物 |

## B 档：需用户拍板（删了没有回滚点）

| 位置 | GB | 性质 |
|---|---|---|
| `~/.reasonix-backup-desktop-20261108-234331` | 7.10 | 11-08 整份桌面备份，当前唯一整体回滚点 |
| `~/.reasonix/projects` + `sessions` + `archive` | 1.17 | reasonix 历史对话/项目记录，dsh 不读 |
| `%APPDATA%\reasonix\projects` + `sessions` + `文件翻译` + `mcp-state` | 1.83 | 同上，另一份位置 |
| `%APPDATA%\reasonix\cache` + `repair` | 0.21 | 缓存与修复日志 |

## 后续应立的边界（尚未落地）

建议在 `~/.dsh/AGENTS.md` 写一句：**memory 与 `global-workspace/sync/` 是 dsh 的依赖，不许清；
其余 reasonix 目录视为归档区，清理前只做占用报告不做删除。** 否则下次再有人扫到 20 GB 的
reasonix，还会重新从零纠结一遍。

## 方法学备注

- Windows 目录求和会因 WinSxS 硬链接虚高，只可用于相对比较，不要拿去和「已用 245 GB」对账。
- 判断两个同名目录是否同一实体：比 inode / `fsutil` 链接类型，再由抽样 md5 坐实；`ls -l` 的
  `lrwxrwxrwx` 在 Git Bash 下对 JUNCTION 也会显示，不足以判定。
- memory 语料是否「活着」看 `~/.dsh/logs/memory-to-mnemon.log` 的最近 rc 与增量判定，别看目录 mtime。
