# OpenWrt 25.12 for Cudy TR3600 v1（纯净精简版 + 全套 kmods）

为 **Cudy TR3600 v1**（联发科 MT7987B + MT7990 Wi-Fi 7，双 2.5G 网口，512MB RAM / 256MB NAND）定制的 OpenWrt 25.12 云编译仓库（Fork 自 `zhang121000/tr3600-build`）。

> 本分支定位为**接近 OpenWrt 官方的纯净精简底包**：应用层保持精简（当前适合做哑 AP / VXLAN AP），底层提前内置未来转主路由所需的全部常用 `kmod-*` 驱动，并通过 `CONFIG_ALL_KMODS=y` 自动归档全套配套内核模块至 GitHub Releases，后续无需因缺少内核模块而重新编译固件。

---

## 本仓库相对上游的修改清单

### 1. `config.seed`（精简应用 + 预置主路由内核驱动 + 全套 kmods）
- **精简应用层（官方风格）**：
  - 移除了原仓库预装的重型应用：PassWall（`xray-core`、`sing-box`、`chinadns-ng`、`haproxy` 等）、`adblock`、`ddns`、`openvpn`、`ksmbd-server`、`upnp`、`wol`、`ttyd` 等，以及仅用于 ARM64 Mac 本地编译的 `CONFIG_GOLANG_EXTERNAL_BOOTSTRAP_ROOT="/usr/local/go"`。
  - 保留中文 LuCI 界面（`luci`、`luci-ssl`、`luci-theme-bootstrap`、`luci-i18n-base-zh-cn`）、轻量排错工具（`ethtool`、`curl`、`ca-certificates`、`openssh-sftp-server`）。
- **新增 VXLAN 全套支持**：
  - 内置 `kmod-vxlan`、`vxlan`、`luci-proto-vxlan`（用于无线 AP 跨三层二层透传 / 桥接主路由）。
- **预置未来转主路由常用内核模块（仅驱动，不启用不占内存）**：
  - **透明代理 / 隧道底层**：`kmod-tun`、`kmod-nft-tproxy`、`kmod-nft-socket`、`kmod-nft-nat`、`kmod-inet-diag`、`kmod-netlink-diag`
  - **VPN 底层**：`kmod-wireguard`（OpenVPN 复用 `kmod-tun`）
  - **USB 3.0 存储与文件共享底层**：`kmod-usb3`、`kmod-usb-storage`、`kmod-usb-storage-uas`、`kmod-fs-ext4`、`kmod-fs-vfat`、`kmod-fs-exfat`、`kmod-fs-ntfs3`、`kmod-fs-ksmbd`
  - **硬件风扇与 QoS 流控底层**：`kmod-hwmon-pwmfan`、`kmod-sched-cake`、`kmod-ifb`
- **开启 `CONFIG_ALL_KMODS=y`**：
  - 将与本次固件内核校验码完全匹配的所有内核模块单独编为 `.apk` 离线包（**不打入固件本体，不占闪存/内存**），方便日后随时按需安装冷门驱动。

### 2. `.github/workflows/build.yml`（修复源报错 + 磁盘清理 + 自动发 Release）
- **移除失效第三方源**：删去了原 workflow 中会导致拉取失败和路由器 `apk update` 报 404 的 `passwall` / `passwall_packages` feeds，保持 100% 纯净的 OpenWrt 25.12 官方源。
- **移除预置 geodata**：不再往固件里写入约 15MB 的 `geosite.dat` / `geoip.dat`（保持精简；日后按需下载）。
- **增加编译前磁盘清理**：清理 GitHub Actions runner 冗余目录（`/usr/share/dotnet`、`/opt/ghc`、`android`、`boost` 等），避免开启 `CONFIG_ALL_KMODS=y` 后磁盘空间不足。
- **采用官方 `IGNORE_ERRORS=m` 编译策略**：防止个别非必需 `=m` 可选模块失败中断主固件构建（核心 `=y` 固件与镜像出错仍会正常报错终止）。
- **自动打包并发布 GitHub Release**：除保留 30 天 Artifacts 外，新增 `permissions: contents: write`，自动将 `*sysupgrade.bin`、`sha256sums`、`profiles.json` 及 **`tr3600-v1-kmods.tar.gz`** / `tr3600-v1-target-packages.tar.gz` 永久发布到 [Releases](https://github.com/DXG2066/tr3600-build/releases)。

### 3. 保留的原仓库核心内容
- **`patches/0001-mediatek-add-support-for-Cudy-TR3600-v1.patch`**：Cudy TR3600 v1 设备树、分区与 PWM 风扇温控支持。
- **`patches/0002-tr3600-eee-workaround.patch`**：为 `phy1`（WAN RTL8221B）与 `phy15`（LAN 内置 PHY）添加 `eee-broken-100tx;`、`eee-broken-1000t;`，彻底修复 100M/1G 链路下大包丢包问题（参考 [openwrt/openwrt#25996](https://github.com/openwrt/openwrt/pull/25996)）。
- **`files/etc/config/network`**：保留原仓库预置的默认管理地址 **`192.168.2.1/24`**（避开光猫 `192.168.1.1`）。
- **`skill/`**：保留原仓库的实战排障记录与脚本作为参考。

---

## 云编译与下载

1. 进入仓库 **Actions** → 选择 **`Build OpenWrt 25.12 for Cudy TR3600 v1`** → 点击 **Run workflow** 手动触发（约 45–60 分钟）。
2. 编译完成后，前往 [Releases](https://github.com/DXG2066/tr3600-build/releases) 下载：
   - `*sysupgrade.bin`：刷机升级包
   - `tr3600-v1-kmods.tar.gz`：与该版本内核完全匹配的全套 `kmod-*.apk`

---

## 刷机与后续使用

### 首次从原厂固件刷入
1. 从 [Cudy 官方下载中心](https://www.cudy.com/zh-cn/pages/download-center/tr3600-1-0) 下载 `Develop_files_for_TR3600.zip`，解压出**中间固件**（Intermediate firmware）。
2. 原厂后台 `192.168.10.1` → 固件升级 → 刷入中间固件。
3. 中间固件后台 `192.168.1.1` → 系统 → 备份与升级 → 上传本仓库的 `*sysupgrade.bin`，**取消勾选"保留配置"** 刷入。
4. 重启后默认管理地址为 **`http://192.168.2.1`**（用户 `root`，无密码；Wi-Fi 默认关闭，按需在后台启用）。

### 后续安装软件与离线 `kmods`
- 本固件基于 OpenWrt 25.12，使用 **`apk`** 包管理器：
  ```sh
  apk update
  apk add <软件包名>
  ```
- 若未来需要安装未预置的冷门内核模块，从对应版本 Release 下载 `tr3600-v1-kmods.tar.gz`，将所需 `kmod-*.apk` 上传至路由器 `/tmp` 后执行：
  ```sh
  apk add --allow-untrusted /tmp/kmod-xxx.apk
  ```

---

## 致谢与免责声明

- 上游构建仓库：[zhang121000/tr3600-build](https://github.com/zhang121000/tr3600-build)
- 设备支持补丁：[openwrt/openwrt#24596](https://github.com/openwrt/openwrt/pull/24596)
- EEE 修复参考：[openwrt/openwrt#25996](https://github.com/openwrt/openwrt/pull/25996)

> 刷机有风险，请务必在首次刷机前备份原厂分区（尤其是含无线校准数据的 `Factory` 分区）。
