---
id: "5c336e13-bdb9-4dd3-82b2-77177efae2fa"
title: "mpv-lazy 在 240Hz 10bit 笔电上的画面调优：spline36 零代价、dither 10bit、profile-cond 整数倍判据与 RIFE 失败边界（2026-12-06）"
description: "Windows RTX 5070 + 240Hz 10bpc 内屏上 mpv-lazy 20260510 的实测调参：缩放内核吞吐对比（spline36 与 bilinear 同为 131fps）、dither-depth=10 必要性、vsync_auto profile-cond 从 >3.2 改为整数倍取模判据的验证方法、RIFE/TensorRT 补帧不可用的证据与结论、插帧功耗成本，以及\"播放器不用换\"的上游版本核对。"
status: "active"
created_at: "2026-12-06T11:25:11.721Z"
updated_at: "2026-12-06T11:25:11.721Z"
content_hash: "e955f8ab4b2d912e517fc6ddc91d240ef1870ae45296b1f002c659127d9eec4d"
source_paths:
  []
session_ids:
  - "1aa02822-7cb4-48ca-9489-b8a2865680ac"
memory_body_ids:
  []
---

# mpv-lazy 240Hz / 10bpc 画面调优（2026-12-06，Windows 天阙九泉）

**性质**：实测调参记录 + 取舍理由。目标机：Windows 天阙九泉（`win-jiuquan`），RTX 5070 Laptop，内屏 240Hz / 10bpc（swapchain `R10G10B10A2_UNORM`）。播放器：`D:\mpv-lazy\mpv-lazy`（mpv-lazy-20260510 / hooke007 mpv_PlayKit）。
**关联**：另一台 Linux X1C7 60Hz/8bpc 上的 mpv 部署与 dither/deband 取舍见 `f49fea30-8b99-47b2-ace5-2da00dd2c86c`（那一版用的是 SMPlayer 内置 mpv 0.37，与本文的 mpv-lazy 配置树不同，结论不可直接互抄）；面板 EDID / ICC / vcgt 相关的色彩分层见 `66d038f8-f114-4870-b1e4-92e04230ad64`。

## 结论层（可直接复用）

1. **清晰度在这台机器上几乎免费**：720p→2560×1600，400 帧 ×3 轮取最快，`scale` 吞吐 `bilinear` 131.0 fps、`spline36` **131.0 fps（0% 代价）**、`mitchell` 102.0 fps（−22%）、`ewa_lanczossharp` 83.3 fps（−36%）。⇒ 默认取 `spline36`；瓶颈不在 GPU 缩放单元。
2. **10bit 面板必须开抖动**：原配置 `dither-depth = no` 等于对 8bit 源放弃 10bit 抖动，是渐变色带的主要来源。改 `dither-depth = 10` + `dither = fruit` 后日志出现 `Dithering to 10 bit depth` 与 pl_shader_dither。
3. **`vsync_auto` 的判据要按"刷新率÷帧率是否整数"写**，不能按倍数阈值写（详见下节）。
4. **RIFE / TensorRT 补帧在这台机器上不可用**，且对看课无收益 ⇒ 不启用。
5. **播放器无需更换**，mpv-lazy-20260510 已是上游最新。

## `profile-cond` 判据：从倍数阈值改成整数倍取模

原条件 `(p.display_fps/p.container_fps) > 3.2`：在 240Hz 上 `240/24=10`、`240/30=8`、`240/60=4` 全部 >3.2 ⇒ **恒真 ⇒ 插帧永远被关**。该条件是为 60Hz 写的（`60/24=2.5<3.2` 不触发），在 240Hz 上完全失效。

现用（`portable_config\profiles.conf`）：

```ini
[vsync_auto]
 profile-desc = 基于帧率或垂直同步率或速率的自动视频同步
 profile-cond = p.container_fps>0 and (p.container_fps>32 or (p.display_fps/p.container_fps) % 1 < 0.02 or (p.display_fps/p.container_fps) % 1 > 0.98 or p.speed~=1)
 profile-restore = copy
 interpolation = no
 video-sync = audio
```

验证结果（真实播放日志）：24 fps → 触发（关插帧）；25 fps → 不触发（保留插帧）；30 fps → 触发（关插帧）。

**语法事实（实测）**：`profile-cond` 支持 `%` 取模、`~=`、`math.abs` / `math.floor`；**裸 `abs(2.5)` 不行**（会报 `Property 'abs' was not found`），函数必须带 `math.` 前缀。

**帧率整除判据表（240Hz）**：23.976→10.01（整数倍失效但实测仍可）、24.000→10.000 ✓、25.000→9.600 ✗ 有 judder、30.000→8.000 ✓、50.000→4.800 ✗、60.000→4.000 ✓。整数倍时每帧被均匀重复显示 N 次，无 judder，插帧无收益——依据 mpv PR #8934（haasn）："judder isn't an issue for integer multiples of the content res"。

## 落地配置（`D:\mpv-lazy\mpv-lazy\portable_config\mpv.conf` 第 112–128 行）

```ini
 video-sync = display-resample
 interpolation = yes
 tscale = oversample

 cscale = spline36
 scale = spline36
 dscale = mitchell
 sigmoid-upscaling = yes
 correct-downscaling = yes

 dither-depth = 10
 dither = fruit
 deinterlace = auto
```

改动前备份：`portable_config\mpv.conf.bak-20261206`，原文件 md5 `5472a60f…`（与 `mpv.conf.bak` 一致）。改后 mpv.conf 209→214 行。
不要去手动开 `deband = yes`：`profiles.conf` 已有 `deband_bitrate`（`((p.file_size/1024)*8)/p.duration <= 3000`）自动覆盖低码率课程视频，手动开只对高码率片源增加无谓开销。

## 代价与副作用

- 功耗（`nvidia-smi` 读 5070，播放 720p 样本 12s）：空载基线 10.7 W / 0% / 47 °C；不插帧 11.7 W / 4% / 47.0 °C；插帧 + `ewa_lanczossharp`→240Hz 16.7 W / 30% / 48.5 °C。⇒ 清晰度+抖动增量≈0，插帧是唯一 +5 W 项。
- 改动后 25 / 50 fps 片源会真的插帧（此前从不插帧）。这是正确的（确实有 judder），但若嫌吵可收紧 `vsync_auto` 条件。

## RIFE / 补帧的失败边界（重要，别重复踩）

实测 `RIFE_NV` / `RIFE_RTX` / `MVT_LQ` 均无法出帧：

```
[vapoursynth] Frame requested during init! This is unsupported.
Using an engine plan file across different models of devices is not supported and is likely to affect performance or even cause errors or deadlock.
```

原因：TensorRT `.engine` 计划文件绑定编译时的具体 GPU 型号（`vs-plugins/models/rife/*.engine` 是他人机器产物），换卡必须重建；这不是配置问题。即使跑通，30fps→240fps 需生成 7 帧中间帧，开销数量级上升，对看课无收益。

## 未决 / 下一步

- 色彩准确性未做：`target-colorspace-hint` / `icc-profile-auto` 需先读面板 EDID 拿到色域坐标再决定是否 `target-prim` 校正，否则等于瞎猜（衔接 `66d038f8…` 的 EDID/ICC 结论）。
- 未用真实素材验证清晰度：`D:\10-学习\课程视频` 当时为空，结论来自自造 consola 字体数学公式画面（缩放器最坏情况），真实压缩视频改善幅度会更小但方向一致。
- 本次只改了 Windows 侧 `D:\mpv-lazy`（该目录为 Windows 专有安装，Linux 侧走 `f49fea30` 的另一条链路），无需双机同步。
