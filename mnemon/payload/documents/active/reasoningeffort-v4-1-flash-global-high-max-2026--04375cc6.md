---
id: "04375cc6-80b5-433a-97c5-f81e861cb7f3"
title: "reasoningEffort 真实档位与 v4.1-flash 选型结论：global high + 审查轮单点 max（2026-11-19）"
description: "2026-11-19 关于 dsh learn 通道 effort 档位的查证结论：上游原生只有 low/high/max（medium→high、xhigh→max 为客户端别名）、effort 实为 system-prompt 标量而非算力预算、v4-pro 已被 V4.1 Flash 取代的社区证据、切 model 不清 effort 会静默回默认的本机代码事实，以及「全局 high、审查轮单点 max」的落点。"
status: "active"
created_at: "2026-11-19T15:37:58.105Z"
updated_at: "2026-11-19T15:37:58.105Z"
content_hash: "20313db47afab92d90c55844552406da701af7c3e29045a5e904388e804c509f"
source_paths:
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/PLAN.d"
session_ids:
  - "52ed08e6-6cbe-4986-9e34-6203309c4216"
memory_body_ids:
  []
---

# reasoningEffort 档位查证与 v4.1-flash 选型结论（2026-11-19）

起因：确认 learn 通道（讲解文档 / 定理推导 / 历史坐标）该用哪档 effort；随后追问「成本不敏感是否上 max」「换成 v4-pro 结论是否一致」。
本节按置信度分层：**本机代码/配置**为高置信，**社区一手记录**为中低置信，标注了来源，不要当官方承诺使用。

## 结论（可直接执行）

1. 全局保持 `v4.1-flash + reasoningEffort: high`，**不改**。
2. 成本不敏感时，把预算花在**派一个 max 档审查 agent** 上（生成 high → 审查 max），而不是全局拉 max。
3. 切 model/provider 时，`agentOptions` 必须**同时显式写 `reasoningEffort`**，否则会被静默清掉。
4. 事实类（年代、定理归属、教材章号）交给 `web_search`/社区查证，effort 对此边际收益为零。
5. 判断旋钮真实粒度：官方文档 → 上游 repo issue → 本地适配，**不要读本地 yaml 枚举就下结论**。

## 本机配置事实（高置信）

- `~/.dsh/profiles/desktop/cordis.patch.yml` 的 `agent-default-model`（约 :1395-1402）：`provider: commandcode-goat`、`model: deepseek/deepseek-v4.1-flash`、`reasoningEffort: high`。
- `preset-learn`（同文件 ~:840 起）整段只有 plugins，**没有 `agentOptions`**，因此学习通道完全继承全局的 flash + high。
- 客户端注册表给 v4.1-flash 列了 `off/low/medium/high/max` 五档（无 xhigh）；v4-pro 列六档。**这是 dsh 侧注册表，不等于上游 API 能力面。**

## 上游档位（中置信，多源一致）

- DeepSeek 官方思考模式文档只承认 `low / high / max` 三个 `reasoning_effort` 值，另有 `thinking: {type: enabled/disabled}` 开关；默认开启且默认 high。
- `medium` 与 `xhigh` 是客户端为兼容其他 provider 注册的别名：多份社区记录称 `medium → high`、`xhigh → max` 被静默映射（opencodex devlog #1057、hermes-agent issue #140686、chatbox reasoning-control.md、deepseek-go example）。这些不是官方文档，遇到实际计费/行为差异需复核。
- 因此对 v4.1-flash 而言，`medium` 买不到比 high 更多的东西，`low` 会把「定理一步步推」压成套话。

## 机制修正：effort 是 prompt 标量，不是算力预算（低-中置信）

来源：HF `DeepSeek-V4.1-Flash-1017` discussions/4 称 chat template 把 `reasoning_effort` 变成一行 system prompt 数值，`{low:50, medium:62, high:75, max:100}`，未设置时默认 high(75)；另有 orcarouter 文章称模型按 1–100 连续标量训练，非 token cap。

推论（比「档位越高越聪明」更准确）：
- effort 影响**开写之前的内部草稿/自我检查/反例构造**，不影响长文正文生成阶段的注意力，因此长文档 high→max **未必更好**，只是更贵。
- 它不能让模型记住权重里没有的事实；也不能跨轮累积思考——要累积必须落盘（`.learn/gaps.md`、文档本体、memory）。
- high 已有「自行把简单请求升级成复杂排查」的副作用案例（HF discussions/29），所以防啰嗦要在 high 就管。

## v4-pro 前提已塌（中低置信，三条独立社区证据）

- v4-pro 自 2026-09-14 起被路由到 V4.1 Flash（arganzheng 笔记，2026-10-01）。
- cc-switch provider preset 自 2026-10-25 起不再列 v4-pro，理由「贵且效果不如 Flash」。
- uni-app uni-agent 文档称 V4.1 Flash「能力全面超越 V4 pro」。
结论：**换 v4-pro 不是升级方向**，可能原地（同一权重）或更贵更慢。该判断依赖社区记录，未做实测（用户明确要求不跑昂贵实验）。

## 本机代码事实：切路由会清空 effort（高置信）

`node_modules/@deepseek-ai/dsh-subagent/lib/index.js` 的 `resolveChildAgentOptions`（约 :315-331）：

```js
if ((resolved.provider !== parentProvider || resolved.model !== parentModel)
    && requested?.reasoningEffort === void 0) delete resolved.reasoningEffort;
```

注释（:307-309）说明：换路由未指定 effort 时，清掉父级 route-owned effort，让新模型用自身默认档。**后果：切模型后落到哪档不可知，必须显式写。**

## 为什么「审查轮」是 max 唯一真正赚钱的地方

生成时模型顺着已知结论写，容易省略引理（「显然」「由维数公式可得」）；审查时要求从零重推每个证明、指出跳步/未声明引理/编造反例，才是 effort 对应的搜索型任务。成本只有生成侧的一半左右（一轮 high + 一轮 max）。
补充质检手段：同一文档跑两遍 diff，**只出现一次、第二遍消失的段落**多为低复现幻觉。

## 不要买的东西

- 全局 max：让所有「解释一下 eigenvalue」都付搜索成本，而收益只按任务出现。
- 用 effort 替代查证：配置枚举虚标、model 名称被路由，都是 effort 治不了的。
- 用「档位更多 = 选择更细」做推理：本地 yaml 是客户端注册表，不是上游 API surface。

## 相关文档

- `ec0db3f5-519d-4a46-a6f3-c290def38c89`：reasoningEfforts 实测重建与 profile 改写方法（probe / `dsh --dump-config` 校验）。
- `8f433f98-dfa5-46f4-a8a6-1b9a3810bdc2`：maxTokens 393216 硬顶与逐 model 校正；其中「客户端注册档位 vs 模型 catalog 档位是两个层面」与本文同一教训。
