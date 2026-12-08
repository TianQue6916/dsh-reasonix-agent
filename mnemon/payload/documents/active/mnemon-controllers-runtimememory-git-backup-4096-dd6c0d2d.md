---
id: "dd6c0d2d-88a6-4544-802f-8b5aa0801346"
title: "mnemon 上限双落点错位：controllers 侧缺 runtimeMemory 导致 Git backup 报 4096 超限（2026-11-17 诊断与修复）"
description: "dsh-mnemon 的 USER/MEMORY 字节上限在「Source(runtime 投影)」与「mnemon 控制器(Git sync)」两处各配一份；只改前者会让 USER.md 卡在中间、每轮 backup 失败。含上游默认值、代码校验点、patch 落点、决策口径与重启后验证。"
status: "active"
created_at: "2026-11-16T17:10:12.007Z"
updated_at: "2026-11-16T17:10:12.007Z"
content_hash: "c00a46dec04c4dd775cdd60e25d6f0c9fa6cdcfe8149de61ba380a571ae99d1f"
source_paths:
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/logs/host-stdio.log"
session_ids:
  - "80e08006-8942-4ff8-ab0c-2ec521d61c00"
memory_body_ids:
  []
---

# mnemon 上限双落点错位：controllers 侧缺 runtimeMemory

> 2026-11-17 会话。承接 2026-11-12 的画像扩容（见 `fa1b8ba7-4b30-48f2-9e6a-03e8367f425a`「mnemon runtime 画像容量扩容：有效键名、patch 落点与验证口径」）——那份只改了**一半**，本轮把另一半补齐。

## 症状

`~/.dsh/logs/host-stdio.log` 持续刷同一条：

```
dsh-mnemon: automatic Git backup failed ... 5747 bytes and exceeds its 4096 byte limit
```

备份「commit 已成功、push 未做」的差别不影响结论：失败发生在导出/校验阶段，位于 sync 路径。

## 根因：两个组件各持一份上限

同一个字节预算有两套配置入口，且**互不读取**：

| 落点 | 配置项 | 2026-11-17 之前的值 | 管什么 |
|---|---|---|---|
| `mnemon-source-runtime`（Source / 每轮投影） | `userLimitBytes` / `memoryLimitBytes` | 8192 / 16384（11-12 已改） | 写盘与投影 |
| `mnemon`（控制器 / Git sync） | `runtimeMemory.userLimitBytes` / `.memoryLimitBytes` | **未配 → 上游默认 4096 / 10240** | 导出、diff、push 前的校验 |

代码侧对应关系（`profiles/web/node_modules/dsh-mnemon`，desktop 同版本）：

- `dsh-mnemon-source-runtime/lib/contracts-*.js`：`DEFAULT_RUNTIME_USER_LIMIT_BYTES = 4096`、`DEFAULT_RUNTIME_MEMORY_LIMIT_BYTES = 10240`。
- 校验点 `lib/index.js:2274`：`if (used > limits[target]) throw new Error('runtime ${target} memory holds ${used} bytes and exceeds its ${limits[target]} byte limit')`。
- Git backup 走的是控制器自己的 limits：`lib/index.js:3132-3133` / `5864-5865` 读 `config.runtimeMemory.{memory,user}LimitBytes`；异常在 `936` 附近被 `console.warn("dsh-mnemon: automatic Git backup failed", error)` 吞成日志。

所以 USER.md 5747 B 卡在 4096（控制器判死）与 8192（投影放行）之间，每轮备份必然失败。附带发现：MEMORY.md 10603 B **也超了** 默认 10240，只是 user 侧先抛、没轮到 memory。

## 上游依据（为什么「改配置」是对的路，不是 hack）

- `docs/zh-CN/reference/storage-model.md`：4 KiB / 10 KiB 是**默认值**，「两个上限都可以通过 `runtimeMemory.userLimitBytes` 与 `runtimeMemory.memoryLimitBytes` 调整」。
- Issue #95（容量上限硬编码、只能 pnpm patch 改源码、升级即丢）→ PR #102 `feat(runtime): make capacity budgets configurable` → PR #514 搬进设置页。即：改配置是官方路径；改 `lib/index.js` 才是会被升级冲掉的临时手段。
- 分层原则（awesome-dsh-plugin 等社区材料）：Runtime = 偏好 / 协作规则 / 环境事实，要求「compact projection on every turn」；Documents = 设计、调查、流程、交接。**容量超限的正确解法通常是内容错层，而不是调高上限。**

## 修复（已落地，待重启生效）

两份 patch 的 `- id: mnemon` config 内各加 9 行（web 约 `cordis.patch.yml:1978`，desktop 对应约 2021）：

```yaml
runtimeMemory:
  userLimitBytes: 8192
  memoryLimitBytes: 16384
```

验证口径：

```
web:     runtimeMemory={'userLimitBytes': 8192, 'memoryLimitBytes': 16384}  source=同值  yaml=OK  crcrlf=0
desktop: runtimeMemory={'userLimitBytes': 8192, 'memoryLimitBytes': 16384}  source=同值  yaml=OK  crcrlf=0
git diff --numstat → 9 0 (web) / 9 0 (desktop)
```

目标值刻意与 `mnemon-source-runtime` 对齐——两侧不等就是这次的故障形态，未来任何一处再调都必须同步另一处。

## 决策口径：不动 USER.md，但有天花板

选「调上限」而非「压 USER.md」，理由是 USER.md 的问题不是总量大，而是**混进了不该在 runtime 层的条目**（「当前状态（截至日期）」→ MEMORY/Documents；500 字的通道分析 → Documents；生活面强度校准 → 可压成一句规则）。压这三条约省 1.5 KB，但属于删记忆的内容决策，需用户拍板，不擅自做。

判据：**若 USER.md 再顶到 8192，正确动作是删/合并条目或下移层级，不是继续调高。** 上游给 4 KiB 默认的用意就是逼 runtime 保持「每轮都值得重读」的密度；调到 8192 已用掉既定额度。

## 生效与验证

patch 改动**必须重启 dsh 进程**才加载，开新会话不算。重启后：

```bash
tail -5 ~/.dsh/logs/host-stdio.log   # 不应再出现 "automatic Git backup failed"
ls -t ~/.dsh/plans/*.md | head -3    # 同轮 learn preset 补齐的验证
```

## 同轮相关改动

同一会话还把 learn preset 补齐到 31/30 行（与 `preset-anchored-standard` 只差 `tool-bootstrap`、`context-gate` 两行），流程与回滚见 `dd11fb13-3957-4f79-bf31-6aa5dd332cd3`「dsh learn preset 构建与 learn-translate」。改 YAML 的两个坑（`write_text` 会把整文件换行统一成 LF；原行已带 `\r` 时插入再补 `\r` 会产生 `\r\r\n`）用 `git diff --ignore-cr-at-eol --numstat` 定位真实差异，已写入 AGENTS.md。
