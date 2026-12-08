---
id: "80a494ed-ad98-4ade-88bb-522252eb2140"
title: "Command Code Cloud 采用判断 + 2026-10-19~11-18 官方动态主线（changelog 实证）"
description: "2026-11-18 判断「是否需要 Command Code Cloud」的结论与三条硬证据（本机无 remote、云端缺 DSH 工具面、已有更省的本地 job 方案），叠加官方 changelog 近 30 次发布归并的 6 条主线（模型换代、sub-agent 后台化、Desktop 0.1.61、IDE 扩展、公告解绑发版、Cloud 零 changelog），以及本机抓 X 失败的链路边界与三条替代路径。"
status: "active"
created_at: "2026-11-18T12:58:38.207Z"
updated_at: "2026-11-18T12:58:38.207Z"
content_hash: "29bdd1a56c9f41107a3f22614100693845ed1b677c07a4ccff37f0f3ce131662"
source_paths:
  - ".dsh/.learn/run/cc-cloud.html"
  - ".dsh/.learn/run/cc-changelog.html"
  - ".dsh/.learn/run/thyresson-feed.html"
session_ids:
  - "a997fbab-65ad-4390-9be0-b233b3e3798e"
memory_body_ids:
  []
---

# Command Code Cloud 采用判断 + 近一月官方动态（2026-11-18 调查）

**性质**：带实测证据的采用决策 + 官方 changelog 调研记录。结论是「Cloud 当前不适用，留一个可检验的例外条件」，不是待办任务。

## 一、Cloud 是什么、缺什么

- 定位：把 Command Code 的 agent 从本机搬到其云端跑，工作对象被限定为 **GitHub 仓库的一个分支**，产出 draft PR。不是新能力，是换运行位置。
- 入场前提：从 repo 的 clone 里跑、`origin` 指向 GitHub、有 push 权限、只从**已 push** 的内容开始。
- 云端**没有**（docs 明列）：`!` shell、`/resume`、Plan mode、permission modes、preview（云端 dev server 打不开）、Taste learning 关闭。DSH 侧工具面（wincu MCP、goatquota、job_list、plan-anchor、subagent）在云端一个都不存在。
- 计费：beta 期 **$0.10/小时（按秒）** cloud time，另叠加 model usage。

## 二、为什么现在不需要（三条硬证据）

1. **主力工作目录无 remote**：`~/.dsh` 的 `git remote -v` 为空，且是有意为之——内含 416 条 fact、全部 API key、session 日志，推到 GitHub 再让 agent 以 permissions bypassed 跑，代价远大于收益。
2. **跑的不是 DSH**：云端缺的正是主力依赖（见上，shell / resume / plan / 权限模式 / 工具面）。
3. **「关掉笔记本任务继续跑」已有更省做法**：本机 background job + 多 key 轮换 + goat-gateway，只计 model usage；Cloud 在 beta 期额外计 cloud time。本机 PATH 里只有 `cmd.exe`，没装官方 CLI，一直走 dsh 的 `llm-commandcode` provider，接 Cloud 等于整体换宿主。

**唯一例外（可检验条件）**：目标仓库已在 GitHub、有 push 权限、任务能在干净 clone 里独立跑完、且需离开本机数小时。本机满足的只有 `~/dsh-reasonix-agent-reading`（remote `git@github.com:TianQue6916/dsh-reasonix-agent`，blob:none 部分克隆）；`~/fluxscope` 亦有独立 remote 与 4 个未推提交。真要试：`cmd -p --cloud "..."` 做一次 headless 测试（成本 < $1），并**先给默认分支设 ruleset 挡直推**（docs 自己给的最强保护）。

**未检验**：docs 说 Cloud「included on the GOAT plan」，同时又按 $0.10/h 从 credits 扣并叠加 model usage；订阅套餐与 credits 如何结算页面未写。需查 `commandcode.ai/settings/usage` 的 Cloud 行才能定论。

## 三、近一月 changelog 主线（2026-10-19 ~ 11-18，共 30 次发布／全站 482 release）

1. **模型流水线化，默认模型换了两次**：10-20 上 Beam 1.0（免费）与 MiniMax M3.1 Flash（含限时免费变体）；11-05 `v1.88.4` DeepSeek V4.1 Flash 成为默认（Laguna S 2.1 免费模型退役）；11-13 `v1.89.0` Beam 1.0 退役（免费模型生命周期 24 天）；11-17 IDE `0.2.6` 同步切 V4.1 Flash 为默认。Desktop 同期补 Kimi K3.1 Pro（10-26）、GPT-6.1 Terra（10-27）、Nemotron 3.5 Super VL / Muse Spark Open（10-20）、Ornith 1.5 122B（10-21）。
2. **sub-agent 正式后台化**（与本机 DSH 路线最接近）：11-13 `v1.89.0` — `Ctrl+B` 把运行中 sub-agent 转后台且主对话继续、完成时以结果唤醒主 agent、后台面板独立行 + 实时进度 + stop/dismiss、turn limit 默认 100→200 且 `/config` 可调、可为 sub-agent 设默认模型；10-23 `v1.88.0` 后台任务默认跑免费模型省成本（`/config` 可关）。
3. **Desktop `0.1.61`（11-11）重写级更新**：19 条 FEAT——`Shift+Cmd+Space` 迷你聊天窗、菜单栏图标答复 agent、**在聊天里把 Claude Code 当 agent 跑**、队列消息可编辑/重排/撤销、PR review thread 与失败 check 一键丢给 agent、5h/weekly 用量 meter、skill 安装前可读、**agent 可看见并使用聊天旁 terminal tabs**、push 默认分支前先问。
4. **IDE 扩展补齐分发与产物**：10-20 `v1.85.0` VS Code Marketplace + Open VSX + VSCodium；10-20 `v1.86.0` Artifacts（`artifact_publish` / `artifact_manage` 把 HTML 发成可分享链接）；10-21 mods 进 chat panel。
5. **计费与公告解绑发版**：11-11 侧栏用量 meter；11-13 `v1.89.1` 启动即显示新模型/免费 tier 公告，无需发新版（压缩「模型换得快 vs 客户端更新慢」的延迟）。
6. **Cloud 在 30 次发布里 0 条**：只以 docs 页面存在 → Cloud 是 docs-only beta 轨道，无 changelog 承诺，风险面无法从发布记录侧验证。

**判读**：官方把自己定位成 **agent 的宿主**（可跑 Claude Code、agent 能用 terminal tabs），而非 agent 本身；dsh 站同一位置，且 sub-agent / 模型分层领先一个版本节奏。

## 四、本机抓 X（Twitter）的链路边界（实测）

- 代理在跑：`https_proxy=http://127.0.0.1:31181`，PID 18604 有活跃连接。
- 但 `x.com`、`xcancel.com`、nitter 系（nitter.net / nitter.poast.org / nitter.privacydev.net）、`r.jina.ai`、`cdn.syndication.twimg.com` 全部 `Tunnel connection failed: connect ETIMEDOUT`；curl 直连一律 `000`；`fetch_file` 取 x.com 返回 `HTTP 500`；`api.x.com/2/...` 同样不通。显式 `-x 127.0.0.1:31181` 亦无改善。
- **能通的只有 ProxyOverride 显式列出的域**：`*.commandcode.ai` 在其中，故 `/docs`、`/changelog` 可直取（changelog 1.5MB 成功）。
- 替代源：`commandcode.ai/changelog`（推文母版）、`commandcode.ai/rss.xml`、二手镜像（doomers.ai 存档、thyresson.io/feeds、rss.bz 中文简报）。
- 要原文的三条路：**A** 授权浏览器通道读用户已登录的时间线（不受 API 限制）；**B** 换成真能出墙的代理端口后重跑 HTTP 路径；**C** 退一步订 `rss.xml`（一手但只有产品更新）。

## 五、未做／后续可选

- 把 `rss.xml` + changelog 做成一条本地增量抓取命令，使「近一月动态」不再依赖代理是否通。本会话未实施。

## 关联

- GOAT 额度窗口与 `/alpha/billing/credits` 实际返回口径：文档 `63f90728-46ae-44fd-b637-f5d14424ba70`（Cloud 计费结算若要判定，需与该文档的 credits 口径一起看）。
- 本机缓存证据：`.dsh/.learn/run/cc-cloud.html`、`.dsh/.learn/run/cc-changelog.html`（sha256 1602c9d6…）、`.dsh/.learn/run/thyresson-feed.html`。
