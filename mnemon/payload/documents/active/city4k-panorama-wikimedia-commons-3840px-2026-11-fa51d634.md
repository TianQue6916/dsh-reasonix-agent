---
id: "fa51d634-0ac7-46a2-9074-41647edb163a"
title: "City4K-Panorama：Wikimedia Commons 全景壁纸与 3840px 缩略图硬上限实测（2026-11-19）"
description: "8 张 3840 宽城市全景壁纸的交付清单与出处，以及从 Wikimedia Commons 抓高分辨率图的实测结论：缩略图服务硬性上限 3840px、三种绕过写法全部失败、原图 27MB+ 触发 429 限流需慢速重试、此前\"打不开\"实为 Windows schannel 证书吊销检查而非网络不通；另附 3:1 全景在 16:9 上无法真正 4K 的显示限制。"
status: "active"
created_at: "2026-11-19T11:49:01.435Z"
updated_at: "2026-11-19T11:49:01.435Z"
content_hash: "10d1df39989eece4c0318958e4172e731caa8750c5679e9f99e6daa17316041b"
source_paths:
  - "Pictures/Wallpapers/City4K-Panorama"
  - ".dsh/learn/run/wallpaper/pano.py"
  - ".dsh/learn/run/wallpaper/bg_pull.py"
session_ids:
  - "f20a12d4-92e4-4589-a897-ad932295fbd6"
memory_body_ids:
  []
---

# City4K-Panorama：Commons 全景壁纸与 3840px 硬上限

日期：2026-11-19 ｜ 目标机器：Windows（`C:\Users\27063`）｜ 图源：Wikimedia Commons
关联前作：[City4K 城市壁纸集与批量抓图下载策略实测](d55c8b83-cbf1-4022-ab2e-c1e18ea161d3)（Unsplash/Pexels 策略，其中把 Wikimedia 记为不可用——本篇是对该结论的修正）

## 一、交付结果

目录：`C:\Users\27063\Pictures\Wallpapers\City4K-Panorama\`，8 张 + `README.md` + `overview-pano.jpg` 拼图总览。统一输出宽 3840。

| 文件 | 内容 | 输出 | 原始尺寸 |
|---|---|---|---|
| ny-pano-01-lower-manhattan-night.jpg | 下曼哈顿夜景，蓝调天空 + 水面倒影 | 3840×1396 | 17404×7739 |
| ny-pano-02-lower-manhattan-dusk.jpg | 下曼哈顿黄昏，暖金 + 布鲁克林桥 | 3840×1200 | 12800×4000 |
| ny-pano-03-midtown-dusk.jpg | 中城全景，粉紫云层 | 3840×768 | 25000×5000 |
| ny-pano-04-brooklyn-bridge-day.jpg | 布鲁克林大桥 | 3840×1280 | 26508×8836 |
| sh-pano-01-the-bund-night.jpg | 外滩夜景全景 | 3840×1250 | 13194×4296 |
| sh-pano-02-lujiazui-night.jpg | 陆家嘴雾夜 | 3840×2561 | 8192×5464 |
| sh-pano-03-storm-lujiazui.jpg | 暴雨夜陆家嘴，青蓝戏剧光 | 3840×1795 | 4000×1870 |
| bj-pano-01-central-axis.jpg | 北京中轴线：永定门→故宫→CBD | 3840×2560 | 6506×4337 |

为什么比前一批好：这批是专业摄影师拼接的多张全景原图（17404×7739 / 25000×5000 / 26508×8836），动态范围与构图明显强于 Unsplash/Pexels 上最宽 6000px 的单张投稿；北京中轴线那张古建与国贸压在同一视线上的构图，普通图库找不到。

## 二、Commons 抓图流程

1. 先按分类探测库存量：`Category:Skylines of New York City` 为 0，`Category:Manhattan skylines` / `Category:New York City skylines` 各约 10，`Category:Lower Manhattan skyline` 只 1——分类名不能凭直觉猜。
2. 用 API `imageinfo` 批量拉候选的原始宽高，按宽度阈值筛（本轮 267 个标题 → 132 个候选），而不是先下载再看。
3. 生成 132 张缩略图拼成联系表（contact sheet）目视筛选：132/132 张耗时 109 s，这一步不能省——前作已证实按标题猜内容误标严重。

## 三、核心限制：缩略图服务硬性 3840px 宽度上限

- Commons 的缩略图服务（`thumb.wikimedia.org` / `upload…thumb/` 路径）**硬性把宽度压到 3840**，与请求参数无关。
- 实测三种绕过写法全部失败：
  - `?width=6000` 直接请求 → 被压回 3840；
  - `Special:Redirect/file?width=6000` → 同上；
  - 手工拼 `…/thumb/x/xx/<name>.jpg/6000px-<name>.jpg` → 3000/4000/5000/6000px 一律 `HTTP 400 Bad Request`。
- 结论：**要真·6K 只能下原图**（27 MB 起），没有中间路径可走。任何"Commons 可以给任意宽度"的预期都是错的。

## 四、原图下载的 429 限流

- `upload.wikimedia.org` 对连续原图请求返回 `HTTP 429 Too Many Requests`（单张 27.2 MB 的 range 请求即触发）。
- 处理方式：后台慢速重试脚本 `C:\Users\27063\.dsh\learn\run\wallpaper\bg_pull.py`，45 s 间隔、最多 8 次，只拉最关键的三张原图（下曼哈顿夜景、布鲁克林桥、外滩）。多次重试仍报 HTTPError 说明限流窗口比预期长，不能靠加并发解决。
- 拿到原图后同一套 `pano.py` 重跑即可把纽约/上海从 3840 拉到 10000+ 真实分辨率，参数不用改。

## 五、TLS 误判教训

前一阶段把 `upload.wikimedia.org` 记为"TLS 直接失败、不可用"（见前作）。本轮查明：真实原因是 **Windows schannel 的证书吊销检查**（`CRYPT_E_NO_REVOCATION_CHECK`）拦截，不是站点不可达；curl 加 `--ssl-no-revoke` / 放宽吊销检查后即可正常访问。→ 遇到 `http=000` 且 curl 报 schannel 错误，先怀疑吊销检查，别把站点拉进黑名单。

## 六、处理链

`C:\Users\27063\.dsh\learn\run\wallpaper\pano.py`：按 preset 做冷暖分离（阴影推青蓝、高光推橙金）+ 极轻辉光 + 暗角 + 两级锐化 → 统一缩到 3840 宽输出。
踩坑：脚本 `PRESETS` 缺少 `day` 键导致 `KeyError: 'day'`，补 preset 后跑通。脚本按 preset 名查表，新增场景（day/storm）必须同时补表项。

## 七、必须说明的显示限制

3:1 左右的全景在 16:9 屏上设为「填充」会被裁掉两侧，实际可见约 **2480×1396，达不到 4K**。这类图真正适合超宽屏、双屏跨屏，或接受两侧裁切。做壁纸交付时应按目标屏宽高比选图，而不是只看"输出宽度 3840"。

## 八、图源覆盖度

深圳这一轮没有更好的图：Commons 的深圳分类只有雾天远景和市民广场，没有可用夜景全景；目前最好的仍是 `City4K-Design\sz-01-bay-night.jpg`（5568×3132，湾区夜景 + 摩天轮）。
