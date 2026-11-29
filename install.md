# DSi 改装芯片安装

如果你已正确完成前面各章，现在一切就绪，可以开始在主机上安装改装芯片了。

> [!CAUTION]
> ***警告***：你即将进入危险区域。焊接事故可能让主机永久变砖。后果自负。

## 焊接

### 拆开主机

请参照 iFixit 指南（[DSi](https://www.ifixit.com/Guide/Nintendo+DSi+Motherboard+Replacement/3748)、
[DSi XL](https://www.ifixit.com/Guide/Nintendo+DSi+XL+Motherboard+Replacement/3248)）。

### 在主机上焊接改装芯片

请参照与你的改装芯片对应的指南：

* [专用型改装芯片](./install/haxboard.md)
* [Raspberry Pico](./install/pico.md)
* [Adafruit ItsyBitsy RP2040](./install/itsybitsy.md)
* [Seeed XIAO RP2040](./install/xiao.md)
* [WaveShare RP2040-Zero/One/Tiny](./install/waveshare.md)

### 焊接 glitch 控制 MOSFET

> [!CAUTION]
> 这是整个过程中最困难的部分。务必格外小心，电烙铁温度不要调得太高，否则你的主机*一定*
> 会变砖。

使用以下引脚对应关系：

| 专用型改装芯片 | Pico | ItsyBitsy | XIAO | WaveShare | 说明 |
|:--------------------- |:---- |:--------- |:---- |:--------- |:------- |
| HAX                   | GP21 | GP25      | GP7  | GP14      | 连接到 glitch MOSFET 的栅极 |

> [!TIP]
> 这里请使用显微镜。你多半会需要一台。

1. 在主板上找到主 SoC 的去耦电容。
2. 将 IRFHS8342 MOSFET 放在这些去耦电容附近，**倒扣**放置（也就是金属焊盘/触点朝上）。
   用胶水把 MOSFET 固定住，但金属触点必须保持裸露在空气中！
3. 用极细的漆包线，将*一颗* **1V2** 去耦电容的正极连接到 MOSFET 的漏极（D）
   （参见 [带引脚图的 MOSFET 数据手册](https://www.infineon.com/dgdl/Infineon-IRFHS8342-DataSheet-v01_01-EN.pdf?fileId=5546d462533600a401535623992e1f5f)）。
> [!WARNING]
> 当细漆包线跨过其他带有裸露导电表面的元件（例如测试点、未覆盖阻焊的通孔或其他电容）
> 时，请先在这颗障碍元件上贴 Kapton 胶带，再焊接导线。这样能确保不会产生危险的短路。
4. 将*同一颗去耦电容*的负极连接到 MOSFET 的源极（S）。使用极细的漆包线。
5. 从 MOSFET 的源极（S）引出一段约一到两厘米长的漆包线，把线头卷成螺旋状。
6. 在螺旋状线头上滴焊锡，将其填满。
7. 将改装芯片/RP2040 的地（GND）连接到刚才做好的焊锡点上。
   * 使用 DIY 改装芯片时，请选用尽可能靠近 HAX 引脚的地引脚。
8. 用胶水固定焊锡点。
9. 重复步骤 5..8，但这次从 MOSFET 的栅极（G）出发，连接到改装芯片的 HAX 引脚。
10. 用 Kapton 胶带把全部结构覆盖起来作为保护。

> [!TIP]
> 计划推出一种柔性排线组件（上面已经焊好 IRFHS8342 MOSFET），但目前尚未设计或制作。
> 它会让上述步骤轻松许多。不过眼下你只能按这种麻烦的方式来做，抱歉。

上述步骤的示意图如下：

![](./img/crowbar-install.png)

下面的显微照片展示了最终装配，但尚未进行第 10 步（也就是还没有贴上保护性 Kapton 胶带）：

![](./img/mosfet-after-soldering.jpg)

这张图是上一张照片的局部放大，聚焦在 MOSFET 上：

![](./img/mosfet-detail.jpg)

最后这张图标出了所有应当打胶的位置。漆包线很脆弱，因此需要在多处固定，以释放机械应力。
大部分信号路径需要使用更粗、绝缘更好的导线，所以线头做成螺旋状并填满焊锡，再接到更粗的
导线上。**也要用胶水把这些更粗的导线固定在 PCB 上！**

![](./img/glue-points.jpg)

## Glitch 参数训练

> [!IMPORTANT]
> 由于改装芯片固件尚未实现自动的 glitch 参数训练，这一步只能手动完成。（该功能已列入
> 计划，但尚未完成，抱歉。）

1. 如果 USB-UART 转换器尚未连接到改装芯片的 UART 引脚，请先连接。
2. 打开主机，收集 USB-UART 转换器的输出。
3. 让它持续运行，直到改装芯片的 UART 输出显示已经停止。
4. 检查输出，尝试找出哪一组 glitch 偏移量与长度组合成功触发的次数最多。
5. 将这段较窄的参数范围填入[此处](https://github.com/dsi-modchip/firmware/blob/main/rp2040/src/twlitf/glitchitf.c#L26-L38)的代码。
6. 修改[这一行](https://github.com/dsi-modchip/firmware/blob/main/rp2040/src/twlitf/boothax.c#L62)代码：
   把当前的 `boothax_train` 改为 `boothax_attack`。
7. 重新编译固件。
8. **断开改装芯片与主机的连接。**（glitch MOSFET 的导线可以保持连接。）
9. 重新烧录改装芯片上的固件。
10. 将改装芯片重新连接到主机，并断开改装芯片上的 USB-UART 转换器。
