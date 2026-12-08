---
id: "975e9d6a-d926-4241-adda-ef74e91a7556"
title: "MarkText TOC 页码必须是 heading 前缀 pNN：203px 面板宽度实测与 DOMPurify 白名单（2026-12-07 推翻尾部方案）"
description: "推翻 853c919d 的「页码追加到 heading 末尾」方案：默认 203px TOC 面板下尾部 （pNN） 94/94 全被 ellipsis 裁掉、可见率 0；前缀 `pNN ` 占 24.6px、101/101 可见。含面板/标题宽度实测表、getTOC 的 DOMPurify ALLOWED_ATTR: [] 只剩四种内联语义、grep '^#{1,3}' 漏掉 #### 级标题的坑，以及六端同步 md5 与 commit。"
status: "active"
created_at: "2026-12-06T18:29:50.745Z"
updated_at: "2026-12-06T18:29:50.745Z"
content_hash: "9f29fbb929a26887610c8e4e6d2127e0d059e370ddaca82c99a68b8b0b7f6e6d"
source_paths:
  - "ai-skills/learn-translate/references/format.md"
  - "ai-skills/learn-translate/SKILL.md"
  - "01-教材/Strang_LaLFD_part002_p051-100.md"
session_ids:
  - "71d9ca8f-56c6-4106-a211-40e10c4000bb"
memory_body_ids:
  []
---

# MarkText TOC 页码：必须是 heading 前缀（2026-12-07 实测推翻尾部方案）

**本文修正 `853c919d-aada-4505-8c53-c457102b8801`**（前序结论「页码以纯文字全角括号追加到标题末尾」）——那一版写入后用户报障「目录里还是看不到页码」，实测原因不是渲染器不支持，而是**尾部页码必然被 ellipsis 裁掉**。前序文档中「MarkText TOC 取 heading 的 innerHTML、读不到 blockquote 页眉行」与「mtime 晚于编辑器启动时刻 ⇒ 窗口旧」两条判据仍然成立，本文只推翻页码位置。

## 一、结论（可直接执行）

```
# p46 Strang LaLFD Part I（线性代数与从数据中学习）
## p46 注 1 — 能量定义为何是一个好的定义
### p95 谱半径（The Spectral Radius）
#### p92 Highlights of Linear Algebra（线性代数要点）
```

页码写进 heading 文本的**前缀**，格式 `pNN `（纯文字 + 半角空格），**不是后缀**。

## 二、为什么尾部不行：宽度实测

| 写法 | 占宽 | 默认 203px 面板可见率 |
|---|---|---|
| 尾部 `…（p46）` | 52.6px | **0 / 94 = 0%**（上一轮方案） |
| 前缀 `p46 …` | 24.6px | **101 / 101 = 100%** |

- TOC 面板默认宽度 203px；对应可用文本宽度按层级递减：`#` 179px / `##` 169px / `###` 159px。
- 标题自身宽度：**中位 342px，最长 1611px** —— 已远超可用宽度，尾部页码位于 ellipsis 之后，任何渲染都拿不到。
- 把面板拖到上限 600px 也只让 90–96 行放得下，且用户不会去拖 —— **不能靠改面板宽度当解法**。

## 三、为什么不能用灰字/注释：getTOC 的 DOMPurify 配置

`getTOC` 的 DOMPurify 配置为 `ALLOWED_ATTR: []`：

- `<span style="color:#7f8c8d;">p62</span>` → **标签与 style 全部被剥掉**，只剩文本 `p62`（无法靠颜色弱化页码）。
- `<!-- p62 -->` → 被词法器当作注释，**整块消失**，而非隐藏显示。

能穿过这道白名单的内联语义只有四种：`**p62**` / `*p62*` / `~~p62~~` / `` `p62` ``。若嫌 `p46` 视觉上抢眼，`~~p46~~`（65% 透明 + 删除线）最接近灰字效果，是唯一可行的替代。

## 四、顺带修掉的坑：`####` 级标题

`grep '^#{1,3} '` **不匹配四级标题**。本文件 101 个 heading 中 `#`=15、`##`=15、`###`=64、`####`=7，第一轮只处理了 94 条，7 个 `####` 被静默漏掉。计数闸门要用 `grep -c '^#\{1,4\} '` 并对齐「标题总数 == 带前缀数 == 101」。

## 五、改动前后的一致性证据

- 改前确认**文件内无内链**：`grep -c '](#'` = 0、`grep -c '<a id='` = 0 ⇒ 改 heading slug 不会断链。
- 核验：`带前缀 pNN 的标题: 101`、`标题总数: 101`、`残留尾部（pNN）: 0`；加粗体检「失效数 0」。
- commit `63baa7e`，文件 md5 `64ee59590b004b762b9b7979b9d5ebbc` 在六端一致：
  Windows 源仓 / Windows gh-publish / Linux `~/桌面` / Linux 课程仓镜像（两侧各一）。
- push 时遇到 `hint: 'git pull' before pushing again`，用 rebase 到一个未冲突的 sync commit 后重推（不改文件内容），再验 md5。
- 技能侧已写入 `SKILL.md` 铁律 49 与 `references/format.md`，双机 md5 `faa86a4acbe2d5ae8d77f48d83b83ec8` / `6338c02abe554c44cfcffa46d6f3a0a3`。

## 六、交付话术仍必须包含

MarkText / Typora 不监听外部改动，改完文件后要求用户 **完全退出 MarkText 进程再打开**；`Ctrl+R` 不重建 muya 的 parse 结果，TOC 抽屉尤其不重建。判定「是不是窗口旧」用本文前序文档的 mtime 判据：

```bash
stat -c %y <文件>
ps -o lstart= -p $(pgrep -f marktext | head -1)
```
