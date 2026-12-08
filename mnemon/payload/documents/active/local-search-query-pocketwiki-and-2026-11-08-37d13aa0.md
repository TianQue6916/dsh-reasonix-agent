---
id: "37d13aa0-f48d-48a7-9dbe-3da20b6d5e01"
title: "local-search：中文 query 英译兜底、PocketWiki 多词 AND 与语料同步工具（2026-11-08）"
description: "2026-11-08 dsh-plugin-local-search 与 Linux local-search.py 的三处增量：中文 query 英译兜底（deepseek-chat）、PocketWiki 多词 AND 打分检索、sync-pocketwiki.py 语料同步与通用文件名去撞名规则，含实测数据、熔断语义与远端改码踩坑。前置架构见 c6920883 / 8785572a。"
status: "active"
created_at: "2026-11-07T17:57:36.912Z"
updated_at: "2026-11-07T17:57:36.912Z"
content_hash: "5a36d5a39a0f3f84af33eb7df67245e24881cae2ff770e1a7b6af8cf19a438f0"
source_paths:
  []
session_ids:
  - "96a3fcca-c30f-425e-9872-a41fd270a87f"
memory_body_ids:
  []
---

# local-search：中文英译兜底、多词 AND 与 PocketWiki 语料同步（2026-11-08）

前置背景：四源聚合 provider（`github > goat > deepseek > wiki` 严格 rank）、rank 配额与合并语义见 `c6920883-b535-418c-afe8-68e83c7dfa0b`；「结果全是 github」的熔断正则缺陷诊断见 `8785572a-0406-48f6-be8f-3dbd78cfd291`。本次在既有聚合 / rank / 合并逻辑不变的前提下做三处增量。

## 1 中文 query 英译兜底（Windows 插件）

文件 `D:/Toolbox/goat-gateway/dsh-plugin-local-search/index.js`（备份 `index.js.bak-20261108-pre-wiki-translate`）。

- `DEFAULT_CONFIG` 新增：`enableWikiTranslate: true`、`wikiTranslateModel: 'deepseek-chat'`、`wikiTranslateTimeoutMs: 8000`、`wikiTranslateCacheTtlMs: 600000`。
- `translateWikiQuery(query, signal)`：打 `/chat/completions`，`max_tokens: 64`、`temperature: 0`；按 query 缓存 10 分钟；任何失败返回空串**静默降级**，不影响其余三源。
- `buildWikiQueries(query, signal)`：原有 wiki 变体逻辑不动，只有 query 含 CJK 时才追加一条英译变体（去重）。
- 模型选型依据：`deepseek-chat` 实测可用（响应体里 `"model":"deepseek-flash"`）；`deepseek-reasoner` 的 `content` 为空，不可用于此用途。
- 实测：`全局解释器锁` → `["全局解释器锁","Global Interpreter Lock"]`（699ms）；`Python 全局解释器锁` → 追加 `Python global interpreter lock`（908ms）；`Python GIL` → 不翻译（0ms）。
- selftest：T5/T14 在动手前即为红（`enableBing` 后来进入 `DEFAULT_CONFIG` 而测试未关），用备份 `index.js` 跑基线同样失败；给测试 config 补 `enableBing: false, enableDeepseekSearch: false, enableWikiTranslate: false` 后 14 组全过，Windows / Linux 各跑一遍。

## 2 熔断语义（沿用并补充）

- 凭证类失败首次即熔断 60s，冷却期内该源直接 skip，其余源照常返回。
- `402 Insufficient Balance` 必须并入凭证类：余额类错误重试无意义，熔断 600s，避免每次搜索白打官方 API。
- goat 默认关闭（`enableGoat: false`，成本安全），且 goat 关闭不影响 provider 的 `available()`。

## 3 PocketWiki 多词 AND（Linux aggregator）

文件 `/home/tianque/.local/bin/local-search.py`（备份 `local-search.py.bak-20261108-pre-multiword`）。

- 旧行为是整串子串匹配 `hay.find(needle)`：query 越长越必然 0 命中（搜「凸优化」命中，搜「凸优化里对偶问题的几何解释」不命中）。
- `_SPLIT_RE` 按空白与中英标点切词（`[\s,，、;；:：!！?？()（）[]【】"'“”‘’<>《》/\\|+=*#~\`]+`），只保留长度 ≥ 2 的词——单个汉字会命中几乎所有页面。
- 打分：`score = 3` 表示整串出现在 `title + content`（旧行为，最精确）；`score = 2` 表示所有 term 都命中（`all(t in hay for t in terms)`）；排序 `-score` 降序 + 文件名升序；snippet 以首个命中词为中心截 −60 / +140。
- `_page_body(path)` 按 `(st_mtime, st_size)` 缓存正文，页面变多后不必每次请求重读全盘 md。
- 返回结构不变（`url/title/snippet/provider`），插件侧无需改动；生效方式 `systemctl --user restart local-search.service`。
- 验证：`凸优化` → 2 条（整串，score 3）；`线程 主仆 惊群` → 1 条（多词）；`实分析 讲义` → 1 条；`随便 不存在` → 0。`凸优化 对偶` → 0 属正常（那篇是完成状态记录，正文无「对偶」）。

## 4 sync-pocketwiki.py 语料同步

- `/home/tianque/.local/bin/sync-pocketwiki.py`：递归收 `*.md` → 扁平化到 `/media/OS/wiki-data/pages/`；内容相同 skip、变了覆盖、**从不删除**已有文件；支持 `--dry-run`；同步索引写在 `.sync-index.json`。
- 撞名规则：通用文件名（`archive/index/readme/notes/note/todo/summary/log/plan`）第一版用 8 位 hash 前缀，产出 `0dccbd77__archive` 之类不可读标题；改为 `f"{父目录名}__{stem}.md"`（`dsh-roadmap__archive.md`、`machine-env__PLAN.md`、`PLAN.d__INDEX.md`、`two-machine-sync.md`）。
- 当前 pages 目录 33 页 / 488K；已灌 `~/.dsh/PLAN.d` 与 `~/.reasonix/memory/project`。
- 用法：`~/.local/bin/sync-pocketwiki.py --dry-run ~/notes ~/00-Inbox` 先预演，再去掉 `--dry-run` 灌入。

## 5 踩坑（可复用）

远端改代码不要用 `ssh host 'python3 -' <<'PY'` 内嵌 heredoc：`\\n` 经两层转义变成真实换行，把 `hay = (title + "\n" + content)` 写成 `SyntaxError: unterminated string literal`（line 263）。正确路径：**本地写文件 → `scp` → 远端读该文件内容做替换**，一次通过。

## 6 生效边界

`patchReload: live` 只覆盖 profile patch；插件的 `index.js` bundle 与 keyCache 都需要重启 dsh 才进内存，Windows 与 Linux 两侧同理。
