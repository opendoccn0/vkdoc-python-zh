# 递归下降：在上半部分继续搜索

`upper_half = sorted_values[mid_pos + 1: len(sorted_values)]`

`return` `binary_search(upper_half, search_for)`

`return` `False`

要尝试运行，请执行以下代码：

```python
def main():
    sorted_values = [1, 2, 3, 4, 5, 7, 8, 9]
    print("给定: ", sorted_values)
    print("搜索 5:", binary_search(sorted_values, 5))
    print("搜索 6:", binary_search(sorted_values, 6))
```

第 9 章 搜索与排序

预期结果如下：

```
给定: [1, 2, 3, 4, 5, 7, 8, 9]
搜索 5: True
搜索 6: False
```

## 优化算法

所示解法并非最优，因为原始数据的一部分会被永久复制以进行进一步搜索。借助两个索引变量，整个过程可以完全避免可能耗时的复制操作。以下解法显然更可取：

```python
def binary_search_optimized(values, search_value):
    return binary_search_in_range(values, search_value, 0, len(values) - 1)

def binary_search_in_range(values, search_for, left, right):
    if right >= left:
        mid_idx = (left + right) // 2
        if search_for == values[mid_idx]:
            return True
```