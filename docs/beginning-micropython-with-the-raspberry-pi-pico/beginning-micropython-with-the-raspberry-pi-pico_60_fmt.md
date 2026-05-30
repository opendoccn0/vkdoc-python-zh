# 13. 为云端介绍物联网

到目前为止，在本书中，我们已经了解到 Raspberry Pi Pico 是一款功能强大的小型微控制器，它具有如此小巧的包装。它价格低廉且易于编程。然而，有一个缺点——没有直接连接到互联网的方式。至少，不是直接，因为它没有 WiFi 支持。我们将在本章中看到如何添加 WiFi 支持。

在前面的章节中，你已经看到了许多项目，从非常基础的到高级的难度；现在是时候讨论如何通过云使你的物联网数据可供他人查看。更具体地说，你将获得一个关于更流行的云计算服务和解决方案可能性的小窥视。

我说窥视，因为在一章中不可能涵盖所有可行的云服务解决方案中的物联网解决方案。再次强调，这是一个通过学习一点关于某事并在实践中看到它来帮助你开始的地方。

在本章中，我们将概述云是什么以及它是如何用于物联网解决方案的。本章还简要概述了流行的物联网云系统，以及使用我们之前的一些项目的一个简短示例，以给你一个关于可能性和如何修改项目以使用互联网的感觉。

云：那不就是营销炒作吗？

不要相信所有关于包含“云”在内的任何产品的炒作或销售谈话。云计算服务和资源应可通过互联网从任何地方访问，通过订阅（付费或免费）提供给你，并允许你消费或生产并共享涉及的数据。此外，考虑到你必须有权访问云才能获取你的数据。因此，如果服务不可用（或关闭），你将没有其他选择。

由于所介绍的技术在实现上相当独特（但在概念上简单），我将项目硬件和编程保持到最小努力。

## 概述

除非你住在非常偏僻的地方，否则你一定被关于云和物联网的谈话所淹没。你在杂志和电视上看到过广告，或在其他书籍中读到过，或参加过研讨会或会议。除非你花时间学习云的含义，否则你可能会想知道所有这些喧嚣是什么意思。

### 什么是云？

简单地说，云是通过互联网提供的服务的一个名称。这些可以是你可以访问的服务器（在更大的服务器上作为虚拟机运行），提供访问特定软件或环境的系统，或者你可以附加到其他资源的资源，如磁盘或 IP 地址。云背后的技术包括网格计算（分布式处理）、虚拟化和网络。正确的科学术语是云计算。虽然深入探讨云计算超出了本书的范围，但了解你可以使用云计算服务来存储你的传感器数据就足够了。

### 那么，云计算是什么？

“云计算”这个术语被过度使用，已经变成了某些人的营销术语。真正的云计算解决方案是向订阅者（客户）提供的服务，这些服务通过虚拟化、网格计算（分布式处理和存储）以及支持虚拟化硬件和软件的设施组合而成，例如与订阅相关联的 IP 地址，而不是与物理设备相关联。因此，您可以随时使用和丢弃资源以满足您的需求。

这些资源、服务和功能根据使用模式（称为*订阅计划*或*层级*）定价，您可以根据需要支付很少或很多。例如，如果您需要更多的处理能力，您可以升级到提供更多 CPU 核心、更多内存等的订阅级别。因此，您只需为所需的部分付费，这意味着组织可以在基础设施上节省大量资金。

一个典型的例子是，当组织经历一段短暂而强烈的工作量，需要额外的资源来保持其产品和服务的可行性时。使用云计算，组织可以临时增加其基础设施能力，一旦峰值过去，就可以将规模恢复到正常。这比为了那个单一事件租用或购买大量硬件要好得多。

遗憾的是，有些供应商提供的云计算解决方案（通常表述为*云启用*或简单地*云*）远远达不到完整解决方案的水平。在大多数情况下，它们不过是昨天的基于互联网的存储和可视化。幸运的是，Microsoft Azure 是真实的：一个功能齐全的云计算解决方案，具有令人印象深刻的特性，几乎可以支持您所能想象的任何云计算解决方案。

提示

如果您想了解更多关于云计算及其许多方面的信息，请参阅[`https://en.wikipedia.org/wiki/Cloud_computing`](https://en.wikipedia.org/wiki/Cloud_computing)。

### 云如何帮助物联网？

好的，既然我们已经知道了云系统是什么，它们是如何帮助我的物联网项目的？有各种方式，但最常见的是存储和展示数据的机制，而不是在本地存储或甚至在远程系统（如专用数据库服务器）上存储。也就是说，您可以将从传感器收集的数据发送到云中进行存储，甚至可以使用额外的云服务通过图表、图形或纯文本来查看数据。在数据展示方面，您所能做到的极限是无限的。

但是，存储数据并不是您在云中可以利用的唯一功能。还有其他服务可以帮助您将它们链接起来，形成一个解决方案。例如，大多数付费物联网云系统提供可以“交流”的功能，允许您将它们链接起来，快速构建一个解决方案。这些功能通常被称为组件而不是服务，但这两个术语都适用。

例如，在 Microsoft Azure 中，您可以使用几个组件之一来存储数据，然后将其链接到其他组件，允许您通过查询修改数据，将数据路由到其他地方（甚至到另一个云服务供应商），以及到几个组件之一来显示数据。是的，它确实是一套类似积木的东西。

现在我们已经对云系统有了总的概述，让我们来看看那些直接支持物联网项目的系统。

## 物联网云系统

有许多物联网云供应商提供各种产品、容量和功能，以匹配您为物联网项目所能想到的任何东西。由于有这么多供应商提供物联网解决方案，选择一个可能会很困难。以下是从云行业顶级供应商中更受欢迎的物联网提供的简洁列表：

*   *Oracle IoT*: [`www.oracle.com/internet-of-things/`](http://www.oracle.com/internet-of-things/)

*   *Microsoft Azure IoT Hub*: [`https://azure.microsoft.com/en-us/product-categories/iot/`](https://azure.microsoft.com/en-us/product-categories/iot/)

*   *Google IoT Core*: [`https://cloud.google.com/iot-core`](https://cloud.google.com/iot-core)

*   *IBM IoT*: [`www.ibm.com/internet-of-things`](http://www.ibm.com/internet-of-things)

*   *Arduino IoT Cloud*: [`www.arduino.cc/en/IoT/HomePage`](http://www.arduino.cc/en/IoT/HomePage)

*   *Adafruit IO*: [`https://io.adafruit.com/`](https://io.adafruit.com/)

*   *If This Then That (IFTTT)*: [`https://ifttt.com/`](https://ifttt.com/)

*   *MathWorks ThingSpeak*: [`https://thingspeak.com/`](https://thingspeak.com/)

大多数供应商提供商业产品，但一些如 Google、Azure、Arduino、IFTTT 和 ThingSpeak 提供有限的免费账户。一些是免费的，如 Adafruit IO 和 Arduino IoT Cloud，但可能限制您使用特定的平台或更小的一组功能。正如您所推测的，一些提供的是复杂解决方案，学习曲线陡峭，但 IFTTT 和 ThingSpeak 的提供简单易用。由于我们希望找到一个易于使用（且免费！）的解决方案，因此我们将在下一章中使用 ThingSpeak 来完善我们对物联网云系统的介绍。

提示

如果您想或需要使用其他供应商，在开始编写代码之前，务必仔细阅读所有教程。

让我们来看看支持物联网项目的云系统中可用的服务类型。

### 可用的物联网云服务

物联网项目为我们提供了深入了解周围世界的绝佳机会，无论我们身处何地，都可以观察来自世界各地的事件。为了应对这些能力，物联网云服务提供了一系列您可以在应用程序中利用的服务。

这些服务包括数据收集、设备管理、执行分析，甚至还有应用和处理的扩展，供您利用。例如，一些供应商包括完整用户管理，您可以为人们提供用户帐户，让他们登录并使用您的云解决方案，查看您的数据。

以下列出了一些可用的服务类型。一些供应商可能不提供所有服务，而且供应商之间常见的服务可能在不同供应商之间工作方式大相径庭。然而，这应该能给您一个关于可用服务及其功能集的一般概念：

*   *设备管理*：允许您设置、管理和跟踪您的物联网网络中的设备。

*   *数据存储*：允许您将物联网数据存储在临时（通常免费使用几天）或永久（付费）存储中。

*   *数据分析*：允许您对数据进行分析，以找到趋势、异常或任何形式的分析查询。

*   *数据查询和筛选*：您可以在数据发送到云服务后执行查询或筛选您的物联网数据，以便进行详细展示或转换。

*   *大数据*：允许您存储大量数据并对数据进行操作（例如数据仓库）。

*   *可视化工具*：各种仪表板和图形，您可以使用它们以有意义的方式展示您的数据（电子表格、饼图等）。

*   *高可用性*：提供功能，即使在您的云服务器（或供应商的）部分失败或因网络问题离线的情况下，您也可以继续运行。


*   *第三方集成*：允许您将您的物联网服务连接到其他供应商的物联网服务器。例如，将您的 Adafruit IO 数据连接到 IFTTT 以触发短信消息。

*   *安全（数据、用户）*：为您的应用程序提供管理用户帐户、安全访问等功能的支持。

*   *加密*：允许您在云中或在将数据从一项服务传输到另一项服务时加密您的数据。

*   *部署*：类似于设备管理，但在更大规模上，您可以使用常见的配置文件、操作系统、配置等构建物联网设备。

*   *可扩展性*：从少量设备和服务扩展到许多设备的能力。这通常仅在较大的、付费供应商服务中可用。

*   *APIs（Rest，编程）*：允许您编写代码以直接与服务通信，而不是发出 Web 请求。这通常是较大、付费供应商服务的一部分。

对于我们的入门级物联网项目，我们将关注这些服务的一个子集，这些服务可以归纳为几个类别。让我们看看您可能立即想要开始使用的最常见服务。

### 数据存储

这些服务允许您在云中而不是在本地设备上存储您的数据。某些数据，如警报或通知，不需要存储，您应该考虑您是否需要将来使用这些数据，并且这取决于项目。例如，如果您想创建一个天气警报项目，您可能不在乎一周或一个月前的温度是多少。然而，如果您想做一些业余天气预报，您将需要存储一段时间的数据（可能是几年）。您可能考虑在本地存储数据，这对于某些平台（如 Raspberry Pi）可能是可能的，但 Arduino 和类似板子的存储能力非常有限。

因此，如果您需要存储数据一段时间，并且本地存储不是选项，您在选择云供应商时应考虑这一点。寻找数据将如何存储、将数据发送到服务所需的机制以及如何从服务中获取数据。

### 数据转换（查询）

这些服务允许您在数据流向或通过云服务时对数据进行查询。您可能只想向用户展示数据的一个子集，或者您可能想筛选数据，以便显示来自某些设备、日期等的特定视图。

您可能想要考虑这些服务的案例是物联网项目，这些项目从多个传感器和多个设备收集数据，并且数据存储了一段时间。例如，如果您有地理上分布广泛的设备，您可能只想看到这些设备中的一部分数据。同样，如果您有来自几个时间段的、小时、天和周的数据，您可能只想看到特定时间的数据。

### 可视化工具

这些服务以及路由和消息传递是入门级物联网项目中最常用的。这些服务简单来说就是允许您在互联网上查看您的数据。这可能只是一个简单的数据列表，或者它可能是一个复杂的数据仪表板，其中包含用户可以用来操纵显示的控制。幸运的是，大多数云供应商提供了一套强大的工具（有些甚至超过一套），您可以使用这些工具向自己或用户展示数据。

### 路由和消息传递

这些服务是物联网云的核心或骨架。它们包括将不同服务粘合在一起的内聚剂。更具体地说，它们提供了机制，让您可以将设备连接到服务，以及将服务连接到其他服务（如查询、筛选和可视化工具），允许您使用多个云服务构建物联网解决方案。我们将在下一节中看到一个此类服务的示例。

现在我们已经概述了物联网云服务以及我们将遇到的最常见服务，让我们跳入一个简单的示例，使用网页来控制硬件。

但在我们这样做之前，让我们谈谈 Pico 的基本网络功能。

## 将您的 Pico 连接到互联网

在 Pico 发布时，没有可用的选项可以将您的 Pico 连接到互联网，除了将其连接到另一个微控制器（或 Raspberry Pi）以提供连接性。这些选项仍然可用（且有效），但它们设置和编程起来并不简单。我们想要的是一个模块，我们可以将其连接到 Raspberry Pi 以将其连接到互联网，并提供基本的 TCP/IP 操作能力。幸运的是，这样的模块存在！在我们查看该模块之前，让我们回顾一下今天可用的模块。

### Pico WiFi 模块

目前，可供我们将 Pico 连接到互联网的模块数量不多。以下是一些可供选择的模块。虽然这是一个简短的列表，但未来肯定会有更多选项：

*   **Raspberry Pi Pico 的 ESP8266 WiFi 模块**：[`https://thepihut.com/collections/pico/products/esp8266-wifi-module-for-raspberry-pi-pico`](https://thepihut.com/collections/pico/products/esp8266-wifi-module-for-raspberry-pi-pico) ($9.94)

*   **DiP-Pi WiFi Master for Raspberry Pi Pico**：[`https://thepihut.com/collections/pico/products/dip-pi-wifi-master-for-raspberry-pi-pico`](https://thepihut.com/collections/pico/products/dip-pi-wifi-master-for-raspberry-pi-pico) ($16.89)

*   **Maker Pi Pico Base**：[`https://thepihut.com/collections/pico/products/maker-pi-pico-base-without-pico`](https://thepihut.com/collections/pico/products/maker-pi-pico-base-without-pico) ($8.81)

*   **Pico Wireless Pack**：[`https://shop.pimoroni.com/products/pico-wireless-pack`](https://shop.pimoroni.com/products/pico-wireless-pack) ($13.20)

大多数模块都是设计成外部模块，您需要单独编程，然后使用串行或类似的代码库来传输数据。这与将您的 Pico 连接到另一个微控制器的概念相同，这并不足以快速入门或使其变得容易。

让我们更深入地了解这些选项中的每一个。

#### Raspberry Pi Pico 的 ESP8266 WiFi 模块

这个模块是一个 WiFi 扩展模块，允许您通过中间模块将 Pico 连接到互联网。具体来说，ESP8266 WiFi 模块内置了 ESP-12 芯片，该芯片设计用于通过串行连接处理命令。图 13-1 展示了该模块。注意右边的 ESP-12 模块。还有两个按钮用于编程 ESP-12 模块（复位和引导）。在电路板的底部有一组母座，允许您直接将模块连接到 Pico 或使用我们在前面章节中看到的 Pico Omnibus 主板 ([`https://shop.pimoroni.com/products/pico-omnibus`](https://shop.pimoroni.com/products/pico-omnibus))。

![](img/514495_1_En_13_Fig1_HTML.jpg)

图 13-1

ESP8266 WiFi 模块（由 thepihut.com 提供）

该模块通过支持 TCP/UDP 通信协议的 UART AT 命令进行控制。以下是从产品网站上找到的一个示例代码文件的摘录：

```
sendCMD("AT","OK")
sendCMD("AT+CWMODE=3","OK")
sendCMD("AT+CWJAP=\""+SSID+"\",\""+password+"\"","OK",20000)
sendCMD("AT+CIFSR","OK")
sendCMD("AT+CIPSTART=\"TCP\",\""+ServerIP+"\","+Port,"OK",10000)
sendCMD("AT+CIPMODE=1","OK")
sendCMD("AT+CIPSEND",">"
```

如您所见，我们没有使用任何特殊的库；而是在 UART（即串行）连接上发送 AT 命令到模块。虽然这有助于消除 GPIO 问题（用于其他模块的模块使用的引脚），但以这种方式编程 TCP/IP 连接有些繁琐。幸运的是，产品网站上提供了几个工作示例.^(²⁶)

请参阅 [www.waveshare.com/wiki/Pico-ESP8266](http://www.waveshare.com/wiki/Pico-ESP8266) 了解有关使用此模块的文档和更多信息。

#### DiP-Pi WiFi Master for Raspberry Pi Pico

此模块与上一个模块类似，它也在底部有一个母座，允许您将其连接到 Pico，并支持类似的 WT8266 WiFi 芯片，您可以通过 AT 命令访问它。图 13-2 展示了 DiP-Pi WiFi Master。

![](img/514495_1_En_13_Fig2_HTML.jpg)

图 13-2

DiP-Pi WiFi Master for Raspberry Pi Pico（由 thepihut.com 提供）


遗憾的是，尽管他们列出了 WiFi 代码示例（[`https://dip-pi.com/ready-to-use-examples`](https://dip-pi.com/ready-to-use-examples)），但 WiFi 链接不可用，这表明将来可能会有示例。然而，产品的操作手册中详细介绍了 WiFi 模块的功能以及支持的 AT 命令链接。

请参阅 [`dip-pi.com/installation-and-operating-manuals`](https://dip-pi.com/installation-and-operating-manuals) 下载此模块的文档。

#### Maker Pi Pico Base

我们首次在第一章中看到了 Maker Pi Pico Base。回想一下，它支持 Grove 模块以及许多其他优秀功能。虽然它没有 WiFi 模块，但 Pico Base 在右侧有一个特殊的连接器，允许您将 ESP-01 模块连接到板子上以提供互联网功能。图 13-3 展示了带有突出显示 ESP-01 连接器的底板。

![](img/514495_1_En_13_Fig3_HTML.jpg)

图 13-3

Maker Pi Pico Base（由 thepihut.com 提供）

与其他模块一样，这也需要通过类似于 ESP8266 WiFi 模块的 AT 命令来编程 ESP-01。幸运的是，您可以在 ESP-01 上加载 MicroPython 并编写连接到互联网的 Python 代码。遗憾的是，产品网站上目前没有示例来展示如何做到这一点，但您可以遵循其他模块的类似示例作为指南。

如果您已经拥有 Maker Pi Pico Base 和 ESP-01（或类似模块），这可能是最经济的选择。只要您能整理好 AT 命令，您就可以使此选项为您所用。

请参阅 [`github.com/CytronTechnologies/MAKER-PI-PICO`](https://github.com/CytronTechnologies/MAKER-PI-PICO) 了解有关使用此模块的文档和更多信息。

#### Pico Wireless Pack

Pico Wireless Pack 是 `pimoroni.com` 的另一款优秀产品。该模块在底部有一个熟悉的母座，允许您直接将其连接到 Pico。它还有一个 SD 卡！哇。

虽然它也基于 ESP32 芯片，但您无需使用 AT 命令即可访问它。事实上，Pimoroni 提供了一个定制的 MicroPython uf2 图像，其中包含所有 Pimoroni Pico 特定的库，包括网络库。图 13-4 展示了 Pico Wireless Pack。

![](img/514495_1_En_13_Fig4_HTML.jpg)

图 13-4

Pico Wireless Pack（由 thepithut.com 提供）

Pico Wireless Pack 与需要使用 AT 代码控制板载 ESP 处理器的最后一个模块不同。相反，我们可以使用一个旨在简化 WiFi 模块使用的库。为了说明编程方式的差异，以下显示了与前面 AT 命令示例相同的代码。您认为哪一个更直观？

```
import project8.ppwhttp as ppwhttp
WIFI_SSID = "your SSID here!"
WIFI_PASS = "Your PSK here!"
ppwhttp.start_wifi(WIFI_SSID, WIFI_PASS)
```

这比使用 AT 命令更容易理解，除非您精通它们的使用。

该模块上还有一个用户可配置的按钮、一个 RGB LED 和一个 SD 卡读卡器，这是一个很好的功能。请参阅 [`shop.pimoroni.com/products/pico-wireless-pack`](https://shop.pimoroni.com/products/pico-wireless-pack) 了解有关使用此模块的文档和更多信息。

注意

Pico Wireless Pack 的文档指出，SD 卡的库是实验性的，但只要您用于基本的文件读写，就不应该有问题。

#### 那么，您会选择哪一个？

只有其中一个模块支持除基于 UART 的 AT 命令之外的其他编程接口。这意味着对于想要将 Pico 连接到互联网并使用类似于其他平台使用的网络代码的我们来说，只有一个选择。因此，我们将使用允许我们使用 Pico 与 TCP/IP 连接工作的一个模块——来自 `pimoroni.com` 的 Pico Wireless Pack。

### 使用 Pico 无线套件

要使用 Pico 无线套件，您必须下载所有 Pimoroni 特定的库，并将您的 Pico 设置为使用它们，这可能是一个耗时的过程。幸运的是，您可以避免所有这些，只需下载他们的自定义 Pico 引导镜像并将其复制到您的 Pico 上。

首先，访问 [`github.com/pimoroni/pimoroni-pico/releases/`](https://github.com/pimoroni/pimoroni-pico/releases/) 并下载位于 `v0.3.2` 文件夹中的文件，类似于以下内容（文件夹和文件的版本号可能不同）：

```
v0.3.2/pimoroni-pico-v0.3.2-micropython-v1.17.uf2
```

您可以参考第 1 章了解如何设置您的 Pico 以使用新的引导镜像，但简而言之，您只需将 Pico 从您的 PC 上移除，按住 *BOOTSEL* 按钮，然后将 Pico 连接到您的 PC。一旦 Pico 以驱动器的形式打开，您可以将 `.uf2` 文件复制到驱动器，然后移除 Pico 并重新连接。

注意

您必须使用 Pimoroni 的自定义 `.uf2` 才能使用 Pico 无线套件示例和本章及下一章中的项目。

与 Pico 的其他一些 WiFi 产品不同，Pico 无线套件在 Pimoroni GitHub 网站上有几个简单的示例。您可以在 [`github.com/pimoroni/pimoroni-pico/tree/main/micropython/examples/pico_wireless`](https://github.com/pimoroni/pimoroni-pico/tree/main/micropython/examples/pico_wireless) 找到无线套件的 WiFi 示例代码。

让我们看看几个简单的示例，以确保该模块在我们的 WiFi 上正常工作。一个是简单的实用程序，但另一个是展示您如何构建简单的 Web 服务器并在 Pico 上运行的巧妙示例。具体来说，它是一个简单的 HTTP（超文本传输协议^(²⁷)) 监听器，它接受特定端口的命令并通过发送预格式化的 HTML 返回给客户端。

我们现在不会分析代码；相反，我们将专注于使示例工作所需的机制。我们将在稍后的部分中了解更多关于 HTTP 服务器工作细节的详细信息。

通过访问 [`github.com/pimoroni/pimoroni-pico`](https://github.com/pimoroni/pimoroni-pico) 并点击 *Code* 按钮，然后选择 *Download Zip* 来下载整个存储库。下载后，您可以解压缩文件并导航到文件夹以查看示例的代码。

我们将查看两个示例。第一个是一个简单的 WiFi 扫描器，它可以在区域内找到 WiFi 接入点。要使用此示例，请打开 Thonny 并导航到 `<download dir> pimoroni-pico/tree/main/micropython/examples/pico_wireless`，其中 `<download dir>` 指的是您在 PC 上下载和解压缩 GitHub 代码的位置。

接下来，连接您的 Pico 并将 `pphttp.py` 和 `scan_networks.py` 文件复制到您的 Pico 上。然后，您可以打开并运行 `scan_networks.py` 文件。您应该看到输出列出了您区域的 WiFi 接入点，如下所示。您应该在这个列表中看到您自己的 WiFi。如果没有，请尝试将 Pico 更靠近路由器。一旦找到您的 WiFi，您就可以尝试连接到它。

```
Found 5 network(s)...
0: FrogPond
1: DIRECT-FB-HP OfficeJet Pro 8730
2: Snapping1
3: Snapping2
4: ATT-WIFI-0123
```

一旦确定您的 Pico 可以找到无线网络，您可以通过运行 `rgb_http.py` 示例进一步测试它。此示例允许您使用浏览器控制 Pico 无线套件上的 RGB LED。它展示了您如何通过互联网控制硬件，这是物联网的重要组成部分！

要运行此示例，您需要将`pphttp.py`、`rgb_http.py`和`secrets.py`文件复制到您的Pico上。然后，您需要打开`secrets.py`文件并输入您的WiFi的SSID和密码。例如，如果您的SSID名称是`Snapper1`且密码是`secret_code`，请打开`secrets.py`文件并按如下所示编辑它。请确保在Pico上保存文件。

```
WIFI_SSID = "Snapper1"
WIFI_PASS = "secret_code"
```

保存文件后，您可以打开`rgb_http.py`文件并运行它。当代码开始时，您将看到Pico将连接到您的WiFi，然后打印出几条消息。我们必须找到的是显示Pico使用以托管HTTP服务器的IP地址的消息。这被称为“监听”，因为代码正在等待在该IP和端口上的连接。以下显示的是您应该看到的示例消息，其中突出显示了带有监听消息的IP和端口：

```
Connecting to Snapper1...
Connected!
Starting server...
Server listening on 192.168.1.20:80
```

一旦运行服务器，请使用输出中显示的IP地址和端口通过您的PC上的Web浏览器连接到它。使用前面的示例中的信息，您将在URL框中输入`http://192.168.1.20:80`。然后，您的浏览器将连接到Pico上的HTTP服务器并显示网页。

试试看。打开您的浏览器并指定控制台输出中显示的IP地址。图13-5显示了您应该在浏览器窗口中看到的内容。

![](img/514495_1_En_13_Fig5_HTML.jpg)

图13-5 RGB HTTP示例网站

如果您没有看到网页，请务必确保您的PC连接到与Pico相同的网络。这可能会发生在您有多个WiFi网络，或者您的PC通过有线连接到另一个网络上的网络设备。

现在，您可以使用下拉框更改每个红色、绿色和蓝色变量的值。您可以使用下拉框或输入每个变量的特定值。让我们尝试几个示例。只需在每个框中输入值，然后点击*Set LED*。例如，您可以尝试基本颜色，如红色（255,0,0）、绿色（0,255,0）和蓝色（0,0,255）。您应该看到Pico无线套件上的RGB LED会根据您输入的值改变。

回到Thonny控制台，您可以在每次连接到Pico并更改RGB LED的值时看到打印的诊断消息。请注意，我们看到有两个命令正在处理：用于从服务器检索数据的*GET*和用于向服务器发送数据的*PUT*。*GET*返回更改网页数据的结果，而*PUT*是RGB值发送到服务器的地方：

```
Client connected!
Serving GET on /...
Success! Sending 200 OK
Client connected!
Serving POST on /...
Set LED to 255 0 0
Success! Sending 200 OK
Client connected!
Serving POST on /...
Set LED to 255 255 0
Success! Sending 200 OK
Client connected!
Serving POST on /...
Set LED to 255 255 255
Success! Sending 200 OK
Client connected!
Serving POST on /...
Set LED to 0 0 0
Success! Sending 200 OK
```

一旦这工作正常，您就可以开始将网络添加到您的项目中了。让我们看看这本书中的一些项目，看看我们如何将它们变成简单的物联网项目。

## 物联网项目示例

让我们看看如何将我们学到的知识应用到两个示例项目中，以完成每个项目的物联网部分。我们将使用第7章中的行人横道示例和第8章中的土壤湿度监测项目。我们将为每个项目在Pico上创建一个基本的网络服务器。这将允许您从网络上的任何位置（或更远的地方）访问项目。

我们不会从头开始开发网络服务器代码，而是将模仿Pimoroni为Pico无线套件提供的代码。如果您尚未下载代码，请访问[`https://github.com/pimoroni/pimoroni-pico`](https://github.com/pimoroni/pimoroni-pico)并下载代码。下载完成后，我们将需要将示例代码文件从`<download dir> pimoroni-pico/tree/main/micropython/examples/pico_wireless`复制到您自己的项目文件夹中。

例如，您可以为接下来的两个项目创建`project7`和`project8`文件夹。然后，将示例源代码中的`secrets.py`文件复制到每个项目文件夹中，并修改它以适应您的WiFi。现在，您就可以开始着手以下示例了。

## 示例1：行人横道

在这个示例中，我们将使用第7章中的行人横道示例。回想一下，这个项目模拟了一个行人横道信号，行人按下按钮请求交通灯循环，以便他们过马路。这次，我们将使用网页来触发步行请求。是的，我们将看到如何通过网络远程控制硬件和我们的代码。让我们开始吧！

### 硬件设置

对于这个项目，您需要参考第7章，并使用面包板和之前一样使用LED和电阻来设置硬件。然而，这次我们将使用Pimoroni的Pico Omnibus主板。表13-1显示了项目的更新硬件清单。

表13-1 行人横道网络示例所需的组件

| 组件 | 数量 | 描述 | 成本 | 链接 |
| --- | --- | --- | --- | --- |
| 红色LED | 2 | 25个包装 | $4.00 | [`www.adafruit.com/product/299`](http://www.adafruit.com/product/299) |
| 单个 | $0.35 | [`www.sparkfun.com/products/9590`](http://www.sparkfun.com/products/9590) |
| 黄色LED | 1 | 25个包装 | $4.95 | [`www.adafruit.com/product/2700`](http://www.adafruit.com/product/2700) |
| 单个 | $0.35 | [`www.sparkfun.com/products/9594`](http://www.sparkfun.com/products/9594) |
| 绿色LED | 2 | 25个包装 | $4.00 | [`www.adafruit.com/product/298`](http://www.adafruit.com/product/298) |
| 单个 | $0.35 | [`www.sparkfun.com/products/9592`](http://www.sparkfun.com/products/9592) |
| 220或330欧姆电阻 | 5 | 多样化套件 | $7.95 | [`www.sparkfun.com/products/10969`](http://www.sparkfun.com/products/10969) |
| 25个包装 | $0.75 | [`www.adafruit.com/product/2780`](http://www.adafruit.com/product/2780) |
| Pico Omnibus | 1 | Pico主板 | $8.25 | [`https://shop.pimoroni.com/products/pico-omnibus`](https://shop.pimoroni.com/products/pico-omnibus) |
| Pico无线套件 | 1 | WiFi | $13.20 | [`https://shop.pimoroni.com/products/pico-wireless-pack`](https://shop.pimoroni.com/products/pico-wireless-pack) |
| 面包板 | 1 | 原型板，全尺寸 | $5.95 | [`www.sparkfun.com/products/12615`](http://www.sparkfun.com/products/12615) |
| $5.95 | [`www.adafruit.com/product/239`](http://www.adafruit.com/product/239) |
| 跳线 | 6 | M/F跳线，7"（30套） | $2.25 | [`https://www.sparkfun.com/products/11026`](https://www.sparkfun.com/products/11026) |

请注意，跳线需要是 M/F 类型，因为 Pico Omnibus 上的 GPIO 有雄性引脚。现在，将您的 Pico 插入 Pico Omnibus，并将 Pico 无线套件安装到板的右侧。我们将使用左侧的 GPIO 引脚头连接 LED。但是要小心，因为 GPIO 引脚头行是反向的，以便于添加设计用于安装在 Pico 底部的模块。因此，您必须仔细阅读 Pico Omnibus 上的标签，以确保您使用正确的引脚。

图 13-6 显示了安装了 Pico 无线套件的 Pico Omnibus。请注意，左侧（甲板 1）是您将连接 LED 跳线的位置。

![](img/514495_1_En_13_Fig6_HTML.jpg)

图 13-6

安装了 Pico 无线套件的 Pico Omnibus

还有一个其他的变化。Pico 无线套件使用了我们在第 7 章实现中的一些 GPIO 引脚。因此，我们必须使用不同的引脚。表 13-2 显示了我们将为 LED 使用的引脚。变化以粗体显示。

表 13-2

行人横道网络示例的连接

| 物理引脚 | GPIO 数/功能 | 连接 |
| --- | --- | --- |
| 3 | GND | 面包板地（底部） |
| **6** | **GP5** | **红色 LED（停止灯）的电阻** |
| **5** | **GP4** | **黄色 LED（停止灯）的电阻** |
| **4** | **GP3** | **绿色 LED（停止灯）的电阻** |
| **1** | **GP1** | **红色 LED（步行灯）的电阻** |
| **0** | **GP0** | **绿色 LED（步行灯）的电阻** |
| N/A | 面包板地 | 所有 LED 负极 |
| N/A | 电阻 | 所有 LED 正极 |

图 13-7 显示了如何将 Pico Omnibus 连接到面包板上的 LED 的布线图。

![](img/514495_1_En_13_Fig7_HTML.jpg)

图 13-7

停止灯模拟布线（网络版本）

一旦您布好了线，您就可以开始编写代码了。

### 编写代码

这个示例的代码将使用第 7 章项目中核心的代码，但我们将不使用`main()`函数。相反，我们将看到如何使用 Pimoroni 库创建一个简单的 HTTP 服务器（也称为监听器）。该代码将向客户端发送一个基于 HTML 的简短响应（一个简单的网页），其中包含一个包含单个按钮的表单，用于步行请求。监听器将在端口 80 上监听。

我们还将看到使用 Pico 上可用的线程库的高级技术。如您所见，这个库允许我们在 Pico 的第二个核心处理器上执行一个函数。这是同时进行两件事并获得更多处理能力的好方法。

HTML 服务器的概念非常简单。代码监听套接字端口上的连接，然后接收请求（在这种情况下，以 HTML `GET` 方法的形式），并发送 HTML 响应（网页）。如果按下按钮，将通过调用第 7 章项目中的`cycle_lights()`函数来启动步行循环。

如果您以前从未使用过 HTML 代码，请不要担心，示例代码将提供您所需的一切。您不需要为了本章学习 HTML，但如果您想扩展项目或在自己的项目中使用 HTML 服务器概念，基本知识将很有帮助。有关 HTML 的可靠信息来源可以在[`www.w3schools.com/html/`](http://www.w3schools.com/html/)找到。

由于这是全新的代码，我们将逐步讲解所有部分，以便您可以了解它是如何工作的，但我们将跳过控制 LED 的代码。如果您尚未完成该项目，请参考第 7 章。

我们将创建一个名为`pedestrian_crossing_web.py`的新文件。如果您想跟随操作，请现在在 Thonny 中打开一个新文件。

让我们从导入部分所需的代码开始。

#### 导入

在导入部分，我们需要几个库。我们需要 Pico 的标准库 `Pin`、`_thread`、`utime` 和 `sys` 库。Pimoroni 特定的库命名为`ppwhttp`。注意，我们将导入语句放在 `try…else` 块中，如果找不到库（将引发`ImportError`），则打印一条消息。这是检查库是否存在于 Pico 上的常见方法：

```python
# 导入库
from machine import Pin
import _thread
import utime
import sys
# 检查 Pimoroni http 类库。
try:
    import ppwhttp
except ImportError:
    raise RuntimeError("Cannot find ppwhttp. Have you copied ppwhttp.py to your Pico?")
```

让我们看看我们需要的全局变量。

#### 全局变量

我们需要定义要发送给客户端的网页和 LED 的变量。页面的 HTML 表示为一个字符串。如果 HTML 代码复杂或较长，最好将其存储在单独的文件中，但由于代码较短，我们将将其留在代码中。再次提醒，不要担心学习所有 HTML 代码的细节。正如你所见，它很容易理解，但标签（方括号中的那些）可能不熟悉：

```python
# 项目的 HTML 网页
MAIN_PAGE = """
<html>
<head><title>MicroPython</title></head>
<body>
<h1>行人横道模拟</h1>
<p>一个简单的项目，演示如何通过互联网控制硬件。</p>
<form action="/?WALK=PLEASE" method="GET">
<button type="submit">请求过马路</button>
</form>
</body>
</html>
"""
# 设置按钮和 LED
stoplight_red = Pin(5, Pin.OUT)
stoplight_yellow = Pin(4, Pin.OUT)
stoplight_green = Pin(3, Pin.OUT)
pedestrian_red = Pin(1, Pin.OUT)
pedestrian_green = Pin(0, Pin.OUT)
# 设置 LED 列表
stoplight = [stoplight_red, stoplight_yellow, stoplight_green]
pedestrian_signal = [pedestrian_red, pedestrian_green]
```

我们还需要创建一些函数来管理 HTML 服务器和控制 LED。

#### 需要的函数

我们将创建以下五个函数：

*   `cycle_lights()`: 来自第 7 章的相同函数。你可以从第 7 章的项目中复制它，无需更改。

*   `get_home()`: HTML 服务器的回调函数。当客户端连接到服务器时调用此函数。它只是返回网页。

*   `get_walk()`: HTML 服务器的回调函数。当客户端点击网页上的按钮时调用此函数。

*   `server_loop_forever()`: 一个特殊的函数，包含 HTML 服务器的主体循环。它用作线程模块的参数，使 HTML 服务器能够在 Pico 的另一个微控制器核心上运行。

*   `main()`: 当脚本加载和执行时将调用的主函数。

让我们看看这些函数的代码。

如前所述，`cycle_lights()`函数与第 7 章的项目中的函数没有变化，所以我们将跳过细节。

HTML 服务器用到的两个函数非常简单。以下显示了两个函数的代码：

```python
@ppwhttp.route("/", methods=["GET", "POST"])
def get_home(method, url, data=None):
    return MAIN_PAGE

@ppwhttp.route("/?WALK=PLEASE", methods=["GET"])
def get_walk(method, url, data=None):
    if method == "GET":
        cycle_lights()
    return MAIN_PAGE
```

这些函数如何工作的关键是每个函数之前的装饰器。注意`@ppwhttp.route()`装饰器。这个装饰器由`ppwhttp`库用于识别在客户端连接并发送`GET`或`POST`方法时用于“路由”控制的函数。装饰器的第一个参数定义了发送的 URL 的部分路径。这就是确定路由的方式。例如，如果客户端输入`http://192.168.1.20:80`，则调用`get_home()`函数。同样，如果客户端输入`http://192.168.1.20:80/?WALK=PLEASE`，则调用`get_walk()`函数。最后，注意在`get_walk()`函数内部，我们测试方法，如果它是`GET`操作，则调用`cycle_lights()`。这样就完成了简单的 HTML 网页服务器！

注意

URL 的端口号（`:80`）是可选的，因为 80 是 HTML 的默认端口号。

接下来是用于线程库的函数`server_loop_forever()`，如下所示。当从线程库调用此函数时（它只调用一次），它启动 HTML 服务器，然后进入一个循环，调用`ppwhttp`库的`handle_http_request()`函数：

```
def server_loop_forever():
    server_sock = ppwhttp.start_server()
    while True:
        ppwhttp.handle_http_request(server_sock)
        utime.sleep(0.01)
```

最后，我们有`main()`函数，这是所有东西汇集的地方。我们放置 LED 设置代码，调用`pwhttp`库的`start_wifi()`函数来连接到我们的 WiFi，然后调用线程库的`start_new_thread()`函数来启动一个新的线程。以下显示了`main()`函数：

```
def main():
    # 关闭 LED
    for led in stoplight:
        led.off()
    for led in pedestrian_signal:
        led.off()
    # 以绿灯和红灯开始
    stoplight[2].on()
    pedestrian_signal[0].on()
    ppwhttp.start_wifi()
    # 在另一个核心上处理服务器轮询循环！
    _thread.start_new_thread(server_loop_forever, ())
```

回想一下，我们将 WiFi 路由器的 SSID 和密码放在`secrets.py`文件中，该文件必须上传到 Pico。当调用`start_wifi()`函数时，`pwhttp`库将打开该文件并读取值。

使用正常机制调用`main()`函数，就像我们在之前的项目中在文件底部所做的那样。

这就是全部内容。列表 13-1 显示了此项目的完整代码，其中包含注释和为简洁起见删除的 LED 代码。

```
# 导入库
from machine import Pin
import _thread
import utime
import sys
# 检查 Pimoroni http 类库。
try:
    import project7.ppwhttp
except ImportError:
    raise RuntimeError("Cannot find ppwhttp. "
                       "Have you copied ppwhttp.py to your Pico?")
# 项目的 HTML 网页
MAIN_PAGE = """
<html>
<head>
    <title>开始 MicroPython</title>
</head>
<body>
    <h1>行人横道模拟</h1>
    <p>一个简单的项目，演示如何通过互联网控制硬件。</p>
    <form>
        <button type="submit" name="WALK" value="PLEASE">请求过马路</button>
    </form>
</body>
</html>
"""
# 设置按钮和 LED
stoplight_red = Pin(5, Pin.OUT)
stoplight_yellow = Pin(4, Pin.OUT)
stoplight_green = Pin(3, Pin.OUT)
pedestrian_red = Pin(1, Pin.OUT)
pedestrian_green = Pin(0, Pin.OUT)
# 设置 LED 列表
stoplight = [stoplight_red, stoplight_yellow, stoplight_green]
pedestrian_signal = [pedestrian_red, pedestrian_green]
def cycle_lights():
    print("START WALK")
    # ... (LED 循环代码)
    print("END WALK")
@ppwhttp.route("/", methods=["GET", "POST"])
def get_home(method, url, data=None):
    return MAIN_PAGE
@ppwhttp.route("/?WALK=PLEASE", methods=["GET"])
def get_walk(method, url, data=None):
    if method == "GET":
        cycle_lights()
    return MAIN_PAGE
def server_loop_forever():
    server_sock = ppwhttp.start_server()
    while True:
        ppwhttp.handle_http_request(server_sock)
        utime.sleep(0.01)
def main():
    # 关闭 LED
    for led in stoplight:
        led.off()
    for led in pedestrian_signal:
        led.off()
    # 以绿灯和红灯开始
    stoplight[2].on()
    pedestrian_signal[0].on()
    ppwhttp.start_wifi()
    # 在另一个核心上处理服务器轮询循环！
    _thread.start_new_thread(server_loop_forever, ())
if __name__ == '__main__':
    try:
        main()
    except (KeyboardInterrupt, SystemExit) as err:
        print("\nbye!\n")
        sys.exit(0)
```

列表 13-1：行人横道 Web 示例的完整代码

好的，现在我们准备好执行项目了。

### 执行

在执行项目之前，请确保将`pedestrian_crossing_web.py`文件上传到 Pico 板上板的根目录。您还需要在 Pico 上创建一个`project7`文件夹，并将 Pico 无线包库 (`ppwhttp.py`) 文件上传到该文件夹中。最后，您还需要上传 Pico 无线包库中的`secrets.py`文件，并将其修改为包含您的 WiFi SSID 和密码。将此文件上传到 Pico 板上板的根目录。

好的，现在我们已经设置了控制我们的 LED 的代码，并且我们已经有了一个简单的 HTML 服务器代码，用于监听 80 端口。我们现在需要的只是该板卡的 IP 地址，以便将我们的网页浏览器指向它。我们可以通过运行代码从调试语句中获取该 IP 地址。列表 13-2 显示了项目的初始运行。

```
正在连接到 Snapper1...
连接成功！
>开始服务器...
服务器正在监听 192.168.1.20:80
客户端已连接！
正在服务 GET 请求于 /...
成功！发送 200 OK
客户端已连接！
正在服务 GET 请求于 /?WALK=PLEASE...
开始步行
结束步行
成功！发送 200 OK
```

列表 13-2：运行行人横道网项目

注意，在这种情况下，IP 地址是`192.168.1.20`。我们只需要将此地址输入到我们的浏览器中，如图 13-8 所示。

![图 13-8：执行行人横道网项目](img/514495_1_En_13_Fig8_HTML.jpg)

输入 URL 后，您应该看到一个类似于图中所示的网页。如果您没有看到，请确保检查您的代码中的 HTML 是否与显示的完全一致；否则，页面可能无法正确显示。您还应该确保您的电脑连接的网络可以访问您的板卡连接的网络。如果您的家庭办公室设置像我一样，您可能可以使用几个 WiFi 网络。最好您的板卡和电脑在同一个网络（和子网）中。

**提示**

如果您的 Pico 在合理的时间内无法连接到您的 WiFi，您可能需要在 Thonny 中点击*停止*并重新运行项目以重置无线包。

一旦解决这个问题，请检查红灯（停止信号灯）的绿灯和红灯（行人横道）是否亮起。所有其他 LED 都处于关闭状态。如果您没有看到类似的情况，请返回并再次检查您的连接。

现在，点击按钮。记住，步行按钮会激活，您会看到灯光循环，但在步行周期完成之前，您无法做任何事情。这是因为我们在周期完成后才返回响应 HTML（请查看代码以确信）。

注意，在 Thonny 的输出窗口中，每次客户端连接时都会打印调试消息（代码接受连接和`GET`请求），以及关于它正在做什么的声明。您应该看到类似的内容。

现在，让我们看看第二个例子。

## 示例 2：土壤湿度监测器

在这个例子中，我们将使用第 8 章中的植物监测项目。该项目使用一个或多个土壤湿度传感器来读取一个或多个植物的相对湿度。虽然该项目的功能与我们第 8 章中看到的功能相同，但这个例子中的代码更复杂。

**注意**

本例旨在展示可能实现的内容，而不是一个完整的项目。有关如何改进代码的建议将在后面的章节中提出。

我们将使用更高级的 HTML 代码，但同样，我们不会解释所有细节。如果您想了解每个标签的用法，您可能需要查阅一个 WWW 资源或简单地 Google “HTML 标签”。

此外，虽然这个项目基于第 8 章中的项目，但我们将不使用 OLED 屏幕，因为我们将在文件中编写代码，并在客户端连接到 web 服务器时将其作为表格读取。正如您将看到的，将数据写入文件要容易得多，并且使用的代码更简单。

我们还将使用不同的实时时钟 (RTC) 模块。我们将使用 waveshare.com 的 Pico RTC，因为它有一组透传（也称为堆叠）引脚，这样您就可以将 Pico 放在上面，将 RTC 模块放在 Pico Omnibus 上，从而避免将其连接到 GPIO 引脚。图 13-9 显示了 Pico RTC DS3231 模块。有关此模块的更多详细信息，请参阅 [www.waveshare.com/wiki/Pico-RTC-DS3231](http://www.waveshare.com/wiki/Pico-RTC-DS3231)。

![](img/514495_1_En_13_Fig9_HTML.jpg)

图 13-9

Pico RTC DS3231（由 thepihut.com 提供）

让我们看看这个例子的硬件。

### 设置硬件

对于这个项目，你需要参考第 8 章，并使用面包板和土壤湿度模块来设置硬件，就像你之前做的那样。然而，这次我们将使用 Pimoroni 的 Pico Omnibus 主板和一张 micro-SD 卡来存储数据。表 13-3 显示了该项目更新的硬件清单。

表 13-3

植物监测示例所需的组件

| 组件 | 数量 | 描述 | 成本 | 链接 |
| --- | --- | --- | --- | --- |
| 土壤湿度 | 1+ | 传感器 | $6.95 | [www.sparkfun.com/products/13637](http://www.sparkfun.com/products/13637) |
| RTC 模块 | 1 | Pico RTC DS3231 | $14.88 | [`thepihut.com/products/precision-rtc-module-for-raspberry-pi-pico-ds3231`](https://thepihut.com/products/precision-rtc-module-for-raspberry-pi-pico-ds3231) |
| CR1220 硬币电池 | 1 | 电池 | $0.88 | [`thepihut.com/products/cr1220-12mm-diameter-3v-lithium-coin-cell-battery`](https://thepihut.com/products/cr1220-12mm-diameter-3v-lithium-coin-cell-battery) |
| Pico Omnibus | 1 | Pico 主板 | $8.25 | [`shop.pimoroni.com/products/pico-omnibus`](https://shop.pimoroni.com/products/pico-omnibus) |
| Pico 无线套装 | 1 | WiFi | $13.20 | [`shop.pimoroni.com/products/pico-wireless-pack`](https://shop.pimoroni.com/products/pico-wireless-pack) |
| 面包板 | 1 | 原型板，全尺寸 | $5.95 | [www.sparkfun.com/products/12615](http://www.sparkfun.com/products/12615) |
| $5.95 | [www.adafruit.com/product/239](http://www.adafruit.com/product/239) |
| 跳线 | 6 | F/F 跳线，6"（10 套） | $5.95 | [www.sparkfun.com/products/11710](http://www.sparkfun.com/products/11710) |
| Micro-SD 卡 | 1 | Micro-SD 卡（任何尺寸） | 不等 | 常见来源 |

注意：跳线需要是 F/F 类型，因为 Pico Omnibus 上的 GPIO 有雄性引脚，土壤湿度传感器也有雄性引脚。接下来，将你的 Pico 插入 Pico Omnibus，并将 Pico 无线套装插入到板的右侧，就像我们在上一个示例中所做的那样。

注意：

记住，Pico Omnibus 上的 GPIO 引脚是反转的。务必阅读主板上的标签，以确保选择了正确的引脚。

还有一个变化。RTC 模块使用了第 8 章实现中的一些 GPIO 引脚。因此，我们必须使用不同的引脚。表 13-4 显示了我们将为 LED 使用的引脚。变化以粗体显示。

表 13-4

植物监测 Web 示例的连接

| 物理引脚 | GPIO 数/功能 | 连接 |
| --- | --- | --- |
| 3 | GND | 传感器 1 的接地 |
| 8 | GND | 传感器 2 的接地 |
| **21** | **GP18** | **传感器 2 的电源** |
| **22** | **GP17** | **传感器 1 的电源** |
| 33 | GP27 | 传感器 1 的信号 |
| 34 | GP28 | 传感器 2 的信号 |

图 13-10 显示了 Pico Omnibus 到承载土壤湿度传感器的面包板的布线方向。

![](img/514495_1_En_13_Fig10_HTML.jpg)

图 13-10

植物监测布线（Web 版本）

一旦你完成了布线，你就可以开始编写代码了。

### 编写代码

这个示例的代码将使用第 8 章项目中的一些代码。我们将使用 `read_timer.py` 文件而不做任何修改。我们必须修改 `SoilMoisture` 类 (`soil_moisture.py`) 以使用文件而不是在内存中存储读取的值。最后，我们不需要显示库。

注意：

在本节中，我们将检查新代码和修改后的代码。其他使用的代码模块与第 8 章相同。有关这些模块的详细信息，请参阅第 8 章。

然而，我们还需要两个额外的库来完成这个项目。我们需要一个用于 SD 卡的库，另一个用于 RTC 模块。

再次强调，Pico Wireless Pack 上的 SD 卡支持被认为是实验性的，但基本的文件读写操作工作得很好。虽然 Pimoroni 目前没有提供 MicroPython 库，但我们可以从其他地方找到。最佳库可以在 [`forums.pimoroni.com/t/pico-wireless-how-to-access-sd-card/17751/3`](https://forums.pimoroni.com/t/pico-wireless-how-to-access-sd-card/17751/3) 找到。只需在 Thonny 中创建一个新文件，然后将网站上的代码复制到文件中，并将其命名为 `sdcard.py`。你将在稍后上传此文件到 Pico 的 `project8` 文件夹。

RTC 模块的库可以在供应商的网站上以 zip 文件的形式找到 ([`www.waveshare.com/w/upload/2/26/Pico-rtc-ds3231_code.zip`](http://www.waveshare.com/w/upload/2/26/Pico-rtc-ds3231_code.zip))。下载文件并解压，然后在 `python` 文件夹中找到名为 `ds3231.py` 的文件。你将在稍后上传此文件到 Pico 的 `project8` 文件夹。

然而，名为 `read_time()` 的库函数会打印一个表示时间的字符串。这对我们来说不起作用，因为我们需要以类似于第 8 章中的元组形式获取时间，或者，由于 `read_time()` 函数已经格式化了 datetime 以供打印，我们可以返回字符串。因此，你需要对这个类进行一些修改以用于本项目。

为此，首先将名为 `ds3231.py` 的文件复制到你的项目文件夹中，然后打开它并应用以下更改（显示了一个统一差异文件，其中标记为 `–` 的行被删除，标记为 `+` 的行被添加）:^(²⁸) 你将在稍后将其复制到 Pico 的 `project8` 文件夹：

```
diff.exe" -u  ..\..\raw\Pico-rtc-ds3231_code\Pico-rtc-ds3231_code\python\ds3231.py ds3231.py
--- ..\..\raw\Pico-rtc-ds3231_code\Pico-rtc-ds3231_code\python\ds3231.py        2021-12-18 17:51:19.863781600 -0500
+++ ds3231.py   2021-12-21 15:31:55.456127500 -0500
@@ -55,7 +55,7 @@
d = t[3]&0x07  #week
e = t[4]&0x3F  #day
f = t[5]&0x1F  #month
-        print("20%x/%02x/%02x %02x:%02x:%02x %s" %(t[6],t[5],t[4],t[2],t[1],t[0],self.w[t[3]-1]))
+        return "20%x/%02x/%02x %02x:%02x:%02x" %(t[6],t[5],t[4],t[2],t[1],t[0])
def set_alarm_time(self,alarm_time):
#    init the alarm pin
```

注意我们只更改了 `print()` 语句，使其返回没有星期几的字符串。

现在我们已经有了所需的库，并且修改了 RTC 库，让我们先看看主代码。

## 主代码

主代码与上一个项目的代码类似。然而，这次我们将使用文件来存储 HTML 代码（因为它不会改变）和用于用文件中的数据填充 HTML 表格的 HTML 格式字符串列表。

与上一个项目不同，HTML 代码不包括按钮，但我们可以手动在 URL 上格式化命令。我们可以使用这种技术来允许访问命令，而无需使用按钮或其他用户界面功能。这也有助于使这些命令更难使用，以防止过度使用。例如，我们可以提供一个清晰的日志命令。我们将使用类似 `http://192.168.42.140/CLEAR` 的 URL，它提交一个 `GET` 请求到 HTML 服务器。我们可以捕获该命令并在发出时清除日志。

以下部分解释了初始化代码和所需的函数。我们将在稍后的部分看到完整的代码。让我们从 HTML 代码开始。

### HTML 代码（文件）

我们将把所需的 HTML 代码存储在文件中以节省内存。回想一下，通过一次读取一行来回忆，我们不需要在我们的代码中使用字符串来占用空间。随着你的项目复杂性增加，这可能会成为一个问题。因此，这个项目演示了一种节省内存的方法。

这个项目的 HTML 代码创建了一个包含所有请求时文件中数据的简单表格的网页。为了简化，我们将使用三个文件。第一个文件（命名为 `part1.html`）将包含表格行之前的 HTML 代码，第二个文件（命名为 `plant_data.csv`），由 `SoilMoisture` 类填充，第三个（命名为 `part2.html`）将包含剩余的 HTML 代码。

第一个文件，`part1.html`，如列表 13-3 所示。此文件建立了表格 HTML 代码。它还建立了表格的特性，包括文本对齐、边框大小和填充 - 所有这些通过层叠样式 (`<style>` 标签) 实现。如果这看起来很奇怪或陌生，你可以通过谷歌搜索 W3C 标准来了解我们如何使用标签来控制网页的样式。

```
开始 MicroPython - 项目 8

table, th, td {
border: 1px solid black;
border-collapse: collapse;
}
th, td {
padding: 5px;
}
th {
text-align: left;
}

开始 MicroPython - 项目 8
一个简单的项目，演示如何通过互联网检索传感器数据。
植物监测数据

DatetimeSensor NumberRaw ValueMoistureLocation
列表 13-3
HTML 代码（part1.html）
```

注意 `meta` 标签。这是一个示例，说明我们如何添加 HTML 代码以自动定期刷新页面。在这种情况下，它将每 30 秒刷新一次。

注意表格代码。再次，如果这看起来很奇怪，请不要担心。它工作得很好，而且非常基础。熟悉 HTML 的人可能想要装饰和改进代码。最后一行建立了表格的标题。

第二个文件，`plant_data.csv`，包含数据。我们将使用一个常量来填充一个格式正确的 HTML 表格行。以下显示了文件中数据行的一个示例以及如何将该数据转换为 HTML。我们将在下一节中看到表格行的 HTML。

```
# 原始数据
2021-08-08 17:26:17,1,78,dry,Small fern on bottom shelf
# HTML 表格行
2021-08-08 17:26:17178drySmall fern on bottom shelf 
```

最后一个文件，`part2.html`，包含关闭标签，因此它不是很大。但由于我们是从文件中读取的，所以我们包括这个文件。以下显示了第二个文件中的代码：

那么，我们如何使用这些文件呢？当我们向客户端（网页）发送响应时，我们将一次读取第一个文件，然后一次读取数据文件，然后一次读取最后一个文件。我们将使用一个辅助函数在 `SoilMoisture` 类中读取数据文件。

### 导入

我们需要的主要代码的导入包括线程 (`_thread`)、操作系统 (`uos`)、时间 (`utime`)、系统 (`sys`)、RTC (`ds3231`)、读取计时器 (`read_timer`)、土壤湿度传感器 (`soil_moisture`)，最后是 Pimoroni 无线包库 (`pwhttp`)。完整的导入列表如列表 13-4 所示。如果你想跟上来，请打开一个新文件，并将其命名为 `main.py` 在 Thonny 中。

```
# 导入库
import _thread
import uos
import utime
import sys
from project8.ds3231 import ds3231               # RTC 库
from project8.read_timer import ReadEvent        # 读取事件计时器类
from project8.soil_moisture import SoilMoisture  # SoilMoisture 类
# 检查 Pimoroni http 类库是否存在。
try:
import project8.ppwhttp as ppwhttp
except ImportError:
raise RuntimeError("Cannot find ppwhttp. Have you copied ppwhttp.py to your Pico?")
列表 13-4
main.py 的导入
```

现在让我们看看常量。

### 常量

我们需要一个字符串，我们可以用它来创建表格的行，就像从文件中读取一样。以下显示了使用的字符串。注意我们使用替换语法，这样我们就可以使用 `format()` 函数来填写详细信息：

```
# 项目 HTML 网页
HTML_TABLE_ROW = "{0}{1}{2}{3}{4}"
```

回想一下，我们将使用特殊命令 `/CLEAR` 来清除日志，例如，`http://192.168.1.20/CLEAR`。一旦你输入该 URL，除非被重定向，否则网页浏览器将保持在该位置。为了强制浏览器返回主页，我们使用一个 meta 标签，稍后我们将用我们的 Web 服务器的 IP 地址填充它。以下显示了我们将使用的格式字符串：

```
HTML_REDIRECT = ''
```

现在让我们看看设置代码。

### 设置代码

与其他示例中看到的 `main.py` 代码不同，我们将保持这个简单，并将设置代码放在全局级别。我们需要打开 HTML 文件并将它们读入内存，设置 RTC 模块，并设置 `SoilMoisture` 类。列表 13-5 显示了设置代码。由于后者与第 8 章的项目类似，我们将跳过细节。有关如何格式化字典数据以指定土壤湿度传感器的详细信息，请参阅第 8 章。

```
# 设置代码
print("欢迎使用植物监控网络版！\n")
# 读取基本 HTML 页面
with open("/part1.html") as html_file:
    WEB_PART1 = "".join(html_file.readlines())
with open("/part2.html") as html_file:
    WEB_PART2 = "".join(html_file.readlines())
# RTC 设置
I2C_SDA = 20
I2C_SCL = 21
rtc = ds3231(0, I2C_SCL, I2C_SDA)
# 设置传感器类
sensor_list = [
    {
        'pin': 27,
        'power': 17,
        'location': 'Green ceramic pot on top shelf',
        'nick': 'Ivy',
    },
    {
        'pin': 28,
        'power': 18,
        'location': 'Fern on bottom shelf',
        'nick': 'Fern',
    }
]
# 从 SoilMoisture 类设置土壤湿度对象实例
plants = SoilMoisture(rtc, sensor_list)
```

列表 13-5 设置代码

接下来，我们需要为 Web 服务器操作提供三个辅助函数。

## 辅助函数

对于路由操作，我们将创建一个名为 `get_home()` 的函数来路由主页 `GET` 请求，该请求调用 `SoilMoisture` 类中的 `get_html_sensor_data()` 函数（在下一节中解释），另一个名为 `clear_log()` 的函数来路由 `/CLEAR`，该函数调用 `SoilMoisture` 类中的 `clear_log()` 函数。列表 13-6 显示了这些函数的代码。

```python
@ppwhttp.route("/", methods=["GET", "POST"])
def get_home(method, url, data=None):
    # 读取数据并返回网页。
    DATA_PART = ""
    try:
        DATA_PART = plants.get_html_sensor_data(HTML_TABLE_ROW)
    except Exception as err:
        print("Error reading data.", err)
    return "".join([WEB_PART1, DATA_PART, WEB_PART2])

@ppwhttp.route("/CLEAR", methods=["GET"])
def clear_log(method, url, data=None):
    if method == "GET":
        plants.clear_log()
    addr = ".".join(map(str, ppwhttp.get_ip_address()))
    redirect = HTML_REDIRECT.format("http://{0}:80".format(addr))
    return "".join([WEB_PART1, redirect, WEB_PART2])
```

列表 13-6 Web 服务器函数

我们还需要一个函数来从传感器读取值。为了使 Web 服务器对客户端请求做出响应，我们将使用一个线程来运行土壤湿度传感器读取。回想一下，土壤湿度传感器需要一段启动时间来读取数据。以下是我们将使用的辅助函数：

```python
def read_sensors(plants):
    print("Reading sensors...")
    plants.read_sensors()
    print("Sensor read complete. Sleeping.")
```

最后，我们将使用一个函数来编写代码的主要部分。

## 主要功能

当代码模块在启动时加载时，将调用 `main()` 函数。它负责在读取事件触发时启动 WiFi、Web 服务器以及读取传感器数据的循环。列表 13-7 显示了 `main()` 函数。由于大部分代码都很熟悉，我们将细节留作练习。

```python
def main():
    ppwhttp.start_wifi()
    server_sock = ppwhttp.start_server()
    utime.sleep(2)
    # 读取客户端请求的主循环
    data_read_event = ReadEvent()
    while True:
        ppwhttp.handle_http_request(server_sock)
        utime.sleep(0.01)
        # 检查是否是读取数据的时间
        if data_read_event.time_to_read():
            data_read_event.reset()
            # 在另一个核心上处理传感器读取循环！
            try:
                _thread.start_new_thread(read_sensors, [plants])
            except Exception as ex:
                print("ERROR: Cannot read sensors:", ex)
                sys.exit(1)
```

列表 13-7 主要功能

让我们看看完整的代码。

## 完整代码

现在我们已经看到了代码模块的所有部分，让我们看看完整的代码。列表 13-8 显示了主代码模块的完整代码，为了简洁，注释已被删除。我们再次可以将此文件保存为 `main.py`。

# 导入库
```python
import _thread
import uos
import utime
import sys
from project8.ds3231 import ds3231               # RTC 库
from project8.read_timer import ReadEvent        # 读取事件计时器类
from project8.soil_moisture import SoilMoisture  # SoilMoisture 类
# 检查 Pimoroni http 类库。
try:
    import project8.ppwhttp as ppwhttp
except ImportError:
    raise RuntimeError("Cannot find ppwhttp. Have you copied ppwhttp.py to your Pico?")
# 常量
# 项目的 HTML 网页
HTML_TABLE_ROW = "{0}{1}{2}{3}{4}"
HTML_REDIRECT = ''
# 全局变量
WEB_PART1 = ""
WEB_PART2 = ""
# 设置代码
print("欢迎使用植物监控器的 Web 版本！\n")
# 读取基本 HTML 页面
with open("/part1.html") as html_file:
    WEB_PART1 = "".join(html_file.readlines())
with open("/part2.html") as html_file:
    WEB_PART2 = "".join(html_file.readlines())
# RTC 设置
I2C_SDA = 20
I2C_SCL = 21
rtc = ds3231(0, I2C_SCL, I2C_SDA)
# 设置传感器类
sensor_list = [
    {
        'pin': 27,
        'power': 17,
        'location': 'Green ceramic pot on top shelf',
        'nick': 'Ivy',
    },
    {
        'pin': 28,
        'power': 18,
        'location': 'Fern on bottom shelf',
        'nick': 'Fern',
    }
]
# 从 SoilMoisture 类设置土壤湿度对象实例
plants = SoilMoisture(rtc, sensor_list)
@ppwhttp.route("/", methods=["GET", "POST"])
def get_home(method, url, data=None):
    # 读取数据并返回网页。
    DATA_PART = ""
    try:
        DATA_PART = plants.get_html_sensor_data(HTML_TABLE_ROW)
    except Exception as err:
        print("Error reading data.", err)
    return "".join([WEB_PART1, DATA_PART, WEB_PART2])
@ppwhttp.route("/CLEAR", methods=["GET"])
def clear_log(method, url, data=None):
    if method == "GET":
        plants.clear_log()
    addr = ".".join(map(str, ppwhttp.get_ip_address()))
    redirect = HTML_REDIRECT.format("http://{0}:80".format(addr))
    return "".join([WEB_PART1, redirect, WEB_PART2])
def read_sensors(plants):
    print("Reading sensors...")
    plants.read_sensors()
    print("Sensor read complete. Sleeping.")
def main():
    ppwhttp.start_wifi()
    server_sock = ppwhttp.start_server()
    utime.sleep(2)
    # 读取客户端请求的主循环
    data_read_event = ReadEvent()
    while True:
        ppwhttp.handle_http_request(server_sock)
        utime.sleep(0.01)
        # 检查是否是读取数据的时间
        if data_read_event.time_to_read():
            data_read_event.reset()
            # 在另一个核心上处理传感器读取循环！
            try:
                _thread.start_new_thread(read_sensors, [plants])
            except Exception as ex:
                print("ERROR: Cannot read sensors:", ex)
                sys.exit(1)
if __name__ == '__main__':
    try:
        main()
    except (KeyboardInterrupt, SystemExit) as err:
        print("\nbye!\n")
        sys.exit(0)
```

Listing 13-8 主代码模块

现在我们已经有了主代码模块，让我们看看土壤湿度类。

## 土壤湿度类

`SoilMoisture`类基于第 8 章中同名类，但有一些重大变化。最显著的是，存储数据的逗号分隔文件（`plant_data.csv`）现在保存在无线包上的 SD 卡上，这使得数据可以轻松移除以传输到您的 PC（您不需要 Pico 开机并连接到您的 PC）。此外，它不仅返回每个传感器的最后一个读取值，还返回文件中的所有行以及任何最近读取的值。这样，我们可以填充一个列表（表格）来显示用户读取的所有值。

然而，为了在多线程运行时可靠地执行，我们需要使用一个特殊的线程概念，称为锁，以保护代码中更改类变量的关键部分，确保一次只有一个线程可以更改值。我们将通过分析代码来了解这是如何工作的。

> **注意**
> 请务必参考第 8 章以获取有关校准传感器的提示。校准传感器的代码在第 8 章。

除了这些变化之外，类的功能保持不变，所以我们只看那些被删除或更改的功能。

简要地说，这个类将读取土壤湿度传感器并将数据记录在 CSV 文件中。该类设计为通过在实例化类时传递的字典列表读取任意数量的传感器。回想一下第 8 章，我们将使用一个新的字典列表，其中包含用于控制电源（打开或关闭）的`Pin`类实例化和用于读取数据的`ADC`类实例化。以下是如何在字典中定义两个传感器的示例。请参阅第 8 章以获取更多详细信息。

```python
sensor_list = [
    {
        'pin': 27,
        'power': 17,
        'location': 'Green ceramic pot on top shelf',
        'nick': 'Ivy',
    },
    {
        'pin': 28,
        'power': 18,
        'location': 'Fern on bottom shelf',
        'nick': 'Fern',
    }
]
```

### 公共函数

本章 8 的实现使用了三个公共方法来清除日志（`clear_log()`）、获取读取的最后值（`get_values()`）以及一个长时间运行的读取传感器的函数（`read_sensors()`）。`read_sensors()` 函数已被简化，变化易于观察。

我们还将使用相同的私有函数，除了 `_format_time()`，因为它不再需要，因为我们修改了 RTC 类的 `read_time()` 函数以返回格式化的时间字符串。

本项目使用的类版本包含所有这些函数以及之前提到的现有私有函数，但将 `get_values()` 函数重命名为 `get_html_sensor_data()` 以更准确地描述新行为。`get_html_sensor_data()` 接受一个格式字符串作为参数，并返回所有以格式字符串格式化的内存中的行。因此，当用户访问网络服务的首页（或根目录）并在 `main.py` 中调用 `get_home()` 函数时，将使用此函数。

这些函数的代码足够简单，大部分与第 8 章相同，但需要对 `get_html_sensor_data()` 函数进行一些解释。在此函数中，我们遍历文件中的行和最近读取的值，并使用格式字符串格式化行并返回它们。我们还看到如何解决自代码启动以来读取的值的缓存。注意，我们跟踪添加了多少值（行），当我们达到常量 `CACHE_LIMIT` 的限制时，我们将新行写入文件的末尾。这样，如果服务器停止，我们可以降低丢失所有内存中存储的数据的风险；相反，如果代码停止或崩溃，我们可能最多会丢失 `CACHE_LIMIT` 个值。列表 13-9 显示了该函数的代码。花点时间阅读它，以确保您理解它是如何工作的。我们将在下一节讨论锁。

```
def get_html_sensor_data(self, HTML_FORMAT_STR):
    html_sensor_data = ""
    self.rw_lock.acquire()
    print("Read lock acquired.")
    for row in self.cached_values:
        cols = row.strip("\n").split(",") # split row by commas
        html = HTML_FORMAT_STR.format(cols[0], cols[1], cols[2],
                                       cols[3], cols[4])
        html_sensor_data += html
        # If there is too much data in the cache, write it to disk.
        if self.values_read >= CACHE_LIMIT:
            start_index = len(self.cached_values) - self.values_read
            self.values_read = 0
            print("Writing cache to disk...", end="")
            try:
                log_file = open(LOG_FILE, 'a')
                for index in range(start_index, len(self.cached_values)):
                    row = self.cached_values[index]
                    log_file.write("{0}\n".format(row))
                log_file.close()
            except Exception as ex:
                print("ERROR: Cannot write cache to disk.", ex)
            print("done.")
    try:
        self.rw_lock.release()
        print("Read lock released.")
    except Exception as ex:
        print("ERROR: Cannot release read lock.", ex)
    return html_sensor_data
```

Listing 13-9 `get_html_sensor_data()` Function

注意锁的使用。在我们看到类的完整代码之前，让我们谈谈这一点。

### 使用锁

由于我们正在处理两个线程，主执行线程和当读取定时器触发时定期从传感器读取数据的线程，我们有可能两个线程同时访问相同的变量。更具体地说，`self.cached_values` 变量由 `get_html_sensor_data()` 函数读取，并在 `read_sensors()` 函数中写入。如果它们同时访问，我们可能会遇到几个潜在的严重错误，或者代码可能会失败，或者不会。这是完全不可预测的。幸运的是，有一个机制我们可以使用来“锁定”代码的部分，以确保一次只有一个线程可以访问临界区（受保护的内存或变量）。

线程类提供了一个我们可以用来管理读写操作的锁。要创建锁，我们在构造函数中放置以下内容：

```python
# 读写锁
self.rw_lock = _thread.allocate_lock()
```

对于访问临界区域的每个代码段，我们首先尝试使用 `self.rw_lock.acquire()` 获取锁，默认情况下会等待直到锁可用。如果不可用，它将无限期地等待。使用 `self.rw_lock.release()` 函数解锁锁。以下说明了如何使用锁来确保一次只有一个线程读取或写入 `self.cached_values` 和 `self.values_read` 变量：

```python
self.rw_lock.acquire()
print("Write lock acquired.")
self.cached_values.append(value_read)
self.values_read += 1
self.rw_lock.release()
```

我们还添加了锁到 `clear_log()` 函数，以确保在清除日志时不会读取或写入数据。有关更多详细信息，请参阅完整代码。

> **注意**
> MicroPython 的线程库是从 Python 基础版本简化而来的。因此，它可能不如 Python 基础版本健壮，并且在某些条件下（如高竞争）可能会失败。在 MicroPython 中故意设计可重入代码时，请小心行事。

### 使用 SD 卡

还有一个重要的更改需要讨论。回想一下，我们正在使用无线包上的 SD 卡读取器。回想一下，我们将使用我们之前下载的 `sdcard.py` 库。这需要一个 `SPI` 实例才能工作。以下说明了我们如何设置 `SPI` 接口和挂载驱动器。我们将此代码放置在构造函数中：

```python
# 通过 SPI 设置 SD 卡
sck_pin = Pin(18, Pin.OUT)
mosi_pin = Pin(19, Pin.OUT)
miso_pin = Pin(16, Pin.OUT)
sd_pin = Pin(22)
sd_spi = SPI(0, sck=sck_pin, mosi=mosi_pin, miso=miso_pin)
sd = SDCard(sd_spi, sd_pin)
# 挂载 SD 卡
uos.mount(sd, "/sd")
```

现在，让我们看看类的完整代码。

### 完整代码

我们将代码模块命名为 `soil_moisture.py` 并将其放置在我们的 Pico 的 `project8` 文件夹（或类似）中。列表 13-10 显示了 `SoilMoisture` 类的完整代码。花点时间阅读代码，看看它是如何工作的。注意定义湿土和干土测量阈值的常量。回想一下，我们通过在第 8 章中实验阈值示例代码来获得这些阈值。

# 导入库
```python
from machine import ADC, Pin, SPI
import _thread
import uos
from utime import sleep
from project8.sdcard import SDCard
```

# 常量
```python
LOG_FILE = "/sd/plant_data.csv"
```

# 传感器阈值
```python
LOWER_THRESHOLD = 500
UPPER_THRESHOLD = 2500
UPDATE_FREQ = 120   # 秒
```

# 在写入磁盘之前存储在内存中的最大行数
```python
CACHE_LIMIT = 2
```

# `SoilMoisture` 类
```python
class SoilMoisture:
    def __init__(self, rtc, sensor_list):
        # 读写锁
        self.rw_lock = _thread.allocate_lock()
        # 通过 SPI 设置 SD 卡
        sck_pin = Pin(18, Pin.OUT)
        mosi_pin = Pin(19, Pin.OUT)
        miso_pin = Pin(16, Pin.OUT)
        sd_pin = Pin(22)
        sd_spi = SPI(0, sck=sck_pin, mosi=mosi_pin, miso=miso_pin)
        sd = SDCard(sd_spi, sd_pin)
        # 挂载 SD 卡
        uos.mount(sd, "/sd")
        # 如果 LOG_FILE 不存在，则创建它
        try:
            uos.stat(LOG_FILE)
        except OSError:
            print("创建日志文件。\n")
            log_file = open(LOG_FILE, "w")
            log_file.close()
        # 将数据加载到内存
        self.cached_values = []
        log_file = open(LOG_FILE, "r")
        print("从磁盘读取数据...", end="")
        for row in log_file:
            self.cached_values.append(row)
        log_file.close()
        self.values_read = 0
        print("完成。")
        self.rtc = rtc
        # 遍历指定的传感器，并为每个传感器设置一个新的字典
        # 包括定义的电源和 ADC 引脚。
        self.sensors = []
        sensor_num = 1
        for sensor in sensor_list:
            # 为每个土壤湿度传感器设置字典
            soil_moisture = {
                'sensor': ADC(Pin(sensor['pin'])),
                'power': Pin(sensor['power'], Pin.OUT),
                'location': sensor['location'],
                'sensor_num': sensor_num
            }
            sensor_num += 1
            self.sensors.append(soil_moisture)

    def clear_log(self):
        print("清除日志文件")
        log_file = open(LOG_FILE, 'w')
        log_file.close()
        # 锁定 self.cached_values 变量
        self.rw_lock.acquire()
        print("获取（清除）写锁。")
        self.cached_values = []
        self.values_read = 0
        try:
            self.rw_lock.release()
            print("释放（清除）写锁。")
        except Exception as ex:
            print("错误：无法释放写（清除）锁。", ex)

    def get_html_sensor_data(self, HTML_FORMAT_STR):
        html_sensor_data = ""
        self.rw_lock.acquire()
        print("获取读锁。")
        for row in self.cached_values:
            cols = row.strip("\n").split(",") # 按逗号分割行
            html = HTML_FORMAT_STR.format(cols[0], cols[1], cols[2],
                                         cols[3], cols[4])
            html_sensor_data += html
            # 如果缓存中有太多数据，则将其写入磁盘。
            if self.values_read >= CACHE_LIMIT:
                start_index = len(self.cached_values) - self.values_read
                self.values_read = 0
                print("将缓存写入磁盘...", end="")
                try:
                    log_file = open(LOG_FILE, 'a')
                    for index in range(start_index, len(self.cached_values)):
                        row = self.cached_values[index]
                        log_file.write("{0}\n".format(row))
                    log_file.close()
                except Exception as ex:
                    print("错误：无法将缓存写入磁盘。", ex)
                print("完成。")
                try:
                    self.rw_lock.release()
                    print("释放读锁。")
                except Exception as ex:
                    print("错误：无法释放读锁。", ex)
        return html_sensor_data

    def _get_value(self, adc, power):
        total = 0
        # 打开电源
        power.high()
        for i in range (0,10):
            # 等待传感器打开并稳定
            sleep(1)
            # 读取值
            value = adc.read_u16()
            total += value
        # 关闭传感器
        power.low()
        return int(total/10)

    def read_sensors(self):
        for sensor in self.sensors:
            # 从传感器读取数据并转换值
            value = self._get_value(sensor['sensor'], sensor['power'])
            print("读取传感器 {0} - 值：{1}"
                  "".format(sensor['sensor_num'], value))
            value_read = ("{0},{1},{2},{3},{4}"
                          "".format(self.rtc.read_time(),
                                    sensor['sensor_num'],
                                    value, self._convert_value(value),
                                    sensor['location']))
            self.rw_lock.acquire()
            print("获取写锁。")
            self.cached_values.append(value_read)
            self.values_read += 1
            try:
                self.rw_lock.release()
                print("释放写锁。")
            except Exception as ex:
                print("错误：无法释放写锁。", ex)

    def _convert_value(self, value):
        # 如果值小于下限阈值，土壤干燥；如果大于上限阈值，则土壤湿润；否则一切正常。
        if (value < LOWER_THRESHOLD):
            return "dry"
        elif (value > UPPER_THRESHOLD):
            return "wet"
        return "ok"
```

OK，现在我们可以运行代码了。

### 执行

在执行项目之前，请确保将`main.py`和`secrets.py`文件上传到 Pico 板上的根目录。请记住修改`secrets.py`文件以包含您的 WiFi SSID 和密码。您还需要在 Pico 上创建一个`project8`文件夹，并将 Pico 无线包库（`ppwhttp.py`）、修改后的 RTC 库（`ds3231.py`）、土壤湿度类（`soil_moisture.py`）、SD 卡库（`sdcard.py`）和读取计时器类（`read_timer.py`）文件上传到该文件夹。最后，您还需要将 Pico 无线包库中的`secrets.py`文件上传到 Pico 板上的根目录。

**注意**

在给 Pico 供电之前，您应该在植物土壤中插入土壤湿度传感器。

OK，现在我们已经设置了代码来读取一个或多个植物的土壤湿度，并且我们还有代码来设置一个简单的 HTML 服务器，监听端口 80。我们现在需要的只是该板的 IP 地址，以便将我们的网页浏览器指向它。我们可以通过运行代码从调试语句中获取该 IP 地址。列表 13-11 显示了项目的示例运行。

```
欢迎使用植物监控网络版！
从磁盘读取数据...完成。
连接到 Snapper2...
启动服务器...
服务器正在监听 192.168.1.20:80
读取传感器...
读取传感器 1 - 值：606
获取写锁。
释放写锁。
客户端连接！
正在服务 GET 请求于/...
获取读锁。
释放读锁。
成功！发送 200 OK
读取传感器 2 - 值：499
获取写锁。
释放写锁。
传感器读取完成。休眠。
客户端连接！
正在服务 GET 请求于/...
获取读锁。
释放读锁。
成功！发送 200 OK
客户端连接！
正在服务 GET 请求于/...
获取读锁。
释放读锁。
成功！发送 200 OK
客户端连接！
正在服务 GET 请求于/...
获取读锁。
释放读锁。
成功！发送 200 OK
客户端连接！
正在服务 GET 请求于/...
获取读锁。
释放读锁。
成功！发送 200 OK
客户端连接！
正在服务 GET 请求于/...
获取读锁。
释放读锁。
成功！发送 200 OK
列表 13-11
运行植物监控网络项目
```

注意，在这种情况下，IP 地址是`192.168.1.20`。我们只需要将此 IP 地址放入我们的浏览器中，如图 13-11 所示。

![](img/514495_1_En_13_Fig11_HTML.jpg)

图 13-11

执行植物监控网络项目

一旦输入 URL，您应该看到一个类似于图中所示的网页。如果您看不到，请确保检查代码中的 HTML 是否与显示的完全一致；否则，页面可能无法正确显示。

**提示**

如果您的 Pico 在合理时间内无法连接到 WiFi，您可能需要在 Thonny 中点击`停止`并重新运行项目以重置无线包。

如果一切正常，您可以在浏览器中点击`刷新`来读取从文件中读取的所有值，包括缓存中的值。或者，您可以等待 meta 标签刷新触发，这将自动刷新页面。很酷！

### 提高代码质量

以下示例足以展示如何创建一个小的网络服务器来展示从传感器收集的数据。因此，它不打算长时间运行，因为数据存储在内存中是为了使检索更快。需要额外的工作来使其成为一个更长时间运行的项目。以下是一些改进代码的建议，以使其成为一个更健壮、更长时间运行的项目。前两个是改进当前设计（在网页中展示历史数据）的方法，最后一个是一个替代方案，只显示每个传感器的最后读取值：

*   将代码修改为始终从 SD 卡（`plant_data.csv`文件）读取数据，而不是从内存中读取。提示：您将需要使用读写锁来保护在从传感器读取新值时写入文件。

*   使代码在启动时读取 SD 卡上的所有行，但将所有新读取的值存储在内存中，仅在读取 20 个或更多值后将其写入 SD 卡上的文件。

*   将代码修改为仅显示传感器的最新值，将所有旧值写入 SD 卡上的文件。这是考虑使代码成为长期项目最容易且最健壮的选项。

一旦这两个示例都运行正常，恭喜你。你刚刚创建了自己的第一个完整的物联网项目。这有多酷？

## 摘要

当你将典型的电子产品项目（如气象站、电子游戏、智能家居等）连接到互联网时，你已提高了该小项目的功能。

我们通过将两个示例项目连接到互联网看到了两个简单的例子。每个都使用了一个简单的网络服务器，使我们能够控制硬件并从传感器获取信息。这种技术可以帮助你将互联网功能添加到本书中的更多项目中。你只受限于你的想象力！

在本章中，我们学习了更多关于云系统以及它们如何在物联网项目中使用。现在你已经看到开始是多么容易，以及你的项目中需要多少代码，你可以开始修改自己的项目。但我们只是触及了表面。还有更多的事情可以用另一个简单、免费的云解决方案来完成。

在下一章中，我们将通过查看最受欢迎的免费选项之一来扩展我们对物联网云系统的探索：MathWorks 提供的流行的、易于使用的基于云的物联网数据托管服务——ThingSpeak。你将学习如何使用之前的项目示例将数据发送到云中，并使用漂亮的、易于使用的图形显示它。

脚注 1 2 3 4

# 14. 使用 ThingSpeak

现在我们已经建立了良好的基础经验，包括如何编写代码来使用传感器、响应输入（例如，按钮）以及如何创建简单的网络服务器解决方案，是时候将我们的物联网技能提升到新的水平了。

到目前为止，我们还没有讨论如何使用项目生成数据，除了将数据保存在 Pico 上的文件或 Pimoroni 无线套件上的 SD 卡中。由于这些选项的大小有限，你将遇到需要解决的问题，例如你想要存储多少数据以及存储多长时间。

虽然这些问题可以解决，但更大的问题是你会如何使用这些数据？你想要查看数据随时间的变化情况，一个传感器的数据与另一个传感器的数据相比如何，一个值变化的频率如何，或者更基本的统计数据，如最小值、最大值和平均值？所有这些都需要 Pico 无法提供的处理能力。

此外，你可能还想看到数据以一个或多个图表的形式展示，你可以用这些图表进行图像表示。最好的方法是利用物联网云服务。你不仅可以轻松存储数据，还可以对数据进行分析，并以几种图形之一的形式展示。

实际上，你可以使用 MathWorks 提供的流行、易于使用的基于云的物联网数据托管服务——ThingSpeak（[`www.thingspeak.com`](http://www.thingspeak.com)）将数据存储在云中。我们将看到如何将本书中的几个示例项目连接到 ThingSpeak，以了解我们如何获得更多关于数据的见解。

但是，首先，让我们简要介绍一下 ThingSpeak 以及如何在项目中开始使用它。

## 入门

ThingSpeak 为非商业项目提供免费账户，这些项目每年生成的消息（或数据元素）少于 300 万条，或每天约 8200 条。免费账户也限于四个通道（一个通道相当于一个项目，可以保存多达八个数据项）。如果您需要存储或处理比这更多的数据，您可以通过购买四个类别中的一个商业许可证来解决这个问题，每个类别都有特定的产品、功能和限制：标准、学术、学生和家庭。请参阅[`https://thingspeak.com/prices`](https://thingspeak.com/prices)，并点击每个许可证选项，了解更多关于功能和定价的信息。

ThingSpeak 通过接收包含您想要保存或绘制的数据的设备消息来工作。有可用的库，您可以使用某些平台或编程语言，如 Python 或 Arduino 平台。

但是，您也可以使用机器到机器（M2M）连接协议（称为 MQTT^(²⁹))或表示状态传输（REST^(³⁰)) API，该 API 设计为请求-响应模型，通过 HTTP 进行通信，将数据发送到或从 ThingSpeak 读取数据。是的，您甚至可以从其他设备读取数据。

提示

请参阅[`www.mathworks.com/help/thingspeak/channels-and-charts-api.html`](http://www.mathworks.com/help/thingspeak/channels-and-charts-api.html)，了解更多关于 ThingSpeak MQTT 和 REST API 的详细信息。

当您想要从/向 ThingSpeak 通道读取或写入时，您可以选择发布 MQTT 消息，通过 HTTP 发送请求到 REST API，或使用为平台特定的库封装这些机制的库之一。一个通道可以最多有八个数据字段，表示为字符串或数值数据。您还可以使用几个复杂的过程处理数值数据，如求和、平均、四舍五入等。

我们不会深入探讨这些协议的细节；相反，我们将通过快速入门指南来了解如何使用 ThingSpeak。MathWorks 提供了一套完整的教程、文档和示例。因此，如果您需要更多关于 ThingSpeak 如何工作的信息，请查看在[`www.mathworks.com/help/thingspeak/`](http://www.mathworks.com/help/thingspeak/)的文档。

我们需要做的第一件事是创建一个账户。

### 在 ThingSpeak 中创建账户

要使用 ThingSpeak，您必须首先注册一个账户。幸运的是，他们提供了免费账户的选项。实际上，您一开始就有一个免费账户，并且可以在以后添加（购买）许可证。要创建一个免费账户，请访问[`https://thingspeak.com/`](https://thingspeak.com/)，点击 *免费开始*，然后点击 *创建一个！*，如图 14-1 所示。

![](img/514495_1_En_14_Fig1_HTML.jpg)

图 14-1

创建新的 ThingSpeak/MathLabs 账户

在下一页，输入您的电子邮件地址、位置（一般地理位置）以及姓名和姓氏，然后点击 *继续*。您可能需要将电子邮件地址设置为您的 MathWorks 账户。为此，勾选 *使用此电子邮件作为我的 MathWorks 账户* 复选框，然后点击 *继续*。您将收到一封验证电子邮件。打开它并按照说明验证您的电子邮件，通过选择密码并勾选接受 *在线服务协议* 复选框来完成您的免费账户。您可能需要完成一份简短的问卷调查。确保在继续之前登录。

接下来，让我们创建我们的第一个通道。

### 创建通道

一旦您登录到 ThingSpeak，您就可以创建一个通道来存储您的数据。回想一下，每个通道最多可以包含八个数据项（字段）。从您的登录主页，点击 *新建通道*，如图 14-2 所示。

![](img/514495_1_En_14_Fig2_HTML.jpg)

图 14-2

在 ThingSpeak 中创建通道

您将看到一个非常长的表单，其中包含许多您可以填写的字段。图 14-3 展示了表单的一个示例。

![](img/514495_1_En_14_Fig3_HTML.png)

图 14-3

新建通道表单

至少，您只需要命名通道，输入描述（不是强制性的，但建议这样做），然后选择（勾选）一个或多个字段，并分别为它们命名。

那么，所有这些通道设置都是什么意思呢？以下简要概述了每个设置。随着您使用 ThingSpeak，您可能希望开始使用一些这些字段：

*   *完成百分比*：基于通道中名称、描述、位置、URL、视频和标签的完成情况计算的字段。

*   *通道名称*：通道的唯一名称。

*   *描述*：通道的描述。

*   *字段#*：勾选每个框以启用字段。

*   *元数据*：以 JSON、XML 或 CSV 格式为通道提供附加数据。

*   *标签*：用于搜索的关键词逗号分隔列表。

*   *链接到外部网站*：如果您有一个关于您项目的网站，您可以在此处提供 URL 以在通道上发布。

*   *显示通道位置*：勾选此框以包含以下字段：
    *   *纬度*：项目或数据来源的传感器（s）的纬度。

    *   *经度*：项目或数据来源的传感器（s）的经度。

    *   *海拔*：用于受海拔影响的项目的高度（以米为单位）。

*   *视频 URL*：如果您有一个与您的项目相关的视频，您可以在此处提供 URL 以在通道上发布。

*   *链接到 GitHub*：如果您的项目托管在 GitHub 上，您可以在通道上提供 URL 以发布。

哇，免费的东西真多！正如您将看到的，这不仅仅是一个简单的玩具或严重受限的产品。您可以使用这些设置完成很多事情。注意，有地方可以放置视频、网站和 GitHub 的链接。这是因为通道可以是私有的（只有我们的登录或 API 密钥可以访问，我们将在后面看到）或公共的。将通道设置为公共允许您与任何人共享数据，因此这些 URL 字段可能有助于记录您的项目。酷。

现在，让我们创建一个练习通道，我们将在下一节中使用它来查看如何将数据（有时称为上传）写入 ThingSpeak。请在新建通道表单的字段上使用以下参数：

*   *名称*：`practice_channel`

*   *描述*：从 Pico 测试 ThingSpeak 连接

*   *字段 1*：`RandInt`

输入所示值，然后点击 *保存通道* 以完成此过程。现在我们准备好测试写入一些数据了。

## 如何将 ThingSpeak 添加到您的项目中

一旦您创建了通道，就是写入一些数据的时候了。对于大多数项目，您将需要两件信息，通道的 API 密钥以及对于某些库，通道编号（通道页面上显示的整数值）。许多平台都有可用的库，在某些平台上，可能有几种方法（库或技术）可以写入 ThingSpeak 通道。

您可以通过点击 *API 密钥* 选项卡在通道页面上找到 API 密钥。当您创建一个新通道时，您将有一个写入和一个读取 API 密钥。如果您需要，您可以添加更多密钥，以便您可以每个设备、位置、客户等使用一个密钥。图 14-4 显示了之前创建的通道的 API 密钥选项卡。

![](img/514495_1_En_14_Fig4_HTML.jpg)

注意我屏蔽了密钥。如果您将通道设置为公共，不要与您不希望允许写入通道的人共享写入密钥。您可以通过点击 *生成新的写入 API 密钥* 或 *添加新的读取 API 密钥* 按钮 创建新密钥。您可以通过点击 *删除 API 密钥* 按钮删除读取密钥。

我们使用密钥在我们的代码中允许设备连接到通道并写入数据。因此，我们通常将此字符串从通道页面复制并粘贴到我们的代码中作为字符串。回想一下，我们可能使用封装 HTTP 或 MQTT 机制的库，或者，在 Raspberry Pi Pico 的情况下，我们将使用 Pimoroni Pico Wireless Pack 库和 HTTP 协议。

现在您已经了解了在 ThingSpeak 中创建通道的基本知识，让我们更详细地看看如何在 Pico 中实现它。

### 使用 Pico 与 ThingSpeak 一起使用

此项目是一个非常简单的示例，用于学习如何连接和将数据写入 ThingSpeak 通道。对于数据，我们将生成一个随机整数并将其发送到通道。虽然这不一定会有任何有意义的结果，但我们保持简单，以便我们可以看到与 ThingSpeak 交互的机制。

我们将使用的硬件是我们的 Pico Omnibus 主板和第 13 章中的无线包。有关如何设置这些组件以用于此示例的信息，请参阅第 13 章的项目。

#### 配置 Raspberry Pi Pico

要将数据写入 ThingSpeak 通道，我们需要确保我们已上传 Pimoroni Pico Wireless Pack 库 (`ppwhttp.py`)。就是这样！现在，让我们编写代码。正如您将看到的，它使用 `ppwhttp.py` 模块中的一个函数将数据上传到 ThingSpeak。

#### 编写代码

虽然 Raspberry Pi Pico 没有现成的库，但我们可以编写一个并用于后续示例。我们将创建的类模块命名为`thingspeak.py`，其中将包含一个名为`ThingSpeak`的类。对于公共方法，我们只需要一个构造函数和一个用于将数据（上传）写入 ThingSpeak 的函数。我们将使用三个私有方法来处理连接、断开连接和解析响应操作。为了使它对网络问题更加容错，我们还将在上传过程中构建一个重试循环。虽然我们将看到这些函数的完整代码，但我们只会讨论每个函数的要点，将代码细节的解释作为练习。

注意

如果您想从 ThingSpeak 读取数据，可以向此类添加该函数，扩展其在其他项目中的应用。

让我们从导入和常量开始。为了将数据发送到服务器，我们必须使用在名为`picowireless`的类中定义的一些底层方法（由`ppwhttp`使用）。我们还需要 JSON 和 time 库。我们使用 JSON 库将 Python 字典转换为 JSON 字符串。它非常容易使用，只需一行代码。以下是如何将 Python 字典转换为 JSON 字符串以用于上传数据的示例：

```

```markdown
param_str = json.dumps(param_dict)

我们将使用几个常量，其中大多数用于通过 HTTP 与 ThingSpeak 通信，包括主机名、端口、模式和延迟值。我们还将形成一个作为常量的头包，我们将在运行时完成其值（因此，它是一个格式字符串）。最后，我们还将设置一个用于尝试连接和发送数据的重试次数的常量。这是必要的，因为通过 HTTP 进行通信可能会由于多种原因失败（主要是由于数据包无法保证被投递）。

列表 14-1 显示了`ThingSpeak`类的导入和常量部分。
```