---
id: "663dc9cf-2bb9-453c-9104-fe2c279f14d6"
title: "为什么会话到 97% 也不自动压缩：bili nudge 恒 SUPPRESSED + bili gate 拔掉 dsh 自动压缩的四层对账（2026-11-16）"
description: "2026-11-16 排查「上下文到 83%/97% 仍未自动压缩」：bili injectNudge:false 使所有 nudge 恒 ARMED-SUPPRESSED、dsh-compaction-gate 通过 biliBasicCompactionPolicy 在 internal/config hook 里 disabled:true 掉 dsh-compaction-basic 与 dsh-command-compact（故「profile 改 auto: true」在挂 bili 的 profile 上无效）、truncate 90% 是丢数据的硬兜底，/compress 为唯一可靠路径。修正 3912c06c 的修法结论。"
status: "active"
created_at: "2026-11-15T17:57:49.698Z"
updated_at: "2026-11-15T17:57:49.698Z"
content_hash: "857ba77270e2a880d97a1e89b81a22253a0f1f42527104ba529a74359a5ccd53"
source_paths:
  - "profiles/desktop/cordis.patch.yml"
  - ".config/billion-context/billion-context.json"
  - ".dsh/logs/host-stdio.log"
session_ids:
  - "041910bb-3462-4d00-845b-9d5db6f03abe"
memory_body_ids:
  []
---

# 上下文到 97% 也不自动压缩：四层对账（2026-11-16）

用户问题：「`/compress` 技能里写 bili 从不自动压，这句对吗？上下文都 83% 了为什么引擎不自动压？」

结论：**这套组合里不存在「到百分比就自动压缩」这个行为，且不是配置漏了，是结构上就没有。**

## 1. 四条可能的路径，逐条对账

| 路径 | 状态 | 证据位置 |
|---|---|---|
| A. DSH 引擎 `compaction-basic` | `auto: false`；且 bili 还有一道 load-time gate 把它整行 `disabled: true` | `profiles/desktop/cordis.patch.yml:713`；`dist/agent/dsh-compaction-gate.js` 的 `disableBasicCompaction()` |
| B. bili nudge（唯一「会自己动」的提示） | `injectNudge: false` → 永远 `ARMED-SUPPRESSED` | `.config/billion-context/billion-context.json` |
| C. bili `truncate`（丢 tool result 的硬兜底） | 阈值 90% | 同文件 `emergencyThresholdPercent: "90%"` |
| D. 模型手动调 bili 的 `compress` 工具 | **唯一真实可用**（`/compress` 技能走这条） | skill 已写明原因：`/compact` 需 blocks ≥ 1，blocks 只能靠 compress 产生 |

## 2. 「六成」「83%」为什么不产生动作

两个百分比只进入 bili 的 nudge 判定，判定完还有一步「能不能发出去」：

```js
function nudgeOn(i){
  return i.injectNudge && i.hasNudgePlan && i.compressSurfaceOn
    && !i.compactionTrigger && i.suppressionBypassed && !i.breakerArmed
    && !(i.autoFoldEngaged && i.growthFoldingArmed) && i.modelWantsIt
}
```

第一个合取项短路，后面全部不评估。日志实证：某 session 从 11-13 的 83% 挂到 11-15 的 97%（`usage=97% (843952/868928)`），四天里全是 `ARMED-SUPPRESSED`——`ARMED` 说明门槛全过，`SUPPRESSED` 说明根本没发出去。

转折点：11-16 01:33 模型自己调了 compress：

```
compress requested 5 range(s): m01421–m01600, ...
shrink 65% this-fold (~311662/476615 tok) · cumulative 67%
```

`usage` 96% → 65% → 33%。

## 3. 关键修正：`auto: true` 在挂 bili 的 profile 上等于没改

此前（见 doc `3912c06c`）的修法结论「desktop profile 改成 `auto: true` 就行」**不成立**，因为 bili 的 `dsh-compaction-gate` 会先动手：

- 它注册服务 `biliBasicCompactionPolicy`（`ctx.reflect.provide(BILI_COMPACTION_DISABLE_SERVICE, ...)`，标注 `issue: "#3354"`）；
- 在 `internal/config` hook 里把 `@deepseek-ai/dsh-compaction-basic` 和 `@deepseek-ai/dsh-command-compact` **全部 `disabled: true`**；
- 条件是 `isDshCompactionActive()` 为真，即 `globalThis.__BILI_DSH_COMPACTION_VERDICT__ === "active"`，bili native 模式下必然为真。

⇒ **bili 一旦挂上，dsh 自己的自动压缩被它主动拔掉。** profile 里写 `auto: false` 是在「bili 已经会 disable 它」之上再加一层，不是唯一原因。

`~/.dsh/logs/host-stdio.log` 的实证：

```
[err] dsh: warning: 5 entries did not activate
preset-standard (@deepseek-ai/dsh-agent-preset): pending (waiting for service: biliBasicCompactionPolicy)
preset-ptc (...): pending
preset-minimal (...): pending
preset-cordis (...): pending
```

（web profile 是 gate latch 成功的那条；desktop 上 `/compact` 命令仍可点、点了报 422，说明 desktop 这条 gate 没 latch 成功——两个 profile 行为不一致。）

## 4. 可选动作及其代价

- 只开一个开关：`billion-context.json` 里 `"injectNudge": true`。注入的是**提示文本**（`nudgeText()` 生成，含 `CONTEXT BREAKDOWN`、可压 range 列表、写作铁律），不是强制压缩；模型可看可不理。83%→97% 那个会话就是「没有提示时模型完全不动作」的实证。**没有任何一层是硬阈值。**
- 想让 dsh 引擎自己压：必须让 bili 的 gate 不生效（`BILLION_CONTEXT_PLUGIN=0` 或 `BILI_NATIVE_DSH=0`），而那时 bili 整个不工作。**二选一，不是叠加。**
- 保持 `injectNudge: false`：继续靠 `/compress` 手动压，把 90% 当成硬期限——90% 之后 bili 的 `truncate` 开始丢 tool result，是「丢东西」不是「压缩」，代价不可逆。

## 5. 一句话

下一个该确认的不是改配置，而是「要不要让 bili 有发言权」：给了就多一个软提示（仍可能被忽略），不给就维持手动 `/compress` + 90% 硬期限。`/compress` skill 的内容是对的，缺的只是「为什么它不自动」这一层因果。

## 相关文档

- `3912c06c-b67c-42a0-bf41-3b3ad3142d42`：auto:false 修法的原始取证（第 3 节修正其结论）
- `0bb2e36f-ef0d-4ea1-b110-bc7f0e68eed8`：60% 阈值 + 关 injectNudge 的策略定案与 cache 经济学
- `55267ea6-81b5-4f7f-8ed6-5ef7298db369`：compaction 触发判据双口径（heuristic 账本 vs contextPressure usage）
