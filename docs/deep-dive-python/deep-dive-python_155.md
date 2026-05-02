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
