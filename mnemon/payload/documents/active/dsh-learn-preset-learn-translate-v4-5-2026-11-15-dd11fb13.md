---
id: "dd11fb13-3957-4f79-bf31-6aa5dd332cd3"
title: "dsh learn preset 构建与 learn-translate v4.5 糅合（2026-11-15）：克隆先行、分批减法、persona 替换、preset 静默失败机制"
description: "在 ~/.dsh/profiles/{desktop,web}/cordis.patch.yml 里新建 learn preset 并改造成学习通道的可复用流程：锚定 preset 整块克隆→只改 id/name/order→分批删 row + js-yaml(!!js) 校验→替换 persona；含 preset 静默消失的两个已证实成因、回滚路径，以及 learn-translate v4.4→v4.5 的糅合理由与新增铁律 34-36。"
status: "active"
created_at: "2026-11-14T18:40:54.863Z"
updated_at: "2026-11-14T18:40:54.863Z"
content_hash: "81dc562404a7a664f0ca829de189c2ff22aac5d87d3e2ce114e921e54b96366a"
source_paths:
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/profiles/desktop/cordis.patch.yml.bak-0232-pre-sub1"
  - ".dsh/profiles/web/cordis.patch.yml.bak-0232-pre-sub1"
  - "ai-skills/learn-translate/SKILL.md"
  - ".dsh/.agent-presets/anchored-standard"
session_ids:
  - "18b11f21-45f7-4358-bdec-356f10c8b32f"
memory_body_ids:
  []
---

# dsh learn preset 构建与 learn-translate v4.5 糅合（2026-11-15）

## 1. 背景

目标：在 dsh 里做一条独立的学习通道 preset「大一统理论与第一性原理」（id `learn`），功能上从 anchored-standard 派生，但人设与工具面按学习场景裁剪。同时把临时写的 `study-coach` 技能与既有 `learn-translate` 技能合并成一个通用学习技能。

## 2. 已证实的机制（决定后续所有改动方式）

1. **claude/anchored 的 preset 声明必须整块可用**：手写精简版（8 个 row）无论怎么改都不出现在模式列表；改成从 `anchored-standard` **整块复制 32 个 row、一字不改**，仅替换 `config.id` / `name` / `order` 后，preset 立刻出现。⇒ 早先的失败不是"重启没生效"，而是声明从未被接受。一个 row 过不了 schema 就可能导致整个 preset 被丢弃（assistant 推断，非日志实证），因此对 row 的修改必须"减法 + 每批校验"，不要重写。
2. **`order` 撞号会被去重**：learn 原为 `order: 5`，与 anchored-standard 同号；改 `order: 7` 后注册成功（推测同号同名次被去重）。
3. **桌面版确实读 `~/.dsh/profiles/desktop/`**：进程 `billion-context ... start --host 127.0.0.1 --port 18787` 从 `C:\Users\27063\.dsh\profiles\desktop\node_modules\` 加载，命令行可作证据。改 profile 路径方向没错。
4. **改动必须二进制安全**：改 `cordis.patch.yml` 用二进制 replace（`write_text` 会统一混行换行符），与前文 `73752eae-b356-45f9-a43e-5a3fac5dd72e` 记录的同一坑一致。

## 3. 可复用操作流程

1. 备份：`cp cordis.patch.yml cordis.patch.yml.bak-<HHMM>-pre-<step>`。
2. 用 anchored-standard 原文块替换 learn 块（Python 按行号切 `anchored block: 35..832` / `learn block: 833..890`），只改 `config.id`、`name`、`order`。
3. 每次改完跑校验：`js-yaml` **带 `!!js` 标签扩展**（与 dsh 同一解析器）。裸 `require('js-yaml')` 在 `C:\Users\27063\.dsh\[eval]` 下会 `MODULE_NOT_FOUND`，需在 `.dsh` 目录内有依赖的上下文里跑。
4. 校验输出同时打印：`desktop/web ok | lines | plugins N | rows: ... | persona N chars`，作为每批的对照基线。
5. 分批删 row，一批一次校验 + 一次重启验证；一次删多会"静默消失且无日志"。

## 4. 本次执行记录（learn preset）

- 起点：克隆版 desktop 32 row / web 33 row（web 多 `tool-probe`、`device-context`）。
- 批 1 删除 `concurrency-discipline` / `session-age-warn` / `git-context` → 29 / 30。
- 批 2 删除 `plan-anchor` / `subagent-language` → 27 / 28。
- 批 3 删除 `context-gate` / `tool-bootstrap` → 25 / 26（理由：学习会话第一句就该能跑 sympy，不应被"首轮 2 工具锚定"拦住）。
- persona：23 行新文本替换进 `prefix`，desktop 923 chars，校验含 `先攻后守 true | 一般化禁令 true`。
- 保留：bash/pwsh/fs/fs-search/web/jobs/skill/memory/goal/planning/compaction/delegation/todo/ask-user + thinking-anchor/instruction-hint/dev-tool-search/stall-guard/host-log-tee。
- 待删候选：`tool-goal` / `planning`（若 v3 验证通过再动）。

## 5. 回滚

```bash
cp ~/.dsh/profiles/desktop/cordis.patch.yml.bak-0232-pre-sub1 ~/.dsh/profiles/desktop/cordis.patch.yml
cp ~/.dsh/profiles/web/cordis.patch.yml.bak-0232-pre-sub1     ~/.dsh/profiles/web/cordis.patch.yml
```

## 6. learn-translate v4.5 糅合

读完 `ai-skills/learn-translate/SKILL.md` 后判断：它 v4.4 已是超级学习技能（33 条铁律、26 个 references、四问锚点「本质/公式/现实承重+消失测试/拓展四层坐标」、学习科学证据分级 [MA]/[RCT]/[EXP]/[CS]/[OBS]/[D]、人-AI 讨论协议、图标准 + KaTeX 渲染校验），`study-coach` 是它的真子集 ⇒ **不新建技能，只补三条实测缺的铁律**：

- **34 先攻后守**：用户提出概念/定理/算法时，先要求闭卷自推（≥10 分钟），之前不给完整答案；卡住只给一级提示；用户说"直接告诉我答案"也不例外。依据：persona 里写了才守住，不写默认直接讲。
- **35 不给一般化**：铁律 30 的禁词表只挡"提到"未学概念，挡不住主动往上加一层（实测讲紧集时出现 "更一般的 R^n / metric space"）。在 R 上讲就只在 R 上讲；确有更一般版本只说一句"有一个更一般的版本，你现在不需要"。
- **36 断言必须真跑**：可用代码验证的断言必须 bash 跑 python 并贴真实 stdout，判据是**可复现**（重跑逐字一致）；不能验证的明说"未经检验"。

版本线：v4.4 → v4.5（2026-11-15），`SKILL.md` 207 行 / 28698 bytes，备份 `.bak-pre-v45`；`study-coach` 目录改名 `_study-coach.retired-v45` 停用（避免抢路由，learn-translate 自身有「与相邻技能的边界」表）。

## 7. 技能三端同步

`~/.dsh/skills` 是指向 `C:\Users\27063\ai-skills` 的 junction（`~/.dsh/skills -> /c/Users/27063/ai-skills`），故 dsh 与 `~/.reasonix/skills` 字节相同（md5 唯一值 1）；第三端 `%APPDATA%\Roaming\reasonix\skills` 需单独 `cp` 并复验。规则沿用 SKILL.md 原文：改一端必须同步三端，先字节一致再增删，否则同步器会把删掉的文件补回来。

## 8. 未验证 / 开放问题

- 重启后「大一统理论与第一性原理」里 persona 是否真的生效（第一句是否要求用户先自推）；未生效则查 `prefix` 是否被别处覆盖。
- 删 `tool-bootstrap` 后 `dev-tool-search`（按需解锁工具）应退化为"全部工具一直可见"，工具面变大但不算故障；真出问题按需加回。
- 25/26 row 后是否出现「preset 从列表消失」——若出现，优先怀疑依赖 `context-gate` / `tool-bootstrap` 的 row（`instruction-hint` / `dev-tool-search`）。
