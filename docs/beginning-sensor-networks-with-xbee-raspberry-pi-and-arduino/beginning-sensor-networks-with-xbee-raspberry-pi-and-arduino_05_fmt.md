# 5. 基于 Raspberry Pi 的传感器节点

使用 XBee 模块和微控制器托管传感器是构建传感器网络的经济方式。但是，当你需要的计算能力超过微控制器所能提供的时，你该怎么办？如果你需要将数据转换为不同的格式，将数据纳入应用程序中，或者打印传感器数据的硬拷贝，你该怎么办？在这些情况下，你可能需要一个具有更多处理能力、允许使用常用应用程序、允许使用脚本语言并能够访问外围设备的计算机。

尽管个人电脑相对便宜，但在传感器网络中使用个人电脑有几个明显的缺点——尤其是在作为传感器节点时。如果传感器位于电源不可靠或不可用、存在过热风险或根本无法安装个人电脑的区域，你必须将数据传输到另一个节点进行处理，或者将其本地存储并在以后处理。

然而，将个人电脑作为传感器节点使用还有一个限制：个人电脑没有通用的输入/输出（I/O）端口。你可以购买用于收集数据的扩展卡，但这些通常是为服务器或台式电脑设计的。如果你考虑电脑和数据收集卡的成本，传感器节点的成本就变得不经济了。

那么，在这种情况下你该怎么办？如果只有一种低成本的电脑，它具有足够的处理能力和内存，使用标准外围设备，支持可编程 I/O 端口^(³⁶)，并且具有小型化设计。这正是 Raspberry Pi 所能做到的。

本章探讨了如何开始使用 Raspberry Pi，包括如何使用该系统和如何使用 I/O 端口读取传感器。你还探索了几种类型的传感器，并检查了从它们读取数据的不同方式。

> **注意**
> 我们将涵盖 Raspberry Pi 3B 和最新的 Raspberry Pi 4B。你可以使用这两种电脑来完成本书中的项目，但大多数图示都是基于 Raspberry Pi 3B 和 3B+。幸运的是，3B、3B+和 4B 板上的所有 GPIO 连接都是相同的。

## 什么是 Raspberry Pi？

Raspberry Pi 是一款小型、经济实惠的个人电脑。尽管它没有 RAM（随机访问内存）扩展的能力，也没有内置设备，如 CD、DVD 和硬盘驱动器^(³⁷)，但它拥有简单个人电脑所需的一切。也就是说，它有四个 USB 端口（Raspberry Pi 3 有 2.0 端口，Raspberry Pi 4B 有两个 USB 2.0 端口和两个 USB 3 端口），一个以太网端口，HDMI 视频输出，甚至还有一个音频连接器用于声音。

Raspberry Pi 有一个 SD 卡驱动器^(³⁸)，你可以用它来启动计算机进入多种 Linux 操作系统之一。你只需要一根 HDMI 线和一个显示器（或带有 HDMI 到 DVI 适配器的 DVI 线和一个显示器），一个 USB 键盘和鼠标，以及一个 5V 电源，你就可以开始使用了。

> **注意**
> 截至本书编写时，Raspberry Pi 4B 无法从 USB 驱动器启动。博客文章建议这项功能很快就会提供。当它可用时，你可以通过将操作系统移动到 USB 驱动器来创建一个更快的启动系统。

你也可以使用电脑上的 USB 端口为 Raspberry Pi 供电。在这种情况下，你需要一根 USB A 公到 micro-USB B 公电缆（Raspberry Pi 3B）或 USB A 公到 USB-C 公电缆。将 A 端插入电脑的 USB 端口，将 micro-USB B/USB-C 端插入 Raspberry Pi 的电源端口。

该板有多种版本，裸板价格低至 35.00 美元。较新的 Raspberry Pi 4B 有 1GB、2GB、4GB 或 8GB 的版本（只有内存不同），价格从 35.00 美元到 65.00 美元不等。你可以在电子供应商如 SparkFun 和 Adafruit 的网站上购买。一些 Best Buy 零售商已经开始销售 Raspberry Pi 4B 2GB 板以及基本配件（例如，外壳、电源）。大多数在线供应商提供大量经过测试和验证的与 Raspberry Pi 兼容的配件。这些包括小型显示器、迷你键盘，甚至还有用于安装电路板的机箱。

在本节中，你将探索 Raspberry Pi 的起源，参观硬件连接，并了解使用 Raspberry Pi 开始所需的配件。

### 荣耀起源

树莓派的设计初衷是为了探索计算机科学领域的话题。设计者看到了提供价格低廉、易于获取的计算机的需求，这些计算机可以编程以与伺服电机、显示设备和传感器等硬件进行交互。他们还希望打破必须花费数百美元购买个人电脑的格局，从而使计算机能够服务于更广泛的受众。

设计者观察到，进入计算机科学课程的学生们的经验正在下降。学生们进入学术生涯时，在编程或硬件方面几乎没有或没有经验，而是对互联网技术和应用了如指掌。其中一个被引用的促成因素是个人电脑成本更高、技术更复杂，这意味着家长们不愿意让孩子们在家庭电脑上进行实验。

这对学术机构提出了挑战，它们必须调整课程以使计算机科学对学生们更具吸引力。由于学生们对底层硬件和软件主题缺乏兴趣或能力，他们不得不放弃这些课程。学生们不再愿意学习计算机科学的根本，如汇编语言、操作系统、计算理论以及并发编程。相反，他们希望学习高级语言来开发应用程序和 Web 服务。因此，一些学术机构不再提供基础计算机科学课程.^(³⁹)

为了对抗这一趋势，树莓派的设计者认为，有了合适的平台，年轻人可以像在 PC 需要投入更多学习系统并编程以满足需求的日子里一样，重新回到个人电脑的实验中。例如，备受尊敬的 Commodore 64、Amiga 以及早期的苹果和 IBM PC 电脑，软件提供非常有限。拥有这些机器中的一批，我在很小的年纪就接触到了编程的奇妙和发现.^(⁴⁰)

> **为什么叫树莓派？**
> 这个名字部分来源于设计委员会的贡献，部分是为了继续以水果命名新计算平台的传统（想想看）。Pi 部分来自 Python，因为设计者打算让 Python 成为编程计算机的首选语言。然而，其他编程语言的选择也是可用的。

树莓派旨在提供一个价格低廉的平台，鼓励实验。以下章节将探讨更多关于树莓派的内容，包括可用的型号、所需的配件以及购买板子的地方。

### 型号

目前，树莓派板子有两种型号分类：Model A 和 Model B。早期的 Model A 板子是第一种大规模生产的板子，具有 256MB 的 RAM、一个 USB 端口，没有以太网端口。紧接着是第一个 Model B 板子，具有 512MB 的 RAM、两个 USB 端口和一个以太网端口。图 5-1 显示了 Model A 板子的 3 版本变体，指定为树莓派 3A+。

![图 5-1](img/313992_2_En_5_Fig1_HTML.jpg)

图 5-1 树莓派 3A+（由树莓派基金会提供）

> **“+”符号代表什么？**
> 型号指定中的“+”符号表示它是同一版本的更新版本，只是进行了一些改进。例如，3B+包括一个稍微快一点的处理器和许多小的改进。通常，板子实际上是相同的，你可能不会注意到任何区别，但如果你想要“最新”或“更好”的板子，你将想要带有“+”指定的板子。

图 5-2 显示了 3 版本 Model B 板子的指定为树莓派 3B+。注意板子稍微大一些，并且有更多的连接。

![图 5-2](img/313992_2_En_5_Fig2_HTML.jpg)

图 5-2 树莓派 3B+（由树莓派基金会提供）

图 5-3 显示了最新型号的 Model B 板子，指定为树莓派 4B。该图描述了从 3B+型号的一些改进，包括更多的 RAM、USB-C 电源、两个 HDMI 端口和 USB 3 支持。此外，它是迄今为止最快的树莓派电脑！

![图 5-3](img/313992_2_En_5_Fig3_HTML.jpg)

图 5-3 树莓派 4B（由树莓派基金会提供）

你通常可以在在线零售商和拍卖网站上以略低于树莓派 3B+板子的价格找到树莓派 3A+。最新的树莓派 4B 仍然需求旺盛，因此你可能需要为这些板子支付更高的价格，但四处寻找提供建议零售价为 35 美元（1GB）、45 美元（2GB）、55 美元（4GB）或 91 美元（8GB）的零售商。如果你计划使用树莓派进行实验，并且不需要额外的内存来运行内存密集型应用程序，你可以使用树莓派 3A+。

> **提示**
> 建议使用树莓派 3B+或最新的树莓派 4B 来完成本书中的项目。本章和剩余章节中的示例使用 Model B 变体——要么是树莓派 3B+，要么是 4B。

### 板上之旅

Raspberry Pi 板的大小略大于一副扑克牌，其中包含多个端口用于连接设备。本节将带您参观该板。如果您想跟随您的板进行操作，请将 Raspberry Pi 标志面朝上握住。我将按顺时针方向绕板工作。图 5-4 展示了带有所有主要连接器标签的板的示意图。

![图 5-4](img/313992_2_En_5_Fig4_HTML.jpg)

图 5-4 Raspberry Pi 3B+（由 Raspberry Pi 基金会提供）

在靠近侧面的中心，您可以看到一个`HDMI`连接器。`HDMI`连接器的左侧是微型`USB`电源连接器，右侧是摄像头连接器和音频连接器。电源连接器在有些板上被认为是有点脆弱的，因此请小心插拔它。在使用`Raspberry Pi`时，请确保不要对这条电缆施加额外压力。

在板的左侧，我们看到`WiFi`芯片的安装位置。在板的底部是微型`SD`卡连接器的位置。有趣的是，大多数外壳都没有设计用来保护微型`SD`卡。安装后，微型`SD`卡会突出几厘米。

在板的另一侧是通用输入/输出（`GPIO`）引脚头（20个引脚的双排），可以用来连接传感器和其他设备。您将在本章后面使用这个连接器。

在板的右侧有四个`USB`连接器和以太网连接器。将外部供电的`USB`集线器连接到`Raspberry Pi`的`USB`端口可以为某些板供电，但建议您使用连接到微型`USB`连接器的专用电源。

注意

由于板子很小，因此很容易将其放在不稳定的地点，如移动车辆或杂乱的桌子上。请确保您的`Raspberry Pi`位于安全的位置。微型`USB`电源和微型`SD`卡插槽似乎是最容易损坏的。⁴¹

花点时间检查板的顶部和底部。如您所见，组件安装在两侧。这与大多数只有一侧有组件的板子不同。`Raspberry Pi`在两侧安装组件的主要原因是它使用多层进行走线。这使得板子可以更小，并允许使用两个表面安装其组件。这可能是考虑使用外壳的最有说服力的原因——保护板底部的组件，从而避免短路和板子损坏。

### 必需的配件

`Raspberry Pi`以无外壳、无电源或外围设备的裸系统板形式出售。根据您计划如何使用`Raspberry Pi`，您需要一些常见的配件。如果您像我一样一直在积累备用件，那么快速翻找您的储藏室可能会找到您需要的多数东西。

如果您想以控制台模式（无图形用户界面）使用`Raspberry Pi`，则需要一个`USB`电源（`Raspberry Pi 4B`使用`USB-C`），一个键盘，以及一个`HDMI`电缆和显示器。电源的最小额定功率应为`2500mA`或更高，用于`Raspberry Pi 3B`和`3B+`板，以及`3000mA USB-C`（15瓦）或更高，用于`Raspberry Pi 4B`。如果您想使用带图形用户界面的`Raspberry Pi`，还需要一个鼠标。

如果您必须购买这些物品，请坚持使用常见品牌和型号，避免带有额外功能的设备。例如，避免使用最新的多功能键盘和鼠标。这些设备可能需要驱动程序，而这些驱动程序可能不适用于`Raspberry Pi`的各种操作系统选择。

您还必须拥有一张微型`SD`卡。我建议使用`16GB`或更高版本。回想一下，微型`SD`卡是唯一可用的板载存储介质。您需要将操作系统放在卡上，您创建的任何文件也将存储在卡上。

如果您想在应用程序中使用声音，您还需要一套接受标准`3.5mm`音频插孔的带电源扬声器。最后，如果您想将`Raspberry Pi`连接到互联网，您需要访问`WiFi`接入点或以太网集线器。

### 推荐的配件

我强烈建议至少添加一些小型橡胶或硅胶自粘垫，以防止板子接触桌面。在板的底部有许多尖锐的刺，可能会接触到导电材料，这可能导致短路，甚至更糟的是，损坏`Raspberry Pi`。这些垫子可以在大多数家居装修和五金店找到。

如果您计划将板子从一个房间移动到另一个房间，或者您想确保您的`Raspberry Pi`能够很好地防止意外损坏，您应该考虑购买一个外壳来容纳板子。有许多外壳可供选择，从简单的卡扣式模型到激光切割丙烯酸或甚至铣削铝制模型。以下列表包括几个优秀的选择，包括供应商链接。

#### Pi Tin

`SparkFun`的`Pi Tin`是一个基本、透明的两件套外壳，可以卡扣式连接。它使用光管使读取状态`LED`更容易，并为`GPIO`引脚头提供切口。它价格低廉，是预算型用户的绝佳选择。它是为`Raspberry Pi 3B+`设计的。图5-5展示了`SparkFun`的`Pi Tin`（[`www.sparkfun.com/products/13103`](http://www.sparkfun.com/products/13103)）。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig5_HTML.jpg](img/313992_2_En_5_Fig5_HTML.jpg)

图5-5

`Pi Tin`（由`SparkFun`提供）

`Raspberry Pi 4B`铝制散热器外壳

`SparkFun`的`Raspberry Pi 4B`铝制散热器外壳是一个为`Raspberry Pi 4B`设计的优质金属外壳，带有散热器。它由两块带有内置散热垫的金属片组成，可以螺栓连接。这是一个简约设计，不会使板子变得很大（但更重）。它比基本塑料外壳贵一些，提供更好的散热和保护，对我来说，它看起来也比其他外壳更好。图5-6展示了`SparkFun`的铝制散热器外壳（[`www.sparkfun.com/products/15773`](http://www.sparkfun.com/products/15773)）。我还见过这种设计的版本，如果需要额外的散热，顶部有一个或两个风扇。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig6_HTML.jpg](img/313992_2_En_5_Fig6_HTML.jpg)

图5-6

`Raspberry Pi 4B`铝制散热器外壳（由`SparkFun`提供）

#### Pibow Coupé

`Pibow Coupé`（[`www.adafruit.com/products/2083`](http://www.adafruit.com/products/2083)）可在`Adafruit`及其他供应商处购买，并为`Raspberry Pi 3B+`和`4B`提供多种颜色（也有适用于其他`Raspberry Pi`板的版本）。它由亚克力板制成，但排列成新颖的切片图案。组装`Pibow`时，您将`Raspberry Pi`放在底板上，然后堆叠层，最后用顶板完成。关键层为所有端口提供开孔，包括`GPIO`头。四个尼龙固定件将外壳固定为一个整体。组装完成后，外壳看起来很棒，非常坚固。图5-7展示了`Adafruit`的`Raspberry Pi 3B+ Pibow Coupé`。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig7_HTML.jpg](img/313992_2_En_5_Fig7_HTML.jpg)

图5-7

`Pibow Coupé`（由`Adafruit`提供）

提示

如果您对这些外壳或美学选择都不满意，您可以在`Adafruit`的[`www.adafruit.com/category/395`](http://www.adafruit.com/category/395)找到众多选项。您肯定能在那里找到您想要的！

除了外壳外，您还应该考虑购买（或从备用件中取出）一个带电的`USB`集线器。`USB`集线器电源模块应为`2500mA`或更高（有些人建议您只需要`1500mA`，但更多更好，尤其是如果您想将`USB`设备连接到您的板上）。如果您计划使用大量功耗的`USB`设备，如`USB`硬盘或`USB`软导弹发射器，则需要带电集线器。

#### 购买地点

`Raspberry Pi`在欧洲已经上市一段时间了。找到它变得越来越容易，但非常少的实体店有库存。幸运的是，许多在线零售商都有库存，以及许多与`Raspberry Pi`兼容的配件。以下是一些更受欢迎的在线零售商及其`Raspberry Pi`目录链接：

*   `SparkFun`（[`www.sparkfun.com/categories/233`](http://www.sparkfun.com/categories/233)）

*   `Adafruit`（[`www.adafruit.com/category/105`](http://www.adafruit.com/category/105)）

*   `PiShop.us`（[`www.pishop.us`](http://www.pishop.us)）

*   `The PiHut`（国际运输）（[`www.thepihut.com`](http://www.thepihut.com)）

下一节将介绍一个关于如何开始使用`Raspberry Pi`的简短教程。如果您已经学会了如何使用`Raspberry Pi`，您可以跳到下一节，开始学习如何将传感器连接到您的板子上。

## Raspberry Pi 教程

`Raspberry Pi`是一款功能强大且多功能的个人电脑。您可能会想将其视为玩具或严重受限的平台，但这远非事实。通过添加`USB`、`WiFi`、以太网和`HDMI`视频等板载外围设备，`Raspberry Pi`拥有您需要的所有轻量级桌面电脑功能。这对于配备`2GB`、`4GB`或`8GB RAM`的`Raspberry Pi 4B`来说尤其如此——这些非常适合桌面电脑！

此外，如果您考虑`GPIO`头的添加，`Raspberry Pi`就不仅仅是一个简单的桌面电脑，它还履行了作为旨在促进硬件实验的计算机系统的角色。

以下几节将简要介绍如何开始使用您的新 Raspberry Pi，从裸板到完全可操作的平台的步骤。许多优秀的作品对此主题进行了更详细的介绍。如果您遇到困难或想了解更多关于开始使用 Raspberry Pi 以及更多关于 Raspbian 操作系统，请参阅 B. Schell 的《使用 Raspberry Pi 进行计算》（Apress，2019）。如果您想了解更多关于在硬件项目中使用 Raspberry Pi 的信息，一个优秀的深入资源是 W. Gay 的《高级 Raspberry Pi》（Apress，2018）。

### 开始使用

如“所需配件”部分所述，您需要一个 microSD 卡（建议 16GB），一个额定为 2500mA 或更好的 USB 电源，带有公 micro-USB 连接器（或 Raspberry Pi 4B 的 USB-C），一个键盘，一个鼠标（可选），以及一个 HDMI 线和显示器或带有 HDMI 适配器的 DVI 显示器。然而，在您可以将这些设备插入 Raspberry Pi 并享受其卓越性能之前，您需要为 microSD 卡创建一个引导镜像。

### 安装引导镜像

安装引导镜像的过程包括选择镜像、下载它，然后将它复制到您的 microSD（因此简单地称为 SD）卡上。以下几节详细介绍了涉及到的步骤。

#### 选择镜像

您需要做的第一件事是决定您想使用哪个操作系统变体。有几个优秀的选择，包括标准的 Raspbian “buster” 变体。每个都作为名为镜像或卡镜像的压缩文件提供。您可以在 Raspberry Pi 基金会下载页面找到推荐镜像及其下载链接：[`www.raspberrypi.org/downloads`](http://www.raspberrypi.org/downloads)。以下是一些网站上可用的镜像：

*   *Raspbian Buster*：基本或默认镜像。它基于 Debian，包含图形用户界面、开发工具和基本的多媒体功能。

*   *Ubuntu MATE*：提供完整的、熟悉的（如果您了解 Ubuntu），桌面环境，用于基本的桌面计算。

*   *Ubuntu Core*：一个强化版的 Ubuntu 核心操作系统，适用于对安全性要求很高的用途。

*   *Ubuntu Server*：Ubuntu 服务器的简化版本，用于运行服务器应用程序。

如果您是 Raspberry Pi 的初学者，应使用 Raspbian 镜像。此镜像也推荐用于本书中的示例。

为 Raspberry Pi 制作镜像有两种方法。最简单的方法是使用名为 New Out Of the Box Software（NOOBS）的特殊引导加载程序，它用于帮助简化板子的设置。另一种方法是下载特定的镜像，并使用该镜像格式化 SD 卡。以下几节将向您展示这两种方法。

#### 使用 NOOBS 安装

到目前为止，这是构建 SD 卡最简单的方法。你只需要下载并解压 NOOBS，格式化 SD 卡，然后将文件复制到 SD 卡上。一旦从 NOOBS 启动，你将指导安装默认操作系统（Raspbian）或你选择的另一个操作系统（需要额外下载）。

有一些优秀的资源可以帮助你学习如何使用 NOOBS 安装 Raspbian。在[`www.raspberrypi.org/help/videos/#noobs-setup`](http://www.raspberrypi.org/help/videos/%2523noobs-setup)有一个很好的视频。

还有一个完整的设置指南，逐步指导你完成这个过程。请参阅`projects.raspberrypi.org/en/projects/raspberry-pi-setting-up`。对于那些完全不了解 Raspberry Pi 或从未进行过任何格式化或 SD 卡设置的人来说，这些链接是必看的。然而，我将在这里总结步骤，供那些熟悉在 PC 上工作的人参考：

1. 从[`www.raspberrypi.org/downloads/noobs/`](http://www.raspberrypi.org/downloads/noobs/)下载 NOOBS 二进制文件。有两个选项：一个较小的版本，在安装过程中会从互联网下载，另一个较大的版本包含 Raspbian 镜像。如果你有慢速的互联网连接或在安装过程中无法连接到互联网，你应该选择包含 Raspbian 的版本（而不是 Lite 版本）。这是一个可以下载和解压的 Zip 文件。

2. 你必须格式化 SD 卡。为了获得最佳结果，请使用 16GB 或 32GB 的卡。你可以使用任何你想要的程序，但我发现最好的是下载 SDFormatter，从[`www.sdcard.org/downloads/formatter/index.html`](http://www.sdcard.org/downloads/formatter/index.html)获取，它适用于大多数平台。

3. 接下来，找到你之前解压的 NOOBS 存档中的文件，并将所有文件复制到 SD 卡上。

4. 将 SD 卡插入你的 Raspberry Pi；连接你的鼠标、键盘和显示器；然后开机。

5. 按照屏幕上的说明安装 Raspbian。

就这样！再次强调，在线教程和视频要详细得多，但现在你已经对过程有了大致的了解，遵循在线教程将会非常容易。

#### 安装 Raspbian

如果你想将 Raspbian 安装到 SD 卡上或不想使用 NOOBS，你可以从[`www.raspberrypi.org/downloads/raspbian/`](http://www.raspberrypi.org/downloads/raspbian/)下载 Raspbian。对于这本书，你应该选择名为“Raspbian Buster with desktop and recommended software”的版本。与 NOOBS 选项不同，这个文件是一个可启动的镜像文件，需要在 SD 卡上构建一个新的可启动镜像。

提示

请参阅[`www.raspberrypi.org/documentation/installation/installing-images/README.md`](http://www.raspberrypi.org/documentation/installation/installing-images/README.md)，了解如何为 Raspberry Pi 安装镜像的教程。

一旦你下载了镜像，首先解压文件，然后将镜像传输（有时称为“写入”）到你的 SD 卡上。有各种方法可以做到这一点。以下几节描述了针对各种平台的一些简化方法。你必须将 SD 卡读卡器/写卡器连接到你的电脑。一些系统有内置的 SD 卡驱动器（联想笔记本电脑、苹果笔记本电脑和台式机等）。

##### Windows

要在 Windows 上创建 SD 卡镜像，你可以使用 Launchpad 上的 Win32 Disk Imager 软件([`https://launchpad.net/win32-image-writer`](https://launchpad.net/win32-image-writer))。下载此文件，并在你的系统上安装它。如果你还没有解压镜像，请先解压，然后将 SD 卡插入 SD 卡读卡器/写卡器。启动 Win32 Disk Imager 应用程序，在顶部框中选择镜像，然后点击*写入*以将镜像复制到 SD 卡。

注意

复制过程会覆盖 SD 卡上现有的任何内容，所以请务必先将那些照片复制到你的硬盘上！

##### Mac OS X

要在 Mac 上创建 SD 卡镜像，请下载镜像并解压。将 SD 卡插入 SD 卡读卡器/写卡器。确保卡已格式化为 FAT32。接下来，打开系统报告。（提示：使用*Apple*菜单➤*关于本机。）

如果你有内置的卡读卡器，请点击卡读卡器，或者通过*USB*菜单导航并找到 SD 卡。注意磁盘号。例如，它可能是`disk4`。

接下来，打开*磁盘工具*并卸载 SD 卡。你需要这样做，以便允许*磁盘工具*挂载并连接到卡。现在事情变得有些复杂。打开终端，并运行以下命令，用 n 替换磁盘号，用`<image_file>`替换路径和镜像文件的名称：

```
sudo dd if= of=/dev/diskn bs=1m
```

此时，你应该看到磁盘驱动器指示灯闪烁（如果有），你需要耐心等待。这一步可能需要一段时间，没有用户反馈。当命令提示符再次出现时，你知道它已经完成了。

##### Linux

要使用 Linux 创建 SD 卡镜像，你需要知道 SD 卡读卡器的设备名称。执行以下命令以查看当前挂载的设备：

```
df -h
```

接下来，插入 SD 卡或连接卡读卡器，等待系统识别它。再次运行命令：

```
df -h
```

花点时间检查列表，并与第一次执行进行比较。那个“额外”的设备是你的 SD 卡读卡器。注意设备名称，例如，`/dev/sdc1`。数字是分区号。所以，`/dev/sdc1`是分区 1，设备是`/dev/sdc`。接下来，卸载设备（我将使用前面的例子）：

```
umount /dev/sdc1
```

使用以下命令写入镜像，用`<device>`替换设备名称，用`<image_file>`替换路径和镜像文件的名称（例如，`/dev/sdc`和`my_image.img`）：

```
sudo dd bs=4M if= of=
```

此时，你应该看到磁盘驱动器指示灯闪烁（如果有），你可能需要耐心等待。这一步可能需要一段时间，没有用户反馈。当命令提示符再次出现时，你知道它已经完成了。

### 启动

要启动 Raspberry Pi，请插入带有新镜像的 SD 卡，并连接外围设备。最后再连接 USB 电源。因为 Raspberry Pi 没有开/关机开关，所以一旦供电，它就会立即启动。以下将描述您将看到并遵循的过程，以首次启动 Raspbian。设置步骤只执行一次（但您可以在以后更改设置）。

当您打开 Raspberry Pi 的电源时，系统会引导并开始加载操作系统。您会看到一个长列表的语句，这些语句在加载过程中传达每个子系统的状态，然后是一个欢迎横幅。您不必尝试阅读或甚至理解所有显示的行，^(⁴²) 但您应该注意任何错误或警告。

您还可能看到有关调整启动设备大小的消息，并且您的 Raspberry Pi 可能会重新启动。这是自动的，无需担心。实际上，这是确保启动卷扩展到您的 microSD 支持的最大大小。当启动序列完成时，您将看到如图 5-8 所示的 Raspbian 桌面。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig8_HTML.jpg](img/313992_2_En_5_Fig8_HTML.jpg)

图 5-8

Raspbian 桌面

请注意，桌面中心有一个对话框打开。这些步骤在首次启动时只会执行一次。步骤包括以下内容：

*   *欢迎来到 Raspberry Pi*：点击 *下一步* 开始设置。您可以取消并稍后运行设置。

*   *设置国家*：选择您的国家、语言和时区。点击 *下一步* 继续操作。

*   *设置密码*：选择默认用户的密码。点击 *下一步* 继续操作。

*   *设置屏幕*：如果您的屏幕在边缘显示黑色矩形，您可以在下一次启动时勾选复选框，使视频适配器正确同步。点击 *下一步* 继续操作。

*   *选择 WiFi 网络*：选择要连接的 WiFi 访问点以连接到互联网。您可以点击 *跳过* 跳过此步骤或点击 *下一步* 继续操作。

*   *更新软件*：如果您已连接到互联网，您可以下载并安装 Raspbian 的更新。这强烈推荐，当您选择此选项时，您将进入几个额外的信息对话框，显示更新的进度。您可以点击 *跳过* 跳过此步骤。完成操作后，点击 *下一步* 继续操作。

*   *设置完成*：设置已完成。点击 *下一步* 继续操作，如果您选择了需要重新启动的任何选项，系统将立即重新启动。

图 5-9 显示从左上角开始，向左到右的每个步骤。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig9_HTML.jpg](img/313992_2_En_5_Fig9_HTML.jpg)

图 5-9

首次启动设置序列

当系统下次启动时，您将看到已配置设置的自定义 Raspbian 桌面。如果您设置了 WiFi 连接，它将自动重新连接。很好。

#### SD 卡的保养和喂养

想象一下这个场景。您正在创建文件、下载文档等。您的生产力很高，您正在享受您的新低成本、超级酷的 Raspberry Pi。现在想象电源线意外地从墙上踢出来，您的 Raspberry Pi 失去了电源。没什么大不了的，对吧？嗯，大多数时候。

SD 卡不如您的硬盘耐用。您可能已经知道，突然关闭 Linux 系统是不明智的，因为这样做可能会导致文件损坏。嗯，在 Raspberry Pi 上，它可能会导致您的磁盘镜像完全丢失。症状范围从轻微的读取错误到无法引导或加载引导程序上的镜像。这可能会发生——其他人已经报告过这种情况发生不止一次。

这并不是说所有 SD 卡都有问题，也不是说 Raspberry Pi 有问题。意外断电导致的损坏是媒体类型的一种副作用。有些人报告说，某些 SD 卡比其他 SD 卡更容易出现这种情况。您可以做的最好的事情是使用已知与 Raspberry Pi 兼容的 SD 卡，并确保使用 `sudo shutdown -h now` 命令关闭系统——永远不要以任何其他方式关闭系统。

您还可以备份您的 SD 卡。有关详细信息，请参阅[备份您的 SD 卡](http://elinux.org/RPi_Beginners#Backup_your_SD_card)。

提示

如果您在使用 Raspberry Pi 时需要任何帮助，在[www.raspberrypi.org/help/](http://www.raspberrypi.org/help/) 有非常有帮助的文章，官方文档在[www.raspberrypi.org/documentation/](http://www.raspberrypi.org/documentation/)。

### GPIO 引脚映射

树莓派有一个特殊的硬件功能，称为通用输入/输出（GPIO）引脚。它位于板子的左上角，类似于软盘驱动器引脚。⁴³ 该引脚由两排 20 个公头组成。

所有 GPIO 引脚都可以配置为输入（读取）或输出（写入）。电压读取可用于数字 I/O。具体来说，当电压低于 1.7V 时，值为 0；高于 1.7V 时为 1。对于输出引脚，你可以设置电压从 0 到 3.3V。

图 5-10 显示了树莓派 3B+（和 4B）的 GPIO 引脚布局。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig10_HTML.jpg](img/313992_2_En_5_Fig10_HTML.jpg)

图 5-10

GPIO 引脚分配（由 raspberrypi.org 提供）

请注意，引脚没有按顺序命名。例如，有 GPIO 1 和 GPIO 2，但它们在引脚上并不相邻（GPIO 1 位于右侧的第 28 位或引脚，GPIO 2 位于左侧的第 3 位或引脚）。这种命名可能是一个混淆源，因为它不符合你的预期，也没有像 Arduino 这样的微控制器那样整齐的布局。因此，当与 GPIO 引脚一起工作时，你应该仔细检查你的引脚选择。

注意

不要将引脚号与 GPIO 号混淆。始终仔细检查你想要使用的连接的名称以及它在引脚上的位置或引脚号。例如，GPIO 16 不在第 16 位，它在第 36 位。

还请注意，一些引脚有两个名称。例如，GPIO 14 和 GPIO 15 分别命名为 TXD（发送）和 RXD（接收）。这些引脚可用于串行通信。GPIO 18 和 GPIO 21 标记为 PWM（脉冲调制波），用于为 LED、电机和类似设备供电。GPIO 0 和 GPIO 1 分别命名为 SDA 和 SCL，用于 I2C 通信。I2C 是一种快速数字协议，使用两根线（加上电源和地）从电路（或设备）读取数据。最后，GPIO 9、GPIO 10 和 GPIO 11 分别命名为 MISO、MOSI 和 SCKL，用于 SPI 通信。

注意

所有引脚都限于 3.3V。尝试发送超过 3.3V 的电压可能会损坏你的树莓派。在连接到树莓派之前，始终测试你的电路的最大电压。你还应该将电流限制在不超过 5mA。

Adafruit 有一个很棒的配件，可以让使用 GPIO 变得容易得多。它是一个带有 GPIO 布局的小型 PCB。它被称为 GPIO 参考卡，可在[`www.adafruit.com/product/2263`](https://www.adafruit.com/product/2263)找到。图 5-11 显示了这张卡的外观（为了简洁而旋转，为了细节而放大）。我建议你在下次从 Adafruit 订购时购买一张。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig11_HTML.jpg](img/313992_2_En_5_Fig11_HTML.jpg)

图 5-11

GPIO 参考卡（由 Adafruit 提供）

如果你想要确保你的树莓派免受高电压和电流的影响，大多数扩展板都有额外的电路用于电源保护。有多个扩展板可供选择，包括 Gertboard([`www.element14.com/community/docs/DOC-51726%253FICID%253Draspberrypi-gert-banner`](http://www.element14.com/community/docs/DOC-51726%253FICID%253Draspberrypi-gert-banner))。这本书不涵盖扩展板的使用，但如果你使用的传感器涉及复杂的电路，需要更多的端口或额外的功能，如电机控制器或继电器，你可能想要考虑使用扩展板。

而不是扩展板，这里使用一个简单的原型板。我选择的是 Pi T-Cobbler Plus 扩展板，可在 Adafruit([`www.adafruit.com/products/2028`](http://www.adafruit.com/products/2028))购买。它具有带状电缆和面包板兼容的连接器，引脚排列与树莓派上的引脚相同。图 5-12 显示了 Pi T-Cobbler Plus。该板不提供任何其他功能，只是通过将树莓派连接到面包板来简化 GPIO 的使用。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig12_HTML.jpg](img/313992_2_En_5_Fig12_HTML.jpg)

图 5-12

Pi T-Cobbler Plus 扩展板（由 Adafruit 提供）

> **注意**
>
> 无论你想将传感器或电路连接到 GPIO 引脚——无论是直接连接（不推荐）还是通过扩展板（推荐）——你都应该首先关闭你的树莓派。这可能听起来不方便，甚至像是在项目中工作时的痛苦，但这是确保你不会意外短路某些引脚或连接错误的最佳方法。

我发现，在树莓派关闭电源的情况下进行连接，并多次验证连接是否连接到正确的引脚是最好的。很容易连接到错误的引脚——引脚很多，而且它们很靠近。引脚编号的奇怪排列也没有帮助。经过适当的警告，让我们开始使用树莓派 GPIO 并连接一些传感器！

Pi T-Cobbler 的较小版本将带状连接器放置在中心，并在面包板上占用更少的空间。这个版本被称为 Pi Cobbler Plus，可在[`www.adafruit.com/products/2029`](http://www.adafruit.com/products/2029)找到。图 5-13 显示了 Pi Cobbler Plus。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig13_HTML.jpg](img/313992_2_En_5_Fig13_HTML.jpg)

图 5-13

Pi Cobbler Plus 扩展板（由 Adafruit 提供）

> **注意**
>
> Pi T-Cobbler Plus 和 Cobbler Plus 可能部分组装。你可能需要焊接（或让某人焊接）面包板引脚到扩展板上。

你还可以在流行的在线拍卖和电子产品折扣网站上找到 Pi T-Cobbler Plus 和 Cobbler Plus 的几个变体。一个很好的例子是 SparkFun Pi Wedge，来自 SparkFun([`www.sparkfun.com/products/13717`](http://www.sparkfun.com/products/13717))。这个板子的布局与 Pi T-Cobbler Plus 类似，但 GPIO 引脚的排列略有不同（但打印在 PCB 上，便于参考）。

无论你选择哪种扩展板，它都将允许你将树莓派连接到面包板，使电子（和传感器）的实验变得容易得多。它不会保护你免受意外过载电源的影响，所以要注意这一点。以下项目使用面包板；所以，如果你有 Pi Cobbler，将你的树莓派连接到你的面包板。

现在，你知道如何将硬件连接到 GPIO 引脚，你需要知道什么软件是必需的，以便你可以编写程序来读取和写入这些引脚。

### 需要的软件

要使用 GPIO 引脚，您需要安装一系列软件包。本节将探讨使用 Python 编程语言所需的软件。您可以使用 C 和 Scratch 语言扩展，但 Python 是最佳选择，因为它语法简单易读，易于掌握。此外，Raspberry Pi 的设计师最初选择 Python 作为其唯一语言，因此您很可能会在互联网上找到更多参考示例，以获取灵感和帮助。我们已经看到了 MicroPython 的教程，我们将在 Raspberry Pi 上使用的 Python 在代码编写方面几乎完全相同。

默认情况下，Raspbian 包含 Python 和一系列支持库。但它并不包含您所需的一切。要完全访问所有 GPIO 功能，您还需要 Raspberry Pi Python GPIO 模块（`RPi.GPIO`）来与 GPIO 引脚通信，`pySerial`来连接串行设备，以及`python-smbus`来访问 I2C 总线。如果您使用扩展板，制造商可能还需要您安装特殊模块。对于 Pi T-Cobbler 扩展板，不需要特殊模块。如果您对编写游戏感兴趣，您可能还希望安装`python-game`包。

但首先，您需要一些先决条件。您必须使用以下命令安装额外的 Python 模块。您的 Raspberry Pi 需要连接到互联网才能执行这些命令，因为它们将从互联网下载模块：

```
sudo apt-get update
sudo apt-get install python-dev
```

要安装`RPi.GPIO`模块、`pySerial`和`python-smbus`模块，请执行以下命令：

```
sudo apt-get install python-rpi.gpio
sudo apt-get install python-serial
sudo apt-get install python-smbus
```

现在您已经安装了软件，是时候进行实验了！如果您还没有插入扩展板，请关闭 Raspberry Pi（从终端使用`sudo shutdown –h now`或从*Raspbian*菜单中的关闭），然后连接扩展板，然后重新启动 Raspberry Pi。

### 项目：硬件“Hello, World！”

在这个项目中，您将为 Raspberry Pi 构建一个“Hello, World！”项目。该项目使用一个 LED，Raspberry Pi 通过调用 Python 库函数来打开和关闭 LED。这是一个很好的入门项目，但它并不涉及传感器如何使用。

因此，在本节中，您将使用一个修改后的 LED 项目，我们只需通过添加传感器来触发 LED。在这种情况下，您仍然通过使用最基本传感器之一：按钮来保持事情简单。目标是每当按钮被按下时，点亮 LED。

#### 硬件连接

让我们首先组装一个 Raspberry Pi、Adafruit 的 Pi T-Cobbler（可选）、面包板、一个 LED 和一个按钮。您从关闭电源的 Raspberry Pi 开始。

将扩展板插入面包板。将 3.3V 引脚（而不是 5V 引脚）连接到面包板的电源轨，将地线引脚连接到地线轨，并在板的另一侧绕一个环。此连接为扩展板提供电源。因此，您不需要面包板电源。

将 LED 和按钮放置在面包板的一侧，如图 5-14 所示。记住，LED 上最长的腿是正极。注意，我展示了 Raspberry Pi 和 Pi Cobbler 扩展板，但没有展示连接到 Raspberry Pi 的电缆，为了简洁。Raspberry Pi 通过扁平电缆连接到 Pi Cobbler Plus（您可以使用 T-Cobbler Plus 以相同的方式）。务必使电缆对齐，使彩色条纹（表示引脚 1）与连接器上的引脚 1 对齐。对于 Raspberry Pi 和扩展板都这样做。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig14_HTML.jpg](img/313992_2_En_5_Fig14_HTML.jpg)

图 5-14

带按钮的 LED 电路图

> **注意**
>
> 将 5V 引脚连接到 GPIO 引脚上的任何其他引脚都可能损坏您的 Raspberry Pi。如果您使用需要 5V 输入的传感器，请务必检查其最大输出是否为 3.3V 或更低。

您几乎完成了。现在，从电源轨到按钮的一侧连接一个跳线，并将按钮的另一侧连接到扩展板上的 GPIO 17 引脚（左侧的 6 号引脚）。将 LED 连接到面包板的地线，并使用一个 150 欧姆电阻（颜色：棕色、绿色、棕色、金色）。LED 的另一侧应连接到扩展板上的 GPIO 7 引脚（见图 5-13）。

您还需要一个电阻来在按钮未按下时将按钮拉低。将一个 10K 欧姆电阻（颜色：棕色、黑色、橙色、金色）放置在连接到 GPIO 17 引脚和地线的按钮一侧。LED 最短的一侧是地线侧。这一侧应连接到电阻。您连接电阻的方向无关紧要。它用于限制流经 LED 的电流。再次检查图纸，确保您有类似的设置。

#### 一个酷炫的小工具

与 Raspberry Pi 一起工作的最酷的小工具之一是 Adafruit 的 Raspberry Pi Dish 安装板（[`www.adafruit.com/products/942`](http://www.adafruit.com/products/942)）。这个小型亚克力板有足够的空间放置一个全尺寸面包板和一个 Raspberry Pi。它甚至有用于将 Raspberry Pi 固定到板上的螺钉孔和用于使板远离工作表面的小型橡胶脚。以下图显示了安装板的使用情况。请注意，此图像显示了一个较旧的 Raspberry Pi 板，但所有最新的 Raspberry Pi 板都适合。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Figa_HTML.jpg](img/313992_2_En_5_Figa_HTML.jpg)

虽然您可以使用 Lexan 或 Plexiglas 自己制作 Raspberry Pi 安装板，但 Adafruit 的产品比您自己制作的要好得多。大约 23.00 美元，您可以将 Raspberry Pi 和面包板放在一起，避免您的桌子划痕，以及 Raspberry Pi 底部的组件与导电材料接触造成的短路。

### 编写脚本

本项目所需的脚本需要两个引脚：一个输出引脚和一个输入引脚。输出引脚将点亮 LED，输入引脚将检测按钮的按下。您将正电压连接到按钮的一侧，另一侧连接到输入引脚。当您检测到输入引脚上的电压时，您告诉树莓派处理器向输出引脚发送正电压。在这种情况下，LED 的正极连接到输出引脚。

现在，使用以下命令打开文本编辑器以创建一个新的 Python 模块（或使用您选择的编辑器，例如从“编程”菜单中的 Thonny Python IDE）：

```
nano hello_raspi.py
```

当编辑器打开时，输入以下代码以设置 GPIO 模块和引脚分配：

```
import RPi.GPIO as GPIO   # GPIO 库
LED_PIN = 7
BUTTON_PIN = 17
GPIO.setmode(GPIO.BCM)
GPIO.setup(LED_PIN, GPIO.OUT)
GPIO.setup(BUTTON_PIN, GPIO.IN)
```

如图 5-13 所示，输入引脚是 GPIO 17 引脚，输出引脚是 GPIO 7 引脚。让我们使用一个变量来存储这些数字，这样您就不必担心重复硬编码的数字（并可能出错）。使用`GPIO.setup()`方法设置每个引脚的模式（`GPIO.IN`，`GPIO.OUT`）。

您还需要放置代码，当输入引脚状态为*高*（`==1`）时打开 LED。在这种情况下，您使用`GPIO.output()`方法在输入引脚状态为*高*（`1`）时将输出引脚设置为*高*，并在输入引脚状态为*低*（`0`）时将输出引脚设置为*低*。我们将代码封装在`try…except…finally`块中，以捕获键盘中断并在最后清理 GPIO 分配（关闭输出引脚）。以下代码显示了所需的语句：

```
GPIO.output(LED_PIN, GPIO.LOW)
while 1:
    if GPIO.input(BUTTON_PIN) == 1:
        GPIO.output(LED_PIN, GPIO.HIGH)
    else:
        GPIO.output(LED_PIN, GPIO.LOW)
```

> **提示**
> 请记住，在 Python 中缩进很重要。缩进的语句形成一个代码块。例如，要执行 if 语句评估为 true 时的多个语句，请缩进您想要执行的所有行。

现在，让我们看看整个脚本，如列表 5-1 所示，包括适当的文档。

```
#
# RasPi Simple Sensor - Beginning Sensor Networks 2nd Edition
#
# 对于此脚本，我们探索了一个简单的传感器（按钮）和简单的传感器输入响应（LED）。当传感器被激活（按钮被按下）时，LED 将被点亮。
import RPi.GPIO as GPIO
# 引脚分配
LED_PIN = 7
BUTTON_PIN = 17
# 设置 GPIO 模块和引脚
GPIO.setmode(GPIO.BCM)
GPIO.setup(LED_PIN, GPIO.OUT)
GPIO.setup(BUTTON_PIN, GPIO.IN)
# 将 LED 引脚设置为关闭（无电压）
GPIO.output(LED_PIN, GPIO.LOW)
try:
    # 无限循环
    while 1:
        # 检测按钮引脚上的电压
        if GPIO.input(BUTTON_PIN) == 1:
            # 打开 LED
            GPIO.output(LED_PIN, GPIO.HIGH)
        else:
            # 关闭 LED
            GPIO.output(LED_PIN, GPIO.LOW)
except KeyboardInterrupt:
    print("Done!")
finally:
    GPIO.cleanup()
```

> **提示**
> 为了节省大量输入，您可以从 Apress 网站下载本章或本书中任何示例的代码。

一旦您已按编写的方式输入脚本或将其下载到树莓派上，您就可以运行它了。要运行 Python 脚本，请按以下方式启动它：

```
python3 hello_raspi.py
```

> **注意**
> 我使用`python3`和后来的`pip3`，它们执行 Python 版本 3。在最新的 Raspbian 版本上使用此命令。较旧版本或其他发行版可能不支持 Python3，在这种情况下，您可以从命令中省略“3”。

### 测试传感器

一旦启动脚本，您在树莓派上看到了什么？如果您一切操作正确，答案是“什么也没有”。它只是带着那一个暗淡的 LED 盯着您——几乎是在嘲笑。现在，按下按钮。LED 是否点亮了？如果是这样，恭喜您：您已成为树莓派 Python GPIO 程序员！

如果 LED 没有点亮，请按住按钮几秒钟。如果不起作用，请检查所有连接，确保您已正确连接到面包板上的正确引脚，并且您的 LED 已正确安装，较长的引脚连接到电阻和 GPIO 7 引脚。

另一方面，如果 LED 保持点亮，请尝试将按钮旋转 90 度。您可能将按钮安装错误了。

尝试几次项目，直到兴奋感消失。如果您是树莓派的资深用户，这可能是一个非常短暂的时间。如果您对此一切都是新手，请继续按按钮，享受构建您的第一个传感器节点的荣耀！

现在，如何停止它？因为您编写了一个无限循环（故意），您需要使用`Ctrl+C`来取消脚本。这不会损害您的树莓派或 GPIO 或电路。

下一节将探讨一个更复杂的传感器节点，使用温度和湿度传感器。

### 更多乐趣

为了使脚本更具用户友好性，您可以将代码更优雅地退出。以下是一些有趣的建议：

*   循环不超过 10,000 次。提示：使用变量并递增它。
*   使用第二个 LED，并设置代码以切换两个 LED，以便当按钮被按下时，一个点亮，另一个熄灭。
*   使用第二个按钮，以便当第二个按钮被按下时，循环终止。提示：使用`sys.exit()`或`break`。

## 使用树莓派托管传感器

树莓派的 GPIO 引脚使其成为托管传感器的理想平台。由于大多数传感器需要的支持组件很少，您通常可以在一个树莓派上托管多个传感器。例如，可以托管温度传感器，甚至可以托管多个温度、气压、湿度和其他传感器，以从特定地点采样天气条件。

> **仅模拟？**
> 树莓派的 GPIO 引脚不支持数字信号——它们都是模拟引脚。这是许多有助于降低成本的考虑因素之一。要访问数字信号，您需要一个模拟-数字控制器。如果您遇到想要使用数字传感器的情况，您可以查看 Adafruit 的 12 位 ADC——4 通道可编程增益放大器（[`www.adafruit.com/products/1083`](http://www.adafruit.com/products/1083)）。

如我在第 1 章中讨论的，有许多传感器可供选择。SparkFun 和 Adafruit 各自都有优秀的网站，提供了大量关于他们销售产品的信息。您还可以在 Google 上搜索使用树莓派模拟传感器的示例。

尽管本章展示了如何使用连接到面包板的扩展板通过树莓派托管传感器，但仅模拟和最大 3.3V 电压的限制使树莓派不如 Arduino 灵活。再加上您必须使用 root 运行 Python 脚本的事实，使用树莓派托管传感器变得比使用 Arduino 更困难（但并非过于困难）且更繁琐。

您仍然可以直接将传感器连接到树莓派，如下一节所示。但是，您可能希望考虑使用树莓派作为聚合节点，使用连接到托管传感器的 XBee 或甚至 Arduino 托管传感器的 XBee。但在我们首先看看如何将传感器连接到树莓派并读取一些数据之前，让我们讨论一些与树莓派 GPIO 引脚相关的安全因素。

## 项目：构建树莓派温度传感器节点

接下来要探索的项目是另一个温度传感器示例。这次，你使用一个利用特殊数字协议发送的温度传感器。如前所述，树莓派没有模拟-数字转换器。

尽管这又是一个温度传感器节点，但该项目也让你获得了读取使用单线协议的数字传感器的经验——该协议集成在树莓派 GPIO 中。具体来说，你将使用 SparkFun 和 Adafruit 提供的 DS18B20 数字温度传感器。

在某种程度上，这个项目的硬件部分比上一个项目更容易，因为部件更少；但代码更复杂。让我们从硬件设置开始。

### 硬件设置

本项目所需的硬件包括一个面包板、一个树莓派扩展板（如 Pi Cobbler+）、一个 DS18B20 数字温度传感器、一个 0.10mF 电容器和一些跳线。将你的扩展板插入面包板，将引脚 1（3.3V）对准面包板的位置 1。这将帮助你通过使用面包板上的数字快速定位引脚，而无需计数（并可能出错）。图 5-15 显示了扩展板的正确方向。为了简洁，我省略了扁平电缆。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig15_HTML.jpg](img/313992_2_En_5_Fig15_HTML.jpg)

图 5-15

将温度传感器连接到树莓派

接下来，将温度传感器安装到扩展板的右侧，引脚 1 在左侧。如果你将传感器拿在手中，使得平坦的一侧朝向你，引脚 1 就在平坦侧的左侧。将 0.10mF 电容器连接到引脚 3（右侧）和引脚 2（中心）之间，或者如图 5-15 所示使用跳线。

将扩展板上的电源连接到面包板的电源轨，将扩展板的地线连接到面包板的地轨，如图 5-14 所示。接下来，将电源连接到传感器的引脚 3，将地线连接到引脚 1。最后，将传感器的引脚 2 连接到 `GPIO 4`。为什么是 `GPIO 4`？因为传感器是数字传感器，你可以使用单线设施（因为它只使用一条数据线）来读取数据。酷吧？

防水版本怎么办？

如果你有 `DS18B20` 数字温度传感器的防水版本，传感器有四根线。通常，这些线是红色、黑色、白色或黄色或橙色，以及铜或银色。铜或银色线不使用；它是屏蔽的一部分。红色线连接到电源，黑色线连接到地，白色或黄色或橙色是数据线。

### 测试硬件

在检查完连接后，启动你的树莓派。由于传感器使用单线协议读取数据，你可以使用树莓派内置的功能来读取传感器数据。这并不像编写 Python 脚本那样优雅，但它将允许你在开始编程之前看到一切是否正常工作。

你将使用一个名为 `modprobe` 的特殊实用程序。这个实用程序将模块（驱动程序）加载到 Linux 内核中。在其他操作系统的术语中，它加载设备驱动程序。`modprobe` 实用程序可以做的不仅仅是加载模块（驱动程序）；要了解更多信息，请参阅 [`http://linux.die.net/man/8/modprobe`](http://linux.die.net/man/8/modprobe)。

你想要加载的模块名为 `w1-gpio` 和 `w1-therm`。`w1-gpio` 模块注册并加载连接到 `GPIO 4` 的新传感器。`w1-therm` 模块注册并加载一个支持温度传感器的模块。

要使用这些模块，我们必须通过编辑 `/boot/config.txt` 文件来启用它们，在重启 Pi 之前。使用命令 `sudo nano /boot/config.txt` 并在文件中的任何位置（最好是靠近其他示例的末尾）添加以下行。请注意，这启用了 `PIN4` 作为默认设置。你可以通过添加选项 `gpiopin=N` 到该行来指定你想要使用的引脚。编辑文件后，在连接传感器之前关闭你的树莓派。有关编辑文件（包括添加多个传感器）的更多信息，请参阅 [`https://pinout.xyz/pinout/1_wire#`](https://pinout.xyz/pinout/1_wire)。

```
dtoverlay=w1-gpio
```

当你使用 `modprobe` 加载这些模块（`w1-gpio` 首先）时，树莓派将在 `GPIO 4` 上启用数据收集，并从传感器读取数据并将其存储在文件中。文件以 `28` 开头，后跟一个唯一的文件名。如果你有其他传感器，将为每个传感器创建一个文件。

注意

无论是否有传感器创建，都会创建文件，但要查看有意义的数据，你应该关闭、连接传感器，然后重启，再检查文件。

该文件包含从传感器读取的原始数据。你可以打开此文件并检查其内容以查看原始数据。你可能会看到一些没有意义的数据，但我们将通过代码来解析这些数据。列表 5-2 显示了用于加载模块并检查文件的命令，以及显示创建的文件名的输出。

```
pi@raspberrypi:~ $ sudo modprobe w1-gpio
pi@raspberrypi:~ $ sudo modprobe w1-therm
pi@raspberrypi:~ $ cd /sys/bus/w1/devices/28-1a1970a65dff
pi@raspberrypi:/sys/bus/w1/devices/28-1a1970a65dff $ ls
driver  hwmon  id  name  power  subsystem  uevent  w1_slave
pi@raspberrypi:/sys/bus/w1/devices/28-1a1970a65dff $ cat w1_slave
3e 01 55 00 7f ff 0c 10 8d : crc=8d YES
3e 01 55 00 7f ff 0c 10 8d t=19875
pi@raspberrypi:/sys/bus/w1/devices/28-1a1970a65dff $ cat w1_slave
3f 01 55 00 7f ff 0c 10 ce : crc=ce YES
3f 01 55 00 7f ff 0c 10 ce t=19937
pi@raspberrypi:/sys/bus/w1/devices/28-1a1970a65dff $ cat w1_slave
3f 01 55 00 7f ff 0c 10 ce : crc=ce YES
3f 01 55 00 7f ff 0c 10 ce t=19937
pi@raspberrypi:/sys/bus/w1/devices/28-1a1970a65dff $ cat w1_slave
3e 01 55 00 7f ff 0c 10 8d : crc=8d YES
3e 01 55 00 7f ff 0c 10 8d t=19875
pi@raspberrypi:/sys/bus/w1/devices/28-1a1970a65dff $ cat w1_slave
5e 01 55 00 7f ff 0c 10 6c : crc=6c YES
5e 01 55 00 7f ff 0c 10 6c t=21875
列表 5-2
测试温度传感器硬件
```

注意，在示例中，我运行了 `cat`^(⁴⁴)（连接并打印）实用程序来多次打印文件中的数据。我在运行实用程序的同时用手覆盖传感器，以模拟温度升高。你能看到值是如何变化的吗？

### 软件设置

本项目所需的软件已安装。您将编写一个简短的 Python 脚本来从传感器读取数据并将其显示到标准输出（终端窗口）。首先，按照以下示例导入所需的模块：

```
import glob
import os
import time
```

接下来，您将使用名为 `os` 的 Python 模块来执行系统调用，以运行之前示例中的两个 `modprob`e 命令。在这种情况下，您使用 `os.system()` 方法：

```
os.system('modprobe w1-gpio')
os.system('modprobe w1-therm')
```

在您开始编写读取文件的代码之前，让我们通过声明一些变量来简化它，这些变量将包含目录和文件名。在这种情况下，您不知道文件名，但您知道目录。您可以使用 `glob` 模块在特定目录中搜索匹配通配符的文件。您可以使用以下代码这样做：

```
base_dir = '/sys/bus/w1/devices/'
datadir = glob.glob(base_dir + '28*')[0]
datafile = datadir + '/w1_slave'
```

请注意，您知道父目录和目录的起始部分。`glob` 模块为您完成所有工作。如果有多个目录匹配通配符，则调用将返回一个列表。在这种情况下，您只有一个传感器，因此您可以预期只有一个目录。

现在，您已准备好从文件中读取数据。您可以按照自己的喜好设计代码，但我选择编写两个方法（使用 `def` 指令定义）。我将使用一个方法来打开文件并读取文件中的所有行（数据），另一个方法来使用读取的数据计算摄氏度和华氏度。让我们看看第一个方法。我将其命名为 `read_data()`：

```
def read_data():
f = open(datafile, 'r')
lines = f.readlines()
f.close()
return lines
```

如您所见，它非常简单，就像您想象中的步骤一样。具体来说，您打开文件，读取文件中的所有行，关闭文件，并返回您所读取的内容。

现在让我们看看第二个方法。我将其命名为 `get_temp()`：

```
def get_temp():
temp_c = None
temp_f = None
lines = read_data()
while not lines[0].strip().endswith('YES'):
time.sleep(0.25)
lines = read_data()
pos = lines[1].find('t=')
if pos != -1:
temp_string = lines[1][pos+2:]
temp_c = float(temp_string) / 1000.00
temp_f = temp_c * 9.00 / 5.00 + 32.00
return temp_c, temp_f
```

此方法有两个部分。第一部分使用之前的方法从文件中读取数据，并检查第一行（在 Python 中，数组和列表从索引 0 开始）的状态是否为 `YES`。如果不是，您将再次从文件中读取该行，并重复此操作，直到找到具有正确、有效状态的文件。

下一部分在文件中查找读取的数据。在这种情况下，您查找以 `t=` 开头的子串，然后读取该子串之后的数据，并将其转换为摄氏度和华氏度。您返回这些值以供打印使用。

让我们将其全部放在一起。列表 5-3 显示了完整的脚本，包括文档。打开一个编辑器，创建一个名为 `pi_temp.py` 的文件，并输入以下源代码。您可以随意修改它以适应您的情绪或特定的幽默风格。

花一些时间探索这个完整的代码，直到您理解它是如何工作的。此文件中有几个 Python 特性^(⁴⁵)，因此如果您发现某些代码一开始不清楚，请不要感到害怕。例如，看看倒数第二行的 `print` 语句。这个语句可以以不同的方式编写，但显示的是大多数 Python 程序员采用的公认标准。

```python
# RasPi 温度传感器 - 第二版传感器网络入门
#
# 对于此脚本，我们探讨了将数字温度传感器连接到 Raspberry Pi 并读取数据。我们以摄氏度和华氏度显示温度。
# 导入 Python 模块（始终按字母顺序列出）
import glob
import os
import time
# 执行 modprobe 语句以初始化 GPIO 和温度传感器模块
os.system('modprobe w1-gpio')
os.system('modprobe w1-therm')
# 使用 glob 在文件系统中搜索匹配前缀的文件。
base_dir = '/sys/bus/w1/devices/'
# 将目录保存到文件中。
datadir = glob.glob(base_dir + '28*')[0]
# 创建文件的完整路径
datafile = datadir + '/w1_slave'
# 从文件中读取原始数据的程序。
# 打开文件并读取所有行然后关闭它。
def read_data():
    f = open(datafile, 'r')
    lines = f.readlines()
    f.close()
    return lines
# 读取温度并返回找到的值。
def get_temp():
    # 初始化变量。
    temp_c = None
    temp_f = None
    lines = read_data()
    # 如果第一行的末尾不是 'YES'
    # 尝试再次读取文件，直到找到 'YES'。
    while not lines[0].strip().endswith('YES'):
        time.sleep(0.25)
        lines = read_data()
    # 在第二行中搜索以 't=' 前缀的数据
    pos = lines[1].find('t=')
    # 返回码为 -1 表示未找到。
    if pos != -1:
        # 获取 't=' 之后直到行尾的原始数据。
        temp_string = lines[1][pos+2:]
        # 转换用于打印的刻度
        temp_c = float(temp_string) / 1000.00
        # 转换为华氏度
        temp_f = temp_c * 9.00 / 5.00 + 32.00
    # 返回读取的值
    return temp_c, temp_f
# 主循环。读取数据然后休眠 1 秒，直到取消 CTRL+C。
while True:
    temp_c, temp_f = get_temp()
    print("Temperature is {0} degrees Celsius, {1} degrees Fahrenheit.".format(temp_c, temp_f))
    time.sleep(1)
```

列表 5-3
`pi_temp.py` 脚本

花几分钟时间检查您的文件，以确保您已正确输入所有语句。如果您在桌面上或笔记本电脑上有一个编辑器，您可能想使用它来创建和编辑文件，并使用语法检查功能来捕获任何错误。该脚本在您的桌面上或笔记本电脑上无法正确运行，但检查语法可以大有帮助。

现在，软件已经编写好了，让我们看看它做了什么。

### 测试传感器

与之前的项目一样，您需要以 root 用户身份运行脚本，使用 `sudo python ./pi_temp.py`。这样做时，您可能一开始看不到任何输出，但一秒或两秒后，您应该开始看到如下所示的输出：

```
$ python ./pi_temp.py
Temperature is 20.062 degrees Celsius, 68.11160000000001 degrees Fahrenheit.
Temperature is 20.187 degrees Celsius, 68.3366 degrees Fahrenheit.
Temperature is 21.25 degrees Celsius, 70.25 degrees Fahrenheit.
Temperature is 21.437 degrees Celsius, 70.5866 degrees Fahrenheit.
Temperature is 21.875 degrees Celsius, 71.375 degrees Fahrenheit.
Temperature is 21.687 degrees Celsius, 71.0366 degrees Fahrenheit.
Temperature is 21.5 degrees Celsius, 70.7 degrees Fahrenheit.
Temperature is 21.187 degrees Celsius, 70.1366 degrees Fahrenheit.
Temperature is 21.0 degrees Celsius, 69.8 degrees Fahrenheit.
```

如果您遇到语法错误，请返回并检查您是否已按列表 5-3 中的显示输入了每一行。Python 非常擅长提供足够的信息来修复大多数语法错误。如果您遇到任何错误，您将看到错误是什么，以及错误发生在该文件的哪一行。一旦您修复了错误，请再次尝试脚本，直到您看到正确的输出。

下一节将探讨一个更复杂的项目，其中 Raspberry Pi 与使用 I2C 协议的数字传感器进行通信。

### 更多乐趣

为了让这个项目更有趣，尝试连接第二个相同类型的传感器，并打印出包括读取数据的传感器在内的数据。提示：您可以使用文件中嵌入的序列号来识别传感器，并且应该将它们并联连接。也就是说，每个传感器连接到相同的接地（引脚 1）和电源连接（引脚 3）。每个传感器的数据输出（引脚 2）连接到相同的 GPIO 引脚。

为了获得额外的乐趣，修改代码以检测传感器读取失败的情况，并打印适当的错误消息。你能找到这个可能的地方吗？^(⁴⁶) 我会给你一个提示：如果 `t=` 未找到，`get_temp()` 方法中会发生什么？

## 项目：构建 Raspberry Barometric Pressure Sensor Node

本项目演示了如何使用不同类型的传感器——使用 I2C 总线。为此，您需要四根线来连接并能够与传感器通信的设施。幸运的是，Raspberry Pi 具有这样的设施，但需要一些工作才能使其可用。您将使用 Adafruit 的 BMP280 传感器模块（[`www.adafruit.com/products/2651`](http://www.adafruit.com/products/2651)）。图 5-16 显示了 Adafruit 的模块。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig16_HTML.jpg](img/313992_2_En_5_Fig16_HTML.jpg)

图 5-16

BMP280 I2C 传感器（由 Adafruit 提供）

Raspberry Pi 默认禁用了 I2C 功能。在您查看此项目的硬件设置之前，让我们启用 I2C 功能。您可以通过在*首选项*菜单下打开 Raspberry Pi 配置工具轻松完成此操作。点击*接口*选项卡，并勾选 I2C 复选框，如图 5-17 所示。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig17_HTML.jpg](img/313992_2_En_5_Fig17_HTML.jpg)

图 5-17

启用 I2C 接口

接下来，我们需要安装 I2C 工具和实用程序。您可以通过打开终端并输入以下命令来完成此操作：

```
$ sudo apt-get install i2ctools
```

就这样！现在您已经准备好开始连接硬件了。这个项目的硬件部分比上一个项目更容易，因为部件更少，但代码更复杂。让我们从硬件设置开始。

### 硬件设置

本项目所需的硬件包括一个面包板、一个 Raspberry Pi 的扩展板（如 Pi Cobbler+）、一个 BMP280 传感器模块和一些跳线。将您的扩展板插入面包板，将引脚 1（3.3V）对齐到面包板的 1 号位置。

将 Raspberry Pi Cobbler+ 板上的 5V 引脚连接到传感器模块的电源。将地线连接到传感器的地线。Raspberry Pi 的 I2C 引脚是 GPIO 0（SDA）和 GPIO 1（SCL）。将这些引脚的线连接到传感器模块上的相应引脚（SDA 连接到 BMP280 的 SCK，SCL 连接到 BMP280 的 SDI）。图 5-18 显示了物理连接。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig18_HTML.jpg](img/313992_2_En_5_Fig18_HTML.jpg)

图 5-18

将 BMP280 传感器连接到 Raspberry Pi

### 测试硬件

在您再次检查连接后，请启动您的 Raspberry Pi。登录后，运行以下命令：

```
sudo i2cdetect -y 1
```

此命令使用一个实用程序来检测 I2C 总线上的任何传感器。我说传感器，因为您可以使用 I2C 协议连接多个传感器。每个传感器都有自己的地址。以下代码显示了运行命令的输出：

```
$ sudo i2cdetect -y 1
0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: 10 -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- 2a -- -- -- -- --
40: -- -- -- 43 -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- 77
```

注意在示例中，图表显示第 70 行第 7 列的数据为 77。这意味着传感器位于地址`0x77`（十六进制）。如果安装了其他传感器，它们也会在图表中显示。请记住这个地址，因为您需要它在代码中使用。

注意

如果您在此命令的输出中没有看到任何设备，尝试使用`–y 0`并查看是否产生任何输出。例如，使用`sudo i2cdetect -y 0`。

### 软件设置

本项目所需的软件包括您之前安装的 Python 库以及一个专门用于与 BMP280 通信的库。您需要一个特殊的模块，因为 I2C 协议是双向的，而大多数 I2C 组件都是设计为响应一个或多个命令来激发数据生成。在这种情况下，您需要一个支持 BMP280 传感器模块的 Python 模块。

这个库是由 Adafruit 的好人创建的，可以从 Python 软件包仓库（PyPi^(⁴⁷)) 下载。您可以在[`readthedocs.org/projects/adafruit-circuitpython-bmp280/downloads/pdf/latest/`](https://readthedocs.org/projects/adafruit-circuitpython-bmp280/downloads/pdf/latest/)找到该库的完整文档。

要下载模块并安装，请在终端中输入 `sudo pip3 install adafruit-circuitpython-bmp280` 命令。此命令将为您下载并安装库及其所有依赖库。这有多酷？请注意，对于某些 Raspbian 发行版，可能不需要 `sudo`。以下显示了安装的摘录。

```
$ sudo pip3 install adafruit-circuitpython-bmp280
Looking in indexes: https://pypi.org/simple, https://www.piwheels.org/simple
Collecting adafruit-circuitpython-bmp280
Downloading https://www.piwheels.org/simple/adafruit-circuitpython-bmp280/adafruit_circuitpython_bmp280-3.1.2-py3-none-any.whl
...
Successfully installed Adafruit-Blinka-3.9.0 Adafruit-PlatformDetect-2.2.0 Adafruit-PureIO-1.0.4 adafruit-circuitpython-bmp280-3.1.2 adafruit-circuitpython-busdevice-4.1.4
```

I2C 传感器库

有许多 I2C 传感器模块可用。然而，并非所有这些模块都为其构建了相应的 Python（或其他语言）库。在决定将其用于您的网络之前，您应该研究是否存在支持该传感器的库。如果您是程序员，您可能能够通过检查数据表并编写适当的命令与传感器交互来修改现有代码（库），以添加对新传感器的支持。

您将使用 `Adafruit_BMP280` 代码模块从 I2C 总线读取数据。Python 模块支持多个 I2C 模块，包括 BMP280，它基于此目录中的 `Adafruit_I2C` 模块。要使用 `Adafruit_BMP280` 库，您按如下方式导入 BMP280 模块的类及其依赖项：

```
import board
import busio
import time
import adafruit_bmp280
```

接下来，您需要初始化类。在这种情况下，您使用 `busio` 模块中的辅助类 `I2C` 来配置 I2C 接口的用法。然后，我们使用该实例来初始化 BMP280 类，如下所示。您将实例分配给一个变量，以便以后可以使用它调用库。默认地址是 `0x77`。如果您使用 `i2cdetect` 工具看到了不同的地址，请将地址以十六进制形式传递给 BMP280 类的构造函数，参数为 `address=<hexadecimal>`。

```
i2c = busio.I2C(board.SCL, board.SDA)
bmp280 = adafruit_bmp280.Adafruit_BMP280_I2C(i2c)
```

我们可能还想做一件事：为我们在的位置使用该模块进行校准。我们通过传递我们位置的 hPa 值来完成此操作。在这种情况下，我们使用美国大部分地区的标准（但在某些地区可能不同）。

```
bmp280.sea_level_pressure = 1013.25
```

完成这些后，您只需使用库提供的属性读取值，然后打印出信息即可。您使用的最主要属性如下所示：

```
bmp280.temperature
bmp280.pressure
bmp280.altitude
```

现在让我们把它全部放在一起。列表 5-4 显示了脚本的完整列表。打开一个编辑器，创建一个名为 `pi_bmp280.py` 的文件，并输入显示的源代码。

如您所见，借助新的库，您的 Python 脚本变得非常简短且易于编写。这是一个很好的例子，说明了 Python 社区成员如何自由地（好吧，大多数情况下）交换想法和共享代码以完成常见和不太常见的任务。

```
#
# RasPi I2C Sensor - Beginning Sensor Networks 2nd Edition
#
# 对于此脚本，我们连接到并从 I2C 传感器读取数据。我们使用 Adafruit 或 Sparkfun 的 BMP280 传感器模块，通过 Adafruit I2C Python 代码读取气压和海拔。
import board
import busio
import time
import adafruit_bmp280
# 首先，我们为我们的使用配置 BMP280 类实例。
i2c = busio.I2C(board.SCL, board.SDA)
bmp280 = adafruit_bmp280.Adafruit_BMP280_I2C(i2c)
# 在此情况下，为我们的位置校准海平面气压（hPa）
bmp280.sea_level_pressure = 1013.25
# 读取数据直到取消
while True:
try:
# 读取数据
pressure = float(bmp280.pressure)
altitude = bmp280.altitude
# 显示数据
print("海拔 {0:.2f} 处的气压为 {1:.2f} hPa。".format(pressure, altitude))
# 稍等片刻，以便传感器稳定
time.sleep(3)
# 捕获键盘中断（CTRL-C）按键
except KeyboardInterrupt:
break
列表 5-4
pi_bmp280.py 脚本
```

现在软件已经编写好了，让我们看看它做了什么。

### 测试传感器

与上一个项目一样，您需要以 root 用户身份运行脚本，使用 `python3 ./pi_bmp280.py`。这样做时，您可能一开始看不到任何输出；但一秒或两秒内，您应该开始看到如下所示的输出：

```
$ python3 ./pi_bmp280.py
海拔 1007.25 处的气压为 50.37 hPa。
海拔 1007.28 处的气压为 50.24 hPa。
海拔 1007.24 处的气压为 50.40 hPa。
海拔 1007.24 处的气压为 50.74 hPa。
海拔 1007.22 处的气压为 50.45 hPa。
海拔 1007.25 处的气压为 50.27 hPa。
海拔 1007.25 处的气压为 49.83 hPa。
海拔 1007.26 处的气压为 50.19 hPa。
海拔 1007.27 处的气压为 50.16 hPa。
```

下一节将探讨一个更复杂的项目，其中 Raspberry Pi 是一个数据收集器（一个聚合节点），通过 XBee 无线连接从传感器节点托管传感器数据。您将重用第 4 章中创建的传感器节点。如果您还没有阅读并成功构建第 4 章中的项目，您可能希望在继续之前返回并完成最后一个项目。

### 更多乐趣

BMP280 传感器读取气压，如您所见，但它还读取温度。将之前的代码修改为读取温度数据以及气压。

## 项目：为 XBee 传感器节点创建 Raspberry Pi 数据收集器

本项目结合了您在本章和第 2 章中学习的 Raspberry Pi 和 XBee 以及第 4 章中的 XBee 传感器节点的知识。更具体地说，您使用一个 Raspberry Pi 和一个远程传感器，通过 XBee 模块将传感器与 Raspberry Pi 连接起来。您已经从第 4 章中了解了基础知识，所以让我们直接进入正题。

### XBee 传感器节点

按照第 4 章的内容创建 XBee 传感器节点。提醒一下，该节点构建方式如图 5-19 所示。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig19_HTML.jpg](img/313992_2_En_5_Fig19_HTML.jpg)

图 5-19

XBee 传感器节点

如果您尚未配置第 4 章中的传感器节点或需要重置模块，您应该首先确保已加载最新固件，并使用表 5-1 中所示的设置。请注意，您不需要第 4 章中的*IR*设置，但如果您想重用该章节中使用的模块，那是可以的。

表 5-1

XBee 传感器节点选项和值

| 代码 | 设置名称 | 描述 | 值 |
| --- | --- | --- | --- |
| D3 | AD3/DIO3 | 触发模拟或数字数据记录 | 2—ADC |
| ID | PAN ID | 网络 ID | 8088 |
| NI | 节点标识符 | 节点名称 | TMP36 |
| V+ | 供电电压阈值 | 供电电压 | FFFF (始终发送) |

提示

请确保使用“`TMP36`”作为节点 ID（`NI`）。除非节点 ID 与以下代码中的值匹配，否则您的项目将不会返回结果。

协调器节点应使用最新固件和表 5-2 中所示的设置进行类似配置。

表 5-2

XBee 协调器选项和值

| 代码 | 设置名称 | 描述 | 值 |
| --- | --- | --- | --- |
| ID | PAN ID | 网络 ID | 8088 |
| NI | 节点标识符 | 节点名称 | 协调器 |

### 硬件

本项目的硬件设置非常简单。您只需使用 GPIO 头部分的一部分串行接口连接到 XBee 的串行接口。就这么简单！在完成并验证所有硬件连接后，不要打开 Raspberry Pi 或传感器节点的电源。我将在本节稍后告诉您何时打开电源。

您需要一个面包板和一个像第 4 章中使用的 XBee 面包板适配器；将其插入面包板。然后插入您的 Raspberry Pi 面包板适配器。现在将 3.3V 和地线连接到 XBee 适配器的引脚上。如果您使用的是 SparkFun 的 XBee Explorer Regulated（[`www.sparkfun.com/products/11373`](http://www.sparkfun.com/products/11373)），您可以连接到 5V 电源，因为 XBee Explorer 可以调节电源（因此得名）。如上图所示的 SparkFun 板在板的另一侧有一个串行接口引脚排。它还具有板载电压调节，以防您意外将 5V 引脚而不是 3.3V 引脚连接到探索器。

注意

如果您已将面包板引脚焊接在 XBee 适配器上，但尚未焊接串行 I/O 引脚的引脚，请花点时间做这件事。您可以通过另一个引脚连接 XBee，但合并的引脚会使连接稍微容易一些。

接下来，将 Raspberry Pi Cobber+上的 TXD（输出）引脚 GPIO 14 连接到 XBee Explorer 的 DIN 引脚。然后将 Raspberry Pi Cobble+上的 RXD（输入）引脚 GPIO 15 连接到 XBee Explorer 的 DOUT 引脚。图 5-20 显示了完成的连接。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig20_HTML.jpg](img/313992_2_En_5_Fig20_HTML.jpg)

图 5-20

将 XBee 连接到 Raspberry Pi

如果您不使用 SparkFun 适配器，请确保检查您适配器的文档，以确保您连接了正确的引脚。将您的协调器 XBee 模块插入适配器。

还有一件事需要做。Raspberry Pi 的设计师在启动时提供了连接串行终端的功能。在首选项中有一个设置可以启用此接口。默认情况下是禁用的。

要打开串行接口，打开一个终端并输入命令`sudo raspi-config`。这打开 Raspberry Pi 配置工具。要启用串行接口，在`raspi-config`中选择*接口选项*。最简单的方法是使用箭头键突出显示选择并按*ENTER*。

在下一屏上，选择*串行*选项，然后按照接下来的三个屏幕操作，选择*否*禁用串行登录外壳，选择*是*启用硬件串行端口，然后在确认页面上按*ENTER*。

当控制返回主屏幕时，使用*Tab*键选择*完成*，然后选择*是*允许 Raspberry Pi 重新启动。图 5-21 显示了屏幕序列和您应该选择的选择。

![../images/313992_2_En_5_Chapter/313992_2_En_5_Fig21_HTML.jpg](img/313992_2_En_5_Fig21_HTML.jpg)

图 5-21

启用串行接口（`raspi-config`）

在您的机器重新启动后，我们可以安装项目所需的软件。

### 软件

在编写脚本之前，您需要下载并安装一个特殊的库。本项目所需的软件是由 Digi 提供并由 Digi 开发的特殊 Python 模块，专门用于封装（使其易于使用）XBee 协议和帧处理机制。要安装模块，请执行以下命令：

```
$ sudo pip3 install digi-xbee
Looking in indexes: https://pypi.org/simple, https://www.piwheels.org/simple
Collecting digi-xbee
Downloading https://www.piwheels.org/simple/digi-xbee/digi_xbee-1.3.0-py3-none-any.whl (224kB)
100% |████████████████| 225kB 10kB/s
Collecting srp (from digi-xbee)
Downloading https://www.piwheels.org/simple/srp/srp-1.0.15-py3-none-any.whl
Requirement already satisfied: pyserial>=3 in /usr/lib/python3/dist-packages (from digi-xbee) (3.4)
Requirement already satisfied: six in /usr/lib/python3/dist-packages (from srp->digi-xbee) (1.12.0)
Installing collected packages: srp, digi-xbee
Successfully installed digi-xbee-1.3.0 srp-1.0.15
```

这个库包含许多用于与 XBee 模块一起工作的类，并为您的项目提供了许多示例。我们将看到您可以使用库的其中一种方法。有关库中其他功能的更多详细信息，您可以使用以下 URL 下载 Digi-Python 程序员指南：[`https://xbplib.readthedocs.io/en/latest/getting_started_with_xbee_python_library.html`](https://xbplib.readthedocs.io/en/latest/getting_started_with_xbee_python_library.html)

如果您想查看库本身的代码，可以在 GitHub 上查看：[`https://github.com/digidotcom/xbee-python`](https://github.com/digidotcom/xbee-python)。

一旦安装了库，您就可以开始使用了。对于这个示例，我们将使用基本的 `XBeeDevice` 库以及辅助库 `IOLine` 和 `IOMode`，如下所示：

```python
from digi.xbee.devices import XBeeDevice
from digi.xbee.io import IOLine, IOMode
```

在实例化这些类之前，让我们做一些定义，以便更容易维护并提高源代码的可读性。在这种情况下，您创建对串行端口、波特率、远程节点名称（来自传感器节点设置中的“NI”）、远程节点上连接传感器的模拟线路以及采样率的引用：

```python
SERIAL_PORT = "/dev/ttyS0"
BAUD_RATE = 9600
# 我们想要监控/请求数据的模拟引脚
ANALOG_LINE = IOLine.DIO3_AD3
SAMPLING_RATE = 15
```

**注意**

如果您已更改 XBee 模块的波特率，则必须在此处使用该波特率。

现在，您可以按照以下方式实例化 `XBeeDevice` 类。传入之前定义的串行端口和波特率。

```python
device = XBeeDevice(SERIAL_PORT, BAUD_RATE)
```

现在我们已经准备好进入程序的核心部分。我们将使用两种您可能以前没有使用过的方法。首先，我们将创建一个方法来连接到 ZigBee 网络，并检索一个远程 XBee 模块类的实例，我们可以用它来读取数据。其次，我们将创建第二个方法，用于以采样率读取数据。这被称为回调方法，因为它由库用于“回调”到您的程序，每当采样率指示读取数据时。

以下代码显示了用于设置远程设备的方法 `get_remote_device()`。在这里，我们连接到网络，然后要求网络通过节点 ID (`NI`) 搜索我们的远程节点，如果找到，我们捕获其地址，请求模拟线路，并最终设置采样率。如果您遵循了第 4 章的示例，这将看起来很熟悉。

```python
def get_remote_device():
    """从网络获取远程节点
    Returns:
    """
    # 请求网络类并在网络中搜索远程节点
    xbee_network = device.get_network()
    remote_device = xbee_network.discover_device(REMOTE_NODE_ID)
    if remote_device is None:
        print("ERROR: Remote node id {0} not found.".format(REMOTE_NODE_ID))
        exit(1)
    remote_device.set_dest_address(device.get_64bit_addr())
    remote_device.set_io_configuration(ANALOG_LINE, IOMode.ADC)
    remote_device.set_io_sampling_rate(SAMPLING_RATE)
```

以下显示了名为 `io_sample_callback()` 的回调方法。在这个方法中，我们以特殊格式（见以下代码）在名为 `sample` 的参数中获取传递的样本。我们还获取远程节点的实例 `remote` 和样本的时间 `time`。因此，您不仅可以看到样本的来源，还可以看到样本的日期和时间。这很酷！

```python
def io_sample_callback(sample, remote, time):
    print("从 {0} 读取 {1}:".format(REMOTE_NODE_ID,
                                     remote.get_64bit_addr()))
    # 获取摄氏度温度
    temp_c = ((sample.get_analog_value(ANALOG_LINE) * 1200.0 / 1024.0) – 500.0) / 10.0
    # 计算华氏度温度
    temp_f = ((temp_c * 9.0) / 5.0) + 32.0
    print("\t 温度是 {0}C. {1}F".format(temp_c, temp_f))
    # 计算节点电压
    volts = (sample.power_supply_value * (1200.0 / 1024.0)) / 1000.0
    print("\t 供电电压 = {0}v".format(volts))
```

注意我们还在这个方法中放置了解码数据的代码。具体来说，我们计算摄氏度温度，将其转换为华氏度，并计算节点的电压。我将代码的细节留作练习，但我们已经使用了之前示例中的公式。

好的，现在只剩下将所有这些放在一起。我们遵循 Digi-Python 示例中提出的模式，通过将代码包裹在 `try...except` 块中来捕获错误。在块内部，我们简单地打开设备类实例（启动实例），获取远程设备，并注册回调方法。我们使用无限循环配置，并捕获键盘 `Ctrl+C` 命令来退出脚本。

```python
try:
    print("欢迎使用读取远程 TMP36 传感器的示例！")
    device.open()  # 打开设备类
    # 设置远程设备
    get_remote_device()
    # 注册一个监听器来处理本地设备接收到的样本。
    device.add_io_sample_received_callback(io_sample_callback)
    while True:
        pass
except KeyboardInterrupt:
    if device is not None and device.is_open():
        device.close()
```

在我们将代码作为一个整体查看之前，让我们讨论参数 `sample` 返回的数据格式。在这里，由于我们请求了模拟线路 `DIO3_AD3`，我们看到样本是一个包含两个字典的元组：第一个是数据样本，第二个是电源电压。如果您简单地打印 `sample` 参数的值，您将看到它是如何形成的。以下代码显示了测试运行中返回的一些数据的示例：

```
> {[IOLine.DIO3_AD3: 563], [Power supply voltage: 3277]}
> {[IOLine.DIO3_AD3: 565], [Power supply voltage: 3269]}
> {[IOLine.DIO3_AD3: 565], [Power supply voltage: 3273]}
> {[IOLine.DIO3_AD3: 564], [Power supply voltage: 3272]}
> {[IOLine.DIO3_AD3: 563], [Power supply voltage: 3273]}
> {[IOLine.DIO3_AD3: 569], [Power supply voltage: 3269]}
> {[IOLine.DIO3_AD3: 566], [Power supply voltage: 3269]}
> {[IOLine.DIO3_AD3: 564], [Power supply voltage: 3268]}
```

现在，让我们将所有这些放在一起，看看完整的代码看起来像什么。打开一个编辑器，创建文件 `pi_xbee.py`，并输入列表 5-5 中的代码。

# Raspberry Pi 数据聚合器 - 第二版传感器网络入门

对于此脚本，我们从通过串行接口连接到 Raspberry Pi 的 ZigBee 协调器读取 XBee 远程数据模式的数据。

读取的数据包括来自 `DIO3/AD3` 的模拟值和当前电压值。

```python
from digi.xbee.devices import XBeeDevice
from digi.xbee.io import IOLine, IOMode

# Raspberry Pi 的串行端口
SERIAL_PORT = "/dev/ttyS0"
# 连接到 Raspberry Pi 的 XBee 模块的波特率
BAUD_RATE = 9600
# 远程节点（NI）的名称
REMOTE_NODE_ID = "TMP36"
# 我们想要监控/请求数据的模拟引脚
ANALOG_LINE = IOLine.DIO3_AD3
# 采样率
SAMPLING_RATE = 15

# 获取 XBee 设备类的实例
device = XBeeDevice(SERIAL_PORT, BAUD_RATE)

# 连接到网络并按 ID 获取远程节点的方法
def get_remote_device():
    """从网络获取远程节点
    返回：
    """
    # 请求网络类并在网络中搜索远程节点
    xbee_network = device.get_network()
    remote_device = xbee_network.discover_device(REMOTE_NODE_ID)
    if remote_device is None:
        print("ERROR: 远程节点 ID {0} 未找到。".format(REMOTE_NODE_ID))
        exit(1)
    remote_device.set_dest_address(device.get_64bit_addr())
    remote_device.set_io_configuration(ANALOG_LINE, IOMode.ADC)
    remote_device.set_io_sampling_rate(SAMPLING_RATE)

def io_sample_callback(sample, remote, time):
    print("从 {0} 读取数据，时间为 {1}:".format(REMOTE_NODE_ID,
                                                remote.get_64bit_addr()))
    # 获取摄氏度温度
    temp_c = ((sample.get_analog_value(ANALOG_LINE) * 1200.0 / 1024.0) – 500.0) / 10.0
    # 计算华氏度温度
    temp_f = ((temp_c * 9.0) / 5.0) + 32.0
    print("\t 温度为 {0}C. {1}F".format(temp_c, temp_f))
    # 计算供电电压
    volts = (sample.power_supply_value * (1200.0 / 1024.0)) / 1000.0
    print("\t 供电电压 = {0}v".format(volts))

try:
    print("欢迎使用读取远程 TMP36 传感器的示例！")
    device.open()  # 打开设备类
    # 设置远程设备
    get_remote_device()
    # 注册一个监听器来处理本地设备接收到的样本。
    device.add_io_sample_received_callback(io_sample_callback)
    while True:
        pass
except KeyboardInterrupt:
    if device is not None and device.is_open():
        device.close()
```

### 测试最终项目

现在你可以运行你的脚本并观察输出。使用 `python3 ./pi_xbee.py` 启动脚本。列表 5-6 显示了脚本的示例输出。为了看到数据变化，我简单地触摸了传感器（小心不要短路引脚），让我的体热增加了读取的值。

```
$ python3 ./pi_xbee.py
欢迎使用读取远程 TMP36 传感器的示例！
从 TMP36 读取数据，时间为 0013A2004192DB79:
温度为 15.9765625C. 60.7578125F
供电电压 = 3.840234375v
从 TMP36 读取数据，时间为 0013A2004192DB79:
温度为 16.2109375C. 61.1796875F
供电电压 = 3.830859375v
从 TMP36 读取数据，时间为 0013A2004192DB79:
温度为 16.2109375C. 61.1796875F
供电电压 = 3.835546875v
从 TMP36 读取数据，时间为 0013A2004192DB79:
温度为 16.09375C. 60.96875F
供电电压 = 3.834375v
从 TMP36 读取数据，时间为 0013A2004192DB79:
温度为 15.9765625C. 60.7578125F
供电电压 = 3.835546875v
从 TMP36 读取数据，时间为 0013A2004192DB79:
温度为 16.6796875C. 62.0234375F
供电电压 = 3.830859375v
从 TMP36 读取数据，时间为 0013A2004192DB79:
温度为 16.328125C. 61.390625F
供电电压 = 3.830859375v
从 TMP36 读取数据，时间为 0013A2004192DB79:
温度为 16.09375C. 60.96875F
供电电压 = 3.8296875v
```

你看到了类似的内容吗？如果是这样，你做得很好，现在你已经拥有了构建传感器节点和基于 Raspberry Pi 的传感器数据聚合器的知识。

如果你没有看到任何数据，请回到第 4 章，并遵循该章节最后一个项目的故障排除提示。你始终可以将协调器模块插入 USB 探测器，并在你的个人计算机上使用终端程序来查看是否从 XBee 传感器节点接收到了数据。

**提示**

如果你没有看到任何数据，请关闭你的传感器节点和 Raspberry Pi。将协调器模块从 Raspberry Pi 上取下，插入 USB XBee 探测器，将其插入你的个人计算机，然后连接一个串行程序到端口，然后启动你的传感器节点。几秒钟后，你应该在协调器节点上看到接收到的数据。

### 更多乐趣

如果你想扩展项目，你可以添加第二个 XBee 传感器节点，并修改代码以指定数据来自哪个节点。例如，脚本应记录（写入标准输出）数据来源以及从 XBee 读取的传感器数据。

## 零件购物清单

本章中需要一些组件来完成项目；它们列在表 5-3 中。其中一些，如 XBee 模块和支持硬件，也包括在第 4 章的购物清单中。

**表 5-3 所需组件**

| 项目 | 供应商 | 估计成本 USD | 需要数量 |
| --- | --- | --- | --- |
| Raspberry Pi Model B | 大多数在线商店，如 Adafruit、SparkFun 和 Mouser | $35.00 和以上^(⁴⁸) | 1 |
| 5V 电源（3A、3B、3B+） | [www.pishop.us/product/wall-adapter-power-supply-micro-usb-2-4a-5-25v/](http://www.pishop.us/product/wall-adapter-power-supply-micro-usb-2-4a-5-25v/) | $9.95 | 1 |
| 5V 电源（4B） | [www.raspberrypi.org/products/type-c-power-supply/](http://www.raspberrypi.org/products/type-c-power-supply/) | $8.00 | 1 |
| HDMI 或 HDMI 到 DVI 线缆 | 大多数在线和零售商店 | 不等 | 1 |
| HDMI 或 DVI 显示器 | 大多数在线和零售商店 | 不等 | 1 |
| USB 键盘 | 大多数在线和零售商店 | 不等 | 1 |
| USB Type A 到 micro-USB 雄性 | 大多数在线和零售商店 | 不等 | 1 |
| SD 卡，2GB 或以上 | 大多数在线和零售商店 | 不等 | 1 |
| Raspberry Pi Cobbler+（你也可以使用 T-Cobbler+） | [www.adafruit.com/products/2028](http://www.adafruit.com/products/2028) | $7.95 | 1 |
| [www.adafruit.com/products/2029](http://www.adafruit.com/products/2029) | | | |
| 150 欧姆电阻 | 大多数在线和零售商店 | 不等 | 1 |

| 0.10mF 电容 | 大多数在线和零售商店 | 不等 | 1 |
| 10K 欧姆电阻 | 大多数在线和零售商店 | 不等 | 1 |
| LED | 大多数在线和零售商店 | 不等 | 1 |
| DS18B20 数字温度传感器 | [www.adafruit.com/product/374](http://www.adafruit.com/product/374) | $3.95 | 1 |
| 按钮开关 | 大多数在线和零售商店 | 不等 | 1 |
| BMP280 传感器 | [www.adafruit.com/products/2651](http://www.adafruit.com/product/2651) | $9.95 | 1 |
| 面板（非迷你型） | [www.sparkfun.com/products/9567](http://www.sparkfun.com/products/9567) | $5.95 | 2 |
| [www.adafruit.com/product/64](http://www.adafruit.com/product/64) |
| XBee Explorer Regulated | [www.sparkfun.com/products/11373](http://www.sparkfun.com/products/11373) | $9.95 | 2 |

## 摘要

在本章中，你了解了树莓派的起源，包括对硬件的游览和可用的操作系统的列表。你发现了如何创建 SD 启动镜像，并学习了如何开始使用树莓派。

你还发现了如何使用 GPIO 引脚点亮 LED 灯，从传感器读取数据，以及通过 XBee 从 XBee 传感器节点读取数据。通过执行这些项目，你比大多数人学到了更多关于树莓派的知识。

现在，你应该开始看到构建传感器网络各个部分的整合。你已经探索了用于无线通信的 XBee 模块，使用 XBee 和树莓派托管传感器，甚至如何使用这两个平台构建聚合传感器节点。

我们通过检查 Arduino 平台来完成对传感器节点的游览。在下一章中，我们将学习 Arduino 是什么以及如何用它托管传感器。酷！

脚注 1 2 3 4 5 6 7 8 9 10 11 12 13