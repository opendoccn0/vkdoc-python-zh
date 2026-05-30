# 递归下降

`return is_palindrome_recursive_in_range(values, left + 1, right - 1)`

`return False`

也许你会疑惑为什么我不把过程写得更紧凑，甚至使用更少的 `return` 语句。我在呈现算法时主要关注的是可理解性。多个 `return` 语句只有在函数非常长且令人困惑时才会成为问题。

## 提示：用于简化递归的辅助函数

在数组、列表或字符串中使用位置指针的想法是递归解决方案中常用的工具，用于优化和避免（例如）数组复制。为了防止整个过程对调用者来说变得不便，一个好的做法是让一个高层函数调用一个具有额外参数的辅助函数。这允许你在递归下降中包含某些信息。在这个例子中，这些信息是左右边界，从而可以消除可能代价高昂的复制。许多后续示例将利用这个通用思路。

## 第 3 章 递归

### 示例 1：回文——迭代变体

尽管算法的递归定义有时相当优雅，但递归下降会产生自调用。这可能会产生相当大的开销。方便的是，任何递归算法都可以转换为迭代算法。让我们看看回文计算的这个转换。对于迭代转换，你使用两个位置指针——而不是递归下降，你使用一个 `while` 循环。当所有元素都已检查完毕或在此之前检测到不匹配时，循环终止。

```python
def is_palindrome_iterative(values):
    left = 0
    right = len(values) - 1
    same_value = True
    while left < right and same_value:
        same_value = values[left] == values[right]
        left += 1
        right -= 1
    return same_value
```

再次提一下关于紧凑性的说明：这个函数可以写成如下形式，省略辅助变量：

```python
def is_palindrome_iterative_compact(values):
    left = 0
    right = len(values) - 1
    while left < right and values[left] == values[right]:
        left += 1
        right -= 1
```