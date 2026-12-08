---
id: "20737538-bf78-440a-aa2a-0a2b75a28316"
title: "2026-12-07 Linux 根分区 A 档实测回收 4.96 GB 与 /media/OS 归属更正（X1C7 自己的 Windows C 盘）"
description: "2026-12-07 Linux 根分区 A 档需 root 三项（snap/journal/apt）实测回收 4.96 GB 的前后数值；/media/OS 实为 X1C7 内置 NVMe NTFS 分区（非 USB 盘）的构成与 hiberfil 6.31 GB 必须回 Windows 用 powercfg 释放；sudo 与 sed -i 两处操作教训。"
status: "active"
created_at: "2026-12-06T16:59:17.717Z"
updated_at: "2026-12-06T16:59:17.717Z"
content_hash: "3250aeb6703bbe4731794d12058c17ec8a01451d538b236477f1d24ba5a5a0b2"
source_paths:
  - ".dsh-lab/ioaudit/DELETE-LEDGER.md"
  - ".dsh/.learn/run/linux-a-root.sh"
session_ids:
  - "42d0a91a-007d-432c-b97a-4cdf6afd2623"
memory_body_ids:
  []
---

# 2026-12-07：Linux 根分区 A 档执行结果 + /media/OS 归属更正

承接 `d1e72cc2-abb9-48cb-a50f-6c79b4461475`（双机清理台账制度、Linux 150G 根分区实况）与 `1c1ebdaf-ffa8-4f2f-8a76-b7808f81690a`（2026-10 的 85G 占用账本）中列出的候选。
本文只记**实际执行结果**与**一处归属更正**；台账正本在 Linux 侧 `~/.dsh-lab/ioaudit/DELETE-LEDGER.md`，脚本在 `~/.dsh/.learn/run/linux-a-root.sh`。

## 1. /media/OS 不是 USB 盘，是 X1C7 自己的 Windows C 盘

`df -B1` + mount 实测：

```
/dev/nvme0n1p3 on /media/OS type ntfs3 (rw,relatime,uid=1000,gid=1000,dmask=0022,fmask=0022,windows_names,acl,iocharset=utf8,prealloc)
total 861,808,881,664 B (802.6 GiB)   used 508,668,788,736 B (473.7 GiB, 60%)   avail 353,140,092,928 B
```

**更正**：早先 `df1b40ac-ba2b-4209-a03b-c2cae1af06bb`（课程库超分）把 `/media/OS` 记为「小机 USB 直连盘」；实际是 X1C7 内置 NVMe 的第 3 分区，与 `linux-home`、`课程文件` 同属一台机器的双系统布局。查这块盘上的数据就是查那台机器自己的 Windows 侧。

一级构成（GB）：`课程文件/` 300.71、`wiki-data/` 49.14、`Windows/` 25.93、`Program Files/` 16.91、`Users/` 16.83、`Documents and Settings/` 16.83、`linux-home/` 10.46、`ProgramData/` 5.90、`Program Files (x86)/` 5.40、`System Volume Information/` 2.31。
`课程文件` 是 `~/桌面/课程文件` 的 symlink 目标；`Documents and Settings` 与 `Users` 同为 16.83 GB 但 inode 不同（5196 vs 116554），疑似 junction 重复计。

## 2. NTFS 系统文件与「必须回 Windows 做」的边界

| 文件 | 字节 | GB |
|---|---|---|
| `hiberfil.sys` | 6,768,906,240 | 6.31 |
| `pagefile.sys` | 1,073,741,824 | 1.00 |
| `swapfile.sys` | 16,777,216 | 0.016 |

- `$RECYCLE.BIN` 仅 516 B（Windows 回收站为空），无可回收项；`$Extend/` 只有 `$Deleted` / `$RmMetadata`，无大 USN 日志。
- 从 Linux 侧删 `hiberfil.sys` / `pagefile.sys` 会破坏 NTFS 一致性甚至让 Windows 无法启动，且 `ntfs3` 写入本身有已知风险。正确做法是回到该 Windows 里执行 `powercfg /h off`（释放 6.31 GB，代价是关闭快速启动）或 `powercfg /h /type reduced`。**这是跨不过的边界，必须由用户在 Windows 侧操作。**
- `du` 合计约 460 GB 与 `df` 的 473.7 GiB 差约 14–17 GB，候选为 VSS 卷影副本、NTFS 元数据、`Documents and Settings` 若为 junction 则重复计。

## 3. Linux 根分区 A 档（需 root）实测回收 ≈4.96 GB

`/dev/nvme0n1p5` 147G 总量：执行后 90G 已用 / 50G 可用（65%），此前可用 48G。

| 操作 | 前 | 后 | 回收 |
|---|---|---|---|
| 15 个「已禁用」snap revision | `/var/lib/snapd/snaps` 8.3 G | 5.0 G | **3.29 GB** |
| journal 真空 + `SystemMaxUse=200M` | 1.4 G | 195.2 M | **1.20 GB** |
| `/var/cache/apt/archives` | 501,372,396 B | 0 | **0.47 GB** |

snap 15/15 全部 OK（`snap remove <name> --revision` 逐条），剩 disabled = 0；最大两笔 gnome-46-2404 616 MB、pycharm-community 1393 MB。
journald 上限已由 `systemd-analyze cat-config systemd/journald.conf` 确认为无注释的 `SystemMaxUse=200M`；`systemctl show systemd-journald -p SystemMaxUse` 返回空是因为该 unit 不暴露此属性，**不代表未生效**。

## 4. 两个可复用的操作教训

1. **一条命令只做一次 sudo 提权**：多个 `sudo` 串在同一条命令里、用 heredoc 喂密码时，第一个 `sudo -S` 会把 stdin 里的密码整个取走，其后报 `Authentication failed` → `maximum 3 incorrect authentication attempts`。
2. **GNU `sed -i` 的后缀不能含 `-`**：`sed -i.bak-a-root` 报 `sed: -e 表达式 #1, 字符 9: 未知的命令："-"`，备份没生成、写入失败；且用 `s/^\[Journal\].*/[Journal]\nSystemMaxUse=200M/` 补修时若目标行已存在会插入两遍，改完必须核对重复行。

另记一处流程违规（已写入台账）：A 档三项因密码到达时间打断，是**先删后补记**，违反自定的「先记账，再删」。
