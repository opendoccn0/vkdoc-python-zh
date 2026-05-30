# 在进位前添加一个 1

```python
if carry == 1:
    result.insert(0, 1)
    return result
```

另一种实现方式是使用迭代器，这里不是使用`iter()`的正向变体，而是使用`reversed()`的反向变体。然而，这种实现方式与之前一样，在处理不同长度的输入数据时会遇到相同的问题。

```python
def list_add_with_iter(values1, values2):
    result = []
    carry = 0
    backiterator1 = reversed(values1)
    backiterator2 = reversed(values2)
    while True:
        try:
            value1 = next(backiterator1)
            value2 = next(backiterator2)
            sum = value1 + value2 + carry
            result.insert(0, sum % 10)
            carry = 1 if sum >= 10 else 0
        except StopIteration:
            break
```