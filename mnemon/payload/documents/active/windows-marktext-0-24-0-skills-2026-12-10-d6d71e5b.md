---
id: "d6d71e5b-3844-4900-bac4-544e0029ea2f"
title: "Windows MarkText 0.24.0 便携版落盘 + 双机 skills 目录形态差异与写锁定案（2026-12-10）"
description: "2026-12-10：Windows 侧 MarkText 0.24.0 只能走 portable（winget/NSIS 皆失败，坏包根因是代理截断）；0.24.0 CLI 拒绝 Chromium 开关 ⇒ CDP 截图 Linux 成立、Windows 不成立；实测六种围栏全部渲染、`$$` 禁令已无已知理由；并纠正「ai-skills 无版本控制」的口误，定位双机漂移真因是 Windows symlink / Linux 实体目录同路径两套内容，给出 C1/C2 写锁与合并方案与社区工具取舍。"
status: "active"
created_at: "2026-12-09T23:05:39.143Z"
updated_at: "2026-12-09T23:05:39.143Z"
content_hash: "6a9bc0769fda2708b87aaab942ab4f04bde28c405e3385c4aac6708914ff2051"
source_paths:
  - "ai-skills/learn-translate/SKILL.md"
  - "ai-skills/learn-translate/references/changelog.md"
  - ".dsh/skills/learn-translate/SKILL.md"
session_ids:
  - "f91caab9-bd88-4725-8e5e-cdfa302155ef"
memory_body_ids:
  []
---

# Windows MarkText 0.24.0 便携版落盘 + 双机 skills 目录形态差异与写锁定案（2026-12-10）

相关文档：`94e30a98-fb73-40e1-9bd2-696462bdbf1f`（skills 根目录真身收敛与「删了又复活」根因）、`df1339c7-ede6-4749-b2fc-8e7a84ec466a`（Linux TianQue MarkText 0.19.1→0.24.0 与 asar 取证）。本文只记 2026-12-10 这一轮新增的部分。

## 一、Windows 侧 MarkText 0.24.0：只能 portable，且首次下载包是坏的

| 路径 | 结果 |
|---|---|
| `winget install MarkText.MarkText` | 失败 `InternetOpenUrl() failed. 0x80072efd` —— winget 走 WinHTTP，不读 `HTTP_PROXY=127.0.0.1:31181` |
| `fetch_file` 下 setup.exe（148.6 MB） | 成功，但安装跑不动 |
| `setup.exe /S`、提权 `/S` | 静默挂住 / exit 2，NSIS 安装器在本机装不动 |
| `curl` 走代理解压 portable zip | `SSL: WRONG_VERSION_NUMBER` / `schannel: server closed abruptly` —— 代理就是元凶 |
| `curl --noproxy '*'` 直连（第一次） | 187,478,605 B，**坏包**：`7z t` 报 `Data Error : resources.pak`，缺 `v8_context_snapshot.bin` |
| 坏包启动表现 | `[FATAL:gin\v8_initializer.cc:664] Error loading V8 startup snapshot file` |
| `curl --noproxy '*'` 直连（重下） | 196,080,195 B，`7z t` 零错误，112 文件 / 524 MB |
| 解压落点 | `C:\Users\27063\Programs\MT2\marktext.exe`（249,797,632 B），`v8_context_snapshot.bin` 753,112 B 在位 |

差的 8.6 MB 是被截断的 `resources.pak` 与 snapshot。教训：Electron portable 包**必须先 `7z t` 验完整性再解压**，体积对不上就是坏包，不要先归咎于安装方式。早先解压出的 `C:\Users\27063\Programs\MarkText\` 是坏包残留，可弃。

## 二、0.24.0 的 CLI 平台边界（技能 32.5 适用范围收窄）

MarkText 0.24.0 的 CLI 直接拒绝 Chromium 开关：

```
MarkText.exe: bad option: --user-data-dir=...
MarkText.exe: bad option: --remote-debugging-port=9557
```

- **Windows 构建**：CDP 截图路线不可用（`--remote-debugging-port` 起不来）。
- **Linux 0.24.0**：同一套 CDP 分段截图仍成立（1400×3650 缝合出图，见 `shot-linux-marktext.png`）。
- 结论：技能 32.5 的 CDP 路线要写成「Linux 成立、Windows 不成立」，是 **Windows 构建的 CLI 行为差异**，不是版本差异。Windows 侧要视觉验证只能靠人眼，或退回 grep `app.asar` 里的渲染库做静态证据。

## 三、围栏渲染实测（Linux MarkText 0.24.0，像素级）

` ```sequence `（手写体标题框+生命线+4 箭头）、` ```mermaid sequenceDiagram `（autonumber ①–④）、` ```mermaid graph LR `、` ```math `（KaTeX 分式）、行内 `$...$`、裸 `$$`（DOM 为 `FIGURE.mu-math-block > DIV.mu-math-preview > SPAN.katex-display`）**全部出图**。

`$$` 这一条最要紧：MarkText 与 GitHub 都支持，铁律 6 禁令的两种常见理由（本地不认 / 云端不认）被同时排除 ⇒ 该禁令目前是**没有已知理由的习惯**。处理原则：补出真因或撤销；核实前照禁执行，因为统一 math 围栏本来只有一种写法，改 `$$` 换不来收益。

技能侧同期写入（双机 md5 一致 `be8c15fe…`，`SKILL.md` 453 行）：第 7 节「可选图型：时序图」判据（≥2 独立执行流 + 消息有方向 + 因果约束 → 时序图；单流 if/else 与循环 → 流程图）、32.7 跨端语法白名单（`==` / `{+ +}` / `^sup^` / `>>>` / 字母列表 / sequence 围栏：GitHub 不认，不用）、32.5 平台边界段、`$$` 一格改写。

## 四、纠正一条口误 + 双机漂移真因

上一轮说「`C:\Users\27063\ai-skills` 不是 git 仓库、技能没有版本控制」是**错的**。`.dsh` 仓库经 `skills` 这个 symlink 跟踪了 130 个 skills 文件（`git ls-files -s skills/learn-translate/SKILL.md` → `100644` blob），每次编辑立刻出现在 `git status`。

真正的病根是目录形态不一致：

| 机 | `~/.dsh/skills` 形态 | git 行为 |
|---|---|---|
| Windows | symlink → `~/ai-skills` | `core.symlinks=false`，穿透目录读内容 |
| Linux | 实体目录 | 存自己的内容（`/home/tianque/.dsh/skills/...`） |

同一个 git 路径在两边指向不同物理内容 ⇒ 4 个 `SKILL.md.conflict.linux.*.bak` 与 47 行漂移都由此而来（Windows 曾严格超集）。所以「建新 git 仓库」这类方案是多余的，真正要治的是**统一两边目录形态**（推荐 Linux 也 `ln -s ~/ai-skills`，再 `rsync -a` 对齐内容）。

## 五、写锁：只覆盖三分之一，方案定 C + A

三种「覆盖」要分开：①同机两会话并发写 → 锁能防；②双机各改一份同步时互相覆盖 → **合并问题**，锁管不了；③`sync_dsh.py` 纯并集把删掉的补回来 → 锁管不了。已发生的两次事故都属于 ②③。

- **C（治根）**：`git config pull.rebase true` + `git config rerere.enabled true`（Git 官方能力，零成本）；统一目录形态；改完 `git add skills/... && git commit && git push`，对端 `pull --ff-only`。
- **A（兜日常）**：约 60 行 `skill-guard.py`：`mkdir` 原子加锁（比 `O_EXCL` 更跨文件系统可靠）+ mtime 心跳判 stale，只防同机多会话并发。跨机锁除非共享文件系统，否则做不了也不该做；跨机靠单写者（Windows 写、Linux 只收）。
- **B（lockfile）单独上不够**：agent 崩溃留死锁需 `--force`，且根本不覆盖 ②③。

社区工具取舍：`proper-lockfile`（moxystudio）的 **mkdir 原子锁 + mtime 心跳（默认 stale 10 s、每 5 s touch）** 是最值得抄的设计；`portalocker`（Python）跨平台但不做 stale，需自补心跳；chezmoi / yadm 解决的是「配置分发」而非「同一路径两个实体」，属过度设计，不推荐。

待用户拍板的下一步：`C1`（开两个 git 开关 + 统一目录形态）或 `C2`（C1 再加 `skill-guard.py`）。用户已同意 C + A 方向并要求参照社区优化。
