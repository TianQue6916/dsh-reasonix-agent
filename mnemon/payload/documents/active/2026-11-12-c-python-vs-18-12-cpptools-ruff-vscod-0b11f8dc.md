---
id: "0b11f8dc-d00f-4d79-845c-33c2025deed7"
title: "2026-11-12 本机 C/Python 编辑器工具链定案：VS 18.12 收尾、cpptools 单干、Ruff 规则集与 .vscode 模板"
description: "接续 VSCode 1.146.0 修复之后的第二段：VS Community 18.11.4→18.12.0 升级完成与 MSVC 14.52.37025 复验；C 侧定案 cpptools 单干（方案 A）并清掉 3 个重叠第三方 C 插件；Python 侧引入 Ruff（E4/E7/E9/F/I/UP/B/SIM，忽略 E501）与 pyproject.toml 规则；D:\\mingw64 与 C:\\mingw64 双份 MinGW 的 PATH 冲突排查；~/.vscode-templates 的 C/Python 模板与实测结果；以及「代理是 TUN 不是 HTTP 端口」「MSVC 路径随升级漂移」两条根因判据。"
status: "active"
created_at: "2026-11-12T15:50:12.069Z"
updated_at: "2026-11-12T15:50:12.069Z"
content_hash: "9ffaf376d9beb9fcb3604c30b12c376d45096005df8234e5773576e4319ca781"
source_paths:
  - "AppData/Roaming/Code/User/settings.json"
  - ".vscode-templates/c/.vscode/tasks.json"
  - ".vscode-templates/python/pyproject.toml"
session_ids:
  - "34a23608-3862-4d21-ade1-2ffb9bf0f591"
memory_body_ids:
  []
---

# 本机 C / Python 编辑器工具链定案（2026-11-12 晚，接续 10d446fc）

**性质**：一段已执行完毕的环境定案 + 可复用模板交付，含取舍理由与实测证据。
**前序**：VSCode 1.139.1→1.146.0 的修复与 MSVC 路径纠错见既有文档 `10d446fc-8388-48d7-8f10-d495606f4856`；本文只记它之后发生的事，并对其中「MSVC 指向 14.51.36231」一条做**事实覆盖**（现为 14.52.37025）。

## 一、版本收敛（实测）

| 项 | 之前 | 之后 |
|---|---|---|
| VSCode | 1.139.1 | 1.146.0（commit `69047191fc42…`，2026-11-10） |
| VS Community | 18.11.4 | 18.12.0+12405.243（23:11 起，23:42 装完，约 31 分钟） |
| MSVC | 14.51.36231 | **14.52.37025** |
| Windows SDK | 10.0.26100.0 | 10.0.26100.0（未变） |

三条端到端证据：`gcc 15.2.0`（`D:\mingw64\mingw64\bin`，UCRT/posix-seh/Brecht Sanders r7）编译 C 与 C++17 均正常；`cl 14.52.37025` 编译 C++17 输出 `sum=28`；`ruff check` 在样例上抓到 `E401` / `I001`。

注意事项：
- **VS 18.12 装在 `C:\Program Files\Microsoft Visual Studio\18\Community`**，`D:\vs正式版` 仍是 18.8.0 僵尸实例（约 21 GB，注册表有卸载项）。同目录混着 MSSQL17 实例、MySQL、虚拟机共享文件夹，卸载有风险，**未动**。
- 桌面 `Blend for Visual Studio.lnk` 仍指 D 盘（C 盘 18.12 未装 Blend 组件），改过去会失效。
- `vswhere` 类注册表查询在本机不可靠：`/c/ProgramData/Microsoft/VisualStudio/Packages/_Instances/` 不存在，判断 workload 要用文件系统（`VC\Tools\MSVC\*`、`Common7\IDE\Extensions\Microsoft\Python`）而非注册表/`--query`。

## 二、C/C++：定案方案 A（cpptools 单干，不上 clangd）

社区共识是 **cpptools 与 clangd 必须二选一**（同时开 IntelliSense 会补全弹两次、诊断重复、内存翻倍）。取舍：

| | A：cpptools 单干 | B：clangd 主 + cpptools 仅调试 |
|---|---|---|
| 配置成本 | 零 | 需 `compile_commands.json` |
| 10 万行以上 | 吃 2 GB+，索引慢 | 增量索引、内存低 |
| C++20/23 语义 | 一般 | 准 |

**选 A 的判据**：本机实际写的是单文件 C 算法题/课设规模（`3690.c`、`try.c` 一类），clangd 的收益要大项目才显现，为此维护 `compile_commands.json` 是纯负担。项目变大再切 B，成本只是改两行配置。

已执行的清理：卸掉三个与 cpptools/code-runner 功能重叠的第三方 C 插件 —— `danielpinto8zz6.c-cpp-compile-run`、`franneck94.c-cpp-runner`、`kaysonwu.cpptask`。保留 `ms-vscode.cpptools` + `cpptools-extension-pack` + `cmake-tools` + `vadimcn.vscode-lldb` + `formulahendry.code-runner`，最终 61 个扩展（净 −2）。

## 三、Python：Ruff 取代 black + isort + flake8

Ruff 与 Pylance 可共存（Pylance 管类型/补全，Ruff 管 lint/format），一个二进制顶四个工具。

安装：`pip install ruff` 走默认源会卡在 10.3 MB wheel 下载，改清华镜像 `-i https://pypi.tuna.tsinghua.edu.cn/simple` 后 2 秒装完 → `…\Python313\Scripts\ruff.exe`，版本 0.17.4。扩展 `charliermarsh.ruff@2026.94.0` 自带 `bundled/libs/bin/ruff.exe`（同 0.17.4），系统 `ruff` 不在 PATH 时可直接用这个。

**规则集按「写算法题的人」裁剪**：开 `E4,E7,E9,F,I,UP,B,SIM`；**不开** `D`（强制 docstring）、`ANN`（强制类型注解）、`S`（bandit 安全告警）—— 在算法题场景是纯噪音；只保留抓真 bug 的 `B`（bugbear）与现代化语法的 `UP`；忽略 `E501`（行长）。

生效范围用**项目根 `pyproject.toml`**（`[tool.ruff]` 段）而非全局 settings，避免旧项目被一次性 reformat。

## 四、两套 MinGW 并存的坑

`D:\mingw64\mingw64\bin` 与 `C:\mingw64\bin` 都在系统 PATH 里（另外还有 `/c/MinGW/bin`），`which gcc` / `which cmake` 可能解析到不同那套，表现是「命令行能编译，VSCode 里报找不到头文件」。

处理：**只修 VSCode 侧**，用 `terminal.integrated.env.windows.PATH` 把 `D:/mingw64/mingw64/bin` 顶到首段，`C_Cpp.default.compilerPath` 同指此处，`intelliSenseMode: windows-gcc-x64`、`intelliSenseEngine: default`。系统 PATH 未动（属用户自己的环境，乱摘会踩到其他工具）。

## 五、可复用模板（已实测）

落在 `C:\Users\27063\.vscode-templates\`：

```
c/.vscode/tasks.json          gcc -std=c11 / g++ -std=c++17 两条 build，含 $gcc problemMatcher
c/.vscode/launch.json         gdb 调试，preLaunchTask 先编译
c/.vscode/c_cpp_properties.json
python/.vscode/launch.json    debugpy，justMyCode 开/关两套配置
python/pyproject.toml         [tool.ruff]，放项目根即生效
```

用法：新建项目 → 拷对应 `.vscode/`（Python 再拷 `pyproject.toml`）→ 开 `.c` 按 F5 直接编译+调试。实测 `demo.c` 输出 `0 1 1 2 3 5 8 13 21 34`，gdb 17.1 可用。

## 六、两条根因判据（比结论更有用）

1. **`14.50.35717` 这种硬编码 MSVC 路径迟早失效** —— 该版本在本机从未存在过；今晚升级又把 14.51 换成 14.52。稳定做法是走 `"C:\Program Files\Microsoft Visual Studio\18\Community\VC\Auxiliary\Build\vcvars64.bat"`，跑完 `cl`/`INCLUDE`/`LIB` 全对，不依赖版本号。
2. **VC++ 的 `INCLUDE` 与 MinGW 的 `INCLUDE` 是两套**：`INCLUDE` 首段指向 `…VC\Tools\MSVC\14.51.36231\include` 时，gcc 侧用的是自己的 include 搜索路径，别混着推断。

3. **代理是 TUN 模式，不是 HTTP 端口**：`ProxyEnable=1`、`ProxyServer=127.0.0.1:31180/31181`，但这两个端口上没有任何进程监听；实测直连 245.4 KB/s、走代理 249.3 KB/s，几乎一致即证明流量走 TUN/系统级转发，`curl -x` 无效。

4. **VS Installer 下载慢与代理无关**：DNS 链为 `download.visualstudio.microsoft.com` → Azure Traffic Manager → 金山云 CDN（`…download.ks-cdn.com` → `111.32.246.99`）；Installer 用 .NET `WebClient` **逐包单连接**下载（日志 `Attempting download '<url>' using engine 'WebClient'`），单流被 CDN 限到 ~245 KB/s，只吃到本机 ~3.4 MB/s 带宽的 7%。同 `fetch_file` 遇过的「单流被限速、多流 19×」是同一物理问题，但 Installer 不支持多流，无法改。

## 七、遗留待定

| 项 | 状态 |
|---|---|
| VS 18.12 下的 C++/Python workload | 官方 id 为 `Microsoft.VisualStudio.Workload.NativeDesktop` / `…Workload.Python`；当前实例 workload 数读出来是 0（只有 `Common7\IDE\Extensions\Microsoft\Python` 下的 Core/Profiling），要补装需在升级结束后单独跑 Installer，避免与升级抢安装锁 |
| `D:\vs正式版` 的 18.8.0 | 21 GB，卸载有连带风险，未处理 |
| 桌面 Blend 快捷方式 | 指向 D 盘旧实例，暂不改 |
| `VSCodeUserSetup-x64-1.146.0.exe` | 272 MB 留在 `C:\Users\27063\.dsh\scratch\`，确认无回退需求后可删 |
| 系统 PATH 里的双套 MinGW | 只修了 VSCode 内，系统侧未动 |
