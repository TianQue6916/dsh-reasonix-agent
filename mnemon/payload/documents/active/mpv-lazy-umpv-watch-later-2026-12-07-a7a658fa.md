---
id: "a7a658fa-a5c3-45f6-b368-26e0c916c83c"
title: "mpv-lazy 播放链路实测：umpv 单实例语义、视频关联失效、watch-later 进度记忆生命周期（2026-12-07）"
description: "Windows RTX 5070 笔电上 mpv-lazy 第二轮回溯：portable 模式判定、profile-cond nil 判空修复、按分辨率分档被否决（决策 B）、umpv 命名管道单实例、QyClient_* 文件关联失效、watch-later 只增不删假设被证伪与 MD5 路径失配机制。承接 5c336e13。"
status: "active"
created_at: "2026-12-06T16:31:29.848Z"
updated_at: "2026-12-06T16:31:29.848Z"
content_hash: "9f43f8f987e995cd81848aa87dd3168f5ff8050133164a7a02f3b02df9e4905e"
source_paths:
  []
session_ids:
  - "4ed7d56e-dcfb-4e1d-9b83-a48030f8a495"
memory_body_ids:
  []
---

# mpv-lazy 播放链路与进度记忆：实测结论（2026-12-07）

承接 `5c336e13-bdb9-4dd3-82b2-77177efae2fa`（240Hz 10bit 调优、spline36 吞吐、profile-cond 整数倍判据、RIFE 不可用）。本文只记本轮新增、已实测的事实与仍开的悬案。

## 1. 配置落点与 portable 模式

- 实际生效配置只在 `D:\mpv-lazy\mpv-lazy\portable_config\`，因为该目录有 `portable.vs`，mpv 走 portable mode，**不读** `AppData\Roaming\mpv\mpv.conf`（那份是 11 月旧配置，与本次改动无关）。
- 结论的通用判据：便携模式靠 `portable_config` 目录存在性识别；把 `mpv.exe` 单独复制出去就会退回 `AppData` 配置。
- 本轮生效值（真实播放日志核对，非推测）：`tscale=oversample`、`cscale=spline36`、`scale=spline36`、`dscale=mitchell`、`sigmoid-upscaling=yes`、`correct-downscaling=yes`、`dither-depth=10`。改前备份 `mpv.conf.bak-20261206`。

## 2. profile-cond 的 nil 陷阱（原有 bug，非本轮引入，但被本轮遇到）

播放器空闲、未起播时，`p.display_fps` / `p.container_fps` / `p.file_size` 均为 `nil`，条件求值直接抛：

```
[string "profile vsync_auto condition"]:1: attempt to perform arithmetic on field 'display_fps' (a nil value)
[string "profile deband_bitrate condition"]:1: attempt to perform arithmetic on field 'file_size' (a nil value)
[string "profile save_props_auto condition"]:1: attempt to compare nil with number
```

修法：每条 `profile-cond` 首项加 `~= nil` 守卫（`vsync_auto` 已是 `p.container_fps ~= nil and p.container_fps > 0 and (...)`，并为 `display_fps` 补判空）。验收方式：反复抓日志里 `condition error` 计数，`vsync_auto` 归零，其余两条由并行的子任务修复并验收通过。

`vsync_auto` 现判据（`D:\mpv-lazy\mpv-lazy\portable_config\profiles.conf` 第 36 行）：

```
p.container_fps ~= nil and p.container_fps > 0 and (p.container_fps>32 or (p.display_fps/p.container_fps) % 1 < 0.02 or (p.display_fps/p.container_fps) % 1 > 0.98 or p.speed~=1)
```

实测插帧决策仍正确：24fps→1（关插帧）、25fps→0（保留）、30fps→1。

## 3. 决策 B：不加"按源分辨率分档"的 profile（已锁定，A/C 排除）

实测（720p→2560×1600，RTX 5070，400 帧×3 取最快）：

| 场景 | 设置 | 吞吐 |
|---|---|---|
| 720p 放大 | `spline36`（当前） | 131.0 fps |
| 720p 放大 | `ewa_lanczossharp` | 83.3 fps |
| 4K→2560 缩小 | `dscale=mitchell` | 225.5 fps |
| 4K→2560 缩小 | `dscale=ewa_lanczossharp` | 136.2 fps |

关键机制：`scale` 只在放大时生效，`dscale` 只在缩小时生效，4K 片源走的是 `dscale`。用户拍板 **B（保持固定 `spline36`）**，理由：主要场景是 30fps 课程视频，4.4× 余量从不掉帧；480p 源的瓶颈是原始信息量而非 scaler。决策已写入会话计划 `C:\Users\27063\.dsh\plans\4ed7d56e-dcfb-4e1d-9b83-a48030f8a495.md`。备选：若日后觉得 4K 降采样偏软，上游 [PR #12384](https://github.com/mpv-player/mpv/pull/12384) 推荐 `dscale=catmull_rom`（比 spline36 锐、比 ewa 便宜），届时再改。

## 4. umpv.exe 是什么：单实例壳，不解码不渲染

- 位置 `D:\mpv-lazy\mpv-lazy\umpv.exe`，配置 `Socket_Path=\\.\pipe\umpv`、`Loadfile_Flag=replace`。
- 首次运行启动 `mpv.exe` 并传参；再次运行时把新文件送进命名管道 `\\.\pipe\umpv`，由已在运行的实例**替换**当前内容（replace，非入队），因此不会开第二个窗口。
- **画质 100% 由它拉起的 `mpv.exe` 决定**，即 `portable_config/mpv.conf`；umpv 不贡献任何画质。前提是 `mpv.exe` 从 `D:\mpv-lazy\mpv-lazy\` 运行（见 §1）。

## 5. 视频文件关联失效

| 扩展名 | 关联 | 状态 |
|---|---|---|
| `.mp4` / `.avi` / `.webm` | 无 UserChoice | 未设置 |
| `.mkv` / `.mov` / `.flv` | `QyClient_*` | ProgId 不存在，失效 |

`mpv` 这个 ProgId 存在但只关联 `.mpv` / `.mpv2`，不是视频。注册入口 `installer/mpv-register.bat`（内容 `mpv.com --config=no --register`），已验证 `mpv.com` 支持 `--register`。桌面无 `.lnk`；用户所说"桌面上打开的 umpv"在本轮未定位（桌面公共/用户目录均空）。

## 6. watch-later：进度记忆的真实语义

- 目录 `D:\mpv-lazy\mpv-lazy\portable_config\_cache\watch_later`（`mpv.conf`: `save-position-on-quit=yes`、`watch-later-options=start,vid,aid,sid`、`watch-later-dir="~~/_cache/watch_later"`）。
- 实测 37 个文件 / 45KB，文件名是视频路径的 32 位大写 MD5，内容只有一行 `start=...`；**全部文件都不含 `filename=`**（`write-filename-in-watch-later-config` 默认 no 且未开）。
- `save_props_auto` 语义纠正（此前被我写错）：它判的是**退出时是否写入进度**（进度≥90% 或 时长≤300s 或 无视频轨 或 封面图 → `save-position-on-quit=no`），**与"保留多久"无关**。
- `mpv.com --list-options` 核实：mpv 0.41 **没有**任何 TTL / expire / max-age 类选项，相关选项只有 `ignore-path-in-watch-later-config`、`resume-playback[-check-mtime]`、`save-position-on-quit`、`watch-later-dir/-options`、`write-filename-in-watch-later-config`。
- 用户观察"进度不过一周就自己没了"**推翻**了我最初"只增不删"的结论。证据：文件月份分布 `2026-05:1 / 2026-08:24 / 2026-09:7 / 2026-10:0 / 2026-11:0 / 2026-12:7`，存在三个月空白。
- 已证实的失配机制：记录以路径 MD5 为唯一身份、内容无路径；**视频被移动/改名/换盘后 MD5 变化，mpv 视为另一个文件并从 0 开始**，旧记录残留成孤儿，观感即"进度自己没了"。实测绝对斜杠与反斜杠路径生成同一 MD5（`D844853B...`）；相对路径未测。
- 未定论的候选原因（已派子任务实验，本轮无结论）：播到 EOF 时删除记录（含 `save-position-on-quit=no` 时是"不写新记录"还是"删旧记录"）、火绒 `HipsDaemon`(pid 11768) 是否清临时目录、Windows 存储感知全开（`StoragePolicy` 下 01/02/04/08/32/2048 均为 1）是否碰 `portable_config\_cache\`、mpv-lazy 自带脚本（已排除 `save_global_props.lua`、`input_plus.lua` 的 `remove` 只作用于 OSD 对象）。
- 缓解手段（低风险、未落盘待确认）：`write-filename-in-watch-later-config = yes`，让每个记录多一行可读 `filename=`，路径变动导致失配时可直接看出；代价约 17B → ~100B/文件。
- 清理命令（若真要按天删）：`find "<watch_later>" -type f -mtime +180 -delete`，代价是永久丢失对应视频的续播位置。
