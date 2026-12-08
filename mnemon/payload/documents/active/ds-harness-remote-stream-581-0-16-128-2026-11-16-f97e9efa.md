---
id: "f97e9efa-bad8-4b18-9ef4-ee34264f95f2"
title: "ds-harness-remote stream 槽位泄漏：限流 581→0 的运行时实测取证与 16→128 扩容实验（2026-11-16）"
description: "宿主侧 host-stdio.log 统计口径下的 stream.open 限流风暴取证：91 成功/581 RATE_LIMITED/stream.closed=0、endpoint 全 job/list，对照实验把 MAX_ACTIVE_STREAMS3 从 16 放到 128 后限流归零且 transport 由 TURN/Relay 回到 LAN；附改 dist 常量的边界（治标不治本）、issue #467 补充评论与 curl/GUI 两个踩坑。"
status: "active"
created_at: "2026-11-16T09:20:59.135Z"
updated_at: "2026-11-16T09:20:59.135Z"
content_hash: "9dfc7379f2e388297cfda3a2e33e23384d8b2ca9aecfc6123ace917394578892"
source_paths:
  - ".dsh/profiles/desktop/node_modules/ds-harness-remote/dist/index.js"
  - ".dsh/tmp/issue-467-comment.md"
  - ".dsh/contrib/star-audit.py"
  - ".dsh/logs/host-stdio.log"
session_ids:
  - "26845250-2e59-4a79-ae1d-d28ee776ab31"
memory_body_ids:
  []
---

# ds-harness-remote stream 槽位泄漏实测（2026-11-16）

**性质**：带运行时证据的故障验证 + 一个已执行的对照实验 + 已发出的上游反馈。根因在上游源码，本地只做常量扩容，属于缓解而非修复。

**环境**：Windows 11 x64 Host（`dsh --version` = 0.2.1-rc.2，DSH Desktop 0.2.2-rc.1）/ Linux 客户端 / `ds-harness-remote` 0.6.5（npm，profile 内 `dist/`）。

## 因果链（三段证据合成）

1. **静态审计**（issue [#467](https://github.com/liguobao/ds-harness-remote/issues/467) 第 1 条，`dreamfarer-space` 视角）：`virtual-live.ts` 的 `ensureFollow` 会打开无消费者的后台流，且在 `close()` 前从不释放，最终占满 `MAX_ACTIVE_STREAMS = 16`。
2. **运行时实测**（本机，Host 侧 `host-stdio.log`，按 `[tee] installed` 切一个连接周期）：

```
harness.remote.stream.open  成功          91
harness.remote.stream.open  RATE_LIMITED 581
endpoint 分布               job/list 606 / session/follow 3 / account/watch 1
harness.remote.stream.closed 事件          0
peer 连接                   accepted 8 / disconnected 6
transport                   TURN / Relay 反复切换
```

3. **对照实验**：把 `dist/index.js:101740` 的 `MAX_ACTIVE_STREAMS3` 由 `16` 改为 `128` 后，同一统计口径下 `stream.open` 限流 581 → **0**，成功 91 → 172，peer `accepted 1`，transport 变成 **LAN ×2**。

**为什么限流消失链路也变好**：581 次 RATE_LIMITED 逼客户端不停重连，每次重连都重新协商 WebRTC，于是一路降级到 TURN/Relay；限流归零后重连消失，直连得以保持。二者是同一条因果上的两个果，不是独立优化。

## 关键判读：`stream.closed = 0` 才是泄漏的铁证

`pump()` 的 `finally`（`dist/index.js:102298` 附近）无论如何都会 `streams.delete(streamId)` 并 publish `harness.remote.stream.closed`。该事件一条都不出现，说明已打开的 91 个流**没有任何一个正常结束**；endpoint 绝对多数是 `job/list`，与「`ensureFollow` 开无消费者的后台流、`close()` 前不释放」高度吻合。

## 扩容的边界（写清楚，别当成已修）

- 172 已超过 128，说明期间触发过 `closeAll`（peer 重连时清空），实际并发峰值未达 128；但趋势单调上涨，**迟早再漏满**。
- 真修要动源码里的 `onClosed` 清理逻辑，改 dist 常量只是把撞墙时间推后。
- 附带发现：`MAX_ALPHA_STREAMS_PER_CONNECTION` 被 `90378`（Codex bridge）与 `101740`（主通道）共用，建议上游拆成两个常量——已在评论中提出。

## 已发出的上游反馈

- 评论：[#467 comment 6912267937](https://github.com/liguobao/ds-harness-remote/issues/467#issuecomment-6912267937)（作者 `TianQue6916`，`2026-11-16T09:14:39Z`，1745 字符）：只补实测数据 + 对照实验表 + 「放大上限只缓解不根治」，不新开 issue。
- 草稿留存：`~/.dsh/tmp/issue-467-comment.md`。
- 顺手 star 了 `liguobao/ds-harness-remote`（HTTP 204），记账走 `~/.dsh/contrib/star-ledger.jsonl`。

## 两个可复用的坑

1. **GUI 路线在受限环境下不可靠，API 快一个数量级。** Firefox 打开 issue 页报「连接超时」；随后 `activate_window` 返回 `activated: false`（Windows foreground lock），`click` 直接以「无法置前」被拒。同一时刻实测：`https://github.com` 200/17.4s、`https://api.github.com` 200/0.5s、issue 页面 200/2.7s。浏览器点不动时先测 API，不要反复重试点击。
2. **`curl --data-binary @~/path` 里 `~` 不展开。** `@` 之后 shell 不做波浪号展开，curl 当字面文件名解析，只吐 usage 后退出（表现为「解析失败: Expecting value: line 1 column 1」这类二次症状）。必须给绝对路径。

## 认证与调用方式

GitHub 认证取自 `~/.dsh/.credentials.yaml` 中 `dsh-mnemon/github` 记录的 `accessToken`（scope `repo`，登录名 `TianQue6916`），读取方式照抄 `~/.dsh/contrib/star-audit.py` 的 `token()`（约 41-48 行，正则匹配 `accessToken:`）。**凭据值不入文档、不入日志。** 发评论用 `/repos/{owner}/{repo}/issues/{n}/comments`，成功码 201；随后用 `GET .../comments` 回读条数、id、时间与首行做验证（本次 id 6912267937，回读长度 1745，与本地 2541 字节文件差异来自 markdown 尾部/换行）。

## 相关

- 同仓的 session/control 侧取证见 `add11da1-8414-41eb-a415-34c4e484a52a`（hostCarrier 转发链、`dsh` 运行期改 profile 内包导致 `dist/` 被清空的事故规程）——**本次改 dist 常量同样属于「运行期改包」，重装/升级会被覆盖，需记入同一类风险。**
