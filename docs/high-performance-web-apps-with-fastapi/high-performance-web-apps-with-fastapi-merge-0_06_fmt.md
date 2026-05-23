
# 6. 使用数据库

FastAPI 应用程序由各种操作函数组成，每个操作函数都由其映射到的相应 HTTP 方法装饰器调用。HTTP 方法 POST、GET、PUT 和 DELETE 分别用于创建资源、检索服务器上的一个或多个资源，以及更新或删除一个或多个资源。

为了执行持久化的 CRUD 操作，应用程序需要与数据存储和检索系统进行交互。应用程序通常使用关系数据库作为后端。然而，现代 Web 应用程序需要能够处理海量数据并具有动态模式的数据库，通常称为 NoSQL 数据库。在本章中，我们的目标是理解 FastAPI 如何与关系数据库和 NoSQL 数据库交互。

本章涵盖以下主题：

*   DB-API
*   `aiosqlite` 模块
*   `SQLAlchemy`
*   `SQLAlchemy` 中的 `async`
*   用于 MongoDB 的 `PyMongo`
*   用于 MongoDB 的 `Motor`

## DB-API

Python 代码几乎可以与任何类型的关系数据库（例如 SQLite、MySQL、PostgreSQL、Oracle 等）进行通信。它需要一个与 DB-API 标准兼容的特定于数据库的驱动程序接口。这确保了执行数据库操作的功能对于任何类型的数据库都是统一的。因此，如果开发人员决定更改后端数据库，则只需要进行最少的更改。

为了理解 FastAPI 如何处理数据库，我们将使用 **SQLite**。它是一个轻量级、无服务器的数据库，并且在 Python 的标准库中以 `sqlite3` 模块（DB-API 的参考实现）的形式提供内置支持。不过，对于其他关系数据库，你需要安装相应的数据库驱动程序，例如用于 MySQL 的 `mysqlclient` 或用于 PostgreSQL 的 `Psycopg`。

在本节中，我们将构建一个 FastAPI 应用程序，用于对 SQLite 数据库中的 **Books** 表执行 CRUD 操作。

### 创建 Books 表

该过程的第一步是与数据库建立连接并获取 Connection 对象。为此，请使用 `connect()` 函数。

```python
conn = sqlite3.connect("mydata.sqlite3")
```

`connect()` 函数的字符串参数是代表数据库的文件。如果 **mydata.sqlite3** 数据库尚不存在，它将被创建。

为了执行数据库操作，我们需要一个数据库 `cursor` 来处理所有查询事务。

```python
cur = conn.cursor()
```

调用此 cursor 对象的 `execute()` 方法。其字符串参数包含要由 SQL 引擎执行的 SQL 查询。我们的示例所需的 Books 表由以下代码创建。

```python
def init_db():
    conn = sqlite3.connect("mydata.sqlite3")
    cur = conn.cursor()
    qry = '''
    SELECT count(name) FROM sqlite_master WHERE type='table' AND name='Books'
    '''
    cur.execute(qry)
    if cur.fetchone()[0] == 0:  # 如果表不存在
        qry = '''
        CREATE TABLE IF NOT EXISTS Books (
            id INTEGER (10) PRIMARY KEY,
            title STRING (50),
            author STRING (20),
            price INTEGER (10),
            publisher STRING (20)
        );
        '''
        cur.execute(qry)
    conn.close()
init_db()
```

`init_db()` 函数在 Books 表不存在时创建它。我们将 title、author 和 publisher 定义为字符串字段，将 price 定义为整数字段。

### 验证 Books 表

如何验证 Books 表是否真的创建成功？你可以使用任何可用的 SQLite GUI 工具（例如 **SQLite Studio**）。如果你更喜欢使用 **VS Code** 构建应用程序，那么安装 **SQLite Viewer 扩展** 是个好主意。然而，最简单的方法是打开 SQLite shell，打开数据库，并检查 Books 表的模式。

```sql
sqlite> .open mydata.sqlite3
sqlite> .tables
Books
sqlite> .schema Books
CREATE TABLE Books (
    id INTEGER (10) PRIMARY KEY,
    title STRING (50),
    author STRING (20),
    price INTEGER (10),
    publisher STRING (20)
);
```

数据库现已创建，让我们对其执行进一步的操作。

### 插入新书

如前所述，POST 方法用于创建新资源，在本例中是在 Books 表中添加新的图书数据。为了在请求体中包含数据，`Pydantic` 模型声明如下。

```python
from pydantic import BaseModel
class Book(BaseModel):
    id: int
    title: str
    author: str
    price: int
    publisher: str
```

POST 操作函数使用 Book 模型的一个对象作为参数。此外，该函数还需要数据库上下文——`connection` 和 `cursor` 对象——以便能够执行 INSERT 操作。它们可以被视为操作函数的依赖项。

让我们定义 `get_cursor()` 函数，它生成一个包含我们数据库的连接和 cursor 对象的元组。

```python
from fastapi import Depends
def get_cursor():
    conn = sqlite3.connect("mydata.db")
    conn.row_factory = sqlite3.Row
    cur = conn.cursor()
    yield (conn, cur)
```

现在我们可以定义我们的 POST 操作函数了。它使用 Pydantic 模型属性，并通过注入的依赖项借助可用的 cursor 对象执行 **INSERT** 查询。

```python
from fastapi import FastAPI, Depends, Body
app = FastAPI()
@app.post("/books")
def add_book(book: Book, db=Depends(get_cursor)):
    id = book.id
    title = book.title
    author = book.author
    price = book.price
    publisher = book.publisher
    cur = db[1]
    conn = db[0]
    ins = "INSERT INTO books VALUES (?,?,?,?,?)"
    cur.execute(ins, (id, title, author, price, publisher))
    conn.commit()
    return "Record successfully added"
```

请求体可以通过 HTML 表单或任何 HTTP 客户端填充。让我们像本书一直做的那样，使用 Swagger UI 来测试这个路由。启动 Uvicorn 服务器，展开 `add_book()` 函数。输入一些测试数据并执行该函数。

![](img/537660_1_En_6_Fig1_HTML.jpg)

图 6-1 用于 POST 操作的 Swagger UI

继续添加几本书。我们可以在 SQLite 终端中检查 Books 表中的记录。

```sql
sqlite> select * from Books;
id       title               author         price    publisher
-------  ------------------  -------------  -------  ----------
1        Programming Basics  Robert Ciesla  40       Apress
2        Decoupled Django    Valentino Gag  30       Apress
3        Pro Python          Marty Alchin   37       Apress
```

注意，价格单位是欧元！

### 选择所有书籍

`@app.get()`装饰器映射到一个操作函数，用于读取所有记录以及获取其唯一 ID 作为路径参数传递的特定记录的详细信息。

首先，让我们开发一个由`@app.get("/books")`装饰的函数。它执行“**select * from Books;**”查询并将查询集返回给客户端。

```python
@app.get("/books")
def get_books(db=Depends(get_cursor)):
    cur = db[1]
    conn = db[0]
    cur.execute("select * from Books;")
    books = cur.fetchall()
    return books
```

http://localhost:8000/books URL 以字典对象列表的形式显示 JSON 响应，每个字典对应一本书的详细信息。

### 选择单本书

URL 路径**“/books/1”**表示客户端想要获取 ID=1 的书籍的详细信息。路径参数在`@app.get()`装饰器中被捕获，并传递给`get_book()`函数。它还需要作为依赖项提供的连接上下文。

```python
@app.get("/books/{id}")
def get_book(id: int, db=Depends(get_cursor)):
    cur = db[1]
    conn = db[0]
    cur.execute("select * from Books where id=?", (id,))
    book = cur.fetchone()
    return book
```

该函数执行参数化的 SELECT 查询。通过调用游标对象的`fetchone()`方法获取查询集中的第一行，并将其作为响应返回给客户端。使用 http://localhost:8000/books/1，浏览器将显示表中的第一行。

### 更新一本书

代码清单 6-12 描述了 UPDATE 查询的 SQL 语法。

```sql
UPDATE table_name SET col1=val1, col2=val2,.., colN=valN WHERE [expression];
```

让我们定义`update_book()`函数，该函数内部调用此查询。

```python
@app.put("/books/{id}")
def update_book(id: int, price: str=Body(), db=Depends(get_cursor)):
    cur = db[1]
    conn = db[0]
    qry = "UPDATE Books set price=? where id=?"
    cur.execute(qry, (price, id))
    conn.commit()
    return "Book updated successfully"
```

将 http://localhost:8000/books/1 作为 URL 发出，并通过 Swagger UI 提交新价格。记录将相应更新。如果在 SQLite shell 中运行 SELECT 查询，它应该显示价格已更新的书籍。

### 删除一本书

按照惯例，HTTP DELETE 方法用于从服务器移除资源的表示。路径装饰器的 URL 路径模式是**"/books/{id}"**，如代码清单 6-14 所示。ID 被传递给`del_book()`函数。此函数执行 DELETE 查询。

```python
@app.delete("/books/{id}")
def del_book(id: int, db=Depends(get_cursor)):
    cur = db[1]
    conn = db[0]
    cur.execute("delete from Books where id=?", (id,))
    conn.commit()
    return "Book deleted successfully"
```

在浏览器中输入 http://localhost:8000/books/1。检查 SQLite shell 中 SELECT 查询的输出（或访问**/books**路由）以确认表中相应行已被成功删除。

## aiosqlite 模块

你可能已经注意到，前面示例中的操作函数不是协程。原因是 Python 标准库中的 sqlite3 模块不支持`asyncio`。它的异步兼容替代品是`aiosqlite`模块。由于它不是标准库的一部分，我们需要使用 PIP 工具安装它：

```shell
pip3 install aiosqlite
```

`aiosqlite`模块的详细文档可以在[`https://aiosqlite.omnilib.dev/en/latest/`](https://aiosqlite.omnilib.dev/en/latest/)找到。该模块中的函数和方法与 sqlite3 模块的命名法相同。但是，它们是异步执行的。因此，连接和游标对象是通过以下语句获得的。

```python
conn = await aiosqlite.connect("mydata.sqlite3")
cur = await conn.cursor()
```

`execute()`方法以及从查询集中获取行的方法也是`await`able 的。

```python
await conn.execute('SELECT * FROM books')
row = await cur.fetchone()
rows = await cur.fetchall()
```

让我们更改上一节示例中的所有函数，以便它们可以被异步调用。

代码清单 6-17 给出了`get_cursor()`函数的**协程**版本，它将数据库上下文对象注入到操作函数中。

```python
import aiosqlite
async def get_cursor():
    conn = await aiosqlite.connect("mydata.sqlite3")
    conn.row_factory = aiosqlite.Row
    cur = await conn.cursor()
    yield (conn, cur)
```

将`async`关键字添加到 POST 操作函数`add_book()`的定义中。

```python
@app.post("/books")
async def add_book(book: Book, db=Depends(get_cursor)):
    id = book.id
    title = book.title
    author = book.author
    price = book.price
    publisher = book.publisher
    cur = db[1]
    conn = db[0]
    ins = "INSERT INTO books VALUES (?,?,?,?,?)"
    cur.execute(ins, (id, title, author, price, publisher))
    await conn.commit()
    return "Record successfully added"
```



```python
@app.post("/books")
async def add_book(book: Book, db=Depends(get_cursor)):
    id = book.id
    title = book.title
    author = book.author
    price = book.price
    publisher = book.publisher
    cur = db[1]
    conn = db[0]
    ins = "INSERT INTO books VALUES (?,?,?,?,?)"
    await cur.execute(ins, (id, title, author, price, publisher))
    await conn.commit()
    return "Record successfully added"
```

Similarly, other operation functions (`get_books()`, `update_book()`, and `del_book()`) can be easily built as coroutine versions. The complete code for the **aiosqlite** version of the application can be found in the code repository of this book.

**SQLAlchemy**
The CRUD operations in the previous examples were performed on SQLite databases using the `sqlite3` and `aiosqlite` modules. For other databases, you need to use the corresponding DB-API compatible modules (e.g., `pymysql` for `mysql`, `aiomysql` is its compatible `asyncio` version). Inside the path operation functions, you are essentially using request data to build SQL queries and execute them. Sometimes, this may be a tedious task. Various ORMs (Object-Relational Mappers) make the developer's job easier.

When you need to use a relational database in a Python program, you will face two challenges. First, you must be proficient in SQL syntax. Second, you need to convert data from the Python environment to SQL data types. SQL data types are essentially scalar (numbers, strings, etc.), while in Python, you have objects that may contain multiple basic data types.

ORM technology helps in converting data between these incompatible type systems. The word **object** in ORM refers to an object of a Python class. You may remember that in relational database theory, tables are called **relations**. A Python class is mapped to a table in the database with a corresponding structure. Therefore, each object of the mapped class reflects a row in the database table.

ORM libraries allow you to operate on object data based on object-oriented principles. The corresponding SQL statements will be issued by the ORM, and CRUD operations will be completed in the background. Therefore, as a Python developer, you do not need to write any SQL queries!

**SQLAlchemy** is a very popular SQL toolkit and object-relational mapping API. In our example, we have been performing CRUD operations on the Books table. Using SQLAlchemy, we will have a Books class, and CRUD operations will be performed through its objects.

Before proceeding, it must be noted that SQLAlchemy internally uses the corresponding DB-API driver modules for the respective database types. This means that SQLAlchemy for SQLite databases uses the existing `sqlite3` module. But for MySQL, SQLAlchemy requires the installation of the `pymysql` or `mysqlclient` module. The URI for connecting to the database will reference this module. For example, the URI for the SQLite database is **sqlite:///./mydata.sqlite3**, and for MySQL, it is **mysql+pymysql://root:root@localhost/mydata**. Remember that SQLite is a serverless database, so no user credentials are needed, but for MySQL, you must specify user credentials as well as the server address.

A detailed discussion of SQLAlchemy is beyond the scope of this book. Here is a brief explanation of the steps involved:

1.  **Connecting to the Database**

`create_engine()` establishes a connection to the database. The database is referenced by the **SQLALCHEMY_DATABASE_URL** constant (Listing 6-19). It is essentially similar to a Connection object.

2.  **ORM Model**

Next, we declare a Books class that inherits from the `declarative_base` class (Listing 6-20). The class attributes of Books correspond to the expected structure of the mapped database table. The table name can be explicitly specified as `__tablename__`.

```python
from sqlalchemy import create_engine
from sqlalchemy.dialects.sqlite import *
SQLALCHEMY_DATABASE_URL = "sqlite:///./mydata.sqlite3"
engine = create_engine(
    SQLALCHEMY_DATABASE_URL, connect_args={"check_same_thread": False})
```

```python
from sqlalchemy.ext.declarative import declarative_base
Base = declarative_base()
from sqlalchemy import Column, Integer, String
class Books(Base):
    __tablename__ = 'book'
    id = Column(Integer, primary_key=True, nullable=False)
    title = Column(String(50), unique=True)
    author = Column(String(50))
    price = Column(Integer)
    publisher = Column(String(50))
Base.metadata.create_all(bind=engine)
```

The `create_all()` function will create the corresponding table for all declared classes. We have only one Books class, mapped to the book table.

3.  **Session Object**

A session is similar to a cursor object. It is a handle to the database that is currently being used. All database operations are completed through this session object. The `Sessionmaker()` function returns the session class in Listing 6-21.

```python
from sqlalchemy.orm import sessionmaker, Session
session = sessionmaker(autocommit=False, autoflush=False, bind=engine)
```

You may remember that we need to inject the database context into the path operation functions of the FastAPI application. We will use the function in Listing 6-22 to inject the session object into all operation functions.

4.  **Pydantic Model**

The SQLAlchemy part of the application is over after the first three steps. For the FastAPI application, we need a Pydantic model class that matches the structure of the ORM class. The definition of the Book class is provided in Listing 6-23.

```python
def get_db():
    db = session()
    try:
        yield db
    finally:
        db.close()
```

```python
from pydantic import BaseModel
class Book(BaseModel):
    id: int
    title: str
    author: str
    price: int
    publisher: str
class Config:
    orm_mode = True
```

The `orm_mode=True` setting in the `BaseModel` configuration allows you to convert Pydantic model objects to SQLAlchemy objects, and vice versa.

Now, we will develop path operation functions for POST, GET, PUT, and DELETE methods. We will use the same URL path endpoints as in the previous examples:

1.  **@app.post()**

You know that the INSERT operation is executed by the HTTP POST method. For this, use the Book Pydantic model as the `response_model`, and pass the object as the response body parameter to the `add_book()` function, as shown in Listing 6-24.

*   POST /books
*   GET /books
*   GET /books/{id}
*   PUT /books/{id}
*   DELETE /books/{id}

```python
from fastapi import FastAPI, Depends
from typing import List
app = FastAPI()
@app.post('/books', response_model=Book)
def add_book(b1: Book, db: Session = Depends(get_db)):
    bkORM = Books(**b1.dict())
    db.add(bkORM)
    db.commit()
    db.refresh(bkORM)
    return "Book added successfully"
```
```


# Pydantic 模型与 SQLAlchemy 对象的解包

Pydantic 模型对象可以直接解包到 SQLAlchemy 对象中，其 `add()` 方法会在数据库表中插入新行。使用相同的数据插入记录（清单 6-8）。

## 装饰器与函数关联

2.  **@app.get**()

此装饰器与 `get_books()` 函数关联。借助数据库会话对象，查询模型并检索所有当前可用的对象。集合作为 Book（Pydantic `BaseModel`）列表返回。

清单 6-25 还包含了 `get_book()` 函数的代码。URL 中的路径参数解析要检索的对象的 ID。该函数从 Books 模型中获取具有给定 ID 的对象，并将其作为响应返回。

## 更新操作

3.  **@app.put**()

好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。

为了执行更新操作，我们将待更新对象的 ID 作为路径参数传递，并将新价格作为主体参数传递。清单 6-26 中的 `update_book()` 函数按照上一步骤中的方式获取对象，并通过将请求体中的新值赋给它来更新价格。

```python
@app.get('/books', response_model=List[Book])
def get_books(db: Session = Depends(get_db)):
    recs = db.query(Books).all()
    return recs

@app.get('/books/{id}', response_model=Book)
def get_book(id: int, db: Session = Depends(get_db)):
    return db.query(Books).filter(Books.id == id).first()
```

清单 6-25
GET 操作 – SQLAlchemy

## 删除操作

1.  **@app.delete**()

DELETE 操作相当直接（清单 6-27）。`del_book()` 函数从 URL 接收 ID，并对检索到的对象执行 `delete()` 方法。

```python
@app.put('/books/{id}', response_model=Book)
def update_book(id: int, price: int = Body(), db: Session = Depends(get_db)):
    bkORM = db.query(Books).filter(Books.id == id).first()
    bkORM.price = price
    db.commit()
    return bkORM

@app.delete('/books/{id}')
def del_book(id: int, db: Session = Depends(get_db)):
    try:
        db.query(Books).filter(Books.id == id).delete()
        db.commit()
    except Exception as e:
        raise Exception(e)
    return "book deleted successfully"
```

清单 6-26
PUT 操作 – SQLAlchemy

```python
@app.delete('/books/{id}')
def del_book(id: int, db: Session = Depends(get_db)):
    try:
        db.query(Books).filter(Books.id == id).delete()
        db.commit()
    except Exception as e:
        raise Exception(e)
    return "book deleted successfully"
```

清单 6-27
GET 操作 – SQLAlchemy

## SQLAlchemy 中的异步操作

你可以从代码仓库中获取本节所述示例的完整代码并进行尝试。

SQLAlchemy ORM 尚未完全支持异步操作。最新版本的 SQLAlchemy（版本 1.4.40）确实具有此功能，但尚处于实验阶段。此外，它尚未扩展到所有类型的数据库。

然而，SQLAlchemy 的另一个分支——称为 **SQLAlchemy Core**——可用于借助 `databases` 模块执行异步数据库操作。

SQLAlchemy Core 包使用以模式为中心的 SQL **表达式语言**。在本节中，我们将简要探讨如何使用表达式语言处理 SQL 查询。

## databases 模块

`databases` 模块与 DB-API 标准略有不同。它提供了用于连接数据库、执行查询和获取表数据的函数。这些函数支持 `async/await`。我们需要使用 PIP 安装程序安装 databases 模块：

```bash
pip3 install databases
```

databases 模块为 PostgreSQL、MySQL 和 SQLite 提供了 `asyncio` 支持。它使用 SQLAlchemy Core 表达式语言来构建 SQL 查询。
你还需要安装与 asyncio 兼容的驱动程序——PostgreSQL 的 `asyncpg` 和 `aiopg`，MySQL 的 `aiomysql` 和 `asyncmy`，以及 SQLite 数据库的 `aiosqlite`。我们在本章前面已经使用过 `aiosqlite` 模块。

要建立与 SQLite 数据库的连接，请导入 databases 模块，设置 Database 对象，并在协程内部调用其 `connect()` 方法（清单 6-28）。

```python
import databases
DATABASE_URL = "sqlite:///./mydata.sqlite3"
db = databases.Database(DATABASE_URL)
async def connection():
    await db.connect()
```

清单 6-28
使用 databases 模块进行连接

## Core 表达式语言

Engine 类提供了数据库连接和行为的来源。Engine 类的对象使用 `create_engine()` 函数实例化（清单 6-29）。

```python
import sqlalchemy
DATABASE_URL = "sqlite:///./mydata.sqlite3"
engine = sqlalchemy.create_engine(DATABASE_URL,
    connect_args={"check_same_thread": False})
```

清单 6-29
Engine 对象

在 SQLAlchemy Core 中，`Metadata` 类的对象是 Table 对象及其关联模式构造的集合（清单 6-30）。

```python
metadata = sqlalchemy.MetaData()
```

清单 6-30
MetaData 对象

使用清单 6-31 中的代码将 booklist 表添加到 metadata 对象中。

```python
booklist = sqlalchemy.Table(
    "booklist",
    metadata,
    sqlalchemy.Column("id", sqlalchemy.Integer, primary_key=True),
    sqlalchemy.Column("title", sqlalchemy.String),
    sqlalchemy.Column("author", sqlalchemy.String),
    sqlalchemy.Column("price", sqlalchemy.Integer),
    sqlalchemy.Column("publisher", sqlalchemy.String),
)
metadata.create_all(engine)
```

清单 6-31
Table 对象

`create_all()` 方法创建 metadata 中所有可用的表。

正如我们在前几节中所做的那样，定义一个将 Database 对象注入到路径操作函数中的协程。清单 6-32 定义了 `get_db()` 协程。

```python
async def get_db():
    db = databases.Database(DATABASE_URL)
    await db.connect()
    yield db
```

清单 6-32
异步依赖函数

## Table 类方法

在我们尝试开发 FastAPI 应用及其路径操作之前，我们需要了解如何使用 Core 表达式语言执行 CRUD 操作。`sqlalchemy` 模块中的 Table 类具有用于执行插入、选择、更新和删除操作的相应方法。

`insert()` 方法返回 SQL **INSERT** 查询的字符串表示形式，该查询随后使用 `execute()` 函数运行（清单 6-33）。

```python
query = table.insert().values(field1=value1, field2=value2, ...)
db.execute(query)
```

清单 6-33
Table 类的 Insert 方法

Table 类的 `select()` 方法构造 SELECT 查询。要检索查询集中的一条或所有记录，请根据清单 6-34 中的语法使用 `fetch_one()` 或 `fetch_all()` 函数。

```python
query = table.select().where(condition)
rows = db.fetch_all(query)
row = db.fetch_one(query)
```

清单 6-34
Table 类的 Fetch 方法

`update()` 方法在内部发出与 SQL 中相同的 **UPDATE** 查询（清单 6-35）。

```python
query = table.update().where(condition).values(field1=value1, ..)
db.execute(query)
```

清单 6-35
Table 类的 Update 方法

最后，`delete()` 方法有助于形成 **DELETE** 查询（清单 6-36）。

```python
query = table.delete().where(condition)
db.execute(query)
```

清单 6-36
Table 类的 Delete 方法

这给出了数据库表操作的一般语法。当我们开发 FastAPI 应用的路径操作时，我们将看到这些函数的实际应用。

## FastAPI 路径操作

其余步骤与我们之前几节所做的相同。我们的 Pydantic 模型保持不变。让我们从 POST 操作开始。`add_book()` 函数现在是一个协程。（请注意，我们将使用与之前几节相同的 URL 端点和操作函数。）

与前面的章节一样，post 操作函数（实际上是一个协程）使用由 Pydantic 模型对象填充的响应体参数，并将其属性用作要插入的新行的值。清单 6-37 包含了 `add_book()` 协程的代码。

```python
@app.post("/books", response_model=Book)
async def add_book(b1: Book, db=Depends(get_db)):
    query = booklist.insert().values(id=b1.id, title=b1.title,
        author=b1.author, price=b1.price, publisher=b1.publisher)
    await db.execute(query)
    return "Book added successfully"
```

清单 6-37
POST 操作 – SQLAlchemy Core

请注意，对 `execute()` 的调用是异步的，因为它以 `await` 关键字为前缀。按照前面章节的方式将数据插入表中。

当收到针对 **/books** URL 的 GET 请求时，会调用 `get_books()` 协程（清单 6-38）。它仅返回通过 `select()` 方法获取的查询集。

```python
@app.get("/books", response_model=List[Book])
async def get_books(db=Depends(get_db)):
    query = booklist.select()
    return await db.fetch_all(query)
```

清单 6-38
GET 操作 – SQLAlchemy Core – 所有书籍

要从表中检索特定记录，需要将其 **id**（即表的主键）作为路径参数传递。在 `get_book()` 协程内部（清单 6-39），当调用 `select()` 方法时，**id** 成为 where 子句的条件。它会获取相应的行，并将其作为响应返回。

```python
@app.get("/books/{id}")
async def get_book(id: int, db=Depends(get_db)):
    query = booklist.select().where(booklist.c.id == id)
    return await db.fetch_one(query)
```

清单 6-39
GET 操作 – SQLAlchemy Core – 单本书籍

PUT 操作由 `update_book()` 协程处理，如清单 6-40 所示。由于我们打算更新特定记录的价格，因此其 id 作为路径参数包含在 URL 中，而新价格则作为主体参数。

```python
@app.put("/books/{id}")
async def update_book(id: int, new_price: int = Body(), db=Depends(get_db)):
    query = booklist.update().where(booklist.c.id == id).values(price=new_price)
    await db.execute(query)
    return "Book updated successfully"
```

清单 6-40
PUT 操作 – SQLAlchemy Core

`update()` 方法使用路径参数 **id** 来应用 **where** 子句中的过滤器。

最后，`del_book()` 协程被映射到 **DELETE** 操作装饰器（清单 6-41）。它从路径中解析出主键，并调用表类的 `delete()` 方法，如清单 6-41 所示。

```python
@app.delete("/books/{id}")
async def del_book(id: int, db=Depends(get_db)):
    query = booklist.delete().where(booklist.c.id == id)
```

清单 6-41
DELETE 操作 – SQLAlchemy Core

通过这种方式，在 FastAPI 应用程序中，借助 SQLAlchemy Core 表达式语言，在 SQLite 数据库上异步处理路径操作。
本节中的所有代码片段都整合在一个完整的 Python 源代码中，该源代码位于本书的代码仓库中。

## PyMongo for MongoDB

到目前为止，本章我们学习了如何使用关系数据库（以 SQLite 为例）作为 FastAPI 应用的后端。在本节中，我们将学习使用 MongoDB 数据库。

MongoDB 是一个无模式、面向文档的 **NoSQL** 数据库。它以 **BSON** 格式存储半结构化文档——这是一种类似 JSON 文档的二进制序列化格式。MongoDB 数据库中的文档是一组键值对——类似于 Python 字典对象。一个或多个这样的文档存储在一个集合中。打个比方，你可以将 MongoDB 中的集合视为关系数据库中的表，而文档则类似于基于 SQL 的关系数据库表中的单行。

MongoDB 社区版可在 [www.mongodb.com/download-center/community](http://www.mongodb.com/download-center/community) 下载并安装。
假设 MongoDB 安装在 Windows 的 e:\mongodb 文件夹中，请使用清单 6-42 中的命令从命令终端启动 MongoDB 服务器。

```bash
E:\mongodb\bin>mongod
..
waiting for connections on port 27017
```

现在，您可以通过在另一个终端中使用 Mongo 命令启动 MongoDB shell 来与 MongoDB 服务器交互：

```bash
E:\mongodb\bin>mongo
MongoDB shell version v4.0.6
connecting to: mongodb://127.0.0.1:27017/?gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("eda5ab88-8ee3-49dd-8469-1545650f68b1") }
MongoDB server version: 4.0.6
Welcome to the MongoDB shell.
For interactive help, type "help".
..
..
>
```

MongoDB 查询语言基于 JavaScript。可以使用 MongoDB 查询来添加数据库、集合和文档。

除了使用查询语法，您还可以使用名为 MongoDB **Compass** 的 GUI 工具。要开始使用它，首先与已运行的 MongoDB 服务器建立连接。图 6-2 显示了“新建连接”对话框屏幕，您需要在此处提供 **localhost** 作为主机名，**27017** 作为端口号。

![](img/537660_1_En_6_Fig2_HTML.jpg)

MongoDB Compass GUI 窗口的屏幕截图。菜单栏包含连接、视图和帮助选项。左侧面板包含新建连接、收藏夹和最近选项。右侧的新建连接屏幕包含主机名和端口的文本框、SRV 记录的滑块按钮以及身份验证的下拉菜单，底部是连接按钮。

图 6-2
MongoDB Compass

一旦成功建立连接，您将看到服务器上的数据库列表（图 6-3）。

![](img/537660_1_En_6_Fig3_HTML.jpg)

建立连接后 MongoDB Compass 窗口的屏幕截图。左侧面板在本地列下列出了主机名、集群和 MongoDB 版本。右侧的表格列出了 5 个数据库名称及其对应的存储大小、集合和索引。

图 6-3
Compass 中显示的 MongoDB 服务器上的数据库



# 对于关系数据库，我们需要使用符合 DB-API 的驱动程序模块。对于 SQLite，我们使用了 `sqlite3` 和 `aiosqlite` 模块进行异步访问。类似地，我们需要在 Python 应用程序和 MongoDB 之间使用一个接口。`PyMongo` 是 MongoDB 的官方 Python 驱动程序。可以使用 PIP 工具轻松安装它：

```bash
pip3 install pymongo
```

该模块中 `MongoClient` 类的对象用于建立与 MongoDB 服务器的连接。您可以使用清单 6-43 中的函数创建一个新的数据库及其中的集合。

```python
def get_collection():
    client = MongoClient()
    DB = "mydata"
    coll = "books"
    bc = client[DB][coll]
    yield bc
Listing 6-43
用于注入 Collection 对象上下文的函数
```

实际上，我们将使用此函数将 `Collection` 对象作为依赖项注入到 FastAPI 应用的应用路由中。
我们将使用与前几节相同的 Pydantic 模型、相同的 URL 端点和相同的路径操作函数。

`add_book()` 函数（清单 6-44）从请求体中读取 Pydantic 模型对象。PyMongo `Collection` 对象的 `insert_one()` 方法向集合中添加一个新文档。Pydantic 对象的字典表示形式作为 `insert_one()` 方法的参数。

```python
@app.post("/books")
def add_book(b1: Book, bc=Depends(get_collection)):
    result = bc.insert_one(b1.dict())
    return "Book added successfully"
Listing 6-44
POST 操作 – PyMongo
```

执行 POST 请求操作以添加三个文档。（请参考清单 6-8。）Compass GUI 显示这些文档的 JSON 表示形式，如清单 6-45 所示。

```json
{
    "_id": {
        "$oid": "63734d09d43843bf5a32f0ba"
    },
    "bookID": {
        "$numberInt": "1"
    },
    "title": "Programming Basics",
    "author": "Robert Ciesla",
    "price": {
        "$numberInt": "40"
    },
    "publisher": "Apress"
},
{
    "_id": {
        "$oid": "6373dd6376dbe609ce2a365c"
    },
    "bookID": {
        "$numberInt": "2"
    },
    "title": "Decoupled Django",
    "author": "Valentino Gag",
    "price": {
        "$numberInt": "30"
    },
    "publisher": "Apress"
},
{
    "_id": {
        "$oid": "6373e3d49f5ae7216c810ca2"
    },
    "bookID": {"$numberInt": "3"},
    "title": "Pro Python",
    "author": "Marty Alchin",
    "price": {...},
    "publisher": "Apress"
}
清单 6-45
MongoDB 文档的 BSON 表示
```

请注意，MongoDB 会自动生成 **“_id”** 作为文档的主键。

**GET /books** 请求由 `get_books()` 函数处理（清单 6-46）。它本质上返回集合中可用的文档列表，这些文档由 `find()` 方法获取。

```python
@app.get("/books", response_model=List[Book])
def get_books(bc=Depends(get_collection)):
    books = list(bc.find())
    return books
清单 6-46
GET 操作 – PyMongo – 所有书籍
```

要检索单个文档，我们在 URL 中传递其 BookID。`@app.get()` 装饰器将其捕获为路径参数。在 `get_book()` 函数内部，我们通过调用 `find_one()` 方法（清单 6-47）来检索文档，并将路径参数作为过滤器应用。

```python
@app.get("/books/{id}", response_model=Book)
def get_book(id: int, bc=Depends(get_collection)):
    """获取指定频道的所有消息。"""
    b1 = bc.find_one({"bookID": id})
    return b1
清单 6-47
GET 操作 – PyMongo – 单本书籍
```

通过这种方式，路径操作在 FastAPI 应用程序中得以实现。

### 用于 MongoDB 的 Motor

PyMongo 驱动程序不支持 `async`/`await`。MongoDB 本身提供了一个用于 MongoDB 的异步 Python 驱动程序——称为 `Motor`。它是一个基于协程的 API，用于从 `asyncio` 对 MongoDB 进行非阻塞访问。

首先，使用 PIP 在当前 Python 环境中安装 Motor：

```bash
pip3 install motor
```

Motor 包本身构建在 PyMongo 之上。可以说 Motor 是 PyMongo 的异步版本。因此，大多数 PyMongo API 都被重构以处理现代 Python 的 `async/await` 特性。
Motor 中的客户端类现在是 `AsyncIOMotorClient`，取代了 PyMongo 中的 `MongoClient`。Motor 的客户端类在实例化时不会立即连接到数据库（与 PyMongo 的情况不同）。相反，它会在你首次尝试操作时按需连接。

因此，在清单 6-48 中，我们修改了 `get_collection()` 函数，该函数将集合对象注入到操作函数中。

```python
import motor.motor_asyncio
def get_collection():
    client = motor.motor_asyncio.AsyncIOMotorClient()
    DB = "mydb"
    coll = "books"
    bc = client[DB][coll]
    yield bc
清单 6-48
使用 Motor 连接
```

我们需要对路径操作函数进行两处更改。首先，通过添加 `async` 关键字将它们变成协程；其次，在集合对象的 CRUD 方法中添加 `await`。
再次强调，我们使用与前面章节中相同的 URL 路径端点和相同的路径操作函数（现在它们变成了协程）。

POST 操作装饰器及其路径操作协程现在如清单 6-49 所示。

```python
@app.post("/books")
async def add_book(b1: Book, bc=Depends(get_collection)):
    result = await bc.insert_one(b1.dict())
    return "书籍添加成功"
清单 6-49
POST 操作 – Motor
```

类似地，`get_books()` 的 `asyncio` 兼容版本在清单 6-50 中给出：

```python
@app.get("/books", response_model=List[Book])
async def get_books(bc=Depends(get_collection)):
    books = await bc.find().to_list(1000)
    return books
清单 6-50
GET 操作 – Motor
```

这里值得注意的是，`find()` 方法返回的查询集是同步的，但对其添加 `to_list()` 后，就可以应用 `await` 关键字了。

要检索给定 ID 的单本书籍，我们编写 `get_book()` 函数，如清单 6-51 所示。

```python
@app.get("/books/{id}", response_model=Book)
async def get_book(id: int, bc=Depends(get_collection)):
    b1 = await bc.find_one({"bookID": id})
    return b1
清单 6-51
GET 操作 – Motor – 单本书籍
```

你可以看到，使用 Motor 替代 PyMongo 不需要对代码进行太多更改。

### 总结

至此，我们结束了一个关于如何使用关系型数据库和 MongoDB 作为 FastAPI 应用后端的重要讨论。与关系型数据库交互的经典方式是通过 DB-API 驱动程序。对于 SQLite 数据库的异步操作，我们学习了如何使用 aiosqlite 模块。
我们还学习了 FastAPI 如何使用 SQLAlchemy ORM 以及 SQLAlchemy Core（借助 databases 模块）处理数据库，并与 Pydantic 模型进行交互。
最后，我们讨论了在 FastAPI 应用中使用 MongoDB，包括使用 PyMongo 和 Motor 驱动程序。

## 7. 更大的应用程序

到目前为止，在本书中，我们看到 FastAPI Web 应用包含在一个单独的 Python 脚本中（通常为 main.py）。所有路径操作路由、它们各自的操作函数、模型、所有必需的导入等，都放在同一个代码文件中。
如果应用程序涉及处理多个资源，事情会变得混乱。以电商应用为例，需要对书籍和音乐专辑执行 CRUD 操作。将两个产品的所有 HTTP 操作及其模型放在一起，并不是组织应用程序代码的理想方式。

在本章中，我们将学习如何处理包含多个 API 的更大应用程序所带来的挑战。本章将解释以下主题：

*   单文件应用
*   APIRouter
*   挂载应用
*   依赖项
*   中间件
*   CORS



### 单文件应用

首先，让我们从在一个脚本中定义书籍和专辑的所有路径操作开始。应用的结构将如清单 7-1 所示。

```python
from fastapi import FastAPI
from pydantic import BaseModel

class book(BaseModel):
    id: int

class album(BaseModel):
    id: int

app = FastAPI()
@app.get("/")
async def root():
    return {"message": "主页"}

# 书籍 API 的路由
@app.get("/books")
async def get_books():
    return "pass"

@app.get("/books/{id}")
async def get_book(id: int):
    return "pass"

@app.post("/books")
async def add_book(b1: book):
    return "pass"

@app.put("/books/{id}")
async def update_book(id: int):
    return "pass"

@app.delete("books/{id}")
async def del_book(id: int):
    return "pass"

# 专辑 API 的路由
@app.get("/albums")
async def get_album():
    return "pass"

@app.get("/albums/{id}")
async def get_album(id: int):
    return "pass"

@app.post("/albums")
async def add_album(a1: album):
    return "pass"

@app.put("/albums/{id}")
async def update_album(id: int):
    return "pass"

@app.delete("albums/{id}")
async def del_album(id: int):
    return "pass"
```

清单 7-1 包含两个 API 的应用

你可以想象，随着模型及其字段结构以及函数及其各自处理逻辑的扩展，这段代码会变得多么冗长。显然，调试和维护如此冗长的代码将非常困难。

即使是 Swagger UI 文档页面看起来也非常不雅观（图 7-1）。

![一个 Swagger UI 窗口的截图，列出了书籍和专辑 API 的 get、post、get、put 和 delete 选项，全部在一个块中。](img/537660_1_En_7_Fig1_HTML.jpg)

图 7-1 单个应用中两个 API 的 Swagger UI

显然，我们需要以更结构化的方式组织代码。FastAPI 中的 `APIRouter` 类就是为此目的而设计的工具。

### 使用 `APIRouter`

使用 `APIRouter` 可以将路由分组到不同的文件结构中，从而便于管理。在较大的应用程序（如前例）中，所有路由都被整合到 `APIRouter` 的小单元中。然后，各个 `APIRouter` 会被包含到主应用程序中。

请注意，这些较小的单元并非独立的应用程序。它们可以被视为较大应用程序的一部分，是迷你版的 FastAPI 应用。所有来自各个 `APIRouter` 的路由都将成为主应用程序文档的一部分。

让我们实现这一概念，并重新组织前面应用程序中的代码。与图书资源和图书模型相关的路由存储在 `books.py` 文件中。

类似地，专辑路由和专辑模型则放在 `albums.py` 脚本中。

首先，声明一个 `APIRouter` 类的对象（它位于 `fastapi` 模块中），而不是像通常那样声明 FastAPI 类的对象（列表 7-2）。将 `prefix` 属性设置为 **“/books”**，并定义一个将出现在文档中的标签。

```python
from fastapi import APIRouter

books = APIRouter(prefix="/books", tags=["books"])
```

列表 7-2 APIRouter 类

就图书资源上的 **REST** 操作而言，`books` 这个 `APIRouter` 对象本身就是应用程序对象。因此，路径操作装饰器是 `@books.get()`、`@books.post()` 等。

将该脚本（列表 7-3）保存为 **books.py**。

```python
from fastapi import APIRouter
from pydantic import BaseModel

books = APIRouter(prefix="/books", tags=["books"])
class book(BaseModel):
    id: int

# 图书 API 的路由
@books.get("/")
async def get_books():
    return "pass"

@books.get("/{id}")
async def get_book(id: int):
    return "pass"

@books.post("/")
async def add_book(b1: book):
    return "pass"

@books.put("/{id}")
async def update_book(id: int):
    return "pass"

@books.delete("/{id}")
async def del_book(id: int):
    return "pass"
```

列表 7-3 books 路由器

请注意，代码中也包含了 Pydantic 模型 `book`。

**albums.py** 脚本（列表 7-4）与之类似。

```python
from fastapi import APIRouter
from pydantic import BaseModel

albums = APIRouter(prefix="/albums", tags=["albums"])
class album(BaseModel):
    id: int

# 专辑 API 的路由
@albums.get("/")
async def get_albums():
    return "pass"

@albums.get("/{id}")
async def get_album(id: int):
    return "pass"

@albums.post("/")
async def add_album(a1: album):
    return "pass"

@albums.put("/{id}")
async def update_album(id: int):
    return "pass"

@albums.delete("/{id}")
async def del_album(id: int):
    return "pass"
```

列表 7-4 albums 路由器

现在我们来看主 FastAPI 应用程序代码。应用程序对象在此声明。为了包含这些迷你应用程序，需要导入 `books` 和 `albums` 模块。使用这些模块中的 `APIRouter` 对象作为 `app` 对象的 `include_router()` 方法的参数。

列表 7-5 展示了 **main.py** 脚本应有的内容。

```python
from fastapi import FastAPI
import books, albums
app = FastAPI()
app.include_router(books.books)
app.include_router(albums.albums)
@app.get("/")
async def root():
    return {"message": "Home page"}
```

列表 7-5 包含路由器的主应用

运行服务器并打开 Swagger 文档页面。路径操作函数会根据每个 `APIRouter` 声明中定义的前缀标签被整齐地分组在一起。

**books** API 的路由如图 7-2 所示。

![Swagger UI 中 books API 下的 options、get、post、get、put 和 delete 的截图。](img/537660_1_En_7_Fig2_HTML.jpg)

图 7-2 books 子应用的路由

另一方面，**albums** 路由出现在另一个分组中，如图 7-3 所示。

![Swagger UI 中 albums API 下的 options、get、post、get、put 和 delete 的截图。](img/537660_1_En_7_Fig3_HTML.jpg)

图 7-3 albums 子应用的路由

### 路由器包

为了进一步优化应用结构，在应用程序文件夹内创建两个文件夹。分别命名为 `albums` 和 `books`。将 `APIRouter` 代码文件 `albums.py` 和 `books.py` 移动到 `albums` 和 `books` 文件夹中。在两个子文件夹中各放置一个空的 `__init__.py` 文件，以便 Python 将它们识别为包。

从路由器代码中移除模型声明，并将其放入各自文件夹中的 `models.py` 文件中。文件结构应如图 7-4 所示。

![文件结构图](img/537660_1_En_7_Fig4_HTML.png)

图 7-4 文件结构图



# 文件结构层次图

主应用文件夹包含 `main.py` 文件。`albums` 文件夹包含 `albums`、`models` 和 `init.py` 文件。`books` 文件夹包含 `books`、`models` 和 `init.py` 文件。

## 图 7-4
APIRouter 包的文件结构

**albums/albums.py** 文件中的代码已更改为列表 7-6 中的内容。

```python
from fastapi import APIRouter
from .models import album
albums = APIRouter(prefix="/albums",
tags=["albums"])

# 专辑 API 的路由

# 保持操作函数不变
```

列表 7-6
albums 模块

请注意，`album` 的 Pydantic 模型已移至 **albums/models.py** 文件，如列表 7-7 所示。

```python
from pydantic import BaseModel
class album(BaseModel):
    id: int
```

列表 7-7
albums 包中的 album 模型

books 包的内容遵循相同的方法。

**main.py** 的脚本（列表 7-8）略有变化，因为需要从包中导入 `APIRouter` 对象。

```python
from fastapi import FastAPI
from books import books
from albums import albums
app = FastAPI()
app.include_router(books.books)
app.include_router(albums.albums)
@app.get("/")
async def root():
    return {"message": "Home page"}
```

列表 7-8
主应用代码

挂载子应用
`APIRouter` 类帮助你将子应用包含到主 FastAPI 对象中。另一方面，如果你有两个（或更多）相互独立的应用程序，它们拥有自己的 API 和文档，你可以指定其中一个作为主应用，并挂载其他应用。

在本书前面（第 4 章，“提供静态资源”一节），我们使用了 `mount()` 函数来使静态资源在 **“/static”** 路由下可用。`StaticFiles` 类实际上就是一个子应用。我们将这个子应用挂载到主应用程序对象上，以便静态文件可供使用，尤其是在模板中。

让我们扩展这个概念，将 `albums` 和 `books` 对象挂载到主应用上。我们将保持相同的文件和文件夹结构，即 `albums` 和 `books` 包位于主应用文件夹中。

在 **albums/albums.py** 模块内部（列表 7-9），将 `books` 对象更改为一个常规的 FastAPI 对象，而不是 `APIRouter` 对象。

```python
from fastapi import FastAPI
albums = FastAPI()

# 专辑 API 的路由
@albums.get("/albums")
async def get_albums():
    return "pass"

# 在此处定义其余路径操作函数
```

列表 7-9
albums 子应用

对 **books/books.py** 文件（列表 7-10）执行相同操作。

```python
from fastapi import FastAPI
books = FastAPI()

# 图书 API 的路由
@books.get("/books")
async def get_books():
    return "pass"

# 在此处定义其余路径操作函数
```

列表 7-10
books 子应用

请注意，这两个应用都是独立的，可以独立运行。

在操作系统命令行终端中，进入 `albums` 文件夹，运行以下命令启动 albums 应用：

```shell
uvicorn albums:albums --reload
```

访问 http://localhost:8000/docs 网址，可以查看 albums 应用的文档。

类似地，在 `books` 文件夹内运行另一个独立应用 books：

```shell
uvicorn books:books –reload
```

现在，http://localhost:8000/docs 这个 URL 会显示 books 应用的 Swagger UI。

要将这些应用作为子应用挂载到主应用代码中，需要从其各自的包中导入 `albums` 和 `books` 对象，然后将它们挂载到主应用对象上（清单 7-11）。

```python
from fastapi import FastAPI
from albums import albums
from books import books
app = FastAPI()
@app.get("/stores")
async def root():
    return {"message": "Home page"}
app.mount("/albumapi", albums.albums)
app.mount("/bookapi", books.books)
```

清单 7-11
挂载子应用

运行服务器后，http://localhost:8000/docs URL 仅显示主应用的路由。albums 应用的路由现在挂载在 **“/albumapi”** 下；因此，该子应用的路由（图 7-5）现在可以通过 http://localhost:8000/albumapi/docs 访问。

![](img/537660_1_En_7_Fig5_HTML.jpg)

截图显示，顶部有服务器、album a p i，默认选项下方有 get 按钮。

图 7-5
已挂载的 albums 应用的路由

类似地，books 应用的文档现在可以在 http://localhost:8000/bookapi/docs 找到（图 7-6）。

![](img/537660_1_En_7_Fig6_HTML.jpg)

截图显示，顶部有服务器、book a p i，默认选项下方有 get 按钮。

图 7-6
已挂载的 books 子应用的路由

依赖项
FastAPI 应用中的路径操作函数在其上下文中可能需要参数来进行处理。用户通过请求 URL 本身传递路径参数和查询参数。另一方面，请求体参数则从请求体中读取，通常由 HTML 表单通过 POST 方法提交。
然而，有时路径操作函数依赖于某些其他因素。这些被称为操作的依赖项。我们需要将这些依赖项注入到函数的上下文中。FastAPI 有一个 `Depends()` 函数，其返回值作为依赖项参数被注入。
你可能还记得，我们在上一章（**第****6** **章 – 使用数据库**）中使用过这个 `Depends()` 参数。显然，每个对数据库执行 CRUD 操作的路径函数都需要连接对象。我们没有在每个函数内部本地设置连接对象，而是使用了 `get_db()` 函数并将其返回值注入到每个操作函数中。
依赖注入机制在需要跨多个路径操作使用相同代码逻辑时特别有用。它还有助于强制执行身份验证检查并确保满足要求，例如仅允许具有特定角色的用户访问等。

依赖注入示例
让我们通过这个简单的例子来理解 FastAPI 中的依赖是如何工作的。假设某个 Web 应用的服务在每周日对用户不可用。自然，当用户访问任何 URL 时，其映射的函数都需要判断当天是否是周日。与其在每个路径操作函数中都编写用于此目的的代码，更便捷的方法是编写一个函数并使用它来注入依赖项。

清单 7-12 展示了一个简单的 Python 函数，它返回一个与当前日期是星期几相对应的数字。对于周一，它返回 0；对于周日，它返回 6。

```python
def dow():
    from datetime import datetime
    dow = datetime.now().weekday()
    return dow
```

清单 7-12
依赖函数

现在，让我们在路径操作协程中将此函数用作 `Depends` 的参数（清单 7-13）。

```python
@app.get("/")
async def root(day=Depends(dow)):
    if day == 6:
        return {"message": "Service not available on Sunday"}
    return {"message": "Home page"}
```

清单 7-13
使用 Depends()

如果用户在周日访问 **“/”** 路由，他们将收到“Service not available”消息；在其他日子，应用的 JSON 响应将是 `"`Home Page`"` 消息。

将查询参数作为依赖项
依赖函数可以是一个普通函数，也可以是一个使用 `async def` 定义的协程。`async` 依赖项可以从 async 路径操作函数或普通路径操作函数中调用。同样，普通依赖项也可以从 async 以及普通路径操作函数中调用。

在示例中（清单 7-14），FastAPI 应用有两个路由，分别用于获取人员列表和员工列表。列表的范围由一个依赖函数 `properties()` 决定，该函数使用 `async` 关键字定义。

```python
async def properties(x: int, y: int):
    return {"from": x, "to": y}
```

清单 7-14
带参数的依赖函数



# FastAPI 依赖项和中间件

## 依赖项

此协程返回的字典对象将查询参数注入到 `get_persons()` 操作函数中（清单 7-15）。

```python
from fastapi import Depends, FastAPI
app = FastAPI()
persons=[
    {"name": "Tom", "age": 20},
    {"name": "Mark", "age": 25},
    {"name": "Pam", "age": 27}
]
@app.get("/persons/")
async def get_persons(params: dict = Depends(properties)):
    return persons[params['from']:params['to']]
Listing 7-15
参数化依赖注入
```

在收到客户端对 **“/persons/”** URL 路径的请求后，FastAPI 会解析依赖项，以提供 x 和 y 作为查询参数。请查看图 7-7 中 `get_persons()` 函数的文档。

![](img/537660_1_En_7_Fig7_HTML.jpg)

Swagger UI 中 persons api 的 get 窗口截图。在参数下，x 整数的值为 1，y 整数的值为 3。

图 7-7
将查询参数作为依赖项

FastAPI 返回 `persons[x:y]` 的一个切片列表。假设我们提供值 x=1 和 y=3，Swagger UI 构建的请求 URL 将是 http://localhost:8000/persons/?x=1&y=3（图 7-8）。

![](img/537660_1_En_7_Fig8_HTML.jpg)

Swagger UI 中响应窗口的截图。顶部是包含 3 行的 curl 部分，其下方是请求 URL。服务器响应代码为 200。响应体包含两个名字，Mark 和 Pam，他们的年龄分别是 25 和 27。

图 7-8
注入了查询参数的 Swagger UI

相同的依赖项也被用于将列表索引注入到 `get_employees()` 函数中，如清单 7-16 所示。

```python
employees=[
    {"name": "Tom", "salary": 20000},
    {"name": "Mark", "salary": 25000},
    {"name": "Pam", "salary": 27000}
]
@app.get("/employees/")
async def get_employees(params: dict = Depends(properties)):
    return employees[params['from']:params['to']]
Listing 7-16
Depends() 注入查询参数
```

实际上，这展示了使用依赖函数的主要目的，因为相同的代码逻辑被用于两个路径操作。

## 参数化依赖函数

依赖函数与任何其他普通的 Python 函数一样，在其声明中可能有一个或多个参数。你甚至可能有一个自身依赖于另一个函数的依赖函数。

API 通常通过授权密钥分发给用户。在登录时，用户提供密钥以及身份凭证，例如 ID 和密码。在示例中（清单 7-17），**“/”** 路由将这些值作为 cookies 添加到服务器的响应中。

```python
from fastapi import FastAPI, Request, Depends
from fastapi.responses import Response
app = FastAPI()
@app.get("/")
async def index(request:Request, response: Response):
    response.set_cookie(key="user", value="admin")
    response.set_cookie(key="api_key", value="abcdef12345")
    return {"message":"Home Page"}
清单 7-17
插入 Cookie 的路径操作
```

当客户端请求 GET 操作以获取对象列表时，
应用程序会验证 API 密钥是否已设置。为此，我们在
清单 7-18 中定义了一个
`credentials()`
函数。

```python
def credentials(request):
    dct=request.cookies
    try:
        return dct['api_key']
    except:
        return None
清单 7-18
参数化依赖函数
```

由于此验证对于应用程序中的每个
操作都是必需的，因此 `credentials()` 函数成为了
依赖项。请注意，此函数需要 Request 对象作为
参数来获取 **'api_key'** cookie。该参数
由路径操作函数传递给它，如清单 7-19 所示。

```python
persons=[
    {"name": "Tom", "age": 20},
    {"name": "Mark", "age": 25},
    {"name": "Pam", "age": 27}
]
@app.get("/persons/")
async def get_persons(key=Depends(credentials(Request))):
    if key==None:
        return {"message":"API key not validated"}
    else:
        return persons
清单 7-19
由 Depends() 注入的 Cookie
```

如果在未注册 **api_key** cookie 的情况下访问 http://localhost:8000/persons URL，
浏览器会显示“API key not validated”
消息。但是，如果设置了 cookie，则会渲染人员列表
（清单 7-20）。

```json
[
    {
        "name": "Tom",
        "age": 20
    },
    {
        "name": "Mark",
        "age": 25
    },
    {
        "name": "Pam",
        "age": 27
    }
]
清单 7-20
Cookie 验证后的响应
```

使用类作为依赖项

除了使用函数（普通函数或异步函数），还可以使用类。让我们将
`properties()`
函数转换为一个 properties 类，并将其用作依赖项（清单 7-21）。

```python
class properties:
    def __init__(self, x:int, y:int):
        self.x=x
        self.y=y
清单 7-21
依赖类
```

要将其用作依赖项，请将类名作为参数传递给
`Depends()`
函数（清单 7-22）。

```python
@app.get("/persons/")
async def get_persons(params: properties = Depends(properties)):
    return persons[params.x:params.y]
清单 7-22
使用类进行依赖注入
```

请注意，`Depends()` 函数现在返回的是
properties 类的一个对象，而不是之前示例中的 `dict`。实例变量 x 和 y 用于对 persons 列表进行切片。
您也可以使用可调用类作为依赖项。在 Python 中，
可调用类是指重写了 `__call__()` 方法（Python 的
魔术方法之一）的类。因此，此类类的对象表现为
可调用对象，即函数。

让我们像清单 7-23 那样修改 properties 类。

```python
class properties:
    def __call__(self, x:int, y:int):
        self.x=x
        self.y=y
        return self
清单 7-23
可调用类作为依赖项
```

在操作函数内部，清单 7-24 中的 `Depends()` 函数使用
此类的对象作为参数。

```python
@app.get("/persons/")
async def get_persons(params: properties = Depends(properties())):
    return persons[params.x:params.y]
@app.get("/employees/")
async def get_employees(params: properties = Depends(properties())):
    return employees[params.x:params.y]
清单 7-24
使用可调用对象作为依赖项
```

数据库会话依赖项

在上一章（**第****6****章 – 使用
数据库**）中，我们使用了依赖注入来使
数据库上下文可用于
操作函数。

上一章“SQLAlchemy”部分中 GET 操作的代码
在此重复（清单 7-25）。

```python
def get_db():
    db = session()
    try:
        yield db
    finally:
        db.close()
@app.get('/books', response_model=List[Book])
def get_books(db: Session = Depends(get_db)):
    recs = db.query(Books).all()
    return recs
清单 7-25
生成器函数作为依赖项
```

为了从数据库表中获取记录，
`get_books()`
函数需要
数据库会话对象。它在此处由 `get_db()` 函数
注入。
`get_db()`
依赖函数看起来像一个
普通的 Python 函数。但是，它没有使用 `return`，而是使用了
`yield`
语句。尽管 `yield` 与
`return` 类似，都会向调用环境返回一个值，但两者之间存在一个
主要区别。`yield` 语句
返回一个生成器对象，但不会退出函数。这允许执行
某些清理操作，例如在路径操作发送其响应后关闭连接。

依赖函数也可以在 Python 的
上下文管理器语法中使用 `yield`，如清单 7-26 所示。

```python
def get_db():
    with session() as db:
        yield db
清单 7-26
使用上下文管理器的依赖项
```

装饰器中的依赖项

有时，依赖函数的返回值
不需要注入到操作函数中。但是，您仍然
需要解析该依赖项。换句话说，
依赖函数必须在路径操作之前执行。
为此，请在路径装饰器中声明依赖项。

例如，您想确保客户端请求包含一个
特定的自定义标头。如果未检测到所需的标头，依赖函数（清单 7-27）会引发
异常。

```python
async def verify_header(X-Web-Framework: str = Header()):
    if X-Web-Framework != "FastAPI":
        raise HTTPException(status_code=400, detail="Invalid Header")
清单 7-27
插入标头的路径操作
```

请注意，此函数不返回任何值。因此，它不会
在操作函数中注入任何参数。但是，我们可以通过在装饰器本身中定义 `Depends()` 参数
来强制解析此依赖项，如清单 7-28 所示。

```python
from fastapi import Depends, FastAPI, Header, HTTPException
app = FastAPI()
@app.get('/books', dependencies=[Depends(verify_header)])
def get_books(db: Session = Depends(get_db)):
    recs = db.query(Books).all()
    return recs
清单 7-28
带有依赖项的装饰器
```

如果有多个依赖项，可以将它们
放在一个列表中。虽然这适用于给定的路径操作，但您完全可以
在应用程序的所有路由上强制执行全局依赖项。为此，请在 FastAPI 对象构造函数中使用 `Depends()` 作为
参数（清单 7-29）。

```python
app = FastAPI(dependencies=[Depends(verify_header)])
@app.get('/books')
def get_books(db: Session = Depends(get_db)):
    recs = db.query(Books).all()
    return recs
清单 7-29
全局依赖项
```

在后续章节中，我们将了解如何应用依赖项来
在 FastAPI 应用程序中强制执行安全要求和身份验证。

## 中间件

中间件是一个函数，它在每个 HTTP 请求被相应的路径操作函数处理之前拦截该请求。如果需要，该函数可以使用请求来执行某些处理。然后，请求对象被传递给路径操作函数。中间件还可以在响应被渲染之前修改它。
中间件函数由 `@app.middleware ("http")` 装饰。它接收两个参数。第一个是客户端请求，第二个是 `call_next`
函数。
`call_next` 函数将请求传递给
预期的路径操作函数。其响应可能会在返回给客户端之前被中间件操纵。

简单示例（清单 7-30）展示了中间件的工作原理。该代码只有一个路由 "/"，用于显示 Hello World 消息。`add_header()` 函数拦截请求，在控制台打印一条文本消息，并将请求传递给路径操作函数。在渲染响应之前，它会添加一个 **X-Framework** 响应头。

```python
from fastapi import FastAPI, Request, Header
from typing import Optional
app = FastAPI()
@app.middleware("http")
async def add_header(request: Request, call_next):
    print ("操作函数执行前，中间件输出的消息")
    response = await call_next(request)
    response.headers["X-Framework"] = "FastAPI"
    return response
@app.get("/")
async def index(X_Framework: Optional[str] = Header(None)):
    return {"message":"Hello World"}
清单 7-30
自定义中间件
```

如果你查看应用的文档，服务器的响应会显示中间件插入的标头（图 7-9）。

![](img/537660_1_En_7_Fig9_HTML.jpg)

中间件服务器响应的截图。响应体包含消息 "hello world"。响应头包括 content-length、content-type、date、server 和 x-framework。状态码为 200。

图 7-9
中间件插入的标头

以下中间件已集成到 FastAPI 库中：

*   **HTTPSRedirectMiddleware**：
    强制所有传入请求必须为 https 或 wss。任何对 http 或 ws 的传入请求都将被重定向到安全方案。

*   **TrustedHostMiddleware**：
    确保所有传入请求都设置了正确的 Host 标头，以防止 HTTP Host 标头攻击。

*   **GZipMiddleware**：
    为任何在 Accept-Encoding 标头中包含 "gzip" 的请求处理 GZip 响应。

## CORS

术语 CORS 代表**跨域资源共享**。想象一个场景：运行在 [`www.xyz.com`](http://www.xyz.com) 上的某个前端应用试图与运行在 [`www.abc.com`](http://www.abc.com) 上的后端应用通信。这里，前端和后端应用位于不同的“源”上。浏览器通常会限制此类跨域请求。FastAPI 的 **CORSMiddleware** 使得接受来自应用中白名单的特定域的 URL 请求成为可能。

要为 FastAPI 应用配置 CORS，请导入 `CORSMiddleware` 并指定允许的源（清单 7-31）。

```python
from fastapi.middleware.cors import CORSMiddleware
origins = [
    "http://localhost"
]
app.add_middleware(
    CORSMiddleware,
    allow_origins=origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
清单 7-31
使用 CORSMiddleware
```

默认情况下，Uvicorn 服务器在 localhost 的 8000 端口接受传入请求。允许的源列表仅为 localhost（未指定端口意味着默认为 80）。

清单 7-32 中的 FastAPI 应用只有一个 **“/”** 路由。

```python
from fastapi import FastAPI
app = FastAPI()
@app.get("/")
async def main():
    return {"message": "Hello World"}
清单 7-32
FastAPI 应用
```

当然，该应用在 localhost:8000 的 Uvicorn 服务器上运行良好。但我们希望从 localhost:80 域向其 **“/”** URL 发送请求。

为此，请在 **Apache** 服务器的 Web 根目录下创建一个简单的 HTML 脚本（**hello.xhtml**，如清单 7-33 所示）。

```html
点击这里
清单 7-33
允许源的前端
```

在你的 FastAPI 应用运行时，启动 Apache 服务器并访问 http://localhost:80/hello.xhtml。点击超链接。浏览器将被重定向到 http://localhost:8000/，即你的 FastAPI 应用的 URL。你将看到 Hello World 消息显示出来。

## 总结

本章解释了 FastAPI 的一些非常重要的特性。我们学习了如何使用 APIRouter 构建大规模应用。我们还深入探讨了依赖项和中间件的概念。
下一章将讨论 FastAPI 的一些更高级的特性。这包括 **WebSockets**、**GraphQL** 等。
