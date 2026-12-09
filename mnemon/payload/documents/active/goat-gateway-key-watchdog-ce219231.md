---
id: "ce219231-d312-4854-a2c4-db527cf615b8"
title: "goat-gateway 降为单 key 后的可用性退化：冷却自伤、重试预算塌缩与 watchdog 连环重启"
description: "2026-12-09 排查：GOAT 账号 163 停用后网关只剩 qq 一个 key，「多 key failover」前提消失，冷却机制变成自伤（24h 18 次最终失败中 14 次是冷期零尝试 503），且 maxAttempts 随 key 数从 4 静默塌缩为 1。含逐行代码依据、开机后约 16 分钟不可用的 watchdog 连环重启证据、8790 零鉴权暴露面，以及 A/B/C 修复选项（截至当时未实施）。"
status: "active"
created_at: "2026-12-09T10:08:26.375Z"
updated_at: "2026-12-09T10:08:26.375Z"
content_hash: "fcd3593823414f0cd31879792ac398d778dabf5e42adf7bf1cb91ee60711ca48"
source_paths:
  - ".dsh/gateway.mjs"
  - ".dsh/plans/session-78d19e90-803d-4627-98c5-e5f9ea27457d.md"
  - ".dsh/storages/tools/patch-gateway-hb.py"
session_ids:
  - "7cc70e87-8cdc-41f8-b984-8c6134bb1c98"
memory_body_ids:
  []
---

# goat-gateway 降为单 key 后的可用性退化

**性质**：带运行时证据的故障调查 + 修复方案交接（方案已给，用户当时未选，**未实施**）。
**日期**：2026-12-09。
**关联**：`d719aa02-0f0c-44f0-9480-4930f70bc058`（多 upstream 平级入池设计）、`fb4a6e22-1db0-406a-bd62-9d693e968f7a`（400 额度不进冷却）、`dc9e395c-e5f8-4fce-9f80-e8ac6435a930`（402 误报三角诊断）。三篇都假设「多个 key 可互换」；本文记录该前提消失后的后果。

## 0. 前提变更（用户明确陈述）

用户 2026-12-09 说明：GOAT 账号 `163` 不再续费，**只剩 `qq` 一个 key**（`163` 早于 2026-10-06 因配额耗尽被 disable）。因此网关实际已是「单账号网关」，而代码仍按「两个账号可互换」设计。

可用性基线（变更后实测，两端均 200）：Windows `deepseek-v4.1-flash` 9.51 s、Linux 同请求 3.65 s、`deepseek-v4-pro` 2.16 s、`/v1/messages` 2.21 s、流式 ttfb 6.12 s（reasoning 静默 6 s 才出首字）。24 h 真实上游失败仅 4 次（2 次 first-chunk timeout、2 次 ECONNRESET），0 次 429/5xx/DNS。

## 1. 代码漂移已排除（重要前置结论）

两端 `gateway.mjs` **逐字节相同**：md5 `0fd6b5b7…`，88054 B / 1936 行；`config.json`、`keys.json` canonical 化后语义零差异（仅 CRLF/LF）。⇒ 两台行为差异不可能来自代码或配置漂移，排查只需看运行时。

## 2. 缺陷一：单 key 下冷却机制变成自伤（高）

`applyCooldown` 的语义本是「这个 key 暂时别用，换另一个」。只剩一个 key 时换不了，冷却只剩副作用：

```
gateway.mjs:1769  const target = selectKey(candidates, meta.fp, meta.prefixFp);
gateway.mjs:1770  if (!target) break;   // 全冷却 ⇒ 跳出循环 ⇒ EXHAUSTED ⇒ 503
```

一次 network 抖动 ⇒ `qq` 冷却 20 s ⇒ 该窗口内**所有请求零尝试**直接 503：

```
COOLDOWN key=qq reason=network for=20s :: first-chunk timeout
EXHAUSTED id=80 tried=qq  cooling=[qq]      ← 真试过的 4 条
EXHAUSTED id=81 tried=     cooling=[qq]     ← 零 attempt，14 条
```

量化：24 h 18 次最终失败中 **14 次**属于冷却期搭车，真实上游失败仅 4 次。故 `failures=4280 / requests=126736 = 3.4%` **不代表上游健康度**，被单 key 冷却放大约 4.5 倍。

## 3. 缺陷二：重试预算随 key 数静默塌缩（高，隐蔽）

```
gateway.mjs:1759  const attemptsPerKey = Math.max(1, Number(CFG.attemptsPerKey) || 1);   // = 1
gateway.mjs:1760  const maxAttempts = Math.max(1, Math.min(
gateway.mjs:1761    Number(CFG.maxAttemptsPerRequest) || 1,   // = 4
gateway.mjs:1762    all.length * attemptsPerKey,              // 单 key: 1 × 1 = 1
gateway.mjs:1763  ));
```

`all.length`（enabled 且 model/path 支持的 key）从 2 变 1 ⇒ `maxAttempts` 从 4 变 1，**配置文件一个字没改**。这是「可用性到手时是 4、现在是 1」的隐性退化。

冷却分级（`cooldownReason`，gateway.mjs:515-530）：`unauthorized` 1800 s、`quota` 600 s、`rateLimit` 60 s、`server` 15 s、`network` 20 s、`authModel` 30 s；Cloudflare 1010 与 `MODEL_NOT_IN_PLAN` 被特殊处理为不冷却整 key（否则单 key/双 key 都会全网关停摆）。

## 4. 缺陷三：开机后约 16 分钟不可用（高，当天刚发生）

`LastBoot 16:52:24` → `RECOVERED 17:08:01`；gateway 被连杀 7 次、8 个 PID（`8984→9780→16244→28192→27660→27696→5860→21836`），watchdog 连续 5 轮 `RESTART FAILED (still down after 40s)`。

根因未定死。已证伪「watchdog 走 IE 代理」：`ProxyOverride` 含 `127.*.*.*`，`IsBypassed=true`。强嫌疑：dev-sidecar 的 WFP 过滤层在启动半初始化期干扰回环探测——`watchdog.ps1` 注释自承「dev-sidecar 的 WFP 破坏了 PID 反查」，且 dev-sidecar 创建时间 `17:07:58` 与 `RECOVERED 17:08:01` 相差 3 秒。放大动作是 watchdog 的判据：只看 `/health`，超时即杀，杀掉正在正常工作的进程。

## 5. 缺陷四：8790 暴露面过大（中高）

`quota-http.mjs` 绑 5 个地址：`127.0.0.1`、`192.168.243.1`、`192.168.0.101`、`100.84.67.49`（Tailscale）、`26.248.141.36`（Radmin VPN），而 `/quota` **零鉴权**：实测 `curl 192.168.0.101:8790/quota` → 200，返回全量额度与 plan。对照 8788 只绑回环（LAN 实测 `000`），是安全的。

## 6. 修复选项（当时给出的三选，均未执行）

- **A｜`attemptsPerKey: 1 → 3`**（纯配置，收益最大风险最低）。改后 `maxAttempts = min(4, 1×3) = 3`；循环里 `candidates` 过滤条件 `failures.get(k.name) < attemptsPerKey`（gateway.mjs:1768）使同一 key 被选 3 次；网络类错误走 `limit = attemptsPerKey`（gateway.mjs:1849），前两次失败不冷却，仅第三次 `applyCooldown`；401/402/403/429 仍 `immediateCooldown ⇒ limit=1`（gateway.mjs:1847），不会误伤。代价：真挂时客户端多等约 1.5 s（retryDelayMs 250 × i）。
- **B｜`cooldownMs.network: 20000 → 5000`（可连 `server: 15000 → 8000`）**。最坏全黑窗口 20 s → 5 s。
- **C｜`watchdog.ps1` 判据修复**：先查 8788 是否 `LISTEN`；LISTEN 但 `/health` 超时 ⇒ 只记日志不杀。直接消掉「连环杀活进程」这一放大动作。需 ps1 双机各一份，只能下次开机验证。
- AB 只碰 `config.json`，`/_gateway/reload` 即生效（`reloadRuntimeConfig`，gateway.mjs:233），无需重启。

## 7. 被证伪的「看起来像问题」

- `/health` 的 `startedAt=2026-09-23` 与 `uptimeSec≈1900` 并存不矛盾：前者取 `state.stats.since`（持久化统计窗口起点），后者是 `process.uptime()`。无热重载、无自重启。
- `retries == switched == 196` 是 gateway.mjs:1774-1775 同点双自增的必然相等，不是「切过 196 次 key」。
- Linux `ENOTFOUND api.commandcode.ai` 是 12-08 单次瞬断（全库 2 次，间隔 899.995 s），当前 DNS 正常。

## 8. 单 key 后变成空转的机制（知道即可，不建议现在动）

`weight`（qq 3 / 2.6）、`quotaSync` 动态权重（单行 `span=0` ⇒ 恒 2.60）、`strategy: session` 的 2000 条绑定表——三者意义都在「多 key 间分配」。现在只消耗不产出：state.json 每 2 s 重写约 192 KB、2000 条绑定静默 LRU 饱和、每 60 s 一次 8790 拉取。

## 9. 附带记下的低危项

`quotaSync` 非 200 的 JSON body 会清空权重；`failures` 计数语义混淆（把冷却搭车也算失败）；`maxSessions=2000` 静默 LRU 已饱和；`loop-guard.jsonl` 109 MB 无 rotation。
