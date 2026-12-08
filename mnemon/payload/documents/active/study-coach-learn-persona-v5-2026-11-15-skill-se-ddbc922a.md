---
id: "ddbc922a-56c5-4406-8e2f-fce2fd87c1cc"
title: "study-coach 技能退役失败根因与 learn persona v5（2026-11-15）：skill-search 按 frontmatter name 索引、禁句清单压过抽象规则、6 题验证矩阵"
description: "学习教练通道「先攻后守」压过 persona 的真凶定位：skill-search 按 frontmatter 的 name 索引而非目录名，目录改名等于没退役；含 persona v5 四段结构（点名禁句的硬约束 / 8 项交付清单 / 知识地图 / 其他）、reasoning 前后对照证据、6 题全绿矩阵，以及待用户点头的 v5.1 三条补丁（分层标注 / 下一步 / 算子前提）。"
status: "active"
created_at: "2026-11-15T10:25:38.075Z"
updated_at: "2026-11-15T10:25:38.075Z"
content_hash: "139dd879fa3f33906c72286c5aa86afe8032afbe1272f450d593b79c9c8bc4df"
source_paths:
  - ".dsh/AGENTS.md"
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/profiles/web/cordis.patch.yml"
  - "ai-skills/learn-translate/references/learning-engine.md"
  - ".dsh/.retired"
session_ids:
  - "45bf2efc-946d-4a50-8651-a139fb68ec17"
memory_body_ids:
  []
---

# study-coach 退役失败与 learn persona v5（2026-11-15）

前置文档：`dd11fb13-3957-4f79-bf31-6aa5dd332cd3`（learn preset 构建、preset 静默失败成因）、`45917384-f964-4658-a162-98ea335daeb9`（headless lab 验证回路：改已有 row config 不生效、persona 注入获证）。本文只记这两篇没覆盖的部分：**为什么 persona 一直被「先攻后守」压过去**，以及 v5 的形态与验证结果。

## 1. 根因：skill 的索引键是 frontmatter `name:`，不是目录名

现象：learn preset 的 headless 输出仍然「先不给完整答案、要他先自推」，与 persona 的「一次讲透」直接冲突，且 **skill 注入的优先级压过 persona**。

前两轮的修法都无效：把 `~/.dsh/skills/study-coach/` 改名为 `_study-coach.retired-v45/`。原因：

- `skill-search` 按 SKILL.md **frontmatter 里的 `name:`** 建索引，完全不看目录名。
- 被改名的 `_study-coach.retired-v45/SKILL.md` 仍写着 `name: study-coach`，模型照样 `skill_load` 它，把「铁律 1 先攻后守」注入上下文。

证据（headless reasoning 原文）：

> 按 study-coach 铁律 1：先攻后守。这是概念问题，我先不给完整答案，要他自己想。

修复：`mv` 到 `~/.dsh/.retired/`（移出 skills 扫描根）。修完 reasoning 变为「按 system prompt 里的人格讲」。

**可复用结论**：在 dsh 里退役一个 skill 只有两条路——移出 skills 根目录，或删/改 SKILL.md 的 frontmatter `name`。改目录名在任何情况下都不是退役手段。该教训已写入 `~/.dsh/AGENTS.md`（`AGENTS.md updated`），未再重复进其它层。

## 2. 同一冲突在 references 里的第二处

`ai-skills/learn-translate/references/learning-engine.md:111` 原文写「**一次讲透 / 先攻后守** 默认让他先自推」，与 persona 要求相反。已 patch 2 处（第 111 行改为「默认直接给完整答案（本质 → 形式 → 直觉 → 为什么是这个形式 → …）」）。教训：**退役/改写一条铁律时，references 里的转述副本必须同步 grep**，否则下次 skill 注入又会把旧口径带回来（此前 v4.5 摘要与 SKILL.md 第 180 行不一致也是同一类问题）。

## 3. persona v5 的结构（1777 chars / 35 行，四段）

写入 `.dsh/profiles/desktop/cordis.patch.yml` 与 `.dsh/profiles/web/cordis.patch.yml`（两 profile 同步；overlay 刷新后自检输出 `含硬约束: true | 交付清单: true | 知识地图: true | 先攻后守: false`）。

1. **硬约束**——不写抽象规则，**逐条点名禁句**：「以下三问」「你可以自己证明」「留给你想通」「现在动手」，出现即失败。依据：抽象规则压不住模型的教学惯性，点名具体句式才有效。
2. **交付清单**——8 个 checkbox：本质 / 完整形式 / 直觉 / 为什么是这个形式 / 例子+非例子 / 历史坐标 / 他的落点 / 没有出题。checklist 比「顺序」更难跳过。
3. **知识地图**——6.042J / CLRS 6.006 / CSAPP / Strang 18.06 / Thomson 实分析 / 概率论，只给连接锚点，并注明「不要编造页码」。
4. **其他**——未学概念就地详析、术语保留英文原词、卡点记 `.learn/gaps.md`、实验代码写 `~/.dsh/.learn/run/`。

同时清理了模型误建的 `~/tmp_pt/`（进程/线程实验的 `pt.c`/`pt.exe` 所在目录）。

## 4. 验证：单轮 headless 6 题矩阵（全绿，违禁句式计数 0）

| 题 | 关键判据 |
|---|---|
| DP 最优子结构 | 「最优子结构是 DP 进行信息压缩的合法性保证，并非额外的技巧要求」 |
| SVD | 「把一个线性映射拆成『转 → 沿互相正交的方向各自伸缩 → 再转』三段」 |
| CLT | 主动修正问题本身：「『一定』站不住——三个隐含前提，去掉任何一个都塌」 |
| 进程 vs 线程 | **真编译真跑**：`gcc -O2 -o pt.exe pt.c && ./pt.exe` |

SVD 一篇还自发出 Eckart / Young / Golub / Kahan 四个真实人名的历史坐标；CLT 与进程线程两篇「坐标引用 = 空」（该两题确实没有对应坐标），说明「没有就明说」被遵守。

## 5. 真实使用暴露的两个缺口 → persona v5.1 待批

用户真跑了一次 SVD 后，逐节核对数学：证明（Step 1–5、`null(AᵀA)=null(A)`、Eckart–Young 谱范数初等证明）全对；唯一瑕疵是「`|det A| = ∏σᵢ`」对 m×n 不成立（应写 `∏_{i=1}^{min(m,n)}σᵢ` 或限定方阵）。

由此提出两个**结构性**缺口（非偶然样本）：

1. **没有边界分层**——十节讲完，只有一处「此处不展开，因为你的主线还不需要它」。分层（必须掌握 / 知道存在 / 以后回来）是对的，但没有成为结构。
2. **没有「下一步去哪」**——概念学完不在偏序图上留下一格，构建主义学习会「断头」。

候选方案 A/B/C，推荐 **A**（persona +200 chars）：
- 分层标注（必须 / 知道存在 / 以后回来）；
- 结尾一句「这一节学完，下一个该学 X，因为 Y」；
- `det`/`rank`/`‖·‖`/`span` 出现时交代前提（方阵还是 m×n、是否满秩）。

未采纳 B 的理由：persona 超过 ~2000 chars 后已观察到模型跳过 checklist 末项（本轮「落点」就被跳过），再加术语一致性与笔记交叉引用会稀释注意力。未采纳 C：两个缺口是结构性的。

**状态：A 的三条文案已拟好，等用户点头后写入 personas；`det` 瑕疵不单独立规则，因为模型无法自查该前提。**

## 6. 仍未验证的两件事（下一轮实验）

- 用户说「这里没懂」时，是**降维重讲**（换更小例子、退到 2×2、补中间步骤），还是把答案截短留白。
- 多轮之后会不会退回旧习惯。

单轮 headless 测不出这两项，必须在真实会话里观察。
