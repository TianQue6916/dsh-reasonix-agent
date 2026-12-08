---
id: "f49fea30-8b99-47b2-ace5-2da00dd2c86c"
title: "双机 mpv 播放链路与游戏延迟调优（Linux X1C7 60Hz 8bpc / Windows 机械革命 240Hz 10bpc，2026-11-19）"
description: "Linux 免 sudo 部署 mpv 0.41（apt download + dpkg -x）与 Windows 复用 SMPlayer 内置 mpv 0.37 的完整配置、dither/deband/resample 取舍理由、gamemode 与 NVIDIA 面板项，以及与 BOE0D55 色彩文档的 ICC 回滚结论。"
status: "active"
created_at: "2026-11-19T11:32:12.828Z"
updated_at: "2026-11-19T11:32:12.828Z"
content_hash: "be4647be153b38feea9d296fa21584430a83dd15788f6a6e6caa4f3cbd10dac4"
source_paths:
  - "AppData/Roaming/mpv/mpv.conf"
session_ids:
  - "6896d48c-448c-4e77-836a-0e0887c282d8"
memory_body_ids:
  []
---

# 双机 mpv 播放链路与游戏延迟调优（2026-11-19）

**性质**：落地实现记录 + 取舍理由。两台机器的"看视频/打游戏"链路一次做完，不涉及改系统色彩管线（ICC 部分见 [BOE0D55 色彩管线文档](66d038f8-f114-4870-b1e4-92e04230ad64)）。

## 结论速览

| | 视频 | 游戏 |
|---|---|---|
| Linux X1C7（2560×1440 60Hz 8bpc sRGB） | `~/.local/bin/mpv`（0.41.0 + libplacebo 7.360 + FFmpeg 8.0.1）+ `~/.config/mpv/mpv.conf`，`dither-depth=8`、`vaapi`、`waylandvk` | `gamemoderun ./game`，governor 由 `powersave` 临时切 `performance`；60Hz 为屏物理上限 |
| Windows 机械革命（2560×1600 240Hz 10bpc） | `C:\Program Files\SMPlayer\mpv\mpv.exe`（v0.37.0-522，libplacebo 7.347，FFmpeg N-114081）+ `%APPDATA%\mpv\mpv.conf`，`dither-depth=10`、`d3d11va` | 240Hz 已满 eDP 上限，只剩 GUI 项 |

## Linux：免 sudo 装 mpv 0.41.0

做法：从 Ubuntu 源 `apt download` + `dpkg -x` 解包到 `~/opt/mpv`，`~/.local/bin/mpv` 放 wrapper 自动设 `LD_LIBRARY_PATH`。

补齐的 5 个依赖（同样手动解包，不用 sudo）：`libavdevice62`、`liblua5.2`、`libsndio7.0`、`libsixel1`、`libxpresent1`。

验证：

```
mpv v0.41.0  libplacebo v7.360.0  FFmpeg 8.0.1
Profile gpu-hq: scale=ewa_lanczossharp  hdr-peak-percentile=99.995  hdr-contrast-recovery=0.30
--config --vo=null 播放 320x240 测试片 exit=0，无报错
```

GPU：Intel UHD (CML GT2)，Mesa 26.0.8，`vulkaninfo` 可见 Intel 与 llvmpipe 两个 device；`gpu-context` 候选含 `waylandvk/x11vk/wayland/x11egl/drm/displayvk`。

配置要点（8bpc 屏）：

- `dither-depth=8` + `dither=fruit` —— 主要收益，消黑蓝渐变色带
- `deband=yes` + 4 轮 —— 压低码率源的块状色带
- `video-sync=display-resample` + `interpolation` —— 24fps → 60Hz 无 judder
- `hwdec=vaapi` 省电；`vo=gpu-next` + `waylandvk`
- `profile=gpu-hq`（0.41 中存在，已实测其展开内容）

## Windows：不下载新二进制，复用 SMPlayer 内置 mpv

GitHub / SourceForge / ghproxy 全部被本机代理挡住（`Tunnel connection failed: 400 Proxy connect error: connect ETIMEDOUT`；`https_proxy=127.0.0.1:31181`，dev-sidecar 的 CONNECT 能回 200 但 TLS 握手不完成）。`mpv.7z` 落盘为 2 字节废文件，`py7zr` 报 `Bad7zFile`。`winget search mpv` 只有 msstore 的 MPV.NET / mpv (Unofficial) 这类第三方包。

**有效解法**：机器上本来就有 mpv —— `C:\Program Files\SMPlayer\mpv\mpv.exe`（v0.37.0-522，libplacebo 7.347）。直接用它，配置走默认位置 `%APPDATA%\mpv\mpv.conf`。

Windows 配置要点（10bpc 240Hz）：`vo=gpu-next` + `gpu-api=d3d11` + `d3d11va`、`dither-depth=10`+`dither=fruit`、`deband` 4 轮、`video-sync=display-resample`+`interpolation`、`tscale=oversample`、`cache=yes` + `demuxer-max-bytes=1G`、`demuxer-max-back-bytes=512M`。

**注意 v0.37 与 v0.41 的选项差异**：在 0.37 上用 0.41 的写法会报错（`--gpu-next` 被当未知选项、部分子参数取值受限）。配置加载测试 `--config --vo=null` exit=0 通过，但跨版本迁移要按版本核对选项名而非照抄。

## 游戏：可调项

Windows（240Hz 是 eDP 上限，改不了）：

| 项 | 位置 | 值 |
|---|---|---|
| 关闭 ACM | 设置 → 系统 → 显示 → 高级显示 | 关（sRGB 屏上 ACM 是恒等变换，关掉省合成延迟，代价 10bpc→8bpc） |
| 低延迟模式 / 垂直同步 / 电源管理 / 最大预渲染帧 | NVIDIA 控制面板 → 管理 3D 设置 | 超高 / 关 / 最高性能 / 1 |
| 硬件加速 GPU 计划 | 设置 → 系统 → 显示 → 显卡 | 开 |
| 游戏模式 | 设置 → 游戏 | 开 |
| MUX 独显直连 | 机械革命控制中心 | 游戏时切，需重启 |

Linux：`gamemoderun` 已装（`/usr/games/gamemoderun`），会自动把 governor 从 `powersave` 切 `performance`。

## 为什么 ICC 在这个场景不参与

视频的色域由播放器处理，vcgt 不参与；绝大多数游戏不做色彩管理、直接输出 sRGB，套校色只会让画面变暗。

- Linux：vcgt 实测确实生效（屏幕肉眼变暗），但曲线是按 284 nits 拟合的，在当前亮度下必然偏暗 → 已回滚到 EDID 合成，用户明确否决。
- Windows：`Default.icm` 已换机械革命逐机版、`CalibrationManagementEnabled=1`，但 **vcgt 只在重启时加载**，尚未确认生效。若重启后偏暗，按 `icc-change-log.md` 的回滚段撤。

这两台的 EDID/OEM 校色细节、ICM 与 ICMProfileAC 双路互斥机制，见 [BOE0D55 色彩管线文档](66d038f8-f114-4870-b1e4-92e04230ad64)，本文不重复。

## 遗留

- Windows vcgt 是否生效需重启后用 `GetDeviceGammaRamp` 复核。
- `~/.local/bin` 是否在 PATH 中需确认（否则 `mpv` 命令找不到 wrapper）。
