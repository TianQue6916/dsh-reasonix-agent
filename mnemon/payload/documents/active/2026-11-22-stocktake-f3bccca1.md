---
id: "f3bccca1-f8e3-42de-87bf-d6784a7ddbd9"
title: "双机学习资产盘点与字幕命名手术方案（2026-11-22 只读 stocktake）"
description: "2026-11-22 只读盘点：Windows 主电脑 ↔ Linux tianque 双机课程资产矩阵（488 视频 / 812 en / 868 cn / 57 双语 / 4019 讲义）、字幕后缀五类判据与「本人双语」机器识别规则（全量仅 3 命中）、三树重复约 1.3GB、rename_plan dry-run 计数与 A/B/C 三项待用户拍板。"
status: "active"
created_at: "2026-11-22T12:32:24.632Z"
updated_at: "2026-11-22T12:32:24.632Z"
content_hash: "115232cce4f8e4de9c65114ae2f7168ac95a008e4536f12f634bb9ced6fd75c6"
source_paths:
  - ".dsh/.learn/run/stocktake/inventory_win.py"
  - ".dsh/.learn/run/stocktake/sub_classify.py"
  - ".dsh/.learn/run/stocktake/report.py"
  - ".dsh/.learn/run/stocktake/gen_rename.py"
  - ".dsh/.learn/run/stocktake/资产总览.md"
  - ".dsh/.learn/run/stocktake/rename_plan.csv"
  - ".dsh/plans/session-677c911a-327e-4cc9-9279-0373af845166.md"
session_ids:
  - "88b1edf8-898c-4e90-9284-0f08f89ec8bf"
memory_body_ids:
  []
---

# 双机学习资产盘点与字幕命名手术方案（2026-11-22）

只读 stocktake，未改动任何被盘点的文件。起因是给「课程视频 + 字幕 + 讲义」做一次全量清点，
为后续「统一重命名 / 去重复 / 丢弃非本人字幕」的手术提供依据。

**相关既有文档**（不同时点的盘点，勿混用）：
- `ae3c93cb-ce27-47f0-a37d-1bbc59d11299`（2026-10-27 双机翻译资产盘点 + bilingual 静态审计）
- `ee9851ae-8e07-4830-ae00-a2cde32d6022`（2026-11-17 双机翻译资产复核、trae 旧副本判定）

## 一、机器拓扑（容易搞错的一点）

| 机器 | 磁盘 | 容量 | 学习资产 |
|---|---|---|---|
| 主电脑 Windows「天阙九泉」 | C: | 300 GB | `C:\Users\27063\Documents`、`Desktop\课程文件` |
| 主电脑 Windows「天阙九泉」 | D: | 700 GB | `D:\10-学习`、`D:\40-媒体\书库` |
| Linux 机 tianque | `/` ext4 | 147 GB | `/home/tianque` |
| Linux 机 tianque | `/media/OS` NTFS | 802 GB | `/media/OS/课程文件`、`/media/OS/linux-home` |

- `tianque` 从主电脑经 Tailscale + SSH（别名 `tianque`）访问。
- **`/media/OS` 是 Linux 机自己的 Windows 分区，不是主电脑的 D 盘**；主电脑 D 盘的 `learn/` 是 Visual Studio C++ 练习工程，不是课程资产。

## 二、资产矩阵（聚合）

合计：**视频 488 / 字幕 en 812 / 字幕 cn 868 / 双语 57 / 讲义 pdf+md 4019**。
课程树之外另有约 10139 份 doc、209 份字幕落在 `.reasonix`、`.zcode`、`Desktop\工具箱`、`reasonix-ops` 等工作区，多为临时产物，未计入。

Linux 机是主仓库，按课程分布：

| 课程 | 视频 | en | cn | 双语 | 讲义 |
|---|---|---|---|---|---|
| CS144 计算机网络 | 170 | 0 | 447 | 3 | 626 |
| 算法导论 6.006 / 算法进阶 | 115 | 447 | 135 | 46 | 748 |
| 实分析 18.100B | 39 | 115 | 116 | 0 | 428 |
| 概率导论 6.041 | 50 | 125 | 25 | 0 | 524 |
| 线代 18.065/18.06 | 59 | 101 | 119 | 8 | 163 |
| 凸优化 EE364a | 38 | 0 | 0 | 0 | 411 |
| 信息论 MacKay | 16 | 0 | 0 | 0 | 194 |
| CSAPP / 6.042J / 6.046J | 0 | 0 | 0 | 0 | 118 |

主电脑 Windows 侧几乎无视频（1 个），主要贡献讲义（807 份）与实分析少量字幕（23 en / 23 cn）。

## 三、字幕后缀五类（手术的核心对象）

同一视频最多挂 **4 份**字幕：

| 后缀 | 真相 | 归属 | 处置 |
|---|---|---|---|
| `.srt` / `.vtt` / `.webvtt` | 英文原版（Whisper / OCW 转录） | 上游 | 保留 → `ABC.en.srt` |
| `.zho-hans.srt` | Whisper 机翻（BCP-47 语言标签） | 机器 | 移出主目录 |
| `.zh.srt` / `.zh-CN.srt` / `_中文.srt` | 第三方或 ASR 直译，含「我在打开空调吹脚模式」这类幻觉 | 非本人 | 移出 |
| `.ass`（Downkyi Danmaku Converter） | B 站弹幕 | 非字幕 | 移出 |
| `_双语.srt` / `_双语_正确版.srt` | 中英逐段对照 + `term（术语）` | **本人** | 保留 → `ABC.cn.srt` |
| `.translation.srt` / `_English(US).srt` | 混合来源 | 未知 | 必须逐个人工判 |

## 四、「本人翻译」的机器判据（已在真实文件上验证）

```
en 行占比 >= 10%  且   zh 行占比 >= 10%（逐段对照）
                且   术语括号密度 English（中文） >= 0.15%
```

- 正例 `9-6_Binary_Trees_Part1_双语.srt`：505 处 `data structure（数据结构）`、`lower bound（下界）`，
  与用户惯用的 `subagent（子代理）` 风格一致。
- 反例 `隔离/29-19. Complexity....srt`：也是英中对照，但中文是「它有点——它符合算法」的机翻腔。

**结论：判据跑完全量，self-bilingual 只有 3 个**（分布 OS-KC/算法导论6.006 ×1、OS-LH/桌面-课程文件 ×1、
OS-LH/课程资料 ×1）；另有 54 个 `bilingual-mt`（英中对照但中文是机翻）与 5 个 `empty`、1 个 `danmaku`。
Linux 侧 1795 份字幕分类为 en-orig 872 / mt-cn 860 / bilingual-noTerm 54 / empty 5 / self-bilingual 3 / danmaku 1；
Windows 侧 177 份为 en-orig 119 / mt-cn 58，无 self-bilingual。

机翻与人工的边界机器判不了，54 个 `bilingual-mt` 必须用户逐份勾选定性。

## 五、冗余与重复

- 同一份字幕被复制在 3 棵树里。例：6.006 字幕同时存在于
  `/media/OS/课程文件/算法导论6.006/字幕文件/`、
  `/media/OS/linux-home/桌面-课程文件/006算法导论/05-subtitles/`、
  `/media/OS/linux-home/课程资料/Introduction-to-Algorithms/05-subtitles/`。
  重复占用约 **1.3 GB**。
- 同一目录出现同名 `.srt` 两份（大小写/隐藏差异），如 `桌面-课程文件/100b实分析/V01 - Introduction to Real Numbers.srt` ×2。

## 六、建议命名规范

```
<课程目录>/
  ABC.mp4       ← 去压制后缀（-720P 准高清-AVC / .realcugan / .realesrgan）
  ABC.en.srt    ← 英文原版
  ABC.cn.srt    ← 本人双语（原 _双语 / _双语_正确版）
  _dropped/     ← 机翻、第三方、弹幕归档于此，可回滚
```

## 七、rename_plan dry-run（407 条）

统计：`video_ok 614 / video_rename 209 / sub_unmatched 151 / sub_rename 28 / sub_drop 19`。

配对失败 151 条的具体原因：字幕躺在 `05-视频字幕/`、视频躺在 `视频/`，两棵子树分离，
需靠课程级编号索引（`125 - p124 8-6g` ↔ `p124`）关联——这一步尚未实现。
计划中还混入非课程文件（如 `Série.noire.1979.720p.BluRay.x264.CHD.srt`），执行前需白名单过滤。

## 八、待用户拍板（阻塞执行）

- **A. 三棵树是否合并**：A1 不合并、各自命名（零风险，维护三套）；A2 合并到
  `/media/OS/课程资料/<Course>/`、原树改名留档（省 1.3 GB，但要动文件位置，与用户「位置不动」倾向冲突）。
- **B. 54 个 `bilingual-mt` 定性**：出抽样表（每份前 3 句）由用户勾「是/不是我的」。
- **C. 不要的字幕真删还是移走**：C1 移入同目录 `_dropped/`（推荐，可回滚）；C2 真删，先打 tar 包。

## 九、执行纪律（用户要求）

每次 rename 前先落 `tar` 备份与映射表；跑完校验条数对得上才算完成。
