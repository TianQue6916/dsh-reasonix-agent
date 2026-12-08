---
id: "fa1b8ba7-4b30-48f2-9e6a-03e8367f425a"
title: "mnemon runtime 画像容量扩容：有效键名、patch 落点与验证口径（2026-11-12 画像全量审计附带改动）"
description: "dsh-mnemon-source-runtime 的 USER/MEMORY 字节上限如何改（contracts 常量 + zod 上限）、web/desktop cordis.patch.yml 子 row 落点、dump-config 与 Electron 守卫下的验证办法、以及容量扩容对每轮注入成本的实际影响；另附会话语料统计的三个口径坑。"
status: "active"
created_at: "2026-11-12T16:05:08.460Z"
updated_at: "2026-11-12T16:05:08.460Z"
content_hash: "2a36ca015ebab16c02a82a6274417ccbc8eb924a68c948b1de97a43bac5f2b80"
source_paths:
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/PLAN.d/profile-update-2026-11-12/report.md"
  - ".dsh/PLAN.d/profile-update-2026-11-12/scripts/apply_profile.py"
session_ids:
  - "0d6b810d-23ec-41c7-9acf-90cfc0b1909f"
memory_body_ids:
  []
---

# mnemon runtime 画像容量扩容：键名、落点、验证

> 出处：2026-11-12 `PLAN.d/profile-update-2026-11-12/` 画像全量审计轮的附带改动。原报告 7 节 + §8（约 26 KB）。本文件只留**可复用的配置事实与验证口径**，不含该轮的画像内容本身。

## 1. 键名必须回源码确认，不要猜

`dsh-mnemon-source-runtime/lib/contracts-*.js`（第 2-3 行附近）定义默认上限常量（形如 `DEFAULT_RUNTIME_USER_LIMIT_BYTES` / `DEFAULT_RUNTIME_MEMORY_LIMIT_BYTES`）；同包 `lib/index.js:14-15` 的 zod schema 设了硬顶 `MAX_RUNTIME_MEMORY_LIMIT_BYTES = 1048576`。**真实键名是 `userLimitBytes` / `memoryLimitBytes`**——写成 `userLimit`、`maxBytes` 之类会被静默忽略或校验失败。

## 2. 落点是 cordis.patch.yml 的子 row

在 `~/.dsh/profiles/{web,desktop}/cordis.patch.yml` 的 row `mnemon-source-runtime`（name `dsh-mnemon-source-runtime`）下 patch：

```yaml
- id: mnemon-source-runtime
  name: dsh-mnemon-source-runtime
  config:
    userLimitBytes: 8192
    memoryLimitBytes: 16384
```

已应用的终值：user 8192 / memory 16384。**headless profile 没有这条 row**（12 rows，`src-runtime: MISSING`），所以不要把 headless 当成已覆盖。

## 3. 验证办法（两个 profile 不同）

- web：`dsh --profile web --dump-config` 无报错，且 bundle 内该 row 已带值（本次在第 1998-2001 行）。
- desktop：**Electron 守卫导致不能 dump** → 用自定义 loader 解析 patch 文件，确认 rows 数量与目标 row 的 config（本次 35 rows PASS）。
- 改动后 `~/.mnemon/runtime/{memories.json,USER.md,MEMORY.md}` 是另一层：patch 只改上限，不搬内容；内容由幂等脚本 `scripts/apply_profile.py` 写（`--dry-run` 先跑容量校验，不过就拒写；`--apply` 前自动 backup 到 `~/backups/mnemon-runtime-<ts>/`）。

## 4. 成本口径（容易被误解）

扩容**不增加当前注入**：注入量取决于实际条目，写满才涨到 ~24 KB（约 5-6k tokens/轮）。扩的是天花板不是地板；"压缩优先于扩容"的原则仍应先行。实测终态 USER 5257 B / 8192（64%）、MEMORY 9165 B / 16384（55%）。

## 5. 会话语料统计的三个口径坑（同轮踩到，复用价值高）

1. **2026-10-28 有 602 个 session 的 end 时间被批量重写** → 活跃度判断只能用 `createdAt`，用 end/updated 会算出错误的周分布。
2. **2026-09-21 那周 544 个会话是历史导入**，不是当周真实产出，按周聚合前要剔除。
3. **`user/message` 混着 checkpoint、`[tool/result]`、system 注入** → 不先过滤就统计用户提问会严重高估；该轮过滤后 5377 条才是真实输入。

配套事实：DeepSeek 网页端库的抓取与结构（`~/.reasonix/global-workspace/deepseek_data/`，2464 会话 / 2025-01→2026-11，正文在 `fragments[type=="REQUEST"].content`、无 `created_at`）见既有 memory facts `deepseek-webarchive-wiki-pipeline` 与 `ds-抓取与提炼-两处改进-20261108`，此处不重复。

## 6. 一条纪律

画像/上限这类改动都走「dry-run → 校验 → backup → apply → 复查字节数」链路，任何一步 FAIL 就停；不要手工编辑生成的 `USER.md` / `MEMORY.md`。
