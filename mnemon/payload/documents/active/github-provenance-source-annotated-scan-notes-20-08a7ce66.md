---
id: "08a7ce66-4895-4cf1-9749-2a1dd50aa602"
title: "GitHub 课程仓库 provenance 审计与 source / annotated scan / notes 三分类约定（2026-11-12）"
description: "对 TianQue6916 名下 11 个课程 repo 做的体积与来源审计：三分类口径（notes / annotated scan / source）、profile README 的 `## What is actually mine` 落地、扫描 PDF 无文本层导致 LLM crawler 盲区、以及「1 页样本不能下全称判断」的方法论教训与待决项。"
status: "active"
created_at: "2026-11-12T16:25:50.908Z"
updated_at: "2026-11-12T16:25:50.908Z"
content_hash: "b1a8070ee478902740cce2db09219b46c15f9124a4a76ffc0ee5a914cb512180"
source_paths:
  []
session_ids:
  - "9af97530-21ef-45cd-8236-f447e1d2d933"
memory_body_ids:
  []
---

# GitHub 课程仓库 provenance 审计与三分类约定

## 结论先行

- 账号 `TianQue6916` 下 11 个课程 repo 共约 **1022 MB**，按文件树/字节启发式算出的「自有文本产出」约 **89 MB（8.7%）**；但这个百分比对扫描类仓库**无效**，因为手写批注与教材印刷页叠在同一张图片上，无法按字节分离。
- 分类从二分（mine / source）改为**三分**：
  - `notes` — 用户自己写的 md / 代码，纯文本，GitHub search 与 LLM crawler 可读。
  - `annotated scan` — 教材页 + 用户手写推导，扫成**纯图片 PDF，无文本层**；手写层是用户的，印刷页是出版社的。不给字节占比。
  - `source` — 教材/官方讲义/考卷/幻灯片原件，无用户痕迹。标 `source` 的仓库是书架，不是作品集。
- profile README（repo `TianQue6916/TianQue6916`，`README.md`）已落地：提交 `6bff455..daae380`，后修正 `daae380..43f2f9e`；本地/线上 blob 校验一致（`42388a6` → `de0af58`，8491 B → 8709 B）。新增 `## What is actually mine` 三分类段、仓库表 `Kind` 列、`## For AI agents` 的 text-layer caveat。

## 关键仓库体积（GitHub trees API 全量扫描，非抽样）

| Repo | 文件 | MB | 自有 | 第三方 | 自有占比 |
|---|---:|---:|---:|---:|---:|
| 6.041 Probability | 99 | 5.5 | 5.5 | 0 | 100% |
| 18.065 LAFFD | 153 | 36.3 | 34.4 | 0 | 95% |
| EE364a Convex Opt | 469 | 40.6 | 22.7 | 8.3 | 56% |
| CLRS Algorithms | 210 | 27.4 | 10.4 | 0 | 38% |
| 18.100B Real Analysis | 179 | 29.0 | 10.9 | 5.0 | 38% |
| 6.046J Algorithms | 212 | 18.0 | 2.8 | 0 | 16% |
| CS144 Networking | 278 | 25.5 | 1.5 | 21.2 | 6% |
| ITILA Information Theory | 770 | 645.9 | 0.6 | 645.3 | 0.1% |
| CSAPP | 8 | 84.6 | 0 | 84.5 | 0%（annotated scan） |
| 6.042J MCS | 8 | 24.6 | 0 | 24.5 | 0%（annotated scan） |
| Strang LinAlg（扫描） | 6 | 84.8 | 0 | 84.8 | 批注密度低 |

## 硬事实（已开图/已统计确认）

- 11 个课程 repo 内 `.jpg` / `.jpeg` / `.heic` 数量为 **0**；全部 571 个 `.png` 都是 PDF 页渲染（`01-讲义/lec01/fig/p03.png`）、官方 slide 转图（`02-slides/l1/mgp00001.png`）或教材插图（`01-教材双语翻译/assets/fig_208_figIV1.png`）。没有手写照片。
- `6.042J/扫描件/第18章 随机变量（扫描·按页码重排33页）.pdf`（19.2 MB）的 p.750：教材页 + 手写推导链，从二项分布推到 `f_{n,p}(k)=C(n,k)p^k(1-p)^{n-k}`、Stirling 近似、`P(R=dn) ~ 1/√(2πnα(1-α))·2^{-nH(α,p)}`、`H(α,p)=αlog(1/α)+(1-α)log(1/(1-α))`。这是用户笔记的真实形态：**annotated scan**，而非独立笔记本。
- `Information-Theory/04-snapshots/` 的 612.9 MB 是 17 个 `00_mackay.pdf`…`16_mackay.pdf`（最大 `15_mackay.pdf` 92.1 MB），旁有 `下载清单.txt`。占全账号约 60%，GitHub 对单 repo 有 ~1 GB 软限制，clone 成本高；MacKay 原书作者官网免费，镜像几乎无额外价值。
- 扫描 PDF 的 `text chars: 0`（6.042J 33 页、Strang 第 1 册 58 页均如此）→ GitHub code search、LLM crawler、GitMCP 按 `llms.txt` 找到路径后只能拿到文件名，拿不到内容。文本面（md）可检索，图片面是黑的。
- Strang 第 1 册（44.7 MB，58 页）全量图像统计：彩色像素占比中位数 0.000%，最高 0.09%（p36）；页边深色密度 0.09%–0.24%。这说明**批注密度低**，不能说明**没有批注**。

## 方法论教训

- 用 1/58 页样本下全称判断（曾写 `Plain scan, no annotation.`）是错的，已撤回；用户纠正原话：**「没有纯扫描，只是笔记有点少罢了，不要乱写啊」**。
- 低密度 ≠ 零；抽样结论必须与全量统计并列陈述，或明确标「未验证」。
- `annotated scan` 本质上不能按字节算 provenance，README 里因此对这类仓库不给百分比。

## 待决 / 未验证

- `Information-Theory/04-snapshots/` 去留：A 保留 / B 删除并给作者官网链接（646 MB → 33 MB）/ C 拆独立 repo 并 archive；倾向 B。
- `## Current focus` 的课程顺序仍是占位，等用户给真实顺序。
- Strang 第 2 册（50 页）未逐页验证。
- 百分比口径：`.srt` 字幕计入 `notes` 可能高估；EE364a `05-补充习题` 的 114 个 `.py` 是否为官方 starter code 未确认。
- OCR：用户计划之后有额度时用 AI 图像识别直接做，不走 `ocrmypdf` + tesseract（中文手写体识别率有限）。

## 相关文档

- `d253aa88-9a5f-4be6-8b4a-c6cd58806153` — 2026-11-09 的 description/topics/llms.txt/LICENSE 元数据改造；本审计是在其「llms.txt 指向真实内容」设计上发现的文本层盲区。
