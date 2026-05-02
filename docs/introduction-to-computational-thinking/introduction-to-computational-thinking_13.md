# 13. 序列

我们将实现的第一个抽象数据结构是*序列*。我们已经知道这种数据类型，因为 Python 内置了列表，但现在我们将自己实现它。你不太可能需要自己实现序列，尽管存在一些在操作上有不同权衡的替代实现。Python 的实现高效且易于使用，没有必要实现你已经拥有的东西。然而，学习如何为像这样的简单结构构建自己的类型是有充分理由的，这样你就能在将来需要时构建更复杂的数据结构。

我们首先指定抽象数据结构，即我们希望序列提供的操作。我们将保持简单，只要求少数几个操作，尽管 Python 的实现提供了更多。

## 序列

你可以用 Python 的列表做很多事情，但我们将把序列的接口（即抽象数据结构）定义为：我们可以追加一个元素，获取给定元素首次出现的索引，以及通过索引获取和设置元素。

使用 Python 的内置列表类型，我们可以像这样实现这个接口：

```
class ListSequence(object):
    def __init__(self):
        self.sequence = []
    def append(self, element):
        self.sequence.append(element)
    def get_at_index(self, index):
        return self.sequence[index]
    def set_at_index(self, index, value):
        self.sequence[index] = value
    def __repr__(self):
        return repr(self.sequence)
```

`__repr__()` 函数不是抽象数据结构接口的一部分。尽管如此，只要可能，你应该编写这个方法，因为它能让你更容易地交互式探索代码，并在出现问题时调试数据结构。

抽象数据结构不仅仅是方法。对于所有实现，它们需要做同样的事情。我们已经非正式地定义了这一点，这在大多数情况下已经足够，我很少看到需要更严格定义的情况。因此，在探索替代实现时，我将假设我们就方法应该做什么达成一致。

实现可以在操作的效率上有所不同，但它们必须在方法的行为上保持一致。然而，这也包括错误处理。在这个实现中，`append()` 方法不会引发任何异常，但如果元素不在列表中，或者我们尝试访问越界的索引，其他三个操作会引发异常。如果我们希望能够将一个实现替换为另一个实现，所有实现都应该使用相同的异常，因此我们需要指定这些异常是什么。我们还需要考虑特殊情况，并确保所有实现都以相同的方式处理它们。

例如，对于列表，你可以使用负索引。使用 Python 列表的数据结构很容易实现这一点，但并非总是如此。我们应该要求所有实现都以相同的行为处理负索引，无论实现起来有多困难吗？还是应该将其视为错误，即使你有一个列表？

这些都是设计决策，你可以自由选择你认为最合适的。对于我们的实现，我将选择不允许负索引；它们应该引发异常。

**练习：** 创建一个 `ListSequence` 实例，并使用无效输入调用 `get_at_index()` 和 `set_at_index()`，看看会得到哪些异常。

这两个函数会给你 `IndexError`。这听起来是一个合理的错误，因此对于我的错误处理，我将选择所有实现都应该引发与列表实现相同的异常。对于负索引，我将显式引发 `IndexError`，因为列表不会为我们这样做：

```
class ListSequence(object):
    def __init__(self):
        self.sequence = []
    def append(self, element):
        self.sequence.append(element)
    def get_at_index(self, index):
        if index < 0:
            raise IndexError("Negative index")
        return self.sequence[index]
    def set_at_index(self, index, value):
        if index < 0:
            raise IndexError("Negative index")
        self.sequence[index] = value
    def __repr__(self):
        return repr(self.sequence)
```

好了，现在我们有了一个抽象数据结构的定义，并且使用 Python 的列表有了一个具体的实现。



## 链表序列

现在，我们将尝试在不使用 Python 内置列表的情况下实现序列接口。我们可以使用的最直接的结构之一是*链表*。顾名思义，链表是一个由*链接*组成的序列。一个链接包含一个值以及指向序列中下一个链接的引用。你可以说，链表是一个包含一个元素和另一个链表或 `None` 的链接。这是一个递归定义。链表由第一个元素和另一个列表组成，具有这种属性的数据结构被称为*递归数据结构*。递归数据结构并没有什么更微妙之处；它们只是递归定义的，既然你已经熟悉了递归，你就能明白为什么这个名称并不花哨。

![../images/511167_1_En_13_Chapter/511167_1_En_13_Fig1_HTML.png](img/511167_1_En_13_Fig1_HTML.png)

图 13-1

一个包含序列 1、2 和 3 的链表

我们可以像这样定义一个链接：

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
```

唯一重要的部分是 `__init__()` 方法。我们设置列表的第一个元素以及包含剩余列表的下一个链接。`__repr__()` 方法仅用于调试目的。

我们将使用 `None` 来表示空列表。一个列表从一个链接开始，直到 `next` 为 `None`。这样我们就看到了最后一个元素。在图形上，我们像图 13-1 那样绘制链表。我们将元素放在方框中，并用箭头表示 `next` 属性。

链接并不提供我们想要的序列接口，我也不会为它们添加这些操作。我们可以这样做，但更简单的方法是将链表包装在另一个类中，该类为我们的序列数据结构提供接口。我们希望将链接视为非常简单的数据结构，本身不包含方法，因为我们总是集体地对它们进行操作。为了提供序列接口，我们构建一个数据结构，通过引用列表中的第一个链接来持有链表。

对于递归数据结构，操作的递归实现通常是最简单的，这里也是如此。对于 `append()`，我们说基本情况是空列表 `None`。要向空列表追加元素，我们必须创建一个单独的链接，其中包含我们要追加的值，并将 `None` 作为 `next` 链接。对于递归情况，我们返回一个新的链表，方法是创建一个链接，该链接持有输入列表第一个链接中的值，并且其 `next` 是向原始列表的 `next` 追加元素的结果：

```
def append(link, element):
if link is None:
return Link(element, None)
else:
return Link(link.element,
append(link.next, element))
```

这个 `append()` 并没有为我们的抽象数据结构实现操作。它返回一个更新后的列表，而抽象数据结构的操作是修改一个现有的列表。这没问题；我们会在包装类中处理。

对于 `get_at_index()` 和 `set_at_index()`，我们使用 `index` 作为一个累加器，每次移动到下一个链接时，我们就将其递减。这样，它就能捕获我们距离目标索引还有多远，如果索引达到零，那么我们就找到了正确的链接：

```
def get_at_index(link, index):
if link is None:
raise IndexError("Index out of bounds")
if index == 0:
return link.element
return get_at_index(link.next, index - 1)
def set_at_index(link, index, value):
if link is None:
raise IndexError("Index out of bounds")
if index == 0:
link.element = value
else:
set_at_index(link.next, index - 1, value)
```

我们在这里不检查索引是否为负数；这留给包装类处理。包装类可以像这样：

```
class LinkedListSequence(object):
def __init__(self):
self.links = None
def append(self, element):
self.links = append(self.links, element)
def get_at_index(self, index):
if index < 0:
raise IndexError("Negative index")
return get_at_index(self.links, index)
def set_at_index(self, index, value):
if index < 0:
raise IndexError("Negative index")
set_at_index(self.links, index, value)
def __repr__(self):
return repr(self.links)
```

这些方法调用同名的全局函数。名称不会冲突，因为你需要编写“`self.`”前缀来调用方法——它们位于对象自身的命名空间中——所以当你只写函数名时，你得到的是全局函数。

**练习：** 为了感受如何在列表上编写递归函数，尝试实现一个函数 `drop()`，它从列表中移除 `k` 个元素，即返回一个新列表，该列表包含输入列表中除前 `k` 个之外的所有元素。

**练习：** 编写一个函数 `take()`，它创建一个只包含列表前 `k` 个元素的列表。

**练习：** 编写一个函数 `reverse()`，它反转一个链表。最简单的方法是向你的函数添加一个累加器，用于构建新列表。对于你递归到的每个链接，你可以将元素前置到该累加器中。当你到达列表末尾时，你可以返回累加后的列表。



### 迭代解法

根据经验法则，为递归数据结构编写递归函数更容易，但我们并非必须这样做。在许多情况下，我们只需付出极少的额外努力就能得到迭代解法。这些解法通常效率更高，并且能避免深度递归带来的潜在问题——对于长序列来说，这可能是个问题。

如果采用迭代方法，我们就不需要额外的函数。由于不进行递归，我们可以直接在 `LinkedListSequence` 中操作列表。要遍历链表，我们使用一个指向当前链接的变量 `link`。当需要移动到下一个链接时，我们更新变量 `link = link.next`。这将成为我们所有方法的基本模式。对于 `get_at_index()` 和 `set_at_index()`，其实现相对直接：

```
def get_at_index(self, index):
if index < 0:
raise IndexError("Negative index")
link = self.links
while link is not None:
if index == 0:
return link.element
link = link.next
index -= 1
raise IndexError("Index out of bounds")
def set_at_index(self, index, value):
if index < 0:
raise IndexError("Negative index")
link = self.links
while link is not None:
if index == 0:
link.element = value
return
link = link.next
index -= 1
raise IndexError("Index out of bounds")
```

我们递减索引值，这样当索引归零时，我们就知道找到了正确的索引。你也可以使用另一个变量并递增它直到达到目标索引，但我们采用的方法同样简单。当 `while` 循环结束时，说明我们已经遍历到列表末尾仍未找到目标，因此在此处抛出异常。如果这两个方法找到了目标，它们会在到达此点之前返回。

对于 `append()`，我们需要处理一个特殊情况。我们不能直接遍历到列表末尾，因为我们需要更新倒数第二个链接。进入循环时，列表必须非空，并且我们会持续遍历直到其 `next` 引用为 `None`。然后我们就可以在其后追加一个新链接。这意味着如果初始列表为空，我们就无法进入循环，因此需要单独处理这种情况：

```
def append(self, element):
if self.links is None:
self.links = Link(element, None)
return
link = self.links
while link.next is not None:
link = link.next
link.next = Link(element, None)
```

对于索引相关函数，我们需要搜索整个列表来查找目标，但对于 `append()`，我们或许可以做得更好。我们不能直接追加到列表末尾，因为必须先找到最后一个链接。但如果我们同时保留对列表头部和尾部的引用呢？这样我们就可以在常数时间内获取最后一个链接，将其 `next` 引用指向一个新链接，同时将 `last` 引用也指向这个新链接：

```
class LinkedListSequence(object):
def __init__(self):
self.links = None
self.last = None
def append(self, element):
if self.links is None:
self.links = Link(element, None)
self.last = self.links
return
self.last.next = Link(element, None)
self.last = self.last.next
# 其他方法在此处
```

### 添加哨兵元素

同样，当列表为空时我们又遇到了特殊情况。有时特殊情况无法避免，但由于它们需要额外的代码，且这些代码往往容易出错，我们应该尽量减少这类情况。对于链表，有一个简单的解决方法。我们可以在列表头部使用一个“哨兵”链接。这样，就始终存在第一个和最后一个元素。对于 append 操作，现在只需要两次赋值，但对于所有其他方法，你必须从哨兵元素的 `next` 引用开始搜索：

```
class LinkedListSequence(object):
def __init__(self):
self.dummy = Link(None, None)
self.last = self.dummy
def append(self, element):
self.last.next = Link(element, None)
self.last = self.last.next
def get_at_index(self, index):
if index < 0:
raise IndexError("Negative index")
link = self.dummy.next
while link is not None:
if index == 0:
return link.element
link = link.next
index -= 1
raise IndexError("Index out of bounds")
def set_at_index(self, index, value):
if index < 0:
raise IndexError("Negative index")
link = self.dummy.next
while link is not None:
if index == 0:
link.element = value
return
link = link.next
index -= 1
raise IndexError("Index out of bounds")
def __repr__(self):
return repr(self.dummy.next)
```

哨兵元素是一个值为 `None` 的链接，但我们在链接中放入什么值并不重要——我们从不查看它。哨兵元素的存在仅仅是为了让 `append()` 更简单，并且在所有搜索操作中，我们都会跳过它。除了必须显式处理的负索引外，在这个实现中我们没有任何特殊情况。

如果只有一个地方需要处理特殊情况，就像之前的实现那样，我通常不会费心去寻找变通方法。但如果你发现自己有很多方法都需要处理特殊情况（例如处理空列表），那么找到消除这些特殊情况的方法就是值得的。像我们刚刚添加的链接这样的哨兵元素，通常能解决这个问题。

### 复杂度分析

现在来分析操作的复杂度。对于两种实现，append 操作都是常数时间操作，不过列表实现具有均摊常数时间复杂度，而链表的所有 append 操作都是常数时间。对于 `get_at_index()` 和 `set_at_index()`，列表操作是常数时间，而链表实现则是线性时间。



### 拼接

仅基于这三种操作，Python 列表是更好的选择。它从不更慢，有时甚至更快。然而，在某些操作上，链表的表现优于 Python 列表。其中之一就是列表拼接。Python 列表有一个 `extend()` 方法，可以将一个列表中的元素添加到另一个列表中。我们可以将其添加到我们的抽象数据结构中，对于列表版本，我们可以通过调用底层列表的 `extend()` 方法来实现：

```
def extend(self, other):
self.sequence.extend(other.sequence)
```

`other` 参数应该是一个 `ListSequence` 对象，而不是一个 `list`，因此我们通过 `other.sequence` 获取其底层列表。

对于 Python 列表，你至少需要复制 `other` 中的所有元素，如果这些元素无法放入为 `self.sequence` 分配的内存中，那么 `self.sequence` 中的元素也必须被复制。该操作的时间复杂度为 *O*`(`*n*`)`。

对于链表，我们扩展一个列表所需的全部操作就是将最后一个链接的 `next` 指针指向 `other` 序列的头部：

```
def extend(self, other):
self.last.next = other.dummy.next
if other.last != other.dummy:
self.last = other.last
```

我们需要跳过 `other` 的 `dummy` 元素，因为我们不需要它，并且我们需要将 `self.last` 指向 `other` 中的最后一个链接。然而，我们不希望 `last` 指向另一个序列的虚拟元素，因此我们只对非空序列移动 `last`。所以，如果 `other.last` 等于 `other.dummy`，我们就保持 `self.last` 不变。这是一个特殊情况，但我们将在下一节中解决它。运行时间为 *O*`(`1`)`，因为我们只更新了两个引用。

诚然，这两种实现的行为并不完全相同，但差异很微妙。对于 `list` 实现，我们复制了 `other` 列表中的所有元素，因此如果我们之后修改了 `other`，它不会影响我们添加了 `other` 的列表。对于链表，两个序列在拼接后会共享链接；参见图 13-2（其中灰色框是虚拟元素）。如果我们拼接序列 1 和序列 2，那么序列 1 的最后两个元素现在将与序列 2 中的两个元素相同。如果你通过任一序列修改元素，另一个序列也会随之改变。

![../images/511167_1_En_13_Chapter/511167_1_En_13_Fig2_HTML.png](img/511167_1_En_13_Fig2_HTML.png)

图 13-2

拼接链表

通常，对于链表，你可以拥有多个引用相同链接的列表。偶尔，这很有用，因为它节省了内存。尽管如此，除非对你的程序至关重要，否则我不建议你利用这一点，因为修改它们时会产生副作用。

如果你想要常数时间的拼接，那么你就得允许一个序列隐式地修改另一个序列。你无法在你的 `list` 实现中获得相同的行为，因为拼接后两个序列是完全独立的。要使两种实现获得相同的行为，唯一的方法是在链表实现中复制链接。

**练习：** 编写一个函数或方法来复制一个链表。

有许多算法中，常数时间的拼接对运行时间至关重要，并且这些算法通常不会在将一个列表与另一个列表拼接后更新它。从技术上讲，它们不提供相同的接口，但在这些算法的上下文中，它们提供了完全相同的行为。在这种情况下，你需要权衡选择哪种序列数据结构。通过索引进行常数时间的元素访问比常数时间的拼接更重要吗？这取决于你需要这些数据结构做什么。对于抽象数据结构的具体实现，你几乎总是有多种可能性，它们在操作的性能上有所不同。你应该根据你的需求来选择。

### 添加删除首元素的操作

我们可以添加到序列的另一个操作是删除第一个元素；我们称之为 `remove_first()`。对于链表解决方案，我们可以这样实现：

```
def remove_first(self):
self.sequence.pop(0)
```

它会复制除第一个元素之外的所有元素，这是为了保持元素在连续内存中所必需的。因此，这是一个 *O*(*n*) 操作。

对于链表，我们需要将虚拟链接的 `next` 指针移动到列表中的下一个元素；这样，我们就跳过了第一个元素，实际上也就删除了它。实现可以如下所示：

```
def remove_first(self):
if self.dummy.next is None:
raise IndexError("空序列")
self.dummy.next = self.dummy.next.next
if self.dummy.next is None:
self.last = self.dummy
```

第一个检查，针对空序列，是必要的。我们可以尝试直接更新 `dummy.next` 链接，但如果它是 `None`，我们会得到一个异常，无论如何我们都得捕获它并将其转换为 `IndexError`，所以显式检查更简单。

下一条语句更新了 `next` 引用，因此我们跳过了第一个元素。最后一条语句处理一个特殊情况。如果序列只包含一个元素，那么 `self.last` 指向我们正在删除的元素。让它指向那里不会带来任何好处，所以如果是这种情况，我们让 `self.last` 指向虚拟元素。在刚刚用虚拟对象解决了第一个特殊情况之后，又出现另一个特殊情况，这很烦人，但以我们当前的实现无法摆脱它。我将在下一节中展示一种解决方法。

`list` 解决方案以线性时间运行，因为我们需要复制序列的元素，而链表操作是常数时间。

如果我们能删除序列中的第一个元素，那么是否也能在开头添加一个元素呢？对于列表实现，我们可以这样做：

```
def prepend(self, element):
self.sequence.insert(0, element)
```

我们需要复制所有旧元素，因为元素需要位于相邻的内存中，所以此操作会在将新元素放在开头之前复制所有现有元素。因此，该操作的时间复杂度为 *O*(*n*)。

对于链表解决方案，我们需要创建一个新链接，该链接的 `next` 指针应指向前一个链接，并且 `dummy.next` 应指向新链接：

```
def prepend(self, element):
new_link = Link(element, self.dummy.next)
if self.last == self.dummy:
self.last = new_link
self.dummy.next = new_link
```

当我们在空列表前添加元素时，又出现了一个特殊情况，但我们将在下一节中解决它。问题在于，当我们进行前置添加时，`last` 引用指向虚拟元素。那么它应该被更新为指向新链接。如果它已经指向一个非虚拟链接，则应保持指向该链接。

此方法仅更新引用，因此它以常数时间运行。



### 移除最后一个元素

如何实现移除序列中最后一个元素的操作？对于 Python 列表，你可以使用 `pop()` 方法来实现，因此让我们为列表实现一个 `remove_last()` 方法：

```
def remove_last(self):
self.sequence.pop()
```

只要序列不为空，该方法就会移除序列中的最后一个元素；如果序列为空，则会引发 `IndexError` 异常。`pop()` 方法的时间复杂度是常数时间——通常，只要你只修改 Python `list` 的末尾，操作就是常数时间。

对于链表解决方案，我们无法使用 `self.last` 引用来移除最后一个元素。我们需要修改的是最后一个链接*之前*的链接。我们唯一的选择是遍历整个链表，直到找到倒数第二个链接——我们可以通过它的 `next` 引用是最后一个链接 `self.last` 来识别它。一旦找到它，我们就将其 `next` 引用设置为空列表，从而删除最后一个元素，并将 `self.last` 移动到指向新的最后一个元素：

```
def remove_last(self):
if self.dummy.next is None:
raise IndexError("Empty sequence")
link = self.dummy
while link.next != self.last:
link = link.next
link.next = None
self.last = link
```

由于我们需要扫描整个列表，运行时间为 *O*(*n*)。

修改列表末尾的问题在于我们无法看到最后一个元素之前的元素。我们的链接只指向下一个链接，而不是前一个链接。在下一节中，我们将改变这一点，实现*双向链表*。

在开始之前，让我们总结一下到目前为止的完整实现，因为新方法分散在文本中：

```
class ListSequence(object):
def __init__(self):
self.sequence = []
def append(self, element):
self.sequence.append(element)
def prepend(self, element):
self.sequence.insert(0, element)
def get_at_index(self, index):
if index < 0:
raise IndexError("Negative index")
return self.sequence[index]
def set_at_index(self, index, value):
if index < 0:
raise IndexError("Negative index")
self.sequence[index] = value
def extend(self, other):
self.sequence.extend(other.sequence)
def remove_last(self):
self.sequence.pop()
def remove_first(self):
self.sequence.pop(0)
def __repr__(self):
return repr(self.sequence)
class Link(object):
def __init__(self, element, next):
self.element = element
self.next = next
def __repr__(self):
return 'Link({}, {})'.format(
repr(self.element),
repr(self.next)
)
class LinkedListSequence(object):
def __init__(self):
self.dummy = Link(None, None)
self.last = self.dummy
def append(self, element):
self.last.next = Link(element, None)
self.last = self.last.next
def prepend(self, element):
new_link = Link(element, self.dummy.next)
if self.last == self.dummy:
self.last = new_link
self.dummy.next = new_link
def get_at_index(self, index):
if index < 0:
raise IndexError("Negative index")
link = self.dummy.next
while link is not None:
if index == 0:
return link.element
link = link.next
index -= 1
raise IndexError("Index out of bounds")
def set_at_index(self, index, value):
if index < 0:
raise IndexError("Negative index")
link = self.dummy.next
while link is not None:
if index == 0:
link.element = value
return
link = link.next
index -= 1
raise IndexError("Index out of bounds")
def extend(self, other):
self.last.next = other.dummy.next
if other.last != other.dummy:
self.last = other.last
def remove_first(self):
if self.dummy.next is None:
raise IndexError("Empty sequence")
self.dummy.next = self.dummy.next.next
if self.dummy.next is None:
self.last = self.dummy
def remove_last(self):
if self.dummy.next is None:
raise IndexError("Empty sequence")
link = self.dummy
while link.next != self.last:
link = link.next
link.next = None
self.last = link
def __repr__(self):
return repr(self.dummy.next)
```

## 双向链表

为了在常数时间内删除列表中的最后一个元素，`last` 引用必须能够访问它前面的链接。因此，一种自然的方法是向我们的链接添加一个引用，使它们既能访问列表中的下一个链接，也能访问前一个链接：

```
class DoublyLink(object):
def __init__(self, element, previous, next):
self.element = element
self.previous = previous
self.next = next
def __repr__(self):
return 'DoublyLink({}, {})'.format(
repr(self.element),
repr(self.next)
)
```

在 `__repr__()` 中，我只打印链接的 `next`。尝试同时获取前一个和下一个会导致无限递归，因为如果我们尝试打印下一个，而那个又尝试打印它的前一个引用，那么我们就回到了起点。

当我们构造一个序列时，我们创建一个虚拟的双向链接而不是单向链接，但除此之外，没有任何变化：

```
class DoublyLinkedListSequence(object):
def __init__(self):
self.dummy = DoublyLink(None, None, None)
self.last = self.dummy
```

更新 `append()` 也很直接。我们创建一个包含新元素的新链接，并将最后一个链接作为其 `previous` 指针。然后我们将 `last` 移动到新链接：

```
def append(self, element):
self.last.next = DoublyLink(element, self.last, None)
self.last = self.last.next
```

在 prepend 时，我们必须创建一个链接，其前一个链接是虚拟链接，`dummy` 指向的链接是其 `next` 链接。然后 `dummy` 必须指向新链接，因为现在它应该是列表的第一个链接。最后，我们需要将新链接的 `next` 链接的 `previous` 链接设置为指向新链接（这有点拗口，但请参见图 13-3，其中虚线边表示旧指针，实线边表示当前/新指针）。然而，当列表为空时，我们有一个特殊情况，即当 `dummy` 的 `next` 链接是 `None` 时；请参见图 13-4。我们不能让 `None` 指回新链接，因此那里没有指针需要更新，并且由于列表为空时 `last` 指向虚拟链接，我们必须移动它，使其指向新链接：

```
def prepend(self, element):
new_link = DoublyLink(element,
self.dummy,
self.dummy.next)
self.dummy.next = new_link
if new_link.next is not None:
new_link.next.previous = new_link
if self.last == self.dummy:
self.last = new_link
```

我们不需要为 `get_at_index()` 和 `set_at_index()` 更改任何内容。它们使用 `next` 引用跟踪链接，我们仍然可以使用双向链表做到这一点：

```
def get_at_index(self, index):
if index < 0:
raise IndexError("Negative index")
link = self.dummy.next
while link is not None:
if index == 0:
return link.element
link = link.next
index -= 1
raise IndexError("Index out of bounds")
def set_at_index(self, index, value) :
```

![../images/511167_1_En_13_Chapter/511167_1_En_13_Fig3_HTML.png](img/511167_1_En_13_Fig3_HTML.png)

图 13-3

在双向链表前插入的一般情况

```
if index < 0:
raise IndexError("Negative index")
link = self.dummy.next
while link is not None:
if index == 0:
link.element = value
return
link = link.next
index -= 1
raise IndexError("Index out of bounds")
```

要移除列表中的第一个元素，我们必须将 `dummy` 的 `next` 引用移动到指向列表中的第二个链接。列表中至少会有一个链接，因为我们显式地测试了空列表，所以执行 `dummy.next.next` 来获取第二个链接是安全的。然后我们需要更新第二个链接的 `previous` 指针，使其指向 `dummy`；请参见图 13-5 顶部的一般情况。如果列表中只有一个链接，我们就有另一个特殊情况。我们无法更新第二个链接上的 `previous`——它不存在，因为该链接是 `None`。我们还需要将 `last` 移动到指向 `dummy`，因为移除后列表将为空。



![../images/511167_1_En_13_Chapter/511167_1_En_13_Fig5_HTML.png](img/511167_1_En_13_Fig5_HTML.png)

图 13-5

移除双向链表中的第一个元素

![../images/511167_1_En_13_Chapter/511167_1_En_13_Fig4_HTML.png](img/511167_1_En_13_Fig4_HTML.png)

图 13-4

在双向链表头部插入元素的特殊情况

```
def remove_first(self):
if self.dummy.next is None:
raise IndexError("Empty sequence")
self.dummy.next = self.dummy.next.next
if self.dummy.next is not None:
self.dummy.next.previous = self.dummy
if self.dummy.next is None:
self.last = self.dummy
```

特殊情况开始增多，在情况好转之前会先变得更糟。但最终会好转。

令人惊讶的是，对于移除最后一个元素，我们并没有遇到特殊情况；见图 13-6。我们需要获取 `last` 的 `previous` 并将其指向 `None`，然后移动 `last`，使其指向新的最后一个链接。如果链表中只有一个元素，我们也可以执行相同操作。在这种情况下，`last.previous` 是虚拟链接，但这不会改变任何东西：

![../images/511167_1_En_13_Chapter/511167_1_En_13_Fig6_HTML.png](img/511167_1_En_13_Fig6_HTML.png)

图 13-6

移除双向链表中的最后一个元素

```
def remove_last(self):
if self.dummy.next is None:
raise IndexError("Empty sequence")
self.last.previous.next = None
self.last = self.last.previous
```

对于 `extend()` 方法，我们需要将第一个链表的最后一个链接的 `next` 指针指向第二个链表的第一个链接，将该链接的 `previous` 指针指向第一个链表的最后一个元素，然后移动 `last`，使其指向第二个链表的最后一个链接；见图 13-7。但是，如果另一个链表为空，则此操作无效。此时我们会将 `last` 指针指向一个虚拟元素，这是我们不希望发生的。然而，如果第二个链表为空，我们可以不执行任何操作就完成扩展，因此处理这个特殊情况很容易：

```
def extend(self, other):
if other.last != other.dummy:
# 如果 other 不为空
self.last.next = other.dummy.next
```

![../images/511167_1_En_13_Chapter/511167_1_En_13_Fig7_HTML.png](img/511167_1_En_13_Fig7_HTML.png)

图 13-7

扩展双向链表

```
other.dummy.next.previous = self.last
self.last = other.last
```

这个 `extend()` 方法与 `list` 的实现差异更大。第一个实现创建的链表共享链接，因此对一个链表的修改会影响另一个。而这个实现会*销毁*第二个链表。当我们修改其第一个链接中的 `previous` 指针时，就破坏了序列，我们为其实现的许多操作将不再有效。如果这是可以接受的，那么你就得到了一个 *O*(1) 的扩展操作，但如果需要保留第二个序列，则必须在线性时间内复制它。

### 添加尾部虚拟节点

我们现在有几种方法需要处理特殊情况。之前，我们在链表开头引入了一个虚拟链接，仅仅是为了避免一个特殊情况。这可能有些过度，但考虑到现在有这么多情况，用它来消除至少一部分特殊情况是值得的。我之前建议过，如果需要消除特殊情况，虚拟对象通常能帮上忙。现在也是如此。我们在序列开头有一个虚拟链接，如果在末尾也添加一个，见图 13-8，就能大大简化我们的实现。有了这两个虚拟节点，我们称它们为 `first` 和 `last`（因为现在不止一个了），所有真正的链接都将同时拥有左邻和右舍。我们无需担心 `None` 邻居，也无需为此进行测试。

当我们创建一个带有两个虚拟元素的链表时，我们将它们连接起来，使得第一个虚拟节点指向最后一个，最后一个指向第一个。这里我加入了一个 `__repr__()` 方法用于调试：

![../images/511167_1_En_13_Chapter/511167_1_En_13_Fig8_HTML.png](img/511167_1_En_13_Fig8_HTML.png)

图 13-8

同时具有头部和尾部虚拟链接的链表

```
class DoublyLinkedListSequence(object):
def __init__(self):
self.first = DoublyLink(None, None, None)
self.last = DoublyLink(None, None, None)
self.first.next = self.last
self.last.previous = self.first
def __repr__(self):
return repr(self.first.next)
```

`__repr__()` 方法也会打印链表末尾的虚拟节点。这样做比尝试修复它更容易，并且对调试目的没有影响。

两个遍历链表的方法基本保持不变。我们需要迭代直到遇到尾部虚拟节点而不是 `None`，这是唯一的改动：

```
def get_at_index(self, index):
if index < 0:
raise IndexError("Negative index")
link = self.first.next
while link is not self.last:
if index == 0:
return link.element
link = link.next
index -= 1
raise IndexError("Index out of bounds")
def set_at_index(self, index, value):
if index < 0:
raise IndexError("Negative index")
link = self.first.next
while link is not self.last:
if index == 0:
link.element = value
return
link = link.next
index -= 1
raise IndexError("Index out of bounds")
```

我们不再需要在链表开头和结尾插入时进行区分处理。我们可以编写一个函数，只要一个链接后面有另一个链接，它就能在该链接之后任意位置插入一个元素。我们创建一个新链接。它的 `previous` 引用是我们要在其后插入的链接 `link`，它的 `next` 引用是 `link.next`。之后，我们只需更新新链接的 `previous.next` 和 `next.previous` 指针，使它们都指向新链接：

```
def insert_after(link, element):
new_link = DoublyLink(element, link, link.next)
new_link.previous.next = new_link
new_link.next.previous = new_link
```

**练习：** 画出一个链表和一个插入操作，并说服自己这是可行的。

然后我们可以使用 `insert_after()` 来实现 `append()` 和 `prepend()` 方法。

要追加元素，我们需要在 `self.last.previous` 之后插入；要前置元素，我们需要在 `self.first` 之后插入：

```
def append(self, element):
insert_after(self.last.previous, element)
def prepend(self, element):
insert_after(self.first, element)
```

类似于 `insert_after()`，我们可以实现一个移除链接的函数。如果你有一个链接的引用，并且知道它有前驱和后继链接，你可以修改该链接的两个邻居，使它们的 `next` 和 `prev` 引用分别绕过它：

```
def remove_link(link):
link.previous.next = link.next
link.next.previous = link.previous
```



如果列表为空，我们就无法调用此函数。此时我们必须指向第一个或最后一个哑节点，而它们两侧都没有链接，但在 `remove_first()` 和 `remove_last()` 中，我们无论如何都会检查序列是否为空，因此可以抛出异常。如果序列不为空，我们就可以调用 `remove_link()`。要移除第一个元素，我们传入 `self.first.next` 调用它；要移除最后一个元素，则传入 `self.last.previous`：

```
def remove_first(self):
if self.first.next == self.last:
raise IndexError("Empty sequence")
remove_link(self.first.next)
def remove_last(self):
if self.first.next == self.last:
raise IndexError("Empty sequence")
remove_link(self.last.previous)
```

既然我们既能前插和后插，又能移除首尾元素，那么不能*获取*两端的值就显得有点愚蠢了。当然，我们总可以用 `get_at_index()` 获取第一个元素，如果能获取序列长度，也能得到最后一个元素，但既然我们可以直接访问两端，那么实现访问它们的方法会更简单。

对于列表序列，这些方法的实现很简单：

```
def get_first(self):
return self.sequence[0]
def get_last(self):
return self.sequence[-1]
```

如果序列为空，这些方法会抛出 `IndexError`，因此对于链表实现，我们也应该做同样处理。对于链表，我们从 `first` 的 `next` 获取第一个值，从 `last` 的 `previous` 获取最后一个值：

```
def get_first(self):
if self.first.next == self.last:
raise IndexError("Empty sequence")
return self.first.next.element
def get_last(self):
if self.first.next == self.last:
raise IndexError("Empty sequence")
return self.last.previous.element
```

对于 `extend()`，你可以将最后一个真实链接 `self.last.previous` 连接到 `other` 中的第一个真实链接 `other.first.next`，然后移动 `self.last`，使其指向 `other.last`。这会移除现有的终端哑节点，并用另一个终端哑节点替换它，但由于真实链接仍然被哑节点包围，这不会引起任何问题：

```
def extend(self, other):
self.last.previous.next = other.first.next
other.first.next.previous = self.last.previous
self.last = other.last
```

通过使用两个哑节点，我们简化了大部分方法，剩下的三个方法复杂度与之前相同。很抱歉，在展示优雅的解决方案（我本可以直接展示给你）之前，我带你走过了所有包含特殊情况的代码。但我在教学中有过不好的经历：在展示优雅解决方案之前，没有先说明为什么它们比更直接的实现更优雅。我希望你现在能理解为什么在这里添加哑节点是个好主意。

对于 `extend()` 的另一种实现，我们可以编写一个更通用的函数，允许我们在另一个列表的任意位置插入一个列表：

```
def insert_list_after(link, begin, end):
end.next = link.next
end.next.previous = end
begin.previous = link
begin.previous.next = begin
```

这里，通过引用任意列表（真实链接，而非终端哑节点）的开始和结束，我们可以将该列表连接到我们列表中任意链接的后面。单个元素的列表也是一个链接，因此我们可以使用此函数重新实现 `insert_after()`：

```
def insert_after(link, element):
new_link = DoublyLink(element, None, None)
insert_list_after(link, new_link, new_link)
```

然后我们可以将 `extend()` 实现为：

```
def extend(self, other):
insert_list_after(self.last.previous,
other.first.next,
other.last.previous)
```

这个解决方案并不比之前的更简单，但 `insert_list_after()` 更通用。例如，我们可以用它来实现一个方法，在指定索引处插入整个序列。`ListSequence` 类的实现可能如下所示：

```
def insert_sequence_at(self, index, other):
if index >= len(self.sequence):
raise IndexError("Index out of bounds")
self.sequence[index:index] = other.sequence
```

使用 Python 列表，你可以对列表切片进行赋值，如果赋值给一个空切片（即切片起始和结束 `index:index` 相同时得到的结果），就会在该位置插入一个列表。Python 会复制两个列表来完成插入，因此该操作的时间复杂度为 *O*(*n*)。

要在链表的指定索引处插入，我们首先需要获取该索引处的链接。我们可以为此编写一个函数，由于 `get_at_index()` 和 `set_at_index()` 也做同样的事情，因此我们可以在此过程中简化它们：

```
def get_link(self, index):
if index < 0:
raise IndexError("Negative index")
link = self.first.next
while link is not self.last:
if index == 0:
return link
link = link.next
index -= 1
raise IndexError("Index out of bounds")
def get_at_index(self, index):
return self.get_link(index).element
def set_at_index(self, index, value):
self.get_link(index).element = value
```

一旦我们有了一个链接，就可以使用 `insert_list_after()` 在那里插入一个序列。我们只需要获取端点，即 `other.first.next` 和 `other.last.previous`。因此，我们可以像这样为链表实现 `insert_sequence_at()`：

```
def insert_sequence_at(self, index, other):
link = self.get_link(index)
insert_list_after(link,
other.first.next,
other.last.previous)
```

插入新序列是常数时间操作，但查找链接需要线性时间，因此这也是一个 *O*(*n*) 操作。然而，在某些应用中，我们可以在算法中保留链接，并且能够在常数时间内移除和插入序列会很有用。我们在这里不会看到这些应用，对于本章实现的序列抽象数据结构，每次通过索引访问链表时，我们都需要付出线性时间的代价。

在我们的实现中，两种实现的 `append()` 都是常数时间。对于 `prepend()`，列表实现是线性时间，链表实现是常数时间。`list` 实现的 `get_at_index()` 和 `set_at_index()` 是常数时间，链表实现是线性时间。移除第一个元素对于链表是常数时间，对于 `list` 实现是线性时间；而移除最后一个元素，两种实现都是常数时间。扩展列表对于 `list` 实现是线性时间，对于链表是常数时间；正如我们刚才所见，在索引处插入列表对于两种实现都是线性时间。

你应该优先选择哪种实现，取决于你需要哪些操作更快。这取决于你正在实现的算法，虽然总是存在权衡，但有时哪种最好是很明显的——如果你需要多次按索引更新，就不应该选择链表。其他时候，你需要更详细地分析算法，或者必须测量性能后才能做出正确选择。

总结我们的双向链表实现，我们最终得到这个类：



```
def insert_list_after(link, begin, end):
end.next = link.next
end.next.previous = end
begin.previous = link
link.next = begin
def insert_after(link, element):
new_link = DoublyLink(element, None, None)
insert_list_after(link, new_link, new_link)
def remove_link(link):
link.previous.next = link.next
link.next.previous = link.previous
class DoublyLinkedListSequence(object):
def __init__(self):
self.first = DoublyLink(None, None, None)
self.last = DoublyLink(None, None, None)
self.first.next = self.last
self.last.previous = self.first
def append(self, element):
insert_after(self.last.previous, element)
def prepend(self, element):
insert_after(self.first, element)
def get_at_index(self, index):
return self.get_link(index).element
def set_at_index(self, index, value):
self.get_link(index).element = value
def extend(self, other):
insert_list_after(self.last.previous,
other.first.next,
other.last.previous)
def insert_sequence_at(self, index, other):
link = self.get_link(index)
insert_list_after(link,
other.first.next,
other.last.previous)
def remove_first(self):
if self.first.next == self.last:
raise IndexError("Empty sequence")
remove_link(self.first.next)
def remove_last(self):
if self.first.next == self.last:
raise IndexError("Empty sequence")
remove_link(self.last.previous)
def __repr__(self):
return repr(self.first.next)
```

**练习：** 现在我们有了第一个和最后一个哑元元素，但第一个哑元之前和最后一个哑元之后永远不会有任何元素，因此我们可以将这两个哑元合并为一个。真正的元素从哑元的 `next` 引用开始，当 `next` 引用再次指向哑元时结束。这种结构被称为*循环*列表，并且它的特殊情况更少。请修改实现以使用循环列表（你只需要做*非常*小的改动）。

## 关于垃圾回收的一点说明

我们之前没有讨论过这个问题，虽然它与序列本身无关，但现在我们必须讨论它，因为我们刚刚遇到了双向链表的一个潜在问题。而我们需要讨论的是*垃圾回收*。

在 Python 和大多数现代编程语言中，你通常不必担心这个问题。然而，如果你曾经使用较老的语言编程，这确实是一个问题，并且需要小心处理。问题在于：当你创建一个对象时，该对象可能会持有从 Python 或操作系统获取的资源，并且当它不再被使用时，需要归还这些资源。否则，你的计算机会耗尽资源，这是一件坏事。这些资源可以是你打开的文件、建立的网络连接，以及至少是对象占用的内存。

例如，如果你打开一个文件（使用函数 `open()`），你会从操作系统获得一个资源，而要归还该资源，你需要再次关闭文件。像下面这样是不好的做法：

```
for line in open("my-file.txt"):
print(line.rstrip())
```

因为我们没有关闭文件。更好的解决方案是在使用后关闭文件：

```
f = open("my-file.txt")
for line in f:
print(line.rstrip())
f.close()
```

这样可以在使用完资源后立即释放它。

Python 有一种特殊的语法，可以更容易地处理资源并避免忘记释放它们，称为*上下文管理器*，其语法如下：

```
with open('my-file.txt') as f
for line in f:
print(line.rstrip())
```

打开文件时，资源被命名为 `f`，并且它存在于 `with` 块内部。一旦离开这个块，`f` 就会消失，Python 会收回它所持有的资源。

各种可分配的资源都实现了上下文管理器接口，你也可以编写自己的类来实现它。你需要实现一个 `__enter__()` 方法来分配资源，以及一个 `__exit__()` 方法来释放资源，然后在 `with` 块中使用它们，就像前面的文件示例一样。

在本书中，我们不会担心这类资源——但在处理文件时请使用 `with` 语法。不过，我鼓励你在使用其他可能持有资源的对象时查阅文档，但最可能的情况是，你主要会使用文件，而这是你应该养成习惯的做法。

然而，我们将关注对象持有的内存资源以及 Python 如何释放它们。我们不像一些较老的语言那样显式释放资源，而是使用所谓的*垃圾回收器*来为我们处理。即使我们不使用 `with`，垃圾回收器也会为我们释放文件资源，所以不必过于担心忘记它，但它可能会在你使用完文件之后才释放。使用 `with` 更好，因为你在使用完资源后立即释放它们。这就是 `with` 的目的。

但我们不会为我们创建的每个对象都使用 `with` 块，那么随着程序的运行，我们是否会分配越来越多的内存来保存对象呢？不，对于对象，我们确实依赖垃圾回收器。



使用 Python 的标准实现 CPython，你会遇到两种不同的垃圾回收器。其中一种采用名为*引用计数*的方法，这是最高效的垃圾回收方式，被许多语言采用，但也存在一个严重缺陷。其工作原理如下：Python 会追踪有多少引用（变量或属性）指向任意给定对象。如果某个对象的引用数为零，程序就永远无法访问该对象，因此显然没有必要保留它。当你通过赋值给变量、将对象传递给函数、或将对象添加到其他对象或类中来增加对某个对象的引用时，引用计数就会增加。当引用超出作用域，或引用某个对象的其他对象不再存在时，引用计数就会减少。当计数归零时，Python 会释放所有资源并销毁该对象。

到目前为止，嗯，直到我们实现双向链表之前，这个策略都完美运行。但在我们的双向链表中，存在同时指向前一个和后一个节点的链接。如果你有一个指向前一个节点的引用，而它又有一个指向你的引用，那么你的引用计数始终至少为 1，即使没有其他对象引用这些节点也是如此。你可能没有任何变量能让你获取到这个节点，但由于引用计数不为零，它不会被回收。

对于前面的文件，不存在这种循环引用，因此当 `f` 超出作用域时，文件会被垃圾回收——这就是我之前说你不必过于担心的原因。但对于双向链表，我们确实存在阻止垃圾回收的引用，因此我们永远无法释放这些节点。如果我们构建非常长的链表，即使之后删除了它们，节点资源仍会被占用，在长时间运行的程序中，这可能会耗尽计算机的整个内存。

当我说这些对象*永远*不会被释放时，我是在夸张。Python 有另一种垃圾回收算法可能会捕获它们，如果所有方法都失败，程序终止时也会释放资源。如果你依赖于此（这本身没有问题），可以通过 `gc` 模块显式触发垃圾回收：

```
import gc
gc.collect()
```

由于 Python 拥有这种额外的垃圾回收策略，你通常无需担心资源及其释放问题，除非你开始因此观察到性能下降。

如果你想在双向链表被删除时触发垃圾回收，可以通过编写一个名为 `__del__()` 的方法来捕获它即将被删除的事件。该方法会在对象被删除前调用。不要将 `__del__()` 与你在第 11 章中可能记得的 `__delete__()` 方法混淆。后者处理的是你试图从类中删除属性的情况；而 `__del__()` 为你提供了一个处理即将被删除对象的句柄。

当你移除对序列的最后一个引用时，可以利用它来触发垃圾回收。此时节点仍然存在，因为你仍然持有对第一个和最后一个虚拟节点的引用，但如果你移除这些节点，所有剩余节点就会处于悬空状态。它们本应被删除，但循环引用结构阻止了这一点。如果你调用 `gc.collect()`，就能清除它们：

```
def __del__(self):
self.first = None
self.last = None
gc.collect()
```

如果你不显式触发垃圾回收，你的对象最终会被释放，但不会立即释放。你可能会在不再需要资源后长时间持有它们，这会影响代码的性能。

有一种更好的方法处理循环引用，它使用引用计数算法，并在你不再需要对象时立即释放它们。我们需要将某些引用设为*弱引用*，这意味着它们是对对象的正确引用，但不会增加引用计数。使用这些引用时必须小心，因为如果对一个对象的所有引用都是弱引用，那么该对象就会被销毁。如果你需要一个对象，请至少保留一个真正的引用。

如果我们使用 `previous` 或 `next`（但不能同时使用）作为弱引用，就不会遇到麻烦。我们使用的节点将同时拥有这两个引用，除了没有 `previous` 的第一个虚拟节点和没有 `next` 引用的最后一个虚拟节点。不过，我们在序列对象中持有这两个节点的引用，因此在垃圾回收序列之前，我们不会丢失它们。

现在我们不能允许其他对象直接访问某个对象的 `previous` 属性，因为我们需要确保只持有弱引用（而我们使用节点进行的各种操作并不能保证这一点）。此外，弱引用的工作方式与其他引用并不完全相同。你需要包装引用来使用它们，并且需要使用 `__call__()`（函数调用）接口来获取底层对象。因此，我们必须实现用于获取和设置 `previous` 属性的方法：

```
import weakref
class DoublyLink(object):
def __init__(self, element, previous, next):
self.element = element
self.set_previous(previous)
self.next = next
def get_previous(self):
if self._previous is None:
return None
else:
return self._previous()
def set_previous(self, ref):
if ref is None:
self._previous = None
else:
self._previous = weakref.ref(ref)
```

我们需要显式处理 `None`，因为无法为其创建弱引用。这只是 Python 处理 `None` 的方式的一部分。即使可以，`None` 也不允许我们在 getter 中使用弱引用所需的函数调用语法。

这样是可行的，但在操作列表时，我们对 `next` 和 `previous` 区别对待，这在美学上并不令人满意。有一种更好的方法。我们可以实现 setter 和 getter，使它们看起来像访问和赋值属性。如果这样做，我们就可以保持其余代码不变；它们已经使用了正确的语法。有多种方法可以实现这一点，但最简单的是使用 Python 的 `property` 类：

```
import weakref
class DoublyLink(object):
def __init__(self, element, previous, next):
self.element = element
self.set_previous(previous)
self.next = next
def get_previous(self):
if self._previous is None:
return None
else:
return self._previous()
def set_previous(self, ref):
if ref is None:
self._previous = None
else:
self._previous = weakref.ref(ref)
previous = property(get_previous, set_previous)
def __repr__(self):
return 'DoubleLink({}, {})'.format(
repr(self.element),
repr(self.next)
)
```

我们在第 11 章中简要介绍过属性。当我们调用 `property` 时，会得到一个可以访问和写入的对象。它使用另一种魔法方法接口来实现这一点——即我们在第 11 章中看到的描述符——但我们在这里无需担心。只需知道它为我们提供了可以通过与访问属性相同的接口来访问的东西。当我们读取属性 `link.previous` 时，会调用 getter 方法 `get_previous()`；当我们写入属性 `link.previous = another_link` 时，会调用 `set_previous()`。我们将该对象赋值给一个类变量，因此当我们编写 `obj.previous` 时，会获取该对象，而 `property` 中的魔法就会接管。



使用现代语言时，你通常无需担心垃圾回收和资源释放问题，垃圾回收器会替你处理。我在此提及的唯一原因是，了解这个问题很有用，而且如果你需要使用更底层的语言，就必须自行处理所有资源管理。根据经验法则，当 Python 使用引用计数（而非其替代的垃圾回收器）时，你能获得更高效的代码。有些语言不允许你这样做，而是将所有资源管理都交给垃圾回收器。另一些语言则仅实现引用计数，此时当你拥有循环数据结构时，弱引用就至关重要了。

## 迭代器

我们已经实现了序列，但讽刺的是，我们并没有一种简单的方法来遍历它们。我们可以通过索引获取元素，但每次使用链表时，这都是一次线性时间操作，而我们无法逐个元素地遍历序列。这显然是我们应该修复的问题，但如何为此设计一个接口呢？

一种策略是创建所谓的*迭代器*。这是一个能让我们在元素间移动的对象，它隐藏了序列的实现方式，因此我们可以多态地使用它，并且在每个位置，它都能提供当前元素。我们可以定义迭代器应具备的操作，类似于我们定义序列应提供什么功能。任何满足该接口的对象都是迭代器，无论其如何实现。对于我们的序列迭代器，我们可以说，我们需要一个函数来测试是否还有更多元素，以及另一个函数来提供当前值并递增迭代器。对于 `list` 实现，它看起来像这样：

```
class ListSequenceIterator(object):
def __init__(self, seq):
self.seq = seq
self.index = 0
def has_more(self):
return self.index < len(self.seq.sequence)
def next(self):
self.index += 1
return self.seq.sequence[self.index - 1]
```

我们保存要迭代的序列和当前索引。只要索引未到达列表末尾，我们就还有更多元素，并且通过递增索引来推进迭代器。由于我们需要返回当前元素，同时还要递增索引，因此我们必须先递增索引。所以，我们通过递增后的索引减一来访问底层列表。

我们可以自己创建一个 `ListSequenceIterator`，将序列作为其构造函数参数，但更好的做法是在序列类中添加一个方法。这样，类的设计者将来可以灵活地替换迭代器，并且当你向序列请求迭代器时，总能获得最佳的迭代器。因此，我们可以将这个方法添加到 `ListSequence` 中：

```
def iterator(self):
return ListSequenceIterator(self)
```

有了迭代器，我们可以通过如下代码遍历序列的所有元素：

```
iter = seq.iterator()
while iter.has_more():
print(iter.next())
```

链表的实现同样直接。对于迭代器，我们可以保存当前链接（初始为 `first.next`）和终端哑节点。然后，通过检查链接是否指向哑节点来判断迭代是否完成。当我们推进迭代器时，将链接移动到其 `next` 引用。此时需要返回的值位于其 `previous` 链接处，因此我们返回它：

```
class DoublyLinkedListSequenceIterator(object):
def __init__(self, seq):
self.last = seq.last
self.link = seq.first.next
def has_more(self):
return self.link != self.last
def next(self):
self.link = self.link.next
return self.link.previous.element
```

对于序列类，我们需要返回这个迭代器，因此其 `iterator()` 方法如下：

```
def iterator(self):
return DoublyLinkedListSequenceIterator(self)
```

迭代器不仅限于遍历此类序列数据结构。它们可以实现任何你想要遍历的对象序列。它们甚至可以处理无限长的序列。例如，我们可以从第 11 章和第 6 章中取出计数器示例。在那里，我们有一个函数或对象，用于统计我们调用函数或方法的次数。现在，让我们编写一个具有相同功能的迭代器。它看起来像这样：

```
class Counter(object):
def __init__(self):
self.counter = 0
def has_more(self):
return True
def next(self):
self.counter += 1
return self.counter - 1
```

对于计数器，*总是*有更多元素，因此 `has_more()` 始终返回 `True`。`next()` 方法很简单，因为它只是递增计数器并返回之前的值。它必须是之前的值，因为我们必须先递增才能返回。

任何时候，当你想要将某些东西视为序列时，都可以使用迭代器。Python 使用迭代器让你访问各种数据结构（如列表和字典）中的数据，但它也提供了以各种方式操作迭代器的接口，从其他迭代器创建新迭代器，类似于我们使用高阶函数将一个或多个函数转换为新函数。现在，让我们看看 Python 如何实现迭代器。



## Python 迭代器与其他接口

虽然使用 `while` 循环来操作迭代器是可行的，但在 Python 中，我们更期望通过 `for` 循环来遍历序列。然而，我们目前还没有办法让 `for` 循环直接使用我们定义的那两个迭代器方法。在某些编程语言中，这可能就无计可施了，但 Python 会将大多数对象视为可能实现了某个接口。我们编写的算法可以作用于抽象数据结构，而所有实现了正确方法的数据结构都能适用于该算法。同样地，只要对象实现了正确的方法集，Python 的语言结构也能使用这些对象。如果你按照正确的接口实现了迭代器，Python 的 `for` 循环就能愉快地与之配合工作（实际上，`for` 循环只与迭代器配合工作）。

要实现一个迭代器，你需要实现两个方法。不过，并不是我们刚才实现的那两个。出于某些技术原因（此处不深入探讨），迭代器必须提供一种将自身转换为迭代器的方法。如果你已经有一个迭代器，并且需要创建一个新的，最简单的方法就是直接返回这个迭代器本身。这通常就是你的做法，但该机制的存在是为了处理更复杂的情况。那么，很自然地，迭代器需要能够递增到下一个值。Python 并没有使用一个函数来测试是否还有更多元素，而是依赖于抛出 `StopIteration` 类型的异常来指示没有更多元素了。

如果我们按照 Python 对迭代器的期望来重写 `list` 序列迭代器，代码会像这样：

```
class ListSequenceIterator(object):
def __init__(self, seq):
self.seq = seq
self.index = 0
def __iter__(self):
return self
def __next__(self):
if self.index >= len(self.seq.sequence):
raise StopIteration()
self.index += 1
return self.seq.sequence[self.index - 1]
```

`__iter__()` 方法告诉 Python 如何将迭代器转换为迭代器，而 `__next__()` 方法则让 Python 能够在 `for` 循环中递增迭代器。

现在，我们可以在序列上调用 `iterator()` 并使用 `for` 循环来遍历元素：

```
for x in seq.iterator():
print(x)
```

当然，我们期望能够像遍历 Python 列表那样直接遍历序列，那么如何让 Python 接受这种写法呢？

```
for x in seq:
print(x)
```

实际上，对于 `for` 循环来说，`in` 右侧的对象本身不必是迭代器，但它必须能够被转换为迭代器。如果一个对象拥有返回迭代器的 `__iter__()` 方法，你就可以将其转换为迭代器。因此，如果我们为序列实现这样一个方法：

```
def __iter__(self):
return ListSequenceIterator(self)
```

那么我们就可以在 `for` 循环中遍历序列，就像遍历内置列表一样。

当然，假设我们需要创建一个遍历序列元素的迭代器。在这种情况下，我们也可以直接获取底层 `list` 对象的迭代器——它的效果与我们自己的迭代器完全相同——所以我们不妨这样做：

```
def __iter__(self):
return iter(self.sequence)
```

`iter()` 函数本质上与在其输入上调用 `__iter__()` 方法的作用相同，只是它能处理的输入类型更健壮一些。当你希望从一个对象获取迭代器时，请使用 `iter()`，因为它更灵活；而当你希望告诉 Python 如何遍历一个对象时，请实现 `__iter__()` 方法。要告诉 Python 你可以遍历某个对象，你需要为其提供一个迭代器，而 `__iter__()` 方法正是实现这一目的的方式。一个真正的迭代器也必须实现 `__iter__()`，此外还必须拥有 `__next__()` 方法来实现递增。

针对链表序列的 Python 迭代器，它必须实现 `__iter__()` 和 `__next__()`，代码会像这样：

```
class DoublyLinkedListSequenceIterator(object):
def __init__(self, seq):
self.last = seq.last
self.link = seq.first.next
def __iter__(self):
return self
def __next__(self):
if self.link == self.last:
raise StopIteration()
self.link = self.link.next
return self.link.previous.element
```



链表序列必须有一个如下所示的 `__iter__()` 方法：

```
def __iter__(self):
return DoublyLinkedListSequenceIterator(self)
```

如果你实现了正确的方法，就可以使用 `for` 循环来遍历迭代器，同时还能免费获得其他语言特性。例如，你可以使用 `in` 来检查某个元素是否在序列中：

```
if 2 in seq:
print("Yup, two is in the sequence.")
```

如果 Python 发现 `in` 右侧的对象是可迭代的，它就会进行迭代，并检查 `in` 左侧的元素是否在序列中。对于许多数据结构，有更快的方法来判断它们是否包含某个元素，我们将在下一章中看到这些方法。如果是这种情况，你可以告诉 Python 使用那个方法。不过，如果我们只能遍历序列，那么只要实现了迭代器，就可以通过 `in` 关键字免费获得线性搜索。

Python 有几种可以从迭代器初始化的数据结构。`list` 类型就是其中之一，因此我们现在可以像这样将序列转换为列表：

```
print(list(seq))
```

**练习：** 如果你能通过迭代器用序列初始化一个新的数据结构，通常会很有帮助。你能修改我们创建的两个序列类，让它们实现这一点吗？修改 `__repr__()` 方法，使其返回一个可用于重建序列的文本。

通常，你不希望将迭代器转换为 `list`，因为这意味着要复制所有元素。迭代器会逐个遍历所有元素，而这通常就是你所需要的全部操作。

我们的序列数据类型长度是有限的，因此提供一个获取长度的方法可能会很有用。对于所有内置数据结构，我们都使用 `len()` 函数来获取长度，所以我们希望也能这样做。不幸的是，对于 `len()`，我们无法因为提供了迭代器就免费获得实现。迭代器不一定在有限次递增后终止——我们可以实现成它们永远不会抛出 `StopIteration` 异常——因此 Python 不会将它们与 `len()` 一起使用。但我们可以通过实现 `__len__()` 方法来告诉 Python 我们知道如何获取序列的长度。

对于基于列表的实现，我们可以直接返回底层列表的长度：

```
def __len__(self):
return len(self.sequence)
```

对于链表版本，我们遍历链表并统计有多少个链接：

```
def __len__(self):
length = 0
link = self.first.next
while link != self.last:
length += 1
link = link.next
return length
```

一旦我们有了这两个方法，就可以使用 `len()` 获取任一类型序列的长度：

```
print(len(seq))
```

那么，如何通过索引设置和获取值呢？在 Python 中，我们期望这样的语法：

```
x[idx] = value
print(x[idx])
```

但我们的类使用的是 `get_at_index()` 和 `set_at_index()`。同样，有一些魔法方法可以告诉 Python 当我们尝试使用下标语法时该怎么做。它们被称为 `__getitem__()` 和 `__setitem__()`，对于我们的两个类，我们可以用它们来调用 `get_at_index()` 和 `set_at_index()`：

```
def __getitem__(self, index):
return self.get_at_index(index)
def __setitem__(self, index, element):
self.set_at_index(index, element)
```

Python 对其语言构造所需的接口相当宽松。即使你使用的类型不直接支持，它也会找到方法给你想要的结果。我们在 `in` 上看到了这一点，如果你没有告诉它存在更好的方法，它会自动进行线性搜索。迭代器也是如此。假设你给一个类提供了通过索引访问元素的方法，即使用 `__getitem__()`。如果你随后想要遍历该类的对象，Python 会使用 `__getitem__()`，一个接一个地按索引访问，直到遇到 `IndexError` 异常。因此，以下代码将为我们输出 *i* < 10 时的 2 × *i*：

```
class Foo(object):
def __getitem__(self, i):
if i < 10: return 2 * i
raise IndexError()
foo = Foo()
for i in foo:
print(i)
```

这也适用于通过这种方式可遍历的元素进行线性搜索，因此你还可以这样写：

```
2 in foo # True
3 in foo # False
```

并以此方式进行线性搜索。

这种方法可行，但可能会带来严重的运行时开销，对于我们的链表来说尤其如此。每次通过索引获取值都是一个线性时间操作，因此用这种方法遍历序列将需要 *O*(*n*²) 的时间。如果你有更好的方法来做某事，请告诉 Python，这样它就不会使用暴力方法。对于链表，我们想要线性时间的迭代器，但对于基于列表的实现，我们可以使用自动生成的迭代器。



## 生成器

迭代器是一种通用技巧，可在大多数编程语言中使用。它们与语言语法结构的集成程度各不相同——你并非总能实现正确的接口，然后让数据结构表现得像内置类型。但在实践中，你总是可以实现迭代器。不过，Python 和其他一些高级语言内置了简化迭代器实现的特性。在 Python 中，这种结构被称为*生成器*。

生成器看起来像是函数和迭代器的混合体。你编写一个带有特殊关键字 `yield` 的函数，当调用该函数时，你会得到一个迭代器。该迭代器的工作方式如下：每次对迭代器调用 `next`（例如在 `for` 循环中），生成器中的代码就会执行到下一个 `yield` 语句。第一次递增时，会从生成器开头执行代码直到第一个 `yield`；第二次则从第一个 `yield` 执行到下一个，以此类推。`yield` 语句的工作方式类似于 `return` 语句。你 `yield` 一个值，该值就是迭代器中的下一个元素。当生成器代码执行完毕或执行了 `return` 语句时，迭代器就会停止。

考虑这个生成器：

```
def animals():
    yield "Baboon"
    yield "Zebra"
    yield "Panda"
```

你生成了三个值，因此当你用 `animals()` 创建实例时，会得到一个迭代器，它在到达末尾之前会提供三个值。试试看：

```
for animal in animals():
    print(animal)
```

当你测试一个生成有限序列的生成器时，可以将其转换为 `list` 对象来打印。这能提供更清晰的输出。这样做很容易，因为你可以用迭代器来初始化列表，而生成器实例正是迭代器，所以你可以使用：

```
print(list(animals()))
```

你会得到：

```
['Baboon', 'Zebra', 'Panda']
```

这比遍历并打印每个元素更容易看清序列内容。你不能直接打印生成器对象本身。嗯，其实可以。你可以写 `print(animals())`，但输出会像这样：

```
<generator object animals at 0x...>
```

这毫无用处，不值得这么做。

`animals()` 生成器有三个 `yield` 语句并产生三种动物，但之前我说每次递增是从一个 `yield` 到下一个 `yield`，这并不完全准确。它执行的是从一个 `yield` 语句到下一个 `yield` 语句之间的代码，而这些代码不一定非得是代码中独立的 `yield` 语句。例如，如果你遍历一个列表并 `yield` 每个元素，生成器的工作方式是一样的：

```
def animals():
    for x in ["Baboon", "Zebra", "Panda"]:
        yield x
print(list(animals()))
```

每次递增迭代器时，你都会从上次离开的位置继续运行生成器代码，直到它再次调用 `yield`。

你可以从生成器中遍历的另一个迭代器中进行 `yield`，因此可以这样做：

```
def more_animals():
    for x in animals():
        yield x
    for x in animals():
        yield x
```

不过，如果你只是想原封不动地从另一个生成器中 `yield` 元素，也有相应的语法：

```
def more_animals():
    yield from animals()
    yield from animals()
```

`yield from` 命令表示迭代器现在应该遍历另一个迭代器，并从中 `yield` 所有元素。

你可以轻松地从生成器生成无限序列；只需使用无限循环即可。这是一个计数器生成器：

```
def counter():
    count = 0
    while True:
        yield count
        count += 1
```

与我们的迭代器实现不同，我们不需要在 `yield` 之前递增计数器。生成器会在下次递增时运行 `yield` 之后的代码，因此我们可以在那里递增 `count`。

现在你不能调用 `print(list(counter()))`，因为那样会得到一个无限大的列表，但我们可以编写另一个*修改*迭代器的生成器：

```
def take(iterator, n):
    remaining = n
    for x in iterator:
        if remaining == 0:
            return
        yield x
        remaining -= 1
```


这个迭代器会遍历其输入迭代器并从中产出元素，但它会持续计数已取出的元素数量。当达到限制时，它会返回，从而终止迭代器。结合使用 `counter()` 和 `take()`，你可以编写如下代码：

```
print(list(take(counter(), 10)))
```

试试看。
生成器还有另一种有时很有用的语法，它看起来与列表推导式完全一样，只不过你使用圆括号 `()` 而不是方括号。

这会创建一个列表：

```
[x**2 for x in take(counter(), 10)]
```

而下面这个则会创建一个生成器：

```
(x**2 for x in take(counter(), 10))
```

在这两种情况下差别不大，但当你遍历生成器时，你会逐个生成表达式的结果，而不会像列表那样一次性生成所有元素。这意味着我们可以将它们用于无限序列：

```
def square(iterator):
return (x**2 for x in iterator)
def even(iterator):
return (x for x in iterator if x % 2 == 0)
```

这两个函数可以修改无限序列，这是可行的，因为我们每次只求值一个元素。如果需要，你可以组合多个迭代器修饰符：

```
square_counts = square(counter())
print(list(take(square_counts, 10)))
even_counts = even(counter())
print(list(take(even_counts, 10)))
even_square_counts = even(square(counter()))
print(list(take(even_square_counts, 10)))
```

当你开始使用生成器代替列表时，只需要注意一件事：你只能遍历生成器对象一次。如果你使用 `for` 循环遍历列表两次，它会按预期工作，但如果你对生成器对象这样做，则不会。一旦你到达迭代的末尾，就结束了。
如果你尝试再次迭代，迭代器已经位于末尾，因此 `for` 循环会立即终止。如果你想再次遍历序列，需要创建一个新的生成器对象。如果你提前终止迭代，也会发生类似的情况，就像我们在前面的代码中调用 `take()` 时那样。如果我们尝试遍历一个已提前终止的对象，它会从上次中断的地方继续（这通常是迭代器所期望的行为，但如果不小心，可能会带来麻烦）。你可以用前面的代码试试。如果你在倒数第二行使用 `even(square_counts)`，你会发现 `square_counts` 会从代码第二行之后中断的地方继续，因此最后一行会得到不同的结果。

这并非大问题，但偶尔你会看到有人编写期望生成器对象像列表一样工作的代码。例如，你可能会尝试这样的代码：

```
def more_animals():
x = animals()
yield from x
yield from x
```

它只会输出一次动物列表，而不是两次。我只有在将生成器对象或生成器表达式（那些看起来像列表推导式的表达式）赋值给变量时，才见过这类错误。当你每次需要时都调用迭代器，就不会发生这种情况。因此，如果你将生成器对象赋值给变量，请务必小心。当然，对于一般的迭代器也是如此，但我从未见过因此产生的错误。对于迭代器，你通常直接在 `for` 循环中使用对象，而不会保存它。如果你保存了，就会遇到同样的问题。对于生成器，由于生成器表达式的存在，这种情况会发生。请小心处理；记住每次需要迭代器时都要调用生成器。

为了结束本章，让我们回过头来将链表迭代器重写为生成器。它看起来像这样：

```
def __iter__(self):
link = self.first.next
while link != self.last:
yield link.element
link = link.next
```

当 `for` 循环调用 `__iter__()` 时，它会调用一个生成器，因此它得到一个迭代器——无需将任何内容包装在类中，也无需在返回值之前将链接移动到其 `next` 引用。生成器会处理这一切。

14. 集合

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

### 使用内置列表的集合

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

链表集合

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

搜索树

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

图 14-1
示例搜索树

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

图 14-2
数字 1、3、6 和 8 的三种备选搜索树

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

插入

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



删除
删除元素稍微复杂一些。如果包含该值的节点至少有一个空子树，操作就很简单，如图 14-3 所示。如果树本身为空，从中删除元素应返回一棵空树。如果持有要删除值的节点有一个非空子树，我们可以用其子树替换该节点。如果整棵树满足搜索树不变性，那么持有要删除值的子树也满足该性质。子树中的所有值要么小于父节点中的值（如果是左子树），要么大于父节点中的值（如果是右子树）。这包括要删除节点所拥有的那个子树中的所有值。用其子树替换持有该值的节点将维持不变性。图 14-3 展示了当要删除的节点位于左子树时的情况；位于右子树的情况类似。

然而，我们并不总是这么幸运，因为节点可能同时拥有左子树和右子树。在这种情况下，我们这样做：当进入要删除的节点时，我们将用一个满足值和子树不变性的值来替换该值。如果我们向左走一步——并且我们知道在这种情况下存在一个非空左子树——那么我们可以沿着树向下移动，只跟随右子树的引用。当我们无法继续前进时，就找到了左子树中的最大值。每次向右移动，我们都会得到一个更大的值，而我们所探索路径左侧的所有值都更小，包括该子树中最右侧节点的左子树。我们可以取那个值并将其放入第一个节点中；见图 14-4。

![../images/511167_1_En_14_Chapter/511167_1_En_14_Fig4_HTML.png](img/511167_1_En_14_Fig4_HTML.png)

图 14-4
在搜索树中删除值的一般情况

![../images/511167_1_En_14_Chapter/511167_1_En_14_Fig3_HTML.png](img/511167_1_En_14_Fig3_HTML.png)

图 14-3
当节点最多有一个子树时删除该节点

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


