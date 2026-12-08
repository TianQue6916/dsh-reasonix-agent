---
id: "add11da1-8414-41eb-a415-34c4e484a52a"
title: "ds-harness-remote 远程端 session/control 失败取证：hostCarrier 转发链、诊断脚本与「运行期改包」事故规程（2026-11-15）"
description: "ds-harness-remote 0.5.22 远程端新建会话报 INTERNAL_ERROR 的排查记录：session/control 实际走 hostCarrier.dispatch/open 而非 sessionControl 方法体、0.5.22 与 0.6.4 的 carrier 层差异、LAN/TURN/Relay 链路分布、safe-error 日志补丁与检查脚本，以及在 dsh 运行期间对 profile 内包跑 pnpm add 导致 dist/ 被清空的事故与还原规程。"
status: "active"
created_at: "2026-11-15T13:42:48.351Z"
updated_at: "2026-11-15T13:42:48.351Z"
content_hash: "501b5211adc20da35de753c76621547c26bdfac67ebe31e8eb5d53602384f6b0"
source_paths:
  - ".dsh/profiles/desktop/node_modules/ds-harness-remote/dist/index.js"
  - ".dsh/profiles/desktop/node_modules/ds-harness-remote/dist/safe-error.js"
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/tools/check-remote-after-restart.sh"
  - ".dsh/logs/remote-safe-error.log"
session_ids:
  - "36c2a8f8-c70a-4df3-9c8a-6f6e87b7b8ab"
memory_body_ids:
  []
---

# ds-harness-remote session/control 失败取证（2026-11-15，未结案）

**性质**：带代码与运行时证据的故障调查 + 已确立的排查路径与改动规程。根因尚未确认，结论停在「传输层 carrier 口径」这一层。

## 现象

- 手机 / 平板远程端「新建会话」即失败。
- 宿主日志：`[dsh-remote] host rpc failed {"method":"harness.remote.stream.open","endpoint":"session/control","durationMs":4,"code":"INTERNAL_ERROR"}`（`durationMs:4` 说明是立即抛错，不是超时）。
- 同一 peer 通道其余 RPC 正常（`harness.transport.describe`、`harness.remote.call`、`harness.remote.transfer.*` 全 ok），所以不是认证或中继故障。

## 关键取证：session/control 不走 sessionControl 方法体

先前的「插件落后于 0.6.4」假设被这条转发链修正。

- `AcpVirtualHarness` 构造与工厂（`0.5.22` 的 `dist/index.js`）：`:61384` constructor 接收 `hostCarrier`，`:61487` `static remote(...)` 透传。
- 真正的分发点：`:61653` —— 走不通时 `return this.hostCarrier === void 0 ? fail("method-not-found", …) : await this.hostCarrier.dispatch(endpoint, payload, signal);`
- 另一处：`:61677` —— `if (this.hostCarrier !== void 0) return this.hostCarrier.open(endpoint, payload, signal);`
- 也就是说 `session/control` 被兜住就本地兜、兜不住就交给 `hostCarrier` 与宿主 harness 对接；两个 `sessionControl` 方法体（`AcpEventCarrier` 在 `:60735`、`CodexEventCarrier` 在 `:72152`）在这条路径上根本不执行。
- 对照 0.6.4：`sessionControl` 实现仍是「`controlStreams` 队列 + 一条 `{type:"baseline", value:{projections:{}}}`」的占位流，并未新增防御；`hostCarrier` 出现次数 16 → 18。**变的是 carrier 层，不是这个方法。**
- 宿主侧确实存在该端点（`dsh-api-session-controller/lib/typert.host.js` 内有 `sessionControl`），因此矛盾点在 Typert Remote / Session V3 carrier 的协议形状 —— 对应插件 README 所述「保留 0.2.0 RC 的官方 Typert Remote / Session V3 carrier」。

**推论**：升级版本可能有效，但作用点在 `hostCarrier.dispatch/open` 那一层，不在 `sessionControl`，「版本落后」不足以解释。

## 诊断资产（可复用）

- `safe-error.js` 补丁：在错误出口加一行 `remote-safe-error` 日志，落盘 `~/.dsh/logs/remote-safe-error.log`；用 `grep -c remote-safe-error` 校验为 1。补丁文件 mtime 必须早于 dsh 进程启动时间，否则重启未生效。
- `~/.dsh/tools/check-remote-after-restart.sh`：一次输出 ① safe-error 堆栈 ② 最近 `session/control` 结果 ③ transport 分布 ④ 插件版本与目录完整性。
- 链路指标：重启后统计为 `LAN 2 / TURN 4 / Relay 3`（早前整段为 LAN 6 / Relay 20 / TURN 30），局域网直连占比仅约 22%。**卡顿与重启无关，是链路协商本身问题**，属于 `session/control` 之外的独立待办。
- 判定是否「插件消失」的正确取证顺序：文件是否存在且与备份逐字节一致 → `cordis.patch.yml` 中 `ds-harness-remote` 段（`enabled/role: host/serverUrl`）→ 宿主进程日志里是否有 `server control connection online` / `peer connection accepted` / `authenticated peer channel ready`。日志显示 Host 侧持续在干活时，"UI 里看不到"只是前端 bundle 或列表缓存问题。

## 事故与规程：不要在 dsh 运行期间改动 profile 内的插件包

- 事故：对 `~/.dsh/profiles/desktop/node_modules/ds-harness-remote` 执行 `pnpm add`（目标 0.6.4），在 `EPERM` 抛错之前 **`dist/` 已被清空**；一次恢复后又被残留进程清了一遍。
- 还原：从 `ds-harness-remote.bak-<YYYYMMDD-HHMMSS>` 整目录覆盖；用 `diff -r` 逐文件核对，最终 505 文件对 505 文件、0 字节文件 0 个、唯一内容差异就是自己加的 `safe-error.js`。
- 规程：**先禁用插件 → 让宿主释放句柄 → 再动 node_modules**；或只加日志、不做包替换。运行期替换正在被加载的包会让 dsh 的模块缓存处于半坏状态（Host 仍跑、前端 bundle 加载混乱），代价远大于收益。
- 经验：`package.json` 的 `"ds-harness-remote": "^0.5.22"` 与 `dnf`/profile 实际安装版本需分别核对；备份目录名带时间戳便于回滚。

## 未完成

- 缺真实堆栈：需在远程端点一次「新建会话」后读 `remote-safe-error.log`，才能区分是 `controlStreams` 未定义、carrier 协议字段不匹配，还是 `dsh-api-remote-access` 的 `decide()` 对 non-owner peer 的门禁拒绝。
- 未验证 0.6.4 下同一操作的行为，也未确定 carrier 层具体字段差异。
