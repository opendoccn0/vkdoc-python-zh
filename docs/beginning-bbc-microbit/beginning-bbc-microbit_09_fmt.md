# 9. 网络和无线电

将 `micro:bit` 连接在一起允许您交换数据并向多个 `micro:bit` 板广播。在本章中，您将学习如何使用 `micro:bit` 板构建有线和无线网络。您将能够构建基于 `micro:bit` 网络功能的广泛应用程序，例如数据记录器、遥控车辆、广告信标等。

## 构建有线网络

有线网络允许您使用电线连接两个或多个 `micro:bit` 板。然而，这种架构不支持任何寻址和分组功能。因此，此类网络更适合连接两个 `micro:bit` 板。

您需要以下物品来构建一个简单的有线网络。

*   两根鳄鱼夹

*   两个 `micro:bit` 板

*   两个电池盒

*   四节 AA 电池

按照图 9-1 所示连接两个 `micro:bit` 板。

![images/A454859_1_En_9_Fig1_HTML.jpg](img/A454859_1_En_9_Fig1_HTML.jpg)

图 9-1

连接两个 `micro:bit` 板进行网络连接

在连接之前，您必须决定您将在两个 `micro:bit` 板上使用哪些引脚进行输入和输出。

此示例使用引脚 2 进行输入，引脚 1 进行输出。这适用于两个板，因此两个板都知道如何处理每个引脚。

以下是两个 `MicroPython` 语句，您可以使用它们在引脚 1（OUT）上写入数字 1 和 0：

```
pin1.write_digital(1)  # 开启信号
pin1.write_digital(0)  # 关闭信号
```

您还可以使用此 `MicroPython` 语句读取引脚 2（IN）上的传入信号：

```
input = pin2.read_digital()  # 读取信号值（1 或 0）
```

让我们基于 `micro:bit` 有线网络构建一个基本的应用程序。假设您有两个标记为 X 和 Y 的 `micro:bit` 板，按照前面讨论的方式连接。

当您按下并保持 `micro:bit` 板 X 上的内置按钮 A 时，应在 `micro:bit` 板 Y 上显示一个图像。同样，当您按下并保持 `micro:bit` 板 Y 上的内置按钮 A 时，应在 `micro:bit` 板 X 上显示一个图像。实现非常简单，如清单 9-1 中的 `MicroPython` 代码所示。

```
from microbit import *
while True:
    if button_a.is_pressed():
        pin1.write_digital(1)
    else:
        pin1.write_digital(0)
    input = pin2.read_digital()
    if (input == 1):
        display.show(Image.HAPPY)
    else:
        display.clear()
```

Listing 9-1
基本的 `micro:bit` 网络应用程序

将代码闪存到两个 `micro:bit` 板上。根据代码，当您按下并释放按钮 A 时，它将在引脚 1 上写入数字 1；否则，引脚 1 上的值是 0 (`OUT`)。同时，它将读取引脚 2 上的传入值 (`IN`)。如果它发现传入值是 1，它将在 LED 显示器上显示一个图像。

### 缓存传入数据

缓存对于在需要时暂时存储数据以进行处理非常有用。清单 9-2 展示了如何使用 `MicroPython` 和与图 9-1 中相同的硬件设置发送数据和缓存接收数据。

根据代码，当您按下并释放内置按钮 A 时，引脚 1 上的值变为 1 (`HIGH`)。

在接收时，`micro:bit` 将引脚 2 上的所有数字 1 (`HIGH`) 状态存储在名为 `buffer` 的变量中。它忽略数字 0 (`LOW`) 状态。在任何时候，您都可以按下内置按钮 B 来查看 LED 显示器上的所有缓存的 1 (`HIGH`) 状态。

将代码闪存到两个 `micro:bit` 板上。将这些两个板标记为 X 和 Y。现在测试代码。

1.  在 `micro:bit` 板 X 上按下并释放按钮 A 五次。

2.  然后，在 `micro:bit` 板 Y 上按下并释放内置按钮 B 来查看 LED 显示器上的输出。五个 `x` 标记将在 LED 显示器上滚动，以指示五个按钮按下事件。请参阅清单 9-2。

```
from microbit import *
buffer = ''
while True:
    # 发送
    if button_a.was_pressed():
        pin1.write_digital(1)
    else:
        pin1.write_digital(0)
    # 接收
    if (pin2.read_digital() == 1):
        buffer += 'x '
    if button_b.was_pressed():
        display.scroll(buffer)
        buffer = ''
    sleep(100)
```

Listing 9-2
缓存数据

## 使用无线电

`micro:bit` 的 CPU（中央处理单元）内置了一个 2.4GHz 无线电模块，允许您使用无线电库无线发送和接收消息。使用无线电库，您可以构建广泛的应用程序，用于在 `micro:bit` 板之间交换数据。

### 打开和关闭无线电

`radio.on()` 函数允许您打开无线电模块并发送和接收消息。您可以通过简单地调用 `radio.off()` 函数来关闭无线电。清单 9-3 展示了打开 `micro:bit` 无线电五秒钟所需的 `MicroPython` 代码。

```
from microbit import *
import radio
radio.on() # 打开无线电
sleep(5000)
radio.off() # 关闭无线电
```

Listing 9-3
打开 `micro:bit` 无线电五秒钟

### 发送和接收消息

您可以使用 `radio.send()` 函数发送长达 251 字节（或每条消息 250 个字符）的消息。

发送消息类似于从广播电台广播节目。如果所有收音机都调到正确的频率，它们都可以接收到相同的节目。同样，如果微控制器板配置为接收，它们将在传输范围内接收消息。

这可以通过使用两个微控制器板来演示。列表 9-4 显示了发送消息到另一个微控制器板的 `MicroPython` 代码。该代码应保存到第一个微控制器板上。

```
from microbit import *
import radio
while True:
    radio.on() # 打开收音机
    message = "Hello,World!."
    radio.send(message)
    sleep(500)
```

微控制器板可以使用 `radio.receive()` 函数接收消息。列表 9-5 显示了应保存到第二个微控制器板的 `MicroPython` 代码，以便接收并显示消息。

```
from microbit import *
import radio
radio.on()
while True:
    incoming = radio.receive()
    if incoming is not None:
        display.show(incoming)
        # print(incoming)
    sleep(500)
```

### 配置无线电

到目前为止，您已经知道如何使用微控制器板无线电模块发送和接收消息。所有之前的示例都使用了微控制器板无线电的默认配置设置来发送和接收消息。如果您使用默认配置设置，您可以向具有默认配置的每个微控制器板发送相同的消息。您可以使用 `radio.config()` 函数配置无线电模块。

#### 选择频道

类似于收音机或电视发射机，微控制器板无线电模块可以配置为传输频率。相同的频率也会接收数据。可以使用 `channel` 关键字设置频道号，如下所示。

```
radio.config(channel=25)
```

微控制器板支持总共 101 个频道用于通用，编号为 0 到 100，默认频道设置为 7。

频道 0 的频率为 2400Mhz，每个频道具有 1Mhz 的带宽。例如，频道 1 将是 2401Mhz，频道 2 是 2402MhZ，依此类推。

#### 定义组

您可以使用 `group` 关键字将微控制器板分配到虚拟组。组允许您在相同的网络范围内创建多个微控制器板无线电项目，而不会干扰消息。请记住，您的微控制器板一次只能成为一个组的成员，并且发送的任何数据包都只能由同一组中的其他微控制器板接收。您可以使用 0 到 255 的组号。默认组号为 0。

```
radio.config(group=7)
```

#### 分配地址

将地址分配给微控制器板无线电模块允许您在硬件级别过滤传入的消息，仅保留与您设置的地址匹配的消息。您可以将地址表示为 32 位地址。默认使用的地址是 `0x75626974`。可以使用 `address` 关键字设置无线电的地址。

```
radio.config(address=0x11111111)
```

#### 传输功率

无线电模块的传输功率表示信号的强度以及它可以从源出发多远。您可以使用`radio.power()`函数设置微控制器板无线电模块的传输功率。此函数接受从 0 到 7 的值；默认值为 6。值越高，无线电模块从微控制器板消耗的功率就越多。然而，使用强信号可以帮助您到达更多的微控制器板无线电模块。

```
radio.config (power = 7)
```

### 远程控制 LED

您可以使用微控制器板无线电模块构建各种无线应用程序。作为一个示例，让我们编写 MicroPython 代码来远程控制 LED。

图 9-2 显示了将 LED 连接到微控制器板的接线图。将 LED 的正极（阳极）连接到微控制器板引脚 0，将 LED 的负极（阴极）通过一个 220 欧姆电阻连接到微控制器板的 GND。

![images/A454859_1_En_9_Fig2_HTML.jpg](img/A454859_1_En_9_Fig2_HTML.jpg)

图 9-2

将 LED 连接到微控制器板的接线图

列表 9-6 显示了您可以闪存到用作远程控制（发送器）的微控制器板上的 MicroPython 代码。

```
from microbit import *
import radio
radio.on() # 打开收音机
radio.config(power=7)
while True:
if(button_a.was_pressed()): # 用于打开远程 LED
radio.send("H") # 向接收器发送字母 H
elif(button_b.was_pressed()): # 用于关闭远程 LED
radio.send("L") # 向接收器发送字母 L
sleep(100)
```

列表 9-7 显示了您可以闪存到连接到 LED 的微控制器板（接收器）上的 MicroPython 代码。该代码将处理来自远程控制（发送器）的所有传入消息，并将值写入连接到 LED 的引脚。

```
from microbit import *
import radio
radio.on() # 打开收音机
radio.config(power=7)
pin0.write_digital(0) # 启动时关闭 LED
while True:
message = radio.receive() # 读取传入消息
if (message == "H"): # 比较传入消息
pin0.write_digital(1) # 打开 LED
if (message == "L"):
pin0.write_digital(0) # 关闭 LED
```

将代码闪存到两个微控制器板后，从计算机断开连接，并使用电池连接它们。您的微控制器板将在几秒钟内通过无线电网络连接到彼此（见图 9-3）。

![images/A454859_1_En_9_Fig3_HTML.jpg](img/A454859_1_En_9_Fig3_HTML.jpg)

图 9-3

远程控制 LED 的无线电网络

#### 控制 LED

表 9-1 显示了您可以使用来远程控制连接到微控制器板（R2）的 LED 的按钮事件列表。

表 9-1

用于远程控制 LED 的按钮事件

| 发送器（R1） | LED 状态（R2） |
| --- | --- |
| 启动/RESET | 关闭 |
| 按下并释放按钮 A | 开启 |
| 按下并释放按钮 B | 关闭 |

### 构建无线遥控车

您可以使用微控制器板无线电网络通过应用上一节中“远程控制 LED”中使用的相同技术来无线控制机器人。

让我们使用以下组件构建一个简单的无线遥控车。

*   一个 BBC micro:bit 的“循线遥控车”（[`https://www.kitronik.co.uk/5604-line-following-buggy-for-the-bbc-microbit.html`](https://www.kitronik.co.uk/5604-line-following-buggy-for-the-bbc-microbit.html)）

*   两个微控制器板用于遥控车和遥控器

*   四节 AA 电池用于遥控车

*   两节 AA 电池用于遥控器

#### 组装循线机器人

您可以在 Kitronik 的博客上找到关于组装循线机器人的非常好的教程（[`https://www.kitronik.co.uk/blog/bbc-microbit-line-following-buggy/`](https://www.kitronik.co.uk/blog/bbc-microbit-line-following-buggy/)）。您将使用相同的说明，但不要组装和连接循线 PCB。

组装好硬件后，按照说明将两个电机连接到电机驱动板。图 9-4 显示了电机和电机驱动板之间的线缆连接。将机器人的左侧电机标记为电机 1，右侧电机标记为电机 2。

![images/A454859_1_En_9_Fig4_HTML.jpg](img/A454859_1_En_9_Fig4_HTML.jpg)

图 9-4

使用电机驱动板连接电机（图片由 Kitronik 提供）

*   电机 1 上的线 1（白色）连接到`P12`端子。

*   电机 1 上的线 2（绿色）连接到`P8`端子。

*   电机 2 上的线 1（蓝色）连接到`P0`端子。

*   电机 2 上的线 2（黑色）连接到`P16`端子。

首先，将电池插入机器人的电池盒，并将电池盒上的电源开关滑到 OFF 位置。然后，将电池盒上的线连接到电机驱动板上的电源端子排。使用电机驱动板上的正确极性标记将线连接到端子排。图 9-5 显示了完成的底盘。

![images/A454859_1_En_9_Fig5_HTML.jpg](img/A454859_1_En_9_Fig5_HTML.jpg)

图 9-5

机器人的完成底盘（图片由 Kitronik 提供）

#### 编写代码

您可以通过在连接到它们的 micro:bit I/O 引脚上写入值来控制每个电机。表 9-2 和 9-3 显示了可以用于控制电机的输入值（更多信息请参阅[`www.kitronik.co.uk/pdf/5620%20Motor%20Driver%20Board%20V1.1-2.pdf`](https://www.kitronik.co.uk/pdf/5620%20Motor%20Driver%20Board%20V1.1-2.pdf)）。然而，前进和后退方向可能因电机的连接方式而异。您可以通过交换两个电机线与端子排来纠正方向。

表 9-3

电机 2 的控制引脚（假设这是右侧电机）

| P0 | P16 | 电机 2 功能 |
| --- | --- | --- |
| 0 | 0 | 滑行 |
| 1 | 0 | 前进 |
| 0 | 1 | 后退 |
| 1 | 1 | 刹车 |

表 9-2

电机 1 的控制引脚（假设这是左侧电机）

| P8 | P12 | 电机 1 功能 |
| --- | --- | --- |
| 0 | 0 | 滑行 |
| 1 | 0 | 前进 |
| 0 | 1 | 后退 |
| 1 | 1 | 刹车 |

您可以将以下操作分配给将要用作遥控器的 micro:bit 板上的内置按钮。

*   按钮 A：`FORWARD`

*   按钮 B：`BACKWARD`

*   按钮 A+B：`BRAKE`

列表 9-8 显示了遥控器的 MicroPython 代码，列表 9-9 显示了机器人的代码。使用 Mu 编辑器编写它们并将它们闪存到相应的 micro:bit 板上。

```
from microbit import *
import radio
radio.on() # 打开无线电
radio.config(power=7)
while True:
if(button_a.is_pressed()):
radio.send("F") # 前进
elif(button_b.is_pressed()):
radio.send("B") # 后退
elif(button_a.is_pressed() and button_b.is_pressed()):
radio.send("S") # 刹车
else:
radio.send("C") # 滑行
sleep(100)
```

```
from microbit import *
import radio
radio.on() # 打开无线电
radio.config(power=7)
while True:
    message = radio.receive()
    if (message == "F"): # 前进
        pin8.write_digital(1) # 电机 1
        pin12.write_digital(0) # 电机 1
        pin0.write_digital(1) # 电机 2
        pin16.write_digital(0) # 电机 2
    if (message == "B"): # 后退
        pin8.write_digital(0) # 电机 1
        pin12.write_digital(1) # 电机 1
        pin0.write_digital(0) # 电机 2
        pin16.write_digital(1) # 电机 2
    if (message == "S"): # 刹车
        pin8.write_digital(1) # 电机 1
        pin12.write_digital(1) # 电机 1
        pin0.write_digital(1) # 电机 2
        pin16.write_digital(1) # 电机 2
    if (message == "C"): # 滑行
        pin8.write_digital(0) # 电机 1
        pin12.write_digital(0) # 电机 1
        pin0.write_digital(0) # 电机 2
        pin16.write_digital(0) # 电机 2
```

将代码闪存到两个 `micro:bit` 板后，将机器人电池盒上的开关移到`ON`位置。然后，将遥控器电池盒连接到您将要用作遥控器的 `micro:bit`。

现在，您就可以开始玩您的无线机器人了。您可以使用内置按钮 A 和 B 来移动机器人前进和后退。要停止机器人，同时按下两个按钮。如果您没有按下任何按钮，机器人将进入滑行（中性）状态。

您可以通过以下操作改进机器人的设计。

*   点转向。一个电机必须前进，另一个电机必须后退。车辆转向电机后退的一侧。

*   摆动转向。一个电机必须停止，另一个电机必须前进或后退。有四种摆动转向：前进左摆动转向、后退左摆动转向、前进右摆动转向和后退右摆动转向。

*   将额外的按钮连接到 `micro:bit`，并实现这些转向操作的代码，以不同的转向机制使机器人向左和向右转向。

## 摘要

在本章中，您了解了 `micro:bit` 的网络功能。现在您知道如何基于有线和无线 `micro:bit` 网络构建简单应用程序。您获得的基本知识可以应用于构建更复杂的应用程序，例如基于 `micro:bit` 网络功能的数据记录器、机器人、智能家居系统、内容分发系统等。

在整个本书中，您获得了开发 `micro:bit` 应用程序所需的 MicroPython 基础知识。不幸的是，MicroPython 仍然不支持 `micro:bit` 提供的蓝牙服务。然而，您可以使用 JavaScript Blocks Editor 开发使用 `micro:bit` 蓝牙服务的应用程序；您可以在互联网上找到许多相关资源。附录 B 介绍了您可以使用 `micro:bit` 蓝牙服务的 `micro:bit Blue` 应用程序。

## 附录 A：更新 DAPLink 固件和使用 Tera Term 进行 REPL

本附录解释了如何通过使用维护模式来更新 `micro:bit` 上的 DAPLink 固件。它还展示了如何使用 Tera Term，一个串行终端程序，进行 REPL（读取-评估-打印-循环）。

### DAPLink 固件

`micro:bit` 上的固件存储在一个名为 KL26 的单独接口芯片中。这个固件被称为 DAPLink。该固件的职责是连接到 USB 端口，并允许您拖放.hex 文件，然后将其编程到应用处理器。

如果您想确定 KL26 接口芯片中加载了什么固件，将其插入并使用文件管理器打开。然后查看`details.txt`文件（见图 A-1 ）。

![images/A454859_1_En_BookBackmatter_Fig1_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig1_HTML.jpg)

图 A-1

`details.txt` 文件包含固件信息

#### 更新 DAPLink 固件

您可以从 [`github.com/ARMmbed/DAPLink/tags`](https://github.com/ARMmbed/DAPLink/tags) 下载最新的 DAPLink 固件。在撰写本文时，版本号为 0244 ([`github.com/ARMmbed/DAPLink/releases/tag/0244`](https://github.com/ARMmbed/DAPLink/releases/tag/0244))。

注意

只有当有新的 DAPLink 版本可用时，您才应该更新固件。

以下步骤解释了如何在 `micro:bit` 上更新 DAPLink 固件。

1.  首先，将您的 `micro:bit` 进入维护模式。（阅读“维护模式”部分了解如何将您的 `micro:bit` 进入维护模式。）

2.  将固件（.hex 文件）复制到 `MAINTENANCE` 驱动器。

3.  系统 LED 将开始闪烁。复制操作完成后，LED 将停止闪烁，驱动器将被卸载。

4.  将 `micro:bit` 从计算机上拔下，然后再次插入。`micro:bit` 应该在计算机的文件浏览器中显示为 `MICROBIT`。

#### 维护模式

维护模式允许您更新 DAPLink 固件，这是一个 USB 接口，允许您将二进制文件拖放到目标微控制器上。只需在将 USB 线缆连接到计算机的 USB 端口的同时，按住靠近 micro USB 连接器的 RESET 按钮，即可进入维护模式（见图 A-2 ）。

![images/A454859_1_En_BookBackmatter_Fig2_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig2_HTML.jpg)

图 A-2

准备 `micro:bit` 进入维护模式

您的 `micro:bit` 将显示为名为 `MAINTENANCE` 的存储设备（见图 A-3 ）。有时在您按住 RESET 按钮的同时将 USB 线缆连接到计算机时，这会发生。您可以通过从 USB 中拔下 `micro:bit` 然后不按 RESET 按钮重新插入来退出维护模式。

![images/A454859_1_En_BookBackmatter_Fig3_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig3_HTML.jpg)

图 A-3

在 Windows 文件浏览器中，`micro:bit` 显示为 `MAINTENANCE`

### 使用 Tera Term 与 REPL

REPL（读取-评估-打印-循环）允许您一行一行地运行代码，而无需将整个程序闪烁到 `micro:bit`。使用 REPL，您可以在编写代码的同时快速执行和调试代码。REPL 可以通过 `micro:bit` 和计算机之间的串行连接执行。本节指导您如何使用 Tera Term 与 REPL，Tera Term 是 Windows 环境中的一个串行终端程序。您也可以使用安装在您计算机上的 PuTTY 或 Mu 与 REPL 一起使用。

#### 下载 mbed 串行端口 Windows 驱动程序

要使用 Windows 计算机与 REPL 一起使用，首先您应该安装 mbed 串行端口驱动程序。驱动程序可以从 [`developer.mbed.org/media/downloads/drivers/mbedWinSerial_16466.exe`](https://developer.mbed.org/media/downloads/drivers/mbedWinSerial_16466.exe) 下载。只需运行下载的可执行文件，然后按照设置说明将其安装到您的 Windows 操作系统上。

#### 下载 Tera Term

Tera Term 是一个非常流行的串行终端程序，可以与 Windows 一起使用。它易于使用且开源。您可以通过访问 [`ttssh2.osdn.jp/index.html.en`](https://ttssh2.osdn.jp/index.html.en) 了解 Tera Term 项目。

您可以从 [`osdn.net/projects/ttssh2/releases/`](https://osdn.net/projects/ttssh2/releases/) 下载适用于 Windows 的 Tera Term。请确保下载最新版本。可下载的文件有 .exe 和 .zip 格式。以下说明指导您如何在 Windows 上安装 Tera Term 并从 Windows 连接到 `micro:bit`。

1.  运行安装程序。选择我接受协议并点击下一步。

2.  浏览安装位置并点击下一步。

3.  从下拉列表中选择标准安装并点击下一步。

4.  选择您的语言并点击下一步。默认语言是英语。

5. 选择开始菜单文件夹并点击下一步。

6. 选择其他任务并点击下一步。

7. 点击安装。

8. 设置将安装 Tera Term 到您的计算机上。

9. 选择启动 Tera Term 并点击完成以完成此过程。

#### 配置 Tera Term

首先，您需要配置 Tera Term，以便它可以通过连接到 micro:bit 的串行端口建立适当的通信。以下步骤解释了如何配置 Tera Term。

1. Tera Term 打开并提示您创建新连接（见图 A-4）。选择串行选项并从下拉列表中选择您的 micro:bit 的正确 COM 端口。通常，您的 micro:bit 的 COM 端口被称为 `mbed 串行端口`。点击确定；您应该看到一个空白的 Tera Term 窗口。

    ![images/A454859_1_En_BookBackmatter_Fig4_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig4_HTML.jpg)

    图 A-4

    选择 micro:bit 的串行端口

2. 从设置菜单中选择终端。在终端设置对话框（见图 A-5）中，选择 CR+LF 作为新行接收。同时勾选本地回显框。

    ![images/A454859_1_En_BookBackmatter_Fig5_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig5_HTML.jpg)

    图 A-5

    终端设置对话框

3. 从设置菜单中选择串行端口以确认通信设置是否正确。在串行端口设置对话框（见图 A-6）中，选择波特率为 115200。然后点击确定以保存设置并关闭对话框。

    ![images/A454859_1_En_BookBackmatter_Fig6_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig6_HTML.jpg)

    图 A-6

    串行端口设置

4. 如果您想永久保存配置，请从设置菜单中选择保存设置，然后点击保存按钮。

#### 在 Tera Term 上编写 MicroPython 代码

您可以在 Tera Term 窗口中编写 MicroPython 代码以逐行执行它。当您在每行代码后按 Enter 键时，它将在 micro:bit 上执行。Tera Term 将存储您输入的所有内容。以下步骤解释了如何使用 Tera Term 编写和执行简单代码。

1. 在 Tera Term 窗口中，按 Enter 键进入命令模式。您应该看到一个带有三个大于号的提示符（见图 A-7）。

    ![images/A454859_1_En_BookBackmatter_Fig7_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig7_HTML.jpg)

    图 A-7

    进入提示符

2. 首先，输入以下代码行并按 Enter 键。

    ```
    import from microbit *
    ```

3. 接着，输入以下代码行并再次按 Enter 键（见图 A-8）。

    ![images/A454859_1_En_BookBackmatter_Fig8_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig8_HTML.jpg)

    图 A-8

    在 Tera Term 窗口中编写代码

    ```
    display.scroll ('Hello from Tera Term')
    ```

4. 立即，micro:bit 将开始在显示屏上滚动 `'Hello from Tera Term'` 文本。

5. 如果您想，您可以添加更多行到这个测试代码中。

6. 如果您想输入新程序，请从编辑菜单中选择清除缓冲区。

### 附录 B：在移动设备上使用 micro:bit 和 micro:bit Blue Apps

本附录介绍了如何在移动设备上使用 micro:bit 和 micro:bit Blue Apps 与 micro:bit 一起工作。这些应用作为 micro:bit 和移动设备之间的蓝牙桥。每个应用都有其自身的优缺点。然而，它们允许您从 micro:bit 获得更多。让我们探索 micro:bit 和 micro:bit Blue Apps。

### 使用 micro:bit 应用程序

micro:bit 应用程序允许您创建代码，将生成的 .hex 文件烧录到 micro:bit 上，并与移动设备的设备组件（如摄像头）进行交互。

您可以从 Google Play 下载由三星电子英国开发的官方 micro:bit 应用程序，适用于 Android 系统（[`play.google.com/store/apps/details?id=com.samsung.microbit`](https://play.google.com/store/apps/details?id=com.samsung.microbit)）。这需要在您的移动设备上安装 Android 4.4 或更高版本。

如果您拥有苹果 iPhone 或 iPad，您可以从 iTunes App Store 下载 micro:bit 应用程序（[`itunes.apple.com/gb/app/micro-bit/id1092687276?mt=8`](https://itunes.apple.com/gb/app/micro-bit/id1092687276?mt=8)）。目前，micro:bit 应用程序适用于各种 iPhone 和 iPad 设备，这些设备具有不同的组件硬件和 iOS 版本组合。兼容设备列表可在应用程序的下载页面找到。

#### 与 micro:bit 配对

使用官方 Android 和 iOS 应用程序进行配对的过程既有趣又简单。首先，使用两节 1.5V AA 电池为您的 micro:bit 提供电。

以下步骤指导您如何将 micro:bit 与移动设备配对。本节中显示的图像来自运行 Android 操作系统的手机。相同的步骤也适用于使用 iOS 的设备。

1. 打开 micro:bit 应用程序。

2. 点击连接按钮（见图 B-1）。

    ![images/A454859_1_En_BookBackmatter_Fig9_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig9_HTML.jpg)

    图 B-1

    点击连接按钮

3. 点击“配对新 micro:bit”按钮（见图 B-2）。

    ![images/A454859_1_En_BookBackmatter_Fig10_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig10_HTML.jpg)

    图 B-2

    点击“配对新 micro:bit”按钮

4. 如果尚未开启，请打开您的移动设备的蓝牙（见图 B-3）。

    ![images/A454859_1_En_BookBackmatter_Fig11_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig11_HTML.jpg)

    图 B-3

    打开蓝牙

5. 应用程序提示您按住内置的 A 和 B 按钮，然后按下并释放复位按钮（见图 B-4）。

    ![images/A454859_1_En_BookBackmatter_Fig12_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig12_HTML.jpg)

    图 B-4

    配对步骤 1

6. 文本“配对模式”将在 micro:bit LED 显示屏上滚动。

7. 在应用程序上点击“下一步”。

8. micro:bit 将在 LED 显示屏上显示一个图案，应用程序将显示一个空格网格。现在将 micro:bit 上的图案复制到应用程序的网格上。如果您已经在网格上创建了相同的图案，应用程序将显示消息“哇，真漂亮！”（见图 B-5）。然后点击配对按钮，将 micro:bit 与移动设备配对。

    ![images/A454859_1_En_BookBackmatter_Fig13_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig13_HTML.jpg)

    图 B-5

    配对步骤 2

9. LED 显示屏上会闪烁一个左箭头，提示您按下 A 按钮。当您按下 A 按钮时，LED 屏幕上会显示一系列数字。这是用于验证两个设备的配对密钥。同时，您的移动设备会收到一个通知，提示您输入相同的密钥。现在在文本框中输入密钥，然后点击“确定”继续。

10. 如果您输入了相同的密钥，您将收到图 B-6 中显示的消息。

![images/A454859_1_En_BookBackmatter_Fig14_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig14_HTML.jpg)

图 B-6

表示您已成功与 `micro:bit` 配对的提示信息

11. 按下 `micro:bit` 上的复位按钮以完成设置。

12. 您可以通过点击“已配对过的 `micro:bit`”下方的 `micro:bit` 名称（即，“`PEVUP`”）来随时将 `micro:bit` 重新连接到应用程序（见图 B-7）。

![images/A454859_1_En_BookBackmatter_Fig15_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig15_HTML.jpg)

图 B-7

重新连接到之前配对的 `micro:bit`

#### 使用 `micro:bit` 应用程序编写代码

现在您可以使用 `micro:bit` 应用程序创建代码。该应用程序允许您通过蓝牙连接将代码从您的移动设备烧录到 `micro:bit` 上。

1. 进入 `micro:bit` 应用程序的主页面，点击“烧录”按钮（见图 B-8）。

![images/A454859_1_En_BookBackmatter_Fig16_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig16_HTML.jpg)

图 B-8

点击“烧录”按钮

2. 然后点击“我的脚本”按钮（见图 B-9）。

![images/A454859_1_En_BookBackmatter_Fig17_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig17_HTML.jpg)

图 B-9

点击“我的脚本”按钮

3. 从列表中点击“创建代码”按钮（见图 B-10）以创建一个新的脚本。

![images/A454859_1_En_BookBackmatter_Fig18_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig18_HTML.jpg)

图 B-10

点击“创建代码”按钮

##### 使用 `micro:bit` 应用创建 `MicroPython` 代码

该应用允许您从以下代码编辑器中选择，以创建 `micro:bit` 的代码。

* `JavaScript`
* 块编辑器
* 触摸开发
* `MicroPython`

以下步骤指导您如何使用 `MicroPython` 创建简单代码并将其通过 `micro:bit` 应用闪存到 `micro:bit`。

1. 在代码编辑器列表中轻触 `MicroPython` 选项（见图 B-11）。

![images/A454859_1_En_BookBackmatter_Fig19_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig19_HTML.jpg)

图 B-11

轻触 `MicroPython` 编辑器选项

2. `MicroPython` 编辑器将以默认代码打开（见图 B-12）。这是您在第一章中探索的相同 `MicroPython` 编辑器。请注意，此编辑器不是 `micro:bit` 应用的组成部分，可以直接在 [`www.microbit.co.uk/app`](https://www.microbit.co.uk/app) 访问。

![images/A454859_1_En_BookBackmatter_Fig20_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig20_HTML.jpg)

图 B-12

`MicroPython` 编辑器

3. 让我们将默认的 `MicroPython` 代码闪存到 `micro:bit`。为此，在编辑器的工具栏上轻触下载按钮（见图 B-13）。`MicroPython` 代码的 `.hex` 文件将下载到您的移动设备的 `downloads` 文件夹（即 `marvelous_script.hex`）。此外，`micro:bit` 应用可以直接从您的移动设备的 `downloads` 文件夹访问下载的 `.hex` 文件。

![images/A454859_1_En_BookBackmatter_Fig21_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig21_HTML.jpg)

图 B-13

下载代码的 `.hex` 文件

4. 现在，转到 `micro:bit` 应用的主页面，并轻触闪存按钮。应用将显示所有下载的 `.hex` 文件列表，因此您可以通过轻触与文件名关联的 `FLASH` 按钮将它们闪存到 `micro:bit`（见图 B-14）。

![images/A454859_1_En_BookBackmatter_Fig22_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig22_HTML.jpg)

图 B-14

闪存用的 `.hex` 文件列表

5. 应用将开始通过蓝牙连接将代码闪存到 `micro:bit` 板。如果您被提示，请轻触允许按钮打开您的移动设备上的蓝牙（见图 B-15）。

![images/A454859_1_En_BookBackmatter_Fig23_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig23_HTML.jpg)

图 B-15

打开蓝牙

6. 轻触 `OK` 按钮以确认闪存（见图 B-16）。

![images/A454859_1_En_BookBackmatter_Fig24_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig24_HTML.jpg)

图 B-16

闪存确认屏幕

7. 应用将开始通过蓝牙将代码闪存到 `micro:bit` 板。在闪存过程中，不要尝试与 `micro:bit` 板交互（见图 B-17）。

![images/A454859_1_En_BookBackmatter_Fig25_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig25_HTML.jpg)

图 B-17

闪存进行中

8. 轻触 `OK` 按钮以从应用断开 `micro:bit` 板（见图 B-18）。

![images/A454859_1_En_BookBackmatter_Fig26_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig26_HTML.jpg)

图 B-18

闪存成功消息

9. 如果您想重新连接应用与 `micro:bit` 板，请轻触 `OK` 按钮（见图 B-19）。

![images/A454859_1_En_BookBackmatter_Fig27_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig27_HTML.jpg)

图 B-19

重新连接屏幕

> **注意**
>
> 有时，使用 `micro:bit` 应用通过蓝牙将代码闪存到 `micro:bit` 并不成功。

### 使用 `micro:bit Blue` 应用

`micro:bit Blue` 应用包含一系列演示，这些演示以各种方式使用 `BBC micro:bit` 蓝牙配置文件。其目的是作为演示并提供示例代码，向您展示如何从 `Android` 使用蓝牙配置文件。此应用最初由 `Martin Woolley` 开发，目前可在 `Android` 上使用。

#### 安装 `micro:bit Blue`

您可以从 `Google Play` 安装 `micro:bit Blue`（见图 B-20）。

![images/A454859_1_En_BookBackmatter_Fig28_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig28_HTML.jpg)

图 B-20

在 `Google Play` 上的 `Micro:bit Blue`

#### 进入配对模式

在将您的 `micro:bit` 与手机或平板电脑配对之前，您应该将您的 `micro:bit` 板进入配对模式。按照以下步骤进入配对模式。

1. 同时按住 `micro:bit` 前面的 `A` 和 `B` 按钮。

2. 在仍然按住 `A` 和 `B` 按钮的同时，按住并释放 `micro:bit` 后面的 `RESET` 按钮。继续按住 `A` 和 `B` 按钮。

3. 您应该看到消息“`PAIRING MODE!`”开始在 `micro:bit` 显示器上滚动。当您看到此消息时，您可以释放按钮。

4. 最终，您将在 `micro:bit` 显示器上看到奇怪的图案。这就像是您的 `micro:bit` 的签名。其他人的 `micro:bit` 可能会显示不同的图案。

   您的 `micro:bit` 现在已准备好与其他设备配对。

#### 将您的 micro:bit 与 Android 手机或平板电脑配对

在配对模式中，您可以使用 Android 设置屏幕中的蓝牙屏幕将您的 micro:bit 板与手机或平板电脑配对。以下步骤指导您如何使用常见的智能手机和平板电脑进行此操作。

1.  进入设置。

2.  选择蓝牙。

3.  使用上一节中的步骤将您的 micro:bit 进入配对模式。

4.  等待“PAIRING MODE!”消息在 micro:bit 显示器上滚动完毕。您应该在您的 Android 智能手机下“可用设备”标题下看到您的 micro:bit，名称类似于 `micro:bit [pevup]`。请注意，括号末尾的五位字符将不同。

5.  在 Android 智能手机上，轻触“可用设备”列表中的 micro:bit 名称（见图 B-21）。这将启动配对过程。

    ![images/A454859_1_En_BookBackmatter_Fig29_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig29_HTML.jpg)

    图 B-21

    micro:bit 在“可用设备”列表中（从华为 CHC-U0I 手机捕获的图像）

6.  micro:bit 将显示一个指向左方的箭头，Android 智能手机将弹出一个框，您将在此框中输入 PIN（个人识别码）。

7.  按 micro:bit 上的 A 按钮，并仔细观察 micro:bit 显示一系列六个随机数字。您可能会发现写下它们比记住它们更容易。

8.  在弹出的框中输入 micro:bit 在您的 Android 智能手机上显示的六个数字。选择完成。见图 B-22。

    ![images/A454859_1_En_BookBackmatter_Fig30_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig30_HTML.jpg)

    图 B-22

    配对 PIN（从华为 CHC-U0I 手机捕获的图像）

9.  如果您输入了正确的数字，micro:bit 将显示勾号/检查标记。如果您犯了错误，它将显示叉号或 X，您应该再次尝试。

#### 使用应用

通过在您的 Android 屏幕上轻触 micro:bit 蓝色图标来打开应用。然后，您必须将您的配对 micro:bit 板连接到 micro:bit 蓝色应用。

1.  在屏幕底部轻触“查找已配对的 BBC MICRO BIT(S)”按钮（见图 B-23）。应用将开始扫描配对的 micro:bit 板，并在屏幕上显示它们。

![images/A454859_1_En_BookBackmatter_Fig31_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig31_HTML.jpg)

图 B-23

查找已配对的 micro:bit

2.  从名称列表中轻触您的 micro:bit 板的名称（见图 B-24）。

![images/A454859_1_En_BookBackmatter_Fig32_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig32_HTML.jpg)

图 B-24

已配对的 micro:bit 列表

3.  应用将显示演示列表。演示列表包括以下示例项目，这些项目使用 micro:bit 蓝牙配置文件。

    *   加速度计

    *   磁力计

    *   按钮

    *   LED 灯

    *   温度

    *   I/O 数字输出

    *   温度警报

    *   松鼠计数器

    *   设备信息

    *   动物魔法

    *   双 D-Pad 计数器

    *   心率直方图

    *   动物蔬菜矿物

    *   知识问答得分板

您可以通过轻触其演示图标来打开任何演示程序。例如，从列表中打开 LED 演示程序。LED 演示程序允许您在 LED 显示屏上绘制图像或显示文本。

1.  在演示列表下，轻触 LED（见图 B-25）。

![images/A454859_1_En_BookBackmatter_Fig33_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig33_HTML.jpg)

图 B-25

演示列表

2.  您将看到图 B-26 所示的屏幕。

![images/A454859_1_En_BookBackmatter_Fig34_HTML.jpg](img/A454859_1_En_BookBackmatter_Fig34_HTML.jpg)

图 B-26

LED 显示屏设置页面

3.  该屏幕有两个部分。第一部分允许您在 LED 显示屏上绘制任何图像。您可以通过轻触任何方块来创建新图像。创建图像后，轻触“设置显示屏”。您可以在 micro:bit 的 LED 显示屏上看到新图像。

4.  然后在“显示文本”下输入新文本，替换默认的`Hello!`。然后轻触“发送文本”按钮。您可以在 LED 显示屏上看到新文本开始滚动。当您尝试演示程序时，micro:bit 蓝色不会向您的 micro:bit 板发送任何代码。您可以按 micro:bit 上的 RESET 按钮退出程序并使用之前闪存的程序。

索引
# A
加速度计
NXP/Freescale `MMA8652` 芯片在 x、y、z 平面上的整体读取运动三个轴的元组水平仪模拟 I/O
# B
节拍
按钮
处理用户输入 `get_presses()` 方法 `is_pressed()` 方法方法 `was_pressed()` 方法瞬态按钮外部按钮 `GPIO` 引脚内部连接引脚图 `read_digital()` 方法按钮
# C
罗盘
校准航向磁场，x 和 y 轴 NXP/Freescale `MAG3110` 芯片
# D
`DAPLink` 固件 `details.txt` 文件 `KL26` 接口芯片维护模式更新数字 I/O
# E
耳机
边缘连接器 I/O 引脚模拟断开板 BBC 微 `I2C` 引脚插入 micro 引脚头原型区域数字 `I2C` 见互连集成电路(`I2C`)大垫和小垫 `SPI` 见串行外设接口(`SPI` 触摸引脚类型和功能引脚类型和用法 `UART`
# F
文件
追加文本创建删除列出 micro 内部存储 Python 库读取具有 `.py` 扩展名的文件大小写入多行
# G、H
手势
高级基本当前“面朝上”历史名称执行
# I、J、K
图片
内置创建自定义动画鱼亮度级别自定义图像编码方形的列表和动画 `ALL_ARROWS` `ALL_CLOCKS`
互连集成电路(`I2C`)
加速度计数据 `CTRL_REG1` 寄存器设备地址，加速度计芯片主从设备测量的加速度数据 `OUT_X_MSB` 寄存器读取加速度计值寄存器地址映射，`MMA8652FC` `SDA` 和 `SCL` 引脚传感器数据发明家套件
# L
LED 显示屏
地址(3, 2)亮度 `display.set_pixel()` 函数 `clear()` 函数列和行 `GPIO` 引脚(3, 4, 6, 7, 9 和 10)开和关(`blink.py`)开和关(`display_on_off.py`)`lmtool`
# M、N
`Micro:bit Blue` 应用
演示列表查找已配对的 `BBC MICRO BIT(S)` `Google Play` 名称列表配对模式，智能手机和平板电脑设置页面，LED 显示屏
`Micro:bit` 应用
附件电池和电池夹鳄鱼夹 `JST` 连接器 `USB` 电缆背面视图购买选项组件断开按钮显示屏边缘连接器引脚图 `SparkFun` 下载正面视图
`MicroPython` 代码编辑器
配对过程电源板电池 `MCP1702` 电压调节器 `MI Seenov` 太阳能电池 `USB` `3.3v` `3v` 引脚 `REPL` 启动套件继任者编写代码 `MicroFS`，文件传输安装升级命令从 micro 复制文件到 micro 从 micro 删除文件列出 micro 的文件
`MicroPython` 代码编辑器
默认代码下载 `.hex` 文件闪存确认屏幕 `.hex` 文件列表过程成功消息重新连接屏幕轻触开启蓝牙
`Mouth` `Mu` 编辑器
检查按钮代码编辑器闪存按钮 `REPL` 保存按钮
音乐，扬声器
连接连接，鳄鱼夹节拍内置旋律鳄鱼引线当前节奏耳机边缘连接器断开板制作自己的旋律 `Monk Makes` 扬声器八度音阶 8 欧姆扬声器演奏音高电位计重置属性设置节奏设置，组件布线，`micro:bit` 和扬声器
# O
八度音阶
在线 Python 编辑器二进制文件(`.hex`)代码窗口复制操作 `display.scroll()` 命令 `hex` 文件 `MicroPython` 编辑器 `Mu` 编辑器检查按钮代码编辑器闪存按钮保存按钮 `python` 源文件(`.py`)步骤网页浏览器和访问
# P、Q
音素
音高标点符号
# R
收音机
配置分配地址定义组选择频道传输功率 `LED`，遥控开关，发送和接收消息无线小虫组件设计跟随线小虫电机控制引脚编写代码读取-评估-打印-循环(`REPL`)与 `Mu` 交互式 shell `Repl` 按钮与 `Tera Term` 下载安装，指南 `mbed` 串行端口驱动程序新连接串行端口设置终端设置编写 `MicroPython` 代码机器人语音
# S
串行外设接口(`SPI`)
`Adafruit` 热电偶放大器 `MAX31855` 断开板组装 `MAX31855` 断开板主从设备 `spi.init()` 函数 `spi.read()` 函数温度热电偶 `Type-K` 玻璃编织绝缘-K 热电偶 `Type-k` 玻璃编织不锈钢尖端接线图，`MAX31855` 断开板和 `micro:bit`
唱歌与音素
语音库，扬声器连接 `lmtool` `mouth` 音素引脚 0 和 1 音高标点符号机器人语音唱歌与音素速度压力标记文本到语音转换喉咙音色
`Speed` 启动套件
`Kitronik` 在线销售商零件压力标记
# T
喉咙音色
触摸引脚
# U、V
通用异步接收器-发送器(`UART`)
# W、X、Y、Z
有线网络
基本 `micro:bit` 网络应用程序缓冲传入数据连接两个 `micro:bit` 板 `MicroPython` 语句