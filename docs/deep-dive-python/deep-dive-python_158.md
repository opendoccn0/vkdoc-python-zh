# ...
注意，请求方法应该是大写。
"""
def decorator(func):
if iscoroutinefunction(func):
@wraps(func)
async def inner(request, *args, **kwargs):
if request.method not in request_method_list:
response = HttpResponseNotAllowed(request_method_list)
log_response(
"Method Not Allowed (%s): %s",
request.method,
request.path,
response=response,
request=request,
)
return response
return await func(request, *args, **kwargs)
else:
@wraps(func)
def inner(request, *args, **kwargs):
if request.method not in request_method_list:
response = HttpResponseNotAllowed(request_method_list)
log_response(
"Method Not Allowed (%s): %s",
request.method,
request.path,
response=response,
request=request,
)
return response
return func(request, *args, **kwargs)
return inner
return decorator
require_GET = require_http_methods(["GET"])
require_GET.__doc__ = "装饰器要求视图只接受 GET 方法。"
require_POST = require_http_methods(["POST"])
require_POST.__doc__ = "装饰器要求视图只接受 POST 方法。"
require_safe = require_http_methods(["GET", "HEAD"])
require_safe.__doc__ = (
"装饰器要求视图只接受安全方法：GET 和 HEAD。"
)
```

该装饰器有助于确保只有允许的 HTTP 方法将执行 Django 网络应用程序的视图函数。装饰器接受有效的 HTTP 方法作为参数，并使用包装装饰函数的 `inner()` 来强制执行这些方法。条件 `if request.method not in request_method_list` 确保使用任何其他 HTTP 方法访问视图将返回错误响应。

### 条件执行

装饰器可用于根据某些条件控制函数的执行。

以下是从 *nova* 的代码片段中，展示了一个用于条件执行的装饰器，确保只有满足特定条件时才调用装饰的函数：

```
