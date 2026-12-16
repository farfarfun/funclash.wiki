# 从源码构建

[FunClash Wiki](https://github.com/farfarfun/funclash/wiki/Home) · [English](https://github.com/farfarfun/funclash/wiki/Build-EN)

需要 [Flutter](https://docs.flutter.dev/get-started/install) 3.47（正式版构建使用 3.47.6），
以及通过 rustup 安装的 [Rust](https://rustup.rs/)。桌面端需要在对应系统上构建，Android 在任意系统上都能构建。

Android 构建还需要 Android NDK、Cargo NDK 和对应架构的 Rust 目标。

```bash
rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android
cargo install cargo-ndk --version 4.1.2 --locked
```

```bash
git clone https://github.com/farfarfun/funclash.git
cd funclash
flutter pub get
dart tool/setup.dart android   # 或 windows、macos、linux
```

安装包输出到 `dist/`。Cargo 从上游获取 `core/Cargo.toml` 指定的 FunRoute 版本，Flutter 构建时一并编译。

| 平台 | 额外依赖 |
| --- | --- |
| Android | 带 NDK 的 Android SDK。加上 `--arch arm64` 可以只构建单个 ABI。 |
| Windows | 编译内核用的 GCC（MinGW-w64），以及打包安装程序用的 [Inno Setup](https://jrsoftware.org/isinfo.php) 6。 |
| macOS | Xcode 与 Node.js。脚本会通过 npm 安装 `appdmg`。 |
| Linux | Debian 或 Ubuntu。脚本会用 apt 安装构建所需的软件包，并下载 `appimagetool`。 |

其余选项可以运行 `dart tool/setup.dart --help` 查看，例如用 `--targets` 只构建部分安装包格式。

[发布工作流](https://github.com/farfarfun/funclash/blob/master/.github/workflows/build.yaml) 固定 Flutter 和 NDK 版本。客户端通过 [Cargo.toml](https://github.com/farfarfun/funclash/blob/master/core/Cargo.toml) 和 [Cargo.lock](https://github.com/farfarfun/funclash/blob/master/core/Cargo.lock) 锁定 FunRoute，无需单独安装内核。
