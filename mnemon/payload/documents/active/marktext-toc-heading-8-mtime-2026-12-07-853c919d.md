---
id: "853c919d-aada-4505-8c53-c457102b8801"
title: "MarkText TOC 页码只能写进 heading（8 标题实测）与「窗口内容旧」的 mtime 判据（2026-12-07）"
description: "Strang 18.065 part002 页码工程的两次实测结论：① MarkText 左侧 TOC 渲染 heading 的 innerHTML，读不到 blockquote 页眉行，故 94 条页码以纯文字全角括号追加进标题；② 用户「还是问题依旧」的真实原因是编辑器进程启动早于文件 mtime，给出 stat/ps 一条判据与「Ctrl+R 不足、须完全退出进程」的话术修正。"
status: "active"
created_at: "2026-12-06T18:15:28.027Z"
updated_at: "2026-12-06T18:15:28.027Z"
content_hash: "3df6e5c237f6762a679cbbbd9dac6483dab68806b6f5964bb1b5e84c23444207"
source_paths:
  - "ai-skills/learn-translate/references/format.md"
  - "ai-skills/learn-translate/SKILL.md"
  - "01-教材/Strang_LaLFD_part002_p051-100.md"
session_ids:
  - "406a7d30-ba2e-4d0a-8cac-92f47da3a6aa"
memory_body_ids:
  []
---

# MarkText TOC 页码与「窗口内容旧」判据（2026-12-07）

前序：`601bfe9b-1c25-4fc5-8938-b65a2dc649e2`（MarkText 0.24.0 同文件锚点、slug 被 span 污染）——本篇只记本轮新增的两条可复用结论，锚点规则不重复。

## 1. TOC 页码必须写进标题文本

用户反馈「这个目录为什么没有页码」。实测环境 MarkText 0.24.0 / Electron 45，样本 `01-教材/Strang_LaLFD_part002_p051-100.md`（3701 行 / 50 页 / 94 个标题 / 179 个 ` ```math ` 块），一条 heading 一个变量并列在同一份 md 内：

| 标题写法 | TOC 是否显示页码 |
|---|---|
| `# 甲 无页码` | 无 |
| `# 乙 全角括号（p62）` | ✅ |
| ``# 丙 code 标签 `p62` `` | ✅，但渲染成灰色底块 |
| `# 丁 del 标签 ~~p62~~` | ✅，被划过 |
| `# 戊 sup 标签 ^p62^` | ✅ |
| `# 己 mark 标签 ==p62==` | ✅，高亮 |
| `# 庚 bold 加粗 **p62**` | ✅，加粗 |
| `# 辛 span 无 style <span>p62</span>` | ✅ |
| `### …（Singular Values …）<span style="color:#7f8c8d;">p62</span>` | ✅，灰色底小标签 |

两条由对照表证死的推论：

- **TOC 取 heading 的 HTML 走 innerHTML，不是 `textContent`**——否则 code / del / mark / span 的样式不会生效。
- **正文里的灰色页眉行（`> <span style="color:#7f8c8d;"> p 62 ｜ §I.8 …</span>`）TOC 完全读不到**：它是 blockquote 里的段落，不是 heading。所以页码只能进标题文本本身。

## 2. 选定写法与理由

纯文字全角括号追加到标题末尾：

```markdown
## 注 11 — K-L 变换与 PCA：SVD 的随机版本（p61）
### The Polar Decomposition A = QS（极分解 A = QS）（p67）
```

不选 `<span style="color:#7f8c8d;">p62</span>` 的理由：

- 标题里普遍已有一层 `<span style="color:#2471a3;">`，再套一层，Pandoc 导出 PDF 时对标题内 raw HTML 处理不稳。
- 纯文字在 MarkText / Typora / GitHub / Pandoc 都显示，不绑定单一渲染器。
- 与页眉行不冲突，两者分工：页眉给正文读者，括号给 TOC 读者。

## 3. 验证口径

- `markdown-it-py`（MarkText 同款引擎）逐条 dump `<h*>` 内容：页码落在 `</h*>` 内、加粗与 span 未被破坏，6 个样本全对。
- 结构体检：标题内 `**` 个数全偶数配平；`check-bold.py` 失效数 0；`$$`=0、`[2pt]`=0、控制字符 0、179 个 math 块未动。
- `git diff --numstat` = `94 94`，证明只动了那 94 行标题。
- 落盘后四端 md5 一致（Windows 源仓 / Windows gh-publish / Linux `~/桌面` / Linux 课程仓镜像）= `075fe87341b475aaee3d82f7fa321f65`，commit `be6badc`。

## 4. 「用户说问题依旧」= 窗口内存旧，不是文件不对

事故时间链（对端 Linux，用户实际打开的路径）：

| 事件 | 时刻 |
|---|---|
| 旧 MarkText 进程 PID 1079638 启动 | 01:29:37 |
| 写入 94 条带页码标题到磁盘 | 01:56:37 |
| 用户重启后新进程 PID 1274571 | 02:04:47 |

旧进程从未读过 01:56 之后的文件；磁盘四端 md5 已一致、94 条标题全带页码。用户重启后自行确认「似乎好了」。

可机械执行的判据（5 秒）：

```bash
stat -c %y <file>                                   # 文件 mtime
ps -o lstart= -p $(pgrep -f marktext | head -1)     # 编辑器启动时刻
```

**mtime 晚于启动时刻 ⇒ 文件是新的、窗口是旧的**，不必等用户再说「还是不行」。

另一条修正：**「Ctrl+R」不够**——MarkText 的 Ctrl+R 不保证重建 muya 的 parse 结果，TOC 抽屉尤其不重建；交付话术必须写「完全退出进程再打开」。

## 5. 落地位置

- `ai-skills/learn-translate/references/format.md` 4.5.3 新增第 9 条（8 标题对照表 + 两条推论 + 选定写法 + 三条理由）；同时把节首「注释只给程序看；读者看到的是正文里那一行灰色页眉」改成三处并列（注释 / 页眉行 / 标题括号），消除与 TOC 并存后的自相矛盾。
- `ai-skills/learn-translate/SKILL.md` 契约 12② 补入上述 mtime 判据与「须完全退出进程」，铁律 49 追加指针。
- 同步：两侧 `SKILL.md` md5 `61eaf7bab38782562fd25e7e4955ed33` 一致；`format.md` 两侧 `73503d3c0cb1597512e289e5db6a8e60` 一致。

## 6. 教训

同一错误犯两次：上一轮只写了「请关掉重开」的话术，没对账窗口启动时刻，等于凭空断言。凡是「让用户重载」的结论，都必须先取 mtime 与进程 lstart 对照，否则不该给出。
