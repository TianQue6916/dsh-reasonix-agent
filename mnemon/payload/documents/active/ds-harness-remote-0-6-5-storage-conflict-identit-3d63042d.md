---
id: "3d63042d-6f0d-4f05-bc0e-8232575ef58e"
title: "ds-harness-remote 0.6.5 升级后三连故障（STORAGE_CONFLICT / IDENTITY_INVALID / ACCOUNT_AUTH_REQUIRED）与 3080 端口收口（2026-11-17）"
description: "Linux(TianQue) 端 ds-harness-remote 0.5.17→0.6.5 用 cp -r 覆盖安装后的完整故障链定层：遗留空 ~/.dsh/remote 触发 STORAGE_CONFLICT、device.key 664 触发 IDENTITY_INVALID、旧 server-credentials 401→退出登录后 ACCOUNT_AUTH_REQUIRED；含每步判据、因果副作用（host deviceId 重生成、trusted-peers 清空）与 dsh-web.service 固定 3080 的结论。"
status: "active"
created_at: "2026-11-16T16:52:59.199Z"
updated_at: "2026-11-16T16:52:59.199Z"
content_hash: "ef3eb2031ca14a563b24810fd08226c8f24a2ab1cab850baf6b73896e95ad227"
source_paths:
  - ".dsh/profiles/web/node_modules/ds-harness-remote/client.js"
  - ".dsh/ds-harness-remote/servers"
  - ".config/systemd/user/dsh-web.service"
  - ".config/systemd/user/dsh-tunnel.service"
session_ids:
  - "43446bfd-0018-47c4-96f4-896ae920b371"
memory_body_ids:
  []
---

# ds-harness-remote 0.6.5 升级后三连故障与 3080 端口收口（2026-11-17）

性质：一次真实事故的定层记录 + 可复现判据。上下文：Linux 主机 `tianque`（Ubuntu）上把 `~/.dsh/profiles/web/node_modules/ds-harness-remote` 从 0.5.17 升到 0.6.5，目标是让 `remoteUploads/upload` 通道可用（浏览器端能发文件）。

前置背景见 `03465713-214e-4966-b763-806d31b093d4`（host 出站中继模型、X25519 门槛）；端口历史冲突见 `cda4736b-c1bd-438d-86e2-bc0d1ca68c3b`（2026-10-29 那份是「让 dsh web 退到 3081」的方案，**本篇已把它推翻**，见末节）。

## 安装方式与其代价（根因起点）

`pnpm remove` 在该主机上卡住二十多分钟无响应，于是改用 `cp -r` 直接把 0.6.5 包内容覆盖进 `profiles/web/node_modules/ds-harness-remote`。文件层面成功（`client.js` 589,444 B，与 Windows 侧同尺寸；`remoteUploads/upload` 命中 2 处），但覆盖安装**不执行包自带的重装逻辑**，带来三个独立副作用，逐个表现为三条不同的错误码：

| 现象 | 错误码 | 真因 |
|---|---|---|
| 启动即失败 | `STORAGE_CONFLICT`：Both Remote storage directories exist | 空遗留目录 `~/.dsh/remote/` 与新目录 `~/.dsh/ds-harness-remote/` 并存 |
| 前一关过了，仍失败 | `IDENTITY_INVALID`：private key permissions must be 0600, got 664 | `cp -r` 把 `device.key` 权限带成 664 |
| identity ready 后连不上 | `AUTH_INVALID` 401（phase: credential_refresh） | 旧的 `server-credentials.json` token 过期/握手格式不匹配 |

## 三个修复与判据

### 1. STORAGE_CONFLICT —— 移走空的旧目录

判据链：插件身份存储的 `prepareDefaultIdentityDirectory` 会同时看 legacy `<DSH_HOME>/remote` 和 current `<DSH_HOME>/ds-harness-remote`；两者都存在时直接抛 `STORAGE_CONFLICT`（源码注释明确写着 "No credentials were overwritten"，即绝不自动合并/删除）。

- 排查要点：先确认旧目录**是否真空**——`~/.dsh/remote/` 下只有空的 `servers/`，没有 `device.json`；新目录 `~/.dsh/ds-harness-remote/servers/<hash>/{client,host}/device.json` 齐备。
- 处置：把空旧目录整体移出（移到 `/tmp`，不要 `rm -rf`），再重启。
- 注意：`~/.dsh/.ds-harness-remote-migration/credential-refresh-gate` 与 `server-credentials.json.refresh-lock` 是正常的调度锁文件，不是冲突源，别乱删。

### 2. IDENTITY_INVALID —— 权限修回 0600

```bash
chmod 600 ~/.dsh/ds-harness-remote/servers/<serverHash>/{client,host}/device.key
```
修完后日志立即出现 `host identity ready` + `client remote-mode identity ready`，说明插件本体（含 0.6.5 新代码）是好的，问题只在文件元数据。

### 3. AUTH_INVALID → ACCOUNT_AUTH_REQUIRED —— 只能靠重新登录

`server-credentials.json` 是 0.5.17 时代写下的，0.6.5 拿去 refresh 时 Server 返回 401（`retryable:false`）。脚本层面无法也不应伪造刷新；正确路径是 UI 上「退出账号」清掉旧凭据后重新扫码/登录。

实测该步骤**确实推进了状态**：
```
before: AUTH_INVALID           (凭据无效)
after : ACCOUNT_AUTH_REQUIRED  (需要登录)  status 401
```
即「退出账号」生效，只是把问题从「错凭据」变成了「无凭据」，后续必须完成一次人肉登录才会出现 `server control connection online`。

## 覆盖安装的隐性代价：设备身份被重生成

退出登录后观察到的副作用：`host/device.json` 里 `deviceId` 变了（`01a1e092…92e5` → `01a1e540…af6f`），`host/trusted-peers.json` 归空（40 字节）。结论：**覆盖包目录会让运行时重建 identity，此前所有配对作废**，必须重新授权 Host。这条应视为「不要用 cp -r 升级带 identity 的插件」的直接证据。

## 端口收口：只留 3080

用户明确要求：`dsh web` 一律开 3080，不要再开 3081。

- `~/.config/systemd/user/dsh-web.service` 的 `ExecStart` 由 `--port 3081` 改为 `--port 3080`，`daemon-reload` + restart 后 `active` 且 `LISTEN 127.0.0.1:3080`；3081 上再没有 systemd 拉起。
- 该 unit 保留了 2026-10-28 的护栏注释与 `StartLimitIntervalSec=60 / StartLimitBurst=3`：曾有孤儿进程占住 3080 导致 `Restart=always` 空转 4729 轮（每轮 ~10s CPU / ~500MB 峰值 RSS）。改动端口时**不要删这两个限流项**。
- `dsh-tunnel.service` 仍是 `ssh -L 3082:127.0.0.1:3080`（Linux 3082 → Windows 主机 192.168.243.1:3080），与本地 3080 不冲突，保持原样。
- 因此 2026-10-29 文档里「本地退到 3081 避开 tunnel」的方案在新配置下已不成立：tunnel 转发的是 3082，3080 让回给本地 `dsh web` 是安全的。

## 两个易误判点（下次省时间）

1. **「UI 显示插件 0.5.17」≠ 磁盘还有旧包**：全盘搜索只有一份 0.6.5，`/proc/<pid>/cwd` 也确认进程用的是 `profiles/web`。版本号对不上是**浏览器强缓存了旧 client.js**；判据是看 `dist/client.js` 的 mtime 与包目录时间戳比对，处置是 `Ctrl+Shift+R` 或关标签重开，而不是再去翻磁盘。
2. **升级后 `AUTH_INVALID` 与 `ACCOUNT_AUTH_REQUIRED` 是不同层**：前者=凭据在但被拒（旧 token/格式），后者=本机根本没登录。看到 401 先看 `phase`/`code`，别把两者混为一谈反复重刷页面。

## 未完成

`ACCOUNT_AUTH_REQUIRED` 仍需一次人工登录（Remote 面板 → 扫码/GitHub）。登录成功后应验证三行日志：`server control connection online`、`peer connection accepted`，再实测 `remoteUploads/upload` 传文件。
