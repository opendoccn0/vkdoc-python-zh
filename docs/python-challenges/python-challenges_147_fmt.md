# 闭合三角形

`side3.append(values[0])`

**算法：针对边长为三的三角形** 基于之前收集的知识，你开始实现对边长为三的三角形这一特殊情况的检查。因此，你首先确定各边，然后构建并比较各边所包含数字的部分和：

```python
def is_magic6(values):
    values_with_loop = list(values)
    values_with_loop.append(values[0]) # 闭合三角形

    side1 = values_with_loop[0:3]
    side2 = values_with_loop[2:5]
    side3 = values_with_loop[4:7]

    return compare_sum_of_sides(side1, side2, side3)
```

第 5 章 基本数据结构：列表、集合和字典 你将各边数值的求和以及比较提取到以下函数中：

```python
def compare_sum_of_sides(side1, side2, side3):
    sum1 = sum(side1)
    sum2 = sum(side2)
    sum3 = sum(side3)
    return sum1 == sum2 and sum2 == sum3
```

**中间检查** 在继续泛化之前，你现在至少应该用一些值来检查实现：

```python
>>> is_magic6([1, 5, 3, 4, 2, 6])
True
>>> is_magic6([1, 2, 3, 4, 5, 6])
False
```

**算法，通用变体** 利用从具体示例中获得的知识，可以创建一个通用变体。其差异在于计算三角形各边的索引。此外，你在函数开头添加了一个健全性检查。这可以防止你处理可能无效的数据组合。

```python
def is_magic_triangle(values):
    if len(values) % 3 != 0:
        raise ValueError("Not a triangle!", len(values), "must be a factor of 3")

    side_length = 1 + len(values) // 3
    values_with_loop = list(values)
```