# 4. PyQt 中的数据库处理

让我们继续探索使用最广泛的数据访问和管理工具之一——**结构化查询语言**（**SQL**）来处理数据的可能性。世界上大部分数据都收集并存储在云端或**服务器**上，这些计算机在**客户端**向服务器请求信息时存储并提供数据。

正如你在第 3 章中所见，数据可以使用各种工具进行可视化，例如图表和图形。表格和列表也是用于可视化和分析数据的常用工具。仅需几条命令，SQL 就能让你访问存储在**数据库**（结构化数据的集合）中的信息，并仅编辑你需要的数据。

当然，我们收集的数据并非孤立存在。数据之间存在关系，并且通常与其他信息相关联。从一家鞋店收集的数据可以存储在数据库中，以跟踪其当前库存、销售品牌、当前订购商品、客户信息等。SQL 允许你在**关系数据库**中管理这些关系，在关系数据库中，数据被组织成保留其他表之间联系的表格。

本章将向你展示如何：

*   使用 PyQt 的 `QtSql` 模块和类来创建和查询小型 SQL 数据库。

*   处理 JSON 格式的文件以读写数据文件。

*   利用 `argparse` 模块从命令行查询数据库。

*   使用模型和视图类构建用于管理 SQL 数据库的应用程序。

*   使用 `QSplashScreen` 类为你的 PyQt 应用程序添加启动画面。

下一节将向你介绍如何使用 PyQt 处理数据库。

## 在 PyQt 中使用 SQL

PyQt 使用 Qt 的模型/视图架构使得显示数据库中的信息相对简单。PyQt 拥有专门为处理 SQL 数据库而创建的数据模型类，具体取决于你的需求。例如，`QSqlQueryModel` 允许以只读格式轻松访问数据库，这意味着你只能通过对数据库执行**查询**来操作数据。`QSqlTableModel` 适用于处理与其他表没有关系的表中的数据。最后，`QSqlRelationalTableModel` 用于处理表之间存在关系的数据库。表模型中的数据也可以通过 PyQt 视图类进行编辑。

`QtSql` 模块中的其他类允许连接和操作数据库。使用 `QSqlDatabase` 类建立连接，并使用 `QSqlQuery` 与数据进行交互。还有其他类用于访问数据库中的特定项目或提供有关数据库错误的信息。

为了管理数据，你还需要选择一个**关系数据库管理系统**（**RDBMS**）。RDBMS 是一种用于基于关系模型创建和管理数据库的软件。常用的 RDBMS 软件包括 PostgreSQL、MySQL、SQLite 和开放数据库连接（ODBC）。这些 RDBMS 通常具有略有不同的用途和语法，但它们都依赖 SQL 作为与数据库交互的主要语言。

`QtSql` 模块具有与 RDBMS 相关的不同驱动程序插件，用于与数据库通信。当你安装 PyQt5 时，`QtSql` 和其他一些驱动程序（包括 SQLite 和 ODBC）已经预先构建好。截至 PyQt5 版本 5.15，由于 Qt 与各公司之间的许可安排，仅支持少数几个 SQL 后端。如果你想使用其他驱动程序，例如 MySQL，可以在 [`https://doc.qt.io/qt-5/sql-driver.html`](https://doc.qt.io/qt-5/sql-driver.html) 找到有关安装不同驱动程序的更多信息。另一种选择是，如果你要使用的驱动程序在当前版本的 PyQt5 中不受支持，则可以回退到以前的版本。

要找出你已经安装了哪些驱动程序，请在 shell 中打开你的 Python 3 环境并运行以下代码：

```python
>>> from PyQt5.QtSql import QSqlDatabase
>>> print(QSqlDatabase.drivers())
```

这将打印出你已安装的不同插件的列表。请注意，这并不一定意味着仅仅因为你拥有驱动程序，就可以立即使用它。你可能仍然需要构建该插件。请参考 Qt 文档以获取帮助。

在本章中，我们将使用 SQLite3（`QSQLITE` 驱动程序）。这样做有两个原因：首先，PyQt 中的 SQLite3 在 Mac、Windows 和 Linux 上均受支持。SQLite3 随 Python 和 PyQt5 一起提供，因此如果你只想让本章中的代码运行起来，应该不会出现任何复杂问题。其次，SQLite3 非常适合创建中小型应用程序，在这些应用程序中，你的数据库是一个单一文件，可以存储在本地，而不是远程服务器上。

当通过网络访问服务器上的数据库时，不同的客户端能够同时从同一数据库请求不同的信息。这是使用诸如 MySQL 之类的 RDBMS 的好处之一。如果你选择使用驱动程序，你还需要指定其他信息，例如服务器名称和数据库名称。以下代码说明了如何使用 PyQt 实现这一点：

```python
# 指定连接数据库所需的信息
server = 'localhost' # 127.0.0.1
database = 'DB_NAME'
user_name = 'josh'
password = 'safe_password'
```

使用 PyQt，我们可以使用用户指定的这些设置，并将它们传递给 `QSqlDatabase` 以连接到数据库：

```python
# 指定驱动程序类型，例如 QMYSQL、QSQLITE 或 QPSQL
database = QSqlDatabase.addDatabase("QODBC3")
database.setHostName(server)
database.setDatabaseName(database)
database.setUserName(user_name)
database.setPassword(password)
```

在第一个程序中，我们将了解如何使用 PyQt 中的 SQL 类创建数据库。

## 示例 4.1：创建数据库

在第一个示例中，我们将学习如何使用 PyQt 的 `QtSql` 模块来创建和查询一个小型 SQL 数据库。图 4-1 所示的示意图展示了数据表及其之间的关系。数据库中的信息以表格形式存储，其中行被称为**记录**，列被称为**字段**。字段存储诸如 `first_name`、`store_id` 或 `model_year` 等信息。

![../images/499411_1_En_4_Chapter/499411_1_En_4_Fig1_HTML.jpg](img/499411_1_En_4_Fig1_HTML.jpg)

图 4-1

FishingStores 数据库中的表、项目及关系

以下列出了构成 FishingStores 数据库的各表信息：

*   `customers` – 包含不同客户的信息，包括他们的名、姓、电话号码和电子邮件。

*   `stores` – 包含不同商店的信息。每条记录包含商店名称、电话号码和所在州。

*   `orders` – 包含在各商店下达的订单信息以及下单客户的信息。记录包含客户 ID、订单日期、订单状态以及销售发生的商店 ID。

*   `products` – 包含各商店销售的不同产品的信息。信息包括产品名称、型号年份和标价。

*   `order_products` – 包含订单中购买的商品。商品与订单 ID 和产品 ID 相关联。该表还包括订购的商品数量和标价。

在进入代码之前，我们先花点时间熟悉一些常见的 SQL 命令。

### SQL 命令简介

SQL 语句用于指示服务器对数据执行特定操作。在表中创建项目时，开发者可以使用 SQL 关键字指定其数据类型，例如 `INTEGER`、`DATE`、`TIME`、`CHAR` 和 `VARCHAR`，其中最后一个关键字用于创建可变长度的字符串。还有一些关键字用于创建和操作记录、执行数学计算、使用集合论比较数据，甚至删除表和记录。

让我们看几个用于操作数据库的查询语句示例，你将要在代码清单 4-1 中创建该数据库。首先，我们创建一个名为 `products` 的表，其中包含其唯一的 `product_id`：

```sql
CREATE TABLE products (
product_id INTEGER PRIMARY KEY AUTOINCREMENT UNIQUE NOT NULL)
```

外键由 `FOREIGN KEY` 指定，并且该键 `REFERENCES` 引用了哪个表。这里我们可以看到外键 `store_id` 如何引用另一个表 `stores` 中的 `store_name`：

```sql
FOREIGN KEY (store_id) REFERENCES stores (store_name))
```

`SELECT` 语句用于从数据库中选择数据。星号 `*` 表示希望查看表中的所有信息：

```sql
SELECT * FROM orders
```

你也可以 `SELECT` 特定的字段或记录：

```sql
SELECT first_name, last_name FROM customers WHERE customer_id > 20
```

`INSERT` 用于向表中添加新记录：

```
INSERT INTO products (product_name, model_year, list_price) VALUES ('Topwater Lure, 7 1/2"', 27.99, 2019)
```

要从表中删除记录，请使用`DELETE`。要删除整个表，可以使用`DROP`：

```
DROP TABLE IF EXISTS customers
```

SQL 命令通常后跟分号`;`。不过，我们不需要使用它们，因为查询命令会作为参数传递给 PyQt 函数。有关 SQLite3 中使用的关键字的完整列表，请查看[`www.sqlite.org/lang_keywords.html`](http://www.sqlite.org/lang_keywords.html)。

在代码清单 4-1 中，你将看到如何使用其中一些命令来创建数据库并向其中插入数据。

**注意**

在运行任何其他程序之前，请务必先运行代码清单 4-1 来创建数据库。

```python
# create_database.py
# 导入必要的模块
import sys, os
from PyQt5.QtCore import QCoreApplication
from PyQt5.QtSql import QSqlDatabase, QSqlQuery

# 取消注释以加载 PyQt 尝试加载的不同插件（本例中为 SQL 驱动程序）的所有相关信息。如果你想使用 SQLite 以外的插件并遇到错误，这会很有用。
#os.environ['QT_DEBUG_PLUGINS'] = "1"

class CreateDatabaseObjects():
    """选择 SQL 驱动程序并设置数据库表。"""
    # 创建与数据库的连接。如果 .sql 文件不存在，将创建一个新的 .sql 文件。
    database = QSqlDatabase.addDatabase("QSQLITE") # SQLite 版本 3
    database.setDatabaseName("databases/FishingStores.sql")
    if not database.open():
        print("无法打开数据源文件。")
        print("连接失败：", database.lastError().text())
        sys.exit(1) # 错误代码 1 - 表示打开文件时出错

    query = QSqlQuery()
    # 如果表已存在则删除（避免重复数据）
    query.exec_("DROP TABLE IF EXISTS customers")
    query.exec_("DROP TABLE IF EXISTS stores")
    query.exec_("DROP TABLE IF EXISTS orders")
    query.exec_("DROP TABLE IF EXISTS products")
    query.exec_("DROP TABLE IF EXISTS order_products")

    # 创建 customers 表
    query.exec_("""CREATE TABLE customers (
        customer_id INTEGER PRIMARY KEY AUTOINCREMENT UNIQUE NOT NULL,
        first_name VARCHAR (100) NOT NULL,
        last_name VARCHAR (100) NOT NULL,
        phone VARCHAR (25),
        email VARCHAR (255) NOT NULL)""")

    # 创建 stores 表
    query.exec_("""CREATE TABLE stores (
        store_id INTEGER PRIMARY KEY AUTOINCREMENT UNIQUE NOT NULL,
        store_name VARCHAR (100) NOT NULL,
        phone VARCHAR (25),
        state VARCHAR (5))""")

    # 创建 orders 表
    # order_status: Pending = 1, Processing = 2, Completed = 3, Rejected = 4
    query.exec_("""CREATE TABLE orders (
        order_id INTEGER PRIMARY KEY AUTOINCREMENT UNIQUE NOT NULL,
        customer_id INTEGER,
        order_date TEXT NOT NULL,
        order_status TINYINT NOT NULL,
        store_id INTEGER NOT NULL,
        FOREIGN KEY (customer_id) REFERENCES customers (customer_id),
        FOREIGN KEY (store_id) REFERENCES stores (store_name))""")

    # 创建 products 表
    query.exec_("""CREATE TABLE products (
        product_id INTEGER PRIMARY KEY AUTOINCREMENT UNIQUE NOT NULL,
        product_name VARCHAR (100) NOT NULL,
        model_year VARCHAR (100) NOT NULL,
        list_price DECIMAL (10, 2) NOT NULL)""")

    # 创建 order_products 表
    query.exec_("""CREATE TABLE order_products (
        order_id INTEGER,
        product_id INTEGER,
        quantity INTEGER NOT NULL,
        list_price DECIMAL (10, 2) NOT NULL,
        FOREIGN KEY (order_id) REFERENCES orders (order_id),
        FOREIGN KEY (product_id) REFERENCES products (product_name))""")

class InsertDataIntoTables():
    """创建数据并填充表。"""
    customers = [["James", "Smith", 'NULL'], ["Mary", "Johnson", 'NULL'],
                 ["John", "Williams", 'NULL'], ["Patricia", "Brown", '(716) 472-1234'],
                 ["Lijing", "Ye", 'NULL'], ["Andrea", "Cotman", 'NULL'],
                 ["Aaron", "Rountree", 'NULL'], ["Malik", "Ranger", 'NULL'],
                 ["Helen", "Rodriguez", 'NULL'], ["Linda", "Martinez", 'NULL'],
                 ["William", "Hernandez", '(757) 408-1121'], ["Elizabeth", "Lopez", '(804) 543-9876'],
                 ["David", "Gonzalez", 'NULL'], ["Barbara", "Wilson", 'NULL'],
                 ["Richard", "Anderson", 'NULL'], ["Susan", "Thomas", '(213) 854-7771'],
                 ["Joseph", "Taylor", '(609) 341-9801'], ["Jessica", "Moore", '(707) 121-0909'],
                 ["Thomas", "Jackson", 'NULL'], ["Sarah", "Martin", 'NULL'],
                 ["Ryan", "Lee", 'NULL'], ["Cynthia", "Perez", '(754) 908-5432'],
                 ["Jacob", "Thompson", '(763) 765-1023'], ["Kathleen", "White", 'NULL'],
                 ["Gary", "Harris", 'NULL'], ["Amy", "Sanchez", '(213) 198-4510'],
                 ["Nicholas", "Clark", 'NULL'], ["Shirley", "Ramirez", '(231) 480-1567'],
                 ["Eric", "Lewis", 'NULL'], ["Angela", "Miller", 'NULL']]

    stores = [['Boston Fish Supplies', '(617) 987-6543', 'MA'],
              ['Miami Fish Supplies', '(786) 123-4567', 'FL']]

    orders = [[2, '2020-01-04', 1, 1], [18, '2020-01-05', 2, 1], [30, '2020-01-08', 1, 2], [6, '2020-01-10', 3, 2],
              [21, '2020-01-11', 1, 2], [19, '2020-01-11', 3, 1], [27, '2020-01-12', 3, 1], [1, '2020-01-14', 2, 2],
              [5, '2020-01-15', 1, 2], [29, '2020-01-15', 2, 1], [28, '2020-01-16', 1, 2], [9, '2020-01-17', 1, 1],
              [26, '2020-01-17', 2, 2], [10, '2020-01-18', 3, 1], [3, '2020-01-18', 3, 2], [11, '2020-01-19', 4, 2],
              [14, '2020-01-20', 1, 1], [20, '2020-01-20', 2, 1], [8, '2020-01-20', 3, 1], [12, '2020-01-20', 2, 2],
              [15, '2020-01-21', 4, 1], [4, '2020-01-23', 1, 1], [22, '2020-01-24', 3, 2], [13, '2020-01-26', 2, 2],
              [7, '2020-01-26', 1, 2], [16, '2020-01-27', 3, 2], [17, '2020-01-29', 2, 1], [23, '2020-01-30', 3, 1],
              [24, '2020-02-01', 1, 2], [25, '2020-02-03',2, 2]]

    products = [['Orca Topwater Lure, 7 1/2"', 27.99, 2019], ['Feather Lure, 6"', 12.99, 2019],
                ['Sailure Fishing Lure, 5 1/2"', 24.99, 2020], ['Waxwing Saltwater Jig, 1/2 oz.', 13.99, 2020],
                ['7\'3" Bait-Stik Spinning Rod', 59.99, 2018], ['6\'6" Handcrafted Spinning Rod ', 119.95, 2019],
                ['7\' Lite Spinning Rod', 169.99, 2020], ['7\' Boat Spinning Rod', 79.99, 2020],
                ['6\'6" Conventional Rod', 69.99, 2020], ['165 qt. Maxcold Cooler', 129.99, 2018],
                ['120 qt. Premium Marine Cooler', 399.99, 2019], ['5.3 Lever Drag Casting Reel', 199.99, 2018],
                ['4.6 Lever Drag Casting Reel', 249.99, 2020], ['Offshore Tackle Bag', 159.99, 2017]]

    order_products = [[1, 2, 1, 24.99], [2, 14, 2, 159.99], [3, 11, 1, 399.99], [4, 1, 8, 27.99], [5, 1, 2, 12.99],
                      [6, 4, 4, 13.99], [7, 1, 1, 27.99], [8, 8, 2, 79.99], [9, 8, 1, 79.99], [10, 13, 1, 249.99],
                      [11, 1, 1, 27.99], [12, 11, 3, 399.99], [13, 12, 2, 199.99], [14, 7, 1, 169.99], [15, 3, 3, 24.99],
                      [16, 10, 1, 129.99], [17, 13, 1, 249.99], [18, 6, 2, 119.95], [19, 5, 1, 59.99], [20, 8, 1, 79.99],
                      [21, 6, 1, 119.95], [22, 5, 2, 59.99], [23, 14, 1, 159.99], [24, 2, 2, 12.99], [25, 1, 1, 27.99],
                      [26, 10, 1, 129.99], [27, 2, 3, 12.99], [28, 9, 1, 69.99], [29, 13, 1, 249.99], [30, 6, 1, 119.95]]

    # 创建 QSqlQuery 实例
    query = QSqlQuery()

    # 使用位置绑定将记录插入 customers 表
    query.prepare("INSERT INTO customers (first_name, last_name, phone, email) VALUES (?, ?, ?, ?)")
    # 将值添加到查询中，以便插入到 customers 表
    for i in range(len(customers)):
        first_name = customers[i][0]
        last_name = customers[i][1]
        phone = customers[i][2]
        email = (last_name).lower() + "." + (first_name).lower() + "@email.com"
        query.addBindValue(first_name)
        query.addBindValue(last_name)
        query.addBindValue(phone)
        query.addBindValue(email)
        query.exec_()

    # 使用位置绑定将记录插入 stores 表
    query.prepare("INSERT INTO stores (store_name, phone, state) VALUES (?, ?, ?)")
    # 将值添加到查询中，以便插入到 stores 表
    for i in range(len(stores)):
        store_name = stores[i][0]
        phone = stores[i][1]
        state = stores[i][2]
        query.addBindValue(store_name)
        query.addBindValue(phone)
        query.addBindValue(state)
        query.exec_()

    # 使用位置绑定将记录插入 orders 表
    query.prepare("INSERT INTO orders (customer_id, order_date, order_status, store_id) VALUES (?, ?, ?, ?)")
    # 将值添加到查询中，以便插入到 orders 表
    for i in range(len(orders)):
        customer_id = orders[i][0]
        order_date = orders[i][1]
        order_status = orders[i][2]
        store_id = orders[i][3]
        query.addBindValue(customer_id)
        query.addBindValue(order_date)
        query.addBindValue(order_status)
        query.addBindValue(store_id)
        query.exec_()

    # 使用位置绑定将记录插入 products 表
    query.prepare("INSERT INTO products (product_name, model_year, list_price) VALUES (?, ?, ?)")
    # 将值添加到查询中，以便插入到 products 表
    for i in range(len(products)):
        product_name = products[i][0]
        model_year = products[i][1]
        list_price = products[i][2]
        query.addBindValue(product_name)
        query.addBindValue(model_year)
        query.addBindValue(list_price)
        query.exec_()

    # 使用位置绑定将记录插入 order_products 表
    query.prepare("INSERT INTO order_products (order_id, product_id, quantity, list_price) VALUES (?, ?, ?, ?)")
    # 将值添加到查询中，以便插入到 order_products 表
    for i in range(len(order_products)):
        order_id = order_products[i][0]
        product_id = order_products[i][1]
        quantity = order_products[i][2]
        list_price = order_products[i][3]
        query.addBindValue(order_id)
        query.addBindValue(product_id)
        query.addBindValue(quantity)
        query.addBindValue(list_price)
        query.exec_()

    print("[INFO] 数据库已成功创建。")
    sys.exit(0) # 创建数据库后退出程序

if __name__ == "__main__":
    app = QCoreApplication(sys.argv)
    CreateDatabaseObjects()
    InsertDataIntoTables()
    sys.exit(app.exec_())
```

**清单 4-1**
创建本章使用的 `FishingStores` 数据库

本程序创建了 `FishingStores` 数据库，我们将在清单 4-2 和 4-3 中对该数据库进行可视化和操作。

### 说明

与本书之前的应用程序不同，用户运行该程序时不会出现图形用户界面。相反，我们使用 `QCoreApplication` 创建了一个可通过命令行运行的 PyQt 应用程序。执行程序后，命令行窗口将打印以下内容：

```
$ [INFO] Database successfully created.
```

首次运行此程序时，你将在 `databases/` 目录中创建 `FishingStores.sql` 文件。

提示

重新运行此脚本将重新创建数据库。如果你对数据进行了修改并希望重新开始，这将非常有用。

我们只需要从 `QtSql` 中导入两个类——用于创建数据库连接的 `QSqlDatabase` 和用于执行查询及操作 SQL 数据库的 `QSqlQuery`。该程序分为两个类：

*   `CreateDatabaseObjects` – 连接数据库，删除现有表，并创建新表。

*   `InsertDataIntoTables` – 填充各个表。

使用 PyQt SQL 类时，首先要做的必须是通过 `QSqlDatabase` 连接到数据库。对于 SQLite3，这仅意味着使用 `addDatabase()` 指定 `QSQLITE` 驱动程序，并使用 `setDatabaseName()` 指定数据库的文件名。在同一个应用程序中使用多个数据库是可行的。如果数据库文件尚不存在，则会被创建。必须调用 `open()` 函数来建立连接。

要开始执行清单 4-1 中的查询，请创建一个 `QSqlQuery` 实例：

```
query = QSqlQuery()
```

接下来，让我们使用 SQL 命令 `DROP` 来删除任何已存在的表。如果你正在重新运行 Python 脚本，这将非常有用。如果你不先删除表，那么新信息将追加到现有表中：

```
query.exec_("DROP TABLE IF EXISTS orders")
```

`exec_()` 函数用于执行 `query` 语句。

由于清单 4-1 中创建每个表的过程类似，我们仅讨论如何在以下代码段中设置 `orders` 表。使用 `CREATE TABLE orders` 来生成新表。`orders` 表中的每条记录都将通过 `AUTOINCREMENT` 和 `UNIQUE` 拥有唯一的 `order_id`。`orders` 表将包含订单 ID、购买产品的客户链接、购买日期、订单当前状态以及购买商店的 ID 等信息。使用 `FOREIGN KEY` 和 `REFERENCES`，你可以建立不同表之间的关系。所有数据库的连接关系如图 4-1 所示：

```
# Create orders table
query.exec_("""CREATE TABLE orders (
order_id INTEGER PRIMARY KEY AUTOINCREMENT UNIQUE NOT NULL,
customer_id INTEGER,
order_date TEXT NOT NULL,
order_status TINYINT NOT NULL,
store_id INTEGER NOT NULL,
FOREIGN KEY (customer_id) REFERENCES customers (customer_id),
FOREIGN KEY (store_id) REFERENCES stores (store_name))""")
```

由于我们知道 `store_id` 只会包含值 1 或 2，因此我们使用 `TINYINT` 来节省磁盘空间，因为它只占用 1 个字节，而 `INTEGERS` 占用 4 个字节。

现在我们可以开始向创建好的表中插入记录。清单 4-1 中的记录存储在一个用于填充表的 Python 列表中。例如，`orders` 表中的第一条记录如下所示：

```
orders = [[2, '2020-01-04', 1, 1], ...]
```

列表中的第一个值 `2` 对应 `customer_id`，`'2020-01-04'` 对应 `order_date`，`1` 对应 `order_status`，最后一个 `1` 对应 `store_id`。`orders` 列表中的其他项也以相同方式设置。`exec_()` 函数对于执行查询非常有用，例如检索表甚至向表中插入新记录。但是，如果你有一个大型数据库并且需要插入大量信息，你可以使用占位符 `?` 和 `prepare()` 函数。问号充当临时变量，允许你使用同一个 `query` 实例插入多条记录。让我们看看如何在清单 4-1 中将数据插入 `orders` 表：

```
# Positional binding to insert records into the orders table
query.prepare("INSERT INTO orders (customer_id, order_date, order_status, store_id) VALUES (?, ?, ?, ?)")
```

每个值（例如 `customer_id` 或 `store_id`）都对应一个占位符。清单 4-1 的以下代码段中未包含 `order_id`，因为使用了 `AUTOINCREMENT` 来更新其值：

```
# i refers to item at the ith index in the orders list
for i in range(len(orders)):
    customer_id = orders[i][0]
    order_date = orders[i][1]
    order_status = orders[i][2]
    store_id = orders[i][3]
    query.addBindValue(customer_id)
    query.addBindValue(order_date)
    query.addBindValue(order_status)
    query.addBindValue(store_id)
    query.exec_()
```

`prepare()` 函数准备好要执行的查询。接下来，我们需要遍历 `orders` 列表中的所有值，并使用 `addBindValue()` 将它们绑定到对应的占位符。在每次迭代结束时调用 `exec_()` 以将值插入 `orders` 表。

当然，你也可以使用 `exec_()` 向任何表添加单条记录：

```
query.exec_("INSERT INTO orders(customer_id, order_date, order_status, store_id) VALUES(12, '1990-04-20', 3, 1")
```

数据库构建完成后，你现在就可以使用 PyQt 的 SQL 类和 `QTableView` 小部件来可视化数据了。

## 示例 4.2：使用 `QTableView` 显示数据

表格、列表、图表和其他类型的可视化工具有助于人类可视化、组织、理解数据并从中发现意义。在下一个示例（见图 4-2）中，你将使用两个不同的 QtSql 模型（`QSqlQueryModel` 和 `QSqlTableModel`），通过 PyQt 的 `QTableView` 类来显示 SQL 数据库。

![../images/499411_1_En_4_Chapter/499411_1_En_4_Fig2_HTML.jpg](img/499411_1_En_4_Fig2_HTML.jpg)

图 4-2

`FishingStores` 数据库中的 `customers` 表

为了指定在清单 4-2 中要使用哪个模型类来处理数据，我们还将利用 Python 的 `argparse` 模块，通过命令行向应用程序传递参数。

# view_database.py

## 导入必要的模块

```python
import sys, argparse
from PyQt5.QtWidgets import (QApplication, QMainWindow, QTableView, QHeaderView, QMessageBox)
from PyQt5.QtSql import QSqlDatabase, QSqlQuery, QSqlQueryModel, QSqlTableModel
```

## 函数定义

```python
def parseCommandLine():
    """使用 argparse 解析命令行，以指定 SQL 数据模型及对数据库的查询。用户可在命令行中输入多个查询。"""
    parser = argparse.ArgumentParser()
    parser.add_argument("-d", "--data-model", type=str,
                        choices=['read-only', 'read-write'], default="read-only",
                        help="选择用于查看 SQL 数据的数据模型类型：\
                        read-only = QSqlQueryModel；read-write = QSqlTableModel")
    parser.add_argument("-q", "--query", type=str, default=["SELECT * FROM customers"],
                        nargs="*", help="在命令行中传入查询语句")
    args = vars(parser.parse_args())
    return args
```

## 类定义

```python
class DisplayDatabase(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口及其内容。"""
        self.setMinimumSize(1000, 500)
        self.setWindowTitle("示例 4.2 - 在 PyQt 表格中显示 SQL 数据")
        self.createConnection()
        self.setupTable(args["data_model"], args["query"])
        self.show()

    def createConnection(self):
        """建立与数据库的连接。检查所需的表是否存在。"""
        self.database = QSqlDatabase.addDatabase("QSQLITE")
        self.database.setDatabaseName("databases/FishingStores.sql")
        if not self.database.open():
            print("无法打开数据源文件。")
            print("连接失败：", self.database.lastError().text())
            sys.exit(1) # 错误代码 1 - 表示打开文件时出错
        # 检查我们想要使用的表是否存在于数据库中
        tables_needed = {'customers', 'stores', 'orders', 'products', 'order_products'}
        tables_not_found = tables_needed - set(self.database.tables())
        if tables_not_found:
            QMessageBox.critical(None, '错误',
                                 '数据库中缺少以下表：{}'.format(tables_not_found))
            sys.exit(1) # 错误代码 1 – 表示出错

    def setupTable(self, data_model, query_cmdline):
        """设置主窗口。使用的 SQL 模型基于 data_model；query_cmdline 参数是来自命令行的查询列表。"""
        if data_model == "read-write":
            # 创建模型实例
            self.model = QSqlTableModel()
            # 用数据填充模型。示例中使用 setQuery() 在表格视图中显示数据；通常你会使用 setTable() 来填充模型
            for qry in query_cmdline:
                query = QSqlQuery(qry)
                self.model.setQuery(query)
        elif data_model == "read-only":
            self.model = QSqlQueryModel()
            # 用数据填充模型
            for qry in query_cmdline:
                self.model.setQuery(qry)
        table_view = QTableView()
        table_view.setModel(self.model)
        table_view.hideColumn(0) # 如果你不想查看 id 值，这很有用
        table_view.horizontalHeader().setSectionResizeMode(QHeaderView.Stretch)
        self.setCentralWidget(table_view)
```

## 主程序入口

```python
if __name__ == "__main__":
    args = parseCommandLine() # 返回任何命令行参数
    app = QApplication(sys.argv)
    window = DisplayDatabase()
    sys.exit(app.exec_())
```

清单 4-2

使用不同 `QtSql` 模型类和命令行与 `FishingStores` 数据库交互的代码

在清单 4-1 中创建的数据库可以使用不同的 `PyQt` 模型类和表格视图对象进行查看。图 4-2 展示了这样一个示例。

### 说明

除了创建 `QTableView` 对象、使用 `QHeaderView` 和 SQL 类修改其表头所需的 `QtWidgets` 之外，我们还需要导入 Python 模块 `argparse`。

在本项目中，`argparse` 将允许用户在命令行中传递参数，用于选择 SQL 数据模型（`QSqlTableModel` 或 `QSqlQueryModel`），以及管理数据和一条或多条查询语句。

首先，让我们创建 `parser` 实例来解析命令行。`add_argument()` 方法用于向解析器填充有关要传递参数的信息。`parse_args()` 函数返回一个包含两个属性的对象：`--data-model` 和 `--query`。用户能够传递多个 `query` 参数，我们很快就会看到这一点。

`DisplayDatabase` 类创建了用于设置 GUI 主窗口的参数和函数。`createConnection()` 用于建立并测试与数据库的连接，类似于清单 4-1。不过，这次我们已经知道要检查的数据库内容。同时，我们还要确保想要交互的表确实存在。如果请求的表不存在，则会弹出一个 `QMessageBox.critical()` 对话框，告知我们缺少该表。然后程序将使用 `sys.exit(1)` 退出。

如果没有发生错误，我们就可以在 `setupTable()` 中使用清单 4-2 中的以下代码开始设置数据模型和表格视图实例：

```python
self.setupTable(args["data_model"], args["query"])
```

`setupTable()` 中的两个参数对应于使用 `argparse` 传递的 `--data-model` 和 `--query` 参数。如果两个参数都未指定，则将传递默认模型参数。命令如下所示，结果如图 4-2 所示：

```bash
$ python3 view_database.py
```

否则，用户可以指定数据模型的类型和任意数量的查询。请确保 `--query` 中的最后一条语句是 `SELECT` 语句。否则，表格中将不会显示任何数据。以下代码行展示了示例命令，供你尝试并在 GUI 窗口中查看结果。当然，你也应该尝试自己的命令。

以下命令选择 `read-write` 的 `QSqlTableModel`，创建一条新的 `stores` 记录，并显示 `stores` 表。结果如图 4-3 所示。另外，请注意每个查询都是一个用 `""` 括起来的字符串，并且每个查询之间有一个空格。

![../images/499411_1_En_4_Chapter/499411_1_En_4_Fig3_HTML.jpg](img/499411_1_En_4_Fig3_HTML.jpg)

图 4-3

添加了新记录的 `stores` 表。使用 `QSqlTableModel`，还可以在表格中编辑数据，如图所示

```bash
$ python3 view_database.py --data-model read-write --query "INSERT INTO stores (store_name, phone, state) VALUES ('Hampton Fish Supplies', '(757) 987-6543', 'VA')" "SELECT * FROM stores"
```

注意

使用查询或在 `QSqlTableModel` 中所做的任何更改也会改变实际数据。要重新创建原始数据库，请重新运行清单 4-1。

使用 `QSqlQueryModel` 并删除 `customer_id` 小于 `20` 的 `customers`。

```
$ python3 view_database.py --data-model read-only --query "DELETE FROM customers WHERE customer_id <= 20" "SELECT * FROM customers" "SELECT * FROM customers"
```

仅显示 `products` 表中的 `product_id` 和 `product_name` 列：

```
$ python3 view_database.py --query "SELECT product_id, product_name FROM products"
```

更新 `customer_id = 3` 的 `customer` 的 `email`：

```
$ python3 view_database.py -q "UPDATE customers SET email = 'hahaha@email.com' WHERE customer_id = 3" "SELECT * from customers"
```

`QSqlTableModel` 继承自 `QSqlQueryModel` 类，因此你可以使用 `setQuery()` 来更新表格视图中显示的数据。如果你已经知道要查看和编辑哪些表，通常更好的做法是使用其他函数，例如 `setTable()` 或 `setSort()`。这主要是由于 `QSqlTableModel` 管理表格形式数据的方式。

## 项目 4.1：SQL 管理器 GUI

现在我们已经了解了如何创建 SQL 数据库、使用 SQL 命令修改数据以及使用 PyQt 类显示记录，我们可以进入本章的最终项目——一个在单个应用程序中管理 SQL 数据库的图形用户界面。

## SQL 管理器图形界面解决方案

对于需要与数据交互的普通用户而言，使用命令行操作 SQL 数据库并不十分便捷或友好。本应用程序旨在为轻量且用户友好的图形界面奠定基础，使访问和编辑数据更快速、更简单。创建图形界面可以加速创建数据库、编写 SQL 代码、比较关系、修改数据等流程。

本应用程序分为两个脚本：

1. `Login.py` – 创建登录界面
2. `sql_manager.py` – 用于与 `FishingStores` 数据库交互的图形界面

### 第一部分：登录脚本

管理关系型数据库的软件系统通常允许多个用户随时处理数据。访问数据库通常需要用户通过输入用户名和密码连接到安全服务器或云端，这些信息在应用程序的登录界面中输入。你将为此项目创建的登录窗口如图 4-4 所示。

![../images/499411_1_En_4_Chapter/499411_1_En_4_Fig4_HTML.jpg](img/499411_1_En_4_Fig4_HTML.jpg)

图 4-4

SQL 管理器应用程序的登录窗口

清单 4-3 中的应用程序有两个主要用途。如果用户已有账户，则只需输入用户名和密码即可登录。否则，用户需要点击图 4-4 中所示的“没有账户？”按钮，注册为新用户。

```
# Login.py
# 导入必要的模块
import sys, time, json
from PyQt5.QtWidgets import (QWidget, QDialog, QLabel, QPushButton, QLineEdit, QMessageBox, QFormLayout, QVBoxLayout)
from PyQt5.QtCore import Qt
from PyQt5.QtGui import QFont

class LoginGUI(QWidget):
    def __init__(self, parent=None):
        super().__init__()
        self.parent = parent
        self.initializeUI()

    def initializeUI(self):
        """初始化登录图形界面窗口。"""
        self.setFixedSize(400, 240)
        self.setWindowTitle("4.1 - SQL 管理图形界面")
        self.setupWindow()

    def setupWindow(self):
        """设置登录图形界面的控件。"""
        header_label = QLabel("SQL 管理图形界面")
        header_label.setFont(QFont('Arial', 20))
        header_label.setAlignment(Qt.AlignCenter)

        server_name_entry = QLineEdit()
        server_name_entry.setMinimumWidth(250)
        server_name_entry.setText("localhost")

        self.user_entry = QLineEdit()
        self.user_entry.setMinimumWidth(250)

        self.password_entry = QLineEdit()
        self.password_entry.setMinimumWidth(250)
        self.password_entry.setEchoMode(QLineEdit.Password)

        # 将 QLineEdit 控件排列到 QFormLayout 中
        login_form = QFormLayout()
        login_form.setLabelAlignment(Qt.AlignLeft)
        login_form.addRow("服务器名称:", server_name_entry)
        login_form.addRow("用户登录:", self.user_entry)
        login_form.addRow("密码:", self.password_entry)

        connect_button = QPushButton("连接")
        connect_button.clicked.connect(self.connectToDatabase)

        new_user_button = QPushButton("没有账户？")
        new_user_button.clicked.connect(self.createNewUser)

        main_v_box = QVBoxLayout()
        main_v_box.setAlignment(Qt.AlignTop)
        main_v_box.addWidget(header_label)
        main_v_box.addSpacing(10)
        main_v_box.addLayout(login_form)
        main_v_box.addWidget(connect_button)
        main_v_box.addWidget(new_user_button)

        self.setLayout(main_v_box)

    def connectToDatabase(self):
        """检查用户信息。如果找到匹配项，则关闭登录窗口并打开 SQL 管理器窗口。"""
        users = {} # 创建一个空字典来存储用户信息
        with open('files/login.json') as json_f:
            login_data = json.load(json_f)
            # 将 json 文件中的信息加载到字典中
            for login in login_data['loginList']:
                user, pswd = login['username'], login['password']
                users[user] = pswd # 设置字典的键值对

        # 收集用户输入的信息
        user_name = self.user_entry.text()
        password = self.password_entry.text()

        if (user_name, password) in users.items():
            self.close()
            # 打开 SQL 管理应用程序
            time.sleep(0.5) # 在显示父窗口前稍作暂停
            self.parent.show()
        else:
            QMessageBox.warning(self, "信息错误",
                                "用户名或密码错误。", QMessageBox.Close)

    def createNewUser(self):
        """设置用于创建新用户账户的对话框。"""
        self.hide() # 隐藏登录窗口
        self.new_user_dialog = QDialog(self)
        self.new_user_dialog.setWindowTitle("创建新用户")

        header_label = QLabel("创建新用户账户")

        self.new_user_entry = QLineEdit()
        self.new_password = QLineEdit()
        self.new_password.setEchoMode(QLineEdit.Password)
        self.confirm_password = QLineEdit()
        self.confirm_password.setEchoMode(QLineEdit.Password)

        # 将 QLineEdit 控件排列到 QFormLayout 中
        dialog_form = QFormLayout()
        dialog_form.addRow("新用户登录:", self.new_user_entry)
        dialog_form.addRow("新密码", self.new_password)
        dialog_form.addRow("确认密码", self.confirm_password)

        # 创建注册按钮
        create_acct_button = QPushButton("创建新账户")
        create_acct_button.clicked.connect(self.acceptUserInfo)

        dialog_v_box = QVBoxLayout()
        dialog_v_box.setAlignment(Qt.AlignTop)
        dialog_v_box.addWidget(header_label)
        dialog_v_box.addSpacing(10)
        dialog_v_box.addLayout(dialog_form, 1)
        dialog_v_box.addWidget(create_acct_button)

        self.new_user_dialog.setLayout(dialog_v_box)
        self.new_user_dialog.show()

    def acceptUserInfo(self):
        """验证用户输入的密码是否匹配。如果匹配，则将用户信息保存到 json 文件并显示登录窗口。"""
        user_name_text = self.new_user_entry.text()
        pswd_text = self.new_password.text()
        confirm_text = self.confirm_password.text()

        if pswd_text != confirm_text:
            QMessageBox.warning(self, "错误消息",
                                "您输入的密码不匹配。请重试。",
                                QMessageBox.Close)
        else:
            # 如果密码匹配，则将密码保存到 json 文件并返回登录界面。
            user_info = {}
            with open('files/login.json', "r+") as json_f:
                login_data = json.load(json_f)
                login_data['loginList'].append({
                    "username": user_name_text,
                    "password": pswd_text})
                login_data.update(user_info)
                json_f.seek(0) # 将文件指针重置到位置 0
                json.dump(login_data, json_f, indent=2)

            self.new_user_dialog.close()
            self.show()

清单 4-3
登录图形界面的代码。在 `sql_manager` 脚本中导入（清单 4-4）

登录界面如图 4-4 所示。

#### 说明
```

应用程序的这一部分是一个简单的图形用户界面（GUI），由`QtWidgets`模块中的组件构成。由于我们还将处理使用 JavaScript 对象表示法（JSON）格式的文件，因此也导入了`json`模块。有关处理 JSON 文件的更多信息，请参阅[`https://docs.python.org/3/library/json.html#module-json.tool`](https://docs.python.org/3/library/json.html%2523module-json.tool)。

清单 4-3 中的`LoginGUI`类创建了用于登录清单 4-4 中 SQL Manager 应用程序的界面。当用户启动应用程序时，首先会看到一个启动画面，随后是登录窗口。我们将在本章稍后部分讨论如何使用 PyQt 创建启动画面。

该窗口由几个标签、行编辑组件和按钮组成，这些组件通过`QFormLayout`进行布局。由于我们使用的是 SQLite3，因此无需担心服务器名称，这里将其指定为`localhost`，仅作为示例包含在应用程序中。如果您使用的是其他关系数据库管理系统（RDBMS），则需要从用户那里收集其他信息，例如服务器或数据库名称。如果您选择使用不同的驱动程序，完全可以修改此窗口。

如果用户已有账户，他们可以在当前字段中输入用户名和密码，然后点击`connect_button`。这会发送一个信号，该信号连接到`connectToDatabase()`槽。在清单 4-3 的以下代码片段中，我们收集了`user_name`和`password`文本，并在`login.json`文件中查找匹配项。如果找到匹配项，我们将`close()`登录窗口并打开在清单 4-4 中创建的`parent`窗口：

```
if (user_name, password) in users.items():
self.close() # 关闭登录窗口
# 打开 SQL 管理应用程序
self.parent.show()
```

如果用户没有账户，他们可以通过点击`new_user_button`创建一个新账户。这会发出一个信号，调用`createNewUser()`，从而显示图 4-5 中所示的`new_user_dialog`。用户成功输入登录信息并点击`create_acct_button`后，即可登录 SQL Manager 应用程序。

![../images/499411_1_En_4_Chapter/499411_1_En_4_Fig5_HTML.jpg](img/499411_1_En_4_Fig5_HTML.jpg)

图 4-5

用于创建新用户的对话框

有多种方法可以改进此登录应用程序的系统。例如，您可以验证用户输入的字符类型以满足特定的格式标准，使用哈希算法创建安全密码，甚至检查数据库中是否已存在该用户名。

### 处理 JSON 文件

无论用户是登录还是创建新账户，我们都需要一种方法来管理他们的用户名和密码。如果用户正在登录，我们需要读取图 4-6 中所示的`login.json`文件，并查找与用户输入匹配的用户名和密码组合。

我们首先需要读取文件，并使用`load()`将文件中的信息作为字典返回。这在清单 4-3 的以下代码片段中进行了演示：

```
with open('files/login.json') as json_f:
login_data = json.load(json_f)
```

然后，我们加载信息并将键值对存储在`users`字典中：

```
# 将 json 文件中的信息加载到字典中
for login in login_data['loginList']:
user, pswd = login['username'], login['password']
users[user] = pswd # 设置字典的键和值
```

我们将使用这些值并将其与用户的输入进行比较。

![../images/499411_1_En_4_Chapter/499411_1_En_4_Fig6_HTML.jpg](img/499411_1_En_4_Fig6_HTML.jpg)

图 4-6

创建新用户账户前的 login.json 文件（左）以及将新用户信息存储到文件后（右）

要在清单 4-3 中写入文件，我们首先需要打开文件，并使用`json`的`load()`函数创建一个字典对象：

```
with open('files/login.json', "r+") as json_f:
login_data = json.load(json_f)
```

接下来，让我们将新信息添加到`loginList`中：

```
login_data['loginList'].append({
"username": user_name_text,
"password": pswd_text})
```

然后，我们使用`update()`用`user_info`更新字典项，将指针移回文件开头，并使用`dump()`覆盖之前的信息：

```
login_data.update(user_info)
json_f.seek(0) # 将文件指针重置到位置 0
json.dump(login_data, json_f, indent=2)
```

现在，用户已登录，可以开始与 SQL Manager GUI 进行交互了。

### 第二部分：SQL Manager 脚本

`QSqlQueryModel`类为我们提供了所需的高级功能，可以快速轻松地查询数据库，并使用`QTableView`显示结果。图 4-7 中显示的以下程序包含四个主要组件：

![../images/499411_1_En_4_Chapter/499411_1_En_4_Fig7_HTML.jpg](img/499411_1_En_4_Fig7_HTML.jpg)

图 4-7

SQL Manager GUI。该图像展示了树视图中可用的目录、一些示例查询及其在表视图中可视化的结果

*   一个用于显示可用数据库文件的`QTreeView`组件

*   一个用于输入查询的`QTextEdit`组件

*   一个用于执行查询或清除文本编辑组件的`QToolbar`组件

*   一个用于显示查询结果的`QTableView`组件

让我们看看清单 4-4 中的 SQL Manager GUI。

# sql_manager.py

# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QTextEdit, QTableView, QTreeView, QHeaderView, QSplitter, QToolBar, QAction, QFileSystemModel, QMessageBox, QHBoxLayout, QSplashScreen)
from PyQt5.QtSql import QSqlDatabase, QSqlQuery, QSqlQueryModel
from PyQt5.QtGui import QFont, QIcon, QPixmap
from PyQt5.QtCore import Qt, QSize, QDir
from Login import LoginGUI # 导入登录脚本

class SQLManager(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口及其内容。"""
        self.setMinimumSize(1100, 800)
        self.move(QApplication.desktop().screen().rect().center() - self.rect().center())
        self.setWindowTitle("4.1 - SQL 管理界面")
        self.login = LoginGUI(self)
        self.login.show()
        self.createConnection()
        self.setupWindow()
        self.setupToolbar()

    def createConnection(self):
        """建立与数据库的连接。检查所需的表是否存在。"""
        self.database = QSqlDatabase.addDatabase("QSQLITE")
        self.database.setDatabaseName("databases/FishingStores.sql")
        if not self.database.open():
            print("无法打开数据源文件。")
            sys.exit(1) # 错误代码 1 - 表示打开文件时出错
        # 检查我们想要使用的表是否存在于数据库中
        tables_needed = {'customers', 'stores', 'orders', 'products', 'order_products'}
        tables_not_found = tables_needed - set(self.database.tables())
        if tables_not_found :
            QMessageBox.critical(None, '错误',
                '数据库中缺少以下表：{}'.format(tables_not_found))
            sys.exit(1) # 错误代码 1 – 表示出错

    def setupWindow(self):
        """设置目录模型/视图实例、SQL 模型/视图实例以及要在主窗口中显示的其他小部件。"""
        # 创建用于显示目录中数据库的树模型/视图
        directory = QDir.currentPath() + "/databases"
        system_model = QFileSystemModel()
        system_model.setRootPath(directory)
        index = system_model.index(directory)
        tree_view = QTreeView()
        tree_view.setIndentation(15) # 视图中项目的缩进
        tree_view.setMaximumWidth(300)
        tree_view.setModel(system_model)
        tree_view.setRootIndex(index)
        self.query_entry_field = QTextEdit()
        self.query_entry_field.setFont(QFont("Courier", 14))
        self.query_entry_field.setPlaceholderText("在此处输入您的查询...")
        # 创建模型/视图实例
        self.sql_model = QSqlQueryModel()
        # 创建表视图实例并设置其参数及其委托
        table_view = QTableView()
        table_view.setAlternatingRowColors(True)
        table_view.setModel(self.sql_model)
        table_view.horizontalHeader().setSectionResizeMode(QHeaderView.Stretch)
        table_view.verticalHeader().setSectionResizeMode(QHeaderView.Stretch)
        # 创建包含文本编辑和表视图对象的分割器
        splitter = QSplitter()
        splitter.setOrientation(Qt.Vertical)
        splitter.addWidget(self.query_entry_field)
        splitter.addWidget(table_view)
        main_h_box = QHBoxLayout()
        main_h_box.addWidget(tree_view)
        main_h_box.addWidget(splitter)
        main_container = QWidget()
        main_container.setLayout(main_h_box)
        self.setCentralWidget(main_container)

    def setupToolbar(self):
        """创建用于运行查询和清除文本编辑小部件的工具栏。"""
        toolbar = QToolBar(self)
        toolbar.setIconSize(QSize(24, 24))
        self.addToolBar(Qt.RightToolBarArea, toolbar)
        # 创建动作
        clear_text_act = QAction(QIcon("icons/clear.png"), "清除查询", toolbar)
        clear_text_act.setToolTip("清除文本字段中的查询。")
        clear_text_act.triggered.connect(self.clearText)
        run_query_act = QAction(QIcon("icons/run.png"), "运行查询", toolbar)
        run_query_act.setToolTip("运行文本字段中的查询。")
        run_query_act.triggered.connect(self.runQuery)
        # 将动作添加到工具栏
        toolbar.addAction(clear_text_act)
        toolbar.addAction(run_query_act)

    def runQuery(self):
        """运行在 QTextEdit 小部件中输入的查询。"""
        query_text = self.query_entry_field.toPlainText()
        queries = query_text.split('\n')
        if query_text != "":
            for qry in queries :
                if qry == "":
                    # 跳过空行
                    pass
                else:
                    query = QSqlQuery(qry)
                    self.sql_model.setQuery(query)

    def clearText(self):
        """清除 QTextEdit 小部件的文本。"""
        self.query_entry_field.clear()

if __name__ == '__main__':
    app = QApplication(sys.argv)
    # 显示启动画面
    splash = QSplashScreen(QPixmap("images/sql_splashscreen.png"))
    splash.show()
    app.processEvents()
    window = SQLManager()
    splash.finish(window)
    sys.exit(app.exec_())

清单 4-4
SQL 管理器应用程序的代码

SQL 管理器的界面如图 4-7 所示。

#### 说明

对于此应用程序，我们需要导入相当多的类。`QMainWindow` 用于轻松设置工具栏。`QFileSystemModel`、`QDir` 和 `QTreeView` 分别用于访问本地文件系统、访问路径和文件以及显示路径内容。文本编辑和表格小部件排列在 `QSplitter` 小部件中。`QSplashScreen` 用于为应用程序添加启动画面。最后一个导入是来自清单 4-3 的 `LoginGUI` 类。

`SQLManager` 类创建主窗口，并在清单 4-4 中使用以下代码将其居中于计算机屏幕：

```
self.move(QApplication.desktop().screen().rect().center() - self.rect().center())
```

我们首先连接到数据库，就像在清单 4-2 中一样。在 `setupWindow()` 函数中，创建了三个主要小部件，并使用 `QSplitter` 容器（用于文本编辑和表格小部件）和 `QHBoxLayout`（用于排列所有对象）将它们排列在主窗口中。

首先，我们在清单 4-4 中使用模型/视图编程创建用于显示数据库文件的目录。`QFileSystemModel` 类提供了用于访问计算机本地系统上数据的模型：

```
system_model = QFileSystemModel() # 创建系统模型
# 将根路径设置为当前文件路径
system_model.setRootPath(directory)
# 获取系统模型的索引
index = system_model.index(directory)
```

然后为 `tree_view` 设置模型，并将其根索引设置为 `system_model` 的 `index`：

```
tree_view = QTreeView()
tree_view.setModel(system_model)
tree_view.setRootIndex(index)
```

其次，`QTextEdit` 对象 `query_entry_field` 用于输入查询语句。通过按回车键，每个语句都放在新的一行。用户可以使用窗口右侧的 `toolbar` 运行查询或清除 `query_entry_field`。`toolbar` 及其动作在 `setupToolbar()` 函数中创建。

由于此应用程序使用 `QSqlQueryModel`，因此只能通过 `query_entry_field` 与 FishingStores 数据库进行交互。您可以使用 `QSqlTableModel` 或 `QSqlRelationalTableModel` 来创建可编辑的表。`table_view` 通过将 `setAlternatingRowColors()` 设置为 `True` 来启用交替行颜色；其水平和垂直标题也会拉伸以填充可用空间。

如果用户在 `query_entry_field` 中输入了查询，他们可以通过触发 `toolbar` 中的 `run_query_act` 按钮来执行这些语句。发出的信号会触发 `runQuery()`。文本编辑小部件中的所有行都被转换为 `queries` 列表，然后，如果没有错误，则使用 `setQuery()` 执行 `queries` 中的每个 `qry`：

```
query = QSqlQuery(qry)
self.sql_model.setQuery(query)
```

如何查询数据库的示例可以在图 4-7 中看到。

##### SQL 查询示例

本节包含几个示例查询，你可以在清单 4-4 中构建的 SQL 管理器图形界面中自行尝试。这些查询可以输入到 `query_entry_field` 中，并使用 `toolbar` 中的 `run_query_act` 按钮运行。

例如，如果你想显示某个特定表中的所有行，请使用以下命令：

```
SELECT * FROM products
```

如果你只想查看特定的数据列，请务必指定列名，而不是使用星号：

```
SELECT product_name, model_year FROM products
```

SQL 管理器图形界面还允许你创建和插入新记录。下一个示例展示了如何创建新行并将其插入到 `orders` 表中：

```
INSERT INTO orders (customer_id, order_date, order_status, store_id) VALUES (31, "2020-02-16", 2, 1)
select * from orders
```

使用该应用程序，你可以一次性输入多个查询。你还可以在 FishingStores 数据库中删除现有表，甚至创建新表。以下代码演示了如何创建一个新表 `brands`，向表中添加几条记录，并在表格视图中查看这些条目：

```
DROP TABLE IF EXISTS brands
CREATE TABLE brands (brand_id INTEGER PRIMARY KEY UNIQUE NOT NULL, brand_name VARCHAR (100))
INSERT INTO brands (brand_name) VALUES ("Hardy")
INSERT INTO brands (brand_name) VALUES ("Greys")
Select * FROM brands
```

请随意尝试其他类型的查询，并创建新的表和记录。在向数据库添加新条目时，请务必使用正确的标点符号，例如字符串的括号和撇号。

##### 创建启动画面

**启动画面**是一种图形元素，在许多程序中用于显示应用程序的徽标和/或文本信息。它们通常在应用程序启动时出现，如果你的应用程序需要一些时间来加载主窗口，这会非常有用。SQL 管理器应用程序介绍了如何设置一个简单的启动画面，如图 4-8 所示。

![../images/499411_1_En_4_Chapter/499411_1_En_4_Fig8_HTML.jpg](img/499411_1_En_4_Fig8_HTML.jpg)

图 4-8

SQL 管理器应用程序的启动画面。启动画面使用的图片来自 [www.​flaticon.​com](https://www.flaticon.com)

清单 4-4 中显示简单启动画面的通用流程如下：

```
app = QApplication(sys.argv) # QApplication 实例
# 创建并显示启动画面
splash = QSplashScreen(QPixmap("images/sql_splashscreen.png"))
splash.show()
app.processEvents() # 启动画面在主事件循环开始前显示。我们需要使用 processEvents() 来接收鼠标点击事件
window = SQLManager() # 主窗口实例
splash.finish(window) # 一旦主窗口显示，就关闭启动画面
sys.exit(app.exec_()) # 开始主循环
```

你还可以在启动画面中显示消息，以告知用户正在加载的包或其他有用信息。点击启动画面会将其隐藏，并显示应用程序的登录窗口。

## 总结

SQL 是数据科学家用于创建数据库、操作和检索数据库中存储的数据的非常重要的工具。在一个深受数据影响的世界里，处理数据库是我们更好地理解我们所处世界内在关系的另一种方式。创建能够简化数据处理流程的工具和应用程序非常重要，无论是对于使用单文件数据库的小公司，还是对于整合数据和机器学习技术以在降低成本的同时创造有竞争力产品的大公司。

在本章中，我们探讨了如何使用 PyQt 和 SQLite3 创建一个小型数据库、编辑和检索数据库中的信息，以及如何使用 PyQt 控件和模型/视图编程创建一个交互式应用程序，使数据可视化的过程更加容易。

在第 5 章中，你将学习如何处理图像和视频数据，为计算机视觉创建图形用户界面。