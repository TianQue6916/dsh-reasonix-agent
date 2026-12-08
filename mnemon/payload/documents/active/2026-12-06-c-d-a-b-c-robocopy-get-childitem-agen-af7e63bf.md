---
id: "af7e63bf-b26e-4542-a05e-c0a9da290102"
title: "2026-12-06 三轮全盘盘查（C/D）与 A/B/C 候选清单：逐项实测核实、robocopy/Get-ChildItem 口径纠错、并发送/读 agent 竞态"
description: "2026-12-06 晚 D 盘扫描后的实测候选清单（journeymap.log 10.91 GB、conda pkgs 7.01 GB、mpv 分卷、bili 备份同 SHA256、gugong obj 无远端等），含 19:03 之后的主口径、三处数字/判断纠错，以及 Windows 盘查方法论（robocopy 汇总口径、Get-ChildItem -Recurse 超时、只读扫描与写 agent 同路径的竞态）。承接 9e508f90。"
status: "active"
created_at: "2026-12-06T11:27:03.662Z"
updated_at: "2026-12-06T11:27:03.662Z"
content_hash: "e24540a7c953849c3633eba767d7ad121742a0bb80d776fa3c3b2b571d104251"
source_paths:
  - ".dsh/.learn/run/install-mca_d5.log"
session_ids:
  - "203a9997-51a0-4190-94e6-97407b2632e3"
memory_body_ids:
  []
---

# 2026-12-06 三轮全盘盘查与回收候选（Windows 天阙九泉）

**性质**：实测调查 + 逐项独立复核。基线时刻 **19:03 之后**（此前 `D:\mcopt` 旧副本、故宫 `mcopt\fg` 数据已被删除，见 [2026-12-06 切断 reasonix 依赖 + 二轮磁盘回收](doc:9e508f90-acb2-475c-bc61-e73c1f4fd5dd)）。与 [C 盘审计 2026-10-06](doc:ad6d091a-eaaf-4b78-8754-117b96d23c74)、[C/D 清理 2026-11-11](doc:ec78a1d0-3d09-481b-8393-d4467e989e67) 是连续的三轮，坐标不同勿混。

## 盘位（本轮终点）

| 盘 | 起点 | 本轮终点 | 净回收 |
|---|---|---|---|
| C: | 60.39 GB | **86.26 GB** | +25.87 |
| D: | 164.55 GB | **188.46 GB** | +23.92 |

故宫线本轮共清 18.39 GB，散在两处（此前只知道一处）：`.dsh\scratch\gugong` 7.90 GB（`gugong_d5/ridge/ridge7.npz` + `mca_d4`/`mca_d5`）与 `mcopt\fg` 10.49 GB。

## A 档 · 零风险（≈19 GB）

| 项 | GB | 证据 |
|---|---|---|
| `D:\50-游戏\MINECRAFT\.minecraft\versions\1.21.1-NeoForge_21.1.236\journeymap\journeymap.log` | **10.91** | 11,718,521,871 字节，`SparseFile=False`，mtime 12-06 03:22，仍在追加 |
| `miniconda\pkgs` | 7.01 | 84 个包目录；`conda clean -a` |
| `D:\mpv-lazy` 的 `.7z.001`(1536 MB) + `.002`(1235 MB) | 2.77 | 已解压在位（`mpv-lazy\mpv-lazy` 4.74 GB / 7.49 GB 实测） |
| `D:\90-归档` 里的安装包 | 2.35 | 一级目录实测：7.10 GB 是 `reasonix-backup-desktop-20261108-234331`（**别当垃圾**），3.16 GB `课程文件_old_20261123`，其余是 BaiduNetdisk×2 各 0.46、gimp 0.29、WPS 0.26、Quark apk 0.14… |
| `Code\CachedExtensionVSIXs` | 1.45 | VS Code 扩展 VSIX 纯缓存 |
| 六个 `*-updater` 残留 | 1.02 | lobehub/ocs/123pan/z-library/chatbox/docmirror |
| `SquirrelTemp\tempb` + `GitHubDesktop\packages` | 1.29 | 安装解压残留 + 旧 nupkg |
| `bili-index\index-20261203-2119.db.zst` | 0.82 | **实测 SHA256 前 64 bit `24172EB2C24B4279`，长度 864551188，与 `-2127` 那份完全相同** |
| 其余安装包（WPS 两份 / Quark / Chatbox…） | 0.77 | 均已安装 |
| `NVIDIA\DXCache` + youku 日志 + `baseline.json.imported` | 0.75 | 着色器缓存自动重建 |

`journeymap.log` 删了会再长回来 —— 根治要改 JourneyMap 的 log 级别，否则几天后复现。

## B 档 · 需用户拍板（≈23.8 GB）

`torch`(site-packages) **5.42 GB**（本轮实测修正，非 5.55）· `Trae SOLO CN\ModularData` 4.31（11.1 万文件，8-30 后未动）· `_wb\lald` 3.02（18.065 译注 OCR 中间产物，成品已在 `gh-publish`；daemon 11-01 死亡，`launch.ps1` 指向的 `D:\wb-work\lald` 已不存在）· 网易 MC 三件套 3.25 · whisper `large-v3.pt` 2.88 · GNU Octave 2.64 · 剪映 2.15 · `Tencent`/`miHoYo` 2.72（可能含聊天记录）· `.dsh\tmp\merge` 1.09（`idx/` 内 214 个源 PDF 共 909 MB，若为唯一副本必须留）。

## C 档 · 大件（≈271 GB），默认不动

`米哈游` 142.33 · `MINECRAFT`+`MCLDownload` 86.22 · `D:\vs正式版` 19.97 · `System Volume Information`(VSS) ≈12.7 · `gh-publish` 5.04 · `D:\mpv-lazy\mpv-lazy` 4.74。

## 三处纠正（其中一处改变结论）

1. **torch 5.42 GB**，不是 5.55 GB。
2. **`projects\gugong\out\forbidden_city.obj`（203 MB）是构建产物而非源文件**：`.gitignore` 有 `out/*.obj`。代码（`build_scene.py`/`core/*.py`/`data/*.py`）在 git 里、9 个 commit，但**该仓库无远端** ⇒ 代码无备份、obj 虽可重建但当前是唯一副本。结论：倾向留。
3. **「robocopy 在 `D:\80-系统\mcopt` 失效」不成立**：实测 `Bytes : 2034563124`（1.89 GB）与 Python `os.walk` 的 1909 文件 / 1.89 GB 一致。子代理大概是加了 `/NJS` 抑制汇总行却又去读汇总行 —— 自相矛盾。`D:\mpv-lazy` 上 robocopy 同样准确（8042242608 字节 ↔ 7.49 GB）。

## 方法论（可复用的坑）

- **robocopy 汇总行在中文路径下可用**，`Bytes : <n>` 可靠；失效是用法问题（`/NJS` ≠ 只读扫描），不是路径问题。核对时用 `os.walk` 二次确认。
- **`Get-ChildItem -Recurse` 在含 junction / 大目录（如 `mcopt`）上会挂死**，300 s 打满后连 persistent pwsh shell 都被 reset（本轮实测两次，含 `D:\Desktop -Recurse`）。盘查一律用 Python `os.walk` + 显式跳过 junction，`-Force` 与 junction 穿透要写清。
- **并发纪律的实证**：只读扫描 agent 与写 agent 同时指向同一路径 ⇒ 扫描中途读数失效（`D:\mcopt` 18:38 测到 13.44 GB，19:03 路径已不存在），报告出现两套数字。正确做法：等写完成再派扫描，或在 prompt 里写明「路径可能在你扫描期间变化，按某时刻快照并标注时间戳」。
- **「任务书点名不能动」要区分目录与内容**：`D:\80-系统\mcopt` 被点名是为了防删 junction 真身，不含「里面的数据不能清」；故宫数据由另一条授权（数据不要、工具链保留）覆盖。子代理把它读成前者并停机核实 —— 反应对、判断错。

## 遗留

`install-mca.ps1` 默认 `-Version 'mca_d5'`，而 `mca_d5`/`mca_d3`/`mca` 三个目录本轮已全部不存在 ⇒ 脚本暂无可用数据源，要用须先 `batch_mca.py` 重新生成。默认值**故意未改**（改等于伪造一个不存在的档）。脚本曾内建指向已删的 `.dsh\scratch\gugong` 的日志路径、一启动即崩，已改到 `.dsh\.learn\run\` 并自动建目录，实跑确认能走到业务校验（日志 `install-mca_d5.log` 796 B）。
