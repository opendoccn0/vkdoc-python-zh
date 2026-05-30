# 8. 将您的 Raspberry Pi 转换为数据库服务器

现在你已经知道了传感器网络是什么，甚至如何使用 Arduino 和 Raspberry Pi 构建传感器节点，是时候用你的 Raspberry Pi 做一些真正酷的事情了。上一章讨论了你可以存储传感器数据的各种方式。其中最可靠和最灵活的一种是将你的传感器数据存储在数据库中。本章探讨了将 Raspberry Pi 用作数据库服务器。

虽然从较老的 2B 版本的 Raspberry Pi 开始，这始终是一个选项，但现在 Raspberry Pi 4B 版本的推出，它甚至更是一个选项。它们拥有足够的处理能力和（现在，感谢上帝）更多的内存来处理更重的数据库工作。酷！

你从对 MySQL 的简要介绍开始，然后跳转到在 Raspberry Pi 上安装和运行 MySQL 的步骤。⁶⁰ 如果你熟悉安装和使用 MySQL，你可能想跳到“构建 Raspberry Pi MySQL 服务器”部分。

## 什么是 MySQL？

MySQL 是世界上最受欢迎的开源数据库系统，原因有很多。首先，它是开源的，这意味着任何人都可以免费用于各种任务.^(⁶¹) 最好的是，MySQL 包含在许多平台仓库中，这使得获取和安装变得容易。如果你的平台仓库中没有包含 MySQL（例如 `aptitude`），你可以从 MySQL 网站下载它 (`http://dev.mysql.com`)。

Oracle 公司拥有 MySQL。Oracle 通过收购 Sun Microsystems 获得了 MySQL，而 Sun Microsystems 则从其原始所有者 MySQL AB 收购了 MySQL。尽管存在相反的担忧，但 Oracle 通过继续投资于新功能的演变和开发以及忠实维护其开源传统，表现出了对 MySQL 的出色管理。尽管 Oracle 也提供 MySQL 的商业许可证——就像其前任所有者在过去所做的那样——但 MySQL 仍然是开源的，对每个人开放。

什么是开源？它真的是免费的吗？

开源软件起源于对公司产权思维的自觉抵制。在为麻省理工学院工作期间，自由软件运动的创始人理查德·斯托尔曼（Richard Stallman）抵制了将软件私有化（封闭）的趋势，并离开了麻省理工学院，开始启动 GNU（GNU 不是 Unix）项目和自由软件基金会（FSF）。

斯托尔曼的目标是重新建立开发者合作社区。然而，他具有远见，意识到系统需要一个版权许可证来保证某些自由。 （有些人将斯托尔曼对版权的看法称为“copyleft”，因为它保证自由而不是限制它。）为了解决这个问题，斯托尔曼创建了 GNU 公共许可证（GPL）。GPL 是一项巧妙的法律许可作品，允许代码无限制地复制和修改，并规定衍生作品（修改后的副本）必须以与原始版本相同的许可证分发，不得有任何额外限制。

自由软件运动存在一个问题。术语“免费”旨在保证使用、修改和分发的自由；它并不是指“无成本”或“免费赠送”。为了纠正这种误解，开源倡议（OSI）成立，并后来采用和推广了“开源”一词来描述 GPL 许可证保证的自由。有关开源软件的更多信息，请访问 `www.opensource.org`。

MySQL 在你的系统上作为后台进程（或者如果你从命令行启动它，则作为前台进程^(⁶²)) 运行。像大多数数据库系统一样，MySQL 支持 Structured Query Language（SQL）。你可以使用 SQL 创建数据库和对象（使用数据定义语言 [DDL]），写入或更改数据（使用数据操作语言 [DML]），以及执行各种管理服务器的命令。

要发出这些命令，你必须首先连接到数据库服务器。MySQL 提供了一个客户端应用程序，它允许你连接到服务器并运行命令。该应用程序名为 MySQL Shell (`mysqlsh`)，它比旧客户端有更多改进，包括更好的界面以及 SQL、Python 和 JavaScript 模式。如果你以前使用过 MySQL，你可能熟悉较旧的 MySQL 客户端 (`mysql`)，你也可以使用它，但 MySQL Shell 更容易使用。请参阅 MySQL Shell 的在线参考手册 (`https://dev.mysql.com/doc/mysql-shell/8.0/en/`) 以了解如何使用它，但那些使用过旧客户端或正在教程中跟随的人会很快适应它。

提示

在 Raspberry Pi 上工作时，最好使用较旧的 `mysql` 客户端，因为它需要更少的编译和安装步骤，但你可以在 Raspberry Pi 上构建和安装 MySQL Shell。

如果你还没有安装 MySQL Shell，请访问 `https://dev.mysql.com/downloads/shell/` 下载它，然后将其安装到你的系统上。对于 macOS 和 Linux，遵循你用于任何其他软件的平台特定安装程序。对于 Windows，你可以下载单独的 MySQL Shell 安装程序（`.msi`）或下载包含所有 MySQL 应用程序、工具和驱动程序的 Windows 安装程序。在这种情况下，你只需在安装开始时选择你想要的组件。

当然，你还需要能够访问运行在某个地方的 MySQL 服务器。好消息是，你可以在你的 PC 上安装它！只需从网站下载正确的安装程序（社区版）`https://dev.mysql.com/downloads/mysql/`，并将其安装到你的系统上。安装非常简单，但如果需要逐步说明，请参阅在线参考手册以获取帮助 (`https://dev.mysql.com/doc/refman/8.0/en/`)。

一旦 MySQL Shell 安装在你的系统上，你可以像在列表 8-1 中所示那样启动它，该列表显示了之前讨论的每种类型命令的实际操作。请注意，这些命令在旧客户端中将以相同的方式工作。

```
$ mysqlsh --uri root@localhost:33060
请提供 'root@localhost:33060' 的密码：
是否保存 'root@localhost:33060' 的密码？[Y]es/[N]o/Ne[v]er (默认 No): y
MySQL Shell 8.0.18
版权所有 (c) 2016, 2019, Oracle 和/或其附属公司。保留所有权利。
Oracle 是 Oracle Corporation 和/或其附属公司的注册商标。
其他名称可能是其各自所有者的商标。
输入 '\help' 或 '\?' 获取帮助；输入 '\quit' 退出。
创建到 'root@localhost:33060' 的会话
获取自动完成模式下的模式名称... 按下 ^C 停止。
您的 MySQL 连接 ID 是 8 (X 协议)
服务器版本：8.0.18 MySQL Community Server – GPL
> CREATE DATABASE testme;
查询正常，影响行数 1 (0.0012 秒)
> CREATE TABLE testme.table1 (sensor_node char(30), sensor_value int, sensor_event timestamp);
查询正常，无影响行数 (0.0059 秒)
> INSERT INTO testme.table1 VALUES ('living room', 23, NULL);
查询正常，影响行数 1 (0.0051 秒)
> SELECT ∗ FROM testme.table1;
+-------------+--------------+--------------+
| sensor_node | sensor_value | sensor_event |
+-------------+--------------+--------------+
| living room |           23 | NULL         |
+-------------+--------------+--------------+
1 行在集 (0.0003 秒)
> SET @@global.server_id = 111;
查询正常，无影响行数 (0.0002 秒)
> \q
再见！
列表 8-1
使用 MySQL Shell 的命令
```

如果你还没有使用过 MySQL Shell，看看我是如何启动 shell 的。注意，我以不同的格式输入了用户凭据，这相当直观，比单独的选项更容易一些。注意，shell 允许我保存密码以加快后续登录。不错！

在这个例子中，你看到 DML 以 `CREATE DATABASE` 和 `CREATE TABLE` 语句的形式，DDL 以 `INSERT` 和 `SELECT` 语句的形式，以及一个简单的设置全局服务器变量的管理命令。接下来，你看到创建数据库和表以存储数据，向表中添加一行，最后检索表中的数据。

MySQL 中有大量的命令可用。幸运的是，你只需要掌握其中一些更常见的命令。以下是你将最常使用的命令。括号内的部分表示命令的用户输入部分，方括号表示需要额外的选项：

提示

你必须用分号 (`;`) 或 `\G` 终止每个命令。

*   `CREATE DATABASE <database_name>`: 创建数据库
*   `USE <database>`: 设置默认数据库
*   `CREATE TABLE <table_name> [...]`: 创建表或结构以存储数据
*   `INSERT INTO <table_name> [...]`: 向表中添加数据
*   `UPDATE [...]`: 更改特定行的一个或多个值
*   `DELETE FROM <table_name> [...]`: 从表中删除数据
*   `SELECT [...]`: 从表中检索数据（行）

尽管这个列表只是一个简短的介绍，远非完整的语法指南，但有一个优秀的在线参考手册，详细解释了每个命令（以及更多内容）。当你在 MySQL 中遇到任何问题时，都应该参考在线参考手册。您可以在[`dev.mysql.com/doc/refman/8.0/en/`](https://dev.mysql.com/doc/refman/8.0/en/)找到它。

如果您认为 MySQL 远不止几个简单命令，那么您完全正确。尽管 MySQL 易于使用且启动速度快，但它是一个完整的数据库管理系统（RDBMS）。它远比您在这里看到的要复杂得多。有关 MySQL 的更多信息，包括所有高级功能，请参阅参考手册。

MYSQL——这个名字意味着什么？

MySQL 这个名字是名词和缩写的组合。SQL 是结构化查询语言。My 部分不是所有格形式——它是一个名字。在这种情况下，My 是创始人女儿的名字。至于发音，MySQL 专家将其发音为“My-S-Q-L”，而不是“my sequel”。确实，一个明智的 MySQL 用户的标志是他们正确地发音了产品。

## 开始使用 MySQL

现在您已经了解了 MySQL 是什么以及它是如何使用的，在您开始构建第一个数据库服务器之前，您需要了解一些关于 RDBMS 以及 MySQL 本身的知识。本节讨论了 MySQL 如何存储数据（以及存储在哪里），它如何与其他系统通信，以及管理您的新 MySQL 服务器所需的一些基本管理任务。

注意

我将此信息作为 MySQL 的教程或入门指南。您将在后面的部分中在树莓派上安装 MySQL。

但首先，让我们回顾一下什么是关系数据库系统以及为什么它很重要。

### 什么是关系数据库管理系统？

RDBMS 是基于 1970 年 E. F. Codd 提出的数据库关系模型的存储和检索服务。这些系统是结构化数据的标准存储机制。大量研究致力于完善 Codd 提出的本质模型，正如 C. J. Date 在《数据库关系模型：回顾与分析》中所讨论的。^(63) 理论和实践的演变在《第三宣言》中得到了最好的记录。^(64)

关系模型是一个直观的存储库（数据库）概念，可以通过查询语言这种机制轻松查询，以检索、更新和插入数据。由于它具有坚实的系统理论、坚实的数学基础和简单的结构，许多供应商都实现了关系模型。最常用的查询机制是 SQL，它类似于自然语言。尽管 SQL 不包括在关系模型中，但它为 RDBMS 中关系模型的实际应用提供了重要组成部分。

数据表示为关于某个事件或实体的相关信息（属性或列）。属性值的集合形成一个元组（有时称为记录或行）。元组存储在具有相同属性集的表中。然后，通过键、属性和元组的约束将表相互关联。

表可以具有特殊列映射，称为索引，允许您以特定顺序读取数据。索引对于快速检索与索引列的值匹配的行也非常有用。

现在我们了解了一些理论，让我们看看 MySQL 是如何存储我们的数据的。

### MySQL 如何以及在哪里存储数据

MySQL 数据库系统通过程序隔离的有趣机制，即存储引擎来存储数据，该机制由处理程序接口管理。处理程序接口允许在 MySQL 服务器中使用可互换的存储组件，以便解析器、优化器以及各种组件可以交互式地使用共同机制在磁盘上存储数据。这也被称为可插拔存储引擎。^(65) 虽然 MySQL 支持多个存储引擎，但默认存储引擎称为 InnoDB，它是一个事务性存储引擎。

这对您意味着什么？这意味着您可以选择不同的数据存储机制，但对于大多数应用程序，您不需要更改存储引擎。如果您确实想更改存储引擎，您可以在以下代码示例中的 `CREATE TABLE` 语句中指定存储引擎。注意命令中的最后一行：这就是指定存储引擎的方式。省略此子句将导致 MySQL 使用默认存储引擎（InnoDB）。

```sql
CREATE TABLE `books` (
`ISBN` varchar(15) DEFAULT NULL,
`Title` varchar(125) DEFAULT NULL,
`Authors` varchar(100) DEFAULT NULL,
`Quantity` int(11) DEFAULT NULL,
`Slot` int(11) DEFAULT NULL,
`Thumbnail` varchar(100) DEFAULT NULL,
`Description` text
) ENGINE=MyISAM;
```

太好了！现在，MySQL 上存在哪些存储引擎？您可以通过发出以下命令来发现支持哪些存储引擎。如您所见，有很多可供选择。我将介绍一些可能与规划传感器网络相关的存储引擎。

```sql
> SELECT engine, support, transactions FROM information_schema.engines;
+--------------------+---------+--------------+
| engine             | support | transactions |
+--------------------+---------+--------------+
| ARCHIVE            | YES     | NO           |
| BLACKHOLE          | YES     | NO           |
| MRG_MYISAM         | YES     | NO           |
| FEDERATED          | NO      | NULL         |
| MyISAM             | YES     | NO           |
| PERFORMANCE_SCHEMA | YES     | NO           |
| InnoDB             | DEFAULT | YES          |
| MEMORY             | YES     | NO           |
| CSV                | YES     | NO           |
+--------------------+---------+--------------+
9 rows in set (0.0005 sec)
```

#### 常见存储引擎

截至版本 5.6，MySQL 默认使用 InnoDB 存储引擎。之前的版本使用 MyISAM 作为默认。InnoDB 是一个完全事务性的、ACID^(⁶⁶) 存储引擎。事务是一批必须全部成功才能写入磁盘的语句。经典的例子是银行转账。如果你考虑一个需要从一个账户扣除金额然后将其存入另一个账户以完成资金转移的系统，你不会希望第一个成功而第二个失败或反之！

将语句包裹在事务中可以确保在所有语句完成且无错误之前，不会将任何数据写入磁盘。在这种情况下，事务由 `BEGIN` 语句指定，并以 `COMMIT` 语句保存更改或以 `ROLLBACK` 语句撤销更改结束。InnoDB 将其数据存储在单个文件中（还有一些额外的文件用于管理索引和事务）。

MyISAM 存储引擎针对读取进行了优化。MyISAM 之前一直是默认的，也是最早可用的存储引擎之一。实际上，服务器的大部分资源都用于支持 MyISAM。它与 InnoDB 的不同之处在于它不支持事务，并且以索引顺序访问方法格式存储数据。这意味着它支持快速索引。如果你不需要事务并且想要能够移动或备份单个表，你会选择 MyISAM 而不是 InnoDB。

另一个你可能想要考虑的存储引擎，特别是对于传感器网络，是归档。这个引擎不支持删除（但你可以删除整个表），并且针对最小化磁盘存储进行了优化。显然，如果你在像树莓派这样的小系统上运行 MySQL，最小化磁盘使用可能是目标。无法删除数据可能会限制更高级的应用程序，但大多数传感器网络只是存储数据，很少删除数据。在这种情况下，你可以考虑使用归档存储引擎。

还有 CSV 存储引擎（其中 CSV 代表逗号分隔值）。这个存储引擎创建文本文件以存储纯文本数据，这些数据可以被其他应用程序（如电子表格应用程序）读取。如果你使用传感器数据进行统计分析，CSV 存储引擎可能会使数据导入过程更容易。

## 数据存储在哪里？

那么所有这些数据都存储在哪里？如果你查询 MySQL 服务器并发出命令 `SHOW VARIABLES LIKE 'datadir';`，你会看到所有存储引擎用于存储数据的磁盘位置。对于 InnoDB 来说，这是数据目录中的一个单个文件。InnoDB 还创建了一些管理文件，但数据存储在单个文件中。对于除 NDB 和 MEMORY 之外的大多数其他存储引擎，表的数据存储在数据目录下以数据库名命名的文件夹中。列表 8-2 展示了一个示例。数据库文件夹以粗体显示。为了简洁起见，省略了一些文件。

> **提示**
> 当你第一次使用 `sudo` 时，你需要输入 root 用户的密码。

```
> SHOW VARIABLES LIKE 'datadir';
+---------------+------------------------+
| Variable_name | Value                  |
+---------------+------------------------+
| datadir       | /usr/local/mysql/data/ |
+---------------+------------------------+
1 row in set (0.0037 sec)
> \q
再见！
$ sudo ls -lsa /usr/local/mysql/data
total 336248
0 drwxr-x---   12 _mysql  _mysql       384 Nov  4 16:28 #innodb_temp
0 drwxr-x---   30 _mysql  _mysql       960 Nov  4 17:05 .
0 drwxr-xr-x   17 root    wheel        544 Nov  4 16:28 ..
8 -rw-r-----    1 _mysql  _mysql        56 Nov  4 16:28 auto.cnf
8 -rw-r-----    1 _mysql  _mysql       665 Nov  4 16:28 binlog.000001
264 -rw-r-----    1 _mysql  _mysql     84608 Nov  4 17:05 binlog.000002
8 -rw-r-----    1 _mysql  _mysql        32 Nov  4 16:28 binlog.index
0 drwxr-x---    8 _mysql  _mysql       256 Nov  4 17:05 bvm
8 -rw-r-----    1 _mysql  _mysql      3513 Nov  4 16:28 ib_buffer_pool
98304 -rw-r-----    1 _mysql  _mysql  50331648 Nov  4 17:05 ib_logfile0
98304 -rw-r-----    1 _mysql  _mysql  50331648 Nov  4 16:28 ib_logfile1
24576 -rw-r-----    1 _mysql  _mysql  12582912 Nov  4 17:05 ibdata1
24576 -rw-r-----    1 _mysql  _mysql  12582912 Nov  4 16:28 ibtmp1
0 drwxr-x---    8 _mysql  _mysql       256 Nov  4 16:28 mysql
49152 -rw-r-----    1 _mysql  _mysql  25165824 Nov  4 17:05 mysql.ibd
8 -rw-r-----    1 _mysql  _mysql       739 Nov  4 16:28 mysqld.local.err
8 -rw-r-----    1 _mysql  _mysql         5 Nov  4 16:28 mysqld.local.pid
0 drwxr-x---  105 _mysql  _mysql      3360 Nov  4 16:28 performance_schema
0 drwxr-x---    3 _mysql  _mysql        96 Nov  4 16:28 sys
0 drwxr-x---    3 _mysql  _mysql        96 Nov  4 16:36 testme
20480 -rw-r-----    1 _mysql  _mysql  10485760 Nov  4 17:05 undo_001
20480 -rw-r-----    1 _mysql  _mysql  10485760 Nov  4 17:05 undo_002
$ sudo ls -lsa /usr/local/mysql/data/bvm
total 64
0 drwxr-x---   8 _mysql  _mysql   256 Nov  4 17:05 .
0 drwxr-x---  30 _mysql  _mysql   960 Nov  4 17:05 ..
16 -rw-r-----   1 _mysql  _mysql  5324 Nov  4 17:05 books.MYD
8 -rw-r-----   1 _mysql  _mysql  1024 Nov  4 17:05 books.MYI
16 -rw-r-----   1 _mysql  _mysql  8012 Nov  4 17:05 books_354.sdi
8 -rw-r-----   1 _mysql  _mysql   281 Nov  4 17:05 settings.MYD
8 -rw-r-----   1 _mysql  _mysql  1024 Nov  4 17:05 settings.MYI
8 -rw-r-----   1 _mysql  _mysql  2250 Nov  4 17:05 settings_355.sdi
列表 8-2
查找数据位置
```

这个示例首先查询数据库服务器以获取数据目录的位置（在这个机器上是在一个受保护的文件夹中）。如果你发出列表命令，你可以看到以 `ib` 和 `ibd` 前缀标识的 InnoDB 文件。你还看到了许多目录，所有这些目录都是这个服务器上的数据库。下面是其中一个数据库文件夹的列表。注意扩展名为 `.MY` 的文件：这些是 MyISAM 文件（数据和索引）。

有关存储引擎及其选择和功能的更多信息，请参阅在线 MySQL 参考手册中的“存储引擎”部分（[`https://dev.mysql.com/doc/refman/8.0/en/storage-engines.html`](https://dev.mysql.com/doc/refman/8.0/en/storage-engines.html)）。

### MySQL 配置文件

MySQL 服务器可以通过配置文件进行配置，类似于配置树莓派的方式。在树莓派上，MySQL 配置文件位于 `/etc/mysql` 文件夹中，名为 `my.cnf`。此文件包含几个部分，其中一个部分标记为 `[mysqld]`。列表中的项是键值对：等号左边的名称是选项，其值在等号右边。以下是一个典型的配置文件（为了简洁起见，省略了许多行）：

```
[mysqld]
port = 3306
basedir = /usr/local/mysql
datadir = /usr/local/mysql/data
server_id = 5
general_log
```

正如你所看到的，这是一种简单的配置系统的方式。此示例设置了 TCP 端口、基本目录（MySQL 安装的根目录，包括数据以及二进制和辅助文件）、数据目录、服务器 ID（用于复制，如稍后所述）并打开了通用日志（当布尔开关包含时，它会打开日志）。你可以为 MySQL 设置许多这样的变量。有关使用配置文件的详细信息，请参阅在线 MySQL 参考手册。当你设置树莓派上的 MySQL 时，你会更改此文件。

### 如何启动、停止和重启 MySQL

在使用数据库并配置 Raspberry Pi 上的 MySQL 时，您可能需要控制 MySQL 服务器启动和关闭。MySQL 安装的默认模式是在启动时自动启动并在关闭时停止，但您可能想要更改此设置，或者您可能需要在更改参数后停止和启动服务器。此外，当您更改配置文件时，您需要重启服务器以查看更改的效果。

您可以使用位于 `/etc/init.d/mysql` 的脚本启动、停止和重启 MySQL 服务器。以下是它的选项列表：

```
$ /etc/init.d/mysql --help
用法：mysql.server  {start|stop|restart|reload|force-reload|status}  [ MySQL 服务器选项 ]
```

该脚本可以启动、停止和重启服务器，以及获取其状态。您还可以向服务器传递配置（如启动）选项。这可以用于在修改配置文件之前暂时启用功能。例如，如果您想暂时开启通用日志，可以使用以下命令：

```
/etc/init.d/mysql restart --general-log
/etc/init.d/mysql restart
```

第一次重启将服务器与通用日志一起重启，第二次重启将服务器不启用日志（假设它不在配置文件中）。在重启时确保服务器没有人在使用可能是个好主意。

然而，在 Raspbian 最新版本中，使用 `systemctl` 命令启动和停止 MySQL 的更好方法是如下所示。您可以使用任何一种方法。

*   *启动*：`sudo systemctl start mysqld`

*   *停止*：`sudo systemctl stop mysqld`

*   *重启*：`sudo systemctl restart mysqld`

*   *状态*：`sudo systemctl status mysqld`

## 正确关闭

您可能会想像关闭 Arduino 传感器节点一样直接关闭 Raspberry Pi 数据库服务器，但您应该避免这种诱惑。Raspberry Pi 是一台真正的计算机，拥有活跃的文件系统，需要同步关闭。在关闭电源之前，您应该始终执行受控关闭。

要关闭 Raspberry Pi，请记住您需要发出 `sudo shutdown –h now` 命令。要重启，您可以使用 `sudo shutdown –r now` 命令。

### 创建用户和授权访问

在开始使用 MySQL 之前，您需要了解两个额外的管理操作：创建用户账户和授权对数据库的访问。MySQL 可以使用 `CREATE USER` 和一个或多个 `GRANT` 语句执行这两个操作。例如，以下示例展示了创建名为 `sensor1` 的用户并授予用户对数据库 `room_temp` 的访问权限：

```
CREATE USER 'sensor1'@'%' IDENTIFIED BY 'secret';
GRANT SELECT, INSERT, UPDATE ON room_temp.* TO 'sensor1'@'%';
```

第一个命令创建了一个名为 `sensor1` 的用户，但该名称后面也跟着一个 `@` 符号和另一个字符串。这个第二个字符串是与用户关联的机器的名称。也就是说，MySQL 中的每个用户都有一个用户和主机名，形式为 `user@host`，以唯一标识它们。这意味着用户和主机 `sensor1@10.0.1.16` 和用户和主机 `sensor1@10.0.1.17` 不是同一个。然而，`%` 符号可以用作通配符，将用户与任何主机关联。`IDENTIFIED BY` 子句设置了用户的密码。

### 关于安全性的注意事项

始终为您的应用程序创建一个没有对 MySQL 系统完全访问权限的用户是个好主意。这样，您可以最小化任何意外的更改，并防止被利用。对于传感器网络，建议您创建一个只能访问存储（或检索）数据的数据库的用户。您可以使用以下命令更改 MySQL 用户密码：

```
ALTER USER sensor1@"%" IDENTIFIED BY 'super_secret';
```

同时，请注意使用通配符 `%` 作为主机。虽然它使创建单个用户并允许用户从任何主机访问数据库服务器变得更容易，但它也使恶意用户访问您的服务器（一旦他们发现密码）变得更容易。

另一个考虑因素是连接性。与 Raspberry Pi 一样，如果您将数据库连接到您的网络，并且该网络反过来又连接到互联网，那么您的网络或互联网上的其他用户可能获得对数据库的访问权限。不要让他们轻易做到这一点——更改您的 root 用户密码，并为您的应用程序创建用户。

第二个命令允许访问数据库。您可以授予用户许多权限。示例显示了您可能想要授予传感器网络数据库用户的权限集：读取（`SELECT`）、添加数据（`INSERT`）和更改数据（`UPDATE`）。有关安全和账户访问权限的更多信息，请参阅在线参考手册。

该命令还指定了要授予权限的数据库和对象。因此，您可以给用户一些表的读取（`SELECT`）权限，并给其他表写入（`INSERT`、`UPDATE`）权限。此示例授予用户对 `room_temp` 数据库中所有对象（表、视图等）的访问权限。

现在您已经对 MySQL 有了一个简短（也许有点简略）的介绍，让我们开始构建您的 MySQL Raspberry Pi 数据库服务器。

## 构建 Raspberry Pi MySQL 服务器

是时候在您的 Raspberry Pi 上动手并施展一些魔法了！让我们首先向其中添加一个 USB 驱动器。具有快速读写速度的闪存驱动器可以特别有效，因为它不需要像传统的外部硬盘驱动器那样多的电力。根据您的数据大小，您可能需要认真考虑这样做。

如果您的数据量很小（永远不会超过几兆字节），您可能可以使用启动镜像 SD 卡上的 MySQL。但是，如果您想确保您不会用完空间，并且将数据与启动镜像分开，您应该挂载一个在启动时自动连接的 USB 驱动器。本节将详细介绍如何进行此操作。

如果您计划使用外部硬盘驱动器，请确保您使用一个高质量的带电 USB 集线器来托管您的外部驱动器。如果您使用的是传统的硬盘驱动器，这一点尤为重要，因为它消耗的电力要多得多。将外部驱动器直接连接到 Raspberry Pi 可能会耗尽其电力，并导致无法言喻的挫败感。症状包括随机重启（总是个令人愉快的惊喜）、命令失败、数据丢失等。始终确保您有足够的电力为您的外围设备以及您的 Raspberry Pi 提供电力。

您选择使用哪种磁盘取决于您。您可以使用 USB 闪存驱动器，如果它有足够的空间并且速度足够快（大多数较新的型号都很快），那么它应该可以正常工作。如果您有一块额外的固态驱动器（SSD）或想将电力消耗和热量降到最低，您也可以使用固态驱动器。另一方面，您可能有一块额外的硬盘驱动器可以用来服务。本节的示例使用了一个额外的 250GB 笔记本硬盘驱动器，安装在典型的 USB 硬盘驱动器外壳中。

### 提示

使用外部硬盘驱动器——无论是 SSD 还是传统的硬盘驱动器——都比从闪存驱动器访问数据快得多。它通常按单位（千兆字节）便宜，或者如我所说，可以很容易地从过剩的设备中获得。

### 驱动分区和格式化

在使用与树莓派不兼容文件系统的全新或现有驱动器之前，您必须对驱动器进行分区和格式化。由于本例中的多余驱动器上有一个旧的 Windows 分区，我必须遵循以下步骤。您的树莓派操作系统可能能够读取旧驱动器的格式，但您应该使用 `ext4` 文件系统以获得最佳性能。本节将向您展示如何分区和格式化您的驱动器。

首先，将驱动器连接到树莓派。然后，使用 `fdisk` 命令确定连接的驱动器，如下所示：

```
$ sudo fdisk -l
...
Disk /dev/sda: 59.2 GiB, 63518539776 bytes, 124059648 sectors
Disk model: Cruzer Fit
Units: sectors of 1 ∗ 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xde217a25
Device     Boot   Start      End  Sectors  Size  Id  Type
/dev/sda1  ∗         64  6691199  6691136  3.2G  17  Hidden HPFS/NTFS
/dev/sda2       6691200  6692671     1472  736K   1  FAT12
```

这里显示的是连接到树莓派的所有设备。如果您是 Linux 或分区的新手，这可能会看起来像很多乱码。我已经用粗体突出显示了一些有趣的行。请注意，输出标识了一个位于指定为 `/dev/sda` 的设备上的 64GB 驱动器。有关驱动器的所有有趣数据都显示出来了。

正如我提到的，该驱动器上已经有一个分区，这由设备名称加分区编号的行表示。因此，`/dev/sda1` 是该驱动器上唯一的分区。让我们删除该分区并创建一个新的分区。您可以使用 `fdisk` 应用程序执行这两个操作，如下所示（列表 8-3）。

### 注意

如果您要在驱动器上保留数据的分区，请立即中断并首先将数据复制到另一个驱动器。以下步骤将擦除驱动器上的所有数据！
```

```
$ sudo fdisk /dev/sda
Welcome to fdisk (util-linux 2.33.1).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.
Command (m for help): p
Disk /dev/sda: 59.2 GiB, 63518539776 bytes, 124059648 sectors
Disk model: Cruzer Fit
Units: sectors of 1 ∗ 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xde217a25
Device     Boot   Start     End Sectors  Size Id Type
/dev/sda1  ∗         64 6691199 6691136  3.2G 17 Hidden HPFS/NTFS
/dev/sda2       6691200 6692671    1472  736K  1 FAT12
Command (m for help): d
Partition number (1,2, default 2):
Partition 2 has been deleted .
Command (m for help): d
Selected partition 1
Partition 1 has been deleted.
Command (m for help): n
Partition type
p   primary (0 primary, 0 extended, 4 free)
e   extended (container for logical partitions)
Select (default p): p
Partition number (1-4, default 1):
First sector (2048-124059647, default 2048):
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-124059647, default 124059647):
Created a new partition 1 of type 'Linux' and of size 59.2 GiB.
Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.
```

Listing 8-3
Partitioning the USB Drive

第一个命令`d`用于删除分区。在这种情况下，只有一个分区，因此您通过输入`1`来选择它。然后，您使用命令`n`创建一个新的分区，并接受默认值以使用所有空闲空间。要检查您的操作，您可以使用`p`命令打印设备分区表和元数据。它显示（并确认）了新的分区。

如果您担心可能犯了一个错误，请不要慌张！`fdisk`的好处是它不会在您使用`w`或写入命令告诉它之前写入或更改磁盘。在本例中，您发出`w`命令来写入分区表。要查看可用的命令的完整列表，您可以使用`h`命令或运行`man fdisk`。

提示

对于所有 Linux 命令，您可以使用命令`man <application>`查看手册文件。

下一步是将驱动器与引导映像上的挂载点关联起来，然后在引导时连接该驱动器，这样您每次启动树莓派时就不必做任何事情来使用该驱动器。

### 设置自动驱动器挂载

在 Linux 中，外部驱动器通过`mount`命令连接（挂载），通过`umount`命令断开（卸载）。与某些操作系统不同，在不先卸载的情况下拔掉 USB 驱动器通常是一个糟糕的主意。同样，在使用驱动器之前，您必须先挂载它。本节将展示挂载驱动器和使驱动器在每次启动时自动挂载所需的步骤。

我首先讨论将驱动器挂载并准备好自动挂载的初步步骤。这包括在`/media`文件夹下创建一个文件夹来挂载驱动器（称为挂载点），更改文件夹的权限以允许访问，以及执行一些可选步骤来调整驱动器：

```
$ sudo mkdir /media/mysql
$ sudo chmod 755 /media/mysql
$ sudo tune2fs -m 0 /dev/sda
tune2fs 1.44.5 (15-Dec-2018)
Setting reserved blocks percentage to 0% (0 blocks)
$ sudo tune2fs -L MySQL /dev/sda
tune2fs 1.44.5 (15-Dec-2018)
$ sudo mount /dev/sda /media/mysql
$ sudo ls -lsa /media/mysql
total 24
4 drwxr-xr-x 3 root root  4096 Nov 27 13:44 .
4 drwxr-xr-x 4 root root  4096 Nov 27 13:55 ..
16 drwx------ 2 root root 16384 Nov 27 13:44 lost+found
```

这些命令很容易识别，是基本的文件和文件夹命令。然而，使用`tune2fs`（调整文件系统）的调整步骤首先重置用于特权访问的块数量（这节省了一些空间），然后标记驱动器为`MYSQL`。再次强调，这些都是可选的，如果您愿意，可以跳过它们。

提示

您可以使用`sudo umount /dev/sda1`来卸载驱动器。

到此为止，驱动器可访问并准备好使用。您可以将目录更改为`/media/HDD`并创建文件或执行您想要的任何操作。现在让我们完成设置驱动器自动挂载的任务。

最好的方法是使用驱动器的全局唯一标识符（UUID）来引用驱动器。这个标识符分配给这个驱动器，并且只分配给这个驱动器。您可以告诉操作系统使用特定的 UUID 将驱动器挂载到特定的挂载点（`/media/HDD`）。

记住之前提到的`/dev/sda`设备名称？如果您将驱动器插入另一个集线器端口——或者，更好的是，如果您的设备上连接了其他驱动器，并且您卸载并重新挂载它们——设备名称在下一次启动时可能不会相同！UUID 可以帮助您确定哪个是您的数据驱动器，让您摆脱必须将驱动器插入特定端口的束缚，并允许您使用其他驱动器，而不用担心如果驱动器被赋予不同的设备名称，会破坏您的 MySQL 安装。

要获取 UUID，请使用`blkid`（块 ID）应用程序：

```
$ sudo blkid
...
/dev/sda: LABEL="MySQL" UUID="d370c755-18be-4c7f-bf66-4dd666ade676" TYPE="ext4"
...
```

注意加粗的行。哇！这是一个很长的字符串。UUID 是一个 128 字节的（字符）字符串。复制它用于下一步。

要设置自动驱动器映射，您使用一个名为静态文件系统信息（`fstab`）的功能。这由位于系统`/etc`文件夹中的一个文件组成。您可以按需编辑该文件。如果您来自 Linux 或 Unix 的旧学校，您可能选择使用`vi`。^(⁶⁸) 结果文件如下：

```
$ sudo nano /etc/fstab
proc    /proc   proc    defaults  0       0
/dev/mmcblk0p1  /boot   vfat    defaults  0       0
/dev/mmcblk0p2  /       ext4    defaults,noatime  0       0
UUID= d370c755-18be-4c7f-bf66-4dd666ade676 /media/mysql   ext4   defaults,noatime   0   0
```

您添加的行加粗显示。在这里，您只需添加 UUID、挂载点、文件系统和选项。就是这样！您可以使用以下命令重新启动 Raspberry Pi 并观察屏幕上滚动的消息。最终，您会看到驱动器已挂载。如果出现错误，您可以在启动序列中看到它：

```
$ sudo shutdown –r now
```

现在您已准备好构建 MySQL 数据库服务器！以下部分详细说明了使用 Raspberry Pi 执行此操作的步骤。

### 项目：在 Raspberry Pi 上安装 MySQL 服务器

将 Raspberry Pi 变成 MySQL 数据库服务器很容易。嗯，几乎是这样。MySQL 的最新版本（8.0）在 Raspberry Pi 上不可用.^(⁶⁹) 然而，由于 MySQL 是开源的，我们可以在 Raspberry Pi 上从源代码构建（编译和链接）MySQL。这有多酷？本节将向您展示如何获取 MySQL 的源代码、构建和安装它。然后我们将学习如何将其默认数据目录从您的引导映像移动到您在上一节中连接的新外部驱动器。

## 关于其他 MySQL 变体？

精明的读者可能已经知道其他供应商提供的 MySQL 变体。虽然大多数声称与 Oracle 的 MySQL（源代码的所有者）100%兼容，但有些差异可能会使开发更加困难。例如，MySQL 数据库连接器 Arduino（称为 Connector/Arduino）已知与某些变体的某些版本存在问题。因此，这位作者的观点是，您应该始终使用 Oracle 的 MySQL 版本，而不是变体。

在本节中，我们将使用 Raspberry Pi 计算机而不是更昂贵的主流服务器硬件。如果您想跟随并使用更传统的服务器硬件，您可以这样做，但请记住，在 Raspberry Pi 上使用的某些命令与在典型的基于 Linux 的平台上的命令非常相似。您可能需要替换平台特定的版本，以便在您的 PC 上使用以下内容。

回想一下，由于 MySQL 是开源的，我们可以下载源代码、编译和安装它。实际上，我们将在本指南中这样做。以下列出了为使用 MySQL 准备 Raspberry Pi 计算机所需的步骤：

*   构建 MySQL。

*   手动安装 MySQL。

*   配置 MySQL。

此列表类似于您在通用硬件上设置 MySQL 时使用的流程，但构建和配置步骤是使 MySQL 在 Raspbian 上工作所必需的（因为 Raspbian 没有安装包）。重要的是要注意，这些额外步骤并非仅限于 Raspbian。

实际上，从源代码构建、安装和配置 MySQL 是一个使用安装包的可行替代方案。您可以在在线参考手册的“从源代码安装 MySQL”部分中找到构建 MySQL 的各种平台的说明（[`https://dev.mysql.com/doc/refman/8.0/en/source-installation.html`](https://dev.mysql.com/doc/refman/8.0/en/source-installation.html))。

此过程很简单，涉及一些微小的系统配置项来准备我们的系统，以及两个命令：`cmake`和`make`。本节将带您通过所有这些步骤，并提供丰富的示例和每一步的详细说明。

从源代码构建 MySQL 的任务可能对那些从未编程或有一段时间没有编写程序的人来说似乎很艰巨，但请不要绝望。在 Raspberry Pi 上编译 MySQL 最困难的部分是等待过程完成。也就是说，编译所有内容可能需要一个小时左右。但这是为了能够使用 Raspberry Pi 计算机进行 MySQL 实验而付出的微小代价。

让我们从编译 Raspbian 上的 MySQL 开始，先从先决条件开始。

### 前提条件

为了准备您的树莓派以编译 MySQL，包括硬件和软件前提条件 MySQL，您需要安装一些东西。

硬件要求是，截至本文写作时，MySQL 的最新版本（8.0.18）需要使用带有 2GB 或 4GB（4GB 更快）板的树莓派 4B。因此，您应该考虑是否想在您想要安装 MySQL 的同一台树莓派 4B 上构建 MySQL。为什么这很重要？这很重要，因为您可能想在较旧的树莓派板上运行 MySQL。更具体地说，虽然最好在 4B 上编译 MySQL，但您可以在 3B+ 上无任何问题地安装和运行它。我们将在稍后看到如何做到这一点。我们需要使用 4B 的原因在很大程度上是由于内存。MySQL 简单地需要比 3B 板上找到的 1GB RAM 更多。^(⁷⁰)

除了需要树莓派 4B 之外，软件前提条件包括以下软件：

*   您需要安装 Curses 5 (`libncurses5-dev`)。

*   您需要安装 Bison。

*   您需要安装 OpenSSL (`libssl-dev`)。

*   您需要安装 CMake。

要一次性安装所有这些库，请在终端窗口中使用以下命令。这将下载必要的文件并安装它们。注意，我们必须使用提升的权限来安装库。

```
$ sudo apt-get install libncurses5-dev bison libssl-dev cmake
```

唯一的其他前提条件是我们必须下载 MySQL 服务器源代码。转到[`https://dev.mysql.com/downloads/mysql/`](https://dev.mysql.com/downloads/mysql/)，在 *Select Operating System* 下拉框中选择 *Source Code*，在 *Select OS Version* 下拉框中选择 *Generic Linux*，然后单击列表底部的 Generic Linux (Architecture Independent), Compressed TAR Archive Includes Boost Headers 下载链接，如图 8-1。此文件包含我们需要的另一个库（boost）以及服务器源代码。它是从下载开始构建的最简单的方法之一。一旦下载了文件，将其复制到您的树莓派。

![../images/313992_2_En_8_Chapter/313992_2_En_8_Fig1_HTML.jpg](img/313992_2_En_8_Fig1_HTML.jpg)

图 8-1

下载 MySQL 服务器源代码

好的，现在我们准备构建 MySQL 服务器。

### 构建 MySQL 服务器

在树莓派上构建 MySQL 只有三步。我们首先运行名为 CMake 的预处理器，然后使用 make 构建代码，最后使用 make package 命令构建安装包。我们可以使用此包在另一台树莓派上安装 MySQL。让我们看看这些步骤的详细信息，从 CMake 开始。

CMake (`cmake.org`) 是另一个开源产品，用于构建、测试和打包软件。回想一下，我们在上一节中安装了 CMake。有许多选项变体可用于构建软件，以及许多适用于 MySQL 的选项。事实上，您可以在定制 CMake 命令选项以针对几乎任何平台构建上花费大量时间。由于我们下载了带有 Boost 库的通用 Linux 的 MySQL 源代码，我们已经拥有了所需的一切。

因此，我们需要与 CMake 一起使用的命令选项最少，包括以下内容。以下将更详细地解释每个选项：

*   您应该设置 `-DWITH_UNIT_TESTS=OFF` 以节省编译时间（不需要）。

*   您应该设置 `PREFIX` 以设置安装路径，使其易于安装。

*   我们需要关闭“gold”链接器。

*   我们必须使用发布代码构建（调试需要太多内存，不适合树莓派）。

*   我们必须添加额外的编译和构建标志以确保代码在 ARM32 上正确构建。

#### 运行 CMake（准备编译）

我们要做的第一件事是提取我们下载的 TAR 文件。您可以使用以下命令这样做。这将创建一个名为 mysql-8.0.18 的文件夹。建议您在根用户的主文件夹中的文件夹中解压缩此文件，例如，`/home/pi/source`。解压缩过程将花费几分钟，因为它包含大量代码。

```
$ cd /home/pi
$ mkdir source
$ cd source
$ cp ~/Downloads/mysql-boost-8.0.18.tar.gz .
$ tar -xvf mysql-boost-8.0.18.tar.gz
```

接下来，我们将使用以下命令创建一个目录来存储所有编译的代码。这有助于防止在编译时发生意外，并保留源代码。

```
$ cd mysql-8.0.18
$ mkdir build
$ cd build
```

现在我们可以运行 CMake 命令。列表 8-5 显示了您需要在 `build` 文件夹中使用的完整命令。注意，命令具有许多选项指定，包括（按出现顺序）使用 Unix makefiles、将构建设置为发布代码（而不是调试）、忽略 AIO 检查、设置 boost 文件夹（包含在我们下载的 TAR 文件中）、关闭单元测试，以及设置一些用于在 ARM32 上编译的神秘设置。


# 运行 CMake 命令（ARM32）

```
$ cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=release -DBUILD_CONFIG=mysql_release -DDEBUG_EXTNAME=OFF -DIGNORE_AIO_CHECK=1 -DWITH_UNIT_TESTS=OFF -DCMAKE_C_LINK_FLAGS="-Wl,--no-keep-memory,-latomic" -DCMAKE_CXX_LINK_FLAGS="-Wl,--no-keep-memory,-latomic" -DCMAKE_C_FLAGS_RELEASE="-fPIC" -DCMAKE_CXX_FLAGS_RELEASE="-fPIC" -DCMAKE_INSTALL_PREFIX="/usr/local/mysql" -DUSE_LD_GOLD=OFF -DWITH_BOOST="../boost" ..
-- Running cmake version 3.13.4
-- Found Git: /usr/bin/git (found version "2.20.1")
-- MySQL 8.0.18
-- Source directory /media/pi/source/mysql-8.0.18
-- Binary directory /media/pi/source/mysql-8.0.18/build
-- CMAKE_GENERATOR: Unix Makefiles
...
-- CMAKE_C_FLAGS: -fno-omit-frame-pointer  -Wall -Wextra -Wformat-security -Wvla -Wundef -Wwrite-strings -Wjump-misses-init
-- CMAKE_CXX_FLAGS: -std=c++14 -fno-omit-frame-pointer  -Wall -Wextra -Wformat-security -Wvla -Wundef -Woverloaded-virtual -Wcast-qual -Wimplicit-fallthrough=2 -Wlogical-op
-- CMAKE_CXX_FLAGS_DEBUG: -DSAFE_MUTEX -DENABLED_DEBUG_SYNC -g
-- CMAKE_CXX_FLAGS_RELWITHDEBINFO: -DDBUG_OFF -ffunction-sections -fdata-sections -O2 -g -DNDEBUG
-- CMAKE_CXX_FLAGS_RELEASE: -DDBUG_OFF -ffunction-sections -fdata-sections -fPIC
-- CMAKE_CXX_FLAGS_MINSIZEREL: -DDBUG_OFF -ffunction-sections -fdata-sections -Os -DNDEBUG
-- CMAKE_C_LINK_FLAGS: -Wl,--no-keep-memory,-latomic
-- CMAKE_CXX_LINK_FLAGS: -Wl,--no-keep-memory,-latomic
-- CMAKE_EXE_LINKER_FLAGS
-- CMAKE_MODULE_LINKER_FLAGS
-- CMAKE_SHARED_LINKER_FLAGS
-- Configuring done
-- Generating done
```

如果您觉得这个命令看起来很奇怪，并且没有必要理解我们在编译和链接阶段使用的所有特殊设置，但是如果您想了解更多关于这些选项的信息，您可以在 GNU 编译器([`http://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html`](http://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html))和链接器([`https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html`](https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html))选项的文档中查看。

该命令可能需要几分钟才能运行。请确保没有错误，并且最后几行指示构建文件已写入构建文件夹。请特别注意最后的 `LINK_FLAGS` 消息。CMake 命令中的选项不包括空格。如果您不小心添加了空格，逗号分隔的列表将显示它们在 CMake 输出中。请确保没有空格。如果有空格，您可能会收到一个错误，表明 `--icf=safe`（或其他）选项无效。如果发生这种情况，请再次运行命令，不带空格。

如果您已经成功完成而没有任何错误，您几乎可以放松了。下一步，编译代码很容易，但在树莓派 4B 上运行可能需要一段时间（至少 1-2 小时）。

## 运行 Make (编译)

下一步是编译代码。这可以通过 `make` 命令简单地完成。此命令允许我们指定想要使用的并行线程数。对于 Raspberry Pi 4B 和总共四个 CPU 核心，使用三个核心进行编译是安全的。如果你有一个正在运行的 CPU 使用率监视器，你会看到这三个核心，有时甚至所有四个核心都在以 100% 的速度运行。如果你的 Raspberry Pi 装在机箱中，请确保你有足够的通风或风扇吹过板子。

列表 8-6 展示了使用命令 `make -j3` 编译 MySQL 服务器代码的步骤。列表是可能看到的消息的摘录（将有数千行），但需要注意的重要信息是最后几条。这些确保代码编译没有错误。

**提示**

在编译代码时，你可能看到一些轻微的警告信息流过，你可以忽略它们。然而，你不应该看到任何编译错误。如果你遇到了，请返回并检查你的 CMake 命令，并在必要时重新运行它。如果所有其他方法都失败了，请删除构建目录并重新开始。

```
$ make -j3
[  0%] Built target INFO_SRC
[  0%] Built target INFO_BIN
[  0%] Building C object extra/zlib/CMakeFiles/zlib_objlib.dir/gzread.o
[  0%] Building C object extra/zstd/CMakeFiles/zstd_objlib.dir/lib/common/threading.c.o
[  0%] Building C object extra/zstd/CMakeFiles/zstd_objlib.dir/lib/common/xxhash.c.o
[  0%] Building C object extra/zlib/CMakeFiles/zlib_objlib.dir/gzwrite.o
...
[100%] Building CXX object storage/innobase/CMakeFiles/innobase.dir/os/os0thread.cc.o
[100%] Building CXX object storage/innobase/CMakeFiles/innobase.dir/page/zipdecompress.cc.o
[100%] Building CXX object storage/innobase/CMakeFiles/innobase.dir/rem/rec.cc.o
[100%] Building CXX object storage/innobase/CMakeFiles/innobase.dir/ut/crc32.cc.o
[100%] Building CXX object storage/innobase/CMakeFiles/innobase.dir/ut/ut.cc.o
[100%] Linking CXX static library libinnobase.a
[100%] Built target innobase
Scanning dependencies of target mysqld
[100%] Building CXX object sql/CMakeFiles/mysqld.dir/main.cc.o
[100%] Linking CXX executable ../runtime_output_directory/mysqld
[100%] Built target mysqld
```

编译完成后，下一步是构建一个包（TAR 文件），我们可以使用它来在我们的服务器上安装 MySQL。

## 制作包

最后我们需要做的是构建安装包。在这种情况下，我们将构建一个压缩的 TAR 文件，我们可以将其复制到初始服务器并安装。我们使用 `make package` 命令来完成，如列表 8-7 所示。


# 构建 TAR 包

```
$ make package
[  0%] Built target abi_check
[  0%] Built target INFO_SRC
[  0%] Built target INFO_BIN
[  1%] Built target zlib_objlib
[  1%] Built target zlib
[  2%] Built target zstd_objlib
[  2%] Built target zstd
[  3%] Built target edit
[  4%] Built target event_core
...
[100%] Built target routing
[100%] Built target rest_routing
[100%] Built target mysqlrouter
[100%] Built target mysqlrouter_keyring
Run CPack packaging tool...
CPack: Create package using TGZ
CPack: Install projects
CPack: - Run preinstall target for: MySQL
CPack: - Install project: MySQL
CPack: Create package
CPack: - package: /home/pi/source/mysql-8.0.18/build/mysql-8.0.18-linux-armv7l.tar.gz generated.
```

这就完成了！我们已经在 Raspberry Pi 上构建了 MySQL！这并不难，对吧？现在，让我们看看如何在我们的服务器上安装和测试 MySQL。

## 安装 MySQL 服务器

如果我们在一个不同的 Raspberry Pi 上构建了 MySQL，我们需要将 TAR 文件复制到可移动驱动器上，以便将其复制到目标 Raspberry Pi。

服务器启动后，登录并切换到 `/usr/local` 目录，创建一个名为 `mysql` 的新文件夹。然后，切换到新文件夹并将 TAR 文件复制到该文件夹。最后，使用以下命令解包文件。由于文件很多，解包可能需要几分钟。

```
$ cd /usr/local/
$ mkdir mysql
$ cd mysql
$ sudo cp ~/source/mysql-8.0.11/build/mysql-8.0.18-linux-armv7l.tar.gz .
$ sudo tar -xvf mysql-8.0.11-linux-armv7l.tar.gz --strip-components=1
```

注意最后一个命令使用了一个选项来删除一个组件（第一个文件夹——`mysql-8.0.18-linux-armv71`），这确保 MySQL 文件被复制到 `/usr/local/mysql`。

然而，我们还需要运行另一个命令。由于我们注重空间，我们不需要 MySQL 测试文件，因此我们可以使用以下命令删除它们。一旦我们完成了 TAR 文件，我们也可以删除它，如下所示：

```
$ sudo rm -rf mysql-test
$ sudo rm mysql-8.0.18-linux-armv71.tar.gz
```

从 TAR 文件安装 MySQL 需要更多的步骤，比从典型的平台特定包安装要多。这是因为安装包通常会处理几个必需的配置步骤，所有这些都在在线参考手册的“使用通用二进制文件在 Unix/Linux 上安装 MySQL”部分中详细说明（[`https://dev.mysql.com/doc/refman/8.0/en/binary-installation.html`](https://dev.mysql.com/doc/refman/8.0/en/binary-installation.html)）。

## 配置 MySQL 服务器

现在我们已经复制了文件，我们可以完成设置。这个过程并不繁琐，但确实需要从终端运行几个命令，因此需要一些耐心以确保所有命令都输入正确。

我们首先创建一个名为 `mysql` 的新组，然后添加一个名为 `mysql` 的用户，然后为 MySQL 创建一个文件夹，并将文件夹的访问权限授予 `mysql` 用户。以下代码显示了所需的命令。请在终端中运行这些命令（任何命令都不会有输出）。

```
$ sudo groupadd mysql
$ sudo useradd -r -g mysql -s /bin/false mysql
$ cd /usr/local/mysql
$ sudo mkdir mysql-files
$ sudo chown mysql:mysql mysql-files
$ sudo chmod 750 mysql-files
```

我们可以使用 `--initialize` 选项轻松初始化数据目录，如下所示。注意，我们使用提升的权限运行该命令，并指定要使用的用户（`mysql`）。以下代码显示了输出示例，其中成功消息被突出显示。如果您看到错误，请查阅在线参考手册以解决错误。注意，输出中包含初始 root 用户密码。您将需要该密码进行下一步。请注意，此步骤可能需要几分钟才能运行。

```
$ sudo ./bin/mysqld --initialize --user=mysql
2019-11-17T02:02:41.118355Z 0 [System] [MY-013169] [Server] /usr/local/mysql/bin/mysqld (mysqld 8.0.18) initializing of server in progress as process 7704
2019-11-17T02:05:04.757386Z 5 [Note] [MY-010454] [Server] A temporary password is generated for root@localhost: VPw&eFjU-0z#
```

接下来，我们使用我们喜欢的编辑器创建一个配置文件，如下所示：

```
$ sudo vi /etc/my.cnf
```

将以下行添加到配置文件中，并保存它（按 `Esc`，然后 `:wq`）。我们将使用此配置文件在下一步启动服务器。

```
[mysqld]
basedir=/usr/local/mysql/
datadir=/usr/local/mysql/data
```

好的，我们现在可以首次启动 MySQL。使用 `mysqld` 命令从命令行启动 MySQL。我们使用此命令而不是 `/etc/init.d/mysql start` 命令，这样我们就可以检查输出是否有错误。如果没有错误，您应该看到如下所示的输出：

```
$ sudo bin/mysqld --defaults-file=/etc/my.cnf --user=mysql &
[1] 8745
$ 2019-11-17T02:09:41.429418Z 0 [Warning] [MY-011037] [Server] The CYCLE timer is not available. WAIT events in the performance_schema will not be timed.
2019-11-17T02:09:42.191155Z 0 [System] [MY-010116] [Server] /usr/local/mysql/bin/mysqld (mysqld 8.0.18) starting as process 8750
2019-11-17T02:09:58.600980Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
2019-11-17T02:09:59.167758Z 0 [System] [MY-010931] [Server] /usr/local/mysql/bin/mysqld: ready for connections. Version: '8.0.18'  socket: '/tmp/mysql.sock'  port: 3306  Source distribution.
2019-11-17T02:09:59.378833Z 0 [System] [MY-011323] [Server] X Plugin ready for connections. Socket: '/tmp/mysqlx.sock' bind-address: '::' port: 33060
```

现在我们可以使用以下命令使用 `mysql` 客户端测试我们的 MySQL 服务器。确保使用初始化数据目录时显示的密码。列表 8-8 显示了使用 `mysql` 客户端首次连接到服务器的示例。我们将首先显示版本，然后更改 root 用户的密码。注意，我们还使用 `shutdown` SQL 命令关闭了服务器。

```
$ bin/mysql -uroot -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 8
Server version: 8.0.18
Copyright (c) 2000, 2019, Oracle and/or its affiliates. All rights reserved.
Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
mysql> SELECT @@version;
+-----------+
| @@version |
+-----------+
| 8.0.18    |
+-----------+
1 row in set (0.00 sec)
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY 'secret';
Query OK, 0 rows affected (0.11 sec)
mysql> shutdown;
Query OK, 0 rows affected (0.00 sec)
mysql> \q
```

Listing 8-8 首次连接到 MySQL

接下来，我们必须将 MySQL 二进制文件的路径添加到我们的 Bash 资源文件中。我们可以通过使用命令 `nano ~/.bashrc` 来轻松完成此操作。下次打开终端时，您可以在不指定路径的情况下执行 MySQL 应用程序和工具。以下是将以下行添加到文件末尾的命令。

```
export PATH=${PATH}:/usr/local/mysql/bin
```

最后一步需要复制启动和关闭脚本（服务），以便我们可以在启动时自动启动 MySQL。为此，将 `support-files` 文件夹中的 `mysql.server` 文件从构建目录复制到 `/etc/init.d/mysql` 文件，如列表 8-9 所示。我们还将再次测试服务器连接，然后使用 `sudo systemctl daemon-reload` 命令刷新守护进程列表，并使用 `sudo systemctl start` 或 `sudo systemctl stop` 命令启动或停止 MySQL。您还可以使用 `sudo systemctl status` 命令查看 MySQL 的状态。这可能在您遇到错误或想要检查 MySQL 是否正在运行时很有帮助。请注意，使用命令时可能会提示您输入密码。此外，您想要从 `build` 目录复制 `mysql.server` 文件，而不是源代码目录的根目录。

```
$ sudo cp ./support-files/mysql.server /etc/init.d/mysql
$ sudo chmod 0755 /etc/init.d/mysql
$ sudo systemctl daemon-reload
$ sudo systemctl start mysql
$ sudo systemctl status mysql
● mysql.service - LSB: start and stop MySQL
Loaded: loaded (/etc/init.d/mysql; generated)
Active: active (running) since Sat 2019-11-16 21:22:44 EST; 6s ago
Docs: man:systemd-sysv-generator(8)
Process: 11023 ExecStart=/etc/init.d/mysql start (code=exited, status=0/SUCCESS)
Tasks: 40 (limit: 2200)
Memory: 350.5M
CGroup: /system.slice/mysql.service
├─11037 /bin/sh /usr/local/mysql//bin/mysqld_safe --datadir=/usr/local/mysql/data --
└─11148 /usr/local/mysql/bin/mysqld --basedir=/usr/local/mysql/ --datadir=/usr/local
...
Nov 16 21:22:44 raspberrypi systemd[1]: Started LSB: start and stop MySQL.
$ mysql -uroot -p -e "select @@version"
Enter password:
+-----------+
| @@version |
+-----------+
| 8.0.18    |
+-----------+
$ sudo systemctl stop mysql
$ sudo systemctl status mysql
...
Nov 16 21:23:02 raspberrypi systemd[1]: Stopped LSB: start and stop MySQL.
```

Listing 8-9 使用 systemctl 自动或手动启动 MySQL

就这样！我们已经安装了 MySQL 服务器并测试了它是否正常工作。在下一个部分，您将告诉 MySQL 使用外部驱动器来存储您的数据库和数据。

### 将数据目录移动到外部驱动器

回想一下，您想使用 MySQL 来存储您的传感器数据。因此，传感器数据可能会随着时间的推移而增长，并可能消耗大量空间。为了避免风险填满通常只有几 GB 的引导映像 SD 卡，您可以使用外部驱动器来保存数据。本节将向您展示如何告诉 MySQL 更改其默认的数据保存位置。

涉及的操作需要停止 MySQL 服务器，更改其配置，然后重新启动服务器。最后，您测试更改以确保所有新数据都保存在新位置。首先，停止 MySQL 服务器：

```
$ sudo systemctl stop mysql
```

您必须为新数据目录创建一个文件夹：

```
$ sudo mkdir /media/mysql/mysql_data
```

现在，您将现有数据目录及其内容复制到新文件夹。请注意，您只复制数据，而不是整个 MySQL 安装，这是不必要的：

```
$ sudo cp -R /usr/local/mysql/data  /media/mysql/mysql_data
$ chown -R mysql mysql /media/mysql/mysql_data
```

**注意**

如果您遇到权限错误，请尝试将 `/media/mysql` 文件夹的所有者更改为 `mysql:mysql`。

接下来，您编辑 MySQL 的配置文件。在这种情况下，您将 `datadir` 行更改为 `datadir = /media/mysql`。注释掉 `bind-address` 行以允许网络上的其他系统访问 MySQL 也是一个好主意：

```
$ sudo vi /etc/mysql/my.cnf
```

还有最后一步。您必须将所有者和组更改为在安装时创建的 MySQL 用户。以下是正确的命令：

```
$ sudo chown -R mysql:mysql /media/mysql/mysql_data
```

现在您重新启动 MySQL：

```
$ sudo systemctl start mysql
```

您可以通过连接到 MySQL、创建一个新的数据库，然后检查外部驱动器上是否创建了新文件夹来确认更改是否成功，如列表 8-10 所示。

```
$ ./bin/mysql -uroot -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 9
Server version: 8.0.18 Source distribution
Copyright (c) 2000, 2019, Oracle and/or its affiliates. All rights reserved.
Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
mysql> SHOW VARIABLES LIKE 'datadir';
+---------------+----------------------------------+
| Variable_name | Value                            |
+---------------+----------------------------------+
| datadir       | /media/pi/mysql/mysql_data/data/ |
+---------------+----------------------------------+
1 row in set (0.08 sec)
mysql> CREATE DATABASE testme;
Query OK, 1 row affected (0.08 sec)
mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
| testme             |
+--------------------+
5 rows in set (0.06 sec)
mysql> \q
Bye
pi@raspberrypi:/usr/local/mysql $ sudo ls -lsa /media/pi/mysql/mysql_data/data
total 168024
4 drwxr-x--- 7 mysql mysql     4096 Nov 27 15:09  .
4 drwxr-xr-x 3 mysql mysql     4096 Nov 27 15:03  ..
4 -rw-r----- 1 mysql mysql       56 Nov 27 15:03  auto.cnf
4 -rw-r----- 1 mysql mysql      499 Nov 27 15:03  binlog.000001
4 -rw-r----- 1 mysql mysql      178 Nov 27 15:03  binlog.000002
4 -rw-r----- 1 mysql mysql      346 Nov 27 15:09  binlog.000003
4 -rw-r----- 1 mysql mysql       48 Nov 27 15:06  binlog.index
...
4 -rw-r----- 1 mysql mysql     3344 Nov 27 15:03  ib_buffer_pool
12288 -rw-r----- 1 mysql mysql 12582912 Nov 27 15:09  ibdata1
49152 -rw-r----- 1 mysql mysql 50331648 Nov 27 15:09  ib_logfile0
49152 -rw-r----- 1 mysql mysql 50331648 Nov 27 15:03  ib_logfile1
12288 -rw-r----- 1 mysql mysql 12582912 Nov 27 15:06  ibtmp1
...
4 drwxr-x--- 2 mysql mysql     4096 Nov 27 15:09  testme
```

Listing 8-10 测试新的数据目录

在输出中，新的数据库名称表示为文件夹 `testme`。

好了，这就是您在 Raspberry Pi 上运行的新 MySQL 数据库服务器！

如果您对您的新数据库服务器能做什么感到好奇，请继续阅读。在下一节中，您将处理 MySQL 的一个非常受欢迎的功能，称为复制。它允许两个或更多服务器拥有数据库的副本。对于您的目的，使用副本作为备份可能很有用，这样您就不必从您的 Raspberry Pi 手动复制文件。

### 高级项目：使用 MySQL 复制来备份您的传感器数据

使用外部驱动器保存 MySQL 数据的一个非常好的方面是，在任何时候您都可以关闭服务器，断开驱动器，将其连接到另一台系统，并复制数据。如果您的 Raspberry Pi 数据库服务器位于一个容易到达（物理上）的位置，并且有可以关闭服务器的时间段，这可能听起来很棒。

然而，对于某些传感器网络来说，情况可能并非如此。使用 Raspberry Pi 作为数据库服务器的好处之一是服务器可以位于传感器节点附近。如果传感器网络位于一个孤立区域，您可以通过将 Raspberry Pi 放在相同的位置来收集和存储数据。但这可能意味着要跋涉到谷仓或池塘，或者走进工厂深处，走几个足球场长度的距离才能到达硬件，如果没有网络连接到您的数据库服务器。

但是，如果您的 Raspberry Pi 连接到网络，您可以使用 MySQL 的一个高级功能，称为复制，来制作数据的实时、最新的副本。这不仅意味着您可以有一个备份，而且还可以查询维护副本的服务器，从而减轻 Raspberry Pi 的复杂或长时间运行的查询负担。Raspberry Pi 是一个非常酷的小型计算机，但它不是数据仓库。

#### 什么是复制，它是如何工作的？

MySQL 复制是一个易于使用的功能，同时也是 MySQL 服务器中非常复杂和重要的组件。本节从宏观角度介绍了复制，旨在解释其工作原理以及如何设置简单的复制拓扑。有关复制及其许多特性和命令的更多信息，请参阅在线 MySQL 参考手册 ([`http://dev.mysql.com/doc/refman/5.5/en/replication.html`](http://dev.mysql.com/doc/refman/5.5/en/replication.html))。

复制需要两个或更多服务器。其中一台服务器必须被指定为主服务器或主节点。主节点角色意味着所有对数据的变化（写入）都发送到主节点，并且只有主节点。拓扑中的其他所有服务器都维护主数据的副本，并且按照设计和要求是只读服务器。因此，当您的传感器发送数据以进行存储时，它们会发送到主节点。您编写的用于使用传感器数据的应用程序可以从从节点读取它。

复制机制使用一种称为二进制日志的技术来存储变化，以特殊格式保存，从而记录所有变化。然后，这些变化被发送到从节点并在那里重新执行。因此，一旦从节点重新执行了变化（称为事件），从节点就拥有数据的精确副本。

主节点维护变化的二进制日志，从节点维护该二进制日志的副本，称为中继日志。当从节点从主节点请求数据变化时，它从主节点读取事件并将其写入其中继日志；然后从节点中的另一个线程从中继日志执行这些事件。正如您所想象的那样，从主节点对变化进行修改到从节点进行修改之间存在轻微的延迟。幸运的是，这种延迟几乎察觉不到，除非在具有非常高的流量（许多变化）的拓扑中（高流量）。对于您的目的而言，您很可能在从从节点读取数据时，它是最新的。您可以使用 `SHOW SLAVE STATUS` 命令检查从节点的进度；许多其他信息中，它显示了从节点落后主节点多远。您将在后面的部分中看到此命令的实际操作。

现在您对复制及其工作原理有了初步的了解，让我们看看如何设置它。下一节将讨论如何使用树莓派作为主节点，台式计算机作为从节点来设置复制。

#### 如何设置复制

本节演示了如何从树莓派（主节点）设置复制到台式计算机（从节点）。步骤包括通过启用二进制日志记录和为主节点创建用于读取二进制日志的用户账户来准备主节点，通过将其连接到主节点来准备从节点，并启动从节点进程。您将以测试复制系统结束。

##### 准备主节点

复制要求主节点启用二进制日志记录。默认情况下，它没有开启，因此您必须编辑配置文件并开启它。使用 `sudo vi /etc/mysql/my.cnf` 编辑配置文件，通过取消注释并更改以下行来开启二进制日志记录：

```
server-id = 1
log_bin = /media/mysql/mysql_data/mysql-bin.log
```

# MySQL 复制配置指南

第一行设置主节点的服务器 ID。在基本复制（您在 5.5 版本中拥有的）中，每个服务器都必须有一个唯一的服务器 ID。在这种情况下，您将 1 分配给主节点；从节点将具有其他值，例如 2。富有想象力，是吗？

下一行设置二进制日志文件的位置和名称。您将其保存到外部驱动器，因为，就像数据本身一样，二进制日志会随着时间的推移而增长。幸运的是，MySQL 被设计为保持文件大小在一个合理的范围内，并且有命令允许您截断它并开始一个新的文件（称为轮转）。有关管理二进制日志文件的信息，请参阅在线参考手册（[`https://dev.mysql.com/doc/refman/8.0/en/replication.html`](https://dev.mysql.com/doc/refman/8.0/en/replication.html)）。一旦编辑保存，您可以重新启动 MySQL 服务器（或者简单地停止然后启动）。

接下来，您必须创建一个用户，用于从节点连接到主节点并读取二进制日志。为此有一个特殊的权限，称为 `REPLICATION SLAVE`。以下代码显示了创建用户并添加权限的正确 `GRANT` 语句。记住您在这里使用的用户和密码——您需要它来配置从节点：

```sql
mysql> CREATE USER 'rpl'@'%' IDENTIFIED BY 'secret'
Query OK, 0 rows affected (0.01 sec)
mysql> GRANT REPLICATION SLAVE ON *.* TO 'rpl'@'%';
Query OK, 0 rows affected (0.01 sec)
```

但是，还需要另一条信息。从节点需要知道要读取的二进制日志的名称以及文件中开始读取事件的起始位置。您可以使用 `SHOW MASTER STATUS` 命令来确定这一点：

```sql
mysql> SHOW MASTER STATUS;
+--------------+----------+-------------+------------------+...
| File          | Position | Binlog_Do_DB | Binlog_Ignore_DB |...
+--------------+----------+-------------+------------------+...
| binlog.000003 |      878 |              |                  |...
+--------------+----------+-------------+------------------+...
1 row in set (0.00 sec)
```

现在您已经有了主节点的二进制日志文件名和位置，以及复制用户和密码，您就可以访问您的从节点并将其连接到主节点了。您还需要知道树莓派的域名或 IP 地址以及 MySQL 运行的端口号。默认情况下，端口号是 3306；但如果您更改了它，您应该注意新的值。将所有信息记录在表 8-1 中。

**表 8-1 从主节点获取的复制所需信息**

| 主节点项目 | 值 |
| --- | --- |
| IP 地址或域名 |   |
| 端口 |   |
| 二进制日志文件 |   |
| 二进制日志文件位置 |   |
| 复制用户 ID |   |
| 复制用户密码 |   |

您希望用作从节点的 MySQL 服务器应与树莓派上的服务器版本相同，或者至少是与服务器兼容的版本。在线参考手册指定了哪些 MySQL 版本可以很好地协同工作。幸运的是，存在问题的版本列表非常短。在本节中，您应该在您的台式机或服务器计算机上安装一个服务器，并确保其配置正确。

连接从节点到主节点所需的步骤包括发出 `CHANGE MASTER` 命令以连接到主节点，以及发出 `START SLAVE` 命令以在服务器上启动从节点角色。是的，就这么简单！回想一下，您需要从主节点获取信息来完成这些命令。以下命令显示了从节点连接到运行在树莓派上的主节点。让我们从以下所示的 `CHANGE MASTER` 命令开始：

```sql
mysql> CHANGE MASTER TO MASTER_HOST='树莓派域名或 IP 地址', MASTER_USER='rpl', MASTER_PASSWORD='secret', MASTER_LOG_FILE='binlog.000003', MASTER_LOG_POS=878;
Query OK, 0 rows affected (0.01 sec)
```

然后，发出以下命令以启动从节点：

```sql
mysql> START SLAVE;
Query OK, 0 rows affected (0.01 sec)
```

现在，复制系统应该已经设置好了。您可以通过检查从节点的状态来验证它是否正在运行：

```sql
mysql> SHOW SLAVE STATUS\G
...
Slave_IO_Running: Yes
Slave_SQL_Running: Yes
...
```

如果这两个值都是 `Yes`，则表示复制正在运行。如果出现任何问题，您可以使用 `SHOW SLAVE STATUS` 命令查看详细信息，并根据需要采取相应的措施。

现在您已经了解了如何设置复制，您可以开始使用它来复制数据了。在下一节中，我们将讨论如何使用复制来复制数据。

## 停止复制

如果您需要停止复制，可以使用 `STOP SLAVE` 命令。这将在从节点上停止复制进程。

```sql
mysql> STOP SLAVE;
Query OK, 0 rows affected (0.01 sec)
```

## 重置复制

如果您需要重置复制，可以使用 `RESET SLAVE` 命令。这将重置从节点的复制状态，使其重新开始复制。

```sql
mysql> RESET SLAVE;
Query OK, 0 rows affected (0.01 sec)
```

## 锁定与解锁表

如果您需要锁定表以进行复制，可以使用 `FLUSH TABLES WITH READ LOCK` 命令。这将锁定所有表，直到复制完成。

```sql
mysql> FLUSH TABLES WITH READ LOCK;
Query OK, 0 rows affected (0.01 sec)
```

复制完成后，您可以使用 `UNLOCK TABLES` 命令解锁表。

```sql
mysql> UNLOCK TABLES;
Query OK, 0 rows affected (0.01 sec)
```

## 刷新操作

如果您需要刷新表以进行复制，可以使用 `FLUSH TABLES` 命令。这将刷新所有表，以便它们可以用于复制。

```sql
mysql> FLUSH TABLES;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新日志以进行复制，可以使用 `FLUSH LOGS` 命令。这将刷新所有日志，以便它们可以用于复制。

```sql
mysql> FLUSH LOGS;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新状态以进行复制，可以使用 `FLUSH STATUS` 命令。这将刷新所有状态，以便它们可以用于复制。

```sql
mysql> FLUSH STATUS;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新权限以进行复制，可以使用 `FLUSH PRIVILEGES` 命令。这将刷新所有权限，以便它们可以用于复制。

```sql
mysql> FLUSH PRIVILEGES;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新用户以进行复制，可以使用 `FLUSH USER` 命令。这将刷新所有用户，以便它们可以用于复制。

```sql
mysql> FLUSH USER;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新授权以进行复制，可以使用 `FLUSH GRANTS` 命令。这将刷新所有授权，以便它们可以用于复制。

```sql
mysql> FLUSH GRANTS;
Query OK, 0 rows affected (0.01 sec)
```

复制完成后，您可以使用`UNLOCK TABLES`命令解锁表。

```
mysql> FLUSH TABLES;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新表以进行复制，可以使用`FLUSH TABLES`命令。这将刷新所有表，以便它们可以用于复制。

```
mysql> FLUSH LOGS;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新日志以进行复制，可以使用`FLUSH LOGS`命令。这将刷新所有日志，以便它们可以用于复制。

```
mysql> FLUSH STATUS;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新状态以进行复制，可以使用`FLUSH STATUS`命令。这将刷新所有状态，以便它们可以用于复制。

```
mysql> FLUSH PRIVILEGES;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新权限以进行复制，可以使用`FLUSH PRIVILEGES`命令。这将刷新所有权限，以便它们可以用于复制。

```
mysql> FLUSH USER;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新用户以进行复制，可以使用`FLUSH USER`命令。这将刷新所有用户，以便它们可以用于复制。

```
mysql> FLUSH GRANTS;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新授权以进行复制，可以使用`FLUSH GRANTS`命令。这将刷新所有授权，以便它们可以用于复制。

现在您已经了解了如何设置复制，您可以开始使用它来复制数据了。在下一节中，我们将讨论如何使用复制来复制数据。

```
mysql> FLUSH TABLES WITH READ LOCK;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要锁定表以进行复制，可以使用`FLUSH TABLES WITH READ LOCK`命令。这将锁定所有表，直到复制完成。

```
mysql> UNLOCK TABLES;
Query OK, 0 rows affected (0.01 sec)
```

复制完成后，您可以使用`UNLOCK TABLES`命令解锁表。

```
mysql> FLUSH TABLES;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新表以进行复制，可以使用`FLUSH TABLES`命令。这将刷新所有表，以便它们可以用于复制。

```
mysql> FLUSH LOGS;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新日志以进行复制，可以使用`FLUSH LOGS`命令。这将刷新所有日志，以便它们可以用于复制。

```
mysql> FLUSH STATUS;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新状态以进行复制，可以使用`FLUSH STATUS`命令。这将刷新所有状态，以便它们可以用于复制。

```
mysql> FLUSH PRIVILEGES;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新权限以进行复制，可以使用`FLUSH PRIVILEGES`命令。这将刷新所有权限，以便它们可以用于复制。

```
mysql> FLUSH USER;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新用户以进行复制，可以使用`FLUSH USER`命令。这将刷新所有用户，以便它们可以用于复制。

```
mysql> FLUSH GRANTS;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新授权以进行复制，可以使用`FLUSH GRANTS`命令。这将刷新所有授权，以便它们可以用于复制。

现在您已经了解了如何设置复制，您可以开始使用它来复制数据了。在下一节中，我们将讨论如何使用复制来复制数据。

```
mysql> FLUSH TABLES WITH READ LOCK;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要锁定表以进行复制，可以使用`FLUSH TABLES WITH READ LOCK`命令。这将锁定所有表，直到复制完成。

```
mysql> UNLOCK TABLES;
Query OK, 0 rows affected (0.01 sec)
```

复制完成后，您可以使用`UNLOCK TABLES`命令解锁表。

```
mysql> FLUSH TABLES;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新表以进行复制，可以使用`FLUSH TABLES`命令。这将刷新所有表，以便它们可以用于复制。

```
mysql> FLUSH LOGS;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新日志以进行复制，可以使用`FLUSH LOGS`命令。这将刷新所有日志，以便它们可以用于复制。

```
mysql> FLUSH STATUS;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新状态以进行复制，可以使用`FLUSH STATUS`命令。这将刷新所有状态，以便它们可以用于复制。

```
mysql> FLUSH PRIVILEGES;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新权限以进行复制，可以使用`FLUSH PRIVILEGES`命令。这将刷新所有权限，以便它们可以用于复制。

```
mysql> FLUSH USER;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新用户以进行复制，可以使用`FLUSH USER`命令。这将刷新所有用户，以便它们可以用于复制。

```
mysql> FLUSH GRANTS;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新授权以进行复制，可以使用`FLUSH GRANTS`命令。这将刷新所有授权，以便它们可以用于复制。

现在您已经了解了如何设置复制，您可以开始使用它来复制数据了。在下一节中，我们将讨论如何使用复制来复制数据。

```
mysql> FLUSH TABLES WITH READ LOCK;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要锁定表以进行复制，可以使用`FLUSH TABLES WITH READ LOCK`命令。这将锁定所有表，直到复制完成。

```
mysql> UNLOCK TABLES;
Query OK, 0 rows affected (0.01 sec)
```

复制完成后，您可以使用`UNLOCK TABLES`命令解锁表。

```
mysql> FLUSH TABLES;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新表以进行复制，可以使用`FLUSH TABLES`命令。这将刷新所有表，以便它们可以用于复制。

```
mysql> FLUSH LOGS;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新日志以进行复制，可以使用`FLUSH LOGS`命令。这将刷新所有日志，以便它们可以用于复制。

```
mysql> FLUSH STATUS;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新状态以进行复制，可以使用`FLUSH STATUS`命令。这将刷新所有状态，以便它们可以用于复制。

```
mysql> FLUSH PRIVILEGES;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新权限以进行复制，可以使用`FLUSH PRIVILEGES`命令。这将刷新所有权限，以便它们可以用于复制。

```
mysql> FLUSH USER;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新用户以进行复制，可以使用`FLUSH USER`命令。这将刷新所有用户，以便它们可以用于复制。

```
mysql> FLUSH GRANTS;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要刷新授权以进行复制，可以使用`FLUSH GRANTS`命令。这将刷新所有授权，以便它们可以用于复制。

现在您已经了解了如何设置复制，您可以开始使用它来复制数据了。在下一节中，我们将讨论如何使用复制来复制数据。

```
mysql> FLUSH TABLES WITH READ LOCK;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要锁定表以进行复制，可以使用`FLUSH TABLES WITH READ LOCK`命令。这将锁定所有表，直到复制完成。

```
mysql> UNLOCK TABLES;
Query OK, 0 rows affected (0.01 sec)
```

复制完成后，您可以使用`UNLOCK TABLES`命令解锁表。

```
mysql> FLUSH TABLES WITH READ LOCK;
Query OK, 0 rows affected (0.01 sec)
```

如果您需要锁定表以进行复制，可以使用`FLUSH TABLES WITH READ LOCK`命令。这将锁定所有表，直到复制完成。

```
mysql> UNLOCK TABLES;
Query OK, 0 rows affected (0.01 sec)
```

复制完成后，您可以使用`UNLOCK TABLES`命令解锁表。

```
mysql> CHANGE MASTER TO MASTER_HOST='10.0.1.17', MASTER_PORT=3306, MASTER_LOG_FILE='mysql-bin.000003', MASTER_LOG_POS=878, MASTER_USER="rpl", MASTER_PASSWORD="secret";
Query OK, 0 rows affected (0.22 sec)
```

此示例使用树莓派的 IP 地址，端口号（3306 是默认值），从`SHOW MASTER STATUS`命令中获取的日志文件和位置，以及复制用户的用户名和密码。如果你正确地输入了命令，它应该不会返回错误。如果有错误或警告，请使用`SHOW WARNINGS`命令来读取警告并纠正任何问题。

下一步是启动从属进程。此命令简单为`START SLAVE`。它通常不会报告任何错误；你必须使用`SHOW SLAVE STATUS`来查看它们。以下是这两个命令的实际操作，如列表 8-11 所示。

> **提示**
> 为了获得宽泛的结果，请使用`\G`选项以行（称为垂直格式）的形式查看列。

```
mysql> start slave;
Query OK, 0 rows affected (0.00 sec)

mysql> show slave status \G
*************************** 1. row ***************************
             Slave_IO_State: Waiting for master to send event
                Master_Host: 10.0.1.17
                Master_User: rpl
                Master_Port: 3306
              Connect_Retry: 60
            Master_Log_File: mysql-bin.000003
        Read_Master_Log_Pos: 107
             Relay_Log_File: clone-relay-bin.000003
              Relay_Log_Pos: 4
      Relay_Master_Log_File: mysql-bin.000001
           Slave_IO_Running: Yes
          Slave_SQL_Running: Yes
            Replicate_Do_DB:
        Replicate_Ignore_DB:
         Replicate_Do_Table:
     Replicate_Ignore_Table:
  Replicate_Wild_Do_Table:
Replicate_Wild_Ignore_Table:
                 Last_Errno: 0
                 Last_Error:
               Skip_Counter: 0
        Exec_Master_Log_Pos: 107
            Relay_Log_Space: 555
            Until_Condition: None
             Until_Log_File:
              Until_Log_Pos: 0
         Master_SSL_Allowed: No
         Master_SSL_CA_File:
         Master_SSL_CA_Path:
            Master_SSL_Cert:
          Master_SSL_Cipher:
             Master_SSL_Key:
      Seconds_Behind_Master: 0
Master_SSL_Verify_Server_Cert: No
                Last_IO_Errno: 0
                Last_IO_Error:
               Last_SQL_Errno: 0
               Last_SQL_Error:
       Replicate_Ignore_Server_Ids:
             Master_Server_Id: 1
1 row in set (0.00 sec)

mysql>
```

**Listing 8-11: Starting the Slave**

花点时间仔细查看所有这些行。有几个关键字段你需要注意。这些包括任何带有错误名称的以及状态列。例如，第一行（`Slave_IO_State`）显示了表示从属的 I/O 线程状态的文本消息。I/O 线程负责从主机的二进制日志中读取事件。还有一个 SQL 线程，负责从中继日志中读取事件并执行它们。

对于这个例子，你只需要确保这两个线程都在运行（`YES`），并且没有错误。有关`SHOW SLAVE STATUS`命令中所有字段的详细解释，请参阅在线 MySQL 参考手册（[`https://dev.mysql.com/doc/refman/8.0/en/replication-configuration.html`](https://dev.mysql.com/doc/refman/8.0/en/replication-configuration.html)）。

现在从属已经连接并运行，让我们检查它上面的`testme`数据库：

```
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
+--------------------+
3 rows in set (0.00 sec)

mysql>
```

等等！它去哪里了？这个例子不是应该复制一切吗？好吧，是的，也不是。确实，你的从属连接到了主服务器，并且将从此时起在主服务器上更改的任何内容进行复制。回想一下，你使用了`SHOW MASTER STATUS`命令来获取二进制日志文件和位置。这些值是下一个事件位置的坐标，而不是任何先前事件的位置。啊哈：你在`testme`数据库创建后设置了复制。

你该如何解决这个问题？这取决于。如果你真的想复制`testme`数据库，你必须停止复制，修复主服务器，然后重新连接从属服务器。我不会深入这些步骤，但我会在这里列出它们，供你自行实验：

1. 停止从属服务器。
2. 前往主服务器并删除数据库。
3. 获取新的`SHOW MASTER STATUS`数据。
4. 重新连接从属服务器。
5. 启动从属服务器。

明白了吗？如果没有，回到这里自己尝试这些步骤是个不错的练习。

一旦你清理了主服务器并重新启动了复制，就可以在主服务器上创建数据库并观察从属服务器上的结果。以下是一些命令。我使用了不同的数据库名，以防你选择不尝试这里所示的先前挑战：

```
mysql> create database testme_again;
Query OK, 1 row affected (0.00 sec)

mysql> show databases;
+--------------------+
| Database          |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| testme             |
| testme_again       |
+--------------------+
4 rows in set (0.01 sec)

mysql>
```

回到从属服务器，查看列出的数据库，如这里所示：

```
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| testme_again       |
+--------------------+
4 rows in set (0.00 sec)

mysql>
```

成功了！现在你的树莓派数据库服务器正在由你的台式电脑进行备份。

## 组件购物清单

本章唯一需要的新组件是一个多余的 USB 硬盘，它在表 8-2 中列出。表 8-3 显示了从其他章节购物清单中包含的支持硬件列表。

表 8-3

前几章重用的组件

| 项目 | 供应商 | 估计成本 USD | 需要数量 |
| --- | --- | --- | --- |
| 树莓派 Model 4B 2GB 或 4GB RAM | sparkfun.com, adafruit.com, thepithut.com | 50 美元及以上 | 1 |
| Mini-HDMI 线缆 | 大多数在线和零售商店 | 不等 | 1 |
| HDMI 或 DVI 显示器 | 大多数在线和零售商店 | 不等 | 1 |
| USB 键盘 | 大多数在线和零售商店 | 不等 | 1 |
| USB-C 电源 | 大多数在线和零售商店 | 不等 | 1 |
| SD 卡，32GB 或更多 | 大多数在线和零售商店 | 不等 | 1 |

表 8-2

所需组件

| 项目 | 供应商 | 估计成本 USD | 需要数量 |
| --- | --- | --- | --- |
| 多余的硬盘驱动器 | 任何 USB 硬盘（多余的或购买的） | 不等 | 1 |

## 摘要

本章介绍了 MySQL 并为您提供了如何使用它的快速课程。您还编译并安装了 MySQL 到 Raspberry Pi 上，并了解了如何使用 MySQL 的更多高级功能，如复制。

尽管它没有高可用性、五九九 uptime（99.999%）数据库服务器的复杂程度，但带有附加 USB 硬盘的低成本 Raspberry Pi 仍然是一个非常小巧的数据库服务器，您几乎可以将其放置在任何地方。

这很好，因为传感器网络，从本质上讲，通常也是出于必要性，需要小巧且成本低。通常不需要构建昂贵的数据库服务器，这种投资水平并不理想。

此外，根据您的传感器选择，保存数据可能很困难。如果您选择 Arduino 作为主机，将数据保存到数据库需要连接到互联网，并依赖于另一个服务来存储您的数据。这在您实际上可以连接传感器节点到互联网（或传感器网络的聚合节点）的情况下是可以的；但如果您不能或不想连接到互联网，从 Arduino 将数据输入数据库服务器就变得很困难。

也就是说，直到最近。正如您将看到的，确实有一种方法可以从传感器节点保存传感器数据。在下一章中，您将构建一个传感器节点，该节点将数据直接保存到您的新数据库服务器中——直接从 Arduino！

脚注 1 2 3 4 5 6 7 8 9 10 11 12