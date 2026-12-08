---
id: "6ea01898-66e8-4e4c-815d-850be88df13f"
title: "bili nudge 修复闭环（2026-11-16）：injectNudge 恢复 true + nudgeGrowthTokens 降到 50000，日志首次出现 INJECT T1"
description: "2026-11-16 对 bili(billion-context) 0.1.214 nudge 恒 SUPPRESSED 的修复与实证：把 injectNudge 改回 true、nudgeGrowthTokens 150000→50000，经 POST /__bili/config/reload 热重载后同一会话日志从 nudge idle 变为 nudge INJECT T1；附 growth floor/cap 固定 50000、T1 质量门槛、只提示不自动压的边界与回退方案。是 663dc9cf 诊断文档的闭环后继。"
status: "active"
created_at: "2026-11-15T18:14:29.147Z"
updated_at: "2026-11-15T18:14:29.147Z"
content_hash: "1466b58e7b92e8106486370d040d039ecc4a63241bb0163168434b20f2ca6e05"
source_paths:
  - ".config/billion-context/billion-context.json"
  - "docs/configuration.md"
  - ".dsh/logs/host-stdio.log"
session_ids:
  - "5086668a-aea4-4fe0-9d9f-7388b952de84"
memory_body_ids:
  []
---

# bili nudge 修复闭环（2026-11-16）：从 ARMED-SUPPRESSED 到 INJECT T1

**日期**：2026-11-16
**环境**：bili = billion-context **0.1.214**（commit c26e001b6），监听 18787
**关系**：本文是诊断文档 `663dc9cf-2bb9-453c-9104-fe2c279f14d6`（「为什么到 97% 也不自动压缩」）的**修复与验证闭环**；它同时推翻了 `0bb2e36f-ef0d-4ea1-b110-bc7f0e68eed8`（2026-10-16 定案里「关掉 injectNudge」的那一条）。

## 1. 改动（三项，全部热重载生效）

备份：`.config/billion-context/billion-context.json.bak-20261116-0207-pre-injectnudge`
生效内容：

```json
{
  "providers": {},
  "compress": {
    "nudgeGrowthTokens": 50000,
    "preserveRecentTokens": 20000,
    "preserveRecentMessages": 10,
    "injectNudge": true,
    "maxContextLimit": "50%",
    "emergencyThresholdPercent": "90%"
  },
  "storage": { "jsonWriter": "off" }
}
```

| 字段 | 旧值 | 新值 | 依据 |
|---|---|---|---|
| `compress.injectNudge` | `false` | `true` | 官方默认即 `true`（`docs/configuration.md`）。它是注入闸门 `nudgeOn()` 的第一个判断项，为假时后续判断全部短路——这是此前一路 `ARMED-SUPPRESSED` 而非 `INJECT` 的直接原因。 |
| `compress.nudgeGrowthTokens` | `150000` | `50000` | 官方默认 `50000`；kernel 里 `nudge.growthFloor == nudge.growthCap == 50000`（golden pinned，按窗口百分比缩放已被移除）。 |
| `maxContextLimit` / `emergencyThresholdPercent` | `"50%"` / `"90%"` | 不变 | 已比官方默认 75% / 95% 更早，保持即可。低于 45% 会触发 acp-kernel 每轮 validation warning（纯噪音，阈值不受影响）。 |

**生效方式**：`POST http://127.0.0.1:18787/__bili/config/reload`。`handleConfigReload` 中有 `opts.compress = reloaded.compress`，compress 配置是**热重载**——不重启 bili、不打断当前会话。

## 2. 机制：nudge 何时触发（acp-kernel 实测）

1. **growth 层（日常驱动，绝对 token）**：距上个锚点（session 启动 / 上次 nudge / 压后重置）的累计增长达到 growth gate **且** 可压质量足够时，主动注入 nudge。
   - growth step 是**窗口无关的固定 50k**；gate = `max(20k, 0.45 × step)` = 22500；
   - T1 路径额外要求 ≥ 一个 step（50k）的 compressible mass。
   - 把 `nudgeGrowthTokens` 设成 150000 相当于 gate 抬到 67500、T1 门槛抬到 150k —— 这正是"第一次压缩要等到 ~200k"的成因。
2. **pressure 层（窗口百分比）**：`usage ≥ maxContextLimit`（默认 75%）→ 每轮注入 nudge；`usage ≥ emergencyThresholdPercent`（默认 95%）→ 强制 nudge + 紧急截断。
3. **qualification 层（kernel 默认 45%，未暴露）**：只网关 turn-1 冷启动票据与 T2/T3 升级的 block 数下限，不走日常路径。
4. `minPressureBenefitTokens`：pressure 带 nudge 的最小可回收量，默认 `max(5000, limit × 1%)`（约 8689）。#3211 记录过"每次只压一点点、刚跌破线又立刻回来"的抖动；调成 `50000` 可把折叠攒成一批。

## 3. 验证：同一会话、同一分钟，标签翻转

```
2026-11-16T02:06:52  nudge idle:      usage=24% (204630/868928), growth=3733/67500,  interval=150000
2026-11-16T02:07:46  nudge INJECT T1: usage=24% (212183/868928), growth=11286/22500, interval=50000, pendingT1=134020/50000
```

- `interval` 从 150000 变 50000，`growth gate` 分母从 67500 变 22500，说明新配置确实被 reload 吃进去了；
- 同一 session（`session-a00b258a…`）、24% 使用率下就完成了一次 T1 注入，证明不再依赖百分比压力带；
- 前一条 `nudge idle` 的 reason 是 `max compressible …`（可压质量不足），说明 growth 层在等的是一个够大的压缩批次，而不是被压死。
- 对照：旧 session `session-60f31913` 从 2026-11-13T22:46 的 83% 到 2026-11-15T00:32 的 97%，全程 `ARMED-SUPPRESSED`，直到 2026-11-16T01:33 人工压了一次 —— 那两天多模型一次提示都没收到过。

## 4. 必须区分：bili 只提示，不自动压缩

`injectNudge` 注入的是一条 user 消息（效率提示 + CONTEXT BREAKDOWN + 可压范围 + 压缩规则），由**模型自己判断并调用 compress 工具**。引擎不代劳摘要，docs 原话是「model-driven：注入的上下文工具由模型在上下文增长时自行调用」。

若要引擎直接执行（旧式 auto-compaction），路径是 desktop profile 的 `compaction-basic`，但它被 `dsh-compaction-gate.js` 主动禁用：只要 bili native 模式在跑，`biliBasicCompactionPolicy` 服务就把 `dsh-compaction-basic` 置为 `disabled: true`。放开它等于放弃 bili 的分层增量压缩、回到黑盒摘要，不建议。

## 5. 代价与回退

- 每条 nudge 本身占几百到上千 token；growth step 从 150000 降到 50000 意味着**提示频率约 3 倍**，24% 就触发一次即为证据。
- 觉得吵：`nudgeGrowthTokens` 回退到 `100000`（中间值），**`injectNudge` 保持 `true` 不动**。
- 观察到"每次只压一点点"：把 `minPressureBenefitTokens` 设 `50000`，并把 `maxContextLimit` 的平衡点多观察一两天再决定是否回到 65%–75%。
