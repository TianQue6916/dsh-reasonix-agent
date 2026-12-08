---
id: "8fbd373b-5f19-47ff-9250-569a228bba81"
title: "PvZ 中文字库 font*.bin 格式反推 + 放弃汉化改用 PvZ-Portable 引擎（2026-11-02）"
description: "PvZ 1.0.0.1051 汉化版字体方块的收尾取证：反推 font/fontN.bin 二进制格式（12 字节头 + 1543×18 字节记录，u16@0 为 Unicode 码位）证明字库不缺字（1380 汉字），把根因收窄到 gdi42.dll 的加载/渲染链路；随后按用户「不汉化也行」的指示改用 wszqkzqk/PvZ-Portable 0.2.6，记录部署布局、硬链接 main.pak、快捷方式改指向与回滚方式。引用 1cc7a41a（dgVoodoo2 排查）与 42e00819（main.pak 结构）。"
status: "active"
created_at: "2026-11-02T14:26:14.219Z"
updated_at: "2026-11-02T14:26:14.219Z"
content_hash: "1c332aa4c763c85967f0061b12f2db0a84e2d58e2d4ef73c7819af9e32d9d8bd"
source_paths:
  - ".dsh/plans/70e50dd2-3255-4202-9ab2-ed91757bab5a.md"
session_ids:
  - "70e50dd2-3255-4202-9ab2-ed91757bab5a"
memory_body_ids:
  []
---

# PvZ 中文字库格式反推与「换引擎」收尾（2026-11-02）

承接两份既有记录：
- `1cc7a41a-395e-4151-b061-33b9027c0c40` — 方块字根因排查到 dgVoodoo2 接管 DDraw，等用户验证
- `42e00819-8e58-4436-9d6d-1a325c7adf58` — `main.pak` 结构与 resources.xml 缺失修复

用户验证 dgVoodoo2 方案后回复「无改善」，随后明确表示「完全可以不用汉化的，我只是想玩这个游戏」，任务目标从「修汉化字体」转为「让游戏能正常玩」。

## 1. 硬结论：字库不缺字（font/*.bin 格式已反推）

`font/font1..6.bin` 全部 3,433 字节级一致的结构（6 份字符集完全相同）：

```
[0..3]  uint32  纹理宽      e.g. 768
[4..7]  uint32  纹理高      e.g. 512
[8..11] uint32  字符数      1543
随后 1543 × 18 字节记录：
  [0..1]  uint16  Unicode 码位   ← 首几条 0x20 ' ', 0x45 'E', 0x5F '_', 0x4F 'O', 0x41 'A'
  [4..7] / [8..11] 字形在图集中的坐标/尺寸等
```

- 每份 **1543 字符**，其中 **1380 汉字**、85 ASCII；6 份字符集完全一致。
- 用截图里缺失的界面文字（确定/取消/请输入用户名/开始冒险吧/选项/帮助/退出游戏/读取存档…）逐字比对：**缺字 = 0**。
- `bin` 头声明的宽高与对应 `.dds` 的 `dwHeight/dwWidth` **逐一精确匹配**（768×512、1792×1792、768×640、1024×640、1024×896），全部 `DXT3`、`mip=0`。

踩过的解析坑（值得记）：

- DDS 头字段偏移是 `12=dwHeight`、`16=dwWidth`、`28=mipmap`、`84=fourCC`；按「宽在 12 / 高在 16」读会把 768×512 读成 512×768 之类并得出「尺寸不匹配」的假结论。
- 拿文件字节数反算 `字节数/4/宽` 当作「实际高度」会得到 393216 这类荒谬值（那是 DXT3 压缩后长度，不是像素行数），同样产生假不匹配。**判定 AAA 只能读头字段，不能反算。**
- 记录长度不能靠猜：用 `remaining / count` 得 18.01 → 记录固定 18 字节；再按 `u16@0` 试探解出的码位出现了可读字符序列才确认字段语义。

## 2. 根因收窄（未最终定论）

- `main.pak` 解码后 **`font` / `font1` / `.dds` 出现 0 次** —— 字体不在 pak 里，只能来自磁盘 `font/`。
- `gdi42.dll` 的导入表只有 KERNEL32/USER32/GDI32/COM 等，**不导入 ddraw.dll**；它是自己解析 `.dds` 再用 `CreateDIBSection` 画。
- 已把 `font/` 复制到 8 个候选 CWD（游戏目录、`D:\50-游戏\`、ProgramData/AppData/LocalAppData 的 PopCap 目录、`%TEMP%`、用户主目录、`userdata/font`、`properties/font`）—— 方块未改善。
- 因此剩余可能只有两类：(a) dgVoodoo2 的 DDraw 与 gdi42 的 DXT3 纹理路径冲突；(b) `gdi42.dll` 与 `font/` 版本不配套。停用 dgVoodoo2 的对照实验因用户不想再折腾而未做完，**该分支悬空、未证伪**。

## 3. 采用的方案：改用 PvZ-Portable

社区重写引擎 [wszqkzqk/PvZ-Portable](https://github.com/wszqkzqk/PvZ-Portable)（LGPL-3.0），发布页 v0.2.6 提供多平台静态构建。

选它的理由（有导入表证据）：`pvz-portable-windows-msvc-x64-static.exe`（7,989,760 B, PE32+ / machine 0x8664, sha256 `9b4820b2fee79fe4c99bc3b5b689f3da`）只依赖 USER32/GDI32 一族，**无 DirectDraw、无 3D 加速检测、不带 gdi42.dll**；渲染走 SDL2 + OpenGL ES，窗口可自由拉伸 —— 一次性绕开「分辨率切换 / displayUtil.exe 崩溃 / 字体方块」三个坑。

部署布局（`D:\50-游戏\PlantsVsZombies_Portable\`）：

```
PlantsVsZombies.exe   7,989,760 B   ← v0.2.6 x64 static，改名为 PvZ 常用名
main.pak             25,020,446 B   ← 硬链接到原汉化目录（同名 inode，不占额外空间）
properties\                         ← 含从 pak 内提取的 resources.xml
```

快捷方式 `D:\Desktop\植物大战僵尸.lnk` 已改指向：Target `PlantsVsZombies_Portable\PlantsVsZombies.exe`，WorkDir 该目录，Icon 取 exe 自身。

已知风险与回滚：

- Portable 官方面向 GOTY 1.2.0.1073 资源（`main.pak` ≈163 MB），手上是 1.0.0.1051 的 25 MB 包，**可能报缺资源或黑屏**；若如此需换 GOTY 资源包。
- 原目录 `D:\50-游戏\PlantsVsZombies_CN_v2\` 未做任何删除，dgVoodoo2 的 3 个 dll + conf 仍在；回滚 = 把 lnk Target 改回该目录的 `PlantsVsZombies.exe`。
- Portable 的存档格式与原版不同，位置待确认（`%APPDATA%` 或游戏目录）。

## 4. 过程教训

- 用户对「玩上游戏」的诉求高于「修好汉化」；在两条路成本悬殊时，**换引擎比分位数小时级排查更划算**，应更早摆到台面。
- 同一现象可以被三个假证据带偏（尺寸反算、pak 里找不到 font、DDS 头偏移读错）；判定性结论必须来自格式字段本身而非派生的巧合数值。
