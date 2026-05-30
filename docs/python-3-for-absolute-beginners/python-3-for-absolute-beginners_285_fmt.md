# 带异常处理的方法

```python
def divide_by_safe_inaccurate(x, y):
    try:
        return divide_by(x, y)
    except ZeroDivisionError:
        return 10000000000000000
```

```python
print("安全除法 3 / 2 = {0:g}".format(divide_by_safe_inaccurate(3, 2)))
print("不安全除法 3 / 2 = {0:g}".format(divide_by(3, 2)))
print("安全除法 3 / 0 = {0:g}".format(divide_by_safe_inaccurate(3, 0)))
print("不安全除法 3 / 0 = {0:g}".format(divide_by(3, 0)))
```

代码清单 10-2 将产生以下输出：

```
安全除法 3 / 2 = 1.5
不安全除法 3 / 2 = 1.5
安全除法 3 / 0 = 1e16
```

```
回溯（最近一次调用最后）：
  File "basic_handling.py", line 15, in <module>
    print("不安全除法 3 / 0 = {0:g}".format(divide_by(3, 0)))
  File "basic_handling.py", line 3, in divide_by
    return x / y
ZeroDivisionError: 整数除法或取模运算除数为零
```

在代码清单 10-2 中，我们仅在最后才让不安全的方法引发异常：程序在遇到第一个未捕获的异常时终止。如果在引发异常之后还有任何代码，这些代码将不会被执行。重要的是要记住，当除法运算符“注意到”其第二个参数为零时，异常会在 `divide_by()` 和 `divide_by_safe()` 这两个方法内部被创建。但 `divide_by_safe_inaccurate()` 中的 `try...except` 语句告诉该方法如何处理异常，因此异常不会进一步向上传播。另一方面，`divide_by()` 中的错误由除法运算符引发，然后由 `divide_by()` 方法本身再次引发，并向上传播到程序主体：最终整个程序放弃执行并向用户报告错误。

同样重要的是要认识到，丢弃异常并返回一个不能反映输入值的结果通常并不可取：大多数使用你方法的程序员会期望当除数为零时，它*不会*返回一个标准的大数字；事实上，他们期望得到一个*异常*！因此，我们现在将扩展这个简单的异常处理示例，向你展示它如何在帮助你的同时，让你的方法按照应有的方式运行。

## 异常的类别

Python 有许多不同的内置异常类别。这意味着当引发异常时，仅凭异常的类别，你就能大致了解出了什么问题。

## 异常对象与类层次结构

尽管存在许多不同的异常类别，但它们实际上最终都是 `BaseException` 类的子类（或子类的子类等）。事实上，你在 Python 中可能使用的所有异常*必须*基于此类。

让我们引发一些示例异常，并使用其 `__class__` 属性的 `__bases__` 属性来探究它们继承自哪些类。在代码清单 10-3 中，我们引发了一系列异常，并通过将它们存储在一个数组中来处理它们。然后我们递归地查看它们的超类，直到到达没有超类的 `object` 类。运行此清单中的代码并检查输出。

**代码清单 10-3.** 引发并处理不同异常，探究其类层次结构

```python
store = []
```