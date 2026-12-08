---
id: "7598afcb-1baa-4af8-a7b7-203d65e4ec9c"
title: "journal 双机分工裁决（Windows 唯一生成端）+ raw/ 不可重跑 aggregate 的运维约束（2026-11-07）"
description: "2026-11-07 调查结论：日记流水线定为「Windows 生成、Linux 只采集」，新增 run_daily 前置 pull_remote 主动拉取以取代手动 sync_dsh.py；附 Linux 侧被误生成为空壳与 raw/2026-10-30.json 被 aggregate 覆盖两次事故的成因与恢复口径。含与 25fe96b1 的取舍反转说明。"
status: "active"
created_at: "2026-11-07T07:44:36.742Z"
updated_at: "2026-11-07T07:44:36.742Z"
content_hash: "b7d21793d63ecc334127ca463e4d153b9b072e45bdf8aee90263823325d9825e"
source_paths:
  - ".dsh/storages/tools/journal/run_daily.py"
  - ".dsh/storages/tools/journal/pull_remote.py"
  - ".dsh/storages/tools/journal/aggregate.py"
  - ".dsh/storages/tools/journal/sync_git.py"
  - ".dsh/storages/tools/journal/sampler_linux.py"
  - ".dsh/journal/activity/linux"
  - ".dsh/journal/raw"
session_ids:
  - "1ee66c6c-94fb-487c-959a-12271c1d9dfb"
memory_body_ids:
  []
---

# journal 双机分工裁决 + raw/ 覆盖约束（2026-11-07）

**性质**：架构裁决 + 事故复盘的运维约束。补充并部分反转 `25fe96b1-9f73-42af-8fe6-ced5f4139d20`（2026-11-02 Linux 侧采样落地）里对 Linux 参与生成的设想；基础组件清单仍见 `9a379d5a-e0a5-47b5-926f-f876f7a1b3e6`。

代码根：`C:\Users\27063\.dsh\storages\tools\journal\`（Windows 侧为权威副本）；数据根：`~/.dsh/journal/`。

## 一、裁决：Windows 是唯一生成端，Linux 只做采集

判据来自两边同一天的实际产出对比（2026-11-05）：

| 侧 | days/2026-11-05.md | active_min | user_prompts |
|---|---|---|---|
| Windows | 3854 B | 15 | 7 |
| Linux | 1632 B | 0 | 0 |

原因是 Linux 只有自己那点采样：`activity/linux/` 每天 1–7 KB，`wins` 数组基本为空（AT-SPI 拿不到真实前台窗口的后果，见 25fe96b1）。在 Linux 上跑 `run_daily.py` 只能产出空壳，且会与 Windows 的同名日文件互相覆盖。

**结论**：Linux 不建 timer、不跑 run_daily、不生成 days/days-public。Linux 侧那份 `run_daily.py`（7471 B，旧版 + `os.kill` 补丁）与 Windows 的（7993 B，含 `pull_remote`）已经分叉，但因为不执行所以暂时无害 —— 若要清理，方向是让 Linux 那份不再具备生成能力，而不是「对齐成同一份」。

## 二、pull_remote.py：用主动拉取取代手动 sync_dsh.py

`service`/`sync_dsh.py` 方案被放弃的两个理由（写在该文件 docstring 里）：

1. Linux 侧那份 `sync_dsh.py` 是旧版，仍把 `journal/days/*.md` 判为需要同步的文件 —— 这正是双份生成互相覆盖的来源。
2. 它需要人手动跑，从 2026-11-02 之后就再没跑过，五天里 Windows 一次没收到 Linux 的采样。

替代做法：`pull_remote.pull(days_back=3)` 在 `run_daily.py` 生成前执行一次 `scp`，从 Linux 取 `activity/<host>/*.jsonl` 到本地。设计上刻意保持**单向、无状态、幂等、失败不阻塞**（拿不到只写日志），比双向同步少一半出错面。

SSH/SCP 必须走 Windows 原生 OpenSSH（`C:\Windows\System32\OpenSSH\{ssh,scp}.exe`），可用 `JOURNAL_GIT_SSH` 覆盖；MSYS 的 ssh 在 Low IL 下创建 BaseNamedObjects 会被拒（0xC0000022）。同一约束也适用于 `sync_git.py`。

## 三、运维约束：`raw/` 是原始证据，禁止用 aggregate 重跑覆盖

`raw/YYYY-MM-DD.json` 存的是完整 prompt 原文与工具调用明细，**不是派生数据**。跑一次 `aggregate.py --date X` 会把它重写成摘要级 JSON：实测 `raw/2026-10-30.json` 从 606165 B 掉到 6178 B。

- 恢复口径：只能从另一台机器或备份 `scp` 回来，校验大小 + md5（当时恢复后 md5 `c4202eaa77564eff1493eb46e0884b88`）。
- 因此任何「重算历史某天」的操作都要先备份 `raw/`，或者先确认该日 raw 已不再需要。

## 四、其他落定事实

- `aggregate.load_activity()` 读**所有机器**的 activity 并合并：目录为 `activity/<host>/YYYY-MM-DD.jsonl`（2026-11-02 起），旧结构 `activity/YYYY-MM-DD.jsonl` 兼容为 host=`win`。`JOURNAL_HOST` 环境变量决定 sampler 写哪个 host 子目录（Linux sampler 缺省 `linux`）。
- `sync_git.py` 只推对外内容：`days-public/*.md`、`index.md`、`README.md`、`.gitignore`，目标仓库 `TianQue6916/diary`；`raw/` 与 `activity/` 不公开。
- `sync_dsh.py` 的同步黑名单含 `plans`、`journal`、`PLAN.d`（历史实测：一次同步 48 个冲突里 19 个来自 plans/、6 个来自 journal/、2 个来自 PLAN.d/），所以 journal 目录本来就不该靠它跨机同步。
- 两边 journal 目录已积累若干 `*.conflict.<host>.<hash>.bak`，属双机互相写的残留，不是有效数据。

## 五、待确认

Windows 侧 15:33–15:37 有一串 `timeout.exe 300 python run_daily.py --date 2026-11-06 --force` 循环执行（每轮都调 LLM），由另一个 dsh 会话的 `dsh-subprocess-local/runner.js` 发起。当时未确认该会话是用户自己开的还是别的 agent，也未确认循环是否会收敛 —— 若要继续排查，起点是 `run.log` 的轮次间隔与 `hook.log` 的 spawn 节流记录。
