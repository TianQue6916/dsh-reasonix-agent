---
id: "d234aa63-a0ab-4987-acbf-1ebdf1c23580"
title: "2026-11-22 dsh host/client 版本错配定案：rc.4→rc.2 对齐、job/list 端点风暴与本地备份替换（Linux 侧降级实操）"
description: "Windows host 0.2.1-rc.2（asar）与 Linux client 0.2.1-rc.4（npm 全局）错配导致 job/list 每分钟 266 次开流全失败；记录降级决策、npm 代理失败后走本地备份替换的三级备份命名、延迟重启脚本、134→134 零增长验证、dsh-pilot 不兼容代价，以及渲染 CPU 是独立一笔账的结论。"
status: "active"
created_at: "2026-11-22T11:12:36.590Z"
updated_at: "2026-11-22T11:12:36.590Z"
content_hash: "b3ad1d2034908733ff2c208636af5b79c6ec87fae3aebeff597497449812362c"
source_paths:
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/logs/ds-harness-remote/host.log"
session_ids:
  - "97e176f4-2ce9-4a72-980a-753455a13519"
memory_body_ids:
  []
---

# dsh host/client 版本错配定案（2026-11-22）

关联文档：`16316c87-2d8b-46b8-842e-92e897a3ede8`（rc.4 插件 skip / compatibility.json）、`fae61e63-9525-4b91-99b3-f565e5cc938e`（0.2.2-rc.1 回滚 rc.4）、`5cdda134-a2ba-4976-880e-893c9c31dd5d`（Linux PATH 与 3080/3081 分工）。

## 1. 症状与真因

| 位置 | 版本 | 安装形态 |
| --- | --- | --- |
| Windows（host / agent） | `0.2.1-rc.2` | asar 安装包，Oct 17 构建 |
| Linux（client / GUI） | `0.2.1-rc.4` | npm 全局，Nov 7 16:12 装 |

错配从 11-07 Linux 升到 rc.4 起就存在。

- Windows asar 里 `dsh-api-job-controller` **包存在**，但 `profiles/desktop/cordis.patch.yml` 只注册了 `dsh-tool-jobs`（agent 工具），**没有把 `job/list` 流端点注册进 host 服务**。
- rc.4 的 web 前端会订阅 `job/list`，于是：`opens by endpoint: 134 job/list` / `fails by endpoint: 134 job/list`，全部 `INTERNAL_ERROR`，1–14ms 即返回；峰值 **266 次 open / 532 次 close 每分钟**。
- 时间线佐证：stall-guard BREAKER 密度 11-16 83 条、11-17 74 条为峰值，之后 20~32 条。

结论：**`job/list` 风暴是版本错配的直接产物，不是网络或渲染问题。**

## 2. 决策

用户选择 **Linux 降回 rc.2**，不动 30fps、不换浏览器、不动 Windows host。备选「升 Windows 到 rc.4」（改一处两边受益）被搁置，因为要重下 asar 安装包并重启，会掐断会话。

## 3. 执行路径（npm 不通 → 本地备份替换）

`npm i -g @deepseek-ai/dsh@0.2.1-rc.2` 失败，两个原因叠加：

- npm 代理 `http://127.0.0.1:6916` 拉 `@opentelemetry/otlp-transformer` 时 `400 Proxy connect error`；
- `npm prefix` 是 `/usr/local`，需要 root。

改走本机旧备份，目录命名有个**必须注意的陷阱**：

```
~/.local/lib/node_modules/@deepseek-ai/
  dsh.bak-20261026-013950-pre-021rc3   → 实际 version 是 0.2.1-rc.2（名字里的 "pre-021rc3" 有误导）
  dsh.bak-pre-021rc2-20261122          → 实际是 rc.4 的完整副本（cp 出来的，名字同样误导）
  dsh.bak-rc4-20261122                 → 原 rc.4 目录，mv 过去的
  dsh                                  → 现在是 0.2.1-rc.2
```

**经验：`~/.local/lib/node_modules/@deepseek-ai/dsh*` 的目录名不可信，替换前必须逐个读 `package.json` 里的 `version` 探测。** 用 `cp -a` 保留属性，`package.json` 的 mtime 仍是 2026-10-26 01:14:06，可作为「加载的是哪份代码」的判据。

## 4. 重启在承载对话的进程上：只能延迟重启

`dsh web --port 3081`/`3080` 就是对话所在的通道，同步重启会自杀。做法：写 `setsid nohup` 的独立脚本，`sleep N → kill pid → 起新实例 → sleep → 从日志抓 URL`。

- `/tmp/restart-3081.sh`（sleep 20）、`/tmp/restart-3080.sh`（sleep 30）。
- token 每次重启都变，URL 落到 `~/.dsh/web-url.txt` / `~/.dsh/web-url-3080.txt`。
- **抓 URL 的 sleep 10 太早**：rc.2 要加载十几个插件，`dsh web: http://...` 那行第 14 秒才打印，于是脚本报了 `FAILED`，而 URL 实际存在。判据应改成轮询日志直到匹配到 `token=`。
- 结果：`[18:56:58] :3081 killing pid=91267` → 新 pid 471332；`[19:00:05] :3080 killing pid=92044` → 新 pid 484617，两个都成功。

## 5. 验证（这是本次唯一的目的）

```
job/list 失败计数   134 → 134（8 分钟零新增）
最后一条            2026-11-22T10:11:58Z ← 重启前
开流频率            266/min → 个位数/min（11:05 那分钟 33 次是两实例重连爆发）
```

版本核验三重证据：

1. `~/.local/bin/dsh --version` → `0.2.1-rc.2`（原来是 rc.4）；
2. 两个进程启动时刻（18:56:59 / 19:00:06）晚于替换时刻（18:54:50），必然加载新代码；
3. **前端 bundle 内容哈希** `dist/assets/index-CN7NIWNw.js` 与 Windows asar 内 rc.2 的同名同哈希 → 两边跑同一份前端。

## 6. 降级的真实代价：dsh-pilot 不兼容

`:3081` 启动日志：

```
dsh: warning: 1 entry did not activate
pilot (dsh-pilot): Error: cannot get property "config" without inject
    at .../profiles/web/node_modules/dsh-pilot/lib/index.js:1026:31
```

`dsh-pilot` 按 rc.4 的 cordis 注入契约编写，rc.2 加载不了。**插件跟着 dsh 版本走，回退 dsh 就得回退或停用不兼容插件**——这不是漏配，是回退的必然。若 pilot 重要，正确方向是反过来升 Windows host 到 rc.4。

## 7. 另一笔账：渲染 CPU 与版本无关

- Linux Firefox 主进程 + content 合计 64.8% 单核（i7-10710U 单核弱），四次采样一致；compositor 在 Firefox 主进程是 Linux 下的浏览器架构，改 dsh 版本不动它。
- 帧率由 host 决定（111 tok/s ≈ ≥111 帧/s），是 Windows 侧的产能问题。
- **旧 token 页面的陷阱**：降级重启后 Firefox 里仍挂着 `token=JAaEbLmZ…`（18:38 的旧 token），页面靠已换到的 HttpOnly cookie 存活，连的是死掉实例留下的状态、后台反复重连，CPU 反而从 64.8% 升到 77.2%（主 33.9% + content 43.3%，三次采样纹丝不动）。**这个数不能当作降级成绩**；正确做法是关旧标签、开新 URL、只留一个实例（两实例各 ~10% CPU、420–480MB）。
- 因此「降级是否改善卡顿」与「渲染重不重」必须分开评估：rc.2 的渲染基线要等刷新后 2–3 分钟重采才算数。

## 8. 可复用的排查顺序

1. 先比对两端 `--version` + 前端 bundle 哈希，确认是否同版本；
2. 端点数异常（open/fail 全中、短耗时 INTERNAL_ERROR）优先怀疑 host 未注册该端点，而不是网络；
3. 按小时/分钟桶统计 `stream.open/close` 定位爆发时刻，与版本变更时间对齐；
4. 升级 host 前先确认它是不是 asar 安装（需重下安装包 + 重启，会断会话）。
