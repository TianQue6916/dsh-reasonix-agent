---
id: "8e950ea0-dbca-4fec-812f-0e222e53d92f"
title: "Linux 端 3080 被自己占：dsh-web.service 自启与手敲 dsh web 冲突的定案与 P1 修复（2026-11-17）"
description: "Linux(TianQue) 上「刚开机 3080 就被占、手敲 dsh web 报 EADDRINUSE」的根因定案：dsh-web.service 为 enabled 自启（default.target.wants 软链 2026-10-26 建），ExecStart 仍 --port 3080 而 Description 已写 3081；用户选定 P1：systemctl --user disable --now + 重写 ~/.local/bin/dsh-local-gui（不再 systemctl 拉起、端口空则自 spawn 写 log、token 401 探测），含验收判据、回滚、残留 token 缝隙与 dsh-tunnel 3082 死端口待办。"
status: "active"
created_at: "2026-11-17T09:47:07.080Z"
updated_at: "2026-11-17T09:47:07.080Z"
content_hash: "48f607e5a131dbb0db009a5f1c020a6687548e2b5a6813855466cd3e37cef8a8"
source_paths:
  - ".dsh/tmp/dsh-local-gui.new"
session_ids:
  - "9c09be67-346d-428a-ae71-dad228000af0"
memory_body_ids:
  []
---

# Linux 端 3080 被自己占：dsh-web.service 自启 vs 手敲 `dsh web`（2026-11-17 定案）

承接既有调查（不要重复踩）：`linux-dsh-web-dsh-tunnel-3080-3081-2026-10-29-cda4736b`（10-29 定位 dsh-tunnel 先占 3080）、`linux-dsh-path-node22-0-1-5-rc-3-3080-3081-3082--5cdda134`（PATH 命中旧 node22）、`ds-harness-remote-0-6-5-storage-conflict-identit-3d63042d`（remote 升级故障链 + 当时把 dsh-web.service 定在 3080）。

本篇记录的是**新根因**：不是别的程序抢端口，而是「开机自启的 `dsh web` 自己是那个占用者」。

## 现象与误导

用户手动 `dsh web` 失败，日志形如：

```
dsh: startup failed: 2 required plugins did not activate
  webserver (required)  Error: listen EADDRINUSE: address already in use 127.0.0.1:3080
Plugins waiting for services (8): web-runtime / open-in-app / directory-picker / harness-dev-context / client-hmr / better-sidebar / message-tree / pilot
```

关键判断：`required` 是放大器——一条 bind 失败会级联成「1 failed + 8 waiting + exit 1」，看起来像一堆插件不兼容。实际只有一条根因。

## 根因链（证据）

1. `~/.config/systemd/user/dsh-web.service` 含 `WantedBy=default.target`，`default.target.wants/dsh-web.service` 软链建于 2026-10-26 01:31（与 `~/.local/bin/dsh-local-gui` 同日，属同一套「图标启动」脚手架），`systemctl --user is-enabled` = `enabled`。
2. 用户登录 → `systemd --user`（PID 2356）启动 `dsh-web.service` → PID 2834 `node ~/.local/bin/dsh web --port 3080` 先 bind。
3. 随后手敲 `dsh web`（默认同端口）= 第二个实例，后启动者 EADDRINUSE。
4. 该 unit 的 `Description` 写着 "port 3081; 3080 is reserved for manual `dsh web`"，但 `ExecStart` 仍是 `--port 3080` —— 2026-10-29 那次修复（`_linux-dsh-fix/REPORT.md` §11「本地 web 改 3081、隧道留 3080」）**只改了注释没改执行**；unit mtime Nov 17 00:42 说明最近又只动了 Description。说明与实现互相矛盾，是坑反复出现的机制性原因。

自启那个实例本身是健康的（不是「服务死了」）：

```console
curl "127.0.0.1:3080/?token=…"      → 303 See Other + set-cookie dsh-auth-<authority 派生名>
curl -sL -c/-b 跟随 cookie          → 200, 43119 B, <title>DeepSeek Harness</title>
curl 同 URL 换旧 token             → 401
```

因此「打不开」有两条独立路径：EADDRINUSE（这次）与 **token 过期**——`~/.dsh/logs/dsh-web.log` 里历史 5 个 token 只有最后一个是活的，**token 每次启动重新生成**，浏览器收藏的旧 URL 必 401。

## 用户意图与决策

用户原话：「我就是在终端手动输入的 dsh web，我就是想让他在 3080 启动」。即诉求不是「让 3080 有个 dsh web」（已经有了），而是**「3080 上那个要是我自己起的」**。正在跑的实例 + 「我要自己起」的意图 = 配置层事实冲突，只能删一边。用户回复 `1` → 选 **P1（删自启、把 3080 还给手敲）**，未选 P2（保留自启、改用图标入口）。

## P1 实施（已执行并验收）

1. `systemctl --user disable --now dsh-web.service`
   - ⟹ `is-enabled`=disabled、`is-active`=inactive、`default.target.wants/` 下软链被移除、`ss -ltnp | grep :3080` 为空。
2. 重写 `~/.local/bin/dsh-local-gui`（备份 `dsh-local-gui.bak-20261117-1739-pre-P1`）。
   - 旧第 9 行 `systemctl --user is-active --quiet dsh-web.service || systemctl --user start dsh-web.service` 是死循环的另一半：一旦 disable 自启，双击图标又会把 service 拉回来。故删掉。
   - 新逻辑三件套：
     - `port_up(){ ss -ltn | grep -q ":${PORT} "; }`；端口空 → `setsid nohup "$DSH_BIN" web --port "$PORT" >>"$LOG" 2>&1 &` 并轮询最多 60×0.5s。**必须让自己 spawn 且 stdout 进 log**，否则手敲实例的 token 只打在 tty 上，脚本 grep 不到。
     - 端口已占 → 直接复用，不重复起实例。
     - token 先用 `curl -s -o /dev/null -w '%{http_code}'` 探测，`401` 则清空 token，宁可展示 "reopen the URL printed by dsh web" 也不给白屏。
     - 另加 `DSH_PORT` / `DSH_LOG` / `DSH_BIN` 可覆盖、起不来时 `notify-send` + 非零退出。
   - 落地前做过的校验：`bash -n` 语法 OK、CR 计数为 0（`od` 确认首行 `#!/usr/bin/env bash\n`）、安装后 `-rwxr-xr-x`。
3. 验收（探针实例验证「手敲真能起来」，验完已清理，3080 归还用户）：

```console
grep -aE "startup failed|EADDRINUSE|Failed plugins" 探针日志 → 零命中
curl -sL -c/-b "…/?token=…"  → http=200 bytes=43119  <title>DeepSeek Harness</title>
curl -s -o /dev/null -w '%{http_code}' bare URL → 401（鉴权仍在，未裸奔）
清理后：3080 free、18788 free（探针拉起的 billion-context 孤儿已 kill）
```

回滚两条：`cp ~/.local/bin/dsh-local-gui.bak-20261117-1739-pre-P1 ~/.local/bin/dsh-local-gui` + `systemctl --user enable --now dsh-web.service`。

## 已知残留缝隙（非缺陷，别误诊）

`dsh-web.log` 只有「图标自己 spawn 的那次」会写 token；用户手敲时 token 在终端里，脚本读不到 → 点图标会取到日志里上一次的旧 token，被 401 探测拦下，于是窗口落到那句 "reopen the URL printed by dsh web"。彻底消除需让脚本把 token 落到固定文件。

## 顺带定位的旁支（非本次修复目标）

- **dsh-pilot@0.7.3 唯一真插件报错**：`~/.dsh/profiles/web/node_modules/dsh-pilot/lib/index.js` 中 `var inject = ["webServer","tools"]` 未含 `"config"`，而 `apply()` 首行读 `ctx.config` → cordis 声明式 DI 抛 `cannot get property "config" without inject` → `dsh: warning: 1 entry did not activate`（日志 17 次）。修法二选：inject 加 `"config"`（纯加法，下次 `pnpm install` 会被覆盖），或从 `profiles/web/package.json` 的 `bundles` 移除 pilot（丢浏览器驾驶功能）。
- `[ds-harness-remote] IDENTITY_INVALID: private key permissions must be 0600, got 664` —— 双机共享 `~/.dsh` git repo 把 key 权限带成 664，`chmod 600` 即解。
- **下一个待办**：`~/.config/systemd/user/dsh-tunnel.service` 的 `ExecStart=/usr/bin/ssh -N … -L 3082:127.0.0.1:3080 27063@192.168.243.1` 把 Linux 3082 转发到 Windows 3080，而 Windows 侧 GUI 实际在 **8584**，该隧道正指向死端口，跨机访问会挂住。修前先确认 Windows 侧 `dsh web` 是否固定监听某端口（含 3080 限流项勿删的注意事项，见 `ds-harness-remote-0-6-5-storage-conflict-identit-3d63042d`）。

## 判据小结（下次可直接复用）

- 见到 `EADDRINUSE` + 「N required plugins did not activate」先查端口归属：`ss -ltnp | grep :PORT` → `ps -o ppid= -p <pid>` → 若是 systemd user 实例，`systemctl --user is-enabled/is-active`。
- 判断「谁在自启」：`default.target.wants/` 软链 + unit 的 `WantedBy`，不要只信 `Description`；unit 的 Description 与 ExecStart 一致性要单独比对。
- 判断「服务健康」：带 token 的 303→cookie→200 链，以及换旧 token 应 401。
