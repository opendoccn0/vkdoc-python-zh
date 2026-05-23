# 14. 集合

从概念上讲，集合比序列更简单。我们之所以先讲序列，是因为我们可以用不同的方式实现集合，以使操作更高效，而其中一些实现比我们在上一章中制作的链表数据结构更复杂。

对于集合，我们可能想要许多操作，例如计算两个集合的并集或交集，但我们将坚持集合应具备的最小接口。我们希望能够向集合添加元素、删除元素，并测试元素是否已在集合中。使用 Python 的内置 `set` 类型，操作如下所示：

```
s = { 1, 2, 3 }
s.add(42)
s.remove(1)
2 in s
```

我们无法像初始化 Python 集合那样，用 `{ 1, 2, 3 }` 这样的表达式来初始化我们自己的集合。Python 自己的集合在语言中拥有特权地位。为了为我们的集合添加类似功能，我们将要求从序列器（基本上，任何有限序列的迭代器都可以）初始化它们。Python 的集合也可以处理这种情况，你可以使用以下代码创建包含元素 1、2 和 3 的集合：

```
s = set([1, 2, 3])
```

这里，序列是一个列表，但任何序列都可以，这也是我们对自己集合的要求。

最后，既然我们已经学会了如何制作迭代器，我们也希望为我们的集合制作迭代器，这样我们就可以像遍历内置集合一样遍历集合的元素：

```
for x in s:
    print(x)
```

然而，在开始之前，有一个问题需要解决，那就是两个对象相同意味着什么。当我们向集合中插入对象时，我们不希望有多个我们认为相同的对象的副本。对于前面使用的数字，这没问题，因为 Python 知道 2 等于 2，并且与 3 不同，但如果你想要一个由你自己定义的数据结构组成的集合，就不那么简单了。这是因为对象*标识*和*相等性*之间存在区别。

考虑我们在第 11 章中编写的 `Patient` 类。我在下面列出了它，但为了简洁起见，省略了 `__repr__()` 方法：

```
class Patient(object):
    def __init__(self, name, height, weight):
        self.name = name
        self.height = height
        self.weight = weight
```

现在，尝试运行这段代码：

```
henry = Patient("Henry", 173, 72)
george = Patient("George", 166, 89)
print(henry == george) # False
print(henry == henry) # True
print(henry == Patient("Henry", 173, 72)) # False
```

前两个比较可能符合你的预期，但最后一个可能令人惊讶。毕竟，我们将 `henry` 定义为与相等性测试右侧具有相同属性的患者。但实际上，它们是两个不同的对象。每次我们调用 `Patient()` 构造函数时，都会得到一个新对象，无论我们给它什么参数。仅仅因为两个对象具有相同的属性，并不意味着我们得到的是同一个对象。

如果你有两个对同一对象的引用，并通过一个变量修改它，另一个变量会看到这些更改。这是因为我们修改的是同一个对象，所以这是我们所期望的：

```
x = []
y = x
x.append(42)
print(y) # [42]
print(x == y) # True
```

但如果我们有对两个不同对象的引用，并且修改了其中一个，自然看不到另一个对象发生变化：

```
x = []
y = []
x.append(42)
print(y) # []
print(x == y) # False
```

我们之前已经多次看到这一点，这应该不足为奇。
你可以使用 `is` 测试两个变量是否引用同一个对象，当且仅当它们是同一个对象时，结果为真。

考虑这个例子：

```
print([] is []) # False
print([] == []) # True
```

我们使用 `[]` 创建了两个独立的列表对象，由于它们是不同的对象，`[] is []` 的结果为 `False`。不过这两个空列表是等价的，因此当我们用 `==` 比较它们时，我们并不是在问 Python 它们是否为同一个对象（它们确实不是），而是在问它们是否包含相同的元素。询问 `x is y` 与询问 `x == y` 之间存在巨大差异。

默认情况下，Python 在比较你的 `Patient` 对象时，会使用 `is` 运算符检查它们是否为同一个对象。但显然，在比较 `[] == []` 时它并没有这样做，因此一定有一种方法可以告诉 Python 如何判断一个元素是否等于另一个元素。确实存在这种方法：你需要实现 `__eq__()` 方法。对于 `Patient` 类，它可以写成这样：

```
class Patient(object):
    def __init__(self, name, height, weight):
        self.name = name
        self.height = height
        self.weight = weight
    def __eq__(self, other):
        return self.name == other.name and \
               self.height == other.height and \
               self.weight == other.weight
```

现在，你会得到 `henry` 和 `Patient("Henry", 173, 72)` 是相等的：

```
print(henry == Patient("Henry", 173, 72)) # True
```

对于我们的集合，我们将规定需要的就是这种类型的相等性。
根据我们用来实现集合的底层数据结构，还会有进一步的要求。抽象数据结构“集合”的接口并非完全由我们实现的操作来定义。这并不理想，但这是我们为效率必须付出的代价。不过，我们将从集合开始，其中相等性是对象的唯一要求（如果你希望相等性意味着对象相同，也可以使用默认行为）。

## 使用内置列表的集合

内置的 `list` 已经具备了构建抽象数据结构所需的操作，实现可以如下所示：

```
class ListSet(object):
    def __init__(self, seq = ()):
        self.data = list(seq)
    def add(self, element):
        self.data.append(element)
    def remove(self, element):
        self.data.remove(element)
    def __iter__(self):
        return iter(self.data)
    def __contains__(self, element):
        return element in self.data
    def __repr__(self):
        return 'ListSet(' + repr(self.data) + ')'
```

`add()` 的实现使用了列表的 `append()` 方法，因为列表没有 `add()` 方法。而且它并没有完全按照预期工作：无论该元素是否已在列表中，它都会添加。对于集合来说，这不是我们想要的（也不是 Python 的 `set` 所做的）。我们可以在追加之前进行显式检查来避免这个问题：

```
def add(self, element):
    if element not in self:
        self.data.append(element)
```

如果构造函数中传入的序列包含重复元素，`__init__()` 也存在同样的问题。我们也需要移除这些重复项。我们可以使用 `add()` 将它们插入到底层 `list` 对象中，以确保没有重复：

```
def __init__(self, seq = ()):
    self.data = []
    for element in seq:
        self.add(element)
```

这会导致构造函数的时间复杂度为二次方——每次插入都需要搜索整个列表。我们可以利用 `set` 类来作弊，先将所有元素插入其中，然后从这些元素构建列表，但如果我们打算使用 `set` 类，就没有理由再使用 `list` 了，所以我不会这样做。这里的练习是观察不同操作具有不同复杂度的实现，如果我们使用这样的序列，确实会得到二次方的运行时间。
我们不必为这个类实现 `__contains__()`。当我们写 `element in self.data` 时，它会使用线性搜索，因为底层 `list` 对象就是这样实现 `in` 运算符的，也就是 `__contains__()` 方法。如果我们只实现了迭代器接口，也会得到相同的行为。
`remove()` 操作在尝试删除集合中不存在的元素时会引发异常。为了保持不同集合操作之间的一致性，我们需要决定这是否是我们想要的行为，如果是，则要决定引发什么异常，以便所有操作都引发相同的异常。如果不同的实现抛出不同的异常，它们就无法向用户提供相同的接口。这样我们就无法编写代码来捕获正确的异常以处理错误（或者忽略这种情况，如果这正是我们想要的）。如果我们从一个实现中捕获了异常，那么在使用另一个实现时，程序仍然会崩溃。对于抽象数据结构和多态性而言，仅仅两个不同的实现拥有相同的方法是不够的。它们的行为方式应该相同，包括它们可能引发的异常。

一种选择是允许删除集合中不存在的元素，并静默忽略这种情况。为此，我们可以在底层实现上使用 `remove()` 之前，先使用 `contains()`：

```
def remove(self, element):
    if element in self:
        self.data.remove(element)
```

或者，你可以捕获异常并引发另一个异常，以使它们具有相同的接口。Python 的内置集合会引发 `KeyError` 异常，因此我们将使用相同的异常。然后将 `remove()` 更新为：

```
def remove(self, element):
    try:
        self.data.remove(element)
    except ValueError:
        raise KeyError()
```

对于不同的集合，`__repr__()` 方法不会做相同的事情，但这没关系。我们不认为它们是接口的一部分，因为它们主要用于方便调试和实验，并且它们应该提供一个字符串，我们可以用这个字符串重新创建集合对象。如果两个不同的类给出相同的字符串表示，那就不可能做到这一点。我们不希望算法依赖于它们，而且我们可能也不希望在我们编写的任何算法内部为特定实现打印对象。
这个类看起来简单得令人难以置信，但这仅仅是因为我们简单地将操作委托给了 `list` 类，而没有过多考虑它们是如何在那里实现的。如果我们考虑到这个类将其元素存储为连续的内存单元序列，我们就可以稍微扩展一下这些操作，并更好地理解正在发生的事情。
对于列表，当我们删除一个元素时，必须复制剩余的元素，因为列表是作为连续内存存储的。一种解决方案是找到要删除元素的索引，然后取出该索引之前的元素和该索引之后的元素，并用这两部分的拼接结果替换数据。这不如 Python 的实现高效，因为我们复制了整个剩余列表，但请参见下面的练习。这种实现使得 `remove()` 成为线性时间实现，这应该是显而易见的，Python 的实现也是如此。

要测试一个元素是否在列表中，我们需要使用线性搜索。这也是当你写 `x in some_list` 时 Python 所做的。我们可以在 `ListSet` 类中显式实现它：

```
class ListSet(object):
    def __init__(self, seq = ()):
        self.data = list(seq)
    def add(self, element):
        if element not in self:
            self.data.append(element)
    def remove(self, element):
        try:
            idx = self.data.index(element)
            self.data.pop(idx)
        except ValueError:
            raise KeyError()
    def __iter__(self):
        return iter(self.data)
    def __contains__(self, element):
        for x in self.data:
            if x == element:
                return True
        return False
    def __repr__(self):
        return 'ListSet(' + repr(self.data) + ')'
```

**练习：** 在这种实现下，`add()` 的复杂度是多少？
**练习：** 对于 `ListSet`，`__contains__()` 方法是一个线性时间操作，但如果我们改用二分查找，就可以实现对数时间操作。然而，这要求我们在插入时保持列表有序。如果你将一个元素追加到有序列表末尾，然后通过交换将其下移到正确位置（类似于插入排序中的元素交换方式），那么你就可以通过线性时间的插入操作来保持列表有序。请实现这一功能。考虑到只有保持列表有序才能实现 `__contains__()`，这是否会改变 `add()` 的复杂度？请解释。

## 链表集合

我们能用链表实现集合吗？当然可以。我们已经看到，我们可以向链表序列中添加元素并再次删除它们，而且不难看出如何对链表进行线性搜索，因此我们可以通过这种方式实现 `__contains__()`。链表实现可能如下所示：

```
class Link(object):
def __init__(self, element, next):
self.element = element
self.next = next
def __repr__(self):
return 'Link({}, {})'.format(
repr(self.element),
repr(self.next)
)
def contains(links, element):
if links is None:
return False
if links.element == element:
return True
return contains(links.next, element)
def remove(links, element):
if links is None:
raise KeyError()
if links.element == element:
return links.next
return Link(links.element, remove(links.next, element))
def link_iterator(links):
link = links
while link is not None:
yield link.element
link = link.next
class LinkedListSet(object):
def __init__(self, seq = ()):
self.links = None
for element in seq:
self.add(element)
def add(self, element):
if not element in self:
self.links = Link(element, self.links)
def remove(self, element):
self.links = remove(self.links, element)
def __iter__(self):
return link_iterator(self.links)
def __contains__(self, element):
return contains(self.links, element)
def __repr__(self):
return 'LinkedListSet(link_iterator(' + repr(self.links) + '))'
```

我将主要功能提取为函数，是因为我希望在递归的 `Link` 数据结构上使用递归函数。你可以实现一个迭代版本，并将功能保留在方法中——如果你的集合很大且递归深度过高，这将是必要的——但我会将此留作练习。

**练习：** 实现 `contains` 和 `remove` 的迭代版本。其他函数保持原样即可；`add()` 在使用 `__contains__()` 方法后只是简单地在前面插入元素，而 `__init__()` 已经是迭代的了。

`link_iterator()` 函数本可以作为 `__iter__()` 方法中的一个生成器，但我将其用作函数，这样我就可以在 `__repr__()` 方法中从链表生成迭代器。否则，我需要将链表结构转换为另一种迭代器，以便通过 `__repr__()` 输出，或者干脆放弃，接受 `__repr__()` 无法提供能从中获取新对象的文本表示这一事实。

**练习：** 在这种实现中，各操作的复杂度是多少？

## 搜索树

前两节中基于 `set` 的集合具有常数时间的操作，但通过迭代器构建集合或生成迭代器除外，这两者都是线性时间操作。`list` 和链表实现的所有操作都是线性时间的。我们将在本章后面的“哈希表”一节中看到如何实现常数时间操作。首先，我们将探索一种具有潜在对数时间插入、查找和删除操作的数据结构：*搜索树*。

搜索树要求我们放入其中的值是*有序的*，这意味着我们可以确定一个元素是小于、等于还是大于另一个元素——这与我们对元素排序的要求相同。我们通过递归方式定义搜索树：一棵搜索树要么为空（用 `None` 表示），要么是一个包含一个值以及左、右两棵搜索树的*节点*：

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

你可以尝试创建一棵树并检查其结构，如下所示：

![../images/511167_1_En_14_Chapter/511167_1_En_14_Fig1_HTML.png](img/511167_1_En_14_Fig1_HTML.png)

图 14-1 示例搜索树

```
tree = \
Node(3,
left = Node(1),
right = Node(6,
left = None,
right = Node(8))
)
print(tree)
```

我们将像图 14-1 那样绘制这棵树，其中我只显示指向非 `None` 节点的引用，以便于阅读。在计算机科学中，我们绘制树时根节点在顶部。我不知道为什么；在我出生之前他们就这样做了，但这就是我们的做法。

然后，我们要求节点左子树中的所有值都小于该节点的值，右子树中的所有值都必须大于该节点的值。这意味着我们可以在树中搜索：每当节点的值大于我们要查找的值时，就向左走；如果小于，则向右走。如果等于该值，则找到了该值；如果到达一棵空树，则元素不在树中：

![../images/511167_1_En_14_Chapter/511167_1_En_14_Fig2_HTML.png](img/511167_1_En_14_Fig2_HTML.png)

图 14-2 数字 1、3、6 和 8 的三种备选搜索树

```
def contains(node, value):
if node is None:
return False
if node.value == value:
return True
if node.value > value:
return contains(node.left, value)
if node.value < value:
return contains(node.right, value)
```

一个元素集合的搜索树并不是唯一的。关于值如何与子树关联的要求允许许多不同的树拓扑结构。在图 14-2 中，你可以看到图 14-1 中那棵树的三种替代方案。它们都满足要求，我们可以在其中同样好地进行搜索。

### 插入

要在树中插入一个值，我们也可以递归地思考。向空树中插入意味着创建一个带有空子树的新节点。如果我们到达一个持有要插入值的节点，那么我们就完成了，因为该值已经存在。否则，我们必须将值插入左子树或右子树，我们根据新值与节点中值的比较结果来选择向左还是向右——如果新值较小，它属于左子树；如果较大，则应放入右子树：

```
def insert(node, value):
if node is None:
return Node(value)
if node.value == value:
return node
elif node.value > value:
return Node(node.value,
left = insert(node.left, value),
right = node.right)
elif node.value < value:
return Node(node.value,
left = node.left,
right = insert(node.right, value))
```

### 删除

删除元素稍微复杂一些。如果包含该值的节点至少有一个空子树，操作就很简单，如图 14-3 所示。如果树本身为空，从中删除元素应返回一棵空树。如果持有要删除值的节点有一个非空子树，我们可以用其子树替换该节点。如果整棵树满足搜索树不变性，那么持有要删除值的子树也满足该性质。子树中的所有值要么小于父节点中的值（如果是左子树），要么大于父节点中的值（如果是右子树）。这包括要删除节点所拥有的那个子树中的所有值。用其子树替换持有该值的节点将维持不变性。图 14-3 展示了当要删除的节点位于左子树时的情况；位于右子树的情况类似。

然而，我们并不总是这么幸运，因为节点可能同时拥有左子树和右子树。在这种情况下，我们这样做：当进入要删除的节点时，我们将用一个满足值和子树不变性的值来替换该值。如果我们向左走一步——并且我们知道在这种情况下存在一个非空左子树——那么我们可以沿着树向下移动，只跟随右子树的引用。当我们无法继续前进时，就找到了左子树中的最大值。每次向右移动，我们都会得到一个更大的值，而我们所探索路径左侧的所有值都更小，包括该子树中最右侧节点的左子树。我们可以取那个值并将其放入第一个节点中；见图 14-4。

![../images/511167_1_En_14_Chapter/511167_1_En_14_Fig4_HTML.png](img/511167_1_En_14_Fig4_HTML.png)

图 14-4 在搜索树中删除值的一般情况

![../images/511167_1_En_14_Chapter/511167_1_En_14_Fig3_HTML.png](img/511167_1_En_14_Fig3_HTML.png)

图 14-3 当节点最多有一个子树时删除该节点

现在我们已经去掉了要删除的值，并且搜索树的不变性得以维持。不过，我们有了两个最左侧值的副本，因此需要删除其中一个。根据定义，最底部的那个值没有右子树（因为它是最右侧的），所以我们可以使用前面的规则从左子树中删除它：

```
def remove(node, value):
if node is None:
return None
if node.value > value:
return Node(node.value,
left = remove(node.left, value),
right = node.right)
if node.value < value:
return Node(node.value,
left = node.left,
right = remove(node.right, value))
```

# 搜索树的实现

## 递归实现

```python
# 我们有 value == node.value
if node.left is None:
    return node.right
if node.right is None:
    return node.left
replacement = rightmost_value(node.left)
return Node(replacement,
            remove(node.left, replacement),
            node.right)
def rightmost_value(node):
    if node.right is None:
        return node.value
    else:
        return rightmost_value(node.right)
```

实际上，我在这里并没有修改节点中的值，而是创建了一个新节点。稍后我会解释原因。

## 迭代器

我们的集合接口要求能够对树进行迭代，如何实现这一点可能不那么显而易见，但生成器和递归可以帮我们做到：

```python
def tree_iter(node):
    if node is None: return # 迭代结束
    yield from tree_iter(node.left)
    yield node.value
    yield from tree_iter(node.right)
```

我们不需要从空树中产出任何内容，因此在此处停止迭代。否则，我们使用 `yield from` 来获取并产出递归调用返回的所有左子树节点；然后产出当前节点的值，最后产出右子树中的所有节点。

如果我们按此顺序产出值，那么得到的结果就是有序的。因此，我们立刻就有了一个新的排序算法，至少在不存在重复值时是这样：将要排序的元素插入搜索树，然后按正确顺序取出。我们无法处理重复值的原因在于，我们在实现中强制了集合行为，但搜索树本身允许重复值存在，届时该算法便可适用于通用排序。

其复杂度等于插入 *n* 个元素所需的时间加上再次取出它们所需的时间。递归生成器以线性时间运行，实际上每个节点的工作量是常数（加上递归调用），而如果搜索树有 *n* 个元素，那么节点数也是 *n*。插入 *n* 个元素的时间是插入一个元素时间的 *n* 倍。

我们所能期望的最佳情况是插入操作耗时呈对数级。这将为我们带来一种 *O*(*n* log *n*) 的比较型排序，而这已经是最优可能。如果达到这一点，我们就做到了人力（以及数学上）所能达到的最佳水平。因此，让我们来审视一下已实现的三个操作。

## 分析

所有三个操作——`contains()`、`insert()` 和 `remove()`——都涉及沿树向下进行固定次数的搜索（`remove()` 可能需要三次：一次查找节点，一次查找最右节点，一次删除它；其他操作只需一次）。在每次搜索中，每个节点上花费的时间是常数。因此，操作的成本与树的深度成正比。

树的深度是多少？这取决于树的平衡程度。如果一棵树只有右子树或只有左子树，如图 14-2 中最左和最右的树那样，那么从根节点到最深叶子节点需要经过 *n* 个节点。如果树是这样的形状，搜索操作的时间复杂度为 *O*(*n*)。那么排序算法的时间复杂度将是 *O*(*n*²)，而我们正在实现的集合操作也将花费线性时间。如果树是平衡的，即每个节点左右两侧的节点数大致相等，那么深度就是对数级的。其论证与我们在分析二分查找时相同：向下搜索时，每次递归调用都会将问题规模减半，而在到达单个元素之前，将 *n* 减半的次数不会超过 *O*(log *n*) 次。如果树是平衡的，所有操作的时间复杂度都是 *O*(log *n*)，而利用搜索树进行排序则能得到 *O*(*n* log *n*) 的算法。

## 将操作封装到集合类中

我们已经拥有了集合抽象数据结构所需的所有操作，但它们是以函数形式存在的，因此我们应该将它们封装到一个类中。这相对简单：

```python
class SearchTreeSet(object):
    def __init__(self, seq = ()):
        self.tree = None
        for value in seq:
            self.add(value)
    def add(self, element):
        self.tree = insert(self.tree, element)
    def remove(self, element):
        if element not in self:
            raise KeyError()
        self.tree = remove(self.tree, element)
    def __iter__(self):
        return tree_iter(self.tree)
    def __contains__(self, element):
        return contains(self.tree, element)
    def __repr__(self):
        return 'SearchTreeSet(tree_iter(' + repr(self.tree) + '))'
```

我们不需要在插入前检查元素是否已在集合中，因为插入函数本身不会添加已存在的元素。`remove()` 函数会忽略元素不在集合中的情况，但我们的接口要求它抛出异常，因此我们显式地进行了检查。这会多花费一次搜索，如果我们接受不同的类接口，或者让函数自行抛出异常，就可以省去这次搜索。

![../images/511167_1_En_14_Chapter/511167_1_En_14_Fig5_HTML.png](img/511167_1_En_14_Fig5_HTML.png)

图 14-5 搜索树上的两个持久化操作

## 持久化与临时性数据结构

在所有函数中，我都没有修改任何节点，尽管我在解释 `remove()` 算法时，描述得好像是将最右值放入了要删除的节点中。我并没有那样做。在所有函数中，我都是在递归返回时构建新树。这样做部分是为了避免处理无法更新的空节点时遇到的大多数特殊情况，但更主要的原因是，我现在想向您介绍两种不同的数据结构：*持久化* 和 *临时性*。

持久化数据结构是指，无论对其执行多少次操作，它都保持不变；而临时性数据结构则是指，每次操作都可能改变数据结构。听起来可能有些疯狂，我们竟然会对永远无法修改的数据结构感兴趣，尤其是当我们想要实现像集合这样，本质上需要添加或删除元素来修改它们的东西时。然而，持久化并非完全如此。它的意思是，如果我有一个数据结构的引用，而你对它执行了一个操作，我的数据结构不会改变——你的操作结果会反映在你的那份上。

考虑图 14-5，我们从一棵只有一个引用的树开始。我们插入一个元素并将结果保存到另一个变量中，但从第一个变量的视角来看，树并没有改变。它持有一棵树，而另一个变量持有另一棵树。树的部分节点是共享的；这里共享的是值为 1 和 8 的节点，一般来说，任何不在递归路径上的节点都会被共享——毕竟，我们只在函数调用返回时才构建新树，因此只能在那里创建新节点。插入操作之后，我们对第二棵树执行了一个操作，删除了数字 6，最终得到了另一棵新树。不过，前两棵树仍然存在，如果我们想使用它们，完全可以。

这就是数据结构持久化的含义。当我们执行一个操作时，会得到一个新的数据结构，而不会改变其他变量正在引用的任何内容。

第 13 章中的单向链表几乎就是一种持久化数据结构。如果我们纯粹以递归方式实现它们，可以通过构建一个新链表来插入或删除一个链接，同时保持原链表不变：

```python
def append(link, element):
    if link is None:
        return Link(element, None)
    else:
        return Link(link.element,
                    append(link.next, element))
def prepend(link, element):
    return Link(element, link)
def remove(link, element):
    if link is None:
        return None
    if link.element == element:
        return element.next
    else:
        return Link(link.element,
                    remove(link.next, element))
```

**练习：** 验证这些函数构建了一个新链表，但原链表保持不变。
**练习：** 编写一个函数，在不修改链接的情况下更改某个索引处的值，并返回一个新链表。

对于双向链表，我们无法以这种方式实现持久化数据结构。在添加或删除值时，我们必须更新 `previous` 链接，而这会破坏现有的结构。如果操作破坏了数据结构，导致其他引用看到了更改，那么我们就说该数据结构是 *临时性* 的。我们封装搜索树的类是临时性的，但这仅仅是因为每次操作都更新了它的 `tree` 属性。我们可以改为返回新的集合，这样它又会变成持久化的——只是这不符合我们为集合约定的接口。

为什么我们要关心持久化与临时性数据结构的区别？老实说，在本书中我们不会深入探讨，但在某些应用中，使用持久化结构会更方便。例如，假设你有一个算法，其代码会对数据结构进行多次更新，但这段代码可能会抛出异常。如果异常被抛出，你通常不知道数据结构是否处于一致状态；你不知道代码在异常发生前对它做了什么。如果你想回到调用失败代码之前的状态，可能会相当棘手。然而，如果你使用持久化数据结构，调用前的结构在异常抛出时仍然可用，因为你运行的代码只生成了新的数据结构，并没有改变你已有的数据。

持久化数据结构另一个大放异彩的领域是并发，多个线程同时操作同一份数据（本书不讨论此话题）。在这种情况下，如果线程操作的是持久化数据结构，它们可以共享数据，同时只看到自己的更改。持久化数据结构不仅仅是学术兴趣，它们在实践中也很有用。只是本书的篇幅不允许我们深入探讨这些主题。

当然，你总是可以复制数据结构中的所有元素并创建一个新的，从这个意义上说，你总是可以构建持久化结构。然而，这通常代价高昂，正如其听起来那样。当我们关心持久化数据结构时，是指我们能够以更低的成本创建新副本，同时保留部分原始结构。如果我们有一个平衡搜索树，并使用上述实现进行操作，那么每次操作都能在对数时间内得到一个完全独立的新集合。

一个经验法则是：如果你能使用递归来实现对数据结构的操作，并在递归返回时构建新的节点、链接等，那么你就可以实现持久化数据结构。通常，这样做不会带来显著的时间开销，尽管原地修改同一结构的迭代算法在实践中更快。无论搜索树是否是临时性的，你都能获得对数时间的操作，因此从渐近意义上讲，获得持久化结构并不会损失太多时间。对于某些数据结构，你无法实现持久化，因为操作必须破坏性地修改底层数据——我们稍后会看到的哈希表就是这样工作的——而对于某些数据结构，破坏性操作可以比持久化操作更快。

## 一种迭代解法

现在，我们转向搜索树的迭代实现，并在操作中修改节点，从而得到一个临时性数据结构。迭代方法通常比递归方法更快，这也是值得考虑这种方法的原因。我们还避免了递归调用中栈空间耗尽的问题——尽管，如果我们能保持树的平衡，并且递归深度不超过 *O*(log *n*)，这不太可能成为问题。尽管如此，我们仍需了解一种替代方案。

我们的三个操作——`contains()`、`insert()` 和 `remove()`——都将使用此函数来获取要操作的节点：

```python
def find_node(node, value):
    p, n = None, node
    while n:
        if n.value == value:
            return n
        elif n.value > value:
            # 向左移动
            p, n = n, n.left
        elif n.value < value:
            # 向右移动
            p, n = n, n.right
    return p
```

该函数用于查找某个值所在的节点（如果该值存在于树中），否则返回应插入该值的父节点（如果我们打算插入的话）。

它的操作就是沿着树向下遍历，根据节点中的值和我们要搜索的值决定向左或向右移动，然后如果节点包含该值则返回该节点，如果因为必须进入空子树而无法继续向下，则返回该节点。它通过 `while` 循环而非递归实现，但本质上是相同的搜索过程。我们用变量 `p` 跟踪当前节点的父节点。初始时将其设为 `None`，但每次向下移动树时都会更新它。如果调用函数时 `n` 为 `None`，我们将其视为错误；在第一次迭代中，我们要么返回 `n`（而非 `p`），要么将 `p` 设置为有效节点。当向左或向右移动时，我们将 `p` 设为 `n`，从而记住 `n` 现在所引用的新节点的父节点。如果搜索过程中 `n` 变为 `None`，则返回 `p`。

一旦有了这个函数，`contains()` 函数的实现就非常简单了：

```python
def contains(node, value):
    return find_node(node, value).value == value
```

我们获取该值应处的节点，然后测试该值是否确实在那里，或者我们是否只找到了该值*应该*在树中的位置。

插入操作也并不复杂。我们获取该值应处的节点，如果它已经存在，则操作完成。否则，我们需要将该节点中的空子树替换为一个包含该值的新节点：

```python
def insert(node, value):
    n = find_node(node, value)
    if n.value == value:
        return # 已存在
    elif n.value > value:
        n.left = Node(value)
    else:
        n.right = Node(value)
```

现在，对于 `remove()` 函数，我们遇到了一个问题。在递归解法中，我们返回一个已从子树中移除该值的树，并在递归返回时，将这棵树插入到父节点的正确位置。如果我们使用 `find_node()` 找到要删除的节点，我们就没有对父节点的引用，因此无法更新它。从节点获取父节点最简单的方法是在节点中添加对父节点的引用，所以我们这样做：

```python
class Node(object):
    def __init__(self, value,
                 parent = None,
                 left = None,
                 right = None):
        self.value = value
        self.parent = parent
        self.left = left
        self.right = right
        # 保证一致性
        if self.left is not None:
            self.left.parent = self
        if self.right is not None:
            self.right.parent = self
    def __repr__(self):
        return 'Node({}, left = {}, right = {})'.format(
            repr(self.value),
            repr(self.left),
            repr(self.right)
        )
```

这产生了一个循环数据结构：子节点指向父节点，父节点又指回子节点，这会影响垃圾回收的效率（回顾我们在第 13 章中的讨论）。对于搜索树，当我们显式删除节点时，不必担心这个问题。每当我们从树中移除一个节点时，当我们向父节点插入新的子树时，我们会替换父节点中指向被删除节点的指针。这打破了循环结构，被删除的节点将被垃圾回收。但是，如果我们在树中仍有子树存在的情况下删除对树根的引用，那么循环结构仍然存在，这可能是我们需要处理的问题。我现在将忽略它，因为节点最终总会被垃圾回收，但我将在本节末尾回到这个问题。

我们需要在向树中添加节点时设置父节点引用，因此我们修改 `insert()` 来实现这一点：

```python
def insert(node, value):
    n = find_node(node, value)
    if n.value == value:
        return # 已存在
    elif n.value > value:
        n.left = Node(value, parent = n)
    else:
        n.right = Node(value, parent = n)
```

谈到删除操作，我们需要一个函数来获取子树中最右侧的节点，我们可以通过迭代方式轻松实现，即沿着树向下遍历，直到到达一个没有右子树的节点：

```python
def get_rightmost(node):
    while node.right is not None:
        node = node.right
    return node
```

你也可以使用 `get_node()` 函数来获取；如果 `n` 是我们要删除的节点，`get_node(n.left, n.value)` 会搜索一个比 `n.left` 中所有值都大的 `n.value`（根据搜索树的不变性），这也会给出 `n.left` 中最右侧的值。我们不能用空树调用这个函数，但在 `remove()` 函数中，如果原始节点没有左子树，我们永远不会获取最右侧的节点。

用另一个子树替换一个子树，就像我们在删除节点时做的那样（回顾图 14-4），在递归解法中很容易：如果我们向左递归调用，我们会得到新的左子树；如果向右递归，我们会得到新的右子树。对于我们现在想要的解法，我们需要更改节点父节点中的引用。在那里，我们需要确定应该替换左子树还是右子树。我们使用以下函数来实现：

```
def replace(child, new_child):
    if child.parent.left == child:
        child.parent.left = new_child
    else:
        child.parent.right = new_child
    if new_child is not None:
        new_child.parent = child.parent
```

它还会为新节点设置父节点引用（前提是新节点不是空树）。
最后，我们来实现`remove()`函数。在该函数中，我们获取可能包含该值的节点。如果该值不存在，我将抛出一个异常。这无论如何都是集合接口所要求的，所以我们不妨在函数中直接处理，而不是先显式地进行第二次搜索来检查该值是否存在。

否则，我们检查该节点是否有一个空的左子树或右子树，如果是这种情况，则用另一个子树替换自身。否则，获取最右侧的节点，用`rightmost`的左子树替换`rightmost`在其父节点中的位置（使用`replace()`），并将该节点中的值更改为`rightmost`节点中的值：

```
def remove(node, value):
    n = find_node(node, value)
    if n.value != value:
        raise KeyError()
    if n.left is None:
        replace(n, n.right)
    elif n.right is None:
        replace(n, n.left)
    else:
        rightmost = get_rightmost(n.left)
        n.value = rightmost.value
        remove(n.left, rightmost.value)
```

如果我们找不到该值，就会引发 `KeyError` 错误。无论如何我们都必须处理缺失值，这样一来，在移除值之前就无需显式测试该值是否在集合中，从而节省了一次搜索。

此函数必须使用非 `None` 节点调用，但它*还*要求我们通过 `find_node()` 找到的节点 `n` 不为 `None`——因为我们要更新它的子树！这意味着树中的所有节点都必须有一个父节点，无论它是否为空。这又引出了一个特殊情况，但我们可以像处理链表中的特殊情况那样摆脱它：添加一个虚拟节点。如果在集合类中放入一个虚拟节点，并将所有真实元素放在它的某个子树中，那么所有节点就都有了父节点。

使用虚拟节点后，完整的解决方案如下：

```
class SearchTreeSet(object):
    def __init__(self, seq = ()):
        self.tree = Node(None) # 虚拟节点
        for value in seq:
            self.add(value)
    def add(self, element):
        if self.tree.left is None:
            self.tree.left = Node(element, parent = self.tree)
        else:
            insert(self.tree.left, element)
    def remove(self, element):
        if self.tree.left is None:
            raise KeyError()
        remove(self.tree.left, element)
    def __iter__(self):
        return tree_iter(self.tree.left)
    def __contains__(self, element):
        if self.tree.left is None:
            return False
        return contains(self.tree.left, element)
    def __repr__(self):
        return 'SearchTreeSet(tree_iter(' + repr(self.tree.left) + '))'
```

### 用于消除特殊情况的虚拟值

由于我们使用了 `find_node()`，而它无法处理空树，因此必须在 `add()`、`remove()` 和 `__contains__()` 中显式检查空树。虚拟元素并没有帮助我们摆脱这些检查。原因在于，无论我们在虚拟节点中放入什么元素，它都必须能够与集合中使用的值进行比较。我们不希望它看起来像集合中的真实值，而且如果忽略它，我们当然也不希望有人真的将该值放入集合中。

如果我们有一个“最大”或“最小”的数字，且永远不会在其他地方使用，例如负无穷或正无穷，那么就可以使用它——前提是没有人会将该值放入集合中。但这仅适用于集合中始终是数字的情况。我们必须为集合中可能出现的所有类型定义最小或最大数字。在 Python 中，我们可以更聪明地处理，因为我们可以定义值的比较方式——我们可以创建一个类，使其始终大于与之比较的任何值：

```
class Greater(object):
    def __lt__(self, other):
        return False
    def __eq__(self, other):
        return False
    def __gt__(self, other):
        return True
class SearchTreeSet(object):
    def __init__(self, seq = ()):
        self.tree = Node(Greater()) # 虚拟节点
        for value in seq:
            self.add(value)
    def add(self, element):
        insert(self.tree, element)
    def remove(self, element):
        remove(self.tree, element)
    def __iter__(self):
        return tree_iter(self.tree.left)
    def __contains__(self, element):
        return contains(self.tree, element)
    def __repr__(self):
        return 'SearchTreeSet(tree_iter(' + repr(self.tree.left) + '))'
    def __str__(self):
        return str(list(self))
```

`Greater` 类在 `<`、`>` 和 `==` 比较中，将 `Greater` 对象放在左侧进行比较。如果将其放在比较的右侧，Python 仅在左侧对象未实现这些特殊方法时才会使用它们，否则将使用左侧对象的方法。因此，我在代码中小心地将树中的所有节点都放在比较的左侧。否则，这个技巧将不起作用，你就必须处理空树的特殊情况。

依赖像树实现中节点放在比较的哪一侧这样微妙的事情，至少可以说是危险的。尽管如此，这段代码简短而简单——我们只在两个函数 `find_node()` 和 `insert()` 中使用了这个特性——所以在这种情况下我敢于这样做。不过，我们这是在薄冰上冒险，如果代码稍微复杂一点，我会选择处理特殊情况，而不是冒比较中出现微妙问题的风险。

如果你使用的语言无法定义像 `Greater` 这样的类，你总是可以编写自己的比较函数，即一个能告诉你两个元素中哪个更小的函数。你很可能可以选一个无法放入搜索树的元素，因为它没有所属的顺序。对于 Python 来说，可以是 `None`。在虚拟根节点中使用该值，并告诉你的比较函数将其视为小于或大于所有其他值。

### 对自定义类的限制

但 `Greater` 让我想到了另一个相关的问题：如果你希望将自己的数据结构放入搜索树，该怎么做？只有当你能对它们进行排序时，才能将它们放入树中；如果可以，你需要告诉 Python 排序规则。如果你想插入自己定义的类的对象，就需要实现比较运算符。

这引出了另一个问题。如果你修改了已放入搜索树的对象，会发生什么？如果修改改变了比较运算符在对象顺序中的位置，你就破坏了树的不变性。你将再也找不到它，因为它不在它应该在的位置；沿着树向下搜索到达该对象时，将无法确定继续搜索的方向。如果你在搜索树中插入元素，最好之后不要再修改它们。如果你确实想修改，请先从集合中移除它们，修改后再插入。有一些方法可以强制对象不可变，即它们不能被修改，但这样做有点技术性，并且也会阻止你在集合之外修改它们。最好的做法是在决定使用搜索树时牢记这一点。对于基于列表的集合来说，这不是问题，因为我们不关心顺序，而且即使修改了元素，它仍然在集合中。

**练习：** 使用搜索树，你还可以在时间与树高成正比的情况下找到集合中的最小和最大元素。编写实现此功能的函数。

**练习：** 为搜索树实现 `__len__()` 方法。

无论是持久化还是非持久化的搜索树实现，都具有相同的渐近运行时间。所有操作的运行时间都与树深成正比。在最佳情况下，树是平衡的，`insert()`、`contains()` 和 `remove()` 的运行时间为 *O*(log *n*)。因此，构造函数可以在 *O*(*n* log *n*) 时间内构建一个包含 *n* 个元素的集合。遍历元素，在两种情况下都是 *O*(*n*)，因为这是简单的深度优先遍历。在最坏情况下，`insert()`、`contains()` 和 `remove()` 的运行时间为线性时间，因此构建一个集合需要 *O*(*n*²)，但遍历仍然是 *O*(*n*)，因为该算法不依赖于树的结构。

如果你有随机序列或以随机顺序插入元素，你很可能会得到一棵平衡树。在插入树中时，每个值向左或向右的概率相等。如果你有这类数据，则无需对搜索树做任何额外处理。它们已经足够好了。如果你无法保证数据以这种方式表现，例如，数据可能是按顺序或逆序排列的，那么你必须显式地平衡树以获得对数性能。有许多平衡树的策略，都涉及在插入或删除元素时修改树，我将在下一章中向你展示一种方法。

**练习：** 为什么在构建搜索树时，排序或逆序数据是最坏情况？

## 垃圾回收

让我们通过讨论垃圾回收来结束本节内容。
当我们删除一个集合时，会留下一棵带有循环引用的树，这会阻止引用计数垃圾回收器释放对象的资源。我们可以在删除`SearchTreeSet`对象时，通过移除对树的引用并调用`gc.collect()`来显式触发备用垃圾回收器。这与我们在第 13 章中对双向链表所做的操作类似。或者，我们可以再次使用弱引用。我将选择后者，因为我想向你展示另一个技巧。

我想让`parent`引用变为弱引用，并且我可以像处理双向链表那样编写用于处理弱引用的 getter 和 setter 方法，然后将它们封装在一个`property`对象中。但我不想每次需要弱引用时都编写 getter 和 setter。一定有一种方法可以封装引用，以便我可以重用 getter 和 setter。当然，确实存在这样的方法。

为此，我们需要回顾一下在第 11 章中学到的关于访问对象属性的知识。我们了解到，如果我们在类中放置一个包含`__get__()`和`__set__()`方法的对象，那么当我们编写`obj.attribute`时，访问该对象会调用`__get__()`；当我们编写`obj.attribute = value`时，则会调用`__set__()`。这正是我们想要的。`property`类也是以同样的方式实现的，它会在我们创建对象时调用我们提供的 getter 和 setter。我们的类将拥有自己专门用于处理弱引用的 getter 和 setter。

这个类看起来像这样：

```
import weakref
class WeakRefProperty(object):
    def __get__(self, obj, cls):
        value = obj.__dict__[id(self)]
        if type(value) is weakref.ref:
            return value()
        else:
            return value
    def __set__(self, obj, value):
        try:
            value = weakref.ref(value)
        except TypeError:
            # 无法创建弱引用
            pass
        obj.__dict__[id(self)] = value
```

这里有几个地方需要解释一下。`__get__()`中的参数是`WeakRefProperty`对象（`self`）。它将是一个类属性，并在该类的所有对象之间共享。然后是`obj.attribute`表达式中的对象，以及`WeakRefProperty`所在的类。

考虑以下代码：

```
class C(object):
    ref = WeakRefProperty()
obj = C()
obj.ref
```

在属性访问`obj.ref`中，`self`参数是对象`C.ref`。只有一个这样的对象，它位于类`C`中。`obj`参数是`obj.ref`中的对象`obj`。类的每个实例都会有一个这样的对象。`cls`参数是类`C`。我们这里不关心类参数，所以忽略它。当我们想要通过弱引用获取值时，首先需要获取引用。它不在`self`中，因为`self`将是位于`Node`类中的一个对象，而我们希望每个对象都有一个引用。所以我们需要从`obj`中获取它。我们可以将其放入存储所有`obj`属性的字典中，即通过`obj.__dict__`。但是引用应该使用什么键呢？我们无法给它一个固定的名称，因为它可能有多个弱引用。但对于一个对象应该拥有的每个弱引用，其类中必须有一个单独的`WeakRefProperty`对象，我们可以使用它的 ID（在整个程序的所有对象中是唯一的）作为我们的键。

当然，这个键可能不在字典中，然后我们会得到一个错误，但我并不关心这一点，因为用户应该在访问弱引用之前先对其进行赋值；我只需要在 setter 中将其添加到字典中即可。所以我们取出引用。它实际上可能不是一个弱引用，因为并非所有对象都可以被包装在弱引用中，`None`就是其中之一（而且我们确实会不时地将`None`赋值给值）。因此，我们显式地测试是否有一个弱引用，如果有，则返回包装后的对象；否则，返回值本身。

对于`__set__()`，我们采用相反的方式。我们将值插入到对象的字典中，键是`WeakRefProperty`的 ID。我们首先尝试包装它，但这可能会失败——同样是因为并非所有对象都可以被包装——但无论是否包装成功，我们都会将其放入字典中。

将其添加到搜索树中现在变得很简单，只需向类中添加一个对象即可：

```
class Node(object):
    parent = WeakRefProperty()
    def __init__(self, value,
                 parent = None,
                 left = None,
                 right = None):
        self.value = value
        self.parent = parent
        self.left = left
        self.right = right
```

# 保证一致性

```python
if self.left is not None:
    self.left.parent = self
if self.right is not None:
    self.right.parent = self
def __repr__(self):
    return 'Node({}, left = {}, right = {})'.format(
        repr(self.value),
        repr(self.left),
        repr(self.right)
    )
```

只有 `parent = WeakRefProperty()` 这一行发生了变化。其余代码完全保持不变。类变量改变了访问 `parent` 属性的行为，但我们在代码中使用它的方式与普通对象属性完全相同。

## 哈希表

*哈希表*数据结构是 Python 的集合（`set`）和字典（`dict`）实现的基础，它拥有本章中我们将看到的集合实现中最快的操作速度。至少平均而言是如此。它类似于快速排序，其分析基于概率期望。其最坏情况复杂度是线性时间操作，但期望是常数时间。该数据结构基于一个简单的想法：你有一种方法可以将数据映射到数组的索引，从而在常数时间内访问到它。要让其工作，你只需要处理两件事：你需要弄清楚如何将值映射到索引，并且如果恰好将两个不同的值映射到同一个索引，你需要一种处理冲突的方法。这两方面都有许多变体，仅其中几种就能写满一整本书——我知道这一点，因为我写过这样一本书——但我们不会深入探讨它们。

Python 已经为基本类型实现了映射操作。对于你自己的类型，默认行为使用对象标识，但如果你有不同的相等运算符，我会解释你需要做什么来为你的类型实现它。不过，这其中有技巧，我们不会深入探讨。对于冲突管理，我们将看到一种最简单的方法，我们已经具备了所需的所有材料。但首先，让我们探索该数据结构背后的基本思想。

如果我们能为每个对象分配一个列表中的唯一索引，并且可以在常数时间内访问所有索引，那么将对象放入集合就是将其分配到该索引。测试元素是否在集合中就是检查它是否在其索引处，而移除它就是从其索引处移除——所有这些都是常数时间操作。

这个想法有两个问题：第一，我们如何为所有可能的对象分配唯一索引？第二，如果必须处理所有可能的对象，我们的列表将非常长。由于我们必须初始化这样一个列表，创建一个空集合将花费极其大量的时间。不过，这不太可能成为问题，因为列表无论如何都无法放入内存；它必须为我们可以想象插入到集合中的每一个可能对象都有一个索引，这将比我们拥有的内存还要大。

对于第一个问题，即为对象分配索引，我们放宽了要求，不要求所有对象都获得唯一索引。我们希望两个对象获得相同索引的可能性很小，但只要我们可以将对象映射到一个可以视为索引的数字，我们就满意了。这种映射被称为*哈希函数*。

对于第二个问题，我们将使用一个长度会根据放入列表的对象数量进行调整的小列表，并接受某些对象最终会落在同一个索引上。由于同一个索引可能包含多个元素，我们现在将这些索引称为*桶*。为了处理发生的冲突，我们需要一个*冲突策略*。

## 哈希函数

哈希函数是一种将对象映射为数字的函数。我们不需要一个能将任何对象映射为数字的函数，但对于我们想要放入哈希表的所有对象，必须有一个哈希函数能为我们提供一个数字。

我们使用哈希函数来选择对象应该位于列表中的哪个桶，因此，每当我们认为两个对象相等时，该函数必须将它们映射到同一个数字。我们还必须要求，无论我们对同一个对象做什么，它总是映射到相同的哈希值。否则，我们可能会在某个时刻基于哈希函数将其放入一个索引，但在之后修改对象并改变其哈希值后，尝试查找它时却找不到。

我们希望函数能将对象分散在列表的范围内，这样对象就不太可能落入同一个桶中。处理位于同一个桶中的对象需要时间，所以我们希望尽量减少这种情况的发生。一个能在索引范围内均匀分布对象的函数是最优的，哈希表的效率分析通常假设情况如此。当然，在现实世界中，这很难实现。索引集合小于所有可能对象的集合，因此，如果你选择一个特定的函数，那么某个对手可能会带着他们想要放入你集合的元素出现，并且他们可以选择这些元素，使得它们全部冲突，即映射到同一个索引。

有一种方法可以绕过这个问题，称为*通用哈希*，我们随机选择哈希函数并时不时地更换它们，这样平均行为将始终与我们假设有一个将对象映射到随机索引的函数相同。本书不会深入探讨这一点。在实践中，人们编写出似乎对他们所需数据类型效果良好的函数，然后祈求好运。Python 也是这么做的。

我更喜欢将哈希函数视为两个独立的操作。一个将对象映射到某个巨大的整数范围，第二个将这些数字映射到小得多的索引范围。如果你这样看，我将用“哈希函数”来指代第一步，并将第二步称为*分桶*。通过分离这两个步骤，我们可以编写一个通用的、独立于哈希表中列表大小的对象哈希函数，然后让哈希表实现来处理分桶。

第一步，即哈希，Python 已经通过 `hash()` 函数支持了。尝试执行以下代码：

```python
print(hash(42))
print(hash("foobar"))
print(hash(tuple()))
```

第一个会输出 42，因为 Python 将数字哈希为其自身。另外两个会输出一些大的正数或负数。

你可以通过哈希内置数据类型得到数字，但并非所有类型都可以。对列表、字典或集合进行哈希会报错。这是为什么呢？还记得我说过哈希函数必须始终将同一个对象映射到相同的哈希值，并且如果我们认为两个对象相等，它们必须具有相同的哈希值吗？这对于 Python 中的所有数据结构来说并不一定成立。

不可变的类型不是问题。我们可以构造一个函数，遍历数据结构中的数据并返回一个值。如果我们从不改变对象，我们总是将其哈希到相同的值。但是，例如 `list`、`set` 和 `dict` 会随时间变化。我们可以使用它们的对象标识，这永远不会改变（即使我们修改其属性，对象也始终是同一个）。但这样一来，我们就不能认为包含相同值的两个不同集合是相同的；它们会有不同的哈希值，而不同的哈希值必然意味着不同的值。

出于这个原因，Python 没有为其内置的可变数据结构实现 `hash()`。哈希值不能依赖于数据，因为那样它可能会在我们将其插入桶和之后查找它之间发生变化。而如果它不依赖于数据，我们如何确保具有相同属性的两个对象映射到相同的哈希值呢？一般来说，我们做不到。

还记得本章开头我们为其实现了相等方法的 `Patient` 吗？如果我们没有那样做，我们可以对其进行哈希：

```python
class Patient(object):
    def __init__(self, name, height, weight):
        self.name = name
        self.height = height
        self.weight = weight
hash(Patient("Henry", 173, 72))
```

但添加 `__eq__()` 后，我们就不能了：

```python
class Patient(object):
    def __init__(self, name, height, weight):
        self.name = name
        self.height = height
        self.weight = weight
    def __eq__(self, other):
        return self.name == other.name and \
               self.height == other.height and \
               self.weight == other.weight
hash(Patient("Henry", 173, 72)) # 报错
```

默认情况下，相等意味着对象标识相等，因此一个对象只等于它自身。如果是这种情况，Python 有一个仅依赖于对象标识的默认哈希函数。将此类对象放入哈希表没有问题——它们永远不会改变标识，因此它们不能改变哈希值，并且我们永远不必担心在集合意义上将两个不同的对象视为相同。

如果你想为你自己的数据结构实现相等运算符，并且希望能够对它们进行哈希，你还必须实现一个 `__hash__()` 方法。`hash()` 函数在需要对对象进行哈希时会调用该方法。你应该实现它，使其依赖于你用于相等判断的属性，因为你绝对不希望你认为相等的两个对象哈希到不同的哈希值。将不相等的对象哈希到相同的哈希值不是问题，尽管出于效率原因，你应该尽量避免这样做。但是，如果你希望以后能在集合中再次找到该对象，*永远不要*更改你在 `__hash__()` 方法中使用的属性。

对于 `Patient` 类，我们可以像这样实现 `__hash__()` 方法：

```python
class Patient(object):
    def __init__(self, name, height, weight):
        self.name = name
        self.height = height
        self.weight = weight
    def __eq__(self, other):
        return self.name == other.name and \
               self.height == other.height and \
               self.weight == other.weight
    def __hash__(self):
        return hash(self.name) + \
               hash(self.height) + \
               hash(self.weight)
```

好了，现在假设我们有一个用于要放入集合的对象的 `hash()` 函数。它们至少可能给我们很大的数字，但我们希望将它们用作一个更小列表中的索引。这意味着我们需要从大空间投影到更小的范围，如果你有一个大数字 `n` 想要放入大小为 `m` 的更小范围，你可以通过取余数 `n % m` 来实现。

如果哈希函数不是均匀的并且其中存在某种信号，那么为 `m` 选择一个质数可以在一定程度上分散索引，因此经验法则认为这是一个好的选择。不过，我不会这样做。因为按 2 的幂次调整大小更容易（参见本节末尾的调整大小），我的 `m` 是 2 的幂。然后，我可以从哈希值中提取低位，从而将大范围映射到小范围。如果我有随机分布的数字，那么每个位随机为 0 或 1，因此低位也是随机分布的。当然，2 的幂只有在 `m=2` 时才是质数，所以这两个规则的想法并不兼容。如果你有一个 `m` 是 2 的幂，并且有一个质数 *p >> m*，你可以将哈希值 `v` 映射为 `(v % p) % m`，从而两全其美。不过，如果你有一个好的哈希函数，这并非必要。

**练习：** 说服你自己，如果你提取一个数字的低位，你会得到 2 的幂的余数。如果你想对 `m` 取余，你可以使用位运算 `n & (m - 1)` 来实现。如果 `m` 是 2 的幂，那么它只有一个位被设置。在这种情况下，`m - 1` 是低于该位的所有位被设置，其余位为零。与 `n` 进行逻辑与运算会提取出低位。位运算比取余数快得多，因此你可以用它来实现非常快速的索引分桶。不过，在 Python 中这并不重要，因为它不会给我们提供那种闪电般快速的代码，使得这种优化有意义。为了保持简单，我在代码中只会使用取余数。

## 冲突策略

现在我们可以将一个对象映射到一个哈希值，然后映射到列表中的一个桶，但是当有多个对象进入同一个桶时，我们该怎么办？文献中有许多策略，但最简单的是显而易见的那个：在每个桶中放置一个可以容纳元素的数据结构。在那里放一个集合是显而易见的选择，但由于我们现在正在实现一个集合，这样做感觉有点循环。我将使用 Python 的 `list`，但任何结构都可以。链表是一个常见的选择，因为它们简单且对于我们需要的操作来说速度很快。

所有操作首先通过哈希值和索引映射获取一个桶，然后添加、移除或检查元素是否在桶中。哈希表集合的整体可以像这样实现：

```python
class HashTableSet(object):
    def __init__(self, seq = ()):
        # 设置哈希表
        self.size = 64
        self.array = [[] for _ in range(self.size)]

        # 插入序列中的元素
        for value in seq:
            self.add(value)

    def get_bin(self, element):
        hash_val = hash(element)
        index = hash_val % self.size
        return self.array[index]

    def add(self, element):
        bin = self.get_bin(element)
        if element not in bin:
            bin.append(element)

    def remove(self, element):
        bin = self.get_bin(element)
        if element not in bin:
            raise KeyError()
        bin.remove(element)

    def __iter__(self):
        for bin in self.array:
            yield from bin

    def __contains__(self, element):
        bin = self.get_bin(element)
        return element in bin

    def __repr__(self):
        return 'HashTableSet(' + repr(list(iter(self))) + ')'
```

代码

```python
[[] for _ in range(self.size)]
```

创建了 `self.size` 个新列表。不要写成 `[[]] * self.size`，因为那只会给你 `self.size` 个指向同一个列表的引用。

仅凭其简洁性，这种数据结构就颇具吸引力，而且正如我们所见，它也很高效。然而，其分析依赖于对哈希函数工作效果的假设。那么，复杂度是多少呢？我们所有的操作都包含一次哈希函数求值，然后对同一个槽执行相同的操作。我们无法对哈希函数做出任何断言，因为它们依赖于数据本身，而非集合的实现方式；但如果你无法实现一个高效的哈希函数，那么这种数据结构就不适合你。我们暂且假设它是常数时间，这应该是合理的，因为哈希函数当然不能依赖于我们向表中添加了多少元素。它可能非常慢，但仍然是常数时间。

那么，所有操作的复杂度就与对列表的操作相同，而这些都是线性时间。是的，我们可以在 `add()` 中以常数时间向列表追加元素，但我们需要先搜索列表以避免插入时重复，所以即使在那里，我们也付出了线性代价。线性时间的操作听起来并不吸引人，那么我为什么说它是一种高效的数据结构呢？因为我们会扩展表，使得每个槽中预期的元素数量保持为常数。

## 分析

在分析哈希表时，我们通常使用术语*负载*，即表中元素数量除以表的大小，作为分析的一个参数。对于某些冲突解决策略，当负载增加时，性能会急剧下降，但我们的策略会优雅地降级。这并不意味着它是更好的策略——其他策略在低负载时表现更优——但这确实意味着，如果我们向表中放入过多元素，不必担心运行时间会大幅爆炸。

如果你将 *n* 个元素放入大小为 *m* 的表中，并且哈希函数和索引映射在 0 到 *m –* 1 范围内给我们一个均匀分布，那么每个槽预计会有 *n/m* 个元素（即负载）。这不是常数时间，但至少我们将线性时间操作除以了一个因子 *m*。

如果我们能将 *n/m* 保持在一个常数以下，就能获得常数时间操作，而要做到这一点，只需让 *m* 随着 *n* 的增长而增长。我们可以选择任何阈值，但例如，如果我们总是希望 *n* ≤ *m/*2，那么每个槽预计少于一个元素，操作预计就是常数时间。

## 调整大小

每次添加元素时调整表的大小很简单，但调整大小并不便宜。我们必须移动*所有*对象，因为它们映射到的索引可能已经改变。它们的哈希值相同，但当我们例如比之前多看一个比特位时，映射就会改变。因此，我们必须调整大小，但不能太频繁，才能获得常数时间操作。调整大小操作将花费线性时间，因为我们必须移动所有对象（并用新大小初始化一个新列表）。所以我们无法做出*所有*操作都是常数时间的分析。相反，我们可以进行*摊销*分析，这意味着当我们完成 *n* 次操作时，我们对花费的总时间设定一个上限。这种分析与我们在第 4 章中讨论的类似，当时我们论证了可以以常数时间向列表追加元素。

每次我们插入一个元素时，这是一个常数时间操作，但我们假装它比实际稍贵一些。例如，我们可以说插入操作花费了一次“计算”，但我们还在银行里存了四次，因此该操作的成本是“五次”计算（仍然是常数时间）。经过 *n/*2 次操作后，我们在银行里有 2*n* 可用于调整大小。因此，如果我们以两倍因子扩展表，花费 2*n* 时间，在插入 *n*/2 个元素后，我们只用了 5*n* 次“计算”，所以总时间在 *O*(*n*) 内。由于 *n* 次操作在 *O*(*n*) 内，我们就获得了摊销常数时间性能。

那么当元素数量减少时，调整大小又如何呢？拥有一个包含少量元素的大表本身并没有什么问题，只是浪费内存，但既然我们已经在处理调整大小，我们也不妨考虑缩小表的大小。这里我们必须小心。如果每次 *n* = *m/*2 时我们都扩展表，那么当 *n* 小于 *m/*2 时，我们不能缩小它。如果我们在添加和删除元素之间切换，就有可能在扩展和缩小之间交替。我们需要一个比 *m*/2 更低的阈值来进行缩小。

# 摊销分析与哈希表实现

如果你有一系列操作，最终得到一个大小为 `m` 的表，那么你执行的最少操作次数是 `m/2` 次插入，但你已经将这些操作花费在了调整大小上。
表中有 `n = m/2` 个元素，你的银行账户是空的。你可能在过程中删除了元素，
那么银行里会多一点，但这是最坏的情况。如果我们规定当 `n = m/4` 时缩小，
我们或许就能为这次操作存够钱，这次操作将花费 `m/2` 来为表构建新列表。
最坏的情况是你只进行删除。如果我们在过程中添加插入操作，就能为银行存更多钱。
因此，要从 `m/2` 降到 `m/4`，我们至少要进行 `m/4` 次删除，
这本身花费 `m/4`，然后还要为 `m/2` 存钱。所以每次删除存两次计算，
我们就再次获得了摊销常数时间。

## 哈希表实现

我在下面用调整大小功能扩展了哈希表：

```python
def next_power_of_two(n):
    # 不是最高效的解决方案
    # 但可能是最简单的
    power = 1
    while power < n:
        power *= 2
    return power

class HashTableSet(object):
    def __init__(self, seq=None, initial_size=8):
        # 确保初始大小为 2 的幂
        initial_size = next_power_of_two(initial_size)

        # 如果提供了序列，确保表足够大
        if seq is not None:
            initial_size = next_power_of_two(2 * len(seq))

        # 设置哈希表
        self.size = initial_size
        self.used = 0
        self.array = [[] for _ in range(initial_size)]

        # 插入序列元素
        for value in seq:
            self.add(value)

    def get_bin(self, element):
        hash_val = hash(element)
        index = hash_val % self.size
        return self.array[index]

    def resize(self, new_size):
        old_array = self.array
        self.size = new_size
        self.used = 0
        self.array = [list() for _ in range(new_size)]
        for bin in old_array:
            for x in bin:
                self.add(x)

    def add(self, element):
        bin = self.get_bin(element)
        if element not in bin:
            bin.append(element)
            self.used += 1
            if self.used > self.size / 2:
                self.resize(int(2 * self.size))

    def remove(self, element):
        bin = self.get_bin(element)
        if element not in bin:
            raise KeyError()
        bin.remove(element)
        self.used -= 1
        if self.used < self.size / 4:
            self.resize(int(self.size / 2))

    def __iter__(self):
        for bin in self.array:
            yield from bin

    def __contains__(self, element):
        bin = self.get_bin(element)
        return element in bin

    def __repr__(self):
        return 'HashTableSet(' + repr(list(iter(self))) + ')'
```

我希望表的大小是 2 的幂，因为提取低位比特比计算模运算更高效。不过，在实现中我仍然使用了模运算，因此在构造函数中向上取整并非严格必要。但我还是这样做了，以防将来决定使用位操作版本来进行映射。
如果我们选择使用质数作为表的大小，就不能这样将大小加倍或减半。因为质数在数轴上的分布并非如此。如果你想采用那种方式，可以使用一个大小约为两倍关系的质数表。

### 练习

**练习：** 为集合实现 `__len__()` 方法。

**练习：** 当我们调整大小时，会重新计算所有对象的哈希值。计算哈希值可能是一项昂贵的操作，而且该值对于对象来说从不改变，因此这似乎有些浪费。你能更新实现，将哈希值与对象一起保存，并在调整大小时使用它吗？当然，你仍然需要进行桶映射，但可以重用哈希值。

## 字典

从集合过渡到字典并不是一个棘手的步骤。你可以将字典视为一个保存键值对的集合。它并不完全是这样，因为对于集合，我们需要通过整个数据来访问元素，而不仅仅是键，但差异可以忽略不计。下面，我基于哈希表集合实现了一个字典。我鼓励你尝试基于我们见过的其他集合之一来实现字典。

Python 中字典的语法是：

```python
table[key] = val
print(table[key])
key in table
del key
```

分别用于添加键值映射、获取与键关联的值、检查键是否在字典中，以及删除键值绑定。
要实现这些功能，我们需要实现的魔法方法是 `__setitem__()`、`__getitem__()`、`__contains__()` 和 `__delitem__()`。
设置键值绑定相当于向集合中添加元素。集合没有“获取值”的操作，但我们有 `__contains__()`。我们曾使用 `remove()` 方法来删除集合中的元素，但现在我们将使用 Python 的语法。

除了桶中包含键值对，并且我们需要更新键值对而不是仅仅从列表中删除元素之外，与之前的哈希表相比没有太多变化。我相信你能解读代码并理解哈希字典的工作原理：

```python
def next_power_of_two(n):
    # 不是最高效的解决方案
    # 但可能是最简单的
    power = 1
    while power < n:
        power *= 2
    return power

def get_bin_index(bin, key):
    for i, (k, v) in enumerate(bin):
        if k == key:
            return i
    return None

class HashTableDict(object):
    def __init__(self, seq=None, initial_size=8):
        # 确保初始大小为 2 的幂
        initial_size = next_power_of_two(initial_size)

        # 如果提供了序列，确保表足够大
        if seq is not None:
            initial_size = next_power_of_two(2 * len(seq))

        # 初始化表
        self.size = initial_size
        self.used = 0
        self.array = [list() for _ in range(initial_size)]

        # 插入序列元素
        for key, val in seq:
            self[key] = val

    def get_bin(self, key):
        hash_val = hash(key)
        index = hash_val % self.size
        return self.array[index]

    def resize(self, new_size):
        old_array = self.array
        self.size = new_size
        self.used = 0
        self.array = [list() for _ in range(new_size)]
        for bin in old_array:
            for key, val in bin:
                self[key] = val

    def __setitem__(self, key, value):
        bin = self.get_bin(key)
        idx = get_bin_index(bin, key)
        if idx is None:
            bin.append((key, value))
            self.used += 1
            if self.used > self.size / 2:
                self.resize(2 * self.size)
        else:
            bin[idx] = (key, value)

    def __getitem__(self, key):
        bin = self.get_bin(key)
        idx = get_bin_index(bin, key)
        if idx is None:
            raise KeyError(key)
        else:
            k, v = bin[idx]
            return v

    def __delitem__(self, key):
        bin = self.get_bin(key)
        idx = get_bin_index(bin, key)
        if idx is None:
            raise KeyError(key)
        else:
            bin.pop(idx)
            self.used -= 1
            if self.used < self.size / 4:
                self.resize(int(self.size / 2))

    def __contains__(self, key):
        bin = self.get_bin(key)
        idx = get_bin_index(bin, key)
        return idx is not None

    def __iter__(self):
        for bin in self.array:
            for k, v in bin:
                yield k

    def __repr__(self):
        return 'HashTableDict(' + repr(list(iter(self))) + ')'
```