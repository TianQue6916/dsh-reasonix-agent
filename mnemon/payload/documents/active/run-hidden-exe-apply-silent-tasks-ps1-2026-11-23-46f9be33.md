---
id: "46f9be33-f132-4e0b-a885-d48acde27f03"
title: "run-hidden.exe 修复被 apply-silent-tasks.ps1 打回（2026-11-23 晚）：run-quiet.vbs 宿主替换、dshW_MB 时好时坏的时间线、看门狗假 WARN 根因"
description: "在同一台机器上，为什么 2026-11-23 凌晨修好的 USN 采集任务会被自动改回 run-hidden.exe（apply-silent-tasks.ps1 的 $RUN），用 run-quiet.vbs 替换宿主后的实测对照（48 vs 411 进程）与参数透传坑，dshW_MB 13 天状态切换点与 run-hidden.exe 出生时间的相关性，以及 A/B/C 三方案取舍。"
status: "active"
created_at: "2026-11-23T15:41:00.746Z"
updated_at: "2026-11-23T15:41:00.746Z"
content_hash: "6ef861ef62e25716322e8a2d35fd14f676f3597041c72d83709d2f41456cf3df"
source_paths:
  - ".dsh-lab/ioaudit/HANDOFF.md"
  - ".dsh/storages/tools/apply-silent-tasks.ps1"
  - ".dsh/storages/tools/run-quiet.vbs"
  - ".dsh/backup/tasks/apply-log.txt"
  - ".dsh-lab/tools/bili-io-tick.ps1"
  - ".dsh-lab/ioaudit/tick.ps1"
  - ".dsh-lab/ioaudit/logs/usn-health.log"
session_ids:
  - "7947d681-2253-40fa-ad99-deb44668bf38"
memory_body_ids:
  []
---

# 修复被打回：apply-silent-tasks.ps1 的覆写机制与 run-quiet.vbs 宿主替换

承接 `ae643054`（run-hidden.exe 48 vs 389 盲采集根因）与 `18786d4a`（USN 无 Length、pdW 差分校准法）。本文记录 **2026-11-23 晚 23:20–23:40** 的一轮：凌晨的修复在 20 小时后发现已被还原，定位到覆写者，改用另一种宿主并做对照验证，最后把选择权交回用户。

## 1. 症状：修复自动消失

凌晨（01:47）把 `dsh-bili-io` / `dsh-ioaudit-proc` 两个任务的 Action 从 `run-hidden.exe` 换成 `pwsh.exe` 直连后，到 23:20 复查发现两个任务又都变回：

```
exec: C:\Users\27063\.dsh\storages\tools\run-hidden.exe
args: "C:\Program Files\PowerShell\7\pwsh.exe" ... -File ...\tick.ps1
```

连带后果全部复现：`bili-io.csv` 的 `dshW_MB` 重新为 0，`proc-*.csv` 又只有 3 行/分钟。

而**定时链本身是好的**：22:30、23:00 都准时执行，`next=23:30`，聚合结果正常（`365175 records, 37132 files`）。即「调度没坏，只是采集器的视野坏了」——这两件事必须分开判断，否则会误诊为定时链又断了。

## 2. 覆写者：`apply-silent-tasks.ps1`

`C:\Users\27063\.dsh\storages\tools\apply-silent-tasks.ps1` 是一个把 console exe 任务统一改包装成 `run-hidden.exe` 宿主的通用脚本，`$map` 里管着 17 个任务（`dsh-bili-io`、`dsh-bili-backup`、`dsh-SmartSnapshot`、`DshHostWatchdog`、`git_push`、`GitHub-Mirror-*` 等）。

关键逻辑：

```powershell
$RUN = "C:\Users\27063\.dsh\storages\tools\run-hidden.exe"
if ($a.Execute -eq $RUN) { SKIP ... }     # 只跳过，不回滚
Set-ScheduledTask -TaskPath "\" -TaskName $n -Action $na
```

- 只要 `Execute ≠ run-hidden.exe`（包括被改成 `pwsh.exe` 直连、或 `wscript.exe`），脚本就会**无条件覆盖**成 `run-hidden.exe`。
- 它不做任何「原状恢复」，也不校验宿主是否损害子进程能力。
- 直接证据：`.dsh\backup\tasks\apply-log.txt` 第 2 行 `SKIP     dsh-bili-io  (已经是 run-hidden.exe 宿主)`；`apply-run.txt` 有 `PATCH    dsh-bili-io`。
- 触发时机：dsh 重装 / 恢复 / 另一个会话整理任务时有人跑了一次。**因此任何单点修复都是易失的。**

## 3. 换宿主：`run-quiet.vbs` 对照实验

`run-hidden.exe` 解决的是「不闪窗」，代价是受限上下文里只有 48 个可见进程（正常 389）。用同一诊断脚本，三种启动方式对照：

| 启动方式 | 进程总数 | node 进程 |
|---|---|---|
| `run-hidden.exe` | **48** | **0** |
| `wscript.exe run-quiet.vbs` | **411** | **6** |
| `start //b pwsh`（会闪窗） | 389 | 5 |

`run-quiet.vbs`（`~/.dsh/storages/tools/run-quiet.vbs`）核心只有一句 `sh.Run cmd, 0, False`，`windowStyle=0 (SW_HIDE)` 从 `CreateProcess` 起就隐藏，进程本身不会闪窗，也不限制可见性 —— 这是它与 `run-hidden.exe` 的本质差别。

两个任务的 Action 改为：

```
exec = C:\Windows\System32\wscript.exe
args = "...\run-quiet.vbs" "C:\Program Files\PowerShell\7\pwsh.exe" "-NoProfile -WindowStyle Hidden -File ...\tick.ps1"
```

**由任务自己执行**的验证（不是手动跑）：

```
bili-io.csv  23:31:14   dshW_MB=23296.1     ← next 从 23:26:12 → 23:31:11 自动触发
proc-*.csv   23:27–23:31  每分钟 24 / 32 / 37 行（此前 3 行）
```

## 4. 顺带解释的假告警

`usn-health.log` 从 03:16 起每 30 分钟一条 `WARN aggregate 不可查: 拒绝访问`，共 25 条 —— 不是任务坏了，而是**看门狗自己也跑在 `run-hidden.exe` 受限上下文里，看不见任务调度器**。宿主换掉后告警停止（最后一条停在 23:11）。教训：监控进程与被监控对象必须不在同一个降权上下文中，否则告警本身就是噪音。

## 5. `dshW_MB` 不是「恒 0」，是「时好时坏」

用户纠正「之前都好好的」之后，按天统计 13 天历史：11-11 42/167、11-12 0、11-13 1/114、11-14 0、11-15 0、11-16 120/175、11-17 57/178、11-18 0、11-19 38/136、11-20 50/168、11-21 0、11-22 0、11-23 19/190。**5 天有值，8 天全 0。**

状态切换点（分钟级）：

```
2026-11-11 11:56:14 -> 归零
2026-11-11 17:01:14 -> 有值
2026-11-11 18:45:10 -> 归零   ← 从此长期 0
2026-11-16 02:41:12 -> 有值   ← 重启后短暂正常
2026-11-16 13:36:13 -> 归零
2026-11-16 14:51 / 16:01 -> 有值
2026-11-17 13:56:33 -> 归零
2026-11-19 01:01 / 11-20 00:01 -> 有值（各持续十几小时）
2026-11-20 14:11:13 -> 归零
2026-11-21 / 11-22 全天 0
2026-11-23 01:51:14 -> 有值 / 03:16:13 -> 归零 / 23:25:56 -> 有值 / 23:26:13 -> 归零 / 23:31:14 -> 有值
```

`run-hidden.exe` 的文件时间是 **2026-11-11 18:38**，而 `dshW_MB` 在 **18:45:10** 归零 —— 出生 7 分钟后。之后每次「有值」都是重启后任务尚未被重新包装的窗口期；一旦 `apply-silent-tasks.ps1` 跑过就回到 0。

**方法论修正**：此前报告的「恒 0」是错的。间歇性错误（5/13 天正常）比持续错误更难发现，也解释了为什么长期没人管 —— 排查时必须先看「什么时候开始不对」的时间分布，而不是只看当前快照。

## 6. 已知遗留问题（未修）

1. **`run-quiet.vbs` 只读 `WScript.Arguments(1)`**，子进程命令行必须整体作为第二个参数传入。多参数逐传的任务（如 `dsh-IoTrace`：`"powershell.exe" "-NoProfile" "-ExecutionPolicy" "Bypass" ...`）实际只收到 `-NoProfile`，该任务多半长期是坏的。
2. **`dsh-SmartSnapshot` 现在 `result=1`（失败）**，12:11:37 那次；它同样被包成 `run-hidden.exe powershell.exe`，且 `powershell.exe` 还是 5.1（脚本 `D:/Toolbox/smart-snapshot/smart-snapshot.ps1` 存在）。
3. 残留任务 `dsh-ioaudit-usn` 已 Disabled，`result=3221225794 (0xC0000142)`。

## 7. 决策：A / B / C（用户当时未选，推荐 B）

| | 做法 | 后果 |
|---|---|---|
| A | 两个任务退回 `run-hidden.exe` | 回到「大部分时间 0、重启后短暂有值」；任务照跑，数据半瞎 |
| B | 保持 `run-quiet.vbs`，不动通用脚本 | 数据现在准；谁再跑一次 `apply-silent-tasks.ps1` 就退回 A，需再改一次 |
| C | 把 `apply-silent-tasks.ps1` 的 `$RUN` 也改成 `run-quiet.vbs` | 根治，但影响 17 个任务的静默行为与参数透传，验证成本不成比例 |

推荐 B 的判据：该脚本一年只跑几次（安装/恢复时），被打回的成本是「发现 `dshW_MB` 全 0 → 再改一次」；C 要一次性验证 17 个任务，收益/风险不对称。**结构性结论：单点修 `task Action` 是易失的，真正的持久层是那个通用包装脚本；改不改它是产品决策，不是技术决策。**

## 8. 复用判据

- 看到 `dshW_MB` 全 0 或 `proc-*.csv` 掉回 3 行/分钟：**先查两个任务 Action 是不是又回到 `run-hidden.exe`**，不要先怀疑定时链或配置。
- `usn-health.log` 出现 `WARN aggregate 不可查: 拒绝访问`：查看门狗自身的宿主，不是查 aggregate。
- 判定「任务是否正常」要分三层：调度（last/next/result）、可见性（进程数、行数）、数据（字段是否非 0）。三者可以彼此独立地坏。
