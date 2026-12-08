---
id: "1cc7a41a-395e-4151-b061-33b9027c0c40"
title: "PvZ 1.0.0.1051 游侠汉化2版中文字体方块排查：Test3D 检测失败 → dgVoodoo2 接管 DDraw（2026-11-02）"
description: "PvZ 汉化版中文显示为方块（豆腐块）的根因取证：注册表 Test3D 显卡检测失败（AlphaModulated blend / Intel UHD）、社区版必须开 3D 加速的硬规则、cnc-ddraw 各参数尝试均失败、dgVoodoo2 2.87.6 部署配置与回滚、user1.dat/users.dat 存档格式与自造存档导致重建号的教训。状态：dgVoodoo2 已部署，等待用户验证。"
status: "active"
created_at: "2026-11-02T10:46:51.628Z"
updated_at: "2026-11-02T10:46:51.628Z"
content_hash: "32f3d7b0a4cfcc1a4d0c00dc9f2a0712a2f31b44c79bdf41db24872701cdc7e4"
source_paths:
  []
session_ids:
  - "02d028e7-05c2-418a-bb73-287b89f1970e"
memory_body_ids:
  []
---

# PvZ 汉化版「文字全变方块」排查记录

游戏：`D:\50-游戏\PlantsVsZombies_CN_v2\PlantsVsZombies.exe`（Plants vs. Zombies 1.0.0.1051，游侠汉化2版）
同一安装包的 `main.pak` / `resources.xml` 缺失问题见文档 `42e00819-8e58-4436-9d6d-1a325c7adf58`。

## 症状

游戏能启动、能玩，但**所有中文（以及英文 UI 文字）显示为方块/豆腐块**。`LawnStrings.txt` 本身是正常 GBK 中文（已验证 `[PEASHOOTER] / 豌豆射手`），排除文本资源编码问题。

## 根因证据链

游戏自己写的显卡检测结果在注册表：

```
HKCU\Software\PopCap\PlantsVsZombies\Test3D
  Version       : 2
  MinVidMemory  : 6
  RecVidMemory  : 14
  FailureReason : AlphaModulated blend not supported.
  Warning       : Unsupported video card: Intel(R) UHD Graphics
```

即游戏选中了 Intel 核显，并判定其不支持 `AlphaModulated blend`（D3D7 时代的纹理混合模式）→ 3D 检测失败 → 渲染路径不可用 → 字形纹理贴不上去 → 方块。

补充证据：`PlantsVsZombies.exe` **没有静态导入任何 `d3d*.dll`**（导入表只有 ddraw / gdi42 / bass 等）；它的 3D 检测走 `ddraw.dll` 暴露的 `IDirect3D7`。因此现代 NVIDIA/Intel 驱动都不会保留 D3D7 的古老 caps，**换独显也救不回来**，必须伪造老显卡能力。

## 社区经验（用户明确要求按此优先）

B站【PVZ改版工具资源整合】及各整合包安装说明反复写：

- 「汉化二版的 PVZ **程序名要是 `PlantsVsZombies.exe` 并且开 3D 加速**，不然字体会丢失/很难看」
- 「进入游戏后请务必开启选项中的『3D 加速』，否则会非常卡」

与现代硬件必然失败的 Test3D 检测互相印证。

## 已试过且失败的方案（勿重复）

1. **强制独显**：`HKCU\Software\Microsoft\DirectX\UserGpuPreferences` 增加 `PlantsVsZombies.exe = GpuPreference=2;` → 无效（驱动仍无 D3D7 caps）。
2. **删 `Test3D` 键**让其重新检测 → 仍失败。
3. **font/ 复制到多个可能工作目录**（`C:\ProgramData\PopCap Games\PlantsVsZombies`、`C:\Users\27063\AppData\Roaming\...`、`...\Local\...`、`D:\50-游戏`），font1..6 的 `.bin` + `.dds` 共 12 个文件 → 无效。注意：`C:\ProgramData\...\userdata` 目录创建会 `PermissionError: [WinError 5]`，该路径不可写。
4. **cnc-ddraw**（原 ddraw.dll）：`renderer=auto` / `renderer=gdi`、`width/height=2466x1544` → `0/0`、`fullscreen=false`、`windowed=true` → 全部无效，仍是方块。推测 cnc-ddraw 重写的 DDS/DXT 纹理上传路径与 2009 年的 `gdi42.dll` 不兼容。

## 当前部署：dgVoodoo2（待用户验证）

cnc-ddraw 已停用并保留回滚：`ddraw.dll` → `ddraw.dll.cnc_bak`（两者不能同名共存）。

dgVoodoo2 **2.87.6**（`dgVoodoo2_87_6.zip`，取自 GitHub releases `dege-diosg/dgVoodoo2`）已解压到游戏目录：

```
D:\50-游戏\PlantsVsZombies_CN_v2\
  DDraw.dll        256,000 B   ← 接管 DDraw + IDirect3D7
  D3DImm.dll       208,384 B   ← D3D7 immediate mode
  D3D8.dll         414,208 B
  dgVoodoo.conf     21,964 B
```

conf 关键项：
```
FullScreenMode        = false     ← 输出到窗口，不切桌面分辨率
dgVoodooWatermark     = false     ← 关右下角水印
VideoCard             = internal3D ← 伪造支持老 D3D 特性的虚拟卡
OutputAPI             = bestavailable
KeepWindowAspectRatio = true
CaptureMouse          = true
Resolution            = unforced
```
`VideoCard=internal3D` 正是为了让游戏问「支持 AlphaModulated 吗」时回答「支持」。

**回滚**：删掉 `DDraw.dll` / `D3DImm.dll` / `D3D8.dll` / `dgVoodoo.conf`，把 `ddraw.dll.cnc_bak` 改回 `ddraw.dll`。

## 存档格式与踩坑

权威格式参考 `plantsvszombies.wiki.gg/wiki/User_file_format`（1.0.0.1051）：

| 偏移 | 含义 |
|---|---|
| `0x000` | 格式版本，必须 `0x0C` |
| `0x004` | 冒险模式当前关卡（1–50；3-5 = 25） |
| `0x008` | 金币（值 = 钱 ÷ 10） |

植物解锁表：`0x0D` Fume-shroom、`0x0E` Grave Buster（墓碑苔藓，用户口中的「石碑藤」）、`0x0F` Almanac unlocked。

**踩坑**：手工构造 `users.dat`（24 B, validFlag=0x0E, count=1, name="PLAYER"）+ `user1.dat` 后，游戏提示**要重新建号** → 说明 `users.dat` 结构未猜对。两个文件已删除让游戏自建。**结论：只改 `user1.dat` 的 `0x004` 字节（所有教程验证过的偏移）是安全的，不要自造 `users.dat`。**

另注：游戏退出时会把存档写回，**不要在游戏运行时改存档**。

## 状态 / 下一步

- dgVoodoo2 已部署，尚待用户确认：①字是否仍为方块 ②是否窗口化 ③Options 里「3D 加速」能否勾选。
- 若仍方块：判断为该汉化包 `gdi42.dll` + `font/` 配对本身无法运行，应直接换社区验证过的完整包，不再在 ddraw 层折腾。
- 若字体正常：用户建号后仅改 `user1.dat` `0x004` = 14（2-4 关，墓碑苔藓已解锁）并可选 `0x008`。
