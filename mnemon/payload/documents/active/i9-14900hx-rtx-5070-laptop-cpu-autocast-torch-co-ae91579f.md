---
id: "ae91579f-8eea-419b-be4b-9ae0577fa232"
title: "机械革命 i9-14900HX + RTX 5070 Laptop：CPU 满载实测、混合精度/autocast 收益与 torch.compile(triton-windows) 落地（2026-11-12）"
description: "2026-11-12 实测汇总：i9-14900HX 全核 4.33–4.47 GHz 已满载（855 GFLOPS 持续）、TF32/bf16 autocast 推理最高 6.4× 训练 3.3×、torch.compile 需 triton-windows 3.3.1.post21 + MSVC cl.exe 且仅 bf16 有效 1.19×、控制中心 LiquidHWOC.json 频率 offset 与 GamdeMode.db 功耗档位、传感器全失效。"
status: "active"
created_at: "2026-11-11T17:53:13.941Z"
updated_at: "2026-11-11T17:53:13.941Z"
content_hash: "ea626d6d52f29db0d5b9242a34423ac79ccd9f3e944f8b983f29aed6fc082cdc"
source_paths:
  []
session_ids:
  - "a68043fa-bb14-441a-9338-1dc7bfbaddd0"
memory_body_ids:
  []
---

# 机械革命 i9-14900HX + RTX 5070 Laptop：软件层加速实测与硬件余量结论（2026-11-12）

主机：机械革命笔记本，Intel Core i9-14900HX（24C/32T：8 P-core + 16 E-core，base 2.2 GHz）+ RTX 5070 Laptop 8GB（Blackwell sm_120，36 SM），torch 2.7.1+cu128，Python 3.13，numpy 2.3.5（scipy-openblas 0.3.30）。

前序：FP32 baseline 11.67 TFLOPS / FP16 45.77 TFLOPS 来自 [[0d1a3e2b-a0c1-4f11-aedc-3aedeedaaf98]]（cu118→cu128 迁移）；控制中心温度/utilization 恒 0 的排查见 [[5b1d351a-c370-4c8e-a8d1-f35a559d48f3]]。本文只记录该轮新增结论。

## 一、核心结论：软件层 6.9×，硬件层 ~1.1×，不要在超频上投入

| 手段 | 收益 | 风险/成本 |
|---|---|---|
| cu118 → cu128 | 2.86× | 无（已完成） |
| TF32（一行 flag） | 推理 4.7× / matmul 2×，训练 1.78× | 无，精度 -4.9e-4 |
| bf16 autocast | 推理 6.4×，训练 3.3× | 无 |
| torch.compile | 再 ×1.19（仅 bf16 有效） | 装 42MB wheel + 加 PATH |
| GPU 超频 CoreFreqOffset +100 | ~×1.05 | 黑屏/驱动崩溃 |
| GPU 功耗墙 95→115 W | ~×1.10 | 温度 +7°C |
| CPU 超频 | ~×1.00 | 缩缸风险，直接放弃 |

## 二、混合精度实测

4096³ matmul：

| 模式 | TFLOPS | ms | 相对 FP32 |
|---|---|---|---|
| FP32 strict | 11.33 | 12.13 | 1× |
| TF32 | 22.42 | 6.13 | 1.98× |
| FP16 native | 45.47 | 3.02 | 4.01× |
| BF16 native | 46.05 | 2.98 | 4.06× |
| autocast fp16 | 38.82 | 3.54 | 3.43× |
| autocast bf16 | 39.04 | 3.52 | 3.45× |

`nn.TransformerEncoderLayer(d=512, nhead=8, ffn=2048)`，batch=32 seq=128：

| 模式 | 推理 | 训练 fwd+bwd+step |
|---|---|---|
| fp32 | 7.23 ms | 12.32 ms/step |
| tf32 | 1.54 ms（4.7×） | 6.92 ms（1.78×） |
| bf16 autocast | 1.13 ms（6.4×） | 3.75 ms（3.3×） |

要点（why）：
- 小模型收益远大于大 matmul，因为瓶颈从 compute 转为 launch overhead + memory traffic；d=512/b=32/seq=128 时单个 matmul 的 FLOPs 掩盖不住开销。8GB 显存的小卡上混合精度格外划算。
- TF32 = 1+8+10 bit，输入输出仍是 FP32，显存占用不变，只截 mantissa 进 tensor core；`torch.backends.cudnn.allow_tf32` 默认 True，`matmul.allow_tf32` 默认 False（本机实测 `allow_tf32 (matmul): False`）。
- 精度 4.9e-4 远小于 SGD 自身 mini-batch 梯度噪声，故训练可用。
- bf16 与 fp16 速度几乎相同（46.05 vs 45.47）但 bf16 exponent 与 fp32 同宽不会下溢 → 一律选 bf16，免去 GradScaler 整套。

## 三、autocast / torch.compile 的五个坑

1. bf16 不需要 `GradScaler("cuda")`，fp16 需要。
2. loss/reduction 类算子要在 autocast 外或显式 `.float()`（`MSELoss`/`CrossEntropyLoss` 低精度累加在小 batch 下不稳）。
3. `autocast` 只包 forward；`backward()` 自动匹配 dtype，不要包。
4. 不嵌套 autocast（内层覆盖外层）。
5. 先 `torch.compile` 再用 autocast，顺序反了会触发重编译。

## 四、torch.compile 在 Windows + sm_120 上跑通的完整前置

原环境 `triton MISSING`、`cl.exe` 不在 PATH，`torch.compile` 完全不可用。修复：

- `pip install triton-windows==3.3.1.post21`（cp313-cp313-win_amd64，41.5 MB；阿里镜像约 6 MB/s / 6 秒）。torch 2.7.1 的 `_inductor/runtime/hints.py` 期望 Triton `['3.2.0','3.0.0']`，实测 3.3.1 可用。上游 `woct0rdho/triton-windows` 是 Windows 上唯一可行方案。
- MSVC：已装 VS 2026，`cl.exe` 位于 `C:/Program Files/Microsoft Visual Studio/18/Community/VC/Tools/MSVC/14.51.36231/bin/Hostx64/x64`，把该目录加进 PATH 即可（`vswhere` 可定位）。
- Triton 自测：手写 add kernel `max_err = 0.0`，说明 Blackwell sm_120 上 AOT 路径正常。
- 用 stdin（`python - <<EOF`）定义 `@triton.jit` 会因 `inspect.getsourcelines` 拿不到源码报 `OSError: could not get source code` — 必须写成 .py 文件再跑。

编译与性能：

| 模式 | 耗时 | 相对 eager | 编译耗时 |
|---|---|---|---|
| eager fp32 | 7.23 ms | 1× | — |
| compiled fp32 | 7.18 ms | 1.01×（无效） | 3.2 s |
| eager bf16 | 1.25 ms | — | — |
| compiled bf16 | 1.05 ms | 1.19× | 3.2 s |

compiled bf16 相对 eager fp32 合计 6.9×。

为什么 FP32 无收益：matmul 已走 cuBLAS（NVIDIA 手调十几年），inductor 无法超越；compile 的价值仅在融合 `GELU + LayerNorm + dropout mask + add` 等 elementwise，减少 HBM 往返，bf16 数据量减半后收益才显现。

持续警告：`Not enough SMs to use max_autotune_gemm mode`（36 SM 判为过少），即未搜索最优 GEMM 配置；换更大卡后该警告消失、compile 收益会更大。

## 五、CPU：已经跑满，超频无效

满载 55 秒 / 3 分钟持续压测，`%ProcessorPerformance`（100 = 2.2 GHz）：203.7 → 197，折算 4.47 → 4.33 GHz，后段稳定不再下滑 → 无 thermal throttling。全核理论：`8×5.2 + 16×4.0 = 105.6 GHz·core / 24 = 4.40 GHz`，达成率 99%。

持续 FP32 吞吐：numpy(OpenBLAS) 870 GFLOPS / torch CPU 后端 32 线程 821 / 3 分钟持续 855 GFLOPS —— 这是本机 CPU 实际上限，约理论峰值（1.6–2.0 TFLOPS）的 43–53%，差距来自 Gracemont 128-bit FMA 端口数与 P+E 异构线程调度（OpenBLAS 报 `NO_AFFINITY`）。

单线程 154 GFLOPS（2000³，`OMP_NUM_THREADS=1`）→ 154e9/32 = 4.81 GHz，即单核实到 4.8 GHz。各逻辑核采样最大 225%（4.95 GHz），无核触及标称 5.8 GHz —— TVB 需 <70°C + 1–2 核活跃 + PL2 余量 + EC 允许，笔记本上不可达。

结论：`f_eff = min(f_arch, f_pl, f_thermal, f_safe)`，实际被 f_thermal/f_pl 卡住；抬倍频只松动 f_pl，而 `ΔP/P ≈ 3·Δf/f`（P ∝ V²f、V ∝ f），+100 MHz 换 +7% 功耗 +4~6°C，立即被 DVFS 压回，净收益 ≈ 0；且需加压，14900HX 缩缸问题正源于此。Amdahl：GPU 快 13.6×（FP32）/ 53×（FP16），CPU 超 +9% 对 GPU workload 收益为零。唯一潜在受益是单线程延迟敏感场景，不值得。

## 六、超频开关的真实位置与边界（纠正"控制中心调不了"）

功耗（TGP / Dynamic Boost）在笔记本上确实改不了（`nvidia-smi -pl` 显示 `[N/A]`），但**频率 offset 开关存在**：

`C:\Program Files\OEM\机械革命控制中心\AiStoneService\MyControlCenter\LiquidHWOC\LiquidHWOC.json`

```json
{"HWOCsetting":{"HWOCEnable":false,"NormalRun":2,"CustomRun":false,
                "CoreFreqOffset":0,"MemFreqOffset":0}}
```

同目录另有 `GPUPowerSavingSettings.json`（`currentHZList: ["60","240"]`，内屏刷新率切换）与 `GamdeMode.db`（SQLite；表 `game_mode` / `game_config` / `game_profile`，后者含 `configurable_tgp=50`、`dynamicboost=15/0`、`gpu_clock=105`、`pl1/pl2=90/45`、`pl4=240`、`tj_max=95`，按 gpu_type+cpu_type+adpter_type 索引）。`GCUService.exe` / `GCUBridge.exe` 与 `IntelOverclockingSDK.dll` 是执行侧。

边界推算（实测 power.draw 92–99 W vs max_limit 115 W，余量约 20%，基准 1935 MHz）：允许 `Δf/f ≈ 20%/3 ≈ 6.7%` ≈ **+130 MHz**。

| CoreFreqOffset | 预计功耗 | 结果 |
|---|---|---|
| +50 MHz | ~100 W | 未撞墙，约 +2.5% |
| +100 MHz | ~108 W | 接近墙，约 +5%（建议试这个） |
| +200 MHz | ~125 W | 必撞墙，净收益可能为负 |

`MemFreqOffset` 对 4096³ matmul 无用（compute-bound，`utilization.memory` 21–23%），仅对 embedding lookup、大 batch 推理等 bandwidth-bound 场景有意义。offset 不写入 VBIOS，重启即恢复；验证方法：同一 4096³ matmul，baseline 11.67 TFLOPS，若 >12.2 则有效，否则关掉。

## 七、传感器缺失（影响后续任何温度/功耗判断）

- `MSAcpi_ThermalZoneTemperature` 返回 -236°C 无效值；`\Power Meter(_Total)\Power` 恒 0；`CurrentClockSpeed` 恒为 2200（须用 `%ProcessorPerformance` 折算真实频率）。
- Perf 计数器输出含 `_Total` 行，会让 `Sort-Object {[int]($_.Name -split ",")[1]}` 抛错，需先过滤 `_Total`。
- 含义：超频后若要确认是否过热，只能靠控制中心或 HWiNFO，脚本读不到。

## 八、环境健康确认

清掉 /tmp 下 3.2GB pip 临时 wheel（不保留回滚，重下约 6 分钟）后复核未被破坏：torch 2.7.1+cu128、torchvision 0.22.1+cu128、torchaudio 2.7.1+cu128、onnxruntime 1.31.1（providers: AzureExecutionProvider / CPUExecutionProvider）、numpy 2.3.5，rapidocr 链路正常。
