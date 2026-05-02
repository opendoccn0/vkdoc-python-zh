# 图书 API 的路由
@books.get("/")
async def get_books():
return "pass"
@books.get("/{id}")
async def get_book(id:int):
return "pass"
@books.post("/")
async def add_book(b1:book):
return "pass"
@books.put("/{id}")
async def update_book(id:int):
return "pass"
@books.delete("/{id}")
async def del_book(id:int):
return "pass"
列表 7-3
books 路由器
```

请注意，代码中也包含了 Pydantic 模型 `book`。

**albums.py** 脚本（列表 7-4）与之类似。

```
from fastapi import APIRouter
from pydantic import BaseModel
albums = APIRouter(prefix="/albums",
tags=["albums"])
class album(BaseModel):
id:int
