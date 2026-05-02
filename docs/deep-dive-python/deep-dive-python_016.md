# 我们没有检测到 __main__ 程序，返回正常的堆栈跟踪
return traceback.format_exc()
```

这个函数 `_get_user_stacktrace` 设计用于提供专注于用户代码的定制堆栈跟踪，而不是包括可能包含内部库调用的整个堆栈跟踪。以下是它如何使用 `traceback.format_exc()` 的说明：

1.  函数首先使用 `traceback.extract_tb(sys.exc_info()[2])` 提取完整的堆栈跟踪。

2.  然后它遍历堆栈帧，寻找与用户主程序对应的帧（通过 `user_program_abspath` 识别）。

3.  一旦找到用户的主程序帧，它计算从该点到最后一个堆栈跟踪的帧数（`remaining_frames`）。

4.  `format_exc()` 的关键用法是在用户的主程序在堆栈中找到时：

```
return traceback.format_exc(limit=-remaining_frames)
```

在这里，`format_exc()` 使用一个负的 `limit`。这告诉 `format_exc()` 只包括最后 `remaining_frames` 个帧在格式化的堆栈跟踪中。这有效地将堆栈跟踪裁剪到只显示从用户代码开始的帧。



### traceback.format_exception_only

`traceback.format_exception_only` 函数返回一个表示异常类型和值的字符串列表。此函数在需要简洁地表示异常而不包含完整跟踪信息时非常有用。

函数签名可以简化如下：

*   `etype`: 异常类型

*   `value`: 异常值

```
traceback.format_exception_only(etype, value)
```

从 Python 3.10 开始，不再需要传递 `value`，可以直接将异常对象作为第一个参数传递。如果提供了 `value`，则第一个参数将被忽略，以提供向后兼容性。

`traceback.format_exception_only` 返回一个字符串列表，每个字符串代表格式化后的异常类型和值的一行。

以下是从 *certbot* 的日志代码中使用的 `traceback.format_exception_only` 的片段：

```
