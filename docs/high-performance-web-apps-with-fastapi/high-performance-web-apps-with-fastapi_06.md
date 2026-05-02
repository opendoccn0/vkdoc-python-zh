# 专辑 API 的路由
@albums.get("/")
async def get_albums():
return "pass"
@albums.get("/{id}")
async def get_album(id:int):
return "pass"
@albums.post("/")
async def add_album(a1:album):
return "pass"
@albums.put("/{id}")
async def update_album(id:int):
return "pass"
@albums.delete("/{id}")
async def del_album(id:int):
return "pass"
列表 7-4
albums 路由器
```

现在我们来看主 FastAPI 应用程序代码。应用程序对象在此声明。为了包含这些迷你应用程序，需要导入 `books` 和 `albums` 模块。使用这些模块中的 `APIRouter` 对象作为 `app` 对象的 `include_router()` 方法的参数。

列表 7-5 展示了 **main.py** 脚本应有的内容。

```
from fastapi import FastAPI
import books, albums
app = FastAPI()
app.include_router(books.books)
app.include_router(albums.albums)
@app.get("/")
async def root():
return {"message": "Home page"}
列表 7-5
包含路由器的主应用
```

运行服务器并打开 Swagger 文档页面。路径操作函数会根据每个 `APIRouter` 声明中定义的前缀标签被整齐地分组在一起。

**books** API 的路由如图 7-2 所示。

![](img/537660_1_En_7_Fig2_HTML.jpg)

Swagger UI 中 books API 下的 options、get、post、get、put 和 delete 的截图。

图 7-2
books 子应用的路由

另一方面，**albums** 路由出现在另一个分组中，如图 7-3 所示。

![](img/537660_1_En_7_Fig3_HTML.jpg)

Swagger UI 中 albums API 下的 options、get、post、get、put 和 delete 的截图。

图 7-3
albums 子应用的路由

路由器包
为了进一步优化应用结构，在应用程序文件夹内创建两个文件夹。分别命名为 `albums` 和 `books`。将 `APIRouter` 代码文件 `albums.py` 和 `books.py` 移动到 `albums` 和 `books` 文件夹中。在两个子文件夹中各放置一个空的 `__init__.py` 文件，以便 Python 将它们识别为包。

从路由器代码中移除模型声明，并将其放入各自文件夹中的 `models.py` 文件中。文件结构应如图 7-4 所示。

![](img/537660_1_En_7_Fig4_HTML.png)

文件结构层次图。主应用文件夹包含 main.py 文件。albums 文件夹包含 albums、models 和 init.py 文件。books 文件夹包含 books、models 和 init.py 文件。

图 7-4
APIRouter 包的文件结构

**albums/albums.py** 文件中的代码已更改为列表 7-6 中的内容。

```
from fastapi import APIRouter
from .models import album
albums = APIRouter(prefix="/albums",
tags=["albums"])
