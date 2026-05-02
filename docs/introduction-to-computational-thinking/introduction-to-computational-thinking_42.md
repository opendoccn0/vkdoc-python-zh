# 与最小的交换
if n[j] < n[k]:
n[i], n[j] = n[j], n[i]
i = j
else:
n[i], n[k] = n[k], n[i]
i = k
def delete_min(self):
m = self.nodes[0]
self.nodes[0] = self.nodes.pop()
self.fix_down(0)
return m
```

`fix_down()` 函数
在文献中被称为 *sink*，但我同样更喜欢这个
更具描述性的名称。
使用二叉堆，我们无法高效地合并。你可以
连接两个列表并在 *O*(*n*) 时间内创建一个新堆
（我即将向你展示），但你无法获得
对数时间的合并。这也意味着通过队列加合并
方法在线性时间内构建堆是行不通的。但还有
另一种方法，基于相同的运行时间分析。我们
逐层构建堆，每层耗时
*n*/2^(*i*)
log2)。这与
对数合并的时间相同，因此显然，这种方法
会得到相同的结果，即 *O*(*n*) 构建时间。

从最右侧的节点开始，向左移动，从底层
向上逐层推进到根节点。在每个节点处，向下修复值：

```
def construct_heap(self):
for i in reversed(range(len(self.nodes))):
self.fix_down(i)
```

对于你访问的每个节点，你花费的时间与其高度成对数关系，因此
每层的工作量为 *n*/2^(*i*)
log2)，从而得到
线性运行时间。

完整的实现如下所示：

```
def parent(j):
return (j - 1) // 2
def left(i):
return 2 * i + 1
def right(i):
return 2 * i + 2
class Heap(object):
def construct_heap(self):
for i in reversed(range(len(self.nodes))):
self.fix_down(i)
def __init__(self, seq = ()):
self.nodes = list(seq)
self.construct_heap()
def is_empty(self):
return len(self.nodes) == 0
def get_min(self):
return self.nodes[0]
def fix_up(self, j):
n = self.nodes # 简写符号
while j > 0:
i = parent(j)
if n[j] >= n[i]:

