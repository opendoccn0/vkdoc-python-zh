# 10. 项目：声音激活的灯光

正如我们在第 9 章节中看到的，Grove 组件系统可以帮助您使硬件连接更加简单，降低错误连接组件的风险。确实，除了确保您将 Grove 线缆插入正确的端口外，您不可能建立错误或反向的连接。

Grove 模块都是自包含的板，拥有主组件所需的一切，因此无需连接额外的硬件，如电阻。挑战在于编写代码与组件通信。大多数 Grove 模块都提供了您可以使用示例，一些还提供了您可以下载的库。然而，一些模块没有 Python 示例，或者 Python 示例是为 Raspberry Pi 而非 Pico 编写的。在这种情况下，您可能需要自己编写代码，以示例作为指南，或者修改现有的 Python 库以在 Pico 上使用。

由于这是我们第一个 Grove 项目，在第 10 章节中，我们将尽量减少这些问题，而是花些时间了解 Grove 硬件以及如何将它们连接到我们的 Pico 上。

## 概述

在第 10 章节中，我们开始通过一个简单的项目来浏览示例 Grove 项目，该项目演示了如何使用声音传感器和 RGB LED 根据检测到的声音显示各种颜色。想法是 LED 在检测到声音时会亮起，颜色会根据声音的响度而不同。因此，我们将创建一个声音检测器。

该项目所需的代码需要从模拟传感器（声音传感器）读取值，并将该值转换为红、绿、蓝值的范围，以将模拟到数字转换器从传感器返回的整数转换为值。正如您将看到的，需要一些技巧来确保传感器的值越高，RGB 值就越亮（值越高）。我们使用这些值来打开 RGB LED。

现在，让我们看看这个项目所需的组件，然后我们将了解如何连接所有这些组件。

## 所需组件

该项目所需的组件包括一个 Grove 主板，您可以将 Pico 插入其中，该主板支持多个 Grove 连接器。回想一下，主板上的 Grove 连接器支持包括模拟、数字和 I2C 在内的几种协议。我们需要两个 Grove 模块：一个声音传感器和一个 RGB LED。

表 10-1 列出了您除了 Pico 和 USB 线缆之外还需要的其他组件。如果您想购买组件，提供了供应商链接。

表 10-1

所需组件

| 组件 | 数量 | 描述 | 成本 | 链接 |
| --- | --- | --- | --- | --- |
| 声音传感器 | 1 | 传感器 | $5.40 | [www.seeedstudio.com/Grove-Sound-Sensor-Based-on-LM358-amplifier-Arduino-Compatible.html](http://www.seeedstudio.com/Grove-Sound-Sensor-Based-on-LM358-amplifier-Arduino-Compatible.html) |
| 可链式 RGB | 1 | RGB LED | $6.60 | [www.seeedstudio.com/Grove-Chainable-RGB-Led-V2-0.html](http://www.seeedstudio.com/Grove-Chainable-RGB-Led-V2-0.html) |
| Grove Shield for Pi Pico V1.0 | 1 | 主板 | $4.30 | [www.seeedstudio.com/Grove-Shield-for-Pi-Pico-v1-0-p-4846.html](http://www.seeedstudio.com/Grove-Shield-for-Pi-Pico-v1-0-p-4846.html) |
| Grove 线缆 | 2 | 见备注 | 多种 | [`www.seeedstudio.com/category/Grove-c-1003/accessories-c-945/cables-c-949.html`](https://www.seeedstudio.com/category/Grove-c-1003/accessories-c-945/cables-c-949.html) |

备注

每个 Grove 模块都附带一根短线缆。如果您需要更长的线缆，请参阅表中的链接以获取选项。

您可以直接通过表中的链接从 Seeed Studio 购买组件，或者您通常可以在 Adafruit (`adafruit.com`)、SparkFun (`sparkfun.com`) 或任何销售电子组件的电子产品店找到它们。所示的成本是估计值，不包括任何运费。

现在，让我们讨论我们将要使用的新组件。

### Grove Shield for Pi Pico

我们在第 9 章节中看到了 Grove Shield for Pico，但让我们更详细地探讨其功能。有十个 Grove 连接器，包括三个模拟端口、三个数字端口、两个 UART 端口和两个 I2C 端口。还有一个 SPI 头和开关，允许您在 5V 和 3.3V 之间选择为 Grove 连接器供电。图 10-1 显示了 Grove Shield for Pico。

![](img/514495_1_En_10_Fig1_HTML.jpg)

图 10-1

Grove Shield for Pi Pico v1.0（由 seeedstudio.com 提供）

注意 5V/3.3V 开关位于左上角，SPI 分离器位于右下角。注意，板子上标有 *USB*，以使 Pico 的 USB 连接器朝左。最后，注意两排双公排针。您将 Pico 连接到中间的排针，留下排针供跳线使用。酷！

与所有 Grove 组件一样，Seeed Studio 提供了一个 Wiki 页面，用于记录组件并提供示例代码。该主机适配器的 Wiki 页面可在 [`wiki.seeedstudio.com/Grove_Shield_for_Pi_Pico_V1.0/`](https://wiki.seeedstudio.com/Grove_Shield_for_Pi_Pico_V1.0/) 找到。

### 声音传感器

Grove 声音传感器是一个集成了麦克风和小型放大器的模拟模块。它可以检测区域内的声音，甚至声音的强度。我们将在这项项目中使用这两个功能。图 10-2 显示了 Grove 声音传感器。

![](img/514495_1_En_10_Fig2_HTML.jpg)

图 10-2

Grove 声音传感器（由 seeedstudio.com 提供）

### Grove RGB LED

本项目使用的灯具是一个明亮的红、绿、蓝（RGB）LED，可以通过为每种颜色指定 0–255 的值来产生各种颜色。值越高，该颜色显示的亮度（强度）就越高。通过混合强度，我们可以看到广泛的颜色。

例如，红色为 (255, 0, 0) 或紫色为 (127, 0, 127)。要查看这可能是什么样子，RGB 选择器 ([`www.w3schools.com/colors/colors_rgb.asp`](http://www.w3schools.com/colors/colors_rgb.asp)) 可以帮助您可视化颜色。现在就导航到那里并亲自尝试一下。

Grove 可链式 RGB LED 模块允许您产生任何您想要的颜色。图 10-3 显示了 Grove 可链式 RGB LED。

![](img/514495_1_En_10_Fig3_HTML.jpg)

图 10-3

Grove 可链式 RGB LED（由 seeedstudio.com 提供）

“可链式”在名称中的含义是什么？这意味着如果您想使用多个 RGB LED，可以将模块“链”在一起。实际上，在模块的底部，您将看到两个 Grove 连接器，一个标记为“IN”，另一个标记为“OUT”。图 10-4 显示了连接器的样子。注意每个的标签。

![](img/514495_1_En_10_Fig4_HTML.jpg)

图 10-4

Grove 可链式 RGB LED 底部的连接器（由 seeedstudio.com 提供）

要将多个模块连接在一起，只需将来自主机适配器的第一根 Grove 线缆连接到“IN”连接器，然后另一根 Grove 线缆连接到“OUT”，然后将“IN”连接到下一个模块，依此类推。您可以连接多达 1024 个 RGB LED。

### Grove 套件

Seeed Studio 还销售一些平台的套件，这些套件包括主机适配器和几个模块。这个项目的一个优秀替代套件是 Grove Starter Kit for Raspberry Pi Pico ([`www.seeedstudio.com/Grove-Starter-Kit-for-Raspberry-Pi-Pico-p-4851.html`](http://www.seeedstudio.com/Grove-Starter-Kit-for-Raspberry-Pi-Pico-p-4851.html))，其中包含您所需的大部分传感器。图 10-5 展示了该套件。

![](img/514495_1_En_10_Fig5_HTML.jpg)

图 10-5

Raspberry Pi Pico 的 Grove Starter Kit (由 seeedstudio.com 提供)

注意，我们看到了 Pico 主机适配器、源传感器以及一个 LCD、环境传感器、LED 和更多。如果您决定购买套件，可以访问 Wiki 在 [`www.seeedstudio.com/Grove-Starter-Kit-for-Raspberry-Pi-Pico-p-4851.html`](http://www.seeedstudio.com/Grove-Starter-Kit-for-Raspberry-Pi-Pico-p-4851.html)，了解更多关于组件的信息并查看示例项目。

现在，让我们看看如何连接这些组件。

## 硬件设置

连接 Grove 项目的硬件非常简单。由于电缆有键，所以您不必担心错误的连接。相反，我们必须考虑我们需要使用哪些 Grove 连接器。对于这个项目，我们只需要两个连接器，一个用于链式 RGB 模块的 I2C 接口，一个用于声音传感器的模拟连接器。我们将使用 `I2C0` 连接器用于 RGB 模块，使用 `A0` 连接器用于声音传感器，如图 10-6 所示。

![](img/514495_1_En_10_Fig6_HTML.jpg)

图 10-6

声音检测器项目的连接

注意

务必将 Grove 电缆插入到标记为“IN”的 RGB 模块侧。如果插入到“OUT”端口，可能会阻止 LED 发光。回想一下，我们使用“OUT”端口通过将一个模块的“OUT”连接到链中的下一个模块的“IN”来串联 RGB 模块。

再次提醒，在打开电源之前，务必检查您的连接。现在，让我们谈谈我们需要编写的代码。不要打开您的板子——在我们准备好测试项目之前，还需要进行大量的讨论。

## 编写代码

现在是时候为我们的项目编写代码了。代码比上一个项目稍微复杂一些，但也有一些有趣的转折。具体来说，我们需要一个函数将声音传感器读取的值转换为三个值在 0-255 范围内的元组，用于 RGB 值。在我们查看代码之前，让我们看看我们需要与使用 I2C 接口的链式 RGB 模块通信的库。

### 需要的库

对于链式 RGB 模块，我们只需要一个库，因为声音传感器是一个模拟设备，我们可以使用 MicroPython `machine` 库中的函数来读取它。如果您访问链式 RGB 模块的 Wiki ([`https://wiki.seeedstudio.com/Grove-Chainable_RGB_LED/`](https://wiki.seeedstudio.com/Grove-Chainable_RGB_LED/))，您会发现一个部分展示了如何在 Raspberry Pi 上使用该模块与 Python 一起使用。然而，这个例子是针对 Python 的，而不是 MicroPython。实际上，Grove 模块的 Wiki 页面中的大多数只有 Python 示例。那么我们该怎么办？我们转向 Google 寻求帮助！

提示

在研究用于 Pico 的 Grove 模块时，务必在 Google 上搜索 MicroPython 驱动程序。大多数 Grove 模块的 Python 驱动程序需要额外的库或仅在 Python 中工作的库。

通过快速搜索“`chainable rgb grove micropython`”，将返回多个条目。其中之一是用于 `p9813` 芯片的示例库，这是链式 RGB 模块上使用的控制器芯片。最适合 Pico 的库是 Mike Causer 的 `micropython-p9813` 库 ([`https://github.com/mcauser/micropython-p9813`](https://github.com/mcauser/micropython-p9813))。

我们只需要将库下载到我们的 PC 上，然后上传到我们的 Pico。最好的方法是使用命令 `git clone` [`https://github.com/mcauser/micropython-p9813`](https://github.com/mcauser/micropython-p9813) 来创建一个存储库的副本（克隆）如下。这将包括示例和文档在内的所有文件复制到您的 PC 上：

```
$ git clone https://github.com/mcauser/micropython-p9813
Cloning into 'micropython-p9813'...
remote: Enumerating objects: 36, done.
remote: Total 36 (delta 0), reused 0 (delta 0), pack-reused 36
Unpacking objects: 100% (36/36), done.
```

一旦克隆了存储库，您可以在 `<root of clone>/micropython-p9813` 文件夹中找到 `p9813.py` 文件。然后您可以将该文件下载到您的 Pico。

现在，让我们看看项目的代码。

注意

由于编写 Grove 项目的代码不需要任何特殊的编程，我们将跳过逐行解释，而是讨论代码的高级部分。

### 代码布局

我们将遵循与上一个项目类似的代码布局。我们将创建一个 `main()` 函数，该函数在 Pico 启动时运行，并为更复杂的部分创建辅助函数。因此，我们将所有设置和主要执行循环放置在 `main()` 函数中。最后，我们将在脚本的底部添加一个条件，以在脚本执行（由 MicroPython 加载以执行）时调用 `main()` 函数。

由于我们熟悉我们如何编写项目的代码，让我们从脚本文件顶部开始概述代码。我们将命名文件为 `main.py`。

### 导入

回想一下，我们将导入放置在文件顶部。项目的导入将需要来自 `machine` 库的 `ADC` 和 `Pin` 类以及 `sleep` 库。我们还需要从 `project4` 文件夹导入 `p9813` 库。以下显示了项目的导入：

```
from machine import ADC, Pin
from time import sleep
from project4.p9813 import P9813
```

### 函数

本项目需要三个辅助函数。我们需要一个函数从传感器读取值。我们还需要一个函数将读取到的声音传感器的值转换为 0-255 范围内的元组，对于 RGB 值，也是 0-255。我们将这个操作分成两部分，以帮助理解代码。

列表 10-1 显示了 `get_value()` 函数的代码。在这里，我们传入 `ADC` 类的实例，并使用它读取十个值，每次读取前等待 100ms。就像我们处理最后一个模拟传感器一样，我们将从传感器读取一系列值，并返回平均值，以帮助减少读取传感器时的偶然值。

```
# 读取传感器 10 次并取平均值
def get_value(adc):
    total = 0
    for i in range (0,10):
        # 等待传感器稳定
        sleep(0.1)
        # 读取值
        value = adc.read_u16()
        total += value
    return int(total/10)
```

列表 10-1
`get_value()` 函数

将传感器读取的值转换为元组比您可能预期的要复杂一些。有两个步骤。首先，我们需要将值映射到整数。一种机制^(¹⁷)来实现这一点是将元组视为三个范围在 0-255 的十六进制值，在十六进制中是 `0x00`-`0xFF`。现在，如果您将它们连续排列，例如 `0xFFFFFF`，您将得到 16,777,215 的值，或者 0-16,777,215 的范围。第二步是将值转换为 RGB 元组；我们每次移动 8 位来获取每个范围。

我们称第一步为 `translate()`，并在第二个名为 `num_to_rbg()` 的函数中调用它，该函数将从 `main()` 函数中调用。

```
# 将范围 1-65353 映射到 1-16,777,215
def translate(x, in_min, in_max, out_min, out_max):
    return int((x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min)
```

列表 10-2
`translate()` 函数

列表 10-3 显示了 `num_to_rgb()` 函数。花点时间阅读执行位操作的代码行，以确保您理解它是如何工作的。简而言之，我们首先将值左移 16 位以捕获红色值的最左侧值，然后左移 8 位并屏蔽额外位（使用逻辑与操作）以获取绿色值，最后屏蔽所有值以捕获蓝色值。

```
# 将范围 0-0xFFFFFF 映射到(R,G,B)元组
def num_to_rgb(sensor_value):
    mapped_value = translate(sensor_value, LOW_THRESHOLD, 0xFFFF,
                             1, 0xFFFFFF)
    r = mapped_value >> 16
    g = (mapped_value >> 8) & 0x00FF
    b = (mapped_value & 0x0000FF)
    return (r,g,b)
```

列表 10-3
`num_to_rgb()` 函数

现在让我们看看主函数。

## 主函数

接下来是`main()`函数。在这里，我们将初始化所需的变量，并实现循环以使脚本在取消或 Pico 关闭之前保持运行。让我们从设置代码开始，然后看看主循环执行。

### 设置

本项目的设置代码需要初始化`ADC`类实例，并为使用 Chainable RGB 模块的 I2C 接口创建`Pin`类的变量。我们还通过将元组中每种颜色的值设置为零来关闭 RGB LED。设置 RGB 颜色的步骤有两个。首先，我们设置红色、绿色和蓝色的值，然后调用`write()`函数告诉库使用这些值打开 LED。列表 10-4 显示了设置和初始化的代码。

```
# 设置声音传感器
sound = ADC(Pin(26))
# 设置 RGB 模块
scl = Pin(7, Pin.OUT)
sda = Pin(6, Pin.OUT)
rgb_chain = P9813(scl, sda, 1)
rgb_chain[0] = (0, 0, 0) # 关闭 RGB
rgb_chain.write()
sleep(1)
```

列表 10-4 设置和初始化

需要注意的是，`P9813`类返回一个数组，而不是一个单独的类实例。因此，当我们想要为 RGB 颜色赋值时，我们必须使用数组索引`[0]`。

### 执行循环

接下来，我们检查循环代码。在这里，我们将向用户打招呼，然后从声音传感器获取值。如果值大于我们设定的最低阈值，我们将“声音”读取转换为颜色，并将 RGB 设置为新的元组（红色、绿色和蓝色）。如果声音传感器的值低于或等于阈值，我们将关闭 LED。列表 10-5 显示了执行循环的代码。

```
print("欢迎使用声音到光检测器！")
while True:
    value = get_value(sound)
    if value > LOW_THRESHOLD:
        rgb = num_to_rgb(value)
        print("读取的值：{0:05} 颜色：{1}".format(value, rgb))
        rgb_chain[0] = rgb
        rgb_chain.write()
        sleep(1)
        continue
    rgb_chain[0] = (0, 0, 0)
    sleep(0.25)
    rgb_chain.write()
```

列表 10-5 执行循环

现在我们已经准备好评估代码了。我们将编写代码，在给 Pico 供电时自动执行。回想一下，我们通过将代码命名为`main.py`并将我们想要使用的库放在名为`project4`的文件夹中来做到这一点。列表 10-6 显示了项目的完整代码。

```
#
# 开始 MicroPython
#
# 第 10 章 – 声音到光检测器
#
# 此示例实现了一个声音检测器，根据声音传感器的值打开 RGB LED。我们使用 Grove 声音传感器和 Grove 可链式 RGB LED。
#
# 查尔斯·贝尔博士
#
# 导入库
from machine import ADC, Pin
from time import sleep
from project4.p9813 import P9813
# 常量
LOW_THRESHOLD = 10000   # 最小声音值的阈值 - 调整到您的环境
# 读取传感器 10 次并取平均值
def get_value(adc):
    total = 0
    for i in range (0,10):
        # 等待传感器稳定
        sleep(0.1)
        # 读取值
        value = adc.read_u16()
        total += value
    return int(total/10)
# 将范围 1-65353 映射到 1-16,777,215
def translate(x, in_min, in_max, out_min, out_max):
    return int((x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min)
# 将范围 0-0xFFFFFF 映射到(R,G,B)元组
def num_to_rgb(sensor_value):
    mapped_value = translate(sensor_value, LOW_THRESHOLD, 0xFFFF,
                             1, 0xFFFFFF)
    r = mapped_value >> 16
    g = (mapped_value >> 8) & 0x00FF
    b = (mapped_value & 0x0000FF)
    return (r,g,b)
def main():
    # 设置声音传感器
    sound = ADC(Pin(26))
    # 设置 RGB 模块
    scl = Pin(7, Pin.OUT)
    sda = Pin(6, Pin.OUT)
    rgb_chain = P9813(scl, sda, 1)
    rgb_chain[0] = (0, 0, 0) # 关闭 RGB
    rgb_chain.write()
    sleep(1)
    print("欢迎使用声音到光检测器！")
    while True:
        value = get_value(sound)
        if value > LOW_THRESHOLD:
            rgb = num_to_rgb(value)
            print("读取的值：{0:05} 颜色：{1}".format(value, rgb))
            rgb_chain[0] = rgb
            rgb_chain.write()
            sleep(1)
            continue
        rgb_chain[0] = (0, 0, 0)
        sleep(0.25)
        rgb_chain.write()
if __name__ == '__main__':
    try:
        main()
    except (KeyboardInterrupt, SystemExit) as err:
        print("\n 再见！")
        sys.exit(0)
```

列表 10-6 声音检测器代码

好的，现在我们已经准备好执行项目了。

## 执行

现在我们可以将所有代码复制到我们的 Pico 上。如果你还没有这样做，你应该在 Pico 上创建一个名为`project4`的文件夹，然后将`P9813.py`文件上传到`project4`文件夹。接下来，将`main.py`文件上传到 Pico 的根目录。

回想一下，有两种方式可以测试或执行代码。我们可以使用 Thonny 连接到 Pico 并简单地运行`main.py`脚本。或者，我们可以通过从 PC 的 USB 端口拔下 Pico 并重新插入来重启 Pico。

区别在于，如果你手动运行`main.py`文件，你将在 Thonny 底部的输出中看到调试语句。如果你不使用 Thonny 或类似的应用程序连接到 Pico，自动运行脚本可能不会显示这些语句。

一旦程序开始运行，你就可以制造一些噪音了！只需拍手或打响指，或者如果你小心的话，用笔或铅笔轻敲传感器。根据房间内的环境噪音，你可能需要调整最小声音阈值，以便 RGB 灯只在较大的噪音下点亮。当检测到大于阈值的值时，程序将调试语句写入 REPL 控制台。以下是一个输出示例：

```
欢迎使用声音到光检测器！
读取值：15371 颜色：(24, 194, 60)
读取值：14249 颜色：(19, 150, 46)
读取值：13089 颜色：(14, 61, 72)
读取值：10904 颜色：(4, 42, 204)
读取值：13457 颜色：(15, 239, 142)
读取值：14291 颜色：(19, 199, 191)
读取值：12906 颜色：(13, 101, 84)
读取值：11816 颜色：(8, 95, 9)
...
```

如果你在改变噪音的响度时没有看到 RGB 灯点亮并改变颜色，或者 REPL 控制台没有显示任何数据，请务必注意读取的声音值并相应地调整阈值。

一旦一切正常工作，你可以断开 Pico 的连接，并将其连接到 5V 电源，以便在启动时运行项目并观察颜色随声音的变化。酷！

### 进一步探索

这个项目，就像上一个项目一样，展示了在其他项目中重用技术的良好前景。声音传感器可以应用于许多问题，如果你想花时间探索一些装饰，这里有一些你可能想要考虑的：

*   尝试在房间内不同的声音，如开关门或窗户，并调整代码以检测这些声音。也许甚至为这些声音级别分配特殊的颜色。

*   在你的链中添加更多的 RGB LED，并编程代码将颜色代码发送到链中的所有 RGB LED。

*   修改代码以使用不同响度（声音）的集合颜色。如果你想显示颜色变化与声音级别，如观众的掌声，这可能很有用或很有趣。

当然，如果你想继续下一个项目，欢迎你这样做，但请花些时间探索这些潜在的装饰——这将是一个很好的实践。

## 总结

正如你所看到的，使用 Grove 模块比尝试将一组跳线连接到分线板或在一个面包板上构建电路要容易得多。在这方面，Grove 系统是一个巨大的成功。最好的是，它允许你快速组装项目的硬件，这样你就可以专注于代码。

在本章中，我们查看了一个使用 I2C 设备和模拟传感器的示例 Grove 项目。我们看到了如何将模块连接到我们的主机板以及如何调整代码以与 Pico 一起工作。这个小项目也展示了使用 Grove 模块有多容易，现在我们已经通过一个简单的示例进行了一些练习，我们准备好跳入一个更复杂的项目。

在下一章中，我们将看到另一个项目，演示如何使用更多的 Grove 模块创建一个名为 Simon Says 的经典电子游戏。是时候享受一些乐趣了！

脚注 1 2