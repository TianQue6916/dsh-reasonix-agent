---
id: "89d60f00-1dfb-4daa-9fd0-208f47547059"
title: "C1 执行结果：双机 skills 目录形态归一（symlink→实体目录）与 MarkText 语法三层判据（2026-12-10）"
description: "2026-12-10 续 d6d71e5b 的方案执行：Windows ~/.dsh/skills 由 symlink 改为实体目录（md5/git status 零 diff 验证）、双机开 pull.rebase+rerere、复合命令把 mv 失败当成功后仍执行 rm/mkdir 导致 15 秒空目录窗口的教训、ai-skills 孤儿副本待清理；以及「UI 有开关 ≠ 本机开启 ≠ GitHub 认」的 MarkText 三层判据与 preferences.json 实测值。"
status: "active"
created_at: "2026-12-10T00:37:22.602Z"
updated_at: "2026-12-10T00:37:22.602Z"
content_hash: "49d529a0a790ccbf258a0d8c795aeed0c4efc57b606095c3caffe48a5812e271"
source_paths:
  - "ai-skills/learn-translate/SKILL.md"
  - "ai-skills/learn-translate/references/changelog.md"
  - ".dsh/skills/learn-translate/SKILL.md"
session_ids:
  - "c3eb649d-7cea-484d-bd2f-1370f976282a"
memory_body_ids:
  []
---

# C1 执行结果：双机 skills 目录形态归一 + MarkText 语法三层判据（2026-12-10）

相关文档：`d6d71e5b-3844-4900-bac4-544e0029ea2f`（本文是其实施结果与纠错）、`94e30a98-fb73-40e1-9bd2-696462bdbf1f`（skills 真身与并集同步根因）、`ee9dfd44-3279-416c-8eb5-096b9b4c1f33`（~/ai-skills 架构与 junction 事故）。

## 1. 方向纠错：基准应是 Linux，不是 Windows

上一轮的方案是「Linux 也改成 symlink 到 ~/ai-skills」，实测反了：

| 机 | `~/.dsh/skills` | `~/ai-skills` | 真身 |
|---|---|---|---|
| Linux | **实体目录**，35 技能 | **空壳**（1 条目 / 668 KB） | `~/.dsh/skills` |
| Windows | **symlink** → `~/ai-skills`（3.3 MB，35 技能） | 实体 | `~/ai-skills` |

把 Linux 指向空壳等于用空壳覆盖真身 ⇒ 正确动作是**让 Windows 改成实体目录**，与 Linux 对齐。波及面已先排掉：Windows `~/.reasonix/` 下无 skills symlink；Linux `~/.reasonix/skills` → `~/.dsh/skills`，改后更一致。

## 2. 已完成的改动与本机验证（Windows）

四步：`ai-skills` 改名留档 → 删 symlink → `mkdir` 实体目录 → `cp -a` 回填。

| 检查 | 改前 | 改后 |
|---|---|---|
| `readlink -f ~/.dsh/skills` | `/c/Users/27063/ai-skills` | `/c/Users/27063/.dsh/skills`（自指） |
| 技能目录数 | 35 | 35 |
| `SKILL.md` md5 | `be8c15fe…` | `be8c15fe…`（零变化） |
| `git status --porcelain skills` | 0 行 | 0 行 |

git 侧另开两个开关，双机各设一次并复核为 `true`：`pull.rebase=true`（线性历史）、`rerere.enabled=true`（冲突解法复用）。结论：`~/.dsh` 仓库一直通过 `skills` 路径跟踪了 130 个技能文件（`git ls-files -s skills/...` 为 `100644` blob），「技能无版本控制兜底」是错判。

## 3. 事故与教训（复合命令的失败传播）

把 `mv` + `rm symlink` + `mkdir` + `cp` 串进一条命令，`mv` 因进程占用返回 `Access is denied`，但后续 `rm`/`mkdir` 仍执行 ⇒ 约 15 秒「`~/.dsh/skills` 是空目录」窗口，`git status` 从 7 条涨到 137 条（130 个技能算删除）。用 `cp -a ai-skills/. .dsh/skills/` 立即补齐。

教训（可复用）：**改名是后续删除/重建的前置条件时，必须做返回值门控（`mv || exit`），不能把有依赖的写操作压进同一条复合命令**；破坏性步骤之后要立刻跑 `git status --porcelain` 与条目计数作为回滚触发条件。

## 4. 遗留：`~/ai-skills` 孤儿副本

`mv` 被拒说明句柄仍被占用，该目录（3.3 MB）内容与 `.dsh/skills` 完全相同但已无人读取。处置顺序：重启 dsh 后 `Remove-Item -Recurse -Force C:\Users\27063\ai-skills`；在句柄释放前不删。之后技能的版本控制 / 双机同步 / 目录形态三件事才算闭环。

新的常态流程：改技能 → `git add skills/... && commit && push`；对端 `git pull --ff-only`。跨机唯一真相是 git，`scp` 只用于当场对齐。

## 5. MarkText 语法判据要分三层

用户原话「MarkText 似乎支持很多格式」需要拆开，混层就误判：

1. **UI 里有这个开关**（Preferences → Markdown 面板截图能证的只有这一层）；
2. **本机把开关打开了**（唯一证据是 `preferences.json`）；
3. **GitHub 也认这个语法**（GFM 文档）——技能只按第 3 层写结论。

Linux 侧 `preferences.json` 实测与截图不一致的项：`fancyLists=False`、`highlightSyntax=False`、`multilineBlockquote=False`、`texMathSingleBackslash=False`、`texMathDoubleBackslash=False`；开着的是 `texMathDollars=True`、`texMathGfm=True`、`footnote=True`、`superSubScript=True`、`isGitlabCompatibilityEnabled=True`、`frontmatterType=-`、`listIndentation=tab`。

两个容易记错的点：
- 单反斜杠 `\[...\]` 属「即使开关关着，markdown-it-katex 自身也解析 `\[`」的那一类 ⇒ 旧 `\[2pt]` 事故的同源，**不能靠关开关规避**。
- `$$` 块级数学：Linux 0.24.0 实测渲染为居中 display（DOM `FIGURE.mu-math-block > DIV.mu-math-preview > SPAN.katex-display`，无 `$$` 残留），GitHub 也原生支持 ⇒ 铁律 6 的禁令目前是「没有理由的习惯」，暂按禁执行（统一 math 围栏只需一种写法），真因最可能在导出路径（pandoc→PDF 等），未验证。

结论落点：`learn-translate` 技能 `SKILL.md` 已扩到 491 行（双机 md5 `b0b5a031…`），含 32.7 跨端语法白名单（14 种写法）与时序图判据（≥2 独立执行流 + 消息有方向 + 因果约束 ⇒ mermaid `sequenceDiagram`）。
