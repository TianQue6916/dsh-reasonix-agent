---
id: "b9833dee-0d64-4002-9441-e4f6948b8a06"
title: "billion-context 写入放大治理落地：jsonWriter=off 配置 + index.db 每日在线备份（2026-11-11）"
description: "在上游 #6058 实测（636→124–184 GiB/天）支撑下落地 A 档治理：只加 storage.jsonWriter=\"off\"（待重启 DSH 生效，含子进程环境块继承的坑）、用 SQLite 在线 backup API 建 dsh-bili-backup 每日备份任务（4.2s/998 MB）、恢复与验证口径、B/C/D 暂不动的理由。承接 doc c45d4b84。"
status: "active"
created_at: "2026-11-10T18:51:48.034Z"
updated_at: "2026-11-10T18:51:48.034Z"
content_hash: "9e711e26571f98fc79c5efe0d495ddd171d0115d9926cf211648d18eafc35a04"
source_paths:
  - ".config/billion-context/billion-context.json"
  - ".local/share/billion-context/sessions/index.db"
  - ".dsh-lab/tools/backup-bili-index.py"
  - ".dsh-lab/backups/bili-index"
  - ".dsh-lab/logs/bili-io.csv"
  - ".dsh/sessions"
session_ids:
  - "f2cbc3dd-8096-4aac-98cc-90230dbf3bfa"
memory_body_ids:
  []
---

# billion-context 写入放大治理落地（2026-11-11）

承接 [billion-context 存储层磁盘写入定位](doc:c45d4b84-c226-4f7e-9e7b-9107354671c6)（`index.db-wal` 799 次/秒 + 两个快照 JSON 全量原子写）。
本文只记**治理动作与代价**，不重复归因过程。

## 外部证据：上游 issue #6058（ranxianglei/billion-context）

- 正文 11,123 字符，31 天实测，环境与本机同构：Windows 11 x64 / node v24.16.0 / billion-context 0.1.213 / DSH desktop profile 插件安装 / `storage.unified=full`。
- 盘为 Crucial P3 Plus 1TB（QLC，TBW 220 TB），31 天写掉 21.15 TB ≈ **682.6 GB/天**，是前 4,124 通电小时均速（4.19 GB/h）的 8.25 倍。
- 120 s ETW 归因：`System` (pid 4) 1,800.7 MB = 74.9%，`node`(bili) 438.1 MB = 18.2%，DSH 65.1 MB = 2.7%。
- 300 s 对账窗口：SMART 记 684.6 MB，文件系统层只能解释 9.8 MB（**1.4%**）—— 98.6% 是 SQLite 页级覆写，mtime 变、size 不变，目录扫描不可见。与本机 45 s Procmon 观测（`index.db-wal` 35,966 次写、`index.db` 16,074 次写，尺寸零变化）一致。

四档降幅（GiB/天）：问题期 636 → **A: jsonWriter off 124–184** → A+B（三快照接 zstd）102–125 → A+B+C（debounce 500 ms→30 s）76–192（中枢 190）。
**结论：A 一步砍 70–80%；C 的收益存疑（A+B+C 中枢反高于 A+B），且 B/C/D 全要改 `dist/index.js`（`var PERSIST_DEBOUNCE_MS2=500` 无 env 入口）。**

## 关键坑：env 层开关必须重启整个 DSH

bili 是 DSH host 的**子进程**；Windows 子进程继承父进程环境块，不读注册表 User env。host 跑起来之后再 `setx`，新 spawn 的 bili 收不到（issue 作者设 `BILI_SNAP_DEBOUNCE_MS=30000` 完全无效即此因）。所有 env 开关（`BILI_STORAGE_*`、`BILI_SNAPSHOT_*`）都要重启 DSH，不是重启 bili。

## 已落地动作 A：配置级 `storage.jsonWriter = "off"`

```jsonc
// ~/.config/billion-context/billion-context.json（工作区相对 .config/billion-context/billion-context.json）
{
  "providers": {},
  "compress": { /* 原样不动 */ },
  "storage": { "jsonWriter": "off" }
}
```

- 备份：同目录 `billion-context.json.bak-20261111-0240-pre-jsonwriter-off`。
- 校验：`python -c "import json; json.load(...)"` OK；`compress`/`providers` 段未变（只新增 `storage` 段）。
- 生效：`jsonWriterOff` 在构造时求值一次 ⇒ **下次自然重启 DSH 才生效**，改完不重启仍是旧行为。未采用 `POST /__bili/shutdown`（宿主 40 s 内重 spawn，期间助手可能失联），用户选择「下次重启生效」。
- 前提已满足：`storage.unified` 默认 `full`（#3818 flip），否则 `jsonWriter=off` 会被忽略并告警。
- 回滚：删掉 `storage` 段或改回 `"on"`，无需其他动作。

### 语义与代价（用户要求「讲清代价」才定的）

bili 存的是**压缩状态**（压缩块/摘要/被折掉原话缓存/前缀哈希），不是对话原文。`unified=full` 下读路径只读 `index.db`，`sessions/**/*.json`（725 个 / 1.3 GB）是**只写不读**的信封；`jsonWriter=off` 停的是这个空转写。

代价只有一个：**`index.db` 成为唯一副本**。最坏情况 = 压缩状态丢失 → bili 重压一遍（多花 token/时间）+ 前缀缓存命中率短时下降；**对话原文在 `~/.dsh/sessions/<ws>/<id>/session.v4.jsonl.zstd`，不受影响**；`session-order` / `prefix-affinity` 两个快照也不受 `jsonWriter` 管。
概率：WAL 保证提交原子性，每次打开还跑 `PRAGMA quick_check`；剩坏道 / NTFS 元数据损坏 / bili 自身写脏页三类风险。**因此配套备份把风险压到可忽略。**

## 已落地动作 B：index.db 每日在线备份

- 脚本：`.dsh-lab/tools/backup-bili-index.py`；日志/产物：`.dsh-lab/backups/bili-index/index-YYYYMMDD-HHMM.db` + 同名 `.log`。
- 计划任务：`dsh-bili-backup`，State `Ready`，首次 NextRunTime 2026-11-11 04:00，保留最近 4 份。
- 手测：`2026-11-11 02:45:10 OK index-20261111-0245.db 998.2 MB -> 998.2 MB in 4.2s tables=12`。
- **为什么不是 `Copy-Item`**：WAL 模式下磁盘上可能是「`index.db` 落后 + 最新改动在 `index.db-wal`」，裸拷 = 旧 db + 丢 wal，恢复即丢最近写入。脚本走 SQLite **在线备份 API `Connection.backup()`**（页级拷贝 + 目标端独立事务），4.2 s 完成，对 bili 只持很短共享锁。
- 成本：998 MB × 4 份 ≈ 4 GB；C 盘剩 ~51 GB 可容纳。

### 恢复步骤（真出事才用）

1. 关 DSH。
2. 备份文件改名成 `index.db`，覆盖 `.local/share/billion-context/sessions/index.db`。
3. **同时删掉同目录 `index.db-wal` 和 `index.db-shm`**（残留 wal 会污染恢复）。
4. 启动。

## 验证口径（重启后按顺序看）

```bash
# ① 信封是否停写（最关键判据：最新 mtime 停在重启那一刻）
find ~/.local/share/billion-context/sessions -name "*.json" -printf "%TY-%Tm-%Td %p\n" 2>/dev/null | sort -r | head -3
# ② 累计写入曲线（采样器 dsh-bili-io 每 5 分钟一行）
tail -20 ~/.dsh-lab/logs/bili-io.csv
# ③ NAND 硬数据（唯一 ground truth；短窗口 <120 s 不可信，写缓存会推迟计入）
~/.dsh-lab/tools/smartmontools/bin/smartctl.exe -a -d nvme /dev/sda | grep "Data Units Written"
```

判据：① 停止 ⇒ 生效；② `dshW_MB` 每小时增量从 ~2.7 GB/h 掉下来；③ 24 h 后日增量从 ~55 GB/天 下降。预期参考 #6058：降 70–80%（本机信封 725 个/1.3 GB 多于对方的 289 个/717 MB，理论上收益更大）。

若一周后 ③ 只降 ~20%，说明主体是 `index.db` 页级重写（#6058 剩余部分 98.6% 即此），需进 B/C 档 —— 改 `dist/index.js`，风险高一档。

## 相关上游条目

`#6058`（31 天实测主证据）、`#3049`（57 MB 快照为 +270 B 改动整份重写）、`#3275`（159× 放大 + `jsonWriter=off` 写零信封的测试钉）、`#5757`/`#5753`（六个 JSON sidecar 迁 `kv_store`，B/C 的终极替代）、`#5988`/`#5992`、`#5599`、`#3987`、`#5805`。
