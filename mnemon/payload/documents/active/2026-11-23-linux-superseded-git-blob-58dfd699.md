---
id: "58dfd699-9f7a-473e-aedf-e619fa60cbe5"
title: "2026-11-23 课程资产结构统一：Linux `_superseded/` 判定、git blob 版本证据与零丢失校验"
description: "Windows↔Linux 课程文件树统一的结构性结论与操作证据：547 个待判文件中 93.2% 为重复工、git blob 分层判据（LOCKED_OLD/SAME_AS_HEAD/NEVER_IN_GIT）、Linux 侧 588 条移动的 md5 多重集合零丢失校验、symlink `find -L` 静默失败陷阱、课程目录改名与四处落盘顺序，以及 LaLFD part001–003 验收缺口。"
status: "active"
created_at: "2026-11-22T17:50:01.728Z"
updated_at: "2026-11-22T17:50:01.728Z"
content_hash: "087e1114bba6323a0fecfbc3a652f9213764b437e607faf7b2e0d9a9f6fdf40a"
source_paths:
  - ".dsh/plans/session-dee13e7c-8cd4-4d01-9692-59ed328e97b1.md"
  - ".dsh/plans/handoff-2026-11-22-2058.md"
session_ids:
  - "dd115c39-432a-4d71-bfb8-7b024a65ca0c"
memory_body_ids:
  []
---

# 2026-11-23 课程资产结构统一

**起因**：学习资产（讲义译文、笔记、PDF）在 Windows 与 Linux 两侧各推进过一轮，用户怀疑大量重复工。本轮对 13 个 git 库的对象库 + HEAD tree + 工作树做只读判定，并执行 Linux 侧移动。

## 1. 判定判据（弱 → 强）

`mtime` < 行级相似度 < 术语/中文密度评分 < **`git cat-file -e <blob>` 命中仓库对象库** < **md5 多重集合比对**

- 配对必须「**同课程 + 同相对路径**」；禁止按全局 basename 配对 —— `Lec03.bilingual.md` 在 6.041 与信息论各一份，错配会编出「信息论是独立重产」的假结论。
- 同课双份目录必须先合并再开工：`概率导论` vs `6041概率`、`计算机网络` vs `cs144计算机网络`、`IT-full` vs `Information-Theory`、`算法进阶` vs `046算法设计与分析`。
- 「读不到 ≠ 没有」：跨系统 `find` 不到只能写「读不到」，不能当「不存在」。

## 2. 核心证据

547 个待判文件的 git 归属：

| 结论 | 数量 | 占比 | 含义 |
|---|---|---|---|
| `LOCKED_OLD` | 364 | 66.6% | blob 在对象库、不在 HEAD → 仓库历史版本 |
| `SAME_AS_HEAD` | 146 | 26.7% | 与 HEAD 某文件字节相同，仅路径不同 |
| `NEVER_IN_GIT` | 37 | 6.8% | 13 库对象库 + 全部 HEAD tree + 工作树均无 |

- **510/547 = 93.2% 是重复工**；**476/510 命中各库 initial commit（2026-09-23）** → Linux 侧是「建库当天快照」，Windows 之后累计 9–42 个 commit 的改进。
- 移入 `_superseded/` 的 190 个旧版 **100% 命中 `LOCKED_OLD`**，判定表被完全证实。
- 37 个 `NEVER_IN_GIT` 中 32 个是「Windows 已有同名文件的另一稿」；Windows 连名字都没有的仅 5 个：`100b实分析/归档-旧稿/` 4 篇成品讲解稿 + `split/TBB-AllChapters-Portrait_part001_REBUILT.bilingual.md`（与 Windows part001 相似度 0.149，实质重写）。
- 结构发现：`计算机网络`(120)、`概率导论`(93)、`算法进阶`(62) 不是独立课程，是 `cs144计算机网络`/`6041概率`/`046算法设计与分析` 的旧路径快照。

## 3. Linux 侧执行与校验

- 移动 **588 条**（旧版 190 + 副本目录 397 + 整目录 1），全程零 `rm`，只有 `mkdir -p` + `mv`。
- 校验：目标 md5 **605/605 OK**（`md5sum -c` 退出码 0）；605 条源路径 **0 残留**；全库 md 数 **3744 → 3744**；**全库 md5 多重集合前后 diff 为空**；`_superseded/` 9 目录 / **1322 文件**（587 + 735）。
- 收尾：`_旧副本-IT-full` 归档 735 文件（0 冲突 SKIP）；空目录 `凸优化` 用 `rmdir`；11 条课程目录改名（`006算法导论`→`算法导论 6.006`、`100b实分析`→`实分析 18.100B`、`data lerning`→`线性代数与数据学习 18.065` 等），改名后复验数量与 md5 集合不变。

## 4. 硬坑（复发点）

1. **symlink 起始点是 `find` 的静默杀手**：`/home/tianque/桌面/课程文件` 是指向 `/media/OS/linux-home/桌面-课程文件` 的 symlink，`find` 默认 `-P` 不跟随起始点 → 裸跑返回 0 行；`xargs` 吃空 stdin 后还会往清单写 `d41d8cd9…  -`（空输入 md5）。凡从此根起 `find` 一律加 `-L`，并校验行数非零。
2. **CRLF 污染 identical 统计**：69 个文件「仅换行差异」被判成不同 → 比对前统一行尾，或把「仅换行差异」单列一档。
3. **统计口径必须写进报告**：`952` vs `3744` —— 前者只是课程根下一层，漏掉 `其他`/`未学课程` 大半。
4. **零丢失判据不是文件数**，而是 md5 多重集合 diff 为空；文件数相等时可发生内容漂移。
5. **图片链路验证必须脚本化**：逐个 md 抽 `!\[[^\]]*\]\(([^)]+)\)` 的相对路径（跳过 `http`/`data:`）逐条 `isfile`，报告「检查了几个 md / 几条链接 / 断链数」，断链必须 0。

## 5. 未完成 / 待决

- Windows 12 仓 `git mv` 重排：539 move + 57 rename + 10 delete；6.046J 必须**先**迁 `fig/` 再归档 md，然后验 69 个 md 的图片链接；每仓 `git reset --hard` 回滚点，**全程不 push**。
- 四处落盘顺序纪律：git 主库 → Windows 桌面 → Linux 桌面 → GitHub push；不许先推远端再改本地。
- 5 个 Linux 独有文件回推压到 Windows 重排落地之后，避免同路径双写（本轮已踩过一次）。
- GitHub 仓库名是否跟随中文改名（`gh repo rename`）待用户拍板，影响 Pages URL。
- **LaLFD part001–003 验收未过**：图片引用 0（`assets/` 页号 208–414，p1–150 无图，疑似早期切片静默丢图）；裸术语 82/271/378（`rank`/`matrix`/`symmetric`/`norm`）；中文行/页 13.2/22.9/33.6（要求 30–40）。已有 `final_check.py` 只查注组密度、跨文件重复、格式体检，**不查图片/术语/正文密度**，属验收工具漏洞。

## 6. 参考

- 方法论已落 `~/ai-skills/learn-translate/references/notes-guide.md` §3.14「资产盘点与版本判定」（247 → 299 行），开头元规则：任何「再翻一遍 / 再做一版 / 另起一套命名」的提议，先跑完盘点三步，不跑没有发言权。
- 交接文档 `handoff-2026-11-22-2058.md` 首屏已加 93.2% 教训块。
- 相关既有文档：`f3bccca1-f8e3-42de-87bf-d6784a7ddbd9`（2026-11-22 只读盘点）、`ee9851ae-8e07-4830-ae00-a2cde32d6022`（2026-11-17 双机复核）。
