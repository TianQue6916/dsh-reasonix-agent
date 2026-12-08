---
id: "afc44e1d-61f9-4983-bcc9-68987bbe5e3b"
title: "winget 源 reset 实测失效与真实根因（MSIX 包损坏）；MiKTeX unicode-math 提权后 pandoc 默认模板可直出 PDF；Linux 对端\"零下载\"整合与 ssh 非交互 PATH 陷阱（2026-12-08 后续实测）"
description: "承接 9d50b901 的补充实测：① winget 源\"提权 reset --force 即可修\"的结论被日志证伪，真实根因是 Microsoft.Winget.Source MSIX 包内 index.db 只读、SQLite 建不了 -wal/-shm，修法是重装 MSIX 或 source remove+add 到可写位置；② mpm 提权装 unicode-math 后 pandoc 默认模板可直接出 PDF（47,680B→20,842B）；③ Linux 对端未新装任何包，9 项工具靠补软链达标，以及 `command -v` 在 ssh 非交互 shell 拿不到完整 PATH 导致的误判；④ 已运行进程不继承新 PATH。"
status: "active"
created_at: "2026-12-08T15:25:39.341Z"
updated_at: "2026-12-08T15:25:39.341Z"
content_hash: "9bd62f88b375ac1a844f42d396ca89a23f00b448c1e345adc41133ab691d1a96"
source_paths:
  - ".dsh/.learn/run/env-audit/GAP-LIST.md"
  - ".dsh/.learn/gaps.md"
  - ".dsh/plans/session-c30236d9-864e-480e-a5f1-f068222b364b.md"
session_ids:
  - "3577cf74-81c5-4e48-9da1-746029a7ca79"
memory_body_ids:
  []
---

# winget / MiKTeX / Linux 对端：2026-12-08 的后续实测

本文是 `9d50b901-664b-4347-ac18-1a7648cf1a0a`（D:\Toolbox 工具缺口审计）的**增量与订正**，不重复那份文档里的版次清单与 PATH 顺序结论。

## 1. winget 源：「提权 reset --force 即可修」被实测证伪

审计阶段的判断是「`index.db` 在 `WindowsApps` 下只有 `Users:ReadAndExecute`，SQLite 建不了 `-wal/-shm`，管理员跑一次 `winget source reset --force` 即可」。实测（管理员脚本，跑了两遍）：

```
--- STEP 1: winget source reset --force ---   正在重置所有源...完成   EXIT=0
--- STEP 2: winget source update ---           三个源均"完成"        EXIT=0
--- STEP 3: verify index.db writable ---
index.db STILL LOCKED: Access to the path
 'C:\Program Files\WindowsApps\Microsoft.Winget.Source_2026.730.620.39_neutral__8wekyb3d8bbwe\Public\index.db' is denied.
```

`WinGet-2026-12-08-23-16-30.566.log` 给出同一事实：

```
[REPO] Opening database for ImmutableRead at '...Microsoft.Winget.Source_2026.730.620.39_neutral...\Public\index.db'
[FAIL] SQLiteWrapper.cpp(246) ... 87AF000E 无法打开数据库文件
[FAIL] Optimistic packaged source open failed, retrying under lock for source: winget
```

**结论修正**：`source reset --force` 只重建配置（`LocalState\Microsoft.Winget.Source_8wekyb3d8bbwe` 下的 pinning/Settings 等），**不重建 MSIX 包内的 index.db**；reset 后打开的仍是同一份 2026.7.19 打包的只读库。根因不是配置，是**这个 MSIX 包本身坏了**。`source list` 里三个源 URL 正常（msstore / winget → cdn.winget.microsoft.com/cache / winget-font），`winget search pandoc` 只剩 msstore 结果，winget 源直接报 `0x87af000e`。

**可行修复路线**（按代价排序，尚未验证完）：重装 `Microsoft.Winget.Source` MSIX → 补 VCLibs 依赖 → `source remove` + `source add` 使 index.db 落到用户可写的 `LocalState` → 最后才动 ACL。未修期间缺工具时手动下载 zip/exe 不受影响。

附带坑：`winget search` 会先弹 msstore 协议确认，非交互下报 `0x8a150042`，需带 `--accept-source-agreements`。

## 2. MiKTeX：提权装 unicode-math 后，pandoc 默认模板可直接出 PDF

`mpm --install=unicode-math` 以管理员执行成功（连带 filehook / fixmath / lm-math，纯宏包，不动系统）：

```
kpsewhich -> C:/Users/27063/AppData/Local/Programs/MiKTeX/tex/latex/unicode-math/unicode-math.sty
```

影响：此前因缺 `unicode-math` 必须带自写 `--template` 的 pandoc→PDF 链路，现在**默认模板即可**：

```
pandoc t.md -o t-default.pdf --pdf-engine=xelatex -V CJKmainfont="Microsoft YaHei"
```

自定模板产物 47,680 B → 默认模板 20,842 B。体积变小是因为数学部分改用 OpenType（Latin Modern Math）而非 legacy CM，不是内容缺失。仍有一条无害告警：`You have requested release 2026/11/01 of LaTeX, but only release 2025-11-01 is available`。

注意 `mpm --install` 已被标记 deprecated，未来版本会移除，届时需改用 MiKTeX Console 或其它入口。

## 3. Linux 对端：全程零下载，达标靠补软链

用户限定对端「承担写作和阅读类任务，不作为计算节点」，因此中断了正在下 ffmpeg 静态包的 subagent，清掉未完成的 `ffmpeg-static.tar.xz`（1.2 MB）与 6 个未安装的 .deb，`~/dl` 回落到 4.0K。

同时对端 `~/.local/dpkg/` 里 7zip / bat / fzf / mpv / sqlite3 的 .deb **早就 `dpkg -x` 解开过**，只是没链进 PATH。最终只做三件零下载操作：
- fzf、sqlite3 软链进 `~/.local/bin`；
- yt-dlp shim 改指向 `~/.venvs/tools`（原 shim 指向已失效的 python 环境，报 Traceback；改后输出版本 `2026.12.06`）；
- 删掉指向不存在 `/usr/lib/7zip/7z` 的坏软链（7z 解包后仍缺库，保留坏链比没有更误导）。

验收 9 项全 OK：`mpv / yt-dlp / fzf / sqlite3 / rg / jq / tesseract / mutool / pdftotext`。

### 误判根因（可复用）
上一轮 subagent 把对端 `mpv` 判为 MISSING，实际 `mpv v0.41.0` 一直在且可用。原因是 **`command -v` 在 ssh 的非交互 shell 里拿不到完整 PATH**，`~/.local/bin` 可能不在其中。判断对端是否有某工具时，应显式检查 `~/.local/bin`、`$HOME/opt/*`，或直接试跑版本号，不要只依赖 `command -v`。

## 4. PATH 生效边界

`D:\Toolbox\bin` 已写入用户级 PATH 并排在机器级之前，但**已运行的进程（当前 bash、正在跑的 dsh）拿不到新 PATH**，必须重开终端或重启 dsh。所以「PATH 已改」与「当前 shell 能用」是两件事，验收要用新 shell 复测。

## 仍待决定/未完成

- winget 源：修复路线已交给 subagent（f81ed12e）执行，结果未回；不阻塞现有工具链。
- Windows 侧 `7z` 只在 `D:\7-Zip` 原件上加了 PATH，未在 `D:\Toolbox\bin` 放副本，按 PATH 解析到的是原件。
- 审计清单与卡点记录：`.dsh/.learn/run/env-audit/GAP-LIST.md`、`.dsh/.learn/gaps.md`。
