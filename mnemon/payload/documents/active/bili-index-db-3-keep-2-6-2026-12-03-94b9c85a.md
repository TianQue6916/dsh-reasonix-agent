---
id: "94b9c85a-4584-447a-81a3-23ed2c4c4417"
title: "bili index.db 备份降频：每日→每 3 天、KEEP 2→6、产物新鲜度看门狗（2026-12-03）"
description: "在既有\"瘦身定案\"（doc a8042577）之上的第二步：写入量只由运行次数×单次写入决定，故把 dsh-bili-backup 触发器 DaysInterval 1→3，KEEP 2→6 拉长恢复点跨度，并在 ioaudit/tick.ps1 加 96h/24h 节流的备份新鲜度看门狗；含 StartBoundary 起算点坑、Set-ScheduledTask -Trigger 的保留性验证、代价表（93→31 GB/月，RPO 24→72h）与回滚。"
status: "active"
created_at: "2026-12-03T13:36:53.611Z"
updated_at: "2026-12-03T13:36:53.611Z"
content_hash: "0785a3c94375e293594d9581a4f3384cd7f8ddba70e36d3e123356f3eaa01e2e"
source_paths:
  - ".dsh-lab/tools/backup-bili-index.py"
  - ".dsh-lab/ioaudit/tick.ps1"
  - ".dsh-lab/ioaudit/HANDOFF.md"
  - ".dsh/storages/tools/run-quiet.vbs"
  - ".dsh-lab/logs/usn-health.log"
session_ids:
  - "424c5f19-a3c8-4c22-b589-e3530c6f3ad4"
memory_body_ids:
  []
---

# bili index.db 备份降频（2026-12-03）

承接 [a8042577](doc:a8042577-1586-4c33-995e-d179acd87152)（VACUUM 否决、KEEP 4→2 + zstd 省空间）与 [b9833dee](doc:b9833dee-0d64-4002-9441-e4f6948b8a06)（daily 在线备份任务本身）。本文是同一治理线的**第二步：砍写入量而不是砍空间**。

## 1. 为什么「降频」是唯一有效旋钮

写入量 = 运行次数 × 单次写入，**与 KEEP 无关、与是否压缩无关**。单次运行必然写 2.27 GB（SQLite `backup()` 落的未压缩 `.db`）+ 0.82 GB（`.zst`）≈ 3.1 GB；zstd 只省磁盘空间不改写入字节。因此「每天 → 每 3 天」是这套东西里唯一能真正减少写入的动作，`KEEP` 只能调恢复点窗口。

## 2. 落地三处改动

| # | 改什么 | 位置 |
|---|---|---|
| 1 | 触发器 `DaysInterval` 1→3，`StartBoundary` 钉到 `2026-12-04T04:00:00` | 计划任务 `dsh-bili-backup` |
| 2 | `KEEP = 2` → `KEEP = 6` | `~/.dsh-lab/tools/backup-bili-index.py:29` |
| 3 | 新增 bili 备份新鲜度看门狗（96h 阈值 / 24h 节流 / 独立 stamp 文件） | `~/.dsh-lab/ioaudit/tick.ps1`（§「--- bili 备份新鲜度看门狗 ---」，常量在文件头 `$BiliBackupMaxAgeHours=96`、`$BiliBackupWarnCooldownHours=24`） |

验证证据（本机 Windows 侧）：`NextRunTime = 2026/12/4 4:00`，之后序列 12-04 / 12-07 / 12-10；`backup-bili-index.py` 实跑 `START→OK`：824.5 MB / 36% / 47.7s，`kept 2`（目录仅 2 份，`files[6:]` 为空）；`tick.ps1` `PARSE OK`，真跑 +15 行 / 4.5s，阈值探针两例都 `APPENDED`（测试行按字节删除、sha256 复原）。`daysInterval=3` 生效但任务 Description 仍是旧文本（见 §5）。

## 3. 两个可复用的坑

- **`New-ScheduledTaskTrigger -Daily -At 4:00am -DaysInterval 3` 的 `StartBoundary` 落在「今天 04:00」**（已过去），起算点错会让 `NextRunTime` 直接跳到 12-06 而不是 12-04。必须显式覆盖 `$td.StartBoundary = '2026-12-04T04:00:00'` 再 `Set-ScheduledTask -Trigger`。
- **`Set-ScheduledTask -Trigger` 只换触发器**：`PT30M` 执行上限、`StartWhenAvailable`、`IgnoreNew`、`IdleSettings`、Action 全部原样保留——用 `Export-ScheduledTask` 逐段核对过，不需要重注册整份 XML，也不需要 UAC。

另一个定位（顺手）：`~/.dsh/storages/tools/run-quiet.vbs:9` 写作 `args = WScript.Arguments(1)`，**只取一个参数，第 2 个起全部静默丢弃**。`dsh-bili-backup` 恰好只有 2 个参数（exe + script）所以没事，但以后给它加任何参数都会被吞。修法是改成 `Join(WScript.Arguments, " ", 1)` 之类的收集，不过挂在它上面的任务有 8 个（`dsh-bili-io` / `dsh-iowatch-snap` / usn 系 / `dsh-bili-backup` / `dsh-IoTrace`），需单独一轮改 + 全量验。

## 4. 代价表与新健康判据

| 项 | 改前 | 改后 |
|---|---|---|
| 写入 / 月 | 93 GB | 31 GB（−67%） |
| 日均写入 | 3.1 GB | 1.03 GB |
| 年化 | ~1.13 TB | ~0.38 TB |
| RPO | 24 h | 72 h |
| 恢复点跨度 | 2 天（KEEP=2，比 RPO 还窄） | 18 天（KEEP=6） |
| 目录常驻 | 0.82 GB | ~4.9 GB（C 余量 62.4 GB） |

- 唯一真代价是 RPO 24h→72h：最坏丢 3 天的 bili 压缩上下文，不丢视频。恢复点跨度反而从 2 天扩到 18 天，原 `KEEP=2` 的窗口比 RPO 还窄，本身即隐患。
- **补丁理由**：降频把「任务静默不跑」的暴露时间从 1 天拉长到 3 天，此前 HANDOFF §21.3 那种 8 天空档会变成 12 天才发现，因此配新鲜度看门狗：每分钟 tick 检查最新 `index-*.db.zst` 是否超过 96h（一个 3 天周期 + 1 天缓冲），超了往 `logs/usn-health.log` 写一行，24h 节流（不用 USN 的 30 分钟——过期 9 天会写 432 行）。目录不存在或一个 `.zst` 都没有也算过期，避免「没有文件」变成静默。两个看门狗各用独立 stamp（`.usn-health.last` / `.bili-backup.last`），互不重置抑制窗口。
- `KEEP=6` 到 12-21 前后才真正封顶：当前目录 2 份，第 7 份出现前 `_prune` 不删东西，接下来两周目录会稳步长到 ~4.9 GB —— 预期，不是泄漏。

## 5. 回滚（三处独立）

1. 触发器：`Set-ScheduledTask` 换回 `DaysInterval=1`（`StartBoundary` 同样要显式钉）。
2. `KEEP` 改回 2（`backup-bili-index.py:29`）。
3. 删除 `tick.ps1` 中「bili 备份新鲜度看门狗」整段（含文件头两个常量），并把 `logs/.bili-backup.last` 一并删掉。

## 6. 刻意没做

- 任务 `Description` 仍是旧文本（「每日备份…保留最近 4 份」）：PS7 的 `Set-ScheduledTask` 无 `-Description` 参数，`Set-CimInstance` 打在 `MSFT_ScheduledTask` 上返回「不支持请求的操作」，改它需 admin 重注册整份 XML。为一个元数据字段提权不值得，以 `~/.dsh-lab/ioaudit/HANDOFF.md` §21.7 为准。
- **本次无双机改动**：Linux 侧没有这个任务（无 `~/.dsh-lab`、`crontab -l` 无 bili 备份、`systemctl --user list-timers` 无相关 timer；对端 `index.db` 仅 31 MB，属 dsh web 自己的库）。这是查证后的结论，不是漏同步。
- 未跑 `VACUUM`（前文已否）。

## 7. 后续入口

`run-quiet.vbs` 的收集式参数透传（§3 第二个坑）可一次解决 `dsh-IoTrace` 复活 + 「以后加参数静默失效」两个隐患，代价是必须同时验挂在其上的 8 个任务。完整叙述见 `~/.dsh-lab/ioaudit/HANDOFF.md` §21.7（新增七小节：为什么只有降频这一个旋钮 / 三处改动 / 代价表 / 社区坐标 / 回滚 / 新健康判据 / 没做与刻意不做）。
