# Troubleshooting

[FunClash Wiki](https://github.com/farfarfun/funclash/wiki/Home-EN) · [简体中文](https://github.com/farfarfun/funclash/wiki/FAQ)

## A profile fails to apply

Check the first specific error. For `unknown field "mport"`, update and reapply the profile. FunClash accepts the legacy Hysteria and Hysteria2 field and prefers `ports` when both are present. Check the node type and spelling for other field errors.

For database errors, check custom files and `geodata-mode`. FunClash v1.1.3 and later can read the bundled `GEOIP.metadb` directly. Back up custom data before replacing files.

## No traffic after starting

Check the active profile and selected node. Verify the desktop app honors the system proxy or that Android has granted VPN permission. Inspect **Recent requests** to see matching rules. A delay test measures only its test URL.

## The panel does not open

Try the full copied link on the host first. Check LAN access, host address and firewall settings. The panel and FunRoute controller have separate access controls. Keep the controller's origin restrictions in place when using the panel.

## Reporting an issue

Include the OS, architecture, app version, reproduction steps and first error in [Issues](https://github.com/farfarfun/funclash/issues). Remove subscription URLs, server addresses, keys and tokens.
