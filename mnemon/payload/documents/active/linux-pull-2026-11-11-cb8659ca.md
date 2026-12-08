---
id: "cb8659ca-b001-4ab2-955b-afa3ee82a1f1"
title: "Linux 日记数据「全丢」三层根因 + 每小时 pull 与「日记不写时长」约定（2026-11-11）"
description: "2026-11-11 排查 11-10 日记缺失 Linux 学习痕迹：pull 只在 23:59 一次且当日 ssh 失败、aggregate 的 idle 回推把长空闲机器的短段压成 dur=0 后丢弃、失败无落盘不可见；修法 + 每小时 pull 接入 scheduler_tick + 拒绝双向同步的理由 + diarist 全文禁写时长的口径。"
status: "active"
created_at: "2026-11-10T19:34:05.518Z"
updated_at: "2026-11-10T19:34:05.518Z"
content_hash: "3157fb513ab0bc2fcc331ef7a8464827fd46d53f4923d08d4f711f89b0189cad"
source_paths:
  - ".dsh/storages/tools/journal/pull_remote.py"
  - ".dsh/storages/tools/journal/aggregate.py"
  - ".dsh/storages/tools/journal/sampler.pyw"
  - ".dsh/storages/tools/journal/diarist.py"
  - ".dsh/journal/.peer-status.json"
  - ".dsh/journal/activity/linux"
session_ids:
  - "a2ae19d9-f7c3-4d39-9315-ab7a90b7d41c"
memory_body_ids:
  []
---

# Linux 日记数据丢失的三层根因与同步口径（2026-11-11）

**性质**：事故复盘（含可复现判据）+ 运维/写作口径裁决。承接并补充 `7598afcb-1baa-4af8-a7b7-203d65e4ec9c`（Windows 唯一生成端 + run_daily 前置 pull_remote）与 `ce8b3416-9915-438a-9001-2c9e781ff9fc`（Linux 真前台采样）。

## 现象

11-10 的日记写成「linux 那边今天拉过来 11 份数据，但没有可归到课程上的内容」。实际对端 `activity/linux/2026-11-10.jsonl` 里有 4 条 `sw`：傍晚 Nautilus 打开「算法导论」目录、marktext 开 `backward-induction-逆向归纳法与最优性原理.md`。数据一直在，是链路上丢的。

## 三层原因（叠加，不是单点）

1. **拉取窗口太窄**：`pull_remote` 只在 23:59 生成日记时跑一次。当日 ssh 失败就没有第二次机会。
   - 诊断要点：icmp 不通 ≠ 机器不在线。实测 `PingSucceeded=False` 而 `TcpTestSucceeded=True`（22 端口通），ARP 邻居里对端 MAC 为 `Reachable`。**Linux 侧挡 ICMP，判活要用 TCP 端口而不是 ping。**
2. **真正的内容丢失点：`aggregate` 滥用 idle 回推**。11-08 加的规则是「idle 记录时刻 − `sec` = 真实离开时刻」，但 Linux 常整天无人操作，`GetIdletime` 常年 6000+ 秒：
   ```
   18:24:42 sw marktext | backward-induction-...
   18:25:00 idle sec=6411.5
   ```
   `18:25:00 − 6411.5s ≈ 16:38`，早于该段起点 18:24:42 → `max(start, ...)` 把 end 压回 start → `dur = 0` → 段被丢弃。4 条 `sw` 就这样消失。
3. **失败不可见**：pull 失败只写日志，不进素材，日记照常生成，读者无法分辨「没做」与「没采到」。

## 修法

- `aggregate.py`：回推过头时按记录时间收尾，且不覆盖已有 beat：
  ```python
  end_ts = e["ts"] - back
  if end_ts <= cur["start"]:
      end_ts = e["ts"]   # 这条 idle 和本段无关
  cur["end"] = max(cur.get("end") or 0, end_ts)
  ```
- `pull_remote.py`：每次把 `{ok, hosts, error, ts}` 落盘到 `journal/.peer-status.json`；`render_material` 增加 `## A0. 采样覆盖`，对端连不上时日记直接写明缺哪台。
- `sampler.pyw`：每小时 pull 接进 `scheduler_tick`（`hourly_pull`，间隔 3600s）。只要当天任意一个整点两台机器同时在线，那段时间就能补上，不再把全部希望押在 23:59 那一下。
- 补跑 11-09 / 11-10：修复后 11-09 `segs=14/vis=14`、11-10 `segs=3`，两篇重新生成并 push。

## 裁决：不做双向同步

Windows 的 sshd 在跑（`Running / Automatic`），技术上可让 Linux 反向拉，但**决定不做**：Linux 数据始终写在自己磁盘上，Windows 每小时拉一次足够；即使某天 Windows 整天没开机，下次开机拉到的仍是全量 `*.jsonl`。双向只多一倍出错面，不增加可靠性。

## 写作口径：日记不写时长

`diarist.py` 增加独立一节：**全文不出现分钟数、小时数、「Xmin」「跨 Nmin」「窗口 Mmin」。** 理由：大量学习发生在手机/平板的 DeepSeek 网页版，根本不进采样，写成「6.006 学了 63 分钟」会严重低估真实投入。需要表达轻重时用「推进了一整晚」「只碰了很短就放下了」「是今天的主线」「反复来回」。

## 验证状态

11-09、11-10 已补跑并 push；**明天那篇是第一个完整验证点**（每小时 pull + 无时长口径同时生效）。
