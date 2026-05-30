# 5. 连接池与故障转移

在前两章中，你从查询的角度了解了 MySQL Connector/Python 的工作原理。现在是时候稍微改变一下话题，来看看一些更高级的连接特性：连接池和故障转移。

### 提示

本章包含几个示例程序。所有在清单中出现的示例程序均可下载。有关使用示例程序的更多信息，请参阅第 1 章中关于示例程序的讨论。

## 连接池 – 背景

连接池使得应用程序能够拥有多个可供查询使用的连接。这在多线程应用中非常有用，因为查询最终会并行执行。通过使用连接池，可以控制并发连接的数量，并且由于无需为每个任务创建新连接，从而减少了开销。

虽然在 MySQL 中创建连接相对较快，特别是对于执行大量快速查询且与 MySQL 网络稳定的应用程序而言，使用持久连接可以节省足够的时间，使得实现连接池是值得的。另一方面，如果你正在为物联网（IoT）编写一个网络连接不稳定的程序，并且该程序每分钟只执行少量查询，那么最好每次都创建一个新连接。

连接池使用两个类。这两个类是：

*   `pooling.MySQLConnectionPool`

*   `pooling.PooledMySQLConnection`

本节将介绍这两个类及其方法和属性。下一节将讨论连接池更实用的方面。

### 注意

无法将 C 扩展与连接池一起使用。当使用连接池设置和 `use_pure` 的组合调用 `mysql.connector.connect()` 函数时，`use_pure` 选项将被忽略。

### `pooling.MySQLConnectionPool` 类

`pooling.MySQLConnectionPool` 类是定义连接池的主类。当应用程序需要执行查询时，通过这个类来添加、配置和获取连接。

除了构造函数之外，`pooling.MySQLConnectionPool` 类还使用了三个方法和一个属性。它们总结在表 5-1 中。

**表 5-1** `pooling.MySQLConnectionPool` 类总结

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| `MySQLConnectionPool` | 构造函数 | 用于创建连接池的构造函数。 |
| `add_connection()` | 方法 | 向连接池添加或返回一个连接（即，将池中的连接数增加一个）。 |
| `get_connection()` | 方法 | 从连接池中获取一个连接。 |
| `set_config()` | 方法 | 配置连接池中的连接。 |
| `pool_name` | 属性 | 连接池的名称。可以在实例化连接池时设置。 |

首先通过调用构造函数来创建连接池。这可以直接发生，也可以通过 `mysql.connector.connect()` 函数间接发生。当应用程序需要一个连接时，可以通过调用 `get_connection()` 方法来获取一个连接。

### 警告

`add_connection()` 方法在内部用于将连接返回到连接池。它也可以从外部调用，并传入一个 `MySQLConnection` 类的连接。（不支持使用 C 扩展的连接。）但是，向连接池添加新连接实际上并不会增加连接池的大小。因此，结果是所有连接都无法再返回到连接池，并且会返回一个 `PoolError` 异常，错误信息为“添加连接失败；队列已满”。

如有必要，可以使用 `set_config()` 方法重新配置配置。与独立连接（例如前几章中使用的连接）不同，无法直接更改连接的配置。如果可以，则无法保证连接池中所有连接的配置相同。由于应用程序不知道返回的是哪个连接，如果连接之间的配置不同，那将非常糟糕。如果你需要具有不同配置的连接，请为每种配置创建一个连接池。

### 提示

可以拥有多个连接池。例如，这可以用于提供不同的连接配置。一个用例是用于读写分离，因此写入操作发送到复制主库（源），读取操作发送到复制从库（副本）。

没有官方方法来断开连接池中的连接。构造函数和方法将在本节后面的示例中使用时进行更详细的讨论。但是，首先让我们看看使用连接池的另一半：连接。

### `pooling.PooledMySQLConnection` 类

从连接池中获取的连接是 `pooling.PooledMySQLConnection` 类的实例，而不是 `MySQLConnection` 或 `CMySQLConnection` 类的实例。在大多数方面，池化连接的行为与独立连接相同，但存在一些差异。

两个最重要的区别是 `close()` 和 `config()` 方法已被更改。`close()` 方法实际上并不会关闭池化连接，而是将其返回到连接池。由于池中的所有连接必须具有相同的配置，因此 `config()` 方法将返回一个 `PoolError` 异常。

除了 `close()` 和 `config()` 方法的行为更改之外，还有 `pool_name` 属性。这与 `pooling.MySQLConnectionPool` 类的属性相同，可用于确认连接来自哪个池。当连接被传递给另一个函数或方法时，这很有用。

### 配置选项

连接池的配置由三个选项控制，这些选项都以 `pool_` 为前缀。这些选项允许你设置名称和大小，并控制连接返回到池时是否重置。这些选项总结在表 5-2 中。创建连接池后，无法更改任何设置。

**表 5-2** 配置连接池的选项

| 名称 | 默认值 | 描述 |
| --- | --- | --- |
| `pool_name` | 自动生成 | 连接池的名称。默认情况下，名称是通过连接 `host`、`port`、`user` 和 `database` 连接选项的值生成的。名称最多可以有 `pooling.CNX_POOL_MAXNAMESIZE`（默认为 64）个字符长，并且允许使用字母数字字符以及以下字符：., _, :, -, *, $, 和 #。 |
| `pool_reset_session` | `True` | 当为 `True` 时，连接返回到池时会重置会话变量。 |
| `pool_size` | `5` | 连接池中要保留的连接数。该值必须至少为 1，最多为 `pooling.CNX_POOL_MAXSIZE`（默认为 32）。 |

所有连接池都有一个名称。如果在创建池时没有显式设置名称，则会通过连接 `host`、`port`、`user` 和 `database` 连接选项的值自动生成一个名称。如果关键字参数中未设置这些选项中的任何一个，则会引发 `PoolError` 异常。通过选项文件设置的选项在生成名称时不予考虑。

### 提示

建议显式配置连接池名称。这可以确保对配置的更改不会更改连接池名称。如果你有多个连接池，请为它们指定唯一的名称以避免混淆。请记住，即使当前代码中没有使用连接池名称，以后也可能需要它。

`pool_reset_session` 选项控制连接返回到池时是否重置会话变量。重置意味着取消设置所有用户变量（例如 `@my_user_variable`）并确保所有会话变量（例如 `@@session.sort_buffer_size`）与全局默认值具有相同的值。在 MySQL Server 5.6 及更早版本中，重置连接有两个限制：

*   重置是通过重新连接完成的。

*   不支持压缩（`compress` 选项）。

在大多数情况下，建议重置连接，因为它可以确保从池中获取连接时，连接的状态始终相同。

### 提示

除非有明确要求保持连接状态，否则始终使用 `pool_reset_session = True`（默认值），以确保从连接池获取连接时其状态是已知的。

连接池中的连接数量通过 `pool_size` 选项指定。默认情况下，连接池会创建五个连接，但最多可以拥有 `pooling.CNX_POOL_MAXSIZE` 个连接。`pooling.CNX_POOL_MAXSIZE` 属性的默认值为 32。

除了三个连接池选项外，连接所需的其他连接选项必须与独立连接相同的方式进行指定。对于现有池中的连接，也可以通过 `set_config()` 方法设置非池相关的选项，其工作方式与独立连接的 `config()` 方法相同。下一节将包含使用 `set_config()` 方法的示例。

现在我们已经讨论了两种连接池类及其配置的基础知识，接下来让我们了解如何使用它们。

## 使用连接池

终于到了更实际的阶段，开始使用连接池。本节将首先展示如何创建连接池，然后展示获取和归还连接的示例。本节的第二部分将讨论使用连接池时的查询执行和连接重新配置。

### 创建连接池

使用连接池时，第一步是创建池。如前所述，有两种不同的创建方式：隐式创建或显式创建。

要隐式创建连接池，请使用 `mysql.connector.connect()` 函数，就像创建独立连接一样。只要至少存在一个连接池选项，并且不存在同名池，就会创建一个池，并返回一个 `pooling.PooledMySQLConnection` 类的连接。如果存在同名的池，则返回该池中的一个连接。示例如下：

```
import mysql.connector
db = mysql.connector.connect(
option_files="my.ini",
pool_name="test_connect",
)
print("Pool name: {0}".format(db.pool_name))
```

间接方法的优点是与创建独立连接更相似。缺点是与使用 `pooling.MySQLConnectionPool` 类相比，对池的控制较少。

另一种方法是显式创建连接池，即实例化 `pooling.MySQLConnectionPool` 类，例如：

```
from mysql.connector import pooling
pool = pooling.MySQLConnectionPool(
option_files="my.ini",
pool_name="test_constructor",
)
print("Pool name: {0}".format(pool.pool_name))
```

以这种方式创建池的优点是可以重新配置连接。

直接调用 `pooling.MySQLConnectionPool` 构造函数时，所有连接池选项都是可选的。如果使用 `mysql.connector.connect()` 函数创建池，则必须至少指定一个选项。

创建连接池后，可以从池中检索连接并将其归还给池。让我们看看如何操作。

### 使用连接池中的连接

显然，连接池的主要目的是提供可供使用的连接。因此，让我们更深入地了解如何检索和归还连接，以及如何使用它们。

获取连接的方式取决于池的创建方式。对于使用 `mysql.connector.connect()` 函数创建的池，再次使用相同的池名称调用 `mysql.connector.connect()` 函数即可检索连接。另一方面，对于通过调用 `pooling.MySQLConnectionPool` 构造函数显式创建的池，则使用 `get_connection()` 方法获取连接。

### 注意

不要尝试混合使用这两种获取连接的方式。如果使用与构造函数创建的池相同的池名称调用 `mysql.connector.connect()` 函数，则会创建第二个池。

#### 使用 `mysql.connector.connect()` 函数

当使用 `mysql.connector.connect()` 函数创建池时，第一个连接会立即返回，后续连接则通过再次调用该函数并传入相同的池名称来获取。传递给 `mysql.connector.connect()` 的除 `pool_name` 选项之外的任何选项都将被忽略。

图 5-1 展示了使用包含两个连接的连接池（通过 `mysql.connector.connect()` 函数创建）时的一般工作流程。

![../images/463459_1_En_5_Chapter/463459_1_En_5_Fig1_HTML.jpg](img/463459_1_En_5_Fig1_HTML.jpg)

图 5-1

使用 `mysql.connector.connect()` 函数时的工作流程

图中间是应用程序中执行的命令。开始时创建了一个包含两个连接的连接池。连接可以处于池中等待应用程序获取（左侧的连接），也可以在应用程序中使用（右侧的连接）。

可以看到，创建池和从池中获取第一个连接的步骤合并为一次对 `mysql.connector.connect()` 函数的调用。后续连接可以通过相同方式获取。一旦应用程序使用完连接，通过关闭它将其归还给池。如果需要，可以通过再次从池中获取连接来重用该连接（图中未显示）。

清单 5-1 展示了使用 `mysql.connector.connect()` 函数管理连接池的示例。

```
import mysql.connector
from mysql.connector.errors import PoolError
print(__file__ + " - connect():")
print("")
# 创建池并返回第一个连接
db1 = mysql.connector.connect(
option_files="my.ini",
pool_size=2,
pool_name="test",
)
# 获取同一池中的第二个连接
db2 = mysql.connector.connect(
pool_name="test")
# 尝试获取第三个连接
try:
db3 = mysql.connector.connect(
pool_name="test")
except PoolError as err:
print("无法获取连接：\n{0}\n"
.format(err))
# 保存 db1 的连接 ID 并将其归还给池，
# 然后再次尝试获取 db3。
db1_connection_id = db1.connection_id
db1.close()
db3 = mysql.connector.connect(
pool_name="test")
print("连接 ID：\n")
print("db1   db2   db3")
print("-"*15)
print("{0:3d}   {1:3d}   {2:3d}".format(
db1_connection_id,
db2.connection_id,
db3.connection_id
)
)
db2.close()
db3.close()
```

清单 5-1

使用 `mysql.connector.connect()` 管理连接池

最初，获取连接的方式与独立连接相同。唯一的区别是通过设置至少一个连接池选项来启用连接池；在此示例中，同时设置了 `pool_size` 和 `pool_name` 选项。该连接是 `pooling.PooledMySQLConnection` 类的一个实例。

`db2` 连接以类似方式获取。这里只设置了 `pool_name` 选项，这是唯一必需的选项。不过，如果保留原始选项能使代码更易编写，也是可以的；从池中获取额外连接时，任何多余的选项（只要有效）都会被忽略。

当尝试获取第三个连接时，会引发 `PoolError` 异常。该异常已在示例顶部从 `mysql.connector.errors` 导入。发生异常是因为连接池已耗尽。将 `db1` 连接归还给池后，即可获取 `db3`。最后，打印三个连接 ID：

```
listing_5_1.py - connect():
无法获取连接：
获取连接失败；连接池已耗尽
连接 ID：
db1   db2   db3

324   325   324
```

实际 ID 会与示例输出不同，因为它们取决于 MySQL 上次重启后建立的连接数量。关键在于输出结果确认了 `db3` 最终获得了 `db1` 先前使用的连接 ID。

#### 使用 `get_connection()` 方法

直接使用连接池时的代码与使用 `mysql.connector.connect()` 函数略有不同，但功能本质相同。通过 `get_connection()` 方法获取连接。返回的连接是 `pooling.PooledMySQLConnection` 类的实例，这与使用 `mysql.connector.connect()` 函数时一致。图 5-2 展示了包含两个连接的连接池基本工作流程。

![../images/463459_1_En_5_Chapter/463459_1_En_5_Fig2_HTML.jpg](img/463459_1_En_5_Fig2_HTML.jpg)

图 5-2

使用 `pooling.MySQLConnectionPool` 类时的工作流程

包含两个连接的连接池通过 `pooling.MySQLConnectionPool` 构造函数显式创建。初始状态下两个连接都在池中。每当应用程序需要连接时，通过池对象的 `get_connection()` 方法获取。应用程序使用完连接后，通过关闭操作将其归还到池中。与前一示例等效的代码见代码清单 5-2。

# 连接池管理

## 直接使用池对象管理连接池

```python
from mysql.connector import pooling
from mysql.connector import errors
print(__file__ + " - MySQLConnectionPool():")
print("")
pool = pooling.MySQLConnectionPool(
option_files="my.ini",
pool_name="test",
pool_size=2,
)
# 获取第一个连接
db1 = pool.get_connection()
# 获取同一池中的第二个连接
db2 = pool.get_connection()
# 尝试获取第三个连接
try:
db3 = pool.get_connection()
except errors.PoolError as err:
print("无法获取连接：\n{0}\n"
.format(err))
# 保存 db1 的连接 ID 并
# 将其归还到池中，然后尝试
# 再次获取 db3。
db1_connection_id = db1.connection_id
db1.close()
db3 = pool.get_connection()
print("连接 ID：\n")
print("db1   db2   db3")
print("-"*15)
print("{0:3d}   {1:3d}   {2:3d}".format(
db1_connection_id,
db2.connection_id,
db3.connection_id
)
)
db2.close()
db3.close()
```

连接池被显式创建，并通过池对象的`get_connection()`方法获取连接，但除此之外，该示例与使用`mysql.connector.connect()`函数的示例完全相同。当连接池耗尽且尝试获取连接时，会再次抛出`PoolError`异常，并通过连接对象的`close()`方法将连接归还到池中。

输出结果与使用`mysql.connector.connect()`函数创建连接池时的输出类似。同样，实际 ID 会有所不同。示例输出如下：

```
listing_5_2.py - MySQLConnectionPool():
无法获取连接：
获取连接失败；连接池已耗尽
连接 ID：
db1   db2   db3

350   351   350
```

现在你已经了解了如何创建和归还连接，接下来让我们探讨连接最重要的用途：执行查询。

## 执行查询

创建连接池以及获取和归还连接可能很有趣，但如果不用于查询，连接的价值就不大。当连接从池中取出后，它可以像普通连接一样使用，只是`config()`方法不起作用，且`close()`方法会将连接归还到池中而非关闭连接。

为了执行查询，可以使用第 3 章和第 4 章中讨论的所有其他功能（C 扩展除外）。代码清单 5-3 展示了使用游标执行简单`SELECT`查询的示例。

```python
from mysql.connector import pooling
pool = pooling.MySQLConnectionPool(
option_files="my.ini",
pool_name="test",
)
db = pool.get_connection()
cursor = db.cursor(named_tuple=True)
cursor.execute("""
SELECT Name, CountryCode, Population
FROM world.city
WHERE CountryCode = %s""", ("AUS",))
if (cursor.with_rows):
# 打印找到的行
print(
"{0:15s}   {1:7s}   {2:10s}".format(
"城市", "国家", "人口"
)
)
city = cursor.fetchone()
while (city):
print(
"{0:15s}   {1:⁷s}    {2:8d}".format(
city.Name,
city.CountryCode,
city.Population
)
)
city = cursor.fetchone()
cursor.close()
db.close()
```

该程序逻辑清晰。创建连接池后，获取一个连接。查询在游标中使用命名元组执行。处理完查询结果后，关闭游标，并将连接归还到池中。如你所见，除了连接来自连接池之外，该示例与前面章节中的查询相比并无特殊之处。执行程序的输出如下：

```
城市                国家      人口
Sydney              AUS       3276207
Melbourne           AUS       2865329
Brisbane            AUS       1291117
Perth               AUS       1096829
Adelaide            AUS        978100
Canberra            AUS        322723
Gold Coast          AUS        311932
Newcastle           AUS        270324
Central Coast       AUS        227657
Wollongong          AUS        219761
Hobart              AUS        126118
Geelong             AUS        125382
Townsville          AUS        109914
Cairns              AUS         92273
```

关于连接池最后需要考虑的是如何重新配置池中的连接以及这对连接产生的影响。

## 重新配置连接

当您使用如第 3 章和第 4 章中所示的独立连接时，重新配置的概念很简单。重新配置发生在与执行查询相同的执行流程中。然而，对于池化连接来说情况有所不同，因为某些连接会留在池中，而另一些则会在外部执行任务。更改应用程序中其他地方正在使用的连接的配置可能会导致未定义的行为，并可能导致查询突然以另一个用户的身份或在非预期的 MySQL 服务器实例上执行。

MySQL Connector/Python 处理重新配置请求的方式是，对于给定的连接，仅当它位于池内时才会被重新配置。对于在重新配置请求时正在使用的连接，配置的更改将推迟到该连接返回池中之后。

代码清单 5-4 展示了一个在包含两个连接的连接池中重新配置连接的示例。在调用`set_config()`时，其中一个连接（`db1`）位于池外，而另一个连接（`db2`）位于池内。

```python
from mysql.connector import pooling
pool = pooling.MySQLConnectionPool(
option_files="my.ini",
pool_name="test",
pool_size=2,
)
print("{0:18s}: {1:3s}   {2:3s}".format(
"阶段", "db1", "db2"
))
print("-"*29)
fmt = "{0:18s}: {1:3d}   {2:3d}"
db1 = pool.get_connection()
db2 = pool.get_connection()
print(
fmt.format(
"初始状态",
db1.connection_id,
db2.connection_id
)
)
# 在重新配置之前归还其中一个连接
db2.close()
# 重新配置连接
pool.set_config(user="pyuser")
# 再次获取 db2
db2 = pool.get_connection()
print(
fmt.format(
"执行 set_config() 后",
db1.connection_id,
db2.connection_id
)
)
# 将 db1 连接归还到池中
# 并重新获取它。
db1.close()
db1 = pool.get_connection()
print(
fmt.format(
"重新获取后",
db1.connection_id,
db2.connection_id
)
)
db1.close()
db2.close()
```

首先创建一个连接池。然后检索两个连接（耗尽池）并打印连接 ID。在重新配置之前，`db2`连接被归还，而`db1`仍在使用中。重新配置连接后，再次打印连接 ID。在这种情况下，配置实际上没有任何更改，但这并不影响 MySQL Connector/Python 的行为。最后，`db1`连接被归还到池中并再次检索，并最后一次打印连接 ID。输出类似于：

```
阶段             : db1   db2

初始状态         : 369   370
执行 `set_config()` 后: 369   371
重新获取后       : 372   371
```

连接 ID 的变化意味着旧连接已关闭，连接配置已更新，并且连接已重新建立。从输出中可以看出，调用 `set_config()` 并不会改变 `db1` 连接的连接 ID。已经从池中取出的连接，其配置在归还到池中之前不会更新。而位于池中的连接（如 `db2` 所使用的连接）会立即更新。当 `db1` 连接返回池中并再次被取出后，连接 ID 发生了变化，这反映了配置更新时发生的重新连接。

至此，关于连接池的讨论结束。连接还有另一个高级主题：故障转移配置。这将是本章的最后一个主题。

## 连接故障转移

如今许多应用程序需要 7x24 小时可用。然而，仍然需要对数据库后端执行维护，例如为了升级操作系统或 MySQL 服务器。也可能因硬件问题或数据库故障而导致停机。当数据库实例不可用时，应用程序如何保持在线？答案是故障转移到另一个拥有相同数据的 MySQL 服务器实例。

有多种方法可以为应用程序实现高可用性。这是一个庞大且有趣的话题，许多书籍都对此进行了论述。因此，本书无法详细讨论。然而，有一个选项与 MySQL Connector/Python 直接相关：即当主数据库不可用时，连接器自动进行故障转移的可能性。

本节将介绍 MySQL Connector/Python 中内置的故障转移是如何工作的。第一个主题是配置，然后是如何在应用程序代码中使用故障转移，最后将给出一个示例。

### 注意

很容易认为实现故障转移所需的全部工作就是配置它。然而，为了使故障转移正常工作，应用程序在编码时必须考虑到故障转移。更多信息将在“为故障转移编码”部分提供。

### 故障转移配置

配置应用程序以使用 MySQL Connector/Python 中的故障转移功能是使用故障转移最简单的部分。只需考虑一个选项：`failover` 选项。

`failover` 选项接受一个元组（或列表），其中包含创建连接时要考虑的每个 MySQL 服务器实例的字典。这些字典必须包含该实例特有的连接选项。公共连接选项可以正常设置。如果某个选项同时在 `mysql.connector.connect()` 函数的参数列表和 `failover` 字典中指定，则 `failover` 字典中的值优先。

`failover` 选项支持连接选项的一个子集。只允许与指定连接目标、用户和连接池选项直接相关的选项。支持的选项完整列表如下：

*   `user`

*   `password`

*   `host`

*   `port`

*   `unix_socket`

*   `database`

*   `pool_name`

*   `pool_size`

通常，最好使所有 MySQL 服务器实例的选项尽可能相似，因为这可以减少出现难以调试的错误的机会。例如，如果用户名不同，则增加了实例之间权限更改最终不一致的可能性。

使用故障转移创建连接的示例如下：

```python
import mysql.connector
primary_args = {
"host": "192.168.56.10",
}
failover_args = {
"host": "192.168.56.11",
}
db = mysql.connector.connect(
option_files="my.ini",
failover=(
primary_args,
failover_args,
)
)
```

在此示例中，使用标准的 `my.ini` 文件来设置两个实例的公共选项。`failover` 选项中设置的唯一选项是每个实例的 `host`。MySQL Connector/Python 将按照列出的顺序尝试连接到实例，因此列出的第一个实例将是主实例，第二个是故障转移实例。如果需要，可以添加更多实例。

### 注意

MySQL 服务器实例添加到故障转移元组中的顺序很重要。MySQL Connector/Python 将按照列出的顺序，从第一个开始依次尝试连接到这些实例。

仅在请求新连接时才会考虑 `failover` 选项中列出的实例。也就是说，如果首先成功创建了一个连接，但之后才发生故障，MySQL Connector/Python 不会自动重新连接到旧实例或其他任何实例。检测连接失败并建立新连接必须在应用程序中显式编码。同样，应用程序必须处理所有实例都无法连接的情况。

### 为故障转移编写代码

如前所述，处理故障转移的难点在于让应用程序与之协同工作。MySQL Connector/Python 提供了连接到第一个可用实例的框架，但确保利用它来提高可用性则是应用程序的责任。

当连接失败时，MySQL Connector/Python 绝不会自动重新连接。无论连接是否使用了 `failover` 选项，情况都是如此。原因在于，通常直接重新连接并假装什么都没发生是不安全的。例如，当断开连接发生时，应用程序可能正处于事务中间，此时需要回滚到事务的开始位置。

这意味着开发人员在使用连接器时必须检查错误。错误处理通常是第 9 章的主题。关于故障转移，重要的是检查是否真的是连接错误；否则，初始化故障转移就没什么意义。表 5-3 列出了一些在连接建立后可能发生的常见连接错误。

表 5-3

常见的连接相关错误

| 错误号 | 错误号 – 定义符号 | 错误消息 |

| --- | --- | --- |

| (无) | (无) | MySQL 连接不可用 |

| 1053 | `ER_SERVER_SHUTDOWN` | 服务器正在关闭 |

| 2005 | `CR_SERVER_LOST_EXTENDED` | 与 '…' 的 MySQL 服务器连接丢失，系统错误：… |

| 2006 | `CR_SERVER_GONE_ERROR` | MySQL 服务器已离开 |

| 2013 | `CR_SERVER_LOST` | 查询期间与 MySQL 服务器的连接丢失 |

当尝试以非查询方式使用连接时（例如在连接丢失后创建游标），会出现“MySQL 连接不可用”错误。当错误号可用时，可以在异常的 `errno` 属性中找到它。定义符号可在 `mysql.connector.errorcode` 模块中找到，可用于更轻松地查看错误号与哪个错误进行比较。

如果有多个应用程序实例都使用相同的 MySQL 服务器实例并向数据库写入数据，那么确保要么所有应用程序实例都不进行故障转移，要么全部进行故障转移，这一点也很重要。如果某些应用程序实例最终写入一个数据库实例，而其他应用程序实例写入另一个数据库实例，则数据可能会变得不一致。在存在多个应用程序实例的情况下，最好使用诸如 MySQL Router 或 ProxySQL 之类的代理来实现故障转移，这些代理会将连接引导至正确的 MySQL 服务器实例。

### 提示

为避免数据不一致，请确保故障转移 MySQL 实例在准备接受写入之前设置了 `super_read_only` 选项。`super_read_only` 选项在 MySQL Server 5.7 及更高版本中可用。早期版本仅提供较弱的 `read_only` 选项，该选项不会阻止具有 `SUPER` 权限的用户向实例写入数据。

当涉及故障转移时，测试也比平时更重要。确保测试各种故障情况，包括在应用程序执行查询时强制终止 MySQL 服务器以及引入网络故障。此外，添加一些不应导致故障转移的故障，例如锁等待超时。这是验证应用程序能否正确处理故障的唯一方法。

为了结束关于使用故障转移功能的讨论，让我们看一个结合了前面讨论的一些内容的示例。

### 故障转移示例

要全面考虑使用故障转移的应用程序中必须注意的所有事项可能很困难。希望一个示例能有助于使事情更清晰。

要使示例生效，必须有两个 MySQL 服务器实例。在实际应用程序中，数据库实例通常位于不同的主机上，因此即使整个主机宕机，也可以进行故障转移。但是，对于此示例，在同一主机上使用不同的 TCP 端口、数据目录路径（`datadir` 选项）和其他数据库特定文件，以及在 Linux 和 Unix 上使用不同的 Unix 套接字路径（`socket` 选项）来运行两个实例也是可以的。

### 提示

在一台机器上运行多个实例时，根据你的操作系统和 MySQL 的安装方式，有多种选择。有关 Microsoft Windows 和 Unix/Linux 的说明，请参阅 [`https://dev.mysql.com/doc/refman/en/multiple-servers.html`](https://dev.mysql.com/doc/refman/en/multiple-servers.html) 及其中的参考资料。如果你在 Linux 上使用 systemd 管理 MySQL，另请参阅 [`https://dev.mysql.com/doc/refman/en/using-systemd.html`](https://dev.mysql.com/doc/refman/en/using-systemd.html)。

该示例假设两个实例都在本地主机（`127.0.0.1`）上，主实例使用端口 `3306`（与之前所有示例相同），故障转移实例使用端口 `3307`。请参见清单 5-5。

```python
import mysql.connector
from mysql.connector import errorcode
from mysql.connector import errors
def connect():
    """Connect to MySQL Server and return
    the connection object."""
    primary_args = {
        "host": "127.0.0.1",
        "port": 3306,
    }
    failover_args = {
        "host": "127.0.0.1",
        "port": 3307,
    }
    db = mysql.connector.connect(
        option_files="my.ini",
        use_pure=True,
        failover=(
            primary_args,
            failover_args,
        )
    )
    return db
def execute(db, wait_for_failure=False):
    """Execute the query and print
    the result."""
    sql = """
    SELECT @@global.hostname AS Hostname,
    @@global.port AS Port"""
    retry = False
    try:
        cursor = db.cursor(named_tuple=True)
    except errors.OperationalError as err:
        print("Failed to create the cursor."
              + " Error:\n{0}\n".format(err))
        retry = True
    else:
        if (wait_for_failure):
            try:
                input("Shut down primary now to"
                      + " fail when executing query."
                      + "\nHit Enter to continue.")
            except SyntaxError:
                pass
            print("")
        try:
            cursor.execute(sql)
        except errors.InterfaceError as err:
            print("Failed to execute query"
                  + " (InterfaceError)."
                  + " Error:\n{0}\n".format(err))
            retry = (err.errno == errorcode.CR_SERVER_LOST)
        except errors.OperationalError as err:
            print("Failed to execute query"
                  + " (OperationalError)."
                  + " Error:\n{0}\n".format(err))
            retry = (err.errno == errorcode.CR_SERVER_LOST_EXTENDED)
        else:
            print("Result of query:")
            print(cursor.fetchall())
        finally:
            cursor.close()
    return retry
# Execute for the first time This should
# be against the primary instance
db = connect()
retry = True
while retry:
    retry = execute(db)
    if retry:
        # Reconnect
        db = connect()
        print("")
        # Wait for the primary instance to
        # shut down.
        try:
            input("Shut down primary now to fail"
                  + " when creating cursor."
                  + "\nHit Enter to continue.")
        except SyntaxError:
            pass
        print("")
        # Attempt to execute again
        retry = True
        allow_failure = True
        while retry:
            retry = execute(db, allow_failure)
            allow_failure = False
            if retry:
                # Reconnect
                db = connect()
db.close()
```

清单 5-5 使用故障转移功能

连接是在 `connect()` 函数中创建的。将其放入独立函数的主要原因是，当发生故障时，需要显式地重新连接，因此将连接相关代码隔离并使其可重用会很方便。

这也是 `execute()` 函数存在的原因，该函数创建一个游标并执行查询，以获取程序所连接的 MySQL 服务器实例的主机名和端口。执行代码包含 `try` 语句，用于测试操作是否成功，如果不成功，则判断是否应在重新连接（以及可能的故障转移）后重试查询。

该示例假设主实例和故障转移 MySQL 服务器实例在启动时都可用。首次创建连接时，它将连接到主实例，因为它在 `failover` 选项中排在第一位。一旦对主实例的查询完成，执行将暂停，这样，如果在创建下一个游标时发生故障，就可以关闭主实例。

当执行继续（按下 *Enter* 后）时，将再次尝试查询。如果主实例已关闭，创建游标将失败，并打印错误信息。否则，将创建一个新的暂停，因为在第二轮中首次调用 `execute()` 函数时，`wait_for_failover` 被设置为 `True`。如果此时主实例关闭，则在尝试执行实际查询时会发生错误。在这种情况下，会将错误号与预期值进行比较，以确保确实是连接问题导致了故障。

当检测到连接故障时，代码将尝试重新连接。这次 `mysql.connector.connect()` 将故障转移到故障转移实例。然后就可以执行查询了。

当创建游标时发生故障，输出如下：

```
Result of query:
[Row(Hostname='MY-COMPUTER', Port=3306)]
Shut down primary now to fail when creating cursor.
Hit Enter to continue.
Failed to create the cursor. Error:
MySQL Connection not available.
Result of query:
[Row(Hostname='MY-COMPUTER', Port=3307)]
```

收到的错误是一个没有错误号的 `OperationalError` 异常。请注意连接故障后端口号如何变化，这表明程序现在已连接到故障转移实例。

第二种情况，即尝试执行查询时发生错误，其异常和错误因平台而异。在 Microsoft Windows 上，输出如下：

```
Result of query:
[Row(Hostname='MY-COMPUTER', Port=3306)]
Shut down primary now to fail when creating cursor.
Hit Enter to continue.
Shut down primary now to fail when executing query.
Hit Enter to continue.
Failed to execute query (OperationalError). Error:
2055: Lost connection to MySQL server at '127.0.0.1:3306', system error: 10053 An established connection was aborted by the software in your host machine
Result of query:
[Row(Hostname='MY-COMPUTER', Port=3307)]
```

这是另一个 `OperationalError` 异常，但错误号设置为 `2055`。在 Linux 上，错误信息为：

```
Failed to execute query (InterfaceError). Error:
2013: Lost connection to MySQL server during query
```

因此，在 Linux 上，它是一个错误号为 `2013` 的 `InterfaceError` 异常。这表明故障的细节也可能取决于平台。它还可能取决于使用的是纯 Python 实现还是 C 扩展，因此在编码时也必须考虑到这一点。

## 总结

在本章中，你了解了两种高级连接特性：连接池和故障转移。它们并不常用，但对于某些应用程序可能很有用。

连接池特性使应用程序能够从池中检索连接。这对于多线程应用程序尤其有用，因为可以使用连接池来减少开销并限制执行查询的并发性。

故障转移功能使 MySQL Connector/Python 依次遍历每个配置的连接，以找到第一个可用的连接。这有助于提高可用性，但也需要在应用程序中进行额外的工作。可以将连接池和故障转移特性结合起来使用。

除了错误处理和故障排除（第 9 章和第 10 章）之外，关于传统 MySQL Connector/Python 的讨论到此结束。在接下来的三章中，你将了解如何使用 MySQL Connector/Python 8.0 独有的 X DevAPI 将 MySQL 服务器用作文档存储。