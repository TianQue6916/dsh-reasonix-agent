---
id: "a573c325-a8f6-431e-9519-21853e4c709f"
title: "learn-translate v6.9（2026-12-08）：术语闸门「自身判据是错的」——先修工具再改文件的完整证据链"
description: "learn-translate 技能 v6.9 的 rationale：check-terms.py 裸用判据无法区分合规与真违规（两行最小复现）、四种合规形态、七个修点、汉字边界方案的反例、批量补括号脚本的四类自反缺陷与「先 check-bold 再 check-terms」验收顺序、铁律 3.2 的成本裁量权归属，以及五文件双机 md5 一致的验收证据。"
status: "active"
created_at: "2026-12-08T10:32:11.867Z"
updated_at: "2026-12-08T10:32:11.867Z"
content_hash: "789c89e7873ecf46a4786b744ce143ed0c33a9dcd6c03530722726abd0a1c715"
source_paths:
  - "ai-skills/learn-translate/SKILL.md"
  - "ai-skills/learn-translate/references/verification-discipline.md"
  - "ai-skills/learn-translate/references/changelog.md"
  - "ai-skills/learn-translate/references/tools/check-terms.py"
  - "ai-skills/learn-translate/references/tools/apply-bare-fix.py"
session_ids:
  - "f3ca2245-ee13-4afe-b92b-d9929ebaa05c"
memory_body_ids:
  []
---

# learn-translate v6.9（2026-12-08）：闸门自身的判据是错的

前序文档：`39bde41b-51fe-43f0-96c2-059a4aabd413`（v6.4，2026-11-30，新增可执行闸门 `check-terms.py` 及其判定口径）、`0f985af1-a9be-4b02-9a54-629432ec641e`（v6，判据/做法分层重构）。
本文只记 v6.9 新增的部分。

## 1. 结论先行

**闸门报错时，第一个要怀疑的不是文件，是闸门自己。** 本轮 18.100B 三份教材（`L13.md` / `part012` / `part013`，合计 5051 行）在「修到九闸门全 0」的目标下，暴露出 `check-terms.py` 的裸用判据**在原理上无法通过**：任何按铁律 3 正确写成的文本都会被判违规。顺序必须固定为 **两行最小复现 → 修工具 → 再批量改文件**，反了就是拿错误尺子量一整晚。

## 2. 判据为什么错（两行最小复现）

原判据：命中中文术语后，看右侧 3 个字符内有没有 `（`。

```
输入 `本条称 metric space（度量空间）为例。`  →  [裸用] 度量空间  判定 FAIL
输入 `本条称度量空间为例。`                    →  [裸用] 度量空间  判定 FAIL
```

合规写法里 `度` 右侧紧跟的是 `）`，真裸用也被判成裸用 ⇒ 两种语义截然不同的输入给出相同结论，判据**零区分度**。修法是两行代码级别的（形态一改为两侧配对判定、补句首中文（English）形态），但发现它需要先把「文件有问题」这个假设放下。

## 3. 裸用闸门的四种合规形态

铁律 3 要求「每句第一个字必须是中文」（铁律 2）与「术语英文加中文夹注」（铁律 3）合解后，合法写法不止一种。判据必须同时认这四种，否则按铁律写反而过不了闸门：

1. 句中：`metric space（度量空间）`
2. 句首：`度量空间（metric space）`
3. 命中落在已含英文的全角括号内：`$\varnothing$（the empty set，空集）`
4. 短词是已带括号长术语的前缀：`压缩映射` 出现在 `压缩映射原理（…）` 内（须最长匹配 + 占用区间）

## 4. 七个修点（每处都有具体触发实例）

| 修什么 | 触发实例 |
|---|---|
| 形态一改为两侧配对判定 | `metric space（度量空间）` |
| 补句首 `中文（English）` 合规形态 | `度量空间（metric space）` |
| 命中落在已含英文的全角括号内 | `$\varnothing$（the empty set，空集）` |
| 短词是已带括号长术语的前缀 | `压缩映射` 在 `压缩映射原理（…）` 内 |
| 形态一剥尾部 `**` | `**homeomorphism**（同胚）` |
| 标题 / meta 豁免与反序同源 | `L13.md` L3/L9/L13/L17 |
| 最长匹配优先，处理复合词子串误配 | `开子集/开集`、`非空集/空集` |

## 5. 反例：汉字边界是错的解法

第二版试图用 `(?<![\u4e00-\u9fff])术语(?![\u4e00-\u9fff])` 界定裸用。结果 `本条称度量空间为例` 的左邻「称」、右邻「为」本来就是汉字，真裸用被漏判成 **0**，闸门从「永远不过」翻成「永远过」。

正解不是边界，是**占用区间**：长词匹配覆盖过的字符位置，短词在该区间内静默。教训适用范围超出本技能 —— 中文没有词边界，任何「加边界」的修补都是在给正则加一个假前提。

## 6. 批量补括号脚本自身的四类缺陷

`apply-bare-fix.py` 按规则机械插入括号，会引入它自己的错误，且四类之中有连带效应：

1. 缺空格
2. **重复括号**（最危险：`**完备化**（completion）` 被当成裸用，产出 `** completion（完备化）**（completion）`，closing `**` 前变成 `）`、后变成 `（` ⇒ `check-bold` 判失效，而 `check-terms` 里是 0）
3. 丢掉长词前缀（`压缩映射原理` / `分段线性函数` / `无处稠密集` 前缀被吃）
4. 括号嵌套

**因此验收顺序固定为：先 `check-bold` 再 `check-terms`。** 反过来会看到「术语 0 违规」的假绿灯。

## 7. 铁律 3.2：修到什么粒度由用户决定

长篇教材上「每次出现都带括号」的数量级很大：`part012` 924 处、`part013` 710 处、`L13.md` 146 处，单词 `度量空间` 一份文件出现 144 次。成本由用户承担，所以**修到全补 / 只首现 / 不改并标注**必须由用户选，不能由 agent 自行裁量。本轮用户选「修到 0」。

## 8. 产物与验收证据

- 三文件九闸门全 0（check-terms 反序/裸用、括号配对、check-bold、KaTeX 失败/总数、check-dollar、控制字符/CRLF、32.6 残留）。
- commit `ec00d0a` 已 push；D 盘 / Windows Desktop / Linux / origin 四端 md5 逐位相同（`e93a6084a2ca` / `814612090cc7` / `d9c05ffaf93e`）。
- `apply-bare-fix.py` 从 home 根目录改写成通用版进库（词表走 `--terms`，默认在同目录找 `check-terms.py`），并在 `SKILL.md` 第 9 节路由表登记 —— 否则下次没人知道有这个工具。
- 回归验证：对已修的 `L13.md` 跑 `--dry` 报 0 处；对未修备份报 140 处（说明工具仍有效，不是空转）。

## 9. 工具坑（同一轮踩到）

用 heredoc 写替换脚本时 `\U` 被当 Unicode 转义：`TOOLS = r'C:\Users\...'` 在双写包裹后变成 `'...\UXXXXXXXX escape'` SyntaxError。在 Windows 上涉及反斜杠路径的脚本，用写文件工具落盘，不要用 heredoc 内嵌。

## 10. 未决项

`SKILL.md` 新增的铁律 3.2 未同步到 `references/ironrules-format.md`。该技能的维护规则要求「改判据必须同步 `ironrules-*.md` 原文，否则主文件说 A、它指向的原文说 ¬A」—— 这是一处已知的潜在矛盾，下一轮优先处理。

## 源文件

- `ai-skills/learn-translate/SKILL.md`（419→420 行）
- `ai-skills/learn-translate/references/verification-discipline.md`（438 行，§10.1）
- `ai-skills/learn-translate/references/changelog.md`（236 行，v6.9 条目）
- `ai-skills/learn-translate/references/tools/check-terms.py`（七处修）
- `ai-skills/learn-translate/references/tools/apply-bare-fix.py`（新入库）
