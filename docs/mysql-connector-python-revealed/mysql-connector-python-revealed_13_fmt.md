# 9. 错误处理

前八章重点介绍了具体的使用场景：安装、执行查询、处理结果等。在少数地方提到了错误处理很重要，但并未提供太多细节。这种情况即将改变，因为本章专门讨论错误处理。

错误处理是所有编程中最重要的主题之一，不仅仅是在使用 `MySQL Connector/Python` 时。你可以说，错误处理和测试应该是你最先学习的两个主题。这种说法在很大程度上是正确的；然而，我决定将错误处理作为本书的倒数第二章。这并非因为它不重要（“最后但同样重要”这句话当然适用于本章和下一章关于故障排除的内容），而是出于两个原因：首先，本书与其说是关于编程，不如说是关于使用 `MySQL Connector/Python`，因此假设你已经很好地掌握了编程最佳实践。其次，这让我能够为示例提供更多上下文。

### 注意

不要将错误处理和测试视为次要任务。确保它们至少与实现实际功能具有同等优先级。这一点并非 `MySQL Connector/Python` 所独有。

本章将首先讨论 MySQL 服务器中的警告、错误和*严格模式*的一些注意事项。然后你将进入 `MySQL Connector/Python` 本身，讨论的第一部分将涉及警告和错误处理的一般概念、警告配置以及如何获取警告。第二部分将讨论 MySQL 错误编号和 SQL 状态。最后，第三部分将概述 `mysql.connector` 和 `mysqlx` 模块的错误类。

### 提示

本章包含许多示例程序。列表中出现的所有示例程序均可下载。有关使用示例程序的更多信息，请参见第 1 章中关于示例程序的讨论。

## MySQL 服务器中的警告、错误和严格模式

在讨论 `MySQL Connector/Python` 中的错误处理时，需要考虑连接中 MySQL 服务器端的几个方面。本节将介绍配置设置，以指定是否应将注释级别的消息视为警告、严格模式如何工作，以及应用程序如何导致消息记录到 MySQL 错误日志中。

### 将注释级别消息视为警告

执行语句时发生的事件有三个严重级别。最严重的是错误，它总是会阻止语句完成。下一个级别是警告，它允许语句完成，但会向用户或应用程序返回警告，以便决定如何处理。最低严重级别是注释级别，这正是本讨论的主题。

默认情况下，语句的注释级别消息（例如，如果数据库已存在，而你尝试使用 `CREATE DATABASE IF NOT EXISTS` 创建它）会导致警告。例如：

```
mysql> CREATE SCHEMA IF NOT EXISTS py_test_db;
Query OK, 1 row affected, 1 warning (0.28 sec)
mysql> SHOW WARNINGS\G
*************************** 1. row ***************************
Level: Note
Code: 1007
Message: Can't create database 'py_test_db'; database exists
1 row in set (0.00 sec)
```

请注意，在 `SHOW WARNINGS` 输出中，级别是 `Note`。可以避免注释级别消息生成警告。这通过更改 `sql_notes` 选项的值来实现。当 `sql_notes` 的值为 `ON`（默认值）时，会创建警告。如果为 `OFF`，则不会创建警告。该选项可以针对会话进行更改，因此，如果你通常希望产生警告，但对于某个特定语句想要禁用它，你可以抑制该消息。要临时抑制注释级别消息，可以使用以下工作流程：

```
mysql> SET SESSION sql_notes = OFF;
Query OK, 0 rows affected (0.00 sec)
-- 执行语句
mysql> SET SESSION sql_notes = ON;
Query OK, 0 rows affected (0.00 sec)
```

因此，如果你知道某个查询会导致注释级别消息，你可以在执行该语句时更改会话的 `sql_notes` 值。然而，通常最好通过更改语句来首先避免该消息。

### 提示

建议启用 `sql_notes`，并且仅对你知道不需要警告的特定语句禁用它。

### 严格模式

服务器端配置的第二部分是严格模式。当启用严格模式时，它会告诉 MySQL 将例如无效数据视为错误而不是警告。在旧版本的 MySQL 中，默认情况下对不适合表的数据采取宽容态度，并尽力使其适合。这使得开发应用程序更容易，但一个主要缺点是可能导致数据库最终出现与预期不同的数据。

强制数据适配的示例包括将字符串转换为整数或截断数据。考虑名为 `table_1` 的表，其定义如下：

```
mysql> CREATE SCHEMA db1;
Query OK, 1 row affected (0.41 sec)
mysql> CREATE TABLE db1.table_1 (
id int unsigned NOT NULL PRIMARY KEY,
val varchar(5)
) ENGINE=InnoDB;
Query OK, 0 rows affected (0.24 sec)
```

在未启用严格模式的情况下，尝试插入一个包含六个字符的值会导致警告，但该行仍会被插入，并且该值会被截断为五个字符：

```
mysql> INSERT INTO db1.table_1 VALUES (1, 'abcdef');
Query OK, 1 row affected, 1 warning (0.15 sec)
mysql> SHOW WARNINGS\G
*************************** 1. row ***************************
Level: Warning
Code: 1265
Message: Data truncated for column 'val' at row 1
1 row in set (0.00 sec)
mysql> SELECT * FROM table_1;
+----+-------+
| id | val   |
+----+-------+
|  1 | abcde |
+----+-------+
1 row in set (0.00 sec)
```

在 MySQL 5.7 及更高版本中，默认情况下对事务表（`InnoDB` 和 `NDBCluster` 存储引擎）启用了严格模式。在这种情况下，如果数据不匹配，将会发生错误。严格模式阻止插入的示例如下：

```
mysql> INSERT INTO db1.table_1 VALUES (2, 'ghijkl');
ERROR 1406 (22001): Data too long for column 'val' at row 1
```

事务表的严格模式通过在 SQL 模式列表中包含 `STRICT_TRANS_TABLES` 来启用。有关 SQL 模式的更多信息，请参见 [`https://dev.mysql.com/doc/refman/en/sql-mode.html`](https://dev.mysql.com/doc/refman/en/sql-mode.html) 。在 `MySQL Connector/Python` 内部，可以使用 `sql_mode` 连接选项设置 SQL 模式。

与 `STRICT_TRANS_TABLES` SQL 模式相关的是 `innodb_strict_mode` 选项。此选项仅适用于 `InnoDB` 表。SQL 模式控制数据修改语言（DML）查询的行为，而 `innodb_strict_mode` 选项控制数据定义语言（DDL）查询（例如 `CREATE TABLE`、`ALTER TABLE` 和 `CREATE INDEX`）的行为。`innodb_strict_mode` 选项触发错误的最常见原因之一是，当创建的表定义会导致表的最大可能行大小超过 `InnoDB` 的限制时。

强烈建议同时启用 `STRICT_TRANS_TABLES` SQL 模式和 `innodb_strict_mode` 选项。在开始开发应用程序之前就启用它，以便尽早收到关于不兼容问题的警告。

### 提示

在初始开发期间修复严格模式的违规问题，比在完成应用程序后要容易得多。因此，在开始编码之前就启用严格模式；从长远来看，这会节省你的工作量。

### MySQL 错误日志

在 MySQL 服务器端需要注意的最后一件事是，应用程序执行（或未执行）的操作可能会触发 MySQL 错误日志中的消息。例如，如果应用程序尝试使用无效凭据连接，或者未能正确关闭连接，则可能会出现类似以下示例的消息：

```
2018-03-03T04:10:19.943401Z 52 [Note] [MY-010926] Access denied for user 'pyuser'@'localhost' (using password: YES)
2018-03-03T04:10:28.330173Z 53 [Note] [MY-010914] Aborted connection 53 to db: 'unconnected' user: 'pyuser' host: 'localhost' (Got an error reading communication packets).
```

第一条注释说明，用户`pyuser`从`localhost`尝试使用密码进行连接，但密码错误（或用户不存在）。第二条注释说明，尝试从其中一个连接读取数据时出错。在这种情况下，是因为连接已断开。

只有当 MySQL 服务器选项`log_error_verbosity`设置为 3 时，这些消息才会显示。建议在开发过程中确保如此设置，并定期检查错误日志以捕获应用程序触发的所有消息。这可以通过在 MySQL 配置文件中设置该选项来实现。在 MySQL 8.0 中，也可以使用`SET PERSIST`语句来实现，如下所示：

```
mysql> SET PERSIST log_error_verbosity = 3;
Query OK, 0 rows affected (0.04 sec)
```

此代码设置当前值，并在 MySQL 重启后保持该值。

关于 MySQL 服务器就介绍到这里。下一个主题是 MySQL Connector/Python 中的警告和错误处理。

## 警告与错误处理

在程序中使用 MySQL Connector/Python 时，您会遇到 Python 内置异常和所使用的 MySQL Connector/Python 模块的自定义异常。此外，还有一个子模块，其中包含作为常量的 MySQL 错误代码。本节将介绍与警告相关的配置以及如何获取警告。MySQL 错误号、SQL 状态和异常类将在接下来的两节中讨论。

### 配置

当您使用`mysql.connector`模块中的方法时，可以配置 MySQL Connector/Python 如何处理警告。有两个选项：是否自动获取查询的所有警告，以及是否将警告提升为异常。

MySQL 的错误消息分为三个不同的严重级别：

*   **注意**：这只是一个关于发生了什么的通知。通常不是问题的征兆。例如，当您使用`CREATE DATABASE IF NOT EXISTS`创建数据库（模式）且该数据库已存在时，就会产生一条注意消息。在某些情况下，如果出现注意消息，它可能预示着潜在的问题或不良实践。因此，您不应自动忽略注意级别的消息。默认情况下，注意级别的消息被视为警告；这由 MySQL 服务器选项`sql_notes`控制。

*   **警告**：这不会阻止 MySQL 继续执行，但行为可能不符合您的预期。例如，如果您提供的值不符合列定义，MySQL 截断或转换了提供的值，就可能发生这种情况。某些警告（如示例中的警告）在 MySQL 服务器启用了严格模式时可以提升为错误。

*   **错误**：这表示阻止 MySQL 执行查询的条件。它们总是会在 MySQL Connector/Python 中引发异常。例如，可能发生重复键错误。

通常，建议认真对待所有警告和错误。警告通常是某些事情不正常的迹象，从开发的最初阶段就处理警告可以避免以后出现重大问题。

### 提示

如果您从应用程序开发之初就处理所有警告，就不会被意外的数据转换或其他问题所困扰。如果忽略警告，哪怕只是一个字符的拼写错误，也可能在发现之前造成多年的问题。

有两个选项控制使用`mysql.connector`模块连接到 MySQL 时，MySQL Connector/Python 如何处理警告。它们列在表 9-1 中。

表 9-1

与警告相关的选项

| 名称 | 默认值 | 描述 |
| --- | --- | --- |
| `get_warnings` | `False` | 设置为`True`时，每次查询后会自动获取警告。这使得无需手动执行`SHOW WARNINGS`即可获取警告。 |
| `raise_on_warnings` | `False` | 设置为`True`时，警告会导致引发异常。设置`raise_on_warnings`总是将`get_warnings`设置为相同的值。**注意：** 只有在获取警告时才会引发异常。对于有结果的查询，这意味着在获取行时才会引发。 |

这两个选项仅在使用游标时适用。在撰写本文时，使用`mysqlx`模块中的 X DevAPI 时，没有选项可以更改警告的行为。

也可以在建立连接后更改`get_warnings`和`raise_on_warnings`的值。例如，这对于临时启用或禁用设置很有用，如下面的代码片段所示：

```
import mysql.connector
db = mysql.connector.connect(
get_warnings=True,
raise_on_warnings=True,
option_files="my.ini",
)
cursor = db.cursor()
db.get_warnings = False
db.raise_on_warnings = False
cursor.execute(
"CREATE SCHEMA IF NOT EXISTS py_test_db")
db.get_warnings = True
db.raise_on_warnings = True
db.close()
```

建议至少在开发过程中同时启用`raise_on_warnings`和`get_warnings`。在生产环境中，也建议至少检查警告。与手动获取警告相比，`get_warnings`选项没有任何开销，因为`SHOW WARNINGS`语句仅在查询返回警告时才执行。启用`get_warnings`后，可以使用`fetchwarnings()`方法检索警告。说到`fetchwarnings()`，让我们看看如何获取警告。

### 在 cmd_query() 之后获取警告

在`mysql.connector`模块中，获取警告的方式取决于您是通过连接对象还是游标执行查询。无论哪种情况，警告都是通过`SHOW WARNINGS`语句检索的，但游标允许您让它为您处理此操作。

当您直接通过连接对象执行查询时，必须自己获取警告。此外，您必须注意在获取警告之前获取所有行，否则会收到存在未读行的错误。如果您启用了`consume_results`，则应格外小心，因为在这种情况下获取警告会导致原始结果被丢弃。

### 注意

如果启用了`consume_results`，那么执行`SHOW WARNINGS`来获取查询的警告信息将会丢弃所有未处理的行。

在使用`cmd_query()`时，警告的处理方式因使用的是 C 扩展还是纯 Python 实现而有所不同。因此，有必要对这两种情况都进行探讨。

清单 9-1 展示了一个使用 C 扩展实现的示例，该示例在`CREATE TABLE`语句和`SELECT`语句之后都获取了警告信息。

# 使用 `cmd_query()` 检查警告

警告信息在 `print_warnings()` 函数中打印。由于在 8.0.12 及更高版本中使用 C 扩展时，`eof` 数据包也会被包含在内，因此需要编写版本相关的代码。这里使用了 `__version_info__` 属性来实现这一点。

对于 `CREATE TABLE` 语句，`cmd_query()` 直接返回的结果中，`warning_count` 元素包含了警告的数量。对于 `SELECT` 语句，情况稍微复杂一些。需要先消费结果，然后才能在连接对象的 `warning_count` 属性中找到警告的数量。

警告信息本身是通过执行 `SHOW WARNINGS` 语句获取的，该语句的执行方式与其他任何语句相同。

## 使用 C 扩展实现

```python
import mysql.connector
def print_warnings(warnings):
if mysql.connector.__version_info__[0:3] > (8, 0, 11):     (warnings, eof) = warnings
for warning in warnings:
print("Level  : {0}".format(
warning[0]))
print("Errno  : {0}".format(
warning[1]))
print("Message: {0}".format(
warning[2]))
db = mysql.connector.connect(
option_files="my.ini", use_pure=False)
# 此示例仅适用于已安装 C 扩展的情况。
# 如果不是这种情况，则退出。
is_cext = isinstance(
db,
mysql.connector.connection_cext.CMySQLConnection
)
if not is_cext:
print("此示例需要安装 C 扩展实现")
exit()
print("正在使用 C 扩展实现\n")
# 通过执行两次相同的
# CREATE SCHEMA IF NOT EXISTS 语句
# 确保 DDL 语句会产生警告。
db.cmd_query(
"CREATE SCHEMA IF NOT EXISTS py_test_db")
# 对于 DDL 语句
result = db.cmd_query(
"CREATE SCHEMA IF NOT EXISTS py_test_db")
print("CREATE SCHEMA 的警告信息:")
print("---------------------------")
print("DDL: 警告数量: {0}"
.format(result["warning_count"]))
# 获取警告信息
db.cmd_query("SHOW WARNINGS")
warnings = db.get_rows()
print_warnings(warnings)
db.free_result()
print("")
# 尝试 SELECT 语句
result = db.cmd_query("SELECT 1/0")
rows = db.get_rows()
db.free_result()
print("SELECT 的警告信息:")
print("--------------------")
print("SELECT: 警告数量: {0}"
.format(db.warning_count))
# 获取警告信息
db.cmd_query("SHOW WARNINGS")
warnings = db.get_rows()
print_warnings(warnings)
db.close()
```

输出如下：

```
Using the C Extension implementation
Warnings for CREATE SCHEMA:

DDL: Number of warnings: 1
Level  : Note
Errno  : 1007
Message: Can't create database 'py_test_db'; database exists
Warnings for SELECT:

SELECT: Number of warnings: 1
Level  : Warning
Errno  : 1365
Message: Division by 0
```

每个警告包含三个元素：严重级别（Note、Warning 或 Error）、错误编号（将在本章后面讨论）以及描述错误的错误消息。如果 C 扩展不可用，程序将退出并显示错误：

```
The example requires the C Extension implementation to be installed
```

## 使用纯 Python 实现

如果使用纯 Python 实现，则存在一些差异。首先，对于所有版本，`SELECT` 语句的警告计数都可以在 `get_row()` 或 `get_rows()` 返回的 `eof` 部分中找到。其次，在 MySQL Connector/Python 8.0.11 中，`SHOW WARNINGS` 语句的结果以字节数组形式返回，因此必须进行解码。清单 9-2 展示了适用于 8.0.12 及更高版本的纯 Python 等效示例。代码示例中包含了适用于 8.0.11 及更早版本的代码，位于文件 `Chapter_09/listing_9_2_version_8_0_11.py` 中。

```python
import mysql.connector
def print_warnings(warnings):
for warning in warnings:
print("Level  : {0}".format(
warning[0]))
print("Errno  : {0}".format(
warning[1]))
print("Message: {0}".format(
warning[2]))
db = mysql.connector.connect(
option_files="my.ini", use_pure=True)
print("正在使用纯 Python 实现\n")
# 通过执行两次相同的
# CREATE SCHEMA IF NOT EXISTS 语句
# 确保 DDL 语句会产生警告。
db.cmd_query(
"CREATE SCHEMA IF NOT EXISTS py_test_db")
# 对于 DDL 语句
result = db.cmd_query(
"CREATE SCHEMA IF NOT EXISTS py_test_db")
print("CREATE SCHEMA 的警告信息:")
print("---------------------------")
print("DDL: 警告数量: {0}"
.format(result["warning_count"]))
# 获取警告信息
db.cmd_query("SHOW WARNINGS")
(warnings, eof) = db.get_rows()
print_warnings(warnings)
print("")
# 尝试 SELECT 语句
result = db.cmd_query("SELECT 1/0")
(rows, eof) = db.get_rows()
print("SELECT 的警告信息:")
print("--------------------")
print("SELECT: 警告数量: {0}"
.format(eof["warning_count"]))
# 获取警告信息
db.cmd_query("SHOW WARNINGS")
(warnings, eof) = db.get_rows()
print_warnings(warnings)
db.close()
```

该示例执行了与之前相同的步骤，但这次 `SELECT` 语句的警告数量是在获取行时从 `eof` 部分检索的。和之前一样，警告计数仅在获取所有行之后才可用。该示例的输出与之前相同，只是标题不同：

```
Using the pure Python implementation
Warnings for CREATE SCHEMA:

DDL: Number of warnings: 1
Level  : Note
Errno  : 1007
Message: Can't create database 'py_test_db'; database exists
Warnings for SELECT:

SELECT: Number of warnings: 1
Level  : Warning
Errno  : 1365
Message: Division by 0
```

如果使用游标，事情通常会简单一些。接下来，让我们看看游标和警告是如何工作的。

### 使用游标获取警告

使用游标获取警告时，其工作原理与使用 `cmd_query()` 方法后获取警告基本相同。不过，大部分工作由游标在后台处理，因此整体使用起来更简单。

清单 9-3 展示了与清单 9-1 和清单 9-2 中分析的示例等效的代码，不同之处在于这次使用了游标，并启用了 `get_warnings`。

```python
import mysql.connector
def print_warnings(warnings):
for warning in warnings:
print("Level  : {0}".format(
warning[0]))
print("Errno  : {0}".format(
warning[1]))
print("Message: {0}".format(
warning[2]))
print("Using cursors\n")
db = mysql.connector.connect(
option_files="my.ini")
cursor = db.cursor()
# Ensure the DDL statement will cause
# a warnings by executing the same
# CREATE SCHEMA IF NOT EXISTS statement
# twice.
cursor.execute(
"CREATE SCHEMA IF NOT EXISTS py_test_db")
# Enable retriaval of warnings
db.get_warnings = True
# For a DDL statement
cursor.execute(
"CREATE SCHEMA IF NOT EXISTS py_test_db")
# Get the warnings
warnings = cursor.fetchwarnings()
print("Warnings for CREATE SCHEMA:")
print("---------------------------")
print("DDL: Number of warnings: {0}"
.format(len(warnings)))
print_warnings(warnings)
print("")
# Try a SELECT statement
cursor.execute("SELECT 1/0")
rows = cursor.fetchall()
# Get the warnings
warnings = cursor.fetchwarnings()
print("Warnings for SELECT:")
print("--------------------")
print("SELECT: Number of warnings: {0}"
.format(len(warnings)))
print_warnings(warnings)
db.close()
```

清单 9-3
使用启用了 `get_warnings` 的游标获取警告

在执行任何查询之前，需要先启用 `get_warnings` 选项。这也可以在选项文件中完成，或者作为 `mysql.connector.connect()` 函数的一个单独参数传入。

启用 `get_warnings` 后，获取 DDL 和 `SELECT` 语句警告的工作流程是相同的。这是该方法的一大优势。警告通过游标的 `fetchwarnings()` 方法获取。该方法会返回一个警告列表，与之前的示例相同。警告的数量即为列表的长度。对于 `SELECT` 语句，在获取警告之前，必须先检索结果集中的所有行。输出结果与清单 9-1 和清单 9-2 相同：

```
Using cursors
Warnings for CREATE SCHEMA:

DDL: Number of warnings: 1
Level  : Note
Errno  : 1007
Message: Can't create database 'py_test_db'; database exists
Warnings for SELECT:

SELECT: Number of warnings: 1
Level  : Warning
Errno  : 1365
Message: Division by 0
```

### 使用 X DevAPI 获取警告

使用 X DevAPI 时，警告的处理方式与游标类似。主要区别在于，警告是结果对象的一部分。这确保了无论使用 X DevAPI 的哪个部分以及执行何种查询类型，都能以统一的方式处理警告。

无论返回哪种结果对象，警告的处理都使用相同的两个方法。这两个方法是：

*   `get_warnings()`：返回由查询生成的警告元组列表。

*   `get_warnings_count()`：返回一个整数，表示警告的数量。

无需在查询前启用警告。警告始终可用。

作为示例，我们重复一下用于 `cmd_query()` 和游标的示例，看看在使用 X DevAPI 的程序中如何处理警告。生成的代码见清单 9-4。

```python
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
# Ensure the DDL statement will cause
# a warnings by executing the same
# CREATE SCHEMA IF NOT EXISTS statement
# twice.
sql = db.sql(
"CREATE SCHEMA IF NOT EXISTS py_test_db")
sql.execute()
# For a DDL statement
sql = db.sql(
"CREATE SCHEMA IF NOT EXISTS py_test_db")
result = sql.execute()
# Get the warnings
print("Warnings for CREATE SCHEMA:")
print("---------------------------")
print("DDL: Number of warnings: {0}"
.format(result.get_warnings_count()))
print(result.get_warnings())
print("")
# Try a SELECT statement
sql = db.sql("SELECT 1/0")
result = sql.execute()
row = result.fetch_all()
# Get the warnings
print("Warnings for SELECT:")
print("--------------------")
print("SELECT: Number of warnings: {0}"
.format(result.get_warnings_count()))
print(result.get_warnings())
db.close()
```

清单 9-4
使用 X DevAPI 处理警告

该示例与游标示例类似，不同之处在于可以使用 `get_warnings_count()` 方法获取警告计数，而不是使用警告列表的长度。对于返回行或文档作为结果一部分的查询，必须在检索警告之前获取结果。输出如下：

```
Warnings for CREATE SCHEMA:

DDL: Number of warnings: 1
[{'level': 1, 'code': 1007, 'msg': "Can't create database 'py_test_db'; database exists"}]
Warnings for SELECT:

SELECT: Number of warnings: 1
[{'level': 2, 'code': 1365, 'msg': 'Division by 0'}]
```

输出显示警告以字典列表的形式返回。与其他示例相比，输出有一个主要区别：严重级别是整数而不是字符串。可能返回的级别是 1 和 2，含义如下：

*   **1**：这是一个注意级别的消息。

*   **2**：这是一个警告级别的消息。

警告字典中的代码元素是 MySQL 错误号，但 1007 是什么意思？让我们来了解一下。

## MySQL 错误号和 SQL 状态

MySQL 使用错误号来指定发生了哪种注意、警告或错误事件。你在示例中看到了警告如何包含错误号。对于下一节讨论的异常，错误号也起着核心作用。因此，在继续之前，让我们暂停一下，更详细地考虑错误号。

错误号是四到五位数字，用于唯一标识遇到的警告或错误。这些数字是 MySQL 特有的，因此不能与其他数据库系统中的错误进行比较。如果错误号不再相关，可能会被停用，但不会被重复使用。这意味着，检查是否遇到了给定的错误号并根据该错误号采取行动是安全的。

除了错误号，还有 SQL 状态，它旨在跨 SQL 数据库可移植。这种可移植性的代价是无法像错误号那样具体地描述错误。然而，SQL 状态很适合用来表示一组错误。SQL 状态仅作为错误异常的一部分返回。

本节的其余部分将介绍错误号和 SQL 状态。

### MySQL 错误编号

每个已知错误的错误编号和 SQL 状态可在 [`https://dev.mysql.com/doc/refman/en/error-handling.html`](https://dev.mysql.com/doc/refman/en/error-handling.html) 中找到。错误分为服务器端错误和客户端错误。客户端错误的编号均在 2000 到 2999 之间。服务器端错误使用 1000-1999 以及 3000 以上的范围。正如这些范围所示，存在数千个错误编号，并且每个 MySQL 版本的编号都会增加。

幸运的是，MySQL Connector/Python 有一个映射到常量的错误编号列表。如果你需要检查是否遇到了某个特定错误，可以在应用程序中使用这些常量。使用这些常量可以让你在编写代码多年后阅读时，更容易看出错误是什么。

对于 `mysql.connector` 和 `mysqlx` 模块，错误代码常量都在 `errorcode` 子模块中定义，并且使用方法相同。清单 9-5 展示了一个示例，用于检查尝试创建数据库时返回的警告是否表明该数据库已存在；在这种情况下，可以安全地忽略该警告，因为你已经知道该数据库可能存在。

```python
import mysqlx
from mysqlx.errorcode import *
from config import connect_args
db = mysqlx.get_session(**connect_args)
# 通过执行两次相同的
# CREATE SCHEMA IF NOT EXISTS 语句
# 来确保 DDL 语句会产生警告。
sql = db.sql(
"CREATE SCHEMA IF NOT EXISTS py_test_db")
sql.execute()
# 对于 DDL 语句
sql = db.sql(
"CREATE SCHEMA IF NOT EXISTS py_test_db")
result = sql.execute()
# 获取警告
for warning in result.get_warnings():
if warning["code"] == ER_DB_CREATE_EXISTS:
print("忽略警告")
else:
raise mysqlx.errors.DatabaseError(
warning["msg"], warning["code"])
db.close()
```

清单 9-5 将错误代码与 `errorcode` 模块中的常量进行比较

此示例从 `mysqlx.errorcode` 模块导入了所有错误代码。这允许你检查警告的错误编号是否为 `ER_DB_CREATE_EXISTS` (1007)。如果是，则忽略该警告；否则，将使用该警告来引发异常。

MySQL Connector/Python 的错误异常也包含 SQL 状态，因此在继续讨论异常类之前，让我们先看看 SQL 状态。

### SQL 状态

与 MySQL 错误编号不同，SQL 状态在所有 SQL 数据库之间是共享的。如果你编写的代码需要支持不同的底层数据库存储，那么尽可能使用 SQL 状态是好的做法，因为这更有可能保持应用程序的可移植性。SQL 状态也可用于确定错误的类别。在 MySQL Connector/Python 中，SQL 状态仅与错误异常一起使用。

SQL 状态由五个字母和数字组成。前两个字符定义类别，其余三个字符提供详细信息。表 9-2 中列出了一些常见的错误类别。`Exception` 列是该 SQL 状态类别所使用的异常类。

表 9-2 常见 SQL 状态类别

| 类别 | 描述 | 异常类 | 备注 |
| --- | --- | --- | --- |
| 00 | 成功 |   | 查询执行成功。这永远不会引发异常。 |
| 01 | 警告 |   | 查询引发警告。仅当启用了 `raise_on_warnings` 选项时，这才会引发异常。 |
| 02 | 无数据 | `DataError` | 当存储程序中查询不再有数据时可能发生。 |
| 08 | 连接异常 | `OperationalError` | 涵盖创建连接时的各种问题，例如*连接过多*、MySQL Connector/Python 不支持服务器请求的身份验证协议等。此 SQL 状态类别的错误必须发生在服务器端。 |
| 21 | 计数错误 | `DataError` | 例如，在插入操作中，提供的值数量与指定的字段数量不匹配时发生。 |
| 22 | 数据不匹配 | `DataError` | 例如，字符串对于列来说过长，或数值超出范围时发生。 |
| 23 | 约束违反 | `IntegrityError` | 当唯一键约束失败、违反外键约束，或尝试为 `NOT NULL` 列指定 `NULL` 值时发生。 |
| 25 | 无效事务状态 | `ProgrammingError` | 当你尝试执行当前事务状态不允许的操作时发生。例如，尝试在只读事务中插入数据。 |
| 28 | 未授权 | `ProgrammingError` | 由于使用了错误的凭据导致连接失败。 |
| 3D | 无模式 | `ProgrammingError` | 在没有默认数据库（模式）且查询中未显式设置数据库的情况下执行查询时发生。 |
| 40 | 事务错误 | `InternalError` | 例如，可能由于死锁而发生。另一个原因是使用 MySQL Group Replication，并且事务在提交期间因无法应用到所有节点而被回滚。 |
| 42 | 语法错误或无权限 | `ProgrammingError` | 当 SQL 语句无效或你没有权限访问所请求的数据时发生。 |
| HY | 其他错误 | `DatabaseError` | 用于没有更具体 SQL 状态定义的错误。例如，包括 InnoDB 的锁等待超时。MySQL 错误编号 1210 和 1243 是使用 `DatabaseError` 异常类的例外情况；这两个错误会引发 `ProgrammingError` 异常。 |
| XA | XA 事务 | `IntegrityError` | 用于所有与 XA 事务相关的错误。 |

还有更多的 SQL 状态类别，但表 9-2 中列出的是 MySQL Connector/Python 中最常遇到的。每个 SQL 状态类别都映射到一个异常类。那么，让我们来看看异常类是如何工作的。

### 注意

语法错误（SQL 状态类别 42）可能是 SQL 注入尝试的迹象。请确保优先处理这些错误。

## 异常类

MySQL Connector/Python 使用异常来报告在处理连接器内部的命令时或执行查询时遇到的错误。异常可以是本节讨论的三种类别之一。

可能的异常类别范围从标准 Python 异常到开发者创建的自定义异常。这三种类别是：

*   **标准 Python 异常**：用于非 MySQL 相关的错误，此处不再详细讨论。

*   **MySQL Connector/Python 内置异常**：除非异常已被自定义异常覆盖，否则在遇到 MySQL 相关错误时你将遇到这些异常。

*   **自定义异常**：可以定义自己的异常，并将其注册到给定的 MySQL 错误编号。

本节的其余部分将讨论内置的 MySQL Connector/Python 异常和自定义异常。

### 内置类

MySQL Connector/Python 中根据错误类型预定义了许多异常类。让我们来探索一下。

无论使用 `mysql.connector` 还是 `mysqlx` 模块，预定义的类基本相同，因此将一并讨论。除 `Warning` 类外，所有类都以 `errors.Error` 类作为基类。所有基于 `errors.Error` 的类都具有相同的可用属性。

表 9-3 总结了 MySQL Connector/Python 中使用的异常类及其所属模块。所有类都位于 `errors` 子模块中（即根据使用的模块不同，位于 `mysql.connector.errors` 或 `mysqlx.errors`）。

表 9-3 MySQL Connector/Python 异常类

| 异常类 | 模块 | 描述 |
| --- | --- | --- |
| `DatabaseError` | `mysql.connector` `mysqlx` | 用于一般数据库错误。除了 SQL 状态以 HY 开头的错误外，通常不直接使用此类。 |
| `DataError` | `mysql.connector` `mysqlx` | 与数据相关但非约束性错误的错误。例如数据类型错误、数据不适合字段或提供的值数量错误。 |
| `Error` | `mysql.connector` `mysqlx` | 这是基异常类。不直接使用。 |
| `IntegrityError` | `mysql.connector` `mysqlx` | 约束错误或 XA 事务错误。 |
| `InterfaceError` | `mysql.connector` `mysqlx` | 用于与连接相关的错误。 |

| `InternalError` | `mysql.connector` `mysqlx` | 内部数据库错误，例如死锁和未处理的结果。 |
| `NotSupportedError` | `mysql.connector` `mysqlx` | 当使用了未实现的功能时发生。这通常与在错误上下文中使用功能有关，例如在存储函数中返回结果集。当尝试使用不可用的 4.1.1 之前（MySQL 服务器版本）的身份验证协议进行连接时，也会使用此类。 |
| `OperationalError` | `mysql.connector` `mysqlx` | 与数据库操作相关的错误。最常见于建立连接时。 |
| `PoolError` | `mysql.connector` `mysqlx` | 用于与连接池相关的错误。 |
| `ProgrammingError` | `mysql.connector` `mysqlx` | 广义上与应用程序相关的错误。包括语法错误以及尝试访问不存在或用户无权访问的数据库对象。 |
| `Warning` | `mysql.connector` | 用于重要警告。 |

以下类都是 `DatabaseError` 类的子类：`InternalError`、`OperationalError`、`ProgrammingError`、`IntegrityError`、`DataError` 和 `NotSupportedError`。

所有类的特性都在基类 `Error` 中定义，因此除 `Warning` 类外，所有异常类的特性都相同。`Warning` 类除了所有异常共有的特性外，没有特殊功能。为便于讨论错误异常的特性，请考虑以下未捕获的异常：

```
mysql.connector.errors.ProgrammingError: 1046 (3D000): No database selected
```

错误类有三个公共属性，可在处理异常时使用：

*   `msg`：描述错误的字符串。在示例中，它是“No database selected”。
*   `errno`：MySQL 错误号。在示例中，它是 1046。
*   `sqlstate`：SQL 状态。在示例中，它是 3D000。

清单 9-6 展示了一个触发与刚才讨论的相同异常的示例。捕获异常并打印每个属性。最后，将错误号与 `errorcode` 子模块中的常量进行比较。

```python
import mysql.connector
from mysql.connector import errors
from mysql.connector.errorcode import *

db = mysql.connector.connect(
    option_files="my.ini")
cursor = db.cursor()

try:
    cursor.execute("SELECT * FROM city")
except errors.ProgrammingError as e:
    print("Msg .........: {0}".format(e.msg))
    print("Errno .......: {0}".format(e.errno))
    print("SQL State ...: {0}".format(e.sqlstate))
    print("")
    if e.errno == ER_NO_DB_ERROR:
        print("Errno is ER_NO_DB_ERROR")

db.close()
```

清单 9-6 处理异常的示例

像在 Python 中一样捕获异常，属性的使用也很直接。如您之前所见，可以将错误号与 `errorcode` 子模块中的常量进行比较，以便更轻松地识别异常所比较的错误。该示例的输出为：

```
Msg .........: No database selected
Errno .......: 1046
SQL State ...: 3D000
Errno is ER_NO_DB_ERROR
```

MySQL Connector/Python 如何决定使用哪个类？上一节讨论 SQL 状态时已部分回答了这个问题，但让我们更详细地探讨一下这个主题。

### 将错误映射到异常类

当发生错误时，MySQL Connector/Python 使用错误号和 SQL 状态来确定使用哪个异常类。大多数情况下，您无需担心这一点，但在某些情况下，您可能需要修改使用的类（目前仅 `mysql.connector` 模块支持此功能），并且了解底层过程在所有情况下都很有用。

异常类通过以下步骤确定：

1.  如果已为 MySQL 错误号定义了自定义异常，则使用它。自定义异常仅适用于 `mysql.connector` 模块，将在这些步骤之后讨论。
2.  如果 MySQL 错误号在 `errors._ERROR_EXCEPTIONS` 列表中定义，则使用该列表为该错误定义的类。
3.  如果错误没有定义 SQL 状态，则使用 `DatabaseError` 类。这适用于作为错误引发的警告。
4.  根据 SQL 状态在 `errors._SQLSTATE_CLASS_EXCEPTION` 列表中查找类。
5.  使用 `DatabaseError` 类。

如果您需要某个错误触发不同的异常，当然可以修改 `_ERROR_EXCEPTIONS` 和 `_SQLSTATE_CLASS_EXCEPTION` 列表。但建议不要这样做，因为它们被设计为私有的（因此名称以下划线开头）。在 `mysql.connector` 模块中，有更好的方法：自定义异常。

### 自定义异常

在某些情况下，使用自定义异常来处理特定错误会非常有用。你可能希望在错误发生时触发特殊的工作流程，例如向应用程序日志中记录一条消息。目前，只有 `mysql.connector` 模块支持自定义异常。

自定义异常通过 `errors.custom_error_exception()` 函数进行注册。你需要提供将使用该异常的 MySQL 错误号以及异常本身。建议自定义异常类继承 `errors.Error` 类，以包含基本功能。

清单 9-7 展示了一个示例，其中 `MyError` 类用于处理 `ER_NO_DB_ERROR` 错误。与普通类相比，唯一的区别在于它会将包含错误信息的消息打印到 `stderr`。如果你使用的是 Python 2.7，则需要在代码的第一行添加 `"from __future__ import print_function"`。

```python
import sys
import mysql.connector
from mysql.connector import errors
from mysql.connector.errorcode import ER_NO_DB_ERROR

# 定义自定义异常类
class MyError(errors.Error):
    def __init__(
        self, msg=None, errno=None,
        values=None, sqlstate=None):
        super(MyError, self).__init__(
            msg, errno, values, sqlstate)
        print("MyError: {0} ({1}): {2}".format(
            self.errno,
            self.sqlstate,
            self.msg
        ), file=sys.stderr)

# 注册该类
errors.custom_error_exception(
    ER_NO_DB_ERROR,
    MyError
)

# 现在引发异常
db = mysql.connector.connect(
    option_files="my.ini")
cursor = db.cursor()

try:
    cursor.execute("SELECT * FROM city")
except MyError as e:
    print("Msg .........: {0}".format(e.msg))
    print("Errno .......: {0}".format(e.errno))
    print("SQL State ...: {0}".format(e.sqlstate))

db.close()
```

清单 9-7 使用自定义异常

首先，定义了 `MyError` 类。它调用其超类的 `__init__` 方法来设置所有标准属性。然后，将错误消息打印到 `stderr`。这也可以使用日志服务或其他逻辑。其次，将 `MyError` 类注册为 MySQL 错误号设置为 `ER_NO_DB_ERROR` 的错误的异常类。

程序的其余部分与之前相同，只是现在捕获的是 `MyError` 异常，而不是 `ProgrammingError` 异常。执行程序时的输出为：

```
MyError: 1046 (3D000): No database selected
Msg .........: No database selected
Errno .......: 1046
SQL State ...: 3D000
```

这假设`stderr`和`stdout`都打印到控制台。作为练习，你可以先将`stderr`重定向到其他地方，然后再重定向`stdout`，看看输出会如何变化。

还有一些问题不一定会返回警告或错误。可能返回错误也可能不返回错误的一类问题是锁定问题。由于锁定问题与数据库操作有关，你应该对其进行了解。

## 锁定问题

当两个或多个事务（可以是单个查询）尝试以不兼容的方式访问或更新相同数据时，就会发生锁定问题。数据库中锁的主题既庞大又复杂，但也很有趣。详细讨论锁定超出了本书的范围，但本节将提供一个简要概述。

### 注意

锁的讨论是简化的；例如，仅提及行（记录）锁。其他一些锁包括间隙锁、表锁、元数据锁和全局读锁。还有不同类型的锁，例如意向锁。事务隔离级别也与锁有关。*MySQL 参考手册*中有多页专门介绍 InnoDB 锁定。起点是[`https://dev.mysql.com/doc/refman/en/innodb-locking-transaction-model.html`](https://dev.mysql.com/doc/refman/en/innodb-locking-transaction-model.html)。

锁定的原因是为了允许并发访问数据，同时仍能确保结果的一致性。如果一个事务更新了某一行，然后另一个事务尝试更新同一行，则第二个事务必须等待第一个事务完成（提交或回滚）后才能访问该行。如果不是这样，最终结果将是不确定的。

MySQL 中的两个事务性存储引擎 InnoDB 和 NDBCluster 都使用行级锁。这意味着只有查询读取或更改的行才会被锁定。由于在访问行之前不知道是否需要它，因此查询会乐观地执行，假设能够获得所需的锁。

乐观方法在大多数情况下效果很好，但这也意味着有时查询必须等待锁。甚至可能等待时间过长而导致超时。

另一种可能性是发生冲突，即两个事务相互等待对方的锁。这种情况永远不会自行解决，称为死锁。死锁这个名字听起来很可怕，但它只是描述数据库必须介入才能解决锁问题的一种情况。InnoDB 会选择工作量最少的事务并将其回滚。在这种情况下会返回一个死锁错误，以便应用程序知道事务失败的原因。清单 9-8 展示了一个简单的示例，其中两个连接最终陷入死锁。

```
连接 1> START TRANSACTION;
Query OK, 0 rows affected (0.00 sec)
连接 1> UPDATE world.city
SET Population = Population + 100
WHERE Name = 'San Francisco' AND CountryCode = 'USA';
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
连接 2> START TRANSACTION;
Query OK, 0 rows affected (0.00 sec)
连接 2> UPDATE world.city
SET Population = Population + 200
WHERE Name = 'Sydney' AND CountryCode = 'AUS';
Query OK, 1 row affected (0.04 sec)
Rows matched: 1  Changed: 1  Warnings: 0
连接 1> UPDATE world.city
SET Population = Population + 100
WHERE Name = 'Sydney' AND CountryCode = 'AUS';
-- 连接 1 阻塞，直到连接 2 发生死锁。
连接 2> UPDATE world.city
SET Population = Population + 200
WHERE Name = 'San Francisco' AND CountryCode = 'USA';
ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
清单 9-8
导致死锁的两个事务示例
```

两个事务都试图增加悉尼和旧金山的人口；连接 1 中的事务增加 100 人，连接 2 中的事务增加 200 人。但是，它们以相反的顺序交错更新这两个城市。因此，最终连接 1 等待悉尼上的锁被释放，连接 2 等待旧金山上的锁被释放。这种情况永远不会发生，因此这是一个死锁。

在使用细粒度锁时，锁等待和死锁是不可避免的现实。重要的是你要牢记这一点，并确保你的应用程序能够处理锁问题。如果锁等待超时或死锁很少发生，通常重试事务就足够了。如果问题频繁发生以至于影响性能，则需要努力减少锁争用。下一章将简要讨论锁的故障排除。

### 提示

确保你的应用程序能够处理锁等待和死锁。第一种方法是重试事务，可能稍作延迟，以便给其他事务完成的机会。频繁出现的锁问题应进一步调查。

最后要讨论的是当出现警告、错误或其他问题时该怎么做。

## 出问题时的应对方法

到目前为止，关于警告和错误的讨论主要集中在它们如何与 MySQL Connector/Python 协同工作。不过，还有一个相当重要的问题：当你遇到警告、错误和其他问题时，应该怎么做？

这个问题的简短答案是“视情况而定”。这不仅取决于问题本身，还取决于具体环境。需要考虑的因素包括以下几点：

*   **严重性**：问题有多关键？

*   **影响范围**：问题影响了多少人？影响了谁？

*   **发生频率**：问题多久发生一次？

*   **是否可重试**：值得重试导致错误的操作吗？

*   **解决成本**：避免该问题需要付出多少工作量？

另一个考虑因素是如何报告故障。如果涉及生产环境，最好使用相对简短、精炼的消息。如果可能，请提供如何避免该问题以及/或者如何获得帮助的信息。

包含完整的堆栈跟踪和确切的异常信息似乎是个好主意；然而，最终用户无法使用这些信息。事实上，在某些情况下，向前端返回如此多的细节会显得不专业，甚至可能泄露最终用户不应知道的应用程序细节。

错误的完整细节（包括跟踪信息）当然对开发人员非常有价值。具体如何记录取决于应用程序，但可以将其写入应用程序日志或单独的错误日志。在开发环境中的另一个选择是支持“调试”模式，该模式将完整细节输出到前端，以便在测试期间更容易获取信息。

最终，你具体如何呈现错误取决于你的特定需求、目标用户等。在某些情况下，甚至有可能避免最终用户受到所遇问题的影响。这让我们回到了本节开头列出的五个项目；它们将在以下小节中讨论。

### 严重性

问题的严重性是指它对应用程序其余部分和用户的关键程度。如果一个错误导致应用程序完全无法工作，那么处理该错误的紧迫性显然高于一个仅导致响应速度稍慢的错误。

高严重性问题需要快速处理。如果是安全问题或网站无法访问，延迟解决可能会给公司造成经济损失。另一方面，如果百万分之一的请求处理时间比正常情况多出 5%，这虽然令人烦恼，但几乎不值得你放下手头所有工作。与严重性一起，影响范围是决定问题紧急程度的另一个主要因素。

### 影响范围

问题是在面向客户的生产环境、内部非关键应用程序还是开发系统中遇到，这会产生巨大差异。受影响的用户数量越多，公司对应用程序正常运行的依赖程度越高，修复问题的紧迫性就越大。

即使在特定环境中，也可能存在差异。以开发环境为例。如果你是唯一受影响的人，并且该问题不影响你当前的工作，你可以推迟寻找解决方案。

然而，如果其他 100 名开发人员因此无所事事或工作受到影响，那么解决问题的紧迫性就会增加。问题的发生频率显然也会影响其影响范围。

### 发生频率

问题的发生频率会影响所需的工作量。如果你千载难逢地遇到一次死锁或锁等待超时，那么只需重试查询即可（另请参见下一项）。如果同样的锁定问题每分钟发生多次，则有必要调查如何避免该问题。

问题发生过于频繁的界限取决于问题的性质，这又将频率与严重性和影响范围联系起来。如果客户遇到应用程序崩溃，这很快就会成为一个必须立即处理的问题。同样，一个运行一小时后失败且必须从头重新启动的报表作业也是如此。

另一方面，如果同一个耗时一小时的报表作业每次遇到问题时仅延迟几秒钟，那么它很可能不会成为优先事项。

### 可重试错误

在 MySQL Connector/Python 中遇到的错误可分为两类：一类是无论重试多少次都注定失败的错误，另一类则是通过重试可能成功的错误。后者值得多加关注，因为你可以为其添加自动处理支持。

可重试错误通常由锁竞争或资源耗尽引起。关于锁我已讨论过，现在让我们从 MySQL 的角度更深入地探讨资源耗尽的成因。

在连接的生命周期中，有多个环节需要消耗资源。首次创建连接时，MySQL 服务器必须拥有可用的连接配额，且操作系统需允许创建新线程（默认情况下 MySQL 为每个连接创建一个操作系统线程）。执行查询时，需要内存支持各执行环节（例如对结果集进行排序）。插入或修改数据时，可能导致表空间增长，进而需要额外的磁盘空间。当这些资源耗尽时，查询将失败。

并非所有此类错误都能通过重试轻易消除。例如磁盘已满时，通常需要数据库管理员和/或系统管理员介入后才能再次插入数据。反之，若遇到锁问题且所有事务执行时间都很短，重试失败的事务则很可能成功。

表 9-4 列出了一些典型的可重试错误编号。

**表 9-4** 可重试的 MySQL 错误编号

| 错误编号 | 常量 | SQL 状态 | 描述 |
| --- | --- | --- | --- |
| `1028` | `ER_FILSORT_ABORT` | `HY000` | 排序操作已中止。 |
| `1038` | `ER_OUT_OF_SORTMEMORY` | `HY001` | 排序操作因内存不足而中止。可能需要增大 MySQL 会话变量 `sort_buffer_size`。 |
| `1040` | `ER_CON_COUNT_ERROR` | `08004` | MySQL Connector/Python 无法连接到 MySQL 服务器，因为所有已分配的连接（`max_connections`）均已被占用。 |
| `1041` | `ER_OUT_OF_RESOURCES` | `HY000` | MySQL 服务器内存不足，但可能仍可继续运行。 |
| `1043` | `ER_HANDSHAKE_ERROR` | `08S01` | 创建连接时可能因网络问题发生此错误。 |
| `1114` | `ER_RECORD_FILE_FULL` | `HY000` | 表已满。 |
| `1135` | `ER_CANT_CREATE_THREAD` | `HY000` | 无法为新连接创建线程。这可能是由于内存、文件描述符或允许的进程数耗尽所致。 |
| `1180` | `ER_ERROR_DURING_COMMIT` | `HY000` | 提交事务时发生错误。 |
| `1181` | `ER_ERROR_DURING_ROLLBACK` | `HY000` | 回滚事务时发生错误。 |
| `1203` | `ER_TOO_MANY_USER_CONNECTIONS` | `42000` | 该用户拥有过多连接。 |
| `1205` | `ER_LOCK_WAIT_TIMEOUT` | `HY000` | 事务等待锁的时间超过了超时时间（InnoDB 默认 50 秒）。 |
| `1206` | `ER_LOCK_TABLE_FULL` | `HY000` | 对于 InnoDB，当锁的数量相对于 InnoDB 缓冲池大小过多时可能发生此错误。仅当大量锁并非由该事务本身引起时，重试才有意义。 |
| `1213` | `ER_LOCK_DEADLOCK` | `40001` | 发生死锁，该事务被选为牺牲品。 |
| `1226` | `ER_USER_LIMIT_REACHED` | `42000` | 已超出用户资源限制。 |
| `1613` | `ER_XA_RBTIMEOUT` | `XA106` | XA 事务因耗时过长而被回滚。 |
| `1614` | `ER_XA_RBDEADLOCK` | `XA102` | XA 事务因死锁而被回滚。 |
| `1615` | `ER_NEED_REPREPARE` | `HY000` | 预编译语句需要重新准备。 |

此错误列表并非详尽无遗，且重试的成功率各不相同。

请注意，你或许能为某些错误编写解决方案。例如，错误编号 1456（`ER_SP_RECURSION_LIMIT`，SQL 状态 `HY000`）会在超出 `max_sp_recursion_depth` 变量允许的递归深度时发生。如果你将此选项设置为相对较低的值，但在某些情况下接受增加它，你可以为该会话增加该值并重试。显然，对于这种特定情况，最好在首次尝试前就增加该值，但可能存在一些特殊考量阻止这样做。

如果你决定重试一个事务，还需要判断是仅重试最后一条语句，还是必须重试整个事务。通常后者才是正确的做法，并且在任何情况下，这都是最安全的选择。

### 警告

仅重试事务中的最后一条语句可能很诱人，但请务必小心，因为之前的语句可能已被回滚。

自动重试因连接丢失而失败的查询可能很诱人。然而，在这种情况下要小心，确保查询所依赖的一切（如同一个事务中较早的查询）也被重新执行。

### 投入

最后值得注意的一点是解决问题的投入。在理想世界中，所有缺陷都会被修复，但现实中资源有限，因此常常需要确定优先级。这一理念将之前的所有考量联系在了一起。

软件项目越大，确定问题修复顺序就越复杂。可能存在多种利益冲突，例如两个客户受到不同问题的影响。同时，新功能的开发也可能需要按计划推进。在这种情况下，可能需要多方参与讨论，以确定所需工作的优先级。

至此，关于 MySQL Connector/Python 中警告和错误处理的讨论就结束了。一个相关主题是如何排查遇到的错误，这将在下一章中讨论。

## 摘要

本章探讨了 MySQL Server 和 MySQL Connector/Python 中警告与错误的工作机制。警告和错误分为三个严重级别：提示、警告和错误。

首先，你了解了如何使用 MySQL Server 中的 `sql_notes` 选项来改变提示级别消息是否被视为警告。此外，还可以配置 MySQL Server 是否以严格模式运行。最后，你了解到应监控 MySQL 错误日志，以检查应用程序是否产生了任何需要记录的消息。

在 MySQL Connector/Python 中，你应该检查警告并验证它们是否预示着更严重的问题。至少在开发阶段，让 MySQL Connector/Python 将警告作为异常抛出是很有用的；不过，这仅在使用 `mysql.connector` 模块的游标时可用，并且仍然需要你获取警告。

错误消息由错误编号、SQL 状态和文本消息组成。错误编号在 `mysql.connector` 和 `mysqlx` 的 `errorcode` 子模块中也可作为常量使用。使用这些常量可以让你在日后回顾代码时，更容易理解使用了哪些错误，而无需再去记忆例如错误编号 1046 的含义。

SQL 状态可用于确定错误的总体类别。它们还与错误编号一起用于决定使用哪个异常类。非 MySQL 错误通常使用标准的 Python 异常类之一，而 MySQL 错误则使用 MySQL Connector/Python 特有的几个类之一。当你使用 `mysql.connector` 模块时，还可以为给定的 MySQL 错误编号注册自定义的异常类。

本章的最后部分探讨了什么是锁定问题以及遇到问题时该如何处理。归根结底，错误可能需要故障排查，而这正是下一章的主题。