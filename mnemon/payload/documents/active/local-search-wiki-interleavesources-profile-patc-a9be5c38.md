---
id: "a9be5c38-c970-4768-aabb-09d6de6b74c3"
title: "local-search 四源交错与「wiki 没了」诊断：interleaveSources 落地、profile patch 覆盖链、中文 query 英译兜底（2026-11-09）"
description: "2026-11-09 会话：把 local-search 从「按 rank 分块」改为四源 round-robin 交错（六处配置落地），并沉淀三层配置覆盖链（bundle patch → profile patch 整体替换 → DEFAULT_CONFIG）、deepseekSearchApiKeyEnv 被 profile 吃掉导致 401、中文 query 英译兜底 enableWikiTranslate，以及「wiki 真失败」与「wiki 排在末尾」的区分方法和 _probe_e2e.mjs 验证手段。承接 5bc25216 与 1aa1dbbc。"
status: "active"
created_at: "2026-11-08T17:42:07.953Z"
updated_at: "2026-11-08T17:42:07.953Z"
content_hash: "fe24b23e3821c92d8d28a6702de60ae9ac9eeed2dd6c5bc985e2a02434b4faaa"
source_paths:
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/profiles/headless/cordis.patch.yml"
  - ".dsh/logs/host-stdio.log"
session_ids:
  - "5ec2b5b3-b462-4ec2-8e2e-11a5d0b73a41"
memory_body_ids:
  []
---

# local-search 四源交错与「wiki 没了」诊断（2026-11-09）

承接 [`5bc25216`](documents/active/local-search-2026-10-25-node-http-maxresults-30--5bc25216.md)（三源修复、config 不深合并首验）与 [`1aa1dbbc`](documents/active/dsh-profile-patch-tool-web-scope-preset-tools-ro-1aa1dbbc.md)（patch 整体替换的再次验证）。本篇只记新增结论，不重复前两篇。

## 1. 「wiki 没了」的两类现象，不要混为一谈

| 现象 | 判定 |
|---|---|
| 结果里已有 `[deepseekSearch]`/`[bing]`，但整份结果一条 `[wiki]` 都没有 | wiki 源真 0 条（query 未命中，或源报错） |
| 前几屏没有 wiki，往下翻才有 | 正常。rank 排序决定它在最后一块 |

`SOURCE_RANK = { github: 0, deepseekSearch: 1, bing: 2, goat: 3, deepseek: 4, wiki: 5 }`，merge 后按 rank 分块输出，wiki 永远垫底；份额也只有 `ceil(maxResults / 来源数)`（四源、74 上限时 wiki 仅 19 条），pass1 回填同样按 rank 顺序，前三个源吃饱时 wiki 拿不到额外名额。所以「看不到」多数不是丢了。

自证方法（只认日志里的显式失败）：

```bash
grep "\[local-search\]" ~/.dsh/logs/host-stdio.log | tail -3
```

出现 `wiki source failed` 才算真失败；没有这条就是 query 本身没命中（PocketWiki 是本地 md、ZIM 是英文库，纯中文短词容易两边都空）。

## 2. 改用 interleaveSources: true（用户选定的方案 A）

一行配置把「分块」换成 round-robin：`github → deepseekSearch → bing → wiki` 循环，wiki 均匀散开、份额不再被挤。

- 否决的备选 B：直接把 `wiki` 提到 `SOURCE_RANK` 里 `deepseekSearch` 之前 —— 会稀释 GitHub 命中，不动逻辑也不推荐。
- 落地范围必须覆盖**每一层可能覆盖它的 patch**（共六处）：
  - Windows bundle：`D:/Toolbox/goat-gateway/dsh-plugin-local-search/cordis.patch.yml`
  - Windows profile：`profiles/{desktop,web,headless}/cordis.patch.yml`
  - Linux bundle：`~/goat-gateway/dsh-plugin-local-search/cordis.patch.yml`
  - Linux profile：`~/.dsh/profiles/web/cordis.patch.yml`
- **关键坑**：Linux web profile 原本显式写着 `interleaveSources: false`，profile patch 是整体替换语义 ⇒ 会把 bundle 的 `true` 盖掉。只改 bundle 等于没改（改动前留 `.bak-20261109-pre-interleave` 备份）。

实测（`_probe_e2e.mjs`，interleave 后）：

```
query="拉格朗日乘子的几何意义"  4110ms  total=46  truncated=false
by source: {"github":6, "deepseekSearch":10, "bing":10, "wiki":20}
前 12 条顺序: github → deepseekSearch → bing → wiki → … (重复三轮)
[wiki] Lagrange multiplier 出现在第 4 条
```

对照改前：`total=30, truncated=true, wiki` 全在末尾。

## 3. 配置覆盖链：三层，后层覆盖前层

```
bundle patch  →  profile patch（- id: local-wiki-github 段整体替换，非深合并）  →  DEFAULT_CONFIG（兜底）
```

因此 profile 段里**没写的键会落到 DEFAULT_CONFIG**，而不是继承 bundle 里的值。本次两个真实后果：

- **`deepseekSearchApiKeyEnv` 缺失 → 401**：desktop profile 那段只写了 9 个键，漏掉该字段 ⇒ 回落到默认变量名、命中环境里的旧 key，日志刷 `Authentication Fails`，并触发 600s 熔断（表现为「deepseek 源被跳过」「wiki 也没了」的连锁误判）。修复：profile 段补 `deepseekSearchApiKeyEnv: "DEEPSEEK_SEARCH_API_KEY"`；同时把 `index.js` 的 `DEFAULT_CONFIG` 默认值也改成专用名，做双保险（漏写也不会回落到旧变量）。
- **`enableWikiTranslate` 同理**：中译英兜底开关也必须在 profile 段显式写出，否则默认值失效。

结论：动 `- id: local-wiki-github` 时**把全部开关写全**，并把「新增字段要不要同步进 profile 段」作为固定检查项。

## 4. 中文 query 英译兜底（enableWikiTranslate）

中文 query 打英文 ZIM 原本 0 命中。开启后走 goat 网关做英译变体，实测：

- `拉格朗日乘子的几何意义` → 命中 `Lagrange multiplier`、`Score test`
- `线程 主仆 惊群` → 命中 `Thundering herd problem`，且 PocketWiki 多词 AND 命中自己的笔记 `线程模型对比——主仆与对等`

即 wiki 源从「只有英文 query 可用」变成「中文也可用」，这是「wiki 没了」最常见的一条假阴性来源。

## 5. 生效方式与验证工具

- Windows：三处都是 profile patch，`patchReload: live` ⇒ **开新会话即生效，不必重启 dsh**。但 `index.js`/bundle 层的改动、以及已构造的 service（如 sandbox-policy）仍需重启进程。
- Linux：bundle patch 不 HMR ⇒ `systemctl --user restart dsh-web`。
- 验证前先确认 host 进程是否换过：`Get-Process node | Select Id,StartTime`（旧 pid 还在 ⇒ 界面用的仍是旧代码）。
- `dsh-plugin-local-search/_probe_e2e.mjs`：绕过 host 进程、直接实例化插件跑完整 `search()`，输出 `total / truncated / by source / 前 N 条顺序`。适合改完配置立刻验，但**探针跑的是磁盘新代码，不等于界面已生效**——两者要分开判断。

## 6. 判据小结

1. 先看 `by source` 里 wiki 是否为 0，再决定是修源还是改排序。
2. 改排序/份额 → `interleaveSources`，且六层 patch 全查。
3. 改源行为 → 先查 profile 段是否漏键（整体替换），再查 api key 变量名。
4. 中文 query 命中不到英文库 → 先确认 `enableWikiTranslate` 真在跑。
