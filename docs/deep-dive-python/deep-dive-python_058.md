# 实际上并不需要保存管理器，但这样做可以在测试之间重用它，这使得测试运行得更快，因为每次这个操作需要 ~300ms
cls.__manager = multiprocessing.Manager()
cls._cache = cls.__manager.dict()
ttl_seconds = conf.getint(section="secrets", key="cache_ttl_seconds", fallback=15 * 60)
cls._ttl = datetime.timedelta(seconds=ttl_seconds)
@classmethod
def reset(cls):
"""仅用于测试目的。”
cls._cache = None
```

这些方法被定义为类方法而不是实例方法，因为它们操作的是类级别数据，而不是实例级别数据。在提供的代码中，`_cache`、`__manager` 和 `_ttl` 是类变量，这意味着它们在类的所有实例之间共享。`init` 方法初始化类级别的缓存，而 `reset` 方法重置类级别的缓存。这些操作应该影响类的所有实例，而不仅仅是单个实例，因此使用类方法而不是普通方法。

## 静态方法

`staticmethod` 装饰器用于定义不访问或修改实例或类数据的方法。这些方法不绑定到实例或类。这些方法可以在类本身上调用。

静态方法适用于：

*   不需要访问或修改类或实例特定数据的实用函数。

*   与类逻辑相关但不需要访问类或实例变量的函数。将它们作为静态方法可以使代码更容易阅读和维护，因为相关的函数被分组在类结构中。

以下 Bitcoin Core 的代码将 `build_request` 和 `response_is_error` 方法标记为静态方法：

```
