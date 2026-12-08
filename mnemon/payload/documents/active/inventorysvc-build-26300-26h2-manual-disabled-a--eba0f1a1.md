---
id: "eba0f1a1-369d-46ac-91f8-9a0c4273726b"
title: "InventorySvc（清单和兼容性评估服务）在 build 26300 / 26H2 上的自启行为：Manual 无效、必须 Disabled，以及本轮 A/B 实验与进程侧写入量的 3.3× 放大坑（2026-11-16）"
description: "取证记录：InventorySvc 设为 demand(3) 仍开机 33 秒 Running，排除依赖/计划任务/事件日志后判定为有进程主动 StartService；社区多源指向 6 月后 build 的同类行为，Manual 不可靠、Disabled 才生效。附提权脚本、回滚命令、24H2 升级风险 0x8007001F、A/B 第二轮起点与 usn-daemon 布署，以及「进程侧 w_delta 不能加总」的量化反例。关联 18786d4a。"
status: "active"
created_at: "2026-11-16T09:23:52.443Z"
updated_at: "2026-11-16T09:23:52.443Z"
content_hash: "48d644943c0c559a2df7ef5dbd1e7726ac3f5a24a82fc41fd65191a69f50bcaf"
source_paths:
  - ".dsh-lab/tools/ab2-invsvc-disable.ps1"
  - ".dsh-lab/logs/inventorysvc-ab.log"
  - ".dsh-lab/ioaudit/daemon.log"
  - ".dsh-lab/ioaudit/usn.log"
session_ids:
  - "63e66f4c-6f27-4e81-91e8-5ed1a2663fd4"
memory_body_ids:
  []
---

# InventorySvc 自启行为取证（2026-11-16）

## 结论先行

在 **Windows 10 Home China 26H2 / build 26300.9974** 上，`InventorySvc`（显示名「清单和兼容性评估服务」，
`C:\Windows\system32\svchost.exe -k InvSvcGroup -p`，LocalSystem，依赖 RpcSs）：

- **`Start=3`（demand/Manual）挡不住它**。开机后 33 秒即 `Running`，尽管 SCM 不会按 Start 值自启。
- 判定：**有别的进程主动调 `StartService`**，调用者不在任何已开日志的地方。
- **改 `Start=4`（disabled）有效** —— 已实测 `START_TYPE : 4 DISABLED / STATE : 1 STOPPED`。
- 这是本机与「Compatibility Appraiser / Amcache 写入」这条线之间的**唯一开关**，做 A/B 必须先控制它。

## 证据链（2026-11-16 一次开机）

| 观测 | 结果 |
|---|---|
| 开机时间 | 13:35:12 |
| `InventorySvc` 进程创建 | 13:35:45（开机后 **33 秒**），PID 20552 |
| 注册表 `Start` / `DelayedAutoStart` | `3` / `0` |
| 服务组 `-k InvSvcGroup` 内其他服务 | **只有它一个** |
| `sc enumdepend`（谁依赖它） | 0 |
| System 日志含 "Inventory" | 今天 **0 条** |
| 服务 7036/7045 事件 13:35–13:40 | 只有驱动加载，无服务启停 |
| `MareBackup` / `SdbinstMergeDbTask` | last=1999-11-30 result=267011（从未跑过） |
| `Microsoft Compatibility Appraiser Exp` | last=2025-07-31 |
| `PcaPatchDbTask` | 今天 15:24:23 跑过，但**晚于** 13:35 |
| `StartupAppTask` | last=2026-11-01 |
| `TaskScheduler/Operational` 13:35–13:45 | 无记录（疑似该日志未开） |
| 4688 进程创建审计 | `AuditPol` 不可用/未开，拿不到调用者 |

**教训**：`Start=3` 不等于「不会启动」。要抓调用者只能上 ETW 或 Procmon 挂 `RegOpenKey` + 服务控制句柄；
关掉它用 `Start=4` 反而更容易留下失败痕迹（`StartService` 返回错误码）。

## 社区同款症状（多源交叉）

- 日本博主 coolvitto（2025-06-25，build 27842.1000 附近）：服务停不下来，显示「停止处理中」永不完成；
  **5 月左右的 build 里该服务是自动（延迟启动）但不会被启动，6 月之后的 build 变成这样**。
  该作者最终改 `disabled`，重启后 Registry Workshop 启动不再卡 10 秒。
- `TairikuOokami/Windows` 的 `Windows Tweaks.bat`：直接 `sc config InventorySvc start= disabled`。
- ChrisTitusTech/winutil 只设 Manual —— 其 issue 里有人反馈「设了 Manual 它还是跑」。
- linux.do 帖：「可禁用，基本无感」。

**共识**：这一代 build 上 Manual 不可靠，Disabled 才是有效的那个。

## 风险与回滚

已知唯一副作用：破坏 Compatibility Appraiser 那套后，**24H2 大版本升级**可能报
`0x8007001F-0x50016`（ittrip 案例）。本机已在 26H2（26300），下一次大版本升级很远。

- 回滚：`sc config InventorySvc start= demand`（等价于原状 `Start=3`）
- 注意：**只改服务启动类型**，没有动任何计划任务动作。那条报错路径（把任务改成 `sc.exe start InventorySvc`）未走。

## 执行脚本与日志

- 脚本：`C:\Users\27063\.dsh-lab\tools\ab2-invsvc-disable.ps1`
  （`sc config → sc stop → qc/query 复查 → 顺带拉起 usn-daemon`，合并成一次 UAC）
- 日志：`C:\Users\27063\.dsh-lab\logs\inventorysvc-ab.log`（`A/B ROUND 2` 段在 17:14:48）
- 踩坑：脚本写日志后 flush 有延迟，17:14:27 读日志会误判「没执行」，害用户白点一次 UAC。
  **提权脚本读结果要等 ≥30 s 或读 mtime 再判断。**
- 踩坑：屏幕上可能有 02:13 残留的 `consent.exe`，连点两次 UAC 才能命中真正那次。先数 `consent` 数量。

## A/B 第二轮布署（2026-11-16 17:14:53）

| 项 | 值 |
|---|---|
| `InventorySvc` | `Disabled` / `Stopped`（17:14:48 生效） |
| `usn-daemon` | PID 22104，`--hours 10`（约 03:15 自退），日志 `.dsh-lab/ioaudit/` 下 `daemon.log` / `usn.log` |
| 首个 USN tick | rc=0，81,879,797 字节 → 360,845 条 / 56,459 文件，窗口 13:35:17 → 17:15（干净的「改动前」快照） |
| A/B 起点 | `17:16:13`，`pdW = 34370.2 MB` |
| 改前最后 5 min | `17:11:13→17:16:13` = 963 MB / 5 min ≈ **11.6 GB/h** |
| 采样 | `bili-io.csv` 每 5 min 自动记；daemon 每 30 min 一 tick；两者已脱开 dsh 进程树 |

判读方法：`pdW` 8 小时均值 vs 11.6 GB/h；同时看 `Amcache.hve` 的 USN 计数是否归零。
**若 `Amcache.hve` 掉到 ~0 而 `pdW` 不降 → 这条线断了但不是大头，回去查那 13.6 GB 无人认领的内核写入。**

已知 bug（未修）：`usn-run.py` 打印的时间范围结束时间早于开始时间
（如 `13:35:17 -> 4:10:58`），疑似 `TimeStamp` 列解析吃掉了 `17:` 的前导位。不影响计数，只影响时间段判断。

## 进程侧写入量的 3.3× 放大坑（量化）

15:20–16:55 窗口：物理盘 `_PHYSICAL_TOTAL` 增量 **9,739 MB**，而 `firefox.exe` PID 27932 的
`w_delta` 累计 **31,808 MB** —— **3.3 倍**。原因：`WriteTransferCount` 把管道、缓存、内存映射全算进字节数。

同窗口其他进程（`DeepSeek Harness.exe` 多个 PID 各 2–6 GB）同样不可信。

**规则：只用 `_PHYSICAL_TOTAL` 那一行做总量；进程侧 `w_delta` 只能用于排名次，不能相加。**

开机段同样成立：13:36–15:20 物理 21,327 MB，进程侧只认领 7,657 MB（dsh 6,668 + firefox 966），
**剩下 13.6 GB 是内核 + NTFS 元数据 + 开机加载**，不存在「某进程偷偷写了 13 GB」。

## 相关

- `18786d4a-7039-47be-80df-71b15bf2722b` —— 磁盘写入字节数归因方法论（USN 无 Length、ETW 作废、
  pdW 差分校准法、AppCompat/Amcache 占窗口 2 的 88.5%）。本文件是它的「开关与测量口径」补充。
