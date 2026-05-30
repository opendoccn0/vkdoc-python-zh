# 递归下降

`return is_palindrome_rec_in_range(input, left + 1, right - 1)`

`return False`

尽管该算法相当易于理解，但所有循环和索引访问使其看起来相当笨拙。事实上，存在一个更精巧的解决方案。

## 优化算法

与其费力地尝试所有缩短的子串，不如通过递归地为缩短的部分调用你的函数来做得更好：

```python
def all_palindrome_parts_rec_optimized(input):
    results = set()
    __all_palindrome_parts_rec_optimized(input, 0, len(input) - 1, results)
    return results

def __all_palindrome_parts_rec_optimized(input, left, right, results):
```