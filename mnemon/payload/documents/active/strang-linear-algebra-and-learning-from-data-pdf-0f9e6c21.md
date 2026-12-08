---
id: "0f9e6c21-34d5-45dc-961b-a1e2e3505918"
title: "Strang《Linear Algebra and Learning from Data》版本取证：全书无排版版 PDF，官方仅 86 页 typeset 节选；600 dpi 扫描件的 OCR 文字层不可用于读公式"
description: "LaLFD 教材「电子版」取证结论与扫描件质量实测：官方仅 9 份 86 页 typeset 节选（math.mit.edu/~gs/learningfromdata/），GitHub/libgen/Anna's 全是扫描；Acrobat Paper Capture 文字层公式严重损坏；桌面 A4 24MB 版与 25MB 源图像字节相同，仅改页面尺寸。"
status: "active"
created_at: "2026-12-07T12:24:06.452Z"
updated_at: "2026-12-07T12:24:06.452Z"
content_hash: "aa9e2522f9cc80af0b0d91d878f8945457fe8cc0108f6bc1e18b7962bf4f9fdf"
source_paths:
  - "Desktop/Strang_线性代数与数据学习_600dpi_A4可打印.pdf"
  - "Desktop/Strang_官方排版版节选"
  - "Desktop/课程文件/Linear-Algebra-and-Learning-from-Data/01-教材"
  - "Desktop/课程文件/Linear-Algebra-and-Learning-from-Data/llms.txt"
session_ids:
  - "1abb4936-2b58-42e7-ba91-b794dbce8089"
memory_body_ids:
  []
---

# Strang《Linear Algebra and Learning from Data》版本取证（2026-12-07）

> 触发：用户要求「下载官方 PDF」，随后质疑「这个 24MB 的比我那个 25MB 的还厉害？」。
> 结论先行：**这本书从未发行过数字排版版（typeset）全书 PDF**；官方只放 9 份分章选段（共 86 页）；网上流传的全书都是扫描件，且其文字层是 Acrobat 批量 OCR，公式不可读。

## 1. 官方源：只有 86 页 typeset 节选

唯一权威出口 `http://math.mit.edu/~gs/learningfromdata/`（首页 25 个链接逐个核验）。该页的 PDF 全部零图片、CM* Type1 字体、公式为矢量对象，可搜索可复制：

| 文件 | 页 | 字/页 |
|---|---|---|
| `dsla_toc.pdf` | 3 | 1493 |
| `dsla_preface.pdf` | 5 | 2613 |
| `dsla1-1.pdf`（§I.1） | 7 | 2177 |
| `dsla1-2.pdf`（§I.2） | 5 | 2125 |
| `dsla7-1.pdf`（§VII.1 DNN 构造） | 12 | 2569 |
| `dsla7-2.pdf`（§VII.2 CNN） | 10 | 2659 |
| `dsla_dlnn.pdf`（essay） | 5 | 1611 |
| `lfdsols.pdf`（习题解答） | 36 | 1146 |
| `errata14.pdf`（勘误） | 3 | 1515 |

- 落地目录：`C:\Users\27063\Desktop\Strang_官方排版版节选`（9 份，2.7 MB，文件名带中文前缀与页码范围）。
- 该目录下另有 `bibliography09.pdf`、`SIREV_review.pdf`、`siam.pdf`（书评/前言类，非教材正文）。
- 下载坑：`lfdsols.pdf` 用 curl 单连接会在 ~156 s 断流（0.005 MB/s）；改用带重试的 `fetch_file` 才拿到完整 0.8 MB / 36 页。

## 2. 不存在其他排版版：三路独立排查

- **GitHub**：遍历 40+ repo / 3845 tree entry / 1160 个 PDF，命中 4 份，全是扫描：`nyonyoko` 26 MB、`phekdey` 31 MB、`jimmy1999` 20.6 MB（`creator=FreePic2Pdf`，0 字符）、`Tibo-vagenBird` 镜像。
- **libgen**：5 个 md5 全试，全部 0 字符 / 0 字体 / 每页 1 图。
- **Anna's Archive `.gl`**：索引里就是上述同一批 md5；`/md5/...` 带 `?&check=1` 的第二跳被 DDoS-Guard 拦成 403（第一跳能拿 `__ddg*` cookie，第二跳仍 403）——即站内下载对本网络不可用，只能换镜像/种子。
- **出版社**：`wellesleycambridge.com` / Wellesley-Cambridge Press 官网只卖纸书，无 ebook 出口（页面链接集合里无任何 ebook/PDF 字样）；`studibuch.de` 403。
- 对照：同作者《Introduction to Linear Algebra》第 5 版在 GitHub 有完整 PDF（如 `CuPidev/EE16A` 仓库），本书没有——是「确实不存在」，不是「没找到」。

## 3. 全书扫描件的文字层是 Acrobat Paper Capture，公式已坏

`fitz` 直读 content stream 的证据（448 页那份）：

```
每页:  q / 3948x5072 DeviceGray JBIG2Decode /Im0 Do   → 600 dpi 1-bit 二值，无损
文字:  全部 "3 Tr"（PDF invisible render mode，视觉不可见，仅可搜索）
字体:  HiddenHorzOCR / Times-Roman
producer: "Adobe Acrobat 10.1.16 Paper Capture Plug-in"
```

典型破损（原文 → OCR）：`x₁ = 0` → `x3 = 0`；`0x₁+0x₂-x₃` → `Ox1 + Ox2 - x3`；`A⁺b` → `A+ b`；`AᵀA` → `AT A`；`(AᵀA)⁻¹Aᵀ` → `(AT A) - 1 AT`；`Σ_{p,q,r}` → `L L L gpqr`；`xᵀSx` → `xT8x`；`≤` → `~` / `::;`。全量抽样 439 页中 **132 页**含扁平化数学记号。

**结论：该文字层只能用于粗粒度 grep 定位（找页码/章节），不能用来读或复制公式。**

## 4. 桌面 24 MB A4 版 vs D 盘 25 MB 源：图像逐字节相同

| | 源 `D:\edg\` 25.2 MiB | 桌面 A4 24.2 MiB |
|---|---|---|
| 页数 | 448 | 448 |
| 页面 | 474×609 pt（非标准） | 595×842 pt（A4） |
| 图像 | 3948×5072 JBIG2 | **同一字节**（抽样 p0/p50/p120/p250/p400 全同） |
| 文字层 | 943,228 字符 | 943,226 字符 |

差异只有两处：① 页面尺寸改为 A4，版心按 `原图等比缩放到 559×718pt` 居中、页边距 18pt，打印即 1:1，不再由驱动胡乱缩放；② 用 `save(garbage=4, deflate=True, clean=True)` 重写文件结构（去掉未引用对象），并顺带把 `x 1` 中间的 OCR 空格清理成 `x1`（284/295 页各 1 处）。

**教训（用户当场追问的点）**：重写结构 / 改页面尺寸 **不等于提高画质**。汇报时必须说「更适合打印」，不能说「更清晰」；若只在屏幕上读，D 盘源文件完全等价，桌面那份没有额外收益。

另一份被删掉的 `Strang_LaLFD_原版600dpi_448页.pdf`（474×609pt）与 A4 版图像同源，保留无意义。`D:\迅雷下载\` 那份 305 MB 是 96 dpi 彩色 JPEG，打印质量不可用。

## 5. 目前唯一「公式是真公式」的形态：本仓中文译本

`C:\Users\27063\Desktop\课程文件\Linear-Algebra-and-Learning-from-Data\01-教材\*.md`，10 个 md、约 5416 万字符、覆盖 410 页（缺 11 页），含 LaTeX `\begin{aligned}` 公式块与人工修正的译者注（把 OCR 的 `．`→`⊗`、`刀`→`D`、`IC`→`K`、`尹`→`F` 等写进 note）。已有渲染 PDF：part001（73 页）、part002（147 页）、part004（88 页）。抽样 p120 中文字符占 57%，可确认是**译本**而非英文原文。

可行后续：把 10 个 md 全量渲染成 A4 PDF（补 11 页）→ 一份可搜索、公式矢量、可重排版的中文 410 页版本；或用 600 dpi 扫描重跑 Tesseract 数学模式重建文字层（只能提升可读性，不会变成「电子版」）。

## 相关文档

- `5d0f9179-e51a-4081-9d18-cca6b7fd45a1` — 同一课程的 page marker（书页号+节号）映射取证与 §→页反查表
- `97154b26-4dee-417e-ae29-fe5cfd9463ff` — 密度闸门实测（其中「无原书 PDF」正是本轮的取证对象，现已补齐）
- `7db506bc-35e4-463c-a6d9-fad7566382c0` — 全库 KaTeX 解析闸门 handoff
