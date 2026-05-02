# 1. 准备工作

欢迎来到使用 BBC micro:bit 构建项目的激动人心的世界！首先，本章介绍了 micro:bit 并提供了 micro:bit 及其配件（包括入门套件和发明家套件）的购物指南。然后，你将学习如何使用各种供电选项为 micro:bit 板供电。本章最有趣的部分是当你使用在线 Python 编辑器和 Mu 编辑器为 micro:bit 编写你的第一个代码时。你还将学习如何将程序闪存到 micro:bit 并运行它。本章的后半部分介绍了使用 Mu 编辑器与 REPL（读取-评估-打印-循环）一起工作，以逐行运行代码而不需要将完整程序闪存到 micro:bit。

## 什么是 BBC micro:bit？

micro:bit（见图 1-1）是由 BBC 设计的便携式微控制器板，用于在英国的计算机教育中。它是 BBC 的“数字制造”活动（见[`www.bbc.co.uk/makeitdigital`](http://www.bbc.co.uk/makeitdigital)）的一部分，并且在全球范围内越来越受欢迎。

![images/A454859_1_En_1_Fig1_HTML.jpg](img/A454859_1_En_1_Fig1_HTML.jpg)

图 1-1

正在使用的 BBC micro:bit（图片由 micro:bit 基金会提供）

它是 BBC micro（见图 1-2）的后继产品，BBC micro 于 20 世纪 80 年代推出。你可以通过访问[`en.wikipedia.org/wiki/BBC_Micro`](https://en.wikipedia.org/wiki/BBC_Micro) 了解更多关于 BBC micro 的信息。

![images/A454859_1_En_1_Fig2_HTML.jpg](img/A454859_1_En_1_Fig2_HTML.jpg)

图 1-2

20 世纪 80 年代的 BBC micro（来源：[`en.wikipedia.org/wiki/BBC_Micro`](https://en.wikipedia.org/wiki/BBC_Micro)）

### micro:bit 上有什么？

在你开始使用 micro:bit 编程之前，你应该熟悉板上的关键特性。

图 1-3 显示了 micro:bit 板的前面。该板有四种颜色方案之一，购买板时你不知道会得到哪种颜色。

![images/A454859_1_En_1_Fig3_HTML.jpg](img/A454859_1_En_1_Fig3_HTML.jpg)

图 1-3

micro:bit 板的前视图（图片由 Kitronik 提供）

micro:bit 板的前面设计用来通过暴露以下组件与用户交互，如图 1-3 所标注：

![images/A454859_1_En_1_Fig5_HTML.jpg](img/A454859_1_En_1_Fig5_HTML.jpg)

图 1-5

SparkFun micro:bit 分线板（图片由 SparkFun Electronics 提供：[`www.sparkfun.com/products/13989`](https://www.sparkfun.com/products/13989)）

![images/A454859_1_En_1_Fig4_HTML.jpg](img/A454859_1_En_1_Fig4_HTML.jpg)

图 1-4

Kitronik 边缘连接器分线板（图片由 Kitronik 提供：[`www.kitronik.co.uk/5601b-edge-connector-breakout-board-for-bbc-microbit-pre-built.html`](https://www.kitronik.co.uk/5601b-edge-connector-breakout-board-for-bbc-microbit-pre-built.html)）

1.  按钮：有两个标记为 A 和 B 的瞬动按钮，允许你直接与你的程序交互。你可以配置它们来控制游戏或暂停和跳过播放列表中的歌曲，例如。
2.  显示屏：显示屏由 25 个表面贴装红色 LED 组成，排列成 5x5 网格，允许你显示文本、图像和动画。显示屏也可以用作环境光传感器。
3.  边缘连接器：边缘连接器上的 25 个引脚允许你连接各种传感器和执行器，访问 I/O 线，并连接到电源和地。它们包括 LED 矩阵、两个按钮、I2C 总线和 SPI。0、1、2、3V 和 GND 引脚以环形连接器的形式暴露，允许你轻松连接鳄鱼夹或香蕉夹。0、1 和 2 引脚专门用于电容式感应。所有引脚都可以通过 Kitronik 边缘连接器分线板（见图 1-4）或 SparkFun micro:bit 分线板（见图 1-5）访问。

图 1-6 显示了 micro:bit 边缘连接器的引脚排列。你将在第 4 章“使用输入和输出”中详细了解 micro:bit 边缘连接器以及如何与之一起工作。

![images/A454859_1_En_1_Fig6_HTML.jpg](img/A454859_1_En_1_Fig6_HTML.jpg)

图 1-6

micro:bit 引脚排列（图片由 micro:bit 基金会提供）

板的背面（见图 1-7）由大量电子组件和硬件组成。

![images/A454859_1_En_1_Fig7_HTML.jpg](img/A454859_1_En_1_Fig7_HTML.jpg)

图 1-7

micro:bit 板的背面视图（图片由 Kitronik 提供）

以下列表解释了可以在图 1-7 中按编号找到的板上的最重要的东西：

1.  处理器（Nordic nRF51822）：16MHz 32 位 ARM Cortex-M0 CPU，256KB 闪存，16KB 静态 RAM（[`developer.arm.com/products/processors/cortex-m/cortex-m0`](https://developer.arm.com/products/processors/cortex-m/cortex-m0)），带有 2.4GHz 蓝牙低功耗无线网络，允许你将 micro:bit 与运行 Android 和 iOS 的蓝牙启用移动设备配对。
2.  指南针（NXP/Freescale MAG3110）：允许你测量三个轴上的磁场强度。
3.  加速度计（NXP/Freescale MMA8652）：允许你测量三个轴上的加速度和运动。
4.  USB 控制器（NXP/Freescale KL26Z）：48MHz ARM Cortex-M0+ 内核微控制器，包括全速 USB 2.0 On-The-Go (OTG) 控制器，用作 USB 和主 Nordic 微控制器之间的通信接口。
5.  Micro USB 连接器：允许你将 micro:bit 板连接到计算机以闪存代码或使用 5V USB 电源为其供电。
6.  蓝牙智能天线：一个印刷天线，在 2.4GHz 频段传输蓝牙信号。
7.  RESET 按钮：允许你重置 micro:bit 并重新启动当前运行的程序或将 micro:bit 进入维护模式。
8.  电池连接器/插座：允许你使用 2AAA 电池为 micro:bit 板供电。
9.  系统 LED：黄色 LED 表示 USB 电源（常亮）和数据传输（闪烁）。它不表示电池电源。
10.  边缘连接器：包括 21 个引脚



### 购买 micro:bit

单个 micro:bit 板（见图 1-8）就足以构建你所能想象的大多数应用，但如果你打算构建本书中将要讨论的对等和无线电网络，你需要至少两块 micro:bit 板。

![images/A454859_1_En_1_Fig8_HTML.jpg](img/A454859_1_En_1_Fig8_HTML.jpg)

图 1-8

micro:bit 板

你可以从各种本地和在线卖家处购买 micro:bit 板。表 1-1 展示了通常库存 micro:bit 以及产品名称和产品页面的在线卖家列表。这些卖家通常将 micro:bit 运送到世界上的任何国家。然而，在订购之前，请与卖家联系以确认是否有任何针对你所在国家的运输限制。

表 1-1

购买 micro:bit 的地方

| 卖家 | 产品名称 | 产品页面 |
| --- | --- | --- |
| Kitronik | BBC micro:bit（仅板） | `https://www.kitronik.co.uk/5613-bbc-microbit-board-only.html` |
|   | BBC micro:bit（仅板），零售包装 | [`https://www.kitronik.co.uk/5614-bbc-microbit-board-only-retail-pack.html`](https://www.kitronik.co.uk/5614-bbc-microbit-board-only-retail-pack.html) |
| SparkFun Electronics | micro:bit 板 | [`https://www.sparkfun.com/products/14208`](https://www.sparkfun.com/products/14208) |
| Adafruit Industries | BBC micro:bit | [`https://www.adafruit.com/product/3530`](https://www.adafruit.com/product/3530) |
| Pimoroni | micro:bit 仅 | [`https://shop.pimoroni.com/products/microbit`](https://shop.pimoroni.com/products/microbit) |
| Seeed Studios | micro:bit | [`https://www.seeedstudio.com/Micro%3ABit-p-2886.html`](https://www.seeedstudio.com/Micro%3ABit-p-2886.html) |

### 购买入门套件

入门套件通常提供将 micro:bit 连接到计算机并使用电池供电所需的一切。入门套件通常包括以下部件：

*   micro:bit
*   Micro USB 线
*   电池夹
*   两节 AAA 电池（可选）

表 1-2 展示了提供具有竞争力的入门套件价格的在线卖家列表。

表 1-2

购买入门套件的地方

| 卖家 | 产品页面 |
| --- | --- |
| Kitronik | [`https://www.kitronik.co.uk/5615-bbc-microbit-starter-kit.html`](https://www.kitronik.co.uk/5615-bbc-microbit-starter-kit.html) |
| PiHut | [`https://thepihut.com/products/micro-bit-starter-kit`](https://thepihut.com/products/micro-bit-starter-kit) |
| Pi Supply | [`https://www.pi-supply.com/product/microbit-go/`](https://www.pi-supply.com/product/microbit-go/) |

图 1-9 展示了 Kitronik 的 BBC micro:bit 入门套件（[`www.kitronik.co.uk`](https://www.kitronik.co.uk)）。

![images/A454859_1_En_1_Fig9_HTML.jpg](img/A454859_1_En_1_Fig9_HTML.jpg)

图 1-9

Kitronik 的 BBC micro:bit 入门套件：（a）micro:bit（b）micro USB 线（c）电池夹（d）两节 AAA 电池。图片由 Kitronik 提供（[`www.kitronik.co.uk`](https://www.kitronik.co.uk)）

#### 购买发明家套件

发明家套件提供了一整套你需要开始构建 micro:bit 上的大多数基本到高级项目的东西。表 1-3 展示了一些在撰写本书时可用的发明家套件。

表 1-3

购买发明家套件的地方

| 卖家 | 产品名称 | 产品页面 |
| --- | --- | --- |
| Kitronik | BBC micro:bit 的发明家套件 | `https://www.kitronik.co.uk/5603-inventors-kit-for-the-bbc-microbit.html` |
|   | BBC micro:bit 与发明家套件和配件 | `https://www.kitronik.co.uk/5618-bbc-microbit-with-inventors-kit-and-accessories.html` |
| SparkFun Electronics | micro:bit 的 SparkFun 发明家套件 | [`https://www.sparkfun.com/products/14300`](https://www.sparkfun.com/products/14300) |
| Seeed Studio | micro:bit 的 Grove 发明家套件 | [`https://www.seeedstudio.com/Grove-Inventor-Kit-for-micro%3Abit-p-2891.html`](https://www.seeedstudio.com/Grove-Inventor-Kit-for-micro%3Abit-p-2891.html) |

图 1-10 展示了 Kitronik 的 BBC micro:bit 发明家套件。套件包括以下组件。

![images/A454859_1_En_1_Fig10_HTML.jpg](img/A454859_1_En_1_Fig10_HTML.jpg)

图 1-10

Kitronik 的 BBC micro:bit 发明家套件（图片由 Kitronik 提供）

*   Perspex 安装板
*   可变电阻和手指调整轴
*   塑料垫圈 10mm（2 个）
*   电池组粘性固定器
*   小型原型面包板
*   端子连接器
*   推开关（4 个）
*   电机
*   晶体管
*   红色 5mm 发光二极管（2 个）
*   橙色 5mm 发光二极管（2 个）
*   黄色 5mm 发光二极管（2 个）
*   绿色 5mm 发光二极管（2 个）
*   RGB 5mm 发光二极管
*   风扇叶片
*   2.2KΩ 电阻（5 个）
*   10KΩ 电阻（5 个）
*   47Ω 电阻（5 个）
*   BBC micro:bit 边缘连接器扩展板
*   小型光敏电阻
*   公对公跳线（10 个）
*   公对母跳线（10 个）
*   自粘性橡胶脚垫（4 个）
*   470uF 电解电容器
*   蜂鸣器
*   六角头 M3 螺丝（4 个）

### micro:bit 配件

如果你没有入门套件或发明家套件，你应该准备以下配件，并将 micro:bit 连接到计算机，然后使用电池供电的 micro:bit。

#### 电池和电池夹

你需要两节锌碳或碱性电池来为 micro:bit 供电。Kitronik 提供了两节 AAA 电池的高质量电池盒。

Kitronik 的 AAA 电池笼带 JST 连接器（见图 1-11）具有彩色编码的电源线和 JST 连接器。你可以通过访问 [`www.kitronik.co.uk/2271-2xaaa-battery-cage-with-jst-connector.html`](https://www.kitronik.co.uk/2271-2xaaa-battery-cage-with-jst-connector.html) 购买电池夹。如果你打算构建我们在第 9 章中讨论的 micro:bit 对等和无线电网络，你应该购买两个电池夹。

![images/A454859_1_En_1_Fig11_HTML.jpg](img/A454859_1_En_1_Fig11_HTML.jpg)

图 1-11

AAA 电池笼带 JST 连接器（图片由 Kitronik 提供）

#### USB 线

你需要一根 Type-A 到 Micro-B USB 线（见图 1-12）来将 micro:bit 连接到计算机。这是通常与许多手机和一些消费产品捆绑在一起的同一根线。你可以在 [`www.kitronik.co.uk/4154-1m-usb-type-a-to-micro-b-usb-noodle-cable.html`](https://www.kitronik.co.uk/4154-1m-usb-type-a-to-micro-b-usb-noodle-cable.html) 购买 1m USB Type-A 到 Micro-B USB Noodle Cable。

![images/A454859_1_En_1_Fig12_HTML.jpg](img/A454859_1_En_1_Fig12_HTML.jpg)

图 1-12

Type-A 到 Micro-B USB 线（图片由 Kitronik 提供）

#### 鳄鱼夹

你需要一些鳄鱼夹（见图 1-13）来构建不需要焊接带有环状连接器的边缘连接器引线的原型。不建议使用带有小连接器的鳄鱼夹。可以使用夹子背面的两个侧凹将电线固定。

![images/A454859_1_En_1_Fig13_HTML.jpg](img/A454859_1_En_1_Fig13_HTML.jpg)

图 1-13

鳄鱼夹（图片由 Kitronik 提供：[`www.kitronik.co.uk/2470-28mm-crocodile-clips-pack-of-50.html`](https://www.kitronik.co.uk/2470-28mm-crocodile-clips-pack-of-50.html)）

## 为 micro:bit 供电

micro:bit 由 3.3v 供电。这可以通过连接到电池连接器的合适电池或通过 USB 连接器提供。USB 控制器芯片会自动将 5v 转换为 3.3v。它也可以通过边缘连接器上的 3v 端供电，但这可能不适合初学者。

注意

micro:bit 也可以通过边缘连接器上的 3v 端供电，但这可能不适合初学者。



### 使用电池为 micro:bit 提供电能

使用两节 AAA 电池为 micro:bit 提供电能是最简单的方法，可以开始使用并了解其工作原理。您需要以下组件来使用电池为 micro:bit 提供电能：

*   两节 AAA 锌碳或碱性电池（请使用相同类型的电池，不要混合使用）
*   带有电线和夹子的 AAA 电池盒

按照以下步骤使用电池为 micro:bit 提供电能：

1.  首先，将两节电池正确方向插入电池盒中。然后，将电池盒的 JST 连接器牢固地连接到 micro:bit 的电池连接器，不要用力过猛（见图 1-14）。JST 连接器只能以正确的方式与电池连接器连接。

    ![images/A454859_1_En_1_Fig14_HTML.jpg](img/A454859_1_En_1_Fig14_HTML.jpg)

    图 1-14

    将 JST 连接器连接到电池连接器

2.  当您第一次为 micro:bit 提供电能时，预加载的演示程序将自动在 micro:bit 上运行。此程序将向您展示如何使用屏幕显示文本和图像，使用两个内置按钮，与加速度计交互，以及玩游戏。

注意

当您将新程序烧录到 micro:bit 时，演示程序将被删除。但是，您可以通过在[`https://support.microbit.org/helpdesk/attachments/19002943122`](https://support.microbit.org/helpdesk/attachments/19002943122)或本书的源代码存档中下载演示程序来再次烧录它（访问源代码➤第 1 章➤BBC-MicroBit-First-Experience-`1460979530935.hex`）。

### 使用 USB 为 micro:bit 提供电能

您需要以下组件之一来使用 USB 为 micro:bit 提供电能：

*   计算机
*   USB 电池组
*   USB 电源适配器

按照以下步骤使用计算机通过 USB 为 micro:bit 提供电能：

1.  将 USB 线的 Micro-B 连接器连接到 micro:bit 的 Micro-B 插座（见图 1-15）。

    ![images/A454859_1_En_1_Fig15_HTML.jpg](img/A454859_1_En_1_Fig15_HTML.jpg)

    图 1-15

    将 Micro-B 连接器连接到 Micro-B 插座

2.  然后，将 USB 线的 Type-A 连接器连接到您的计算机的 USB 端口（见图 1-16）。

    ![images/A454859_1_En_1_Fig16_HTML.jpg](img/A454859_1_En_1_Fig16_HTML.jpg)

    图 1-16

    将 Type-A 连接器连接到 USB 端口（图片由 Micro:bit 基金会提供）

3.  micro:bit 后面的系统 LED（见图 1-17）将亮起黄色。这表示存在 USB 电源。

    ![images/A454859_1_En_1_Fig17_HTML.jpg](img/A454859_1_En_1_Fig17_HTML.jpg)

    图 1-17

    系统 LED 指示存在 USB 电源（图片由 Kitronik 提供）

### 其他为 micro:bit 提供电能的方法

micro:bit 可以通过一些特别设计的电源供电。例如，MI:power 板可以通过 micro:bit 板的 3V 引脚供电 3V，而 Seenov 太阳能电池可以通过 micro:bit 板的 micro USB 端口供电 5V。

#### MI:power 板

MI:power 板（见图 1-18）允许您在不使用笨重的电池盒的情况下构建紧凑的原型。当您使用 micro:bit 构建可穿戴、便携和手持设备时，这非常棒，因为它使用与 micro:bit 相同的尺寸，而且当然很轻。它有一个 3V 硬币电池、一个电源开关和一个集成的蜂鸣器，可以帮助您将其用作音频输出。您可以通过访问[`https://www.kitronik.co.uk/5610-mipower-board-for-the-bbc-microbit.html`](https://www.kitronik.co.uk/5610-mipower-board-for-the-bbc-microbit.html)了解有关 MI:power 板的更多技术信息。

![images/A454859_1_En_1_Fig18_HTML.jpg](img/A454859_1_En_1_Fig18_HTML.jpg)

图 1-18

MI :power 板（图片由 Kitronik 提供）

#### Seenov 太阳能电池

Seenov 太阳能电池（见图 1-19）是使用太阳能为 micro:bit 提供电能的理想解决方案。一旦您使用太阳能板或 USB 完全充电太阳能电池，它可以为 micro:bit 提供电能五天或更长时间。充电板可以带或不带您选择的太阳能板购买。以下是产品链接。

![images/A454859_1_En_1_Fig19_HTML.jpg](img/A454859_1_En_1_Fig19_HTML.jpg)

图 1-19

Seenov 太阳能电池（图片由 Seenov 提供）

*   仅充电板：[`https://www.seenov.com/product/11/`](https://www.seenov.com/product/11/)
*   带太阳能板的充电板：[`https://www.seenov.com/product/solar-battery-bbc-microbit-wo-solar-panel/`](https://www.seenov.com/product/solar-battery-bbc-microbit-wo-solar-panel/)

### 通过 3v 引脚供电

micro:bit 可以通过边缘连接器上的 3v 引脚供电。您应该应用适当的保护措施，如稳压器，以保护 micro:bit。

例如，您可以使用 3.7v 锂聚合物电池通过 3.3v 稳压器为 micro:bit 提供电能。MCP1702 可以在 2.7V 至 13.2V 的输入电压范围内输出调节后的 3.3v。以下是构建电路所需的所有部件列表。

*   3.7v 锂聚合物电池（[`https://www.sparkfun.com/products/13813`](https://www.sparkfun.com/products/13813)）
*   MCP1702-3302E/TO 稳压器（[`http://uk.farnell.com/microchip/mcp1702-3302e-to/ic-v-reg-ldo-250ma-to-92-3/dp/1331485`](http://uk.farnell.com/microchip/mcp1702-3302e-to/ic-v-reg-ldo-250ma-to-92-3/dp/1331485)）
*   1uF 陶瓷电容器（2 个）

图 1-20 显示了电路，图 1-21 显示了电源的接线图。

![images/A454859_1_En_1_Fig21_HTML.jpg](img/A454859_1_En_1_Fig21_HTML.jpg)

图 1-21

MCP1702 3.3v 稳压器的接线图

![images/A454859_1_En_1_Fig20_HTML.jpg](img/A454859_1_En_1_Fig20_HTML.jpg)

图 1-20

带有 MCP1702 稳压器的 3.3v 稳压器电路

### 使用在线 Python 编辑器创建您的第一个程序

在 BBC micro:bit 上运行的 Python 版本称为 MicroPython。它旨在在小型微控制器板上运行，如 micro:bit。



### 使用在线 Python 编辑器进行编码

您可以使用托管在 [`python.microbit.org/editor.html`](http://python.microbit.org/editor.html) 的在线 Python 编辑器来编写 micro:bit 的 MicroPython 代码，并获取代码的二进制文件以便进行闪存。以下是您需要编写的代码以执行 MicroPython 程序。

*   一个 micro:bit
*   USB Type-A to Micro-B 线缆
*   任何具有 USB 端口和最新浏览器的现代计算机
*   互联网连接

以下步骤指导您如何使用在线 Python 编辑器编写第一个 micro:bit 程序。

1.  使用 USB 线缆将 micro:bit 连接到您的计算机。
2.  打开您喜欢的网页浏览器，并访问 [`python.microbit.org/editor.html`](http://python.microbit.org/editor.html) `#`（见图 1-22）。

![images/A454859_1_En_1_Fig22_HTML.jpg](img/A454859_1_En_1_Fig22_HTML.jpg)

图 1-22

在线 Python 编辑器

3.  删除默认程序的行，并将程序输入到编辑器中，如图 1-1 所示。

```
    from microbit import *
    display.scroll("Hello World!", delay=150, loop=True)
    列表 1-1
    显示和滚动文本
```

4.  图 1-23 显示了代码窗口。

![images/A454859_1_En_1_Fig23_HTML.jpg](img/A454859_1_En_1_Fig23_HTML.jpg)

图 1-23

代码编辑器上的“Hello World”代码

5.  第一行加载所有必要的代码，以便您可以使用 MicroPython 编程 micro:bit。
6.  `display.scroll()` 命令告诉 MicroPython 使用显示命令的滚动部分来在 LED 显示器上滚动提供的消息。
7.  延迟参数控制文本滚动的速度。`delay=150` 告诉 MicroPython 使用 150 毫秒（0.15 秒）来控制滚动速度。（回想一下，1000 毫秒等于 1 秒。）
8.  `loop=True` 告诉 MicroPython 无限重复动画。
9.  在文件名框中键入列表 1-1 并单击保存按钮，将 Python 源代码保存到您的计算机作为 .py 文件（见图 1-24）。默认情况下，源代码文件将下载并保存在您的计算机的下载文件夹中。编辑器将自动将文件名中的任何空格替换为下划线。因此，您将得到一个名为列表 _1-1.py 的文件。

![images/A454859_1_En_1_Fig24_HTML.jpg](img/A454859_1_En_1_Fig24_HTML.jpg)

图 1-24

保存 Python 源文件 (.py)

10.  单击下载按钮下载您的代码的列表 _1-1.hex 文件，这是一个二进制文件，并将其下载到您的计算机（见图 1-25）。对于 Windows 和 Mac，默认下载位置是“下载”文件夹。

![images/A454859_1_En_1_Fig25_HTML.jpg](img/A454859_1_En_1_Fig25_HTML.jpg)

图 1-25

下载/保存二进制文件 (.hex)

11.  当您将 micro:bit 连接到 Windows 或 Mac 时，计算机将 micro:bit 的内部存储识别为可移动磁盘，并显示为“MICROBIT”。如果您使用 Windows，micro:bit 驱动器可以在“设备和驱动器”下找到，对于 Mac，它可以在“设备”下找到。注意：请注意，micro:bit 驱动器的容量约为 8MB，文件系统为 FAT。作为最佳实践，在从计算机拔出之前，请从操作系统弹出驱动器。
12.  将下载的列表 _1-1.hex 文件从“下载”文件夹拖放到 micro:bit 驱动器（见图 1-26）。在传输过程中，micro:bit 后面的 LED 会闪烁，这只需要几秒钟。一旦闪烁停止，您的代码就上传成功了。注意：浏览器还可能要求您指定 .hex 文件的保存位置。如果这样做，请直接将文件保存到 micro:bit。

![images/A454859_1_En_1_Fig26_HTML.jpg](img/A454859_1_En_1_Fig26_HTML.jpg)

图 1-26

将 .hex 文件复制到 micro:bit 注意：一旦您的 .hex 文件被用来编程 micro:bit，它将自动从驱动器中删除。

13.  复制操作完成后，程序将自动启动。如果闪烁 .hex 文件后程序没有启动，请按 RESET 按钮启动它。

注意

当黄色 LED 停止闪烁时，micro:bit 将重新启动，您的代码将运行。如果出现错误，您将在设备显示上看到一条有用的消息滚动。

### 使用 Mu 进行编码

Mu 是您可以使用来为 micro:bit 编写 MicroPython 程序的最简单的 Python 编辑器之一。它是一个跨平台编辑器，可在 Windows、OSX、Linux 和 Raspberry Pi 上运行。Mu 的主要优势是它包含 REPL，这允许您逐行运行代码，而无需将整个程序闪存到 micro:bit。

Mu 编辑器可在 [`codewith.mu/`](https://codewith.mu/) 下载，适用于 Windows、OSX、Linux 和 Raspberry Pi。对于 Windows，您将获得一个可执行文件，可以直接运行而无需在操作系统上安装。在撰写本文时，Windows 上 Mu 的最新版本为 0.9.13。您还可以直接从 [`github.com/mu-editor/mu/releases/download/v0.9.13/mu-0.9.13.win.exe`](https://github.com/mu-editor/mu/releases/download/v0.9.13/mu-0.9.13.win.exe) 下载。

运行下载的 Mu 可执行文件（`mu-x.x.xx.win.exe`），您将获得如图 1-27 所示的 Mu 代码编辑器。

1.  使用 Mu 编辑器编写列表 1-2 中所示的 MicroPython 代码。

    ```
    from microbit import *
    display.scroll("Hello World!", delay=150, loop=True)
    列表 1-2
    显示和滚动文本
    ```

2.  完成此操作后，您可以使用工具栏中的保存按钮将 MicroPython 源代码保存为 .py 文件到计算机（见图 1-28）。

    ![images/A454859_1_En_1_Fig28_HTML.jpg](img/A454859_1_En_1_Fig28_HTML.jpg)

    图 1-28

    保存按钮

3.  您还可以使用工具栏中的闪存按钮直接将二进制文件（.hex 文件）闪存到 micro:bit（见图 1-29）。

    ![images/A454859_1_En_1_Fig29_HTML.jpg](img/A454859_1_En_1_Fig29_HTML.jpg)

    图 1-29

    闪存按钮

4.  检查按钮可用于在将其闪存到 micro:bit 之前检查代码中的错误（见图 1-30）。

    ![images/A454859_1_En_1_Fig30_HTML.jpg](img/A454859_1_En_1_Fig30_HTML.jpg)

    图 1-30

    检查按钮

![images/A454859_1_En_1_Fig27_HTML.jpg](img/A454859_1_En_1_Fig27_HTML.jpg)

图 1-27

Mu 代码编辑器



## 使用 Mu 与 REPL

如前所述，您可以使用 Mu 逐行运行代码，而无需将整个程序闪烁到 micro:bit 上。这被称为 REPL（读取-评估-打印-循环）。

为了使 REPL 在 Windows 上工作，您应该安装 mbed Windows 串行端口驱动程序。驱动程序可以从[`developer.mbed.org/handbook/Windows-serial-configuration`](https://developer.mbed.org/handbook/Windows-serial-configuration)下载。

使用 REPL 运行列表 1-3 中的代码。

1.  在使用 REPL 接口之前，必须在 microbit 上烧录一个空的 MicroPython 代码。这可以通过首先点击工具栏上的“新建”按钮，然后点击“烧录”按钮来完成。
2.  然后点击工具栏上的 Repl 按钮，打开一个交互式外壳（见图 1-31）。

    ![images/A454859_1_En_1_Fig31_HTML.jpg](img/A454859_1_En_1_Fig31_HTML.jpg)

    图 1-31

    Repl 按钮

3.  输入程序的 第一行，`from microbit import *`，然后按 Enter（见图 1-32）。

    ![images/A454859_1_En_1_Fig32_HTML.jpg](img/A454859_1_En_1_Fig32_HTML.jpg)

    图 1-32

    在交互式外壳中编写

4.  然后输入第二行，`display.scroll("Hello from Mu REPL", delay=150, loop=True)`，然后再次按 Enter（见图 1-33）。

    ![images/A454859_1_En_1_Fig33_HTML.jpg](img/A454859_1_En_1_Fig33_HTML.jpg)

    图 1-33

    在交互式外壳中编写

5.  “Hello from Mu REPL” 文本将不断在 micro:bit LED 屏幕上滚动。

```
from microbit import *
display.scroll(“Hello from Mu REPL”, delay=150, loop=True)
列表 1-3
使用 REPL 在 micro:bit 上执行代码
```

## 摘要

现在您已经知道如何使用 micro:bit 和在线 Python 编辑器以及 Mu 编辑器设置您的开发环境。您还学习了如何使用 Mu 编辑器中的 REPL 运行 MicroPython 代码，而无需将整个程序闪烁到 micro:bit 上。

下一章将介绍如何在 micro:bit 显示器上显示图像和构建动画。

