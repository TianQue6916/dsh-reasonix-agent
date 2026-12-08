---
id: "0d1a3e2b-a0c1-4f11-aedc-3aedeedaaf98"
title: "机械革命 RTX 5070 Laptop（sm_120）PyTorch 从 cu118 换到 cu128 的实测收益、镜像源与三个坑（2026-11-12）"
description: "2026-11-12 实测：torch 2.7.1+cu118 缺 sm_120 只能 PTX JIT（4.08 TFLOPS），换 cu128 后原生 kernel 11.67 TFLOPS FP32 / 45.77 TFLOPS FP16；含阿里镜像 20 倍速差、wheel 文件名硬约束、笔记本 nvidia-smi -pl 失效与功耗墙出现时机的结论。"
status: "active"
created_at: "2026-11-11T16:58:29.413Z"
updated_at: "2026-11-11T16:58:29.413Z"
content_hash: "31e3b801f60f322ae06581e9cdf5dfa75622870dea53835b91b357ea6b06f16f"
source_paths:
  []
session_ids:
  - "9b846b77-0c1e-4415-aea5-b435f7fd464f"
memory_body_ids:
  []
---

# RTX 5070 Laptop（sm_120）PyTorch 后端切换：cu118 → cu128 实测记录

工作目录 `C:\Users\27063`（Windows 10/11 + 机械革命笔记本，RTX 5070 Laptop 8 GB，Python 3.13）。
同机硬件盘点见文档 `8f9e6c44-985a-4a0b-841c-d275aeb7da0e`；该 GPU 是否值得上的判据见 `94f772b7-7d9d-4663-adf4-4d3a74061b7a`。

## 一、病因：cu118 里没有 sm_120，全是 PTX JIT

换装前 `torch 2.7.1+cu118 / torchvision 0.22.1+cu118 / torchaudio 2.7.1+cu118`，`torch.cuda.is_available()` 为 True，
但每次 kernel 启动都打印 `sm_120 is not compatible with the current PyTorch installation`，
`arch_list` 只到 `sm_90`，实际走 PTX JIT 回退——**能跑，但慢一个量级**。

换装后 `arch_list` 含 `sm_50…sm_100, sm_120`，`cap (12, 0)`，告警消失。

## 二、收益（4096³ matmul × 20，同机同脚本）

| 指标 | cu118（PTX JIT） | cu128（原生 sm_120） | 变化 |
|---|---|---|---|
| FP32 matmul | 4.08 TFLOPS（11.8 ms/op 量级之外约 4.0） | **11.67 TFLOPS** | 2.86× |
| FP16 matmul | 8.78 TFLOPS | **45.77 TFLOPS** | 5.2× |
| 满载 `power.draw` | 83 W | **92–99 W** | ↑ |
| 满载 `clocks.sm` | 2235–2250 MHz | **1935–2032 MHz** | ↓ 13% |
| 满载温度 | 68.8 °C | 72.9 °C | ↑ |
| elementwise 带宽 | — | 156.4 GB/s（1e8 float） | — |

FP16/FP32 = **3.9×**，是决定「该不该用 `autocast`」的量化依据，比凭经验估的更高。

## 三、关键判断：功耗墙是换完 torch 之后才撞上的

cu118 时代 GPU **在空转**：频率 2235 MHz（≈95%）却只产 4 TFLOPS，kernel 本身低效，83 W 远没吃满功耗预算。
换成原生 sm_120 kernel 后 cuBLAS 才按设计效率跑，功耗立刻顶到 92–99 W，**频率反被压回 1935 MHz**。

```
cu118: 83 W, 2235 MHz,  4.08 TFLOPS   ← 功耗没吃满，是算不动
cu128: 96 W, 1935 MHz, 11.67 TFLOPS   ← 算得动了，顶到功耗墙被迫降频
```

所以「调功耗」这件事的价值排序在换装前后是反的：换装前无意义，换装后才有些边际意义。
不要拿换装前的功耗/频率数据去论证任何功耗结论。

## 四、下载源：官方源在国内不可用，阿里镜像快 20 倍

- `pytorch.org` / `download-r2.pytorch.org`：**185 KB/s**，且会**断流**——下到 2340/3273 MB 后彻底停滞，`curl -C -` 续传也救不回来（服务器不回字节）。
- 阿里云 `mirrors.aliyun.com/pytorch-wheels/cu128/`：**3.77 MB/s**，3273 MB 约 4 分钟完成，`HTTP 200`。
- 清华镜像 `pypi.tuna` 系：**没有 cu128**（`HTTP 404`），别在那里浪费时间。
- 官方 metadata 走 R2 是缓存命中很快，但**大 wheel 与 metadata 是两条链路**，metadata 快不代表能下完整包。

结论：装 CUDA 版 torch 直接走阿里镜像的 `pytorch-wheels/<cuXXX>/` 目录。

## 五、三个坑

1. **本地 wheel 文件名必须保持原样**。存成 `torch_cu128.whl` 会报
   `ERROR: Invalid wheel filename (wrong number of parts)`。
   必须 `torch-2.7.1+cu128-cp313-cp313-win_amd64.whl` 这种 `name-version-pytag-abitag-platform` 五段式。
   下载脚本里改名前先 `os.replace` 到规范名，或一开始就用 `Content-Disposition` 的名字。
2. **Windows 下 `/tmp` 与 `os.path.getsize` 的路径不一致**。Git Bash 的 `/tmp` 在 Python（原生 Win 路径）里不存在，
   直接 `FileNotFoundError: [WinError 2]`。跨 bash/Python 传路径要用 `cygpath -w` 或直接用 `%TEMP%` 下的绝对 Windows 路径。
3. **pip 中途杀掉后临时文件不会复用**：`/tmp/pip-unpack-*` 残留多个半截 wheel，续传要自己算 offset 发 `Range` 请求。

## 六、笔记本功耗限制：查证结论（不要照抄网上教程）

- **`nvidia-smi -pl` 在笔记本上无效**。530+ 驱动已移除该能力，报错固定
  `Changing power management limit is not supported for GPU`
  （NVIDIA open-gpu-kernel-modules #483、Ubuntu Launchpad #816018）。网上写「笔记本用 -pl 解锁」的教程全部过时。
- **机械革命新版控制中心没有 GPU 功耗滑条**。老版 3.17.31.0 有 `ConfigurableTGP` + `Dynamic Boost`，
  新版已移除（52pojie thread-1962555 的说法与实机一致）。
- 现行正解是控制中心里开**「狂暴模式」**（先独显直连，再狂暴模式，**不要动 NVIDIA 控制面板**）。
- 第三方工具 `NvpwrControl`（绕过 VBIOS 提速 40 W 级）、`JiaoLongControl`（同方模具，靠 NVPCF 解 Dynamic Boost）
  技术上可用，但散热/适配器余量无保障，**判定为不值得**：已在 92–99 W 逼近 100 W TGP，
  剩余只有 Dynamic Boost 的 +15 W，按 `P ∝ f·V²` 粗估约 +10–13%（11.67 → ~13 TFLOPS），
  代价是 73 °C → 80 °C+ 与电源余量风险。
- 顺带观察：`power.limit` 在 `nvidia-smi` 里显示 `[N/A]`，笔记本上读不到/改不到，属预期行为，不是驱动坏了。

## 七、附带发现：onnxruntime 只有 CPU provider

`onnxruntime 1.31.1` 的 providers 只有 `AzureExecutionProvider` / `CPUExecutionProvider`，
说明 rapidocr 那条线**一直完全跑在 CPU 上**，不是这次换 torch 造成的（本来就没装 `onnxruntime-gpu`）。
是否装 `onnxruntime-gpu` 是独立的一笔账（8 GB VRAM 的显存预算另算），不要和 torch 换装混为一谈。

## 八、待办（当时未做）

- `autocast` 的正确写法与坑（FP16 是 FP32 的 3.9×，收益明显，但需要实测溢出/精度边界）。
- `torch.compile` 在 Windows 上的前置条件：需 Triton + MSVC/clang，不一定能开——开之前先验证，不要假设可用。
