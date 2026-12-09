---
id: "7e61f333-7b4b-4015-a6b4-737130a4be66"
title: "SRT 批量并发翻译：用自写 par_translate.py 替代 seconv 串行引擎（参数、校验、实测）"
description: "seconv 5.4.0 不能把单个 srt 拆批并发（整文件串行，678 条 50 分钟才到 50%），改为自写 par_translate.py：按 batch=12 切批、16 workers 并发、`<br />.<br />` 分隔协议、条数/时间轴校验；V13 678 条 62 秒（10.9 条/秒），11 讲 9,049 条约 13 分钟完成并覆盖双机。"
status: "active"
created_at: "2026-12-09T11:04:02.902Z"
updated_at: "2026-12-09T11:04:02.902Z"
content_hash: "b608f3cc75030ce4f69255abfe5ea2d722d11ffb39e52e06126bf49fec05d0e6"
source_paths:
  - ".dsh/.learn/run/se-cli/par_translate.py"
session_ids:
  - "a0a38a0b-f853-4e2b-9754-5bee3d7e4d76"
memory_body_ids:
  []
---

# SRT 批量并发翻译：par_translate.py

> 关联：`10ac1385-68e1-4fdb-b1f7-08d14526d7e0`（seconv 规范化配方、term 加注 prompt、reasoning token 成本根因）。
> 本文只记「翻译引擎换成自写并发脚本」这一层；seconv 仍只负责规范化。

## 问题
seconv 5.4.0 **不支持单文件内分批**，只能整文件串行；起 4 路进程共享同一上游，每路速率降到约 1/4，总吞吐不增。
V13（678 条）跑了 50 分钟才到 50%，11 讲估计 8 小时以上。

## 现成方案（评估过，未采用）
- `machinewrapped/llm-subtrans`：`--batchsize` 切批并发（MIT，活跃）。
- `rockbenben/subtitle-translator`：CLI 并发。
未采用原因：换工具要重验 prompt 与术语规则；自写脚本能复用已锁死的 prompt。

## 实现（`par_translate.py`，约 40 行核心）
- 切批：每条 srt 按 `batch=12` 切块，每块一次请求。
- 并发：线程池，`workers=16`。
- 协议：条间用 `<br />.<br />` 分隔（prompt 里已锁死），按序号回填原时间轴。
- 容错：译出条数与批次不符 → 该批重试（初版有丢条 bug，60 条只回 55 条，修复后 60/60）。

## 关键实测
- 网关并发能力：8 路同时发，总耗时 21.7s，单请求约 20s ⇒ **服务端完全并行，互不拖慢**，可继续加并发。
- V13 全量 678 条：16 workers / 12 条每批，**62 秒**（10.9 条/秒）；后续各讲 10.2–13.5 条/秒。
- 总对比：seconv 11 讲 8 小时+ → 并发脚本约 13 分钟，约 40 倍。
- 翻译模型用 GLM-5.3-flash（`reasoning_tokens=0`）。用户明确要求「翻译不用思考」：思考开销只在 deepseek 系列，别把 reasoning 模型放进翻译链路。

## 验收协议（每讲都跑，不能省）
1. 源条数 == 译条数；
2. 逐条时间轴一致（错位数必须为 0）；
3. 抽查若干条确认含中文、术语 `中文（English）` 格式与全角标点未被破坏。

结果：V13–V23 共 11 讲 9,049 条，全部 源=译、错位 0（678/885/770/780/864/842/880/916/795/741/898）。

## 回写
- Windows 桌面 `视频/实分析100B/`：覆盖 `.en.srt` / `.cn.srt`（同目录留 `.bak` 作为回滚点，用户尚未决定是否删）。
- Linux 侧：`scp` 的引号嵌套会把远端路径当字面量，**改用 `ssh <host> "cat > path"` 管道写入**；写完全量比对条数与时间戳。
