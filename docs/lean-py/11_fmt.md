# 十一、数据库

每个应用都使用某种形式的（持久）存储。我们已经看过纯文本文件了。在这一章中，我们考虑 Python 程序如何访问和使用数据库，尤其是关系数据库。

Python 提供了访问所有流行数据库的标准函数。有许多开源和商业数据库产品，每个都有自己的适配器，允许 Python 连接和使用其中保存的数据。出于我们的目的，我们使用 SQLite 数据库，因为它不需要安装其他软件。

## 数据库

SQLite 是一个非常轻量级的无服务器工具。核心 Python 产品包括 SQLite 适配器，允许我们演示最重要的数据库特性。SQLite 的行为方式与大型系统相同，但是管理开销很低（接近于零）。这样做的结果是 SQLite 可以用于开发或原型制作，以后可以迁移到更复杂的数据库。出于我们的目的，SQLite 提供了我们需要的所有特性。

### 数据库功能

这些是我们将使用的关键 SQLite 数据库函数：

```py
# open (or create) a database file and return
# the connection
conn = sqlite3.connect(filename)

# executes a SQL statement
conn.executescript(sql)

# return a cursor
cursor = conn.cursor()

# execute the SQL query that returns rows of data
cursor.execute(sql)

# returns the data as a list of rows
rows = cursor.fetchall()
```

## 将数据连接并加载到 SQLite 中

下面是一个示例程序，它创建一个新的数据库，一个单独的表，插入一些数据，执行一个查询，并尝试插入一个重复的行（`dbcreate.py`）。

```py
import os
import sqlite3

db_filename='mydatabase.db'
#
#   if DB exists - delete it
#
exists = os.path.exists(db_filename)
if exists:
    os.unlink(db_filename)
#
#   connect to DB (create it if it doesn't exist)
#
conn = sqlite3.connect(db_filename)
#
#   create a table
#
schema="""create table person (
    id integer primary key autoincrement not null,
    name text not null,
    dob  date,
    nationality text,
    gender text)
"""
conn.executescript(schema)
#
# create some data
#
people="""insert into person (name, dob,nationality,gender)
values ('Fred Bloggs', '1965-12-25','British','Male');
insert into person (name, dob,nationality,gender)
values ('Santa Claus', '968-01-01','Lap','Male');
insert into person (name, dob,nationality,gender)
values ('Tooth Fairy', '1931-03-31','American','Female');
"""
conn.executescript(people)
#
#   execute a query
#
cursor = conn.cursor()
cursor.execute("select id, name, dob,nationality,gender from person")
for row in cursor.fetchall():
    id, name, dob,nationality,gender = row
    print("%3d %15s %12s %10s %6s" % (id, name, dob,nationality,gender))
#
#   attempt to insert a person with no name
#
try:
    dupe="insert into person (id, dob,nationality,gender) \
    values (1,'1931-03-31','American','Female');"
    conn.executescript(dupe)
except Exception as e:
    print('Cannot insert record',e.__class__.__name__)
```

*   第 1 行和第 2 行导入了我们需要的模块。

*   第 4 行到第 10 行删除一个旧的数据库文件（注意不要将在这个程序中创建的数据库用于任何有用的用途！）。

*   第 14 行创建数据库文件。

*   在第 18 到 25 行，模式是一组命令（一个 SQL 脚本），它将创建一个新表。

*   第 26 行执行 SQL 脚本来创建新表。

*   在第 29 到 36 行中，定义了一个新的脚本，其中包含在新表中插入三条记录的 SQL 命令。

*   第 37 行执行脚本。

*   在第 40 到 44 行，要执行一个查询，您需要创建一个游标，然后使用该游标执行查询。这将建立查询内容，但不会获取数据。`cursor.fetchall()`提供了一个可迭代的行列表，这些行被分配给命名变量，然后打印出来。

*   第 48 行到第 53 行建立了一个行的插入，`try…except`子句捕获插入中的错误。`insert` SQL 故意省略了 `name` 字段来触发异常。

这个程序的输出显示为 hee。

```py
D:\LeanPython\programs>python dbcreate.py
  1     Fred Bloggs   1965-12-25    British   Male
  2     Santa Claus    968-01-01        Lap   Male
  3     Tooth Fairy   1931-03-31   American Female
Cannot insert record IntegrityError
```

第 52 行的 `insert` 语句导致的异常被触发，因为没有提供 `name` 字段（并且必须不为 null）。

在下面的清单（`dbupdate.py`）中，我们向程序传递两个参数，并在 SQL `update` 命令中使用它们来更改一个人的国籍。

```py
import sqlite3
import sys
#
#   arguments from command line
#   use: python dbupdate.py   1  Chinese
#
db_filename = 'mydatabase.db'
inid = sys.argv[1]
innat = sys.argv[2]
#
#   execute update using command-line arguments
#
conn = sqlite3.connect(db_filename)
cursor = conn.cursor()
query = "update person set nationality = :nat where id = :id"
cursor.execute(query, {'id':inid, 'nat':innat})
#
#   list the persons to see changes
#    
cursor.execute("select id, name, dob,nationality,gender from person")
for row in cursor.fetchall():
      id, name, dob,nationality,gender = row
      print("%3d %15s %12s %10s %6s" % (id, name, dob,nationality,gender))
```

*   第 8 行和第 9 行从命令行获取数据:`inid` 和 `innat`。

*   第 13 行到第 16 行完成了大部分工作。第 13 和 14 行设置了光标。第 15 行和以前一样是 SQL，但是用于 SQL 中的字段(`id` 和 `nat`)的值是使用冒号符号(`:id` 和 `:nat`)参数化的。第 16 行执行查询，并使用字典作为调用`{'id':inid, 'nat':innat}`的第二个参数来提供参数的实际值。

这里显示了输出。

```py
D:\LeanPython\programs>python dbupdate.py 1 Chinese
  1     Fred Bloggs   1965-12-25    Chinese   Male
  2     Santa Claus    968-01-01        Lap   Male
  3     Tooth Fairy   1931-03-31   American Female
```

冒号符号和字典可用于参数化任何 SQL 调用。

# 脚注

本章假定您了解关系数据库模型和简单结构化查询语言(`SQL`)命令。