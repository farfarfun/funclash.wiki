# 无桌面 Linux

[FunClash Wiki](https://github.com/farfarfun/funclash/wiki/Home) · [English](https://github.com/farfarfun/funclash/wiki/Headless-EN)

安装 Linux 桌面包。当 `DISPLAY` 和 `WAYLAND_DISPLAY` 都未设置时，FunClash 通过 Xvfb 运行。也可用 `--headless` 指定此模式。仅允许可信设备访问[网页面板](https://github.com/farfarfun/funclash/wiki/Panel)，请勿公开令牌。

DEB 和 RPM 声明了虚拟显示依赖。安装 DEB 时用 `sudo apt install ./funclash_*.deb` 解析依赖。使用 AppImage 时可在 Debian 或 Ubuntu 上先安装下列依赖。

```bash
sudo apt install xvfb xauth dbus util-linux libgtk-3-0 libgl1-mesa-dri libsecret-1-0 libayatana-appindicator3-1
```

以下用 `FunClash` 代指安装后的可执行文件，AppImage 用户替换为自己的文件路径。

```bash
FunClash --show-disclaimer
# 阅读并同意后首次启动，以后无需重复确认
FunClash --headless --accept-disclaimer
# 另一个终端查看完整面板链接
FunClash --panel-url
```

默认端口为 `8818`。在另一台电脑上把输出链接中的 `127.0.0.1` 换成服务器 IP，保留
`#token=…`，使用新版 Chrome/Edge 打开，并按需放行服务器防火墙的 TCP 8818。
面板和局域网默认开启仅针对首次配置。升级保留原来的开关状态。可通过以下命令修改已保存的设置。

```bash
# 先停止正在运行的 FunClash，再修改设置并退出
FunClash --panel --allow-lan --panel-port 8818 --panel-url
FunClash --no-allow-lan --panel-url
FunClash --no-panel --panel-url
```

`--data-dir /绝对路径` 可指定独立数据目录，启动和查询链接时须使用同一用户、同一路径。
无界面模式不注册桌面自启动、托盘、快捷键或桌面系统代理。通过面板配置代理端口或 TUN。
如需 TUN，建议使用支持 systemd 的 DEB/RPM 安装，先在终端按启动日志提示执行 `sudo "/安装目录/FunClashHelperService" install`，
再从面板开启，避免不可见的权限确认窗口。

需要开机运行时，可创建 `/etc/systemd/system/funclash.service`，将下面的用户名和绝对路径替换为实际值。
先以同一用户、同一数据目录完成上述首次启动确认。

```ini
[Unit]
Description=FunClash Web panel host
After=network-online.target
Wants=network-online.target

[Service]
User=your-user
ExecStart=/absolute/path/FunClash --headless --data-dir /home/your-user/.local/share/funclash-server
Restart=on-failure
KillMode=mixed
TimeoutStopSec=20

[Install]
WantedBy=multi-user.target
```

然后执行 `sudo systemctl daemon-reload` 和 `sudo systemctl enable --now funclash`。
用 `journalctl -u funclash` 查看启动日志，用 `sudo systemctl stop funclash` 停止。
安装后需要手动启用这个服务。
