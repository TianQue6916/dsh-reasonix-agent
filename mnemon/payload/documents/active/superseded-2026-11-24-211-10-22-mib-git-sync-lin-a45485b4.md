---
id: "a45485b4-2542-41da-b292-f1654b6245cb"
title: "课程仓 `_superseded/` 清理实战定案（2026-11-24）：211 文件 / 10.22 MiB、三层比对法、五次「判据错不是数据错」、git-sync 节流与 Linux push 权限根因"
description: "六个课程译仓 `_superseded/` 实际清理的最终账目与判定证据：删除 211 个文件（10,216,087 B）的分仓明细与保留 67 个的逐项硬理由、替代行级 diff 的三层比对法（习题清单 / LaTeX token Jaccard / 汉字 bigram Jaccard）、三处 salvage（HW8 概念卡、HW5 第 4 题推导、HW5 midrange 公式实质错误）、五次结构性判据被推翻的案例与内容级判据替代方案，以及 git-sync 出站节流参数与 Linux deploy key 无写权限的根因。"
status: "active"
created_at: "2026-11-23T16:59:47.153Z"
updated_at: "2026-11-23T16:59:47.153Z"
content_hash: "2643bbea0d40427bf2602e0aad987e2bf6a712d023d6f43b11d12e2e1873b4f0"
source_paths:
  - ".dsh/plans/session-950ad2e6-55a4-4353-9a9a-acefc72c2694.md"
  - ".dsh/reports/6.006-cleanup-superseded-kept-20261124.json"
  - ".dsh/tools/git-sync.mjs"
session_ids:
  - "a6e2ff62-95da-43a8-acd0-9e3369accef0"
memory_body_ids:
  []
---

# 课程仓 `_superseded/` 清理实战定案（2026-11-24）

承接同主题文档 `6c282b59-57e3-4bea-b19f-6164afeec644`（记录的是**清理前**的「280 个文件全不删」决策与证据链）。本文档记录该决策被现场证据推翻后的**实际执行结果、判定方法与被推翻的五条判据**，不重复前者已写的审稿内容。

## 1. 最终账目

共删除 **211 个文件 / 10,216,087 B ≈ 9.74 MiB**，全部 `git rm --cached` + `rm`，历史可回溯。

| 仓 | 删 | 字节 | 判据 |
|---|---|---|---|
| 信息论 | 180 | 4,363,488 | 90 个 fig html（CRLF→LF 归一后 md5 与正式侧相同）+ 90 个 png（解码讲义内全部 `data:image/png;base64` payload 后 md5 命中） |
| 算法导论 6.006 | 4 | 4,959,728 | `pdfinfo Producer` = `Skia/PDF m148` ⇒ md2pdf 渲染物，渲染链实测 9.9 s/文件可重生成 |
| 线代与数据学习 18.065 | 19 | 564,055 | 排除标题/FIGURE 槽位后正文 100% 覆盖，15 条 miss 全量定性为 LAYOUT / UPDATED |
| 凸优化 EE364a | 7 | 227,219 | 三层比对无 A 类（HW2/3/4/5/6/7/8，其中 HW8 先 salvage 再删） |
| 实分析 18.100B | 1 | 101,597 | md5 精确等于正式文件首个 git 版本 |

保留 **67 个**，逐条硬理由（判据必须在仓内可复核，不接受「懒得动」）：

| 位置 | 个数 | 理由 |
|---|---|---|
| 6.046J | 28 | `.bilingual.md` 是**双语注释稿**，与单语正式讲义是两种产物，md5 不等于正式文件任何历史版本 |
| 实分析 18.100B | 23 | 平行版本与孤本（3 个 `_old-drafts` 无对应） |
| 信息论 | 12 | 孤本 + 5 个 `Lec*.bilingual.md` 与正式版仅差 0.03% |
| 凸优化 | 1 | `HW1` 的 22 行一般 $k$ 归纳证明是孤本（现行版明写「一般情形留给读者」） |
| 18.065 | 1 | `V.3` 一条 LOST：`Pr{λmax ≥ tμmax} ≤ n·e^{−tμmax/C}` (t≥e) 与合并版 `n(e/t)^{tμmax/C}` 互不包含 —— $t\in[e,e^2)$ 时后者更松 |
| 6.006 | 2 | `ps6sol-单栏/双栏.pdf` 是 **pdfTeX** 产物，仓内 `.tex` 全历史为零，双栏那份还是英文原件 |

## 2. 行级 diff 不可用 → 三层比对法

对「同源官方 PDF、两次独立重译」的两个文件，行级 diff 完全失真：凸优化 HW1 有 **349/357 非空行**被判成「旧版独有」，实际全是重排（`_superseded` 版用「题干：/中文：/解答：」平铺 + ```math 围栏，现行版用 `> ` blockquote + span 标签）。行数差也主要来自 sup 把每个 display formula 拆成独立 ```math 块（fences 52/54/84/46 vs 0/6/18/6）。

改用三层：

1. **习题清单**：从 heading 抽取题号/小问集合，做集合差；
2. **LaTeX token Jaccard**：抽公式 token 序列，量化公式内容重合；
3. **汉字 bigram Jaccard**：中文正文相似度，捕捉「重排但内容同」。

只有三层同时给出「无新增/无独有」才判可删。判别档位：A 类=纯重排可删；B 类=含独有内容须先 salvage。

## 3. 三处 salvage（删之前把独有的搬回来）

- **凸优化 HW8**：现行版全文 grep「关键概念/速查/Key concepts」= 0，而旧版 `:686-694` 有 7 条概念卡（最速下降 / KKT 矩阵 / 惯性指数 / 自和谐 / 障碍法 / Newton 减量 / 阶段 I–II）。patch 进现行版末尾 `## 附：关键概念速查（Key concepts）`，带来源说明；验收 `grep -c '惯性指数\|Newton 减量\|自和谐'` = 7 后才删。
- **凸优化 HW5 第 4 题推导**：旧版 L279–299 有 (a)(b)(c) 显式推导（$\ell_2$ 一阶条件+Hessian、$\ell_1$ 分段次梯度计数⇒中位数、$\ell_\infty$ minimax 改写⇒$(\max+\min)/2$），现代版只有答案。压缩成 24 行插入，带 `**[note] Note（译者注 · 本译注补写）:**` 标记。
- **凸优化 HW5 公式实质错误**：现行版原写「中程点（midrange point）$(\max-\min)/2$」——标签与公式矛盾（$\ell_\infty$ 最优解是 $(\max+\min)/2$，$(\max-\min)/2$ 是最小值）。改成「最优解 $x^\star=(\max+\min)/2$；最优值 $(\max-\min)/2$」+ 几何解释 + 勘误注。

**取回已 staged 删除的旧版**：删除只要还没 commit，`git show HEAD:<path>` 就能取回全文；不需要 `git checkout` 恢复文件。

**踩坑**：用 `edit` 向译文末尾追加时，尾部 MATLAB 片段在文件里出现两次（infeasible / feasible 两例脚本相同），`old_string` 匹配不唯一。追加/替换的锚点必须带上下文（如含 `> % feasible problem instance` 的长片段），不能只取末尾几行。教材译文里「同一代码块在两个例子下重复」很常见。

## 4. 五次「判据错，不是数据错」

| # | 我给的判据 | 现场推翻它的事实 | 替代判据 |
|---|---|---|---|
| 1 | `.bilingual.md` 是旧版 | 6.046J 里它是**双语注释稿**，另一种产物 | 产物类型先分类，再谈版本 |
| 2 | 同名不同 md5 ⇒ 内容不同 | 信息论 90 个 html 差异只是 **CRLF↔LF** | 归一换行后算 md5 |
| 3 | 同相对路径规则可批量复用 | 18.065 / 凸优化被**批量重排+改名**整体搞失效 | 标题/槽位清单比对 |
| 4 | 行级 diff 能判新旧 | 两次独立重译 ⇒ 349/357 假差异 | 三层比对（§2） |
| 5 | 在 md 里搜 base64 子串 | base64 可换行，padding 稍变就 miss（39/51 vs 实测 **90/90**） | 抽出全部 356 个 payload → 解码去重 322 hash → 比 md5 |
| 附 | 子串/字符串包含 | 同上，编码层不可见 | 解码后字节比对 |

共同结论：**文件名、行数、路径、字符串包含这些结构性信号，在「重排 + 重译 + 编码换行」过的仓里全部不可信；只有内容级比对（换行归一后 md5、base64 解码后 hash、heading 清单、公式 token 集合）算数。** 另一条配套纪律：worker 先回来报证据、拿裁决再动手；数字被推翻时改判据而不是改配额。

## 5. 仓内临时文件事故（操作红线）

守护进程按 15 s 一轮自动提交，**agent 在仓根留的临时脚本会被提交进历史**：

- 信息论 `_verify.py`（执行 worker 的复验脚本）→ `sync(信息论): 1 files · _verify.py`；
- 6.006 `_throttle_test.txt`（节流 agent 的行为验证文件）→ `sync(6.006): 5 files · _superseded, _throttle_test.txt`。

红线：worker 的临时脚本一律写 `~/.dsh/.learn/run/`，不许落在仓根。已进历史的测试 commit **不清理**（要 force push，禁止）；测试文件本身删掉、工作树 clean 即可，并在汇报里说明哪些是我们自己的删除动作、不必还原。

## 6. git-sync 出站节流与两个真 bug

生产参数：`--debounce 120000 --commit-gap 600000 --poll 15000`。语义是「每个 gap 窗口至多 1 个 commit」，实测 20 s gap 下 5 次改动产生 3 个 commit（间隔恰 20 s），debounce 窗口内多次写入塌成 1 个。

- **必须配 `pendingOut` 重试集**：原来 tick 只跑 `pollInbound`，「下一轮 tick 会提交」不成立 —— fs.watch 不再触发时改动会永远留在工作树。被 gap 跳过的仓由 tick（15 s）重试，启动首轮全扫一遍；最坏延迟 ≈ gap + debounce + poll ≈ 735 s，已写进注释。
- **`git()` 用 `stdout.trim()` 会吃掉 porcelain 首行 ` M path` 的行首空格**，随后 `slice(3)` 多切一字符 ⇒ 路径首字符被吞（`_throttle_test.txt`→`throttle_test.txt`，`02-讲义`→`2-讲义`），污染 commit message 目录名。修法：`gitRaw()` 只剥行尾 CR/LF；`status` 加 `-uall`（否则未跟踪目录塌成一条、目录名少一层）。
- **观测盲区**：`e.message.slice(0,200)` 截断了 stderr，flush/fetch 超时（Linux 侧 3 个仓卡 180 s）无法定位真因，应改记 `e.stderr`。
- 自动提交的 message 前缀统一为 `sync(<仓名>): N files · <目录>`（原来是 `auto(sync): <时间戳> (N files)`），Windows `dsh-autocommit.ps1` 与 Linux `dsh_autocommit.sh` 是另一条路径，需同步改。

## 7. Linux 侧 `git push` 无写权限：根因是 deploy key，不是网络/remote

```
ERROR: Permission to TianQue6916/Introduction-to-Algorithms.git denied to deploy key
ssh -T git@github.com → Hi TianQue6916/inbox! You've successfully authenticated
```

Linux 的 `~/.ssh/id_ed25519` 是 **deploy key**（属于 `TianQue6916/inbox` 仓），不是账号 key ⇒ `ls-remote`/`fetch` 走公开仓匿名读成功，`push` 被拒。11 个仓的 remote 名与仓库名完全对应，**不是配置错**。

方案：A（推荐）GitHub 上给这把 deploy key 勾 **"Allow write access"**，并加入 12 个课程仓的 Deploy keys（每仓一次，网页操作）；B 换成账号 SSH key；C 保持单向（Linux 只读，所有写入走 Windows）。A 的粒度比账号 key 安全。未解决前，Linux 本地改动永远推不上去，双机同步是单向的。

## 8. 验收清单（可复用）

- 删除前：每个待删文件必须挂到一条**内容级**判据 + 一个仓内可复核的落点（正式版路径/行号，或解码 hash）。
- 删除时：`git rm --cached` + `rm`（不用 `git rm -f` 才可回滚）；salvage 完成的验收是 grep 命中计数，不是「我已插入」。
- 删除后：随机抽 3 个被删图，重新解码讲义 payload 算 md5 与删前文件 md5 对比必须一致；`grep -c "data:image/png;base64"` 删前删后总数完全相同。
- 汇报口径：分仓列「删多少 / 多少字节 / 判据」，保留项逐个给硬理由；staged 未提交的要单列「待守护提交」。
