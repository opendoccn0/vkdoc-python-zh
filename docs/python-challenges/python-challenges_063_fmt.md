# 递归下降

`return sum_tail_helper`(values, pos - 1) + values[pos]

**Python 快捷方式** 当然，通过调用内置功能 `sum()` 可以更直接地实现整个功能。然而，此作业旨在让你了解求和计算的递归描述。

`result = sum(values)`

同样，也可以使用 `functools` 模块中的 `reduce()` 函数——但这可读性较差，不易理解：

```python
import functools

def sum_lambda(values):
    return functools.reduce(lambda x, y: x + y, values)
```

## 验证

以下输入展示了正确的操作：

```python
@pytest.mark.parametrize("values, expected",
    [([1], 1), ( [1, 2, 3], 6), ([1, 2, 3, -7], -1)])
def test_sum_rec(values, expected):
    assert sum_rec(values) == expected
```

第 3 章 递归

```python
@pytest.mark.parametrize("values, expected",
    [([1], 1), ( [1, 2, 3], 6), ([1, 2, 3, -7], -1)])
def test_sum_tail(values, expected):
    assert sum_tail(values) == expected
```

```python
@pytest.mark.parametrize("values, expected",
    [([1], 1), ( [1, 2, 3], 6), ([1, 2, 3, -7], -1)])
def test_sum_lambda(values, expected):
    assert sum_lambda(values) == expected
```

## 3.3.6 解法 6：列表最小值（★★✩✩✩）

编写函数 `min_rec(values)`，使用递归查找传入列表中的最小值。对于空列表，应返回 `sys.maxsize` 的值。在实现中，不允许调用内置功能 `min()`。

### 示例

**输入**

**结果**

`[7, 2, 1, 9, 7, 1]`

`[11, 2, 33, 44, 55, 6, 7]`

`[1, 2, 3, -7]`

**算法** 从第一个元素开始检查列表，并与初始最小值（设为 `sys.maxsize`）进行比较。如果当前元素更小，则将其设为新的最小值。重复此检查，每次将列表缩短一个位置，直到位置到达列表末尾。

```python
def min_rec(values):
    return min_helper(values, 0, sys.maxsize)

def min_helper(values, pos, min_value):
```