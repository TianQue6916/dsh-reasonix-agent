---
id: "c65c31b4-9b68-436e-96a9-c2284387821b"
title: "Windows 音频端点关闭增强（Disable_SysFx）：MMDevices Properties 的 ACL/WOW64 双坑与可用写法（2026-11-18）"
description: "本机关闭内置扬声器 / 蓝牙 A2DP / 3.5mm 耳机三个播放端点的音频增强（SysFx）的完整过程：目标注册表值、Administrators 只有 SetValue 而无 CreateSubKey 导致「Requested registry access is not allowed」、32 位 PowerShell 被 WOW64 重定向到 WOW6432Node 的 rc=2、唯一可行写法（OpenBaseKey+Registry64+ReadWriteSubTree+SetValue）、备份与回滚、验证结果，以及 A2DP/HFP 平台上限与 Equalizer APO 后续方向。"
status: "active"
created_at: "2026-11-18T14:57:26.671Z"
updated_at: "2026-11-18T14:57:26.671Z"
content_hash: "d10995a6b8baae19a59d67015423e5a8a3f433a807b5dd370d9279a81eade1e3"
source_paths:
  - ".dsh/.learn/run/audio-optimize.ps1"
  - ".dsh/.learn/run/disable-sysfx3.ps1"
  - ".dsh/.learn/run/endpoint-{f6efbfd6-f7de-4e7d-a8db-088f89875e09}.reg"
  - ".dsh/.learn/run/endpoint-{4045b7ff-1110-428a-ae79-f0d760d1653f}.reg"
  - ".dsh/plans/session-0cf53d65-1096-4cd0-ab19-95acaca0f1a8.md"
session_ids:
  - "075d420b-f48c-4890-9793-ab18d8972943"
memory_body_ids:
  []
---

# Windows 音频端点关闭增强（Disable_SysFx）：ACL 与 WOW64 两个坑

2026-11-18，本机（Windows，非管理员会话起步）按用户要求「耳机和扬声器的设置都优化一下」，
先关掉 Nahimic 一侧，再把播放端点的系统效果栈（SysFx）全部禁用。命令能做的部分已完成并读回验证；
EQ 曲线部分因需要主观听感未做。以下为可复用结论。

## 1. 目标值

```
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\MMDevices\Audio\Render\{endpoint-guid}\Properties
  名称: {1da5d803-d492-4edd-8c23-e0c0ffee7f0e},5   ; PKEY_AudioEndpoint_Disable_SysFx
  类型: REG_DWORD
  数据: 1                                          ; 1 = 禁用增强，值不存在 = 未禁用
```

回滚即删除该值（或双击导出备份覆盖）：

```
reg delete "...\MMDevices\Audio\Render\{guid}\Properties" /v "{1da5d803-d492-4edd-8c23-e0c0ffee7f0e},5" /f
```

## 2. 端点枚举与状态位

`Render\{guid}` 下的 `DeviceState`：`1` = 活动，其余（`4`/`8`/`268435457`/`536870916`…）= 未插入 / 未呈现 / 带高位标志。
**未插入的端点同样可以预设 SysFx=1**（插上即生效），这是本次对 3.5mm 有线耳机做的事。

实际改动并验证的三个端点：

| 端点 | 形态 | 改后 SysFx |
|---|---|---|
| Senary Audio | Speakers（内置扬声器） | 1 |
| HUAWEI FreeBuds Pro 2 + | Headphones（蓝牙 A2DP 音乐） | 1 |
| Senary Audio | Headphones（3.5mm 有线，未插入，预设） | 1 |

**刻意不动**：`网易虚拟音频设备` / `Steam Streaming Speakers` / `ToDesk Virtual Audio`（虚拟设备，无效果栈）、
`HUAWEI FreeBuds Pro 2 + Hands-Free`（HFP 通话端点，保留原样）。`audiodg.exe` 的已加载 APO 列表在本机取不到（权限）。

## 3. 坑一：ACL 有 SetValue 但没有 CreateSubKey

`...\Render\{guid}\Properties` 及其父键的 ACL：

```
Owner = NT AUTHORITY\SYSTEM
NT SERVICE\Audiosrv              SetValue, CreateSubKey, CreateLink, Delete, ReadKey
NT SERVICE\AudioEndpointBuilder  同上
NT SERVICE\TrustedInstaller      FullControl
BUILTIN\Administrators           SetValue, ReadKey        ← 只有 SetValue
BUILTIN\Users                    QueryValues, SetValue（另有 CreateLink, ReadKey）
```

`Administrators` 有 `SetValue` 却**没有 `KEY_CREATE_SUB_KEY`**。而：

- `.NET` 的 `OpenSubKey(path, writable: true)`，
- PowerShell 的 `Set-ItemProperty`，

都要整组 `KEY_WRITE`（= `KEY_SET_VALUE` + `KEY_CREATE_SUB_KEY` + …），于是即便提权也一律报
`WRITE FAILED: Requested registry access is not allowed.` —— 这是**权限位粒度不匹配**，不是提权失败。
自查办法：看 ACE 里是否是 `SetValue`（细粒度）而不是 `FullControl` / `WriteKey`。

## 4. 坑二：32 位进程 + WOW64 重定向（假 rc=2）

改用 P/Invoke 直开 `RegOpenKeyEx(KEY_SET_VALUE)` 时返回 `rc=2`（ERROR_FILE_NOT_FOUND）。
原因：经 `Start-Process powershell.exe` 拉起的是 **32 位** PowerShell，`HKLM\SOFTWARE` 被 WOW64
重定向到 `HKLM\SOFTWARE\WOW6432Node`，那里没有 `MMDevices` 子树 —— 键「不存在」，不是没权限。

诊断线索：脚本里打印 `Is64BitProcess` / `Is64BitOS`；两者不一致即命中重定向。

## 5. 唯一可行的写法

```powershell
$base = [Microsoft.Win32.RegistryKey]::OpenBaseKey(
          [Microsoft.Win32.RegistryHive]::LocalMachine,
          [Microsoft.Win32.RegistryView]::Registry64)          # 显式 64 位视图，绕开重定向
$rk = $base.OpenSubKey($sub,
        [Microsoft.Win32.RegistryKeyPermissionCheck]::ReadWriteSubTree,
        [System.Security.AccessControl.RegistryRights]::SetValue)   # 只要 SetValue，不要 KEY_WRITE
$rk.SetValue('{1da5d803-d492-4edd-8c23-e0c0ffee7f0e},5', [int]1,
        [Microsoft.Win32.RegistryValueKind]::DWord)
$rk.Close()
```

要点：`RegistryView::Registry64` 解决重定向，`RegistryRights::SetValue` + `ReadWriteSubTree`
绕开缺失的 `KEY_CREATE_SUB_KEY`。`OpenBaseKey` 必须显式给 View，默认继承当前进程位数。

## 6. 操作顺序与验收

1. `reg export` 每个要动的 `Render\{guid}` 全键到 `C:\Users\27063\.dsh\.learn\run\endpoint-<guid>.reg`（含 Properties，约 73–80 KB/个），作为整体回滚点。
2. 以 UAC 提权运行写入脚本（本机共确认 4 次 UAC）。
3. **每次写完必须读回**打印 SysFx，并确认 `Audiosrv` / `AudioEndpointBuilder` 仍 `Running`。
4. 最终全量复验输出 Active endpoint 的 SysFx 状态表（见 §2 表格）。

先行脚本（含失败的两版，保留作对照）：
`disable-sysfx.ps1`（.NET 可写打开 → 失败）、`disable-sysfx2.ps1`（P/Invoke，32 位 → rc=2）、
`disable-sysfx3.ps1`（最终可行）、`audio-optimize.ps1`（批量三端点 + 读回）。

副作用：写入生效需重启音频服务，正在播放的声音会被掐断一次。

## 7. 与设置无关的两个真实上限

- **蓝牙 A2DP 端点格式只有 `48000Hz 2ch 16/16bit`**。耳机硬件支持 LDAC / L2HC，但 Windows 原生 A2DP
  只协商 SBC / AAC —— 平台能力上限，非配置问题。突破需换第三方 A2DP driver（付费 + 驱动层替换，
  失败会使蓝牙耳机整体不可用），不宜擅自动。
- **`...Hands-Free` 端点格式为 `16000Hz 1ch`**。任何应用打开麦克风（微信语音 / Teams / 会议）时，
  系统会把人声路径切到 HFP，音乐立刻变电话音质。这是 HFP 与 A2DP 不能同时占用链路的协议限制。

## 8. 后续与注意事项

- 增强（含 OEM limiter）被绕过后，满音量更易破音：建议音量压在 70% 以下。
- 2 单元设备上空间音效（Windows Sonic / Dolby 等 HRTF 处理）只会更虚，建议关闭。
- 蓝牙耳机自带 EQ 在华为智慧生活 App 内，比系统级更合适。
- 下一步方向（未执行，待用户确认）：**Equalizer APO 1.4.2 + Peace**，用 `Device:` 指令给扬声器与
  耳机各挂一条独立 EQ 链 —— 扬声器压低频防破音、蓝牙耳机补中频。EQ 数值属主观判断，
  助手只能给保守起点（<100Hz 高通、2–4kHz 微抬、~8kHz 削齿音），最终须用户试听后定。
