---
id: "ac805733-8bc8-422d-bacd-747e464765ad"
title: "thinking-anchor 首块语言偏离诊断与「首块条款」修复（含 pruneHistory 死代码真相）"
description: "2026-11-23 在 Windows 天阙九泉诊断 thinking-anchor 中文锚点在单个 session 全程英文思考的原因：不是注入失败而是首块零点跳变（20 个 root session 中 19 个首块 CJK≥0.84，仅 cb38360a 为 0.15/均值 0.04）；同时证伪该文件「去重」注释——pruneHistory 是死代码，锚点每步净增一条。记录用户选择方案 A（ANCHOR_TEXT 加首块条款）的改动、双机 md5 一致、ESM 不热加载须重启、以及未做的 B（agent/request 层过滤）。"
status: "active"
created_at: "2026-11-22T20:17:36.375Z"
updated_at: "2026-11-22T20:17:36.375Z"
content_hash: "ab8f6e0f98c09034f52dc6b7ec14d3076630939fbc5ce41eb224be3b3e2f943d"
source_paths:
  - ".dsh/.agent-presets/anchored-standard/thinking-anchor.mjs"
  - ".dsh/.learn/run/survey.py"
  - ".dsh/.learn/run/route.py"
session_ids:
  - "89945dbe-1cf3-4a5b-8b74-138117229915"
memory_body_ids:
  []
---

# thinking-anchor 首块语言偏离诊断与「首块条款」修复（2026-11-23）

**状态**：A 方案已落盘并双机同步；**未重启 dsh，因此尚未生效**。B 方案（请求层过滤）未做，已排期为下次动 harness 时。

执行环境：Windows 天阙九泉（desktop，127.0.0.1:4065）。Linux TianQue 仅同步了同一份文件，未做其他改动。

## 现象

某会话（`session-d0f1b1f9-9bd8-4e72-91cd-757acb38360a`）整段 reasoning 是英文，尽管中文锚点逐字在场（`source.kind='thinking-anchor'`）、`~/.dsh/storages/thinking-language.json` 为 `{"thinking":"zh"}`、preset 同为 `learn`、provider/model 同为 `commandcode-goat` / `deepseek/deepseek-v4.1-flash`、`reasoningEffort: high`。

## 结论一：注入链路没坏，是首块「零点跳变」后被锁定

扫描近 14 小时 20 个 root session（CJK 口径：剥离代码与路径后的中文字符占比）：

| session | preset | 锚点数 | reasoning 块 | 首块 CJK | 平均 CJK | 中文块 |
|---|---|---|---|---|---|---|
| c6ac9bb3 | anchored-standard | 391 | 385 | 0.92 | 0.88 | 385/385 |
| 328e97b1 | learn | 472 | 454 | 0.95 | 0.89 | 454/454 |
| **cb38360a** | **learn** | **17** | **16** | **0.15** | **0.04** | **0/16** |
| 其余 17 个 | learn / — | 0–433 | — | 0.84–0.94 | 0.80–0.89 | 全中文 |

19/20 首块中文主导。锚点靠近生成点能稳住「已经中文的会话不摆动」，但**约束不住第一条 reasoning 块的那一跳**：一旦首块选英文，整条 session 后续全部锁英文（与 `thinking-anchor.mjs` 头注释 2026-09-30 那批 943 session 的实测一致：首块英文主导者后续每块中位数停在 0.00–0.01）。

另需修正头注释里「110+ 条锚点后 CJK 归零」的剂量曲线：c6ac9bb3 有 391 条锚点仍 385/385 全中文，说明当时那条曲线的自变量不是剂量。

## 结论二：`pruneHistory` 是死代码，锚点每步净增一条

`thinking-anchor.mjs:165` 声称「先删掉此前注入的全部锚点，再追加唯一一条」，但删除操作作用在 `decision.messages` 上，而该数组里没有历史锚点：

- `dsh-agent-loop/lib/index.js:909`：`agent/pre-step` waterfall 入参是 `messages: claimed`，`claimed = this.inbox.claim(target, position.turn)`，只有本步新 claim 的消息与 runtime context，历史 transcript 不在其中。
- `dsh-agent-loop/lib/index.js:1067-1072`：`decision.messages` 逐条 `this.session.append("user/message", message, { surfaceOp: "append" })` —— 只增不删。

可对上两个观测：session log 中锚点数 ≈ 步数（24 / 26 / 117 / 391 / 472）；以及当步上下文里锚点从第 17 条起一条条累积、每步都可见。

代价：每条约 130 token，391 步的会话 ≈ 50K token 常驻，且每步 prefill 重发同文本。

**真修点**：在能拿到完整 request messages 的层做过滤，即 `agent/request` waterfall（`dsh-agent-loop/lib/index.js:1191`），或让 session 支持 supersede/删除 op。该改动位于 asar 内的 `dsh-agent-loop`，会被升级覆盖，须走 asar-guard / patch 流程。

## 方案 A（用户选定并已执行）：锚点文本加首块条款

`ANCHOR_TEXT.zh` 增加一行：

```
第一块也必须中文：任务是英文文档 / 英文代码 / 英文交接报告时，照样用中文思考。
```

`en` 侧对称增加：`The very first block must be English too — even when the task text is Chinese.`

机制未改：不加状态、不加分支，仅改文本，每步多 24 个字。头注释同时补两段：首块条款的实测依据（19/20 vs cb38360a），以及 `pruneHistory` 死代码真相与真修点，并标注「与本文件上文『去重』一节冲突，以这段为准」，防止后来者被原注释误导。

验证与双机一致性：

| | 侧 | size | md5 |
|---|---|---|---|
| Windows | 新 | 12596 | `09d97e5fff8457cfc190d4185dc574fe` |
| Linux | 新 | 12596 | `09d97e5fff8457cfc190d4185dc574fe` |

两侧均留备份 `thinking-anchor.mjs.bak-20261123-pre-firstblock`（Windows 侧 10800 字节原版）。Linux 原来是 01:31 的旧 10800 版本，直接 scp 覆盖，未等 `sync_dsh.py` 去猜（纯并集同步不传播删除、size 相同即判 same，存在回填风险）。

## 关键限制：preset 是 ESM import，不热加载

改完后继续走三步（`probe-step-after-edit`），每步注入的锚点仍是旧三行 —— 进程内模块缓存不重读文件。因此**必须重启 dsh** 才生效：Windows 托盘退出重开；Linux `dsh web`（:3081）同样重启。

## 验收方法（重启后）

开一个新会话，首问故意贴一段英文技术文档（如全英文 commit message + 一段 C 代码），然后跑：

```
python ~/.dsh/.learn/run/survey.py
```

新会话行 `first` 应 > 0.3。若仍掉到 0.15 档，说明首块条款压不住 v4.1-flash「英文技术语境 → 英文思考」的先验，下一个动作是 C（锚点带步号 / 带任务语言抽样），而不是继续加长文本 —— 加长对首块这一跳没有额外杠杆。

诊断脚本：`~/.dsh/.learn/run/survey.py`（全会话统计）、`~/.dsh/.learn/run/route.py`（单会话首块与路由）。

## 未完成 / 下一步

B：`agent/request` 层消息改写。一次解决两件事 —— 锚点不再永久累积（391 步会话省 ~50K token），以及首块注入可以有「最多两遍、不同措辞」的手段，而非重复同一段话。这是同类病的通药：任何「贴尾注入」插件（锚点、设备上下文、git-context）现在都只增不减。

## 相关文档

- `9cd9e6d8-d357-4ff4-84cd-332cebc040e3` — pre-step 注入者 prepend 抢占规则与 7 个注入者审计（thinking-anchor 被 plan-anchor 挤走事故）
- `9b045665-f20c-44ea-9f1b-f16d6e018350` — reasoning 语言分布度量审计：口径、脚本与被撤回的因果结论
