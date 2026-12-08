---
id: "75bb2cfe-38cc-443a-9a93-633bc315e954"
title: "度量三公理稿 v2 重写：MarkText 导出崩溃的根因、KaTeX 校验脚本与两端终态（2026-11-17）"
description: "接续 e88479db（v1 交付）：用户报「格式有问题」后 v2 重写的实测根因（$$ 在 MarkText 导出 PDF 失败）、```math fenced block 改造、KaTeX 全量解析脚本落点与检查项、v2 行数/字节/md5 与两端路径、旧 PDF 保留策略，以及未完成的 PDF 复验与后续提案。"
status: "active"
created_at: "2026-11-16T17:44:31.868Z"
updated_at: "2026-11-16T17:44:31.868Z"
content_hash: "f0981e48480cf86fc5b59e87b1d145bafe1f103d0692239a5b4671c68c4d1d12"
source_paths:
  - "Desktop/课程文件/待处理文件夹/数学/metric-axiom-independence-度量三公理不可省的证明方法.md"
  - ".dsh/.learn/run/katex-check/check.cjs"
session_ids:
  - "367b5112-510a-4925-84aa-a2d826e7df71"
memory_body_ids:
  []
---

# 度量三公理稿 v2：格式崩溃根因与校验管线（2026-11-17）

前序：`e88479db-d5a6-467b-adf9-8469ce63bd38`（v1 交付：独立性构造、M1「两条半」、两端路径、MarkText 单实例限制）、`2599e582-c753-4908-962d-f8858602d4b4`（v6 原稿结构）。本文只记 v1 → v2 之间新增的、可复用的部分；数学内容仍以稿子本体为准，不在此复述。

## 触发与判定

- 用户在 v1 交付后给出两点：目录 `…/实分析/课程问题`（v1 已放对，用户二次确认）与「格式有问题，/learn-translate」。
- `/learn-translate` 命中 skill `learn-translate`（约 133 次使用）。按其铁律判定：块级公式禁用 `$$`，必须用 ```math fenced block（铁律 6）；交付前必须做 KaTeX 全量解析（铁律 32）；形态 B 四问缺一问即未完成（铁律 27/28）。

## 两个根因（均由 v1 稿实际暴露）

1. **直接导致 PDF 崩溃**：v1 有 6 处 `$$...$$` 块级公式。MarkText 的 markdown-it-katex 在表格与引用块上下文中遇到 `$$` 会渲染成字面文本或「无效数学公式」，用户 01:23 导出的 PDF 即坏格式产物。
2. **体例缺项**：v1 只回答 Q1 本质、Q2 公式，缺 Q3 现实承重（Mathlib 弱化结构族 + 消失测试）与 Q4 四层坐标（L1 上游 / L2 平行 / L3 实现 / L4 前沿，每层带坐标）。

另有一处内容级修正：§二 原把中文 `\text{不存在只引用其余两条的证明}` 写在公式块内。KaTeX 会告警且可能显示 tofu，v2 把中文移出公式、由正文承接。

## 校验脚本（以后每篇交付复用）

- 路径：`C:\Users\27063\.dsh\.learn\run\katex-check\check.cjs`
- 依赖：katex 0.19.1，装于同目录；Node v24.15.0 / Python 3.13.9。
- 调用方式：`throwOnError: true` 全量解析，非抽样。
- 检查项与 v2 实测结果：
  - 控制字符（铁律 37，基线全 0）：BEL / BS / TAB / VT / FF 均为 0
  - 禁用标记：`$$` 残留 0；`\[` 或 `\]` 残留 0
  - 提取统计：行内公式 105；math 块 10；`$` 奇偶异常行 0
  - KaTeX 解析：0 失败
  - 结论：PASS

注意脚本只覆盖公式与字符层面；Q1–Q4 是否齐全、体例标注是否沿用原稿 `〔定义〕〔公理〕〔元定理〕〔已证〕〔推导〕`，仍需人工核对。

## v2 终态与两端一致性

- Windows：`Desktop/课程文件/待处理文件夹/数学/metric-axiom-independence-度量三公理不可省的证明方法.md`
- Linux：`/home/tianque/桌面/待处理文件夹/数学/实分析/课程问题/metric-axiom-independence-度量三公理不可省的证明方法.md`
- 规模：198 行 / 12988 字节；两端 md5 均为 `e2dd33b9ea178cdbc39b0e87ea5d263f`（v1 为 139 行 / 10494 字节 / `e94edfb25ba256e4d75bcb67fe7b38ff`）。
- 坏格式 PDF 未删除，改名保留为 `…证明方法.OLD-BAD-FORMAT.pdf`（992777 字节），避免与新版混淆；Linux 目录下同时留有原稿 md/pdf 与 `backward-induction-check.py`。

## 未完成 / 待确认

- PDF 复验：v2 导出需用户在 MarkText 手动重做；SSH 侧只能确认 md 落盘与 md5 一致，无法确认窗口渲染。若仍有一处异常，需用户给行号。
- 下一步提案（用户尚未拍板）：把「完备性不可从三公理推出」写成独立笔记，用 $X=(0,1)$、$x_n=1/n$ 在 $X$ 内无极限作为原稿 §四「存在型结论推不出来」的首个具体实例，把 §四 与 §五 的分界线钉死。
