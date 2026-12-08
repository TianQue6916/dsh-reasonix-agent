---
id: "a3c3af0c-8b7b-4db6-884e-db8c87e19ba4"
title: "2026-11-07 Windows→Linux 配置漂移比对：journal 工具链脱敏双轨迁移清单与不可搬边界"
description: "2026-11-07 实测比对 Windows 与 Linux 两机 .dsh 漂移：journal 工具链 6 个文件的脱敏/days-public 双轨改造（唯一需改写的 tasklist 处）、3 个包版本落后、4 个 Windows 新装包、以及 journal-hook/pwsh-sandbox/模型路由等不可搬项的理由；含迁移前置备份与待用户拍板范围。"
status: "active"
created_at: "2026-11-07T07:24:58.049Z"
updated_at: "2026-11-07T07:24:58.049Z"
content_hash: "a825cb229f19953dedc25643f5cb69c3a88b2f25cf0950ce6cd8fee84cc8cabc"
source_paths:
  - ".dsh/storages/tools/journal/aggregate.py"
  - ".dsh/storages/tools/journal/diarist.py"
  - ".dsh/storages/tools/journal/run_daily.py"
  - ".dsh/storages/tools/journal/sanitize.py"
  - ".dsh/storages/tools/journal/sync_git.py"
  - ".dsh/storages/tools/journal/README.md"
  - ".dsh/profiles/web/package.json"
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/PLAN.d/machine-env/two-machine-sync.md"
  - ".dsh/PLAN.d/machine-env/dsh-upgrade-20261107.md"
session_ids:
  - "df399669-9a27-46fa-9269-607034c632f3"
memory_body_ids:
  []
---

# 2026-11-07 Windows→Linux 配置漂移比对

**性质**：一次实测的跨机差异调查（含结论与判据），用于决定「Windows 这边这段时间的更新，哪些要搬到 Linux」。
**状态**：比对已完成，迁移**未执行**，等用户拍板范围（建议 A + B + `two-machine-sync.md`）。

## 结论（一句话）

两机 `profiles/` 与模型路由已实质分叉；真正平台无关、该搬到 Linux 的只有 **journal 工具链的脱敏双轨改造（6 个文件）** 加 **3 个包版本**，其余新装包与 row 属于单机专属。

## 判据与证据

- 用 `find -newermt "2026-11-02 16:00"` 圈改动面：Windows 48 个（`storages/tools` 36 个、`profiles/web` 4 个、`journal/days-public` 13 个…），Linux 仅 4 个（`sampler_linux.py`、`run-quiet.vbs` + 两个 `.conflict.win.*.bak`）。
- 逐文件 `md5sum` 对照，再对 `cordis.patch.yml` 按 **row id**（Windows 132 / Linux 139）做集合差，而不是整文件 diff —— 两边 profile 存在机器专属 `link:D:/Toolbox/...`、`file:D:/Toolbox/...` 依赖，整文件拷贝必然污染。
- 踩坑：`comm` 需要排序输入，未排序时只输出前几行并报 `file 2 is not in sorted order`，会漏项；比对前先 `sort -u`。

## A. 该搬：journal 工具链（`storages/tools/journal/`，6 个文件全落后）

| 文件 | Windows | Linux | 改动实质 |
|---|---|---|---|
| `sanitize.py` | `4d7e2d6f` | **不存在** | 新增，脱敏层 |
| `aggregate.py` | `cc1ef5a0` | `ef7aeefc` | +193/-32，新增 `_topic()` 归一漂移的会话标题（「学习资料翻译」/「…与子代理审计」否则永远合不成一个活动块） |
| `diarist.py` | `c21a239c` | `0f74e0ef` | +15/-1，prompt 增加「时间必须写真实的」（跨 Nmin vs 窗口 Mmin 分开写、不许估）与「每条活动标 win/linux」 |
| `run_daily.py` | `a68a1020` | `b666ee3a` | +36/-5，`days/` 全量 + `days-public/` 脱敏双轨 |
| `sync_git.py` | `09c18736` | `3f8febe8` | +3/-2，只推 `days-public/`；本地 `days/`（含真实路径与机器名）永不进公开仓库 |
| `README.md` | `45a6a37a` | `715b5cd5` | +88/-48，双轨同步 + 脱敏说明 |

**唯一不能直接搬的代码点**：`run_daily.py` 的 `_pid_alive()` 用 `tasklist /FI "PID eq %d"`，Linux 上会抛异常，需改写为 `os.kill(pid, 0)` 或探测 `/proc/<pid>`。

**配套两件事**：Linux 只有 `~/.dsh/journal/days/`，需新建 `days-public/`；迁移前先 `cp -a` 备份 Linux 的 `journal/`（一小时内可回滚）。

## B. 包版本落后（3 个）

`billion-context` 0.1.209 → `^0.1.212`；`ds-harness-remote` 0.5.17 → `^0.5.22`；`dsh-deja` 0.23.0 → `^0.23.1`。

## C. Windows 新装、Linux 没有（4 个，按需取）

`@weibaohui/dsh-smart-title@0.1.9`（Windows 已注释停用旧 `session-title-llm` row）、`dsh-llm-latency`（`github:shengbinxu/dsh-llm-latency`）、`dsh-scroll-boost@^0.6.0`、`@lanbaolu/dsh-wechat-bridge@0.9.1`（Linux 用不上）。
`smart-title` 倾向先不动：Linux 侧已用 `dsh-quick-toc` + `dsh-better-sidebar`，功能面未必缺。

## D. 不该搬（附理由）

- **`journal-hook` row**：注释写明只为「本机 shell 在 Low IL」拉常驻 sampler；Linux 走 `dsh-journal-sampler.service`（AT-SPI），已在 running，搬过去等于重复拉进程。
- **`pwsh-sandbox` / `mcp-dsh-computer-use-win`**：Windows 专属；Linux 对应物是 `bash-sandbox`（已有）。
- **`fix-d-windowsapps.ps1` / `probe-*.ps1` / `remove-appxvolume-d.ps1` / `run-quiet.vbs` / `_task-backup-20261103/`**：D 盘 WindowsApps 修复与计划任务产物。
- **模型路由差异**（`claude-*` 8 个、`gemini-*` 5 个、`gpt-5.x` 5 个只在 Linux；`xiaomi/mimo-*` 3 个、`stealth/*`、`gpt-6-luna` 等只在 Windows）：取决于各机接的 provider/账号，搬过去只制造无效路由。
- **`cordis.patch.yml` 整文件**：两机依赖路径与插件集不同，只能按 row id 增量合。

## 顺带

Linux 的 `PLAN.d/machine-env/` 缺 `two-machine-sync.md`（11-02 之后在 Windows 写的双机白名单/黑名单与生效边界），应同步过去。

## 关联

- 同机的 0.2.2-rc.1 升级执行记录与回滚手段：`.dsh/PLAN.d/machine-env/dsh-upgrade-20261107.md`（§6.5 thinking-guard registry tarball 本身损坏需本地打补丁，§6.6 执行与验收）。
- 双机同步脚本自身的设计与加固史：文档 `46fe5f9c-663f-494e-b248-c642a981352d`。
