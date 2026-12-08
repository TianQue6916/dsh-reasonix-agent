---
id: "c91cea18-559a-4d01-98f9-8235ba25b21b"
title: "aigc-deslop：论文体 essay（学术格式+引用核实）与 PaperPass 提交流程 — essay-3-并发（2026-11-08）"
description: "essay-3《座位预约系统的超卖成因与修复顺序》的制作记录：用户对\"真论文格式+引用+标准字数\"的要求、分节写作节奏、self_diagnose 从 FAIL 23 到 PASS 0 的修正路径、可复用论文骨架与 10 条核实文献、md→docx 导出与 PaperPass 查重提交的实操坑（登录态、file input、字符数口径）。"
status: "active"
created_at: "2026-11-07T17:55:25.092Z"
updated_at: "2026-11-07T17:55:25.092Z"
content_hash: "654f938e48b4e05242a93daa5606b1c03c2003f023a2848b1779246157844f37"
source_paths:
  - "projects/aigc-dslop/out/essay-3-并发.md"
  - "projects/aigc-dslop/out/essay-3-并发.docx"
  - "projects/aigc-dslop/scripts/self_diagnose.py"
  - "projects/aigc-dslop/replace_docx.py"
session_ids:
  - "c0296972-f2bf-4360-ade8-b80e2f9ce01c"
memory_body_ids:
  []
---

# aigc-deslop 论文体系列：essay-3-并发 制作与查重提交记录

关联既有文档：`3b13e9af-bf7c-4ed1-988b-f2705728bb8a`（双规则集、self_diagnose 口径、essay-1-v4 通过记录）。

## 坐标

- 项目 `C:\Users\27063\projects\aigc-dslop`；正文在 `projects/aigc-dslop/out/essay-3-并发.md`，成品 `out/essay-3-并发.docx`（45,319 B）。
- 检测脚本 `scripts/self_diagnose.py`，导出脚本 `replace_docx.py`（均须在项目根下按相对路径调用；从 `C:\Users\27063` 直接写 `scripts\self_diagnose.py` 会 Errno 2）。
- 本篇标题《座位预约系统的超卖成因与修复顺序》，最终 3877 汉字 / 150 句 / 60 段。

## 用户对本系列的明确要求（essay-3 起）

1. 格式与引用必须像真正的论文（不是科普长文）：摘要、关键词、中图分类号、分节正文、参考文献。
2. 字数尽量对齐标准期刊论文（本篇 3877 汉字，比前两篇约 3000 字更长）。
3. **一次性别写太多**：改为分节交付，用户明确抱怨过"卡在核实文献、输出很长"。

## 分节写作节奏（有效）

每批 700–1500 汉字，累计：708 → 1451 → 1899 → 2901 → 3852。四到五批可到 3800+ 汉字，同时保持接受度。

## 可复用论文骨架

摘要 200 字（把故障拆成 N 个环节）/ 关键词 5 个 / 中图分类号（数据库方向 TP311.13）/ 1 引言（故障经过 + 本文与教材案例的差别）/ 2 相关工作（4 小节各对应一篇文献）/ 3 系统与现象（表结构字段 + 并存的写入路径）/ 4 路径分析（按"快照读→索引范围→隔离级别→重试"逐层）/ 5 缓存与库的偏差 / 6 修复顺序 + 修复后暴露的新故障 / 7 结语 / 参考文献。

正文取向：写"系统怎么坏"，不写"应该怎么做"；结论句放在最后一节（本篇支点：超卖是约束缺失，死锁是顺序不一致；约束让问题可见）。

## self_diagnose 迭代路径

- 首版 7330 字符：20 违禁 + 3 项缺失 → FAIL 23。分布：`那一X`×6、分号×4、三项排比 X、Y、Z×4、`这一X`×3、`这套X`×2、被动 `被X了`×1；缺第一人称、模糊限定词（比较/差不多/基本上/不太/挺）、口语化过渡（也就是说/换句话说/比如说）。
- 修正手法：把"那一晚""这一点""这一条"改写为具体时间/具体单点描述；分号拆句；并列三项改两项或改散句；补第一人称经验句、模糊限定、口语过渡。
- 之后 4 项（全为三项排比）→ 1 项 → PASS 0 violations（aigc-deslop SKILL.md v3.2 标准）。
- 末版统计：mean_len 27.7 OK / cov 57.3% OK / burstiness −0.272 / short<15 18.7% / conn top 同时×9、因为×4、故×2、但×2；机器套话密度 0.14 处/千字。
- 教训：违禁命中主要来自**标题式短语与并列罗列**，而非长难句；改这两类即可收敛。

## 已核实文献（10 条，卷期页码经 web_search 核对）

1. Berenson et al. *A critique of ANSI SQL isolation levels*. SIGMOD 1995: 1-10
2. Cahill, Röhm, Fekete. *Serializable isolation for snapshot databases*. ACM TODS 2009, 34(4): 20:1-20:42
3. Gray et al. *Granularity of locks and degrees of consistency*. IFIP 1976: 365-394
4. Helland. *Idempotence is not a medical condition*. ACM Queue 2012, 10(4): 30-46
5. Kung, Robinson. *On optimistic methods for concurrency control*. ACM TODS 1981, 6(2): 213-226
6–10. 依次 Bernstein 1987、Kleppmann 2017、Garcia-Molina 2008、王珊 2014、姜承尧 2013（这 5 条的完整题名/卷期未留在本记录中，复用时需重查）。

## PaperPass 提交流程与坑

- 站点 `https://www.paperpass.com`，需登录态。调试 Edge 使用 `--user-data-dir=C:\Users\27063\.dsh\edge-aigc`，登录态会掉。
- 症状识别：页面跳 `/login` 时 `input[type=file][accept=".doc,.docx,.pdf"]` 不存在，Playwright `set_input_files` 报 30s Timeout —— 不是选择器写错，是没登录。
- 登录后 `/panel/index` 上出现 file input，可 programmatic 选文件 + 填标题；**图形验证码与「提交检测」由用户手动完成**，脚本只负责选文件与轮询结果。
- 字数口径：页面显示"共6724字符 / 文章字数 6724 字"，按 Word 字数统计（不计空格）；限制 300 字–15 万字。本篇 3877 汉字 ≈ 6724 字符（含标点、代码标识符，约 1.7 字符/汉字）。

## 待观察

- 尚无查重率/AIGC 检测结果（提交后未回传）；
- 字符数与汉字数的换算比只在单篇上验证过一次。
