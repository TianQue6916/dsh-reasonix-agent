---
id: "b2ab4dae-ec26-4d09-a239-c5b824e7788b"
title: "NVMe 颗粒类型判定方法论 + X1C7 原装盘定论（INTEL SSDPEKKF010T8L = 64 层 3D TLC）：协议无字段、三源反查、寿命外推与 smartd 告警缺口"
description: "2026-12-03 对 linux-tianque 原装 NVMe 的颗粒/寿命复核：NVMe Identify 无 NAND 类型字段 ⇒ 靠 PCI ID + 型号规格 + 同主控评测三源反查判定 64 层 3D TLC（非 QLC）；含 Percentage Used 17% / 53.2 TB 写入的 WAF 交叉验算，以及 smartd 在跑但无 MTA 导致告警不送达的运维缺口。可复用于任何「这块盘是什么颗粒/还能用多久」的问答。关联 63c87fcc / fa433879。"
status: "active"
created_at: "2026-12-03T04:09:16.513Z"
updated_at: "2026-12-03T04:09:16.513Z"
content_hash: "f8458e300d29804b1c34f25975c575cfbccf522002a27433f55e91d43604359f"
source_paths:
  - ".dsh/AGENTS.md"
  - ".dsh/.agent-presets/anchored-standard/device-context.mjs"
session_ids:
  - "d9d125f9-97e3-4b18-ae4f-b471711e6d2c"
memory_body_ids:
  []
---

# NVMe 颗粒类型判定方法论 + X1C7 原装盘定论

**性质**：实测调查 + 可复用判定方法。时间 2026-12-03。执行位置：`ssh tianque`（Linux TianQue / ThinkPad X1C7，`linux-tianque`，Ubuntu 7.0.0-44-generic）。
**承接**：[双机 SSD 写入量对照（2026-10-05）智能基线](63c87fcc-77fb-49ae-814c-3b07b3b709ab)、[X1C7 整机老化基线体检（2026-10-30）](fa433879-8a55-4590-90cd-718635ffa2f0)。

> ⚠️ 型号勘误：`fa433879` 摘要中把这块盘写作「Intel 660p 1TB」。**实测型号是 `INTEL SSDPEKKF010T8L`（Pro 7600p 1TB 的 OEM 版），不是 660p**（660p 是 QLC 线，型号前缀 `SSDPEKNW...`）。本文的型号与颗粒结论以 sysfs / `nvme list` / `smartctl` 三处一致读数为准，优先于旧摘要。

## 一、结论

| 项 | 结论 |
|---|---|
| 型号 | `INTEL SSDPEKKF010T8L`，SN `PHHP937609F91P0D`，FW `L15P`，1.02 TB |
| 身份 | Intel SSD Pro 7600p 1TB 的 OEM 版，X1C7 出厂原装（`lspci` `[8086:f1a6]`） |
| 主控 | Silicon Motion **SM2262** |
| 颗粒 | **Intel/IMFT 64 层 3D TLC**，非 QLC |
| 健康 | SMART **PASSED**，**Percentage Used 17%**，Available Spare **100%**（阈值 12%） |
| 写入量 | 104,000,594 Data Units = **53.2 TB**；读 14.1 TB |
| 通电 | 17,696 h ≈ 2.02 年；Power Cycles 839；Unsafe Shutdowns 32 |
| 错误 | Media/Data Integrity Errors **0**；Error Log Entries **0** |
| 温度 | 45 °C（告警 75 / 临界 80；超标累计 0 / 0） |

## 二、为什么「查颗粒」不能从盘上直读（协议层事实）

NVMe Identify Controller **没有 NAND 类型 / 颗粒 ID / 层数 字段**。协议只暴露容量、LBA 格式、电源态、命令集这些；`nvme id-ctrl` 实测 `ver 0x10300`（NVMe 1.3），字段表里确实无 flash 相关项。所以任何「读一下盘就知道是 TLC 还是 QLC」的期待都是错的 —— 只能**型号反查 + 交叉验证**。同理，`nvme id-ns` 只给 `nsze/ncap/nuse` 和 LBA 格式（`lbaf 0: lbads:9` = 512B），与颗粒无关。

## 三、三源反查证据链（都指向 64 层 3D TLC）

1. **PCI ID**：`lspci` → `03:00.0 Non-Volatile memory controller [0108]: Intel Corporation SSD DC P4101/Pro 7600p/760p/E 6100p Series [8086:f1a6] (rev 03)`。`8086:f1a6` 是 Intel 的 SM2262 主控家族，760p/7600p 共用同一套硬件平台。
2. **型号规格**：零售规格页对 Pro 7600p 1TB 明确写 `TLC 3D NAND`（Scan）、`3D triple-level cell (TLC)`（ProShop）。
3. **同主控拆解评测**：760p 评测确认为 Intel/IMFT 自家 **64 层 3D TLC** + Silicon Motion 主控（Hardwareluxx、ASCII.jp 均直写「64層3D TLC NAND」）。

**关键判别**：Intel 的 QLC 只存在于 660p/665p 那条线（型号 `SSDPEKNW...`，不同 PCI ID），760 系列**没有 QLC 版本**。这条排除很重要 —— 若真是 QLC，1TB 的 TBW 只有 ~200 TB 量级，写入 53 TB 就相当于烧掉四分之一。

补充旁证：同型号盘在 linux-hardware.org 探测库里有同 SN 前缀样本，属联想标准出厂配置，非后换。

## 四、寿命外推与 WAF 交叉验算

- 写入强度：53.2 TB ÷ 2.02 年 ≈ **26 TB/年**。
- 按 `Percentage Used` 线性外推：总预算 ≈ 53.2 / 0.17 ≈ **313 TB**，剩余 83% ≈ 260 TB ⇒ 当前强度下 **9–10 年量级**。
- **交叉验算（推测，未独立验证）**：公开 TBW（760p/7600p 1TB ≈ 576 TBW，0.3 DWPD × 5 年）算只该是 **9.2%**，固件却报 **17%**，比值 ≈ **1.85**，正好落在典型写放大 WAF 1.5–2 区间。这说明 Intel 固件的 `Percentage Used` 计的是**计入写放大后的 NAND 层消耗**，不是主机写入量线性映射 —— 也是「按主机写入量自己算剩余寿命会偏乐观」的原因。CSAPP 第 6 章 flash 的 erase-block-before-write 讲的就是这个落差来源。

## 五、运维缺口：smartd 在跑，但告警送不到人

`journalctl` 证据（2026-11-29 17:18 开机）：

```
smartd[1930]: Device: /dev/nvme0, INTEL SSDPEKKF010T8L, S/N:PHHP937609F91P0D, FW:L15P
smartd[1930]: Device: /dev/nvme0, is SMART capable. Adding to "monitor" list.
smartd[1930]: Monitoring 0 ATA/SATA, 0 SCSI/SAS and 1 NVMe devices
```

状态文件：`/var/lib/smartmontools/smartd.INTEL_SSDPEKKF010T8L-PHHP937609F91P0D.nvme.state`。

**缺口**：smartd 确实在监控，但 Ubuntu 默认**没有 MTA**，检测到异常时只会写 journal、不会发邮件 ⇒ 等于无告警。要真正告警，需配 mail 或把告警级别抬到 syslog alert。

## 六、取数路径（权限与命令）

- `/dev/nvme0` 是 `crw------- root:root`，`/dev/nvme0n1` 是 `brw-rw---- root:disk`（用户 `tianque` 在 `disk` 组）⇒ **不带 root 读不了 controller 级 SMART**：`smartctl open device: /dev/nvme0 failed: Permission denied`。
- 但 **`nvme list` 无需 root 就能拿到型号/SN/FW**（走 sysfs），`/sys/class/nvme/nvme0/model` 同样可读 —— 这是低权限先探型号的路径。
- 完整读法需要 root：`ssh tianque "sudo smartctl -a /dev/nvme0"` 与 `ssh tianque "sudo nvme id-ctrl /dev/nvme0"`。
- 建议把该机 sudo 改成 NOPASSWD（`/etc/sudoers.d/010-tianque-nopasswd`，0440），既避免口令落在 `logs/tool-calls.jsonl` / shell history / 对端 `ps` 里，也省掉每次跨机提权交互。改完用 `ssh tianque "sudo -n true && echo OK"` 验收。
- `smartctl` / `nvme` 均已在 `/usr/sbin`（版本 smartctl 7.5 r5714），无需安装。

## 七、可复用要点

1. 问「什么颗粒」⇒ 先 `nvme list` / sysfs 定型号，再按型号 + PCI ID + 同主控评测三源反查；**不要**答「读不出来就没有」。正确答法是「协议不暴露该字段，只能反查」。
2. 判断 QLC vs TLC 的最快判据是**型号线**：`SSDPEKNW` / 660p/665p = QLC 线；760p/7600p = TLC。
3. 寿命判读优先信 `Percentage Used`（已含 WAF），主机写入量线性外推只能作下界。
4. 单点 `Percentage Used` 只能算斜率，需两次采样才有意义 —— 本盘 2026-10-05 为 52.5 TB 基线，2026-12-03 为 53.2 TB（见 `63c87fcc`）。
5. 监控装好 ≠ 告警可达；在没有 MTA 的机器上，smartd 只能算「记录」不算「通知」。
