---
id: "9bb1ed1d-8ebd-4e2e-b2f8-f2bb3bc26708"
title: "Windows GitHub 加速落地：ghprobe hosts + dev-sidecar bypass + ghfast 反代三层（2026-11-13 实测）"
description: "2026-11-13 在本机（手机 RNDIS 出口）把 GitHub 浏览从 8.4s/~100KB/s 优化到 0.48s TTFB/381 KB/s 的落地配方：三层分工（hosts 直连 / ghfast 反代 / dev-sidecar 代理）、dev-sidecar 不读系统 hosts 必须改 excludeIpList 的坑、ghprobe 每分钟 health 计划任务、Windows 提权到 runas 的正确姿势、Firefox 关 HTTP/3 的三个 user.js prefs，以及 githubassets 硬限速等无解边界。"
status: "active"
created_at: "2026-11-12T18:22:15.313Z"
updated_at: "2026-11-12T18:22:15.313Z"
content_hash: "569d9e449a34d5301035e08aec32cfe8e66cbba61d3d86a7933f63baa57fe838"
source_paths:
  - "AppData/Local/ghprobe/config.yaml"
  - ".dev-sidecar/logs/server.log"
session_ids:
  - "73c5c703-121f-49e2-acd7-f126e27e6714"
memory_body_ids:
  []
---

# Windows GitHub 加速落地（2026-11-13 实测）

## 1. 结果先看

| 场景 | 之前 | 2026-11-13 02:15 之后 |
|---|---|---|
| GitHub 网页（Edge） | 8.4 s / ~100 KB/s（走代理）；直连 12~15 s 超时 | **0.481 s TTFB / 381 KB/s**（hosts 直连） |
| GitHub 文件下载 | 0 KB/s | **2.1 MB/s**（ghfast.top 反代） |
| Google | 通 | 通（302，MITM 仍工作） |
| YouTube | 通 | 通（200） |
| 国内站 | 正常 | 不干预，本来满速 |

四类验证脚本的输出形态（复现时照这四项跑，缺一项就不能说"好了"）：
`①直连 github code/TTFB/吞吐 ②走代理 google code ③走代理 youtube code ④ghfast 下载吞吐`。

## 2. 三层分工（互不干扰）

```
GitHub 网页     → hosts(20.200.245.247 / 20.87.245.0) + bypass 代理直连
GitHub 文件下载 → ghfast.top 反代
Google/YouTube  → dev-sidecar MITM (sni→google.cn)
其余所有站点    → 系统 DNS + 直连，完全不干预
```

**覆盖范围就这么大，不是"全站自动优选"**：hosts 只覆盖 13 个域名（github.com / codeload / githubassets / objects / gist / avatars / cdn.jsdelivr.net），dev-sidecar 是 87 条固定套路规则。"全站优选"成本是 O(域名数 × 候选 IP 数)、且绝大多数站点 CDN 本就就近分配，目标本身不成立——正确做法是分层，哪类问题用哪类工具。

## 3. 关键坑 1：dev-sidecar 根本不读系统 hosts

它用自己的 `preSetIpList` 做 DNS，所以**只写 hosts 没用**。必须同时把域名塞进 `proxy.excludeIpList`，让它 bypass，浏览器才会吃 hosts。做完后 `ProxyOverride` 里会出现 23 条 GitHub 相关条目（`github.com`、`*.github.com`、`*.githubusercontent.com`、`github.githubassets.com`、`raw.githubusercontent.com`、`codeload.github.com`、`objects.githubusercontent.com` 等），`ProxyEnable=1` 保持不变。

第二个细节：`preSetIpList` 是 **merge 语义** —— `true` 只能往里加，**`false` 才能禁用**已有 IP。用"只写 4 个好 IP"的方式删不掉死 IP，这是早期反复失败的根因。

修改前备份 `config.json`（`config.json.bak-*`）。

## 4. 关键坑 2：同域名两条 hosts 会先撞死 IP

```
20.27.177.113    code=000   ← 1 小时前 ghprobe 选的 best，已死
140.82.116.3     code=000   ← 已死
20.200.245.247   code=200  TTFB=0.53 s
20.87.245.0      code=200  TTFB=0.94 s
```

hosts 里 `github.com` 写了两条时，浏览器按顺序试，先撞死的、白等一轮超时——表现为"刚修好又快、有时候还是卡"。

根治：装 ghprobe 计划任务，`每 1 分钟 health --apply`，`runlevel=highest`、无窗口，任务名 `ghprobe`。验证方式：对比 hosts 的 mtime 是否被自己改掉（实测 02:13:51 → 02:15:39，`LastTaskResult=0`，`NextRunTime` 递进）。

ghprobe 用户配置在 `AppData/Local/ghprobe/config.yaml`（候选池 / 超时 / 调度间隔，优先级高于包内默认）。安装时 `--skip-probe` 可只装计划任务不动 hosts。

## 5. Windows 从 Low/Medium IL 提权到 runas 的正确姿势

三个连环 bug（记住，以后都会踩）：

| # | 错误 | 正确做法 |
|---|---|---|
| 1 | `explorer.exe 文件.vbs` | **.vbs 关联为空**，explorer 打开它根本不执行 → 用 COM 指定 `wscript.exe` |
| 2 | VBS 里写裸 `python.exe` | 管理员上下文 PATH 不含用户级 Python → 写**完整路径** |
| 3 | 临时文件写到 `/tmp` | 目标脚本读 `C:\Users\<user>\` → 路径必须对齐 |

可用的提权写法：

```powershell
$s = New-Object -ComObject Shell.Application
$s.ShellExecute("C:\Windows\System32\wscript.exe", "`"脚本.vbs`"", "", "open", 1)
```

原理：让 **explorer（Medium IL）** 去起 wscript，再由 VBS 内的 `ShellExecute "runas"` 弹 UAC。Low IL 里直接 `-Verb RunAs` 会被内核拒绝。
hosts 写入前后固定动作：备份到 `hosts.bak-ghprobe-<yyyyMMdd-HHmmss>`、写完 `ipconfig /flushdns`（rc=0）。

## 6. 关键坑 3：Firefox 卡而 Edge 快 = HTTP/3 (QUIC)

社区经验高度一致：QUIC 跑 UDP 443，国内运营商对 UDP 的 QoS 远差于 TCP；本机链路 5~20% 丢包、MTU 1400，QUIC 在单个 UDP 流内做可靠性，一次丢包堵整条连接。浏览器本该 fallback 到 HTTP/2，但 **Firefox 回退比 Chromium 慢**——这就是"Edge 快 Firefox 卡"的原因（典型报告：开 HTTP3 时 20 KB/s、关了 10 MB/s）。

写进 **user.js**（优先级高于 prefs.js、每次启动强制读、不会被覆盖），改前备份 `user.js.bak-*`，且保留原有用条目（如 `toolkit.legacyUserProfileCustomizations.stylesheets`）：

```javascript
user_pref("network.http.http3.enable", false);  // 关 QUIC，强制 TCP
user_pref("network.trr.mode", 0);                // 不让 DoH 抢跑（DoH 会让 Firefox 忽略 hosts）
user_pref("network.dns.disableIPv6", true);      // 本机只有 link-local，Happy Eyeballs 白等
```

`user.js` 只在启动时读，改完必须**完全退出**（`Ctrl+Shift+Q` 关所有窗口）再开。另确认 Firefox 默认 `network.proxy.type = 5`（系统代理），Windows 的 ProxyOverride 例外名单确实作用于 Firefox，所以 bypass 层没问题。

## 7. 无解边界（别浪费时间）

- `github.githubassets.com`（页面 JS/CSS 全在这）真实 IP 是 **`185.199.108-111.215`，不是 `.133`**；实测 52~93 KB/s。
- ghfast 反代 assets → **403**（不支持）；jsDelivr → 404。
- 结论：一个页面几百 KB 资源在这种速度下首次打开必然 5~10 秒，换任何工具都救不了，只能靠浏览器缓存（Firefox 可 `about:networking#dns` 清 DNS 缓存，但救不了带宽）。
- GitHub520 未采用（其服务器 2026-12-31 到期）；`ittuann/github-ip-hosts` 作为备选数据源（jsDelivr 镜像实测可达，raw.githubusercontent 直连 000）。

## 8. 未完成 / 待办

- **Linux `/etc/hosts` 未写**：现有 16 行里 6 条是旧 github 条目（`140.82.112.3 github.com` 等），ghprobe 生成的 15 行块已传到 Linux 待追加。需要 sudo：先 `cp /etc/hosts /etc/hosts.bak-$(date +%Y%m%d)`，再追加/替换，然后 `resolvectl flush-caches` 或重启网络。
- Linux 上没跑 dev-sidecar，是纯直连，写 hosts 的收益比 Windows 更大；ghprobe 未安装在 Linux。
- 已记 star ledger 两条：`zmw-zmw/ghprobe`（三关探测 TCP→TLS→TTFB + 兜底链 + health 增量）、`ittuann/github-ip-hosts`。`star-audit` 显示本地 92 个仓库已 star 54，direct 类 0 个待补，有待 token 时批量补。

## 9. 相关文档

- `d1559c84-2ab4-4600-9db9-e164ebe79bba`（2026-11-11 定案：USB RNDIS 出口 + 8~17% 国际段丢包 + Mathis 上界 + dev-sidecar MITM 负收益）——本文是该结论之后的落地与部分反转（hosts 直连 + 反代把可用吞吐拉起来了），两篇一起看。
- `bdfb4947-957c-407d-ac32-791b4f76295f`（Windows 网络与 headless 实测：CLI 与浏览器代理路径不对称、DNS 污染指纹）。
