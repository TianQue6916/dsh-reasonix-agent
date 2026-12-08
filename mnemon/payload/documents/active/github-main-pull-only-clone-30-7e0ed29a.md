---
id: "7e0ed29a-abcc-4a51-9d4d-7f0f00622bb1"
title: "课程仓库单一真相源：GitHub main + 三端 pull-only clone 与 30 分钟自动同步"
description: "用 GitHub main 作唯一真相源取代「四处落盘、①为准」的课程资产同步架构：角色权限划分（worktree 唯一可写、两处桌面 clone 仅 pull --ff-only）、开工前三命令与三条红线、schtasks/cron 半小时拉取的脚本逻辑与验收判据、repo 改名对齐中文文件夹的代价，以及 IT-full 分叉等未决现状。"
status: "active"
created_at: "2026-11-22T18:07:31.223Z"
updated_at: "2026-11-22T18:07:31.223Z"
content_hash: "e1a479f0667527eec68a779cca51c2da99efc2dfaa622d552fd0eb92d9919345"
source_paths:
  - ".dsh/.learn/run/rebuild/SPEC.md"
  - ".dsh/plans/handoff-2026-11-22-2058.md"
session_ids:
  - "fc52765e-4b7b-4312-9ca6-769acba94c2d"
memory_body_ids:
  []
---

# 课程仓库单一真相源：GitHub main + 三端 pull-only clone 与 30 分钟自动同步

来源会话：2026-11-23 结构统一/同步流程设计。技能落点：`~/ai-skills/learn-translate/references/notes-guide.md` §3.15、§3.15.6（299→357→370 行）；工程规格：`C:\Users\27063\.dsh\.learn\run\rebuild\SPEC.md` §3；交接：`C:\Users\27063\.dsh\plans\handoff-2026-11-22-2058.md`。

## 1. 为什么废掉旧模型

旧模型是「四处落盘、以 ① 为准」，问题是 ① 自己也会漂：
没有版本判据就无法回答「这份是不是最新的」，于是同一批内容在两台机器上各做一遍。
实证：Linux 侧 547 个待判文件中 510 个（93.2%）是重复工，476/510 可追溯到 2026-09-23 initial commit；Windows 侧随后又有 9–42 个 commit 继续改进。详见 `58dfd699-9f7a-473e-aedf-e619fa60cbe5`。

## 2. 角色与权限（三处都是 clone，但只有一处可写）

| 位置 | 性质 | 允许的 git 操作 |
|---|---|---|
| GitHub `TianQue6916/<课程>` 的 `main` | **唯一真相源** | 只能经 commit + push 修改 |
| `D:\gh-publish\<课程>` | worktree，**唯一写入端** | commit / push / 分支 / merge |
| `C:\Users\27063\Desktop\课程文件\<课程>` | clone，**pull-only** | 只 `fetch` + `pull --ff-only` |
| `/home/tianque/桌面/课程文件/<课程>` | clone，**pull-only** | 只 `fetch` + `pull --ff-only` |

判据一句话：**「我本地改了」不是状态，「`origin/main` 里有」才是状态。**

必须 `--ff-only` 的理由：只读副本上一旦出现 merge commit，就说明那边被本地编辑过——这正是「三份各有主见」的复发起点，让它硬失败而不是自动合并，才是护栏。

## 3. 开工前三步比对（缺一步不开工）

```bash
git -C <repo> fetch --all --prune
git -C <repo> status -sb      # 必须 ## main...origin/main，无 ahead/behind/dirty
diff <(worktree 的 md5 集合) <(桌面副本的 md5 集合)   # 必须为空
```

三条红线：`status` 不干净不开工；`behind > 0` 不 push；桌面只读副本出现改动视为 bug，先查谁改的，不做「就地合并了事」。

## 4. 定时同步（用户要求每半小时）

Windows：`schtasks /sc minute /mo 30`；Linux：`crontab` 的 `*/30 * * * *`。

脚本逻辑只有三步：
1. `git status --porcelain` 非空 → 跳过本次并写日志报警（不 stash、不 reset）；
2. `git fetch --prune`；
3. `behind > 0` → `git pull --ff-only`。

验收判据：三处 `git rev-parse HEAD` 全等、三处 `git status --porcelain` 全空、`git rev-list --count origin/main..HEAD` 全为 0。

## 5. 工程约定（业界标准工作流）

- **一门课一个 repo**（现为 12 个），不是「一个文件一个 repo」——同一本书的译注、切片、习题必须同仓，否则改一处要动十个仓库。更细粒度（每本书一个 repo + 课程仓 submodule）仍待用户确认。
- 分支 `feat/` `fix/` `chore/`；Conventional Commits，一次提交一件事；`merge --no-ff` 保留拓扑；里程碑打 tag（如 `v2026.11-structure-unified`）；`.gitattributes` 固定 `eol=lf`；禁止 `push --force` 到 main。
- **repo 名对齐本地中文文件夹名**（用户要求）：`gh repo rename "<新名>"`。三个已知代价——GitHub Pages URL 会变（外链需跟改）；改名瞬间正在 push 会失败一次，重试即可；三处 `remote set-url` 必须同步更新，否则 pull 404。改名前先打 tag（`v2026.11-pre-rename`）留回退锚点。
- 同步方式从「四处各改一遍」改为「从真相源导出」的旧表述已被本模型取代；若仍需导出态，Windows 用 `robocopy /MIR`，Linux 用 `git archive HEAD | ssh ... tar -xf`，导出后与 `git rev-parse HEAD` 的内容逐字节校验。

## 6. 未决现状（下次接手先清）

1. `IT-full` 是 `ahead 1 / behind 5` 的分叉：直接 push 被拒，force 会丢远端 5 个 commit；先把远端那 5 个归档到 `Information-Theory/_superseded/IT-full/`，README 不覆盖现行版，6 个 tracked `.bak` 用 `git rm`。
2. `Linear-Algebra-and-Learning-from-Data` 有 3 个未跟踪 `.bak`（`p001insert-201730`、`lalfdnotes_200014`、`lalfdnotes_201628`），隔离到 `rebuild\quarantine\LALD\`，`mv` 不删、不进库。
3. 两处桌面目前还是普通目录，需改造成 clone（`git clone` 覆盖，或 `git init` + `remote add` + `fetch` + `reset --hard origin/main`）。
4. 验收沙盘：工作区改一个文件 → commit → push → 等 30 分钟 → 两处 pull 到 → 三处 `rev-parse` 全等；再用它验收 LaLFD part001–003 的图片/术语/密度修补。

## 7. 环境事实（踩过的坑）

`D:\gh-publish` 下 **Python 子进程无法写入/删除**（`PermissionError`，Low IL no-write-up），但 bash 的 `cp`/`mv`/`rm`/`git mv` 正常。规矩：**写操作一律走 bash，Python 只做只读计算**。此前「`Python313\python.exe` 写不了 D 盘」的怪现象根因即此，与解释器版本无关。
