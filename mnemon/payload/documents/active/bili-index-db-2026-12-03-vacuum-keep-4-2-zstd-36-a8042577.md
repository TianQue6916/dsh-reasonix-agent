---
id: "a8042577-1586-4c33-995e-d179acd87152"
title: "bili index.db 备份瘦身定案（2026-12-03）：否决 VACUUM、KEEP 4→2 + zstd 36%、snap-diff 增量基线 176 MB/h→3 KB/h"
description: "2026-12-03 在既有 index.db 每日在线备份之上的瘦身决策：用 freelist_count/page_count 量化否决 VACUUM INTO（收益 1 MB vs 临时空间 2.38 GB）、落地 KEEP 4→2 与 zstd 压缩（实测 36%）、揭示「省空间 ≠ 省写入」、snap-diff v1 每小时 176 MB → SQLite 增量基线 3 KB、以及 run-hidden.exe / run-quiet.vbs 两个任务宿主坑。承接 doc b9833dee / c45d4b84。"
status: "active"
created_at: "2026-12-03T13:27:15.261Z"
updated_at: "2026-12-03T13:27:15.261Z"
content_hash: "cd34425511a0640d7d7b11a780311956a13cb18f909cec103bbd28cb0f65919a"
source_paths:
  - ".dsh-lab/tools/backup-bili-index.py"
  - ".local/share/billion-context/sessions/index.db"
  - ".dsh-lab/ioaudit/snap-diff.py"
  - ".dsh-lab/ioaudit/HANDOFF.md"
  - ".dsh-lab/logs/bili-backup.log"
  - ".dsh-lab/backups/bili-index"
session_ids:
  - "e9e83194-cd0f-41b9-a602-ac2fde05ff03"
memory_body_ids:
  []
---

# bili index.db 备份瘦身定案（2026-12-03）

承接 [b9833dee](doc:b9833dee-0d64-4002-9441-e4f6948b8a06)（jsonWriter=off + `dsh-bili-backup` 每日在线备份）与 [c45d4b84](doc:c45d4b84-c226-4f7e-9e7b-9107354671c6)（写入放大定位）。本轮的起点是用户提问「备份占地方、python 在摧毁硬盘」，终点是三个可复现的数字结论。

## 1. 否决 `VACUUM INTO`（曾被用户倾向的方案 B）

判据不是社区意见，而是库自己的 frelist：

```
文件大小 2.38 GB   page_count 581,133   freelist_count 191
page_size 4,096    journal_mode wal     auto_vacuum 0
⇒ 空闲页 0.03%，可回收 ≈ 1 MB（0.04%）
```

每一页都是活的 ⇒ VACUUM 只是重排，无碎片可消。再叠社区证据：SQLite `vacuum.c` 要求约 2× 原库的临时空间；kandev ADR（2026-10-12）实测 9.41 GB 的 `VACUUM INTO` 耗时 818.4 s，结论原文 "Backup safety does not require rebuilding its tables"；论坛上有 100 GB 库备 150 GB 空间仍 disk full 的案例。而现状脚本第 48 行用的 `src.backup(out)`（SQLite 官方在线备份 API）是这个场景的最优解：原子、短期共享锁、不需要 2× 空间。

**可复用判据**：以后任何「压缩 / 重排 SQLite」的提议，先算 `freelist_count / page_count`；低于几个百分点就不值得讨论。

## 2. A + C 落地（用户选 AC）

- **A：`KEEP` 4 → 2**（历史从 4 天变 2 天，零风险）。
- **C：备份输出改 zstd**。`zstandard 0.25.0` 本机已有，不用装包；实测压缩率 **36%**（2,270.1 MB → 824.5 MB，7.8 s）：

```
OK index-20261203-2118.db.zst  src=2270.1 MB -> zst=824.5 MB (36%)  backup=11.6s zip=7.8s  tables=20
```

备份目录 7.6 GB → 1.7 GB（两份 zst），prune 后单份 825 MB。

**耗时异常的真相**：12-03 那次 600.8 s 不是库大，是**冷读**——文件系统缓存里没有那 2.27 GB；热跑只要 11.6 s。

## 3. 关键权衡：压缩省空间，不省写入

C 让每次备份多写 0.82 GB（压缩输出），单次磁盘写入从 2.27 GB 变到 2.27 + 0.82 = **3.1 GB（+36%）**，换来常驻省 6 GB。所以若要的是「减少 NAND 磨损」而非「腾出 C 盘」，C 是反效果，真正减写入的只有**降频**（每天 → 每 3 天）。降频未执行，仍待用户拍板——这是交接时唯一的待决项。

## 4. snap-diff v1 自己才是写入大户

`~/.dsh-lab/ioaudit/snap-diff.py` v1 虽名为「只存增量」，却每次跑完 `json.dump(cur, open(tmp,'w'))` 再 `os.replace` —— 118 万个文件的 `{路径: 大小}` 全量序列化，**每小时 176 MB，一天 4.2 GB**，比它想省的 bili 备份还多。

改为 SQLite 增量基线后：legacy `baseline.json`（176 MB、1,181,920 条）一次性导入 `baseline.db`（182 MB）并改名 `.imported`，此后每次只写变更行：

```
diff: 31 files grew, total 0.2 MB, top500 -> growth-20261203.jsonl
baseline: 31 changed + 0 gone  (~3 KB written, vs 176000 KB in v1)
```

**176 MB/h → 3 KB/h（同量级 5.8 万倍）**。判据：凡是「全量 set/default 序列化到单文件」的守护脚本，写入量随被监控文件数线性增长，迟早变成它要监控的那个问题。

## 5. 两个 Windows 任务宿主坑（环境级）

- `run-hidden.exe`：只写文件、**不枚举进程** ⇒ 采集脚本看到的进程数远少于真实用户态（实测 48 vs 411），体感上表现为「监控列恒 0」。
- `run-quiet.vbs`：多参数写法是坏的，只会传进去第一个参数（`-NoProfile`），后面真正的脚本路径被吞 ⇒ 任务 `LastTaskResult=0` 但脚本根本没跑。`dsh-IoTrace` 至今受此影响。

改宿主后需同步把 `ExecutionTimeLimit` 放宽（PT15M → PT30M）。

## 6. 未解决

`bili-backup.log` 有 8 天空档（11-25 → 12-03，中间 12-01/12-02 有 11 小时运行数据却无备份）。TaskScheduler 事件日志该任务记录为空，旧备份文件已被 KEEP 覆盖，**无法事后归因**；只能在脚本开头加 `START` 日志往后观察。备份不跑比备份占地方严重得多，这是交接时的第一优先观察项。

交接文档：`~/.dsh-lab/ioaudit/HANDOFF.md`（§21 为本次交接，§21.6 为下个会话入口的四条判据）。
