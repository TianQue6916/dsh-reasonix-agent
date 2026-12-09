---
id: "10ac1385-68e1-4fdb-b1f7-08d14526d7e0"
title: "seconv 字幕规范化 + 中译流水线：时序配方实测与 reasoning token 成本根因（2026-12-09）"
description: "seconv 5.4.0 做 MIT 18.100B 课程字幕（V13–V23，10,431 条）英文规范化 + 中译的实测结论：断行合规而时序严重超标、四配方对比选定 netflix-en 全组合配方、term 加注铁律 prompt、以及 deepseek reasoning 占输出 84% 的成本根因与 glm-5.3-flash 替代实测。"
status: "active"
created_at: "2026-12-09T09:46:12.388Z"
updated_at: "2026-12-09T09:46:12.388Z"
content_hash: "0d32325c6e91bf9cc0bce0a954c9a664440eb299c1e2f898ecfd32de328d41d8"
source_paths:
  - ".dsh/.learn/run/se-cli/100b-重译清单.md"
  - ".dsh/.learn/run/se-cli/pipeline.ps1"
  - "ai-skills/subtitleedit/prompts/translate-zh.txt"
session_ids:
  - "ce406e53-6f12-4ac2-bcee-2fb8a2a1db07"
memory_body_ids:
  []
---

# seconv 字幕规范化 + 中译流水线：实测配方与成本根因

> 关联 document：`ae3c93cb-ce27-47f0-a37d-1bbc59d11299`（双机资产盘点与 bilingual 静态审计）、
> `ee9851ae-8e07-4830-ae00-a2cde32d6022`（翻译流水线 skill SSOT 与铁律缺口）。
> 本文件只记「seconv 字幕规范化 + 中译」这一条链路上**已实测**的结论，不重复资产盘点方法论。

## 0. 素材与账目

MIT OCW 18.100B（Real Analysis）视频字幕，两侧各一份副本、md5 一致：

- Linux 机（`ssh tianque`）主目录：`/media/OS/.../桌面-课程文件/.../18.100B/视频/`，命名 `*.en.srt` / `*.zho-hans.srt`
- 资料库：`/media/OS/.../课程资料/.../05-subtitles/`，命名 `*.en.srt` / `*.cn.srt`
- Windows 侧工作目录：`C:\Users\27063\.dsh\.learn\run\se-cli\`，清单文件 `100b-重译清单.md`

V13–V23 共 11 讲 **10,431 条**，逐讲新旧条数差**全部为 0** ⇒ 旧译文没有漏条，
问题全在 cue 内部（错译、夹带英文、半角括号），不在条目层面。逐讲规模：780 / 1023 / 899 / 898 / 1010 / 961 / 1018 / 1033 / 923 / 858 / 1028。

## 1. 诊断：ASR 字幕的断行本来就合规，问题在时序

按 Netflix / BBC 规范测 V14（1023 条原文）：最长行 32 字符（上限 42）、超 42 字符行 0、
行长度中位数 23 —— 断行合格。但：

| 指标 | 实测 | 规范 | 判定 |
|---|---|---|---|
| 相邻 cue 间隔 <84 ms | **916 处** | ≥84 ms | ✗ 几乎零呼吸 |
| 显示时长 >7 s | 125 条（最长 26,400 ms） | ≤7 s | ✗ |
| CPS >20 | 55 条 | ≤20 | 部分超标 |

结论：**这份字幕由 ASR 转录，不是人工打轴**，断行与切句不是主要矛盾，时序是。

## 2. 四配方对照（V14 实测，反直觉结果）

| 配方 | cues | >7s | >42 CPL | CPS>20 | 最长时长 |
|---|---|---|---|---|---|
| 原始 | 1023 | 125 | 0 | 55 | 26,400 ms |
| 只修时序 | 1023 | 125 | 0 | **74** | 26,400 ms |
| 只合并续行 | 885 | 166 | 0 | 56 | **37,997 ms** |
| **全组合** | **885** | 146 | **0** | 54 | **7,800 ms** |

- 只修时序**更糟**：截短长 cue 后 CPS 升到 74。
- 只合并续行**更糟**：句子完整了，但单条最长 38 s。
- 两者必须同做，才让三个指标同时不恶化。

选定配方（`seconv <file>.srt subrip`）：

```
--settings:netflix-en.json \
--merge-continuation-lines --split-long-lines --balance-lines \
--apply-duration-limits --apply-min-gap --beautify-time-codes
```

副作用：cue 数 1023 → 885（−13.5%）。因为 ASR 切碎的同一句被合回，
**英文原文必须同步替换**，否则中英条数对不上。用户 2026-12-09 明确选方案 A：
英文原规范化并覆盖（先备份 `.srt.bak`），中文按新条数重译；口径为
「英文原版规范化切句子，中文以切分后的英文字幕为主进行翻译」。

另一条独立收益：seconv 翻译时会按句重切分，导致术语被 cue 边界切断出现错位（抽样 90 条中 12 处）；
`--merge-continuation-lines` 恰好把被切碎的句子合回一个 cue，抵消这个错位 —— 属 pipeline 层修复，改 prompt 无效。

## 3. 翻译 prompt 铁律（`ai-skills/subtitleedit/prompts/translate-zh.txt`）

用户自定义要求，**不可被抽样 agent 的「只在首次出现加注」建议覆盖**：

- 术语格式一律 `English（中文）`：英文原词在括号外、中文在全角括号内、英文在前中文在后，三者缺一不可
- **每次出现都加注，不允许省略**（不是 only-first-occurrence）
- 中文正文用全角标点（，。？！：；）与全角括号（）；不审查、不删改内容；只输出译文、不加注释
- 保留代码、数学符号、函数名、变量名；字幕文字描述的算术步骤简化为公式；保留感叹词与感叹号

踩坑记录：加一句「输出条目数必须与输入完全一致，不得合并拆分或跨条搬运」会让 seconv 反复重试
（20 条样本发了 5 个请求：1 个 17 条 + 4 个各 1 条），既无效又显著加成本。该指令已判定删除。

## 4. 成本根因：reasoning token，不是输入长度

现象：用户从调用记录看到「输入几百字、输出九千多」。实测同一句（prompt 72 tokens）：

| 模型 | completion | reasoning | 占比 | 质量 |
|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash`（原用） | 219 | **183** | **84%** | 好 |
| `deepseek/deepseek-v4-flash` | 173 | 138 | 80% | 好 |
| **`z-ai/glm-5.3-flash`** | **36** | **0** | **0%** | 好 |

- 5.4.0 的 `openai-compatible` 引擎**无法关 thinking**：`--help` 无 `request-json` / thinking 选项，
  请求体只有 `model` + `messages` 两个字段；手注 `chat_template_kwargs.enable_thinking=false`
  也只把 reasoning 从 183 降到 131（该模型对此指令服从性差）。
- 因此唯一可行路径是**换模型**，不是改请求。按 10,431 条估：GLM 约 52 万 output token，deepseek-v4.1-flash 要 300 万以上。
- 网关侧另有偶发 `503 Service Unavailable`（裸测网关正常，`stats` 显示 failures 4280），缩小样本不必然规避，属上游抖动。

## 5. 待决 / 未完成

- 换 `z-ai/glm-5.3-flash` + 删除条目数指令 + V14 100 条回归 —— 已向用户提出，等确认。
- 全量 11 讲重译尚未开始；V14 前 90 条「规范化后新 prompt」回归那次因超时中断。
- 可复用脚本草稿：`C:\Users\27063\.dsh\.learn\run\se-cli\pipeline.ps1`（已创建，尚未跑通全流程）。
