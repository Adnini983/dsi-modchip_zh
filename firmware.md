# DSi 改装芯片固件

拿到改装芯片元件之后，下一步是编译并烧录改装芯片的固件。

## 前置要求

* [Raspberry Pico SDK](https://www.raspberrypi.com/documentation/microcontrollers/c_sdk.html)

## 操作步骤

1. 获取[改装芯片固件](https://github.com/dsi-modchip/firmware)的源代码。
2. 在终端中运行以下命令：
  ```
  cd rp2040
  mkdir build
  cd build
  cmake .. -DPICO_BOARD=<YOUR_MODCHIP_BOARD_TYPE_HERE> -DCMAKE_BUILD_TYPE=RelWithDebInfo
  make -j$(nproc)
  ```
  根据你在上一步获得的改装芯片硬件，将 `<YOUR_MODCHIP_BOARD_TYPE_HERE>` 替换为以下之一：
  * `haxboard_r2`：专用型改装芯片的原型。
  * `pico`
  * `seeed_xiao`
  * `waveshare_rp2040_one`
  * `waveshare_rp2040_zero`
  * `waveshare_rp2040_tiny`
  * `adafruit_itsybitsy_rp2040`
3. **按住 BOOT 键的同时**，把改装芯片插入电脑的 USB 端口。
4. 上传固件：可以将生成的 `dsihaxfw.uf2` 文件复制到 RP2040 的虚拟 U 盘，或运行以下命令：
   `picotool load -f -v -x dsihaxfw.uf2`。

## 下一步

继续阅读[编译并烧录 payload](./payload.md)。
