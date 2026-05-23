# 9. 装饰器

在上一章中，我们探讨了 Python 的 dunder 方法，并看到了它们如何使我们能够以干净和表达性的方式定义对象行为。

在本章中，我们将重点转向装饰器——Python 最强大和最优雅的特性之一。装饰器是语法糖，允许我们在不更改其内部逻辑的情况下将额外的行为包装在函数周围。我们将了解装饰器在底层是如何工作的，以及如何编写自己的装饰器，并探索常见的使用模式。我们还将查看来自真实代码库的示例，以了解装饰器如何简化和组织我们的代码。

## 闭包

闭包是记住它们被创建的环境的函数。它们可以在其作用域完成后访问其封装作用域中的变量。Python 允许我们定义嵌套函数——一个函数内部嵌套的函数。闭包是一个嵌套函数，它记得它被创建的环境。

以下示例展示了闭包：

```
def outer_function(msg):
    def inner_function():
        print(msg)
    return inner_function
closure = outer_function("Hello, World!")
closure()  # 输出：Hello, World!
```

`inner_function` 是一个闭包，它存储了 `msg` 属性，并在 `outer_function` 执行后保留该值。

当定义装饰器时，会使用闭包的概念。

## 装饰器：语法糖

装饰器通常使用闭包来包装实际函数，如下所示：

```
def my_decorator(func):
    def wrapper():
        print("The function is about to be called.")
        func()
        print("The function was called.")
        return wrapper
    def say_hello():
        print("Hello!")
    say_hello = my_decorator(say_hello)
    say_hello()
    """ 输出:
    The function is about to be called.
    Hello!
    The function was called.
    """
```

在这里，`say_hello` 函数被 `my_decorator` 包装，以便在调用前后打印一些内容。

Python 提供了一种更优雅、更易读的方式来应用装饰器，使用 `@` 符号。这是 Python 对装饰器的语法糖：

```
def my_decorator(func):
    def wrapper():
        print("The function is about to be called.")
        func()
        print("The function was called.")
        return wrapper
    @my_decorator
    def say_hello():
        print("Hello!")
    say_hello()
```

在这个版本中，我们在 `say_hello` 函数定义上方直接使用 `@my_decorator` 语法。这告诉 Python 自动将 `my_decorator` 应用到 `say_hello` 上。结果是相同的，但代码更简洁、更简洁。

## 使用 functools.wraps

在创建装饰器时，使用 `functools.wraps` 是一种良好的做法。此函数有助于保留原始函数的元数据，例如其名称、文档字符串和其他属性。如果没有 `functools.wraps`，装饰后的函数可能会失去其身份，使得调试和内省更加困难。

以下是一个示例，其中我们定义了一个没有使用 `functools.wraps` 的装饰器：

```
def my_decorator(func):
    def wrapper():
        print("The function is about to be called.")
        func()
        print("The function was called.")
        return wrapper
    @my_decorator
    def say_hello():
        "A function that says hello."
        print("Hello!")
    def another_say_hello():
        "Another function that says hello."
        print("Hello!")
    print(another_say_hello.__doc__)  # 输出: Another function that says hello.
    print(another_say_hello.__name__)  # 输出: another_say_hello
    print(say_hello.__doc__)  # 输出: None
    print(say_hello.__name__)  # 输出: wrapper
```

装饰后的函数失去了其身份（例如示例中的名称和文档字符串）并显示了包装器的身份。

以下示例显示了使用 `wraps` 的装饰器定义：

```
import functools
def my_decorator(func):
    @functools.wraps(func)
    def wrapper():
        print("The function is about to be called.")
        func()
        print("The function was called.")
        return wrapper
    @my_decorator
    def say_hello():
        "A function that says hello."
        print("Hello!")
    print(say_hello.__doc__)  # 输出: A function that says hello.
    print(say_hello.__name__)  # 输出: say_hello
```

从片段中可以看出，当我们使用 `wraps` 时，装饰器函数保留了其原始身份。

## 实际装饰器

我们在前面的部分中看到的简单装饰器不是生产就绪的。它们不能用于接受参数且无法返回装饰函数发出的值的函数。

让我们使用前面看到的简单装饰器之一来为一个接受参数的函数：

```
import functools
def my_decorator(func):
    @functools.wraps(func)
    def wrapper():
        print("The function is about to be called.")
        func()
        print("The function was called.")
        return wrapper
    @my_decorator
    def say_hello(name):
        return f"Hello {name}"
    print(say_hello("John"))
```

运行代码片段将引发错误，如下所示：

```
File "...", line 19, in 
print(say_hello("John"))
^^^^^^^^^^^^^^^^^
TypeError: say_hello() takes 0 positional arguments but 1 was given
```

为了解决这个问题，我们可以修改 `wrapper` 以接受任意位置参数和关键字参数：

```
def my_decorator(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print("The function is about to be called.")
        func(*args, **kwargs)
        print("The function was called.")
        return wrapper
```

使用装饰器定义，错误将得到修复。但使用 `print(say_hello("John"))` 打印装饰函数的结果将打印 `None`。这是因为我们在包装器内部忽略了装饰函数的返回值。

为了纠正这种行为，我们可以使用以下定义的装饰器：

```
def my_decorator(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print("The function is about to be called.")
        result = func(*args, **kwargs)
        print("The function was called.")
        return result
    return wrapper
```

现在，`print(say_hello("John"))` 将按预期打印 `Hello John`。

## 嵌套装饰器

我们可以将多个装饰器应用于函数。在这种情况下，最外层装饰器的主体将首先执行，然后是下一个最外层装饰器，依此类推，直到最内层装饰器被执行。这意味着装饰器是按嵌套方式应用的，最内层装饰器是最后一个应用的。

以下示例说明了这种行为：

```
import functools
def decorator_1(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print("Decorator 1 - Before call")
        result = func(*args, **kwargs)
        print("Decorator 1 - After call")
        return result
    return wrapper
def decorator_2(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print("Decorator 2 - Before call")
        result = func(*args, **kwargs)
        print("Decorator 2 - After call")
        return result
    return wrapper
@decorator_2
@decorator_1
def say_hello(name):
    print(f"Hello {name}")
say_hello("World")
""" 输出:
Decorator 2 - Before call
Decorator 1 - Before call
Hello World
Decorator 1 - After call
Decorator 2 - After call
"""
```

以下是发生的情况的分解：

1.  `decorator1` 被应用于 `say_hello`，创建了一个新函数，其中包含了 `decorator1` 的行为。

2.  `decorator2` 然后应用于第一次装饰的结果，创建了一个新函数，其中包含了 `decorator2` 和 `decorator1` 的行为。

3.  当调用 `say_hello` 时，`decorator2` 内部的 `wrapper` 函数首先执行，然后调用 `decorator1` 内部的 `wrapper` 函数，最后执行原始的 `say_hello`。

以下是从 *redash*（一个数据探索和可视化框架）中摘录的代码片段，展示了嵌套装饰器的使用：

```

#  文件: redash/handlers/embed.py
from flask import request
from flask_login import current_user, login_required
from redash.handlers import routes
from redash.handlers.base import (
org_scoped_rule,
record_event,
)
from redash.handlers.static import render_index
from redash.security import csp_allows_embeding
@routes.route(
org_scoped_rule("/embed/query//visualization/"),
methods=["GET"],
)
@login_required
@csp_allows_embeding
def embed(query_id, visualization_id, org_slug=None):
    record_event(
        current_org,
        current_user._get_current_object(),
        {
            "action": "view",
            "object_id": visualization_id,
            "object_type": "visualization",
            "query_id": query_id,
            "embed": True,
            "referer": request.headers.get("Referer"),
        },
    )
    return render_index()
```

在这里，多个装饰器被嵌套或链式应用于 `embed` 函数，以扩展其功能。`@routes.route` 分配了一个 *redash* 路由 URL，`@login_required` 强制用户登录才能访问此路由，而 `@csp_allows_embeding` 将为此路径设置内容安全策略。

## 带参数的装饰器

带参数的装饰器可以接受额外的参数，这些参数可以用来自定义装饰器的行为。

以下是从 *Flask AppBuilder* 中摘取的一个示例，其中装饰器函数本身接受参数：

```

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

# 文件：celery/app/__init__.py
def shared_task(*args, **kwargs):
"""创建共享任务（装饰器）。
这可以由库作者使用，以创建适用于任何应用环境的任务。
返回：
~celery.local.Proxy：一个代理，它始终从当前应用的任务注册表中获取任务。
示例：
>>> from celery import Celery, shared_task
>>> @shared_task
... def add(x, y):
...     return x + y
...
>>> app1 = Celery(broker='amqp://')
>>> add.app is app1
True
>>> app2 = Celery(broker='redis://')
>>> add.app is app2
True
"""
def create_shared_task(**options):
def __inner(fun):
name = options.get('name')

# 将任务设置为共享任务，以便未最终确定的应用程序和未来的应用程序将注册此任务的副本。
_state.connect_on_app_finalize(
lambda app: app._task_from_fun(fun, **options)
)

# 强制所有已最终确定的应用程序也获取此任务。
for app in _state._get_active_apps():
if app.finalized:
with app._finalize_mutex:
app._task_from_fun(fun, **options)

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

# 文件：cpython/Lib/dataclasses.py
def _process_class(
cls,
init,
repr,
eq,
order,
unsafe_hash,
frozen,
match_args,
kw_only,
slots,
weakref_slot,
):
...
setattr(
cls,
_PARAMS,
_DataclassParams(
init,
repr,
eq,
order,
unsafe_hash,
frozen,
match_args,
kw_only,
slots,
weakref_slot,
),
)

# 在此类中定义的特定注释（不在基类中）。
cls_annotations = inspect.get_annotations(cls)

# 现在查找我们类中的字段。在此过程中，验证一些内容，并在可能的情况下设置默认值（作为类属性）。
cls_fields = []

# 获取此模块的引用，用于 _is_kw_only()测试。
KW_ONLY_seen = False
dataclasses = sys.modules[__name__]
for name, type in cls_annotations.items():

# 看看这是否是一个更改 kw_only 值的标记。
if _is_kw_only(type, dataclasses) or (
isinstance(type, str)
and _is_type(type, cls, dataclasses, dataclasses.KW_ONLY, _is_kw_only)
):

# 将默认值更改为 kw_only=True，并忽略此注释：它不是一个真正的字段。
if KW_ONLY_seen:
raise TypeError(
f"{name!r}是 KW_ONLY，但 KW_ONLY 已经指定"
)
KW_ONLY_seen = True
kw_only = True
else:

# 否则它是一个某种类型的字段。
cls_fields.append(_get_field(cls, name, type, kw_only))

# 我们是否有任何没有注释的字段成员？
for name, value in cls.__dict__.items():
if isinstance(value, Field) and not name in cls_annotations:
raise TypeError(f"{name!r}是字段但没有类型注释")

# 获取字段列表，并仅包括真实字段。这用于以下所有方法。
field_list = [f for f in fields.values() if f._field_type is _FIELD]
...
if frozen:
_frozen_get_del_attr(cls, field_list, func_builder)
...
return cls
def dataclass(
cls=None,
/,
*,
init=True,
repr=True,
eq=True,
order=False,
unsafe_hash=False,
frozen=False,
match_args=True,
kw_only=False,
slots=False,
weakref_slot=False,
):
"""根据类中定义的字段添加 dunder 方法。
检查 PEP 526 __annotations__ 以确定字段。
"""
def wrap(cls):
return _process_class(
cls,
init,
repr,
eq,
order,
unsafe_hash,
frozen,
match_args,
kw_only,
slots,
weakref_slot,
)

# 看看我们是否以@dataclass 或@dataclass()的形式被调用。
if cls is None:

# 我们以括号的形式被调用。
return wrap

# 我们以不带括号的形式被调用@dataclass。
return wrap(cls)
```

`@dataclass`装饰器通过自动生成特殊方法（如`__init__`、`__repr__`、`__eq__`等）来简化类的创建，这些方法基于类属性。此装饰器可以带参数或不带参数调用。`_process_class`函数处理类的实际处理，根据提供的参数添加方法和属性。它还执行验证，例如确保所有字段都有类型注释。

## 将类用作装饰器

我们已经看到了使用函数定义的装饰器的各种示例。除了函数外，类也可以作为装饰器。在某些情况下，基于类的装饰器更适合涉及参数、维护状态或需要更复杂行为的使用场景。

基于类的装饰器通常涉及定义一个具有`__init__`方法的类来接受参数，以及一个`__call__`方法来使类实例可调用。`__call__`方法是实现装饰逻辑的地方。

以下来自*rq*的示例展示了定义为一个类的装饰器`job`：

```

# 文件：rq/decorators.py
from functools import wraps
from typing import TYPE_CHECKING, Any, Callable, Dict, List, Optional, Type, Union
class job:  # noqa
queue_class = Queue
def __init__(
self,
queue: Union['Queue', str],
connection: 'Redis',
timeout: Optional[int] = None,
result_ttl: int = DEFAULT_RESULT_TTL,
ttl: Optional[int] = None,
queue_class: Optional[Type['Queue']] = None,
...
):
"""一个装饰器，为装饰的函数添加一个 enqueue 方法，
该方法在调用时创建 RQ 作业。接受一个必需的 queue 参数，
可以是 Queue 类本身或表示队列名称的字符串。例如:: 
参数：
queue (Union['Queue', str]): 要使用的队列，可以是 Queue 类本身或队列名称（字符串）
connection (Optional[Redis], optional): Redis 连接。默认为 None。
timeout (Optional[int], optional): 作业超时。默认为 None。
result_ttl (int, optional): 结果生存时间。默认为 DEFAULT_RESULT_TTL。
ttl (Optional[int], optional): 生存时间。默认为 None。
...
"""
self.queue = queue
self.queue_class = backend_class(self, 'queue_class', override=queue_class)
self.connection = connection
self.timeout = timeout
self.result_ttl = result_ttl
self.ttl = ttl
...
def __call__(self, f):
@wraps(f)
def delay(*args, **kwargs):
if isinstance(self.queue, str):
queue = self.queue_class(name=self.queue, connection=self.connection)
else:
queue = self.queue
depends_on = kwargs.pop('depends_on', None)
job_id = kwargs.pop('job_id', None)
at_front = kwargs.pop('at_front', False)
if not depends_on:
depends_on = self.depends_on
if not at_front:
at_front = self.at_front
return queue.enqueue_call(
f,
args=args,
kwargs=kwargs,
timeout=self.timeout,
result_ttl=self.result_ttl,
ttl=self.ttl,
depends_on=depends_on,
job_id=job_id,
at_front=at_front,
...
)
f.delay = delay  # TODO: 在 3.0 中删除此行
f.enqueue = delay
return f
```

上面定义的`job`装饰器是一个基于类的装饰器，它为装饰的函数添加了一个 enqueue 方法。此方法在调用时创建一个 RQ 作业。装饰器接受几个参数来配置作业的行为，例如队列、连接、超时和 TTL（生存时间）。`__init__`方法使用提供的参数初始化装饰器，设置作业配置所需的必要属性。

`__call__`方法使类实例可调用。它包含实际的装饰逻辑。在片段中，`delay`函数是包装函数，它将`delay`和`enqueue`属性添加到装饰的函数中。

以下来自 RQ 库的测试用例展示了装饰器的使用示例：

```
class TestDecorator(RQTestCase):
def setUp(self):
super().setUp()
@job(queue='default', connection=self.connection)
def decorated_job(x, y):
return x + y
self.decorated_job = decorated_job
def test_decorator_preserves_functionality(self):
"""确保装饰的函数的功能仍然保留。”
self.assertEqual(self.decorated_job(1, 2), 3)
def test_decorator_adds_delay_attr(self):
"""确保装饰器为函数添加了 delay 属性，当调用时返回一个 Job 实例。”
self.assertTrue(hasattr(self.decorated_job, 'delay'))
job = self.decorated_job.enqueue(1, 2)
self.assertTrue(isinstance(job, Job))
def test_decorator_accepts_queue_name_as_argument(self):
"""确保将队列名称传递给装饰器将作业放入正确的队列。”
@job(queue='queue_name', connection=self.connection)
def hello():
return 'Hi'
result = hello.enqueue()
self.assertEqual(result.origin, 'queue_name')
```

装饰器为装饰的函数添加了`enqueue`属性，并且使用`function_name.enqueue()`调用将作业添加到队列中。

## 支持异步的装饰器

到目前为止，我们已经介绍了支持同步装饰函数的装饰器示例。在利用 asyncio 模式的函数的情况下，需要使用 `await function_name()` 语法来调用装饰函数。

下面定义的 `function_wrapper` 装饰器（在 *gradio* 库中定义）智能地支持同步和异步范式：

```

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

# 文件：superset/utils/log.py
@contextmanager
def log_context(
self,
action: str,
object_ref: str | None = None,
log_to_statsd: bool = True,
**kwargs: Any,
) -> Iterator[Callable[..., None]]:
"""
记录带有请求上下文附加信息的活动。
:param action: 用于识别事件的名称
:param object_ref: 触发此操作的 Python 对象的引用
:param log_to_statsd: 是否更新 statsd 计数器以记录操作
"""
payload_override = kwargs.copy()
start = datetime.now()

# yield 一个辅助函数来添加附加有效负载
yield lambda **kwargs: payload_override.update(kwargs)
duration = datetime.now() - start
take the action from payload_override else take the function param action
action_str = payload_override.pop("action", action)
self.log_with_context(
action_str, duration, object_ref, log_to_statsd, **payload_override
)
def _wrapper(
self,
f: Callable[..., Any],
action: str | Callable[..., str] | None = None,
object_ref: str | Callable[..., str] | Literal[False] | None = None,
allow_extra_payload: bool | None = False,
**wrapper_kwargs: Any,
) -> Callable[..., Any]:
@functools.wraps(f)
def wrapper(*args: Any, **kwargs: Any) -> Any:
action_str = (
action(*args, **kwargs) if callable(action) else action
) or f.__name__
object_ref_str = (
object_ref(*args, **kwargs) if callable(object_ref) else object_ref
) or (f.__qualname__ if object_ref is not False else None)
with self.log_context(
action=action_str, object_ref=object_ref_str, **wrapper_kwargs
) as log:
log(**kwargs)
if allow_extra_payload:

# 向装饰函数添加一个有效负载更新器
value = f(*args, add_extra_log_payload=log, **kwargs)
else:
value = f(*args, **kwargs)
return value
return wrapper
def log_this(self, f: Callable[..., Any]) -> Callable[..., Any]:
"""使用函数名称作为操作的装饰器"""
return self._wrapper(f)
```

在代码片段中，`log_this` 是装饰器，`_wrapper` 是包装函数，`log_context` 是上下文管理器。

`log_context` 函数使用请求上下文记录事件，并带有附加信息。它接受如 `action`、`object_ref` 等参数，并产生一个辅助函数来更新带有附加数据的有效负载。一旦执行完成，上下文管理器计算操作的持续时间，并连同提供的上下文一起记录。

装饰器可以使用如下方式使用：

```
@log_this
def some_function():

# 函数代码
pass
```

当调用 `some_function` 时，它将以函数名称作为操作进行记录，并且函数执行的持续时间也将被记录。

## 装饰器的使用场景

在本节中，我们将探讨装饰器的常见使用场景，包括缓存、验证、注册等。

### 缓存

装饰器可用于缓存函数调用的结果。根据要求，缓存键可以由函数的属性（名称、传递的参数等）或缓存装饰器参数生成。

以下来自 CPython 的代码片段展示了 `_async_cache` 装饰器，用于缓存异步函数的结果：

```

# 文件：cpython/Tools/jit/_llvm.py
_P = typing.ParamSpec("_P")
_R = typing.TypeVar("_R")
_C = typing.Callable[_P, typing.Awaitable[_R]]
def _async_cache(f: _C[_P, _R]) -> _C[_P, _R]:
cache = {}
lock = asyncio.Lock()
@functools.wraps(f)
async def wrapper(
*args: _P.args, **kwargs: _P.kwargs  # pylint: disable = no-member
) -> _R:
async with lock:
if args not in cache:
cache[args] = await f(*args, **kwargs)
return cache[args]
return wrapper
```

在代码中，`cache` 字典用于存储函数调用的结果。参数元组（`args`）作为缓存键。在每次调用时，`wrapper` 会检查结果是否存在于缓存中，然后再调用装饰函数。

### 时间

装饰器用于计时操作，这在调试时非常有用。

以下是一个来自 *PyTorch* 的计时装饰器的示例：

```

# 文件: pytorch/tools/nightly.py
@contextlib.contextmanager
def timer(logger: logging.Logger, prefix: str) -> Iterator[None]:
"""计时上下文管理器"""
start_time = time.time()
yield
logger.info("%s took %.3f [s]", prefix, time.time() - start_time)
F = TypeVar("F", bound=Callable[..., Any])
def timed(prefix: str) -> Callable[[F], F]:
"""用于计时的装饰器"""
def dec(f: F) -> F:
@functools.wraps(f)
def wrapper(*args: Any, **kwargs: Any) -> Any:
global LOGGER
logger = cast(logging.Logger, LOGGER)
logger.info(prefix)
with timer(logger, prefix):
return f(*args, **kwargs)
return cast(F, wrapper)
return dec
```

在这里，提供的代码中的 `timed` 装饰器旨在测量和记录函数的执行时间。上下文管理器使用（`with timer(logger, prefix)`）处理函数执行时间的计时和记录。

### 注册

装饰器可用于注册，即填充相关函数的注册表，以便可以在以后从注册表中检索并使用这些函数。注册在程序中遇到装饰语法（`@decorator`）时立即发生，因此装饰的函数在模块导入或脚本执行时立即添加到注册表中。这允许集中收集函数，可以根据特定标准或事件动态访问和使用。

SQLAlchemy 中的 `listens_for` 装饰器用于注册事件监听器：

```

# 文件: lib/sqlalchemy/event/api.py
from .registry import _EventKey
def _event_key(
target: _ET, identifier: str, fn: _ListenerFnType
) -> _EventKey[_ET]:
for evt_cls in _registrars[identifier]:
tgt = evt_cls._accept_with(target, identifier)
if tgt is not None:
return _EventKey(target, identifier, fn, tgt)
else:
raise exc.InvalidRequestError(
"No such event '%s' for target '%s'" % (identifier, target)
)
def listen(
target: Any, identifier: str, fn: Callable[..., Any], *args: Any, **kw: Any
) -> None:
"""为给定的目标注册监听器函数。
:func:`.listen` 函数是 SQLAlchemy 事件系统的主接口之一，文档在 :ref:`event_toplevel`。
"""
_event_key(target, identifier, fn).listen(*args, **kw)
def listens_for(
target: Any, identifier: str, *args: Any, **kw: Any
) -> Callable[[Callable[..., Any]], Callable[..., Any]]:
"""将函数装饰为给定目标 + 标识符的监听器。
:func:`.listens_for` 装饰器是 SQLAlchemy 事件系统的主接口之一，文档在 :ref:`event_toplevel`。
此函数通常具有与 :func:`.listen` 相同的 kwargs。
例如:: 
from sqlalchemy import event
from sqlalchemy.schema import UniqueConstraint
@event.listens_for(UniqueConstraint, "after_parent_attach")
def unique_constraint_name(const, table):
const.name = "uq_%s_%s" % (
table.name,
list(const.columns)[0].name
)
"""
def decorate(fn: Callable[..., Any]) -> Callable[..., Any]:
listen(target, identifier, fn, *args, **kw)
return fn
return decorate
```

以下是在上述片段中存在的关键组件：

1.  _event_key *函数*:

    此函数生成一个事件键，该键唯一标识事件监听器。

2.  listen *函数*:

    此函数为给定的 `target` 和 `identifier` 注册监听器函数（`fn`）。它使用 `_event_key` 函数获取事件键，然后调用事件键上的 `listen` 方法来注册监听器。

3.  listens_for *装饰器*:

    这是一个将函数注册为事件监听器的装饰器函数。

`decorate` 函数是实际应用于目标函数的装饰器。在 `decorate` 函数内部，调用 `listen` 函数。这会将函数 `fn` 注册为指定事件的监听器。

### 验证

装饰器可用于在函数上强制执行验证规则，确保在函数执行之前满足某些条件。

以下是从 *Django* 的代码片段中，使用 `require_http_methods` 装饰器来验证视图函数只接受特定的 HTTP 请求方法：

```

# 文件: django/views/decorators/http.py
def require_http_methods(request_method_list):
"""
装饰器使视图只接受特定的请求方法。用法:: 
@require_http_methods(["GET", "POST"])
def my_view(request):

# 我现在可以假设只有 GET 或 POST 请求会到这里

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

# 文件: nova/rpc.py
def if_notifications_enabled(f):
"""仅在版本化通知启用时调用装饰的方法。”
@functools.wraps(f)
def wrapped(*args, **kwargs):
if (NOTIFIER.is_enabled() and
CONF.notifications.notification_format in ('both',
'versioned')):
return f(*args, **kwargs)
else:
return None
return wrapped
```

上面定义的 `wrapped` 函数包含条件执行的逻辑。它通过评估以下两个条件来检查是否启用了版本化通知：

*   `NOTIFIER.is_enabled()`: 这检查通知器是否启用。

*   `CONF.notifications.notification_format in ('both', 'versioned')`: 这检查通知格式是否为“both”或“versioned”。

如果两个条件都满足，则使用提供的参数（`*args` 和 `**kwargs`）调用原始函数 `f`。否则，函数返回 `None`，并且装饰的函数（`f`）不会执行。

### 记录日志

装饰器可以用来为函数添加额外的日志行为，用于记录函数执行细节、处理异常等目的。

在以下来自 *hydra* 的代码中，`log_exceptions` 装饰器被设计用来记录在装饰函数执行过程中发生的任何未捕获的异常：

```

# 文件：hydra/utils.py
log = get_logger("utils")
def log_exceptions(func):
"""
使用记录器记录异常，包括主机：端口信息
"""
@functools.wraps(func)
def wrapper(*args, **kwargs):
if "stats" in kwargs:

# stats 可能是一个关键字参数
stats = kwargs["stats"]
elif len(args) > 0:

# 或者最后一个位置参数
stats = args[-1]
if not hasattr(stats, "exceptions"):
stats = None
else:

# 或者不是...
stats = None
try:
return func(*args, **kwargs)
except SystemExit:

# 直接退出，不要在尝试退出时记录/捕获
raise
except:
log.exception("未捕获的异常")

# 如果我们有可用的异常计数器，则增加异常计数
if stats:
stats.exceptions += 1
return wrapper
```

在这里，`log_exceptions` 装饰器在发生异常时使用自定义记录器为装饰函数添加额外的日志。对于除 `SystemExit` 之外的异常，`except` 块使用 `log.exception("未捕获的异常")` 记录异常。这些添加的日志信息将有助于定位和修复应用程序的 bug 和错误。

### 异常处理

我们可以将异常处理委托给装饰器，以便在多个函数中复制这种行为。

以下来自 *yt-dlp*（一个 YouTube 视频下载库）的示例展示了用于处理异常的装饰器（`_handle_extraction_exceptions`）：

```

# 文件：yt_dlp/YoutubeDL.py
def _handle_extraction_exceptions(func):
@functools.wraps(func)
def wrapper(self, *args, **kwargs):
while True:
try:
return func(self, *args, **kwargs)
except (DownloadCancelled, LazyList.IndexError, PagedList.IndexError):
raise
except ReExtractInfo as e:
if e.expected:
self.to_screen(f'{e}; 重新提取数据')
else:
self.to_stderr('\r')
self.report_warning(f'{e}; 重新提取数据')
continue
except GeoRestrictedError as e:
msg = e.msg
if e.countries:
msg += '\n 此视频可在 {} 中观看。'.format(', '.join(
map(ISO3166Utils.short2full, e.countries)))
msg += '\n 您可能需要使用 VPN 或代理服务器（使用--proxy）来绕过限制。'
self.report_error(msg)
except ExtractorError as e:  # 我们多少预期的错误
self.report_error(str(e), e.format_traceback())
except Exception as e:
if self.params.get('ignoreerrors'):
self.report_error(str(e), tb=encode_compat_str(traceback.format_exc()))
else:
raise
break
return wrapper
```

这里的装饰器确保捕获并适当地处理特定异常，例如在特定错误上重新提取数据、报告地理限制和记录意外错误。以这种方式，异常处理被集中化，并且可以在负责下载和提取数据的函数之间重用。

## 结论

装饰器是 Python 中的一个强大工具。这些是 Python 语法糖的一种形式，它利用闭包以干净和可读的方式扩展函数或类的行为。通过将额外任务从主逻辑中分离出来，它们帮助我们编写更干净、可重用的代码。在本章中，我们探讨了定义装饰器的各种方法，包括装饰类、创建带参数的装饰器、将装饰器应用于异步函数以及使用类作为装饰器。我们还讨论了缓存、验证、注册和计时等实际用例。通过理解和利用这些技术，我们可以显著提高 Python 代码的功能性和可维护性。

