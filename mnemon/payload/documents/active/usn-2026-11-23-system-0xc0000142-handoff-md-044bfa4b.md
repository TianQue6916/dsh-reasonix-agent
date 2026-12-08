---
id: "044bfa4b-c095-43dd-8f8f-8f8a70a14fd4"
title: "USN 采集双任务架构（2026-11-23）：SYSTEM 导出 + 用户会话聚合、0xC0000142 排除实验、HANDOFF.md 索引"
description: "本机 ioaudit 的 USN 采集从「手动 pythonw daemon」改为两个计划任务（SYSTEM 跑 fsutil 导出、用户会话跑 Python 聚合），含 0xC0000142 的四组排除实验、_tskey 定义顺序 bug、半截 CSV 守卫、以及 358 行交接文档 HANDOFF.md 的章节索引与关键结论。"
status: "active"
created_at: "2026-11-22T17:02:22.115Z"
updated_at: "2026-11-22T17:02:22.115Z"
content_hash: "605557b8958d5c607577120959fa89972a0e3b5430b5fc6b46f5d8903396cfe0"
source_paths:
  - ".dsh-lab/ioaudit/HANDOFF.md"
  - ".dsh-lab/ioaudit/usn-run.py"
  - ".dsh-lab/ioaudit/logs/usn.log"
  - ".dsh-lab/ioaudit/data/usn-20261122.jsonl"
  - ".dsh-lab/ioaudit/data/usn-20261123.jsonl"
session_ids:
  - "614c597d-0e32-4d98-8292-ff8e4d5023af"
memory_body_ids:
  []
---

# USN 采集双任务架构（2026-11-23）

承接 `df70cfe1`（InventorySvc 关停的 A/B 实效与 QLC 寿命模型）与 `18786d4a`（字节数归因、ETW 路线作废）。本篇只记那两条之后新落地的**采集架构**与**交接文档**，不重复其结论。

## 一、结论

原来的 `usn-daemon.py --hours 10`（`pythonw.exe` + `Start-Process -Verb RunAs`，脱离 dsh 的 Job Object）**已退场**：关机即断，一轮只兑现 3 个 tick。现在换成两个计划任务，职责按「谁能跑什么」切开：

```
dsh-usn-export     SYSTEM / ServiceAccount / Highest
                   AtStartup + 每 30 min
                   cmd.exe /c fsutil usn readjournal C: csv  > data\_raw.csv
                            ↓ 约 70 s，产出 80–87 MB
dsh-usn-aggregate  27063 / Interactive / Limited
                   AtLogOn + 每 30 min
                   python.exe -u usn-run.py --aggregate-only data\_raw.csv
                            ↓ 约 5 s
                   data\usn-YYYYMMDD.jsonl  →  自动删除 _raw.csv
```

任务名不要带 `-` 前缀混淆：查询时 `dsh-usn-export` 在非提权会话里 `Get-ScheduledTask` 报「找不到属性 TaskName 等效的对象」、`Get-ScheduledTaskInfo` 报「拒绝访问」—— **这是 SYSTEM 账户任务的正常表现，不是没装上**，查它必须提权。

## 二、为什么拆两个任务：0xC0000142 的四组排除实验

同一个 SYSTEM 账户下跑四种 action，是唯一干净的判据：

| # | action | Last Result | 产物 |
|---|---|---|---|
| 1 | `cmd.exe /c echo > _t1.txt` | 0 | ✓ |
| 2 | `python.exe -c "open(...).write(...)"` | **-1073741502** = `0xC0000142` | ✗ |
| 3 | `cmd.exe /c fsutil usn readjournal C: csv > _t3.txt` | 267009（运行中） | ✓ 18 MB |
| 4 | `pythonw.exe -c "open(...).write(...)"` | 1 | ✗ |

三条结论：
1. **SYSTEM 会话本身没问题**（`cmd.exe` 正常写文件）。
2. **`fsutil usn readjournal` 在 SYSTEM 下完全可用**（一次导出 18 MB）。
3. **只有 Python 起不来**，`python.exe` 与 `pythonw.exe` 同样失败。

同时证伪两条流传解释：
- 「0xC0000142 是因为链了 `user32.dll`，Session 0 联系不上 window station」——`objdump -p` 查导入表，`python.exe` / `pythonw.exe` / `run-hidden.exe` **都不导入 `user32`/`gdi32`/`shell32`**，不适用。
- 「火绒 HIPS 拦截 SYSTEM 会话进程创建」——`cmd.exe` 和 `fsutil` 在同一条路径上跑得好好的，不成立。
- 真实原因（哪个 DLL 的 `DllMain` 返回 FALSE）没继续挖，要 `LoaderSnaps`，成本不划算；拆任务已足够。

## 三、usn-run.py 的两处改动

- 新增 `--aggregate-only <csv>`：只读指定 CSV、按 mtime 定日期、聚合完就删；配套 `main()` 里保留原有的 export→aggregate→删 CSV 路径，两条入口共用 `aggregate()`。
- **半截 CSV 守卫**：`_raw.csv` 必须 `size > 1 MB` 且 `mtime` 距今超过 120 s 才处理，否则日志写「疑似仍在写，跳过」。两个任务都每 30 min，A 从开机时刻起算、B 从登录时刻起算，天然错开，但概率错开不等于工程保证。

验证手法（可复现）：造一个刚写完的 `_raw.csv` → 应跳过；再把 mtime 调到 5 分钟前 → 应正常聚合。两次都试过，日志分别出现「距上次修改仅 0s，疑似仍在写，跳过」和 `aggregate ok`。

### 踩过的 bug：函数 append 到文件末尾

11-19 修 `ts_min/ts_max` 字符串比较时把 `_tskey()` 追加到了文件末尾，而 `if __name__ == '__main__':` 在第 109 行、`_tskey` 在第 112 行 —— 模块加载先执行 `main()`，此时名字还没绑定，重启后第一个 tick 直接 `aggregate exception: name '_tskey' is not defined`，**该 tick 的数据（CSV 生成后聚合失败即被删）永久丢失**。`py_compile` 查不出名字绑定，所以没拦住。修法是把整块移到第 11 行（`def log` 之前），手跑 `_tskey('2026/11/16 4:10:58') < _tskey('2026/11/16 13:35:17') → True` 确认。

## 四、首次全链路实跑（2026-11-23 00:50）

```
00:50:22  A/B 注册完成，A 触发
00:51:32  A result: _raw.csv size=84,078,163
00:51:32  B 触发
00:51:57  B result: _raw.csv 已被删除
aggregate ok: 363,133 records, 101,856 files, 2026/11/22 21:42:28 -> 2026/11/23 0:51:24
```

`101,856 文件` 比手动模式的 16,419 多 6 倍，因为 journal 窗口覆盖 3 小时而非 2.3 小时。**尚未验证的是自动触发那一跳**（下一跳应在 01:20/01:21 左右，判据是 `logs/usn.log` 多出两组 `=== tick start ===` / `aggregate ok`）。

## 五、同期数据与仍然归因不到的部分

11-22 物理盘写入 **89.6 GB / 11.3 h = 7.91 GB/h**，是 11-19 以来量最大的一天（11-21 是 64.6 GB / 23.9 h = 2.70）。两个尖峰 43.26 GB/h（03:26）与 28.91 GB/h（04:01）都落在 USN 抓到的窗口内，但 top 仍是 `host.log`（226,950 次 / 2.33 h ≈ 27 次/秒，文件仅 2,079,367 B ⇒ 平均每次 9 字节）与 `disk_analysis.db`（929,792 B × 4,099 次）。

按「次数 × 大小」上界合计约 3.9 GB，而同期物理写 37.3 GB —— **33.4 GB 无任何文件认领**。这不是新发现，是把既有结论再钉一次：mmap 脏页回写、`$Mft`、`$LogFile`、pagefile 这几条路径不产生 USN 记录，要碰只能 ETW（20 s 观测成本 1.36 GB，无法长跑）或内核计数（不含文件维度）。

另一个附带事实：`disk_analysis.db-journal` 本轮 18,432 次 vs 11-16 的 345,339 次，差 19 倍 ⇒ **MSPCManager 不是每夜全盘扫描，是间歇性的**，10 小时窗口不保证撞上。

`bili-io.csv` 的 `dshW_MB` 列已失效：按进程名 `DeepSeek Harness*` 匹配，而 dsh 实际跑在独立 `node.exe` 里，11-22 全部 138 行无一行 > 0；要看 dsh 写入只能靠 `ioaudit` 的 `proc-*.csv`。

## 六、交接文档

`C:\Users\27063\.dsh-lab\ioaudit\HANDOFF.md` —— 358 行 / 26,626 字节 / UTF-8 无 BOM / LF。九节：0 一句话；1 目标演变（三次 pivot 及驱动它的硬证据）；2 当前成绩（九个开机周期速率表 + 寿命全推导）；3 四个已落地改动（bili `jsonWriter: off`、bili dist patch `PERSIST_DEBOUNCE_MS` 500→5000、`InventorySvc` DISABLED、fluxscope 轮询+输入签名），每条含改在哪/备份/效果/上游依据/风险/回滚；4 采集体系；5 测量陷阱清单（计数器 8 条、USN 7 条、工具 8 条、工程 6 条）；6 未完成 4+5 项；7 存活验证命令；8 上游与社区资料；9 给下一个会话的三条路。

其中两节是防复发用的：**5.4 工程类**（函数 append 被 `__main__` 抢先执行、CRLF 文件替换要按 `\r\n` 切分、`Start-Process -Verb RunAs` 会挂住 bash 调用须 `start //b`、`Get-ScheduledTask` 查不到 SYSTEM 任务是正常现象）；**5.2 方法学**——`SetBasicInformationFile` 只改 mtime 也被记成 `overwrite`，「次数 × 文件大小」会把 mtime 更新当全文件重写，曾据此得出 `Amcache.hve` 12.31 GB 的错误数字，且归一化把未归因部分按比例摊给 top9 使 top9 之和必然等于物理盘总量，属循环论证。
