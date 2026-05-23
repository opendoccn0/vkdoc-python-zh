
# 16. 栈与队列

本章将探讨另外两种抽象数据结构：**栈** 和 **队列**。我们已经在不知不觉中实现了它们，所以我们不会花太多时间在这上面，而是探讨能用它们做什么。

## 栈操作

栈需要的操作如下：

*   你可以将一个元素 **压入** 栈。
*   你可以获取你最近压入的元素。
*   你可以从栈中 **弹出** 一个元素，这意味着你移除最近压入的元素。获取并移除栈顶元素通常一起使用，因此为了简化这种使用模式，我们希望 **pop** 返回它删除的元素。
*   你可以检查栈是否为空。

## 队列操作

对于队列：

*   你可以 **入队** 一个元素。
*   你可以获取 **队首** 元素，即队列中存在时间最长的元素。
*   你可以 **出队** 一个元素，这意味着你移除队列中存在时间最长的元素。获取并移除队首元素通常一起使用，因此为了简化这种使用模式，我们希望 **dequeue** 返回它删除的元素。
*   你可以检查队列是否为空。

利用我们在第 13 章开发的序列数据结构，我们拥有了除一个之外的所有所需操作；我们只需要重命名它们。我们可以通过实现包含这些操作的混入类来做到这一点。回顾第 12 章，混入是那些实现方法以扩展另一个类但自身不持有数据的超类。要将一个类的接口更改为另一个，我们通常可以编写混入，在一种抽象数据结构和另一种之间进行转换。使用混入，我们可以实现从序列到栈或队列的转换，并将其与任何序列类一起使用。

我们最终实现的序列提供了以下操作，我们现在可以利用它们：

*   在序列的前端或后端添加一个元素。
*   获取序列前端或后端的元素。
*   移除序列前端或后端的元素。

我们拥有的两种实现并没有以相同的效率实现这些操作，但如果我们只关心抽象数据结构的接口，那并不重要。我们可以像这样将栈接口添加到序列中：

```python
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

class Stack(StackMixin, DoublyLinkedListSequence):
    def is_empty(self):
        return self.first.next == self.last
```

我为序列为空的情况添加了一个新的异常——否则我们会得到一个 `IndexError`，这对于说明栈操作出了什么问题没有提供足够的信息。混入提供了我们所需的大部分操作，但没有提供检查栈是否为空的测试。我们没有将该操作放入序列中，因此不能在混入中使用它。现在，我们可以通过访问最后一个元素并捕获 `IndexError`（如果序列为空）来获得该操作，但使用异常而不是显式测试效率较低，而且坦率地说也不够优雅。我们可以将该操作添加到序列接口中。这可能是最好的解决方案，因为测试序列是否为空取决于序列的底层实现。或者，我们可以在组合序列操作和混入时添加该操作：

```python
class Stack(StackMixin, ListSequence):
    def is_empty(self):
        return len(self.sequence) == 0
```

在这里，我们从混入中获取操作，从序列实现中获取它们所需的序列操作，并在生成的类中添加一个依赖于实现的操作。根据经验，如果你在将底层实现适配到另一个抽象数据结构时需要处理其细节，你应该优先将该操作添加到其接口中。否则，你就是在依赖一个未来可能更改的类的表示。如果发生这种情况，该类中的所有操作都会被更新，但更新该类的程序员很可能不知道你在另一个不密切相关的类中严重依赖现有实现。

然而，这并不总是最方便的方法。如果你有许多序列的实现，但只想将其中几个用作栈，也许是因为只有少数几个能为你提供高效的操作实现，你不想遍历所有实现来为你新的抽象数据结构添加一个额外的操作。对此，我要补充一点，如果你只计划使用*一个*其他类来实现你的抽象数据结构，那么使用混入也没有意义——只需从该类继承并添加额外的操作即可。如果你以后想尝试不同的替代方案，你总是可以在那时提取操作并将它们放入混入中。

关于 `is_empty()` 操作的最后一个评论与抽象数据结构无关，而是与 Python 代码通常的样子有关。我们经常会编写从栈中弹出元素直到其为空的代码，我们可以编写一个像这样的循环：

```python
while not stack.is_empty():
    ...
```

然而，大多数 Python 的数据结构会将空结构视为 `False`，


# qsort_rec(x, 0, len(x))
stack.push((0, len(x)))

while stack:

    # qsort_rec(i, j)
    i, j = stack.pop()
    if j - i <= 1:
        continue

    k = partition(x, i, j)

    # qsort_rec(x, i, k)
    stack.push((i, k))

    # qsort_rec(x, k + 1, j)
    stack.push((k + 1, j))

就是这样，一个几乎微不足道的转换——从递归函数到使用显式栈的迭代函数。我不想让你误以为用显式栈替换调用栈总是这么简单，在接下来的两节中，我们将看到原因。但通常情况下，只要不需要递归调用的返回值，将递归解法转换为使用显式栈的解法是相对容易的。

为搜索树编写迭代器

在第 14 章中，我们将搜索树定义为带有左子节点和右子节点的节点：

```python
class Node(object):
    def __init__(self, value, left=None, right=None):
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

```python
def tree_iter(node):
    if node is None:
        return
    yield from tree_iter(node.left)
    yield node.value
    yield from tree_iter(node.right)
```

现在，我们将实现自己的迭代器类来完成这项工作。当然，它不像生成器那么简单——语言为我们提供生成器是有充分理由的——但通过这种方法，我们避免了递归调用。如果你有一天发现自己身处一种没有生成器的语言中——大多数语言都没有——那么你总是可以使用这种新方法。

首先，回顾第 13 章，如果一个类定义了 `__iter__()` 和 `__next__()` 这两个方法，并且当没有更多元素可迭代时，`__next__()` 必须抛出 `StopIteration` 异常，那么这个类就实现了 Python 的迭代器接口。在进入正题之前，我们可以先搭建迭代器的样板代码：

```python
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

```python
def __next__(self):
    while self.stack:
        node = self.stack.pop()
        if node is None:
            continue  # 返回至下一个栈帧
        self.stack.push(node.left)
        return node.value
        self.stack.push(node.right)
    raise StopIteration()
```

这几乎可行，但如果你运行它，你会注意到右子节点丢失了。如果你仔细研究这个方法，应该能看出原因：我们在将右子节点压入栈之前就返回了。在 `yield` 之后做一些事情对生成器来说是可行的，因为生成器会从你 `yield` 的地方继续执行，但当你 `return` 时就行不通了。`return` 之后的语句永远不会被执行。我们必须在返回之前将右子节点压入栈中：

```python
def __next__(self):
    while self.stack:
        node = self.stack.pop()
        if node is None:
            continue  # 返回至下一个栈帧
        self.stack.push(node.left)
        self.stack.push(node.right)
        return node.value
    raise StopIteration()
```

这也不行。我们得到了所有的值，但顺序不对。我们必须在递归调用右节点之前返回节点中的值，同时还要在返回之前将右子节点压入栈中。

好吧，那这样如何：我们不在看到节点时就立即返回它的值。我们可以先将它的左子节点压入栈，然后是它的值，最后是右子节点。这样，左子节点先被处理，然后是值，最后是右子节点，这听起来正是我们想要的。由于我们假设从栈中获取的是节点，而值不是节点，因此我们需要区分两者。别担心，我们可以检查从栈中获取的元素的类型。如果它是一个节点，我们就按节点处理；否则，我们将其视为应该返回的值。无论如何，你都不会有节点作为值的风险，因为节点没有顺序，所以它们一开始就不能进入搜索树。`None` 也是如此，我们用它来表示叶子节点。这些也不能作为搜索树中的值，因为 `None` 是无序的：

```python
def __next__(self):
    while self.stack:
        x = self.stack.pop()
        if x is None:
            continue  # 返回至下一个栈帧
        if type(x) is Node:
            self.stack.push(x.left)
            self.stack.push(x.value)
            self.stack.push(x.right)
        else:
            return x
    raise StopIteration()
```

我们满怀期待地运行迭代器，却震惊地发现现在获取的值顺序是反的。为何命运如此捉弄我们？在运行递归函数时，我们首先调用左侧——这里我们压入左节点——然后在函数中，我们在进行下一步操作之前*从左侧返回*。但这*并非*我们当前所做的。在递归函数中，当我们进行递归调用时，总是在再次调用之前完成该递归调用；但使用我们的栈时，我们将两个递归调用都压入了栈中。首先，我们压入左子树，然后是值，最后是右子树。因此，在下一次迭代器弹出栈时，我们首先得到的是右子树。别担心，我们只需调换左右顺序即可：

```python
def __next__(self):
    while self.stack:
        x = self.stack.pop()
        if x is None:
            continue  # 返回至下一个栈帧
        if type(x) is Node:
            self.stack.push(x.right)
            self.stack.push(x.value)
            self.stack.push(x.left)
        else:
            return x
    raise StopIteration()
```

我们在 `qsort` 中也遇到过同样的情况；只是当时没有注意到，因为排序区间的顺序无关紧要。如果递归调用的顺序确实重要，那么从递归调用直接转换为栈操作会得到错误的顺序。你需要调换调用顺序才能获得正确的压入顺序。
这种方法总是有效吗？当然不是。程序和函数调用更为复杂，还有一件事我们尚未考虑，下一节中我们将对此进行探讨。

## 使用显式栈的归并排序

*归并排序*算法（同样来自第 9 章）将列表分成两半，递归排序，然后合并：

```python
def merge(x, y):
    i, n = 0, len(x)
    j, m = 0, len(y)
    z = []
    while i < n and j < m:
        if x[i] <= y[j]:
            z.append(x[i])
            i += 1
        else:
            z.append(y[j])
            j += 1
    if i < n:
        assert j == m
        z.extend(x[i:])
    if j < m:
        assert i == n
        z.extend(y[j:])
    return z

def merge_sort_rec(x, low, high):
    if high - low <= 1:
        return x[low:high]
    mid = (low + high) // 2
    left = merge_sort_rec(x, low, mid)
    right = merge_sort_rec(x, mid, high)
    return merge(left, right)

def merge_sort(x):
    return merge_sort_rec(x, 0, len(x))
```

与快速排序类似，归并排序中递归调用的顺序并不重要，但我们需要从递归调用中获取返回值，并对这些值进行合并。这与快速排序不同，在快速排序中，一旦完成递归调用，任务就结束了。
简单地压入和弹出栈帧在这里无济于事；我们需要处理函数的返回值，因为我们需要将这些值作为其他函数的输入。我们可以将返回值和函数参数放在栈上，这正是你计算机底层硬件所做的。然而，管理临时变量等存放位置需要大量的簿记工作，因此我们不想深入其中。我们已经有一种更简单的方法——本章前面介绍的栈机器。我们可以用一个栈处理函数调用，用另一个栈进行计算（顺便提一下，这正是 Python 的做法）。
当我们要调用一个函数时，我们将函数放在调用栈上，将其参数放在求值栈上。函数执行完毕后，其返回值将位于栈上。简单至极。好吧，直到你真正尝试之前是这样。这其实是个不错的主意，而且正如我所说，Python 正是这样做的。尽管如此，如果我们尝试通过将左侧和右侧递归调用以及合并这三个函数全部压入栈来调度它们，那么在调用右侧时，左侧调用的返回值将位于栈顶，这不是我们想要的结果。我们确实需要在调用右侧之前完成左侧的计算。某种程度上，我们必须将 `merge_sort_rec()` 中的最后三行拆分成按顺序求值的独立操作，这样在将下一个操作压入栈之前，第一个操作已经完成。在真实的调用栈上，你需要有一个返回函数内部的点，以便在函数调用后跳转到正确的位置。这里我们也需要同样的机制。
我们无法跳转到函数中的任意位置。通过足够多的 `if` 语句，我们可以实现这一点，但这样的代码几乎不可读，并且会成为巨大的错误来源。相反，我们可以将函数拆分成不同的操作。我们可以编写一个函数处理第一个递归调用之前的代码，另一个函数处理第二个递归调用，最后再编写一个函数处理合并操作。

由于在函数调用时需要压入和弹出多个值，我们将为此添加两个便捷函数：

```python
def pop(stack, n):
    vals = []
    for _ in range(n):
        vals.append(stack.pop())
    vals.reverse()
    return vals

def push(stack, *args):
    for arg in args:
        stack.push(arg)
```

使用栈机器实现合并很容易。它接受两个参数，不调用任何函数，并压入一个合并后的列表：

```python
def merge(eval_stack, call_stack):
    x, y = pop(eval_stack, 2)
    i, n = 0, len(x)
    j, m = 0, len(y)
    z = []
    while i < n and j < m:
        if x[i] <= y[j]:
            z.append(x[i])
            i += 1
        else:
            z.append(y[j])
            j += 1
    if i < n:
        assert j == m
        z.extend(x[i:])
    if j < m:
        assert i == n
        z.extend(y[j:])
    push(eval_stack, z)
```

`merge_sort()` 包装函数同样简单——它将第一个参数压入求值栈，并将递归函数压入调用栈：

```python
def merge_sort(x):
    eval_stack = Stack()
    call_stack = Stack()

    # 第一次函数调用：merge_sort_rec(x, 0, len(x))
    push(eval_stack, x, 0, len(x))
    call_stack.push(merge_sort_rec)

    # 处理所有函数调用直至完成
    while call_stack:
        call = call_stack.pop()
        call(eval_stack, call_stack)
    return eval_stack.pop()
```

拆分成两个函数后的递归归并排序如下所示：

```python
def merge_sort_rec(eval_stack, call_stack):
    x, low, high = pop(eval_stack, 3)
    if high - low <= 1:
        eval_stack.push(x[low:high])
    else:
        mid = (low + high) // 2
        #right = merge_sort_rec(x, mid, high)
        push(eval_stack, x, mid, high)
        call_stack.push(merge_sort_right)
        #left = merge_sort_rec(x, low, mid)
        push(eval_stack, x, low, mid)
        call_stack.push(merge_sort_rec)

def merge_sort_right(eval_stack, call_stack):
    x, low, high, left = pop(eval_stack, 4)

    # 保存 left 用于合并，但调用归并排序

    # 处理该区间
    push(eval_stack, left, x, low, high)
```


# 先递归调用，再合并
```python
call_stack.push(merge)
call_stack.push(merge_sort_rec)
```

第一个函数处理原始代码中直到第一个递归调用的部分。它会计算出子区间，并在可能的情况下完成递归；如果必须递归，则会将左右调用的参数都压入栈中。不过，它并不会为左右递归压入同一个函数。首先，它会压入右区间以及处理最后一次递归的函数，然后压入左区间和自身以进行递归调用。递归调用最后压入，因此会最先被求值。一旦左侧处理完毕，结果列表就会位于求值栈的顶部，而 `merge_sort_right()` 函数则位于调用栈的顶部。当 `merge_sort_right()` 被调用时，它会获取左侧的结果以及右递归调用的参数。它会将左侧排序的结果压入栈中保存，以便后续合并使用，然后将 `merge()` 压入栈中，因为我们希望在第二次递归调用完成后调用合并函数。最后，它将区间压入求值栈，并通过将函数压入调用栈来调用 `merge_sort_rec()`。

这与实际调用栈的工作方式非常接近。主要区别在于，当我们在 `merge_sort_rec()` 中压入 `merge_sort_right()`，以及在 `merge_sort_right()` 中压入 `merge()` 时，我们是将一个希望在计算完成后调用的函数压入栈中。在真实的调用栈中，函数调用返回时总会回到调用该函数的位置。你永远不会想自己编程实现这种行为。如果你想在 Python 中实现，除非用 `if` 语句检查返回值，否则无法做到，而且据我所知，没有任何高级语言支持这种行为。不过，你始终可以采用提供处理代码剩余计算的函数，并将函数拆分为多个部分的方法，就像我们将 `merge_sort_rec()` 拆分为两个函数一样。那个“返回”函数就是一个*延续*（参见第 8 章），因此，我们实际上是在间接实现延续。根据个人偏好，你可能会觉得函数式延续比将计算拆分到多个需要回调的函数更容易或更难理解，但思路是相同的。使用延续时，我们不需要栈，但我们会构建起具有相同用途的函数。一种情况是，我们构建一组用于处理返回的内部函数；另一种情况是，我们用一个包含这些函数的栈来做同样的事情。实际上，我们做的是同一件事。

无论如何，现在你知道了如何使用显式栈（可能还需要一个求值栈）来实现你自己的调用栈。这通常很少必要，但有时递归深度会成为问题，在这些情况下，使用显式栈通常能解决问题。如果你没有生成器——大多数语言都没有——那么用于构建树迭代器的栈方法就是可行的方案。

广度优先的树遍历与队列
队列对于许多涉及并发进程通信或处理交互式应用的场景至关重要，不过本书不会探讨这些内容。尽管如此，在算法编程中，队列的使用频率低于栈，因此本章我只给出一个例子。不过，在第 17 章中，队列会再次出现。

队列的一个常见用途是在需要对树进行广度优先搜索时。最常见的树遍历方式是*深度优先*或*后序*，即先探索节点的子节点，再检查节点本身。如果先查看节点本身，然后遍历左子树，再遍历右子树，则称为*前序*。在我们为搜索树编写的迭代器中，采用的是*中序*，即先遍历左子节点，然后处理节点，再遍历右子节点。这三种遍历顺序都可以轻松地用递归或显式栈实现。然而，*广度优先顺序*则需要队列。

广度优先顺序遍历先处理一个节点，然后处理其子节点，再处理所有孙节点，依此类推。在处理树中更深层的任何节点之前，先处理所有与根节点距离相同的节点。在图 16-4 中，我展示了中序和广度优先顺序。对于中序遍历，我们首先一直向下到达树的最左子节点，并报告那里的值。然后向上回到该子节点的父节点，报告其值，再向下遍历父节点的右子树。继续遍历时，我们总是在报告节点值之前处理左子树中的所有节点，然后报告右子树中的所有值。作为练习，你可以尝试画出后序和前序遍历，即总是在报告节点值之前报告右子树或左子树的遍历方式。在图 16-4 的右侧，我展示了广度优先顺序。首先处理根节点，然后是它的直接子节点，接着是孙节点，并继续向下处理，但我们绝不会处理树中比尚未处理的节点更深层的节点。

```python
def breath_first(tree):
    queue = Queue()
    queue.enqueue(tree)
    while not queue.is_empty():
        node = queue.dequeue()
        if node is not None:
            print("handling node", node.value)
            queue.enqueue(node.left)
            queue.enqueue(node.right)
```
![../images/511167_1_En_16_Chapter/511167_1_En_16_Fig4_HTML.png](img/511167_1_En_16_Fig4_HTML.png)

图 16-4
中序与广度优先的树遍历
