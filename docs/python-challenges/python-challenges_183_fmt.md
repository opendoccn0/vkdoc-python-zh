# 递归下降

`return is_palindrome_rec_in_range(values, left + 1, right - 1)`

`return False`

## 第 6 章 数组

**优化后的算法** 基于递归解法，可以毫不费力地将回文检查转换为迭代版本：

```python
def is_palindrome_iterative(values):
    left = 0
    right = len(values) - 1
    same_value = True
    while left <= right and same_value:
```