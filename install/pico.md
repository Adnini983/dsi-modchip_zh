# 改装芯片焊接指南：Raspberry Pico

## 准备工作

在以下两种方案中*任选其一*：

* 断开主机上的 WiFi 模块，并且在安装 Pico 期间***绝对不要***重新接上。将你的 SPI 闪存芯片
  连接到 RP2040 板子上对应的引脚。
* 从主机的 WiFi 模块上拆下 SPI EEPROM，换成本指南所用的那一颗。

> [!IMPORTANT]
> 选择第二种方案时，务必确认你的 SPI 闪存芯片与 WiFi 模块上那颗的引脚定义完全一致！

然后执行以下操作：

1. 从绝缘线轴上剪下两段 5 cm 长的绝缘导线
2. 剥去两根导线两端的绝缘层
3. 将其中一根导线的一端焊到 Pico 的 `GP21` 引脚
4. 将*另一根导线*的一端焊到 Pico 上*最靠近 GP21* 的 `GND` 引脚
   * 为了获得更好的效果，可以把这两根导线按双绞线/“螺旋”方式绞在一起，但注意不要搞混
     哪根是哪根。
5. 将 `GP0` 引脚和一个地引脚连接到你的 USB-UART 转换器。

## 焊接 Pico

按下表将各引脚连接到 DSi 或 DSi XL 主板上的测试点。这里请使用普通的绝缘导线。

> [!WARNING]
> ***注意***：表中的引脚号是逻辑引脚号（即 GP*xx* 编号），***不是***物理引脚号！

| Pico | SPI 闪存 | DSi 主板 | DSi XL 主板 | 说明 |
|:---- |:--------- |:-------- |:----------- |:------- |
| 3V3  | VDD / VCC | V33 / V3 | TP13        | 电源   |
| GND  | VSS / GND | GND      | TP5         | 地  |
| 3V3  | #WP       | *(N/A)*  | *(N/A)*     | 写保护 |
| 28   | SCLK      | SCK / SK | TP73        | SPI 时钟 |
| 27   | COPI / MOSI | MOSI   | TP69        | SPI 主设备→从设备数据 |
| 7    | nCS       | CS2 / C2 | TP79        | SPI 片选（CS） |
| 22   |           | RESET / RST | TP85     | DSi 复位 |
| 0    |           | *(N/A)*  | *(N/A)*     | UART TX，接 USB-UART 适配器 |

## 下一步

返回[焊接 glitch 控制 MOSFET](../install.md#焊接-glitch-控制-mosfet)。

在完成参数训练、并确认改装芯片漏洞按预期工作之后，你也可以选择按
[Picofly 指南中的做法](https://gbatemp.net/download/a-definitive-picofly-install-guide.37968/)
把 Raspberry Pico 裁剪到更小。
