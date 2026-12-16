# Headless Linux

[FunClash Wiki](https://github.com/farfarfun/funclash/wiki/Home-EN) · [简体中文](https://github.com/farfarfun/funclash/wiki/Headless)

Install the Linux desktop package. When neither `DISPLAY` nor `WAYLAND_DISPLAY` is set, FunClash uses Xvfb. Pass `--headless` to force this mode. Limit [panel access](https://github.com/farfarfun/funclash/wiki/Panel-EN) to trusted devices and keep tokens private.

DEB and RPM packages declare the virtual display dependencies. Install a DEB with `sudo apt install ./funclash_*.deb`. For AppImage on Debian or Ubuntu, install the packages below.

```bash
sudo apt install xvfb xauth dbus util-linux libgtk-3-0 libgl1-mesa-dri libsecret-1-0 libayatana-appindicator3-1
```

Replace `FunClash` below with the installed executable or AppImage path.

```bash
FunClash --show-disclaimer
# Run once after reading and accepting the terms
FunClash --headless --accept-disclaimer
# In another terminal, print the full panel link
FunClash --panel-url
```

The default port is `8818`. Replace `127.0.0.1` in the printed link with the server IP, retain `#token=…`, and
open it in current Chrome/Edge. Allow TCP 8818 through the host firewall as needed. Panel and LAN defaults apply
only to fresh settings. Upgrades preserve your choices. Stop FunClash before changing saved settings from the CLI.

```bash
FunClash --panel --allow-lan --panel-port 8818 --panel-url
FunClash --no-allow-lan --panel-url
FunClash --no-panel --panel-url
```

Use `--data-dir /absolute/path` for a separate data directory. Startup and link commands must use the same user
and path. Headless mode omits desktop autostart, tray, hotkeys and desktop system proxy integration. Configure proxy
ports or TUN through the panel. For TUN, use a DEB/RPM installation with systemd and follow the startup log's instruction to run
`sudo "/installation/path/FunClashHelperService" install` in a terminal, avoiding an invisible authorization dialog.

For startup at boot, create `/etc/systemd/system/funclash.service`, replacing the user and paths below. First complete
consent using that same user and data directory.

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

Run `sudo systemctl daemon-reload` and `sudo systemctl enable --now funclash`. Read logs with
`journalctl -u funclash`. Stop it with `sudo systemctl stop funclash`. Packages do not enable this service automatically.
