---
id: "73752eae-b356-45f9-a43e-5a3fac5dd72e"
title: "commandcode 降速归因与 openai-responses 迁移（2026-11-11）：链接健康/生成慢的证据链、compat gate 静默丢字段、cordis.patch.yml 二进制替换"
description: "2026-11-11 会话：诊断 commandcode-goat 上 deepseek-v4.1-flash 的降速（chars/s 153.6→64.3）并排除网络侧原因（探针 165/165、p50 862ms），判定「版本是否 1017」的证据与结论，最终把 desktop profile 的 provider api 从 openai-completions 改为 openai-responses；含 compat gate 静默丢弃字段、改 YAML 必须二进制 replace（write_text 会统一混行换行符）、备份与回滚。"
status: "active"
created_at: "2026-11-10T18:58:02.321Z"
updated_at: "2026-11-10T18:58:02.321Z"
content_hash: "b95737eccd8e3974232685c80f2b2816c90fe9e933223d524ca49201c97b76a5"
source_paths:
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/profiles/desktop/cordis.patch.yml.bak-20261111-pre-responses"
  - ".dsh/logs/conn-probe.jsonl"
session_ids:
  - "cafecc98-ecab-4c12-a260-280ade13a8f3"
memory_body_ids:
  []
---

# commandcode 降速归因与 openai-responses 迁移（2026-11-11）

## 结论摘要

- **慢在生成阶段，不在链路**：本机探针 165 次 `/v1/models` 全成功（p50 往返 862ms、p90 1694ms），TTFT 从 10-03 的 12,048ms 降到 11-07 的 3,561ms，而 chars/s 从 153.6 掉到 64.3。⇒ VPS 中转、`dsh-best-ip`、换 DNS/代理都碰不到瓶颈，**不建议做**。
- **版本问题无法从 API 坐实**：`/v1/models` 的 `created` 是列表生成时间（每次请求都变），不是发布日期。AA 的 `Released`：标准 = 2026-09-10，Fast = 2026-09-28，Ultrafast = 2026-11-06；两家报道 Ultrafast 的站都明确写了 `1017`，标准档没标。⇒ **Ultrafast 确定 1017；标准/Fast 大概率不是**（但 10-17 后行为特征与 1017 官方描述「任务运行时间与输出长度明显缩短」吻合，属含混）。
- 本机 55 个 model 里**没有** `deepseek-v4.1-flash-ultrafast`（AA 目录有，GOAT 订不到）。
- 已落地：desktop profile 的 provider `api` 改为 `openai-responses`，**效果待重启后实测**（社区 A/B：仅换协议端点 140→200 tok/s）。

## 行为数据（配对 session 日志 step/start → assistant/message）

64,811 个 step，按 10-17 切分：

| 时段 | n | 输出字符 p50 | 时长 p50 | chars/s p50 |
|---|---|---|---|---|
| A 09-21~10-16 | 45,499 | 1687 | 10,704 ms | **153.6** |
| B 10-17~11-11 | 19,312 | 754 | 11,912 ms | **64.3** |

两次断崖，不是一次：09-26/27 峰 178–181 → 09-28 降到 99.8（Fast 档上线同日）→ 10-16 谷底 33.2 → 10-17 后回到 64–92。

上下文长度与速度的关系（用于说明「压上下文」是唯一免费收益）：pt<60k → 81 tok/s；60–120k → 69；120–200k → 65；>200k → 45–57。当前 pt p50 约 28 万。

## 选项排序（成本/确定性）

1. `api: openai-responses`（零成本，可能 +40%，只需重启）
2. 压上下文（免费，28 万 → 10 万约 +19%）
3. 切 `-fast` 档（确定有效，但 cache read ×6.7、总成本 ×3.3）
4. 换 provider（火山方舟官方 1017 经济版，唯一根治）
5. VPS 中转 / dsh-best-ip（前提不成立）

## 落地改动（本次唯一实际修改）

`~/.dsh/profiles/desktop/cordis.patch.yml:839`，一行：

```diff
-        api: openai-completions
+        api: openai-responses
```

依据与验证：

- gateway `/v1/models` 声明 `supported_endpoints: ["/chat/completions", "/responses"]`；实测 `POST /v1/responses` 返回结构化 reasoning（`output[].type == "reasoning"`），花费 31 input + 1 output token（约 $0.000005，已向用户报账）。
- dsh 侧支持：`@deepseek-ai/dsh-llm-pi-ai/lib/index.js:451` 有 `"openai-responses": RESPONSES_COMPAT_GATE`，`:12` import `openAIResponsesApi`。
- **compat gate 是静默丢弃**：`RESPONSES_COMPAT_GATE` 不 offer `thinkingFormat` / `maxTokensField`，而 `compatProfile` 是非 strict 的 `z.object`（无 `.strict()`），所以原 `compat:` 段整段留着也不会报错，字段被丢掉。⇒ 不需要为 responses 删 compat。
- provider 的 `api` 字段不属于 live reload 范围（与 preset `.mjs` 同理），**必须退出桌面 app 重开**，光开新会话不够。

## 关键坑：这个 YAML 不能用 `pathlib.write_text()`

第一次改动用 `write_text()`，在 Windows 上把文件的混合换行符（449 个 CRLF + 1347 个裸 LF）统一成 1803 行全 CRLF，git 层面呈现 2701 行假 diff。

正确做法：从备份读**二进制**，只做 `bytes.replace(b"openai-completions", b"openai-responses")`，不碰文本层换行处理。修好后：bytes 91514 → 91512（差 2），CRLF/裸 LF 分布与备份逐字节一致，`diff` 仅 1 行。

另一条：`python -c "import yaml; yaml.safe_load(...)"` 在这个文件上会报 `ConstructorError ... tag:yaml.org,2002:js`（第 425 行 `disabled: !!js process.platform === 'win32'`）。**这是文件本来就有的**——备份同样报错，不是改坏的信号；校验 YAML 要换方式（比如此文件只做行级 diff 校验）。

## 备份与回滚

- 备份：`~/.dsh/profiles/desktop/cordis.patch.yml.bak-20261111-pre-responses`（91514 bytes，1796 行）
- 回滚：`cp` 备份覆盖回 `cordis.patch.yml`，重启桌面 app。

## 待验证（下一步判据）

重启后看三件事：① 能否正常对话（responses 的 reasoning 是结构化字段，不再是 `reasoning_content`，解析失败会卡住/报错）；② 面板速度行是否从 68 tok/s 跳到 100+；③ `loop-guard.jsonl` 新记录的 `durMs` 前后对比。若无效则回滚。

## 关联

- `9086b121-ac1b-45a2-93c2-82277b02271b` — 另一例 desktop `cordis.patch.yml` 手改记录（session-title bundle、patch 覆盖与回滚）。
- `c81e9fe7-b108-4f68-a8b2-326a2b26935c` — patch entry 的 (id, name) 匹配语义，改 patch 前的必读背景。
