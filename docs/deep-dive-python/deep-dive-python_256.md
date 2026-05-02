# 函数 get_sqlachemy_type：将 Python 类型映射到 sqlalchemy 类型
from sqlalchemy import Float, Integer, Numeric
from sqlalchemy import Boolean, Column, Date, DateTime
from datetime import datetime, date
from decimal import Decimal
def get_sqlachemy_type(field: ModelField) -> Any:
...
if issubclass(field.type_, float):
return Float
if issubclass(field.type_, bool):
return Boolean
if issubclass(field.type_, int):
return Integer
if issubclass(field.type_, datetime):
return DateTime
if issubclass(field.type_, date):
return Date
...
if issubclass(field.type_, Decimal):
return Numeric(
precision=getattr(field.type_, "max_digits", None),
scale=getattr(field.type_, "decimal_places", None),
)
...
raise ValueError(f"The field {field.name} has no matching SQLAlchemy type")
```

此函数用于将 Python 类型定义映射到 SQLAlchemy 类型。`type_` 属性由 Pydantic 提供，并返回根 Python 类型。例如，带有 `Optional[int]` 注解的字段的 `type_` 属性将是 `int`（此解析由 Pydantic 完成），这有助于 `issubclass` 检查。这样，带有 `Optional[int]` 注解的列将被转换为 `sqlalchemy.Integer` 类型。

## 类型存根

如果我们的程序严重依赖于其他开源库，而我们无法控制这些库的源代码，那么最好让这些库具有类型注解，这样我们就可以检查是否向这些库提供的接口传递了正确的参数。在这种情况下，类型存根非常有用。

类型存根可以用于为无类型包/模块提供类型信息。它们以 `.pyi` 文件扩展名存储。

以下代码来自 CPython 源代码：

```
