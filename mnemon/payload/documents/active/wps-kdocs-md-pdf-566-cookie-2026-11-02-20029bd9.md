---
id: "20029bd9-c71c-417f-819d-e5f1ef0854dd"
title: "WPS 笔记库（kdocs）同步与 md→PDF 渲染管线：566 份上传、cookie 持久化、成本模型（2026-11-02）"
description: "2026-11-02 工程记录：把 D:/gh-publish 下 566 份 bilingual/教材 md 同步进 WPS 知识库（7 新库 + 4 旧库复用，0 失败）；含按 id 对齐的 live↔快照↔GitHub 三方核对结论、headful→CDP 重设 37 个 cookie 实现 headless 免扫码、marked+本地 KaTeX+chrome page.pdf() 渲染管线的设计与实测成本模型（918KB/5.2s/篇，566 篇≈507MB/49min），以及 Node 正则反斜杠被吃等踩坑。遗留 A/B/C 口径待用户拍板。"
status: "active"
created_at: "2026-11-02T09:21:53.748Z"
updated_at: "2026-11-02T09:21:53.748Z"
content_hash: "0ae206fce61bc69399741ae97e29b50e8e9a7a0cf8b4f09d8103b85cd4aa2e31"
source_paths:
  - "wps-pull/md2pdf.js"
  - "wps-pull/lib.js"
  - "wps-pull/run-all.js"
  - "wps-pull/measure-pdf.js"
  - "wps-pull/render-samples.js"
  - "wps-pull/upload-project.js"
  - "wps-pull/diff-trees.js"
  - "wps-pull/fetch-live.js"
session_ids:
  - "5532d981-64e2-458b-ae43-f3e79d7fb34e"
memory_body_ids:
  []
---

# WPS 笔记库（kdocs）同步与 md→PDF 渲染管线（2026-11-02）

工作目录 `C:\Users\27063\wps-pull`（临时工具集，非产品代码）；源内容在 `D:\gh-publish`。相关既有文档：KaTeX/bilingual 公式门禁 `7d0177fb-0299-4407-ba48-2a93f8f319c8`、教材补图流水线 `ad6df72a-866f-4126-83f0-47947d005b98`、kb 发布通道 `fd45c9c9-17af-4373-8995-56698ec8abda`。

## 1. 判断依据：WPS 打开 md 是源码态

实测把 `.md` 传进 WPS 知识库，正文按**纯文本源码**显示（`# 标题`、`**加粗**` 原样可见，工具栏显示「无语言」）——WPS 不做 Markdown 渲染。因此「md 可读」与「md 可检索」在 WPS 侧是两件事，PDF 化是为解决前者。

## 2. 三方核对（按 `id` 对齐，不按路径）

再拉一份 live 树与 9-23 快照 diff：

| 库 | 快照 | live | 结论 |
|---|---|---|---|
| CSAPP `0suHP9Mz` | 541 | 541 | 零差异 |
| 6.042J `0sJjOpKR` | 544 | 544 | 零差异 |
| 18.06 `0sQtGddZ` | 58 | 57 | 删了 `第二章 线性方程组的求解/0-55_22.pdf`，该页已并入 GitHub 第 1 册 58 页合并 PDF，无损 |
| 6.006 `0stDYtvu` | 0 | 0 | 空库 |

与 GitHub 一致性用 `/Type /Page` 实际计数（**不读 README 声明**）：CSAPP 7+27+38=72 ↔ 100 张扫描件去重 72；6.042J 33 ↔ 53 去重 33、教材 920；18.06 第 1 册 58 ↔ 58 单页；索引条目↔docx：CSAPP 442↔441+根、6.042J 491↔490+根。

唯一实质差异：**18.06 第 2 册 36 页库内无源**——本地 `_kdocs/sheets/…p056-105__h001-008.jpg` 有切图痕迹，属库外来源，无法从 GitHub 侧重建。报告落盘 `D:/gh-publish/_kdocs/reconcile-20261102.md`。

方法学教训：页数核对要以 PDF 对象结构计数为准，README/索引里的数字是二手声明，会与实物漂移。

## 3. 上传（566 份，0 失败）

7 个新库 + 4 个旧库复用，全部按原目录结构落位：

`Information-Theory 33→0s7AloIL`、`6.046J 63→0skCXBov`、`18.100B 61→0sJPPHrq`、`EE364a 76→0sbT1VLk`、`LaLFD 63→0sN7Z2yj`、`6.041 94→0sV7CSNC`、`CS144 121→0sdLcs1k`；旧库 `Algorithms 50`、`CSAPP 2`、`6.042J 2`、`18.06 1`。

## 4. 免扫码：headful 登录 → CDP 重设持久 cookie

长期痛点（每次 headless 都要扫码）的解法：先在 headful 完成一次登录，通过 CDP 把会话的 **37 个 cookie 重设为持久 cookie**（带过期时间写回 profile），之后 headless 启动直接复用，无需再扫。要点是「重设」而不是「导出/注入」——直接把已有 cookie 的 session 标记改成持久化，避免域/路径匹配失真。

## 5. md→PDF 管线

链路：`marked` 解析 md → **本地 KaTeX**（不走 CDN，批量场景无网依赖）→ 内联 `katex.min.css` 与其余 CSS 成单文件 HTML → `chrome page.pdf()` 出 PDF → 同名 `.pdf` 与 md 并排。

- 公式规模：这批稿子共 **184,151 处** `$...$`，离线渲染是硬要求。
- 关键分支：中文说明误包在 `$...$` 里时**不交给 KaTeX**，用 CJK 字符检测直接返回 `null` 保留字面（`/[　-〿一-鿿＀-￯]/`），否则 KaTeX 会喷 `unicodeTextInMathMode` 并把中文排成公式。这比事后过滤告警更省事。
- 验收口径：页内 KaTeX 节点数、`katexErr`、图片数与破图数、横向溢出（`overflowX`）。

实测（公式密集样本 lec20，475 处公式）：**406 个 KaTeX 节点、0 错误、23 图 0 破图、无横向溢出、4.9 MB**，截图里 `G = (V, E)`、`deg u = |Γ(u)|` 是真数学排版。

## 6. 成本模型

抽样 8 个文件（含 2.9 MB 的 LALD 大件）：**平均 918 KB / 5.2 s 每篇**（大件 28 s、小件 1.7 s，方差极大）。外推 566 份 ≈ **507 MB / 49 min** 纯渲染，再加上传时间。结论：全量跑是「一小时级」而非「一天级」，瓶颈在体积与上传而非 CPU。

## 7. 踩坑

- **正则里的反斜杠会被传输链路吃掉**：`/(?<!\)\$([^\n$]{1,400}?)\$/g` 落到文件后成为 `/(?<!\)\$...`，Node 报 `SyntaxError: Unterminated group`。写含 `\$` / `\/` 的正则后必须重读文件确认字节，再 `node --check`。（同类现象已在 `7d0177fb` 记录的 KaTeX 链路出现过，是环境级问题而非单点。）
- 文件写入工具 `create` **不能覆盖已存在文件**（`File already exists … Cannot overwrite`）：改脚本要先删再建，或改用能覆盖的写通道。
- CDP 固定端口复用会撞车：`ERR CDP down on 12014` + `bind() … 0x271D`（Windows 端口/权限拒绝），批量脚本需要端口探测或失败重试。
- 中文路径 + 长文件名在 `read_image` / 文件清单里易被截断（`probe-alg046-lec20-asyn.png` 实际是 `…asynchr.png`），按前缀 glob 取名而非拼字符串更稳。

## 8. 遗留决策（待用户拍板）

PDF 覆盖面三选一，均未执行：

- **A 全量双份**：每份 md 旁放同名 `.pdf`。阅读最好，代价 507 MB + ≈1.5 h；风险是 WPS AI 检索同吃纯文本与 PDF，重复召回。
- **B 选择性双份**（建议）：只给教材/讲义/题解（6.041 教材 chunk、LaLFD、EE364a、6.046J 讲义、6.042J 第18章）生成，跳过 README/索引/字幕，约 200 份 / ~200 MB。
- **C 不做 PDF**：md 保留（可编辑、检索友好），阅读靠本地/GitHub。

倾向 B 的理由：md 的价值在可编辑 + 纯文本检索，PDF 的价值在排版可读，两者不必对每份文件双份；README 与章节索引转 PDF 纯属浪费。
