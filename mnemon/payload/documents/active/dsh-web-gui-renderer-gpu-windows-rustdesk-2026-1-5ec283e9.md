---
id: "5ec283e9-1b7a-44d8-be51-c42e77a13dbc"
title: "DSH Web GUI 卡顿归因：renderer 主线程饱和而非 GPU 合成（Windows + RustDesk 投屏实测，2026-11）"
description: "2570 万像素级窗口下 DSH 流式输出卡顿的实测归因：renderer 单核 56%、gpu-process 37%、独显 0%，结论是 c×f 渲染预算超限而非流中断；含 GpuPreference 注册表改动、文字场景分辨率/帧率/码率不可互换的论证，以及 Linux 浏览器直连（ssh -L 4065）作为结构性解法。"
status: "active"
created_at: "2026-11-22T10:32:24.513Z"
updated_at: "2026-11-22T10:32:24.513Z"
content_hash: "2fd7869d27f06bd7c278bff7604cc735ba62bcea2118e077aa5268e8b05d5113"
source_paths:
  - ".dsh/plans/session-a2619716-6086-4cd5-b3d8-dee8ff576eae.md"
  - ".dsh/launch-web-tailnet.ps1"
session_ids:
  - "269dd6bb-7f9d-4ed0-8134-81a77a3afeee"
memory_body_ids:
  []
---

# DSH Web GUI 卡顿归因：renderer 主线程饱和 ≠ GPU 不足

会话在 111 tok/s 流式输出时「画面停住很久 → 一次性刷出」，用户直觉归因为网络/流中断或显卡不行。实测证明是**渲染吞吐不足**：流一直活着，只是每帧成本 × 帧率吃满了 renderer 主线程。

## 判据：区分「流中断」与「渲染跟不上」

| | 流中断 | 渲染跟不上 |
|---|---|---|
| 切会话后 | 内容变多，可恢复 | 内容一次性刷出，无明显新增 |
| 不切会话 | 永久停住 | 停顿后自己刷出 |
| 根因层 | 传输/开流（见 #7101 类竞态） | 前端每帧成本 `c × f` |

## 实测数据（同机 6s delta，非推测）

```
pid     type          单核占比   内存
17524   renderer       56%      816MB   ← React diff / markdown / 布局，唯一跑 JS 的线程
13288   gpu-process    37%      288MB   ← 合成 / 光栅化
 8904   main(host)     12%      682MB
 7608   main(UI)        3%      175MB
NVIDIA GeForce RTX 5070 Laptop GPU: utilization 0%, 65/8151 MiB
SESSIONNAME = Console（非 RDP，排除「RDP 禁 GPU」这条放大器）
RustDesk pid 22468 常驻，累计 18.4s CPU
```

关键两点：

1. renderer 是**持续** 56% 而非尖峰——说明每帧都在付费，且帧一直在来（流式 chunk 一 token 一事件）。
2. gpu-process 吃 37% 单核，而独显利用率 0%——合成没落到 RTX 上。窗口 2510×1622 ≈ 407 万像素，每帧还要经 RustDesk 采集编码一次。

## 归因模型

主线程占用 ≈ `c × f`；`c × f > 1000`（%·单核）时积压无界增长。

- `f` 由模型 token 速率决定，用户几乎不可控。
- `c` 随消息长度、折叠块数量、代码高亮、KaTeX 线性增长；该会话已 26 步 / 2.2M tok，因此**单会话自会越过临界线**，不需要第二个会话参与。
- 放大链三层同机争核：renderer 重排 → DWM 合成 407 万像素 → RustDesk 采屏编码。

## 已执行的改动（可回滚）

`HKCU\Software\Microsoft\DX\UserGpuPreferences` 写入 `DeepSeek Harness.exe = GpuPreference=2;`，等价于 Windows 图形设置里手选「高性能」。需重启 DSH 生效；回滚即删除该值。格式用机器上既有条目（`msedge.exe`、`mpv.exe` 同为 `GpuPreference=2;`）验证过。

预期：仅 `gpu-process` 从 ~37% 降到 ~10%，总量 ~93% → ~66%；**`renderer` 那 56% 不会变**，因为它花在 CPU 指令流上，与显卡之间没有通道。

## 分辨率 / 帧率 / 码率不可互换（文字场景）

- 视频场景可拿分辨率换帧率，因为像素承载连续信号；**文字笔画接近奈奎斯特频率**，缩小再放大会采样混叠，是断崖式变糊，中间没有可用区间。
- 「画质」实为码率，只能重分配已采样信号的比特，**救不回被采样丢掉的锐度**。
- 正确交换：**降帧率，绝不降分辨率**。文字界面本身只有 20fps 级变化速度，60fps 只是把同一帧编码 60 次。
- 本机拓扑下这笔交换根本不需要：Windows 192.168.1.16 ↔ Linux 192.168.1.17 同 LAN，Tailscale 直连（非中继），RustDesk `direct_failures = 0` 也是直连。投屏 ≈ 40–120 Mpx/s，浏览器直连只传事件 ≈ 10–50 KB/s，**差三个数量级**——瓶颈在前两层，不在带宽。

## 结构性解法（优先级最高）

让 Linux 侧浏览器直连 DSH Web，把「像素搬运 + 编码」整条链路删掉：

- Windows desktop app 只绑 `127.0.0.1:4065`，外部进不来；`3080` 那个 `dsh --profile web` 实例**当前没在跑**。
- 本机 OpenSSH Server 已运行（22，sshd Running），所以最小改动是 Linux 上 `ssh -L 4065:127.0.0.1:4065` 后打开 `http://127.0.0.1:4065`，不碰 asar、不重启会话。备选：`C:\Users\27063\.dsh\launch-web-tailnet.ps1` 起 `--host ... --port 3080`。
- 之后只剩 renderer 层的 `c`，且跑在 Linux 上，不再经 RustDesk 编码。

## 未做 / 待验证

- 重启后复测 `gpu-process` 是否真降、NVIDIA 利用率是否起来（本次未重启，因为会话正在输出）。
- 关掉无限动画（1.5s 状态点、三点加载）：让「画面每帧都在变」，合成/采屏/编码永不空闲；计划做成 CSS 注入插件，不改 asar。`web-index.css` 里统计到 7 处 `backdrop-filter`、1 处 `blur(`、多条 infinite animation——未确认是否全为 DSH 自身（client 插件只有官方 ui-chat/ui-settings/ui-theme，无美化插件）。
- `RustDesk2.toml` 中 `av1-test = 'Y'` 疑走软件编码，编码延迟为数倍；`RustDesk_hwcodec.toml` 已检测到 `h264_qsv`/`hevc_qsv` 与多路 NVENC，但会话里是否选中未验证。
- 不建议动 Electron 启动参数（如 `--disable-gpu`）：问题不是「该不该用 GPU」，而是合成没落到独显。

## 反模式提醒

把「任务多才卡」当作根因是错觉：多会话只是同时推高了 `f` 和 `c`。真正的抓手只有压低 `c`（缩短消息、缩小窗口、关闭动画、归档长会话）或砍掉下游层（浏览器直连）。
