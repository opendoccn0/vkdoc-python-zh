# 将 ec 的超类赋给自身并向上追溯

```python
ec = ec.__bases__[0]

print(indent + ec.__name__)

indent = " " + indent
```

下载于 WoweBook.Com

## 第 10 章 ■ 异常

清单 10-3 中的脚本将返回如下所示的结果：

```
KeyError
+-LookupError
+-Exception
+-BaseException
+-object

ZeroDivisionError
+-ArithmeticError
+-Exception
+-BaseException
+-object

AttributeError
+-Exception
+-BaseException
+-object
```

在此，我们追溯了每个独立异常类的类层次结构，直至共同的根类 `BaseException`（以及 `object`）。所有内置异常类的完整层次结构是 Python 在线文档的一部分，网址为 http://docs.python.org/3.0/library/exceptions.html，但通常情况下，你并不需要这份详尽的类列表：要么你希望小心地捕获少量类，并对每个类进行不同处理；要么你想稳妥起见，使用一个非特定的 `except` 子句来捕获所有异常。

Python 中的所有异常类都必须属于这个层次结构中的某个位置。这包括你自己创建的任何自定义异常类，下一节将对此进行说明：新的异常类必须继承自某个现有类。我们将在后面的“处理复杂错误”一节中讨论这一层次结构的影响。

## 创建并引发异常对象

通常，当 Python 内部方法自身出现问题时，你可以依赖它们来引发异常。但为了充分利用异常，有时你需要在程序深处自行引发异常，以便程序更高级别能够更详细地了解刚刚出了什么问题，并知道如何处理。

为此，我们使用 `raise` 语句。该关键字后面可以跟一个异常类，例如 `TypeError`，或者该类的实例，例如 `TypeError('this is an error message')`。

它也可以在 `except` 子句内不带参数地调用，以重新引发当前正在处理的异常。以下是 `raise` 语句三种主要语法形式的示例：

```python
>>> raise KeyError
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError

>>> raise KeyError('foo')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: 'foo'

>>> try: {}['foo']
... except KeyError as e: raise
...
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: 'foo'
```

假设你正在考虑对某些事件发生的可能性下注。但你是个大忙人，所以想编写一个程序，该程序接收某一天的所有赌注，以及你愿意下注的最低可能性阈值，并计算出如果你下注所有赌注，你的预期总收益。你已经有了两段现有代码来跟踪事件发生的可能性：你可能正在控制一个复杂的科学实验，或者预测金融市场的走势。然而，一套代码使用百分比，另一套使用概率，现在你想将它们结合起来使用。

你可以重写其中一套现有代码，或者编写两个转换方法，在百分比和小数概率之间进行转换。但一般来说，百分比可以大于 100%，而小数概率不能大于 1。因此，如果你的组合程序试图将超过 100% 的百分比转换为概率，你可能希望收到一个警告。

清单 10-4 展示了一个脚本，它将你的两段代码整合在一起，并告诉你下注所有胜算较大的赌注后你能赢多少钱。将此脚本保存到名为 `expected_gains.py` 的文件中——稍后你需要编辑它——然后运行它。

### 清单 10-4. 在转换过程中引发异常，此时输入无法转换