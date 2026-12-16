# Installation and upgrades

[FunClash Wiki](https://github.com/farfarfun/funclash/wiki/Home-EN) · [简体中文](https://github.com/farfarfun/funclash/wiki/Install)

Get the latest build from [GitHub Releases](https://github.com/farfarfun/funclash/releases/latest), or open the
[website](https://farfarfun.github.io/packages/funclash/#download), which picks the right file for your device.

| Platform | Packages | Notes |
| --- | --- | --- |
| Android | APK for `arm64-v8a`, `armeabi-v7a` and `x86_64` | Most phones use `arm64-v8a`. |
| Windows 10 and later | Installer (`.exe`) or portable `.zip`, for x64 and ARM64 | Pick ARM64 on Snapdragon and other ARM laptops. |
| macOS 12 and later | DMG for Apple Silicon and Intel | Also on Homebrew. |
| Linux | `.deb`, `.rpm` and AppImage, for x64 and ARM64 | The `.deb` is also on the APT source below. See the tray note too. |

## Upgrade and verify

Back up data in **Tools → Backup and restore**. Users of the older Android package `com.farfarfun.funclash.dev` need to back up in the old app and restore after installing this one.

Download `SHA256SUMS` from the same release. Run `sha256sum FILE` on Linux, `shasum -a 256 FILE` on macOS or `Get-FileHash FILE -Algorithm SHA256` in Windows PowerShell. Compare the result with the entry for your file. Download the file again if the values differ.

## Homebrew (macOS)

```bash
brew tap farfarfun/packages https://github.com/farfarfun/packages
brew trust farfarfun/packages
brew install funclash
```

Keep the full tap URL. Review and trust the tap before installing with Homebrew 6 or later.

## APT (Debian and Ubuntu)

```bash
curl -fsSL https://farfarfun.github.io/packages/farfarfun.gpg \
  | sudo tee /usr/share/keyrings/farfarfun.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/farfarfun.gpg] https://farfarfun.github.io/packages/deb stable main" \
  | sudo tee /etc/apt/sources.list.d/farfarfun.list
sudo apt update && sudo apt install funclash
```

[farfarfun/packages](https://github.com/farfarfun/packages) maintains both channels. Run `apt-cache madison funclash` to see available versions.

## Linux tray icon

The `.deb` package installs its own dependencies. With the AppImage or the `.rpm`, install the AyatanaAppIndicator
library to display the tray icon.

```bash
sudo apt-get install libayatana-appindicator3-1   # Debian and Ubuntu
sudo dnf install libayatana-appindicator-gtk3     # Fedora
```
