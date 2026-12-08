---
id: "e9331142-8747-4854-9986-7c7c86ebd06f"
title: "天阙 Linux 机（Ubuntu 26.04 / GNOME Wayland / Intel UHD）Sunshine 部署与虚拟扩展屏方案判定（2026-11-07）"
description: "Linux 天阙机 100.79.96.82 的 Sunshine 落地方案：探测到的系统事实（GNOME 50 Wayland、仅 Intel Comet Lake UHD、HDMI-A-1 空置、CONFIG_DRM_LOAD_EDID_FIRMWARE=y）、为何 wlr 抓屏不可用必须走 KMS+CAP_SYS_ADMIN、VAAPI 编码、用 drm.edid_firmware+video= 内核参数造扩展屏 vs evdi 的取舍、ghfast.top 镜像下载、脚本清单与 sudo 密码卡点。"
status: "active"
created_at: "2026-11-07T07:56:16.742Z"
updated_at: "2026-11-07T07:56:16.742Z"
content_hash: "f0e575d4b7a4d7d054929b72ea1bbbf131eca4c643f40016ec3bf8eda7a6037b"
source_paths:
  []
session_ids:
  - "caea9fce-ee45-46d6-a931-9a2ba74f2f33"
memory_body_ids:
  []
---

# 天阙 Linux 机 Sunshine 部署与虚拟扩展屏方案判定（2026-11-07）

目标：在这台 Linux 机上复刻 Windows 侧「Moonlight 连上去看到一块**扩展**屏、而非镜像」的体验。
相关 Windows 侧已有结论见 `e4cc6b3f-b290-482f-a2b8-fa383a82cae9`（usbmmidd 换轨）与 `84cfe2b6-3f3c-4679-b7d7-774bb08e2508`（EDID 锁死判定、Sunshine/Moonlight 落地）。**Linux 侧机制完全不同，不要套用 Windows 的 IDD 驱动思路。**

## 一、探测事实（决定方案的全部依据）

| 项 | 实测值 |
|---|---|
| 主机 | `tianque`，Ubuntu 26.04.1 LTS（Resolute Raccoon），内核 7.0.0-42-generic |
| SSH | `tianque` → 100.79.96.82（Tailscale）；`tianque-lan` → 192.168.0.106（网线直连备份） |
| 桌面会话 | `XDG_SESSION_TYPE=wayland`，`XDG_CURRENT_DESKTOP=ubuntu:GNOME`，GNOME Shell 50.1 |
| GPU | 仅 `00:02.0 Intel Comet Lake UHD Graphics [8086:9bca]`，**无独显** |
| DRM connectors | `card1-eDP-1 connected`（唯一使用中的笔记本屏）、`HDMI-A-1 disconnected`、`DP-1/DP-2 disconnected` |
| 内核 EDID 注入 | `CONFIG_DRM_LOAD_EDID_FIRMWARE=y`（可加载） |
| 仓库 | `evdi-dkms 1.14.15+dfsg-0ubuntu1` 在 universe 可装；无 sunshine 包 |
| sudo | `sudo: interactive authentication is required`（需密码，非 NOPASSWD） |
| 网络 | github.com 主站不可达；`ghfast.top` / `gh-proxy.com` / `ghproxy.net` 均 200 |

注意：登录 SSH 时 `XDG_SESSION_TYPE=tty`、`XDG_CURRENT_DESKTOP` 为空是**正常的**，不代表无桌面——必须从图形会话进程的 `/proc/<pid>/environ`（如 gnome-shell 11958）读真值。

## 二、方案判定

1. **抓屏只能走 KMS**。GNOME（mutter）不是 wlroots，Sunshine 的 `wlr` 抓屏方法对其无效；KMS 捕获需要 `setcap cap_sys_admin+p <sunshine 真实路径>`，且加完后**必须重新登录**，否则旧进程仍持旧 capability 集合。
2. **编码器是 VAAPI**，不是 NVENC（无 NVIDIA 卡）。Windows 侧「NVIDIA 要带 CUDA 编译」的坑在这里不适用。
3. **不要用 Flatpak**：官方文档明确 `Flatpak does not support KMS capture`。用官方 release 的发行版包。
4. **造扩展屏有两条路，优先级不同**：
   - **首选：伪造 EDID 注入内核**。给空置的 `HDMI-A-1` 喂假 EDID，内核即认为接了显示器，`xrandr`/DRM 层多出一个可用 output，是真扩展。改 `/etc/default/grub` 追加 `drm.edid_firmware=HDMI-A-1:edid/1920x1080.bin video=HDMI-A-1:1920x1080@60e`，`update-grub` 后重启。**不装内核模块**，因为 `CONFIG_DRM_LOAD_EDID_FIRMWARE=y` 且 `rd/` 固件机制自带 `edid/1920x1080.bin`。
   - **兜底：evdi**。`evdi-dkms` 走 DKMS，内核升级自动重建。代价是 Ubuntu 仓库只给内核模块 + `libevdi1`/`libevdi-dev`，**还需 userspace daemon 调 `evdi_add_device`** 才能造出 connector，工作量明显更大，所以放在第二位。
5. **GNOME Wayland 是最麻烦的一档**：没有 compositor 级虚拟输出接口（对照 Hyprland 的 `hyprctl output create headless`、KDE 的 `krfb-virtualmonitor` 都不可用）。因此 EDID 注入 / evdi 是仅有的两条路。
6. 若只要求串流现有桌面（镜像即可），连虚拟屏都不用造，第 1 步做完直接可用——**这是排除故障变量的第一道验收**。

## 三、已放到目标机的文件

目录 `~/sunshine-setup/`（远端，非工作区）：

| 文件 | 作用 |
|---|---|
| `sunshine.deb` | `2026.914.233613-1+ubuntu26.04_amd64`，经 `ghfast.top` 镜像下载（主站不可达） |
| `1-install.sh` | `dpkg -i` → `setcap cap_sys_admin+p` → 写 `capture = kms` / `encoder = vaapi` → `systemctl --user enable --now sunshine` → 打印服务状态、监听端口、最近 25 行日志 |
| `2-vdisplay.sh` | 备份 grub → 写入上述两条内核参数 → `update-grub` |
| `2-rollback.sh` | 撤销上面两个内核参数 |

对应的 deb 关键依赖已核对：`libdrm2 / libgbm1 / libva2 / libva-drm2 / libpipewire-0.3-0t64 / libwayland-client0 / libqt6*`，Ubuntu 26.04 均有对应包。

## 四、执行顺序（不要打乱）

1. `bash ~/sunshine-setup/1-install.sh`（问一次 sudo 密码）。
2. 验收镜像串流：`systemctl --user is-active sunshine` 为 `active`，47984/47989/47990 在听，浏览器开 `https://localhost:47990` 设账号密码，Moonlight 连上。
3. **镜像跑通之后**再 `bash ~/sunshine-setup/2-vdisplay.sh && sudo reboot`。
4. 重启后 `cat /sys/class/drm/card1-HDMI-A-1/status` 应为 `connected`，再按新 output 调整 Sunshine `output_name`。

先做完 1、3 再一起做 2 的坏处：KMS 捕获本身出问题时无法区分是抓屏错还是 GRUB 参数错。

## 五、卡点

- **sudo 需要密码**，SSH 会话无法代输；所有写系统目录的步骤必须用户在目标机上执行或提供密码。
- 远端若 sudo 走 `-S` 交互，脚本需自行 `sudo -v` 先热身，否则中途超时。
- 尚未取得重启后的实测结论（`HDMI-A-1` 是否变 `connected`、Sunshine 是否识别到第二个 output）。
