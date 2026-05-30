# 10. 构建你的网络：Arduino 无线聚合器 + 无线传感器节点 + Raspberry Pi 服务器

在本书中，尤其是第 8 章和第 9 章学到的信息的基础上，现在是时候将所有这些信息整合起来，并使用 MySQL 数据库服务器构建你的第一个传感器网络。

在本章中，你将所有组件组合在一起，构建了一个工作传感器网络，该网络以你的 Raspberry Pi MySQL 服务器作为数据存储库，一个数据聚合节点（你将看到 Arduino 和 Raspberry Pi 的示例），以及通过 XBee 模块连接的多个传感器节点。这些是你在前面的章节中构建的构建块，现在将它们组合起来，以展示你如何构建低成本传感器网络。

## 数据聚合节点

回想一下，数据聚合器是一种特殊的节点，用于接收来自多个来源（传感器）的信息并存储结果。源数据可以来自节点本身的多个传感器，但更常见的是，数据聚合节点从未直接连接到聚合节点的多个传感器节点接收信息（它们通过 XBee 模块连接）。

这些传感器通常由其他节点托管并放置在其他位置，数据聚合节点通过有线或无线连接连接到传感器节点。例如，你可能在某个位置有一个低功耗 Arduino 托管的传感器，在另一个位置有一个 Raspberry Pi 托管的另一个传感器，两者都通过 XBee 模块连接到你的数据聚合节点。除了所选网络介质的限制外，你可以有数十个节点将传感器数据发送到数据聚合节点。

数据聚合节点的使用有几个优点。如果你使用 ZigBee 等无线技术以及 XBee 模块，数据聚合节点可以通过将数据聚合节点放置在传感器附近来扩展网络的范围。然后，数据聚合节点可以通过更可靠的中介将数据传输到另一个节点，例如数据库服务器。

例如，你可能想在有电源和以太网连接的附属建筑中放置一个数据聚合节点，以收集位于其他建筑中的远程传感器节点的数据。一个需要考虑的情况是监控一个或多个房间或外部存储建筑中的温度。这些建筑可能有或可能没有电源，但很可能没有为以太网布线。因此，数据聚合节点可以放置在最近的具有电源和以太网端口的建筑中。

注意：在这种情况下，我指的是仍然在无线传输介质（如 XBee）范围内的传感器节点最近的点。

数据聚合节点还可以允许你将处理一组传感器的逻辑移动到更强大的节点。例如，如果你使用需要代码来处理值的传感器（例如 TMP36），你可以使用数据聚合节点接收这些传感器的原始数据，存储它，并在稍后计算值。这不仅确保你只在单个位置有代码，而且还允许你使用更简单的（更不强大的）主机进行远程传感器。也就是说，你可以为传感器使用更便宜或更旧的 Arduino 板，并为数据聚合节点使用更强大的 Arduino。这还有一个额外的优点，即如果远程传感器被破坏，更换成本不高。

回想一下，你必须决定你想要存储你的传感器数据的位置。数据聚合节点可以存储数据在可移动媒体或板载存储设备（本地存储）上，或者可以将数据传输到另一个节点进行存储（远程存储）。选择使用哪种方式通常取决于数据将如何被消费或查看。

例如，如果你只想存储从传感器读取的最后一个值，你可能需要考虑某种形式的可视显示或远程访问机制。在这种情况下，使用仅存储最新值的本地存储可能更经济高效且更简单。

另一方面，如果你需要记录随时间变化的数据值以供以后处理，你应该考虑在另一个节点上存储数据，以便可以访问数据而不会影响传感器网络。也就是说，你可以在更健壮的系统（例如个人计算机、服务器或基于云的服务）上存储数据，并进一步降低聚合节点失败时丢失数据的风险。

以下几节将探讨基于前面章节中示例的每种形式的数据聚合器的示例。我保持这些部分简短，以提供参考框架并帮助你为本章后面讨论的项目建立知识。

### 本地存储数据聚合器

本地存储数据聚合器是一种节点，用于从一个或多个传感器或传感器节点接收传感器数据，并将数据存储在节点内置或连接到节点的设备上。回想一下，对于基于 Arduino 的节点，这通常是 EEPROM（内存）或通过 Arduino 以太网盾或另一个 SD 卡盾的 SD 驱动器。回想一下，对于 Raspberry Pi，这可能是 SD 引导驱动器、USB 驱动器或通过通用输入/输出（GPIO）引脚连接的 EEPROM。

本地存储的性质是限制您可以使用本地存储数据聚合节点做什么的一个因素。也就是说，如果您想在以后处理数据，您会选择一种允许您检索数据并将其移动到另一台计算机的介质。如第 7 章所述，由于 EEPROM 的易变性和连接到个人计算机的困难，EEPROM 不太可能成为选择。这留下了 SD 卡或可移动驱动器作为唯一合理的替代品。但是，如果传感器数据主要用于显示数据，您可以使用 EEPROM 存储最新的值或用于显示的短值列表。

这并不意味着本地存储数据聚合器是一个无用的概念。让我们考虑这样一个案例，您想监控几个附属建筑中的温度。您不是使用数据进行分析，而只是想在方便的时候（或需要的时候）能够读取这些值。

一个可能的解决方案是为本地存储数据聚合节点设计一个可视化显示。例如，您可以使用 LCD 来显示传感器数据。当然，这意味着数据聚合节点必须位于您可以轻松到达的位置。

但是，让我们考虑这样一个案例，您的数据聚合节点也位于远程位置。也许它也在另一个附属建筑中，但您大部分时间都在另一个地方。在这种情况下，远程访问解决方案将是最好的。

幸运的是，您可以通过非常少的努力提供这样的机制。考虑 Arduino 的以太网库。有一些示例草图显示了如何在 Arduino 上托管轻量级 Web 服务器。对于您只想从远程位置访问传感器数据以进行查看的情况，Web 服务器是完美的解决方案。您将浏览器指向您的数据聚合节点，并查看数据。

这种数据聚合节点的设计需要将最新值本地存储，例如，在内存或 EEPROM 中，并在客户端连接时显示数据。这对于本地存储数据聚合节点是一个简单而优雅的解决方案。以下项目展示了这些技术。

### 项目：具有本地存储的数据聚合节点

如果您没有构建先前项目中的组件或遇到一个或多个组件无法正常工作的问题，您可能需要回到那些章节并重新审视它们。我讨论了每个所需组件，但不会像前几章那样详细。如果您发现您需要某些组件的复习，请参阅那些引用的章节。

有了这些，现在是时候构建您的第一个带有本地存储数据聚合节点的传感器网络了。聪明的读者会意识到您已经在前几章中构建了所有传感器组件的示例。新的只是本地存储的选择和数据显示机制。

在本项目中，您将构建一个可以通过以太网访问的数据聚合节点，并支持轻量级 Web 服务器，以显示从几个传感器中读取的最新值。传感器节点通过 XBee 模块与数据聚合节点联网。除了 Web 服务器部分和选择使用板载 EEPROM 存储数据之外，数据聚合节点的代码与您在先前项目中使用的代码类似。

#### 硬件

本项目的硬件包括几个基于 XBee 的温度传感器节点，它们与一个基于 Arduino 的节点通信，该节点将是您的数据聚合节点。我在第 2 章和第 4 章中讨论了 XBee 模块，在第 4 章中讨论了 XBee 温度传感器节点。

##### 数据聚合节点

由于您想使用 Web 服务器，数据聚合节点需要 Arduino 以太网盾以及 XBee 盾（或等效产品）。如果您使用这两个盾与 Arduino 一起使用，您可能需要使用堆叠式引脚套件（[`www.sparkfun.com/products/11417`](http://www.sparkfun.com/products/11417)）来确保以太网盾不会阻止 XBee 盾的引脚正确安装。

图 10-1 显示了我在我的项目中使用的一种数据聚合节点形式。Arduino 盾安装在 Arduino 板上，并使用引脚来提高连接的高度，以便可以安全地安装 XBee 盾。尽管这使板堆变得相当高，但它仍然是一种紧凑的形式。

![../images/313992_2_En_10_Chapter/313992_2_En_10_Fig1_HTML.jpg](img/313992_2_En_10_Fig1_HTML.jpg)

图 10-1：基于 Arduino 的数据聚合节点

如果您使用具有片上天线或另一种不突出于 XBee 模块顶部的天线的 XBee 模块，您可能能够首先将 XBee 盾放置在 Arduino 上，然后将以太网盾放置在顶部。在这种情况下，您不需要额外的提升器。

堆叠式引脚套件是一个方便的附件，因为它允许您提高盾的高度，以便您可以访问或在某些情况下查看 Arduino 板上的组件（如 LED 和某些盾上常见的各种按钮或开关）。您可以在 SparkFun、Adafruit 以及大多数销售 Arduino 板和盾的供应商处找到堆叠式引脚套件。

您还需要一种方法来为您的数据聚合节点供电。如果您计划将项目作为实验执行，并通过 USB 电缆将节点连接到笔记本电脑，那么您就没事了，不需要更多东西。但是，如果您计划部署节点，您需要通过典型的墙壁电源适配器为 Arduino 供电。9V 电源应该足够，或者您可以使用通过柱状连接器连接的 9V 电池。图 10-2 显示了 SparkFun 的墙壁电源适配器。图 10-3 显示了 SparkFun 的 9V 电池适配器。

![../images/313992_2_En_10_Chapter/313992_2_En_10_Fig3_HTML.jpg](img/313992_2_En_10_Fig3_HTML.jpg)

图 10-3

9V 电池适配器（由 SparkFun 提供）

务必使用配置有*协调器 API*固件的 XBee 模块来配置数据聚合节点。请参阅第 2 章和第 4 章以获取有关如何配置您的 XBee 模块的详细信息。

### 传感器节点

回顾第 4 章的内容，XBee 传感器节点的硬件包括一个面包板、一些跳线、面包板电源、电源（一个典型的 5-9V 墙上适配器即可），一个 TMP36 温度传感器和一个 0.10uF 电容。您还需要一个带有雄性接头的 XBee 分线板（面包板间距为 0.1"），例如 Adafruit 或 SparkFun 提供的。温度传感器节点的电源可以通过 9V 电池或，如果电源可用，9V 墙上适配器电源。

为了方便，我在图 10-4 中重复了第 4 章中的接线图。您至少需要构建两个这样的温度传感器节点，但三个将是一个更好的测试项目。

![../images/313992_2_En_10_Chapter/313992_2_En_10_Fig4_HTML.jpg](img/313992_2_En_10_Fig4_HTML.jpg)

图 10-4

连接 TMP 传感器节点

注意

可能可以使用更低电压的电源。有关更多信息，请咨询您的面包板电源文档。

务必为每个传感器节点使用配置了 *END DEVICE* 或 *ROUTER API* 固件的 XBee 模块。请参阅第 2 章和第 4 章中有关如何配置您的 XBee 模块的详细信息。每个传感器节点的设置在表 10-1 中重复。

表 10-1

XBee 传感器节点选项和值

| 代码 | 设置名称 | 描述 | 值 |
| --- | --- | --- | --- |
| D3 | AD3/DIO3 | 触发模拟或数字数据记录 | 2—ADC |
| ID | PAN ID | 网络的 ID | 8088 |
| IR | I/O 采样率 | 发送数据等待的时间 | 3A98—15,000ms |
| NI | 节点标识符 | 节点的名称 | TMP36_* |
| V+ | 供电电压阈值 | 供电电压 | FFFF (始终发送) |

注意

您应该为每个 XBee 分配一个唯一的节点 ID，例如 `TMP36_1`、`TMP36_2`、`TMP36_3` 等。这将在本章后面的 Raspberry Pi 示例中变得至关重要。

回想一下，连接到 Arduino 的 XBee 模块使用以下设置作为 *COORDINATOR* 角色，如表 10-2 所示。

表 10-2

XBee 协调器选项和值

| 代码 | 设置名称 | 描述 | 值 |
| --- | --- | --- | --- |
| ID | PAN ID | 网络的 ID | 8088 |
| NI | 节点标识符 | 节点的名称 | Coordinator |

继续构建您的温度传感器节点。将它们连接起来，并检查面包板电源的电源设置。确保它设置为 3.3V。一旦您将所有温度传感器节点连接好，不要打开电源。您需要在将草图写入并上传到数据聚合节点之前等待，然后再打开传感器节点。我将在下一节讨论草图。

提示

当您正在处理此项目时——实际上，在您第一次启动网络的前几次——您应该在相同的位置测试一切。例如，将传感器节点和数据聚合节点设置在同一个桌子上或工作台上，并调试网络，直到一切正常工作。只有在这种情况下，您才能安全地将传感器节点部署到远程位置。⁸⁴

### 软件

此项目的软件不需要任何额外的特殊库或类似下载，您在之前的章节中已经加载了这些库。我首先概述草图，然后更详细地讨论新部分。为了简洁起见，我省略了一些之前项目中使用的代码。请参阅列表 10-4 中的完整代码，并确保您理解代码的工作原理。

#### 概述

您使用的草图是 Arduino IDE 中的网络服务器示例以及之前项目中代码的组合。您稍微调整了一下，因为写入串行监视器中的数据需求较少。事实上，您根本不需要写入任何内容到串行监视器。但您确实留下了一些语句用于调试目的。

如果您还没有在 Arduino IDE 中的网络服务器示例（见 *文件* ➤ *示例* ➤ *以太网* 或 *文件* ➤ *示例* ➤ *WiFi*）进行实验，如果您发现此草图的代码具有挑战性（或者如果您只是想用您的 Arduino 和其以太网或 WiFi 盾牌玩得开心），您可能想这样做。

提示

如果草图没有按预期工作，请考虑添加额外的打印语句以将调试信息打印到串行监视器。这是编写和调试大型或复杂草图时的非常常见做法。

此草图的网络服务器部分并不复杂，也不难理解。基本上，您使用 `EthernetServer` 库来监听连接；一旦建立连接，您就通过 `EthernetClient` 实例将 HTML 代码写回客户端。

或者，如果您决定使用 WiFi 盾牌，您使用 `WiFiServer` 库来监听连接；一旦建立连接，您就通过 `WiFiClient` 实例将 HTML 代码写回客户端。我们将在本节中探索草图的 WiFi 版本。

如前所述，您正在存储每个传感器节点的最后值以在 Web 服务器中显示。使用 Arduino 存储这些值时存在问题，如第 7 章所述。您的选择有限，只能使用 Arduino 网络盾牌上的 SD 驱动器或板载 EEPROM。

尽管您在第 7 章中实验了外部 EEPROM，但为了简单起见，您使用板载 EEPROM。板载 EEPROM 在不同 Arduino 板的选择中大小不同，但在大多数情况下，它足以存储每个传感器节点十几个字节。

要使用板载 EEPROM，只需在您的草图中将 `EEPROM.h` 文件包含在内。从板载 EEPROM 读取和写入非常简单，并且一次读取一个字节。您调用 `EEPROM.read()`，传递您要读取的字节的地址。写入 EEPROM 与此类似。您调用 `EEPROM.write()`，传递您要存储字节的地址和您要存储的数据（字节）的值。您可以在 Arduino IDE 中找到使用此库的示例。

现在让我们进入代码！以下各节介绍了草图的主体组件——Web 服务器、本地存储和从传感器节点读取数据。我省略了操作传感器数据的代码，因为这直接复制了第 4 章中的代码，并且为了简洁起见，我省略了一些日常操作。在 Arduino IDE 中打开一个新的草图，并将其命名为 `Arduino_Web_Aggregate.ino`。

#### 轻量级 Web 服务器

轻量级 Web 服务器的代码是从 Arduino IDE 中的一个示例中获取的。您通过将发送数据到客户端的代码移动到单独的函数中来修改示例。

要构建一个 Web 服务器，您首先必须包含正确的库并声明几个变量。以下摘录显示了所需的代码（为了清晰起见，省略了其他组件的代码）：

```
#include 
...
byte mac[] = {0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED};
IPAddress ip(10, 0, 1, 111);
// 使用端口 80（HTTP 的默认端口）启动 Ethernet Server 类
WiFiServer server(80);
...
```

请注意，您包含了 WiFi（或 Ethernet）和 SPI 头文件。您还声明了两个变量：一个 MAC 地址和一个 IP 地址。在以前的项目中，您允许 Ethernet 库使用 DHCP 来分配 IP 地址；但在这个情况下，您需要知道 IP 地址，因此您必须使用静态 IP 地址。请确保选择一个适用于您的数据聚合节点将连接的网络段的有效 IP 地址。

最后，您初始化了一个 `WiFiServer` 类的实例，将其端口传递为 80（这是 HTTP 服务的默认端口）。您可以选择另一个端口号，但可能需要将其添加到您的 URL 中才能访问 Web 服务器。例如，如果您选择 `3303`，则使用 `http://10.0.1.111:3303`。

现在，真正有趣的部分来了。您构建的 Web 服务器是一个简化的服务，它只向客户端返回少量 HTTP 代码。除了包含文件和变量之外，您还需要在 `setup()` 方法中初始化 Ethernet 类。以下代码显示了所需的操作。基本上，您初始化了串行库，然后是 WiFi 库（为了简洁起见省略），最后是服务器实例。请参阅第 6、7 和 9 章中的 WiFi 示例，以获取有关设置 WiFi 部分的更多详细信息。

```
void setup() {
Serial.begin(115200);
while (!Serial); // 等待串行端口连接
// WiFi 部分
...
server.begin();
...
}
```

为了使 Web 服务器在客户端连接时做出响应，您需要在草图中添加一个名为 `listener()` 的新方法。以下代码显示了此方法在 `loop()` 方法中的调用位置。在这种情况下，您首先检查传感器的响应；如果没有传感器数据可用，您将检查是否有客户端连接并响应调用：

```
void loop() {
if [...]
} else {
// 监听客户端并响应。
listener();
}
}
```

至于监听部分，您需要检查客户端是否通过`server.available()`方法连接。此方法的返回值是`EthernetClient`类的一个实例。如果变量不为 NULL（客户端已连接），然后您将检查客户端是否通过`client.available()`方法可用。如果是这样，您将发送每个请求的响应数据，直到检测到换行符。

您首先通过`client.print()`和`client.println()`方法发送 HTTP 头。您还发送一个欢迎用户的横幅。如果传感器数据存储在本地，您将通过循环发送每个传感器节点存储的数据；否则，您将发送一个状态横幅，表明没有数据。

传感器数据的发送是通过一个名为`send_sensor_data()`的新方法来完成的。此方法使用客户端实例的`client.print()`和`client.println()`方法将数据以文本形式写入，并为每个数据块发送结束的 HTTP 标签。在这种情况下，您发送传感器节点的地址、摄氏温度、再次以华氏温度表示的温度以及传感器节点的参考电压。

列表 10-1 显示了监听客户端并发送响应所需的代码。为了简洁起见，我显示了发送数据的客户端代码的摘录：`setup()`和`loop()`代码。请参阅列表 10-4 以获取所需的完整代码。

```
...
void send_sensor_data(EthernetClient *client, int num_sample) {
unsigned int address;
float temp_c;
float temp_f;
float volts;
// 从内存中读取传感器数据并显示。
read_sample(num_sample, &address, &temp_c, &temp_f, &volts);
client->println("");
client->print("节点地址: ");
client->print(address, HEX);
client->print(".");
...
}
void listener() {
// 监听传入的客户端
EthernetClient client = server.available();
if (client) {
Serial.println("建立连接！");
// http 请求以空白行结束
boolean currentLineIsBlank = true;
while (client.connected()) {
if (client.available()) {
char c = client.read();
// 如果收到换行符并且行是空的，http 请求已结束，因此可以发送回复
if (c == '\n' && currentLineIsBlank) {
// 发送标准的 http 响应头
client.println("HTTP/1.1 200 OK");
client.println("Content-Type: text/html");
client.println();
// 打印头
client.println("欢迎使用 Arduino 数据聚合节点！");
client.println("");
// 读取传感器数据
byte num_samples = EEPROM.read(0);
for (int i = 0; i < num_samples; i++) {
send_sensor_data(&client, i);
}
// 结束 HTML
client.println("");
break;
}
if (c == '\n') {
currentLineIsBlank = true;
}
else if (c != '\r') {
currentLineIsBlank = false;
}
}
}
// 给浏览器时间接收数据
delay(1);
// 关闭连接：
client.stop();
}
}
...
```

列表 10-1
Web 服务器代码

现在，您已经了解了 Web 服务器组件的工作原理，让我们来检查本地存储组件。

### 使用板载 EEPROM 进行本地存储

本地存储组件使用板载 EEPROM 来存储和检索传感器数据。在概述部分，我讨论了如何轻松使用库。在本节中，我将讨论如何具体存储和检索传感器数据。

由于您只存储每个传感器节点最后的价值（样本）并且您可能有多个传感器节点进行通信，您需要一个简单的机制来保持数据组织。您使用类似于第 7 章外部 EEPROM 项目的机制。

您使用 EEPROM 内存的第一个字节（地址 0）来存储样本数量，并为每个样本分配一个 10 字节的块。您不存储每个传感器节点的整个 64 位地址（XBee 64 位网络地址），而是存储最后两个字节，这些字节在转换为十六进制并以文本形式显示时将显示四个十六进制数字。⁸⁶您还只存储原始传感器数据，这是一个浮点数（4 字节），以及参考电压，这也是一个浮点数（4 字节）。因此，您需要 10 字节来存储一个样本。

由于您只存储传感器的原始数据，您必须在稍后像第 4 章中那样执行温度计算。我将此留给你在列表 10-4 中探索。

您还向`setup()`方法添加代码以在初始启动时初始化 EEPROM。在这种情况下，将 0 写入地址 0 表示没有存储样本。这确保您可以通过简单地重置（或关闭电源然后重新打开）数据聚合节点从头开始。如果您发现需要使值持久化，请在至少执行一次后从`setup()`方法中取出以下代码：

```
void setup() {
...
// 初始化 EEPROM
EEPROM.write(0, 0);
}
```

为了使事情变得更容易，您创建了四个新方法来从 EEPROM 读取和写入。列表 10-2 显示了完整的方法。请注意，您有两种方法集，一种用于整数（2 字节），另一种用于浮点变量（4 字节）。

```
...
// 从 EEPROM 读取整数
int read_int(byte position) {
int value = 0;
byte* p = (byte*)(void*)&value;
for (int i = 0; i < sizeof(value); i++)
*p++ = EEPROM.read(position++);
return value;
}
// 从 EEPROM 读取浮点数
float read_float(byte position) {
float value = 0;
byte* p = (byte*)(void*)&value;
for (int i = 0; i < sizeof(value); i++)
*p++ = EEPROM.read(position++);
return value;
}
// 将整数写入 EEPROM
void write_int(byte position, int value) {
const byte *p = (const byte *)(const void *)&value;
for (int i = 0; i < sizeof(value); i++)
EEPROM.write(position++, *p++);
}
// 将浮点数写入 EEPROM
void write_float(byte position, float value) {
const byte *p = (const byte *)(const void *)&value;
for (int i = 0; i < sizeof(value); i++)
EEPROM.write(position++, *p++);
}
...
```

列表 10-2
EEPROM 辅助方法

请注意，在代码中您使用一些指针技巧将整数和浮点数转换为字节数组。这对于由高级 C 和 C++程序员编写的代码来说并不罕见。尽管可以使用其他方法（如移位字节）将值分解为字节，但我希望包括这项高级技术，让您思考指针的工作方式。您可能会在更复杂的草图中发现许多涉及以类似方式操作指针的内容。

**提示**

对于那些无法放手的人（你知道你是谁），无疑你可以在这里看到一些优化的空间。请注意，方法非常相似。唯一真正改变的是类型。那么您如何进一步优化此代码？提示：考虑模板⁸⁷ ([`http://playground.arduino.cc/Code/EEPROMWriteAnything`](http://playground.arduino.cc/Code/EEPROMWriteAnything))。

现在您已经了解了如何将样本存储到 EEPROM 中并从中检索，让我们来看看这是如何与从传感器节点读取数据的代码结合在一起的。

### 通过 XBee 从传感器节点读取数据

从多个 XBee 模块读取数据的代码与第 4 章中的项目相同。确实，您为该草图编写的代码可以支持连接到多个传感器节点。回想一下，这是可能的，因为您的数据聚合节点使用配置为协调器的 XBee 模块，而您的传感器节点使用配置为路由器的 XBee 模块。

由于初始化代码与第 4 章中的项目相同，我在这里省略了这些细节。但存储传感器数据的代码不同。在这种情况下，您需要在内存（EEPROM）中存储样本。由于您只想存储最新的值，您必须首先通过地址在内存中查找样本。如果您找到匹配项，您将在同一位置保存数据。如果没有在存储的样本中找到匹配项，您将其添加到末尾并增加存储的样本数量。您将此方法命名为之前相同——`record_sample()`。

但是，您并不止于此。您还需要读取和写入样本数据的方法。您将这些方法分解为单独的方法，以便您可以使`record_sample()`方法更小、更易于阅读。因此，您创建了`read_sample()`和`write_sample()`方法，这些方法使用之前描述的 EEPROM 辅助方法来存储和检索样本。

列表 10-3 显示了存储传感器数据的新代码的主要部分以及`loop()`方法的完整代码。请注意，它排除了`listener()`调用。

```
// 从 EEPROM 读取样本
void read_sample(byte index, unsigned int *address, float *temp_f,
float *temp_c, float *volts) {
float temp;
byte position =  (index * bytes_per_sample) + 1;
*address = read_int(position);
temp = read_float(position + 2);
*temp_c = ((temp * 1200.0 / 1024.0) - 500.0) / 10.0;
*temp_f = ((*temp_c * 9.0)/5.0) + 32.0;
*volts = read_float(position + 6);
}
// 将样本写入 EEPROM
void write_sample(byte index) {
byte position =  (index * bytes_per_sample) + 1;
write_int(position, address);
write_float(position + 2, temperature);
write_float(position + 6, voltage);
}
void record_sample(ZBRxIoSampleResponse *ioSample) {
int saved_addr;
// 从 XBee 获取样本数据
get_sample_data(ioSample);
// 检查是否已在内存中。如果没有，则添加它。
byte num_samples = EEPROM.read(0);
boolean found = false;
for (byte i = 0; i < num_samples; i++) {
byte position = (i * bytes_per_sample) + 1;
// 获取地址
saved_addr = read_int(position);
if (saved_addr == address) {
write_sample(i);
found = true;
}
}
if (!found) {
// 保存样本
write_sample(num_samples);
// 更新传感器数量
num_samples++;
EEPROM.write(0, num_samples);
}
}
...
void loop() {
// 尝试读取数据包
xbee.readPacket();
if (xbee.getResponse().isAvailable()) {
// 获取数据
if (xbee.getResponse().getApiId() == ZB_IO_SAMPLE_RESPONSE) {
// 获取数据包
xbee.getResponse().getZBRxIoSampleResponse(ioSample);
// 获取并存储本地数据（内存中）
record_sample(&ioSample);
}
else {
Serial.print("Expected I/O Sample, but got ");
Serial.print(xbee.getResponse().getApiId(), HEX);
}
} else if (xbee.getResponse().isError()) {
Serial.print("Error reading packet.  Error code: ");
Serial.println(xbee.getResponse().getErrorCode());
} else {
// 监听客户端并响应。
listener();
}
}
```

列表 10-3
从 XBee 传感器节点读取数据

这完成了对本次草图新组件的讨论。下一节包括包含所有这些组件的完整草图。请确保您有足够的时间阅读代码。这是您在本书中处理的最大草图（代码）。

### 将所有内容整合在一起

现在你已经了解了草图的主要组件的工作原理，让我们更详细地检查完成的草图。列表 10-4 显示了草图完成的代码。回想一下，我们给文件命名为`Arduino_Web_Aggregate.ino`。

提示

如果你使用的是 Leonardo，请检查软件串行页面上的注释（[`www.arduino.cc/en/Reference/SoftwareSerial`](http://www.arduino.cc/en/Reference/SoftwareSerial)）代码关于 XBee 适配器的引脚。根据你与 Leonardo 一起使用的适配器，你可能需要更改这些。

```
/**
《传感器网络第二版》
示例 Arduino 数据聚合节点
此项目演示了如何从多个 XBee 传感器节点接收传感器数据，将样本存储在板载 EEPROM 中，并以网页的形式展示。它使用了一个带有 XBee 适配器和已安装的 XBee 协调器的 Arduino。
注意：此草图是从 Andrew Rapp 创建的 XBee 库中的示例改编而来。
*/
#include <XBee.h>
#include <SoftwareSerial.h>
#include <WiFi.h>
#include <EEPROM.h>

byte bytes_per_sample = 10; // 地址（2），温度（4），电压（4）

// 设置 XBee 适配器的引脚定义
uint8_t recv = 8;
uint8_t trans = 9;
SoftwareSerial soft_serial(recv, trans);

// 分配一个 MAC 地址和 IP 地址给 Arduino
byte mac_addr[] = { 0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED };
IPAddress server_addr(192,168,42,8);  // MySQL 服务器的 IP 地址
char user[] = "arduino_user";            // MySQL 用户登录用户名
char password[] = "secret";              // MySQL 用户登录密码
char ssid[] = "SSID";
char pass[] = "PASSWORD";

// 使用端口 80 启动 WiFi 服务器类
WiFiServer server(80);

// 创建 XBee 库的实例
XBee xbee = XBee();

// 创建 IO 样本类的实例
ZBRxIoSampleResponse ioSample = ZBRxIoSampleResponse();

// 样本数据值
unsigned int address;   // XBee 地址的最后 4 位
float temperature;      // 原始温度值
float voltage;          // 参考电压

// 获取样本数据
void get_sample_data(ZBRxIoSampleResponse *ioSample) {
  Serial.print("从地址接收数据：");
  address = (ioSample->getRemoteAddress64().getMsb() << 16) | ioSample->getRemoteAddress64().getLsb();
  Serial.print(ioSample->getRemoteAddress64().getMsb(), HEX);
  Serial.println(ioSample->getRemoteAddress64().getLsb(), HEX);
  temperature = ioSample->getAnalog(3);
  int ref = xbee.getResponse().getFrameData()[17];
  voltage = (ref / 255.0) * 3.3;
  temperature = (temperature / 1023.0) * voltage;
  temperature = (temperature - 0.5) * 100;
}

// 记录样本数据
void record_sample(ZBRxIoSampleResponse *ioSample) {
  get_sample_data(ioSample);
  byte num_samples = EEPROM.read(0);
  int sample_addr = (num_samples * bytes_per_sample) + 1;
  EEPROM.write(sample_addr, address >> 8);
  EEPROM.write(sample_addr + 1, address);
  EEPROM.put(sample_addr + 2, temperature);
  EEPROM.put(sample_addr + 6, voltage);
  EEPROM.write(0, num_samples + 1);
  Serial.print("已记录样本，总数：");
  Serial.println(num_samples + 1);
}

// 监听器函数
void listener() {
  // 监听传入的客户端
  WiFiClient client = server.available();
  if (client) {
    Serial.println("建立连接！");
    // 一个 http 请求以一个空白行结束
    boolean currentLineIsBlank = true;
    while (client.connected()) {
      if (client.available()) {
        char c = client.read();
        // 如果你收到了一个换行符（换行字符）并且该行是空的，http 请求已经结束，因此你可以发送一个回复
        if (c == '\n' && currentLineIsBlank) {
          // 发送一个标准的 http 响应头
          client.println("HTTP/1.1 200 OK");
          client.println("Content-Type: text/html");
          client.println();
          // 打印头部
          client.println("欢迎使用 Arduino 数据聚合节点！");
          client.println("<html><body><h1>传感器数据</h1><pre>");
          // 读取传感器数据
          byte num_samples = EEPROM.read(0);
          for (int i = 0; i < num_samples; i++) {
            int sample_addr = (i * bytes_per_sample) + 1;
            unsigned int addr = (EEPROM.read(sample_addr) << 8) | EEPROM.read(sample_addr + 1);
            float temp_c;
            EEPROM.get(sample_addr + 2, temp_c);
            float volts;
            EEPROM.get(sample_addr + 6, volts);
            float temp_f = (temp_c * 9.0 / 5.0) + 32.0;
            client->print("\n 节点地址：");
            client->print(address, HEX);
            client->print("\n 温度：");
            client->print(temp_c);
            client->print("C\n 温度：");
            client->print(temp_f);
            client->print("F\n 电压：");
            client->print(volts);
            client->println("V");
          }
          client->println("</pre></body></html>");
          break;
        }
        if (c == '\n') {
          currentLineIsBlank = true;
        }
        else if (c != '\r') {
          currentLineIsBlank = false;
        }
      }
    }
    // 给网络浏览器一些时间来接收数据
    delay(100);
    // 关闭连接：
    client.stop();
  }
}

void setup() {
  Serial.begin(115200);
  while (!Serial); // 等待串行端口连接

  // WiFi 部分
  Serial.println("启动 WiFi。");
  int status = WiFi.begin(ssid, pass);
  // 如果你没有连接，在这里停止：
  if (status != WL_CONNECTED) {
    Serial.println("无法获取 WiFi 连接！");
    while(true);
  }
  // 如果你已连接，打印出有关连接的信息：
  else {
    Serial.println("已连接到网络");
    IPAddress ip = WiFi.localIP();
    Serial.print("我的 IP 地址是：");
    Serial.println(ip);
  }
  server.begin();
  soft_serial.begin(9600);
  xbee.setSerial(soft_serial);
  // 初始化 EEPROM
  EEPROM.write(0, 0);
}

void loop() {
  // 尝试读取数据包
  xbee.readPacket();
  if (xbee.getResponse().isAvailable()) {
    // 有东西
    if (xbee.getResponse().getApiId() == ZB_IO_SAMPLE_RESPONSE) {
      // 获取数据包
      xbee.getResponse().getZBRxIoSampleResponse(ioSample);
      // 获取并存储数据（在内存中或卡片上？）
      record_sample(&ioSample);
    }
    else {
      Serial.print("期望 I/O 样本，但得到 ");
      Serial.print(xbee.getResponse().getApiId(), HEX);
    }
  } else if (xbee.getResponse().isError()) {
    Serial.print("读取数据包错误。错误代码：");
    Serial.println(xbee.getResponse().getErrorCode());
  } else {
    // 监听客户端并响应。
    listener();
    delay(100);
  }
}
```

列表 10-4
本地存储数据聚合节点

花一些时间仔细检查草图，直到你完全满意地理解了所有组件是如何协同工作的。一旦你对代码熟悉并感到舒适，编译它并将其上传到 Arduino。

#### 测试项目

一旦代码编译并成功上传到你的 Arduino 数据聚合节点，并且在任何传感器节点上电之前，请通过网页浏览器连接到你的 Arduino。务必使用你在草图中的 IP 地址。图 10-5 显示了正确的响应。你还可以在此时刻打开串行监视器。

![../images/313992_2_En_10_Chapter/313992_2_En_10_Fig5_HTML.jpg](img/313992_2_En_10_Fig5_HTML.jpg)

图 10-5

无传感器连接的数据聚合节点的示例响应

如果你看到这个响应，说明你已经成功编写了一个运行在 Arduino 上的非常轻量级的 Web 服务器！这有多酷？现在，打开一个温度传感器节点，等待 5-10 分钟。如果你还没有打开串行监视器，现在就打开，然后等待传感器节点数据到达。你应该在串行监视器中看到“`Received data from address: NNNNN`”的消息。当这种情况发生时，刷新你的浏览器，注意变化。

如果你在网页浏览器中收到了一些数据，接下来就打开所有传感器节点，等待一段时间，以便收到几个样本。以下是在你有三个温度传感器节点运行时，你的串行监视器应该打印的内容。注意，地址将不同，并且应该与你的 XBee 模块匹配。

```
Starting WiFi.
Connected to network
My IP address is: 192.168.42.12
Got a connection!
Got a connection!
Got a connection!
```

等待看到几个样本迭代的到达，然后刷新你的浏览器。你应该只看到每个连接的传感器的一个条目，包含最新的样本。以下是一个示例结果，其中有三个传感器节点提供数据。

```
欢迎来到 Arduino 数据聚合节点！
节点地址：DB79
温度：21.60C
温度：70.88F
电压：3.82V
节点地址：D45C
温度：18.20C
温度：64.77F
电压：3.24V
节点地址：29DB
温度：11.52C
温度：52.74F
电压：3.15V
```

等待几分钟，然后刷新你的浏览器。你应该看到样本值发生变化。如果它们没有变化（或者你只是想找点乐子），请小心地将传感器放置在靠近热源或冷源的位置，以改变传感器的值。

**注意**

如果你没有从你的传感器节点看到任何数据，并且串行监视器中没有显示任何接收到的数据，请参阅第 2 章和第 4 章中的故障排除部分，以诊断你的 XBee 模块可能存在的问题。记住，它们都必须有相同版本的 API 固件，传感器节点必须具有*路由器*角色，而数据聚合节点必须具有*协调器*角色。此外，请确保至少允许 10 分钟的时间让 XBee 模块连接并形成网络。

好吧，这很有趣，不是吗？是的，你现在已经展示了传感器网络基本构建块的主宰能力。虽然你只使用了 Arduino 节点来使理解更容易，但下一个项目将引入 Raspberry Pi，并进一步完善你的传感器网络工具库。

**注意**

如果你的输出与显示的内容不同是可以接受的。在某些情况下，你也可能注意到传感器报告的值与更精确的设备测量的值之间有微小差异。只要你的传感器节点显示的值在公差范围内（请检查供应商的数据表），你的传感器节点就运行正常。

#### 更多乐趣

你可以用这个项目做很多事情。对我来说最明显的是用有意义的标签替换 XBee 地址。更具体地说，根据传感器的位置标记传感器节点。例如，XBee 节点`CD0F`位于我的门廊上，而节点`29DB`位于我的办公室。如果网页上的标签显示为贝尔博士的办公室和贝尔夫人的门廊，那就更有意义了。提示：为此数据制作一个查找表，以便在向客户端显示时替换值。

另一个探索的领域是使用 SD 卡而不是板载 EEPROM 来存储数据。而不是只存储每个传感器节点的最后一个值，将每个传感器的运行列表值存储在单独的文件中。当客户端请求数据时，只显示写入每个文件的最后一个值。这将展示将本地存储的数据聚合节点转换为允许存储随时间变化值的节点的微小更改。小心不要超过 SD 卡的容量！

还有一件事是这个项目没有的，但在你想知道何时采集样本的情况下被认为是必需的：样本的日期和时间！项目存储了每个传感器的最新值，但你不知道样本是在何时采集的。例如，如果你只从一个传感器接收一次数据，并且发生了一些导致传感器停止发送数据的事情，没有日期和时间的参考，你就无法知道这一点。为了解决这个问题，你可以修改项目以使用实时时钟模块，并存储每个样本的日期和时间，就像你在第 7 章中看到的那样。提示：你需要通过添加实时时钟值来扩展存储样本数据的方法。

如果你在寻找一个重大的挑战，修改代码以将数据发送到云端，并使用云作为你的数据存储机制。

### 远程存储数据聚合器

远程存储数据聚合器是一种节点，设计用于从一个或多个传感器或传感器节点接收传感器数据，并将数据存储在不同的节点上。通常情况下，另一个节点是一个具有更强大存储设备的系统。例如，它可能是一台可以存储大文件的计算机或允许你在表中存储数据的数据库服务器。

远程存储数据聚合节点可以比本地存储数据聚合节点简单，因为不需要在本地设备中处理数据以供显示或存储。相反，你只需将原始数据传递给远程节点（系统）进行存储。

在需要存储数据以供以后处理的情况下，远程存储也是首选。虽然可能有些值丢失是可以接受的，但更有可能的是你想要收集产生的所有数据，以便你的分析可以更准确。⁸⁸ 因此，你希望从数据聚合节点到远程存储节点的连接是可靠的。

也可能存在多个节点，你需要将数据发送到这些节点。考虑这样一个情况，你正在处理不同的传感器或产生不同格式数据的传感器。在这种情况下，你可能希望将一些传感器的数据发送到某个远程节点，而将其他数据发送到其他节点。这样做的原因不如使用不同的本地存储数据聚合节点那么重要，但这仍然是一个问题。我在下一章中考虑了这些和类似的主题，以规划传感器网络。

以下几节将展示 Arduino 和 Raspberry Pi 的这种形式的数据聚合节点的实际示例。

### 项目：具有数据库存储的 Arduino 数据聚合节点

本项目基于之前的工程项目。你可以使用类似的硬件（板，外壳）和软件，但需要稍作不同的设计。如果你没有构建之前项目的组件或者遇到问题无法正常工作，你可能需要先回过头去诊断和纠正问题。

由于我们将使用第 9 章中提到的 `Connector/Arduino`，我们需要使用具有更多内存的 Arduino 板。对于这个项目，我推荐使用 Arduino Uno 或者更好的 Arduino Mega 2560 板。实际上，我将使用 Mega 2560 来演示这个项目。

**注意**

如果你使用 WiFi 外壳，务必参考供应商的数据表或设置文档，以确保 Arduino Mega 2560 板正确使用。

你还将使用第 8 章中创建的 MySQL 数据库服务器和第 9 章中的连接机制。如果你没有构建数据库服务器或者已经在你的 PC 上安装了一个，你需要回过头去到第 8 章并构建它。

**注意**

如果你在配置 Raspberry Pi 以使用 MySQL 或想要简化项目时遇到问题，可以使用运行在另一台计算机上的 MySQL 服务器。然而，如果你计划安装或使用此项目作为你自己的传感器网络的基础，你应该确保你的 Raspberry Pi 数据库服务器正在运行。

有了这些说明，现在是时候构建你的传感器网络，并将样本存储在数据库中。聪明的读者会意识到，你已经在之前的章节中构建了所有组件的示例。

#### 硬件

本项目使用与之前项目相同的传感器硬件作为传感器节点和数据聚合节点。区别在于你为数据聚合节点使用了一个更大的板，并且我们添加了一个新的节点——MySQL 数据库服务器。

回想一下第 8 章，MySQL 数据库服务器是一个连接了外部硬盘的 Raspberry Pi（Raspberry Pi 无法通过 USB 总线为硬盘等设备供电）。如果你还没有构建 MySQL 数据库服务器，请参考第 8 章中的“构建 Raspberry Pi MySQL 服务器”部分来构建 MySQL 数据库服务器。

现在请启动数据库服务器并确保它可以接受连接。你可以在与其他节点一起工作时保持服务器开启和连接。最好在完成数据聚合节点的所有软件更改之前关闭传感器节点。

#### 软件

与硬件一样，你使用与之前项目相同的软件，尽管增加了用于 MySQL 连接的库和一些对 sketch 的修改。因为你使用相同的 XBee 配置，所以从 XBee 模块读取数据的所有代码与之前项目相同。

我省略了创建 Web 服务器并将数据值写入 EEPROM 的代码。这移除了很多代码，但基本结构是相同的。新部分是调用 `MySQL Connector Arduino` 库连接到数据库服务器并执行查询以保存数据，正如你在第 9 章中看到的。以下段落将逐个介绍 sketch 中的新部分。稍后的部分将查看配置 MySQL 数据库。

##### 将 MySQL Connector 代码添加到 sketch 中

如果你还没有安装 `MySQL Connector Arduino` 库，请参考第 9 章来安装库。一旦安装了库，打开一个新的 sketch 并将其命名为 `Arduino_MySQL_Aggregate.ino`。以下显示了用于从 XBee 模块读取数据所需的库以及连接库：

```
#include 
#include 
#include 
#include 
```

你重用与 XBee 通信的变量，但添加了从库中 `MySQL_Connector` 类的一个实例，用户名、密码、SQL `INSERT` 和默认数据库字符串，如下所示：

```
char user[] = "arduino_user";      // MySQL 用户登录用户名
char password[] = "secret";        // MySQL 用户登录密码
// 示例查询
char INSERT_SQL[] = "INSERT INTO house.temperature (address, raw_temp, voltage) VALUES('%s','$s','%s')";
char DEFAULT_DATABASE[] = "house";
...
WiFiClient client;
MySQL_Connection conn((Client *)&client);
```

你还需要存储 MySQL 数据库服务器的 IP 地址。你可以通过以下代码来完成。务必使用你 MySQL 服务器的正确 IP 地址——如果使用错误的地址，当 sketch 首次启动时将导致连接错误（因为你在 `setup()` 方法中连接到服务器）：

```
IPAddress server_addr(192,168,42,8);  // MySQL *服务器*的 IP 地址在这里
```

你保留之前项目的`get_sample_data()`方法，但删除了`listener()`、`send_sensor_data()`和 EEPROM 读写方法。然而，`record_sample()`方法需要重写。在这种情况下，你仍然调用`get_sample_data()`；但不是从原始数据中计算温度并将其显示在串行监视器上，而是构建一个`INSERT` SQL 语句以将数据保存到表中（我在下一节中解释了数据库设置）。这需要构建一个字符串来保存十六进制地址的最后四个数字、原始温度和电压。一旦构建了字符串，你只需调用 MySQL Connector 类实例（`my_conn`）的`cmd_query()`方法。新的方法如下所示：

```
void record_sample(ZBRxIoSampleResponse *ioSample) {
int saved_addr;
char temp_buff[20];
char voltage_buff[20];
char query[128];
// 从 XBee 获取样本数据
get_sample_data(ioSample);
// 将数据发送到 MySQL
String addr(address, HEX);
dtostrf(temperature, 4, 4, temp_buff);
dtostrf(voltage, 4, 4, voltage_buff);
sprintf(query, addr.c_str(), temp_buff, voltage_buff);
Serial.println(&query[0]);
// 初始化查询类实例
MySQL_Cursor *cur_mem = new MySQL_Cursor(&conn);
// 执行查询
int res = cur_mem->execute(query);
if (!res) {
Serial.println("Query failed.");
} else {
Serial.println("Ok.");
}
delete cur_mem;
}
```

对`setup()`方法的修改需要添加连接到数据库服务器的代码。你移除了对`server.begin()`和`EEPROM.write(0, 0)`的调用，因为你既没有启动 Web 服务器也没有使用 EEPROM 来存储样本。相反，在`setup()`方法的末尾添加以下代码：

```
// 现在连接到 MySQL
Serial.println("Connecting to MySQL...");
if (conn.connect(server_addr, 3306, user, password, DEFAULT_DATABASE)) {
delay(1000);
} else {
Serial.println("Connection failed.");
}
```

修改`loop()`方法要容易得多。所有从 XBee 模块读取和调用`record_sample()`方法的调用都已就绪。唯一剩下要做的是删除包含调用`listener()`方法的最后一个 else 语句。

正如你所看到的，从上一个项目到 sketch 的修改非常简单。实际上，如果你想节省一些编码时间，你可以复制上一个项目的代码，并删除你不需要的部分。列表 10-5 显示了完成的 sketch，包括从上一个项目重用的所有部分。

```
/**
《传感器网络 第二版》
传感器网络示例 Arduino 数据聚合节点
此项目演示了如何从多个 XBee 传感器节点接收传感器数据，并将样本保存到 MySQL 数据库中。
它使用带有已安装 XBee 协调器的 Arduino 和 XBee 防护罩。
*/
#include <XBee.h>
#include <SoftwareSerial.h>
#include <WiFi.h>
#include <MySQL_Connection.h>
#include <MySQL_Cursor.h>

// 为 XBee 防护罩设置引脚定义
uint8_t recv = 8;
uint8_t trans = 9;
SoftwareSerial soft_serial(recv, trans);

// 为 Arduino 分配 MAC 地址和 IP 地址
byte mac_addr[] = { 0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED };
IPAddress server_addr(192,168,42,8);  // MySQL 服务器的 IP 地址
char user[] = "arduino_user";      // MySQL 用户登录用户名
char password[] = "secret";        // MySQL 用户登录密码
char ssid[] = "SSID";
char pass[] = "PASSWORD";

// 示例查询
char INSERT_SQL[] = "INSERT INTO house.temperature (address, raw_temp, voltage) VALUES('%s','$s','%s')";
char DEFAULT_DATABASE[] = "house";

WiFiClient client;
MySQL_Connection conn((Client *)&client);

// 以端口 80 启动 WiFi 服务器类
WiFiServer server(80);

// 创建 XBee 库的实例
XBee xbee = XBee();

// 创建 IO 样本类的实例
ZBRxIoSampleResponse ioSample = ZBRxIoSampleResponse();

// 样本数据值
unsigned int address;   // XBee 地址的最后 4 位
float temperature;      // 原始温度值
float voltage;          // 参考电压

// 获取样本数据
void get_sample_data(ZBRxIoSampleResponse *ioSample) {
  Serial.print("从地址接收数据: ");
  address = (ioSample->getRemoteAddress64().getMsb() << 16) | ioSample->getRemoteAddress64().getLsb();
  Serial.print(ioSample->getRemoteAddress64().getMsb(), HEX);
  Serial.println(ioSample->getRemoteAddress64().getLsb(), HEX);
  temperature = ioSample->getAnalog(3);
  int ref = xbee.getResponse().getFrameData()[17];
  voltage = ref * (1.1 / 1023);
}

// 记录样本数据
void record_sample(ZBRxIoSampleResponse *ioSample) {
  get_sample_data(ioSample);
  char query[128];
  char addr[8];
  sprintf(addr, "%04X", address);
  sprintf(query, INSERT_SQL, addr, temperature, voltage);
  MySQL_Cursor *cur_mem = new MySQL_Cursor(&conn);
  boolean res = cur_mem->execute(query);
  if (!res) {
    Serial.println("查询失败。");
  } else {
    Serial.println("Ok。");
  }
  delete cur_mem;
}

void setup() {
  Serial.begin(115200);
  while (!Serial); // 等待串行端口连接

  // WiFi 部分
  Serial.println("启动 WiFi。");
  int status = WiFi.begin(ssid, pass);
  // 如果未连接，则停止：
  if (status != WL_CONNECTED) {
    Serial.println("无法获取 WiFi 连接！");
    while(true);
  }
  // 如果已连接，则打印有关连接的信息：
  else {
    Serial.println("已连接到网络");
    IPAddress ip = WiFi.localIP();
    Serial.print("我的 IP 地址是：");
    Serial.println(ip);
  }

  soft_serial.begin(9600);
  xbee.setSerial(soft_serial);

  // 现在连接到 MySQL
  Serial.println("连接到 MySQL...");
  if (conn.connect(server_addr, 3306, user, password, DEFAULT_DATABASE)) {
    delay(1000);
  } else {
    Serial.println("连接失败。");
  }
}

void loop() {
  // 尝试读取数据包
  xbee.readPacket();
  if (xbee.getResponse().isAvailable()) {
    // 接收到数据
    if (xbee.getResponse().getApiId() == ZB_IO_SAMPLE_RESPONSE) {
      // 获取数据包
      xbee.getResponse().getZBRxIoSampleResponse(ioSample);
      // 获取并存储数据（在内存中或卡上？）
      record_sample(&ioSample);
    }
    else {
      Serial.print("期望 I/O 样本，但得到 ");
      Serial.print(xbee.getResponse().getApiId(), HEX);
    }
  } else if (xbee.getResponse().isError()) {
    Serial.print("读取数据包错误。错误代码：");
    Serial.println(xbee.getResponse().getErrorCode());
  }
}
// 列表 10-5
// Arduino 远程存储数据聚合
```

你可能想知道为什么你移除了计算华氏度和摄氏度的代码。你这样做是因为你可以将此功能移到数据库服务器。这不仅释放了一些处理能力（对于较小的微控制器来说是一个很大的帮助），而且对于 Arduino 这样的平台，它还释放了一小部分内存。对于这个项目来说，节省可能很小，但考虑一下非常复杂的草图或同时执行其他任务的 Arduino 的情况。任何内存节省都可能允许有更多空间来存储数据或处理更多传感器。

例如，考虑构建一个节点的需求，该节点不仅通过 XBee 网络作为数据聚合器，而且还在通过 I2C 接口连接到 Arduino 的多个传感器上托管，并通过某些特定硬件的接口（如 LCD 面板或硬拷贝打印机）显示数据。所有这些组件都需要包含库；并且根据 Arduino 的大小，你可能会耗尽内存。我构建的草图迫使我要使用 Arduino Mega，这并不是因为我草图的尺寸，而是因为我需要使用的库所需的内存总和。

现在你已经构建了草图，让我们转向数据库服务器，看看为了支持将样本存储在表中需要做什么。

### 设置 MySQL 数据库

本节讨论在 MySQL 服务器上执行的工作，以创建用于保存和报告传感器数据的数据库。首先，你需要做的是创建你想要使用的数据库，并用必要的对象填充它。在这种情况下，你需要两个表和一个触发器。我会向你展示所有需要的命令，但为了简洁起见，省略了与服务器的大部分交互。如果你还没有阅读这些章节，可以参考第 6 章和第 7 章的快速入门教程。

连接到你的 MySQL 数据库服务器。回想一下，如果你在树莓派上运行，你可以通过 `mysql -uroot -p<password>` 命令来执行，如果你在 PC 上运行，你可以使用 `mysqlsh --uri root@localhost:3306 --sql` 命令来使用 MySQL Shell。接下来，创建数据库并将其命名为 `house`，如下所示：

```sql
CREATE DATABASE house;
USE house;
```

数据将存储在表中。如前所述，你想要存储 XBee 传感器节点（64 位地址的最后四个十六进制数字）的地址、原始温度样本和电压。

在这个时候，你可以考虑向数据库服务器添加一些功能，否则在数据聚合节点上需要做更多的工作。例如，考虑这样一个事实，你想要知道样本是在什么时候采集的。也就是说，你想要存储样本的日期和时间。如果你还记得前面的章节，你必须使用连接到 Arduino 的实时时钟模块来显示样本的日期和时间。幸运的是，你可以通过简单地指示数据库服务器通过创建一个使用 `TIMESTAMP` 数据类型的列来自动存储这些数据来避免所有这些代码和硬件。这种数据类型在将行插入表时存储当前的日期和时间。非常酷，不是吗？

但是你可能想知道这是如何工作的。使服务器填充字段数据的技巧是在 `INSERT` 语句中不传递值。这是一个特殊的哨兵值，服务器将其解释为你想计算时间戳并保存它。请注意，如果你需要存储特定的值，你可以为该列提供特定的时间戳。

你还可以将计算华氏度和摄氏度的代码移动到数据库中。这需要使用触发器（在行插入、更新或删除时可以执行的特殊代码块）。你稍后会看到触发器；现在，你可以简单地为每个温度值添加一个列。

因此，你需要总共六个列：样本的日期和时间、传感器节点的地址、原始温度样本、电压、华氏度和摄氏度。实现此表的`CREATE TABLE`语句如下。将表命名为`temperature`：

```sql
CREATE TABLE `temperature` (
`sample_date` timestamp DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
`address` char(8) DEFAULT NULL,
`raw_temp` float DEFAULT NULL,
`voltage` float DEFAULT NULL,
`fahrenheit` float DEFAULT '0',
`celsius` float DEFAULT '0'
) ENGINE=InnoDB DEFAULT CHARSET=latin191;
```

请注意，你没有使用主键。我让你考虑其影响，并在下一章讨论数据库设计的考虑因素。

关于没有 Xbees 的节点？我使用什么地址？

你创建的表使用短字符字符串作为 XBee 传感器节点的地址。如果你添加了一个不使用 XBees（它直接连接到服务器以存储数据）的传感器节点，或者如果数据聚合节点连接了传感器，你会使用什么？在两种情况下，你都可以为每个传感器创建自己的唯一值。你可以使用 XBee 64 位地址的最后四个数字的约定，并存储十六进制值。你也可以很容易地用从 0000 到 FFFF 的值对传感器节点和传感器进行编号。这为你留下了大量的值来使用。但请确保不要使用与你的 XBees 相同的值。

回想一下，上一个项目的挑战之一是为每个传感器节点使用有意义的名称。你也可以将此移动到数据库服务器，以查找表的形式。在这种情况下，你需要一个与温度表中存储的值匹配的列，以及一个用于存储更具有意义的名称的列。这允许你添加更多的人性化数据，同时保留数据的原始形式。稍后，你将看到如何在服务器上查询数据时检索此信息。以下语句创建了一个名为`sensor_names`的新表，并填充了数据。你以一个示例`SELECT`语句结束，用于检索输入的数据：

```sql
CREATE TABLE `sensor_names` (
`address` char(8) DEFAULT NULL,
`name` char(30) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
INSERT INTO sensor_names VALUES ('DB79', 'New Porch');
INSERT INTO sensor_names VALUES ('D45C', 'Living Room');
INSERT INTO sensor_names VALUES ('29DB', 'Office');
SELECT * FROM house.sensor_names;
+---------+-------------+
| address | name        |
+---------+-------------+
| 29a2    | New Porch   |
| 29db    | Living Room |
| cd0f    | Office      |
+---------+-------------+
3 rows in set (0.00 sec)
```

提示

在使用以下`INSERT`语句时，请使用你自己的 XBee 节点的地址。

现在让我们考虑触发器。这是将计算华氏度和摄氏度的代码移植到数据库服务器的方法。我鼓励你检查在线 MySQL 参考手册中的语法和触发器的用法（[`https://dev.mysql.com/doc/refman/8.0/en/create-trigger.html`](https://dev.mysql.com/doc/refman/8.0/en/create-trigger.html)）。同时，我向你展示需要添加触发器的语句。

你需要检测何时向表中添加新行。当发生这种情况时，你想要执行计算并将结果存储在适当的列中。因此，你需要创建一个在插入新行之前操作的触发器。当该事件发生时，你可以执行计算。以下代码显示了你需要创建的触发器。计算看起来非常熟悉，尽管语法不同。注意新操作符的使用，它允许你引用从传入（新）行读取或写入的值：

```sql
DELIMITER //
CREATE TRIGGER calc_temp BEFORE INSERT ON temperature
FOR EACH ROW
BEGIN
declare c float;
set c = ((new.raw_temp * 1200.0 / 1024.0) - 500.0) / 10.0;
set new.celsius = c;
set new.fahrenheit = ((c * 9.0)/5.0) + 32.0;
END;
//
DELIMITER ;
```

你可能首先注意到的是`DELIMITER`命令的使用。这是一个特殊命令，可以用来替换`mysql`客户端中确定语句结束的分号字符。在这种情况下，你使用`//`而不是`;`。

需要更改`DELIMITER`是因为你的触发器体包含以分号结束的 SQL 语句。如果你没有更改分隔符，`mysql`客户端会检测到语句的结束并尝试执行部分编写的触发器。如果你在创建此触发器时遇到语法错误，请确保你使用如上所示的`DELIMITER`命令。注意，你做的最后一件事是将分隔符改回分号。

请注意，您已设置触发器在插入之前执行，并且有一个循环来处理每一行新数据。尽管您正在发出单个`INSERT`语句，但这种语法是必需的，因为可能存在一次添加多行新数据的情况。例如，如果有事务涉及，更改可能不会在处理几行后提交（永久存储）。在这种情况下，触发器将只触发一次，并且主体将为每一行新数据处理一次。

如果您在第九章 9 中尚未这样做，您还需要授予用户访问权限。您可以使用`CREATE USER`和`GRANT`语句来完成此操作：

```sql
CREATE USER 'arduino_user'@'%' IDENTIFIED WITH mysql_native_password BY 'secret';
GRANT ALL ON *.* to 'arduino_user'@'%';
```

现在，您已经设置了 MySQL 数据库服务器并创建了必要的数据库对象，让我们将所有这些放在一起，看看它是如何运行的。此时，您可以上传草图到您的 Arduino 数据聚合节点（确保它连接到您的网络）并打开传感器节点。在打开传感器节点之前，请等待 3-5 分钟。

#### 项目测试

一旦草图加载完成，打开串行监视器并观察连接到 MySQL 数据库服务器的语句。如果一切正常，您应该看到一条成功消息。如果没有，请检查您使用的 IP 地址，并确保您的 MySQL 服务器正在运行并且正在接受连接。

当您看到连接成功消息时，您可以打开您的传感器节点。您应该在串行监视器中看到每个传感器节点打印的消息。回想一下，从列表 10-5 中，您打印了从 XBee 读取的数据的公告（并显示地址）。您还显示了样本数据的完成`INSERT`语句。

如果您让草图运行一段时间，并打开几个传感器节点进行通信，您将开始看到草图记录来自这些传感器节点的样本。列表 10-6 显示了从几个传感器节点打印的语句示例。

```
Connected to network
My IP address is: 192.168.42.12
Connecting...
...trying...
Connected to server version 8.0.19
Received data from address: 13A20040A0D45C
Query: INSERT INTO house.temperature (address, raw_temp, voltage) VALUES ('d45c',573.0000,3.2062) ... Ok.
Received data from address: 13A200409029DB
Query: INSERT INTO house.temperature (address, raw_temp, voltage) VALUES ('29db',546.0000,3.1688) ... Ok.
Received data from address: 13A2004192DB79
Query: INSERT INTO house.temperature (address, raw_temp, voltage) VALUES ('db79',622.0000,3.8109) ... Ok.
Received data from address: 13A20040A0D45C
Query: INSERT INTO house.temperature (address, raw_temp, voltage) VALUES ('d45c',572.0000,3.2109) ... Ok.
Received data from address: 13A200409029DB
Query: INSERT INTO house.temperature (address, raw_temp, voltage) VALUES ('29db',547.0000,3.1734) ... Ok.
Received data from address: 13A2004192DB79
Query: INSERT INTO house.temperature (address, raw_temp, voltage) VALUES ('db79',622.0000,3.8109) ... Ok.
Received data from address: 13A20040A0D45C
Query: INSERT INTO house.temperature (address, raw_temp, voltage) VALUES ('d45c',572.0000,3.2109) ... Ok.
Received data from address: 13A200409029DB
Query: INSERT INTO house.temperature (address, raw_temp, voltage) VALUES ('29db',546.0000,3.1688) ... Ok.
Received data from address: 13A2004192DB79
Query: INSERT INTO house.temperature (address, raw_temp, voltage) VALUES ('db79',623.0000,3.8109) ... Ok.
Received data from address: 13A20040A0D45C
Query: INSERT INTO house.temperature (address, raw_temp, voltage) VALUES ('d45c',572.0000,3.2109) ... Ok.
Received data from address: 13A200409029DB
Query: INSERT INTO house.temperature (address, raw_temp, voltage) VALUES ('29db',546.0000,3.1734) ... Ok.
Received data from address: 13A2004192DB79
Query: INSERT INTO house.temperature (address, raw_temp, voltage) VALUES ('db79',622.0000,3.8098) ... Ok.
```

列表 10-6
`Arduino_MySQL_Aggregate` 草图输出

如果您看到类似这些示例的结果，那么您已经解决了这个项目！但数据库中的数据怎么办？您如何查看它？一旦草图运行了一段时间，连接到您的 MySQL 数据库服务器，发出以下命令，并观察结果：

```
> SELECT * FROM house.temperature;
+---------+--------+-------+---------+---------+--------------+
| sample_date | address | raw_temp | voltage | fahrenheit | celsius |
+---------+--------+-------+---------+---------+--------------+
| 2020-03-22 19:30:30 | d45c | 573 | 3.2062 | 62.8672 | 17.1484  |
| 2020-03-22 19:30:45 | 29db | 546 | 3.1688 | 57.1719 | 13.9844  |
| 2020-03-22 19:31:00 | db79 | 622 | 3.8109 | 73.2031 | 22.8906  |
| 2020-03-22 19:31:15 | d45c | 572 | 3.2109 | 62.6562 | 17.0312  |
| 2020-03-22 19:31:30 | 29db | 547 | 3.1734 | 57.3828 | 14.1016  |
| 2020-03-22 19:31:45 | db79 | 622 | 3.8109 | 73.2031 | 22.8906  |
| 2020-03-22 19:32:00 | d45c | 572 | 3.2109 | 62.6562 | 17.0312  |
| 2020-03-22 19:32:15 | 29db | 546 | 3.1688 | 57.1719 | 13.9844  |
| 2020-03-22 19:32:30 | db79 | 623 | 3.8109 | 73.4141 | 23.0078  |
| 2020-03-22 19:32:45 | d45c | 572 | 3.2109 | 62.6562 | 17.0312  |
| 2020-03-22 19:33:00 | 29db | 546 | 3.1734 | 57.1719 | 13.9844  |
| 2020-03-22 19:33:15 | db79 | 622 | 3.8098 | 73.2031 | 22.8906  |
+---------+--------+-------+---------+---------+--------------+
12 rows in set (0.0007 sec)
```

注意，我有很多行数据可以查看！这是因为我将我的 XBee 模块的睡眠时间设置得非常低。在实际应用中，你可能会将睡眠时间设置为几秒钟以上。在这个项目中，频繁采样是可以接受的。

注意，样本日期、华氏度和摄氏度列中已经填充了数据！这表明时间戳数据类型工作正常，并且你的触发器在`INSERT`时触发了，创建了计算值。这难道不是既酷又比让辛苦工作的 Arduino 计算值要容易吗？

现在让我们考虑数据库服务器的另一个特性。回想一下上一个项目，你可以轻松地看到每个传感器节点的最后已知样本。如果你从未在任何地方存储这些值，你将如何重现这个功能？你可能不需要这个功能，但让我们探索一下，以防你需要类似的功能。

答案是，你确实存储了这些值！你存储了每个样本中的每个值。问题是，你不知道表中哪一行是每个传感器的最新值。但答案仍然在那里，不是吗？

这就是精明的 SQL 程序员赚取报酬的地方。你确实可以通过使用一点 SQL 魔法，即分组和`MAX()`函数来获取这些数据。在这种情况下，你想要传感器的名称（不是地址）以及华氏度和摄氏度温度值——就像你在 Web 服务器上看到的那样。

要获取名称，你必须通过地址将温度表和传感器名称表连接（合并两个表匹配的行），匹配地址。回想一下，每个表中的值将匹配——也就是说，传感器名称表中的一行将匹配温度表中的特定数量的行。

但是，关于最后值怎么办？要获取这些数据，你使用子查询（在另一个查询中执行的查询）上的`MAX()`函数来返回每个地址组的最新时间戳。注意子查询中的`GROUP BY`子句。你可以使用子查询的结果来限制你的`SELECT`输出，只包括与每个地址的最新值匹配的行。以下代码显示了完整的`SELECT`语句和示例结果：

```
SELECT name, fahrenheit, voltage
FROM temperature join sensor_names ON temperature.address = sensor_names.address
WHERE sample_date IN (
SELECT MAX(sample_date)
FROM temperature
GROUP BY address
);
+-------------+------------+---------+
| name        | fahrenheit | voltage |
+-------------+------------+---------+
| Living Room |    62.6562 |  3.2109 |
| Office      |    57.1719 |  3.1734 |
| New Porch   |    73.2031 |  3.8098 |
+-------------+------------+---------+
3 rows in set (0.0034 sec)
```

如果你认为这是一个非常复杂的查询，不要感到难过。当你开始与数据库一起工作时，SQL 可能相当具有挑战性。如果你发现你需要使用这样的查询，购买一本关于学习 SQL 的书来熟悉 SQL 命令中的功能和功能可能是有益的。

### 更多乐趣

你可以用这个项目做很多事情。事实上，上一个项目中的所有挑战都适用。唯一剩下要做的事情是用 Raspberry Pi 替换一个传感器节点，并用 Raspberry Pi 替换数据聚合节点。你将在下一个项目中完成后者，但让我们考虑如何完成前者。

第 7 章探讨了如何创建由 Raspberry Pi 托管的传感器节点。考虑将这个挑战进一步深入，并将其与第 7 章中关于使用 TMP36 传感器所学的内容结合起来。将这样的节点添加到你的网络中。

为了获得更多的乐趣，你可以在 sketch 中添加上一个项目中的 Web 服务器组件。保留这些元素也引入了第 1 章中讨论的数据聚合节点的一种形式——混合数据聚合节点。回想一下，这里的优势是，如果节点与服务器（或服务器崩溃）断开连接，你至少可以从数据聚合节点获取最新数据。

对于那些需要更多功能的人：如果你发现你需要一个更工业级的网关，你可以查看 Digi Industrial Gateway；一个用于开发复杂应用程序的开源 Python 环境，支持 ZigBee，并带有坚固的机箱。有关更多详细信息，请参阅[`www.digi.com/products/networking/gateways/xbee-industrial-gateway`](http://www.digi.com/products/networking/gateways/xbee-industrial-gateway)。

现在你已经掌握了使用 Arduino 的数据聚合节点，让我们探索如何使用 Raspberry Pi 构建数据聚合节点。

### 项目：带数据库存储的 Raspberry Pi 数据聚合节点

这个项目使用上一个项目中的传感器节点，但不是使用 Arduino 作为数据聚合节点的宿主，而是使用 Raspberry Pi。你还将使用上一个项目中相同的 MySQL 数据库服务器来存储通过 Raspberry Pi 数据聚合节点从 XBee 传感器节点收集的数据。

项目的目标是重现上一个项目的功能。也就是说，你希望 Raspberry Pi 通过 XBee 模块（协调器）接收多个传感器节点的传感器样本，并将这些结果保存到你的 MySQL 数据库中。然而，由于我们使用的是 XBee Python 库，因此我们需要对如何根据原始数据计算温度的方法进行一些小的修改。正如你将看到的，这些更改是微妙的，但并不困难。

这个项目的基础是第 5 章中的 Raspberry Pi XBee 项目。你可能需要回顾一下这些内容，以便熟悉任务。我展示了第 5 章中的接线图，以供参考。

#### 硬件

这个项目需要上一个项目中的 XBee 宿主传感器节点，一个 Raspberry Pi，一个 GPIO 扩展板和电缆，一个面包板，一个 XBee 适配器，以及一些面包板跳线。

接线与第 5 章中“项目：为 XBee 传感器节点创建 Raspberry Pi 数据收集器”部分相同。图 10-6 显示了第 5 章中的面包板和接线。按照所示连接 XBee 适配器，将 GPIO 电缆连接到你的 Raspberry Pi，然后通电！你不必安装 XBee，但这样做是个好主意。记住，你需要你的协调器节点。

![../images/313992_2_En_10_Chapter/313992_2_En_10_Fig6_HTML.jpg](img/313992_2_En_10_Fig6_HTML.jpg)

图 10-6

将 XBee 连接到 Raspberry Pi

#### 软件

本项目所需的软件要求与第 5 章的项目相同。也就是说，你正在使用 Connector/Python 库。有关如何下载和安装库的信息，请参阅第 5 章。然而，还有一个库你必须安装——MySQL Connector/Python 库。

你可以使用图 10-7 中所示的命令在你的 Raspberry Pi 上安装 MySQL Connector/Python 库，这将同时安装可能需要的任何先决库。

```
$ pip3 install mysql-connector-python
Looking in indexes: https://pypi.org/simple, https://www.piwheels.org/simple
Collecting mysql-connector-python
Downloading https://files.pythonhosted.org/packages/5c/1e/3f372b31853b868153e453146d99ca787da3eb4bf0b654590b829b262afa/mysql_connector_python-8.0.19-py2.py3-none-any.whl (355kB)
100% |████████████████████████████████| 358kB 50kB/s
Collecting protobuf==3.6.1 (from mysql-connector-python)
Downloading https://files.pythonhosted.org/packages/77/78/a7f1ce761e2c738e209857175cd4f90a8562d1bde32868a8cd5290d58926/protobuf-3.6.1-py2.py3-none-any.whl (390kB)
100% |████████████████████████████████| 399kB 103kB/s
Collecting dnspython==1.16.0 (from mysql-connector-python)
Downloading https://files.pythonhosted.org/packages/ec/d3/3aa0e7213ef72b8585747aa0e271a9523e713813b9a20177ebe1e939deb0/dnspython-1.16.0-py2.py3-none-any.whl (188kB)
100% |████████████████████████████████| 194kB 112kB/s
Requirement already satisfied: six>=1.9 in /usr/lib/python3/dist-packages (from protobuf==3.6.1->mysql-connector-python) (1.12.0)
Requirement already satisfied: setuptools in /usr/lib/python3/dist-packages (from protobuf==3.6.1->mysql-connector-python) (40.8.0)
Installing collected packages: protobuf, dnspython, mysql-connector-python
Successfully installed dnspython-1.16.0 mysql-connector-python-8.0.19 protobuf-3.6.1
Listing 10-7
安装 MySQL Connector/Python
```

回想一下，我提到过我们需要更改摄氏度和华氏度的计算方法，因为我们正在使用 XBee Python 库来读取数据。如果你还记得第 5 章，我们必须使用一个略微不同的公式来计算温度。因此，我们不会使用现有的触发器，而是使用以下命令禁用触发器，并将计算放在代码中。这是可以的，因为 Raspberry Pi 有足够的处理能力来完成计算。

```
DROP TRIGGER house.calc_temp;
```

正如你将看到的，我们还将更改`INSERT` SQL 命令，以传递摄氏度和华氏度的值，而不是允许触发器填充这些值。

现在让我们开始编写你的 Python 脚本。如果你想从第 5 章复制脚本，你可以。只需将其复制到名为`pi_xbee_mysql.py`的文件中。或者，你可以打开一个新文件并从头开始输入代码。

你需要输入的第一条语句是包含所需库的语句。回想一下第 5 章，这些包括`serial`和`xbee`库。你还需要添加`mysql.connector`库，如下所示：

```python
import serial
from digi.xbee.devices import XBeeDevice
from digi.xbee.io import IOLine, IOMode
import mysql.connector
```

接下来，你定义一些变量。你使用第 5 章项目中相同的变量和定义，但为你的 MySQL 代码添加两个新变量。在这种情况下，你需要添加一个变量来存储数据库连接类实例。

你还需要扩展常量，包括与 MySQL 服务器通信所需的那些。你添加用户名、主机（或 IP）、端口和密码。这些是你通过`mysql`客户端连接到 MySQL 服务器的相同值。以下代码显示了所有常量和变量：

```python
# MySQL 常量
USER = 'arduino_user'       # MySQL 用户 ID
PASSWD = 'secret'           # MySQL 密码
HOST_OR_IP = '192.168.42.8' # MySQL 服务器 IP 地址
PORT = 3306                 # MySQL 端口
# 查询字符串
INSERT_SQL = ("INSERT INTO house.temperature (address, raw_temp, voltage, celsius, fahrenheit) "
"VALUES('{0}', {1}, {2}, {3}, {4})")
# Raspberry Pi 上的串行端口
SERIAL_PORT = "/dev/ttyS0"
# 连接到 Raspberry Pi 的 XBee 模块的波特率
BAUD_RATE = 9600
# 我们想要监控/请求数据的模拟引脚
ANALOG_LINE = IOLine.DIO3_AD3
# 采样率
SAMPLING_RATE = 15
# 获取 XBee 设备类实例
device = XBeeDevice(SERIAL_PORT, BAUD_RATE)
# MySQL Connector/Python 代码的变量
db_conn = None
```

注意

确保所有常量与你的 XBee 配置以及访问你的 MySQL 数据库服务器的具体信息匹配。如果脚本无法正常运行或无法连接到 MySQL，请仔细检查这些设置。

我们不会通过节点 ID 在网络上搜索节点，而是搜索一次网络并获取所有节点的列表。虽然此示例显示了如何在开始时执行此操作，但你也可以使用 XBee 库注册回调以检测新节点的添加。有关更多详细信息，请参阅 API 文档中的`https://xbplib.readthedocs.io/en/latest/user_doc/discovering_the_xbee_network.html`。

以下代码显示了如何使用 XBee 库在网络中查找节点：

```python
def discover_nodes():
    """获取网络上的节点（节点 ID）列表
    Returns:
    """
    # 请求网络类并在网络上搜索远程节点
    xbee_network = device.get_network()
    xbee_network.start_discovery_process()
    print("Discovering network", end='')
    while xbee_network.is_discovery_running():
        print(".", end='')
        time.sleep(0.5)
    print("done.")
    devices = xbee_network.get_devices();
    node_ids= []
    for dev in devices:
        print("Found {0} at {1}.".format(dev.get_node_id(), dev.get_64bit_addr()))
        node_ids.append(dev.get_node_id())
    if not node_ids:
        print("WARNING: No nodes found.")
    return node_ids
```

回想一下，我们现在需要一个方法来获取网络中的 XBee 节点，以便我们可以捕获它报告的数据。

```python
def get_remote_device():
    """从网络中获取远程节点
    Returns:
    """
    # 请求网络类并在网络上搜索远程节点
    xbee_network = device.get_network()
    remote_device = xbee_network.discover_device(REMOTE_NODE_ID)
    if remote_device is None:
        print("ERROR: Remote node id {0} not found.".format(REMOTE_NODE_ID))
        exit(1)
    remote_device.set_dest_address(device.get_64bit_addr())
    remote_device.set_io_configuration(ANALOG_LINE, IOMode.ADC)
    remote_device.set_io_sampling_rate(SAMPLING_RATE)
```

接下来，我们需要一个回调方法，在数据准备好时执行。在这种情况下，我们将在同一方法中形成`INSERT`查询，并调用`save_sample()`方法来执行它。

```python
def io_sample_callback(sample, remote, time):
    address = str(remote.get_64bit_addr())
    # 获取原始温度值
    raw_temp = sample.get_analog_value(ANALOG_LINE)
    # 计算供电电压
    volts = (sample.power_supply_value * (1200.0 / 1024.0)) / 1000.0
    # 将结果保存到表中
    short_addr = address[-4:]
    print("Reading from {0}: {1}, {2}.".format(short_addr, raw_temp, volts))
    # 获取摄氏度温度
    temp_c = (sample.get_analog_value(ANALOG_LINE) / 1023.0 * 1.25 - 0.5) * 100.0
    # 计算华氏度温度
    temp_f = ((temp_c * 9.0) / 5.0) + 32.0
    print("\tTemperature is {0:.2f}C. {1:.2f}F".format(temp_c, temp_f))
    query = (INSERT_SQL.format(short_addr, raw_temp, volts, temp_c, temp_f))
    save_sample(db_conn, query)
```

要使用`save_sample()`方法，我们将数据库连接实例和查询字符串传递给它。该方法创建一个游标，执行查询，然后检查结果。如果有结果，它将它们返回给调用者。完整的方法如下：

```python
def save_sample(conn, query_str):
    results = None
    cur = conn.cursor(
        cursor_class=mysql.connector.cursor.MySQLCursorBufferedRaw)
    try:
        res = cur.execute(query_str)
    except mysql.connector.Error as e:
        cur.close()
        raise Exception("查询失败。 " + e.__str__())
    try:
        results = cur.fetchall()
    except mysql.connector.errors.InterfaceError as e:
        if e.msg.lower() == "no result set to fetch from.":
            pass # This error means there were no results.
        else:    # otherwise, re-raise error
            raise e
    conn.commit()
    cur.close()
    return results
```

现在，你将使用与第 5 章项目相同的形式进入脚本的主体部分（一个无限循环^(⁹²)，并使用`break`异常退出）。但首先，你需要连接到数据库服务器（记住，当遇到函数声明时不会执行——只有当调用时才会执行）。你创建一个值字典，将其设置为前面显示的常量。这是一种你可以在任何 Python 脚本中使用的技巧，以避免传递大量参数。以下代码尝试连接到 MySQL 服务器，如果成功，则返回数据库连接器类的实例：

```
# 连接到数据库服务器
try:
parameters = {
'user': USER,
'host': HOST_OR_IP,
'port': PORT,
'passwd': PASSWD,
}
print("正在连接到 MySQL...", end='')
db_conn = mysql.connector.connect(**parameters)
print("完成。")
except mysql.connector.Error as e:
raise Exception("错误：无法连接到 MySQL 服务器！")
exit(1)
```

如果连接失败，你会抛出一个异常。如果发生这种情况，请务必检查你的常量是否具有正确的值，并尝试使用`mysql`客户端应用程序使用相同的参数连接到 MySQL 服务器。一旦你可以通过`mysql`客户端成功连接，再尝试运行脚本。

下一部分是无限循环，它也来自第 5 章的示例：

```
try:
# 读取并保存温度数据
print("欢迎使用将远程 TMP36 传感器数据存储到 MySQL 的示例！")
device.open()  # 打开设备类
# 获取网络上的节点
remote_node_ids = discover_nodes()
# 设置远程设备
for remote_id in remote_node_ids:
get_remote_device(remote_id)
# 为本地设备接收到的样本注册监听器
device.add_io_sample_received_callback(io_sample_callback)
while True:
pass
except KeyboardInterrupt:
if device is not None and device.is_open():
device.close()
```

一旦无限循环结束，你必须从服务器断开连接。以下代码执行此操作。在这种情况下，你忽略任何错误——你正在断开连接，并且你不在乎是否失败，因为脚本将停止：

```
# 从服务器断开连接
try:
db_conn.disconnect()
except:
pass
```

如果你认为这不是很多代码，你是对的。`Connector/Python`库使得在 Python 中使用 MySQL 非常容易。列表 10-8 显示了这个项目的完整代码。在尝试运行脚本之前，花点时间确保一切输入正确。

# 第二版 开始传感器网络
## RasPi XBee 远程存储数据聚合器

对于此脚本，我们从 XBee 协调器节点读取数据，每当从 XBee 传感器节点接收到数据时。我们还需要连接到数据库服务器，以便将结果保存到表中。

读取的数据来自网络中每个设备的单个样本（来自 XBee 传感器节点的温度和源电压），通过节点 ID。

```python
import serial
import time
from digi.xbee.devices import XBeeDevice
from digi.xbee.io import IOLine, IOMode
import mysql.connector

# MySQL 常量
USER = 'arduino_user'       # MySQL 用户 ID
PASSWD = 'secret'           # MySQL 密码
HOST_OR_IP = '192.168.42.8' # MySQL 服务器 IP 地址
PORT = 3306                 # MySQL 端口

# 查询字符串
INSERT_SQL = ("INSERT INTO house.temperature (address, raw_temp, voltage, celsius, fahrenheit) "
              "VALUES('{0}', {1}, {2}, {3}, {4})")

# Raspberry Pi 上的串行端口
SERIAL_PORT = "/dev/ttyS0"

# 连接到 Raspberry Pi 的 XBee 模块的波特率
BAUD_RATE = 9600

# 我们想要监控/请求数据的模拟引脚
ANALOG_LINE = IOLine.DIO3_AD3

# 采样率
SAMPLING_RATE = 15

# 获取 XBee 设备类的实例
device = XBeeDevice(SERIAL_PORT, BAUD_RATE)

# MySQL Connector/Python 代码的变量
db_conn = None

# 在数据库中保存样本
def save_sample(conn, query_str):
    results = None
    cur = conn.cursor(
        cursor_class=mysql.connector.cursor.MySQLCursorBufferedRaw)
    try:
        res = cur.execute(query_str)
    except mysql.connector.Error as e:
        cur.close()
        raise Exception("查询失败。 " + e.__str__())
    try:
        results = cur.fetchall()
    except mysql.connector.errors.InterfaceError as e:
        if e.msg.lower() == "no result set to fetch from.":
            pass # 这个错误表示没有结果。
        else:    # 否则，重新抛出错误
            raise e
    conn.commit()
    cur.close()
    return results

# 连接到网络并发现节点的函数
def discover_nodes():
    """获取网络上的节点列表（节点 ID）
    返回：
    """
    # 请求网络类并在网络中搜索远程节点
    xbee_network = device.get_network()
    xbee_network.start_discovery_process()
    print("正在发现网络", end='')
    while xbee_network.is_discovery_running():
        print(".", end='')
        time.sleep(0.5)
    print("完成。")
    devices = xbee_network.get_devices();
    node_ids= []
    for dev in devices:
        print("找到 {0} 在 {1}。".format(dev.get_node_id(), dev.get_64bit_addr()))
        node_ids.append(dev.get_node_id())
    if not node_ids:
        print("警告：未找到节点。")
    return node_ids

# 连接到网络并通过 ID 获取远程节点的函数
def get_remote_device(remote_id):
    """从网络中获取远程节点
    返回：
    """
    # 请求网络类并在网络中搜索远程节点
    xbee_network = device.get_network()
    remote_device = xbee_network.discover_device(remote_id)
    if remote_device is None:
        print("错误：未找到远程节点 ID {0}。".format(remote_id))
        exit(1)
    remote_device.set_dest_address(device.get_64bit_addr())
    remote_device.set_io_configuration(ANALOG_LINE, IOMode.ADC)
    remote_device.set_io_sampling_rate(SAMPLING_RATE)

# 从远程节点获取可用数据时的函数
def io_sample_callback(sample, remote, time):
    address = str(remote.get_64bit_addr())
    # 获取原始温度值
    raw_temp = sample.get_analog_value(ANALOG_LINE)
    # 计算供电电压
    volts = (sample.power_supply_value * (1200.0 / 1024.0)) / 1000.0
    # 在表中保存结果
    short_addr = address[-4:]
    print("从 {0} 读取：{1}，{2}。".format(short_addr, raw_temp, volts))
    # 获取摄氏度温度
    temp_c = (sample.get_analog_value(ANALOG_LINE) / 1023.0 * 1.25 - 0.5) * 100.0
    # 计算华氏度温度
    temp_f = ((temp_c * 9.0) / 5.0) + 32.0
    print("\t 温度是 {0:.2f}C。{1:.2f}F"。format(temp_c, temp_f))
    query = (INSERT_SQL.format(short_addr, raw_temp, volts, temp_c, temp_f))
    save_sample(db_conn, query)

# 连接到数据库服务器
try:
    parameters = {
        'user': USER,
        'host': HOST_OR_IP,
        'port': PORT,
        'passwd': PASSWD,
    }
    print("连接到 MySQL...", end='')
    db_conn = mysql.connector.connect(**parameters)
    print("完成。")
except mysql.connector.Error as e:
    raise Exception("错误：无法连接到 MySQL 服务器！")
    exit(1)

try:
    # 读取并保存温度数据
    print("欢迎使用将远程 TMP36 传感器数据存储到 MySQL 的示例！")
    device.open()  # 打开设备类
    # 获取网络上的节点
    remote_node_ids = discover_nodes()
    # 设置远程设备
    for remote_id in remote_node_ids:
        get_remote_device(remote_id)
    # 注册监听器以处理本地设备接收到的样本
    device.add_io_sample_received_callback(io_sample_callback)
    while True:
        pass
except KeyboardInterrupt:
    if device is not None and device.is_open():
        device.close()
# 从服务器断开连接
try:
    db_conn.disconnect()
except:
    pass
```

**Listing 10-8** Raspberry Pi 远程存储数据聚合器

### 测试项目

要测试项目，请确保您的 XBee 协调器节点已安装在 XBee 适配器中。在打开您的 XBee 传感器节点之前，请等待片刻。一旦所有节点都通电，您就可以开始了。输入以下命令以启动脚本：

```bash
$ python ./pi_xbee_mysql.py
```

如果您看到语法错误或异常，请务必修复它们并重新运行命令。如果脚本启动后没有任何操作，则表示它正在运行（或者至少没有错误）。请记住，代码正在等待从 XBee 传感器节点接收到的数据包（样本）。当节点开始发送数据时，您将看到类似于图 10-9 所示的输出。记住，您可以通过按`Ctrl+C`在任何时候停止脚本。

```
连接到 MySQL...完成。
欢迎使用将一组远程 TMP36 传感器数据存储到 MySQL 的示例！
发现网络...................................................................完成。
找到 TMP36_2 在 0013A20040A0D45C。
找到 TMP36_1 在 0013A2004192DB79。
找到 TMP36_3 在 0013A200409029DB。
从 D45C 读取：543，3.15。
温度为 16.35C。 61.43F
从 DB79 读取：539，3.82734375。
温度为 15.86C。 60.55F
从 29DB 读取：523，3.0796875。
温度为 13.91C。 57.03F
从 D45C 读取：544，3.15。
温度为 16.47C。 61.65F
从 DB79 读取：539，3.82734375。
温度为 15.86C。 60.55F
从 29DB 读取：523，3.0796875。
温度为 13.91C。 57.03F
从 D45C 读取：544，3.15。
温度为 16.47C。 61.65F
从 DB79 读取：540，3.82734375。
温度为 15.98C。 60.77F
从 29DB 读取：523，3.084375。
温度为 13.91C。 57.03F
列表 10-9
pi_xbee_mysql.py 的示例输出
```

要检查您的样本是否已保存到数据库中，请连接到服务器并执行以下查询：

```
> SELECT * FROM house.temperature;
+------------+-----+--------+--------+-----------+------------+
| sample_date | address | raw_temp | voltage | fahrenheit | celsius |
+------------+------+-------+--------+-----------+------------+
| 2020-03-23 14:41:24 | D45C | 543 | 3.15    | 61.4282 | 16.349  |
| 2020-03-23 14:41:31 | DB79 |539  | 3.82734 | 60.5484 | 15.8602 |
| 2020-03-23 14:41:34 | 29DB | 523 | 3.07969 | 57.0293 | 13.9052 |
| 2020-03-23 14:41:39 | D45C | 544 | 3.15    | 61.6481 | 16.4712 |
| 2020-03-23 14:41:46 | DB79 | 539 | 3.82734 | 60.5484 | 15.8602 |
| 2020-03-23 14:41:49 | 29DB | 523 | 3.07969 | 57.0293 | 13.9052 |
| 2020-03-23 14:41:54 | D45C | 544 | 3.15 | 61.6481 | 16.4712 |
| 2020-03-23 14:42:02 | DB79 | 540 | 3.82734 | 60.7683 | 15.9824 |
| 2020-03-23 14:42:04 | 29DB | 523 | 3.08437 | 57.0293 | 13.9052 |
| 2020-03-23 14:42:09 | D45C | 544 | 3.15 | 61.6481 | 16.4712 |
| 2020-03-23 14:42:17 | DB79 | 539 | 3.825 | 60.5484 | 15.8602 |
| 2020-03-23 14:42:18 | 29DB | 523 | 3.07969 | 57.0293 | 13.9052 |
+---------------+-------+------+------+-------+------+
```

您应该在结果集中看到多行，并将这些行与脚本输出匹配。一旦您已验证其工作正常，请为自己鼓掌：您现在已经掌握了使用 Arduino 和 Raspberry Pi 构建远程存储数据聚合节点的方法！

此外，您通过在每个项目中使用相同的 XBee 传感器节点，展示了 XBee 模块的通用性。花些时间，对脚本和数据库中存储的数据进行实验。

### 更多乐趣

这真是太有趣了，不是吗？您可能想知道您可以用这样一段扎实的 Python 代码做什么。好吧，有一些很酷的事情您可以尝试。

我可以提出的最大挑战是将此脚本稍作修改，以通过 ADC 模块从 TMP36 传感器获取数据。换句话说，将 Raspberry Pi 数据聚合节点改为直接将数据存储到数据库中的传感器节点。

除此之外，您可能还想将脚本改为守护进程，这样您就可以在后台运行它，同时还能使用 Raspberry Pi 做其他事情。

### 零件购物清单

本章的项目不需要任何必需的零件。表 10-3 显示了您可能需要完成项目的可选零件清单。其余的零件，如 XBee 模块和辅助硬件，包含在其他章节的购物清单中；这些在表 10-4 中显示。

**表 10-4 前几章重用的零件**

| 项目 | 供应商 | 估计成本美元 | 需要数量 |
| --- | --- | --- | --- |
| Arduino（任何支持屏蔽的） | 各种 | $25.00 以上 | 每个节点 1 个 |
| XBee 屏蔽 | [`www.sparkfun.com/products/12847`](http://www.sparkfun.com/products/12847) | $24.95 | 1 |
| TMP36 传感器 | [`www.sparkfun.com/products/10988`](http://www.sparkfun.com/products/10988) | $1.50 | 每个传感器节点 1 个 |
| [`www.adafruit.com/products/165`](http://www.adafruit.com/products/165) | | | |
| 0.10uF 电容器 | [`www.sparkfun.com/products/8375`](http://www.sparkfun.com/products/8375) | $0.25 | 每个传感器节点 1 个 |
| 面板（非迷你型） | [`www.sparkfun.com/products/9567`](http://www.sparkfun.com/products/9567) | $5.95 | 每个传感器节点 1 个 + 1 个用于 Raspberry Pi |
| 面板跳线 | [`www.sparkfun.com/products/8431`](http://www.sparkfun.com/products/8431) | $3.95 | 1 |
| XBee-ZB（ZB）系列 2 或 2.5 | [`www.sparkfun.com`](http://www.sparkfun.com) | $25.00 | 2–4（每个节点 1 个） |
| [`www.adafruit.com`](http://www.adafruit.com) | | | |
| Raspberry Pi Model 3B+或 4B 2GB 或 4GB | 大多数在线商店 | $35.00 以上 | 2 |
| HDMI 或 HDMI 到 DVI 线缆 | 大多数在线和零售商店 | 各种 | 1 |
| HDMI 或 DVI 显示器 | 大多数在线和零售商店 | 各种 | 1 |
| USB 键盘 | 大多数在线和零售商店 | 各种 | 1 |
| USB 电源 | 大多数在线和零售商店 | 各种 | 1 |
| USB A 到 micro-USB 公头 | 大多数在线和零售商店 | 各种 | 1 |
| SD 卡 2GB 或更大 | 大多数在线和零售商店 | 各种 | 1 |
| 剩余硬盘 | 任何 USB 硬盘（剩余或购买） | 各种 | 1 |
| Raspberry Pi Cobbler+ | [`www.adafruit.com/product/2029`](http://www.adafruit.com/product/2029) | $7.95 | 1 |
| 墙上适配器 9V（可选） | [`www.sparkfun.com/products/15314`](http://www.sparkfun.com/products/15314) | $5.95 | 每个节点 1 个 |

| 9V 电池夹（可选） | [`www.sparkfun.com/products/10512`](http://www.sparkfun.com/products/10512) | $2.95–3.95 | 每个节点 1 个 |

| [`www.adafruit.com/products/67`](http://www.adafruit.com/products/67) |

| XBee Explorer Regulated with headers^(⁹³) | [`www.sparkfun.com/products/11373`](http://www.sparkfun.com/products/11373) | $10.95 | 每个传感器节点 1 个 + 1 个用于 Raspberry Pi |

*您可以根据需要混合搭配，只要您有足够的电源为所有节点供电。*

表 10-3

需要的零件

| 项目 | 供应商 | 估计成本美元 | 需要数量 |

| --- | --- | --- | --- |

| 可堆叠的引脚套件 | [`www.sparkfun.com/products/11417`](http://www.sparkfun.com/products/11417) | $1.50–1.95 | 1* |

| [`www.adafruit.com/products/85`](http://www.adafruit.com/products/85) |

*可选，可能不需要。*

## 摘要

在本章中，您学习了如何构建数据聚合节点并将传感器节点连接到它们以构建无线传感器网络。您了解了如何使用本地存储来存储和显示通过 ZigBee（XBee）网络连接的传感器的数据，并且还发现了如何使用树莓派作为数据库服务器来存储和检索传感器数据。您甚至探索了如何使用 Arduino 和树莓派构建数据聚合节点。

在下一章中，我将介绍规划传感器网络以及更高级的传感器网络主题的考虑因素。我讨论了如何处理来自多个传感器的传感器数据，并让您更多地了解如何使用 MySQL 数据库生成数据报告和视图以进行分析。

脚注 1 2 3 4 5 6 7 8 9 10