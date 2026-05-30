# 将 inbox 转移到 outbox

```python
while not self._inbox.is_empty():
    self._outbox.push(self._inbox.pop())
```

## 验证

要测试你基于栈的队列实现，请执行 `main()` 函数并查看输出是否符合预期。

## 5.4 本章小结：你学到了什么

本章加深了你对列表、集合和字典等基本数据结构的理解。这些知识在商业应用中至关重要。这些结构不仅单独使用，而且组合使用（例如从列表中删除重复项）对于解决许多任务都非常有用。此外，例如幻方练习，还训练了抽象思维。一个小亮点是编程实现 Excel 的自动补全功能。令人惊讶的是，这竟然能实现如此优雅的代码。

最后，你开发了一些合并列表的功能。这是归并排序的一个基本组成部分。

# 第 6 章 数组

数组是一种数据结构，它将相同数据类型的值存储在连续的内存区域中。因此，数组比列表更节省内存，性能也更好，但在 Python 中并不原生支持。不过，它们由 `array` 和 `numpy` 模块提供支持。接下来，你将学习如何借助这些模块处理数据，并通过练习加深理解。

## 6.1 引言

虽然数组是许多其他编程语言中的基本构建块，但在 Python 中它们仅作为扩展存在，例如在 `array` 和 `numpy` 模块中。由于前者只有一维数组且语法晦涩，例如：

```python
>>> import array
>>> ints = array.array('i', [2, 4, 6, 8])
>>> ints
array('i', [2, 4, 6, 8])
```

因此，以下描述选择使用 `numpy`，其数组实现更优雅，使用起来也更方便。特别是，可以很容易地从列表创建数组，甚至是多维数组：

```python
import numpy as np
numbers = np.array([1, 2, 3, 4, 5, 6, 7])
primes = np.array([2, 3, 5, 7, 11, 13, 17])
```

> 1 请记住使用 `pip` 工具安装 `numpy`：`pip install numpy`（在 Mac 上，请使用 `pip3` 而不是 `pip`）。

© Michael Inden 2022

M. Inden, *Python Challenges*, [`doi.org/10.1007/978-1-4842-7398-2_6`](https://doi.org/10.1007/978-1-4842-7398-2_6)

```python
twodim = np.array([["A1", "A2"],
                   ["B1", "B2"],
                   ["C1", "C2"]])
```

`NumPy` 几乎感觉像是一种内置数据类型，因为许多操作如切片、索引访问或标准函数 `len()` 都是可行的。稍后我们将探讨多维数组需要注意的事项。

由于数组是以独立模块的形式提供的，因此需要导入。但是，与许多其他语言中的内置数据类型不同，数组不仅仅是简单的数据容器，它们在功能上比例如 Java 或 C++ 中的数组要强大得多。

`NumPy` 提供了各种数学功能。稍后我将更详细地介绍 `NumPy` 的特性。在本引言中，我们将首先研究一维和多维数组，并建立对数组的基本理解。

### 6.1.1 一维数组

作为使用数组处理数据的入门，并积累可能的面试问题知识，让我们看一些例子。

#### 文本输出

数组提供了吸引人的文本输出，这对于理解接下来的示例（尤其是二维示例）非常有帮助。

```python
>>> grades = np.array(["A1", "A2", "B1", "B2", "C1", "C2"])
>>> grades
array(['A1', 'A2', 'B1', 'B2', 'C1', 'C2'], dtype='<U2')
```

#### 示例 1：交换元素

一个常见的功能是交换两个位置的元素。这可以通过提供一个 `swap(values, first, second)` 函数以简单且可读的方式实现，如下所示：

```python
def swap(values, first, second):
    value1 = values[first]
    value2 = values[second]
    values[first] = value2
    values[second] = value1
```

当然，你也可以只用三个赋值语句和一个临时变量来解决。不过，我认为之前的版本更容易理解一些。

```python
def swap(values, first, second):
    tmp = values[first]
    values[first] = values[second]
    values[second] = tmp
```

在 Python 中，还有以下基于元组赋值的变体：

```python
def swap_with_tuple(values, first, second):
    values[second], values[first] = values[first], values[second]
```

> **提示：优先考虑可读性和可理解性**
>
> 请记住，可读性和可理解性是正确性和可维护性的关键。此外，这通常也有助于可测试性。
>
> 虽然这里使用辅助变量来节省一次赋值非常巧妙，但在其他用例中，肯定有更复杂但可追踪的低级优化。它们通常更难阅读且不易理解。

#### 示例 2：数组的基本功能

现在让我们编写函数 `find(values, search_for)`，在一维数组或列表中搜索一个值，并返回其位置，如果*未找到*则返回 -1：

```python
def find(values, search_for):
    for i, current_value in enumerate(values):
        if current_value == search_for:
            return i
    return -1
```

这可以作为一个典型的搜索问题，使用 `while` 循环来解决，其条件在循环末尾以注释形式给出：

```python
def find(values, search_for):
    pos = 0
    while pos < len(values) and not values[pos] == search_for:
        pos += 1
```