# 9. 介绍 Grove

到目前为止，在本书中，我们已经学习了如何使用两个离散组件在面包板上构建电子项目，而不需要太多的焊接。我们看到了几个示例和三个项目，展示了如何使用离散组件和模块构建电子解决方案。

虽然我们可以继续使用面包板和跳线构建我们的电子项目，但还有更好的替代方案。有一些组件系统旨在通过提供模块化布线系统来统一布线，以连接模块。其中一个已经存在一段时间，并且可以与 Pico 一起使用的组件系统称为 Grove。

Grove 组件系统提供了一系列模块，我们可以通过使用极性连接器（你不能错误地插入）将硬件连接起来来构建项目。Grove 扩展了构建更复杂项目的可能性，让你可以专注于项目的代码。

在本章和接下来的三个章节中，我们将探索来自 Seeed Studio 的第三个组件系统 Grove（[`https://wiki.seeedstudio.com/Grove/`](https://wiki.seeedstudio.com/Grove/))。

## 概述

在本节中，我们将发现 Grove 组件系统。我们将了解系统的功能和限制，以及可用组件的示例。本章还包括有关如何在项目中开始使用组件的详细信息。

Grove 旨在通过使用包含传感器、输入、输出和其他功能的可插拔模块来加快构建项目的速度。与其他组件系统不同，Grove 组件系统支持多种协议^(¹⁴)，这些协议在相同的布线集合上运行！

Grove 支持模拟、数字、I2C、SPI 和通用异步接收器/发送器（UART^(¹⁵))协议。此外，Grove 使用相同的布线和连接器支持所有这些协议，因此不需要记住哪些电缆与哪些协议匹配。太酷了！

现在我们已经知道了 Grove 支持哪些协议以及电缆是如何布线的，让我们看看 Grove 组件系统如何简化模块的使用。

### Grove 组件系统

Grove 是由 Seeed Studio 于 2010 年创建和发布的（`seeedstudio.com`）。他们想要创建一个开源的、模块化的组件系统，以简化快速原型设计。但他们没有止步于此。他们继续改进和开发更多模块，包括一个令人印象深刻的模块系列，这些模块包含包含传感器、输入设备、输出设备等的小电路。他们还生产了许多平台的主适配器。

注意

Seeed Studio 还使用术语“分线板”来指代主适配器。

每个主适配器支持许多与主板功能相匹配的 Grove 连接器。如果主板支持 Grove 支持的所有协议，主适配器将为每个协议提供多个连接器。

这些主适配器只需连接到你的主板，就可以使用 Grove 模块，而无需额外的电子设备，如面包板和离散组件，无需焊接。

Grove 布线系统不是为级联设计的。相反，Grove 模块直接连接到主适配器。因此，连接形成了一个“星”布局，其中模块插入到主适配器上的一个连接器中。这就是为什么大多数主适配器都有很多 Grove 连接器。我们将在后面的部分中看到一些主适配器的示例。

每个 Grove 模块都是自包含的；所有支持电气组件都位于一个小型 PCB（实际上大多数是漂亮的蓝色）上，尺寸各异。你所需要做的就是使用 Grove 电缆将模块连接到你的主适配器，你的硬件就完成了。

#### 功能

Grove 系统的功能包括以下内容：

*   支持四种协议（I2C、数字、模拟和 UART）的模块化布线

*   简单、极性连接器（没有错误或反向连接^(¹⁶))

*   无需焊接！

#### 它是如何工作的？

Grove 布线是极性的——你只能将电缆连接到设备的一种方式，所以你总是知道连接是正确的。Grove 使用各种长度的四线电缆，带有较大的键控连接器。因此，你不能错误地连接 Grove 电缆。很好。图 9-1 显示了典型的 Grove 电缆和连接器。

![](img/514495_1_En_9_Fig1_HTML.jpg)

图[9-1]

Grove 连接器（由 seeedstudio.com 提供）

图 9-2 显示了 Grove 连接器的特写。

![](img/514495_1_En_9_Fig2_HTML.jpg)

图[9-2]

比较 Qwiic 和 Grove 连接器（由 sparkfun.com 提供）

我们将讨论如何为每个协议使用电缆；让我们更详细地讨论这些内容。

##### I2C

回想一下第 4 章，I2C 是一种快速数字协议，它使用两根线（加上电源和地）从电路（或设备）读取数据。Grove 布线系统上的 I2C 使用所有四根线，如表 9-1 所示。

表[9-1]

Grove 电缆（I2C）

| 引脚 | 颜色 | 描述 |
| --- | --- | --- |
| 1 | 黄色 | SCL |
| 2 | 白色 | SDA |
| 3 | 红色 | VCC（电源） |
| 4 | 黑色 | GND（地） |

##### 数字

数字协议用于产生数字值的模块，通常是 0-1024 或更大的正整数。数字布线使用三根线：地线（GND）、电源（3.3V 或 5V 的 VCC）和信号线。Grove 的数字协议允许使用两根信号线（命名为 D0 和 D1），如表 9-2 所示，使用四根线中的两根。一些模块可能以这种方式标记，以指示三根信号线（D0/D1 和 D1/D2），但接口只支持两根信号线。信号线可用于输入或输出。

表 9-2

Grove 电缆（数字）

| 引脚 | 颜色 | 描述 |
| --- | --- | --- |
| 1 | 黄色 | D0 – 主要信号线 |
| 2 | 白色 | D1 – 次要信号线 |
| 3 | 红色 | VCC（电源） |
| 4 | 黑色 | GND（地） |

##### 模拟

模拟协议支持使用电压与模块通信。与数字协议一样，模拟协议也支持最多两根模拟线以及地线（GND）和电源（VCC）。第一根模拟线命名为 A0，第二根 A1。与数字协议类似，一些模块可能将模拟线标记为 A0/A1 和 A1/A2。表 9-3 显示了 Grove 电缆上的模拟协议布局。

表 9-3

Grove 电缆（模拟）

| 引脚 | 颜色 | 描述 |
| --- | --- | --- |
| 1 | 黄色 | A0 – 主要模拟线 |
| 2 | 白色 | A1 – 次要模拟线 |
| 3 | 红色 | VCC（电源） |
| 4 | 黑色 | GND（地） |

##### UART

UART 协议是一种特殊的串行协议，使用两根线进行发送（TX）和接收（RX）。引脚 1 和 2 用于这些线，其他两根是公共地线和电源线，如表 9-4 所示。

表 9-4

Grove 电缆（UART）

| 引脚 | 颜色 | 描述 |
| --- | --- | --- |
| 1 | 黄色 | RX – 串行接收 |
| 2 | 白色 | TX – 串行发送 |
| 3 | 红色 | VCC（电源） |
| 4 | 黑色 | GND（地） |

所有电缆布线相同意味着您不需要为四种协议中的每一种都准备特殊电缆，但在某些情况下，我们可能需要稍微不同的电缆。我们将在稍后的部分讨论可用的 Grove 电缆。

Grove 模块有多种尺寸，大多数只有一个 Grove 连接器，但可能根据支持的特性而包含多个其他连接器。Grove 模块设计用于使用专用电路支持单个功能。

虽然 Grove 模块的尺寸不统一，但它们符合几种格式之一，如表 9-5 所示。大多数格式支持垂直（电缆以直角插入到板上）或水平方向上的 Grove 连接器。

表 9-5

Grove 模块尺寸（由 seeedstudio.com 提供）

| 格式 | 尺寸 | 示例 |
| --- | --- | --- |
| 1x1 | 20x20mm | ![](img/514495_1_En_9_Figa_HTML.jpg) |
| 1x2 | 20x40mm | ![](img/514495_1_En_9_Figb_HTML.jpg) |
| 1x3 | 20x60mm | ![](img/514495_1_En_9_Figc_HTML.jpg) |
| 2x2 | 40x40mm | ![](img/514495_1_En_9_Figd_HTML.jpg) |
| 2x3 | 40x60mm | ![](img/514495_1_En_9_Fige_HTML.jpg) |

主机适配器具有多个 Grove 连接器，您可以使用它们连接模块（根据协议，它们有各自专用连接器）。有各种主机适配器可供各种主机板使用。这包括 Arduino、NodeMCU、Raspberry Pi Pico 等多种适配器。您可以通过访问[`https://wiki.seeedstudio.com/Grove_System/#how-to-connect-grove-to-your-board`](https://wiki.seeedstudio.com/Grove_System/#how-to-connect-grove-to-your-board)来发现最新的产品。

现在我们知道了 Grove 系统是什么以及它是如何工作的，让我们来看看一些局限性。

#### 局限性

像大多数系统一样，有一些局限性。幸运的是，这些局限性很少，只有最大或最复杂的项目可能需要关注。对于大型项目，您可能遇到的局限性是，可支持的模块最大数量受限于主机适配器上的连接数量，这通常受主机设备或主机适配器尺寸的限制。

例如，如果您想使用 Grove Pico 主机适配器，它只有两个 Grove I2C 连接器，因此只能使用两个 I2C 模块。同样，大多数 Grove 主机适配器都有有限的数字和模拟连接器数量。但是，您可以做一些事情来减轻这些局限性。Seeed Studio 提供了一些模块可以帮助解决这个问题（称为接口）。

**提示**

您可以在[`https://www.seeedstudio.com/category/Grove-c-1003.html`](https://www.seeedstudio.com/category/Grove-c-1003.html)上发现适用于各种用途的最新接口板。

例如，如果您想使用比主机适配器上可用的更多 I2C 连接，您可以使用 Grove 8 通道 I2C Hub ([`www.seeedstudio.com/Grove-8-Channel-I2C-Hub-TCA9548A-p-4398.html`](http://www.seeedstudio.com/Grove-8-Channel-I2C-Hub-TCA9548A-p-4398.html))来扩展 I2C 连接数量。使用此模块，您可以在主机适配器上使用一个 I2C 连接器，并将多达八个 I2C 模块连接到集线器。图 9-3 显示了 Grove 8 通道 I2C Hub。

![img/514495_1_En_9_Fig3_HTML.jpg](img/514495_1_En_9_Fig3_HTML.jpg)

图 9-3

Grove 8 通道 I2C Hub（由 seeedstudio.com 提供）

为了增加模拟传感器的连接数量，您可以采取不同的方法并使用模拟-数字（ADC）模块。Grove ADS1115 16 位 ADC 模块 ([`www.seeedstudio.com/Grove-ADS1115-16-bit-ADC-p-4599.html`](http://www.seeedstudio.com/Grove-ADS1115-16-bit-ADC-p-4599.html)) 允许您通过板载螺钉端子连接多达四个模拟传感器。图 9-4 显示了 Grove ADS1115 16 位 ADC 模块。

![img/514495_1_En_9_Fig4_HTML.jpg](img/514495_1_En_9_Fig4_HTML.jpg)

图 9-4

Grove ADS1115 16 位 ADC 模块（由 seeedstudio.com 提供）

另一个局限性是 Grove 电缆的长度。目前，Seeed Studio 提供的最长 Grove 电缆为 50cm。如果您需要使用更长的电缆，可以使用两个 Grove 螺钉端子模块和一套绞合对线（如以太网线）来创建自己的更长电缆。图 9-5 显示了 Grove 螺钉端子模块。

![img/514495_1_En_9_Fig5_HTML.jpg](img/514495_1_En_9_Fig5_HTML.jpg)

图 9-5

螺钉端子模块（由 seeedstudio.com 提供）

**提示**

请参阅[`https://www.seeedstudio.com/category/Grove-c-1003/accessories-c-945/cables-c-949.html`](https://www.seeedstudio.com/category/Grove-c-1003/accessories-c-945/cables-c-949.html)以获取 Seeed Studio 提供的 Grove 电缆列表。

现在我们更了解了 Grove，让我们看看可用的组件（主机适配器和模块）。

## 可用组件

Grove 系统提供了许多组件。本节重点介绍一些可用的模块类别。由于目录相当庞大，我们不会看到所有可用的组件。由于该产品已经存在一段时间，一些模块有多个版本。我们不会试图查看所有最新的模块，而是将查看更受欢迎的主适配器和模块，以及我们将在后续章节中使用的模块。图 9-6 展示了 Seeed Studio Grove 在线商店的顶级索引。如图所示，有很多类别！

![img/514495_1_En_9_Fig6_HTML.png](img/514495_1_En_9_Fig6_HTML.png)

图 9-6

Seeed Studio Grove 在线商店索引

**注意**

虽然您可能会遇到一些 Grove 组件的旧版本，但旧版本仍然可用，有时可以以折扣价购买。

### 主适配器

除了令人印象深刻的模块列表外，Seeed Studio 提供的可用主适配器列表也非常令人印象深刻。由于我们在本书中使用 Arduino 和 Raspberry Pi，让我们看看这些平台上的每个版本的适配器。

大多数用户想要用于 Raspberry Pi Pico 的主适配器名为 Grove Shield for Pico ([`www.seeedstudio.com/Grove-Shield-for-Pi-Pico-v1-0-p-4846.html`](http://www.seeedstudio.com/Grove-Shield-for-Pi-Pico-v1-0-p-4846.html))。我们在第 1 章中看到了这个主适配器。它提供了十个 Grove 连接器以及可以与 Pico 一起安装的 GPIO 引脚。图 9-7 展示了 Raspberry Pi Pico 的 Grove Shield。

![img/514495_1_En_9_Fig7_HTML.jpg](img/514495_1_En_9_Fig7_HTML.jpg)

图 9-7

Raspberry Pi Pico 的 Grove Shield（由 seeedstudio.com 提供）

请注意，最常用的 GPIO 引脚暴露在左上角。这允许您使用引脚进行额外的连接。另一个酷炫的功能！

还有其他适用于 Pico 的 Grove 主适配器。最受欢迎的是我们在第 1 章中看到的 Maker Pi Pico Base。Maker Pi Pico Base（不带 Pico）可在 Cytron 购买([`https://thepihut.com/products/maker-pi-pico-base-without-pico`](https://thepihut.com/products/maker-pi-pico-base-without-pico))。您可以选择带有 Pico 预先焊接的板或带有准备好的引脚以便您插入带有公接头的 Pico 的板。图 9-8 展示了 Maker Pi Pico Base。

![img/514495_1_En_9_Fig8_HTML.jpg](img/514495_1_En_9_Fig8_HTML.jpg)

图 9-8

Maker Pi Pico Base（不带 Pico）（由 thepihut.com 提供）

### 模块

Seeed Studio 提供了一系列包含传感器、输入、输出和显示功能的模块，类似于 Qwiic 可用的模块。然而，可用的类别和模块数量是其他系统的几倍。如此之多，以至于无法在此列出所有模块。表 9-6 列出了可用的模块类别，并提供每个类别的链接以供进一步阅读。您会发现大多数类别都有子类别，您可以探索以了解更多关于该类别的模块。所有 URL（链接）均以[`www.seeedstudio.com/category/`](http://www.seeedstudio.com/category/)开头。

表 9-6

Grove 模块类别

| 类别 | 描述 | 类别链接 |
| --- | --- | --- |
| 传感器 | 允许您采样周围世界的模块 | `Sensor-for-Grove-c-24.html` |
| LED | 包含各种形式 LED 的模块 | `leds-c-891.html` |
| 输入 | 包含允许输入数据或输入动作（如按钮）的设备的模块 | `Input-c-21.html` |
| 无线 | 支持无线技术的模块 | `wireless-c-899.html` |
| 显示 | 包含输出设备的模块 | `displays-c-929.html` |
| 执行器 | 包含产生运动、驱动电机或产生声音的设备的模块 | `actuators-c-940.html` |
| 配件 | Grove 配件，如电缆、引脚等 | `accessories-c-945.html` |

那么，这些类别中可用的模块有哪些呢？我们将使用与用于其他组件系统相同的子类别列表。您会发现 Seeed Studio 网站的组织方式略有不同，但所有这些子类别都存在：

*   *传感器*：通常包含一个传感器，该传感器在 I2C 总线上产生输出（读数或值）。例如，包括温度、湿度、压力、距离、磁力计、光和环境（气体）传感器。
*   *显示*：包含用于显示数据的输出设备的模块。例如，包括 OLED 和 LED 显示器。
*   *继电器*：包含继电器，允许您打开或关闭高功率设备。
*   *电机*：允许您控制小型电机的模块。
*   *输入*：包含一个或多个按钮、电位计、键盘或开关的模块。
*   *ADC/DAC*：提供模拟到数字转换（ADC）或数字到模拟转换（DAC）的模块，允许将其他电路集成到您的项目中。
*   *配件*：提供各种方便操作的模块，如数据记录器、加密操作等。

现在，让我们看看我们将在后续章节中使用的 Grove 模块的样本，我们将探索如何使用 Grove 系统编写物联网项目的代码，从输出设备开始。

我们将使用几个 Grove LED 模块。这些模块包含特定颜色的单个 LED。图 9-9 展示了一个 Grove LED 模块。您可以在[`https://www.seeedstudio.com/category/Grove-c-1003/leds-c-891/single-color-leds-c-914.html`](https://www.seeedstudio.com/category/Grove-c-1003/leds-c-891/single-color-leds-c-914.html)上发现所有 Grove LED 模块。

![](img/514495_1_En_9_Fig9_HTML.jpg)

图 9-9

Grove 红 LED 模块（由 seeedstudio.com 提供）

我们还将使用 LCD 屏幕进行一些项目。Grove – OLED Display 0.96" ([`www.seeedstudio.com/Grove-OLED-Display-0-96-SSD1315-p-4294.html`](http://www.seeedstudio.com/Grove-OLED-Display-0-96-SSD1315-p-4294.html)) 是一个类似我们在 Qwiic 项目中使用的精巧的小型 OLED。图 9-10 展示了 OLED 显示器。

![](img/514495_1_En_9_Fig10_HTML.jpg)

图 9-10

Grove – OLED Display 0.96" (SSD1315)（由 seeedstudio.com 提供）

The Grove Sound Sensor module ([`https://www.seeedstudio.com/Grove-Sound-Sensor-Based-on-LM358-amplifier-Arduino-Compatible.html?queryID=4e7fe5323cfe7b455a38a1b11c3889c0&objectID=1820&indexName=bazaar_retailer_products`](https://www.seeedstudio.com/Grove-Sound-Sensor-Based-on-LM358-amplifier-Arduino-Compatible.html?queryID=4e7fe5323cfe7b455a38a1b11c3889c0&objectID=1820&indexName=bazaar_retailer_products)) provides the ability to detect sound or noise as an analog value similar to a microphone. Figure 9-11 shows the module with the sensor-facing side.

![](img/514495_1_En_9_Fig11_HTML.jpg)

图 9-11

Grove 声音传感器（图片来自 seeedstudio.com）

We will also use input devices such as the Grove Dual Button module that has two buttons mounted ([`www.seeedstudio.com/Grove-Dual-Button-p-4529.html`](http://www.seeedstudio.com/Grove-Dual-Button-p-4529.html)). The module comes with a variety of colored caps permitting you to match the color of the cap to your project features. Figure 9-12 shows the module with caps on the buttons. You can also use them without the caps. Note that the Grove connector is located on the bottom of the board.

![](img/514495_1_En_9_Fig12_HTML.jpg)

图 9-12

Grove 双按钮模块（图片来自 seeedstudio.com）

The Grove – AHT20 I2C Temperature and Humidity Sensor module can measure both temperature and humidity ([`www.seeedstudio.com/Grove-AHT20-I2C-Industrial-grade-temperature-and-humidity-sensor-p-4497.html`](http://www.seeedstudio.com/Grove-AHT20-I2C-Industrial-grade-temperature-and-humidity-sensor-p-4497.html)). Figure 9-13 shows the module with the sensor-facing side.

![](img/514495_1_En_9_Fig13_HTML.jpg)

图 9-13

Grove – AHT20 I2C 温湿度传感器（图片来自 seeedstudio.com）

Notice this module has additional pins for advanced users. In this case, we see the I2C pins broken out on the right side of the module. Modules with these features typically come without headers mounted.

Once again, there are many modules available. These are just a sampling of the modules available from Seeed Studio. A compact list of all Grove devices and modules is available at [`www.seeedstudio.com/category/Grove-c-1003.html`](http://www.seeedstudio.com/category/Grove-c-1003.html).

### 线缆和连接器

Grove 系统包括各种长度的线缆，包括 5、20、30、40 和 50 厘米。Seeed Studio 生产的大多数模块都包括 20 厘米或更长的线缆。5 厘米的线缆非常适合那些模块安装距离较近或在机箱内的项目。

还有适用于各种用途的特殊线缆，例如分支或“Y”型线缆，允许您将两个模块连接到单个源，Grove 到伺服线缆用于直接连接到主机的伺服，甚至还有带有 Grove 连接器的一侧和另一侧带有单个公或母插针的线缆。

有关支持 Grove 系统的线缆和连接器的列表，请参阅[`www.seeedstudio.com/cables-c-949.html`](http://www.seeedstudio.com/cables-c-949.html)。

### 哪里购买 Grove 组件

您可以直接从 Seeed Studio（seeedstudio.com）购买 Qwiic 组件，该公司位于中国。他们通常快速发货，但运输时间可能比预期更长。幸运的是，您通常可以在流行的在线零售网站，如 amazon.com 和在线拍卖网站上找到 Grove 模块。事实上，我见过一些精选的入门套件在销售电子组件的实体店出售。如果您居住在美国，请首先查看在线零售店或批量购买以节省从 Seeed Studio 的运输费用。

现在，让我们讨论如何在您的项目中使用这些系统。

## 在 Pico 上使用组件

将您选择的 Grove 主适配器插入主机板，并使用线缆将模块连接起来非常简单。记住，连接器只能单向插入，因此您不能交叉连接任何东西。

然而，Grove 模块不是为热插拔设计的。您不应该在板子通电时连接和断开模块。这可能会导致损坏模块或主机板。

> **注意**
> 不要在您的板子通电时插入或拔出 Grove 模块。

硬件连接完成后，下一步是开始编写代码以启用您的模块并完成您的项目。为此，您可能需要加载一个或多个软件库。

与大量模块一样，Grove 模块所需的软件库各不相同，取决于模块本身。幸运的是，Seeed Studio 非常擅长为他们的数百个模块提供使用示例。

以下总结了 Pico 所需的步骤。以下内容不包括本书中所有项目所需的全部步骤；而是概述了您可以为配置您的 PC 以实现项目而期望的内容。每个示例的详细内容包含在每个章节中。

幸运的是，大多数 Grove 模块都有如何使用它们的示例，包括至少为 Arduino 提供的示例代码。例如，有一个 OLED 显示屏 0.96 模块的 Wiki 页面，展示了如何开始使用它（[`https://wiki.seeedstudio.com/Grove-OLED_Display_0.96inch/`](https://wiki.seeedstudio.com/Grove-OLED_Display_0.96inch/))。

Pico 的软件库可供下载到您的 PC，但一些 Python 库是为 Raspberry Pi 设计的，而不是为 Pico 设计的。因此，您可能需要将一个或多个额外的代码模块复制/下载到 Pico 以使其工作。请注意，某些库可能需要更改才能与 Pico 一起使用。

通常，这需要将 `I2C` 更改为 `SoftI2C`，但有时您可能需要更改代码模块（库）中的其他内容以适应 Pico 硬件。这使得使用 Grove 系统更具挑战性，但一旦您了解了如何使几个模块工作，这就不会成为负担。大多数模块可以几乎不需要更改即可使用。

如果您遇到没有 Python 库的 Grove 模块，不要绝望。同样，大多数 Grove 模块都有 Wiki 页面，会向您展示如何开始。但如果没有特定的 Python 库，您很可能可以从互联网上找到类似的库来使用。只需一点探索，您就可以找到您需要的 Python 库。

## 总结

Grove 提供了一种简单、无错误的连接器，您可以使用它通过几种协议将各种组件连接在一起——所有这些都来自同一板。

现在硬件挑战几乎已经消除，我们可以将注意力转回学习如何编写我们项目的代码。正如您在本章中看到的，这可能需要安装支持您所使用模块的软件库或修改现有库以适应您的需求。

下一章将开始一系列使用 Grove 组件的项目，以教授您如何使用 Pico 的系统。正如您将看到的，除了硬件本身之外，构建项目的模式与前面的项目章节相同。

脚注 1 2 3