---
id: "ef45de06-37f7-4862-bf68-9610a34a2605"
title: "课程文件桌面克隆化收口：三处 clone 对齐、1887→20 n-gram 去重、开机自启四设置与 run-hidden 陷阱（2026-11-23）"
description: "课程资产同步的收口阶段记录：桌面三处 pull-only clone 与 33 个位点对齐、md5 独有 1887 与内容独有 20 的 n-gram 判定、Windows schtasks 四项开机设置与 Low IL 提权绕法、wscript 取代 run-hidden 的失败原因、四路 HEAD 往返验收，以及 12 个旧 clone 的 ahead=0 盘查与 C 类脏工作树红线。"
status: "active"
created_at: "2026-11-22T20:02:08.864Z"
updated_at: "2026-11-22T20:02:08.864Z"
content_hash: "a80c3c25eb37e4df3f89114555436149cccacb74fed4441cb70796ea7d53ffdc"
source_paths:
  - ".dsh/plans/handoff-2026-11-23-0309.md"
  - ".dsh/sync-courses.vbs"
  - ".dsh/tmp/sync-task.xml"
session_ids:
  - "d2366fb9-6754-41bb-9971-cb55651ab4c3"
memory_body_ids:
  []
---

# 课程文件桌面克隆化收口（2026-11-23）

来源会话：2026-11-23 03:09–04:00，交接文档 `C:\Users\27063\.dsh\plans\handoff-2026-11-23-0309.md`（421 行 / 12 节 / 控制字符 0）。
前置文档：`7e0ed29a`（GitHub main 单一真相源 + 30 分钟拉取的架构与红线）、`fc96db44`（PDF 与译文同目录、两张清单）。

## 1. 收口时的最终状态

| 项 | 数值 |
|---|---|
| 课程仓 | 12 个，全部 `HEAD == origin`；596 个 md / 117.25 MB |
| 图片 | 766 张 base64 内嵌 / 96.11 MB，verify 全绿；LaLFD 补插 27 个槽位 |
| PDF | 150 次 `git mv` 后 224 → 223，138 个严格同名，已 push |
| 清单 | `TODO_translate` 40 条、`TODO_sources` 341 条 |
| 桌面 clone | 三处，33 个位点逐一验证对齐 |

## 2. 三处 pull-only clone

| 位置 | 注意 |
|---|---|
| `D:\Desktop\课程文件\` | `C:\Users\27063\Desktop` 是 **junction → `D:\Desktop`**，查路径须解析真实路径，否则会误判「两处」 |
| `/home/tianque/桌面/课程文件/` | symlink，查文件要 `-L` |
| `/media/OS/课程文件/课程仓镜像/` | 视频盘镜像（297 GB / 486 mp4） |

旧结构未删只是迁走：`D:\90-归档\课程文件_old_20261123\`（3.2 GB）+ Linux 同路径（729 MB）。

## 3. 内容合并：md5 独有 1887 ≠ 内容独有 1887

- 按 md5 / 文件名比对，桌面有 1887 个「独有」md；去空白后做 8-gram containment，真正新增只有 **20** 个（16 新增 + 6 替换），另 **58 条 cont ≥ 0.97 判重复未导入**。
- 原因：桌面存的是 `.bilingual.md` 加工件，仓库存的是成品中文版，逐字相同只差文件名与换行。
- 规则：跨端判重一律按内容 n-gram containment，不按 hash、不按文件名。此条已进 `~/.dsh/AGENTS.md` 铁律。

## 4. 定时拉取：日常 + 开机两路，电池无关

- **Windows**：schtasks 任务 `课程文件同步`，`wscript.exe` → `pwsh -File sync-courses.ps1`（VBS 在 `C:\Users\27063\.dsh\sync-courses.vbs`）。终态四项实测：`StartWhenAvailable=True`、`DisallowStartIfOnBatteries=False`、`StopIfGoingOnBatteries=False`、Triggers = BootTrigger + TimeTrigger(PT30M)；`Last Result: 0`，日志 `最新=11 已更新=0 脏=0 错误=0`。
- **Linux**：crontab `*/30 * * * * /home/tianque/sync-courses.sh` + `@reboot sleep 90 && /home/tianque/sync-courses.sh`；`systemctl is-enabled cron` = enabled + active。
- **兜底层**：Windows 启动文件夹 `课程文件同步_开机补跑.vbs`（登录后 90 秒，`wscript` 隐藏窗口），任务被删也有备份入口。

### 4.1 `run-hidden.exe` 不能用于这条链路

它启动的子进程 token 受限（`whoami` 输出为空），写 `.git/FETCH_HEAD` 直接 `Permission denied`，11 个仓全失败；`-WindowStyle Hidden` 也不算真隐藏。换 `wscript.exe`（GUI 子系统 + 正常 token）后一次通过。

### 4.2 `Access is denied` 的提权绕法

普通进程在 Low IL，`Set-ScheduledTask` 与 `schtasks /create /xml` 都写不了 `C:\Windows\System32\Tasks\`（与账户归属无关，任务本身是 SID …1001 + `InteractiveToken`）。可行路径：**导出 XML → Python 改字段 → `Start-Process -Verb RunAs` 提权执行 `schtasks /create /xml <file> /f`**。改好的 XML 留在 `C:\Users\27063\.dsh\tmp\sync-task.xml`，落地后必须回读 `Get-ScheduledTask` 四个字段复核，不能只看退出码。

## 5. 端到端往返验收（比「日志无错误」可信）

```
改 marker → commit → push  = 8e3e5fe
Win 同步 → marker=1；Linux 同步 ×2 → marker=1
四路 HEAD = 8e3e5fe5d5f8a40effe706114d98d4c696e8d22e   ✓
git revert + push          = a8ac7bf
两边再同步 → marker=0
四路 HEAD = a8ac7bfcacd4e6e409607f0204afdd0ca499c324   ✓
```

## 6. 旧 clone 盘查（`/media/OS/linux-home/课程资料/`）

- 实际是 **12 个**不是 13 个（第 13 个在该路径定位不到，未猜）。挂载为 **ntfs3**（`/dev/nvme0n1p3`）不是 ext4，git 调用需 `-c safe.directory='*'`。
- 12 个 remote 全部 fetch 成功，`rev-list --count @{u}..HEAD` 逐一无输出 ⇒ **ahead 全 0，无独有 commit**。
- **A 类 3 个**（纯落后 + 干净）已 `mv` 到 `90-归档/旧clone_20261123/`（320 MB，**零 `rm`**）：CSAPP(behind 5)、`Introduction-to-Algorithms-codetry`(behind 4, 628 文件 + 97 ignored)、`18.06`(behind 4)；归档后 `git log`/`status`/`fsck` 正常。
- **C 类 9 个**（工作树脏）一律未动：`D` 态几乎全是字幕（`*.zh.srt` / `05-subtitles`），`??` 几乎全是译本（`教材译/` / `*.bilingual.md`）。

## 7. 下一轮的红线（写死的判据）

1. C 类 9 个：先对 `??` 与 `D`（`D` 用 `git cat-file` 取回原内容）算去空白 8-gram containment，`≥ 0.97` 才可弃，`< 0.97` 必须先合并进主仓库；全部确认无独有才归档。
2. `.gitattributes` 行尾规范化（`core.autocrlf` 未修，已知半天以内的活）。
3. LaLFD 的 8 处 + 51 处图仍阻塞于缺 Strang 原书 PDF。
4. 两份 `课程文件_old_20261123` 是否压缩待用户拍板。

## 8. 环境硬事实（写错会「假成功」）

Python 在低权限下运行；查 symlink 内容要 `-L`；`core.quotepath` 会造成「假 0」；`origin` 引用会过期，比对前先 `fetch`；JSON 解码在本环境有坑；`core.autocrlf` 尚未统一。方法论教训：**不按名字下结论**（同日三人各错一次），口径必须先声明再统计。
