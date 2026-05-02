# 创建一个所需类型的全新 ConnectionPool
scheme = request_context["scheme"]  # <----
host = request_context["host"]
port = request_context["port"]
...
```

当库开始采用类型注解并使用 mypy 进行类型检查时，他们发现这个函数中存在一个错误。

代码中省略了 `request_context` 参数的必选性。但实际上，该参数是必需的（因为它在函数体内部使用，而没有检查其是否存在），这会导致运行时错误。

在类型检查中使用 mypy 时，由于这个原因报告了一个错误，并按以下方式修复了该错误：

```
