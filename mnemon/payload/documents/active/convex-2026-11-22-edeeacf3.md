---
id: "edeeacf3-9c93-492c-9e77-efdb2affd2dd"
title: "字幕统一改名落地与 Convex 教材双版本对账（2026-11-22 执行完成）"
description: "2026-11-22 夜双机字幕改名真正落地后的结果与证据：Linux 2024 条字幕零丢失（.en 488 / .cn 773、21 组撞名 drop 34 promote 3）、Windows 全部 WinError 5 后改用 PowerShell 成功（ok 49 / skip 2 / fail 0）、按双向术语括号识别本人译文的判据、Convex 教材 Linux 按页切 vs Windows 按章重译的重复投入对账，以及三项待用户拍板的后续。"
status: "active"
created_at: "2026-11-22T16:42:47.488Z"
updated_at: "2026-11-22T16:42:47.488Z"
content_hash: "9609ff72c8e59bd498771d2b126b2aae5342c63b6b26cd21b4bae4bad0649169"
source_paths:
  - ".dsh/.learn/run/stocktake/win_rename.py"
  - ".dsh/.learn/run/stocktake/make_ps1.py"
  - ".dsh/.learn/run/stocktake/fix_skip.py"
  - ".dsh/.learn/run/stocktake/skip_analyse.py"
  - ".dsh/plans/session-677c911a-327e-4cc9-9279-0373af845166.md"
session_ids:
  - "a23cd6ff-4146-41a8-80a6-a18773d11703"
memory_body_ids:
  []
---

# 字幕统一改名落地与 Convex 教材双版本对账（2026-11-22 执行完成）

> 承接 `942b3899-250f-4f62-89dc-0e68ed26ef07`（执行篇）与 `f3bccca1-f8e3-42de-87bf-d6784a7ddbd9`（只读 stocktake）。本篇只记录**真正落盘之后**的数字、踩坑原因与待决事项。

## 1. Linux 机（tianque）：2024 条字幕零丢失

`/media/OS/课程文件` 上的最终 apply 计数：

| 动作 | 数量 | 说明 |
|---|---|---|
| rename-video | 201 | 去掉压制/转录后缀（`-720P 准高清-AVC`、`.realcugan`、`.realesrgan`、`(transcribed on …)`） |
| rename-sub | 1559 | `.zho-hans`/`.zh`/`.zh-CN`/`_中文` → `.en.srt` / `.cn.srt` |
| drop-sub | 1 | 全局唯一弹幕轨 → `_dropped/` |
| skip | 41 | 同目录多副本撞同名，保留原名 |

校验：改名前后字幕总数 **2024 → 2024**。改后 `.en.srt` 488、`.cn.srt` 770（撞名处理后 773），旧后缀（`.zho-hans`/`.zh`/`.zh-CN`/`_中文`）清零。

- 日志：`/tmp/apply-linux-20261122-210029.log`，映射表：`/tmp/rename_linux.csv`
- 回滚：`tianque:/media/OS/课程文件/_rename-backup-20261122.tar.gz`（1594 个字幕正文，约 30 MB）+ 按 csv `dst → src` 反向 `mv`

## 2. Windows 机：Python `os.rename` 全败，PowerShell 一次过

首轮 `win_rename.py` 对 `C:\Users\27063\Desktop\课程文件` 的 52 个文件全部 `[WinError 5] 拒绝访问`，0 成功；先备份 51 个文件到 `_win_rename_backup\files`。

排查结论（事件 795/803/811）：

- `Desktop\课程文件` 实际是 **junction 指向 `D:\Desktop\课程文件`**，目录本身可写、ACL 里 `Authenticated Users` 有 `Modify, Synchronize`。
- 但 Python 的 rename 调用路径需要 DELETE 权限，ACL 未授予 ⇒ `WinError 5`。
- 改走 PowerShell `Rename-Item`（`apply_win.ps1`，524 行，由 `make_ps1.py` 生成）后：**ok=49 / skip=2 / fail=0**。
- 结果：`.en` 24、`.cn` 24，残留旧后缀 1 个；映射表 `rename_win.csv`，备份在 `_win_rename_backup\files`。

**可复用教训：这台机器上批量改名必须走 PowerShell，不要用 Python `os.rename`/`shutil.move`。** 另注意 `sys.stdout` 下 `\` 转义引发的 `SyntaxError`（事件 819）——一次性脚本优先落文件再执行，别用 heredoc。

## 3. 撞名 21 组：按双向术语括号判据处置

用户给出的本人译文判据（本次纠正）：术语行内写法为 `English（中文）` **或** `中文（English）`，**两种方向都算**自己翻的；只认单向会漏掉约一半。

执行 `fix_skip.py`：21 组撞名 → **drop 34**（术语命中 0 的机翻副本）、**promote 3**（术语密度高者顶替）。校验：字幕总数仍 2024，`.cn.srt` 770 → **773**，`_dropped/` 35 个。

两个判据配套：

1. **`.cn` 判定改为目录级投票**：同目录存在规则翻译轨 ⇒ 该目录所有中文轨都算，避免「某讲没出现术语」被误判机翻；代价是 97 条判不了（`keep-sub`，原样未动）。
2. **只移走全局唯一的 1 个弹幕**：原方案要移 517 条中文轨，抽样发现混有真翻译，全撤。

## 4. Convex 教材：不是重复拷贝，但是同一本书翻了两遍

| | Linux 版（2026-09） | Windows 版（2026-11） |
|---|---|---|
| 位置 | `01-教材/教材译/Boyd凸优化_p001-020 … p441-460`（36 个） | `01-教材/deliver/boyd_ch01 … ch05` |
| 切法 | 每 20 页机械切块 | 按章切 |
| 覆盖 | PDF p1–460（到第 8 章附近） | PDF p15–291（到第 5 章末） |
| 术语体例 | 首次出现加注，此后只留英文 | 每次出现都带 `English（中文）` |
| 自述 | 无 PROGRESS | `01-教材/PROGRESS.md`：「前 5 章正文全部完成」 |

Windows 版是按 2026-11-18 新规范重做，与 9 月版在 Ch.1–5 重叠，但正文、切法、覆盖都不同⇒ 非白干，也确实投了两次人力。

建议（未执行，待用户点头）：Windows 版为主，Linux 的 p 切块版移入 `01-教材/_legacy/` 但保留，因为 p292–460 只有它有译文。

同类抽查：`Mathematics-for-Computer-Science` Windows `gh-publish` 仅 5 个文件、Linux 68 个 ⇒ 该课 Linux 才是主场，不算重复。

## 5. Linux 独有 233 个文件（待回推）

`skip_analyse.py` 结果：233 个 Linux 独有文件中，仅 4 个能在 Windows 找到同 size（疑似改名/重构），**229 个完全无对应**。

| 仓库 | 数量 |
|---|---|
| Convex-Optimization-EE364a | 97 |
| Information-Theory | 46 |
| Introduction-to-Algorithms | 39 |
| Mathematics-for-Computer-Science | 33 |
| Design-and-Analysis-of-Algorithms-6.046J | 5 |
| `_fixbak-20261028` / `_资产盘点-20261122` / CS144 | 4 / 3 / 2 |

样本多为 `01-教材/教材译/*_pNNN-NNN.bilingual.md`（如 `Boyd凸优化_p261-280.bilingual.md`）。是否回推 `gh-publish` 未定。

## 6. 尚未拍板的三件事

1. Linux 独有 233 个文件是否回推 Windows `gh-publish`。
2. Convex 双版本是否按「Windows 为主 + Linux 版进 `_legacy`」处置。
3. `.en.srt` 与 `.en.vtt` 同语言双份（如概率导论）是否只留一种容器。

## 7. 操作要点速记

- 批量改名前后**必须对比总数**（字幕 2024 守恒）并用 csv 保留 `src → dst` 全映射。
- 改动前先备份正文，不只备份文件名。
- Windows 侧 ACL/junction 问题先 `dir /AL` + `icacls` 查，再决定用哪种 rename API。
