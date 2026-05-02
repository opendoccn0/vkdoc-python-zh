# ... 其他核心依赖项
]
[project.optional-dependencies]
pdf = [
"reportlab>=3.5",
"PyPDF2>=1.4"
]
plot = [
"matplotlib>=3.0",
"seaborn>=0.10"
]
database-postgres = [
"psycopg2-binary>=2.8"
]
database-mysql = [
"mysqlclient>=1.4"
]
dev = [
"pytest>=6.0",
"flake8>=3.8",
"tox>=3.20"
]
docs = [
"sphinx>=3.0",
"sphinx-rtd-theme>=0.5"
]
```

结构与使用`setup.py`时的`extras_require`类似。Extra 名称定义为`[project.optional-dependencies]`下的键，值是依赖项列表。请注意，在`pyproject.toml`中，extra 名称应使用连字符而不是下划线（例如，`database-postgres`而不是`database_postgres`）。



### 使用额外功能安装包

用户可以使用`pip`通过在包名后附加方括号内的额外名称来安装具有特定额外功能的包。可以指定多个额外功能，用逗号分隔。

```
