---
id: "342abc33-43de-4536-978e-78c5354a6db6"
title: "故宫 OBJ → Minecraft 蓝图：S=8.6 直写 Anvil 流水线、材质抖动收敛与瓦垄方向根因（2026-11-11）"
description: "故宫 forbidden_city.obj（203 MB / 172.4 万三角）体素化到 1.437 亿方块并直写 saves\\机械动力 的 .mca：五段流水线与关键参数、暂定验收状态、材质抖动减淡规则、瓦垄 X%3 方向错误的根因与正确做法、细节瓶颈是模型精度而非分辨率，以及 C 盘中间产物爆盘后用 junction 迁到 D 盘的操作与教训。"
status: "active"
created_at: "2026-11-11T15:38:39.198Z"
updated_at: "2026-11-11T15:38:39.198Z"
content_hash: "1805992c2ae7fabe2f5adf3be85312ca4bad1fe32d63c4618df2e243671022bf"
source_paths:
  - "mcopt/vox2mca.py"
  - "mcopt/obj2vox3.py"
  - "mcopt/install-mca.ps1"
  - ".dsh/PLAN.d/gugong-minecraft/archive.md"
session_ids:
  - "9758c299-4f31-4d8a-b7db-9b9a18b21199"
memory_body_ids:
  []
---

# 故宫 OBJ → Minecraft 蓝图：S=8.6 直写 Anvil 流水线（2026-11-11）

承接早期可行性/预算文档（见文末引用）。本篇记录**下游实现**：从体素阵列直接写 Anvil `.mca` 进存档、材质抖动收敛、瓦垄方向错误的根因，以及工作目录从 C 盘迁到 D 盘的教训。

## 任务与当前状态

把 `projects/gugong/out/forbidden_city.obj`（203 MB / 517 万顶点 / 172.4 万三角 / 20 种 usemtl）转成 MC 1.21.1 世界数据，写进 `saves\机械动力`，目标「位置正确、无可见缝隙、材质有细节」。

- 数据源：`mcopt/fg/out/gugong_s86.npz`，1.437 亿体素（X/Y/Z int32 + S uint8），无瓦垄
- 已装载：`mcopt/fg/out/mca_d3/`，272 个 `.mca`，1,090 MB
- 放置原点 `(-140020, -64, -194)`，世界占位 `x[-140020,-132511] y[-64,315] z[-194,9103]`
- chunk 槽位自检：12,288 个 chunk，`ok=12288 bad=0`
- 状态：等用户进游戏验收（位置/朝向、屋顶梳子缝、颜色）。验收坐标 `/tp @s -140020 20 -194` → `/tp @s -136265 20 4455` → 俯视 y=300。
- 世界高度靠 datapack `mcopt/fg/out/worldheight512/`（`min_y=-64, height=512` → y∈[-64,447]）

## 流水线（五段）

1. `obj2vox3.py` — OBJ 解析 + 主轴 2D 投影光栅化体素化，分块导出 `.nbt` 与 npz；`--scale/--min-area/--bbox/--only` 控制范围。
2. `nbt_gather.py` — 分块 nbt 汇总为全局 npz + meta json（位置参数 `(base, npz, S, NT)`）。
3. `vox2mca.py` — **核心**：全局 npz → Anvil `.mca`，含 3D 膨胀与材质抖动。
4. `detail_roof.py` — 只改 block state 不改几何的屋面可选后处理（瓦垄，当前已撤，见下）。
5. `install-mca.ps1` — 提权（UAC）装载到存档，日志 `install-mca.log`；验证脚本 `verify_mca.py` / `validate_mca.py`，回读渲染 `mca2npz.py` + `render_npz.py --pixel 3`。

关键工程参数写死在代码里（`--bbox` / `--min-area` / `PLACE` / `RX0..RZ1`），改之前先读源码。

## 结论一：细节瓶颈是模型精度，不是分辨率（最重要）

中位三角边长实测 **1.03 m**。继续提 scale 只放大同一批三角，不会增加真实构件细节，反而让三角在体素网格上更"阶梯化"。所以 S=8.6 已接近该模型的可用上限；要更多细节只能换模型源或程序化补构件（屋脊/斗拱/栏杆/窗棂）。这条结论避免反复重跑高 scale 试验。

## 结论二：材质抖动必须"色差极小"，否则显脏

用户反馈"颜色太杂"的根因不是语义错，而是同一语义分给了明度差过大的方块（`gold_block` 247,204,60 与 `yellow_concrete` 200,170,80 混进 `yellow_terracotta` 216,168,52）。收敛规则：**每个语义只用两个色差极小的方块**，主体占 ~85–90%、点缀占 10–15%：

| 语义 | 主 / 辅 |
|---|---|
| 黄琉璃瓦 | `yellow_terracotta` 88 / `yellow_glazed_terracotta` 12 |
| 红墙 | `red_terracotta` 78 / `red_nether_bricks` 22 |
| 汉白玉 | `quartz_block` 82 / `smooth_quartz` 18 |
| 广场砖 | `smooth_stone` 88 / `andesite` 12 |
| 黑石 | `polished_blackstone` 85 / `blackstone` 15 |

## 结论三：瓦垄方向错误的根因（可复现的教训）

第一版沿 `X % 3` 每 3 格交替瓦色，只作用于暴露屋面。用户看到"错位"——不是 chunk 槽位（自检全过），而是**方向错**：屋顶坡向沿 z（屋脊→檐口），`X % 3` 画的是横穿坡向的条；斜面上每条垄要跨 3 格水平才降 1 格高，于是每条都变成一级台阶，形成锯齿/"错位"感。已整条撤掉。

正确做法：按**每个屋顶面的实际坡向**画平行于屋脊→檐口的线，需要每个体素带法线。当前 npz 只有 XYZ+S，无法线；可从 `obj2vox3.py` 增加一路输出（每个方块来源三角已知）重新生成。早点识别"方向性装饰不能统一用一个轴"可省一次全量装载。

## 结论四：中间产物爆盘与工作目录迁移

- 症状：C 盘被写入数十 GB，随后 3 个进程并发 OOM（`Unable to allocate 548 MiB`，机器 31.7 GB 内存 13.8 GB 空闲）。
- 根因：`C:\Users\27063\mcopt\fg\out\` 累积 **19.9 GB** 中间 npz/mca（`gugong_s10.npz` 2.4 GB、多份 1.78 GB 的 s86 变体、旧 `mca_*` 目录），并非存档；存档本就在 D 盘。
- 处置：删废弃产物 9 GB（20G→11G）后重跑通过；再把整个工作目录 `robocopy /E /MOVE` 搬 12.37 GB 到 `D:\mcopt`，并在 C 盘原位建 **junction**：`C:\Users\27063\mcopt -> D:\mcopt`。脚本零改动，`C:\...` 路径照常工作。C 空闲 44.3→73.4 GB。
- 教训：优先用 junction/符号链接改路径，而不是批量改脚本里的绝对路径（那次改文件还撞上只读文件 `batch_mca.py`）。

## 其他踩坑要点

- chunk 槽位 bug 曾导致整体错位；写盘后必须做 `ok/bad` 自检再装载，别只看文件数。
- 装载 `.mca` 到存档需要提权；`install-mca.ps1` 负责 UAC 与日志。
- Python here-doc 里写 Windows 路径会触发 `unicodeescape` 错误，写文档/脚本时用 raw string 或转义。
- 旧版本产物（s10/s8/s6/s5/s4、`mca_d1/d2`）确认废弃后及时删，避免再次挤爆内存与磁盘。

## 相关文件

- 跨会话完整档案：`C:\Users\27063\.dsh\PLAN.d\gugong-minecraft\archive.md`（279 行，八节，含十条踩坑与走死的路）
- 会话交接：`C:\Users\27063\.dsh\plans\session-de965e39-af73-457f-93ef-55a6f8532480.md`

## 引用

- [故宫 OBJ → Minecraft：scale/方块数预算与体素化超时根因](documents/active/obj-minecraft-scale-min-area-2026-11-02-1df86ecc.md)
- [gugong 自产 OBJ → Minecraft 体素化：结构实测与材质映射](documents/active/gugong-obj-minecraft-2026-11-02-fbde9b19.md)
- [Minecraft 故宫蓝图：模型源调查与体素化可行性](documents/active/minecraft-2026-10-31-a9c01787.md)
