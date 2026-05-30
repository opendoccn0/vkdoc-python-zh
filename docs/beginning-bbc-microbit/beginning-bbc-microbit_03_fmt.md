# 3. 使用按钮

到目前为止，您应该已经相当熟悉 micro:bit LED 显示屏、图像和动画。

在本章中，您将学习如何使用 micro:bit 板前面的两个内置按钮。您还将学习如何连接外部按钮来处理用户输入并根据按钮事件控制程序的执行流程。

## 内置按钮

micro:bit 板前面有两个内置的瞬间按键，分别标记为 A 和 B。按钮 A 内部连接到数字引脚 5，按钮 B 内部连接到数字引脚 11。您将在第 4 章学习有关输入/输出 (I/O) 引脚的内容。图 3-1 展示了这两个按键。

![images/A454859_1_En_3_Fig1_HTML.jpg](img/A454859_1_En_3_Fig1_HTML.jpg)

图 3-1

内置按钮 A 和 B

### 使用按钮处理用户输入

按钮可以在代码运行时访问用户输入并根据相应的决策进行操作。MicroPython 库提供了一些有用的方法来与两个内置按钮进行交互。以下是一些这些方法的列表：

*   `button_a.is_pressed()`

*   `button_a.was_pressed()`

*   `button_a.get_presses()`

*   `button_b.is_pressed()`

*   `button_b.was_pressed()`

*   `button_b.get_presses()`

#### 按钮被按下

首先，你将学习如何使用 `is_pressed()` 方法来检查用户是否按下了按钮。如果按钮被按下，该方法将返回 true，否则返回 false。此事件仅在按钮被按下并保持时触发。

列表 3-1 展示了检测按钮 A 是否被按下的代码。当你按下并保持按钮 A 时，LED 显示屏将显示一个 `HAPPY` 面孔；否则，LED 显示屏将显示一个 `SAD` 面孔。

```
from microbit import *
while True:
if button_a.is_pressed():
display.show(Image.HAPPY)
else:
display.show(Image.SAD)
Listing 3-1
检查按钮是否被按下
```

`while True` 语句创建了一个无限循环，帮助你检测按钮的状态。如果按钮被按下，`is_pressed()` 方法将返回 true，否则返回 false。

列表 3-2 展示了如何使用 `break` 语句退出无限循环。

```
from microbit import *
while True:
if button_a.is_pressed():
display.show(Image.HAPPY)
elif button_b.is_pressed():
break
else:
display.show(Image.SAD)
display.clear()
Listing 3-2
检查按钮是否被按下并退出 while True 循环
```

使用此代码，当你按下按钮 B 时，程序的执行流程将退出 `while True` 循环并执行 `display.clear()` 方法。然后，你可以按下 RESET 按钮从开始重新启动程序。

列表 3-3 展示了检测按钮 A 和 B 是否同时被按下的代码。可以使用逻辑 `and` 语句来检查两个条件是否都为 true。

```
from microbit import *
while True:
if button_a.is_pressed() and button_b.is_pressed():
display.scroll("AB")
elif button_a.is_pressed():
display.scroll("A")
elif button_b.is_pressed():
display.scroll("B")
sleep(100)
Listing 3-3
检查两个按钮是否同时被按下
```

#### 按钮曾被按下

`was_pressed()` 方法在按下按钮后返回 `true`。列表 3-4 中的代码检测按钮 A 的释放事件。

```
from microbit import *
while True:
if button_a.was_pressed():
display.show(Image.HAPPY)
else:
display.show(Image.SAD)
sleep(3000)
Listing 3-4
检查按钮是否曾被按下
```

当你在这块 micro:bit 上运行此代码时，最初 LED 显示屏将显示一个 `SAD` 面孔。如果你按下按钮 A，`HAPPY` 图像将在 LED 屏幕上显示三秒钟，这是由 `sleep` 方法定义的持续时间。否则，它将显示一个 `SAD` 图像，直到你再次按下按钮 A。如果你在程序睡眠时按下按钮 A，程序将不会立即检测到，但在程序的下一个迭代中将被检测到。

#### 按钮按下次数

`get_presses()` 方法返回按钮被按下的次数。列表 3-5 中的代码可以用来计算按钮 A 被按下的次数。

```
from microbit import *
while True:
sleep(10000)
display.scroll(str(button_a.get_presses()))
Listing 3-5
计算按钮被按下的次数
```

`sleep` 函数用于暂停程序。在此期间，程序计算用户按下按钮 A 的次数。你可以增加延迟时间以获取更多的按钮按下。最后，`get_presses()` 方法返回按钮 A 被按下的次数。`str()` 函数将 `button_a.get_presses()` 的数值转换为字符串，以便在显示屏上滚动显示。

## 连接外部按钮

micro:bit 有两个内置的按钮，称为瞬态按钮。你可以使用外部按钮来替换它们或增加按钮数量以处理更多的用户输入。

### 瞬态按钮

通常，瞬态按钮有四个引脚，如图 3-2 所示。

![images/A454859_1_En_3_Fig2_HTML.jpg](img/A454859_1_En_3_Fig2_HTML.jpg)

图 3-2

瞬态按钮的引脚排列

四个引脚之间的内部连接如图 3-3 所示。

![images/A454859_1_En_3_Fig3_HTML.jpg](img/A454859_1_En_3_Fig3_HTML.jpg)

图 3-3

引脚之间的内部连接

这些开关通常处于断开状态，你必须按下它们才能完成或闭合电路。电路可以通过 AB、CD、AC 或 BD 来完成。

### 使用外部按钮

你可以用外部瞬态按钮替换两个内置按钮。按钮 A 内部连接到引脚 5，按钮 B 内部连接到引脚 11。引脚 5 和 11 有上拉电阻，这意味着默认情况下它们使用 3V 电压。

图 3-4 展示了如何将外部瞬态按钮连接到 micro:bit 以使用内置按钮 A 和 B 的功能。你不需要使用额外的上拉电阻，因为引脚 5 和 11 有内置的上拉电阻。你可以通过将 micro:bit 插入边缘连接器扩展板来轻松访问 micro:bit 的引脚 5 和 11（有关更多信息，请参阅第 4 章）。

![images/A454859_1_En_3_Fig4_HTML.jpg](img/A454859_1_En_3_Fig4_HTML.jpg)

图 3-4

连接外部按钮以使用内置按钮 A 和 B 的功能

列表 3-6 展示了你可以用来测试新外部按钮行为的 MicroPython 代码。相同的代码可以在列表 3-3 中找到。

```
from microbit import *
while True:
if button_a.is_pressed() and button_b.is_pressed():
display.scroll("AB")
break
elif button_a.is_pressed():
display.scroll("A")
elif button_b.is_pressed():
display.scroll("B")
sleep(100)
Listing 3-6
使用外部按钮
```

### 将按钮连接到 GPIO

你可以将外部按钮连接到 GPIO 引脚 0 到 16。图 3-5 中的接线图显示了如何将瞬态按钮与 GPIO 引脚 0 的上拉电阻连接。

![images/A454859_1_En_3_Fig5_HTML.jpg](img/A454859_1_En_3_Fig5_HTML.jpg)

图 3-5

将外部按钮与 GPIO 0 连接的接线图

图 3-5 中接线图的原理图如图 3-6 所示。

![images/A454859_1_En_3_Fig6_HTML.jpg](img/A454859_1_En_3_Fig6_HTML.jpg)

图 3-6

将外部按钮与 GPIO 0 连接的原理图

列表 3-7 展示了用于测试新按钮按下事件的代码。

```
from microbit import *
while True:
    if pin0.read_digital():
        display.show(Image.HAPPY)
    else:
        display.show(Image.SAD)
```

Listing 3-7
通过将外部按钮与 GPIO 引脚连接来测试按钮按下事件

`read_digital()` 方法根据引脚 0 的电压水平返回 1（3V 的 true）或 0（0V 的 false）。当你按下并保持按钮时，引脚 0 的电压水平变为 3V，LED 屏幕上出现 `HAPPY` 图像。当你释放按钮时，引脚 0 的电压水平变为 0V，LED 屏幕上出现 `SAD` 图像。

你可以使用鳄鱼夹将外部组件连接到 micro:bit 边缘连接器的大垫片（GPIO 0、1 和 2）。如果你想将电线连接到边缘连接器的小垫片以访问其他 GPIO 引脚，最简单的方法是使用边缘连接器扩展板。你将在第 4 章“使用输入和输出”中学习如何使用边缘连接器扩展板与 micro:bit 一起使用。

## 摘要

在本章中，你学习了关于 micro:bit 内置按钮、按钮事件以及外部按钮的使用。

下一章将解释如何使用 micro:bit 边缘连接器进行输入和输出，以及如何通过 SPI、UART 和 I2C 等通信协议连接设备。