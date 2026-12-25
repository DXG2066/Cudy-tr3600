---
name: cudy-tr3600-openwrt
description: 为 Cudy TR3600 v1 编译、刷入、配置与排查纯净精简版 OpenWrt 25.12 固件的完整工作流。涵盖 GitHub Actions 云编译（精简应用 + 预置主路由 kmod + CONFIG_ALL_KMODS + 自动 Release）、RTL8221B EEE 丢包修复、PWM 风扇温控、apk 离线 kmods 安装、VXLAN AP 桥接配置与故障排查。当用户提到 Cudy TR3600、tr3600-build、OpenWrt 25.12 固件编译、VXLAN AP、WAN 口大包丢包或离线装 kmod 时使用。
---

# Cudy TR3600 v1 — OpenWrt 25.12 精简底包工作流

本仓库（`DXG2066/tr3600-build`）维护 **Cudy TR3600 v1** 的纯净官方风格 OpenWrt 25.12 固件：当前做轻量哑 AP / VXLAN AP，同时预置未来转主路由的常用内核模块，并通过 `CONFIG_ALL_KMODS=y` 永久归档全套配套 `kmod-*.apk`。

## 硬件与固件基线

- **SoC / 无线**：MediaTek MT7987B（双核 A53, `mediatek/filogic`）+ MT7990（BE3600 Wi-Fi 7）
- **内存 / 闪存**：512MB DDR4 / 256MB SPI-NAND（双槽位 U-Boot）
- **网口**：`eth0` = WAN（外置 RTL8221B 2.5G PHY），`eth1` = LAN（内置 2.5G PHY）
- **外设**：USB 3.0、PWM 温控风扇（`kmod-hwmon-pwmfan` + DTS 四档温控曲线）、Reset 孔 + 模式滑钮
- **包管理器**：`apk`（OpenWrt 25.12 已弃用 `opkg`）
- **预置管理 IP**：`192.168.2.1/24`（见 `files/etc/config/network`，避开光猫 `192.168.1.1`）

## 核心设计约束（修改前必读）

1. **绝不删除 EEE 修复补丁**：`patches/0002-tr3600-eee-workaround.patch` 在 `phy1` 和 `phy15` 下禁用 `100tx`/`1000t` EEE，防止 100M/1G 链路大包 50%~100% 丢包（上游参考 `openwrt/openwrt#25996`）。
2. **绝不删除风扇驱动**：必须保留 `CONFIG_PACKAGE_kmod-hwmon-pwmfan=y`。
3. **保持纯净官方源**：不要在 `.github/workflows/build.yml` 中加回已失效的 `passwall` / `passwall_packages` feeds，避免 `apk update` 报 404 及云编译失败。
4. **应用层精简、底层驱动齐全**：不要预装 Go/Rust 重型插件（如 PassWall/xray/sing-box，且勿加入 ARM64 Mac 专用的 `CONFIG_GOLANG_EXTERNAL_BOOTSTRAP_ROOT`）；保留 VXLAN（`kmod-vxlan`/`vxlan`/`luci-proto-vxlan`）及主路由常用 `kmod-*`（`tun`/`nft-tproxy`/`nft-socket`/`nft-nat`/`inet-diag`/`netlink-diag`/`wireguard`/`usb3`/`usb-storage`/`uas`/`fs-ext4/vfat/exfat/ntfs3/ksmbd`/`sched-cake`/`ifb`）。
5. **保持 `CONFIG_ALL_KMODS=y` 与 `IGNORE_ERRORS=m`**：自编译内核哈希与官方源不匹配，必须产出并随 GitHub Release 永久保存 `tr3600-v1-kmods.tar.gz`，且编译前需清理 Actions 磁盘空间。

## 阶段一：云编译（GitHub Actions）

- 修改 `config.seed` 或 `.github/workflows/build.yml` 时，确保文件使用 **LF 换行符**。
- 推送涉及 `.github/workflows/` 的改动需要 `gh` 具备 `workflow` 权限：
  ```powershell
  gh auth refresh -h github.com -s workflow; gh auth setup-git
  ```
- 触发并监控构建（约 45–60 分钟）：
  ```powershell
  gh workflow run build.yml -R DXG2066/tr3600-build --ref main
  gh run list -R DXG2066/tr3600-build -L 3
  ```
- 产物自动发布至 `https://github.com/DXG2066/tr3600-build/releases`：`*sysupgrade.bin`、`sha256sums`、`profiles.json`、`tr3600-v1-kmods.tar.gz`。

## 阶段二：刷机

1. **首次从原厂刷入**：从 Cudy 官网下载 `Develop_files_for_TR3600.zip`，原厂后台 `192.168.10.1` 刷入中间固件 → 中间固件 `192.168.1.1` 刷入 `*sysupgrade.bin`（**取消保留配置**）。刷机前备份原厂分区（尤其 `Factory` 无线校准分区）。
2. **已有 OpenWrt/Kwrt 升级**：系统 → 备份与升级 → 上传 `*sysupgrade.bin`（跨分支切换务必取消保留配置）。
3. 重启后访问 `http://192.168.2.1`（`root`，无密码；Wi-Fi 默认关闭，2.4G 建议信道 6、5G 建议信道 36 + 80MHz）。

## 阶段三：软件安装与离线 `kmods`

- 安装普通用户态软件（直接走 OpenWrt 25.12 官方源）：
  ```sh
  apk update && apk add <pkg>
  ```
- 若未来需要安装未预置的冷门内核模块，从对应 Release 的 `tr3600-v1-kmods.tar.gz` 解压对应 `kmod-*.apk` 传至 `/tmp`：
  ```sh
  apk add --allow-untrusted /tmp/kmod-xxx.apk
  ```

## 阶段四：常见排查与测试

- **WAN 口大包丢包复测**（确认 EEE 修复生效）：
  ```dos
  ping <上级网关> -f -l 1372 -n 50
  ping <上级网关> -f -l 1472 -n 50
  ```
- **验证 VXLAN 与风扇驱动**：
  ```sh
  apk info | grep -E "vxlan|pwmfan"
  lsmod | grep -E "vxlan|pwm_fan"
  ```
- **失联恢复**：长按 Reset 10 秒恢复出厂，回到预置 `192.168.2.1`。

## 参考资料（原仓库留存）

- `skill/reference/pitfalls.md` — TR3600 实战踩坑记录（EEE Bug、LAN 网段变更风险等）
- `skill/reference/runtime-openclash.md` / `runtime-singbox.md` — 未来转主路由时的代理运行时方案
- `skill/reference/incident-postmortem.md` — 修改生产代理配置前的操作纪律
- `skill/scripts/` — 本地 Docker 编译、自动刷机及运行时切换参考脚本
