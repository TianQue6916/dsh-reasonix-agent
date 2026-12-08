---
id: "d788f703-3c17-48fd-bf46-ac98cf3c1996"
title: "ds-harness-remote transport.describe 每流 2.7 秒阻塞的根因与进程级缓存补丁（2026-11-23，双机落地）"
description: "长会话「UI 动画正常但不更新」的真因定位：remote-typert-gateway 每开一条 stream 就问一次 harness.transport.describe，实测 p50=2667ms、3 分钟 35 次；修复为 globalThis 进程级缓存，覆盖 Windows 两 profile + Linux web profile 三处，并固化为 ~/.dsh/patches 幂等脚本（node_modules 被 gitignore 故无法 git 提交）。"
status: "active"
created_at: "2026-11-23T12:04:28.970Z"
updated_at: "2026-11-23T12:04:28.970Z"
content_hash: "855942c3dd91d02e08aced30e1bd9715d255edb91eb33ee71a9478c333e94852"
source_paths:
  - ".dsh/patches/apply-remote-describe-cache.mjs"
  - ".dsh/patches/README-remote-describe-cache.md"
  - ".dsh/.gitignore"
session_ids:
  - "be344bd2-fe70-44fb-a321-2f42696a50c5"
memory_body_ids:
  []
---

# ds-harness-remote `transport.describe` 阻塞：根因与补丁（2026-11-23）

**性质**：有实测数据支撑的根因定位 + 已落地补丁 + 双机部署与持久化规程。相关文档：前端补丁与 lag-guard 撤除的归因 `79313d67-9538-4df3-aba1-698706edeaa6`、远程端 session/control 取证 `add11da1-8414-41eb-a415-34c4e484a52a`。本文是对「长会话卡顿」归因的修正：瓶颈不在渲染、不在插件，而在 RPC 等待。

## 症状

`dsh web`（Linux :3081，Firefox/远程页）在超长会话下：动画、滚动正常（走合成层，不经过 JS 事件循环），但新消息记录不更新；切换会话能补出一部分。`top` 里 CPU 只有约 30%。

## 证据（host 侧日志，按 durationMs 排序）

`~/.dsh/logs/ds-harness-remote/host.log`：

```
87.1s 总   35 次   p50=2667ms  max=4685ms   harness.transport.describe
92.7s 总  937 次   p50=1.0ms   max=9086ms   harness.remote.call
```

时间戳呈每 3 秒一次的节奏（11:31:29 起 2188/2935/3438/2133ms，11:34 段 2709/2562/2667/2014/2274/2701ms）：前一次未返回、下一次又发出，事件循环常年半阻塞。单次耗时榜首不是渲染也不是会话，而是 `transport.describe`。

## 根因

`~/.dsh/profiles/*/node_modules/ds-harness-remote/dist/remote-typert-gateway.js`（约第 177 行，原逻辑）：

```js
if (this.frameTransfers === undefined) {
    const description = await this.client.rpc('harness.transport.describe', {}, signal);
    this.frameTransfers = isRecord(description) && Array.isArray(description.capabilities)
        && description.capabilities.includes('harness.remote.stream.transfer.v1');
}
```

缓存挂在 gateway 实例上，**每开一条 stream 都要重新问一次 host**；一次页面加载建几十条流 ⇒ 几十次 2.7 秒。

叠加因素在 `status-stream.js`：`STATUS_STREAM_POLL_INTERVAL_MS = 1500`、`STATUS_STREAM_OPEN_TIMEOUT_MS = 4000` —— SSE 4 秒无消息即**永久降级**为 1.5 秒一次的 unary 轮询，轮询的 `readStatus` 走同一个 gateway，两条路叠加。

## 补丁

改为进程级缓存（`this.frameTransfers` 仍按实例赋值，但 RPC 只发一次）：

```js
if (this.frameTransfers === undefined) {
    const g = globalThis;
    if (g.__DSH_FT_CACHE__ === undefined) {
        const description = await this.client.rpc("harness.transport.describe", {}, signal);
        g.__DSH_FT_CACHE__ = isRecord(description) && Array.isArray(description.capabilities)
            && description.capabilities.includes("harness.remote.stream.transfer.v1");
    }
    this.frameTransfers = g.__DSH_FT_CACHE__;
}
```

原文件备份为同目录 `remote-typert-gateway.js.bak-describe-cache`（删除 .js、把 .bak 改回即完全复原）。改完 `node --check` 通过。**改动需重启进程才生效**（文件在启动时加载）。

## 三处落地位置（双机各一份，不共享文件系统）

| 机器 | profile | 状态 |
|---|---|---|
| Windows `C:/Users/27063` | `.dsh/profiles/desktop/node_modules/...`（Electron 在用） | patched |
| Windows `C:/Users/27063` | `.dsh/profiles/web/node_modules/...`（CLI 用） | patched |
| Linux `/home/tianque` | `.dsh/profiles/web/node_modules/...` | patched（36030 B，备份 35849 B） |

Linux 是先改的一侧，Windows 两个 profile 随后补齐。

## 持久化：`~/.dsh/patches/`（git 提交不了改动本体）

`.dsh/.gitignore` 第 30 行是 `**/node_modules/`，**改的安装产物 git 完全看不见**，`git status` 里不出现。因此持久化沿用该目录既有惯例（原有 7 套 `README-*.md`），本轮加第 8 套，双端内容一致：

- `patches/apply-remote-describe-cache.mjs`（5493 B）—— 幂等：已打过报 `[ok]` 跳过、找不到原始代码块报 `[fail]` 不动、`node --check` 不过自动回滚、`--revert` 从 `.bak-describe-cache` 还原。
- `patches/README-remote-describe-cache.md`（3464 B）—— 含根因、路径、验证命令。

**硬约束：重装/升级 `ds-harness-remote` 之后必须重跑该脚本**，否则回到原状。由于 `.dsh` 仓库当前无 `[remote "origin"]`（两块机器的 `git remote -v` 均为空），提交只能是本地 commit；上报上游需要另写 issue / `.patch`（`git diff` 格式）。

## 验证判据

重启后 `transport.describe` 调用次数应从「3 分钟 35 次」降至「进程生命周期内 1 次」，87 秒阻塞消失。

## 本轮排除的假设（作废旧结论）

- **远控无罪**：90 次连续采样 `rustdesk=0.7%` 纹丝不动，无活跃远控会话。
- **Chrome 无罪**：全程 14.2%–16.2%，在等数据不在干活；此前「Chrome 省一半」是在页面静置时采样，不可信，作废。
- lag-guard 实验（在 `profiles/web/package.json` 塞 `file:./node_modules/dsh-lag-guard`）已用 `git checkout` 还原，bundles 19；该实验曾导致 package.json 出现脏改动。

## 附带清理（同一轮）

- `ds-harness-remote/servers/*/{host,client}/server-credentials.json` 与 `web-url.txt`（含 token）从 git 跟踪移除（磁盘保留）、加入 `.gitignore`；`chrome-profile/` 同样忽略。
- 提交时 pre-commit hook 会拒绝「暂存区混多主题域」，需按域拆 commit（`README-*.md` → docs，`*.mjs` → toolkit）。
