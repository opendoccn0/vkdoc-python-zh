# 文件：homeassistant/helpers/json.py
import json
class JSONEncoder(json.JSONEncoder):
"""支持 Home Assistant 对象的 JSONEncoder。"""
def default(self, o: Any) -> Any:
"""转换 Home Assistant 对象。
将其他对象传递给原始方法。
"""
if isinstance(o, datetime.datetime):
return o.isoformat()
if isinstance(o, set):
return list(o)
if hasattr(o, "as_dict"):
return o.as_dict()
return json.JSONEncoder.default(self, o)
class ExtendedJSONEncoder(JSONEncoder):
"""支持 Home Assistant 对象并回退到 repr(o) 的 JSONEncoder。"""
def default(self, o: Any) -> Any:
"""转换某些对象。
回退到 repr(o)。
"""
if isinstance(o, datetime.timedelta):
return {"__type": str(type(o)), "total_seconds": o.total_seconds()}
if isinstance(o, datetime.datetime):
return o.isoformat()
if isinstance(o, (datetime.date, datetime.time)):
return {"__type": str(type(o)), "isoformat": o.isoformat()}
try:
return super().default(o)
except TypeError:
return {"__type": str(type(o)), "repr": repr(o)}
```

在这段代码中，定义了一个自定义 `JSONEncoder` 类。这个类旨在支持 Home Assistant 对象的序列化。它重写了 `default` 方法，为某些类型的对象提供了自定义序列化逻辑：

*   `datetime.datetime`：使用 `isoformat()` 将 `datetime` 对象转换为 ISO 8601 字符串表示形式。

*   `set`：将集合转换为列表，因为 JSON 不支持集合。

*   *具有* `as_dict` *方法的*对象：如果对象具有 `as_dict` 方法，它将调用此方法以获取对象的字典表示形式。

`ExtendedJSONEncoder` 类基于 `JSONEncoder` 并增加了对其他类型对象的额外支持，对于不受支持的类型，回退到 `repr` 函数。

这些自定义类在库中使用，并在需要自定义编码行为时作为参数传递给 `json.dumps()` 的 `cls` 属性。



### JSONDecoder 类

`JSONDecoder` 类用于将 JSON 格式的字符串转换为 Python 对象。通过继承 `JSONDecoder`，我们可以自定义反序列化过程。

*   通过继承 `JSONDecoder` 并提供自定义钩子（例如 `object_hook`），我们可以定义 JSON 对象应如何转换为复杂或非标准 Python 对象。

*   与 `json.loads` 的集成：我们可以将自定义的 `JSONDecoder` 子类传递给 `json.loads` 函数的 `cls` 参数，以使用自定义反序列化逻辑。

它具有以下签名，其属性类似于 `json.loads()`：

```
class json.JSONDecoder(object_hook=None, parse_float=None, parse_int=None, parse_constant=None, strict=True, object_pairs_hook=None)
```

*参数*：

*   `object_hook` *(默认:* `None`*)*: 一个函数，它将被调用以获取任何对象字面量的解码结果（一个 `dict`）。`object_hook` 的返回值将用于代替 `dict`。

*   `parse_float` *(默认:* `None`*)*: 一个函数，它将被调用以获取每个要解码的 JSON 浮点数的字符串。默认情况下，这相当于 `float(num_str)`。

*   `parse_int` *(默认:* `None`*)*: 一个函数，它将被调用以获取每个要解码的 JSON 整数的字符串。默认情况下，这相当于 `int(num_str)`。

*   `parse_constant` *(默认:* `None`*)*: 一个函数，它将被调用以获取每个要解码的 JSON 常量（`-Infinity`、`Infinity`、`NaN`）的字符串。

*   `strict` *(默认:* `True`*)*: 如果为 `False`，则允许字符串内部包含控制字符。

*   `object_pairs_hook` *(默认:* `None`*)*: 一个函数，它将被调用以获取任何使用有序对列表解码的对象字面量的结果。`object_pairs_hook` 的返回值将用于代替 `dict`。

以下是一个在 Django 中使用的自定义解码器类的示例：

```
