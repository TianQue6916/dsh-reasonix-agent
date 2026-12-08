---
id: "b2d71e0c-389d-4580-9fb9-e750cbed8911"
title: "dsh web 双实例共享 remote identity 互踢：症状「UI 正常但会话记录不更新」的定案（2026-11-23）"
description: "Linux(TianQue) 上同时跑 :3080 与 :3081 两个 dsh web 实例时，二者 client remote identity 完全相同（deviceId + fingerprint），服务端只允许一条在线连接 → 后连者占位、先连者收 CONNECTION_REPLACED 且 automatic reconnect is paused；表现为页面/动画全部正常但升流不再进入，会话记录不更新。含症状判别、证据位置、修复与并存条件，并引用 lag-guard 部署文档说明它修不了这条。"
status: "active"
created_at: "2026-11-23T10:34:53.543Z"
updated_at: "2026-11-23T10:34:53.543Z"
content_hash: "032833b962b19d80ff88a419396d8f4732d2e548372ef65eaa9a030c9b4822bd"
source_paths:
  - ".dsh/logs/web-3081.log"
  - ".dsh/logs/web-3080.log"
  - ".dsh/web-url.txt"
  - ".dsh/profiles/web/package.json"
session_ids:
  - "f4ec7a02-dc56-4e58-8866-2069b25b4942"
memory_body_ids:
  []
---

# dsh web 双实例共享 remote identity 互踢（2026-11-23）

## 结论

同一台 Linux 上并行跑两个 `dsh web` 实例（`:3080` 与 `:3081`，同一 `~/.dsh` / profile）时，二者作为 remote client 拿的是**同一份 identity**（`deviceId` + `fingerprint` 一字不差）。服务端对同一 identity 只保留一条在线连接：后连者占位，先连者被踢，报 `CONNECTION_REPLACED`，且 `automatic reconnect is paused`（不是退避重试，是**永久暂停**）。被踢实例订阅的 `session/follow` 流随即断掉。

## 症状判别（这条最有用）

用户描述：**UI、动画、滚动、输入框都正常，唯独会话记录不更新**。

- 渲染/主线程饱和 → 动画会一起卡；本例动画正常 ⇒ 不是渲染问题。
- 真正缺的是**数据面**：本地状态驱动的 UI 照常跑，host 推来的新事件进不来。
- 容易误判的旁证：切会话有时能「补出来」，因为切会话触发重新 `open()`，重建连接时可能刚好抢到 identity。

## 定位方法（可复用）

1. 比两个实例的 identity，看是否完全相同：
   ```
   ssh tianque "grep -h 'client remote-mode identity ready' ~/.dsh/logs/web-3080.log ~/.dsh/logs/web-3081.log"
   ```
   完全相同即可疑；`web-3080.log` 里 `CONNECTION_REPLACED` 计数为 0、`web-3081.log` 为 1，即被踢的是 3081。
2. 看 host 侧 `open/close` 是否互相抢：
   ```
   grep 'harness.remote.stream.close' <host 日志> | 按分钟聚合 open/close
   ```
   本例 `10:25 open=84 close=135`、`10:27 open=12 close=44`，是典型的两实例对撞，而不是单实例的正常流。

## 修复

- **只留一个 dsh web 实例**：停掉抢占 identity 的那个，重启要用的那个，让它独占；新 URL 写入 `~/.dsh/web-url.txt`（另一端口对应 `~/.dsh/web-url-3080.txt`）。
- **必须并存时**给二者**不同的 `DSH_HOME`**（各自一份 identity / `remote` 目录），否则服务端永远只认一个。`dsh plugin` 报错提示里的 "use a separate DSH_HOME" 正是这一条。
- 修正此前「关掉一个只是省 CPU」的评估：真实后果是**两个都活不好**，谁后连谁赢，输的那个不会自己回来。

## 与 dsh-lag-guard 的关系（别混淆收益）

lag-guard 已装在 `:3081`（渲染端），它只修「传输 + 首帧」这一层，见效外观是长会话首屏只取 120 条消息。它**不修**本条 identity 互踢导致的记录不更新——两者症状都在「记录不动」，但根因不同：lag-guard 治的是打开会话的搬运量，本条治的是数据流被踢断。部署细节、阈值实测与 Windows desktop profile 被 Electron 独占无法安装的结论见 `bb3d8f2f-6ca4-4cd9-8040-6dd6ad85d55d`。

## 相关旧案

- `8e950ea0-dbca-4fec-812f-0e222e53d92f`：`dsh-web.service` 自启与手敲 `dsh web` 抢 `:3080`（EADDRINUSE 那一类），与本条同属「端口/实例多于预期」，但那条是端口占用，本条是 identity 冲突。
- `3d63042d-6f0d-4f05-bc0e-8232575ef58e`：`ds-harness-remote` 0.6.5 升级后的身份类故障链，可对照 deviceId 重生成、trusted-peers 清空等副作用。
