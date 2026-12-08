---
id: "65e2948c-0231-4eb7-9180-d00fa38b3326"
title: "学习文档图片打包定案：交付版 base64 内嵌 + .src.md 源（mdimg.py，2026-11-12）"
description: "Markdown 学习文档的图片策略定案：交付版 .md 用 base64 内嵌自包含、源文件 .src.md 保留相对路径 + assets/；含 A/B/C 三方案实测体积与最长行、MarkText/CodeMirror 承受度、mdimg.py 双端路径与 --out 陷阱、触发事故与 SKILL 契约第 19 条。"
status: "active"
created_at: "2026-11-12T10:40:56.856Z"
updated_at: "2026-11-12T10:40:56.856Z"
content_hash: "acf034519402f00e33e0d574d46a608d151d1619355053051b2acb158a79e0bf"
source_paths:
  - ".dsh/storages/tools/mdimg.py"
session_ids:
  - "d8df6888-5ebc-43ef-a299-2351b889bc27"
memory_body_ids:
  []
---

# 学习文档图片打包定案：交付版 base64 内嵌 + `.src.md` 源

定案时间 2026-11-12。适用于 `~/桌面/待处理文件夹/...`（Linux）与 `D:/Desktop/课程文件/待处理文件夹/...`（Windows）下的数学/算法类学习文档。

## 触发事故：相对路径随文档搬家而断

文档从 `待处理文件夹/数学/` 移到 `待处理文件夹/计算机/算法导论/` 时，`assets/` 没跟着走，md 里三条 `![...](assets/xxx.svg)` 全部渲染为损坏图。

根因：`assets/` 是相对路径，基准是 **md 文件自身所在目录**，不是"文件原本在哪儿"。pdf 不受影响，因为图已嵌进文件内部。

修复时用 grep 逐条验证引用可解析，并确认源目录 `数学/` 下已无其它 md 依赖这份 assets 后再搬。搬家前自检：

```bash
grep -o '](assets/[^)]*)' x.md | sed 's/^](//;s/)$//' \
  | while read f; do [ -f "$f" ] || echo "MISS $f"; done
```

## 四方案与实测数据

| 方案 | 做法 | 体积 | 最长行 | 结论 |
|---|---|---|---|---|
| A 相对 | md + assets 整包搬 | 24 KB | 正常 | 编辑器流畅，但"文档=一个目录包"，单发一个文件就断 |
| B base64 内嵌 | `data:image/svg+xml;base64` | 354,013 B（345.7 KB） | 137,080 字符 | **定案** |
| C 绝对路径 | 写死物理路径 | 24,030 B | 正常 | 换挂载点/改名/换机即失效，双端要两套 |
| D symlink | 目标目录 `ln -s` 指回 | 同 A | 正常 | 链接删了就断，比 A 更脆 |

关键实测：

- 相对路径版三条引用解析全 OK，体积无变化。
- 绝对路径版体积不变，但指向的是 `/media/OS` 挂载点解析出的**物理**路径，NTFS 换挂载点即失效；写 `~/桌面/...` 走 symlink 比物理路径稍稳，仍不解决双端。
- base64 版 3 张 svg 全部内嵌，双端各一份（Linux 354,013 B、Windows 354,327 B，差异来自换行/路径上下文），**最长单行 137 KB**。

## MarkText 承受度（实测，而非估算）

MarkText 编辑区是 CodeMirror，tokenize 按行进行，137 KB 单行属极端值（一般建议单行 < 10 KB）。用户实际打开滚动/光标测试后判定"卡顿一般般"，可接受，故 B 方案落地。

需要留意的是**在那一行里编辑**（改一个字符、Ctrl+Z、方向键走完整行）才会明显卡；日常阅读不受影响，且 base64 段本来不会被编辑。

降级预案（未启用）：png 内嵌约 161 KB / 单行 ~60 KB（位图，110 dpi 够阅读）；或 svgo 压 svg 再内嵌约 250–280 KB / 单行 ~100 KB（无损但空间有限）。

## 文件约定（两端一致）

```
xxx.md        354 KB   交付版，base64 内嵌，自包含；对外分发只给这一个文件
xxx.src.md     24 KB   源，相对路径 + assets/；改图/改引用改这份
assets/                3 svg + 3 png + src/*.py，图的源，保留
```

当初的对照文件 `*.relative.md` / `*.selfcontained.md` / `*.abspath.md` 属临时中间产物，定案后清理，只留 `.md` 与 `.src.md`。

## 工具 `mdimg.py`

```
Windows  C:/Users/27063/.dsh/storages/tools/mdimg.py
Linux    /home/tianque/桌面/常用功能性脚本/mdimg.py
```

```bash
python mdimg.py doc.md                                   # 默认 embed，原地改（先存 .bak）
python mdimg.py doc.src.md --out doc.md                  # 从源生成交付版 ← 最常用
python mdimg.py doc.md --mode absolute --base <目录>      # C 方案，留作备用
```

每次输出一行自检，缺图直接报路径退出，不静默生成缺图文档：

```
mode=embed  写入 …/doc.md  354013 bytes  图片 3 处  最长行 137080
```

**陷阱**：默认原地改。从 `.src.md` 生成交付版时漏写 `--out`，会把源里的相对路径永久替换成 base64，之后改图只能从 assets 重建引用。正确写法固定为 `--out`。

## 已沉淀到 skill

- `references/figures.md` §5 新增一条：交付版图片一律 base64 内嵌，写明触发事故（`数学/` → `计算机/算法导论/` 三图全断）与 MarkText 实测承受度。
- `SKILL.md` 契约表新增**第 19 条「图片自包含」**：相对路径与绝对路径均算未完成。
- 四端文件 md5 一致（`SKILL.md 8b68102531`、`references/figures.md d87d4160e0`）。

## 维护提醒

改图流程是 **改 py 源码重画 → 重跑内嵌脚本生成交付版**；只改 md 正文不必重跑。B 版特有的失效方式是"图和正文不同步"——图更新了但交付版没重新生成，所以改完图务必重跑一次并核对自检行的"图片 N 处"。
