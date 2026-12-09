---
id: "d1b7b340-d711-4d57-bfcb-bb20f2b07f6e"
title: "goat-gateway A/B/C 修复落地与验证（2026-12-09）：attemptsPerKey=3、network 冷却 5s、watchdog 改看 LISTEN"
description: "2026-12-09 把 goat-gateway 单 key 退化问题的 A/B/C 三个修复选项全部实施到两台机器：attemptsPerKey 1→3、cooldownMs.network 20s→5s、watchdog 判据改为先看端口 LISTEN（LISTEN 但无响应按 streak 计数，6 轮才重启）。含隔离实例对照实测（3 次尝试 / 第 3 次才冷却 / for=5s）、watchdog 两分支各跑通一次的日志证据、两端 md5 一致性、热重载注意事项，以及三个未处理的事实坑。"
status: "active"
created_at: "2026-12-09T10:29:23.353Z"
updated_at: "2026-12-09T10:29:23.353Z"
content_hash: "4ef361ef58660bc30065da889d59d875e7dd247fa5c407763bed25a46e891637"
source_paths:
  []
session_ids:
  - "67445f4a-22c8-49b6-914f-c1763bc7d407"
memory_body_ids:
  []
---

# goat-gateway A/B/C 修复落地与验证（2026-12-09）

**性质**：实施交接 + 验证记录。前序诊断与选项见文档 `ce219231-d312-4854-a2c4-db527cf615b8`（「goat-gateway 降为单 key 后的可用性退化」），当时 A/B/C 均未实施；本文记录其落地值、实测证据与尚存问题。

## 一、改动（两台机器各一份，值完全一致）

| 项 | 文件 | 改前 → 改后 |
|---|---|---|
| A | `config.json` | `attemptsPerKey` **1 → 3** |
| B | `config.json` | `cooldownMs.network` **20000 → 5000**；`cooldownMs.server` **15000 → 8000** |
| C | `watchdog.ps1` | 判据从「只看 `/health`」改成「先看 8788 是否 LISTEN」 |

- A 的动机：单 key 后 `maxAttemptsPerRequest` 实际塌缩为 1，一次 ECONNRESET 就直接落进冷却期（`tried=` 为空的 503）；同一 key 现在重试 3 次、退避 `retryDelayMs × i` = 500 ms / 1000 ms，网络抖动大概率被吞掉。
- B 的动机：冷却期从 20 s 缩到 5 s，真挂也只黑 5 s。
- C 的动机：消除「端口在 LISTEN 但不回 HTTP（探测被 WFP/过滤阻断）」被误判为宕机导致的连环重启。端口在 LISTEN 但 `/health` 不通时，写 `PROBE-FAIL-BUT-LISTEN streak=N/6` 并跳过重启；连续 6 轮（计划任务 1 分钟一轮，≈6 分钟）仍不通才认定真卡死（event loop 死锁兜底）。端口不在 LISTEN ⇒ 仍立即重启，不受新判据削弱。

## 二、一致性与备份

```
config.json     Win 6f5161703f5a89890b160ce0c70279a7 = Linux 6f5161703f5a89890b160ce0c70279a7
watchdog.ps1    Win 1423da2a719fff6b3fe149204aa2f2da = Linux 1423da2a719fff6b3fe149204aa2f2da
```

路径：Windows `D:\80-系统\Toolbox\goat-gateway\`，Linux `/home/tianque/goat-gateway/`。备份 `config.json.bak-20261209-181800-pre-attempts3`（两端各一份）。

**热重载**：配置与 key 池可经 `POST /_gateway/reload`（或 `/reload`）热重读，不需要重启；**只有 `listen.port` 变更必须重启进程**（`reloadRuntimeConfig()` 会打 `WARN config reload: listen.port …`）。验证「没重启」的判据：reload 后 `/health` 的 `uptimeSec` 连续（当时 Win pid=21836、Linux pid=2386）。

## 三、A+B 的实测证据（隔离实例对照，零额度消耗）

同一请求打到上游指向黑洞（`127.0.0.1:1`，连接立即 ECONNREFUSED）的独立实例，只差 `attemptsPerKey`：

| 指标 | 基线 `attemptsPerKey=3` | 对照 `attemptsPerKey=1` |
|---|---|---|
| 同 key 实际尝试 | **3 次** | **1 次** |
| `COOLDOWN` 在第几次失败触发 | 第 3 次 | 第 1 次 |
| `COOLDOWN ... for=` | **5s** | 20s |
| 客户端结果 | 503 / 1.567 s | 503 / 0.031 s |

日志形态（基线逐行）：`NETWORK … ECONNREFUSED` → `RETRY-SAME-KEY … fail=1/3` → `RETRY id=1 attempt=2/3 … delay=500ms` → … → `COOLDOWN key=qq reason=network status=0 for=5s` → `EXHAUSTED id=1 tried=qq cooling=[qq]`。时间戳间隔 512 ms / 1019 ms，与 500 / 1000 ms 退避逐项吻合；总耗时 1.5666 s = 1500 ms 退避 + 三次本地 connect 开销。

## 四、C 的两分支验证

- **分支 1（LISTEN 但不回 HTTP）**：用只 `accept()` 不回复的假 listener 占 8799 → 日志 `PROBE-FAIL-BUT-LISTEN streak=1/6 … 跳过重启`、`streak=2/6 …`，exit 0，**未杀任何进程**。
- **分支 2（端口不在 LISTEN）**：无监听端口 8798 + 不存在的任务名 → `DOWN (port not listening) -> restarting` → `RESTART FAILED (still down after 40s)`，exit 1；`schtasks` 因假任务名报 `cannot find the file specified`，不触碰生产。
- **生产干跑**：真 watchdog 跑一次 exit 0，仅打 `quota cache refreshed`，生产 pid 未动。
- 改动做 AST 解析式语法检查（不执行）后落地，避免语法错误导致看门狗永久失效。

## 五、三个实验暴露、但当时未处理的事实

1. **`GATEWAY_STATE` 与 `GATEWAY_ALLOWLIST` 也是路径覆盖 env**（`gateway.mjs:24,26`）。只设 `GATEWAY_CONFIG` / `GATEWAY_KEYS` / `GATEWAY_LOG_DIR` 起测试实例，仍会读写生产 `state.json`（当时 192 KB / 2000 条 session）⇒ 起任何实验实例必须五个 env 全隔离。该事实另存为 hot memory 条目 `goat-gateway-isolated-instance-env`。
2. **`stats.switched` 名不副实**（`gateway.mjs:1773-1776`）：在 `i > 0` 时与 `retries` 同时 +1，即使 target 没换；它计的是「重试次数」。
3. **`QUOTA-SYNC failed` 是空尾误导日志**：`enabled:false` 时 `syncQuota()` 在 `gateway.mjs:345` 提前 return，`quotaState.ok` 初值 false、`error` 为空，于是打印 `QUOTA-SYNC failed `（后面无内容），实际零请求。

## 六、下次该看什么

- 真实抖动时 `logs/gateway-*.log` 应出现 `RETRY-SAME-KEY … fail=1/3`，且 `EXHAUSTED … tried=` 不再为空。
- 开机/抖动时 `logs/watchdog.log` 应出现 `PROBE-FAIL-BUT-LISTEN streak=N/6` 而不是连环 `RESTART FAILED`；若出现 `LISTEN-BUT-HUNG`（streak 达 6）说明抓到了另一种故障形态。

## 七、未决

- 8790（quota-http）绑 5 个地址、零鉴权，暴露面未动，待决策。
