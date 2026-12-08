---
id: "0f985af1-a9be-4b02-9a54-629432ec641e"
title: "learn-translate v6（2026-11-22）：主文件 61KB→37KB 的判据/做法分层重构与执行记录"
description: "把 learn-translate 技能主文件从 61,059 B/433 行压到 37,031 B/327 行的完整 rationale：792 会话打开率证据、字节账、搬 changelog/图做法、路由表合一、八条闸门按违规频次重排、铁律 21 与契约 1 矛盾修复、CRLF 陷阱、四条校验与回滚点（STAMP 20261122-0426）。"
status: "active"
created_at: "2026-11-21T20:33:21.766Z"
updated_at: "2026-11-21T20:33:21.766Z"
content_hash: "17df8aee42332ede4af55550f981ee3cef073a596771e3b91ae0faaf8e887fc9"
source_paths:
  - "ai-skills/learn-translate/SKILL.md"
  - "ai-skills/learn-translate/references/changelog.md"
  - "ai-skills/learn-translate/references/figure-production.md"
  - "ai-skills/learn-translate/references/ironrules-process.md"
  - "ai-skills/learn-translate/references/quickstart-faq.md"
  - "ai-skills/learn-translate/_archive/v6-decision-20261122"
session_ids:
  - "65dd895e-ca7c-45f6-a8c0-d3be734758f7"
memory_body_ids:
  []
---

# learn-translate v6（2026-11-22）

前序：`d5c14916-1991-4821-a1bb-a6652c688941`（v4.1/v4.2 改名与学习科学）、`9d269862-e4bf-4c97-8fbd-58a4519289b7`（v3.3 progressive disclosure 起点）、`ee9dfd44-3279-416c-8eb5-096b9b4c1f33`（`~/ai-skills` 真源架构）。

## 1. 结论与净账

| 项 | 旧 | 新 |
|---|---|---|
| `SKILL.md` | 61,059 B / 433 行 | **37,031 B / 327 行（−39.4%）** |
| 铁律定义 | 47 | 47（一条不少） |
| 引用文件 | 22 | 22（零缺失，新增 `figure-production.md`） |
| 结构 | 契约表 + 两张路由表 + 47 条铁律速记 | 八条闸门 + 12 条契约 + 一张路由表 + 47 条铁律判据 |

省下的 24 KB **全部来自历史叙事与出图做法，没有一分来自判据**。铁律那段反而变长（17.3K → 19.2K），因为旧版把铁律 1–26 的判据拆在 `references/ironrules-*.md`、正文只留一行速记，而那几个文件一个月被打开 1 次。

## 2. 为什么该压：不是省 token，是条款被跳过

- `learn-translate` 在技能加载记录里 **135 次**，第二名仅 5 次——唯一主力技能，臃肿只此一处值得修。
- 用户一个月的纠正语里没有一条关于成本；唯一定性的一句是「要注意技能要求的每一个点，不要忽略了某个地方」。433 行、47 条铁律、22 个引用读完的概率随长度单调下降。
- 硬证据：扫 11-01 起 **792 个 session**（解压 `session.v4.jsonl.zstd`，解析 `tool/call`），统计主动打开 `references/*.md`——最高 `verification-discipline.md` 也只有 **7 个会话/月**；`workflow-core.md`、`workflow-large-scale.md`、`vision-check.md`、`ps-workflow.md`、`quickstart-faq.md`、`chapter-briefs.md`、`learning-science.md` 全部 **0 次**。

判据：**凡是「每次都要遵守」的不能只活在 references；凡是「偶尔才查」的不该占每次注入的正文。** 原文档刚好反过来。

## 3. 字节账（谁吃掉了 67.6%）

| 段 | 字节 | 占比 | 处置 |
|---|---|---|---|
| 变更记录 v5.6→v4.0 | 13,178 | 21.6% | 逐字搬 `references/changelog.md` 开头 |
| 47 条铁律速记 | 17,253 | 28.3% | 留，并把判据从 references 收回正文 |
| 图的做法（拼接/逐帧/ffmpeg） | 10,789 | 17.7% | 逐字搬新文件 `references/figure-production.md` |
| 契约表 / 路由表 / 流程 / 四问 | 19,839 | 32.4% | 留；两张路由表合一张（去掉描述列） |
| 新增 | — | — | 第 0 节八条闸门 + 第 7 节图判据 + 维护规则（+4,400 B） |

## 4. 结构决策

- **八条闸门置顶**，按**违规频次**排而非编号：术语 `English（中文）` 每次带括号 / 双语行内嵌入 / 信息不丢 / 数学格式 / 断言真跑过 / 落盘前解析真实路径 / 交付物是 md 不是散文件 / 该画图就画且四件套齐全，每条给「可机械检查的判据 + 出处」。
- 理由：被违反最多的几条（术语=铁律 3 在第 21 行、路径=铁律 39 在第 406 行、图规格埋在 147–325 行）恰好都在后半部。
- 图：正文只留「什么时候画、交什么」，做法全部下沉；`references/figure-production.md` 内容逐字保留（11,154 B，含拼接参数、`render(t)`、ffmpeg 调用）。
- 任务路由表从 22+26 行两张合一，删「一句话描述」列——该列本身在制造「读不完」的感觉。

## 5. 顺带修掉的硬伤（是错，不只是胖）

1. **铁律 21 与契约 1 正面矛盾**：一条写「宿主不派内建子代理、全转主力机 dsh」，另一条写「dsh 环境用内建 subagent」。契约 1 是 2026-11-19 实测后改的，铁律 21 没跟上。更糟的是它指向的 `references/ironrules-process.md` 原文仍写旧口径——正文说 A、引用说 ¬A。
   处置：铁律 21 标题与首段改口径（子代理活走内建 `subagent`/`workflow`，`dsh-remote` 读作内建调用），旧文段落标「【历史原文 · 已作废】」保留证据不删；`ironrules-process.md`、`quickstart-faq.md` 同步。
   教训：**改主文件铁律必须反向同步它指向的「原文」reference**，否则指针比内容更长寿。
2. `references/quickstart-faq.md` 残留「铁律 21：不用 Reasonix 子代理」。
3. `references/chapter-briefs.md` 是纯路由重复，792 会话 0 次打开（本轮未删，留待处置）。

## 6. 工程陷阱（可复用）

- **`write` 工具在 Windows 上默认写 CRLF**：演练时草案因此胖 319 字节，与旧文件 LF 不一致。替换前必须查 `CRLF=0`，否则整份文件行尾静默改变。`changelog-append.md`、`part1.md` 落盘时确实出现过 45/117 行 CRLF，已 `dos2unix` 式修正。
- **技能内容在 session 开始时注入**：改文件不影响当前会话已注入的副本，新结构要**下一个新会话**才生效。验证方式是 `skill_search("learn-translate")` 看返回的 `description` 是否为新值（索引读得到 = 文件在正确位置且 frontmatter 合法）。
- **frontmatter 静默失败最贵**：`description` 值里混进半角冒号会让整个技能加载不了。校验必须 `yaml` 真解析一次并统计值内半角冒号数（本次 0）。
- `~/ai-skills` **不在任何 git 仓库**（`git rev-parse` 报 not a git repository），所有改动只能靠手打 `.bak` 兜底——这也是 340 KB 历史垃圾的根因。`git init` 后「每步备份」可退役。

## 7. 校验清单（本次四条真实通过的输出）

```
公式总数 20，渲染失败 0 条 [PASS]        # references/tools/check-katex.js
bytes 37031  lines 327  CRLF 0
铁律定义 47/47  缺 无
控制字符 0
引用 22 个 缺失 无
frontmatter: keys ['name','description']  name learn-translate  desc len 326  semicolons 0
```

自查方法（可复用）：**定量锚点集合差 + 英文 token 集合差 + 章节交叉引用一致性**，能自动抓出「闸门 7 出处写成铁律 19，实为契约 19」「路由表合并时丢了『4–50 页手动分 2–3 批』」这类指针错误。本次共抓 7 处；另派 `reasoning_effort: "max"` 只读审稿人报 19 条，14 条成立并修（3 条严重：§7 视觉复核是死指针、`ironrules-process.md` 未同步、铁律 46 丢「审查不通过直接改文档」）。

## 8. 执行与回滚

- `STAMP=20261122-0426`；备份：`SKILL.md.bak-20261122-0426-pre-v6` 与 `changelog.md` / `ironrules-process.md` / `quickstart-faq.md` 同名 `.bak`，均在原位。
- 回滚：`cp "SKILL.md.bak-20261122-0426-pre-v6" SKILL.md`。
- 历史 `.bak` 与 `.conflict` 共 18 个文件移入 `_archive/`；决策记录在 `_archive/v6-decision-20261122/`（`README.md` / `analysis.md` / `SKILL.v6.md` / `figure-production.md` / `changelog-append.md` / `side-patches.md`）。
- 被否决的方案：**C（铁律正文整体下沉、正文只留闸门+路由，压到 15 KB）**——违背「每次都要遵守的必须留在正文」，与打开率实测直接冲突。B（只搬 changelog + 合路由表，−16 KB）零风险但图规格仍占正文、矛盾仍在。

## 9. 未完成

- 尚未用新技能跑一次**真活回归**（小翻译或一次概念讲解），重点盯两条闸门：术语每次带括号、落盘前三步路径解析。若仍漏，说明问题在判据本身而非位置。
- `chapter-briefs.md` 是否删除未决。
