# 如果 x 为 None，则为叶节点
continue # 返回至下一个栈帧
if type(x) is Node:
    self.stack.push(x.left)
    self.stack.push(x.value)
    self.stack.push(x.right)
else:
    return x
raise StopIteration()
```

我们满怀期待地运行迭代器，却震惊地发现现在获取的值顺序是反的。为何命运如此捉弄我们？在运行递归函数时，我们首先调用左侧——这里我们压入左节点——然后在函数中，我们在进行下一步操作之前*从左侧返回*。但这*并非*我们当前所做的。在递归函数中，当我们进行递归调用时，总是在再次调用之前完成该递归调用；但使用我们的栈时，我们将两个递归调用都压入了栈中。首先，我们压入左子树，然后是值，最后是右子树。因此，在下一次迭代器弹出栈时，我们首先得到的是右子树。别担心，我们只需调换左右顺序即可：

```
def __next__(self):
    while self.stack:
        x = self.stack.pop()
        if x is None:
            continue # 返回至下一个栈帧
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

```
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
    if high - low <= 1: return x[low:high]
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

```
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

```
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

```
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

```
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

![../images/511167_1_En_16_Chapter/511167_1_En_16_Fig4_HTML.png](img/511167_1_En_16_Fig4_HTML.png)

图 16-4
中序与广度优先的树遍历

如果我们把节点放入队列，每次从队列中取出一个节点并处理它时，将其子节点放入队列末尾，就能得到这种遍历顺序。如果从根节点开始，队列顺序保证了根节点的子节点会在它们的子节点之前被处理，并且当左子节点将其子节点放入队列时，右子节点排在它们前面。右子节点也会将其子节点放入队列，并且会在左子节点的子节点添加它们自己的子节点之前完成。使用我们的队列，可以像下面这样简单地实现广度优先遍历：

```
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

17. 优先队列

*优先队列*是一种抽象数据结构，提供以下操作：

*   可以向其中添加元素。
*   可以测试它是否为空。
*   可以获取堆中最小的元素。
*   可以移除堆中最小的元素。

这些操作实现起来并不困难。以下是使用 Python 的 `list` 类实现的一个版本：

```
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

```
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

```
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

```
def is_empty(heap):
    return heap is None
def get_min(heap):
    return heap.value
```

另外两个操作将基于第五个操作`merge()`，顾名思义，它将两个堆合并为一个。如果我们能合并两个堆，就可以通过为第一个元素创建一个单元素堆，然后将其合并到堆中来处理插入操作：

```
def add(heap, x):
    return merge(heap, Node(x))
```

![../images/511167_1_En_17_Chapter/511167_1_En_17_Fig1_HTML.png](img/511167_1_En_17_Fig1_HTML.png)

图 17-1
一个堆序二叉树

我们可以通过合并根的两个子节点并忽略结果中的根值来删除最小元素：

```
def delete_min(heap):
    return heap.value, merge(heap.left, heap.right)
```

这个`delete_min()`函数同时返回最小值以及更新后的树。在类接口中，我们只返回最小值，但如果我们在对象属性中记住更新后的堆，就可以做到这一点。因此，在一个包装操作树的函数类中，就像我们之前处理持久化数据结构的方式一样，我们可以这样写：

```
class Heap(object):
```


