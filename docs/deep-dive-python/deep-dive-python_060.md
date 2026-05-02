# 文件：scrapy/commands/parse.py
class Command(BaseRunSpiderCommand):
requires_project = True
spider = None
items: Dict[int, List[Any]] = {}
requests: Dict[int, List[Request]] = {}
@property
def max_level(self) -> int:
max_items, max_requests = 0, 0
if self.items:
max_items = max(self.items)
if self.requests:
max_requests = max(self.requests)
return max(max_items, max_requests)
```

`max_level` 属性属性值是根据类的 `items` 和 `requests` 属性动态计算的，每次访问属性时都会计算。如果我们尝试为这个 `max_level` 属性赋值，这将导致 `AttributeError`。

要定义除了获取器方法之外还包含设置器和删除器的属性，我们需要使用它们对应的属性装饰器。一旦初始方法（具有示例名称 `method1`）被 `@property` 装饰，我们将使用装饰器函数 `method1.setter` 来装饰设置器方法，并使用 `method1.deleter` 来装饰删除器。

以下是从 CPython 的 urllib 模块中的代码展示了如何使用具有获取器、设置器和删除器方法的 `property` 属性：

```
