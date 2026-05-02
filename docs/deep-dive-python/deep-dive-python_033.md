# 文件：pysnooper/pycompat.py
def timedelta_parse(s):
hours, minutes, seconds, microseconds = map(int, s.replace(".", ":").split(":"))
```

上面的代码使用 `map` 将包含 `timedelta` 值的字符串输入转换为小时、分钟、秒和微秒的整数。如果接收到的字符串输入为 `05:01:23.023`，则使用 `replace` 和 `split` 方法将其转换为 `[05, 01, 23, 03]`。然后，map 函数将 int() 应用到每个元素上，返回一个迭代器，逐个产生列表成员转换为 int 的结果。

`map` 还接受在上述两个参数之后任意数量的可迭代对象作为参数。在这种情况下，这些可迭代对象的成员作为函数参数逐个传递。

```
def multiply(x, y):
return x * y
list1 = [1, 2, 3, 4]
list2 = [10, 20, 30, 40]
