# 8. 异常处理

异常是在程序执行期间发生的错误，有时也称为运行时错误。例如，如果你试图加载一个不存在的文件，可能会发生“文件未找到”错误；或者，如果程序期望输入数字，而你却在字段中输入了文本，则可能发生“类型错误”。

异常对于处理文件处理、网络访问和数据输入时遇到的错误非常有用。

这些错误可以使用 Python 的异常处理程序来优雅地处理。

## 异常类型

以下是 Python 文档中列出的内置异常列表。

表 8-1

Python 内置异常

| 异常 | 原因 |
| --- | --- |
| `AssertionError` | 当 `assert` 语句失败时引发 |
| `AttributeError` | 当属性赋值或引用失败时引发 |
| `EOFError` | 当 `input()` 函数遇到文件结束条件时引发 |
| `FileNotFoundError` | 当请求的文件或目录不存在时引发。对应 errno `ENOENT` |
| `FloatingPointError` | 当浮点运算失败时引发 |
| `GeneratorExit` | 当调用生成器的 `close()` 方法时引发 |
| `ImportError` | 当找不到导入的模块时引发 |
| `IndexError` | 当序列的索引超出范围时引发 |
| `KeyError` | 当在字典中找不到键时引发 |
| `KeyboardInterrupt` | 当用户按下中断键（`Ctrl+C` 或 `Delete`）时引发 |
| `MemoryError` | 当操作耗尽内存时引发 |
| `NameError` | 当在局部或全局作用域中找不到变量时引发 |
| `NotImplementedError` | 由抽象方法引发 |
| `OSError` | 当系统操作导致系统相关错误时引发 |
| `OverflowError` | 当算术运算的结果过大而无法表示时引发 |
| `ReferenceError` | 当使用弱引用代理访问已被垃圾回收的引用对象时引发 |
| `RuntimeError` | 当错误不属于任何其他类别时引发 |
| `StopIteration` | 由 `next()` 函数引发，表示迭代器没有更多项可返回 |
| `SyntaxError` | 当解析器遇到语法错误时引发 |
| `IndentationError` | 当缩进不正确时引发 |
| `TabError` | 当缩进包含不一致的制表符和空格时引发 |
| `SystemError` | 当解释器检测到内部错误时引发 |
| `SystemExit` | 由 `sys.exit()` 函数引发 |
| `TypeError` | 当函数或操作应用于类型不正确的对象时引发 |
| `UnboundLocalError` | 当引用函数或方法中的局部变量，但该变量尚未绑定时引发 |
| `UnicodeError` | 当发生与 Unicode 相关的编码或解码错误时引发 |
| `UnicodeEncodeError` | 当编码过程中发生与 Unicode 相关的错误时引发 |
| `UnicodeDecodeError` | 当解码过程中发生与 Unicode 相关的错误时引发 |
| `UnicodeTranslateError` | 当翻译过程中发生与 Unicode 相关的错误时引发 |
| `ValueError` | 当函数获取到类型正确但值不正确的参数时引发 |
| `ZeroDivisionError` | 当除法或取模运算的第二个操作数为零时引发 |

每当发生异常时，解释器都会停止执行程序并引发如上表所示的异常错误。

你可以使用 `try` 和 `except` 关键字捕获这些异常，并提供代码来处理错误。

## 捕获异常

如果我们运行以下代码，Python 解释器将引发 `FileNotFoundError` 异常，因为不存在名为“file.txt”的文件。这将导致程序崩溃。

![](img/533819_1_En_8_Figa_HTML.jpg)

Python 文件窗口显示了一组代码，在 Python 3.8.1 Shell 窗口中展示了“文件未找到错误”。

你可以使用 `try` 和 `except` 关键字捕获异常。只需将你的代码放在“try”块中，并将每个异常的错误处理代码放在“except”块中，如下所示：

```
try:
# 正常执行的代码
except [异常（见上表）]:
# 处理异常的代码
```

`try` 块包含要执行的代码。`except` 块包含处理错误的代码。

让我们再次查看该程序。我们可以将代码放入“try”块中。然后添加一个“except”块来处理错误。如果我们查看 Shell 中的错误消息，会发现这是一个 `FileNotFoundError`。我们可以将其添加到“except”关键字之后。

现在，当我们运行程序时，会得到一个简单的消息，而不是一个难看的错误。

![](img/533819_1_En_8_Figb_HTML.jpg)

Python 文件窗口显示了一组代码，突出显示了关键字 `try` 和 `except`，并在 Python 窗口中展示了“文件未找到”错误。

使用 `finally` 块执行任何清理操作。无论 `try` 语句是否产生异常，`finally` 语句都会执行。

```
try:
file = open("file.txt", "r") data = file.read()
except FileNotFoundError: print("文件未找到")
finally: f.close()
```

## 引发自定义异常

使用 `raise` 关键字强制引发指定的异常，后跟本章开头表 8-1 中的错误类型。

```
if number < 0:
raise ValueError ("仅允许负数。")
```

在文件 `raise.py` 中，我们引发了一个 `ValueError` 异常。

![](img/533819_1_En_8_Figc_HTML.png)

Python 文件窗口显示了一组代码，其中突出显示了一行，内容为“raise value error, negative numbers are now allowed”。

## 总结

*   异常是在程序执行期间发生的错误，有时称为运行时错误。

*   你可以使用 `try` 和 `except` 关键字捕获异常。