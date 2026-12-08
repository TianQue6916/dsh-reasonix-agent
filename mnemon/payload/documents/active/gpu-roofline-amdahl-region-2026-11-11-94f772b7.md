---
id: "94f772b7-7d9d-4663-adf4-4d3a74061b7a"
title: "故宫体素流水线的 GPU 加速适用性判定（Roofline / Amdahl）与 region 装载的两个静默失败点（2026-11-11）"
description: "为什么这条流水线不该上 GPU：按算术强度逐步拆解 vox2mca 的 180 s 瓶颈、PCIe 4.0 x8 的 0.24 s 往返门槛、zlib 串行不可拆；附「什么条件才该上 GPU」的四项判据表。另记 install-mca.ps1 一次全程 exit 0 但未复制的路径歧义根因，以及 d3/d5 region size 完全相同必须比 sha256 的校验结论。承接 ac9200da 与 342abc33。"
status: "active"
created_at: "2026-11-11T16:21:18.688Z"
updated_at: "2026-11-11T16:21:18.688Z"
content_hash: "2a1a12bbd58b59cb44a7724684ac3586ec12063a48c0f7832a03611b110813a6"
source_paths:
  - "mcopt/install-mca.ps1"
  - "mcopt/vox2mca.py"
  - "mcopt/obj2vox3.py"
  - ".dsh/PLAN.d/gugong-minecraft/archive.md"
session_ids:
  - "4231b250-0914-4af4-9ba7-2e31fd8c3682"
memory_body_ids:
  []
---

# GPU 适用性判定 + region 装载的两个静默失败点

承接 [ac9200da](documents/active/minecraft-region-mca-s-8-4-2026-11-11-ac9200da.md)（.mca 写入链路与逐块校验）与 [342abc33](documents/active/obj-minecraft-s-8-6-anvil-2026-11-11-342abc33.md)（S=8.6 直写 Anvil 五段流水线、junction 迁盘）。

背景：整条 `obj2vox3 → heightfield → ridge → vox2mca → 装载` 里最长的一步是 `vox2mca` 的 180 s，而点云规模是 1.4 亿级，直觉上「这么多点应该上 GPU」。实测与本机硬件规格说明这个直觉是错的，下面是可复用的判定过程，而不是一次性结论。

## 一、先算算术强度，再谈算力

任何 kernel 的上限是 Roofline：`P ≤ min(P_peak, B × I)`，`I = FLOP / Byte`。
`I` 大（每字节算很多次）→ 算力瓶颈，GPU 赢；`I ≈ 0` → memory-bound，GPU 只能拿到带宽比。

本机（RTX 5070 Laptop，8 GB 显存，PCIe 4.0 **×8**，笔记本插槽普遍裁到 x8）：

| | 带宽 | FP32 |
|---|---|---|
| CPU（DDR5 双通道） | ~70 GB/s | ~1 TFLOPS |
| RTX 5070 Laptop | ~384 GB/s | ~20 TFLOPS |
| 比值 | **5.5×** | 20× |

所以排序 / 比较 / 散列 / 布尔掩码这类操作**最多快 5.5×**，不是 100×。只有 `I = O(n)` 的 GEMM 型计算才接近 20×。

## 二、逐步拆：谁值得上 GPU

| 步骤 | 在做什么 | 现状耗时 | GPU 预期 | 卡在哪 |
|---|---|---|---|---|
| `obj2vox3` 体素化 | 14.9 万三角光栅化到 7508×8105 | 340 s（只跑过一次） | **10–30×** | 无分支、完全并行，是唯一真正划算的 |
| `heightfield` 每列最高 | 1.4 亿 int64 radix sort | ~9 s | 8× | `I≈0`，纯 bandwidth |
| `ridge` 检测 | 60.8 M 像素形态学 + 距离变换 | 1–2 s | 2–3× | 传输开销占比过高 |
| `vox2mca` 写 .mca | palette 编码 + bit pack + **zlib deflate** + 写 1.1 GB | **180 s** | **≈1×** | 见下节 |
| `render_npz` 出图 | 光栅化 + depth 排序 | 数秒，一次性 | 5× | 不值得写 kernel |

## 三、`vox2mca` 为什么 GPU 帮不上（这是关键结论）

1. **zlib/deflate 是串行流式算法**：后一字节的 Huffman 编码依赖前面的状态，整个 section 有数据依赖，无法拆开并行；Anvil 格式只认 zlib，换 nvcomp 游戏读不了。
2. **有状态、有分支的打包**：每 4096 方块按 `bpe = max(4, (n-1).bit_length())` 打包成 long array，每个 chunk 是极小任务，kernel launch 开销吃掉全部并行收益。
3. **写盘本身是瓶颈**：1.1 GB 落盘，GPU 无从参与。

Amdahl 复核：排序 9 s → 0.15 s（`p = 9/204`）在 204 s 的总时长里只换来约 4.4% 提升。**「点数多」不等于「算得多」**，这是最容易高估收益的地方。

## 四、PCIe ×8 给出的门槛

数据 1.4 亿 × 13 B ≈ 1.9 GB，×8 gen4 ≈ 16 GB/s → 上车 119 ms、下车 119 ms，往返 0.24 s，比显存带宽慢 24×。

- 任务 > 10 s：0.24 s 可忽略，GPU 划算（体素化 340 s 属于此类）。
- 任务 < 100 ms：传输成为主成本，留在 CPU（ridge 检测正好在边界）。

## 五、判据表：什么时候才真的该上 GPU

| 条件 | 现状 |
|---|---|
| 单次 > 10 min | ✗ 最长 340 s |
| 要重复跑 > 20 次 | ✗ 体素化只跑过一次，改细节只改 state |
| `I > 10` | ✗ 全是 memory-bound |
| 数据能常驻显存 | ✗ 8 GB，1.9 GB 勉强，中间数组一叠就爆 |

四项全不满足。此外 CUDA 的失败模式与本项目纪律冲突：越界写不崩溃而是**静默污染**相邻线程结果、race condition 概率性、`atomicMax` 破坏浮点可复现性 —— 而现有正确性保障恰恰建立在「每个中间产物都能用 Python 读回来检查」之上（`verify_mca.py` 反解比对、chunk 槽位自检 278,528/278,528）。

**真正该优化的方向不是 GPU，而是增量**：参数搜索（widen 3/4、吻 29/20 层）的瓶颈是 180 s 的 zlib 全量重写 272 个 region；最省时间的做法是**只重生成受影响的 region**。

## 六、静默失败点 #1：junction 造成了「路径存在但内容不同」

`C:\Users\27063\mcopt` 是指向 **`D:\80-系统\mcopt`** 的 junction，而不是档案里写的 `D:\mcopt`。把产物复制到 `D:\mcopt\fg\out\mca_d5` 后，提权脚本仍经 junction 解析 `$src` 去 `D:\80-系统\mcopt` 找 → `throw "source not found"`。

两个放大器使它极难察觉：
- `throw` 被 `catch` 吞掉，transcript 里**一行输出都没有**，开始与结束时间同一秒，脚本仍返回 **exit 0**。
- 提权进程（`Start-Process -Verb RunAs`）的输出不回传到当前 shell，只能事后读 transcript 与 log 文件。

结论：这类写存档脚本里，**源路径一律写绝对路径**，不要依赖 `$HOME` 下的 junction；并且 `catch` 之后必须显式设置非零退出码。

## 七、静默失败点 #2：size 相同，所以 size 校验无效

d3 与 d5 的同一个 region 文件 size 完全一致（`4,202,496 B`），因此「272 个文件 size 全部一致」这条校验**在版本切换时天然无法发现问题**。

- 校验必须比 **sha256**：太和殿 `r.-267.8.mca` 存档 = `860eb40c164f890b`（d5），旧 d3 = `762c120dd6d0d167`，二者 size 相同而 hash 不同。
- 不要用 mtime 判断（`Copy-Item` 保留源 mtime，「最近 N 分钟」判据无效）。

以上两点已同步到 `install-mca.ps1` 与其注释（`# 校验用 size 比对，不用 mtime` 一条据此改为 sha256）。
