---
id: "f72c97d4-9047-4688-8c01-832a9699bb4c"
title: "MarkText 打开教材 md 的两类渲染降级：base64 大图与 math 围栏（LaLFD 实测，2026-12-07）"
description: "LaLFD 教材 md 在 MarkText 0.24.0 里出现第二类渲染缺陷：12 张 base64 内嵌图（4.45 MB，占全文 95.5%）被当纯文本渲染。含实数表、非本次改动引入的取证法、对端 preferences.json 四个数学开关实测、页眉行「p N ｜」模板裁决，以及远端另一会话并发改同一文件（ce3836e）时的 stash→pull→精确字符串重放处理序与四端 md5 验证。"
status: "active"
created_at: "2026-12-06T16:49:35.183Z"
updated_at: "2026-12-06T16:49:35.183Z"
content_hash: "82299dbbbd6f7e5ae6ec65ed6626f53547352e400e231eb81695fc137a193b25"
source_paths:
  - "Desktop/课程文件/Linear-Algebra-and-Learning-from-Data/01-教材/Strang_LaLFD_part002_p051-100.md"
  - ".dsh/plans/session-865841d3.md"
  - ".dsh/.learn/run/lalafg"
session_ids:
  - "865841d3-5551-42ca-a732-5cbf899eb2c0"
memory_body_ids:
  []
---

# MarkText 打开教材 md 的两类渲染降级（LaLFD，2026-12-07）

> 对象：`Desktop/课程文件/Linear-Algebra-and-Learning-from-Data/01-教材/Strang_LaLFD_part002_p051-100.md`（当时 HEAD `63e63d9`，3701 行）。
> 相关既有文档：`4c110760`（图片 base64 全量内嵌的判据与工具链）、`97154b26`（密度闸门）、`5d0f9179`（page marker rich）。
> 本文只记本轮新增、且**不是**由本轮 diff 引入的两类渲染降级，以及两处过程裁决。

## 1. 缺陷二：base64 内嵌图被 MarkText 当纯文本渲染

现象：在 MarkText 里，图片位置显示为整段 `![name](data:image/png;base64,...)` 源码文本，而非图片。这是与本轮公式问题**无关的独立缺陷**。

### 实数（本机量测，非估算）

| 行号 | 字符数 | 图 |
|---|---|---|
| 370 | 384,823 | `fig-lalafg-03-static` (png) |
| 374 | **1,254,437** | `fig-lalafg-03-anim` (gif) |
| 389 | 183,101 | `fig_51_p56` |
| 1192 | 479,903 | `fig-lalafg-04-static` |
| 1196 | **1,117,025** | `fig-lalafg-04-anim` (gif) |
| 1202 / 2237 / 2499 / 2553 / 2624 / 3154 / 3195 | 各 13–28 万 | 另 7 张 |

- 12 张合计 **4,664,996 字符 = 4.45 MB**，全文 4,884,235 字符 ⇒ 图占 **95.5%**，正文仅约 214 KB。
- 结构检查：12 张均为**单行超长字符串**，无一张被换行截断（`不以 ) 结尾` 的异常行数 = 0）。所以不是写出时被截断，而是 MarkText 侧的渲染判定。

### 取证法：先证明「不是本次 diff 引入」

`git diff` 里 `base64` 命中 **0** 处，两处术语改动与 10 行页眉改动均不碰图片行；`git log` 追到图片由 `0227dcc sync(18.065): 7 files · 01-教材` 引入。凡「渲染异常」先做这一步，可避免把历史缺陷算到当前改动账上。

### 未裁决：三条处理路径

| 路径 | 做法 | 代价 |
|---|---|---|
| A | 压到 300 KB 以下（动图掉帧/减色），md 仍单文件自包含 | 只改图不改结构，符合「图必须 base64 内嵌」铁律 |
| B | 12 张外置到 `01-教材/_assets/`，md 改相对路径 | git 可管、三端同步没问题，但 md 不再自包含 |
| C | 不动，接受在 MarkText 里是代码块 | 零成本，渲染缺陷留档 |

倾向 A，但**阈值未确认前不下结论**——需先查明 MarkText 对 data URI 的大小/格式阈值。GIF 动图的 `.py` 源码与 md 同目录，故 B 亦可落地。

## 2. 缺陷一：块级公式 — 对端 MarkText preferences 实测

对端 `~/.config/marktext/preferences.json`：

```
texMathDollars          = True    ← 唯一打开的数学档（行内 $...$ 正常即由此解释）
texMathDoubleBackslash  = False
texMathGfm              = False
texMathSingleBackslash  = False
codeBlockLineNumbers    = True    ← 截图里代码块左侧行号「1」
sourceCodeLineNumbers   = True
codeFontSize            = 21
```

即四个数学开关只开行内 `$` 一档；块级三档全关。未决：`` ```math `` 围栏是否受这四个开关控制，还是 muya 引擎另有一套判定——此结论尚未回收，勿据本文断定。

## 3. 页眉行模板裁决：`p N ｜` 必须带空格

- 体例模板见 `format.md` 4.5.3：`p 62 ｜ §X.Y`（页码 + 空格 + 全角竖线）。
- 仓内既有 42 条页眉行全是 `p N ｜`（带空格）；仅 8 条习题页残留 `p N, `（逗号）。
- 因此「把 `, ` 换成 `｜`」按字面会产出 `p 52｜`，造成体例分裂。**裁决：补空格**，体例一致优先于指令措辞。改后 `p N ｜` = 50、无空格版 = 0。

## 4. 远端另一会话并发改同一文件时的处理序（可直接复用）

提交前 `git fetch` 发现 `131d826..ce3836e`，远端改动的**正是同一 md**（248 行 = 149 增 99 删，3651 → 3701 行，来自另一个 session）。本机有未提交的 10 行改动。

处理序：

1. `git stash` 备份本机改动（stash `note9-header-terms-10lines`，本地版 5,025,621 bytes 留档）。
2. `git pull --ff-only` 到 `ce3836e`。
3. **不用行号定位**，用**精确字符串匹配**在新版本上重放同一批替换（3 组：8 + 1 + 1 处）；在 3701 行版上同样全部命中。
4. 复验：`p N ｜`=50、逗号残留=0、`math` 围栏=179、`note`=14、行数=3701、`git diff --numstat` 恰为 10/10。
5. commit + push → `ce3836e..63e63d9`，再 `git stash drop`。

关键点：跨会话并发下，**改动以「内容锚点」而非「行号」表达**才能安全 rebase 到新版；行号在远端增行后必然漂移。

## 5. 四端同步验收（实例）

同一 commit `63e63d9`，四处 md5 逐字节一致 `da494941842318054184c14445eb8859`：

| 位置 | 验证 |
|---|---|
| Windows Desktop（编辑源） | HEAD `63e63d9` / md5 同上 |
| `D:/gh-publish/线性代数与数据学习 18.065` | pull `Already up to date` / md5 同上 |
| Linux `~/桌面/课程文件/Linear-Algebra-and-Learning-from-Data` | pull ff 后 10 增 10 删 / md5 同上 |
| Linux `/media/OS/课程文件/课程仓镜像/Linear-Algebra-and-Learning-from-Data` | 同上 |
| GitHub `origin/main` | push `ce3836e..63e63d9` |

提醒（易踩）：Linux 侧 MarkText 打开着这个文件时**不监听外部修改**，改完必须关掉重开才能看到新内容。
