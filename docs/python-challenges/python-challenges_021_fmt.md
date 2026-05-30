# 注意顺序不同，这样你就不必定义两次

```python
@pytest.mark.parametrize("expected, roman_number",
                         arabic_to_roman_number_map())
def test_from_roman_number(roman_number, expected):
    assert from_roman_number(roman_number) == expected
```

现在让我们看看如何测试反向转换。这里你已经受益于之前定义的函数 `arabic_to_roman_number_map()` 来提供测试结果。

## 第 2 章 数学问题

```python
@pytest.mark.parametrize("roman_number, expected",
                         arabic_to_roman_number_map())
def test_to_roman_number(roman_number, expected):
    assert to_roman_number(roman_number) == expected
```

如果不将值提取到元组列表中，就会导致规格说明的重复。只有在指定 `expected` 和 `roman_number` 时需要稍微小心，因为这是一个双向映射。

### 在 CSV 文件中提供数据

为了避免重复，你也可以从文件中读取值。借助 `csv` 模块，从 CSV 文件读取的实现如下：

```python
def arabic_to_roman_number_map():
    result = []
    with open('arabicroman2.csv', 'rt') as file:
        data = csv.reader(file)
        skip_first = True
        for row in data:
            if not skip_first:
                result.append((int(row[0].strip()), row[1].strip()))
            skip_first = False
    return result
```

假设内容具有正确的结构，如下所示。此外，CSV 文件看起来像这样：

```
arabic,roman
1, I
2, II
3, III
4, IV
5, V
7, VII
...
```

## 第 2 章 数学问题

### 2.3.8 解法 8：组合数学（★★✩✩✩）

#### 解法 8a：计算 `a^2 + b^2 = c^2`

计算所有满足以下公式的 `a`、`b` 和 `c` 值（每个值从 1 开始且小于 100）的组合：

`a` `b` `c`

**算法** 暴力解法使用三个嵌套循环，然后检查上述公式是否成立。