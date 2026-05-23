# 13. 数据库支持

使用简单的纯文本文件可以让你走得很远。是的，它们*可以*让你走得很远，但到了某个时候，你可能需要一些额外的功能。你可能想要一些自动序列化，你可以转向`shelve`（见第 10 章）和`pickle`（`shelve`的近亲）。但你可能想要的功能甚至超出了这些。例如，你可能希望自动支持对数据的并发访问，也就是说，允许多个用户读取和写入基于磁盘的数据，而不会导致任何损坏的文件等问题。或者你可能希望能够同时使用多个数据字段或属性执行复杂的搜索，而不是`shelve`的简单单键查找。有大量的解决方案可供选择，但如果你希望它能够扩展到大量数据，并且希望解决方案容易被其他程序员理解，选择一种相对标准的*数据库*形式可能是个好主意。

本章讨论了 Python 数据库 API，这是一种连接 SQL 数据库的标准方式，并演示了如何使用此 API 执行一些基本的 SQL。最后一节还讨论了一些替代数据库技术。

我不会给你提供关系数据库或 SQL 语言的教程。大多数数据库（如 PostgreSQL 或 MySQL，或本章中使用的 SQLite）的文档应该涵盖你需要知道的内容。如果你之前没有使用过关系数据库，你可能想查看[`www.sqlcourse.com`](http://www.sqlcourse.com)（或者只需在网上搜索该主题）或 Clare Churcher 的《Beginning SQL Queries》，第 2 版（Apress，2016 年）。

本章所使用的简单数据库（SQLite）当然不是唯一的选择——远远不是。有几个流行的商业选择（如 Oracle 或 Microsoft SQL Server），以及一些坚实且广泛使用的开源数据库（如 MySQL、PostgreSQL 和 Firebird）。要查看 Python 包支持的数据库列表，请查看[`https://wiki.python.org/moin/DatabaseInterfaces`](https://wiki.python.org/moin/DatabaseInterfaces)。当然，关系型（SQL）数据库并不是唯一的选择。还有对象数据库，如 Zope 对象数据库（ZODB，[`http://zodb.org`](http://zodb.org)），紧凑的基于表的数据库，如 Metakit ([`http://equi4.com/metakit`](http://equi4.com/metakit))，甚至更简单的*键值*数据库，如 UNIX DBM ([`https://docs.python.org/3/library/dbm.xhtml`](https://docs.python.org/3/library/dbm.xhtml))。还有各种越来越受欢迎的*NoSQL 数据库*，如 MongoDB ([`http://mongodb.com`](http://mongodb.com))、Cassandra ([`http://cassandra.apache.org`](http://cassandra.apache.org))和 Redis ([`http://redis.io`](http://redis.io))，所有这些都可以从 Python 访问。

虽然本章重点介绍相对低级的数据库交互，但你也可以找到几个高级库来帮助你抽象掉一些繁琐的工作（例如，查看[`http://sqlalchemy.org`](http://sqlalchemy.org)或[`http://sqlobject.org`](http://sqlobject.org)，或在网上搜索其他所谓的 Python 对象关系映射器）。

## Python 数据库 API

正如我提到的，你可以选择各种 SQL 数据库，其中许多在 Python 中都有相应的客户端模块（一些数据库甚至有几个）。所有数据库的基本功能都是相同的，所以编写用于其中之一的应用程序可能很容易——理论上——可以与另一个一起使用。在不同提供相同功能（或多或少）的模块之间切换的问题通常是它们的接口（API）不同。为了解决 Python 中数据库模块的这个问题，已经达成了一项标准数据库 API（DB API）。API 的当前版本（2.0）在 PEP 249 中定义，即 Python 数据库 API 规范 v2.0（可在[`http://python.org/peps/pep-0249.xhtml`](http://python.org/peps/pep-0249.xhtml)找到）。

本节为您提供了基础知识概述。我不会涵盖 API 的可选部分，因为它们并不适用于所有数据库。你可以在提到的 PEP 中找到更多信息，或在官方 Python Wiki 中的数据库编程指南中找到更多信息（可在[`http://wiki.python.org/moin/DatabaseProgramming`](http://wiki.python.org/moin/DatabaseProgramming)找到）。如果你对 API 的所有细节不感兴趣，你可以跳过这一节。

### 全局变量

任何符合 DB API（即符合 2.0 版本的 DB API）的数据库模块都必须有三个全局变量，这些变量描述了模块的特有属性。这样做的原因是 API 被设计得非常灵活，并且能够在不进行太多包装的情况下与几种不同的底层机制一起工作。如果你想让你的程序与多个不同的数据库一起工作，这可能会很麻烦，因为你需要覆盖许多不同的可能性。在许多情况下，更现实的行动方案是简单地检查这些变量，看看给定的数据库模块是否适合你的程序。如果不适合，你可以简单地退出并显示适当的错误消息，例如，或者引发一些异常。全局变量总结在表 13-1 中。

表 13-1

Python DB API 的模块属性

| 变量名称 | 用途 |
| --- | --- |
| `apilevel` | 正在使用的 Python DB API 版本 |
| `threadsafety` | 模块的线程安全性 |
| `paramstyle` | SQL 查询中使用的参数样式 |

API 级别（`apilevel`）是一个简单的字符串常量，给出正在使用的 API 版本。根据 DB API 2.0 版本，它可以是`'1.0'`或`'2.0'`的值。如果变量不存在，则模块不是 2.0 兼容的，你应该（根据 API）假设正在使用 DB API 1.0。也许编写代码允许这里有不同的值（谁知道 DB API 3.0 何时会出来？）。

线程安全性级别（`threadsafety`）是一个从 0 到 3 的整数。0 表示线程根本不能共享模块，3 表示模块是完全线程安全的。1 表示线程可以共享模块本身但不能共享连接（见本章后面的“连接和游标”），2 表示线程可以共享模块和连接但不能共享游标。如果你不使用线程（你大多数时候可能不会），你根本不必担心这个变量。

参数样式（`paramstyle`）指示在执行数据库执行多个类似查询时如何将参数拼接到 SQL 查询中。`'format'`值表示标准字符串格式化（使用基本格式代码），所以你可以在需要拼接参数的地方插入`%s`，例如。`'pyformat'`值表示扩展格式代码，如旧式字典拼接中使用的格式代码，例如`%(foo)s`。除了这些 Python 样式之外，还有三种编写拼接字段的方式：`'qmark'`表示使用问号，`'numeric'`表示形式为`:1`或`:2`的字段（其中数字是参数的编号），`'named'`表示形式为`:foobar`的字段，其中`foobar`是参数名称。如果参数样式看起来很复杂，不要担心。对于基本程序，你不需要它们，如果你需要了解特定数据库接口如何处理参数，相关的文档可能会解释它。

### 异常

API 定义了几个异常，以便实现细粒度的错误处理。然而，它们是按层次定义的，因此您也可以使用单个 `except` 块捕获几种类型的异常。（当然，如果您期望一切顺利，并且不介意在出现错误的情况下程序意外关闭，您可以完全忽略异常。）

表 13-2 展示了异常层次结构。这些异常应在给定的数据库模块中全局可用。有关这些异常的更深入描述，请参阅 API 规范（之前提到的 PEP）。

表 13-2

Python DB API 中指定的异常

| 异常 | 超类 | 描述 |
| --- | --- | --- |
| `StandardError` |  | 所有异常的通用超类 |
| `Warning` | `StandardError` | 如果发生非致命问题则引发 |
| `Error` | `StandardError` | 所有错误条件的通用超类 |
| `InterfaceError` | `Error` | 与接口相关，而非数据库相关的错误 |
| `DatabaseError` | `Error` | 与数据库相关的错误超类 |
| `DataError` | `DatabaseError` | 与数据相关的问题；例如，值超出范围 |
| `OperationalError` | `DatabaseError` | 数据库操作内部的错误 |
| `IntegrityError` | `DatabaseError` | 关系完整性受损；例如，键检查失败 |
| `InternalError` | `DatabaseError` | 数据库内部的错误；例如，无效的光标 |
| `ProgrammingError` | `DatabaseError` | 用户编程错误；例如，表未找到 |
| `NotSupportedError` | `DatabaseError` | 请求不支持的功能（例如，回滚） |

### 连接和游标

要使用底层数据库系统，您必须首先 *连接* 到它。为此，您使用名为 `connect` 的函数。它接受几个参数；确切的数量取决于数据库。API 将参数定义在表 13-3 中作为指南。它建议它们可以作为关键字参数使用，并且应遵循表中的顺序。所有参数都应为字符串。

表 13-3

connect 函数的常见参数

| 参数名称 | 描述 | 可选？ |
| --- | --- | --- |
| `dsn` | 数据源名称。具体含义取决于数据库。 | 否 |
| `user` | 用户名。 | 是 |
| `password` | 用户密码。 | 是 |
| `host` | 主机名。 | 是 |
| `database` | 数据库名。 | 是 |

您将在本章后面的“入门”部分以及第 26 章中看到使用 `connect` 函数的具体示例。

`connect` 函数返回一个连接对象。这代表您与数据库的当前会话。连接对象支持表 13-4 中所示的方法。

表 13-4

连接对象方法

| 方法名称 | 描述 |
| --- | --- |
| `close()` | 关闭连接。连接对象及其游标现在不可用。 |
| `commit()` | 提交挂起的交易，如果支持则执行；否则，不执行任何操作。 |
| `rollback()` | 回滚挂起的交易（可能不可用）。 |
| `cursor()` | 返回连接的游标对象。 |

`rollback` 方法可能不可用，因为并非所有数据库都支持事务。(*事务* 是一系列操作的序列。)如果存在，它将“撤销”任何未提交的交易。

`commit` 方法始终可用，但如果数据库不支持事务，则实际上不执行任何操作。如果您关闭连接并且仍有未提交的交易，它们将隐式回滚——但仅当数据库支持回滚时！因此，如果您不希望依赖于此，您应该在关闭连接之前始终提交。如果您提交，您可能不需要太担心关闭连接；当它被垃圾回收时，它会自动关闭。如果您想确保安全，那么调用 `close` 也不会花费您太多按键。

`cursor` 方法引出了另一个主题：游标对象。您使用游标执行 SQL 查询并检查结果。游标支持比连接更多的方法，并且可能在您的程序中更加突出。表 13-5 提供了游标方法的概述，表 13-6 提供了属性的概述。

表 13-6

游标对象属性

| 名称 | 描述 |
| --- | --- |
| `description` | 结果列描述的序列。只读。 |
| `rowcount` | 结果中的行数。只读。 |
| `arraysize` | `fetchmany` 中返回的行数。默认为 1。 |

表 13-5

游标对象方法

| 名称 | 描述 |
| --- | --- |
| `callproc(name[, params])` | 使用给定的名称和参数（可选）调用命名数据库过程。 |
| `close()` | 关闭游标。游标现在不可用。 |
| `execute(oper[, params])` | 执行 SQL 操作，可能带有参数。 |
| `executemany(oper, pseq)` | 对序列中的每个参数集执行 SQL 操作。 |
| `fetchone()` | 将查询结果集的下一行作为序列检索，或 `None`。 |
| `fetchmany([size])` | 检索查询结果集的几行。默认大小为 `arraysize`。 |
| `fetchall()` | 将所有（剩余）行作为序列的序列检索。 |
| `nextset()` | 跳到下一个可用的结果集（可选）。 |
| `setinputsizes(sizes)` | 用于预定义参数的内存区域。 |
| `setoutputsize(size[, col])` | 设置获取大数据值的缓冲区大小。 |

其中一些方法将在随后的文本中更详细地解释，而一些（如 `setinputsizes` 和 `setoutputsizes`）将不会讨论。有关更多详细信息，请参阅 PEP。

### 类型

为了与底层 SQL 数据库正确交互，这些数据库可能对插入到某些类型列中的值提出各种要求，DB API 定义了用于特殊类型和值的某些构造函数和常量（单例）。例如，如果您想向数据库添加日期，则应使用（例如）相应数据库连接模块的 `Date` 构造函数构建。这允许连接模块在幕后执行任何必要的转换。每个模块都必须实现表 13-7 中所示的构造函数和特殊值。某些模块可能不完全符合。例如，`sqlite3` 模块（将在下面讨论）不导出表 13-7 中的特殊值（`STRING` 通过 `ROWID`）。

表 13-7

DB API 构造函数和特殊值

| 名称 | 描述 |
| --- | --- |
| `Date(year, month, day)` | 创建一个包含日期值的对象 |
| `Time(hour, minute, second)` | 创建一个包含时间值的对象 |
| `Timestamp(y, mon, d, h, min, s)` | 创建一个包含时间戳值的对象 |
| `DateFromTicks(ticks)` | 从纪元以来的滴答创建一个包含日期值的对象 |
| `TimeFromTicks(ticks)` | 从滴答创建一个包含时间值的对象 |
| `TimestampFromTicks(ticks)` | 从滴答创建一个包含时间戳值的对象 |
| `Binary(string)` | 创建一个包含二进制字符串值的对象 |
| `STRING` | 描述基于字符串的列类型（例如 `CHAR`） |
| `BINARY` | 描述二进制列（例如 `LONG` 或 `RAW`） |
| `NUMBER` | 描述数字列 |
| `DATETIME` | 描述日期/时间列 |
| `ROWID` | 描述行 ID 列 |

## SQLite 和 PySQLite

如前所述，许多 SQL 数据库引擎可供选择，并对应有相应的 Python 模块。这些数据库引擎大多旨在作为服务器程序运行，甚至安装它们也需要管理员权限。为了降低使用 Python DB API 的门槛，我选择使用一个名为 SQLite 的小型数据库引擎，它不需要作为独立服务器运行，可以直接在本地文件上工作，而不是使用某种集中式数据库存储机制。

在最近的 Python 版本（从 2.5 版本开始）中，SQLite 的优势在于其包装器（PySQLite，以 `sqlite3` 模块的形式）包含在标准库中。除非你自己从源代码编译 Python，否则很可能数据库本身也包含在内。你可能只想尝试“入门”部分中的程序片段。如果它们能正常工作，你就不需要分别安装 PySQLite 和 SQLite。

注意

如果你不使用标准库版本的 PySQLite，你可能需要修改导入语句。有关更多信息，请参阅相关文档。

获取 PySQLite

如果你使用的是较旧的 Python 版本，在使用 SQLite 数据库之前，你需要安装 PySQLite。你可以从以下网址下载它：[`github.com/ghaering/pysqlite`](https://github.com/ghaering/pysqlite)。

对于具有包管理系统的 Linux 系统，你很可能可以直接从包管理器获取 PySQLite 和 SQLite。你也可以使用 Python 的包管理器 `pip`。你还可以获取 PySQLite 和 SQLite 的源代码包，并自行编译它们。

如果你使用的是较新的 Python 版本，你肯定会有 PySQLite。如果缺少任何东西，那将是数据库本身，SQLite（但同样，这也可能已经可用）。你可以从 SQLite 网页获取源代码，[`sqlite.org`](http://sqlite.org)。（确保你获取的是已经执行了自动代码生成的源代码包之一。）编译 SQLite 主要是一个遵循包含的 README 文件中的说明的问题。在随后的 PySQLite 编译过程中，你需要确保编译过程可以访问 SQLite 库和包含文件。如果你在某个标准位置安装了 SQLite，那么 PySQLite 分发中的设置脚本可能可以自己找到它。在这种情况下，你只需要执行以下命令：

```
python setup.py build
python setup.py install
```

你可以简单地使用后面的命令，该命令将自动执行构建。如果你收到大量的错误消息，那么很可能是安装脚本没有找到所需的文件。确保你知道包含文件和库的安装位置，并将它们明确地提供给安装脚本。假设我在名为 `/home/mlh/sqlite/current` 的目录中就地编译了 SQLite；那么头文件可以在 `/home/mlh/sqlite/current/src` 中找到，库在 `/home/mlh/sqlite/current/build/lib` 中。为了让安装过程使用这些路径，编辑设置脚本 `setup.py`。在这个文件中，你想要设置变量 `include_dirs` 和 `library_dirs`。

```
include_dirs = ['/home/mlh/sqlite/current/src']
library_dirs = ['/home/mlh/sqlite/current/build/lib']
```

在重新绑定这些变量后，前面描述的安装过程应该可以无错误地工作。

### 入门

你可以将 SQLite 作为名为 `sqlite3` 的模块导入（如果你使用的是 Python 标准库中的版本）。然后，你可以通过提供文件名（可以是文件的相对或绝对路径）直接连接到数据库文件——如果它不存在，将会创建该文件。

```
>>> import sqlite3
>>> conn = sqlite3.connect('somedatabase.db')
```

然后，你可以从这个连接获取一个游标。

```
>>> curs = conn.cursor()
```

然后，你可以使用这个游标执行 SQL 查询。一旦你完成，如果你做了任何更改，确保你提交它们，以便它们实际上被保存到文件中。

```
>>> conn.commit()
```

你可以（并且应该）在每次修改数据库时提交，而不仅仅是当你准备好关闭它时。当你准备好关闭它时，只需使用 `close` 方法。

```
>>> conn.close()
```

### 一个示例数据库应用程序

作为一个例子，我将演示如何构建一个小型营养数据库，基于美国农业部（USDA）农业研究服务（[`www.ars.usda.gov`](https://www.ars.usda.gov)）的数据。他们的链接会移动一点，但你应该能够按照以下方式找到相关的数据集。在其网页上，找到通往数据库和数据集页面（应该可以从 *Research* 下拉菜单中找到），然后跟随链接到营养数据实验室。参见图 13-1 以供参考。

![](img/118156_4_En_13_Fig1_HTML.jpg)

美国农业部农业研究服务网站的屏幕截图显示了研究、媒体、关于 A R S 和与我们合作菜单。研究菜单被选中，其下拉选项数据库和数据集被突出显示。

图 13-1

如何从 USDA 主页访问数据库和数据集页面

在那个页面上，你应该找到一个进一步链接到 USDA 国家标准参考营养数据库，在那里你应该找到许多不同格式的纯文本（ASCII）数据文件，正如我们所喜欢的。遵循下载链接，并下载标题下 ASCII 链接引用的 zip 文件。现在你应该得到一个包含名为 `ABBREV.txt` 的文本文件和描述其内容的 PDF 文件的 zip 文件。如果你在查找这个特定文件时遇到困难，任何旧数据都行。只需修改源代码以适应即可。

`ABBREV.txt` 文件中的数据每行有一个数据记录，字段由菱形符号（`^`）分隔。数值字段直接包含数字，而文本字段在其字符串值两侧用波浪号（`~`）引号。以下是一个简化的示例行：

```
~07276~^~HORMEL SPAM ... PORK W/ HAM MINCED CND~^ ... ^~1 serving~^^~~⁰
```

将此类行解析为单个字段就像使用 `line.split('^')` 一样简单。如果一个字段以波浪号开头，你知道它是一个字符串，可以使用 `field.strip('~')` 来获取其内容。对于其他（数值）字段，`float(field)` 应该可以解决问题，当然，当字段为空时除外。以下几节开发的程序将把 ASCII 文件中的数据传输到你的 SQL 数据库中，并允许你对其执行一些（半）有趣的查询。

### 创建和填充表格

实际上创建数据库的表格并填充它们，编写一个完全独立的单次运行程序可能是最简单的解决方案。你可以运行这个程序一次，然后忘记它和原始数据源（`ABBREV.txt`文件），尽管保留它们可能是个好主意。

示例 13-1 中显示的程序创建了一个名为`food`的表格，包含一些合适的字段，读取`ABBREV.txt`文件，解析它（通过分割行并使用一个名为`convert`的实用函数转换单个字段），然后使用`curs.execute`调用中的 SQL `INSERT`语句将读取的文本字段值插入到数据库中。

注意

使用`curs.executemany`，提供从数据文件中提取的所有行的列表，本来是可能的。这在这个情况下可能会带来一点速度提升，但如果使用网络客户端/服务器 SQL 系统，可能会带来更显著的提升。

```
import sqlite3
def convert(value):
    if value.startswith('~'):
        return value.strip('~')
    if not value:
        value = '0'
    return float(value)
conn = sqlite3.connect('food.db')
curs = conn.cursor()
curs.execute('''
CREATE TABLE food (
id TEXT PRIMARY KEY,
desc    TEXT,
water   FLOAT,
kcal    FLOAT,
protein FLOAT,
fat     FLOAT,
ash     FLOAT,
carbs   FLOAT,
fiber   FLOAT,
sugar   FLOAT
)
''')
query = 'INSERT INTO food VALUES (?,?,?,?,?,?,?,?,?,?)'
field_count = 10
for line in open('ABBREV.txt'):
    fields = line.split('^')
    vals = [convert(f) for f in fields[:field_count]]
    curs.execute(query, vals)
conn.commit()
conn.close()
Listing 13-1
将数据导入数据库（importdata.py）
```

注意

在示例 13-1 中，我使用了“qmark”版本的`paramstyle`，即使用问号作为字段标记。如果你使用的是较旧的 PySQLite 版本，你可能需要使用`%`字符。

当你运行这个程序（`ABBREV.txt`文件位于同一目录下）时，它将创建一个名为`food.db`的新文件，包含数据库的所有数据。

我鼓励你尝试使用这个示例，使用其他输入，添加`print`语句等。

### 搜索和处理结果

使用数据库非常简单。再次，你创建一个连接并从该连接获取一个游标。使用`execute`方法执行 SQL 查询，并使用例如`fetchall`方法提取结果。示例 13-2 显示了一个小程序，它接受一个 SQL `SELECT`条件作为命令行参数，并以记录格式打印出返回的行。你可以使用以下命令行尝试它：

```
$ python food_query.py "kcal = 10 ORDER BY sugar"
```

当你运行这个程序时，你可能注意到一个问题。第一行，未加工的橙皮，似乎完全没有糖。这是因为该字段在数据文件中缺失。你可以改进导入脚本以检测此条件，并插入`None`而不是实际值，以表示缺失数据。然后你可以使用如下条件：

```
"kcal = 10 AND sugar ORDER BY sugar"
```

这要求返回的任何行中都必须有糖字段的实际数据。实际上，这种策略也适用于当前的数据库，因为此条件将丢弃糖含量为零的行。

你可能想尝试一个使用 ID 搜索特定食品项的条件，例如使用 Cocoa Pebbles 的`08323`。问题是 SQLite 以相当非标准的方式处理其值。实际上，内部所有值都是字符串，数据库和 Python API 之间进行了一些转换和检查。通常，这会正常工作，但这是一个你可能遇到麻烦的例子。如果你提供值`08323`，它将被解释为数字`8323`，然后转换为字符串`"8323"`——一个不存在的 ID。人们可能期望在这里得到一个错误消息，而不是这种令人惊讶且不太有帮助的行为，但如果你小心并首先使用字符串`"08323"`，你将没问题。

```
import sqlite3, sys
conn = sqlite3.connect('food.db')
curs = conn.cursor()
query = 'SELECT * FROM food WHERE ' + sys.argv[1]
print(query)
curs.execute(query)
names = [f[0] for f in curs.description]
for row in curs.fetchall():
    for pair in zip(names, row):
        print('{}: {}'.format(*pair))
    print()
Listing 13-2
食品数据库查询程序（food_query.py）
```

警告

此程序从用户那里获取输入并将其拼接到 SQL 查询中。只要用户是你，并且你没有输入任何奇怪的内容，这就可以了。但是，使用此类输入偷偷地插入恶意 SQL 代码来破坏数据库是破解计算机系统的一种常见方式，称为 SQL 注入。除非你了解自己在做什么，否则不要将数据库或任何其他东西暴露于原始用户输入。

### SQLAlchemy

SQLAlchemy 是一个用于简化与关系数据库交互的极其有用的 Python 库。它由两个主要部分组成：核心 SQL 和对象关系映射（ORM）。SQLAlchemy 的核心 SQL 提供了一种灵活且强大的方式来处理 SQL 语句。在实践中，这意味着你可以以更声明性的方式构建 SQL 查询，使你的代码更易于阅读和 Python 化。通过核心 SQL，你可以创建表格、执行查询以及管理数据库连接和事务。

然而，SQLAlchemy 最显著的特点是其 ORM 模块。该组件允许你直接将 Python 对象映射到数据库表格。换句话说，你不需要编写 SQL，而是使用 Python 对象与数据库交互。定义 Python 类来表示数据库表格，这些类的对象对应于表格行。ORM 处理查询、关系以及对象如何保存和从数据库中检索的复杂性。SQLAlchemy 还高效地管理数据库连接和会话。使用会话，它极大地简化了数据插入、更新和删除操作。

SQLAlchemy 的另一个优点是其对不同数据库方言的兼容性。你可以编写相同的 SQLAlchemy 代码，并使用各种关系数据库，如 PostgreSQL、MySQL 或 SQLite，而无需进行任何重大更改。此外，该库提供了一种数据库透明度。这意味着你的代码可以独立于底层数据库类型编写。这个特性在你想更改数据库类型而无需重写大量代码时特别有用。

## 使用 Docker 在容器中运行数据库

Docker 是一个平台，它使得管理和部署应用程序变得更加容易，其强大的功能之一就是能够在容器中运行数据库。这种方法在便携性、隔离性和易于管理方面提供了许多优势。实际上，一旦数据库被封装在容器中，它就可以在任何上下文中启动和使用，就像普通文件一样保存和复制，以便稍后在同一台 PC 或不同 PC 上重新启动。

这种方法有几个实际优势。首先，它通过消除在每个需要运行应用程序的系统上手动安装数据库的需要，简化了应用程序部署过程。此外，容器提供的隔离性确保数据库及其依赖项与系统其余部分保持分离，减少了潜在冲突并简化了版本管理。

Docker 还通过允许在单独的容器中创建多个数据库实例，使得扩展数据库驱动应用程序变得容易。这在资源需求动态变化的环境中特别有用。这样，你可以在系统中使用 PostgreSQL、MySQL 和 OracleDB 等数据库作为真正的服务器，通过网络访问，而无需担心安装、配置和卸载它们。只需下载包含所需数据库版本的容器，启动它，然后随时停止它；最后，将其删除或保存为简单文件。

要在您的系统上安装 Docker，只需从官方网站下载最新版本（[`https://docs.docker.com/get-docker/`](https://docs.docker.com/get-docker/)）。Docker 将作为服务启动，您将通过终端能够下载与所有所需数据库以及许多其他类型的服务器应用程序相关的容器（作为镜像），这些应用程序对在 Python 中开发项目的人来说很有用。图 13-2 显示了包含一些数据库的示例 Docker 应用程序。

![](img/118156_4_En_13_Fig2_HTML.png)

屏幕截图显示了 Docker 桌面，其中包含更新到最新版本、登录、查看容器、提供反馈和了解更多关于容器的选项。它列出了 Post g r e S Q L、p g Admin 4、My S Q L 和 Mongo D B 等容器，以及它们各自的相关详细信息，如镜像、状态、端口和启动时间。

图 13-2

运行一些数据库的 Docker 应用程序

### 使用 Docker 设置 PostgreSQL 数据库

在众多可用的数据库中，PostgreSQL 是一个不错的选择。PostgreSQL 是一个强大、免费且开源的关系型数据库管理系统（RDBMS）。它以其可靠性、可扩展性和符合 SQL 标准而闻名。它的一个重要特性是它根据开源许可证（PostgreSQL 许可证）分发，这允许开发者自由使用、修改和分发它。

从头开始安装 PostgreSQL 需要大量时间和资源，但您可以使用 Docker 下载其镜像。打开一个终端会话，并输入以下命令：

```
$ docker pull postgres:latest
```

一旦启动命令，将开始下载镜像组件，如图 13-3 所示。

![](img/118156_4_En_13_Fig3_HTML.jpg)

代码显示了从 Docker Hub 存储库中拉取带有标签 15 的 Postgre S Q L Docker 镜像的过程。进度指示了下载镜像每一层的状态。

图 13-3

在 Docker 中下载 PostgreSQL 数据库的镜像

如您所见，您正在安装数据库的 15 版本，尽管目前已经发布了 16 版本。（问题是后者在编写时与驱动程序和其他应用程序存在一些兼容性问题。）如果我们想下载最新版本，只需在容器名称后不写数字标签（`docker pull release:tag`）或明确写出`:latest`作为标签即可。

有关可用版本和启动和配置 PostgreSQL 数据库的 docker 命令的信息，请参阅[`https://hub.docker.com/_/postgres`](https://hub.docker.com/_/postgres)。

一旦容器镜像下载完成，我们需要在 Docker 中启动它。您可以通过在启动命令中添加额外的参数来以特定配置启动 PostgreSQL 容器的实例。对于我们将要查看的示例，您可以运行以下命令：

```
$ docker run --name postgres -e POSTGRES_USER=myusername -e POSTGRES_PASSWORD=mypassword -p 5432:5432 -v /data:/var/lib/postgresql/data -d postgres:latest
```

返回值是一个唯一数字，代表新启动的数据库实例。在 Docker 中，您将找到一个名为`postgres`的新数据库，它在 5432 端口上监听，您可以使用命令中指定的用户名和密码访问它，如图 13-4 所示。

![](img/118156_4_En_13_Fig4_HTML.png)

屏幕截图显示了名为 postgres 的 Docker 容器正在运行 postgres latest 镜像。它一分钟前启动，目前正在监听端口 5432。

图 13-4

PostgreSQL 容器在 Docker 上运行

现在，您已经在容器中启动了一个数据库实例，您可以使用一系列命令来找出如何访问它。要开始，请登录到容器的 bash shell。

```
$ docker exec -it postgres bash
```

立即，您将以 root 身份访问容器的文件系统。从这里，您可以访问安装的数据库及其配置文件。

```

# cd ./var/lib/postgresql/data
```

路径正是您在启动实例时指定的。在里面，您将找到所有数据库配置文件，如图 13-5 所示。实际上，您就像通过终端远程登录一样在工作。

![](img/118156_4_En_13_Fig5_HTML.png)

代码在运行 Postgre S Q L 的 Docker 容器中执行命令。它导航到目录并使用`is`命令列出其内容。输出显示了与 Postgre S Q L 相关的目录和文件，包括配置文件如 Postgre S Q L dot c o n f 和数据目录如 base 和 pg w a l。

图 13-5

使用 bash shell 访问容器文件系统

每个数据库，包括 PostgreSQL，都有自己的应用程序，允许您通过命令行来管理它。在这种情况下，您将使用`psql`。启动命令以使用新创建的用户访问本地数据库。

```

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

