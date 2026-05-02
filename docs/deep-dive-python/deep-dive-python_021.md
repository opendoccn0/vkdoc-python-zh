# format_exception_only 返回一个字符串列表，每个字符串以换行符结尾。我们将它们合并成一个字符串，并在传递给 logger.error 之前删除最后的换行符。
logger.error("".join(output).rstrip())
exit_func()
```

在此代码中，`format_exception_only` 在非调试环境中被调用，因为它只返回异常类型和消息，而不包含堆栈跟踪。

调用在代码片段的注释（1）中被标记。`format_exception_only` 函数返回一个字符串列表，每个字符串代表格式化后的异常的一行。在这种情况下，通常只有一行或两行：异常类型和异常消息。下面的代码将这些行连接起来，删除尾随换行符，并将其写入 stderr：

`logger.error("".join(output).rstrip())`

这种使用 `format_exception_only()` 的方式具有几个目的：

1.  *简洁性*：它提供了简明扼要的异常描述，而不包含可能很长的堆栈跟踪。

2.  对于非调试模式，它向用户提供有关错误发生情况的信息，而不会让他们淹没在技术细节中。

## sys 模块：`excepthook` 和 `exc_info`

### sys.exc_info

`sys.exc_info` 是一个函数，它返回有关当前正在处理的异常的信息。它提供了对最近引发的异常的类型、值和跟踪信息的访问。此函数返回已处理的异常的旧式表示。如果当前正在处理异常 `e`（因此 `sys.exception()` 会返回 `e`），则 `sys.exc_info()` 返回元组 `(type(e), e, e.__traceback__)`。这在需要详细异常信息进行日志记录、调试或自定义错误处理例程的场景中非常有用。

以下是从 CPython 的代码模块中使用的 `exc_info` 的片段：

```
