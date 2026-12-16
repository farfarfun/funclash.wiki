# Profiles and daily use

[FunClash Wiki](https://github.com/farfarfun/funclash/wiki/Home-EN) · [简体中文](https://github.com/farfarfun/funclash/wiki/Profiles)

## Import and switch

In **Profiles → Add profile**, paste a subscription URL or pick a file from a trusted source. Select the card to apply it. Use refresh to update subscriptions. A progress bar shows the used fraction when the subscription reports a quota. Tap its source icon for details.

## Routing modes

- **Rule** follows the active profile's routing rules.
- **Global** uses the global group to test a selected route.
- **Direct** connects directly to the destination.

On desktop, System proxy covers apps that honor the OS proxy settings. TUN can capture other traffic where supported. Use **Tools → Backup and restore** to save data locally or to WebDAV. Keep backups and subscription links private.

## External actions

**Import a profile from a link.** Opening a link in this form imports the subscription into FunClash. The `clashmeta://`
and `funclash://` schemes work the same way.

```text
clash://install-config?url=<URL-encoded subscription link>
```

**Automate on Android.** Tasker, MacroDroid and similar apps can start, stop or toggle the proxy by starting an
activity with the corresponding action.

```text
com.farfarfun.funclash.action.START
com.farfarfun.funclash.action.STOP
com.farfarfun.funclash.action.TOGGLE
```

From a computer, the same works over adb.

```bash
adb shell am start -a com.farfarfun.funclash.action.TOGGLE
```
