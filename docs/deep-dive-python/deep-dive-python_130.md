# 文件：flask_appbuilder/views.py
class ModelView(RestCRUDView):
"""
这是一个 CRUD 通用视图。
如果您想自动实现从您的数据库表创建、编辑、删除、显示和列表，
请从此类继承您的视图。
"""
@expose("/list/")
@has_access
def list(self):
self.update_redirect()
try:
widgets = self._list()
except FABException as exc:
flash(f"An error occurred: {exc}", "warning")
return redirect(self.get_redirect())
return self.render_template(
self.list_template, title=self.list_title, widgets=widgets
)
@expose("/show/", methods=["GET"])
@has_access
def show(self, pk):
pk = self._deserialize_pk_if_composite(pk)
widgets = self._show(pk)
return self.render_template(
self.show_template,
pk=pk,
title=self.show_title,
widgets=widgets,
related_views=self._related_views,
)
```

在片段中，`expose` 装饰器将 `/list` 和 `/show/` 路径分配给 `ModelView` 类中定义的方法。

通常，当我们创建一个带参数的装饰器时，我们需要添加一个额外的函数调用层。最外层的函数接受装饰器的参数，并返回一个装饰器函数，该函数接受要装饰的函数。

以下是一个通用的装饰器函数示例，该函数用于权限检查：

```
import functools
def require_permission(required_permission):
def decorator(func):
@functools.wraps(func)
def wrapper(*args, **kwargs):
user_permission = kwargs.get("user_permission", "guest")
if user_permission != required_permission:
raise PermissionError(
f"Permission denied: requires {required_permission} permission"
)
return func(*args, **kwargs)
return wrapper
return decorator
@require_permission("user")
def view_dashboard(*args, **kwargs):
pass
@require_permission("admin")
def delete_user(*args, **kwargs):
return "User deleted"
```

在这个例子中，`require_permission` 装饰器接受一个参数（`required_permission`）并使用一个额外的函数来处理装饰过程。这个额外的函数是必要的，以便正确捕获参数并应用装饰器逻辑。

让我们分析结构和每个函数的使用：

1.  *外层函数* *(*`require_permission`*)*: 这个函数接受 `required_permission` 参数。它负责捕获这个参数并返回实际的装饰器函数。这是装饰器参数化的第一层。

2.  *装饰器函数* *(*`decorator`*)*: 这个函数接受要装饰的函数（`func`）作为其参数。它负责定义将添加权限检查逻辑的包装函数。这是设置实际装饰过程的第二层。

3.  *包装函数* *(*`wrapper`*)*: 这个函数包含在调用装饰的函数时将执行的逻辑。它检查用户是否有所需的权限，并要么引发 `PermissionError`，要么调用原始函数。这是实现装饰器运行时行为的第三层。

## 只带可选参数的装饰器

在上一节中，我们看到了接受参数的装饰器。当一个装饰器函数接受参数，但这些参数都是可选的时，则此装饰器可以用作 `@decorator`（在这种情况下我们使用所有默认值）以及 `@decorator(argument=value)`（在这种情况下我们提供非默认参数值）。在前一种情况下，当装饰函数时不会调用 `decorator`，而当我们提供参数时则不是这样。这种情况应该由接受所有可选参数的装饰器处理。

以下是从 *Celery* 中摘取的示例，它显示了 `shared_task` 装饰器，该装饰器只接受可选参数：

```
