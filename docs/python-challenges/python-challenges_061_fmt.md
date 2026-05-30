# 递归下降

`return` values[pos] + `sum_helper`(values, pos + 1)

## 第 3 章 递归

### 替代算法

或者，也可以让位置计数器从 `length - 1` 运行到 0，这样递归就反转为以下形式：

`sum*( *values*(0 ... *n*)) = *sum*( *values*(0 ... *n* − 1)) + *values*[ *n*]`

这可以通过函数 `sum_tail(values)` 和 `sum_tail_helper(values, pos)` 实现如下：

```python
def sum_tail(values):
    return sum_tail_helper(values, len(values) - 1)

def sum_tail_helper(values, pos):
```