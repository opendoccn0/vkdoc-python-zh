
# 3. 请求体

在上一章中，您学习了 FastAPI 如何处理客户端 GET 请求 URL 中包含的路径和查询参数。在本章中，您将了解如何将所需数据作为客户端 HTTP 请求的请求体部分包含进来。

我们将涵盖以下主题：

*   POST 方法
*   请求体参数
*   使用 Pydantic 的数据模型
*   模型配置
*   Pydantic 字段
*   验证
*   嵌套模型

## POST 方法

网页浏览器软件只能通过 GET 方法发送请求。我们知道，GET 请求用于检索 HTTP 服务器上的一个或多个资源。请求 URL 中的路径和/或查询参数充当过滤器，用于获取特定资源的数据。

使用 GET 方法通过 HTTP 进行客户端-服务器交互存在某些缺点。首先，它不太安全，因为 URL 及其参数数据会显示在浏览器的地址栏中。其次，通过 GET 请求可以发送到服务器的数据量是有限制的（而且这个限制也不大——只有几千字节！）。此外，要发送的数据必须仅能用 ASCII 字符表示。这意味着任何二进制数据（如图像）都不能成为 GET 请求的一部分。

为了发送在服务器上创建新资源的请求，HTTP 协议要求使用 **POST** 方法。新资源所需的数据被打包在 POST 请求的正文中。这有两个目的。正文部分不会显示在浏览器的地址栏中；因此，这是一种更安全的方法。其次，没有大小限制，并且原始二进制数据也可以成为 HTTP 请求正文的一部分。

由于无法直接使用网页浏览器发起 POST 请求，我们必须寻找其他方法。我们可以使用 HTTP 客户端，例如 **Curl** 命令行工具来发送 POST 请求。以下是一个典型的 Curl POST 命令示例：

```bash
curl -i -H "Content-Type: application/json" -X POST -d "{\"prodId\":\"1\",\"prodName\":\"Ceiling Fan\", \"price\":\"2000\", \"stock\":\"50\" }"  http://localhost:8000/product
```

请注意，我们需要使用 **-X** 选项显式设置 POST 方法（请记住，默认的 HTTP 方法是 GET）。**-d** 选项后面跟着 JSON 格式的参数及其值。这些数据填充了 HTTP 请求的正文。

我们也可以使用某些基于 Web 的工具，例如 **Postman** 应用或 **Swagger UI** 来实现此目的，或者制作一个 HTML 表单，通过 POST 方法提交数据来发送请求。

我们现在已经相当熟悉 Swagger UI 了。在本章中，我们将继续使用它来理解 FastAPI 如何处理 HTTP 正文中的数据。在后续章节中，我们将处理 HTML 表单数据。

## 正文参数

在 FastAPI 应用中，POST 请求由 `@app.post()` 装饰器处理。路径操作装饰器需要一个强制性的路径字符串参数。（如果 URL 包含任何路径参数，它们的占位符标识符可能会出现在路径字符串中，正如我们在前一章所学到的。）

ASGI 服务器将请求的上下文数据传递给在 `@app.post()` 装饰器下方定义的协程函数（我们称之为操作函数）。它包含请求对象和正文数据。

正文数据的每个参数值都会传递给操作函数定义中声明的相应 **Body** 参数。Body 参数是 FastAPI 中 `Body` 类的一个对象（类似于 `Path` 和 `Query` 类）。

为了处理前面提到的 Curl 命令发起的 POST 请求，让我们在 POST 装饰器下定义 `addnew()` 操作函数。

```python
from fastapi import FastAPI, Body, Request
app = FastAPI()
@app.post("/product")
async def addnew(request: Request, prodId: int = Body(), prodName: str = Body(), price: float = Body(), stock: int = Body()):
    product = {'Product ID': prodId, 'product name': prodName, 'Price': price, 'Stock': stock}
    return product
```

`addnew()` 函数使用 Body 参数定义——`prodId`、`prodName`、`price` 和 `stock`。它们实际上是 `Body` 类的对象。`Body` 类构造函数的所有参数都是可选的。

运行上述 FastAPI 代码并在 localhost 上启动 Uvicorn 服务器。然后打开一个命令终端并发出前面提到的 POST Curl 命令。终端返回了 `addnew()` 函数的 JSON 响应以及 HTTP 头部。

Swagger UI 比 Curl 工具更方便使用，尤其是在测试 FastAPI 应用路由的响应时。因此，在服务器运行时，使用网页浏览器访问 http://localhost:8000/docs 链接。

![](img/537660_1_En_3_Fig1_HTML.jpg)

没有参数和请求体的 POST 代码片段包含一个键值对列表：产品 ID、产品名称、价格和库存。

图 3-1 Swagger UI 中的正文参数

由于 `addnew()` 函数的定义中没有路径或查询参数，因此参数列表为空。但是，它下方的请求体部分确实显示了正文参数。为它们分配我们在 Curl 示例中使用的值，并检查服务器的响应。Curl 命令的构造、头部和服务器的响应与使用 Curl 命令时完全相同。

`Body` 类构造函数的参数与我们用于 `Path` 和 `Query` 构造函数的参数类似。在上一章中，我们使用了数字和字符串验证标准以及元数据参数。它们也可以与 Body 参数一起使用。

## 使用 Pydantic 的数据模型

当一个函数定义有很多参数时，在调用时传递这么多参数会变得非常笨拙。在上一节中，我们使用四个 Body 参数（`prodID`、`prodName`、`price` 和 `stock`）定义了 `addnew()` 函数。在其他场景中，参数可能会更多。

一种解决方法是声明一个类（例如 **Product**），该类具有与之前相同的属性，并将其对象用作参数。然而，这又带来了另一个问题：在函数内部处理参数值之前，需要验证参数值。

**Pydantic** 库正是为了解决这个问题。正如我们在第一章中提到的，Pydantic 是一个数据建模、验证和解析库。FastAPI 广泛使用 Pydantic，例如声明用于填充 HTTP 请求体的数据模型，以及在数据库（包括 SQL 和 NoSQL 类型）上高效执行 **CRUD** 操作。

### dataclasses 模块

Pydantic 库的核心功能源于 `BaseModel` 类。从某种程度上说，它类似于 Python 标准库自 3.7 版本起引入的 `dataclasses` 库。

当一个 Python 类的对象被 `@dataclass` 装饰器修饰后，它便成为了一个数据容器。该装饰器会自动为用户类生成 `__init__()` 构造函数，并插入 `__repr__()` 方法用于对象的字符串表示。

被 `@dataclass` 修饰的 `Product` 类声明如下：

```python
from dataclasses import dataclass
@dataclass
class Product:
    prodId: int
    prodName: str
    price: float
    stock: int
```

`@dataclass` 装饰器还会生成诸如 `__eq__()` 之类的魔术方法以实现布尔运算符，并通过 `asdict()` 和 `astuple()` 方法提供类属性的字典和元组表示。

然而，`dataclasses` 模块不具备数据验证机制。因此，无法在运行时对对象数据强制实施模式约束。

这正是 Pydantic 的 `BaseModel` 类发挥作用的地方。

### BaseModel

Pydantic 库功能的核心是 `BaseModel` 类。一个以 `BaseModel` 为父类的类，其作用与 `dataclass` 一样，可作为数据容器。此外，我们还可以对类的属性应用某些自定义的验证标准。

以下是基于 `BaseModel` 声明 `Product` 模型的示例：

```python
from pydantic import BaseModel
class Product(BaseModel):
    prodId: int
    prodName: str
    price: float
    stock: int
```

该类从 `BaseModel` 继承了 `schema_json()` 方法，该方法可以渲染其 JSON 表示。

在探索 Pydantic 的验证功能之前，我们先看看它如何影响 FastAPI 代码。

### Pydantic 模型作为参数

让我们在 FastAPI 代码的 `addnew()` 操作函数中声明一个 `Product` 类型的参数。请查看以下脚本：

```python
from fastapi import FastAPI
from pydantic import BaseModel
class Product(BaseModel):
    prodId: int
    prodName: str
    price: float
    stock: int
app = FastAPI()
@app.post("/product/")
async def addnew(product: Product):
    return product
```

一旦 FastAPI 发现操作函数有一个 Pydantic 模型参数，请求体就会被模型类中的属性填充——在我们的例子中，就是 `Product` 类。类的规范也有助于 Swagger UI 生成 Product 模式。

通常，POST 方法用于在集合中添加新资源。因此，让我们像代码清单 3-8 那样，维护一个包含所有 `Product` 对象的列表（`productlist`）。每次执行 POST 操作时，该对象都会被追加到列表中。相应地，我们需要修改 `addnew()` 操作函数的定义。

```python
productlist = []
@app.post("/product/")
async def addnew(product: Product):
    productlist.append(product)
    return productlist
```

使用 Swagger UI 的 Web 界面添加几个 Product 对象，并检查服务器的响应，结果如图 3-3 所示。

![](img/537660_1_En_3_Fig3_HTML.jpg)

带有请求体的代码片段包含产品 ID、产品名称、价格和库存的键值对项目列表。响应详情和标头位于底部。

图 3-3 使用 Pydantic 模型的服务器响应

一旦模型被传递，其属性就可以在操作函数内部被访问和修改。在这里，我们希望对价格大于 5000 的商品征收 10% 的税。以下是如何修改 `addnew()` 函数以实现此目的：

```python
@app.post("/product/")
async def addnew(product: Product):
    dct = product.dict()
    price = dct['price']
    if price > 5000:
        dct['price'] = price + price * 0.1
    product.price = dct['price']
    productlist.append(product)
    return productlist
```



## 模型配置

`BaseModel` 的 `Config` 属性有助于控制模型的行为。它实际上是 `BaseConfig` 类的一个对象。此配置功能有多种用途。例如，`max_anystr_length` 决定了模型字符串属性的最大长度。你还可以指定是否希望字符串始终以大写或小写形式出现。如果需要，可以将 `anystr_upper` 和/或 `anystr_lower` 设置为 `True`。

一个很酷的 `Config` 设置是包含一个 `schema_extra` 属性（代码清单 3-10）。其值是一个字典对象，提供了模型对象的一个有效示例。这作为模型 JSON 模式文档中的附加信息。

在 `Config` 中定义了 `schema_extra` 的 `Product` 模型在代码清单 3-10 中被重写。

```python
from pydantic import BaseModel
class Product(BaseModel):
    prodId: int
    prodName: str
    price: float
    stock: int

    class Config:
        schema_extra = {
            "example": {
                "prodId": 1,
                "prodName": "Ceiling Fan",
                "price": 2000,
                "stock": 50
            }
        }
```

代码清单 3-10
Config 类

当 Swagger 界面生成 Product 模式时，此示例数据会出现在其中，如图 3-4 所示。

![图 3-4](img/537660_1_En_3_Fig4_HTML.jpg)

代码片段包含产品 ID（整数）、产品名称（字符串）、价格（数字）和库存（整数）的键值对数据类型列表。

图 3-4
示例模式

### orm_mode

Pydantic 模型内部的 `Config` 类有一个重要的属性，叫做 **orm_mode**。如果将其设置为 True，则可以从任何 ORM 模型实例创建 Pydantic 模型。

术语 ORM 代表 **对象关系映射器**。它用于一种编程技术，将 SQL 数据库中的表结构与用 Python 等面向对象语言声明的类进行映射。**SQLAlchemy** 是 Python 最流行的 ORM 库之一。其主要优势在于，我们可以通过编程方式与数据库交互，而无需执行原始 SQL 查询。

如果我们将 `orm_mode` 属性设置为 True，则可以从 ORM 类的实例（例如继承自 SQLAlchemy 的 `declarative_base` 类的实例）构建模型。

在我们的 Product 模型中，让我们包含 `orm_mode` 配置属性（清单 3-11）。

```python
from pydantic import BaseModel
class Product(BaseModel):
    prodId: int
    prodName: str
    price: float
    stock: int

    class Config:
        orm_mode = True
```

代码清单 3-11
启用 ORM 模式

接下来，我们将声明一个 SQLAlchemy 模型（清单 3-12）以匹配 Pydantic 模型结构。

```python
from sqlalchemy import Column, Integer, Float, String
from sqlalchemy.ext.declarative import declarative_base
Base = declarative_base()
class ProductORM(Base):
    __tablename__ = 'products'
    prodId = Column(Integer, primary_key=True, nullable=False)
    prodName = Column(String(63), unique=True)
    price = Column(Float)
    stock = Column(Integer)
```

代码清单 3-12
SQLAlchemy 模型

Pydantic 的 `BaseModel` 的 `from_orm()` 方法允许从 ORM 模型对象构建模型实例。清单 3-13 展示了此方法的用法。

```python
prod_alchemy = ProductORM(
    prodId=1,
    prodName='Ceiling Fan',
    price=2000,
    stock=50
)
product = Product.from_orm(prod_alchemy)
```

代码清单 3-13
来自 SQLAlchemy 的 Pydantic 模型

这里，`prod_alchemy` 被初始化，并作为参数传递给 `from_orm()` 方法，以获取 product 作为 Pydantic 模型的对象。

反之，Product BaseModel 的实例可以被解析为 `ProductORM` 模型的实例。`BaseModel` 有一个 `dict()` 方法，返回其字典表示。这个字典被解包到 ORM 对象中，如清单 3-14 所示。

```python
product = Product(prodId=2, prodName='LED Bulb', price=250, stock=50)
prod_alchemy = ProductORM(**product.dict())
```

代码清单 3-14
来自 Pydantic 的 SQLAlchemy 模型

我们将在本书后面讨论如何使用 REST API 使用 SQL 数据库时，再回到 Pydantic 和 SQLAlchemy 模型之间的这种接口。

## Pydantic 字段

FastAPI 中的模型只是一个继承自 Pydantic 的 `BaseModel` 的 Python 类。其类属性成为模型中的字段。前面部分使用的 Product 模型在声明模型中的字段时，使用 Python 的内置数据类型作为类型提示。typing 模块中包含集合数据类型类型提示的数据类型也可以使用。因此，我们可以将 Pydantic 字段声明为 `typing.List`、`typing.Tuple` 和 `typing.Dict` 类型。

让我们定义一个 Student 模型。字段 `StudentID` 和 `name` 分别是 `int` 和 `str` 类型。在清单 3-15 中，我们声明了一个 `typing.Dict` 类型的 marks 字段来存储各科成绩。

```python
from pydantic import BaseModel
from typing import Dict
class Student(BaseModel):
    StudentID: int
    name: str
    subjects: Dict[str, int]
```

代码清单 3-15
带有 Dict 字段的 Pydantic 模型

在 FastAPI 代码（清单 3-16）中，Student 模型被用作 POST 操作函数的参数。

```python
from fastapi import FastAPI
from pydantic import BaseModel
from typing import Dict
class Student(BaseModel):
    StudentID: int
    name: str
    subjects: Dict[str, int]

app = FastAPI()
@app.post("/student")
async def addnew(student: Student):
    return student
```

代码清单 3-16
带有 Student 模型的 FastAPI 应用

可以通过在 Swagger 工具的界面中输入请求体的值来测试 URL http://localhost8000/student，如图 3-5 所示。

![图 3-5](img/537660_1_En_3_Fig5_HTML.jpg)

无参数和请求体的 postcode 片段包含一个键值对列表项：学生 ID、姓名和科目——数学 90、物理 89 和计算机科学 95。

图 3-5
请求体中的 Student 模型

Pydantic 字段的行为可以通过使用 `Field()` 函数进行自定义。它具有与 `Path()`、`Query()` 和 `Body()` 函数相同的属性。对于数字字段，可以应用 `gt, ge, lt, le` 验证标准。要限制字符串字段的长度，有 `min_length` 和 `max_length` 属性。字符串模式可以通过 `regex` 属性进行验证。您可以参考路径参数验证部分中的示例，同样在字段上实现。

除了 Python 的标准数据类型和 typing 模块中的数据类型之外，Pydantic 库还定义了自己的类型。

**HttpUrl**：此字段本质上是一个字符串，内置了对 URL 方案的验证。HttpUrl 类型接受 HTTP 和 HTTPS 方案。它需要一个 TLD（顶级域名）和主机，允许最大长度为 2083 个字符。

`AnyUrl` 类型允许任何方案（不需要 TLD，但需要主机）。FileUrl 字段用于存储文件 URL，不需要主机。

**EmailStr**：它也是一个字符串，并且必须是有效的电子邮件地址。电子邮件字符串表示的验证需要安装 `email-validator` 模块。

**SecretStr**：此数据类型主要用于存储密码或任何其他不应出现在日志或回溯中的敏感信息。转换为 JSON 时，它将格式化为 '**********'。

**Json**：Pydantic 加载原始 JSON 字符串，而不是 Json 类型的字段。您也可以使用它根据 Json 参数化的类型，将加载的对象解析为另一种类型。

## 验证

Pydantic 最重要的特性是能够在将输入数据传递给操作函数之前对其进行验证。它对所有数据类型都内置了验证规则——包括标准类型、来自 `typing` 模块的类型，以及 Pydantic 自身的数据类型。

在示例（清单 3-17）中，`Employee` 模型实现了前面解释过的 Pydantic 数据类型。

```python
from fastapi import FastAPI
from pydantic import BaseModel, SecretStr, HttpUrl, Json
from typing import Dict
class Employee(BaseModel):
    ID: str
    pwd: SecretStr
    salary: int
    details: Json
    FBProfile: HttpUrl

app = FastAPI()
@app.post("/employee")
async def addnew(emp: Employee):
    return emp
```

`addnew()` 函数在 Swagger 界面中执行，请求体填充了清单 3-18 所示的数据。

```json
{
    "ID": "A001",
    "pwd": "asdf",
    "salary": 25000,
    "details": "{\"Designation\": \"Manager\", \"Branch\": \"Mumbai\"}",
    "FBProfile": "https://www.facebook.com/dummy.employee/"
}
```

代码清单 3-18
示例员工数据

服务器的响应如清单 3-19 所示，密码字段被星号屏蔽。

```json
{
    "ID": "A001",
    "pwd": "**********",
    "salary": 25000,
    "details": {
        "Designation": "Manager",
        "Branch": "Mumbai"
    },
    "FBProfile": "https://www.facebook.com/dummy.employee/"
}
```

代码清单 3-19
验证后的响应

然而，如果 `details` 字段的 JSON 值有误，由于 Pydantic 的内置验证，服务器响应会指出原因（清单 3-20）。

```json
{
    "detail": [
        {
            "loc": [
                "body",
                "details"
            ],
            "msg": "JSON object must be str, bytes or bytearray",
            "type": "type_error.json"
        }
    ]
}
```

代码清单 3-20
JSON 验证失败的错误响应

类似地，如果 URL 验证失败，服务器响应会显示相应的错误消息。请查看清单 3-21。

```json
{
    "detail": [
        {
            "loc": [
                "body",
                "FBProfile"
            ],
            "msg": "invalid or missing URL scheme",
            "type": "value_error.url.scheme"
        }
    ]
}
```

代码清单 3-21
URL 验证失败的响应

### 自定义验证

除了内置验证之外，您还可以提供自己的验证。我们需要使用 Pydantic 中的 `@validator` 装饰器。

在前一个示例使用的 `Employee` 模型中，我们有一个字符串类型的 `ID` 字段。让我们对其允许的值施加一个条件。要求该字符串只能包含字母数字字符。如果任何字符是非字母数字的，验证应该失败，并生成适当的错误消息（清单 3-22）。

Python 的字符串类具有 `isalnum()` 方法，如果字符串中的任何字符是非字母数字的，则返回 `False`。我们在 `Employee` 类内部定义的静态函数中使用相同的方法。该方法由 `@validator` 装饰器装饰。清单 3-22 显示了 `Employee` 模型的新版本。

```python
class Employee(BaseModel):
    ID: str
    pwd: SecretStr
    salary: int
    details: Json
    FBProfile: HttpUrl

    @validator('ID')
    def alphanum(cls, x):
        if x.isalnum() == False:
            raise (ValueError('Must be alphanumeric'))
```

代码清单 3-22
使用 @validator 装饰器

为了测试验证，将 **#001** 作为 `ID` 字段的值。Uvicorn 服务器的响应（清单 3-23）会抛出 `ValueError`，并附带前面代码中提到的错误消息。

```json
{
    "detail": [
        {
            "loc": [
                "body",
                "ID"
            ],
            "msg": "Must be alphanumeric",
            "type": "value_error"
        }
    ]
}
```

代码清单 3-23
自定义验证错误消息



## 嵌套模型

由于 Pydantic 模型实际上是 Python 类，我们总是可以通过将模型的一个属性（字段）定义为已定义模型类的对象来构建类的层次结构。清单 3-24 示意性地表示了模型的嵌套。

```
ModelA:
..
..
ModelB:
ID:int
a1=ModelA
..
```

`ModelB` 类的 `a1` 字段是 `ModelA` 类的对象，`ModelA` 类必须事先定义。

让我们构建一个更真实的模型嵌套结构。`Products` 模型除了 `ProductID`、`Name` 和 `price` 之外，还有一个 `supplier` 字段。它是 `Suppliers` 模型对象的列表（因为一种产品可能由多个供应商处理）。

因此，我们首先定义 `Suppliers` 模型，如清单 3-25 所示。

```
from pydantic import BaseModel
class Suppliers(BaseModel):
    supplierID: int
    supplierName: str
```

`Products` 模型的一个字段是 `Suppliers` 的列表（清单 3-26）。

```
from typing import List
class Products(BaseModel):
    productID: int
    productName: str
    price: int
    supplier: List[Suppliers]
```

此外，我们为 `Customers` 创建一个模型（清单 3-27）。除了客户的 ID 和名称之外，该模型还定义了一个 `products` 字段，该字段又是 `Products` 模型对象的列表。当 FastAPI 收到 POST 请求时，让我们使用顶层的 `Customers` 模型来填充请求体。

```
class Customers(BaseModel):
    custID: int
    custName: str
    products: List[Products]
from fastapi import FastAPI
app = FastAPI()
@app.post("/customer")
async def getcustomer(c1: Customers):
    return c1
```

请求体填充了客户详细信息。假设购买了两个产品。每个产品的详细信息都来自 `Products` 模型。每个产品都有一个供应商列表，其字段来自 `Customers` 模型。

使用清单 3-28 中的示例数据来测试调用 `getcustomer()` 操作函数的 **/customer** 路由。

```
{
    "custID": 1,
    "custName": "C1",
    "products": [
        {
            "productID": 1,
            "productName": "P1",
            "price": 100,
            "supplier": [
                {
                    "supplierID": 1,
                    "supplierName": "S1"
                },
                {
                    "supplierID": 2,
                    "supplierName": "S2"
                }
            ]
        },
        {
            "productID": 2,
            "productName": "P2",
            "price": 200,
            "supplier": [
                {
                    "supplierID": 3,
                    "supplierName": "S3"
                },
                {
                    "supplierID": 4,
                    "supplierName": "S4"
                }
            ]
        }
    ]
}
```

基于所有模型的 OpenAPI 模式由 Swagger UI 自动生成（图 3-6）。如果我们展开 `Customers` 模式，它会显示此应用程序中声明的三个模型之间的嵌套关系。

![](img/537660_1_En_3_Fig6_HTML.jpg)

代码片段显示了客户详细信息，包括他们的 ID 和名称，以及产品信息，如产品 ID、名称、价格，以及供应商详细信息，如供应商 ID 和名称。

图 3-6 Customers 模式

## 总结

至此，我们对 Pydantic 模型的讨论就结束了。我们学习了 FastAPI 如何使用 Pydantic 来填充请求体。我们还探讨了 Pydantic 字段类型以及如何执行验证。这里解释了启用其 ORM 模式的模型配置的一个重要特性。当我们扩展 REST API 应用程序以连接数据库时，这将非常重要。

在下一章中，我们将学习如何将操作函数中的某些动态数据插入到 Web 模板中，特别是 **Jinja** 模板。
