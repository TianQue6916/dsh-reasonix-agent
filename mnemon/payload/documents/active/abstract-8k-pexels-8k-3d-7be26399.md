---
id: "7be26399-9a8d-4ccc-8741-450e93b31c50"
title: "Abstract 8K 壁纸集（Pexels 原生 8K 3D 渲染）+ 图源可达性实测与「代码自绘」路线放弃"
description: "本机（Windows, C:\\Users\\27063）找高分辨率抽象壁纸的最终落地：Pictures\\Wallpapers\\Abstract 下 5 张 Pexels 原生 8K 3D 渲染图清单与相对 2560×1600 内屏倍数；wallhaven 全线不可达（镜像站均为 JS 壳）、Unsplash napi 401、pexels.com 搜索页 403 但 images.pexels.com 直链可下的实测结论；以及用代码生成 mesh gradient / 山脊图被判「无设计感」后放弃自绘路线的判断依据。"
status: "active"
created_at: "2026-11-19T14:39:16.685Z"
updated_at: "2026-11-19T14:39:16.685Z"
content_hash: "e50117851b0d4fb2252bbef7e1e51a8821ca6c7388f8d1ee9088ec4da69fdcb8"
source_paths:
  - "Pictures/Wallpapers/Abstract"
  - "Pictures/Wallpapers/apply-wallpaper.sh"
  - ".dsh/learn/run/wallpaper"
  - ".dsh/plans/session-1af9dfef-70b1-4cb0-bdff-c6b5af4b5042.md"
session_ids:
  - "08a7d013-0502-451b-894d-2a4bdf611e50"
memory_body_ids:
  []
---

# Abstract 8K 壁纸集 + 图源可达性实测

日期：2026-11-19 ｜ 目标机器：Windows 11，工作目录 `C:\Users\27063`，内屏 2560×1600（16:10，240Hz），副屏 1920×1200
前置文档：`cd611be7-bbc3-4752-a538-96e949c4855b`（屏幕实测与 16:10 约束）、`1fb46d46-a0cb-4afb-b4e2-c81b3c8075e2`（夜景噪点复盘、Windows/Linux 落地）、`d55c8b83-cbf1-4022-ab2e-c1e18ea161d3`（批量抓图下载策略、photo ID 误标率）

## 一、交付结果

定稿目录 `Pictures\Wallpapers\Abstract\`（约 13 MB）：

| 文件 | 分辨率 | 相对内屏 | 内容 |
|---|---|---|---|
| au-01-glass-ribbons.jpg | 5472×3420 | 2.14× | 紫绿玻璃绸缎，光穿曲面 |
| au-02-wireframe-terrain.jpg | 6000×3750 | 2.34× | 紫色线框地形 + 玻璃台面 |
| au-03-monochrome-cubes.jpg | 6912×4320 | 2.70× | 单色 3D 立方体群（原图 7680×4320 裁 16:10） |
| au-04-pastel-polygons.jpg | 4320×2700 | 1.69× | 粉调 3D 几何块 |
| au-05-violet-glass.jpg | 4500×2812 | 1.76× | 紫粉渐变曲面 |

来源：Pexels 上专做 3D 渲染（Blender 手工建模、作品页标注非 AI 生成）的作者，原生分辨率即为 8K 级，未做上采样。
桌面已设为 `au-01-glass-ribbons.jpg`（`SystemParametersInfo(20,0,path,3)` 返回 True，`TranscodedWallpaper` 时间戳同步刷新，可作为生效证据）。

## 二、图源可达性实测（本机网络）

批量探测脚本留在 `.dsh\learn\run\wallpaper\`，结论：

- **wallhaven 全线不可用**：`wallhaven.cc`、图片 CDN `w.wallhaven.cc`、缩略图 `th.wallhaven.cc` 一律超时（http=000, ~10 s 上限）。
- **镜像站是空壳**：`wallhaven.pics` / `.online` / `.lat` / `.icu` 均 http=200，但抓下来的 HTML 只是 Vue/JS 壳，页面里没有任何 `img`/背景图域名；真实图片仍指回那个不通的 CDN。→ 不要在这类域名上浪费时间做正则刮图。
- **Unsplash API 需鉴权**：`unsplash.com/napi/search/photos` → 401。
- **Pexels**：`www.pexels.com/search/...` HTML 页 403，但 `images.pexels.com` 的直链（按 photo ID 拼 URL）可下载，单流约 6–28 s / 0.3–2.5 MB；个别 ID 直接 HTTPError（已被删/失效），批量脚本必须逐条容错。
- **可达且稳定**：`cdn.jsdelivr.net`（200，~5 KB/s 级别）、`api.github.com`（200）；GitHub 仓库内容可通过 API 列目录再拼 raw/jsDelivr 取文件，但 jsDelivr 对仓库内不存在路径返回 404，需先用 API 确认路径。
- 通用规律：能拿到「原生高分辨率 4K+ 抽象/3D」的只有 Pexels 这条线；按 ID 盲扫必须校验（见 `d55c8b83` 的 4/21 误标率）。

## 三、被否掉的路线：用代码自绘壁纸

先做过一版纯 mesh gradient（5 张纯色场），自评「只有颜色变化、没有形状」，等同 PPT 背景；
第二版 `gen_v2.py`（7680×4800）做了六层运算：线性色彩空间垂直渐变 + 径向光斑、5 个正弦叠加的山脊轮廓（振幅逐层减半、频率 ×2.13）、层内深度渐变、大气透视（haze 0.5→0.03）、沿脊线的高斯辉光（宽 0.006 / 强度 0.35）、±0.4/255 抖动去 banding。
成品 4 张（aurora / dawn / ember / violet），用户判定为「垃圾、没有设计感」，路线终止；`Abstract-8K` 目录已删除。

结论（可复用判断）：**渐变 + 山脊描边这类「用代码模拟设计感」在桌面壁纸尺度上不成立**，缺的是真实光照/材质（折射、焦散、AO），不是配色或参数。同类需求直接找原生高分辨率渲染图，不要在参数上迭代。

## 四、清理与目录现状

- `.dsh\.learn\run\wallpaper\`：418 MB → 约 268 KB，只留 21 个 `.py`（batch_render / gen_wall / night / pano / render / dl / commons_* 等），中间图与缩略图拼版全删。
- `Pictures\Wallpapers\`：约 47 MB ＝ `Night-16x10`（34 MB，8 张）+ `Abstract`（13 MB）+ `apply-wallpaper.sh`。删除项：`City4K`、`City4K-Design`、`City4K-Panorama`（16:9，已被否）、`Night-16x10\_v1-noisy`、`Abstract-8K`。
- 小坑：正在被设为桌面的那张图会被系统占用，`rm` 报 `Device or resource busy`（例：`nyx/ny-night-04-manhattan-bridge.jpg`），删除前先把壁纸切到别的文件。

## 五、未做

32:9 / 双屏合并版（2560×1600 + 1920×1200 拼成 4480×1600 连续画面）只是提议，未产出。
