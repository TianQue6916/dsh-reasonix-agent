---
id: "79679b64-3541-4fa1-b20d-36f3b4fd653f"
title: "PvZ 自动化：浮窗速度控制板与 pvztools 写锁 IPC、set_seed_slots 卡槽陷阱、加速后冷却时钟（2026-11-09）"
description: "在 PvZ 1.0.0.1051 自动打关脚本上追加游戏加速浮窗的实现结论：pvztools 独占写锁导致浮窗与脚本只能走 json 文件双通道、set_seed_slots 绕过卡片飞入状态机使 Let's Rock 永久禁用（自动选卡与自动开始不可共存）、PostMessage 对按钮无效的取证、加速后冷却必须用游戏帧钟、tkinter 浮窗可见性三个坑，以及只有 AvZ 注入才能真内置 HUD。"
status: "active"
created_at: "2026-11-08T19:15:00.780Z"
updated_at: "2026-11-08T19:15:00.780Z"
content_hash: "0de2f5a5af314ae804d3844c28a87feb72f8fe53f2424c4e90ab132d08d353be"
source_paths:
  - "pvz_auto.py"
  - "pvz_panel.py"
  - "pvz_ctl.json"
session_ids:
  - "3b95b55f-1dcf-4775-910d-d5c221bc7fd2"
memory_body_ids:
  []
---

# PvZ 自动化：速度控制板与脚本共存（2026-11-09）

延续 `93c03496`（`pvz_auto.py` 的 DirectInput 过滤、PutPlant 免费种植、规划器账本）。本文只记录该文档未覆盖的部分：**给自动打关脚本加外部速度控制板**时踩到的锁、状态机与时钟问题。

**环境**：Windows，PvZ 1.0.0.1051 en；脚本 `C:\Users\27063\pvz_auto.py`，控制板 `C:\Users\27063\pvz_panel.py`，信道文件 `C:\Users\27063\pvz_ctl.json`。

## 1. 两个进程不能同时 attach：写锁是独占的

控制板若直接 `attach` 游戏，会和正在运行的脚本冲突（`ControllerBusy`）。因此浮窗与脚本**不直接通信**，改用单个 json 文件做双向信道：

```
pvz_panel.py  --写 speed/running-->  pvz_ctl.json  --读-->  pvz_auto.py 每轮 poll
pvz_auto.py   --写 status{wave,sun,plants,zombies}-->  pvz_ctl.json  --读-->  浮窗显示
```

零 IPC、零依赖、任一方掉线不互相拖垮。脚本侧落地一行：

```python
w.set_game_speed(int(10 // speed))   # 10ms/帧 = 1x, 5ms = 2x, 2ms = 5x
```

## 2. 加速后冷却判定必须换游戏帧钟

原来用 `time.time()` 记上次种植时间，游戏帧变快后游戏内时间远快于墙钟，冷却被误判为"还没结束"，脚本卡着不种。改用游戏帧钟（cs 单位，`cd_total` 同为 cs，如荷叶 750cs）：

```python
def cooling(g, cards, name):
    last = LAST_PLANT.get(name)
    return (int(g.clock) - last) < int(cards[name][1].cd_total or 0)
```

即 `Board.main_counter` / `g.clock` 这一路计时对 `set_game_speed` 免疫。

## 3. `set_seed_slots` 的反噬：自动选卡与自动开始互斥

`set_seed_slots` 直接写 `mSeedBank` 数组，**绕过了游戏的"卡片飞入"状态机**。而 Let's Rock 的启用条件是（`chooser.py` 侧语义）：

```cpp
mStartButton->mDisabled = (mSeedsInBank != mNumPackets || mSeedsInFlight > 0);
```

`bank_full = True`（`mSeedsInBank == 9`）能成立，但 `mSeedsInFlight`（`chooser_mem.py` 的 `CH_IN_FLIGHT = 0xD38`）从不归零，因为卡片从未飞入过 —— **按钮永久灰掉**。

结论：`ensure_cards`（自动改卡槽）应当关闭，让用户手选卡；否则一进选卡界面就自我锁死。同理，"自动选卡 + 自动开始"不能作为一套组合交付。

## 4. PostMessage 对该游戏的按钮不生效（回收一次误判）

曾在选卡界面用 `PostMessage` 点「一起摇滚吧」，用 `pvztools` 源码里的权威坐标测四组：

```
chooser.py: LETS_ROCK_RECT = (154, 545, 156, 42)
            → 中心 (232, 566) 逻辑坐标 → client 物理 (155, 377)
```

四组全部返回 `ui=2`（仍在选卡）。更硬的否证：点卡槽卡片 `client (30,111) / (73,111) / (117,111)`，`bank_types` 一个都没变 —— 若输入真的进了游戏，卡片至少会从卡槽弹出。

一次偶然的 `(500,545) -> ui=3` 曾被当作"有效"的证据，实为巧合。**结论：按钮/卡片交互必须由人点，脚本只能读状态后等待。**

## 5. 内置游戏画面的浮窗：Python 层做不到

"画在游戏画布上"需要注入 DLL 接管 DirectDraw 表面（AvZ 那一套，直接调 `SeedChooserScreen` 内部函数，可绕开 UI 与鼠标）。纯 Python 的上限是**无边框置顶窗口贴在游戏窗口旁边**，视觉上近似 HUD 但仍是独立窗口。全自动（含自动开始）也只有 AvZ 这条路。

tkinter 侧的三个可见性坑（都实际踩到）：

| 坑 | 现象 | 处理 |
|---|---|---|
| `overrideredirect(True)` | 无标题栏、不进任务栏、Alt+Tab 翻不到，252×64 半透明深色窗用户完全找不到 | 改回普通窗口（有标题栏、可拖动、任务栏可见） |
| `tk.Label(..., command=...)` | `_tkinter.TclError: unknown option "-command"` | 关闭按钮必须用 `tk.Button` |
| `FindWindowW("MainWindow", None)` 跟随游戏窗口 | 该类名在 Windows 上不唯一（多个 Electron 窗口同名），位置飘走 | 放弃跟随，固定屏幕右上角 |

另：tkinter 可用性本身值得先探一下（`import tkinter; tkinter.Tk().destroy()`），本机 OK。

## 6. 交付形态备忘

- 每次改完脚本必须**重启进程**才能生效 —— 中途只改文件不重启，日志会静默停在上一行，表现为"游戏在跑但脚本不放东西"。
- `ui=4`（关卡结束）不能死循环点「再次尝试」，应为提示后等待用户点击，再由脚本接管。
- 用户当前手点的两处：选卡界面点「一起摇滚吧」、结束画面点「再次尝试」。其余种植/升级/扣费由脚本全包。
