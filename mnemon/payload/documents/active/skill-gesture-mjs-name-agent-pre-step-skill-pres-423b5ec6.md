---
id: "423b5ec6-e915-4a1e-9b0f-6ea1d24f2331"
title: "skill-gesture.mjs 实现交接：用户输入 /name 时在 agent/pre-step 确定性注入 skill 正文（preset 插件、两轴语义、双 profile 挂载与重启验收）"
description: "2026-11-17 完成的 skill-gesture 插件实现交接：在 ~/.dsh/.agent-presets/anchored-standard/skill-gesture.mjs 用 agent/pre-step 改写 decision.messages，使 `/name` 手势与用户消息同批注入 skill 正文；含 context-gate allowKinds 约束、user-invocable 与 disable-model-invocation 两轴区分、40 断言自测、web/desktop 各 2 处挂载、重启生效与回滚步骤，及 skills.get 在 pre-step 未实证这一遗留点。"
status: "active"
created_at: "2026-11-17T10:06:52.077Z"
updated_at: "2026-11-17T10:06:52.077Z"
content_hash: "e7a5678aeb0ece710dd21d96e666bcea556f1f45a697c39c4b70f3aa3009b2ee"
source_paths:
  - ".dsh/.agent-presets/anchored-standard/skill-gesture.mjs"
  - ".dsh/.learn/run/skill-gesture.test.mjs"
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/profiles/desktop/cordis.patch.yml"
session_ids:
  - "4df5bfdc-dcf7-41d7-ba6b-dbe1e1d330a5"
memory_body_ids:
  []
---

# skill-gesture：`/name` 手势确定性注入 skill 正文

2026-11-17 完成（web + desktop 双 profile 已挂载，等重启实测）。目标：用户在新会话里打 `/compress`，模型第一句就按该 SKILL.md 执行，而不是先反问「你想让我做什么」——即注入不能依赖模型自己调 `skill_load`。

## 核心实现选择（三条，均有 asar 源码依据）

1. **走 `agent/pre-step` 改 `decision.messages`，不用 `agent.inject`。**
   `agent.inject` 进的是 next-step inbox，正文会晚一个 request 到，模型仍会先答一版没读 skill 的回复。只有 pre-step 能让注入正文与用户这条消息**同批采样**。
2. **`source.kind = 'skill-invocation'`，`form = 'instructions'`。**
   这是 dsh 原生 `SkillInvocationSource`，与 `skill_load` 的注入逐字一致。更硬的理由：preset 首行的 `context-gate` 写了 `allowKinds: [skill-invocation]`，**其它 kind 在未晋升会话里会被整段剥掉**，插件会「看起来生效而实际什么都没到」。
3. **用 `ctx.skills.get()` 解析名字，而不是靠正则猜。**
   返回 `undefined` 即说明不是技能名，`/usr/bin`、`C:/Users/27063`、`6.042J/mit`、`and/or` 自然被消化，无需维护名字索引。registry 抛错时进 catch 原样放行，不吞用户消息。

## 模块形状（`skill-gesture.mjs`，229 行，含全程 WHY 注释）

- `export const name = 'skill-gesture'`；`export const inject = ['skills']`（registry 必须先存在，pre-step 监听才能解析名字）。
- `gesturesOf(message, position = 'any')`：抽一条消息里全部 `/name` token，按首次出现顺序去重。
  - 边界故意收紧：前一个字符须为行首/空白/左括号，后一个字符须为行尾/空白/右括号/标点，避免把路径与 `and/or` 当手势（假阳性会白注入一份正文且用户看不出原因）。
  - 同时识别全角 `／`（U+FF0F），中文输入法下容易打出。
- `extractSkillBody(skill)` / `buildInjection(skillName, body, id)`：拼注入块。
- `apply(ctx, config)`（约 143 行）注册 `ctx.on('agent/pre-step', …)`（约 154–155 行）。
- `config` 开关：`position: 'any' | 'edge'`（`edge` 只认首/尾 token，对应用户「信息开始或者结尾输入」的说法）、`skills: [名字…]` 白名单、`enabled: false` 整体关闭而不删 row。

## 两轴语义（用户原 SKILL.md frontmatter 的混淆点）

- `user-invocable: false` → **挡**手势注入。
- `disable-model-invocation: false` → **不挡**：该轴只表示「模型也可以自己调」，与用户手势无关。
原文件那句 `disable-model-invocation: false` 把两条轴混成了一句话，不表示「用户打了就注入」。

## 挂载点（4 处，每个 profile 两个 preset 段）

| profile | 行号 |
|---|---|
| web | `cordis.patch.yml:538`、`:1106` |
| desktop | `cordis.patch.yml:608`、`:1186` |

row 形状：`- id: skill-gesture` / `name: ../../.agent-presets/anchored-standard/skill-gesture.mjs`，紧跟 `skill-search` 之后、`memory-reasonix` 之前。备份：`cordis.patch.yml.bak-20261117-pre-skill-gesture`（两个 profile 各一份）。

## 证据

```
$ node ~/.dsh/.learn/run/skill-gesture.test.mjs
skill-gesture: 40 assertions passed, 0 failed

$ dsh --profile web --dump-config | grep -n skill-gesture
2355:      - id: skill-gesture
2356:        name: ../../.agent-presets/anchored-standard/skill-gesture.mjs
2738:      - id: skill-gesture
2739:        name: ../../.agent-presets/anchored-standard/skill-gesture.mjs
```

刻意拉红过的断言：`路径 /usr/bin/env`、`6.042J/mit`、`and/or` → 无手势；`（/compress）`、全角 `／compress`、行尾 `上下文满了 /compress` → 有手势；`user-invocable: false` 挡而 `disable-model-invocation: false` 不挡；registry 抛错原样放行。另有 `dispatch` 透传用例。自测文件 `.dsh/.learn/run/skill-gesture.test.mjs`（201 行）。

## 生效与验收

`.mjs` 不参与 HMR，**必须重启 dsh**。重启后：

1. `grep -i "skill-gesture" ~/.dsh/logs/host-stdio.log | tail` 无报错 → 加载成功。
2. 在**新会话**发 `/compress`：模型第一句应直接按 SKILL.md 走（解锁 compress 工具 → `acp_status` → 压缩）。

## 遗留未验证

`ctx.skills.get()` 在 **pre-step** 阶段是否可用没有实证——`skill_search`/`skill_load` 是在 tool execute 里调用的，时机不同。失败模式安全：进 catch → 不注入、原样放行、用户上下文不丢，只在 `host-stdio.log` 留错。所以上面第 1 步 grep 是真判据，不是走流程。

## 已知副作用与回滚

- 默认 `position: 'any'`，讨论机制本身会触发注入（例如在对话里写「我打 /compress 没反应」会注入 compress 全文，多几 K token）。嫌吵就改 `position: edge`。
- 回滚是整体的：删 4 处 row，或恢复两个 `.bak-20261117-pre-skill-gesture`；机制对所有 skill 同形状，不会留半截。

## 关联

同一 preset 下的既有插件交接见 `7ffee013`（plan-anchor.mjs，同样走 `agent/pre-step` 的 pre-step 改注入模式，可对照其注册顺序语义与验收清单写法）。
