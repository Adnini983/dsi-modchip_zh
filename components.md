# DSi 改装芯片元件

改装芯片分为两类：专用型（purpose-built）与 DIY 型。

无论哪一种，都需要一台好用的表面贴装焊接台——例如可以参考
[Picofly 指南](https://gbatemp.net/download/a-definitive-picofly-install-guide.37968/)
了解可能需要哪些设备。不过 DSi 改装芯片的安装要稍微容易一些。

## 专用型改装芯片

专用型改装芯片采用“WiFi 转接板（interposer）”外形，可以直接插到 DSi 的
[WiFi 模块](https://dsibrew.org/wiki/WiFi_Module) 连接器上。

这些改装芯片目前仍处于原型阶段，尚未公开发售。

![专用型改装芯片的照片。它是一块约 3×6 厘米的小型 PCB。](img/modchip-photo-600px.jpg)

### 元件清单

你需要：

* 一块专用型改装芯片
* 一颗 Infineon IRFHS8342 MOSFET
* 细的绝缘铜线
* 极细的漆包线
* Kapton 胶带和胶水
* 一个 USB-UART 转换器

IRFHS8342 在不少电子元器件批发商处都能买到（如 Digikey、Farnell、Mouser、Arrow 等），
它与 Nintendo Switch 的 Picofly 改装芯片使用的是同一款 MOSFET。

## DIY 改装芯片

DIY 改装芯片使用现成的 Raspberry Pi RP2040 开发板。这类板子容易买到且便宜，但需要更多
的安装工作。

### 元件清单

你需要：

* 一块 Raspberry Pi RP2040 开发板。可接受的有：
  * Raspberry Pi Pico（**非 W、非 H 版本！**）
  * Adafruit ItsyBitsy RP2040
  * Seeed XIAO RP2040
  * WaveShare RP2040-Zero
  * WaveShare RP2040-Tiny
  * WaveShare RP2040-One
* 一颗 SPI 闪存芯片，要求如下：
  * 兼容 3.3V 供电
  * SPI 接口（即非 I2C、非并行接口），8 个引脚
  * 时钟频率至少 8 MHz
  * 容量至少 2 Mbit（128 KB），至多 128 Mbit（16 MB）
  * 封装比 SOIC/SOP 或 DIP 更小——TSSOP、MSOP、WSON、UDFN 都可以；
    BGA 或 WLCSP 大概太不实用。
* 一颗 Infineon IRFHS8342 MOSFET
* 细漆包线
* Kapton 胶带和胶水
* 一个 USB-UART 转换器
* 一个外部 SPI 闪存编程器

IRFHS8342 在不少电子元器件批发商处都能买到（如 Digikey、Farnell、Mouser、Arrow 等），
它与 Nintendo Switch 的 Picofly 改装芯片使用的是同一款 MOSFET。

两款不错的 SPI 闪存芯片是 Winbond W25Q80DVZPIG 和 Renesas AT25DF021A-XMHN-T。请注意这
只是两个随机建议；如果它们缺货，去找更便宜或更容易买到的型号可能更划算。使用 DS
（***不是*** DSi！）WiFi 模块里的 SPI EEPROM 也可以。DS 游戏卡带里的 SPI 芯片或许也能
用，但容量不一定够。

FTDI FT2232/FT4232 转接器可以同时充当 USB-UART 转换器和外部 SPI 闪存编程器。另一种选择
是使用*另一块* RP2040/Pico 开发板，并为其刷入同时提供 USB-UART 与 SPI 烧录功能的固件
（[示例](https://github.com/stacksmashing/pico-serprog)）。

## 下一步

继续阅读[编译并烧录改装芯片固件](./firmware.md)。
