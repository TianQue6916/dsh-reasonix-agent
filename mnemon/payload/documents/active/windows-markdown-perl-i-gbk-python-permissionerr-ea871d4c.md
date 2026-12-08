---
id: "ea871d4c-9d00-46b3-bb35-7461d8a627dd"
title: "Windows 中文 Markdown 安全改写流程：perl -i 的 GBK 破坏、python PermissionError 与 md5/UTF-8 双体检"
description: "2026-11-15 实战复盘：在 Windows 挂载目录批量改写中文 Markdown 时的两类事故（perl -i 按 GBK 重写损坏 UTF-8、python 写文件报 Errno 13 而 shell 重定向正常）及可用/不可用工具清单、安全拼装流程、跨机 md5 恢复与验收判据。"
status: "active"
created_at: "2026-11-15T10:39:34.840Z"
updated_at: "2026-11-15T10:39:34.840Z"
content_hash: "1eec95c52687474df463b6e0f231dfd6971593964b987e25e423f3f77c2baade"
source_paths:
  []
session_ids:
  - "b466d380-407d-4400-80a8-9b9e1f3371e0"
memory_body_ids:
  []
---

# Windows 中文 Markdown 安全改写流程（2026-11-15 复盘）

场景：同一批中文 Markdown 文档在 Windows 侧与 Linux 侧各有一份副本（挂载/共享目录），
需要在两边保持同 md5，并做局部路径替换（如把文档内示例 `cd` 路径改到新目录）。

## 1. 事故 A：`perl -i` 按 GBK 重写，把 UTF-8 文件写坏

- 现象：改完立即报 `UnicodeDecodeError: 'utf-8' codec can't decode byte 0xb8 in position 282145: invalid start byte`，
  后续任何按 UTF-8 读取的工具全部失败。文件字节数并未明显变化，损坏点在替换行之后。
- 根因：Windows 上的 `perl -i` 以本地代码页（GBK）解释输入并回写，UTF-8 中文被转码后再落盘，非 ASCII 区域整体失效。
- 判据：**Windows 上 `perl -i` / `sed -i` 这类「原地重写」对含中文的 UTF-8 文件不可靠**，即便 sed 表达式本身简单；
  只有 ASCII 命中的替换（如纯英文/纯数字行）才相对安全。

## 2. 事故 B：python 写文件 `PermissionError [Errno 13]`，而 shell 重定向正常

- 现象：`os.access(path, os.W_OK)` 返回 `True`，读取正常（`read ok 601929`），
  但 `open(path,'w')` 与写 `.tmpwrite` 临时文件均报 `PermissionError [Errno 13]`；
  同一目录下 `echo >> file`、`head/tail` 拼装、`sed` 就地改（ASCII 命中）都成功。
- 说明：`os.access` 的结果在该挂载点上不可作为可写判据；python 的写入路径（含临时文件 + `mv` 替换）
  被拦，而 shell 直接重定向可绕开该拦截。
- 附带现象：`chmod u+w`、`ls -l` 显示文件均可写，权限位不是原因；`attrib` 输出全部为 `A`。

## 3. 可用 / 不可用工具清单（本次实测）

| 手段 | 结论 |
|---|---|
| `perl -i -pe`（含中文） | 不可用，破坏 UTF-8 |
| `python open(...,'w')` / 写临时文件 | 不可用，Errno 13 |
| `echo >> file` / `printf >> file` | 可用 |
| `head -n N` + `echo` + `tail -n +M` 拼装 | 可用（推荐） |
| `sed` 就地改且命中行纯 ASCII | 本次可用，但仍需事后体检 |
| `cp -n` / `mv` | 可用（注意 `cp -n` 在部分环境有 portability warning，可用 `--update=none`） |

## 4. 推荐流程（单文件局部替换）

1. 先取基线指纹：`md5sum file`（或 `md5`），并确认两侧副本 md5 一致。
2. 用 `head -n <替换行前>` / `echo '<新行>'` / `tail -n +<替换行+1>` 拼到新文件，**不原地改写**。
3. 用 `mv` 覆盖前先备份（`file.bak-YYYYMMDD`）。
4. 事后双体检：
   - `md5sum` 两侧一致；
   - `python -c "open(p,encoding='utf-8').read()"` 能完整解码（UTF-8 OK）；
   - 关键词计数比对（如待替换路径残留计数应为 0）。

## 5. 恢复手段

- 损坏后不要尝试在 Windows 侧「再改回来」；从另一侧同 md5 副本 `scp` 回来即可（本次即如此恢复）。
- 恢复后重跑上面的双体检，再继续下一步替换。

## 6. 相关路径判据（案例附带结论）

本次误判过一次目录层级：任务目录是 `桌面/待处理文件夹/计算机/算法导论/`（四层），
不是 `待处理文件夹/算法导论/`。判据是**目标目录里已有该任务的既有产物**（原文 `.src.md`、`.pdf`、既有脚本），
看到这些就说明找对了；不要新建同名目录。该路径结论已单独记录在 memory space，此处不重复展开。

## 7. 参考

- 跨机大文件传输与全量 md5 验收的经验：`document 5d9b86a0-15a7-4082-a9cd-d5f3eea92db8`
  《双机课程库迁移与「零洞文件」故障诊断》。
- 受保护目录导致 tool 进程写不进去、需 UAC 提权的诊断与脚本流程：`document e1471ba1-1503-4003-b4de-a5d1ad89a3d3`
  《dsh-plugin-local-search 第五源 deepseekSearch 与 D:\80-系统 High IL 提权写入流程》。
- 本项目内这条教训已同步写入技能文件 `references/verification-discipline.md` §9。
