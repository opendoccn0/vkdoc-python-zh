# 递归下降

`return count_digits(value // 10) + 1`

**注意：方法开头的健全性检查**

为了确保程序的稳定性，检查参数的有效性通常是个好主意。这可以通过简单的 `if` 语句来实现，就像你之前多次做过的那样。

然而，在 Python 中，借助装饰器可以更优雅地实现这一点，我在附录 B 中简要介绍了它们。

**Python 快捷方式** 当然，有各种不同的变体可以非递归地、以更高性能的方式解决此任务。使用列表推导式，每个数字都被转换为 1。然后使用内置的 `sum()` 函数将它们求和。然而，这往往是一个花哨的、人为的解决方案。将数字转换为字符串，然后调用内置函数 `len()` 来计算位数，这种方式更清晰、更易于理解：

第 3 章 递归

```python
def count_digits_shorter(value):
    return sum([1 for _ in str(value)])

def count_digits_tricky(value):
    return len(str(value))
```

**解决方案 2b：数字和（★★✩✩✩）**

递归计算一个数字的各位数字之和。为此，请编写递归函数 `calc_sum_of_digits(value)`。

**算法** 基于第一个子任务的解决方案，你只需对数字的返回值以及加法和自我调用进行如下变化：

```python
def calc_sum_of_digits(value):
    if value < 0:
        raise ValueError("value must be >= 0")
```