---
id: "4df4c513-f3cb-4ef5-8b8e-2b58c9d7a450"
title: "dsh remote 熄屏断连根因：S0 Modern Standby（S0ix）+ keep-awake 常驻 PowerRequest 方案与取证方法（2026-11-18）"
description: "回答「移动端时不时连不上、服务自己待机」的定层结论：Windows 仅支持 S0 低电量待机，熄屏 10 分钟进 S0ix 后 DAM 节流网络，表现为 harness.transport.describe 5s 超时 + 服务端踢连接；给出 keep-awake.py（ExecutionRequired+SystemRequired）、自启/暂停/验证方式，并附上游 #479 未发版与 Linux TianQue 待重登两项遗留。"
status: "active"
created_at: "2026-11-18T07:55:28.992Z"
updated_at: "2026-11-18T07:55:28.992Z"
content_hash: "d55e6a2606013ae9b84c68281c36d83686882bffdbe569ff6f2d4bf268fb1376"
source_paths:
  - ".dsh/tools/keep-awake.py"
  - ".dsh/logs/keep-awake.log"
  - ".dsh/logs/host-stdio.log"
  - "AppData/Roaming/Microsoft/Windows/Start Menu/Programs/Startup/dsh-keep-awake.vbs"
session_ids:
  - "df4285f2-4f88-4b1a-8f94-eface9dcdfd7"
memory_body_ids:
  []
---

# dsh remote 熄屏后连不上：根因与 keep-awake 方案（2026-11-18）

性质：一次带证据的排障 + 已落地的运维实现记录。回答「移动端时不时连不上 / 服务自己待机 / 熄屏能不能也连上」这一组反复出现的问题，并留下可复现的验证判据。前置的连接模型与中继层排障见 03465713（`ds-harness-remote` 以 role: host 主动出站连 `dsh.r2049.cn`，两端无需端口映射）；S0ix 与唤醒历史的一般性材料见 f7c9342c / 2026-11-02 两篇关机自启文档。

## 症状与日志签名

用户描述：移动端时不时连不上；服务会「自己待机」，过一阵自己断开；希望熄屏时也能连上。

`~/.dsh/logs/host-stdio.log` 关键片段（2026-11-18 15:27，日志约 14 MB）：

```
[err] host rpc failed {"method":"harness.transport.describe","durationMs":5013,"code":"CONNECTION_FAILED","retryable":true}
[out] peer connection disconnected {"peerDeviceId":"94e1a053…42dd","code":"CONNECTION_FAILED","closedBy":"server","retryable":true}
[out] server closed a remote connection {"code":"CONNECTION_FAILED","retryable":true}
```

三个判读要点：

- `method` 是 `harness.transport.describe`，即连接建立后的**第一个** RPC，不是业务请求 → 卡在握手而非某个具体操作。
- `durationMs: 5013` 正好压在 5 秒阈值上 → 对应该 RPC 的默认 `timeoutMs: 5e3`（`dist/index.js:83095` 处 `client.rpc("harness.transport.describe", {}, signal)` 未显式传超时）。
- `closedBy: "server"` 是服务端 `dsh.r2049.cn` 主动踢的。**踢是结果不是原因**：链路已死时留着僵尸连接反而让客户端误以为在线、不重连。

同时排除另一条线：**不是流槽位泄漏/溢出**。泄漏的表现是 `Too many Harness Remote streams are open` + `RATE_LIMITED`，而这里是 `CONNECTION_FAILED`，路径完全不同。前一晚同一台机器的 LAN 连接是健康的（`peer connection accepted` / `authenticated peer channel ready` / `harness.remote.stream.open` 成功，RPC 0–42 ms），唯一报错是 `workspaceFiles/stat → WORKSPACE_PATH_DENIED (symlink)`，与连接无关。

## 根因：只有 S0 低电量待机，熄屏即进 S0ix

```
$ powercfg /a
此系统上有以下睡眠状态:
    待机 (S0 低电量待机) 连接的网络
```

S1/S2/S3、休眠、混合睡眠、快速启动**全部不可用**（固件不支持 / 被 S0 禁用 / 虚拟机监控程序不支持）。配套读数：`STANDBYIDLE(AC)=0`、`HIBERNATEIDLE(AC)=0`、`VIDEOIDLE(AC)=0x258=600 秒`。

也就是说「睡眠 = 从不」看着已经设好，但 `STANDBYIDLE` 管的是传统 S3；**Modern Standby 的触发条件是「屏幕关闭 + 无用户输入」**。所以熄屏 10 分钟后系统进入 S0 低功耗，Desktop Activity Moderator（DAM）节流后台进程网络活动、Wi-Fi 驱动进 power save，表现为：熄屏时似乎还连着 → 用户一操作，第一个 RPC 等满 5 秒 → 超时 → 服务端判死踢掉 → 重连 → 再超时。这就是「时不时自己断开」的循环。

结论：**改客户端超时只能把「5 秒后失败」变成「更久后失败」，治不了 S0ix 期间真的发不出包。** 因此选「阻止 S0ix」为主、「放宽超时」为兜底。

## 已落地实现：`~/.dsh/tools/keep-awake.py`

常驻 `pythonw`，通过 Win32 电源请求让系统在 dsh 运行期间不进 S0ix，显示器照常按电源计划熄灭：

```python
# PowerCreateRequest(REASON_CONTEXT{Version=0, Flags=POWER_REQUEST_CONTEXT_SIMPLE_STRING,
#                                   SimpleReasonString="dsh remote"})
# PowerSetRequest(h, PowerRequestSystemRequired=1)     # 阻止系统睡眠
# PowerSetRequest(h, PowerRequestExecutionRequired=3)  # 阻止 DAM 挂起后台进程 —— 关键
```

只设 `SystemRequired` 挡不住 Modern Standby，因为那是「应用被节流」而不是「系统睡了」；`ExecutionRequired` 才是针对 S0ix 里 DAM 的请求类型。`PowerRequestDisplayRequired=0` 故意不设——用户要的是熄屏可用，不是常亮。

运维细节：

| 项 | 值 |
|---|---|
| 进程 | PID 10388 `pythonw.exe`，约 14.2 MB，15:48:45 启动 |
| 日志 | `~/.dsh/logs/keep-awake.log` |
| 开机自启 | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\dsh-keep-awake.vbs`（WScript 隐藏启动，同 `dsh-mobile-serve-watch.vbs` 套路） |
| 暂停 | `touch ~/.dsh/logs/.no-keep-awake` → 5 秒内自行释放句柄退出；删掉文件不自动重启（故意，避免以为关了其实没关） |
| 单实例 | 命名 mutex（注意 `r"Global\dsh-keep-awake-singleton"` 要 raw string，否则 `\d` 触发 SyntaxWarning） |

## 验证判据（不依赖管理员权限）

`powercfg /requests` 需要提权、`schtasks /ru SYSTEM` 被 Low IL 拒绝，因此改用 `powrprof.dll` 的只读查询：

```python
CallNtPowerInformation(SystemExecutionState=16, ...)
# → status: 0 (OK)
# → raw   : 0x1   == ES_SYSTEM_REQUIRED
# → active: ES_SYSTEM_REQUIRED, ES_CONTINUOUS
```

真实验收：**熄屏 10 分钟以上，再操作手机**，看 `host-stdio.log` 里是否还出现 `harness.transport.describe` + `durationMs: 5013` + `CONNECTION_FAILED`。不再出现（或 latency 降到几十毫秒）即修复；若仍出现，兜底是把 `dist/index.js:83095` 该 RPC 的 `timeoutMs` 从 `5e3` 放到 30 s。

## 遗留 / 未解决

- **上游 #479 未发版**：`fix(acp): 修复 AcpVirtualHarness 流槽位泄漏、OpenCode 归档能力漏传与 hostCarrier 串域`（PR #479，merged 2026-11-17T16:05:44Z，main HEAD `374916b9` 2026-11-17T16:22）修的正是长期追踪的流槽位泄漏（`ensureFollow`/`sessionFollow` 双 `FollowState`、无消费者流回合结束不释放、`openStream` 在 `agent.acp.stream.closed` 未解绑）。但 npm `latest` 仍是 0.6.5（2026-11-14），`packages/plugin` 版本号未 bump → **npm 上装的 0.6.5 不含此修复**。可选：从 main 源码 `pnpm -r build` 自建 dist 替代 monkey-patch（推荐）；或等 0.6.6。
- **Linux 主机 TianQue 的 remote 为 `ACCOUNT_AUTH_REQUIRED`**：与 S0ix 无关，是升级 0.6.5 后 `device.json` 重新生成、`deviceId` 由 `01a1e092…92e5` 变为 `01a1e540…af6f` 且 `trusted-peers.json` 被清空，需在其上重新扫码登录。
- **未定**：服务端 5 s 判定阈值属 `dsh.r2049.cn`（上游作者自建中继），本地无副本可改；只能改客户端侧超时。
