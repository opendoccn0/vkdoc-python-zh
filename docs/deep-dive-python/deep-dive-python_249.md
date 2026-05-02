# 顺序，列表，集合，生成器，带省略号的元组，冻结集合
v, errors = self._validate_sequence_like(v, values, loc, cls)
if not errors and self.post_validators:
v, errors = self._apply_validators(v, values, loc, cls, self.post_validators)
return v, errors
```

每个字段都有一个`shape`属性和自己的验证器集合。由于我们定义的字段`bar`是整数，其形状是`SHAPE_SINGLETON`，`int_validator`被添加为`self.validators`中的验证器。我们看到的错误是由这个验证器在`bar`属性上执行时创建的。

> 当解释器遇到“BaseModel”子类的定义时（在我们的例子中，当解释器看到类“Foo”时），会执行解析在“BaseModel”中定义的注解和填充验证器的操作。子类注册背后的机制在第 10 章中详细解释。



### SQLModel

SQLModel 是一个由类型提示驱动的 ORM 库。底层，它使用 Pydantic（用于验证）和 SQLAlchemy，另一个高度强大且可定制的 ORM。它可以被视为 SQLAlchemy ORM 的包装器。它允许我们使用类型提示定义 SQL 列类型。

以下是一个使用 SQLAlchemy ORM 定义表的示例：

```
from sqlalchemy import Column, Integer, String
class Hero(Base):
id = Column(Integer, primary_key=True, nullable=True)
name = Column(String(255))
secret_name = Column(String(255))
age = Column(Integer, nullable=True, default=None)
```

在这种情况下，使用 sqlalchemy 定义的 `Integer` 和 `String` 类用于定义列类型。

同样可以使用 SQLModel 和类型注解来定义：

```
from typing import Optional
from sqlmodel import Field, SQLModel
class Hero(SQLModel, table=True):
id: Optional[int] = Field(default=None, primary_key=True)
name: str
secret_name: str
age: Optional[int] = None
```

模型定义现在看起来更简洁。

底层，SQLModel 将其所有子类转换为 SQLAlchemy 类：

```
