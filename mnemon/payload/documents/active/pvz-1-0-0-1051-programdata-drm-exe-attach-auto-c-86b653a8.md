---
id: "86b653a8-f393-4b24-985e-933ada74d386"
title: "PvZ 1.0.0.1051 存档真实路径（ProgramData）、DRM 壳 exe 无法 attach、auto-collect patch 不持久（2026-11-09）"
description: "PvZ 存档问题排查结论：users.dat 实际落在 C:\\ProgramData\\PopCap Games\\PlantsVsZombies\\userdata，%APPDATA%\\PopCap 建了也没用；EN 版 DRM 壳解包到 ProgramData 后 pvztools 无法 OpenProcess，CN_v2 副本可 attach；auto-collect/background 是内存 patch 重启即失效，8x 速度导致 PutPlant RPC 堆积闪退，以及脚本内自动 patch + 崩溃重连的落地方式。"
status: "active"
created_at: "2026-11-08T19:41:22.726Z"
updated_at: "2026-11-08T19:41:22.726Z"
content_hash: "2e2e72d5cd01d9f0807b5a201b0b30f3497e669034769cd685331b4307a3f710"
source_paths:
  - "pvz_auto.py"
  - "pvz_panel.py"
session_ids:
  - "627c37d8-a165-49b8-b71c-102efe414b4e"
memory_body_ids:
  []
---

# PvZ 1.0.0.1051：存档位置、副本选择与 patch 生命周期

日期：2026-11-09 凌晨（本机 Windows，用户目录 `C:\Users\27063`）。
相关文档：`93c03496-88fb-4fba-9b89-65cf6e251a6b`（pvz_auto.py 基础实现）、`79679b64-3541-4fa1-b20d-36f3b4fd653f`（速度控制板 / 写锁 IPC / set_seed_slots 陷阱）。
本文只记这两篇未覆盖的部分：**存档到底写在哪、该用哪个 exe 副本、哪些改动活不过一次重启**。

## 1. 存档真实路径：`C:\ProgramData`，不是 `%APPDATA%`

实测结果：

```
C:\ProgramData\PopCap Games\PlantsVsZombies\userdata\
    user1.dat       820 B    ← 真实进度
    user1.dat.bak   820 B
    users.dat        23 B    ← 账户列表，不是进度
    users.dat.bak    23 B
```

- `%APPDATA%\PopCap` 当时**整个目录都不存在**。按常规 PvZ 存档路径去 `mkdir -p "%APPDATA%\PopCap\PlantsVsZombies\userdata"` 并验证写入成功，**对存档毫无帮助** —— 那是错误假设，游戏根本不在那里读。
- 判断进度是否真的落盘，唯一可靠证据是 `user1.dat` 的 **LastWriteTime**：它停在 11-04 23:24，而 11-09 整晚的游戏内容一条都没进去。
- 第一次误判的归因链（"目录不存在 → fopen 静默失败 → 永远 TimesPlayed=0"）是**错的**，建立在对路径的猜测上；实际是该副本把数据放在 ProgramData。教训：先 `ls` 出真实文件再解释现象，不要用"它应该写在哪"倒推根因。

## 2. 两个 exe 副本，只有 CN_v2 那份能 attach

| 启动的 exe | 行为 | pvztools attach |
|---|---|---|
| `D:\50-游戏\PlantsVsZombies_EN\PlantsVsZombies.exe`（约 1.8 MB） | DRM 壳，运行时把游戏体解到 `C:\ProgramData\PopCap Games\PlantsVsZombies\popcapgame1.exe` 再跑，所以存档落在 ProgramData | ❌ `GameNotRunning 没有 pid 为 N 的进程` —— Low IL 的 shell 无法 `OpenProcess` 该进程 |
| `D:\50-游戏\PlantsVsZombies_CN_v2\PlantsVsZombies.exe`（约 3 MB） | 结构完整、直接运行 | ✅ `attach OK version=1_0_0_1051_en` |

结论：要做自动化就用 CN_v2 那份；EN 壳只能在"只要能玩"的场合用。两者共用同一套 `1_0_0_1051_en` 版本号，`pvztools` 的内存地址假设通用。

## 3. DRM 壳进程的真实性判断

壳启动时会出现**两个**进程：壳本身 + `popcapgame1.exe`。attach 失败时容易误判为"没运行"，实际是权限/进程选择问题。杀残留进程要两个一起杀（`PlantsVsZombies` 与 `popcapgame1` 都杀），否则第二次启动会因单实例检查或残留窗口异常。`ui=0`（启动中）/ `ui=2`（选卡）/ `ui=3`（关卡内）是脚本判断阶段的依据，`attach` 时 `ui=0` 正常，但 `NotInLevel` 期间不能下种植指令。

## 4. `auto-collect` / `background` 是内存 patch，活不过重启

`mod auto-collect on --patch` 改的是**进程内的可执行代码**（`Coin::MouseDown` 附近指令）；游戏一重启，PE 从磁盘重载，patch 消失，表现为"阳光不收了"。

- 每次重开游戏都必须重打：`mod auto-collect on --patch --yes`、`mod background on --patch --yes`。
- 这解释了"上一局还好好的，重开就废了"这类反复出现的故障，不必再当新 bug 排查。
- 落地方式：在脚本"进入关卡"分支里直接写 `g.cheats.auto_collect = True` / `g.cheats.background = True`（`cheats` 是 patch 封装，底层走同一条路），用户就不必记这两条 CLI。验证方式：写入后读回 `{'auto_collect': True, 'background': True}`。

## 5. 速度上限是 2x，8x 必然闪退

8x 时 `PutPlant` 每秒发起 6~7 次远程调用，RPC 堆积直接闪退（当晚已复现一次）。2x 是实测安全上限。崩溃的特征证据是读取 `0x6A9EC0` 时 `ReadProcessMemory failed (error 299: 仅完成部分)`，脚本应据此判定游戏已死并停止，而不是反复刷屏重试。

## 6. 崩溃/重启后自动重连

原实现读到 `ReadProcessMemory failed` 就 `break` 退出；改为等待 5 秒 → 重新 `attach` → 重新 `load cards` → 继续循环，用户重开游戏后脚本能自己接上。配合第 4 节，重连成功后要**再打一次 patch**，否则接上了但收不到阳光。

## 7. 每局的人工动作只剩两处

1. 启动游戏 → 人工选卡 → 点「一起摇滚吧」（`set_seed_slots` 会绕过卡片飞入状态机，导致按钮永久禁用，见文档 `79679b64`）
2. 结束画面点「再次尝试」

其余（patch、接管、种植、升级、扣费、崩溃重连）全部自动。

## 8. 定性判断

当前方案的地基是"绕过卡槽 + 手动补扣 + 每次重打 patch"的拼装，适合**有人看着、随时可改**的短时运行，不适合长时间无人值守。要做得干净只有 AvZ 路线（注入 DLL 直接调游戏函数，走游戏自己的调用队列和线程同步）。
