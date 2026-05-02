# 3. 基本查询执行

上一章讨论了如何从 Python 程序连接到 MySQL。然而，仅仅为了获取连接 ID 或什么都不做而创建连接并没有太大意义。毕竟，MySQL Connector/Python 的全部意义在于执行查询。本章将介绍查询执行的基础知识。

首先，您将学习如何使用连接对象的 `cmd_query()` 方法执行查询。然后，您将探索更高级的游标概念。最后，您将了解如何处理用户输入。

### 提示

本章包含许多示例程序。所有在清单中出现的示例程序均可下载。有关使用示例程序的更多信息，请参阅第 1 章中关于示例程序的讨论。



## 简单执行

通过 MySQL Connector/Python 执行查询有几种不同的方法。最简单但功能也最弱的是连接对象的 `cmd_query()` 方法。我还将讨论用于获取 `SELECT` 语句结果的 `get_rows()` 和 `get_row()` 方法。

在深入探讨查询和获取结果的三种方法之前，先了解它们之间的关系会很有帮助，因此请查看图 3-1。

![../images/463459_1_En_3_Chapter/463459_1_En_3_Fig1_HTML.jpg](img/463459_1_En_3_Fig1_HTML.jpg)

图 3-1

通过连接对象执行查询的流程

图 3-1 显示，一旦创建了连接，就可以使用 `cmd_query()` 方法执行查询。如果有结果（返回了行），则可以使用 `get_rows()` 或 `get_row()` 方法来读取这些行。该连接可以重复用于更多查询。最后，当没有更多查询时，使用 `close()` 方法关闭连接。这与实际程序相比略有简化；例如，没有考虑事务。不过，它作为一个有用的高级概述是足够的。

`cmd_query()`、`get_rows()` 和 `get_row()` 方法，以及如何处理结果，是本节的主要内容。对于更通用的用法，需要使用游标；这将是下一节以及下一章的主题。

### 注意

在大多数情况下，最好使用下一节中描述的游标。然而，本节很重要，因为它解释了游标在底层是如何工作的。

### 执行查询：cmd_query()

`cmd_query()` 方法非常简单。它接受一个参数，即要执行的查询，并返回一个包含已执行查询信息的字典。返回字典的具体内容取决于查询。例如，对于 `SELECT` 查询，字典将包含有关所选列的信息。对于所有查询，查询的状态也会包含在内。本节中的示例将包含结果字典的内容。

清单 3-1 展示了一个使用 `cmd_query()` 执行返回单行的 `SELECT` 查询的简单示例。

```
import mysql.connector
import pprint
printer = pprint.PrettyPrinter(indent=1)
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini")
# 执行查询
result = db.cmd_query(
"""SELECT *
FROM world.city
WHERE ID = 130"""
)
# 打印结果字典
print("结果字典\n" + "="*17)
printer.pprint(result)
db.close()
清单 3-1
使用 cmd_query() 执行简单的 SELECT 查询
```

### 警告

此示例（以及本章中的其他几个示例）包含查询参数（本例中为 `ID` 的值 `130`）。由于这是一个固定查询，因此可以接受。但是，切勿将用户提交的数据内联到查询中。本章后面的“处理用户输入”部分将向您展示如何安全地处理用户提交的值。

该程序创建一个连接，正如您在第 2 章中看到的那样。建立连接后，使用 `cmd_query()` 方法执行查询，返回的字典存储在 `result` 变量中，并使用漂亮打印模块（`pprint`）打印出来：

```
结果字典
=================
{'columns': [('ID', 3, None, None, None, None, 0, 49667),
('Name', 254, None, None, None, None, 0, 1),
('CountryCode', 254, None, None, None, None, 0, 16393),
('District', 254, None, None, None, None, 0, 1),
('Population', 3, None, None, None, None, 0, 32769)],
'eof': {'status_flag': 16385, 'warning_count': 0}}
```

结果字典的 columns 部分将在下一章详细讨论；现在，只需知道列元组的第一个元素是列名。结果字典的第二部分，即 `eof` 元素，包含查询的一些详细信息；包含的字段取决于查询。您在列元组的最后一个整数和 `status_flag` 中获得的值可能与示例输出不同，因为它们取决于例如是否使用了 C 扩展等因素。

`eof` 元素中的常见字段是 `status_flag` 和 `warning_count` 字段。状态标志并不像听起来那么有用；事实上，该值没有文档记录，不应从其值中推断任何意义。另一方面，警告计数显示查询期间发生的警告数量。第 9 章介绍了如何检查警告。

对于没有结果集的查询（即不返回行），`eof` 信息是一个“OK 包”，其中包含有关查询的信息。例如，以下信息是使用纯 Python 实现更新了 14 行的 `UPDATE` 语句的结果：

```
结果字典
=================
{'affected_rows': 14,
'field_count': 0,
'info_msg': 'Rows matched: 14  Changed: 14  Warnings: 0',
'insert_id': 0,
'status_flag': 1,
'warning_count': 0}
```

两个最重要的参数是：

*   `affected_rows`：显示受影响的行数。在此例中，更新了 14 行。

*   `insert_id`：对于将数据插入到具有自增列的表的 `INSERT` 和 `REPLACE` 语句，`insert_id` 是该语句插入的第一行的 ID。

当 `use_pure = False` 时，`info_msg` 参数不存在，并且 `status_flag` 被替换为 `server_status`。

`cmd_query()` 的一个同类方法是 `cmd_query_iter()` 方法，可用于向 MySQL 发送多个查询。在一次调用中执行多个查询并处理多个结果集是下一章的主题。

像刚才讨论的示例那样执行查询固然很好，但如果不检索结果，像清单 3-1 中的 `SELECT` 语句这样的查询就没什么意义了。要获取找到的行，需要使用 `get_rows()` 和 `get_row()` 方法。



### 检索行 – get_rows()

某些查询（例如 `CREATE TABLE`、`ALTER TABLE`、`INSERT`、`UPDATE` 和 `DELETE` 语句）不会返回任何结果，只需检查查询是否成功即可。然而，通常情况下，程序中大多数查询都是返回结果集的 `SELECT` 查询。对于返回结果集的查询，必须获取这些行。当使用 `cmd_query()` 执行查询时，获取行的对应方法是 `get_rows()`，它会返回查询找到的所有行。

`get_rows()` 的使用方法很简单。只需调用它，行就会以元组列表的形式返回，如代码清单 3-2 所示。

```
import mysql.connector
import pprint
printer = pprint.PrettyPrinter(indent=1)
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini", use_pure=True)
# 执行查询
result = db.cmd_query(
"""SELECT Name, CountryCode,
Population
FROM world.city
WHERE Population > 9000000
ORDER BY Population DESC"""
)
# 获取行
result_set = db.get_rows()
# 打印结果字典
print("结果字典\n" + "="*17)
printer.pprint(result)
# 打印行
print("\n 结果集\n" + "="*10)
printer.pprint(result_set)
db.close()
代码清单 3-2
使用 get_rows() 获取行
```

代码清单 3-2 中的程序与代码清单 3-1 中的程序类似，不同之处在于，本例通过使用 `use_pure = True` 强制使用纯 Python 实现。本次查询查找人口超过九百万的城市，并要求结果行按人口降序排列。输出如代码清单 3-3 所示。该输出是使用 MySQL Connector/Python 8.0.11 版本生成的。

### 注意

MySQL Connector 8.0.12 中的一个重要变化是，使 `get_rows()` 和 `get_row()` 在纯 Python 实现和 C 扩展实现之间的行为保持一致。这意味着，在 MySQL Connector/Python 8.0.12 及更高版本中，`get_rows()` 和 `get_row()` 的纯 Python 实现不再将结果作为字节数组返回。尽管如此，以下讨论对于说明结果的处理方式仍然有用。

```
结果字典
=================
{'columns': [('Name', 254, None, None, None, None, 0, 1),
('CountryCode', 254, None, None, None, None, 0, 16393),
('Population', 3, None, None, None, None, 0, 1)],
'eof': {'status_flag': 33, 'warning_count': 0}}
结果集
==========
([(bytearray(b'Mumbai (Bombay)'), bytearray(b'IND'), bytearray(b'10500000')),
(bytearray(b'Seoul'), bytearray(b'KOR'), bytearray(b'9981619')),
(bytearray(b'S\xc3\xa3o Paulo'), bytearray(b'BRA'), bytearray(b'9968485')),
(bytearray(b'Shanghai'), bytearray(b'CHN'), bytearray(b'9696300')),
(bytearray(b'Jakarta'), bytearray(b'IDN'), bytearray(b'9604900')),
(bytearray(b'Karachi'), bytearray(b'PAK'), bytearray(b'9269265'))],
{'status_flag': 33, 'warning_count': 0})
代码清单 3-3
执行代码清单 3-2 中程序的输出
```

结果字典与之前的示例类似，包含列信息和 `eof` 信息。更有趣的是 `get_rows()` 返回的结果集。这些值以字符串形式返回，并由其二进制数据的数组（`bytearray`）表示。虽然这在技术上是结果的正确表示，但并不是很有用。例如，人口是一个整数，因此最好将数据作为整数而不是字符串返回。另一个问题是像 São Paulo 这样的城市，其字节序列是“S\xc3\xa3o Paulo”；请注意，ã 被表示为 \xc3\xa3。

### 注意

如果你使用 C 扩展或 8.0.12 及更高版本，这些值不会作为字节数组返回，而是作为 Unicode 字符串返回。这是一个早期版本中两种实现不一致的例子。

为了使数据在程序中真正有用，有必要将字节数组转换为原生的 Python 数据类型。具体的转换方式取决于数据，为每种数据类型实现显式转换超出了本书的范围。然而，这也不是必需的，因为 MySQL Connector/Python 已经包含了相应的代码；稍后会详细介绍。现在，请参见代码清单 3-4，了解如何转换代码清单 3-2 结果中的字符串和整数。

### 注意

本示例以及后续输出包含非 ASCII 字符的示例，展示了 Python 2 和 Python 3 之间 Unicode 处理的差异如何产生影响。这些示例假设使用 Python 3 和 MySQL Connector/Python 8.0.11。这些示例在 8.0.12 及更高版本中将无法运行。

```
import mysql.connector
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini", use_pure=True)
# 执行查询
result = db.cmd_query(
"""SELECT Name, CountryCode,
Population
FROM world.city
WHERE Population > 9000000
ORDER BY Population DESC"""
)
# 获取行
(cities, eof) = db.get_rows()
# 打印找到的行
print(__file__ + " – 使用解码:")
print("")
print(
"{0:15s}   {1:7s}   {2:3s}".format(
"城市", "国家", "人口"
)
)
for city in cities:
print(
"{0:15s}   {1:⁷s}   {2:4.1f}".format(
city[0].decode(db.python_charset),
city[1].decode(db.python_charset),
int(
city[2].decode(db.python_charset)
)/1000000.0
)
)
# 打印 eof 包
print("\n 文件结束:");
for key in eof:
print("{0:15s} = {1:2d}".format(
key, eof[key]
))
db.close()
代码清单 3-4
将结果转换为原生 Python 类型
```

代码清单 3-2 和代码清单 3-4 之间的主要区别在于结果集的处理方式。首先，结果集被拆分为返回的行（cities）和文件结束（eof）包。然后打印城市，同时将值转换为原生 Python 类型。

字符串值使用 `bytearray` 类型的 `decode()` 方法进行转换。这需要解析连接的字符集。在本例中，字符集是 `utf8`（使用默认值）；然而，为了确保能够处理任何字符集，使用连接的 `python_``charset` 属性来设置转换中使用的字符集。由于 `utf8mb4` 是 MySQL 的发明，有必要捕获它并改用 `utf8`；这就是 `charset` 和 `python_charset` 属性之间的区别。人口可以使用 `int()` 函数进行转换，然后除以一百万得到以百万为单位的人口数。

最后，打印结果集的文件结束部分。这与 `cmd_query()` 返回的结果的 `eof` 部分中的信息相同。该程序的输出如下：

```
listing_3_4.py – 使用解码
城市              国家     人口
Mumbai (Bombay)     IND     10.5
Seoul               KOR     10.0
São Paulo           BRA     10.0
Shanghai            CHN      9.7
Jakarta             IDN      9.6
Karachi             PAK      9.3
文件结束:
status_flag     = 33
warning_count   =  0
```

手动转换字节数组通常不可行，也没有必要，因为接下来在讨论自动转换行时将会展示这一点。

### 自动转换为原生 Python 类型

在前面的示例中，查询返回的行是手动处理的。这可能是理解底层原理的好方法，但在更实际的场景中，通常更倾向于将结果作为原生 Python 类型返回。



### 注意

与之前的示例一样，此讨论仅适用于 MySQL Connector/Python 8.0.11 及更早版本（包括 2.1 版）。在后续版本中，转换会自动进行；不过，调用 `row_to_python()` 是安全的，因为如果转换已经完成，它只会是一个空操作。

MySQL Connector/Python 包含一个转换模块，该模块提供了对 MySQL 服务器返回的结果进行转换的工具。具体来说，`MySQLConverter` 类中的 `row_to_python()` 方法可以转换一行中的所有值。清单 3-5 展示了清单 3-4 中示例的等效代码，但这次使用了 `row_to_python()` 来处理转换。

```
import mysql.connector
from mysql.connector.conversion import MySQLConverter
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini", use_pure=True)
# 执行查询
result = db.cmd_query(
"""SELECT Name, CountryCode,
Population
FROM world.city
WHERE Population > 9000000
ORDER BY Population DESC"""
)
# 获取行
(cities, eof) = db.get_rows()
# 初始化转换器
converter = MySQLConverter(
db.charset, True)
# 打印找到的行
print(__file__ + " - 使用 MySQLConverter:")
print("")
print(
"{0:15s}   {1:7s}   {2:3s}".format(
"City", "Country", "Pop"
)
)
for city in cities:
values = converter.row_to_python(
city, result["columns"])
print(
"{0:15s}   {1:⁷s}   {2:4.1f}".format(
values[0],
values[1],
values[2]/1000000.0
)
)
db.close()
清单 3-5
使用 MySQLConverter.row_to_python() 转换查询结果
```

清单 3-5 中示例的关键部分涉及 `MySQLConverter` 类。首先，导入该类；然后，在准备打印结果集时实例化该类；最后，使用 `row_to_python()` 方法转换各行。

实例化 `MySQLConverter` 类时，需要两个参数：字符集以及是否在 Python 中使用 Unicode。回顾第 2 章，在创建连接时可以配置这两者。字符集通过连接的 `charset` 属性暴露出来，因此，与之前一样，使用该属性可以确保在转换行时，连接字符集的更改不需要修改代码。`MySQLConverter` 类知道如何处理 `utf8mb4`，因此无需显式处理。Python 中没有用于指示是否使用 Unicode 的属性，因此需要显式指定。

有了 `MySQLConverter` 类的实例后，可以逐行转换各行。来自 `cmd_query()` 调用结果的列信息会与待转换的值一起作为参数传递；这确保了 MySQL Connector/Python 知道每列的数据类型。输出与清单 3-4 中的示例相同，只是移除了 `eof` 部分的信息：

```
listing_3_5.py - 使用 MySQLConverter
City              Country   Pop
Mumbai (Bombay)     IND     10.5
Seoul               KOR     10.0
São Paulo           BRA     10.0
Shanghai            CHN      9.7
Jakarta             IDN      9.6
Karachi             PAK      9.3
```

到目前为止的示例都获取了结果集中的所有行，然后使用这些行。这对于小结果集来说很好，但对于包含大量行且值很大的情况来说效率不高。

### 检索行 – 带限制的 get_rows()

限制检索行数的一种方法是将要获取的行数作为参数传递给 `get_rows()`。这可以通过两种方式之一完成：要么直接给出行数作为单独的参数，要么显式地作为 `count` 参数。指定的行数是该批次中要读取的最大行数。当还有更多行要读取时，`eof` 将被设置为 `None`。如果可用的行数少于请求的行数，`get_rows()` 将返回剩余的行，并将 `eof` 设置为包含文件结束信息。这在清单 3-6 中进行了说明。

```
import mysql.connector
from mysql.connector.conversion import MySQLConverter
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini", use_pure=True)
# 执行查询
result = db.cmd_query(
"""SELECT Name, CountryCode,
Population
FROM world.city
WHERE Population > 9000000
ORDER BY Population DESC"""
)
# 初始化转换器
converter = MySQLConverter(
db.charset, True)
# 获取并打印行
print(__file__
+ " - 使用带限制的 get_rows:")
print("")
count = 0
(cities, eof) = db.get_rows(4)
while (cities):
count = count + 1
print("count = {0}".format(count))
# 打印此批次中找到的行
print(
"{0:15s}   {1:7s}   {2:3s}".format(
"City", "Country", "Pop"
)
)
for city in cities:
values = converter.row_to_python(
city, result["columns"])
print(
"{0:15s}   {1:⁷s}   {2:4.1f}".format(
values[0],
values[1],
values[2]/1000000.0
)
)
print("")
# 读取下一批行
if (eof == None):
(cities, eof) = db.get_rows(count=4)
else:
cities = []
db.close()
清单 3-6
使用 get_rows() 一次获取有限数量的行
```

前四行是通过将行数作为单独参数指定的方式获取的：

```
(cities, eof) = db.get_rows(4)
```

其余的行在循环内部读取：

```
if (eof == None):
(cities, eof) = db.get_rows(count=4)
else:
cities = []
```

有必要检查结果集中 `eof` 部分的值，因为之前的读取可能已经获取了最后几行。确实，这里就是这种情况。第一次循环打印结果的前四行，第二次循环打印剩余的两行：

```
listing_3_6.py - 使用带限制的 get_rows
count = 1
City              Country   Pop
Mumbai (Bombay)     IND     10.5
Seoul               KOR     10.0
São Paulo           BRA     10.0
Shanghai            CHN      9.7
count = 2
City              Country   Pop
Jakarta             IDN      9.6
Karachi             PAK      9.3
```

使用此方法需要注意的一点是，`get_rows()` 总共读取了七“行”：查询结果中的六行加上 `eof` 信息。

一次读取有限数量行的一个特例是只获取一行。`read_row()` 方法可用于这种情况，它是对 `get_rows()` 调用（`count=1`）的封装。

### 检索行 – get_row()

使用 `cmd_query()` 方法执行查询后，有两种不同的获取行的策略。要么像到目前为止展示的那样，使用 `get_rows()` 一次获取多行，要么使用 `get_row()` 方法一次获取一行。

一次只获取一行的优点是应用程序一次只在内存中存储那一行。对于大型结果集，这可能更高效，尽管它需要更多次调用 `get_row()` 方法，并且从 MySQL 服务器读取数据需要更多的往返次数。



### 注意

这里做了简化。正如你将在下一章中看到的，游标支持缓冲结果（即预取结果集）。但是，直接使用 `cmd_query()` 方法时不支持此功能。

`get_row()` 的另一个潜在优势是它提供了不同的代码流程。使用 `get_rows()` 时，会先获取所有行，然后代码再遍历这些行。另一方面，当一次只获取一行时，可以直接在循环中使用 `get_row()`，如清单 3-7 所示。哪种代码流程更优取决于具体情况和程序的整体风格。

```
import mysql.connector
from mysql.connector.conversion import MySQLConverter
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini", use_pure=True)
# 执行查询
result = db.cmd_query(
"""SELECT Name, CountryCode,
Population
FROM world.city
WHERE Population > 9000000
ORDER BY Population DESC"""
)
# 打印找到的行
print(__file__ + " - 使用 get_row:")
print("")
converter = MySQLConverter(
db.charset, True)
print(
"{0:15s}   {1:7s}   {2:3s}".format(
"城市", "国家", "人口"
)
)
(city, eof) = db.get_row()
while (not eof):
values = converter.row_to_python(
city, result["columns"])
print(
"{0:15s}   {1:⁷s}   {2:4.1f}".format(
values[0],
values[1],
values[2]/1000000
)
)
(city, eof) = db.get_row()
db.close()
清单 3-7
使用 get_row() 逐行读取数据
```

清单 3-7 中的大部分代码与之前的示例相同。不同之处在于打印结果集的循环是如何实现的。这里，每个城市的值和文件结束信息是通过 `get_row()` 方法获取的。当还有更多行要读取时，`eof` 变量为 `None`。然后使用一个 `while` 循环持续获取行，直到 `eof` 被设置为与 `get_rows()` 相同的值。输出结果为：

```
listing_3_7.py - 使用 get_row
城市              国家     人口
Mumbai (Bombay)     IND     10.5
Seoul               KOR     10.0
São Paulo           BRA     10.0
Shanghai            CHN      9.7
Jakarta             IDN      9.6
Karachi             PAK      9.3
```

在继续讨论游标之前，值得考虑一下在 MySQL Connector/Python 中消费结果的一般性质。

### 消费结果

到目前为止，示例仅使用了 `get_rows()` 或 `get_row()` 来获取 `SELECT` 语句返回的行。这在测试时没问题，但值得进一步探讨消费结果。

每当查询返回结果集时，必须先消费这些行，然后才能执行另一个查询。如果行尚未被消费，将会引发异常：

```
mysql.connector.errors.InternalError: 发现未读取的结果
```

有两种方法可以避免此错误：

*   使用 `get_rows()` 或 `get_row()` 读取行。必须读取所有行以及 `eof` 包。
*   在创建连接时启用 `can_consume` 连接属性。

### 警告

始终确保查询返回的所有行都已消费，方法是使用 `get_rows()` 或 `get_row()` 方法之一，或者在创建连接时启用 `can_consume`。

你可以通过连接的 `can_consume_results` 属性来检查 `can_consume` 选项是否已启用。当 `can_consume` 启用时，如果即将执行新查询且仍有未读取的行，MySQL Connector/Python 将在内部调用 `get_rows()`。

程序如何知道是否还有未读取的行？连接类通过 `unread_result` 属性来跟踪这一点。当结果集的最后一行被读取时，`unread_result` 被设置为 `False`。该属性是公开可访问的，因此可以将其与 `get_rows()` 等方法一起使用。

`can_consume_results` 属性只是连接对象的众多属性之一。在上一章讨论如何创建连接时，已经提到了几个属性。现在，对连接和查询执行的工作原理有了更好的理解，你可以继续学习游标了。

### 提示

如果有大量数据需要消费但不需要这些数据，那么关闭连接并重新连接可能比获取这些行更快。

## 游标

到目前为止，本章中的所有示例都只使用了连接对象的方法和属性来执行查询和获取结果行。直接使用连接可以被视为底层方法。对于实际程序，更常见的是选择更高级别的游标，它提供了更优雅的查询处理方式。

### 注意

虽然连接方法 `cmd_query()`、`get_rows()` 和 `get_row()` 很少直接使用，但了解这些方法的工作原理仍然很有用。这有助于解释游标为何以这种方式工作，并且在调试问题时也很有用。

在使用游标执行查询之前，必须先实例化它。这是游标使用之旅的第一个主题。

### 实例化

实例化游标有两种方法：使用连接对象的 `cursor()` 方法，或者直接使用 `MySQLCursor` 构造函数。以下代码片段说明了这两种方法：

```
import mysql.connector
from mysql.connector.cursor import MySQLCursor
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini", use_pure=True)
# 使用 cursor() 创建游标
cursor1 = db.cursor()
cursor1.close()
# 使用构造函数创建游标
cursor2 = MySQLCursor(db)
cursor2.close()
db.close()
```



### 注意

此示例并非全貌。存在多个游标子类，而 `db.cursor()` 返回的游标取决于游标设置。稍后将对此进行详细说明。

与数据库连接本身一样，游标通过游标对象的 `close()` 方法关闭。在完成游标使用后关闭它，可确保删除对连接对象的引用，从而避免内存泄漏。

存在几种不同的游标类。具体使用哪一个取决于需求。这些类包括：

*   `MySQLCursor`：这是用于将无缓冲输出转换为 Python 类型的“普通”游标类。这是默认的游标类。
*   `MySQLCursorBuffered`：此类使用缓冲结果集（参见第 4 章），但仍将结果集转换为 Python 类型。
*   `MySQLCursorRaw`：此类返回原始结果（字节数组），类似于 8.0.11 及更早版本中的 `get_rows()` 方法，且不使用缓冲。
*   `MySQLCursorBufferedRaw`：此类返回原始结果集并启用缓冲。
*   `MySQLCursorDict`：与 `MySQLCursor` 相同，但行以字典形式返回。
*   `MySQLCursorBufferedDict`：与 `MySQLCursorBuffered` 相同，但行以字典形式返回。
*   `MySQLCursorNamedTuple`：与 `MySQLCursor` 相同，但行以命名元组形式返回。
*   `MySQLCursorBufferedNamedTuple`：与 `MySQLCursorBuffered` 相同，但行以命名元组形式返回。
*   `MySQLCursorPrepared`：用于预处理语句。预处理语句将在本章末尾讨论。

使用 `cursor()` 方法的一个优势是，你可以为游标提供参数，该方法将使用适当的游标类返回一个游标对象。支持的参数包括：

*   `buffered`：是否在应用程序中缓冲结果集。默认值取自连接的 `buffered` 选项。
*   `raw`：是否返回原始结果集，而不是将其转换为 Python 类型。默认值取自连接的 `raw` 选项。
*   `prepared`：游标是否将使用预处理语句。相关示例将在“处理用户输入”部分给出。默认值为 `None`（`False`）。
*   `cursor_class`：指定要使用的自定义游标类。此自定义类必须是 `CursorBase` 类的子类。默认值为 `None`。自定义类超出了本书的范围。
*   `dictionary`：是否将行作为字典返回。不能与 `raw` 和 `named_tuple` 同时使用。默认值为 `None`（`False`）。
*   `named_tuple`：是否将行作为命名元组返回。如果同时启用了 `raw` 或 `dictionary`，则无法启用此选项。默认值为 `None`（`False`）。

表 3-1 总结了支持的选项组合及其返回的游标类。在表头中，`dictionary` 选项缩写为“dict”，`named_tuple` 选项缩写为“tuple”。表中留空的选项可以是 `False` 或 `None`。

表 3-1

游标对象的参数

| buffered | raw | prepared | dict | tuple | 类 |
| --- | --- | --- | --- | --- | --- |
|   |   |   |   |   | `MySQLCursor` |
| `True` |   |   |   |   | `MySQLCursorBuffered` |
|   | `True` |   |   |   | `MySQLCursorRaw` |
| `True` | `True` |   |   |   | `MySQLCursorBufferedRaw` |
|   |   |   | `True` |   | `MySQLCursorDict` |
| `True` |   |   | `True` |   | `MySQLCursorBufferedDict` |
|   |   |   |   | `True` | `MySQLCursorNamedTuple` |
| `True` |   |   |   | `True` | `MySQLCursorBufferedNamedTuple` |
|   |   | `True` |   |   | `MySQLCursorPrepared` |

如果使用了不支持的选项组合，则会引发 `ValueError` 异常，例如：

```
ValueError: Cursor not available with given criteria: dictionary, named_tuple
```

本节剩余部分将介绍游标执行流程，以及实例化和使用游标的示例，首先从执行流程开始。

### MySQLCursor – 执行流程

`MySQLCursor` 类的使用方式与直接从连接类执行查询时类似：先执行查询，然后获取行。

执行查询的主要方法是 `execute()` 方法，而有三种不同的方法用于读取查询返回的行。`execute()` 方法、行获取方法及其关系总结在图 3-2 中。此外，还有用于执行查询的 `executemany()` 和 `callproc()` 方法。它们将与 `stored_results()` 一起在第 4 章中讨论，`stored_results()` 与 `callproc()` 方法配合使用。

![../images/463459_1_En_3_Chapter/463459_1_En_3_Fig2_HTML.jpg](img/463459_1_En_3_Fig2_HTML.jpg)

图 3-2

使用游标的典型代码流程

流程从应用程序创建连接开始。然后使用 `cursor()` 方法创建游标。游标类并非只有一个；相反，它是一系列类，具体取决于游标的精确性质。本章讨论的单次查询使用 `execute()` 方法执行。

游标类有一个名为 `with_rows` 的属性，用于指定是否存在需要处理的结果集。可以使用以下三种方法之一获取行：`fetchone()`、`fetchmany()` 或 `fetchall()`。一旦获取了所有行，获取方法将返回 `None` 或空结果。游标可以重复用于执行更多查询。所有查询执行完毕后，游标和连接都将被关闭。

与展示如何使用连接方法的流程图一样，这是一个简化的示例。在本节末尾，游标的工作原理将更加清晰，下一章将提供更多细节。

### MySQLCursor – 查询执行

对于除存储过程之外的单个查询，使用 `execute()` 方法；这包括支持在一次调用中执行多个不同的查询。`executemany()` 方法可用于使用不同的参数集执行相同的查询。

`execute()` 方法接受一个必需参数（要执行的查询）以及两个可选参数：

*   `operation`：要执行的查询。此参数是必需的。
*   `params`：与查询一起使用的参数的字典、列表或元组。“处理用户输入”部分讨论了参数化查询的使用。默认值为 `None`。
*   `multi`：当为 `True` 时，操作被视为由分号分隔的多个查询，并且 `execute()` 返回一个迭代器，以便可以迭代每个查询的结果。第 4 章包含相关示例。默认值为 `False`。

查询返回的行可以使用以下方法之一获取：

*   `fetchall()`：获取所有剩余的行。这类似于不带任何参数的 `get_rows()` 方法。`fetchall()` 使用连接的 `get_rows()` 方法在一次调用中获取无缓冲游标的所有行。
*   `fetchmany()`：获取一批行，并可以设置批次中包含的最大行数。这类似于带参数的 `get_rows()` 方法。`fetchmany()` 是使用 `fetchone()` 实现的。默认情况下一次读取一行。
*   `fetchone()`：一次读取一行。这相当于 `get_row()` 方法，该方法也用于无缓冲结果。

存储过程可以使用 `callproc()` 方法执行。`stored_results()` 是一个相关方法，可在存储过程返回一个或多个结果集时使用。执行多个查询和使用存储过程将在第 4 章中讨论。



### 注意

必须显式获取所有行，或者为连接启用 `consume_results`。如果发现未读取的行，并且使用同一游标执行了新查询，或者游标被关闭（除非启用了 `consume_results`），则会引发异常。此外，对于具有未读取结果的连接，一次只能有一个游标。

清单 3-8 展示了一个使用游标查找居民超过九百万的城市的简单示例（该查询与几个 `cmd_query()` 示例中使用的查询相同）。

```
import mysql.connector
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini")
# 实例化游标
cursor = db.cursor()
# 执行查询
cursor.execute(
"""SELECT Name, CountryCode,
Population
FROM world.city
WHERE Population > 9000000
ORDER BY Population DESC"""
)
print(__file__
+ " - 使用默认游标：")
print("")
if (cursor.with_rows):
# 打印找到的行
print(
"{0:15s}   {1:7s}   {2:3s}".format(
"城市", "国家", "人口"
)
)
city = cursor.fetchone()
while (city):
print(
"{0:15s}   {1:⁷s}   {2:4.1f}".format(
city[0],
city[1],
city[2]/1000000.0
)
)
city = cursor.fetchone()
cursor.close()
db.close()
清单 3-8
使用游标执行 SELECT 语句
```

关于该程序，首先要注意的是，用于打印结果的循环比使用 `get_row()` 更紧凑。在清单 3-7 的示例中（该示例本质上是使用 `cmd_query()` 和 `get_row()` 的相同示例），循环有 13 行代码（包括读取第一行）；而在游标示例中，循环只有 11 行。原因是 `MySQLCursor` 类会自动处理从原始数据到 Python 类型的转换，无论使用的是纯 Python 实现还是 C 扩展实现，这使得只需循环遍历行并打印它们变得更加简单。

第二点是，`fetchone()` 的使用和循环条件与使用 `get_rows()` 的示例略有不同。`fetchone()` 的返回值只是该行值的元组，而 `get_rows()` 还包含 `eof` 信息。这意味着当 `fetchone()` 返回 `None` 时，循环必须终止。

第三点是，在获取行之前会检查游标的 `with_rows` 属性。当查询返回行时，`with_rows` 属性为 `True`。即使所有行都已获取，该值也不会改变；这与之前为连接对象检查的 `unread_result` 属性不同。

输出与之前的示例相同，只是标题不同：

```
listing_3_8.py - 使用默认游标
城市              国家     人口
Mumbai (Bombay)     IND     10.5
Seoul               KOR     10.0
São Paulo           BRA     10.0
Shanghai            CHN      9.7
Jakarta             IDN      9.6
Karachi             PAK      9.3
```

既然 `execute()` 和获取方法都不包含 `eof` 信息，那么如何获取该信息呢？让我们来一探究竟。

### MySQLCursor – 属性

使用游标的一个优势是，不再需要考虑 `cmd_query()`、`get_rows()` 和 `get_row()` 返回的 `eof` 信息。相反，相关信息可以通过游标的属性获得。

可用的属性有：

*   `column_names`

*   `description`

*   `lastrowid`

*   `rowcount`

*   `statement`

*   `with_rows`

所有属性都是只读的，并且包含与最近执行的查询相关的信息。以下各节将简要讨论每个属性。

#### column_names

`column_names` 属性包含每个列的名称，顺序与其值相同。它与 `cmd_query()` 方法返回的结果字典中列列表的第一个元素相同。

例如，如果要将行转换为字典，并将列名用作键，则列名会很有用：

```
row = cursor.fetchone()
row_dict = dict(
zip(cursor.column_names, row)
)
```

### 提示

如果你希望将所有结果转换为字典，请改用 `MySQLCursorDict` 游标类。“字典和命名元组游标子类”一节中提供了一个示例。

#### description

`description` 属性等同于 `cmd_query()` 结果字典中的整个列元素。该属性的值是一个元组列表，例如以下内容（使用 `pprint` 模块打印）：

```
[('Name', 254, None, None, None, None, 0, 1),
('CountryCode', 254, None, None, None, None, 0, 16393),
('Population', 3, None, None, None, None, 0, 1)]
```

元组中包含的值的详细信息可以在第 4 章的“查询元数据”部分找到。

#### lastrowid

`lastrowid` 可用于在将行插入到具有自增列的表中后获取最后分配的 ID。这与 `cmd_query()` 为 `INSERT` 语句返回的 OK 包中的 `insert_id` 元素相同。如果该语句插入了多行，则 `lastrowid` 分配的是第一行的 ID。如果没有可用的 ID，则 `lastrowid` 的值为 `None`。

#### rowcount

`rowcount` 属性的含义取决于所执行的语句。对于 `SELECT` 语句，它是返回的行数。对于数据修改语言（DML）语句，例如 `INSERT`、`UPDATE` 和 `DELETE`，它是受影响的行数。

对于无缓冲的 `SELECT` 查询（默认情况），行数只有在所有行都被获取后才会知道。在这些情况下，`rowcount` 初始化为 -1，读取第一行时设置为 1，然后随着行的获取而递增。也就是说，`rowcount` 在获取第一行之前为 -1，之后将反映到读取该属性时为止已获取的行数。

#### statement

`statement` 属性保存最后执行的查询（或多个查询）。当使用参数替换时（请参阅“处理用户输入”部分），`statement` 属性被设置为最终的查询结果，这对于调试非常有用。

#### with_rows

`with_rows` 属性是一个布尔值，当查询返回结果集时为 `True`。与连接的 `unread_result` 属性不同，当所有行都被读取后，`with_rows` 不会设置为 `False`。



### 字典与命名元组游标子类

除了 `MySQLCursor` 之外，其他可用的游标类（如 `MySQLCursorDict`）都是 `MySQLCursor` 类的子类。这意味着所有游标类的总体行为是相同的；区别在于它们处理 `SELECT` 语句结果的细节，以及对于 `MySQLCursorPrepared` 类而言，查询的执行方式。

一个常见场景是需要将查询结果以字典形式获取，而不是让每一行仅仅是一个（匿名的）元组。在本章多个示例中反复使用的查询里，城市名称是通过 `city[0]` 或类似方式获取的。按序号位置引用列会使代码难以理解，并且容易出错。使用错误的列号或向查询中添加列都可能导致错误。

更好的解决方案是通过列名来引用。`MySQLCursorDict` 子类可以自动将值元组转换为字典。清单 3-9 展示了如何通过将 `dictionary` 参数设置为 `True` 来创建游标。

```
import mysql.connector
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini")
# 实例化游标
cursor = db.cursor(dictionary=True)
# 执行查询
cursor.execute(
"""SELECT Name, CountryCode,
Population
FROM world.city
WHERE Population > 9000000
ORDER BY Population DESC"""
)
print(__file__
+ " - 使用字典游标：")
print("")
if (cursor.with_rows):
# 打印找到的行
print(
"{0:15s}   {1:7s}   {2:3s}".format(
"城市", "国家", "人口"
)
)
city = cursor.fetchone()
while (city):
print(
"{0:15s}   {1:⁷s}   {2:4.1f}".format(
city["Name"],
city["CountryCode"],
city["Population"]/1000000
)
)
city = cursor.fetchone()
cursor.close()
db.close()
清单 3-9
使用 MySQLCursorDict 游标子类
```

与之前示例的唯一区别在于，`dictionary=True` 作为参数传递给 `db.cursor()`，并且在打印值时，通过列名引用列值，例如 `city["Name"]`。

`MySQLCursorNamedTuple` 子类的工作方式类似：

```
...
cursor = db.cursor(named_tuple=True)
...
city = cursor.fetchone()
while (city):
print(
"{0:15s}   {1:⁷s}   {2:4.1f}".format(
city.Name,
city.CountryCode,
city.Population/1000000
)
)
city = cursor.fetchone()
...
```

至此，关于游标的讨论暂告一段落。下一章将介绍高级查询用法，其中会包含更多关于游标的讨论。不过，在进入下一章之前，必须讨论一个非常重要的话题：如何处理用户提供的输入。

## 处理用户输入

程序中一个常见场景是基于用户或其他外部来源的输入生成查询。毕竟，一个所有查询都是静态的程序很少能引起兴趣。如何处理这些输入至关重要。处理不当，最好的情况是导致难以理解的错误；最坏的情况则可能导致数据被盗、数据丢失或数据损坏。本节将讨论如何正确处理外部提供的数据。

### 注意

切勿在未确保输入不会改变查询含义的情况下，将信息输入数据库。否则，例如，可能会使应用程序面临 SQL 注入攻击的风险。

有几种方法可以保护程序安全。本文将讨论以下三种方法：

*   验证输入

*   参数化查询

*   使用预处理语句

这三种方法是本章剩余部分的主题。

### 验证输入

每当应用程序读取数据时，验证输入非常重要。例如，如果应用程序询问年龄（以年为单位），请验证输入的数据是否为正整数，并可选择检查指定年龄是否在预期范围内。验证不仅有助于提高应用程序的安全性，还能更容易地向用户提供有用的反馈，从而提升用户体验。

### 注意

客户端数据验证（例如在网页中使用 JavaScript）对于改善用户体验非常有用，但不能算作应用程序的数据验证。原因是用户可以覆盖在其端执行的验证。

关于数据验证，Python 编程并无特殊之处。无论使用哪种编程语言，这都是一个常见需求。然而，如何进行查询参数化则是 MySQL Connector/Python 特有的，这是第二道防线。

### 查询参数化

保护数据库免受 SQL 注入攻击的一个好方法是使用参数化查询。这将转义和引用数据的任务交给 MySQL Connector/Python 处理。

使用游标的 `execute()` 方法进行参数替换有两种方式。第一种是提供一个列表或元组，其中的值按照它们在查询中出现的顺序排列。在这种情况下，每个参数在查询文本中用 `%s` 表示。如果只有几个参数，或者用于重复使用（例如 `INSERT` 语句），这是一种提供参数的有用方式。



### 提示

在参数中指定单个参数（例如 `("John Doe")`）并不会创建元组；最终结果是一个标量字符串。如果你只有一个参数，请使用列表，或者在值后面添加一个逗号，例如 `("John Doe",)`，以强制将该值转换为元组。

另一种方法是提供一个字典，其中每个参数都有一个名称（字典的键，其值为参数值）。这种方式虽然更冗长，但好处是能让源代码更易读。当查询包含多个参数时尤其如此。参数在查询中通过 `%(参数名)s` 的形式指定。

例如，考虑以下查询：

```
SELECT *
FROM world.city
WHERE Name = ?
```

问号代表将由应用程序用户提供的数据。假设用户将城市名称指定为 `'Sydney' OR True`。清单 3-10 展示了使用字典处理参数化查询的两种不同方式。

```
import mysql.connector
input = "'Sydney' OR True"
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini")
# 实例化游标
cursor = db.cursor(dictionary=True)
# 不带参数执行查询
sql = """SELECT *
FROM world.city
WHERE Name = {0}""".format(input)
cursor.execute(sql)
cursor.fetchall()
print("1: 语句: {0}".format(
cursor.statement))
print("1: 行数: {0}\n".format(
cursor.rowcount))
# 带参数执行查询
sql = """SELECT *
FROM world.city
WHERE Name = %(name)s"""
params = {'name': input}
cursor.execute(
sql,
params=params
)
cursor.fetchall()
print("2: 语句: {0}".format(
cursor.statement))
print("2: 行数: {0}".format(
cursor.rowcount))
cursor.close()
db.close()
清单 3-10
处理用户提供的数据
```

首先在程序中，输入被设置到 `input` 变量中。然后查询被执行两次。第一次执行时，输入通过 `format()` 字符串方法直接添加到查询中。第二次执行时，通过在调用 `execute()` 游标方法时设置 `params` 选项来添加输入。每次执行后，都会打印出执行的语句和找到的行数。输出结果为：

```
1: 语句: SELECT *
FROM world.city
WHERE Name = 'Sydney' OR True
1: 行数: 4079
2: 语句: SELECT *
FROM world.city
WHERE Name = '\'Sydney\' OR True'
2: 行数: 0
```

请注意，第一次执行最终找到了 `world.city` 表中的全部 4079 行。原因是 `WHERE` 子句最终由两部分组成：`Name = 'Sydney'` 和 `True`。由于两个条件之间使用了 `OR`，所有城市都会匹配，因为 `True` 匹配所有内容。

另一方面，第二次执行对单引号进行了转义，并在整个字符串周围添加了引号。因此，没有找到任何行，因为没有城市的名称为 `"'Sydney' OR True"`。

### 警告

MySQL Connector/Python 使用 Python 数据类型来决定如何将参数插入查询中。因此，它并不能防御用户提供错误类型的数据。要防范使用了错误的数据类型，必须使用数据验证和/或预处理语句。

使用参数化不仅有助于确保数据被正确引用和转义。它还能轻松地重用查询，并且可以在应用程序中使用 Python 数据类型，让 MySQL Connector/Python 处理到 MySQL 数据类型的正确转换。日期就是一个例子。在清单 3-11 中，首先创建了一个临时表，然后插入了一行包含日期的数据，最后打印了实际执行的查询。这次参数以元组形式提供。

```
import mysql.connector
import datetime
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini")
# 实例化游标
cursor = db.cursor()
# 创建临时表
sql = """
CREATE TEMPORARY TABLE world.tmp_person (
Name varchar(50) NOT NULL,
Birthday date NOT NULL,
PRIMARY KEY (Name)
)"""
cursor.execute(sql)
sql = """
INSERT INTO world.tmp_person
VALUES (%s, %s)
"""
params = (
"John Doe",
datetime.date(1970, 10, 31)
)
cursor.execute(sql,params=params)
print("语句:\n{0}".format(
cursor.statement))
cursor.close()
db.close()
清单 13-11
使用带 datetime 值的参数
```

print 语句的输出为：

```
语句:
INSERT INTO world.tmp_person
VALUES ('John Doe', '1970-10-31')
```

因此，参数替换确保了 1970 年 10 月 31 日的日期在发送给 MySQL 的查询中被正确表示为 `'1970-10-31'`。

一种与参数优化相关的方法是预处理语句。这是将要讨论的最后一种防御方法。

### 预处理语句

预处理语句在处理数据库时非常有用，因为它们比目前使用的更直接的查询执行方式具有一些优势。其中两个优势是：当查询被重用时性能得到提升，以及能够防御 SQL 注入。

从 MySQL Connector/Python 的角度来看，使用参数化或预处理语句几乎没有区别。实际上，除了创建不同的游标子类之外，从应用程序的角度来看，用法是完全相同的。

然而，在幕后存在细微的差异。第一次执行查询时，语句会被预处理；也就是说，该语句会连同占位符一起提交给 MySQL 服务器，MySQL 服务器会为将来使用而准备该语句。然后，游标发送一个命令，告诉 MySQL 服务器执行预处理语句以及查询要使用的参数。这种方法有两个优点：

*   MySQL 服务器在预处理阶段尽可能多地完成查询的准备工作。这意味着对于后续的执行，所需的工作量更少，并且只需要通过网络发送参数，从而提高了性能。

*   MySQL 服务器会解析查询所需的表和列，因此它能够确保提交的参数根据列的数据类型进行处理。这可以防止 SQL 注入。



### 注意

关于性能，需要注意的一点是，如果查询只执行一次，则不会有性能提升。相反，由于会多一次与 MySQL 服务器的往返，使用预处理语句的性能反而会比直接执行查询更差。预处理语句被重复使用的次数越多，性能提升就越明显。

准备和执行预处理语句的具体方法取决于使用的是 MySQL Connector/Python 的纯 Python 实现还是 C 扩展实现。纯 Python 实现使用 `PREPARE` 和 `EXECUTE` 语句（参见 [`https://dev.mysql.com/doc/refman/en/sql-syntax-prepared-statements.html`](https://dev.mysql.com/doc/refman/en/sql-syntax-prepared-statements.html)）。C 扩展则使用更高效的二进制协议。在预处理语句中使用 C 扩展需要用到 `_mysql_connector` 模块，这将在第 4 章中讨论。

清单 3-12 展示了一个使用相同查询（仅国家代码不同）来查找美国和印度人口最多的三个城市的示例。

```
import mysql.connector
# 格式化字符串
FMT_QUERY = "查询 {0}:\n" + "-"*8
FMT_HEADER = "{0:18s}   {1:7s}   {2:3s}"
FMT_ROW = "{0:18s}   {1:⁷s}   {2:4.1f}"
# 定义查询
SQL = """
SELECT Name, CountryCode, Population
FROM world.city
WHERE CountryCode = %s
ORDER BY Population DESC
LIMIT 3"""
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini", use_pure=True)
cursor = db.cursor(prepared=True)
# 执行查询，查找美国和印度
# 人口最多的三个城市。
count = 0
for country in ("USA", "IND"):
count = count + 1;
print(FMT_QUERY.format(count))
cursor.execute(SQL, (country,))
if (cursor.with_rows):
# 打印结果。
print(FMT_HEADER.format(
"城市", "国家", "人口"))
city = cursor.fetchone()
while (city):
print(FMT_ROW.format(
city[0],
city[1],
city[2]/1000000
))
city = cursor.fetchone()
print("")
cursor.close()
db.close()
清单 13-12
使用预处理语句
```

这个示例与之前的示例非常相似，不同之处在于游标创建时设置了 `prepared=True`。主要区别在于不支持命名参数，因此使用了 `%s`。程序的输出如下：

```
查询 1:

城市                 国家      人口
New York               USA      8.0
Los Angeles            USA      3.7
Chicago                USA      2.9
查询 2:

城市                 国家      人口
Mumbai (Bombay)        IND     10.5
Delhi                  IND      7.2
Calcutta [Kolkata]     IND      4.4
```

使用预处理语句时，不支持将行转换为字典或命名元组。这使得使用预处理语句稍微困难一些。最后，`callproc()` 和 `stored_results()` 方法（参见第 4 章的“存储过程”部分）也未实现。其优点在于能更好地防范 SQL 注入，因此值得付出额外的努力。

### 注意

预处理语句游标比其他游标子类更基础。它不支持字符串、字典、命名元组的数据转换以及存储过程方法。如果经常使用预处理语句，值得考虑创建一个自定义游标类来增加对这些特性的支持。

## 总结

本章介绍了使用 MySQL Connector/Python 执行查询的基础知识。你首先学习了连接对象可用的方法：

*   `cmd_query()` 用于执行查询
*   `get_rows()` 用于在查询生成结果集时获取多行（默认获取所有行）
*   `get_row()` 用于一次获取一行

这些方法可视为底层方法。在更高层次上，游标类提供了执行查询的支持，同时提供了将结果自动转换为 Python 类型及其他特性的支持。本章讨论的游标方法包括：

*   `execute()` 用于执行查询
*   `fetchone()`、`fetchmany()` 和 `fetchall()` 用于读取结果集

最后，你学习了如何处理用户输入。验证所有输入并使用参数化来防范 SQL 注入非常重要。参数化可以通过游标实现。在游标中启用预处理语句提供了额外的保护，因为是由 MySQL 服务器在处理参数时了解目标数据类型。当同一基础查询被重复执行时，预处理语句还可以提高性能。

MySQL Connector/Python 中关于查询执行的内容还有很多，下一章将继续介绍更高级的示例。

