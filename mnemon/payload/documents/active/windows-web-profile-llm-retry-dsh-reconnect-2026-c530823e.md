---
id: "c530823e-9ef6-439b-94a9-76faa88e51c5"
title: "Windows web profile 的 llm/retry 风暴定位与 dsh-reconnect 接管安装（2026-11-08）"
description: "2026-11-08：session-b05c9ed0 打满 commandcode-goat normal 重试上限（40 次 SERVER/TRANSPORT）的定位证据，以及把 dsh-reconnect 3.0.1 装进 ~/.dsh/profiles/web 的步骤、验收判据与未验证项。"
status: "active"
created_at: "2026-11-07T17:51:46.773Z"
updated_at: "2026-11-07T17:51:46.773Z"
content_hash: "5ad4f42c182df5b5da35b0d4ecf13b5b16f731a0f9d3fa868d5ad7e39ccf8ef2"
source_paths:
  - ".dsh/profiles/web/package.json"
  - ".dsh/profiles/web/cordis.patch.yml"
  - ".dsh/sessions/--C-Users-27063--/session-f35e030b-1948-4c36-accb-c629b05c9ed0/session.v4.jsonl.zstd"
session_ids:
  - "d750dd04-21ba-448f-ba43-16746e1963ad"
memory_body_ids:
  []
---

# llm/retry 风暴定位与 dsh-reconnect 接管（2026-11-08，Windows / profile web）

## 现象

用户报「一个会话卡住、一直在重试」。目标 session：`session-f35e030b-1948-4c36-accb-c629b05c9ed0`（标题「调用廉价模型降低AIGC指纹」），
`C:\Users\27063\.dsh\sessions\--C-Users-27063--\session-f35e030b-.../session.v4.jsonl.zstd`，
约 2.45 MB / 2800+ seq，最后 `turn/end` 在 01:40:32。**不是 Linux 会话**，是本机 Windows `cwd: C:\Users\27063`。

## 定位证据

1. 统计 session 内事件：`llm/retry` 共 **40** 次，`SERVER` 18 + `TRANSPORT` 22。
2. 单条样本：`turn:18 step:9 provider:commandcode-goat mode:normal retry:8 maxRetries:8 delayMs:30000`，
   failure `code: "TRANSPORT"`, message `upstream stream ended before a completion event`。
   ⇒ 打到 `maxRetries: 8` 上限后整轮失败，属 `dsh-llm-retry` normal 策略的设计行为，不是 bug。
3. 退避序列 `862 → 2147 → 3607 → 8854 → … → 30000` ms（指数退避，30s 封顶）。
4. 相关配置 `~/.dsh/profiles/web/cordis.patch.yml` 的 `commandcode-goat`：`api: openai-completions`、
   `baseURL: http://127.0.0.1:8788/v1`、`compat.thinkingFormat: deepseek`、`retryPolicy.maxRetries: 8`；
   同文件另有 `commandcode-goat-anthropic`（`api: anthropic-messages`, defaultMaxTokens 65536）可作备用上游路径。
   该会话请求参数 `maxTokens: 131072` + `reasoningEffort: high`。
5. 8788 网关进程存活、有 ESTABLISHED 连接，故问题不在工具层/本机网关进程，而在网关转发上游那一段。
6. 社区侧要点（用于选型）：`billion-context` #4007 结论是长会话在 ~60s 被上游 FIN，**触发条件是消息条数 / turn 深度而非 payload 大小**
   （本会话 2777 条、turn 19，且装着 billion-context 0.1.212）；官方 handbook troubleshooting 指出 DSH 断开后上游流生命周期归网关所有（孤儿流）。
7. 该 session 卡在哪：最后一步是核实参考文献且**已完成**（Berenson 1995 SIGMOD 1-10；Kung & Robinson TODS 6(2):213-226；
   Cahill/Röhm/Fekete TODS 34(4):20:1-20:42；Helland ACM Queue 10(4):30-46；Gray et al. 1976 IFIP 365-394），
   随后 `reasoning` 写「现在写完整论文」即进入重试风暴，**正文未产出**。

## 修复：装 dsh-reconnect 3.0.1（补「normal 用尽后无接管」的缺口）

插件行为（README）：监听 `agent/request-error` waterfall，在 provider normal 策略耗尽后用自己的策略重发同一 request；
`EMPTY_RESPONSE / RATE_LIMIT / SERVER / STREAM_CLOSED / TIMEOUT / TRANSPORT` 无限重试；`QUOTA` 默认不重试；
工具/参数/认证/context-overflow/aborted 不重试；退避 1s→2s→4s… 封顶 60s，尊重 provider `Retry-After`。

落库步骤（全部在 `C:\Users\27063\.dsh\profiles\web`）：

1. 先备份 `package.json`（`package.json.bak-20261108-0145*`）。
2. `pnpm add dsh-reconnect@3.0.1` → `+ dsh-reconnect 3.0.1`，2.5s，Packages +7 -11。
3. 在 `dsh.profile.bundles` 数组追加 `"dsh-reconnect"`，共 15 个 bundle。
4. 插入 row（自带 bundle patch 会 insert，`cordis.patch.yml` 里显式落地）：
   `- id: reconnect / name: dsh-reconnect / config: { maxDelayMs: 60000, retryQuota: false, retryUnknown: true, unknownMaxRetries: 3 }`
5. 验收：`dsh --profile web --dump-config` 第 2094-2101 行可见该 row；`node -e "import('dsh-reconnect')"` → IMPORT OK
   （导出含 CONFIG_SLOT_KEY / Config / PACKAGE_NAME / ROW_ID）。

## 关键结论 / 陷阱

- **bundle 不参与 HMR**：`patchReload: live` 只管 profile 的 patch 文件，不管 bundles 的模块加载；装完必须重启 DSH 进程才生效。
  会话内无法自杀式重启（重启会杀掉当前对话），所以这一步只能交给用户。
- 别把 `maxTokens` / provider 硬编码进 patch 改法里当通用方案；优先「分段写」（先摘要+关键词+引言，确认后再正文）以降单次输出长度。
- 若重启后仍频繁断，锁定为会话深度问题（见上 #4007），最有效的做法是**开新会话**而不是在 2800 条轨迹上续命。

## 未验证项

- 重启后 reconnect 是否真的挂在 `agent/request-error` 上：需看新 `llm/retry` 事件是否带 reconnect 策略键。
- 目标 session 的论文正文仍未写出（文献已核实，可从「文献已核实，开始写正文」继续）。
