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

#### `pickle.dump`

该函数的签名如下：

```
pickle.dump(obj, protocol=None, *, fix_imports=True, buffer_callback=None)
```

*参数*：

*   `obj`: 要序列化的 Python 对象

*   `protocol`: 一个可选的整数，指定要使用的序列化协议。如果没有指定，则使用默认协议

*   `fix_imports`: 一个布尔标志，当设置为 `True` 时，尝试将新的 Python 3 名称映射到 Python 2 中使用的旧模块名称，以确保兼容性

*   `buffer_callback`: 一个可选的可调用对象，可以用来处理带外缓冲区



#### `pickle.load`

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
