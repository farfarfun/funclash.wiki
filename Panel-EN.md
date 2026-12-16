# Web panel

[FunClash Wiki](https://github.com/farfarfun/funclash/wiki/Home-EN) · [简体中文](https://github.com/farfarfun/funclash/wiki/Panel)

Control a running Windows, macOS or Linux client in a browser. Starting or stopping the service and changing profiles or proxies affect the desktop host. Closing the browser leaves the host running.

## Connect

1. Open **Tools → General → Remote panel**. Fresh installs enable the panel and LAN access. Updates preserve saved choices.
2. Use **Copy link**. Open the complete URL in Chrome or Edge with WebAssembly support. Desktop releases include the web assets.
3. From another device, allow LAN access in the panel settings. Replace `127.0.0.1` with the host's LAN address and keep the port and `#token=…`. The default panel port is `8818`.
4. Restrict access to trusted networks. Turn off LAN access for local use.

**Anyone with the link can control FunClash on the host.** Keep the full link out of logs, screenshots and bug reports. **Replace link** revokes the previous token and disconnects active panels.

## Shared data and reconnecting

The panel uses the host's profiles, selections and settings. To route another device's traffic through the host, configure that device separately using the proxy port shown in the desktop app. The panel port is for management.

The browser uses a 680 × 580 logical canvas and scales it down for smaller windows. The host handles the tray, shortcuts and system proxy. After upgrading, restart the host and refresh the browser. Retry installation in panel settings if needed. Copy the full link again for a new browser session.

See [Headless Linux](https://github.com/farfarfun/funclash/wiki/Headless-EN) for server deployment.
