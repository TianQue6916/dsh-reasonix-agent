---
id: "91572952-1b06-45b5-aa4b-84f2f0e05a7a"
title: "learn-translate v6.13–v6.15：gate.py 九闸门固化与「判据自我满足」的识别"
description: "gate.py 九闸门固化与固定报告机算的设计决定、「判据自我满足」（自推导词表把有裸用的词整条排除导致裸用=0 同义反复）的根因与修法、三种判据退化形态、四个自伤教训与双机验收证据。"
status: "active"
created_at: "2026-12-08T14:27:21.609Z"
updated_at: "2026-12-08T14:27:21.609Z"
content_hash: "6d29d35867f9e6c8dedceae28f37bd8981dc5548bf177c659f25ef5f8e9aa2a5"
source_paths:
  - "ai-skills/learn-translate/references/tools/gate.py"
  - "ai-skills/learn-translate/references/verification-discipline.md"
  - "ai-skills/learn-translate/references/changelog.md"
  - "ai-skills/learn-translate/SKILL.md"
session_ids:
  - "f7fa54cc-2b01-4b40-ad27-0bba26b3ccd2"
memory_body_ids:
  []
---

# learn-translate v6.13–v6.15（2026-12-08）：`gate.py` 九闸门固化 + 固定报告机算，与「判据自我满足」

前序文档：`a573c325-a8f6-431e-9519-21853e4c709f`（v6.9，check-terms 裸用判据本身是错的）；`39bde41b-51fe-43f0-96c2-059a4aabd413`（v6.4，新增可执行闸门 check-terms.py）。本文记 v6.9 之后 v6.13→v6.15 的增量，尤其是 v6.9 未覆盖的一类新缺陷。

## 1. 交付物

`references/tools/gate.py`（345 行）—— 一条命令跑完九条闸门，**执行顺序固定在代码里**，这是它存在的唯一理由：

```bash
python gate.py --terms 词表.tsv 文件…              # 有词表
python gate.py --derive-terms /tmp/t.tsv 文件…     # 没有就自推导
python gate.py --report --derive-terms /tmp/t.tsv 目标.md   # 追加 §33.3 固定报告
```

顺序：`check-bold` → `check-terms`（反序、裸用、括号配对）→ `check-dollar` → `check-katex` → 控制字符 → CRLF → 32.6 残留 → md5 / 行数 / 字节 / CJK 指纹。输出「文件 × 闸门」矩阵，失败附行号明细。

## 2. 三个设计决定

| 决定 | 理由 |
|---|---|
| 不给词表时裸用格写「**未检**」，不写 0 | 未检 ≠ 通过；矩阵不能把「没跑」显示成「干净」 |
| 退出码统一 0/1 | 子脚本原本 `check-bold.py` 返回 **2**、`check-terms.py` 返回 **1**，串联跑会把两种失败混成一种 |
| KaTeX 缺模块写「未检（缺 katex 模块）」 | 上一版报「解析输出失败」，把环境缺失误报成文档缺陷；正常 / 失败 / 未检三态必须分开 |

## 3. 核心教训：判据自我满足（v6.14）

给 `--derive-terms` 写反向用例时发现：样本里 `开集` 明明有一处裸用，工具却报 **PASS**。

根因是「迭代剔除」——某个中文只要有一处不夹注，整词就不进词表，于是**有裸用的词全被排除**，自推导模式下 `裸用 = 0` 成为**同义反复**。手动给含 `开集` 的词表，同一文件立刻报 `[裸用] L3: 开集`。

修法分两档：严格段进 PASS/FAIL，观察段只列出供人工裁决。但观察段本身噪音很大：三文件 **171 条 / 451–2704 处**，绝大多数是 `定义`（裸用 272 次）、`函数`、`定理` 这类正文用语 ⇒ 矩阵不显示观察段，只在推导时打印按词计数。

## 4. 三种判据退化形态（写入 `verification-discipline.md`）

| 形态 | 现象 | 怎么识破 |
|---|---|---|
| 判据方向反了 | 按规范写成的文件必然报违规 | 两行最小复现 |
| 判据只看局部 | 只看右侧 3 字符，而合规正体右邻是 `）` | 同上 |
| **判据自我满足** | 工具自己决定查哪些词，把有违规的词排除掉 | **给一个已知有违规的样本，看它报不报** |

第三种最阴险，因为输出看起来完全正常。配套规则：**一个闸门如果从来没红过，就不能算它能抓这个缺陷**；**反向用例必须取自真实抓到过的形态，不许自己构造**（自己构造的两个 bold 用例本身合规——closing `**` 后是标点、prev/next 都是普通汉字；换成实测的 `**homeomorphism（同胚）**是指`、`**diameter（直径）**趋于零` 才匹配）。

## 5. v6.15：§33.3 第②条改为「前 7 项机算」

`--report` 直接生成派发报告模板：1) md5 2) 行数 3) 字节 4) 页覆盖（解析页标记 + 连续性）5) 九闸门逐条 PASS/FAIL/未检 6) 图逐张（行号 + base64 内嵌/外链 + alt）7) 注字数分布（CJK + 五档 + 跨度）。**第 8 项「存疑项」是唯一由 worker 手写的一项。**

末尾附「以下 N 行原样粘贴进交接消息」，**连子行一起带**（闸门 9 行、图每张一行都是证据），避免 worker 手抄数字。修过一个 bug：原实现只取 `^[1-8]\) ` 开头行，把 5)/6) 的子行全丢了。

实测：`L13.md` 无页标记（题解类按 format.md 4.5.3 第 4 条不加页级 marker）、10 张 base64 图、13 条注 8673 CJK 区间 437–933 跨度 2.14×；`part013` 50 个页标记、PDF 601–650 连续 True、7 张图。三文件九闸门全 0，KaTeX `0/789`、`0/2484`、`0/2773`。

## 6. 本轮四个自伤（均已记进技能）

1. **heredoc 吃反斜杠**（第 4 次复发）：`print(f"\n[词表]…")` 的 `\n` 被折成真换行 ⇒ 跨行 f-string / SyntaxError；`\)` 被吞导致正则失配、命中数 0。改法：需要写脚本时用 write 工具落盘，不用 bash heredoc；匹配失败先 `repr()` 看文件真实内容。
2. `python -c` 里的反引号被 bash 先执行。
3. 用「两个函数名之间的切片」做替换，把夹在中间的 `scan()` 一起删了，靠对端完好副本取回；教训：切片替换前先 `grep -n '^def '` 确认中间没有别的函数。
4. `val == 0` 把 KaTeX 的 `"0/789"` 字符串判成 FAIL —— 计数类闸门要按 `失败数 == 0` 判定，不能拿整个渲染字符串比 0。

最终改为**按行号定位替换 + 先 repr 观察**，才停止返工。

## 7. 验收与双机

七个文件双机 md5 全 ✅：`SKILL.md`(422 行)、`references/verification-discipline.md`(590)、`references/changelog.md`(276)、`references/tools/gate.py`(345)、`check-terms.py`(503)、`apply-bare-fix.py`、`check-bold.py`。三文件（本机 + 对端 Linux）矩阵逐字一致。版本序列 v6.13 → v6.14 → v6.15。

## 8. 可复用判据

1. 计数/校验类闸门必须有第三种状态「未检」，不能把「没跑」折叠成「0」。
2. 一个闸门如果从来没红过，就不能算它能抓这个缺陷；反向用例必须来自真实抓到的形态。
3. 自推导/自适应判据要先假设「它会把自己该抓的东西排除掉」，用一个已知有违规的样本验证它仍报红。
