
# 17. 优先队列

优先队列是一种抽象数据结构，提供以下操作：

*   可以向其中添加元素。
*   可以测试它是否为空。
*   可以获取堆中最小的元素。
*   可以移除堆中最小的元素。

这些操作实现起来并不困难。以下是使用 Python 的 `list` 类实现的一个版本：

```python
class PriorityQueue(object):
    def __init__(self, seq = ()):
        self.list = list(seq)
    def is_empty(self):
        return len(self.list) == 0
    def __bool__(self):
        return not self.is_empty()
    def add(self, x):
        self.list.append(x)
    def get_min(self):
        return min(self.list)
    def delete_min(self):
        x = self.get_min()
        self.list.remove(x)
        return x
```

关于集合，我在接口中添加了一个构造函数，允许我们从序列中创建优先队列。使用`list`实现时，这可以在线性时间内完成。`is_empty()`和`add()`函数在常数时间内运行，而`get_min()`和`delete_min()`在线性时间内运行。本章旨在将线性时间操作减少为对数时间（但这也会将`add()`操作的时间增加为对数时间）。

正如我们可以用搜索树实现集合一样，也存在一种称为*堆*的树结构，我们可以用它来实现优先队列。*堆性质*是树节点中值的一个不变量，就像搜索树的不变量规定左侧的值应小于节点中的值，右侧的值应大于节点中的值一样。对于堆，其性质是节点中的值应小于该节点两个子节点中的值。我们将以不同的变体使用这一性质来实现优先队列的抽象数据结构。

然而，在开始之前，我想向你展示另一种排序算法——*堆排序*。这个名称指的是堆数据结构，但正如你在下面看到的，你可以用任何优先队列数据结构来实现它。如果你拥有优先队列的操作，并且想要对一个列表进行排序，你可以将所有元素放入堆中，然后反复移除最小的元素并将其放入已排序的列表中：

```python
def heapsort(x):
    heap = PriorityQueue(x)
    out = []
    while heap:
        out.append(heap.delete_min())
    return out
```

运行时间取决于我们多快能将元素放入堆中，以及多快能再次取出最小的元素。对于`list`堆，前者是线性时间，后者是二次时间，因为我们必须执行线性时间的`delete_min()`操作 *n* 次。如果我们能将堆的构建时间控制在 *O*(*n* log *n*) 以下，并实现对数时间的`delete_min()`，那么我们就拥有一个最优的 *O*(*n* log *n*) 排序算法。由于理论上基于比较的排序不可能比 *O*(*n* log *n*) 更快，堆排序算法告诉我们，在实现优先队列时必须考虑权衡。如果我们能在 *O*(*n*) 时间内构建一个优先队列，就不能同时在常数时间内删除最小元素——那将得到一个在线性时间内运行的基于比较的排序算法。如果我们能在常数时间内删除最小元素，那么构建时间至少需要 *O*(*n* log *n*)。我们将追求线性构建时间和对数删除时间。让我们开始吧！

**练习：** 在搜索树中，你可以通过不断向左搜索直到无法继续来找到最小元素。用这种方式实现`get_min()`。如果保持树平衡，这需要 *O*(log *n*) 时间。你也可以在对数时间内删除元素，因此`delete_min()`也将在 *O*(log *n*) 时间内运行。实现它。我们已经有了对数时间的插入操作，所以`add()`已经就绪。如果你在包装搜索树的类中记住最小值，你可以将`get_min()`降低到常数时间。实现这一点。

**练习：** 与使用搜索树的集合不同，堆可以包含相同的元素两次。我们之前为搜索树编写的代码假设每个元素在树中只出现一次，但你可以处理多个副本。插入时，你可以将相同的值视为较小（或较大）的值，并像往常一样在该点插入。删除时，你可以像往常一样继续——向下搜索时找到该值的第一个出现位置，然后将其删除。如果存在该值的其他副本，它们会保留在树中。修改你的搜索树以处理相同值的多个副本。

使用搜索树，我们可以在堆排序所需的运行时间内获得这些操作。以下各节的目标是探索实现堆的其他方法，其中一些方法与搜索树具有相同的渐近运行时间——但通常更快或具有额外的操作——还有一种方法在插入操作的运行时间上实现了渐近改进。

堆的树表示

正如我前面简要提到的，我们可以将优先队列实现为具有所谓堆性质的树。在最简单的形式中，我们将堆表示为二叉树，与搜索树非常相似：

```python
class Node(object):
    def __init__(self, value, left = None, right = None):
        self.value = value
        self.left = left
        self.right = right
    def __repr__(self):
        return 'Node({}, {}, {})'.format(
            repr(self.value),
            repr(self.left),
            repr(self.right)
        )
```

这些堆树的不变量与搜索树不同。对于堆，我们不要求左/右子树中的子节点小于/大于节点本身的值。相反，我们要求节点的值小于其两个子节点中的所有值。图 17-1 中的树就是这种“堆序”树的一个例子。

从这个表示中，有两个操作是简单的。我们可以通过检查堆树的根是否为`None`来判断`is_empty()`，而`get_min()`可以返回根中的值（如果非空）：

```python
def is_empty(heap):
    return heap is None
def get_min(heap):
    return heap.value
```

另外两个操作将基于第五个操作`merge()`，顾名思义，它将两个堆合并为一个。如果我们能合并两个堆，就可以通过为第一个元素创建一个单元素堆，然后将其合并到堆中来处理插入操作：

```python
def add(heap, x):
    return merge(heap, Node(x))
```

![../images/511167_1_En_17_Chapter/511167_1_En_17_Fig1_HTML.png](img/511167_1_En_17_Fig1_HTML.png)

图 17-1
一个堆序二叉树

我们可以通过合并根的两个子节点并忽略结果中的根值来删除最小元素：

```python
def delete_min(heap):
    return heap.value, merge(heap.left, heap.right)
```

这个`delete_min()`函数同时返回最小值以及更新后的树。在类接口中，我们只返回最小值，但如果我们在对象属性中记住更新后的堆，就可以做到这一点。因此，在一个包装操作树的函数类中，就像我们之前处理持久化数据结构的方式一样，我们可以这样写：

```python
class Heap(object):
```

# ... 其他方法 ...
def delete_min(self):
    res, self.heap = delete_min(self.heap)
    return res
```

如下所示。

这两个操作的运行时间显然与 `merge()` 操作相同，无论其具体实现如何。直接的合并操作类似于我们合并列表的方式。我们查看两个堆的顶部，如果其中一个为空，则返回另一个。否则，我们希望得到一个根节点包含最小元素的堆，因此我们比较两个堆的根节点——两个堆中的最小元素应该位于根节点，我们选择这个值作为新根节点的值。不包含最小值的堆可以放入任意子树中。它的所有值都必须小于新根节点的值。我们将其合并到另一个堆的任意一个子节点中。选择哪个子树并不重要，因为只有堆的顺序才重要：

```python
def merge(x, y):
    if x is None: return y
    if y is None: return x
    if x.value < y.value:
        return Node(x.value, x.left, merge(x.right, y))
    else:
        return Node(y.value, y.left, merge(y.right, x))
```

`merge()`（以及 `add()` 和 `delete_min()`）的复杂度是多少？按照我们目前的实现方式，运行时间与两个堆的深度成正比，除非我们采取平衡措施，否则这个深度可能是 *O*(*n*)。这比搜索树堆要好，因为在搜索树堆中合并意味着我们必须将一个树中的所有元素插入到另一个树中，这需要 *O*(*n* log *n*) 的时间。另一方面，如果堆是平衡的，深度为 *O*(log *n*)，因此我们应该平衡它们，我们将在下一节中实现这一点。不过，在进入下一节之前，为了完整性，让我们将函数封装到一个实现堆接口的类中：

```python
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

现在考虑一个有 *n* 个元素的堆，以及我们可能进行的右移步数。我们注意到，如果移动到右子树，我们至少消除了其中一半的节点——左子堆的秩大于右子堆的秩，因此至少一半可能的右移位于我们刚刚避开的左树中。如果我们每次右移都能消除一半可能的右移——并且在一个有 *n* 个元素的堆中，总的可能右移步数不可能超过 *n*——那么总的右移步数不可能超过 *O*(log *n*)。如果我们总是合并到右树中，我们遍历的节点深度不会超过 *O*(log *n*)，因此合并操作在 *O*(log *n*) 时间内完成。如果我们总是沿着右脊柱向下合并（就像我们之前做的那样），我们可以像往常一样合并，在向下遍历时无需担心左偏不变性。合并过程中可能会破坏不变性，但当我们从递归返回时，我们可以翻转左右子树来恢复它。

首先，将秩添加到节点中，这样我们就可以直接访问它。如果你愿意，你也可以在每次递归调用 `merge` 时返回它，但将其存储在节点中更容易：

```python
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

```python
def merge(x, y):
    if x is None: return y
    if y is None: return x
    if x.value < y.value:
        return restore(x.value, x.left, merge(x.right, y))
    else:
        return restore(y.value, y.left, merge(y.right, x))
```

`restore` 函数在必要时翻转子节点：

```python
def restore(value, left, right):
    if rank(left) < rank(right):
        left, right = right, left
    return Node(value, left, right)
```

这种实现为你提供了一个持久化数据结构。在合并过程中，我们构建新的堆，而不是修改现有的节点。这无疑是合并堆最简单的方法，而获得一个持久化数据结构只是锦上添花。

有了对数时间复杂度的合并，我们可以在 *O*(*n* log *n*) 时间内构建一个堆，但我之前承诺过可以在线性时间内完成。如何做到呢？诀窍主要在于时间分析；方法如下：首先，从所有数据值中创建单元素堆（只有一个元素的堆）。然后合并它们，但不是将一个单元素堆合并到一个不断增长的堆中。相反，你合并大小相近的堆。首先，将所有的单元素堆两两合并，剩下原来一半数量的双元素堆。然后将双元素堆合并成包含四个元素的堆。继续这个过程，直到只剩下一个包含所有元素的堆。

我们需要使用在第 16 章中构建的队列数据结构，按照大小顺序合并堆。我们将所有单元素堆放入队列，然后迭代地出队两个堆，并将合并后的堆入队：

```python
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
return None
```

# 若我们需要空堆，则返回 None

你可以将其放入 `Heap` 类的构造函数中：

```python
class Heap(object):
def __init__(self, seq = ()):
self.heap = build_heap(seq)
```



## 为什么这个过程的运行时间是 *O*(*n*) 呢？

考虑我们合并堆的“层级”。第一层是 *n* 个大小为 1 的堆。然后是 *n*/2 个大小为 2 的堆，接着是 *n*/4 个大小为 4 的堆，*n*/8 个大小为 8 的堆，以此类推。当我们处理第 *i* 层时，我们合并 *n*/2^(*i*) 个大小为 2^(*i*) 的堆——每个堆的合并时间为 *O*(log[2] 2^(*i*) ) = *O*(*i*)。因此，每层的总工作量为 *O*(*n*⋅*i*/2^(*i*))，我们需要对所有层级求和 ![$$ O\left(n\cdot {\sum}_{i=1}^{\log n}i/{2}^i\right) $$](img/511167_1_En_17_Chapter_Tex_IEq1.png)。级数 ![$$ {\sum}_{i=1}^{\infty }i\cdot {2}^{-i} $$](img/511167_1_En_17_Chapter_Tex_IEq2.png) 是收敛的，因此最终运行时间为 *O*(*n*)。

要理解该级数为何收敛，我们需要一点微积分知识。设 ![$$ f(x)={\sum}_{i=0}^{\infty }{x}^i=1/\left(1-x\right) $$](img/511167_1_En_17_Chapter_Tex_IEq3.png)，其中 |*x*| < 1。（我们在第 9 章中已经看到这个等式成立的原因，它源于让 *n* 在求和式 (1–*x*) ![$$ {\sum}_{i=0}^n{x}^i $$](img/511167_1_En_17_Chapter_Tex_IEq4.png) 中趋于无穷大）。现在，分别将 *f*(*x*) 作为 1/(1–*x*) 和逐项求和的形式求导：![$$ {f}^{\hbox{'}}(x)=1/{\left(1-x\right)}²={\sum}_{i=0}^{\infty }{ix}^{i-1} $$](img/511167_1_En_17_Chapter_Tex_IEq5.png)。该求和式的第一项为零，因此我们可以从 *i* = 1 开始，即 ![$$ {\sum}_{i=1}^{\infty }{ix}^{i-1} $$](img/511167_1_En_17_Chapter_Tex_IEq6.png)，令 *j* = *i* + 1 得到 ![$$ {\sum}_{j=0}^{\infty}\left(j+1\right){x}^j $$](img/511167_1_En_17_Chapter_Tex_IEq7.png)，由于变量名无关紧要，它同样等于 ![$$ {\sum}_{i=0}^{\infty}\left(i+1\right){x}^i $$](img/511167_1_En_17_Chapter_Tex_IEq8.png)。我们可以重新排列这个求和式，得到 ![$$ {\sum}_{i=0}^{\infty }{ix}^i+{\sum}_{i=0}^{\infty }{x}^i={\sum}_{i=0}^{\infty }{ix}^i+f(x) $$](img/511167_1_En_17_Chapter_Tex_IEq9.png)。由此可得 ![$$ {\sum}_{i=0}^{\infty }{ix}^i={f}^{\hbox{'}}(x)-f(x) $$](img/511167_1_En_17_Chapter_Tex_IEq10.png)（对于 |*x*| < 1）。代入 *x* = 1/2，得到 ![$$ {\sum}_{i=0}^{\infty}\frac{i}{2^i}=\frac{1}{{\left(1-1/2\right)}²}-\frac{1}{1-1/2}=4-2=2 $$](img/511167_1_En_17_Chapter_Tex_IEq11.png)。因此，求和式 ![$$ {\sum}_{i=1}^{\infty }i\cdot {2}^{-i} $$](img/511167_1_En_17_Chapter_Tex_IEq12.png) 等于 2（我们可以同意这是一个常数）。

**练习：** 为堆操作确定合适的异常，并将其添加到左偏堆中。

你可以实现一种惰性形式的左偏队列，其性能相同（尽管是均摊的），在这种实现中，你可以在常数时间内完成前期的合并，从而也在常数时间内完成插入。然而，这并非免费的午餐；从长远来看，你仍需完成相同的工作量，只是将合并和插入所需的工作推迟到需要执行 `get_min()` 或 `delete_min()` 时。到那时，你必须为之前的惰性付出代价。

其思路如下——当你合并两个堆时，你创建一个标记为“死亡”的哑节点，并将两个堆作为该节点的子节点：

```python
class Node(object):
    def __init__(self, value, left=None, right=None, dead=False):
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
        return Node(None, x, y, dead=True)

    def add(heap, x):
        return lazy_merge(heap, Node(x))
```

这会留下一些死亡节点，其数量与你插入的节点数成正比。当你需要获取堆中的最小元素时，堆顶可能是一个死亡节点。此时，你需要清除所有死亡节点，因此你可以遍历整个堆并将它们找出。这些死亡节点位于堆顶，所以你需要遍历树并收集所有非死亡的子树。这种遍历所需的时间与树的大小成正比，但由于你只遍历死亡节点，这意味着其时间与你的插入次数呈线性关系：

```python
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

```python
def fix_dead_heaps(heap):
    queue = Queue()
    collect_real_heaps(heap, queue)
    while queue:
        first = queue.dequeue()
        if queue.is_empty():
            # 完成
            return first
        second = queue.dequeue()
        queue.enqueue(merge(first, second))
```

这看起来很像 `build_heap()` 函数，但其复杂度并不相同。我们从一个包含 *t* 棵树的集合开始，这些树已经包含了与 *n* 成比例的节点，由于我们需要合并它们，因此时间复杂度为 *O*(*t* log *n*)。我们可以通过假设每次插入都借用了 *O*(log *n*) 的计算量（现在需要偿还）来弥补这一开销，因此最终复杂度与之前相同，只是我们总是为删除操作付费，而从不（在插入时）付费（插入时我们只是借了一笔账）。当你从头构建一个堆时，仍然应该使用 `build_heap()`。如果你使用惰性合并，并在访问最小元素时为其付费，最终复杂度将是 *O*(*n* log *n*)。

我们在 `get_min()` 和 `delete_min()` 中使用 `fix_dead_heaps()`：

```python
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

*二项树*是一种满足堆性质的树——即节点中的值小于（或等于）其子树中的所有值。对于二项树，我们不局限于二叉树（即有两个子节点的树），而是拥有一个子节点列表。秩为 0 的二项树是单个节点。秩为 1 的二项树是一个带有一个秩为 0 的子节点的节点。秩为 2 的树是一个带有两个子节点的节点：一个秩为 1 的子节点和一个秩为 0 的子节点。一般来说，秩为 *r* 的二项树有 *r* 个子节点，其秩从 0 到 *r* – 1；参见图 17-2。*二项树*这个名称源于以下性质：如果你计算从根节点开始深度为 *k* 的节点数量，其数量为 ![$$ \left(\begin{array}{c}r\\ {}k\end{array}\right) $$](img/511167_1_En_17_Chapter_Tex_IEq13.png)，即二项式系数。我不会证明这一点，因为它与我们这里的用法无关，但这就是它们得名的原因。

我们可以像这样表示一棵二项树：

```python
class BT(object):
    def __init__(self, value, rank=0,
                 sibling=None,
                 children=None):
        self.value = value
        self.rank = rank
        self.sibling = sibling
        self.children = children
```

这看起来与图示不完全一样，但让我解释一下。每个节点都有一个值和秩，这应该很明显。`sibling` 和 `children` 属性可能不那么直观。其思路是，我们表示树列表的方式类似于表示链表的方式，因此 `children` 将是对另一个 `BT` 对象或 `None` 的引用。如果它是一个 `BT` 对象，那么它就是子列表的头节点。要获取其余的子节点，你需要遍历 `sibling` 引用，就像我们使用 `next` 引用来遍历链表一样。我们可以将节点的子节点表示为 Python 列表，但有一种操作在使用链表时实现起来要简单得多，并且我们还能得到一个使用 Python 列表无法获得的均摊复杂度论证。当然，看到链表被用于一个非平凡的数据结构中也很有趣。

秩为 0 的树包含一个值。秩为 1 的树包含两个值，秩为 2 的树包含四个值，一般来说，秩为 *r* 的树将有 2^(*r*) 个节点。对于秩为 0 的情况显然成立，因此我们可以通过归纳法证明。假设对于所有秩小于 *r* 的树都成立，现在考虑一棵秩为 *r* 的树。它有一个根节点，然后有 *r* 个子节点。其子节点总数等于 ![$$ {\sum}_{i=0}^{r-1}{2}^i $$](img/511167_1_En_17_Chapter_Tex_IEq14.png)。无论这个数字是多少，它在二进制表示中都是一串 *r* 个 1 位——根据二进制数的定义，二进制数中的第一位计为 2⁰，第二位计为 2¹，第三位计为 2²，依此类推。如果我们将一个二进制数中全为 1 的字符串加 1，我们会将它们全部置为 0，并在最大位之后的位置放置一个 1。对于 ![$$ {\sum}_{i=0}^{r-1}{2}^i $$](img/511167_1_En_17_Chapter_Tex_IEq15.png)，我们有 *r* 个 1 位，位于索引 0 到 *r* – 1。将其加 1 会得到一个二进制数，该数在索引 *r* 处为 1，其余位置为 0，这正是数字 2^(*r*) 的二进制表示。

我们可以通过将一棵秩为 *r*–1 的树添加到另一棵秩为 *r*–1 的树的子节点中，来构建一棵秩为 *r* 的树：

```python
def sib(x, y):
    # 将 x 前置到 y 的兄弟列表（返回新节点）
    return BT(x.value, x.rank, sibling=y, children=x.children)

def link(x, y):
    # 将一棵树链接为另一棵树的第一个子节点
    assert x.rank == y.rank
    if x.value < y.value:
        return BT(x.value, x.rank + 1, children=sib(y, x.children))
    else:
        return BT(y.value, y.rank + 1, children=sib(x, y.children))
```




# t 的秩不能大于 trees 的秩。
if `trees` is `None`: return `t`
if `t.rank` < `trees.rank`: return `sib(t, trees)`
else:
    return `insert_tree(link(t, trees), trees.sibling)`

显然，该函数的时间复杂度与列表大小成线性关系，因此为 *O*(log *n*)。这样，我们就能在对数时间内插入元素。

从注释中可以看出，这个函数要求 `trees` 按递增秩排序，因此你不能直接将其用于树的子节点——不过，无论如何，你也不能在不违反二项树不变量的情况下，向一棵二项树的子节点中添加单棵树。它已经拥有了允许的子节点数量。我们只在拥有已排序树列表时使用 `insert_tree()`，而不会用它向其他树添加子节点。我们只使用 `link()` 来完成后者。

我们也可以在 *O*(log *n*) 时间内获取最小元素。具体做法是遍历二项树列表。所有二项树都满足堆性质，因此每棵树中的最小值都在根节点；所以，所有树中根节点的最小值就是堆中的最小值：

```python
def get_smallest(trees):
    # `trees` 必须非空
    x = trees
    y = trees.sibling
    while y is not None:
        if y.value < x.value:
            x = y
        y = y.sibling
    return x

def get_min(trees):
    return `get_smallest(trees)`.value
```

这个复杂度比左偏堆要差，*O*(log *n*) 对比 *O*(1)，但我们稍后会在 `Heap` 类中缓存最小值，从而获得常数时间的操作。

这次我们没有使用 `merge()` 进行插入，而是使用了 `insert_tree()`，但在删除操作和线性时间构建堆时，我们仍然需要 `merge()` 函数。

我们按如下方式实现 `merge()`：

```python
def merge(x, y):
    # `x` 和 `y` 必须按非递减秩排序。
    if x is `None`: return `y`
    if y is `None`: return `x`
    if `x.rank` < `y.rank`:
        return `sib(x, merge(x.sibling, y))`
    if `x.rank` > `y.rank`:
        return `sib(y, merge(x, y.sibling))`
    else: # `x.rank` == `y.rank`:
        return `insert_tree(link(x, y), merge(x.sibling, y.sibling))`
```

这是一个直接的合并函数，当两个节点的秩不同时，我们将秩较小的节点放在秩较大的节点前面。然而，当秩相同时，我们需要多做一点工作。此时，我们将两个节点链接起来，创建一个秩比两者都大 1 的新节点；然后合并剩余的列表，并将这个新节点插入其中。为什么这样可行，以及当我们嵌套调用 `merge()` 和 `insert_tree()` 时运行时间是多少，这并不简单，但此时思考二进制数会有所帮助。合并两个树列表也对应于二进制数的操作；在这种情况下，我们是在对它们进行加法运算。当你将两个二进制数相加时，你从最低有效位开始，然后逐位相加，直到最高有效位。当你看到 0 + 0 时，得到 0 位；当你看到 0 + 1 或 1 + 0 时，得到 1 位；当你看到 1 + 1 时，得到 0 位，但需要向下一位置进位。这与你学习二进制加法的方式完全相同，只不过在二进制中只有 0 和 1。

当我们合并树时，我们只显式地表示我们概念上相加的数字中的 1 位位置，但做法是相同的。我们从最低秩开始向上扫描。当我们有两棵树，其中一棵的秩小于另一棵时，我们是在加一个 0 和一个 1（我们看不到 0+0 的位置，因为我们没有表示它们）。对于这些 0+1 和 1+0 的情况，我们有一个 1 位，即秩较小的那棵树，然后我们继续前进。当我们看到两棵秩相同的树时，我们遇到了 1 + 1 的加法。我们概念上在当前秩位置放一个 0，即不在列表中放置任何树，然后创建一个新树作为进位位。它的秩比当前大 1，类似于进位在加法中向上移动一位的方式。

按照你学习加法的方式，你可能会在加下一位数字的同时立即处理进位，但我们不必这样做。我们可以按任意顺序相加，所以你可以先处理完剩余的加法，然后在最后应用额外的进位。我们这里采用的就是后一种方法。这简化了函数，因为我们不需要在合并过程中跟踪一个“进位树”，只要我们在合并完成后插入进位树，就能得到相同的结果。

这会影响运行时间吗？如果你在数字中移动并视需要处理进位位，你显然只花费与数字位数成正比的时间。使用我们的函数，我们首先计算剩余列表的合并，这可能需要 *O*(log *n*) 时间，然后我们再进行一次 `insert_tree()` 调用，这也可能需要 *O*(log *n*) 时间。如果我们多次嵌套这些调用，最终会不会得到像 *O*(log *n* × log *n*) 这样的时间？

随身携带进位树会更高效，这样你就不需要事后修改合并的结果，但这样做需要更多的簿记工作。如果渐进运行时间更差，我们会这样做，但事实并非如此。要理解这一点，请考虑进位位能传播多远。只要单位加法结果大于 1，我们就必须进位。当我们插入进位位时，我们向合并结果添加了一个位，并且只要合并结果中还有一个 1 位，我们就会继续进位。但是，如果列表中有另一个位置我们引入了一个“进位树”，那么该位置就没有树；它是一个 0 位。进位位无法传播到超过下一个进位开始的位置。我们通过 `insert_tree()` 更新的列表部分不会重叠，因此这个 `merge()` 最坏情况下花费在更新列表上的时间，最多是携带进位位情况下的两倍（而且不处理进位位的更简单代码运行更快，所以我们甚至没有花费那么多额外时间）。

这个 `merge()` 实现之所以能在这个时间内运行，是因为我们使用了链表。如果我们使用 Python 的列表，那么更新 `merge()` 的结果将不会与我们在 `insert_tree()` 调用中修改的前缀成正比。如果我们必须复制 Python 列表的后缀，运行时间会更差，并且使用 Python 列表的实现会更复杂。你仍然可以用类似的方式处理进位位，首先确定需要进位的位置，然后在块内处理不带进位位的加法，但这会更复杂。

要删除最小元素，我们找到包含该元素的树并将其从列表中移除。当然，这移除的不仅仅是该树根节点的元素，所以我们还需要找回其他值。为此，我们将子节点合并到堆树中。一个节点的子节点按秩递减排序，而合并需要它们按秩递增排序，所以我们需要先反转它们。然而，实现起来相对简单：

```python
def delete_tree(t, trees):
    if trees is `None`: return `None`
    if trees == t: return trees.sibling
    trees.sibling = `delete_tree(t, trees.sibling)`
    return trees

def reverse_trees(x):
    res = `None`
    while x:
        res = `sib(x, res)`
        x = x.sibling
    return res

def delete_min(trees):
    t = `get_smallest(trees)`
    trees = `delete_tree(t, trees)`
    return `merge(reverse_trees(t.children), trees)`
```

在合并之前反转子节点不会比合并操作本身花费更多，因此不会影响渐进运行时间。

以上就是这些操作。我们可以添加元素、获取最小值以及移除最小值（并且我们总能检查列表是否为空）。现在剩下的就是将操作封装到一个类中：

```python
class Heap(object):
    def __init__(self, seq = ()):
        self.trees = `None`
        self.min = `None`
        for x in seq: # 这是 O(n)，见下文
            self.add(x)
    def is_empty(self):
        return self.trees is `None`
    def `__bool__`(self):
        return not self.is_empty()
    def get_min(self):
        return self.min
    def add(self, x):
        if self.min is `None` or x < self.min:
            self.min = x
            self.trees = `insert_tree(BT(x), self.trees)`
    def delete_min(self):
        t = `get_smallest(self.trees)`
        min_val = t.value
        self.trees = `delete_tree(t, self.trees)`
        self.trees = `merge(reverse_trees(t.children), self.trees)`
        # 缓存新的最小值
        if not self.is_empty():
            t = `get_smallest(self.trees)`
            self.min = t.value
            return min_val
```

二项堆比左偏堆更复杂，操作的最坏情况运行时间相同，我们甚至必须记住最小值才能实现常数时间的 `get_min()`，那么为什么还要费心使用这种数据结构呢？它有一个可取之处，那就是插入复杂度。两种堆数据结构在最坏情况下插入都是 *O*(log *n*)，但如果你插入 *n* 个元素，左偏堆需要 *O*(*n* log *n*) 时间，而二项堆只需要 *O*(*n*) 时间（这就是为什么我在前面的构造函数中没有使用队列和合并技巧的原因）。

这种复杂度的论证基于平摊分析。
当我们插入一个新元素时，我们从一棵秩为 0 的树开始，可以将其视为二进制数中索引 0 处的一个 1 位。然后我们沿着列表向下链接树，直到找到一个可以放置新树的位置——这相当于跳过若干个 1 位，直到找到第一个 0 位。在那里，我们插入这棵树，并在概念上将 0 位设置为 1。我们将若干个 1 位翻转为 0，最多 *O*(log *n*) 位，并且恰好将一个 0 位设置为 1。现在想象一下，每次我们将一个位设置为 1 时，我们为此多支付一点——足以在将来将其翻转回 0。那么，当我们在插入过程中经过一系列 1 位并将它们翻转为 0 时，我们已经为此付过费了。

插入 *n* 个元素意味着我们将一个 0 位设置为 1 共 *n* 次（同时也会将一些 1 位翻转为 0）。如果将 1 位翻转为 0 的费用由将 0 位翻转为 1 来支付，那么总共花费的时间是 *O*(*n*)。每次单独的插入可能需要 *O*(log *n*) 时间，但 *n* 次插入的序列不会超过 *O*(*n*) 时间。

如果你交错进行插入和删除操作，这个论证就不成立了。一次删除可能会引入多达 log *n* 个新的 1 位，随后的插入可能就需要 log *n* 时间。如果你交错进行插入和删除，两个操作都以对数时间运行。因此，如果你一开始就插入所有元素，那么 *a* 次插入和 *b* 次删除的操作将花费 *O*(*a* + *b* log *n*) 时间；但如果你交错进行插入和删除，你将花费 *O*((*a* + *b*) log *n*) 时间。

这里的论证与惰性左偏堆中的常数时间插入（合并）操作不同。在那里，我们并没有得到常数时间的操作；我们借用了时间，而 `get_min()` 和 `delete_min()` 之后必须偿还。对于二项堆，你预先支付，并且当你遇到昂贵操作时，你已经存够了足够的钱来支付它。

按照实现方式，我们这里的二项堆是一种持久化数据结构。每次“更新”堆时，我们都会创建新节点。然而，平摊论证只有在你不利用这种持久化特性时才有效。我们可以在一次插入上花费对数时间，保留堆的先前版本，然后再次插入一个元素，再次花费对数时间。在渐进堆上进行一系列插入仍然需要线性时间，但如果你回到先前的实例并重新开始，情况就不同了。那时论证可能会失效。

如果你不介意只拥有一个短暂的二项堆，你也可以获得平摊常数时间的合并。诀窍是惰性地实现操作，这样你就不必始终保持不变量，而是在需要时修复它们。你将树列表维护为一个双向链表（这就是为什么我们得不到持久化结构的原因）。当你插入时，你不需要费心进位来更新树，只需将新树放在列表的开头（或结尾；没关系）。当你合并时，你在常数时间内合并两个双向链表。问题在于当你需要删除最小元素时。如果你不保持树的有序性，并且有多个相同秩的树，这个操作可能需要线性时间。你需要在进行此操作时修复树。

首先，你需要按秩对列表中的树进行排序，然后修复相邻的相同秩的树。后者你可以像我们之前处理两个相同秩的情况那样做；这里需要多做一点工作，但并不多。对于按秩排序树，请注意我们对秩有一个上限，即 log *n*，因此如果有 *t* 棵树，我们可以在 *O*(log *n* + *t*) 时间内对树进行桶排序，然后使用 *O*(*t*) 时间来链接相同秩的树（有 *t* 棵树，每棵树只能作为子树被放入一次链接操作中）。你可以为此使用桶。只要一个桶中有多于一棵树，就选出一对，链接它们，并将结果放入下一个桶中。像这样继续处理桶。如果你需要进位超过最后一个桶，你可能会用完桶，但溢出桶中不可能有超过一棵树（想想二进制数的加法，你不可能得到比输入中最大位高一位以上的位）。将其作为特殊情况处理。以这种方式遍历桶需要花费 *O*(log *n*) 时间，因为有 log *n* 个桶，这低于排序的复杂度。

由于 *t* 可能等于 *n*——例如，如果我们先插入 *n* 棵树，然后再做其他事情——那么当我们第一次执行 `delete_min()` 时，堆中可能有 *n* 棵树。但这就是平摊论证发挥作用的地方。如果我们有 *t* 棵树，那么它们一定是被插入的。让每次插入操作在“银行”中存入一个“计算单元”，然后当我们执行 `delete_min()` 时，我们就可以支付清理的费用，使该操作保持在 *O*(log *n*) 时间。那么交错进行插入和删除呢？这就是（急切）堆的平摊论证失效的地方。显然，我们可以在一次删除后再次以常数时间插入，但我们已经把积蓄花在了删除上，这会不会有问题？一次删除后，堆中最多有 2 log *n* 棵树（在我们修复后的堆中最多有 log *n* 棵，在我们分解的堆的子节点列表中也最多有 log *n* 棵）。假设我们在一次删除之后、下一次删除之前插入了 *s* 棵新树。那么当我们再次删除时，我们有 *t* = *s* + *O*(2 log *n*) 棵树。这给出了复杂度 *O*(log *n* + *t*) = *O*(log *n* + 2 log *n* + *s*) = *O*(log *n* + *s*)，因此分析成立。删除之后，我们又回到了 *O*(2 log *n*) 棵树，所以在大 O 符号下，对数前面的常数并没有耍花招地增长。一次删除后，你总是从不超过 2 log *n* 棵树开始。

因此，如果你既想要快速插入又想要快速合并，那么这种惰性二项堆方法可以为你提供常数时间的操作。代价是 `delete_min()` 从最坏情况对数时间变为平摊对数时间。对于交互式程序或需要实时响应的程序来说，这可能是个问题，但对于所有其他程序来说，重要的是多次操作的平均时间，而为了从最坏情况运行时间变为平摊运行时间，付出这点代价是值得的。

**练习：** 实现一个惰性二项堆。你需要将列表表示改为双向链表，以便在常数时间内合并，并且需要修改删除操作，以便对列表中的树进行排序和合并。

**练习：** 为二项堆操作添加异常，以匹配左偏堆的接口。



## 二叉堆

我们实现左偏堆的方式，得到了一种持久化数据结构——除非我们将其包装在 `Heap` 类中。然而，这很容易修改，以使该类上的操作也具有持久性。我们实现二项堆时使用了会改变堆的操作，但你可以将其转变为持久化数据结构作为练习。我们将要看到的下一个堆实现——**二叉堆**——由于我们以连续内存列表的方式表示结构，因此不容易实现持久化。我们不会得到对数时间的 `merge()` 操作，但会得到 **O**(1) 的 `get_min()` 和 `is_empty()`，以及 **O**(log *n*) 的 `add()` 和 `delete_min()`。尽管没有 `merge()` 操作，我们仍然能够从 *n* 个元素在 *O*(*n*) 时间内构建一个堆。我们需要实现的操作比我们已经见过的堆要简单得多。类似于快速排序通常比其他 *O*(*n* log *n*) 排序算法更快，因为它使用的操作更简单，这个堆通常也比那些具有更复杂操作的堆更快。如果你不需要持久化数据结构或二项堆的常数时间插入，那么这个堆应该是你的首选；它简单且快速。

我们仍然将堆视为一棵树，再次是一棵二叉树，具有堆性质，因此每个节点的值都小于或等于其所有子节点的值。这次我们将尽可能保持树的平衡。这意味着我们逐层填充树，或者如果你愿意，逐代填充，也就是说，在添加深度为 *k*–1 的所有可能节点之前，你不会添加深度为 *k* 的节点。在根节点同时拥有左子节点和右子节点之前，你不能添加根节点的孙节点。在添加完所有孙节点之前，你不能添加曾孙节点，依此类推；参见图 17-4。我们不会显式地将堆表示为树，只是在概念上这样认为。我们可以将值按广度优先顺序排列在一个列表中。你总是可以对一棵树这样做，但对于像这样平衡的树，我们还可以使用索引算术来确定节点的子节点和父节点的位置。索引为 *j* 的子节点的父节点位于 (*j* – 1)//2，其中除法是整数除法。索引为 *i* 的节点的左子节点位于 2*i* + 1，右子节点位于 2*i* + 2：

```python
def parent(j):
    return (j - 1) // 2
def left(i):
    return 2 * i + 1
def right(i):
    return 2 * i + 2
```

![../images/511167_1_En_17_Chapter/511167_1_En_17_Fig4_HTML.png](img/511167_1_En_17_Fig4_HTML.png)

图 17-4 二叉堆及其列表表示

不需要用类来表示节点；这三个函数和一个列表包含了我们本应放在 `Node` 类中的所有信息。如果我们将值放在一个 `list` 中，我们可以在常数时间内从列表末尾添加和删除值，因此我们将利用这一点。当我们添加一个值时，我们将其追加到列表末尾。当我们删除一个值时，我们将最小元素（列表第一个索引处的元素）与列表末尾的元素交换，然后弹出最后一个值。你可以确信这会在列表中保留正确的值，但当然，这些操作很可能会破坏堆性质，因此我们需要恢复它。

考虑插入操作；参见图 17-5。我们将要添加的值追加到列表末尾，在树表示中，这意味着我们将其添加到最底层的右侧，或者如果最底层已满，则作为下一层的第一个节点。无论哪种情况，我们现在可能有一个节点的值小于其父节点。如果发生这种情况，我们交换该节点及其父节点中的值。这样不会破坏父节点另一个子节点的堆不变性，因为那里的所有元素都小于父节点，因此也小于我们放在那里的新值。

现在新值在树中高了一层，在那里它仍然可能小于其父节点。在我们插入新值之前，新值子树下的所有值都小于父节点，因此它们仍然如此。因此，我们可以将新值与其父节点交换，而不会违反该子树中的堆性质。父节点另一个子节点中的所有值都小于父节点，因此将新值（小于父节点）向上交换也不会违反那里的性质。我们可以继续这样做，在新值所在位置之外的所有地方保持堆性质，直到我们到达根节点或找到一个比该值更小的父节点。当我们做到这一点时，我们就恢复了堆性质。此操作的时间显然受树的高度限制，对于一棵完美平衡的二叉树，高度为 *O*(log *n*)。

我们可以用以下两种方法实现添加（其中 `self.nodes` 是保存值的列表）：

```python
def fix_up(self, j):
    n = self.nodes  # 为了简写
    while j > 0:
        i = parent(j)
        if n[j] >= n[i]:
            # 我们满足堆的性质
            break

            # 交换值
            n[i], n[j] = n[j], n[i]
            j = i # 从父节点继续
def add(self, x):
    self.nodes.append(x)
    self.fix_up(len(self.nodes) - 1)
```

![../images/511167_1_En_17_Chapter/511167_1_En_17_Fig5_HTML.png](img/511167_1_En_17_Fig5_HTML.png)

图 17-5 向二叉堆添加元素

`fix_up()` 函数
在文献中常被称为 *swim*，但我认为 `fix_up()` 更能说明其功能。

对于删除最小值，我们首先将根节点与列表中最右侧的值交换，然后弹出最小值；见图 17-6。现在，我们有一个可能比其子节点都大的根节点。如果我们取其最小的子节点并与之交换，那么另一个子节点的堆性质得以保持——降低其父节点的值不会改变该子树中所有值都更小的事实。我们可能仍然会违反所处新子树的堆性质，但只需继续执行相同的过程。我们一直持续，直到找到一个我们比两个子节点都大的位置，或者到达底层。此时，我们就恢复了堆性质。同样，运行时间受树高的限制，因此为 *O*(log *n*)。渐近地，这两个操作耗时相同，但当你向下移动一个值时，需要将其与两个子节点进行比较，而向上移动时，只需将该值与父节点比较，因此插入实际上比删除快一倍。

![../images/511167_1_En_17_Chapter/511167_1_En_17_Fig6_HTML.png](img/511167_1_En_17_Fig6_HTML.png)

图 17-6 在二叉堆中删除元素

我们可以像这样实现删除最小元素：

```python
def fix_down(self, i):
    n = self.nodes # 简写符号
    while i < len(self.nodes):
        break # 没有子节点，完成
        if k >= len(self.nodes):

            # 有左子节点但没有右子节点
            if n[i] > n[j]:
                n[i], n[j] = n[j], n[i]
                break # 完成
            if n[i] <= n[j] and n[i] <= n[k]:

                # 子节点都更大，完成
                break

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
在文献中被称为 *sink*，但我同样更喜欢这个更具描述性的名称。

使用二叉堆，我们无法高效地合并。你可以连接两个列表并在 *O*(*n*) 时间内创建一个新堆（我即将向你展示），但你无法获得对数时间的合并。这也意味着通过队列加合并方法在线性时间内构建堆是行不通的。但还有另一种方法，基于相同的运行时间分析。我们逐层构建堆，每层耗时 *n*/2^(*i*) log2。这与对数合并的时间相同，因此显然，这种方法会得到相同的结果，即 *O*(*n*) 构建时间。

从最右侧的节点开始，向左移动，从底层向上逐层推进到根节点。在每个节点处，向下修复值：

```python
def construct_heap(self):
    for i in reversed(range(len(self.nodes))):
        self.fix_down(i)
```

对于你访问的每个节点，你花费的时间与其高度成对数关系，因此每层的工作量为 *n*/2^(*i*) log2)，从而得到线性运行时间。

完整的实现如下所示：

```python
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
                # 我们满足堆的性质
                break

                # 交换值
                n[i], n[j] = n[j], n[i]
                j = i # 从父节点继续
    def add(self, x):
        self.nodes.append(x)
        self.fix_up(len(self.nodes) - 1)
    def fix_down(self, i):
        n = self.nodes # 简写符号
        while i < len(self.nodes):
            break # 没有子节点，完成
            if k >= len(self.nodes):

                # 有左子节点但没有右子节点
                if n[i] > n[j]:
                    n[i], n[j] = n[j], n[i]
                    break # 完成
                if n[i] <= n[j] and n[i] <= n[k]:

                    # 子节点都更大，完成
                    break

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
    def __repr__(self):
        return 'Heap(' + repr(self.nodes) + ')'
```

**练习：** 我们可以修改这个堆，以实现更智能的堆排序。
我们已经实现了堆，因此最小的元素位于顶部，
但你自然也可以将每个子堆中的最大元素放在根节点，并改用 `delete_max()` 操作。
如果你有一个值列表并想对其进行排序，你可以首先从中构建一个堆，这仅涉及重新排列值。
然后你迭代地删除最大值，这包括将其放在列表的末尾。不要 `pop()` 最后一个
元素，只需保留一个索引来指示当前节点末尾的位置。当你不断移除元素时，它们会按排序顺序
添加到列表的末尾。当你移除最后一个元素时，你的列表就排序完成了。这提供了一种堆排序，它使用的空间
不超过输入本身。使用归并排序时，你会使用额外的内存，而使用快速排序时，你只能得到预期的 *O*(*n* log
*n*) 运行时间，
但使用这种方法，你只需 *O*(1) 额外空间和最坏情况 *O*(*n* log *n*) 时间。
实现这个排序算法。

二叉堆上的操作与作为搜索树实现的堆具有相同的
均摊复杂度，不同之处在于我们可以在线性时间内从序列构建堆，而搜索树需要 *O*(*n* log *n*)，因此使用二叉堆合并堆
会比使用搜索树更快。然而，即使我们不需要这一点，堆在实践中也更快——我们无需在修改树后
花费时间恢复平衡。

添加键和值
我们将优先队列用于堆排序之外的更多用途，在大多数
应用中，我们需要向队列添加额外的值。在这种情况下，我们迄今为止称为值的实际上是每个*值*关联的*优先级*。
当我们想要最小元素时，我们想要的是与最小优先级关联的值。
我们将值放入队列，以便按优先级顺序取出它们，但实际的优先级通常不那么重要。

当我们将值与优先级关联时，在某些情况下，我们还需要
根据值来操作优先队列。接下来，我将区分
我们可能放入堆中的值、用于引用它们的键，以及
决定堆顶部元素的优先级。键在优先队列中必须是唯一的，因为我们将使用它们来索引队列。在插入数据时，我们会用到所有这三者。我们使用键从堆中访问数据。
这与映射（在 Python 中实现为字典，我们在第 14 章末尾看到了如何构建自己的映射）没有区别。
然而，我们向堆添加了操作，允许我们使用键来操作堆。
我们将添加一个基于键删除数据的操作——当我们
在优先队列中安排了某个事件等，但不再需要它时，可能会执行此操作。
我们将添加另一个操作来更改键的优先级，使其更接近或远离堆的顶部，该操作在许多算法中使用。
更新后的堆接口如下：

```python
class Heap(object):
    def __init__(self, seq):
        # 构建一个堆，其中序列为 (键, 值, 优先级)
        # 元组
    def is_empty(self):
        # 堆是否为空？
    def __bool__(self):
        return not self.is_empty()
    def add(self, key, value, priority):
        # 插入一个带有优先级的值
    def get_min(self):
        # 返回优先级最低的值
    def delete_min(self):
        # 删除优先级最小的值并返回该值
    def delete_key(self, key):
        # 从堆中移除键、值、优先级
        # 三元组
    def updated_priority(self, key, priority):
        # 更改键所对应的值的优先级
```

我将展示如何使用**二叉堆**完整实现这个新接口，解释如何用**左偏堆**和**二项堆**执行这些操作，并将实现留作练习。我将完全留作练习，让你修改**搜索树**以支持这些新操作。



## 二叉堆

为了在堆中跳转，我们需要之前实现的这些函数。由于我们添加了新操作，它们没有改变：

```python
def parent(j):
    return (j - 1) // 2

def left(i):
    return 2 * i + 1

def right(i):
    return 2 * i + 2
```

为了在堆中组合键、值和优先级，我将创建一个 `Node` 类。使用元组或为这三部分数据分别使用列表同样简单，但使用类可以更明确地表示数据是如何关联的：

```python
class Node(object):
    def __init__(self, key, value, priority):
        self.key = key
        self.value = value
        self.priority = priority
```

在堆的构造函数中，我们添加一个字典，以便在键和节点之间建立映射。对于在数组中对节点执行的操作，使用数组索引比使用节点引用更方便，因此我们将索引存储在表中。如果输入是一个序列，我们遍历它，创建节点，将它们追加到底层列表中，并将键指向索引。之后构建堆的方式与之前相同：

```python
class HeapMap(object):
    def __init__(self, seq=()):
        self.key_map = {}
        self.nodes = []
        for i, (key, value, priority) in enumerate(seq):
            node = Node(key, value, priority)
            self.key_map[key] = i
            self.nodes.append(node)
        self.construct_heap()

    def construct_heap(self):
        for i in reversed(range(len(self.nodes))):
            self.fix_down(i)
```

`is_empty()` 没有变化，但 `get_min()` 需要返回节点的值，而不是节点本身：

```python
def is_empty(self):
    return len(self.nodes) == 0

def get_min(self):
    return self.nodes[0].value
```

在插入或删除后恢复堆属性依赖于 `fix_up()` 和 `fix_down()`。唯一的变化是，我们需要查看节点的优先级而不是节点本身，并且在交换两个节点时需要更新从键到索引的映射：

```python
def swap(self, i, j):
    ni, nj = self.nodes[i], self.nodes[j]
    self.key_map[ni.key] = j
    self.key_map[nj.key] = i
    self.nodes[i], self.nodes[j] = nj, ni

def fix_up(self, j):
    while j > 0:
        i = parent(j)
        if self.nodes[j].priority >= self.nodes[i].priority:
            break
        self.swap(i, j)
        j = i

def fix_down(self, i):
    while i < len(self.nodes):
        j = left(i)
        k = right(i)
        if k >= len(self.nodes):
            break
        if self.nodes[i].priority > self.nodes[j].priority:
            self.swap(i, j)
            break
        if self.nodes[i].priority <= self.nodes[j].priority and self.nodes[i].priority <= self.nodes[k].priority:
            break
        if self.nodes[j].priority < self.nodes[k].priority:
            self.swap(i, j)
            i = j
        else:
            self.swap(i, k)
            i = k
```

当添加数据时，我们必须将其包装成一个节点，并更新从键到索引的映射，但除此之外，添加操作与之前相同：

```python
def add(self, key, value, priority):
    n = len(self.nodes)
    node = Node(key, value, priority)
    self.key_map[key] = n
    self.nodes.append(node)
    self.fix_up(n)
```

更新优先级可以直接使用这两个修复方法。当我们更改节点的优先级时，根据优先级的变化方向进行上浮或下沉修复：

```python
def fix(self, i, previous_priority, new_priority):
    if previous_priority > new_priority:
        self.fix_up(i)

def updated_priority(self, key, priority):
    i = self.key_map[key]
    node = self.nodes[i]
    old_priority = node.priority
    node.priority = priority
    self.fix(i, old_priority, priority)
```

`update_priority()` 的运行时间显然是 *O*(log *n*)，因为 `fix_up()` 和 `fix_down()` 都是 *O*(log *n*) 的。

如果我们能删除任意索引处的节点，那么我们可以删除最小值（在索引零处），也可以通过键来删除（在键表中查找索引）。这仅仅是之前 `delete_min()` 的一个泛化。获取你想要删除的节点，然后将最底层最右侧的节点移动到该位置（并弹出旧值）。然后从该索引处开始修复堆。其复杂度与之前的 `delete_min()` 相同，因为它只用了常数时间移动节点，以及 *O*(log *n*) 的时间用于 `fix_up()` 或 `fix_down()`。记得也要从 `key_map` 字典中删除该键：

```python
def delete_index(self, i):
    del self.key_map[self.nodes[i].key]
    old_priority = self.nodes[i].priority
    new_priority = self.nodes[-1].priority
    self.swap(i, -1)
    self.nodes.pop()
    self.fix(i, old_priority, new_priority)
```

接口中的两个删除操作都是基于这个更通用的方法实现的：

```python
def delete_min(self):
    min = self.nodes[0].value
    self.delete_index(0)
    return min

def delete_key(self, key):
    i = self.key_map[key]
    self.delete_index(i)
```

我们最终得到的堆，其所有先前操作的复杂度保持不变，而两个新操作则花费对数时间。

左偏堆

对于左偏堆，你需要自己实现大部分新功能，但我先给一些提示。将这三部分数据添加到堆中最简单的方法是将它们放入堆节点中。要删除任意节点，正如我们将看到的，你需要在堆中向上遍历，因此你需要一个父指针。我建议你使用弱引用，这样垃圾回收机制就能高效地处理你的堆。你可以使用我们在第 10 章中实现的 `WeakRefProperty` 来辅助引用计数垃圾回收，当我们添加父指针时：

```python
def rank(node):
    if node is None:
        return 0
    else:
        return node.rank

class Node(object):
    parent = WeakRefProperty()
    def __init__(self, key, value, priority, left=None, right=None):
        self.key = key
        self.value = value
        self.priority = priority
        self.left = left
        self.right = right
        self.rank = rank(right) + 1
        self.parent = None
        if left is not None:
            left.parent = self
        if right is not None:
            right.parent = self
```

**练习：** 更新你的左偏堆实现，将键、值和优先级放入节点中，更新从键到节点的映射，并使所有现有方法通过查看节点的优先级（而不是像以前那样查看值）来工作。

为了保持键映射表是最新的，我建议将节点构造包装在一个方法中。如果你只通过该方法创建节点，那么很容易确保表的键始终指向你使用该键的节点——当然，如果你有多个具有相同键的节点，这将不起作用，但我们不允许这样做：

```python
def make_node(self, key, value, priority, left=None, right=None):
    node = Node(key, value, priority, left, right)
    self.key_map[key] = node
    return node
```

你仍然需要记得在删除根节点时从表中删除一个键，但你可以在那里显式地处理它。对堆的这些更改不会影响操作的运行时间。有一个常数时间的表查找（假设你使用 Python 的 `dict` 类，它实现为哈希表），并且所有操作都一样。

在你更新了整个堆之后，剩下的任务是删除和更新优先级。如果我们能高效地删除，我们也能高效地更新优先级——我们删除现有值并插入一个新值：

```python
def updated_priority(self, key, priority):
    value = self.key_map[key].value
    self.delete_key(key)
    self.add(key, value, priority)
```

这就是我们将在这里做的。如果我们像对二叉堆那样尝试向上和向下修复值，我们将无法控制运行时间。左偏堆在右侧较短，但在其他路径上可能任意长，因此用这种方法我们能保证的最好结果是 *O*(*n*) 操作。然而，我们可以在对数时间内删除。如果有一个我们想要删除的节点，我们可以移除它，并用其两个子节点合并的结果来替换它。堆属性将得以维持，因为合并后的树的根小于其新的父节点，但右路径上的不变量可能被违反，必须修复。我们不知道合并后的树是缩小还是增长；它可能根据合并结果朝任一方向发展，因此在修复堆时我们需要考虑许多情况。我们可以通过不立即放入合并后的树，而是先修复它，来避免大部分情况。考虑图 17-7，其中灰色节点代表我们要删除的节点。我们将剪掉整个子树，将其兄弟节点作为父节点的左子树，并将子树 *a* 和 *b* 放在一边供以后使用。我们将从这里开始修复整个左偏不变量，完成后，我们将结果与 *


# 创建表格和比特序列（如果尚未存在）

# 已存在
bits = bits if bits is not None else []
table = table if table is not None else {}
if tree.letter is not None:

# 当前处于叶子节点
bit_encoding = ''.join(bits)
table[tree.letter] = bit_encoding
return table
else:
bits.append('0')
build_table(tree.left, bits, table)
bits.pop()
bits.append('1')
build_table(tree.right, bits, table)
bits.pop()
return table

## 并逐字母对字符串进行编码：

```python
def encode(tree, string):
    table = build_table(tree)
    bits = [table[x] for x in string]
    return ''.join(bits)
```

## 要解码一个字符串，需要沿着树向下移动，直到找到叶子节点（包含字母的节点），输出该字母，然后返回根节点：

```python
def decode(tree, bit_string):
    node = tree
    string = []
    for bit in bit_string:
        if bit == '0':
            node = node.left
        if bit == '1':
            node = node.right
        if node.letter is not None:
            string.append(node.letter)
            node = tree
    return ''.join(string)
```

## 正是在构建树的时候，堆（heap）就派上了用场。你可以创建一个初始堆，其中包含每个字母的出现次数，以及包含该字母的叶子节点。出现次数最少的字母将具有最高优先级，但我们要自底向上构建树，所以这正是我们需要的。现在，你反复取出两棵树并将它们合并，赋予新树的优先级是子树中出现次数之和。正是因为我们需要使用计数之和，所以我们将计数和树都作为值存储在堆中（如果 `delete_min()` 同时返回优先级和存储在堆中的值，那么我们可以从那里获取它，但我们实现的堆并非如此）。当你以这种方式构建哈夫曼树时，出现频率较低的字母会位于树的底部，而出现频率较高的字母则更靠近根节点：

```python
from collections import Counter
def build_huffman_tree(string):
    # 计算每个字母的出现次数
    counts = Counter(string)

    # 现在构建优先队列

    # （仅使用字母作为键）
    queue_input = []
    for letter, count in counts.items():
        queue_input.append((
            # 键（未使用）
            letter,
            # 值——（计数，叶子树）
            (count, HuffmanTree(letter = letter)),
            # 优先级
            count
        ))
    heap = HeapMap(queue_input)

    # 从堆中构建哈夫曼树
    while True: # 我们从循环中显式返回
        left_count, left = heap.delete_min()
        if heap.is_empty():
            return left
        right_count, right = heap.delete_min()
        print(left, right)
        heap.add(
            # 键——我们不使用它
            None,
            # 值
            (left_count + right_count,
             HuffmanTree(left, right)),
            # 优先级
            left_count + right_count
        )
```

