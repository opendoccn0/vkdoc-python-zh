# 文件：superset/commands/dashboard/importers/v0.py
def decode_dashboards(o: dict[str, Any]) -> Any:
"""
函数要传递给 json.loads obj_hook 参数
从 json 表示形式重新创建仪表板对象。
"""
if "__Dashboard__" in o:
return Dashboard(**o["__Dashboard__"])
if "__Slice__" in o:
return Slice(**o["__Slice__"])
if "__TableColumn__" in o:
return TableColumn(**o["__TableColumn__"])
if "__SqlaTable__" in o:
return SqlaTable(**o["__SqlaTable__"])
if "__SqlMetric__" in o:
return SqlMetric(**o["__SqlMetric__"])
if "__datetime__" in o:
return datetime.strptime(o["__datetime__"], "%Y-%m-%dT%H:%M:%S")
return o
def import_dashboards(
content: str,
database_id: Optional[int] = None,
import_time: Optional[int] = None,
) -> None:
"""从流中导入仪表板到数据库"""
current_tt = int(time.time())
import_time = current_tt if import_time is None else import_time
data = json.loads(content, object_hook=decode_dashboards)
```

`object_hook` 参数允许我们指定一个自定义函数，该函数将被调用以处理任何解码的 JSON 对象字面量（一个字典）。该函数的返回值将用于代替字典。在这种情况下，`decode_dashboards` 是一个自定义函数，它处理字典并根据特殊键重新构建特定的对象。当 `json.loads` 遇到一个 JSON 对象时，它将使用该对象的字典表示调用 `decode_dashboards` 函数。`decode_dashboards` 函数检查特定的键（例如，`"__Dashboard__"`、`"__Slice__"`、等）并根据特殊键重新构建相应的 Python 对象（例如，`Dashboard`、`Slice`、`TableColumn`、`SqlaTable`、`SqlMetric`、`datetime`）。如果没有找到任何特殊键，则返回原始字典。

### json.dump() 和 json.load()

`json.dump()` 和 `json.load()` 方法与 `json.dumps()` 和 `json.loads()` 具有类似的签名，但它们使用文件-like 对象而不是字符串。

*   `json.dump(obj, fp, ...)`: 将 `obj` 序列化为 JSON 格式的流到 `fp`（一个支持 `.write()` 的文件-like 对象）

*   `json.load(fp, ...)`: 从 `fp`（一个支持 `.read()` 的文件-like 对象）反序列化 JSON 格式的流到 Python 对象



### JSONEncoder 类

`JSONEncoder` 类用于将 Python 对象转换为 JSON 格式的字符串。通过继承 `JSONEncoder`，我们可以自定义序列化过程。

*   *自定义序列化*：通过继承 `JSONEncoder` 并重写 `default` 方法，我们可以定义复杂或非标准 Python 对象应如何序列化为 JSON。

*   *与* `json.dumps` *集成*：我们可以将自定义的 `JSONEncoder` 子类传递给 `json.dumps` 函数的 `cls` 参数，以使用我们的自定义序列化逻辑。

该类具有以下签名：

```
class json.JSONEncoder(skipkeys=False, ensure_ascii=True, check_circular=True, allow_nan=True, sort_keys=False, indent=None, separators=None, default=None)
```

参数与 `dumps()` 函数中看到的类似。

以下是一些使用自定义 `JSONEncoder` 类的示例：

*示例 1*：**节点**

```
