---
id: "ee9851ae-8e07-4830-ae00-a2cde32d6022"
title: "2026-11-17 双机翻译资产复核：Linux trae 旧副本判定、skill SSOT 与自拟 CONTRACT 的铁律缺口"
description: "MIT OCW 双语翻译流水线在 Windows↔Linux 双机上的资产复核结论：Linux 天阙机三条 ssh 通道拓扑、~/下载/trae 213 份 bilingual.md 判定为 2026-08-27~29 旧副本（Windows 为主仓库，Linux 独有仅 draft/final 两个通用名，comm 未 sort 导致过一次假阳性）、Linux ~/bilingual-ocw-translator v3.7 才是 skill 活版本与 Windows 仅有 legacy 备份、自拟 CONTRACT 相对铁律 1-8 的缺口（1/2/4/7 缺失、5 写反），以及 done 清单替代 offset 的批次去重教训。"
status: "active"
created_at: "2026-11-16T19:02:17.496Z"
updated_at: "2026-11-16T19:02:17.496Z"
content_hash: "a54bf6b9ac3d52da89641cc0f506f288a9405d1d9bd0b28c63e547be158ce1f1"
source_paths:
  - ".reasonix/skills.legacy-20261001/bilingual-ocw-translator"
  - "_wb/lald/skill-refs"
session_ids:
  - "f6d9574d-6c66-4b19-ba6d-cf015b12c324"
memory_body_ids:
  []
---

# 2026-11-17 双机翻译资产复核

**起因**：6.041 批量翻译跑第二批时发现同一批文件被重复处理；用户指出「不要做重复工作，linux 机子已有的资产也要盘点的」。本文件记录由此触发的 Linux 侧资产盘点结论与流水线契约缺口。

## 1. 双机拓扑（此前一直只盘 Windows）

- **Windows 主力机**：工作目录 `C:\Users\27063`，成品仓库在 `D:\gh-publish\<课程名>\`（`02-讲义/`、`03-习题课/` 等），远程统一 `git@github.com:TianQue6916/<repo>.git`。**无 WSL、无 `/mnt`**，Git Bash 只看到 `/c`、`/d`。
- **Linux 天阙机**：ThinkPad X1C7，独立机器，`Linux 7.0.0-43-generic`，用户名 `tianque`，家目录 153 个条目。三条 ssh 通道均已写入 `~/.ssh/config`，实测指向同一台机（家目录列表完全一致），排障时互为备份：
  - `tianque` → `100.79.96.82`（Tailscale，任意网络可用）
  - `tianque-lan` → `192.168.243.2`（2.5GbE 网线直连，本机 192.168.243.1）
  - `tianque-wifi` → `192.168.0.106`（Wi-Fi / RNDIS 同网段）

## 2. Linux 上到底有什么资产

| 路径（相对 Linux 家目录） | 内容 | 判定 |
|---|---|---|
| `~/bilingual-ocw-translator/` | `SKILL.md` + `HISTORY.md` + `references/` 16 个文档（约 240 KB） | **v3.7 活版本，是 skill 的真正 SSOT** |
| `~/pdf/` | `SKILL.md` + `scripts/`（PDF 提取） | 在用 |
| `~/bilingual-translator/`、`~/ocw-lecture-translator/` | 只剩 `SKILL.md.disabled-20260930-keep` | 已停用，勿复活 |
| `~/下载/trae/` | 213 份 `bilingual.md`，一级目录 `lec01..lec18` + `l12..l23` 共 39 个 | **旧副本，见 §3** |

对照：Windows 侧 `~/.reasonix/skills`、`AppData\Roaming\reasonix` 下**都没有**这个 skill 的活版本，只有 `.reasonix/skills.legacy-20261001/bilingual-ocw-translator` 与 `.reasonix/memory-merge-backup-20260927-2212/global/` 里的历史备份。

## 3. 213 份 bilingual.md 是旧副本，无需合并

判据两条，都指向同一结论：

1. **时间**：最新一份 2026-08-29 20:01，最早 2026-08-27；Windows 现役成品是 11 月批次，晚两个多月。
2. **文件名集合比对**：Windows 唯一名 432，Linux 唯一名 21；Linux **只多 2 个**——`draft.bilingual.md`、`final.bilingual.md`（通用名，来自 `tbb014/draft→final` 工作流痕迹，无课程归属）。

**教训（一次假阳性）**：第一次用 `comm` 比对时给出「Linux 独有 21 个」，原因是两个列表都未 `sort`，`comm` 报 `file is not in sorted order` 后静默输出垃圾结果。文件名集合比对必须先 `sort -u` 再 `comm`；单看 md5 不同只能说明版本不同，不能说明谁新谁旧，必须配合 mtime 才能下「谁覆盖谁」的结论。

## 4. 自拟 CONTRACT 相对 skill 铁律的缺口（核心结论）

`references/ironrules-format.md` 是 26 条铁律的原文（格式类 1–10、分工类 11–13、来源类 14–18、流程类 19–26）。当前 `gen_b6.py` 里手写的 CONTRACT 与它对撞：

| 铁律 | 自拟 CONTRACT 状态 | 后果 |
|---|---|---|
| 1 禁止英中分段对照 | 完全没写 | 模型可能输出「英文段 + 中文段」 |
| 2 每句首字必须是中文 | 没写 | `A sequence（序列）…` 拦不住 |
| 3 术语 `English（中文）` 仅首次加括号 | 写了但没强调「后续省略」 | 括号冗余 |
| 4 不合并句子；每页 30–40 行、每行 6–7 中文字 | 没写 | 「概括式伪翻译」无法识别 |
| 5 LaTeX 环境内不翻译（含 `\text{}` 内保持英文） | **写反了** | 契约要求 `\text{}` 包 CJK，与铁律相反 |
| 7 标题 `#` 必须在行首，前面不能有 `<span>` | 没写 | Markdown 解析器不识别为标题 |

另有 `references/prompts.md` 第 6 章已成体系：6.0 通用原则、6.1 翻译 worker（25×2 并行）、6.2 页级审计、6.3 写注、6.4 交叉引用、6.5 超强审计（`-e max`）、6.6 格式审计。自拟的「审计+修复一体」与铁律 20 同义；`HISTORY.md` 8.2 的已犯错误清单里早有「子代理核心翻译翻车：英中单行对照 / 伪逐句 / OCR 乱码直译 / 密度不均」四陷阱。

**结论**：翻译流水线的 CONTRACT 不应自拟，直接引自 `ironrules-format.md`；worker prompt 不应自拟，直接据 `prompts.md` 第 6 章改写。

## 5. 批次去重的机制教训

用 `offset` 推进批次会遇到**候选池动态缩水**：首批处理后部分文件体积超 15 KB 被过滤掉，池子变短，offset 于是重新指回已处理项——这是「重复处理」的真实来源，不是 subagent 抽风。正确做法是维护 **done 清单**（如 `done_b6.txt`，逐批追加），派发前按清单跳过；体积超限的合理膨胀（如原文只说「见教材例 1.20」而模型补全题解）应人工放行后记入清单，而不是留在池里反复被选中。

## 6. 待执行的收尾三件事（尚未开工，用户待拍板）

1. `gen_b6.py` 的 CONTRACT 换成铁律原版（重点补 1/2/4/5/7）。
2. 在 `check_ok.js` 之外加一层机器可判的格式审计：行首是否中文、是否存在「英文整句 + 下一行中文」对照、`\text{}` 内是否混中文、`#` 前是否有 `<span>`。
3. 已落盘的 30 份只用 KaTeX + 体积比验过，需按铁律复查——`Lec01`/`Lec02` 那种 100% 原样返回的，很可能正是「模型发现没法在不违规的前提下改」。

skill 参考资料已拉到 Windows 侧 `C:\Users\27063\_wb\lald\skill-refs`（`SKILL.md`、`HISTORY.md`、`references/` 16 个）。

## 相关文档

- `a7db1165-9b9d-49e9-9935-d79b5654167f`：v3.7 三端收敛的 rationale 与同步根因（本文件的 skill 版本背景）
- `bc0d557c-88c3-43cd-9ba6-ff27a80548c5`：v4.0「方舟学习引擎」架构（铁律 26→30、references 16→18）
- `ae3c93cb-ce27-47f0-a37d-1bbc59d11299`：2026-10-27 双机资产盘点工具链与 stem 规范化判据
