---
id: "4332a08c-0a39-4df3-a4f4-a8c5e34ae065"
title: "EDID 伪造虚拟屏实施记录：Sunshine 抓取 HDMI-A-1 打通（Ubuntu 26.04 / Comet Lake，2026-11-08）"
description: "承接 e9331142 的方案判定，记录无显示器 Linux 机上用 drm.edid_firmware + 自生成 128 字节 EDID 造出虚拟屏并被 GNOME/Sunshine 接受的实测结果：DTD byte4 位域写反导致 384x1080 的 bug、mutter/内核验证命令、output_name 使 connector ID 110→128、Sunshine 先于图形会话启动的时序缺陷、ssh 里起 GUI 程序需 systemd-run --user、Comet Lake 仅 H.264 的限制与剩余两步。"
status: "active"
created_at: "2026-11-08T04:35:25.601Z"
updated_at: "2026-11-08T04:35:25.601Z"
content_hash: "3e32ba221a427cdb32fc469d6e0de68c46ffb5a6d9d4bb8f6ed637fd83e25606"
source_paths:
  - "_edid/gen_edid.py"
session_ids:
  - "7fe4a972-6acf-4aad-a75a-9ed06f551899"
memory_body_ids:
  []
---

# EDID 伪造虚拟屏：从方案到实测打通（2026-11-08）

承接 `e9331142-8747-4854-9986-7c7c86ebd06f`（同一台天阙机的方案判定）。那份文档回答"选哪条路"；本篇记录"做出来了没有、怎么验的、踩了什么坑"。物理目标：这台笔记本（Ubuntu 26.04 / GNOME 50 Wayland / Intel Comet Lake UHD，SSH `100.79.96.82`）平时**没插外接显示器**，要让 Moonlight 连上来看到一块**扩展**屏而非镜像。

## 一、最终生效方案（已实测通过）

内核参数（`/etc/default/grub` 的 `GRUB_CMDLINE_LINUX_DEFAULT` 追加）：

```
drm.edid_firmware=HDMI-A-1:edid/sunshine-1080p.bin
video=HDMI-A-1:1920x1080@60e
```

- EDID 二进制放 `/lib/firmware/edid/sunshine-1080p.bin`（128 字节，`scp` 上去后 md5 校验：`309eb4c8bf492ada56a32a51484a50af`）。
- 生成器在 Windows 侧 `_edid/gen_edid.py`，支持 1920x1080 / 2560x1440 / 1280x720 三档，输出带 checksum 自检。

生效证据链（三条，缺一不可）：

```
dmesg            -> [drm] forcing HDMI-A-1 connector on     # 物理没插线，内核硬把口点亮
/sys/class/drm/card1-HDMI-A-1/status -> connected
/sys/class/drm/card1-HDMI-A-1/modes  -> 1920x1080
mutter (DBus ListMonitors) -> ('HDMI-1','SJN','Sunshine VD','SUNSHINE-0001')
                              1920x1080@60.000 is-current=true is-preferred=true is-builtin=false
                              display-name: 'SJN 100"'
```

也就是说：128 个字节被内核解析后，mutter 把它当成一台真实显示器接进了图形会话，连制造商 `SJN`、型号 `Sunshine VD`、序列号 `SUNSHINE-0001` 都原样呈现。当时物理上没有任何显示器。

## 二、核心坑：DTD 第 4 字节位域写反 → 384x1080

第一次重启后 `modes` 只给到 **384x1080**（不是 1920x1080）。原因不是内核，是生成器：

```
VESA 规范：bit 7-4 = H active 的高 4 位；bit 3-0 = H blanking 的高 4 位
错误写法：byte4 = (hblank >> 4) << 4 | (hactive >> 4)   # 写反了
正确结果：byte4 = 0x71  (hactive=1920 -> high=7, hblank=280 -> high=1)
          byte7 = 0x40
```

内核读到 `hactive_high = 1`，于是 `0x180 = 384`。**内核只是忠实解析我给的字节**，错在生成端。修正后回读：H active=1920 blanking=280 total=2200，V active=1080 blanking=45 total=1125，60.00 Hz，checksum ok —— 重启即得 1920x1080。

教训：EDID 排错时先回读自己生成的字段，而不是怀疑内核解析。

## 三、Sunshine 侧：让抓取落到虚拟屏上

`sunshine.conf` 定型三行：

```
capture = kms
encoder = vaapi
output_name = HDMI-A-1
```

`output_name` 是判定抓哪块屏的唯一可靠依据，日志里的 **connector ID** 随之改变：

```
之前：Found connector ID [110]     -> eDP-1（笔记本内屏）
之后：Found connector ID [128]     -> HDMI-A-1（虚拟屏）
```

配合日志 `Screencasting with KMS` / `Found monitor for DRM screencasting` / `Found H.264 encoder: h264_vaapi [vaapi]`，端口 47984 / 47989 / 47990 全部 LISTEN，即链路就绪。

编码器限制：`hevc_vaapi` 报

```
Error: [hevc_vaapi] No usable encoding entrypoint found for profile VAProfileHEVCMain (17).
```

Comet Lake 的 VAAPI 只给到 H.264，这是硬件能力而非配置错误，用 H.264 即可。

## 四、开机时序缺陷：Sunshine 早于图形会话

重启后若停在 GDM 登录界面，Sunshine 会先起来，此时**四个编码器全部失败，连 software 也不例外**：

```
Error: Failed to drop CAP_SYS_ADMIN / Error: Failed to gain CAP_SYS_ADMIN
Trying encoder [vaapi] -> failed, [nvenc] -> failed, [vulkan] -> failed, [software] -> failed
Fatal: Unable to find display or encoder during startup.
```

判断要点：`software` 也失败说明不是编码器候选的问题，而是拿不到显示资源/会话上下文 —— 此时是 `gdm-greeter` 的 gnome-shell + Xwayland 占着 `/dev/dri/card1`。

`app-dev.lizardbyte.app.Sunshine.service` 里已有 `ExecStartPre=/bin/sleep 5`、`After=graphical-session.target ...`、`WantedBy=graphical-session.target`，**仍不够**。实操绕法（已验证）：登录桌面后

```bash
systemctl --user restart app-dev.lizardbyte.app.Sunshine.service
```

随即 connector ID、KMS 抓取、h264_vaapi 全部恢复正常。待做（尚未验证）：改为 `WantedBy=default.target` + 自定义 `ExecStartPost` 轮询 `/sys/class/drm/card1-HDMI-A-1/status` 为 connected 后再启动。

另外 GDM 登录必须物理键盘，SSH 无法代办——这是链路里唯一不可远程化的一步。

## 五、坑：SSH 里启动 GUI 程序

在 SSH 会话里 `setsid google-chrome ...` 直接失败：

```
Authorization required, but no authorization protocol specified
ERROR:ui/ozone/platform/x11/ozone_platform_x11.cc] Missing X server or $DISPLAY
```

根因：SSH 会话拿不到 `XAUTHORITY`。可用做法是交给 user manager 代起，从而正确继承 `WAYLAND_DISPLAY` 与 `DBUS_SESSION_BUS_ADDRESS`：

```bash
systemd-run --user --unit=sunshine-web google-chrome \
  --new-window --ignore-certificate-errors "https://localhost:47990/"
```

（`--ignore-certificate-errors` 只因 Sunshine Web UI 是自签证书；仅本机 localhost 使用，无风险。）

## 六、剩余两步（都要人操作）

1. 打开 `https://192.168.0.106:47990`（局域网；Tailscale 为 `100.79.96.82`）设 Web UI 用户名密码 —— 该密码也用于 Moonlight 首次配对的 PIN 验证。
2. 平板 Moonlight 添加主机 `192.168.0.106` → 输入 PIN → 连上后看 GNOME 显示设置应为**两块屏并排**，而非复制。若仍是复制，取 `sunshine.log` 中 `Desktop resolution` 行定位。
