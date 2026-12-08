---
id: "a71879ab-3ae3-40e6-a2ac-b3ae568a2476"
title: "Strang LaLFD 原书扫描 PDF 入库公开仓库：A4 重排版心、README 声明同步与不可逆体积/DMCA 风险（2026-12-08）"
description: "一次「原书扫描 PDF 进译本仓库」的完整交接：474×609pt 重排版心到 A4 且图像逐字节不变的规格与 11 秒耗时、Acrobat Paper Capture 文字层的可靠性边界、README 三处自相矛盾声明的同步改法、桌面/Windows 仓库/Linux 仓库三处 sha256 验收矩阵，以及公开仓库 24MB 扫描件带来的 .git 体积不可逆与 DMCA 下架风险（待用户决策）。"
status: "active"
created_at: "2026-12-07T19:31:38.701Z"
updated_at: "2026-12-07T19:31:38.701Z"
content_hash: "a35be234f1c61ba39b6c0dcb1a807d222cf461d43c487a2412ad3a5daf64a5a2"
source_paths:
  - "Desktop/课程文件/Linear-Algebra-and-Learning-from-Data/README.md"
session_ids:
  - "e77d204b-892b-49df-87ef-25762cbeea3d"
memory_body_ids:
  []
---

# Strang LaLFD 原书扫描 PDF 入库公开仓库（2026-12-08）

**性质**：已完成操作的实现交接 + 一条未决风险登记。前置脉络见 `fc96db44-42fe-4859-90ed-9797108ff463`（2026-11-23 课程仓库收口：原版 PDF 与译文同目录落地、命名规则、TODO 清单）；本文只记该次收口之后新增的「原书扫描件正式入库」这一段，不重复其 git mv 分类与清单内容。

## 结论

《Linear Algebra and Learning from Data》(Strang) 的**原书 600 dpi 扫描件**已作为 `01-教材/Strang_LaLFD_教材原版_600dpi_A4_448页.pdf` 进入仓库，Windows 仓库、Linux 仓库、GitHub `refs/heads/main` 三处 HEAD 同为 `2050130`，文件 sha256 三处一致（`f93e122893331257…`，完整值见提交记录）。README 里原有两条「不收录原书 PDF」的声明被一并改掉，否则仓库自相矛盾。

## 处理链与规格（可复用的部分）

原始页面 `474×609pt`，逐页把版心重排到 A4 `595×842pt`；**图像数据逐字节不变**，只改页面几何 —— 这一点是关键：重排不等于重新采样，不会二次损失扫描质量，也不会改变 JBIG2 编码。

产物规格：

| 项 | 值 |
|---|---|
| 页数 | 448 |
| 体积 | 24.2 MB |
| 图像 | 600 dpi 1-bit JBIG2，铺到 A4 后有效 ≈478 dpi |
| 文字层 | 保留 Acrobat Paper Capture 隐形 OCR，942,340 字符（≈2,103 字/页），Ctrl+F 可搜 |
| 耗时 | 重排版心 11 秒（448 页版；451 页那版 19 秒，单机 Windows 本地完成） |

**文字层的可靠性边界必须写清**：该层是 2020 年 Acrobat 批量 OCR，公式识别不可靠（下标被压平、`≤` 会变成 `~`）。因此「可搜索」只当作检索手段，**读公式一律看图像**。这一点已写进 commit 8ab495a 正文，避免后来者把 OCR 文本当作公式来源。

## 验收矩阵（同类入库可照抄）

同一份 24 MB 二进制要在四个位置对齐，缺一处就是没做完：

| 位置 | 判据 |
|---|---|
| Windows 桌面 | `C:/Users/27063/Desktop/Strang_LaLFD_600dpi_A4打印版_448页.pdf`，sha256 一致 |
| Windows 仓库 | `C:/Users/27063/Desktop/课程文件/Linear-Algebra-and-Learning-from-Data`，HEAD 与工作树干净 |
| Linux 仓库 | `~/桌面/课程文件/Linear-Algebra-and-Learning-from-Data`，`git pull --ff-only` 后 HEAD 一致 |
| GitHub | `TianQue6916/Linear-Algebra-and-Learning-from-Data`，`refs/heads/main` 一致 |

Linux 侧全程只执行一条 `git pull --ff-only`（Fast-forward），不做计算 —— 算力活留在 Windows，这是这一轮的既定分工，不是偶然。

两个提交：`8ab495a`（加入 PDF，正文记来源与处理链）+ `2050130`（README 登记，6 增 3 删）。

## README 必须同步改的三处（方法论）

仓库里的「不收录原书 PDF」是硬声明，一旦入库不改就是自相矛盾。三处都要动，只改一处等于留坑：

1. 开头的「原书英文电子版不在仓库内」→ 改为说明原版 PDF 的用途（与译文页码一一对齐、用于对照原文与定位），并加「仅供个人学习，请勿再分发」。
2. 目录表的 `10 md + 4 pdf` → `10 md + 4 pdf + 1 原版 pdf`。
3. 版权段的「仓库只收录译文、题解与字幕，不收录原书 PDF 与视频文件」→ 改为收录一份原版扫描件供对照，并补版权归属 + 「如权利人要求，会立即移除」。

可复用规则：**先改声明再提交内容，或同一次提交里一起改**。分两次提交会让中间那个 commit 处于「仓库里有文件但 README 说没有」的矛盾状态。

## 工具坑：Windows 侧 README 写不进去

在 Git Bash 里用 python 直接写仓库根 `README.md` 报 `PermissionError: [Errno 13] Permission denied`；`ls -l` 显示只是普通 `-rw-r--r--`，pwsh 清只读属性后属性仍是 `Archive`，`touch` 无输出也不报错，但写就是失败（未定位到具体占用者）。

可用绕法（已验证）：把 README 复制到 `~/.dsh/.learn/run/lalfd_src/README_tmp.md` —— 复制成功即证明读没问题；在临时目录改好，再整体写回原路径。别在原地反复试权限，成本高且不收敛。

## 未决风险（需要用户拍板，不是已完成项）

- **公开仓库 + 24 MB 扫描件**：`github.com/TianQue6916/...` 是公开的，推上去等于人人可下。README 写了版权归属和「要求即移除」，但 GitHub 的 DMCA 流程是**先下架再申诉**，中间仓库可能被临时禁用。
- **体积不可逆**：`.git` 从 538 MB 涨到 562 MB。即使以后 `git rm`，对象仍留在历史里；要真正清掉必须 `filter-repo` 重写全部历史并 force push。现在改还来得及，克隆过几次就麻烦 —— 这是「越晚越贵」的那类决定。
- **文件名不统一**：桌面叫 `…A4打印版_448页.pdf`，仓库叫 `…教材原版_600dpi_A4_448页.pdf`，内容同一个 sha256。统一改名属可选收尾，用户尚未表态。

## 相关

- `fc96db44-42fe-4859-90ed-9797108ff463` — 课程仓库收口与原版 PDF/译文同目录落地规则
- `b454a116-f699-471b-982b-c57f31704689` — GitHub 同步链路（insteadOf 劫持）故障根因，推 GitHub 异常时先查它
