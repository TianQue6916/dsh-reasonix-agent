---
id: "9d50b901-664b-4347-ac18-1a7648cf1a0a"
title: "Windows 天阙九泉 命令行/文档工具缺口审计与落地（2026-12-08）：D:\\Toolbox 版次、PATH 顺序、winget 权限根因、pandoc/ffmpeg/OCR 实测替代"
description: "本机（非管理员 Windows，用户 27063）就\"为什么过去两个月装不上工具\"做的实测审计：D:\\Toolbox\\bin 现有版次清单、Toolbox 与 Octave 的 PATH 先后决定 ffmpeg 是否带 subtitles/drawtext/ass、winget 源坏死的 ACL/SQLite 根因与唯一修法、pandoc 取代手写 md2html-lite.py 与 md2pdf.js 的实测证据、RapidOCR 识别扫描件的实测数值、ffprobe 假副本与 imageio-ffmpeg 卸载两个坑。关联 7b240924。"
status: "active"
created_at: "2026-12-08T14:52:28.267Z"
updated_at: "2026-12-08T14:52:28.267Z"
content_hash: "f4c77daa17debfdd2e248a9ec6a1dea6fe86a774d4f0cb6c7a4ace9ca2e0f393"
source_paths:
  - ".dsh/.learn/run/env-audit/GAP-LIST.md"
  - ".dsh/.learn/run/env-audit/inventory.md"
  - ".dsh/.learn/run/env-audit/evidence.md"
  - ".dsh/.learn/gaps.md"
session_ids:
  - "36a9b39d-4ee8-478f-aaf1-beb8419de211"
memory_body_ids:
  []
---

# Windows 天阙九泉 工具缺口审计与落地（2026-12-08）

时间：2026-12-08 22:00–22:50。动因：用户质疑"过去两个月里所有『装个工具』的事情都被挡住"，要求给出清单而不是逐个手工试。
本机：`win-jiuquan`（Windows，用户 `27063`，**非管理员**）。审计现场留档：`.dsh/.learn/run/env-audit/inventory.md`、`evidence.md`、`GAP-LIST.md`、`.dsh/.learn/gaps.md`。

## 一、已落地到 `D:\Toolbox\bin`（实测路径解析，非推测）

| 工具 | 版本 | 替代了什么 |
|---|---|---|
| `pandoc` | 3.6.4 | 手写 `md2html-lite.py`（223 行）+ `md2pdf.js`（71 行） |
| `rg`（ripgrep） | 14.1.1 | 只能靠 `find` + Python 逐一遍历 |
| `jq` | 1.7.1 | 只能靠 Python 逐行解析 22996 条 `tool-calls.jsonl` |
| `fd` / `bat` / `fzf` | 10.2 / 0.25 / 0.67 | 同类找文件、看文件 |
| `ffmpeg` 完整版 | **9.0.2**（essentials_build, gyan.dev） | Octave 11.3.0 附带的 4.2.11 精简版 |
| `7z` | — | 装在 `D:\7-Zip\7z.exe`，**不在** Toolbox |

旁证：`mpv` 解析到 `AppData\Local\Microsoft\WindowsApps\mpv.exe`（商店 stub，非真二进制）；`yt-dlp` 在 `AppData\Local\Programs\Python\Python313\Scripts\`。

## 二、PATH 顺序是硬约束（踩过两次）

- 机器级 PATH 里**没有** `D:\Toolbox\bin`；只写用户级 PATH 时长度 1064，新 shell 一度仍解析到 `D:\Octave-11.3.0\mingw64\bin\ffmpeg.exe`（旧 4.2.11，无 `subtitles`），其余 rg/jq/fd/bat/fzf/pandoc 全 MISSING。
- 结论：**`D:\Toolbox\bin` 必须排在 Octave 的 `mingw64\bin` 之前**，否则 `ffmpeg` 永远是被阉割的那份，且故障表现是"filter not found"而不是版本号错误。
- 判别方法：`ffmpeg -filters | grep -E 'subtitles|drawtext|ass'` —— 完整版三条都在（本次计数 18），精简版缺 `subtitles`。
- 修好后逐项复核（新 shell 视角）：ffmpeg/rg/jq/fd/bat/fzf/pandoc 全部解析到 `D:\Toolbox\bin\*.exe`，7z 解析到 `D:\7-Zip\7z.exe`。

## 三、两个"假成功"坑

1. **`ffprobe` 被复制成 `ffmpeg.exe` 的副本**：两者不是同一二进制，副本跑起来行为不对，已删除。所以 `D:\Toolbox\bin` 现在只有 7 个 exe、**没有 ffprobe**；需要 probe 时另取同版本 gyan.dev 包里的 `ffprobe.exe`。
2. **`imageio-ffmpeg==0.8.2` 占 C 盘**：二进制复制到 D 后 `pip uninstall` 掉，释放 C 盘空间，脚本里不要再依赖 `imageio_ffmpeg.get_ffmpeg_exe()`。

## 四、winget 源坏死的真根因（这是"装不上工具"的总闸）

不是"没配好"，是权限：

- `index.db` 位于 `C:\Program Files\WindowsApps\Microsoft.Winget.Source_2026.730.620.39_neutral__8wekyb3d8bbwe\Public\`，ACL 里 `BUILTIN\Users = ReadAndExecute`（另有多条 capability SID 只读），只有 `NT SERVICE\TrustedInstaller` / `SYSTEM` 有 FullControl。
- SQLite 打开库时要在**同目录**创建 `-wal` / `-shm`，目录只读 ⇒ 报 `0x87AF000E unable to open database file`。
- 结论：非管理员无解。唯一修法是**一次管理员权限的 `winget source reset --force`**（待用户决定执行）。
- 关联既有记录 `7b240924-34c9-481c-b563-b6eff03fef56`：该文已记 `winget.exe` 本身是 WindowsApps 下的符号链接、HKCU\Environment 写不了等同类限制；本条补上了"源库 ACL 导致 0x87AF000E"这一层。
- 这解释了为什么过去的对策只能是手搓脚本或退回 pip/npm。

## 五、能力验证（"装了"不等于"能用"）

- **pandoc 取代手写转换器**：`pandoc t.md -o t.html --standalone --mathjax` → 4319 bytes，输出含 mathjax 与 `<table>`。原 `md2html-lite.py` 自陈的三个 bug（孤立 `|` 行死循环、`\$` 与 `$$` 混排错配、HTML 标签污染 math 匹配）在 pandoc 路线下整体不存在。
- **RapidOCR + onnxruntime 对中文/手写批注**：生成 200×100 测试图跑通，输出 `'Chinese OCRtest 12345'`，置信度 0.887，三段耗时约 3.05s（首次加载）/0.04s/1.36s。
  - 坑：在 `C:\Users\27063` 下 `img.save('ocrtest.png')` 直接 `PermissionError: [Errno 13]`，改用绝对临时路径才可写。
- **无文本层 PDF（扫描件）判据**：`pdftotext` 输出极少 ⇒ 判为需 OCR。本次候选集中命中的有 `Documents/iLovePDF/WelcomeGuide.pdf`、`Documents/医疗期认定及延长申请-20261016.pdf`、`Documents/回复函-劳动争议友好协商*.pdf`（多版）、`Documents/源料-EE364a/03-作业与解答/HW1|HW2 解答.pdf`。

## 六、未完成 / 交接

- **DjVu 链**：SourceForge 目录页直链 `.../DjVuLibre_Windows/3.5.29%2B4.12/DjVuLibre-3.5.29_DjView-4.12_Setup.exe/download` 已下载成功（23,642,825 bytes，`PE32 … Nullsoft Installer`）。**注意**：先前用 `djvu.exe` 抓链只拿到 154 字节的 HTML（`code:404`），判"已下载"是假成功。后续走 NSIS 解包取 `ddjvu`/`djvused`，不要跑安装器（需要 UAC）。
- 其余缺口由 4 个并行 subagent 补齐（命令行基础件、DjVu/文档链、Linux 对端 `linux-tianque` 补装、Python 视频字幕链），结果未进入本检查点。
- 双机提醒：`D:\Toolbox` 只在 Windows 这一份；Linux 对端的对应工具需各自 `apt`/`pip` 装，**同名路径不等于同一份文件**。
