# 字段名称，永远不会是别名
fields_set = set()
...
for name, field in model.__fields__.items():
value = input_data.get(field.alias, _missing)
...
v_, errors_ = field.validate(value, values, loc=field.alias, cls=cls_)  # <----
if isinstance(errors_, ErrorWrapper):
errors.append(errors_)
elif isinstance(errors_, list):
errors.extend(errors_)
else:
values[name] = v_
...
if errors:
return values, fields_set, ValidationError(errors, cls_)
else:
return values, fields_set, None
```

该函数遍历模型中定义的每个字段（属性），并调用该字段的`validate`函数（在我们的例子中，导致错误的字段是`bar`）。

Pydantic 模型中的每个字段都是`ModelField`类的实例，上面使用的`validate`方法的代码可以在其定义中看到：

```
