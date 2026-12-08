---
id: "9e29dafc-0a97-46ef-9175-08c236089ff4"
title: "主力机 SSD 写入排查第四轮（2026-11-02）：覆盖写盲区方法论、msiexec/Defender 事务归因、io-trace 常驻采集器与三个口径陷阱"
description: "2026-11-02 对「4 天约 840 GB 写入、Percentage Used 19%→20%」的第四轮归因：建立「覆盖写不留尺寸/mtime 痕迹」这一结构性盲区判据；用 Application.evtx 的 MsiInstaller Id=1042 反查 session 定位到反复 msiexec 安装 PvZ 的另一会话；给出 msiexec /a 解包替代全量安装的修复；落地每 5 分钟 io-trace 采集器（含 $PID 撞名等 3 个 bug）并确认进程级 IO 计数器约 10× 高估。延续 11b67783 / 863dee8c / 63c87fcc。"
status: "active"
created_at: "2026-11-02T09:59:43.108Z"
updated_at: "2026-11-02T09:59:43.108Z"
content_hash: "4146e7fd2a2a544222420db205d5c22936b4350f0439a497c977abf977dd2250"
source_paths:
  - ".dsh-lab/tools/io-trace-tick.ps1"
  - ".dsh-lab/logs/io-trace.csv"
  - ".dsh/PLAN.d"
session_ids:
  - "e65f726a-3800-4924-a3b7-1a6dd2ee6fd9"
memory_body_ids:
  []
---

# 主力机 SSD 写入排查第四轮（2026-11-02）

用户诉求从「刚才这一小时谁在写」纠正为「**这几天（10-29 → 11-02）写了约 700 GB，SSD 会坏**」，因此本轮的重点不是抓单个进程，而是**解释为什么前几轮的扫描方法必然漏判**，并落地一个可持续归因的采集器。

延续 `11b67783-08f5-4675-be69-b383a4f60291`（10-10 第三轮）、`863dee8c-69fa-4da7-87ef-8555e7b60011`、`63c87fcc-77fb-49ae-814c-3b07b3b709ab`（10-05 两轮）。本轮推翻/限定了第三轮「单窗口 delta 是噪声」结论的适用边界：当背景是持续的覆盖写负载时，60 s 窗口的 SMART 增量是**真实且可复现**的。

## 1. 量化结果：写入真实，且不占空间

`smart-history.csv` 逐段增量：10-27 16:36 起累计约 **840 GB**，日均约 **160 GB**；分段峰值 10-30 13:43→10-31 12:09 为 171 GB/天、11-01 14:19→11-02 13:43 为 210 GB/天。`Percentage Used` 正是在此期间由 19% 跳到 20%。

关键判据（决定了搜索方向）：

```
C: size 300.0 GB  free 82.9 GB  used 217.2 GB
D: size 652.9 GB  free 236.9 GB  used 416.0 GB
C:\Users\27063 最大子目录：AppData 73.66 / Desktop 7.96 / .dsh 3.75 / .local 3.28 GB
```

**840 GB 写入若为新建文件，C 盘早已写满 ⇒ 绝大部分是覆盖写与元数据写。** 因此「按目录大小排序 / 按文件增长量扫描 / 找大文件」这一整类方法在本问题上是**结构性失明**，不是扫得不够细。

## 2. 结构性盲区的具体形态（本轮最重要的方法论）

`C:\Windows\System32\winevt\Logs\Application.evtx` 只有 20 MB、**大小长期不变却持续被覆盖写**，所以按 size/mtime 的全部扫描都漏掉它，日志轮转的元数据写也是隐形的。

同类隐形写入者：`C:\Windows\Installer`（缓存 msi 与差分文件）、注册表 hive、`StateRepository`、`%TEMP%` 解包、Defender RTP 缓存、MSI 详细日志。共同特征：**文件尺寸基本恒定，只有内容被重写**。

推论：排查此类问题必须走 **事件日志 → 进程 → 该进程的工作目录** 这条链，而不是文件系统遍历。

## 3. 归因链：从 evtx 到具体 dsh session

1. `winevt\Logs` 近 8 分钟被改的文件里 `Application.evtx` 反复刷新 → 查该日志近 20 分钟按 Provider 计数（16 条，其中 **6 条 `MsiInstaller`**）。
2. 样本事件：`MsiInstaller Id=1042 «Ending a Windows Installer transaction: C:\Users\27063\tmp\pvz_scan\t.msi. Client Process Id: 2372»`。6 条 ⇒ **至少 3 次完整 MSI 安装事务**。
3. `C:\Users\27063\tmp\` 此前**从未被任何一次遍历覆盖**（历次只扫了 `AppData`、`C:\Windows`、`C:\ProgramData`，漏掉 home 根部）。该目录下 `pvz_scan\` 504 files / 110 MB，全部是近两小时生成。
4. 在 `~/.dsh/sessions/*/session.v4.jsonl.zstd` 里 grep `pvz_scan`，命中 `session-cbf634d5-798e-47ce-8949-717da1ad8253`（87 处匹配），cwd `C:\Users\27063`，preset `danger-full-access`。
5. 实测该窗口 SMART 增量 281 units / 60 s → **2.29 MB/s ≈ 197 GB/天**，与 2.29 × 86400 = 197 GB/天 的日增量吻合。

**结论：不是 Edge、不是 dsh 引擎、不是 SSD 固件。** `~/.dsh` 两小时仅写 624 files / 48.2 MB = **0.0067 MB/s**，比 2.29 MB/s 低三个数量级 —— 社区插件 `dsh-better-chat-history`（合并投影缓存写放大）、`dsh-disk-doctor`、`dsh-disk-janitor` 与本次无关，属另一条战线。

## 4. 该会话的写放大来源与修复

写放大由两件事叠加：反复 `msiexec /i t.msi`（每次完整事务写 Installer 缓存 + 注册表 + StateRepository + `%TEMP%` 解包）、`MpCmdRun.exe -Scan -ScanType 3 -File <目录>`（大扫描面，刷 RTP 缓存与扫描日志），再叠加 `msi.log` 开 verbose 重定向。

| 现状 | 问题 | 改为 |
|---|---|---|
| `msiexec /i t.msi` | 完整安装事务，写缓存与注册表 | `msiexec /a t.msi /qb TARGETDIR=...`（管理员解包模式，不注册、不写缓存） |
| 每次从 30 MB RAR 重提 `t.msi` | 反复解包 | 解一次 + 记 sha256 + 复用 |
| `-ScanType 3 -File <目录>` | 扫描面大、刷 RTP 缓存 | 逐文件扫描，或直接 `Get-MpThreatDetection` 查历史 |
| verbose `msi.log` 常开 | 单次 193 KB，多次累积 | 仅失败时 ` /l*v` |

运营层面的约束：**一个会话无法停止另一个会话的 agent loop**，只能由用户在界面上停掉 `session-cbf634d5`。

## 5. io-trace 常驻采集器（已落地）

- 脚本 `C:\Users\27063\.dsh-lab\tools\io-trace-tick.ps1`（约 146 行）
- 计划任务 `dsh-IoTrace`：`schtasks /SC MINUTE /MO 5`，Interactive only，Medium IL，`Last Result 0`
- 输出 `C:\Users\27063\.dsh-lab\logs\io-trace.csv`，一天 288 行

字段：`ts, win_s, c_MB, d_MB, c_MBps, d_MBps, p1, p1_MBps, p1_ops, p2, p2_MBps, p3, p3_MBps, nand_TB`。`nand_TB` 每小时才读一次 `smartctl`（一次约 1 秒），中间行为空是设计如此。

用法：按 `c_MBps` 降序取 Top 30 时段；`c_MB` 按小时求和后与 `smart-history.csv` 日增量对账。若 `c_MB` 总量显著小于 NAND 增量，缺口来自内核侧 mmap / 元数据写入，需转 ETW（`wpr -start FileIO -filemode`）。

### 三个已踩的坑

1. **`$pid` 撞上 PowerShell 自动变量 `$PID`**：循环变量取名 `$pid` 导致进程归因循环体**从未执行**（表现为 p1/p2/p3 全空而非报错）。
2. **`nand` 计算被误放进 `if (Test-Path $csv)`**：首次运行 CSV 不存在，导致该列永久为空。
3. **进程级 IO 计数器约 10× 高估**：某行 `DeepSeek Harness` 记为 8.614 MB/s / 846 ops，而同窗口整卷只写 25.5 MB（0.837 MB/s）。`IO Write Bytes` 把管道与缓存回写都计入，不能当落盘量 —— 与 `863dee8c` 中「msedge renderer 的 Mojo IPC 逻辑写不落盘」同源。**口径分级：卷级 `Win32_PerfRawData_PerfDisk_LogicalDisk` 的 `PERF_COUNTER_BULK_COUNT` 累计量做差 = 可信落盘量；进程名只作「当时谁排第一」的线索，不作量级依据。**

## 6. 仍未坐实

10-30 至 11-01 的 268 GB 无法回溯归因：覆盖写不留痕迹、采样窗口只有当下、`~/.dsh` 四天仅 1.03 GB 可排除引擎。需要 io-trace 运行满 24 小时后的数据，才能把「哪天哪个小时在狂写」与日增量对齐。当前唯一持续贡献者仍是未停的 `session-cbf634d5`。
