---
id: "601bfe9b-1c25-4fc5-8938-b65a2dc649e2"
title: "MarkText 0.24.0 同文件锚点规则：slug 被 span 污染、必须显式 a id；learn-translate 回填与 Lec19 实施（2026-12-05）"
description: "承接 df1339c7 的升级与链接能力取证，记录本轮新增的可复用结论：同文件指路必须写成链接、标题内嵌 span 会污染自动 slug 故必须显式 a id、format.md 4.8/4.9 回填内容与三端 md5、Lec19 讲义 8 锚点 + 4 链接的实施与校验口径、以及「内嵌 base64 占 97.5% 时改报字数」的汇报教训和未决的渲染问题。"
status: "active"
created_at: "2026-12-05T14:33:35.790Z"
updated_at: "2026-12-05T14:33:35.790Z"
content_hash: "bde8b2a8e927457a2cae8efa6a62667f9a4fd0cb10398adc9c4c34f182fc8a01"
source_paths:
  - "ai-skills/learn-translate/references/format.md"
  - "ai-skills/learn-translate/references/runtime-and-appendix.md"
  - ".dsh/.learn/run/marktext-report-local.md"
session_ids:
  - "13ec29b7-2baf-43b1-a10e-3911e52daa3f"
memory_body_ids:
  []
---

# MarkText 0.24.0 同文件锚点规则与 learn-translate 回填（2026-12-05）

前序与依据：`df1339c7-ede6-4749-b2fc-8e7a84ec466a`（0.19.1 → 0.24.0 升级 + `resolveLocalLinkTarget` / `SCROLL_TO_ANCHOR` 代码级取证）、`d5c14916-1991-4821-a1bb-a6652c688941`（learn-translate v4.1/v4.2 架构沿革）。原报告 `~/.dsh/.learn/run/marktext-0.24.0-upgrade-report.md`（Linux）/ `marktext-report-local.md`（Windows 副本）已由 206 行扩到 230 行、10,789 B，双机 md5 `b605dd32`。

## 一、可跳转的五类目标（0.24.0）

从 asar 符号与调用链得出（**代码级推断，未在 GUI 逐条点验**）：

| 写法 | 是否跳转 |
|---|---|
| `#标题`（同文件） | 是 |
| 中文标题的自动 slug | 是（0.24.0 的 slug 改成 Unicode-aware；旧版 `[^\w\s-]` 会把中文删空） |
| `other.md#sec`（跨文件） | 是（旧版只打开文件、不定位） |
| `<a id="x"></a>` + `#x` | 是（TOC 找不到时回落 `getElementById`） |
| `#L12` 行号锚点 | **否**，且不报错——静默失效 |

`#L行号` 必须写成禁令：它不抛错、只是不动，最容易让人误判成「软件有 bug」。

## 二、标题内嵌 `<span>` 时禁止依赖自动 slug

slug 清洗规则为 `[^\p{L}\p{M}\p{N}\p{Pc}\s-]` 删除类，而 `span`、`style`、`color`、色值 `2471a3` 里的字母数字**全部幸存**，于是

```
## <span style="color:#2471a3;">**[section]**</span> <span ...>Decision Problems（决策问题）</span>
```

的自动锚点是一长串不可读字符，链接根本没法写。正确写法：

```
## <a id="sec-decision"></a> <span ...>…</span>     链接写 #sec-decision
```

## 三、回填进 learn-translate 的两条强制规则

写入 `ai-skills/learn-translate/references/format.md` 第 4.8 节，第 4.9 节质检清单同步加一条：

1. **同文件内的指路必须做成链接**，不能只留「见 §3.2」「下两页」「见上配图」这类人工指路 → 改成 `[见 §3.2](#32-矩阵乘法)`、`[下两页](#sec-examples)`、`[见上配图](#fig-classes)`；目标没有标题、做不成链接时，删掉指路并直接复述原意。
2. **标题带 `<span>` 样式时，必须显式 `<a id>`**，理由见上一节。

md5：`format.md` = `9308815459ad381a3ef8844f1adc88ec`（Windows `~/ai-skills`、Linux `~/.dsh/skills` 与 `~/ai-skills` 三处一致）；`runtime-and-appendix.md` = `98dfd36a404d866aa3ae756945cd3f73`。另把打开 md 的命令改成 `ELECTRON_OZONE_PLATFORM_HINT=wayland marktext --ozone-platform=wayland <file>`——0.24.0 + Electron 45 在 Wayland 下缺这两个变量直接 `Missing X server or $DISPLAY`。

**刻意没回填的两条**：中文标题绕路方案（新版不需要，留着误导）、ibus 打不出中文 #6190（只在 flatpak 复现，deb 是否同样存在未验证）——未验证的结论不当规格，只留在报告风险节。

## 四、Lec19 讲义的落地与校验

7 个标题 + 1 张自绘图共 8 个锚点：`lec19`、`sec-decision`、`sec-decidability`、`sec-r-exp-p`、`fig-classes`、`sec-np`、`sec-reductions`、`sec-examples`；4 处正文指路改为链接。三端与 origin 同为 `HEAD d810f49` / `blob 5ef0b40b`，276 行；`check-dollar` 0 异常，KaTeX 447 条 0 失败。

## 五、汇报口径教训（重要）

该讲义 1,306,518 字符中 **1,273,728（97.5%）是内嵌 base64 图片**，非图正文仅 32,790。删掉 1,426 个汉字 ≈ 4.3 KB，只占文件 0.3%——按字节汇报必然「看不出变化」，被用户当场质疑「文件总字数我没看到变化」。

**结论：含内嵌大图的文档，改动量一律报 CJK 字数，不报字节数。** 本轮注字数 7,167 → 5,741（−20%），CJK 全文 11,683。

## 六、未决

用户反馈「到处都是问题」但未指认具体行，父会话只给了三种猜测（标题内 `<a id>` 是否可视、链接下划线是否突兀、按新档位删掉的 CLRS / 6.042J / CSAPP 跨课程连接是否删过头）。GUI 渲染无法在本机验证（MarkText 在 Linux），**上述跳转能力仍缺一手点验证据**；若 Ctrl+单击无反应，先排除「未按 Ctrl」「链接文字里的 `#` 被当成标题语法」，再怀疑锚点。
