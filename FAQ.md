# 常见问题

[FunClash Wiki](https://github.com/farfarfun/funclash/wiki/Home) · [English](https://github.com/farfarfun/funclash/wiki/FAQ-EN)

## 配置无法应用

先查看最早出现的具体错误。遇到 `unknown field "mport"` 时，升级到最新版并重新应用订阅。FunClash 兼容 Hysteria 和 Hysteria2 的旧 `mport` 字段，同时存在 `ports` 时优先使用它。其他字段报错请核对节点类型和字段名。

遇到地理数据库错误时，检查自定义文件和 `geodata-mode` 设置。FunClash v1.1.3 起随附的 FunRoute 可以直接读取内置 `GEOIP.metadb`。请先备份自定义数据。

## 启动后没有流量

确认已选中配置和代理组中的节点。桌面端检查应用是否遵循系统代理，Android 检查 VPN 授权。用 **最近请求** 检查匹配的规则。延迟测试只反映测试地址的结果。

## 网页面板打不开

先在主机上复制完整链接打开，再检查面板的局域网开关、主机地址和防火墙。面板和 FunRoute 外部控制器使用不同的访问设置。升级后无需为了面板放开外部控制器的跨域访问。

## 如何反馈

在 [Issues](https://github.com/farfarfun/funclash/issues) 提供系统、架构、应用版本、复现步骤和第一条错误。删除订阅地址、服务器地址、密钥、令牌等敏感信息。
