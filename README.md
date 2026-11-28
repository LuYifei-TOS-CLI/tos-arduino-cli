# arduino-cli for TerraMaster TOS

在终端运行 arduino-cli 管理 Arduino 开发板和库，并编译草图。上游开发者为 Arduino SA，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）和 `SHA256SUMS`，核对摘要后在应用中心手动安装，也可从应用中心卸载。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-arduino-cli/releases)

```sh
arduino-cli sketch new BlinkDemo
```

开发板识别依赖设备权限。编译需要先安装对应的平台工具链，后续可通过 CLI 另外下载。

## 上游与许可证

安装包使用 soarpkgs 固定清单的上游 Linux 可执行文件，并附有许可证。 [上游项目](https://github.com/arduino/arduino-cli) · [对应版本源码](https://github.com/arduino/arduino-cli/tree/v1.6.0) · [源码归档](https://github.com/arduino/arduino-cli/archive/refs/tags/v1.6.0.tar.gz)
