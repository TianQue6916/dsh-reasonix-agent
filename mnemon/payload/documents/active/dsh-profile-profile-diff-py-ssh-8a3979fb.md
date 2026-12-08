---
id: "8a3979fb-a04a-42ba-bd53-835b826ae897"
title: "双端 dsh profile 对齐审计：profile-diff.py 与两个 ssh 工具坑"
description: "2026-11-09 Windows 本机与 Linux 天阙机 dsh profile 的 bundles/dependencies 差异审计：profile-diff.py 的位置与用法、Python 调 MSYS2 ssh.exe 崩溃与 ssh python3 -c 多行脚本两个坑的修法、本次差异结论与处置。"
status: "active"
created_at: "2026-11-08T16:32:40.446Z"
updated_at: "2026-11-08T16:32:40.446Z"
content_hash: "79275229cacdc360ca0cf004f24840054355a11cdf186653ffc6eac2c2b216f0"
source_paths:
  - ".dsh/storages/tools/profile-diff.py"
  - ".dsh/profiles/web/package.json"
  - ".dsh/profiles/web/cordis.patch.yml"
session_ids:
  - "f5918533-d7da-4d87-8c83-d240bd4adf80"
memory_body_ids:
  []
---

# 双端 dsh profile 对齐审计（profile-diff.py）

时间：2026-11-09。动机：用户质疑「3080 端口真的和 Windows 插件对齐了吗，感觉少了什么」，要求实测而不是口头比对。

## 审计工具

`~/.dsh/storages/tools/profile-diff.py`（Windows 侧，约 5.7 KB）——本机直接读 profile，远端通过 ssh 跑一段内联 Python 探针，然后按 5 个维度输出差异：

- **A. bundles**（真正被加载的一层）
- **B. dependencies**（package.json 声明层）
- **C. 装了但没进 bundles**（能跑但不加载）
- **D. 进了 bundles 但没装**（加载时被跳过）
- **E. 共同 bundle 的版本差异**

关键判据：`bundles` 才是实际加载层，`dependencies` 只是声明层。只比 dependencies 会漏掉「装了没启用」和「启用了没装」两类问题。

## 两个踩过的坑（都写进了脚本注释）

### 1. Python subprocess 调 Git-Bash 的 ssh.exe 会崩

```
fatal error - NtCreateDirectoryObject(\BaseNamedObjects\msys-...): 0xC0000022
```

原因：`C:\Git\usr\bin\ssh.exe` 是 MSYS2 构建，MSYS 共享内存命名空间需要 MSYS shell 的环境，被 Python 直接拉起时拿不到。

修法：优先用 native `C:\Windows\System32\OpenSSH\ssh.exe`，脚本里 `_ssh_exe()` 按 `sys.platform == 'win32'` 探测该路径存在则返回，否则回落 `ssh`。

### 2. `ssh host python3 -c <多行脚本>` 会把 argv 拼成一行

表现是 `Argument expected for the -c option`，以及 `bash: -c: 行 3: 未预期的记号 "(" 附近有语法错误`。

修法：改成 `python3 -` 从 stdin 喂脚本（`subprocess.run([...ssh..., 'python3', '-'], input=script, ...)`），不要依赖 `-c` 传多行。

## 本次实测差异（profile-diff.py 输出）

A. bundles
- 仅 Windows：`@lanbaolu/dsh-wechat-bridge`、`@weibaohui/dsh-smart-title`、`dsh-llm-latency`、`dsh-pilot`、`dsh-reconnect`
- 仅 remote(tianque)：`ds-harness-remote`、`dsh-better-sidebar`、`dsh-context`、`dsh-plugin-message-edit`、`dsh-quick-toc`
- 共同 10 个

C. 装了但没进 bundles
- Windows：`ds-harness-remote`、`dsh-deja`、`dsh-scroll-boost`
- remote(tianque)：（无）

D. 进了 bundles 但没装
- 两端都有 `@deepseek-ai/dsh-base`、`@deepseek-ai/dsh-web-app`（属正常基线，被跳过）

E. 共同 bundle 版本差异：无

## 已处置

- Windows：`pnpm remove ds-harness-remote dsh-scroll-boost dsh-deja`（清掉「装了不加载」的死重量）
- Linux 天阙机：`pnpm add dsh-reconnect@3.0.1` → bundles 增至 16 个，`dump-config` 中可见 `id: reconnect`
- `dsh-llm-latency`：GitHub 源 `codeload` 只有 14 KiB/s，安装超时，**未装**（只是延迟显示，不影响功能）

## 顺带发现的 node 版本不一致

同一台 Linux 机上 3080 与 3081 曾跑在不同 node：

- systemd 的 3081 `ExecStart` 通过 PATH 拿到 v24.21.0
- 手工起的 3080 因 `~/.local/bin/dsh` 的 shebang 落到系统 v22.22.1

结论：**手工起实例必须显式指定 node 解释器**（如 `~/.local/node/current/bin/node ~/.local/bin/dsh web --port 3080`），否则行为会和 systemd 那套不一致。已统一到 v24.21.0。

## 未完成的验证点

`device-context` 模块的 `apply()` 注册的 `system-prompt/assemble` handler 只在**会话组装请求**时执行。服务起来但没人开会话时，日志只有 `[device-context] loaded platform=linux node=v24.21.0`，看不到注入行。已在该 handler 加一次性打点 `[device-context] injected block (N chars) into a session`，需真实开一个会话才能拿到注入端到端证据。

尝试自造会话的路径都不可用：`/__bili/sessions`（404，admin relay disabled）、`/api/sessions`、`/rpc`、`/__api/sessions` 均 404。dsh web 的会话创建走 client connection 协议而非 REST。

## 相关文档

- `2d8ce3ca-b52c-4931-939f-63f9e9efde1a`：Linux 端 dsh 0.2.1-rc.2 升级与插件双端对齐
- `71f2073f-052c-4fc7-8257-5a2a9453e581`：Linux 端 bili-compaction-gate 与 ollama embedding 隧道
