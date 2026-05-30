# 2. 连接到 MySQL

在上一章中，你安装了 MySQL Connector/Python 并确保模块正常工作。然而，仅仅打印连接器的版本字符串并不令人兴奋，因此本章将开始探索两个旧版 API 的特性。

`mysql.connector` 模块包含了 Python 数据库 API 的实现，该 API 在 PEP249（[`https://www.python.org/dev/peps/pep-0249/`](http://www.python.org/dev/peps/pep-0249/)）中定义。这包括在使用相同 API 时使用 C 扩展的选项。该 API 是第 2 章至第 5 章的重点。此外，第 4 章将简要讨论包含 C 扩展 API 实现的 `_mysql_connector` 模块。

本章将详细介绍创建和配置 MySQL 连接的方方面面。创建连接很简单，这也是你首先要学习的内容。然而，连接不仅仅是创建它那么简单。本章的其余部分将讨论如何配置连接，包括避免在应用程序中硬编码用户名和密码的技巧。本章最后讨论了其他与连接相关的选项，特别关注字符集。

## 从 Python 创建连接

为了达到这一步，我们已经做了一些工作，但现在你已准备好首次从 Python 连接到 MySQL。本节将介绍创建连接的语法、最常见的连接选项、创建连接的示例、重新配置连接以及一些连接的最佳实践。

### 语法

有几种方法可以创建连接。其中四种是：

*   `mysql.connector.connect()` 函数：这是最灵活的连接方法。它提供了一种统一的方式来创建连接，可以使用 C 扩展，也可以启用连接池和故障转移相关选项。此函数作为一个包装器，根据设置返回适当类的对象。

*   `MySQLConnection()` 构造函数

*   `MySQLConnection.connect()` 方法：它需要先不带参数地实例化 `MySQLConnection` 类，然后创建连接。

*   与之前使用 `MySQLConnection.connect()` 方法相同，但区别在于显式调用 `MySQLConnection.config()` 方法来配置连接。

`MySQLConnection` 类是纯 Python 实现。或者，可以使用 `CMySQLConnection` 类，它为 Python 数据库 API 提供了 C 扩展后端的实现。

所有这些方法最终都会得到相同的连接对象，并且它们都将连接选项作为关键字参数。这意味着你可以选择最适合程序的任何方式来创建连接。然而，由于 `mysql.connector.connect()` 函数功能最强大，它是首选的连接方式，因为它可以更轻松地在纯 Python 和 C 扩展实现之间切换，或者启用连接池或故障转移。

### 提示

使用 `mysql.connector.connect()` 函数创建连接可以访问所有与连接相关的功能。

图 2-1 展示了使用四种方式创建连接的基本流程。红色（深灰色）框直接从应用程序代码调用，黄色（浅灰色）框由最后一种方法间接调用。该图使用了 `MySQLConnection` 类；但是，如果使用 `CMySQLConnection` 类，情况同样适用。

![../images/463459_1_En_2_Chapter/463459_1_En_2_Fig1_HTML.jpg](img/463459_1_En_2_Fig1_HTML.jpg)

图 2-1

创建连接的流程

最左侧的路径是使用 `mysql.connector.connect()` 函数的路径。Python 程序使用连接参数调用该函数，然后由函数处理其余部分。该图假设创建了一个 `MySQLConnection` 连接（使用纯 Python 实现），但如果使用 C 扩展，该函数也可以返回一个 `CMySQLConnection` 对象。`mysql.connector.connect()` 函数的基本语法是：

```
db = mysql.connector.connect(**kwargs)
```

左起第二条路径是 Python 程序在实例化 `MySQLConnection` 类时将连接参数传递给构造函数。这会触发构造函数调用 `connect()` 方法，而该方法又会调用 `config()` 方法。使用 `MySQLConnection` 类时的语法是：

```
db = mysql.connector.MySQLConnection(**kwargs)
```

在左起第三条路径中，首先实例化 `MySQLConnection` 类，然后显式调用 `connect()` 方法。代码语法变为：

```
db = mysql.connector.MySQLConnection()
db.connect(**kwargs)
```

最后，在最右侧的路径中，所有步骤都是显式完成的。请注意，在这种情况下，调用 `connect()` 和 `config()` 方法的顺序与其他三种创建连接的方式相比是相反的。语法是：

```
db = mysql.connector.MySQLConnection()
db.config(**kwargs)
db.connect()
```

在创建一些实际的连接之前，有必要先了解一下创建连接时最常用的选项。

### 常用连接选项

表 2-1 总结了指定如何连接到 MySQL、以何种身份进行身份验证以及使用哪个密码的最常用选项。

表 2-1

常用连接相关选项

| 参数 | 默认值 | 描述 |
| --- | --- | --- |
| `host` | `127.0.0.1` | 目标主机的主机名，即要连接的 MySQL 实例所在的主机。默认连接到回环地址（即本地主机）。 |
| `port` | `3306` | MySQL 监听的端口。端口 3306 是标准的 MySQL 端口。 |
| `unix_socket` |   | 在 Linux 和 Unix 系统上，可以通过 Unix 套接字连接到本地主机上的 MySQL 实例。请指定套接字文件的路径。 |
| `user` |   | 应用程序用户的用户名。不要包含 @ 符号及后面的主机名；这是针对第 1 章中创建的测试用户。只需指定 `pyuser`。 |
| `password` |   | 用于身份验证的密码。对于测试用户，密码为 `Py@pp4Demo`。 |
| `ssl_ca` |   | 包含 SSL 证书颁发机构（CA）的文件的路径。 |
| `ssl_cert` |   | 包含公共 SSL 证书的文件的路径。 |
| `ssl_cipher` |   | 用于连接的 SSL 加密套件。您可以通过使用 SSL 连接到 MySQL 并执行查询 `SHOW GLOBAL STATUS LIKE 'Ssl_cipher_list'` 来获取有效加密套件的列表；当前使用的加密套件可以通过 Ssl_cipher 会话状态变量确定。 |
| `ssl_disabled` |   | 强制使用非 SSL 连接。 |
| `ssl_key` |   | 包含私有 SSL 密钥的文件的路径。 |
| `ssl_verify_cert` | `False` | 是否让 MySQL Connector/Python 根据 `ssl_ca` 选项指定的 CA 来验证 MySQL 服务器使用的证书。 |

如果您使用过 MySQL 命令行客户端，这些选项名称可能看起来很熟悉。这并非巧合。使用这些选项，可以演示如何创建连接。

### 提示

本章包含多个示例程序。所有在列表中出现的示例程序均可下载。有关使用示例程序的更多信息，请参阅第 1 章中关于示例程序的讨论。

### 连接示例

现在，我们将四种创建连接的方式与最常见的连接选项结合起来，创建用于建立 MySQL Connector/Python 连接的源代码示例。清单 2-1 展示了如何使用四种方式创建连接。示例的顺序与本节前面讨论的顺序相同。

```
import mysql.connector
connect_args = {
"host": "127.0.0.1",
"port": 3306,
"user": "pyuser",
"password": "Py@pp4Demo",
};
# ---- connect() 函数 ----
db1 = mysql.connector.connect(
**connect_args
)
print(
"MySQL connection ID for db1: {0}"
.format(db1.connection_id)
)
db1.close()
# ---- 显式 MySQLConnection ----
db2 = mysql.connector.MySQLConnection(
**connect_args
)
print(
"MySQL connection ID for db2: {0}"
.format(db2.connection_id)
)
db2.close()
# ---- 手动两步 ----
db3 = mysql.connector.MySQLConnection()
db3.connect(**connect_args)
print(
"MySQL connection ID for db3: {0}"
.format(db3.connection_id)
)
db3.close()
# ---- 手动全部三步 ----
db4 = mysql.connector.MySQLConnection()
db4.config(**connect_args)
db4.connect()
print(
"MySQL connection ID for db4: {0}"
.format(db4.connection_id)
)
db4.close()
清单 2-1
连接到 MySQL 的示例
```

这四个连接使用了相同的连接选项。连接创建后，会通过连接的 `connection_id` 属性打印连接的 ID（来自 MySQL 服务器端）。最后，使用 `close()` 方法关闭连接。最佳实践是，当应用程序使用完连接后，始终显式地关闭它。

### 提示

使用完连接后务必关闭。关闭连接可确保与 MySQL 服务器干净地断开。服务器终止连接可能需要一些时间；在此期间，它会占用一个可用连接。

输出类似于以下示例，但连接 ID 会不同：

```
MySQL connection ID for db1: 13
MySQL connection ID for db2: 14
MySQL connection ID for db3: 15
MySQL connection ID for db4: 16
```

`config()` 方法也可以对现有连接调用。接下来，让我们讨论如何重新配置连接并重新连接。

### 重新配置与重新连接

虽然不常见，但可以重新配置现有连接并重新连接。在此上下文中，重新配置意味着可能更改所有选项，包括应用程序所连接的 MySQL 服务器实例。进行此类更改后，需要显式告知 MySQL Connector/Python 重新连接。

要重新配置连接，请使用 `config()` 方法，方式与初始连接前相同。一旦创建了所需的新配置，如果任何配置更改需要新连接，则调用 `reconnect()` 方法。调用 `reconnect()` 会关闭旧连接，并使用新配置创建一个新连接。清单 2-2 展示了一个重新配置连接的示例。

```
import mysql.connector
initial_args = {
"host": "127.0.0.1",
"port": 3306,
"user": "pyuser",
"password": "Py@pp4Demo",
};
# 创建初始连接
db = mysql.connector.connect(
**initial_args
)
print(
"Initial MySQL connection ID ...: {0}"
.format(db.connection_id)
)
new_args = {
"host": "",
};
db.config(**new_args)
db.reconnect()
print(
"New MySQL connection ID .......: {0}"
.format(db.connection_id)
)
db.close()
清单 2-2
重新配置连接
```

此示例要求同一 MySQL 实例上存在第二个用户账户。该用户与现有的 `pyuser@localhost` 连接相同，但被定义为从公共 IP 地址连接（请将其替换为您计算机的 IP 地址，或者如果 IP 地址能解析为主机名）：

```
mysql> CREATE USER pyuser@''
IDENTIFIED BY 'Py@pp4Demo';
Query OK, 0 rows affected (0.84 sec)
```

还需要任何防火墙允许该连接。

从示例中可以看出，不必更改所有配置选项。那些未在新选项集中显式设置的选项将保留其旧值。程序的输出为（ID 除外）

```
Initial MySQL connection ID ...: 21
New MySQL connection ID .......: 22
```

本节的最后一个主题是关于连接的一些最佳实践。

### 连接最佳实践

在连接方面，有一些值得遵循的最佳实践。由于所有应用程序都有独特的需求，因此最佳实践总是难以一概而论。因此，建议将重点放在 MySQL Connector/Python 的技术方面。

主要的最佳实践包括：

*   使用完连接后务必关闭。这一点已经讨论过。

*   使用 SSL（TLS）加密连接。如果您连接到远程主机，这一点尤其重要；如果连接通过不安全的网络，则更为重要。一个例外是当您使用 Unix 套接字进行连接时，即使不使用 SSL，该连接也始终被认为是安全的。

*   不要将配置硬编码到源代码中。这一点尤其适用于密码。

### 注意

尽管 MySQL 使用 `ssl_` 作为与加密连接相关选项的前缀，但实际上使用的是 TLS 协议。

在 MySQL 8.0 及某些 MySQL 5.7 版本中，SSL 默认通过自签名证书启用，而 MySQL Connector/Python 默认也会使用加密连接。

到目前为止的示例都存在一个重大缺陷：它们不仅硬编码了连接地址，还硬编码了用户名，尤其是密码。这导致代码难以维护，并且存在安全隐患，因为任何能访问源代码的人都能看到密码。硬编码连接选项还意味着开发环境和生产环境必须共享相同的连接选项，或者部署流程需要修改源代码来更新配置参数。

### 警告

切勿将密码存储在源代码中。

这两种方式都不理想，因此必须寻找替代方案。下一节将讨论一种替代方法：使用配置文件。

## 配置文件

直接在调用创建 MySQL 连接的函数中指定连接选项的方法，对于快速测试非常有用，但在实际应用中既不实用也不安全（尤其是密码）。本节将首先讨论几种替代方案，然后详细介绍如何使用 MySQL 配置文件。

### 硬编码配置的替代方案

有几种方法可以避免将连接配置硬编码到源代码中。每种方法都有其优缺点，因此并非“一刀切”。本文将讨论四种方法：

*   交互式询问信息

*   使用环境变量

*   从应用程序自身的配置文件或命令行参数中读取信息

*   使用 MySQL 配置文件。

如果你正在编写一个可供不同用户使用的程序，交互式方法非常理想，因为无法预知程序将以哪个用户身份连接。这也是将密码传递给程序的最安全方式。然而，对于更接近守护进程的程序来说，每次需要重启时都手动启动进程，这种方式并不方便。

环境变量可用于指定会话的选项。子进程会继承父进程的环境，因此环境变量可用于将设置传递给子进程，例如从 shell 传递给应用程序。这是一种无需文件或解析命令行选项即可配置应用程序的好方法。例如，这是配置运行在 Docker 等容器内的应用程序的常用方式。^(³)

使用环境变量也有一些缺点。当自动启动进程时，需要将环境变量存储在文件中，这最终会变成配置文件的另一种格式。此外，环境变量通常生命周期较长；例如，如果应用程序自行启动新进程，默认情况下会传递其环境变量，包括密码等潜在的秘密信息。高权限用户也可能读取到环境变量。因此，使用环境变量时应格外小心。

使用应用程序自身的配置文件或将选项作为命令行参数提供，意味着所有配置都在一个地方完成。在这种情况下，MySQL 选项与其他选项的处理方式相同，编写代码时只需将这些选项及其值传递给 MySQL 连接即可。

### 警告

将密码作为命令行参数时要非常小心。主机上的其他用户可能能够看到传递给程序的参数，例如在 Linux 上使用 `ps` 命令。因此，建议不要将密码指定为命令行参数。

然而，还有另一种方法。MySQL Connector/Python 原生支持读取 MySQL 配置文件。与使用应用程序自身的配置文件相比，采用这种方法的原因包括：应用程序可能除了 MySQL 相关选项外不需要配置文件，或者应用程序配置和 MySQL 配置可能由不同的人管理。后一种情况可能发生在：开发者负责定义应用程序本身的行为，而数据库管理员负责管理 MySQL 特定选项。

由于本书侧重于使用 MySQL Connector/Python 的功能，而非通用的 Python 编程，因此四种选项中唯一会详细讨论的是使用 MySQL 配置文件的方法。

### 使用 MySQL 配置文件

MySQL 使用 `INI` 文件格式作为其配置文件。以下是一个简单的示例，用于配合 MySQL Connector/Python 使用，其配置与本章前面部分相同：

```
[connector_python]
user     = pyuser
host     = 127.0.0.1
port     = 3306
password = Py@pp4Demo
```

有两个连接选项用于控制 MySQL 配置文件的使用：

*   `option_files`：此选项指定要读取的一个或多个配置文件的路径。该值可以是字符串或字符串列表。没有默认值。
*   `option_groups`：此选项指定要读取哪些选项组。选项组以方括号内的名称指定；在示例配置中，选项组是 `connector_python`。该值是一个包含组名称的字符串列表。默认情况下，会读取 `client` 和 `connector_python` 组。

按照惯例，MySQL 配置文件在 Microsoft Windows 上称为 `my.ini`，在其他平台上称为 `my.cnf`。从功能角度来看，对文件名或文件扩展名没有要求。

需要注意的一个重要特性是，`option_groups` 选项并不会平等对待所有组。具体来说，`connector_python` 组是特殊的，因为该组中的所有选项都必须有效，否则会引发 `ValueError` 异常。对于其他组，未知选项会被忽略。忽略未知选项的原因是，多个程序可能会读取相同的选项组。例如，`mysql` 命令行客户端和其他 MySQL 客户端程序也会读取 `client` 组。

清单 2-3 展示了一个示例，该示例通过从程序所在目录下的 `my.ini` 文件中读取连接选项来连接到 MySQL。

```
import mysql.connector
db = mysql.connector.connect(
option_files="my.ini")
print(__file__ + " - 单个配置文件:")
print(
"数据库连接的 MySQL 连接 ID: {0}"
.format(db.connection_id)
)
db.close()
清单 2-3
使用 MySQL 配置文件
```

输出与之前打印连接 ID 的示例类似，例如：

```
listing_2_3.py - 单个配置文件:
MySQL 连接 ID 为数据库: 35
```

在某些情况下，您可能希望将 MySQL 配置拆分成多个文件。例如，假设多个应用程序需要连接到同一个 MySQL 后端，因此它们共享主机和端口信息，但每个应用程序使用不同的凭据进行连接。继续这个例子，可以创建两个文件 `my_shared.ini` 和 `my_app_specific.ini`，内容如下：

`my_shared.ini`：

```
[client]
host     = 127.0.0.1
port     = 3306
```

`my_app_specific.ini`：

```
[connector_python]
user     = pyuser
password = Py@pp4Demo
```

对测试程序唯一需要做的更改是将 `option_files` 的值改为一个列表。为了演示如何设置 `option_groups` 选项，也将其添加到程序中。最终的源代码如清单 2-4 所示。

```
import mysql.connector
db = mysql.connector.connect(
option_files = [
"my_shared.ini",
"my_app_specific.ini"
],
option_groups = [
"client",
"connector_python"
]
)
print(__file__ + " - 两个配置文件:")
print(
"数据库连接的 MySQL 连接 ID: {0}"
.format(db.connection_id)
)
db.close()
清单 2-4
使用多个配置文件
```

输出如下（ID 除外，每次执行都会变化）：

```
listing_2_4.py - 两个配置文件:
MySQL 连接 ID 为数据库: 42
```

最后一个需要考虑的是路径名。如果指定了相对路径，则 Python 执行的目录将用作基目录。例如，执行程序的以下命令（ID 通常会不同）：

```
PS C:\MySQL> python Source/test.py
MySQL 连接 ID 为数据库: 56
```

这是在 `C:\MySQL` 为当前工作目录时执行的。如果 `test.py` 中有 `option_files="my.ini"`，那么 `my.ini` 文件必须位于 `C:\MySQL` 中。

另一个注意事项是，对于 Microsoft Windows，可以使用反斜杠 (`\`) 或正斜杠 (`/`) 来分隔路径组件（目录），两者都是可选的。

至此，关于配置文件的讨论就结束了。本章的最后一个主题是 MySQL Connector/Python 为连接支持的其他选项。

## 通用配置

到目前为止，讨论的配置选项仅限于指定连接位置、连接身份以及是否使用 SSL。还有其他一些选项与应用程序的行为更相关。这些选项是本节的讨论主题。

本章前面部分未包含在连接选项列表中的选项，汇总在表 2-2 至表 2-5 中，每个表对应以下选项类型之一：连接、字符集、查询行为以及警告。本书的其余部分将包含使用其中一些选项的示例。

### 连接

除了“创建连接”一节中讨论的选项外，还有更多连接选项。它们虽然不常用，但在某些用例中可能是必需的。这些选项汇总在表 2-2 中。表格之后将对其中一些选项进行更详细的讨论。

表 2-2 较少使用的连接相关选项

| 名称 | 默认值 | 描述 |
| --- | --- | --- |
| `auth_plugin` |   | 指定要使用的身份验证插件。例如，当使用 MySQL Connector/Python 2.1 连接到 MySQL Server 8.0 时，需要此选项，因为旧版 MySQL Connector/Python 不支持服务器的默认身份验证插件。 |
| `client_flags` |   | 通过标志配置多个选项的另一种方式。 |
| `compress` | `False` | 启用时，网络流量将被压缩。 |
| `connection_timeout` |   | 创建连接时，等待超时的时间。 |
| `converter_class` |   | 指定一个自定义转换器类，用于将原始行数据转换为 Python 类型。 |
| `failover` |   | 一个字典元组，指定当主连接失败时，MySQL Connector/Python 可以故障转移到的备用 MySQL Server 实例。仅在使用 `mysql.connector.connect()` 函数时支持。 |
| `force_ipv6` | `False` | 当为 `True` 时，尽可能使用 IPv6。 |
| `pool_name` | 自动生成 | 连接池的名称。默认情况下，名称由 `host`、`port`、`user` 和 `database` 连接选项的值拼接而成。名称长度最多为 `pooling.CNX_POOL_MAXNAMESIZE`（默认为 64）个字符，允许使用字母数字字符以及以下字符：.、_、:、-、*、$ 和 #。仅在使用 `mysql.connector.connect()` 函数或直接实例化 `pooling.MySQLConnectionPool` 构造函数类时支持。 |
| `pool_reset_session` | `True` | 当为 `True` 时，连接返回池时会重置会话变量。仅在使用 `mysql.connector.connect()` 函数或直接实例化 `pooling.MySQLConnectionPool` 构造函数类时支持。 |
| `pool_size` | `5` | 连接池中保持的连接数。该值必须至少为 1，最多为 `pooling.CNX_POOL_MAXSIZE`（默认为 32）。仅在使用 `mysql.connector.connect()` 函数或直接实例化 `pooling.MySQLConnectionPool` 构造函数类时支持。 |
| `use_pure` | `False` | 当为 `True` 时，使用连接器的纯 Python 实现。当为 `False` 时，使用 C 扩展。如果未指定该选项，默认在安装了 C 扩展的情况下使用它；否则回退到纯 Python 实现。仅在使用 `mysql.connector.connect()` 函数时支持。大多数情况下，建议使用 C 扩展。 |

`compress` 选项可用于通过压缩应用程序与 MySQL Server 之间（以及反向）传输的数据来减少网络流量，但代价是增加额外的计算资源。如果向服务器发送大型 SQL 语句，或向应用程序返回大型查询结果，且应用程序安装在远程主机上，此选项尤其有用。

有四个选项值得更多关注，即 `failover` 和 `pool` 选项。`failover` 选项可用于定义一个或多个 MySQL Server 实例，当与主实例的连接失败时，MySQL Connector/Python 将故障转移到这些实例。每个备用 MySQL Server 实例在元组或列表中指定为一个字典。`pool` 选项用于设置一个连接池，应用程序可以从该池请求连接。这些选项将在第 5 章中更详细地讨论。

`client_flags` 选项可用于设置多个选项。可用的选项列表可以通过 `ClientFlag` 常量的 `get_full_info()` 方法确定：

```python
from mysql.connector.constants import ClientFlag
print("\n".join(
sorted(ClientFlag.get_full_info())
))
```

Connector/Python 8.0.11 的输出如代码清单 2-5 所示。首先列出客户端标志的名称，然后是该标志控制内容的描述。大多数标志也有专用的选项，但还有一些额外的标志（如 `INTERACTIVE`）只能通过 `client_flags` 选项设置。

```
CAN_HANDLE_EXPIRED_PASSWORDS : 对于密码过期的连接，不关闭连接
COMPRESS : 可以使用压缩协议
CONNECT_ARGS : 客户端支持连接属性
CONNECT_WITH_DB : 可以在连接时指定数据库
DEPRECATE_EOF : 客户端不再需要 EOF 包
FOUND_ROWS : 返回找到的行数而非受影响的行数
IGNORE_SIGPIPE : 忽略 SIGPIPE 信号
IGNORE_SPACE : 忽略 '' 前的空格
INTERACTIVE : 这是一个交互式客户端
LOCAL_FILES : 可以使用 LOAD DATA LOCAL
LONG_FLAG : 获取所有列标志
LONG_PASSWD : 新的更安全的密码
MULTI_RESULTS : 启用/禁用多结果集
MULTI_STATEMENTS : 启用/禁用多语句支持
NO_SCHEMA : 不允许使用 database.table.column 格式
ODBC : ODBC 客户端
PLUGIN_AUTH : 客户端支持插件身份验证
PLUGIN_AUTH_LENENC_CLIENT_DATA : 允许身份验证响应包大于 255 字节
PROTOCOL_41 : 新的 4.1 协议
PS_MULTI_RESULTS : PS 协议中的多结果集
REMEMBER_OPTIONS :
RESERVED : 4.1 协议的旧标志
SECURE_CONNECTION : 新的 4.1 身份验证
SESION_TRACK : 能够处理服务器状态变化信息
SSL : 握手后切换到 SSL
SSL_VERIFY_SERVER_CERT :
TRANSACTIONS : 客户端了解事务
```

代码清单 2-5 客户端标志列表

要配置 `client_flags`，请指定一个应启用或禁用的标志列表。要启用标志，只需指定标志名称；要禁用标志，请在名称前添加减号。代码清单 2-6 展示了一个示例，告知连接这是一个交互式连接，但不能处理过期密码。

```python
import mysql.connector
from mysql.connector.constants import ClientFlag
connect_args = {
"host": "127.0.0.1",
"port": 3306,
"user": "pyuser",
"password": "Py@pp4Demo",
"client_flags": [
ClientFlag.INTERACTIVE,
-ClientFlag.CAN_HANDLE_EXPIRED_PASSWORDS
]
};
db = mysql.connector.connect(
**connect_args
)
print(__file__ + " - 客户端标志:")
print(
"db 的 MySQL 连接 ID: {0}"
.format(db.connection_id)
)
db.close()
```

代码清单 2-6 在连接中使用客户端标志

这将产生以下输出（同样，ID 值除外）：

```
listing_2_6.py - 客户端标志:
db 的 MySQL 连接 ID: 60
```

`use_pure` 选项可用于指定是使用 C 扩展还是连接器的纯 Python 实现。C 扩展比纯实现提供更好的性能，尤其是在处理大型结果集和预编译语句时。另一方面，纯 Python 实现支持更多平台，拥有更多功能，并且更容易修改源代码。在 8.0.11 及更高版本中，如果安装了 C 扩展，则默认使用它，而早期版本默认使用纯 Python 实现。

也可以通过导入 `_mysql_connector` 模块（而不是通常的 `mysql.connector` 模块）来使用 C 扩展。第 4 章中包含一个使用 C 扩展的示例。

其他连接选项将不再详细讨论。相反，重点将转移到字符集选项上。

### 字符集

字符集定义了字符的编码方式。在互联网早期，常使用 ASCII 字符集。ASCII 为每个字符使用七位，这虽然节省空间，但意味着只有 128 个不同的字符可用。这对于英文纯文本来说效果不错，但缺少其他语言的字符。多年来，人们使用了各种其他字符集，例如拉丁字符集。

特定于区域设置的字符集有助于支持所有语言，但缺点是不同语言需要不同的编码。对此的一种应对方案是统一码转换格式（UTF）编码；其中 UTF-8 尤其流行。UTF-8 使用可变数量的字节来存储字符。最初的 128 个 ASCII 字符在 UTF-8 中具有相同的编码；其他字符则使用两到四个字节。

直到 MySQL Server 5.7（含），服务器端的默认字符集是 Latin1，但在 MySQL 8.0 中，当 `utf8mb4` 成为默认字符集时，这一情况发生了变化。`mb4` 后缀表示每个字符最多使用四个字节（mb = 多字节）。之所以需要这样做，是因为 MySQL 中之前的 `utf8` 意味着每个字符最多支持三个字节。然而，三字节的 UTF-8 实现会遗漏一些表情符号，并且已被弃用，因此最好使用四字节变体。Connector/Python 在 8.0.12 版本之前的默认字符集是 `utf8`，这是 UTF-8 的三字节实现（在 MySQL Server 中称为 `utf8` 或 `utf8mb3`）。从 8.0.12 版本开始，默认字符集与 MySQL Server 一样，是 `utf8mb4`。

此外，还需要考虑排序规则的概念。排序规则定义了如何比较两个字符或字符序列，例如，在比较时 ä 和 a 是否应被视为相同字符，以及 ss 是否等于 ß（德语尖音 s）。排序规则还定义了字符的排序顺序以及比较是否区分大小写。每个字符集都有一个默认排序规则，但也可以显式指定排序规则。

### 提示

除非你有特定的国家/地区要求，否则在选择 `utf8` 或 `utf8mb4` 作为字符集时，MySQL Server 中的默认排序规则通常是一个不错的选择。

MySQL 中可用的字符集和排序规则在不同版本之间通常变化不大。然而，MySQL Server 8.0 的主要变化之一是增加了一系列 UCA 9.0.0 排序规则。有关可用字符集及其默认排序规则的信息，可以使用信息模式中的 `CHARACTER_SETS` 表来查找，如清单 2-7 所示。

```
mysql> SELECT CHARACTER_SET_NAME AS Name,
DEFAULT_COLLATE_NAME
FROM information_schema.CHARACTER_SETS
ORDER BY CHARACTER_SET_NAME;
+----------+----------------------+
| Name     | DEFAULT_COLLATE_NAME |
+----------+----------------------+
| armscii8 | armscii8_general_ci  |
| ascii    | ascii_general_ci     |
| big5     | big5_chinese_ci      |
| binary   | binary               |
...
| ujis     | ujis_japanese_ci     |
| utf16    | utf16_general_ci     |
| utf16le  | utf16le_general_ci   |
| utf32    | utf32_general_ci     |
| utf8     | utf8_general_ci      |
| utf8mb4  | utf8mb4_0900_ai_ci   |
+----------+----------------------+
41 rows in set (0.00 sec)
```

清单 2-7 MySQL 8.0.11 中的字符集排序规则

类似地，可以使用 `COLLATIONS` 表来确定特定字符集可用的排序规则。清单 2-8 显示了 `utf8mb4` 字符集的输出。

```
mysql> SELECT COLLATION_NAME, IS_DEFAULT
FROM information_schema.COLLATIONS
WHERE CHARACTER_SET_NAME = 'utf8mb4';
+----------------------------+------------+
| COLLATION_NAME             | IS_DEFAULT |
+----------------------------+------------+
| utf8mb4_general_ci         |            |
| utf8mb4_bin                |            |
| utf8mb4_unicode_ci         |            |
...
| utf8mb4_0900_ai_ci         | Yes        |
| utf8mb4_de_pb_0900_ai_ci   |            |
| utf8mb4_is_0900_ai_ci      |            |
| utf8mb4_lv_0900_ai_ci      |            |
...
| utf8mb4_vi_0900_as_cs      |            |
| utf8mb4_ja_0900_as_cs      |            |
| utf8mb4_ja_0900_as_cs_ks   |            |
| utf8mb4_0900_as_ci         |            |
| utf8mb4_ru_0900_ai_ci      |            |
| utf8mb4_ru_0900_as_cs      |            |
+----------------------------+------------+
73 rows in set (0.00 sec)
```

清单 2-8 `utf8mb4` 字符集可用的排序规则

输出显示了 MySQL Server 8.0.11 中 `utf8mb4` 可用的 73 种排序规则。排序规则名称由几个部分组成：

*   字符集名称

*   排序规则针对哪个国家/地区（例如 `ja` 代表日本），或者是否属于更通用的类型

*   修饰符（重音）：并非所有排序规则都有这些修饰符。例如 `ai` 表示不区分重音，`as` 表示区分重音，`ci` 表示不区分大小写，`cs` 表示区分大小写。

### 提示

MySQL 中字符集和排序规则的主题非常庞大。如需更深入的讨论，请参阅 [`https://dev.mysql.com/doc/refman/en/charset.html`](https://dev.mysql.com/doc/refman/en/charset.html) 及其中的参考资料。

MySQL Connector/Python 有三个与字符集和排序规则相关的选项。这些选项总结在表 2-3 中。

表 2-3 字符集相关选项

| 名称 | 默认值 | 描述 |
| --- | --- | --- |
| `charset` | `utf8mb4` | 用于连接的字符集。在 MySQL Connector/Python 8.0.11 及更早版本中，默认值为 `utf8`。在大多数情况下，建议使用 `utf8mb4`。 |
| `collation` | `utf8mb4_general_ci` | 用于字符串比较和排序的排序规则。在许多情况下，可以使用默认值。MySQL Connector/Python 8.0.11 及更早版本的默认值为 `utf8_general_ci`。在 MySQL Server 8.0 中，`utf8mb4` 字符集的默认排序规则是 `utf8mb4_0900_ai_ci`，除非有特定要求，否则这通常是一个不错的选择。 |
| `use_unicode` | `True` | 是否将查询结果中的字符串作为 Python Unicode 字面量返回。默认值为 `True`，这通常也是最佳值。 |

清单 2-9 展示了一个配置字符集相关选项的示例。

```python
import mysql.connector
connect_args = {
"host": "127.0.0.1",
"port": 3306,
"user": "pyuser",
"password": "Py@pp4Demo",
"charset": "utf8mb4",
"collation": "utf8mb4_unicode_ci",
"use_unicode": True
};
db = mysql.connector.connect(
**connect_args)
print(__file__ + " - Setting character set:")
print(
"MySQL connection ID for db: {0}"
.format(db.connection_id)
)
db.close()
```

清单 2-9 指定字符集和排序规则

可用的字符集和排序规则已编码到 MySQL Connector/Python 源代码中。这意味着当你升级 MySQL Server 时，如果包含了新的字符集或排序规则，你只有在将 MySQL Connector/Python 更新到包含对新字符集和排序规则支持的版本后，才能在 Python 程序中使用它们。

### 提示

如果升级了 MySQL 服务器，您可能还需要升级 MySQL Connector/Python，以支持所有新功能。

在初始连接到 MySQL 服务器后，可以更改连接使用的字符集和排序规则。最佳方法是使用 `set_charset_collation()` 方法更改连接的 `charset` 和 `collation` 属性，如清单 2-10 所示。请注意，与其他示例不同，此示例首先实例化 `MySQLConnection` 类，以便在创建连接之前打印初始字符集和排序规则。

```
import mysql.connector
db = mysql.connector.MySQLConnection()
# 打印标题和初始设置
print(
    "{0:<9s}   {1:<7s}   {2:<18s}".format(
        "阶段", "字符集", "排序规则"
    )
)
print("-" * 40)
print(
    "{0:<9s}   {1:<7s}   {2:<18s}".format(
        "初始", db.charset, db.collation
    )
)
# 创建连接
connect_args = {
    "host": "127.0.0.1",
    "port": 3306,
    "user": "pyuser",
    "password": "Py@pp4Demo"
};
db.connect(**connect_args)
# 连接不会更改设置
print(
    "{0:<9s}   {1:<7s}   {2:<18s}".format(
        "已连接",
        db.charset, db.collation
    )
)
# 仅更改字符集
db.set_charset_collation(
    charset = "utf8mb4"
)
print(
    "{0:<9s}   {1:<7s}   {2:<18s}".format(
        "字符集", db.charset, db.collation
    )
)
# 仅更改排序规则
db.set_charset_collation(
    collation = "utf8mb4_unicode_ci"
)
print(
    "{0:<9s}   {1:<7s}   {2:<18s}".format(
        "排序规则",
        db.charset, db.collation
    )
)
# 同时更改字符集和排序规则
db.set_charset_collation(
    charset   = "latin1",
    collation = "latin1_general_ci"
)
print(
    "{0:<9s}   {1:<7s}   {2:<18s}".format(
        "两者", db.charset, db.collation
    )
)
db.close()
```

清单 2-10 更改连接的字符集

从示例中可以看出，即使在建立连接之前，也可以使用字符集和排序规则属性。但是，在建立连接之前，无法使用 `set_charset_collation()` 方法更改字符集或排序规则。

### 注意

始终使用 `set_charset_collation()` 方法来更改连接的字符集和/或排序规则。与直接执行 `SET NAMES` 作为 SQL 语句相比，它确保 `Connector/Python` 知道哪些设置用于将字节数组转换为 Python 字符串（请参阅下一章），字符集和排序规则的选择会针对 `Connector/Python` 已知的设置进行验证，并且 C 扩展设置保持同步。

建立连接不会更改 `charset` 和 `collation` 属性的值。字符集可以单独更改，在这种情况下，排序规则将设置为该字符集的默认值。在此示例中，字符集设置为 `utf8mb4`，因此默认排序规则为 `utf8mb4_general_ci`。

排序规则也可以单独设置，最后同时设置字符集和排序规则。使用 8.0.11 版本执行清单 2-10 中程序的输出是：

```
Stage       charset   collation

Initial     utf8      utf8_general_ci
Connected   utf8      utf8_general_ci
Charset     utf8mb4   utf8mb4_general_ci
Collation   utf8mb4   utf8mb4_unicode_ci
Both        latin1    latin1_general_ci
```

如果您使用的是 `MySQL Connector/Python` 8.0.12 或更高版本，则初始和已连接状态的字符集和排序规则为 `utf8mb4` 和 `utf8mb4_general_ci`。

### 查询行为

有几个选项控制查询的行为。这些选项的范围从定义是否允许某些功能（通过事务配置）到定义 `MySQL Connector/Python` 如何处理结果。这些选项列在表 2-4 中。

表 2-4 查询相关选项

| 名称 | 默认值 | 描述 |
| --- | --- | --- |
| `allow_local_infile` | `True` | 是否允许 `LOAD DATA LOCAL INFILE` 语句。 |
| `autocommit` | `False` | 当为 `True` 时，每次查询后都会隐式执行 `COMMIT`。 |
| `buffered` | `False` | 当为 `True` 时，结果集将立即被获取并缓存在应用程序中。 |
| `consume_results` | `False` | 当为 `True` 时，如果存在未获取的行并且执行了新查询，则会自动获取查询结果。 |
| `database` | | 对于未显式指定表所属数据库的查询，用作默认数据库（模式）。 |
| `raw` | `False` | 默认情况下，使用游标时，结果值会转换为 Python 类型。将此选项设置为 `True` 时，结果将不经转换直接返回。 |
| `sql_mode` | （服务器默认值） | 执行查询时使用的 SQL 模式。请参阅 `https://dev.mysql.com/doc/refman/en/sql-mode.html`。 |
| `time_zone` | | 设置后，时间戳将转换为该时区，而不是使用服务器端时区。 |

第 3 章和第 4 章将讨论其中几个选项，包括使用这些选项的代码示例。

### 警告

以正确的方式处理警告和错误非常重要。否则可能导致数据损坏或丢失。当您使用游标时，有两个选项控制 `MySQL Connector/Python` 如何处理警告（游标将在下一章讨论）。这些选项如表 2-5 所示。

表 2-5 游标的警告相关选项

| 名称 | 默认值 | 描述 |
| --- | --- | --- |
| `get_warnings` | `False` | 当设置为 `True` 时，每次查询后会自动获取警告。 |
| `raise_on_warnings` | `False` | 当设置为 `True` 时，警告会导致引发异常。 |

由于正确处理警告和错误非常重要，第 9 章专门讨论了此主题。

## 总结

本章介绍了如何创建和配置从 Python 程序到 MySQL 服务器数据库的连接。讨论了以下主题：

*   四种建立连接的不同方式，包括初始配置。`mysql.connector.connect()` 函数是四种方法中最灵活的。
*   配置选项。
*   连接的最佳实践：关闭连接，使用 SSL/TLS 加密流量，不要在源代码中硬编码连接选项（特别是密码）。
*   MySQL 配置文件。
*   字符集。

能够创建到数据库的连接固然很好，但除非能够执行查询，否则它并不是很有用。接下来的两章将介绍查询执行，从更基本的用例开始。

脚注 1