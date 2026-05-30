# 9. MySQL 和 Arduino：终于联合在一起！

在前几章中，我讨论了您可以用来存储传感器数据的几种方法。其中一种方法是将数据存储在您网络上的数据库中。如果您还记得，这有几个优点，其中最显著的是，您不需要将您的传感器网络连接到互联网即可启用此功能。

如果您的传感器节点连接到 Raspberry Pi，这并不困难，但如果您的传感器节点连接到 Arduino，您该如何做呢？Arduino 可以是一个传感器节点，一个或多个传感器直接连接到 Arduino I/O 端口；或者 Arduino 可以是一个数据聚合器，通过 ZigBee 无线网络收集来自其他传感器节点的数据，就像您在第六章中看到的那样使用 XBee 模块。但您如何在不使用第三方应用程序或基于云的解决方案的情况下将数据插入 MySQL？

本章介绍了一种新的数据库连接器库，它使您能够将传感器数据从 Arduino 发送到 MySQL 数据库。

## 介绍 Connector/Arduino

恭喜！您已经进入了一个全新的 Arduino 项目世界。有了专门为 Arduino 制作的数据库连接器，您可以直接将 Arduino 项目连接到 MySQL 服务器，而无需使用中间计算机或基于 Web 的服务。

直接访问数据库服务器意味着您可以将项目获取的数据存储在数据库中。您还可以检查服务器上表中的值。该连接器允许您将您的传感器网络保持在您的设施内——它甚至可以从互联网或任何其他外部网络断开连接。

如果您已经使用了一些其他方法来存储 Arduino 的数据，例如将数据写入闪存（例如，安全数字卡）或 EEPROM 设备，您可以完全消除手动数据复制和提取方法。同样，如果您的项目是这样的，您不能或不想连接到互联网来保存您的数据，那么将数据写入本地数据库服务器也解决了这个问题。

将数据存储在数据库中不仅可以在以后进行分析，而且意味着您的项目可以向更复杂的应用程序提供数据。更好的是，如果您有使用大量数据量进行计算或查找的项目，您可以将数据存储在服务器上，并且只检索您用于计算或操作所需的数据——而无需在 Arduino 上占用大量内存。显然，这为 Arduino 项目开辟了一条全新的途径！

数据库连接器名为 `Connector/Arduino`。它在一个为 Arduino 平台构建的库中实现了与 MySQL 服务器通信的协议（称为数据库连接器）。从现在起，当讨论一般概念和功能时，我指的是 `Connector/Arduino`，而当讨论实际的源代码时，我指的是 `Connector/Arduino` 库、连接器或简单地库。

编写用于使用库的草图（程序）允许您编码 SQL 语句以插入数据，并运行小型查询以从数据库中返回数据（例如，使用查找表）。

您可能想知道具有有限内存和处理能力的微控制器如何可能支持将数据插入 MySQL 服务器的代码。您可以这样做，因为与 MySQL 服务器通信的协议不仅众所周知且文档齐全，而且专门设计为轻量级。这是使 MySQL 对嵌入式开发者具有吸引力的细节之一。

为了与 MySQL 通信，Arduino 必须通过网络连接到 MySQL 服务器。为此，Arduino 必须使用以太网或 WiFi 盾，并连接到可以连接到数据库服务器的网络或子网（您甚至可以通过互联网连接）。该库与大多数新的 Arduino 以太网、WiFi 和兼容克隆盾兼容，这些盾支持标准的以太网库。

> **注意**
> 如果您使用的是与 Arduino 不完全兼容的 WiFi 或以太网盾或模块，您在使用连接器时可能会遇到问题。请确保您选择使用 Arduino 标准以太网类集的盾和模块。如果它们附带自己的库，那么它们可能不与 `Connector/Arduino` 兼容，或者最坏的情况是，您可能需要修改连接器代码才能使用它。

### 硬件要求

`Connector/Arduino` 需要 Arduino 或 Arduino 克隆板，至少拥有 32KB 的内存。如果你使用的是较旧的 Arduino，如 Duemilanove，请确保你使用的是使用 ATmega328P 处理器的版本。图 9-1 和 9-2 展示了两种最常见的 Arduino 板。

![../images/313992_2_En_9_Chapter/313992_2_En_9_Fig2_HTML.jpg](img/313992_2_En_9_Fig2_HTML.jpg)

图 9-2 Arduino Leonardo（由 arduino.cc 提供）

![../images/313992_2_En_9_Chapter/313992_2_En_9_Fig1_HTML.jpg](img/313992_2_En_9_Fig1_HTML.jpg)

图 9-1 Arduino Uno（由 arduino.cc 提供）

请注意，与 Uno 相比，Leonardo 的引脚有所不同。你可能看不到板上的细微差别，但 Leonardo 内置了 USB 通信功能，这使得可以使用鼠标和键盘，另外四个数字引脚，六个额外的模拟引脚，以及一个额外的脉冲宽度调制（PWM）引脚。有关差异和新功能的信息，请参阅 [`www.arduino.cc/en/Guide/ArduinoLeonardoMicro?from=Guide.ArduinoLeonardo`](http://www.arduino.cc/en/Guide/ArduinoLeonardoMicro%253Ffrom%253DGuide.ArduinoLeonardo)。

`Connector/Arduino` 还需要 Arduino 以太网或 WiFi 屏蔽或等效设备。这是因为库引用了为以太网屏蔽编写的以太网库。如果你有其他形式的以太网屏蔽或如果你使用的以太网屏蔽需要不同的库，你必须对库进行轻微修改才能使用它。你将在后面的部分看到这一点。图 9-3 展示了 Arduino 以太网屏蔽 2，图 9-4 展示了 Arduino WiFi 屏蔽。

> **注意**
> 虽然 WiFi 屏蔽在 Arduino 网站上被列为已停售，但你仍然可以在大多数在线零售商网站上找到它们。还有各种 Arduino 克隆 WiFi 屏蔽可以使用。请确保找到与 Arduino 以太网库兼容的屏蔽。

![../images/313992_2_En_9_Chapter/313992_2_En_9_Fig4_HTML.jpg](img/313992_2_En_9_Fig4_HTML.jpg)

图 9-4 Arduino WiFi 101 屏蔽（由 arduino.cc 提供）

![../images/313992_2_En_9_Chapter/313992_2_En_9_Fig3_HTML.jpg](img/313992_2_En_9_Fig3_HTML.jpg)

图 9-3 Arduino 以太网屏蔽 2（由 arduino.cc 提供）

关于 Arduino Due 呢？

该连接器已测试并可与 Due 和类似克隆板一起使用。如果你有 Due，你可以使用 Arduino 以太网屏蔽^(⁷²)与连接器一起使用。

### 关于内存？

`Connector/Arduino` 作为 Arduino 库实现。尽管协议轻量级，但库确实消耗了一些内存。实际上，库需要大约 28KB 的闪存来加载。因此，它需要 32KB 闪存的 ATmega328 或类似（或更高）处理器。

这看起来可能没有多少空间来编程你的传感器节点，但事实上，对于大多数传感器来说，你真的不需要那么多。如果你需要，你总是可以升级到具有更多内存的新 Arduino。例如，最新的 Arduino，Due，有 512KB 的内存用于程序代码。基于这一点，28KB 的开销微不足道。

### 安装 MySQL Connector/Arduino

要开始使用库，你只需像在其他项目中做的那样从 Arduino IDE 安装它。回想一下，我们需要打开一个新的草图，然后选择 `Sketch` ➤ `Include Library` ➤ `Manage Libraries…`，当对话框打开时，在搜索框中输入 `MySQL`。然后，通过点击 *Install* 按钮安装 MySQL Connector/Arduino，如图 9-5 所示。

该库是开源的，许可为 GPLv2，由 Oracle 公司拥有。因此，你打算共享的任何对库的修改都必须符合 GPLv2 许可证。尽管它不是 Oracle 或 MySQL 的官方支持产品，但你可以在 GPLv2 许可下使用该库。

![../images/313992_2_En_9_Chapter/313992_2_En_9_Fig5_HTML.jpg](img/313992_2_En_9_Fig5_HTML.jpg)

图 9-5 安装 MySQL Connector/Arduino

MySQL 的数据库连接器

MySQL 有许多数据库连接器。Oracle 为包括以下在内的各种语言提供了一系列数据库连接器。你可以在 [`dev.mysql.com/downloads/connector/`](http://dev.mysql.com/downloads/connector/) 找到连接器。

*   `Connector/ODBC`：标准 ODBC 兼容
*   `Connector/Net`：Windows .Net 平台
*   `Connector/J`：Java 应用程序


*   `Connector/Python`：Python 应用程序

*   `Connector/C++`：标准化的 C++ 应用程序

*   `Connector/Node.js`：JavaScript 应用程序

*   `MySQL 原生 PHP 驱动程序` (`mysqlnd`)：PHP 连接器

正如你所见，几乎有适用于你可能会遇到的任何编程语言的连接器——现在甚至还有一个适用于 Arduino 的！

现在你已经安装了 `Connector/Arduino` 库，你就可以开始编写数据库启用草图了！在你深入研究库源代码之前，让我们首先检查一下使用库的一些限制。

### 限制

鉴于目标平台——一个内存有限的微控制器——在 Arduino 平台上使用复杂库存在一些限制。关于 `Connector/Arduino`，你应该知道的第一件事是它不是一个小的库：它可能会消耗大量内存。尽管该库使用动态内存以将内存使用量保持在最低，但所需的内存量取决于你如何使用连接器。

更具体地说，你需要限制创建的字符串常量的数量。如果你正在发出简单的数据插入命令（`INSERT INTO`），计算这个值的一个简单方法是连接器使用的内存略多于你所有字符串长度的总和。如果你正在查询服务器以获取数据，连接器使用的内存略多于返回数据行的累积大小。

如果你正在使用具有大量内存的最新 Arduino Due 或类似板，这可能不是问题。但还有其他考虑因素。以下是一些已知的 `Connector/Arduino` 限制：

*   查询字符串（SQL 语句）必须适合内存。这是因为该类使用内部缓冲区来构建发送到服务器的数据包。建议将长字符串存储在程序内存中，使用 `PROGMEM`（参见 `cmd_query_P`）。有关更多信息，请参阅 [`www.arduino.cc/reference/en/language/variables/utilities/progmem/`](http://www.arduino.cc/reference/en/language/variables/utilities/progmem/)。

*   结果集逐行逐字段读取。

*   结果集中一行的大小总和必须适合内存。

*   服务器错误响应立即处理。连接器将错误代码和消息打印到串行监视器。

现在你已经了解了连接器在高级上的工作原理，所需的硬件，以及如何下载和安装连接器，让我们深入了解如何使用连接器编写将数据插入 MySQL 服务器的草图。

还有一个其他限制需要提及。连接器是为支持 Oracle 公司当前和最近发布的 MySQL 版本而编写的。还有其他由其他供应商维护的变体，但其中大多数都进行了某些修改，引入了细微的不兼容性。例如，至少有一个变体已知会导致与连接器一起工作时出现问题。⁷³ 如果你使用连接器与 MySQL 服务器一起遇到奇怪的错误或问题，请确保你正在使用 Oracle 分发的服务器二进制文件。切换到 MySQL 的“基本”或“原始”源可以解决许多小问题和兼容性问题。

提示

如果您想了解有关连接器的最新信息，包括即将发布的版本或如果您需要帮助解决连接器的问题，请访问连接器的 GitHub 存储库 [`github.com/ChuckBell/MySQL_Connector_Arduino/wiki`](https://github.com/ChuckBell/MySQL_Connector_Arduino/wiki)。

关于 ESP8266？

由于小型且价格合理的 ESP 微控制器和 WiFi 模块的流行，你可能会在规划传感器网络时遇到这些模块。使用它们是完全可以的，因为它们可以使用 Arduino IDE 进行编程。然而，你应该小心并阅读连接器的文档，因为它需要对你脚本的一些小修改才能与 ESP 模块一起使用。甚至还有一个示例草图，你可以查看以获取灵感。

## 构建启用 Connector/Arduino 的草图

让我们从一个简单的草图开始，该草图旨在将单行插入 MySQL 表中的表。你正在创建一个“hello, world!”草图（但保存在数据库表中）。所有数据库启用草图都共享相同的共同构建块。这包括设置要使用的数据库，创建一个包含特定包含文件的草图，连接到数据库服务器，并执行查询。本节将介绍创建和执行数据库启用草图所需的基本步骤。

### 数据库设置

你需要的第一件事是一个数据库服务器！如果你更喜欢限制未知因素（在实验嵌入式系统时始终是一个好习惯），你可以使用你的台式机或笔记本电脑。我使用了一台运行 MySQL 的笔记本电脑来保持示例简单。然而，如果你在上一章中构建了 Raspberry Pi MySQL 数据库服务器，请随意使用你闪亮的新 Raspberry Pi 数据库服务器。

我还通过仅使用 `setup()` 方法连接到 MySQL 服务器并发出查询来简化示例。这样做的好处是 `setup()` 方法只调用一次。如果你想看到发出多个 `INSERT` 语句时会发生什么，请随意将 `INSERT` 语句移动到 `loop()` 方法中。务必包括 `delay()` 调用，以便让库有足够的时间执行和协商协议。尝试在太短的时间内发出太多查询可能会导致奇怪的错误或丢失行。

你首先创建一个数据库和一个用于存储数据的表。对于这个实验，你创建了一个简单的表，包含两个列：一个文本列（`char`）用于存储消息，一个 `TIMESTAMP` 列用于记录保存行的日期和时间。我发现 `TIMESTAMP` 数据类型是存储传感器数据的绝佳选择。你很少不想知道样本是在何时采集的！最好的是，MySQL 使使用它变得非常简单。事实上，你甚至不需要向服务器传递一个标记 `NULL` 值，因为它会生成并存储当前的时戳。⁷⁴

列表 9-1 显示了创建数据库和表以及手动将行插入表的手动 MySQL 客户端（命名为 `mysql`）会话。草图将执行一个类似的 `INSERT` 语句。通过发出 `SELECT` 命令，你可以看到每次表被更新。

注意

我在本章的示例中使用了 MySQL Shell，但如果你更喜欢，你也可以使用较旧的 `mysql` 客户端。

```
> mysqlsh --sql --uri root@localhost:33060
MySQL Shell 8.0.19
版权所有 (c) 2016, 2019, Oracle 和/或其附属公司。保留所有权利。
Oracle 是 Oracle 公司及其附属公司的注册商标。
其他名称可能是各自所有者的商标。
输入'\help'或'\?'获取帮助；输入'\quit'退出。
连接到'root@localhost:33060'
获取自动完成模式下的模式名称... 按下^C 停止。
您的 MySQL 连接 ID 为 18（X 协议）
服务器版本：8.0.19 MySQL Community Server - GPL
未选择默认模式；输入\use 设置一个。
> CREATE DATABASE test_arduino;
查询正常，1 行受影响（0.0190 秒）
> USE test_arduino;
默认模式设置为`test_arduino`。
获取`test_arduino`中的表和列名称以进行自动完成... 按下^C 停止。
> CREATE TABLE hello (source char(20), event_date timestamp DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP);
查询正常，0 行受影响（0.0503 秒）
> CREATE USER 'arduino_user'@'%' IDENTIFIED WITH mysql_native_password BY 'secret';
查询正常，0 行受影响（0.0126 秒）
> GRANT ALL ON *.* to 'arduino_user'@'%';
查询正常，0 行受影响（0.0108 秒）
> INSERT INTO hello (source) VALUES ('From Laptop');
查询正常，1 行受影响（0.0080 秒）
> SELECT * FROM hello;
+-------------+---------------------+
| source      | event_date          |
+-------------+---------------------+
| From Laptop | 2020-03-04 13:24:14 |
+-------------+---------------------+
列表 9-1
创建测试数据库
```

注意这里我创建了数据库以及用于访问该数据库的用户。你可能注意到了 `CREATE USER` 命令中的一个新短语。`IDENTIFIED WITH mysql_native_password` 子句告诉 MySQL 使用本地密码插件而不是较新的 `sha256_password` 插件。如果你有较旧的 MySQL 服务器版本（5.7 及之前），你不需要这个子句，因为它可能会生成错误。

提示

确保在您的 MySQL 服务器上启用 `mysql_native_password` 插件，如果您遇到连接问题或当您创建用户并希望从 Arduino 连接时，请使用前面的语句。


注意，我还创建了一个简单的表，其中包含时间戳列，用于记录事件的日期和时间。这是一个非常简单的例子，但您可以使用这些技术来帮助使您的数据库更容易使用。也就是说，您不必计算行的日期和时间——只需插入数据，让数据库处理即可。酷。

## 为存储传感器数据设计表格

在设计您的传感器网络表格时，请务必仔细选择正确的数据类型和长度（如果适用）。几个月后得知您辛苦构建的传感器网络的数据被截断，这是由于选择了错误的数据类型，这将是悲剧。同样，如果您在保存数据时遇到传感器节点或聚合节点失败的问题，请检查您的字符和其他字段的长度，以确保您没有超出分配的大小（长度）。

### 设置 Arduino

对于这个示例，您需要一台 Arduino 或兼容的克隆版和一块 Arduino 以太网盾。以太网盾有多种形式，但我更喜欢 Arduino 品牌的盾牌，因为它们通常更可靠。

#### 购买者注意：检查兼容性

大多数被称为“兼容盾牌”的 Arduino 克隆版都是安全的，但您应该始终检查。我曾经没有这样做，以为我找到了一个以太网盾牌的绝佳交易，它“100%兼容”，结果发现它有一个令人烦恼的缺陷，需要我移除盾牌才能上传草图。虽然盾牌可以工作，我也经常使用它，但它**并不**100%兼容。

我喜欢将 Arduino 安装在平台上，以便更容易处理，并减少我意外将其放在导电表面或物体上的可能性——或者，也许更糟的是，它可能会意外刮伤我的桌子！现在，请将以太网盾安装到 Arduino 上。确保所有引脚都已就位。图 9-6 显示了安装在平台上的 Arduino 和以太网盾，附近还有一个方便的小面包板^(⁷⁵)。

![../images/313992_2_En_9_Chapter/313992_2_En_9_Fig6_HTML.jpg](img/313992_2_En_9_Fig6_HTML.jpg)

图 9-6

带有以太网盾的 Arduino

### 开始新的草图

现在是时候开始编写您的草图了。打开您的 Arduino 环境，创建一个名为`hello_mysql.ino`的新草图。以下各节详细介绍了典型 MySQL 数据库启用草图的各个部分。您从所需的包含文件开始。

#### 包含文件

要使用 Connector/Arduino 库，请记住它需要一个以太网盾和因此需要以太网库。我们还需要包含用于建立连接和发出查询的连接器头文件。以下显示了您需要包含的所有库头文件，以最低限度地实现 MySQL 数据库启用草图。现在就输入这些：

```
#include 
#include 
#include 
```

注意

对于本书中的示例，不需要包含`Ethernet.h`头文件，但如果您遇到编译错误，包含它是可以的。

#### 预设

在设置包含文件后，您接下来必须做一些初步声明。这些包括对以太网库和 Connector/Arduino 的声明。

以太网库要求您设置一个 MAC 地址和服务器 IP 地址。MAC 地址是一串十六进制数字，不需要特别指定，但应在您的网络中的机器之间是唯一的。它使用动态主机控制协议（DHCP）来获取 IP 地址、DNS 和网关信息。服务器 IP 地址使用`IPAddress`类定义（它将值存储为四个整数的数组，正如您所期望的）。

另一方面，以太网类还允许您为 Arduino 提供一个 IP 地址。如果您为 Arduino 分配了一个 IP 地址，它必须对于连接的网络段是唯一的。请确保使用 IP 扫描仪确保您选择的 IP 地址尚未被使用。

以下显示了这些语句在 10.0.1.X 网络上的节点中的样子：

```
byte mac_addr[] = { 0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED };
IPAddress server_addr(10,0,1,35);  // MySQL *服务器*的 IP 地址在这里
```

接下来，您需要为 Connector/Arduino 设置一些变量。您需要定义对库的引用以及用于草图中的数据的字符串。至少包括一个用于用户 ID 的字符串，另一个用于密码，以及一个用于查询的字符串。最后一个字符串是可选的，因为您可以直接在查询调用中使用文本字符串，但将查询语句作为字符串是一种良好的做法。这也是制作可重复使用的参数化查询的最佳方式。

以下是需要完成草图声明的示例语句：

```
EthernetClient client;
MySQL_Connection conn((Client *)&client);
char user[] = "arduino_user";      // MySQL 用户登录用户名
char password[] = "secret";        // MySQL 用户登录密码
char INSERT_SQL[] = "INSERT INTO test_arduino.hello (source) VALUES ('Hello from Arduino!')";
```

注意`INSERT`语句。您包含一个字符串来指示您正在从 Arduino 运行查询。

#### 连接到 MySQL 服务器

初步工作已经完成；让我们开始编写一些代码！接下来，你将修改 `setup()` 方法。这是放置连接到 MySQL 服务器代码的地方。回想一下，这个方法在每次 Arduino 启动时只被调用一次。列表 9-2 展示了所需的代码。

```
void setup() {
Serial.begin(115200);
while (!Serial); // 等待串行端口连接
Ethernet.begin(mac_addr);
Serial.println("连接中...");
if (conn.connect(server_addr, 3306, user, password)) {
delay(1000);
// 在此处插入查询 //
}
else
Serial.println("连接失败。");
}
列表 9-2
Setup() 方法
```

代码从调用 `Ethernet` 库以初始化网络连接开始。回想一下，当你使用 `Ethernet.begin()` 方法，并且只传递如示例中所示的 MAC 地址时，它会导致 `Ethernet` 库使用 DHCP 获取 IP 地址。如果你想手动分配 IP 地址，请参阅 `Ethernet.begin()` 方法文档在 [`http://arduino.cc/en/Reference/EthernetBegin`](http://arduino.cc/en/Reference/EthernetBegin)。

接下来是调用串行监视器。虽然不是完全必要的，但包含它是好主意，这样你可以看到 Connector/Arduino 编写的消息。如果你在连接或运行查询时遇到问题，请确保使用串行监视器，这样你可以看到库发送的消息。

现在是一个调用 `delay()` 方法的例子。你发出这个一秒的等待是为了确保你有时间启动串行监视器，不会错过调试语句。如果你需要更多时间来启动串行监视器，可以自由地尝试更改此值。

在延迟之后，你将一条语句打印到串行监视器，以表明你正在尝试连接到服务器。连接到服务器是通过我们之前创建的 Connector/Arduino 类的单个调用完成的，该方法的名称为 `connect()`。你传递 MySQL 数据库服务器的 IP 地址、服务器监听的端口以及用户名和密码。如果这个调用成功，代码将跳转到下一个 `delay()` 方法调用。

这个延迟是为了在发出额外的 MySQL 命令之前减慢执行速度。就像之前的延迟一样，根据你的硬件和网络延迟，你可能不需要这个延迟。如果你强烈反对使用延迟以避免延迟问题，你应该进行实验。另一方面，如果连接失败，代码将跳转到打印语句，告诉你连接已失败。

注意注释行，`// 在此处插入查询 //`。这是我们放置示例查询的地方，这样 Arduino 就会向 MySQL 发送一次数据。如果我们将其放置在 `loop()` 方法中，它将多次发送数据，而对于这个示例，这不是我们想要的。

#### 运行查询

现在，是时候运行查询了。将此代码放置在成功连接后执行的分支中。列表 9-3 展示了我们将使用的运行 `INSERT` 查询的代码部分。花点时间阅读一下。注意我们创建了一个新的 `MySQL_Cursor` 类实例，执行查询，然后检查结果是否有错误（false 表示失败）。最后，我们简单地删除实例，因为我们不再需要它。

```
Serial.print("记录问候消息...");
// 初始化查询类实例
MySQL_Cursor *cur_mem = new MySQL_Cursor(&conn);
// 执行查询
int res = cur_mem->execute(INSERT_SQL);
if (!res) {
Serial.println("查询失败。");
} else {
Serial.println("Ok。");
}
// 注意：由于没有结果，我们不需要读取任何数据
// 删除游标也释放了使用的内存
delete cur_mem;
列表 9-3
连接和运行查询
```

注意，你只需调用一个名为 `cur_mem->execute()` 的方法，并将你之前定义的查询传递给它。是的，就这么简单！

最后，对于这个示例，`loop()` 方法是空的，因为我们没有在启动时做任何比一个查询更多的事情。

```
void loop() {
}
```

#### 最后一件事…

到这一点，你已经拥有了设置和运行带有连接器的基本草图所需的一切。然而，在开发你的草图时，你可能需要考虑两件事。首先，你应该启用调试模式，这样在出现错误时你可以看到更多信息。其次，如果你计划执行 `SELECT` 查询，启用选择代码。这两个模式默认都是关闭的，以节省一些字节，通过禁用代码的一部分。

例如，许多发送到串行监视器的调试打印语句会占用比你想象中更多的空间。同样，处理来自服务器的 `SELECT` 查询数据的代码会占用一些空间。当与像 Arduino 这样的小型设备一起工作时，有时节省一些字节可以使草图稳定并成功。

要打开调试模式，导航到你的 Arduino 库目录下的 `MySQL_Packet.h` 文件，位于 `MySQL_Connector_Arduino/src` 文件夹中。在版本行之后立即添加以下行代码（以粗体显示）。这将启用在出现错误时打印额外的诊断数据。

```
#define MYSQL_OK_PACKET     0x00
#define MYSQL_EOF_PACKET    0xfe
#define MYSQL_ERROR_PACKET  0xff
#define MYSQL_VERSION_STR   "1.2.0"
#define DEBUG
```

提示

在开始新的草图时，始终启用调试模式。一旦正确工作，你可以稍后删除它。

要启用选择模式，在版本行之后添加以下行代码（以粗体显示）。这将启用支持 `SELECT` 查询的代码部分。

```
#define MYSQL_OK_PACKET     0x00
#define MYSQL_EOF_PACKET    0xfe
#define MYSQL_ERROR_PACKET  0xff
#define MYSQL_VERSION_STR   "1.2.0"
#define WITH_SELECT
```

### 测试草图

你现在已经拥有了完成草图所需的所有代码，除了 `loop()` 方法。在这种情况下，你将其设为一个空方法，因为你没有进行任何重复的操作。列表 9-4 展示了完成的草图。

提示

如果你在连接器工作方面遇到问题，请参阅“连接器/Arduino 故障排除”部分，然后返回此项目。

```
/**
* 第二版传感器网络
* 示例：你好，MySQL！
*
* 此代码模块演示了如何创建一个简单的数据库启用草图。
*
* 查尔斯·贝尔博士 2020
*/
#include 
#include 
byte mac_addr[] = { 0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED };
IPAddress server_addr(10,0,1,35);  // MySQL *服务器*的 IP 地址在这里
char user[] = "arduino_user";      // MySQL 用户登录用户名
char password[] = "secret";        // MySQL 用户登录密码
// 示例查询
char INSERT_SQL[] = "INSERT INTO test_arduino.hello (source) VALUES ('Hello, Arduino!')";
EthernetClient client;
MySQL_Connection conn((Client *)&client);
void setup() {
Serial.begin(115200);
while (!Serial); // 等待串行端口连接
Ethernet.begin(mac_addr);
Serial.print("我的本地 IP 是: ");
Serial.println(Ethernet.localIP());
Serial.println("连接中...");
if (conn.connect(server_addr, 3306, user, password)) {
delay(1000);
Serial.print("记录问候消息...");
// 初始化查询类实例
MySQL_Cursor *cur_mem = new MySQL_Cursor(&conn);
// 执行查询
int res = cur_mem->execute(INSERT_SQL);
if (!res) {
Serial.println("查询失败。");
} else {
Serial.println("Ok。");
}
// 注意：由于没有结果，我们不需要读取任何数据
// 删除游标也释放了使用的内存
delete cur_mem;
}
else
Serial.println("连接失败。");
}
void loop() {
}
列表 9-4
“你好，MySQL！”草图
```

在你按下按钮编译和上传草图之前，让我们讨论一下可能发生的几个错误。如果你有错误的 IP 地址或错误的 MySQL 服务器的 `用户名` 和 `密码`，你可能会在串行监视器中看到连接失败，如下所示。注意这里告诉我们应该查找什么；用户 ID 和密码不正确。

```
我的本地 IP 是: 192.168.42.12
连接中...
...尝试...
错误：84 = 对用户 'arduino_user'@'192.168.42.12' 的访问被拒绝（使用密码：是）。
连接失败。
```

如果你的 Arduino 连接到 MySQL 服务器，但查询失败，你会在串行监视器中看到如下错误。注意它告诉我们应该查找什么；表名错误（不存在）。

```
我的本地 IP 是: 192.168.42.12
连接中...
...尝试...
连接到服务器版本：8.0.18
记录问候消息...错误：60 = 表 'test_arduino.hello_arduino' 不存在。
查询失败。
```

请务必仔细检查源代码和 MySQL 服务器的 IP 地址以及选择的用户名和密码。如果你仍然遇到连接问题，请参阅“连接器/Arduino 故障排除”部分，以检查确保 MySQL 服务器配置正确。

一旦你检查了服务器安装和草图中的信息，请编译并上传草图到 Arduino。然后启动串行监视器并观察连接到 MySQL 服务器的过程。以下显示了代码的完成和成功执行：

```
我的本地 IP 是: 192.168.42.12
连接中...
...尝试...
连接到服务器版本：8.0.18
记录问候消息...Ok.
```

哇，就这样吗？不是很吸引人，对吧？如果你在串行监视器中看到如前面所示的状态，请放心，Arduino 已经连接到并向 MySQL 服务器发出了查询。要检查，只需回到 `mysql` 客户端或 MySQL shell 并执行一个 `SELECT` 查询。但首先，运行草图几次以在表中发出多个插入。

你可以通过两种方式做到这一点。

首先，你可以按下 Arduino 上的 *RESET* 按钮。如果你保持串行监视器运行，Arduino 将按顺序显示消息，如下所示。第二种方法是再次上传草图。在这种情况下，串行监视器会关闭，你必须重新打开它。这种方法的优势在于你可以每次更改查询语句，从而将不同的行插入到数据库中。现在就试试吧，并检查你的数据库以查看更改。

```
我的本地 IP 是: 192.168.42.12
连接中...
...尝试...
连接到服务器版本：8.0.18
记录问候消息...Ok.
我的本地 IP 是: 192.168.42.12
连接中...
...尝试...
连接到服务器版本：8.0.18
记录问候消息...Ok.
我的本地 IP 是: 192.168.42.12
连接中...
...尝试...
连接到服务器版本：8.0.18
记录问候消息...Ok.
```

让我们检查测试运行的输出结果。为此，你使用 `mysql` 客户端连接到数据库服务器并发出一个 `SELECT` 查询。列表 9-5 展示了示例中的三次运行的输出结果。注意每次运行的不同的时间戳。正如你所看到的，我运行了一次，然后等待了几分钟再次运行，然后立即再次运行（我在 Arduino 以太网盾上使用了 *RESET* 按钮）。非常酷，不是吗？

```
$ mysqlsh --uri root@localhost:33060 --sql
MySQL Shell 8.0.18
版权（c）2016，2019，Oracle 及其附属公司。保留所有权利。
Oracle 是 Oracle 公司及其附属公司的注册商标。
其他名称可能是其各自所有者的商标。
输入 '\help' 或 '\?' 获取帮助；输入 '\quit' 退出。
创建到 'root@localhost:33060' 的会话
获取自动完成模式下的模式名称...按^C 停止。
你的 MySQL 连接 ID 是 37（X 协议）
服务器版本：8.0.18 MySQL Community Server - GPL
未选择默认模式；输入 \use  设置一个。
MySQL localhost:33060+ ssl SQL > SELECT * FROM test_arduino.hello;
+-----------------+---------------------+
| source          | event_date          |
+-----------------+---------------------+
| From Laptop     | 2020-03-10 14:21:21 |
| Hello, Arduino! | 2020-03-10 14:48:11 |
| Hello, Arduino! | 2020-03-10 14:54:24 |
| Hello, Arduino! | 2020-03-10 14:54:41 |
| Hello, Arduino! | 2020-03-10 14:54:56 |
+-----------------+---------------------+
5 rows in set (0.0003 sec)
列表 9-5
验证连接
```

### 关于以太网盾 2

如果你计划使用以太网盾 2，你不需要做任何更改。连接器和示例草图将无需修改即可工作。

### 关于 WiFi 盾牌？

如果您计划使用 WiFi 盾牌，您需要对连接器进行一些小的修改，以启用 WiFi 特定的代码。^(⁷⁶) 修改连接器代码非常简单。打开`MySQL_Packet.h`文件，并添加以下代码行，替换（或注释掉）`#include <Ethernet.h>`行：

```
#ifdef ARDUINO_ARCH_ESP32
#include 
#elif ARDUINO_ARCH_ESP8266
#include 
#else
#include 
//    #include 
#endif
```

您需要使用可用的 WiFi 连接机制之一，并注释掉`Ethernet.begin()`调用。以下是一个修改后的`setup()`方法的示例：

```
// WiFi 卡示例
char ssid[] = "my_lonely_ssid";
char pass[] = "horse_with_silly_name";
Connector my_conn;        // Connector/Arduino 参考
void setup() {
Serial.begin(115200);
while (!Serial);        // 等待串行端口连接。仅限 Leonardo
// WiFi 部分
int status = WiFi.begin(ssid, pass);
// 如果未连接，则停止：
if ( status != WL_CONNECTED) {
Serial.println("无法获取 WiFi 连接！");
while(true);
}
// 如果已连接，则打印出有关连接的信息：
else {
Serial.println("已连接到网络");
IPAddress ip = WiFi.localIP();
Serial.print("我的 IP 地址是：");
Serial.println(ip);
}
...
```

有关如何使用连接方法将 WiFi 盾牌连接到接入点的更多示例，请参阅[`http://arduino.cc/en/Guide/ArduinoWiFiShield`](http://arduino.cc/en/Guide/ArduinoWiFiShield)。

如果您计划将 WiFi 盾牌与比 Arduino Uno Rev3 更旧的 Arduino 一起使用，您需要在 IOREF 引脚上使用一个跳线，如图所示（由 arduino.cc 提供），以使 WiFi 盾牌正常工作。WiFi 盾牌页面有此信息以及大量其他非常重要的信息，用于在项目中使用 WiFi 盾牌。

### 关于 WiFi 101 盾牌？

较新的 WiFi 101 盾牌也可以使用。您必须像 WiFi 盾牌一样修改`MySQL_Packet.h`文件，如下所示：

```
#ifdef ARDUINO_ARCH_ESP32
#include 
#elif ARDUINO_ARCH_ESP8266
#include 
#else
#include 
//    #include 
#endif
```

提示

如果您的板具有 WiFi 功能，请确保检查它所需的 WiFi 库，并相应地更改连接器。

## 连接器/Arduino 故障排除

按照描述设置和使用连接器/Arduino 通常会导致成功。然而，有时设置并不完全正确，本章中的示例也无法正常工作。许多问题可以归因于您选择的 Arduino 硬件、网络环境设置，甚至 MySQL 服务器配置。

例如，如果您的 Arduino 硬件不是官方 Arduino 产品，如果它比书中使用的示例更新，或者如果您的以太网盾牌是克隆或其他非有线网络盾牌，您可能会遇到问题，无法使所有内容正常工作。

如果这种情况发生在您身上，不要放弃！^(⁷⁷) 本节旨在为您提供有关如何确定您的硬件、软件、网络和操作系统可能阻止连接器工作的提示和技术。

而不是包含所有情况下所需的所有程序的详尽描述，^(⁷⁸) 我提供了一个您可以用来诊断和解决问题的分类法。有几个问题区域类别。我将依次讨论这些类别：

*   MySQL 服务器配置

*   MySQL 用户账户问题

*   网络配置

*   连接器安装

*   其他

以下各节解释了问题，并提出了原因和解决方案。可能有一个或多个这些问题导致您的草图失败。使用本节的最佳方法是从头到尾阅读它，并在过程中检查您的系统。每个部分都建立在前一个部分的基础上，确保以有序的方式解决所有可能的问题。我相信您可以使用这种方法使您的草图工作。

提示

Arduino 网站有一个非常好的故障排除部分，用于一般的 Arduino 帮助。您应在此部分建议的基础上查阅此页面。请参阅[`http://arduino.cc/en/Guide/troubleshooting`](http://arduino.cc/en/Guide/troubleshooting)。

### MySQL 服务器配置

可能导致您的 MySQL 草图失败或无法正常工作的最常见问题之一与 MySQL 服务器的配置有关。通常，您可能会在串行监视器中看到连接到服务器的错误。本节包含导致此问题的多个原因。

#### 服务器未使用网络

MySQL 服务器可以配置为使用`--skip-networking`选项禁用网络。在这种情况下，您可能能够通过使用`mysql`客户端连接到本地机器（MySQL 安装的机器）上的 MySQL 服务器，但从其他主机访问失败。

在不使用第二台计算机（这也是一个可行的测试）的情况下，检查此问题的最佳方法是使用`mysql`客户端，如下所示。要测试对服务器的本地连接，运行以下命令（替换您的用户名和密码）：

```
$ mysql -uroot -psecret
```

如果此操作成功，则表示您的服务器正在运行并接受连接。如果此操作失败，请参考 MySQL 在线参考手册以检查您的配置和其他确保 MySQL 正常运行的方法。

现在，让我们尝试通过网络连接。这会在您使用主机选项时触发，如下所示。请注意，它几乎与上一个命令相同，但在此情况下，您提供服务器（您的机器）的 IP 地址和 MySQL 的端口号：

```
$ mysql -uroot -psecret -h 10.0.1.23 --port 3306
```

这模拟了 Arduino 如何连接到 MySQL 服务器。如果它工作，则验证您的 MySQL 服务器正在使用提供的 IP 和端口号接受网络连接。请确保在您的草图中使用这些设置。

如果命令失败，找到您的`mysql.cnf`文件（某些 Windows 安装的`mysql.ini`），并删除`skip-networking`选项。您可以通过在第一列放置#来禁用它。完成此操作后，请确保重新启动 MySQL 服务器以使更改生效，然后再次尝试之前的测试。

#### 无法连接，并且使用了正确的 IP 地址
```

与`--skip-networking`选项密切相关的问题是`--bind-address`选项。此选项确保 MySQL 在特定 IP 地址上监听和通信。它主要用于多宿主系统（具有多个网络适配器的计算机）。如果此选项已启用，并且它未设置为与安装它的主机相同的 IP 地址，则 MySQL 服务器将表现出与上一个问题类似的行为。

测试此问题使用与上一个示例相同的测试。解决方案是简单地注释掉 MySQL 配置文件中的 `bind-address` 选项。请记住，如果更改配置文件，请重新启动 MySQL 服务器。

#### 我可以在本地连接但无法远程连接

如果前一个问题没有解决您的问题，或者您的 MySQL 服务器配置正确，但您仍然无法连接，那么可能您的计算机正在运行防火墙或类似的端口阻止应用程序。测试此问题的最佳方法是使用第二台计算机和 `mysql` 客户端应用程序尝试连接到服务器。如果您收到与服务器未响应或类似错误的错误，则服务器可能正在阻止连接。再次提醒，从远程计算机使用的命令是

```
$ mysql -uroot -psecret –- 10.0.1.23 --port 3306
```

要解决这个问题，您必须更改您的防火墙或端口阻止应用程序。MySQL 默认使用端口 3306。请确保检查您的防火墙应用程序，以确保它允许通过端口 3306 进行连接（入站和出站）。如果不允许，请启用此端口并再次尝试您的草图。

提示

有关如何设置 MySQL 服务器以进行网络访问和特定平台的安装步骤的更多信息，请参阅在线 MySQL 参考手册。

### MySQL 用户账户问题

另一个非常常见的问题来源是关于如何创建 MySQL 用户。更具体地说，这与 `CREATE USER` 或 `GRANT` 语句中的主机名选择有关。例如，如果您执行以下命令，您可能会遇到从 Arduino 或第二台计算机连接时的问题：

```
> CREATE USER 'joe'@'10.0.1.23' IDENTIFIED BY 'secret';
Query OK, 0 rows affected (0.01 sec)
> GRANT SELECT ON test_arduino.* TO 'joe'@'10.0.1.24';
Query OK, 0 rows affected (0.01 sec)
```

您看到问题了吗？（有三个问题）首先，您创建了一个具有特定主机（`10.0.1.23`）的用户，但后来您将 `SELECT` 权限授予了 `test_arduino` 数据库的同一用户——或者您没有？

注意

示例中显示的 `GRANT` 语句可能在 MySQL 服务器的较新版本中失败。

这是第二个问题。在 `GRANT` 语句中，您使用了主机 `10.0.1.24`，这意味着当用户 `joe` 从 `10.0.1.24` 连接时，他可以看到 `test_arduino` 数据库。

第三个问题源于第二个问题。因为您没有引用现有的用户和主机组合，MySQL 不要求 `joe` 在从主机 `10.0.1.24` 连接时使用密码。您可以通过查询 `mysql.user` 表来查看这一点：

```
> SELECT user, host, password from mysql.user WHERE user = 'joe';
+------+-----------+-------------------------------------------+
| user | host  | password  |
+------+-----------+-------------------------------------------+
| joe  | 10.0.1.23 | *14E65567ABDB5135D0CFD9A70B3032C179A49EE7 |
| joe  | 10.0.1.24 |   |
+------+-----------+-------------------------------------------+
2 rows in set (0.00 sec)
```

啊，你说。确实如此。这里的教训是始终确保您选择用户和主机与您想要连接的机器的 IP（或主机名）匹配。

但你可能正在想，“关于 DHCP 呢？”如果您使用 DHCP，就像大多数草图和示例一样，那么您可能不知道您的 Arduino 被分配了什么 IP 地址。那么您该怎么办呢？

减少主机名和权限问题的方法之一是使用通配符。考虑以下替代命令：

```
> CREATE USER 'joe'@'10.0.1.%' IDENTIFIED BY 'secret';
Query OK, 0 rows affected (0.01 sec)
> GRANT SELECT ON test_arduino.* TO 'joe'@'10.0.1.%';
Query OK, 0 rows affected (0.01 sec)
> SELECT user, host, password from mysql.user WHERE user = 'joe';
+------+----------+-------------------------------------------+
| user | host | password  |
+------+----------+-------------------------------------------+
| joe  | 10.0.1.% | *14E65567ABDB5135D0CFD9A70B3032C179A49EE7 |
+------+----------+-------------------------------------------+
1 row in set (0.00 sec)
```

注意，在这里您使用 `%` 作为 IP 地址的最后部分。这实际上允许用户从该子网上的任何计算机连接。酷！注意，您的问题中的两个用户账户也已解决。

与用户账户相关的其他问题包括您忘记密码、拼写错误或在使用密码时使用了大小写（或没有使用大小写）。所有这些用户账户问题都可以使用 `mysql` 客户端应用程序进行测试。我建议您尝试从第二台计算机本地和远程连接，以确保账户设置正确。当您使用 Arduino 用户账户连接时，请确保执行 `SELECT` 或两个，以确保权限设置正确。

还有一个可能导致连接问题的问题。回想一下，我们讨论了 `mysql_native_password` 插件。如果您使用的是 MySQL 的较新版本，您将需要为每个用户在创建时设置此插件，或者设置密码插件默认值。

要为每个用户启用 `mysql_native_password` 插件，请添加以下子句：

```
CREATE USER 'user'@'%' IDENTIFIED WITH mysql_native_password BY 'secret';
```

如果您已经创建了用户，您可以使用 `ALTER USER` 命令来更改密码插件。

```
ALTER USER 'user'@'%' IDENTIFIED WITH mysql_native_password;
```

要将原生密码插件设置为所有用户的默认值，请将以下内容添加到配置文件中，并重新启动 MySQL：

```
[mysqld]
...
default-authentication-plugin=mysql_native_password
...
```

### 网络配置

当出现网络问题时，并不总是很明显是什么出了问题。与其列举一系列常见的错误条件或具体示例，我更愿意讨论你需要检查的事项以确保一切正常。

当出现网络问题时，你可能会遇到或观察到无法连接到你的 MySQL 服务器的情况。是的，你可能看到的问题与之前描述的几乎相同，并且以几乎相同的方式出现。

检查你是否遇到网络问题的最佳方式是将另一台计算机连接到与你为 Arduino 使用的相同网络电缆，并尝试使用你的朋友`mysql`客户端进行连接。务必检查该计算机是否设置为从 DHCP 获取其 IP 地址，并且所有其他网络设置都与 Arduino 相同（没有静态 DNS 等）。

这非常重要，因为如果你的计算机配置了静态 IP 地址，而 Arduino 草图使用 DHCP（或反之），这可能会掩盖问题！例如，如果没有 DHCP 服务器可用，配置为动态获取 IP 地址的 Arduino 草图将失败。

如果你使用与 Arduino 相同的电缆将另一台计算机连接到你的网络，并且它工作正常，但草图仍然不工作，你应该考虑你的以太网屏蔽器可能存在故障或不兼容硬件的可能性。检查供应商或制造商的网站以获取任何限制或兼容性解决方案。我至少见过这种情况一次。另一种可能性是屏蔽器出现故障（虽然很少见，但确实会发生）。

现在，如果你的计算机无法连接到你的 MySQL 服务器，请检查以下项目以确保你的网络配置正确。其中一些可能看起来有些愚蠢，但我可以向你保证，我亲自遇到过这些情况至少一次：

*   路由器/交换机是否已开启？^(⁷⁹)

*   你是否使用了正确的子网？


*   你是否为`Ethernet.begin()`使用了正确的选项并按正确的顺序？有关更多详细信息，请参阅在线 Arduino 库参考页面([`http://arduino.cc/en/Reference/EthernetBegin`](http://arduino.cc/en/Reference/EthernetBegin))。

*   如果你正在尝试使用 DHCP，你的网络中是否有 DHCP 服务器？

*   网络电缆是否已插入交换机/路由器？^(⁸⁰)

*   检查交换机/路由器上的指示灯。它是否显示电缆已连接？如果没有，你可能有一个坏电缆。

再次检查并修复所有这些问题，然后回到第二台计算机，并尝试连接。当它工作正常时，你的草图应该能够连接到 MySQL 服务器。

注意

本节不涉及完整的网络教程或概述。然而，在 Google 搜索中输入一些键词将为你提供大量有关诊断网络问题的良好建议。

另一件事可以尝试的是加载以太网屏蔽器的示例草图之一。例如，加载、编译并运行`WebClient`草图。你应该看到从`google.com`返回的大量数据。如果这可行，你可以确信你的以太网屏蔽器工作正常，而你仍然有与数据库服务器或草图相关的问题。

### 连接器安装

最后一个可能存在问题的主要领域与连接器的安装方式有关。如果你已经到了这一步，并且你的草图正确编译和上传，那么你没有与连接器安装相关的问题。我在以下部分描述了最常见的安装问题。

#### 与“没有模块名为”相关的编译错误

如果你遇到编译错误，抱怨没有名为 Connector 的模块或类似的错误，那么你没有将库安装到正确的位置。回到本章前面提到的“安装 MySQL Connector/Arduino”部分，并确保你已经安装了库。

如果你从 GitHub 下载了库，你必须确保库文件已放置在正确的位置。实际上，你的库文件夹可能不在你想象的位置。务必检查首选项对话框以找到默认位置。库文件夹应该是 sketchbook 位置的子文件夹。

你可以看到`MySQL Connector Arduino`子菜单在*文件* ➤ *示例*菜单中，这是你有正确复制连接器的最佳指标。

#### 与包含文件相关的编译错误

这种错误可能是由在`#include <MySQL***.h>`语句中使用引号与括号引起的。如果你使用引号，并且文件没有复制到你的项目文件夹或其子文件夹中，你可能会看到编译错误。正确的方法是使用括号，连接器文件位于`libraries`文件夹中。

### 其他

你可能会遇到一些其他问题，这些问题不属于前面的类别。

#### 在串行监视器中出现奇怪字符

如果你在串行监视器输出中看到垃圾或奇怪的字符，这可能是因为你的`Serial.begin()`方法的设置与串行监视器设置不匹配。从串行监视器的下拉列表中选择适当的速度，并再次尝试你的草图。

#### 串行监视器中没有输出

这个问题很难诊断。有时 Arduino 卡住了，或者存在硬件问题，如屏蔽器没有完全就位、电源不足，甚至草图太大而无法放入内存（参见下一节）。当这种情况发生时，仔细检查你的硬件，确保所有组件都正确就位，并确保你的 Arduino IDE 串行端口和板设置正确。

#### 我的草图太大

由于连接器使用了大量的程序内存，因此在编译你的草图时可能会耗尽空间。当这种情况发生时，你可能会得到如下错误：

```
Binary sketch size: 32510 bytes (of a 32256 byte maximum).
```

如果发生这种情况，尝试删除所有不必要的变量、字符串、包含文件和代码。Arduino 网站上的故障排除部分有多个条目，建议减少草图大小。

在极端情况下，你可以编辑连接器的源文件并删除未使用的功能。在这种情况下，你想要通过注释掉它们来删除你未使用的方法。

注意

在某些 IDE 版本中，修改文件可能需要重新加载你的草图以激活 IDE 中的更改。

### 如果以上方法都没有解决问题怎么办？

如果你已经尝试了前面章节中的建议，但你仍然有问题，请回到顶部并再次工作通过解决方案。如果这不能解决问题，请尝试不同的 Arduino（例如，Uno）和不同的以太网屏蔽器。测试和诊断应该已经消除了所有其他问题，只剩下 Arduino 硬件作为嫌疑人。

现在，你已经了解了启用 MySQL 数据库的草图所需的基本知识，让我们简要浏览一下 Connector/Arduino 库，了解可用于你的方法。

## MySQL Connector/Arduino 代码之旅

在你开始项目之前，让我们花一点时间浏览一下库的源代码。本节更详细地检查库及其支持方法。如果你永远不会扩展或以其他方式修改库，你可以跳到项目部分。

### 库文件

`MySQL Connector Arduino` 文件夹包含多个文件和目录。以下列表描述了每个文件：

*   `examples`：包含使用库的示例代码的目录

*   `extras`：包含文档和用法说明的目录

*   `src`：包含库源代码的目录

*   `keywords.txt`：为库保留的关键字列表

*   `library.properties`：包含库的 Arduino 属性的文件

*   `README.md`：入门文档

源代码分散在几个源文件中，每个文件都有自己的用途。以下列出源代码模块（头文件 `.h` 和源文件 `.cpp`）及其用途：

*   `MySQL_Connection`：处理初始握手和客户端/服务器连接

*   `MySQL_Cursor`：处理查询的执行及其结果集

*   `MySQL_Encrypt_Sha1`：实现连接握手的 SHA1 加密

*   `MySQL_Packet`：处理客户端/服务器连接的低级数据包格式、发送和接收

如果您需要更改连接器，可以将更改集中在适当的模块中。例如，如果您需要调整连接器连接到服务器的方式，请查看 `MySQL_Connection.h`/`.cpp`。

### 字段结构

库在与服务器通信时使用多个结构。有一个结构在返回结果集时经常使用，称为 `field_struct`，如下所示。您可以在 `MySQL_Cursor.h` 中找到它。

```
// 获取字段的结构（最小实现）。
typedef struct {
char *db;
char *table;
char *name;
} field_struct;
```

字段结构用于检索字段的元数据。请注意，您将获得数据库名、表名和字段名。这允许您在涉及连接的查询中确定字段是从哪个表派生出来的。用于填充此字段结构的 `get_field()` 方法在内存中创建字符串。当您完成读取或操作数据后，您负责释放这些内存——字符串。

还有两个用于处理结果集的结构：`column_names` 和 `row_values`。我将在下一节中更详细地讨论这些内容，但在此处包含它们以保持完整性。使用 `column_names` 获取列信息，使用 `row_values` 获取结果集中的行值。您也可以在 `MySQL_Cursor.h` 中找到它们。

```
// 存储结果集元数据的结构。
typedef struct {
int num_fields;     // 实际字段数
field_struct *fields[MAX_FIELDS];
} column_names;
// 存储行数据的结构。
typedef struct {
char *values[MAX_FIELDS];
} row_values;
```

现在您已经了解了与库方法一起使用的结构，让我们来检查可用于与 MySQL 服务器通信的方法。

### 公共方法

库——更具体地说，类——通常有一或多个公共方法，可以通过类的实例化由任何调用者（程序）使用。类还有一些私有部分，通常是辅助方法，用于执行类的内部操作。方法可以抽象类的部分，或者简单地隐藏调用者不需要访问的数据和操作（想想抽象数据类型）。因此，公共方法和属性是设计者允许调用者访问的东西。

Connector/Arduino 库有几个公共方法，定义了库的功能。有用于连接、执行查询和从数据库返回结果（行）的方法。每个方法都在适当的代码模块中声明。我将在后面的章节中演示如何使用这些方法中的大多数。

我们将查看三个最常用模块的公共方法。SHA1 模块没有适用于 MySQL 启用脚本的适用方法。

#### MySQL_Connection

以下显示了 `MySQL_Connection.h` 文件中 `MySQL_Connection` 类公共方法的声明。我将在以下段落中讨论每个方法的细节。

```
boolean connect(IPAddress server, int port, char *user, char *password,
char *db=NULL);
int connected() { return client->connected(); }
const char *version() { return MYSQL_VERSION_STR; }
void close();
```


`connect()` 方法，如您所见，是您必须调用来连接到 MySQL 数据库服务器的。此方法必须在初始化 Ethernet 类之后和调用库中的任何其他方法之前调用。它需要服务器的 IP 地址、服务器端口以及用于连接的用户名和密码。您还可以指定默认数据库，这样您就不必在 SQL 命令中指定数据库。

它返回一个布尔值，其中 `true` 表示成功，`false` 表示连接到服务器时出现了一些错误。如果您遇到连接到服务器的问题，您应该尝试使用 `mysql` 客户端和您的草图定义的 IP、端口、用户名和密码从您的网络中的另一台机器连接，以确保连接性和没有用户或密码问题。

`connected()` 方法在 Arduino 连接到服务器时返回 `true`，如果没有连接则返回 `false`。您可以使用此方法在长时间不活动或出现错误时测试连接性。

`version()` 方法返回您连接到的服务器版本。它仅在连接成功后有效。

`close()` 方法从服务器断开连接并关闭连接。如果您定期连接和断开连接，请始终调用此方法。

### MySQL_Cursor

以下显示了 `MySQL_Cursor.h` 文件中 `MySQL_Cursor` 类公共方法的声明。我将在以下段落中讨论每个方法的细节。

```
boolean execute(const char *query, boolean progmem=false);
void show_results();
void close();
column_names *get_columns();
row_values *get_next_row();
int get_rows_affected() { return rows_affected; }
int get_last_insert_id() { return last_insert_id; }
```

`execute()` 方法是您可以使用来执行查询（SQL 语句）的方法。该方法接受一个常量字符串引用，其中包含您要执行的查询。您还可以传递使用程序空间定义的字符串。在这种情况下，您将 `progmem` 参数设置为 `true`。有关使用程序空间（称为 PROGMEM）的更多信息，请参阅 Arduino 在线参考（[`www.arduino.cc/en/Reference/PROGMEM`](http://www.arduino.cc/en/Reference/PROGMEM)）。基本上，如果您需要更多空间来存储数据，但可以承担使用程序空间存储数据，则应使用此方法来执行程序空间中的字符串。

`show_results()` 方法是检索数据库数据的方法的示例，用于 `SELECT` 查询，并且是您可以在发出 `execute()` 调用后直接使用的方法。该方法逐行读取并发送到串行监视器。它对于测试查询和尝试新草图非常有用。

另一方面，如果您想从数据库中读取行并处理数据，您可以编写自己的方法来完成此操作。您必须首先使用 `execute()` 执行查询；然后，如果有结果集，使用 `get_columns()` 读取列标题（服务器始终首先发送列标题），然后使用迭代器 `get_next_row()` 读取行。

如果您想检索返回此类 SQL 命令影响的行数，可以在执行查询后使用 `get_rows_affected()` 方法获取该值。同样，您可以使用 `get_last_insert_id()` 获取最后一个插入的自增值，但这仅在使用自增时有效。

### MySQL_Packet

此模块在大多数草图中的应用并不太多，但有一个方法值得提及。`print_packet()` 方法可以在游标或连接器类中使用，以将数据包写入串行监视器。如果您正在尝试修改连接器以用于不同的板或客户端/服务器协议，可以将此方法放置在关键位置以显示数据包中的数据。在使用此方法之前，请确保已开启调试模式。

### 示例用途

除了连接到数据库服务器外，该库的两个用途是发出不返回结果（如 `INSERT`）的查询，以及从返回结果集（如 `SELECT` 或 `SHOW VARIABLES`）的查询中返回行。以下各节演示了这些选项。

#### 无结果查询

您在“Hello, MySQL！”示例中已看到如何发出无结果集的查询。回想一下，这只是一个将查询作为字符串传递给 `execute()` 的调用。以下是一个返回无结果的查询示例：

```
MySQL_Cursor *cur_mem = new MySQL_Cursor(&conn);
int res = cur_mem->execute(INSERT_SQL);
if (!res) {
Serial.println("Query failed.");
} else {
Serial.println("Ok.");
}
delete cur_mem;
```

#### 返回结果查询

从服务器返回结果（行）稍微复杂一些，但并不过分。要从服务器读取结果集，您必须首先读取结果集头和字段包，然后是数据行。具体来说，您必须预测、读取和解析以下数据包：

*   *结果集头包*：列数

*   *字段包*：列描述符

*   *EOF 包*：标记：字段包结束

*   *行数据包*：行内容

*   *EOF 包*：标记：数据包结束

这意味着 MySQL 服务器首先发送字段数和您必须读取的字段（列）列表，然后行数据出现在一个或多个数据包中，直到没有更多行。读取结果集的算法如下：

1.  读取结果集头以获取列数。

2.  读取字段直到 EOF。

3.  读取行直到 EOF。

让我们看看 `show_results()` 方法的具体内容；请参阅列表 9-6。

```
void MySQL_Cursor::show_results() {
column_names *cols;
int rows = 0;
// 获取列
cols = get_columns();
if (cols == NULL) {
return;
}
for (int f = 0; f name);
if (f show_error(ROWS, true);
free_columns_buffer();
// 清除存储过程队列中的任何查询后消息
clear_ok_packet();
}
列表 9-6
显示结果集
```

那么这里发生了什么？注意代码是如何结构的，以执行查询；如果有结果（`execute()` 不返回 `NULL`），则读取列头。`get_columns()` 方法的返回值是一个包含字段结构数组的结构。该结构如下所示：

```
// 获取字段的结构（最小实现）。
Typedef struct {
char *db;
char *table;
char *name;
} field_struct;
// 存储结果集元数据的结构。
Typedef struct {
int num_fields; // 实际字段数
field_struct *fields[MAX_FIELDS];
} column_names;
```

注意 `column_names` 结构有一个字段数组。使用该数组以 `field_struct`（前面已显示）的形式获取有关每个字段的信息。在该结构中，您可以获取数据库名、表名和列名。在代码中，您只需打印出列名和每个列名后的逗号。

接下来，您使用一个名为 `get_next_row()` 的特殊迭代器读取行，该迭代器返回一个指向行结构的指针，该结构包含字段值的数组：

```
// 存储行数据的结构。
typedef struct {
char *values[MAX_FIELDS];
} row_values;
```

在这种情况下，当 `get_next_row()` 返回一个有效的指针（不是 `NULL`）时，您读取每个字段并打印出值。

您可能想知道 `MAX_FIELDS` 是什么。嗯，这是一个确保您限制列（字段）数组的简单方法。它在 `MySQL_Cursor.h` 中定义，并设置为 32 (`0x20`)。如果您想节省一些字节，可以将该值更改为更低的值，但请注意：如果您超过该值，您的代码将进入怪异城（unreferenced pointer）^(⁸¹)。因此，请谨慎行事。

注意，还有对 `free_row_buffer()` 和 `free_columns_buffer()` 的调用。这些是内存清理方法，用于释放在读取列和行值时分配的任何内存（嘿——您必须将其放在某处！）！您在处理完行后调用 `free_row_buffer()`，在方法结束时调用 `free_columns_buffer()`。如果您未能将这些添加到自己的查询处理程序方法中，您将很快耗尽内存。

为什么是手动的？嗯，就像 `MAX_FIELDS` 设置一样，我想保持简单，因此尽可能节省空间。自动垃圾回收将增加大量的代码。

您可以使用此方法作为模板来构建自己的自定义查询处理程序。例如，您可以将数据打印到串行监视器而不是显示在 LCD 上，或者也许可以在草图的其他部分使用这些信息。

作为一个练习，您可以修改库以显示条形和点输出（称为网格）。这并不特别困难，但需要超过几个字节的代码（这就是为什么我将其从库中省略了）。如果您想了解如何为每个字段打印多少点，请回想一下您首先读取了字段（包括每个字段的长度）。挑战在于打印条形和点，以便它们在显示区域内对齐。

现在，您对 `Connector/Arduino` 库有了更深入的了解，让我们重新审视第 6 章中的 Arduino 传感器节点——但这次，您将添加代码以将传感器数据保存到 MySQL 服务器。

## 调整查询结果的速度

库中在 `wait_for_client()` 方法（在 `mysql.cpp` 中）中包含一个延迟，可以调整以提高返回查询结果的速度。它目前设置在一个适度的延迟。根据您的网络延迟和与数据库服务器的距离（例如，没有网络跳转），您可以大大减少此值。它最初被添加以帮助防止较慢的无线网络问题。

## 项目：构建 MySQL Arduino 客户端

在前面的章节中，您学习了 `Connector/Arduino` 是什么以及如何使用它来使 Arduino MySQL 客户端更新 MySQL 数据库服务器中的表。在本节中，您将重新审视前面章节中的传感器节点示例，并将其保存到数据库而不是串行监视器。在这种情况下，我们将使用 WiFi 盾，因为这是将 Arduino 板连接到网络的一种更常见的方式。

您将以更快的速度进行操作，因为所有使用 `Connector/Arduino` 库的示例都是相同的。此外，您将直接将传感器连接到 Arduino，而不是使用 XBee 模块，以进一步简化示例。让我们从硬件设置开始。

> **注意**
> 我重复了第 6 章中的步骤，以提供完整的解释和演示。我跳过了读取 DHT22 的代码细节，因为这部分是相同的。

### 硬件设置

本项目所需的硬件包括 Arduino 板、WiFi 盾牌、DHT22 湿度温度传感器、面包板、4.7K 欧姆电阻（颜色：黄色、紫色、红色、金色）和面包板跳线。除了 WiFi 盾牌外，这与第 6 章项目中的设置相同。

> **提示**
> 如果您遇到困难或需要更多信息，Adafruit 网站上有一个非常优秀的教程。请参阅[`http://learn.adafruit.com/dht`](http://learn.adafruit.com/dht)。

首先，将您的 Arduino 板放在面包板旁边。如果您还没有这样做，请将 WiFi 盾牌安装到 Arduino 板上。在继续之前，请确保所有引脚都已正确插入其插座。

如图 9-7 所示，将 DHT22 传感器插入面包板的一侧。请经常参考此图，并在给 Arduino 板通电（或连接到笔记本电脑）之前仔细检查您的连接。您希望避免在电气混沌理论中进行意外实验。

![../images/313992_2_En_9_Chapter/313992_2_En_9_Fig7_HTML.jpg](img/313992_2_En_9_Fig7_HTML.jpg)

图 9-7 DHT22 的接线

接下来，将 Arduino 板上的电源连接到面包板。使用一根跳线将 Arduino 板上的 `5V` 引脚连接到面包板的电源轨，另一根跳线将 Arduino 板上的地（`GND`）引脚连接到面包板的地轨。安装好这些跳线后，您就可以开始接线传感器了。您将使用四个引脚中的三个，如表 9-1 所示。

表 9-1 DHT22 连接

| 引脚 | 连接到 |
| --- | --- |
| 1 | +5V |
| 2 | Arduino 的 4 号引脚，`VCC` 和数据引脚之间有 4.7K 欧姆电阻（强上拉） |
| 3 | 没有连接 |
| 4 | 地 |

> **注意**
> 我们使用引脚 4 连接 DHT22，因为某些 WiFi 盾牌使用引脚 7。

### 软件设置

要使用 DHT22 与 Arduino 配合，您需要安装最新的 DHT22 库。您可以直接从 Arduino IDE 的库管理器中安装库。打开 Arduino IDE，然后打开一个新的草图，从菜单中选择 *Sketch* ➤ *Include Library* ➤ *Manage Libraries…*。图 9-8 显示了库管理器。

![../images/313992_2_En_9_Chapter/313992_2_En_9_Fig8_HTML.jpg](img/313992_2_En_9_Fig8_HTML.jpg)

图 9-8 库管理器

库管理器连接到服务器并下载最新目录可能需要一点时间。完成后，您可以在右上角的文本框中输入`DHT22`并按`ENTER`键。这将搜索库目录中所有匹配的库。

从 Adafruit 选择 DHT 传感器库并点击`Install`。如果您被提示安装支持库，请点击`Install all`以确保所有必需的库都已安装，如图 9-9 所示。

![../images/313992_2_En_9_Chapter/313992_2_En_9_Fig9_HTML.jpg](img/313992_2_En_9_Fig9_HTML.jpg)

图 9-9 安装所有库

### 设置传感器数据库

您还需要在 MySQL 服务器上创建一个表。以下显示了创建测试数据库和表的 SQL 语句。使用 MySQL Shell 的`mysql`客户端执行这些命令。

```sql
CREATE DATABASE dht22_test;
CREATE TABLE dht22_test.temp_humid (
`id` int(11) NOT NULL AUTO_INCREMENT,
`temp_c` float DEFAULT NULL,
`rel_humid` float DEFAULT NULL,
PRIMARY KEY (`id`)
);
```

现在硬件配置和数据库设置都已完成，让我们编写一些代码！

> **提示**
> 请确保在`MySQL_Packet.h`文件中添加`#include <WiFi.h>`以使用 WiFi 盾牌。

### 编写代码

代码与第 6 章的项目非常相似，除了需要添加连接到 MySQL 服务器和插入传感器数据的代码。此代码模块演示了一个基本的数据收集节点，即温度和湿度传感器节点。它使用常见的 DHT22 传感器连接到带有 WiFi 盾牌的 Arduino。

在本项目中，我们还将看到连接器的新两个特性：使用默认数据库进行连接和检索受影响的行和最后插入 ID。我们还将看到如何组织代码以使其更容易阅读的示例。

更具体地说，我们将把读取传感器和将数据写入 MySQL 的操作移动到名为`read_data()`的方法中。我们还将把连接到 MySQL 的代码移动到名为`connect_to_mysql()`的方法中。

我们不会逐行解释代码的每个细节，而是将代码以单列表的形式呈现，重点关注 MySQL 部分。打开一个新的草图并命名为`dht22_mysql.ino`。或者，从本书的网站下载示例代码。列表 9-7 显示了完整的源代码。

# 传感器网络入门 第二版

## 示例：Arduino 主机传感器节点

此传感器节点使用 DHT22 传感器读取温度和湿度，并在串行监视器中打印结果。

```cpp
#include "DHT.h"
#include 
#include 
#include 
#define DHTPIN 4          // DHT22 数据连接在引脚 4
#define read_delay 5000   // 5 秒
#define DHTTYPE DHT22     // DHT22 (AM2302)
byte mac_addr[] = { 0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED };
IPAddress server_addr(192,168,42,8);  // MySQL 服务器 IP 地址
char user[] = "arduino_user";      // MySQL 用户登录用户名
char password[] = "secret";        // MySQL 用户登录密码
// 示例查询
char INSERT_DATA[] = "INSERT INTO temp_humid (temp_c, rel_humid) VALUES (%s, %s)";
char DEFAULT_DATABASE = "dht22_test";
char ssid[] = "SSID";
char pass[] = "PASSWORD";
WiFiClient client;
MySQL_Connection conn((Client *)&client);
DHT dht(DHTPIN, DHTTYPE);
/*
* 从传感器读取数据并将其保存到数据库中。
*/
void read_data() {
  char query_buf[128];
  char temp_str[20];
  char humidity_str[20];
  int rows_affected;
  int last_insert_id;
  // 读取湿度
  float humidity = dht.readHumidity();
  // 读取摄氏度温度
  float temp_c = dht.readTemperature();
  // 检查错误，如果有任何变量没有值则返回
  if (isnan(temp_c) || isnan(humidity)) {
    Serial.println("ERROR: 无法从 DHT-22 读取所有数据。");
    return;
  }
  // 将值转换为字符串以放入字符串缓冲区
  dtostrf(temp_c, 7, 2, temp_str);
  dtostrf(humidity, 7, 2, humidity_str);
  sprintf(query_buf, INSERT_DATA, temp_str, humidity_str);
  Serial.print("湿度: ");
  Serial.print(humidity);
  Serial.print("%, ");
  Serial.print(temp_c);
  Serial.print("C ... ");
  // 初始化查询类实例
  MySQL_Cursor *cur_mem = new MySQL_Cursor(&conn);
  // 执行查询
  int res = cur_mem->execute(query_buf);
  if (!res) {
    Serial.println("查询失败。");
  } else {
    Serial.println("Ok。");
  }
  // 获取受影响的行数和最后插入的 ID
  rows_affected = cur_mem->get_rows_affected();
  last_insert_id = cur_mem->get_last_insert_id();
  Serial.print(rows_affected);
  Serial.print(" 行受影响，最后插入 ID = ");
  Serial.println(last_insert_id);
  delete cur_mem;
}
/*
* 连接到 MySQL
*/
void connect_to_mysql() {
  // 现在连接到 MySQL
  Serial.println("正在连接...");
  if (conn.connect(server_addr, 3306, user, password, DEFAULT_DATABASE)) {
    delay(1000);
  } else {
    Serial.println("连接失败。");
  }
}
void setup() {
  Serial.begin(115200);
  while (!Serial); // 等待串行端口连接
  Serial.println("欢迎使用 DHT-22 Arduino MySQL 示例！");
  // WiFi 部分
  Serial.println("启动 WiFi。");
  int status = WiFi.begin(ssid, pass);
  // 如果未连接，则在此停止：
  if (status != WL_CONNECTED) {
    Serial.println("无法获取 WiFi 连接！");
    while(true);
  }
  // 如果已连接，则打印出有关连接的信息：
  else {
    Serial.println("已连接到网络");
    IPAddress ip = WiFi.localIP();
    Serial.print("我的 IP 地址是: ");
    Serial.println(ip);
  }
  dht.begin();
  Serial.println("开始传感器数据收集：");
  connect_to_mysql();
}
void loop() {
  delay(read_delay);
  if (conn.connected()) {
    read_data();
  } else {
    conn.close();
    Serial.println("正在重试连接。");
    connect_to_mysql();
  }
}
```

**Listing 9-7** 读取 DHT22 传感器

注意，`setup()` 方法与上一个示例中的代码相同，只是在这种情况下，你连接到 WiFi，连接到 MySQL，设置 DHT 库，然后退出。将数据插入 MySQL 数据库的代码在 `read_data()` 方法中。让我们看看形成查询字符串的代码。为了清晰起见，我将代码作为摘录重复如下：

```cpp
char INSERT_DATA[] = "INSERT INTO temp_humid (temp_c, rel_humid) VALUES (%s, %s)";
...
char query_buf[128];
char temp_str[20];
char humidity_str[20];
...
float humidity = dht.readHumidity();
float temp_c = dht.readTemperature();
...
// 将值转换为字符串以放入字符串缓冲区
dtostrf(temp_c, 7, 2, temp_str);
dtostrf(humidity, 7, 2, humidity_str);
sprintf(query_buf, INSERT_DATA, temp_str, humidity_str);
...
```

在 Arduino 平台上，有关浮点数到字符串转换有一个特性。你必须使用 `dtostrf()` 方法将浮点数转换为字符串，使用字符缓冲区。你可以在过程中指定大小和精度。然后我们使用这些字符串，使用 `sprintf()` 方法从大小为 128 的静态缓冲区构建字符串，以格式化和填充表中的值。

**注意**

注意数组大小！如果你打算保存传感器节点返回的字符字符串数据，确保你的查询可以放入内存中。

如果你有与这里不同的网络，可以相应地更改 `IPAddress` 变量。同样，如果你的用户名和密码不同，请确保更改这些值。最后，如果你想降低采样率，可以相应地调整 `read_delay`。

一旦你将所有代码输入到 Arduino 环境中，并且你的 Arduino 准备就绪，是时候尝试一下了。如果你遇到问题，请参考前面的部分以获取常见错误。

### 测试执行

执行草图意味着将其上传到你的 Arduino 并观察其运行。如果你还没有连接 Arduino，你现在可以这样做。我喜欢先编译草图。点击 Arduino 应用程序左侧的勾选标记，并观察底部消息屏幕中的输出。如果你看到错误，修复它们并重新尝试编译。常见的错误包括缺少 DHT22 库（可能需要重新启动 Arduino 应用程序），输入错误，语法错误等等。一旦一切编译正确，你就可以通过点击工具栏上的*上传*按钮来上传你的草图。

上传完成后，通过点击工具栏右侧的按钮打开串行监视器。观察 Arduino 连接到 MySQL 服务器以及每次记录传感器数据时打印的消息。让它运行几次以生成一些数据。列表 9-8 显示了你应该看到的典型输出。

欢迎使用 DHT-22 Arduino MySQL 示例！
开始 WiFi。
连接到网络
我的 IP 地址是：192.168.42.13
连接...
...尝试...
连接到服务器版本 8.0.18
从表中删除所有行 ... Ok。
影响行数：18。
开始传感器数据收集：
湿度：39.80%，23.20C ... Ok。
影响行数：1，最后插入 ID = 462
湿度：39.70%，23.20C ... Ok。
影响行数：1，最后插入 ID = 463
湿度：39.70%，23.20C ... Ok。
影响行数：1，最后插入 ID = 464
湿度：39.70%，23.20C ... Ok。
影响行数：1，最后插入 ID = 465
湿度：39.70%，23.20C ... Ok。
影响行数：1，最后插入 ID = 466
湿度：39.70%，23.20C ... Ok。
影响行数：1，最后插入 ID = 467
列表 9-8
DHT22 MySQL 示例的执行示例

提示

如果你收到“ACK 超时”错误，尝试在草图运行时拔下传感器并重新插上，或者断开并重新连接电源线。请务必小心，避免静电！

当你看到 Arduino 旋转的兴奋感过后，通过断开 USB 线来停止 Arduino。你现在可以检查数据库，以确保传感器数据已被记录。列表 9-9 显示了所需的步骤。你在这里要做的就是向表中发出`SELECT`命令。你应该看到每次 Arduino 记录数据时都有一行。

```
> select * from dht22_test.temp_humid;
+-----+--------+-----------+
| id  | temp_c | rel_humid |
+-----+--------+-----------+
| 535 |   23.5 |      39.6 |
| 536 |   23.5 |      39.6 |
| 537 |   23.5 |      39.6 |
| 538 |   23.5 |      39.6 |
| 539 |   23.5 |      39.6 |
| 540 |   23.5 |      39.6 |
| 541 |   23.5 |      39.6 |
| 542 |   23.5 |      39.7 |
| 543 |   23.5 |      39.6 |
| 544 |   23.5 |      39.6 |
| 545 |   23.5 |      39.6 |
| 546 |   23.5 |      39.6 |
| 547 |   23.5 |      39.6 |
| 548 |   23.5 |      39.6 |
+-----+--------+-----------+
14 rows in set (0.0004 sec)
```

列表 9-9
收集的示例数据

如果你看到类似的输出，恭喜你！你刚刚构建了第一个具有数据库功能的 Arduino 传感器节点。这是构建传感器网络的重要一步，因为你现在有了开始构建更复杂的无线传感器节点和聚合节点以将传感器数据插入数据库所需的工具。

### 更多乐趣

一旦你熟悉了测试和实验项目，如果你像我一样有好奇心，你可能会开始看到可以改进代码和项目的方法。我在这里列出了一些供你自行考虑。不要害怕调整和修改——这是与 Arduino 一起工作的最大乐趣之一！

*   将代码修改为存储华氏温度。

*   将采样率改为每 15 分钟或每小时一次。

*   修改表以添加新列，并使用触发器自动将温度转换为华氏度。提示：`ALTER TABLE dht22_test.temp_humid ADD COLUMN temp_f float AFTER temp_c`。

*   对于专家：而不是将 DHT22 的数据分开存储，在数据库中存储原始值，并使用视图来分割值。

你注意到这里的趋势了吗？最后两个要点建议将一些逻辑从 Arduino 移动到数据库。这是一个非常好的做法，你应该通过学习 MySQL 服务器提供的功能，如视图、函数、触发器和事件来磨练这一技能。

因为 Arduino 平台是一个功能有限的设备，将数据处理移动到数据库服务器不仅可以节省处理能力，还可以节省内存使用。让数据库服务器执行数据转换的繁重工作也可能允许你更频繁地进行传感器读取。

要了解更多关于触发器、视图和事件的信息，请参阅在线 MySQL 参考手册。

接下来的两个部分将展示如何在你的草图中使用连接器的示例。这些不是完整的项目；而是作为编写自己的草图时使用连接器的模板。

## 项目示例：从变量中插入数据

在编写连接器时，我发现我的博客上有许多来自不熟悉 C 编程或刚开始编程的人的帖子。这很好，因为这意味着 Arduino 正在触及一些目标受众！

经常出现的一个问题是如何从传感器获取值进行`INSERT`查询，或者如何使用存储在变量中的值构造`INSERT`语句。我们在 DHT22 示例中已经看到了这一点，通过使用字符串。但如果你想要插入整数呢？简单来说，你想要添加的任何内容都必须转换为字符串。

那么，技巧就在于知道要使用哪种格式说明符。例如，我们使用一个用于字符串，另一个用于整数，依此类推。以下列出了一些更常用的格式说明符。有关更多选项，请参阅`sprintf()`文档。一个这样的位置是[www.tutorialspoint.com/c_standard_library/c_function_sprintf.htm](http://www.tutorialspoint.com/c_standard_library/c_function_sprintf.htm)。

*   `%c`: 字符

*   `%i`: 整数

*   `%s`: 字符串

*   `%x`: 十六进制数（基数为 16）

现在，让我们看看一段代码，用于执行一些前面的格式化。列表 9-10 显示了一个示例草图，演示了如何从一个值（可能是从传感器读取的）创建一个`INSERT`语句。这恰好显示了一个`INSERT`语句，但该技术也适用于填充其他语句的`WHERE`子句。

```
/*
传感器网络第二版
示例：为 SQL 语句格式化数据。
*/
void setup() {
Serial.begin(115200);
while (!Serial); // 等待串行端口连接
Serial.println("欢迎使用 SQL 字符串格式示例！");
// SQL 命令格式化字符串
const char INSERT_DATA[] = "INSERT INTO test_arduino.temps VALUES (%s, %i, '0x%x')";
// 字符串缓冲区
char query[128];
char temp_buff[10];
// 一些变量
float float_val = 26.9;
int int_val = 13;
int hex_val = 251;
// 将浮点数转换为字符串
dtostrf(float_val, 1, 1, temp_buff);
// 格式化字符串
sprintf(query, INSERT_DATA, temp_buff, int_val, hex_val);
// 显示结果
Serial.println(query);
}
void loop() {
}
```

列表 9-10
SQL 字符串格式化

如果你想亲自尝试，可以。只需打开一个新的草图，将代码放入`setup()`方法中并运行它。我将示例命名为`sql_format.ino`。你应该会看到以下输出：

```
欢迎使用 SQL 字符串格式示例！
INSERT INTO test_arduino.temps VALUES (26.9, 13, '0xfb')
```

在这个例子中，我还展示了如何处理浮点值。回想一下，浮点值不受 Arduino `sprintf()`方法的支持，因此你必须首先将浮点值转换为字符串，然后才能在`sprintf()`方法中使用该字符串。你用来转换浮点值的方法是`dtostrf()`。

如果你阅读了代码示例，你会看到如何形成这个新的字符串。这个结果字符串可以被发送到数据库，并将值插入到数据库中。

## 项目示例：如何执行 SELECT 查询

有时你需要从数据库服务器获取信息，用于计算或显示（或传输）标签。例如，假设你有一个需要使用依赖于其他数据的公式进行校准或转换的传感器的文本字符串。与其编写所有这些代码（可能有成百上千行），消耗大量内存，为什么不将这些信息存储在数据库表中，并在需要查找值时查询它呢？

同样，假设你有一些希望在 LCD 或串行监视器中显示的文本字符串，但这些字符串依赖于读取的传感器。也就是说，你可以在不同的位置放置传感器。与其编写所有这些字符串并消耗大量空间，不如将这些字符串放在表中，并在需要时获取它们。

在本节中，我将演示如何使用连接器从数据库返回数据的几个示例。

提示

库中包含许多用于查询数据库并在你的草图中使用数据的方法。它还包括一些有用的方法，如果你想在串行监视器中查看数据，它可以帮助你显示数据。请注意，此代码会增加大约 2KB 的编译草图大小。根据你的 Arduino 内存大小，如果你在草图中添加了过多的查询，你可能会耗尽空间。有关减少草图大小的建议，请参阅故障排除部分“我的草图太大”。

### 在串行监视器中显示结果集

如果你想运行一个查询并在串行监视器中显示结果，你可以使用内置方法`show_results()`。此方法先打印列名，然后遍历结果集并打印值。

代码非常简单。你只需要调用`execute()`，传递查询字符串，然后调用`show_results()`方法。当然，串行监视器必须打开，你才能看到结果。以下是一个名为`show_data()`的方法的示例，它演示了该技术：

```
void show_data() {
Serial.print("获取表中的所有行 ... ");
MySQL_Cursor *cur_mem = new MySQL_Cursor(&conn);
// 执行查询
int res = cur_mem->execute(SELECT_SQL);
if (!res) {
Serial.println("查询失败。");
} else {
Serial.println("Ok。");
}
cur_mem->show_results();
delete cur_mem;
}
```

如果你执行了前面的 DHT22 项目，当你运行此代码时，你会得到类似以下的结果。请注意，你可以使用 DHT22 代码作为基础，去除 DHT 特定的部分，或者你可以下载本书的示例代码，打开名为`select_mysql.ino`的草图。

```
欢迎使用 MySQL SELECT 示例！
启动 WiFi。
连接到网络
我的 IP 地址是：192.168.42.13
连接...
...尝试...
连接到服务器版本 8.0.18
获取表中的所有行：Ok。
id,temp_c,rel_humid
540,23.5,39.6
541,23.5,39.6
542,23.5,39.7
543,23.5,39.6
544,23.5,39.6
545,23.5,39.6
546,23.5,39.6
547,23.5,39.6
548,23.5,39.6
14 rows in result.
```

### 编写自己的显示方法

在某些情况下，你可能需要构建自己的迭代器来从查询中读取结果集。例如，你可能想在 LCD 上显示结果或将它们发送到网络中的另一个节点。幸运的是，你可以通过编写自己的`show_results()`版本并使用一些辅助方法来实现这一点。我在前面的部分讨论了如何使用`show_results()`方法，但我将讨论编写自己的方法所使用的方法。正如你将看到的，辅助方法已经存在供你使用，并且命名方式使得更容易理解代码的工作原理。

这些包括用于检索列名的`get_columns()`；用于读取行的迭代器`get_next_row()`；以及内存清理方法`free_columns_buffer()`和`free_row_buffer()`。你在处理完行的数据后调用`free_row_buffer()`方法，在读取完所有行后调用`free_columns_buffer()`。

列表 9-11 展示了之前`show_data()`方法的修改版本，显示了读取传递给参数的查询、执行查询以及读取列和行的所有步骤。我们将对其进行一些修改以使事情更有趣。此代码可以在书的示例代码中的`custom_results.ino`草图找到。

```
/*
* 自定义显示结果示例
*/
void show_data(char *query) {
column_names *cols;
int rows = 0;
char buffer[24];
Serial.print("从表中获取所有行 ... ");
// 执行查询
MySQL_Cursor *cur_mem = new MySQL_Cursor(&conn);
int res = cur_mem->execute(query);
if (!res) {
Serial.println("查询失败。");
return;
} else {
Serial.println("Ok.\n");
}
// 获取列并打印它们
cols = cur_mem->get_columns();
for (int f = 0; f < num_fields; f++) {
sprintf(buffer, COL_FORMAT, cols->fields[f]->name);
Serial.print(buffer);
}
Serial.println();
// 打印分隔符
for (int f = 0; f < num_fields; f++) {
Serial.print("----------  ");
}
Serial.println();
// 读取行并打印它们
row_values *row = NULL;
do {
row = cur_mem->get_next_row();
if (row != NULL) {
for (int f = 0; f < num_fields; f++) {
sprintf(buffer, COL_FORMAT, row->values[f]);
Serial.print(buffer);
}
Serial.println();
}
} while (row != NULL);
delete cur_mem;
}
```

请注意，你必须首先读取列。这是因为 MySQL 总是先发送列名，然后才发送任何行。一旦你读取了列，你就可以使用迭代器辅助方法读取行，直到没有返回行。

`get_columns()`方法返回一个指向特殊结构的指针，该结构包含字段数和一个字段数组，该数组也是一个特殊结构。这两个结构将在下面展示；你可以看到它们如何在列表 9-11 中使用。

```
// 获取字段的结构（最小实现）。
typedef struct {
char *db;
char *table;
char *name;
} field_struct;
// 存储结果集元数据的结构。
typedef struct {
int num_fields; // 实际字段数
field_struct *fields[MAX_FIELDS];
} column_names;
```

`get_next_row()`方法返回一个指向类似结构的指针，该结构包含一个字符串数组。这是因为从服务器返回的所有数据都以字符字符串的形式返回。如果你需要这样做，将值转换为其他数据类型取决于你。

以下是第二个结构：

```
// 存储行数据的结构。
typedef struct {
char *values[MAX_FIELDS];
} row_values;
```

你可能想知道为什么你必须进行内存清理。简而言之，为了使连接器尽可能轻量级，一些便利例程已被有意省略。一个例子是清除（释放）在读取列和行数据期间分配的内存。前面的示例显示了这些调用的正确位置。

注意

如果未能按照所示释放内存，将导致你的草图执行迅速恶化，并最终冻结或挂起。

一旦创建了这样的方法，你就可以在草图的任何地方使用它来执行和处理查询结果，如下所示：

```
const char TEST_SELECT_QUERY[] = "SELECT * FROM world.city LIMIT 10";
show_data(TEST_SELECT_QUERY);
```

如果你计划编写这样的方法将数据发送到其他地方，请小心使用代码的数量，并消除任何不必要的字符串和转换（浮点转换需要一个名为`dtostf()`的库，这可以将你的编译草图大小增加多达 2KB）。

如果你在 DHT22 示例之后执行此代码，你将在串行监视器中看到以下类似代码：

```
欢迎使用 MySQL 自定义 SELECT 示例！
启动 WiFi。
连接到网络
我的 IP 地址是：192.168.42.13
连接...
...尝试...
连接到服务器版本 8.0.18
从表中获取所有行 ... Ok。
id      temp_c   rel_humid
----------  ----------  ----------
540        23.5        39.6
541        23.5        39.6
542        23.5        39.7
543        23.5        39.6
544        23.5        39.6
545        23.5        39.6
546        23.5        39.6
547        23.5        39.6
548        23.5        39.6
```

### 示例：从数据库获取查找值

虽然前面的示例展示了如何处理用于显示大量数据的多个行的结果集，但查询数据库的更常见原因是返回用于在草图中的特定值或值集。通常，这是通过设计为返回单行查询来完成的。例如，它可以从查找表中返回特定值。

与前面的示例一样，你必须从列数据开始顺序处理结果集。对于此类查询，你不需要它，所以你只需忽略它。你仍然需要遍历行，因为结果集以特殊数据包终止，`get_next_row()`方法读取该数据包，并在遇到时返回`NULL`（表示没有更多行）。列表 9-12 显示了读取数据库中的单个值并使用它的代码。如果这个方法将被多次调用或从草图的多个地方调用，可以将其制作成一个单独的方法。

```
int get_data() {
row_values *row = NULL;
long head_count = 0;
// 初始化查询类实例
MySQL_Cursor *cur_mem = new MySQL_Cursor(&conn);
// 执行查询
cur_mem->execute(SELECT_SQL);
// 获取列（必需）但我们不使用它。
column_names *columns = cur_mem->get_columns();
// 读取行（我们只期望一个）
do {
row = cur_mem->get_next_row();
if (row != NULL) {
head_count = atol(row->values[0]);
}
} while (row != NULL);
// 删除游标也会释放使用的内存
delete cur_mem;
return head_count;
}
...
void setup() {
...
connect_to_mysql();
int count = get_data();
// 显示结果
Serial.print("纽约人口 = ");
Serial.println(count);
}
```

正如你所见，库支持处理返回结果集的查询的能力。这包括`SELECT`、`SHOW`和类似的命令。

如果你执行此示例，你应该看到以下输出或类似输出：

```
欢迎使用 MySQL 查找示例！
启动 WiFi。
连接到网络
我的 IP 地址是：192.168.42.13
连接...
...尝试...
连接到服务器版本 8.0.18
纽约人口 = 12886
```

然而，请注意（再次提醒），Arduino 平台在可用内存方面非常有限。构建包含多个复杂查询且返回大量结果集的草图可能会耗尽 Arduino 板（如 Uno 和 Leonardo）上的内存。如果你的草图很大，你可能需要考虑迁移到 Due 板。

## 组件购物清单

完成本章中的项目需要一些组件。所有这些组件都在前面的章节中使用过。它们列在表 9-2 中。

表 9-2

所需组件

| 项目 | 供应商 | 估计成本 USD | 需要数量 |
| --- | --- | --- | --- |
| Arduino Uno, Leonardo（任何支持护罩的） | 各种 | $25.00 及以上 | 1 |
| Arduino Ethernet 护罩 2 | [`www.sparkfun.com/products/11166`](http://www.sparkfun.com/products/11166) | $24.95 及以上 | 1 |
| Arduino WiFi 护罩 | [`www.sparkfun.com/products/13287`](http://www.sparkfun.com/products/13287) | $16.95 | 1 |
| 面板 | [`www.sparkfun.com/products/9567`](http://www.sparkfun.com/products/9567) | $5.95 | 1 |
| 面板跳线 | [`www.sparkfun.com/products/8431`](http://www.sparkfun.com/products/8431) | $3.95 | 1 |
| DHT22 | [`www.sparkfun.com/products/10167`](http://www.sparkfun.com/products/10167) | $9.95 | 1 |
| [`www.adafruit.com/products/385`](http://www.adafruit.com/products/385) |
| 150 欧姆电阻 | 各种 | 价格不一 | 1 |

## 摘要

使用 Connector/Arduino 库，你可以使你的传感器节点变得更加复杂。通过使你的传感器节点能够将数据保存到 MySQL 数据库中，你也通过使数据更容易访问并存储在非常可靠的地方（数据库服务器）来增强了你的监控解决方案。

在本章中，你了解了如何编写具有数据库功能的 Arduino 脚本，并对 Connector/Arduino 库进行了详细的介绍。掌握了这些知识，你就可以继续创建一个真实的传感器网络。在下一章中，你将利用前面章节积累的知识，使用 MySQL 数据库服务器、Arduino 聚合节点和无线传感器节点来创建你的第一个传感器网络。

脚注 1 2 3 4 5 6 7 8 9 10 11 12