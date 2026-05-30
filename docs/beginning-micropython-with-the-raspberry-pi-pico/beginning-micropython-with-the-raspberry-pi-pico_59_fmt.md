# 12. 项目：监控你的环境

电子项目中最常见的例子之一是监控环境的工程项目。鉴于当前正在进行的健康危机，这个项目可能对我们了解室内环境条件有所帮助。你可以购买一些产品来监控室内空气质量，对于那些有严重过敏和类似健康状况（一些可能是致命的）的人来说，室内空气监测器可能是治疗他们状况的必需品。

在本章中，我们将了解如何创建一个简单的室内环境监测器，它可以检测空气质量（有害气体的存在）、粉尘浓度、气压和温度，并将数据显示在小型 OLED 上。我们将看到更多模拟和数字模块，以及多个 I2C Grove 模块的使用。

让我们开始吧。

## 项目概述

本章的项目旨在演示如何在同一个 Grove 主适配器上使用模拟、数字和多个 I2C 设备来构建室内环境监测器。它使用几个传感器来采样空气中的气体和粉尘，以及采样温度和气压。正如你将看到的，这不仅是因为使用的模块数量众多，而且代码的复杂性也是本书中项目中最具挑战性的。

> **注意**
> 本章的项目不应用于治疗危及生命的健康疾病。它旨在展示可能实现的内容，不应依赖于做出关键健康选择。

我们将使用一个简单的循环每分钟采样传感器。对于大多数用途来说，这实际上太频繁了，因为室内空气质量可能不会迅速改变。如果你选择安装此项目进行长期使用，你可能想尝试更长的采样时间，特别是如果你计划记录数据。

如果你还没有阅读并完成其他项目，你可能想先完成前面的章节，并在掌握了一些其他项目后再来处理这个。

对于那些有 3D 打印机的人来说，我们还将看到你可以打印并安装模块的简单安装板，以保护它们并使其更容易运行项目。

让我们看看我们需要什么硬件。

## 需要的组件

本项目所需的硬件列于表 12-1。为了便于订购，每个组件都提供了网址，包括备用供应商的重复条目。我们将使用 Grove OLED 0.96 和蜂鸣器，以及 Grove 高精度温度、气压、空气质量和尘埃传感器。虽然本项目不包括任何 Qwiic 组件，但其中三个传感器使用 I2C。

**表 12-1 环境监控项目所需的硬件**

| 组件 | 数量 | 描述 | 成本 | 链接 |
| --- | --- | --- | --- | --- |
| Grove OLED 0.96 v1.3 | 1 | 显示屏 | $16.40 | [www.seeedstudio.com/Grove-OLED-Display-0-96.html](http://www.seeedstudio.com/Grove-OLED-Display-0-96.html) |
| Grove Buzzer | 1 | 蜂鸣器 | $2.10 | [www.seeedstudio.com/Grove-Buzzer.html](http://www.seeedstudio.com/Grove-Buzzer.html) |
| Grove I2C 高精度温度传感器 | 1 | MCP9808 | $5.20 | [www.seeedstudio.com/Grove-I2C-High-Accuracy-Temperature-Sensor-MCP9808.html](http://www.seeedstudio.com/Grove-I2C-High-Accuracy-Temperature-Sensor-MCP9808.html) |
| Grove 温度和气压传感器 | 1 | BMP280 | $9.80 | [www.seeedstudio.com/Grove-Barometer-Sensor-BMP280.html](http://www.seeedstudio.com/Grove-Barometer-Sensor-BMP280.html) |
| Grove 空气质量传感器 | 1 | 空气质量 | $10.90 | [www.seeedstudio.com/Grove-Air-Quality-Sensor-v1-3-Arduino-Compatible.html](http://www.seeedstudio.com/Grove-Air-Quality-Sensor-v1-3-Arduino-Compatible.html) |
| Grove 尘埃传感器 | 1 | 尘埃 | $12.70 | [www.seeedstudio.com/Grove-Dust-Sensor-PPD42NS.html](http://www.seeedstudio.com/Grove-Dust-Sensor-PPD42NS.html) |
| Grove – I2C Hub (6 Port) | 1* | I2C Hub | $1.70 | [www.seeedstudio.com/Grove-I2C-Hub-6-Port-p-4349.html](http://www.seeedstudio.com/Grove-I2C-Hub-6-Port-p-4349.html) |
| | | | $6.95 | [shop.switchdoc.com/collections/grove/products/grove-6-port-12c-hub](http://shop.switchdoc.com/collections/grove/products/grove-6-port-12c-hub) |
| Grove Cable | 7 | 电缆 | | [www.sparkfun.com/products/14426](http://www.sparkfun.com/products/14426) |
| Grove Shield for Pi Pico V1.0 | 1 | 主板 | $4.30 | [www.seeedstudio.com/Grove-Shield-for-Pi-Pico-v1-0-p-4846.html](http://www.seeedstudio.com/Grove-Shield-for-Pi-Pico-v1-0-p-4846.html) |

\* 你只需要其中一个。

### 关于硬件

让我们简要地讨论这些组件。我们将在本章的后面部分更详细地了解如何使用这些硬件。我们在第 11 章节中看到了蜂鸣器，但剩下的五个模块是新的。

#### Grove OLED 0.96

由于我们的数据比两行短显示得多，我们必须将我们的选择显示屏更改为使用一个小型 OLED 模块。Grove OLED 0.96 是一个高亮度和对比度比以及低功耗的 128×64 点阵显示器。您还可以访问屏幕上的所有像素（点）。请注意，此模块有多个版本。我们将使用使用 SSD1308 芯片的版本。如果您使用不同的版本，您可能需要使用不同的软件库。图 12-1 显示了 Grove OLED 显示屏。

![图 12-1 Grove OLED 显示屏（由 seeedstudio.com 提供）](img/514495_1_En_12_Fig1_HTML.jpg)

#### Grove I2C 高精度温度传感器（MCP9808）

Grove – I2C 高精度温度传感器（或简称 MCP9808）是一个基于 MCP9808 微芯片的高精度数字模块。它具有测量从 -40 到 125 摄氏度温度范围的高精度。虽然还有其他可用于使用的温度传感器，但此模块不仅可靠且准确，而且它还使用 I2C，便于将其集成到我们的环境监控器中。图 12-2 显示了 Grove I2C 高精度温度传感器（MCP9808）。

![图 12-2 Grove I2C 高精度温度传感器（由 seeedstudio.com 提供）](img/514495_1_En_12_Fig2_HTML.jpg)

如果您还记得我们的 Qwiic 模块，大多数模块允许您使用跳线更改 I2C 地址和其他功能。此模块与此类似，您可以通过在模块背面焊接跳线来更改 I2C 地址。图 12-3 显示了 Grove I2C 跳线 – 温度传感器的外观。注意每个标签。

![图 12-3 Grove I2C 跳线 – 温度传感器（由 seeedstudio.com 提供）](img/514495_1_En_12_Fig3_HTML.jpg)

您可以通过如图所示的跳线焊接来更改 I2C 地址，如表 12-2 所示。

**表 12-2 Grove 高精度温度传感器的 I2C 地址映射**

| A0 | A1 | A2 | 地址 |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0x18 |
| 0 | 0 | 1 | 0x19 |
| 0 | 1 | 0 | 0x1A |
| 0 | 1 | 1 | 0x1B |
| 1 | 0 | 0 | 0x1C |
| 1 | 0 | 1 | 0x1D |
| 1 | 1 | 0 | 0x1E |
| 1 | 1 | 1 | 0x1F |

如果您添加另一个具有相同地址的 I2C 模块或您想使用多个 Grove 高精度温度传感器，可能需要更改地址。

#### Grove 温度和气压传感器（BMP280）

由于我们正在捕获温度，我们可能还想测量气压。Grove 温度和气压传感器（或简称 `BMP280`）是测量该数据的绝佳选择。虽然它也可以测量温度并可用于确定海拔，但我们将仅使用它来测量气压。如果您想了解更多信息，请访问 [www.seeedstudio.com/Grove-Barometer-Sensor-BMP280.html](http://www.seeedstudio.com/Grove-Barometer-Sensor-BMP280.html)。图 12-4 显示了 Grove 温度和气压传感器。

![](img/514495_1_En_12_Fig4_HTML.jpg)

图 12-4

Grove 温度和气压传感器（由 seeedstudio.com 提供）

与高精度温度传感器类似，您也可以使用如图所示的模块背面的跳线更改此模块的 I2C 地址。图 12-5。

![](img/514495_1_En_12_Fig5_HTML.jpg)

图 12-5

Grove I2C 跳线 – 气压传感器（由 seeedstudio.com 提供）

在这里，我们的选择要窄一些。我们可以使用跳线将地址从 `0x76`（默认）更改为 `0x77`。

#### Grove 空气质量传感器

Grove 空气质量传感器是一个用于室内空气质量测试的模拟传感器，可测量包括一氧化碳、酒精、丙酮、稀释剂、甲醛和类似轻微有毒气体在内的某些气体。虽然它不能区分这些气体，但它提供了一个可以用来确定“安全”空气质量阈值的通用值。实际上，我们将编写代码来确定良好、一般和较差空气质量的范围。图 12-6 显示了 Grove 空气质量传感器。

![](img/514495_1_En_12_Fig6_HTML.jpg)

图 12-6

Grove 空气质量传感器（由 seeedstudio.com 提供）

#### Grove Dust Sensor

我们还将测量空气中的灰尘或颗粒物。`Grove Dust Sensor` 是一个数字模块，是一个非常好的选择，因为它提供了空气中颗粒物的百分比。因此，我们可以编写代码来测试空气中颗粒物的阈值，以确定灰尘或甚至烟雾条件。图 12-7 展示了 `Grove Dust Sensor`。

![](img/514495_1_En_12_Fig7_HTML.jpg)

图 12-7

`Grove Dust Sensor`（由 seeedstudio.com 提供）

我们还需要一个额外的意外组件。我们有三个使用 I2C 连接的模块。大多数 `Pico` 适配器板（外壳）只提供两个 I2C 连接：`I2C0` 和 `I2C1`。然而，请记住，I2C 连接不仅限于每个总线只有一个。相反，我们可以将多个模块连接到同一个 I2C 总线，每个模块都通过其地址进行引用。

为了实现这一点，我们需要另一个组件的一点点帮助。我们需要一个 `Grove I2C Hub`。Seeed Studio 销售的其中一个与我们将要使用的传感器相同的 40mm 格式（[`www.seeedstudio.com/Grove-I2C-Hub-6-Port-p-4349.html`](http://www.seeedstudio.com/Grove-I2C-Hub-6-Port-p-4349.html)）。SwitchDoc Labs 也提供 `Grove I2C Hub` ([`https://shop.switchdoc.com/collections/grove/products/grove-6-port-12c-hub`](https://shop.switchdoc.com/collections/grove/products/grove-6-port-12c-hub))，它稍微大一点，但具有相同数量的 Grove I2C 模块连接器。图 12-8 展示了 `Grove I2C Hub`。

![](img/514495_1_En_12_Fig8_HTML.jpg)

图 12-8

`Grove I2C Hub`（由 seeedstudio.com 提供）

图 12-9 展示了 SwitchDoc Labs I2C Hub。

![](img/514495_1_En_12_Fig9_HTML.jpg)

图 12-9

SwitchDoc Labs I2C Hub（由 switchdoc.com 提供）

正如你可能推测的那样，我们将把所有的 I2C 模块连接到集线器，然后集线器连接到 `Pico Grove` 防护罩上的 `I2C0`。

## 设置硬件

对于这个项目，我们需要六个连接，用于我们将使用的六个模块。连接及其类型如表 12-3 所示。

表 12-3

环境监测器连接

| 模块 | 描述 | Pico 防护罩连接器 |
| --- | --- | --- |
| I2C 集线器 | 集线器 | `I2C0` |
| OLED | 显示 | I2C 集线器 |
| `MCP9808` | 温度 | I2C 集线器 |
| `BMP280` | 气压计 | I2C 集线器 |
| 蜂鸣器 | 声音 | `A0` |
| 灰尘传感器 | 灰尘 | `D20/21` |
| 空气质量 | 空气质量 | `A1` |

因此，我们需要七根 Grove 线缆。图 12-10 展示了所有模块连接到 `Pico` 防护罩和 I2C 集线器后的连接方式。

![](img/514495_1_En_12_Fig10_HTML.png)

图 12-10

环境监测器项目 Grove 连接

### 使用安装板

由于我们有这么多组件和许多连接它们的电缆，使用项目可能会占用一些空间，而且所有这些模块都通过电缆悬挂在 Grove `Pico` 防护罩上，你可能会不小心拔掉一个模块，或者更糟糕的是，模块上的电子设备可能会接触到导电材料。你可以通过使用双面胶带将它们粘到桌子上来稍微减轻这种情况，但更好的解决方案是创建一个安装板。我们可以创建一个完整的封装，但正如你将看到的，将模块暴露出来会给项目带来真正的酷炫因素。

如果你有自己的 3D 打印机或可以使用 3D 打印机，你可以打印一个安装板。本章的源代码包括创建一个简单的安装板所需的 3D 打印文件，以高效地安装模块。图 12-11 展示了安装板。

![](img/514495_1_En_12_Fig11_HTML.jpg)

图 12-11

环境监测器项目的 3D 安装板设计

注意，安装板上为所有传感器模块、OLED、`Pico` 防护罩（在左侧）以及 Seeed Studio 和 SwitchDoc Labs 版本的 I2C 集线器（在左侧 `Pico` 防护罩上方）都提供了安装点。

如果你认为这看起来像一块简单的木板（这同样有效），板子的底部有脚，底部也有螺母的位置。事实上，你需要将这个板子倒置打印。

还有一个需要打印的垫圈，如图 12-12 所示。

![](img/514495_1_En_12_Fig12_HTML.jpg)

图 12-12

Simon Says 项目的 3D 垫圈设计

注意从左到右，有（11）个短 M2 垫圈用于 `MCP9808`、`BMP280`、空气质量和蜂鸣器模块。有（3）个长 M2 垫圈用于 OLED 模块。最后，有一个 M4 垫圈用于灰尘传感器。

要安装模块，你需要以下硬件：

*   （19）个 M2 螺母

*   （1）个 M4 螺母

*   （16）个 M2x8mm 螺丝

*   （3）个 M2x19mm 螺丝

*   （1）个 M4x5mm 螺丝

要组装安装板，首先将灰尘传感器安装在中心，蜂鸣器在其下方，OLED 安装在左上角，空气质量、`BMP280` 和 `MCP9808` 安装在底部和右侧（任何顺序都可以）。最后，安装 I2C 集线器在左上角和 `Pico` 防护罩在左侧。图 12-13 展示了完成的项目，电缆已连接到顶部。

![](img/514495_1_En_12_Fig13_HTML.jpg)

图 12-13

将模块安装到 3D 打印的板上

在你将所有模块插入主机适配器之前，花几分钟时间仔细标记每根电缆，使用一小块胶带或油漆工胶带。在胶带上写下连接器标签，这样你就不用担心将它们连接到错误的连接器上。I2C 电缆可以插入任何 I2C 连接器。图 12-14 展示了 I2C 集线器在 3D 打印板上的安装特写。

![](img/514495_1_En_12_Fig14_HTML.jpg)

图 12-14

I2C 集线器在 3D 打印板上的安装

如果你有创建 3D 模型进行打印的经验，可以自由地尝试创建自己的封装——也许是一个也包含电池和小型主机板的封装。如果你决定构建一个完整的封装，请确保在传感器上方放置孔或网格开口，以便空气流通。灰尘和空气质量传感器是需要开口最多的模块。

现在我们更了解了本章的硬件，让我们编写代码！

## 编写代码

这个项目的代码涉及遵循通常的模式。对于这个项目，这意味着使用模拟和数字模块以及多个 I2C 设备。空气质量传感器是一个模拟传感器，蜂鸣器和灰尘传感器是数字模块，而 `MCP9808`、`BMP280` 和 OLED 是 I2C 设备。

像以前的项目一样，我们将使用一个类来封装我们的功能。

让我们首先看看我们需要下载的软件库。

### 安装软件库

我们需要下载三个库。具体来说，我们需要 BMP280、OLED 和 MCP9808 的库。然而，目前没有 MicroPython 的尘埃传感器库，所以我们将为该传感器编写自己的库。

我们可以从[`github.com/dafvid/micropython-bmp280`](https://github.com/dafvid/micropython-bmp280)获取 BMP280 库，从[`github.com/micropython/micropython/tree/master/drivers/display`](https://github.com/micropython/micropython/tree/master/drivers/display)获取 OLED 库，从[`github.com/adafruit/Adafruit_CircuitPython_MCP9808`](https://github.com/adafruit/Adafruit_CircuitPython_MCP9808)获取 MCP9808 库。您可以使用以下命令安装它们：

```
$ pip3 install bmp280
$ pip3 install adafruit-circuitpython-mcp9808
```

一旦安装了这些库，我们就可以编写代码了。

### 创建类模块

虽然我们不会深入到每一行代码，但我们会看到一些更复杂的代码和一些与您迄今为止在 MicroPython 之旅中可能遇到的内容有显著差异的区域。您可以在空闲时阅读代码并了解更多关于其工作原理的信息。

由于该项目有几个代码模块（文件），建议您创建一个项目文件夹（例如命名为`project6`），并将所有文件保存在那里。这将使您稍后将其复制到 Pico 上更容易。

让我们从最困难的开始：读取尘埃传感器的解决方案。如前所述，目前没有库可以在 Pico 上读取此传感器（但其他平台上有一些库），因此我们必须自己编写代码。正如您将看到的，这有点棘手。

#### DustSensor 类

虽然这个模块是一个类，但它只包含一个函数。这看起来可能有些奇怪，您可能会倾向于在主代码文件或作为单独的代码模块中实现这个单个函数。这完全可以，但不是推荐的方法。

类模块是开发者非常有用的工具，因为它允许我们将代码放置在一个单独的容器中，该容器在公共数据集上工作。因此，它模拟了项目中的对象或概念。它还允许我们在对象的整个生命周期中保持状态（一组赋值或初始化）。

例如，如果您有一个基于传递的参数初始化一些数据变量的单个函数，然后初始化另一个类实例变量（或几个），每次函数被调用时，都会重复所有设置，这是浪费的。使用类允许我们只做一次设置代码。

因此，尘埃传感器的代码被放置在一个名为`dust_sensor.py`的类模块中，类名为`DustSensor`。您现在可以在 Thonny 中创建该文件。

如前所述，有一个名为`read()`的单个函数，用于从尘埃传感器读取数据。与您可能习惯的其他读取函数不同，此函数不能简单地查询另一个类或抽象函数来获取数据。在这种情况下，我们直接通过 Pico 上的数字引脚从硬件读取。我们将允许调用者在构造函数中指定要使用的引脚，但我们还有一个默认的引脚号（`DUST_SENSOR_PIN = 20`）用于尘埃传感器数据。

但是有一个问题。我们不能简单地读取一次值。它不会那样工作。传感器设计为在一段时间内发出脉冲，在这段时间内它会以可变频率“打开”和“关闭”。注意这本质上是我们之前在控制 LED 和其他设备时看到的脉冲宽度调制（PWM）。

为了确定这个“脉冲”对传感器的意义，我们从数据表中了解到，我们可以通过在 30 秒内计算值设置为“打开”（高）的次数来确定读取的尘埃量。图 12-15 显示了记录此过程的文档摘录。

![](img/514495_1_En_12_Fig15_HTML.jpg)

图 12-15

Grove 尘埃传感器数据表摘录（LPO）

尘埃传感器的数据表可以在以下位置找到：

[`raw.githubusercontent.com/SeeedDocument/Grove_Dust_Sensor/master/resource/Grove_-_Dust_sensor.pdf`](https://raw.githubusercontent.com/SeeedDocument/Grove_Dust_Sensor/master/resource/Grove_-_Dust_sensor.pdf)

我们在那里看到的是尘埃传感器在 30 秒内发送低（关闭）脉冲。这些脉冲可以在各种时间发生，可以持续很短的时间。在区间（30 秒）内“关闭”状态所花费的总时间称为低脉冲占用时间（LPO），并以百分比表示。简单吗？嗯，有点。

我们的代码有两个必须遵守的含义。首先，我们必须在 30 秒内读取传感器。这意味着在这段时间内不会有其他任何事情发生（除非您想进行某种形式的线程或中断）。这意味着，至少，我们的读取函数将运行 30 秒。其次，我们必须编写代码以快速捕获引脚变为 0（关闭），并计算在该状态下花费的时间。这是代码中最困难的部分。

幸运的是，我们可以查看其他尘埃传感器库来了解其他平台是如何实现的。事实上，类似 Python 实现的代码将工作得很好。酷。以下是从关闭状态中捕获时间的代码摘录：

```
while time.time() - starttime  0:
value = time.ticks_diff(time.ticks_us(), start)
# 低脉冲占用时间（LPO 时间）以微秒为单位
low_pulse_occupancy += value
start = 0
```

如您所见，我们只需将名为 `low_pulse_occupancy` 的变量的时间相加。现在，我们需要将这个值转换为百分比浓度，这有点棘手。

我们必须将计算出的 LPO 值形成一个比率，然后使用公式将这个比率转换。我们在数据表中找到了这个公式，以图表的形式描述了在控制条件下灰尘传感器的性能。图 12-16 展示了包含这些数据的图表摘录。

![](img/514495_1_En_12_Fig16_HTML.jpg)

图 12-16

Grove 灰尘传感器数据表摘录（图表）

制定一个公式来模拟这个图表有点复杂，但就像之前一样，我们可以复制别人的做法，并在我们的代码中实现相同的功能。以下展示了用于 Raspberry Pi 的 Python 库中使用的公式。不需要理解公式的每一个细节；对于我们来说，了解信息的来源——数据表中的图表就足够了。

```
# 比率：采样窗口内低脉冲的百分比
ratio = low_pulse_occupancy / (SAMPLETIME_S * 1e+6)
concentration = 1.1 * (ratio ** 3) - 3.8 * (ratio ** 2) + 520 * ratio + 0.62
```

好的，这就是代码的难点部分。其余的都是你之前见过的技术，所以我们不会逐行讲解。然而，你应该检查类成员变量，看看 `self.last_data` 变量的使用。我们使用这个变量来存储最后已知读数。当我们计算浓度时，我们要么返回计算出的浓度，要么在没有足够样本（脉冲）计算读数的情况下返回最后已知读数。

列表 12-1 展示了 `DustSensor` 类的完整代码，为了简洁起见，注释已被删除。

```
import machine
import time
SAMPLETIME_S = 30
DUST_SENSOR_PIN = 20
class DustSensor:
    """DustSensor 类"""
    def __init__(self, sensor_pin=DUST_SENSOR_PIN):
        """构造函数"""
        # 设置灰尘传感器
        self.dust_sensor_pin = machine.Pin(sensor_pin, machine.Pin.IN)
        self.last_reading = 0.62 # 数据表中最小可能值
    def read(self):
        """读取灰尘传感器"""
        # 采样窗口开始时间（秒）
        starttime = time.time()
        # 整个采样窗口内 LPO 时间的比率
        ratio = 0
        # 低脉冲占用时间（LPO 时间）（微秒）
        low_pulse_occupancy = 0
        # 基于 LPO 时间和特性图表（数据表）的浓度
        concentration = 0
        start = 0
        while time.time() - starttime < SAMPLETIME_S:
            # 读取传感器值
            value = self.dust_sensor_pin.value()
            if value == 0:
                if start == 0:
                    start = time.ticks_us()
            else:
                if start > 0:
                    value = time.ticks_diff(time.ticks_us(), start)
                    # 低脉冲占用时间（LPO 时间）（微秒）
                    low_pulse_occupancy += value
                    start = 0
        # 比率：采样窗口内低脉冲的百分比
        ratio = low_pulse_occupancy / (SAMPLETIME_S * 1e+6)
        concentration = 1.1 * (ratio ** 3) - 3.8 * (ratio ** 2) + 520 * ratio + 0.62
        if concentration != 0.62:
            print("PM 浓度：{} pcs/0.01cf".format(concentration))
            self.last_reading = concentration
        else:
            concentration = self.last_reading
            print("PM 最后读数：{} pcs/0.01cf".format(concentration))
        return concentration
if __name__ == '__main__':
    try:
        # 设置灰尘传感器
        dust_sensor = DustSensor()
        while True:
            print("读取灰尘传感器...")
            print("灰尘 = {}".format(dust_sensor.read()))
            time.sleep(5)
    except (KeyboardInterrupt, SystemExit) as err:
        print("\nbye!\n")
```

列表 12-1 `DustSensor` 类模块

注意我们在类底部有什么。这是编写一些基本测试代码的另一个例子。有了这个，我们可以单独执行代码模块并测试我们的读取函数。建议你在硬件连接好并尝试运行整个项目之前这样做。你应该看到类似以下输出：

```
读取灰尘传感器...
PM 浓度：0.634378 pcs/0.01cf
灰尘 = 0.634378
读取灰尘传感器...
读取灰尘传感器...
PM 浓度：0.621001 pcs/0.01cf
灰尘 = 0.621001
读取灰尘传感器...
PM 最后读数：0.621001 pcs/0.01cf
灰尘 = 0.621001
读取灰尘传感器...
PM 浓度：0.649432 pcs/0.01cf
灰尘 = 0.649432
读取灰尘传感器...
PM 浓度：0.7309418 pcs/0.01cf
灰尘 = 0.7309418
...
```

注意我们看到了一个传感器没有生成足够样本来计算灰尘浓度的例子。这说明了在下一个读数超出范围或出现错误的情况下保存最后读数的技术。

现在，让我们看看下一个类模块，一个用于管理读取所有传感器数据的类。

### `AirMonitor` 类

在构建包含许多传感器的项目时，你可能会遇到的一个问题是，有时确保所有传感器都能及时读取可能是一个挑战，尤其是如果传感器的采样率不同的话。更具体地说，一些传感器可能需要时间来“预热”或者简单地需要在读取下一个值之前重置。让你的主代码适应所有这些细微差别可能是一个挑战。

#### 选择采样率

在编写物联网解决方案时，你必须考虑的一个问题是你需要多频繁地读取数据，这被称为采样率（或采样率）。你必须考虑几个因素，所有这些因素都应该帮助你确定你应该多频繁地读取数据。

首先，你必须考虑从传感器获取数据的频率。一些传感器可能需要几分钟的时间来刷新值。大多数这些传感器要么让你读取过时的数据（最后读取的值），要么如果你读取数据太频繁，就会发出错误。

除了传感器之外，你还必须考虑数据变化的频率或你需要检查/检索数据的频率。应用程序将在确定最佳速率方面发挥重要作用。例如，如果你正在采样一个不经常变化的传感器，就没有必要更频繁地读取它。

另一个需要考虑的因素是存储数据。如果你打算存储数据，每秒读取数据可能会产生比你的存储机制可以处理更多的数据。

最后，数据的紧迫性也可能是一个因素。更具体地说，如果数据用于做出工业、机械或健康决策的关键决策，采样率可能需要很高（快速）。例如，每 30 秒检测即将到来的车辆将太晚了。

在选择采样率时，你必须考虑所有这些元素：传感器的刷新率、数据将如何变化、你想要存储多少数据以及数据的紧迫性。

幸运的是，我们可以将这种协调移动到辅助类中。也就是说，我们可以创建一个类来读取所有传感器，并为主代码提供数据以供显示。对于这个项目，我们将创建一个名为 `air_monitor.py` 的类模块，其中包含一个名为 `AirMonitor` 的类。你现在可以在 Thonny 中创建该文件。

在这个类中，我们将设置所有传感器，初始化所需的任何库，并为我们的主模块创建两个函数，一个用于读取数据的 `read_data()` 函数和一个用于检索数据的 `get_data()` 函数。读取传感器的所有工作都出现在 `read_data()` 函数中。`get_data()` 函数返回的数据是一个包含四个传感器值的字典，这使得显示数据变得容易。

我们还需要一些辅助函数来读取传感器，如下所述：

*   `read_pressure()`: 从 `BMP280` 读取压力
*   `read_temperature()`: 从 `BMP280` 读取温度
*   `translate()`: 将一个范围的值从另一个范围转换。用于将空气质量传感器的值从 1–65535 转换为 1–1024 以分类空气质量。

让我们回到类的样本时间。回想一下，我们的灰尘传感器需要 30 秒来读取，但其他传感器需要额外的时间。具体来说，空气质量传感器需要 20 秒的启动时间和 2+ 秒的读取时间。因此，我们可以适应的最小采样率是 52–60 秒。现在你可以看到为什么将所有传感器读取机制组合成一个类/函数是如此重要。

现在，让我们来看看类实现的细节。再次强调，我们不会看到每个细节，所以你应该自己阅读代码以了解它是如何工作的。

我们在类中使用字典来存储传感器数据，并通过 `get_data()` 函数返回它。以下显示了新的字典。一旦返回到主草图，我们只需使用键来检索传感器数据。例如，`data["temperature"]` 获取温度值：

```python
data = {
    "temperature": 0.0,
    "pressure": 0.0,
    "dust_concentration": 0.0,
    "air_quality": AIR_GOOD,
}
```

注意我们将使用一系列常量来表示空气质量。以下显示了用于映射相对质量值的常量。我们可以在主代码中使用这些值来打印与常量值匹配的文本：

```python
AIR_POOR = 0
AIR_FAIR = 1
AIR_GOOD = 2
AIR_ERR = 3
```

列表 12-2 显示了带有文档的完整类代码，为了简洁起见，省略了文档。花几分钟时间阅读代码，以便了解代码的所有部分。正如你将看到的，它并不过于复杂；而是由于我们正在读取的传感器数量很多，所以代码量很大。

```
from machine import ADC, I2C, Pin
import time
from project6.bmx280x import BMX280
from project6.mcp9808 import MCP9808
from project6.dust_sensor import DustSensor

# Constants
DUST_SAMPLE_RATE = 60 # 60 seconds
AIR_SENSOR_PIN = 1
AIR_POOR = 0
AIR_FAIR = 1
AIR_GOOD = 2
AIR_ERR = 3

class AirMonitor:
    """AirMonitor Class"""
    data = {
        "temperature": 0.0,
        "pressure": 0.0,
        "dust_concentration": 0.0,
        "air_quality": AIR_GOOD,
    }

    def __init__(self, i2c):
        """Constructor"""
        # Initialize the BMP280
        self.i2c = i2c
        # Setup BMP280
        self.bmp280 = BMX280(i2c, 0x77)
        # Setup MCP9808
        self.mcp9808 = MCP9808(i2c)
        # Setup dust sensor
        self.dust_sensor = DustSensor()
        # Setup air quality sensor
        self.air_quality = ADC(28)
        self.to_volts = 5.0 / 1024

    def read_pressure(self):
        """Read the pressure from the BMP280."""
        return self.bmp280.pressure/100

    def read_temperature(self):
        """Read the temperature from the BMP280."""
        return self.bmp280.temperature

    def translate(self, x, in_min=1, in_max=65535, out_min=1, out_max=1024):
        """Translate from range 1-65353 to 1-1024."""
        return int((x - in_min) * (out_max - out_min) /
                   (in_max - in_min) + out_min)

    def read_data(self):
        """read_data"""
        print("\n>> Reading Data  Reading temperature = ", end="")
        self.data["temperature"] = self.mcp9808.read_temp()
        print(self.data["temperature"])
        except Exception as err:
            print("ERROR: Cannot read temperature: {}".format(err))
            return False

        # Read pressure
        try:
            print("> Reading pressure = ", end="")
            self.data["pressure"] = self.read_pressure()
            print(self.data["pressure"])
        except Exception as err:
            print("ERROR: Cannot read pressure: {}".format(err))
            return False

        # Read dust
        self.data["dust_concentration"] = 0.10
        try:
            print("> Reading dust concentration")
            self.data["dust_concentration"] = self.dust_sensor.read()
            print("> Dust concentration = {}".format(self.data["dust_concentration"]))
        except Exception as err:
            print("ERROR: Cannot read dust concentration: {}".format(err))
            return False

        # Read air quality
        try:
            print("> Reading air quality = ", end="")
            raw_value = self.air_quality.read_u16()
            sensor_value = self.translate(raw_value)
            if sensor_value > 700:
                self.data["air_quality"] = AIR_POOR
            elif sensor_value > 300:
                self.data["air_quality"] = AIR_FAIR
            else:
                self.data["air_quality"] = AIR_GOOD
            print(self.data["air_quality"])
        except Exception as err:
            print("ERROR: cannot read air quality: {0}".format(err))
            self.data["air_quality"] = AIR_ERR
            return False

        return True

    def get_data(self):
        """get_data"""
        return self.data

Listing 12-2
`AirMonitor` 类模块
```

注意代码中有许多调试打印语句。一旦你让一切正常工作，你可能想去掉这些语句。

提示

如果你在使代码工作方面遇到任何问题，你可能想注释掉读取灰尘传感器的代码行，这样你就不必每次读取时都等待 30 秒。同样，你可以注释掉读取其他传感器的代码，这样你就有机会解决使用类在项目中遇到的问题。

现在我们可以编写我们的主代码。

### 主要代码模块

现在我们可以编写主要代码了。打开一个新文件，并将其命名为`main.py`。由于我们将所有传感器工作都放在了`AirMonitor`类中，所以我们在这里需要做的只是设置 I2C 总线，实例化新的类实例（存储在名为`air_quality`的变量中），初始化 OLED 和蜂鸣器，然后打印问候语。

`main()`函数简单地调用`read_data()`方法，如果它返回 true，我们就获取数据并在 OLED 上显示。我们唯一需要做的额外工作就是确定空气监测传感器返回的内容，并打印正确的值，检查数据以确保它低于设定的水平（以确定空气质量）。如果空气质量低，我们显示一条消息并在蜂鸣器上播放警报序列。

我们还将使用一个辅助函数来在蜂鸣器上发出声音。这并不是绝对必要的，但它确实有助于减少代码量，并且这个概念将帮助你理解我们在下一章中使用蜂鸣器的方式。

然而，我们将用于 OLED 的软件库不包含允许宏函数的方法，例如将字符串写入显示或设置（初始化）显示。我们将创建名为`oled_write()`和`setup_oled()`的辅助函数。

以下显示了`oled_write()`函数的代码：

```
def oled_write(oled, column, row, message):
    """oled_write"""
    oled.text(message, column*8, row*8, 255)
    oled.show()
```

以下显示了`setup_oled()`函数的代码：

```
def setup_oled(i2c):
    """setup_oled"""
    # 设置 OLED
    display = SSD1306_I2C(128, 64, i2c)  # Grove OLED 显示屏
    display.text('Hello World', 0, 0, 255)
    display.show()
    oled_write(display, 0, 1, "Environment")
    oled_write(display, 0, 2, "Monitor")
    oled_write(display, 0, 4, "Starting...")
    return display
```

由于我们只会使用蜂鸣器在空气质量差的情况下发出声音，而不是使用我们在第 11 章中创建的`Buzzer`类，我们将创建一个更简单的`beep()`辅助函数，该函数仅使用我们在`Buzzer`类中创建的相同 PWM 播放声音。以下显示了简化的`beep()`函数。我们将使用引脚 26（一个模拟引脚）作为蜂鸣器。

```
def beep(buzzer_pin, duration=0.150):
    """beep"""
    buzzer_pin.on()
    time.sleep(duration)
    buzzer_pin.off()
```

最后，让我们再次讨论采样率。回想一下，在`AirMonitor`类中，我们有一个最小采样率 60 秒是硬编码的。在`main()`函数中，我们还有一个采样率常量。这个常量应该用来控制我们调用`read_data()`函数的频率，而不是读取数据所需的时间。这是一个小的区别，但结果是我们必须考虑读取数据所需的时间和我们要多久开始读取一次。

列表 12-3 显示了此项目的完整主脚本代码。你可以阅读它以了解所有代码是如何工作的。

```python
# 导入库
from machine import Pin, I2C
import time
from project6.air_monitor import AirMonitor, AIR_POOR, AIR_FAIR, AIR_GOOD, AIR_ERR
from project6.ssd1306 import SSD1306_I2C
# 常量
SAMPLING_RATE = 5 # 5 秒等待下一次读取
BUZZER_PIN = 26
WARNING_BEEPS = 5
HIGH = 1
LOW = 0
# 环境质量常量
MAX_TEMP = 30.0
MAX_DUST = 40.0
def beep(buzzer_pin, duration=0.150):
    """beep"""
    buzzer_pin.on()
    time.sleep(duration)
    buzzer_pin.off()
def oled_write(oled, column, row, message):
    """oled_write"""
    oled.text(message, column*8, row*8, 255)
    oled.show()
def setup_oled(i2c):
    """setup_oled"""
    # 设置 OLED
    display = SSD1306_I2C(128, 64, i2c)  # Grove OLED 显示屏
    display.text('Hello World', 0, 0, 255)
    display.show()
    oled_write(display, 0, 1, "Environment")
    oled_write(display, 0, 2, "Monitor")
    oled_write(display, 0, 4, "Starting...")
    return display
def main():
    """主函数"""
    print("欢迎使用环境监测器！")
    # 设置蜂鸣器
    buzzer = Pin(BUZZER_PIN, Pin.OUT)
    i2c = I2C(0,scl=Pin(9), sda=Pin(8), freq=100000)
    print("你好。找到 I2C 设备：{}".format(i2c.scan()))
    oled = setup_oled(i2c)
    # 开始 AirMonitor
    air_quality = AirMonitor(i2c)
    time.sleep(3)
    oled_write(oled, 11, 4, "完成")
    beep(buzzer)
    oled.fill(0)
    oled.show()
    while True:
        if air_quality.read_data():
            # 获取数据
            env_data = air_quality.get_data()
            oled_write(oled, 0, 0, "环境数据")
            oled_write(oled, 0, 2, "温度: ")
            oled_write(oled, 6, 2, "{:3.2f}C".format(env_data["temperature"]))
            oled_write(oled, 0, 3, "气压: ")
            oled_write(oled, 6, 3, "{:05.2f}hPa".format(env_data["pressure"]))
            oled_write(oled, 0, 4, "粉尘: ")
            if env_data["dust_concentration"] == 0.0:
                oled_write(oled, 6, 4, "--         ")
            else:
                oled_write(oled, 6, 4, "{:06.2f}%".format(env_data["dust_concentration"]))
            oled_write(oled, 0, 5, "空气质量: ")
            if env_data["air_quality"] in {AIR_ERR, AIR_POOR}:
                oled_write(oled, 6, 5, "差")
            elif env_data["air_quality"] == AIR_FAIR:
                oled_write(oled, 6, 5, "良好")
            elif env_data["air_quality"] == AIR_GOOD:
                oled_write(oled, 6, 5, "优")
            else:
                oled_write(oled, 6, 5, "--       ")
            # 检查环境质量
            if ((env_data["dust_concentration"] > MAX_DUST) or
                (env_data["temperature"] > MAX_TEMP) or
                (env_data["air_quality"] == AIR_POOR) or
                (env_data["air_quality"] == AIR_ERR)):
                #pylint: disable=unused-variable
                for i in range(0, WARNING_BEEPS):
                    oled_write(oled, 3, 7, "环境不正常")
                    beep(0.250)
                    time.sleep(0.250)
                    oled_write(oled, 3, 7, "          ")
                    time.sleep(0.250)
        else:
            oled.fill(0)
            oled.show()
            oled_write(oled, 0, 2, "错误！无法")
            oled_write(oled, 0, 3, "读取数据")
        time.sleep(SAMPLING_RATE)
if __name__ == '__main__':
    try:
        main()
    except (KeyboardInterrupt, SystemExit) as err:
        print("\n 再见！\n")
        sys.exit(0)
```

列表 12-3 主要代码模块

好的，这就完成了！我们已经编写了代码，现在可以执行项目了！

## 执行

现在是时候通过执行（运行）来测试项目了。回想一下，我们可以将所有代码复制到我们的 Pico 上。如果你还没有这样做，你应该在 Pico 上创建一个名为`project6`的文件夹，然后将`air_monitor.py`、`dust_sensor.py`、`bmx280x.py`、`mcp98008.py`和`ssd1306.py`文件上传到`project6`文件夹。接下来，将`main.py`文件上传到 Pico 的根目录。

回想一下，有两种方式可以测试或执行代码。我们可以使用 Thonny 连接到 Pico 并简单地运行`main.py`脚本。或者，我们可以通过从 PC 的 USB 端口拔下 Pico 并重新插入来重启 Pico。

区别在于，如果你手动运行`main.py`文件，你将在 Thonny 底部的输出中看到调试语句。如果你不使用 Thonny 或类似的应用程序连接到 Pico，自动运行脚本可能不会显示这些语句。

一旦程序开始运行，你将在终端中看到一些诊断消息。你还会在 LCD 上看到一条欢迎消息。当你从 Thonny 运行代码时，你将看到以下类似的输出：

```
Welcome to the Environment Monitor!
Hello. I2C devices found: [24, 60, 119]
>> Reading Data  Reading temperature = 20.8125
> Reading pressure = 1022.359
> Reading dust concentration
> Dust concentration = 0.649432
> Reading air quality = 2
>> Reading Data  Reading temperature = 20.8125
> Reading pressure = 1022.394
> Reading dust concentration
> Dust concentration = 0.649432
> Reading air quality = 2
...
```

图 12-17 显示了 OLED 输出的示例。

![图 12-17 执行环境监控项目](img/514495_1_En_12_Fig17_HTML.jpg)

如果一切按预期执行，恭喜你！如果有什么问题，请检查你的连接，确保你已正确连接了所有设备。

由于我们命名了主代码文件为`main.py`，你可以重启 Pico，在启动时运行项目。如果你将电源连接到 Pico，或连接一个 5V 电池组，你可以在没有 PC 的情况下连续运行它。

## 进一步学习

虽然我们在这个章节中没有讨论它们，但有一些想法可以将这个项目变成一个物联网项目。以下是一些建议，一旦我们学会了如何将我们的项目带到云端，你就可以尝试它们。发挥你的技能！

*   `环境门户`：你可以在网页上显示最后读取的传感器值，让你可以从世界任何地方看到你的环境状况。如果你还添加了日期和时间，你可以看到你的环境是如何随时间变化的。参见第 13 章，了解如何实现这个建议。

*   `额外的传感器`：实现额外的传感器来读取更多数据，例如特定的气体如 CO2、O2，以及一个光传感器来检测昼夜循环。如果你住在容易发生地震的地区，你还可以包括一个振动传感器。有趣的是，你可以使用振动传感器来检测有人走进房间。

*   `采样率`：调整采样率以匹配你的环境需求。例如，如果你住在非常干净、气候控制良好的公寓或房子里，你的采样率可能低于你住在灰尘多、温度变化大的地区，如房车或典型的乡村小屋。

## 摘要

在本章中，我们通过使用 Grove 模拟和数字模块以及多个 I2C 设备，获得了更多动手经验来制作项目。我们使用这些模块创建了一个环境监控器，它显示空气中的温度、气压、空气质量和粉尘（颗粒）浓度——换句话说，这是一个室内空气监测解决方案。

在这个过程中，我们学习了更多关于如何使用 Grove 模块的知识，包括如何编写我们自己的类来管理多个传感器。我们还看到了如何在 Arduino 和 Python 版本的项目中使用替代软件库。最后，我们看到了如何使这个项目变得更好的一些潜力，以及如何将项目适应实际用途的一些想法。

在下一章中，我们将看到如何将我们的项目扩展到一个令人兴奋的新领域——互联网。我们将看到如何将 Pico 连接到互联网，并学习如何将我们的项目变成一个物联网（IoT）项目。