# 我们必然处于情况 2
node.sibling.colour = RED
if node.parent.is_red:
node.parent.colour = BLACK
return # 完成
else:
node.parent.colour = BLACK
node = node.parent
continue
```

我选择以与图中不同的顺序来匹配这些情况，因为我发现使用这个顺序更容易判断我们处于哪种情况——这样我们可以利用一次测试中获得的信息来指导后续判断——但除此之外，这只是对图中转换规则的简单翻译。然而，图中没有显示但我们在实现中必须处理一个问题。我们正在操作的节点可能是空树，并且只有一个空树。这意味着，如果旋转操作涉及空树，那么它的父节点将会改变。因此，我在转换之前获取节点的父节点，并在旋转之后重新设置它，这样我们就能在处理完每种情况后继续重新平衡。你可以通过每次需要时都创建单独的空树来避免这个问题，但这会使树的空间复杂度翻倍。
在一个函数中重置父节点引用几次，相比于花费两倍于我们所需的内存，是一个很小的代价。
删除元素的内容就这些了。

最终集合类

作为本章的收尾，我们也将红黑搜索树封装到一个集合类中。
它看起来与上一章的搜索树非常相似。我们为树使用一个虚拟根节点，以确保所有真实节点都有一个父节点，并在其中放入一个“大于一切”的值，这消除了操作中的特殊情况。真正的搜索树将始终位于虚拟节点的左子节点中（当然，这违反了黑色不变量，因为右节点通常比左节点小得多），但它毕竟只是一个虚拟节点。拥有虚拟节点也意味着我们的操作始终有一棵树可用，尽管它可能是空的，因此在那些我们可能需要在根节点处解决不变量的操作中，我们总是可以将虚拟节点的左子树涂成黑色。那里有一棵树；它永远不会是 `None`，即使它碰巧是空的，我们仍然可以将其涂成黑色而不会破坏任何东西：

```
def tree_iter(node):
if node is EMPTY_TREE:
return
yield from tree_iter(node.left)
yield node.value
yield from tree_iter(node.right)
class Greater(object):
def __lt__(self, other):
return False
def __eq__(self, other):
return False
def __gt__(self, other):
return True
class RedBlackSearchTreeSet(object):
def __init__(self, seq = ()):
self.tree = Tree(Greater(), BLACK)
for value in seq:
self.add(value)
def add(self, val):
insert(self.tree, val)
self.tree.left.colour = BLACK
def remove(self, val):
remove(self.tree, val)
self.tree.left.colour = BLACK
def __iter__(self):
return tree_iter(self.tree.left)
def __contains__(self, element):
return contains(self.tree, element)
def __repr__(self):
return 'RedBlackSearchTreeSet(tree_iter(' + \
repr(self.tree.left) + '))'
```

一种摊销分析

当我们插入和删除时，花费 *O*(log *n*) 时间，但我们可以将此时间分解为两部分：一部分是查找需要插入或删除节点位置的时间，即树中的对数时间搜索；另一部分是恢复红黑不变量所花费的时间。如果树是平衡的，查找位置的时间不可能低于对数时间，但之后修复树的时间可能更少。通过对操作进行详细分析，我们可以证明我们确实花费了更少的时间；只要我们使用图 15-7 和图 15-9 中的规则，恢复不变量所花费的摊销时间为常数。
这个论证比我们之前看到的稍微复杂一些，需要一个势函数。这里的想法是为树的当前状态分配一个势，使得势永远不会变为负值。对于每个操作，我们计算势的变化量。如果在我们执行的所有操作中，势的增加量不能超过一个固定值，那么它的减少量也不会超过这个值，因为它不能变为负值，所以一旦我们有了这个函数，目标就是确保增加是有限的。
我们将为黑色节点分配一个势：一个有一个红色子节点和一个黑色子节点的黑色节点势为 0，一个有两个黑色子节点的黑色节点势为 +1，一个有两个红色子节点的黑色节点势为 +2。所有我们每个操作只执行一次的转换只能增加常数量的势，将这些操作导致的势增加限制在 *O*(*n*)。我们需要详细检查的是那些在每次插入和删除中可能执行多次的转换，并且我们需要证明对于这些转换，势会减少。这些转换是插入的情况 1 和删除的情况 2。
考虑插入转换中的情况 1。`z` 节点的势为 +2，因为它是黑色且有两个红色子节点。节点 `y` 和 `w` 的势为 0，因为它们是红色节点。`w` 的子节点必须是黑色的，因为它是红色的，我们在改变它时必须记住这一点。我们不修改其他终端节点的颜色，因此我们无法改变那里的任何势。当我们把 `z` 涂成红色并将其子节点涂回黑色时，我们移除了 -2 的势。当我们把 `w` 涂成黑色时，我们增加了 +1——它是红色的，所以它的子节点必须是黑色的——这使我们在应用该情况时总共减少了 -1。当势在减少时，我们执行的次数不可能超过我们增加的势，对于 *n* 次操作来说是 *O*(*n*)，前提是删除情况不增加势。
现在考虑删除的情况 2，并假设 `y` 是黑色的。如果不是，我们终止更新，所以该规则每次删除只能运行一次，因此每次删除只能增加常数量的势。`y` 的势为 +1，因为它有两个黑色子节点，`w` 的势也为 +1，原因相同。当我们把 `w` 涂成红色时，我们从 `y` 移除了 -1 的势，从 `w` 移除了 -1 的势，因此执行此转换会使势减少 -2。
我们得出结论，对于插入和删除，树转换的次数都是常数，插入最多两次，删除最多三次，而颜色变化的次数是摊销常数。因此，重新平衡是快速的；与普通搜索树相比，我们并没有付出太多开销。我们得到一棵平衡树，其到叶节点的路径最多相差两倍，因此与完美平衡的树相比，对于所有需要在树中搜索的操作，我们最多花费 2 log[2] *n*。所以我们可以说，对于常数量的工作，我们达到了完美搜索树两倍以内的性能。

脚注

16. 栈与队列

本章将探讨另外两种抽象数据结构：*栈* 和 *队列*。我们已经在不知不觉中实现了它们，所以我们不会花太多时间在这上面，而是探讨能用它们做什么。

栈需要的操作如下：

*   你可以将一个元素 *压入* 栈。
*   你可以获取你最近压入的元素。
*   你可以从栈中 *弹出* 一个元素，这意味着你移除最近压入的元素。获取并移除栈顶元素通常一起使用，因此为了简化这种使用模式，我们希望 *pop* 返回它删除的元素。
*   你可以检查栈是否为空。

对于队列：

*   你可以 *入队* 一个元素。
*   你可以获取 *队首* 元素，即队列中存在时间最长的元素。
*   你可以 *出队* 一个元素，这意味着你移除队列中存在时间最长的元素。获取并移除队首元素通常一起使用，因此为了简化这种使用模式，我们希望 *dequeue* 返回它删除的元素。
*   你可以检查队列是否为空。

利用我们在第 13 章开发的序列数据结构，我们拥有了除一个之外的所有所需操作；我们只需要重命名它们。我们可以通过实现包含这些操作的混入类来做到这一点。回顾第 12 章，混入是那些实现方法以扩展另一个类但自身不持有数据的超类。要将一个类的接口更改为另一个，我们通常可以编写混入，在一种抽象数据结构和另一种之间进行转换。使用混入，我们可以实现从序列到栈或队列的转换，并将其与任何序列类一起使用。

我们最终实现的序列提供了以下操作，我们现在可以利用它们：

*   在序列的前端或后端添加一个元素。
*   获取序列前端或后端的元素。
*   移除序列前端或后端的元素。

我们拥有的两种实现并没有以相同的效率实现这些操作，但如果我们只关心抽象数据结构的接口，那并不重要。我们可以像这样将栈接口添加到序列中：

```
class EmptyStack(Exception):
pass
class StackMixin(object):
def push(self, x):
self.append(x)
def top(self):
try:
return self.get_last()
except IndexError:
raise EmptyStack()
def pop(self):
try:
x = self.get_last()
self.remove_last()
return x
except IndexError:
raise EmptyStack()
```

我为序列为空的情况添加了一个新的异常——否则我们会得到一个 `IndexError`，这对于说明栈操作出了什么问题没有提供足够的信息。混入提供了我们所需的大部分操作，但没有提供检查栈是否为空的测试。我们没有将该操作放入序列中，因此不能在混入中使用它。现在，我们可以通过访问最后一个元素并捕获 `IndexError`（如果序列为空）来获得该操作，但使用异常而不是显式测试效率较低，而且坦率地说也不够优雅。我们可以将该操作添加到序列接口中。这可能是最好的解决方案，因为测试序列是否为空取决于序列的底层实现。或者，我们可以在组合序列操作和混入时添加该操作：

```
class Stack(StackMixin, DoublyLinkedListSequence):
def is_empty(self):
return self.first.next == self.last
```

或者

```
class Stack(StackMixin, ListSequence):
def is_empty(self):
return len(self.sequence) == 0
```

在这里，我们从混入中获取操作，从序列实现中获取它们所需的序列操作，并在生成的类中添加一个依赖于实现的操作。根据经验，如果你在将底层实现适配到另一个抽象数据结构时需要处理其细节，你应该优先将该操作添加到其接口中。否则，你就是在依赖一个未来可能更改的类的表示。如果发生这种情况，该类中的所有操作都会被更新，但更新该类的程序员很可能不知道你在另一个不密切相关的类中严重依赖现有实现。
然而，这并不总是最方便的方法。如果你有许多序列的实现，但只想将其中几个用作栈，也许是因为只有少数几个能为你提供高效的操作实现，你不想遍历所有实现来为你新的抽象数据结构添加一个额外的操作。对此，我要补充一点，如果你只计划使用*一个*其他类来实现你的抽象数据结构，那么使用混入也没有意义——只需从该类继承并添加额外的操作即可。如果你以后想尝试不同的替代方案，你总是可以在那时提取操作并将它们放入混入中。
我不想回到我的序列代码（一直追溯到第 13 章）去更新类，所以我就在这里添加了操作。队列也需要相同的操作，当你发现自己需要某样东西超过一两次时，你应该始终考虑是否到了修改现有代码以避免重复的时候。我在这里也不会这样做——但请记住这个选项。

关于 `is_empty()` 操作的最后一个评论与抽象数据结构无关，而是与 Python 代码通常的样子有关。我们经常会编写从栈中弹出元素直到其为空的代码，我们可以编写一个像这样的循环：

```
while not stack.is_empty():
...
```

然而，大多数 Python 的数据结构会将空结构视为 `False`，非空结构视为 `True`，因此人们可能期望能够编写：

```
while stack:
...
```

我们可以通过定义 `__bool__()` 方法来告诉 Python 如何将对象解释为布尔值，对于我们的栈（和队列），我们可以定义：

```
def __bool__(self):
return not self.is_empty()
```

我们之前没有为数据结构费心，因为我们通常不会像这样将它们与 `while` 循环一起使用，但对于栈和队列来说，这是典型的使用模式，所以在这里这样做是有意义的。
操作复杂度如何？由于我们处理的是序列的末端，双向链表和 `list` 实现都具有常数时间的操作。如果我们使用序列的开头，那么对于双向链表来说操作仍然是常数时间，但对于 `list` 实现，压入和弹出将是线性时间操作。

对于队列抽象数据结构，我们也可以编写一个旨在扩展序列的混入：

```
class EmptyQueue(Exception):
pass
class QueueMixin(object):
def enqueue(self, x):
self.prepend(x)
def front(self):
try:
return self.get_last()
except IndexError:
raise EmptyQueue()
def dequeue(self):
try:
x = self.get_last()
self.remove_last()
return x
except IndexError:
raise EmptyQueue()
def __bool__(self):
return not self.is_empty()
class Queue(QueueMixin, DoublyLinkedListSequence):
def is_empty(self):
return self.first.next == self.last
```

我只从双向链表创建了一个队列类，因为这里我们得到的是常数时间操作，但使用 `list` 实现的 `enqueue()` 操作是线性时间。在这里，扩展 `DoublyLinkedSequence` 类来获得队列会更简单，但我向你展示这个解决方案是为了让栈和队列之间保持对称。
正如你所见，这两种数据结构非常相似（这就是为什么我把它们放在同一章），它们唯一的区别在于你将元素插入结构后取出它们的顺序。队列提供先进先出（FIFO）顺序，而栈提供后进先出（LIFO）顺序。但是，也许并不奇怪，这在我们如何使用它们以及哪些应用程序需要哪一种方面产生了巨大差异。
**练习：** 有一种称为 *双端队列* 的通用队列。它允许你在队列的两端添加、检查和移除元素。编写一个混入，添加用于访问最近添加元素的操作。

从头构建栈和队列

当然，如果你的代码中还没有序列，仅仅为了获得一个栈或队列而实现它们就有点大材小用了。它们很容易从头实现，所以在进入应用之前，让我们先尝试一下。

一个 `list` 已经拥有我们实现栈所需的操作；它们只是名字不对。如果你像我们在前面的混入中那样使用 `list` 的末端，压入被称为 `append()`，弹出被称为 `pop()`（该方法接受一个参数来指定要移除并返回哪个元素，但如果没有参数，则默认为列表中的最后一个元素），我们可以通过检查其长度是否为零来测试列表是否为空。因此，一个简单的栈实现是：

```
class Stack(object):
def __init__(self):
self.stack = []
def push(self, x):
self.stack.append(x)
def top(self):
try:
return self.stack[-1]
except IndexError:
raise EmptyStack()
def pop(self):
try:
return self.stack.pop()
except IndexError:
raise EmptyStack()
def is_empty(self):
return len(self.stack) == 0
def __bool__(self):
return not self.is_empty()
```

除非你想在你的程序中探索多个栈实现，否则最简单的方法是直接使用 `list` 类的操作，而不必担心它们的名称。在实践中，在 99.99% 需要栈的情况下，你都会这样做。但是通过前面的类，我们有了一个合适的栈接口。

用 `list` 实现队列的问题在于，我们只在列表的末端有常数时间操作，而在开头没有。但是有一个技巧可以将这种数据结构变成队列。如果你只有单向链表，并且在链表开头有常数时间操作而在其他地方没有，你也可以使用同样的技巧。这个技巧是使用两个列表，一个用于添加，一个用于移除。当你入队时，你将其添加到其中一个列表的末端，该末端访问效率高。当你访问队首或出队一个元素时，你在另一个列表的末端操作，该末端访问效率高。要使此方法生效，唯一需要做的事情是，每当出队列表为空时，就将入队列表中的元素移动到出队列表中。当发生这种情况时，你取出第一个列表中的所有元素，反转它们，然后将它们放入另一个列表。你反转它们，这样你就可以从高效的末端访问它们：

```
class Queue(object):
def __init__(self):
self.front = []
self.back = []
def is_empty(self):
return len(self.front) == 0 and \
len(self.back) == 0
def __bool__(self):
return not self.is_empty()
def enqueue(self, x):
self.back.append(x)
def move_list(self):
if len(self.front) == 0:
self.front = self.back
self.front.reverse()
self.back = []
def front(self):
if self.is_empty():
raise EmptyQueue()
self.move_list()
return self.front[-1]
def dequeue(self):
if self.is_empty():
raise EmptyQueue()
self.move_list()
return self.front.pop()
```

不涉及将元素从一个列表移动到另一个列表的操作显然是常数时间的——我们明确地在列表的末端操作，那里我们有常数时间操作。有问题的部分是我们需要复制和反转列表的时候。这需要线性时间。然而，我们可以这样分析运行时间：每当我们需要反转一个列表并且它有 *n* 个元素时，需要 *n* 次操作；但是，只有当我们入队了 *n* 个元素时，列表中才会有 *n* 个元素。如果我们假设每个入队操作花费两次“计算”，那么我们用一次“计算”进行常数时间的入队，并将另一次存入银行。当我们必须复制 *n* 个元素时，我们在银行里有 *n* 次计算来支付它。每个操作不是常数时间的，但每当我们完成了 *n* 次操作，我们使用的计算次数不会超过 2*n*。因此，在所有 *n* 次操作上摊销，每个操作花费常数时间。

![../images/511167_1_En_16_Chapter/511167_1_En_16_Fig1_HTML.png](img/511167_1_En_16_Fig1_HTML.png)

图 16-1
队列的内存布局

当然，这不是实现队列的唯一方法。如果你只有一种数据结构允许你只从一个端点访问元素，这只是一种优雅的方法。另一种方法，如果你有像列表这样支持随机访问元素的数据结构（但移除中间元素代价高昂），就是将元素布局在连续内存中，就像我们对列表所做的那样，并使用两个索引来标识队列的前端和后端。它可能看起来像图 16-1 中的列表。当你想入队时，你将元素放在索引 `back` 处并递增它。当你想获取队首元素时，它在索引 `front` 处，如果你想出队，就递增该索引。

一个直接的实现可能如下所示：

```
class Queue(object):
def __init__(self, capacity = 10):
self.data = [None] * capacity
self.front_idx = 0
self.back_idx = 0
def is_empty(self):
return self.front_idx == self.back_idx
def __bool__(self):
return not self.is_empty()
def enqueue(self, x):
self.data[self.back_idx] = x
self.back_idx += 1
def front(self):
if self.is_empty(): raise EmptyQueue()
return self.data[self.front_idx]
def dequeue(self):
val = self.front()
self.front_idx += 1
return val
```

队列有一个我们从一开始就设定的容量，这当然会成为一个问题。如果我们有无限的空间可以使用，并且永远不必担心浪费它，这将是一个很好的解决方案。但事实并非如此。我们将分两步处理这个问题。

首先，让我们考虑当队列的后端到达我们拥有的内存末尾，但我们出队了元素，因此在列表开头有空闲内存时会发生什么。我们不想浪费列表前端的内存；如果我们这样做，最终可能会完全耗尽内存。所以我们想重用它。有一个简单的技巧：当你更新索引时，使用列表大小的模数。它有点像吃豆人；当你到达屏幕的一侧时，你从左侧继续。当后端索引达到列表大小时，它不会得到大小作为其值；它得到零，因为 *n*。当我们到达末尾时，我们环绕索引；见图 16-2。如果你总是在到达末尾时环绕，只要有任何空闲空间可以放置元素，你就可以继续入队。

![../images/511167_1_En_16_Chapter/511167_1_En_16_Fig2_HTML.png](img/511167_1_En_16_Fig2_HTML.png)

图 16-2
使用索引模列表大小进行环绕

为了实现这一点，我们只需要对实现进行一些更改：

```
class Queue(object):
def __init__(self, capacity = 10):
self.data = [None] * capacity
self.used = 0
self.front_idx = 0
@property
def capacity(self):
return len(self.data)
@property
def back_idx(self):
return (self.front_idx + self.used) % self.capacity
def is_empty(self):
return self.used == 0
def __bool__(self):
return not self.is_empty()
def enqueue(self, x):
self.data[self.back_idx] = x
self.used += 1
def front(self):
if self.is_empty(): raise EmptyQueue()
return self.data[self.front_idx]
def dequeue(self):
val = self.front()
self.front_idx = (self.front_idx + 1) % self.capacity
self.used -= 1
return val
```

主要的变化是索引更新，我们使用 `% self.capacity` 来环绕它们。我使用了一个属性来表示容量，以使代码更易读，但它只是底层列表的长度。我还添加了一个 `self.used` 属性来跟踪列表中有多少个元素。当我们像这样环绕时，我们不能通过检查前端和后端是否指向同一个元素来测试列表是否为空；这在列表为空和已满时都会发生。`self.used` 参数帮助我们区分这两种情况。

现在我们有了 `used`，我们可以从中计算 `back_idx`。我们不想表示冗余信息——我们可能会更新一些信息而忘记其他信息——所以与其存储 `back_idx`，不如将其设为计算属性。

![../images/511167_1_En_16_Chapter/511167_1_En_16_Fig3_HTML.png](img/511167_1_En_16_Fig3_HTML.png)

图 16-3
调整队列大小

`self.used` 参数也将帮助我们完成解决方案的最后一步。当我们想要入队到一个已满的列表时会发生什么？在这里，我们必须分配一个新列表，就像我们向一个已满的 Python 列表追加元素时一样。这稍微复杂一些，因为我们需要保持元素的顺序。但考虑图 16-3。当我们填满列表时，队列前端的元素是从前端索引到列表末尾的那些，然后环绕，再从列表开头到前端索引。我们可以像那样复制它们。然后我们可以使用索引零作为我们更新的前端索引，使用元素数量作为更新的后端索引，并在后端索引的右侧为新元素留出空间。如果我们每次调整大小时将大小加倍，我们用于列表的摊销论证也将适用于我们的队列。

完整的实现如下所示：

```
class Queue(object):
def __init__(self, capacity = 10):
self.data = [None] * capacity
self.used = 0
self.front_idx = 0
@property
def capacity(self):
return len(self.data)
@property
def back_idx(self):
return (self.front_idx + self.used) % self.capacity
def is_empty(self):
return self.used == 0
def __bool__(self):
return not self.is_empty()
def resize(self):
self.data = self.data[self.front_idx:] + \
self.data[:self.front_idx] + \
[None] * self.used
self.front_idx = 0
def enqueue(self, x):
if self.used == self.capacity:
self.resize()
self.data[self.back_idx] = x
self.used += 1
def front(self):
if self.is_empty(): raise EmptyQueue()
return self.data[self.front_idx]
def dequeue(self):
val = self.front()
self.front_idx = (self.front_idx + 1) % self.capacity
self.used -= 1
return val
```

当然，如果空闲空间太多，你可能还想缩小队列。例如，当它只有四分之一满时，你可以这样做。复制剩余元素需要更多的簿记工作，但对于热心的学生来说，这将是一个有趣的练习。
如果你需要在 Python 程序中使用队列，你不需要自己实现。在 `collections` 模块中，`deque` 类为你提供了一个双端队列。根据定义，双端队列也是一个队列。使用免费提供的队列，而不是自己构建——但如果你发现自己处于需要队列却没有的情况下，你现在知道如何实现一个了。

表达式栈与栈机器

当我们开发算法时，我们以 RAM 模型来思考，其中我们的数据在某个内存空间中浮动，我们可以对其执行操作。这是一个很好的心智模型，但只有在我们不考虑低级计算在哪里完成时，它才有效。忽略具有多级缓存等的内存层次结构；这不是我要说的。我的意思是，真正低级的计算在哪里完成？比如两个数相加？在计算机中，这是在 CPU（或在特定情况下是 GPU）中完成的。当你想要将 RAM 中的两个数相加时，计算机首先必须将它们取到 CPU 中，然后它可以进行计算，最后，它可以将结果放回你想要的位置。我想到的是 CPU 内部这种低级别的计算。
在所有现代架构中，CPU 包含许多所谓的寄存器，你可以在其中存储计算机字并对其进行操作。要运行一个程序，你需要指定你的数据进入哪些寄存器，你使用哪些寄存器作为操作的输入，以及输出到哪里。并且并非所有寄存器都是平等的；有些在某些操作上可能比其他更高效。这真是一场噩梦，但编程语言将其抽象化并为你处理。你不太可能需要自己管理这个，如果你最终需要它，你需要阅读远超本书主题的内容。
寄存器以及 CPU 对它们做什么也不是我真正想在本节讨论的；相反，我想讨论一种称为 *栈机器* 的低级计算的替代模型。在这里，所有局部内存都由一个栈处理，计算通过从栈中弹出操作数并将结果放回栈中来完成。你可以在硬件中构建栈机器，但人们不再这样做了；他们曾经这样做过，但不再做了——基于寄存器的机器更快。但是栈机器仍然非常活跃，只是在 *虚拟机* 中以软件形式实现。
许多现代编程语言使用栈机器作为其底层计算模型，包括 Python，如果你使用 CPython 实现（你很可能使用，因为它是默认的 Python 实现）。自然地，基于软件的栈机器必须在基于寄存器的硬件上运行，所以最终，一切都在基于寄存器的 CPU 上运行，但栈机器为编程语言增加了一层抽象。将高级代码翻译成栈机器更容易，然后另一个程序可以在硬件上模拟栈机器，或者将代码翻译到最后一步。
Python 中有几个栈在起作用。我们已经讨论过函数的调用栈。用于低级计算的求值栈是另一个独立的栈。我们现在将构建我们自己的——诚然，用于比 Python 简单得多的表达式。我们将考虑简单的算术表达式。
正如我已经提到的，栈机器背后的思想是，我们将操作的操作数压入栈，然后执行操作，该操作从栈中获取操作数并将结果放回栈中。以表达式 2 + 4 – 2 为例。我们有一个加法，操作数为 2 和 4，然后我们将结果减去 2（我们从左到右计算这些运算符，所以 2 + 4 – 2 总是表示 (2 + 4) – 2，尽管在这种情况下无关紧要）。要在栈上计算它，我们会压入 2，然后压入 4，应用 +，它会弹出 4 和 2，并将 2 + 4 放回栈中。然后我们会将 2 压入栈并应用 –，它会取两个栈顶元素并相减。有一种与栈机器紧密匹配的表达式表示法，称为 *后缀* 或 *逆波兰* 表示法。在这种表示法中，相同的表达式将写成 `2 4 + 2 -`。当你看到一个数字时，你将其压入栈；当你看到一个运算符时，你将其应用于栈顶元素。如果你年纪够大，你会记得一些计算器使用这种表示法。PDF 文件格式的前身 PostScript 也使用了这种表示法。它们是栈机器，而逆波兰表示法实际上是栈机器的编程语言。
在许多方面，这种表示法比你习惯的算术表示法更好。它直接告诉你如何计算一个表达式，而不会对运算符优先级或括号的需要产生任何混淆。运算符顺序为你提供了所需的所有信息。例如，表达式 `2+5*6`，由于运算符优先级，我们将其解释为 `2+(5*6)`，在逆波兰表示法中为 `2 5 6 * +`。你明确地先乘 5 和 6，然后再将 2 加到结果上，因为 `*` 在 `+` 之前。如果你想要 `(2+5)*6`，你写成 `2 5 + 6 *`。表达式 `1-2-3` 是 `1 2 - 3 -`，而表达式 `1-(2-3)` 是 `1 2 3 - -`。这种表示法有一个你不能直接做的事情，那就是使用相同的符号 `-` 作为一元和二元运算符。如果你写 `4 2 - ...`，它是指你想用 `4 -2 ...` 做某事，还是指你想用 `(4-2) ...` 做某事？使用这种表示法，你必须为 `-` 的每个版本选择一个符号。在接下来的实现中，我使用 `~` 表示一元减号，使用 `-` 表示二元减法。

我想让我们编写一个函数 `calc()`，它接受一个逆波兰表示法的表达式作为输入，并计算结果。要计算 `1-2-3`，我们应该这样调用它：

```
calc(1, 2, '-', 3, '-')
```

对于 `1-(2-3)`，我们应该这样调用它：

```
calc(1, 2, 3, '-', '-')
```

你可能能算出对于 `(2+5)*6` 需要如何调用它。我将像这样实现它（其中 `ops` 表将在后面解释）：

```
class MalformedExpression(Exception):
pass
def calc(*expressions):
try:
eval_stack = Stack()
for expr in expressions:
if expr in ops:
opsexpr
else:
eval_stack.push(expr)
result = eval_stack.pop()
except EmptyStack:
raise MalformedExpression()
if not eval_stack.is_empty():
raise MalformedExpression()
return result
```

`*expressions` 参数的存在是为了我们可以像前面那样用表达式调用 `calc()`。否则，我们需要将表达式作为列表或元组提供，而这样（稍微）更容易。一旦我们有了表达式，我们创建一个栈并依次遍历每个表达式。我将创建一个表 `ops`，其中包含运算符。如果表达式是其中之一，我获取一个我已存储在表中的函数并应用它。它将通过弹出其输入并压入其输出来更新栈。如果它不是运算符，我假设它是一个数字，并将其压入栈。一旦我完成了计算，栈上应该只剩下一个表达式——表达式求值的结果。如果不是，我抛出一个异常，因为出了问题。如果我们意外地遇到了空栈，我将 `EmptyStack` 异常转换为 `MalformedExpression`，这对于求值表达式更相关。
**练习：** 仔细阅读该函数并确保你理解它在做什么。代码有点紧凑，但这只是因为我将一些复杂性隐藏在了我的 `ops` 表中的函数里。

我们从 `ops` 中获取的函数应该处理栈——弹出它们的输入并压入它们的输出——以及算术运算。我们可以像这样实现一些：

```
def add(stack):
b = stack.pop()
a = stack.pop()
stack.push(a + b)
def sub(stack):
b = stack.pop()
a = stack.pop()
stack.push(a - b)
def mul(stack):
b = stack.pop()
a = stack.pop()
stack.push(a * b)
def div(stack):
b = stack.pop()
a = stack.pop()
stack.push(a / b)
def unary_minus(stack):
a = stack.pop()
stack.push(-a)
ops = {
'+': add,
'-': sub,
'*': mul,
'/': div,
'~': unary_minus
}
```

注意，对于二元运算符，我们在第一个参数之前弹出第二个参数。我们在弹出第二个操作数之前压入操作的第一个操作数，所以我们需要以相反的顺序取出数字。
**练习：** 尝试计算几个逆波兰表示法的表达式。例如，我们传统算术表示法中的 `- ((2 + 3) * 2)` 转换为栈机器操作将是 `calc(2, 3, '+', 2, '*', '~')`。

这些操作中有很多样板代码。如果你只需要编写几个具有相似代码的函数，那从来都不是问题，但如果你发现自己编写了更多这样的函数，你就进入了想要自动化的领域。即使这是一个简单的样板代码，每次编写时都可能出错。如果所有操作都以相同的方式工作，我们应该提取它们共享的代码，并编写一个更通用的函数，我们可以用它们不同的代码进行参数化。这不是问题；我们知道如何编写一个参数化包装器的函数——我们在第 7 章中做了很多。我们可以像这样为二元和一元函数编写包装器：

```
def binary_op(op):
def wrap(stack):
b = stack.pop()
a = stack.pop()
stack.push(op(a, b))
return wrap
def unary_op(op):
def wrap(stack):
a = stack.pop()
stack.push(op(a))
return wrap
```

然后我们可以将我们的运算符包装在其中一个中，显式地：

```
def add(a, b):
return a + b
add = binary_op(add)
```

或者使用装饰器（回想一下，这只是与显式定义相同代码的语法糖）：

```
@binary_op
def sub(a, b):
return a - b
```

或者，如果我们不想为所有运算符编写函数——因为我们在第 7 章中看到的 `operator` 模块中已经有了它们——我们可以编写：

```
import operator
mul = binary_op(operator.mul)
div = binary_op(operator.truediv)
unary_minus = unary_op(operator.neg)
```

这就是我会停止泛化代码的地方。二元和一元运算符包装器之间没有太多共享，因此尽管编写一个处理任意数量参数的函数并不难，但我们最终可能会为通用解决方案编写比两个不同包装器更多的代码。然而——仅出于学习目的——我们可以想象我们的栈机器允许具有任意数量参数的更复杂的运算符。我们能处理像这样的通用情况吗？当然可以：

```
def operator(no_ops, func):
def eval(stack):
args = []
for _ in range(no_ops):
args.append(stack.pop())
args.reverse()
stack.push(func(*args))
return eval
```

**练习：** 同样仔细阅读这个函数。它做的事情并不非常复杂，但只用了几行代码就完成了，并且调用它得到的结果是对我们包装的原始函数的一个极好的抽象。

使用 `operator`，我们可以尝试向我们的栈机器添加一些列表操作。我们可以添加 `range()` 并使其成为一个三参数函数。（`range()` 函数实际上不是一个列表函数，而是产生一个作为迭代器工作的 `range` 对象——这并不重要。）我们在这里不能处理默认参数，所以我们必须固定参数的数量。如果你用三个参数调用 `range()`，它是范围的起始、结束和步长。我们可以添加 `list()` 作为一元运算符来将 range 对象转换为列表。我们还可以添加一个 `reversed` 运算符，它包装了 `reversed()` 函数。该函数不会给你一个反转的列表——它给你另一个作为迭代器工作的对象——但我们有 `list` 运算符来取回一个列表。尝试运行此代码以查看其效果：

```
ops['range'] = operator(3, range)
ops['list'] = operator(1, list)
ops['reversed'] = operator(1, reversed)
print(list(reversed(list(range(0, 10, 2)))))
print(calc(0, 10, 2, 'range', 'list', 'reversed', 'list'))
```

如果我们还想编写自己的函数，例如，制作 `range()` 和 `reversed()` 的列表版本，我们可以这样做：

```
def list_range(start, stop, step):
return list(range(start, stop, step))
def list_reversed(x):
return list(reversed(x))
ops['range'] = operator(3, list_range)
ops['reversed'] = operator(1, list_reversed)
print(calc(0, 10, 2, 'range', 'reversed'))
```

但在这里你可能会发现装饰器是更好的解决方案。我们不能编写带有两个参数的装饰器；它们总是用我们在它们下面定义的函数来调用，所以我们需要编写一个柯里化版本（见第 7 章）：

```
def operator(no_ops):
def wrapper(func):
def eval(stack):
args = []
for _ in range(no_ops):
args.append(stack.pop())
args.reverse()
stack.push(func(*args))
eval.__name__ = func.__name__
return eval
return wrapper
@operator(3)
def list_range(start, stop, step):
return list(range(start, stop, step))
@operator(1)
def list_reversed(x):
return list(reversed(x))
```

首先，我们告诉装饰器我们的操作需要多少个参数；然后我们给它我们想要包装的函数。在内部函数中，我们给内层函数与我们要包装的函数相同的名称，以保留我们使用装饰器创建的名称。

我们实际上可以做得更好一点。我们可以直接从函数中获取参数数量，假设所有参数都是位置参数，并且我们不依赖默认参数（我们的栈机器无论如何都无法处理）。我们在第 7 章中也看到了如何做到这一点，如果我们使用 `inspect` 模块中的 `signature()` 函数，我们可以从函数中提取它：

```
from inspect import signature
def number_of_arguments(f):
return len(signature(f).parameters)
def operator(func):
no_ops = number_of_arguments(func)
def eval(stack):
args = []
for _ in range(no_ops):
args.append(stack.pop())
args.reverse()
stack.push(func(*args))
eval.__name__ = func.__name__
return eval
@operator
def list_range(start, stop, step):
return list(range(start, stop, step))
@operator
def list_reversed(x):
return list(reversed(x))
```

但我们正在远离栈机器，进入内部函数和装饰器的领域。这些是我会用来实现栈机器的 Python 特性，但你不必那样做。关于栈机器，你只需要知道我们使用一个栈进行计算；首先，你将操作数压入栈，然后应用一个运算符，该运算符从栈中获取它们并将其结果压回栈。在栈机器上运行的程序总是采用后缀或逆波兰表示法，因此在语法和语言文法方面几乎不用担心。程序以一致的方式一次执行一个操作。
所以现在你知道如何编写你自己的栈机器了，你可以让它变得如你所愿的简单或复杂。每次你在 Python 中求值代码时，一个与我们刚刚实现的非常相似的栈机器正在执行计算。当然，运算符通常更复杂——有用于调用函数（使用单独的栈）或创建类的运算符——但本质是相同的。如果你愿意，你可以让你自己的栈机器变得如你所愿的复杂。

**练习：** 编写一个运算符 `call`，用于调用函数。一种方法可能是，当你遇到 `call` 运算符时，栈顶必须是一个函数，下一个是调用它所需的参数数量，然后是这些参数。这不是一个简单的问题，但一旦你弄清楚了，你应该能够在不到十行代码中实现这个运算符。完成后，你应该能够计算像这样的表达式：

```
def foo(x, y):
return x – y
calc(5, 6, 2, foo, 'call')
```

注意，这与我们之前实现的包装函数不同。在那里，我们在创建运算符时就知道需要多少个参数来调用被包装的函数。使用 `call` 运算符，你需要从栈中获取此信息。

如果你对 Python 如何使用求值栈感到好奇，你可以从 `dis` 模块获取它用于求值代码的栈代码。例如，如果你运行代码：

```
def f(x, y):
z = 3 * x + y
return z / (x + y)
import dis
dis.dis(f)
```

你将看到 Python 用于函数 `f()` 的代码。该代码将打印出以下指令列表：

```
2     0 LOAD_CONST         1 (3)
2 LOAD_FAST          0 (x)
4 BINARY_MULTIPLY
6 LOAD_FAST          1 (y)
8 BINARY_ADD
10 STORE_FAST         2 (z)
3    12 LOAD_FAST          2 (z)
14 LOAD_FAST          0 (x)
16 LOAD_FAST          1 (y)
18 BINARY_ADD
20 BINARY_TRUE_DIVIDE
22 RETURN_VALUE
```

`LOAD_CONST` 操作将一个常量压入栈。`LOAD_FAST` 将一个局部变量压入栈。所以前两个操作将常量 3 和变量 `x` 压入栈。然后操作 `BINARY_MULTIPLY` 将它们相乘。这计算了 `3 * x`。然后代码将 `y` 压入栈并将两个栈顶值相加，这给了我们栈顶的 `3 * x + y`，然后 `STORE_FAST` 将其存储在局部变量 `z` 中。这是函数 `f()` 中的第一条语句。
然后我们使用接下来的三个 `LOAD_FAST` 操作将 `z`、`x` 和 `y` 加载到栈上，将两个栈顶值相加得到 `x + y`（所以栈现在包含 `[z, x + y]`），然后使用 `BINARY_TRUE_DIV`，即 `/` 操作。这使得栈变为 `[z / (x + y)]`。`RETURN_VALUE` 指令返回栈顶。
当然，要运行一个 Python 程序，你需要比算术更复杂的操作。有用于调用函数或创建函数和类等的操作。但正如你可能从这个简单的例子中看到的，Python 的底层机制与我们刚刚自己开发的相同。

快速排序与调用栈

在第 9 章中，我们实现了 *快速排序* 算法，代码如下所示：

```
def partition(x, i, j):
pivot = x[i]
k, h = i + 1, j - 1
while k  pivot:
x[k], x[h] = x[h], x[k]
h -= 1
x[i], x[k - 1] = x[k - 1], x[i]
return k – 1
def qsort_rec(x, i, j):
if j - i <= 1:
return
k = partition(x, i, j)
qsort_rec(x, i, k)
qsort_rec(x, k + 1, j)
def qsort(x):
qsort_rec(x, 0, len(x))
```

我在第 8 章中告诉过你，函数调用涉及一个栈，我们在其中放置局部变量，并且递归之所以可能，正是因为有了这个栈。在本节中，我想让我们使用显式栈来实现快速排序算法。我们不会使用栈来调用 `partition()` 函数（也不会使用栈来求值任何算术运算），但对于所有递归调用，我们将压入和弹出函数参数。

看一下递归函数 `qsort_rec()`。它接受三个参数，`x`、`i` 和 `j`，所以这些是我们在处理栈帧时需要知道的参数。由于 `x` 是常量，如果我们在一个已经持有其引用的函数中处理算法，我们可以将其省略，这就是我们将要做的。这意味着我们的栈将保存表示为 `(i,j)` 对的区间。在第一个递归调用中，在 `qsort()` 中，我们调用 `qsort_rec()`，参数为 `i=0` 和 `j=len(x)`，这意味着我们压入的第一个栈帧是 `(0,len(x))`。然后，每次我们本应进行递归调用时，我们改为从栈中获取一个区间，如果它不为空（在这种情况下我们不会递归调用），我们对该区间进行分区，并将两个较小的区间压入栈：

```
def qsort(x):
stack = Stack()
```


# qsort_rec(x, 0, len(x))
stack.push((0, len(x)))
while stack:

# qsort_rec(i, j)
i, j = stack.pop()
if j - i <= 1:

# 离开循环体以进入

# 下一个栈帧
continue
k = partition(x, i, j)

# qsort_rec(x, i, k)
stack.push((i, k))

# qsort_rec(x, k + 1, j)
stack.push((k + 1, j))
```

就是这样，一个几乎微不足道的转换——从递归函数到使用显式栈的迭代函数。我不想让你误以为用显式栈替换调用栈总是这么简单，在接下来的两节中，我们将看到原因。但通常情况下，只要不需要递归调用的返回值，将递归解法转换为使用显式栈的解法是相对容易的。

为搜索树编写迭代器

在第 14 章中，我们将搜索树定义为带有左子节点和右子节点的节点：

```
class Node(object):
def __init__(self, value,
left = None,
right = None):
self.value = value
self.left = left
self.right = right
def __repr__(self):
return 'Node({}, left = {}, right = {})'.format(
repr(self.value),
repr(self.left),
repr(self.right)
)
```

对于所有节点，我们有一个不变条件：左子树的值小于节点中的值，右子树的值大于节点中的值。我们还编写了一个生成器来遍历树，按递增顺序返回值：

```
def tree_iter(node):
if node is None: return
yield from tree_iter(node.left)
yield node.value
yield from tree_iter(node.right)
```

现在，我们将实现自己的迭代器类来完成这项工作。当然，它不像生成器那么简单——语言为我们提供生成器是有充分理由的——但通过这种方法，我们避免了递归调用。如果你有一天发现自己身处一种没有生成器的语言中——大多数语言都没有——那么你总是可以使用这种新方法。

首先，回顾第 13 章，如果一个类定义了 `__iter__()` 和 `__next__()` 这两个方法，并且当没有更多元素可迭代时，`__next__()` 必须抛出 `StopIteration` 异常，那么这个类就实现了 Python 的迭代器接口。在进入正题之前，我们可以先搭建迭代器的样板代码：

```
class TreeIterator(object):
def __init__(self, tree):
self.tree = tree
def __iter__(self):
return self
def __next__(self):
raise StopIteration()
```

`__iter__()` 方法应该返回一个迭代器，当我们已经有一个迭代器时，这实际上总是返回 `self`。这里的 `__next__()` 方法表示我们已经完成了。

递归生成器的工作方式并不完全像递归函数，但我们可以尝试像对 `qsort()` 所做的那样，将 `tree_iter()` 函数转换为使用栈的形式。递归调用意味着将帧压入栈中，我们有一个循环来取出栈顶帧并处理它。如果我们需要 `yield` 一个值，我们可以返回它，因为栈会记住下次调用该方法时我们需要做什么：

```
def __next__(self):
while self.stack:
node = self.stack.pop()
if node is None:
continue # 返回到下一个栈帧
self.stack.push(node.left)
return node.value
self.stack.push(node.right)
raise StopIteration()
```

这几乎可行，但如果你运行它，你会注意到右子节点丢失了。如果你仔细研究这个方法，应该能看出原因：我们在将右子节点压入栈之前就返回了。在 `yield` 之后做一些事情对生成器来说是可行的，因为生成器会从你 `yield` 的地方继续执行，但当你 `return` 时就行不通了。`return` 之后的语句永远不会被执行。我们必须在返回之前将右子节点压入栈中：

```
def __next__(self):
while self.stack:
node = self.stack.pop()
if node is None:
continue # 返回到下一个栈帧
self.stack.push(node.left)
self.stack.push(node.right)
return node.value
raise StopIteration()
```

这也不行。我们得到了所有的值，但顺序不对。我们必须在递归调用右节点之前返回节点中的值，同时还要在返回之前将右子节点压入栈中。

好吧，那这样如何：我们不在看到节点时就立即返回它的值。我们可以先将它的左子节点压入栈，然后是它的值，最后是右子节点。这样，左子节点先被处理，然后是值，最后是右子节点，这听起来正是我们想要的。由于我们假设从栈中获取的是节点，而值不是节点，因此我们需要区分两者。别担心，我们可以检查从栈中获取的元素的类型。如果它是一个节点，我们就按节点处理；否则，我们将其视为应该返回的值。无论如何，你都不会有节点作为值的风险，因为节点没有顺序，所以它们一开始就不能进入搜索树。`None` 也是如此，我们用它来表示叶子节点。这些也不能作为搜索树中的值，因为 `None` 是无序的：

```
def __next__(self):
while self.stack:
x = self.stack.pop()
if x is None:
```


