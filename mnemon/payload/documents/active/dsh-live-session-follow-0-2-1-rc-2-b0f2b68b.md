---
id: "b0f2b68b-9851-4b0f-afda-e743eb156105"
title: "DSH 切会话后 live 流静默死亡：session/follow 开流竞态的逐行取证（0.2.1-rc.2）"
description: "2026-11-22 排查「切回某个会话后画面纹丝不动、内容其实还在增长」的定论：replaceMain 的 retain/release 同步相邻 + retireScope 异步级联 + RemoteJournalStream.open() catch 自 dispose 后抛出不重试，导致 openState 永停 loading；含三条症状鉴别法、五条免改代码规避手，以及不 patch asar 的决策理由。"
status: "active"
created_at: "2026-11-21T20:29:37.963Z"
updated_at: "2026-11-21T20:29:37.963Z"
content_hash: "6d7f7a03f92e6def48400dc9a7d15fc3680153daea76224d44040f82d651a47e"
source_paths:
  - "AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-api-gateway/lib/types/client/journal-stream.js"
  - "AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-api-session-controller/lib/types/client/sessions/session.js"
  - ".dsh/launch-web-tailnet.ps1"
session_ids:
  - "e2b4f0e1-3f75-4077-ad12-68e39d5689ee"
memory_body_ids:
  []
---

# DSH 切会话后 live 流静默死亡：`session/follow` 开流竞态的逐行取证

日期：2026-11-22 · 环境：DSH 0.2.1-rc.2（desktop，Windows host）· 工作目录 `C:\Users\27063`

## 症状

在几个正在 streaming 的会话之间来回切，切回目标会话后主视图一片空白并无错误提示；切走再切回，内容比上次多（说明 host 一直在产出），但画面依旧不动。任务量小的时候几乎不复现，任务一多（并行 subagent 多、帧率高）必复现。

## 结论（一句话）

这是**客户端 live 流（`session/follow`）在开流时被自己人的异步 teardown abort，随后整条流死亡且不重试**，不是渲染慢。切回时"缓慢补出来"的假象来自重新建立 Session 时拿到的一次 **snapshot**，不是流恢复了。

## 根因链路（按同步顺序，每步有落点）

传输层：一条 WebSocket 多路复用所有流，`REMOTE_STREAM_MUX_PATH = '/api/remote.mux'`，帧形如 `{type:'open'|'item'|'cancel'|'end', streamId, endpoint, payload}`（`.../dsh-api-gateway/lib/types/stream-protocol.js:4`）。

1. **`replaceMain` 先 retain 新目标，再 release 旧会话**（`packages/client/ui-workspace/src/client/navigation.ts:303-333`，retain `:309`，`previous?.release()` `:330`）。两步同步走完。
2. release → `retireScope` → `Session.dispose()`，**这条级联是异步的**：内部 `await events?.dispose()`（`.../client/sessions/session.js:512-526`）加一串 echo retirement，abort 真正上线要几十毫秒。
3. 与此同时切回的目标会话已 `open()` → `doOpen()` → `SessionEventStream.open()` → `RemoteJournalStream.open()`，`session/follow` 的 open 帧已发出，host 正常回 snapshot。
4. 两路赛跑：第 2 步的 teardown 在 snapshot 之前落地，**把刚开的这代 generation 的 lifetime abort 掉**。
5. `RemoteJournalStream.open()` 的 catch（`.../dsh-api-gateway/lib/types/client/journal-stream.js:70-73`）：`await this.stream.dispose()`（自己再发一个 cancel）后 `throw error`，**不重试**。
6. 抛到 `Session.doOpen` 的 catch（`.../client/sessions/session.js:550-558`）：generation/events 复用校验通过后，被 abort 的是普通 `Error`，不是 `isRemoteFailure` → 直接 `throw`，`this.events = undefined` 与 `openState = 'error'` 两行都进不去。`openState` 停在 `:530` 设的 `'loading'`（只有 `:548`/`:556` 会改）。上层 `void this.ready.catch(() => {})` 把异常也吞了，控制台零输出。

=> 该 session 从此没有任何 follow 流；host 继续写，客户端再也收不到。

重试逻辑只存在于更内层的 `RemoteStream.read()`，且**只对 `RemoteStreamCarrierError` 重试**（`.../client/remote-stream.js:113-128`）；abort 属普通 `Error`，走 `terminalStreamFailure` 直接终止。

## 为什么"任务多"才撞上

不是概率事件，是**几十毫秒窗口的竞态**：

- 窗口长度 = `retireScope` 的异步级联走完所需时间（过 `await events?.dispose()`、清 unsettled echoes、等 iterator 收尾）。
- 任务多 → 主线程每秒数百帧 `item`，`await` 间隙被拉长（上游 #1316 实测 3 会话并行时 mux 5 秒 2755 帧 / 344 帧·s⁻¹ / 1.1 MB·s⁻¹），窗口跟着从毫秒涨到秒。
- 用户又恰好在 streaming 的会话之间反复切，每切一次掷一次骰子。
- 远控叠加：RDP 下 Chromium 常落进软件光栅（无 D3D），渲染成本成倍，主线程更长、窗口更大（可用 `chrome://gpu` 看是否 "Software only"）。
- 本机 `maxActiveSubagents = 32`，事件洪峰是窗口的放大器。

三条相乘即"活儿少不犯，活儿多必犯"。

## 症状鉴别（关键，避免误判成渲染/主机问题）

- **撞的是这一个**：切走再切回内容变多（host 没停），但切回后画面纹丝不动。
- **不是这一个（主线程被渲染堵住）**：DevTools → Network → WS `/api/remote.mux` → Messages 里该 `streamId` 仍有 `item` 帧在进，画面不动。区别在于**帧在不在**。
- **也不是这一个（host 侧真停）**：切回来也看不到更多内容。

## 立即规避（按效果排序，均不改代码）

1. **新开标签页直接进该会话 URL**：全新 Client，无旧 scope 的 retirement 在飞，必得最新 snapshot；比 `Ctrl+R` 可靠（#7101 作者反馈 reload "not every time"）。
2. 卡住后**再切两次**：切走 → 停 1–2 秒 → 切回，等上一次 retire 落地再 materialize。
3. **不要在两个都在 streaming 的会话之间来回切**，要切等这轮跑完。
4. **压并发**：重型实施实测 4 路是拐点，压到 4–8 会让窗口缩回毫秒级。
5. **把渲染搬出被投屏的机器**：`C:\Users\27063\.dsh\launch-web-tailnet.ps1` 已在跑 `dsh --profile web --host 192.168.0.100 --port 3080`，Linux 端浏览器直连即可，同时消掉投屏编码与 RDP 无 GPU 两个放大器，Windows 只当 host。

## 为什么不打补丁

理论上可改 `doOpen` 的 catch（落 `error` 态 + 限次自动重开），但改的是 `app.asar` 里的压缩包，需 repack、可能破坏 Electron 签名，且**每次 dsh 升级都要重打**（与既有规矩"客户端补丁需在每次升级后重打"一致）。五条规避手的维护成本远低于一个 patch；真要 patch，先在只给探针用的 profile 上验证，不动主力 profile。

若打补丁，先确认上游两处缺陷是否仍在：`navigation.ts` 的 retain/release 顺序，以及 `retireScope` 的异步级联。截至 0.2.1-rc.2 两处缺陷代码均在（逐行读过）。

## 相关但不同的缺陷

host 侧三处下行队列无界——`ControlQueue.buffer`、`SessionControlController.follow()` 的 `buffered`、`RemoteEventQueue.frames`——洪峰不丢帧而是无限堆积，这解释了"host 一直在产出"为何看起来毫无节制。因此"流死了"与"host 堆爆"是两个独立问题，不要混为一谈。

## 概念落点

最接近 CSAPP 第 8 章异常控制流：abort 是异步信号，本质是**取消（cancellation）在两层之间没有约定**——UI 层以为 release 即时，传输层知道它异步，中间没人串行化。同形状的已知问题：数据库 MVCC 的 snapshot 与 vacuum 竞态、内核 RCU grace period 内对象被复用。

## 后续更值得做的一件事

把"host 在 Windows、渲染在 Linux"这条链路固定下来，同时消掉投屏编码与 RDP 无 GPU 两个放大器，竞态窗口从秒级缩回几十毫秒，该 bug 的实际影响将降到注意不到的量级，且无需碰 asar。

## 关联文档

- `5ecd6d52-60e5-4e5b-8671-04a5b2e1911e`：2026-10-27「频繁中断 + 会话渲染空白」归因（stall-guard/loop-guard 排除、29 MB 会话体量上限）——**另一条独立根因**，与本篇症状相似但判据不同（那篇看帧在不在、host 日志，本篇看 iterate 与 openState）。
- `fae61e63-9525-4b91-99b3-f565e5cc938e`：dsh 版本回滚与双安装树 PATH 陷阱——确认"哪棵树在跑、哪个版本"时先看它。
