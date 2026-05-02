# ... 其他方法 ...
def delete_min(self):
    res, self.heap = delete_min(self.heap)
    return res
```

如下所示。

这两个操作的运行时间显然与 `merge()` 操作相同，无论其具体实现如何。直接的合并操作类似于我们合并列表的方式。我们查看两个堆的顶部，如果其中一个为空，则返回另一个。否则，我们希望得到一个根节点包含最小元素的堆，因此我们比较两个堆的根节点——两个堆中的最小元素应该位于根节点，我们选择这个值作为新根节点的值。不包含最小值的堆可以放入任意子树中。它的所有值都必须小于新根节点的值。我们将其合并到另一个堆的任意一个子节点中。选择哪个子树并不重要，因为只有堆的顺序才重要：

```
def merge(x, y):
    if x is None: return y
    if y is None: return x
    if x.value < y.value:
        return Node(x.value, x.left, merge(x.right, y))
    else:
        return Node(y.value, y.left, merge(y.right, x))
```

`merge()`（以及 `add()` 和 `delete_min()`）的复杂度是多少？按照我们目前的实现方式，运行时间与两个堆的深度成正比，除非我们采取平衡措施，否则这个深度可能是 *O*(*n*)。这比搜索树堆要好，因为在搜索树堆中合并意味着我们必须将一个树中的所有元素插入到另一个树中，这需要 *O*(*n* log *n*) 的时间。另一方面，如果堆是平衡的，深度为 *O*(log *n*)，因此我们应该平衡它们，我们将在下一节中实现这一点。不过，在进入下一节之前，为了完整性，让我们将函数封装到一个实现堆接口的类中：

```
def node_iter(node):
    if node is None:
        return
    yield node.value
    yield from node_iter(node.left)
    yield from node_iter(node.right)

class Heap(object):
    def __init__(self, seq = ()):
        self.heap = None
        for x in seq:
            self.add(x)

    def is_empty(self):
        return is_empty(self.heap)

    def __bool__(self):
        return not self.is_empty()

    def add(self, x):
        self.heap = add(self.heap, x)

    def get_min(self):
        return get_min(self.heap)

    def delete_min(self):
        res, self.heap = delete_min(self.heap)
        return res

    def __repr__(self):
        return 'Heap(' + repr(list(node_iter(self.heap))) + ')'
```

**左偏堆**
如果我们能平衡堆，那么 `merge()` 的运行时间将是 *O*(log *n*)，因为这是平衡树的深度。我们无法实现更快的 `merge()`，因为我们可以通过重复调用 `add()` *n* 次，在 *n* 倍于合并堆所需的时间内构建一个堆，也可以通过重复调用 `delete_min()` 在相同时间内删除最小元素。这将使 `heapsort()` 比 *O*(*n* log *n*) 更快，而我们知道这是不可能的。

那么，如何平衡一个堆呢？有几种方法，其中一种特别简单的方法称为*左偏堆*。我们将堆的*右脊柱*定义为始终沿着右子树向下直到空节点所看到的节点。如果你还记得我们在第 14 章中为搜索树实现的 `get_rightmost()` 函数，它遍历的就是这些节点。我们为每个节点关联一个*秩*，即该节点右脊柱的长度。对于左偏堆，我们要求一个节点的左子堆的秩始终大于或等于右子堆的秩。这本身并不会使堆平衡——它会变得“左重”，因为左树中的节点可能比右树中的多——但我们在合并时只操作右树，所以这没问题。

现在考虑一个有 *n* 个元素的堆，以及我们可能进行的右移步数。我们注意到，如果移动到右子树，我们至少消除了其中一半的节点——左子堆的秩大于右子堆的秩，因此至少一半可能的右移位于我们刚刚避开的左树中。如果我们每次右移都能消除一半可能的右移——并且在一个有 *n* 个元素的堆中，总的可能右移步数不可能超过 *n*——那么总的右移步数不可能超过 *O*(log *n*)。如果我们总是合并到右树中，我们遍历的节点深度不会超过 *O*(log *n*)，因此合并操作在 *O*(log *n*) 时间内完成。如果我们能在合并过程中保持左偏不变性，我们就得到了一个对数时间复杂度的合并。

如果我们总是沿着右脊柱向下合并（就像我们之前做的那样），我们可以像往常一样合并，在向下遍历时无需担心左偏不变性。合并过程中可能会破坏不变性，但当我们从递归返回时，我们可以翻转左右子树来恢复它。

首先，将秩添加到节点中，这样我们就可以直接访问它。如果你愿意，你也可以在每次递归调用 `merge` 时返回它，但将其存储在节点中更容易：

```
def rank(node):
    if node is None:
        return 0
    else:
        return node.rank

class Node(object):
    def __init__(self, value, left = None, right = None):
        self.value = value
        self.left = left
        self.right = right
        self.rank = rank(right) + 1
```

合并函数变化不大；我们只需添加一个对 `restore()` 的调用，该函数负责恢复不变性：

```
def merge(x, y):
    if x is None: return y
    if y is None: return x
    if x.value < y.value:
        return restore(x.value, x.left, merge(x.right, y))
    else:
        return restore(y.value, y.left, merge(y.right, x))
```

`restore` 函数在必要时翻转子节点：

```
def restore(value, left, right):
    if rank(left) < rank(right):
        left, right = right, left
    return Node(value, left, right)
```

这种实现为你提供了一个持久化数据结构。在合并过程中，我们构建新的堆，而不是修改现有的节点。这无疑是合并堆最简单的方法，而获得一个持久化数据结构只是锦上添花。

有了对数时间复杂度的合并，我们可以在 *O*(*n* log *n*) 时间内构建一个堆，但我之前承诺过可以在线性时间内完成。如何做到呢？诀窍主要在于时间分析；方法如下：首先，从所有数据值中创建单元素堆（只有一个元素的堆）。然后合并它们，但不是将一个单元素堆合并到一个不断增长的堆中。相反，你合并大小相近的堆。首先，将所有的单元素堆两两合并，剩下原来一半数量的双元素堆。然后将双元素堆合并成包含四个元素的堆。继续这个过程，直到只剩下一个包含所有元素的堆。

我们需要使用在第 16 章中构建的队列数据结构，按照大小顺序合并堆。我们将所有单元素堆放入队列，然后迭代地出队两个堆，并将合并后的堆入队：

```
def build_heap(seq):
    queue = Queue()
    for x in seq:
        queue.enqueue(Node(x))
    while queue:
        first = queue.dequeue()
        if queue.is_empty():
            # 完成
            return first
        second = queue.dequeue()
        queue.enqueue(merge(first, second))

    # 只有 seq 为空时才会到达这里；在这种情况下
```


# 若我们需要空堆，则返回 None
return None
```

你可以将其放入 `Heap` 类的构造函数中：

```
class Heap(object):
def __init__(self, seq = ()):
self.heap = build_heap(seq)
```

那么，为什么这个过程的运行时间是 *O*(*n*) 呢？考虑我们合并堆的“层级”。第一层是 *n* 个大小为 1 的堆。然后是 *n*/2 个大小为 2 的堆，接着是 *n*/4 个大小为 4 的堆，*n*/8 个大小为 8 的堆，以此类推。当我们处理第 *i* 层时，我们合并 *n*/2^(*i*) 个大小为 2^(*i*) 的堆——每个堆的合并时间为 *O*(log[2] 2^(*i*) ) = *O*(*i*)。因此，每层的总工作量为 *O*(*n*⋅*i*/2^(*i*))，我们需要对所有层级求和 ![$$ O\left(n\cdot {\sum}_{i=1}^{\log n}i/{2}^i\right) $$](img/511167_1_En_17_Chapter_TeX_IEq1.png)。级数 ![$$ {\sum}_{i=1}^{\infty }i\cdot {2}^{-i} $$](img/511167_1_En_17_Chapter_TeX_IEq2.png) 是收敛的，因此最终运行时间为 *O*(*n*)。

要理解该级数为何收敛，我们需要一点微积分知识。设 ![$$ f(x)={\sum}_{i=0}^{\infty }{x}^i=1/\left(1-x\right) $$](img/511167_1_En_17_Chapter_TeX_IEq3.png)，其中 |*x*| < 1。（我们在第 9 章中已经看到这个等式成立的原因，它源于让 *n* 在求和式 (1–*x*) ![$$ {\sum}_{i=0}^n{x}^i $$](img/511167_1_En_17_Chapter_TeX_IEq4.png) 中趋于无穷大）。现在，分别将 *f*(*x*) 作为 1/(1–*x*) 和逐项求和的形式求导：![$$ {f}^{\hbox{'}}(x)=1/{\left(1-x\right)}²={\sum}_{i=0}^{\infty }{ix}^{i-1} $$](img/511167_1_En_17_Chapter_TeX_IEq5.png)。该求和式的第一项为零，因此我们可以从 *i* = 1 开始，即 ![$$ {\sum}_{i=1}^{\infty }{ix}^{i-1} $$](img/511167_1_En_17_Chapter_TeX_IEq6.png)，令 *j* = *i* + 1 得到 ![$$ {\sum}_{j=0}^{\infty}\left(j+1\right){x}^j $$](img/511167_1_En_17_Chapter_TeX_IEq7.png)，由于变量名无关紧要，它同样等于 ![$$ {\sum}_{i=0}^{\infty}\left(i+1\right){x}^i $$](img/511167_1_En_17_Chapter_TeX_IEq8.png)。我们可以重新排列这个求和式，得到 ![$$ {\sum}_{i=0}^{\infty }{ix}^i+{\sum}_{i=0}^{\infty }{x}^i={\sum}_{i=0}^{\infty }{ix}^i+f(x) $$](img/511167_1_En_17_Chapter_TeX_IEq9.png)。由此可得 ![$$ {\sum}_{i=0}^{\infty }{ix}^i={f}^{\hbox{'}}(x)-f(x) $$](img/511167_1_En_17_Chapter_TeX_IEq10.png)（对于 |*x*| < 1）。代入 *x* = 1/2，得到 ![$$ {\sum}_{i=0}^{\infty}\frac{i}{2^i}=\frac{1}{{\left(1-1/2\right)}²}-\frac{1}{1-1/2}=4-2=2 $$](img/511167_1_En_17_Chapter_TeX_IEq11.png)。因此，求和式 ![$$ {\sum}_{i=1}^{\infty }i\cdot {2}^{-i} $$](img/511167_1_En_17_Chapter_TeX_IEq12.png) 等于 2（我们可以同意这是一个常数）。

**练习：** 为堆操作确定合适的异常，并将其添加到左偏堆中。

你可以实现一种惰性形式的左偏队列，其性能相同（尽管是均摊的），在这种实现中，你可以在常数时间内完成前期的合并，从而也在常数时间内完成插入。然而，这并非免费的午餐；从长远来看，你仍需完成相同的工作量，只是将合并和插入所需的工作推迟到需要执行 `get_min()` 或 `delete_min()` 时。到那时，你必须为之前的惰性付出代价。

其思路如下——当你合并两个堆时，你创建一个标记为“死亡”的哑节点，并将两个堆作为该节点的子节点：

```
class Node(object):
def __init__(self, value, left = None, right = None,
dead = False):
self.value = value
self.left = left
self.right = right
self.rank = rank(right) + 1
self.dead = dead
def lazy_merge(x, y):
if x is None:
return y
if y is None:
return x
if rank(x) < rank(y):
x, y = y, x
return Node(None, x, y, dead = True)
def add(heap, x):
return lazy_merge(heap, Node(x))
```

这会留下一些死亡节点，其数量与你插入的节点数成正比。当你需要获取堆中的最小元素时，堆顶可能是一个死亡节点。此时，你需要清除所有死亡节点，因此你可以遍历整个堆并将它们找出。这些死亡节点位于堆顶，所以你需要遍历树并收集所有非死亡的子树。这种遍历所需的时间与树的大小成正比，但由于你只遍历死亡节点，这意味着其时间与你的插入次数呈线性关系：

```
def collect_real_heaps(heap, queue):
if heap is None:
return
if not heap.dead:
queue.enqueue(heap)
else:
collect_real_heaps(heap.left, queue)
collect_real_heaps(heap.right, queue)
```

收集完成后，使用“非惰性”的 `merge()` 从这些子树中构建一个新堆：

```
def fix_dead_heaps(heap):
queue = Queue()
collect_real_heaps(heap, queue)
while queue:
first = queue.dequeue()
if queue.is_empty():



# 完成
返回第一个
第二个 = queue.dequeue()
queue.enqueue(merge(first, second))
```

这看起来很像 `build_heap()` 函数，但其复杂度并不相同。我们从一个包含 *t* 棵树的集合开始，这些树已经包含了与 *n* 成比例的节点，由于我们需要合并它们，因此时间复杂度为 *O*(*t* log *n*)。我们可以通过假设每次插入都借用了 *O*(log *n*) 的计算量（现在需要偿还）来弥补这一开销，因此最终复杂度与之前相同，只是我们总是为删除操作付费，而从不（在插入时）付费（插入时我们只是借了一笔账）。当你从头构建一个堆时，仍然应该使用 `build_heap()`。如果你使用惰性合并，并在访问最小元素时为其付费，最终复杂度将是 *O*(*n* log *n*)。

我们在 `get_min()` 和 `delete_min()` 中使用 `fix_dead_heaps()`：

```
def get_min(heap):
    heap = fix_dead_heaps(heap)
    return heap.min, heap
def delete_min(heap):
    heap = fix_dead_heaps(heap)
    min = heap.value
    return min, lazy_merge(heap.left, heap.right)
```

重复调用 `get_min()` 时，只有第一次需要支付高昂的代价。随后，堆已经被修复。因此我们仍然具有 *O*(1) 的复杂度。重复调用 `delete_min()` 时，第一次调用后修复工作也几乎完成，但我们在每次删除结束时执行一次惰性合并，这需要在下次调用时付费，并且由于这涉及修复和（真正的）合并，我们仍然需要支付 *O*(log *n*) 的时间。（如果不这样，我们就能实现线性时间堆排序，那将表明我们在某处做错了。）

## 二项堆

另一种提供对数级合并操作的堆结构是*二项堆*。它也被称为二项队列，但它并非我们在第 16 章定义的那种队列，而是一种优先队列。该数据结构基于所谓的*二项树*，并且这些树的列表与整数的二进制表示之间存在紧密对应关系。我们将实现一个瞬态数据结构——操作会修改数据结构本身，而不是返回一个新的独立结构——但将其改为持久化数据结构也很简单。我将其留作本节后面的练习。

![../images/511167_1_En_17_Chapter/511167_1_En_17_Fig2_HTML.png](img/511167_1_En_17_Fig2_HTML.png)

**图 17-2** 二项树

*二项树*是一种满足堆性质的树——即节点中的值小于（或等于）其子树中的所有值。对于二项树，我们不局限于二叉树（即有两个子节点的树），而是拥有一个子节点列表。秩为 0 的二项树是单个节点。秩为 1 的二项树是一个带有一个秩为 0 的子节点的节点。秩为 2 的树是一个带有两个子节点的节点：一个秩为 1 的子节点和一个秩为 0 的子节点。一般来说，秩为 *r* 的二项树有 *r* 个子节点，其秩从 0 到 *r* – 1；参见图 17-2。*二项树*这个名称源于以下性质：如果你计算从根节点开始深度为 *k* 的节点数量，其数量为 ![$$ \left(\begin{array}{c}r\\ {}k\end{array}\right) $$](img/511167_1_En_17_Chapter_TeX_IEq13.png)，即二项式系数。我不会证明这一点，因为它与我们这里的用法无关，但这就是它们得名的原因。

我们可以像这样表示一棵二项树：

```
class BT(object):
    def __init__(self, value, rank = 0,
                 sibling = None,
                 children = None):
        self.value = value
        self.rank = rank
        self.sibling = sibling
        self.children = children
```

这看起来与图示不完全一样，但让我解释一下。每个节点都有一个值和秩，这应该很明显。`sibling` 和 `children` 属性可能不那么直观。其思路是，我们表示树列表的方式类似于表示链表的方式，因此 `children` 将是对另一个 `BT` 对象或 `None` 的引用。如果它是一个 `BT` 对象，那么它就是子列表的头节点。要获取其余的子节点，你需要遍历 `sibling` 引用，就像我们使用 `next` 引用来遍历链表一样。我们可以将节点的子节点表示为 Python 列表，但有一种操作在使用链表时实现起来要简单得多，并且我们还能得到一个使用 Python 列表无法获得的均摊复杂度论证。当然，看到链表被用于一个非平凡的数据结构中也很有趣。

秩为 0 的树包含一个值。秩为 1 的树包含两个值，秩为 2 的树包含四个值，一般来说，秩为 *r* 的树将有 2^(*r*) 个节点。对于秩为 0 的情况显然成立，因此我们可以通过归纳法证明。假设对于所有秩小于 *r* 的树都成立，现在考虑一棵秩为 *r* 的树。它有一个根节点，然后有 *r* 个子节点。其子节点总数等于 ![$$ {\sum}_{i=0}^{r-1}{2}^i $$](img/511167_1_En_17_Chapter_TeX_IEq14.png)。无论这个数字是多少，它在二进制表示中都是一串 *r* 个 1 位——根据二进制数的定义，二进制数中的第一位计为 2⁰，第二位计为 2¹，第三位计为 2²，依此类推。如果我们将一个二进制数中全为 1 的字符串加 1，我们会将它们全部置为 0，并在最大位之后的位置放置一个 1。对于 ![$$ {\sum}_{i=0}^{r-1}{2}^i $$](img/511167_1_En_17_Chapter_TeX_IEq15.png)，我们有 *r* 个 1 位，位于索引 0 到 *r* – 1。将其加 1 会得到一个二进制数，该数在索引 *r* 处为 1，其余位置为 0，这正是数字 2^(*r*) 的二进制表示。

我们可以通过将一棵秩为 *r*–1 的树添加到另一棵秩为 *r*–1 的树的子节点中，来构建一棵秩为 *r* 的树：

```
def sib(x, y):

    # 将 x 前置到 y 的兄弟列表（返回新节点）
    return BT(x.value, x.rank, sibling = y, children = x.children)
def link(x, y):
```


