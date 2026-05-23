# 17. 数据序列化和持久化

在前一章中，我们探讨了使用 `asyncio` 的异步编程，学习了如何在单个线程中高效地处理多个 I/O 密集型操作。

现在，我们将注意力转向数据序列化和持久化——存储、传输和恢复数据时的两个关键概念。序列化是指将数据结构或对象状态转换为可以存储或通过网络发送的格式，稍后可以重建。另一方面，持久化意味着即使在创建它的程序结束后，数据仍然可用。

当我们想要保存应用程序状态、在系统之间共享数据或缓存对象以供以后使用时，这些技术是必不可少的。在本章中，我们将深入了解 Python 为这些任务提供的几个内置工具：

*   `JSON`：一种轻量级、基于文本的格式，既易于人类阅读和编写，也易于机器解析和生成。它广泛用于 API、Web 应用程序、配置文件和数据存储中的数据交换。
*   `Pickle`：一种 Python 特定的二进制格式，能够序列化复杂的 Python 对象。
*   `Shelve`：一个模块，提供类似字典的 API，用于在文件中持久化 Python 对象。
*   `Marshal`：Python 内部使用的低级格式，主要用于序列化代码对象。
*   `CSV`：一种简单的文本格式，用于处理表格数据，与许多工具兼容。
*   `XML`：一种结构化、可扩展的标记格式，常用于数据交换和配置文件。

在本章结束时，我们将了解根据用例和数据可移植性需求，何时以及如何有效地使用这些工具。

## JSON

Python 中的 `json` 模块提供了一种简单高效的方式来处理 JSON（JavaScript 对象表示法）数据。JSON 是一种轻量级的数据交换格式，易于人类阅读和编写，也易于机器解析和生成。它广泛用于 API、Web 应用程序、配置文件和数据存储中的数据交换。

`json` 模块提供了将 Python 对象序列化为 JSON 格式字符串以及将 JSON 字符串反序列化为 Python 对象的方法。在接下来的部分中，我们将探讨模块提供的各种函数和类。

### json.dumps()

`json.dumps()` 方法将 Python 对象序列化为 JSON 格式的字符串。

函数的签名如下：

```
json.dumps(obj, *, skipkeys=False, ensure_ascii=True, check_circular=True, allow_nan=True, cls=None, indent=None, separators=None, default=None, sort_keys=False)
```

*参数*:

*   `obj`: 要序列化的 Python 对象。
*   `skipkeys` *(默认:* `False`*)*: 如果为 `True`，则跳过不是基本类型（str、int、float、bool、None）的字典键，而不是引发 `TypeError`。
*   `ensure_ascii` *(默认:* `True`*)*: 如果为 `True`，输出将仅包含 ASCII 字符，非 ASCII 字符将被转义。如果为 `False`，输出可以包含非 ASCII 字符。
*   `check_circular` *(默认:* `True`*)*: 如果为 `True`，函数将检查循环引用，如果找到任何循环引用，则引发 `ValueError`。如果为 `False`，循环引用将导致 `OverflowError` 或更坏的情况。
*   `allow_nan` *(默认:* `True`*)*: 如果为 `True`，`NaN`、`Infinity` 和 `-Infinity` 将被序列化为这样的值。如果为 `False`，如果遇到这些值，将引发 `ValueError`。
*   `cls` *(默认:* `None`*)*: 用于序列化对象的自定义 `JSONEncoder` 子类。如果没有提供，则使用默认的 `JSONEncoder`。
*   `indent` *(默认:* `None`*)*: 如果提供了非负整数或字符串，则将使用它以该缩进级别美化打印 JSON 输出。如果为 `None`，则使用最紧凑的表示形式。
*   `separators` *(默认:* `None`*)*: 一个元组，指定如何分隔 JSON 输出中的项。默认为 `(',', ': ')`。对于最紧凑的表示形式，我们可以使用 `(',', ':')`。
*   `default` *(默认:* `None`*)*: 一个函数，在无法使用默认方式序列化对象时被调用。它应该返回对象的序列化版本或引发 `TypeError`。
*   `sort_keys` *(默认:* `False`*)*: 如果为 `True`，输出将按字典键排序。

以下是一些在开源项目中使用 `json.dumps()` 的示例：

```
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
# 文件：modules/processing.py
class Processed:
    ...
    def js(self):
        obj = {
            "prompt": self.all_prompts[0],
            "all_prompts": self.all_prompts,
            "negative_prompt": self.all_negative_prompts[0],
            "all_negative_prompts": self.all_negative_prompts,
            "seed": self.seed,
            "all_seeds": self.all_seeds,
            "subseed": self.subseed,
            "all_subseeds": self.all_subseeds,
            "subseed_strength": self.subseed_strength,
            "width": self.width,
            "height": self.height,
            "sampler_name": self.sampler_name,
            "cfg_scale": self.cfg_scale,
            "steps": self.steps,
            "batch_size": self.batch_size,
            "restore_faces": self.restore_faces,
            "face_restoration_model": self.face_restoration_model,
            "sd_model_name": self.sd_model_name,
            "sd_model_hash": self.sd_model_hash,
            "sd_vae_name": self.sd_vae_name,
            "sd_vae_hash": self.sd_vae_hash,
            "seed_resize_from_w": self.seed_resize_from_w,
            "seed_resize_from_h": self.seed_resize_from_h,
            "denoising_strength": self.denoising_strength,
            "extra_generation_params": self.extra_generation_params,
            "index_of_first_image": self.index_of_first_image,
            "infotexts": self.infotexts,
            "styles": self.styles,
            "job_timestamp": self.job_timestamp,
            "clip_skip": self.clip_skip,
            "is_using_inpainting_conditioning": self.is_using_inpainting_conditioning,
            "version": self.version,
        }
        return json.dumps(obj, default=lambda o: None)
```

当 `json.dumps` 遇到它无法序列化的对象时，它将使用该对象作为参数调用 `default` 函数。在这种情况下，`default` 函数是 `lambda o: None`，这意味着它将为任何不可序列化的对象返回 `None`。

### json.loads()

`json.loads()` 方法将 JSON 格式的字符串反序列化为 Python 对象。

其签名如下：

```
json.loads(s, *, cls=None, object_hook=None, parse_float=None, parse_int=None, parse_constant=None, object_pairs_hook=None)
```

*参数*:

*   `s`: 要反序列化的 JSON 格式的字符串。
*   `cls` *(默认:* `None`*)*: 用于反序列化 JSON 字符串的自定义 JSONDecoder 子类。如果没有提供，则使用默认的 `JSONDecoder`。
*   `object_hook` *(默认:* `None`*)*: 一个函数，它将被调用以处理任何解码的对象字面量（一个 `dict`）。`object_hook` 的返回值将用于代替 `dict`。
*   `parse_float` *(默认:* `None`*)*: 一个函数，它将被调用以处理每个要解码的 JSON 浮点数的字符串。默认情况下，这相当于 `float(num_str)`。
*   `parse_int` *(默认:* `None`*)*: 一个函数，它将被调用以处理每个要解码的 JSON 整数的字符串。默认情况下，这相当于 `int(num_str)`。
*   `parse_constant` *(默认:* `None`*)*: 一个函数，它将被调用以处理每个要解码的 JSON 常量（`-Infinity`、`Infinity`、`NaN`）的字符串。
*   `object_pairs_hook` *(默认:* `None`*)*: 一个函数，它将被调用以处理任何使用有序对列表解码的对象字面量。`object_pairs_hook` 的返回值将用于代替 `dict`。

以下将探讨 `loads()` 的一些使用示例：

*示例 1*: **Posthog**

```
# 文件：posthog/utils.py
import json
def decompress(data: Any, compression: str):
    ...
    try:
        # 使用自定义的 parse_constant 处理 NaN、Infinity 等。
        data = json.loads(data, parse_constant=lambda x: None)
    except (json.JSONDecodeError, UnicodeDecodeError) as error_main:
        if compression == "":
            ...
```

当 `json.loads` 在 JSON 字符串中遇到 `NaN`、`Infinity` 或 `-Infinity` 时，它将调用 `parse_constant` 函数。在这种情况下，`parse_constant` 是一个 lambda 函数，它将这些特殊常量替换为 `None`。

*示例 2*: **Cobalt**

```
# 文件：v8/tools/v8_presubmit.py
def _CheckStatusFileForDuplicateKeys(filepath):
    comma_space_bracket = re.compile(", *]")
    lines = []
    with open(filepath) as f:
        for line in f.readlines():
            # 跳过所有注释行。
            if line.lstrip().startswith("#"):
                continue
            ...
    contents = "\n".join(lines)
    ...
    status = {"success": True}
    def check_pairs(pairs):
        keys = {}
        for key, value in pairs:
            if key in keys:
                print("%s: Error: duplicate key %s" % (filepath, key))
                status["success"] = False
            keys[key] = True
    json.loads(contents, object_pairs_hook=check_pairs)
    return status["success"]
```

在这个片段中，定义了一个函数 `check_pairs`，用于检查 JSON 内容中的重复键。如果发现重复键，它将打印错误消息并将状态设置为 `False`。使用 `json.loads` 并将 `object_pairs_hook` 参数设置为 `check_pairs` 加载 JSON 内容，这允许它在加载过程中检查重复键。

*示例 3*: **Apache Superset**

```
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

## json.dump() 和 json.load()

`json.dump()` 和 `json.load()` 方法与 `json.dumps()` 和 `json.loads()` 具有类似的签名，但它们使用文件-like 对象而不是字符串。

*   `json.dump(obj, fp, ...)`: 将 `obj` 序列化为 JSON 格式的流到 `fp`（一个支持 `.write()` 的文件-like 对象）
*   `json.load(fp, ...)`: 从 `fp`（一个支持 `.read()` 的文件-like 对象）反序列化 JSON 格式的流到 Python 对象

## JSONEncoder 类

`JSONEncoder` 类用于将 Python 对象转换为 JSON 格式的字符串。通过继承 `JSONEncoder`，我们可以自定义序列化过程。

*   `自定义序列化`：通过继承 `JSONEncoder` 并重写 `default` 方法，我们可以定义复杂或非标准 Python 对象应如何序列化为 JSON。
*   `与 json.dumps 集成`：我们可以将自定义的 `JSONEncoder` 子类传递给 `json.dumps` 函数的 `cls` 参数，以使用我们的自定义序列化逻辑。

该类具有以下签名：

```python
class json.JSONEncoder(skipkeys=False, ensure_ascii=True, check_circular=True, allow_nan=True, sort_keys=False, indent=None, separators=None, default=None)
```

参数与 `dumps()` 函数中看到的类似。

以下是一些使用自定义 `JSONEncoder` 类的示例：

`示例 1`：节点

```python
# 文件：node/deps/v8/tools/locs.py
class LocsEncoder(json.JSONEncoder):
    def default(self, o):
        if isinstance(o, File):
            return {"file": o.file, "target": o.target, "loc": o.loc, "in_bytes": o.in_bytes,
                    "expanded": o.expanded, "expanded_bytes": o.expanded_bytes}
        if isinstance(o, Group):
            return {"name": o.name, "loc": o.loc, "in_bytes": o.in_bytes,
                    "expanded": o.expanded, "expanded_bytes": o.expanded_bytes}
        if isinstance(o, Results):
            return {"groups": o.groups, "units": o.units,
                    "source_dependencies": o.source_dependencies,
                    "header_dependents": o.header_dependents}
        return json.JSONEncoder.default(self, o)
```

提供的代码中的 `LocsEncoder` 类是一个自定义 JSON 编码器，它扩展了 `json.JSONEncoder` 类以处理特定自定义对象（`File`、`Group` 和 `Results`）的序列化。通过重写 `default` 方法，它检查正在序列化的对象的类型，并在对象匹配指定的类型之一时返回对象的属性字典表示。对于 `File` 对象，它包括 `file`、`target`、`loc`、`in_bytes`、`expanded` 和 `expanded_bytes` 等属性。对于 `Group` 对象，它包括 `name`、`loc`、`in_bytes`、`expanded` 和 `expanded_bytes`。对于 `Results` 对象，它包括 `groups`、`units`、`source_dependencies` 和 `header_dependents`。如果对象不匹配这些类型之一，它将回退到 `json.JSONEncoder` 提供的默认序列化方法。

这在使用代码库时被使用，如下所示：

```python
def Main():
    out = sys.stdout
    if ARGS['json']:
        out = sys.stderr
    ...
    with tempfile.TemporaryDirectory(dir='/tmp/', prefix="locs.") as temp:
        ...
        if ARGS['json']:
            print(json.dumps(result, ensure_ascii=False, cls=LocsEncoder))
        ...
```

在这里，`dumps` 使用我们定义的自定义编码器被调用。

`示例 2`：homeassistant

```python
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
*   `具有 as_dict 方法的对象`：如果对象具有 `as_dict` 方法，它将调用此方法以获取对象的字典表示形式。

`ExtendedJSONEncoder` 类基于 `JSONEncoder` 并增加了对其他类型对象的额外支持，对于不受支持的类型，回退到 `repr` 函数。

这些自定义类在库中使用，并在需要自定义编码行为时作为参数传递给 `json.dumps()` 的 `cls` 属性。

## JSONDecoder 类

`JSONDecoder` 类用于将 JSON 格式的字符串转换为 Python 对象。通过继承 `JSONDecoder`，我们可以自定义反序列化过程。

*   通过继承 `JSONDecoder` 并提供自定义钩子（例如 `object_hook`），我们可以定义 JSON 对象应如何转换为复杂或非标准 Python 对象。
*   与 `json.loads` 的集成：我们可以将自定义的 `JSONDecoder` 子类传递给 `json.loads` 函数的 `cls` 参数，以使用自定义反序列化逻辑。

它具有以下签名，其属性类似于 `json.loads()`：

```python
class json.JSONDecoder(object_hook=None, parse_float=None, parse_int=None, parse_constant=None, strict=True, object_pairs_hook=None)
```

`参数`：

*   `object_hook` *(默认:* `None`*)*: 一个函数，它将被调用以获取任何对象字面量的解码结果（一个 `dict`）。`object_hook` 的返回值将用于代替 `dict`。
*   `parse_float` *(默认:* `None`*)*: 一个函数，它将被调用以获取每个要解码的 JSON 浮点数的字符串。默认情况下，这相当于 `float(num_str)`。
*   `parse_int` *(默认:* `None`*)*: 一个函数，它将被调用以获取每个要解码的 JSON 整数的字符串。默认情况下，这相当于 `int(num_str)`。
*   `parse_constant` *(默认:* `None`*)*: 一个函数，它将被调用以获取每个要解码的 JSON 常量（`-Infinity`、`Infinity`、`NaN`）的字符串。
*   `strict` *(默认:* `True`*)*: 如果为 `False`，则允许字符串内部包含控制字符。
*   `object_pairs_hook` *(默认:* `None`*)*: 一个函数，它将被调用以获取任何使用有序对列表解码的对象字面量的结果。`object_pairs_hook` 的返回值将用于代替 `dict`。

以下是一个在 Django 中使用的自定义解码器类的示例：

```python
# 文件：django/contrib/messages/storage/cookie.py
class MessageDecoder(json.JSONDecoder):
    """
    解码包含序列化 ``Message`` 实例的 JSON。
    """
    def process_messages(self, obj):
        if isinstance(obj, list) and obj:
            if obj[0] == MessageEncoder.message_key:
                if obj[1]:
                    obj[3] = mark_safe(obj[3])
                return Message(*obj[2:])
            return [self.process_messages(item) for item in obj]
        if isinstance(obj, dict):
            return {key: self.process_messages(value) for key, value in obj.items()}
        return obj

    def decode(self, s, **kwargs):
        decoded = super().decode(s, **kwargs)
        return self.process_messages(decoded)
```

代码中的 `MessageDecoder` 类是一个自定义 JSON 解码器，它扩展了 Python 内置的 `json.JSONDecoder`，以处理包含序列化 `Message` 实例的 JSON 数据的反序列化。它重写了 `decode` 方法，首先使用标准的 JSON 解码过程将 JSON 字符串解码为 Python 对象。然后，它通过 `process_messages` 方法处理解码后的对象，该方法递归遍历对象结构。如果它遇到以特定 `message_key` 开始的列表（表示序列化的 `Message`），它将重建 `Message` 对象，如果需要，可选地将其内容标记为安全。对于列表和字典，它递归处理每个元素或键值对，以确保所有嵌套的 `Message` 实例都得到正确解码。

Python 的 `json` 模块文档警告我们，在解析来自不受信任来源的数据时可能会出现问题：

*   解析来自不受信任来源的 JSON 数据时要小心。恶意 JSON 字符串可能导致解码器消耗大量 CPU 和内存资源。建议限制要解析的数据的大小。

建议限制接收到的不受信任数据的大小，以防止服务器资源耗尽。

## Pickle

Python 中的 `pickle` 模块是一个强大的工具，用于序列化和反序列化 Python 对象结构，也称为“pickle”和“unpickle”。这个过程允许复杂的数据类型，如列表、字典和自定义对象，被转换为字节流，然后可以存储在文件中或通过网络传输。稍后，可以将此字节流重新构建回原始对象。`pickle` 模块特别适用于保存程序状态、缓存数据或在不同 Python 程序之间传输数据。它支持广泛的 Python 数据类型，并设计为易于使用，同时提供强大的对象序列化功能。

在使用此模块时，我们应该意识到可能遇到的安全问题。Python 文档警告我们以下内容：

*   `pickle` 模块**不安全**。仅反序列化您信任的数据。
*   可能构造恶意 pickle 数据，在反序列化过程中执行任意代码。永远不要反序列化可能来自不受信任的来源或可能被篡改的数据。
*   如果您需要确保数据未被篡改，请考虑使用 `hmac`（[`docs.python.org/3/library/hmac.html#module-hmac`](https://docs.python.org/3/library/hmac.html#module-hmac)）对数据进行签名。
*   如果您正在处理不受信任的数据，则可能更合适的序列化格式是 `json`（[`docs.python.org/3/library/json.html#module-json`](https://docs.python.org/3/library/json.html#module-json)）。

这意味着反序列化不受信任或用户提供的数据是危险的。攻击者可以构造一个 pickle 存储文件，当反序列化时，在服务器上执行任意代码。因此，在处理不受信任的数据时，应强制执行额外的检查。

### Pickle 模块函数

`pickle` 模块函数与 `json` 模块中的函数类似，提供了一种简单的方法来序列化和反序列化 Python 对象。`pickle` 模块中的关键函数包括 `pickle.dumps`，用于将对象序列化为字节流，`pickle.loads`，用于将字节流反序列化为对象，`pickle.dump`，用于将序列化对象写入文件对象，以及 `pickle.load`，用于从文件对象读取和反序列化对象。

### `pickle.dump`

该函数的签名如下：

```
pickle.dump(obj, protocol=None, *, fix_imports=True, buffer_callback=None)
```

*参数*：

*   `obj`: 要序列化的 Python 对象
*   `protocol`: 一个可选的整数，指定要使用的序列化协议。如果没有指定，则使用默认协议
*   `fix_imports`: 一个布尔标志，当设置为 `True` 时，尝试将新的 Python 3 名称映射到 Python 2 中使用的旧模块名称，以确保兼容性
*   `buffer_callback`: 一个可选的可调用对象，可以用来处理带外缓冲区

### `pickle.load`

`load()` 函数具有以下签名：

```
pickle.load(obj, *, fix_imports=True, encoding="ASCII", errors="strict", buffers=None)
```

*参数*:

*   `obj`: 需要反序列化的 Python 对象。
*   `fix_imports`: 一个布尔标志，当设置为 `True` 时，尝试将旧的 Python 2 名称映射到 Python 3 中使用的新的模块名称，以确保兼容性。
*   `encoding`: 用于解码 `str` 对象的编码。默认为 `"ASCII"`。
*   `errors`: 用于解码错误的错误处理方案。默认为 `"strict"`。
*   `buffers`: 可选的带外缓冲区列表。

以下我们将从开源项目中看到这些函数的示例：

*示例 1*: **Scrapy**

```
# 文件：scrapy/extensions/httpcache.py
class FilesystemCacheStorage:
    def store_response(
        self, spider: Spider, request: Request, response: Response
    ) -> None:
        """将给定的响应存储在缓存中。"""
        rpath = Path(self._get_request_path(spider, request))
        if not rpath.exists():
            rpath.mkdir(parents=True)
        metadata = {
            "url": request.url,
            "method": request.method,
            "status": response.status,
            "response_url": response.url,
            "timestamp": time(),
        }
        with self._open(rpath / "meta", "wb") as f:
            f.write(to_bytes(repr(metadata)))
        with self._open(rpath / "pickled_meta", "wb") as f:
            pickle.dump(metadata, f, protocol=4)
        with self._open(rpath / "response_headers", "wb") as f:
            f.write(headers_dict_to_raw(response.headers))
        with self._open(rpath / "response_body", "wb") as f:
            f.write(response.body)
        with self._open(rpath / "request_headers", "wb") as f:
            f.write(headers_dict_to_raw(request.headers))
        with self._open(rpath / "request_body", "wb") as f:
            f.write(request.body)

    def _read_meta(self, spider: Spider, request: Request) -> Optional[Dict[str, Any]]:
        rpath = Path(self._get_request_path(spider, request))
        metapath = rpath / "pickled_meta"
        if not metapath.exists():
            return None  # not found
        mtime = metapath.stat().st_mtime
        if 0 < self.expiration_secs < time() - mtime:
            return None  # expired
        with self._open(metapath, "rb") as f:
            return cast(Dict[str, Any], pickle.load(f))  # nosec
```

代码中的 `pickle` 和 `unpickle` 操作如下：

*   `pickle.dump` 在 `store_response` 方法中的使用：
    *   它将元数据字典序列化并将其写入文件。
    *   元数据存储在请求特定目录中的名为 `pickled_meta` 的文件中。
    *   此处的代码指定 `protocol=4` 进行序列化，这是一个在 Python 3.4 中引入的更有效的二进制格式。
*   `pickle.load` 在 `_read_meta` 方法中的使用：
    *   它将元数据从文件反序列化回字典。
    *   它从请求特定目录中的 `pickled_meta` 文件中读取，该文件是 `dump` 操作的一部分。

*示例 2*: **Lichess/Lila**

```
# 文件：lila/bin/deploy
@contextlib.contextmanager
def workflow_run_db(repo):
    with open(os.path.join(repo.common_dir, "workflow_runs.pickle"), "ab+") as f:
        try:
            f.seek(0)
            db = pickle.load(f)
        except EOFError:
            print("Created workflow run database.")
            db = {}
        yield db
        f.seek(0)
        f.truncate()
        pickle.dump(db, f)
        print("Saved workflow run database.")
```

在这个片段中，`workflow_run_db` 中的 `pickle.load` 从 `workflow_runs` pickle 文件中反序列化工作流程运行数据库。最初，脚本以追加二进制加模式 (`"ab+"`) 打开 `workflow_runs.pickle` 文件，这允许读写，并使用 `f.seek(0)` 将文件指针移动到文件的开头。然后它尝试使用 `pickle.load(f)` 加载数据库。如果文件为空（导致 `EOFError`），则初始化一个空字典 (`db = {}`) 并打印一条消息，指示已创建新的数据库。

在这里，`workflow_run_db` 函数用作上下文管理器。当上下文管理器退出时，文件内容将被清除，并使用 `pickle.dump()` 将更新的 db 字典写入。

### `pickle.loads()` 和 `pickle.dumps()`

`pickle.loads()` 和 `pickle.dumps()` 函数与 `pickle.load()` 和 `pickle.dump()` 类似，但它们直接在字节流上操作，而不是在文件-like 对象上操作。这允许在内存中对 Python 对象进行序列化和反序列化。

### Pickler 和 Unpickler 类

Python 中的 `Pickler` 和 `Unpickler` 类是 `pickle` 模块的一部分，该模块用于序列化和反序列化 Python 对象结构。序列化，也称为 pickling，是将 Python 对象转换为字节流的过程，而反序列化，或 unpickling，是将字节流转换回 Python 对象的相反过程。

`Pickler` 类负责将序列化的字节流写入文件或类似文件的对象，而 `Unpickler` 类读取字节流并重新构建原始对象。与高级的 `pickle.dump` 和 `pickle.load` 函数相比，这些类提供了对 pickling 和 unpickling 过程的更多控制。

`Pickler` 和 `Unpickler` 的参数与 `pickle.dump` 和 `pickle.load` 函数中使用的参数类似。当我们需要定义自定义的 pickling 行为时，这些类可以被子类化。

以下代码片段说明了如何使用自定义的 `Pickler` 类来修改 pickling 行为：

```
import pickle
import copyreg
import datetime

class CustomPickler(pickle.Pickler):
    def __init__(self, file, protocol=None):
        super().__init__(file, protocol)
        self.dispatch_table = copyreg.dispatch_table.copy()
        # 为 datetime 对象添加自定义 pickling 函数
        self.dispatch_table[datetime.datetime] = self.pickle_datetime

    def pickle_datetime(self, obj):
        return type(obj), (obj.isoformat(),)

    def save(self, obj):
        t = type(obj)
        f = self.dispatch_table.get(t)
        if f:
            f(self, obj)  # 调用自定义 pickler
        else:
            super().save(obj)  # 回退到默认 pickling

data = {"name": "John Doe", "timestamp": datetime.datetime.now()}
with open("data.pickle", "wb") as file:
    CustomPickler(file).dump(data)
```

在这个例子中：

1.  我们定义了一个继承自 `pickle.Pickler` 的 `CustomPickler` 类。
2.  在 `__init__` 方法中，我们创建了一个默认调度表的副本，并添加了我们为 `datetime` 对象定义的自定义 pickling 函数。
3.  我们定义了一个自定义的 pickling 函数，`pickle_datetime`，它将 datetime 对象转换为它的 ISO 格式字符串。
4.  我们重写了 `save` 方法以使用我们的自定义调度表。如果找到了针对对象类型的自定义 pickler，则使用它；否则，回退到默认的 pickling 行为。

要反序列化此数据，我们可以使用以下定义的自定义 unpickler：

```
import pickle
import datetime

class CustomUnpickler(pickle.Unpickler):
    def find_class(self, module, name):
        if module == "datetime" and name == "datetime":
            return self.unpickle_datetime
        return super().find_class(module, name)

    def unpickle_datetime(self, iso_string):
        return datetime.datetime.fromisoformat(iso_string)
```

在这里，`Unpickler` 类被重写以定义自定义 unpickling 行为。`pickle.Unpickler` 类从二进制文件或字节流中读取对象的 pickled 表示形式，并重新构建原始对象。与高级的 `pickle.load()` 函数相比，这个类提供了对 unpickling 过程的更细粒度的控制。通过使用 `Unpickler`，我们可以自定义反序列化过程，处理自定义对象类型，并管理 unpickling 不可信数据的安全性方面。

在上述定义的 `CustomUnpickler` 类中：

*   我们重写了 `find_class` 方法。当 unpickler 遇到需要重建的类时，会调用此方法。
*   在 `find_class` 中，我们检查模块和名称是否对应于 `datetime.datetime`。如果是，我们返回我们的自定义 `unpickle_datetime` 方法。
*   `unpickle_datetime` 方法接受 ISO 格式字符串（这是我们如何在 CustomPickler 中 pickling datetime 的方式），并使用 `datetime.fromisoformat()` 重建 datetime 对象。
*   对于所有其他类，我们通过调用超类的 `find_class` 方法回退到默认行为。

以下是一个 `Unpickler` 类的开源使用示例：

# 文件：dill/_dill.py

```python
from pickle import Unpickler as StockUnpickler

class Unpickler(StockUnpickler):
    """python's Unpickler 扩展到解释器会话和更多类型"""
    from .settings import settings
    _session = False

    def find_class(self, module, name):
        if (module, name) == ("__builtin__", "__main__"):
            return self._main.__dict__  # XXX: above set w/save_module_dict
        elif (module, name) == ("__builtin__", "NoneType"):
            return type(None)  # XXX: 特殊情况：NoneType 缺失
        if module == "dill.dill":
            module = "dill._dill"
        return StockUnpickler.find_class(self, module, name)

    def __init__(self, *args, **kwds):
        settings = Pickler.settings
        _ignore = kwds.pop("ignore", None)
        StockUnpickler.__init__(self, *args, **kwds)
        self._main = _main_module
        self._ignore = settings["ignore"] if _ignore is None else _ignore

    def load(self):  # NOTE: 如果设置更改，需要更新属性
        obj = StockUnpickler.load(self)
        if type(obj).__module__ == getattr(_main_module, "__name__", "__main__"):
            if not self._ignore:
                # 将对象类指向主模块
                try:
                    obj.__class__ = getattr(self._main, type(obj).__name__)
                except (AttributeError, TypeError):
                    pass  # 定义在一个文件中
                # _main_module.__dict__.update(obj.__dict__) #XXX: 应该更新全局变量？
        return obj

    load.__doc__ = StockUnpickler.load.__doc__
    pass
```

在这个例子中，自定义 unpickler 类继承自 `pickle` 模块的标准 `Unpickler` 类，并添加了几个增强和自定义。

在这个代码中，`find_class` 和 `__init__` 方法被重写。

*   `__init__` 方法初始化自定义 `Unpickler` 并包含额外的设置：
    *   它从 `Pickler` 类检索设置。
    *   它包含一个 `ignore` 关键字参数，用于控制在 unpickling 过程中是否应忽略某些对象。
*   `find_class` 方法
    *   `find_class` 方法负责在 unpickling 过程中定位和返回给定模块和名称的类对象。自定义实现包括对某些情况的特殊处理：
        *   如果模块和名称是 `("__builtin__", "__main__")`，则返回主模块的字典。
        *   如果模块和名称是 `("__builtin__", "NoneType")`，则返回 `NoneType`。
        *   如果模块是 `dill.dill`，则调整模块名称为 `dill._dill` 以实现兼容性。
*   `load` 方法负责从 pickle 数据流中读取和重建下一个对象。自定义实现包括对在主模块中定义的对象的额外处理：
    *   它调用标准的 `StockUnpickler.load` 方法来加载对象。
    *   如果对象的类型定义在主模块中，并且 `_ignore` 设置未启用，则尝试将对象的类指向主模块中的类定义。

## 可序列化

以下是 Python 中可以序列化的类型列表：

*   *内置常量*：`None`、`True`、`False`、`Ellipsis` 和 `NotImplemented`
*   *数字*：整数、浮点数和复数
*   *序列和集合*：字符串、字节、字节数组、元组、列表、集合和仅包含可序列化对象的字典
*   *函数*：可以从模块顶层访问的内置和用户定义函数（使用 `def` 定义，而不是 `lambda`）
*   *类*：可以从模块顶层访问的类
*   *类实例*：调用 `__getstate__()` 的结果可序列化的此类实例

尝试序列化不可序列化的对象将引发 `PicklingError` 异常。

以下是一些示例，说明可以序列化什么：

### 示例 1：序列化基本数据类型

```python
import pickle

data = {
    "integer": 42,
    "float": 3.14,
    "string": "hello",
    "list": [1, 2, 3],
    "dict": {"key": "value"},
}

# 序列化数据
with open("data.pkl", "wb") as f:
    pickle.dump(data, f)

# 反序列化数据
with open("data.pkl", "rb") as f:
    loaded_data = pickle.load(f)
    print(loaded_data)
    """
    {
        "integer": 42,
        "float": 3.14,
        "string": "hello",
        "list": [1, 2, 3],
        "dict": {"key": "value"},
    }
    """
```

### 示例 2：序列化用户定义的类对象

```python
import pickle

class MyClass:
    def __init__(self, value):
        self.value = value

obj = MyClass(10)

# 序列化对象
with open("object.pkl", "wb") as f:
    pickle.dump(obj, f)

# 反序列化对象
with open("object.pkl", "rb") as f:
    loaded_obj = pickle.load(f)
    print(loaded_obj.value)  # 输出：10
```

在这些示例中，我们展示了如何序列化和反序列化基本数据类型以及用户定义的类。

## 序列化限制

### 序列化类限制

类通过其完全限定名称进行序列化，这意味着只存储类名及其所属的模块。类的实际代码和数据不进行序列化。这表明定义模块必须在反序列化环境中可导入，并且模块必须包含指定的类。如果这些条件不满足，将引发异常。

```python
# 文件：dir/pickling_example_1.py
import pickle

class MyClass:
    attr = "class attribute"
    def __init__(self, value):
        self.value = value

obj = MyClass(10)

# 序列化对象
with open("class.pkl", "wb") as f:
    pickle.dump(obj, f)
```

上面的代码片段将对象序列化并存储在“class.pkl”文件中。我们可以尝试从另一个文件中反序列化相同的对象。

```python
# 文件：dir/pickling_example_2.py
import pickle

class MyClass:
    def __init__(self, value):
        self.value = value

# 反序列化对象
with open("class.pkl", "rb") as f:
    loaded_obj = pickle.load(f)
    print(loaded_obj.value)  # 输出：10
    print(hasattr(loaded_obj, "attr"))  # 输出：False
```

在这个示例中，类 `MyClass` 被序列化和反序列化。请注意，类属性 `attr` 没有从 pickle 文件中恢复。在反序列化后，属性似乎丢失了。这是预期的，因为第二个文件中定义的 `MyClass` 没有包含该属性。此外，如果我们尝试在对象反序列化的地方完全省略 `MyClass` 的定义，这将导致错误。

我们可以看到，如果类在序列化和反序列化操作期间的定义发生变化，序列化和反序列化类对象可能会出现意外的行为。

### 类构造函数行为

当类实例被反序列化时，其 `__init__()` 方法通常不会被调用。相反，创建一个未初始化的实例，然后从 pickle 文件中恢复其属性。

```python
# 文件：dir/init_1.py
import pickle

class MyClass:
    def __init__(self, value):
        self.value = value
        print("Initialized with value:", value)

obj = MyClass(10)

# 序列化对象
with open("class_instance.pkl", "wb") as f:
    pickle.dump(obj, f)
"""输出：
Initialized with value: 10
"""
```

在上面的代码中，`obj` 实例被序列化并存储。此对象可以像以下代码片段中那样被反序列化：

```python
# 文件：dir/init_2.py
import pickle

class MyClass:
    def __init__(self, value):
        self.value = value
        print("Initialized with value:", value)

# 反序列化对象
with open("class_instance.pkl", "rb") as f:
    loaded_obj = pickle.load(f)
    print(loaded_obj.value)
"""输出：

"""
```

在上面的代码中，从 pickle 文件中加载的存储对象，并打印 `.value` 属性。请注意，`__init__` 构造函数没有被运行。实例以未初始化的状态创建，然后从 pickle 文件中恢复其属性。

### 序列化函数限制

函数，无论是内置的还是用户定义的，也通过其完全限定名称进行序列化。这意味着只存储函数名及其所属的模块和类名。函数的代码及其任何属性都不进行序列化。因此，定义模块必须在反序列化环境中可导入，并且模块必须包含指定的函数。

```python
import pickle

def my_function(x):
    return x * x

# 序列化函数
with open("function.pkl", "wb") as f:
    pickle.dump(my_function, f)

def my_function(x):
    return x + x

# 反序列化函数
with open("function.pkl", "rb") as f:
    loaded_function = pickle.load(f)
    print(loaded_function(5))  # 输出：10
```

在这个示例中，函数 `my_function` 被序列化和反序列化。函数的代码没有存储在 pickle 文件中；只存储了其名称及其所属的模块。反序列化环境中的模块必须可导入，以便正确恢复函数。在这种情况下，在反序列化之前重新定义函数，并在运行时使用最新的定义。

## 序列化有状态对象

当在 Python 中处理有状态对象时，`__setstate__()` 和 `__getstate__()` 方法允许我们定义如何保存和恢复对象的状态，这在序列化和反序列化这些对象时非常有用。

### `__getstate__()` 方法

当对象被序列化时，会调用 `__getstate__()` 方法。它应该返回一个表示对象状态的字典。此字典可以包括需要保存的任何属性。

### `__setstate__()` 方法

当对象被反序列化时，会调用 `__setstate__()` 方法。它用于定义从 pickle 重新创建保存对象的操作。

以下是一个演示如何使用这些方法的示例：

```python
import pickle

class MyClass:
    def __init__(self, name, age):
        self.name = name
        self.age = age
        self._secret = "This is a secret attribute"

    def __getstate__(self):
        # 返回表示对象状态的字典
        state = self.__dict__.copy()
        # 从状态中删除 _secret 属性
        del state["_secret"]
        return state

    def __setstate__(self, state):
        # 恢复对象的状态
        self.__dict__.update(state)
        # 恢复 _secret 属性
        self._secret = "This is a secret attribute"

# 创建 MyClass 的实例
obj = MyClass("Alice", 30)

# 序列化对象
serialized_obj = pickle.dumps(obj)

# 反序列化对象
deserialized_obj = pickle.loads(serialized_obj)
print(deserialized_obj.name)  # 输出：Alice
print(deserialized_obj.age)  # 输出：30
print(deserialized_obj._secret)  # 输出：This is a secret attribute
```

在这个示例中，`__getstate__()` 方法在序列化之前从状态字典中删除 `_secret` 属性。`__setstate__()` 方法在反序列化之后恢复 `_secret` 属性。

## Pickle 与 JSON 的比较

当决定在数据序列化之间使用 JSON 和 pickle 时，需要考虑各种因素，例如人类可读性、互操作性、类型支持和安全性。

### 人类可读性

*   *JSON*: JSON 易于人类阅读和理解，使其适合用于配置文件、数据交换和调试。
*   *Pickle*: Pickle 并非设计为人类可读，这可能会使其难以手动检查或修改序列化数据。

### 互操作性

*   *JSON*: JSON 被广泛应用于不同的编程语言和系统中，使其成为跨不同平台之间数据交换的多功能选择。
*   *Pickle*: Pickle 是特定于 Python 的，并不打算在 Python 生态系统之外使用，这限制了它与其它语言的互操作性。

### 类型支持

*   *JSON*: 默认情况下，JSON 只能表示 Python 内置类型的一个子集（例如，字典、列表、字符串、数字），并且不支持自定义类。
*   *Pickle*: Pickle 可以表示大量的 Python 类型，包括自定义类，通常可以自动表示，这使得它适合复杂的数据结构。

### 安全性

*   *JSON*: 反序列化不受信任的 JSON 不会造成任意代码执行的风险，这使得它处理来自不受信任源的数据时更安全。在解析 JSON 时，资源耗尽攻击仍然可能发生。
*   *Pickle*: 反序列化不受信任的 pickle 数据可以创建任意代码执行漏洞，因此它只应在受信任的数据源中使用。

### 性能

*   *JSON*: 由于其基于文本的本质以及将 Python 类型转换为字符串表示并返回的需要，序列化和反序列化较慢。它不是针对速度或二进制数据优化的。
*   *Pickle*: 通常在序列化和反序列化方面都要快得多。它直接与 Python 的内存结构工作，并使用紧凑的二进制格式，尤其是在使用更高版本的协议（例如，协议 4 或 5）时。

基于上述因素，以下是一些关于何时使用 JSON 和何时使用 pickle 的指南。

我们应该使用 JSON 的情况包括：

*   我们需要一个人类可读的格式。
*   我们需要与其他编程语言或系统进行互操作性。
*   我们正在处理简单的数据结构（例如，字典、列表、字符串、数字）。
*   安全性是一个关注点，我们需要从不受信任的源反序列化数据。

我们必须使用 pickle 的情况包括：

*   我们在 Python 生态系统中工作。
*   我们需要序列化和反序列化复杂的 Python 对象，包括自定义类。
*   人类可读性不是优先考虑的事项。
*   我们可以确保正在反序列化的数据来自受信任的源，以避免安全风险。

## Shelve

Python 中的`shelve`模块是标准库的一部分，它提供了一种简单而有效的方法来持久化存储 Python 对象。它本质上是一个类似字典的对象，允许我们使用键来存储和检索数据，就像我们使用常规字典一样。然而，与常规字典不同，数据存储在磁盘上的文件中，这使得它可以在程序执行之间持久化。

主要特性：

1.  **持久性**: 使用`shelve`的主要优势是其能够持久化存储数据。这意味着即使在创建它的程序终止后，数据仍然可用。
2.  **类似字典的接口**: `shelve`提供了一个熟悉的类似字典的接口，这使得对于已经熟悉 Python 字典的人来说很容易使用。我们可以使用标准的字典操作，如获取、设置和删除项。
3.  **自动序列化**: 该模块自动使用`pickle`模块处理对象的序列化和反序列化。这意味着我们可以存储复杂的 Python 对象，而不仅仅是基本数据类型。
4.  **基于文件的存储**: 数据存储在磁盘上的文件中，可以在打开 shelf 时指定。此文件可以在不同的程序或同一程序的实例之间共享。
5.  **跨平台**: `shelve`模块是跨平台的。它在不同的操作系统上工作，无需对代码进行任何修改。

虽然`shelve`支持并发读取访问，但它不支持并发写入访问。这意味着如果多个进程需要写入同一个 shelf，我们需要实现自己的锁定机制以防止数据损坏。

### 关键方法

可以使用`open()`方法打开 shelf 文件。该函数具有以下签名：

```
shelve.open(filename, flag='c', protocol=None, writeback=False)
```

它打开一个 shelf 文件并返回一个类似字典的对象。

参数：

*   `filename`: 将存储 shelf 的文件的名称。
*   `flag`: 打开文件的模式。选项包括
    *   `'r'`: 仅以读取方式打开现有数据库。
    *   `'w'`: 以读取和写入方式打开现有数据库。
    *   `'c'`: 以读取和写入方式打开数据库，如果不存在则创建（默认）。
    *   `'n'`: 总是创建一个新的、空的数据库，以读取和写入方式打开。
*   `protocol`: 要使用的序列化协议。如果`None`，则使用默认协议。
*   `writeback`: 如果为`True`，所有访问的条目都缓存在内存中，并在同步或关闭时写回。这对于可变条目可能很有用，但可能会消耗更多内存。

### 摆放对象方法

`open()` 方法返回一个类似字典的 `Shelf` 对象，该对象支持所有常见的字典操作。

`Shelf` 对象的附加方法包括：

1.  `sync()`:
    *   将任何缓存的文件写入磁盘。当使用 `writeback=True` 时，这非常有用，因为它确保所有更改都得到保存。
2.  `close()`:
    *   关闭货架文件。调用此方法很重要，以确保所有数据都正确写入磁盘，并且资源得到释放。

`Shelf` 对象还可以用作上下文管理器，在这种情况下，当 `with` 块结束时，它将自动关闭。

以下是一个 `shelve` 操作的示例：

```
import shelve

# 打开一个货架文件
with shelve.open("my_shelve.db") as db:
    # 存储数据
    db["key1"] = "value1"
    db["key2"] = [1, 2, 3, 4, 5]
    db["key3"] = {"nested_key": "nested_value"}

# 重新打开货架文件以检索数据
with shelve.open("my_shelve.db") as db:
    print(db["key3"])  # 输出: {'nested_key': 'nested_value'}
    print(db["key1"])  # 输出: value1
```

`shelve` 模块通过处理文件处理、键对象的序列化和存储来简化序列化过程。`shelve` 模块允许通过键存储多个对象，一旦存储，它就允许通过键进行任意访问。

以下是一个开源示例，来自直方图库的片段说明了 `shelve` 的使用：

```
# 文件：histogram/benchmark/run_benchmarks.py
"""
此脚本在库的先前版本上运行基准测试，以跟踪性能的变化。
"""
import subprocess as subp
import shelve
import json
import argparse

def get_commits():
    commits = []
    comments = {}
    for line in (
        subp.check_output(("git", "log", "--oneline")).decode("ascii").split("\n")
    ):
        if line:
            ispace = line.index(" ")
            hash = line[:ispace]
            commits.append(hash)
            comments[hash] = line[ispace + 1 :]
    commits = commits[::-1]
    return commits, comments

def run(results, comments, hash, update):
    if not update and hash in results:
        return
    ...
    print(hash, "run")
    s = subp.check_output(
        ("./histogram_filling", "--benchmark_format=json", "--benchmark_filter=normal")
    )
    d = json.loads(s)
    if update and hash in results and results[hash] is not None:
        d2 = results[hash]
        for i, (b, b2) in enumerate(zip(d["benchmarks"], d2["benchmarks"])):
            d["benchmarks"][i] = b if b["cpu_time"] < b2["cpu_time"] else b2
    results[hash] = d
    for benchmark in d["benchmarks"]:
        print(benchmark["name"], min(benchmark["real_time"], benchmark["cpu_time"]))

def main():
    commits, comments = get_commits()
    parser = argparse.ArgumentParser(
        description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter
    )
    parser.add_argument(
        "first",
        type=str,
        default="begin",
        help="range 范围内的第一个提交，允许特殊值 `begin`",
    )
    parser.add_argument(
        "last",
        type=str,
        default="end",
        help="range 范围内的最后一个提交，允许特殊值 `end`",
    )
    parser.add_argument("-f", action="store_true", help="覆盖先前结果")
    args = parser.parse_args()
    if args.first == "begin":
        args.first = commits[0]
    if args.last == "end":
        args.last = commits[-1]
    with shelve.open("benchmark_results") as results:
        a = commits.index(args.first)
        b = commits.index(args.last)
        if args.f:
            for hash in commits[a : b + 1]:
                del results[hash]
        run(results, comments, args.first, False)
        run(results, comments, args.last, False)
        ...

if __name__ == "__main__":
    main()
```

从代码中可以看出：

*   脚本使用 `shelve.open("benchmark_results")` 打开名为 `"benchmark_results"` 的货架文件。此文件作为基准测试结果的持久存储。
*   `with` 语句确保在操作完成后正确关闭货架，这对于数据完整性和资源管理非常重要。
*   在 `run` 函数中，结果存储在货架中：

```
results[hash] = d
```

在这里，`hash` 是提交哈希，`d` 是包含基准测试结果的字典。此行使用提交哈希作为键将结果存储在货架中。

*   当脚本运行时，它首先检查给定提交哈希的结果是否已存在于货架中。如果存在并且未设置 `-f`（强制更新）标志，则跳过对该提交运行基准测试。
*   这有助于避免重复的基准测试运行，并通过重用先前存储的结果来加快处理速度。
*   如果设置了 `-f` 标志，则脚本将删除指定提交范围内的现有结果。这确保了基准测试将被重新运行，并且结果将被更新。

### `shelve` 与 `pickle` 的比较

尽管 `shelve` 和 `pickle` 模块在 Python 中都提供了序列化和反序列化 Python 对象的机制，但它们服务于不同的目的，并且具有不同的优点和差异。`shelve` 在内部使用 `pickle` 来处理对象的序列化。

以下是使用 `shelve` 而不是 `pickle` 的关键优点：

1.  **字典-like 接口**:
    *   `Shelve`: 类似于字典，允许使用键轻松存储和检索对象。
    *   `Pickle`: 序列化整个对象或集合，需要完整数据加载以进行访问。
2.  **持久存储**:
    *   `Shelve`: 自动处理文件存储，允许高效访问和修改单个条目。
    *   `Pickle`: 需要手动文件处理进行序列化和反序列化。
3.  **易于使用**:
    *   `Shelve`: 通过熟悉的字典 API 简化对象管理，减少样板代码。
    *   `Pickle`: 需要更多代码进行文件操作，并且不支持直接访问单个对象。
4.  **选择性访问**:
    *   `Shelve`: 允许检索、更新或删除特定条目，而不会影响其他条目。
    *   `Pickle`: 需要加载整个数据集才能访问或修改任何部分。

#### `shelve` 与 `pickle` 之间的差异

尽管它们有相似之处，但 `shelve` 和 `pickle` 之间有一些重要的差异：

1.  **数据访问**:
    *   `Shelve`: 支持使用键随机访问单个对象。
    *   `Pickle`: 提供顺序访问，需要完整数据加载。
2.  **存储格式**:
    *   `Shelve`: 使用键-值格式进行存储。
    *   `Pickle`: 将对象序列化为字节流。
3.  **使用场景**:
    *   `Shelve`: 对于频繁访问单个对象的持久存储（例如，配置、缓存）的理想选择。
    *   `Pickle`: 对于序列化整个对象或集合（特别是用于网络传输或复杂数据结构）的最佳选择。

## 元帅

Python 中的`marshal`模块用于序列化和反序列化 Python 对象。它主要用于编写和读取 Python 模块的“伪编译”代码，该代码由 Python 解释器用于存储编译后的字节码。`marshal`模块比其他序列化模块（如`pickle`）快得多，但它存在显著的限制和风险。

以下是`marshal`模块中的函数：

*   `marshal.dump(value, file)`: 将`value`的序列化表示写入打开的文件对象`file`。
*   `marshal.load(file)`: 从打开的文件对象`file`中读取对象的序列化表示，并重建该对象。
*   `marshal.dumps(value)`: 返回`value`的序列化表示作为字节对象。
*   `marshal.loads(bytes)`: 反序列化字节对象并重建原始对象。

`marshal`模块并不打算成为一个通用序列化模块。由于以下原因，它不推荐用于常规数据序列化或持久化用例：

1.  **对象支持有限**：`marshal`模块仅支持 Python 内置类型的一个子集。它不处理用户定义的类或更复杂的数据结构，这使得它不如`pickle`或`json`等其他序列化模块灵活。
2.  **缺乏向后兼容性**：`marshal`使用的序列化格式在不同 Python 版本之间可能不稳定。这意味着使用一个 Python 版本序列化的数据可能无法用另一个版本反序列化，从而导致潜在的兼容性问题。
3.  `marshal`的主要用例是 Python 解释器内部的，特别是用于读取和写入编译后的字节码。它不打算用于通用序列化任务，并且用于此类目的可能会导致意外的行为和维护挑战。

## CSV

Python 中的`csv`模块提供了从 CSV（逗号分隔值）文件中读取和写入的功能，CSV 文件通常用于以纯文本格式存储表格数据。CSV 文件中的每一行对应于表中的一行，每一行中的字段由逗号或其他分隔符分隔。

### `reader()`和`writer()`函数

`csv.reader`函数用于从 CSV 文件中读取数据。它接受一个可迭代对象（通常是文件对象）并返回一个对象，该对象遍历给定 CSV 文件中的行。每一行作为字符串列表返回。

`csv.writer`函数用于将数据写入 CSV 文件。它接受一个文件对象并返回一个写入对象，该对象将用户数据转换为在给定文件对象上定义的分隔字符串。`writerow`方法一次写入一行，而`writerows`方法可以一次写入多行。

以下示例展示了如何使用这些方法将数据写入和读取 CSV 文件：

```
import csv

data = [
    ["Name", "Age", "City"],
    ["Alice", "30", "New York"],
    ["Bob", "25", "Los Angeles"],
    ["Charlie", "35", "Chicago"],
]

# 写入 CSV 文件
with open("example.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerows(data)
    print("Data written to example.csv")

with open("example.csv", "r") as file:
    print(file.read())
    """输出：
    Data written to example.csv
    Name,Age,City
    Alice,30,New York
    Bob,25,Los Angeles
    Charlie,35,Chicago
    """

# 从 CSV 文件读取
with open("example.csv", "r") as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)
    """输出：
    ['Name', 'Age', 'City']
    ['Alice', '30', 'New York']
    ['Bob', '25', 'Los Angeles']
    ['Charlie', '35', 'Chicago']
    """
```

在代码片段中，我们将`data`列表中的 CSV 写入文件，并使用`reader()`函数从文件中检索数据。

# `DictReader`和`DictWriter`类

`csv.DictReader`类将 CSV 文件读取到字典格式。CSV 文件中的每一行都读取为一个字典（或 Python 3.8 之前的`OrderedDict`），其中键来自 CSV 文件的第一行（标题）。这使得通过列名而不是索引访问数据变得容易，这可以提高代码的可读性并减少错误。

`csv.DictWriter`类从字典格式将数据写入 CSV 文件。它接受一个字段名列表（键）并将列表中的每个字典作为 CSV 文件中的一行写入。这对于我们拥有存储在字典中的数据并且希望以结构化方式将其写入 CSV 文件的情况特别有用。

以下是从 localstack 中摘录的代码片段，说明了如何使用字典读取器和写入器对象：

```python
# 文件：localstack/scripts/capture_notimplemented_responses.py
def run_script(services: list[str], path: None):
    """向所有 API 发送请求"""
    print(
        f"将结果写入 '{path}implementation_coverage_full.csv' 和 '{path}implementation_coverage_aggregated.csv'..."
    )
    with (
        open(f"{path}implementation_coverage_full.csv", "w") as csvfile,
        open(f"{path}implementation_coverage_aggregated.csv", "w") as aggregatefile,
    ):
        full_w = csv.DictWriter(
            csvfile,
            fieldnames=[
                "service",
                "operation",
                "status_code",
                "error_code",
                "error_message",
                "is_implemented",
            ],
        )
        aggregated_w = csv.DictWriter(
            aggregatefile,
            fieldnames=["service", "implemented_count", "full_count", "percentage"],
        )
        full_w.writeheader()
        aggregated_w.writeheader()
        total_count = 0
        for service_name in services:
            service = service_models.get(service_name)
            for op_name in service.operation_names:
                if op_name in PHANTOM_OPERATIONS.get(service_name, []):
                    continue
                total_count += 1
        time_start = time.perf_counter_ns()
        counter = 0
        responses = {}
        for service_name in services:
            c.print(f"\n=====  {service_name} =====")
            service = service_models.get(service_name)
            for op_name in service.operation_names:
                if op_name in PHANTOM_OPERATIONS.get(service_name, []):
                    continue
                counter += 1
                c.print(
                    f"{100 * counter/total_count:3.1f}% | 调用端点 {counter:4.0f}/{total_count}: {service_name}.{op_name}"
                )

                # 这里是重要的部分（实际的服务调用！）
                response = simulate_call(service_name, op_name)
                responses.setdefault(service_name, {})[op_name] = response
                is_implemented = str(not map_to_notimplemented(response))
                full_w.writerow(response | {"is_implemented": is_implemented})

                # 计算服务的汇总
                all_count = len(responses[service_name].values())
                implemented_count = len(
                    [
                        r
                        for r in responses[service_name].values()
                        if not map_to_notimplemented(r)
                    ]
                )
                implemented_percentage = implemented_count / all_count
                aggregated_w.writerow(
                    {
                        "service": response["service"],
                        "implemented_count": implemented_count,
                        "full_count": all_count,
                        "percentage": f"{implemented_percentage * 100:.1f}",
                    }
                )
        time_end = time.perf_counter_ns()
        delta = timedelta(microseconds=(time_end - time_start) / 1000.0)
        c.print(f"\n\n 完成。\n 完成总时间：{delta}")

def calculate_percentages():
    aggregate = {}
    implemented_aggregate = {}
    aggregate_list = []
    with open("./output-notimplemented.csv", "r") as fd:
        reader = csv.DictReader(fd, fieldnames=["service", "operation", "implemented"])
        for line in reader:
            if line["implemented"] == "implemented":
                continue
            aggregate.setdefault(line["service"], {}).setdefault(
                line["operation"], line
            )
    for service in aggregate.keys():
        vals = aggregate[service].values()
        all_count = len(vals)
        implemented_count = len([v for v in vals if v["implemented"] == "True"])
        implemented_aggregate[service] = implemented_count / all_count
        aggregate_list.append(
            {
                "service": service,
                "count": all_count,
                "implemented": implemented_count,
                "percentage": implemented_count / all_count,
            }
        )
    aggregate_list.sort(key=lambda k: k["percentage"])
    with open("implementation_coverage_aggregated.csv", "w") as csv_fd:
        writer = csv.DictWriter(
            csv_fd, fieldnames=["service", "percentage", "implemented", "count"]
        )
        writer.writeheader()
        for agg in aggregate_list:
            agg["percentage"] = f"{agg['percentage'] * 100:.1f}"
            writer.writerow(agg)
```

`csv.DictWriter`用法:

1.  打开文件进行写入:
    *   代码打开两个 CSV 文件进行写入：一个用于详细信息（`implementation_coverage_full.csv`），另一个用于汇总信息（`implementation_coverage_aggregated.csv`）。

2.  创建`DictWriter`对象:
    *   使用`csv.DictWriter`创建每个文件的写入对象（`full_w`和`aggregated_w`）。这些对象使用文件对象和定义 CSV 结构的字段名列表进行初始化。

3.  写入标题:
    *   在两个写入对象上调用`writeheader`方法，将标题行写入每个 CSV 文件。这确保 CSV 文件的第一行包含列名。

4.  写入行:
    *   使用`writerow`方法将单个行写入 CSV 文件。对于`full_w`，它写入每个服务操作的详细信息，包括是否实现。对于`aggregated_w`，它写入每个服务的汇总统计数据，例如实现操作的计数和实现百分比。

`csv.DictReader`用法:

1.  打开文件进行读取:
    *   代码打开一个 CSV 文件（`output-notimplemented.csv`）进行读取。

2.  创建`DictReader`对象:
    *   使用`csv.DictReader`创建一个读取对象（`reader`），该对象将 CSV 文件读取到字典中。CSV 文件中的每一行都解释为具有由`fieldnames`参数指定的键的字典。

3.  读取行:
    *   代码使用 for 循环遍历 CSV 文件中的每一行。处理每一行并将其存储在`aggregate`字典中。循环检查“implemented”字段是否设置为“implemented”，并跳过此类行。对于其他行，它按服务和操作组织数据。

# CSV 方言和嗅探器

CSV 方言是 CSV 格式的变体，它定义了特定的格式参数，例如分隔符、引号字符和行终止符。`csv`模块支持不同的 CSV 方言，这些方言是预定义的参数集。该模块包含一些内置方言，我们也可以使用`csv.register_dialect`函数定义自己的自定义方言。这种灵活性使我们能够处理各种 CSV 格式，而无需每次都手动指定所有参数。

`csv.Sniffer`类用于自动检测 CSV 文件的格式。它可以通过检查文件的样本来推断分隔符、引号字符和其他格式细节。`Sniffer`类还提供了一个方法来确定给定的文件是否有标题行。这在处理格式未知或不一致的 CSV 文件时特别有用，因为它允许我们以编程方式适应不同的 CSV 结构。

以下代码片段显示了如何使用`Sniffer`来检测 CSV 方言：

```python
# 文件：pandas/io/parsers/python_parser.py
class PythonParser(ParserBase):
    def _make_reader(self, f: IO[str] | ReadCsvBuffer[str]) -> Iterator[list[str]]:
        sep = self.delimiter
        if sep is None or len(sep) == 1:
            if self.lineterminator:
                raise ValueError(
                    "Custom line terminators not supported in python parser (yet)"
                )

            class MyDialect(csv.Dialect):
                delimiter = self.delimiter
                quotechar = self.quotechar
                escapechar = self.escapechar
                doublequote = self.doublequote
                skipinitialspace = self.skipinitialspace
                quoting = self.quoting
                lineterminator = "\n"

            dia = MyDialect
            if sep is not None:
                dia.delimiter = sep
            else:
                # 尝试从第一个有效行中检测分隔符，
                # 即不是注释行且不在跳过的行中
                line = f.readline()
                lines = self._check_comments([[line]])[0]
                while self.skipfunc(self.pos) or not lines:
                    self.pos += 1
                    line = f.readline()
                    lines = self._check_comments([[line]])[0]
                lines_str = cast(list[str], lines)
                # 由于`line`是一个字符串，`lines`将是一个只包含单个字符串的列表
                line = lines_str[0]
                self.pos += 1
                self.line_pos += 1
                sniffed = csv.Sniffer().sniff(line)
                dia.delimiter = sniffed.delimiter

            # 注意：编码在这里不相关
            line_rdr = csv.reader(StringIO(line), dialect=dia)
            self.buf.extend(list(line_rdr))
```

在代码片段中，如果分隔符（`sep`）未提供（`sep is None`），则代码尝试通过读取文件的第一个有效行来确定分隔符。代码读取文件的第一行，该行不是注释且不在要跳过的行中。

在这一点上调用`csv.Sniffer().sniff(line)`方法。`sniff`方法分析该行并返回一个包含检测到的分隔符的`csv.Dialect`对象。

`Sniffer`类还可以用于检测 CSV 文件中是否存在标题行：

```python
# 文件：airflow/providers/google/marketing_platform/operators/analytics.py
class GoogleAnalyticsModifyFileHeadersDataImportOperator(BaseOperator):
    def _modify_column_headers(
        self, tmp_file_location: str, custom_dimension_header_mapping: dict[str, str]
    ) -> None:
        # 检查标题
        self.log.info("Checking if file contains headers")
        with open(tmp_file_location) as check_header_file:
            has_header = csv.Sniffer().has_header(check_header_file.read(1024))
            if not has_header:
                raise NameError(
                    "CSV does not contain headers, please add them "
                    "to use the modify column headers functionality"
                )
        ...
```

在这段代码中，调用`csv.Sniffer().has_header(check_header_file.read(1024))`方法来读取文件的前 1,024 字节并确定文件是否有标题行。`has_header`方法在检测到标题时返回`True`，否则返回`False`。如果文件不包含标题（`has_header`为`False`），则方法会引发一个`NameError`，其中包含一条消息，指出需要标题才能使功能正常工作。

# XML

Python 提供了几个内置模块来处理 XML 数据，每个模块都提供不同层次抽象和功能，用于解析、创建和操作 XML 文档。

## xml.etree.ElementTree (etree)

`xml.etree.ElementTree`（通常称为`etree`）是一个轻量级且高效的模块，用于解析和创建 XML 数据。该模块将 XML 文档表示为树结构，这对于许多 XML 相关任务来说很直观。它旨在易于使用且在内存使用和性能方面都很高效。

## xml.dom

`xml.dom`模块提供了用于处理 XML 数据的 Document Object Model（DOM）API。DOM API 将 XML 文档表示为节点树，允许对文档的结构和内容进行详细和精细的操作。与`etree`相比，该模块更复杂且功能更强大，提供了对 XML 文档的更多控制，但代价是增加了复杂性和内存使用。

## xml.sax

`xml.sax`模块提供了用于解析 XML 文档的 Simple API for XML（SAX）。SAX 是一个基于事件的、基于流的 API，它按顺序读取 XML 文档并触发事件（如元素的开始和结束）作为它遇到它们时。这种方法对于处理大型 XML 文件非常高效，因为它不需要将整个文档加载到内存中。然而，与基于树的 API（如`etree`和`xml.dom`）相比，它可能更难以使用。

解析不受信任的 XML 可能带来重大的安全风险，包括 XML 外部实体（XXE）攻击，这可能导致数据泄露、拒绝服务和其他漏洞。当处理来自不受信任来源的 XML 数据时，使用安全的解析技术来减轻这些风险至关重要。一种有效的方法是使用`defusedxml`库，它提供了比 Python 标准 XML 库更安全的替代方案。`defusedxml`禁用了可能危险的功能，并确保 XML 解析过程默认是安全的，从而保护我们的应用程序免受常见的 XML 相关攻击。

在下一节中，我们将探讨如何使用 etree 模块来解析 XML。

### `etree` 模块

`xml.etree.ElementTree` 模块，通常被称为 `etree`，是 Python 标准库的一部分，提供了一种轻量级且高效的方式来解析、创建和操作 XML 数据。它提供了一个简单且符合 Python 风格的 API。该模块将 XML 文档表示为树形结构，这对于许多与 XML 相关的任务来说非常直观。

以下是一个基本示例，展示了如何使用 `xml.etree.ElementTree` 来解析一个包含两种不同类型标签的 XML 字符串并访问其元素：

```python
import xml.etree.ElementTree as ET
xml_data = """
<root>
    <child name="child1">Text1</child>
    <child name="child2">Text2</child>
    <sibling name="sibling1">Text3</sibling>
    <sibling name="sibling2">Text4</sibling>
</root>
"""

# 解析 XML 数据
root = ET.fromstring(xml_data)
for element in root:
    print(f"Tag: {element.tag}, Attribute: {element.attrib}, Text: {element.text}")
"""Output:
Tag: child, Attribute: {'name': 'child1'}, Text: Text1
Tag: child, Attribute: {'name': 'child2'}, Text: Text2
Tag: sibling, Attribute: {'name': 'sibling1'}, Text: Text3
Tag: sibling, Attribute: {'name': 'sibling2'}, Text: Text4
"""
```

在这个例子中，我们解析了一个简单的 XML 字符串，其中包含两种不同类型的标签：`<child>` 和 `<sibling>`。然后我们遍历根元素中的所有元素，打印它们的标签、属性和文本内容。

以下开源示例展示了 `etree` 模块处理 XML 的用法：

```python
# File: servo/etc/patch-trace-template.py
...
plist = ElementTree.ElementTree(ElementTree.fromstring(xml))
elems = iter(plist.findall("./dict/*"))
for elem in elems:
    if elem.tag != "key" or elem.text != "$objects":
        continue
    array = elems.next()
    break
elems = iter(array.findall("./*"))
for elem in elems:
    if elem.tag != "string" or elem.text != "kdebugIntervalRule":
        continue
    dictionary = elems.next()
    break
elems = iter(dictionary.findall("./*"))
for elem in elems:
    if elem.tag != "key" or elem.text != "NS.objects":
        continue
    objects_array = elems.next()
    break
child_count = sum(1 for _ in iter(array.findall("./*")))
...
```

在提供的代码片段中，使用了 Python `xml.etree` 包中的 `ElementTree` 模块来解析和操作 XML 文档。该片段使用了以下元素树方法：

1.  `ElementTree.fromstring(xml)`：
    解析 XML 字符串并返回解析后的 XML 树的根元素。

2.  `ElementTree.ElementTree`：
    从根元素创建一个 `ElementTree` 对象，允许对 XML 树进行进一步的操作和遍历。

3.  `findall(xpath)`：
    查找所有匹配指定 XPath 表达式的元素。它返回一个匹配元素的列表。

4.  `iter`：
    创建一个迭代器，用于遍历序列（在本例中是 `findall` 返回的元素列表）。

这些方法在代码中的使用方式如下：

*   `ElementTree.fromstring(xml)` 方法解析 XML 字符串并返回解析后的 XML 树的根元素。
*   然后使用 `ElementTree.ElementTree` 从根元素创建一个 `ElementTree` 对象。
*   `findall` 方法用于查找所有匹配指定 XPath 表达式的元素。在这个例子中，它查找 `<dict>` 元素的所有子元素。
*   `iter` 函数用于在找到的元素上创建一个迭代器。
*   代码遍历这些元素，并根据每个元素的标签和文本执行条件检查。如果满足特定条件，则使用迭代器继续处理下一个元素。

来自 pattern 库的以下代码片段展示了使用 `etree` 模块写入 XML 文件的用法：

```python
# File: pattern/graph/__init__.py
class GraphMLRenderer(GraphRenderer):
    ...
    def export(self, path, directed=False, encoding="utf-8"):
        """ 生成一个 GraphML XML 文件到指定路径。
        """
        import xml.etree.ElementTree as etree
        ns = "{http://graphml.graphdrawing.org/xmlns}"
        etree.register_namespace("", ns.strip("{}"))

        # 定义节点标签的类型（字符串）。
        # 定义节点边的类型（浮点数）。
        root = etree.Element(ns + "graphml")
        root.insert(0, etree.Element(ns + "key", **{
            "id": "node_label", "for": "node", "attr.name": "label", "attr.type": "string"
        }))
        root.insert(0, etree.Element(ns + "key", **{
            "id": "edge_weight", "for": "edge", "attr.name": "weight", "attr.type": "double"
        }))

        # 映射 Node.id => GraphML 节点 id。
        m = {}
        g = etree.SubElement(root, ns + "graph", id="g", edgedefault=directed and "directed" or "undirected")

        # 导出节点。
        for i, n in enumerate(self.graph.nodes):
            m[n.id] = "node%s" % i
            x = etree.SubElement(g, ns + "node", id=m[n.id])
            x = etree.SubElement(x, ns + "data", key="node_label")
            if n.text and n.text.string != n.id:
                x.text = n.text.string

        # 导出边。
        for i, e in enumerate(self.graph.edges):
            x = etree.SubElement(g, ns + "edge", id="edge%s" % i, source=m[e.node1.id], target=m[e.node2.id])
            x = etree.SubElement(x, ns + "data", key="edge_weight")
            x.text = "%.3f" % e.weight

        # 以美观的缩进 XML 导出图形。
        # http://effbot.org/zone/element-lib.htm#prettyprint
        ...
        tree = etree.ElementTree(root)
        tree.write(path, encoding=encoding)
```

代码片段中使用了以下元素树方法和功能：

1.  `ElementTree.Element(tag, attrib={}, **extra)`：
    创建一个具有指定标签和属性的新元素。

2.  `ElementTree.SubElement(parent, tag, attrib={}, **extra)`：
    创建一个新元素作为指定父元素的子元素。

3.  `ElementTree.ElementTree(element)`：
    从指定元素创建一个 `ElementTree` 对象。

4.  `ElementTree.ElementTree.write(file, encoding="us-ascii", xml_declaration=None, default_namespace=None, method="xml")`：
    将元素树写入文件，可指定编码、XML 声明和方法等选项。

5.  `Element.insert(index, subelement)`：
    在父元素的指定位置插入一个子元素。

6.  `Element.text`：
    设置或获取元素的文本内容。

在提供的代码片段中，`xml.etree.ElementTree` 模块用于生成一个 GraphML XML 文件。该过程首先导入模块并注册 GraphML 命名空间以确保正确的 XML 格式。然后创建根元素 `<graphml>`，并插入定义节点标签和边权重的 `<key>` 元素。接着，一个 `<graph>` 元素作为根元素的子元素被添加，其属性指示图是有向还是无向。代码遍历图的节点和边，创建相应的 `<node>` 和 `<edge>` 元素，并添加 `<data>` 元素来存储节点标签和边权重。最后，使用 `ElementTree.write` 方法将构建好的 XML 树写入文件，完成导出过程。

## 结论

数据序列化和持久化是现代软件开发的关键方面，它们使得复杂数据结构的存储和检索成为可能。在本章中，我们探讨了各种序列化格式，如 JSON、pickle、shelve、marshal、XML 和 CSV。这些格式各有优缺点，适用于不同的使用场景。然而，在使用任何这些模块解析不受信任的数据时，必须谨慎行事，因为如果处理不当，它们可能会带来安全风险。

除了讨论的序列化格式之外，Python 还提供了强大的文件处理能力和对 SQLite 的内置支持，为数据持久化提供了轻量级且高效的解决方案。此外，`dbm` 系列模块提供了一个类似于 GNU DBM 的简单键值存储接口。对于那些寻求替代格式的人，可以使用 PyYAML 等外部库来处理 YAML，以获得更大的灵活性和更易于人类阅读的数据序列化。