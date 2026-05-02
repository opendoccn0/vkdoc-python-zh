# 文件：src/twisted/web/static.py
class DirectoryLister(resource.Resource):
...
def _buildTableContent(self, elements):
"""
使用 C{self.linePattern} 构建表格内容，并给元素分配奇数和偶数类。
"""
tableContent = []
rowClasses = itertools.cycle(["odd", "even"])
for element, rowClass in zip(elements, rowClasses):
element["class"] = rowClass
tableContent.append(self.linePattern % element)
return tableContent
def render(self, request):
"""
渲染 C{self.path} 的内容列表。
"""
request.setHeader(b"content-type", b"text/html; charset=utf-8")
...
dirs, files = self._getFilesAndDirectories(directory)
tableContent = "".join(self._buildTableContent(dirs + files))
...
done = self.template % {"header": header, "tableContent": tableContent}
done = done.encode("utf8")
return done
```

在代码中，`cycle()` 函数被赋予一个包含两个元素的可迭代对象 `["odd", "even"]`。它将返回一个迭代器，无限地产生“odd”、“even”、“odd”、“even”等。这用于使用交替类样式化表格的行。然后使用 `zip()` 函数将 `elements` 中的每个元素与 `rowClasses` 中的一个类配对。这将导致每个元素交替出现“odd”和“even”类。

## repeat

`itertools.repeat()` 函数用于创建每次访问时都产生相同值的迭代器。它接受两个参数：

1.  需要重复的 `object`。

2.  一个可选参数，表示对象应重复的次数。除非提供此可选参数，否则它将无限期地返回对象。

以下来自 *label studio* 的代码片段使用 repeat 生成用于 SQL 查询的字符串占位符：

```
