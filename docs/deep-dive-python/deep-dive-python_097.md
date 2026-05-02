# Linting.NO_LINTING constant
compiler_linting: Linting = int(compiler.NO_LINTING),  # type: ignore
server_side_cursors: bool = False,
**kwargs: Any,
):
if server_side_cursors:
if not self.supports_server_side_cursors:
raise exc.ArgumentError(
"Dialect %s does not support server side cursors" % self
)
else:
self.server_side_cursors = True
if getattr(self, "use_setinputsizes", False):
util.warn_deprecated(
"The dialect-level use_setinputsizes attribute is "
"deprecated.  Please use "
"bind_typing = BindTyping.SETINPUTSIZES",
"2.0",
)
self.bind_typing = interfaces.BindTyping.SETINPUTSIZES
self.positional = False
self._ischema = None
self.dbapi = dbapi
...
```

特定的方言，如 `MySQLDialect`，继承自 `DefaultDialect`，并覆盖必要的属性和方法：



```
