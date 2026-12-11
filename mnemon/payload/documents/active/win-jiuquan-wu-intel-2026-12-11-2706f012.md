---
id: "2706f012-20a2-4c06-b28e-37668cedaa39"
title: "本机（win-jiuquan）全机驱动体检结论：只该装 WU 两条 Intel 驱动 + 欠一次重启（2026-12-11）"
description: "2026-12-11 对 Windows 本机的驱动版本体检：实测 PnP/已装厂商工具/WU 未装队列/pnputil 包三方对齐，结论是仅 Wi-Fi 23.170.0.1→24.40.0.4 与 BT 24.10.0.4→24.80.0.2 该装（走 WU 通道），NVIDIA 621.14 与 Realtek 2.5GbE 明确不动；附 NVIDIA 32.0.16.x→6xx 版本映射纠正、ToDesk Virtual Audio CM_PROB_FAILED_START 与 WUDFRd 219 的归因、组策略关闭自动更新这一前提（NoAutoUpdate=1/AUOptions=1，解释了驱动停滞在 OEM 出厂版），以及 KB5143579 仍 RebootRequired。"
status: "active"
created_at: "2026-12-11T09:44:30.579Z"
updated_at: "2026-12-11T09:44:30.579Z"
content_hash: "f62efd927f38f9d70d834bc9a04e0ddede4c13ffa5473ee61054479c654bfc52"
source_paths:
  - ".dsh/plans/session-692a7631-df15-4595-9d29-28fc70028766.md"
  - "AppData/Local/Temp/pnputil-drivers.csv"
session_ids:
  - "18c3d405-7967-4681-bc69-500d34cbe983"
memory_body_ids:
  []
---

# 本机驱动体检（Windows 天阙九泉 / win-jiuquan，2026-12-11）

## 结论摘要

- **该装的只有 2 条，且都在 Windows Update 队列里**：Intel Wi-Fi 6 AX201 `23.170.0.1` → `24.40.0.4`；Intel Bluetooth `24.10.0.4` → `24.80.0.2`。走 WU 通道（有回滚点、WHQL 匹配包），不用 station-drivers 上的 PROSet `24.90.0.3`（多方一致但无官网直证）。
- **其余全部不动**，尤其 NVIDIA 与 Realtek 2.5GbE。
- **更高优先级**：`KB5143579`（2026-12 安全更新，2026-12-11 08:34 已装）`RebootRequired = True`，欠一次重启。

## 关键前提：自动更新被组策略关掉

```
HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU
  NoAutoUpdate = 1
  AUOptions    = 1
```

驱动长期停在 OEM 出厂版本**不是因为它最新**，而是 WU 从不主动检查。手动点一次「检查更新」会一次弹出全部积压项（实测 5 条 / 56 秒返回）。

## WU 未装队列（`Microsoft.Update.Session`，`IsInstalled=0 and IsHidden=0`）

| Title | Cat | 大小 | Reboot |
|---|---|---|---|
| Intel net Driver Update (24.40.0.4) | Drivers | 23.3 MB | False |
| Intel Corporation Bluetooth Driver Update (24.80.0.2) | Drivers | 2.3 MB | False |
| Dell Inc. - Monitor - 6/9/2018 - 1.0 | Drivers | 25 KB | False |
| 2026-11 Windows ML TRT-RTX (KB5136900) | Updates | 185.7 MB | False |
| 2026-12 安全更新 (KB5143579) 26300.10251 | Security | 92.8 GB 报告值 | **True** |

Dell 那条显示器 INF 对应 S2719DGF，装不装都行（非本机主屏必需）。

## 组件对照表

| 组件 | 本机实测 | 可拿到的最新 | 判断 |
|---|---|---|---|
| NVIDIA RTX 5070 Laptop | `32.0.16.2114` = 621.14（2026-10-27） | 621.47（2026-12-01）/ 621.35 hotfix | 不动 |
| Intel Wi-Fi 6 AX201 | `23.170.0.1`（2025-09-09） | WU 24.40.0.4；官网 PROSet 24.90.0.3 | **装 WU 那条** |
| Intel Bluetooth | `24.10.0.4`（2025-11-10） | WU 24.80.0.2 | **装 WU 那条** |
| Intel UHD 核显（14900HX） | `32.0.101.6733`（2025-04） | 32.0.101.7092（2026-09-25） | 不动 |
| Realtek 2.5GbE | `10.72.524.2024`（2024-05-24） | 未逐条比对 | 不动 |
| Intel 智音技术 / SST | `10.29.0.11516`（2024-10-14） | — | 不动 |
| Intel ME Interface | `2407.6.1.0`（2024-02） | — | 不动 |
| Uniwill ACPIDriver（OEM） | `10.48.11.331`（2025-10-28） | 跟随机械革命控制中心 | 不动 |
| BIOS | `N.1.21MRO16`（2025-07-24，AMI） | — | 不动 |
| pnputil 包 | 635 个非 Microsoft 包 / 47 个 provider，120 个 oemNN | — | 可选清理，不影响性能但拖慢枚举 |

## 「不动」的判据（不要简化成「旧就是别动」）

- **NVIDIA**：621.14 仅两个月新；621.47 有第三方报告的 1% low 回退与 UE5 黑屏（未在本机复现，属未检验第三方结论）。笔记本 MUX / 电源策略 / VBIOS 由 OEM 按特定驱动版本验证，跨两代跳版风险 > 收益。真要动只考虑 621.35 hotfix（基于 621.24，只多一条 `nvlog.nvlgstg` 写入修复）。
- **Realtek 2.5GbE**：这是双机直连链路（本机 `192.168.243.1` ↔ 对端 `192.168.243.2`，承载 `scp` 同步）。装坏会同时断直连与同步，回滚要进设备管理器，风险不对称。
- **Intel 核显**：本机 UHD 只负责解码 / Optimus 切换 / 多屏输出；Intel 通用 DCH 包会覆盖 OEM 定制包，收益（7092 修某个游戏水面纹理）远小于风险。

## 版本映射纠正（易错）

`32.0.15.x` = 5xx 分支；`32.0.16.x` 已是 **6xx**。算法：`("16" + "2114") % 100000 = 62114` → 621.14。三处独立来源交叉一致。

## Status≠OK 的三类项（都不是「驱动过期」）

- `ToDesk Virtual Audio` — MEDIA / **CM_PROB_FAILED_START**，`todeskaudio.inf`（HAINANYOUQU 12.48.42.476, 2022-11-24）。虚拟声卡起不来、与 NVIDIA Virtual Audio / Realtek 抢音频端点。修法 = 设备管理器禁用或重装 ToDesk，**不涉及更新**。
- `Intel(R) XTU Component Device` × 32 条 `Degraded` 但 `Problem = CM_PROB_NONE` —— Intel XTU 7.10.0.65 软件组件固有状态，非故障。
- 其余 30+ 条 `CM_PROB_PHANTOM` = 历史设备残留（FreeBuds Pro 2+、S2719DGF、内屏 NE160QDM、USB 大容量存储等），不代表硬件问题。
- 每次开机 5 条 `Driver\WUDFRd 加载失败`（`INTELAUDIO\...VEN_8086&DetectionVerification`，12/1–12/11 每天出现）—— Intel 智音「检测验证」组件的无害噪音，Intel 笔记本普遍存在。
- 30 天内 2 次意外关机（2026-10-18、2026-10-23，Event 41 / 6008），无 WHEA 记录。

## 复现命令

```powershell
# 全机驱动版本
Get-CimInstance Win32_PnPSignedDriver |
  Select DeviceClass,DeviceName,DriverVersion,DriverDate,DriverProviderName |
  Sort DeviceClass | Format-Table -AutoSize

# WU 未装队列（区分驱动 vs 系统更新）
$s = New-Object -ComObject Microsoft.Update.Session
$s.CreateUpdateSearcher().Search("IsInstalled=0 and IsHidden=0").Updates |
  Select Title,@{n='Driver';e={[bool]($_.Categories|?{$_.Name -match 'Driver'})}},RebootRequired

# 真正有问题的设备（排除幽灵）
Get-PnpDevice -PresentOnly | Where Status -ne 'OK' | Select Status,Class,FriendlyName,Problem
```

## 后续该学的工具而非某个版本号

`pnputil` 包生命周期（`/add-driver` / `/enum-drivers` / `/delete-driver` + `oemNN.inf` 命名）是回滚任何驱动事故的唯一可靠工具。全量包清单 CSV：`C:\Users\27063\AppData\Local\Temp\pnputil-drivers.csv`（127 包）。

## 相关文档

- NVIDIA App UpdateFramework 清理边界与 -505413605 归因：`d78fe909-8b5b-4cd7-b9f1-442a168ccb20`
- Windows CU InstallPending 导致 shell 组件版本不同步（同属更新类故障判读）：`c97a2a01-a6de-4ed5-951c-52cb0d00cd2b`
