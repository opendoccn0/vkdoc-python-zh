# 返回一个代理，它始终从当前应用的任务注册表中获取任务。
def task_by_cons():
app = _state.get_current_app()
return app.tasks[
name or app.gen_task_name(fun.__name__, fun.__module__)
]
return Proxy(task_by_cons)
return __inner
if len(args) == 1 and callable(args[0]):
return create_shared_task(**kwargs)(args[0])
return create_shared_task(*args, **kwargs)
```

`shared_task` 装饰器可以用两种方式使用：

1.  *不带任何参数*：`@shared_task`

2.  *带可选参数*：`@shared_task(argument=value)`

装饰器通过在装饰器函数末尾使用以下条件来确保在两种情况下都能正确地表现：

```
if len(args) == 1 and callable(args[0]):
return create_shared_task(**kwargs)(args[0])
return create_shared_task(*args, **kwargs)
```

这个条件检查装饰器是否不带参数使用：

*   `len(args) == 1` 确保只有一个位置参数。

*   `callable(args[0])` 检查此参数是否是函数。

如果这两个条件都成立，这意味着装饰器不带参数使用。在这种情况下，它直接调用 `create_shared_task` 并将 `kwargs` 应用到函数（`args[0]`）。

如果条件不满足，装饰器带参数使用。在这种情况下，函数的使用方式类似于 `shared_task(argument=value)`。因此，它返回 `create_shared_task` 函数，该函数将在稍后（当遇到 `@` 装饰器语法时）与要装饰的实际函数一起调用。



## 装饰类

除了函数外，类也可以被装饰。与函数的使用类似，装饰器可以通过提供额外的功能来增强类的行为。

以下示例来自 CPython 的`@dataclass`装饰器，它用于装饰 Python 类作为数据类，为其提供诸如自动定义的 init dunder 等功能：

```
