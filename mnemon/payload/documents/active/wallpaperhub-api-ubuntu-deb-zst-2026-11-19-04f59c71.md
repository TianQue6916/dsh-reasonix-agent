---
id: "04f59c71-8e36-4bc8-ba20-80663f0fb7d4"
title: "厂商官方壁纸通道：wallpaperhub API 分页结构与 Ubuntu .deb（zst 内层）解包实测 2026-11-19"
description: "微软/Ubuntu 官方壁纸的可复用抓取通道：wallpaperhub.app 非公开 API 的分页与 resolutions 直链结构（微软 creator 5877 张、label=Official 过滤）、Ubuntu 官方包只能从发行版 .deb 取且新版内层为 data.tar.zst 需 zstandard 二次解压、镜像目录可达性（aliyun/ustc 可列、清华 403）、本机 C:\\Windows\\Web 自带 16:10 官方套图，以及 apply-wallpaper.sh 的多桌面环境用法。"
status: "active"
created_at: "2026-11-19T15:38:26.766Z"
updated_at: "2026-11-19T15:38:26.766Z"
content_hash: "22e2a9065d71e9c6e2f6d2f13401801d25627ec96ef7138ff36fa02305a3f5bb"
source_paths:
  - "Pictures/Wallpapers"
  - "Pictures/Wallpapers/apply-wallpaper.sh"
  - ".dsh/learn/run/wallpaper/get_ubuntu.py"
  - ".dsh/learn/run/wallpaper"
session_ids:
  - "1ce00219-7737-44d5-a9ca-2a8a90bea14c"
memory_body_ids:
  []
---

# 厂商官方壁纸通道（2026-11-19 实测）

目标：拿到**厂商原厂**壁纸（微软 Windows 各版本默认/营销图、Ubuntu 各发行版官方套图），而不是图库里的近似品。此前同类工作见 `7be26399-9a8d-4ccc-8741-450e93b31c50`（Abstract 8K）、`d55c8b83-cbf1-4022-ab2e-c1e18ea161d3`（City4K）。

## 一、微软：wallpaperhub.app 的非公开 JSON API

站点页面是 Next.js 渲染，直接爬 HTML 拿不到干净数据；真正的数据在 `/api/v1` 下：

```
GET https://wallpaperhub.app/api/v1/creators/microsoft            → creator 实体，wallpapers=5877
GET https://wallpaperhub.app/api/v1/creators/microsoft/wallpapers?limit=20&page=N
GET https://wallpaperhub.app/api/v1/wallpapers?creators=microsoft&limit=40   ← 等价写法
```

响应结构（可复用的关键路径）：

- `entities[]` → `entity.id / title / label / tags[] / variations[]`
- `variations[].resolutions[]` → `{width, height, ratioX, ratioY, resolutionLabel, url, download}`
- 分页元数据在顶层：`entityType: WallpaperList`、`totalEntities`、`limit`、`page`、`totalPages`、`links[]`（self / self.next / self.last）

要点与坑：

- 图片直链在 `cdn.wallpaperhub.app`，`resolutionLabel` 为 `Original` 的即原生分辨率（如 5000×2813）。
- 官方原厂图靠 `label == "Official"` 区分，其余是 `Bing Wallpaper`（每日图）等；`tags` 里带 `windows`。
- 20/page、微软共 294 页；抓带并发分页时**偶发 `TimeoutError`（300 张里挂了 2 页）**，需要重试而不是当作无数据。
- 同一 creator 下的 Bing 每日图数量远大于 Official，不做 label 过滤会淹掉目标。
- `download` 字段可能为 `null`，用 `url`。
- 该 API 是站点自用接口，非公开承诺；复用前先 `http=200` 探测一次。

## 二、Ubuntu：只能从发行版 .deb 取

`wallpaperhub.app` **没有**任何 Linux 发行版 creator（ubuntu / linux / debian / arch / gnome / kde / canonical 全 404），`linux=fedora` 甚至 `http=000`。Ubuntu 官方壁纸的真实来源是包 `ubuntu-wallpapers*`。

镜像可达性实测：

| 源 | 结果 |
|---|---|
| `mirrors.aliyun.com/ubuntu/pool/main/u/ubuntu-wallpapers/` | 200，**可列目录** |
| `mirrors.ustc.edu.cn/ubuntu/pool/main/...` | 200，可列 |
| `mirrors.tuna.tsinghua.edu.cn/ubuntu/pool/main/u/...` | **403**（目录列表被禁） |
| `launchpad.net/ubuntu/+source/ubuntu-wallpapers` | 25s 超时，不能作为脚本入口 |
| `ubuntu.com` / `assets.ubuntu.com` | 200 / 401，无壁纸集合 |

包名规律：`ubuntu-wallpapers_<版本>_all.deb`（主包）+ 按代号拆的 `ubuntu-wallpapers-noble|resolute|stonking_...`（该版本的新增套图）。

**最大的坑：新版 .deb 的内层压缩是 zstd。** `.deb` 是 `ar` 容器（magic `!<arch>\n`），成员为 `debian-binary` / `control.tar.zst` / `data.tar.zst`；Python `tarfile` 直接开包会报

```
ReadError: not a gzip file / not a bzip2 file / not an lzma file / invalid header
```

正确做法：先 `ar` 定位 `data.tar.zst`（或直接按 ar 结构切片），用 `zstandard` 解成 `data.tar`，再 `tarfile` 展开。本机 `zstandard 0.25.0` 可用，CLI `zstd` 在 `/d/miniconda/Library/bin/zstd`。单包体积可观（`ubuntu-wallpapers-stonking_26.10.1` 154.7 MB），只取 `usr/share/backgrounds/` 下的图，其余丢弃。

产出规模参考：`26.10.1` + `noble_24.04.2` + `resolute_26.04.2` 三个包共解出 31 张，绝大多数 3840×2160，最大 `Province_of_the_south_of_france_by_orbitelambda.jpg` 10000×5622。

## 三、本机已有的微软官方套图

`C:\Windows\Web\` 内置 22 张微软官方壁纸，原生 **16:10 / 3840×2400**（正好是 2560×1600 内屏的 1.5 倍），比 16:9 的营销图更贴合本机屏幕；其中 `02-Screen-img102.jpg` 为 6400×4000。ThemeA 暗色弧光球 / ThemeB 彩色玻璃 / ThemeD 浅色花瓣才是 Win11 真正的设计语言。要 16:10 官方图时优先从这里拷，不必走网络。

## 四、桌面应用（多环境）

`Pictures/Wallpapers/apply-wallpaper.sh` 重写为通用切换脚本：自动寻找挂载点，按 `XDG_CURRENT_DESKTOP` 分四路——GNOME/`gsettings`（gsettings 同时设锁屏）、KDE/PlasmaScript、XFCE/`xfconf-query`、Sway 或 i3/`swaybg` 或 `feh`；支持 `--list` 列图、指定文件名、无参时默认用 Ubuntu 24.04 官方暗色 Numbat。Windows 侧用 `SystemParametersInfo` 设置并校验 `TranscodedWallpaper` 的时间戳与大小作为生效证据。

## 五、未覆盖

微软 5877 张只翻了 15 页（300 张）。若需特定版本默认图或旧 Hero 图，按 `page` 续翻或按标题检索；同一 API 亦收录 Apple / Google / SpaceX 等厂商，换 creator slug 即可。
