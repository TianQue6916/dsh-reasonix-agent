---
id: "78513efe-31f3-45bd-9e1a-257012419386"
title: "天阙九泉 Kingston OM8TAP41024K1-A00 NVMe SMART 实测（2026-12-07）：可复用取数路径、历史趋势与误读纠正"
description: "win-jiuquan 原装 KINGSTON OM8TAP41024K1-A00 的完整 NVMe SMART 读数（PASSED / 22% / 27.5 TB / POH 606 / 0 介质错误）、smartctl.exe 免安装路径与 CrystalDiskInfo 历史 CSV 位置、10-06→12-07 写入趋势、以及「86 ℃ 是告警阈值而非历史峰值」等三处误读的纠正。关联 b2ab4dae / 2e5441ee / 7b240924。"
status: "active"
created_at: "2026-12-06T19:21:02.012Z"
updated_at: "2026-12-06T19:21:02.012Z"
content_hash: "b329a1095f5c4bd0d73ae9d4ad33e7c28f5b702c6be470fb25e3fe5d2d4a9fa8"
source_paths:
  - ".dsh-lab/tools/smartmontools/bin/smartctl.exe"
session_ids:
  - "fbfcb5bb-007d-4e15-9748-03bda4ffe70a"
memory_body_ids:
  []
---

# 天阙九泉 Kingston NVMe SMART 实测与取数路径

**性质**：实测调查 + 可复用取数流程 + 历史趋势基线。时间 2026-12-07 03:14。
**机器**：Windows 天阙九泉（`win-jiuquan`，主机名 TianQue，机械革命笔记本）。
**承接**：[X1C7 原装盘颗粒判定与寿命外推](b2ab4dae-ec26-4d09-a239-c5b824e7788b)、[弟弟机 SN730 免安装取 SMART 绕行流程](2e5441ee-ef83-4b18-ac46-c80cb61b7fec)、[Windows 免安装 smartmontools 部署](7b240924-34c9-481c-b563-b6eff03fef56)。

## 一、结论先说

1. **这块盘健康**：`SMART overall-health = PASSED`、`Critical Warning = 0x00`、`Available Spare 100%（阈值 5%）`、`Media and Data Integrity Errors = 0`、`Error Information Log: No Errors Logged`。这四项同时干净即无故障征兆。
2. **磨损 22%**（`Percentage Used`），累计写入 27.5 TB；按 2026-10 至今约 68 GB/天 的节奏，剩余寿命以年计。
3. **两块盘都从未跑过 SMART 自检**（`No Self-tests Logged`）——零错误只说明「没有上报错误」，不等于每个 NAND block 仍可写。
4. 之前把 `86` 当成「历史最高温」报给用户，是**误读阈值**，已纠正（见第四节）。

## 二、可复用的取数路径（本机已就绪，不要再自己写 IOCTL）

**smartctl 早就在**，不需要再装、也不需要再用 Get-StorageReliabilityCounter 拼协议：

```
C:\Users\27063\.dsh-lab\tools\smartmontools\bin\smartctl.exe   # smartctl 7.5 r5714, mingw32-w11-b26300
```

```powershell
# 枚举设备（本机结果：/dev/sda -d nvme）
& 'C:\Users\27063\.dsh-lab\tools\smartmontools\bin\smartctl.exe' --scan

# 完整读数（需提权；非管理员时物理盘句柄不可用）
& 'C:\Users\27063\.dsh-lab\tools\smartmontools\bin\smartctl.exe' -a /dev/sda
```

三处历史数据源，优先查这三个而不是重新采集：

| 源 | 路径 | 说明 |
|---|---|---|
| smartctl 实时 | `C:\Users\27063\.dsh-lab\tools\smartmontools\bin\smartctl.exe -a /dev/sda` | 权威、全字段、需提权 |
| CrystalDiskInfo 历史 | `D:\CrystalDiskInfo\_history\smart-history.csv` | 47–48 行，2026-10-06 → 2026-11-22，含 `delta_written_GB`、`GB_per_day`、`days_left_est` |
| CrystalDiskInfo 当前缓存 | `D:\CrystalDiskInfo\Smart\KINGSTON OM8TAP41024K1-A0050026B7383A93F82\Smart.ini` | 每次 CDI 启动刷新 |

`D:\20-工具\CrystalDiskInfo\` 下另有一份**同内容副本**（smart-history.csv + Smart.ini + snapshots），改一处不会同步另一处，引用时说明用的是哪份。

## 三、2026-12-07 03:14 实测值

**身份**：`KINGSTON OM8TAP41024K1-A00` / SN `50026B7383A93F82` / FW `P4ER3B31` / NVMe 2.0 / 1,024,209,543,168 B（1.02 TB，单 namespace，LBA 512）。

| 指标 | 值 |
|---|---|
| SMART overall | PASSED，Critical Warning 0x00 |
| Percentage Used | **22%** |
| Available Spare | 100%（阈值 5%） |
| Data Units Written | 53,803,169 → **27.5 TB** |
| Data Units Read | 69,987,621 → 35.8 TB |
| Host Write / Read Commands | 1,011,489,264 / 877,307,576 |
| Power On Hours | **606** |
| Power Cycles | 679 |
| Unsafe Shutdowns | **13** |
| Media and Data Integrity Errors | **0** |
| Error Information Log | 4/4 entries 空，No Errors Logged |
| 温度 | Sensor 1 = 40 ℃（控制器）、Sensor 2 = **70 ℃**（NAND）、Sensor 3 = 32 ℃ |
| Warning / Critical 阈 | 86 ℃ / 90 ℃；实际超温时长为 0 / 0 |
| Controller Busy Time | 7,380 min |
| 自检日志 | 空，No self-test in progress |

## 四、三处误读的纠正（写在这里避免重犯）

1. **`TemperatureMax: 86` 不是历史峰值**。86 ℃ 是 `Warning Comp. Temp. Threshold`，90 ℃ 是 Critical。同一取数里 `TemperatureMax` 字段读的就是这个阈值。判据是 `Warning Comp. Temperature Time = 0`：从未达到过。
2. **`Get-StorageReliabilityCounter` 的 protocol-specific 属性 PropertyId 必须是 19**（`StorageDeviceProtocolSpecificProperty`），写成 49 会得到 `ioctl err=1`（ERROR_INVALID_FUNCTION，即「功能不存在」而非权限问题）。用这个 API 拼 NVMe log 页得不偿失——smartctl 已经在盘上。
3. **`ReadErrorsTotal / Wear / PowerOnHours` 一类的空值**在本机 Get-StorageReliabilityCounter 下读不出来（同为 ioctl err=1），不代表盘不报这些数据。

CrystalDiskInfo 的 `Smart.ini` 里 `ReallocatedSectorsCount="22"`、`Life="78"`、`HostWrites="25654"`（GB）是**它对 NVMe 字段的映射/换算结果**，与 smartctl 的 `Percentage Used=22%`、`27.5 TB` 口径不同，不要混用。

## 五、趋势（CrystalDiskInfo 历史 + 今日补点）

```
2026-10-06   used 18%   22.790 TB   POH 422   unsafe 11
2026-10-23   used 19%   23.839 TB   POH 465   unsafe 13
2026-11-02   used 20%   25.117 TB
2026-11-15   used 21%   25.982 TB   POH 535
2026-11-22   used 21%   26.482 TB   POH 548   unsafe 13
2026-12-07   used 22%   27.500 TB   POH 606   unsafe 13   ← 本次实测
--------------------------------------------------------------
11-22 → 12-07（15 天）：+1% / +1.018 TB / +58 h  ≈ 68 GB/天，17.6 GB/小时
```

- 日常写入波动区间 **38 – 187 GB/天**，中位数约 70 GB。极值日（如 11-12 的 187.71 GB）可在 CSV 里逐日对照。
- `unsafe shutdowns` 自 10-23 起停在 13，近期无新增。
- 温度随负载 28 – 46 ℃ 波动，CSV 里 52 ℃ 那行对应 CPU 过热那天。

## 六、与 X1C7（linux-tianque）并列

| | X1C7 INTEL SSDPEKKF010T8L | 天阙九泉 KINGSTON OM8TAP41024K1 |
|---|---|---|
| Percentage Used | 17% | 22% |
| Data Units Written | 53.2 TB | 27.5 TB |
| Data Units Read | 14.3 TB | 35.8 TB |
| Power On Hours | 17,699 | 606 |
| Power Cycles | 841 | 679 |
| Unsafe Shutdowns | 32 | 13 |
| Media Errors | 0 | 0 |
| 温度 | 35 ℃ | 40 / 70 / 32 ℃ |

**反直觉点**：X1C7 通电时长是本机的 29 倍，写入量却只有 1.9 倍。折算写入强度：X1C7 ≈ 3.0 GB/通电小时，天阙九泉 ≈ 45 GB/通电小时，差约 15 倍。

成因目前只是**假设，未逐项核实**：Minecraft journeymap 日志曾以约 5 MB/s 持续写入（对应一个 10.91 GB 文件）、dsh 的 snap 扫描（小时级、约 114 万文件）、B 站索引（单次 3.1 GB）、WSL/conda 环境反复读写。若要落实，应先用历史 CSV 的 `GB_per_day` 与当日进程写入量对齐，再下结论。

注：本轮会话里把 X1C7 盘称作 "Intel 660p"、把 Kingston 称作 "QLC"，均非本次实测确认的结论；颗粒判定以 [b2ab4dae](b2ab4dae-ec26-4d09-a239-c5b824e7788b) 为准（64 层 3D TLC）。Kingston 这块的颗粒类型尚未查证。

## 七、剩余寿命的粗估与其边界

按 22% 已用、27.5 TB 折算，100% 约对应 125 TB 写入量，剩余约 78% ≈ 97 TB；以 68 GB/天计 ≈ 1400 天 ≈ 4 年。

**这个算法只能当量级参考**：NVMe 的 `Percentage Used` 由厂商固件按自身 TBW 折算，实际并非线性，且 QLC/TLC 的写放大随负载变化。可靠做法是**长期记录 `Percentage Used` 与 `Data Units Written`**（CDI 的 CSV 已经在做），看斜率变化，而不是外推单点。

## 八、未完成 / 待办

1. **两块盘都没有自检记录**。可跑（Linux 侧）：
   ```bash
   sudo smartctl -t long /dev/nvme0     # 长自检，数十分钟
   sudo smartctl -l selftest /dev/nvme0 # 事后看结果
   ```
   Windows 侧把设备换成 `/dev/sda`。自检会区分「没有上报错误」与「每个 block 仍可写」。
2. 是否把 `smartctl -a` 抽成单命令、只取 `Percentage Used / Available Spare / Media Errors / Temperature / Data Units Written` 五项，挂到 ioaudit tick 上按天写 CSV——**只是提议，用户尚未确认**，不要当成已定方案。
3. NAND Sensor 2 常态 70 ℃ 偏高（距 86 ℃ 告警线 16 ℃），值得在重写入场景下持续观察超温时长是否仍为 0。
