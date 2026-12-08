---
id: "154d12c2-2acb-49d3-953c-b461fb3b1718"
title: "X1C7 Linux 内屏校色可行性调查：Lenovo Monitor INF 的 23 个 ICM 全无 vcgt，维持 mutter EDID 合成（2026-11-19）"
description: "Linux 侧为 LGD05EE (LP140QH2) 内屏寻找官方校准 ICC 的取证与负结论：innoextract 解包 Lenovo Monitor INF 6.13.3.0、23 个 ICM 无 vcgt、面板不在 LEN40xx 映射表、原色对比证明 EDID 合成优于 Gamut60/95/100 类别定义，结论为不注册 colord、唯一后续路径是色度计。"
status: "active"
created_at: "2026-11-19T10:39:33.136Z"
updated_at: "2026-11-19T10:39:33.136Z"
content_hash: "070543d917c5365c639e2d593fd953d677f0977ceebc673b11f3a91d1da6d176"
source_paths:
  []
session_ids:
  - "44dcddce-4552-42e8-82bd-035a96d822ec"
memory_body_ids:
  []
---

# X1C7 Linux 内屏校色：Lenovo Monitor INF 路线取证与负结论

**日期**：2026-11-19 ｜ **机器**：ThinkPad X1 Carbon 7th，Linux 侧；内屏 EDID `mfg=0x30E4(LGD) product=0x05EE(1518)`，14" 2560x1440（面板鉴定见 `c6ce35f6-1c63-45a0-9de0-9ecd91ded84f`）

**结论一句话**：官方渠道在这台 Linux 机器上**没有可用的校准文件**；23 个 Lenovo ICM 全是色域声明、无 `vcgt` 校正曲线，且本面板不在其 `Monitor\LEN40xx` 映射表中——保持 mutter 的 EDID 合成 profile，不注册 colord。

## 1. 取证流程（可复用）

1. 下载联想 "Monitor INF File" 安装包 `n1moi09w.exe`（6.13.3.0，2019-12-27，987120 B，PE32 i386，Inno Setup）。
2. Linux 侧无需 sudo：`innoextract 1.9`（静态 tar.xz，890320 B）直接解包出 `code$GetExtractPath$/` 下 23 个 ICM + `TPLCD.inf`（67681 B 映射表）。`py7zr` 亦可用；Windows 7z 与 sudo 认证都不必要。
3. 逐个 ICM 解析 tag 表，检查是否存在 `vcgt`（真实 gamma ramp）。
4. 从 EDID 读 manufacturer/product，与 INF 的 `Monitor\LEN40xx` 条目比对。
5. 对比 ICM 的 `rXYZ/gXYZ/bXYZ` 与 mutter 当前 EDID 合成 profile 的原色坐标。

## 2. 关键证据

**全部 23 个 ICM 无 `vcgt`**。tag 集合均为 `desc dmnd dmdd vued view lumi meas rXYZ gXYZ bXYZ rTRC gTRC bTRC wtpt bkpt tech cprt`；DolbyVision 机型追加 `DVB1`，部分追加 `MHC2`（`TPLCD_40BE/40BF/4124/4141/4160/4161/4180/4181/4182/4183`），但**没有一条校正 LUT**。即它们是色域声明（原色坐标 + TRC），不是实测校准。对照：机械革命那台机器官方 zip 的 `Default.icm` 带三条真实 vcgt 曲线——性质完全不同。

**本面板不在映射表**。INF 中 14" 2560x1440 只有 `LEN40A4`(Gamut60) / `LEN40AA`(No color profile) / `LEN40AE`(AUO DV 500nit) / `LEN40AF`(JDI DV 500nit) / `LEN4140`(OLED)；`LGD05EE` 无任何匹配项，联想按 `Monitor\LEN40xx` 硬匹配，强装也不会被自动关联。

**装上去反而更差**（原色坐标对比）：

| 来源 | R | G | B |
|---|---|---|---|
| mutter EDID 合成（当前） | (0.6414, 0.3225) | (0.3008, 0.6296) | (0.1681, 0.0619) |
| `TPLCD60.ICM` Gamut60 | (0.6098, 0.335) | (0.3602, 0.586) | (0.1605, 0.068) |
| `TPLCD95.ICM` Gamut95 | (0.6485, 0.3309) | (0.3212, 0.5979) | (0.1559, 0.066) |
| `TPLCD100.ICM` Gamut100 | (0.6756, 0.3115) | (0.2264, 0.6794) | (0.1374, 0.0408) |

mutter 那组是从**本机 EDID 逐项读出**的；联想三个是「60%/95%/100% NTSC」的**类别定义**。EDID 比类别定义更贴近实物，替换会把色域描述成屏本来不是的样子。

## 3. 处置

- 23 个 ICM + `TPLCD.inf` 归档到 `~/.local/share/icc/lenovo-monitor-inf/`（148 KB），供将来换屏或购买色度计后对照。
- **不注册到 colord**，保持 mutter EDID 合成 profile。
- Linux 社区只有两条路：Monitor INF（已试，无 vcgt）与 DisplayCAL + 色度计；后者在 Wayland 下 ArgyllCMS 访问 gamma ramp 有已知问题，需开 X11 会话。**没有第三条。**

## 4. 另一台机器的对照状态

机械革命 Windows 侧已用官方逐台校色 profile（含真 vcgt）替换并启用加载器，待重启后验证 vcgt 是否真的被加载；若未加载则排查 `ICMProfile` 关联与 ACM 冲突。相关：`66d038f8-f114-4870-b1e4-92e04230ad64`、`f9b34e15-13bb-426a-9c73-043676ee57cd`。
