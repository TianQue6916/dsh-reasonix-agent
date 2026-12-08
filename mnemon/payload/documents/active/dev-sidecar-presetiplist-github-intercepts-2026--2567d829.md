---
id: "2567d829-0938-4813-812f-97e1f18e854b"
title: "dev-sidecar 加速机制的实测否证：preSetIpList 对 GitHub 主站无效、intercepts 对已直连域名负优化（2026-12-03 夜）"
description: "对 6dfd342d 结论的追加修正：实测证明 preSetIpList 搬 hosts IP 优选无效已回滚；intercepts 把已能直连的 raw.githubusercontent.com 重写到镜像反而慢 2–5 倍；附任务管理器对 RNDIS 虚拟网卡网络百分比虚高的证伪、perfmon 正确读数路径、dev-sidecar lock file 启动失败的处理。"
status: "active"
created_at: "2026-12-03T14:53:23.975Z"
updated_at: "2026-12-03T14:53:23.975Z"
content_hash: "6f0b7e746dd8d9b7531d75f07fe6b43c0a1216278dc405c6b881d694b9d98672"
source_paths:
  - "AppData/Roaming/dev-sidecar"
  - ".dev-sidecar/config.json"
session_ids:
  - "75df2911-c1c9-4971-9651-5135fbc02de5"
memory_body_ids:
  []
---

# dev-sidecar 加速机制的实测否证（2026-12-03 夜）

关联并**修正**：`6dfd342d-bde8-4c2c-bb9d-16d460829f28`（双机 hosts 归还默认、GitHub 优选收敛到 dev-sidecar preSetIpList）。那篇的落地部分（hosts 清回默认、`ghprobe` 每分钟回写、计划任务禁用、两边配置位置差异）仍然成立；本篇否证的是它标题里的「优选收敛到 preSetIpList」这一步。

环境：Windows 天阙九泉（`win-jiuquan`）为客户端，dev-sidecar 实际被测实例跑在 Linux TianQue（`ssh tianque`）上，监听 `0.0.0.0:6916`（Windows 侧那份是 `31181`）。GNOME 代理 `mode=manual`，`http.host=127.0.0.1`，`http.port=6916`。

## 结论一：preSetIpList 搬不动 hosts 的 IP 优选

把 hosts 里原先给 GitHub 用的三个 IP（`20.205.243.166` / `20.27.177.113` / `140.82.116.3`）写进 `preSetIpList` 并重启 dev-sidecar 后：

```
github 走 6916:  run1 = 200 / 7.3s   run2 = 000 / 0.0001s   run3 = 000
github 直连:     15s
```

不仅没变快，还引入了连接失败（`000` 且耗时近 0 = 立即拒连）。已回滚到原值（`140.82.113.3`、`20.26.156.215`）。

**机制原因**：`preSetIpList` 只影响 dev-sidecar 自己的 DNS 解析结果；它把 GitHub 加速到可用状态的机制是 `intercepts`——把请求重写到镜像域名。两者不是同一层，hosts 时代的「选一个好 IP」无法平移到代理时代。

同理，判断 dev-sidecar 是否真的在拦截某个域名，看 `intercepts` 而不是 `preSetIpList`：

```json
"intercepts": {"github.com": null, "github.githubassets.com": null, "gist.github.com": null}
```

## 结论二：intercepts 对已经能直连的域名是负优化

曾把 `raw.githubusercontent.com`、`codeload.github.com`、`objects.githubusercontent.com` 加进 `intercepts`（意图利好 `npm install` / `git clone`），重启后与直连对比同一份文件：

```
直连 raw.githubusercontent.com:  1.50s / 0.88s / 1.60s     ← 快且稳
走 6916（intercepts 重写到镜像）: 4.03s / 7.73s / 2.39s     ← 慢且抖
```

已回滚：`raw` / `codeload` / `objects` 移回 `excludeIpList`，`intercepts` 恢复为 `github.com`、`github.githubassets.com`、`gist.github.com` 三项。

**判据（可复用）**：`intercepts` 只对「真的被封/不可直连」的域名有正收益；对已直连成功的域名，镜像重写多一跳，反而慢 2–5 倍。加规则前先裸连测 3 次基线，别凭「GitHub 慢」的直觉加。

**边界**：`github.com` 主站 15–20s 是运营商链路问题，hosts 优选和 dev-sidecar 都救不了；要快要走 `--depth 1` 或手动 `ghproxy` 镜像。

## 结论三：任务管理器的「网络 65%」是 RNDIS 虚拟网卡的统计错误

用户观察到任务管理器网络列 65%，怀疑是代理造成。两个独立来源实测均 <1.1 Mbps：

```
perfmon 计数器 \Network Interface(*)\Bytes Total/sec（采样 2s）
  remote ndis based internet sharing device   48,731 B/s   = 0.37 Mbps
  realtek gaming 2.5gbe family controller     14,173 B/s   = 0.11 Mbps
  intel wi-fi 6 ax201                              0 B/s   = 0.00 Mbps

网卡累计字节差值（采样 5s）
  以太网 2 (RNDIS)  rx=0.491 Mbps tx=0.571 Mbps
  以太网  (2.5GbE)  rx=0.048 Mbps tx=0.055 Mbps
```

证伪逻辑：按 150 Mbps `LinkSpeed` 算，65% ≈ 97.5 Mbps ≈ 每 5 秒 60 MB，而实测 5 秒只有 0.66 MB，差约 200 倍。且**关掉 dev-sidecar 后百分比不变**，直接排除代理。

**可复用读数方式**（任务管理器这一列不可信）：`resmon` → 网络 → 总（字节/秒）；或 `perfmon` 加计数器 `\Network Interface(*)\Bytes Total/sec`；或对 `Get-NetAdapterStatistics` 的字节数做两次采样求差。虚拟网卡（RNDIS、Tailscale）的 `LinkSpeed` 分母与实际字节计数不匹配是已知现象。

## 附：两个操作坑

- **ssh 无 DISPLAY 起 Electron**：直接启 `dev-sidecar-gui` 报 `Missing X server`，改用 `--ozone-platform=wayland --enable-features=UseOzonePlatform` 可正常起来并监听端口。
- **lock file 挡启动**：日志报「另一个 dev-sidecar 实例正在运行，GUI 启动失败: Lock file is already being held」时，`~/.dev-sidecar/dev-sidecar.lock` 目录残留；需先 kill 全部 dev-sidecar 进程再删 lock 目录，否则新实例启动即退出、端口 DEAD。反复重启会让用户侧网络闪断，操作前应告知。

## 最终状态（本轮结束后）

| 项 | 状态 |
|---|---|
| 两边 hosts | 已清（Windows 仅剩 Tailscale 2 条，Linux 11 行） |
| `ghprobe`（npm 全局包 + 计划任务，每分钟重写 hosts） | 已 Stop + Disable，mtime 停在 22:21:09 |
| `GitHub-Mirror-Agent` / `GitHub-Mirror-Probe` | 已停用 |
| dev-sidecar 配置 | 已全部回滚为原值，仅有意停掉 `ghprobe` |
