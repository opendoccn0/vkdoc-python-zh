# 使用除`self`之外的其他参数作为第一个参数，以便将"self"作为可设置的属性
values, fields_set, validation_error = validate_model(__pydantic_self__.__class__, data)
if validation_error:
raise validation_error
...
```

从上面的代码片段中可以看出，在创建新对象时，会调用`validate_model`函数：

```
