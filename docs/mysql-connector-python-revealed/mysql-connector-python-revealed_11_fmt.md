# 8. SQL 表

到目前为止，X DevAPI 的主要焦点是将其与 MySQL 文档存储一起使用。然而，如第 6 章所述，它也支持“经典”的 SQL 表。实际上，有两种接口可用于操作 SQL 表。第 7 章重点介绍的创建-读取-更新-删除（CRUD）操作同样适用于 SQL 表，并提供了一个 NoSQL API。此外，X DevAPI 还可用于执行任意 SQL 语句。

本章将首先概述使用 SQL 表时的工作流程，然后详细介绍 X DevAPI 如何通过 NoSQL API 使用 SQL 表。本章的第二部分将介绍执行 SQL 语句的接口。

## 工作流程

使用 NoSQL API 操作 SQL 表的工作流程与上一章中集合的操作非常相似。然而，当使用 SQL 语句时，工作流程会有所不同。在深入了解细节之前，有必要先了解整体工作流程。

图 8-1 展示了从模式开始到获取结果的工作流程。主要关注点是获取语句对象之前的步骤。如何使用这些语句将在本章中详细说明。红色（深灰色）框表示被调用的方法。

![../images/463459_1_En_8_Chapter/463459_1_En_8_Fig1_HTML.jpg](img/463459_1_En_8_Fig1_HTML.jpg)

图 8-1

使用 SQL 表时的工作流程概览

该图从模式对象开始。有四种不同的方式可以继续；但实际上只有两条不同的路径。`get_collection_as_table()` 返回一个包含存储集合的 SQL 表的表对象，而 `get_view()` 返回的视图对象是表的一个子类，唯一的区别在于用于检查对象是否存在于数据库中的查询。因此，在大多数情况下，集合作为表、视图和表可以被视为同一事物。

一旦你获得了表对象，就可以用它来执行插入、选择、更新或删除语句。除了 `count()` 方法（未包含在图中）之外，没有像集合中那样的其他方法。一旦语句被执行，对于 select 语句会返回行结果，而对于其他方法则返回无行结果。

工作流程中的主要区别在于 SQL 语句，这些语句是直接从模式对象创建的。无论查询类型如何，SQL 语句始终返回 SQL 结果。

了解了工作流程之后，接下来我们来看看用于 SQL 表的 NoSQL API。

### 提示

本章包含许多示例程序。列表中出现的所有示例程序均可下载。有关使用示例程序的更多信息，请参见第 1 章中关于示例程序的讨论。通常，更改会被回滚，以便重新执行示例并获得相同的结果。

## 用于 SQL 表的 NoSQL API

在上一章中，你使用了文档存储，它旨在完全通过 NoSQL API 进行管理。然而，也可以继续使用 SQL 表，但避免编写 SQL 语句。NoSQL 表 API 与文档存储 API 类似，本节中的讨论假设你熟悉第 6 章中描述的 X DevAPI。

表 API 是本节的讨论主题。你将首先获取一个表对象并获取有关该对象的信息。然后，将使用该表对象来执行查询。

### 注意

关于表 API 的讨论与用于操作集合的 API 有相当大的重叠。建议在阅读本章之前先阅读第 6 章，以便从本表 API 讨论中获得最大收益。

### 表对象和视图对象

表对象等同于集合对象；区别在于表对象设计用于通用的 SQL 表，而集合则专用于具有存储文档的 JSON 列的表。实际上，如果你愿意，也可以请求将集合作为表来检索。视图对象与表对象非常相似，但它是针对视图（虚拟表）而非基表。除非特别说明，表和视图的行为相同。

有三种不同的方法可以获取表对象。它们列在表 8-1 中。返回的对象相对于 `mysqlx` 模块。

表 8-1

模式表方法

| 方法 | 参数 | 描述 |
| --- | --- | --- |
| `get_collection_as_table` | `Name` | 返回具有指定名称的集合作为 `crud.Table` 对象。如果 `check_existence = True`，并且集合不存在，则会引发 `ProgrammingError` 异常。 |
| `check_existence=False` |  |  |
| `get_table` | `name` | 返回具有指定名称的表作为 `crud.Table` 对象。`get_table()` 方法也可用于将视图作为 `crud.Table` 对象打开。如果 `check_existence = True`，并且表不存在，则会引发 `ProgrammingError` 异常。 |
| `check_existence=False` |  |  |
| `get_tables` |  | 返回模式中的表和视图列表。列表中的每个元素都是 `crud.Table` 类的一个实例。 |
| `get_view` | `name` | 返回具有指定名称的视图作为 `crud.View` 对象。如果 `check_existence = True`，并且视图不存在，则会引发 `ProgrammingError` 异常。 |
| `check_existence=False` |  |  |

`get_table()` 和 `get_tables()` 方法等同于上一章中的 `get_collection()` 和 `get_collections()` 方法。没有用于创建表、更改表定义或添加索引的方法；这些必须使用 SQL 语句完成。

有许多方法可以获取关于表对象的信息。这些方法总结在表 8-2 中。返回的对象相对于 `mysqlx` 模块。这些方法都不接受参数。

表 8-2

表和视图实用方法

| 方法 | 返回对象 | 描述 |
| --- | --- | --- |
| `exists_in_database` |  | 根据表是否存在返回 `True` 或 `False`。 |
| `get_connection` | `connection.Connection` | 返回底层连接对象。 |
| `get_name` |  | 返回表的名称。这与 `name` 属性相同。 |
| `get_schema` | `crud.Schema` | 返回表所在模式的对象。这与 `schema` 属性相同。 |
| `get_session` | `connection.Session` | 返回会话的对象。这与 `session` 属性相同。在 8.0.12 版本中添加。 |
| `is_view` |  | 根据表对象是否为视图返回 `True` 或 `False`。这基于数据库中的实际定义，而不是使用 `get_table()` 或 `get_view()` 获取对象的方式。 |

模式对象、会话对象（8.0.12 及更高版本）和表名也可以分别在 `schema`、`session` 和 `name` 属性中找到。到目前为止，集合与表之间的差异很小，只是表不具备集合的所有功能。对于查询，存在一些差异，因此让我们来看看它们。

### 表查询

使用表对象和 NoSQL 方法查询表在某种程度上是 SQL 语句和文档存储创建、读取、更新和删除（CRUD）方法的混合。目前尚不支持表连接或更高级的 SQL 功能，例如公用表表达式（CTE）和窗口函数。可用的方法也属于 CRUD 功能之一。到目前为止，这听起来又像是集合，但方法名称反映了用于这些操作的 SQL 语句。

### 注意

使用表对象执行的查询主要针对采用 UTF-8 字符集的表。此外，还存在一些更复杂的结构（例如转换列的字符集）不受支持。在这些情况下，您必须改用直接的 SQL 语句，本章后续部分将对此进行说明。

表的 CRUD 方法可在表 8-3 中找到。除 `count()` 方法外，所有方法均返回一个与查询类型相对应的语句对象。这些语句对象类都位于 `mysqlx.statement` 模块中。

表 8-3

表和视图对象的 CRUD 方法

| 方法 | 参数 | 返回对象 | 描述 |
| --- | --- | --- | --- |
| `count` |  |  | 以整数形式返回表中的行数。 |
| `delete` |  | `DeleteStatement` | 创建一个删除语句。 |
| `insert` | *字段 | `InsertStatement` | 创建一个插入语句，其中将为指定的字段设置值。 |
| `select` | *字段 | `SelectStatement` | 创建一个选择语句，用于检索指定的字段。 |
| `update` |  | `UpdateStatement` | 创建一个更新语句。 |

虽然这些方法名称对于习惯编写 SQL 语句的人来说非常熟悉，但它们的用法需要更多解释。本节剩余部分将逐一介绍这些 CRUD 方法。`count()` 方法将作为 `insert()`、`select()`、`update()` 和 `delete()` 方法的补充。

### CRUD：创建

CRUD 的第一部分是创建数据。对于 SQL 表，这意味着向表中插入数据，因此表对象中用于创建数据的方法恰当地命名为 `insert()` 方法。这是接下来讨论的主题。

`insert()` 方法的参数是您将提供数据的字段。该方法返回一个 `mysqlx.statement.InsertStatement` 类的对象。此对象可用于添加值并执行插入语句。`InsertStatement` 类的重要方法列于表 8-4 中。

表 8-4

InsertStatement 方法

| 方法 | 参数 | 描述 |
| --- | --- | --- |
| `execute` |   | 执行插入语句，并将结果作为 `result.Result` 对象返回。 |
| `values` | `*values` | 要添加到插入语句中的一行的值。可以多次调用 `values()` 以插入多行。每行的值必须与字段的顺序相同。 |

`InsertStatement` 对象有两个属性：

*   `schema`：插入语句的模式对象
*   `target`：插入语句的表对象

这些属性的主要用途是，当插入语句被传递给其他函数或方法时，能够回溯到其父对象。

要查看插入数据的工作流程，请参见清单 8-1。这是一个将两个城市插入到 `world.city` 表中的示例。返回结果后，将打印插入的行数以及第一个生成的自动递增 ID。在插入语句前后，使用 `Table.count()` 方法确定表中的行数。

```python
import mysqlx
from config import connect_args
fmt = "{0:28s}: {1:4d}"
db = mysqlx.get_session(**connect_args)
# 获取 world.city 表
schema = db.get_schema("world")
city = schema.get_table("city")
db.start_transaction()
print(fmt.format(
"插入前的行数",
city.count()
))
# 定义插入语句
insert = city.insert(
"Name",
"CountryCode",
"District",
"Population"
)
# 使用列表添加行
darwin = [
"Darwin",
"AUS",
"Northern Territory",

]
insert.values(darwin)
# 通过参数添加行
insert.values(
"Sunshine Coast",
"AUS",
"Queensland",

)
# 执行插入
result = insert.execute()
# 获取为插入行生成的自动递增 ID
print(fmt.format(
"插入的行数",
result.get_affected_items_count()))
print(fmt.format(
"生成的第一个 ID",
result.get_autoincrement_value()))
print(fmt.format(
"插入后的行数",
city.count()))
# 重置数据
db.rollback()
db.close()
```

清单 8-1
使用 `insert()` 方法向表中插入行

首先，使用 `get_table()` 模式方法获取表对象。然后使用 `insert()` 方法创建插入语句，并将您要指定值的四个字段作为参数给出。如果代码流程中更方便，字段也可以作为列表或元组给出。`city` 表还有一个 `ID` 字段，默认情况下会为其分配一个自动递增值。在示例中，您使用了 `ID` 字段的默认行为。

使用 `values()` 方法将两行添加到插入语句中。首先创建一个包含值的元组，然后将该元组传递给 `values()` 来添加 Darwin。通过将每个字段值作为单独的参数传递给 `values()` 来添加 Sunshine Coast。

最后，使用 `execute()` 方法插入这两行。返回的 `result.Result` 对象可用于检查插入的行数以及第一个被插入行（Darwin）生成的自动递增 ID。无法获取后续行的自动递增 ID。

运行该示例的输出示例如下：

```
插入前的行数: 4079
插入的行数     :    2
生成的第一个 ID          : 4111
插入后的行数 : 4081
```

生成的第一个 ID 取决于 `city` 表之前的使用情况，因此通常与示例输出不同。将数据插入表后，接下来我们看看如何检索数据。

### CRUD：读取操作

读取语句是大多数数据库的核心操作。对于表和视图对象，使用 `select()` 方法从底层数据库对象中获取数据。本节将介绍如何执行此操作。

`select()` 方法接收应从表中检索的字段。如果未指定字段，则将包含所有字段；这相当于 `SELECT * FROM`。该方法返回一个 `mysqlx.statement.SelectStatement` 对象，可用于细化查询。

可用于进一步定义查询的 `SelectStatement` 方法列于表 8-5 中。这些方法可用于指定行必须满足的条件、返回的行数、分组等。

**表 8-5 修改 Select 语句的方法**

| 方法 | 参数 | 描述 |
| --- | --- | --- |
| `where` | `condition` | 用于过滤查询结果的条件。 |
| `group_by` | `*fields` | 描述对于涉及聚合函数的查询，应按哪些字段进行分组。 |
| `having` | `condition` | 描述在查询其他部分（排序除外）解析后，应如何过滤结果。这对于按聚合函数的值进行过滤非常有用。 |
| `order_by` | `*clauses` | 描述结果的排序方式。 |
| `limit` | `row_count` | 第一个参数设置返回的最大行数。 |
| `offset` | `offset=0` | 第二个可选参数定义偏移量。默认偏移量为 0。**注意：** 在版本 8.0.12 中已更改，`offset` 参数已弃用。请改用 `offset()` 方法。设置要返回的行的偏移量。在版本 8.0.12 中添加。 |
| `lock_exclusive` | | 使该语句获取排他锁。一次只能有一个语句持有排他锁。如果将在同一事务中稍后更新该行，请使用此选项。 |
| `lock_shared` | | 使该语句获取共享锁。这可以防止其他语句修改匹配的行，但其他语句可以读取这些行。 |
| `bind` | `*args` | 第一个参数提供要替换的参数的名称。第二个参数提供值。为每个参数调用一次 `bind()`。 |
| `execute` | | 执行 select 语句。 |

一旦语句完全定义，就可以使用 `execute()` 方法执行它。这将返回一个 `RowResult` 对象，可用于获取结果信息并获取行。

例如，考虑一个 select 语句，该语句查找美利坚合众国人口超过 1,000,000 的城市，并按州（`District` 字段）分组。对于每个州，找出城市数量和最大城市的人口。结果按城市数量降序排序，然后按最大人口排序。该示例见清单 8-2。

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
# 获取 world.city 表
schema = db.get_schema("world")
city = schema.get_table("city")
db.start_transaction()
statement = city.select(
    "District",
    "COUNT(*) AS NumCities",
    "MAX(Population) AS LargestCityPop")
statement.where(
    "CountryCode = :country"
    + " AND Population > :min_pop")
statement.group_by("District")
statement.order_by(
    "NumCities DESC",
    "LargestCityPop DESC")
statement.bind("country", "USA")
statement.bind("min_pop", 1000000)
print("SQL 语句:\n{0}"
      .format(statement.get_sql()))
result = statement.execute()
print("结果中的行数: {0}\n"
      .format(result.count))
fmt = "{0:12s}   {1:6d}   {2:12d}"
print("{0:12s}   {1:6s}   {2:12s}"
      .format(
          "州",
          "城市数",
          "最大城市人口"
      ))
print("-"*37)
for row in result.fetch_all():
    print(fmt.format(
        row["District"],
        row["NumCities"],
        row["LargestCityPop"]
    ))
print("")
print("结果中的行数: {0}\n"
      .format(result.count))
db.commit()
db.close()
```

清单 8-2 使用 `Select` 语句的示例

在检索到表对象后，创建语句并定义应包含在结果中的字段。然后使用 `where()` 方法设置过滤器，并设置分组和排序。传递给 `where()` 方法的值使用了两个命名参数 `country` 和 `min_pop`，以便稍后使用 `bind()` 方法绑定值。这确保了提供的类型的引用是正确的（但不能确保它是正确的类型！），并且允许您在需要对两个参数使用不同值再次执行相同查询时重用语句的其余部分。

在执行语句之前，会打印生成的 SQL。`get_sql()` 方法是 `SelectStatement` 类独有的。该方法接收 `SelectStatement` 并构建将作为已定义查询结果执行的 SQL 语句。如果您想通过 MySQL Shell 手动执行查询，或者需要将生成的 SQL 与您基于其构建查询的 SQL 语句进行比较，这会很有用。

获取结果后，会打印结果中的行数（并在检索结果后再次打印）。使用 `fetch_all()` 方法获取结果，该方法返回一个 `result.Row` 对象。在打印结果时，`Row` 对象可以像字典一样使用。输出为：

```
SQL 语句:
SELECT District,COUNT(*) AS NumCities,MAX(Population) AS LargestCityPop FROM world.city WHERE CountryCode = :country AND Population > :min_pop GROUP BY District ORDER BY NumCities DESC,LargestCityPop DESC
结果中的行数: 0
州               城市数     最大城市人口

Texas               3        1953631
California          2        3694820
New York            1        8008278
Illinois            1        2896016
Pennsylvania        1        1517550
Arizona             1        1321045
结果中的行数: 6
```

输出中最值得注意的是，在检索结果之前，结果中的行数报告为 0，但之后为 6。这在第 6 章中针对 `RowResult` 对象进行了讨论：`count` 属性是在使用 `fetch_all()` 方法读取行时设置的。

现在让我们更新表中的数据。

### CRUD：更新操作

对表的更新会将一个或多个字段的值替换为新值。与文档不同，无法添加新字段或删除现有字段；这些操作需要更改表定义。以下讨论将详细介绍在 MySQL Connector/Python 的 CRUD 世界中表更新是如何工作的。

`update()` 方法本身不接收任何参数。调用它的唯一目的是创建一个可用于定义更新的 `UpdateStatement` 对象。用于执行此操作的方法见表 8-6。

**表 8-6 定义 Update 语句的方法**

| 方法 | 参数 | 描述 |
| --- | --- | --- |
| `set` | `field` | 为给定字段设置新值。该值必须是标量。 |
| `value` | | |
| `where` | `condition` | 用于过滤应更新哪些行的条件。 |
| `order_by` | `*clauses` | 描述应更新行的顺序。在版本 8.0.12 中添加。 |
| `sort` | `*sort_clauses` | 描述应更新行的顺序。**注意：** 在版本 8.0.12 中已弃用；请改用 `order_by()`。 |
| `limit` | `row_count` | 该参数设置要更新的最大行数。 |
| `bind` | `*args` | 第一个参数提供要替换的参数的名称。第二个参数提供值。为每个参数调用一次 `bind()`。 |

需要注意的一点是，绑定参数不能与 `set()` 方法一起使用。如果新值基于用户输入，请务必像往常一样验证输入。执行语句时，会返回一个 `result.Result` 对象。

### 注意

在语句中使用用户输入之前，务必对其进行验证。这不仅适用于更新语句或 X DevAPI，也是处理用户输入时的标准操作。

执行语句时，必须定义 `where` 条件。否则，将引发 `ProgrammingError` 异常：

```
mysqlx.errors.ProgrammingError: No condition was found for update
```

这是一种安全预防措施，旨在避免意外更新表中的所有行。如果你确实想要更新所有行，请将 `where()` 条件设置为 `True` 或类似可求值为 `True` 的条件：

```
update.where(True)
```

这一要求不仅意味着你不会因缺少条件而错误地更新所有行，而且将条件设置为 `True` 也有助于记录你确实打算更新所有行。

清单 8-3 展示了一个更新城市人口的示例。更新前后都会打印人口数，以验证更新语句的效果。

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
# 获取 world.city 表
schema = db.get_schema("world")
city = schema.get_table("city")
db.start_transaction()
# 检查更新前的人口数
select = city.select()
select.where(
"Name = :city"
+ " AND CountryCode = :country"
)
select.bind("city", "Sydney")
select.bind("country", "AUS")
result = select.execute()
sydney = result.fetch_one()
print("旧人口数: {0}".format(
sydney["Population"]))
# 定义更新
update = city.update()
update.set("Population", 5000000)
update.where(
"Name = :city"
+ " AND CountryCode = :country")
update.bind("city", "Sydney")
update.bind("country", "AUS")
result = update.execute()
print("更新的行数: {0}"
.format(
result.get_affected_items_count())
)
# 检查影响
result = select.execute()
sydney = result.fetch_one()
print("新人口数: {0}".format(
sydney["Population"]))
# 重置数据
db.rollback()
db.close()
清单 8-3
使用更新语句
```

定义更新语句的步骤遵循 X DevAPI CRUD 方法的常规模式。程序的输出为：

```
旧人口数: 3276207
更新的行数: 1
新人口数: 5000000
```

接下来看最后一个 CRUD 方法：如何删除行。

### CRUD：删除

与 CRUD 方法相关的最后一点是，如何删除表中的行。这通过使用 `delete()` 表方法完成，该方法可附带可选的过滤条件、排序和限制。

`delete()` 方法接受一个可选参数，用于定义过滤行的条件，并返回一个 `DeleteStatement` 对象。可以通过 `DeleteStatement` 对象的方法进一步细化删除语句。这些方法列于表 8-7 中。

表 8-7

定义删除语句的方法

| 方法 | 参数 | 描述 |
| --- | --- | --- |
| `where` | `condition` | 用于过滤应删除哪些行的条件。 |
| `order_by` | `*clauses` | 描述删除行的顺序。在 8.0.12 版本中新增。 |
| `sort` | `*sort_clauses` | 描述删除行的顺序。**注意：** 此方法已在 8.0.12 版本中弃用；请改用 `order_by()`。 |
| `limit` | `row_count` | 该参数设置要删除的最大行数。 |
| `bind` | `*args` | 第一个参数提供要替换的参数的名称。第二个参数提供值。每个参数调用一次 `bind()`。 |
| `execute` |   | 执行删除语句。 |

如果你对其他 CRUD 方法有很好的理解，那么删除语句的使用就很简单了。与 `update()` 方法一样，必须设置条件；否则会引发 `ProgrammingError`：

```
mysqlx.errors.ProgrammingError: No condition was found for delete
```

如果需要删除表中的所有行，请将条件设置为 `True`。或者，你可以使用 `TRUNCATE TABLE` SQL 语句重新创建表。

清单 8-4 展示了一个删除所有人口少于 1000 的城市的示例。

```
import mysqlx
from config import connect_args
fmt = "{0:22s}: {1:4d}"
db = mysqlx.get_session(**connect_args)
# 获取 world.city 表
schema = db.get_schema("world")
city = schema.get_table("city")
db.start_transaction()
# 检查删除前的行数
print(fmt.format(
"删除前行数",
city.count()
))
# 定义删除
delete = city.delete()
delete.where("Population < :min_pop")
delete.bind("min_pop", 1000)
result = delete.execute()
print(fmt.format(
"删除的行数",
result.get_affected_items_count()
))
# 检查影响
print(fmt.format(
"删除后行数",
city.count()
))
# 重置数据
db.rollback()
db.close()
清单 8-4
从表中删除行
```

过滤条件通过 `where()` 方法指定。也可以在首次创建删除语句时指定。输出为：

```
删除前行数 : 4079
删除的行数 :   11
删除后行数 : 4068
```

至此，关于 SQL 表 CRUD 方法的讨论结束。如前所述，这些方法目前存在一些限制。如果需要生成不支持的查询，仍然可以使用 SQL 语句，这将在本章剩余部分讨论。

## SQL 语句

到目前为止，关于 X DevAPI 的讨论都集中在 CRUD 方法上，无论是针对文档集合还是 SQL 表。那么传统的 SQL 语句呢？它们仍然存在，这正是本节要讨论的内容。

从某种意义上说，我把最简单的部分留到了最后，但它也是目前执行最多不同类型查询的部分。这两者是相关的，因为 SQL 语句除了特定 MySQL 服务器版本的限制外，对你的使用方式没有任何约束。这也意味着无法同等程度地预知每条语句的用途，因此也无法具体说明其工作原理。这使得它比 CRUD 方法更简单。当然，代价是更大程度上需要开发者自行处理事务。

### 提示

X DevAPI 的 SQL 语句功能远不如使用 `mysql.connector` 模块时那么完整。如果你需要的不仅仅是简单查询，建议使用第 2 章到第 5 章中描述的方法。这包括所有需要参数的情况。

本节将介绍如何使用 X DevAPI 执行 SQL 语句。

### 执行 SQL 语句

执行 SQL 语句非常简单。可以直接通过会话的 `sql()` 方法创建 SQL 语句，该方法接收要执行的 SQL 语句作为参数，并返回一个 `SqlStatement` 对象。

`SqlStatement` 类结构简单，仅包含两个方法，如表 8-8 所示。这两个方法均不接受任何参数。

表 8-8

处理 SQL 语句的方法

| 方法 | 返回值 | 描述 |
| --- | --- | --- |
| `execute` | `result.SqlResult` 对象 | 将查询发送到 MySQL 服务器。返回一个 `mysqlx.result.SqlResult` 类的对象。 |
| `is_doc_based` | `Boolean` | 判断该语句是否针对集合。对于 `SqlStatement`，它始终返回 `False`，主要在一个方法或函数需要处理多种不同类型的语句时有用。 |

结果对象始终是 `SqlResult` 类的实例，它整合了对于修改数据或模式以及获取数据的查询都有用的信息。

清单 8-5 展示了一个查询示例，该查询查找至少有一个城市人口超过 50 万的德国联邦州。

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
sql = db.sql("""
SELECT CONVERT(District USING utf8mb4)
AS District,
COUNT(*) AS NumCities
FROM world.city
WHERE CountryCode = 'DEU'
AND Population > 500000
GROUP BY District
ORDER BY NumCities DESC, District""")
result = sql.execute()
fmt = "{0:19s}   {1:6d}"
print("{0:19s}   {1:6s}".format(
"State", "Cities"))
print("-"*28)
row = result.fetch_one()
while row:
print(fmt.format(
row["District"],
row["NumCities"]
))
row = result.fetch_one()
db.close()
```

清单 8-5 使用 `SELECT` SQL 语句查询数据

首先要注意的是，查询中显式地将 `District` 列转换为 `utf8mb4`。原因如前所述，X DevAPI 期望只返回 UTF-8 数据。如果不进行此转换，将返回如下错误：

```
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xfc in position 7: invalid start byte
```

这是另一个更适合使用 `mysql.connector` 模块中传统 API 的场景。解决方法如示例所示，在查询内部转换数据。

结果的处理方式与 `select()` CRUD 方法的结果类似。可以使用 `fetch_one()` 方法一次获取单行，或使用 `fetch_all()` 方法获取所有行。本例中使用了前者。输出结果为：

```
State                 Cities

Nordrhein-Westfalen        5
Baden-Württemberg          1
Baijeri                    1
Berliini                   1
Bremen                     1
Hamburg                    1
Hessen                     1
Niedersachsen              1
```

`SqlStatement` 类还有一个值得讨论的特性：如何处理返回多个结果集的查询。

### 多结果集查询

在第 4 章中，你了解了在使用 `mysql.connector` 模块的传统 API 时如何处理查询的多个结果集。`mysqlx` 模块中的 X DevAPI 也能处理多个结果集，但功能相对简单。

第一个结果集的处理方式与前一示例所述相同。区别在于，处理完第一个结果后，可以使用 `SqlResult.next_result()` 方法重新初始化结果对象，以便处理下一个结果。`next_result()` 方法根据是否还有更多结果需要处理，返回 `True` 或 `False`。

为了了解其实际工作原理，请参考清单 8-6 中的 `world.top_cities` 存储过程。这与第 4 章中使用的存储过程类似。

```
DROP PROCEDURE IF EXISTS world.top_cities;
DELIMITER $$
CREATE PROCEDURE world.top_cities(
IN in_country char(3)
)
SQL SECURITY INVOKER
BEGIN
SELECT Name, District, Population
FROM world.city
WHERE CountryCode = in_country
AND Population
ORDER BY Population ASC
LIMIT 3;
SELECT Name, District, Population
FROM world.city
WHERE CountryCode = in_country
AND Population
ORDER BY Population DESC
LIMIT 3;
END$$
DELIMITER ;
```

清单 8-6 `world.top_cities` 存储过程

该过程返回两个结果集：首先找出该国人口最少的三个城市，然后找出人口最多的三个城市。清单 8-7 展示了处理这两个结果集的示例。

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
sql = db.sql(
"CALL world.top_cities('USA')")
result = sql.execute()
fmt = "{0:11s}   {1:14s}   {2:10d}"
print("{0:11s}   {1:14s}   {2:10s}"
.format(
"City", "State", "Population"
)
)
more = True
while more:
print("-"*41)
row = result.fetch_one()
while row:
print(fmt.format(
row["Name"],
row["District"],
row["Population"]
))
row = result.fetch_one()
more = result.next_result()
db.close()
```

清单 8-7 在 X DevAPI SQL 语句中处理多个结果集

查询正常执行。第一个结果集也正常处理。它被包裹在一个 `while` 循环中。处理完第一个结果后，通过调用 `next_result()` 来查找更多结果。这也会重置结果对象，以便处理下一个结果。当所有结果集都处理完毕后，`next_result()` 返回 `False`，循环终止。输出结果为：

```
City          State            Population

Charleston    South Carolina        89063
Carson        California            89089
Odessa        Texas                 89293

New York      New York            8008278
Los Angeles   California          3694820
Chicago       Illinois            2896016
```

至此，关于 MySQL Connector/Python X DevAPI 中 SQL 语句的讨论就结束了。

## 总结

本章探讨了如何在 X DevAPI 中使用 SQL 表。有两种选择：使用 NoSQL CRUD 方法或执行 SQL 语句。

用于 SQL 表的 NoSQL CRUD 接口与上一章中针对 MySQL 文档存储的接口非常相似，但更简单。CRUD 方法的命名与其底层执行的 SQL 语句相对应。例如，读取数据使用 `select()` 方法。NoSQL API 不支持更改 SQL 表的模式。

支持使用 `mysqlx.Session.sql()` 方法执行任意 SQL 语句。这对于简单查询很有用；然而，对于更复杂的任务以及需要将用户输入添加到查询中时，建议使用 `mysql.connector` 模块的方法。

本章完成了从 MySQL Connector/Python 角度对 X DevAPI 的全面介绍。还有两个非常重要但尚未完成的任务：错误处理和 MySQL Connector/Python 程序的故障排除。这些主题将在下一部分介绍。