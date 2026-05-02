# 使用连接对象执行数据库操作
cursor = conn.cursor()
cursor.execute("SELECT * FROM tablename")
results = cursor.fetchall()
