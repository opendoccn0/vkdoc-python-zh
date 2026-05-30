# 递归下降

`return` `calc_sum_of_digits(remainder) + last_digit`

## 第 3 章 递归

为了对数字求和，你再次使用列表推导式，将每个数字转换为数值。然后使用内置函数`sum()`计算总和：

```python
def calc_sum_of_digits_shorter(value):
    return sum([int(ch) for ch in str(value)])
```

然而，这个任务的目的不在于简洁，而在于了解计算数字和的递归描述。

### 验证

为了测试，使用以下输入，这些输入显示了正确的操作：

```python
@pytest.mark.parametrize("number, expected", [(1234, 4), (1234567, 7)])
def test_count_digits(number, expected):
    assert count_digits(number) == expected

@pytest.mark.parametrize("number, expected", [(1234, 10), (1234567, 28)])
def test_calc_sum_of_digits(number, expected):
    assert calc_sum_of_digits(number) == expected
```

### 3.3.3 解决方案 3：最大公约数（★★✩✩✩）

#### 解决方案 3a：递归版最大公约数（★✩✩✩✩）

编写函数`gcd(a, b)`，计算最大公约数（GCD）。对于两个自然数`a`和`b`，GCD 可以用数学方式递归表示如下：

```
gcd(a, b) = a,                     if b = 0
            gcd(b, a % b),          if b ≠ 0
```

## 第 3 章 递归

### 示例

**输入 1** | **输入 2** | **结果**
--- | --- | ---

**算法**可以直接根据数学定义在 Python 中编写 GCD 的计算代码：

```python
def gcd(a, b):
```