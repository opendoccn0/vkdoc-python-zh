# 10. 故障排查

你编写了一个庞大而复杂的应用程序，距离截止日期只剩很短的时间。你开始进行最终测试，但某些功能并未按预期工作。一旦应用程序投入生产，客户或技术支持工程师可能会抱怨错误。如何尽可能快速高效地排查这些问题？请继续阅读！

### 提示

本章包含几个示例程序。所有在列表中出现的示例程序均可下载。有关使用示例程序的更多信息，请参见第 1 章中关于示例程序的讨论。

## 故障排查步骤

当你初次接触一门编程语言、库、数据库或类似技术时，排查问题可能会很困难。为了帮助你使用 `MySQL Connector/Python` 进行故障排查，本节将讨论一些针对 `MySQL Connector/Python` 的通用故障排查技术。同时，也建议你熟悉通用的软件、Python 以及 MySQL 故障排查方法。

### 提示

一本可能对通用 MySQL 故障排查有用的书是 Sveta Smirnova 所著的 *MySQL Troubleshooting*（[`http://shop.oreilly.com/product/0636920021964.do`](http://shop.oreilly.com/product/0636920021964.do)）。这本书出版已有数年，因此并未涵盖所有最新功能，但如果你不熟悉 MySQL 故障排查，它仍然是一个不错的起点。

在你深入学习和实践故障排查技能之前，请记住，最容易解决的问题是那些在编写代码时立即被发现的问题。因此，请确保你拥有良好的测试框架和充分的测试覆盖率。

### 提示

拥有良好的测试套件是避免问题的第一步，这些问题日后可能需要高超的故障排查技能才能调试。

故障排查的讨论将从五种通用的 `MySQL Connector/Python` 问题排查方法开始：检查警告；确定 SQL 语句；处理原始数据；`MySQL Connector/Python` 源代码；以及更改 `MySQL Connector/Python` 实现。此外，下一小节将描述 MySQL 服务器日志，这些日志也很有用。

### 检查警告

上一章已经讨论过检查警告。这里只是重申检查警告的重要性，因为它们是出现问题的早期迹象，可能会在后续导致更严重的错误。错误可能发生在同一程序执行过程中，也可能在之后（甚至数年之后）才显现。

因此，理想情况下，你的程序不应产生任何警告，除非你完全清楚警告产生的原因，并且能够显式地处理该警告。一个预期会出现警告的例子是 `EXPLAIN` 语句，其中重新格式化的查询和其他信息可以通过警告返回。

建议检查所有警告，如果可能，启用 `raise_on_warnings`，以便在出现警告时引发异常。完全避免警告可能是不可能的，但如果你通过捕获异常或临时禁用 `raise_on_warnings` 来显式处理它们，至少可以确保你了解发生的警告，并能调查其原因。调查警告原因的一种方法是查看执行的确切 SQL 语句；这是下一个主题。

### 确定 SQL 语句

在某些情况下，执行的 SQL 语句非常明确，例如当你执行一条显式编写的 SQL 语句时。然而，在其他情况下，则不那么明确。你可能使用了参数、通过 X DevAPI 执行查询，或者使用了其他为你生成实际 SQL 语句的框架。

一旦你获得了语句，可以尝试手动执行它，例如通过 MySQL Shell。使用命令行客户端是调试 SQL 语句的好方法，MySQL Shell 既支持直接执行 SQL 语句，也支持使用 Python 代码。

让我们看看如何找出实际执行的 SQL 语句。有多种提取查询的方法。以下示例展示了如何获取游标的语句、X DevAPI 中的 SELECT 语句，以及使用 MySQL Performance Schema 的通用情况。

#### `cursor.statement`

当你使用游标时，可以在游标的 `statement` 属性中检索最后执行的查询。即使使用了参数，这也能正常工作，因为返回的查询已经完成了参数替换。以下示例展示了如何找到 SQL 语句：

```python
import mysql.connector
db = mysql.connector.connect(
option_files="my.ini",
)
cursor = db.cursor()
cursor.execute(
"SELECT * FROM world.city WHERE ID = %(id)s",
params={"id": 130}
)
print("Statement: {0};"
.format(cursor.statement))
db.close()
```

这将输出以下内容：

```
Statement: SELECT * FROM world.city WHERE ID = 130;
```

#### `mysqlx.SelectStatement.get_sql()`

对于 X DevAPI 中的 SELECT 语句，`get_sql()` 方法会返回基于查询定义生成的语句。其功能类似于游标语句属性，但不包含参数替换。以下是一个使用 `get_sql()` 检索语句的示例：

```python
import mysqlx
from config import connect_args
db = mysqlx.get_session(**connect_args)
world = db.get_schema("world")
city = world.get_table("city")
stmt = city.select()
stmt.where("ID = :city_id")
stmt.bind("city_id", 130)
print("Statement: {0}"
.format(stmt.get_sql()))
db.close()
```

该示例会输出以下结果：

```
Statement: SELECT * FROM world.city WHERE ID = :city_id
```

这里可能令人惊讶的是，实际 ID 并未出现，而是使用了占位符名称（`:city_id`）。X DevAPI 直到执行时才会应用绑定，因此当使用 `get_sql()` 生成 SQL 语句时，只能获取到占位符的名称。

#### 使用 Performance Schema

除了使用预处理语句的情况外，另一种可用的方法是查询 MySQL Performance Schema。在测试实例上执行此操作最为简便，因为可以确保没有其他查询在运行。在繁忙的服务器上也可以采用类似步骤，但需要更加小心并进行过滤，以从应用程序中找出相关查询。

为了使用 Performance Schema，你需要配置好相关设置，以便即使应用程序关闭了连接，查询也能被捕获并保留。一种方法是启用 `events_statements_history_long` 消费者，并禁用将用于检索查询的数据库连接的监控：

```sql
mysql> UPDATE performance_schema.setup_consumers
SET ENABLED = 'YES'
WHERE NAME = 'events_statements_history_long';
Query OK, 1 row affected (0.09 sec)
Rows matched: 1  Changed: 1  Warnings: 0
mysql> UPDATE performance_schema.threads
SET INSTRUMENTED = 'NO'
WHERE PROCESSLIST_ID = CONNECTION_ID();
Query OK, 1 row affected (0.11 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

此时，就可以执行应用程序中需要获取查询的那部分代码了。请参考清单 10-1 中的示例程序，该程序使用 `mysql.connector` 模块和 X DevAPI 的 CRUD 方式（共两个查询）对 `world` 模式中的 `city` 表执行了一个 SELECT 语句。

```
import mysql.connector
import mysqlx
from config import connect_args
# 使用传统 API 执行查询
db_trad = mysql.connector.connect(
option_files="my.ini")
cursor = db_trad.cursor()
sql = """SELECT *
FROM world.city
WHERE ID = %(id)s"""
params = {'id': 130}
cursor.execute(sql, params=params)
for row in cursor.fetchall():
print(row)
db_trad.close()
# 使用 X DevAPI 执行查询
dbx = mysqlx.get_session(**connect_args)
world = dbx.get_schema("world")
city = world.get_table("city")
city_stmt = city.select()
city_stmt.where("ID = :city_id")
city_stmt.bind("city_id", 131)
res = city_stmt.execute()
for row in res.fetch_all():
print("({0}, '{1}', '{2}', '{3}', {4})"
.format(
row[0], row[1],
row[2],row[3],row[4]
))
dbx.close()
```

清单 10-1
使用 `mysql.connector` 和 `mysqlx` 执行两个简单查询

执行完成后，你可以使用类似清单 10-2 中的语句来获取程序执行的查询。这里添加了 `LIMIT 8`，因为输出结果通常可能多达 10,000 行。由于其他连接执行的查询也会被记录，因此返回的前几行可能并非示例程序的查询，在这种情况下，可能需要增加输出中包含的行数。

```
mysql> SELECT THREAD_ID, EVENT_ID, EVENT_NAME, SQL_TEXT
FROM performance_schema.events_statements_history_long
ORDER BY THREAD_ID DESC, EVENT_ID
LIMIT 8\G
*************************** 1. row ***************************
THREAD_ID: 182
EVENT_ID: 1
EVENT_NAME: statement/sql/set_option
SQL_TEXT: SET NAMES 'utf8' COLLATE 'utf8_general_ci'
*************************** 2. row ***************************
THREAD_ID: 182
EVENT_ID: 2
EVENT_NAME: statement/sql/set_option
SQL_TEXT: SET NAMES utf8
*************************** 3. row ***************************
THREAD_ID: 182
EVENT_ID: 3
EVENT_NAME: statement/sql/set_option
SQL_TEXT: set autocommit=0
*************************** 4. row ***************************
THREAD_ID: 182
EVENT_ID: 4
EVENT_NAME: statement/com/Ping
SQL_TEXT: NULL
*************************** 5. row ***************************
THREAD_ID: 182
EVENT_ID: 5
EVENT_NAME: statement/sql/select
SQL_TEXT: SELECT *
FROM world.city
WHERE ID = 130
*************************** 6. row ***************************
THREAD_ID: 182
EVENT_ID: 7
EVENT_NAME: statement/com/Quit
SQL_TEXT: NULL
*************************** 7. row ***************************
THREAD_ID: 179
EVENT_ID: 1
EVENT_NAME: statement/sql/select
SQL_TEXT: /* xplugin authentication */ SELECT @@require_secure_transport, `authentication_string`, `plugin`,(`account_locked`='Y') as is_account_locked, (`password_expired`!
ord`, @@offline_mode and (`Super_priv`='N') as `is_offline_mode_and_not_super_user`,`ssl_type`, `ssl_cipher`, `x509_issuer`, `x509_subject` FROM mysql.user WHERE 'pyuser' = `u
*************************** 8. row ***************************
THREAD_ID: 179
EVENT_ID: 3
EVENT_NAME: statement/sql/select
SQL_TEXT: SELECT * FROM `world`.`city` WHERE (`ID` = 131)
8 rows in set (0.00 sec)
```

清单 10-2
从 Performance Schema 获取语句

`THREAD_ID = 182` 的行对应使用 `mysql.connector` 模块的查询，而 `THREAD_ID = 179` 的行对应 `mysqlx` 模块的查询。实际的线程和事件 ID 会有所不同，并且从这个例子可以看出，线程 ID 并非单调递增的（示例中先创建了 `THREAD_ID = 182` 的连接，后创建了 `THREAD_ID = 179` 的连接）。对于给定的线程 ID，语句按照 `EVENT_ID` 的顺序执行。

如你所见，通过 MySQL Connector/Python 执行一个查询时，也会执行其他查询和命令。高亮显示的两个查询正是你要求执行的查询。

`performance_schema.events_statements_history_long` 表不包含作为服务器端预处理语句执行的查询。这些查询可以在 `performance_schema.prepared_statements_instances` 中找到，但仅按预处理语句聚合，并且仅在应用程序连接期间可用。

还有一种获取已执行 SQL 语句的方法：通用查询日志。本章稍后将与其他 MySQL 服务器日志一起讨论。

一旦确认了实际查询的存在，如果问题仍未解决，你可能需要检查返回的原始数据。

### 检索原始数据

如果查询看起来正确，并且手动执行也能正常工作，那么问题可能出在返回数据的处理上。在使用游标时，一种调查问题是否出在此处的方法是请求以原始格式返回数据。

### 注意

原始结果数据仅支持与普通游标和缓冲游标一起使用。

当你获得原始数据后，可以查看其是否符合预期，并据此排查问题。必要时，可能需要查看 MySQL Connector/Python 的源代码，这是下一个主题。

### 阅读 MySQL Connector/Python 源代码

使用像 MySQL Connector/Python 这样的库的原因之一是你不想自己实现一个连接器，而是希望将其作为一个黑盒来使用。这也是目标，但编写 Python 程序有一个优势：你可以轻松地查看库是如何实现的，因为它们大部分是用 Python 本身编写的，你可以直接打开库文件，而不需要单独的源代码树。

如果你想查看源代码，有三种选择：

*   **直接查看正在使用的库文件**。这在你的开发系统上尤其有用，因为它允许你在库内部进行调试。完成后请务必重置代码，以免你的开发系统与生产系统出现不同的行为。重置的最佳方法是重新安装这些库。


*   从[`https://dev.mysql.com/downloads/connector/python/`](https://dev.mysql.com/downloads/connector/python/)下载最新发布的源代码，或从[`https://downloads.mysql.com/archives/c-python/`](https://downloads.mysql.com/archives/c-python/)下载旧版本的源代码。

*   从 MySQL GitHub 仓库[`https://github.com/mysql/mysql-connector-python`](https://github.com/mysql/mysql-connector-python)下载源代码。如果你熟悉 git，并且需要在可用的分支和版本之间切换，这可能是处理源代码的一种便捷方式。

如果你使用的是 C 扩展，只有少量源代码是用 Python 编写的。但是，你可以根据需要切换纯 Python 实现和 C 扩展实现，这是本节的最后一个主题。

### 更改实现

最后一个选项是更改你使用的是 MySQL Connector/Python 的纯 Python 实现还是 C 扩展实现。通常，使用哪种实现并不重要，但在某些极端情况下可能会存在差异。

你可以通过更改`use_pure`连接选项的值来切换这两种实现。默认情况下，此选项是禁用的。如果行为差异超出了本书或手册中描述的范围，则可能是 MySQL Connector/Python 中的错误；你可以在[`https://bugs.mysql.com/`](https://bugs.mysql.com/)记录一个错误。

### 提示

意外行为可能是由于 MySQL Connector/Python 中的错误导致的。版本越旧，这种情况的可能性就越大。建议使用该发布系列的最新补丁版本，以确保你拥有尽可能多的错误修复。发行说明可以在[`https://dev.mysql.com/doc/relnotes/connector-python/en/`](https://dev.mysql.com/doc/relnotes/connector-python/en/)找到。

最后要考虑的故障排除信息来源是 MySQL 服务器日志。

### MySQL 服务器日志

MySQL 服务器包含多个日志，这些日志对于调查正在发生的事情以及哪里出了问题非常有用。值得一看它们以及如何在调查 MySQL Connector/Python 程序中的问题时使用它们。

MySQL 服务器包含的日志有：

*   **错误日志**：当服务器端出现问题时，或者发生重要更改（例如启动和停止实例）时，MySQL 服务器实例会在此处记录消息。

*   **通用查询日志**：可以启用此日志来记录所有已执行的查询。

*   **慢查询日志**：此日志可用于记录所有执行时间超过特定时间量或未使用索引的查询。

*   **二进制日志**：此日志记录对模式或数据所做的所有更改，但不记录选择数据的查询。

*   **审计日志**：此日志可用于记录所有或部分查询。它类似于通用查询日志，但更灵活，功能更多，并且可以选择降低开销。此功能仅在企业版中可用，此处不再进一步讨论。如果你感兴趣，请参阅[`https://www.mysql.com/products/enterprise/audit.html`](https://www.mysql.com/products/enterprise/audit.html)。

每个日志都有自己的优势，因此不仅仅是启用其中一个的问题。为了更好地了解每个日志（审计日志除外），让我们更详细地介绍它们。

#### 错误日志

错误日志是查找 MySQL 服务器端问题的主要位置。但是，它也可能包含有关中止的连接、身份验证失败以及其他与客户端相关的问题的信息。

错误日志位置使用`log_error`选项指定。默认值取决于你的平台以及你启动 MySQL 的方式。建议始终显式设置此项，以便在配置文件中指定路径，并避免在主机名（在 Linux 和 Unix 上）更新时文件名发生变化。这还可以确保错误日志始终处于启用状态。

详细程度使用`log_error_verbosity`选项控制。它可以设置为 1、2 或 3。MySQL 8.0 中的默认值为 2。值越高，包含的不太重要的消息就越多。

*   **1**：错误消息

*   **2**：错误和警告消息

*   **3**：错误、警告和注意级别消息

在 MySQL 8.0 中，还有一类额外的消息：系统消息。无论`log_error_verbosity`的值如何，它们始终包含在内。

从开发角度来看，这些是最重要的设置。还有其他一些设置，例如记录到 syslog 设施和高级过滤选项。这些设置超出了本书的范围，但你可以在[`https://dev.mysql.com/doc/refman/en/error-log.html`](https://dev.mysql.com/doc/refman/en/error-log.html)阅读更多相关信息。

#### 通用查询日志

通用查询日志会在所有查询执行之前记录它们。这使得它在调试你没有显式编写和执行每个查询的问题时成为一个很好的资源。不利的一面是，通用查询日志有较大的性能开销，因此不建议在生产环境中启用它，除非是短时间使用。

### 注意

通用查询日志的开销很大。在生产系统上启用它时务必非常小心。不过，在开发系统中，它是用于调试的绝佳工具。

通用查询日志通过`general_log`选项启用，文件的位置可以通过`general_log_file`设置。默认位置是一个以主机名作为基本名称、以*.log*作为扩展名的文件。例如，你可以使用以下 SQL 命令启用通用查询日志并检查当前文件位置：

```
mysql> SET GLOBAL general_log = ON;
Query OK, 0 rows affected (0.07 sec)
mysql> SELECT @@global.general_log_file;
+----------------------------------+
| @@global.general_log_file        |
+----------------------------------+
| D:\MySQL\Data_8.0.11\general.log |
+----------------------------------+
1 row in set (0.00 sec)
```

通用日志文件的内容包括连接信息以及带有时间戳的执行查询。示例如下：


```
D:\MySQL\mysql-8.0.11-winx64\bin\mysqld.exe, Version: 8.0.11 (MySQL Community Server - GPL). started with:
TCP Port: 3306, Named Pipe: MySQL
Time                          Id Command  Argument
2018-05-13T04:53:35.717319Z  164 Connect  pyuser@localhost on using SSL/TLS
2018-05-13T04:53:35.717850Z  164 Query    SET NAMES 'utf8' COLLATE 'utf8_general_ci'
2018-05-13T04:53:35.718079Z  164 Query    SET NAMES utf8
2018-05-13T04:53:35.718304Z  164 Query    set autocommit=0
2018-05-13T04:53:35.718674Z  164 Query    SELECT *
FROM world.city
WHERE ID = 130
2018-05-13T04:53:35.719042Z  164 Quit
2018-05-13T04:53:36.167636Z  165 Connect
2018-05-13T04:53:36.167890Z  165 Query    /* xplugin authentication */ SELECT @@require_secure_transport, `authentication_string`, `plugin`,(`account_locked`='Y') as is_account_locked, (`password_expired`!='N') as `is_password_expired`, @@disconnect_on_expired_password as `disconnect_on_expired_password`, @@offline_mode and (`Super_priv`='N') as `is_offline_mode_and_not_super_user`,`ssl_type`, `ssl_cipher`, `x509_issuer`, `x509_subject` FROM mysql.user WHERE 'pyuser' = `user` AND 'localhost' = `host`
2018-05-13T04:53:36.169665Z  165 Query    SELECT * FROM `world`.`city` WHERE (`ID` = 131)
2018-05-13T04:53:36.170498Z  165 Quit
```

这与之前使用 Performance Schema 确定查询的示例相同。`Id` 列是连接 ID，因此不能与 Performance Schema 中的 `THREAD_ID` 进行比较。有关通用查询日志的更多信息，请参阅 [`https://dev.mysql.com/doc/refman/en/query-log.html`](https://dev.mysql.com/doc/refman/en/query-log.html)。

## 慢查询日志

慢查询日志是 MySQL 中调查慢查询的传统工具。如今，Performance Schema 提供了慢查询日志的大部分功能，但在某些情况下，你可能仍希望将日志记录到文件中，例如在 MySQL 重启时持久化日志。

慢查询日志通过 `slow_query_log` 选项启用。默认情况下，执行时间超过 `long_query_time` 秒的查询会被记录到由 `slow_query_log_file` 指定的文件中。管理查询（`ALTER TABLE`、`OPTIMIZE TABLE` 等）是一个例外，需要启用 `log_slow_admin_statements` 选项后才会被记录。

此外，还有 `log_queries_not_using_indexes` 选项，它会导致所有未使用索引的查询都被记录，无论查询执行时间多长。启用此选项时，将 `long_query_time` 增加到一个较大的值（例如 10000）可能很有用，这样可以只关注未使用索引的查询。`min_examined_row_limit` 可用于避免记录仅检查少量行的查询；例如，如果一个表只有 10 行，那么进行全表扫描是可以接受的。

有关慢查询日志的更多信息，请参阅 [`https://dev.mysql.com/doc/refman/en/slow-query-log.html`](https://dev.mysql.com/doc/refman/en/slow-query-log.html)。

## 二进制日志

二进制日志与其他日志有些不同，因为其主要目的不是记录异常情况或作为审计日志。它用于支持复制和基于时间点的恢复。然而，由于二进制日志记录了所有对模式和数据的更改，它也可以用于确定更改发生的时间。

在 MySQL 8.0.3 及更高版本中，二进制日志默认启用，并由 `log_bin` 选项控制。此选项既可用于启用二进制日志，也可用于设置二进制日志文件的路径和文件名前缀。要禁用二进制日志记录，请使用 `skip_log_bin` 选项。在给定的连接（会话）中，可以通过将 `sql_log_bin` 选项设置为 `OFF` 来禁用二进制日志记录，并通过将其设置为 `ON` 来重新启用：

```
mysql> SET SESSION sql_log_bin = OFF;
Query OK, 0 rows affected (0.04 sec)
mysql> -- 一些不希望被记录的查询
mysql> SET SESSION sql_log_bin = ON;
Query OK, 0 rows affected (0.00 sec)
```

更改 `sql_log_bin` 需要 `SYSTEM_VARIABLES_ADMIN` 或 `SUPER` 权限，并且只有在有充分理由的情况下才应这样做。如果二进制日志中缺少模式或数据更改，复制从库可能会变得不同步；也就是说，它不再拥有与主库相同的数据，这意味着需要重建从库。

二进制日志使用 MySQL 服务器安装中包含的 `mysqlbinlog` 工具进行读取。有关二进制日志的更多信息，请参阅 [`https://dev.mysql.com/doc/refman/en/binary-log.html`](https://dev.mysql.com/doc/refman/en/binary-log.html)。

到目前为止，本章展示了一种非常手动的问题排查方法。通过工具可以使这个过程更简单。下一节将讨论两个工具：MySQL Shell 和 PyCharm。

# 调试工具

对于简单的程序和简单的问题，通过阅读源代码、添加打印语句等方式进行手动调试可能更快地解决问题。然而，通常这不是最有效的方法。本节将介绍两个有助于调试 MySQL Connector/Python 程序的工具。首先，你将了解 MySQL Shell（在第 6 章中简要提及过），然后你将简要了解如何使用 PyCharm 进行调试。

## MySQL Shell

命令行客户端 MySQL Shell 于 2017 年 4 月首次作为 GA 版本发布。它旨在成为下一代工具，不仅用于执行 SQL 查询，还用于执行管理任务以及使用 Python 和 JavaScript 执行代码。

MySQL Shell 本身并不是一个调试工具。然而，由于它是交互式的，并且同时支持 Python 和直接的 SQL 语句，因此它是试验和调查代码及查询如何工作的便捷方式。它还包含对 X DevAPI 的支持，因此你可以交互式地调试使用 `mysqlx` 模块的代码。

### 注意

MySQL Shell 中并不包含 MySQL Connector/Python。因此，使用 MySQL Connector/Python 的程序与使用 MySQL Shell 时，在 X DevAPI 的调用上会存在一些差异。不过，API 本身是相同的。

你可以从与 MySQL Connector/Python 和 MySQL Server 相同的位置下载 MySQL Shell。社区版下载链接为 [`https://dev.mysql.com/downloads/shell/`](https://dev.mysql.com/downloads/shell/)。如果你在 Microsoft Windows 上使用 MySQL Installer，也可以通过该方式安装 MySQL Shell。安装完成后（安装过程留给读者作为练习），你可以通过以下几种方式启动它：

*   在 shell 中执行 `mysqlsh` 二进制文件。这是 Linux 和 Unix 上最常见的方式，但在 Microsoft Windows 上同样适用。

*   在 Microsoft Windows 上，你也可以从“开始”菜单中启动它。

从 shell 中调用 `mysqlsh` 的一个优势是可以在命令行中指定选项；例如，`--py` 以 Python 模式启动 MySQL Shell。启动后，你会看到类似图 10-1 所示的提示符。

![../images/463459_1_En_10_Chapter/463459_1_En_10_Fig1_HTML.jpg](img/463459_1_En_10_Fig1_HTML.jpg)

图 10-1 MySQL Shell 欢迎信息

为了在印刷品中显示效果更好，截图中的颜色已做调整。默认配色方案针对黑色背景进行了优化。提示符会显示当前 shell 所处的模式。三种模式总结于表 10-1 中。

表 10-1 MySQL Shell 模式

| 模式 | 提示符 | 命令行 | 命令 |
| --- | --- | --- | --- |
| JavaScript | JS | `--js` | `\js` |
| Python | Py | `--py` | `\py` |
| SQL | SQL | `--sql` | `\sql` |

`提示符`列显示了提示符文本中用于表示模式的缩写。`命令行`列包含了从命令行启动 MySQL Shell 时启用该模式的选项。`命令`列显示了在 shell 内部用于切换模式的命令。

在 MySQL Shell 中执行 Python 代码时，可以使用六个全局对象：

*   `mysqlx`：`mysqlx` 模块；但该模块与 MySQL Connector/Python 中的 `mysqlx` 模块并不完全相同（不过非常相似）。
*   `session`：保存与 MySQL Server 连接的会话对象。
*   `db`：如果在创建连接时 URI 中定义了模式，则为模式对象。
*   `dba`：该对象包含用于管理 MySQL InnoDB Cluster 的方法。
*   `shell`：一个包含各种通用方法的对象，例如用于配置 MySQL Shell 的方法。
*   `util`：该对象包含各种实用方法。

清单 10-3 展示了一个使用 MySQL Shell 测试代码的示例，该代码创建了一个集合并添加了两个文档。

```
JS> \py
Switching to Python mode...
Py> \c pyuser@localhost
Creating a session to 'pyuser@localhost'
Enter password: **********
Fetching schema names for autocompletion... Press ^C to stop.
Your MySQL connection id is 179 (X protocol)
Server version: 8.0.11 MySQL Community Server - GPL
No default schema selected; type \use  to set one.
Py> session

Py> session.drop_schema('py_test_db')
Py> db = session.create_schema('py_test_db')
Py> people = db.create_collection('people')
Py> add_stmt = people.add(
...   {
...     "FirstName": "John",
...     "LastName": "Doe"
...   }
... )
...
Py> add_stmt.add(
...   {
...     "FirstName": "Jane",
...     "LastName": "Doe"
...   }
... )
...
Query OK, 2 items affected (0.1715 sec)
Py> find_stmt = people.find("FirstName = 'Jane'")
Py> find_stmt.fields("FirstName", "LastName")
[
{
"FirstName": "Jane",
"LastName": "Doe"
}
]
1 document in set (0.0007 sec)
Py> \sql
Switching to SQL mode... Commands end with ;
SQL> SELECT _id,
...        doc->>'$.FirstName' AS FirstName,
...        doc->>'$.LastName' AS LastName
...   FROM py_test_db.people;
+------------------------------+-----------+----------+
| _id                          | FirstName | LastName |
+------------------------------+-----------+----------+
| 00005af3e4f700000000000000a2 | John      | Doe      |
| 00005af3e4f700000000000000a3 | Jane      | Doe      |
+------------------------------+-----------+----------+
2 rows in set (0.0006 sec)
SQL> \q
Bye!
```

清单 10-3 使用 MySQL Shell

示例中的提示符已被修改为仅显示语言模式。该示例包含以下几个步骤：

1.  切换到使用 Python。
2.  连接到 MySQL。
3.  如果 `py_test_db` 模式存在，则删除它。
4.  创建 `py_test_db` 模式。
5.  创建 `people` 集合。
6.  向 `people` 集合中添加两个人。
7.  使用 CRUD 读取语句查询 `people` 集合。
8.  切换到 SQL 模式。
9.  使用 SQL 查询 `people` 集合（此时被视为表）。

到目前为止，大多数步骤应该看起来很熟悉；但仍有几点需要注意。首先，一旦创建了连接，`session` 变量就会自动设置。其次，当将 Jane Doe 添加到 `add_stmt` 时，即使没有调用 `execute()`，该语句也会被执行。查找语句也类似。这是 MySQL Shell 的一个特性。当你使用 CRUD 方法且未将结果赋值给变量时，会隐式调用 `execute()`。

在示例的最后，使用 SQL 语句检索了 `people` 集合中的记录。这里使用了 `->>` 运算符，它结合了提取字段和去除引号的功能。MySQL 有两种从 JSON 文档中提取值的简写符号。`->` 运算符等同于 `JSON_EXTRACT()` 函数，而 `->>` 等同于 `JSON_UNQUOTE(JSON_EXTRACT())`。

使用 MySQL Shell 还可以做更多事情。掌握它的最佳方法就是开始使用它。虽然它起初可能看起来像一个复杂的工具，但有几个内置资源可以在你遇到困难时提供帮助。首先是 `--help` 命令行参数。这将提供 MySQL Shell 的高级描述，包括命令行参数列表。此外，所有与 X DevAPI 相关的对象都内置了帮助功能，你可以通过执行 `help()` 方法来获取。这不仅适用于前面列出的全局变量，也适用于其他对象，例如集合。对于上一个清单中的 `people` 集合，其帮助文本如清单 10-4 所示。

```
Py> people = db.get_collection('people')
Py> people.help()
文档是一组键值对，由 JSON 对象表示。
文档在内部使用 MySQL 二进制 JSON 对象表示，
通过 JSON MySQL 数据类型实现。
字段的值可以包含其他文档、数组和
文档列表。
当前支持以下属性。
- name    该数据库对象的名称。
- session 该数据库对象的 Session 对象。
- schema  该数据库对象的 Schema 对象。
当前支持以下函数。
- add                 向集合中插入一个或多个文档。
- add_or_replace_one  替换或添加集合中的文档。
- create_index        在集合上创建索引。
- drop_index          删除集合上的索引。
- exists_in_database  验证该对象是否存在于数据库中。
- find                从集合中检索符合指定条件的文档。
- get_name            返回该数据库对象的名称。
- get_one             从集合中获取具有给定 _id 的文档。
- get_schema          返回该数据库对象的 Schema 对象。
- get_session         返回该数据库对象的 Session 对象。
- help                提供有关此类及其成员的帮助信息。
- modify              创建集合更新处理器。
- remove              创建文档删除处理器。
- remove_one          删除具有给定 _id 值的文档。
- replace_one         用新文档替换现有文档。
清单 10-4
集合的 help() 方法的输出
```

### 提示

使用 `mysqlsh --help` 获取 MySQL Shell 的高级帮助，并使用 X DevAPI 对象的 `help()` 方法获取更具体的帮助。如需在线帮助，另请参阅 [`https://dev.mysql.com/doc/refman/en/mysql-shell.html`](https://dev.mysql.com/doc/refman/en/mysql-shell.html) 和 [`https://dev.mysql.com/doc/refman/en/mysql-shell-tutorial-python.html`](https://dev.mysql.com/doc/refman/en/mysql-shell-tutorial-python.html)。

除了 MySQL Shell，还有其他调试工具可供选择。对于专用的 Python IDE，我们来看看 PyCharm。

### PyCharm

有许多编辑器和 IDE 可用于源代码编辑和调试。其中一款 IDE 是 PyCharm，它是专门为 Python 使用而编写的。PyCharm 的全部潜力超出了本书的范围，这个简短的示例更多地是为了展示使用 IDE 进行开发和故障排除的思路，而不是如何使用 PyCharm 的说明。

### 注意

本示例使用 PyCharm，但其他 IDE 也具有类似功能。请使用你熟悉、符合需求且公司可用的 IDE。

PyCharm 可从产品主页 [`https://www.jetbrains.com/pycharm/`](https://www.jetbrains.com/pycharm/) 下载。该 IDE 适用于 Microsoft Windows、macOS 和 Linux。安装过程很简单，假设你已经安装了 PyCharm。

要开始使用 PyCharm，你需要创建一个新项目。这可以从欢迎屏幕完成，如图 10-2 所示。

![../images/463459_1_En_10_Chapter/463459_1_En_10_Fig2_HTML.jpg](img/463459_1_En_10_Fig2_HTML.jpg)

图 10-2

PyCharm 欢迎屏幕

点击 `Create New Project` 后，选择项目名称，如图 10-3 所示。在本例中，名称为 `MySQL Connector-Python Revealed`。

![../images/463459_1_En_10_Chapter/463459_1_En_10_Fig3_HTML.jpg](img/463459_1_En_10_Fig3_HTML.jpg)

图 10-3

创建新项目

项目创建完成后，你将进入 IDE 环境本身。在这里，你可以创建新的源文件、执行源文件、调试它们等。第一步是确保 MySQL Connector/Python 可用。PyCharm 将项目所需的所有文件与项目隔离，因此你需要先为项目安装 MySQL Connector/Python。这可以通过“设置”页面完成，通过选择顶部菜单中的 `File`，然后选择 `Settings` 进入，如图 10-4 所示。

![../images/463459_1_En_10_Chapter/463459_1_En_10_Fig4_HTML.jpg](img/463459_1_En_10_Fig4_HTML.jpg)

图 10-4

导航到设置

在设置中，有一个部分可以配置项目本身。这包括从 PyPi 安装包。由于 MySQL Connector/Python 可从 PyPi 获得，因此你将执行此操作。项目解释器设置屏幕如图 10-5 所示。

![../images/463459_1_En_10_Chapter/463459_1_En_10_Fig5_HTML.jpg](img/463459_1_En_10_Fig5_HTML.jpg)

图 10-5

项目解释器设置屏幕

你可以使用已安装包列表区域右上角的绿色 + 图标添加包。这将带你进入如图 10-6 所示的屏幕，你可以在其中搜索或浏览要安装的包。

![../images/463459_1_En_10_Chapter/463459_1_En_10_Fig6_HTML.jpg](img/463459_1_En_10_Fig6_HTML.jpg)

图 10-6

搜索和浏览要安装的 PyPi 包

查找 MySQL Connector/Python 最简单的方法是搜索包名称：`mysql-connector-python`。选择包后，你可以查看其详细信息。确保包的作者是 `Oracle and/or its affiliates`，并且版本为 8.0.11 或更高。你可以选择不同于最新版本的版本，但通常建议使用为你选择的版本。点击 `Install Package` 安装包。

安装需要一些时间，因为必须下载并安装包及其依赖项。返回设置屏幕后，你可以看到其他几个包已作为依赖项被拉入，包括 protobuf 包。点击 `OK` 返回主 IDE 窗口，现在你可以在其中创建第一个 Python 程序。

要创建新的源文件，请单击左侧菜单中的项目文件夹，然后选择顶部菜单中的 `File`（与进入设置相同），然后选择 `New`。选择创建新文件并将其命名为 `test.py`。以相同的方式创建第二个文件，命名为 `my.ini`（你可以选择格式为 `Text`）。

在 `my.ini` 文件中，你可以输入连接 MySQL 时常用的 MySQL Connector/Python 配置：

```
[connector_python]
user     = pyuser
host     = 127.0.0.1
port     = 3306
password = Py@pp4Demo
```

你可以使用 CTRL + s 保存文件。然后转到 `test.py` 文件，输入并保存你的程序：

```
import mysql.connector
db = mysql.connector.connect(
option_files="my.ini", use_pure=True)
cursor = db.cursor()
cursor.execute("SELECT * FROM city")
db.close()
```

图 10-7 显示了输入代码后的编辑器界面。

![../images/463459_1_En_10_Chapter/463459_1_En_10_Fig7_HTML.jpg](img/463459_1_En_10_Fig7_HTML.jpg)

图 10-7

代码编辑器

此时正是 IDE 发挥其强大功能的时候，因为你现在可以执行或调试代码了。这些操作可以通过 `Run` 菜单访问。请随意尝试运行代码。该示例包含一个错误；查询本应为 `SELECT * FROM world.city`。这个错误会导致抛出 `MySQL ProgrammingError` 异常，因为查询所针对的数据库未被选中：

```
mysql.connector.errors.ProgrammingError: 1046 (3D000): No database selected
Process finished with exit code 1
```

如果你选择 `Debug` 而不是“运行”程序，那么 IDE 会检测到该异常。与从控制台运行程序时仅输出相同的回溯信息不同，你还会获得调试器输出，并可以访问发生异常的源代码；在本例中，异常是在 MySQL Connector/Python 的 `connection.py` 文件中触发的。图 10-8 显示了部分信息以及 `connection.py` 文件在异常发生点被打开的情况。

![../images/463459_1_En_10_Chapter/463459_1_En_10_Fig8_HTML.jpg](img/463459_1_En_10_Fig8_HTML.jpg)

图 10-8 调试异常

由于异常是在 `mysql.connector` 代码内部触发的，这表明存在以下问题之一：

*   查询无效。
*   程序以无效方式使用了 MySQL Connector/Python。
*   MySQL Connector/Python 中存在一个错误。

在这种情况下，解决这个错误很容易；只需将查询替换为 `SELECT * FROM world.city` 即可。在这种情况下，甚至异常中的错误信息就足够了。然而，在更大的程序和更复杂的工作流程中，确定错误的位置和原因可能会困难得多。像本例这样使用 IDE，可以使解决问题变得更容易、更快捷。

### 提示

即使拥有 IDE 的强大功能，也不要低估异常返回的错误信息的有用性。它通常会提供足够的信息，以便你确定问题所在。

这只是使用 IDE 的冰山一角。还有许多其他功能，例如单步执行代码、使用断点等。

关于故障排除的通用讨论到此结束。在结束之前，我将讨论一些具体的错误和问题示例。

## 故障排除示例

本章的最后一部分专门讨论使用 MySQL Connector/Python 时可能遇到的几个问题示例。这绝非详尽无遗，但希望能让你了解可能遇到的问题以及如何处理它们。

### 注意

其中一些示例可能看起来有些牵强。然而，我多年来一直从事 MySQL 支持工作，并且多次见过这类错误——我自己也犯过。它们在现实世界中确实会发生。

### 发现未读取的结果

当你使用 `mysql.connector` 模块时，可能会发生“发现未读取的结果”错误。该异常使用 `InternalError` 类。它是由在完全消耗完前一个查询的结果集之前尝试执行新查询引起的。

导致该错误的一个基本示例是：

```python
import mysql.connector
db = mysql.connector.connect(
option_files="my.ini",
database="world"
)
cursor = db.cursor()
cursor.execute("SELECT * FROM city")
cursor.execute("SELECT * FROM country")
db.close()
```

如果你执行此示例，最终会得到一个 `InternalError` 异常。确切的回溯信息取决于 MySQL Connector/Python 的安装位置和版本，但看起来类似于以下输出：

```
Traceback (most recent call last):
File "test.py", line 10, in 
cursor.execute("SELECT * FROM country")
File "C:\Users\jesper\AppData\Local\Programs\Python\Python36\lib\site-packages\mysql\connector\cursor_cext.py", line 232, in execute
self._cnx.handle_unread_result()
File "C:\Users\jesper\AppData\Local\Programs\Python\Python36\lib\site-packages\mysql\connector\connection_cext.py", line 599, in handle_unread_result
raise errors.InternalError("Unread result found")
mysql.connector.errors.InternalError: Unread result found
```

这种情况最有可能发生在你使用了第一个查询的部分结果，但遇到某些条件触发了第二个查询时。还要记住，整个连接只能有一个未处理的结果，因此如果你需要并行执行多个查询，你需要使用两个连接，或者确保前一个结果已被完全消耗，例如，通过使用缓冲游标。

`mysql.connector` 模块要求你在执行第二个查询之前，指明如何处理第一个查询的剩余结果。有几种处理方法：

*   显式地获取所有剩余行。
*   使用 C 扩展时，使用连接对象的 `free_result()` 方法显式释放结果集。在版本 8.0.11 及更早版本中，即使所有行都已被获取，使用 C 扩展时也需要执行此操作。
*   如果需要并行执行查询，请对除最后一个查询之外的所有查询使用缓冲游标，如第 4 章的“缓冲结果”部分所述。
*   启用 `consume_results` 选项。这会告诉 MySQL Connector/Python 在执行新查询时自动丢弃剩余的行。

通常，前两种方法是首选，因为它们明确说明了意图，并避免了在应用程序中将整个结果保留在内存中的开销。最不推荐的方法是自动消耗结果，因为这很容易隐藏编程错误。

`mysqlx` 模块会自动丢弃未处理的结果，其方式与为 `mysql.connector` 模块启用 `consume_results` 相同。

### 数据过长或超出范围值

如果你曾使用旧版 MySQL 服务器（5.6 及更早版本）并升级到 MySQL 5.7 及更高版本，你可能会发现之前运行正常的应用程序开始抛出数据过长或超出范围的错误。这种情况也可能发生在新应用程序或旧版 MySQL 服务器上，但在新版 MySQL 服务器中更常见。

可能遇到的两种错误示例如下：

```
mysql.connector.errors.DataError: 1406 (22001): Data too long for column 'Code' at row 1
mysql.connector.errors.DataError: 1264 (22003): Out of range value for column 'IndepYear' at row 1
```

如前一章所述，原因是 MySQL 5.7 及更高版本默认启用了严格模式。这意味着，如果 `INSERT` 或 `UPDATE` 语句中提供的数据不符合列定义，查询将被拒绝，而不会尝试强行调整数据。触发*数据过长错误*的 `INSERT` 语句示例如下：

```python
import mysql.connector
db = mysql.connector.connect(
option_files="my.ini",
database="world"
)
cursor = db.cursor()
db.start_transaction()
cursor.execute("""
INSERT INTO country (Code, Name)
VALUES ('Foobar', 'Foobar Country')""")
db.rollback()
db.close()
```

回溯和异常的示例如下：

```
Traceback (most recent call last):
File "C:\Users\jesper\AppData\Local\Programs\Python\Python36\lib\site-packages\mysql\connector\connection_cext.py", line 377, in cmd_query
raw_as_string=raw_as_string)
_mysql_connector.MySQLInterfaceError: Data too long for column 'Code' at row 1
During handling of the above exception, another exception occurred:
Traceback (most recent call last):
File "test.py", line 13, in 
VALUES ('Foobar', 'Foobar Country')""")
File "C:\Users\jesper\AppData\Local\Programs\Python\Python36\lib\site-packages\mysql\connector\cursor_cext.py", line 264, in execute
raw_as_string=self._raw_as_string)
File "C:\Users\jesper\AppData\Local\Programs\Python\Python36\lib\site-packages\mysql\connector\connection_cext.py", line 380, in cmd_query
sqlstate=exc.sqlstate)
mysql.connector.errors.DataError: 1406 (22001): Data too long for column 'Code' at row 1
```

`Code` 列定义为 `char(3)`，因此六字符的代码无法放入该列。处理此类错误有几种可行的方法：

*   修改列定义以能够存储数据。

*   修改应用程序中的数据以满足列定义。例如，如果可以截断字符串或四舍五入数字，请显式执行此操作。

*   如果错误发生在数据并非直接来自应用程序，而是从一个表插入到另一个表的查询中，且可以接受，则在查询中处理数据。例如，可以使用 `LEFT()` 函数在字符串超过指定字符数时进行截断。

*   通过从 `sql_mode` 变量中移除 `STRICT_TRANS_TABLES` 来禁用严格模式。这是最不推荐的解决方案，因为你很可能最终得到与预期不同的数据库数据。

数据一致性是一个重要特性。严格模式的存在正是为了帮助你实现这一点，因此只有在别无选择时才禁用它。

### 注意

禁用严格模式将允许静默数据损坏。除非别无选择，否则不要禁用它。

### 数据更改丢失

如果你发现应用程序所做的更改未能持久保存，或者仅从进行更改的同一连接可见，而其他连接不可见，那么你很可能是没有提交更改。这种情况最可能发生在你禁用了 `autocommit`（`mysql.connector` 模块的默认设置）时。

另一种发现此问题的方式是，在复制设置中，更改似乎在复制源上可见（前提是你从进行更改的同一连接查询数据），但更改似乎并未复制。

这是一个可能让你在极短时间内愁白头发的问题；然后，当你发现原因时，你恨不得拔光所有头发。问题在于，默认情况下 MySQL 服务器启用了 `autocommit`，因此当你使用禁用了它的连接器时，很容易中招。清单 10-5 中展示了一个简单示例。

```python
import mysql.connector
db1 = mysql.connector.connect(
option_files="my.ini",
database="world",
autocommit=False
)
db2 = mysql.connector.connect(
option_files="my.ini",
database="world",
)
cursor1 = db1.cursor()
cursor2 = db2.cursor()
sql = """
SELECT Population
FROM city
WHERE ID = 130"""
cursor1.execute("""
UPDATE city
SET Population = 5000000
WHERE ID = 130""")
cursor1.execute(sql)
row1 = cursor1.fetchone()
print("Connection 1: {0}"
.format(row1[0]))
cursor2.execute(sql)
row2 = cursor2.fetchone()
print("Connection 2: {0}"
.format(row2[0]))
db1.close()
db2.close()
```

清单 10-5 看似数据丢失

`db1` 连接禁用了自动提交，这意味着 MySQL 会在执行查询时自动启动事务并保持其打开状态。由于没有提交事务，事务隔离阻止了其他连接看到这些数据。程序的输出显示了更新后每个连接查看到的人口数据：

```
Connection 1: 5000000
Connection 2: 3276207
```

即使更改已提交，此问题也可能以更隐蔽的方式出现。如果另一个连接在提交之前以默认事务隔离级别（可重复读）打开了一个事务，那么该第二个连接将一直看到旧数据，直到它关闭自己的事务。

此问题的可能解决方案包括：

*   确保在操作完成后始终提交或回滚事务。这也适用于 `SELECT` 语句。

*   启用 `autocommit` 选项。这是 MySQL 服务器和 X DevAPI 的默认设置（它继承 MySQL 服务器的设置）。

两种解决方案没有明显的优劣之分。启用自动提交功能不太可能引起意外，特别是如果你已经习惯了这种行为。此外，当启用 `autocommit` 选项时，如果 InnoDB 存储引擎确定语句无法更改数据且未启动显式事务，它会将事务更改为只读模式。

### 此 MySQL 版本不允许使用该命令

此错误可能引起很多困惑。你的应用程序运行良好。然后你升级了 MySQL 服务器。突然你被告知此 MySQL 版本不允许使用某个命令。这是什么意思？

完整错误消息的示例如下：

```
mysql.connector.errors.ProgrammingError: 1148 (42000): The used command is not allowed with this MySQL version
```

此错误略有误导性。它与 MySQL 版本无关，只是默认值可能发生了变化。当你尝试使用 `LOAD DATA LOCAL INFILE` 语句，并且 MySQL 服务器或 MySQL Connector/Python 中禁用了加载本地文件的支持时，就会发生此错误。

MySQL 服务器允许加载本地文件的选项是 `local_infile`。它在 MySQL 5.7 及更早版本中默认启用，但在 MySQL 8.0 中禁用。MySQL Connector/Python 的选项是 `allow_local_infile`，在所有近期版本中默认启用。

如果你需要使用 `LOAD DATA LOCAL INFILE`，解决方案是同时启用 MySQL 服务器的 `local_infile` 选项和 MySQL Connector/Python 的 `allow_local_infile` 选项。

### 注意

在允许使用 `LOAD DATA LOCAL INFILE` 之前，请阅读 [`https://dev.mysql.com/doc/refman/en/load-data-local.html`](https://dev.mysql.com/doc/refman/en/load-data-local.html) 了解安全影响信息。

### 批量更改导致数据损坏或错误

数据正变得越来越标准化，即便不是遵循单一标准，也是遵循多个标准。如今，全球在字符集方面使用 UTF-8，JSON 和 XML 格式常用于存储或传输需要灵活自描述模式的数据，等等。然而，仍然有很多机会让你陷入困境。

如果你发现自己正在将数据加载到数据库或执行一批 SQL 语句，但结果数据似乎已损坏，或者作业因错误而完全失败，那么你很可能遇到了字符集或行尾符混合使用的问题。这种混合使用导致的结果差异很大。

例如，如果你将 UTF-8 编码的数据文件当作 Latin1 编码加载，那么永远不会发生错误，因为 Latin1 可以处理任何字节序列。如果反过来，则很可能会导致一个关于 UTF-8 无效字节序列的错误。如果你尝试加载以 Latin1 编码的字符串“Wür”，但将其当作 UTF-8 处理，你将收到以下错误消息：

```
mysql.connector.errors.DatabaseError: 1300 (HY000): Invalid utf8mb4 character string: 'W'
```

行尾符的更改更有可能导致多行数据被插入到一个字段中，或者行尾符的一部分未被消耗。

当你使用 `LOAD DATA [LOCAL] INFILE` 时，建议始终明确指定文件中预期的字符集和文件行尾符。这可以确保对 MySQL 服务器默认值、操作系统或类似内容的更改不会导致文件被错误地解释。这些问题的常见来源是在 Microsoft Windows 上准备和测试作业，但生产系统却在 Linux 上，反之亦然。

### 创建连接时出现不支持的参数

当你使用 `mysql.connector` 模块时，有几种创建连接的方法。灵活性是好事，但也为因混淆不同方法而导致的潜在错误留下了空间。创建连接时容易发生的一个问题是，你会收到一个由不支持的参数引起的 `AttributeError` 错误。

由不支持的参数导致的错误示例是 `use_pure` 参数，但也可能由其他参数引起：

```
AttributeError: Unsupported argument 'use_pure'
```

具体针对 `use_pure`，当你使用 `mysql.connector` 模块时，该参数仅在你使用 `mysql.connector.connect()` 函数创建连接时才被允许。这是一个包装函数，确保你获得纯 Python 或 C 扩展实现的对象。因此，如果你没有显式选择底层类来创建实例，那么包含 `use_pure` 参数才有意义。

该问题也可能由向 MySQL 配置文件中添加诸如 `use_pure` 之类的参数引起，而该参数只有 `mysql.connector.connect()` 函数才能理解。`mysql.connector.connect()` 函数本身不会查看配置文件中的配置，而只是将其传递给底层的连接类。因此，配置文件中的选项必须能被连接对象本身理解。

如果你遇到这样的错误，请查看该选项是在哪里定义的。如果它是在配置文件中定义的，请将其移到对 `mysql.connector.connect()` 的调用中，看看是否有帮助。显然，你还应该检查拼写错误。

### MySQL 服务器错误日志中的中止连接

检查 MySQL 错误日志时，一个常见问题是关于中止连接的许多注释。这在 MySQL Server 5.7 中尤其常见，因为该版本的错误日志详细程度默认高于其他 MySQL 服务器版本。

中止连接可能由多种原因触发，例如网络问题。然而，就编写 MySQL Connector/Python 程序而言，更有趣的原因是应用程序没有正确关闭连接。这可能是因为应用程序崩溃，或者它没有显式关闭其数据库连接。

以下示例可用于触发关于中止连接的消息：

```
import mysql.connector
db = mysql.connector.connect(
option_files="my.ini", use_pure=True)
# 执行一些数据库工作，但不要
# 关闭连接 (db.close())。
exit()
```

MySQL 错误日志中产生的消息类似于以下示例：

```
2018-03-04T07:28:22.753264Z 148 [Note] [MY-010914] Aborted connection 148 to db: 'unconnected' user: 'pyuser' host: 'localhost' (Got an error reading communication packets).
```

该消息仅在 MySQL 服务器将 `log_error_verbosity` 选项设置为 3 时才会显示，并且确切消息取决于 MySQL 服务器版本。你还可以通过检查 MySQL 服务器中的 `Aborted_clients` 状态变量来监控中止连接的数量。

该问题的解决方案是确保在终止应用程序之前正确关闭所有连接：

```
db.close()
```

不幸的是，有一种情况并不那么容易解决。当你使用连接池时，没有官方的方法来关闭连接。对连接使用 `close()` 方法并不会关闭底层连接，而是将其返回到池中。这意味着当应用程序关闭时，池中的每个连接都会产生一个中止连接。目前，可以选择忽略这些消息、降低错误日志详细程度，或者设置错误日志过滤器（仅在 MySQL Server 8.0 中支持）。无论哪种情况，这也会妨碍你注意到网络或应用程序的真正问题。

### 锁问题

锁问题通常极难调试。它们通常需要特定的工作负载才能显现锁竞争，因此按需复现问题可能很困难。以下讨论将概述在调查锁问题时可用的一些工具。

如果你能在锁问题发生时捕获它，那么 `sys.innodb_lock_waits` 视图是开始调查的绝佳起点。它将显示持有锁的连接和等待锁的连接的相关信息。清单 10-6 中展示了一个示例。具体输出取决于 MySQL 服务器版本；该示例来自 8.0 版本。

```
mysql> SELECT * FROM sys.innodb_lock_waits\G
*************************** 1\. row ***************************
wait_started: 2018-03-06 21:28:45
wait_age: 00:00:19
wait_age_secs: 19
locked_table: `world`.`city`
locked_table_schema: world
locked_table_name: city
locked_table_partition: NULL
locked_table_subpartition: NULL
locked_index: PRIMARY
locked_type: RECORD
waiting_trx_id: 29071
waiting_trx_started: 2018-03-06 21:28:45
waiting_trx_age: 00:00:19
waiting_trx_rows_locked: 1
waiting_trx_rows_modified: 0
waiting_pid: 154
waiting_query: UPDATE world.city SET Population = Population + 1 WHERE ID = 130
waiting_lock_id: 29071:2:7:41
waiting_lock_mode: X
blocking_trx_id: 29069
blocking_pid: 151
blocking_query: NULL
blocking_lock_id: 29069:2:7:41
blocking_lock_mode: X
blocking_trx_started: 2018-03-06 21:26:20
blocking_trx_age: 00:02:44
blocking_trx_rows_locked: 1
blocking_trx_rows_modified: 1
sql_kill_blocking_query: KILL QUERY 151
sql_kill_blocking_connection: KILL 151
1 row in set (0.00 sec)
清单 10-6
InnoDB 锁等待信息
```

这些信息包括等待开始时间以及等待时长（同时以小时:分钟:秒格式和秒数表示）。接下来的几列包含被锁定的表和索引的信息，以及锁类型。然后是关于等待连接的信息，包括当前正在执行的查询。阻塞连接的相同信息也会被包含。最后，有两个 SQL 语句可用于终止阻塞查询或连接。

在示例中，阻塞查询为 `NULL`。这意味着该连接当前没有执行任何查询。那么它又是如何持有锁的呢？答案是存在一个活跃的事务。当事务内部执行查询时，可能需要持有锁直到事务完成。空闲但活跃的事务是锁问题更常见的原因之一。

可用于调查 InnoDB 和元数据锁问题的其他一些资源包括：

*   `sys.schema_table_lock_waits`：此视图类似于 `sys.innodb_lock_waits` 视图，但包含有关元数据锁等待的信息。必须启用 `wait/lock/metadata/sql/mdl` Performance Schema 工具，此视图才能工作。该工具在 MySQL Server 8.0 中默认启用，但在 5.7 版本中未启用。

*   `performance_schema.data_locks`：此表是 MySQL Server 8.0 中的新表，包含有关 InnoDB 持有的锁的信息。它被 `sys.innodb_lock_waits` 使用。

*   `performance_schema.data_lock_waits`：此表是 MySQL Server 8.0 中的新表，包含有关 InnoDB 锁等待的信息。它被 `sys.innodb_lock_waits` 使用。

*   `information_schema.INNODB_LOCKS`：MySQL Server 5.7 中与 `performance_schema.data_locks` 对应的表。它仅包含有关另一个事务正在等待的锁的信息。它被 `sys.innodb_lock_waits` 使用。

*   `information_schema.INNODB_LOCK_WAITS`：MySQL Server 5.7 中与 `performance_schema.data_lock_waits` 对应的表。它被 `sys.innodb_lock_waits` 使用。

*   `information_schema.INNODB_TRX`：有关正在进行的 InnoDB 事务的信息。它被 `sys.innodb_lock_waits` 使用。

*   `performance_schema.metadata_locks`：有关元数据锁的信息。它被 `sys.table_lock_waits` 视图使用。

*   `SHOW ENGINE INNODB STATUS`：用于生成 InnoDB 监控输出的语句。当全局变量 `innodb_status_output_locks` 启用时，事务列表还将包含有关锁的信息。输出还将包含有关最近发生的死锁的详细信息。

*   `innodb_print_all_deadlocks`：当此全局变量启用时，有关所有 InnoDB 死锁的信息将打印到 MySQL 错误日志中。请注意，输出非常冗长，因此如果您有很多死锁，可能会使日志中的其他注释、警告和错误难以被注意到。

虽然有多个来源可用于调查锁问题，但理解这些数据可能很困难。提供相关指南超出了本书的范围。然而，这绝对是一个熟能生巧的案例。值得花时间仔细研究一些锁问题的输出。例如，自己创建一个锁等待或死锁场景。这样你就知道是什么导致了锁冲突，这可以使理解各种来源提供的信息变得更容易。

## 总结

本章探讨了在使用 MySQL Connector/Python 开发应用程序时出现的问题的故障排除。故障排除需要多年的实践才能掌握，但希望本介绍能让入门变得更容易。

本章首先展示了一些获取问题信息的步骤：检查警告；确定问题发生时执行的 SQL 语句；以原始数据形式检索结果并研究 MySQL Connector/Python 源代码；以及在纯 Python 和 C 扩展实现之间切换。MySQL 服务器日志在故障排除情况下也非常有用。

MySQL Shell 和第三方 Python IDE 可以是调试 MySQL Connector/Python 程序的有用工具。MySQL Shell 允许您交互式地尝试代码，并在 Python 和 SQL 模式之间切换。它在使用内置于 MySQL Shell 的 X DevAPI 时特别有用。IDE 提供了更复杂的调试工具，例如检测异常并显示发生异常的源代码，即使异常发生在外部模块内部。IDE 还支持断点和变量检查等功能，这在调试程序时非常宝贵。

本章的最后部分介绍了可能遇到的几个问题示例。这些示例包括数据问题、编码问题和锁问题。

至此，本书的最后一章结束。希望您觉得 MySQL Connector/Python 世界的旅程很有趣，并且您已准备好将其用于您的工作。祝编码愉快。

### 索引

### A

API C 扩展 API Connector/Python API X DevAPI 审计日志

### B

二进制日志 `log_bin` `mysqlbinlog` `skip_log_bin` `sql_log_bin` 缓冲结果

### C

C 扩展 `_mysql_connector` `mysql.connector.connect()` 链式操作 字符集 代码示例 排序规则 集合对象方法 `add()` `add_or_replace_one()` `count()` `create_index()` `drop_index()` `exists_in_database()` `find()` `get_connection()` `get_name()` `get_schema()` `modify()` `remove()` `remove_one()` `replace_one()` 属性 `name` `schema` 配置文件 连接 创建示例 选项 连接对象方法 `close()` `cmd_change_user()` `cmd_init_db()` `cmd_query()` `cmd_query_iter()` `cmd_reset_connection()` `cmd_statistics()` `commit()` `cursor()` `get_row()` `get_rows()` `get_server_info()` `get_server_version()` `is_connected()` `ping()` `reset_session()` `rollback()` `set_charset_collation()` `start_transaction()` 属性 `autocommit` `can_consume_results` `charset` `collation` `connection_id` `database` `get_warnings` `in_transaction` `python_charset` `raise_on_warnings` `server_host` `server_port` `sql_mode` `time_zone` `unix_socket` `unread_result` `user` 连接选项 `allow_local_infile` `auth_plugin` `autocommit` `buffered` `can_consume` `charset` `client_flags` `collation` `compress` `connection_timeout` `consume_results` `converter_class` `database` `failover` `force_ipv6` `get_warnings` `host` `password` `pool_name` `pool_reset_session` `pool_size` `port` `raise_on_warnings` `raw` `sql_mode` `ssl_ca` `ssl_cert` `ssl_key` `ssl_verify_cert` `time_zone` `unix_socket` `use_pure` `user` `use_unicode` 连接池 创建 `mysql.connector.connect()` `pooling.MySQLConnectionPool()` 执行查询 重新配置连接 CRUD 参数 条件 文档 ID 字段 CSV 文件 应用端示例 加载 服务端 游标类 `MySQLCursor` `MySQLCursorBuffered` `MySQLCursorBufferedDict` `MySQLCursorBufferedNamedTuple` `MySQLCursorBufferedRaw` `MySQLCursorDict` `MySQLCursorNamedTuple` `MySQLCursorPrepared` `MySQLCursorRaw` 实例化 方法 `callproc()` `close()` `execute()` `executemany()` `fetchall()` `fetchmany()` `fetchone()` `fetchwarnings()` `stored_results()` 属性 `column_names` `description` `lastrowid` `rowcount` `statement` `with_rows` 自定义异常 `custom_error_exception()`

### D

死锁 下载 MySQL Connector/Python MySQL 安装程序

### E

版本 社区版 企业版 错误代码，*参见* 错误编号 错误消息 连接已中止 在 5 次尝试后无法重新连接到 MySQL 无法连接到 MySQL 服务器 游标不适用于给定条件 列数据过长 尝试获取锁时发现死锁；请尝试重新启动事务 添加连接失败；队列已满 获取连接失败；连接池已耗尽 无效的 utf8mb4 字符串 未找到删除条件 未找到修改条件 未找到移除条件 未找到更新条件 未选择数据库 列的值超出范围 语法错误 发现未读取的结果 不支持的参数 此 MySQL 版本不允许使用所执行的命令 ‘utf-8’ 编解码器无法解码位置 7 的字节 0xfc：无效起始字节 错误编号 异常 `AttributeError` 自定义（*参见* 自定义异常） `DatabaseError` `DataError` `error` `IntegrityError` `InterfaceError` `InternalError` `NotSupportedError` `OperationalError` `PoolError` `ProgrammingError` `ValueError` 警告 扩展插入

### F

故障转移 故障转移编码 配置示例 `FieldFlag`，*参见* `mysql.connector` `FieldType`，*参见* `mysql.connector`

### G, H

通用查询日志 `general_log` `general_log_file`

### I

IDE，*参见* 集成开发环境 (IDE) 安装 MySQL 安装程序 MySQL Yum 仓库 `pip` 集成开发环境 (IDE)

### J, K

`JSON_MERGE_PATCH()` JSON 路径 `JSON_SEARCH()`

### L

锁定

### M

模块 `mysql.connector` `mysqlx` `mysql.connector` `connect()` `FieldFlag` `FieldType` `get_info()` `MySQLConverter` `row_to_python()` 结果 属性 `affected_rows` `eof` `insert_id` MySQL 文档存储 MySQL 错误日志 `log_error` `log_error_verbosity` MySQL 安装程序 MySQL 服务器 配置 安装 用户 world 示例数据库 MySQL Shell `mysqlx` 方法 `get_session()` URI `mysqlx_port`

### N, O

NoSQL

### P, Q

参数化 性能模式 `events_statements_history_long` `setup_consumers` `threads` `pooling.MySQLConnectionPool` 构造函数 方法 `add_connection()` `get_connection()` `set_config()` 属性 `pool_name` `pooling.PooledMySQLConnection` 方法 `close()` `config()` 预处理语句 PyCharm PyPa，*参见* Python 打包管理局 (PyPa) PyPi，*参见* Python 包索引 (PyPi) Python 包索引 (PyPi) Python 打包管理局 (PyPa)

### R

`result.DocResult` 方法 `fetch_all()` `fetch_one()` `get_warnings()` `get_warnings_count()` 属性 `count` `result.Result` 方法 `get_affected_items_count()` `get_autoincrement_value()` `get_generated_ids()` `get_warnings()` `get_warnings_count()` `result.RowResult` 方法 `fetch_all()` `fetch_one()` `get_warnings()` `get_warnings_count()` `get_columns()` 属性 `count` `result.SqlResult` 方法 `fetch_all()` `fetch_one()` `get_autoincrement_value()` `get_columns()` `get_warnings()` `get_warnings_count()` `has_data()` `index_of()` `next_result()` 属性 `columns` `count`

### S


### 模式对象

#### 方法
`create_collection()` `drop_collection()` `exists_in_database()` `get_collection()` `get_collection_as_table()` `get_collections()` `get_connection()` `get_name()` `get_schema()` `get_session()` `get_table()` `get_tables()` `get_view()`

#### 属性
`name` `schema`

### 会话

#### 会话对象

##### 方法
`commit()` `create_schema()` `drop_schema()` `get_connection()` `get_default_schema()` `get_schema()` `get_schemas()` `is_open()` `release_savepoint()` `rollback()` `rollback_to()` `set_savepoint()` `sql()` `start_transaction()`

##### 会话选项
`auth` `host` `password` `port` `routers` `schema` `socket` `ssl-ca` `ssl-cert` `ssl-crl` `ssl-key` `ssl-mode` `use_pure` `user`

#### `SHOW WARNINGS`

#### 慢查询日志
`log_queries_not_using_indexes` `log_slow_admin_statements` `long_query_time` `min_examined_row_limit` `slow_query_log` `slow_query_log_file`

#### 空间参考系统标识符 (SRID)

#### SQL 注入
`sql_notes`

#### SQL 状态

#### SRID
*参见* 空间参考系统标识符 (SRID)

### `statement.AddStatement`

#### 方法
`add()` `execute()` `get_values()` `is_doc_based()` `is_upsert()`

### `statement.DeleteStatement`

#### 方法
`bind()` `get_binding_map()` `get_bindings()` `get_grouping()` `get_having()` `get_limit_offset()` `get_limit_row_count()` `get_projection_expr()` `get_sort_expr()` `get_where_expr()` `is_doc_based()` `limit()` `order_by()` `sort()` `where()`

### `statement.FindStatement`

#### 方法
`bind()` `execute()` `fields()` `get_binding_map()` `get_bindings()` `get_grouping()` `get_having()` `get_limit_offset()` `get_limit_row_count()` `get_projection_expr()` `get_sort_expr()` `get_where_expr()` `group_by()` `having()` `is_doc_based()` `is_lock_exclusive()` `is_lock_shared()` `limit()` `lock_exclusive()` `lock_shared()` `offset()` `sort()`

### `statement.InsertStatement`

#### 方法
`execute()` `get_values()` `is_doc_based()` `values()`

#### 属性
`schema` `target`

### `statement.ModifyStatement`

#### 方法
`array_append()` `array_insert()` `bind()` `execute()` `get_binding_map()` `get_bindings()` `get_grouping()` `get_having()` `get_limit_offset()` `get_limit_row_count()` `get_projection_expr()` `get_sort_expr()` `get_update_ops()` `get_where_expr()` `is_doc_based()` `limit()` `patch()` `set()` `sort()` `unset()`

### `statement.RemoveStatement`

#### 方法
`bind()` `get_binding_map()` `get_bindings()` `get_grouping()` `get_having()` `get_limit_offset()` `get_limit_row_count()` `get_projection_expr()` `get_sort_expr()` `get_where_expr()` `is_doc_based()` `limit()` `sort()`

### `statement.SelectStatement`

#### 方法
`bind()` `execute()` `get_binding_map()` `get_bindings()` `get_grouping()` `get_having()` `get_limit_offset()` `get_limit_row_count()` `get_projection_expr()` `get_sort_expr()` `get_sql()` `get_where_expr()` `group_by()` `having()` `is_doc_based()` `is_lock_exclusive()` `is_lock_shared()` `limit()` `lock_exclusive()` `lock_shared()` `offset()` `order_by()` `where()`

### `statement.SqlStatement`

#### 方法
`execute()` `is_doc_based()`

### `statement.UpdateStatement`

#### 方法
`bind()` `get_binding_map()` `get_bindings()` `get_grouping()` `get_having()` `get_limit_offset()` `get_limit_row_count()` `get_projection_expr()` `get_sort_expr()` `get_update_ops()` `get_where_expr()` `is_doc_based()` `is_lock_exclusive()` `is_lock_shared()` `limit()` `order_by()` `set()` `sort()` `where()`

#### `ST_GeomFromGeoJSON()`

#### 存储过程

#### 严格模式
`innodb_strict_mode` `STRICT_TRANS_TABLES`

#### SQL 模式

### T

#### 表对象方法
`count()` `delete()` `exists_in_database()` `get_connection()` `get_name()` `get_schema()` `insert()` `is_view()` `select()` `update()`

#### 属性
`name` `schema`

#### 时区
`CONVERT_TZ()`

#### 数据类型
`datetime` `timestamp`

#### 事务
`autocommit` `consistent snapshot` `isolation level` `read-only`

#### 保存点

### U

#### 用户输入

### V, W

#### 版本

### X, Y, Z

#### X 插件

#### X 协议
