---
id: "ce0f1d42-2f22-4742-aa01-efe66eeb5a81"
title: "关机自启续查（2026-11-02）：Realtek WOL 开关为驱动默认摆设、ACPI 三重证据排除网卡、67% 基线、二分实验与监控脚本"
description: "接 f7c9342c / 8f426f8b / a28d8642 的续查：本轮完整列出 Realtek 2.5GbE 高级属性并改关 S5WakeOnLan 等四项，随后用 powercfg / MSPower_DeviceWakeEnable / MSPower_DeviceEnable 三条证据判定该网卡不参与 ACPI 唤醒；纠正「按 DisplayName 过滤」的漏检；给出 8 天 18 次关机/12 次自启（约 67%）基线、嫌疑排序反转、两轮二分实验协议与 boot-watch.ps1 监控脚本。含待验证的 PCIe PME# 例外与 BIOS/ErP 的最终取舍。"
status: "active"
created_at: "2026-11-02T06:01:38.132Z"
updated_at: "2026-11-02T06:01:38.132Z"
content_hash: "20e5863ee61f9c2d5eba9b1484d026a7c91ddc0f8acac9a15c62540a702dac40"
source_paths:
  - ".dsh/plans/250819eb-e632-405c-9a32-1dae70cc7d95.md"
  - "boot-watch.ps1"
session_ids:
  - "250819eb-e632-405c-9a32-1dae70cc7d95"
memory_body_ids:
  []
---

# 关机自启续查（2026-11-02 会话 250819eb）

> 前序：`f7c9342c-8f53-4d5f-a8b7-405828718eae`（60 天 26 次实证，初判 Realtek Wake-on-Pattern）、`8f426f8b-b86c-42e6-9985-473fa201d22b`（推翻 WoL 定论，转向 AC 边沿假触发）、`a28d8642-0791-43da-aa84-739b642b6dc4`（2026-11-01：硬件指纹、48% 概率画像、社区五层解法）。
> 本文只记录 2026-11-02 这一轮**新增**的证据与判断变化，不重复前序文档的结论论证。

## 一句话结论

`S5WakeOnLan=1` 在这台机器上**不是**自启原因，而是 Realtek 驱动的通用默认值（驱动不区分主板是否接了 PME#）；本轮把四个 WOL 相关键改成关闭后，ACPI 三处检查仍显示该网卡不在唤醒路径上。问题回到硬件层（EC / S5 供电 / AC 边沿），剩下的可行动作只有 **BIOS ErP** 与 **物理断电**，外加一个降低排查成本的二分实验。

## 本轮实际改了什么（Realtek Gaming 2.5GbE，PCI\VEN_10EC&DEV_8125）

改前完整高级属性中与关机唤醒相关的四项，均为开启态：

| RegistryKeyword | DisplayName | 改前 | 改后 |
|---|---|---|---|
| `S5WakeOnLan` | 关机 网络唤醒 | 1 | 0 |
| `*WakeOnMagicPacket` | 魔术封包唤醒 | 1 | 0 |
| `*WakeOnPattern` | 样式比对唤醒 | 1 | 0 |
| `WolShutdownLinkSpeed` | 网络唤醒和关机连接速度 | 0（10 Mbps 优先） | 先误改为 2（不降速），**已恢复为 0** |

注册表复核（UAC 提权写入后）：`S5WakeOnLan=0`、`*WakeOnMagicPacket=0`、`*WakeOnPattern=0`、`WolShutdownLinkSpeed=0`、`*ModernStandbyWoLMagicPacket=0`（本来就是 0）。

**判断**：这四项改动**留着无害**（不会让任何事变差），但不要指望它解决问题 —— 见下面的 ACPI 证据。中途把 `WolShutdownLinkSpeed` 改成「不降速」是错误的副作用（S5 下更费电），已回滚，说明写注册表前要先确认原值。

## 上一轮为什么漏检（可复用的教训）

上一轮列网卡高级属性时用 `DisplayName -match 'Wake|Shutdown|WOL|Link|Energy|Green'` 过滤，而该驱动的显示名**全部是中文**（「关机 网络唤醒」「魔术封包唤醒」「样式比对唤醒」「网络唤醒和关机连接速度」），一条都没匹配上，于是只捞到英文的 `*.ModernStandbyWoLMagicPacket`，误判为「这网卡没有 WOL 选项」。

- **正确做法：按 `RegistryKeyword`（英文、永久不本地化）过滤，不要按 `DisplayName`。**
- 同理，任何 `Get-NetAdapterAdvancedProperty` 的批量盘点都应输出 `RegistryKeyword` 列。

## ACPI 三重证据：网卡不在唤醒路径上

| 检查 | 结果 |
|---|---|
| `powercfg /devicequery wake_programmable` | 只有 `HID-compliant mouse (001)`，**无网卡** |
| `MSPower_DeviceWakeEnable`（读 ACPI `_PRW`） | 近乎为空：一条 `Enable=False`，InstanceName 空串 |
| `MSPower_DeviceEnable`（PCI 设备电源能力） | 只列 `VEN_8086` 系列，**无 `VEN_10EC&DEV_8125`** |

三条独立来源一致 → 主板 BIOS 未把 LAN Wake 接进 ACPI 唤醒逻辑，与用户所述「主板只支持来电自启」吻合。

**保留的余地**：Silicon 层 WOL 存在一条 ACPI 看不见的路径 —— 走 **PCIe PME#** 而非 ACPI GPE，此时 `powercfg` 与 `MSPower_DeviceWakeEnable` 都会失明。属少数派实现，不作为主假设。

**由此撤回**：上一轮「`S5WakeOnLan` 一直是开启的 → 这就是真因」的定论作废；`S5WakeOnLan=1` 只是驱动 DoS 默认值。

## 数据基线（实测，非估计）

脚本从 System 日志提取 `id=109（关机）→ id=20（boot，BootType=0x0 冷启动）` 间隔 ≤120 秒的配对，最近 **8 天**：

- 关机事件 18 条，自启配对 **12 次 ≈ 67%**（比 2026-11-01 文档里的 48% 更高）
- 间隔集中 **16–34 秒**，唯一异常值 100.4 秒
- 样例：10-27 16:29:42→16:30:00（17.4s）、10-30 02:19:02→02:19:25（22.9s）、11-01 02:00:45→02:01:07（21.6s）

日志文件：`~/.dsh/logs/boot-selfstart.jsonl`（追加写入）；脚本 `C:/Users/27063/boot-watch.ps1`，尚未注册计划任务、尚未迁入 `~/.dsh/storages/tools/`。

## 嫌疑排序（按 ACPI 证据反转）

| 排序 | 设备 | 理由 |
|---|---|---|
| 1 | 鼠标 2.4G 接收器 `VID_367B&PID_1919` | 它是 `wake_programmable` 中**唯一出现过**的设备；`wake_armed` 虽已清零，EC 仍可能采样 USB 热插拔/掉电边沿 |
| 2 | `以太网 2` = `Remote NDIS based Internet Sharing Device`（移动 WiFi 数据线，MAC 34-4B-50-00-00-00） | 纯 USB 设备，关机瞬间的 USB 复位边沿 |
| 3 | 网线（Realtek 2.5GbE） | ACPI 证据不支持，但电气耦合无法完全排除 |

## 两轮二分实验（用户当前只知道「拔三根就正常」，无法定位单根）

> 用户实验：WiFi + 网线 + 鼠标接收器**三根一起拔** → 从不自启。信息量只到「触发器在这三根里」。

- **第 1 轮**：只拔两根 USB（鼠标接收器 + 移动 WiFi 数据线），网线留着，正常关机 ×3
- **第 2 轮**：反过来，只拔网线，两根 USB 留着，关机 ×3

判据：基线自启率 67%，3 次全不自启的概率 `0.33³ ≈ 3.6%`，即约 96% 把握；若仍自启则排除该组。

## 旁支发现（与自启无关，避免日后重复排查）

- 无 ToDesk / 向日葵 / AnyDesk 进程或服务；仅残留 `ToDesk Virtual Audio`（`ROOT\MEDIA\0001`，`CM_PROB_FAILED_START`）。
- Intel XTU 7.10.0.65 有约 30 个 `[Degraded]` 组件（`SWD\DRIVERENUM\{D6711452-...}#XTUCOMPONENT` 系列），`Problem=CM_PROB_NONE`，与本问题无关，可忽略。
- 网卡清单里另有 Radmin VPN、Tailscale、Sangfor aTrust VNIC、TAP-Windows，均为虚拟网卡，不参与 S5 唤醒。

## 待确认 / 下一步

1. **BIOS 找一次 `ErP` / `EuP`**（Advanced → APM / Power Management）：有则设 `Enabled (S4+S5)`，问题终结；新界面 BIOS 社区反馈常被砍，找不到就死心。
2. 找不到 ErP 时，唯一可靠解是**物理断电**：保留「来电自启（AC Power Loss → Power On）」+ 智能插座（关机黑屏后约 10 秒断电），代价是 S5 下 USB 不再供电。
3. 软件层（`powercfg` / 设备管理器允许唤醒 / USB Root Hub 唤醒）已确认无效，不必再试。

## 关联文档

- `f7c9342c-8f53-4d5f-a8b7-405828718eae` — 60 天 26 次实证与完整因果链初版
- `8f426f8b-b86c-42e6-9985-473fa201d22b` — WoL 定论推翻、AC 边沿假触发、方案取舍
- `a28d8642-0791-43da-aa84-739b642b6dc4` — 2026-11-01 硬件指纹与社区五层解法

## 源文件

- `C:/Users/27063/.dsh/plans/250819eb-e632-405c-9a32-1dae70cc7d95.md`（本会话规划，骨架尚未填写）
- `C:/Users/27063/boot-watch.ps1`（监控脚本）
- `C:/Users/27063/.dsh/logs/boot-selfstart.jsonl`（配对记录输出）
