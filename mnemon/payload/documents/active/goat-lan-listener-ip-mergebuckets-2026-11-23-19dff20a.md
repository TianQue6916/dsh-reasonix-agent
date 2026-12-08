---
id: "19dff20a-35c4-411d-a8e2-b0063bb7b140"
title: "goat 面板双机合并重启后两处回归：LAN listener 写死 IP 导致单源退化 + mergeBuckets 把探针标记染到真实请求桶（2026-11-23）"
description: "2026-11-23 重启后 goat quota 面板出现「Linux 不再同步」与「连通行色带把在用格子画成没采样」两个回归：根因分别是 quota-http.mjs 的 LAN listener 写死 192.168.0.100（listen 失败只打日志继续）与 mergeBuckets 不看 cur.n 就继承 probe 标记；含修复方式（绑全部非回环 IPv4、合并后清洗 n>0 桶的 probe 字段、probeN/probeFail 从合并后 buckets 重算）、双机验证证据、decode 96.4→107.5 的窗口样本解释与三态色带语义。前置见 3a6ca906。"
status: "active"
created_at: "2026-11-23T11:33:06.363Z"
updated_at: "2026-11-23T11:33:06.363Z"
content_hash: "3741fcdd2ac49095c52e65ea0e88aea8e8184c8452ae5eac5c18e94ca449b534"
source_paths:
  - "goat-gateway/quota-http.mjs"
  - ".dsh/.learn/run/deploy_linux.sh"
session_ids:
  - "80799e4e-caa1-4b4a-ac21-972c5ed5e1ff"
memory_body_ids:
  []
---

# goat 面板双机合并：重启后两处回归与修复（2026-11-23）

**性质**：排障 + 已落地的修复与双机验证。
**前置文档**：`3a6ca906-39ca-4bc5-93f1-a43cbbdf59f8`（同日的双机合并设计：OLS 充分统计量相加、mergeSpeed 四结局、`?peer=0` 防环、1.5s 降级）。
**触发**：用户重启两台机器后，Linux 面板不再同步，Windows 面板的「连通」彩色条把正在使用的时段画成浅色/空白。

## 一句话根因

两个 bug 同源：**把单机成立的前提直接搬进了双机/合并逻辑** —— 单机只有一个 IP、单机一个桶只有一种来源，双机下两个前提都不成立。

## 回归一：Linux 面板退化为单源

**现象**：Windows 侧 `ss -ltnp` 只剩 `127.0.0.1:8790`；Linux 的 `QUOTA_PEER=http://192.168.0.100:8790` 每次等满 1.5s 超时，面板退化为 local-only。Linux 侧 `/connectivity` 呈 `merged:false`（黑洞地址 `10.255.255.1:8790` 实测 1.75s 后返回 `peer:{ok:false,error:"This operation was aborted"}`，stats 仍正常）。

**根因**（`quota-http.mjs`）：

```js
const lanHost = process.env.QUOTA_HTTP_LAN || '192.168.0.100';   // 写死
lanServer.listen(PORT, lanHost, () => ...);                      // 失败只打日志就继续
```

重启后 DHCP 把 `192.168.0.100` 分给了「以太网 2」（Windows 的 `WLAN` 变成 `192.168.0.102`），`listen()` 失败而进程照跑，于是 8790 上只剩回环。

**修复**：不再绑单个 IP，改为绑**全部非回环 IPv4**，每个地址一个独立 listener，单个失败不影响其他；`QUOTA_HTTP_LAN` 仍支持逗号分隔显式指定。修后 Windows 8790 同时监听 5 个地址（`127.0.0.1`、`192.168.243.1`、`192.168.0.100`、`100.84.67.49`、`26.248.141.36`）。

**同时改**：Linux 的 peer 不再用 Wi-Fi 地址（DHCP 会漂移），改用网线直连固定地址 —— systemd drop-in 里 `Environment=QUOTA_PEER=http://192.168.243.1:8790`、`Environment=QUOTA_PEER_TIMEOUT_MS=1500`。跨机实测 `192.168.243.1:8790 => 200 0.001291s`、`192.168.0.100:8790 => 200 0.003741s`。

修复后两侧：

```
Windows: merged=true sources={"local":{"steps":1402},"peer":{"steps":0,"url":"http://192.168.243.2:8790"}}
Linux:   merged=true sources={"local":{"steps":0},"peer":{"steps":1402,"url":"http://192.168.243.1:8790"}}
```

## 回归二：mergeBuckets 让探针标记污染真实请求桶

**设计本意**（单机侧正确）：探针（15 分钟一次 `GET /models`，零 token）只填充没有真实请求的时段 ——

```js
for (const b of buckets) {
  if (b.n > 0) continue;      // 有真实请求就不填探针
  ...
  b.probe = true; b.pn = ...; b.pmedMs = ...;
}
```

**合并侧的错误**：不看 `cur.n` 就继承 probe 字段。

```js
if (b.probe) { cur.probe = true; cur.pn = ...; }   // ← 不看 cur.n
```

于是 A 台 `n=0, probe=true` 与 B 台 `n=257` 同桶 → 合并后 `n=257` 且 `probe=true`。前端按 probe 分支渲染（半透明 + 按 `pmedMs` 分档），用户看到「在用却是浅色格子」。

**修复**：合并完成后对 `n > 0` 的桶清除 `probe/pn/pok/prate/pmedMs`；`totals.probeN/probeFail` 改为从合并后的 buckets 重算（原先直接相加会把已丢弃的探针算进去）。

**验证**（两台同一套断言）：

```
修复前：last5 全为 {"n":257,"probe":true,"pn":1,...}   ← 5/5 矛盾
修复后：n>0 且 probe 的桶 = 0；probe 桶 = 22 个，probeN = 26，probeFail = 1，两台一致
```

## 两个「看着怪但不是 bug」

- **出字 96.4 → 107.5**：窗口样本换了一批。重启丢了约 10h 数据，12h 窗口从 2500+ 条降到 1093 条，剩下这批恰好更快。Windows 本地与 Linux 拉到的值一致（本地 107.5 / 对端 107.5；近 30m 分别 105.5 / 106.1）证明计算链路正确，不是回归。
- **色带左半空白/灰**：49 格中 8 格实心（真实请求）、22 格半透明（仅探针）、19 格纯灰（都没有）。机器约 14:00 才开机，07:26–14:00 确实无数据。三态语义：实心=真实用过、半透明=后台探针填充、灰=两者皆无 —— 三态是刻意设计，用于避免「没采样」被误读成「很快」。

## 落点与后续

- Windows 实现：`D:\Toolbox\goat-gateway\quota-http.mjs`；备份 `quota-http.mjs.bak-20261123-1923-pre-probefix`。
- Linux 部署改为一条脚本 `~/.dsh/.learn/run/deploy_linux.sh`，完成全部 6 处适配（`LOG_DIR`/`SESS_ROOT`/`run`/`SCRIPT`/`HITLOG`/`import`），不再手工逐条修。
- 长尾（非正确性问题）：`mergeSpeed` 里 `week` 仍「取样本多的一台」，两台都跑满时会浪费一半信息，等 Linux 有真实对话量再看。
- 用户侧动作：两台浏览器各 Ctrl+Shift+R 清 ETag 缓存，确认「连通」行显示 `· 双机 1,402 + 0 步`（Linux 为 `0 + 1,402`）且色带三态分明。
