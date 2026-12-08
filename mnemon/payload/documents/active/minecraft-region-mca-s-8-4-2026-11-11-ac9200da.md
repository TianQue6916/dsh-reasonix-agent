---
id: "ac9200da-ad76-46ca-8199-2acc5806127b"
title: "故宫体素 → Minecraft 存档 region（.mca）直接写入链路：S=8 模型、4 路并行、逐块校验与回滚（2026-11-11）"
description: "把 gugong_s8x3.npz（S=8 体素）直接写成 Minecraft 1.21.1 存档 .mca region 文件并落盘的完整经验：写盘脚本 vox2mca.py 的 section/palette 索引坑、串行→4 worker 分片的 5.8 倍提速、-64~312 高度核算、verify_mca.py 逐块比对与 .mca 反解渲染两道校验、270 文件回滚清单。承接 OBJ→体素→.nbt 蓝图链路，是「进存档」这一段的实现记录。"
status: "active"
created_at: "2026-11-10T17:47:37.678Z"
updated_at: "2026-11-10T17:47:37.678Z"
content_hash: "a8572bc7844b0a1f54e324e3775c776f6aa588388690ada70f40ee86bc5e72ff"
source_paths:
  - "mcopt/vox2mca.py"
  - "mcopt/verify_mca.py"
  - "mcopt/mca2npz.py"
  - "mcopt/obj2vox3.py"
  - "mcopt/fg/out/gugong_s8x3.npz"
  - "mcopt/fg/out/mca_manifest.txt"
session_ids:
  - "91aa2a44-e139-48b6-bed6-121a80fd5732"
memory_body_ids:
  []
---

# 故宫体素 → 存档 .mca 直接写入（2026-11-11）

承接 [1df86ecc](documents/active/obj-minecraft-scale-min-area-2026-11-02-1df86ecc.md)（OBJ → 体素、scale=3 拍板）与 [a9c01787](documents/active/minecraft-2026-10-31-a9c01787.md)（尺寸硬数据）。那两份止于「体素 → .nbt 蓝图」；本文记录下一段：**跳过 .nbt / Litematica，把体素直接写成 Minecraft 存档的 region 文件**，一次落进 `saves/`。

用户明确的分阶段要求：「建模到 s8 再整完放进存档」「确认高度能放进 -64~312 再继续」「性能利用好低」。

## 1. 输入与坐标约定

- 输入：`mcopt/fg/out/gugong_s8x3.npz`（`obj2vox3.py --npz` 输出，S=8），约 121 M voxels 参与遍历，非空方块 2680513/region 量级。
- 模型局部高度：`y 0 .. 350`，总高 351。
- 放置基点 `y = -38` → 世界 `y -38 .. 312`：底部 `-38 >= -64` ✅，顶部 `312 <= 312` ✅，**一格都不用裁**。地面在 `y=-39`（草方块），`-40` 泥土、`-64` 基岩。
- 落位后建筑占地 `x[-140020, -133036]`、`z[-194, 8454]`，中轴线中心 `-136528, 4130`。
- region 命名：`r.<rx>.<rz>.mca`，1 region = 32×32 chunk。

## 2. 写盘脚本 `vox2mca.py`

逐 chunk 生成 sections + palette + packed long data + Heightmaps + structures，`DataVersion` 对齐 1.21.1。

两个必须记住的索引坑（都实际踩过）：

1. **section 存储顺序**：MC 的 section 索引是 `y*256 + z*16 + x`。正确写法
   ```python
   flat = a.transpose(1, 2, 0).reshape(4096).astype(np.int64)   # 对应 x,y,z -> y,z,x
   ```
   写错的表现是**方块整体错位/切块乱**，但字节数、palette 都对，很容易误判为「存档没问题」。
2. **palette 反查**：`obj2vox3.py` 的 `PAL_FULL` 中 `dark_oak_planks` 同时占索引 7 和 17。任何按 palette 索引做的比较/回填都会错一半。

## 3. 性能：串行 → 4 路分片（5.8 倍）

原设计（有问题）：串行遍历 270 个 region，且**每个 region 都重新 `np.load` 一次 1.5 GB 的 npz**：

```
270 × 1.5 GB ≈ 405 GB 重复 IO
每 region 2.8 s → 全量约 756 s（12.6 分钟）
```

改成**一次加载 + 4 路分片并行**：`--worker i --nworkers 4`，每路各自加载一份 npz 常驻内存（约 1.6 GB/路，合计约 6.4 GB），只遍历自己的 region 子集：

```
270 regions / 4 → 128 s / 129 s / 126 s / 130 s，快 5.8 倍
```
（192 行脚本里 `jobs = [(a.rx, a.rz)]` 分支要保留单 region 调试入口。）

## 4. 产物与落盘

```
270 个 .mca，共 1.1 GB
→ D:\MINECRAFT\.minecraft\versions\1.21.1-NeoForge_21.1.236\saves\机械动力\region\
   目录 16 GB → 18 GB，文件数 270 → 274（原有 4 个）
```

## 5. 两道校验（用户要求「你自己先看一眼有没有错」）

### 5.1 逐块比对 `verify_mca.py`
解 `.mca` → 解压 → 解析 NBT → 还原 `(x, y, z, state)`，与原始 npz 逐块比。抽 7 个 region：西北角、西南角、东北角、东南角、正中心、正北中点、正南中点。

```
(-274,-1)  47336    缺失 0 多余 0 不符 0  PERFECT MATCH
(-274,16)  63928    ...
(-260,-1)  16296    ...
(-260,16)  22008    ...
(-267,-1)  99328    ...
(-267,8)  2680513   ...
(-267,16) 154736    ...
```

**中途假警报**：首次报 `state 不符 586672`（样例 `orig=7 got=17`）。原因不是写盘错，而是校验脚本按 palette 索引比（见 §2.2）；**改成按方块名比后全部归零**。教训：校验脚本自身也要被校验，先看错例样例的数值分布再怀疑数据。

### 5.2 从 `.mca` 反解重渲染
`mca2npz.py` 把存档里的 `.mca` 解回体素 npz（中心 2×2 region，7.85 M voxels），再用 `iso` 渲染出 `fg/out/verify_center.png`（1428×836，23.5 M 点）。图中重檐、黄琉璃瓦、红柱、青绿彩画、广场砖、宫墙均正确，朝向比例无误。渲染器沿用 `nbt2png_mat` 的经验：按 material 上色、painter 顺序 `depth = horizontal + y*1.4`（俯视时 y 大更靠相机需后画，否则背面透出亮块），并改为 numpy 全向量化 + 反转 unique 取「每像素最后一次写入」，O(N log N)。

## 6. 回滚

270 个 `.mca` **全是新增，原本不存在**，回滚无需备份：
- 按清单 `mcopt/fg/out/mca_manifest.txt` 逐个删；
- 或直接删 `region\` 下 `r.-274.*` 到 `r.-260.*` 共 15×18 个文件。

## 7. 其他

- 游戏内定位：`/tp @s -136528 20 4130`（太和殿附近地面）、`/tp @s -136528 300 4130`（俯视）、`/tp @s -136528 60 9500`（南侧看中轴线）。
- `worldheight512` datapack 仍装着（世界高度 512），但建筑只用 `-38..312`，用不到；要回原版删 `datapacks\worldheight512` 即可，与本次写入不冲突。
- 另需确认 `restore-create-config.ps1` 已跑过（`maxRotationSpeed` 回到 1024）。
