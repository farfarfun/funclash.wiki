# 配置与日常使用

[FunClash Wiki](https://github.com/farfarfun/funclash/wiki/Home) · [English](https://github.com/farfarfun/funclash/wiki/Profiles-EN)

## 导入和切换

打开 **配置 → 添加配置**，粘贴订阅链接或选择文件。仅导入可信来源的配置。点击配置卡片应用，更新订阅时可在配置页使用刷新按钮。订阅提供流量额度时，进度条显示已用比例，点击来源图标可查看详情。

## 选择出站模式

- **规则** 根据配置中的规则选择代理组或直连，适合日常使用。
- **全局** 使用全局策略组，便于临时检查指定节点。
- **直连** 直接访问目标，便于对比网络状态。

桌面上的系统代理适用于遵循系统代理设置的应用。需要接管其他流量时，可根据平台和权限启用虚拟网卡。使用 **工具 → 备份与恢复** 将配置保存到本地或 WebDAV。请妥善保管备份和订阅链接。

## 外部调用

**通过链接导入配置。** 打开下面格式的链接，即可把订阅导入 FunClash。`clashmeta://` 和 `funclash://` 开头的链接同样可用。

```text
clash://install-config?url=<经过 URL 编码的订阅链接>
```

**Android 自动化。** Tasker、MacroDroid 等应用可以用下面的 Action 启动 Activity，来控制代理。

```text
com.farfarfun.funclash.action.START
com.farfarfun.funclash.action.STOP
com.farfarfun.funclash.action.TOGGLE
```

在电脑上也可以通过 adb 触发。

```bash
adb shell am start -a com.farfarfun.funclash.action.TOGGLE
```
