---
id: "29eaaec7-65e1-4e4f-b2cc-a9fe0fb72a1d"
title: "LaLFD 课程：按字幕时间点定位教材页的操作程序（第 42 课 SVD 实例）"
description: "把「第 N 课第 M 分钟在讲什么 / 课本第几页」这类请求变成可重复流程：字幕 srt 位置与 en/cn 取舍、教材 OCR md 的 `<!-- page: 书页 -->` 标记约定、PDF 页 = 书页 + 5 的偏移，以及第 42 课 12:30 落在 §I.8 AV=UΣ → A=UΣV^T 的完整实例。"
status: "active"
created_at: "2026-11-29T16:53:39.765Z"
updated_at: "2026-11-29T16:53:39.765Z"
content_hash: "b5d66ca8a731297da0099e26510e79fe4789efbc4079237f9f105ca73c460a41"
source_paths:
  - "Desktop/课程文件/Linear-Algebra-and-Learning-from-Data/01-教材/Strang_LaLFD_part002_p051-100.md"
  - "Desktop/视频/42-新MIT 线性代数_机器学习 7.7-奇异值分解(Singular Value Decomposition).mkv"
session_ids:
  - "d33345b6-bae1-4c98-bc7e-2e4cf7a81d32"
memory_body_ids:
  []
---

# LaLFD 课程：按字幕时间点定位教材页

适用请求：「第 N 课第 M 分钟在讲什么、课本第几页，看字幕就行」。一次查询的答案本身是易腐的，可复用的是下面这套坐标系与约定。

## 资料位置（Windows 本机）

- 视频 + 字幕：桌面 `视频\` 下，一讲一个 `.mkv`，同名 `.en.srt` / `.cn.srt`（带序号与 `00:12:27 --> 00:12:30` 时间轴）。文件名形如 `42-新MIT 线性代数_机器学习 7.7-奇异值分解(Singular Value Decomposition).mkv`。
- 教材：`课程文件\Linear-Algebra-and-Learning-from-Data\01-教材\`，原书 PDF 无文本层（pypdf/pymupdf 抽 0 chars），因此配套 OCR 转出的 Markdown，按 PDF 页段切成 `Strang_LaLFD_part00N_pXXX-YYY.md` 与 `Strang_LaLFD_p251-264.md` 这类分片。
- 路径前缀在两次工具输出中分别出现 `C:\Users\27063\Desktop\...` 与 `D:\Desktop\...`，两块盘上可能都有副本或存在映射；动手前用 `pwd` / `ls` 确认当前生效的那一份，不要凭记忆拼绝对路径。

## 核心映射规则

1. 教材 md 每页开头有 HTML 注释标记：`<!-- page 061: 书页 56, §I.8 The Singular Value Decomposition ... -->`。左边是 **PDF 页**，右边是 **书上印的页码**，两者差值固定为 **+5**（PDF 61 = 书页 56）。回答「课本第几页」一律报**书页**，括号里附 PDF 页，避免用户翻错。
2. 定位流程：先在某一份 part md 里 `grep` 章节名（如 `Singular Value Decomposition`）拿到所有命中行号 → 再 `grep '<!-- page'` 拿页标记行号 → 两者按行号对齐，得到「该节从哪一页开始」。
3. 字幕定位：按时间轴二分/就近取整分钟，读出该句英文；再前后各取 30–60 秒构成上下文，才能判断「这一句在做什么」，孤立一句往往只是过渡语。
4. 结论要落到「跨页/页内第几段」这一粒度，并给出下一句的动作（例如「下一句才右乘 V^T」），比单点页码有用。

## 字幕质量坑（重要）

- **以 `.en.srt` 为内容依据，`.cn.srt` 只作参考**。中文 srt 存在机器翻译 **prompt 泄漏**：正文里混入「你是一名高级计算机科学与专业数学领域的专业翻译……遇到文字描述的算术步骤时换成简洁公式，例如 a加b除以二变成 a+b/2」这类指令文本。已知污染点在第 42 课 12:32–12:34 与 13:12–13:13，正好在常被问的时间窗内。看到突兀的「翻译」「公式化」措辞就当脏行丢弃，不要当成 Strang 的话引用。

## 已解实例：第 42 课 12:30（SVD）

- 12:01–12:11 把逐向量的 $Av_i=\sigma_i u_i$ 按列拼成矩阵；12:14–12:25 写出 $AV=U\Sigma$；**12:27–12:30「That's what that amounts to.」是这段合并的收尾**；12:32–12:44 两边右乘 $V^T$ 得 $A=U\Sigma V^T$；12:49 总结「matrix form / vector at a time form 是同一件事的不同写法」。
- 对应教材 §I.8：**书页 56（PDF 61）** 是 $Av_i=\sigma_i u_i$ → $AV=U\Sigma$（式 1、式 2）；**书页 57（PDF 62）** 是 Example 1，从 $AV=U\Sigma$ 右乘 $V^{-1}=V^{T}$ 得 $A=U\Sigma V^{T}$（式 3）。
- 因此 12:30 停在书页 56 末段、57 的门口；只翻一页则翻 **书页 57 / PDF 62**，那里有完整推导与 $\sigma_1=3\sqrt5,\ \sigma_2=\sqrt5$ 的算例。
- 后续线索：13:16 起 Strang 转向 $A^T A$（「the cool idea is to think of A transpose A」），对应 **书页 58（PDF 63）** 起——即 SVD 从「存在」到「可算」的那一步。

## 证据行号

- `课程文件\Linear-Algebra-and-Learning-from-Data\01-教材\Strang_LaLFD_part002_p051-100.md:739` — `<!-- page 061: 书页 56, §I.8 ... AV=UΣ -->`
- 同文件 `:809` — `<!-- page 062: 书页 57, §I.8 ... Example 1、A=UΣV^T -->`；`:828-834` 为右乘 $V^T$ 得 SVD 标准式的原文。
- 同文件 `:880/:976/:1016/:1085/:1171` — 书页 58/59/60/61/62 的后续页标记，可用于继续向前对齐。

## 相关文档

- `20029bd9-c71c-417f-819d-e5f1ef0854dd` — 教材 md 批量渲染/上传管线（同源资料的另一条处理链）。
- `4c110760-5f7f-4543-814b-f94df47dfa71` — LaLFD 译文仓图片 base64 内嵌与九槽位约定。
