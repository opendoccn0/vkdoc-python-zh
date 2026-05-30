# 这将在 `f3` 深处引发一个 `NameError`

`f1()`

调用这个简单的函数将产生以下回溯：

```
Traceback (most recent call last):

  File "./traceback.py", line 6, in <module>

    f1()

  File "./traceback.py", line 1, in f1

    def f1(): f2()

  File "./traceback.py", line 2, in f2

    def f2(): f3()

  File "./traceback.py", line 3, in f3

    def f3(): foo

NameError: global name 'foo' is not defined
```

如你所见，回溯为你提供了方法调用堆栈的完整解释，从异常最终到达你（程序员）的位置（在 `<module>` 中），一直追溯到 `f3()` 中异常的原始来源。如果你也使用了模块中的代码（有关如何操作的更多信息，请参见第 11 章），一个好的经验法则是：将回溯读到你自己编写的最后一部分，并在那里查找你可能犯的任何错误。当然，标准库中也可能出现编程错误，但这种情况相当罕见。

你也可以在处理错误时使用 `traceback` 模块从错误中提取回溯，例如，你可以将完整的回溯记录到某处，然后继续运行程序。我们在此不讨论该技术，但下一章将讨论模块，并且 Python 的模块标准库在 Python 网站上都有相当深入的文档说明和示例。

## 异常链与回溯

如果一个异常被处理，但处理该异常的 `try` 语句本身又引发了另一个异常，那么追踪未捕获的异常会变得更加困难。从调试器的角度来看，最大的担忧是原始异常在被处理后可能变得无法访问。然而，回溯提供了一种方法，可以确定一个异常是否是在处理另一个异常的上下文中引发的：这被称为异常**链**。

如果一个异常正在被处理，而另一个异常因意外或通过不相关的 `raise` 语句被引发，则第一个异常会被设置为第二个异常的 `__context__` 属性。但是，如果你想直接因正在处理的异常而引发一个新异常，可以使用 `raise...from` 语法来显示连接：原始异常会被设置为新异常的 `__cause__` 属性。

`__cause__` 和 `__context__` 的组合产生了复杂但有用的回溯。将清单 10-14 保存为 `chaining.py`，然后运行它。

***清单 10-14.*** *演示异常链*

```python
def return_explicit_chain():

    try:

        # 捕获一个 NameError，并 "from" 它引发一个新错误

        try: foo

        except Exception as e:

            raise Exception("Explicitly raised") from e

    # 重新捕获新异常

    except Exception as e2:

        return e2

def return_implicit_chain():

    try:

        # 捕获一个 NameError，但意外引发一个 KeyError

        try: foo

        except Exception as e:

            {}['bar']

    # 重新捕获新异常

    except Exception as e2:

        return e2
```