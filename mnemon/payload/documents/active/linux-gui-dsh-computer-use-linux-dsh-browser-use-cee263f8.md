---
id: "cee263f8-c2e6-463c-8d05-86e7cd43e604"
title: "Linux 端 GUI 能力对等方案：dsh-computer-use-linux + dsh-browser-use，与 anchored-standard preset 跨平台 GUI 常驻改造（2026-11-17）"
description: "2026-11-17：把 Windows 的 computer-use/browser-use 能力对等到 Linux 的方案与落地文件。含\"win32-only 不可搬\"的证据、Windows↔Linux 底层映射表、preset 从硬编码 5 个工具名改为通配规则集的 rationale、~/.dsh/linux-edition 安装脚本与验收判据、以及五项必须交代的能力差距。适用于任何\"为什么 Linux 上没有 mcp__wincu__／该装什么／GUI 工具为什么没出现\"的问题。"
status: "active"
created_at: "2026-11-17T09:50:47.344Z"
updated_at: "2026-11-17T09:50:47.344Z"
content_hash: "5c52dc353f2d6610dc71ea500bb388fddef3adfd1c4c8cb0c6857097bdd7207d"
source_paths:
  - ".dsh/linux-edition/install-linux-gui.sh"
  - ".dsh/linux-edition/README.md"
  - ".dsh/.agent-presets/anchored-standard/tool-bootstrap.mjs"
  - ".dsh/_linux-dsh-fix/dsh-linux-fix.sh"
  - ".dsh/_linux-dsh-fix/README.md"
  - ".dsh/.learn/run/verify-cross-platform-gui.mjs"
session_ids:
  - "96c33134-bedb-40a3-912e-65d1c027467b"
memory_body_ids:
  []
---

# Linux 端 GUI 能力对等：方案、落地文件与差距

日期：2026-11-17。用户诉求：「给 linux 装上功能效用和 windows 相同的 computeruse 和 browseruse」。
环境约束：执行时在 Windows 上，用户的 Linux（TianQue，同机双系统）**未运行**，因此 Linux 侧全部改动只能做成"脚本 + 文档"，**一次都没在 Linux 上实跑过**。

## 1. 先确认的硬事实：Windows 那套搬不过去

`dsh-computer-use-win` **不是"没装"，是"装不上"**：

- `package.json` 里 `"os": ["win32"]` → npm/pnpm 在 Linux 上直接跳过安装，`profiles/*/node_modules/dsh-computer-use-win` 根本不存在。
- `mcp/server.mjs` 里 `const powershell = process.env.WINDOWS_CU_POWERSHELL || "powershell.exe"`，桌面通道全部落在 PowerShell + UIA + `SendInput` / `WM_CHAR` 上；Linux 一个都没有。
- 上游 README 的唯一例外是 **WSL**——它仍然操作 Windows 桌面，走 WSL interop 起 PowerShell。双系统真机不走这条路。

**关键结构事实（容易误判）**：browser lane 不是独立进程。桌面通道与 CDP 浏览器通道**在同一个 `mcp/server.mjs` 里**，server 起不来 → 25 个工具（含 5 个 browser 侧）全部消失。CDP 本身跨平台，但它被寄存在一个 Windows-only 进程里，这是**实现选择而非技术必然**。

## 2. 选定的替代实现

| 能力 | Windows（现状） | Linux（目标） |
|---|---|---|
| 桌面看+操作 | `dsh-computer-use-win`，25 个 `mcp__wincu__*` | `@BruceZhang1993/dsh-computer-use-linux`，18 个 `mcp__cul__*` |
| 网页看+操作 | 同包的 browser lane（CDP） | `@ricardochen1996/dsh-browser-use`（DSH browser provider，`browser_*`） |

底层映射（这是"功能效用相同"的实际含义）：

| 环节 | Windows | Linux |
|---|---|---|
| 控件树 | UI Automation | AT-SPI2（D-Bus 无障碍总线） |
| 截图 | `PrintWindow` / `BitBlt` | `grim`（Wayland）/ `import`、`scrot`（X11） |
| OCR | WinRT OCR（系统自带） | `tesseract` |
| 键鼠 | `SendInput` / `WM_CHAR` | `xdotool`（X11）/ `ydotool`、`wtype`（Wayland） |
| 窗口 | `SetWindowPos` / `WM_CLOSE` | `wmctrl` / `xprop` / 合成器协议 |
| 网页 | CDP | CDP（同一协议） |

**为何否决其他候选**：

- `asdasdsdsdasdasdasd/dsh-computer-use`：只做 X11，明写 "no accessibility framework"（纯坐标点击）。
- `hanzhangzzz/dsh-computer-use`：CDP 为主，只做浏览器；其 macOS Accessibility provider 才是实验性源码包。
- `xiaoheizi1212/dsh-computer-use`：playwright browser provider + windows helper，Linux 上只剩浏览器半边。
- `KonnectSuite/dsh-arya-computer-use`：agent-desktop UIA（Windows），Linux 上只剩 web lane。
- `ZRui-C/dsh-computer-use`：macOS。
- `dsh-plugin-computer-use` v2.5.2：跨平台 Cua Driver，但 browser 半边是空的。

结论：**Linux 原生桌面 accessibility（AT-SPI2 + X11/Wayland 注入）当时没有第二条路**。这句是"未检验的否定"——只查到没人做，没有穷尽排查新项目。

## 3. preset 改造：`tool-bootstrap.mjs` 的 GUI 常驻规则

问题本质不是"插件没装"，而是"装了却看不见"——GUI 工具没进 resident 集合，模型必须先 `dev_tool_search` 才能看到，而模型通常不会主动搜。

原实现：硬编码 5 个 `mcp__wincu__windows_computer_use_*` 名字。三个配套改动，每个都有非显然的理由：

1. **通配规则而非逐个列名字**。`LINUX_GUI_RULES = ['mcp__cul__*']`。那 18 个名字不是 DSH 契约，是上游 MCP server 的实现细节；硬编码清单会在上游增删改名时**静默失效**，症状恰是"装了却看不见"。
2. **GUI 名字移出 keep 集合，改用 `keepTools(assembled, keep, missingAllowsFullCatalog, guiRules)` 第四参数**，filter 变为 `keep.has(name) || matchesGuiRule(name, guiRules)`。这样 Windows 名字在 Linux 上缺席时**不产生假的 missing 告警**（此前版本在 headless 上每次启动记一条）。
3. **`resident-gui-tools.<platform>.json` 扩展点，按平台分文件**。因为 `~/.dsh` 是 Windows/Linux 共用的 git 仓库，同名文件会被另一侧覆盖。

验证器：`~/.dsh/.learn/run/verify-cross-platform-gui.mjs`——从源码解析规则、按 `tool-bootstrap.mjs:355` 同构重建 keep 集、再跑一遍 filter。截至本次三平台全绿：win32 `catalog=42 narrowed=17 gui=5 missing=[]`；linux `catalog=30 narrowed=30 gui=18 missing=[]`；无 GUI 插件 `catalog=12 gui=0 missing=[]`。备份：`tool-bootstrap.mjs.bak-20261117-pre-gui-resident`。

## 4. Linux 侧落地文件

`~/.dsh/linux-edition/`（Windows 侧编写，247 行 bash，`bash -n` 通过；在 Windows 上跑会在 `uname` 检查处干净 `exit 1`）：

```bash
cd ~/.dsh/linux-edition
bash install-linux-gui.sh deps      # ① 只读探测：会话类型、AT-SPI、输入后端、OCR
bash install-linux-gui.sh desktop   # ② 装 mcp__cul__*
bash install-linux-gui.sh browser   # ③ 装 browser provider
bash install-linux-gui.sh verify    # ④ 配置层验收
bash install-linux-gui.sh rollback  # 按 ~/.dsh/_repair-backup-linux-gui-* 还原 profile 文件
```

反模式：**别把 ①~④ 合并成一条**。每阶段失败都应停下看报错，否则新插件的真实错误会被后续日志冲掉。

**跑之前先修兼容性**：Linux 上已有的 `Plugin ... is incompatible` 会淹没新报错，先 `bash ~/.dsh/_linux-dsh-fix/dsh-linux-fix.sh`（DRY-RUN）。该脚本的 R2 会把 `dsh-computer-use-win` 判为 `WINONLY` 并剔出 `dsh.profile.bundles`（`os` 排除 linux 的包在 Phase 2 就会命中）——注意它**只改 bundles 不改 dependencies**，可随时加回。

**验收判据只有一条**：重启 DSH 后开**全新会话**，工具列表里直接有 `mcp__cul__*` 和 `browser_*`，**不需要先 `dev_tool_search`**。看不到 = preset 没生效，不是插件没装——这个区分决定了下一步查哪里。

安装脚本里有一处刻意的设计：先试 registry，失败回退 `github:BruceZhang1993/dsh-computer-use-linux` 源码安装，因为 GitHub Packages 那条路常要认证。

## 5. 必须交代的差距（不要声称"完全一样"）

1. **没有 Windows 那套浮窗 / Esc 急停 / 鼠标旁光斑**。`computer-use-linux` 未提供（未检验）；急停退化为 Ctrl-C 或杀进程。
2. **没有敏感操作审批弹窗**。Windows 版对「带参数启动程序、上传本机文件、连接用户自己的浏览器」会先询问；Linux 版按上游实现走，未找到同等机制。
3. **工具名与入参不同**，模型不能照搬 `windows_computer_use_*` 语义；插件随包带 skill，应先读。
4. **Wayland 的 `ydotool` 需要 `/dev/uinput` 权限**（`sudo usermod -aG input $USER`，重登录生效）。缺权限的表现是"点了没反应"，极易误判为插件损坏。
5. **脚本零实机验证**。每条命令按上游文档写，每阶段是"只读探测 + 一条可回滚的写"，第一次必须逐段跑。

## 6. 待办与本会话未完成项

- 重启 Windows 侧确认 5 个 `mcp__wincu__*` 仍常驻——它是 Linux 通配规则的**同一条代码路径**，先验一半比两边同时猜便宜。
- Linux 侧实跑 DRY-RUN，拿到五态表（`FAIL / MISSING / WINONLY` 计数），能一次列全 Linux 上所有 win32-only 包，比逐个试装快。

## 相关文档

- `7310d33d-3321-46c3-8416-9c61ec08941b` — computer-use 调研结论与 browser-use 空白盘点（2026-10-04）。
- `ecfeb093-e4f9-4f86-9bfa-8276d30dba77` — wincu + dsh-pilot 推入生产 profile web 的执行手法与陷阱。
- `a3c3af0c-8b7b-4db6-884e-db8c87e19ba4` — 2026-11-07 Windows→Linux 配置漂移比对与不可搬边界。
