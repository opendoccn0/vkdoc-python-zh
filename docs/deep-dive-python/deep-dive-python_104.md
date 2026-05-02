# 文件：scrapy/exporters.py
class BaseItemExporter:
def __init__(self, *, dont_fail: bool = False, **kwargs: Any):
self._kwargs: Dict[str, Any] = kwargs
self._configure(kwargs, dont_fail=dont_fail)
def _configure(self, options: Dict[str, Any], dont_fail: bool = False) -> None:
"""通过从`options`字典中弹出选项来配置导出器。
如果设置了 dont_fail，则不会在遇到意外的选项时引发异常
（对于在子类的`__init__`方法中使用关键字参数很有用）
"""
self.encoding: Optional[str] = options.pop("encoding", None)
self.fields_to_export: Union[Mapping[str, str], Iterable[str], None] = (
options.pop("fields_to_export", None)
)
...
def export_item(self, item: Any) -> None:
raise NotImplementedError
...
def serialize_field(
self, field: Union[Mapping[str, Any], Field], name: str, value: Any
) -> Any:
serializer: Callable[[Any], Any] = field.get("serializer", lambda x: x)
return serializer(value)
def _get_serialized_fields(
self, item: Any, default_value: Any = None, include_empty: Optional[bool] = None
) -> Iterable[Tuple[str, Any]]:
"""返回要导出的字段作为元组的可迭代对象
(name, serialized_value)
"""
item = ItemAdapter(item)
...
for field_name in field_iter:
if isinstance(field_name, str):
item_field, output_field = field_name, field_name
else:
item_field, output_field = field_name
if item_field in item:
field_meta = item.get_field_meta(item_field)
value = self.serialize_field(field_meta, output_field, item[item_field])
else:
value = default_value
yield output_field, value
class JsonLinesItemExporter(BaseItemExporter):
def __init__(self, file: BytesIO, **kwargs: Any):
super().__init__(dont_fail=True, **kwargs)
self.file: BytesIO = file
self._kwargs.setdefault("ensure_ascii", not self.encoding)
self.encoder: JSONEncoder = ScrapyJSONEncoder(**self._kwargs)
def export_item(self, item: Any) -> None:
itemdict = dict(self._get_serialized_fields(item))
data = self.encoder.encode(itemdict) + "\n"
self.file.write(to_bytes(data, self.encoding))
```
在这里，`JsonLinesItemExporter`类的`__init__`方法也使用`super().__init__`初始化其基类，以便可以利用从基类`BaseItemExporter`继承的方法。这也可以通过以下调用完成：

BaseItemExporter.__init__(self, dont_fail=True, **kwargs)

#### 在多重继承中使用 super

`super()`在多重继承场景中也非常有用。

从 Python 文档中，`super`的签名如下：

*   *class* super(*type*, *object_or_type=None*)

*   返回一个代理对象，将方法调用委托给*type*的父类或兄弟类。

*   *object_or_type*确定要搜索的方法解析顺序。搜索从紧随*type*之后的类开始。

下面的代码片段展示了多重继承的一个例子，其中类 C 从类`A`和`B`继承：

```
class A:
def __init__(self):
print("初始化类 A")
self.a = "类 A"
def display(self):
print("来自类 A 的方法调用")
class B:
def __init__(self):
print("初始化类 B")
self.b = "类 B"
def display(self):
print("来自类 B 的方法调用")
class C(A, B):
def __init__(self):
super().__init__()  # 由于 MRO 调用 A 的 __init__
super(A, self).__init__()  # 由于 MRO 在 A 之后调用 B 的 __init__
print("初始化类 C")
self.c = "类 C"
def display(self):
super().display()  # 由于 MRO 调用 A 的 display
super(A, self).display()  # 由于 MRO 在 A 之后调用 B 的 display
print("来自类 C 的方法调用")
c_instance = C()
c_instance.display()
"""输出：
初始化类 A
初始化类 B
初始化类 C
来自类 A 的方法调用
来自类 B 的方法调用
来自类 C 的方法调用
"""
```
如上例所示，不带参数的`super()`调用将根据 MRO 调用类`A`的方法。要专门访问类`B`的方法，使用`super(A, self)`，因为`B`在 MRO 中紧随类`A`之后。
```


### 内置对象

`object` 是 Python 中所有类的基类。`object` 上的方法可以直接在任何类中调用。

在其他超类的情况下，这种行为是相同的。使用超类名称，可以在子类内部调用其方法，例如 `Superclass.method(self, *args, **kwargs)`。

使用 `object` 的调用通常是为了通过调用在最终基类中找到的未修改的方法定义来覆盖当前类中的某些行为或限制。

这种用法的一个例子是在 `celery`，一个任务队列中：

```
# celery/local.py
class Proxy:
"""Proxy to another object."""
__slots__ = ('__local', '__args', '__kwargs', '__dict__')
def __init__(self, local,
args=None, kwargs=None, name=None, __doc__=None):
object.__setattr__(self, '_Proxy__local', local)
object.__setattr__(self, '_Proxy__args', args or ())
object.__setattr__(self, '_Proxy__kwargs', kwargs or {})
if name is not None:
object.__setattr__(self, '__custom_name__', name)
if __doc__ is not None:
object.__setattr__(self, '__doc__', __doc__)
...
```

`Proxy` 类被定义为槽类。为了添加一些不在类槽中的属性，使用了 `object.__setattr__`。调用 `self.attribute` 或 `setattr(self, attribute_name)` 将导致错误，因为该类是槽化的。这是通过使用 `object` 基类调用来重写的。

### 继承的替代方案

有时，继承可能导致如下复杂性：

*   *紧密耦合*：基类与其子类之间的强依赖关系

*   *子类爆炸*：随着需求的增长，子类的数量增加，以适应微小的行为变化

根据情况，还可以采用各种其他设计方法。其中一些包括：

1.  *组合*：而不是创建子类，我们可以将其他类的实例作为属性包含在内。

2.  *使用混合*：这些是用于向子类提供专用功能的专用类。

3.  *委托*：在委托中，一个对象通过将其传递给另一个（受委托者）来处理请求。

## 混合

混合是用于向其他类提供常用功能的类。这些类不打算被实例化。

混合类概念在 Python 文档中没有正式定义；相反，它是一种用于促进代码重用的设计模式。这种模式在开源项目和各种 CPython 模块中很普遍。它们通过继承扩展类功能，提供了一种灵活的重用代码的方式。

Django 提供了混合来强制执行访问控制和权限检查。这些被使用 Django 的项目用于实现授权：

```
# 文件：django/contrib/auth/mixins.py
class AccessMixin:
"""
抽象 CBV 混合，为访问混合提供相同可定制的功能。
"""
login_url = None
permission_denied_message = ""
raise_exception = False
redirect_field_name = REDIRECT_FIELD_NAME
def get_login_url(self):
"""
覆盖此方法以覆盖 login_url 属性。
"""
login_url = self.login_url or settings.LOGIN_URL
if not login_url:
raise ImproperlyConfigured(
f"{self.__class__.__name__} 缺少 login_url 属性。定义 "
f"{self.__class__.__name__}.login_url，settings.LOGIN_URL，或覆盖 "
f"{self.__class__.__name__}.get_login_url()."
)
return str(login_url)
def get_permission_denied_message(self):
"""
覆盖此方法以覆盖 permission_denied_message 属性。
"""
return self.permission_denied_message
def handle_no_permission(self):
if self.raise_exception or self.request.user.is_authenticated:
raise PermissionDenied(self.get_permission_denied_message())
...
return redirect_to_login(
path,
resolved_login_url,
self.get_redirect_field_name(),
)
...
class PermissionRequiredMixin(AccessMixin):
"""验证当前用户是否具有所有指定的权限。”
permission_required = None
def get_permission_required(self):
"""
覆盖此方法以覆盖 permission_required 属性。必须返回一个可迭代对象。
"""
if self.permission_required is None:
raise ImproperlyConfigured(
f"{self.__class__.__name__} 缺少 permission_required 属性。定义 "
f"{self.__class__.__name__}.permission_required，或覆盖 "
f"{self.__class__.__name__}.get_permission_required()."
)
if isinstance(self.permission_required, str):
perms = (self.permission_required,)
else:
perms = self.permission_required
return perms
def has_permission(self):
"""
覆盖此方法以自定义检查权限的方式。
"""
perms = self.get_permission_required()
return self.request.user.has_perms(perms)
def dispatch(self, request, *args, **kwargs):
if not self.has_permission():
return self.handle_no_permission()
return super().dispatch(request, *args, **kwargs)
```

Django 提供了以下：

*   `AccessMixin` 用于处理基于当前用户的访问控制。

*   `PermissionRequiredMixin` 基于 `AccessMixin` 来检查用户是否具有所有必需的权限（通常用于基于角色的访问控制系统）。

可以看出，在 `PermissionRequiredMixin` 中，重写了 `dispatch` 方法，并且只有在权限检查成功完成后才调用父 `dispatch`。在 Django 中，`dispatch` 方法负责处理来自前端的前端 HTTP 请求。

Pretalx，一个流行的基于 Django 的事件管理系统，从 Django 继承了 `PermissionRequiredMixin`：



```
# 文件：src/pretalx/common/mixins/views.py
class PermissionRequired(PermissionRequiredMixin):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        if not hasattr(self, "get_permission_object"):
            for key in ("permission_object", "object"):
                if getattr(self, key, None):
                    self.get_permission_object = lambda self: getattr(self, key)  # noqa
    def has_permission(self):
        result = super().has_permission()
        if not result:
            request = getattr(self, "request", None)
            if request and hasattr(request, "event"):
                key = f"pretalx_event_access_{request.event.pk}"
                if key in request.session:
                    sparent = SessionStore(request.session.get(key))
                    parentdata = []
                    with suppress(Exception):
                        parentdata = sparent.load()
                    return "event_access" in parentdata
        return result
    def get_login_url(self):
        """我们这样做是为了避免泄露现有页面的数据。"""
        raise Http404()
    def handle_no_permission(self):
        request = getattr(self, "request", None)
        if (
            request
            and hasattr(request, "event")
            and request.user.is_anonymous
            and "cfp" in request.resolver_match.namespaces
        ):
            params = "&" + request.GET.urlencode() if request.GET else ""
            return redirect(
                request.event.urls.login + f"?next={quote(request.path)}" + params
            )
        raise Http404()
```
一些方法根据应用需求进行了重写。

此混入类用于实现以下 Django 视图的访问控制，用于显示活动主页：

```
# 文件：src/pretalx/cfp/views/event.py
class EventPageMixin(PermissionRequired):
    permission_required = "cfp.view_event"
    def get_permission_object(self):
        return getattr(self.request, "event", None)
class EventStartPage(EventPageMixin, TemplateView):
    template_name = "cfp/event/index.html"
    @context
    def has_submissions(self):
        return (
            not self.request.user.is_anonymous
            and self.request.event.submissions.filter(
                speakers__in=[self.request.user]
            ).exists()
        )
    @context
    def has_featured(self):
        return self.request.event.submissions.filter(is_featured=True).exists()
    @context
    def submit_qs(self):
        params = [
            (key, self.request.GET.get(key))
            for key in ["track", "submission_type", "access_code"]
            if self.request.GET.get(key) is not None
        ]
        return f"?{urlencode(params)}" if params else ""
```
在视图文件中，创建了一个 EventPageMixin 类，并定义了请求页面的权限（`cfp.view_event`）。EventStartPage Django 视图继承了这个混入类。Django 调用视图的 dispatch 方法来响应用户访问页面的请求，因此，每当访问此视图时，都会调用 PermissionRequiredMixin 的 dispatch 方法。在成功检查`cfp.view_event`权限后，视图将被渲染。

## 不应使用类的情况

类可以帮助我们利用面向对象编程范式在代码中模拟现实世界的实体。Python 不是纯粹的面向对象语言，我们可以不使用类来编写 Python 代码。

以下是一些可能不是最佳选择的情况：

1.  *简短、简单的脚本*：只有一两个相关方法的简短脚本可能可以用函数而不是类来建模。

2.  *重点是数据*：当重点是数据（而不是其操作）时，我们应该使用适当的数据结构、namedtuples 或 dataclasses 来表示数据，而不是选择传统的类。

3.  *性能至关重要*：与使用函数相比，类会增加一些开销。当脚本需要权衡性能与可读性或可维护性时，应首选使用函数。

## 结论

我们已经探讨了 Python 类的各种功能，探讨了改进代码组织、数据管理和灵活性的技术。

以下概念与类和面向对象编程相关，但本章未涉及。我们将在各自的章节中探讨每个概念：

*   *元类（第 10 章）*：介绍自定义类创建过程

*   *Dunder 方法（第 8 章）*：可以覆盖对象行为的特殊方法

*   *抽象基类（第 19 章）*：包含基于继承的模式的抽象基类

