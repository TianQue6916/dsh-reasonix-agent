---
id: "781305ba-97a9-49a4-961a-40c976761051"
title: "2026-11-12 VS 18.12 工作负载实核 + PlatformToolset v145 坑 + VSCode 扩展精简至 44 个"
description: "接续 0b11f8dc/10d446fc 的第三段收尾：用 vswhere 包清单实证 VS Community 18.12 的 NativeDesktop/Python/PTVS 工作负载，vcvars64+MSBuild 编过最小 .vcxproj，记下「PlatformToolset 必须 v145，v180 只是 targets 目录」这条硬坑，.pyproj 不可 MSBuild 构建（MSB4057），新增 vs-c/vs-python 模板，并把 VSCode 扩展从 71 目录/3541 MB 精简到 44/1645 MB（净释放 1.85 GB）与 D:\\vs正式版 21 GB 僵尸实例暂缓处理的理由。"
status: "active"
created_at: "2026-11-12T16:04:53.020Z"
updated_at: "2026-11-12T16:04:53.020Z"
content_hash: "643cd2101edec7cc1b080ac46ca9dd1f67cc16c60f52fce33c426623c190183d"
source_paths:
  - ".vscode-templates/vs-c/cproject.vcxproj"
  - ".vscode-templates/vs-c/build.bat"
  - ".vscode-templates/vs-python/pyproject.pyproj"
  - "AppData/Roaming/Code/extensions/extensions.json"
session_ids:
  - "81bb83f8-63ee-4d74-9da5-52422563bf73"
memory_body_ids:
  []
---

# VS 18.12 工作负载实核、v145 工具集坑与 VSCode 扩展精简（2026-11-12 末轮）

前序：`0b11f8dc-d00f-4d79-845c-33c2025deed7`（VS 18.12 定案 / cpptools 单干 / Ruff / .vscode 模板）、
`10d446fc-8388-48d7-8f10-d495606f4856`（1.146.0 升级 / 死代理 / MSVC 路径纠错）。
本文只补那两份**没有**的部分：VS 侧「装没装全」的实证、MSBuild 真编译、以及扩展瘦身的最终账。

## 一、VS 侧不需要装 .vsix：语言能力靠 workload

VSCode 的语言能力来自扩展市场；VS 的语言能力来自工作负载。C 与 Python 都是 workload 内置，
给 VS 装 vsix 是伪需求。正确的核查动作是「读 installer 自己的包清单 + 实编一次」。

`vswhere -include packages` 拿到 879 个包，关键项：

```
Microsoft.VisualStudio.Workload.NativeDesktop        18.12.12405.243   C++ 桌面
Microsoft.VisualStudio.Workload.Python               18.12.12405.243   PTVS
Microsoft.VisualStudio.Workload.NativeCrossPlat      18.9.11915.232    C++ 跨平台
Microsoft.VisualStudio.Workload.VisualStudioExtension / CoreEditor
Microsoft.VisualStudio.Component.VC.Tools.x86.x64    18.12.12405.243   MSVC 编译器
Microsoft.VisualStudio.Component.VC.CMake.Project    18.12.12405.243
Microsoft.Component.PythonTools                      18.12.12405.243   PTVS 核心
Microsoft.PythonTools.Core.Vsix                      18.0.26272.2
Microsoft.VisualStudio.VC.Llvm.Base                  18.9.11915.232    Clang 集成
```

判据升级：此前「Python 组件在」是从目录存在推断的，现在是从包清单读出，属于实证。

## 二、硬坑：`PlatformToolset` 必须写 `v145`，不是 `v180`

```
C:\Program Files\Microsoft Visual Studio\18\Community\MSBuild\Microsoft\VC\
    v150\  v160\  v170\  v180\        ← 这些是 targets 目录（按 VS 版本编号）
C:\...\VC\Auxiliary\Build\v145\      ← 这才是 toolset 目录（按 MSVC 版本号）
```

写 `v180` 会直接失败：

```
error MSB8020: 无法找到 v180 的生成工具(平台工具集 =“v180”)
```

VS 2026（18.x）的 MSVC 为 14.5x，故 toolset 名为 **v145**；`VCToolsVersion=14.52.37025`
（见 `VC\Auxiliary\Build\Microsoft.VCToolsVersion.default.txt`）。改 v145 后一次编过：

```
vcvars64.bat && msbuild t.vcxproj  →  x64\Debug\t.exe，跑出 sum of squares 1..100 = 338350
```

**通用教训**：`MSBuild\Microsoft\VC\vNNN` 里的 NNN 是 VS 世代号，`PlatformToolset` 要的是
MSVC 工具集号，两者不同源，不能照抄目录名。

## 三、`.pyproj` 不能用 MSBuild 构建（属正常）

```
error MSB4057: 该项目中不存在目标"CoreCompile"
```

Python 是解释型：`.pyproj` 只让 VS 认识项目结构与依赖，F5 直接起解释器。Python targets 实际位于
`MSBuild\Microsoft\VisualStudio\v18.0\Python Tools\Microsoft.PythonTools.targets`。

## 四、新增两个 VS 项目模板（`C:\Users\27063\.vscode-templates\`）

```
vs-c/cproject.vcxproj   PlatformToolset v145，Debug/Release × x64
vs-c/main.c
vs-c/build.bat          一条命令：vcvars64 + MSBuild
vs-python/pyproject.pyproj   InterpreterId 指向 PythonCore 3.13
vs-python/main.py
```

用法：复制目录 → VS「打开项目」→ F5。C 走 MSBuild；Python 只按 F5，不 MSBuild。

## 五、VSCode 扩展精简：71 目录 / 3541 MB → 44 / 1645 MB（净释放 1896 MB）

**第一轮 952 MB**：删 `extensions.json` 未登记的残留——`ms-mssql.mssql-1.46.0`（369 MB 旧版）、
5 个孤立 GUID 目录（约 484 MB）、`debugpy` / `cmake-tools` / `pull-request` / `azureresourcegroups` 旧版本。

**第二轮 944 MB（17 个，方案 B）**：
- 微软实验品：`ms-windows-ai-studio`（272.4 MB）
- AI 冗余：`anthropic.claude-code`（244.2 MB，无 globalStorage 痕迹）、`aminer.codegeex`（157.5 MB，闭源且与 continue 强重叠）
- Azure 全家桶：`azure-mcp-server` / `azureresourcegroups` / `azure-github-copilot` / `containers`（150.6 MB）
- 前端工具链：`hb432.prettier-eslint-typescript` / `rvest.vs-code-prettier-eslint` / `deno` / `eslint` / `npm-intellisense` / `steoates.autoimport`（111.7 MB）
- Edge 调试：`vscode-edge-devtools`（4.6 MB）
- MATLAB 重复三个（3.3 MB，保留官方 `mathworks.language-matlab`）

**AI 三选一留 `continue.continue`**：有使用痕迹、开源、可接自配 DeepSeek/Qwen。

**必须永久保留的自写/自用插件**（本轮用户明确要求）：
- `tianquexuan.mind-language` —— 用户自写，`github.com/TianQue6916/Structured-Pseudocode`，`.mind` 文件语义高亮 / 缩进关系线 / 实体悬停 / 逻辑诊断
- `pcbtool-net.vscode-deepseek-reasonix` —— 第三方 Reasonix 一键启动器，0.1 MB，在用
- `vizards.deepseek-v4-for-copilot` —— Copilot Chat 接 DeepSeek 桥

保留的 44 个覆盖：C/C++（cpptools 系 + cmake-tools + lldb + code-runner）、Python（python/pylance/debugpy/envs/ruff/辅助四件）、
数学笔记（lean4 特意保留 —— 逻辑为基础的 AGI 这条线上唯一可动手的形式化工具；markdown 系 + pdf/docx）、数据（mssql 四件 + sql-formatter）、基础设施（gitlens / powershell / errorlens / 中文包）。
冒烟测试：`Code.exe --status` → exit 0，无 stderr；`extensions.json` 44 条登记完整。

## 六、明确「不做」：`D:\vs正式版` 21 GB 的 VS 18.8.0 僵尸实例暂不处理

该目录与外来数据混放：`Common7\ VC\ MSBuild\`（VS 本体）+ `MSSQL17.MSSQLSERVER\`（SQL 实例数据）+ `Microsoft VS Code\` + `虚拟机共享文件夹\`。
卸载器按 manifest 删文件不认外来目录，但卸载出错或误删父目录会连 SQL 实例与共享文件夹一起没；D 盘尚余 196 GB 空闲，风险收益比不划算。
若要清需逐模块拆分，单独一轮做。
