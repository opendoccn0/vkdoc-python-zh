# 4. 基于 XBee 的传感器节点

到目前为止，在我们的传感器网络之旅中，我们已经发现了如何形成传感器网络，节点类型以及构成传感器网络的角色，并且我们花了一些时间学习关于 XBee 模块以及如何用 MicroPython 编程它们。

现在，我们来看看如何使用 XBee 模块来读取传感器数据。正如您将看到的，这可以通过两种方式之一完成：使用 XBee 的丰富原生功能来读取传感器并将数据广播到多个甚至单个节点，以及编写 MicroPython 来读取和管理传感器数据，将其传递给其他节点。我们将重点介绍第一种方法，但我们将看到两种方法的简短示例。

让我们先简要概述一下我们可以用 XBee 模块做什么。

## 如何用 XBee 托管传感器

托管传感器与 XBee 模块有两种基本方法^(³¹)。您可以配置 XBee 模块以按时间表采样传感器并发送其数据（XBee 硬件选项），或者您可以编写 MicroPython 脚本（MicroPython 选项）来完成相同的任务。这里有一个主要区别。使用 MicroPython 选项意味着您可以在传输之前对传感器数据进行一些额外的处理。这可以包括基本的错误处理、数据转换等。如果您需要在传输之前对传感器数据进行任何工作，或者您想控制连接到 XBee 模块的设备，MicroPython 是一个明显的优势。

例如，您可以将一个 LED 连接到 XBee，每当从传感器读取数据时，就将其打开。这可能有助于像射频识别 (RFID) 读取器这样的解决方案，其中在传感器上划过卡片可以解锁门。在这种情况下，您可以使用 MicroPython 触发一个发光二极管 (LED)，让用户知道锁已被解除（或锁定）。

相反，硬件选项允许您配置 XBee 以捕获传感器的原始数据，并且没有提供修改它的方法（容易）。因此，发送的数据是传感器生成的原始数据。虽然这是最佳实践之一——以原始形式存储数据——但有时您可能希望在传输之前操纵数据。我们将看到如何使用 MicroPython 选项来完成这项工作。

在两种情况下，传感器都通过输入/输出引脚直接连接到 XBee。更具体地说，您将您的传感器连接到 XBee，读取数据，并将其发送到您的网络中的一个或多个 XBee 模块。您可以通过地址将数据发送到特定模块，或者广播数据，将其发送到网络上的所有模块。

在下一节中，我们将使用相同的硬件设置，通过一个简单的环境传感器示例来展示这两种方法的示例。

## 构建 XBee 环境传感器

本例中的 XBee 环境传感器节点是一个单个 XBee 模块，它连接了一个简单的模拟温度传感器（TMP36），该传感器连接到模拟输入引脚之一，它使用模数转换器 (ADC) 将电压转换为 0-1024 范围内的数字。对于这个项目，您告诉 XBee 使用短时间间隔发送数据；但对于实际项目，您可能希望考虑使用较慢的采样率或可能使用睡眠模式，其中 XBee 睡眠一段时间，然后发送数据，然后重复。我们在本章后面配置 XBee 模块时设置采样率。现在，让我们让 XBee 更频繁地发送样本，以便您可以看到一些变化。

XBee 还有一个用于监控电池电量的非常酷的功能。您可以告诉 XBee 将当前供电电压作为数据包的一部分发送。在这种情况下，它发送提供给 XBee 的任何电压。这很有用，因为它允许您在解决方案中构建一个触发器，提醒您更换传感器节点中的电池。

如果您有一个带有烟雾探测器的家庭或公寓，您可能已经体验过类似电路的形式，即当电池电压下降时发出蜂鸣声或警报。对于我们这些家里有多个烟雾探测器的家庭来说，找到正在鸣叫的探测器可能是一种“哪里是沃尔多？”游戏！这就是为什么每当第一个探测器开始鸣叫时，我都会更换所有探测器的电池。

### 硬件设置

为了使项目易于构建，您将使用面包板作为传感器节点。使用面包板可以更容易地实验组件，一旦您完善了电路，您可以将它们移动到印刷电路板（PCB）面包板上进行半永久性安装，或者也许为您的传感器节点设计和构建自己的定制 PCB。

XBee 传感器节点的硬件包括一个面包板、一个面包板电源、一个 TMP36 温度传感器和一个 0.10mF 电容器。您还需要一个 XBee Explorer 板和一套公排针（面包板使用的 0.1 英寸间距），如 Adafruit 或 SparkFun 提供的那些。图 4-1 显示了 SparkFun 调节型探索板。调节型板稍微贵一些，但它内置了电源调节功能，所以如果您不小心连接了 5V，它不会烧毁您的 XBee。作为一个现在完全无用的 XBee（它甚至不够大，不能用作 coaster），我可以告诉你，这额外的费用是值得的。

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig1_HTML.jpg](img/313992_2_En_4_Fig1_HTML.jpg)

图 4-1

SparkFun 调节型 XBee Explorer（由 SparkFun 提供）

注意

大多数分立板在出厂时没有安装面包板排针。您必须自己焊接它们，或者让别人为您焊接。

一旦您组装了组件，就像图 4-2 所示的那样将它们插入面包板。注意，图中没有安装 XBee 模块，这样您可以清楚地看到连接。务必将面包板电源设置为 3.3V。

警告

在给传感器节点通电之前，务必仔细检查您的接线。

目前没有必要安装 XBee 模块，因为您需要先配置其设置才能与电路一起使用。您将在下一节中这样做。

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig2_HTML.jpg](img/313992_2_En_4_Fig2_HTML.jpg)

图 4-2

XBee 温度传感器节点

重要的是要注意，图中显示正电源连接到 XBee 的 1 号引脚。务必检查您的分立板引脚，以确保您连接到正确的引脚。例如，SparkFun 调节型探索板的输入电压不在 1 号引脚。

注意

面包板电源可以是任何 6V 至 12V 的电源。大多数用于为 Arduino 供电的 9V 墙式变压器都可以很好地使用。

请注意，您还从 TMP36 将数据线连接到 17 号引脚（XBee 上的模拟 3 或探索板上的 DIO3），并将地线连接到分立板的地线引脚（或探索板）。务必将 TMP36 的方向与图中所示一致。也就是说，当平面对着您时，1 号引脚在左边，应连接到输入电源，中间引脚是数据，3 号引脚应连接到地。您可以将电容器放置在任何方向，但务必将其连接到 TMP36 的 1 号和 3 号引脚。

警告

确保您的分立板电源设置为 3.3V。

面包板电源的替代方案

如果您计划制作几个用于半永久性安装的 XBee 传感器节点，您可能不想使用面包板。相反，您可能想使用 PCB 面包板，并将您的 XBee 分立板、传感器和辅助电子设备焊接到位。在这种情况下，面包板电源可能不方便。同样，如果您想降低成本，您可以使用一些零件构建一个基本的电源，该电源可以接受高达 12V 的电压，并将电源调节到 3.3V。

您需要的只是一个小小的想象力和一些电线，就可以将电路转移到 PCB 面包板上。注意电容器的方向——保持白色条带在负极！

现在我们已经设置了硬件部分，让我们看看如何使用前面描述的每种方法启用 XBee 上的传感器。

对于每个选项，我们将使用 XCTU 应用程序测试传感器节点，以观察数据。这将使我们能够在不设置完整传感器网络的情况下测试读取传感器。实际上，建议您以类似的方式测试每个传感器节点。一旦所有节点都通过单个连接工作，您就可以开始将它们连接到一个更大的网络中。这将为您节省大量时间和挫折。

我们将从 XBee 硬件选项开始。

### XBee 硬件选项

在本节中，我们将使用 XBee 模块的硬件配置选项来从 TMP36 传感器读取温度数据，并将其传递到网络上的另一个 XBee 模块。我们将使用 ZigBee 网络来简化问题。更具体地说，我们不会使用目标地址（DH 和 DL 代码）来设置目标节点。这将允许作为传感器节点的 XBee 广播数据使用数据样本包。

我们需要一个 XBee 模块来读取传感器，另一个来接收数据。为了使示例简单且易于设置，我们将使用 XBee 系列 2 模块。您可以使用您在第二章中使用的模块作为传感器节点，前提是您不使用协调器，并且清除目标地址（DH 和 DL）。您将使用配置为协调器的 XBee 模块来测试 XBee 传感器节点。下一节详细说明了您需要做出的所有设置。

#### 配置 XBee 传感器节点

您用作 XBee 传感器节点的 XBee 模块是端设备或带有 API 固件的路由器。您使用 XCTU 应用程序通过 USB 适配器连接到 XBee。回想一下，我们必须使用 USB 闪存盘连接 XBee，然后打开 XCTU，添加模块（或搜索所有模块）。一旦找到模块，打开*配置模式*选项卡。从那里，我们将设置几个设置以启用 XBee 读取传感器。如果您尚未上传路由器或端设备固件，您应该首先这样做。

在这种情况下，您希望 XBee 模块每 15 秒（15,000 毫秒）发送一次数据，读取模拟线 3（数字 I/O 3 或 `DIO3`）上的数据，并包括参考电压。因此，在 XCTU 应用程序中，您想要更改相应的设置。表 4-1 显示了您需要更改的设置。使用搜索框中显示的代码快速查找每个设置。回想一下，所有值都以十六进制形式输入，并且您可以在 XCTU 中通过搜索代码然后选择值或将其输入到该设置的文本框中更改值。按照所示更改设置，然后单击*写入*以将设置保存到 XBee 模块。

表 4-1

XBee 传感器节点选项和值

| 代码 | 设置名称 | 描述 | 值 |
| --- | --- | --- | --- |
| `D3` | `AD3/DIO3` | 触发模拟或数字数据记录 | 2—ADC |
| `ID` | `PAN ID` | 网络 ID | 8088 |
| `IR` | `I/O 采样率` | 发送数据等待时间 | 3A98—15,000ms |
| `NI` | `节点标识符` | 节点名称 | 传感器节点 |
| `V+` | `供电电压阈值` | 供电电压 | FFFF（始终发送） |

#### 配置协调器

接下来，移除 XBee 传感器节点并将其插入到面包板上的探索器中。确保您已加载协调器固件，并使用表 4-2 中的设置。

表 4-2

XBee 协调器选项和值

| 代码 | 设置名称 | 描述 | 值 |
| --- | --- | --- | --- |
| `ID` | `PAN ID` | 网络的 ID | 8088 |
| `NI` | `节点标识符` | 节点的名称 | 协调器 |

现在我们已准备好测试我们的传感器节点。

#### 测试 XBee 传感器节点

要测试 XBee 传感器节点，您需要使用安装了 API 固件的 XBee 协调器，并将其连接到连接到您的 PC 的 USB 适配器。首先这样做，以便在您启动 XBee 传感器节点时，协调器可以启动并运行。将其插入您的计算机，并打开 XCTU 应用程序。使用 XCTU 发现 XBee 模块，然后打开一个终端。参见第 2 章了解如何操作的说明。

接下来，将电源连接到您的 XBee 传感器节点。XBee 连接到协调器并加入网络需要一些时间。一旦连接，您将开始看到协调器接收数据，如图 4-3 所示。

提示

网络的建立可能需要一些时间。如果您在协调器上没有看到数据样本，请关闭传感器节点并重新启动。如果您仍然看不到任何数据，请仔细检查您的设置，确保两个节点位于相同的网络 `PAN ID`。

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig3_HTML.jpg](img/313992_2_En_4_Fig3_HTML.jpg)

图 4-3

串行监视器输出

您应该看到一个或多个*IO 数据样本接收 RX 指示器*数据包。注意图像中第一行以 `7E` (十六进制) 开头。这是数据包开始分隔符。您应该看到右侧的数据，如下所示。这是一系列十六进制值。

```
7E 00 14 92 00 13 A2 00 40 A0 D4 5C FC F1 01 01 00 00 88 02 41 0A BC 28
```

所有 ZigBee 数据包都有特定的格式或布局。表 4-3 显示了*IO 数据样本 RX 指示器*数据包的布局。

表 4-3

IO 数据样本 Rx 指示器数据包

| 值 | 字段名称 | 备注 |
| --- | --- | --- |
| `7E` | 开始分隔符 |   |
| `00 14` | 数据包长度 | 20 字节到校验和 |
| `92` | 帧类型 | I/O 数据样本 Rx 指示器 |
| `00 13 A2 00 40 A0 D4 5C` | 64 位地址 | XBee 传感器节点的地址 |
| `FC F1` | 16 位地址 |   |
| `01` | 选项 |   |
| `01` | 样本数量 | 1 个数据样本 |
| `00 00` | 数字掩码 | 有数据的数字引脚 |
| `88` | 模拟掩码 | 有数据的模拟引脚 |
| `02 41` | 样本 | 传感器温度 |
| `0A BC` | 供电电压 |   |
| `28` | 校验和 |   |

此数据包表示从 XBee 传感器节点发送的数据。在这种情况下，您将 XBee 设置为每 15 秒从模拟引脚 3（数字 IO 3）发送任何值。您还设置了发送供电电压值的选项。注意模拟掩码的值：十六进制的值 `88` 转换为二进制的`1000 1000`。字节的第一部分是一个指示供电电压也包含在数据包中的指示器。字节的第二部分指示 `AD3/DIO3`（引脚 3）是样本的来源。如果您正在采样多个传感器，掩码将设置数据引脚的位或`0001`用于引脚 0，`0010`用于引脚 1，`0100`用于引脚 2。

从表中，您可以看到确实有一个值为`02 41`（十六进制，577 十进制）的数据样本。该值是 577，因为这是从传感器读取的毫伏电压。要计算温度，您必须使用以下公式：

```
temp =  ((sample * 1200/1024) - 500)/10
```

因此，您有`((577 * 1200/1024)-500)/10 = 17.61`摄氏度。供电电压的公式类似：

```
voltage = (sample * 1200/1024)/1000
```

在这里，您将读取的数据转换为伏特而不是毫伏。因此，数据包包含`0A BC`（十六进制，2748），读取的电压是 3.22 伏。如果您从电池为 XBee 传感器供电，您可以使用此值来确定何时更换或充电电池。

花点时间研究示例中的其他样本并检查读取的温度数据样本。如果您非常小心，您可以将手指放在 TMP36 上并观察温度变化（它应该在额外的几个样本后开始增加）。一旦您确信您的 XBee 传感器节点正在发送类似的数据，您就可以得出结论，传感器节点正在正常工作。

接下来，让我们看看 MicroPython 选项。

### MicroPython 选项

在本节中，我们将使用 XBee 模块上的 MicroPython 脚本从 TMP36 传感器读取温度数据并将其传递到网络上的另一个 XBee 模块。我们将使用 ZigBee 网络来简化问题。更具体地说，我们将提供目标地址（`DH` 和 `DL` 代码）以将数据发送到特定的节点。

我们需要一个 XBee 模块来读取传感器，另一个来接收数据。在本例中，我们必须使用 XBee 系列 3 模块作为传感器节点，但我们可以使用上一例中的相同协调器。如果您在第二章 2 中使用了其中一个模块作为传感器节点，只要您不使用协调器并清除目标地址（`DH` 和 `DL`），您就可以使用它。您将使用配置为协调器的 XBee 模块来测试 XBee 传感器节点。下一节将详细介绍您需要做出的所有设置。

#### 配置 XBee 传感器节点

您用作 XBee 传感器节点的 XBee 模块是端设备或具有配置为运行 MicroPython 的 API 固件的路由器。再次使用 XCTU 应用程序通过 USB 适配器连接到 XBee。

回想一下，我们将把 XBee 模块放入 MicroPython 模式。虽然我们仍然会使用 ZigBee 网络，但我们将设置模块以连接到（加入）网络。因此，我们需要一个协调器。幸运的是，我们可以使用上一节中的相同协调器。

表 4-4 显示了您需要更改的设置。回想一下，所有值都以十六进制形式输入，并且您可以在 XCTU 中通过搜索代码然后选择值或将其输入到该设置的文本框中来更改值。按所示更改设置，然后单击*写入*以将设置保存到 XBee 模块。

表 4-4

XBee 传感器节点选项和值

| 代码 | 设置名称 | 描述 | 值 |
| --- | --- | --- | --- |
| `AP` | `API 启用` | 设置 API 模式 | 4—MicroPython |
| `BD` | `UART 波特率` | 串行连接速度 | 115200 |
| `CE` | `设备角色` | ZigBee 网络中的角色 | 0—加入网络 |
| `D3` | `AD3/DIO3` | 触发模拟或数字数据记录 | 2—ADC |
| `ID` | `PAN ID` | 网络的 ID | 8088 |
| `NI` | `节点标识符` | 节点的名称 | Python TMP36 |
| `PS` | `MicroPython 自动启动` | 自动启动 REPL | 1—启用 |

#### 编程传感器节点

首先，对传感器节点进行配置更改，然后将它们写入（保存）到模块中。回顾第 2 章，我们可以交互式地编写我们的 MicroPython 脚本并将其保存到文件中，或者将其写入文件并上传到模块中。在本例中，我们将看到交互式模式。

接下来，我们将通过从菜单中选择它来打开 MicroPython 终端，如图 4-4 所示。

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig4_HTML.jpg](img/313992_2_En_4_Fig4_HTML.jpg)

图 4-4

打开 MicroPython 终端

一旦打开`MicroPython`终端，按`Enter`几次以获取响应。你应该看到提示符`>>>`。如果你正在重用之前项目中加载了MicroPython脚本的XBee模块，其中`main.py`脚本被复制或使用REPL控制台的交互式模式覆盖，你可能需要按`Ctrl+C`来停止`main.py`脚本。

接下来，我们将输入图4-1中显示的代码。你可以下载本书的源代码，打开名为`listing4-1.py`的示例文件，并在交互式文件模式下复制并粘贴代码。如果你想省略注释行，也可以。此外，请记住，你必须按`Ctrl+C`来中断你之前加载的MicroPython脚本。然后，你可以使用`Ctrl+F`将终端置于文件模式。

```python
#
# Beginning Sensor Networks 2nd Edition
#
# XBee 传感器节点示例：读取 TMP36 温度传感器。
#
# Charles Bell 博士
#
from machine import ADC
from time import sleep
import xbee
# 目标地址以发送数据
TARGET_64BIT_ADDR = b'\x00\x13\xA2\x00\x40\x8C\xCD\x0F'
wait_time = 15 # 测量之间的秒数
cycles = 10 # 重复次数
for x in range(cycles):
    # 读取温度值并打印到调试
    temp_pin = ADC("D3")
    temp_raw = temp_pin.read()
    print("原始引脚读取：%d" % temp_raw)
    # 将温度转换为正确的单位
    temp_c = ((float(temp_raw) * (1200.0/4096.0)) - 500.0) / 10.0
    print("温度：%.2f 摄氏度" % temp_c)
    temp_f = (temp_c * 9.0 / 5.0) + 32.0
    print("温度：%.2f 华氏度" % temp_f)
    # 向协调器发送数据
    message = "raw: %d, C: %.2f, F: %.2f" % (temp_raw, temp_c, temp_f)
    print("发送：%s" % message)
    try:
        xbee.transmit(TARGET_64BIT_ADDR, message)
        print("数据发送成功")
    except Exception as e:
        print("传输失败：%s" % str(e))
    # 周期之间等待
    sleep(wait_time)
```

图4-2显示了复制并粘贴上述代码（不带注释）的交互会话。注意，在末尾，我们使用了`Ctrl+D`将文件保存到`main.py`，并按`Y`确认。

提示

如果你在复制整个文件时遇到问题，请尝试逐行复制。这可能发生如果你省略了空白行，这会触发REPL控制台关闭代码块并执行代码。

```
flash 编译模式；Ctrl-C 取消，Ctrl-D 完成
1^^^ from machine import ADC
2^^^ from time import sleep
3^^^ import xbee
4^^^
5^^^ # 目标地址以发送数据
6^^^ TARGET_64BIT_ADDR = b'\x00\x13\xA2\x00\x40\x8C\xCD\x0F'
7^^^ wait_time = 15 # 测量之间的秒数
8^^^ cycles = 10 # 重复次数
9^^^
10^^^ for x in range(cycles):
11^^^     # 读取温度值并打印到调试
12^^^     temp_pin = ADC("D3")
13^^^     temp_raw = temp_pin.read()
14^^^     print("原始引脚读取：%d" % temp_raw)
15^^^
16^^^     # 将温度转换为正确的单位
17^^^     temp_c = ((float(temp_raw) * (1200.0/4096.0)) - 500.0) / 10.0
18^^^     print("温度：%.2f 摄氏度" % temp_c)
19^^^     temp_f = (temp_c * 9.0 / 5.0) + 32.0
20^^^     print("温度：%.2f 华氏度" % temp_f)
21^^^
22^^^     # 向协调器发送数据
23^^^     message = "raw: %d, C: %.2f, F: %.2f" % (temp_raw, temp_c, temp_f)
24^^^     print("发送：%s" % message)
25^^^     try:
26^^^         xbee.transmit(TARGET_64BIT_ADDR, message)
27^^^         print("数据发送成功")
28^^^     except Exception as e:
29^^^         print("传输失败：%s" % str(e))
30^^^
31^^^     # 周期之间等待
32^^^     sleep(wait_time)
33^^^
Erasing /flash/main.mpy...
Compiling 1008 bytes of code...
Saved compiled code to /flash/main.mpy (619 bytes).
Automatically run this code at startup [Y/n]? Y
Stored code will run at startup.
```

保存文件后，我们可以通过按`Ctrl+R`来运行文件，如图4-3所示。然而，请记住，我们正在使用REPL控制台，它将交互式地执行代码。由于我们尚未连接TMP36传感器，当代码执行时，你可能会看到一些虚假的值。让它运行几轮，然后按`Ctrl+C`来停止执行。

```
MicroPython v1.11-1290-g9da1b0c on 2019-11-14; XBee3 Zigbee with EFR32MG
Type "help()" for more information.
Press CTRL-R in the REPL to run the code at any time.
Try running it with CTRL+R. Interrupt with CTRL+C.
Loading /flash/main.mpy...
Running bytecode...
原始引脚读取：4095
温度：69.97 摄氏度
温度：157.95 华氏度
发送：raw: 4095, C: 69.97, F: 157.95
数据发送成功
原始引脚读取：4095
温度：69.97 摄氏度
温度：157.95 华氏度
发送：raw: 4095, C: 69.97, F: 157.95
数据发送成功
原始引脚读取：4095
温度：69.97 摄氏度
温度：157.95 华氏度
发送：raw: 4095, C: 69.97, F: 157.95
数据发送成功
Traceback (most recent call last):
  File "", line 32, in <module>
KeyboardInterrupt:
>>>
```

现在，让我们回到代码，注意从原始输入计算摄氏值的公式，如下所示，以清晰起见。你可能注意到公式使用了一个不同的最大读取值（4096而不是1024）。这是因为MicroPython返回一个0-4095的范围，因此我们必须在公式中考虑这一点。

```python
temp_raw = temp_pin.read()
print("原始引脚读取：%d" % temp_raw)
# 将温度转换为正确的单位
temp_c = ((float(temp_raw) * (1200.0/4096.0)) - 500.0) / 10.0
```

一旦你确信这个公式是正确的，你可以关闭`MicroPython`终端，从XCTU断开XBee的连接，并移除USB探索器。然后，将XBee模块移动到之前设置的面包板上。

你不需要打开电路的电源，但如果你已经配置了协调器或正在使用之前的示例，你可以跳过以下部分并打开电路的电源。

#### 配置协调器

接下来，移除XBee传感器节点并将其插入到面包板上的探索器中。如果你正在重用上一节的协调器，则不需要进行更改。如果你正在使用新的XBee模块或来自其他项目的模块，请确保已加载协调器固件，并使用表4-5中的设置。

表4-5

XBee协调器选项和值

| 代码 | 设置名称 | 描述 | 值 |
| --- | --- | --- | --- |
| ID | PAN ID | 网络的ID | 8088 |
| NI | 节点标识符 | 节点的名称 | 协调器 |

一旦设置写入并且传感器节点通电，请查看网络以确保您的模块正在连接。图 4-5 显示了您应该看到的一个示例。记住，您可以从主窗口中选择协调器，打开网络视图，然后点击*扫描*。

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig5_HTML.jpg](img/313992_2_En_4_Fig5_HTML.jpg)

图 4-5

检查网络

提示

始终检查您的 ZigBee 网络以确保模块已正确连接。如果您看不到您期望的模块，请仔细检查所有设置并重新扫描网络。

现在我们已准备好测试我们的传感器节点。

#### 测试 XBee 传感器节点

要测试 XBee 传感器节点，您需要使用安装了 API 固件的 XBee 协调器，该固件安装在连接到您的 PC 的 USB 适配器上。首先这样做，以便在您启动 XBee 传感器节点时协调器可以正常运行。将其插入您的计算机，并打开 XCTU 应用程序。使用 XCTU 发现 XBee 模块，然后打开终端。有关如何操作的说明，请参阅第 2 章。

接下来，将电源连接到您的 XBee 传感器节点。XBee 连接到协调器并加入网络需要一段时间。一旦连接，您将开始看到协调器接收数据，如图 4-6 所示。

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig6_HTML.jpg](img/313992_2_En_4_Fig6_HTML.jpg)

图 4-6

串行监视器输出

您应该看到一个或多个*显式接收指示器*数据包。我们得到这个数据包而不是广播，因为我们通过地址直接向协调器发送数据包。注意在图像中，第一行以`7E`（十六进制）开始。这是数据包开始分隔符。您应该看到以下类似的数据。这是一系列十六进制值。

```
7E 00 2F 91 00 13 A2 00 41 92 DB A4 94 CC E8 E8 00 11 C1 05 01 72 61 77 3A 20 32 32 37 30 2C 20 43 3A 20 31 36 2E 35 30 2C 20 46 3A 20 36 31 2E 37 31 24
```

您可能想知道我们发送的消息在哪里。它在那里，但在十六进制输出中很难看到。它出现在消息的末尾。以下是从示例中显示的消息。

```
72 61 77 3A 20 32 32 37 30 2C 20 43 3A 20 31 36 2E 35 30 2C 20 46 3A 20 36 31 2E 37 31
```

如果您将这些十六进制值转换为美国信息交换标准代码（ASCII），^(³³) 您将看到消息。使用 ASCII 表进行一些繁琐的查找将揭示以下 29 个十六进制值表示为以下 ASCII 如下。不错，对吧？

```
raw: 2270, C: 16.50, F: 61.71
```

现在，让我们更仔细地查看数据包。所有 ZigBee 数据包都有特定的格式或布局。表 4-6 显示了*显式接收指示器*数据包的布局。

表 4-6

显式接收指示器数据包

| 值 | 字段名称 | 备注 |
| --- | --- | --- |
| `7E` | 开始分隔符 |   |
| `00 2F` | 数据包长度 | 47 字节到校验和 |
| `91` | 帧类型 | 显式接收指示器 |
| `00 13 A2 00 41 92 DB A4` | 64 位地址 | XBee 传感器节点的地址 |
| `94 CC` | 16 位地址 |   |
| `E8` | 源端点 |   |
| `E8` | 目标端点 |   |
| `00 11` | 集群 ID |   |
| `C1 05` | 配置文件 ID |   |
| `01` | 接收选项 | 0x01—数据包已确认 |
| `0A BC` | 供电电压 |   |
| `N 字节` | 接收数据 | 示例：29 |
| `N+1 字节` | 校验和 | 示例：0x24 |

此数据包表示从 XBee 传感器节点发送的数据。在这种情况下，您将 XBee 设置为每 15 秒从模拟引脚 3（数字 IO 3）发送任何值，共发送 10 次循环.^(³⁴)

花点时间研究示例中的其他样本并检查温度读取的数据样本。如果您非常仔细，可以将手指放在 TMP36 上并观察温度变化（应该在额外的 1 到 2 个样本后开始增加）。一旦您确信您的 XBee 传感器节点正在发送类似的数据，您就可以得出结论，传感器节点正在正常工作。

接下来，我们将查看使用不同形式的传感器完成此项目的示例。

## 示例：使用 XBee 模块收集数据

在这个示例中，我们将通过切换到更简单（但稍微昂贵一些）的选项来连接传感器到 XBee 模块来提高配置。我们还将看到一种不同的传感器形式，它使用不同的接口进行通信。

我们将使用 XBee Grove 开发板来托管我们的 XBee 模块，如图 4-7 所示。XBee Grove 开发板有几个连接器，以及六个 Grove 连接器、用户*可控制*按钮和 LED，等等。有关该板的所有详细信息，请参阅指南[`www.digi.com/resources/documentation/Digidocs/90001457-13/`](http://www.digi.com/resources/documentation/Digidocs/90001457-13/)。

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig7_HTML.jpg](img/313992_2_En_4_Fig7_HTML.jpg)

图 4-7

XBee Grove 开发板

Grove 是由 Seeed Studio（seeedstudio.com）制作的硬件原型设计标准，旨在通过简单的四线连接简化设备之间的连接。您可以在创建项目时快速找到各种传感器和输出组件。有关 Grove 系统的更多信息，请参阅 Seeed Studio 的维基百科[`wiki.seeedstudio.com/Grove_System/`](http://wiki.seeedstudio.com/Grove_System/)。

我们将使用的传感器是 BMP280 温度/湿度传感器。您可以在 Adafruit（adafruit.com）或 SparkFun（sparkfun.com）找到此传感器。图 4-8 显示了 Adafruit 的 BMP280 模块。您可以在[`www.adafruit.com/product/2651`](http://www.adafruit.com/product/2651)购买一个。还有一个 BMP280 的 Grove 模块[`wiki.seeedstudio.com/Grove-Barometer_Sensor-BMP280/`](http://wiki.seeedstudio.com/Grove-Barometer_Sensor-BMP280/)，但它更难找到，因为它是一个较旧的模块。

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig8_HTML.jpg](img/313992_2_En_4_Fig8_HTML.jpg)

图 4-8

BMP280 开发板

此传感器使用 7 位寻址的内部集成电路（I2C）接口^(³⁵)。这需要四个连接：电源、地、时钟（SCL）和数据（SDA）。由于您可以将多个传感器连接到同一 I2C 总线上，因此每个传感器都有自己的地址，这样您就可以“与”您想要的传感器“交谈”。不幸的是，每个 I2C 传感器（设备）都有自己的通信协议，因此与模块通信以获取数据需要特殊的库（称为驱动程序）来使用传感器。幸运的是，有一个 MicroPython I2C 驱动程序适用于 BMP280。我们将下载它并将其复制到我们的 XBee 模块。然而，由于它是为与 XBee MicroPython 略有不同的 MicroPython 版本编写的，因此我们需要进行一些小的修改。

虽然这个示例简短，并且只显示了使它工作所需的最小内容，但我们将在下一章中了解更多关于 I2C 接口的知识。

让我们从为 XBee 传感器节点配置硬件开始。

### 硬件设置

为这个项目设置硬件比之前的示例要简单。你只需要一根 Grove 到公母跳线或（4）根公对公跳线，XBee Grove 开发板，以及 BMP280 模块。如果你的 BMP280 模块没有焊接引脚，你可能需要自己焊接或者找人帮你焊接。

要将传感器连接到板上，我们将只使用 BMP280 的四个连接。Adafruit 的模块支持 I2C 和 x（SPI）接口，所以我们只需要 I2C 的接口。这些在板上标记如下：3V0（3V 电源）、GND（地）、SDK（开发板上的 SCL）、SDI（开发板上的 SDA）。我们可以使用 Grove PWM 连接器供电和接地，但必须使用 Grove D10 连接器用于 I2C 接口。以下是一些连接选项。现在就开始连接吧。此时不要插入 XBee 模块或连接板到你的电脑。

#### 使用跳线连接 BMP280

如果你想使用单独的跳线，你应该使用两个 Grove 连接器：第一个用于 SCL 和 SDA 连接，另一个用于电源。这是因为跳线比 Grove 连接器上的引脚稍大。

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig9_HTML.jpg](img/313992_2_En_4_Fig9_HTML.jpg)

图 4-9 使用跳线连接 BMP280 开关板

#### 使用 Grove 开关线连接 BMP280

Seeed Studio 的 Grove 开关线是跳线的优秀替代品。这些线的一端有 Grove 连接器，另一端每根线都有公连接器，非常适合连接像本例中的 BMP280 这样的开关板。有关更多详细信息，请参阅[www.seeedstudio.com/Grove-4-pin-Female-Jumper-to-Grove-4-pin-Conversion-Cable-5-PCs-per-Pack.html](http://www.seeedstudio.com/Grove-4-pin-Female-Jumper-to-Grove-4-pin-Conversion-Cable-5-PCs-per-Pack.html)。与 Grove BMP280 模块一样，这些电缆也难以找到。它们还制作 Grove 到公电缆。请参阅[www.seeedstudio.com/Grove-4-pin-Male-Jumper-to-Grove-4-pin-Conversion-Cable-5-PCs-per-Pack.html](http://www.seeedstudio.com/Grove-4-pin-Male-Jumper-to-Grove-4-pin-Conversion-Cable-5-PCs-per-Pack.html)。

图 4-10 展示了如何使用 Grove 到跳线电缆进行连接。

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig10_HTML.jpg](img/313992_2_En_4_Fig10_HTML.jpg)

图 4-10 使用 Grove 到跳线电缆连接 BMP280 开关板

#### Grove BMP280 模块连接

如果你购买了 BMP280 Grove 模块，你只需要将模块通过 Grove 电缆连接到板上，如图 4-11 所示。

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig11_HTML.jpg](img/313992_2_En_4_Fig11_HTML.jpg)

图 4-11 连接 BMP280 Grove 模块

接下来，让我们配置 XBee 传感器节点。

### 配置 XBee 传感器节点

你用作 XBee 传感器节点的 XBee 模块可以是端设备或配置了 API 固件的网关，用于运行 MicroPython。再次使用 XCTU 应用程序连接到 XBee。在这种情况下，我们将使用 XBee Grove 开发板。

只需将你的 XBee 模块连接到板上，然后使用提供的 micro-USB 电缆将板连接到你的电脑。这将像我们在其他项目中使用的 USB 探索器一样工作。如果你正在重用之前用作传感器节点的 XBee 模块，许多设置将保持不变，除了数字 IO 引脚设置（`D1`）。

表 4-7 展示了你需要更改的设置。回想一下，所有值都以十六进制形式输入，你可以在 XCTU 中通过搜索代码然后选择值或将其输入到该设置的文本框中更改值。按照所示更改设置，然后点击 *Write* 将设置保存到 XBee 模块。

表 4-7 XBee 传感器节点选项和值

| 代码 | 设置名称 | 描述 | 值 |
| --- | --- | --- | --- |
| `AP` | API 启用 | 设置 API 模式 | 4—MicroPython |
| `BD` | UART 波特率 | 串行连接速度 | 115200 |
| `CE` | 设备角色 | ZigBee 网络中的角色 | 0—加入网络 |
| `D1` | DIO1 | 数字数据读写 | 6—I2C SCL |
| `ID` | PAN ID | 网络 ID | 8088 |
| `NI` | 节点标识符 | 节点名称 | Python BMP280 |
| `PS` | MicroPython 自动启动 | 自动启动 REPL | 1—启用 |

### 编程传感器节点

进行传感器节点的配置更改，并将它们写入（保存）到模块中。回想一下第 2 章，我们可以交互式地编写我们的 MicroPython 脚本并将其保存到文件中，或者将其写入文件并上传到模块中。在本例中，我们将看到文件复制模式。

在这种情况下，我们需要将 BMP280 I2C 库复制到 XBee 模块的 `lib` 文件夹中，并将我们的 MicroPython 脚本复制到 XBee 模块中，将其重命名为 `main.py`。与其盲目复制文件直接进入项目，不如让我们学习如何使用 BMP280 库来使用自定义 MicroPython 库。

当你想要使用 I2C 传感器或设备时，你需要为其拥有 MicroPython 驱动库。回想一下，这是因为每个设备都有自己的协议，需要写入某些值到特定的字节或字节来触发或设置某些选项，然后使用另一个地址读取数据。听起来很复杂吗？确实如此。幸运的是，有人为我们做了所有的工作。

使用你的浏览器并导航到[`github.com/dafvid/micropython-bmp280/`](https://github.com/dafvid/micropython-bmp280/)。这个库是由 David Wahlund 编写的，是编写 MicroPython 中 I2C 驱动器的优秀示例。如果你想为另一个 I2C 设备编写自己的驱动器，这段代码是一个非常好的模板。

要下载驱动器，点击 *Clone or download* 按钮，并将 Zip 文件保存到你的电脑上。下载完成后，打开 Zip 库并提取文件。你需要找到 `bmp280.py` 文件。我们将在修改后将其复制到我们的 XBee 模块中。

提示：本书源代码下载中提供了一个模块的修改版本。

简而言之，我们必须在文件顶部添加一个新的导入并注释掉一些构造函数中的几行。这些修改将允许代码在 XBee 模块上运行。我们还需要删除模块中的一些方法，因为代码大小对于 XBee 来说有点太大。

注意：如果你发现其他模块你想与你的 XBee 一起使用并遇到内存错误，你可能需要减小模块的大小。你可以通过删除不需要的方法、常量和类似功能来实现。请小心只删除你不需要（并且不是剩余方法所需）的东西。

打开下载的文件，并在文件顶部添加以下行：

```python
from micropython import const
```

接下来，找到以下行并注释掉（在行首放置一个 `#`）。你将在构造函数中找到这两行。如果你忘记删除这些行，可能会遇到无效的 I2C 操作或内存错误：

```python
self._bmp_i2c.start()
self.use_case(BMP280_CASE_HANDHELD_DYN)
```

最后，为了减小模块的大小，删除 `pressure()` 方法之后的所有方法，然后保存文件。列表 4-4 展示了生成的代码。你的编辑应该非常相似（允许作者对模块进行一些小的改进）。

提示：本书源代码还包括一个差异文件（`bmp280.diff`），如果你熟悉 *diff* 和 *patch*，你可以将其应用于代码。

```
from micropython import const
from ustruct import unpack as unp

# 作者 David Stenwall Wahlund (david at dafnet.se)

# 电源模式
`BMP280_POWER_FORCED` = const(1)
`BMP280_POWER_NORMAL` = const(3)
`BMP280_SPI3W_ON` = const(1)
`BMP280_SPI3W_OFF` = const(0)
`BMP280_TEMP_OS_SKIP` = const(0)
`BMP280_TEMP_OS_1` = const(1)
`BMP280_TEMP_OS_2` = const(2)
`BMP280_TEMP_OS_4` = const(3)
`BMP280_TEMP_OS_8` = const(4)
`BMP280_TEMP_OS_16` = const(5)
`BMP280_PRES_OS_SKIP` = const(0)
`BMP280_PRES_OS_1` = const(1)
`BMP280_PRES_OS_2` = const(2)
`BMP280_PRES_OS_4` = const(3)
`BMP280_PRES_OS_8` = const(4)
`BMP280_PRES_OS_16` = const(5)

# 待机设置（毫秒）
`BMP280_STANDBY_0_5` = const(0)
`BMP280_STANDBY_62_5` = const(1)
`BMP280_STANDBY_125` = const(2)
`BMP280_STANDBY_250` = const(3)
`BMP280_STANDBY_500` = const(4)
`BMP280_STANDBY_1000` = const(5)
`BMP280_STANDBY_2000` = const(6)
`BMP280_STANDBY_4000` = const(7)

# IIR 滤波器设置
`BMP280_IIR_FILTER_OFF` = const(0)
`BMP280_IIR_FILTER_2` = const(1)
`BMP280_IIR_FILTER_4` = const(2)
`BMP280_IIR_FILTER_8` = const(3)
`BMP280_IIR_FILTER_16` = const(4)

# 过采样设置
`BMP280_OS_ULTRALOW` = const(0)
`BMP280_OS_LOW` = const(1)
`BMP280_OS_STANDARD` = const(2)
`BMP280_OS_HIGH` = const(3)
`BMP280_OS_ULTRAHIGH` = const(4)

# 过采样矩阵
# (压力过采样，温度过采样，采样时间（毫秒）)
`_BMP280_OS_MATRIX` = [
    [`BMP280_PRES_OS_1`, `BMP280_TEMP_OS_1`, 7],
    [`BMP280_PRES_OS_2`, `BMP280_TEMP_OS_1`, 9],
    [`BMP280_PRES_OS_4`, `BMP280_TEMP_OS_1`, 14],
    [`BMP280_PRES_OS_8`, `BMP280_TEMP_OS_1`, 23],
    [`BMP280_PRES_OS_16`, `BMP280_TEMP_OS_2`, 44]
]

# 用例
`BMP280_CASE_HANDHELD_LOW` = const(0)
`BMP280_CASE_HANDHELD_DYN` = const(1)
`BMP280_CASE_WEATHER` = const(2)
`BMP280_CASE_FLOOR` = const(3)
`BMP280_CASE_DROP` = const(4)
`BMP280_CASE_INDOOR` = const(5)

`_BMP280_CASE_MATRIX` = [
    [`BMP280_POWER_NORMAL`, `BMP280_OS_ULTRAHIGH`, `BMP280_IIR_FILTER_4`, `BMP280_STANDBY_62_5`],
    [`BMP280_POWER_NORMAL`, `BMP280_OS_STANDARD`, `BMP280_IIR_FILTER_16`, `BMP280_STANDBY_0_5`],
    [`BMP280_POWER_FORCED`, `BMP280_OS_ULTRALOW`, `BMP280_IIR_FILTER_OFF`, `BMP280_STANDBY_0_5`],
    [`BMP280_POWER_NORMAL`, `BMP280_OS_STANDARD`, `BMP280_IIR_FILTER_4`, `BMP280_STANDBY_125`],
    [`BMP280_POWER_NORMAL`, `BMP280_OS_LOW`, `BMP280_IIR_FILTER_OFF`, `BMP280_STANDBY_0_5`],
    [`BMP280_POWER_NORMAL`, `BMP280_OS_ULTRAHIGH`, `BMP280_IIR_FILTER_16`, `BMP280_STANDBY_0_5`]
]

`_BMP280_REGISTER_ID` = const(0xD0)
`_BMP280_REGISTER_RESET` = const(0xE0)
`_BMP280_REGISTER_STATUS` = const(0xF3)
`_BMP280_REGISTER_CONTROL` = const(0xF4)
`_BMP280_REGISTER_CONFIG` = const(0xF5)  # IIR 滤波器配置
`_BMP280_REGISTER_DATA` = const(0xF7)

class `BMP280`:
    def `__init__`(self, i2c_bus, addr=0x76):
        self._bmp_i2c = i2c_bus
        self._i2c_addr = addr
        self.chip_id = self._read(`_BMP280_REGISTER_ID`, 2)
        # 读取校准数据
        # > 4)
        self._t_raw = (d[3] > 4)
        self._t_fine = 0
        self._t = 0
        self._p = 0

    def `reset`(self):
        self._write(`_BMP280_REGISTER_RESET`, 0xB6)

    def `load_test_calibration`(self):
        self._T1 = 27504
        self._T2 = 26435
        self._T3 = -1000
        self._P1 = 36477
        self._P2 = -10685
        self._P3 = 3024
        self._P4 = 2855
        self._P5 = 140
        self._P6 = -7
        self._P7 = 15500
        self._P8 = -14600
        self._P9 = 6000

    def `load_test_data`(self):
        self._t_raw = 519888
        self._p_raw = 415148

    def `print_calibration`(self):
        print("T1: {} {}".format(self._T1, type(self._T1)))
        print("T2: {} {}".format(self._T2, type(self._T2)))
        print("T3: {} {}".format(self._T3, type(self._T3)))
        print("P1: {} {}".format(self._P1, type(self._P1)))
        print("P2: {} {}".format(self._P2, type(self._P2)))
        print("P3: {} {}".format(self._P3, type(self._P3)))
        print("P4: {} {}".format(self._P4, type(self._P4)))
        print("P5: {} {}".format(self._P5, type(self._P5)))
        print("P6: {} {}".format(self._P6, type(self._P6)))
        print("P7: {} {}".format(self._P7, type(self._P7)))
        print("P8: {} {}".format(self._P8, type(self._P8)))
        print("P9: {} {}".format(self._P9, type(self._P9)))

    def `_calc_t_fine`(self):
        # 从数据手册第 22 页
        self._gauge()
        if self._t_fine == 0:
            var1 = (((self._t_raw >> 3) - (self._T1 > 11
            var2 = (((((self._t_raw >> 4) - self._T1)
                      * ((self._t_raw >> 4)
                         - self._T1)) >> 12)
                    * self._T3) >> 14
            self._t_fine = var1 + var2

    @property
    def `temperature`(self):
        self._calc_t_fine()
        if self._t == 0:
            self._t = ((self._t_fine * 5 + 128) >> 8) / 100.
        return self._t

    @property
    def `pressure`(self):
        # 从数据手册第 22 页
        self._calc_t_fine()
        if self._p == 0:
            var1 = self._t_fine - 128000
            var2 = var1 * var1 * self._P6
            var2 = var2 + ((var1 * self._P5) > 8) + ((var1 * self._P2) > 33
            if var1 == 0:
                return 0
            p = 1048576 - self._p_raw
            p = int((((p > 13) * (p >> 13)) >> 25
            var2 = (self._P8 * p) >> 19
            p = ((p + var1 + var2) >> 8) + (self._P7 << 4)
            self._p = p / 256.0
        return self._p

Listing 4-4
修改后的 `bmp280.py` 模块
```

To copy the modified file to our XBee module, connect your XBee to your PC using the Grove Development Board and then open the `File System Manager` using the `Tools` menu as shown in Figure 4-12.

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig12_HTML.jpg](img/313992_2_En_4_Fig12_HTML.jpg)

Figure 4-12

Open the File System Manager

Once the `File System Manager` is open, you will need to connect to the XBee. If you select the XBee module in XCTU before opening the `File System Manager`, you can click the `Open` button and the manager will connect to your module. Otherwise, you can use the `Settings` button to choose the UART (serial) parameters for the XBee and then connect to it.

Use the manager to locate the `bmp280.py` file using the left side of the interface and navigate to the `lib` folder on the XBee using the right side of the interface. Then, click `bmp280.py` and drag it to the right and drop it. This will copy the file to your XBee module. The result should resemble Figure 4-13.

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig13_HTML.jpg](img/313992_2_En_4_Fig13_HTML.jpg)

Figure 4-13

Using the File System Manager to copy the BMP driver

Now, let’s test the library using a bare minimal script. We’ll use the MicroPython Terminal in interactive mode to do that. But first, click the `Close` button in the upper left and then the `Close` button in the lower right to close the manager.

Next, open the `MicroPython Terminal` from the `Tools` menu and then connect to your XBee module. Recall, you may need to press `ENTER` or `Ctrl+C` to get the `>>>` prompt. Once there, enter the following lines of code:

```
from machine import I2C
from bmp280 import BMP280
bmp280 = BMP280(I2C(1, freq=100000), 0x77)
print(bmp280.temperature)
print(bmp280.pressure)
```

This code shows how to use the I2C BMP280 driver by telling the driver the sensor is on DIO 1 and use a sample frequency of 100,000 and the I2C address of `0x77` (hexadecimal). We then read the temperature, print it, and repeat for the barometric pressure. The following code shows the results you should see (values may differ):

```
>>> from machine import I2C
>>> from bmp280 import BMP280
>>> bmp280 = BMP280(I2C(1, freq=100000), 0x77)
>>> print(bmp280.temperature)
21.71
>>> print(bmp280.pressure)
102357.4
>>>
```

If you get errors such as address or `NOENV` errors, double-check your wiring connections. Sometimes the jumper wires can be a little loose. Crimp them on the development board side and the connection should improve.

Now that we have the BMP driver copied and tested, we can write the script for reading the sensor. Listing 4-5 shows the complete code. It should look very familiar as it follows the same template as the previous examples. Take a moment to examine the code to see how it works.

```
#
# 传感器网络入门 2nd 版本
#
# XBee 传感器节点示例：读取 BMP280 传感器。
# 这演示了如何使用 I2C 驱动器。

# 查尔斯·贝尔博士
#
from machine import I2C
from bmp280 import BMP280
import xbee
# BMP280 地址
BMP_ADDR = 0x77
# 目标地址发送数据
TARGET_64BIT_ADDR = b'\x00\x13\xA2\x00\x40\x8C\xCD\x0F'
wait_time = 15 # 测量之间的秒数
cycles = 10 # 重复次数
bmp280 = BMP280(I2C(1, freq=100000), BMP_ADDR)
for x in range(cycles):
# 读取温度和气压
temp_c = bmp280.temperature
pressure = bmp280.pressure
# 将温度转换为正确的单位
print("温度: %.2f 摄氏度" % temp_c)
temp_f = (temp_c * 9.0 / 5.0) + 32.0
print("温度: %.2f 华氏度" % temp_f)
print("气压: %.4f" % pressure)
# 向协调器发送数据
message = "C: %.2f, F: %.2f, B: %.4f" % (temp_c, temp_f, pressure)
print("发送: %s" % message)
try:
xbee.transmit(TARGET_64BIT_ADDR, message)
print("数据发送成功")
except Exception as e:
print("传输失败: %s" % str(e))
# 周期之间等待
sleep(wait_time)
```

Listing 4-5

读取 BMP280 传感器

如果您已从 Apress 书籍网站下载了示例代码，您可以提取此文件并将其复制到您的 PC 上。将其重命名为 `main.py`，然后使用与之前相同的方式将其复制到您的 XBee 中，使用 `文件系统管理器`。务必将其复制到 XBee 的根目录中，如图 4-14 所示。

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig14_HTML.jpg](img/313992_2_En_4_Fig14_HTML.jpg)

图 4-14

使用文件系统管理器复制 `main.py`

现在我们准备测试我们的传感器节点。

### 测试 XBee 传感器节点

要测试 XBee 传感器节点，您需要使用安装了 API 固件的 XBee 协调器，并将其连接到您的 PC 上的 USB 适配器。首先这样做，以便在您启动 XBee 传感器节点时，协调器可以启动并运行。将其插入您的计算机，并打开 `XCTU` 应用程序。使用 `XCTU` 发现 XBee 模块，然后打开一个终端。请参阅第 2 章以获取如何操作的说明。

接下来，将电源连接到您的 XBee 传感器节点。XBee 连接到协调器并加入网络需要一段时间。一旦它这样做，您将开始看到协调器接收数据，如图 4-15 所示。

![../images/313992_2_En_4_Chapter/313992_2_En_4_Fig15_HTML.jpg](img/313992_2_En_4_Fig15_HTML.jpg)

图 4-15

串行监视器输出

您应该看到一个或多个 *接收数据包* 数据包。我们得到这个数据包而不是广播，因为我们通过地址直接向协调器发送数据包。注意在图像中，第一行以 `7E`（十六进制）开始。这是数据包开始分隔符。您应该看到右侧的数据，如下所示。这是一系列十六进制值。

```
7E 00 2E 90 00 13 A2 00 41 92 DB A4 94 CC 01 43 3A 20 31 39 2E 36 39 2C 20 46 3A 20 36 37 2E 34 34 2C 20 42 3A 20 31 30 32 33 37 38 2E 32 34 39 32 58
```

您可能想知道我们发送的消息在哪里。它在那里，但在十六进制输出中很难看到。它出现在消息的末尾。以下是从示例中显示的消息：

```
43 3A 20 31 39 2E 36 39 2C 20 46 3A 20 36 37 2E 34 34 2C 20 42 3A 20 31 30 32 33 37 38 2E 32 34 39 32
```

如果您将这些十六进制值转换为 ASCII，您将看到消息如下所示：

```
C: 19.69, F: 61.44, B: 102378.2492
```

现在，让我们更仔细地看看数据包。所有 ZigBee 数据包都有特定的格式或布局。表 4-8 显示了 *接收数据包* 数据包的布局。

表 4-8

接收数据包数据包

| 值 | 字段名称 | 备注 |
| --- | --- | --- |
| `7E` | 开始分隔符 |   |
| `00 2E` | 数据包长度 | 47 字节到校验和 |
| `90` | 数据包类型 | 接收数据包指示器 |
| `00 13 A2 00 41 92 DB A4` | 64 位地址 | XBee 传感器节点的地址 |
| `94 CC` | 保留 |   |
| `01` | 选项 | 0x01 = 数据包是广播数据包 |
| `N 字节` | 接收数据 | 示例：34 |
| `N+1 字节` | 校验和 | 示例：0x58 |

花几分钟时间研究示例中的其他样本，并检查温度读取的数据样本。如果您非常小心，您可以将手指放在 `BMP280` 上并观察温度变化（它应该在两个更多样本后开始增加）。一旦您确信您的 XBee 传感器节点正在发送类似的数据，您就可以得出结论，传感器节点正在正常工作。

## 零件购物清单

您需要一些零件才能完成本章中的项目。表 4-9 列出了它们。请注意，如果不想实现最后一个示例，则可以将 Grove 零件视为可选零件。

表 4-9

所需零件

| 项目 | 供应商 | 估计成本 USD | 需要数量 |
| --- | --- | --- | --- |
| XBee-ZB (ZB) 系列 2、2.5 或 3 | [`www.sparkfun.com`](http://www.sparkfun.com) | $25.00–48.00 | 2 |
| [`www.adafruit.com`](http://www.adafruit.com) | | | |
| BMP280 开发板 | [`www.adafruit.com/product/2651`](http://www.adafruit.com/product/2651) | $9.95–14.95 | 1 |
| [`www.sparkfun.com/products/15440`](http://www.sparkfun.com/products/15440) | | | |
| BMP280 Grove 传感器（可选） | [`www.seeedstudio.com/catalogsearch/result/?q=bmp280`](http://www.seeedstudio.com/catalogsearch/result/%253Fq%253Dbmp280) | $8.95 | 1 |
| Grove 到雌性跳线（可选） | [`www.seeedstudio.com/Grove-4-pin-Female-Jumper-to-Grove-4-pin-Conversion-Cable-5-PCs-per-PAck.html`](http://www.seeedstudio.com/Grove-4-pin-Female-Jumper-to-Grove-4-pin-Conversion-Cable-5-PCs-per-PAck.html) | $3.90 | 1 |
| XBee Grove 开发板（可选） | [`www.digikey.com/products/en?mpart=76000956&v=602`](http://www.digikey.com/products/en%253Fmpart%253D76000956%2526v%253D602) | $25.00 | 1 |
| 面板（非迷你型） | [`www.sparkfun.com/products/9567`](http://www.sparkfun.com/products/9567) | $4.95 | 1 |
| 面板跳线 | [`www.sparkfun.com/products/8431`](http://www.sparkfun.com/products/8431) | $3.95 | 1 |
| XBee 探索器调节器带引脚 | [`www.sparkfun.com/products/11373`](http://www.sparkfun.com/products/11373) | $10.95 | 1 |
| TMP36 传感器 | [`www.sparkfun.com/products/10988`](http://www.sparkfun.com/products/10988) | $1.50 | 1 |
| [`www.adafruit.com/products/165`](http://www.adafruit.com/products/165) | | | |
| 0.10uF 电容 | [`www.sparkfun.com/products/8375`](http://www.sparkfun.com/products/8375) | $0.25 | 1 |

## 摘要

XBee 模块是一种经济实惠的无线数据传输方式，可以将数据从一台设备传输到另一台设备。它们还可以用来收集数据，通过连接一个或多个传感器来实现。

我们可以配置 XBee 从传感器收集原始数据并将其（广播）传输到网络中的其他节点——无需编程。或者，我们可以使用强大的 `MicroPython` 编程语言编写脚本，读取数据并对其进行格式化或计算，然后再将其发送到另一个节点。

在本章中，我们看到了两种形式的传感器托管示例。我们学习了如何使用模拟温度传感器（`TMP36`）和 I2C 数字传感器（`BMP280`）将传感器连接到 XBee 模块。

我们还简要介绍了由 Seeed Studio 提供的 Grove 原型平台。Grove 通过消除在面包板上构建电路的需要，使连接传感器变得更容易。我们将在后面的章节中了解更多关于 Grove 传感器的信息。

在下一章中，我们将探讨 Raspberry Pi，包括如何使用 Raspberry Pi 的简要教程以及如何托管传感器的示例项目。

脚注 1   2   3   4   5