# 当我们比较一个发布版本时，我们希望将其与所有尾部零进行比较。因此，我们将列表反转，删除所有现在成为前导零的零，直到我们遇到非零的元素，然后取其余的，将其重新反转回正确的顺序，并将其转换为元组，用作排序键。
release = tuple(
reversed(
list(
itertools.dropwhile(
lambda x: x == 0,
reversed(release),
)
)
)
)
...
```

在代码中，`itertools.dropwhile` 用于从反转的发布版本号列表中删除前导零。lambda 函数 `lambda x: x == 0` 是检查元素是否为零的谓词。`itertools.dropwhile` 函数在反转列表中删除元素，直到它们为零。一旦遇到非零元素，它就停止删除，并返回其后的所有元素。然后列表被反转回正确的顺序，并转换为元组以获取正确的版本号进行比较。

## filterfalse

`filterfalse` 函数是内置的 `filter` 函数的逆函数。类似于 `dropwhile`，它接受两个参数，一个 `predicate` 和一个 `iterable`。它返回满足指定 `predicate` 为假的可迭代对象中的元素。这对于排除满足特定条件的元素非常有用。

以下是从 CPython 中的片段展示了 `filterfalse` 的用法示例：

```
