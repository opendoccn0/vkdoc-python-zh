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

迭代器

我们的集合接口要求能够对树进行迭代，如何实现这一点可能不那么显而易见，但生成器和递归可以帮我们做到：

```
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

分析
所有三个操作——`contains()`、`insert()` 和 `remove()`——都涉及沿树向下进行固定次数的搜索（`remove()` 可能需要三次：一次查找节点，一次查找最右节点，一次删除它；其他操作只需一次）。在每次搜索中，每个节点上花费的时间是常数。因此，操作的成本与树的深度成正比。
树的深度是多少？这取决于树的平衡程度。如果一棵树只有右子树或只有左子树，如图 14-2 中最左和最右的树那样，那么从根节点到最深叶子节点需要经过 *n* 个节点。如果树是这样的形状，搜索操作的时间复杂度为 *O*(*n*)。那么排序算法的时间复杂度将是 *O*(*n*²)，而我们正在实现的集合操作也将花费线性时间。如果树是平衡的，即每个节点左右两侧的节点数大致相等，那么深度就是对数级的。其论证与我们在分析二分查找时相同：向下搜索时，每次递归调用都会将问题规模减半，而在到达单个元素之前，将 *n* 减半的次数不会超过 *O*(log *n*) 次。如果树是平衡的，所有操作的时间复杂度都是 *O*(log *n*)，而利用搜索树进行排序则能得到 *O*(*n* log *n*) 的算法。

将操作封装到集合类中

我们已经拥有了集合抽象数据结构所需的所有操作，但它们是以函数形式存在的，因此我们应该将它们封装到一个类中。这相对简单：

```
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

图 14-5
搜索树上的两个持久化操作

持久化与临时性数据结构
在所有函数中，我都没有修改任何节点，尽管我在解释 `remove()` 算法时，描述得好像是将最右值放入了要删除的节点中。我并没有那样做。在所有函数中，我都是在递归返回时构建新树。这样做部分是为了避免处理无法更新的空节点时遇到的大多数特殊情况，但更主要的原因是，我现在想向您介绍两种不同的数据结构：*持久化* 和 *临时性*。
持久化数据结构是指，无论对其执行多少次操作，它都保持不变；而临时性数据结构则是指，每次操作都可能改变数据结构。听起来可能有些疯狂，我们竟然会对永远无法修改的数据结构感兴趣，尤其是当我们想要实现像集合这样，本质上需要添加或删除元素来修改它们的东西时。然而，持久化并非完全如此。它的意思是，如果我有一个数据结构的引用，而你对它执行了一个操作，我的数据结构不会改变——你的操作结果会反映在你的那份上。
考虑图 14-5，我们从一棵只有一个引用的树开始。我们插入一个元素并将结果保存到另一个变量中，但从第一个变量的视角来看，树并没有改变。它持有一棵树，而另一个变量持有另一棵树。树的部分节点是共享的；这里共享的是值为 1 和 8 的节点，一般来说，任何不在递归路径上的节点都会被共享——毕竟，我们只在函数调用返回时才构建新树，因此只能在那里创建新节点。插入操作之后，我们对第二棵树执行了一个操作，删除了数字 6，最终得到了另一棵新树。不过，前两棵树仍然存在，如果我们想使用它们，完全可以。
这就是数据结构持久化的含义。当我们执行一个操作时，会得到一个新的数据结构，而不会改变其他变量正在引用的任何内容。

第 13 章中的单向链表几乎就是一种持久化数据结构。如果我们纯粹以递归方式实现它们，可以通过构建一个新链表来插入或删除一个链接，同时保持原链表不变：

```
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
为什么我们要关心持久化与临时性数据结构的区别？老实说，在本书中我们不会深入探讨，但在某些应用中，使用持久化结构会更方便。例如，假设你有一个算法，其代码会对数据结构进行多次更新，但这段代码可能会抛出异常。如果异常被抛出，你通常不知道数据结构是否处于一致状态；你不知道代码在异常发生前对它做了什么。如果你想回到调用失败代码之前的状态，可能会相当棘手。然而，如果你使用持久化数据结构，调用前的结构在异常抛出时仍然可用，因为你运行的代码只生成了新的数据结构，并没有改变你已有的数据。持久化数据结构另一个大放异彩的领域是并发，多个线程同时操作同一份数据（本书不讨论此话题）。在这种情况下，如果线程操作的是持久化数据结构，它们可以共享数据，同时只看到自己的更改。持久化数据结构不仅仅是学术兴趣，它们在实践中也很有用。只是本书的篇幅不允许我们深入探讨这些主题。
当然，你总是可以复制数据结构中的所有元素并创建一个新的，从这个意义上说，你总是可以构建持久化结构。然而，这通常代价高昂，正如其听起来那样。当我们关心持久化数据结构时，是指我们能够以更低的成本创建新副本，同时保留部分原始结构。如果我们有一个平衡搜索树，并使用上述实现进行操作，那么每次操作都能在对数时间内得到一个完全独立的新集合。
一个经验法则是：如果你能使用递归来实现对数据结构的操作，并在递归返回时构建新的节点、链接等，那么你就可以实现持久化数据结构。通常，这样做不会带来显著的时间开销，尽管原地修改同一结构的迭代算法在实践中更快。无论搜索树是否是临时性的，你都能获得对数时间的操作，因此从渐近意义上讲，获得持久化结构并不会损失太多时间。对于某些数据结构，你无法实现持久化，因为操作必须破坏性地修改底层数据——我们稍后会看到的哈希表就是这样工作的——而对于某些数据结构，破坏性操作可以比持久化操作更快。

一种迭代解法
现在，我们转向搜索树的迭代实现，并在操作中修改节点，从而得到一个临时性数据结构。迭代方法通常比递归方法更快，这也是值得考虑这种方法的原因。我们还避免了递归调用中栈空间耗尽的问题——尽管，如果我们能保持树的平衡，并且递归深度不超过 *O*(log *n*)，这不太可能成为问题。尽管如此，我们仍需了解一种替代方案。

我们的三个操作——`contains()`、`insert()` 和 `remove()`——都将使用此函数来获取要操作的节点：

```
def find_node(node, value):
    p, n = None, node
    while n:
        if n.value == value:
            return n
        elif n.value > value:
```


# 向左移动
p, n = n, n.left
elif n.value < value:

# 向右移动
p, n = n, n.right
return p
```

该函数用于查找某个值所在的节点（如果该值存在于树中），否则返回应插入该值的父节点（如果我们打算插入的话）。
它的操作就是沿着树向下遍历，根据节点中的值和我们要搜索的值决定向左或向右移动，然后如果节点包含该值则返回该节点，如果因为必须进入空子树而无法继续向下，则返回该节点。它通过`while`循环而非递归实现，但本质上是相同的搜索过程。我们用变量`p`跟踪当前节点的父节点。初始时将其设为`None`，但每次向下移动树时都会更新它。如果调用函数时`n`为`None`，我们将其视为错误；在第一次迭代中，我们要么返回`n`（而非`p`），要么将`p`设置为有效节点。当向左或向右移动时，我们将`p`设为`n`，从而记住`n`现在所引用的新节点的父节点。如果搜索过程中`n`变为`None`，则返回`p`。

一旦有了这个函数，`contains()`函数的实现就非常简单了：

```
def contains(node, value):
    return find_node(node, value).value == value
```

我们获取该值应处的节点，然后测试该值是否确实在那里，或者我们是否只找到了该值*应该*在树中的位置。

插入操作也并不复杂。我们获取该值应处的节点，如果它已经存在，则操作完成。否则，我们需要将该节点中的空子树替换为一个包含该值的新节点：

```
def insert(node, value):
    n = find_node(node, value)
    if n.value == value:
        return # 已存在
    elif n.value > value:
        n.left = Node(value)
    else:
        n.right = Node(value)
```

现在，对于`remove()`函数，我们遇到了一个问题。在递归解法中，我们返回一个已从子树中移除该值的树，并在递归返回时，将这棵树插入到父节点的正确位置。如果我们使用`find_node()`找到要删除的节点，我们就没有对父节点的引用，因此无法更新它。从节点获取父节点最简单的方法是在节点中添加对父节点的引用，所以我们这样做：

```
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

这产生了一个循环数据结构：子节点指向父节点，父节点又指回子节点，这会影响垃圾回收的效率（回顾我们在第 13 章中的讨论）。对于搜索树，当我们显式删除节点时，不必担心这个问题。每当我们从树中移除一个节点时，当我们向父节点插入新的子树时，我们会替换父节点中指向被删除节点的指针。这打破了循环结构，被删除的节点将被垃圾回收。但是，如果我们在树中仍有子树存在的情况下删除对树根的引用，那么循环结构仍然存在，这可能是我们需要处理的问题。
我现在将忽略它，因为节点最终总会被垃圾回收，但我将在本节末尾回到这个问题。

我们需要在向树中添加节点时设置父节点引用，因此我们修改`insert()`来实现这一点：

```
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

```
def get_rightmost(node):
    while node.right is not None:
        node = node.right
    return node
```

你也可以使用`get_node()`函数来获取；如果`n`是我们要删除的节点，`get_node(n.left, n.value)`会搜索一个比`n.left`中所有值都大的`n.value`（根据搜索树的不变性），这也会给出`n.left`中最右侧的值。我们不能用空树调用这个函数，但在`remove()`函数中，如果原始节点没有左子树，我们永远不会获取最右侧的节点。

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



垃圾回收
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


