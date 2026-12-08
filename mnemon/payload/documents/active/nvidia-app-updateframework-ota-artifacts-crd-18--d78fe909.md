---
id: "d78fe909-8b5b-4cd7-b9f1-442a168ccb20"
title: "NVIDIA App UpdateFramework 清理边界：删 ota-artifacts\\crd 与 18:01 驱动安装错误 -505413605 的归因（2026-11-11）"
description: "2026-11-11 本机清理 NVIDIA App UpdateFramework\\ota-artifacts\\crd（7.81 GB）后，用户在 18:01 触发安装并出现 -505413605；本文记录证据链、日志判读（0x80070426 为良性）、未能定位的 UI 错误，以及「已下载待安装」状态不可删的安全清理判据与恢复路径。承接 C 盘审计 doc ad6d091a 与 NVIDIA/火绒更新风暴 doc 96f54f75。"
status: "active"
created_at: "2026-11-11T10:37:36.221Z"
updated_at: "2026-11-11T10:37:36.221Z"
content_hash: "f6ebc5cac891d3f29be7f214b0c85401541d7317cbb452b0aa0c08bc039f663f"
source_paths:
  []
session_ids:
  - "a36166dc-f3bd-4151-9101-99eeb8270c28"
memory_body_ids:
  []
---

# NVIDIA App UpdateFramework 清理边界（2026-11-11）

## 结论摘要

- 17:57 删除 `C:\ProgramData\NVIDIA Corporation\NVIDIA App\UpdateFramework\ota-artifacts\crd`（crd 7,814.4 MB → 0，保留 nvapp 884 MB，C 盘可用 53 G）后，`nvidia-smi` 仍正常，驱动版本仍是 **616.92**；删除动作本身没有破坏已安装的驱动。
- 但用户在 18:01 触发 NVIDIA App 安装，18:03 UI 报 **-505413605**。时间相关性（17:57 删 → 18:01:10 安装会话开始 → 18:03 报错）指向「删掉了待安装的驱动包」：`crd\post-processing` 在 18:01 被重建为**空目录**，源包（约 843 MB 的 .exe）已不存在。
- 该 UI 错误**无法从安装日志定位**：`LOG.setup.exe.log` 里 `ota-artifacts.crd` 命中 0 次，说明这次安装会话根本没走到驱动包阶段；日志中 `Installation is successful` 指的是 NVIDIA App 自身组件段。

## 证据与日志判读

| 观察 | 数据 | 结论 |
|---|---|---|
| 删除量 | crd 7,814.4 MB；`post-processing` 6,253.9 MB + 两个哈希目录 756.6 / 803.9 MB | 删的是下载缓存，不是已安装组件 |
| 删除后驱动 | `NVIDIA GeForce RTX 5070 Laptop GPU, 616.92, 8151 MiB` | 现有驱动未受影响 |
| 安装会话起点 | 日志行 45844 起，`2026-Nov-11 18:01:10 Logging init OK` | 18:01 有一次真实安装尝试 |
| 唯一 ERROR | `23.652 ERROR [NVServiceAction] COM error: 0x80070426 - 服务尚未启动`, 上下文为 `stopFrameViewSdkService` / `stopFvSvcService` | **良性**：FvSvc 本为 `Stopped / Manual`，停一个没跑的服务报错不致命 |
| 收尾 | `24.860 Installation is successful. No need to persist final status.` | 只覆盖 App 组件段，不等于驱动装成功 |
| 驱动包痕迹 | grep `crd` = 0 命中 | 驱动安装步骤未进日志，-505413605 属 UI/客户端层错误 |

安装会话在日志中还有 9 个分段起点（45844 / 46144 / 46147 / 49220 / 53163 行等），整份日志 53,565 行且为累积文件，判读「今天这一段」必须按行号截取，不能看文件头时间（文件首行是 2026-May-31）。

## 安全清理判据（下次删 ota-artifacts 之前）

1. 看 `NVIDIA App\UpdateFramework\status\crd`：mtime 新 + 存在 pending 记录 ⇒ **「已下载待安装」，不可删**。
2. 看 `NVIDIA App\Installer\Logs\` 最近一次会话是否仍在进行（日志尾行是否 `Installation is successful` 之后无新会话）。
3. 看 `ota-artifacts\crd\post-processing` 是否有实体内容；空目录或只有骨架说明包已被消费/删除。
4. 只删确认无人认领的缓存；`nvapp`（884 MB）保留，删除收益与风险不对称。
5. **教训**：mtime 只能证明「下载完成」，不能证明「没有待安装任务」；用户随时可能点「重试/安装」，因此删缓存前应显式向用户确认该更新不再需要（用户原话：可以清理，但一定要确认没用了才清理）。

## 恢复路径

- **A（推荐）**：NVIDIA App 点「重试」重新下载约 843 MB 后再装；装前临时退出火绒（社区里 -505413605 常与杀软隔离驱动签名/内核组件相关）。
- **B**：nvidia.cn 手动下 RTX 5070 Laptop / Win11 / Studio 621.14，管理员运行 + 自定义安装 + 清洁安装。
- **C**：保持 616.92 不升级 —— 现驱动正常，621.14 自 12:00 下载后从未装成功。

## 相关既有记录

- `ad6d091a-eaaf-4b78-8754-117b96d23c74`：C 盘空间审计与可回收项（含 `ota-artifacts\grd` 3769 MB 等 OTA 清理实测）。
- `96f54f75-ad5e-41cf-8f8e-fdd23ac7d168`：2026-11-11 jsonWriter=off 验证，其中记录了 12:00 前后 NVIDIA/火绒更新风暴导致的 I/O 假象。
