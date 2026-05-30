# 引发的异常

`divide_by_complex(2,None)`

```
except Exception as e:
    print("RAISING: exception {0} not handled; «
    rising up".format(e.__class__.__name__))
```

```
TRYING : beginning division of 2 / 1
SUCCESS: result is 2
FINALLY: cleaning up
TRYING : beginning division of 2 / 0
HANDLED: division by zero!
FINALLY: cleaning up
TRYING : beginning division of 2 / None
FINALLY: cleaning up
RAISING: exception TypeError not handled; rising up
```

以下是对完整 `try` 语句行为的总结，大致用通俗易懂的英语描述：

1.  *尝试*执行一些有潜在危险的代码。

2.  如果引发了异常，则查找匹配的 `except` 子句，匹配依据为：

    a. 异常的类

    b. 异常的某个超类

3.  如果没有引发异常，则执行 `else` 子句中的代码。

4.  *最后*，始终执行清理代码。

5.  *如果没有 `except` 子句处理该异常，则将其在程序中进一步向上抛出，直到它被处理或到达用户层面。*

第五步是 Python 处理未捕获异常的核心行为，无论是否在 `try` 子句内部：这就是为什么它被设为斜体。它对应于清单 10-12 输出的最后一行。

通过这四个子句——`try`、`except`、`else` 和 `finally`——再加上未捕获异常在程序中向上传播的概念，Python 的异常处理提供了复杂、灵活且极其有用的流程控制方法。除了处理错误之外，`try` 语句也类似于标准的 `if...else` 流程控制。这意味着你可以像使用其他任何流程控制方法一样自信地使用 Python 的异常处理：事实上，我们强烈鼓励你这样做，原因将在本章末尾讨论。

## 如果其他方法都失败，则使用回溯

正如你已经看到的，未捕获的异常在到达你或其他用户时，会生成一份报告。

这份报告被称为**回溯**，它提供了文件和文件内位置的详细信息，说明异常——即使已被部分处理——在某种程度上导致程序停止的位置。

回顾本章的第一个代码示例，即在交互式提示符下进行简单的除零操作。这是一个单阶段回溯。它首先声明自己是一个回溯，然后给出 `<stdin>`（即你的输入，或标准输入）第 1 行的位置。它还指定了引发异常的方法：在本例中，它是在任何方法之外引发的，因此被认为是在 `<module>` 中引发的。目前，请将其视为不在任何方法内部的一个特殊指示符。

让我们生成一个更复杂的回溯。将清单 10-13 中的代码保存到一个名为 `traceback.py` 的文件中，然后运行它。

**清单 10-13.** 演示复杂的回溯

```
def f1(): f2()

def f2(): f3()

def f3(): foo
```