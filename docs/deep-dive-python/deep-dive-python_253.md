# 如果通过 kwargs 传递，确保也在配置中设置
new_cls.__config__.table = config_table
for k, v in new_cls.__fields__.items():
col = get_column_from_field(v) # <-----
setattr(new_cls, k, col)
...
return new_cls
```

上面的代码在遇到模型定义时运行，并将定义的列转换为 SQLAlchemy 风格。请参见代码中的指示行。对于每个定义的列，都会调用 `get_column_from_field` 函数。

```
