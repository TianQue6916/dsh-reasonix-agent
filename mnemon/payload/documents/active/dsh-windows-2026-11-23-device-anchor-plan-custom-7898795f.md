---
id: "7898795f-0e50-471b-862d-748f6ad24cd8"
title: "DSH 提示注入频率纪律与 Windows 静默执行（2026-11-23：device-anchor 位置刷新 / plan 骨架指针 / custom-bash window:hidden）"
description: "2026-11-23 改造交接：为什么跨会话事实要「位置刷新」而不是每步重投、plan 骨架只放 2 行指针的理由、win32 上 bash 黑框的根因与 window:'hidden' 修法、各注入通道的频率全貌、三种文件的生效边界与双机同步验收方法。"
status: "active"
created_at: "2026-11-23T10:56:02.946Z"
updated_at: "2026-11-23T10:56:02.946Z"
content_hash: "76f6b4c8610a93d78f6f980978831ae82bb4de6aaf624df65079aa6decec89e3"
source_paths:
  - ".agent-presets/anchored-standard/device-context.mjs"
  - ".agent-presets/anchored-standard/plan-anchor.mjs"
  - ".agent-presets/anchored-standard/custom-bash.mjs"
  - ".agent-presets/anchored-standard/subagent-language.mjs"
  - "profiles/web/cordis.patch.yml"
  - "docs/specs/per-step-injection-and-silent-exec-2026-11-23.md"
session_ids:
  - "e0362f02-209e-4875-9faa-2e94c88b85f6"
memory_body_ids:
  []
---

# DSH 提示注入频率纪律与 Windows 静默执行（2026-11-23）

承前：`plan-anchor.mjs` 的原始实现交接见文档 `7ffee013-e0cd-425c-9209-1bce9cc84239`；per-step 重注入对 token 成本的影响见文档 `55267ea6-81b5-4f7f-8ed6-5ef7298db369`。本文只记 2026-11-23 这一轮新增的决策与判据。

需求侧规格文档（本文的实现对应物）：`docs/specs/per-step-injection-and-silent-exec-2026-11-23.md`（N1–N6 六条需求 + 验收命令 + 生效边界 + 已知权衡）。

## 1. 问题的真实形态

`system-prompt/assemble` 只在会话开头组装一次；之后无论跑多少步，那些「跨会话恒定的事实」（本机 id、对端 ssh 别名、双机各一份的纪律）都不会再出现在尾部。上下文一长，它们就从注意力窗口里滑走 —— 模型开始只看得到最近几十条消息。

反面方案是每步重投全文（2.5K tokens 级别），代价太高，且会制造与 system prompt 重复的第三份文本（惩罚并非零）。2026-11-23 的判据是：**恒定事实要「每步可见」，但不「每步重投」，用位置刷新实现。**

## 2. 三条改动与根因

### 2.1 device-context.mjs — `<device-anchor>` 位置刷新

- 在 `agent/pre-step` 里新增 `<device-anchor>` 块（247–257 chars 的精简版设备摘要）。
- `STEP_REFRESH_GAP = 20`：只在它滑出最近 20 条消息之后才 append 回尾部，否则不注入。
- 单测（30 步模拟）：refreshes=3，同一时刻 own 块恒为 1（不叠加、不重复）。
- 为什么用「位置」而不是「步数」：滑出窗口才需要刷新；按步数刷会在事实仍可见时白付 token。

### 2.2 plan-anchor.mjs — 会话骨架加 2 行「环境（系统段）」

`sessionTemplate()` 现在每个新会话的 `plans/<sessionId>.md` 自动带：

```
- **环境（系统段，勿删勿改）**：本机 = Windows 天阙九泉（win-jiuquan）；对端 = Linux TianQue，`ssh tianque`。
- 不显式 ssh 的动作都算在**本机**执行；文件系统 / 进程 / 包两边各一份，改动要双机各做一次。
```

**为什么只放指针、不放全文**（三个都是硬限制，不是偏好）：

1. **这个文件是模型的工作产物**，会随 `write` 被改写；固定段塞进去，下次模型重写就可能悄悄删掉，且删了没人知道 —— 等于把必须由代码保证的约束交给模型自律。
2. **`head=30` 行硬截断**：全文会挤掉「已完成 / 下一步」，而那才是用户真正要读的部分。
3. **第三份重复**：system prompt 已有全文，再进 plan 就是第三份。

分工因此是：system prompt 放完整拓扑与纪律（开场一次）；会话骨架放 2 行指针（每步重注入）；`<device-anchor>` 放 ~250 字摘要（代码保证刷新，模型改不掉）。

### 2.3 custom-bash.mjs — `window: 'hidden'` 消掉 Windows 黑框

- 现象：Windows 上每条命令都先闪一个 conhost 黑框。
- 链路：win32 上 `bash` 工具不是内置 PTY shell，而是 `custom-bash.mjs`（`profiles/web/cordis.patch.yml` 中 `persistent-shell` 在 win32 上 disabled —— DSH 的 PTY 后端只支持 linux/darwin；`custom-bash` 反过来只在 win32 启用，二者平台互斥地占同一个 `bash` 名字）。
- 根因：`ctx.subprocess.spawn` 支持 `window` 选项，runner 直接映射为 Node 的 `windowsHide`（从 `app.asar` 取到的原文：`windowsHide: window === "hidden"`）。不传 `window` 就用默认值（会建窗口）。
- 修法：`spawnOnce()` 里加 `window: 'hidden'`。`'hidden'` 在 linux/darwin 是空操作，Linux 侧 PTY 路径本就不建窗口。
- **未验证项**：黑框是否真的不再出现，需用户在**新会话**里看一眼才算闭环（`.mjs` 改动在进程启动时 import 后即固化）。

## 3. 注入通道全貌（改提示词前先看这张表）

| 块 | 机制 | 频率 |
|---|---|---|
| `plan-anchor` | `agent/pre-step` | 每步（head 30 行） |
| `device-anchor` | `agent/pre-step` | 位置刷新，`STEP_REFRESH_GAP=20` |
| `thinking-anchor` | `agent/pre-step` | 每步 |
| `git-context` | `agent/pre-step` | 每步 |
| `session-age-warn` | `agent/pre-step` | 触发式 |
| `concurrency-discipline` | 冷却注入 | 每 N 步 |
| `context-gate` | `pre-step` + `system-prompt/assemble` | 首轮 |
| `subagent-language` | `system-prompt/assemble` | **只一次**（目前唯一仍停在「一次」的提示块，是否改成刷新待定） |

纪律：每个提示块的文件头必须写明 hook 名 + 注入频率；答不出频率的不许上线。

## 4. 生效边界（三种文件，三种时机）

| 改动对象 | 何时生效 | 本会话立即生效？ |
|---|---|---|
| `plans/<sessionId>.md` | 每步现读（`readPlan()` 每步调用，不缓存） | 是 |
| `.agent-presets/**/*.mjs` | 新会话（Node import 缓存） | 否 |
| `profiles/*/cordis.patch.yml` | 重启 dsh 进程 | 否 |

推论：`dsh headless` 不加载 anchored-standard 插件行，端到端验证只能在新会话里做。

## 5. 双机同步与验收

- 改了 preset 必须双机各一份：Windows 侧写文件 → `scp` 到 `/home/tianque/.dsh/<path>` → 两侧 `md5sum` 比对 + 两侧 `node --check`。
- 可复制的验收手段：30 步模拟单测（device-context 的 refreshes/own 计数）；临时 `DSH_HOME` 真跑 `ensureSessionPlan()` 生成骨架（不要照抄模板）；真会话里数注入次数；双机 md5 对照。
- **待人工确认**（助手自证不了）：新会话里命令黑框是否消失；新会话 plan 文件开头是否自带「环境（系统段）」两行。

## 6. 已知权衡 / 未闭环

- `STEP_REFRESH_GAP=20` 是拍出来的数，未做标定（20 条消息 ≈ 多少尾部距离、在长会话里是否够），需要真实会话数据再调。
- `subagent-language` 仍是「只注入一次」，与 N1 的精神不一致，待用户拍是否改为位置刷新。
- 骨架里的 2 行指针若被模型删除，不会报警；目前只在注释里写「勿删勿改」，没有代码级守卫。
