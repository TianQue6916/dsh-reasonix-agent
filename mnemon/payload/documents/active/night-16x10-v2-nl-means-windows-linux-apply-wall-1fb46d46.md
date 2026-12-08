---
id: "1fb46d46-a0cb-4afb-b4e2-c81b3c8075e2"
title: "Night-16x10 v2：夜景壁纸噪点事故复盘与去噪重出（NL-Means / Windows 锁屏限制 / Linux apply-wallpaper.sh）"
description: "v1 夜景壁纸「噪点明显」的根因量化与修复：UnsharpMask 85% 把噪声放大 2.05×，改为 denoise→tonemap→sharpen 顺序 + NL-Means 后的完整参数链、8 张重出清单；以及落地侧实测——Windows 桌面生效证据（TranscodedWallpaper 时间戳）、家庭版 CSP 锁屏通道无效需手动、TianQue Linux 跨 DE 一键脚本。"
status: "active"
created_at: "2026-11-19T13:55:19.200Z"
updated_at: "2026-11-19T13:55:19.200Z"
content_hash: "5ae06e7ba69c33dc0de269323a591a847a4dc372875474caf421f04d9eb234c9"
source_paths:
  - "Pictures/Wallpapers/Night-16x10/README.md"
  - "Pictures/Wallpapers/apply-wallpaper.sh"
  - ".dsh/learn/run/wallpaper/night.py"
  - ".dsh/learn/run/wallpaper/render.py"
session_ids:
  - "fafa9603-e43b-465c-8bab-aa84ed1215c7"
memory_body_ids:
  []
---

# Night-16x10 v2：噪点事故复盘与去噪重出

日期：2026-11-19 ｜ 目标机器：Windows（`C:\Users\27063`）+ 同机双系统 TianQue Linux
关联：文档 `cd611be7-bbc3-4752-a538-96e949c4855b`（屏幕实测 2560×1600 16:10、2× 出图、各图源分辨率天花板）、文档 `fa51d634-0ac7-46a2-9074-41647edb163a`（Commons 3840px 缩略图硬上限与 429 限流）
产物目录：`C:\Users\27063\Pictures\Wallpapers\Night-16x10\`（8 张 + `overview-night.jpg` + `README.md`；v1 原图未删，隔离在 `_v1-noisy/`）

## 1. 问题：v1 被用户判为「噪点好明显」

用户原话即验收标准：**平坦天空不能有颗粒感**。素材本身不脏，噪点是处理链造成的。

量化方法（可复用）：取平坦天空区域，算 Laplacian 响应的 std，数值越小越干净。

| 版本 | 平坦天空 std | 相对原始素材 |
|---|---|---|
| 原始素材（未处理） | 21.34 | 1.00× |
| v1 | 43.85 | **2.05×（放大一倍）** |
| v2 | 8.03 | 0.38× |

## 2. 根因（按贡献排序）

1. `UnsharpMask(radius=1.6, percent=85, threshold=2)` —— 锐化不区分细节与噪声，夜景暗部几乎全是噪声，85% ≈ 放大 1.85 倍。
2. `contrast=0.30` 的 S 曲线压暗部时把噪声对比拉大。
3. `sat=1.10` 把色噪从 5.59 抬到 7.88。

另一条被验证证伪的思路：把 8 张缩到 1:1（2560×1600）再锐化 20%，结果 sky_std 反而升到 18.09 —— 缩小后重采样再锐化会引入新的高频噪声，不是解。

## 3. 修复：遵循 denoise → tonemap → sharpen

摄影后期（darktable profiled denoise、RawTherapee wavelets、Lightroom AI Denoise）都是这个顺序。先锐化再降噪等于先把噪声强化成「细节」再抹平，只会得到糊掉的噪声。

算法选 **NL-Means**（Buades/Coll/Morel 2005），OpenCV `cv2.fastNlMeansDenoisingColored`，参数 `h=5, hColor=10, templateWindowSize=7, searchWindowSize=21`。理由：比较图像块与块的相似度而非像素邻域，压噪同时保得住楼体边缘与窗格线条；高斯模糊做不到，双边滤波在强噪声下不够。

v2 完整链条（`night.py` / `render.py` 现状）：

1. 裁 16:10
2. `contrast 0.30→0.15`、`sat 1.10→1.04`
3. Bloom 阈值 `0.88→0.90`、强度 `0.30→0.22`
4. **NL-Means 去噪**（上述参数）
5. 暗角 `0.30→0.25`
6. 锐化改为 `UnsharpMask(1.2px, 30%, threshold=3)`，只一次，阈值 3 跳过平坦区
7. JPEG `q=95 + subsampling=0`（4:4:4），避免色度二次压缩再带出色噪

100% 像素对照（左旧右新）：深圳 165.9 → 86.8，曼哈顿大桥 290.8 → 181.4。

## 4. 8 张重出结果（已覆盖）

| 文件 | 分辨率 | 体积 |
|---|---|---|
| sz-night-01-bay-wheel | 5120×3200 | 6.44MB |
| sz-night-02-futian-cbd | 5019×3137 | 4.72MB |
| sz-night-03-futian-wide | 5010×3131 | 4.02MB |
| ny-night-01-lower-manhattan | 5120×3200 | 2.92MB |
| ny-night-02-midtown-aerial | 4040×2525 | 4.73MB |
| ny-night-03-hunters-point | 3840×2400 | 2.87MB |
| ny-night-04-manhattan-bridge | 3840×2400 | 5.79MB |
| ny-night-06-lower-manhattan-b | 3840×2400 | 3.15MB |

单张耗时 6–14s。仍可调的两个旋钮（代价明确）：`h` 提到 8–10 约再降 30% 噪声但窗格开始软（曼哈顿大桥剩余 181 最适合 h=8）；输出正好 2560×1600 是 1:1 像素最锐但无 2× 富余。

## 5. 落地：Windows 桌面生效，锁屏不可自动化

分配结果（`Sort-Object {Get-Random}` 真随机）：Windows 桌面 = ny-night-04-manhattan-bridge，Windows 锁屏 = sz-night-01-bay-wheel，TianQue 桌面 = sz-night-02-futian-cbd，TianQue 锁屏 = ny-night-02-midtown-aerial。

**桌面临用 `SystemParametersInfo(20,0,path,3)` 返回 True，但真正的生效证据是 `TranscodedWallpaper` 缓存的时间戳随之更新**——只改注册表 `Wallpaper` 不代表系统读了图。

**锁屏在本机不可脚本化**：系统为 Windows 11 家庭版（CoreCountrySpecific，Build 26300）。`PersonalizationCSP\LockScreenImagePath` + `LockScreenImageStatus=1` 能写入但家庭版忽略（该通道仅专业版/企业版/教育版生效）；`LockScreen.SetImageFileAsync` 在 PowerShell 5.1 下反射不出 `IAsyncOperation` 重载直接失败。结论：这里只能用户手动「设置 → 个性化 → 锁屏界面 → 图片 → 浏览」。

**TianQue Linux** 用 `apply-wallpaper.sh`：自动探测 Windows 分区挂载点（`/mnt/c`、`/mnt/win`、`/run/media/*/Windows` 等），按 DE 分支——GNOME `gsettings`（桌面+屏保两处）、KDE `plasma-apply-wallpaperimage` + `kscreenlockerrc`、XFCE `xfconf-query`、Sway `swaybg`；识别不出就直接报错而非瞎猜。未挂载 NTFS 时先 `sudo mount -t ntfs3 /dev/nvme0n1p3 /mnt/win`。

「两个机子」按同机双系统理解；若指弟弟机 `LAPTOP-SDOQT8E5` 则需先拷贝 `Night-16x10` 整个目录过去。

## 6. PowerShell 踩坑

内联 Python/PS 里写 Windows 路径必须用 raw string 或双反斜杠：`'[W]::SystemParametersInfo(20,0,"C:\Users\...",3)'` 触发 `unicodeescape ... truncated \UXXXXXXXX escape`（`\U` 被当 Unicode 转义）。
