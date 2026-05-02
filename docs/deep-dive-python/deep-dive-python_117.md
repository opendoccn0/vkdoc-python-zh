# 文件：spacy/errors.py
class ErrorsWithCodes(type):
def __getattribute__(self, code):
msg = super().__getattribute__(code)
if code.startswith("__"):  # python 系统属性如 __class__
return msg
else:
return "[{code}] {msg}".format(code=code, msg=msg)
```

在这里，`ErrorsWithCodes` 是一个元类。这可以用来创建具有自定义行为的其他类。当访问此类（在这种情况下，`code`）的属性时，会调用 `__getattribute__` 方法。它首先调用超类（`type`）的 `__getattribute__` 方法来获取属性的真正值（`msg`）。如果属性名不以 “__” 开头，它返回一个包含属性名及其值的字符串。这种自定义是为了在每次访问属性值时包含属性名。

以下来自 *CPython* 的片段展示了 `__getattr__` 双下划线的用法：

```
