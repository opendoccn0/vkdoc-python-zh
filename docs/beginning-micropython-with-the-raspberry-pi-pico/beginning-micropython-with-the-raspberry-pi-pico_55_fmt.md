# 8. 项目：土壤湿度监测器

最常见的电子项目之一是使用传感器监控事件，这些传感器将数据提供给另一台机器、云服务或本地服务器（如 Web 服务器）。实现这一目标的一种方法是将 Pico 连接到一组传感器，然后记录数据。你可以在互联网上找到许多通用数据记录器的示例，但很少有将数据记录与可视化组件结合起来的。事实上，理解数据是成功项目的关键。

在本章中，我们不会直接跳到使项目在互联网上运行。相反，我们将从基础知识开始，探索将数据记录与数据可视化相结合。我们将使用专门为 Pico 制作的第三方主机板上的不同 OLED。我们还将了解如何使用产生模拟数据的模拟传感器。实际上，我们将依靠 Pico 的模数转换（ADC）功能将电压读数转换为我们可以使用的值。最后，我们将重用第 6 章中的 RTC 模块。

然而，本章包括一些硬件挑战，这些挑战是你可能在自己的项目中遇到的组件之间不兼容性的绝佳例子。我们将详细探讨这些问题以及解决方案和缓解问题的方法。随之而来的是增加的复杂性，使得这个项目成为本书中迄今为止最复杂的项目。

正如你将看到的，本章中使用的代码比以前的项目更模块化，使用了更多的函数，但并不多于以前示例中的函数。然而，第三方主机板的使用使得项目相当不同。正如你将看到的，代码并不难学，并使用了我们在以前章节中看到的概念。最具挑战性的是硬件。

## 概述

在本章中，我们将实现一个植物土壤湿度监测解决方案（简称植物监测器）。这将涉及使用一个或多个土壤湿度传感器连接到我们的 Pico。我们将设置一个定时闹钟（一个中断）来定期读取传感器的数据，并将其存储在逗号分隔值（CSV）文件中，以及显示读取的最后一个值和随时间平均的值。

该项目还支持一个基本的用户界面，包括四个按钮，其功能包括关闭显示、打开显示和清除数据日志（额外的按钮用于确认删除）。我们还将使用一个 LED 来指示正在读取传感器。

我们将把读取传感器的代码与显示分离。这意味着我们可以重用或修改其中任何一个，而不会在深入研究代码时让自己困惑。例如，只要可视化组件从文件中读取传感器数据，传感器读取代码就不关心它如何使用。这两个部分之间唯一的接口或连接是文件的格式，由于我们使用的是 CSV 文件，因此在我们的代码中读取和使用它非常容易。

为了使事情更有趣，并使编码更容易，我们将把所有传感器代码放在一个单独的代码模块中。回想一下，这是一种用于帮助减少任何单个模块中代码量的技术，从而使其更容易编写和维护。

现在让我们看看这个项目需要哪些组件，然后我们将看看如何将所有这些组件连接在一起。

> **注意**
> 由于我们已经进入了第三个项目，并看到了这个项目中使用的许多技术，因此为了讨论硬件细节，一些主题，如布线和硬件设置，将简要介绍。

## 必需组件

本项目所需的组件包括一块新的主机板，您可以将 Pico 插入其中，该主板支持两个 GPIO 引脚的扩展（副本），允许您使用最多两个为 Pico 设计的模块。

其中之一是名为 Pico Display 的模块，它有一个不错的 RGB OLED 屏幕，大约是 Pico 大小的 75%。该模块上还配备了四个按钮和一个 RGB LED，这使得该模块在创建简单用户界面（如本项目中的界面）时非常方便。

然而，正如之前提到的，在没有我们的 RTC 和土壤湿度传感器的情况下使用 Pico Display 会遇到一些问题。在我们查看这些细节之前，表 8-1 列出了您除了 Pico 和 USB 线之外还需要购买的组件。如果您想购买组件，提供了供应商链接。

**表 8-1 必需组件**

| 组件 | 数量 | 描述 | 成本 | 链接 |
| --- | --- | --- | --- | --- |
| 土壤湿度 | 1+ | 传感器 | $6.95 | [www.sparkfun.com/products/13637](http://www.sparkfun.com/products/13637) |
| RTC 扩展板 | 1 | 带电池备份的 RTC 模块 | $15.95 | [www.sparkfun.com/products/12708](http://www.sparkfun.com/products/12708) |
| | | | $7.50 | [www.adafruit.com/product/3296](http://www.adafruit.com/product/3296) |
| 硬币电池 | 1 | CR1225（SparkFun RTC） | $1.95 | [www.sparkfun.com/products/337](http://www.sparkfun.com/products/337) |
| | | CR1220（Adafruit RTC） | $0.95 | [www.adafruit.com/product/380](http://www.adafruit.com/product/380) |
| 主机板 | 1 | Omnibus | $7.75 | [`thepihut.com/collections/pico/products/pico-omnibus-dual-expander`](https://thepihut.com/collections/pico/products/pico-omnibus-dual-expander) |
| OLED | 1 | Pico Display | $14.00 | [`thepihut.com/collections/pico/products/pico-display-pack`](https://thepihut.com/collections/pico/products/pico-display-pack) |
| 跳线 | 3 | M/M 跳线，7”（30 套） | $2.25 | [`www.sparkfun.com/products/11026`](https://www.sparkfun.com/products/11026) |
| | | M/M 跳线，6”（20 套） | $1.95 | [`www.adafruit.com/product/1956`](https://www.adafruit.com/product/1956) |
| 跳线 | 4 | F/F 跳线，6”（20 套） | $1.95 | [www.sparkfun.com/products/11709](http://www.sparkfun.com/products/11709) |
| | | F/F 跳线，6”（40 套） | $3.95 | [www.adafruit.com/product/266](http://www.adafruit.com/product/266) |

您可以从 Adafruit (`adafruit.com`)、SparkFun (`sparkfun.com`) 或任何销售电子组件的电子产品店单独购买组件。所示成本为估算值，不包括任何运费。

请注意，我们使用两种不同形式的跳线。我们之前见过的带有两端公接头的常规跳线，以及我们用于从主机板连接到 RTC 的母/母跳线。然而，所需的 M/M 跳线数量将根据您计划使用的传感器数量而变化。

现在，让我们讨论我们将使用的新组件。

### Pico Omnibus

主机板（有时称为主机适配器）是 Pimoroni 的 Pico Omnibus ([`https://shop.pimoroni.com/products/pico-omnibus`](https://shop.pimoroni.com/products/pico-omnibus))。该板有两套公接头，复制了 Pico GPIO。与具有母接头的模块一起，您可以将 Pico 放在中间，并在两侧放置一个模块。或者，正如我们将在本项目中所做的那样，放置一个模块并使用其他接头连接到其他硬件。图 8-1 显示了带有 Pico 在中间和两个流行模块的 Pico Omnibus。

![img/514495_1_En_8_Fig1_HTML.jpg](img/514495_1_En_8_Fig1_HTML.jpg)

**图 8-1 Pico Omnibus（由 thepihut.com 提供）**

Pimoroni 销售各种可以连接到 Pico Omnibus 的模块。有关更多详细信息和新产品，请参阅[`https://shop.pimoroni.com/collections/pico`](https://shop.pimoroni.com/collections/pico)。您可以在`adafruit.com`、`sparkfun.com`、`thepihut.com`或直接从`pimoroni.com`购买 Pimoroni 组件。

### Pico Display

左侧显示的 Pico Display 是我们将用于本项目的 OLED。图 8-2 显示了 Pico Display。请注意，它有四个按钮以及一个红色、绿色和蓝色（RGB）LED，您可以用作指示器。很好。

![img/514495_1_En_8_Fig2_HTML.jpg](img/514495_1_En_8_Fig2_HTML.jpg)

**图 8-2 Pico Display（由 thepihut.com 提供）**

### 土壤湿度传感器

土壤湿度传感器有多种格式，但大多数都有两个插入土壤的刺，并使用微小的电脉冲测量刺之间的电阻。读取的值越高，土壤中的水分就越多。然而，为了获得可靠或现实的阈值，需要进行一些配置。虽然制造商将提供阈值建议，但可能需要进行一些实验来找到正确的值。

这些传感器也可能受到环境因素的影响，包括植物所用的花盆类型、土壤成分和其他因素。因此，通过实验已知的水分过多、干燥的土壤和适当管理的土壤，可以帮助您缩小您环境的阈值。

图 8-3 显示了 SparkFun 的一个土壤湿度传感器，它有一个终端安装而不是引脚。您可以在这些传感器的几种变体中找到。只需选择您想要使用的传感器，同时请注意，您可能需要不同的跳线将其连接到您的板。

![](img/514495_1_En_8_Fig3_HTML.jpg)

图 8-3

土壤湿度传感器（由 sparkfun.com 提供）

特别值得注意的是这些土壤湿度传感器的工作原理。如果您让传感器持续通电，它们会随着时间的推移而退化。刺上的金属可能会由于电解而退化，从而大大缩短其使用寿命。您可以使用 GPIO 引脚的技术来通过在读取值时打开引脚来为传感器供电。请注意，在传感器稳定期间会有一个小延迟，但我们可以使用简单的延迟来等待，然后读取值并关闭传感器。这样，我们可以大大延长传感器的寿命。

土壤湿度传感器使用各种连接器，从端子块到几个带引脚的连接器。务必检查您的土壤湿度传感器，以确保您使用正确的跳线。例如，您可以使用公对母跳线为端子块版本供电，或使用母对母连接器为使用标准引脚的版本供电。

### 可能的硬件冲突

现在，让我们来谈谈一个比你想的更常见的主题——硬件组件之间的冲突。大多数时候，通过更改我们使用的软件库，如使用 `SoftI2C` 或 `SoftSPI` 或甚至不同的驱动程序，就可以解决冲突，但有时仅仅是因为硬件内部的连接方式。

在这种情况下，我们有一个 Pico 显示屏与土壤湿度传感器所需的引脚以及 RTC 模块的潜在冲突。是的，这三个都有可能让你的项目变得痛苦！由于这种情况也可能发生在其他项目中，我们需要更详细地研究这个问题，以便你能够诊断并克服这种情况。

让我们首先看看 Pico 显示屏使用的接口引脚。Pimoroni 的朋友们为我们提供了一个出色的颜色编码图表，图表左边是模块顶部的视图（查看 OLED），右边是底部的视图。

查看左边，注意旁边有文本框的块。这些是 Pico 显示屏使用的引脚。为了安全起见，我们应该避免使用这些引脚用于其他硬件。这通常是一件容易的事情，但在这个例子中，我们需要为每个土壤湿度传感器准备三个引脚（尽管你可以合并地线引脚）和四个用于 RTC 的 I2C 接口。由于我们必须避免使用与 Pico 显示屏相同的引脚，我们必须仔细选择土壤湿度传感器的电源和信号引脚。

图 8-4 显示了 Pico 显示屏的引脚图。

![](img/514495_1_En_8_Fig4_HTML.png)

图 8-4

Pico 显示屏 GPIO（由 pimoroni.com 提供）

例如，如果你要使用编号为 9 和 10 的引脚作为土壤湿度传感器的电源引脚，这些引脚连接到 Pico 显示屏上的 RGB LED。所以，每次你给土壤湿度传感器供电时，你都会看到 RGB LED 点亮。如果你想在读取时打开 LED，这可能没问题，但这是一个硬件冲突的好例子。

另一件需要考虑的事情是土壤湿度传感器的信号引脚需要模拟到数字（ADC）引脚。然而，Pico 只有三个可以执行 ADC 转换的引脚，`GPIO26`、`GPIO27` 和 `GPIO28`，这使我们最多只能使用三个土壤湿度传感器。

但是，你可以使用外部 ADC 模块，如 Adafruit 和 SparkFun 的模块。这些模块提供了具有 ADC 功能的额外引脚，允许你为你的项目提供更多的 ADC 引脚。例如，Adafruit 的 12 位 ADC – 4 通道（`ADS1015`）[`www.adafruit.com/product/1083`](http://www.adafruit.com/product/1083) 使用 I2C 接口，并且有一个可用于 MicroPython 的驱动程序。图 8-5 显示了 Adafruit 的 12 位 ADC – 4 通道。

![](img/514495_1_En_8_Fig5_HTML.jpg)

图 8-5

Adafruit 12 位 ADC – 4 通道（由 adafruit.com 提供）

现在，让我们看看如何连接这些组件。

## 设置硬件

由于我们使用的是 Pico Omnibus，我们需要稍微绕一下路，并加载 Pimoroni 提供的定制映像。加载定制映像比尝试安装所有必需的库来使用 Omnibus 和 Pico 显示屏要容易得多。我们将需要与第 6 章中用于 RTC 相同的库，但定制映像包含了我们将需要的所有其他库。

使我们的硬件设置复杂化的另一件事是 Pico Omnibus 的布局。回想一下，这个主机板有两个 GPIO 头部，用于带有雄性引脚的模块，你可以使用这些头部来安装带有底部焊接雌性引脚的模块。然而，Omnibus 上 GPIO 头部的引脚布局是反转的。这意味着你不能从左上角开始计数物理引脚号；而是从右上角开始编号。图 8-6 显示了 Omnibus GPIO 的正确布局，为了清晰起见，已放大。

![](img/514495_1_En_8_Fig6_HTML.jpg)

图 8-6

Pico Omnibus GPIO 引脚布局

幸运的是，Omnibus 上的引脚都有标签，所以你可以找到它们，而无需像以前那样有地图。图 8-7 显示了 Omnibus GPIO。注意我在左边安装了 Pico 显示屏。你可以将其安装在任何一边。

![](img/514495_1_En_8_Fig7_HTML.jpg)

图 8-7

Pico Omnibus 模块 GPIO

现在我们已经了解了我们需要使用的引脚的限制以及 Omnibus 的布局变化，让我们在讨论如何连接硬件之前，首先讨论如何安装定制映像。

### 在 Pico 上加载 Pimoroni 映像

Pimoroni 准备了一个特殊的、定制的映像，其中包含了我们使用主机板和显示屏所需的所有库。回想一下第 1 章，要安装映像，我们首先下载 `.uf2` 文件，然后将文件复制到我们的 Pico 上，在引导选择模式下。

对于 Pimoroni 映像，首先访问 [`github.com/pimoroni/pimoroni-pico/releases/`](https://github.com/pimoroni/pimoroni-pico/releases/) 并点击下载最新版本的 MicroPython `.uf2` 映像。例如，撰写本文时的最新版本是版本 0.2.5，`.uf2` 文件的链接是 [`github.com/pimoroni/pimoroni-pico/releases/download/v0.2.5/pimoroni-pico-v0.2.5-micropython-v1.16.uf2`](https://github.com/pimoroni/pimoroni-pico/releases/download/v0.2.5/pimoroni-pico-v0.2.5-micropython-v1.16.uf2)。

接下来，将 Pico 从你的 PC 上拔下，同时按住 *BOOTSEL* 按钮，然后重新连接到你的 PC。释放 *BOOTSEL* 按钮，然后将 `.uf2` 文件拖放到 `RPI-RP2` 驱动器。一旦复制完成，你就可以断开并重新连接 Pico。

最后，打开 Thonny 并验证新映像是否已加载。你可能看不到任何标识 MicroPython 映像为 Pimoroni 定制映像的横幅。然而，你可以通过使用 REPL 控制台导入 Pimoroni 库来检查你是否使用了正确的映像。如果你有 Pimoroni 定制映像，此命令将成功，对于其他映像将失败。以下是一个使用 Pimoroni 定制映像的成功测试示例。注意，在执行 `import` 语句时没有出现错误：

```
MicroPython v1.16 on 2021-08-19; Raspberry Pi Pico with RP2040
Type "help()" for more information.
>>> import pimoroni
>>>
```

现在我们已经安装了我们的定制映像，让我们看看如何连接硬件。

### 连接硬件

表 8-2 展示了此项目所需的连接。这显示了使用两个土壤湿度传感器，但你可以使用一个传感器或三个传感器。然而，建议你从单个传感器开始，直到项目运行正常，然后再添加额外的传感器。

表 8-2

植物监控器的连接

| Omnibus | 引脚号 | 组件 | 引脚 |
| --- | --- | --- | --- |
| `VBUS` | 40 | RTC | 5V |
| `GND` | 38 | RTC | GND |
| `GP11` | 15 | RTC | SCL |
| `GP10` | 14 | RTC | SDA |
| `GND` | 8 | 土壤 #1 | GND |
| `GP21` | 27 | 土壤 #1 | VCC |
| `GP27` | 32 | 土壤 #1 | SIG |

| GND | 3 | 土壤 #2 | GND |

| GP22 | 29 | 土壤 #2 | VCC |

| GP28 | 34 | 土壤 #2 | SIG |

当然，你必须将土壤湿度传感器插入你植物的土壤中。如果你的植物离电源较远，你可能需要使用更长的电线来连接传感器。你应该从一个单个小植物和一个传感器（或为了测试，在一个植物中使用两个传感器）开始，你可以将其放置在靠近你的 PC（或电源）的地方。

注意

你需要能够以 3.3–5V 运行的土壤湿度传感器。一些 MicroPython 板可能限制引脚的输出为 3.3V。SparkFun 的传感器是兼容的。

为了连接电线，首先将 Pico 安装到 Omnibus 的中心，Pico Display 安装到左侧（或如果你喜欢，右侧）。完成这些后，布置 RTC 和土壤湿度传感器以及你的跳线套件。图 8-8 展示了模块如何连接的图示，正确的 Omnibus GPIO 引脚头放大以清晰显示。

![img/514495_1_En_8_Fig8_HTML.png](img/514495_1_En_8_Fig8_HTML.png)

图 8-8

植物监控器的接线

再次提醒，在打开板子之前，一定要检查你的连接。现在，让我们谈谈我们需要编写的代码。不要打开你的板子——在我们准备好测试项目之前，需要大量的讨论。

## 编写代码

现在是时候为我们的项目编写代码了。代码比我们之前看到的都要长，由于我们正在处理的所有小玩意儿，最好将项目分成几个部分。因此，我们将分阶段编写代码。我们不会在项目完成之前有一个可以工作的项目，所以大部分讨论将关于各个部分。我们将在测试项目之前将其全部组合在一起。

对于这个项目，我们将比以前更多地依赖于类。我们将创建一个主代码文件（`main.py`），我们可以将其下载到 Pico 以自动执行，这将设置传感器以供专用类模块读取，并使用不同的类模块显示数据。我们将使用第三个类来控制我们读取传感器（的）频率。因此，我们将创建以下三个类模块。我们将在稍后的部分中看到每个的详细信息：

*   `ReadTimer`：一个控制代码读取传感器的频率的类。回想一下，土壤湿度传感器需要一些时间来开机、稳定和读取。

*   `SoilMoisture`：一个读取一个或多个土壤湿度传感器的类，并返回数据。该类还将收集的数据保存到逗号分隔值文件（CSV）中。

*   `PlantDisplay`：一个将数据显示到 Pico Display 上的类。

然而，在我们检查类模块之前，我们需要校准我们的传感器。

### 校准传感器

传感器的校准非常重要。这对于土壤湿度传感器来说尤其如此，因为市面上有如此多的不同版本。这些传感器也非常容易受到土壤成分、温度甚至植物所居住的花盆类型的影响。因此，我们应该进行已知土壤湿度的实验，这样我们就可以知道在代码中应该使用哪些范围。

更具体地说，我们想要对传感器的观察结果进行分类，以便我们可以确定植物是否需要浇水。我们将使用“干燥”、“正常”和“湿润”来分类从传感器读取的值。看到这些标签对我们来说更容易——一目了然——确定植物是否需要浇水。在这种情况下，原始数据如 1756 的值可能没有太多意义，但如果我们看到“干燥”，我们就知道它需要水。

由于传感器是模拟传感器，我们将使用板上的模拟-数字转换。当我们从引脚读取数据时，我们将得到一个从零开始的范围内的值。这个值与传感器在土壤中读取的电阻有关。低值表示干燥土壤，高值表示湿润土壤。

然而，不同供应商的传感器的读取值可能会有很大差异。例如，SparkFun 的传感器倾向于读取 0–32768 的值，但其他供应商的传感器可以读取高达 65535 的值。幸运的是，它们似乎都一致，即值越低，土壤越干燥。

因此，我们必须确定三个分类的阈值。再次强调，有几个因素可以影响从传感器读取的值。因此，你应该选择几个花盆的土壤，包括一个你认为干燥的，另一个是正确浇水的，第三个是过度浇水的。最好的做法是选择一个干燥的，然后进行测量，然后浇水直到土壤湿度正确，然后测量，然后再次浇水直到有太多水。

为了确定阈值，我们必须首先编写一小段代码来设置我们的板子以读取传感器的值。这包括选择一个支持 ADC 的 GPIO 引脚。我们还需要选择一个用于供电的引脚。这也是一个模拟输出引脚。我们将使用 `GP27` 作为传感器信号引脚来读取数据，使用 `GP21` 作为电源引脚。传感器的地可以连接到 Pico 上的任何地引脚。

最后，我们将编写一个循环，每五秒读取几个值，然后取平均值。五秒是一个任意值，它是从传感器的数据表中读取的。检查你的传感器以查看读取稳定需要多少时间（可能在“读取频率”标题下）。

列表 8-1 显示了设置模拟-数字通道、用于供电传感器的引脚以及读取十个值并取平均值的循环所需的代码。

```python
# 导入库
from machine import ADC, Pin
from utime import sleep
print("开始 MicroPython - 土壤湿度阈值测试。")
# 设置用于供电传感器的 GPIO 引脚。我们使用引脚 19
power = Pin(21, Pin.OUT)
# 设置用于信号引脚的 ADC
adc = ADC(Pin(27))
# 关闭传感器
power.low()
# 循环 10 次并取平均值
print("读取 10 个值。")
total = 0
for i in range (0,10):
# 打开电源
power.high()
# 等待传感器开机并稳定
sleep(5)
# 读取值
value = adc.read_u16()
print("读取的值 ({0:02}): {1}".format(i+1, value))
total += value
# 关闭传感器
power.low()
# 现在取平均值
print("读取的平均值是：{0}".format(total/10))
```

如果你将此代码输入名为 `threshold.py` 的文件中，你可以将其下载到 Pico 并执行它。列表 8-2 显示了在正确浇水的植物上运行此校准代码的输出。

```
开始 MicroPython - 土壤湿度阈值测试。
读取 10 个值。
读取值（01）：752
读取值（02）：720
读取值（02）：752
读取值（04）：784
读取值（05）：832
读取值（06）：736
读取值（07）：800
读取值（08）：784
读取值（09）：784
读取值（10）：752
读取的平均值是：769.6
```

列表 8-2

运行校准代码

在这里，我们看到平均值为 770（总是四舍五入数字 - 你需要整数）。进一步在干燥土壤上运行代码的测试产生了 425 的值，对于湿润的植物，产生了 3100 的值。因此，本例的阈值分别为干燥 500 和湿润 2500。然而，你的结果可能会有很大差异，所以请确保使用你的传感器、板子和选择的植物运行此代码。

提示

为了使校准阈值更容易，请使用来自同一供应商的传感器。否则，你可能需要为每个支持的传感器使用不同的阈值集。

注意读取的值。正如你所见，值可能在一瞬间到另一瞬间之间变化。这对于这些传感器来说是正常的。它们以产生一些跳跃的值而闻名。因此，你应该考虑对传感器进行多次采样，以在短时间内获取平均值，而不是单个值。即使取平均值也可能因为一个或多个样本偏差较大而略有偏差。然而，即使采样十个值并取平均值也能帮助减少得到异常读数的机会。我们将在我们的项目代码中这样做。

现在我们已经为我们的传感器获得了阈值值，我们可以开始编写类的代码模块。

### 类模块

项目的第一部分将是创建代码模块来包含包含从传感器读取数据、将数据保存到文件和显示信息的所有功能的新类。在本节中，我们将看到如何编写类模块的代码，从计时器开始。

#### ReadTimer

我们将使用一个名为 `ReadTimer` 的新类来创建一个硬件计时器，我们可以用它来从传感器读取值。由于我们将使用循环来读取传感器，每次读取等待 5 秒钟，因此我们需要至少 50-55 秒来读取十个值。因此，我们不能将更新频率设置得低于大约一分钟。虽然你可能希望将此值设置得较低以进行测试，但你绝对不希望每分钟检查一次植物的土壤湿度。也就是说，你通常多久检查一次植物？几天一次或一天一次？为什么比正常检查得更早？

采样频率

当设计传感器网络时，经常忽视从传感器采样数据（也称为采样率）的频率。倾向是存储尽可能多的值，认为更多的数据更好。但在一般情况下并不适用。考虑植物监控项目。如果你通常每天检查一次植物，那么每五分钟采样一次传感器如何能对你有所帮助？它不会！

采样率必须仔细计算，以提供所需的数据来得出结论，同时不会产生过多的数据。虽然更多的数据总是比太少的数据好，但过于频繁地在不切实际的频率下保存数据可能会产生如此多的数据，以至于可能超过设备的存储容量。

在设计采样传感器的项目时，你应该仔细考虑采样率。选择一个基于现实预期的采样率。一般来说，如果你正在采样可以非常缓慢变化的数据，采样率应该较长。对于可以更快变化的数据，应该有更高的（样本之间时间更短）采样率。

对于本项目，我们将频率设置为两分钟（120,000 微秒）。

这个类的设计有点新颖，一开始可能看起来有点不寻常。我们不会使用计时器作为回调函数并将其分配给硬件计时器，而是将硬件计时器用于在计时器触发时将名为`data_read_event`的变量设置为`True`。然后我们可以创建一个函数来获取该变量的值以及重置它（将其设置为`False`）。这样，我们可以使用硬件计时器定期将`data_read_event`设置为`True`，一旦我们读取了数据，就将其设置为`False`。这样，我们的土壤湿度类代码就可以独立于计时器运行。

总的来说，我们除了构造函数之外还需要三个函数，如下所示：

*   `read_data_event()`: 如前所述的回调函数，用于设置读取数据事件变量。
*   `time_to_read()`: 调用者可以使用该函数来获取读取数据事件变量。
*   `reset()`: 调用者可以使用该函数来重置读取数据事件变量。

我们将在土壤湿度类中使用此类，其中我们只在数据读取事件触发时（变量为`True`）读取数据。我们将代码模块命名为`read_timer.py`，并将其放置在我们的 Pico 的`project3`文件夹（或类似）中。列表 8-3 显示了`ReadTimer`类的完成代码。花点时间阅读代码，看看它是如何工作的。

```python
# 导入库
from machine import Timer
# 常量
DATA_READ_INTERVAL = 120000          # 根据需要增加此间隔
# 控制使用计时器读取数据的类
class ReadEvent:
    def __init__(self):
        # 创建并启动计时器中断以读取数据
        self.data_read_event = True
        self.read_timer = Timer()
        self.read_timer.init(period=DATA_READ_INTERVAL,
                              mode=Timer.PERIODIC, callback=self.read_data_event)
    # 读取数据的回调函数
    def read_data_event(self, timer_obj):
        self.data_read_event = True
    # 获取读取数据事件变量
    def time_to_read(self):
        return self.data_read_event
    # 重置读取事件布尔值（计时器不会重置）
    def reset(self):
        self.data_read_event = False
```

#### SoilMoisture

这个类是我们将读取土壤湿度传感器并将数据记录在 CSV 文件中的地方。我们将编写这个类，使得将数据写入 CSV 文件的大部分工作将由类内部使用的函数完成，但我们将公开一个用于清除 CSV 文件的功能。回想一下，用户界面有一个按钮可以清除日志文件。代码设计为即使文件不存在也会创建文件。

##### 构造函数

该类设计用于通过在类实例化时传递的字典列表读取任意数量的传感器。因此，我们将编写构造函数以接受列表并设置传感器。为此，我们将使用一个新的字典列表，其中包含用于控制电源（开启或关闭）的`Pin`类实例化和用于读取数据的`ADC`类实例化。

传递给构造函数的列表所需的字典定义如下。请注意，我们指定了读取数据的引脚、电源引脚，以及昵称（用于显示）和位置或描述（用于日志文件）：

```python
sensor = {
'pin': sensor_pin,
'power': power_pin,
'location': location or description,
'nick': sensor 的昵称
}
```

我们将用于将数据传递给`SoilMoisture`类的代码如下。在此，我们定义了两个传感器：

```python
sensor_list = [
{
'pin': 27,
'power': 21,
'location': '顶层绿色陶瓷盆',
'nick': '常春藤',
},
{
'pin': 28,
'power': 22,
'location': '底层蕨类植物',
'nick': '蕨类植物',
}
]
```

构造函数的代码很容易理解，但需要检查的部分是从传递给构造函数的字典创建新列表的代码。我们将使用一个 GPIO 引脚来开启传感器的电源，另一个引脚从`ADC`类读取它。因此，我们在构建新的字典列表时创建`Pin`和`ADC`类的实例。以下代码片段是字典如何帮助保持多个类实例组织的一个很好的例子：

```python
self.sensors = []
for sensor in sensor_list:
# 为每个土壤湿度传感器设置字典
soil_moisture = {
'sensor': ADC(Pin(sensor['pin'])),
'power': Pin(sensor['power'], Pin.OUT),
'location': sensor['location'],
'nick': sensor['nick']
}
self.sensors.append(soil_moisture)
```

我们还需要传递`RTC`类和日志文件的文件名。因此，调用构造函数需要传递三个值，如下所示：

```python
plants = SoilMoisture(rtc, DATA_FILENAME, sensor_list)
```

##### 公共函数

除了构造函数之外，我们还需要以下函数，这些函数将从我们的主代码中调用。回想一下，我们称这些函数为“公共”函数，因为它们可以在类外部（由调用者）使用：

*   `clear_log()`: 清除日志文件（删除文件中的所有数据）
*   `get_values()`: 返回读取的值
*   `read_sensors()`: 如果读取计时器已触发（`data_read_event`为`True`），则从传感器读取数据

这些函数的代码足够简单，但对于`read_sensors()`函数需要一些解释。在这个函数中，我们使用一个私有函数通过将电源和信号引脚变量传递给名为`_get_value()`的私有函数来从传感器读取值，如下所示：

```python
# 读取传感器 10 次并取平均值
def _get_value(self, adc, power):
total = 0
# 打开电源
power.high()
for i in range (0,10):
# 等待传感器开启并稳定
sleep(5)
# 读取值
value = adc.read_u16()
total += value
# 关闭传感器
power.low()
return int(total/10)
```

请注意，我们使用了与`threshold.py`示例中相同的代码来打开电源引脚，等待五秒钟，然后使用`ADC`类读取值。我们这样做十次，然后取平均值。

##### 私有函数

还有一些只在类内部使用的其他函数。回想一下，我们使用名称的第一个下划线作为名称的第一个字符来命名它们，表示它们是私有的。以下列出了函数及其用途。我们将代码的检查留给读者作为练习：

*   `_format_time()`: 格式化时间（纪元）以获得更好的视图
*   `_get_value()`: 读取传感器 10 次并取平均值
*   `_convert_value()`: 将原始传感器值转换为枚举

如果您对数据文件感到好奇，您不必担心。以下显示了您可以在测试中使用的模拟数据：

```
9/6/2021 6:22    常春藤    760    ok    顶层绿色陶瓷盆
9/6/2021 6:22    蕨类植物   772    ok    底层蕨类植物
9/6/2021 6:23    常春藤    742    ok    顶层绿色陶瓷盆
9/6/2021 6:23    蕨类植物   756    ok    底层蕨类植物
9/6/2021 6:25    常春藤    761    ok    顶层绿色陶瓷盆
9/6/2021 6:25    蕨类植物   763    ok    底层蕨类植物
9/6/2021 6:26    常春藤    768    ok    顶层绿色陶瓷盆
9/6/2021 6:26    蕨类植物   760    ok    底层蕨类植物
9/6/2021 6:27    常春藤    763    ok    顶层绿色陶瓷盆
9/6/2021 6:27    蕨类植物   756    ok    底层蕨类植物
9/6/2021 6:28    常春藤    760    ok    顶层绿色陶瓷盆
9/6/2021 6:28    蕨类植物   753    ok    底层蕨类植物
9/6/2021 6:29    常春藤    753    ok    顶层绿色陶瓷盆
```

如果您想从一些示例数据开始，可以这样做，但请确保它是逗号分隔的，没有空格，并且每行一行数据。

我们将命名代码模块为`soil_moisture.py`，并将其放置在我们的 Pico 的`project3`文件夹（或类似）中。列表 8-4 显示了`SoilMoisture`类的完整代码。花点时间阅读代码，看看它是如何工作的。注意定义湿土和干土测量的阈值的常量。回想一下，我们通过实验前一个阈值示例代码获得了这些值：

```python
# 导入库
from machine import ADC, Pin
from utime import sleep
import os
# 传感器阈值
LOWER_THRESHOLD = 500
UPPER_THRESHOLD = 2500
UPDATE_FREQ = 120   # 秒
class SoilMoisture:
    # 类的初始化（构造函数）
    def __init__(self, rtc, csv_filename, sensor_list):
        self.rtc = rtc
        # 尝试访问文件系统并创建新路径
        self.sensor_file = csv_filename
        # 遍历指定的传感器并为每个传感器设置一个新的字典
        # 包括定义的电源和 ADC 引脚。
        self.sensors = []
        for sensor in sensor_list:
            # 为每个土壤湿度传感器设置字典
            soil_moisture = {
                'sensor': ADC(Pin(sensor['pin'])),
                'power': Pin(sensor['power'], Pin.OUT),
                'location': sensor['location'],
                'nick': sensor['nick']
            }
            self.sensors.append(soil_moisture)
        self.values_read = None
        print("土壤湿度传感器已准备...")
    # 清除日志
    def clear_log(self):
        log_file = open(self.sensor_file, 'w')
        log_file.close()
    # 获取读取的值
    def get_values(self):
        return self.values_read
    # 格式化时间（纪元）以获得更好的视图
    def _format_time(self):
        # 获取 datetime
        dt = self.rtc.datetime()
        return "{0:02}/{1:02}/{2:04} " \
               "{3:02}:{4:02}:{5:02}".format(dt[1], dt[2], dt[0], dt[4], dt[5], dt[6])
    # 读取传感器 10 次并平均读取的值
    def _get_value(self, adc, power):
        total = 0
        # 打开电源
        power.high()
        for i in range (0,10):
            # 等待传感器打开并稳定
            sleep(5)
            # 读取值
            value = adc.read_u16()
            total += value
        # 关闭传感器
        power.low()
        return int(total/10)
    # 监控传感器，读取值并保存
    def read_sensors(self):
        log_file = open(self.sensor_file, 'a')
        self.values_read = []
        for sensor in self.sensors:
            # 从传感器读取数据并将值转换为枚举
            value = self._get_value(sensor['sensor'], sensor['power'])
            print("读取的值：{0}".format(value))
            # datetime,num,value,enum,location
            message = ("{0},{1},{2},{3},{4}"
                       "".format(self._format_time(),
                                 sensor['nick'], value,
                                 self._convert_value(value),
                                 sensor['location']))
            log_file.write("{0}\n".format(message))
            value_read = {
                'timestamp': self._format_time(),
                'raw_value': value,
                'value': self._convert_value(value),
                'location': sensor['location'],
                'nick': sensor['nick']
            }
            self.values_read.append(value_read)
        log_file.close()
    # 将原始传感器值转换为枚举
    def _convert_value(self, value):
        # 如果值小于下限阈值，土壤干燥；否则如果值大于上限阈值，土壤湿润；否则一切正常。
        if (value < LOWER_THRESHOLD):
            return "dry"
        elif (value > UPPER_THRESHOLD):
            return "wet"
        return "ok"
```

列表 8-4 土壤湿度类

### PlantDisplay

我们将创建的最后一个类是一个用于将数据显示到 Pico 显示屏的类。我们将此代码放在一个单独的类中，以保持代码的显示部分与数据部分分离。此代码中没有惊喜，除了如何初始化和与 Pico 显示屏通信。

回想一下，用户界面允许用户关闭和打开屏幕，因此此类将需要处理这些操作。还有情况下我们想要向用户显示一条消息，因此此类将提供此功能。

该类具有以下功能。这些函数的代码易于理解，如何发现代码的工作原理留给读者作为练习：

*   `clear_screen()`: 清除屏幕
*   `_write_text()`: 将数据写入屏幕
*   `screen_on()`: 打开屏幕
*   `screen_off()`: 关闭屏幕
*   `show_data()`: 在 OLED 上显示数据
*   `show_message()`: 清除屏幕并写入消息
*   `is_screen_on()`: 如果显示已打开，则返回`True`
*   `button_pressed()`: 返回按下的按钮或如果没有按钮按下则返回`None`

我们将命名代码模块为`plant_display.py`，并将其放置在我们的 Pico 的`project3`文件夹（或类似）中。列表 8-5 显示了`PlantDisplay`类的完成代码。花点时间阅读代码，看看它是如何工作的。

# 导入库
from utime import sleep
import picodisplay as display
# 常量
DEFAULT_FONT_SCALE = 2
WRAP_SIZE = 240
BUTTON_A = 10
BUTTON_B = 20
BUTTON_X = 30
BUTTON_Y = 40
class PlantDisplay:
"""
此类显示一个或多个土壤湿度传感器的数据。
"""
# 类的初始化（构造函数）
def __init__(self):
# 使用字节数组显示缓冲区设置 Pico Display
buf = bytearray(display.get_width() * display.get_height() * 2)
display.init(buf)
display.set_backlight(0.5)
self.clear_screen()
self.display_on = True
self.led_on = False
# 清除屏幕的函数
def clear_screen(self):
display.set_pen(0, 0, 0)
display.clear()
display.update()
display.set_pen(255, 255, 255)
# 将数据写入屏幕的函数
def _write_text(self, message, x, y, scale=DEFAULT_FONT_SCALE):
self.clear_screen()
display.text(message, x, y, WRAP_SIZE, scale)
display.update()
# 打开屏幕
def screen_on(self):
# 打开显示并读取数据
display.set_backlight(0.5)
self._write_text("Display ON", 10, 10, 3)
sleep(2)
self.display_on = True
# 关闭屏幕
def screen_off(self):
# 关闭显示
self._write_text("Display OFF", 10, 10, 3)
sleep(2)
self.clear_screen()
display.set_backlight(0)
self.display_on = False
# 在 LED 上显示数据
def show_data(self, soil_data):
y = 40
self.clear_screen()
display.text("植物监控", 10, 10, WRAP_SIZE, 3)
for data in soil_data:
display.text(data['nick'], 10, y, WRAP_SIZE, 3)
display.text(str(data["value"]), 105, y, WRAP_SIZE, 3)
display.text(str(data["raw_value"]), 160, y, WRAP_SIZE, 3)
y = y + 20
display.update()
# 清除屏幕并写入消息。
def show_message(self, message):
self._write_text(message, 10, 10, 3)
# 如果显示已打开，则返回 True
def is_screen_on(self):
return self.display_on
# 如果有按钮按下，则返回按下的按钮或如果没有按钮按下则返回 None
def button_pressed(self):
if display.is_pressed(display.BUTTON_A):
return BUTTON_A
if display.is_pressed(display.BUTTON_B):
return BUTTON_B
if display.is_pressed(display.BUTTON_X):
return BUTTON_X
if display.is_pressed(display.BUTTON_Y):
return BUTTON_Y
return None
Listing 8-5
植物显示类

现在，让我们看看这个项目的主体代码。

## 主要代码

本项目的主要代码存储在一个名为 `main.py` 的文件中。这是我们在之前看到的模式的延续，我们创建了一个名为 `main()` 的函数并从文件底部的条件语句中调用它。所以，这里没有什么新的，但最好慢一点地浏览这段代码，因为它定义了项目的工作方式。

本项目的新特点是使用了我们在第 6 章中看到的 `RTC` 类以及我们创建的三个类。因此，`import` 部分稍微长一些。实际上，我们需要从我们的类以及 `machine` 库中的 `I2C` 和 `Pin` 类中导入许多东西。以下显示了主代码的导入部分：

```python
from machine import Pin, SoftI2C
from utime import sleep
from project3.plant_display import PlantDisplay, BUTTON_A, BUTTON_B, BUTTON_X, BUTTON_Y
from project3.urtc import DS1307
from project3.soil_moisture import SoilMoisture
from project3.read_timer import ReadEvent
import sys
```

我们还创建了一个常量来存储我们传递给 `SoilMoisture` 类的日志文件名：

```python
DATA_FILENAME = 'plant_data.csv'
```

类变量的实例化稍微长一些，但并不困难。以下显示了如何创建每个类变量：

```python
# 设置显示屏
display = PlantDisplay()
display.clear_screen()
# 设置 RTC 的 I2C
sda = Pin(10)
scl = Pin(11)
# 用于 RTC 的软件 I2C（位打孔）
i2c = SoftI2C(sda=sda, scl=scl, freq=100000)
# 初始化 RTC 的类实例变量
rtc = DS1307(i2c)
```

接下来，我们创建了一个字典列表，用于定义我们想要使用的传感器，其中指定了电源和信号线的引脚号以及描述（位置）和昵称。然后我们将这些传递给土壤湿度类以完成实例化：

```python
# 设置传感器
sensor_list = [
{
'pin': 27,
'power': 21,
'location': 'Green ceramic pot on top shelf',
'nick': 'Ivy',
},
{
'pin': 28,
'power': 22,
'location': 'Fern on bottom shelf',
'nick': 'Fern',
}
]
# 从 SoilMoisture 类设置土壤湿度对象实例
plants = SoilMoisture(rtc, DATA_FILENAME, sensor_list)
```

之后，我们进入一个循环，该循环简单地调用 `data_read_event.time_to_read()` 函数，如果它返回 `True`，则读取传感器并显示数据。我们还调用 `display.button_pressed()` 函数，如果它返回一个非 `null` 的值，则对检测到的特定按钮按下执行操作。列表 8-6 显示了 `main.py` 代码文件的完整代码。花点时间扫描代码，看看按钮功能是如何实现的。

# 导入库
```python
from machine import Pin, SoftI2C
from utime import sleep
from project3.plant_display import PlantDisplay, BUTTON_A, BUTTON_B, BUTTON_X, BUTTON_Y
from project3.urtc import DS1307
from project3.soil_moisture import SoilMoisture
from project3.read_timer import ReadEvent
import sys
```

# 常量
```python
DATA_FILENAME = 'plant_data.csv'
```

# 主函数
```python
def main():
    # 全局变量
    data_read_event = False
    print("Hello! Welcome to the plant monitor program.")
    # 设置 Pico 显示屏
    display = PlantDisplay()
    display.clear_screen()
    # 设置 RTC 的 I2C
    # 注意：RGB LED 在 6、7 和 8 号引脚上。如果您使用这些引脚，LED 在读取传感器时会闪烁
    sda = Pin(10)
    scl = Pin(11)
    # 用于 RTC 的软件 I2C（位打孔）
    i2c = SoftI2C(sda=sda, scl=scl, freq=100000)
    # 初始化 RTC 的类实例变量
    rtc = DS1307(i2c)
    #start_datetime = (2021, 08, 12, 5, 14, 54, 22)
    #rtc.datetime(start_datetime)
    # 设置传感器
    sensor_list = [
        {
            'pin': 27,
            'power': 21,
            'location': 'Green ceramic pot on top shelf',
            'nick': 'Ivy',
        },
        {
            'pin': 28,
            'power': 22,
            'location': 'Fern on bottom shelf',
            'nick': 'Fern',
        }
    ]
    # 从 `SoilMoisture` 类设置土壤湿度对象实例
    plants = SoilMoisture(rtc, DATA_FILENAME, sensor_list)
    display.show_message("Reading data...")
    data_read_event = ReadEvent()
    while True:
        # 检查是否是读取数据的时间
        if data_read_event.time_to_read():
            data_read_event.reset()
            if display.is_screen_on():
                print("Reading data...")
                plants.read_sensors()
                values = plants.get_values()
                display.show_data(values)
                sleep(1)
        # 检查是否按下了按钮
        button_pressed = display.button_pressed()
        if not button_pressed:
            continue
        print("Button pressed", button_pressed)
        # 仅当屏幕开启时，才能关闭日志。
        if button_pressed == BUTTON_A and display.is_screen_on():
            # 清除日志。
            display.show_message("Press B to clear the log.")
            # 等待 5 秒然后忽略调用
            for i in range(10):
                if display.button_pressed() == BUTTON_B:
                    display.show_message("Log cleared.")
                    print('Requesting clear log.')
                    plants.clear_log()
                    sleep(2)
                    display.show_message("Reading data...")
                    data_read_event.reset()
                    break
            else:
                sleep(0.5)
        # 允许用户在屏幕关闭时打开屏幕
        elif button_pressed == BUTTON_X and not display.is_screen_on():
            display.screen_on()
            display.show_message("Reading data...")
            data_read_event.reset()
        # 允许用户在屏幕开启时关闭屏幕
        elif button_pressed == BUTTON_Y and display.is_screen_on():
            display.screen_off()
            sleep(1)

if __name__ == '__main__':
    try:
        main()
    except (KeyboardInterrupt, SystemExit) as err:
        print("\nbye!")
        sys.exit(0)
```

**Listing 8-6**
植物监控完整代码（`main.py`）

现在，让我们运行这个项目！

## 执行

现在是好玩的部分！我们已经设置了代码来读取植物的土壤湿度并显示数据。但首先，我们必须将所有文件复制到 Pico 上。请在 Pico 上创建一个名为 `project3` 的文件夹，然后将 `soil_moisture.py`、`plant_display.py`、`read_event.py` 和 `urtc.py`（来自第 6 章）复制到 Pico 上的 `project3` 文件夹中。最后，将 `main.py` 文件复制到 Pico 的根目录。

接下来，我们需要将我们的土壤湿度传感器插入到我们的植物中。如果您需要将植物移到工作区，请在测试项目时进行操作。您可能会发现，如果您计划将 Pico 安装在植物的正常位置附近，则需要更长的跳线。Adafruit 和 SparkFun 都出售更长的跳线（或者您也可以自己制作）。

一旦复制了这些文件并将土壤湿度传感器插入到植物中，您就可以通过 Thonny 运行 `main.py` 代码来测试主代码。您应该在两分钟后看到屏幕上出现数据，类似于图 8-9。

![图 8-9 植物监控项目](img/514495_1_En_8_Fig9_HTML.jpg)

代码中插入了一些调试语句，您可以在从 Thonny 运行 `main.py` 时在 REPL 控制台中查看这些语句。以下显示了您将看到的输出示例：

```
Hello! Welcome to the plant monitor program.
Soil moisture sensors are ready...
Reading data...
Value read: 760
Value read: 764
Reading data...
Value read: 752
Value read: 764
...
```

如果您没有看到输出或 Pico 显示屏没有显示任何数据，请务必检查所有接线并确保您已将所有文件复制到 Pico 上的正确位置。

一旦一切正常工作，您就可以断开 Pico 并将其连接到 5V 电源，以便在启动时运行项目。酷！

### 进一步探索

这个项目，就像上一个项目一样，展示了在其他项目中重用技术的前景。如果你喜欢在显示屏上看到你的传感器数据，或者想要检查收集到的土壤湿度数据，你应该考虑花些时间去探索一些装饰。以下是一些你可能想要考虑的。有些很简单，有些可能是一个挑战或需要更多研究：

*   添加更多传感器，将你的项目扩展到更多植物。
*   在你的板上添加 LED，当植物需要浇水时照亮。
*   将文本的颜色改为 OK 为绿色，干燥为红色，湿润为蓝色。
*   每次读取传感器时都制作 RGB 灯光。为每个传感器使用不同的颜色。
*   改变传感器读取的频率。
*   使 `B` 按钮强制进行新的传感器读取。
*   将传感器配置保存到文件中，并从主应用程序中读取，而不是硬编码数据。
*   将日志写入/读取移动到新的类中，并从 `main.py` 模块中控制它。

当然，如果你想继续进行下一个项目，欢迎你这样做，但请花些时间去探索这些潜在的装饰——这将是一个好的实践。

## 摘要

电子或物联网项目中较为常见的一种形式是那些生成数据的项目（有时称为数据收集器）。数据收集器的实现可以有很大差异，但它们通常会将数据存储在某个位置，并提供一种查看数据的方式。最简单的形式是那些在本地记录数据的项目（有时称为数据记录器），与将这些数据传输到远程服务器，数据存储在数据库或云服务中的项目相比。

在本章中，我们看到了一个 MicroPython 项目，该项目记录了从一系列土壤湿度传感器读取的数据。我们创建了一个植物监控系统，将数据保存到本地 SD 卡中。该项目还在 Pico Display 上显示了数据，这样我们就可以随时查看数据。该项目可以用作众多数据收集项目的模板。你可以简单地遵循本章中建立的模式，并构建你自己的数据记录项目。

在下一章中，我们将探讨一种使用名为 Grove 的组件系统来简化电子项目创建的技术。