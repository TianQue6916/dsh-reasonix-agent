---
id: "cea9faba-0247-49c7-aa5b-44297bb1bb5c"
title: "learn-translate v6.10（2026-12-08）：写文件的「通道」本身会吞字符——bash 内联/heredoc/docstring 三种失败模式与四查验收"
description: "learn-translate 技能 v6.10 的 rationale：用 bash 内联或 heredoc 生成 .py 时通道吃掉反引号与反斜杠的三种现场（反引号被命令替换执行后写空、\\U 报 truncated escape、docstring 三引号提前闭合），以及把「校验」从三查扩为四查（md5 变 / 能读 / 计数归零 / grep 找得到目标内容）的判据与双机同步证据。"
status: "active"
created_at: "2026-12-08T10:59:36.932Z"
updated_at: "2026-12-08T10:59:36.932Z"
content_hash: "f34d66600ade6c9672c66f88b3730730662860d44f15463da881117f18e3de25"
source_paths:
  - "ai-skills/learn-translate/references/verification-discipline.md"
  - "ai-skills/learn-translate/references/changelog.md"
  - "ai-skills/learn-translate/SKILL.md"
session_ids:
  - "65139d6f-3f9f-4589-a24f-8f8180a3cd0a"
memory_body_ids:
  []
---

# learn-translate v6.10：通道吞字符与四查验收

上一版（v6.9）修的是「判据本身是错的」（`check-terms.py` 的裸用判据无法区分合规与真违规），详见文档 `a573c325-a8f6-431e-9519-21853e4c709f`。本节只记 v6.10 新增的另一类失效：**不是判据错，而是写入通道本身会吃掉字符**。

## 1. 症状统一：脚本打印成功，文件内容残缺

半小时内同一类错误发生三次，三次都是「脚本正常退出、打印『已更新』，但落盘内容是坏的」。所以不能靠脚本自己的输出判断成败。

## 2. 三种失败模式（都在 Windows + bash(pwsh 侧走 git-bash) 形态下复现）

### ① `python -c "..."` 内联含有反引号的字面量
bash 先把反引号区间当作**命令替换执行一遍**：屏幕上出现满屏 `command not found`（`check-terms.py: command not found`、`--derive-terms: command not found`、TSV 每一行都被当成命令……），同时写进文件的文本里所有反引号区间变成**空**。

实际损失：一份 plan 记录里的表格有三个单元格（工具名、worker id、文件名）全部为空，而脚本仍然打印「plan 已更新 666 行」。行数没变 ≠ 内容没丢。

### ② heredoc 写 `.py` 时的反斜杠
`\U` 触发 `SyntaxError: (unicode error) 'unicodeescape' codec can't decode bytes ... truncated \UXXXXXXXX escape`；`\f` 被解释成换页符，`\frac` 变成 `rac`。

### ③ 写「这条教训」的脚本自己中招（最有说服力的现场）
- docstring 里放 `\U` → 同上转义错误
- docstring 里写了一对三引号字面量 → 字符串**提前闭合**，后面紧跟的中文序号 `①` 被当成代码：`SyntaxError: invalid character '①' (U+2460)`
- 修法：docstring 用 `r"""`；讲述三引号时不要真的写出三个连续引号

## 3. 判据（写进 `references/verification-discipline.md` §10.1「替换工具的选择」）

给文件写含反引号 / 反斜杠 / 三引号的文本字面量时，**必须用 `write` 工具写一个 `.py` 再执行**，不能用 `bash -c` 内联或 heredoc 传正文。

## 4. 验收从「三查」扩为「四查」

原三查：md5 变了 / 能读 / 目标计数归零。前三查在这次全部通过，而文件内容是空的——所以补第四条：

1. md5 变了
2. 能读（字符数 / 行数合理）
3. 目标计数归零（如裸用为 0）
4. **目标内容能用 `grep` 找到**（如 `grep "写脚本本身"`、`grep "v6.10"`、`grep "docstring 同样中招"` 各返回 1）

第 4 条是对「内容为空但结构完好」的唯一有效探测。

## 5. 落盘与同步证据

- 文件：`ai-skills/learn-translate/references/verification-discipline.md`（md5 `aebc1dfd4c0e`，17,947 字符 / 446 行）、`references/changelog.md`（md5 `3e39b6629490`，30,039 字符 / 244 行，新增 v6.10 条目）
- 双机：`scp` 到对端后两侧 md5 一致，并在**对端**再 grep 一次（各返回 1），证明内容真的过去了，不是只有 md5 对得上
- 同轮另一处修补：`references/ironrules-format.md` 补齐铁律 3.2 原文（此前只存在于 `SKILL.md`，两处对不上），双机 md5 一致

## 6. 与执行记录的关系

v6.10 只记「怎么把字安全写进文件」，不含 18.100B 三份产物的内容判定；那部分属于当轮的笔记工程，不在此文档范围。
