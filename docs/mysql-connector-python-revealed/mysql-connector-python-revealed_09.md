# 6. X DevAPI

MySQL Server 最初于 1995 年作为 SQL 数据库发布。如第 2 章和第 3 章所示执行的 SQL 语句，至今仍是 MySQL 中最常见的查询执行方式，并且 `mysql.connector` 模块使用的是传统协议。然而，还有另一种方式：新的 X Protocol。

本章将首先简要介绍 X Plugin（后端）和 X DevAPI（应用程序使用的 API）以及介于两者之间的特性。本章其余部分将重点介绍 MySQL Connector/Python 对 X DevAPI 的实现中，该 API 三个主要部分共有的内容：MySQL Document Store、针对 SQL 表的创建-读取-更新-删除（CRUD）接口以及 SQL 语句。这包括如何创建连接、通用参数类型、语句类和结果对象。

接下来的两章将详细介绍 API 的其余部分。第 7 章将展示如何使用 MySQL Document Store。第 8 章将展示如何通过 CRUD NoSQL 方法和 SQL 语句，将 X DevAPI 与 SQL 表结合使用。错误处理和故障排除将推迟到第 9 章和第 10 章进行。

### 提示

MySQL X DevAPI 非常新；它在 MySQL 8.0 中达到 GA 状态。这意味着新功能仍在以相对较快的速度开发中。如果你找不到某个特定功能，请查阅在线 API 文档 [`https://dev.mysql.com/doc/dev/connector-python/8.0/`](https://dev.mysql.com/doc/dev/connector-python/8.0/) 以查看该功能是否已添加。你也可以在 [`https://bugs.mysql.com/`](https://bugs.mysql.com/) 上请求新功能。

### 什么是 NoSQL？

对于 NoSQL 的定义，并没有一个所有人都认同的说法。“No”是指“不，完全不使用 SQL 来定义查询”，还是指“不仅仅是”？“SQL”是指用于编写查询的语言，还是指关系型数据库？即使在 NoSQL 内部，不同产品之间也存在巨大差异。有些是键值存储，有些则存储文档（例如 JSON 文档）等。换句话说，NoSQL 的定义并不明确，但一个共同点是，你使用 API 方法而不是 SQL 语句来查询数据。

从 MySQL 的角度来看 NoSQL，将 MySQL 用作关系型数据库并使用结构化查询语言（SQL）编写查询（例如 `SELECT * FROM world.city`）显然属于 SQL 范畴。另一方面，使用 MySQL Document Store（将数据存储在 JSON 文档中）并使用 X DevAPI 的方法（编程语言特性）来定义查询以查询数据，则属于 NoSQL 范畴。

然而，两者之间存在一个灰色地带。X DevAPI 也支持在不编写 SQL 查询的情况下查询 SQL（关系型）表，并且你可以使用 SQL 语句查询 Document Store 中的文档。这些用法是否应被视为 NoSQL 尚可讨论。从这个意义上说，你可以说带有 Document Store 和 X DevAPI 的 MySQL 8.0 是一个“不仅仅是 SQL”的数据库。

## MySQL X Plugin

在 MySQL Server 5.7.12 中，MySQL X Plugin 作为测试版功能引入。此后，它得到了充分的成熟发展，并在 MySQL Server 8.0 中达到 GA 状态。X Plugin 允许你除了使用传统的 SQL 语句之外，还可以像其他文档存储一样，使用 NoSQL 方式操作 MySQL。

X Plugin 包含多个部分来处理其使用的不同层级。这些部分包括：

*   **X Plugin**：这是该功能的服务器端实现。在 MySQL 8.0.11 及更高版本中，它是一个内置插件，因此无需任何操作即可启用。

*   **X Protocol**：用于应用程序与 X Plugin 通信的新协议。X Protocol 的默认 TCP 端口是 33060。

*   **X DevAPI**：这是用于 X Protocol 的新 API。

*   **mysqlx 模块**：实现了 X DevAPI 的 MySQL Connector/Python 模块。

此外，还有 MySQL Document Store 的概念，它由 X Plugin、X Protocol、X DevAPI 和 MySQL Shell（稍后讨论）共同组成。

为了能够使用 X Plugin，开发了一个名为 X DevAPI 的新 API。它可用于多种编程语言，包括 Python、JavaScript (Node.js)、PHP、.Net、C++ 和 Java。MySQL Shell 是一个新的命令行客户端，可以在一定程度上取代传统的 `mysql` 命令行客户端。它支持 X DevAPI，并可用于使用 SQL 语句、Python 和 JavaScript 执行查询。此外，MySQL Shell 还可用于使用 Python 或 JavaScript 管理 MySQL InnoDB Cluster。

应用程序与 Document Store 之间的通信通过 X Protocol 完成。由于这是一个相对于传统 MySQL 协议的新协议，Document Store 使用自己的端口。默认端口号是 33060；这可以通过 `mysqlx_port` 选项进行更改。

X DevAPI 的服务器端部分作为 MySQL Server 的一个插件实现。该插件名为 X Plugin。它在 MySQL Server 8.0.11 及更高版本中默认启用；事实上，它已成为一个无法移除的内置插件，因此它将始终存在。X Plugin 也适用于旧版本的 MySQL；然而，在 MySQL 8.0 正式发布之前的 8.0.11 版本中，一直有变更。因此，请确保你使用的是 MySQL 8.0.11 或更高版本。

你可以通过查询 `information_schema` 数据库中的 `PLUGINS` 视图来确认该插件是否处于活动状态：

```
mysql> SELECT *
FROM information_schema.PLUGINS
WHERE PLUGIN_NAME = 'mysqlx'\G
*************************** 1. row ***************************
PLUGIN_NAME: mysqlx
PLUGIN_VERSION: 1.0
PLUGIN_STATUS: ACTIVE
PLUGIN_TYPE: DAEMON
PLUGIN_TYPE_VERSION: 80011.0
PLUGIN_LIBRARY: NULL
PLUGIN_LIBRARY_VERSION: NULL
PLUGIN_AUTHOR: Oracle Corp
PLUGIN_DESCRIPTION: X Plugin for MySQL
PLUGIN_LICENSE: GPL
LOAD_OPTION: ON
1 row in set (0.00 sec)
```

请注意，这里的 `PLUGIN_STATUS` 是 `ACTIVE`。如果不是这种情况，最可能的原因是 X Plugin 在 MySQL 配置文件（Microsoft Windows 上是 `my.ini`，其他平台上是 `my.cnf`）中被显式禁用了。查找类似这样的选项：

```
[mysqld]
mysqlx = 0
```

除了 `mysqlx = 0`，你也可能看到 `skip-mysqlx`。删除此选项，将其注释掉，或将其更改为 `mysqlx = 1`。由于 X Plugin 默认是启用的，推荐的方法是将其删除或注释掉。

你将在本章及接下来的两章中了解 X 特性的一些特点。但是，在开始使用 X DevAPI 之前，你需要对 `mysqlx` 模块有一个高层次的概述。



## mysqlx 模块

与 MySQL Connector/Python 的其他部分相比，Connector/Python 中的 X DevAPI 支持位于其独立的模块中。该模块名为 `mysqlx`。`mysqlx` 模块与 `mysql.connector` 模块在名称和常规使用上存在显著差异。这看起来可能有些奇怪，但 X DevAPI 的设计理念之一是在所有支持的语言中提供相对统一的 API。这意味着，如果你习惯在 MySQL Connector/Python 中使用 X DevAPI，那么使用例如 MySQL Connector/Node.js 来实现另一个项目也会很容易。^(⁵)

要开始使用 Python 的 X DevAPI，你必须导入 `mysqlx` 模块：

```
import mysqlx
```

就是这样。下一步是创建一个会话，但让我们先看看图 6-1，该图展示了 `mysqlx` 模块在后续 X DevAPI 讨论中将使用的类方面的组织结构。

![../images/463459_1_En_6_Chapter/463459_1_En_6_Fig1_HTML.jpg](img/463459_1_En_6_Fig1_HTML.jpg)

图 6-1.

`mysqlx` 模块的组织结构

这些类显示为较小的黄色（浅灰色）方框。包围这些类的较大方框是这些类所在的子模块。例如，`Session` 类位于 `mysqlx.connection` 中。

图 6-1 还展示了代码执行的一般流程。你从一个会话开始，可以从会话对象获取一个模式对象，用于 CRUD 语句或 SQL 语句。SQL 语句的流程很简单，因为它会产生一个可能返回行的 SQL 结果。

CRUD 模式对象包括集合、表和视图。集合用于文档存储，而表和视图用于 SQL 表。CRUD 对象可用于创建 CRUD 语句。这些是 `statement` 子模块中的语句；总共将讨论八个 CRUD 语句类。（“...”语句代表图中未包含的那些类。）

CRUD 语句对于没有结果集的查询最终会返回一个“普通”结果。返回数据的语句对于集合返回文档结果，对于 SQL 表和视图返回行结果。文档结果将数据作为 `DbDoc` 对象返回，行结果返回 `Row` 对象。

在处理所有部分时，请随时返回查看此概述。在继续创建会话之前，让我们讨论一下命令的执行方式以及对命令链式调用的支持。

实现一系列命令基本上有两种不同的方式：每个方法一行代码加上 `execute()`（对于已定义并准备执行的语句是必需的），或者链式调用方法。考虑一个查找语句，你想要定义要从文档中提取的字段、设置过滤器并执行查询。用省略号代替实际参数，可以这样创建、完善并执行此查询：

```
statement = collection.find()
statement.fields(...)
statement.where(...)
result = statement.execute()
```

或者，同一个查询可以写成一条链，如下所示：

```
result = collection.find().fields(...).where(...).execute()
```

也可以使用混合方式，即语句的一部分使用链式调用，另一部分不使用，或者你可以使用几个较短的链。如果你需要执行几个具有共同基础但过滤器或值发生变化的查询，这会很有用。

一种方法并不比另一种更正确。你使用哪种方法应由代码风格、需求以及语句的使用方式决定。接下来的两章将包含各种组合命令流方式的示例。

### MySQL Shell

MySQL Shell 是一个新的命令行客户端，与传统的 `mysql` 命令行客户端相比，它提供了几个额外的功能。它包含的功能之一是支持在 Python 中使用 X DevAPI。虽然 MySQL Shell 不使用 MySQL Connector/Python，因此 `mysqlx` 模块并非 100% 相同，但你可以使用 MySQL Shell 交互式地测试 X DevAPI。

一个使用 MySQL Shell 创建会话并执行读取请求的示例如下：

```
MySQL  Py > connect_args = {
...   'host'        : '127.0.0.1',
...   'port'        : 33060,
...   'user'        : 'pyuser',
...   'password'    : 'Py@pp4Demo',
... };
...
MySQL  Py > db = mysqlx.get_session(**connect_args)
MySQL  Py > schema = db.get_schema('world_x')
MySQL  Py > countries = schema.get_collection('countryinfo')
MySQL  Py > country = countries.get_one('AUS')
MySQL  Py >
MySQL  Py > fmt = "{0:13s} {1}"
MySQL  Py > print(fmt.format(
...   "Name ........:",
...   country["Name"]
... ))
...
Name ........: Australia
MySQL  Py > print(fmt.format(
...   "Continent ...:",
...   country["geography"]["Continent"]
... ))
...
Continent ...: Oceania
```

如果代码现在还看不懂，请不要担心；这正是本章和接下来两章要讲的内容。到最后，一切都会清晰明了。第 10 章还将探讨在开发过程中将 MySQL Shell 作为工具使用。

请注意，该示例使用了 `world_x` 示例数据库，该数据库源自前面章节中使用的 `world` 示例数据库。如果你想试用 `world_x` 数据库，可以从 [`https://dev.mysql.com/doc/index-other.html`](https://dev.mysql.com/doc/index-other.html) 下载。

## 创建会话

在 X DevAPI 中，会话对应于传统 MySQL Connector/Python `mysql.connector` 模块中的连接对象。无论你是想创建一个会话来使用文档存储、对 SQL 表使用 CRUD 方法，还是执行传统的 SQL 查询，这都无关紧要。这是 X DevAPI 的优势之一：它结合了 NoSQL 和 SQL 的世界。

### 提示

X DevAPI 的主要用途是 NoSQL CRUD 方法。如果你需要比基本 SQL 功能更多的特性，建议使用本书前面描述的 `mysql.connector` 模块。也可以结合使用 `mysqlx` 和 `mysql.connector` 模块，以兼得两者的优势。

会话是使用 `get_session()` 方法创建的。传递给该函数的参数用于配置会话。该函数的定义如下：

```
mysqlx.get_session(*args, **kwargs)
```

连接参数可以通过以下两种方式之一指定：

*   以与在 `mysql.connector` 模块中创建连接相同的方式传递选项

*   创建 URI

让我们看看如何使用每种方式，首先从显式指定选项开始。在讨论了会话的配置之后，将给出使用 `get_session()` 函数创建会话的示例。

### 警告

不要将密码硬编码到应用程序中。这既不安全也不实用。通常，最好将连接选项保存在应用程序外部。这也能确保可以在不更新应用程序的情况下更新连接选项。



### 传递单个选项

如果你习惯使用 MySQL Connector/Python 进行编码，指定选项最简单的方式是将其作为直接参数或字典逐个传递。

与前面章节中创建的连接相比，一个重要的区别是无法指定 MySQL 配置文件。因此，如果你使用 X DevAPI，建议将选项存储在一个自定义配置文件中。支持的选项完整列表见表 6-1。这些选项按字母顺序排列。

表 6-1.

用于创建会话的 X DevAPI 选项

| 名称 | 默认值 | 描述 |
| --- | --- | --- |
| `aut` `h` | 使用 SSL、Unix 套接字和 Windows 命名管道时：`PLAIN`否则，尝试 `MYSQL41`最后，尝试`SHA256_MEMORY` | `auth` 接受三个值之一：`MYSQL41`、`SHA256_MEMORY` 或 `PLAIN`。`MYSQL41` 应与 `mysql_native_password` 认证插件一起使用。`SHA256_MEMORY` 可用于通过使用 `sha2_caching_password` 认证插件的账户进行连接，而无需 SSL 连接，前提是自上次 MySQL 服务器重启以来，至少已使用 SSL 建立过一次连接。`PLAIN` 在大多数其他情况下使用，但需要安全连接，即使用 SSL、Unix 套接字或 Windows 命名管道的连接。通常无需设置此选项。 |
| `hos` `t` | `localhost` | 要连接的主机名；默认为连接到本地主机。 |
| `passwor` `d` |   | 用于认证的密码；对于测试用户，密码为 `Py@pp4Demo`。 |
| `por` `t` | `33060` | MySQL 监听 X DevAPI 连接的端口。端口 33060 是标准的 MySQL X DevAPI 端口。 |
| `router` `s` |   | 字典列表，包含定义可连接 MySQL 实例的 `host` 和 `port` 键。还可以设置 `priority`；值越高，实例被使用的可能性越大。如果为一个实例设置了优先级，则必须为所有实例设置。如果未指定优先级，则按实例在列表中出现的顺序使用。如果在 `routers` 之外还指定了 `host` 选项，则 `host` 和 `port` 选项将用于在 `routers` 列表末尾创建一个实例。 |
| `schem` `a` |   | 会话使用的默认模式（数据库）。不要求该模式已存在。默认模式仅适用于 `mysqlx.crud.Session.get_default_schema()` 方法。 |
| `socke` `t` |   | Unix 套接字或 Windows 命名管道。 |
| `ssl-` `c` `a` |   | 包含 SSL 证书颁发机构（CA）的文件的路径。 |
| `ssl-` `cr` `l` |   | 包含 SSL 证书吊销列表的文件的路径。 |
| `ssl-` `cer` `t` |   | 包含公共 SSL 证书的文件的路径。 |
| `ssl-` `ke` `y` |   | 包含私有 SSL 密钥的文件的路径。 |
| `ssl-mode` | `REQUIRE` `D` | 要使用的 SSL 模式。这与 MySQL 服务器附带的客户端相同。它可以接受一系列值：`DISABLED`、`PREFERRED`、`REQUIRED`、`VERIFY_CA`、`VERIFY_IDENTITY`。值 `VERIFY_IDENTITY` 等同于旧的 `ssl_verify_cert` 选项。另请参阅 [`https://dev.mysql.com/doc/refman/en/encrypted-connection-options.html#option_general_ssl-mode`](https://dev.mysql.com/doc/refman/en/encrypted-connection-options.html#option_general_ssl-mode)。 |
| `use_pure` | `Fals` `e` | 是否使用纯 Python 实现（当 `use_pure = True` 时）或 C 扩展。 |
| `use` `r` |   | 应用程序用户的用户名。不要包含 @ 及之后的主机名（即，对于测试用户，只需指定 `pyuser`）。 |

从选项列表中可以看出，其数量远不及 `mysql.connector` 模块。最值得注意的是没有字符集选项。X DevAPI 始终使用 `utf8mb4`。

### 提示

如果你的数据使用 `utf8`、`utf8mb3` 或 `utf8mb4` 以外的字符集存储，请在查询中进行转换，或使用 `mysql.connector` 模块。

支持的 SSL 选项列表（`ssl-mode` 除外）存储在 `mysqlx` 模块的 `_SSL_OPTS` 常量中，而完整的选项列表可以在 `_SESS_OPTS` 常量中找到。这使得获取选项列表变得很容易，例如，使用以下代码：

```
import mysqlx
print("SSL options ...: {0}".format(
mysqlx._SSL_OPTS
))
print("All options ...: {0}".format(
mysqlx._SESS_OPTS
))
```

这段代码展示了使用 X DevAPI 与 MySQL Connector/Python 和 MySQL Shell 之间的一个差异。在 MySQL Shell 中，`mysqlx` 模块没有这两个属性，因此该示例会引发异常。使用 MySQL Connector/Python 8.0.11 的输出是：

```
SSL options ...: ['ssl-cert', 'ssl-ca', 'ssl-key', 'ssl-crl']
All options ...: ['ssl-cert', 'ssl-ca', 'ssl-key', 'ssl-crl', 'user', 'password', 'schema', 'host', 'port', 'routers', 'socket', 'ssl-mode', 'auth', 'use_pure']
```

MySQL Connector/Python 还支持使用包含连接选项的 URI。让我们看看这是如何实现的。

### 传递 URI

连接数据库的一种常见方式是创建一个包含所有连接选项的 URI（统一资源标识符）。URI 也用于访问网站（所有 URL（统一资源定位符）也都是 URI）。在数据库连接中使用 URI 在 MySQL Connector/J（Java）中也很常见。

X DevAPI 的 URI 基本形式是：

```
scheme://[user[:[password]]@]target[:port][/schema][?attribute1=value1][&attribute2=value2...]
```

方案始终是 `mysqlx`，并且可以省略（如果缺失，MySQL Connector/Python 会添加它）。在撰写本文时，MySQL Connector/Python 不支持对 URI 中的字符进行转义（这并非标准做法），因此某些值目前不受支持。

### 注意

由于 [`https://bugs.mysql.com/89614`](https://bugs.mysql.com/89614) 中描述的错误，某些字符目前在参数中不受支持。最值得注意的是，密码中不支持 @ 字符。如果你想测试使用 URI，必须更改密码，使其不包含 @ 字符，直到该错误被修复。

目标可以是 socket 选项、host 选项，或者用冒号分隔的 host 和 port 选项。属性是除 `user`、`password`、`host`、`port`、`socket` 和 `schema` 之外的任何受支持选项。

例如，考虑使用以下参数创建连接（按它们在 URI 中出现的顺序）：

*   **user**：`Pyuser`

*   **password**：`PyApp4Demo`

*   **host**：`127.0.0.1`

*   **port**：`33060`

*   **schema**：`py_test_db`

*   **ssl-mode**：`REQUIRED`

*   **auth**：`PLAIN`

生成的 URI 是：

```
mysqlx://pyuser:PyApp4Demo@127.0.0.1:33060/py_test_db?ssl-mode=REQUIRED&auth=PLAIN
```

关于 X DevAPI 的其余讨论将采用逐个传递连接选项的方式。



### 连接示例

现在，是时候创建一个使用 X DevAPI 连接到 MySQL 的实际会话了。为了避免将连接选项硬编码到示例中，本章剩余部分以及接下来两章中示例通用的配置将存储在 `config` 模块中。

以下是随本书源代码一起提供的 `config.py` 模块的内容：

```
connect_args = {
'host': '127.0.0.1',
'port': 33060,
'user': 'pyuser',
'password': 'Py@pp4Demo',
};
```

使用 `config` 模块，可以按如下方式创建会话：

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
```

当您使用完会话后，建议将其关闭以确保连接被干净地终止。这可以通过 `close()` 方法实现：

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
...
db.close()
```

就是这么简单。那么，让我们继续，开始使用 X DevAPI 会话。

## 使用会话

会话对象自身包含一些有用的方法。请记住，会话相当于 `mysql.connector` 的连接对象，因此，例如事务的控制是在会话级别进行的。本节将介绍这些特性。此外，会话还包含用于操作模式（如创建和删除模式）的方法。使用模式将在下一节中介绍。

### 事务

X DevAPI 支持除操作模式对象之外的所有操作的事务。这与使用 `mysql.connector` 模块或任何其他与 MySQL 服务器交互的方式相同。X DevAPI 实际上比 `mysql.connector` 模块具有更好的事务支持，因为它除了支持事务本身之外，还支持保存点。

### 注意

`mysqlx` 和 `mysql.connector` 之间的一个重要区别是 `autocommit`。`mysqlx` 从 MySQL 服务器中设置的全局默认值继承该值，并且除了使用 SQL 语句之外，无法更改其值。因此，建议始终显式地使用事务。

有六个方法用于控制事务和保存点。它们总结在表 6-2 中。方法的顺序按照它们在事务中的使用顺序排列。

表 6-2. 控制事务的会话方法

| 方法 | 参数 | 描述 |
| --- | --- | --- |
| `start_` `transactio` `n` |   | 启动一个事务。 |
| `set_` `savepoin` `t` | `name` | 设置一个保存点。如果未指定名称，将使用 `uuid.uuid1()` 函数生成一个名称。返回保存点的名称。 |
| `release_` `savepoin` `t` | `name` | 释放指定名称的保存点（保存点相当于提交，但不持久化更改）。 |
| `rollback_` `t` `o` | `name` | 回滚自指定保存点以来所做的更改。 |
| `commi` `t` |   | 提交（持久化）自调用 `start_transaction()` 以来所做的所有更改。 |
| `rollbac` `k` |   | 放弃自调用 `start_transaction()` 以来所做的所有更改。使用保存点不会改变回滚的结果。 |

在接下来的 X DevAPI 讨论中，将会有使用事务的示例。在此之前，还需要讨论一些会话实用方法。

### 其他会话方法

让我们讨论一些用于各种目的的有用方法。它们主要围绕检索对象展开，例如获取底层连接对象或启动 SQL 语句。这些实用方法按字母顺序总结在表 6-3 中。所有返回的对象都相对于 `mysqlx` 模块。

表 6-3. 会话实用方法

| 方法 | 参数 | 返回对象 | 描述 |
| --- | --- | --- | --- |
| `get_` `connectio` `n` |   | `connection.Connection` | 检索底层连接。 |
| `is_` `ope` `n` |   |   | 根据连接是否打开返回 `True` 或 `False`。 |
| `sq` `l` | `sql` | `statement.SqlStatement` | 用于执行 SQL 查询。另请参见第 8 章的“SQL 语句”部分。 |

其中一些方法将在后面的示例中使用。这个方法列表中缺少的一点是，如果您想使用 NoSQL CRUD 方法，该如何进行。这是通过获取模式对象来实现的，这将是接下来要讨论的内容，以及其他模式方法。

## 模式

模式（schemata）是包含表或文档集合的容器。它们本身不直接使用，在某种程度上可以看作是一种命名空间。在 X DevAPI 中，仅在使用 CRUD 方法时才需要模式对象。

用于处理模式的方法分为两个类。创建、删除和检索模式的方法存在于 `mysqlx.` `Session` 类中，而使用模式或获取模式信息的方法则存在于 `mysqlx.crud.Schema` 类中。本节将研究这些方法，但与操作集合和表相关的方法除外，这些将是接下来两章的主题。在本节末尾，有一个示例将讨论的方法和属性整合在一起。

### 模式操作

当应用程序需要一个模式时，首先要做的是创建一个新模式或检索一个现有模式。可选地，如果不再需要该模式，可以在最后将其删除。

执行这些任务的方法有一个共同点：它们都存在于 `mysqlx.` `Session` 类中。本节将讨论的方法总结在表 6-4 中。

表 6-4. 会话模式方法

| 方法 | 参数 | 返回对象 | 描述 |
| --- | --- | --- | --- |
| `create_` `schem` `a` | `name` | `crud.Schema` | 创建一个以参数形式指定名称的模式。 |
| `drop_` `schem` `a` | `name` |   | 删除由名称参数指定的模式。 |
| `get_default_` `schem` `a` |   | `crud.Schema` | 返回创建会话时指定的模式的模式对象。如果不存在默认模式，则会发生 `ProgrammingError` 异常。 |
| `get_` `schem` `a` | `name` | `crud.Schema` | 返回请求的模式对象。如果不存在具有指定名称的模式，仍然会返回一个 `Schema` 对象。 |
| `get_schemas` |   |   | 返回用户有权访问的模式名称列表。此方法在 8.0.12 版本中引入。 |

图 6-2 展示了模式如何位于会话和对象类之间的工作流中。红色（深灰色）框是可用于从一个类（大框）转到另一个类的方法示例。

![../images/463459_1_En_6_Chapter/463459_1_En_6_Fig2_HTML.jpg](img/463459_1_En_6_Fig2_HTML.jpg)

图 6-2. 模式对象周围工作流的示例

图 6-2 从使用本章前面讨论的 `mysqlx.``get_session()` 方法创建会话开始。然后使用 `get_schema()` 方法获取一个模式对象。另一种选择是使用 `create_schema()` 创建一个新模式。此时，可以选择要处理哪种类型的对象，然后定义语句。这是接下来两章的主题。

您将首先使用 `create_schema()` 方法创建一个模式，然后使用 `get_default_schema()` 和 `get_schema()` 方法为现有模式获取一个 `mysqlx.Schema` 类的对象，最后使用 `drop_schema()` 方法删除一个模式。



#### 创建 Schema

Schema 操作通常不会在应用程序代码中频繁进行，因为 schema 是长期存在的数据库对象。不过，有时能够创建和删除 schema 仍然很有用，例如在实用脚本中。

创建 schema 的方法是 `create_schema()`，它是会话对象的一部分。它只需要一个参数：要创建的 schema 的名称。以下示例创建了 `py_test_db` schema：

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
schema = db.create_schema("py_test_db")
db.close()
```

`create_schema()` 方法返回一个 `mysqlx.crud.Schema` 类的对象，该对象可用于操作 schema 对象，例如创建或查找集合，这将在下一章中讨论。

如果将此方法与 `CREATE SCHEMA` SQL 语句进行比较，会发现两个明显的区别。首先，没有设置 schema 默认字符集的选项。使用 `create_schema()` 创建的 schema 的默认字符集始终是 MySQL 服务器选项 `character_set_server` 指定的字符集。同样，MySQL 服务器选项 `collation_server` 的值用于指定默认的 schema 排序规则。

另一个区别是没有与 `CREATE SCHEMA` 的 `IF NOT EXISTS` 子句等效的功能。同样，`drop_schema()` 也没有与 `IF EXISTS` 等效的功能。相反，即使 schema 已存在，`create_schema()` 也会成功执行。实际上，上述示例执行的底层 SQL 语句是：

```
CREATE DATABASE IF NOT EXISTS `py_test_db`;
```

因此，`IF NOT EXISTS` 子句将始终被包含。但这并不意味着建议仅使用 `create_schema()` 来获取现有 schema。`CREATE DATABASE IF NOT EXISTS` 会导致不必要的开销，并且会使代码的意图不够清晰。相反，应使用两种专用方法之一来获取现有 schema 的 schema 对象。

#### 检索默认 Schema

在实际应用程序中，最常见的情况是 schema 已经存在，应用程序需要获取一个 schema 对象来操作该 schema，或者进一步向下获取集合或表来进行操作。在 X DevAPI 中，有两种方法可以获取 schema 对象：请求创建会话时指定的默认 schema，或者按 schema 名称请求。

创建会话时，可以使用 `schema` 选项指定默认 schema。要获取默认 schema 的 schema 对象，可以使用 `get_default_schema()` 会话方法。例如，考虑一个以 `py_test_db` schema 作为默认 schema 创建的会话：

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(
schema="py_test_db",
**connect_args
)
print("Retrieving default schema")
schema = db.get_default_schema()
print("Schema name: {0}"
.format(schema.name)
)
db.close()
```

连接创建时添加了 `schema='py_test_db'` 选项，然后使用 `get_default_schema()` 方法检索 schema 对象。最后，使用 schema 的 `name` 属性打印 schema 名称，并关闭会话。输出结果为：

```
Retrieving default schema
Schema name: py_test_db
```

`get_default_schema()` 方法是检索默认 schema 的好方法，例如在编写应用程序时不知道 schema 名称的情况下。然而，在其他情况下，需要检索一个特定的 schema，而不考虑默认 schema。让我们看看如何做到这一点。

#### 按名称检索 Schema

按名称检索特定 schema 类似于创建新 schema。区别在于使用 `get_schema()` 方法而不是 `create_schema()`。需要一个参数：`name`，它是一个包含 schema 名称的字符串。考虑以下获取 `py_test_db` schema 对象的示例：

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
print("Retrieving non-default schema")
schema = db.get_schema("py_test_db")
print("Schema name: {0}"
.format(schema.name)
)
db.close()
```

创建会话后，检索 schema 并打印其名称。此示例与之前使用 `get_default_schema()` 的示例非常相似，不同之处在于 schema 的名称是在检索时指定的，而不是在创建会话时指定的。该示例的输出与之前的类似：

```
Retrieving non-default schema
Schema name: py_test_db
```

操作 schema 的最后一步是删除 schema。

#### 删除 Schema

删除 schema 的方式与创建它非常相似。会话包含 `drop_schema()` 方法，该方法接受要删除的 schema 的名称。以下示例删除了本节中使用的 `py_test_db` schema：

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
db.drop_schema("py_test_db")
db.close()
```

此处与本节前面的 `create_schema()` 示例相比，唯一的区别是使用了 `drop_schema()` 方法。与创建 schema 类似，如果 schema 不存在，也不会发生错误。也就是说，底层的 SQL 语句是：

```
DROP DATABASE IF EXISTS `py_test_db`;
```

与会话一样，`mysqlx.crud.Schema` 类也有一些实用方法和两个属性。这些是 schema 对象最后需要考虑的内容。

### 其他 Schema 方法和属性

`mysqlx.Schema` 类包含一些方法以及三个属性，这些对于检查 schema 对象的状态很有用。它们包括有关 schema 名称、schema 是否存在等信息。此外，还有获取底层连接和会话的方法。所有这些都将在此处讨论。

将要讨论的 schema 方法总结在表 6-5 中。返回的对象都相对于 `mysqlx` 模块。这些方法都不接受任何参数。

表 6-5. Schema 实用方法

| 方法 | 返回对象 | 描述 |
| --- | --- | --- |
| `exists_in_` `databas` `e` |   | 根据 schema 是否存在返回 `True` 或 `False`。 |
| `get_` `connectio` `n` | `connection.Connection` | 获取会话的底层连接。 |
| `get_` `nam` `e` |   | 返回 schema 的名称。这与使用 `name` 属性相同。 |
| `get_` `schem` `a` | `crud.Schema` | 返回 schema 本身。这与使用 `schema` 属性相同。在应用程序中不常用。 |
| `get_` `sessio` `n` | `connection.Session` | 返回 schema 的会话对象。当 schema 作为参数传递给函数时，这很有用。在 8.0.12 及更高版本中，也可以从 session 属性中检索会话。 |

最常用的方法是获取名称（`get_name()`）或检查 schema 是否实际存在（`exists_in_database()`）。名称也可以使用 `name` 属性获取。类似地，可以使用 `get_session()` 方法或在 MySQL Connector/Python 8.0.12 及更高版本中使用 session 属性来检索会话。此外，schema 本身存储在 `schema` 属性中；但这在应用程序中通常不常用。

在继续讨论 CRUD 参数之前，值得看一个结合了本节讨论功能的示例。



### 模式示例

到目前为止，所有内容都略显抽象，代码示例也很少。因此，让我们看一个扩展示例，它将前面讨论的几个内容整合在一起，并展示方法和属性之间的关系。清单 6-1 使用了一个默认模式，然后使用实用工具和模式操作方法进行调查和操作。

```
import mysqlx
from config import connect_args
# 创建会话
db = mysqlx.get_session(
schema="py_test_db",
**connect_args
)
# 获取默认模式
# (py_test_db)
py_schema = db.get_default_schema()
print("模式名称: {0} - 是否存在? {1}"
.format(
py_schema.name,
py_schema.exists_in_database()
)
)
# 如果 py_test_db 不存在，
# 则创建它
if (not py_schema.exists_in_database()):
db.create_schema(py_schema.name)
print("模式名称: {0} - 是否存在? {1}"
.format(
py_schema.name,
py_schema.exists_in_database()
)
)
# 获取 world 模式
w_schema = db.get_schema("world")
print("模式名称: {0} - 是否存在? {1}"
.format(
w_schema.name,
w_schema.exists_in_database()
)
)
# 获取 world 模式的会话对象
# 并检查它是否与 db 对象相同。
w_session = w_schema.get_session()
print("db == w_session? {0}".format(
db == w_session))
# 删除 py_test_db 模式。
db.drop_schema(py_schema.name)
print("模式名称: {0} - 是否存在? {1}"
.format(
py_schema.name,
py_schema.exists_in_database()
)
)
db.close()
清单 6-1.
操作和检查模式
```

此示例首先创建一个会话，其中默认模式设置为 `py_test_db`，并使用 `get_default_schema()` 会话方法获取 `py_test_db` 模式的对象。使用模式对象的 `name` 属性和 `exists_in_database()` 方法来打印名称及其是否存在。每当模式对象发生变化时，此操作会在整个示例中重复执行。

如果 `py_test_db` 模式不存在，则创建它。实际上，在调用 `create_schema()` 方法之前，并不需要检查模式是否不存在，但这会使意图更加清晰。

然后检索第二个模式对象，这次使用 `get_schema()` 方法获取 `world` 模式的对象。使用 `get_session()` 方法检索新创建的 `w_schema` 对象的会话，并确认 `db` 和 `w_session` 对象是相同的（即它们的标识或内存地址相同）。

最后，使用 `drop_schema()` 方法再次删除 `py_test_db` 模式，使数据库恢复到示例开始前的状态（假设 `py_test_db` 模式在开始时不存在）。假设 `py_test_db` 不存在，而前面章节中的 `world` 数据库存在，则运行示例的输出为：

```
Schema name: py_test_db - Exists? False
Schema name: py_test_db - Exists? True
Schema name: world - Exists? True
db == w_session? True
Schema name: py_test_db - Exists? False
```

输出显示 `py_test_db` 在开始时不存在，但在调用 `create_schema()` 后存在了。`world` 模式无需创建就已存在，因为你在第 1 章中手动加载了它。比较两个会话副本时，可以看到它们是相同的。最后，在删除 `py_test_db` 模式后，`exists_in_database()` 方法再次返回 `False`。

为了完成本章，你将了解接下来两章讨论的方法中常见的三个方面：首先，是 CRUD 方法中使用的参数。

### CRUD 参数

将在第 7 章和第 8 章中讨论的 CRUD 方法都使用一组有限的参数。与其反复解释这些参数的含义，不如现在一次性了解它们。

CRUD 方法使用以下四种参数类型：

*   文档

*   文档 ID

*   条件

*   字段

文档和文档 ID 是文档存储独有的，而字段和条件则在两者之间共享。以下讨论将逐一介绍这四种参数类型，并深入探讨它们的用法。

### 文档

文档是存储在文档存储中数据的容器。在 MySQL 内部，文档以 JavaScript 对象表示法（JSON）文档的形式存储。在 Python 中，JSON 可以表示为字典，其中 JSON 对象是带有值的字典键。JSON 数组在 Python 中创建为列表。

### 提示

如果你想了解更多关于 JSON 文档的信息，可以参考 [`https://json.org/`](https://json.org/) 、 [`https://en.wikipedia.org/wiki/JSON`](https://en.wikipedia.org/wiki/JSON) 和 [`https://dev.mysql.com/doc/refman/en/json.html`](https://dev.mysql.com/doc/refman/en/json.html) 。

例如，考虑一位名叫 John Doe 的员工，他目前是团队负责人。他有一位经理，之前曾担任过开发人员（2010-2014 年）和高级开发人员（2014-2017 年）。表示此信息的文档如下：

```
document = {
"_id"        : "10001",
"Name"       : "John Doe",
"Manager_id" : "10000",
"Title"      : "Team Lead",
"Previous_roles": [
{
"Title"      : "Developer",
"Start_year" : "2010",
"End_year"   : "2014"
},
{
"Title"      : "Senior Developer",
"Start_year" : "2014",
"End_year"   : "2017"
},
]
}
```

该文档以一个字典开头，顶层包含关于该员工的所有标量事实，例如姓名、经理等。员工在公司的工作经历表示为一个列表，其中包含该员工之前担任的每个角色的字典。

数组中的数据不需要有结构。例如，如果存储一个人的最爱水果，它们可以表示为一个简单的列表，每个水果指定为一个字符串。

文档中的一个特殊字段是 `_id` 元素。这是文档 ID，即文档的唯一标识符（主键）。让我们来看看文档 ID。



### 文档 ID

文档 ID 是 MySQL 用于唯一标识文档的字段，也是底层存储中的主键。所有文档都必须包含文档 ID。如果连接到 MySQL Server 8.0 时未显式提供，系统将自动生成。

文档 ID 是一个（最多）32 字节的二进制字符串。如果未提供 ID，MySQL Server 8.0 将使用以下三部分生成：

*   **前缀**：一个十六进制编码的无符号整数。除非由数据库管理员设置，或 MySQL Server 是 InnoDB 集群的一部分，否则该值为 0。前缀存储在 `mysqlx_document_id_unique_prefix` MySQL Server 选项中。

*   **时间戳**：MySQL Server 实例上次启动的时间，采用十六进制编码。

*   **自增计数器**：一个十六进制编码的无符号整数。初始值为 `auto_increment_offset` MySQL Server 选项的值，之后每生成一个 ID，该值按 `auto_increment_increment` 递增。

使用 `mysqlx_document_id_unique_prefix = 5678` 生成的 ID 示例为 `162e5ae987780000000000000003`。前缀是前四个十六进制数字（`162e`），后面跟着时间戳；末尾的 `3` 表示这是 MySQL Server 上次重启后生成的第三个 ID。

以这种方式生成的 ID 旨在实现全局唯一性，同时针对 InnoDB 存储引擎进行优化，并且生成成本低廉。当使用单调递增的主键时，InnoDB 的性能最佳。自动生成的文档 ID 正是为此优化的。

表面上看，UUID 可能是一个自然的选择，但它们并非单调递增。即使交换 UUID 的高低位时间部分，如果存在来自多个主机的应用程序实例连接，也会出现交错值。这就是开发三部分 ID 的原因。

接下来要讨论的参数类型是条件。

### 条件

条件用于筛选操作应影响的文档，并同时用于文档存储的 CRUD 方法和 SQL 表。对于读取操作，仅返回与筛选条件匹配的文档；对于更新和删除操作，条件指定应更改哪些文档。条件在 SQL 中相当于 `WHERE` 子句。除了 8.0.12 及更高版本中集合的 `modify()` 方法外，接受条件作为参数的方法也在其语句对象中提供了可替代使用的 `where()` 方法。

条件的编写相当直接，使用与 MySQL SQL `WHERE` 子句相同的语法。例如，要包含所有 `Office` 字段设置为 Sydney 的文档，可以使用以下条件：

```
Office = 'Sydney'
```

SQL 表与文档之间的一个区别是，MySQL 默认将 `WHERE` 子句视为不区分大小写（当对字符串数据类型进行筛选时），而文档存储始终区分大小写。对此的解释是，JSON 文档以二进制对象形式存储，否则无法在文档中存储任意值。

### 注意

MySQL `WHERE` 子句和 SQL 表默认执行不区分大小写的匹配，但文档存储始终区分大小写。

最后一种参数类型是字段，它与 CRUD 方法一起使用，用于指定要返回或修改的内容。

### 字段

例如，字段参数用于指定在 select 语句中返回哪些字段，或在 insert 语句中为哪些字段设置值。字段参数类型也用于某些语句方法，例如 `FindStatement.fields()` 方法。在 SQL 语言中，字段等同于列。

每个字段表示为一个字符串，其中包含要包含或设置值的字段名称。对于 JSON 文档，字段是 JSON 文档中字段位置的 JSON 路径。文档本身由 `$` 表示。然后通过指定由句点（`.`）分隔的元素来构建路径。开头的 `$.` 是可选的，但在集合上创建索引时除外。

可以使用 `*` 作为通配符。指定 `.*` 表示匹配对象的所有成员。或者，您可以使用语法 `[prefix]**{suffix}`，其中前缀是可选的，后缀是必需的。这将匹配所有以前缀开头、以后缀结尾的内容。

对于数组，可以使用方括号指定要包含的元素。`[N]` 返回数组的第 N 个元素（从 0 开始）。使用 `[*]` 与完全不指定索引相同（即返回整个数组）。

### 提示

在 MySQL 中指定 JSON 路径的规则记录在 [`https://dev.mysql.com/doc/refman/en/json-path-syntax.html`](https://dev.mysql.com/doc/refman/en/json-path-syntax.html) 中。

字段可以指定为单个参数、元组或列表。以下三种 select 语句的初始化方式效果相同：

```
stmt = city.select("Name", "District")
fields = ("Name", "District")
stmt = city.select(fields)
fields = ["Name", "District"]
stmt = city.select(fields)
```

至此，关于 CRUD 方法所用参数的讨论结束。接下来，您将了解查询的中间部分：语句对象。



## 语句

接下来两章讨论的大多数方法都涉及一个语句对象。该对象用于细化查询并执行它。那些表面上不涉及语句对象的方法（例如 `count()` 方法）在底层仍然会使用语句。

语句对象是完成大部分查询工作的地方。例如，您可以使用语句对象为 `find()` 查询设置过滤条件，或限制结果中的文档数量。接下来两章中会遇到的语句类总结在表 6-6 中。

表 6-6.

语句类

| 类 | 作用域 | CRUD | 方法 |
| --- | --- | --- | --- |
| `AddStatement` | 集合 | 创建 | `add()` |
| `FindStatement` | 集合 | 读取 | `find()` |
| `ModifyStatement` | 集合 | 更新 | `modify()` |
| `RemoveStatement` | 集合 | 删除 | `remove()` |
| `InsertStatement` | 表 | 创建 | `insert()` |
| `SelectStatement` | 表 | 读取 | `select()` |
| `UpdateStatement` | 表 | 更新 | `update()` |
| `DeleteStatement` | 表 | 删除 | `delete()` |
| `SqlStatement` | SQL |   | `sql()` |

该类是 `mysqlx.statement` 模块中为该方法返回的类。作用域指定了它是用于基于集合、表还是 SQL 的查询。CRUD 列显示了相应的 CRUD 操作。最后，方法列列出了用于创建该语句的方法。

语句的具体方法将在讨论各自方法时介绍。然而，有一些特性是所有或部分语句共有的。这些通用方法列在表 6-7 中。

表 6-7.

获取语句信息的方法

| 方法 | 语句类型 | 返回类型 | 描述 |
| --- | --- | --- | --- |
| `get_binding_` `ma` `p` | 读取更新删除 | 字典 | 返回包含绑定映射的字典。 |
| `get_` `binding` `s` | 读取更新删除 | 列表 | 返回绑定列表。每个绑定由一个包含名称和值的字典表示。 |
| `get_` `groupin` `g` | 读取更新删除 | 列表 | 返回用于对结果进行分组的表达式。 |
| `get_` `havin` `g` | 读取更新删除 | `protobuf.Message` 对象 | 返回用于 having 过滤条件的对象。 |
| `get_limit_` `offse` `t` | 读取更新删除 | `整数` | 返回限制的偏移量。 |
| `get_limit_row_` `coun` `t` | 读取更新删除 | `整数` | 返回查询返回的最大文档数。 |
| `get_projection_` `exp` `r` | 读取更新删除 | `列表` | 返回包含字段投影映射的列表。 |
| `get_sort_` `exp` `r` | 读取更新删除 | `列表` | 返回用于对结果进行排序的表达式列表。 |
| `get_` `sq` `l` | 选择 | `字符串` | 返回当前语句定义下的 SQL 语句形式。 |
| `get_update_` `op` `s` | 更新 | `UpdateSpec` 对象 | 返回包含更新操作的列表。 |
| `get_` `value` `s` | 创建 | `列表` | 返回语句将要创建或已创建的值的列表。 |
| `get_where_` `exp` `r` | 读取更新删除 | `protobuf.Message 对象` | 返回用于 where 过滤条件的对象。 |
| `is_doc_` `base` `d` | 全部 | `布尔值` | 对于基于集合的语句始终返回 `True`，对于基于表和 SQL 的语句返回 `False`。 |
| `is_lock_` `exclusiv` `e` | 读取 | `布尔值` | 如果已请求排他锁，则返回 `True`。 |
| `is_lock_` `share` `d` | 读取 | `布尔值` | 如果已请求共享锁，则返回 `True`。 |
| `is_` `upser` `t` | 创建 | `布尔值` | 如果语句执行 upsert（即，如果记录已存在则替换，否则添加新文档）操作，则返回 `True`。对于插入语句，它始终返回 `False`。第 7 章包含一个 upsert 示例。 |

“语句类型”列显示了该方法适用于哪些语句类。在大多数情况下，语句类将由具有该方法的 CRUD 操作指定；例如，“读取”意味着两个读取方法（`Collection.find()` 和 `Table.select()`）在其返回的语句对象中拥有该方法。两个特殊值是“全部”，表示它适用于所有语句类型，以及“选择”，表示它仅适用于 `SelectStatement` 对象（来自 `Table.select()`）。

`get_having()` 和 `get_where_expr()` 方法返回 `mysqlx.protobuf.Message` 类的对象。`get_update_ops()` 方法返回 `mysqlx.statement.UpdateSpec` 类的对象。本书不会详细介绍如何使用此类。

一旦语句被执行，就会返回一个结果对象。返回的结果对象取决于语句类。

## 结果

当执行查询时，会返回一个结果对象。结果对象的具体性质取决于查询以及它是使用集合、SQL 表还是 SQL 语句。本节将讨论 X DevAPI 中使用的各种结果对象。

对于文档存储 CRUD 语句，对于不返回任何数据的查询（例如添加文档时），会返回 `result.Result` 类的对象。对于返回数据的查询，会返回 `result.DocResult` 类的对象。唯一的例外是 `count()` 方法，它直接将集合中的文档总数作为整数返回。

对于 SQL 表，模式类似，不同之处在于 select 语句的结果对象是 `result.RowResult` 类的对象。SQL 语句最终总是返回一个 `result.SqlResult` 对象。

表 6-8 总结了哪个方法返回哪个结果对象。如何获取结果以及使用结果的示例将在接下来的两章中展示。

表 6-8.

语句类型到结果对象的映射

| 语句类型 | 集合 | 表 | SQL |
| --- | --- | --- | --- |
| CRUD – 创建 | `Result` | `Result` |   |
| CRUD – 读取 | `DocResult` | `RowResult` |   |
| CRUD – 更新 | `Result` | `Result` |   |
| CRUD – 删除 | `Result` | `Result` |   |
| SQL |   |   | `SqlResult` |

值得更仔细地审视这四个结果类。以下讨论将从高层次审视这些结果类。使用结果的示例将在讨论 CRUD 和 SQL 方法时给出。



### result.Result

`result.Result` 类用于执行不返回结果集的 CRUD 语句，并提供关于查询的元数据。例如，在向集合中插入文档后，它将包含有关已插入文档数量的信息。它既用于基于集合的语句，也用于基于表的语句。

表 6-9 概述了 `result.Result` 类的一些最重要方法，包括它们的返回值。所有这些方法都不接受任何参数。

表 6-9.

`result.Result` 类的重要方法

| 方法 | 返回数据类型 | 描述 |
| --- | --- | --- |
| `get_affected_items_` `coun` `t` | 整数 | 返回受查询影响的文档或行数，例如插入了或更新了多少文档。 |
| `get_autoincrement_` `valu` `e` | 整数 | 返回为表插入语句生成的最后一个自增 ID。这在插入单行时最为有用。它仅适用于表对象。 |
| `get_generated_` `id` `s` | 字符串列表 | 返回查询已插入到集合中的所有文档 ID。它仅适用于集合对象。 |
| `get_` `warning` `s` | 元组列表 | 返回查询生成的警告。 |
| `get_warnings_` `coun` `t` | 整数 | 返回查询发生的警告数量。 |

这些方法类似于 `mysql.connector` 模块中游标可用的方法，或提供类似的数据。

### result.DocResult 和 result.RowResult

`result.DocResult` 和 `result.RowResult` 类分别用于 `Collection.find()` 和 `Table.select()` 方法。这些类的工作方式类似于在 `mysql.connector` 模块中使用游标来处理查询结果。

`result.DocResult` 和 `result.RowResult` 类最重要的方法总结在表 6-10 中。所有这些方法都不接受任何参数。

表 6-10.

`result.DocResult` 和 `result.RowResult` 类的重要方法

| 方法 | 返回数据类型 | 描述 |
| --- | --- | --- |
| `fetch_` `al` `l` | 文档列表 | 返回结果集中所有剩余的文档。列表中的每个元素都是 `mysqlx.dbdoc.DbDoc` 或 `mysql.result.Row` 类的实例，如下表所述。 |
| `fetch_` `on` `e` | 对象 | 返回结果集中的下一个文档或行，如果所有文档/行都已检索完毕，则返回 None。返回的对象类型在表后讨论。 |
| `get_columns` | 对象列表 | 从列属性返回列信息。它仅存在于 `result.RowResult` 类中。在 8.0.12 版本中添加。 |
| `get_` `warning` `s` | 元组列表 | 返回查询生成的警告。 |
| `get_warnings_` `coun` `t` | 整数 | 返回查询发生的警告数量。 |

除了列出的方法之外，还有一个 `count` 属性，它被设置为使用 `fetch_all()` 方法检索到的文档总数。`result.RowResult` 类还包括 `columns` 属性，该属性包含与第 3 章和第 4 章中讨论的列信息类似的信息；在 8.0.12 及更高版本中，也可以使用 `get_columns()` 方法检索列。`fetch_one()` 返回的对象类型以及构成 `fetch_all()` 返回列表的对象类型取决于语句类型：

*   `Collection.find()`：对象属于 `mysqlx.dbdoc.DbDoc` 类
*   `Table.select()`：对象属于 `mysqlx.result.Row` 类

无论哪种情况，该对象的行为都类似于字典，因此在使用返回的文档时无需特殊考虑。

最后一个使用的结果类是 `SqlResult`，它用于所有 SQL 语句。

### result.SqlResult

MySQL Connector/Python 对 X DevAPI 的实现，在确定 SQL 语句返回哪种类型的结果对象时，不区分 `SELECT` 类型查询和其他查询。返回的始终是 `result.SqlResult` 类的对象。

`SqlResult` 类最重要的方法已总结在表 6-11 中。

表 6-11.

`result.SqlResult` 类的重要方法

| 方法 | 参数 | 返回数据类型 | 描述 |
| --- | --- | --- | --- |
| `fetch_` `al` `l` |   | 行列表 | 返回结果集中所有剩余的行。每行都是 `mysql.result.Row` 类的实例。 |
| `fetch_` `on` `e` |   | `result.Row` | 返回结果集中的下一行，如果所有行都已检索完毕，则返回 None。 |
| `get_autoincrement_` `valu` `e` |   | 整数 | 如果查询是插入语句，则返回生成的最后一个自增 ID。这在插入单行时最为有用。 |
| `get_columns` |   | 对象列表 | 从列属性返回列信息。在 8.0.12 版本中添加。 |
| `get_` `warning` `s` |   | 元组列表 | 返回查询生成的警告。 |
| `get_warnings_` `coun` `t` |   | 整数 | 返回查询发生的警告数量。 |
| `has_data` |   | 布尔值 | 返回查询是否有结果集。对于未返回任何行的 SELECT 查询，该值为 False。在 8.0.12 版本中添加。 |
| `index_` `o` `f` | `col_name` | 整数 | 返回指定名称列的数值索引。 |
| `next_` `resul` `t` |   | 布尔值 | 当查询生成了多个结果集时，重新初始化结果对象以处理下一个结果集。如果还有另一个结果需要处理，则返回 `True`；否则返回 `False`。 |

此外，`SqlResult` 类有两个有用的属性：

*   **columns**：结果列的列表
*   **count**：使用 `fetch_all()` 方法检索到的项目总数

至此，关于 X DevAPI 使用的结果类的讨论结束。在接下来的两章中，当您学习如何执行语句时，它们将再次出现。

## 总结

本章介绍了 MySQL X DevAPI。首先简要概述了 X Plugin、X Protocol、X DevAPI 和 `mysqlx` 模块。要使 MySQL Connector/Python 能够使用 X DevAPI 执行查询，必须在 MySQL 服务器中安装 X Plugin。在 MySQL 8.0.11 及更高版本中，默认情况下已安装。

本章的其余部分讨论了无论使用 X DevAPI 的哪个部分都通用的特性。程序首先创建一个会话，该会话可用于创建、获取和删除模式。在使用 CRUD 方法时，模式对象是下一步。工作流的最后一部分是获取结果对象，以便检查查询结果或使用结果集。

本章没有涵盖中间的大块内容，即在创建会话并可能获取模式对象之后的部分。这正是有趣的部分所在（定义和执行语句），这也是接下来两章的全部内容。下一章将介绍如何将 X DevAPI 与 MySQL 文档存储一起使用。

脚注 1



