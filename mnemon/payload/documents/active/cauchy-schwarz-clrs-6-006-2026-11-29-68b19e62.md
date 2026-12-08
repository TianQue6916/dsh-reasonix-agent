---
id: "68b19e62-7df0-4f95-9217-d5b7f3ad6ef3"
title: "Cauchy–Schwarz 年份一手考证 + CLRS 官方中文版术语对照（6.006 续译 2026-11-29）"
description: "两条可复用的考证结论：Schwarz 1888 系中文三手误传（实为 1885 二次型/内积空间版本，EM 记 1884；积分形式是 Bunyakovsky 1859），以及 CLRS 官方中文版用「散列表/散列函数/装填因子」与本项目「哈希表」定案的差异清单与维持理由。附「未一手核实」字样即待办的检索判据。"
status: "active"
created_at: "2026-11-28T17:38:33.288Z"
updated_at: "2026-11-28T17:38:33.288Z"
content_hash: "8212e69f03d0794f671f524aba7632131e69e66f095e8342daa0cfaced9852ab"
source_paths:
  - ".dsh/.learn/run/c6006chunk/glossary-ch11.md"
  - "01-教材/clrs_chunk07_p243-282.md"
session_ids:
  - "9a32a513-898e-4a38-ac53-6d06e360ded2"
memory_body_ids:
  []
---

# Cauchy–Schwarz 年份一手考证 + CLRS 官方中文版术语对照

> 场景：6.006 CLRS 双语译注本续译（chunk07 = p243–282，Ch10 尾 + Ch11 Hash Tables）期间，用户指出「这些任务怎么都没有调用 websearch」。补查后两条判断都被推翻或改写。
> 相关文档：`a5dc23b9-7bdd-40aa-bdae-5b853cbdfad0`（A 类术语判据 v3 与 6.006 续译起步实测，含 Ch11 术语选词裁决与印刷页=PDF页−21）。

## 一、Schwarz 年份：1888 是中文三手误传，且内容也错

原稿（`TBB_part010_p451-500.md:271`）写「Schwarz 1888 年独立重证积分形式」，并自标「卷期页码均未一手核实」——这句标记本身就是「该查没查」的待办。

一手/近一手线索：

- Encyclopedia of Mathematics, *Bunyakovskii inequality*：Bunyakovsky 早在 **1859** 发表；该不等式在 H.A. Schwarz 的工作中出现「as late as **1884**」，且未引用 Bunyakovsky。
- Kichenassamy, *Apodictic discourse and the Cauchy-Bunyakovsky-Schwarz inequality*, Ganita Bharati 42 (2020)（hal-03643571）：Schwarz **1885** 通过二次型给出结果，打开几何解释之路。
- arXiv 2312.03478 与 IMSc Math Student 2019：积分形式 = Bunyakovsky 1859；Schwarz 是**独立**的 1885 工作。

结论：**1884 与 1885 之差是「提出 vs 发表」的年份差**；中文资料（科普中国/百度百科系）独有的「1888」属三手转述，且把 Schwarz 证的**二次型/内积空间**版本错说成积分形式。

已落地：`part010:271` 改为「Schwarz 1885 年独立用二次型证出内积空间版本（Encyclopedia of Mathematics 记作 1884，属提出与发表年份之差）」；`TBB_part012_p551-600.md:158` 原本写 1885 一般内积形式，**正确，不动**。改后全库仍 41775 行、奇数 `$` 行 0。

## 二、CLRS 官方中文版术语 vs 本项目定案

补查结果：官方中文版用 **散列表 / 散列函数 / 装填因子**（知乎逐节对照官方版：作者注明「按考研大纲翻译成散列表……散列是意译，哈希是音译」；`load factor` 官方作「装填因子」，也作装载因子）。社区主流（hello-algo 术语表等）为 **哈希表 / 哈希冲突 / 负载因子**。

本项目**维持哈希系定案**，但理由从「仓库内多数票 39:5 + 6.006 讲义叫法」换成了可检验的：

1. 这是**双语对照本**，英文原词每次都写出，中文取音译或意译不影响术语定位，只影响中文句子顺不顺。
2. 改回「散列表」需动仓库 39 处「哈希表」，已有 diff 全部重来，收益仅为与官方版逐词一致。

7 条官方版差异已列成清单，存于 `.dsh/.learn/run/c6006chunk/glossary-ch11.md` 第 5 节——将来若真做「与官方版逐词对齐」的版本，这就是唯一要改的表，不必重查。

## 三、可复用的检索判据

- 文档里凡出现「未经检验」「未一手核实」「待查」「等文献」字样，**就是待办**，当场 `web_search` 查掉，不许留标签挂着。
- 「仓库内多数票 + 课程讲义叫法」只能作辅助证据，术语/史实类判断须先查权威源（官方译本、Encyclopedia of Mathematics、原始论文）。
- 译文里改数学记号（哪怕「上下文人更顺」）属越界；忠实原文 + 括注是正确处置。

## 来源文件

- `.dsh/.learn/run/c6006chunk/glossary-ch11.md`（官方版差异 7 条清单）
- `01-教材/clrs_chunk07_p243-282.md`（chunk07 交付件，1507 行 / md5 `4b37e16a`，已推 GitHub `1239d1c`）
- `TBB_part010_p451-500.md:271`、`TBB_part012_p551-600.md:158`（Schwarz 两处）
