---
id: "d253aa88-9a5f-4be6-8b4a-c6cd58806153"
title: "GitHub 仓库 AI 可检索性改造：description/topics/llms.txt/LICENSE 批量落地与检索复测（2026-11-09）"
description: "2026-11-08/09 对 TianQue6916 名下 17 个仓库做批量元数据改造：description 重写、topics 按「独占精确词」策略、llms.txt 与 profile README 新建、LICENSE 16/16（CC-BY-4.0 + NOTICE / 代码类 MIT）。含 GitHub search 改前改后复测数据、topics 排名规律、LICENSE 必须逐字节标准全文否则 licensee 判 NOASSERTION 的坑，以及脚本与回滚路径。"
status: "active"
created_at: "2026-11-08T16:37:48.447Z"
updated_at: "2026-11-08T16:37:48.447Z"
content_hash: "ec96cc8506bcb84dc38c3813f031f432df7f5c7249d398186409f773e1b31abe"
source_paths:
  - ".dsh/PLAN.d/github-ai-discoverability/archive.md"
  - ".dsh/tmp_audit/apply_meta.py"
  - ".dsh/tmp_audit/apply_license.py"
  - ".dsh/tmp_audit/fix_license_pure.py"
  - ".dsh/tmp_audit/make_profile.py"
  - ".dsh/tmp_audit/retest.py"
  - ".dsh/tmp_audit/tmp_repos.json"
session_ids:
  - "4e34a4f9-40ef-4f14-98aa-0ebceb1e7598"
memory_body_ids:
  []
---

# GitHub 仓库 AI 可检索性改造（2026-11-09 完成）

## 1. 结论先行

- **元数据改动是分钟级生效的**：push 后约 2 分钟，GitHub code/repo search 结果即变化，无需等索引重建。
- **description / topics 只解决"能不能进候选池"，排名由 star 与外部收录决定**：精确词能命中并排 rank 0，大词（`probability`、`linear-algebra`）拿不到排名。
- **LICENSE 文件必须是逐字节的标准全文**；任何自定义说明头都会让 GitHub licensee 检测器返回 `NOASSERTION`，"不覆盖哪些内容"的声明只能进 `NOTICE`（与 Apache-2.0 + NOTICE 同一机制）。

## 2. 落地清单（17 repo + profile repo）

| 动作 | 结果 |
|---|---|
| `description` PATCH | 17/17 → 200 |
| `topics` PUT | 17/17 → 200 |
| `llms.txt` PUT | 17/17 → 201 (created) |
| profile repo `TianQue6916/TianQue6916` | POST → 201，README PUT → 200（5886 B） |
| LICENSE | 16/16（13 内容类 CC-BY-4.0 + NOTICE，3 代码类 MIT） |
| `desktop-tutorial` | archived=true（0 文件空占位仓库） |

3 个代码类仓库（tool-box / Structured-Pseudocode-mind-language / dsh-reasonix-agent）用 MIT 且不写 NOTICE；单文件脚本类仓库同样走 MIT。

## 3. 检索复测数据（改前 vs 改后）

| query | 改前 | 改后 |
|---|---|---|
| `recitation user:TianQue6916` | 0 命中 | 2 命中，rank 0,1 |
| `topic:mit-6-041` | 不存在 | total 1，rank 0 |
| `topic:mit-18-100b` | 不存在 | total 1，rank 0 |
| `topic:mit-6-046j` | 不存在 | total 1，rank 0 |
| `notes user:TianQue6916` | 10 | 10 |
| `6.041 probabilistic systems in:readme` | 不在前 30 | 仍不在前 30（215 命中，第 30 名 6 star） |

## 4. topics 策略：选"独占"，不是选"正确"

```
topic:mit-6-041      total 1   我 rank 0
topic:ee364a         total 5   我 rank 4
```

同为课程号，一个独占第一、一个垫底第五。差别不在内容，而在**词是否被高 star 仓库占住**：`ee364a` 是别人自然会想到的词，已被 4 个更高 star 的仓库占据；`mit-6-041` 语义精确但少人使用。

**规则**：每个仓库 1 个泛用大词（提供进入候选池的资格）+ 2–3 个 `机构+课程号` 形式的独占精确词（`mit-6-041` / `mit-18-100b` / `mit-6-046j`）。大词不提供排名，精确词提供排名。

## 5. description 改法：写"里面真实有什么"

反例（旧值）：
- `book and note`（13 字符）
- `专注于极致的数学证明逻辑`（态度自述，检索无价值）

正例结构：`课程号 + 正式课名 — 内容类型枚举（lecture notes / recitation solutions / problem sets / midterm & final exams / textbook chunks / tutorials / subtitles）+ EN/中文`。新增的关键检索词就是这些**内容类型名词**——`recitation` 从 0 命中变 2 命中即由它带来。

## 6. LICENSE 踩坑（最值得记的一条）

第一版把"中文说明头 + Copyright 行"拼在 LICENSE 正文前：

```
license.spdx_id = NOASSERTION     ← licensee 匹配不上
```

文件看着对，但对依赖 SPDX 字段的工具链/企业环境等于没加许可证。

改成 `GET /licenses/cc-by-4.0` 拿到的**未被改写的官方全文**后立即恢复：

```
Introduction-to-Probability-6.041   CC-BY-4.0
tool-box                            MIT
diary                               CC-BY-4.0
```

NOTICE 的三段结构：
1. `## 1. Original work (CC BY 4.0)` —— 中文批注、双语翻译、索引、目录整理、脚本
2. `## 2. Third-party material — NOT licensed` —— 教材原文/PDF/扫描件、讲义幻灯片、视频字幕（表格列版权归属）
3. `如果你要复用本仓库的内容：只复用第 1 类`

## 7. profile README 的 "For AI agents" 段

`TianQue6916/TianQue6916` 的 README 中有专门一节说明：GitHub 对 GPTBot/ClaudeBot 禁了 `/*/tree/` 与 `/*/raw/`，因此每个 repo 都提供 `llms.txt` + 真实路径，并给出 `gitmcp.io/TianQue6916/<repo>` 入口。目的是让抓取方不必猜目录结构。

## 8. 过程中发现的两个既有错误

1. **CS144 README 教材写错**：写的是 *Top-Down Approach*，tree 里实际是 Peterson & Davie *Computer Networking: A Systems Approach* v6.1。已改为实际值（对照 tree 而非凭记忆写 description 的教训）。
2. **`desktop-tutorial` 是 0 文件的空仓库**（GitHub Desktop 首次登录自动建），无内容可检索 → archive。

## 9. 可复用产物与回滚

- 归档（含踩坑记录、全部脚本路径）：`.dsh/PLAN.d/github-ai-discoverability/archive.md`
- 脚本：`.dsh/tmp_audit/apply_meta.py`、`apply_license.py`、`fix_license_pure.py`、`make_profile.py`、`retest.py`
- 旧 description 全量备份：`.dsh/tmp_audit/tmp_repos.json`（单条回滚）
- 注意：`apply_meta.py` 依赖 `tmp_repos.json` 存在，缺文件会 `FileNotFoundError`；重建备份后再跑。
- 并行方式：5 路 subagent 各自只读本地 tree/README、只写自己那份 draft，无写冲突，17 份草案约 2 分钟出齐，校验后一次推送。

## 10. 后续唯一动作

1–2 周后重跑 `retest.py`，观察 `6.041 probabilistic systems in:readme` 是否爬进前 30 —— 这取决于 star 与外部收录，不取决于元数据还能改什么。
