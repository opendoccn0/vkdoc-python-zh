# 递归下降：2) + 3) 从左侧/右侧检查

`__all_palindrome_parts_rec_optimized(input, left + 1, right, results)`

`__all_palindrome_parts_rec_optimized(input, left, right - 1, results)`

这可以使其更具可读性，但由于创建了子串，性能会（略微）变差：

```python
def all_palindrome_parts_rec_optimized_v3(input):
    results = set()
    __all_palindrome_parts_rec_optimized_v3(input, results)
    return results
```

## 第 7 章 高级递归

```python
def __all_palindrome_parts_rec_optimized_v3(input, results):
```