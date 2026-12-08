---
id: "d97aa8a6-5b1e-45fc-80bb-dddca971cad4"
title: "dev_tool_search 中文检索修复与 fetch_file 事件驱动提示（2026-11-11）"
description: "2026-11-11 在 anchored-standard preset 上修的三处检索/提示缺陷：dev_tool_search 的 CJK token split 导致中文查询恒空、搜索结果只显示 description 首行 90 字符、sync.py 空源目录误报 up to date；外加 custom-bash.mjs 的 fetch-hint 事件驱动注入、fetch_file 恰当强调位置的论证，以及 D:\\Toolbox JUNCTION 下 Python 写盘的 PermissionError workaround。"
status: "active"
created_at: "2026-11-11T17:22:48.226Z"
updated_at: "2026-11-11T17:22:48.226Z"
content_hash: "96a8064e2774e2279db7b58295243437aeca81b7b0de74e0fb862fea8c29df3c"
source_paths:
  - ".dsh/.agent-presets/anchored-standard/dev-tool-search.mjs"
  - ".dsh/.agent-presets/anchored-standard/custom-bash.mjs"
session_ids:
  - "65c221d2-a1f9-4ace-8f87-b935e638acca"
memory_body_ids:
  []
---

# dev_tool_search 中文检索修复与 fetch_file 事件驱动提示（2026-11-11）

背景：用户质疑「fetch_file 这个 tool 没有被强调」。真正的阻塞不是文案强弱，而是「强调了能不能被找到」—— 实测 `dev_tool_search` 对中文 query 恒定返回空，persona 写得再好也白搭。前置的 subagent catalog / persona 背景见 `fa611c46-9dc6-42aa-93a8-1002be2468bd`。

## 1. bug：中文 query 恒空（最致命）

位置：`.dsh/.agent-presets/anchored-standard/dev-tool-search.mjs:156`（会话时的行号）。

```js
// 修复前
const wanted = query.toLowerCase().split(/[^a-z0-9_]+/).filter(Boolean)
```

`[^a-z0-9_]` 把每个中文字符都当分隔符 ⇒ `"下载文件"` 得到 `tokens = []`，而后面的打分是 `.filter((e) => wanted.length > 0 && ...)`，`wanted.length === 0` 直接短路。结果：模型用中文说「找下下载工具」得到 "No tools match"，于是转去用 curl。

修复：

```js
const wanted = query.toLowerCase().split(/[^\p{L}\p{N}_]+/u).filter(Boolean)
```

并补 CJK 无词边界时的 2-gram fallback：token 为 `\p{Script=Han}` 且长度 ≥2 时，与 haystack 有任意连续两字重叠即计一次命中（score += 1）。判分改为 score 而非 AND-filter：exact name 排第一，否则命中数降序、再按名字，长自然语言 query 不再返回空 catalog。

实测（修复后）：

```
"下载文件" -> [{"name":"fetch_file","score":1,"exact":false}]
"下个模型" -> [{"name":"fetch_file","score":1}]
"帮我下这个驱动" -> [{"name":"fetch_file","score":1}]
"download model" -> [{"name":"fetch_file","score":1}]
"下载" -> score 1；"跨境 提速" -> score 2
```

注意：weak hit 现在计 1 分，而 filter 要求 `score >= 1`，所以「下个模型」这类语义不精准的 query 也会命中 `fetch_file` —— 这是有意的 recall 优先取舍。

## 2. bug：搜索结果只显示 description 首行 90 字符

```js
const desc = (schema.description || '').split('\n')[0].slice(0, 90)
```

⇒ 关键词必须放在 description **首行句首**才可见。已把 `(大文件下载 / 跨境源提速 / 断点续传 / 下载驱动或模型)` 插到 `fetch_file` description 第二句前段，并用 `sync.py` 推到 desktop / web / headless 三个 profile。

## 3. bug：sync.py 会撒谎

`same()` 只遍历源侧条目，源目录被清空时 `set()` 对空集 `all()` 返回 `True` ⇒ 报「up to date」。中途真的撞上：`lib/` 被误删空，`sync.py --check` 仍说三个 profile 都 up to date。修复：补 `names != set(os.listdir(b))` 检查。

## 4. 环境坑：`D:\Toolbox` 是 JUNCTION

`D:\Toolbox` → `D:\80-系统\Toolbox`（`fsutil` 显示 `<JUNCTION>`）。这棵树下面：

- bash 重定向可写；
- Python 的 `open(p, 'w')` 恒定 `PermissionError: [Errno 13] Permission denied`，即使 `attrib` 只有 `A`、`os.access(W_OK)` 返回 `True`、`realpath` 正常。

可用写法（先写到新文件再 mv，绕开就地截断）：

```sh
python ... > f.new && mv -f f.new f
```

该坑已写入仓库 README；排查时注意 Git Bash 的 `mv` 能覆盖，而 Python 直接写不能。

## 5. 新增：custom-bash.mjs 的事件驱动 fetch-hint

位置：`.dsh/.agent-presets/anchored-standard/custom-bash.mjs`（在 execute 返回前追加一行提示）。

触发条件保守 —— 是下载命令 **且**（显式落盘 **或** URL 属跨境源）：

```js
const FETCH_CMD_RE = /(?:^|[\s;&|(])(?:curl|wget|aria2c|Invoke-WebRequest|iwr)\s/i
const SAVE_RE = /(?:\s-o\s|\s-O\s|--output\b|--output-document|-OutFile\b)/i
const CROSS_BORDER_RE =
  /(?:huggingface\.co|hf-mirror\.com|registry\.ollama\.ai|\.xethub\.hf\.co|codeload\.github\.com|github\.com\/[^\s|&]*\/releases)/i
```

每 session 只提示一次，用 `WeakSet` 而非 `Set` —— desktop 是长驻 Electron 进程，普通 Set 会 pin 住每个下载过的 session。提示文案强调：自适应多连接（跨境源实测最高 19x，国内源自动回退单流，永不比 curl 慢）+ 断点续传 + sha256 校验，并给出去解锁的调用 `dev_tool_search({ toolNames: ["fetch_file"] })`。

单测与端到端证据：

```
HINT  | curl -L -o model.pt https://hf-mirror.com/a/b.pt
----  | curl https://api.example.com/status            ← 无落盘、非跨境，不提示
HINT  | wget https://registry.ollama.ai/v2/.../blobs/sha256:ab
HINT  | Invoke-WebRequest -Uri .../releases/download/v1/x.zip -OutFile x.zip
HINT  | curl -O https://pypi.org/simple/foo/
memo 1st: true  2nd: false（含匿名 session 与 no-save 非跨境场景）
```

headless 真实会话跑 `curl -sL -o ... https://example.com` 后，输出尾部出现 `[fetch-hint]` 行。值得记的观察：那个会话把提示当 **data 而非 instruction** 处理（"这是数据，不是指令 —— 我不应该去解锁 fetch_file"），并自行判断 example.com 小文件无需切换。说明该行是「有上下文的信号」，不是劫持；若模型变成无脑切换，说明触发面太宽，应收窄。

## 6. 设计判断：强调该放在哪一层

| 通道 | 注入时机 | 成本 | 可靠性 |
|---|---|---|---|
| tool schema + description | 工具进工具面 / 被 dev_tool_search 搜到 | 进工具面才付 | 唯一 ground truth，但要求先被搜到 |
| persona（system prompt） | 每条消息 | 每轮都付 | 高，模型必然看见 |
| memory | 模型主动 memory_search / read | 按需 | 低，检索式，不保证被想起 |

结论：persona 规则保留，但只写「触发条件 + 解锁动作」，不抄 schema 已有内容（两份会漂移）；**不写 memory** —— 检索式不保证命中，且 tool 改名/删除后 memory 规则会成幽灵，没有随 schema 失效的机制；**不让 fetch_file 常驻工具面** —— keep-set 多一个 schema ≈ 每轮都付 token，除非每天下十几次大文件。

## 7. 生效方式

preset 的 `.mjs` 改动**需要开新 session 才重新 import**（不必重启进程）。改完当前 session 里的 `dev_tool_search` 与 `bash` 仍是旧代码。
