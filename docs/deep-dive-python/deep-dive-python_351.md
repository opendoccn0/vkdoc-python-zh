# 文件：libs/core/langchain_core/load/dump.py
def dumps(obj: Any, *, pretty: bool = False, **kwargs: Any) -> str:
"""返回对象的 json 字符串表示形式。
参数：
obj: 要转储的对象。
pretty: 是否美化打印 json。如果为真，json 将使用 2 个空格缩进（如果 kwargs 中没有提供缩进）。
默认为 False。
kwargs: 传递给 json.dumps 的额外参数。
返回：
对象的 json 字符串表示形式。
引发：
ValueError: 如果 `default` 作为 kwarg 传递。
"""
if "default" in kwargs:
raise ValueError("`default` 应该不传递给 dumps")
try:
if pretty:
indent = kwargs.pop("indent", 2)
return json.dumps(obj, default=default, indent=indent, **kwargs)
else:
return json.dumps(obj, default=default, **kwargs)
except TypeError:
if pretty:
indent = kwargs.pop("indent", 2)
return json.dumps(to_json_not_implemented(obj), indent=indent, **kwargs)
else:
return json.dumps(to_json_not_implemented(obj), **kwargs)
```

在这里，如果 `pretty` 为 `True`，自定义的 `dumps()` 函数将 `indent` 参数设置为 2（或 `kwargs` 中的自定义值）并调用 `json.dumps` 以生成更易于阅读的 JSON 字符串。如果 `pretty` 为 `False`，函数将调用 `json.dumps` 并传递提供的对象和任何其他关键字参数。

在下面的示例中，`js()` 使用 `dumps()` 将各种类属性序列化为 JSON：

```
