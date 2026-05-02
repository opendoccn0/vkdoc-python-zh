# 文件：youtube_dl/extractor/googlesearch.py
def _get_n_results(self, query, n):
"""获取查询的指定数量结果"""
entries = []
res = {
'_type': 'playlist',
'id': query,
'title': query,
}
for pagenum in itertools.count():
webpage = self._download_webpage(
'http://www.google.com/search',
'gvsearch:' + query,
note='下载结果页面 %s' % (pagenum + 1),
query={
'tbm': 'vid',
'q': query,
'start': pagenum * 10,
'hl': 'en',
})
...
if (len(entries) >= n) or not re.search(r'id="pnnext"', webpage):
res['entries'] = entries[:n]
return res
```

在代码片段中，`itertools.count()` 在 for 循环中使用，以生成 Google 搜索查询的页面编号。每次迭代都会下载一个新的网页，从第一页开始（`pagenum + 1`）。循环无限进行，直到达到所需的结果数量（`n`）或没有更多页面可以获取（通过抓取网页内容中不存在 "pnnext" 来确定）。当这种情况发生时，循环会跳出，函数返回结果。

## cycle

`itertools` 模块中的 `cycle()` 函数返回一个迭代器，它以无限循环的方式产生我们提供的可迭代对象中的元素。当可迭代对象耗尽时，`cycle()` 从头开始。

以下来自 *twisted* 的示例使用 cycle 为表格内容分配交替类：

```
