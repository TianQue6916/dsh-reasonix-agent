---
id: "ce8b3416-9915-438a-9001-2c9e781ff9fc"
title: "Linux 真前台采样落地：dbus window-calls-extended 取代 AT-SPI + 「可用性 ≠ 瞬时状态」判定（2026-11-07）"
description: "2026-11-07 15:38 起 Linux sampler 从 AT-SPI 可见窗口集合切到 dbus 的 org.gnome.Shell.Extensions.WindowsExt.List() 取 focused 窗口，产出与 Windows 同语义的 k:\"sw\"；附「introspect 有接口 ≠ 能取 focused」导致的误判成因、诊断路径（采样在跑 vs 同步断）和两种语义并存无法回补的限制。部分反转 25fe96b1 的 AT-SPI 取舍。"
status: "active"
created_at: "2026-11-07T07:50:17.077Z"
updated_at: "2026-11-07T07:50:17.077Z"
content_hash: "290176d34dff29c51c4db6c2d51a90fa3c8b8ef8f2481bedc58a14417da2dbf9"
source_paths:
  - ".dsh/storages/tools/journal/sampler_linux.py"
  - ".dsh/storages/tools/journal/pull_remote.py"
  - ".dsh/storages/tools/journal/run_daily.py"
  - ".dsh/journal/activity/linux"
  - ".dsh/journal/days"
session_ids:
  - "d15a93fb-1d44-42af-9e50-899c56eced4a"
memory_body_ids:
  []
---

# Linux 真前台采样落地（2026-11-07）

**性质**：实现交接 + 判定标准 rationale。部分反转 `25fe96b1-9f73-42af-8fe6-ced5f4139d20`（2026-11-02 曾判定 Wayland 无前台 API、退而用 AT-SPI 记「可见窗口集合」，并把真前台列为未验证取舍）；双机分工与 `pull_remote.py` 的架构裁决见 `7598afcb-1baa-4af8-a7b7-203d65e4ec9c`。

## 结论：Linux 侧已拿到真前台，与 Windows 同语义

- 通道：GNOME Shell 扩展提供的 D-Bus 接口 `org.gnome.Shell.Extensions.WindowsExt`，方法 `List()`，返回 JSON 数组，每项含 `class`/`pid`/`id`/`maximized`/`focus`/`title`。
- 采样器改用该接口取 **focused 窗口**，日志标记 `linux sampler: 模式 = dbus(前台窗口, window-calls-extended)`，写入记录形如
  `{"k": "sw", "exe": "marktext", "title": "backward-induction-逆向归纳法与最优性原理.md"}` —— 与 Windows sampler 的 `k:"sw"` 同一含义，下游 `aggregate.py` 无需区分平台。
- 启动时的 `vis` 快照仍保留（可见窗口集合），用于「窗口存在」这类旁证，但不再作为前台时长依据。

## 关键坑：可用性判定不能复用瞬时状态

现象：扩展其实已加载（`gdbus introspect` 返回完整方法与签名，不再是空 `{}`），但 sampler 日志仍显示 `模式 = at-spi(可见窗口集合)`。

成因：可用性探测写成「能否立刻取到一个 `focus:true` 的窗口」。用户不在机器前时所有窗口 `focus:false`，探测据此判定「扩展不可用」并永久退回 AT-SPI —— 可用性判断和瞬时状态被耦合在同一次调用里。

修法与判据：

- **可用性**只看接口是否可调用（能否成功 `List()` 并解析出数组），与返回值里有没有 focused 项无关。
- **瞬时状态**（当前是否有前台窗口、前台是谁）每次采样独立判断，取不到就记空/跳过，不改变模式。
- 这与 Windows 侧「日志能写 ≠ 进程活着」是同一类错误：把一次性观测当成能力探测。

## 诊断路径：先分清「没采」还是「没同步」

排查「日记里 Linux 段为空」时，两个断点要分开验证，否则容易误判采样器坏了：

1. **采样端**：看 Linux 侧当日 `journal/activity/linux/<date>.jsonl` 是否有记录、日志模式行是什么。本例中采样一直在工作（当日 73 条），最新记录正常。
2. **搬运端**：看 Windows 侧 `activity/linux/` 的最新日期。本例停在 11-02 手动 scp 那次，断五天。
3. 断因是 Linux 侧 `sync_dsh.py` 仍是旧版（把 `journal/days/*.md` 也判为需同步，新版应为 SKIP）且需人工手动运行；改用 `run_daily.py` 生成前主动执行的 `pull_remote.py`（单向、幂等、失败只记日志不阻塞）后补跑 11-03~11-06 正常。

**11-06 全空是真实情况**：Linux 侧根本没有 `2026-11-06.jsonl`（机器未开机），不是故障，不要为了「补齐」编造时长。

## 无法回补的口径断层

11-02~11-05 的 Linux 段是 AT-SPI 语义（可见窗口「打开着」，只能证明窗口存在、不能证明在前台，按规则不计入学习时长）；11-07 15:38 之后才是 dbus 真前台。同一份数据两种语义并存，日记正文按段落分开标注。**重跑那几天也变不出前台信息**，因为原始采样记录本身就是 AT-SPI 产生的 —— 修口径只能在语义层标注，不能在聚合层修补。

## 相关文件

- `.dsh/storages/tools/journal/sampler_linux.py`（模式判定与 dbus/at-spi 双路径）
- `.dsh/storages/tools/journal/pull_remote.py`（新增，`run_daily.py` 前置调用）
- `.dsh/storages/tools/journal/run_daily.py`、`.dsh/journal/activity/linux/`
- 有变化的旁证：同一天 `journal/days/2026-11-06.md` front matter 显示 `active_min: 0`、`generator: deepseek/deepseek-v4.1-flash`；`2026-11-04` 为 `active_min: 25`、`user_prompts: 13`、`tool_calls: 141`。
