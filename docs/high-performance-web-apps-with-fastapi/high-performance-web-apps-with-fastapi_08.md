# 保持操作函数不变
列表 7-6
albums 模块
```

请注意，album 的 Pydantic 模型已移至 **albums/models.py** 文件，如列表 7-7 所示。

```
from pydantic import BaseModel
class album(BaseModel):
id:int
列表 7-7
albums 包中的 album 模型
```

books 包的内容遵循相同的方法。

**main.py** 的脚本（列表 7-8）略有变化，因为需要从包中导入 `APIRouter` 对象。

```
from fastapi import FastAPI
from books import books
from albums import albums
app = FastAPI()
app.include_router(books.books)
app.include_router(albums.albums)
@app.get("/")
async def root():
return {"message": "Home page"}
列表 7-8
主应用代码
```

挂载子应用
`APIRouter` 类帮助你将子应用包含到主 FastAPI 对象中。另一方面，如果你有两个（或更多）相互独立的应用程序，它们拥有自己的 API 和文档，你可以指定其中一个作为主应用，并挂载其他应用。

在本书前面（第 4 章，“提供静态资源”一节），我们使用了 `mount()` 函数来使静态资源在 **“/static”** 路由下可用。`StaticFiles` 类实际上就是一个子应用。我们将这个子应用挂载到主应用程序对象上，以便静态文件可供使用，尤其是在模板中。

让我们扩展这个概念，将 `albums` 和 `books` 对象挂载到主应用上。我们将保持相同的文件和文件夹结构，即 `albums` 和 `books` 包位于主应用文件夹中。

在 **albums/albums.py** 模块内部（列表 7-9），将 `books` 对象更改为一个常规的 FastAPI 对象，而不是 `APIRouter` 对象。

```
from fastapi import FastAPI
albums=FastAPI()
