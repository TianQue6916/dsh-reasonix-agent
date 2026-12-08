---
id: "ae779383-9df9-41c2-b02e-b13c711b17e1"
title: "fluxscope 大屏改为独立启动（fluxscope.ps1 / .cmd）：脱离 dsh 生命周期，与两个 Windows 启动坑（2026-11-27）"
description: "把 C:\\Users\\27063\\fluxscope 的服务从 dsh 插件生命周期改为独立 PowerShell 启动脚本：用法/幂等/停服带子进程、dsh 插件回滚到干净、低完整性令牌下 Start-Process 重定向致 pwsh 静默死亡、必须按监听端口找 PID、桌面快捷方式真实桌面在 D:\\Desktop。"
status: "active"
created_at: "2026-11-27T14:38:22.034Z"
updated_at: "2026-11-27T14:38:22.034Z"
content_hash: "c0d39e43bdd757a17bcdfc481c8abc37f64a3af6031c4275b5d35684fb955730"
source_paths:
  - "fluxscope/fluxscope.ps1"
  - "fluxscope/fluxscope.cmd"
  - "fluxscope/README.md"
  - ".dsh/profiles/desktop/cordis.patch.yml"
session_ids:
  - "242aa0f8-10c9-4bf3-a60d-c15d9ea81990"
memory_body_ids:
  []
---

# fluxscope 大屏改为独立启动（2026-11-27，Windows 天阙九泉）

关联文档：
- `316b5d89-62ee-497c-8be6-25ab93cf09c1`（pwsh 钉死 PowerShell 7 / WDAC，同平台脚本执行主题）
- `e6971222-e273-4968-8258-74da4cc5c00a`（win32 persistent-shell group 门控，cordis.patch.yml 改法参考）
- `cda4736b-c1bd-438d-86e2-bc0d1ca68c3b`（对端 Linux 端口/服务验收风格，非本机）

## 背景与决定

fluxscope 是 `C:\Users\27063\fluxscope` 下的本机大屏服务（`server.mjs`，监听 `127.0.0.1:3921`，会 spawn `powershell`(sysprobe) 与 `python`(extract) 子进程，持续采样本机）。原先靠 dsh 插件随会话生命周期起停，导致「退出 dsh 大屏就黑」。

决定：**不挂 dsh 生命周期**，改用两个独立文件（提交 `860d561`）：
- `fluxscope.ps1`（5334 B，主体）
- `fluxscope.cmd`（553 B，双击入口，内部显式调 `pwsh -NoProfile -File`）

`.cmd` 存在的唯一理由：Windows 双击 `.ps1` 会进编辑器/记事本，不会执行。

## 用法

```
pwsh -NoProfile -File .\fluxscope.ps1             # 起服务 + 开浏览器
pwsh -NoProfile -File .\fluxscope.ps1 -NoBrowser  # 只起服务
pwsh -NoProfile -File .\fluxscope.ps1 -Status
pwsh -NoProfile -File .\fluxscope.ps1 -Stop
pwsh -NoProfile -File .\fluxscope.ps1 -Restart
```

设计要点：
- **幂等**：已在跑则打印 `already running at http://127.0.0.1:3921/`，不起第二个；PID 写 pidfile。
- `-Stop` 用 `taskkill /T /F`（**刻意**）：只杀直接子进程会留下 sysprobe / extract 继续采样一台没人看的机器；`/T` 整棵树带走。
- 一开始 `-Stop` 报 "not running" 而 `/health` 答得好好的 —— 见坑 ②。

## 端到端实测（通过）

```
1. start    → up at http://127.0.0.1:3921/ (pid 22588/18212)
2. status   → running  pid=...
3. 幂等     → already running（不起第二个）
4. stop     → stopped (pid ...)
5. status   → stopped
6. 孤儿检查 → 0 个 sysprobe / extract 残留
```

干净停服时 `Get-NetTCPConnection -LocalPort 3921` 为空、`curl /health` 返回 `rc=7`（连接被拒），这是「真停了」的判据 —— 只剩 `TIME_WAIT` 行是正常的。

## 坑 ①：dsh 低完整性令牌下 `Start-Process -RedirectStandardOutput` 会让整个 pwsh 静默死亡

- 症状：脚本「什么都没做」，退出码 1，**一行输出都没有**，连错误都没有。
- 原因：在 dsh 的低完整性令牌（low-integrity token）里，给 `Start-Process` 加 `-RedirectStandardOutput` 会让整个 pwsh 进程静默死掉，不是报错。
- 二分验证：去掉重定向，同一脚本立刻正常。
- 结论：低完整性上下文里启动后台进程不要用输出重定向；要日志就让子进程自己写文件。

## 坑 ②：找 PID 要问监听端口，不能 grep 进程表命令行

```powershell
# 永远匹配不到 —— 实际命令行是相对路径 `node server.mjs`
$_.CommandLine -like "*$root*"
# 正确
Get-NetTCPConnection -LocalPort 3921 -State Listen
```

表现：`-Stop` 判断"没在跑"（direct pid 找不到），而 `/health` 正常响应。凡「按工作目录/路径匹配进程」的思路在 node 相对启动时都失效。

## dsh 插件方案的回滚（已做完，勿重做）

- `profiles/desktop/cordis.patch.yml` 删掉 fluxscope entry：现 31 个条目，YAML 校验通过，全文件 0 处 fluxscope 引用。
- `fluxscope-launcher.mjs` 删除。
- 校验：`plugin file gone ✓`；dsh 下次启动不再加载它。
- 教训：先用插件做一版、验证不通再回滚的路径可行，但**回滚必须验到「文件不存在 + 配置 0 引用 + YAML 合法」三项**，只删 entry 不删文件会留孤儿。

## 桌面快捷方式

- 目标：`D:\Desktop\工具箱\fluxscope 大屏.lnk` → `C:\Users\27063\fluxscope\fluxscope.cmd`
- 工作目录 `C:\Users\27063\fluxscope`，`WindowStyle = 7`（最小化），双击不弹黑窗、浏览器自动打开。
- **这台机器的真实桌面是 `D:\Desktop`**，不是 `C:\Users\27063\Desktop`。必须用 `[Environment]::GetFolderPath('Desktop')` 取，硬编码 `C:\Users\27063\Desktop` 会把快捷方式建进一个看不见的旧目录。
- 回读验证方式：读 lnk 的 target/workdir 并断言 `exists = True`。

## 相关提交

- `860d561` feat: 独立启动脚本 fluxscope.ps1 / fluxscope.cmd（不再挂 dsh 生命周期）
- `a0d8ca4` feat: 优雅停机 —— SIGTERM/SIGINT 时先杀 sysprobe 子进程
- `741e537` fix: 抽搐的剩余来源 —— 座椅重排 + 镜头追小角度
