---
id: "88ab031b-aed1-42ff-a85b-0263c6ca5d22"
title: "goat quota 面板双机差异：Linux 缺 /cache 与 /connectivity（client.js null-safe 兼容）及 Windows 版覆盖事故"
description: "2026-11-02 排查「Linux 面板与 Windows 不一样」：quota-http.mjs 两端是两套实现（Windows 29,819 B 带 /cache、/connectivity；Linux 5,958 B 只有 /quota、/balance、/health），client.js 对 404 已 null-safe 故前端干净少显示两块；记录把 Windows 版覆盖到 Linux 导致 spawn powershell ENOENT 的事故与备份恢复路径、跨机同步判据。前置背景见 878bd757。"
status: "active"
created_at: "2026-11-02T08:48:41.995Z"
updated_at: "2026-11-02T08:48:41.995Z"
content_hash: "1924552b20f8174f2667635eb6f0041a2ef7566e0296331f55fbf96672d19416"
source_paths:
  - "goat-gateway/quota-http.mjs"
  - ".dsh/profiles/web/node_modules/@local/dsh-plugin-goat-panel/lib/client.js"
  - "PLAN.d/machine-env/two-machine-sync.md"
session_ids:
  - "c59e069f-cf95-4904-a6b7-1f1585673eb6"
memory_body_ids:
  []
---

# goat quota 面板双机差异与覆盖事故（2026-11-02）

**性质**：排障 + 事故记录。前置：Linux 端 goat-gateway 去 PowerShell 化同步见
`878bd757-1e82-4db3-be40-956d74971f80`；双机同版上线背景见 `dbffeb3a-718b-436e-b8f1-e4b9850f4b53`。

## 1. 现象与结论

用户报「面板插件还是和 windows 不一样」。根因不是配置，而是 **`quota-http.mjs` 两端是两套独立实现**：

| | Windows | Linux |
|---|---|---|
| 文件大小 | 29,819 B | 5,958 B |
| 数据源 | `execFile('powershell', args)` 跑 `goat-usage.ps1` | `execFileSync(process.execPath, [SCRIPT])` 跑 node 脚本 |
| `/quota` `/balance` `/health` | ✓ | ✓ |
| `/cache` | ✓（扫 gateway 日志算缓存命中率，946 文件首扫 7.9 s） | ✗ 404 |
| `/connectivity` | ✓（连通性历史） | ✗ 404 |

实测对照：Linux `/quota` `/balance` `/health` → 200，`/cache` `/connectivity` → 404；Windows 五项全 200。

`client.js`（557 行）请求三个端点，但两个后加入的 hook 都写了兜底：
`useCache` / `useConnectivity` 里 `.then(j => setState(j && j.ok ? j : null)).catch(() => setState(null))`，
404 返回的非 JSON 走 catch → `null`；渲染侧全部是守卫表达式
（`const connRow = conn ? ... : ...`、`const cacheRow = cache && cache.cycle && cache.cycle.requests > 0 ? ...`、
`worstSess` 的多级 `&&`）。因此 **Linux 面板是「干净地少显示缓存命中率与连通性两行」**，不报错、
不出现空框、不影响 `/quota` 主数据 —— 结论是**无需改前端代码**，方案 2（前端容错）在代码里已经成立。

`/cache` / `/connectivity` 的设计前提值得保留：两者都只在面板打开时拉一次，不进 15 s 轮询
（数据按天粒度、服务端有 1 h / 60 s TTL，`⟳` 手动刷新才带 `?force=1` 强算）。

待办（明确未做）：若哪天 Linux 也要显示命中率，需把 Windows 版约 20 KB 的日志扫描逻辑
（`quota-http.mjs` 第 421 行附近 warmFileScan + `/cache`、第 514 行 `/connectivity`）改成读
Linux gateway 日志实际路径后合并，而不是复制文件。

## 2. 事故：Windows 版覆盖 Linux 版

排查时误以为两端同源，把 Windows 的 `quota-http.mjs` 覆盖到 Linux 并重启
`goat-quota-http.service`，`/quota` 立即返回：

```json
{"ok":false,"error":"spawn powershell ENOENT"}
```

原因即上表：Windows 版写死 `GOAT_USAGE_SCRIPT || 'D:\\Toolbox\\goat-gateway\\goat-usage.ps1'` 且
spawn `powershell`。**恢复**：从 `~/backups/pre-sync-goat-20261102-1615.tgz` 取回 5,958 B 的 Linux 原版，
重启服务后 `/quota` 恢复 `ok:true` 并返回正常 rows。

## 3. 沉淀的判据（已写入仓库文档）

同一天还有一次事故：同步 `profiles/*/package.json` 因 `D:/Toolbox` 路径导致 pnpm 解析失败（回滚 `e7750e6`）。
两次都属「同名文件直接搬」。判据：搬运前跑
`grep -nE 'D:/|C:/|powershell|\.ps1|\.vbs' <file>`，命中即不同步；平台相关脚本一律不进白名单，
只有纯数据（skill 的 md、`PLAN.d` 文档、preset 的 `.mjs`）才可搬。

完整白名单 / 黑名单 / 生效边界（patch.yml 需开新会话、preset `.mjs` 与 `skills/` 需重启进程、
`node_modules/@local/` 需 cp 后重启）记录在 `PLAN.d/machine-env/two-machine-sync.md`（commit `60c87d6`）。
