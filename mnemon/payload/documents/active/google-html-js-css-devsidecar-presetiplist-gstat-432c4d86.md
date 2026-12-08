---
id: "432c4d86-34ad-422b-9f56-2c0ec8a4e11f"
title: "Google 页面「HTML 到、JS/CSS 全挂」白屏：DevSidecar 未运行 + preSetIpList 漏 gstatic 的分层定位与修法（2026-11-13）"
description: "2026-11-13 实测：Edge 标签页「网络错误」实为 system proxy 指向未运行的 DevSidecar（31180/31181）；启动后 Google 注册页仍白屏，根因是 config.json 的 preSetIpList 正则覆盖 apis/usercontent 却不匹配 gstatic.com。含证据链、备份+加条+重启的修法、netstat 残留连接陷阱与 3 步复用检查清单。"
status: "active"
created_at: "2026-11-13T11:09:41.269Z"
updated_at: "2026-11-13T11:09:41.269Z"
content_hash: "1c376c36927d1f3ff33528c9437d6769c5108463d15c4214374f4c4982e1ac4d"
source_paths:
  - ".dev-sidecar/config.json"
session_ids:
  - "27df1f22-8e3e-4911-95f9-602ae0363e9c"
memory_body_ids:
  []
---

# Google 页面白屏（HTML 到、JS/CSS 全挂）——DevSidecar 两层故障定位与修复（2026-11-13）

**性质**：故障根因调查（含实测证据）+ 已落地的配置修复。与 [c3741f50](documents/active/dev-sidecar-2026-11-12-google-sni-vs-cloudflare--c3741f50.md)（Google 可 SNI 绕过 vs Cloudflare 整段 IP 封锁、MTU 1400）互补：那篇判定「封锁在哪一层」，本篇判定「本机代理链自己断在哪一段」。

## 症状（两层，容易误判成同一件事）

1. Edge 所有标签页报「网络错误」，`curl` 探测 `google.com` / `accounts.google.com` 全为 `000`。第一反应容易归因到 DNS 污染或 IP 封锁 —— 实际是**本机代理进程没起**。
2. 启动 DevSidecar 后 GitHub 恢复 `200`，但 Google 页面仍是典型的**半死状态**：标题栏和 URL 正确，页面主体纯蓝空白。这种「HTML 到达、JS/CSS 全部失败」是判断关键——说明连接与 TLS 通了，只是资源域名解析/路由错了。

## 根因

### 第一层：system proxy 指向一个没人监听的端口

注册表 `HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings`：

- `ProxyEnable = 1`
- `ProxyServer = http=http://127.0.0.1:31180;https=http://127.0.0.1:31181`

而 `31180/31181` 当时 **NOT listening**，也没有 proxy 类进程。所以读 WinINET 的浏览器一律 `000`/ECONNREFUSED；不读 system proxy 的 CLI（curl/python）会走另一条路径，二者表现不一致——见 [bdfb4947](documents/active/windows-headless-2026-10-01-cli-dns-puppeteer-ed-bdfb4947.md)。

修法：启动 `D:\devsidecar\dev-sidecar\dev-sidecar.exe`（`launch_app` 用 explorer-shell 派发；`observedNewWindows` 只是观察不是匹配，必须再用端口/连接验证）。

### 第二层：`preSetIpList` 正则覆盖 google/apis/usercontent，唯独漏 gstatic.com

`~/.dev-sidecar/config.json` 里只有一条 Google 域的 IP 预置：

```
server.preSetIpList[
  "^.*(with)?google(apis|usercontent)?.com.*$"
] -> 142.251.189.206 (desc: 自动地区官方), 8.137.102.117 = False
```

这条正则匹配 `google.com` / `googleapis.com` / `googleusercontent.com`，**不匹配 `gstatic.com`**。而 Google 账号/登录页的 CSS、JS、字体全挂在 `www.gstatic.com` / `fonts.gstatic.com` 上——HTML 能下、静态资源全断，正是「标题对、主体白」的成因。

实测证据（经 31180）：`github.com` → `200`，`https://www.gstatic.com/generate_204` → `000`（约 12 ms 即失败），`accounts.google.com` → `000`。同一条隧道下只差域名，排除线路问题。

修法：

1. 先备份 `~/.dev-sidecar/config.json`（本次留了 `config.json.bak-20261113-pre-gstatic` 一类带日期后缀的副本，目录里已有多个 `bak-*` 快照，保持这个习惯）。
2. 新增一条 key（不要动原有那条正则）：

```
server.preSetIpList["^.*gstatic\\.com.*$"] = {"142.251.189.206": true, "142.250.185.99": true}
```

3. 完全退出 DevSidecar 后重启（旧实例会继续用旧配置），再刷新页面。修复后同一页面 UIA 能读到 `RootWebArea` = 「创建您的 Google 账号」、`headingText`、表单 `Edit`/`ComboBox` 节点，说明 JS 渲染链完整恢复。

## 陷阱与判据

- **netstat 残留会骗人**：端口表里出现 `127.0.0.1:<随机> -> 127.0.0.1:31181 TIME_WAIT` 或 `SYN_SENT`，只能证明「曾有/正尝试连接」，不能证明代理可用。判据是 `31180/31181` 处于 `LISTENING` **且 PID 是本次启动的新实例**（本次几次重启 PID 从 21148 → 18740，说明确实换了进程）。多个 `dev-sidecar.exe` 子进程同时存在是 Electron 常态。
- **不相关证据要敢丢**：`nslookup accounts.google.com` 走 `192.168.0.1`（bogon 反查失败）返回 `192.179.26.84`，看着可疑但不是根因——经代理的请求不走这条 DNS。
- **OCR/截图定位 vs 端口验证**：窗口坐标、OCR 文本适合确认「页面停在哪个界面」，但网络层结论必须落在 `curl -x` 计时 + netstat + 配置 diff 上。
- **配置改动后必须重启进程**，DevSidecar 不热加载 `preSetIpList`。
- 注册表卸载项 `b54923aa-fda9-5ff9-bb60-46d74e93ec70` 与开始菜单 `dev-sidecar.lnk` 都指向 `D:\devsidecar\dev-sidecar\`，可用它们反查安装位置。

## 复用检查清单（Google 页面白屏时按序执行，约 3 步）

1. `netstat -ano | findstr 31180` → 有没有 LISTENING？没有就先起 `dev-sidecar.exe` 并确认 PID 变化。
2. `curl -x 127.0.0.1:31180` 分别打 `github.com`（基线）、`www.gstatic.com/generate_204`、`accounts.google.com`。基线 200 而 gstatic 000 ⇒ 直奔 `preSetIpList`。
3. `grep gstatic ~/.dev-sidecar/config.json`，缺条就备份 → 加条 → 重启 → 刷新。

## 源文件

- `.dev-sidecar/config.json`（及同目录 `config.json.bak-*`、`dev-sidecar.ca.crt`）
- `D:\devsidecar\dev-sidecar\dev-sidecar.exe`
