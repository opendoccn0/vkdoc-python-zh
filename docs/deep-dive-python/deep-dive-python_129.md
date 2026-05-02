# 文件：flask_appbuilder/api/__init__.py
def expose(url: str = "/", methods: Tuple[str] = ("GET",)) -> Callable[..., Any]:
"""
使用此装饰器在您的 API 类上公开 API 端点。
:param url:
端点的相对 URL
:param methods:
允许的 HTTP 方法。默认情况下只允许 GET。
"""
def wrap(f: Callable[..., Any]) -> Callable[..., Any]:
if not hasattr(f, "_urls"):
f._urls = []  # type: ignore
f._urls.append((url, methods))  # type: ignore
return f
return wrap
```

装饰器接受 `url` 和 `methods` 参数，并将装饰器用于将装饰的函数公开为 API 端点。

来自同一库的以下片段显示了上述装饰器的用法：

```
