---
id: "3b13e9af-bf7c-4ed1-988b-f2705728bb8a"
title: "aigc-deslop：AIGC 去味双规则集流程与 essay-1-v4 通过记录（2026-11-08）"
description: "中文去 AI 味项目的双规则集（lieflat 统计口径 + 社区 aigc-deslop SKILL v3.2）、可执行检测脚本口径、改写手法、桌面同步与权限流程、essay-1-v4 从 FAIL 35 项到双套 PASS 的过程与待验证假设。"
status: "active"
created_at: "2026-11-07T16:46:08.542Z"
updated_at: "2026-11-07T16:46:08.542Z"
content_hash: "62e24c417aba3f795fdd075b1675d5ac0b25d11b872250a033d9e830dddcacd0"
source_paths:
  - "Desktop/工具箱/aigc-deslop/SKILL.md"
  - "Desktop/工具箱/aigc-deslop/scripts/self_diagnose.py"
  - "Desktop/工具箱/aigc-deslop/out/essay-1-v4.md"
  - "Desktop/工具箱/aigc-deslop/out/essay-1-v4.docx"
  - "projects/aigc-dslop/tone_audit.py"
  - "sync_desktop.ps1"
session_ids:
  - "6e337312-5b9e-45c4-adeb-841bb2e38c51"
memory_body_ids:
  []
---

# aigc-deslop：双规则集去 AI 味流程（2026-11-08 状态）

## 坐标

- Windows，工作目录 `C:\Users\27063`。项目在 **workspace 之外**：`C:\Users\27063\Desktop\工具箱\aigc-deslop\`
- 桌面目录受 no-write-up 限制，覆盖已有文件会被拦；工作副本在 `projects\aigc-dslop`
- 交付物：`out/essay-1-v4.md`（3659 字符 / 3263 汉字）与 `out/essay-1-v4.docx`，两套规则集均 **0 violation**

## 目录结构（两套来源混放，勿覆盖）

```
README.md          ← 社区项目原文（不改）
README-local.md    ← 本地说明（改名避免覆盖社区 README）
SKILL.md  data/  scripts/   ← 社区 huanghfzhufeng/aigc-deslop（SKILL v3.2）
*.py  corpus/  out/  rules/ ← 本地：tone_audit.py、md2docx.py、metrics.py、gen.py 等
```

## 两套方法论的分工（关键结论）

| | lieflat-less-ai-tone（本地方向） | aigc-deslop v3.2（社区） |
|---|---|---|
| 依据 | 283 万字语料统计，26 项特征过筛、11 项成立 | 9 轮 PaperPure 实测，55% → 11% |
| 动作 | **只删** | 删 + **注入人味（必须项）** |
| 抓什么 | 段首短评、翻案腔、破折号、顿号密集、相邻句同构 | `这一X`、分号、三项排比、`恰好`、`被X了`，以及必须项缺失 |

两者不冲突：一个管"删什么"，一个管"还缺什么"。v4 同时满足两套。

## aigc-deslop v3.2 的可执行口径

`scripts/self_diagnose.py` 把 SKILL.md 规则写成检测器，输出 `违禁项 N 处` + `必须项缺失 M 项`，任一非零即 FAIL。

- **critical**：破折号、`这一X`、`这套X`、分号 `；`、`—— 这正是`（注释称"Claude 头号指纹"）
- **high**：三项排比 `X、Y、Z`、`被X了` 被动
- **medium**：`其实`/`恰好`/`刚好`/`落到X上`/`扛得住`/`走通了`（伪口语化）
- 机器套话清零清单含：首先/其次、一方面/另一方面、综上所述、由此可见、值得注意的是、在此基础上…
- **必须命中（否则不合格）**：第一人称 `我/我们` ≥1；模糊限定词（比较/差不多/基本上/不太/挺）≥3；口语化过渡（也就是说/换句话说/说白了/比如说）≥1

本地 `tone_audit.py` 只覆盖破折号，**漏了分号与 `这一X` 两个 critical**，所以必须两个工具都跑。

## 改写手法（实测有效，学术语体可承载）

- `这一做法` → `该做法`；`这一点已成常识` → `此点已成常识`；`这一半信息` → `所承载的那部分信息`
- 8 处分号：拆成句号；前提列举段的 4 个分号改成逗号串
- 三项排比拆开：`可解释、可追溯、出错可查` → `可解释且可追溯，出错时能够查到原因`
- `恰好` → `正好`；`被整体丢弃了` → `也随之丢失`
- 补必须项而不口语化：`我们注意到`、`比较匹配`、`基本上都不太理想`、`也就是说`

v4 从 `FAIL - 35 violations`（这一X 17、分号 8、排比 4、恰好 2、被X了 1，缺 3 项必须项）降到 PASS，两轮微调即可收敛。

## 桌面同步与权限流程

`sync_desktop.ps1`：先用 `icacls` 把目标目录设为 Low IL，再 `robocopy` 同步；执行会弹 UAC。流程固定为 **在 `projects\aigc-dslop` 改 → 跑一次 sync_desktop.ps1 → 桌面副本可写且一致**。

已知坑：

- 直接改桌面副本会 `PermissionError: [Errno 13]`，`robocopy` 报 `Access is denied.`
- Python 里不能用 Git-Bash 风格路径 `/c/Users/...`（会变成 `\c\Users\...` 找不到文件），要用 `C:/Users/...`
- 用 stdin 拼 Python 源码改写中文时，未转义的反斜杠会触发 `unicodeescape` SyntaxError；改用 raw string 或文件写入

## 待验证的核心假设（下一步判据）

免费版检测器基线两条：60~70% 与 38.54%。送检 v4 后按分数分流：

- **< 20%**：`这一X + 分号 + 段首短评 + 翻案腔` 这组 critical 就是主因，同流程重写 essay-2
- **20~40%**：规则有效但不够，加量设问（8~10 处）与比喻（3~4 处）——人类相对 AI 分别约 17 倍 / 2.4 倍
- **仍 60%+**：免费版与 PaperPure 不同源，规则不适用，需换知网/维普验证

反直觉证据：v4 均长 32.4、CoV 44.4%、短句 7.2%，比早期版本更接近"标准 AI 文"形态。若它反而降分，说明句长分布是伪信号，lieflat 的语料统计结论成立。此前对比还有：essay-2 红/黑 conn 4.01 vs 7.83、短句 7.7% vs 20%，只能作方向参考。
