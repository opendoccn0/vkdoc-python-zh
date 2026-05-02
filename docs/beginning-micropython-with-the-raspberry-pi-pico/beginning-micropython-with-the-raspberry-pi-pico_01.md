# 1. 介绍 Raspberry Pi Pico

Raspberry Pi 基金会（raspberrypi.org）通过提供强大、低成本的计算机板改变了世界。Raspberry Pi 是众多小型计算机板中销量最大、最受欢迎的。也许更重要的是，Raspberry Pi 是为教育而设计的。教育工作者可以使用 Raspberry Pi 来教授计算机科学、电子学、硬件自动化以及使用 Python、Java 或 C++ 编程语言进行物联网（IoT）项目。

更好的是，运行强大桌面操作系统的能力意味着你可以像使用笔记本电脑或台式机一样使用 Raspberry Pi 来构建你的项目，并通过通用输入/输出（GPIO）引脚将其连接到其他硬件。有了这些荣誉，Raspberry Pi 基金会扩展其全球主导地位只是时间问题。

Raspberry Pi Pico 是一种对 Raspberry Pi 小型计算机板主导地位的偏离，因为它不是另一块小型计算机板。所以，它没有运行操作系统的能力，也没有视频端口、USB 主机端口，甚至没有电源连接器。相反，Raspberry Pi Pico 是第一个使用基于小型 Raspberry Pi 的芯片（RP2040）的微控制器。更好的是，Pico 的成本仅为 4.00 美元，而 RP2040 本身仅为 1.00 美元。

这为什么重要呢？这意味着 Raspberry Pi 是微控制器领域中最新的竞争者之一，而且，正如我们将看到的，Raspberry Pi 基金会通过一款非常强大、非常经济的微控制器来应对挑战，该微控制器运行世界上最受欢迎的编程环境之一——MicroPython（微控制器 Python），这使得 Raspberry Pi Pico 易于编程和使用。

在本章中，我们将了解 Pico 与 Raspberry Pi 板的不同之处，什么是微控制器，以及如何轻松地与 Raspberry Pi Pico 一起工作。让我们首先定义什么是微控制器以及它们是如何被使用的。

## 什么是微控制器？

物理计算中的一项重大进步是微控制器的普及。微控制器由一个具有小型指令集的处理器、内存和包含在单个芯片上的可编程输入/输出电路组成。微控制器通常与支持电路和连接一起封装在小型印刷电路板上。

微控制器用于嵌入式系统，其中小型软件程序可以根据控制和管理硬件设备进行定制，这使得它们非常适合用于小型项目，如家用电器或智能控制器板。微控制器有时被称为“嵌入式控制器”、“嵌入式处理器”或“微控制器单元（MCU）”。

典型的微控制器包含一个或多个集成电路或单个芯片，其中包含微控制器的所有组件。通常，处理单元、内存和 I/O 电路被认为是微控制器的一部分。然而，微控制器经常采用其他电路和组件，如模拟/数字转换器（ADC）、数字/模拟转换器（DAC）以及至少一种用于编程的串行通信端口，例如 USB 端口。

这些硬件特性使微控制器成为与其他硬件接口的理想解决方案，以执行最小计算操作同时控制硬件。换句话说，它们是出色的可编程控制器。

微控制器与微处理器的区别：它们有什么不同？

你可能认为微控制器是微处理器的更小版本。虽然一些微控制器非常强大，但它们不是微处理器。微处理器的设计是为了在芯片上最大化计算能力，并通过连接到总线（想象数字通信的并行高速公路）来利用 RAM 和输入/输出（I/O）端口，如 USB 和视频图形，而微控制器的设计具有更小的专用功能集，以执行一组通用输入/输出（GPIO）引脚的操作，通常用于控制硬件组件。因此，微控制器的计算能力有限，这使得它们适用于硬件自动化，如机器人、家用电器等，而微处理器适用于计算密集型解决方案，如计算机、飞机等。

现在我们已经对微控制器有一个大致的了解，让我们简要地浏览一下 Raspberry Pi Pico。

## Raspberry Pi Pico 的浏览

Raspberry Pi Pico，简称 Pico，是一块小型的绿色印刷电路板，大小如一根口香糖。在两边的长边上都有 GPIO 引脚，其中较短的端边有一个微型 USB 连接器。在另一端是一组调试引脚，你可以使用它们进行高级诊断。图 1-1 显示了 Pico 从上方看，USB 端口在右侧。

![](img/514495_1_En_1_Fig1_HTML.jpg)

图 1-1

Raspberry Pi Pico - 顶部视图（由 raspberrypi.org 提供）

注意顶部和底部边缘的 GPIO 引脚。左侧的三个引脚是调试引脚。板上我们还需要了解的另一个组件是位于图上右上角的 *BOOTSEL*（引导选择）开关。此开关用于将 Pico 放入引导模式，其中它运行 MicroPython 平台，或者，如果在与计算机连接 USB 线时按下，它将作为可移动驱动器连接，允许你加载新文件或更改基本平台文件。我们将在本节稍后看到如何做到这一点。

图 1-2 显示了 Pico 的底部。注意这里我们看到 GPIO 引脚已标记，这使得定位特定引脚变得容易。标记为“TP”的地方是测试点，你可以使用它们来测试电压，如果你需要执行任何高级诊断的话。再次强调，左侧的引脚用于串行线调试（SWD）接口。我们在这本书中不会使用该接口，但你可以在 Pico 数据表（书籍）的第 6 章中了解更多信息：[`https://datasheets.raspberrypi.org/pico/getting-started-with-pico.pdf`](https://datasheets.raspberrypi.org/pico/getting-started-with-pico.pdf)。

![](img/514495_1_En_1_Fig2_HTML.jpg)

图 1-2

Raspberry Pi Pico - 底部视图（由 raspberrypi.org 提供）

Pico 的核心是位于板上顶部中央的大（相对于板而言）黑色芯片。这是 RP2040 微处理器，它提供了构成 Pico 的所有功能。



### 介绍 RP2040

让我们从名称开始。一开始，这个名字可能看起来有些奇怪。通常，我们认为数字是一种修订或版本，^(¹) 但对于 RP2040 来说并非如此。图 1-3 描述了名称的命名法。如图所示，这是一个编码短语，用于表示微处理器的四个特性。我们可能会在未来看到这种微处理器的变体，我们应该期待其名称（数字）根据这种命名法而变化。

![](img/514495_1_En_1_Fig3_HTML.jpg)

图 1-3

RP2040 命名法（由 raspberrypi.org 提供）

RP2040 是一个集成了内存、双核处理器、接口和辅助电子的单芯片。在许多方面，它是一个自给自足的强大微控制器。该芯片旨在以低功耗提供高性能。实际上，它还可以通过电池供电进行扩展执行。最重要的是，它具有运行 MicroPython 的能力，这使得编程非常容易学习，打破了微控制器常见的陡峭编程学习曲线。换句话说，你不需要有编程或电子学的学位就能使用它。

以下是 RP2040 的许多功能：

*   双核 ARM Cortex-M0+ @ 133MHz

*   264kB 的片上 SRAM，分布在六个独立的存储器银行中

*   通过专用 QSPI 总线支持高达 16MB 的片外闪存

*   DMA 控制器

*   完全连接的 AHB 交叉开关

*   插值器和整数除法外围设备

*   片上可编程 LDO 生成核心电压

*   2 个片上 PLL 生成 USB 和核心时钟

*   30 个 GPIO 引脚，其中 4 个可以用作模拟输入

*   外设包括
    *   2 个 UART

    *   2 个 SPI 控制器

    *   2 个 I2C 控制器

    *   16 个 PWM 通道

    *   USB 1.1 控制器和 PHY，支持主机和设备

    *   8 个 PIO 状态机

所以，这一切究竟是什么意思？对于大多数人来说，这些功能可能意义不大，但本质上，我们谈论的是一个功能强大的芯片。你可能最感兴趣的功能包括 SPI 和 I2C 控制器（各有 2 个），16 个脉冲宽度调制通道和 30 个 GPIO 引脚。简而言之，它可以处理你电子项目中需要的几乎所有东西。酷！

提示

有关 RP2040 功能的完整描述，请参阅数据表：[`https://datasheets.raspberrypi.org/rp2040/rp2040-datasheet.pdf`](https://datasheets.raspberrypi.org/rp2040/rp2040-datasheet.pdf)。

RP2040 微控制器可以单独购买，并且有越来越多的供应商正在围绕 RP2040 构建板子。我们将在后面的部分中看到其中一些。但首先，让我们更详细地看看 Pico 的硬件。

### Pico 硬件概述

那么，什么是 Pico？简单地说，Pico 是一个围绕 RP2040 和辅助电路构建的印刷电路板，以创建一个大约与口香糖大小相当的微型控制器板。它打破了（想象一下布线）RP2040 所支持的接口，以及电源和地引脚，以帮助完善 GPIO 引脚。

Pico 是一款低成本的板子，提供的功能比同价位任何其他板子都要多。实际上，你可以以低至 4.00 美元的价格找到 Pico！考虑到你得到的东西，这真是太令人难以置信了。以这个价格，你将得到一个不带引脚的 Pico，你可以购买剪裁到长度的引脚（雄性或雌性引脚）。如果你不知道如何焊接，你可以以多几美元的价格购买焊接了引脚的 Pico。即便如此，它仍然远低于你预期为全功能微控制器板支付的费用。

让我们暂时谈谈那些引脚。如果你仔细看，你会看到引脚似乎有两排：一排靠近板子的中心孔，另一排是半孔，使板子的长边看起来像锯齿状。这种称为城堡式的设计，允许你以表面贴装配置焊接板子，或者使用雄性引脚作为面包板使用，或者使用雌性引脚允许使用跳线将组件连接到 Pico。图 1-4 更详细地显示了引脚。

![](img/514495_1_En_1_Fig4_HTML.jpg)

图 1-4

Pico 引脚的特写（由 raspberrypi.org 提供）

提示

有关如何焊接引脚到 Raspberry Pi Pico 的完整指南，请访问：[`https://magpi.raspberrypi.org/articles/how-to-solder-gpio-pin-headers-to-raspberry-pi-pico`](https://magpi.raspberrypi.org/articles/how-to-solder-gpio-pin-headers-to-raspberry-pi-pico)。

除了 RP2040 的功能外，Pico 还被设计为具有以下功能：

*   带有 2MB 闪存的 RP2040 微控制器

*   Micro-USB-B 端口用于电源和数据（以及重新编程闪存）

*   21x51 1mm 厚的 PCB，带有 0.1" 通孔引脚，边缘也有城堡式设计

*   40 引脚 GPIO 引脚
    *   暴露 26 个多功能 3.3V 通用 I/O (GPIO)

    *   23 个 GPIO 仅用于数字，3 个具有 ADC 功能

    *   可以作为模块表面安装

*   3 引脚 ARM 串行线调试 (SWD) 端口

*   可以通过微 USB、外部电源或电池供电

*   高质量、低成本、高可用性

*   完备的 SDK、软件示例和文档

提示

有关 Pico 功能的完整描述，请参阅数据表：[`https://datasheets.raspberrypi.org/pico/pico-datasheet.pdf`](https://datasheets.raspberrypi.org/pico/pico-datasheet.pdf)。

现在我们更了解了 Pico 的功能，让我们看看一些使用相同 RP2040 芯片的替代方案。

等等，WiFi 呢？WiFi 呢？

聪明的读者可能会注意到 Pico 没有 WiFi 芯片。这是故意的，旨在降低成本。这意味着你不能使用 WiFi 与 Pico 一起使用吗？不，不是这样的。MicroPython 完全支持网络协议，你确实可以使用 Pico 与 WiFi 一起使用，但这需要外部组件。我们将在第 13 章和第 14 章中看到如何使用 Pico 与 WiFi 一起使用。

### 基于 RP2040 的替代方案

已经构建了多个基于 RP2040 的微控制器板。一些提供了 Pico 上找不到的独特功能，而另一些则是现有产品线的熟悉改编。所有这些都从 RP2040 的强大基础中获得动力，并且与 Pico 的工作方式相同。一些变体的价格是 Pico 的几倍，但你可以用你的钱得到更多，例如 Grove 连接器、额外的组件，如可编程 LED、按钮等.^(²)

如果你想尝试这些替代方案中的任何一个，欢迎你这样做。本书将基于更便宜的 Pico，但任何这些板子都可以用于本书中的项目，只需对布线进行一些小的调整。你会发现大多数成本略高于基础 Pico，但根据你的需求（或对供应商产品的熟悉度/亲和力），可能值得额外付费。

让我们看看最受欢迎的供应商的一些产品，包括 Adafruit (`adafruit.com`) 和 SparkFun (`sparkfun.com`)。还有其他供应商，并且还有更多正在到来，但这些是目前的一批板子。



#### Adafruit Feather 2040

Adafruit 旗下的 Feather 系列小型板非常成功。它以轻量化的包装提供强大的功能。Adafruit 将 Feather 平台适配到 Raspberry Pi RP2040 上并不令人意外。这款板具有与 Pico 相同的功能，但在物理布局上略有不同，没有凸缘式引脚。它配备了一个 8MB 的 SPI 闪存芯片用于存储文件，21 个 GPIO 引脚（额外一个 ADC），内置 200mA+ 的锂聚合物充电器，一个用于通用目的的 RGB NeoPixel，一个 STEMMA/QT 连接器用于与他们的 STEMMA/QT 组件（模块）一起使用，以及一个 USB-C 端口而不是 Pico 上的 micro-USB。图 1-5 展示了 Adafruit Feather RP2040 板。该板的价格约为 $12.00。

![](img/514495_1_En_1_Fig5_HTML.jpg)

Figure 1-5

Adafruit Feather RP2040（由 adafruit.com 提供）

有关该板的完整描述，请参阅[www.adafruit.com/product/4884](http://www.adafruit.com/product/4884)。

#### Adafruit ItsyBitsy RP2040

如果您正在寻找类似的功能，但体积更小，Adafruit ItsyBitsy RP2040 可能是不错的选择。这款板基于他们的 ItsyBitsy 平台，提供了与该系列板熟悉的多种功能，以及与 Pico 相同的所有功能，包括与 Feather RP2040 相同的许多功能，但有两个额外的 GPIO 端口，但使用与 Pico 相同的 micro-USB 连接器。图 1-6 展示了 Adafruit ItsyBitsy RP2040 板。该板的价格约为 $10.00。

![](img/514495_1_En_1_Fig6_HTML.jpg)

Figure 1-6

Adafruit ItsyBitsy RP2040（由 adafruit.com 提供）

有关该板的完整描述，请参阅[www.adafruit.com/product/4888](http://www.adafruit.com/product/4888)。

#### Adafruit QT Py

是的，这个名字是有意为之。这是一个可爱的小家伙！这是一个专为支持 Adafruit STEMMA QT 系列组件而构建的 RP2040 的极端版本。它具有与另外两个 Adafruit 板许多相同的功能，但尺寸更小，是市场上最小的 RP2040 板之一。这款板具有与 Pico 和 Feather RP2040 相同的功能，但尺寸超紧凑。它具有与 Feather RP2040 相同的 USB-C 连接器，但只有 13 个 GPIO 引脚。尽管体积小巧，但它确实有一个 STEMMA/QT 连接器。它配备了一个凸缘式引脚，由于占用空间更少，因此在安装方面提供了更多灵活性。图 1-7 展示了 Adafruit QT Py 板。该板的价格约为 $10.00。

![](img/514495_1_En_1_Fig7_HTML.jpg)

Figure 1-7

Adafruit QT Py（由 adafruit.com 提供）

有关该板的完整描述，请参阅[www.adafruit.com/product/4900](http://www.adafruit.com/product/4900)。

#### SparkFun Pro Micro – RP2040

SparkFun Pro Micro RP2040 是 SparkFun 几款基于 RP2040 的板之一。与 Adafruit 的产品一样，它拥有 RP2040 的所有功能，包括 WS2812B 可寻址 LED、启动和复位按钮、凸缘式引脚以及用于他们 Qwiic 系列的 I2C 设备的 Qwiic 连接器。它使用 USB-C 连接器而不是 Pico 上的 micro-USB。有趣的是，它还有一个可重置的 PTC 保险丝，如果您的电路跳闸，您可以重置保险丝。此外，它有 18 个 GPIO 引脚，一个四通道 ADC，内置温度传感器和 12 位转换。该板还包括一个额外的 16MB 外部 QSPI 闪存芯片用于存储程序代码，是 Feather RP2040 的两倍。图 1-8 展示了 SparkFun Pro Micro RP2040。该板的价格约为 $10.00。

![](img/514495_1_En_1_Fig8_HTML.jpg)

Figure 1-8

SparkFun Pro Micro RP2040（由 sparkfun.com 提供）

有关该板的完整描述，请参阅[www.sparkfun.com/products/17717](http://www.sparkfun.com/products/17717)。

#### SparkFun Thing Plus – RP2040

SparkFun Thing Plus 是一个更紧凑的选项，类似于 Adafruit Feather 尺寸的板，具有与 SparkFun Pro Micro RP2040 相同的许多功能，但以更大的格式提供，没有凸缘式引脚。它有 18 个 GPIO 引脚，16MB 闪存内存，一个 JST 单节电池连接器，一个可寻址的 WS2812 RGB LED，以及一个 Qwiic 连接器。该板独特之处在于它有一个 SD 卡槽和安装孔，这使得它很容易添加到带外壳的项目中。图 1-9 展示了 SparkFun Pro Micro RP2040。该板的价格约为 $18.00。

![](img/514495_1_En_1_Fig9_HTML.jpg)

Figure 1-9

SparkFun Thing Plus – RP2040（由 sparkfun.com 提供）

有关该板的完整描述，请参阅[www.sparkfun.com/products/17745](http://www.sparkfun.com/products/17745)。



#### SparkFun MicroMod Pi RP2040 处理器

SparkFun MicroMod Pi RP2040 处理器板是对标准微控制器板的一种有趣的变化。SparkFun 并没有构建一个带有所有功能、连接、电子元件和引脚的新板，而是提出了一个新颖的想法。他们使用一个模块化板作为处理器，并为其余的组件使用一个单独的主板（也称为载体板）。也就是说，你可以购买几种处理器之一，并使用几种载体板之一。

因此，SparkFun MicroMod Pi RP2040 处理器板是一个安装在小型卡片上的 RP2040，你可以将其插入到载体板之一。你只需将其连接到提供所需输入和输出的载体板。你想要使用 RP2040 与不同的载体板？没问题！只需切换到另一个即可。太酷了。

提示

有关 SparkFun MicroMod 产品线的完整信息，请参阅[www.sparkfun.com/categories/622](http://www.sparkfun.com/categories/622)。

你可以使用几款板子，每款板子都有独特的功能集。以下列出了一些可能适用于大多数使用 RP2040 和 MicroPython（还有很多其他）构建的项目：

*   *资产追踪器*：为你提供监控和追踪资产位置的工具（[www.sparkfun.com/products/17272](http://www.sparkfun.com/products/17272)）。

*   *输入和显示*：提供 2.4 英寸 TFT 显示屏，用于数据可视化或视觉界面（[www.sparkfun.com/products/16985](http://www.sparkfun.com/products/16985)）。

*   *天气*：创建你自己的气象站。它具有多个传感器：BME280 温度、压力和湿度传感器，VEML6075 紫外线传感器，以及 AS3935 闪电检测器（[www.sparkfun.com/products/16794](http://www.sparkfun.com/products/16794)）。

*   *数据记录*：提供 SD 驱动器和 Qwiic 连接器，满足你所有的数据记录需求（[www.sparkfun.com/products/16829](http://www.sparkfun.com/products/16829)）。

*   *Qwiic 版本*：有两种载体板设计用于支持安装一个或两个 Qwiic 模块以及 RP2040 MicroMod 处理器。这些非常适合使用 Qwiic 元件的小型项目（[www.sparkfun.com/products/17723](http://www.sparkfun.com/products/17723)，[www.sparkfun.com/products/17724](http://www.sparkfun.com/products/17724)）。

让我们看看双 MicroMod Qwiic 载体板。图 1-10 展示了 SparkFun MicroMod Qwiic 载体板——双板，上面安装了两个 Qwiic 模块。注意在 USB-C 连接器上方是安装在槽中的 MicroMod RP2040。该板的价格约为 12.00 美元。

![](img/514495_1_En_1_Fig10_HTML.jpg)

图 1-10

SparkFun MicroMod Qwiic 载体板——双板（由 sparkfun.com 提供）

有关该板的完整描述，请参阅[www.sparkfun.com/products/17724](http://www.sparkfun.com/products/17724)。

SparkFun MicroMod Pi RP2040 处理器板是将 RP2040 封装在带有 M.2 连接器的小型板上的板子。连接你的 MicroMod Pi RP2040 处理器板非常简单，与安装带有 M.2 连接器的组件相同。只需将边缘连接器上的键与 M.2 连接器上的键对齐，插入即可，然后使用螺丝将模块固定到载体板上。正如你所料，它具有与 RP2040 相同的所有功能。支持的功能取决于所使用的载体板。图 1-11 展示了 SparkFun MicroMod RP2040 处理器。该处理器的价格约为 12.00 美元。

![](img/514495_1_En_1_Fig11_HTML.jpg)

图 1-11

SparkFun MicroMod RP2040 处理器（由 sparkfun.com 提供）

有关该板的完整描述，请参阅[www.sparkfun.com/products/17720](http://www.sparkfun.com/products/17720)。

#### Arduino Nano RP2040 Connect

Arduino Nano RP2040 Connect 板是可用的最期待的 RP2040 板之一。预计在本书印刷时将广泛可用，许多人迫不及待地想要得到一块.^(³) 为什么？因为 Arduino 一直是微控制器山下的王者。如果你使用过任何其他微控制器板，那么它很可能是 Arduino 或 Arduino 变体。

Arduino.cc 在他们自己的微控制器格式上使用 RP2040 并不足为奇。Arduino 将 RP2040 放在了他们的 Nano 格式板上，并配备了 Arduino Nano 的所有功能，以及 NINA WiFi 和蓝牙模块！是的，这款板是首款内置 WiFi 和蓝牙的板子。功能如此之多，难怪人们对这款板子的期望很高。图 1-12 展示了 Arduino Nano RP2040 Connect。它比 Pico 略小，GPIO 引脚较少，但具有 Pico 的凸耳式引脚和相同的微型 USB 连接器。该板的价格约为 25.00 美元。

![](img/514495_1_En_1_Fig12_HTML.jpg)

图 1-12

Arduino Nano RP2040 Connect（由 arduino.cc 提供）

有关该板的完整描述，请参阅[`store.arduino.cc/nano-rp2040-connect-with-headers`](https://store.arduino.cc/nano-rp2040-connect-with-headers)。如果你计划使用此板，请参阅在线文档[`docs.arduino.cc/hardware/nano-rp2040-connect`](https://docs.arduino.cc/hardware/nano-rp2040-connect)。

注意

尽管产品描述中提到支持 MicroPython，但你必须使用特殊的 MicroPython 映像来编程 Arduino Nano RP2040。还有一个与 MicroPython 非常相似的 CircuitPython 版本（有关详细信息，请参阅第 2 章）。有关更多信息，请参阅[`learn.adafruit.com/circuitpython-on-the-arduino-nano-rp2040-connect`](https://learn.adafruit.com/circuitpython-on-the-arduino-nano-rp2040-connect)。

#### Pimoroni Pico LiPo

Pimoroni 一直是微控制器和 Raspberry Pi 的优秀组件供应商，有时也有些古怪（以一种非常酷的方式）。你可能见过并使用过他们为 Raspberry Pi 设计的许多独特外壳之一。

Pimoroni 有一个名为 Pirate 的产品线，他们使用该产品线来推广与 Raspberry Pi 相关的产品，包括一个非常酷的无线电套件^(⁴)，该套件使用 Raspberry Pi Zero WiFi 板。他们制作了一个带有额外内存、USB-C 连接器、STEMMA/QT 和 Qwiic 连接器以及板载 LiPo 充电的 RP2040 Pirate 版本。除此之外，他们还保留了 Pico 格式和凸耳式引脚。图 1-13 展示了 Pimoroni Pico LiPo。该板的价格为 12.00 美元起，具体取决于内存大小。

![](img/514495_1_En_1_Fig13_HTML.jpg)

图 1-13

Pimoroni Pico LiPo（由 pimoroni.com 提供）

有关该板的完整描述，请参阅[`shop.pimoroni.com/products/pimoroni-pico-lipo`](https://shop.pimoroni.com/products/pimoroni-pico-lipo)。

现在我们已经了解了有关 Raspberry Pi Pico、RP2040 以及一些可用的替代板的详细信息，让我们来看看如何开始使用 Pico。

## 使用 Pico 入门

虽然可以使用 C++ 编程 Pico，但我们将在这本书中使用 MicroPython 来学习如何构建电子和物联网项目。我们选择 MicroPython 是因为它易于安装，语言也易于学习。但你在哪里可以买到这些小板子？



### 哪里购买

树莓派已经闻名世界，可以从许多在线供应商处购买，一些当地的电子产品店也出售它们。鉴于我们新的、后疫情时代的世界，您可以订购任何您想要的商品并让其送货上门，我们可以在网上找到我们的树莓派 Pico 及其所有配件。以下列出了一些较受欢迎的在线供应商：

*   *The Pi Hut*：位于英国的 Mann Enterprises LTD 是首屈一指的树莓派商店。他们几乎有您为树莓派所需的一切，包括 Pico、micro:bit、Arduino、机器人技术等。在[`thepihut.com/`](https://thepihut.com/)查看他们。

*   *PiShop.US*：位于美国的美国树莓派商店。他们有所有树莓派、Arduino 及其它产品。在[`www.pishop.us/`](http://www.pishop.us/)找到他们。

*   *Adafruit*：Adafruit 创始人兼首席工程师 Limor Fried，与一支才华横溢的工程师团队一起开发社区驱动的产品和代码。他们为许多最受欢迎的电子平台提供许多 Adafruit 设计的产品，包括 Arduino 以及他们自己的 Arduino 板、树莓派等。他们还提供最全面的在线学习系统之一。如果您需要学习如何做某事，请查看[`learn.adafruit.com/`](https://learn.adafruit.com/)。您很可能会在那里找到所有答案。此外，您还可以在[`www.adafruit.com/`](http://www.adafruit.com/)查看他们的产品。

*   *SparkFun*：另一家最优秀的在线电子产品供应商，也是我的最爱，SparkFun 位于美国，提供各种微控制器、离散元件、Arduino、树莓派等。您会在他们的目录中迷失方向。他们是 Qwiic 组件系统的制造商，并提供许多模块供选择，包括他们自己的品牌产品。他们还提供庞大的学习网站，并详细记录他们销售的每个组件。如果您需要帮助他们的产品或想学习如何构建某些东西，请查看[`learn.sparkfun.com/`](https://learn.sparkfun.com/)。SparkFun 提供卓越的客户服务和快速配送，应该成为您首选的供应商之一。在[`www.sparkfun.com`](http://www.sparkfun.com)查看他们的产品。

*   *Seeed Studio*：位于中国的 Seeed Studio。他们提供各种品牌的电子产品，以及他们自己制造的 Grove 组件系统，我们将在本书的后面使用。他们还有一个庞大的 Wiki，专门介绍他们的所有产品，并提供充足的说明和文档。在[`wiki.seeedstudio.com/`](https://wiki.seeedstudio.com/)查看他们的 Wiki。虽然对于一些人来说，运输时间可能是一个问题，但 Seeed Studio 的友好人士很可能会有您需要的。在[`www.seeedstudio.com/`](http://www.seeedstudio.com/)查找他们。

*   *Mouser*：最大的在线电子产品商店之一（他们的目录有数千页），总部位于美国。他们几乎拥有地球上所有电子爱好者的产品。他们的网站更侧重于行业，但如果您按名称或描述搜索产品，您会找到您需要的产品。在[`www.mouser.com`](http://www.mouser.com)了解更多详情。

*   *Pimoroni*：一家不断发展的在线供应商，直接销售他们自己的所有产品，以及许多 Arduino 和树莓派的配件。如果您想购买 Pimoroni 产品但当地供应商找不到，请从源头[`shop.pimoroni.com/`](https://shop.pimoroni.com/)购买。

Pico 通常以无静电包装的形式出售，不带引脚。一些供应商提供带引脚的 Pico（Seeed Studio），以及包含 USB 线和更多配件的捆绑包。

**提示**

如果您想在产品发布时订购新的树莓派产品，The Pi Hut ([`thepihut.com/`](https://thepihut.com/))通常会在发布当天有库存。

现在我们知道了在哪里购买我们的 Pico 套件，让我们看看您需要哪些配件才能开始。

#### 必需配件

必需配件的清单相当短。实际上，您开始使用 Pico 所需的所有东西就是一根 USB-B 母头到 micro-USB-B 公头的电缆。仅此而已！

**提示**

有关互联网上最优秀的 USB 电缆和连接器的描述，请参阅[`learn.sparkfun.com/tutorials/connector-basics/usb-connectors`](https://learn.sparkfun.com/tutorials/connector-basics/usb-connectors)。

然而，这不会为您提供完成本书中项目所需的所有东西。您将需要更多组件和一些电子设备来构建项目。而不是在这里列出所有这些，您将在每个项目章节中找到所需组件的清单。例如，您可能需要一个面包板、跳线和一个或多个电子组件。

还有一些可选和推荐的配件您应该考虑。



#### 可选和推荐配件

Pico 的配件种类越来越多。实际上，配件数量如此之多，以至于很难跟上这个列表！与其尝试这样做，本节将介绍一些已被证明可以增强您使用 Pico 体验的产品。虽然其中一些可能对于书中的项目是必需的或至少是可选的，但如果您的预算紧张，没有它们也能过得去。然而，如果您有一些资金来为 Pico 构建一套配件，这些是一些您可以找到的最佳选择。

您可以考虑主机板（与 SparkFun 的 MicroMod 载板类似）、附加板和基本组件。让我们从主机板开始。有几款出色的板子，但我们将查看 Pico 首批可用的三款板子。

Cytron 的 Maker Pi Pico Base（不带 Pico）是一款已被证明是进行基本项目的好起点的主机板（[`https://thepihut.com/products/maker-pi-pico-base-without-pico`](https://thepihut.com/products/maker-pi-pico-base-without-pico)）。您可以选择带有 Pico 预先焊接在位或带有备用插头的板子，以便您可以使用带有焊接的公接头的 Pico 进行连接。该板的价格约为 9.50 美元，可在 The Pi Hut 购买。

Maker Pi Pico Base 包括一个复位按钮和访问两个 20 针插头上的所有 GPIO 引脚，这些插头上有清晰的标签。更好的是，每个引脚都有一个 LED 指示器，让您知道该引脚是否在使用中。这是一个很好的细节！但不仅如此。它还包含三个可编程按键、RGB LED、蜂鸣器、音频插孔、micro-SD 卡槽和六个 Grove 端口。最引人入胜的是，它还增加了一个 ESP-01 WiFi 模块的插座。是的，您可以为您的 Pico 提供 WiFi！图 1-14 显示了不带 Pico 的 Maker Pi Pico Base。

![](img/514495_1_En_1_Fig14_HTML.jpg)

图 1-14

不带 Pico 的 Maker Pi Pico Base（来自 thepihut.com）

您可以在[`https://cdn.shopify.com/s/files/1/0176/3274/files/Maker_Pi_Pico_Datasheet.pdf?v=1617963762`](https://cdn.shopify.com/s/files/1/0176/3274/files/Maker_Pi_Pico_Datasheet.pdf?v=1617963762)找到包含所有功能详细信息的资料表。有关 Pico 的示例代码，请参阅[`https://github.com/CytronTechnologies/MAKER-PI-PICO`](https://github.com/CytronTechnologies/MAKER-PI-PICO)。

另一款类似的板子来自 Pimoroni。Pico Omnibus（双扩展器）([`https://shop.pimoroni.com/products/pico-omnibus`](https://shop.pimoroni.com/products/pico-omnibus))是一款简单的板子，包含两个镜像式停靠端口，这些端口镜像了 Pico 的 GPIO 引脚，但带有公针。这允许您同时使用多达两个 Pico 附加板，而无需担心焊接堆叠引脚。所有引脚都清楚地标有白色，并附带您可以自行安装的橡胶脚。该板的价格约为 9.00 美元，您可以在`thepihut.com`或`pimoroni.com`找到它。图 1-15 显示了 Pico Omnibus（双扩展器）。

![](img/514495_1_En_1_Fig15_HTML.jpg)

图 1-15

Pico Omnibus（双扩展器）（来自 pimoroni.com）

您可能会想知道您可以使用哪些模块与该板配合使用。实际上，Pimoroni 提供了一些模块。我们可以用于本书中项目的两个模块是 Pico Display Pack ([`https://shop.pimoroni.com/products/pico-display-pack`](https://shop.pimoroni.com/products/pico-display-pack))和 Pico Wireless Pack ([`https://shop.pimoroni.com/products/pico-wireless-pack`](https://shop.pimoroni.com/products/pico-wireless-pack))。

Pico Display Pack 配备了一个 1.14 英寸的 LCD 屏幕、四个按钮和一个 RGB LED，这些组件都带有公接头，以便您可以直接将其连接到 Pico 的底部。图 1-16 显示了 Pico Display Pack。

![](img/514495_1_En_1_Fig16_HTML.jpg)

图 1-16

Pico Display Pack（来自 pimoroni.com）

Pico Wireless Pack 使用 ESP32 芯片为 Pico 提供 2.4GHz 无线连接。它还包括一个 micro-SD 驱动器用于文件存储，以及 RGB LED 和一个可编程按钮。它也带有公接头，以便您可以直接将其连接到 Pico 的底部。图 1-17 显示了 Pico Wireless Pack。

![](img/514495_1_En_1_Fig17_HTML.jpg)

图 1-17

Pico Wireless Pack（来自 pimoroni.com）

提示

如果您计划完成第 13 章和第 14 章的项目或想要探索挑战练习，您应该计划购买 Pimoroni Omnibus（双扩展器）、Display Pack 和 Wireless Pack。

最后一款板子是 Grove Shield for Pi Pico ([`www.seeedstudio.com/Grove-Shield-for-Pi-Pico-v1-0-p-4846.html`](http://www.seeedstudio.com/Grove-Shield-for-Pi-Pico-v1-0-p-4846.html))。这款板子是使用 Seeed Studio 的 Grove 组件系统的首选板子。该板具有十个 Grove 连接器、双排 GPIO 引脚，以便在安装 Pico 时访问所有引脚，以及一个 3.3V/5V 电源开关，这是支持某些 Grove 模块所需的。该板的价格约为 4.50 美元，可在 Seeed Studio 和其他在线供应商处购买。它不附带任何垫圈，因此您可能需要投资一些垫圈以将其固定到底部，以避免刮伤您的工位/桌面区域。图 1-18 显示了 Raspberry Pi Pico 的 Grove Shield。

![](img/514495_1_En_1_Fig18_HTML.jpg)

图 1-18

Raspberry Pi Pico 的 Grove Shield（来自 seeedstudio.com）

Seeed Studio 还销售约 48 美元的 Pico Grove 入门套件([`www.seeedstudio.com/Grove-Starter-Kit-for-Raspberry-Pi-Pico-p-4851.html`](http://www.seeedstudio.com/Grove-Starter-Kit-for-Raspberry-Pi-Pico-p-4851.html))，该套件包括保护板和 12 个 Grove 模块以及各种电子元件。如果您想独家使用 Grove 系统，这个入门套件是必不可少的。

提示

如果您计划完成第 9 章至第 12 章的项目或想要探索挑战练习，您应该计划购买 Raspberry Pi Pico 的 Grove Shield。

现在我们已经发现了一些与 Pico 一起使用的不错配件，让我们开始我们的第一次 Pico 使用之旅，从准备我们的电脑开始。

### 准备您的电脑

幸运的是，您不需要做太多事情来配置您的电脑以与 Pico 一起工作。在最基本的情况下，您需要下载 MicroPython 引导映像，我们将在下一节中了解如何进行。

强烈建议您在电脑上安装 Python，以帮助您学习如何使用该语言。为什么？因为 MicroPython 是 Python 的一个子集，您将看到的许多早期示例都可以在您的 PC 和 Pico 上运行。因此，安装 Python 以帮助您学习如何编写 MicroPython 是明智的。如果您不知道如何在您的 PC 上开始安装 Python，不要担心。我们将在第 2 章中讨论这个话题。

### 在 Pico 上安装 MicroPython

现在我们来到了我们的示例的核心。在这里，我们将安装 MicroPython 到我们的 Pico 上，并使其准备好编程。有两种方法可以实现这一点：手动方法和使用 Thonny 的自动化过程。让我们看看这两种方法。您可以选择最适合您的方法。



#### 手动安装

这个过程非常简单。首先，你下载引导加载程序文件，然后将你的 Pico 置于 USB 驱动器模式，将其插入你的电脑，然后将文件复制到驱动器上，拔掉 Pico，重新插入。很简单！让我们更详细地看看。

注意

在连接到你的电脑之前，不要连接你的 Pico。你需要在过程的特定步骤中插入和拔出它。如果你已经插入了电缆，不会有什么损害，但在你开始之前，你需要断开连接。

首先，访问[`https://micropython.org/download/rp2-pico/rp2-pico-latest.uf2`](https://micropython.org/download/rp2-pico/rp2-pico-latest.uf2)并下载最新的 UF2 引导加载程序文件。确保在继续之前，让下载完成。

接下来，找到你的 Pico 上的*BOOTSEL*开关。你需要按下这个按钮，并在将其连接到你的电脑时保持按下。图 1-19 显示了*BOOTSEL*开关的位置。

![](img/514495_1_En_1_Fig19_HTML.jpg)

图 1-19

定位 BOOTSEL 开关

接下来，将 USB 电缆连接到你的 Pico，并在将 USB 电缆的另一端插入你的电脑时按下*BOOTSEL*并保持按下。等待大约三到五秒钟，然后释放按钮。它将以名为*RPI-RP2*的驱动器形式挂载。在 Windows 上，你会听到新 USB 设备被检测到的声音。在 Linux 和 macOS 上，你会看到一个新的图标出现在驱动器上。

在连接和断开 Pico 板上的 USB 电缆时，请非常小心，特别是那些带有微型 USB 连接器的。这些非常脆弱，如果电缆以角度或扭曲的方式被拉扯，很容易损坏。当使用 Pico 在面包板或像之前展示的主适配器上时，也是如此。确保从远离 USB 连接器的侧面握住 Pico 以移除它。

注意

Pico 上的 USB 连接器很脆弱。确保直接插入和拔出 USB 电缆，永远不要以角度拉扯电缆来拔出它。

接下来，找到你下载的 UF2 文件，只需将其拖放到你的 Pico 上（在电脑上显示为驱动器）。当文件复制完成后，Pico 将重新启动。你可以通过观察 Pico 上的 LED 和电脑上的驱动器消失来判断。如果这种情况没有发生，你可以拔掉 Pico 并重新插入，以使其启动到 MicroPython。

#### 使用 Thonny

还有一种自动方法可以在你的电脑上安装 MicroPython。如果你使用过 Raspberry Pi 和 Python，那么你很可能遇到过名为 Thonny 的不错的小型 Python 集成开发环境（IDE）。Thonny 适用于大多数平台，包括 Linux、Windows 和 macOS，可以在[`https://thonny.org/`](https://thonny.org/)下载。只需下载适合你平台的安装程序并安装它。

安装 Thonny 并首次启动后，在某些平台上，你将需要选择*语言*和*初始设置*。设置选项包括*标准*和*Raspberry Pi*。*Raspberry Pi*设置很简单，你不会看到菜单（但你可以通过切换模式来打开它）。因此，你应该选择*标准*选项，如图 1-20 所示。

![](img/514495_1_En_1_Fig20_HTML.jpg)

图 1-20

选择初始设置（Thonny）

注意

要执行此过程，你的 Pico 不应连接到你的电脑。如果是，请在继续之前断开连接。

使用 Thonny，你可以开发 Python 和 MicroPython 代码，甚至运行代码以测试它。编辑器专为编写 Python 代码而设计，并有许多有用的工具可以帮助你进行编码。更好的是，它使用简单、无杂乱的用户界面，简洁而优雅。

但不仅仅是一个花哨的编辑器！你还可以连接到你的 Raspberry Pi Pico 来编写代码并运行它。实际上，你可以使用 Thonny 将 MicroPython 加载到你的 Pico 上。让我们看看如何做到这一点。首先，在不连接 Pico 到电脑的情况下启动 Thonny。图 1-21 显示了 Windows 上的 Thonny IDE。

![](img/514495_1_En_1_Fig21_HTML.png)

图 1-21

Thonny IDE（Windows 10）

注意窗口顶部有一个选项卡编辑区域，你可以在这里处理一个或多个 Python 文件。下面是 Shell 区域，你可以在这里执行你的 Python 代码。在这里，我们看到一个非常简单的打印语句及其执行。在右侧是一个文档和帮助链接的区域。如果你想为编辑器腾出更多空间，可以关闭这两个区域。

注意在窗口的右下角有文本*Python 3.7.9*。这实际上是一个可操作的区域（想想按钮），允许你更改基本 Python 解释器。我们稍后会用到它。

接下来，找到你的 Pico 上的*BOOTSEL*开关。你需要按下这个按钮，并在将其连接到你的电脑时保持按下。图 1-19 显示了*BOOTSEL*开关的位置。接下来，将 USB 电缆连接到你的 Pico，并在将 USB 电缆的另一端插入你的电脑时按下*BOOTSEL*并保持按下。

回到 Thonny，点击 Python 版本。图 1-22 显示了菜单应该看起来像什么。

![](img/514495_1_En_1_Fig22_HTML.jpg)

图 1-22

选择 Python 解释器（Thonny）

接下来，点击*MicroPython (Raspberry Pi Pico)*。一个对话框将提示你安装最新版本的 MicroPython 固件到你的 Pico 上。准备好后，点击对话框中出现的*安装*，如图 1-23 所示。

![](img/514495_1_En_1_Fig23_HTML.jpg)

图 1-23

安装 MicroPython（Thonny）

注意

如果对话框没有出现，请确保你已经按下*BOOTSEL*插入了你的 Pico。可以再次尝试。

安装完成后，你可以点击*关闭*，如图 1-24 所示。现在我们准备好开始编程我们的 Pico 了。

![](img/514495_1_En_1_Fig24_HTML.jpg)

图 1-24

MicroPython 安装完成（Thonny）

你的 Pico 将重新启动，当它启动时，你将在 Shell 窗口中看到 MicroPython 标题，如图 1-25 所示。为了好玩，在`>>>`提示符中输入`help()`并按回车键。这是 MicroPython 解释器的基本帮助。我们将在下一节中看到如何使用它。

![](img/514495_1_En_1_Fig25_HTML.png)

图 1-25

连接到 Pico（Thonny）

在某些平台上，当 Pico 重新启动时，可能会更改 COM 端口。如果你在这一步无法通过 Thonny 连接到 Pico，请尝试断开和重新连接 Pico。你还可以点击工具栏上的红色*停止*按钮来停止并重新启动 Pico 连接。然后，在*工具* ➤ *选项…*菜单的*解释器*选项卡上，选择 Pico 的 COM 端口，如图 1-26 所示，然后点击*确定*。

![](img/514495_1_En_1_Fig26_HTML.jpg)

图 1-26

选择 Pico 的 COM 端口（Thonny – Windows 10）

如果与 Pico 通信出现错误，解释器可能不会显示 MicroPython Pico。在这种情况下，再次打开选项对话框，并在解释器下拉框中选择`MicroPython (Raspberry Pi Pico)`，如图 1-27 所示。

![](img/514495_1_En_1_Fig27_HTML.jpg)

图 1-27

选择 Python 解释器（Thonny）

现在，我们的 Pico 已经加载了 MicroPython 引导映像，让我们看看如何连接到它并运行一些代码！




### 连接到 Pico

现在您已经运行了 MicroPython 的 Pico，接下来您该做什么呢？现在您需要打开一个与 MicroPython 解释器的通信链接。MicroPython 解释器被称为读取-评估-打印循环（REPL），通常用这个缩写来指代。您可以使用串行通信工具或具有相同功能的开发环境来连接到您的 Pico 以执行 REPL 功能。让我们先看看如何使用通信工具。

#### 使用串行通信工具的 REPL 控制台

如果您正在使用 Windows 10，您可以使用您喜欢的任何串行通信工具。其中最常见的一个是 PuTTY ([`www.putty.org/`](http://www.putty.org/))。它相当老旧，但工作良好。如果您想使用 PuTTY，请继续下载并安装它。

安装完成后，您将通过 COM 端口来引用 Pico 连接。要找到 Windows 计算机用于 Pico 的 COM 端口，请打开 *设备管理器* 并展开 *端口（COM & LPT）* 部分。您应该会看到一个类似于图 1-28 中所示的 USB 设备。

![](img/514495_1_En_1_Fig28_HTML.jpg)

图 1-28

定位 COM 端口（Windows 10）

如果您连接了多个设备，您可能需要断开 Pico，刷新设备管理器，然后重新连接 Pico。当您断开并重新连接 Pico 时消失并再次出现的 COM 端口就是您需要使用的端口。

注意 COM 端口（COM3）。我们需要这个端口来告诉 PuTTY 使用哪个端口。现在，打开 PuTTY 并选择 *连接类型* 下的 *串行*，并将 *串行行* 更改为 *COM3*（您的设备管理器中显示的端口），如图 1-29 所示。单击“打开”以启动终端。

![](img/514495_1_En_1_Fig29_HTML.jpg)

图 1-29

使用 PuTTY 连接到 Pico（Windows 10）

当终端打开时，您可能一开始什么也看不到。如果是这样，您可以按几次 *ENTER*，然后应该会看到 `>>>` 提示符。然后您可以输入 MicroPython 语句并执行，如图 1-30 所示。

![](img/514495_1_En_1_Fig30_HTML.jpg)

图 1-30

PuTTY 终端（Windows 10）

#### 在 macOS 和 Linux 上启动 REPL 控制台

要使用 macOS 或 Linux 连接，您需要找到正确的设备。我使用以下命令在我的 macOS 系统上演示了这一点。在将 USB 线缆连接到 Pico 之后，请执行此操作。

```
% ls /dev/tty.*
/dev/tty.Bluetooth-Incoming-Port     /dev/tty.usbmodem14401
```

一旦您看到正确的 USB 设备，您可以使用以下命令打开一个屏幕（终端）来执行 REPL：

```
% screen /dev/tty.usbmodem14401
```

同样，您可能需要按几次 *ENTER* 来获取 `>>>` 提示符。一旦您做到了，输入以下语句，并查看结果：

```
>>> print("Hello from macOS!")
Hello from macOS!
>>>
```

提示

REPL 控制台有一个奇怪之处。`quit()` 不起作用。对于某些 Pico 板，要退出控制台，您可能需要重置板或断开连接。

#### 使用 Thonny 连接到 Pico

如果您之前在 Thonny 部分中遵循了说明，您已经有了通过 Thonny 连接到 Pico 所需的内容。回想一下，我们只需要将 Pico 连接到我们的 PC，然后打开 Thonny 并更改 Python 解释器。如果您还没有这样做，您应该回到前面遵循的步骤来选择 *MicroPython (Raspberry Pi Pico)*。

一旦连接，REPL 将在 Shell 选项卡中显示，如图 1-31 所示。您可以在 `>>>` 提示符下输入语句 `print("Hello from Thonny!")` 并按 *ENTER*。您应该会看到图中显示的结果。

![](img/514495_1_En_1_Fig31_HTML.png)

图 1-31

使用 Thonny 连接到 Pico

如果一切顺利并且您看到了打印的消息，恭喜您！您刚刚编写了您的第一行 MicroPython 代码，您现在可以开始深入 MicroPython 编程了。太棒了！

## 摘要

毫无疑问，Raspberry Pi Pico 将为 Raspberry Pi 爱好者开辟一条新的途径。我们现在有一个基于 Raspberry Pi 的微控制器，价格非常低廉，并且可以用 MicroPython 编程，这意味着任何人都可以开始构建电子项目，而无需长时间的学习或陡峭的学习曲线。本书的后续章节将指导您学会使用 Pico 构建电子项目。

在本章的开头，我们发现了 Pico 是什么，板上可用的硬件功能，并查看了一些其他供应商提供的基于 RP2040 的微控制器板。我们还看到了一些推荐的配件，通过添加 Grove 和 Qwiic 连接器和完全标记的 GPIO 引脚等便利功能，可以帮助您更好地体验 Pico。然而，您的旅程才刚刚开始。

在下一章中，我们将学习更多关于 MicroPython 的知识，包括如何入门。本章中的示例旨在让您了解您可以做什么，而不是详细的教程。话虽如此，我鼓励您尝试这些示例以进行练习。我们将在第 3 章中看到编程 MicroPython 的详细教程，并在第 4 章中深入了解用于底层硬件支持的软件库。

让我们先看看 MicroPython 是什么，包括为什么它被创建以及如何入门。

注意

由于 MicroPython 在许多板上运行，我使用“板”一词来表示任何运行 MicroPython 的板，包括 Pico。



## 入门指南

使用 Python 语言控制硬件的历史已经相当悠久。树莓派、pcDuino 和其他低成本计算机以及类似板子的用户，一直享有使用 Python 控制硬件的优势。在这种情况下，他们使用的是基于原生 Linux 操作系统的 Python 编程语言的完整版本。

虽然这些板子使得那些想要开发电子项目的用户成为可能，但它要求用户购买板子以及键盘、鼠标和显示器等外围设备。不仅如此，用户还必须学习操作系统。对于那些不熟悉 Linux 的人来说，这本身就是一项挑战。

MicroPython 的愿景是将 Python 学习的简单性与微控制器板低成本和易用性相结合，这将使更多的人能够为艺术和科学项目处理电子设备。初学者不必学习新的操作系统或学习更复杂的编程语言之一。MicroPython 就是答案。图 2-1 展示了 Adafruit 提供的 MicroPython 标志贴纸。

![](img/514495_1_En_2_Fig1_HTML.jpg)

图 2-1

MicroPython 标志徽章（由 adafruit.com 提供）

这真的很酷，不是吗？这是一个蛇（蟒蛇）在集成电路（芯片）上。您可以订购这个巧妙的 MicroPython 贴纸([`www.adafruit.com/products/3270`](http://www.adafruit.com/products/3270))。我建议您买一个，并在您完成本书后自豪地展示它。

### 起源

MicroPython^(⁵)是由 Damien P. George、Paul Sokolovsky 和其他贡献者创建和维护的。它被设计成 Python 3 语言的精简、高效版本，并安装在小微控制器上。由于 Python 是一种解释型语言，因此（通常）比编译型语言慢，MicroPython 被设计得尽可能高效，以便能够在通常速度较慢且内存远小于典型个人计算机的微控制器上运行。

编译型语言与解释型语言

编译型语言使用一个称为编译器的程序，将源代码从人类可读的形式转换为二进制可执行形式。这个转换过程中涉及几个步骤，但总的来说，我们将源代码编译成二进制形式。由于它是二进制形式，处理器可以直接执行生成的语句，而无需任何额外步骤（再次，总的来说）。

另一方面，解释型语言不是编译的，而是通过一个称为解释器的程序，在运行时转换为二进制形式（或中间二进制形式）。Python 3 提供了一个 Python 可执行文件，它既是解释器又是控制台，允许您在键入时运行代码。Python 程序从文件的顶部开始逐行运行代码。

因此，编译型语言比解释型语言快，因为代码已经为执行做好了准备，不需要在执行之前进行中间的实时步骤来处理代码。

另一个方面是，像 Arduino 和类似板子这样的微控制器板需要编译步骤，您必须在您的计算机上执行此步骤，并将二进制可执行文件首先加载到板子上。相比之下，由于 MicroPython 的解释器直接在硬件上运行，我们不需要中间步骤来准备代码；我们可以在硬件上直接运行解释型语言！

这允许硬件制造商构建小型、低成本的板子，这些板子将 MicroPython 集成在微处理器（通常是）的同一芯片上。这使您能够连接到板子，编写代码，并执行它，而无需任何额外的工作。

您可能认为，为了将 Python 3 缩减到适合小型芯片且内存有限的尺寸，语言被简化了，缺乏功能。这离事实越远越好。事实上，MicroPython 是 Python 3 核心功能的完整实现，包括紧凑的运行时和交互式解释器。它支持读取和写入文件、加载模块、与 GPIO 引脚等硬件交互、错误处理等等。最好的是，Python 3 代码的优化允许它编译成二进制，大约需要 256K 内存来存储二进制文件，并以至少 16K 的 RAM 运行。

然而，MicroPython 没有实现 Python 3 语言中的几件事情。以下几节将向您展示您可以使用 MicroPython 做什么以及您不能使用 MicroPython 做什么。

### MicroPython 功能

MicroPython 最大的特点当然是它运行 Python。这允许您创建简单、高效指定且易于理解的程序。仅此一点，我认为，就是它相对于其他如 Arduino 等板子的最大优势。以下列出了一些 MicroPython 支持的功能。我们将在本书的其余部分更详细地了解这些功能：

*   *交互式解释器*：MicroPython 板内置了一个特殊的交互式控制台，您可以通过连接 USB 线缆到板子来访问它。回想一下第 1 章，控制台被称为读取-评估-打印循环（REPL），允许您逐行输入代码并执行它。这是一个原型化代码或开发项目时运行项目的绝佳方式。

*   *Python 标准库*：MicroPython 还支持许多标准 Python 库。一般来说，您可以期望 MicroPython 支持超过 80%的最常用库。这些包括解析 JavaScript 对象表示法（JSON）^(⁶)、套接字编程、字符串操作、文件输入/输出，甚至正则表达式支持。

*   *硬件级库*：MicroPython 内置了允许您直接访问硬件的库，无论是打开或关闭模拟引脚、读取模拟数据、读取数字数据，甚至通过脉冲宽度调制（PWM）控制硬件——这是一种通过快速调制设备功率来限制设备功率的方式，例如，使风扇转速低于全功率。

*   *可扩展性*：MicroPython 也是可扩展的。这对于需要以低级别（在 C 或 C++中）实现某些复杂库的高级用户来说是一个很好的功能，并将新库包含在 MicroPython 中。是的，这意味着您可以将自己的独特代码内置并使其成为 MicroPython 功能集的一部分。

为了回答您的“我可以用 MicroPython 做什么？”这个问题，答案是相当多的！您可以使用 MicroPython 控制连接到 MicroPython 板上的硬件，编写代码模块以扩展程序的功能，并将它们存储起来以供以后检索（就像您在 PC 上的 Python 中一样），等等。您可以连接的硬件包括开关 LED、驱动伺服电机、读取传感器，甚至显示 LCD 上的文本。一些板子还支持 WiFi 无线电形式的网络支持。几乎您可以用其他微控制器板做的任何事情，您都可以用 MicroPython 板做。

然而，在芯片上运行 MicroPython 有一些限制。



### MicroPython 的局限性

MicroPython 最大的局限性在于其易用性。使用 Python 的便捷性意味着代码会即时解释。虽然 MicroPython 高度优化，但解释器仍然存在一定的性能损失。这意味着那些需要高精度操作的项目，如以高频率采样数据或通过连接（USB、硬件接口等）进行通信的项目，可能无法运行得足够快。对于这些领域，我们可以通过扩展 MicroPython 语言，添加用于处理低级通信的优化库来克服这个问题。

MicroPython 也比其他微控制器平台（如 Arduino）占用更多的内存。通常情况下，这并不是问题，但如果你发现程序开始变得庞大，你应该考虑这一点。使用大量库的大程序可能会消耗比你预期的更多内存。再次强调，这与 Python 的易用性有关——这是需要付出的代价。

最后，正如之前提到的，MicroPython 并没有实现所有 Python 3 库的功能。然而，你应该会发现它拥有构建物联网项目（以及更多）所需的一切。

我的 Python 技能适用于 MicroPython 吗？

如果你已经学会了如何用 Python 编程，你可能期望看到 MicroPython 有一些与众不同或甚至古怪的地方。好消息是，你现有的 Python 技能就足够你使用 MicroPython。确实，MicroPython 和 Python 使用相同的语法；没有需要学习的新内容。正如你将在接下来的几章中看到的，MicroPython 实现了 Python 库的子集，但仍然非常接近 Python。

### MicroPython 运行在哪些平台上？

由于 MicroPython 的日益流行，可供运行 MicroPython 的板子种类越来越多，并且这些板子正在不断添加。这其中的部分原因是一些开发者为特定的处理器和平台编译了 MicroPython 的版本，你可以下载并安装到板子上。这就是 Raspberry Pi Pico 的工作原理。

一个 MicroPython，多个板子

还有其他一些微控制器和微处理器板可以原生运行 MicroPython（出厂时已安装）或可以加载 MicroPython 二进制文件，例如，pyboard ([`https://micropython.org/`](https://micropython.org/))，这是 MicroPython 的实施者创建的第一个 MicroPython 板。还有 WiPy ([`https://pycom.io/`](https://pycom.io/))，这是一块优秀的物联网板。还有 Espressif (ESP) 板和 Arduino 的 MicroPython 版本。

然而，一些其他板子使用的是稍微不同的 MicroPython 库组合，因为一些 MicroPython 板有不同的硬件。在学习在线示例时请注意，确保你参考的是通用的 MicroPython 示例或针对 Pico 定制的示例。本书将专注于 Pico。

接下来，让我们谈谈在 PC 上使用 Python 进行实验，以学习这门语言。

### 在 PC 上使用 Python 进行实验

由于 MicroPython 是 Python（仅为了优化目的而略微缩小），你可以在 PC 上运行 Python 并对语言进行实验。即使你已经有一个 MicroPython 板，我也建议你在 PC 上加载 Python。你可能会发现使用 PC 来尝试事物更加方便，因为你能够更好地控制环境。然而，你的 PC 无法与电子组件或硬件（如 MicroPython 板）通信，所以虽然你可以在 PC 上做很多事情，但你无法测试与硬件通信的代码。但你可以测试基本构造，如函数调用、打印消息等。

那么，为什么还要这样做呢？简单来说，使用你的 PC 来调试 Python 代码将允许你在尝试 MicroPython 板之前，完成并使大部分项目工作。更具体地说，通过在 PC 上开发平凡的事物，你可以消除在 MicroPython 板上调试代码时可能遇到的大量潜在问题。这是新手程序员犯的第一个错误——在没有测试较小部分的情况下编写整个解决方案。始终从小处着手，一次测试一小部分代码，只添加那些经过测试并证明可以正常工作的部分。

你开始所需的一切就是下载并安装 Python 3（例如，Python 3.9.6 是最新的，但新版本会定期发布）。以下部分简要介绍了如何在各种平台上安装 Python。有关此处未列出的平台的详细信息，请参阅 Python 维基百科在 [`https://wiki.python.org/moin/BeginnersGuide/Download`](https://wiki.python.org/moin/BeginnersGuide/Download)。

注意

目前有两种 Python 版本可用——Python 2 和 Python 3。由于 MicroPython 基于 Python 3，你需要安装 Python 3 版本，而不是 Python 2 版本。

幸运的是，今天的大多数计算机都预装了 Python。如果你不确定，打开终端窗口（命令窗口）并输入以下命令：

```
$ python –version
Python 3.9.6
```

如果你得到的结果与前面显示的类似，你就有你需要的东西。如果没有，你应该在 PC 上安装 Python。某些计算机可能同时安装了 Python 2 和 Python 3。在这种情况下，你可能看到与前面显示的不同版本。

如果你看到类似 Python 2.7.X 的版本，你的机器上仍然有可能安装了 Python 3。一些系统同时安装了 Python 2 和 Python 3。要运行 Python 3，请使用以下命令：

```
$ python3
```

如果 Python 3 未安装或版本较旧，请使用以下部分在您的系统上安装 Python。你应该始终安装最新版本。你可以从 [`www.python.org/downloads/`](http://www.python.org/downloads/) 下载 Python 3。



#### 在 Windows 10 上安装 Python 3

大多数 Windows 机器都没有包含 Python，您必须安装它。您可以从 [Python 官网下载 Windows 版本的 Python 3](http://www.python.org/downloads/windows/)。您将找到适用于 32 位和 64 位的常规 Windows 安装程序选项，以及基于 Web 的安装程序和 .zip 格式。大多数人会使用 Windows 安装程序选项，但如果您有手动安装 Python 的高级需求，您可以使用其他选项。

下载 Python 后，您可以启动安装程序。例如，在我的 Windows 10 机器上，我在名为“最新 Python 3 发布 – Python 3.9.6”的链接下下载了文件。如果您向下滚动，您将找到所需的安装程序。例如，我点击了 Windows 64 位机器的安装程序。这下载了一个名为 `python-3.9.6-amd64.exe` 的文件，我将其定位在我的下载文件夹中，并通过双击文件来执行它。

像大多数 Windows 安装程序一样，您可以逐步通过各个屏幕，同意许可协议，指定您想要安装的位置，并最终启动安装。图 2-2 展示了安装程序运行的示例。

![](img/514495_1_En_2_Fig2_HTML.jpg)

图 2-2

在 Windows 10 上安装 Python 3.9.6

提示

如果您遇到问题或需要更详细的说明，请参阅 How-To Geek 上的优秀文章：[如何在 Windows 上安装 Python](http://www.howtogeek.com/197947/how-to-install-python-on-windows/)。

安装完成后，您可以尝试上一节中的测试来验证安装。如果您没有修改您的 PATH 变量，您可能需要使用开始菜单上的 Python 控制台快捷方式来启动控制台。

实际上，如果您运行安装程序并且无法启动 Python，您可以通过再次运行安装程序来修复此问题。当您再次启动安装程序时，您将收到有关如何进行的提示。如图 2-3 所示，点击 *修改* 选项。

![](img/514495_1_En_2_Fig3_HTML.jpg)

图 2-3

在 Windows 10 上修改 Python 3.9.6 安装

在下一屏幕上，确保选中 *pip* 选项，并如图 2-4 所示点击 *下一步*。Pip 是一个特殊的 Python 包安装程序，您将需要使用它来安装额外的 Python 库。

![](img/514495_1_En_2_Fig4_HTML.jpg)

图 2-4

在 Windows 10 上选择 Python 3.9.6 安装的可选功能

在下一屏幕上，确保如图 2-5 所示选中创建快捷方式和将 Python 命令添加到环境变量的复选框。

![](img/514495_1_En_2_Fig5_HTML.jpg)

图 2-5

在 Windows 10 上选择 Python 3.9.6 安装的高级选项

#### 在 macOS 上安装 Python 3

如果您正在使用 macOS，您可能已经安装了 Python，因为大多数 macOS 版本默认安装 Python。但是，如果您之前无法运行 Python 版本命令或它不是正确的版本，您仍然可以从 Python 网站下载最新的 Python 3（[Python 官网下载 macOS 版本的 Python 3](http://www.python.org/downloads/mac-osx/)）。您将找到几个版本，但您应该下载与您的硬件匹配的最新版本。您将找到基于 Intel 的安装程序和通用安装程序。如果您不确定，请尝试通用安装程序。

下载 Python 后，您可以启动安装程序。例如，在我的 iMac 上，我在名为“最新 Python 3 发布 – Python 3.9.6”的链接下下载了最新的 Python 3 文件。如果您向下滚动，您将找到所需的安装程序。例如，我点击了 Intel 机器的安装程序。这下载了一个名为 `python-3.9.6-macosx10.9.pkg` 的文件，我将其定位在我的 `Downloads` 文件夹中并执行。

像大多数安装程序一样，您可以逐步通过各个屏幕，同意许可协议，指定您想要安装的位置，并最终启动安装。图 2-6 展示了安装程序运行的示例。

![](img/514495_1_En_2_Fig6_HTML.jpg)

图 2-6

在 macOS 上安装 Python 3.9.6

注意

根据您运行的 macOS 版本和您的安全设置，您可能需要更改它们以运行安装程序，因为它是未经识别的开发者签名的。请参阅 *系统偏好设置* 中的 *安全性与隐私* 面板。

安装完成后，您可以尝试上一节中的测试来验证安装。

#### 在 Linux 上安装 Python 3

如果您正在使用 Linux，您安装 Python 的方式将根据平台而有所不同。例如，Ubuntu 使用 apt-get 命令，而其他发行版有不同的包管理器。使用您平台的默认包管理器安装 Python 3.6（或更高版本）。

例如，在 Debian 或 Ubuntu 上，我们使用以下命令安装 Python 3.9 包。第一个命令更新包以确保我们有最新的包引用。第二个命令启动必要的文件下载并安装 Python：

```
$ sudo apt-get update
$ sudo apt-get install python3.9
```

安装完成后，您可以尝试上一节中的测试来验证安装。



#### 运行 Python 控制台

现在让我们在我们的电脑上运行一些测试。回想一下，我们可以通过打开一个终端窗口（命令提示符）并输入命令 `python`（或根据您的安装情况输入 `python3`）来打开 Python 控制台。

一旦看到提示符，请在提示符下输入以下代码（`>>>`）。此代码将在屏幕上打印一条消息。末尾的 `\n` 是一个特殊的、非打印字符，它发出回车（就像按下 *ENTER* 键一样）以移动到新的一行。

```
print ("Hello, World!")
```

当您输入此代码时，您将立即看到结果。回想一下，解释器一次执行一行代码——每次您按 Enter 键。然而，与运行存储在文件中的程序不同，您在控制台中输入的代码不会保存。以下是在 Windows 10 上运行 Python 控制台的示例。请注意，我输入了一个简单的程序——经典的“Hello, World!”示例：

```
C:\> python –version
Python 3.9.6
C:\> python
Python 3.9.6 (tags/v3.9.6:db3ff76, Jun 28 2021, 15:26:21) [MSC v.1929 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> print("Hello, World!")
Hello, World!
>>> quit()
C:\>
```

要退出控制台，请输入前面显示的代码 `quit()`。您还可以输入命令 `help()` 来启动 Python 帮助实用程序。在这里，您可以输入不同的命令以获取有关 Python 的帮助。例如，在帮助提示符下，您可以输入 `topics` 命令以快速了解解释器中可用的命令，如列表 2-1 所示。您可以按 CTRL+C 退出帮助实用程序。

```
>>> help()
Welcome to Python 3.9's help utility!
If this is your first time using Python, you should definitely check out
the tutorial on the Internet at https://docs.python.org/3.9/tutorial/.
Enter the name of any module, keyword, or topic to get help on writing
Python programs and using Python modules.  To quit this help utility and
return to the interpreter, just type "quit".
To get a list of available modules, keywords, symbols, or topics, type
"modules", "keywords", "symbols", or "topics".  Each module also comes
with a one-line summary of what it does; to list the modules whose name
or summary contain a given string such as "spam", type "modules spam".
help> topics
Here is a list of available topics.  Enter any topic name to get more help.
ASSERTION           DELETION           LOOPING        SHIFTING
ASSIGNMENT          DICTIONARIES       MAPPINGMETHODS SLICINGS
ATTRIBUTEMETHODS    DICTIONARYLITERALS MAPPINGS       SPECIALATTRIBUTES
ATTRIBUTES          DYNAMICFEATURES    METHODS        SPECIALIDENTIFIERS
AUGMENTEDASSIGNMENT ELLIPSIS           MODULES        SPECIALMETHODS
BASICMETHODS        EXCEPTIONS         NAMESPACES     STRINGMETHODS
BINARY              EXECUTION          NONE           STRINGS
BITWISE             EXPRESSIONS        NUMBERMETHODS  SUBSCRIPTS
BOOLEAN             FLOAT              NUMBERS        TRACEBACKS
CALLABLEMETHODS     FORMATTING         OBJECTS        TRUTHVALUE
CALLS               FRAMEOBJECTS       OPERATORS      TUPLELITERALS
CLASSES             FRAMES             PACKAGES       TUPLES
CODEOBJECTS         FUNCTIONS          POWER          TYPEOBJECTS
COMPARISON          IDENTIFIERS        PRECEDENCE     TYPES
COMPLEX             IMPORTING          PRIVATENAMES   UNARY
CONTEXTMANAGERS     LISTLITERALS       SEQUENCEMETHODS
CONVERSIONS         LISTS              SEQUENCE
DEBUGGING           LITERALS           SEQUENCES
help>
You are now leaving help and returning to the Python interpreter.
If you want to ask for help on a particular object directly from the
interpreter, you can type "help(object)".  Executing "help('string')"
has the same effect as typing a particular string at the help> prompt.
>>>
列表 2-1
在 Python 解释器中获取帮助
```

虽然这展示了如何在您的电脑上运行 Python，但这并不那么有趣。让我们看看一些更复杂的东西。

#### 使用解释器运行 Python 程序

假设您的项目需要您将数据保存到文件或可能从文件中读取数据。与其试图在 MicroPython 板上解决这个问题，我们不如在我们的电脑上对文件进行实验！

在下一个示例中，我将数据写入文件，然后读取数据并打印出来。不必太担心理解代码——只需阅读即可——它非常直观。`with` 语句允许我们在代码块内打开文件并对其进行操作，然后在退出代码块时自动为我们关闭它。列表 2-2 显示了此示例的代码。我使用文本编辑器并将文件保存为 `file_io.py`。

```
# 步骤 1：创建一个文件并写入一些数据
with open("log.txt", "w") as new_file:    # 使用 "write" 模式
new_file.write("1,apples,2.5\n")   # 写入一些数据
new_file.write("2,oranges,1\n")    # 写入一些数据
new_file.write("3,peaches,3\n")    # 写入一些数据
new_file.write("4,grapes,21\n")    # 写入一些数据
# 步骤 2：打开一个文件并读取数据
with open("log.txt", "r") as old_file:  # 使用 "read" 模式
# 使用循环读取文件中的所有行
for row in old_file.readlines():
columns = row.strip("\n").split(",") # 按逗号分割行
print(" : ".join(columns))  # 使用冒号分隔符打印行
列表 2-2
文件 I/O 示例
```

我将代码保存到文件中，以向您展示如何使用以下命令使用 Python 解释器执行您的 Python 脚本：

```
python ./file_io.py
```

列表 2-3 显示了运行脚本的输出。

```
$ python ./file_io.py
1 : apples : 2.5
2 : oranges : 1
3 : peaches : 3
4 : grapes : 21
列表 2-3
文件 I/O 示例的输出
```

请注意，代码通过将原始写入中使用的逗号交换为空格、冒号和另一个空格来更改数据中的分隔符。代码通过按逗号分割读取的行（字符串）来执行此操作。列数据包含三个部分。我们使用 `join()` 方法重新连接字符串并打印它。花点时间阅读代码，您将看到这些方面。如您所见，Python 很容易阅读。

现在我们已经在我们的电脑上简要地实验了 Python（我们将在下一章中看到更多内容），让我们看看如何在 Raspberry Pi Pico 上使用 MicroPython。我们之前已经看到了一些演示，但这次您可以亲自尝试。

## 工作原理

回想一下，MicroPython 是为小型微控制器平台设计的。这些微控制器平台中的一些使用一个特殊的芯片，该芯片包含 MicroPython 二进制文件（库、基本磁盘 I/O、引导等）以及微控制器、内存和支持组件。

当您使用 MicroPython 板（就像大多数微控制器一样）时，您必须首先编写代码然后再执行它。如果您使用 REPL，您实际上是在编写代码的同时执行它，代码不会保存在板上。如果您想存储代码并在启动时执行它（例如），您必须将其加载到板上。您可以通过两种方式之一完成此操作。您可以使用设计用于使用原始 REPL 的命令行实用程序，它允许从脚本中输入和执行 Python 代码以执行文件操作，或者您可以使用 Thonny 编写和复制您的程序（脚本文件）到板上。让我们看看如何使用每种方法。

注意

一些其他 MicroPython 板在通过 USB 线缆连接到您的电脑时具有 USB 闪存驱动器。Pico 没有此功能，因此您必须使用实用程序或 Thonny 来编辑或复制 Pico 上的文件。



### 使用实用工具进行文件操作

在 Pico 上，有几种实用工具可用于处理文件。所有这些工具都使用某种形式的原始 REPL 来通过 Python 代码执行文件系统操作，以列出和复制文件。我们将了解如何使用以下工具之一，但其他选项的工作方式类似：

*   *远程 MicroPython shell*：[`github.com/dhylands/rshell`](https://github.com/dhylands/rshell)

*   *mpfshell*：[`github.com/wendlers/mpfshell`](https://github.com/wendlers/mpfshell)

*   *Adafruit MicroPython 工具（ampy）*：[`github.com/scientifichackers/ampy`](https://github.com/scientifichackers/ampy)

让我们看看如何使用 Adafruit MicroPython 工具（ampy）。您可以使用以下命令安装 ampy：

```
$ pip3 install adafruit-ampy
```

安装完成后，您可以使用 ampy 作为命令行工具来执行文件操作。列表 2-4 展示了 ampy 的帮助功能。

```
ampy --help
Usage: ampy [OPTIONS] COMMAND [ARGS]...
ampy - Adafruit MicroPython Tool
Ampy is a tool to control MicroPython boards over a serial connection.
Using ampy you can manipulate files on the board's internal filesystem and
even run scripts.
Options:
-p, --port PORT    Name of serial port for connected board.  Can optionally
specify with AMPY_PORT environment variable.  [required]
-b, --baud BAUD    Baud rate for the serial connection (default 115200).
Can optionally specify with AMPY_BAUD environment
variable.
-d, --delay DELAY  Delay in seconds before entering RAW MODE (default 0).
Can optionally specify with AMPY_DELAY environment
variable.
--version          Show the version and exit.
--help             Show this message and exit.
Commands:
get    Retrieve a file from the board.
ls     List contents of a directory on the board.
mkdir  Create a directory on the board.
put    Put a file or folder and its contents on the board.
reset  Perform soft reset/reboot of the board.
rm     Remove a file from the board.
rmdir  Forcefully remove a folder and all its children from the board.
run    Run a script and print its output.
Listing 2-4
Adafruit MicroPython Tool (ampy) Help
```

在这里，我们看到了如何使用选项连接到我们的 Pico 以及可用的命令。我们只需要指定端口，可选地指定波特率，然后选择八个命令之一。例如，如果您想以 115200 波特率连接到 Windows 10 上的（COM3）板，并列出文件系统的内容，请使用以下命令：

```
$ ampy -p COM3 -b 115200 ls
```

如果您正在使用 Linux 或 macOS，请使用设备文件（如`/dev/tty...`）代替 COM3。

注意

Adafruit 已停止开发 ampy，以专注于他们的 CircuitPython 变体，但该实用工具是现有工具中最好的，也是最容易使用的。

让我们看看 ampy 的实际应用。首先，在您的 PC 上创建一个包含以下内容的文件。将其保存为`hello_pico.py`。

```
print("Hello from Pico!")
```

现在，打开 PC 上的终端，导航到保存文件的文件夹。然后，输入以下命令连接到 Pico：

```
$ ampy -p COM3 -b 115200 put hello_pico.py
```

您不会看到任何输出以知道文件复制是否成功，但您可以使用以下命令列出文件系统中的文件：

```
$ ampy -p COM3 -b 115200 ls
/hello_pico.py
```

在这里，我们看到文件已复制。我们可以使用以下命令运行（执行）该文件：

```
$ ampy -p COM3 -b 115200 run hello_pico.py
Hello from Pico!
```

最后，您可以使用以下命令删除文件以在文件系统中为其他文件节省空间。请注意，Pico 只有 1.4MB 的空间来保存文件。

```
$ ampy -p COM3 -b 115200 rm hello_pico.py
```

如您所见，使用 ampy 很容易，但它不如 GUI 那样好。这就是 Thonny 使这些操作变得更好的地方。

#### 使用 Thonny 进行文件操作

您可以在 Thonny 内部对 Pico 执行文件系统操作。首先，将您的 Pico 板连接到您的 PC。然后，只需单击*查看* ➤ *文件*菜单。然后，将打开一个工具窗口，允许您查看当前工作目录中的 PC 文件以及 Pico 上的文件。

您可以在列出的任何文件上右键单击，将其从 Pico 下载到您的 PC，或者您可以使用子菜单查看如图 2-7 所示的可用所有命令。

![](img/514495_1_En_2_Fig7_HTML.png)

图 2-7

文件查看器（Thonny）

要使用 Thonny 将文件复制到 Pico，首先在文件工具窗口的顶部导航到 PC 上的文件，然后选择文件，如图 2-8 所示。回想一下，我们在上一节中创建了 hello_pico.py 文件。

![](img/514495_1_En_2_Fig8_HTML.jpg)

图 2-8

将文件复制到 Pico – 选择文件（Thonny）

接下来，右键单击文件并选择*上传到/*，如图 2-9 所示。

![](img/514495_1_En_2_Fig9_HTML.jpg)

图 2-9

将文件复制到 Pico – 复制（Thonny）

现在您将在 Pico 上看到该文件。然后，您可以通过双击 Pico 部分中的文件来打开该文件。将打开一个新标签，其中包含文件名周围的方括号，以指示该文件是远程文件。现在您可以使用运行命令运行它，如图 2-10 所示。

![](img/514495_1_En_2_Fig10_HTML.png)

图 2-10

在 Pico 上打开和执行文件（Thonny）

如您所见，使用 Thonny 与 Pico 上的文件一起工作非常容易。

现在，让我们看看我们可以使用 MicroPython 做什么。以下部分使用几个示例项目向您展示您可以使用 MicroPython 板做什么。再次，我将以最小量的解释和有关硬件的细节介绍这些示例。我们将在第 4 章中学习更多关于硬件的知识。

## MicroPython 的起步

如果您像我一样遇到新技术，您可能希望尽快开始。如果您已经拥有 Pico，您可以跟随本节中的示例，并了解 MicroPython 的一些更多示例。这些示例将使用板载 LED，该 LED 位于微型 USB 端口左侧，如图 2-11 所示。

![](img/514495_1_En_2_Fig11_HTML.jpg)

图 2-11

定位板载 LED（Pico）

LED 是一个单色（绿色）LED，您可以将其打开和关闭。这可能看起来并不有趣，但使用这个简单的组件将帮助您熟悉在 Thonny 中创建新的代码文件、将它们上传到 Pico 以及执行它们。

提示

如果您想知道哪些协议在引脚上受支持，您可以访问[`datasheets.raspberrypi.com/pico/Pico-R3-A4-Pinout.pdf`](https://datasheets.raspberrypi.com/pico/Pico-R3-A4-Pinout.pdf) 以查看引脚及其用途的完整列表。

您还将了解更多关于如何与硬件接口的信息，但不必过于担心每行代码的作用。我们将随着更复杂的示例的进展而了解更多。



### 示例 1 – LED 闪烁

在这个示例中，我们将编写代码来打开板上的 LED。而不仅仅是简单地打开它，让我们使用一个称为循环的结构来每 250 毫秒打开和关闭它。因此，它会快速闪烁。在我解释代码之前，让我们看看完整的代码。列表 2-5 展示了代码的样式。别担心，我会在列表之后解释每一行代码。

```
#
# 微型 Python 入门 – 第 2 章
#
# 示例 1 - LED 闪烁
#
# 查尔斯·贝尔博士
#
import time
from machine import Pin # 从 machine 库中导入 Pin 类
led = Pin(25, Pin.OUT)  # 获取 LED 实例（来自 GPIO 引脚 25）
led.off()               # 确保它首先关闭
for i in range(0, 20):  # 运行缩进的代码 20 次
led.on()            # 打开 LED
time.sleep(0.250)   # 等待 250 毫秒
led.off()           # 关闭 LED
time.sleep(0.250)   # 等待 250 毫秒
led.off()               # 最后关闭 LED
print("完成！")          # 再见！
列表 2-5
LED 闪烁
```

代码的前几行是注释行。这些行在 MicroPython 中被忽略，是向他人传达你的程序正在做什么的一种方式。如果你使用的是 REPL 控制台而不是跟随本教程，请在输入代码时跳过注释行。

接下来是一行代码，用于导入基础硬件库（`machine`）。此库针对 Pico，提供了板上所有组件。我们还导入了 `time` 库，因为我们稍后需要使用 `sleep()` 方法来暂停执行。这将允许 LED 在特定时间内保持打开（或关闭）状态。

接下来的两行代码通过使用来自 machine 库的 Pin 类（`Pin`）初始化一个变量（`led`），创建一个表示 GPIO 号码 25（引脚的物理号码）上板载 LED 的 `Pin` 类变量。这创建了一个我们可以使用的对象实例。在这种情况下，我们立即通过调用 `led.off()` 关闭 LED。

接下来是代码的主要部分——一个循环！在这种情况下，它是一个 `for` 循环，设计为根据缩进来运行其下面的代码块 20 次。for 循环使用计数器 `i` 和 `range(1, 20)` 函数返回的值 `1` 到 `20`。在循环体（缩进部分）中，我们首先使用 `led.on()` 打开 LED，然后使用 `time.sleep()` 方法等待 250 毫秒，然后再次关闭 LED 并等待另一个 250 毫秒。我们使用 `0.250` 因为 `sleep()` 方法使用秒而不是毫秒。最后，我们关闭 LED 并打印一条消息，表示我们已经完成。

如果你想逐行将此代码输入到 REPL 控制台中，也可以，但由于我们有一个很好的 IDE，即 Thonny，让我们使用它。首先，使用 *文件* ➤ *新建* 菜单打开一个新文件，并按列表中所示输入代码行。接下来，使用 *文件* ➤ *保存* 菜单保存文件。这将打开一个新对话框，如图 2-12 所示，您可以选择保存文件的位置。您应该选择 *Raspberry Pi Pico* 选项。

![](img/514495_1_En_2_Fig12_HTML.jpg)

图 2-12

保存到何处？对话框（Thonny）

接下来，您将看到一个保存对话框，如图 2-13 所示。如果您已经在您的 Pico 上创建了目录，您可以导航到您想要保存文件的位置。将文件命名为 `example1.py` 并点击确定。

![](img/514495_1_En_2_Fig13_HTML.jpg)

图 2-13

保存对话框（Thonny）

接下来，我们可以运行示例。为此，您可以通过点击工具栏上的 *运行* 按钮（带有箭头的绿色小按钮）或点击 *运行* ➤ *运行当前脚本* 菜单来实现。您将看到 MicroPython 控制台在壳选项卡中显示，程序正在执行。您还应该看到 Pico 上的绿色 LED 快速闪烁。图 2-14 展示了在 Thonny 中运行示例的示例。如果您想让它闪烁得更慢，只需调整 `time.sleep()` 调用并增加值到 `0.500` 或甚至 `1.0`。

![](img/514495_1_En_2_Fig14_HTML.png)

图 2-14

运行示例 1（Thonny）

如果您一直跟随本章，现在您应该在您的 Pico 上看到两个文件，如图中所示。



### 示例 2 – 切换 LED

现在，让我们修改上一个示例，使用一个辅助函数。在这种情况下，我们将使用 `toggle()` 方法来打开和关闭 LED。基本上，无论它处于什么状态，`toggle()` 都会将其设置为相反状态。让我们来点新意，使用不同的循环（一个 `while` 循环）并在循环内部使用计数器，我们将延迟和切换放入我们创建的方法中。所以，它就像上一个示例一样，但正如你将看到的，展示了更多的复杂性。由于它更复杂，我将在展示完整的代码之前分部分讲解代码。

回想一下上一个示例，我们必须导入两个东西：来自 `machine` 库的 `Pin` 类和时间库，如下所示：

```
import time
from machine import Pin
```

接下来，我们将使用一个名为常量的新概念。它们只是用于我们将会使用且永远不会改变值的占位符。当在代码的多个地方使用时，它们特别有用。我们将创建一个用于睡眠时间的常量，另一个用于最大闪烁次数，我们将使用它来结束 `while` 循环。以下显示了常量的正确语法：

```
SLEEP_TIME = 0.250           # 睡眠时间（以毫秒为单位）
MAX_BLINKS = 20              # 最大闪烁次数
```

接下来，我们创建一个名为 `blink_led()` 的新方法，如下所示。在这里，我们使用 `def` 子句定义方法，并缩进我们想要包含的所有代码。在这里，我们调用 `toggle()` 方法和 `time.sleep()`。这是组织代码的常见方式，并使您能够从代码的不同位置重用一些代码行，以消除重复：

```
def blink_led():
led.toggle()             # 切换 LED
time.sleep(SLEEP_TIME)
```

随后，我们像之前一样实例化一个用于引脚的类变量，然后初始化一个用于循环的计数变量。`while` 循环的写法与 `for` 循环不同。在这种情况下，我们将条件放在循环的顶部，只要条件为真，循环就会执行。为了使其为假并停止循环，我们只需在循环体中将计数器递增，如下所示：

```
count = 0                    # 初始化计数器
while count < MAX_BLINKS:    # 当计数器小于最大闪烁次数时运行
blink_led()              # 切换 LED
count = count + 1        # 递增计数器
```

其余的代码与上一个示例相同。列表 2-6 显示了完整的代码。阅读几遍，直到你确信它将工作。

```
#
# 微 Python 入门 – 第 2 章
#
# 示例 2 - 切换 LED
#
# 查尔斯·贝尔博士
#
import time
from machine import Pin
# 常量
SLEEP_TIME = 0.250           # 睡眠时间（以毫秒为单位）
MAX_BLINKS = 20              # 最大闪烁次数
# 创建一个切换 LED 并等待 250 毫秒的方法
def blink_led():
led.toggle()             # 切换 LED
time.sleep(SLEEP_TIME)
led = Pin(25, Pin.OUT)       # 获取 LED 实例（来自 GPIO 引脚 25）
led.off()                    # 确保它首先关闭
count = 0                    # 初始化计数器
while count < MAX_BLINKS:    # 当计数器小于最大闪烁次数时运行
blink_led()              # 切换 LED
count = count + 1        # 递增计数器
led.off()                    # 在最后关闭 LED
print("Done!")               # 再见！
列表 2-6
示例 2\. 切换 LED
```

如果您正在跟随，请将此文件保存到您的 Pico 上为 `example2.py`。有关保存文件的说明，请参阅上一个示例。

通过单击工具栏上的 *运行* 按钮（一个小绿色按钮，带有箭头）或单击 *运行* ➤ *运行当前脚本* 菜单来运行代码，您将看到 LED 打开和关闭。

然而，这段代码中有一个错误（缺陷或逻辑错误）。你能找到吗？我会给你一个提示。运行代码并计算 LED 打开的次数。

它打开了多少次？现在，回到并再次运行第一个示例。LED 打开了多少次？如果你发现 LED 在这个示例中打开了 10 次，但在上一个示例中打开了 20 次，你就找到了显示逻辑错误的证据（数据）。现在，逻辑错误在哪里？

如果你认为它与 `blink_led()` 方法或常量有关，你就对了。

现在，看看我们的第一个示例。我们在 `for` 循环中做了什么？我们打开它，等待，然后关闭它，再等待一会儿。这影响了 LED 的“闪烁”，我们做了 20 次。

但在本例中，我们使用了 `toggle()`，它只在 LED 关闭时打开它，在打开时关闭它。我们也做了 20 次。你看到我们哪里出错了？

你可能想通过将常量 `MAX_BLINKS` 改为 40 来修复这个问题，这将有效，但逻辑错误实际上在 `blink_led()` 方法中。我们应该像下面这样调用 `toggle()` 方法两次：

```
def blink_led():
led.toggle()             # 切换 LED
time.sleep(SLEEP_TIME)
led.toggle()             # 切换 LED
time.sleep(SLEEP_TIME)
```

去做这个更改。你现在应该看到 LED 照亮了 20 次。

这种错误是我们可能无意中引入的，特别是如果我们构建自己的逻辑来控制硬件。⁷ 这就是为什么最好让硬件为我们工作，我们将在下一个示例中这样做。



### 示例 3 – 定时器

本例演示了如何使用带有回调函数的定时器。这只是一个我们在定时器“触发”时创建的执行方法。也就是说，我们在代码中创建一个函数，然后告诉 MicroPython 在定时器闹钟或频率周期（也称为触发）时执行该函数。本例基于上一个示例，但使用定时器而不是循环。

我们将使用与上一个示例相同的导入，但增加一个额外的库——如下所示的 `Timer` 库：

```
import time
from machine import Pin, Timer
```

我们仍然需要 `SLEEP_TIME` 常量，但不需要 `MAX_BLINKS` 常量。`blink_led()` 函数略有改动。我们在参数列表中添加了定时器变量，如下所示。这样我们就可以将方法用作 `Timer` 类的回调：

```
def blink_led(timer):
led.toggle()             # 切换 LED
time.sleep(SLEEP_TIME)
led.toggle()             # 切换 LED
time.sleep(SLEEP_TIME)
```

接下来，我们像之前一样设置引脚，并初始化一个 `Timer` 类实例变量，如下所示：

```
led = Pin(25, Pin.OUT)       # 获取 LED 实例（来自 GPIO 引脚 25）
timer = Timer()              # 获取定时器实例
led.off()                    # 确保它首先关闭
```

现在我们可以使用频率 2.0 设置定时器，这意味着每秒（或每 500 毫秒）触发（调用）`blink_led()` 方法两次（或每 500 毫秒），模式为周期性，我们不指定 () 来传递 `blink_led()` 方法的地址，如下所示：

```
timer.init(freq=2.0, mode=Timer.PERIODIC, callback=blink_led)
time.sleep(10)               # 等待 10 秒
timer.deinit()               # 关闭定时器
```

注意，我们添加了一个 `sleep()` 方法来睡眠 10 秒，然后调用 `deinit()` 来关闭定时器。这将有效地让代码运行 10 秒，每秒闪烁 LED 两次，共 20 次。我们调用 `deinit()` 来关闭定时器。否则，定时器将继续运行，即使我们的代码已经完成。所以，是的，你可以生成代码来自行执行。酷，对吧？

列表 2-7 展示了完整的代码。仔细阅读几遍，直到你确信它将正常工作。

```
#
# MicroPython 入门 – 第 2 章
#
# 示例 3 - 使用定时器闪烁 LED
#
# 查尔斯·贝尔博士
#
import time
from machine import Pin, Timer
# 常量
SLEEP_TIME = 0.250           # 睡眠时间（以毫秒为单位）
# 创建一个定时器回调方法来切换 LED
def blink_led(timer):
led.toggle()             # 切换 LED
time.sleep(SLEEP_TIME)
led.toggle()             # 切换 LED
time.sleep(SLEEP_TIME)
led = Pin(25, Pin.OUT)       # 获取 LED 实例（来自 GPIO 引脚 25）
timer = Timer()              # 获取定时器实例
led.off()                    # 确保它首先关闭
# 使用定时器每秒闪烁两次或每 500 毫秒
timer.init(freq=2.0, mode=Timer.PERIODIC, callback=blink_led)
time.sleep(10)               # 等待 10 秒
timer.deinit()               # 关闭定时器
led.off()
print("Done!")               # 再见！
列表 2-7
示例 3\. 使用定时器闪烁 LED
```

如果你在跟随，请将此文件保存到你的 Pico 上为 `example3.py`。有关保存文件的说明，请参阅上一个示例。

当你通过点击工具栏上的 *运行* 按钮（一个小绿色按钮，带有箭头）或点击 *运行* ➤ *运行当前脚本* 菜单来运行代码时，你会看到 LED 亮起和熄灭。尝试数一下 LED 亮起的次数，以确信代码按描述工作。

在这里，我们看到一个更复杂的示例，不使用计数循环来闪烁 LED。虽然定时器可能看起来有些奇怪，但它比上一个示例中的循环选项更容易且更不容易出错。

### 保存你的工作

如果你已经按照前面的步骤进行，你应该在 Pico 上有五个 MicroPython 文件（`hello_pico.py`、`file_io.py`、`example1.py`、`example2.py` 和 `example3.py`）。除非你首先在 PC 上创建了这些文件，否则你只有 Pico 上的副本。你可以使用 Thonny 通过右键单击 Pico 中的文件并选择 *下载到 <当前目录>* 来将这些文件下载到你的 PC 上，如图 2-15 所示。重复此操作，直到所有文件都已下载到你的 PC 上。

![](img/514495_1_En_2_Fig15_HTML.png)

图 2-15

从 Pico 下载文件到你的 PC（Thonny）

## 总结

MicroPython 是微控制器世界的一个非常激动人心的补充。对于第一次尝试的人来说，他们不需要学习新的操作系统或像 C 或 C++ 这样的复杂编程语言来编程微控制器。MicroPython 允许那些有或没有编程经验的人尝试电子设备，并构建有趣的项目。因此，MicroPython 为更多的业余爱好者和爱好者提供了机会，他们只想让他们的项目工作，而不需要陡峭的学习曲线。

在本章中，我们发现了 MicroPython 的主要功能。我们还发现 MicroPython 基于我们在 PC 上找到的 Python。最好的是，我们亲自看到了 MicroPython 在 Pico 上的工作方式。

在下一章中，我们将深入了解使用 Python 和 MicroPython 的编程教程。本章非常快速地浏览了这些内容，旨在帮助你达到可以编写（并理解）本书中示例的水平。

脚注 1 2 3

