![esp-blood · ESP32-S3 · Xtensa](https://raw.githubusercontent.com/esp-blood/.github/main/profile/header.svg)

[快速开始](https://github.com/esp-blood/esp-blood/blob/main/README.zh_CN.md#运行第一个程序) · [v0.1.0-alpha](https://github.com/esp-blood/esp-blood/releases/tag/v0.1.0-alpha) · [兼容版本](https://github.com/esp-blood/esp-blood/blob/v0.1.0-alpha/versions.lock) · [English](https://github.com/esp-blood/.github/blob/main/profile/README.md)

**用 [Blood](https://github.com/anomalyco/blood) 编写 ESP32-S3 固件。**
你可以让程序直接从 Flash 独立启动，也可以在现有的 ESP-IDF 项目中调用 Blood 函数。
本次源码预览版仅使用一个 Xtensa 核心（CPU0）。

七个仓库的 `v0.1.0-alpha` 标签共包含 217 个 `.blood` 文件，GitHub 的语言统计尚未计入这些文件。
可以直接阅读 [GPIO 驱动](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/esp-hal/esp32s3/gpio.blood)、
[ROM 镜像打包工具](https://github.com/esp-blood/esp-tools/blob/v0.1.0-alpha/commands/pack/image.blood)
和 [Watcher 界面](https://github.com/esp-blood/demos/blob/v0.1.0-alpha/examples/watcher-native/ui.blood) 的 Blood 源码。

## 在 QEMU 中运行第一个程序

在搭载 Apple 芯片的 Mac 上，将 [esp-hal](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/README.zh_CN.md)
和 [esp-tools](https://github.com/esp-blood/esp-tools/blob/main/README.zh_CN.md) 的 `v0.1.0-alpha` 标签克隆到同一父目录下。
将 `esp-tools` 切换到 [esp-hal/tools.rev](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/tools.rev) 指定的提交。

按照 [QEMU 入门指南](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/README.zh_CN.md#在-qemu-中启动串口程序)
构建并启动[串口示例](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/tests/rt/hello/main.blood)，
查看 UART0 是否输出 `ESP-BLOOD S3 OK`。全程无需开发板，也无需安装 ESP-IDF。
此镜像仅供模拟器使用。

## 在 SenseCAP Watcher 上的实测结果

独立示例程序在一台标准版 Watcher 上从 Flash 成功启动。轻触屏幕上的红色水滴会响起两个音符，
转动滚轮可以调节屏幕亮度。[硬件测试记录](https://github.com/esp-blood/demos/blob/v0.1.0-alpha/docs/watcher-validation.md#operator-check-after-the-tool-migration)
仅涵盖这台设备，其 PCB 版本未知。

## 浏览仓库

| 仓库 | 用途 |
| --- | --- |
| [esp-blood](https://github.com/esp-blood/esp-blood/blob/main/README.zh_CN.md) | 查找六个组件相互兼容的版本 |
| [esp-hal](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/README.zh_CN.md) | 追踪从 ROM 到 `blood_main` 的启动流程，使用外设驱动 |
| [esp-tools](https://github.com/esp-blood/esp-tools/blob/main/README.zh_CN.md) | 用 `esp` 命令构建、检查和运行镜像 |
| [esp-pacs](https://github.com/esp-blood/esp-pacs/blob/main/README.zh_CN.md) | 根据 ESP32-S3 寄存器映射生成 Blood 常量 |
| [esp-idf](https://github.com/esp-blood/esp-idf/blob/main/README.zh_CN.md) | 通过 CMake 将 Blood 库链接到 ESP-IDF 组件 |
| [esp-bsp](https://github.com/esp-blood/esp-bsp/blob/main/README.zh_CN.md) | 复用 Watcher 的显示、触控、音频和电源驱动 |
| [demos](https://github.com/esp-blood/demos/blob/main/README.zh_CN.md) | 查看 Watcher 应用示例和硬件诊断程序 |

esp-blood 是一个受 [esp-rs](https://github.com/esp-rs) 启发的独立项目。
