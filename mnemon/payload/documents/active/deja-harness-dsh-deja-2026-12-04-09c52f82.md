---
id: "09c52f82-a667-44fe-9b23-3e48578cfa17"
title: "deja（跨 harness 会话索引器）现状判定：二进制活着但索引为空、dsh-deja 从未挂载（2026-12-04）"
description: "2026-12-04 核查结论：deja 0.23.1 二进制可执行但 `deja sources` 12 个 harness 全为 0 sessions（索引空）；`dsh-deja` 自 10-01 起只在 dependencies 里、从未进 bundles，11-12 的 remove 未落地。含 bundle 与 CLI 解耦的机制、能力对照与三条处置路径。"
status: "active"
created_at: "2026-12-03T16:18:47.941Z"
updated_at: "2026-12-03T16:18:47.941Z"
content_hash: "8c3123e4f057c116cb710bc0fa7ff76f7439654ef78f0c673875cfe7dbb54c2d"
source_paths:
  - ".dsh/profiles/desktop/package.json"
  - ".dsh/PLAN.md"
session_ids:
  - "075fa330-482a-4d2f-b201-e5679efca894"
memory_body_ids:
  []
---

# deja 现状判定（2026-12-04）

> 二进制在、能力在，但**索引是空的**；`dsh-deja` 从来没被挂载过 —— 这两件事必须分开判。

## D 定论

| 问题 | 答案 | 证据 |
|---|---|---|
| deja 是什么 | 跨 harness 的**会话全文索引器**：Go 单二进制 + SQLite，扫各家 agent 的 session 目录，供回看 / 恢复 / 追溯旧会话 | `deja --version` → `0.23.1`，rc=0 |
| 现在能用吗（检索） | **不能**。`deja sources` 12 个 harness 全 `sessions=0 messages=0 size=0 B` | `deja sources` 输出（claude / codex / trae / gemini / cursor / antigravity / grok / qwen / codebuddy / kimi / goose / hermes 全 0） |
| bundle 挂了吗 | **没有**。`profiles/desktop/package.json` 的 `dependencies` 有 `"dsh-deja": "^0.23.1"`，`bundles` 里没有它 | 直接读 `package.json`；`in bundles: False` |
| 是一直没挂，还是挂过被摘 | **从未挂上**。`git log -S'"dsh-deja"' -- profiles/desktop/package.json` 只有 `7f6d0cf8`(09-30) / `214ab5ee`(10-01) 两次变动，无删除记录 | `PLAN.md:139` 记「装了但没进 bundles」，`PLAN.md:151` 的 `pnpm remove ... dsh-deja ✓` **并未真正生效** |
| 记忆里说它「有害」吗 | **没有**。486 条 fact 检索三条 deja 相关全是正面（能力远超自写的 `session-index.mjs`、0.21.3 升级实测无问题） | `deja-vu-installed-and-reasonix-bridged-20260926`、`deja-0213-upgrade-dsh-integration-and-dual-reasonix-home-20260927` |

## M 机制

**为什么索引是空的**：deja 的索引来自 `deja index` 扫描各 harness 的 session 根目录（`~/.dsh/sessions`、`~/.reasonix` 等）。dsh 侧那条线断在 `dsh-deja` 插件从未激活（bundle 不在 `bundles` 里 ⇒ 不加载 ⇒ 不建库）。09-27 那次「1294 sessions / 83,456 messages」是当时手工跑过 `deja index` 的产物，`~/.cache/deja/index.db` 后续没有 refresh 的触发者。

**bundle 与 CLI 是解耦的**：`deja.exe` 躺在 `profiles/desktop/node_modules/@vshulcz/deja-vu-windows-amd64/bin/deja.exe`，是 npm 依赖的副产物。删不删 `dsh-deja` 这个 bundle，二进制都在。

**挂 bundle 的代价**：`dsh-deja` 会向每个 session 注入一个 MCP server 加两个 skill（`deja-history` / `deja-search`）—— 工具面与 prompt 常驻开销。与已装的 mnemon（fact/文档检索）+ bili 的 `search_context`（当前会话压缩块）**能力重叠**：前者都不是「翻三个月前那次会话做了什么」，但从每个 session 都付成本的角度看仍属重复。这大概是「有害」印象的来源（**推断，corpus 无原文**）。

**能力清单（0.26 之前都成立）**：`deja "词"` 全文检索带片段 · `deja resume <id>` 恢复会话 · `deja handoff --to <agent>` 跨 agent 交接 · `deja blame <path>:<line>` 代码行出自哪次会话 · `deja how` / `deja fix "<error>"` · `deja recap --since 7d` · `deja secrets --scrub` · `deja sync ssh <host>` 双机同步索引 · `deja view` 本地 HTML 浏览器。

## J 判据

- 判 deja 是否「有用」先看 **`deja sources` 有没有非零行**；全 0 就是空库，此时任何 `deja "关键词"` 的失败都不是能力问题。
- 判 bundle 是否挂载看 `bundles`（数组），不看 `dependencies`；`^0.23.1` 挂着只说明「装了」。
- 判是否需要 bundle：只在**希望每个 session 都自动索引**时才挂。想「需要时手动翻」用 CLI 即可，零 session 成本。
- 直接执行 `bin=.../deja.exe` 这种写法会 `Error: bin=...`（不是 Shell，是 deja 的参数/环境约定），用绝对路径直接调 exe 或 `deja` 别名。

## X 反例

- ✗ 「`dependencies` 里有 `dsh-deja` ⇒ 它生效了」—— 不生效，11-12 起就是装了没挂。
- ✗ 「`PLAN.md` 写了 `pnpm remove ... ✓` ⇒ 已删」—— 该条目未落地，`package.json` 至今仍声明 `^0.23.1`。
- ✗ 「deja 搜不到 ⇒ 它坏了」—— 是索引空，不是二进制坏。
- ✗ 把 deja 与 bili 类比：「bili 是挂着被半卸载，deja 是从来没挂上」—— 两者失效机制不同。

## R 复现

```bash
# 1) 二进制活着吗
"$HOME/.dsh/profiles/desktop/node_modules/@vshulcz/deja-vu-windows-amd64/bin/deja.exe" --version
# 2) 索引空吗（关键判据）
deja sources          # 12 行全 sessions=0 messages=0 ⇒ 空库
# 3) bundle 挂了吗
grep -n '"dsh-deja"' ~/.dsh/profiles/desktop/package.json   # 只在 dependencies 出现
# 4) 想重建：手动索引后再搜（不挂 bundle 也可）
deja index && deja "关键词"
```

处置三选一（需用户回字母）：**A** `pnpm remove dsh-deja` 清依赖，翻旧会话时手动 `deja index`；**B** 加进 `bundles` 恢复每 session 自动索引；**C** 先 remove 保留 CLI，真需要时再试 —— C 把「现在付不付上下文成本」与「以后需不需要这能力」解耦。

## S 溯源

`.dsh/profiles/desktop/package.json`（`dependencies` vs `bundles`）、`.dsh/PLAN.md:139,151`（11-12 profile-diff 清理记录）、`deja --version` / `deja sources` 实跑输出（2026-12-04）、fact `deja-vu-installed-and-reasonix-bridged-20260926`、fact `deja-0213-upgrade-dsh-integration-and-dual-reasonix-home-20260927`。
