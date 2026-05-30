# 稳定的顺序

`unique_values = list(dict.fromkeys(sorted_numbers))`

`return np.array(unique_values)`

**示例 3 的解决方案 2：未排序/任意数字**

之前移除已排序数字中重复项的任务，使用 Python 内置功能很容易解决。

但对于非排序数据，假设必须保持原始顺序，又该如何处理呢？具体来说，右侧显示的结果应由左侧的值序列得出。

`[1, 4, 4, 2, 2, 3, 4, 3, 4] => [1, 4, 2, 3]`

## 第 6 章 数组

有趣的是，在这种情况下，使用集合作为结果数据结构是没有意义的，因为它会打乱原始顺序。如果你思考片刻，询问一位有经验的同事，或者翻阅一本好书，你可能会发现可以使用一个集合作为辅助数据结构来存储已经出现过的数字。而结果则使用列表来存储。这种变体（组合）同样适用于已排序的数据。

```python
def remove_duplicates_stable(numbers):
    return np.array(collect_unique_values_stable(numbers))

def collect_unique_values_stable(numbers):
    result = []
    unique_values = set()
    for value in numbers:
        if value not in unique_values:
            unique_values.add(value)
            result.append(value)
    return result
```

这个例子说明了编写自包含且遵循 SRP（单一职责原则）的小功能模块的优势。更重要的是：保持公共方法易于理解，并将细节移至（最好是私有的）辅助方法，通常可以让你将后续的修改尽可能限制在局部范围内。顺便提一下，我在我的书 *Der Weg zum Java-Profi* [Ind20] 中详细讨论了 SRP。

自 Python 3.6 起的一个特性是，使用 `fromkeys()` 创建字典时，键的顺序与后续的迭代顺序一致，因此集合的编写可以更简短，如下所示：

```python
def collect_unique_values_stable_shorter(numbers):
    return list(dict.fromkeys(numbers))
```

**示例 3 的解决方案 3：就地操作**

再次给定这个已排序的数组

`sortedNumbers = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4]`

## 第 6 章 数组

需要移除所有重复项，但这次不允许创建新数组。这个实现稍微有点难度。算法如下：遍历数组，检查每个元素是否已经存在，以及是否是重复项。可以通过将当前元素与其前一个元素进行比较来执行此检查。这种简化之所以可行，是因为数组已排序；如果没有排序，解决起来会复杂得多。你从最前面的位置开始处理，并逐步进行。在此过程中，你将所有不重复的数字收集到数组的左侧。为了知道在数组中的读写位置，你分别使用名为 `read_pos` 和 `write_pos` 的位置指针。如果发现重复数字，读取指针继续移动，而写入指针则停留在原地。

```python
def remove_duplicates_inplace_first_try(sorted_numbers):
    prev_value = sorted_numbers[0]
    write_pos = 1
    read_pos = 1
    while read_pos < len(sorted_numbers):
        current_value = sorted_numbers[read_pos]
        if prev_value != current_value:
            sorted_numbers[write_pos] = current_value
            write_pos += 1
            prev_value = current_value
        read_pos += 1
```

让我们调用一次这个函数：

```python
>>> sorted_numbers = np.array([1, 2, 2, 3, 3, 3, 4, 4, 4, 4])
>>> remove_duplicates_inplace_first_try(sorted_numbers)
>>> print(sorted_numbers)
```

这个变体在功能上是正确的，但结果令人困惑：

`[1 2 3 4 3 3 4 4 4 4]`

## 第 6 章 数组

这是因为你在这里进行的是就地操作。没有提示如何区分结果，哪些位置的值是有效的，哪些位置是无效的、已被移除的值。

因此，建议做两件事：

1.  你应该返回有效范围的长度。
2.  你应该用特殊值删除后续位置，例如对于原始数字类型使用 `-1`，对于引用类型通常使用 `None`。这个值不能是值集的一部分。否则，混乱和不一致将不可避免。

以下修改解决了这两个问题，并且还使用了 `for` 循环，使一切变得更优雅、更简短：

```python
def remove_duplicates_inplace_improved(sorted_numbers):
    write_index = 1
    for i in range(1, len(sorted_numbers)):
        current_value = sorted_numbers[i]
        prev_value = sorted_numbers[write_index - 1]
        if prev_value != current_value:
            sorted_numbers[write_index] = current_value
            write_index += 1
```