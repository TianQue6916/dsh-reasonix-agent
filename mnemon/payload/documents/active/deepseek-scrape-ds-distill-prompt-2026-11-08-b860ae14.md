---
id: "b860ae14-a248-46e2-a5e6-1682b58aee0c"
title: "deepseek-scrape 抓取并集合并 + ds_distill prompt 去重/冲突纪律（2026-11-08）"
description: "2026-11-08 对抓取与提炼管线的两处改动：bulk_fetch 改为 message_id 级并集合并（含两个潜伏 bug 的根因与验证数据），ds_distill 的 plan 把已有条目标题注入 prompt 并新增 conflict/深化纪律；附验证方法与一条源码编辑踩坑。"
status: "active"
created_at: "2026-11-07T17:14:04.658Z"
updated_at: "2026-11-07T17:14:04.658Z"
content_hash: "fe7fb5f1378ce17834feb819e40c53fdf32fa1ac1341d3843687b2e6d8299908"
source_paths:
  - "deepseek-scrape/bulk_fetch.cjs"
  - ".dsh/storages/tools/ds_distill.py"
session_ids:
  - "e89070b6-48af-4612-88ca-4274cc19bc2b"
memory_body_ids:
  []
---

# deepseek-scrape 抓取并集合并 + ds_distill prompt 去重/冲突纪律（2026-11-08）

**性质**：一次实现交接，含设计理由、验证数据与根因分析。上游归档链路见 `1cbe7ce9-d1ef-4674-b0d7-e2cf529077d5`（DeepSeek 网页版对话归档 → PocketWiki + 记忆三处同步）。

## 1. `bulk_fetch.cjs`：会话级 mtime 判断 → message_id 级并集

原实现以会话级 `mtime` 判断是否重抓，写文件时整段覆盖。问题：只要会话有新消息触发重抓，旧的已抓消息就依赖单次抓取完整性，一旦抓取被截断（少返回消息）就会永久丢消息。

改为：抓取前先读旧 JSON，按 `message_id` 建 Map 合并；新抓消息覆盖旧消息（处理"消息被编辑"），最后按 `inserted_at` 稳定排序写回。

**验证**（真实抓取，非 mock）：

- 人工造"旧档只有前 600 条"场景 + fake index 强制会话回到 `need` 列表 → 实抓 728 条，日志 `新增 128 / 沿用 600`，合并后 728 条、唯一 id 728。
- 单元测试覆盖：截断判定、增量场景（旧 3 + 新 4 → 合并 4、新增 1）、顺序保持（a,b,c）、编辑覆盖（v1 → v2）。

## 2. 顺带修出的两个既有 bug（都不是本次改动引入）

| bug | 现象 | 修法 |
|---|---|---|
| `TARGET_RAW` 目录未创建 | 自定义输出目录时报 `ENOENT ... _t_raw\xxx.json` | 补 `fs.mkdirSync(TARGET_RAW, {recursive:true})` |
| 首次抓取 `added` 恒为 0 | 首抓 728 条却显示"新增 0" | 初值改为 `added = fresh.length` |

`TARGET_RAW` 那个尤其值得记：默认 `TARGET_RAW` 恰好已存在，所以从未触发；**语法检查与单元测试都发现不了这类"默认环境掩盖"的错误**，只有换输出目录真跑才暴露。

## 3. `ds_distill.py`：prompt 注入已有条目 + conflict 纪律

动机（复盘）：第一轮提炼被推翻的 4 处，全靠扩充轮"偶然撞见"，不是方法。于是 `plan` 读该学科已有 `<slug>.json`，把旧条目标题（前 44 字、最多 80 条）嵌入 prompt 的 `## 已有条目（共 N 条，不要重复；矛盾时必须标 conflict）`。

纪律新增两条：

- **6. 冲突必须显式标注**：旧判断与新证据矛盾（层次不同 / 结论相反 / 前后说法不一）时，不静默选边，写一条 `"conflict": true` 的 insight，`content` 写成「旧：… → 新：…（依据 …）」，`evidence` 给两处位置。
- **7. 重复不重写**：同主题更深才写，并注明「深化 #<原条目前缀>」。

14 个学科 prompt 已用 `plan --all` 重新生成，抽查 `algorithms.md` 通过（注入 36 条已有条目标题 + 纪律段）。

## 4. 踩坑：源码转义不要走 bash heredoc

用 bash heredoc 打补丁时，Python 源码里的 `"\\n"` 被吃掉反斜杠 → 写进文件变成真换行 → `SyntaxError: unterminated string literal`。改用 `str_replace_editor` 编辑，并在 Python 中用 `chr(10)` 拼接才通过。写回后需重新做语法检查（`ast.parse`）。

## 5. 状态与遗留

- `~/.dsh` 按主题域拆 4 个 commit（HEAD `8456c2f`，之后另有 search key 迁移 commit）；`~/deepseek-scrape/` 无版本控制，只有 `*.bak-20261108-pre-*` 备份。
- 未完成：Linux 侧全量包回执；`待处理文件夹` 里一对同文两版（626 行 / 632 行）尚待合并判定。
