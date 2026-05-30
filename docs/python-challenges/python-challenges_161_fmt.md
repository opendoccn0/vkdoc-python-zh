# 删除不再需要的位置

```python
for i in range(write_index, len(sorted_numbers)):
    sorted_numbers[i] = -1
return write_index
```

调用此函数会返回有效范围的长度（此外，在修改后的数组中最后一个有效索引之后，所有值都被设置为 -1）。让我们通过运行以下几行代码来验证这一点：

```python
>>> sorted_numbers = np.array([1, 2, 2, 3, 3, 3, 4, 4, 4, 4])
>>> pos = remove_duplicates_inplace_improved(sorted_numbers)
>>> print("pos:", pos, " / values:", sorted_numbers)
pos: 4 / values: [ 1 2 3 4 -1 -1 -1 -1 -1 -1]
```

## 阶段性结论

这个例子说明了几个问题。首先，原地操作（即不创建新数组，直接在原数组内操作）通常更为复杂。其次，为了处理数组中仍保留值但不再属于结果的情况，你可以返回一个计数器，或者用一个中性的特殊值擦除这些值。然而，使用展示的创建新数组的变体通常更易于理解，因此更推荐使用。

## 面试技巧：看待问题的不同方式

尽管这个任务最初听起来很简单，但它确实蕴含了采用不同方法和解决策略的可能性。在去除重复项时，你也可以考虑用*无条目*来替换元素——对于对象引用，使用值 `None`：

```python
["Tim", "Tim", "Jim", "Tom", "Jim", "Tom"]
=>
["Tim", None, "Jim", "Tom", None, None]
```

对于未排序的数组，还可以保留值按其首次出现的顺序：

```python
[1, 2, 2, 4, 4, 3, 3, 3, 2, 2, 3, 1] => [1, 2, 4, 3]
```

或者，也可以每次只移除连续的重复项：

```python
[1, 2, 2, 4, 4, 3, 3, 3, 2, 2, 3, 1] => [1, 2, 4, 3, 2, 3, 1]
```

如你所见，即使是看似简单的任务，也有更多需要考虑的地方。这就是为什么需求工程和正确覆盖需求是一个真正的挑战。

## 示例 4：按一个或多个位置旋转

让我们来看另一个问题，即按 *n* 个位置向左或向右旋转数组，其中元素将分别循环移位到开头或结尾，如下图所示，中间的数组是起始点：275

向右旋转一个元素的算法很简单：记住最后一个元素，然后反复将旋转方向上前一个位置的元素复制到后一个位置。最后，将缓存的最后一个元素插入到最前面的位置。

请注意，以下两个函数是原地操作（在传入的数组上操作），因此它们不返回值：

```python
def rotate_right(values):
    if len(values) < 2:
        return
    end_pos = len(values) - 1
    temp = values[end_pos]
    for i in range(end_pos, 0, -1):
        values[i] = values[i - 1]
    values[0] = temp
```

向左旋转的操作类似：

```python
def rotate_left(values):
    if len(values) < 2:
        return
    end_pos = len(values) - 1
    temp = values[0]
    for i in range(end_pos):
        values[i] = values[i + 1]
    values[end_pos] = temp
```

让我们在 Python 命令行中尝试一下：

```python
>>> numbers = np.array([1, 2, 3, 4])
>>> rotate_right(numbers)
>>> numbers
array([4, 1, 2, 3])
>>> numbers = np.array([1, 2, 3, 4])
>>> rotate_left(numbers)
>>> print(numbers)
[2 3 4 1]
```

如果你对不同的控制台输出感到疑惑，需要注意的是，使用 `__repr__()` 和 `__str__()` 格式化输出是有区别的。在第一种情况下，你会得到类型信息，然后值以逗号分隔的形式输出。在第二种情况下，输出与列表的标准输出相同。

### 按 *n* 个位置旋转（简单版）

一个明显的扩展是按一定数量的位置旋转。这可以通过暴力方式解决，即调用刚刚开发的功能 *n* 次：

```python
def rotate_right_by_n_simple(values, n):
    for i in range(n):
        rotate_right(values)
```

这个解决方案原则上是可以接受的，尽管由于频繁的复制操作，性能不高。如何能更高效呢？

### 提示：针对大 *n* 值的优化

还有一个小的特性需要考虑。也就是说，如果 *n* 大于数组的长度，你不必一直旋转；你可以通过使用取模运算 `i < n % len(values)` 将其限制在实际需要的范围内。

### 按 *n* 个位置旋转（巧妙版）

或者，想象一下将 *n* 个位置添加到原始数组中。这是通过使用一个独立的缓冲区来实现的，该缓冲区缓存最后 *n* 个元素。它在函数 `fill_temp_with_last_n()` 中实现。

这个函数首先创建一个大小合适的数组，并将最后 *n* 个值放入其中。然后，你像之前一样复制值，但偏移量为 *n*。最后，你只需要使用 `copy_temp_buffer_to_start()` 将值从缓冲区复制回来。

```python
def rotate_right_by_n(values, n):
    adjusted_n = n % len(values)
    temp_buffer = fill_temp_with_last_n(values, adjusted_n)
```