

![](img/978-1-4842-3694-9_CoverFigure.jpg)

ISBN 978-1-4842-3693-2e-ISBN 978-1-4842-3694-9 [`doi.org/10.1007/978-1-4842-3694-9`](https://doi.org/10.1007/978-1-4842-3694-9) 美国国会图书馆控制号：2018952522 © Jesper Wisborg Krogh 2018 本作品受版权保护。出版商保留所有权利，无论是整体还是部分材料，特别是翻译、重印、重用插图、朗诵、广播、微缩胶片复制或任何其他物理方式复制，以及信息存储与检索的传输与电子改编、计算机软件，或现在已知或未来开发的类似或不同方法的权利。本书中可能出现商标名称、标识和图像。我们不会在每个商标名称、标识或图像出现时都使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，且无意侵犯商标。本书中使用的商品名称、商标、服务标志和类似术语，即使未被标识为商标，也不应被视为对其是否受专有权利保护的看法。尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能存在的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的担保。本书通过 Springer Science+Business Media New York 在全球图书贸易中发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家特拉华州公司。

*献给我的妻子 Ann-Margrete 和我的父母。*

引言

MySQL Connector/Python 是 Python 程序用于与 MySQL 通信的官方驱动程序。它由 Oracle 维护，是 MySQL 产品套件的一部分。它允许您从 Python 程序连接到 MySQL 数据库并执行查询。您可以选择多种 API，包括使用 SQL 语句或 NoSQL 接口的选项。

本书涵盖了高级用法和底层细节。当您读完本书的全部十章后，您将能够决定哪种 API 最适合您的项目，并能够使用它来执行 MySQL 查询、处理错误以及在出现问题时进行故障排除。

## 目标读者

本书是为需要将 MySQL 用作后端数据存储，或希望了解 MySQL Connector/Python 功能及其使用方法的开发者编写的。无需具备 MySQL Connector/Python 的先验知识。不过，熟悉数据库基础知识以及 SQL 和 Python 会是一个优势。

## 本书结构

各章分为四个部分。旅程从一些通用背景信息、MySQL Connector/Python 和 MySQL Server 的安装，以及为贯穿全书提供的示例程序做准备开始。接下来的两部分分别介绍 MySQL Connector/Python 中包含的主要 API：传统（经典）API 和新的 X DevAPI。最后一部分讨论如何处理错误以及如何进行故障排除。

### 第一部分 - 准备工作

第一部分仅包含一章：

1.  引言与安装 - 本章首先介绍 MySQL Connector/Python。然后介绍下载和安装它的过程。本章最后提供了为本书其余部分包含的示例程序设置 MySQL Server 实例的说明。

### 第二部分 - 传统 API

第二部分详细介绍了基于 Python 数据库 API 规范（PEP 249）的 MySQL Connector/Python API，这是从 Python 连接到 MySQL 时传统上使用的 API。这四章如下：

1.  连接到 MySQL – 使用 MySQL Connector/Python 的首要任务是连接到数据库实例。本章涵盖如何创建和配置连接。本章还包括对字符集和排序规则的讨论。

2.  基本查询执行 – 在本章中，您将开始执行查询。讨论分为两章；本章涵盖基本部分，包括返回单个结果集的简单查询、使用游标以及处理用户输入这一重要主题。

3.  高级查询执行 – 本章延续上一章的内容。它介绍了执行查询的更高级概念，例如处理多个结果集和从 CSV 文件加载数据。还重新讨论了连接属性，重点关注影响事务工作方式、查询行为等的选项。然后讨论了实用程序，例如测试连接是否仍然存活。最后，讨论了 C 扩展。

4.  连接池与故障转移 – MySQL Connector/Python 内置了对连接池和故障转移的支持。本章讨论如何设置和使用连接池，以及如何在当前 MySQL 实例不可用时故障转移到另一个 MySQL 实例。

### 第三部分 - X DevAPI

第三部分将重点转移到名为 X DevAPI 的新 API。该 API 已随 MySQL 8.0 达到通用可用状态，并提供了来自多种编程语言的统一访问。它包括对 NoSQL 和 SQL 访问的支持，以及对在 MySQL 文档存储中处理 JSON 文档的原生支持。这三章如下：

1.  X DevAPI – 本章介绍 X DevAPI，包括将 MySQL 用作文档存储和使用 SQL 表时共享部分的详细信息。它涵盖如何创建连接以及如何使用模式、语句和结果。

2.  MySQL 文档存储 – 虽然 MySQL 传统上是一个关系型 SQL 数据库，但 MySQL 文档存储允许您使用它来存储 JSON 文档。本章详细介绍如何使用 X DevAPI 处理集合和文档。

3.  SQL 表 – X DevAPI 也支持将 MySQL 与 SQL 表一起使用，既可以使用 NoSQL 接口，也可以执行 SQL 语句。本章解释如何将 X DevAPI 与 SQL 表一起使用。

### 第四部分 - 错误处理与故障排除

第四部分也是最后一部分涵盖了两个重要主题：错误处理和故障排除。这两章如下：

1.  错误处理 – 编写程序的一个重要部分是知道如何适当地处理错误。本章从 MySQL Server 和 MySQL Connector/Python 的角度涵盖错误，包括 MySQL 错误号、SQL 状态、锁问题以及发生错误时该怎么做。

2.  故障排除 – 在编写程序时，不可避免地会出现问题。可能会发生错误，或者查询可能不会返回预期结果。本章讨论如何查找有助于确定问题所在的信息，并提供了几个问题及其解决方案的示例。


## 下载代码

本书中示例的代码可在 Apress 网站 [`www.apress.com`](https://www.apress.com) 上获取。您可以在本书的信息页面 [`https://www.apress.com/gp/book/9781484236932`](https://www.apress.com/gp/book/9781484236932) 上找到相关链接。

致谢

我要感谢所有为本书的出版付出努力的人。Apress 团队再次提供了巨大的帮助，我尤其要感谢 Jonathan Gennick、Jill Balzano 和 Laura Berendson，这三位编辑在我为本书准备出版的过程中与我密切合作。

有几位人士在技术讨论中提供了宝贵的切磋意见。感谢 Charles Bell 进行了全面而迅速的技术审阅；他的评论一如既往地非常有用。与 Nuno Mariz、Israel Gomez Delgado 和 Philip Olson 的讨论也极具价值。

最后但同样重要的是，感谢我的妻子 Ann-Margrete 在我撰写本书期间的耐心与支持。

### 关于作者与关于技术审阅者

### 关于作者

### 关于技术审阅者

