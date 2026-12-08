---
id: "81bd1792-19ba-407c-a7f3-d7a2a8cd0d35"
title: "DSH 在 Windows 上 idle 烧 1.35 核的取证：句柄残留、ETW 死胡同与社区同类现象（2026-11-13）"
description: "2026-11-13 调查 dsh desktop 空闲时仍占约 1.35 核的根因：提权 handle64 取证（659 handles，File 366 其中 200+ 是 ai-skills 目录常驻句柄）、tid 15376 稳定 90% 单核、句柄数波动而非单调泄漏、billion-context claimStartingMarker 漏 fd；记录 wpr/tracerpt 抓栈两次失败（3s 出 1.96GB ETL），以及五个社区同类 issue 的机制对照，结论是不存在僵尸进程。"
status: "active"
created_at: "2026-11-12T17:18:10.216Z"
updated_at: "2026-11-12T17:18:10.216Z"
content_hash: "84e76026d7ed58aa0c1a331eaa7227743beb8f4e7eb79b01095a9f780dac8a99"
source_paths:
  - ".dsh/scratch/cpuprobe/handles.txt"
  - ".dsh/scratch/cpuprobe/baseline.ps1"
  - "profiles/desktop/node_modules/billion-context/dist/index.js"
session_ids:
  - "8d44941a-c933-44ea-bfe3-b5115cb30346"
memory_body_ids:
  []
---

# DSH Windows idle 高 CPU 取证（2026-11-13）

## 问题

dsh desktop 在「没有任何交互、长会话挂着」时仍稳定消耗约 1.35 个核，主进程单线程 tid 15376 从启动起就吃满一个核。用户最初的怀疑是「是不是有没用的东西在偷跑」。

**结论：没有僵尸后台，"偷跑"的就是 dsh 自己。**

## 本机取证数据

用提权 `handle64` 导出全量句柄（`handles.txt`，239 行可解析）：

```
Total handles: 659
  File            : 366
  EtwRegistration :  94
  Event           :  53
  Thread          :  33
  Semaphore       :  33
```

File 句柄里 200+ 指向 `C:\Users\27063\ai-skills\*`：

- `ai-skills` 根目录被重复打开 **18 次**，85 个子目录各 1–3 次
- 全部 `RWD`，**从不 close**（`.archive-shadowed-20260804` 一个目录就有 13 个句柄）
- 句柄总数 653 → 659 → 670 → 664 是**波动，不是单调增长** ⇒ 这批目录句柄是稳定残留，不是每会话 +1 的泄漏

线程侧：tid 15376 在 00:52 → 01:11 区间 **+1028 s / 1140 s = 90.2% 单核**，全程 Running 状态，纹丝不动。

## 顺带定位到的真 bug：billion-context 漏 fd

`billion-context` 的 `claimStartingMarker()` 中 `fs.openSync(filePath, "wx", 420)` 成功后把 `descriptor = void 0`，**从不 `closeSync`**。句柄表里那条 `C:\$Extend\$Deleted\00160000000B0BDE58FE0025proxy-starting` 就是它漏的。

- 只漏一次（启动标记），**不是 CPU 元凶**
- 但可以顺手修（`dist/index.js`）

## 走死的一条路：ETW 抓栈

想用 `wpr` 直接抓 CPU 调用栈，两次都失败：

| 尝试 | 时长 | ETL 体积 | 结果 |
|---|---|---|---|
| `wpr -start CPU` | 20 s | 1.07 GB | 无法解析 |
| `wpr -start FileIO` | 3 s | 1.96 GB | 无法解析 |

`tracerpt` 导出 1.96 GB 的 ETL 只吐出 425 行（基本全是 header）。**这条路确认走不通**，两坨 ETL 已删除（合计释放 ~3 GB）。顺带得到一个信号：这台机器 3 秒能产生 2 GB 文件系统事件，文件事件密度极高。

要继续精确到代码行只剩两条：**PerfView**（需下载第三方）或 **给 Electron 加 `--inspect`**（需重启 dsh）。

## 社区同类现象对照

这类问题不是本机配置错误，是 Electron agent harness 在 Windows 上的通病：

| Issue | 机制 | 与本例对应 |
|---|---|---|
| nodejs/node#51968 | Windows named pipe 上大量 `FSCTL_PIPE_PEEK` ⇒ 高 CPU | 机制同类：28,369 ops/s、37 B/次的高频小 syscall |
| electron/electron#14319 | idle Electron 周期性把一个核打满（File transport） | tid 15376 从启动就 ~88% |
| anomalyco/opencode#61653 | 同类 agent desktop，Windows 长会话零交互烧 1.5 核 + 2.7 GB | 几乎逐字对上 1.35 核 |
| NousResearch/hermes-agent#127647 | 专门 tracker：「Desktop idle resource burn — renderer CPU/GPU, backend serve CPU」 | renderer / backend 两个来源的分法一致 |
| paulmillr/chokidar#1162 | polling 模式监视 10 万文件 ⇒ 常驻 50% CPU | 237 个 ai-skills 目录句柄全 RWD 不关 |

## 可行动结论

1. **不看时最小化窗口**省约 0.45 核（renderer 侧），已验证
2. 剩下的约 1.2 核属上游问题，等 dsh / Electron 修
3. `ai-skills` 的 237 个目录句柄可以用 handle64 之外的方式回收，但收益主要是句柄表整洁，不是 CPU
4. 原始数据与脚本留在 `.dsh/scratch/cpuprobe/`（`baseline.ps1` / `cmdline.ps1` / `dshcmd.ps1` / `elev*.ps1` / `handles.txt`）

## 未做的事

- 没有写 issue（用户当时给了 A/B/C 三个选项，未选）
- 没有做缓解 patch（在主线程 >80% 持续 60s 时打日志），判断为治标不治本
- PID 26964 的僵尸 bash（存活 7 小时）未清理，待用户确认
