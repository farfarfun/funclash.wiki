# 安装与升级

[FunClash Wiki](https://github.com/farfarfun/funclash/wiki/Home) · [English](https://github.com/farfarfun/funclash/wiki/Install-EN)

从 [GitHub Releases](https://github.com/farfarfun/funclash/releases/latest) 获取最新版本，或打开
[官网](https://farfarfun.github.io/packages/funclash/#download)，它会自动为你的设备选好安装包。

| 平台 | 安装包 | 说明 |
| --- | --- | --- |
| Android | `arm64-v8a`、`armeabi-v7a`、`x86_64` 三种 APK | 绝大多数手机选 `arm64-v8a`。 |
| Windows 10 及以上 | 安装版（`.exe`）或便携版（`.zip`），分 x64 与 ARM64 | 骁龙等 ARM 架构笔记本选 ARM64。 |
| macOS 12 及以上 | Apple Silicon 与 Intel 两种 DMG | 也可以通过 Homebrew 安装。 |
| Linux | `.deb`、`.rpm` 和 AppImage，分 x64 与 ARM64 | `.deb` 也可以通过下方的 APT 源安装。托盘依赖见下方说明。 |

## 升级和校验

升级前可在 **工具 → 备份与恢复** 保存本地备份。旧版 Android 应用包名为 `com.farfarfun.funclash.dev` 时，需要先在旧应用备份，安装新版后恢复数据。

下载同一发行版的 `SHA256SUMS`。Linux 使用 `sha256sum 文件名`，macOS 使用 `shasum -a 256 文件名`，Windows PowerShell 使用 `Get-FileHash 文件名 -Algorithm SHA256`。逐位对照相应文件名的散列值，若不匹配请重新下载。

## Homebrew（macOS）

```bash
brew tap farfarfun/packages https://github.com/farfarfun/packages
brew trust farfarfun/packages
brew install funclash
```

保留完整的 tap 地址。Homebrew 6 及以上版本安装前请先确认并信任该来源。

## APT（Debian 与 Ubuntu）

```bash
curl -fsSL https://farfarfun.github.io/packages/farfarfun.gpg \
  | sudo tee /usr/share/keyrings/farfarfun.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/farfarfun.gpg] https://farfarfun.github.io/packages/deb stable main" \
  | sudo tee /etc/apt/sources.list.d/farfarfun.list
sudo apt update && sudo apt install funclash
```

软件源由 [farfarfun/packages](https://github.com/farfarfun/packages) 维护。运行 `apt-cache madison funclash` 查看可用版本。

## Linux 托盘图标

`.deb` 安装包会自动安装所需依赖。使用 AppImage 或 `.rpm` 时，需要先安装 AyatanaAppIndicator 库，托盘图标才能显示。

```bash
sudo apt-get install libayatana-appindicator3-1   # Debian 与 Ubuntu
sudo dnf install libayatana-appindicator-gtk3     # Fedora
```
