# 4. 高级查询执行

在上一章中，你了解了执行查询的基础知识。本章将探讨与查询执行相关的其他特性。首先介绍在一次 API 调用中执行多个查询的选项，然后介绍缓冲结果、调用存储过程以及加载 CSV 文件中的数据等特性。

本章后半部分将重点介绍连接属性、如何执行事务、使用默认数据库属性以避免为每个表显式指定数据库名称，以及处理时区。此外，还概述了如何使用查询后可用的列信息。本章最后讨论了 C 扩展。

### 提示

本章包含许多示例程序。清单中出现的所有示例程序均可下载。有关使用示例程序的更多信息，请参见第 1 章中关于示例程序的讨论。

## 多查询执行

在上一章中，所有对 `cmd_query()` 和 `execute()` 方法的调用都涉及单个查询。然而，也可以通过一次调用 MySQL Connector/Python 来执行多个查询。

### 注意

虽然一次提交多个查询看似简化了操作，并且在某些情况下可以提升性能，但也存在缺点。特别是在阅读程序源代码时，可能更难理解正在发生的事情。因此，请务必谨慎使用多查询执行功能。

连接对象和游标都支持多查询。假设连接对象名为 `db`，游标名为 `cursor`，支持处理多查询的方法有：

*   `db.cmd_query_iter()`：此方法的工作方式与 `cmd_query()` 方法类似，不同之处在于它返回一个生成器，可用于获取每个查询的结果。此方法仅在纯 Python 实现中可用。
*   `cursor.execute()`：当启用 `multi` 参数时，游标的 `execute()` 方法也可以执行多个查询。这相当于 `cmd_query_iter()`，并返回一个结果生成器。
*   `cursor.executemany()`：此方法接受一个模板（带有参数占位符的查询）和一个参数集列表。不支持返回结果。

这三种方法将是本节剩余部分的主题，首先介绍使用 `cmd_query_iter()` 和 `execute()` 方法执行多个查询，然后介绍基于模板使用 `executemany()` 的查询，最后介绍使用 `executemany()` 向表中插入多行的特殊情况。




### 支持结果返回的多查询操作

上一章中介绍的方法的等效实现，但支持执行多个查询，即连接对象的 `cmd_query_iter()` 方法和游标对象的 `execute()` 方法（与单查询使用的方法相同）。在这两种情况下，都会返回一个用于获取结果（而非行！）的生成器。

以这种方式执行查询的流程如图 4-1 所示。

![../images/463459_1_En_4_Chapter/463459_1_En_4_Fig1_HTML.jpg](img/463459_1_En_4_Fig1_HTML.jpg)

图 4-1

一次执行多个查询的流程

图 4-1 展示了查询被逐一发送到 MySQL 服务器的过程。当 MySQL 服务器执行完查询后，结果会返回给应用程序。一旦所有行被读取完毕，MySQL Connector/Python 会自动发送下一个查询。这意味着启用缓冲（本章后续“缓冲结果”部分将讨论）在多语句执行中会非常有用。

关于 `cmd_query_iter()` 和 `execute()` 配合 `multi = True` 使用的细节，将在接下来的小节中依次讨论。

#### 连接对象 - cmd_query_iter()

`cmd_query_iter()` 方法的工作方式与 `cmd_query()` 方法类似。主要区别在于，`cmd_query_iter()` 返回一个可用于获取结果的生成器，而非直接返回结果。

代码清单 4-1 展示了一个使用 `cmd_query_iter()` 查询美国和印度人口最多的三个城市的示例。

### 注意

与 `cmd_query()` 一样，在 MySQL Connector/Python 8.0.12 及更高版本中，无需使用 `MySQLConverter` 类。

```
import mysql.connector
from mysql.connector.conversion import MySQLConverter
from datetime import datetime
from time import sleep
# 格式化字符串
FMT_QUERY = "查询 {0} - {1}:\n" + "-"*19
FMT_HEADER = "{0:18s}   {1:7s}   {2:3s}"
FMT_ROW = "{0:18s}   {1:⁷s}   {2:4.1f}"
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini", use_pure=True)
# 准备转换器
converter = MySQLConverter(db.charset, True)
# 定义查询语句
sql1 = """
SELECT Name, CountryCode, Population
FROM world.city
WHERE CountryCode = 'USA'
ORDER BY Population DESC
LIMIT 3"""
sql2 = "DO SLEEP(3)"
sql3 = """
SELECT Name, CountryCode, Population
FROM world.city
WHERE CountryCode = 'IND'
ORDER BY Population DESC
LIMIT 3"""
queries = [sql1, sql2, sql3]
# 执行查询并获取迭代器
results = db.cmd_query_iter(";".join(queries))
# 遍历结果
count = 0
for result in results:
count = count + 1;
time = datetime.now().strftime('%H:%M:%S')
print(FMT_QUERY.format(count, time))
if ('columns' in result):
# 这是 SELECT 语句之一
# 因为它包含列定义。
# 打印结果。
print(FMT_HEADER.format(
"城市", "国家", "人口"))
(city, eof) = db.get_row()
while (not eof):
values = converter.row_to_python(
city, result["columns"])
print(FMT_ROW.format(
values[0],
values[1],
values[2]/1000000.0
))
(city, eof) = db.get_row()
else:
# 不是 SELECT 语句
print("无结果可打印")
sleep(2)
print("")
db.close()
代码清单 4-1
使用 cmd_query_iter() 执行多个查询
```

首先需要注意的是，连接是使用 `pure_python = True` 建立的。`cmd_query_iter()` 方法是必须使用纯 Python 实现的情况之一，因为该方法在 C 扩展实现中不可用。

建立连接后，定义了后续输出的格式化字符串，以及将要执行的三个查询。执行查询后，对每个结果进行循环。如果结果字典包含列信息，则表示有行需要获取。否则，它是其他类型的查询（例如 `INSERT` 或此处的 `DO` 语句）。

### 注意

游标的 `with_rows` 属性也是通过检查结果字典中是否包含列信息来工作的。

代码中插入了两个休眠：第二个查询在 MySQL 服务器端执行了三秒的休眠，而在处理每个结果的循环末尾，Python 代码中又休眠了两秒。这使您可以从输出中看到查询和获取结果的流程。输出如下：

```
查询 1 - 16:24:58:

城市                 国家      人口
New York               USA      8.0
Los Angeles            USA      3.7
Chicago                USA      2.9
查询 2 - 16:25:01:

无结果可打印
查询 3 - 16:25:03:

城市                 国家      人口
Mumbai (Bombay)        IND     10.5
Delhi                  IND      7.2
Calcutta [Kolkata]     IND      4.4
```

第一个查询在 16:24:58 完成执行。第二个查询是三秒的休眠，这也是查询结果准备就绪所需的延迟。由于在处理第一个查询结果后，Python 代码中还有一个两秒的休眠，这表明第二个查询是在应用程序读取第一个查询结果后“工作”的同时执行的。

这也展示了使用多查询方法的一个优势：如果查询速度较慢，并且应用程序也需要一些时间来处理结果，那么它可以提高整体性能，因为应用程序可以在下一个查询执行的同时，继续处理当前查询的结果。

接下来介绍如何使用游标执行相同的任务。

#### 游标 – execute()

使用游标一次执行多个查询与执行单个查询非常相似。在这两种情况下，都使用 `execute()` 方法。主要区别在于，`multi` 参数被设置为 `True`，并且会返回一个生成器。查询以单个字符串形式提交，查询之间用分号分隔，就像 `cmd_query_iter()` 一样。

支持向查询传递参数；但是，所有参数必须位于单个元组、列表或字典中。这使得在需要参数时使用多查询执行不太实用；在这种情况下，建议改用多次单查询执行。



### 提示

如果所有查询都使用相同的查询模板，且无需处理结果集，那么接下来讨论的 `executemany()` 方法是使用 `multi=True` 的 `execute()` 方法的一个有用替代方案。

清单 4-2 展示了与之前 `cmd_query_iter()` 示例相对应的例子，但这次使用了游标。Python 代码中的休眠和打印时间戳的操作已被移除，因为它们的工作原理相同。

```
import mysql.connector
# 格式化字符串
FMT_QUERY = "查询 {0}:\n" + "-"*8
FMT_HEADER = "{0:18s}   {1:7s}   {2:3s}"
FMT_ROW = "{0:18s}   {1:⁷s}   {2:4.1f}"
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini")
# 定义查询
sql_select = """
SELECT Name, CountryCode, Population
FROM world.city
WHERE CountryCode = %s
ORDER BY Population DESC
LIMIT 3"""
sql_do = "DO SLEEP(3)"
queries = [sql_select, sql_do, sql_select]
# 执行查询并获取迭代器
cursor = db.cursor()
results = cursor.execute(
";".join(queries),
params=("USA", "IND"),
multi=True
)
# 遍历结果
count = 0
for result in results:
count = count + 1;
print(FMT_QUERY.format(count))
if (result.with_rows):
# 这是 SELECT 语句之一
# 因为它有列定义。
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
else:
# 不是 SELECT 语句
print("无结果可打印")
print("")
cursor.close()
db.close()
清单 4-2
使用游标执行多个查询
```

代码中几乎没有令人意外的地方。主要的一点是，如前所述，`params` 参数是一个为所有查询共享的单一元组。在这种情况下，跟踪查询中的参数相当简单，但通常这可能会变得困难且容易出错。因此，如果需要参数替换，在大多数情况下，最好多次执行单个查询，或者如果用例允许，使用游标的 `executemany()` 方法。

### 警告

在多查询执行中使用参数替换容易出错。考虑逐个执行查询，或者如果不返回结果集且所有查询使用相同的模板，则使用游标的 `executemany()` 方法。

脚本的输出与之前的示例类似：

```
查询 1:

城市                国家    人口
New York               USA      8.0
Los Angeles            USA      3.7
Chicago                USA      2.9
查询 2:

无结果可打印
查询 3:

城市                国家    人口
Mumbai (Bombay)        IND     10.5
Delhi                  IND      7.2
Calcutta [Kolkata]     IND      4.4
```

### 基于模板的多个查询

在某些情况下，需要反复执行相同的查询，但使用不同的参数。针对这种用例，存在 `executemany()` 方法。

`executemany()` 的主要缺点是不支持返回结果集。每次查询执行后，会检查是否有行可获取；如果有，则获取所有行但不保存。甚至返回值始终是 `None`。

清单 4-3 展示了一个简单的例子，其中几个城市的人口发生了变化。由于基本查询相同，`executemany()` 是完成此任务的一个不错选择。为了更容易看到哪些城市被更新，城市名称、地区和国家代码都被明确写出。然而，在实际应用中，如果知道主键（`city` 表的 `ID` 列），它是更好的行标识符，因为这将需要更少的锁并带来更好的性能。

### 提示

尽可能使用主键或至少另一个索引来查找行。索引越具体，搜索的行就越少，持有的锁也越少。这适用于所有选择、更新或删除行的查询。

```
import mysql.connector
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini", use_pure=True)
cursor = db.cursor()
# 定义查询模板以及要提交的参数
sql = """
UPDATE world.city
SET Population = %(population)s
WHERE Name = %(name)s
AND CountryCode = %(country)s
AND District = %(district)s"""
params = (
{
"name": "Dimitrovgrad",
"country": "RUS",
"district": "Uljanovsk",
"population": 150000
},
{
"name": "Lower Hutt",
"country": "NZL",
"district": "Wellington",
"population": 100000
},
{
"name": "Wuhan",
"country": "CHN",
"district": "Hubei",
"population": 5000000
},
)
# 获取会话之前向 MySQL 提出的问题数量
cursor.execute("""
SELECT VARIABLE_VALUE
FROM performance_schema.session_status
WHERE VARIABLE_NAME = 'Questions'""")
tmp = cursor.fetchone()
questions_before = int(tmp[0])
# 执行查询
cursor.executemany(sql, params)
print("行数: {0}".format(
cursor.rowcount))
print("最后一条语句: {0}".format(
cursor.statement))
# 获取会话之后向 MySQL 提出的问题数量
cursor.execute("""
SELECT VARIABLE_VALUE
FROM performance_schema.session_status
WHERE VARIABLE_NAME = 'Questions'""")
tmp = cursor.fetchone()
questions_after = int(tmp[0])
print("问题数量差异: {0}".format(
questions_after-questions_before
))
db.rollback()
cursor.close()
db.close()
清单 4-3
使用 executemany() 更新多行
```

首先，定义了模板。在这种情况下，使用了命名参数，以便可以使用参数字典的序列。这使得代码更冗长，但也更易于阅读和理解。

然后调用 `executemany()` 方法，并打印修改的行数。在此例中，更新了三行。在 `executemany()` 调用前后，从 `performance_schema.session_status` 表中获取连接提出的问题数量。这用于显示在 `executemany()` 调用期间向 MySQL 服务器发送了多少查询。游标的 `rowcount` 和 `statement` 属性用于获取有关 `executemany()` 调用的一些信息。正是由于使用了 `statement` 属性，在创建连接时才设置了 `use_pure = True`；当使用 C 扩展时，除了扩展插入外，使用 `executemany()` 执行查询时不支持 `statement` 属性。

### 提示

在 MySQL Server 5.6 及更早版本中，将 `performance_schema.session_status` 表更改为 `information_schema.session_status` 表。

最后，事务被回滚，以使 `city` 表恢复到示例开始前的状态。这样做只是为了所有示例都使用相同的已知数据状态；此外，这意味着你可以重新执行示例并获得相同的结果。事务将在本章后面的“事务”部分讨论。程序的输出是：

```
行数: 3
最后一条语句: UPDATE world.city
SET Population = 5000000
WHERE Name = 'Wuhan'
AND CountryCode = 'CHN'
AND District = 'Hubei'
问题数量差异: 4
```

输出显示 `executemany()` 更新了三行（然后稍后回滚），最后执行的语句更新了武汉市的人口。前后问题数量的差异是 4：三个用于三条更新语句，一个用于查询提出的问题数量。

如所示，`executemany()` 通过调用 `execute()` 方法逐个执行查询。因此，与在应用程序本身中循环查询相比，没有性能优势。不过，有一个例外：`INSERT` 语句。



### 扩展插入

MySQL 支持一种称为*扩展插入*的特性。通常，向表中插入多行时，会通过一系列 `INSERT` 语句来完成：

```
CREATE TEMPORARY TABLE world.t1 (
id int unsigned NOT NULL,
val varchar(10),
PRIMARY KEY (id)
);
INSERT INTO world.t1 VALUES (1, 'abc');
INSERT INTO world.t1 VALUES (2, 'def');
INSERT INTO world.t1 VALUES (3, 'ghi');
SELECT * FROM world.t1;
+----+------+
| id | val  |
+----+------+
|  1 | abc  |
|  2 | def  |
|  3 | ghi  |
+----+------+
```

这可以转换为一条使用扩展插入的单一语句：

```
DELETE FROM world.t1;
INSERT INTO world.t1
VALUES (1, 'abc'),
(2, 'def'),
(3, 'ghi');
SELECT * FROM world.t1;
+----+------+
| id | val  |
+----+------+
|  1 | abc  |
|  2 | def  |
|  3 | ghi  |
+----+------+
```

与单条插入相比，扩展插入可以极大地提升批量插入的性能，尤其是在启用了自动提交的情况下（更多关于自动提交的内容，请参见“事务”章节）。

MySQL Connector/Python 通过使用 `executemany()` 方法，内置了对生成扩展 INSERT 语句的支持。当检测到模板匹配一条 INSERT 语句时，会生成一条插入所有所需行的单一语句。清单 4-4 展示了一个向 `world.t1` 临时表中插入三行的示例。

```
import mysql.connector
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini"
)
cursor = db.cursor()
# 为此示例创建一个临时表
cursor.execute("""
CREATE TEMPORARY TABLE world.t1 (
id int unsigned NOT NULL,
val varchar(10),
PRIMARY KEY (id)
)""")
# 定义查询模板以及要随其提交的参数
sql = """
INSERT INTO world.t1 VALUES (%s, %s)"""
params = (
(1, "abc"),
(2, "def"),
(3, "ghi")
)
# 获取会话之前向 MySQL 发起的查询次数
cursor.execute("""
SELECT VARIABLE_VALUE
FROM performance_schema.session_status
WHERE VARIABLE_NAME = 'Questions'""")
tmp = cursor.fetchone()
questions_before = int(tmp[0])
# 执行查询
cursor.executemany(sql, params)
print("行数 = {0}".format(
cursor.rowcount))
print("最后一条语句: {0}".format(
cursor.statement
))
# 获取会话之前向 MySQL 发起的查询次数
cursor.execute("""
SELECT VARIABLE_VALUE
FROM performance_schema.session_status
WHERE VARIABLE_NAME = 'Questions'""")
tmp = cursor.fetchone()
questions_after = int(tmp[0])
print("查询次数的差值: {0}".format(
questions_after-questions_before
))
cursor.close()
db.close()
清单 4-4
使用 executemany() 插入多行
```

该示例与上一个示例基本相同，区别在于它是一条 `INSERT` 语句，并且创建了一个临时表来存放待插入的数据。此次的输出为：

```
行数 = 3
最后一条语句: INSERT INTO world.t1 VALUES (1, 'abc'),(2, 'def'),(3, 'ghi')
查询次数的差值: 2
```

行数仍然是 3，但现在最后一条语句包含了所有三行数据：三条 `INSERT` 语句已被重写为一条插入所有三行数据的单一语句。这一点也反映在查询次数上，比 `UPDATE` 示例少了两次。

至此，关于多查询的讨论暂告一段落。在“事务”章节中还会有一些简短的补充讨论。现在，我们来探讨游标的其他一些特性；首先是缓冲结果。

## 缓冲结果

游标的一个特殊特性是，可以让 MySQL Connector/Python 在查询后自动获取结果集并进行缓冲，以便后续使用。缓冲结果可以尽快释放 MySQL 服务器的资源，但同时也给应用程序增加了额外的要求。这使得缓冲在处理小型结果集时最为有用。缓冲游标可以与 `dictionary` 或 `named_tuple` 选项结合使用。

与非缓冲游标相比，缓冲游标的一个优势是，即使它们都包含结果集，也可以让同一连接上的两个游标同时处于活动状态。对于非缓冲游标，如果在获取所有行之前尝试通过同一连接执行查询，将会引发异常。由于缓冲游标会自动获取行，并使获取方法从缓冲区读取数据，因此就 MySQL 服务器而言，该连接可以再次被自由使用。

此特性可能派上用场的两个示例包括：

*   执行两个或多个 `SELECT` 语句，并且需要并行处理返回的行。通常，使用 `JOIN` 将这些查询重写为单个查询会更好，但偶尔也会有理由使用更多但更简单的查询。

*   从一个查询中读取行，然后在另一个查询中使用这些行。同样，合并查询可能更好，但例如，如果读取一行是为了更新它，而业务逻辑在数据库中不可用，那么使用两个游标可能会很有用。



### 注意

缓冲机制允许在处理结果集之前，在同一游标中执行新查询。但这会导致旧结果集被丢弃。

清单 4-5 展示了一个同时启用缓冲和字典转换的示例。这里有两个游标：`cursor1` 读取澳大利亚城市数据，`cursor2` 将人口数量增加 10% 来更新数据。此处的业务逻辑非常简单，最好能在一个查询中完成，但类似的方法也可用于更新行逻辑更复杂的情况。

```
import mysql.connector
from math import ceil
# 将在 cursor2 中使用的 SQL UPDATE 语句
SQL_UPDATE = """
UPDATE world.city
SET Population = %(new_population)s
WHERE ID = %(city_id)s"""
# 将人口增加 10% 的函数
def new_population(old_population):
return int(ceil(old_population * 1.10))
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini")
# 实例化游标
cursor1 = db.cursor(
buffered=True, dictionary=True)
cursor2 = db.cursor()
# 执行查询以获取澳大利亚城市
cursor1.execute(
"""SELECT ID, Population
FROM world.city
WHERE CountryCode = %s""",
params=("AUS",)
)
city = cursor1.fetchone()
while (city):
old_pop = city["Population"]
new_pop = new_population(old_pop)
print("ID, 旧值 => 新值: "
+ "{0}, {1} => {2}".format(
city["ID"], old_pop, new_pop
))
cursor2.execute(
SQL_UPDATE,
params={
"city_id": city["ID"],
"new_population": new_pop
}
)
print("语句: {0}".format(
cursor2.statement))
city = cursor1.fetchone()
db.rollback()
cursor1.close()
cursor2.close()
db.close()
清单 4-5
使用缓冲游标更新行
```

首先，定义了更新人口的逻辑。这里是一个简单的函数，它将参数增加 10%，然后将结果向上取整到最接近的整数。

定义了两个游标。`cursor1` 读取将要被更新的行，因此它必须是一个缓冲游标。在此例中，还决定将返回的行作为字典返回。`cursor2` 在读取 `cursor1` 的行时执行更新操作。在此示例中，`cursor2` 是缓冲游标还是非缓冲游标并不重要，因为它不返回任何行。

在执行 `SELECT` 查询以查找澳大利亚城市的 ID 和现有人口后，会遍历这些城市。对于每个城市，计算新人口并执行 `UPDATE` 语句。城市 ID、更新前后的人口以及 `UPDATE` 语句都会作为输出打印。前三个城市的输出如下：

```
ID, 旧值 => 新值: 130, 3276207 => 3603828
语句: UPDATE world.city
SET Population = 3603828
WHERE ID = 130
ID, 旧值 => 新值: 131, 2865329 => 3151862
语句: UPDATE world.city
SET Population = 3151862
WHERE ID = 131
ID, 旧值 => 新值: 132, 1291117 => 1420229
语句: UPDATE world.city
SET Population = 1420229
WHERE ID = 132
...
```

### 警告

两个游标的查询必须在同一个事务中执行（默认情况下如此），以确保结果正确。否则，另一个连接可能会在 `SELECT` 和 `UPDATE` 之间更新人口。但是，只要事务处于活动状态，这些行就会被锁定，因此要注意循环执行时间不要过长，否则可能导致其他查询超时或发生死锁。

最后一个要讨论的游标特定功能是对存储过程的支持。

## 存储过程

存储过程具有一些特性，这意味着在某些用例中必须区别对待它们。具体来说，它们可以通过参数列表返回值，并且调用存储过程的单个查询可以返回多个结果集。在底层，连接的 `cmd_query_iter()` 方法与每个结果集的一个内部缓冲游标一起使用。

### 警告

由于使用缓冲游标来处理存储过程的结果集，应用程序端的内存使用量可能高于预期。如果返回的结果集很大，请谨慎使用存储过程支持。

可用于执行存储过程的游标方法有：

*   `callproc()`：这是用于执行存储过程的方法。返回值是一个包含传递给过程的参数的元组。

*   `stored_results()`：此方法是一个生成器，用于遍历由 `callproc()` 调用的存储过程返回的结果集。

理解这两个过程如何工作的最简单方法是看一个示例。为此，将使用清单 4-6 中的 `min_max_cities()` 过程。

```
DELIMITER $$
CREATE PROCEDURE world.min_max_cities(
IN in_country char(3),
INOUT inout_min int,
OUT out_max int
)
SQL SECURITY INVOKER
BEGIN
SELECT MIN(Population),
MAX(Population)
INTO inout_min, out_max
FROM world.city
WHERE CountryCode = in_country
AND Population >= inout_min;
SELECT *
FROM world.city
WHERE CountryCode = in_country
AND Population >= inout_min
ORDER BY Population ASC
LIMIT 3;
SELECT *
FROM world.city
WHERE CountryCode = in_country
AND Population >= inout_min
ORDER BY Population DESC
LIMIT 3;
END$$
DELIMITER ;
清单 4-6
min_max_cities() 过程
```

该过程查找给定国家/地区城市的最小和最大人口，其中城市人口必须至少达到一定数量。然后选择满足最低人口要求的三个城市的所有数据，最后选择人口最多的三个城市的相同数据。该过程接受三个参数：

*   `in_country`：用于过滤城市的国家/地区代码。此参数在过程内部是只读的。

*   `inout_min`：输入时，它是城市必须拥有的最低人口。输出时，它是满足要求的城市的最低人口。

*   `out_max`：输出时，它包含拥有至少 `inout_min` 居民的人口最多的城市的人口。输入值被丢弃。

总的来说，此过程使用了 MySQL Connector/Python 游标中存储过程实现的所有功能。该过程的安装方式与安装 `world` 示例数据库类似：

```
shell$ mysql --user=pyuser --password \
--host=127.0.0.1 --port=3306 \
--execute="SOURCE listing_4_6.sql"
```

该命令假设 `mysql` 命令行客户端位于执行搜索路径中，并且包含过程定义的文件 `listing_4_6.sql` 位于当前工作目录中。在 Windows 上，可以使用相同的命令，但所有参数必须位于同一行。在 `mysql` 命令行客户端中使用该过程的示例见清单 4-7。



```
mysql> SET @MIN = 500000;
Query OK, 0 rows affected (0.00 sec)
mysql> CALL world.min_max_cities('AUS', @MIN, @MAX);
+-----+----------+-------------+-----------------+------------+
| ID  | Name     | CountryCode | District        | Population |
+-----+----------+-------------+-----------------+------------+
| 134 | Adelaide | AUS         | South Australia |     978100 |
| 133 | Perth    | AUS         | West Australia  |    1096829 |
| 132 | Brisbane | AUS         | Queensland      |    1291117 |
+-----+----------+-------------+-----------------+------------+
3 rows in set (0.01 sec)
+-----+-----------+-------------+-----------------+-----------+
| ID  | Name      | CountryCode | District        |Population |
+-----+-----------+-------------+-----------------+-----------+
| 130 | Sydney    | AUS         | New South Wales |   3276207 |
| 131 | Melbourne | AUS         | Victoria        |   2865329 |
| 132 | Brisbane  | AUS         | Queensland      |   1291117 |
+-----+-----------+-------------+-----------------+-----------+
3 rows in set (0.01 sec)
Query OK, 0 rows affected (0.02 sec)
mysql> SELECT @MIN, @MAX;
+--------+---------+
| @MIN   | @MAX    |
+--------+---------+
| 978100 | 3276207 |
+--------+---------+
1 row in set (0.00 sec)
清单 4-7
使用 world.min_max_cities 存储过程
```

清单 4-8 展示了相应的 Python 程序，该程序使用 `callproc()` 方法调用存储过程，然后使用 `stored_results()` 方法读取结果集。

```
import mysql.connector
# 格式化字符串
FMT_QUERY = "查询 {0}:\n" + "-"*8
FMT_HEADER = "{0:18s}   {1:3s}"
FMT_ROW = "{0:18s}   {1:4.1f}"
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini")
cursor = db.cursor()
# 执行存储过程
return_args = cursor.callproc(
"world.min_max_cities",
("AUS", 500000, None)
)
# 打印返回的参数
print("""国家 ..........: {0}
最小人口数 ...: {1:8d}
最大人口数 ...: {2:8d}
""".format(*return_args))
# 遍历结果集并打印
# 城市及其人口数
# 将行转换为字典，以避免
# 按序号位置引用列。
count = 0
for result in cursor. stored_results() :
count = count + 1;
print(FMT_QUERY.format(count))
if (result.with_rows):
# 这是一个 SELECT 语句
# 因为它有列定义。
# 打印结果。
print(FMT_HEADER.format("城市", "人口"))
city = result.fetchone()
while (city):
city_dict = dict(
zip(result.column_names, city))
print(FMT_ROW.format(
city_dict["Name"],
city_dict["Population"]/1000000
))
city = result.fetchone()
print("")
cursor.close()
db.close()
清单 4-8
使用游标存储过程方法
```

建立连接并设置好用于打印输出的格式化字符串后，使用 `callproc()` 方法调用存储过程。`args` 参数（第二个参数）必须为存储过程接受的每个参数包含一个元素，即使某些参数仅用作输出参数。返回值是一个元组，其中每个元素对应传递给存储过程的一个参数。对于仅发送给存储过程的参数，返回元组中使用原始值。

### 提示

默认情况下，返回的参数将保留存储过程中定义的数据类型（除非游标设置了 `raw=True`，在这种情况下它们会以 `arraybytes` 形式返回）。不过，也可以显式指定 MySQL 数据类型，例如 `(0, 'CHAR')`。有关可用类型，请参阅 [`https://dev.mysql.com/doc/refman/en/cast-functions.html`](https://dev.mysql.com/doc/refman/en/cast-functions.html)。

程序的最后部分遍历 `stored_results()` 返回的结果。该循环与之前用于其他多结果集方法的方式类似。输出如下所示：

```
Country ..........: AUS
Min Population ...:   978100
Max Population ...:  3276207
Query 1:

City                  Pop
Adelaide              1.0
Perth                 1.1
Brisbane              1.3
Query 2:

City                  Pop
Sydney                3.3
Melbourne             2.9
Brisbane              1.3
```

有了存储过程，只剩下一种查询类型需要讨论：加载以逗号分隔值（CSV）存储的数据。

## 使用 CSV 文件加载数据

在系统之间传输数据的一种流行方式是使用逗号分隔值（CSV）文件。这是一种标准的数据存储方式，从电子表格导出到数据库备份，都得到了广泛支持。加载存储在 CSV 文件中的数据也是一种相对高效的批量加载数据方式。

### 注意

尽管 CSV 中的 C 表示数据是以逗号分隔的，但通常也会使用制表符、空格、分号或其他字符作为分隔符。实际上，MySQL 默认使用制表符作为分隔符。

MySQL 用于加载数据的语句是 `LOAD DATA INFILE` 命令。MySQL Connector/Python 本身并不原生支持此命令，但仍有一些特殊注意事项。使用 `LOAD DATA INFILE` 主要有两种方式：加载位于 MySQL 服务器所在主机上的文件，或者从应用程序端加载文件。无论哪种情况，该语句都像其他任何单条语句一样，使用连接的 `cmd_query()` 方法或游标的 `execute()` 方法来执行。

### 加载服务器端文件

加载位于 MySQL 服务器所在主机上的文件，是在执行不带任何修饰符的 `LOAD DATA INFILE` 时使用的方法。主要需要注意的事项是：MySQL 用户必须拥有 `FILE` 权限，并且 CSV 文件不能位于任意位置。

对于 MySQL 服务器，`LOAD DATA INFILE` 允许读取文件的路径受 `secure_file_priv` 选项（[`https://dev.mysql.com/doc/refman/en/server-system-variables.html#sysvar_secure_file_priv`](https://dev.mysql.com/doc/refman/en/server-system-variables.html#sysvar_secure_file_priv)）的限制。只能使用 `secure_file_priv` 指定的路径或其子路径。`secure_file_priv` 选项还指定了 `SELECT … INTO OUTFILE` 语句可以将数据导出到何处。例如，可以通过以下查询找到 `secure_file_priv` 的当前值：

```
mysql> SELECT @@global.secure_file_priv;
+---------------------------+
| @@global.secure_file_priv |
+---------------------------+
| C:\MySQL\Files\           |
+---------------------------+
1 row in set (0.00 sec)
```

在较新的 MySQL 服务器版本中，`secure_file_priv` 默认为 `NULL`，这会禁用导入和导出，除非使用原生包在 Linux 上安装（此时默认为 `/var/lib/mysql-files`）或使用 MySQL Installer 在 Windows 上安装（此时默认为 `C:\ProgramData\MySQL\MySQL Server 8.0\Uploads\` 或类似路径）。

`secure_file_priv` 选项只能通过更新 MySQL 配置文件（在 Windows 上通常为 `my.ini`，在其他平台上为 `my.cnf`）来更改。例如：

```
[mysqld]
secure_file_priv = C:\MySQL\Files
```

更新 MySQL 配置文件后，需要重启 MySQL 服务器才能使更改生效。此时，就可以使用 `LOAD DATA INFILE` 命令加载数据了。在讨论加载数据的示例之前，我们先来看看从 MySQL 服务器端加载文件的替代方案：加载应用程序本地的文件。



### 加载应用端文件

当在命令中添加 `LOCAL` 关键字时，将使用本地版本：`LOAD DATA LOCAL INFILE`。在 MySQL 服务器端，选项 `local_infile`（[`https://dev.mysql.com/doc/refman/en/server-system-variables.html#sysvar_local_infile`](https://dev.mysql.com/doc/refman/en/server-system-variables.html#sysvar_local_infile)）指定是否允许此功能。在 MySQL Server 5.7 及更早版本中，该功能默认启用；在 8.0 及更高版本中，默认禁用。

在 MySQL Connector/Python 中，选项 `allow_local_infile` 指定是否允许加载本地文件。在所有最新的 MySQL Connector/Python 版本中，`allow_local_infile` 默认启用。该选项在创建连接时或通过连接的 `config()` 方法设置。

### 提示

从安全角度来看，最好禁用从应用端读取数据文件的支持。也就是说，除非确实需要此功能，否则建议在 MySQL 服务器端设置 `local_infile = 0`（MySQL Server 8.0 及更高版本中的默认设置），并在 MySQL Connector/Python 程序中设置 `allow_local_infile = False`。允许读取本地文件的一个潜在问题是，Web 应用程序中的漏洞最终可能允许用户检索应用程序可读取的任何文件。有关加载本地文件的安全影响的更多信息，请参阅 [`https://dev.mysql.com/doc/refman/en/load-data-local.html`](https://dev.mysql.com/doc/refman/en/load-data-local.html)。

本节其余部分将通过一个示例进行讲解，主要关注本地变体，但也会附带一些关于如何将其转换为服务器端情况的说明。

### 加载数据示例

`LOAD DATA INFILE` 语句功能非常强大，因为它可以处理不同的分隔符、引用样式、行尾等。对该语句的完整指南超出了本书的范围，但值得看一个示例。代码清单将使用应用端变体；然而，服务器端非常相似，将文件从服务器端加载作为练习留给读者。

### 提示

有关 `LOAD DATA INFILE` 的完整文档，请参阅 [`https://dev.mysql.com/doc/refman/en/load-data.html`](https://dev.mysql.com/doc/refman/en/load-data.html)。

该示例将加载文件 `testdata.txt`，该文件位于 Python 程序执行的同一目录中。数据将被加载到 `world.loadtest` 表中。文件内容如下：

```
# ID, Value
1,"abcdef..."
2,"MySQL Connector/Python is fun"
3,"Smileys require utf8mb4"
```

`4,` ![../images/463459_1_En_4_Chapter/463459_1_En_4_Figa_HTML.gif](img/463459_1_En_4_Figa_HTML.gif)

最后一个值是海豚表情符号（U+1F42C）。由于海豚是需要在 UTF-8 中占用四个字节（0xF09F90AC）的表情符号之一，因此必须在 MySQL 中使用 `utf8mb4` 字符集（MySQL 8.0 及更高版本中的默认设置）。`world.loadtest` 表可以使用以下语句创建：

```
CREATE TABLE world.loadtest (
id int unsigned NOT NULL PRIMARY KEY,
val varchar(30)
) DEFAULT CHARACTER SET=utf8mb4;
```

由于这是加载本地文件，因此必须在 MySQL 服务器中启用 `local_infile` 选项。这可以通过以下语句完成：

```
mysql> SET GLOBAL local_infile = ON;
Query OK, 0 rows affected (0.00 sec)
```

这无需重启 MySQL 即可启用该设置；但是，它不会持久化更改。

准备好数据、表和服务器端设置后，可以使用清单 4-9 中的程序将数据加载到表中。示例中使用的文件结尾假定为 Unix 换行符。如果使用 Windows 换行符，则必须将 `LOAD DATA LOCAL INFILE` 语句中的 `LINES TERMINATED BY` 参数从 `\n` 更改为 `\r\n` 或 `\r`（取决于写入文件的应用程序）。

```
import mysql.connector
FMT_HEADER = "{0:2s}   {1:30s}   {2:8s}"
FMT_ROW = "{0:2d}   {1:30s}   ({2:8s})"
# Create connection to MySQL
db = mysql.connector.connect(
option_files="my.ini",
allow_local_infile=True
)
cursor = db.cursor(dictionary=True)
# Clear the table of any existing rows
cursor.execute("DELETE FROM world.loadtest")
# Define the statement and execute it.
sql = """
LOAD DATA LOCAL INFILE 'testdata.txt'
INTO TABLE world.loadtest
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES"""
cursor.execute(sql)
print(
"Number of rows inserted: {0}".format(
cursor.rowcount
))
print("")
sql = """
SELECT id, val, LEFT(HEX(val), 8) AS hex
FROM world.loadtest
ORDER BY id"""
cursor.execute(sql)
if (cursor.with_rows):
# Print the rows found
print(
FMT_HEADER.format(
"ID", "Value", "Hex"
)
)
row = cursor.fetchone()
while (row):
print(
FMT_ROW.format(
row["id"],
row["val"],
row["hex"]
)
)
row = cursor.fetchone()
# Commit the transaction
db.commit()
cursor.close()
db.close()
清单 4-9
使用 LOAD DATA LOCAL INFILE 加载数据
```

创建连接时，`allow_local_infile` 选项被显式设置为 `True`。这看起来可能没有必要；然而，它表明了加载本地文件并将内容插入表的明确意图。请注意，MySQL 客户端程序（如 `mysql` 命令行客户端）在 MySQL Server 8.0 中默认禁用了与 `allow_local_infile` 对应的选项。包括 MySQL Connector/Python 在内的连接器将来可能会做出同样的更改，因此显式启用 `allow_local_infile` 将使未来的升级更容易。

创建连接和游标后，首先要做的是删除 `world.loadtest` 表中的所有现有数据。这样做是为了防止程序多次运行；`DELETE` 语句确保在加载数据之前表始终为空。

然后使用 `LOAD DATA LOCAL INFILE` 语句加载数据。要使用的确切参数取决于正在加载的 CSV 文件。建议始终指定文件的字符集，以便正确读取数据。

### 提示

始终指定数据保存时使用的字符集，以便 MySQL 能够正确解释数据。

数据加载后，使用 `cursor.rowcount` 属性打印插入的行数，然后选择并打印表的内容。请注意，并非所有终端程序都能打印海豚表情符号，因此它可能看起来像一个问号、其他占位符字符，甚至根本没有字符。这就是为什么该值的前四个字节也以十六进制表示法打印出来的原因，这样就可以验证该值是否正确。输出如下所示：

```
Number of rows inserted: 4
ID   Value                            Hex
1   abcdef...                        (61626364)
2   MySQL Connector/Python is fun    (4D795351)
3   Smileys require utf8mb4          (536D696C)
4   ?                                (F09F90AC)
```

如果你想尝试服务器端变体，则需要确保用户具有 `FILE` 权限：

```
mysql> GRANT FILE ON *.* TO pyuser@localhost;
Query OK, 0 rows affected (0.40 sec)
```

另一方面，你不再需要启用 `allow_local_infile` 选项。此外，你必须删除 `LOAD DATA INFILE` 语句中的 `LOCAL` 关键字，并将路径更改为指向服务器端文件的位置，例如：

```
LOAD DATA INFILE 'C:/MySQL/Files/testdata.txt'
INTO TABLE world.loadtest
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES
```

至此，我们结束了各种执行查询的非平凡方式的介绍。接下来是时候看看连接属性了。



## 连接属性

有多个属性可提供连接状态或执行查询时的行为信息。这些属性涵盖从为查询设置默认数据库（模式）和字符集，到是否存在待消费行的信息（如前一章所述）。这些属性是连接对象的一部分，汇总于表 4-1。

表 4-1

连接属性

| 属性 | 类型 | 数据类型 | 描述 |
| --- | --- | --- | --- |
| `autocommit` | `RW` | 布尔型 | 连接是否启用了自动提交模式。使用该属性会导致在 MySQL 服务器上执行 `SELECT @@session.autocommit` 查询。 |
| `can_consume_results` | `RO` | 布尔型 | 如果在获取前一行结果之前执行了新查询，结果是否自动被消费。对应的连接配置选项是 `consume_results`。 |
| `charset` | `RO` | 字符串 | 连接使用的字符集。使用 `set_charset_collation()` 方法更改所使用的字符集和/或排序规则。 |
| `collation` | `RO` | 字符串 | 连接使用的排序规则。使用 `set_charset_collation()` 方法更改所使用的字符集和/或排序规则。 |
| `connection_id` | `RO` | 整型 | MySQL 服务器分配给连接的连接 ID。该属性在第 2 章中用于验证连接是否已创建。 |
| `database` | `RW` | 字符串 | 连接的当前默认数据库（模式），如果未设置默认数据库则为 `None`。引用该属性会在服务器上执行 `SELECT DATABASE()`。设置该属性会执行 `USE` 语句。或者，可以使用 `cmd_init_db()` 方法更改默认数据库。 |
| `get_warnings` | `RW` | 布尔型 | 使用游标时是否自动检索警告。 |
| `in_transaction` | `RO` | 布尔型 | 连接当前是否处于事务中。 |
| `python_charset` | `RO` | 字符串 | MySQL 字符集对应的 Python 等效字符集。两者的区别在于，`utf8mb4` 和 `binary` 字符集在 Python 中会作为 `utf8` 返回。 |
| `raise_on_warnings` | `RW` | 布尔型 | 使用游标时，是否将警告转换为异常。当该值更改时，`get_warnings` 的值会自动设置为与 `raise_on_warnings` 相同的值。 |
| `server_host` | `RO` | 字符串 | 用于连接 MySQL 服务器的主机名。对应的连接配置选项是 `host`。 |
| `server_port` | `RO` | 整型 | 用于连接 MySQL 服务器的 TCP/IP 端口。对应的连接配置选项是 `port`。 |
| `sql_mode` | `RW` | 字符串 | 当前使用的 SQL 模式。读取该属性会执行以下查询：`SELECT @@session.sql_mode`。设置 SQL 模式会执行一条 `SET` 语句。建议使用 `SQLMode` 常量类中的模式列表来指定新的 SQL 模式。返回的值是一个用逗号分隔各值的字符串。 |
| `time_zone` | `RW` | 字符串 | 连接使用的时区。这会影响时间戳数据类型返回的值。读取该属性会执行查询 `SELECT @@session.` `time_zone`。分配新的时区会执行一条 `SET` 语句。 |
| `unix_socket` | `RO` | 字符串 | 用于连接 MySQL 服务器的 Unix 套接字路径。 |
| `unread_result` | `RW` | 布尔型 | 是否存在需要从上一次查询中读取的行。**警告：** 不要设置此属性。写支持仅针对游标。 |
| `user` | `RO` | 字符串 | 当前用于连接的用户。可以使用连接的 `cmd_change_user()` 方法来更改用户、默认模式和字符集。 |

`类型`列指定该属性是只读（RO）还是可读写（RW）。某些只读选项有专门的方法来更改其值；如果是这种情况，该方法会在描述中提及。例如，与字符集和排序规则相关的属性可以通过 `set_charset_collation()` 方法更新，如第 2 章所示。除了 `connection_id`、`in_transaction`、`python_charset` 和 `unread_result` 这些属性外，其他属性都可以在创建配置时设置。配置选项的名称与属性名称相同，除非在描述中另有说明。

以下各节将包含一些属性的示例。首先，将讨论事务，包括 `autocommit` 和 `in_transaction` 属性之间的关系。后续章节将讨论指定默认数据库和使用时区。

## 事务

事务是使用数据库时一个非常重要的概念。事务将多个查询分组在一起，并确保它们要么全部提交，要么全部回滚。它们还允许隔离，例如，一个事务所做的更改在提交之前，其他事务将无法看到这些更改。

### 事务 – 什么是 ACID？

ACID 代表原子性（Atomicity）、一致性（Consistency）、隔离性（Isolation）和持久性（Durability）。这可能是数据库理论中最重要的概念之一，它定义了数据库系统为了在事务处理中被认为是可靠的所必须表现出的行为。

**原子性**意味着对于包含多个命令的事务，数据库必须允许基于“全有或全无”原则进行数据修改。也就是说，每个事务都是原子的。如果一个命令失败，整个事务就会失败，并且事务中到该点为止的所有更改都将被丢弃。这对于在高度事务性环境中运行的系统（例如金融市场）尤其重要。试想一下资金转账的后果。通常，从一个账户扣款并向另一个账户存款涉及多个步骤。如果事务在扣款步骤之后失败，并且没有将资金存回第一个账户，那么该账户的所有者将会非常愤怒。在这种情况下，从扣款到存款的整个事务必须成功，否则整个事务都不应执行。

**一致性**意味着只有有效的数据才会被存储在数据库中。也就是说，如果事务中的某个命令违反了某条一致性规则，则整个事务将被丢弃，数据将恢复到事务开始之前的状态。相反，如果事务成功完成，它将以一种遵守数据库一致性规则的方式更改数据。

**隔离性**意味着同时执行的多个事务不会相互干扰。这正是并发性的真正挑战所在。数据库系统必须处理事务不能违反另一个事务正在使用的数据（修改、删除等）的情况。处理这种情况的方法有很多。大多数系统使用一种称为锁定的机制，该机制可以防止数据在第一个事务完成之前被另一个事务使用。尽管隔离性并不规定哪个事务先执行，但它确实确保它们不会相互干扰。

**持久性**意味着不会有事务导致数据丢失，并且事务期间创建或更改的任何数据也不会丢失。持久性通常由强大的备份和恢复维护功能提供。一些数据库系统使用日志记录来确保任何未提交的数据在重启后都能恢复。^(⁴)

有两个与事务相关的连接属性。`autocommit` 选项指定事务是否自动提交；`in_transaction` 属性反映连接是否处于事务中间。



### 注意

MySQL 有两个事务性存储引擎：`InnoDB`（MySQL 服务器的默认引擎）和 `NDBCluster`（包含在 MySQL 集群产品中）。

`autocommit` 选项的效果可以通过清单 4-10 中的示例看出，该示例在 `autocommit` 属性先禁用后启用的情况下，检查了 `in_transaction` 属性的值。

```
import mysql.connector
# Create connection to MySQL
db = mysql.connector.connect(
option_files="my.ini")
cursor = db.cursor()
# Initialize the stages (ordered)
stages = [
"Initial",
"After CREATE TABLE",
"After INSERT",
"After commit()",
"After SELECT",
]
# Initialize dictionary with one list
# per stage to keep track of whether
# db.in_transaction is True or False
# at each stage.
in_trx = {stage: [] for stage in stages}
for autocommit in [False, True]:
db.autocommit = autocommit;
in_trx["Initial"].insert(
autocommit, db.in_transaction)
# Create a test table
cursor.execute("""
CREATE TABLE world.t1 (
id int unsigned NOT NULL PRIMARY KEY,
val varchar(10)
)"""
)
in_trx["After CREATE TABLE"].insert(
autocommit, db.in_transaction)
# Insert a row
cursor.execute("""
INSERT INTO world.t1
VALUES (1, 'abc')"""
)
in_trx["After INSERT"].insert(
autocommit, db.in_transaction)
# Commit the transaction
db.commit()
in_trx["After commit()"].insert(
autocommit, db.in_transaction)
# Select the row
cursor.execute("SELECT * FROM world.t1")
cursor.fetchall()
in_trx["After SELECT"].insert(
autocommit, db.in_transaction)
# Commit the transaction
db.commit()
# Drop the test table
cursor.execute("DROP TABLE world.t1")
cursor.close()
db.close()
fmt = "{0:18s}   {1:⁸s}   {2:⁷s}"
print("{0:18s}   {1:¹⁸s}".format(
"", "in_transaction"))
print(fmt.format(
"Stage", "Disabled", "Enabled"))
print("-"*39)
for stage in stages:
print(fmt.format(
stage,
"True" if in_trx[stage][0] else "False",
"True" if in_trx[stage][1] else "False",
))
清单 4-10
autocommit 属性的效果
```

该示例的主体部分是一个循环，其中 `autocommit` 属性先被禁用（默认值），然后被启用。在循环中，执行了一系列语句：

1.  创建一个测试表。
2.  向测试表中插入一行数据。
3.  调用 `commit()` 方法。
4.  从测试表中查询该行数据。
5.  调用 `commit()` 方法。
6.  删除测试表。

`in_transaction` 的值在第一步之前以及前四步之后分别被捕获。程序的输出如下：

```
in_transaction
Stage                Disabled   Enabled

Initial               False       False
After CREATE TABLE    False       False
After INSERT           True       False
After commit()        False       False
After SELECT           True       False
```

在两次迭代中，`in_transaction` 的初始值都是 `False`。创建表后该值仍为 `False`；这是因为 MySQL 不支持在事务内部进行模式更改。在 `INSERT` 和 `SELECT` 语句之后，情况变得更有趣。当 `autocommit = False` 时，`in_transaction` 为 `True`，直到调用 `commit()`。当 `autocommit` 启用时，语句执行完毕后，永远不会存在正在进行的事务。

在编写使用 MySQL 进行数据存储的应用程序时，了解这种行为的差异非常重要。如果禁用了 `autocommit`，则必须在操作完成后确保提交或回滚事务。否则，更改将不会对其他连接可见，锁会持续阻止其他连接修改这些行，并且所有连接都会产生（可能很大的）开销，因为存储引擎必须跟踪数据的各种版本。如果启用了 `autocommit`，则需要在将多个语句分组时显式启动一个事务，以便它们作为一个原子更改来执行。

### 注意

数据定义语言（DDL）语句（例如 `CREATE TABLE`）在存在正在进行的事务时，总是会执行隐式提交。

即使启用了 `autocommit`，仍然可以使用多语句事务。在这种情况下，需要显式启动一个事务，并在事务完成后提交或回滚该事务。没有对保存点的内置支持（除非使用第 6 章讨论的 X DevAPI）。有三种方法可以控制事务：

*   `start_transaction()`：启动一个事务。仅在启用 `autocommit` 时需要。可以设置是否以一致性快照启动事务、事务隔离级别以及事务是否为只读。这些参数将在后面讨论。
*   `commit()`：提交正在进行的事务。该方法不接受任何参数。
*   `rollback()`：回滚正在进行的事务。与 `commit()` 方法一样，`rollback()` 不接受任何参数。

无论 `autocommit` 设置的值如何，`commit()` 和 `rollback()` 方法的工作方式都相同。`start_transaction()` 方法主要在启用 `autocommit` 时使用；然而，它也可以在禁用 `autocommit` 时使用，以便更好地控制事务的行为。

启动事务时有三个可选参数：

*   `consistent_snapshot`：接受一个布尔值，指定在调用 `start_transaction()` 方法时是否创建一致性快照。默认值为 `False`，这意味着快照（如果事务隔离级别是 `REPEATABLE READ`）将在事务启动后执行第一个查询时创建。启用 `consistent_snapshot` 等同于在 `START TRANSACTION` 语句中使用 `WITH CONSISTENT SNAPSHOT`。一致性快照仅由使用 `InnoDB` 存储引擎的表支持。
*   `isolation_level`：用于事务的事务隔离级别。默认值为 `REPEATABLE READ`。只有 `InnoDB` 表支持设置事务隔离级别。请注意，对于使用 `NDBCluster` 存储引擎的表，指定的隔离级别将被忽略，并且始终使用 `READ COMMITTED` 事务隔离级别。
*   `readonly`：如果已知事务永远不会修改任何数据，则可以将 `readonly` 参数设置为 `True`，以允许 InnoDB 优化该事务。默认值为 `False`。



### 提示

有关事务设置的更多信息，请参见 MySQL 服务器手册中 `SET TRANSACTION` 语句的说明及其中的参考资料：[`https://dev.mysql.com/doc/refman/en/set-transaction.html`](https://dev.mysql.com/doc/refman/en/set-transaction.html)。关于事务隔离级别的详细描述，请参见 [`https://dev.mysql.com/doc/refman/en/innodb-transaction-isolation-levels.html`](https://dev.mysql.com/doc/refman/en/innodb-transaction-isolation-levels.html)。

因此，事务要么通过禁用 `autocommit` 隐式启动，要么通过显式调用 `start_transaction()` 启动。无论哪种情况，事务都通过使用 `commit()` 来持久化更改并使其对其他连接可见，或使用 `rollback()` 来放弃更改来完成。典型事务的流程如图 4-2 所示。

![../images/463459_1_En_4_Chapter/463459_1_En_4_Fig2_HTML.jpg](img/463459_1_En_4_Fig2_HTML.jpg)

图 4-2

典型事务的流程

连接左侧黄色（浅灰色）椭圆中的布尔值，是不同阶段 `in_transaction` 属性的值。事务启动后，使用连接对象或游标（或两者结合）执行一个或多个查询。请注意，事务的状态始终是连接层面的问题，但查询既可以在连接本身中执行，也可以在游标中执行。

使用显式事务的示例见代码清单 4-11。在该示例中，向 `world.city` 表插入一行，然后在事务回滚之前再次查询该行。为了说明隐式提交事务与使用显式事务之间的区别，为连接启用了 `autocommit`，并在 `INSERT` 和 `SELECT` 语句之间检查了 `in_transaction` 属性。

```
import mysql.connector
import pprint
printer = pprint.PrettyPrinter(indent=1)
# 创建两个到 MySQL 的连接
db1 = mysql.connector.connect(
option_files="my.ini",
autocommit=True
)
db2 = mysql.connector.connect(
option_files="my.ini",
autocommit=True
)
cursor1 = db1.cursor(dictionary=True)
cursor2 = db2.cursor(dictionary=True)
# 启动一个事务
db1.start_transaction()
# 插入一行
cursor1.execute("""
INSERT INTO world.city
VALUES (DEFAULT, 'Camelot', 'GBR',
'King Arthur County', 2000)"""
)
print("\nin_transaction = {0}".format(
db1.in_transaction))
id = cursor1.lastrowid
sql = """SELECT *
FROM world.city
WHERE id = {0}""".format(id)
cursor1.execute(sql)
cursor2.execute(sql)
# 获取并打印行
print("\n 连接 1 中的结果集")
print("="*26)
result_set1 = cursor1.fetchall()
printer.pprint(result_set1)
print("\n 连接 2 中的结果集")
print("="*26)
result_set2 = cursor2.fetchall()
printer.pprint(result_set2)
db1.rollback()
cursor1.close()
db1.close()
cursor2.close()
db2.close()
代码清单 4-11
使用显式事务
```

这个程序相当简单。创建了两个连接，然后使用第一个连接将亚瑟王的城堡作为新城市插入。`world.city` 表有一个自增列作为主键，因此第一个值设置为使用默认值（下一个可用 ID）。通过游标的 `lastrowid` 属性（或者如果使用 `cmd_query()` 插入行，则通过 `INSERT` 语句结果字典中的 `insert_id` 元素）检索该 ID，这样就可以再次使用主键检索该行。

在这两条语句之间，检查了 `in_transaction` 属性的值。最后，事务被回滚（插入的行也被再次移除）。第二个连接和游标用于从另一个连接查询同一行。输出类似于以下示例（`ID` 将取决于表中已插入的行数，即使之后被回滚）：

```
连接 1 中的结果集
==========================
[{'CountryCode': 'GBR',
'District': 'King Arthur County',
'ID': 4080,
'Name': 'Camelot',
'Population': 2000}]
连接 2 中的结果集
==========================
[]
```

请注意第二个连接无法看到该行。这是事务如何提供更改隔离性的一个示例。

### 提示

除非有特定要求需要禁用 `autocommit`，否则通常最好启用它。这样做可以更容易地在源代码中看出哪些地方需要多语句事务，对于包含许多单语句事务的应用程序来说可以节省往返次数，并且允许 InnoDB 自动为不使用存储函数的 `SELECT` 语句启用只读优化。

在示例中，表被引用为 `world.city`。也就是说，数据库名称（`world`）和表名称（`city`）都被显式指定了。可以通过设置默认数据库来避免每次都指定数据库名称。如何做到这一点将在接下来讨论。

### 多查询执行与事务

当启用 `autocommit` 时，考虑在一次 `cmd_query_iter()`、`execute()` 或 `executemany()` 调用中执行多条语句的影响非常重要。除非多个 `INSERT` 语句被重写为单个扩展的 `INSERT`，否则每条语句都将在其自己的事务中执行，除非创建了显式事务。考虑到这只是一行代码，这是一个很容易被忽略的事实。

要在单个事务中执行所有查询，请使用连接的 `start_transaction()` 方法显式启动一个事务：

```
import mysql.connector
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini", autocommit=True)
cursor = db.cursor()
queries = [
"""UPDATE world.city
SET Population = Population + 1
WHERE ID = 130""",
"""UPDATE world.country
SET Population = Population + 1
WHERE Code = 'AUS'""",
]
db.start_transaction()
tests = cursor.execute(
";".join(queries), multi=True)
for test in tests:
# 执行某些操作，如果不需要操作则 pass
pass
db.rollback();
cursor.close()
db.close()
```

该示例也包含在本书源代码下载的 `Chapter_04/multi_stmt_transaction.py` 文件中。

## 默认数据库

在许多应用程序中，大部分或全部查询都是针对同一数据库中的表执行的。也可能应用程序可以根据最终用户使用多个数据库名称。一个例子是允许用户写博客的在线应用程序，用户可以指定安装表所在的数据库名称。在这种情况下，能够将数据库名称指定在应用程序的配置部分会很方便，这样所有查询将自动针对配置的数据库执行。



### 注意

在 MySQL 中，*数据库* 和 *模式* 是同义词。

这可以通过设置连接的 `database` 选项来实现，既可以在创建连接时设置，也可以直接操作该属性。使用默认数据库的示例如清单 4-12 所示。

```
import mysql.connector
from mysql.connector import errors
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini",
consume_results=True
)
# 首先，在没有默认数据库的情况下查询 city 表
try:
result = db.cmd_query(
"""SELECT *
FROM city
WHERE id = 130"""
)
except errors.ProgrammingError as err:
print(
"1: 执行查询失败，错误信息：\n   {0}".format(err)
)
else:
print("1: 查询执行成功")
# 然后，在设置了默认数据库的情况下查询 city 表
db.database = "world"
try:
result = db.cmd_query(
"""SELECT *
FROM city
WHERE id = 130"""
)
except errors.ProgrammingError as err:
print(
"2: 执行查询失败，错误信息：\n   {0}".format(err)
)
else:
print("2: 查询执行成功")
db.close()
清单 4-12
使用默认数据库
```

第一个查询在没有配置默认数据库的情况下执行，结果发生了异常。将默认数据库设置为 `world` 后，第二个查询成功执行。执行查询的输出如下：

```
1: 执行查询失败，错误信息：
1046 (3D000): 未选择数据库
2: 查询执行成功
```

### 提示

也可以使用连接的 `cmd_init_db()` 方法来更改默认数据库，例如 `cmd_init_db("world")`。区别在于，设置属性会执行一条 `USE <数据库名>` 语句，而 `cmd_init_db()` 则向 MySQL 服务器发送一条 `COM_INIT_DB` 命令。如果你使用 Performance Schema 监控 MySQL，使用哪种方法会产生差异。`USE` 语句的事件名是 `statement/sql/change_db`，并且语句本身可见；而 `COM_INIT_DB` 命令的事件名是 `statement/com/Init DB`。

至此，关于默认数据库的讨论结束，接下来讨论与连接属性相关的最后一个主题：时区。

## 时区

在当今全球化的世界中，时区是一个重要的概念。通常，我们希望以用户本地时区显示事件的时间，但这对于每个用户来说可能不同。本节将讨论如何在 MySQL Connector/Python 程序中使用时区。

在深入探讨 MySQL Connector/Python 处理时区的具体细节之前，有必要回顾一下 MySQL 服务器是如何处理时区的。MySQL 服务器有两种数据类型用于处理同时包含日期和时间（一天中的时刻）的值：`datetime` 和 `timestamp`。`datetime` 数据类型用于直接存储提供给 MySQL 的日期和时间；也就是说，该值与时区无关，无论时区如何，始终返回相同的值。`timestamp` 数据类型提供了一种更紧凑的存储格式，它始终以 UTC 存储值，并根据会话设置的时区返回该值。在这两种情况下，都不会将自定义时区与存储的值关联起来。这两种数据类型总结在表 4-2 中。

表 4-2

存储日期和一天中时刻的 MySQL 服务器数据类型

| 数据类型 | 时区支持 | 日期范围 | 描述 |
| --- | --- | --- | --- |
| `datetime` | 无 | `1000-01-01` 到 `9999-12-31` | 数据按原样存储。解决时区支持不足的一种变通方法是在存储和读取时显式地将时间与 UTC 进行转换。 |
| `timestamp` | 有限 | `1970-01-01` 到 `2038-01-19` | 日期和时间（不包括小数秒）自 Unix 纪元时间开始以来，存储为一个无符号的四字节整数。该值始终使用会话的时区进行转换并以 UTC 存储。 |

除了 `timestamp` 数据类型有限的时区支持外，还有 `CONVERT_TZ()` 函数（在 MySQL 服务器端；[`https://dev.mysql.com/doc/refman/en/date-and-time-functions.html#function_convert-tz`](https://dev.mysql.com/doc/refman/en/date-and-time-functions.html#function_convert-tz)）。它接受一个 `datetime` 值，并在两个时区之间进行转换。默认情况下，支持显式指定 UTC 偏移量的时区（例如 `+10:00`）。此外，可以填充 `mysql` 数据库中的时区表，以增加对命名时区（例如 `Australia/Sydney`）的支持。命名时区还包含有关夏令时变更的信息。



### 提示

使用 `datetime` 列时，请以 UTC 时区存储数据，并在使用数据时转换为所需时区。通过始终以 UTC 存储值，可以降低因操作系统时区或 MySQL 服务器时区发生变化而引发问题的可能性。

理解时区可能有些困难，因此值得通过一个示例来思考。清单 4-13 展示了一个示例：将相同的值插入到 `datetime` 和 `timestamp` 列中，然后使用不同的时区值重新查询。连接对象的 `time_zone` 属性用于更改时区。

```
import mysql.connector
from datetime import datetime
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini", use_pure=True)
cursor = db.cursor(named_tuple=True)
# 为此示例创建一个临时表
cursor.execute("""
CREATE TEMPORARY TABLE world.t1 (
id int unsigned NOT NULL,
val_datetime datetime,
val_timestamp timestamp,
PRIMARY KEY (id)
)""")
# 将时区设置为 UTC
db.time_zone = "+00:00"
# 插入一个日期时间值：
#    2018-05-06 21:10:12
#    （2018 年 5 月 6 日晚上 9 点 10 分 12 秒）
time = datetime(2018, 5, 6, 21, 10, 12)
# 定义查询模板及其提交参数
sql = """
INSERT INTO world.t1
VALUES (%s, %s, %s)"""
params = (1, time, time)
# 插入行
cursor.execute(sql, params)
# 定义输出格式并打印输出表头
fmt = "{0:9s}   {1:¹⁹s}   {2:¹⁹s}"
print(fmt.format(
"时区", "日期时间", "时间戳"))
print("-"*53)
# 使用三种不同时区检索值
sql = """
SELECT val_datetime, val_timestamp
FROM world.t1
WHERE id = 1"""
for tz in ("+00:00", "-05:00", "+10:00"):
db.time_zone = tz
cursor.execute(sql)
row = cursor.fetchone()
print(fmt.format(
"UTC" + ("" if tz == "+00:00" else tz),
row.val_datetime.isoformat(" "),
row.val_timestamp.isoformat(" ")
))
# 使用 CONVERT_TZ() 函数转换
# datetime 值的时区
sql = """
SELECT CONVERT_TZ(
val_datetime,
'+00:00',
'+10:00'
) val_utc
FROM world.t1
WHERE id = 1"""
cursor.execute(sql)
row = cursor.fetchone()
print("\nUTC+10:00 中的日期时间: {0}".format(
row.val_utc.isoformat(" ")))
cursor.close()
db.close()
清单 4-13
时区的影响
```

将 2018 年 5 月 6 日晚上 9 点 10 分 12 秒的日期时间值插入到同时包含 `datetime` 和 `timestamp` 列的临时表中。插入行时，通过连接的 `time_zone` 属性将时区设置为 UTC。然后，在设置了三种不同时区的情况下查询 `datetime` 和 `timestamp` 值，并使用 `CONVERT_TZ()` 函数将 `datetime` 值转换为 UTC+10。输出结果如下：

```
时区               日期时间              时间戳

UTC         2018-05-06 21:10:12   2018-05-06 21:10:12
UTC-05:00   2018-05-06 21:10:12   2018-05-06 16:10:12
UTC+10:00   2018-05-06 21:10:12   2018-05-07 07:10:12
UTC+10:00 中的日期时间: 2018-05-07 07:10:12
```

无论时区如何，`datetime` 列打印的值始终相同。然而，对于 `timestamp` 列，返回的值取决于时区。仅当查询数据时的时区与插入数据时的时区相同时，返回的 `timestamp` 值才与插入的值相同。因此，在使用 `timestamp` 列时，牢记时区非常重要。

### 提示

有关 MySQL 时区支持以及如何添加命名时区的更多信息，请参阅 [`https://dev.mysql.com/doc/refman/en/time-zone-support.html`](https://dev.mysql.com/doc/refman/en/time-zone-support.html) 。

这是最后一个涉及连接属性的示例。还有其他几个实用方法，其中一些将在下一节中讨论。

## 其他连接实用方法

连接对象具有多种方法，可用于一系列任务，例如检查连接是否仍然可用、重置连接以及获取有关应用程序所连接服务器的信息。本节将简要讨论最常用的实用方法。

### 注意

有关方法的完整列表，请参阅 [`https://dev.mysql.com/doc/connector-python/en/connector-python-api-mysqlconnection.html`](https://dev.mysql.com/doc/connector-python/en/connector-python-api-mysqlconnection.html) 。

将要讨论的实用方法总结在表 4-3 中。这些方法的作用域分为连接（Connection）和服务器（Server）。连接方法影响连接或对连接执行测试。服务器方法可用于获取有关 MySQL 服务器的信息。

表 4-3
一些有用的连接实用方法

| 方法 | 作用域 | 描述 |
| --- | --- | --- |
| `cmd_change_user()` | 连接 | 更改用户以及数据库和字符集相关选项。 |
| `cmd_reset_connection()` | 连接 | 重置连接的用户变量和会话变量。仅适用于 MySQL Server 5.7 及更高版本，并且仅在使用纯 Python 实现时可用。 |
| `is_connected()` | 连接 | 如果连接仍与 MySQL 服务器保持连接，则返回 `True`。 |
| `ping()` | 连接 | 通过 ping MySQL 服务器来验证连接是否仍然可用。可以选择尝试重新连接。 |
| `reset_session()` | 连接 | 重置连接的用户变量和会话变量。适用于所有 MySQL 服务器版本，并允许在重置后设置用户和会话变量。 |
| `cmd_statistics()` | 服务器 | 返回一个包含 MySQL 服务器统计信息的字典。 |
| `get_server_info()` | 服务器 | 以字符串形式返回 MySQL 服务器版本。这包括可能适用的任何版本后缀，例如“rc”。如果没有后缀，则表示是 GA 版本。示例包括“8.0.4-rc-log”和“8.0.11”。 |
| `get_server_version()` | 服务器 | 以整数元组形式返回 MySQL 服务器版本。不包括版本后缀。 |

这些方法将在以下小节中讨论。

### 连接方法

连接方法可用于执行各种操作，以影响连接或检查连接是否仍然存活。这些方法将按字母顺序讨论，但 `reset_session()` 方法除外，它将与 `cmd_reset_connection()` 一起讨论。

#### cmd_change_user()

`cmd_change_user()` 方法可用于更改连接所使用的用户、默认数据库、字符集和排序规则。所有参数都是可选的；未设置的参数将使用其默认值。参数及其默认值总结在表 4-4 中。

表 4-4
`cmd_change_user()` 的参数

| 参数 | 默认值 | 描述 |
| --- | --- | --- |
| `username` | （空字符串） | 用于连接的用户名。 |
| `password` | （空字符串） | 用于身份验证的密码。 |
| `database` | （空字符串） | 新的默认数据库。 |
| `charset` | 45 | 字符集和排序规则。值 33 对应于使用 `utf8mb4_general_ci` 排序规则的 `utf8mb4`（4 字节实现）。在 MySQL Connector/Python 8.0.11 及更早版本中，默认值为 33（使用 `utf8_general_ci` 排序规则的 `utf8` - 3 字节实现）。 |

请注意，用户名是使用 `username` 参数指定的，而不是通常的 `user` 参数。此外，字符集是使用内部字符集 ID 设置的，该 ID 是一个整数，并且也包含了所使用的排序规则。字符集 ID 可以在 `mysql.connector.constants` 模块中 `CharacterSet.get_charset_info()` 方法返回的元组的第一个元素中找到。



### 提示

如果目标仅仅是更改默认数据库和/或字符集及排序规则，请使用专门的方法来完成这些任务。默认数据库可以通过设置 `database` 属性或调用 `cmd_init_db()` 方法来更改，如本章前面所述。字符集和排序规则可以使用 `set_charset_collation()` 方法来更改，如第 2 章所述。

将用户更改为 `root`（管理员）用户，同时将默认数据库设置为 `world`，字符集设置为 `utf8mb4`，排序规则设置为 `utf8mb4_0900_ai_ci` 的示例如下：

```
import mysql.connector
from mysql.connector.constants import CharacterSet
db = mysql.connector.connect(
option_files="my.ini")
charset = CharacterSet.get_charset_info(
"utf8mb4", "utf8mb4_0900_ai_ci")
db.cmd_change_user(
username="root",
password="password",
database="world",
charset=charset[0]
)
db.close()
```

### 警告

此示例为了保持简单而硬编码了密码。在实际程序中请勿这样做，因为这会让太多人知道密码，并使代码更难以维护。

#### cmd_reset_connection() 和 reset_session()

`cmd_reset_connection()` 是一个轻量级方法，用于取消设置连接的所有用户变量（例如 `@my_user_variable`），并确保所有会话变量（例如 `@@session.sort_buffer_size`）都重置为全局默认值。该方法之所以轻量，是因为它不需要重新进行身份验证。该方法不接受任何参数，并且仅在使用纯 Python 实现时适用于 MySQL 5.7 及更高版本。示例如下：

```
import mysql.connector
db = mysql.connector.connect(
option_files="my.ini", use_pure=True)
db.cmd_reset_connection()
db.close()
```

`reset_session()` 方法与之相关（并在底层使用 `cmd_reset_connection()`），但它允许您在重置后设置用户变量和会话变量。`reset_session()` 的另一个优点是它适用于所有版本的 MySQL Server 以及 C 扩展实现。对于支持 `cmd_reset_connection()` 的服务器版本，会使用此方法来避免重新进行身份验证；对于较旧的服务器版本，`reset_session()` 会回退到开销更大的重新身份验证方法。使用 `reset_session()` 的示例如下：

```
import mysql.connector
db = mysql.connector.connect(
option_files="my.ini")
user_variables = {
"employee_id": 1,
"name": "Jane Doe",
}
session_variables = {
"sort_buffer_size": 32*1024,
"max_execution_time": 2,
}
db.reset_session(
user_variables=user_variables,
session_variables=session_variables
)
db.close()
```

这将把 `@employee_id` 和 `@name` 用户变量分别设置为 `1` 和 `Jane Doe`。该会话使用的排序缓冲区最大为 32kiB，并且 `SELECT` 查询不允许超过两秒。两个参数都是可选的，默认不设置任何变量。

#### is_connected()

`is_connected()` 方法检查连接是否仍然与数据库保持连接。它返回 `True` 或 `False`，其中 `True` 表示连接仍然有效。使用该方法的简单示例如下：

```
import mysql.connector
db = mysql.connector.connect(
option_files="my.ini")
if (db.is_connected()):
print("Is connected")
else:
print("Connection lost")
db.close()
```

一个相关的方法是 `ping()`。

#### ping()

`ping()` 方法与 `is_connected()` 类似。实际上，`ping()` 和 `is_connected()` 方法都使用相同的底层（内部）方法来验证连接是否可用。然而，两者存在一些差异。

`is_connected()` 方法在连接不可用时返回 `False`，而 `ping()` 会触发一个 `InterfaceError` 异常。另一个区别是 `ping()` 方法支持等待连接变为可用。它支持表 4-5 中的参数。

表 4-5

`ping()` 支持的参数

| 参数 | 默认值 | 描述 |
| --- | --- | --- |
| `reconnect` | `False` | 是否在连接不可用时尝试重新连接。 |
| `attempts` | `1` | 尝试重新连接的最大次数。使用负值表示无限次尝试。 |
| `Delay` | `0` | 完成上一次重新连接尝试与开始下一次尝试之间的延迟（以秒为单位）。由于连接尝试本身需要时间，每次尝试的总时间将大于指定的值。 |

一个 ping 连接以使其再次可用，最多尝试五次重新连接，每次尝试间隔一秒的示例如下：

```
import mysql.connector
from mysql.connector import errors
db = mysql.connector.connect(
option_files="my.ini")
try:
input("Hit Enter to continue.")
except SyntaxError:
pass
try:
db.ping(reconnect=True, attempts=5, delay=1)
except errors.InterfaceError as err:
print(err)
else:
print("Reconnected")
db.close()
```

`input()` 函数允许您在继续 ping 服务器之前关闭 MySQL。如果在尝试次数用尽之前 MySQL Server 再次可用，则会打印 *Reconnected*。否则，在五次重新连接尝试用尽后，会在一段时间后发生 `InterfaceError` 异常，例如：

```
Can not reconnect to MySQL after 5 attempt(s): 2003 (HY000): Can't connect to MySQL server on '127.0.0.1' (10061)
```

该消息说明了尝试次数以及连接失败的原因。具体细节将取决于平台、是否使用 C 扩展以及 MySQL Connector/Python 无法连接的原因。

这是将要讨论的最后一个与连接相关的实用方法。然而，还有一些与服务器相关的方法值得讨论。



### 服务器信息方法

有三种方法可以获取关于服务器或服务器版本的统计信息。这些信息也可以通过常规的 SQL 语句获取，但专用方法很有用，因为它们需要的解析更少。

`cmd_statistics()` 方法返回一个字典，其中包含关于服务器运行状况的一些指标，例如表被刷新的次数、提出的问题（查询）数量以及运行时间。

`get_server_info()` 方法以字符串形式返回服务器版本。如果应用程序需要记录其所连接数据库的版本，这会很有用。

最后一种方法是 `get_server_version()`，它返回一个元组形式的服务器版本，其中三个组成部分各为一个元素。例如，在验证服务器版本是否足够新以支持某项特定功能时，这会很有用。

以下代码示例演示了如何使用这三种方法：

```
import mysql.connector
import pprint
# 打印结果字典
printer = pprint.PrettyPrinter(indent=1)
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini")
print("cmd_statistics\n" + "="*14)
statistics = db.cmd_statistics()
printer.pprint(statistics)
print("\nget_server_info\n" + "="*15)
server_info = db.get_server_info()
printer.pprint(server_info)
print("\nget_server_version\n" + "="*18)
server_version = db.get_server_version()
printer.pprint(server_version)
if (server_version >= (8, 0, 2)):
print("Supports window functions")
db.close()
```

输出取决于 MySQL 服务器启动后的运行时长、实例上的工作负载以及 MySQL 服务器的版本。该代码生成的输出示例如下：

```
cmd_statistics
==============
{'Flush tables': 2,
'Open tables': 66,
'Opens': 90,
'Queries per second avg': Decimal('0.034'),
'Questions': 71,
'Slow queries': 0,
'Threads': 2,
'Uptime': 2046}
get_server_info
===============
'8.0.11'
get_server_version
==================
(8, 0, 11)
Supports window functions
```

一个相关的主题是，在 `SELECT` 和 `SHOW` 语句中返回的列可用的元数据。这是接下来要探讨的主题。

## 列信息

当执行一个请求返回数据的查询（通常是 `SELECT` 语句）时，连接对象的 `cmd_query()` 方法返回的字典会包含结果集中每一列的详细信息。当使用游标时，`description` 属性包含相同的信息。在将结果转换为 Python 类型时，你已经看到过使用列信息的示例。这些信息中有很多并不容易直接使用，因此本节将探讨如何将这些信息轻松转换为更易访问的格式。

使用纯 Python 实现时，`world.city` 表中一行的列信息如下：

```
[('ID', 3, None, None, None, None, 0, 16899),
('Name', 254, None, None, None, None, 0, 1),
('CountryCode', 254, None, None, None, None, 0, 16393),
('District', 254, None, None, None, None, 0, 1),
('Population', 3, None, None, None, None, 0, 1)]
```

该信息是一个列表，每列对应一个元组。每个元组有八个元素：

*   列的名称
*   字段类型（这是一个整数）
*   显示大小
*   内部大小
*   列的精度
*   列的小数位数
*   列值是否可以为 `NULL`（0 表示 `False`，1 表示 `True`）
*   以整数形式指定的 MySQL 特定标志

显示大小、内部大小、列的精度和列的小数位数始终设置为 `None`。从示例输出中可以看出，列名很容易使用，但字段类型和 MySQL 特定标志需要映射。本节的其余部分将讨论如何将字段类型和标志转换为名称。

### 字段类型

字段类型整数源自 MySQL 服务器，并在源代码中定义（位于 MySQL Server 8.0 源代码的 `include/mysql.h.pp` 文件中）。MySQL Connector/Python 包含了 `FieldType.` `get_info()` 函数（位于 `constants.py` 文件中），用于将类型转换为人类可读的名称。清单 4-14 中的示例展示了如何将整数字段类型映射为名称。

```
import mysql.connector
from mysql.connector import FieldType
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini")
cursor = db.cursor()
# 创建一个测试表
cursor.execute(
"""CREATE TEMPORARY TABLE world.t1 (
id int unsigned NOT NULL PRIMARY KEY,
val1 tinyint,
val2 bigint,
val3 decimal(10,3),
val4 text,
val5 varchar(10),
val6 char(10)
)"""
)
# 选择所有列（不返回行）
cursor.execute("SELECT * FROM world.t1")
# 打印每列的字段类型
print("{0:6s}   {1}".format(
"Column", "Field Type"))
print("=" * 25);
for column in cursor.description:
print("{0:6s}   {1:3d} - {2}".format(
column[0],
column[1],
FieldType.get_info(column[1])
))
# 消耗（不存在的）行
cursor.fetchall()
cursor.close
db.close()
清单 4-14
映射字段类型
```

建立连接后，创建了临时表 `world.t1`。该表有七列，数据类型各不相同。接下来，执行一个 `SELECT` 查询以获取包含列信息的结果字典。该字典用于打印字段类型，同时以整数和字符串形式显示。执行该代码的输出如下：

```
Column   Field Type
=========================
id         3 - LONG
val1       1 - TINY
val2       8 - LONGLONG
val3     246 - NEWDECIMAL
val4     252 - BLOB
val5     253 - VAR_STRING
val6     254 - STRING
```



### MySQL 列标志

另一类可转换为名称的信息是 MySQL 列标志（也称为字段标志）。列标志定义在 MySQL 服务器源码的 `include/mysql_com.h` 头文件中。标志中包含的信息包括该列是否为主键、是否允许 `NULL` 值等。后者正是列描述中“允许 `NULL`”值的推导依据（来自 MySQL Connector/Python 安装目录下的 `protocol.py`）：

```
~flags & FieldFlag.NOT_NULL,  # null_ok
```

如定义所示，列标志在 `constants.py` 的 `FieldFlag` 类中定义，可通过按位与运算符（&）检查某个标志是否被设置。与列类型不同，没有现成的函数来获取指定列的标志，因此需要自行判断。清单 4-15 展示了如何实现这一功能。

```
def get_column_flags(column_info):
"""返回一个字典，其中包含
为某列设置的每个标志的
字典。字典的键是
标志名称。标志名称、标志
数值和标志描述均包含在
标志字典中。
"""
from mysql.connector import FieldFlag
flags = {}
desc = FieldFlag.desc
for name in FieldFlag.desc:
(value, description) = desc[name]
if (column_info[7] & value):
flags[name] = {
"name": name,
"value": value,
"description": description
}
return flags
# 主程序
import mysql.connector
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini")
cursor = db.cursor()
# 创建测试表
cursor.execute("""
CREATE TEMPORARY TABLE world.t1 (
id int unsigned NOT NULL auto_increment,
val1 bigint,
val2 varchar(10),
val3 varchar(10) NOT NULL,
val4 varchar(10),
val5 varchar(10),
PRIMARY KEY(id),
UNIQUE KEY (val1),
INDEX (val2),
INDEX (val3, val4)
)"""
)
# 选择所有列（不返回行）
cursor.execute("SELECT * FROM world.t1")
# 打印每列的字段类型
print("{0:6s}   {1}".format(
"Column", "Field Flags"))
print("=" * 74);
all_flags = {}
for column in cursor.description:
flags = get_column_flags(column)
# 将标志添加到所有标志的
# 列表中，以便稍后打印描述
# for flag_name in flags:
all_flags.update(flags)
# 按字母顺序打印标志名称
print("{0:6s}   {1}".format(
column[0],
", ".join(sorted(flags))
))
print("")
# 打印找到的标志的描述
print("{0:18s}   {1}".format(
"Flag Name", "Description"))
print("=" * 53);
for flag_name in sorted(all_flags):
print("{0:18s}   {1}".format(
flag_name,
all_flags[flag_name]["description"]
))
# 消耗（不存在的）行
cursor.fetchall()
cursor.close
db.close()
清单 4-15
检查字段标志是否已为某列设置
```

程序中最有趣的部分是 `get_column_flags()` 函数。该函数遍历所有已知标志，并使用按位与运算符检查标志是否被设置。`FieldFlag` `.desc` 是一个字典，以标志名称为键。每个标志对应一个元组，第一个元素是数值，第二个元素是描述。`FieldFlag` 类还包含与标志名称同名的常量，例如 `FieldFlag.PRI_KEY` 对应“属于主键”标志。

每列的标志名称按字母顺序打印，最后打印每个已使用标志的描述。使用 C 扩展的 MySQL 8.0.11 输出如下：

```
Column   Field Flags
===============================================================
id       AUTO_INCREMENT, GROUP, NOT_NULL, NUM, PART_KEY, PRI_KEY, UNSIGNED
val1     GROUP, NUM, PART_KEY, UNIQUE_KEY
val2     GROUP, MULTIPLE_KEY, NUM
val3     GROUP, MULTIPLE_KEY, NOT_NULL, NO_DEFAULT_VALUE, NUM
val4     GROUP, NUM
val5
Flag Name            Description
===============================================================
AUTO_INCREMENT       field is a autoincrement field
GROUP                Intern: Group field
MULTIPLE_KEY         Field is part of a key
NOT_NULL             Field can't be NULL
NO_DEFAULT_VALUE     Field doesn't have default value
NUM                  Field is num (for clients)
PART_KEY             Intern; Part of some key
PRI_KEY              Field is part of a primary key
UNIQUE_KEY           Field is part of a unique key
UNSIGNED             Field is unsigned
```

`PART_KEY` 标志仅在使用 C 扩展实现时才会包含。

至此，关于列信息的讨论告一段落。还有一个主题：MySQL Connector/Python C 扩展。

## C 扩展

到目前为止，大多数示例都没有指定是使用纯 Python 编写的 MySQL Connector/Python 实现，还是使用 C 扩展的实现。虽然纯 Python 实现具有易于查看连接器执行代码等优势，但在性能方面存在一些不足。为了克服这一点，MySQL Connector/Python 提供了 C 扩展。

根据平台以及 MySQL Connector/Python 的安装方式，C 扩展可能已自动包含，也可能未包含。例如，在 Windows 上使用 MySQL Installer 和最新支持的 Python 版本时，C 扩展会被包含；但在 Red Hat Enterprise Linux (RHEL) 或 Oracle Linux 上使用 RPM 包时，则需要额外安装一个 RPM 包。

使用 C 扩展的主要优势在于性能。与纯 Python 实现相比，C 扩展在以下两种用例中尤其有益：

*   处理大型结果集

*   使用预处理语句，特别是在需要传输大量数据时

C 扩展提供了从连接器的 Python 部分到 MySQL C 客户端库的接口。对于返回大型结果集的查询，在 C 库中处理内存密集型部分具有优势。此外，MySQL C 客户端库还支持使用二进制协议实现的预处理语句。

### 提示

在大多数情况下，除简单脚本外，建议启用 C 扩展。也就是说，纯 Python 实现对于调试程序可能很有用。

有两种方法可以切换到 C 扩展：

*   **mysql.connector.connect() 函数**：调用该函数时，将 `use_pure` 连接选项设置为 `False`。这是 MySQL Connector/Python 8.0.11 及更高版本中的默认设置。其优点是 API 保持不变。

*   **_mysql_connector 模块**：导入 `_mysql_connector` 模块而不是 `mysql.connector`。其优点是直接使用 C 扩展 API，从而消除了包装方法的开销。缺点是 API 不同。

### 提示

使用 `mysql.connector.connect()` 函数是使用 C 扩展最简单的方法。另一方面，使用 `_` `mysql_connector` 模块可以获得更好的性能。

本节其余部分将提供使用这两种方法访问 C 扩展的示例。

### mysql.connector.connect() 函数

使用 C 扩展最简单的方法是使用 `mysql.connector.connect()` 函数。如果您已有现有的 MySQL Connector/Python 应用程序，只需更改连接的创建方式即可。



### 注意

虽然在使用 `mysql.connector` 模块时，纯 Python 实现与 C 扩展实现之间通常只有细微差别，但如果你为现有应用程序更改所使用的实现，则必须进行详尽的测试。这包括从早期版本升级到 MySQL Connector/Python 8.0 版本。

清单 4-16 展示了如何使用 C 扩展。一旦创建了连接，就会执行查询并打印结果。

```
import mysql.connector
# 创建到 MySQL 的连接
db = mysql.connector.connect(
option_files="my.ini",
use_pure=False
)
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
print(__file__ + " - 设置 use_pure = False:")
print("")
if (cursor.with_rows):
# 打印找到的行
print(
"{0:15s}   {1:7s}   {2:3s}".format(
"City", "Country", "Pop"
)
)
city = cursor.fetchone()
while (city):
print(
"{0:15s}   {1:⁷s}   {2:4.1f}".format(
city["Name"],
city["CountryCode"],
city["Population"]/1000000.0
)
)
city = cursor.fetchone()
cursor.close()
db.close()
清单 4-16
通过设置 use_pure = False 使用 C 扩展
```

与之前使用默认实现的类似程序相比，只有一个区别：`use_pure` 变量被设置为 `False` 以请求使用 C 扩展。该程序的输出是：

```
listing_4_16.py - 设置 use_pure = False:
City              Country   Pop
Mumbai (Bombay)     IND     10.5
Seoul               KOR     10.0
São Paulo           BRA     10.0
Shanghai            CHN      9.7
Jakarta             IDN      9.6
Karachi             PAK      9.3
```

### 说明

请记住，当使用 C 扩展时，必须使用 `mysql.connector.connect()` 函数来创建连接。原因是决定是否使用 C 扩展决定了要实例化哪个连接类。

如果尝试将 `use_pure` 作为选项传递给 `CMySQLConnection()` 或 `MySQLConnection()` 类或其 `connect()` 方法，将会出现属性错误：

```
AttributeError: Unsupported argument 'use_pure'
```

### _mysql_connector 模块

使用 C 扩展的另一种方式是显式导入 `_mysql_connector` 模块。当直接使用 `_mysql_connector` 模块时，其用法类似于使用 C 客户端库。因此，如果你习惯于编写使用 MySQL 的 C 程序，那么这会很熟悉，尽管并非完全相同。清单 4-17 展示了前述示例的等价实现，但这次使用的是 `_mysql_connector` 模块。

```
import _mysql_connector
# 创建到 MySQL 的连接
connect_args = {
"host": "127.0.0.1",
"port": 3306,
"user": "pyuser",
"password": "Py@pp4Demo",
};
db = _mysql_connector.MySQL()
db.connect(**connect_args)
charset_mysql = "utf8mb4"
charset_python = "utf-8"
db.set_character_set(charset_mysql)
# 执行查询
db.query(
"""SELECT Name, CountryCode,
Population
FROM world.city
WHERE Population > 9000000
ORDER BY Population DESC"""
)
print(__file__ + " - 使用 _mysql_connector:")
print("")
if (db.have_result_set):
# 打印找到的行
print(
"{0:15s}   {1:7s}   {2:3s}".format(
"City", "Country", "Pop"
)
)
city = db.fetch_row()
while (city):
print(
"{0:15s}   {1:⁷s}   {2:4.1f}".format(
city[0].decode(charset_python),
city[1].decode(charset_python),
city[2]/1000000.0
)
)
city = db.fetch_row()
db.free_result()
db.close()
清单 4-17
通过导入 _mysql_connector 模块使用 C 扩展
```

首先要注意的是，与本章中的其他示例不同，连接参数不是从配置文件中读取的。支持从配置文件读取选项是 MySQL Connector/Python 的 Python 部分的功能，因此当直接使用 `_mysql_connector` 模块时，不支持此功能。

其次，字符集是显式设置的，并且必须使用 `set_character_set()` 方法来设置字符集。原因是 `connect()` 方法只支持 MySQL Connector/Python 通常支持的连接选项的一个子集。其余选项必须使用专用方法（如 `set_character_set()` 方法）进行设置。

第三，使用 `_mysql_connector.MySQL` 类的方法类似于使用连接方法（如 `cmd_query()`）来执行查询和处理结果集。但是，方法名称不同。因此，还需要显式处理结果值。字符串值以字节形式返回，而人口数量则以整数形式返回。

第四，当程序处理完结果后，必须使用 `free_result()` 方法释放结果。这也类似于使用 C 客户端库。

该程序的输出是：

```
listing_4_17.py - 使用 _mysql_connector:
City              Country    Pop
Mumbai (Bombay)     IND     10.5
Seoul               KOR     10.0
São Paulo           BRA     10.0
Shanghai            CHN      9.7
Jakarta             IDN      9.6
Karachi             PAK      9.3
```

### 提示

`_mysql_connector` 模块将不再进行更详细的讨论。有关 C 扩展 API 的完整文档，请参阅 [`https://dev.mysql.com/doc/connector-python/en/connector-python-cext-reference.html`](https://dev.mysql.com/doc/connector-python/en/connector-python-cext-reference.html) 。

## 总结

本章涵盖了 MySQL Connector/Python 中查询执行和连接对象的几个特性。首先探讨了在单个 API 调用中执行多个查询，包括处理多个结果集和使用扩展插入。此外，还讨论了使用缓冲结果、调用存储过程以及从 CSV 文件加载数据。

本章的后半部分重点介绍了连接属性、事务、设置默认数据库和时区。本章最后讨论了 C 扩展。在大多数情况下，推荐使用 C 扩展。当通过在 `mysql.connector.connect()` 函数中设置 `use_pure = False` 来启用 C 扩展时，其 API 与纯 Python 实现相同，这使得在这两种实现之间切换相对简单。

是时候从查询的焦点中稍作休息，来看看一些高级连接特性，例如连接池和故障转移配置。

脚注 1

