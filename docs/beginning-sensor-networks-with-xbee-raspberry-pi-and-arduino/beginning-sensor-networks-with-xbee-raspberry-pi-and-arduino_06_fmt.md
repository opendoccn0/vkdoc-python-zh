# 6. 基于 Arduino 的传感器节点

物理计算领域的一项重大进步是微控制器的普及。微控制器由一个具有小型指令集、内存和可编程输入/输出电路的单芯片组成。微控制器通常与支持电路和连接一起封装在小型印制电路板上。

微控制器用于嵌入式系统，其中小型软件程序可以定制以控制和管理硬件设备，这使得它们非常适合用于传感器网络。最成功和最受欢迎的微控制器之一是 Arduino 平台。

在本章中，你探索 Arduino 平台，目的是使用 Arduino 来管理传感器节点。你将看到 Arduino 的简要教程以及几个项目，以帮助你开始使用 Arduino。

## 什么是 Arduino？

Arduino 是一个开源硬件原型平台，由开源软件环境支持。它首次于 2005 年推出，旨在使硬件和软件易于使用，并尽可能广泛地提供给公众。因此，你不必是电子专家就可以使用 Arduino。

原始的目标受众包括艺术家和爱好者，他们需要微控制器来使他们的设计和创作更有趣。然而，鉴于其易用性和多功能性，Arduino 迅速成为更广泛受众和更多样化项目的选择。

这意味着你可以使用 Arduino 进行各种项目，从对环境条件的反应到控制复杂的机器人功能。Arduino 还通过实际应用使学习电子学变得更加容易。

有助于 Arduino 平台快速普及的另一个方面是贡献者社区的增长，以及通过官方 Arduino 网站（[`http://arduino.cc/en/`](http://arduino.cc/en/)）提供的丰富信息。当你访问该网站时，你会发现一个优秀的“入门”教程，以及一系列有用的项目想法和 C 语言样式的代码控制 Arduino（称为草图）的完整参考指南。

Arduino 还提供了一个名为 Arduino IDE 的集成开发环境。IDE 运行在您的计算机上（称为主机），您可以在其中编写和编译草图，然后通过 USB 连接将其上传到 Arduino。IDE 适用于 Linux、Mac 和 Windows。它围绕一个特别为编写代码而设计的文本编辑器以及一组旨在支持草图编译和加载的有限功能设计。

草图以特殊格式编写，仅包含两个必需的方法——一个在 Arduino 重置或开机时执行，另一个持续执行。因此，你的初始化代码放在`setup()`中，你的控制 Arduino 的代码放在`loop()`中。该语言类似于 C，你可以定义自己的变量和函数。有关编写草图的完整指南，请参阅[`http://arduino.cc/en/Tutorial/Sketch`](http://arduino.cc/en/Tutorial/Sketch)。

你可以通过编写封装某些功能的库来扩展草图的功能并提供重用，例如网络、使用存储卡、连接到数据库、进行数学运算等。

Arduino 支持许多模拟和数字引脚，你可以使用它们连接到各种设备和组件，并与它们交互。主流板具有特定的引脚布局或引脚，允许使用称为盾牌的扩展板。盾牌允许你向 Arduino 添加额外的硬件功能，如以太网、蓝牙和 XBee 支持。Arduino 的物理布局和盾牌的布局允许你堆叠盾牌。因此，你可以同时拥有以太网盾牌和 XBee 盾牌，因为每个都使用不同的 I/O 引脚。当你探索 Arduino 在传感器网络中的应用时，你会学习引脚和盾牌的使用。

下一节将检查各种 Arduino 板，并简要描述它们的特性。我按它们成为可用的顺序列出板，从最新型号开始。还有许多其他板和变体可用，但在本书印刷时可能还有几款新板推出，但这些都是通常用于传感器网络项目的板。

### Arduino 型号

可用的 Arduino 板数量正在增加。有些是为特殊应用配置的，而有些则是设计有不同处理器和内存配置的。有些板被认为是官方 Arduino 板，因为它们带有 Arduino.cc 的品牌和认可。由于 Arduino 使用 Creative Commons Attribution Share-Alike 许可证授权，任何人都可构建符合许可证的 Arduino 兼容板。本节将检查一些较受欢迎的 Arduino 品牌板。

Arduino 板的基本布局包括 USB 连接、电源连接器、复位开关、电源和串行通信 LED，以及用于连接盾牌的标准间距引脚。官方板具有独特的蓝色 PCB 和白色文字。除了一个型号外，所有官方板都可以安装在机箱中（它们在 PCB 上有用于安装螺丝的孔）。例外的是一个设计用于安装在面包板上的 Arduino。

#### Uno

Uno 板是大多数新接触 Arduino 的用户会选择的标准 Arduino 板。它配备了一个 ATmega328P 处理器；14 个数字 I/O 引脚，其中 6 个可以用于脉冲宽度调制（PWM）输出；以及 6 个模拟输入引脚。Uno 板有 32KB 的闪存和 2KB 的 SRAM。

Uno 板既可以作为表面贴装器件（SMD），也可以作为标准 IC 插座。IC 插座版本允许您在需要使用外部 IC 编程器构建定制解决方案时更换处理器。详细信息以及完整的数据表可在[`store.arduino.cc/usa/arduino-uno-rev3`](https://store.arduino.cc/usa/arduino-uno-rev3)找到。它有一个标准的 USB 类型 B 连接器，并支持所有盾牌。图 6-1 显示了 Arduino Uno 板。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig1_HTML.jpg](img/313992_2_En_6_Fig1_HTML.jpg)

图 6-1

Arduino Uno Rev3（由 Arduino.cc 提供）

还有一款带有内置 Wi-Fi 芯片的板子版本，这使得它可以在传感器网络或使用 Wi-Fi 盾牌有问题的场合（空间不足、与其他盾牌冲突等）中使用。虽然它的名字相同，但它与标准 Uno 在几个方面有所不同。除了 Wi-Fi 芯片外，它还有不同的处理器和一个更少的 PWM 引脚。您可以在[`store.arduino.cc/usa/arduino-uno-WiFi-rev2`](https://store.arduino.cc/usa/arduino-uno-WiFi-rev2)了解更多关于 Uno Wi-Fi 板的信息。图 6-2 显示了 Arduino Uno Wi-Fi 板。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig2_HTML.jpg](img/313992_2_En_6_Fig2_HTML.jpg)

图 6-2

Arduino Uno Wi-Fi Rev2（由 Arduino.cc 提供）

#### Leonardo

Leonardo 板代表了 Arduino 平台中的另一款标准板。它在支持标准引脚布局的同时，还配备了一个 USB 控制器，允许该板作为 USB 设备（例如鼠标或键盘）出现在主机计算机上。该板使用较新的 ATmega32u4 处理器，具有 20 个数字 I/O 引脚，其中 12 个可以用作模拟引脚，7 个可以用作脉冲宽度调制（PWM）输出。它有 32KB 的闪存和 2.5KB 的 SRAM。

Leonardo 的数字引脚比 Uno 多，但仍然支持大多数盾牌。USB 连接使用较小的 USB 连接器。该板也提供带和不带引脚的版本。图 6-3 展示了官方 Leonardo 板。详细信息以及完整的数据表可在[`store.arduino.cc/usa/leonardo`](https://store.arduino.cc/usa/leonardo)找到。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig3_HTML.jpg](img/313992_2_En_6_Fig3_HTML.jpg)

图 6-3

Arduino Leonardo（由 Arduino.cc 提供）

#### Due

Arduino Due 是一款基于 Atmel SAM3X8E ARM Cortex-M3 处理器的全新、更大、更快的板。处理器是一个 32 位处理器，该板支持 54 个数字 I/O 端口，其中 14 个可以用于 PWM 输出；12 个模拟输入；以及 4 个 UART 芯片（串行端口）以及 2 个数字到模拟（DAC）和 2 个两线接口（TWI）引脚。新的处理器提供了几个优点：

*   32 位寄存器

*   DMA 控制器（允许 CPU 独立的内存任务）

*   512KB 闪存

*   96KB SRAM

*   84MHz 时钟

Due 具有更大的外形尺寸（称为 mega footprint），但仍支持使用标准盾牌以及 mega 格式盾牌。新板有一个独特的限制：与其他可以接受高达 5V 的 I/O 引脚的板不同，Due 的 I/O 引脚限制在 3.3V。详细信息以及完整的数据表可在[`store.arduino.cc/usa/due`](https://store.arduino.cc/usa/due)找到。

Arduino Due 旨在用于需要更多处理能力、更多内存和更多 I/O 引脚的项目。尽管新板具有显著的功能，但它仍然是开源的，并且价格与前辈相当。对于需要最大硬件性能的项目，请考虑使用 Due。图 6-4 显示了 Arduino Due 板。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig4_HTML.jpg](img/313992_2_En_6_Fig4_HTML.jpg)

图 6-4

Arduino Due（由 Arduino.cc 提供）

## Mega 2560

Arduino Mega 2560 是 Due 的旧版本。它基于 ATmega2560 处理器（因此得名）。与 Due 一样，该板支持 54 个数字 I/O 端口，其中 14 个可以用于 PWM 输出，16 个模拟输入，以及 4 个 UART（硬件串行端口）。它使用 16MHz 的时钟，并具有 256KB 的闪存。详细信息以及完整的数据表可在[`store.arduino.cc/usa/mega-2560-r3`](https://store.arduino.cc/usa/mega-2560-r3)找到。

Mega 2560 基本上是标准 Arduino Uno 和 Leonardo 的更大版本，但支持标准盾牌（以及“mega”盾牌）。图 6-5 显示了 Arduino Mega 2560 板。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig5_HTML.jpg](img/313992_2_En_6_Fig5_HTML.jpg)

图 6-5

Arduino Mega（由 Arduino.cc 提供）

有趣的是，Arduino Mega 256 是 Prusa Mendel 和类似 3D 打印机的首选板，这些打印机需要使用名为 RepRap Arduino Mega Pololu Shield (RAMPS)的控制器板。

> **提示**
> 注意 Due 比 Uno 大得多。如果您选择使用 Due、Mega 或类似板，您可能需要留出更多空间来安装板。

## Micro

Arduino Micro 是 Leonardo 板的一种特殊形式，并使用相同的处理器，具有 20 个数字 I/O 引脚，其中 12 个可以用作模拟引脚，7 个可以用作 PWM 输出。它有 32KB 的闪存和 2.5KB 的 SRAM。详细信息以及完整的数据表可在[`store.arduino.cc/usa/arduino-micro`](https://store.arduino.cc/usa/arduino-micro)找到。

Micro 是为了在面包板上使用而制造的，就像 Mini 一样，但形式更新、更新。但与 Mini 不同，Micro 是一个功能齐全的板，带有 USB 连接器。并且像 Leonardo 一样，它具有内置的 USB 通信，允许板作为鼠标或键盘连接到计算机。图 6-6 显示了 Arduino Micro 板。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig6_HTML.jpg](img/313992_2_En_6_Fig6_HTML.jpg)

图 6-6

Arduino Micro（由 Arduino.cc 提供）

尽管被标记为官方 Arduino 板，但 Arduino Micro 是与 Adafruit 合作生产的。

## Nano

Arduino Nano 是 Arduino Micro 的旧版本。在这种情况下，它基于 Duemilanove4 的功能，并具有 ATmega328 处理器（旧型号使用 ATmega168）和 14 个数字 I/O 引脚，其中 6 个可以用于 PWM 输出，8 个模拟输入。该迷你板有 32KB 的闪存，并使用 16MHz 的时钟。详细信息以及完整的数据表可在[`store.arduino.cc/usa/arduino-nano`](https://store.arduino.cc/usa/arduino-nano)找到。

与 Micro 一样，它具有通过 USB 连接和编程所需的所有功能。图 6-7 显示了 Arduino Nano 板。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig7_HTML.jpg](img/313992_2_En_6_Fig7_HTML.jpg)

图 6-7

Arduino Nano（由 Arduino.cc 提供）

## MKR 系列板

另一种形式的 Arduino 被称为 MKR 系列（“maker”的缩写）。MKR 系列包括基于（现已退役的 Zero）板的各种板，这些板具有各种通信能力，如 Wi-Fi、LoRa、LoRaWAN 和 GSM。

它们基于 Atmel ATSAMW25 SoC（片上系统）并设计用于物联网项目和设备。它还支持加密认证。对于那些需要电池端口的项目，MKR 系列板包括一个 LiPo 充电电路，可以在外部电源供电的同时为 LiPo 电池充电。详细信息以及完整的数据表可以在[`store.arduino.cc/usa/arduino-mkr1000`](https://store.arduino.cc/usa/arduino-mkr1000)找到。

这些板不使用与 Uno 兼容的屏蔽板相同的引脚布局（但你可以得到一个适配器）。相反，它们的设计类似于 Nano 和 Mini（但稍大一些），以最大限度地减小板的大小，使其更容易集成到项目中。事实上，它们是物联网（IoT）项目首选的板之一，对于传感器网络项目也是一个极佳的选择。由于它们相对较新，并且一些具有专门的通信选项，因此对于刚开始接触 Arduino 的新手来说，最好从支持 Uno 兼容屏蔽板的 Arduino 板开始。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig8_HTML.jpg](img/313992_2_En_6_Fig8_HTML.jpg)

图 6-8

MKR1000（由 Arduino.cc 提供）

> **注意**
> MKR 板使用 3.3V 电源，GPIO 引脚的最大输入为 3.3V。

### Arduino 克隆板

越来越多的 Arduino 板可以从大量来源获得。由于 Arduino 是开放硬件，因此在世界各地的供应商制作的 Arduino 板并不罕见。

尽管有些人坚持认为只有那些标有品牌名称的 Arduino 才是真正的 Arduino，但事实是，只要构建质量良好且组件质量高，选择使用品牌还是复制品（即克隆）只是个人偏好的问题。我已经从多个来源采样了 Arduino 板，并且几乎没有例外，它们都出色地完成了预期的功能。

除了 Arduino Mini 之外，Arduino 克隆板的硬件配置种类更加丰富。一些 Arduino 是为嵌入式系统或面包板使用而设计的，而另一些则是为原型设计。以下几节将探讨一些更受欢迎的克隆板。

#### Arduino Pro Mini

Arduino Pro Mini 是 SparkFun 的另一款板。它基于 ATmega168 处理器（旧型号使用 ATmega168）并具有 14 个数字 I/O 引脚，其中 6 个可以用作 PWM 输出，8 个模拟输入。Pro Mini 具有 16KB 的闪存和 1KB 的 SRAM，并使用 16MHz 时钟。详细信息以及完整的数据表可以在[`www.sparkfun.com/products/11113`](http://www.sparkfun.com/products/11113)找到。

Arduino Pro Mini 模仿 Arduino Mini，也旨在用于面包板，但不附带引脚。这使得 Arduino Pro Mini 非常适合用于半永久性安装，其中引脚可以焊接在组件或电路板上，且空间有限。图 6-9 显示了 Arduino Pro Mini 板。它真的很小。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig9_HTML.jpg](img/313992_2_En_6_Fig9_HTML.jpg)

图 6-9

Arduino Pro Mini（由 SparkFun 提供）

此外，Pro Mini 不包含 USB 连接器，因此必须使用 FTDI 电缆或类似的断开板连接和编程。它可以是 3.3V 型号，带有 8MHz 时钟，也可以是 5V 型号，带有 16MHz 时钟。

#### Fio

Arduino Fio 是 SparkFun 制作的另一款板。它专为无线项目设计。它基于 ATmega32U4 处理器，具有 14 个数字 I/O 引脚，其中 6 个可以用作 PWM 输出，8 个模拟引脚。详细信息以及完整的数据表可以在[`www.sparkfun.com/products/11520`](http://www.sparkfun.com/products/11520)找到。

Fio 需要一个 3.3V 电源，这使得可以使用锂聚合物（LiPo）电池，该电池可以通过板上的 USB 连接器充电。

其无线血统可以从板底部的`XBee`插座中看出。尽管`USB`连接可以让你充电电池，但你必须使用`FTDI`电缆或断开适配器来连接和编程`Fio`。与`Pro`型号类似，`Fio`不附带引脚，允许板在半永久性安装中使用，其中连接焊接到位。图6-10显示了`Arduino Fio`板。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig10_HTML.jpg](img/313992_2_En_6_Fig10_HTML.jpg)

图6-10

`Arduino Fio`（由`SparkFun`提供）

#### Seeeduino

`Seeeduino`是`Seeed Studio`（[`www.seeedstudio.com`](http://www.seeedstudio.com)）制作的`Arduino`克隆板。它基于`ATmega328P`处理器，具有14个数字`I/O`引脚，其中6个可以用作`PWM`输出，8个模拟引脚。它具有32KB的闪存和2KB的`SRAM`。详细信息以及完整的数据表可以在[`www.seeedstudio.com/Seeeduino-V4-2-p-2517.html`](http://www.seeedstudio.com/Seeeduino-V4-2-p-2517.html)找到。

该板具有与`Arduino Uno`相似的尺寸，并支持所有标准引脚。它支持许多增强功能，如`I2C`和串行`Grove`连接器以及迷你`USB`连接器，并使用`SMD`组件。它也是醒目的红色，带有黄色引脚。图6-11显示了`Seeeduino`板。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig11_HTML.jpg](img/313992_2_En_6_Fig11_HTML.jpg)

图6-11

`Seeeduino`（由`Seeed Studio`提供）

`Seeed Studio`还制作了该板的“迷你”版本()。

#### Sippino

`SpikenzieLabs`的`Sippino`是一款专为无焊点面包板设计的产品（[`www.spikenzielabs.com`](http://www.spikenzielabs.com)）。由于它组件较少，占地面积更小，因此成本较低。它未组装，如果你正在学习焊接，这将是一个非常有趣的下午项目。

`Sippino`基于`ATmega328`处理器，拥有14个数字`I/O`引脚，其中6个可以用作`PWM`输出，还有6个模拟输入引脚。`Sippino`板有32KB的闪存和2KB的`SRAM`。详细信息以及完整的数据表可以在[`www.spikenzielabs.com/Catalog/arduino/sippino-prototino-8482/sippino-kit?cPath=1&`](http://www.spikenzielabs.com/Catalog/arduino/sippino-prototino-8482/sippino-kit%253FcPath%253D1%2526)找到。

`Sippino`没有`USB`连接，因此您必须使用`FTDI`电缆来编程它。好消息是，无论您在项目中拥有多少个`Sippino`，您只需要一根电缆。我拥有多个`Sippino`，并在许多需要节省空间的`Arduino`项目中使用它们。图6-12显示了安装在面包板上的`Sippino`。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig12_HTML.jpg](img/313992_2_En_6_Fig12_HTML.jpg)

图6-12

`Sippino`（由`SpikenzieLabs`提供）

`SpikenzieLabs`还提供了一种带有`USB`连接器的版本（[`www.spikenzielabs.com/Catalog/arduino/sippino-prototino-8482/sippino8482-usb-kit?cPath=1&`](http://www.spikenzielabs.com/Catalog/arduino/sippino-prototino-8482/sippino8482-usb-kit%253FcPath%253D1%2526)）。

虽然您不能在`Sippino`上使用普通的外壳，但`SpikenzieLabs`还提供了一种特殊的适配器，称为外壳坞，允许您使用`Sippino`与标准`Arduino`外壳。外壳坞是一个令人惊叹的附加组件，可以让您将`Sippino`当作标准`Uno`或`Duemilanove`使用。图6-13显示了安装在外壳坞上的`Sippino`。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig13_HTML.jpg](img/313992_2_En_6_Fig13_HTML.jpg)

图6-13

`Sippino`在外壳坞上（由`SpikenzieLabs`提供）

#### Prototino

`Prototino`是`SpikenzieLabs`的另一款产品。它具有与`Sippino`相同的组件，但不是面包板友好的布局，而是安装在`PCB`上，该`PCB`包括一个完整的原型区域。与`Sippino`一样，它基于`ATmega328`处理器，拥有14个数字`I/O`引脚，其中6个可以用作`PWM`输出，还有6个模拟输入引脚。`Prototino`板有32KB的闪存和2KB的`SRAM`。详细信息以及完整的数据表可以在[`www.spikenzielabs.com/Catalog/arduino/sippino-prototino-8482/prototino?cPath=1&`](http://www.spikenzielabs.com/Catalog/arduino/sippino-prototino-8482/prototino%253FcPath%253D1%2526)找到。

`Prototino`非常适合构建需要支持组件和电路的解决方案。在某种程度上，它与`Nano`、`Mini`和类似板相似，您可以使用它进行永久性安装。但与这些板（甚至`Arduino Pro`）不同，`Prototino`提供了一个空间，让您可以直接将组件添加到板上。我使用过多个`Prototino`板，在项目中添加组件并将其安装在机箱中。这使我能够使用单个板创建解决方案，甚至可以快速轻松地构建多个副本。

与`Sippino`一样，`Prototino`没有`USB`连接，因此您必须使用`FTDI`电缆来编程它。图6-14显示了`Prototino`板。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig14_HTML.jpg](img/313992_2_En_6_Fig14_HTML.jpg)

图6-14

`Prototino`（由`SpikenzieLabs`提供）

#### Adafruit 的 Metro

`Adafruit`的`Metro`是一套支持多种格式的`Arduino`兼容板，包括支持`Arduino`外壳的几种格式。我喜欢的版本是平衡兼容性和成本方面的`Metro 328`（[`www.adafruit.com/product/2488`](http://www.adafruit.com/product/2488)）。图6-15显示了`Adafruit`的`Metro 328`板。该板使用16MHz的`ATmega328P`，并进行了多项改进，使`Metro`成为`Arduino Uno`的绝佳替代品。有关更多详细信息，请查看产品页面。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig15_HTML.jpg](img/313992_2_En_6_Fig15_HTML.jpg)

图6-15

`Metro 328`（由`Adafruit`提供）

注意

`Adafruit`还提供了一些`CircuitPython`型号。其中一些更小，因此如果您需要最小化节点占位空间，它们可能是一个选择。有关更多详细信息，请参阅[`www.adafruit.com/category/966`](http://www.adafruit.com/category/966)。

还有用纸做的

偶尔，您会遇到一些平凡的东西，通过介质的变化变得真正有趣。这种情况与`Guilherme Martins`创建的`PAPERduino`类似。`PAPERduino`是一个最小化的`Arduino`，它使用纸模板代替`PCB`。您需要做的就是下载并打印模板，购买一小批常见离散组件，然后按照模板上打印的连接图焊接组件到短导线。您可以通过访问以下网站了解更多信息：[`http://lab.guilhermemartins.net/2009/05/06/paperduino-prints/`](http://lab.guilhermemartins.net/2009/05/06/paperduino-prints/)。

### 我该买哪个？

如果您想知道该购买哪个 Arduino，答案取决于您想做什么。对于本书中的大多数项目，任何支持标准外壳引脚的 Arduino Uno 或类似克隆板都行。您不需要购买更大的 Due 及其前身，因为额外的内存和 I/O 引脚并不需要。

我使用 Arduino Uno、Uno Wi-Fi 或 Leonardo 来构建本书中的所有项目。虽然您可以使用旧板而不会出现问题，但使用 Leonardo 板有一些问题。我会随着您的遇到这些问题时指出它们。大多数问题都与 Leonardo 板上重新定位的引脚有关。例如，SPI 引脚头（如图 6-3 右上角所示）已移动到 Leonardo 上。

在选择 Arduino 之前，您应该考虑一些事情，以备未来项目之需。例如，如果您的项目主要基于面包板，或者您想将项目的物理尺寸保持最小，并且您不打算使用任何外壳，那么 Arduino Mini 可能是一个更好的选择。相反，如果您计划进行大量编程以实现复杂的算法来处理或分析数据，那么您可能需要考虑 Due，因为它具有额外的处理能力和内存。

总之，大多数时候，您的选择将基于物理特性（大小、外壳支持等），而很少基于处理能力或内存。SparkFun 有一个出色的购买指南，您可以在其中看到每个选择的优缺点。有关更多详细信息，请参阅[`www.sparkfun.com/pages/arduino_guide`](http://www.sparkfun.com/pages/arduino_guide)。

### 去哪里购买

由于 Arduino 平台非常受欢迎，许多供应商销售 Arduino 和 Arduino 克隆板、外壳和配件。Arduino.cc 网站（[`https://store.arduino.cc/usa`](https://store.arduino.cc/usa)）还有一个页面，专门介绍经过批准的分销商。如果您无法访问这里列出的任何资源，您可能想查看此页面以找到附近的零售商。

#### 在线零售商

随着在线零售商数量的不断增加，您可以在这些网站上购买 Arduino 板和配件。以下列出了一些较为流行的网站：

*   *SparkFun*：从离散元件到公司自己的品牌 Arduino 克隆和屏蔽，SparkFun 几乎拥有您可能需要的 Arduino 平台上的所有东西([`www.sparkfun.com/`](http://www.sparkfun.com/)`)`。

*   *Adafruit*：拥有不断增长的组件、小工具和更多产品。它为电子爱好者提供了一系列产品，包括完整的 Arduino 产品线。Adafruit 还拥有一个出色的文档库和维基百科，以支持其销售的所有产品([`www.adafruit.com/`](http://www.adafruit.com/)`)`。

您还可以访问一些克隆板的制造商。以下是一些主要的克隆板制造商及其店面链接：

*   *SpikenzieLabs*：[`www.spikenzielabs.com/`](http://www.spikenzielabs.com/)

*   *Seeed Studio*：[`www.seeedstudio.com/`](http://www.seeedstudio.com/)

#### 美国零售店

还有一些实体店也销售 Arduino 产品。尽管它们的数量不如在线零售商那么多，而且库存通常有限，但如果您需要快速购买新的 Arduino 板，您可以在以下零售商处找到它们。您可能在自己的地区找到更多的零售商。寻找流行的电子爱好者商店：

*   *Fry’s*：一家拥有庞大仓库的电子产品、元件、微控制器、计算机部件等产品的电子产品超级商店，可供订购。Fry’s 销售 Arduino 品牌的板、屏蔽和配件，以及 Parallax、SparkFun 等许多其他产品(`[`http://frys.com/`](http://frys.com/)`)`。

*   *Micro Center*：Micro Center 与 Fry’s 类似，提供大量产品。然而，大多数 Micro Center 商店的电子元件库存比 Fry’s 要少([`www.microcenter.com/`](http://www.microcenter.com/)`)`。

现在您已经更好地了解了硬件细节和可用的 Arduino 板种类，让我们深入了解如何使用和编程 Arduino。下一节提供了安装 Arduino 编程环境和编程 Arduino 的教程。后面的章节将介绍项目，以帮助您提高开发传感器网络技能。

## Arduino 教程

本节是关于如何开始使用 Arduino 的简短教程。它涵盖了获取和安装 IDE 以及编写示例草图。为了避免重复此书之前的优秀作品，我总结了重点，并建议对 Arduino 不太熟悉的读者查阅在线资源和其他书籍，这些书籍提供了更深入的介绍。此外，Arduino IDE 还提供了许多示例草图，您可以使用它们来探索 Arduino。大多数示例草图在 Arduino.cc 网站上都有相应的教程。

### 学习资源

关于 Arduino 平台的信息有很多。如果您刚开始使用 Arduino，Apress 提供了一系列令人印象深刻的书籍，涵盖了有关 Arduino 的所有话题，从使用微控制器入门到学习其设计和实现的细节。以下是一些较为流行的书籍。其中一些可能比您预期的要老一些，但仍然非常有用。

*   *《开始学习 Arduino》* by Michael McRoberts (Apress, 2010)

*   *《实用 Arduino：开源硬件的酷项目（行动中的技术）》* by Jonathan Oxer 和 Hugh Blemings (Apress, 2009)

*   *《Arduino 内部》* by Dale Wheat (Apress, 2011)

还有一些关于 Arduino、Arduino 库和示例项目的优秀在线资源。以下是一些最好的：

*   *Arduino.cc*：[`http://arduino.cc/en/`](http://arduino.cc/en/)

*   *Adafruit*：[`http://learn.adafruit.com/`](http://learn.adafruit.com/)

*   *SparkFun*：[`https://learn.sparkfun.com/`](https://learn.sparkfun.com/)

### Arduino IDE

Arduino IDE 适用于 Mac、Linux（32 位和 64 位版本）和 Windows 平台。您可以从[`http://arduino.cc/en/Main/Software`](http://arduino.cc/en/Main/Software)下载 IDE。每个平台都有链接，如果您需要为不同平台编译 IDE，还有一个源代码链接。

提示

有趣的是，有一个 IDE 的 Web 版本，您可以在不将其安装在计算机上时使用。如果您想在不想（或不能）安装 IDE 的 PC 上使用它，这可能很有帮助。

安装 IDE 很简单。为了简洁，我省略了安装 IDE 的实际步骤，但如果您需要安装 IDE 的教程，您可以在下载页面上的“入门”链接中查看，或者在 Michael McRoberts 的《开始学习 Arduino》一书中了解更多信息（Apress，2010 年）。

一旦 IDE 启动，您会看到一个简单的界面，包括一个文本编辑区域（默认为白色背景），编辑器下方的消息区域（默认为黑色背景），以及顶部的一个简单按钮栏。按钮从左到右是*编译*、*编译并上传*、*新建*、*打开*和*保存*。还有一个按钮在右侧，用于打开串行监视器。您使用串行监视器来查看通过串行库发送（或打印）的 Arduino 消息。您将在您的第一个项目中看到这个功能。图 6-16 显示了 Arduino IDE。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig16_HTML.jpg](img/313992_2_En_6_Fig16_HTML.jpg)

图 6-16

Arduino IDE

注意，在图 6-16 中，您可以看到一个示例草图（称为`blink`）和一个成功的编译操作的结果。我通过点击*文件* ➤ *示例* ➤ *基本* ➤ *闪烁*来加载这个草图。注意，底部还告诉您，您正在为特定串行端口编程 Arduino Leonardo 板。

由于处理器和支撑架构的不同，编译程序（以及 IDE 上传程序）的方式有所不同。因此，您在启动 IDE 时应该做的第一件事之一就是从*工具* ➤ *板*菜单中选择您的板。图 6-17 显示了在 Mac 上选择板的示例。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig17_HTML.jpg](img/313992_2_En_6_Fig17_HTML.jpg)

图 6-17

选择 Arduino 板

注意可用的板数量。务必选择与您的板匹配的板。如果您使用的是克隆板，请检查制造商的网站以获取推荐的设置。如果您选择了错误的板，通常在上传过程中会出现错误，但您可能不会明显地意识到您选择了错误的板。由于我有很多不同的板，我已经养成了每次启动 IDE 时都选择板的习惯。

接下来，您需要选择 Arduino 板连接到的串行端口。要连接到板，请使用*工具* ➤ *端口*菜单选项。图 6-18 显示了在 Mac 上的示例。在这种情况下，没有列出串行端口。这可能发生在您没有将 Arduino 插入到计算机的 USB 端口（或集线器）中，您曾经插入过但后来断开连接，或者您尚未加载 Arduino 的驱动程序（Windows）。通常，这可以通过简单地拔掉 Arduino 并将其重新插入，等待计算机识别端口来解决。

> **注意**
> 如果您使用的是 Mac，您选择的端口无关紧要：以`tty`或`cu`开头的端口都可以工作。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig18_HTML.jpg](img/313992_2_En_6_Fig18_HTML.jpg)

图 6-18 选择串行端口

> **提示**
> 查看[《www.arduino.cc/en/Guide/HomePage?from=Guide.Howto》](http://www.arduino.cc/en/Guide/HomePage%253Ffrom%253DGuide.Howto)以获取在 Windows 上安装驱动程序的帮助。

好的，现在您已经安装了 Arduino IDE，您可以连接 Arduino 并设置板子和串行端口。您看到 Arduino 上的 LED 灯亮起。这是因为 Arduino 正在从 USB 获取电源。因此，当 Arduino 连接到您的计算机时，您不需要提供外部电源。接下来，您将进行一个简单的项目，以展示 Arduino IDE 并学习如何构建、编译和上传基本草图。

### 项目：硬件“Hello, World！”

Arduino 的通用“Hello, World！”项目是闪烁的灯光。该项目使用 LED、面包板和一些跳线。Arduino 通过`loop()`循环的整个过程打开和关闭。这是一个很好的入门项目，但它并不涉及如何使用传感器。

因此，在本节中，您通过添加传感器来扩展闪烁灯光项目。在这种情况下，您仍然通过使用最基本的无源传感器：按钮来保持事情简单。目标是每当按钮被按下时，点亮 LED。

#### 硬件连接

让我们首先组装一个 Arduino。请确保首先断开（关闭）Arduino 的电源。您可以使用任何具有 I/O 引脚的 Arduino 变体。将一个 LED 和一个按钮放置在面包板上。将 5V 引脚连接到面包板电源轨，将地引脚连接到地轨，并将按钮放置在面包板的中心。将 LED 放置在面包板的一侧，如图 6-19 所示。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig19_HTML.jpg](img/313992_2_En_6_Fig19_HTML.jpg)

图 6-19 带有按钮的 LED 电路图

您几乎完成了。现在，从电源轨到按钮的一侧连接一个跳线，并将按钮的另一侧连接到 Arduino 的（`DIGITAL`）引脚 2（位于 USB 连接器的一侧）。接下来，将 LED 连接到面包板的地，并连接一个 150 欧姆电阻（颜色：棕色、绿色、棕色、金色）。电阻的另一侧应连接到 Arduino 的引脚 13。您还需要一个电阻来在按钮未按下时将按钮拉低。在连接到引脚 2 和地的一侧放置一个 10K 欧姆电阻（颜色：棕色、黑色、橙色、金色）。

LED 的最长边是正极。正极应连接到电阻。您连接电阻的方向无关紧要；它用于限制流经 LED 的电流。再次检查图纸，确保您有类似的设置。

> **注意**
> 大多数 Arduino 板都有一个连接到引脚 13 的 LED。您重用该引脚来演示如何使用模拟输出。因此，您可能会看到在面包板上的 LED 和引脚 13 附近的小 LED 同时点亮。

> **酷炫小工具**
> 与 Arduino 一起工作的最酷的小工具之一是 Adafruit 的 Arduino 安装板([`www.adafruit.com/products/275`](http://www.adafruit.com/products/275))。
>
> 这个小亚克力板有空间放置一个半尺寸面包板和一个 Arduino。它甚至有用于将 Arduino 固定到板上的螺钉孔和用于使板子远离工作表面的小型橡胶脚。以下插图（由 Adafruit 提供）显示了安装板的使用情况。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Figa_HTML.jpg](img/313992_2_En_6_Figa_HTML.jpg)

虽然您可以使用 Lexan 或 Plexiglas（我有）自己制作 Arduino 安装板，但 Adafruit 的产品比您自己制作的要好得多。大约 5.00 美元，您可以保持 Arduino 和面包板在一起，避免您的桌子上出现划痕（来自 Arduino 底部的尖锐针尖）——而且，更好的是，避免将带电的 Arduino 意外放置在导电表面上的糟糕副作用（永远不是一个好主意）。

#### 编写草图

您需要为此项目编写的草图使用 Arduino 上的两个 I/O 引脚：一个输出和一个输入。输出引脚将用于点亮 LED，输入引脚将检测按钮的连接。您将正电压连接到按钮的一侧，并将另一侧连接到输入引脚。当您检测到输入引脚上的电压时，您告诉 Arduino 处理器向输出引脚发送正电压。在这种情况下，LED 的正极连接到输出引脚。

如图 6-18 中的图所示，输入引脚是引脚 2，输出引脚是引脚 13。让我们使用一个变量来存储这些数字，这样您就不必担心重复硬编码的数字（并可能出错）。使用`pinMode()`方法设置每个引脚的模式（`INPUT`、`OUTPUT`）。您在`setup()`方法之前放置变量语句，并在`setup()`方法中设置`pinMode()`调用，如下所示：

```
int led = 13;     // 引脚 13 上的 LED
int button = 2;   // 引脚 2 上的按钮
void setup() {
pinMode(led, OUTPUT);
pinMode(button, INPUT);
}
```

在`loop()`方法中，您放置检测按钮按下的代码。使用`digitalRead()`方法读取引脚的状态（`LOW`或`HIGH`），其中`LOW`表示引脚上没有电压，`HIGH`表示检测到引脚上的正电压。

您还在`loop()`方法中放置了当输入引脚状态为`HIGH`时点亮 LED 的代码。在这种情况下，您使用`digitalWrite()`方法在输入引脚状态为`HIGH`时将输出引脚设置为`HIGH`，并在输入引脚状态为`LOW`时将输出引脚设置为`LOW`。以下代码显示了所需的语句：

```
void loop() {
int state = digitalRead(button);
if (state == HIGH) {
digitalWrite(led, HIGH);
}
else {
digitalWrite(led, LOW);
}
}
```

现在让我们看看整个草图，包括适当的文档。列表 6-1 显示了完成的草图。

```
/*
简单传感器 - 传感器网络入门第二版
对于这个草图，我们探索了一个简单的传感器（按钮）和一个简单的传感器输入响应（LED）。当传感器被激活（按钮被按下）时，LED 被点亮。
*/
int led = 13; // 引脚 13 上的 LED
int button = 2;   // 引脚 2 上的按钮
// 当您按下重置按钮时，运行一次 setup routine：
void setup() {
// 将引脚 13 初始化为输出。
pinMode(led, OUTPUT);
pinMode(button, INPUT);
}
// 无限循环的 loop routine：
void loop() {
// 读取传感器的状态
int state = digitalRead(button);
// 如果传感器被激活（按钮被按下），点亮 LED
if (state == HIGH) {
digitalWrite(led, HIGH);
}
// 否则关闭 LED
else {
digitalWrite(led, LOW);
}
}
列表 6-1
简单传感器草图
```

当您按照编写的草图输入时，您就可以编译并运行它了。将草图命名为`basic_sensor.ino`。

> **提示**
> 想避免手动输入所有这些？您可以在本书的 Apress 网站上找到源代码。

#### 编译和上传

一旦您编写了草图，请使用 IDE 右上角的*编译*按钮测试编译。修复消息窗口中出现的任何编译错误。典型的错误包括变量或方法拼写错误或大小写错误（编译器区分大小写）。

修复任何编译错误后，单击*上传*按钮。IDE 编译草图并将编译后的草图上传到 Arduino 板。您可以通过位于消息窗口上方的进度条跟踪进度。当编译后的草图上传后，进度条消失。

#### 测试传感器

上传完成后，你在 Arduino 上看到了什么？如果你一切操作正确，答案是无。它只是带着那一个暗淡的 LED 灯盯着你——几乎是在嘲笑。现在，按下按钮。LED 灯亮了吗？如果是这样，恭喜你：你已经成为了一名 Arduino 程序员！

如果 LED 灯没有亮起，按下按钮一秒钟或两秒钟。如果这还不行，检查所有连接，确保你已正确连接到面包板上的正确引脚，并且你的 LED 灯已正确安装，较长的引脚连接到电阻，电阻连接到 13 号引脚。

另一方面，如果 LED 灯保持亮起，尝试将按钮旋转 90 度。你可能将按钮安装错了方向。

尝试几次项目，直到兴奋感消失。如果你是 Arduino 的老手，这可能是一个非常短暂的时间。如果你对这一切都感到陌生，那就按下那个按钮，沉浸在你已经构建了第一个传感器节点的荣耀之中！

下一节将探讨一个更复杂的传感器节点，使用温度和湿度传感器发送数字数据。正如你将看到的，还有很多事情要做。

## 使用 Arduino 托管传感器

Arduino 的数字和模拟引脚使其成为托管传感器的理想平台。由于大多数传感器需要的辅助组件很少，你通常可以在一个 Arduino 上托管多个传感器。例如，可以托管一个温度传感器，甚至多个温度传感器、气压、湿度等，以从特定地点采样天气条件。

SparkFun 和 Adafruit 拥有优秀的网站，提供了大量关于他们销售产品的信息。通常，传感器产品页面包括到示例和更多关于使用传感器的信息的链接。如果你是电子学的新手，你应该坚持使用提供使用示例的传感器。这可能听起来像是作弊，但除非你很好地了解电子学，否则使用传感器不当可能会很昂贵，因为你会在正确之前烧毁几个组件。

然而，当你想使用另一个传感器时，你应该检查其数据表。大多数制造商和供应商通过产品页面上的链接提供数据表。数据表提供了你使用传感器所需的所有信息，但可能没有使用示例。如果你熟悉电子学，这可能是你所有可能需要的东西。

如果你是爱好者或电子学新手，请检查 Arduino.cc、SparkFun 和 Adafruit 上的维基和论坛。这些网站拥有大量信息和许多示例，包括示例代码。如果你找不到任何示例，你可以尝试在谷歌上搜索。使用类似“Arduino <传感器名称> 示例”的术语。如果你找不到任何示例，并且不是经验丰富的电子学技术人员，你可能需要重新考虑使用该传感器。

另一件需要考虑的事情是如何将传感器连接到 Arduino。回想一下，根据你选择的 Arduino，存在许多不同的物理布局。因此，在规划你的 Arduino 托管传感器节点时，你应该熟悉你的 Arduino 引脚布局。如果你使用 Arduino 托管单个传感器，这可能不是问题。例如，图 6-20 显示了带有突出显示的 I/O 引脚的 Arduino Leonardo 板。如果你仔细观察你的 Arduino 板，你会在每个引脚旁边看到简化的文本，以指示其用途。一些小型化 Arduino 板可能没有足够的空间来放置标签。在这种情况下，请查阅供应商的产品页面并将其打印出来以供将来参考。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig20_HTML.jpg](img/313992_2_En_6_Fig20_HTML.jpg)

图 6-20

识别 Arduino 板上的 I/O 引脚

现在，让我们将你从学习 Arduino 中获得的知识应用于构建一个带有 Arduino 和传感器的传感器节点。

## 项目：构建 Arduino 温度传感器

在这个项目中，你将构建一个更复杂的 Arduino 托管传感器节点。这个项目不仅演示了如何使用 Arduino 托管传感器，还提供了一个为什么你需要微控制器来托管某些类型传感器的示例。在这种情况下，DHT22 传感器是一个具有自己协议的数字传感器，需要一些逻辑来正确解释，因此使其使用更复杂。稍后，你将看到一个可以直接连接到 XBee 模块的简单模拟传感器的示例。

这个项目使用 DHT22 温度和湿度传感器，通过面包板连接到 Arduino。DHT22 是一个简单的数字传感器，产生数字信号。它需要一个电阻从数据引脚拉高到电压。在这种情况下，上拉确保数据值被“拉高”到电压级别，以确保在电线上的有效逻辑电平。

让我们直接跳到连接硬件。

注意

此示例改编自 Adafruit 网站上的一个示例（[`http://learn.adafruit.com/dht`](http://learn.adafruit.com/dht)）。

### 硬件设置

此项目所需的硬件包括 Arduino、DHT22 湿度和温度传感器、面包板、4.7K 欧姆电阻（颜色：黄色、紫色、红色、金色）和面包板跳线。

提示

如果你遇到困难或需要更多信息，Adafruit 网站上有一个优秀的教程。

首先，将你的 Arduino 放在面包板旁边。将 DHT22 传感器插入面包板的一侧，如图 6-21 所示。请经常参考此图，并在给 Arduino 供电或连接到笔记本电脑之前检查你的连接。你想要避免在电气混沌理论中进行意外实验。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig21_HTML.jpg](img/313992_2_En_6_Fig21_HTML.jpg)

图 6-21

连接 DHT22

接下来，将 Arduino 的电源连接到面包板。使用一根跳线将 Arduino 上的 5V 引脚连接到面包板电源轨，另一根跳线将 Arduino 上的地（GND）引脚连接到面包板的地轨。放置好这些线后，你就可以连接传感器了。你使用四个引脚中的三个，如表 6-1 所示。

表 6-1

DHT22 连接

| 引脚 | 连接到 |

| --- | --- |

| 1 | +5V，电源和数据引脚之间的 4.7K 欧姆电阻（强上拉） |

| 2 | Arduino 的 7 号引脚，4.7K 欧姆电阻 |

| 3 | 没有连接 |

| 4 | 地 |

接下来，将传感器的地和电源连接到面包板的电源和地轨。然后，将传感器上的数据引脚连接到 Arduino 的 7 号引脚。还有一个最后的连接：你使用一个 4.7K 欧姆的上拉电阻连接到数据线和面包板的电源轨。

### 软件设置

要使用 DHT22 与 Arduino 配合，您需要拥有最新的 DHT22 库。您可以直接通过 Arduino IDE 的库管理器安装该库。打开 Arduino IDE，然后打开一个新的草图，从菜单中选择 *Sketch* ➤ *Include Library* ➤ *Manage Libraries…*。图 6-22 显示了库管理器。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig22_HTML.jpg](img/313992_2_En_6_Fig22_HTML.jpg)

图 6-22

库管理器

库管理器连接到服务器并下载最新目录可能需要一点时间。完成后，您可以在右上角的文本框中输入`DHT22`并按`ENTER`键。这将搜索库目录中所有匹配的库。

从 Adafruit 中选择 DHT 传感器库并点击`Install`。如果您被提示安装支持库，请点击`Install all`以确保安装所有必需的库，如图 6-23 所示。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig23_HTML.jpg](img/313992_2_En_6_Fig23_HTML.jpg)

图 6-23

安装所有库

现在，您已经配置了硬件并设置了 DHT22 库，让我们编写一些代码！

### 编写草图

像任何草图一样，我们需要在引言中包含一些库，定义一些常量，并实例化 DHT 对象。在这里，您包含`DHT`库头文件，将传感器的数据引脚定义为 Arduino 上的 7 号引脚，添加一个 5 秒的延迟常量，并实例化 DHT 类的实例。由于库支持多种类型的 DHT 传感器，我们还需要使用库中声明的特殊类型。例如，为了告诉库使用 DHT22 传感器，我们将类型设置为`DHT22`。以下是为草图设置的引言：

```
#include "DHT.h"
#define DHTPIN 7          // DHT2 数据在 7 号引脚
#define read_delay 5000   // 5 秒
#define DHTTYPE DHT22     // DHT 22 (AM2302)
DHT dht(DHTPIN, DHTTYPE);
```

接下来，我们需要实例化 DHT 类。我们通过传递我们想要使用的引脚和 DHT 类型来实现这一点。

```
DHT dht(DHTPIN, DHTTYPE);
```

DHT22 有其自己的数据通信协议。幸运的是，Adafruit 的库使得从传感器读取数据变得简单。要读取数据，您只需调用适当的方法，如表 6-2 所示，该方法返回值以便您可以将它保存到变量中。

表 6-2

DHT 库的数据方法

| 方法 | 描述 |

| --- | --- |

| `dht.readHumidity()` | 读取湿度 |

| `dht.readTemperature()` | 以摄氏度读取温度 |


| `dht.readTemperature(true)` | 以华氏度读取温度 |
| `dht.computeHeatIndex(temp_c, humidity, false)` | 获取摄氏度下的热指数 |
| `dht.computeHeatIndex(temp_c, humidity, true)` | 获取华氏度下的热指数 |

了解这些后，我们只需要调用这些方法，将数据保存到变量中，然后打印出来。为了使草图简单整洁，我们可以将此逻辑放在一个名为`read_data()`的方法中。列表 6-2 显示了完成的`read_data()`方法。

```
void read_data() {
  // 读取湿度
  float humidity = dht.readHumidity();
  // 以摄氏度读取温度
  float temp_c = dht.readTemperature();
  // 以华氏度读取温度（isFahrenheit = true）
  float temp_f = dht.readTemperature(true);
  // 检查错误并在任何变量没有值时返回
  if (isnan(temp_c) || isnan(temp_f) || isnan(humidity)) {
    Serial.println("ERROR: Cannot read all data from DHT-22.");
    return;
  }
  // 计算摄氏度下的热指数
  float hi_c = dht.computeHeatIndex(temp_c, humidity, false);
  // 计算华氏度下的热指数
  float hi_f = dht.computeHeatIndex(temp_f, humidity, true);
  Serial.print("Humidity: ");
  Serial.print(humidity);
  Serial.print("%, ");
  Serial.print(temp_c);
  Serial.print("C, ");
  Serial.print(temp_f);
  Serial.println("F ");
  Serial.print("      Heat Index: ");
  Serial.print(hi_c);
  Serial.print("C, ");
  Serial.print(hi_f);
  Serial.println("F ");
}
```

列表 6-2 `read_data()`方法

请注意，代码相当简单。我们只是读取值，然后使用`Serial.print()`和`Serial.println()`方法将数据写入串行监视器。

唯一剩下的是`setup()`和`loop()`方法。`setup()`方法简单地初始化`Serial`和`dht`类。`loop()`方法使用延迟并调用`read_data()`方法。列表 6-3 显示了完成的草图。

```
/*
《传感器网络》第二版
传感器网络示例 Arduino 托管传感器节点
此传感器节点使用 DHT22 传感器读取温度和湿度，并将结果打印到串行监视器中。
*/
#include "DHT.h"
#define DHTPIN 7          // DHT2 数据在 7 号引脚
#define read_delay 5000   // 5 秒
#define DHTTYPE DHT22     // DHT 22 (AM2302)
DHT dht(DHTPIN, DHTTYPE);

void read_data() {
  // 读取湿度
  float humidity = dht.readHumidity();
  // 以摄氏度读取温度
  float temp_c = dht.readTemperature();
  // 以华氏度读取温度（isFahrenheit = true）
  float temp_f = dht.readTemperature(true);
  // 检查错误并在任何变量没有值时返回
  if (isnan(temp_c) || isnan(temp_f) || isnan(humidity)) {
    Serial.println("ERROR: Cannot read all data from DHT-22.");
    return;
  }
  // 计算摄氏度下的热指数
  float hi_c = dht.computeHeatIndex(temp_c, humidity, false);
  // 计算华氏度下的热指数
  float hi_f = dht.computeHeatIndex(temp_f, humidity, true);
  Serial.print("Humidity: ");
  Serial.print(humidity);
  Serial.print("%, ");
  Serial.print(temp_c);
  Serial.print("C, ");
  Serial.print(temp_f);
  Serial.println("F ");
  Serial.print("      Heat Index: ");
  Serial.print(hi_c);
  Serial.print("C, ");
  Serial.print(hi_f);
  Serial.println("F ");
}

void setup() {
  Serial.begin(115200);  // 设置串行端口速度
  dht.begin();
  delay(1000);
  Serial.println("Welcome to the DHT-22 Arduino example!\n");
}

void loop() {
  delay(read_delay);
  read_data();
}
```

列表 6-3 完成的草图：读取 DHT-22 传感器

如果您还没有这样做，请通过点击*New menu*按钮或选择*File* ➤ *New*来打开一个新的 Arduino 草图。现在您可以编译、上传并测试项目。您可以将其命名为任何您喜欢的名称，例如`dht22_example.ino`。

### 测试执行

执行草图意味着将其上传到您的 Arduino 并观察其运行。如果您还没有连接 Arduino，您现在可以这样做。

我喜欢先编译草图。点击 Arduino 应用程序左侧的勾选标记，并观察底部消息屏幕中的输出。如果您看到错误，修复它们并重新尝试编译。常见的错误包括缺少 DHT22 库（可能需要重新启动 Arduino 应用程序）、键入错误、语法错误等。一旦一切编译正确，您就可以通过点击工具栏上的*上传*按钮来上传您的草图。

上传完成后，立即通过点击工具栏右侧的按钮打开串行监视器。观察 Arduino 消息。列表 6-4 显示了您应该看到的典型输出。

```
欢迎使用 DHT-22 Arduino 示例！
湿度：48.00%，18.20C，64.76F
体感温度：17.33C，63.19F
湿度：50.00%，18.30C，64.94F
体感温度：17.49C，63.48F
湿度：51.80%，19.10C，66.38F
体感温度：18.42C，65.15F
湿度：53.60%，20.20C，68.36F
体感温度：19.67C，67.42F
湿度：53.20%，21.40C，70.52F
体感温度：20.98C，69.77F
湿度：51.50%，22.10C，71.78F
体感温度：21.71C，71.08F
湿度：50.00%，22.50C，72.50F
体感温度：22.11C，71.80F
湿度：48.50%，22.60C，72.68F
体感温度：22.18C，71.93F
```

列表 6-4 DHT22 传感器草图输出

如果您看到类似的输出，恭喜！您刚刚构建了您的第一个 Arduino 托管传感器节点。这是构建传感器网络的重要一步，因为您现在有了开始构建更复杂、无线传感器节点和聚合节点的工具。

让我们进一步将 Arduino 传感器体验提升一步，并添加 XBee 模块，以便将传感器放置在 Arduino 之外。这有效地展示了 Arduino 如何远程托管多个传感器节点，从而成为传感器网络中的聚合节点。

## 项目：使用 Arduino 作为 XBee 传感器节点的数据收集器

本项目结合了您在本章和第 2 章、第 4 章中学到的关于 Arduino 和 XBee 的知识。更具体地说，您使用 Arduino 和一个远程传感器，该传感器通过 XBee 模块将传感器与 Arduino 连接。我们将重用第 4 章中的 XBee 传感器节点，并使用 Arduino 来读取数据。

### XBee 传感器节点

按照第 4 章的文本创建 XBee 传感器节点。提醒一下，该节点如图 6-24 所示构建。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig24_HTML.jpg](img/313992_2_En_6_Fig24_HTML.jpg)

图 6-24 XBee 传感器节点

如果您尚未配置第 4 章中的传感器节点或需要重置模块，您应该首先确保已加载最新固件，并使用表 6-3 中所示的设置。请注意，您不需要第 4 章中的*IR*设置，但如果您想重用该章节中使用的模块，那是可以的。

表 6-3 XBee 传感器节点选项和值



| 代码 | 设置名称 | 描述 | 值 |
| --- | --- | --- | --- |
| D3 | AD3/DIO3 | 触发模拟或数字数据记录 | 2—ADC |
| ID | PAN ID | 网络 ID | 8088 |
| IR | I/O 采样率 | 发送数据等待时间 | 3A98—15,000ms |
| NI | 节点标识符 | 节点名称 | TMP36 |
| V+ | 供电电压阈值 | 供电电压 | FFFF (始终发送) |

请注意，与第 5 章的项目不同，我们必须设置 I/O 采样率。这是因为我们将要使用的库没有搜索 ZigBee 网络以查找我们的远程节点的能力。相反，在本项目中，Arduino 将轮询，直到 IO 样本被发送到协调器节点。因此，我们已经看到了从 ZigBee 网络获取数据两种不同的方式——直接从节点请求数据（第 5 章）和轮询从节点发送的数据（本章）。

### 协调器节点

协调器节点应使用最新固件和表 6-4 中所示的设置进行类似配置。

表 6-4 XBee 协调器选项和值

| 代码 | 设置名称 | 描述 | 值 |
| --- | --- | --- | --- |
| ID | PAN ID | 网络 ID | 8088 |
| NI | 节点标识符 | 节点名称 | Coordinator |

现在，您不需要安装 XBee 模块。您需要配置其设置。您将在下一节中这样做。

现在，让我们设置 Arduino 和 XBee。

### 带 XBee 护罩的 Arduino

您可以使用 Arduino 从 XBee 传感器节点读取数据。这为您提供了一个使用 Arduino 作为从 XBee 传感器节点收集传感器数据的聚合器（收集器）的示例。让我们设置一个带有 XBee 的 Arduino。本项目演示了如何使用 Arduino 通过 XBee 接收数据，但您也可以通过 XBee 发送数据。

#### 硬件设置

本节中的示例设置使用典型的 Arduino（Uno、Leonardo 等）板，该板支持标准扩展板。虽然使用专门设计用于接受 XBee 模块的扩展板并非必需，但大多数 XBee 扩展板都是为了使使用 XBee 更方便而设计的。换句话说，你不必担心如何将 XBee 连接到 Arduino。图 6-25 显示了带有 SparkFun XBee 扩展板的 Arduino。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig25_HTML.jpg](img/313992_2_En_6_Fig25_HTML.jpg)

图 6-25 Arduino XBee 扩展板（由 SparkFun 提供）

我使用这个扩展板来演示如何与 XBee 模块进行通信。如果你决定使用另一个扩展板，请确保查阅该扩展板的文档，了解如何使用它的示例，并将其与本项目中的代码进行比较。进行适当的修改（硬件连接和代码修改），以确保你的项目能够与你的扩展板正确工作。

该扩展板允许你选择使用 Arduino 板上的串行电路（UART^(⁵¹))通过数字引脚 0 和 1 与 Arduino 进行通信。但这些引脚也用于通过 Arduino IDE 通过 USB 与 Arduino 进行通信时。幸运的是，SparkFun XBee 扩展板有一个小开关，允许你选择使用引脚 2 和 3。你使用这个选项是为了能够编写一个脚本，通过 XBee 从扩展板读取数据，同时仍然连接到 Arduino IDE 并使用串行监视器。但有一个问题：只有一个 UART 可用。你必须使用软件串行库来模拟第二个串行连接。软件串行库包含在 Arduino IDE 中。你将在“软件设置”部分看到如何做到这一点。

提示：如果你使用的是不同的 XBee 扩展板，你应该查阅该扩展板的文档，并按照说明使用引脚。有些扩展板是硬连接的。

如果你不想使用扩展板，你可以像之前那样将 XBee 连接到 Arduino。在这种情况下，你使用 SparkFun 的 XBee 分线板与面包板配合使用。图 6-26 显示了将 XBee Explorer Regulated 分线板连接到 Arduino 的接线图。注意，你使用 Arduino 的 5V 引脚。如果你使用的是非稳压分线板，你应该使用 3.3V 引脚。在给项目通电之前，始终要检查你使用的任何组件的最大电压。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig26_HTML.jpg](img/313992_2_En_6_Fig26_HTML.jpg)

图 6-26 通过 SparkFun XBee 分线板将 XBee 连接到 Arduino

注意：这两种方法都可以用于本项目。

无论你选择哪种方法，都要将 XBee 协调器模块从 USB 适配器上取下，插入到 XBee 扩展板或 XBee Explorer Regulated 分线板中。现在硬件已经准备好了，让我们设置你的 Arduino 环境并编写一个草图来读取 XBee 传感器节点的数据。

#### 软件设置

像大多数传感器一样，我们需要一个库来连接并读取数据。幸运的是，有一个很好的 Arduino XBee 串行库。我们像安装 DHT22 库一样安装它，通过打开一个新的草图，从菜单中选择 *Sketch* ➤ *Include Library* ➤ *Manage Libraries…*，然后搜索 XBee，并安装 Andrew Rapp 提供的库。图 6-27 显示了带有正确库选择的库管理器。通过点击 *Install* 安装它。

![../images/313992_2_En_6_Chapter/313992_2_En_6_Fig27_HTML.jpg](img/313992_2_En_6_Fig27_HTML.jpg)

图 6-27 加载 XBee Arduino 库

一旦安装了库并重新启动了 Arduino IDE，你就可以编写读取 XBee 数据的脚本。该库为每个流行的 XBee 数据包提供了类，用于向或从 XBee 发送和接收数据。本项目使用 IO 示例类，因为你知道这是本项目唯一感兴趣使用的包。

你需要创建草图的几个部分。使用 XBee 库比编写自己的通信方法更容易，但该库有某些设置步骤和方法，你需要使用它们来读取数据包。

首先，让我们包含 XBee 和软件串行库的头文件。回想一下，软件串行库是 Arduino IDE 的一部分：

```
#include 
#include 
```

现在你必须定义你用于与 XBee 模块通信的引脚。你使用串行监视器作为输出设备，所以你需要使用替代引脚。在这种情况下，你使用引脚 2 和 3 进行接收和传输连接。你需要定义这些并初始化软件串行库，并使用它来与 XBee 通信。以下是需要定义的内容：

```
uint8_t recv = 8;
uint8_t trans = 9;
SoftwareSerial soft_serial(recv, trans);
```

接下来，你必须实例化 XBee 库和辅助类。在这种情况下，你需要 I/O 数据样本包的辅助类：

```
XBee xbee = XBee();
ZBRxIoSampleResponse ioSample = ZBRxIoSampleResponse();
```

现在我们准备好编写启动代码。对于本项目，你必须初始化软件串行库，并将其传递给 XBee 库以用于与 XBee 模块通信。你还需要初始化默认的串行类，以便你可以在代码的后续部分使用 `print()` 语句显示读取的数据。以下显示了完整的 `setup()` 方法：

```
void setup() {
Serial.begin(9600);
while (!Serial);   // Leonardo boards need to wait for Serial to start
soft_serial.begin(9600);
xbee.setSerial(soft_serial);
}
```

注意带有 while 循环的行。你需要添加这个循环以供 Leonardo 板使用。如果你省略这个循环并在 Leonardo 板上运行草图，XBee 可能无法正常工作。添加这个循环以允许 Leonardo 有足够的时间启动 Serial 实例。

现在让我们编写你用来从数据包中读取数据的方法。你将在稍后学习如何从 XBee 读取数据包。首先，让我们看看如何获取数据包的源地址。以下是如何做到这一点的代码：

```
void get_address(ZBRxIoSampleResponse *ioSample) {
Serial.print("Received data from address: ");
Serial.print(ioSample->getRemoteAddress64().getMsb(), HEX);
Serial.print(ioSample->getRemoteAddress64().getLsb(), HEX);
Serial.println("");
}
```


请注意，您只需使用`ioSample`类实例并调用`getRemoteAddress64().getMsb()`方法。实际上，这是一个对子类（`RemoteAddress64`）及其方法`getMsb()`的调用。这返回 64 位地址的最高字节（高 16 位）。您使用`getRemoteAddress64().getLsb()`调用以相同的方式获取最低有效位。然后您打印这些值，指定您想以十六进制格式打印它们。如果您正在从多个 XBee 节点读取数据，那么为每个地址应用一个名称将很有用，例如“卧室”或“客厅”。我将这个练习留给你。

接下来，您想读取数据负载。在这种情况下，您想读取从 XBee 传感器节点发送到 XBee 协调器的温度数据。以下是需要执行此操作的代码。您使用之前讨论的公式将传感器读取的毫伏值转换为摄氏度温度，然后将其转换为华氏度。

```
void get_temperature(ZBRxIoSampleResponse *ioSample) {
float adc_data = ioSample->getAnalog(3);
Serial.print("Temperature is ");
float temperatureC = ((adc_data * 1200.0 / 1024.0) - 500.0) / 10.0;
Serial.print(temperatureC);
Serial.print("c, ");
float temperatureF = ((temperatureC * 9.0)/5.0) + 32.0;
Serial.print(temperatureF);
Serial.println("f");
}
```

最后，您需要从数据包中读取供电电压。在这种情况下，供电电压出现在数据样本之后。因为您知道只有一个数据样本（通过模拟样本掩码），所以您知道模拟电压出现在校验和之前。遗憾的是，目前没有方法可以从 XBee 库中的 I/O 样本包中获取该信息。然而，并非一切都已失去，因为库的作者将数据存储在一个数组中，并为您提供了一个子类，您可以使用它来获取原始数据。在这种情况下，您想从数据中获取字节 17（最高字节）和 18（最低字节）。您知道这些是您从帧类型之后的字节开始计数的索引。有关详细信息，请参阅表 6-5。

与温度数据一样，您必须使用之前讨论的公式将读取的值转换为伏特。以下是需要读取、转换和显示 XBee 传感器节点供电电压的代码。请注意，您将最高字节左移 8 位，以便可以保留 16 字节的浮点值。

```
void get_supply_voltage() {
Serial.print("Supply voltage is ");
int ref = xbee.getResponse().getFrameData()[17] << 8;
ref += xbee.getResponse().getFrameData()[18];
float volts = (float(ref) * float(1200.0 / 1024.0))/1000.0;
Serial.print(" = ");
Serial.print(volts);
Serial.println(" volts.");
}
```

花些时间检查计算。在这个例子中，您将 XBee 传感器节点读取并发送的电荷转换为摄氏度，然后再将其转换为华氏度。您还将供电电压转换为伏特，以便更容易阅读。所有这些值都发送到串行监视器以在测试期间提供反馈。

一旦实现了这些方法，您将读取 XBee 数据的代码放置在`loop()`方法中，调用这些方法来解码数据并将其打印到串行监视器。

因为`loop()`方法被反复调用，所以您使用 XBee 类方法来读取数据包，然后确定数据包是否是 I/O 数据样本包。如果是，您从数据包中读取数据。如果不是，您在串行监视器中打印出接收到的数据包帧类型，以便 Arduino 可以继续读取数据而不是停止。以下是需要完成的`loop()`方法：

```
void loop() {
xbee.readPacket();
if (xbee.getResponse().isAvailable()) {
if (xbee.getResponse().getApiId() == ZB_IO_SAMPLE_RESPONSE) {
xbee.getResponse().getZBRxIoSampleResponse(ioSample);
// 读取并显示数据
get_address(&ioSample);
get_temperature(&ioSample);
get_supply_voltage();
}
else {
Serial.print("Expected I/O Sample, but got ");
Serial.print(xbee.getResponse().getApiId(), HEX);
}
} else if (xbee.getResponse().isError()) {
Serial.print("Error reading packet.  Error code: ");
Serial.println(xbee.getResponse().getErrorCode());
}
}
```

请注意，在代码中您检查数据包是否可用；如果可用，则读取它。如果读取的数据包是正确的帧类型，在这种情况下是`ZB_IO_SAMPLE_RESPONSE`，则从数据包中读取数据并显示它。如果数据包不是正确的数据包，您将打印出接收到的数据包帧类型。如果读取数据包时出现错误，您将捕获该错误并在最后的 else 中将其显示到串行监视器。

请注意`ZB_IO_SAMPLE_RESPONSE`条件代码块的内容。您首先使用读取的数据初始化 I/O 数据样本类，然后读取发送数据包的 XBee 的地址，然后执行温度和参考电压的计算。

一旦理解了到目前为止的代码，请创建一个新的文件，并将信息输入到新的草图窗口中。列表 6-5 显示了 Arduino XBee 接收器项目的完成草图。此代码也可在 Apress 网站上找到，该书的源代码链接。

# 传感器网络示例 Arduino 接收节点

此项目演示了如何从 XBee 传感器节点接收传感器数据。它使用带有安装了 XBee 协调器的 XBee 盾的 Arduino。

注意：此草图是从 Andrew Rapp 创建的 XBee 库中的示例改编的。

```cpp
#include <XBee.h>
#include <SoftwareSerial.h>

// 设置 XBee 盾的引脚定义
uint8_t recv = 2;
uint8_t trans = 3;
SoftwareSerial soft_serial(recv, trans);

// 创建 XBee 库的实例
XBee xbee = XBee();

// 创建 IO 样本类的实例
ZBRxIoSampleResponse ioSample = ZBRxIoSampleResponse();

void setup() {
  Serial.begin(9600);
  while (!Serial);   // Leonardo 板需要等待串行启动
  soft_serial.begin(9600);
  xbee.setSerial(soft_serial);
  Serial.println("Hello. Welcome to the Arduino XBee Data Aggregator.");
}

// 获取地址并打印它
void get_address(ZBRxIoSampleResponse *ioSample) {
  Serial.print("Received data from address: ");
  Serial.print(ioSample->getRemoteAddress64().getMsb(), HEX);
  Serial.print(ioSample->getRemoteAddress64().getLsb(), HEX);
  Serial.println("");
}

// 获取温度并打印它
void get_temperature(ZBRxIoSampleResponse *ioSample) {
  float adc_data = ioSample->getAnalog(3);
  Serial.print("Temperature is ");
  float temperatureC = ((adc_data * 1200.0 / 1024.0) - 500.0) / 10.0;
  Serial.print(temperatureC);
  Serial.print("c, ");
  float temperatureF = ((temperatureC * 9.0)/5.0) + 32.0;
  Serial.print(temperatureF);
  Serial.println("f");
}

// 获取供电电压并打印它
void get_supply_voltage() {
  Serial.print("Supply voltage is ");
  int ref = xbee.getResponse().getFrameData()[17] << 8;
  ref += xbee.getResponse().getFrameData()[18];
  float volts = (float(ref) * float(1200.0 / 1024.0))/1000.0;
  Serial.print(" = ");
  Serial.print(volts);
  Serial.println(" volts.");
}

void loop() {
  // 尝试读取数据包
  xbee.readPacket();

  if (xbee.getResponse().isAvailable()) {
    // got something
    if (xbee.getResponse().getApiId() == ZB_IO_SAMPLE_RESPONSE) {
      // 获取数据包
      xbee.getResponse().getZBRxIoSampleResponse(ioSample);

      // 读取并显示数据
      get_address(&ioSample);
      get_temperature(&ioSample);
      get_supply_voltage();
    }
    else {
      Serial.print("Expected I/O Sample, but got ");
      Serial.print(xbee.getResponse().getApiId(), HEX);
    }
  } else if (xbee.getResponse().isError()) {
    Serial.print("Error reading packet.  Error code: ");
    Serial.println(xbee.getResponse().getErrorCode());
  }
}
```

列表 6-5 Arduino XBee 接收器

在将草图上传到 Arduino 之前，请花些时间确保草图可以编译。记住，一旦上传了草图，它就开始运行。将其保存为`xbee_sensor.ino`。

### 测试最终项目

为了测试项目，请确保首先启动 Arduino，然后是 XBee 传感器节点。启动 Arduino，上传草图，然后打开串行监视器。你应该会观察到 XBee 调节型扩展板上的链路灯闪烁，因为 XBee 节点被 Arduino 上的协调器接受并添加到网络中。大约 5 秒内，XBee 传感器节点开始发送数据。当发生这种情况时，Arduino 草图应该开始在串行监视器中打印语句。列表 6-6 显示了你在串行监视器中应该看到的输出示例。

```
Hello. 欢迎来到 Arduino XBee 数据聚合器。
从地址：13A2004192DB79 接收数据
温度是 12.46c，54.43f
供电电压是 = 3.83 伏特。
从地址：13A2004192DB79 接收数据
温度是 11.76c，53.16f
供电电压是 = 3.83 伏特。
从地址：13A2004192DB79 接收数据
温度是 12.46c，54.43f
供电电压是 = 3.82 伏特。
从地址：13A2004192DB79 接收数据
温度是 12.46c，54.43f
供电电压是 = 3.83 伏特。
从地址：13A2004192DB79 接收数据
温度是 12.34c，54.22f
供电电压是 = 3.83 伏特。
从地址：13A2004192DB79 接收数据
温度是 12.46c，54.43f
供电电压是 = 3.82 伏特。
从地址：13A2004192DB79 接收数据
温度是 12.46c，54.43f
供电电压是 = 3.82 伏特。
从地址：13A2004192DB79 接收数据
温度是 12.46c，54.43f
供电电压是 = 3.82 伏特。
从地址：13A2004192DB79 接收数据
温度是 12.46c，54.43f
供电电压是 = 3.82 伏特。
```

列表 6-6 XBee Arduino 草图样本输出

你看到了类似的内容吗？如果是这样，你做得很好，现在你已经拥有了构建传感器节点和基于 Arduino 的传感器数据聚合器的基本组件。

如果你在串行监视器中没有看到任何输出，不要慌张。相反，请仔细检查 Arduino 上的 XBee 是否正确连接，以及你在草图中是否使用了正确的引脚，这些引脚对应于你使用的 XBee 扩展板如何连接到 Arduino（并非所有扩展板都使用像 SparkFun 扩展板那样的 2 号和 3 号引脚）。提示：检查你的扩展板文档。

如果所有这些都正确，请确保你正在使用连接到 Arduino 的 XBee 上的协调器 API 固件和连接到 XBee 传感器节点的路由器 API 固件。如果你仍然有问题，请回到上一个项目，确保传感器节点仍然正常工作。

你还可以尝试关闭 Arduino 和 XBee 传感器节点；然后打开 Arduino，等待大约 10 秒，然后打开 XBee 传感器节点。有时握手过程和网络加入会停滞，一段时间内没有任何事情发生。按照这个顺序关闭和打开 XBee 确保它会重新尝试配置。

另一方面，也许你正在接收数据，但它不正确——温度读数远远低于实际环境。我曾在使用连接到 TMP36 数据引脚的线时意外移除了该线而遇到这种情况。底线是始终检查并重新检查你的接线。

### 更多乐趣

如果你想扩展项目，你可以添加第二个 XBee 传感器节点，并修改 Arduino 草图以为每个节点提供位置。例如，你可以将一个节点标记为“办公室”，另一个标记为“厨房”。草图应该记录（写入串行监视器）传感器的位置以及从 XBee 接收的传感器数据。

## 零件购物清单

完成本章中的项目需要一些零件。它们在表 6-5 中列出。

表 6-5 所需零件

| 项目 | 供应商 | 估计成本 USD | 需要数量 |
| --- | --- | --- | --- |
| LED（任何颜色） | [`www.sparkfun.com/products/9592`](http://www.sparkfun.com/products/9592) | $0.35 | 1 |

| 推杆按钮（面包板安装） | [`www.sparkfun.com/products/97`](http://www.sparkfun.com/products/97) | $0.35 | 1 |
| 面包板（非迷你型） | [`www.sparkfun.com/products/9567`](http://www.sparkfun.com/products/9567) | $5.95 | 1 |
| 面包板跳线 | [`www.sparkfun.com/products/8431`](http://www.sparkfun.com/products/8431) | $3.95 | 1 |
| [`www.adafruit.com/product/758`](http://www.adafruit.com/product/758) |
| DHT22 | [`www.sparkfun.com/products/10167`](http://www.sparkfun.com/products/10167) | $9.95 | 1 |
| [`www.adafruit.com/products/385`](http://www.adafruit.com/products/385) |
| 150 欧姆电阻 | 大多数在线和零售店 | 不等 | 1 |
| 4.7K 欧姆电阻 | 大多数在线和零售店 | 不等 | 1 |
| 10K 欧姆电阻 | 大多数在线和零售店 | 不等 | 1 |
| Arduino XBee 扩展板 | [`www.sparkfun.com/products/10854`](http://www.sparkfun.com/products/10854) | $24.95 | 1 |
| XBee-ZB（ZB）系列 2、2.5 或 3 | [`www.sparkfun.com`](http://www.sparkfun.com) | $25.00+ | 2 |
| [`www.adafruit.com`](http://www.adafruit.com) |
| [`www.makershed.com`](http://www.makershed.com) |
| TMP36 传感器 | [`www.sparkfun.com/products/10988`](http://www.sparkfun.com/products/10988) | $1.50 | 1 |
| [`www.adafruit.com/products/165`](http://www.adafruit.com/products/165) |
| 面包板电源 | [`www.sparkfun.com/products/10804`](http://www.sparkfun.com/products/10804) | $14.95 | 1 |
| 墙上电源（6V-12V） | [`www.sparkfun.com/products/15314`](http://www.sparkfun.com/products/15314) | $5.95 | 1 |
| 0.10mF 电容器 | [`www.sparkfun.com/products/8375`](http://www.sparkfun.com/products/8375) | $0.25 | 1 |
| XBee Explorer 调节型带引脚 | [`www.sparkfun.com/products/11373`](http://www.sparkfun.com/products/11373) | $9.95 | 1 |
| Breakaway male headers（可选） | [`www.adafruit.com/products/392`](http://www.adafruit.com/products/392) | $4.95 | 1 |
| Arduino Uno（任何支持扩展板的） | 各种 | $25.00 以上 | 1 |
| SparkFun XBee 扩展板 | [`www.sparkfun.com/products/10854`](http://www.sparkfun.com/products/10854) | $24.95 | 1 |
| 焊接铁和焊料（可选） | 大多数在线和零售店 | 不等 | 1 |

## 摘要

本章涵盖了大量的内容。你探索了 Arduino 平台，包括可用的多种形式以及如何编写草图（程序）来控制 Arduino。我还展示了如何使用温度和湿度传感器通过 Arduino 托管传感器。

你将第 2 章和 4 章中关于 XBee 的信息应用于创建一个读取温度数据的 XBee 传感器节点。然后你设置了一个带有 XBee 协调器的 Arduino 来接收从 XBee 传感器节点接收的传感器数据并在串行监视器中显示它。

在下一章中，你将发现各种机制来存储传感器数据，无论是在板上还是在云端。

脚注 1 2 3