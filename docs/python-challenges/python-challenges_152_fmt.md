# 考虑进位

```python
if carry == 1:
    result.insert(0, 1)
return result
```

## 第 5 章 基本数据结构：列表、集合和字典 提示：使用 `zip()` 的替代方案？

你或许会想到用 `zip()` 将两个值序列组合起来，然后反向遍历它们。但是，你仍然需要用 `list()` 进行包装，因为 `zip()` 是不可逆的。然而，这个变体也会失败，因为 `zip()` 会将组合限制为所传递序列的最小长度。因此，你仍然无法对不同长度的数字序列进行加法运算。

### 改进的算法

如果你想提供一个普遍有效的加法，你必须再次从末尾开始逐位相加。然而，当长度不相等时，到某个时刻就无法再访问某些数位了，因为一个数字的位数比另一个少。辅助函数 `safe_get_at()` 有助于处理可能失败的访问，并在这种情况下提供默认值 0。

```python
def list_add_improved(values1, values2):
    result = []
    carry = 0
    idx1 = len(values1) - 1
    idx2 = len(values2) - 1
    while idx1 >= 0 or idx2 >= 0:
        value1 = safe_get_at(values1, idx1)
        value2 = safe_get_at(values2, idx2)
        sum = value1 + value2 + carry
        result.insert(0, sum % 10)
        carry = 1 if sum >= 10 else 0
        idx1 -= 1
        idx2 -= 1
```