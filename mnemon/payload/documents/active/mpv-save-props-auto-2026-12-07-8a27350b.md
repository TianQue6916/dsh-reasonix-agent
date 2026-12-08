---
id: "8a27350b-3657-4c39-b6e8-68bf8a375b14"
title: "mpv 配置验证方法学：三个必踩的测试陷阱、save_props_auto 修复后四组验收、画质收益真实幅度（2026-12-07）"
description: "Windows 天阙九泉 mpv-lazy 第三轮：用错测试法导致的两次假结论（--length 不写记录、--vf=scale 抢先、720p→720p 不触发 scaler）及正确测法；duration<=300 分支删除后的四组对照验收；spline36 相对 bilinear 的真实锐度幅度与其可迁移边界。承接 a7a658fa 与 5c336e13。"
status: "active"
created_at: "2026-12-06T17:20:37.848Z"
updated_at: "2026-12-06T17:20:37.848Z"
content_hash: "6663d1fe7557697b04231e149e6bfb6460ea7a55aa9090e4db0ed3449d293a99"
source_paths:
  - "portable_config/profiles.conf"
  - "portable_config/mpv.conf"
session_ids:
  - "19345d03-f1de-488e-a735-3a237d7f4bab"
memory_body_ids:
  []
---

# mpv 配置验证方法学 + 收益量化的真实幅度（2026-12-07，Windows 天阙九泉）

**性质**：测量方法学复盘 + 修复验收 + 收益幅度的诚实量化。目标机 Windows 天阙九泉（`win-jiuquan`），mpv-lazy。
上游背景见 [watch-later 生命周期与 umpv 单实例](documents/active/mpv-lazy-umpv-watch-later-2026-12-07-a7a658fa.md)（id `a7a658fa`）与 [240Hz/10bit spline36 调优](documents/active/mpv-lazy-240hz-10bit-spline36-dither-10bit-profi-5c336e13.md)（id `5c336e13`）。本文只记这两份没有的东西：**怎么测才不算假结论**。

## 1. 三个测试陷阱（本轮各自产出过一次假结论）

这三个坑的共同点：命令跑成功了、有输出、数字看着像结论，但测的根本不是想测的东西。

### 陷阱 A：用 `--length` 截断来验证「退出时是否保存进度」

- 现象：长短两组样本都返回 0 条记录，于是误判为「配置修了也没用」。
- 原因：`--length` 属于**不写回记录**的路径（与 EOF、kill、SIGTERM 同类）。只有 `cmd_quit`、`cmd_stop`、`loadfile replace`、`write-watch-later-config` 会重写。
- 正确测法：起播 → 等待 → 发 `quit` 命令（或 `WM_CLOSE`，走 quit 路径），再查 watch-later 文件。
- 推论：**任何「退出时保存」类行为都不能用截断/超时结束来测**；必须制造真正的 quit 路径。

### 陷阱 B：`--vf=scale=...` 抢先做完缩放，`--scale` 变成摆设

- 现象：bilinear / spline36 / ewa_lanczossharp 三张 PNG 锐度全是 2.189，像素差异 0.000、0.0%——三张完全相同的图，却被当成「画质无差异」的结论。
- 原因：命令里带了 `--vf=scale=2560:1600`，滤镜链先缩放完毕，`--scale` 内核根本没参与。
- 正确测法：不要用 `--vf` 做缩放；让 `--scale` 成为唯一的缩放者（靠窗口 geometry / 输出尺寸差异触发）。

### 陷阱 C：源 720p、输出也 720p ⇒ 缩放没发生

- 现象：锐度全是 6.0971，差异 0.00%。
- 原因：**scaler 只在需要缩放时参与**。分辨率相同就是直通，`--scale` 完全不生效。
- 正确测法：源分辨率必须 ≠ 输出分辨率。有效做法是 **320×180 源放大到 1280×720（4×）**。

### 陷阱 D（数据统计）：`ls -la . | awk '{print $6}'` 把 `..` 算进去

- 现象：报出「37 个文件、跨 7 个月」、最老 `2026-05-10`。
- 真相：那一行是 `..`（即 `_cache` 目录的 mtime）。排除 `.` / `..` 后是 **32 个文件，最老 2026-08-03**，其中 **12 个是 `# redirect entry` 占位**（目录播放生成，不含进度信息）。
- 教训：报数字前先 `sed '1,2d'` 或用 `-A`，并说明分母里有多少是占位文件。

## 2. `save_props_auto` 的 `duration <= 300` 分支：删除与四组验收

原分支假设「≤300 秒的视频不值得记进度」，命中即 `save-position-on-quit = no`，结果课程切片（通常 5–10 分钟）**一次都没存过进度**。「快看完了不必记」的语义已由 `percent_pos >= 90` 覆盖，时长判据纯属误伤。

修改后（`portable_config/profiles.conf`）：

```ini
[save_props_auto]
 profile-desc = 基于进度或时长或视频轨类型的自动保存属性
 profile-cond = (p.percent_pos ~= nil and p.percent_pos >= 90) or not vid or p["current-tracks/video/albumart"] or p["current-tracks/video/image"]
 profile-restore = copy
 save-position-on-quit = no
```

四组对照（全部走真正的 quit 路径）：

| 组 | 样本 | 修复前 | 修复后 |
|---|---|---|---|
| A | 400 秒长片 | `start=4.900` ✅ | `start=4.900` ✅ |
| B/C | 30 秒短片 | **0 条** ❌ | **`start=4.933`** ✅ |
| D | 长片播到 92% | 不记 ✅ | 不记 ✅ |

`Profile condition error` 计数 = **0**；真实配置下 `save-position-on-quit` 日志为 `yes`（未被 profile 关掉）。`mpv.conf` 未被触碰（mtime 保持 12-06 19:13）。

## 3. spline36 的真实收益幅度与可迁移边界

有效测量（320×180 → 1280×720，ffmpeg `--vf=scale:flags=`）：

| 缩放核 | 锐度（Laplacian 均值） | 相对 bilinear |
|---|---|---|
| bilinear | 1.4089 | — |
| spline | 1.5526 | **+10.2%** |
| lanczos | 1.5720 | +11.6% |

spline vs bilinear：平均差 0.57，最大差 47/255，**7.0% 像素存在可见差异**。

**边界（必须一起说，否则会重复夸大）**：

- 这组数字来自 ffmpeg 的 swscale，**不是 mpv 的 GPU scaler**，幅度不能直接搬。数学上 spline36 与 ffmpeg spline 同属三次样条核，方向一致。
- `vo=image` 无法让 mpv 的 `--scale` 参与（它只在窗口缩放时生效），headless 截图路径没走通。
- 观感结论：16 寸屏上看 720p 课程全屏到 2560×1600，+10% 锐度是「稍微利落一点」，不是「焕然一新」。真正决定清晰度的是源质量。

## 4. 无法用配置规避的边界

- 「开始播放即删除记录」改不了：`player/loadfile.c:2078` 在 `MPV_EVENT_FILE_LOADED` 后立刻 `mp_delete_watch_later_conf()`。崩溃/强杀/断电 → 进度必丢。彻底解决只能加 lua 旁路备份（`on_load` hook 里趁删除前复制），**本轮明确不加**（引入新脚本与维护成本）。
- **对端 Linux 没装 mpv**（`which mpv` 未找到，只有一份孤立的 `~/.config/mpv/mpv.conf`）⇒ 双机同步约定在这件事上不适用，那边不用改。
- 运行时开关比改配置更划算的一例：`Ctrl+0` 切换 `Adaptive_sharpen_lite_RT.glsl`（默认关），对文字类课程视频的锐化观感强于换 scaler，零配置成本。
- 操作坑：`mpv` 命令会命中 Windows Store 版 0.36，必须 `export PATH="/d/mpv-lazy/mpv-lazy:$PATH"`（`.COM` 优先于 `.EXE`）；`f`/`s`/`q` 因 `input-builtin-bindings=no` 无效，全屏 `Enter`、退出 `Ctrl+q`、截图 `Ctrl+s`。
