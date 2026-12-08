---
id: "5d26ab25-2372-4ae5-9322-79050aaed9bb"
title: "billion-context state JSON debounce 补丁落地：500→5000ms（2026-11-13，USN 实测 5.98 GB/h）"
description: "承接 doc b9833dee 的 B 档：USN journal 复核定位 session-order/prefix-affinity/plugin-conversations 三个 state JSON 每 ~6.7s 全量重写（≈5.98 GB/h），已把 dist/index.js 两处 PERSIST_DEBOUNCE 500→5000、备份与 node --check 记录、须重启 PID 才能生效、上游 PR #6066 未发版、验证口径与升级覆盖风险。"
status: "active"
created_at: "2026-11-12T17:38:52.420Z"
updated_at: "2026-11-12T17:38:52.420Z"
content_hash: "09fc0a0c2c4585e4d804652d21bd7299d4fcd1e5dc7bb7a341ab4b2c6879e15a"
source_paths:
  - ".dsh/profiles/desktop/node_modules/billion-context/dist/index.js"
  - ".local/state/billion-context/session-order.json"
  - ".local/state/billion-context/prefix-affinity.json"
  - ".local/state/billion-context/plugin-conversations.json"
  - ".dsh-lab/logs/bili-io.csv"
session_ids:
  - "08e34395-ca74-4af3-837c-bb08b02a4fc6"
memory_body_ids:
  []
---

# billion-context state JSON debounce 补丁落地（2026-11-13）

承接 [billion-context 写入放大治理落地](doc:b9833dee-0d64-4002-9441-e4f6948b8a06)（该文把 debounce 治理列为 B 档、当时「暂不动」）与 [billion-context 存储层磁盘写入定位](doc:c45d4b84-c226-4f7e-9e7b-9107354671c6)。本次先查社区/上游，再按保守方案 B（500 → 5000 ms）落地。

## USN 复核方法与硬限制

- `fsutil usn readjournal` 导出 CSV 自解析：352,814 条记录，0 条解析失败。
- **journal 上限 32 MB**，First USN 33042726912 / Next USN 33083048440，实际只覆盖 `2026/11/12 23:19:11 → 2026/11/13 01:23:00`（2h04m）。**不能用它做 24h 归因**，只能看最近两小时。
- 归因路径：按 `Parent file ID` 聚合 create 次数 → 取 top10 热点目录 → 用 `fsutil file queryfilenamebyid` 反查路径（部分目录返回 Access denied，另一些只给 random link name，需靠 ext 分布 + mtime 佐证）。

## 实测结果（2 小时窗口）

| 文件 | 大小 | create 次数 | 折算 |
|---|---|---|---|
| `~/.local/state/billion-context/session-order.json` | 8,384,603 B | 1,074 | ≈4.28 GB/h |
| `~/.local/state/billion-context/prefix-affinity.json` | 3,308,563 B | 1,053 | ≈1.65 GB/h |
| `~/.local/state/billion-context/plugin-conversations.json` | 92,813 B | 1,092 | ≈0.05 GB/h |
| 合计 | — | 3,219 | ≈5.98 GB/h |

三个文件 mtime 同时刻（01:26）持续变动：**每 ~6.7 秒一轮**，每轮全量 JSON 序列化 → 写 `.bili-tmp` → `fsync` → `rename`。

其余 ≈3 GB/h 的构成：
- VS 18 / .NET SDK 11 安装：`...\VSSDK\...\MockInterfaces` 下 3,192 个 `.h`、`...\dotnet\sdk\11.0.100\...\config` 下 3,850 个 `.globalconfig`，mtime 集中在 11/12 23:32–23:40（USN 峰值 38,693 条/分钟同刻）——**疑似一次性安装**，非稳态。
- AppCompat：`InventoryApplicationFile.db-journal` 21,371 次 create、`Amcache.hve` overwrite 15,807、`.LOG1` 10,538。
- Temp：9,622 次 create（`.ps1` 3,003 / `.psm1` 3,000），`agent_bash` 每次 spawn pwsh 的留痕。

## 为什么 `storage.jsonWriter="off"` 管不住

`jsonWriter` 只关 `~/.local/share/billion-context/sessions/` 下的信封（doc b9833dee 的 A 档）。state 目录这三个 JSON 是 `dist/index.js` 里另一套代码，常量硬编码、无 env 入口：

```js
var PERSIST_DEBOUNCE_MS2 = 500;  var PERSIST_MAX_DELAY_MS2 = 5e3;   // session-order.json
var PERSIST_DEBOUNCE_MS  = 500;  var PERSIST_MAX_DELAY_MS  = 5e3;   // prefix-affinity.json
var MAX_ORDER_ENTRIES = 1024;    var MAX_SNAPSHOT_BYTES2 = 8*1024*1024;  // 8 MiB，正好顶满 session-order.json
```

**易混点**：配置参考里的 `persist.debounceMs: 500` / env `BILI_PERSIST_DEBOUNCE_MS` 管的是 `~/.dsh/sessions/*` 持久化，对这三个 state JSON 完全无效。

## 已执行的修改

文件：`C:\Users\27063\.dsh\profiles\desktop\node_modules\billion-context\dist\index.js`

- `PERSIST_DEBOUNCE_MS2=500 → 5000`（session-order）
- `PERSIST_DEBOUNCE_MS=500 → 5000`（prefix-affinity）

理由：与既有 `PERSIST_MAX_DELAY_MS*=5e3` 对齐，debounce 与 max-delay 同为 5 s，语义最干净；崩溃最多丢 5 s 可重建的会话顺序/亲和性元数据（非正文），比 30 s 激进方案风险低。

操作留痕：备份 `dist/index.js.bak-20261113-0132-pre-debounce`（6,004,125 B）；改后 6,004,127 B（+2 字符）；两处各只匹配 1 次，无附带改动；`node --check` 通过。

## 尚未生效

`dist/index.js` hardlink 数 = 3（pnpm content-addressable store 布局），文件本身已改，但运行中的 bili 进程（当时 PID 14552）仍持有旧代码。必须重启 DSH 或该 `node.exe` 才生效；当轮对话正走它代理，故未自行重启。

## 生效后的验证口径

1. 隔 20 秒跑两次 `ls -la --time-style=full-iso ~/.local/state/billion-context/session-order.json`：改前 mtime 每 6.7 s 变一次；改后应 ≥5 s 才变，且因 debounce 合并连续事件，实际写入次数明显低于「每 5 s 一次」的理论值。
2. 交叉验证 `~/.dsh-lab/logs/bili-io.csv` 的 `pdW_MB` 每小时增量：应从 ≈9 GB/h 掉到个位数以下（该采样器此前 `dshW` 恒 0 的 bug 已修）。

## 社区 / 上游状态

- 上游 issue **#6058 §6.2** 明确要求 "configurable persist debounce/max-delay constants"（即这两个 `var`）。
- **PR #6066**（`persist: wire debounce/max-delay knobs into session-order & prefix-affinity writers`）正把常量接成配置项，但 **npm 最新 0.1.213 = 本机版本，尚未发版**，所以现在只能改 dist。

## 遗留风险与后续

1. `npm i` / bili 升级会覆盖 `dist/index.js`，备份同在 `node_modules` 内也会被清 —— patch 会丢。
2. 上游 #6066 发版后应改用配置项替代 patch（上游长期解是把这些 JSON 搬进 `kv_store`）。
3. 可选加固：写 `~/.dsh-lab/tools/patch-bili-debounce.ps1`，升级后幂等检测 + 打补丁 + `node --check`。
