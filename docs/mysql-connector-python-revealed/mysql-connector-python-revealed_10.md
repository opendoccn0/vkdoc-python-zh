# 7. MySQL 文档存储

顾名思义，MySQL 传统上一直专注于使用 SQL 语句来执行查询。这不仅体现在用于描述查询应执行何种操作的语言上，也体现在数据底层结构的方式上。MySQL 文档存储颠覆了这一模式，它不仅提供了一个 NoSQL 数据库，还像其他文档存储一样，使用 JSON 文档来存储数据。

文档存储并不会取代 SQL 数据库。两者旨在共存，因此你可以选择最适合你的应用程序和数据的方式。你甚至可以混合使用两者，将部分数据存储在传统的 SQL 表中，而其他数据则以文档形式存储。

本章将探讨如何使用 MySQL Connector/Python 和 X DevAPI 来处理 MySQL 文档存储。

## MySQL 文档存储

MySQL 文档存储是 X Plugin 的一部分，该插件在 MySQL Server 5.7.12 中作为测试版功能引入，并在 MySQL Server 8.0 中正式发布（GA）。文档存储将数据存储为 JSON 文档，但使用 InnoDB 存储引擎来提供事务支持等特性。

### 注意

文档存储本身是一个庞大的主题，对其进行全面讲解超出了本书的范围。如果你打算使用文档存储，建议你进一步阅读相关资料。两个极佳的参考资料是 Charles Bell 所著的 *《Introducing the MySQL 8 Document Store》*（[`https://www.apress.com/gp/book/9781484227244`](https://www.apress.com/gp/book/9781484227244)）以及 *《MySQL 参考手册》*（[`https://dev.mysql.com/doc/refman/en/document-store.html`](https://dev.mysql.com/doc/refman/en/document-store.html)）。

虽然 X 协议和文档存储的细节将留给读者自行探索，但在继续之前，有几个特性值得了解。顾名思义，数据存储在文档中。这意味着，与普通的关系模式不同，所有“列”都存储在同一个数据对象中。

在文档存储中，文档被存储在一个集合（collection）中。文档使用 JSON 格式。如果你将其想象为常规 MySQL 表中的一行，那么列名就是 JSON 文档中每个对象的名称，列值就是该对象的值。与 SQL 表不同，并不要求每个文档（“行”）都具有相同的字段或包含相同类型的数据。这些文档被认为是某个集合（在 SQL 术语中相当于“表”）的一部分。

### 警告

与其他文档存储一样，MySQL 文档存储是无模式的（schemaless）。从开发角度来看，这似乎是一个非常吸引人的特性；确实，它使得向应用程序添加新类型的数据变得更加容易。然而，这也意味着数据库层失去了验证数据和检查约束的能力。因此，如果你选择无模式的数据模型，确保数据一致性就完全取决于开发者了。

所有文档都必须有一个唯一键，该键始终是 JSON 文档中键为 `_id` 的对象。通常，通过在包含集合的表上创建虚拟列来支持索引。X DevAPI 支持为集合创建索引，这是操作索引的首选方式。如果需要为集合创建或删除索引，MySQL Shell 非常有用。

现在，让我们看看在文档存储中使用集合时的一般工作流程。

### 提示

本章包含多个示例程序。所有在代码清单中出现的示例程序均可下载。有关使用示例程序的更多信息，请参见第 1 章中关于示例程序的讨论。通常，更改会被回滚，以便重新执行示例时获得相同的结果。一个例外是当示例数据在清单 7-3 中加载时。

## 工作流程

上一章已经暗示了工作流程，但值得更详细地探讨一下。让我们重点关注如何处理集合。集合通过模式（schema）获取，语句从集合创建。最后，语句返回结果。当然，这背后还有更多内容，本节将逐一介绍。这并非详尽的讨论；而是旨在为本章后续内容提供一个概述。

从模式开始到结果结束的工作流程如图 7-1 所示。主要关注点是获取集合和创建语句的步骤。细化并执行语句的细节在此略过，但将在本章后面针对每种查询方法进行讨论。红色（深灰色）框表示被调用的方法。

![../images/463459_1_En_7_Chapter/463459_1_En_7_Fig1_HTML.jpg](img/463459_1_En_7_Fig1_HTML.jpg)

图 7-1

使用集合时的工作流程

正如你在本章前半部分将看到的，集合是通过模式使用 `get_collection()`、`get_collections()` 或 `create_collection()` 方法获取的。模式也可以用来删除集合。从集合对象出发，一种可能性是创建和删除索引。

另一种可能性，将在本章后半部分讨论，是执行查询。有多种方法可以执行查询。主要的方法有 `add()`、`find()`、`modify()` 和 `remove()`。它们返回一个语句对象，该语句在执行后会返回一个结果。然而，还有三种辅助方法，它们整合了所有步骤并直接返回结果。最后，还有 `count()` 方法，该方法未包含在图中。

了解了工作流程后，你就可以开始研究集合是如何工作的了。

## 集合

你在上一章中看到了如何从会话创建模式。然而，模式只是真正重要内容的容器：集合和表。在关系数据库中，我们谈论数据存储在表中。X DevAPI 也可以处理表（将在下一章讨论），但暂时我们将专注于文档存储。文档存储中与表等价的概念就是集合。

本节将介绍如何创建、维护以及在不再需要时删除集合。其流程将与模式的操作流程类似。实际的集合操作是使用模式对象上的方法完成的，就像模式操作是使用会话方法完成的一样。集合对象本身也包含方法和属性，与模式类似。实际的数据操作将推迟到后续章节讨论。首先，我们来创建、获取和删除集合。



### 集合操作

创建和删除集合并非应用程序中最常见的任务，但它们可能是部署脚本或实用工具的一部分，应用程序可能临时需要一个集合，或者你可能正在使用 MySQL Shell 来优化集合的性能。在所有情况下，应用程序都需要获取一个集合对象，以便能够对其执行查询。创建、获取、删除集合以及为集合创建索引是本次讨论的主题。

集合的操作方式与模式非常相似。例如，要创建一个模式，你可以使用会话的 `create_schema()` 方法。同样，你可以使用模式的 `create_collection()` 方法来创建一个集合。这使得学习如何操作集合变得容易。将要讨论的模式集合方法列于表 7-1 中。返回的对象与 `mysqlx` 模块相关。

**表 7-1**

**模式集合方法**

| 方法 | 参数 | 描述 |
| --- | --- | --- |
| `create_collection` | `name` | 使用参数指定的名称创建一个集合。该集合作为 `crud.Collection` 对象返回。如果集合已存在，则会引发 `ProgrammingError` 异常，除非 `reuse` 为 `True`，在这种情况下，将返回现有的集合。 |
| `reuse=False` |
| `drop_collection` | `name` | 删除指定名称的集合。不要求该集合必须存在。 |
| `get_collection` | `name` | 返回指定名称的集合作为 `crud.Collection` 对象。如果 `check_existence = True` 且集合不存在，则会引发 `ProgrammingError` 异常。 |
| `check_existence=False` |
| `get_collections` |   | 返回模式中集合的列表。列表中的每个元素都是 `mysqlx.crud.Collection` 类的一个实例。 |

该表显示，与模式相比只有少数几个差异：主要在于创建集合时可以影响集合是否必须不存在，以及获取集合时是否可以影响集合是否必须存在。此外，还将讨论表 7-2 中用于创建和删除索引的两个集合方法。这两个方法都不返回任何值。

**表 7-2**

**用于创建和删除索引的集合方法**

| 方法 | 参数 | 描述 |
| --- | --- | --- |
| `create_` `index` | `index_name` | 创建一个索引，其名称根据 `index_name` 的值确定，并由 `fields_desc`（“desc” 代表描述）中指定的字典定义。索引名称对于集合必须是唯一的。**注意：** 调用 `create_index()` 仅定义索引并返回一个 `statement.CreateCollectionIndexStatement` 对象。要创建索引，请对返回的对象调用 `execute()` 方法。 |
| `fields_desc` |
| `drop_` `index` | `index_name` | 删除参数中指定名称的索引。 |

用于定义新索引的字典具有以下结构：

```
{
"type"   : INDEX|SPATIAL,
"unique" : False,
"fields" : [...]
}
```

类型可以是 `INDEX`（用于普通索引，这是默认值）或 `SPATIAL`（用于几何索引）。目前不支持全文索引。`unique` 元素定义它是否为唯一索引。默认值为 `False`，这也是当前唯一支持的值（即目前不支持唯一索引）。`fields` 元素包含要包含在索引中的字段列表。每个字段都是一个字典，包含表 7-3 中的元素。

**表 7-3**

**定义索引中字段的字典**

| 元素 | 默认值 | 类型 | 描述 |
| --- | --- | --- | --- |
| `Field` |   | 字符串 | 定义如何在文档中查找该值。例如，要获取名为 `Name` 的顶级对象，请使用 `$.Name`。 |
| `type` |   | 字符串 | 类似于表列的数据类型。支持的类型的示例在此表之后给出。 |
| `required` | `False` | 布尔值 | 该值是否必须存在于文档中（“`NOT NULL`”）。对于 GeoJSON 类型，必须将其设置为 `True`。 |
| `collation` |   | 字符串 | 如果类型为 `TEXT(…)`，则为排序规则。仅当类型为 `TEXT` 类型时才能设置。从 MySQL Server 8.0.11 开始，索引不支持自定义排序规则，因此该值将被忽略。 |
| `options` | `1` | 整数 | 创建空间索引时，`ST_GeomFromGeoJSON()` 函数的 `options` 参数。仅允许用于空间索引。支持的值有 1、2、3 和 4。它定义了当文档包含高于二维的值时的行为。 |
| `sri` `d` | `4326` | 整数 | 创建空间索引时，`ST_GeomFromGeoJSON()` 函数的 `srid`（空间参考系统标识符）参数。仅允许用于空间索引。这必须是一个无符号的 32 位整数。`information_schema` 中的 `ST_SPATIAL_REFERENCE_SYSTEMS` 表包含了 MySQL 支持的所有空间参考系统。SRID 的两个参考来源是 [`https://epsg.io/`](https://epsg.io/) 和 [`http://spatialreference.org/`](http://spatialreference.org/) 。 |

字段定义中始终需要 `field` 和 `type` 元素，而其余元素则取决于所创建的索引。一些常用的 `type` 值包括：

*   `INT`：指定一个有符号整数。变体包括 `TINYINT`、`SMALLINT`、`MEDIUMINT` 和 `BIGINT`。要获得无符号值，请添加 `UNSIGNED`，例如 `INT UNSIGNED`。

*   `FLOAT`：一个四字节浮点数。

*   `DOUBLE`：一个八字节浮点数。

*   `DECIMAL`：一个定点（精确）数。可以选择指定精度。默认精度为 `(10,0)`。

*   `DATE`：一个日期。

*   `TIME`：一个时间规范。

*   `TIMESTAMP`：一个由日期和一天中的时间组成的时间戳。范围从 1970 年 1 月 1 日午夜过后一秒到 2038 年 1 月 19 日 03:14:07 UTC。可以在括号中指定为秒添加的小数位数，例如 `TIMESTAMP(3)` 表示毫秒精度。

*   `DATETIME`：类似于时间戳，但支持从公元 1000 年 1 月 1 日午夜到公元 9999 年 12 月 31 日结束的范围。可以在括号中指定为秒添加的小数位数，例如 `DATETIME(3)` 表示毫秒精度。

*   `YEAR`：四位数的年份，例如 2018。

*   `BIT`：指定一个位值。

*   `BLOB`：用于存储二进制对象（即没有字符集的字节）。必须指定要索引的值的最大大小，例如 `BLOB(50)` 表示索引该值的前 50 个字节。不支持变体 `TINYBLOB`、`SMALLBLOB`、`MEDIUMBLOB` 和 `LONGBLOB`。

*   `TEXT`：用于存储字符串。这需要指定排序规则。必须指定要索引的值的最大大小，例如 `TEXT(50)` 表示索引该值的前 50 个字符。不支持变体 `TINYTEXT`、`SMALLTEXT`、`MEDIUMTEXT` 和 `LONGTEXT`。

*   `GEOJSON`：用于使用 GeoJSON 格式的空间值。使用此类型时，`required` 必须为 `True`，并且可以设置 `options` 和 `srid` 元素。GeoJSON 格式仅支持空间索引。使用 `ST_GeomFromGeoJSON()` 函数（ [`https://dev.mysql.com/doc/refman/en/spatial-geojson-functions.html#function_st-geomfromgeojson`](https://dev.mysql.com/doc/refman/en/spatial-geojson-functions.html#function_st-geomfromgeojson) ）从文档中提取 GeoJSON 值。`options` 和 `srid` 值是该函数支持的值。

值得注意的是，类型本身不能是 JSON；仅支持标量类型。



### 提示

若想深入了解索引规范的更多要求，请参阅 MySQL Connector/Python 中 `mysqlx/lib/mysqlx/statement.py` 文件内的 `CreateCollectionIndexStatement` 类，以及 MySQL 服务器源码中 `plugin/x/src/admin_cmd_index.cc` 文件里的 `Admin_command_index::Index_field::create()` 方法。

本节稍后会给出创建索引的示例。接下来的讨论将依次介绍这四种方法，首先从创建集合的任务开始。

#### 创建集合

使用 `create_collection()` 方法创建集合，该方法将集合名称作为第一个参数或 `name` 关键字参数。还有一个可选的第二个参数 `reuse`，默认值为 `False`。如果 `reuse` 为 `False`，则集合不能已存在，否则会引发 `ProgrammingError` 异常。如果 `reuse` 为 `True`，则当集合不存在时会创建它；否则，将返回现有的集合。大多数情况下，最好将 `reuse` 保留为其默认值，这样就能知道是否存在同名的现有集合。否则，很容易出现细微的错误。

以下示例展示了如何在 `py_test_db` 模式中创建集合 `my_docs`：

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
# 重置 py_test_db 模式
db.drop_schema("py_test_db")
schema = db.create_schema("py_test_db")
docs = schema.create_collection("my_docs")
db.close()
```

该示例首先删除 `py_test_db` 模式，以确保从一个空模式开始。`create_collection()` 方法返回一个集合对象，因此可以立即开始工作。

在 `mysql` 命令行客户端中使用 `SHOW CREATE TABLE` 语句显示表定义会很有趣：

```
mysql> SHOW CREATE TABLE py_test_db.my_docs\G
*************************** 1\. row ***************************
Table: my_docs
Create Table: CREATE TABLE `my_docs` (
`doc` json DEFAULT NULL,
`_id` varbinary(32) GENERATED ALWAYS AS (json_unquote(json_extract(`doc`,_utf8mb4'$._id'))) STORED NOT NULL,
PRIMARY KEY (`_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

这是在创建任何二级索引之前，文档存储中集合的标准表定义。`doc` 列是文档（使用 JSON 数据类型）。`_id` 列是一个生成列，用于从 `doc` 列中提取 `_id` 对象。`_id` 列被用作主键。

这也展示了如何在文档中的值上创建索引。对于每个索引，都会创建一个生成列并用于索引。虽然主键必须是存储生成列，但对于二级索引，可以使用虚拟列。虚拟列的优点是不需要任何存储空间，而是在需要时进行计算。然而，索引仍然占用与存储列相同的空间。你很快就会看到如何为集合创建额外的索引。

### 提示

要了解更多关于生成列的信息，请参阅 *MySQL 服务器参考手册* 中的 [`https://dev.mysql.com/doc/refman/en/create-table-generated-columns.html`](https://dev.mysql.com/doc/refman/en/create-table-generated-columns.html) 和 [`https://dev.mysql.com/doc/refman/en/create-table-secondary-indexes.html`](https://dev.mysql.com/doc/refman/en/create-table-secondary-indexes.html)。

`create_collection()` 方法始终将字符集设置为 utf8mb4；但请注意，JSON 数据类型存储为 BLOB（即不带字符集的二进制数据）。主键始终是一个（最多）32 字符长的二进制字符串，存储在文档内的 `_id` 对象中，并通过生成列检索，以便 MySQL 对其进行索引。

对于现有的集合，最好使用 `get_collection()` 或 `get_collections()`。接下来看看它们是如何工作的。

#### 检索单个集合

检索集合的最简单情况就是根据名称获取一个集合，这可以通过 `get_collection()` 方法完成。这使得控制获取哪些集合变得容易，并且可以轻松地为它们分配有意义的变量名。

例如，考虑检索上一个示例中创建的 `my_docs` 集合。可以使用以下代码完成：

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
schema = db.create_schema("py_test_db")
docs = schema.get_collection("my_docs")
print("Name of collection: {0}".format(
docs.name))
db.close()
```

这个示例中唯一的新内容是使用 `get_collection()` 方法检索集合并将结果赋值给 `docs` 变量的那一行。使用集合对象的 `name` 属性打印集合名称：

```
Name of collection: my_docs
```

如果需要检索多个集合，那么一次调用获取所有集合会很有用。这可以通过 `get_collections()` 实现，接下来将展示这一点。

#### 检索模式中的所有集合

在某些情况下，应用程序可能会使用多个集合。一种解决方案是使用 `get_collection()` 逐个检索集合。不过，还有另一种方法。

另一种方法是使用 `get_collections()` 方法，该方法以列表形式返回所有集合。这是集合的 `name` 属性变得非常有用的场景之一，因为否则无法知道哪个集合对象包含哪些文档。

以下代码展示了检索一个包含两个集合的模式中的集合的示例。此示例与前两个类似，但首先删除模式以从头开始。示例代码如下：

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
# 重新初始化 py_test_db 模式
db.drop_schema("py_test_db")
schema = db.create_schema("py_test_db")
# 创建两个集合
schema.create_collection("employees")
schema.create_collection("customers")
# 获取所有集合并打印它们的
# 名称
collections = schema.get_collections()
for collection in collections:
print("Collection name: {0}".format(
collection.name))
# 使用集合名称作为键，集合
# 作为值创建索引
coll_dict = {
collection.name: collection
for collection in collections
}
db.close()
```

在模式中设置了 `employees` 和 `customers` 两个集合之后，使用 `get_collections()` 方法检索这两个集合。然后代码遍历这些集合并打印每个集合的名称。此外，还使用集合名称作为键创建了一个字典。这使得以后更容易检索特定的集合。例如，可以通过引用 `coll_dict["employees"]` 来使用 `employees` 集合。程序的输出是：

```
Collection name: customers
Collection name: employees
```

下一个集合操作方法是用 `drop_collection()` 方法，用于删除不再需要的集合。



#### 删除集合

当应用程序不再需要某个集合时，可以通过模式（schema）对象上的 `drop_collection()` 方法将其删除。该方法接受要删除的集合名称作为参数。如果该集合不存在，`drop_collection()` 会静默忽略。

以下示例将删除本章中使用过的所有三个集合：

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
# 重新初始化 py_test_db 模式
schema = db.get_schema("py_test_db")
# 删除本节中使用过的所有三个集合
schema.drop_collection("my_docs")
schema.drop_collection("employees")
schema.drop_collection("customers")
# 为保险起见，同时删除模式
db.drop_schema("py_test_db")
db.close()
```

由于 `drop_schema()` 会删除模式中的所有集合（和表），因此 `drop_collection()` 的调用是多余的，但它们展示了如何逐个删除集合。

与 SQL 查询一样，通过添加索引可以大幅提升针对文档集合的查询性能。这将在下一节中介绍。

#### 创建索引

索引为被索引的值提供搜索树，这些值关联着包含它们的实际文档。与扫描所有文档并逐一检查它们是否满足条件相比，这能更快地查找特定值。

### 注意

还有其他类型的索引，例如全文索引。在撰写本文时，集合仅支持 B-Tree（“普通”）和 R-Tree（空间）索引。

为集合创建索引比常规 SQL 表稍微复杂一些，因为除了索引定义本身之外，还需要定义如何从文档中检索值以及这些值代表什么。这是使用无模式数据存储所付出的代价。

可以使用集合对象的 `create_index()` 方法来定义索引。该方法的完整定义已在前面讨论过，此处不再重复。相反，让我们看一个示例。清单 7-1 展示了一个创建集合并添加三个索引的示例。

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
# 在 py_test_db 模式中重新初始化 employees 集合
schema = db.create_schema("py_test_db")
schema.drop_collection("employees")
employees = schema.create_collection(
"employees")
# 定义将用于索引的三个字段。
field_name = {
"field"     : "$.Name",
"type"      : "TEXT(60)",
"required"  : True,
"collation" : "utf8mb4_0900_ai_ci",
}
field_office_location = {
"field"     : "$.Office.Location",
"type"      : "GEOJSON",
"required"  : True,
"options"   : 1,
"srid"      : 4326,
}
field_birthday = {
"field"     : "$.Birthday",
"type"      : "DATE",
"required"  : False,
}
# 在员工姓名上创建普通索引
index_name = "employee_name"
index_def =   {
"fields" : [
field_name
],
"type"   : "INDEX",
}
index = employees.create_index(
index_name, index_def)
index.execute()
print(
"索引已创建: {0}".format(index_name)
)
# 为员工工作地点创建空间索引
index_name = "employee_office_location"
index_def =   {
"fields" : [
field_office_location
],
"type"   : "SPATIAL",
}
employees.create_index(
index_name, index_def
).execute()
print(
"索引已创建: {0}".format(index_name)
)
# 在员工生日和姓名上创建普通索引
index_name = "employee_birthday_name"
index_def =   {
"fields" : [
field_birthday,
field_name
],
"type"   : "INDEX",
}
index = employees.create_index(
index_name, index_def)
index.execute()
print(
"索引已创建: {0}".format(index_name)
)
db.close()
清单 7-1
为集合创建索引
```

该示例首先重新初始化集合。这确保了即使示例多次执行，添加索引的起点也是相同的。然后定义了将用于索引的三个字段（SQL 语言中的列）。这允许你根据需要重用它们。在此例中，你要求员工必须设置姓名和办公地点，但生日是可选的。

创建的第一个索引位于 `Name` 字段上。这是一个普通索引，并且你指定应使用 `utf8mb4_0900_ai_ci` 排序规则。索引宽度设置为 60 个字符。别担心；长度超过 60 个字符的姓名仍然受支持。只是索引仅考虑前 60 个字符。`create_index()` 创建的对象存储在 `index` 变量中，实际的索引创建通过 `index.execute()` 执行。

第二个索引是员工工作办公室位置的空间索引。使用了 `options` 和 `srid` 的默认值。在此例中，索引的执行与索引的定义结合在了一起。

第三个索引结合了员工的生日和姓名。这允许你同时根据生日和姓名进行搜索。当应用多个条件时，将多个字段组合到一个索引中可以是提高查询性能的有效方法。

对于这三个索引中的每一个，在索引创建后都会打印一条确认消息：

```
索引已创建: employee_name
索引已创建: employee_office_location
索引已创建: employee_birthday_name
```



### 提示

如果你将最后一个索引创建为 (`Name`, `Birthday`)，那么仅基于名称的索引就会变得多余，因为仅按名称搜索完全可以通过组合索引来实现。这是因为 MySQL 允许你单独使用 B-tree 索引的左前缀进行搜索。组合多个字段时的另一个考虑因素是，将选择性最高的值放在第一位才能获得最佳性能。

查看执行示例后得到的表定义会很有意思。略微重新格式化后的输出如下：

```
mysql> SHOW CREATE TABLE py_test_db.employees\G
*************************** 1\. row ***************************
Table: employees
Create Table: CREATE TABLE `employees` (
`doc` json DEFAULT NULL,
`_id` varbinary(32) GENERATED ALWAYS AS
(json_unquote(json_extract(`doc`,_utf8mb4'$._id')))
STORED NOT NULL,
`$ix_t60_r_4CB1E32CCBE4FE2585D3C8F059CB3A909FC536B7` text
GENERATED ALWAYS AS
(json_unquote(json_extract(`doc`,_utf8mb4'$.Name')))
VIRTUAL NOT NULL,
`$ix_gj_r_E933A4A981E8AB89AF33A3DB0B1D45F8E76A6E38` geometry
GENERATED ALWAYS AS
(st_geomfromgeojson(
json_extract(`doc`,_utf8mb4'$.Office.Location'),1,4326)
) STORED NOT NULL /*!80003 SRID 4326 */,
`$ix_d_CAA21771B5BB2089412F3D426AF25DEE3EDD1B76` date
GENERATED ALWAYS AS
(json_unquote(json_extract(`doc`,_utf8mb4'$.Birthday')))
VIRTUAL,
PRIMARY KEY (`_id`),
SPATIAL KEY `employee_office_location`
(`$ix_gj_r_E933A4A981E8AB89AF33A3DB0B1D45F8E76A6E38`),
KEY `employee_name`
(`$ix_t60_r_4CB1E32CCBE4FE2585D3C8F059CB3A909FC536B7`(60)),
KEY `employee_birthday_name`
(`$ix_d_CAA21771B5BB2089412F3D426AF25DEE3EDD1B76`,
`$ix_t60_r_4CB1E32CCBE4FE2585D3C8F059CB3A909FC536B7`(60))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

诚然，最引人注目的是生成列那些难以阅读的名称。它们是自动生成的，以确保唯一性，但可以很容易地被 X DevAPI 使用。这些名称取决于字段定义，因此对于相同的提取字段，它们将保持不变。这样，当同一个字段在多个索引中使用时，就不会被重复添加。在这个例子中，员工姓名被用于两个索引，但提取它的方式只定义了一次。

另一件事是，对于这些新的二级索引，生成列带有 `VIRTUAL` 子句。这意味着这些值实际上并不存储在表中，而是在需要时才获取。这节省了磁盘空间。

`create_index()` 的对应方法是 `drop_index()`，接下来将讨论它。

#### 删除索引

删除索引比创建索引简单得多。只需要调用集合的 `drop_index()` 方法，并传入要删除的索引名称即可。MySQL 随后会负责删除该索引，并且如果该索引中的生成列不再被其他索引需要，它们也会被一并删除。

清单 7-2 展示了一个删除 `employee_name` 索引的示例，该索引是前一个示例中创建的索引之一。

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
# Reinitialize employees collection in
# the py_test_db schema
schema = db.get_schema("py_test_db")
employees = schema.get_collection(
"employees")
# Drop the index on the Name field.
employees.drop_index("employee_name")
print("Index employee_name has been dropped")
db.close()
Listing 7-2
Dropping an Index
```

在这个例子中，只需调用 `drop_index()` 方法即可删除索引。脚本的输出是：

```
Index employee_name has been dropped
```

留给读者的一个练习是，比较删除索引前后 `SHOW CREATE TABLE py_test_db.employees\G` 的输出，以确认 `Name` 字段仍然被提取。第二个练习是修改示例，同时删除 `employee_birthday_name` 索引，并观察 `Name` 和 `Birthday` 生成列是否被移除。

至此，我们完成了对操作集合（不考虑集合中存储的文档）的可用方法的介绍。在继续讨论查询执行之前，还有一些额外的方法需要考虑。

### 其他集合方法与属性

`mysqlx.Collection` 类包含一些方法和三个属性，这些在处理集合对象时可能会很有用。它们与之前讨论的模式（schema）的方法和属性非常相似，因此这里只做简要介绍。

可以返回集合信息的方法列于表 7-4 中。返回的对象与 `mysqlx` 模块相关。这些方法都不接受任何参数。

表 7-4

集合实用方法

| 方法 | 返回对象 | 描述 |
| --- | --- | --- |
| `exists_in_` `databas` `e` |   | 根据集合是否存在，返回 `True` 或 `False`。 |
| `get_` `connectio` `n` | `connection.Connection` | 返回底层的连接对象。 |
| `get_` `nam` `e` |   | 返回集合的名称。这与 `name` 属性相同。 |
| `get_` `schem` `a` | `crud.Schema` | 返回集合所在模式（schema）的对象。这与 `schema` 属性相同。 |
| `get_` `session` | `connection.Session` | 返回会话（session）的对象。这与 session 属性相同。在 8.0.12 版本中添加。 |

从返回名称和模式的方法描述中可以看出，还有三个属性。`name` 属性是集合的名称，`schema` 属性保存模式对象，而 session 属性（在 8.0.12 及更高版本中可用）保存会话对象。

由于集合的实用方法和属性与模式的基本相同，接下来让我们继续执行一些查询。



## 查询 – CRUD

处理数据最有趣的部分就是执行查询。现在你已经了解了如何使用会话、模式和集合，就可以开始使用会话来调用 API 的 NoSQL 部分了。该实现基于 CRUD（创建、读取、更新、删除）原则构建，接下来的四个小节将依次介绍这四个操作。

在深入探讨之前，有必要从宏观层面了解一下 CRUD 方法。它们汇总在表 7-5 中。返回的对象与 `myqslx` 模块相关。

**表 7-5**

**集合对象的 CRUD 方法**

| 方法 | 参数 | 返回对象 | 描述 |
| --- | --- | --- | --- |
| `ad` `d` | 文档列表 | `Statement.AddStatement` | 准备将字典列表中的文档添加进去。每个字典都是一个文档。 |
| `add_or_replace_` `on` `e` | `doc_id` | `Result.Result` | 对文档进行更新插入操作，因此如果文档 ID 存在，则替换现有文档；否则，将其作为新文档添加。 |
| `doc` |
| `coun` `t` |   |   | 以整数形式返回集合中的文档数量。 |
| `fin` `d` | `condition` | `Statement.FindStatement` | 准备一个查找语句，返回与条件匹配的文档。 |
| `modif` `y` | `condition` | `Statement.ModifyStatement` | 准备一个修改语句，更新与条件匹配的文档。在 8.0.12 及更高版本中，条件是必填的。 |
| `remov` `e` | `condition` | `Statement.RemoveStatement` | 准备一个删除语句，删除与条件匹配的文档。 |
| `remove_` `on` `e` | `doc_id` | `result.Result` | 删除具有指定文档 ID 的文档。 |
| `replace_` `on` `e` | `doc_id` | `result.Result` | 用新文档更新具有指定文档 ID 的文档。 |
| `doc` |

从表中可以看出，CRUD 方法使用了一些常见的参数：

*   **文档**：这是一个描述 JSON 文档的字典。

*   **文档 ID**：这是文档的唯一键。

*   **条件**：这相当于 SQL 中的 `WHERE` 子句，用于定义搜索文档时要使用的过滤器。

### 注意

当然，实际情况比这三种参数类型所暗示的要复杂得多。例如，可以对读取请求的结果进行排序。你很快就会学到如何做到这一点。

对于某些方法，会直接返回一个结果对象。它将包含有关所执行操作的信息。其余方法（`count()` 除外）会返回 `statement` 模块中某个类的对象。在执行操作之前，你需要调用返回的语句对象的 `execute()` 方法，然后 `execute()` 会返回一个结果对象。

是时候停止空谈，直接深入并创建一些文档了。这意味着你需要了解 CRUD 中的创建部分。

## CRUD：创建

处理存储在数据库中的数据的第一步是创建数据。在集合中存在数据之前，没有什么可查询或修改的。因此，你的第一个任务是向集合中填充一些数据。本节中插入的数据是后续文档存储 CRUD 讨论的基础。

有两种方法可以向集合中添加数据：`add()` 和 `add_or_replace_one()`。本节将讨论 `add()` 方法，而 `add_or_replace_one()` 将推迟到“CRUD：更新”部分讨论，因为它既可以用于添加新数据，也可以用于更新现有数据。

`add()` 方法接受零个或多个文档作为参数。每个文档都使用 Python 字典定义，这自然就形成了一个 JSON 文档。当在同一个 `add()` 调用中插入多个文档时，可以将它们作为列表或元组提供，也可以通过指定多个参数来提供。

`add()` 方法返回一个 `mysqlx.statement.AddStatement` 对象。其中最重要的两个方法是 `add()` 和 `execute()`。这些方法汇总在表 7-6 中。

**表 7-6**

**处理添加语句的方法**

| 方法 | 参数 | 描述 |
| --- | --- | --- |
| `add` | `*values` | 将值中指定的文档添加到添加语句中。 |
| `execut` `e` |   | 通过将值提交给 MySQL 服务器来执行添加语句。 |

`AddStatement.``add()` 方法可用于向语句中添加更多文档，而 `AddStatement.execute()` 则将文档发送到文档存储。所有添加的文档将作为一个语句发送。

将要插入的数据可在本书源代码中的 `cities.py` 文件中找到。该文件在 `cities` 字典中包含了 15 个澳大利亚城市的数据。文件的开头是

```
cities = {
"Sydney": {
"Name"           : "Sydney",
"Country_capital": False,
"State_capital"  : True,
"Geography": {
"Country" : "Australia",
"State"   : "New South Wales",
"Area"    : 12367.7,
"Location": "{'Type': 'Point', 'Coordinates': [151.2094, -33.8650]}",
"Climate" : {
"Classification"      : "humid subtropical",
"Mean_max_temperature": 22.5,
"Mean_min_temperature": 14.5,
"Annual_rainfaill"    : 1222.7
},
},
"Demographics": {
"Population": 5029768,
"Median Age": 36
},
"Suburbs": [
"Central Business District",
"Parramatta",
"Bankstown",
"Sutherland",
"Chatswood"
]
},
...
```

代码清单 7-3 展示了一个示例，其中三次使用 `add()` 方法将城市插入到新创建的集合中。第一次使用 `add()` 插入单个城市，第二次在一个 `add()` 调用中插入两个城市，第三次通过多次调用 `add()` 来创建一个大的语句，从而插入多个城市。

```
import mysqlx
from config import connect_args
from cities import cities
db = mysqlx.get_session(**connect_args)
schema = db.create_schema("py_test_db")
# 重新初始化城市集合
schema.drop_collection("city")
city_col = schema.create_collection("city")
# 插入单个城市
sydney = cities.pop("Sydney")
db.start_transaction()
result = city_col.add(sydney).execute()
db.commit()
items = result.get_affected_items_count()
print("1: Number of docs added: {0}"
.format(items))
ids = result.get_generated_ids()
print("1: Doc IDs added: {0}".format(ids))
print("")
# 在一次调用中插入两个城市
melbourne = cities.pop("Melbourne")
brisbane  = cities.pop("Brisbane")
data = (melbourne, brisbane)
db.start_transaction()
result = city_col.add(data).execute()
db.commit()
items = result.get_affected_items_count()
print("2: Number of docs added: {0}"
.format(items))
ids = result.get_generated_ids()
print("2: Doc IDs added: {0}".format(ids))
print("")
# 通过逐个将城市添加到语句对象中
# 来插入其余城市。
db.start_transaction()
statement = city_col.add()
for city_name in cities:
statement.add(cities[city_name])
result = statement.execute()
db.commit()
items = result.get_affected_items_count()
print("3: Number of docs added: {0}"
.format(items))
print("")
db.close()
代码清单 7-3
向集合中添加数据
```

该示例首先确保 `py_test_db` 模式中的 `city` 集合不存在，然后创建它。接着，它添加了从 `cities.py` 文件导入的城市。

第一个要插入的城市是悉尼。这是通过单独插入该城市来完成的。该命令被链式调用，以便在一行代码中完成所有工作，结果是一个 `result.Result` 对象。请注意，该调用是如何被 `db.start_transaction()` 和 `db.commit()` 调用包裹的。由于 `autocommit` 的值继承自 MySQL 服务器的全局设置，因此显式添加事务是最安全的做法。



### 注意

与往常一样，在提交数据之前，你应该检查是否发生了任何警告或错误。为了使示例更易于阅读，此处省略了对警告和错误的处理。第 9 章将详细介绍如何检查警告和错误。

接下来，插入墨尔本和布里斯班这两个城市。这是通过创建一个包含文档的元组，并将该元组传递给 `add()` 方法来实现的。这些文档也可以作为两个参数添加，例如：

```
result = city_col.add(
melbourne, brisbane
).execute()
```

最后，添加其余的城市。这是通过首先创建 `AddStatement` 对象，然后遍历剩余的城市，并逐个添加它们来完成的。最后，调用 `AddStatement.` `execute()` 方法，通过一次数据库调用插入所有城市。

执行该示例的输出类似于以下示例：

```
1: Number of docs added: 1
1: Doc IDs added: ['00005af3e4f7000000000000008f']
2: Number of docs added: 2
2: Doc IDs added: ['00005af3e4f70000000000000090', '00005af3e4f70000000000000091']
3: Number of docs added: 12
```

实际的文档 ID 会有所不同，因为它们是自动生成的。`city` 集合现在有 15 个澳大利亚城市可供查询，是时候看看读取操作了。

## CRUD：读取

对于大多数数据库来说，大部分查询都是读取查询（不修改任何数据的查询）。这些查询是本节的讨论主题。

有两种方法可以从集合中读取数据而不更改文档存储中的任何数据：`count()` 和 `find()`。`count()` 方法是最简单的，因为它只返回集合中文档的数量（整数）。`find()` 方法更复杂，因为它支持条件（SQL 语言中的 `WHERE` 子句）、排序、返回文档等功能。

`find()` 方法返回一个 `mysqlx.statement.FindStatement` 对象。这是主要的构建块，可以通过调用 `FindStatement` 的方法来修改查询。每个修饰方法都返回 `FindStatement` 对象本身，因此可以进一步修改。最终形成一个定义查询的方法调用链，并且可以使用 `execute()` 方法来提交查询。表 7-7 显示了可用于修改语句的 `FindStatement` 方法。这些方法按照通常调用的顺序排列。

表 7-7

修改查找语句的方法

| 方法 | 参数 | 描述 |
| --- | --- | --- |
| `field` `s` | `*fields` | 定义要包含在结果中的字段。每个字段可以是使用与 SQL 相同语言的表达式。 |
| `group_` `b` `y` | `*fields` | 描述对于涉及聚合函数的查询，应按哪些字段进行分组。 |
| `havin` `g` | `condition` | 描述在查询的其他部分（排序除外）解析后，如何过滤结果。这使得它对于按聚合函数的值进行过滤非常有用。 |
| `sor` `t` | `*sort_clauses` | 描述如何对结果进行排序。 |
| `limi` `t` | `row_count``offset=0` | 第一个参数设置要返回的最大文档数。第二个可选参数定义偏移量。默认偏移量为 0。**注意：** 偏移量参数在 8.0.12 版本中已弃用，并将在后续版本中移除。取而代之的是引入了 `offset()` 方法来设置偏移量。 |
| `offset` | `offset` | 设置要返回的行的偏移量。在 8.0.12 版本中添加。 |
| `lock_` `exclusiv` `e` |   | 使该语句获取排他锁。一次只能有一个语句持有排他锁。如果文档将在同一事务中稍后更新，请使用此方法。 |
| `lock_` `share` `d` |   | 使该语句获取共享锁。这可以防止其他语句修改匹配的文档，但其他语句可以读取这些文档。 |
| `bin` `d` | `*args` | 第一个参数提供要替换的参数的名称。第二个参数提供值。为每个参数调用一次 `bind()`。 |
| `execut` `e` |   | 执行查找语句。 |

调用查询修改方法的顺序并不重要，但建议在整个程序中保持相同的顺序，以便更容易地一眼确定查询是如何被修改的。

示例 7-4 展示了一个示例，首先确定 `city` 集合中城市的总数。然后，它显示了集合中拥有最多城市的州。结果按州的城市数量排序，并限制最多返回三个州。

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
schema = db.create_schema("py_test_db")
city_col = schema.get_collection("city")
# 使用 count() 方法获取
# 城市总数。
num_cities = city_col.count()
print("城市总数: {0}"
.format(num_cities))
print("")
statement = city_col.find(   "Geography.Country = :country") \
.fields("Geography.State AS State",
"COUNT(*) AS NumCities") \
.group_by("Geography.State") \
.having("COUNT(*) > 1") \
.sort("COUNT(*) DESC") \
.limit(3)
result = statement.bind(
"country", "Australia"
).execute()
states = result.fetch_all()
print("结果中的州数量: {0}"
.format(result.count))
print("")
print("{0:15s}   {1:8s}"
.format("州", "# 城市"))
print("-"*26)
for state in states:
print("{State:15s}       {NumCities:1d}"
.format(**state))
db.close()
示例 7-4
查询 city 集合
```

除了新的语法之外，这个示例很直接。使用集合的 `count()` 方法来获取总行数。然后定义查询。你要求查询按 `Geography.Country` 元素进行过滤，要过滤的值由一个占位符（:country）占据，该占位符稍后在 `bind()` 方法中被设置为 Australia。该查询将返回 `Geography.State` 元素并将其重命名为 `State`，每个州的城市数量作为 `NumCities` 返回。

由于字段既包含聚合函数（`COUNT()`）又包含非聚合字段（`Geography.State`），因此还需要定义按什么分组。这是通过调用 `group_by()` 方法完成的。此外，在此例中，你选择进行过滤，以便只包含拥有多个城市的州；这是使用 `having()` 方法完成的。

最后，你告诉文档存储，你希望按州的城市数量降序排序结果，并且你最多希望返回三个州（拥有最多城市的三个州）。此时，该语句保存在 `statement` 变量中。在这种情况下，这并不重要，但通过在执行时指定绑定参数，可以重用该查询。


### 提示

如果语句对象存储在变量中，则可以多次执行同一查询。通过将 `bind()` 调用延迟到执行时，可以使用不同的值重复使用同一查询模板。以下是在修改文档时重复使用查找查询的示例。

查询执行后，使用 `fetch_all()` 获取行。这还会将结果的 `count` 属性设置为结果中的文档数量。程序的输出为

```
Total number of cities: 15
Num states in result: 3
State             # Cities

Queensland            5
New South Wales       3
Victoria              2
```

`city` 集合中所有城市的位置已知。作为第二个示例，我们来看看如何使用地理数据。清单 7-5 展示了一个查找所有城市、计算到悉尼的距离，并按距离远近排序（从最近的城市开始）的示例。悉尼本身将被跳过，因为它不提供任何信息。

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
schema = db.get_schema("py_test_db")
city_col = schema.get_collection("city")
# 获取悉尼的位置
statement = city_col.find("Name = :city")
statement.fields(
"Geography.Location AS Location")
statement.bind("city", "Sydney")
result = statement.execute()
sydney = result.fetch_one()
# 定义将 GeoJSON 格式的位置
# 转换为 MySQL 中使用的二进制格式的公式
to_geom = "ST_GeomFromGeoJSON({0})"
sydney_geom = to_geom.format(
sydney["Location"])
other_geom = to_geom.format(
"Geography.Location")
distance = "ST_Distance({0}, {1})".format(
sydney_geom, other_geom)
statement = city_col.find("Name != 'Sydney'")
statement.fields(
"Name",
"Geography.State AS State",
distance + " AS Distance"
)
statement.sort(distance)
result = statement.execute()
cities = result.fetch_all()
print("{0:14s}   {1:28s}   {2:8s}"
.format("City", "State", "Distance"))
print("-"*56)
for city in cities:
# 将距离转换为公里
distance = city["Distance"]/1000
print("{Name:14s}   {State:28s}"
.format(**city)
+ "     {0:4d}"
.format(int(distance))
)
db.close()
清单 7-5
查询地理数据
```

此示例的基础与上一个示例相同。有趣的部分在于使用了两个 MySQL 几何函数。`ST_GeomFromGeoJSON()` 函数用于将 GeoJSON 坐标转换为 MySQL 内部使用的二进制几何格式。`ST_Distance()` 函数则计算两点之间的距离，并考虑空间参考系统；此处使用默认值，即地球。程序的输出如清单 7-6 所示。

```
City             State                          Distance

Wollongong       New South Wales                    69
Newcastle        New South Wales                   116
Canberra         Australian Capital Territory      249
Gold Coast       Queensland                        681
Melbourne        Victoria                          714
Brisbane         Queensland                        730
Geelong          Victoria                          779
Sunshine Coast   Queensland                        819
Hobart           Tasmania                         1056
Adelaide         South Australia                  1164
Townsville       Queensland                       1676
Cairns           Queensland                       1960
Darwin           Northern Territory               3145
Perth            Western Australia                3297
清单 7-6
清单 7-5 中示例程序的输出
```

添加和检索数据涵盖了数据库的许多用例，但如果数据不再是最新的，该怎么办？让我们来看看如何更新数据库中的数据。

## CRUD：更新

在 CRUD 中，更新部分用于修改现有数据，即更改一个或多个字段的值，或添加、删除字段。例如，当城市人口因移民、出生和死亡而发生变化时，更新其人口数据。本节将探讨可用于实现此目的的方法。

在 MySQL Connector/Python X DevAPI 的文档存储中，有三种方法可用于修改数据：

*   `add_or_replace_one()`：用于更新插入文档。例如，如果存在具有相同文档 ID 的文档，则将其替换；否则，将添加一个新文档。

*   `modify()`：更新现有文档。文档的查找方式与读取查询过滤文档的方式相同。

*   `replace_one()`：替换具有给定文档 ID 的文档。

由于 `add_or_replace_one()` 和 `replace_one()` 方法非常相似，我们将一起讨论它们，然后再讨论 `modify()` 方法。

### 替换文档

`add_or_replace_one()` 和 `replace_one()` 之间的区别在于，如果不存在具有指定 ID 的文档，会发生什么情况。`add_or_replace_one()` 方法会添加一个新文档，而 `replace_one()` 方法则不会执行任何操作。

清单 7-7 展示了一个示例，其中将 Geelong 的文档替换为人口更改为 193000 的文档。之后，它尝试替换一个具有不存在文档 ID 的文档。

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
schema = db.get_schema("py_test_db")
city_col = schema.get_collection("city")
# 获取 Geelong 的当前文档
db.start_transaction()
result = city_col.find("Name = :city_name") \
.bind("city_name", "Geelong") \
.lock_exclusive() \
.execute()
geelong = result.fetch_one()
# 获取 Geelong 的文档 ID 并
# 更新人口
geeling_id = geelong["_id"]
geelong["Demographics"]["Population"] = 193000
# 更新插入文档
result = city_col.add_or_replace_one(
geeling_id, geelong)
print("Number of affected docs: {0}"
.format(result.get_affected_items_count()))
# 尝试使用同一文档
# 更改一个不存在的 ID
result = city_col.replace_one(
"No such ID", geelong)
print("Number of affected docs: {0}"
.format(result.get_affected_items_count()))
# 将数据恢复到更改前的状态
db.rollback()
db.close()
清单 7-7
更新插入文档并尝试替换一个文档
```

该示例首先检索 Geelong 的现有文档。它用于获取文档 ID，并作为新文档的基础。这也是获取排他锁的一个示例，因此在事务完成之前，其他任何人都无法访问该文档。使用 `add_or_replace_one()` 方法将新文档更新插入到文档存储中。之后，对同一个文档使用 `replace_one()` 方法，但针对一个不存在的文档 ID。对于这两种用法，都会打印受影响的文档数量。输出为

```
Number of affected docs: 2
Number of affected docs: 0
```

`add_or_replace_one()` 调用的结果显示有两个文档受到影响。这是怎么回事？这是因为更新插入的实现方式。首先，尝试插入新文档。如果存在重复文档，则更新现有文档（在 SQL 中相当于 `INSERT ... ON DUPLICATE KEY UPDATE ...` 语句）。如果文档不存在，则只会影响一个文档。另一方面，`replace_one()` 不会影响任何文档；它既没有插入新文档，也没有更新现有文档。

### 注意

不要将 `replace_one()` 视为 SQL 的 `REPLACE` 语句。`replace_one()` 在 SQL 中等效的语句是带有主键 `WHERE` 子句的 `UPDATE`。

如果你只想更新已更改的字段，而不是整个文档，则需要使用 `modify()` 方法。


### 修改文档

前面讨论的两种替换方法都是替换整个文档。对于示例集合中相对较小的文档来说，这没什么大问题，但对于较大的文档，很快就会变得效率低下。此外，这两种替换方法一次只能修改一个文档，这使得更新一个国家内的所有城市或一个集合中的所有文档变得很繁琐。

这时就需要用到 `modify()` 方法。它支持像读取查询那样指定一个条件来指明要修改哪些文档，并且修改可以基于现有值进行。`modify()` 方法返回一个 `mysqlx.statement.ModifyStatement` 对象，与 `find()` 返回的语句对象类似，可用于定义完整的修改语句。表 7-8 列出了最重要的方法。

**表 7-8** 修改查询的方法

| 方法 | 参数 | 描述 |
| --- | --- | --- |
| `sor` `t` | `*sort_clauses` | 描述文档的排序依据。 |
| `limi` `t` | `row_count` | 该参数设置要修改的最大文档数。 |
| `array_` `appen` `d` | `doc_path` | 将值追加到文档中由 `doc_path` 指定的现有数组元素末尾。 |
| `value` |
| `array_` `inser` `t` | `field` | 将值插入到由 `field` 指定的数组中。 |
| `value` |
| `se` `t` | `doc_path` | 如果文档路径已存在，则更新该值；否则，使用给定值添加该字段。 |
| `value` |
| `patc` `h` | `Doc` | 添加或替换文档中包含的字段。它也支持移除现有字段。 |
| `unse` `t` | `*doc_paths` | 从文档中移除匹配的文档路径。 |
| `bin` `d` | `*args` | 第一个参数提供要替换的参数名称。第二个参数提供值。每个参数调用一次 `bind()`。 |
| `execut` `e` |   | 执行修改语句。 |

其中有几个方法与 `find()` 的方法相同，这并不奇怪，因为修改语句的首要任务是定位要更新的文档。与查找语句不同，它要求必须定义一个条件。否则，在 8.0.11 版本中会发生 `ProgrammingErrror` 异常：

```
mysqlx.errors.ProgrammingError: No condition was found for modify
```

在 MySQL Connector/Python 8.0.12 及更高版本中，创建修改语句时必须指定条件。否则会发生 TypeError 异常：

```
TypeError: modify() missing 1 required positional argument: 'condition'
```

这是一项安全功能，旨在防止因编码错误而意外更新所有文档。如果你确实需要修改所有文档，请添加一个始终计算为 `True` 的条件，例如：

```
collectoin.modify("True")
```

### 注意

修改语句必须有一个条件来指定要更新哪些文档。如果你确实想更新所有文档，请使用 `True` 作为条件；这也能明确你的意图，当你日后回顾代码时会很有帮助。

还有一些方法可以更改匹配文档的内容。让我们看一些使用其中几个方法的示例。

#### set() 和 unset()

修改文档最简单的方法是 `set()` 和 `unset()` 方法。`set()` 和 `unset()` 方法非常相似。`set()` 方法会更改指定字段的值。如果该字段不存在，则会添加它。新值可以是一个包含旧值的计算表达式。另一方面，`unset()` 方法会移除一个字段（如果存在的话）。

假设进行了一次人口普查，维多利亚州的数据显示人口增长了 10%。清单 7-8 展示了如何使用 `modify()` 方法进行更改。

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
schema = db.get_schema("py_test_db")
city_col = schema.get_collection("city")
db.start_transaction()
# 获取当前人口
statement = city_col.find(   "Geography.State = :state")
statement.fields("Name AS CityName",
"Demographics.Population AS Population")
statement.sort("Name")
statement.bind("state", "Victoria")
before = statement.execute()
# 更新维多利亚州城市的人口
# 使人口增加 10%
result = city_col.modify(   "Geography.State = :state") \
.set("Demographics.Population",
"FLOOR(Demographics.Population * 1.10)") \
.bind("state", "Victoria") \
.execute()
print("受影响的文档数: {0}"
.format(result.get_affected_items_count()))
print("")
after = statement.execute()
before_cities = before.fetch_all()
after_cities  = after.fetch_all()
print("{0:10s}   {1:¹⁷s}"
.format("城市", "人口"))
print("{0:10s}   {1:7s}   {2:7s}"
.format("", "之前", "之后"))
print("-"*30)
for before_city, after_city \
in zip(before_cities, after_cities):
print("{0:10s}   {1:7d}   {2:7d}"
.format(
before_city["CityName"],
int(before_city["Population"]),
int(after_city["Population"])
)
)
# 将数据恢复到更改前的状态
db.rollback()
db.close()
清单 7-8
使用 set() 一次修改多个文档
```

在修改维多利亚州的城市之前，定义了一个查找语句来获取城市名称及其人口。这用于获取修改语句执行前后的人口数据，以便确认结果是否符合预期。

该示例最有趣的部分是调用 `modify()` 以及后续定义更新的方法调用。`set()` 方法用于定义更新本身，新人口是根据旧人口计算得出的。请注意，`FLOOR()` 函数是如何包裹在计算新人口的表达式外部的。这是为了避免出现非整数人口。即使允许分数，也需要用括号将新值括起来，以表明应该使用 `Demographics.Population` 的值，而不是字面字符串 “Demographics.Population”。

执行修改语句后，再次读取人口数据，并打印城市修改前后的人口数据。最后，回滚事务，以便可以多次执行程序并获得相同的输出，如下所示：

```
受影响的文档数: 2
城市              人口
之前      之后

Geelong       192393    211632
Melbourne    4725316   5197847
```

接下来要讨论的两种修改方法是 `array_append()` 和 `array_insert()` 方法。



#### array_append() 与 array_insert()

顾名思义，`array_append()` 和 `array_insert()` 方法用于处理文档中的数组。虽然它们的用法相对有限，但在其擅长的领域表现出色。由于用法相似，因此将一并讨论。

尽管这两个方法的参数名称不同，但它们都接受相同的两个参数。这两个参数是：

*   要修改的数组元素的路径，或要插入值的位置
*   值

主要区别在于对指定元素执行的操作。`array_append()` 方法会将现有值替换为一个数组，该数组由现有值后跟新值组成。而 `array_insert()` 方法则将新元素插入到数组中的指定位置。

解释它们工作原理的最简单方式是展示一个示例。清单 7-9 使用这两种方法来修改悉尼的郊区。`array_append()` 方法用于将 *Central Business District* 郊区更改为一个数组，该数组以自身为第一个元素，以郊区内的地点数组为第二个元素。`array_insert()` 方法用于将 Liverpool 添加到郊区列表中。

```
import mysqlx
from config import connect_args
import pprint
printer = pprint.PrettyPrinter(indent=1)
db = mysqlx.get_session(**connect_args)
schema = db.get_schema("py_test_db")
city_col = schema.get_collection("city")
# 在事务内运行，以便
# 最后可以回滚更改。
db.start_transaction()
# 获取当前郊区、文档
# id 以及 Central Business
# District 在 Suburbs 数组中的索引。
statement = city_col.find("Name = :city_name")
statement.fields(
"_id",
"Suburbs",
"JSON_SEARCH("
+ "Suburbs,"
+ " 'one',"
+ " 'Central Business District')"
+ " AS Index")
statement.bind("city_name", "Sydney")
before = statement.execute().fetch_one()
print("更改前的郊区:")
print("-"*27)
printer.pprint(before["Suburbs"])
print("")
docid = before["_id"]
# 返回的索引包含 $ 符号
# 表示路径的起始，但
# 该路径是相对于 Suburbs 的，因此
# 在此使用中需要移除。
index = before["Index"][1:]
print("索引 = '{0}'\n"
.format(before["Index"]))
# 使用 array_append() 将
# Central Business District 郊区更改为
# 一个数组，包含其自身以及
# 该郊区内的部分地点。
modify = city_col.modify("_id = :id")
modify.array_append(
"Suburbs{0}".format(index),
["Circular Quay", "Town Hall"])
modify.bind("id", docid)
modify.execute()
after1 = statement.execute().fetch_one()
print("执行 array_append 后的郊区:")
print("-"*31)
printer.pprint(after1["Suburbs"])
print("")
# 重置数据
db.rollback()
# 使用 array_insert 添加 Liverpool 郊区
db.start_transaction()
num_suburbs = len(before["Suburbs"])
modify = city_col.modify("_id = :id")
modify.array_insert(
"Suburbs[{0}]".format(num_suburbs),
"Liverpool")
modify.bind("id", docid)
modify.execute()
after2 = statement.execute().fetch_one()
print("执行 array_insert 后的郊区:")
print("-"*31)
printer.pprint(after2["Suburbs"])
# 重置数据
db.rollback()
db.close()
清单 7-9
使用 array_append() 和 array_insert() 更新文档
```

示例的开头照常设置环境。然后读取悉尼现有的郊区，以及文档 ID 和 Central Business District 在郊区数组中的索引。

文档 ID 允许你在修改语句的过滤条件中使用它。通过文档 ID 查找文档始终是定位它的最有效方式。

Central Business District 元素的索引以 `$[0]`（数组中的第一个元素）的形式返回。美元符号表示文档的根，但由于你使用 `JSON_SEARCH()` 函数搜索了 `Suburbs` 数组，因此它是相对于 `Suburbs` 数组的，而不是文档的根。因此，为了使用该索引，需要移除美元符号。

### 提示

MySQL 中有几个 JSON 函数可用于搜索或处理 JSON 文档。它们通常围绕将 MySQL 用作文档存储时的需求而设计，但也有一些函数更侧重于 SQL 方面。有关 MySQL 中 JSON 函数的完整概述，请参阅 [`https://dev.mysql.com/doc/refman/en/json-functions.html`](https://dev.mysql.com/doc/refman/en/json-functions.html) 。

现在，你可以使用 `array_append()` 在郊区内部添加地点，并使用 `array_insert()` 添加 Liverpool 郊区。对于插入操作，路径设置为 `Suburbs[{0}]`，其中 `{0}` 被替换为更改前的郊区数量，以便将新郊区添加到末尾。在每个修改语句之后，事务都会回滚以重置数据。输出结果为：

```
更改前的郊区:

['Central Business District',
'Parramatta',
'Bankstown',
'Sutherland',
'Chatswood']
索引 = '$[0]'
执行 array_append 后的郊区:

[['Central Business District', ['Circular Quay', 'Town Hall']],
'Parramatta',
'Bankstown',
'Sutherland',
'Chatswood']
执行 array_insert 后的郊区:

['Central Business District',
'Parramatta',
'Bankstown',
'Sutherland',
'Chatswood',
'Liverpool']
```

输出结果清晰地显示了所做的更改（请参见输出中加粗的部分）。`array_append()` 将字符串 `'Central Business District'` 更改为数组 `['Central Business District', ['Circular Quay', 'Town Hall']]`。`array_insert()` 方法将 `'Liverpool'` 插入到现有数组的末尾。

现在，对于修改语句，只剩下 `patch()` 方法需要考虑了。



#### patch()

修改文档的最后一个方法是 `patch()` 方法。这是所有方法中最强大的，但一旦掌握要领，它却出奇地简单。在某种程度上，它的工作方式类似于用于修改源代码的 `patch` 命令，因此得名；然而，其语法并不相关。

对于参数提供的文档所匹配的每个 JSON 字段，`patch()` 方法会产生三种可能的结果：

*   **元素被移除**：当字段名称匹配，但补丁文档中该字段没有值时，会发生这种情况。

*   **元素被修改**：当字段匹配，且补丁文档中该字段有值时，会发生这种情况。

*   **元素被插入**：当字段不存在，但补丁文档中该字段有值时，会发生这种情况。

指定字段缺少值（以删除或不添加它）的方式取决于文档的指定方式。如果文档被指定为包含 JSON 文档的字符串，则通过写入 `null` 来指定缺少值。当文档被指定为字典时，使用 `None` 来表示没有值。

因此，要修补一个文档，你需要提供一个包含所需新值的新文档。然后 MySQL 会处理其余部分。这就是该方法的简便之处。

举个例子，考虑阿德莱德市。数据已经过时，因此是时候确定文档中存储字段的最新值了。城市面积和人口已经改变，但无法找到 `Median weekly individual income`（周个人收入中位数）的更新值，因此你决定删除该字段。描述补丁的文档就变成了

```
doc = {
"Geography": {
"Area": 3400
},
"Demographics": {
"Population": 1500000,
"Median weekly individual income": None
}
}
```

这相当直接，也很容易看出正在更改的内容。清单 7-10 展示了进行更改的完整示例。

```
import mysqlx
from config import connect_args
import pprint
printer = pprint.PrettyPrinter(indent=1)
db = mysqlx.get_session(**connect_args)
schema = db.get_schema("py_test_db")
city_col = schema.get_collection("city")
# 在事务内运行，以便
# 最后可以回滚更改。
db.start_transaction()
# 获取当前郊区、文档
# id 以及 Suburbs 数组中 Central Business
# District 的索引。
statement = city_col.find(
"Name = :city_name")
statement.bind("city_name", "Adelaide")
before = statement.execute().fetch_one()
print("修补前的阿德莱德:")
print("-"*25)
printer.pprint(dict(before))
print("")
docid = before["_id"]
# 进行以下更改：
#  * 将面积增加到 3400
#  * 将人口增加到 1500000
#  * 删除周个人收入中位数。
doc = {
"Geography": {
"Area": 3400
},
"Demographics": {
"Population": 1500000,
"Median weekly individual income": None
}
}
modify = city_col.modify("_id = :id")
modify.patch(doc)
modify.bind("id", docid)
modify.execute()
after = statement.execute().fetch_one()
print("修补后的阿德莱德:")
print("-"*24)
printer.pprint(dict(after))
# 重置数据
db.rollback()
db.close()
清单 7-10
使用 patch() 修改文档
```

这个示例中唯一的新部分是用于修补现有文档的文档定义以及 `patch()` 方法的使用。阿德莱德修补前后的文档如清单 7-11 所示。

```
修补前的阿德莱德:

{'Country_capital': False,
'Demographics': {'Median weekly individual income': 447,
'Population': 1324279},
'Geography': {'Area': 3257.7,
'Climate': {'Annual rainfaill': 543.9,
'Classification': 'Mediterranean',
'Mean max temperature': 22.4,
'Mean min temperature': 12.3},
'Country': 'Australia',
'Location': {'Coordinates': [138.601, -34.929], 'Type': 'Point'},
'State': 'South Australia'},
'Name': 'Adelaide',
'State_capital': True,
'Suburbs': ['Adelaide',
'Elizabeth',
'Wingfield',
'Henley Beach',
'Oaklands Park'],
'_id': '00005af3e4f70000000000000093'}
修补后的阿德莱德:

{'Country_capital': False,
'Demographics': {'Population': 1500000},
'Geography': {'Area': 3400,
'Climate': {'Annual rainfaill': 543.9,
'Classification': 'Mediterranean',
'Mean max temperature': 22.4,
'Mean min temperature': 12.3},
'Country': 'Australia',
'Location': {'Coordinates': [138.601, -34.929], 'Type': 'Point'},
'State': 'South Australia'},
'Name': 'Adelaide',
'State_capital': True,
'Suburbs': ['Adelaide',
'Elizabeth',
'Wingfield',
'Henley Beach',
'Oaklands Park'],
'_id': '00005af3e4f70000000000000093'}
清单 7-11
修补过程后阿德莱德的前后文档
```

请注意这里 `Median weekly individual income`（周个人收入中位数）已被移除，而 `Population`（人口）和 `Area`（面积）已被更新。`_id` 的值会与本输出中的不同，但修补前后的 `_id` 是相同的。

### 提示

如果你想了解更多关于修补文档的信息，一个很好的起点是 `JSON_MERGE_PATCH()` SQL 函数的文档，该函数提供了底层功能。请参阅 [`https://dev.mysql.com/doc/refman/en/json-modification-functions.html#function_json-merge-patch`](https://dev.mysql.com/doc/refman/en/json-modification-functions.html#function_json-merge-patch) 。

至此，关于修改语句的讨论就结束了。CRUD 的最后一部分是删除文档。



## CRUD：删除操作

在大多数应用中，某些文档应在特定时间点被删除。删除文档可缩减数据规模，不仅能降低磁盘占用，还能因需处理的数据量减少而提升查询效率。文档存储提供了两种从集合中移除文档的方法：

*   `remove()`：根据条件任意删除文档。
*   `remove_one()`：根据文档 ID 删除单个文档。

这些方法是 CRUD 方法中最简单的，因为只需指定要删除的文档即可。`remove()` 方法提供了最多可删除文档数量的选项。

`remove_one()` 是两者中最简单的方法，因为它仅需一个文档 ID，并直接返回一个 `Result` 对象。`remove()` 方法则像 `find()` 和 `modify()` 一样接受一个条件，并返回一个 `RemoveStatement` 类的对象。可以使用表 7-9 中列出的方法进一步细化该语句。

表 7-9

修改删除查询的方法

| 方法 | 参数 | 描述 |
| --- | --- | --- |
| `sor` `t` | `*sort_clauses` | 描述文档的排序依据。 |
| `limi` `t` | `row_count` | 设置要删除的最大文档数量。 |
| `bin` `d` | `*args` | 第一个参数提供要替换的参数名称。第二个参数提供值。每个参数调用一次 `bind()`。 |
| `execute` |   | 执行删除语句。 |

这些修饰方法现在应该都很熟悉了。与 `modify()` 方法类似，必须指定一个条件；否则，在 8.0.11 版本中会引发 `ProgrammingError` 异常：

```
mysqlx.errors.ProgrammingError: No condition was found for remove
```

在 MySQL Connector/Python 8.0.12 及更高版本中，调用 `remove()` 创建删除语句时必须指定条件。如果未提供条件，则会引发 TypeError 异常：

```
TypeError: remove() missing 1 required positional argument: 'condition'
```

如果需要删除所有文档，可以使用 `True` 作为条件，或者删除并重新创建集合。

清单 7-12 展示了如何首先使用文档 ID 删除单个城市，然后通过国家筛选删除多个城市。

```
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
schema = db.get_schema("py_test_db")
city_col = schema.get_collection("city")
# 用于沿途打印信息
fmt = "{0:36s}: {1:2d}"
# 在事务内运行，以便
# 最后可以回滚更改。
db.start_transaction()
# 获取堪培拉的文档 ID。
statement = city_col.find("Name = :city_name")
statement.fields("_id")
statement.bind("city_name", "Canberra")
result = statement.execute()
canberra_id = result.fetch_one()["_id"]
# 删除任何文档前
# 集合中的行数
print(fmt.format(
"初始文档数量",
city_col.count()
))
print("")
result = city_col.remove_one(
canberra_id)
items = result.get_affected_items_count()
print(fmt.format(
"remove_one 删除的行数",
result.get_affected_items_count()
))
print(fmt.format(
"remove_one 后的文档数量",
city_col.count()
))
print("")
statement = city_col.remove(   "Geography.Country = :country")
statement.bind("country", "Australia")
result = statement.execute()
print(fmt.format(
"remove 删除的行数",
result.get_affected_items_count()
))
print(fmt.format(
"remove 后的文档数量",
city_col.count()
))
# 重置数据
db.rollback()
db.close()
清单 7-12
删除集合中的文档
```

在示例中，首先使用 `find()` 方法找到堪培拉的文档 ID。然后使用 `remove_one()` 移除堪培拉文档 ID 对应的文档，接着使用 `remove()` 方法删除所有剩余的澳大利亚城市。在此过程中，会打印城市数量以及受删除操作影响的行数。输出结果为：

```
初始文档数量                     : 15
remove_one 删除的行数            :  1
remove_one 后的文档数量          : 14
remove 删除的行数                : 14
remove 后的文档数量              :  0
```

集合中原本有 15 个城市。正如预期，`remove_one()` 删除了一个城市，剩下 14 个城市。由于集合中只有澳大利亚的城市，使用 `Geography.Country = 'Australia'` 筛选条件进行删除操作移除了剩余的 14 个文档。

至此，我们结束了在文档存储世界中的漫长旅程。MySQL X DevAPI 不仅限于文档存储；它还可以以 NoSQL 方式操作 SQL 表并执行 SQL 查询，因此下一章还有更多内容值得深入探讨。

## 总结

本章详细介绍了 MySQL 文档存储。具体来说，你学习了集合及其使用方法。集合是相关文档的容器；例如，你可以创建一个名为 `city` 的容器来存储关于城市的信息，例如它们所在的国家、人口等等。

文档本身是无模式存储数据的 JSON 文档。这允许开发者快速向数据库添加新类型的数据，但也将保持数据一致性的任务交还给了开发者。

你从学习如何操作集合开始，涵盖了从创建到删除的整个过程。在此期间，可以创建和删除索引，并且可以检索集合以使用创建-读取-更新-删除（CRUD）方法。本章的其余部分详细介绍了每种 CRUD 方法。

MySQL X DevAPI 不仅可用于文档存储。下一章将介绍如何将 CRUD 方法用于 SQL 表，以及如何执行任意 SQL 语句。

