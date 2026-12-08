---
id: "e44f7c2f-4ead-4ca0-86f6-ff1c9ae02c6a"
title: "DSH Windows 空闲高 CPU 根因确认：fs.watch 死句柄（上游 Node/libuv bug，对应 DSH #9181）"
description: "2026-11-13 后续调查：dsh-desktop-host 空闲常驻 ~1.2–1.5 核的根因确认为「被 fs.watch 监听的目录删除重建 → 句柄无限空转」，含 NTFS $Extend\\$Deleted 物证、PerfMon 判据、缓解办法；附官方仓库与 GitHub 写权限现状（anywhere-labs/dsh-desktop 非官方、deepseek-harness 仅 Discussions、gho_ token 受限）。"
status: "active"
created_at: "2026-11-12T17:48:07.100Z"
updated_at: "2026-11-12T17:48:07.100Z"
content_hash: "84b45fb410cf000c8c1b5fe617a98c5074d8a3b4520955d507b1204ade4ef3e9"
source_paths:
  - ".dsh/scratch/cpuprobe/handles.txt"
  - ".dsh/scratch/cpuprobe/baseline.ps1"
  - ".dsh/scratch/cpuprobe/reply-9181.md"
  - ".dsh/scratch/cpuprobe/reply-12248.md"
session_ids:
  - "50513834-5f15-40f7-8746-dc6c1bc70a0c"
memory_body_ids:
  []
---

# DSH Windows 空闲高 CPU：根因确认

配套前置文档：`81bd1792-19ba-407c-a7f3-d7a2a8cd0d35`（同一天的取证：句柄残留 659 个 / 200+ ai-skills 目录、tid 15376 自启动起吃满一个核、wpr+tracerpt 抓栈失败、结论「不存在僵尸进程」）。本文是对该结论的**修正与收敛**：不是僵尸进程，是 `fs.watch` 死句柄空转。

## 结论

- 触发条件：被 DSH 监听的目录**在监听建立之后被删除 / 改名 / 重建**。
- 机制：Windows 上 `fs.watch` 底层 `ReadDirectoryChangesW` 指向的目录对象消失 → 调用立即失败 → libuv 把失败当事件回调并立刻重挂 → 每秒数万次假 `rename`，**同名目录重建后也不恢复**，直到进程重启。属上游 Node/libuv bug，但 DSH 的「逐目录 fs.watch + 无熔断」架构把它放大到 2 个核。
- 表现：`dsh-desktop-host` 主进程在任何时候都恒定吃 ~1.2–2.2 核（8 核机上任务管理器 ~22%），窗口最小化也不降。

## 上游对照

- `deepseek-ai/deepseek-harness` Discussions **#9181**（Windows，DSH 0.2.0-rc.2）——逐字同源：命令行 `--expose-internals .../dsh-desktop-host/lib/index.js`、现场 256 个 `fs.watch` 句柄只有一个在发事件、~42,955 事件/秒、累计 1.58 核恒定、关闭该句柄后 CPU 230% → 0–5%。
- Node 侧：`nodejs/node#65837`（closed as duplicate）、`nodejs/node#61398`（open，VS Code bpasero 提）、`oven-sh/bun#39827`（同问题修复 PR）。
- 渲染侧是另一个独立问题：Discussions **#12248**（Electron 44.7.0 / 0.2.2-rc.1，visible 1.5 核 vs minimized 0，指向 `useAnchoredPosition` 的无条件 rAF）与 **#10811**（8 个 `composited=0` 动画，`Layerize` 占 21.2%）。

## 本机增量证据（相对 #9181）

- 有一个 `fs.watch` 句柄直接挂在 NTFS 删除队列对象上：`C:\$Extend\$Deleted\00160000000B0BDE58FE0025proxy-starting`。这比上游「CreationTime 晚于监听建立」的反推更直接。
- 量级对照：#9181 42,955 事件/秒、256 句柄、1.58 核；本机 28,369 事件/秒、237 句柄（200+ 落在 `~/ai-skills`）、1.47 核、最小化后仍 88.5%。
- `~/ai-skills` 上的 200+ 常驻句柄与 #11479「每会话 100ms 技能 watcher」互相印证。

## 判据与最小复现

- **PerfMon 判据**：`IOOtherOperationsPersec` 有值 ⇒ 存在 fs.watch 空转；纯用户态死循环该值为 0。可区分 Windows 与 Linux 观察（#2607 那类无该计数器）。不需要 `process._debugProcess` 或给 chokidar 打桩。
- 最小复现（Node 24.18.1 / libuv 1.52.1 / Win10.0.29667 实测 6 秒 480,212 事件）：

```js
import { watch, mkdirSync, rmSync } from 'node:fs';
const dir = 'D:\\somewhere\\watch-repro';
rmSync(dir, { recursive: true, force: true }); mkdirSync(dir, { recursive: true });
let events = 0; const w = watch(dir, () => { events++; });
setTimeout(() => { rmSync(dir, { recursive: true, force: true }); mkdirSync(dir, { recursive: true }); }, 2000);
setInterval(() => console.log('events =', events), 1000);
```

## 缓解（用户可做，不必等上游）

1. 重启 dsh：如果是死句柄，空闲 CPU 应回到 ~0%。
2. 不要删除 / 重建 dsh 正在监视的目录，尤其 `~/ai-skills` 与会话工作区（构建脚本、`rm -rf dist` 类操作最容易踩）。
3. DSH 侧建议（已写进给 #9181 的回复稿）：监听粒度收敛到工作区内、坏句柄熔断（单位时间事件数阈值）、会话不活跃后释放监听。

## 顺带的仓库 / 权限事实（会重复影响 GitHub 侧工作）

- `anywhere-labs/dsh-desktop` **不是官方**：owner 是 `anywhere-labs`，homepage `dshdesktop.cn`，其 issue 里的进程名是 `DSH NEXT.exe`，与本机 `DeepSeek Harness.exe`（签名 `CN=Hangzhou DeepSeek Artificial Intelligence Co., Ltd.`）不同。
- `deepseek-ai` 的 46 个公开 repo 里**没有 dsh-desktop**；`app.asar` 里唯一 repository 字段是 `git+https://github.com/deepseek-ai/deepseek-harness.git`。该仓库 **issues 关闭，只能发 Discussions**。
- 本机 GitHub 凭据是 `dsh-mnemon/github`，`gho_` 前缀 = OAuth App user token；`deepseek-ai` 组织开了 OAuth App access restrictions，因此该 token 对组织只读（upvote/comment 均 FORBIDDEN）。可行写路径：用户自建 classic `ghp_` PAT（只勾 `public_repo`），或用独立 profile 的浏览器登录后由 playwright 代操作。
- 本机网络：系统代理 `http=127.0.0.1:31180; https=127.0.0.1:31181`（ProxyEnable=1），`curl https://github.com` 不走系统代理会 20s 超时；playwright 需显式传 `proxy={"server": "http://127.0.0.1:31181"}` 且 `ignore_https_errors=True`（MITM），channel 用本机已装的 `msedge`（未下载 chromium）。
