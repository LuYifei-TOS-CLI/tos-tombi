# tombi for TerraMaster TOS

在终端运行 tombi，统一整理备份脚本和服务的 TOML 配置文件。上游开发者为 tombi-toml，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-tombi/releases)

```sh
tombi format --offline ./backup.toml
```

示例离线格式化指定的 TOML 配置文件。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/tombi-toml/tombi/releases/tag/v1.11.3) · [对应版本源码](https://github.com/tombi-toml/tombi/tree/v1.11.3)
