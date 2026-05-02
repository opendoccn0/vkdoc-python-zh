# 计算前导空格并将它们添加到弃用警告中，以便文档字符串正确解析
leading_spaces = " " * sum(
1 for _ in itertools.takewhile(str.isspace, rest[0] if rest else [])
)
lines = [f"::: {{.callout-{kind}}}", f"## {msg}", ":::"]
admonition_doc = textwrap.indent("\n".join(lines), leading_spaces)
if body:
rest = [indent(body, spaces=len(leading_spaces) + 4), *rest]
docstr = "\n\n".join([preamble, admonition_doc, *rest])
...
return docstr
```

在这种情况下，可调用谓词是 `str.isspace`，它检查字符串是否只包含空白。可迭代对象是 `rest[0] if rest else []`，如果存在，则是其余文档字符串的第一段，否则是一个空列表。`itertools.takewhile(str.isspace, rest[0] if rest else [])` 将返回一个迭代器，它产生其余文档字符串第一段的起始空白。

`sum(1 for _ in ...)` 部分然后计算此迭代器中的元素数量，即起始空白的数量。这个计数用于创建一个空格字符串（`" " * count`），该字符串用于缩进文档字符串中的警告，以便它与其余文档字符串正确对齐。



## tee

`itertools.tee` 将单个可迭代对象拆分为多个独立的迭代器。它通常在我们需要多次遍历同一个可迭代对象而不重新评估它时使用。

它的签名如下：

```
itertools.tee(iterable, n=2)
```

`n` 是从可迭代对象生成的独立迭代器的数量。

例如，`a, b = tee([1, 2, 3]); list(a), list(b)` 在控制台中将返回 `([1, 2, 3], [1, 2, 3])`。

以下是从 *oppia* 库中 `tee` 使用的示例：

```
