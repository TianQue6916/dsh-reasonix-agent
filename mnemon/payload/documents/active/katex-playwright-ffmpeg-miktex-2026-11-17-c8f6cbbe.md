---
id: "c8f6cbbe-68ec-4457-91d1-7d1db8c16fce"
title: "KaTeX 静态图 → 联动动图：Playwright 逐帧 + ffmpeg 渲染管线，与 MiKTeX/提权限制（球套球插图，2026-11-17）"
description: "2026-11-17 实现记录：为「球套球」笔记插图搭出可复用管线——HTML+内联 SVG+KaTeX → Playwright 逐帧截图 → ffmpeg 合成 mp4/gif；含 playwright 自带 ffmpeg 缺失的绕行、MiKTeX 缺 grfext.sty 且禁提权导致 TikZ/manim 两条路线被否决的理由，以及「共享变量联动优于并排两段动画」的设计判据。"
status: "active"
created_at: "2026-11-17T10:44:44.726Z"
updated_at: "2026-11-17T10:44:44.726Z"
content_hash: "278c0d62efed8eb796ce5cde7b82c63f6df06bdf47d134a1ccec464ba09911e8"
source_paths:
  - "Desktop/课程文件/待处理文件夹/数学/球套球-静态总图与联动动图.md"
  - "Desktop/课程文件/待处理文件夹/数学/paneldemo/dual.html"
  - ".dsh/.learn/run/figs/manim-demo/demo.html"
session_ids:
  - "6a25ed66-f269-4018-9e07-14f66acf4f31"
memory_body_ids:
  []
---

# KaTeX 静态图 → 联动动图渲染管线（球套球插图，2026-11-17）

## 场景

为「球套球」（$d_p(x,y)=|x-y|^p$，$p\in[1,2]$ 时内球被外球吞没、$p>2$ 时越界）的实分析笔记产出插图。原始需求只是「两张静态图」，最终演进为：一张静态总图（两图拼接）+ 一段联动动图（两面板共享同一变量 $p$），全部内嵌进同一份 md。

可复用部分不是这个数学结论，而是**从 HTML/SVG 出高质量动画的管线**，以及本机上两条被否决路线的具体理由。

## 管线（实测可用）

```
HTML + 内联 SVG + KaTeX 公式
        ↓  render(t) 一个纯函数，t∈[0,1] 决定整帧
Playwright 逐帧截图（page.screenshot → f000.png … f040.png）
        ↓
ffmpeg 合成 mp4（+ 调色板法出 gif）
```

关键点：

- **单帧即纯函数**：`render(t)` 内部只读 `t`，所有几何量（内圆半径、标尺长度、蓝点位置）由 `t` 推导，不依赖上一帧状态。这样每一帧都能单独取出来当静态图，动图与静态图同源，不会出现「动图和配图数字对不上」。
- **帧率与帧数**：41 帧 / 49 帧量级的短循环（4 秒上下）足够表达「连续变化」，文件也只有 100–500 KB。
- **GIF 要调色板**：直接 `-i frames/%03d.png out.gif` 会糊且大；先 `palettegen` 再 `paletteuse`，388 KB 且色带干净。
- **poster 帧**：顺手把 `f000`/中间帧导出为 `poster.png`，用于 md 里的静态缩略或封面色。

## 本机两个环境坑（决定了技术选型）

1. **Playwright 自带 ffmpeg 缺失**：`C:\Users\27063\AppData\Local\ms-playwright\ffmpeg-1013\ffmpeg-win64.exe` 不存在，因此 `record_video` 直接抛 `Executable doesn't exist`，并提示 `playwright install ffmpeg`。
   绕行：不修复、不用 record_video，改**逐帧截图 + 系统 ffmpeg**（本机可用的是 `/d/Octave-11.3.0/mingw64/bin/ffmpeg.exe`）。副产品是控制力更强——帧可复现、可单独取用、可任意改帧率，不受录制器编码策略影响。
2. **MiKTeX 损坏且本会话禁提权**：缺 `grfext.sty`，自动补包写注册表被拒（`error 5`），修它需要管理员权限装全包，而该会话提权被禁。
   因此 `tikz-ball-nesting.tex` 写好了也编译不了；**且判定不值得修**：KaTeX 已用同一套 Computer Modern 字形渲染，视觉等价，TikZ 只剩「矢量 PDF」和「与 LaTeX 源码同构」两项收益，仅在投期刊/需无限放大时才需要。
   同理 manim 装不上（缺 cairo，且不能提权），用上面的 HTML 管线做同效果近似品。

## 设计判据：联动 > 并排

需求原话是「两张静态图各生成一个动态演示，然后拼成四张也可以」，最终做了**共享变量联动**而非并排两段独立动画。

理由（可直接复用到任何「两图讲同一变量两个侧面」的场景）：并排两段独立动画丢掉了最关键的对应关系——观众必须自己记住「左边现在多大」再去看右边；联动时该关系在画面上直接可见：左面板 $r-d$ 标尺右端越过竖直参考线的**同一帧**，右面板蓝点正好穿过 $\rho=0.5$。视觉同时性替代了记忆负担。

配套的几何约定也值得记：第一条标尺 $r=1$ 从圆心量；下面两条 $r-d$ **从 $y$ 量**，右端即内球右缘——所以 $p=1$ 时右端落在参考线上（贴住），$p>1$ 时越过去。这是「球套球被打破」的视觉形式。

## 交付与校验

- 主文档：`球套球-静态总图与联动动图.md`（1 110 433 字节，两张媒体全内嵌），两端 md5 一致（`2b7a3ad74674ac92c989e955890afeb3`）后才算完成同步。
- 静态总图：`fig-two-panel.png`，2878×1332（两图拼接，左几何右参数）。
- 动图：`paneldemo/dual.gif`（493 KB）、`dual.mp4`（217 KB）、`poster.png`；驱动源码 `paneldemo/dual.html`，改一行即可重跑别的参数区间。
- 验证方式：md 内 KaTeX **全量解析**（基线 0 失败）+ 检查 `$$` 计数与 `$` 奇偶行（`math 块: 1`、`$ 奇偶异常行: 0`），全 PASS 才写入笔记库。

## 结论

对这组图，静态两张 + 一段联动动图就是最终表达；TikZ 矢量 PDF 与 manim 都不做。可复用的是管线与判据，不是这次的数学内容。
