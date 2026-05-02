# 如果 fr-fr 不受支持，则尝试 fr-ca。
for supported_code in supported_lang_codes:
if supported_code.startswith(generic_lang_code + "-"):
return supported_code
raise LookupError(lang_code)
```

在 `get_content_languages` 函数中，`maxsize` 设置为 `None`。由于该函数不接受任何参数，因此缓存中最多只有一个条目，因为不可能有参数组合。

在 `get_supported_content_language_variant` 函数中，`lru_cache` 用于缓存语言变体数据，并在多个用户提供相同语言代码请求支持的语言变体时重用结果。在这里，`maxsize` 设置为 1000 以防止内存耗尽攻击。这是因为该函数处理的语言代码来自用户端的 HTTP 请求，攻击者可能会发送大量唯一语言代码，试图耗尽服务器的内存。

当使用 `lru_cache` 时，应注意以下几点：

*   传递给函数的位置参数和关键字参数应该是可哈希的，以便缓存可以工作，因为使用字典来存储缓存的输出。

*   应谨慎选择 max_size，以防止缓存过大时系统内存过载。

*   缓存可能将不同的参数模式视为不同的。`f(a=0, b=1)` 和 `f(b=1, a=0)` 在关键字参数顺序上不同，可能有两个单独的缓存条目。

`functools` 模块还有一个简单的 `cache()` 函数，其行为与 `lru_cache(max_size=None)` 相当。

### cached_property

`cached_property` 装饰器是在 Python 3.8 中作为 `functools` 模块的一部分引入的。它用于创建属性（从类的类方法），其值只计算一次，然后缓存以供后续使用。

这种缓存方法对于需要昂贵计算任务或数据检索操作的属性很有用，当访问时，这种计算只需要对每个对象实例执行一次。

以下是从 `mkdocs` 的片段中，`cached_property` 用于缓存其一些属性方法：

```
