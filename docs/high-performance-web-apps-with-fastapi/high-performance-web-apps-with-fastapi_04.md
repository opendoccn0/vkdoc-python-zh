# 专辑 API 的路由
@app.get("/albums")
async def get_album():
return "pass"
@app.get("/albums/{id}")
async def get_album(id:int):
return "pass"
@app.post("/albums")
async def add_album(a1:album):
return "pass"
@app.put("/albums/{id}")
async def update_album(id:int):
return "pass"
@app.delete("albums/{id}")
async def del_album(id:int):
return "pass"
清单 7-1
包含两个 API 的应用
```

你可以想象，随着模型及其字段结构以及函数及其各自处理逻辑的扩展，这段代码会变得多么冗长。显然，调试和维护如此冗长的代码将非常困难。

即使是 Swagger UI 文档页面看起来也非常不雅观（图 7-1）。

![](img/537660_1_En_7_Fig1_HTML.jpg)

一个 Swagger UI 窗口的截图，列出了书籍和专辑 API 的 get、post、get、put 和 delete 选项，全部在一个块中。

图 7-1
单个应用中两个 API 的 Swagger UI

显然，我们需要以更结构化的方式组织代码。FastAPI 中的 `APIRouter` 类就是为此目的而设计的工具。



APIRouter
使用 `APIRouter` 可以将路由分组到不同的文件结构中，从而便于管理。在较大的应用程序（如前例）中，所有路由都被整合到 `APIRouter` 的小单元中。然后，各个 `APIRouter` 会被包含到主应用程序中。

请注意，这些较小的单元并非独立的应用程序。它们可以被视为较大应用程序的一部分，是迷你版的 FastAPI 应用。所有来自各个 `APIRouter` 的路由都将成为主应用程序文档的一部分。

让我们实现这一概念，并重新组织前面应用程序中的代码。与图书资源和图书模型相关的路由存储在 `books.py` 文件中。

类似地，专辑路由和专辑模型则放在 `albums.py` 脚本中。

首先，声明一个 `APIRouter` 类的对象（它位于 `fastapi` 模块中），而不是像通常那样声明 FastAPI 类的对象（列表 7-2）。将 `prefix` 属性设置为 **“/books”**，并定义一个将出现在文档中的标签。

```
from fastapi import APIRouter
books = APIRouter(prefix="/books",
tags=["books"])
列表 7-2
APIRouter 类
```

就图书资源上的 **REST** 操作而言，`books` 这个 `APIRouter` 对象本身就是应用程序对象。因此，路径操作装饰器是 `@books.get()`、`@books.post()` 等。

将该脚本（列表 7-3）保存为 **books.py**。

```
from fastapi import APIRouter
from pydantic import BaseModel
books = APIRouter(prefix="/books",
tags=["books"])
class book(BaseModel):
id:int
