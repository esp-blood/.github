![esp-blood · ESP32-S3 · Xtensa](https://raw.githubusercontent.com/esp-blood/.github/main/profile/header.svg)

[Get started](https://github.com/esp-blood/esp-blood#run-your-first-program) · [v0.1.0-alpha](https://github.com/esp-blood/esp-blood/releases/tag/v0.1.0-alpha) · [Compatible versions](https://github.com/esp-blood/esp-blood/blob/v0.1.0-alpha/versions.lock) · [简体中文](https://github.com/esp-blood/.github/blob/main/profile/README.zh_CN.md)

**Write ESP32-S3 firmware in [Blood](https://github.com/anomalyco/blood).**
Boot a standalone program directly from flash or call Blood functions from an existing ESP-IDF project.
This source preview targets one Xtensa core (CPU0).

The seven `v0.1.0-alpha` tags contain 217 `.blood` files that GitHub’s language chart omits.
Read the [GPIO driver](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/esp-hal/esp32s3/gpio.blood),
[ROM image packer](https://github.com/esp-blood/esp-tools/blob/v0.1.0-alpha/commands/pack/image.blood)
or [Watcher UI](https://github.com/esp-blood/demos/blob/v0.1.0-alpha/examples/watcher-native/ui.blood).

## Run your first program in QEMU

On a Mac with Apple silicon, clone the `v0.1.0-alpha` tags of [esp-hal](https://github.com/esp-blood/esp-hal) and
[esp-tools](https://github.com/esp-blood/esp-tools) side by side. Check out the
`esp-tools` commit listed in [esp-hal/tools.rev](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/tools.rev).

Follow the [QEMU quick start](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/README.md#boot-a-console-program-in-qemu)
to build and boot the [console example](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/tests/rt/hello/main.blood).
Look for `ESP-BLOOD S3 OK` on UART0. You need neither a board nor ESP-IDF.
Keep this image in the emulator.

## On the SenseCAP Watcher

The standalone demo booted from flash on one standard Watcher. Tapping the red drop
played two notes, and turning the wheel changed the screen brightness.
The [hardware test record](https://github.com/esp-blood/demos/blob/v0.1.0-alpha/docs/watcher-validation.md#operator-check-after-the-tool-migration)
covers that unit only. Its PCB revision is unknown.

## Explore the repositories

| Repository | What you can do |
| --- | --- |
| [esp-blood](https://github.com/esp-blood/esp-blood) | Find compatible revisions for all six components |
| [esp-hal](https://github.com/esp-blood/esp-hal) | Trace startup from ROM to `blood_main` and use peripheral drivers |
| [esp-tools](https://github.com/esp-blood/esp-tools) | Build, inspect and run images with the `esp` command |
| [esp-pacs](https://github.com/esp-blood/esp-pacs) | Generate Blood constants from ESP32-S3 register maps |
| [esp-idf](https://github.com/esp-blood/esp-idf) | Link a Blood library into an ESP-IDF component with CMake |
| [esp-bsp](https://github.com/esp-blood/esp-bsp) | Reuse Watcher drivers for display, touch, audio and power |
| [demos](https://github.com/esp-blood/demos) | Explore the Watcher application and hardware diagnostics |

esp-blood is an independent project inspired by [esp-rs](https://github.com/esp-rs).
