# 文件：sqlmodel/main.py
from sqlalchemy import Column
def get_column_from_field(field: ModelField) -> Column:  # type: ignore
sa_column = getattr(field.field_info, "sa_column", Undefined)
if isinstance(sa_column, Column):  # 检查是否已经是 SQLAlchemy 列
return sa_column
sa_type = get_sqlachemy_type(field)  # <----
primary_key = getattr(field.field_info, "primary_key", False)
index = getattr(field.field_info, "index", Undefined)
...
return Column(sa_type, *args, **kwargs)  # type: ignore
```

上面的函数调用了 `get_sqlachemy_type` 函数，该函数将列转换为相应的 `sqlalchemy` 类型，如果尚未转换。

```
