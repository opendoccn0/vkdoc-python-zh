# 不再需要更多数字

**中断**

`i += 1`

用于检查和交换元素的辅助函数已在之前的章节或小节中实现。此处再次展示它们，以便在 Python 命令行中更轻松地尝试示例：

```python
def is_even(n):
    return n % 2 == 0

def is_odd(n):
    return n % 2 != 0

def swap(values, first, second):
    tmp = values[first]
    values[first] = values[second]
    values[second] = tmp
```

**注意：奇数在前、偶数在后的变体**

一种变体是将所有奇数排列在偶数之前。因此，可以编写函数`order_odd_before_even(numbers)`，其中奇数和偶数内部的顺序同样不重要。

该算法与所示算法相同，仅在一个反转测试中存在微小差异。此修改非常简单，因此此处不再展示该函数。

**优化算法：改进运行时间**

你意识到你的检查具有二次运行时间，此处为`O(n · m)`，因为你应当力求在最佳情况下将算法的运行时间降低到`O(1)`，最好是`O(n)`或至少`O(n · log(n))`，理想情况下不降低可读性，因此使用了嵌套循环。对于纯计算和可理解性而言，这并非那么严重。关于 O 表示法的介绍，请参阅附录 C。

第 6 章 数组

在这种情况下，将运行时间降低到`O(n)`实际上相当直接。与许多其他问题的解决方案一样，这里使用了两个位置标记，即`next_even`和`next_odd`。开始时，假设第一个元素是偶数，最后一个元素是奇数。

现在检查前面的数字是否真的是偶数，并将位置标记向右移动。如果遇到第一个奇数，则将其与最后一个元素交换。

即使最后一个元素是奇数，它也会在下一步中被再次交换。

与之前的解决方案相比，此解决方案不保留偶数的顺序；它还可能更大程度地打乱奇数的顺序。

```python
def order_even_before_odd_optimized(numbers):
    next_even = 0
    next_odd = len(numbers) - 1
    while next_even < next_odd:
        current_value = numbers[next_even]
        if is_even(current_value):
            next_even += 1
        else:
            swap(numbers, next_even, next_odd)
            next_odd -= 1
```

让我们看看以下未排序数字 (2, 4, 3, 6, 1) 的算法。

这里`e`和`o`分别代表`next_even`和`next_odd`的位置指针。

```
2 4 3 6 1
^ ^
e o
^ ^
e o
^ ^
e o
--------- 交换
1 6 3
^ ^
e o
--------- 交换
6 1 3
^
eo
```

最后，让我们看看对于已排序的数字会发生什么。以 1, 2, 3, 4 为例。

```
1 2 3 4
^ ^
e o
-------- 交换
4 2 3 1
^ ^
E o
^ ^
e o
^
eo
```

**优化算法：减少复制**

之前的优化可以更进一步。你可以从两侧跳过值，只要它们前面是偶数、后面是奇数，而不是仅仅从左侧跳过偶数直到遇到奇数。这需要两个额外的`while`循环。然而，你仍然保持了`O(n)`的运行时间，因为你遍历的是相同的元素，并且不会多次执行步骤（这一见解需要一些经验）。

以下实现应用了上述内容，并且仅在不可避免时才交换元素：

```python
def order_even_before_odd_optimized_v2(numbers):
    left = 0
    right = len(numbers) - 1
    while left < right:
```