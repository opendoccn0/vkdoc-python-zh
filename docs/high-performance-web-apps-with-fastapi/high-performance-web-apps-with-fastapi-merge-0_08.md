# 9. 安全与测试

由于 API 暴露了服务器资源的端点供其他第三方应用程序使用，确保只有授权用户才能访问成为开发人员的首要任务。同样，在将代码发布给用户之前，对其进行适当的测试也很重要。

在本章中，我们将讨论以下重要主题：

*   异常处理

*   安全性

*   测试

*   AsyncClient

异常处理
在任何软件中，一个恰当的异常处理机制至关重要，这一点再怎么强调也不为过。异常是一种运行时错误情况，通常会导致进程异常终止。与其让用户对终止原因一无所知，不如提供适当的反馈来告知用户异常的原因。
对于 API 而言，异常可能由多种原因引起。例如，客户端（对于 API，客户端可以是 Web 浏览器、桌面应用、移动应用等）试图访问的资源不存在。通常，即使资源存在，客户端也可能没有访问它所需的凭证。
HTTP 协议有一个完善的系统，可以在服务器的响应中包含适当的状态码。由于这些情况（例如资源不存在）是由客户端引起的，因此响应中包含相应的 **4XX** 状态码。
每当 FastAPI 操作函数遇到运行时错误时，它会引发 `HTTPException`。它继承自 Python 的 `Exception` 类，并带有一个 API 特定的参数 `status_code`，该参数指代客户端错误响应的类型。

代码清单 9-1 展示了一个在 FastAPI 代码中引发 `HTTPException` 的简单示例。

```
from fastapi import FastAPI, HTTPException
app = FastAPI()
names = [{"A01": "Alice"}, {"B01": "Bob"}, {"C01": "Christie"}]
@app.get("/names/{id}")
async def get_name(id: str):
for name in names:
if id in name.keys():
return {"name": name[id]}
else:
raise HTTPException(status_code=404, detail="Name not found")
Listing 9-1
HTTPException
```

如果 `get_name()` 函数发现从 URL 中获取的 id 参数确实存在于 names 数据库中（例如 http://localhost:8000/names/B01），它会向客户端返回一个有效的响应。然而，如果未找到该 id，则会引发 `HTTPException`。detail 参数的字符串值会用于 JSON 响应中，如图 9-1 所示。

![](img/537660_1_En_9_Fig1_HTML.jpg)

一个窗口的截图，顶部显示请求 URL，随后是本地主机的服务器响应代码和详细信息。它显示了响应正文和响应标头的错误信息。

图 9-1
HTTP 错误响应

用户自定义异常
FastAPI 中定义的 Exception 类（除了前面讨论的 `HTTPException`，还有 `WebSocketException` 类可用）继承自 Python 的 `Exception` 类。因此，完全可以定义一个自定义异常类，作为 Exception 的子类。

首先，定义一个简单的 `MyException` 类（清单 9-2）。

```
class MyException(Exception):
def __init__(self, msg:str):
self.msg=msg
Listing 9-2
用户自定义异常
```

现在，我们需要定义一个异常处理器来处理 FastAPI 对象与客户端交互时发生的此类异常。这个异常处理函数由 `@app.exception_handler()` 装饰。它返回一个 JSON 响应，状态码为 406（Not Acceptable），并附带适当的错误消息（清单 9-3）。

```
@app.exception_handler(MyException)
async def myexceptionhanlder(request:Request, e:MyException):
return JSONResponse(status_code=406, content={"message": "{} was encountered".format(e)})
Listing 9-3
异常处理器
```

现在，我们将这个自定义异常应用到前面示例中的路径操作函数 `get_name()` 中。如果该函数未找到给定 id 路径参数对应的名称，我们首先检查它是否等于 **'end'**，如果是，则引发新定义的 `MyException`。如果不是，则像之前一样引发 `HTTPException`。清单 9-4 提供了 `get_name()` 函数的修改定义。

```
@app.get("/names/{id}")
async def get_name(id: str):
for name in names:
if id in name.keys():
return {"name": name[id]}
else:
if id=='end':
raise MyException(id)
else:
raise HTTPException(status_code=404, detail="Name not found")
Listing 9-4
引发用户自定义异常
```

这里有三种可能的情况。第一种，路径操作正常完成，响应 id 参数存在的情况（图 9-2）。

![](img/537660_1_En_9_Fig2_HTML.jpg)

一个窗口的截图，显示来自本地主机的服务器命令，其中响应正文代码包含 name 变量 Alice。

图 9-2
正常路径操作

第二种，未找到 id，且它等于 **end**（图 9-3）。

![](img/537660_1_En_9_Fig3_HTML.jpg)

一个窗口的截图，显示来自本地主机的服务器命令。它在响应正文详细信息中显示了一个代码和“Not Acceptable”错误，并附带消息变量，内容为“end was encountered”。

图 9-3
带状态码的错误

第三种，未找到 id，但它也不是 end，如图 9-4 所示。

![](img/537660_1_En_9_Fig4_HTML.jpg)

一个窗口的截图，显示来自本地主机的服务器命令，它在响应正文详细信息中显示了一个代码和“Not Found”错误，并附带 detail 变量“name not found”。

图 9-4
404 错误码

安全性
我们知道，API 充当两个不同应用程序之间传输数据的接口（API 实际上是 **Application Programming Interface** 的缩写）。当一个应用程序允许外部世界访问其服务器资源时，最终用户需要经过身份验证并拥有适当的授权。保护 API 安全是开发过程中的重要部分，其重要性不亚于应用程序逻辑本身的开发。

在此背景下，我们经常会遇到两个术语——身份验证（authentication）和授权（authorization）。它们看似相似，但执行不同的功能，共同为 API 提供完整的安全体系。身份验证指的是验证用户的身份，而授权则是确定用户权限的过程。

基本访问认证
HTTP 协议本身提供了一种非常基本的认证机制。它最初包含在 HTTP 1.0 规范中，后来在 2015 年被 **RFC 617** 取代。这种认证方案的实现要求浏览器在发送请求时同时发送用户名和密码。凭证使用 **Base64** 编码进行格式化。请求中会包含一个标头，格式为 **Authorization: Basic <credentials>**。

`HTTPBasic` 类是 FastAPI 支持 BA（基本访问）认证的核心。它的对象在路径操作函数中作为依赖项使用。`HTTPBasicCredentials` 类的对象包含客户端提供的用户名和密码。

请查看清单 9-5，它展示了一个带有 BA 安全依赖项的简单路径操作函数。

```
from fastapi import Depends, FastAPI
from fastapi.security import HTTPBasic, HTTPBasicCredentials
app = FastAPI()
scheme = HTTPBasic()
@app.get("/")
def index(logininfo: HTTPBasicCredentials = Depends(scheme)):
return {"message": "Hello {}".logininfo.username}
Listing 9-5
基本安全依赖项
```

当客户端浏览器首次访问 **“/”** URL 端点时，会弹出一个对话框，如图 9-5 所示，提示用户提供用户名和密码。

![](img/537660_1_En_9_Fig5_HTML.jpg)

一个浏览器弹出一个登录框，要求输入用户名和密码以访问本地主机服务器。

图 9-5
使用用户名和密码的基本认证

虽然这里没有实现密码认证逻辑，但你始终可以在返回响应之前，将其与后端数据库进行核对。如果认证失败，该函数可以返回一个状态码为 **401** 的 `HTTPException`。

OAuth
FastAPI 对 **OAuth2** 安全标准规范提供了开箱即用的支持。OAuth 代表 **Open Authorization**。OAuth 2.0 版本为 Web 应用程序、桌面和移动应用程序等提供了简单的授权流程。

OAuth 的一个重要特性是，它允许在不暴露密码的情况下与另一个服务共享信息。OAuth 使用“访问令牌”。访问令牌是一个由字母数字字符组成的随机字符串。Bearer 令牌（图 9-6）是最常用的一种。一旦 OAuth 客户端拥有了 Bearer 令牌，它就能够向服务器请求关联的资源。

![](img/537660_1_En_9_Fig6_HTML.jpg)

一个框图说明了客户端与服务器之间的通信。它包括认证请求、Bearer 令牌、资源请求以及资源访问。

图 9-6
Bearer 令牌

在 OAuth 规范中，术语“**授权类型**”指的是应用程序获取访问令牌的机制。授权类型有时也被称为流程。存在多种授权类型：授权码、客户端凭证、隐式授权和密码授权。在本次讨论中，我们将探讨密码流程，这是实现令牌认证最简单的方式。

让我们首先定义一个映射到名为 Users 的 **SQLAlchemy** 模型的用户 **Pydantic** 模型。
在之前的章节中，我们已经学习了 SQLAlchemy 模型结构如何转换为数据库表。

Pydantic 模型及对应的 SQLAlchemy 模型的定义如代码清单 9-6 所示。

```
class User(BaseModel):
id: int
username: str
password: SecretStr
token: str
class Config:
orm_mode = True
class Users(Base):
__tablename__ = 'user'
id = Column(Integer, primary_key=True, nullable=False)
username = Column(String(50), unique=True)
password = Column(String(200))
token = Column(String(200))
代码清单 9-6
User 类 – Pydantic 和 SQLAlchemy 模型
```

这里需要注意的是，当使用密码流程时，OAuth 标准要求客户端必须将用户数据作为 **username** 和 **password** 字段的值发送以进行验证，不得有任何其他变体（这意味着你不能将模型属性设置为诸如 userId 或 user-name 之类的名称，也不接受使用 pwd 代替 password）。

**OAuth2PasswordBearer**
让我们创建一个简单的 GET 路径操作，仅渲染一条“Hello World”消息（代码清单 9-7）。为了强制进行身份验证，将 `OAuth2PasswordBearer()` 函数作为依赖项应用于路径操作函数。

`OAuth2PasswordBearer` 类定义在 `fastapi.security` 模块中。其构造函数有一个必需的参数 `tokenUrl`，该参数设置为一个返回 bearer 令牌的 URL 路由。

```
from fastapi.security import OAuth2PasswordBearer
scheme = OAuth2PasswordBearer(tokenUrl='token')
@app.get('/hello')
async def index(token: str = Depends(scheme)):
return {'message' : 'Hello World'}
代码清单 9-7
启用 OAuth
```

仅凭这些代码，尝试运行应用程序。Swagger UI 页面已经显示了其效果，**Authorize** 按钮显著出现，如图 9-7 所示。

![](img/537660_1_En_9_Fig7_HTML.jpg)

一个用于 FastAPI 0.1.0 的 Swagger 用户界面网页。页面底部启用了带有解锁图标的 Authorize 按钮。

图 9-7
OAuth 已启用

你还会看到 `index()` 函数前面有一个锁图标。如果你尝试执行它，服务器会返回一个 **401** 状态码，并附带一条 **Not Authenticated** 消息，如图 9-8 所示。

![](img/537660_1_En_9_Fig8_HTML.jpg)

访问令牌代码平台截图显示参数为无参数，以及针对 curl 的响应，响应体中包含一个未授权错误，其中 detail 变量为 not authenticated。

图 9-8
服务器响应 401 状态码

`index()` 函数（代码清单 9-8）有一个依赖项，即 `OAuth2PasswordBearer` 类的可调用对象。反过来，它会调用 `token()` 函数——一个与 `tokenUrl` 关联的 POST 操作函数。

```
@app.post('/token')
async def token(form_data: OAuth2PasswordRequestForm = Depends()):
token=hash(form_data.password)
return {'Access Token' : token }
代码清单 9-8
调用密码请求表单的函数
```

上述函数也将 `OAuth2PasswordRequestForm` 作为其依赖项。它会渲染一个包含 username 和 password 属性的表单。`token()` 函数接收这两个请求体参数，生成一个令牌并将其作为响应返回。
你可以编写自己的逻辑来生成令牌。这里，我们将用户输入的密码传递给 `hash()` 函数。返回的是哈希后的密码。

在 Swagger UI 页面上，点击锁图标。如图 9-9 所示，会弹出一个请求密码的表单。

![](img/537660_1_En_9_Fig9_HTML.jpg)

授权页面截图包含以下文本框：用户名（值为 admin）、密码（以点显示）、客户端凭证位置、客户端 ID 和客户端密钥。底部有 Authorize 和 Close 按钮。

图 9-9
OAuth2PasswordRequestForm

此时，我们并未应用任何逻辑来验证用户名和密码。稍后我们会将它们与数据库进行核对。目前，当你点击 **Authorize** 按钮时，该函数仅返回哈希后的密码。

这也意味着用户现在已被授权访问受保护的端点（图 9-10）。

![](img/537660_1_En_9_Fig10_HTML.jpg)

Swagger 用户界面 API 的访问授权页面截图。它已填写所有信息，如用户名、密码、客户端凭证位置和客户端密钥。密码和客户端密钥数据以星号显示。底部有 Logout 和 Close 按钮。

图 9-10
访问已授权

继续测试 **/hello** 路由。由于客户端现在拥有授权令牌，你将看到“Hello World”消息作为响应。

让我们扩展这个示例，以提供针对数据库中用户数据的用户名和密码认证（代码清单 9-9）。我们已经定义了模型。使用 SQLAlchemy 的 `declarative_base` 类，在 SQLite 数据库中创建 User 表。

```
##SQLAlchemy Engine
from sqlalchemy import create_engine
from sqlalchemy.dialects.sqlite import *
SQLALCHEMY_DATABASE_URL = "sqlite:///./mydata.sqlite3"
engine = create_engine(
SQLALCHEMY_DATABASE_URL, connect_args={"check_same_thread": False})
#Session object
from sqlalchemy.orm import sessionmaker, Session
session = sessionmaker(autocommit=False, autoflush=False, bind=engine)
##Users model
from sqlalchemy import Column, Integer, String
class Users(Base):
__tablename__ = 'user'
id = Column(Integer, primary_key=True, nullable=False)
username = Column(String(50), unique=True)
password = Column(String(200))
token = Column(String(200))
Base.metadata.create_all(bind=engine)
代码清单 9-9
SQLAlchemy 设置
```

请注意，Users 模型有一个 token 属性，用于存储密码的哈希值。让我们提供一个 POST 操作函数 `add_user()` 来计算 token 字段并在数据库中添加一个新用户（代码清单 9-10）。

```
@app.post('/users', response_model=User)
def add_user(u1: User, db: Session = Depends(get_db)):
u1.token = hash(u1.password)
u1.password=u1.password.get_secret_value()
usrORM=Users(**u1.dict())
db.add(usrORM)
db.commit()
db.refresh(usrORM)
return u1
代码清单 9-10
POST 操作函数
```

上述函数有一个数据库会话依赖项，我们在第 7 章中讨论过。在 Swagger UI 页面中，将 admin 添加为新用户。

我们现在需要在 **/users** 路由上包含一个 GET 操作来生成用户列表（代码清单 9-11）。此外，我们将通过在其中注入授权令牌来保护 `get_users()` 操作函数。

```
@app.get('/users', response_model=List[User])
def get_users(db: Session = Depends(get_db), token: str = Depends(scheme)):
recs = db.query(Users).all()
return recs
代码清单 9-11
安全的 GET 操作函数
```

如果依赖项已解决，将显示数据库中的用户列表。但是，我们需要修改 `token()` 函数（见代码清单 9-12），以检查用户在密码请求表单中输入的用户名和密码。

```
@app.post('/token')
async def token(form_data: OAuth2PasswordRequestForm = Depends(), db: Session = Depends(get_db)):
u1= db.query(Users).filter(Users.username == form_data.username).first()
if u1.password == form_data.password:
return {'access_token' : u1.token }
代码清单 9-12
认证函数
```

确保已完成上述所有修改，并且服务器正在运行。在 Swagger UI 页面中，授权 `get_users()` 函数。服务器的响应将如图 9-11 所示。

![](img/537660_1_En_9_Fig11_HTML.jpg)

访问令牌代码平台的截图显示了 curl 的代码以及响应体，其中 id 值为 1，用户变量为 admin，密码以星号显示，令牌值为 -7192643932723783665。

图 9-11
响应体中的访问令牌

请注意，获取的访问令牌将作为 HTTP 请求中的 Authorization 标头包含在内。

测试
FastAPI 的测试功能基于 **HTTPX** 客户端库。`TestClient` 对象可以向 ASGI 应用发出请求。然后，您可以编写有用的单元测试，并使用 **PyTest** 验证其结果。

作为编写和运行单元测试的先决条件，您需要使用以下命令安装两个库——HTTPX 和 PyTest：

```
pip3 install httpx
pip3 install pytest
```

首先，我们在 main.py 脚本中定义两个路径操作——一个 GET 操作和一个 POST 操作（代码清单 9-13）。`list()` 函数从 Books 列表中检索一个项目。`addnew()` 函数使用 `@app.post()` 装饰器，并向列表中添加一本书。main.py 脚本相当简单。

```
from fastapi import FastAPI
from pydantic import BaseModel
class Book(BaseModel):
title: str
price: int
books=[{"title":"Python", "price":500}, {"title":"FastAPI", "price":750}]
app=FastAPI()
@app.get("/list/{id}")
async def list(id:int):
return books[id-1]
@app.post("/list", status_code=201)
async def add_new(b1:Book):
books.append(b1.dict())
return b1
代码清单 9-13
用于测试的 GET 和 POST 操作函数
```

关于上述代码，特别是 POST 装饰器，需要注意的一点是，它传递了一个 **201** 状态码，以表示成功的 POST 操作创建了一个新资源。
需要记住的是，测试保存在名称以 **test_** 开头的 Python 脚本中。测试函数也应命名为 **test_***。

我们将在 test_main.py 文件中编写测试。该文件与声明了 FastAPI 应用对象的 Python 脚本放在同一个文件夹中。该文件夹必须包含一个空的 **__init__.py** 文件，以便该文件夹被识别为一个包：

```
C:\fastapi\testing
│   main.py
│   test_main.py
│   __init__.py
```

要编写测试，我们应该创建一个 `TestClient` 对象，并将 FastAPI 应用对象作为参数传递给它（代码清单 9-14）。

```
from fastapi.testclient import TestClient
from fastapi import status
from .main import app
client = TestClient(app)
代码清单 9-14
TestClient
```

在代码清单 9-15 中，`test_list()` 函数旨在测试 `list()` 函数。首先，使用 client.get() 方法获取 **/list/1** URL 的响应。使用 assert 关键字检查状态码是否为 200，这通常是成功响应应有的状态。我们将检查 JSON 化的响应是否等于列表中的第一个项目（因为我们将 **1** 作为路径参数传递，所以是第一个）。添加 `test_list()` 函数，如代码清单 9-15 所示。

```
def test_list():
response = client.get("/list/1")
assert response.status_code == status.HTTP_200_OK
assert response.json() == {"title":"Python", "price":500}
代码清单 9-15
测试 GET 操作
```

让我们添加另一个测试函数，以检查 `add_new()` 函数是否正确执行了 POST 操作。`test_add_new()` 函数的代码如代码清单 9-16 所示。对于 POST 调用，我们需要提供 JSON 数据作为参数之一。和之前一样，检查响应的状态码，预期为 **201**（表示已创建新资源）。

```
def test_add_new():
response = client.post("/list", json={"title":"Learn FastAPI", "price":1000})
assert response.status_code == status.HTTP_201_CREATED
代码清单 9-16
测试 POST 操作
```

从命令行运行测试。PyTest 会自动发现测试并告知它们是通过还是失败：

```
(fastenv) C:\fastenv\testing>pytest
================== test session starts ========================
platform win32 -- Python 3.10.7, pytest-7.2.0, pluggy-1.0.0
rootdir: C:\fastenv\testing
plugins: anyio-3.6.2
collected 2 items
test_main.py..                                                 [100%]
===================== 2 passed in 0.46s =======================
```

测试 WebSocket

`TestClient` 对象也能够向 FastAPI 端点设置的 WebSocket 发送连接请求。在服务器端，请求被接受，并向客户端（在本例中为测试函数）发送一条 JSON 消息。FastAPI 代码非常简单（代码清单 9-17）——只需参考我们之前在第八章中关于 WebSockets 模块的讨论。

```
from fastapi import FastAPI
from fastapi.websockets import WebSocket
app = FastAPI()
@app.websocket("/wstest")
async def wstest(websocket: WebSocket):
await websocket.accept()
await websocket.send_json({"msg": "From WebSocket Server"})
await websocket.close()
代码清单 9-17
使用 FastAPI 的 WebSocket
```

与上一主题一样，创建一个空的 **__init__.py** 文件，并将代码清单 9-18 中显示的代码保存在 **test_main.py** 中，该文件应与 **main.py** 脚本放在一起。

```
from fastapi.testclient import TestClient
from .main import app
def test_wstest():
client = TestClient(app)
with client.websocket_connect("/wstest") as websocket:
data = websocket.receive_json()
assert data == {"msg": "WebSocket Server"}
代码清单 9-18
WebSocket 测试函数
```

如您所见，`TestClient` 对象调用 `websocket_connect()` 方法来发送连接请求。assert 语句将从服务器接收到的 JSON 数据与预期数据进行比较。这次，我们预期测试会失败。以下是 **PyTest** 命令的控制台输出：

```
=========================== 失败项 ==========================
__________________________ test_wstest ________________________
def test_wstest():
client = TestClient(app)
with client.websocket_connect("/wstest") as websocket:
data = websocket.receive_json()
>           assert data == {"msg": "WebSocket Server"}
E           AssertionError: assert {'msg': 'From...ocket Server'} == {'msg': 'WebSocket Server'}
E             Differing items:
E             {'msg': 'From WebSocket Server'} != {'msg': 'WebSocket Server'}
E             Use -v to get more diff
test_main.py:7: AssertionError
==================== 测试摘要信息 ==================
FAILED test_main.py::test_wstest - AssertionError: assert {'msg': 'From...ocket Server'} == {'msg': 'WebSocket Server'}
========================== 1 failed in 0.48s ==================
```

测试数据库
API 端点底层的操作函数主要对后端数据库执行 CRUD 操作。因此，你的测试应断言这些操作已成功执行。

通常，你会希望为测试设置一个不同的数据库，而不是使用生产数据库。为此，你需要覆盖用于注入会话对象的依赖项，该会话对象用于执行 CRUD 操作。

覆盖依赖项

为了理解什么是依赖项覆盖及其工作原理，让我们回顾一下第 7 章“查询参数作为依赖项”一节中的示例。在这里，查询参数由 `properties`() 函数注入。相关代码部分在此处重现：

```
async def properties(x: int, y: int):
return {"from": x, "to": y}
@app.get("/persons/")
async def get_persons(params: dict = Depends(properties)):
return persons[params['from']:params['to']]
```

为了编写和运行单元测试，我们更希望定义一个新的依赖项并覆盖应用程序的依赖项。FastAPI 应用程序对象的 `dependency_overrides` 属性允许你执行此操作。将该函数放入 **test_main.py** 文件中（列表 9-19）。

```
from fastapi import Depends
from fastapi.testclient import TestClient
from main import app, properties
async def new_properties(x: int=0, y: int=1):
return {"from": x, "to": y}
app.dependency_overrides[properties] = new_properties
列表 9-19
覆盖依赖项
```

使用这个新的依赖项，你期望 persons 列表只包含第一个条目。现在，我们可以使用列表 9-20 中的测试函数来断言是否确实如此。

```
client = TestClient(app)
def test_overridden_depends():
response = client.get("/persons/")
assert response.status_code == 200
assert response.json() == [
{
"name": "Tom",
"age": 20
}
]
列表 9-20
测试依赖项
```

覆盖 get_db()
在讨论 FastAPI 如何与不同数据库交互时（第 6 章），我们经常使用 `get_db()` 函数作为依赖项，并将数据库会话引用注入到执行 CRUD 操作的操作函数中。

为方便起见，此处重现了 SQLAlchemy 主题中代码的一些重要部分。列表 9-21 包含了 Book 表的 Pydantic 和 SQLAlchemy 模型、一个数据库依赖注入函数以及一个用于添加新书的 POST 操作函数。

```
class Books(Base):
__tablename__ = 'book'
id = Column(Integer, primary_key=True, nullable=False)
title = Column(String(50), unique=True)
price = Column(Integer)
Base.metadata.create_all(bind=engine)
from pydantic import BaseModel
class Book(BaseModel):
id: int
title: str
price:int
class Config:
orm_mode = True
app=FastAPI()
def get_db():
db = session()
try:
yield db
finally:
db.close()
@app.post('/books', response_model=Book)
def add_book(b1: Book, db: Session = Depends(get_db)):
bkORM=Books(**b1.dict())
db.add(bkORM)
db.commit()
db.refresh(bkORM)
return b1
列表 9-21
对 Book 表的 POST 操作
```

导入库、设置 SQLite 数据库 **mydata.sqlite3**、声明 Session 对象和其他操作函数可以在本书的源代码仓库中找到。

让我们专注于将 Session 对象注入到 `add_book()` 函数中的 `get_db()` 函数。如前所述，我们不会使用这个数据库（mydata.sqlite3）来运行测试。相反，我们需要配置另一个数据库 **test.sqlite3** 并注入其会话对象。在 **test_main.py** 文件（列表 9-22）中，定义了生成备用数据库会话对象的函数。

```
SQLALCHEMY_DATABASE_URL = "sqlite:///./test.sqlite3"
engine = create_engine(
SQLALCHEMY_DATABASE_URL, connect_args={"check_same_thread": False}
)
TestingSession = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base.metadata.create_all(bind=engine)
def test_get_db():
try:
db = TestingSession()
yield db
finally:
db.close()
列表 9-22
设置测试数据库
```

我们现在用这个新定义的依赖函数 `test_get_db()` 来覆盖 `get_db` 依赖项。它在这个指向测试数据库的 `TestingSession` 对象中添加了一个测试数据（列表 9-23）。

```
app.dependency_overrides[get_db] = test_get_db
client = TestClient(app)
def test_add_book():
response = client.post(
"/books/",
json={"id":1,"title": "Jungle Book", "price": 500},
)
assert response.status_code == 200
data = response.json()
assert data["title"] == "Jungle Book"
assert "id" in data
book_id = data["id"]
response = client.get(f"/books/{book_id}")
assert response.status_code == 200
data = response.json()
assert data["title"] == "Jungle Book"
assert data["id"] == book_id
列表 9-23
测试 add_book() 函数
```

当你运行此测试时，会向 **/books** 端点发起一个包含给定数据的 POST 请求，并返回断言结果，判断检索到的实例是否等于测试数据。

AsyncClient
到目前为止，本主题中的所有测试本质上都是同步的，因为测试函数被定义为普通的 Python 函数，而不是协程（带有 async 前缀）。这是因为 `fastapi.TestClient` 类不支持异步调用。幸运的是，我们有 **HTTPX** 库，它的 `AsyncClient` 类允许我们编写异步测试。异步测试在异步处理后端数据库的应用程序中尤其重要。在本书前面，我们已经学习了 FastAPI 如何处理异步数据库操作。

在本节中，我们将使用列表 9-24 中的 FastAPI 代码。这里有一个以书籍列表形式存在的内存数据库，以及异步的 POST 和 GET 操作函数。

```
from fastapi import FastAPI
from pydantic import BaseModel
class Book(BaseModel):
title: str
price: int
books=[{"title":"Python", "price":500}, {"title":"FastAPI", "price":750}]
app=FastAPI()
@app.get("/list/{id}")
async def list(id:int):
return books[id-1]
@app.post("/list", status_code=201)
async def add_new(b1:Book):
books.append(b1.dict())
return b1
列表 9-24
包含 GET 和 POST 操作函数的 FastAPI 代码
```

为了与 Uvicorn ASGI 服务器通信，我们将使用 `AsyncClient` 对象，并等待 API 端点的响应。你还必须使用 PyTest 库的 `anyio` 插件来装饰异步测试函数。

在清单 9-25 中，`AsyncClient` 构造函数接受两个参数——一个作为 FastAPI 应用对象的 `app` 和一个 `base_url`。然后我们断言响应中的状态码是否等于 **200**。

```
import pytest
from httpx import AsyncClient
from .main import app
@pytest.mark.anyio
async def test_list():
async with AsyncClient(app=app, base_url="http://localhost") as ac:
response = await ac.get("/list/1")
assert response.status_code == 200
assert response.json() == {"title":"Python", "price":500}
清单 9-25
使用 AsyncClient 进行测试
```

类似地，你可以添加一个异步协程来测试 POST 操作。你也可以尝试使用 `AsyncClient` 为使用 **aiosqlite**（SQLite 数据库）和 **Motor** 驱动（MongoDB 数据库）执行异步数据库操作的 FastAPI 应用编写测试。

总结
正如本章开头所述，安全性和测试是 API 开发过程中的重要步骤。在本章中，我们学习了一些为 API 提供安全访问的技术。我们还学习了如何借助 PyTest 和 HTTPX 库编写和运行单元测试。
在下一章中，我们将了解部署 FastAPI 应用的不同方法。

