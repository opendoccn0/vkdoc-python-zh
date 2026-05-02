# 不要迭代字符串样式的对象：
try: nested + ''
except TypeError: pass
else: raise TypeError
for sublist in nested:
for element in flatten(sublist):
result.append(element)
except TypeError:
result.append(nested)
return result
```

## 八皇后问题

现在你已经了解了所有这些魔法，是时候将其付诸实践了。在本节中，你将看到如何使用生成器来解决一个经典的编程问题。

### 生成器和回溯

生成器非常适合复杂的递归算法，这些算法逐步构建一个结果。如果没有生成器，这些算法通常需要你将半完成的解决方案作为额外的参数传递，以便递归调用可以在此基础上构建。有了生成器，所有递归调用需要做的只是 `yield` 它们的一部分。这就是我在前面的递归版本的 `flatten` 中所做的事情，你也可以使用相同的策略来遍历图和树结构。

然而，在某些应用中，你不会立即得到答案；你需要尝试几种替代方案，并且你需要在递归的每一级都这样做。为了从现实生活中找到类比，想象你有一个重要的会议要参加。你不确定它在哪里，但你面前有两扇门，会议室必须在一扇门后面。你选择左边，走了进去。在那里，你面对另外两扇门。你选择左边，但结果发现是错误的。所以你 *回溯*，选择右边的门，但结果也是错误的（请原谅这个双关语）。所以，你再次回溯，回到起点，准备在那里尝试右边的门。

图和树

如果你以前从未听说过图和树，你应该尽快了解它们，因为它们是编程和计算机科学中非常重要的概念。要了解更多信息，你可能需要找一本关于计算机科学、离散数学、数据结构或算法的书。对于一些简洁的定义，你可以查看以下网页：

```
http://mathworld.wolfram.com/Graph.xhtml
http://mathworld.wolfram.com/Tree.xhtml
www.nist.gov/dads/HTML/tree.xhtml
www.nist.gov/dads/HTML/graph.xhtml
```

快速网络搜索或在维基百科上浏览（[`http://wikipedia.org`](http://wikipedia.org)）将找到大量材料。

这种回溯策略对于需要尝试所有组合直到找到解决方案的问题非常有用。这些问题是这样解决的：

```
