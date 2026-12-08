---
id: "d55c8b83-cbf1-4022-ab2e-c1e18ea161d3"
title: "City4K 城市壁纸集与批量抓图下载策略实测（Unsplash 12 段 Range ≈22x、Pexels 不吃分段、ID 误标率 4/21）2026-11-19"
description: "深圳/北京/上海/纽约 4K 壁纸定稿（12 张，Pictures\\Wallpapers\\City4K，含 manifest 与授权），以及实测得出的抓图下载策略：Unsplash 单流 7–16 KB/s 但支持 HTTP Range，12 段并发到 ~219 KB/s；Pexels 单流 64–136 KB/s 不受益于分段；另外抽样 21 个 Unsplash photo ID 中 4 个内容与标注完全不符，必须逐张目视核验。"
status: "active"
created_at: "2026-11-19T10:54:27.361Z"
updated_at: "2026-11-19T10:54:27.361Z"
content_hash: "a9bc78092096f56e06c9fd90eae227d7038506ba3bfcf3ac8138706e2d493e9d"
source_paths:
  - "Pictures/Wallpapers/City4K"
  - "Pictures/Wallpapers/City4K/manifest.md"
  - ".dsh/learn/run/wallpaper/download.py"
  - ".dsh/learn/run/wallpaper/finalize.py"
session_ids:
  - "f5c6f409-ee3b-494b-84c0-4899ddeacf67"
memory_body_ids:
  []
---

# City4K 城市壁纸集 + 批量抓图下载策略实测

日期：2026-11-19 ｜ 目标机器：Windows，工作目录 `C:\Users\27063` ｜ 站点：Unsplash / Pexels

## 一、交付结果

定稿目录：`C:\Users\27063\Pictures\Wallpapers\City4K\`（12 张 + `manifest.json` / `manifest.md` / `overview.jpg` 拼图总览）

每张都经 PIL 校验：横向、宽 3840、实测分辨率与平均饱和度，排除「缩略图冒充原图」。

| 文件 | 城市 | 内容 | 分辨率 | 平均饱和度 |
|---|---|---|---|---|
| sz-01-futian-bay-night.jpg | 深圳 | 福田/深圳湾夜景 + 湾区之光摩天轮 | 3840x2560 | 0.52 |
| sz-02-shenzhen-bay-day.jpg | 深圳 | 深圳湾春笋（中国华润大厦）+ 人才公园 | 3840x2560 | 0.24 |
| sz-03-futian-cbd-night.jpg | 深圳 | 福田 CBD 夜间楼群鸟瞰 | 3840x2560 | 0.41 |
| bj-01-cbd-china-zun.jpg | 北京 | 国贸 CBD：中国尊 + 央视大楼 | 3840x2560 | 0.49 |
| bj-02-great-wall-autumn.jpg | 北京 | 长城秋色 | 3840x2560 | 0.36 |
| sh-01-the-bund-night.jpg | 上海 | 外滩夜景 + 东方明珠，暖金调 | 3840x2560 | 0.57 |
| sh-02-lujiazui-sunset.jpg | 上海 | 陆家嘴日落镜面倒影 | 3840x2201 | 0.34 |
| sh-03-lujiazui-dusk.jpg | 上海 | 陆家嘴蓝调时刻 | 3840x2560 | 0.22 |
| ny-01-manhattan-day.jpg | 纽约 | 曼哈顿中城白天天际线 | 3840x2383 | 0.23 |
| ny-02-central-park-aerial.jpg | 纽约 | 中央公园 + Billionaires Row 鸟瞰 | 3840x2560 | 0.29 |
| ny-03-brooklyn-bridge.jpg | 纽约 | 布鲁克林大桥 + 下城天际线 | 3840x2560 | 0.20 |
| ny-04-lower-manhattan-night.jpg | 纽约 | 下曼哈顿夜景（One World Trade） | 3840x2560 | 0.88 |

授权：Unsplash License / Pexels License——免费商用、无需署名、不可转售原片。逐张来源 URL 记在 `manifest.md`。

可复用脚本（工作产物，非通用库）：
- `C:\Users\27063\.dsh\learn\run\wallpaper\download.py`：按站点分别设策略（unsplash 走 range 分段、pexels 走单流），带重试与 `OK/ERR` 逐行日志。
- `C:\Users\27063\.dsh\learn\run\wallpaper\finalize.py`：尺寸/饱和度过滤 → 复制并语义重命名到 City4K → 生成 manifest 与拼图总览。注意其 docstring 含 `\W` 需用 raw string，否则出 `SyntaxWarning: invalid escape sequence`。

## 二、下载策略实测（本篇主要可复用结论）

网络环境：跨境源受限，单流吞吐极低。

1. **Unsplash `images.unsplash.com`：支持 HTTP Range，必须分段并发。**
   - Range 探测：`http=206`，能正常返回部分内容。
   - 单线程：约 7–16 KB/s（一张 1–2 MB 的 4K 图需 2–3 分钟）；实测一例 `fetch_file` 单流 1.9 MB 花 185 s（0.011 MB/s）。
   - 12 段并发：约 219 KB/s，提速约 22x；批量 17 张候选总耗时 92 s。
   - 并发 3 张整图（未分段）仅 9–16 KB/s，说明收益来自「分段」而非「多图并发」。
2. **Pexels `images.pexels.com`：吞吐尚可但不受益于分段。**
   - 单流 64–136 KB/s（0.42 MB/6 s、1.65 MB/14 s 等）。
   - 结论：同一批任务里按 host 分派策略，不要给所有源套同一个分段下载器。
3. **不可用/受阻的源**（本机网络下，勿再浪费探测时间）：
   - `wallhaven.cc` API、`openverse` API：连接超时（curl 28，15 s）。
   - `upload.wikimedia.org`：`http=000`，TLS 直接失败。
   - 某地图/图库站点的 city 搜索页：`http=403`（bytes≈5.7 KB 的拦截页）。
   - 抓取 `cityImages.ts` 类站点源码时 curl 报 `schannel: CRYPT_E_NO_REVOCATION_CHECK`，需加 `--ssl-no-revoke` 才能取到内容。
4. **sha256 校验**：`fetch_file` 会返回 sha256，可用于断点续传/去重；但对 <5 MB 的跨境小图，自建 12 段下载器更快。

## 三、踩坑与核验要求

- **Unsplash photo ID 误标严重**：抽样 21 个 ID 中 4 个内容与标注完全不符（标「北京三里屯」实为雅典帕特农神庙；标「深圳」实为劳斯莱斯车头）。→ 任何按「标题/注释声称的城市」批量取图的流程，必须逐张目视（或拼图总览）核验，不能只看文件名与描述。
- 文件名截断导致 `finalize` 匹配失败：下载时保留了完整 ID（`photo-XXXX`），`finalize` 用短前缀匹配会报 MISSING；改为按完整 basename 映射（本次修好后 7 张 → 12 张全部落盘）。
- 写盘校验：目标盘 `C:` 300 GB（余 72.5 GB）、`D:` 652.9 GB（余 192.8 GB），4K 壁纸集体量约 10 MB，无容量风险。
- 尺寸/美化门限参考：`mean_sat` 0.20–0.88、`mean_val` 0.23–0.77 都能用；纯深色夜景（`mean_val` 0.04）或过低饱和（0.19）容易在缩略里显得「灰」，适合副屏/暗色主题而非主屏。

## 四、可扩展方向

优先补夜景调性一致的**东京、香港、新加坡**各 3–4 张（与深圳/上海霓虹一致），但需重新核验 photo ID（见第三节误标率），成本主要在核验而非下载。

## 五、壁纸落地方式

- Windows：右键「设置为桌面背景」，或 `SystemParametersInfo(20,0,<path>,3)` 立即生效。
- Linux（TianQue，挂载 C 盘后路径按挂载点改）：
  - GNOME：`gsettings set org.gnome.desktop.background picture-uri-dark 'file:///...'`
  - KDE：`plasma-apply-wallpaperimage <path>`
