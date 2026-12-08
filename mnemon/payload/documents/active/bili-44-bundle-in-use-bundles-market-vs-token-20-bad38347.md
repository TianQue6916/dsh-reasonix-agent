---
id: "bad38347-ac23-42b3-8277-a5965a814b65"
title: "bili 缺席 44 小时根因：bundle-in-use 半卸载（bundles 清单被 market 记账删掉）+ 压缩阈值「百分比 vs 绝对 token」双轨错位（2026-12-02/03）"
description: "2026-12-03 调查：billion-context 在两台机器上连续 44 小时不工作，根因是 12-02 01:44 一次被 bundle-in-use 拒绝的卸载只写掉了 dsh.profile.bundles 那一行（包与 dependencies 都在）；同时确立 maxContextLimit(百分比,随窗口缩放) 与 nudgeGrowthTokens/tierGrowthTokens(绝对 token,不随窗口缩放) 的双轨错位判据、effective window 算法、修复方式与 dump-config 零成本预判法、重启后四条验证。承接 0bb2e36f / 29add4ed / 55267ea6。"
status: "active"
created_at: "2026-12-03T14:41:33.652Z"
updated_at: "2026-12-03T14:41:33.652Z"
content_hash: "f86b07a870e438a0edc199acfa3572be1c92dce7204c39f66b26c2ac78f8ba94"
source_paths:
  - ".config/billion-context/billion-context.json"
  - ".dsh/profiles/desktop/package.json"
  - ".dsh/profiles/desktop/.dsh-market/log.ndjson"
  - ".dsh/profiles/desktop/cordis.patch.yml"
  - ".dsh/.learn/run/bilidiag/dump2.txt"
session_ids:
  - "0c22f4f5-2747-4f2b-9e9c-2aa456b09e23"
memory_body_ids:
  []
---

# bili 缺席 44 小时：根因与可复用判据

日期：2026-12-03。调查对象：`billion-context`（acp-proxy，Windows 本机 :18787 / Linux `dsh web` :18788），它承担上下文压缩。
承接：`0bb2e36f-ef0d-4ea1-b110-bc7f0e68eed8`（10-16 的 60% 决策与 `allowDshCompaction`）、`29add4ed-c782-44c6-b3de-0f5be0a1e50c`（11-18 fold 三参数）、`55267ea6-81b5-4f7f-8ed6-5ef7298db369`（heuristic 与 contextPressure 双口径）。
本篇不重复上述三篇的结论，只记录新增的四件事：**半卸载根因、阈值双轨错位、修复与预判方法、决策 A**。

## 1. 结论（一句话）

用户感到「压缩完全不发生」，不是阈值定成了几成，而是**压缩执行体整个不在场**：`dsh.profile.bundles` 里没有 `billion-context`，进程从未被加载，`billion-context.json` 那份配置无人读取。从 2026-12-02 15:20 那次 desktop 启动起就缺席，持续约 44 小时。

## 2. 半卸载：包在、依赖在、加载清单里没有

`.dsh-market/log.ndjson`（profile desktop）原文时序：

```
2026-12-01T17:44:00Z  uninstall-start: billion-context (profile desktop)
2026-12-01T17:44:01Z  error uninstall exit=1  这个插件正在使用中，桌面端不允许现在移除 (bundle-in-use)
2026-12-01T17:44:42Z  error uninstall exit=1  ... bundle-in-use   ← 22 秒后重试同样失败
2026-12-02 01:45:04   commit cdfc59c4：package.json diff 只有一行  -        "billion-context",
```

机制：pnpm 的实际删除被 `bundle-in-use` 挡住（所以 `node_modules/billion-context` 与 `dependencies` 里的 `"billion-context": "0.1.218"` 都还在），但 **market 自己的记账已经把 `dsh.profile.bundles` 里那一行写掉了**。后果是一个无报错的「半卸载」状态：插件面板看起来仍是已安装，实际启动时不会加载。

该 commit 同时改了 `.dsh-market/discovery-compatibility-v1.json`、`log.ndjson`、`state.json`、`cordis.patch.yml` —— 形态上像一次插件市场 reconcile 重写了 bundles 列表。提交作者是 `Dsh Autosave <autosave@dsh.local>`（自动提交），不是人手工编辑。

**可复用判据：`dependencies` 有该包 ≠ 它会被加载；唯一权威是 `dsh.profile.bundles`。** 排查任何「插件装了但没生效」先看 bundles 数组，不要看 dependencies，也不要看面板。

时间线吻合点：`bili.log` 停在 `2026-12-02T02:32:28`；12-02 15:04 开机、15:20 desktop 起来时已无 bili；18787 再没 LISTEN 过。

## 3. 危险的组合不是「不在」，而是「在但静默不工作」

bili 缺席时，`profiles/desktop/cordis.patch.yml:2268` 的反向覆盖反而生效：

```
- id: command-compact   disabled: false
- id: compaction-basic  disabled: false
                        auto: false      ← 自动压缩始终关着
```

即 `/compact` 可用（这是唯一干净的手动压缩窗口，因为 bili 的 wire guard 不在场，不会拦），但自动压缩仍关。

反之，若 bili 被加载且静默失效，则三道全废且零报错：`command-compact disabled: true`（bili 的 patch 接管，理由是 `/compact` 走的是 bili 无条件拒绝的同一调用）+ `compaction-basic auto: false`（信任 bili wire 层）+ bili 不干活。

**判据：想判断「压缩还会不会发生」，必须同时看 bundles 是否含 bili、18787/18788 是否 LISTEN、`bili.log` 是否当日有行；三者任一为否，就等于没有自动压缩。**

## 4. 阈值双轨错位（结构性，不是一次性配置错误）

| 参数 | 单位 | 是否随窗口缩放 |
|---|---|---|
| `maxContextLimit` | 百分比字符串，如 `"50%"` | 是，自动跟随 effective window |
| `nudgeGrowthTokens` | 绝对 token | 否 |
| `tierGrowthTokens.t1` | 绝对 token | 否 |
| `emergencyThresholdPercent` | 百分比 | 是 |

`tierGrowthTokens.t1` 尤其容易错位：150000 只占 868928 的 17.3%，于是 `usage=30%` 就 `INJECT T1`。要把压缩推到某个比例，**pressure 层（maxContextLimit）与增长层（nudgeGrowthTokens + tierGrowthTokens.t1）必须一起设成同一比例 × 同一 effective window**。

effective window 不是模型原生窗口，算法见 `bili.log` 原文：

```
[headroom] model=deepseek/deepseek-v4.1-flash: effective window 1000000 -> 868928
           (reserved 131072 for max output 131072, cap 0.25 via compress.outputHeadroomMaxPct)
```

即 `effective = native − min(max_tokens, cap × native)`。

**同一个模型在两台机器上被认成不同窗口**：

| | effective window | 50% 落点 |
|---|---|---|
| Windows | 868,928（reserve 131,072） | 434,464 |
| Linux | 750,000（reserve 250,000） | 375,000 |

所以同样写 `"50%"`，两台绝对压缩点差 118,464 token。这也意味着「五成」有两种含义：
- 相对 effective window 的 50% ⇒ 434,464 = 原生 1M 的 **43.4%**；
- 相对原生 1M 的 50% ⇒ 500,000，需写 `"57.54%"`。

**结论：这套配置天生需要每次换模型 / 跨机后重算，不是配一次就能长期不变的设置。**

## 5. 11-16 那次「五成→六成」的执行者（取证方法）

时间线：10-16 12:55 首次 60% → 10-22 22:28 70%（并塞入 `modelContextLimit: 200000`）→ 10-23 12:03 删掉该键 → **10-23 12:06 设回 50%** → **11-16 15:05:46 改成 60%** → 11-18 21:59 再次确认 60%。

11-16 那次的执行者是 session `a00b258a-580a-490f-9025-4d84157790f8` 的 agent，三条独立证据交叉：

- session JSONL `sessions/--C-Users-27063--/session-a00b258a-.../session.v4.jsonl.zstd` 第 813/814/815 行（reasoning / tool-call / tool-result）；
- `logs/bash-timeout.jsonl` 中 `ts=2026-11-16T07:05:46.412Z`（UTC+8 = 15:05:46）那条 `cp … pre-60pct && python - <<'PY'`；
- `bili.log` 15:05:47 起 `interval` 从 150000 变 520000，证明 reload 生效。

它当时改的就是 `nudgeGrowthTokens=520000` + `tierGrowthTokens={'t1':520000}` + `maxContextLimit='60%'`。动机是你问「压缩还是发生在不足百分之六十的时候，你真的有改了吗」，它发现 t1 是绝对 token 才如此三键同改。

**取证范式（可复用）：阈值类改动一定会同时留下三处痕迹 —— session 的 tool/call 原文、`bash-timeout.jsonl` 的命令、`bili.log` 生效后的数值跳变。缺一不足以定责。**

## 6. 修复与「零成本预判重启」

修复：把 `"billion-context"` 加回 `profiles/desktop/package.json` 的 `dsh.profile.bundles`（Windows，现 21 项，bili 在第 11 位）；自动提交 `bf68dedb`。

注意两机落点**不对等**，不要照搬：

| | bili 真实落点 |
|---|---|
| Windows | `profiles/desktop/package.json`（bundles 内） |
| Linux | `profiles/web/package.json`（2 处命中），desktop 为 0 |

这也是整文件同步容易造成「一边有一边没有」的原因。

`patchReload: live` 只热更新 `cordis.patch.yml`；`dsh.profile.bundles` 是**启动时读取**，必须重启 desktop 才生效。

**预判方法（不需重启）：** 把当前 `package.json` 复制进一个临时 `$DSH_HOME`（如 `profiles/diag`），跑 `dsh --dump-config`，在输出里 grep `bili-native` / `bili-compaction-gate`。修复前命中 0；修复后出现：

```
2052:# == billion-context
2053:- id: bili-native
2054:  name: billion-context
2055:- id: bili-compaction-gate
2056:  name: billion-context/dsh-compaction-gate
```

并有 `L1019 # == @deepseek-ai/dsh-base, patched by billion-context`、`L1302 # == @deepseek-ai/dsh-web-app, patched by billion-context`。3063 行，比修复前多 33 行。**用 dump-config 验证 bundle 是否进 compose 树，是替代「重启一次试试」的正确手段。**

同时 dump 纠正了一个预期：`command-compact` 最终只有一处且 `disabled: false` —— bili 的 `dsh.bundle.patch.yml` 里写的 `disabled: true` 被 `cordis.patch.yml:2268` 末尾那条反向覆盖打败（后写取胜）。所以 bili 在跑时表现为「菜单里有 `/compact`，按下去被 wire guard 拒」，不是消失。

## 7. 决策 A（用户 2026-12-03 选定）

不动 `compress.modelContextLimit`，不碰 `outputHeadroomMaxPct`，不碰 `preserveRecent*`。两台各自按自己 effective window 的 50% 计算：Windows `434464`，Linux `375000`（`nudgeGrowthTokens` 与 `tierGrowthTokens.t1` 同值），`maxContextLimit: "50%"`，`emergencyThresholdPercent: "90%"`。改前各存 `*-pre-50pct-tier` 备份。

被否的两个选项（留作将来判断依据）：
- **B** 用 `compress.modelContextLimit` 显式钉死分母（文档 L1446：最高优先级窗口来源，压过 registry 与内置表），让两台的 50% 指同一绝对 token。风险：若某台上游真实窗口更小，会在网络层撞 400。
- **C** 把 `outputHeadroomMaxPct` 调小（如 0.05）使 effective ≈ 原生窗口，让 50% 接近 500k。风险：output reserve 变小后长回复可能被提前截断。

选 A 的理由：目标「到五成开始压」已达成，B/C 改的是「五成指什么」，属另一件事，等有具体体感再调。

## 8. 重启后待验证（四条，未完成）

截至本记录写入，两机 18787/18788 均无监听、无 bili 进程，`curl -X POST /__bili/config/reload` 返回 `000`：**配置已就位但无人读取**。重启 desktop 后按序验证：

1. `Get-NetTCPConnection` / `ss -ltn` 见 18787（Linux 18788）LISTEN；
2. `bili.log` mtime 跳到重启时刻且出现当日首行（`[window]` 行，`configured=none`）；
3. `[window]`/`[headroom]` 给出 `effective window 1000000 -> 868928`（Windows）/ `750000`（Linux）；
4. 一条真实会话越过 434,464 tok 时 `nudge` 的 usage 落在 50% 附近且 `outcome=applied`。

无任何 `BILI_*` 环境变量覆盖，也无自启动脚本 —— 生效值全部来自 `~/.config/billion-context/billion-context.json` 单份文件。这意味着**重启不会自动拉起 bili 之外的守护**，需要确认 desktop 启动时 bundle 确实被加载。
