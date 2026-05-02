# 文件：gradio/utils.py
def function_wrapper(
f: Callable,
before_fn: Callable | None = None,
before_args: Iterable | None = None,
after_fn: Callable | None = None,
after_args: Iterable | None = None,
):
before_args = [] if before_args is None else before_args
after_args = [] if after_args is None else after_args
if inspect.isasyncgenfunction(f):
...
elif asyncio.iscoroutinefunction(f):
@functools.wraps(f)
async def async_wrapper(*args, **kwargs):
if before_fn:
before_fn(*before_args)
response = await f(*args, **kwargs)
if after_fn:
after_fn(*after_args)
return response
return async_wrapper
elif inspect.isgeneratorfunction(f):
@functools.wraps(f)
def gen_wrapper(*args, **kwargs):
iterator = f(*args, **kwargs)
while True:
if before_fn:
before_fn(*before_args)
try:
response = next(iterator)
except StopIteration:
if after_fn:
after_fn(*after_args)
break
if after_fn:
after_fn(*after_args)
yield response
return gen_wrapper
else:
@functools.wraps(f)
def wrapper(*args, **kwargs):
if before_fn:
before_fn(*before_args)
response = f(*args, **kwargs)
if after_fn:
after_fn(*after_args)
return response
return wrapper
```

`function_wrapper` 装饰器旨在包装一个函数 `f`，并在主函数 `f` 之前和之后可选地执行 `before_fn` 和 `after_fn` 函数。该装饰器功能丰富，可以处理不同类型的函数。

1.  `elif asyncio.iscoroutinefunction(f)` 块检查装饰函数是否是协程函数（使用 `async def` 语法定义）。`async_wrapper` 是一个异步函数，确保在主函数 `f` 调用之前调用 `before_fn`，并在 `f` 完成后调用 `after_fn`。由于 `f` 是协程，因此使用 await (`await f(*args, **kwargs)`) 调用。

2.  在装饰器的末尾，我们可以看到装饰器支持常规的同步函数（在 `else` 块中）。在这种情况下，wrapper 与我们之前看到的类似。

## 管理上下文的装饰器

上下文管理装饰器允许我们在上下文中包装函数调用。当我们需要函数始终在上下文管理器块内调用时，而不是每次调用函数时都重复上下文管理器的使用，我们可以使用装饰器在上下文管理器中包装调用。

以下来自 *Apache Superset* 的示例演示了如何实现此类装饰器以记录具有附加上下文的事件（例如操作持续时间和附加有效负载数据）：

```
