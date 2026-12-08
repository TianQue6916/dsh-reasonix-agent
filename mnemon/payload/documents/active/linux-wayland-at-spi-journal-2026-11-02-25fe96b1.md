---
id: "25fe96b1-9f73-42af-8fe6-ced5f4139d20"
title: "Linux (Wayland/AT-SPI) 可见窗口采样落地 + journal 流水线四处修复（2026-11-02）"
description: "2026-11-02 实现记录：Linux 侧 Wayland 无前台窗口 API，改用 AT-SPI 记录\"可见窗口集合\"（vis 快照）+ A3 段，systemd user service 常驻；同期修复 session mtime 过滤吞历史指令、锁文件 pid 存活判定、sampler 误判自身已在运行，以及 days/days-public 双轨脱敏与 .git 重建 force push。含未验证项与真前台窗口的取舍。"
status: "active"
created_at: "2026-11-02T09:43:14.538Z"
updated_at: "2026-11-02T09:43:14.538Z"
content_hash: "e086779fab52991b4038e1f50df25fca78036df071c3c9ae99a4f564aa9a3b22"
source_paths:
  - ".dsh/storages/tools/journal/sampler_linux.py"
  - ".dsh/storages/tools/journal/aggregate.py"
  - ".dsh/storages/tools/journal/diarist.py"
  - ".dsh/storages/tools/journal/run_daily.py"
  - ".dsh/journal/activity/linux"
  - ".dsh/journal/days"
session_ids:
  - "1a5afd1b-9b89-4b0f-b627-2f42c8120961"
memory_body_ids:
  []
---

# Linux 侧可见窗口采样落地 + journal 流水线修复（2026-11-02）

**性质**：实现交接 + 运维 procedure，含踩坑后定下的判定标准 rationale。
前置实现记录见 `9a379d5a-e0a5-47b5-926f-f876f7a1b3e6`（sampler/aggregate/diarist/run_daily 四件套与 GitHub diary 仓库 push）；本文只记 2026-11-02 这一轮新增与修正的部分。

## 1. 起点：Linux 侧其实一直没在采

不是"数据传不过来"。Linux 的 `activity/` 目录里只有 2026-10-28、2026-10-30 两个旧文件，之后全空——sampler 进程压根没跑。判断依据是 `pgrep` 无输出 + activity 文件列表 + log 里只有 `already running` 与旧的 start 行。

## 2. Wayland 下拿"前台窗口"的四条路，实测只有 AT-SPI 通

| 尝试 | 结果 |
|---|---|
| `_NET_ACTIVE_WINDOW` | 指向 `0x600003`，`xprop -id` 取不到任何属性——那是 gnome-shell 自己的窗口 |
| `_NET_CLIENT_LIST` / `wmctrl -l` | 全场只有一个 `0x00e0000f WPS Office`（XWayland 兼容窗口），原生 Wayland 窗口不在 X 层 |
| `org.gnome.Shell.Introspect.GetWindows` | `GDBus … AccessDenied: GetWindows is not allowed`，GNOME 默认禁 |
| **AT-SPI（gi GIRepository 加载 Atspi）** | **通**。枚举到 15 个 app，含 `marktext \| 度量三公理-只依赖-疑问与解答.md` |

`xprintidle` 未安装；`pyatspi` 模块缺失（要用的是 GIRepository 版 Atspi，不是 pyatspi）。

**方案决定**：Linux 版采**可见窗口集合**（`k="vis"`，一条快照带 `wins: [[app, title], …]`），不采前台窗口。rationale 来自用户最初的目标表述——"打开某课程文档一段时间，说明我在学这个"；打开着即证据，够用。代价是不知道哪个窗口真在前台，因此日记措辞必须写"打开着"而非"一直在看"，不夸大成学习时长。

**未走的路**：要真前台得上 GNOME 扩展（如 window-calls）。已向用户说明取舍，是否上扩展待用户拍板，本方案不阻塞。

## 3. 流水线相应改动

- `aggregate.py` 支持 `k="vis"`，新增 `vis_spans`（可见窗口时段）与兜底（未闭合 vis 段按段落收尾）。
- `diarist.py` 新增 A3 段规则：输出"可见窗口段（Linux/AT-SPI：打开着的应用与文档，非前台）"，与 A 段（活跃时长）分开，避免混算。
- Linux 侧旧 activity 文件迁入 `activity/linux/` 子目录，Windows 侧按同结构合并，`per_host` 区分 win/linux。
- 部署为 systemd **user** service 并 enable：`~/.config/systemd/user/dsh-journal-sampler.service`（`default.target.wants` 已链接），验证 `active` 且日志有 `初始可见窗口 N 个`。服务脚本传入 `DISPLAY=:0` 与 XAUTHORITY，因为 user service 环境下这两个变量不自带。
- Windows 侧 `activity/linux/` 当前是**手工 scp** 过去的，自动通道（`sync_dsh.py --sync`）尚未在 Linux 实跑。

## 4. 同一轮修掉的三个真 bug

1. **session 扫描按 mtime 过滤吞历史**：长会话的 mtime 会漂到最后写入那天，导致早期指令整段消失（2026-10-25 从 84 条变 9 条）。改为全量扫描后恢复，代价是每次多约 25 秒——一天一次可接受。**教训**：用 mtime 做"这天有没有内容"的判据在有追加写入的文件上不成立。
2. **`_acquire_lock` 只看锁文件年龄（30 分钟）**：进程被 kill 后要干等半小时。改为读锁里记录的 pid 判存活。踩坑现场：连续 `skip: locked` 三天。
3. **`sampler_linux.py` 的 `already_running()` 误判自身**：原判据是"命令行含脚本名"，而 `ssh host '… sampler_linux.py …'` 那条 bash 的命令行里也有，于是新起的进程把自己判成"已在运行"直接退出。改为要求 `argv[0]` 是 python 且参数以脚本名结尾。

## 5. 脱敏与公开仓库

`sanitize.py` 双轨：`days/` 本地全量，`days-public/` 脱敏后进公开仓库。9 篇公开版残留标识计数 0。早期提交推过未脱敏的 `days/`，因此 `.git` 重建 + force push 覆盖远端历史，本地备份 `.git-backup-20261102-pre-scrub`。

## 6. 收盘状态与未验证项

```
本地 9 篇 | 公开 9 篇 | win 采样 5 天 | linux 采样 3 天 | win sampler 1 个进程
```

- **未验证**：Windows 侧 journal-hook 在真实 dsh 启动路径上是否生效（插件本身验过，但没验过挂在 dsh boot 里）。需重启一次 dsh。
- **未验证**：Linux 上 `sync_dsh.py --sync` 自动同步通道，只能在 Linux 上实跑。
- **已知局限**：AT-SPI 只能证明窗口开着；gnome-shell 常驻会让 ACTIVE 永远指向它；短时段（如 5 min）不足以判定课程归属，日记中不下结论。
