---
id: "45917384-f964-4658-a162-98ea335daeb9"
title: "dsh agent preset 自建 headless lab 验证回路（2026-11-15）：patch 改已有 row 的 config 不生效、persona 注入获证、subagent 不继承 preset"
description: "不打断用户 live 实例、用 `dsh --profile headless --patch` 起一次性会话验证 agent preset 的可复用回路：overlay 提取方式、headless 缺 agent-preset-registry 的 pending 坑、persona 注入的两个一字不差 marker 证据、`insert` 生效而改已有 row config 不生效的机制结论与 subagent 101 工具无解边界。"
status: "active"
created_at: "2026-11-14T19:17:44.024Z"
updated_at: "2026-11-14T19:17:44.024Z"
content_hash: "f83a36c4e5764967c1327349ea1015dc0eec39d4df12f6dda4f116e84ae3e064"
source_paths:
  - ".dsh/.lab/learn-lab.patch.yml"
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/.agent-presets/anchored-standard"
  - ".dsh/PLAN.d/dsh-learn-preset/archive.md"
  - "dsh-web-app/cordis.patch.yml"
session_ids:
  - "0f9fae54-66ad-49bc-b730-eb7776780c1e"
memory_body_ids:
  []
---

# dsh agent preset 自建 headless lab 验证回路（2026-11-15）

配套背景（learn preset 的构建流程、分批减法、persona 替换、preset 静默消失成因、回滚路径）见文档 `dd11fb13-3957-4f79-bf31-6aa5dd332cd3`，此处不重复，只记录**验证方法论**与当日新增的机制结论。

## 为什么需要这个回路

learn preset 的 persona 只在**会话创建时**注入。改动后若想验证，原做法是让用户手动重启、新建会话、贴回复——一轮至少几分钟，且频繁重启会打断用户正在用的 desktop/web 实例。回路的目标是：**agent 自己能在不碰 live 实例的前提下跑完整验证闭环**。

## 回路搭法

```bash
dsh --profile headless --patch ~/.dsh/.lab/learn-lab.patch.yml "紧集为什么必须是闭且有界的"
```

- `--profile headless`：一次性会话，一问一答后退出，不占端口、不动用户的 Electron 进程。
- `--patch <overlay>`：在 profile 层之上叠加一层 patch，只影响这一次进程。
- overlay 文件 `~/.dsh/.lab/learn-lab.patch.yml` **由 desktop patch 程序化提取**，不是手抄：每次改完 `~/.dsh/profiles/desktop/cordis.patch.yml` 就重新生成（25 rows 阶段 35087 bytes，第 4 批减法后 27077 bytes）。这样 lab 测的永远是 desktop 的当前状态，避免"测的和用的不是同一份配置"。

### 为什么不放 /tmp

首版试图写 `/tmp/learn-lab.patch.yml`，在 Windows + Git Bash 下直接 `PermissionError: [Errno 13]`（`\tmp\` 被解析到非可写位置）。改用 `~/.dsh/.lab/` 后正常。跨平台脚本里凡是落盘临时文件，一律落在 `$DSH_HOME` 下，不要赌 `/tmp`。

### 坑：headless 没有 agent-preset-registry

直接加 `preset-learn` 条目会静默不激活：

```
dsh: warning: 1 entry did not activate
preset-learn (@deepseek-ai/dsh-agent-preset): pending (waiting for service: agentPresets)
```

headless profile 里没有 preset 选择注册表，preset 只是在"等服务"。必须在 overlay 末尾补一条 `agent-preset-registry` insert（并把 `default` 指向 `learn`），才会被真正挂上。这条对任何"用 `--patch` 临时挂 preset"的场景都成立。

## 实测证据：persona 确实进了 prompt

同一个问题「紧集为什么必须是闭且有界的？」用 25 rows 版本跑 headless，输出开头出现两个**一字不差**的 marker：

1. `## 先把问题拆成能独立想的三问` —— 来自 persona 的「标准回复骨架」第一行。
2. `（有一个更一般的设定里这两件事会分开，你现在不需要。）` —— 铁律 35 的出口语。模型当时确实想到了一般拓扑空间这条一般化路径，但按规则只给了"你现在不需要"，没给名字、没给定义。

对照基线是同一问题在 anchored 人设下的输出：直接开讲（拆误前提、有界/闭各管一个齿轮、二分法六步、ℓ² 无限维失效、极值定理与 SAT compactness），**通篇没有一句要求用户先自己推**，也没有"拆成三问"这种开场。两种人设产出形状明显不同，说明差异来自 persona 而非模型波动。

判定原则：用人设里**能逐字引用**的句子当 marker（骨架首行、铁律出口语），不要用"语气像不像"来判——后者无法证伪。

## 机制结论：`insert` 生效，改已有 row 的 config 不生效

两次"改了没反应"指向同一规律：

| 改动形式 | 结果 |
|---|---|
| `- insert:` 新增一个条目（如 `preset-learn`） | **生效**，preset 出现在列表里 |
| 给已有 row 追加 `config` 字段（如给 `tool-subagent` 加 `agentPreset`） | **不生效** |

证据：patch 里 `tool-subagent` 的配置经 dsh 同款 js-yaml（带 `!!js` 标签扩展）解析确认存在：

```yaml
{"provider":"spawn","toolName":"subagent","backgroundMode":"continuable",
 "agentPreset":"anchored-standard",
 "allowedAgentPresets":["anchored-standard","learn"]}
```

但实派的 subagent session header 里 **没有 `agentPreset` 字段**：

```json
{"version":3,"mode":"continuable","provider":"spawn",
 "agentProvider":"commandcode-goat","agentModel":"deepseek/deepseek-v4.1-flash",
 "agentReasoningEffort":"high"}
tools = 101
```

推论：user layer 对已存在 row 的 `config` 不是深度 merge，只有 insert 新条目才被采纳。

**边界（明确无解的部分）**：因此 subagent 无法继承 learn preset，101 工具的问题在当前 patch 层无解，除非改 host 层。同理，本会话是 anchored 开的，无论怎么派 subagent 都拿不到 learn 人设。

**待验证的同源假设**：patch 里也改过 `session-title-llm` 的 `maxOutputTokens`，查它实际发送的值是不是 512，可独立复核上面这条规律——若也是原值，则"改已有 row config 全部无效"成立。

## headless 的方法学局限

headless 是单轮：铁律 34（开场要求用户"给我十分钟自己推"）降级成"把问题拆成三问让你自己想"，测不出多轮会话里显式的"先别要答案"。这类**依赖第二轮**的行为只能在真实 web 会话里验，此时应直接请用户在 UI 新建会话并只贴第一句。

## 当日验收状态

- 第 4 批减法后：`desktop | plugins 22`、`web | plugins 23`，删掉 `tool-goal` / `planning` / `host-log-tee` 后重跑 lab **仍正常**（preset 挂上、persona 生效）。
- 建议在此停手：`skill-search` + `skill-filesystem` 是加载 `learn-translate` 的通道，`memory-reasonix` 管卡点记忆，`thinking-anchor` 管中文思维链，`stall-guard` 防卡死——再删是为删而删。
- 唯一有理论风险的删除是 `tool-bootstrap`：`dev-tool-search` 原本靠它管 resident set，删后应退化为"全部工具一直可见"，工具面变大但不影响使用。
- 学习人设当前有三条路，可靠性递减：`/learn-translate` skill（文件读取，不吃 preset 缓存）> learn preset（本轮回路已验 persona 注入）> 会话内口头约定（不可靠）。

## 涉及文件

- `~/.dsh/profiles/desktop/cordis.patch.yml`、`~/.dsh/profiles/web/cordis.patch.yml`
- `~/.dsh/.lab/learn-lab.patch.yml`（每次从 desktop patch 重新提取）
- `~/.dsh/.agent-presets/anchored-standard/*.mjs`（`tool-bootstrap` / `dev-tool-search` / `skill-search` / `memory` / `custom-bash`）
- `~/.dsh/PLAN.d/dsh-learn-preset/archive.md`（本轮结论归档）
- `dsh-web-app/cordis.patch.yml`（host plane 里 subagent registry 常驻的注释与 `tool-subagent*` disabled 段）
- 回滚：`cp ~/.dsh/profiles/{desktop,web}/cordis.patch.yml.bak-0232-pre-sub1 <对应 patch>`
