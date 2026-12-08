---
id: "63fb4b7c-cd18-4d64-b4d4-ab72cc79f928"
title: "给 subagent 开启 modelSelectionSettings（自选 provider/model/reasoning_effort）：双 profile 改法、生效条件与四象限"
description: "2026-11-21 会话：为 tool-subagent 开启 modelSelectionSettings（白名单仅 commandcode-goat/deepseek-v4.1-flash），desktop 与 web 两个 profile 的 patch 位置、web 可 dump / desktop 只能 YAML 校验的证据差异、必须重启 Electron 且只能新会话生效（firstLiveSeq===0），以及 fork 未开、换路由丢 effort、白名单单路由三条边界。"
status: "active"
created_at: "2026-11-20T23:10:58.940Z"
updated_at: "2026-11-20T23:10:58.940Z"
content_hash: "3057f4a9fb23b20e1a8f9acc4fba0393a1e12b959f080408a1fb2c7c6731deea"
source_paths:
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/profiles/web/cordis.patch.yml"
  - "dsh/node_modules/@deepseek-ai/dsh-tool-subagent/lib/index.js"
  - "dsh/node_modules/@deepseek-ai/dsh-desktop-host/lib/index.js"
session_ids:
  - "11465aa7-4991-48ff-940d-18e01200a227"
memory_body_ids:
  []
---

# 背景

目标：让 `subagent` 调用能显式指定 `provider` / `model` / `reasoning_effort`（原先只有 cwd/description/prompt/agent_preset）。

**首要前提（易错）**：用户当前这个 GUI 不是 `web` profile，而是 **desktop** profile —— `DeepSeek Harness.exe` 拉起 `dsh-desktop-host`，监听 127.0.0.1:4199/4200；`web` profile 是 3080 那个入口。只改 `profiles/web` 对桌面 GUI 完全无效，两个入口都要改。

# 改动

两个文件同样的四处：

- `C:\Users\27063\.dsh\profiles\desktop\cordis.patch.yml`（:769、:1318 两处 preset 内的 tool-subagent 加 `modelSelectionSettings: true`；:1412 新增/覆盖 `subagent-model-selection-settings`）
- `C:\Users\27063\.dsh\profiles\web\cordis.patch.yml`（对应 :703、:1242、:1333）

```yaml
- id: subagent-model-selection-settings
  name: '@deepseek-ai/dsh-tool-subagent/model-selection-settings'
  config:
    enabled: true
    allowedModels:
      - provider: commandcode-goat
        model: deepseek/deepseek-v4.1-flash
```

要点：patch 是**覆盖** base 中同名 id，不是注册第二个 settings 服务（重复注册会抛 `ctx.get("subagentModelSelection")` 冲突）。备份 `cordis.patch.yml.bak-20261121-07xx-pre-subagent-effort`，另有 auto-commit `f888986e auto(preset)` 可回滚。

# 验证方式（两 profile 不对称）

- web：`dsh` 能 dump 完整配置，`exit=0`，`modelSelectionSettings` 命中 5 处，`subagent-model-selection-settings` 只有一条（证实是覆盖而非重复注册）。
- desktop：`dsh` 直接拒绝 —— `error: profile "desktop" is managed exclusively by the Electron application`，无法 dump。改用 YAML + 结构校验：解析前放行 `tag:yaml.org,2002:js`，然后遍历 `config/plugins` 计数。结果两 profile 同构（各 3 条：两处 `modelSelectionSettings=True` + 一条 settings），故 web 能过的结构 desktop 也会过。

# 生效条件（两条，缺一不生效）

1. **必须重启 Electron**：`dsh-desktop-host/lib/index.js:233` 传的是 `patchFiles: []`，没有 patch 热重载路径；关窗重开才会重读。
2. **必须开新会话，恢复旧会话无用**：`@deepseek-ai/dsh-tool-subagent/lib/index.js:544-553` 里只有 `freshSession = target.firstLiveSeq === 0 && eventAt(0)?.type !== "session/end-seed"` 为真时才读 settings；读到的策略以 `subagent/model-selection-policy` 事件写进该会话并从此固定，子会话从父会话继承。

# 生效后的形态

工具 schema 增加 `provider` / `model` / `reasoning_effort`，并多出 `list_subagent_models`（先查 effort id 再传，effort 由 adapter 拥有、不能猜；对 `commandcode-goat/deepseek/deepseek-v4.1-flash` 实际输出 low/medium/high(default)/max）。

# 三条边界

1. 白名单只有一条路由：换别的模型必须先加进 `allowedModels`，否则 `assertAllowedModelSelection` 抛 `child LLM route "x/y" is not allowed for this Session`。
2. `subagent_fork` 未开：fork 的价值是复制前缀与父请求逐字节相同以复用 KV cache，换 effort 即破坏复用；要开是同一行 YAML，代价是每次 fork 重新 prefill 继承的历史。
3. 只给路由不给 effort 会把继承的 effort 删掉：`dsh-subagent/lib/index.js:329` —— 换 provider/model 且 `requested?.reasoningEffort === undefined` 时 `delete resolved.reasoningEffort`，即回落到新模型默认强度，不会把父级的 `high` 硬套上去。

# 概念收口

`agentPreset`（决定子 agent 组成：工具、persona、上下文继承方式）与 `modelSelectionSettings`（能否自选路由）正交，组合出四种委派形态：spawn+自选、spawn+固定、fork+固定已解锁，**fork+自选**因 cache 复用理由留空 —— 也解释了 `workflow` 的 `agent()` 为何只暴露 provider/model 而把 effort 留给 adapter 预检。

# 相关

- 45917384-f964-4658-a162-98ea335daeb9（agent preset headless lab 验证回路、patch 覆盖/insert 的机制结论）
- 749b2cb8-a422-4b7d-a13a-1758d3bcbc2a（tool-subagent 的 continuable/preset 参数覆盖历史）
