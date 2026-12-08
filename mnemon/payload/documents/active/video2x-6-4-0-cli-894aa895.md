---
id: "894aa895-de95-4c6b-8859-359372b48ad4"
title: "video2x 6.4.0 课程录像超分实测基线：处理器选型、CLI 真相与跨机流水线"
description: "RTX 5070 Laptop 8GB 上 video2x 6.4.0 做 1080p→4K 课程录像超分的实测 fps 基线（默认 device 0.14 fps vs -d 1 3.23 vs libplacebo Anime4K 14.34）、6.4.0 真实 CLI 与网上流传写法的逐条差异、segfault 退出码陷阱、以及为何课程板书内容更适合 shader 而非 CNN，附带双机分工与缺口账。"
status: "active"
created_at: "2026-12-03T12:54:05.952Z"
updated_at: "2026-12-03T12:54:05.952Z"
content_hash: "200fb9b52dee9616ae89a12cb5e9bf01fbf3ce990eae5f5a0e979fa237a9ed44"
source_paths:
  - ".dsh/.learn/run/bench"
session_ids:
  - "7e0a4e71-14fa-4ad5-8c43-4083f85b0089"
memory_body_ids:
  []
---

# video2x 6.4.0 课程录像超分实测基线（2026-12）

> 配套盘点方法与现状快照见 document `df1b40ac-ba2b-4209-a03b-c2cae1af06bb`
> （「课程库超分盘点方法与现状快照 2026-11」，覆盖后缀/容器头判据与逐课完成度）。
> 本文只补该篇没有的部分：**实测性能基线、CLI 参数真相、处理器选型依据、跨机流水线**。
> 落盘产物：`D:/10-学习/资产盘点-20261122/画质提升方案-20261203.md`；
> 原始 benchmark 日志：`C:/Users/27063/.dsh/.learn/run/bench/`。

## 0. 前提纠正：缺的是编码质量，不是分辨率

4K 课程 mkv 码率仅 6.8 Mbps，1080p 那个仅 2.03 Mbps —— 超分（super-resolution）只能补高频先验，
补不回被 h264 的 DCT 量化抹掉的边缘锐度。所以「哪些课还没提升画质」要拆成
**没做超分的** 和 **做了但做坏的**（后者得在解码后重新编码，超分救不回来）。

## 1. 实测基线（不是推测）

环境：RTX 5070 Laptop **8 GB**，video2x 6.4.0，1080p→4K，25.3 s 片段，`-c libx264 -e crf=23`，
显存峰值仅 1.5 GB，无 OOM。81 min 全片外推按同比例折算。

| 处理器 | 参数 | fps | 81 min 全片外推 |
|---|---|---|---|
| realcugan-se 2x，**默认 device** | 不传 `-d` | **0.14** | **12–15 天** |
| realcugan-se 2x | `-d 1` | 3.23 | 12.5–15.9 h |
| realesrgan animevideov3 2x | `-d 1` | 3.01 | 13.5–17 h |
| libplacebo / anime4k-v4-a | `-w 3840 -h 2160 -d 1` | **14.34** | **2.8–3.6 h** |

**最大单项收益不在调参，在选对显卡。** `video2x -l` 在这台机上输出：

```
0. Intel(R) RaptorLake-S Mobile Graphics Controller   Integrated GPU   (0xa788)
1. NVIDIA GeForce RTX 5070 Laptop GPU                 Discrete GPU     (0x2d18)
2. / 3. Intel ...（同一 Device ID 重复两次）
```

Vulkan 规范不替调用方选设备：`devices[0]` 只取决于驱动加载顺序，而 video2x 的 `--device`
默认值就是 `0`。同一组参数**不写 `-d 1` 慢 23 倍**。上游 issue #939 与 #1140 记录的是同一件事。

## 2. 6.4.0 的真实 CLI（按 `--help` 逐字核对，网上流传写法多数是错的）

| 网上写法 | 6.4.0 实际 |
|---|---|
| `--list-gpus` | **`-l / --list-devices`**（真跑会 `unrecognised option`） |
| `-g` 选卡 | **`-d / --device`**（默认 0） |
| `--crf 23` | **`-e crf=23`** |
| `--tile-size` / `--memory-limit` | 不存在 |
| `-p anime4k` | 不存在；走 `-p libplacebo --libplacebo-shader anime4k-v4-a` |
| libplacebo `-s 2` | 被拒：`Output width and height must be set for libplacebo.` 必须 `-w/-h` |
| 看退出码判成败 | 不行，见下 |

`--processor` 只有 `libplacebo / realesrgan / realcugan / rife`；
`--realcugan-model` 三档 `models-nose / models-pro / models-se`；
`--libplacebo-shader` 七档 `anime4k-v4-a / v4-a+a / v4-b / v4-b+b / v4-c / v4-c+a / v4.1-gan`。

**退出码陷阱**：realcugan / realesrgan 跑完必 segfault（rc=139），但崩前已打印
`Video processed successfully` 且产物完整；libplacebo 那条 rc=0。**批处理只能以输出文件大小判成败**，
不能 `if ! video2x ...; then fail`。

**字幕流陷阱**：默认 copy 输入字幕流，遇到 `Subtitle codec 94213 is not supported` 整条任务失败；
加 `--no-copy-streams`。

## 3. 为什么 Anime4K 快 4.4 倍且对课程录像更对路

Anime4K 不是 CNN，是一组 GLSL 着色器：边缘方向检测 + 梯度锐化 + 线条重建，直接在 libplacebo 的
GPU 渲染管线里跑，没有逐帧卷积推理开销。而课程录像内容是板书、公式、幻灯片文字，几乎全是
硬边缘 + 平坦色块 —— 这恰好是 CNN 超分最容易「幻觉」的输入（Real-ESRGAN 会把压缩块效应当纹理
去锐化，公式下标会被描歪），却是 Anime4K 的设计目标。

历史坐标：SRCNN（2014）→ waifu2x（2015，CNN 超分离线化，Real-CUGAN 的思想源头）→ ESRGAN（2018，
对抗损失换「看起来锐」）→ Real-ESRGAN（2021，高阶退化模型模拟真实压缩，所以是给「已压坏的网络
视频」用的）→ Real-CUGAN（bilibili 2021，动漫专用，se/pro/nose 三档）。
video2x 走的是 ncnn + Vulkan 路线（2024 用 C/C++ 重写 6.0），换来跨厂商稳定，
代价是放弃 CUDA/TensorRT，速度上限低于 TensorRT 系方案。

## 4. 缺口账与跨机分工

视频主力**不在 Windows**，在 Linux 机 `/media/OS/课程文件/`：487 个 mp4/mkv，294.25 GB。
Windows 侧 `D:\10-学习\课程视频` 是空目录，只有 3 门课各 1 集样本。
`_桌面课程文件-备份20261122` 等旁支目录里 0 个视频，不存在「备份里藏旧高清版」的误判；
`ENCODER=Lavf61.7.100` 是同一套处理管线留下的统一标记（不能用来判新旧）。

- 已完成：概率导论 6.041（25 集，整数倍 3.0×）、算法导论 6.006（13 集 ≥2560x1440）。
- 全未做：信息论 MacKay 16 集（其中 10 集 `moov` 头缺失、不可播）、凸优化 EE364a 19 集
  （852x480 与 640x480 是两套源，不是超分关系）。
- 部分：CS144 19/151、18.065 18/36、6.046J 全处理过但 23 集只到 1440x810（收益已低）。
- 需重跑：实分析 18.100B 7 个 Real-CUGAN 产物内容空洞 13%–79%。

**GPU 只在 Windows，不要在对端跑**：X1C7 只有核显，等于自愿再慢 23 倍。
流程是源经 2.5GbE 直连（`192.168.243.x`）拉到 Windows 处理，输出按原目录名传回；
待处理子集约 50 GB。

## 5. 三个方案与当时的未决缺口

- **A（推荐）Anime4K 补缺**：按 14.34 fps 折算，全库缺口（约 71 h 源时长）≈ 150 h ≈ 6 天连续跑；
  480p/576p 源像素少，实际更快（此加速比未实测，属未检验估计）。
- **B Real-CUGAN SE 2x 质量优先**：同口径 ≈ 660 h ≈ 27 天，只建议对最常看的单门课用
  （凸优化 19 集 ≈ 24 h）。
- **C 不出片**：mpv + Anime4K GLSL 实时放大，零磁盘增长、零等待，代价是换设备（平板）看不了。

当时卡住的两点都指向同一个缺口 —— **手上没有可用的现代 ffmpeg**：
本机唯一的 ffmpeg 是 `D:\Octave-11.3.0\mingw64\bin\ffmpeg` 4.2.11（裁剪构建，无 nvenc、无 libx265），
而信息论那 10 集缺 `moov` 的文件要靠它重封装才能修。下一步是装 gyan.dev full build，
并按关键帧分段排队批处理（同时解决坏文件修复与 6 天任务的可中断夜跑）。
