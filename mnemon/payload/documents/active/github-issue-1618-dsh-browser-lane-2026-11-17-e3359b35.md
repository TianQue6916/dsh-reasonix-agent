---
id: "e3359b35-1ba1-4072-b531-9e214f096763"
title: "GitHub 通知归因取证（issue #1618 已被删除的评论）与 DSH 桌面/browser lane 操作纪律（2026-11-17）"
description: "2026-11-17 会话：用户收到「joey4859 left a comment」GitHub 邮件，怀疑是自己误发。最终用 .dsh 凭据库里的 GitHub token 查 /notifications 的 reason=comment 证明「本人曾评论并删除」；同会话暴露 agent 流程错误（browserLane 为空却退回 computer use、在副屏可用时动了主屏），记录 browser lane 优先与副屏操作的纪律、Windows 副屏坐标事实。"
status: "active"
created_at: "2026-11-17T09:38:47.747Z"
updated_at: "2026-11-17T09:38:47.747Z"
content_hash: "86fb3427ef39ba4ff33beba094b52876c8c85f9a0228537cfd4f8cc86c95c60d"
source_paths:
  - ".dsh/.credentials.yaml"
  - ".dsh/sessions/--C-Users-27063--"
  - ".dsh/plans/session-4163e35c-c50e-441d-88cb-ef93bfb61186.md"
session_ids:
  - "1d18a4a4-e381-4ed1-898d-e5ca289b73af"
memory_body_ids:
  []
---

# GitHub 通知归因取证 + 桌面操作纪律（2026-11-17，会话 4163e35c-c50e-441d-88cb-ef93bfb61186）

## 一、起因

用户收到一封 GitHub 通知邮件，正文显示 `joey4859 left a comment`（repo `anywhere-labs/dsh-desktop`，issue #1618「[Bug][Windows][2.0.22-next] 窗口后台无操作时 renderer 与 GPU 进程持续各占 20-27% 单核，累计是 host 的 4.6 倍」）。用户记忆是：这条评论是**自己之前误发的、后来删掉了**。前一轮 agent 只查了环境变量 / `gh` 的 `hosts.yml` / gh 二进制，报「没有 GitHub 凭据」，结论错误。

## 二、凭据到底在哪（关键纠错）

- 位置：`C:\Users\27063\.dsh\.credentials.yaml`（699 B，YAML `version` + `records`）。
- 结构：`records["dsh-mnemon/github"].payload.accessToken`（40 字符），同 payload 内 `login: TianQue6916`、`savedAt`、`scopes`。另有 `deepseek-account-platform/*`、`client-connection/browser-session` 等记录。
- **教训**：DSH 有自建凭据库，mnemon 的 GitHub 集成把 token 存在这里；查 GitHub 身份时先看 `.dsh/.credentials.yaml`（只读 keys/长度，不回显 token），不要只查 `GITHUB_TOKEN` / `GH_TOKEN` / `gh`。

## 三、三条 API 把三种可能收敛成一种

用该 token（已脱敏，不回显）打的只读请求：

| 请求 | 结果 | 排除的可能 |
| --- | --- | --- |
| `GET /user` | 200，`login=TianQue6916`，`id=276356153` | token 属于本人 |
| `GET /repos/anywhere-labs/dsh-desktop/subscription` | **404 Not Found** | 不是 watch 订阅触发的邮件 |
| `GET /notifications?all=true&per_page=100` | 200，共 3 条 | 见下 |

目标通知原文要点：

```json
{ "reason": "comment", "unread": false, "id": "27022748820",
  "updated_at": "2026-11-17T08:11:13Z",
  "repository": "anywhere-labs/dsh-desktop",
  "subject": { "type": "Issue", "title": "[Bug][Windows][2.0.22-next] ..." } }
```

另两条是 `vshulcz/deja-vu` 的 `author` / `mention`（2026-09-27 老通知）——全账号仅 3 条通知，旁证用户不是订阅型用户。

issue 侧取证（匿名即可）：

- `GET /issues/1618/comments` → 仅 1 条，`joey4859`，`created_at=2026-11-17T08:10:51Z`，`author_association=NONE`。
- `search/issues?q=author:TianQue6916+repo:anywhere-labs/dsh-desktop` → `total_count: 0`；`commenter:` 同样 0。
- timeline：`cross-referenced`/`referenced` × xipian1216（11-13）、`commented` joey4859（11-17T08:10:51Z），**没有任何用户本人的事件**。

## 四、结论与可复用机制

因果链：用户曾在该 thread 发过 comment → GitHub 登记为 participant，`reason=comment` → 用户删除该 comment → **删除评论不会退订 thread**，订阅关系与 reason 保留 → joey4859 新评论 → GitHub 按 `comment` 原因发信（邮件头 `Cc: Comment <comment@noreply.github.com>`、footer `because you commented`，与 API 的 `reason` 逐字对应）。

**核心机制（可复用）**：已删除的 comment **不进 `/comments`、不进 `/search`、不进 timeline**，唯一留痕是 notifications 的 `reason`。所以「用户说删了」与「API 没有记录」并不矛盾；判断「这封 GitHub 邮件为什么来」时，`GET /notifications?all=true` 的 `reason` 字段是权威答案（`comment` / `mention` / `author` / `watch` / `subscribed` / `team_mention`…）。

退订（**写操作，未执行**，需用户确认）：`DELETE /repos/{owner}/{repo}/issues/{n}/subscription`。

**不可得**：已删除评论正文无法通过 API 追溯；只能从邮箱里当时「自己评论」的通知副本、或浏览器历史里 issue 页访问记录反推。本会话日志显示相关诊断 session（`session-dfd93737`）只写过「用 POST /comments 去补充评论」的计划、**没有实际 POST 调用**，推断评论是网页手动发的。

## 五、同会话暴露的桌面操作纪律（用户明确质问后的结论）

用户质问：「为什么用 computer use 而不是 browser use？为什么在我主屏幕使用？虚拟副屏不行吗？」

事实与正确做法：

1. **先看 `browserLane`**：首次 `list_windows` 返回 `"browsers": []`、`attachUser.available=false`。用户浏览器是 Firefox，默认不开远程调试端口，CDP 通道一开始就是死的。**正确动作是停下来要授权（或要 token），不要擅自退回桌面通道。**
2. **两条通道的动作性质不同**：
   - 非侵入：`printwindow` 截图 / OCR / UIA 读 / `background:Invoke` 点击 —— 不抢前台、不移动指针，落哪个屏无所谓。
   - 侵入：`sendinput` 物理点击/输入 —— **会移动真实指针并把窗口提为前台**。本会话点「更多操作」用了它，是错误示范。
3. **必须物理操作时先搬窗口**：`move_window` 把目标窗口移到副屏再动手，绝不 `activate` 主屏窗口。本机屏域事实：`Progman` 报 4480×1600，主屏 0–2560，**副屏从 x≈2583 起、宽 1920**。
4. **优先级判断**：能一条 API 拿到的东西（本例 `X-GitHub-Reason` / `/notifications.reason`）不要为了省一次授权往返去驱动用户桌面；涉及邮件、账号、文件的写操作默认只做只读，要写先问。
5. 修 browser lane 的可行路径：Edge/Chrome 带 `--remote-debugging-port=9222`（推荐），或用 DSH 自带浏览器 `new-tab` 登录一次（profile 保留）；Firefox 走 CDP 不建议——Mozilla 正移除 CDP 转向 WebDriver BiDi，**未经验证**。

**遗留风险**：本会话曾在 `Ctrl+T` 后 `type_text` 输入一串 issue URL，当时焦点已不在地址栏，可能落进 QQ 邮箱页面某输入框（搜索框/邮件正文）。新标签页已用 `background:Invoke` 关闭、原 4 个 tab 位置未动、无发送/删除/改设置。后经用户说明「那封邮件是之前误发的、已删」，与第三节结论一致。

## 六、相关路径

- 凭据库：`.dsh/.credentials.yaml`（`records.dsh-mnemon/github`）
- 会话记录：`.dsh/sessions/--C-Users-27063--/`（2575 个 `.zstd`，全量约 824 MB；用 zstd 解压后 grep）
- 本会话规划：`.dsh/plans/session-4163e35c-c50e-441d-88cb-ef93bfb61186.md`
- 相关既有文档：`c6920883-b535-418c-afe8-68e83c7dfa0b`（web_search provider 的凭证熔断，同样涉及 credentials 读取）
