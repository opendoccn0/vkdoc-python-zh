# 在进位前添加一个 1

```python
if carry == 1:
    result.insert(0, 1)
    return result
```

## 第 5 章 基本数据结构：列表、集合和字典

让我们快速看一下安全索引访问的实现，它将允许索引范围之外的访问映射到值 0。我使用了 Python 的两个比较运算符特性。

```python
def safe_get_at(values, pos):
    if 0 <= pos < len(values):
        return values[pos]
    return 0
```

在这个实现中，可以看出我的 Java 背景。

在 Python 中，更优雅的风格是像下面这样处理预期的索引异常：

```python
def safe_get_at(values, pos):
    try:
        return values[pos]
    except IndexError:
        return 0
```

### 验证

使用单元测试来验证该实现对于给定的数字序列是否产生期望的结果：

```python
@pytest.mark.parametrize("values1, values2, expected",
    [([1, 2, 3], [4, 5, 6], [5, 7, 9]),
     ([9, 2, 7], [1, 3, 5], [1, 0, 6, 2])])
def test_list_add_improved(values1, values2, expected):
    result = list_add_improved(values1, values2)
    assert result == expected
```

让我们也考虑一下两种实现中数字长度不等的特殊情况——只有第二种改进后的变体才能正确处理这种情况：

```python
>>> list_add([7,2,1], [1,2,7,0,0,0])
[8, 4, 8]
>>> list_add_improved([7, 2, 1], [1, 2, 7, 0, 0, 0])
[1, 2, 7, 7, 2, 1]
```

## 第 5 章 基本数据结构：列表、集合和字典

### 解决方案 11b：加法逆运算（★★★✩✩）

如果数字在列表中以相反的顺序存储，会发生什么变化？

**示例**

| 输入 1 | 输入 2 | 结果 |
| :--- | :--- | :--- |
| 123 = [3, 2, 1] | 456 = [6, 5, 4] | 579 = [9, 7, 5] |
| 927 = [7, 2, 9] | 135 = [5, 3, 1] | 1062 = [2, 6, 0, 1] |

### 算法

如果列表中数字的顺序与数字本身相反，事情就变得更简单了。你可以直接相加，并且处理位数不等的数字也更容易。同样，你使用函数 `safe_get_at()`。此外，在发生溢出时，只需按自然方向添加即可。

```python
def list_add_inverse(values1, values2):
    result = []
    carry = 0
    idx = 0
    while idx < len(values1) or idx < len(values2):
        value1 = safe_get_at(values1, idx)
        value2 = safe_get_at(values2, idx)
        sum = value1 + value2 + carry
        carry = 1 if sum >= 10 else 0
        result.append(sum % 10)
        idx += 1
```