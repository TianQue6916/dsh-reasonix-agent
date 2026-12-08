---
id: "6dfd342d-bde8-4c2c-bb9d-16d460829f28"
title: "双机 hosts 归还默认、GitHub 优选收敛到 dev-sidecar preSetIpList（2026-12-03 实施记录）"
description: "2026-12-03 执行：Windows 与 Linux 两台机器的 /etc/hosts 全部清回默认（GitHub 条目清零），改为只靠 dev-sidecar 的 preSetIpList 做优选；含 ghprobe 计划任务每分钟回写 hosts 的根因、三个计划任务的禁用清单、两边 dev-sidecar 配置位置差异，以及 pkill -f 自杀与无 DISPLAY 起不来两个坑。"
status: "active"
created_at: "2026-12-03T14:27:38.670Z"
updated_at: "2026-12-03T14:27:38.670Z"
content_hash: "e44c8531dacb2b3453de7ce9f1054c537d8b4dc9412f8495359f221765a67cfb"
source_paths:
  - "AppData/Local/ghprobe"
  - "AppData/Roaming/dev-sidecar"
session_ids:
  - "10efead8-7b07-4adc-a119-04f53c22de0e"
memory_body_ids:
  []
---

# 双机 hosts 归还默认、GitHub 优选收敛到 dev-sidecar（2026-12-03）

关联前情：`9bb1ed1d-8ebd-4e2e-b2f8-f2bb3bc26708`（2026-11-13 的 ghprobe hosts + dev-sidecar bypass + ghfast 三层配方）。本文是它的**反转**：hosts 那一层被撤掉。

## 1. 用户决策（本次会话原话要点）

> 「两边的 hosts 都回复（恢复）默认吧，只靠 dev-sidecar 和它的优选吧」

即：GitHub 域名优选从「hosts 硬编码 IP」迁移到「dev-sidecar 内部 `preSetIpList`」。hosts 只保留系统必需条目。

## 2. 根因发现：清 hosts 会被计划任务每分钟回写

Windows 上手动删掉 hosts 的 GitHub 段后 60 秒内必然复原，原因不是编辑器或 svchost，而是计划任务：

| 任务名 | 动作 | 处置 |
|---|---|---|
| `ghprobe` | `wscript.exe C:\Users\27063\AppData\Local\ghprobe\run-hidden.vbs`，**每分钟**触发 | Disabled |
| `GitHub-Mirror-Agent` | 登录触发，`D:\80-系统\Toolbox\gh-accel\watch-agent.ps1` | Disabled |
| `GitHub-Mirror-Probe` | 每日触发，`D:\80-系统\Toolbox\gh-accel\run-probe.ps1` | Disabled |
| `ReasonixGitHubBackup` | 每日 + 开机备份到 GitHub | 保留（与 hosts 无关） |

判据：禁用后 hosts 的 mtime 停在最后一次写入时刻（本次为 `22:21:09`）不再变化，`Get-ScheduledTask` 显示 `Ready/Disabled`。

Linux 侧没有对应机制：`crontab` 为空，systemd user timer 只有 `ubuntu-insights-*`；残留仅 `~/ghauto.py.bak-153037`，hosts 里留下一个空的 `# === ghauto begin/end ===` 标记块。

## 3. 清理结果

**Windows** `C:\Windows\System32\drivers\etc\hosts`：98 行（其中 GitHub 相关 55 行）→ 38 行，真实条目只剩 Tailscale MagicDNS 两条：

```
100.79.96.82 linux.tailc3af92.ts.net. linux
100.84.67.49 tianque.tailc3af92.ts.net. tianque
```

这两条由 Tailscale 自己维护（`TailscaleHostsSectionStart/End` 段），**不能删**。

**Linux** `/etc/hosts`：31 行（GitHub 相关 15 行）→ 11 行，只剩 `127.0.0.1 localhost`、`127.0.1.1 Linux` 与 IPv6 基础行。

操作要点：hosts 被 dev-sidecar 进程占用时会报 `The process cannot access the file ... because it is being used by another process`，用「写临时文件 + MoveFile 替换」而不是原地写，可绕过占用。

## 4. dev-sidecar 侧配置

**Linux**：配置文件在 `~/.dev-sidecar/config.json`（同目录有多份 `config.json.bak-*`）。改的是：

```json
"server": {
  "preSetIpList": { "github.com": {
    "20.205.243.166": true, "20.27.177.113": true, "140.82.116.3": true
  } }
}
```

原值是 `140.82.113.3` / `20.26.156.215`（与 hosts 里实际能通的 IP 完全不相干——这就是「直连快、走代理慢」的原因）。改前先备份 `config.json.bak-<时间戳>`，改后校验 JSON 合法。

**Windows**：userData 目录是 `%APPDATA%\dev-sidecar`，但**里面只有 Electron 缓存（Cache/GPUCache/Local Storage/…），没有 config.json**；程序在 `D:\devsidecar\dev-sidecar`，配置打包在 `resources\app.asar`（约 39 MB）。结论：Windows 上改 `preSetIpList` 只能走 GUI 设置页的 JSON 编辑区，不能改文件；或者接受内置默认列表。

## 5. 两个坑

1. **`pkill -f` 自杀**：`pkill -f "dev-sidecar-gui"` 的匹配串出现在承载 ssh 的 shell 自己的命令行里，于是先杀掉 ssh 会话、再杀目标进程。杀远端 GUI 前必须 `pgrep -af` 看 PID，按 PID 精确杀。
2. **Linux dev-sidecar 在 ssh 会话里起不来**：它是 Electron GUI，无 `DISPLAY` 时 `nohup ... & sleep 8` 后 `6916` 依然 `NOT LISTENING`。只能在 TianQue 桌面手动打开 `/opt/dev-sidecar/dev-sidecar-gui`。它挂掉期间必须把 GNOME 代理切回直连救网：`gsettings set org.gnome.system.proxy mode none`，且 ssh 里必须显式给 `DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus` 与 `XDG_RUNTIME_DIR=/run/user/1000`，否则改不生效。

## 6. 验收（未完成，待用户桌面启动后执行）

```bash
ssh tianque 'ss -tlnp | grep 6916 && curl -s -m 10 -x http://127.0.0.1:6916 -o /dev/null \
  -w "github=%{http_code} t=%{time_total}\n" https://github.com/'
```

判据：`preSetIpList` 生效后 github TTFB 应从 ~15 s 降到 3–5 s 量级；同时 `gsettings get org.gnome.system.proxy mode` 应为 `manual`、host 为 `127.0.0.1`、port 为 `6916`。
