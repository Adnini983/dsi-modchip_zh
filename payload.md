# DSi 改装芯片 payload

烧录好固件之后，下一步是编译并烧录漏洞 payload。

## 前置要求

* GCC ARM 工具链（GNU 或 Linaro 的 `arm-none-eabi-gcc`、devkitARM、Wonderful 的
  `toolchain-gcc-arm-none-eabi` 等）
* 本机 C 编译器
* Meson
* Python 3
* Make
* 使用专用型改装芯片时：`dfu-util` 或其他 DFU 烧录工具
* 使用 DIY 改装芯片时：`flashrom` 及外部编程器（例如 FTDI FT2232 适配器，或使用
  [pico-serprog](https://github.com/stacksmashing/pico-serprog) 的 Pico）。

## 操作步骤

### 编译

1. 获取[漏洞 payload](https://github.com/dsi-modchip/payload) 的源代码
  * 使用递归克隆，因为需要其中的子模块
2. 运行 `make`

### 烧录——专用型改装芯片

如果你使用 `dfu-util`：直接运行 `make dfu`。

如果你没有 `dfu-util`：进入漏洞 payload 源码目录下的 `build` 目录，里面应该有一个名为
`payload.bin` 的文件。用你选择的 DFU 烧录程序烧录这个文件。

### 烧录——DIY 改装芯片

使用 DIY 改装芯片时，有两种方案：
* 使用外部 SPI 闪存编程器，配合 `flashrom`。
* 使用其他程序操作外部 SPI 闪存编程器。这部分需要你自己摸索。

第一种方案：连接好外部编程器后，运行以下命令：
`FLASHROM_PRGM=<flashrom programmer setting> make flash`。
其中 `<flashrom programmer setting>` 该填什么，请查阅
[flashrom 文档](https://www.flashrom.org/)，也许还可以看看他们的
[旧 wiki](https://wiki.flashrom.org/Flashrom)。这取决于你使用的外部编程器。
* 在 Linux 下使用 FTDI 转接器时，填：
  `FLASHROM_PRGM=ft2232_spi:type=<model>,port=<interface>`。`<model>` 为
  `2232H`、`4232H`、`232H` 等；`<interface>` 为 `/dev/ttyUSBx`（x 取某个值）。
* 在 Linux 下使用 pico-serprog 时，填：
  `FLASHROM_PRGM=serprog:dev=/dev/ttyACMx:115200`（x 取某个值）。

> [!TIP]
> 计划提供一种直接通过改装芯片上的 RP2040 烧录 SPI 存储器的方法。届时这一步将变得和
> 专用型改装芯片一样简单。

## 下一步

继续阅读[安装改装芯片](./install.md)。
