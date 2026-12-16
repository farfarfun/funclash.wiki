# Build from source

[FunClash Wiki](https://github.com/farfarfun/funclash/wiki/Home-EN) · [简体中文](https://github.com/farfarfun/funclash/wiki/Build)

You need [Flutter](https://docs.flutter.dev/get-started/install) 3.47 (release builds use 3.47.6) and
[Rust](https://rustup.rs/) installed through rustup. Each platform builds on its own
host, except Android, which builds anywhere.

Android builds also require the Android NDK and Cargo NDK. Install the Rust targets for the packaged ABIs.

```bash
rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android
cargo install cargo-ndk --version 4.1.2 --locked
```

```bash
git clone https://github.com/farfarfun/funclash.git
cd funclash
flutter pub get
dart tool/setup.dart android   # or windows, macos, linux
```

Packages land in `dist/`. Cargo fetches the FunRoute revision pinned in `core/Cargo.toml` and compiles it during the Flutter build.

| Platform | Also needed |
| --- | --- |
| Android | Android SDK with the NDK. Add `--arch arm64` to build a single ABI. |
| Windows | GCC (MinGW-w64) for the core and [Inno Setup](https://jrsoftware.org/isinfo.php) 6 for the installer. |
| macOS | Xcode and Node.js. The script installs `appdmg` through npm. |
| Linux | Debian or Ubuntu. The script installs the build packages with apt and downloads `appimagetool`. |

Run `dart tool/setup.dart --help` for the remaining options, such as `--targets` to build only some package formats.

The [release workflow](https://github.com/farfarfun/funclash/blob/master/.github/workflows/build.yaml) pins Flutter and the NDK. [Cargo.toml](https://github.com/farfarfun/funclash/blob/master/core/Cargo.toml) and [Cargo.lock](https://github.com/farfarfun/funclash/blob/master/core/Cargo.lock) select the embedded FunRoute version.
