---
id: "c7a5b6ef-b130-4fb0-bbaa-c8a8fbe5d247"
title: "扫描版教材选源与 600 dpi 无损重建：DjVu 优于预烘焙 A4 PDF 的量化判据与 ddjvu→img2pdf 管线（Strang LaLFD 实例）"
description: "以 Strang《Linear Algebra and Learning from Data》的 451 页 DjVu 为实例，给出扫描书的选源判据（有效 dpi = 像素宽 ÷ 版心英寸；体积÷页数 5–30 KB/页 为二值+字典压缩最优区）与可搜索 PDF 的无损重建链（ddjvu -format=tiff -eachpage → img2pdf，弃用 ddjvu -format=pdf），含 JB2 共享字典、RGB 8bpc 灰度页、word-level bbox 文字层三个关键实测。"
status: "active"
created_at: "2026-12-07T18:57:08.712Z"
updated_at: "2026-12-07T18:57:08.712Z"
content_hash: "fcec856ee0ff31c5be6d144c4399862ab439f45f5f57c498ecb853eecde97bc4"
source_paths:
  - ".dsh/.learn/run/lalfd_src/book.txt"
  - ".dsh/.learn/run/lalfd_src/chk.py"
  - ".dsh/.learn/run/lalfd_src/dump.txt"
session_ids:
  - "3a46c48d-6b84-4dc7-b515-d43d96995678"
memory_body_ids:
  []
---

# 扫描版教材选源与 600 dpi 无损重建

实例：Gilbert Strang《Linear Algebra and Learning from Data》(2019)，同一本书的多个"电子版"之间的质量裁决与重建。同书的版本取证结论见 `0f9e6c21-34d5-45dc-961b-a1e2e3505918`（不存在官方排版版全书 PDF、OCR 文字层不可用于读公式）；本文补充的是**选源判据**与**重建管线**，两者互补。

## 1. 判定「哪一份更好」不能看文件大小，要看三项物理量

| 指标 | `教材.djvu` | 桌面 A4 版 |
|---|---|---|
| 页数 | **451** | 448 |
| 图像原生像素 | 3828×5424 | 3948×5072 |
| 声明 dpi | 600 | 600 |
| 页面尺寸 | 459.36×650.88 pt（≈6.38×9.04 in，未拉伸） | 595×842 pt（A4，图像被放大到版心） |
| **有效 dpi** | **600** | **479** |
| 位深 | 435 页 1-bit + **16 页 RGB 8bpc** | 448 页全 1-bit |
| 二值编码 | **JB2 共享字形字典** | JBIG2 单页独立 |
| 文字层 | TXTz 444 处（`djvutxt --detail=word` 可导出词级 bbox） | `3 Tr` 隐形 OCR |

### 有效 dpi 的算法（这是核心判据，别信元数据里的 dpi 字段）

```
有效 dpi = 图像像素宽 ÷ 版心物理宽度(inch)
```

A4 版：`3948 ÷ (595 ÷ 72) = 3948 ÷ 8.264 = 479 dpi` —— 元数据写着 600，实际被拉伸掉 20% 密度。
DjVu 版：`3828 ÷ (459.36 ÷ 72) = 3828 ÷ 6.38 = 600 dpi` —— 像素数与页面尺寸自洽，无重采样。

**推论**：声称 600 dpi 的 A4 版是"重新流版"过的产物（图像被缩放到标准版心），必然经过重采样；原始尺寸版才可能保真。

## 2. 体积÷页数 是选源的一阶过滤（比总体积可靠得多）

同一本书的 libgen 五份记录，每页体积从 13 KB 跨到 723 KB —— **差 55 倍不是信息量差异，全是压缩方式差异**：

| 每页体积 | 判定 |
|---|---|
| **5–30 KB** | 二值 + 字典压缩（JB2/JBIG2），质量最好、体积最小 ← 取 |
| 30–80 KB | 正常扫描件 |
| **>150 KB** | RGB JPEG 或双页拼版，别下 |

由此反推总量：451 页的最优区间是 **5–8 MB**。>200 MB 的文件可直接跳过。
反面实例：319 MB / 434 页 = 720 KB/页，实测为 96 dpi RGB JPEG——五份里最差，分辨率最低还存了三个颜色通道。

## 3. 无损重建管线

```
ddjvu -format=tiff -eachpage <in>.djvu page-%04d.tif
img2pdf page-*.tif -o out.pdf
```

**为什么弃用 `ddjvu -format=pdf`**：该路径会把非二值页压成 JPEG，16 张 RGB 页有损，已实测拒绝。

**无损验证方法（必做）**：
- G4 页：转出 PDF 的 `/CCITTFaxDecode` 流与 TIFF 原始 strip **字节完全相等**（实测 83993 / 76044 / 107180 B）；
- RGB 页：PNG predictor 反预测后与源逐字节相等。

**页面尺寸自洽校验**：`pdfinfo` 报 `459.36×650.88 pt` 且 `dpi_pdf -box` 与像素数算出 600 dpi，才算没被重采样。

## 4. 文字层：要 bbox，不要纯文本

- `djvutxt` 默认导出纯文本（本案例 984 KB，445 个页块）——**没有坐标，无法叠成隐形文字层**，只能当全文 grep 素材。
- `djvutxt --detail=word` 导出词级 bbox（9.4 MB，446 个 page 块）——这是重建可搜索 PDF 的关键输入。
- DjVu 的 TXTz 段与 OCR 层不是一回事：前者是压缩文本块，需导出后才可定位。

## 5. 灰度页被量化成 1-bit 是常见隐性损失

DjVu 里 16 页是 RGB 8bpc（第 1、2、7、16、18、98、130、199、210、220、367、380、382、394、428、451 页），实测彩色像素占比 **0.00%** —— 它们不是彩图，是**灰度扫描被存成 RGB**。A4 版把这些页强行量化成 1-bit，灰阶层次丢失。检测方法：逐页 `pixmap` 后统计 RGB 通道不等像素占比。

## 6. 证据位置

- 工作目录：`C:\Users\27063\.dsh\.learn\run\lalfd_src\`（`book.txt` 984 KB / `dump.txt` / `chk.py` / `cmp5_*.png` 对比渲染）
- 产物名：`Strang_LaLFD_600dpi_原始尺寸.pdf`（459×651pt）、`Strang_LaLFD_600dpi_A4.pdf`（595×842pt）、`book.txt`
- 关键工具：`djvutxt --detail=word`、`ddjvu -format=tiff -eachpage`、`img2pdf`、`pikepdf`（读 `/Filter` 与 stream）、`PyMuPDF`（`dpi_pdf`、`pixmap`）

## 关联

- `0f9e6c21-34d5-45dc-961b-a1e2e3505918` — 同书版本取证（是否存在排版版、OCR 层可用性）
- `7db506bc-35e4-463c-a6d9-fad7566382c0` — 全库 KaTeX 解析闸门 handoff（相邻的教材处理管线）
