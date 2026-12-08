---
id: "85860d03-1a5c-4431-a405-cacca002b44c"
title: "dsh-pilot 在 rc.2 下加载失败（cordis inject 契约差异）与最小本地 patch + 双实例 rc.2 CPU 基线（2026-11-23）"
description: "rc.4 写法插件在 rc.2 cordis 下 `ctx.config` 读取即抛（cannot get property \"config\" without inject）的根因、单点 try/catch patch 方案与升级覆盖风险；附 3080/3081 双实例 rc.2 重启后的 job/list 与 Firefox CPU 基线数据（49.5% vs rc.4 64.8%）。"
status: "active"
created_at: "2026-11-22T17:40:16.526Z"
updated_at: "2026-11-22T17:40:16.526Z"
content_hash: "4d94fe59c15932fd472cb2e1943bbbc99b9d9f72b488ccf0e225334fe38b6d3f"
source_paths:
  - ".dsh/profiles/web/node_modules/dsh-pilot/lib/index.js"
  - ".dsh/logs/ds-harness-remote/host.log"
session_ids:
  - "da8c0c91-194b-4226-8b5d-c94fdf7d5b7f"
memory_body_ids:
  []
---

# dsh-pilot 在 rc.2 下加载失败与最小 patch（2026-11-23，Linux client 降级后）

前置：Windows host 与 Linux client 已对齐到 `0.2.1-rc.2`（降级决策与 job/list 风暴详见文档 `d234aa63-a0ab-4987-acbf-1ebdf1c23580`）。降级的已知代价是 `dsh-pilot` 整个插件不加载。

## 1. 症状与判定

```
dsh: warning: 1 entry did not activate
pilot (dsh-pilot): Error: cannot get property "config" without inject
    at new apply (file:///home/tianque/.dsh/profiles/web/node_modules/dsh-pilot/lib/index.js:1026:31)
```

- 不是功能降级，是**构造阶段抛异常 → cordis 整条 entry 跳过**，Web GUI 里 ✈️ cockpit 按钮消失，浏览器自动化能力整体缺失。
- 与渲染卡顿无关，两条账分开算。

## 2. 根因：cordis 的 inject 契约变了

pilot 0.7.3 声明：

```js
var inject = ["webServer", "tools"];   // 没有 config
```

而 `lib/index.js:1026` 直接读 `ctx.config`：

```js
const rowConfig = typeof ctx?.config === "object" && ctx.config !== null ? ctx.config : {};
```

- rc.4 的 cordis 允许直接读 `ctx.config`（读不到就是 undefined）——所以上游按 rc.4 写没问题。
- rc.2 的 cordis 用 proxy 拦住所有未声明 inject 的属性读取，**一读就抛**；`typeof ctx?.config` 本身就会触发 getter，所以判断语句在“判断”之前就已经崩了。

排查手法（不必拉 GitHub 找旧 tag，本机就够）：
1. `grep -n 'ctx.config' lib/index.js` → 全文件**只出现一处**，说明可以单点修；
2. `grep -n 'var inject' lib/index.js` → inject 里没有 `config`，证实是声明缺失而非运行时缺值；
3. 顺带确认 `engines` 只要求 `node >= 22`，`dsh.bundle.patch` 与客户端平台声明无版本硬约束 → 版本回退不会在安装期被拦。

## 3. 最小 patch（本次采用）

```js
function apply(ctx) {
  let rowConfig = {};
  try {
    if (typeof ctx?.config === "object" && ctx.config !== null) rowConfig = ctx.config;
  } catch {
    // rc.2 cordis: config not injected on this generation
  }
  const pool = new PilotPool({ headed: ..., windowWidth: ..., windowHeight: ... });
```

- rc.2 走 catch，`rowConfig` 保持 `{}`，插件用默认配置继续跑；
- rc.4 仍能正常读到 config，行为不变；
- 比“装一个兼容 rc.2 的旧 tag”更干净：旧版本可能缺 rc.4 之后的功能，而双端都要能跑。

操作与验收：
- 备份 `lib/index.js.bak-pre-rc2patch`（原版，随时回退）；
- `node --check lib/index.js` → syntax OK；
- 重启对应 `dsh web` 实例（本次用 `/tmp/restart-3081b.sh`，setsid 脱离交互 shell：sleep 15 → kill → 起 rc.2 → 14 秒后把新 URL 写进 `~/.dsh/web-url.txt`，pilot 日志落到 `~/.dsh/logs/pilot-check.log`）；
- 唯一判据：`pilot-check.log` 里**不再出现 `cannot get property "config" without inject`**。若换成别的报错，则是第二处不兼容点，需继续追；若同样报错，则 patch 未生效（多半是没重启或改错实例）。

**风险：`dsh plugin add` / 升级 pilot 会覆盖 `lib/index.js`，try/catch 消失** → 届时重打，或等上游修。

## 4. 双实例重启后的 rc.2 基线（同一晚实测）

两个端口都是独立实例，各连一次 host、各推一份流：

| | 之前（rc.4 client） | 现在（rc.2 两端） |
|---|---|---|
| 开流风暴 | 266 次/分钟 | 2–8 次/分钟 |
| `job/list` 失败 | 数分钟内 134 次 | 25 次，集中在重连的 10 秒内 |
| Firefox 主进程 | 23.6% | 33.1% |
| Firefox content | 32.5% | 16.4% |
| 合计 | 64.8% | 49.5% |

结论：rc.2 前端**不比 rc.4 重**，总账少约 15 个百分点；主进程涨、content 降是 rc.2 把更多工作留在主进程（compositor），属架构差异而非回归。

两个取证陷阱（复用价值高）：
1. **日志轮转会让计数对比失效**：`host.log` 在 01:09 轮转，新文件只有 25 次，旧文件里才是 134 次——直接比数字会得出错误结论，必须先看 `host.log` 的起止时间与 `host.log.1`。
2. **旧 token 页面会伪装成“性能没改善”**：服务端重启换了 token，浏览器标签仍持旧 URL 靠 HttpOnly cookie 存活，后台反复重连，CPU 反而升高；应核对页面 URL 里的 token 与服务端 `~/.dsh/web-url*.txt` 是否一致，再采基线。

## 5. 版本对齐的三条证据法（可复用）

不靠“应该”，而用可核对的物证：
1. `stat <pkg>/package.json` 的 mtime 回到备份原始时间（`cp -a` 保留属性）；
2. 进程启动时间晚于替换时刻 → 必然加载替换后的代码；
3. 前端 bundle 带内容哈希（如 `dist/assets/index-CN7NIWNw.js`），与另一端的 asar 内文件同名同哈希 → 两边跑同一份前端。

## 6. 仍然未处理的

- `:3080` 实例加载的是 patch 之前的代码，需再重启一次才生效；
- 两个实例并存 = 双份订阅 + 双份内存（各 400–600MB），长期应只留一个。
