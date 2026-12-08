---
id: "96430c72-3845-47c8-ae6f-8bfeb37239ce"
title: "aigc-dslop 项目首轮实测：AI 家族风格指纹存在（PCA ratio 0.596, p=0.0000），但\"改写者指纹叠加\"在家族签名层面未复现，分段交叉混合反而更差"
description: "降 AIGC 项目 aigc-dslop 的首轮可复算实验结果与工程结构：7 家族 13 篇同题语料上的置换检验、换族重写的归族归属、交叉混合对照；含归一化必要性、确定性替换设计动因、真检测器不可编程的边界声明与三条后续方向。"
status: "active"
created_at: "2026-11-02T14:58:34.387Z"
updated_at: "2026-11-02T14:58:34.387Z"
content_hash: "6f8e11d051611db62d9e2cf5214079d477268bdfc0e1c0a4fb3e6ad3c16927c7"
source_paths:
  - "projects/aigc-dslop/README.md"
  - "projects/aigc-dslop/normalize.py"
  - "projects/aigc-dslop/metrics.py"
  - "projects/aigc-dslop/dslop.py"
  - "projects/aigc-dslop/crosscover.py"
  - "projects/aigc-dslop/experiments.py"
  - "projects/aigc-dslop/gen.py"
  - "projects/aigc-dslop/gw.py"
  - "projects/aigc-dslop/out/RESULTS.md"
session_ids:
  - "d9941d4e-6620-40d7-b047-117db158a1fb"
memory_body_ids:
  []
---

# aigc-dslop 首轮实测（2026-11-02）

## 背景与依据

项目位于 `C:\Users\27063\projects\aigc-dslop`，目标是把「降 AIGC」从经验话术变成可复算的指标与确定性操作。

先读到的 skill 文档（`~/.dsh/skills/` 下）：
- `aigc-master/SKILL.md`：四阶段流程 + 126 学术模板替换 + 200 通用词替换 + 量化目标表
- `降AIGC-文科-ALH.md`：文科六步法，含 10 轮实测曲线（57.6%→80%→92%→22%→16%→99%）
- `降AIGC-理工科-ACS.md`：理工科，基于 5 篇真实论文统计（句长 27.6±4.8 字、CoV 41.9±3.9%），**明确反对把 CoV 拉到 50%+**
- `anti-aigc-2026/SKILL.md`、`anti-ai-detection/SKILL.md`：诊断分级 + unslop CLI 流水线

三份文档的共同论断：**AI 改写 AI = 叠加指纹**（三次 LLM 改写 57%→80%→92%），真正有效的是「非 LLM 的确定性子替换」（92%→22%）。本项目即针对这两条论断做检验。

## 工程结构（各文件职责）

| 文件 | 职责 |
|---|---|
| `normalize.py` | markdown → 正文散文。**不做这步会污染统计**：表格行让 CoV 从 66% 虚高到 111%，sent/par 恒为 1.0 |
| `metrics.py` | 20 项指标 + 文档声称的基线区间 + OK/低/高 判定 |
| `rules/academic.tsv`（23 条）、`rules/general.tsv`（54 条） | 列 `pattern/candidates/source/note`；note 以 `RISKY` 开头默认不启用 |
| `dslop.py` | `diagnose` / `apply`：只替换不生成。多候选按 `(段号, 出现序号, pattern)` 的 blake2b 选，跨机器可复现且局部不均匀，避免全局统一替换制造新签名 |
| `gw.py` | gateway 客户端，纯标准库 |
| `gen.py` | 同题多模型语料生成 |
| `crosscover.py` | stylometry 风格空间：bigram TF-IDF + 6 项结构量 |
| `experiments.py` | 三问实验：指纹是否存在 / 改写后跟谁 / 混合能否分散 |

语料：同题（GCN 交通流预测）、同 prompt，7 家族 13 篇（族内 1–3 篇）。生成时 Qwen、Kimi 等多族大量 503，实际分布：deepseek 2 / MiniMax 2 / moonshotai 2 / Qwen 1 / stepfun 1 / xiaomi 2 / z-ai 3。

## A. 家族指纹是否存在 —— 存在

置换检验 2000 次：

- 原始高维余弦空间 within/between ratio = **0.9248**，p = 0.0000
- **PCA-8 空间 ratio = 0.5960**，p = 0.0000；置换分布 mean=1.0004、std=0.0213

解读：高维余弦整体趋同、掩盖结构，降维后才显出「同族更近」。结论「显著小于 1」成立；ratio 绝对值因每族样本仅 1–3 篇，**不可外推**。

## B. 换模型重写，指纹跟谁 —— 不跟改写者

源文本 `z-ai_glm-5-3-flash__s0`，对各族质心余弦距离（基线 0.30–0.37）：

| 改写者 | 对源族(glm) | 对改写者本族 | 产物最近族 |
|---|---|---|---|
| deepseek/deepseek-v4.1-flash | 0.639 | 0.298 | z-ai (0.639) |
| MiniMaxAI/MiniMax-M3 | 0.552 | 0.362 | z-ai (0.552) |
| moonshotai/Kimi-K2.6 | 0.564 | 0.361 | z-ai (0.564) |

改写产物对改写者本族的相似度**等于随机文本基线**。故「AI 改写会叠加改写者指纹」在**家族签名层面**未复现。但抹除原族签名只做到 0–14%，其中 deepseek 版几乎原样保留原签名（CoV 40.7%→36.5%，属「没怎么改」而非「改得好」）。

## C. 分段交叉混合能否分散指纹 —— 不能，反而更差

max-sim-to-centroid（越低越难被归到某一族）：

- 原文 **0.6413**
- 整篇重写 deepseek 0.6394 / MiniMax 0.5523 / Kimi 0.5638
- **分段混合 0.6152**

即用便宜模型交叉覆盖指纹在这次数据里不成立，不如让改写力最强的那一个整篇做。**该结论需完整重跑验证**：混合稿中 Kimi、deepseek 两段遇 503 回退成原文，实际只有 2/4 段被改写。

## 工程踩坑记录

- `crosscover.py` 里中文多行 `print("...")` 被写坏成跨行断字符串，报 `SyntaxError: unterminated string literal (line 199)`；`edit` 的 old_str 匹配失败（文件里是真实换行），最后用脚本按行号重写才修好。
- 调 gateway 重写整篇时，把家族 key（如 `deepseek_deepseek-v4-1-flash`，下划线）直接当 model 传，触发 `400 unsupported_model`；换成斜杠形式 `deepseek/deepseek-v4.1-flash` 才通。**key 命名（存储用下划线）与 model 名（调用用斜杠+点号）必须区分**。
- 长 prompt（>2000 字符以上）在部分 provider 上失败，短句（~1000 字符）正常。

## 边界（必须随结果一起引用）

1. 真检测器（知网/万方/Turnitin）不可编程访问，**全程只有 proxy 指标，给不出任何「红率」**。把 0.55 说成「降到 55%」是假的。
2. 每族 2–3 篇，只有「显著小于 1」成立，绝对值不可外推。
3. C 结论有回退污染，需完整重跑。
4. 无人类正样本：0.55 是好是坏目前无从判断。

## 后续方向（按性价比）

1. **补对照（纯算力）**：每个改写者出 3 版测力度分布；让同族写另一主题测「主题效应」。若「同族异题」距离 > 「异族同题」，A 结论要重写——这是当前最大漏洞。
2. **人类基线**：需要至少 5 篇真实人类中文论文正文，整条 pipeline 才有参照系。
3. **工程落地**：不再加多模型改写，把 `dslop.py` 做成 `diagnose → 确定性替换 → 复测 → 报告` 的闭环 CLI。
4. 若要核实完整 126+200 规则表，需取 `voidborne-d/humanize-chinese`（当前只核了 23+54 条）。

结果已落盘：`out/RESULTS.md`、`out/experiments.json`。
