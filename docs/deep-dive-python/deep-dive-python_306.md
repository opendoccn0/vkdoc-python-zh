# 文件：cloudnetpy/instruments/vaisala.py
def split_string(string: str, indices: list) -> list:
"""在索引之间分割字符串。
注意
可以跳过字符串开头和结尾的字符，但不能跳过中间的字符。
示例
>>> s = 'abcde'
>>> indices = [1, 2, 4]
>>> split_string(s, indices)
['b', 'cd']
"""
return [string[n:m] for n, m in itertools.pairwise(indices)]
```

在上面的 `split_string` 函数中，如果字符串参数是 `'abcde'` 且索引参数是 `[1, 2, 4]`，`itertools.pairwise(indices)` 将产生对 `(1, 2)` 和 `(2, 4)`。然后字符串在这些索引对之间被切片，产生子字符串 `'b'` 和 `'cd'`。

## starmap

`starmap` 将函数应用于从可迭代对象中的元组解包的参数。它与内置的 `map` 函数有些类似。`map` 函数适用于接受单个参数的函数，而 `starmap` 将函数应用于可迭代对象中的元组解包的参数。

例如，`list(starmap(math.pow, [(2, 3), (3, 2), (10, 3)]))` 将产生输出 `[8.0, 9.0, 1000.0]`。

以下代码片段说明了 `starmap` 的用法：

```
