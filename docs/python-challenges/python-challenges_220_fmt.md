# 递归下降

`return fib_rec(n - 1) + fib_rec(n - 2)`

那么如何添加记忆化呢？实际上，这并不太难。你需要一个辅助函数来调用实际的计算函数，最重要的是，需要一个数据结构来存储中间结果。在这种情况下，你使用一个字典，并将其传递给计算函数。

```python
def fibonacci_optimized(n):
    return fibonacci_memo(n, {})
```

在原始函数中，你用记忆化的操作包围实际的计算。对于每个计算步骤，你首先在字典中查找是否已经存在合适的结果，如果存在则返回它。否则，你像以前一样执行算法，只需稍作修改：将计算结果存储在一个变量中，以便最终能够将其适当地存入查找字典。

```python
def fibonacci_memo(n, lookup_map):
    if n <= 0:
        raise ValueError("n must be > 0")
```