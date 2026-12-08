---
id: "3fa200e0-2302-40c5-b969-f352144ec4d5"
title: "Linux 额度面板修复（2026-11-16）：8790 改 SSH 隧道到 Windows、cordis.patch.yml 被 basename 排除导致四个 bundle 跳过"
description: "2026-11-16 修 Linux 侧 goat 额度面板：三层叠加原因（后端陈旧缺 /cache /connectivity、sync_dsh.py 按 basename 排掉 plugins/*/cordis.patch.yml 使 bundle 未加载、profiles/*/package.json 设计性排除）、SSH 隧道替代本地后端、路径化排除规则的实施与端到端验证，以及遗留的 dsh-pilot 注入失败。承接 88ab031b（现象）与 878bd757（去 PowerShell 化）。"
status: "active"
created_at: "2026-11-16T09:38:27.140Z"
updated_at: "2026-11-16T09:38:27.140Z"
content_hash: "a99118ddeb90a11f57e4dca6e52e488b9efdd59927f80dfcc8f3b7bdab52b1cb"
source_paths:
  - "goat-gateway/quota-http.mjs"
  - "goat-gateway/goat-usage.mjs"
  - ".dsh/storages/tools/sync_dsh.py"
  - ".dsh/plugins/dsh-plugin-goat-panel/lib/client.js"
session_ids:
  - "3899ed5c-b7ae-4552-a93a-9972dfcf30f1"
memory_body_ids:
  []
---

# Linux 额度面板修复（2026-11-16）

**性质**：排障 + 修复记录。前置文档：
- `88ab031b-aed1-42ff-a85b-0263c6ca5d22` —— 同一现象的更早期版本（Linux 面板缺 `/cache`、`/connectivity`），当时只做 client.js null-safe 兼容，未修根本。
- `878bd757-1e82-4db3-be40-956d74971f80` —— Linux goat-gateway 去 PowerShell 化同步。

## 用户侧约束

修的是用户**手起的 3080 实例**（`node ~/.local/bin/dsh web --port 3080`，cwd `/home/tianque`），不是 systemd 的 3081。用户明确要求「修复的端口必须是 3080」。3080 与 3081 两个实例都要从新路径加载插件。

## 三层叠加原因（前一层掩盖后一层）

**第一层：Linux 后端实现落后。** Linux 的 `/home/tianque/goat-gateway/quota-http.mjs`（5958 B，2026-10-26）只有 `/quota /balance /health`；Windows 那份（49569 B，11-14）走 `execFile('powershell', ['goat-usage.ps1'])` 且带 `/cache`、`/connectivity`。实测端点对照：

```
              Linux(旧)   Windows
/quota          200         200
/cache          404         200
/connectivity   404         200
/health         200         200
/balance        200         000
```

面板 `client.js` 会拉 `/quota`、`/cache`、`/connectivity`，后两者 404。**回滚面板版本救不了**：旧版 32368 同样依赖这两个端点——Linux 面板一直是残的，只是空区域没人注意。

**第二层：bundle 根本没加载。** 重启日志出现四条
`dsh: skipping profile bundle "@local/dsh-plugin-...": failed to read overlay .../node_modules/<pkg>/cordis.patch.yml ENOENT`。
根因在 `~/.dsh/storages/tools/sync_dsh.py`：`EXCLUDE_FILES` 用 **basename 匹配**，其中 `'cordis.patch.yml'` 本意排除机器级根层，却把 `plugins/*/cordis.patch.yml`（源码一部分）一并排掉 → 源码同步过去、overlay 没过去、bundle 全被跳过。同文件注释里早写过「写成 `'package.json'` 会连 `plugins/**/package.json` 一起排掉」，同类错误换文件名复发。

**第三层：`profiles/*/package.json` 是设计性排除**（机器本地，不同步）。

## 修了什么

| 动作 | 结果 |
|---|---|
| 8790 改为 SSH 隧道到 Windows | 新建 `goat-quota-tunnel.service`（systemd user），`active`；tunnel 后 `/quota /cache /connectivity /health` 全 200 |
| 停用 Linux 本地旧后端 | `goat-quota-http.service` disable（移除 `default.target.wants` 符号链接），`quota-http.mjs` 不再监听；两类服务名易混：`goat-gateway.service` 是 Command Code 多 key 代理，`goat-quota-http.service` 才是额度端点 |
| 四个 `cordis.patch.yml` 手动 scp 到 Linux | `skipping profile bundle` 四条全消失（临时手段，见下方长期修法） |
| 面板换回 40029（与 Windows 同版） | 两端同一份 `client.js` |
| 重启 3080 与 3081 | 均从新路径加载；3080 后台常驻 |
| 清理 `~/goat-gateway/dsh-plugin-{goat-panel,local-search,thinking-language}` 旧真身 | 删前打包 `~/goat-gateway/_retired-plugins-20261116-172405.tar.gz`（90687 B） |

端点验证（走隧道）：`/quota` 返回 `rows[].kind='goat'` 带 `fiveHourUsed/Cap/Reset`、`weekly*`、`month*`；`/health` 200。

## 长期修法：`sync_dsh.py` 排除规则按路径而非文件名

把 `cordis.patch.yml` 从 `EXCLUDE_FILES`（basename）移入 `_MACHINE_LOCAL_RE`（相对路径正则）：

```python
_MACHINE_LOCAL_RE = re.compile(
    r'^(cordis\.patch\.yml|profiles/[^/]+/(package\.json|pnpm-workspace\.yaml|pnpm-lock\.yaml|cordis\.patch\.yml))$')
```

规则单测（应排除根层与 `profiles/*` 的机器级文件，放行 `plugins/**`）：

```
排除 cordis.patch.yml
排除 profiles/web/cordis.patch.yml
排除 profiles/desktop/package.json
同步 plugins/dsh-plugin-goat-panel/cordis.patch.yml   ← 故障点，已放行
同步 plugins/dsh-plugin-local-search/cordis.patch.yml
同步 plugins/deja/package.json
```

改的是 **Linux 那份**（`TOOL_FILES` 规定「本地为源、覆盖远端」，该文件权威版本在 Linux）；再 scp 回 Windows，两侧 AST 语法检查均通过，`~/.dsh` 提交 `48e2aae6`。备份：`sync_dsh.py.bak-20261116-1731*-pre-pathbased-exclude`（`.bak` 后缀本身被同步器排除，不跨机）。

`--dry-run` 全量：`上传 111 / 下载 0 / 冲突 12 / 相同 3758 用时 27.1s`。`相同 3758` 中出现四份 `plugins/*/cordis.patch.yml` 即修复生效；12 个冲突全是 `global/*.md`（`MEMORY.md`、`academic-level-and-teaching-style.md`、`元规则-02-自动记忆规则.md` 等），属 reasonix memory 目录 `EXTRA_PAIRS` 的既有分歧，与插件无关。

**收益判断**：这类故障的全部成本在「得想起来手工 scp 一次」。路径化排除一次收掉 `cordis.patch.yml` 及未来所有同类文件。

## 遗留：dsh-pilot 在 Linux 加载失败（不属于面板）

`dsh-pilot@0.7.3` 的 `apply` 直接用 `ctx.config` 却没在 `inject` 里声明，dsh 0.2.1-rc.4 的 cordis 4.x 由宽容改为报错：

```
pilot (dsh-pilot): Error: cannot get property "config" without inject
    at new apply (.../dsh-pilot/lib/index.js:1026:31)
```

它是 Linux 上日志里唯一一条 `dsh: warning: 1 entry did not activate`，也是「驾驶舱」在 Linux 侧空白的直接原因。Windows 桌面端无感，因为 desktop profile 里没有它（浏览器/桌面控制由 `dsh-computer-use-win` 承担）。三条路线：等上游更新 / 本地补 `inject` 声明 / 换 `dsh-agentic-browser` 一类，或直接 `dsh plugin remove dsh-pilot` 止住报错。

## 关键路径

- `goat-gateway/quota-http.mjs`（Linux 旧后端，已停用；Windows 为权威实现）
- `goat-gateway/goat-usage.mjs` / `goat-usage.ps1`
- `.dsh/storages/tools/sync_dsh.py`（`EXCLUDE_FILES`、`_MACHINE_LOCAL_RE`）
- `.dsh/plugins/dsh-plugin-goat-panel/lib/client.js`（40029 B）
- `.dsh/profiles/web/node_modules/<pkg>/cordis.patch.yml`
- systemd user units：`goat-quota-tunnel.service`（新）、`goat-quota-http.service`（已 disable）、`dsh-web`(3081)
- 日志：`~/.dsh/logs/dsh-web-3080.log`（末尾一行给出带 token 的新 URL，勿外传）
