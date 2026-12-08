---
id: "d1e72cc2-abb9-48cb-a50f-6c79b4461475"
title: "2026-12-06/07 双机磁盘清理：删除台账制度、conda hardlink 算术核验、D 盘 95 个 junction 与 Linux 150G 根分区实况"
description: "本轮双机清理的结论与可复用判据：DELETE-LEDGER.md 台账制度（先记录后删除、五要素）、C/D 盘 A 档实测回收（C 60.39→95.82、D 164.55→205.13 GB）、conda pkgs 名义 7.01 GB 实释放 0.91 GB 的 hardlink 算术证明、D 盘 junction 95 个（裸扫虚高 353.77 GB）、PowerShell `Del` 撞别名致 29 项静默不执行、Linux 953.9G 盘实际只有 150G ext4 + 803G NTFS，以及待用户拍板项。"
status: "active"
created_at: "2026-12-06T16:32:04.234Z"
updated_at: "2026-12-06T16:32:04.234Z"
content_hash: "a5d0ecfbd10a09fce10fc2af04947dd9e711efa2e98d2594a42617a83657367f"
source_paths:
  - ".dsh-lab/ioaudit/DELETE-LEDGER.md"
session_ids:
  - "a2bf6d28-ebeb-46c6-95ec-30c0b8268273"
memory_body_ids:
  []
---

# 2026-12-06/07 双机磁盘清理：台账制度与三处估错更正

调查/执行起点：用户要求「先写删除记录再执行删除」，之后追加「顺便给 linux 的 1TB 作同样的清理探查」。
台账：`C:\Users\27063\.dsh-lab\ioaudit\DELETE-LEDGER.md`（本轮执行后 137 行，双机 md5 `67f62ad90301b7cb49878e5aae810e91` 一致）。

## 一、删除台账制度（可复用的操作流程）

顺序不可颠倒：**先写记录，再执行删除**。否则中途出事就没有可回溯的记录。

每条必须记五样：**谁授权的原话 / 时间 / 精确路径 / 为什么删 / 成品或重建路径**。

同时在 `~/.dsh/AGENTS.md` 立硬规则（342 → 360 行）：

> 判定「不是误删」的顺序：**先查记录 → 没有记录才可能是事故。**

配套教训：**删数据要连带检查指向它的脚本路径**。`install-mca.ps1` 的日志目录写死为 `.dsh\scratch\gugong`，该目录被清理后脚本一启动 `Start-Transcript` 就崩，直到实跑才发现。删目录前应 grep 引用它的脚本/配置。

台账里额外登记了「已确认不是误删」的历史事件，防止后续误判：
- D 盘扫描子代理报「有外部进程在删 `mcopt`」→ 误报，用户授权的 subagent；
- `D:\mcopt` 在扫描期间消失 → 同上；
- `reasonix\memory` 消失 → 是迁移，不是删除。

## 二、本轮 A 档实测账（2026-12-07 快照）

| 盘 | 起点 | 结束 | 净回收 |
|---|---|---|---|
| C: | 60.39 GB | 95.82 GB | +35.43 |
| D: | 164.55 GB | 205.13 GB | +40.58 |

主要项：`journeymap.log` 10.91 GB（游戏启动会重建为 0 并重新长）、mpv 分卷 2.71 GB、归档安装包 2.13 GB、`miniconda\pkgs` 名义 7.01 GB、`_wb\lald` 3.02 GB（18.065 译稿中间产物；恢复需从源 PDF 重渲染 434 页双 DPI + 重跑 OCR，高成本，不重建）。

## 三、conda pkgs 只释放 0.91 GB：hardlink 的算术证明

`pkgs` 目录删除后 D 盘只涨 16.66 GB，而账面合计 10.91 + 2.71 + 2.13 + 7.01 = 22.76 GB。精确对齐的是：

```
16.66 = 10.91(A1) + 2.71(A3) + 2.13(A4) + 0.91(A2)
```

机制：`envs\ocr_gpu\conda-meta\*.json` 里 89 个包记录 `link.type=1`（hardlink）、`link.source` 指向 `pkgs`。`pkgs`（45,788 文件 / 7.01 GB）与 `ocr_gpu`（44,075 文件 / 6.49 GB）共享同一批数据块，删目录项只断名字，簇仍被 env 占着。**要拿回那 6.10 GB 只能删 `envs\ocr_gpu` 本身**（OCR 环境，含 `libcublas-12.9.2.10`、`cudnn-9.17.0.29`、`torch_cuda`）。

**方法论教训（比结论更重要）**：用 `nlink>1` 抽样验证 hardlink 时，`os.walk` 前 3000 个文件全是 `conda-meta/*.json`、`Scripts` 这类小文件，采样为 0 会给出反向结论。**应当用盘位差值算术核验，而不是浅层抽样。**

## 四、D 盘 junction：95 个，不是 7 个

子代理报「7 个顶层 junction」，实际 `dir /AL D:\` 列出 **95 个**。裸扫 782.48 GB vs 去重后 428.71 GB，差 **353.77 GB**。

`D:\Program Files`、`D:\微信`、`D:\音乐`、`D:\照片`、`D:\System Volume Information`、`D:\miniconda`、`D:\steam` 等大量顶层项都是 junction（`D:\系统目录名 → D:\80-系统\...` 这类分层归档结构）。**以后任何 D 盘盘查必须过滤 reparse point，否则总量虚高 80% 以上。**

## 五、PowerShell 陷阱：`Del` 是内置别名

子代理把删除函数命名为 `Del`，被解析成 `Remove-Item` 的别名，**29 项全部没有执行且不报错**。改名 `DoDel` 才成功。本机 PowerShell 7 上自定义函数勿用 `Del` / `Ls` / `Cd` 等内置别名。

## 六、Linux「1TB」的实际账（部分，全量扫描当时仍在跑）

`nvme0n1` 953.9 GB 是**整盘**，不是 Linux 可用空间：

```
p1   260M  vfat  /boot/efi
p2    16M  微软保留
p3 802.6G  ntfs  /media/OS   474G 已用 / 329G 可用   ← Windows 的 C 盘
p4  1000M  ntfs  (WinRE)
p5  150G   ext4  /            92G 已用 / 48G 可用 (66%)  ← 真正的 Linux
```

在 Linux 侧清 `p3` 等于清 Windows 的 C 盘，那条线已在 Windows 侧处理过。Linux 可清理面只有 150G。

`/home/tianque` 一级大件：`.local` 15G（其中 `share` 8.7、`lib` 3.5、`node` 1.1、`node22.orig-20260831` 0.53）、`.dsh` 14G（`.learn` 8.9 含 mathlib，用户说 Lean 不动；`tmp` 1.7；`.git` 742M）、`.cache` 3.7G、`.elan` 3.1G（不动）、`data` 2.2G、`snap` 1.9G（有成对旧 revision：`gnome-46-2404/177`+`/184`、`pycharm-community/700`+`/716`）、`.reasonix` 1.7G。

`~/.local/share/Trash` **4.0 GB**，最大项 `数学分析` 3.9 GB / 74 文件（36 pdf + 27 srt + 8 mp4 + 2 mkv，目录 `01-讲义笔记 准备打印` / `02-完整讲义` / `03-习题集` / `04-复习资料` / `05-视频讲座`），原路径 `~/下载/数学分析`，2026-09-07 23:55 删除。**有组织、像正式资料，未擅自清空。**

## 七、待用户拍板（本轮结束时状态）

| 事项 | 大小 | 性质 |
|---|---|---|
| `D:\80-系统\miniconda\envs\ocr_gpu` | 6.49 GB | 删了才拿回 6.10 GB；OCR 环境 |
| Linux Trash 里的 `数学分析` | 3.9 GB | 三个月前删除的成套讲义/视频 |
| `D:\80-系统\System Volume Information` | ≈12.7 GB | VSS 卷影副本，需管理员实测（由 Used 与可读总量之差反推） |
| `gh-publish` | 5.04 GB | 是 `Desktop\课程文件` 的镜像，三仓 HEAD 未逐个核对 |
| `DXCache` 残留 `.nvph` | 32 MB | 被 `nvcontainer.exe` / `dwm.exe` 占用，不值得重启桌面会话 |

其他挂起项：`run-quiet.vbs:9` 只传一个参数（影响 8 个 dsh 任务）、Linux `memory-to-mnemon.py` 的 `mnemon.cmd: not found`（迁移前既有）、`install-mca.ps1` 当前无可用数据源。

## 相关文档

- C 盘/D 盘 junction 搬迁与零风险删除：[doc:ec78a1d0-3d09-481b-8393-d4467e989e67]
- Linux 根分区 85G 占用账本（2026-10-05）：[doc:1c1ebdaf-ffa8-4f2f-8a76-b7808f81690a]
- D 盘清理与 DeliveryOptimization 陷阱：[doc:4eef00de-23d0-46ac-a807-e6e34cecc71d]
