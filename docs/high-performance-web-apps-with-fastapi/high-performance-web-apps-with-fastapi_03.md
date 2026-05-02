# 书籍 API 的路由
@app.get("/books")
async def get_books():
return "pass"
@app.get("/books/{id}")
async def get_book(id:int):
return "pass"
@app.post("/books")
async def add_book(b1:book):
return "pass"
@app.put("/books/{id}")
async def update_book(id:int):
return "pass"
@app.delete("books/{id}")
async def del_book(id:int):
return "pass"
