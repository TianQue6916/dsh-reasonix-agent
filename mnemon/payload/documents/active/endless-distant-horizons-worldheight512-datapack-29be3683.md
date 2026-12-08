---
id: "29be3683-7edf-47e2-a4ee-d34025fd1df5"
title: "故宫蓝图落地通道：endless×Distant Horizons 高度根因、worldheight512 datapack 与蓝图炮可行性判定（2026-11-10）"
description: "在 b0ea8516（S=8/S=10 交付）之后，判定「怎么把 1.9551 亿方块真正放进世界」：endless 0.10.1 jar 内无 DH mixin 导致 y>320 的 sparse pages 不被 DH 读取；改用 dimension_type datapack（min_y=-64/height=512）并配高度探针；Create 蓝图炮被 256KB 上限、#6481/#6076 与 10 tick/方块（约 1131 天）三堵墙否掉；0.11% 全包裹方块证明几何剔除无效；三条路线对比后选离线写 Anvil .mca。含用户「已决定突破世界高度」的决策与待验证项。"
status: "active"
created_at: "2026-11-10T16:44:26.299Z"
updated_at: "2026-11-10T16:44:26.299Z"
content_hash: "9bb1c2c3ea9f58fd48210b2bb98b23c3eca1871d32c67deb60e0b51682bdb69c"
source_paths:
  - "mcopt/fg/out/README.md"
  - "mcopt/fg/out/height_probe.nbt"
  - "mcopt/fg/out/gugong_s10.json"
  - "mcopt/fg/out/worldheight512/pack.mcmeta"
  - "mcopt/fg/out/worldheight512/data/minecraft/dimension_type/overworld.json"
  - "mods/endless-neoforge-1.21.1-0.10.1.jar"
  - "config/endless.json"
session_ids:
  - "c0c63192-f4a6-454c-9374-3bedf1a5daa4"
memory_body_ids:
  []
---

# 故宫蓝图落地通道：高度链路根因与粘贴方案判定

承接 [故宫体素化 S=8/S=10 交付、几何精度天花板与世界高度/DH 排障](documentId=b0ea8516-8992-4cc3-af4e-87340b8f2c51)、[endless 限高 5000 试推](documentId=4a5cedc7-4f1b-416f-bf6d-e08a3c814154) 与 [故宫模型源/规模核算](documentId=a9c01787-a189-4994-a5ae-72cf674c3128)。本篇只回答两件事：**为什么 endless 开着 DH 仍看不见 y>320**，以及**1.9551 亿方块到底怎么进世界**。

## 一、用户决策（本轮定调）

用户明确："我已经决定突破世界高度，你进行优化就行了。" → 不再走「降档到 S=8 塞进 384 格」的规避路线，改为把世界高度做上去。此前算过的 placement.y 表（S=5/6/8 可塞进原版范围、S=10 需 -121 低于 -64）仍是有效参考，但已不是主路线。

## 二、根因：endless 与 DH 之间没有适配层（jar 内取证）

拆 `endless-neoforge-1.21.1-0.10.1.jar` 得到的结构证据：

- `LevelHeightAccessorMixin`、`LevelLightEngineMixin`、`GeneratedSectionCountsAccessor` —— 改高度/光照访问器
- `VerticalPagePayload`、`SectionStorageMixin`、`ChunkAccessMixin`、`ChunkHolderMixin` —— **超出原版范围的方块存在独立 sparse pages，不写进 `LevelChunkSection[]`**
- `endless-sodium.mixins.json` / `endless-embeddium.mixins.json` 内含 `ClonedChunkSectionMixin`、`RenderSectionManagerMixin`、`OcclusionCullerMixin` → Sodium/Embeddium **能看到**这些页
- **整个 jar 没有任何 Distant Horizons mixin**

结论：DH 建 LOD 时按 chunk section 采样，读不到 sparse pages。这不是配置项，是缺适配层。想同时让「原版渲染 + DH」看见高处，只能**真的改 dimension height**（让 `LevelChunkSection[]` 变长，方块回到常规 chunk 存储）；DH 的 datapoint 格式本身支持到 4096 高度。

推论风险：endless 的 `LevelHeightAccessorMixin` 可能把高度访问器接管回自身 `buildHeight`（`config/endless.json` 现为 `{-64, 1000}`），与 datapack 打架 → 二选一（datapack 主导，endless 只做 y<-64 兜底 / endless 主导但 DH 永远看不见）。

## 三、已做的三件事

1. **datapack 已生成并装进存档**（`mcopt/fg/out/worldheight512/`）：
   - `pack.mcmeta`（pack_format 48）
   - `data/minecraft/dimension_type/overworld.json`：`min_y=-64, height=512, logical_height=512`
   - 已拷到 `D:\MINECRAFT\.minecraft\versions\1.21.1-NeoForge_21.1.236\saves\机械动力\datapacks\worldheight512`
   - 效果：y ∈ [-64, 447]，441 通高配 `placement.y=-64` 时顶部到 377，余量 70 格。回滚 = 删该文件夹（`install-datapack.ps1` 会留 `.bak`）
2. **高度探针 `mcopt/fg/out/height_probe.nbt`**：21×441×21，y=0..440 柱子，每 40 格 3×3 平台、每 20 格换色。y=320 是原版边界，y=360/400/440 三层可见即证明 dimension height 生效。
3. **排查顺序**：探针先测；若 320 以上仍不显示，临时移出 endless 再测一次，以区分「datapack 没生效」与「endless 抢回访问器」。DH 侧需开 `DistantHorizons.toml` 的 **recalculate chunk height maps**（社区里改过高度的都卡这一步，不重算 LOD 有洞）；高 Y 出洞可用 DHHT 规避。

注：`worldheight512` 的"512"是 dimension height，不是 buildHeight；y<-64 的兜底仍归 endless。

## 四、蓝图炮（Create schematicannon）为什么不可行

| 墙 | 实测/默认值 | 量级 |
|---|---|---|
| 文件大小 | `CSchematics.maxTotalSchematicSize` 默认 **256（KB）**；本机 tile 实测 19–67 MB（`gugong_s10_12`/`_22` 各 67M） | 差 74–262 倍 |
| 已知 bug | Issue **#6481**：超限加载后打印到约 30% 右键打不开菜单、服务端报错；Issue **#6076**：超范围时无限重载 schematic，TPS 崩、watchdog 杀服 | 不是慢，是崩 |
| 速度 | 默认 **10 tick/方块** = 2 方块/s → 1.9551 亿 ÷ 2 ≈ 9775 万秒 ≈ **1131 天（3.1 年）** | 就算 FastSchematicCannon 拉到 4000× 也才约 6.8 h，且 8000 方块/s 的 block update + 光照会先打穿 TPS |

附带成本：需要 1.9551 亿个方块 item（创造板条箱可不消耗，但仍需放入世界）。

## 五、两条被证伪的"优化"捷径

- **几何剔除隐藏方块无效**：1/8 切片（18M 采样）统计「6 个邻居全有」的方块仅 **17289 / 15686178 = 0.11%**，孤立点 0%。模型是纯薄壳，每个方块至少一面暴露 → 靠 occlusion culling 减不了方块。
- **近距卡顿与高度无关**：3864 个区块 × 每区块 28 section、几乎全满；地形世界绝大多数 section 为空不建 mesh，而这是实心的 → 只能降 vanilla render distance（6–8）让 DH 承担远景 + Sodium/Embeddium/Indium + DH CPU 预算拉满，无配置级解法。

## 六、路线判定：选 C（离线写 Anvil .mca）

| | 做法 | 速度 | 风险 | 动 mods |
|---|---|---|---|---|
| A | WorldEdit / FAWE `//schem load` + `//paste -a` | FAWE ~10 万方块/s → 约 30 min | 成熟，光照仍会卡一阵 | 是 |
| B | Axiom | 更快 | 版本耦合紧，1.21.1 需挑 build | 是 |
| **C** | **直接写 Anvil `.mca`** | Python，数分钟–数十分钟 | palette / 光照 / biome 格式细节，出错=坏档 | 否 |

选 C 的理由：① 现有 mods（endless + DH + sodium + iris）自身仍有冲突，再加改世界的模组只多一个变量；② 已有 `gugong_s10` 全局体素坐标（`nbt_gather.py` 汇总的 `.npz`），只是换输出格式；③ `.mca` 离线生成，进游戏即被当作正常地形加载，不受 TPS/光照 tick 预算约束。

**前置硬条件**：`.mca` 按新高度写，若 dimension height 没真正变成 512，区块会被裁 → 探针验证逃不掉。

## 七、待验证 / 下一步

1. 贴 `height_probe.nbt`（`placement.y=0`），回报 y=320/360/400/440 哪几层可见 → 判定 datapack 是否生效。
2. 若失败，移出 endless 复测 → 判定是否 `LevelHeightAccessorMixin` 夺权。
3. 高度确认后，实现 `.mca` 写入器（palette / block state / biome / 高度裁剪），并在 DH 侧开 recalculate chunk height maps。
4. 性能仍按「vanilla render distance 6–8 + DH 远景」调；几何剔除方案已封死，不再投入。

存档侧环境事实：mods 中**没有** WorldEdit / Litematica / Axiom，只有 `buildinggadgets2-1.3.9.jar`（逐方块 tick 预算，救不了 1.9 亿）；`config/create-server.toml` 的 `[schematics]` 段为空，大小限制走 `CSchematics` 默认值。
