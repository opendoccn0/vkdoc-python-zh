# psql -h localhost -U myusername
```

您将被提示输入密码（`mypassword`）。一旦输入，您将直接连接到数据库，如图 13-6 所示。

![](img/118156_4_En_13_Fig6_HTML.jpg)

一段代码通过指定的主机和用户 localhost 以及我的用户名分别启动 Postgre S Q L 会话。在提供用户密码后，它成功连接到 Postgre S Q L 数据库，显示提示 my user name= hash，其中可以执行 S Q L 命令。

图 13-6

使用 psql 访问数据库

关于如何使用`psql`管理数据库及其中的数据，本书的范围之外。那些想了解更多的人可以在官方网站（[`https://www.postgresql.org/docs/`](https://www.postgresql.org/docs/））上找到大量的 PostreSQL 文档，以及许多网络教程。

以下是最基本的命令：

*   `\l` 获取数据库列表

*   `\c` 连接到列表中的特定数据库

*   `\dr` 一旦连接到数据库，您将获得表列表

*   `\q` 退出 psql

最后，要退出容器 shell，使用以下命令：

```
- exit
```

这些命令是您完成本书中示例所需的必要基本命令。如果您已经对数据库进行了一些浏览，您会发现它完全是空的。稍后我们将看到如何使用 SQLAlchemy 库生成表，并用 Python 填充数据。

但`psql`虽然是一个强大的工具，但并非唯一可用的工具。实际上，您可以使用另一个在浏览器上运行的应用程序进行图形化操作：pgAdmin。它也作为容器在 Docker 上可用。您可以使用以下命令下载镜像：

```
$ docker pull dpage/pgadmin4:latest
```

一旦下载了镜像，您可以在容器中运行 pgAdmin。

```
$ docker run --name "pgadmin4" -p 8082:80 -e "PGADMIN_DEFAULT_EMAIL=user@domain.com" -e "PGADMIN_DEFAULT_PASSWORD=SuperSecret" -d dpage/pgadmin4
```

一旦在 Docker 上启动了容器，我们需要有一个可用的网络服务。要登录，打开浏览器并加载页面`https://localhost:8082`。如果一切顺利，您应该会看到一个登录页面，如图 13-7 所示。

![](img/118156_4_En_13_Fig7_HTML.jpg)

一个截图显示了具有电子邮件 ID 和密码字段的用户登录页面，使用户能够安全登录。

图 13-7

pgAdmin 应用程序的登录页面

您可以使用容器启动时指定的凭据（用户：`user@`[`domain.com`](http://domain.com) 和密码：`SuperSecret`）进行登录。登录后，您将访问 pgAdmin 仪表板（见图 13-8）。从这里您可以管理一个或多个 PostgreSQL 数据库实例。这是一个非常强大的管理工具。

![](img/118156_4_En_13_Fig8_HTML.png)

一个截图展示了 P g Admin，提供文件管理、对象工具和帮助资源等功能。它提供了一个全面的 Postgre S Q L 管理界面，包括用于开发人员、DBA 和系统管理员的工具，包括 S Q L 查询能力和过程代码调试。

图 13-8

pgAdmin 仪表板

在此阶段，下一步将是添加一个新的数据库服务器。但在那之前，我们需要知道数据库运行在哪个 IP 地址上。为此，从终端运行以下命令：

```
$ docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' postgres
'172.17.0.2'
```

在我的情况下，它运行在地址 172.17.0.2 上。如果您得到的是不同的地址，只需使用那个地址即可。点击“添加新服务器”按钮，将出现一个表单，其中包含几个需要填写的字段。为此正确地填写字段，如图 13-9 所示。（您只需要填写“常规”和“连接”面板。）

![](img/118156_4_En_13_Fig9_HTML.png)

一个截图显示了注册服务器界面，具有“常规”、“连接”、“SSH 隧道”和“高级参数”选项。它允许用户输入服务器详细信息，如主机名、端口、用户名和密码，便于数据库管理中的服务器注册。

图 13-9

pgAdmin 仪表板

点击“保存”按钮以添加新的数据库服务器。图表将立即显示数据库的各种实时指标（见图 13-10）。关于 pgAdmin 的详细解释超出了本书的范围，但如果你想要与 PostgreSQL 数据库一起工作，了解它很重要。我建议通过 Web 上的文档进一步学习这一主题（[`https://www.pgadmin.org/docs/`](https://www.pgadmin.org/docs/））。

![](img/118156_4_En_13_Fig10_HTML.jpg)

一个截图显示了 P g Admin 界面，具有文件、对象、工具和帮助选项。它提供了一个对象资源管理器，包含服务器详细信息以及系统统计信息，如服务器会话、每秒事务、元组操作以及包括会话信息和锁定在内的服务器活动。

图 13-10

pgAdmin 上的 PostgreSQL 实时指标



### 使用 Python 与 PostgreSQL 数据库

现在，您已经在系统上安装了一个真实的 PostgreSQL 数据库，并配备了所有必要的管理工具，您可以开始了解如何以编程方式与之交互。SQLAlchemy 是一个强大的库，如前所述，它与所使用的数据库类型无关，因此在这里学习的 PostgreSQL 知识也适用于任何其他数据库。

首先，在您的系统上安装该库（如果尚未安装）。

```
$ pip install sqlalchemy
```

安装完成后，让我们创建一个引擎，它负责与数据库通信。这隐藏了不同数据库连接的具体细节，让程序员只需关注提供必要的凭据。

```
>>> from sqlalchemy import create_engine
>>> DATABASE_URL = "postgresql://myusername:mypassword@localhost:5432/postgres"
>>> engine = create_engine(DATABASE_URL)
```

一旦建立了连接，接下来要做的就是创建一个表，然后您需要向其中添加数据。有几种方法可以做到这一点；其中一种是在 `Table` 对象中创建一个，您在其中指定不同的列作为元素。

```
>>> from sqlalchemy import create_engine, MetaData, Table, Column, Integer, String
>>> meta = MetaData()
>>> students = Table(
...    'students', meta,
...    Column('id', Integer, primary_key = True),
...    Column('name', String),
...   Column('lastname', String),
... )
meta.create_all(engine)
```

这完全是程序化的，没有任何 SQL 语句。相反，使用 `Table` 和 `Column` 等类来定义表及其中的值。现在数据库中有一个新的 `students` 表，尽管它是空的。使用前面描述的工具，您可以检查它是否已创建，如图 13-11 所示。

![](img/118156_4_En_13_Fig11_HTML.jpg)

图 13-11

以用户名 my username 连接到 postgres 数据库后，表显示了信息。它列出了 public 模式下的一个名为 students 的关系，表示它是由用户名 my username 拥有的表。

现在您只需使用 SQL `INSERT` 语句填充它即可。我们仍然不会使用 SQL 语言——只使用 Python 对象和函数，这些函数会为您创建 SQL 语句。好事是，它会专门为我们正在工作的数据库执行此操作。这很重要，因为 SQL 语句的语法并非对所有数据库都相同。

```
>>> from sqlalchemy import insert
>>> stmt = insert(students).values(id=1, name='Mary', lastname='Shelley')
```

如果您好奇，可以很容易地看到其对应的 SQL 语句。

```
>>> print(stmt)
INSERT INTO students (id, name, lastname) VALUES (:id, :name, :lastname)
```

但您还没有真正做任何事情。现在您需要将此 SQL 语句发送到数据库以使其生效。

```
>>> compiled = stmt.compile()
>>> with engine.connect() as conn:
...     result = conn.execute(stmt)
...     conn.commit()
```

您现在所做的是在 `students` 表中添加一行值。您只是分两步完成的：首先创建 SQL 语句，然后连接到数据库并执行该语句。现在让我们进一步，使用单个命令创建多行。

```
>>> with engine.connect() as conn:
...     result = conn.execute(
...         insert(students),
...         [
...             {'id': 2, 'name': 'Bram', 'lastname': 'Stoker'},
...             {'id': 4, 'name': 'Harry', 'lastname': 'Potter'},
...         ],
...     )
...     conn.commit()
```

在这个步骤中，一切都很简单，更程序化，甚至更远离 SQL。值由 `insert` 函数隐式生成，SQL 语句的概念在任何地方都没有出现。这一切都是在单个数据库连接的上下文中完成的（使用 `with` 块）。再次，您可以检查表的内容，如图 13-12 所示。

![](img/118156_4_En_13_Fig12_HTML.jpg)

图 13-12

查询学生表的内容

一旦创建了表并插入了数据，接下来需要做的就是读取数据。这基本上是一个 SQL `SELECT` 语句，但仍然只使用纯 Python 代码。回到更接近 SQL 语言的方案，我们通过将其从 Python 转换为 SQL 语句来定义 SQL 语句，这与我们之前创建的 `INSERT` 非常相似。我们选择表中所有标识码小于 10 的学生。

```
>>> from sqlalchemy import select
>>> stmt = select(students).where(students.c.id < 10)
```

如果您想看到相应的 SQL 语句，则可以使用 `print` 像之前一样。

```
>>> print(stmt)
SELECT students.id, students.name, students.lastname
FROM students
WHERE students.id < :id_1
```

现在您可以使用 SQLAlchemy 引擎在数据库上运行该语句。

```
>>> with engine.connect() as conn:
...     for row in conn.execute(stmt):
...          print(row)
...
(1, 'Mary', 'Shelley')
(2, 'Bram', 'Stoker')
(4, 'Harry', 'Potter')
```

如您所见，您已读取了表中的所有行（没有 `id > 9` 的学生）。现在让我们遵循先前的方案，进一步远离 SQL，提供更多程序化代码，并得到一个可重复使用的程序化结果：一个字典。例如，让我们从表中提取所有首字母和姓氏。

```
>>> stmt = select(students.c.lastname, students.c.name)
>>> with engine.connect() as conn:
...     resultset = conn.execute(stmt)
...
>>> result = resultset.all()
>>> d = dict(result)
>>> d
{'Shelley': 'Mary', 'Stoker': 'Brame', 'Potter': 'Harry'}
```



### 使用 Docker 和 Python 的 NoSQL 数据库 Mongo

MongoDB 是一种面向文档的 NoSQL 数据库管理系统。它使用二进制 JSON (BSON) 格式来表示数据，并将信息组织到集合中，而不是像关系数据库那样组织到表中。MongoDB 设计用于处理大量非结构化或半结构化数据，非常适合需要可扩展性和灵活性的应用程序。其定义特征之一是能够在单个文档中存储复杂的数据，例如数组嵌套文档。

与 PostgreSQL 类似，MongoDB 可以通过 Docker 在本地使用。实际上，各种 MongoDB 版本的镜像已经准备好并可供在线使用。您可以通过终端下载 MongoDB 最新版本的镜像，然后在 Docker 中运行它，如下所示：

```
$ docker pull mongo:latest
$ docker run --name mymongo -p 27017:27017 -d mongo:latest
```

一旦数据库安装并启动，我们就可以直接进入 Python 编程。由于 MongoDB 不使用 SQL，因此我们不能使用 SQLAlchemy 库。幸运的是，有一个专门为此数据库设计的库，称为 `pymongo`。您可以在系统上按以下方式安装它：

```
$ pip install pymongo
```

首先，让我们看看如何与 MongoDB 建立连接。`pymongo` 库为我们提供了一个 `MongoClient` 对象，类似于 SQLAlchemy 的 `Engine`，它负责建立和维护与数据库的连接。

```
>>> from pymongo import MongoClient
>>> client = MongoClient('localhost', 27017)
>>> db = client['mydatabase']
```

现在，Mongo 是一个非关系型数据库，不使用表。取而代之的是集合。这些集合包含数据，称为 *文档*，它们以 BSON 表示，BSON 是 JSON 的扩展二进制版本。在集合中创建的每个文档都有一个 `_id` 字段，它作为唯一的主键。如果没有明确指定，MongoDB 会自动生成此标识符。

与需要固定和预定义模式的关系数据库不同，MongoDB 集合中的文档可以有不同的结构。这种灵活性在数据高度变化的环境中特别有用。不指定模式，我们可以简单地使用字典加载数据。假设我们想存储以下数据：

```
>>> data = {
...     'name': 'Harry',
...     'lastname': 'Potter',
...     'age': 17,
...     'school': {
...        'name': 'Hogwarts',
...        'president': 'Dumbledore',
...        'country': 'Scotland'
...     }
... }
...
```

我们首先创建一个集合。然后，我们将我们的字典插入其中。插入过程将生成一个 ID，我们将打印出来。

```
>>> collection = db['mycollection']
>>> result = collection.insert_one(data)
>>> print(f'Inserted ID : {result.inserted_id}')
Inserted ID : 6560d6dc8ea8d34af921f340
```

从现在起，此 ID 将唯一关联到刚刚插入到 `mycollection` 中的数据（文档）。现在，让我们朝相反的方向前进。我们有一个包含多个集合的数据库。我们知道要搜索数据的集合，并希望根据某些查询提取它。假设我们想提取与姓名 Harry 相关的信息。我们与 MongoDB 数据库建立连接，然后选择要执行搜索的集合。

```
>>> from pymongo import MongoClient
>>> client = MongoClient('localhost', 27017)
>>> db = client['mydatabase']
>>> collection = db['mycollection']
```

现在我们可以执行搜索，查询的形式为一个字典。

```
>>> result = collection.find_one({'name':'Harry'})
>>> result
{'_id': ObjectId('6560d6dc8ea8d34af921f340'), 'name': 'Harry', 'lastname': 'Potter', 'age': 17, 'school': {'name': 'Hogwarts', 'president': 'Dumbledore', 'country': 'Scotland'}}
```

从结果中我们可以看到，我们已经获得了我们之前插入到数据库中的整个字典。ID 与我们插入时得到的 ID 相同。

## 摘要

本章简要介绍了使 Python 程序与关系数据库交互的方法。之所以简短，是因为如果您掌握了 Python 和 SQL，那么以 Python DB API 形式存在的两者之间的耦合就相当容易掌握。以下是本章涵盖的一些概念：

*   **Python DB API：** 此 API 为数据库包装模块应遵守的简单、标准化的接口提供，以便更容易编写与多个不同数据库一起工作的程序。

*   **连接：** 连接对象表示与 SQL 数据库的通信链接。您可以使用 `cursor` 方法从它获取单个游标。您还使用连接对象来提交或回滚事务。完成数据库操作后，可以关闭连接。

*   **游标：** 游标用于执行查询并检查结果。可以逐行检索结果行，也可以一次检索多个（或所有）行。

*   **类型和特殊值：** DB API 规定了构造函数和特殊值的名称集合。构造函数处理日期和时间对象，以及二进制数据对象。特殊值表示关系数据库的类型，例如 `STRING`、`NUMBER` 和 `DATETIME`。

*   **SQLite：** 这是一个小型、嵌入式的 SQL 数据库，其 Python 包装器包含在标准 Python 分发中，名称为 `sqlite3`。它速度快，使用简单，不需要设置单独的服务器。

*   **Docker：** 这是一个容器化平台，它使在称为 *容器* 的隔离环境中部署和运行应用程序变得容易。Docker 容器包含运行应用程序所需的一切，包括代码、依赖项和配置，确保开发和生产之间的一致性。

*   **PostgreSQL：** 这是一个开源的关系型数据库管理系统。它旨在可扩展并符合 SQL 标准。PostgreSQL 支持复杂的关系和事务，并提供广泛的数据类型。它以其可靠性、健壮性和处理复杂工作负载的能力而闻名。

*   **MongoDB：** 这是一个面向文档的 NoSQL 数据库管理系统。它使用 BSON 格式来表示数据，并将信息组织到集合中，而不是像关系数据库那样组织到表中。

### 本章新功能

| 函数 | 描述 |
| --- | --- |
| `connect(...)` | 连接到数据库并返回一个连接对象^(³⁸) |

### 接下来是什么？

持久性和数据库处理是许多（如果不是大多数）大型程序系统的重要组成部分。许多此类系统共享的另一个组件是网络，这将在下一章中介绍。

脚注 1



# 14. 网络编程

在本章中，我将向您展示 Python 如何帮助您编写使用网络（如互联网）作为重要组件的程序的各种方法。Python 是网络编程的一个非常强大的工具。许多库都提供了常见的网络协议及其各种抽象层的实现，因此您可以专注于程序的逻辑，而不是在电线间传输比特。此外，编写处理各种可能没有现有代码的协议格式的代码也很容易，因为 Python 在处理字节流模式方面非常出色（您已经在以各种方式处理文本文件时看到了这一点）。

由于 Python 提供了如此丰富的网络工具供您使用，我这里只能简要地介绍其网络功能。您可以在本书的其他地方找到一些其他示例。第 15 章讨论了面向 Web 的网络编程，而后续章节中的几个项目都使用了网络模块来完成工作。

在本章中，我将为您概述 Python 标准库中的一些网络模块。然后，我们将讨论`SocketServer`类及其相关内容，接着简要介绍同时处理多个连接的各种方法。最后，我将向您介绍 Twisted 框架，这是一个丰富且成熟的框架，用于在 Python 中编写网络应用程序。

**注意**

如果您有一个严格的防火墙，那么一旦您开始运行自己的网络程序并停止它们连接到网络时，它可能会警告您一次。您应该配置防火墙以允许 Python 执行其工作，或者如果防火墙具有交互式界面，则在被要求时简单地允许连接。请注意，尽管（或者尤其是）如果您自己编写了软件，但连接到网络的任何软件都可能是潜在的安全风险。

## 几个网络模块

在标准库中，您可以找到大量的网络模块，在其他地方还有更多。除了那些明显主要处理网络的模块之外，还有几个模块（例如，处理网络传输的各种数据编码形式的模块）可能被视为与网络相关。在这里，我们只需看看其中的一些核心模块。

### socket 模块

网络编程的基本组件是*套接字*。套接字基本上是一个“信息通道”，两端都有一个程序。这些程序可能位于不同的计算机上（通过网络连接），并且可以通过套接字相互发送信息。大多数 Python 网络编程都隐藏了`socket`模块的基本工作原理，并且不直接与套接字交互。

套接字有两种类型：服务器套接字和客户端套接字。创建服务器套接字后，您会告诉它等待连接。然后，它将在特定的网络地址（IP 地址和端口号的组合）上监听，直到客户端套接字连接。然后，它们可以开始通信。

处理客户端套接字通常比处理服务器端简单得多，因为服务器必须随时准备好处理客户端的连接，并且必须处理多个连接，而客户端只需连接、执行操作然后断开连接。在本章的后面部分，我将通过`SocketServer`类家族和 Twisted 框架讨论服务器编程。

套接字是`socket`模块中的`socket`类的实例。它使用最多三个参数进行实例化：地址族（默认为`socket.AF_INET`）、是否为流（`socket.SOCK_STREAM`，默认）或数据报（`socket.SOCK_DGRAM`）套接字，以及协议（默认为 0，这应该没问题）。对于普通的套接字，您实际上不需要提供任何参数。

服务器套接字使用其`bind`方法将其绑定到给定地址，然后调用`listen`方法。然后，客户端套接字可以使用其`connect`方法与`bind`中使用的相同地址连接到服务器。（在服务器端，例如，您可以使用`socket.gethostname`函数获取当前机器的名称。）在这种情况下，地址只是一个形式为`(host, port)`的元组，其中`host`是主机名（例如`www.example.com`）和`port`是端口号（一个整数）。`listen`方法接受一个单一参数，即其 backlog 的长度（在连接开始被拒绝之前允许排队等待接受连接的数量）。

一旦服务器套接字开始监听，它就可以开始接受客户端。这是通过`accept`方法完成的。此方法将阻塞（等待），直到客户端连接，然后它将返回一个形式为`(client, address)`的元组，其中`client`是客户端套接字，`address`是前面解释的地址。服务器可以按照自己的意愿处理客户端，然后再次调用`accept`开始等待新的连接。这通常在一个无限循环中完成。

**注意**

这里讨论的服务器编程形式称为*阻塞*或*同步*网络编程。在本章后面的“多个连接”部分，您将看到非阻塞或异步网络编程的示例，以及使用线程同时处理多个客户端的方法。

对于传输数据，套接字有两个方法：`send`和`recv`（表示“接收”）。您可以使用字符串参数调用`send`来发送数据，并可以使用所需的（最大）字节数调用`recv`来接收数据。如果您不确定使用哪个数字，1024 是一个不错的选择。

列表 14-1 和 14-2 显示了一个尽可能简单的客户端/服务器对示例。如果您在同一台机器上运行它们（首先启动服务器），服务器应该打印出有关获取连接的消息，然后客户端应该打印出从服务器接收到的消息。在这个简单的示例中，我们将在连接成功后关闭客户端和服务器。通常，服务器将保持活动状态并监听，同时为多个客户端提供服务。

**注意**



您使用的端口号通常受到限制。在 Linux 或 UNIX 系统中，您需要管理员权限才能使用小于 1024 的端口。这些低编号端口用于标准服务，例如，如果您有 Web 服务器，则端口 80 用于您的 Web 服务器。此外，如果您使用 Ctrl+C 停止服务器，例如，您可能需要等待一段时间才能再次使用相同的端口号（您可能会收到“地址已在使用中”的错误）。

```
import socket
server_address = ('localhost', 12345)
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client_socket.connect(server_address)
data = client_socket.recv(1024)
print(f"Received from server: {data.decode()}")
client_socket.close()
Listing 14-2
一个简单的客户端
```

```
import socket
server_address = ('localhost', 12345)
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_socket.bind(server_address)
server_socket.listen(1)
print(f"Waiting for connections on {server_address}")
client_socket, client_address = server_socket.accept()
print(f"Connecting from {client_address}")
message = "Hello, clients! Connection established."
client_socket.sendall(message.encode())
client_socket.close()
server_socket.close()
Listing 14-1
一个简单的服务器套接字
```

将服务器代码（Listing 14-1）保存为 `socket_server.py`，将客户端代码（Listing 14-2）保存为 `socket_client.py`。在 Listing 14-1 中，您可以看到服务器首先通过 IP（在本例中为 localhost，但您可以将其替换为 IP 地址）和端口号进行定义。然后，通过指定 IP 地址是 Internet 协议 v4 的 `socket.AF_INET` 参数以及它使用 TCP 协议的 `socket.SOCK_STREAM` 参数来创建服务器套接字。然后，使用 `socket.bind` 函数将套接字绑定到具有 IP 和端口号的服务器。代码的其余部分定义了与客户端套接字的监听和连接，以及随后的信息交换，在我们的情况下，这由简单的文本字符串组成。`socket.listen` 函数接受作为参数的最大套接字客户端数量，在我们的情况下是 1。

套接字客户端代码（Listing 14-2）要简单得多。首先定义您想要连接的服务器，包括 IP（localhost）和端口号。然后创建一个使用 TCP 协议的 IPv4 套接字，就像为服务器所做的那样。最后，连接到服务器。其余的是与文本字符串形式的信息交换相关的代码。

在每个程序的末尾，套接字都会关闭。

要测试此代码，您可以在同一台计算机上运行两个程序。首先打开一个终端并运行服务器代码：

```
$ python socket_server.py
```

如果一切顺利，以下消息将立即出现：

```
Waiting for connections on ('localhost', 12345)
```

然后服务器将监听来自客户端的连接。在第二个终端中，启动客户端程序：

```
$ python socket_client.py
```

此时，客户端连接到服务器，并将交换文本字符串，这些字符串将在终端中打印出来。最终，两个套接字都将关闭，程序将终止。示例如图 14-1 所示。

![](img/118156_4_En_14_Fig1_HTML.png)

图 14-1

在 Windows 命令提示符下，Python 套接字服务器在 localhost 端口 12345 上等待连接。客户端套接字连接，发送“Hello, clients!”感叹号连接已建立。服务器接收，可能打印。

图 14-1

套接字服务器和套接字客户端在两个不同的终端中执行

您可以在 Python 库参考和 Gordon McMillan 的 Socket Programming HOWTO（[`http://docs.python.org/dev/howto/sockets.xhtml`](http://docs.python.org/dev/howto/sockets.xhtml)）中找到有关 `socket` 模块的更多信息。

### urllib3 模块

在可用的网络库中，可能给您带来最大性价比的是 `urllib3`。它是一个 Python 库，提供了一种强大的接口来制作 HTTP 请求。它使您能够访问网络上的文件，就像它们位于您的计算机上一样。通过简单的函数调用，几乎您可以用统一资源定位符（URL）引用的任何内容都可以用作程序的输入。只需想象一下，如果您将此与 `re` 模块结合起来，您将获得哪些可能性：您可以下载网页，提取信息，并创建您发现内容的自动报告。

您可以几乎像打开本地文件一样打开远程文件；区别在于您只能使用只读模式，并且您使用 `urlopen` 从 `urllib.request` 模块而不是 `open`（或 `file`）。

```
>>> import urllib3
>>> http = urllib3.PoolManager()
>>> response = http.request('GET', 'https://www.python.org')
>>> print(response.data)
```

如果您在线，则变量 `response` 现在应包含一个 HTTP 数据包。使用 `urllib3` 发出的请求返回的 HTTP 数据包是 `HTTPResponse` 类的对象。您可以通过此对象访问响应体、标题和其他有用的信息。例如，在 `response.data` 中，您可以获取 Python 网页的 HTML 代码（[`http://www.python.org`](http://www.python.org)）。

假设您想提取您刚刚打开的 Python 页面上的“Docs”链接的（相对）URL。对于这种类型的 HTML 页面工作，没有比 BeautifulSoup 更好的工具了。Listing 14-3 提供了如何做到这一点的示例。

```
import urllib3
from bs4 import BeautifulSoup
http = urllib3.PoolManager()
response = http.request('GET', 'https://www.python.org')
if response.status == 200:
soup = BeautifulSoup(response.data, 'html.parser')
about_link = soup.find('a', string='Docs')
if about_link:
print(f"'Docs' link: {about_link.get('href')}")
else:
print("'Docs' link not found.")
else:
print(f" Error in request: {response.status}")
Listing 14-3
在 HTML 页面上进行链接搜索
```

通过运行 Listing 14-3 中的代码，您将在输出中获得所需的链接。

```
链接 'Docs' : https://docs.python.org
```

通常，加载文本文件（TXT、CSV 等）的内容非常有用。例如，GitHub 托管了许多文本文件，例如源代码、readme 文件、配置文件等等。

让我们打开 GitHub 项目 `mechanismcomplex/d3.examples`。在这个项目中，有许多文件可供选择。让我们以一个小的文件为例，例如 `Readme.txt`。

转到链接 ([`https://github.com/meccanismocomplesso/d3.examples/blob/master/Readme.txt`](https://github.com/meccanismocomplesso/d3.examples/blob/master/Readme.txt)) 以加载页面，如图 14-2 所示。右键单击“Raw”按钮以获取上下文菜单，然后单击“复制链接地址”。使用您获得的任何链接。（它可能不同于示例中给出的链接。）

![](img/118156_4_En_14_Fig2_HTML.png)

在 d3 dot examples 公共存储库中的代码存储库中包含一个 Readme dot text 文件，其中包含内容。Ciao 感叹号。这是第一个 readme 文件。在代码屏幕右上角突出显示了“Raw”按钮。

图 14-2

GitHub 上共享的源文件

```
>>> response = http.request('GET', \
'https://github.com/meccanismocomplesso/d3.examples/raw/master/Readme.txt')
>>> print(response.data.decode())
Ciao!
This is the first readme file
```

如您所见，您已检索到文件的内容。`decode` 函数使我们能够正确地读取它。



### 其他模块

如前所述，除了本章明确讨论的模块之外，Python 库和其他地方还有大量的网络相关模块。表 14-1 列出了 Python 标准库中的一些模块。

表 14-1

标准库中的部分网络相关模块

| 模块 | 描述 |
| --- | --- |
| `asynchat` | `asyncore` 的附加功能 |
| `asyncore` | 异步套接字处理器 |
| `cgi` | 基本的 CGI 支持 |
| `Cookie` | Cookie 对象操作，主要用于服务器 |
| `http.cookiejar` | 客户端 Cookie 支持 |
| `email` | 支持电子邮件消息（包括 MIME） |
| `ftplib` | FTP 客户端模块 |
| `gopherlib` | Gopher 客户端模块 |
| `http.client` | HTTP 客户端模块 |
| `imaplib` | IMAP4 客户端模块 |
| `mailbox` | 读取几种邮箱格式 |
| `mailcap` | 通过 mailcap 文件访问 MIME 配置 |
| `mhlib` | 访问 MH 邮箱 |
| `nntplib` | NNTP 客户端模块 |
| `poplib` | POP 客户端模块 |
| `robotparser` | 解析 Web 服务器 robot 文件的支持 |
| `xmlrpc.server` | 简单的 XML-RPC 服务器 |
| `smtpd` | SMTP 服务器模块 |
| `smtplib` | SMTP 客户端模块 |
| `telnetlib` | Telnet 客户端模块 |
| `xmlrpc.client` | XML-RPC 客户端支持 |

## socketserver 和 http.server

自从 Python 2 中的 `SocketServer` 模块以来，已经发生了许多变化。在 Python 3 中，该模块发生了巨大变化，并已拆分为两个新的模块：

*   `socketserver`

*   `http.server`

`socketserver` 模块提供了实现基于套接字的服务器的类。以下是一些主要类和概念：

*   `socketserver.TCPServer` 和 `socketserver.UDPServer`：这些类提供了创建 TCP 和 UDP 服务器的基类。您可以通过子类化它们来定制服务器行为。

*   `socketserver.BaseRequestHandler`：这是处理客户端请求的基类。您可以通过子类化它来定义服务器接收到请求时的自定义行为。

*   `socketserver.ThreadingMixIn` 和 `socketserver.ForkingMixIn`：这些是混入类，您可以使用它们来通过线程或进程启用请求的并发处理。

`http.server` 模块提供了实现 HTTP 服务器的框架。它是 Python 2 中的 `SimpleHTTPServer` 模块的更新和改进版本。以下是一些主要类和概念：

*   `http.server.HTTPServer`：该类表示 HTTP 服务器并处理传入的请求。

*   `http.server.BaseHTTPRequestHandler`：该基类提供了处理各种类型 HTTP 请求的方法，例如 GET 和 POST。您可以通过子类化它来定制服务器行为。

*   `http.server.SimpleHTTPRequestHandler`：这是 `BaseHTTPRequestHandler` 的子类，它处理 GET 和 HEAD 请求，为共享静态文件提供基本 HTTP 服务器功能。

*   `http.server.CGIHTTPRequestHandler`：这是 `BaseHTTPRequestHandler` 的子类，它添加了对运行 CGI 脚本的支持。此模块允许您执行服务器目录中存在的 CGI 脚本。

```
from http.server import HTTPServer, SimpleHTTPRequestHandler
if __name__ == "__main__":
server_address = ('localhost', 8000)
with HTTPServer(server_address, SimpleHTTPRequestHandler) as server:
print(f"Server listening on {server_address}")
server.serve_forever()
```

```
import socketserver
class MyTCPHandler(socketserver.BaseRequestHandler):
def handle(self):
data = self.request.recv(1024)
self.request.sendall(data)
if __name__ == "__main__":
server_address = ('localhost', 12345)
with socketserver.TCPServer(server_address, MyTCPHandler) as server:
print(f"Server listening on {server_address}")
server.serve_forever()
```

列表 14-4 和列表 14-5 分别是使用 `socketserver` 和 `http.server` 模块实现的两个最小服务器版本。从代码中可以看出，使用 `socketserver` 时使用 `Handler` 类，而使用 `http.server` 时则不需要。

## 多重连接

到目前为止讨论的服务器解决方案都是 **同步的**：一次只能有一个客户端连接并处理其请求。如果某个请求需要一些时间，例如，例如一个完整的聊天会话，那么同时处理多个连接就很重要。

您可以通过三种主要方式处理多个连接：进程创建、线程和异步 I/O。进程创建和线程可以通过使用 `socketserver` 服务器中的混入类非常简单地处理。然而，`http.server` 模块并不自动处理 HTTP 请求的并发，这意味着它一次只能处理一个请求。在服务器必须处理许多并发请求的环境中，例如，在高流量生产环境中，这可能不是最佳选择。

为了处理并发，您可以将 `http.server` 模块与 `socketserver` 模块结合使用，具体来说，使用 `socketserver.ThreadingMixIn` 或 `socketserver.ForkingMixIn` 来启用跨线程或进程的请求并发处理。这些混入类是 `socketserver` 模块的一部分，可以与 `http.server` 结合使用以获得并发 HTTP 服务器（请参阅列表 14-6 和 14-7）。即使您想自己实现它们，这些方法也非常容易使用。然而，它们也有一些缺点。进程创建会占用资源，并且如果您有很多客户端，可能不会很好地扩展（尽管，对于合理数量的客户端，在现代 UNIX 或 Linux 系统上，进程创建相当高效，如果您有一个多 CPU 系统，则可能更加高效）。线程可能导致同步问题。我不会在这里详细讨论这些问题（也不会深入讨论多线程），但我会向您展示如何在以下部分中使用这些技术。

进程创建？线程？这一切都是什么意思？

以防您不知道进程创建或线程，这里有一些澄清。*进程创建* 是 UNIX 的术语。当您对进程（正在运行的程序）进行进程创建时，您基本上是复制它，两个结果进程从当前执行点开始运行，每个进程都有自己的内存副本（变量等）。一个进程（原始进程）将是 *父进程*，而另一个（副本）将是 *子进程*。如果您是科幻迷，您可能会想到平行宇宙；进程创建操作在时间线上创建了一个分支，您最终会得到两个宇宙（两个进程）独立存在。幸运的是，进程能够确定它们是原始的还是子进程（通过查看进程创建函数的返回值），因此它们可以采取不同的行动。（如果它们不能，这又有什么意义呢？两个进程都会做相同的工作，您只会使计算机过载。）

在进程创建服务器中，为每个客户端连接都会创建一个子进程。父进程继续监听新的连接，而子进程处理客户端。当客户端满意时，子进程简单地退出。因为创建的进程并行运行，所以客户端不需要互相等待。



因为分叉可能会消耗较多资源（每个分叉进程都需要自己的内存），所以存在一个替代方案：线程。*线程*是轻量级进程，或者说是子进程，它们都存在于同一个（真实）进程内，共享相同的内存。这种减少资源消耗的做法虽然有其缺点。由于线程共享内存，你必须确保它们不会相互干扰变量，或者同时尝试修改相同的东西，造成混乱。这些问题属于“同步”范畴。在现代操作系统（除了不支持分叉的微软 Windows）中，分叉实际上相当快，现代硬件可以更好地处理资源消耗。如果你不想麻烦同步问题，那么分叉可能是一个好的替代方案。

然而，最好的办法可能是完全避免这种并行性。在本章中，你将找到其他基于 select 函数的解决方案。避免线程和分叉的另一种方法是切换到无栈 Python([`http://stackless.com`](http://stackless.com))，这是一种专为能够快速且无痛苦地在不同上下文之间切换而设计的 Python 版本。它支持一种类似于线程的并行形式，称为*微线程*，其可扩展性比真实线程要好得多。例如，Stackless Python 微线程已被用于 EVE Online([`http://www.eve-online.com`](http://www.eve-online.com))来服务数千名用户。

异步 I/O 在低级别实现上要困难一些。基本机制是`select`模块的`select`函数（在“使用 select 和 poll 进行异步 I/O”部分中描述），处理起来相当困难。幸运的是，存在一些在更高级别上与异步 I/O 一起工作的框架，它们提供了一个简单、抽象的接口，用于非常强大且可扩展的机制。这种类型的基本框架包含在标准库中，由`asyncore`和`asynchat`模块组成。Twisted（本章稍后讨论）是一个非常强大的异步网络编程框架。

### 使用 socketserver 框架增强 HTTP 服务器

使用`socketserver`框架从 HTTP 服务器创建分叉或线程服务器非常简单，几乎不需要任何解释。列表 14-6 和 14-7 展示了如何将列表 14-3 中的服务器分别转换为分叉和线程服务器。请注意，在 Windows 上分叉不起作用，所以你必须使用`TreadingMixIn`。

```
from http.server import HTTPServer, SimpleHTTPRequestHandler
from socketserver import ForkingMixIn
class ForkingHTTPServer(ForkingMixIn, HTTPServer):
pass
if __name__ == "__main__":
server_address = ('localhost', 8000)
with ForkingHTTPServer(server_address, SimpleHTTPRequestHandler) as server:
print(f" Server listening on {server_address}")
server.serve_forever()
Listing 14-7
一个线程服务器
```

```
from http.server import HTTPServer, SimpleHTTPRequestHandler
from socketserver import ThreadingMixIn
class ThreadedHTTPServer(ThreadingMixIn, HTTPServer):
pass
if __name__ == "__main__":
server_address = ('localhost', 8000)
with ThreadedHTTPServer(server_address, SimpleHTTPRequestHandler) as server:
print(f" Server listening on {server_address}")
server.serve_forever()
Listing 14-6
一个分叉服务器
```

### 使用 asyncio 进行异步 I/O

在 Python 2 中，通常使用`select`和`poll`模块来处理多个 I/O 任务的异步操作。然而，需要注意的是，这两个模块在处理大量文件描述符时可能会变得效率低下。在这种情况下，最好考虑更高级的解决方案，如 Python 3 中的`asyncio`，它提供了一个更现代和灵活的异步编程模型。`asyncio`模块是 Python 标准库的组成部分，并得到社区的积极支持。较旧的`select`和`poll`模块可能不会得到相同级别的维护和支持。

`asyncio`模块提供了比`select`和`poll`更高层次的抽象，使得编写异步代码更加容易，并提高了可读性。有几个原因选择`asyncio`：

*   代码通常更易于阅读和理解（协程、`async`/`await`和`asyncio`实用函数使得处理异步性更加容易）。

*   代码结构更清晰，接口更友好（`asyncio`为开发异步应用程序提供了一个更完整的框架）。

*   `asyncio`设计用于处理数千个并发连接而不会出现问题，这得益于其基于事件循环的实现。

*   它提供了一系列额外的功能（高级协议、传输、异步读取器和写入器、协程和可等待对象）。

*   它与其他异步库（如`aiohttp`、`aioredis`）很好地集成。

让我们使用`asyncio`开发一个异步监听服务器，就像列表 14-8 中的那样。复制代码并将其保存为`asyncio_server.py`。对于一组并发连接到服务器的客户端的模拟，请参考列表 14-9。复制此代码并将其保存为`asyncio_clients.py`。

在列表 14-8 中，使用`asyncio.start_server`创建了一个监听本地主机（127.0.0.1）和端口 12345 的服务器。对于每个传入的连接，都会调用`handle_client`函数。在列表 14-9 中，你可以看到将创建三个不同的客户端，并将相互竞争以连接到服务器。这三个客户端中的每一个都通过`messages`列表中的不同消息进行标识。每个客户端都使用`asyncio.open_connection`连接到服务器。然后，它向服务器发送一条消息并接收一个响应。服务器和客户端都使用`asyncio.run`来执行它们的主要功能。

请注意，`asyncio.run`仅从 Python 3.7 开始可用。如果你使用的是较旧版本，则可以使用`asyncio.get_event_loop().run_until_complete(main())`代替。

```
import asyncio
async def simulate_client(message):
reader, writer = await asyncio.open_connection('localhost', 12345)
print(f"Sending {message!r}")
writer.write(message.encode())
data = await reader.read(100)
print(f"Received: {data.decode()!r}")
print("Closing the connection")
writer.close()
async def main():
messages = ["Hello, Asyncio Server!", "How are you?", "Goodbye!"]
await asyncio.gather(*[simulate_client(message) for message in messages])
if __name__ == "__main__":
asyncio.run(main())
Listing 14-9
多个异步客户端（asyncio_clients.py）
```



```
import asyncio
async def handle_client(reader, writer):
data = await reader.read(100)
message = data.decode()
addr = writer.get_extra_info('peername')
print(f"Received {message} from {addr}")
print("Sending a confirmation message to the client...")
writer.write(data)
await writer.drain()
print("Connection with client closed.")
writer.close()
async def main():
server = await asyncio.start_server(
handle_client, 'localhost', 12345)
addr = server.sockets[0].getsockname()
print(f"Server listening on {addr}")
async with server:
await server.serve_forever()
if __name__ == "__main__":
asyncio.run(main())
Listing 14-8
一个异步服务器（asyncio_server.py）
```

要运行此代码，您需要在两个终端中打开，一个用于服务器，另一个用于客户端。首先在第一个终端中启动 asyncio 服务器：

```
$ python asyncio_server.py
Server listening on ('127.0.0.1', 12345)
```

您将获得对应于 localhost 的 IP 地址和监听端口。然后，在第二个终端中运行三个竞争的客户端。

```
$ python asyncio_clients.py
Sending 'Hello, Asyncio Server!'
Sending 'Goodbye!'
Sending 'How are you?'
Received: 'Hello, Asyncio Server!'
Closing the connection
Received: 'Goodbye!'
Closing the connection
Received: 'How are you?'
Closing the connection
```

所有三个竞争消息的发送顺序以及随后由服务器处理和重新发送的顺序将在每次执行中有所不同。从输出（参见图 14-3）中我们可以看到，在这种情况下，第三条消息是在第二条消息之前发送给服务器的，因此先被处理。您的结果可能会有所不同。

![](img/118156_4_En_14_Fig3_HTML.png)

两个命令提示符描述了一个 asynctio 服务器接收消息、发送确认和关闭连接。一个 asynctio 客户端发送消息、接收确认和相应地关闭连接。

图 14-3

两个不同终端上的 Asynctio 服务器和客户端

## Twisted

Twisted，来自 Twisted Matrix 实验室（[`http://twistedmatrix.com`](http://twistedmatrix.com)），是一个用于 Python 的 *事件驱动* 网络框架，最初是为网络游戏开发的，但现在被各种网络软件所使用。在 Twisted 中，您实现事件处理器，就像在 GUI 工具包中做的那样（参见第 12 章）。实际上，Twisted 与几个常见的 GUI 工具包（Tk、GTK、Qt 和 wxWidgets）配合得相当好。在本节中，我将介绍一些基本概念，并展示如何使用 Twisted 进行一些相对简单的网络编程。一旦您掌握了基本概念，您就可以查看 Twisted 文档（可在 Twisted 网站上找到，附带大量其他信息）来进行更严肃的网络编程。Twisted 是一个非常丰富的框架，支持许多其他功能，包括 Web 服务器和客户端、SSH2、SMTP、POP3、IMAP4、AIM、ICQ、IRC、MSN、Jabber、NNTP、DNS 等！

注意

在撰写本文时，Twisted 的全部功能仅适用于 Python 2，尽管框架的越来越多的部分正在被移植到 Python 3。本节剩余部分的代码示例使用 Python 2.7。

### 下载和安装 Twisted

安装 Twisted 非常简单。

```
$ pip install twisted
```

然后您就可以开始了。

### 编写 Twisted 服务器

本章前面编写的简单套接字服务器非常明确。其中一些具有显式的事件循环，用于查找新连接和新数据。基于 `SocketServer` 的服务器有一个隐式循环，其中服务器查找连接并为每个连接创建一个处理器，但处理器仍然必须显式地尝试读取数据。Twisted 使用更基于事件的方法。要编写一个基本服务器，您实现处理新客户端连接、新数据到达和客户端断开连接（以及许多其他事件）的情况的事件处理器。专用类可以从基本事件构建更精细的事件，例如包装“数据到达”事件，收集数据直到找到换行符，然后调度“一行数据到达”事件。

注意

在本节中我没有处理但 Twisted 有点典型的是 *deferred* 和延迟执行的概念。有关更多信息，请参阅 Twisted 文档（例如，请参阅 Twisted 文档的 HOWTO 页面上的名为“Deferreds are beautiful”的教程）。

您的事件处理器定义在协议中。您还需要一个工厂，当新连接到达时可以构建这样的协议对象。如果您只想创建自定义协议类的实例，可以使用 Twisted 中的 `Factory` 类，该类位于 `twisted.internet.protocol` 模块中。当您编写协议时，使用与您的超类相同的模块中的 `Protocol`。当您获得连接时，事件处理器 `connectionMade` 被调用。当您失去连接时，`connectionLost` 被调用。通过处理程序 `dataReceived` 从客户端接收数据。当然，您不能使用事件处理策略向客户端发送数据——为此您使用对象 `self.transport`，它有一个 `write` 方法。它还有一个 `client` 属性，其中包含客户端地址（主机名和端口）。

在列表 14-10 中，您将找到通用 twisted 服务器的代码。将其复制并保存为 `twisted_server.py`。列表 14-11 中有生成三个 twisted 客户端的代码，这些客户端将竞争与服务器通信。也将此代码复制并保存为 `twisted_clients.py`。

```
from twisted.internet import reactor, protocol
class TwistedServer(protocol.Protocol):
def connectionMade(self):
print("Connection established with the client.")
def dataReceived(self, data):
print(f"Received: {data.decode()}")
self.transport.write(data)
def connectionLost(self, reason):
print("Connection lost with the client.")
class TwistedServerFactory(protocol.Factory):
def buildProtocol(self, addr):
return TwistedServer()
if __name__ == "__main__":
reactor.listenTCP(12345, TwistedServerFactory(), interface="127.0.0.1")
reactor.run()
Listing 14-10
使用 Twisted 的简单服务器
```

Twisted 提供了广泛的功能，列表 14-8 中的服务器代码仅使用了其中的一些关键概念。函数 `reactor.listenTCP` 用于初始化一个监听特定端口（我们以 12345 为例）的 IP 地址 127.0.0.1（localhost）的 TCP 服务器。`TwistedServerFactory()` 是一个对象，每次接受新连接时都会创建 TwistedServer 类的新实例。

`TwistedServer` 类从 `protocol.Protocol` 继承。协议定义了连接一端的基本行为。`TwistedServerFactory` 类从 `protocol.Factory` 继承，并负责创建新的协议实例，即新的连接。我们使用 `self.transport.write` 向连接的客户端发送数据，并使用 `self.transport.loseConnection` 关闭连接。



The call to `reactor.run` starts Twisted’s event loop. The program will continue to loop and process events until `reactor.stop` is called. Twisted’s architecture is based on the concept of a “reactor pattern,” where an object called `reactor` handles all asynchronous events. Twisted takes care of many complexities related to event handling and concurrency, allowing you to focus on application logic.

```
from twisted.internet import reactor, protocol, defer
class TwistedClient(protocol.Protocol):
def __init__(self, message, deferred):
self.message = message
self.deferred = deferred
def connectionMade(self):
print("Connection established with the server.")
print(f"Sending: {self.message}")
self.transport.write(self.message.encode())
def dataReceived(self, data):
print(f"Received: {data.decode()}")
self.transport.loseConnection()
def connectionLost(self, reason):
print("Connection lost with the server.")
self.deferred.callback(None)
class TwistedClientFactory(protocol.ClientFactory):
def __init__(self, message, deferred):
self.message = message
self.deferred = deferred
def buildProtocol(self, addr):
return TwistedClient(self.message, self.deferred)
def clientConnectionFailed(self, connector, reason):
print(f"Connection failed: {reason.getErrorMessage()}")
self.deferred.errback(reason)
def clientConnectionLost(self, connector, reason):
print(f"Connection lost: {reason.getErrorMessage()}")
def simulate_concurrent_clients(messages):
deferreds = []
for message in messages:
d = defer.Deferred()
client = protocol.ClientCreator(reactor, TwistedClient)
connector = reactor.connectTCP("127.0.0.1", 12345, TwistedClientFactory(message, d))
deferreds.append(d)
return defer.DeferredList(deferreds)
if __name__ == "__main__":
