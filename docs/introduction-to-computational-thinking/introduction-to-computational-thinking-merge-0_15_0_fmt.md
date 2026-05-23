
## 15. 红黑搜索树

有许多平衡搜索树的策略，以确保其操作的对数运行时间。所有方法都涉及在插入或删除元素时修改树并重新平衡以最小化其高度，在本章中，我将向你展示一种技术：**红黑搜索树**。这是一种搜索树，我们为每个节点添加两种**颜色**之一，即**红色**或**黑色**：

```python
RED = 0
BLACK = 1
class Node(object):
    def __init__(self, value,
                 colour = RED,
                 left = None,
                 right = None):
        self.value = value
        self.colour = colour
        self.left = left
        self.right = right
```

我们对红黑搜索树有两个不变性要求：

*   **红色不变性**：没有红色节点可以有红色父节点。

*   **黑色不变性**：从节点到其任何叶子的所有路径必须经过相同数量的黑色节点。

这两个不变性保证了树是平衡的。如果我们忽略红色节点，黑色不变性表明从根到叶子的所有路径具有相同数量的节点，这意味着树是完全平衡的。红色不变性表明最长路径不能任意长于最短路径，因为它最多可以有两倍数量的节点——即我们可以合法地添加到黑色节点路径上的红色节点。
出于实际目的，我们将所有空树赋予相同的颜色。如果我们使用 `None` 来表示空树，那么我们就必须为其定义颜色，因为我们无法向 `None` 添加属性，但即使我们使用自己的类来表示空树，定义空树的颜色而不是拥有显式属性也有好处。如果这样做，我们必须将空树的颜色定义为黑色。

**练习**：尝试绘制一个包含两个值的搜索树，即有两个非空子树，其中一个有两个空子节点，另一个有一个空子节点。尝试将空树涂成红色。你能给非空节点着色，使树满足两个颜色不变性吗？如果将空树涂成黑色呢？

当我们在红黑搜索树中搜索时，我们使用上一章中看到的函数。红黑搜索树只是一棵搜索树，除非我们担心平衡问题。我们只在插入或删除元素时才进行平衡操作，本章将介绍如何确保在修改树的这两个操作结束时维持不变性。

一种持久化递归解决方案
我们的第一个解决方案将采用持久化数据结构，即在执行操作时构建新树。自然地，这将基于递归函数实现。我们沿着树向下进行插入或删除操作，就像在普通搜索树的持久化解决方案中所做的那样，但这次在从递归调用返回时，我们将重构树。每当发现不变量被违反时，我们就会对当前树进行变换，使其满足不变量。

插入
插入是最简单的操作，因此我们先处理它。与之前一样，我们向下搜索，直到找到应添加新节点的位置。根据定义，新节点将替换的空树是黑色的，其子节点也将是黑色的。如果将其着色为黑色，那么它的子节点将比我们替换的叶子节点低一个黑色节点，这违反了不变量。因此，我们将其着色为红色。现在第一个不变量满足了，但如果新节点的父节点是红色，我们就违反了第二个不变量。当从递归返回时，我们将通过重新排列树来消除作为红色节点父节点的红色节点。除非我们在返回时添加额外的红色节点（我们不会这样做），否则最多只会出现一个这样的情况，因此我们只需要检查这种情况。图 15-1 中的转换规则将对违反红色不变量的树进行重构。如果你遇到边缘处的任何一棵树，需要将其转换为中间的树。所有树 a、b、c 和 d 都满足红色和黑色不变量，因为整棵树满足黑色不变量，而唯一违反红色不变量的地方是图中看到的两个红色节点。当我们变换树时，从 a、b、c 和 d 到叶子节点的黑色节点数量保持不变。我们移除它们上方的一个黑色节点，并用另一个替换；我们得到了两个新的黑色节点，但它们不在同一条路径上。a、b、c 或 d 中是否有红色根节点并不重要，因为在变换后的树中，它们的根节点的父节点是黑色的。我将留给你去验证树的顺序是否保持不变。变换之后，我们消除了连续的两个红色节点，但创建了一个带有红色根节点的树，如果其父节点是红色的，那么当我们从递归调用返回时，就会再次遇到需要处理的情况之一。不过，这没问题；我们一路向上进行变换，直到根节点。我们可能仍然在根节点处有连续的两个红色节点——变换仅适用于根节点为黑色的树。如果最终出现两个红色节点，我们需要修复它以保持不变量。但这很简单：每次从插入返回时，只需将根节点着色为黑色。将红色根节点着色为黑色会向所有路径添加一个黑色节点，但由于这是针对*所有*路径的，因此不变量得以满足。

插入代码（除了平衡部分）如下所示：

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig1_HTML.png](img/511167_1_En_15_Fig1_HTML.png)

图 15-1 红黑搜索树插入的平衡规则

```python
def insert_rec(node, value):
    if node is None:
        return Node(value, colour = RED)
```

```python
if node.value == value:
    return node
elif node.value > value:
    new_tree = Node(node.value, node.colour,
                    left = insert_rec(node.left, value),
                    right = node.right)
    return balance(new_tree)
else: # node.value < value:
    new_tree = Node(node.value, node.colour,
                    left = node.left,
                    right = insert_rec(node.right, value))
    return balance(new_tree)
def insert(node, value):
    new_tree = insert_rec(node, value)
    new_tree.colour = BLACK
    return new_tree
```

我将上一章的插入函数拆分为两个，以便在最后将根节点的颜色设置为黑色。这里有一个对属性的赋值，所以看起来我们像是在修改数据结构，而不是获得一个持久化的结构，但这将是一个新节点，不会干扰之前对该集合的引用。
对于 `balance()` 函数，你需要检查输入的树是否匹配四种情况中的任何一种，然后返回更新后的树。否则，它返回未更改的输入树。不过，*检查*部分实现起来可能很繁琐。你可以检查：“这个节点是黑色的吗？它的左子树是否有一个红色节点？并且该左子树是否有一个也是红色的右子树？如果是，则提取 x、y、z 以及 a、b、c 和 d。”并且你必须对所有四棵树都这样做。你很可能至少会弄错一个测试，或者在一两种情况下提取了错误的树。我不知道你怎么样，但我不想编写那样的代码。我想告诉 Python 哪棵树应该转换为哪棵树，然后让它自己找出如何测试树是否匹配“from”拓扑，如果匹配，则创建一个匹配“to”拓扑的树。因为我希望以这种方式解决问题，所以你现在必须学习*领域特定语言（DSL）*。^(³⁶)

一种用于树变换的领域特定语言
领域特定语言（DSL）是一种为特定任务构建的编程语言。Python 是*通用*语言，因为你可以用它编写任何类型的程序，但领域特定语言通常受到更多限制。在我看来，它们被低估了，应该得到更广泛的应用。你预先付出一点代价来实现处理它的代码，但当你避免编写重复、繁琐且容易出错的代码时，它会很快得到回报。我希望下面两个关于如何为树变换实现 DSL 的例子能向你展示，这并不是什么可怕的事情。

首先，语言本身。我们希望指定一个“from”树和一个“to”树，并且我们已经有了用于指定节点的类。因此，很自然地会重用这些类来指定变换。以下是我们如何指定图 15-1 中最左边树的方式：

```python
Node("z", BLACK,
    Node("x", RED,
        "a",
        Node("y", RED, "b", "c")),
    "d")
```

而中间的树看起来像这样：

```python
Node("y", RED,
    Node("x", BLACK, "a", "b"),
    Node("z", BLACK, "c", "d"))
```

我们使用完全相同的 `Node` 类，但对于不属于模式的值和子树（即 a、b、c 和 d），我们使用字符串。

你现在可能会反对说这算不上什么编程语言，你说得对，但这在领域特定语言中很常见。它们是小型语言。然而，正如有些人可能会说的，重要的不是大小，而是你用它能做什么。我们要做的是将第一个树规范与真实树进行匹配，如果能够匹配且颜色相符，我们将提取值和子树，并将它们放入一个表中：

```python
class MatchError(Exception):
    pass

def match(pattern, tree, table = None):
    if table is None:
        table = {}
    if type(pattern) is str:
        table[pattern] = tree
        return
    if tree is None:
        raise MatchError
    if pattern.colour != tree.colour:
        raise MatchError
    table[pattern.value] = tree.value
    match(pattern.left, tree.left, table)
    match(pattern.right, tree.right, table)
    return table
```

这是一个对模式和树同时进行的递归，如果模式是字符串（在我们的例子中，即遇到“a”、“b”、“c”或“d”时），我们就提取一个子树。如果在我们预期之前遇到了叶子节点 `None`，则无法匹配并抛出异常（我们必须在 `balance()` 函数中捕获该异常）。如果颜色不匹配，我们也抛出异常。否则，我们获取树中的值，并继续在两个子树上递归匹配。

从模式构建树的过程类似。在需要时从表中获取值，并根据模式和表递归构建树：

```python
def build_from_pattern(pattern, table):
    if type(pattern) is str:
        return table[pattern]
    val = table[pattern.value]
    col = pattern.colour
    return Node(val, col,
                left = build_from_pattern(pattern.left, table),
                right = build_from_pattern(pattern.right, table))
```

将两者结合，我们就得到了一个转换函数：

```python
def transform(from_pattern, to_pattern, tree):
    match_table = match(from_pattern, tree)
    return build_from_pattern(to_pattern, match_table)
```

现在我们可以遍历源模式（图中边缘的四棵树）并尝试转换它们。如果转换成功，则返回结果；但如果所有尝试都失败，则返回原始树：

```python
from_patterns = [
    Node("z", BLACK,
        Node("x", RED,
            "a",
            Node("y", RED, "b", "c")),
        "d"),
    Node("z", BLACK,
        Node("y", RED,
            Node("x", RED, "a", "b"),
            "c"),
        "d"),
    Node("x", BLACK,
        "a",
        Node("z", RED,
            Node("y", RED, "b", "c"),
            "d")),
    Node("x", BLACK,
        "a",
        Node("y", RED,
            "b",
            Node("z", RED, "c", "d")))
]
to_pattern = \
    Node("y", RED,
        Node("x", BLACK, "a", "b"),
        Node("z", BLACK, "c", "d"))
def balance(tree):
    for from_pattern in from_patterns:
        try:
            return transform(from_pattern, to_pattern, tree)
        except MatchError:
            pass

    # 所有模式均未匹配，返回原树
    return tree
```

你可能会觉得这比自己手动实现四种转换更复杂，或许确实如此。不过，编写自动转换代码所花的时间并不比手动实现一两个转换多多少，而且如果出了问题，我只需要调试一个函数。如果你需要更多转换——你肯定会的——那么领域特定语言的优势会更加明显。

不过我对这个方案并不完全满意，所以接下来会展示另一种方法。我们刚才的实现方式在所有编程语言中都能做到，并不涉及特别高级的特性。但每次尝试匹配树时都需要解析领域特定语言，这会消耗时间。对于需要频繁插入的高效搜索树实现，我们应该尽可能节省运行时间。我也不喜欢将模式放在`balance()`函数内部的做法，这让函数看起来比实际更复杂。当然，我们可以把它们放在外部的列表中，但后续添加更多源模式和目标模式时，必须小心确保它们正确匹配。所以我更倾向于采用其他方式。

下一个方案效率更高且更美观，需要动态创建函数。有些语言对此的支持比 Python 更好，有些则完全不支持。总会有办法实现，但可能比较困难。不过 Python 可以做到。

我们将创建用于匹配模式并返回转换后树（若无法匹配则抛出异常）的函数。我们从"源"和"目标"树规范中生成函数的源代码，然后让 Python 评估源代码并返回函数，效果与我们自己编写函数完全相同。

对于每个转换规则，我们将生成一个类似这样的函数：

```python
def rule(tree):
    try:
        z = tree
        if z.colour != BLACK: raise MatchError()
        x = z.left
        if x.colour != RED: raise MatchError()
        a = x.left
        y = x.right
        if y.colour != RED: raise MatchError()
        b = y.left
        c = y.right
        d = z.right
        return Node(y.value, RED,
                    Node(x.value, BLACK, a, b),
                    Node(z.value, BLACK, c, d))
    except AttributeError:
        raise MatchError()
```

这是最左侧树的规则，你可以自行验证。我们没有显式检查子树是否存在，而是直接提取树并寄希望于一切顺利。在某些语言中，这可能导致程序崩溃，但在 Python 中，如果尝试从`None`中获取属性，会得到`AttributeError`，然后我们将其转换为`MatchError`。

创建规则函数的函数如下：

```python
def transformation_rule(input, output):
    body_lines = collect_extraction(input, 'tree', [])
    body = "\n\t\t".join(body_lines)
    ret = "return {}".format(output_string(output))
    func = '\n'.join([
        "def rule(tree):",
        "\ttry:",
        '\t\t' + body,
        '\t\t' + ret,
        "\texcept AttributeError:",
        "\t\traise MatchError()"
    ])
    defs = {}
    exec(func, globals(), defs)
    return defs["rule"]
```

我们有两个辅助函数：一个用于生成`try`块内的代码行`collect_extraction()`，另一个用于生成输出树`output_string()`。接下来会介绍它们。我们将它们封装在函数定义`func`中，该定义创建了一个名为`rule`的函数，将子树和值提取代码放在`try`块中，后跟返回的树——如果提取代码没有失败（即匹配成功），则创建该树。`exec()`函数是神奇之处所在。它会在我们提供的命名空间中评估作为第一个参数的代码。我们传入`globals()`，即全局作用域，这样它就能找到返回所需的`Node()`类。最后一个参数是一个字典，用于存放我们定义的变量。我们定义了一个变量`rule`，然后提取并返回它。

提取信息的代码如下：

```python
def collect_extraction(node, parent, code_lines):
    if type(node) is str:
        code_lines.append(
            "{} = {}".format(node, parent)
        )
    return code_lines
code_lines.extend([
    '{} = {}'.format(node.value, parent),
    'if {}.colour != {}: raise MatchError()'.format(
        node.value, node.colour
    )
])
collect_extraction(node.left,
    node.value + ".left",
    code_lines)
collect_extraction(node.right,
    node.value + ".right",
    code_lines)
return code_lines
```



# 模式结构中的节点处理

我们将模式结构中的节点作为第一个参数，一个可以从中提取值的变量作为第二个参数，以及一个用于存放代码的列表。最后返回该列表，以便在`transformation_rule()`函数中更容易获取。其思路是：为节点的所有子树命名，这样我们就可以用这些名称提取嵌套信息。在创建的函数中首次调用时，节点是`tree`，我们会将`tree`赋值给一个与模式中值同名的变量。如果仅此而已，那就完成了。我们已经将变量赋值为所需的值。但如果它是一个节点，我们会在子树上递归，并告诉它们应从左子树和右子树获取值。递归完成后，我们将变量改为其值，因为这才是输出树中需要的值。

# 返回值和递归

返回值应该只是树。我们不能使用`Node`类的`__repr__()`方法，因为它会将字符串用`""`引号括起来，而且无法处理仅包含字符串的树。但这是一个简单的递归：

```python
def output_string(output):
    if type(output) is str:
        return output
    value = output.value + ".value"
    return 'Node(' + value + ', ' \
           + str(output.colour) + ', ' \
           + output_string(output.left) + ', ' \
           + output_string(output.right) + ')'
```

# 转换规则

指定转换规则并不比以前更简洁：

```python
from_patterns = [
    Node("z", BLACK,
         Node("x", RED,
              "a",
              Node("y", RED, "b", "c")),
         "d"),
    Node("z", BLACK,
         Node("y", RED,
              Node("x", RED, "a", "b"),
              "c"),
         "d"),
    Node("x", BLACK,
         "a",
         Node("z", RED,
              Node("y", RED, "b", "c"),
              "d")),
    Node("x", BLACK,
         "a",
         Node("y", RED,
              "b",
              Node("z", RED, "c", "d")))
]
to_pattern = \
Node("y", RED,
     Node("x", BLACK, "a", "b"),
     Node("z", BLACK, "c", "d"))
transformations = [
    transformation_rule(from_pattern, to_pattern) for
    from_pattern in from_patterns
]
```

# 简化函数

但仍然比手动编写函数简单。不过`balance()`函数更加简洁：

```python
def balance(tree):
    for rule in transformations:
        try:
            return rule(tree)
        except MatchError:
            pass

    # 没有匹配到任何模式，因此返回树
    return tree
```

# 添加转换

现在，后续添加更多转换也变得更加直接。我们需要为它们创建规则函数，但我们的处理流程可以处理任何转换，因此添加起来很容易。我们可能在开发 DSL 上多花了一点时间，但这很快就会得到回报，因为现在我们需要实现删除操作，并且必须添加更多规则。

# 对称性问题

不过，还有另一个问题我们最好也处理一下。树中存在对称性——左右子树是垂直镜像的，上下子树也是如此（如果你忽略我们给节点和子树起的名称）。如果我们手动编写模式匹配，就必须处理所有四种情况，但有了我们的 DSL，我们可以编写一个镜像树的函数并使用它们。我们需要显式实现的转换越少越好，这包括在 DSL 中指定它们。这既繁琐又容易出错，因此如果可以的话，我们希望避免编写对称的情况，而我们当然可以做到。计算机擅长像镜像树这样简单的事情——我们只需要镜像一个节点的子节点，然后交换左右子树。对于转换，我们需要同时镜像“目标”树，这样策略才能生效，否则我们会把值和子树放错顺序；我将把这个留给勤奋的学生作为练习。

# 指定所有四种转换

我们可以像这样指定所有四种转换：

```python
top_case = \
Node("z", BLACK,
     Node("x", RED,
          "a",
          Node("y", RED, "b", "c")),
     "d")
left_case = \
Node("z", BLACK,
     Node("y", RED,
          Node("x", RED, "a", "b"),
          "c"),
     "d")
to_pattern = \
Node("y", RED,
     Node("x", BLACK, "a", "b"),
     Node("z", BLACK, "c", "d"))
transformations = [
    transformation_rule(top_case, to_pattern),
    transformation_rule(mirror(top_case), mirror(to_pattern)),
    transformation_rule(left_case, to_pattern),
    transformation_rule(mirror(left_case), mirror(to_pattern))
]
```

# 练习

**练习：** 请确认，如果你同时翻转左侧树和中间树，你会得到与右侧规则相同的转换；如果你镜像顶部树和中间树，你会得到与底部规则相同的转换。

# 删除操作

当然，这次并没有节省我们的工作量，因为我们已经实现了所有四个规则，所以如果这就是我们要做的全部工作，那么现在想出这个更聪明的解决方案就没有太大意义了。这是我们之前就应该考虑的事情，但现在为时已晚。然而，如果我们需要添加更多转换，它可能会派上用场。

# 红黑树的删除

在删除元素方面，我们对红黑树采用与普通搜索树相同的方法。我们定位要删除的节点，如果它至少有一个空树作为子节点，我们就立即处理它；如果没有，我们就获取左子树中最右侧的子节点并替换它。平衡的问题在于，我们可能会破坏黑色不变量，并从某些路径中移除一个黑色节点。考虑图 15-2。顶部三种情况不会引起任何问题。如果删除前黑色不变量满足，那么删除后它也满足。但底部情况是有问题的。如果我们删除一个只有黑色叶子节点的黑色节点，我们会得到一个新的叶子节点，它比所有其他叶子节点更靠近根节点。我们需要它在路径上有相同数量的黑色节点，所以我们通过将其着色为“双黑”来模拟。它携带的黑色值比应有的多一个，我们将把它向上移动到树中，直到可以消除多余的黑色：

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig2_HTML.png](img/511167_1_En_15_Fig2_HTML.png)

图 15-2 在红黑搜索树中删除叶子节点

# 节点颜色定义

```python
RED = 0
BLACK = 1
DOUBLE_BLACK = 2
```

# 双黑节点的父节点情况

现在我们可以检查所有可能的内部节点配置，其中节点有一个双黑子节点。有很多种情况，所以我将忽略叶子节点，并假设*所有*节点都有左子树和右子树。那么，完整的情况集如图 15-3 所示。如果你看着它并认为它并不详尽，因为还有更多的颜色变化，请记住，当我们知道其中一个子树必须是双黑时，在这些树中有两个红色节点是不可能的。这会违反红色不变量，并且在执行删除操作之前，树中已经满足了该不变量。在没有双黑节点的树部分也必须满足该不变量，因为该子树是我们在执行删除操作时唯一更改的部分。

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig3_HTML.png](img/511167_1_En_15_Fig3_HTML.png)

图 15-3 双黑节点的父节点情况

# 空树的处理

但是，我可以在代码中忽略空子树的情况吗？可以，如果我重新定义树为空的意义。我将使用实际节点作为空树，并说如果一棵树的左右子树都是`None`，那么它就是空的。我不允许一棵树有一个`None`子树而另一个不是，但用特殊的节点变体来表示空树并没有什么问题。这只是引入一个虚拟元素来简化代码的另一种方法。

# Node 类定义

```python
class Node(object):
    def __init__(self, value, colour, left, right):
        self.value = value
        self.colour = colour
        self.left = left
        self.right = right
    def is_empty(self):
        return self.left is None
    def __repr__(self):
        return 'Node({}, {}, left = {}, right = {})'.format(
            repr(self.value),
            repr(self.colour),
            repr(self.left),
            repr(self.right)
        )
```

# 空树类型定义

为了方便起见，我将定义我们将允许的两种类型的空树，这样我就不必在每次使用时都输入完整的初始化代码。这降低了错误创建空树的风险：

```python
EmptyTree = Node(None, BLACK, None, None)
DoubleBlackEmptyTree = Node(None, DOUBLE_BLACK, None, None)
```

# 总结

如果我们能将`EmptyTree`用作`Node`构造函数的默认参数，那就太好了，但这是不可能的。在定义`Node`之前，我们无法创建`EmptyTree`，而到那时，设置默认参数已经不可能了。（嗯，有一些技巧，相信我，但我不想深入探讨。）
现在依次考虑这些情况，从具有红色根节点的两种情况开始。在这些情况下，我们可以将黑色节点移动到顶部。我们保留它的一个子节点，该子节点的子树必须满足不变量，因为它在删除操作中没有改变（该更改一定发生在具有双黑节点的子树中）。我们将其保留在黑色根节点下，因此不会引入违反红色规则的情况，并且由于它上面的黑色节点数量与之前相同，黑色不变量也得以保留。我们将另一个子节点放在红色节点下。它不会在通往根节点的路径上添加或移除任何黑色节点，因此黑色不变量得以保留。红色不变量现在可能被违反，因此我们需要平衡树——我们稍后会处理。对于双黑树，我们可以将其更改为黑色。我们在它上面添加了一个黑色节点，这补偿了双黑节点中缺失的黑色节点。你可以在图 15-4 的顶行看到这些转换。我们将双黑节点的子树保留在同一棵树中：`a`和`b`留在左侧的`x`下；`c`和`d`留在右侧的`z`下。这意味着即使黑色节点是空的并且这些树是`None`，我们也不会冒险将`None`移动到树中更高的节点。如果双黑树是空的，那么新的黑色树也是空的，但我们不会创建会使我们关于`None`子树的规则失效的新树。

# 旋转规则

对于有两个黑色节点的情况，我们无法消除双黑节点，但我们可以将其向上移动到树中——如果我们将其移动到根节点，我们总是可以通过将根节点设置为黑色来消除它。如果我们这样做，所有路径将具有相同数量的黑色节点。因此，我们将双黑节点移动到顶部，将原本是黑色的子树放在原始根节点下方，并将原始根节点涂成红色。见图 15-4 的第二行。由于根节点位于双黑节点下方但变成了红色，它上面的黑色数量与之前相同，黑色子树也是如此，因为我们将黑色节点直接移动到它上面，并将额外的黑色放入新根节点的双黑节点中。`y`节点现在可能有一个红色子节点，因为左侧的`c`或右侧的`b`可能有红色根节点。因此，我们再次需要在转换后平衡树。我们将双黑节点下的树保持原样，因此前面关于`None`子树的观察也适用于此。

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig4_HTML.png](img/511167_1_En_15_Fig4_HTML.png)

图 15-4 删除操作的旋转规则

# 旋转和平衡规则

如果我们有一个黑色根节点和一个红色子树，我们无法仅通过这个来转换树。你可以尝试不同的转换，你会发现它们不起作用。然而，我们可以再往下看一点红色子树。由于红色不变量（并且因为空树是黑色或双黑的，所以红色树必须有子树），红色子树将有黑色子节点。如果我们计算这些树中黑色节点的数量，我们还必须得出结论，红色节点的子节点不是空的。从根节点到双黑节点的子节点的路径上至少有三个黑色节点，一个用于根节点，两个用于双黑节点。因此，从根节点，经过红色节点，向下到叶子节点，也必须有至少三个黑色节点。如果红色节点的任何子节点是空的，那么从根节点到叶子节点将只有两个黑色节点，所以它们不可能是空的。这意味着移动红色节点子节点的子树是安全的。双黑树可能是空的，所以它的子节点可能是`None`，但我们在转换中将它们保持在一起，所以那里也不会有问题。要看到转换将保留黑色不变量，你只需计算向下到子树`a–e`有多少个黑色节点。我将把这个留作你的练习。执行转换后，我们可能违反了红色不变量。我们在左侧的`c`树上方放置了一个红色节点，而`c`可能有一个红色节点，因为它之前有一个黑色父节点。在右侧，我们也在`c`树上方放置了一个红色节点，同样的道理——我们可能在一个红色节点之上放置了一个红色节点。因此，我们再次需要在之后平衡树。

# 旋转规则的应用

这些转换，我们称之为*旋转*，可以消除双黑节点或将其向上移动到根节点，在那里我们可以消除它。它们都满足黑色不变量，但所有转换都可能违反红色不变量。顶行可以通过我们为插入操作准备的平衡规则来处理。它们处理所有情况，其中有一个黑色根节点和两个红色节点沿着一条路径向下。这些规则无法处理第二行。它们不知道如何处理双黑根节点。别担心，有两种情况我们可能有一个双黑根节点和连续两个红色节点，我们可以轻松地重新平衡它们；见图 15-5。

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig5_HTML.png](img/511167_1_En_15_Fig5_HTML.png)

图 15-5 双黑平衡规则

# 实现旋转和平衡规则

现在我们准备实现旋转和新的平衡规则。然而，首先，我们仔细看看旋转的最后一行，并注意一个问题。

# DSL 的扩展

在那里，我们需要在转换的子树（而不是整棵树）上调用`balance()`。我们可以像对`balance()`函数一样使用`transformation_rule()`来实现旋转，然后在旋转转换后调用`balance()`，但这对于最后两个规则来说不够好。在那里，我们需要在转换过程中调用`balance()`。而我们的 DSL 无法处理这种情况。

# 修复 DSL

这种情况经常发生。你编写了一个 DSL、一个函数或一个类来处理到目前为止你遇到的情况，然后出现了一些超出你原先认为所有规则的情况。不过，别担心，通常修复起来很简单。并非总是如此，有时你最初的想法存在根本性缺陷，当你遇到新情况时，这一点就会变得明显，但*通常*，你可以稍微扩展或泛化你的代码来处理新情况。

# FunctionCall 类

对于我们的 DSL，我们需要一种方法来指定在转换过程中调用一个函数，这意味着在我们生成的规则的`return`语句中，我们必须能够在构建的树上添加函数调用。事实证明这很简单。我们创建一个包装函数的调用，并用它来生成一个函数调用字符串。在指定转换的树时，我们不能直接使用函数，因为那样会在规范上调用它，而不是在转换结果上调用，这很可能会灾难性地失败。但我们可以包装我们需要的信息。我选择实现这个类来包装一个函数：

```python
class FunctionCall(object):
    def __init__(self, name, expr):
        self.name = name
        self.expr = expr

class Function(object):
    def __init__(self, name):
        self.name = name

    def __call__(self, dsl_expr):
        return FunctionCall(self.name, dsl_expr)
```

# 使用 FunctionCall

我可以使用一个函数名来创建它，我将把它插入到为规则函数创建的字符串中。然后我有一个`call()`方法，用于调用语法。这样，它就能很好地与转换规则语法配合。我从`call()`返回一个`FunctionCall`实例，因为我想要一个对象，一旦调用它，我就可以从中获取函数名和表达式。在这些转换中，我只需要一个函数，但如果将来需要添加更多函数，这个类可以处理任何函数调用。我像这样包装`balance()`函数：

```python
Balance = Function("balance")
```

# 总结

仅仅为了向转换模式添加平衡功能而添加两个类可能有点过头，但这并不是复杂的代码，而且它使表达式易于阅读。因此，如果我需要在许多模式中调用函数，这项工作将很快得到回报。

# output_string 函数

在规则代码生成中，我为`FunctionCall`对象添加了一个情况：

```python
def output_string(output):
    if type(output) is str:
        return output
    if type(output) is FunctionCall:
        return output.name + '(' + output_string(output.expr) + ')'
    return 'Node(' + output.value + ', ' \
           + str(output.colour) + ', ' \
           + output_string(output.left) + ', ' \
           + output_string(output.right) + ')'
```

# mirror 函数的更新

如果我们想要能够镜像模式，我们还需要更新`mirror()`：

```python
# mirror 函数的代码
```



```python
def mirror(tree):
    if type(tree) is str:
        return tree
    elif type(tree) is FunctionCall:
        func = Function(tree.name)
        return func(mirror(tree.expr))
    else:
        return Node(tree.value, tree.colour,
                     mirror(tree.right),
                     mirror(tree.left))
```

这里，我们使用来自`tree FunctionCall`对象的函数名创建一个新的`Function`对象，并调用它来构建一个新的`FunctionCall`对象。不要修改`tree.expr`，这会是简单的解决方案，因为位于未镜像模式中的同一个对象会受到影响。

对于旋转规则，我将把`Balance()`放在前两行的输出规范周围，这样就会在那里调用 balance，而对于最后一行，我将把`Balance()`放在适当的子树上。

但首先，因为这是最简单的，我们添加新的平衡规则。这两种情况存在对称性——如果我们镜像左侧树和中间树，我们会得到从右侧树到中间树的转换——因此我们在实现中利用这一点：

```python
from_double_black = \
Node("z", DOUBLE_BLACK,
    Node("x", RED,
        "a",
        Node("y", RED, "b", "c")),
    "d")
to_double_black = \
Node("y", BLACK,
    Node("x", BLACK, "a", "b"),
    Node("z", BLACK, "c", "d"))
transformations.extend([
    transformation_rule(from_double_black, to_double_black),
    transformation_rule(mirror(from_double_black), mirror(to_double_black))
])
```

然后是旋转规则和平衡。注意每一行两个规则之间的对称性。我们可以通过镜像左侧的两个树来获得右侧的规则，所以当然，我们将使用`mirror()`来做到这一点：

```python
first_row_from = \
Node("y", RED,
    Node("x", DOUBLE_BLACK, "a", "b"),
    Node("z", BLACK, "c", "d"))
first_row_to = \
Balance(
    Node("z", BLACK,
        Node("y", RED,
            Node("x", BLACK, "a", "b"),
            "c"),
        "d")
)
second_row_from = \
Node("y", BLACK,
    Node("x", DOUBLE_BLACK, "a", "b"),
    Node("z", BLACK, "c", "d"))
second_row_to = \
Balance(Node("z", DOUBLE_BLACK,
    Node("y", RED,
        Node("x", BLACK, "a", "b"),
        "c"),
    "d"))
third_row_from = \
Node("x", BLACK,
    Node("w", DOUBLE_BLACK, "a", "b"),
    Node("z", RED,
        Node("y", BLACK, "c", "d"),
        "e"))
third_row_to = \
Node("z", BLACK,
    Balance(
        Node("y", BLACK,
            Node("x", RED,
                Node("w", BLACK, "a", "b"),
                "c"),
            "d")
    ),
    "e")
rotations = [
    # 第一行
    transformation_rule(
        first_row_from, first_row_to
    ),
    transformation_rule(
        mirror(first_row_from), mirror(first_row_to)
    ),
    # 第二行
    transformation_rule(
        second_row_from, second_row_to
    ),
    transformation_rule(
        mirror(second_row_from), mirror(second_row_to)
    ),
    # 第三行
    transformation_rule(
        third_row_from, third_row_to
    ),
    transformation_rule(
        mirror(third_row_from), mirror(third_row_to)
    )
]
def rotate_balance(tree):
    for rule in rotations:
        try:
            return rule(tree)
        except MatchError:
            pass

# 没有匹配到任何模式，因此返回原树
return tree
```

完整的实现，以及为处理空树新定义而更新的插入代码，如下所示：

```python
RED = 0
BLACK = 1
DOUBLE_BLACK = 2
class Node(object):
    def __init__(self, value, colour, left, right):
        self.value = value
        self.colour = colour
        self.left = left
        self.right = right
    if (self.left is None) != (self.right is None):
        raise TypeError("两个子树必须同时为 None 或同时不为 None")
    def is_empty(self):
        return self.left is None
    def __repr__(self):
        return 'Node({}, {}, left = {}, right = {})'.format(
            repr(self.value),
            repr(self.colour),
            repr(self.left),
            repr(self.right)
        )
EmptyTree = Node(None, BLACK, None, None)
DoubleBlackEmptyTree = Node(None, DOUBLE_BLACK, None, None)
def contains(node, value):
    if node.is_empty():
        return False
    if node.value == value:
        return True
    if node.value > value:
        return contains(node.left, value)
    if node.value < value:
        return contains(node.right, value)
def insert_rec(node, value):
    if node.is_empty():
        return Node(value, RED, EmptyTree, EmptyTree)
    if node.value == value:
        return node
    if node.value > value:
        new_tree = Node(node.value, node.colour,
                         left = insert_rec(node.left, value),
                         right = node.right)
        return balance(new_tree)
    if node.value < value:
        new_tree = Node(node.value, node.colour,
                         left = node.left,
                         right = insert_rec(node.right, value))
        return balance(new_tree)
def insert(tree, value):
    new_tree = insert_rec(tree, value)
    new_tree.colour = BLACK
    return new_tree
def rightmost_value(node):
    if node.right.is_empty():
        return node.value
    return rightmost_value(node.right)
def remove_rec(node, value):
    if node.is_empty():
        return EmptyTree
    if node.value > value:
        new_tree = Node(node.value, node.colour,
                         left = remove_rec(node.left, value),
                         right = node.right)
        return rotate_balance(new_tree)
    if node.value < value:
        new_tree = Node(node.value, node.colour,
                         left = node.left,
                         right = remove_rec(node.right, value))
        return rotate_balance(new_tree)
    # 此时 value == node.value
    if node.left.is_empty() and node.right.is_empty():
        if node.colour is RED:
            return EmptyTree
        else:
            return DoubleBlackEmptyTree
    if node.left.is_empty():
        return Node(node.right.value, BLACK,
                    node.right.left, node.right.right)
    if node.right.is_empty():
        return Node(node.left.value, BLACK,
                    node.left.left, node.left.right)
    # 一般情况下的删除
    replacement = rightmost_value(node.left)
    new_tree = Node(replacement, node.colour,
                     remove_rec(node.left, replacement),
                     node.right)
    return rotate_balance(new_tree)
def remove(tree, value):
    new_tree = remove_rec(tree, value)
    new_tree.colour = BLACK
    return new_tree
class RedBlackSearchTreeSet(object):
    def __init__(self, seq=()):
        self.tree = EmptyTree
        for value in seq:
            self.add(value)
    def add(self, element):
        self.tree = insert(self.tree, element)
    def remove(self, element):
        self.tree = remove(self.tree, element)
    def __iter__(self):
        return tree_iter(self.tree)
    def __contains__(self, element):
        return contains(self.tree, element)
    def __repr__(self):
        return 'RedBlackSearchTreeSet(tree_iter(' + repr(self.tree) + '))'
```
```


## Python 中的模式匹配

我们为转换树而编写的 DSL 基于匹配树的模式，然后对树进行转换。这种模式匹配内置于某些编程语言中，但在我撰写本文时，它尚未在 Python 中实现。不过，它正在被添加，因此当你阅读本文时，它可能已经存在了。当它已经成为语言的一部分时，我们就不需要自己实现它了。

我不能保证它看起来会与下面的代码完全一样，但 Python 当前的测试版看起来与我即将展示的类似。要匹配一个模式，你需要使用 `match` 关键字，然后在其后列出要匹配的模式列表。

对于我们的树，我们不能使用像 `RED` 和 `BLACK` 这样的简单整数变量来进行匹配。Python 会认为我们试图将变量赋值给它们。但我们可以将它们封装在一个类中，然后通过“点”操作来访问它们，从而使模式匹配生效。你可以像这样定义颜色：

```python
from enum import Enum
class Colour(Enum):
    RED = 0
    BLACK = 1
```

然后，要对一个类进行模式匹配，你必须告诉 Python 该对象包含哪些变量。你可以使用如下所示的语法来实现：

```python
class Node(object):
    value: object
    colour: Colour
    left: Node
    right: Node
    __match_args__ = ("value", "colour", "left", "right")

    def __init__(self, value,
                 colour=Colour.RED,
                 left=None, right=None):
        self.value = value
        self.colour = colour
        self.left = left
        self.right = right
```

类定义中的前四行告诉 Python 我们可以匹配哪些变量以及它们的类型。`__match_args__` 指定了这些变量的顺序。如果你省略它，仍然可以进行模式匹配，但此时必须在匹配中使用命名变量。

有了颜色和节点的定义后，处理双红违规的平衡函数将如下所示：

```python
def balance(tree):
    match tree:
        case Node(z, Colour.BLACK,
                  Node(x, Colour.RED, a, Node(y, Colour.RED, b, c)),
                  d):
            return Node(y, Colour.RED,
                        Node(x, Colour.BLACK, a, b),
                        Node(z, Colour.BLACK, c, d))
        case Node(z, Colour.BLACK,
                  Node(y, Colour.RED, Node(x, Colour.RED, a, b), c),
                  d):
            return Node(y, Colour.RED,
                        Node(x, Colour.BLACK, a, b),
                        Node(z, Colour.BLACK, c, d))
        case Node(x, Colour.BLACK,
                  a,
                  Node(z, Colour.RED, Node(y, Colour.RED, b, c), d)):
            return Node(y, Colour.RED,
                        Node(x, Colour.BLACK, a, b),
                        Node(z, Colour.BLACK, c, d))
        case Node(x, Colour.BLACK,
                  a,
                  Node(y, Colour.RED, b, Node(z, Colour.RED, c, d))):
            return Node(y, Colour.RED,
                        Node(x, Colour.BLACK, a, b),
                        Node(z, Colour.BLACK, c, d))
        case _:
            return tree
```

如你所见，它与我们编写的 DSL 非常接近（这并非巧合），但现在直接由 Python 语言支持。有用的领域特定语言常常会像这样被吸收到主流语言中，当你阅读本书时，Python 可能已经具备了这种模式匹配功能。然而，了解如何实现你自己的小型语言仍然很有用。并非所有此类语言都能被提升为主流语言的一部分，当你需要一种语言时，你无法等待数年直到它们被采纳。所以，不要觉得你在本节这部分内容上浪费了时间。

一种迭代解法
持久化结构对于大多数使用场景来说已经足够快，而且由于我们将树平衡到对数高度，在操作中不太可能耗尽调用栈。然而，采用迭代解法可以进一步提升速度，这样能省去函数调用的开销，并且完全消除了调用栈方面的顾虑。

如果领域特定语言（DSL）以及与之相关的树变换显得过于复杂，那么我有好消息要告诉你。如果以正确的方式实现，迭代且短暂的解法会更简单，但我们需要绕道经过更复杂的规则。采用新解法时，我们将从树中向上而非向下观察。这大大减少了需要考虑的情况数量。一个节点只有一个父节点、一个兄弟节点、一个祖父节点、一个叔父节点（父节点的兄弟节点）等等。在上一节的插入规则中，我们有四种情况，但如果从下方红色节点的视角来看，只需检查它是否有红色父节点，就能匹配所有情况。通过为节点添加合适的抽象来检查树结构，我们将消除所有对称情况，并简化模式匹配。在持久化解法中，我们很难做到同样的事情，因为我们在递归中构建新树；但当我们允许自己在树中移动并修改它时，就有了更多选择。

对于变换，我们不会提取值和子树。我们主要保持节点原样，重新排列它们，而不是构建新节点。我们可能会改变节点的颜色，但绝不会改变值，所有变换都采用两种形式之一：*左旋*和*右旋*（见图 15-6）。在前面的插入规则中，我们根据两个红色节点位于左侧还是右侧，使用左旋或右旋。左旋和右旋并不对称，但我们可以对想要向上移动到根节点的节点执行*旋转*操作：如果它是左子节点，则对其父节点执行右旋；如果它是右子节点，则对其父节点执行左旋。然后，我们可以为左、右情况制定完整的插入变换规则：“如果父节点是红色，旋转它，将此节点及其新兄弟节点着色为黑色，并从父节点继续。”对于顶部和底部的情况，我们还需要对底部红色节点的父节点进行一次额外的旋转。我们仍然有两种情况，但通过向上而非向下观察树，对称情况被隐式处理了。此外，我们无需访问任何不通过旋转直接修改的值，因此变换（一次或两次旋转）比需要构建新子树时简单得多。

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig6_HTML.png](img/511167_1_En_15_Fig6_HTML.png)

图 15-6
左旋和右旋

我们不会使用与持久化结构完全相同的变换规则。在持久化结构中，我们需要在递归过程中一路向上构建新树，但现在我们可以尽早恢复不变量并终止。通过稍微调整规则，检查树中稍多一些内容，我们就能在每次插入和删除时以恒定数量的树旋转和摊销恒定数量的颜色变化完成处理。但在那之前，我们必须为节点添加必要的功能。

我们首先需要更新`Node`类。在迭代解法中，平衡树时需要从叶子节点向根节点运行，因此需要添加父指针。我们将使用第 10 章中的`WeakRefProperty`类来处理`parent`引用，这样引用计数垃圾回收就能正常工作。为了确保子节点和父节点指针始终一致，我们可以添加 getter 和 setter，并将它们放入`property`类中。如果设置了节点的子节点，我们要确保其父节点也相应设置。我们将为空树使用一个虚拟类，这样就不用担心未设置空树的父节点。所有空树使用同一个对象，因此空树的父节点将指向最近将其添加到的节点，但我们只在删除时使用空树的父节点引用，并且在那里它会指向正确的节点（因为我们在使用前将其设置到了那里）。使用虚拟节点表示空树的另一个原因是，我们希望能够检查空树的颜色、找到它们的兄弟节点等，并确保它们在所有方面都像树一样行为，只是不包含任何数据或子树。

节点定义如下：

```python
class Node(object):
    parent = WeakRefProperty()

# 设置 left 或 right 时始终更新父节点
def get_left(self):
    return self._left
def set_left(self, left):
    self._left = left
    left.parent = self
left = property(get_left, set_left)
def get_right(self):
    return self._right
def set_right(self, right):
    self._right = right
    right.parent = self
right = property(get_right, set_right)
@property
def is_red(self):
    return self.colour is RED
@property
def is_black(self):
    return self.colour is BLACK
```

我没有选择在空树中存放颜色，而是使用了 `is_red` 和 `is_black` 属性。我只是觉得这样能让代码更易读，但这属于个人偏好问题。`@property` 装饰器会创建一个 `property` 对象（它像所有装饰器一样调用 `property` 构造函数）。以这种方式使用时，我们只给它一个 getter 方法——而之前使用时，我们更显式地调用了构造函数，并同时提供了 getter 和 setter。当我们将其用作装饰器时，实际上是隐式地用一个参数调用构造函数，这个参数就是装饰器后面定义的方法，因此我们只提供了一个 getter。对于这些属性，我们只需要 getter。

我们不会使用领域特定语言，而是为节点添加同样好用的属性，这样我们就能像使用 DSL 一样轻松地进行模式匹配。为此，我们需要合适的属性来测试树的结构。我们需要提取节点的父节点、祖父节点、兄弟节点和叔父节点，并判断它是内节点（右孩子的左孩子或左孩子的右孩子）还是外节点。我们还需要获取节点的内孩子或外孩子，其定义与节点是内节点还是外节点的含义类似。这些属性的实现很直接：

```python
@property
def is_left(self):
    return self is self.parent.left
@property
def is_right(self):
    return not self.is_left
@property
def sibling(self):
    p = self.parent
    if p.left is self:
        return p.right
    else:
        return p.left
@property
def uncle(self):
    return self.parent.sibling
@property
def grandparent(self):
    return self.parent.parent
@property
def is_inner(self):
    return self.is_left and self.parent.is_right or\
           self.is_right and self.parent.is_left
@property
def is_outer(self):
    return not self.is_inner
@property
def inner_child(self):
    if self.is_left:
        return self.right
    else:
        return self.left
@property
def outer_child(self):
    if self.is_left:
        return self.left
    else:
        return self.right
```

这些属性为我们提供了一种查询树结构的语言，如果你愿意，可以将其视为一种新的领域特定语言。它具备 DSL 的特质。只不过当我们只是使用 Python 现成提供的功能时，通常不会这么称呼它。

最后，我们需要一些方法来方便地转换树结构，这意味着需要一个 `rotate()` 方法，通过左旋或右旋（取决于节点是左孩子还是右孩子）将节点向上旋转一级：

```python
def replace_child(self, current, new):
    if current == self.left:
        self.left = new
    else:
        self.right = new
def rotate_left(self):
    self.parent.replace_child(self, self.right)
    b = self.right.left
    self.right.left = self
    self.right = b
def rotate_right(self):
    self.parent.replace_child(self, self.left)
    b = self.left.right
    self.left.right = self
    self.left = b
def rotate(self):
    if self.is_left:
        self.parent.rotate_right()
    else:
        self.parent.rotate_left()
```

你可能已经注意到，`Node` 定义中没有 `__init__()` 方法。这是因为我想将空树作为子树的默认值，同时希望一个虚拟树也是一个节点，这样我就能继承我们将放入节点中的所有功能。这会产生一个必须打破的循环依赖。另一个问题是，我希望构造函数只接受子树作为左树和右树（或者至少是行为类似的对象）。这对于空树来说是不可能的——如果它需要容纳其他树，它本身就应该保持不变，否则会导致无限递归。唯一阻止我们拥有空树（没有子节点）以及为 `left` 和 `right` 设置默认参数的就是构造函数，因此一个简单的解决方案是使用单独的类来表示空树和非空树，并将构造函数放在那里：

```python
class EmptyTree(Node):
    def __init__(self):
        self.colour = BLACK
EMPTY_TREE = EmptyTree()
class Tree(Node):
    def __init__(self, value,
                 colour=RED,
                 left=EMPTY_TREE,
                 right=EMPTY_TREE):
        self.value = value
        self.colour = colour
        self.parent = None
        self.left = left
        self.right = right
```

这虽然不美观，但能完成任务，并允许我们将递归类型定义的基础设为该类型本身的一个实例。

检查值是否在搜索树中
除非我们添加或删除节点，否则无需担心平衡问题。如果在搜索之前红黑树的不变量成立，那么搜索之后它们仍然成立。因此 `find_node()` 和 `contains()` 与我们在第 14 章中编写的相同：

```python
# 不要用 None 节点调用
def find_node(tree, value):
    n = tree
    while True:
        if n.value == value:
            return n
        elif n.value > value:
            # 向左走
            if n.left is EMPTY_TREE:
                return n
            n = n.left
        else: # n.value < value:



# 向右移动
如果 `n.right` 是 EMPTY_TREE：
    返回 `n`
`n = n.right`

## 插入操作
插入操作的大部分逻辑与通用搜索树相同：我们沿树向下搜索，找到必须插入新值的节点。我们找到一个最多只有一个子树的节点——因为否则我们可以继续沿其中一个子树向下搜索——然后在该位置创建一个带有空子树的新节点。由于我们处理的是红黑搜索树而非简单搜索树，因此必须为新节点赋予颜色，并确保插入后满足不变量。我们将其着色为红色，因为它隐式地拥有两个黑色子树，并且它替换了一个黑色的空树。由于它是红色的，其子树的黑色深度与被替换的树相同，因此黑色不变量得以满足。然而，它的父节点可能也是红色的，因此我们需要修复红色不变量：

```python
def insert(tree, value):
    n = find_node(tree, value)
    if n.value == value:
        return # 已存在
    new_node = Tree(value)
    if n.value > value:
        n.left = new_node
    else:
        n.right = new_node
    fix_red_red(new_node)
```

为了修复红色不变量，我们使用以下替代规则，这些规则允许我们将树结构的修改限制在最多两次，其余更新仅需更改颜色。由于修改树结构比更改颜色成本更高——你需要更新对其他节点的引用，而不仅仅是单个值——因此这可以带来速度提升。这些规则如图 15-7 所示（对称情况未列出）。箭头指向 `fix_red_red()` 中当前处理的节点。如果你处于情况 3，则转换后红色不变量已恢复。如果你处于情况 2，下一步将进入情况 3，只有情况 1 可以继续迭代；参见图 15-8，其中 *开始* 表示我们考虑要转换的树，箭头表示转换如何串联，*完成* 表示我们停止重新平衡树。

情况 2 和情况 3 会改变树结构，但每次插入中你最多只能进入这些情况两次（每种情况一次）。情况 1 仅改变颜色。通过这些规则，我们始终只需进行常数次转换。稍后我们将看到，颜色更改的次数也是均摊常数。插入操作仍然需要对数时间——查找插入位置需要对数时间搜索——但维护平衡不变量仅需额外的常数时间。

我们可以通过检查节点的叔父节点是否为红色来识别情况 1。仅当节点及其父节点均为红色时，我们才运行修复程序；如果父节点为红色，我们知道祖父节点为黑色，因此只有叔父节点决定我们处于哪种情况，情况 1 即叔父节点为红色。在这种情况下，我们需要将父节点和叔父节点着色为黑色，并将祖父节点着色为红色。情况 2 与情况 3 的区别在于相关节点是内节点还是外节点。如果是内节点，则我们处于情况 2，需要旋转该节点以完成转换。如果是外节点，则我们处于情况 3，此时需要旋转父节点。之后，我们将父节点着色为黑色，将（新的）兄弟节点着色为红色，然后完成操作：

```python
def fix_red_red(node):
    while node.parent.is_red:
        if node.uncle.is_red:

            # 情况 1
            node.parent.colour = BLACK
            node.uncle.colour = BLACK
            node.grandparent.colour = RED
            node = node.grandparent
        elif node.is_inner:

            # 情况 2
            old_parent = node.parent
            node.rotate()
            node = old_parent
        else:
```

# 情况 3
node.parent.rotate()
node.parent.colour = BLACK
```

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig8_HTML.png](img/511167_1_En_15_Fig8_HTML.png)

图 15-8
插入时各情况之间的转换

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig7_HTML.png](img/511167_1_En_15_Fig7_HTML.png)

图 15-7
插入后修正树的备选规则

```
node.sibling.colour = RED
return # 修正完成
```

我想你会同意，即使没有 DSL，这个版本的数据结构实现起来也更简单。通过在树中查找来消除对称性，极大地简化了问题。

**删除**
删除的核心思想与以往相同。找到要删除的节点，如果它有两个子节点，则获取左子树中最右侧的值，将其放入该节点，然后从左子树中删除最右侧的值。如果我们需要删除一个最多只有一个子树的节点，那么我们就获取非空子树（如果两者都为空，则获取空子树），并用这个子树替换要删除的节点。
如果要删除的节点是红色，那么我们就不会违反任何不变量。父节点和子节点都必须是黑色，这意味着我们将一个黑色节点添加到另一个黑色节点上，从而不会违反红色不变量。红色节点不计入路径的黑色深度，因此删除它不会改变任何东西，从而黑色不变量也得到满足。然而，如果我们要删除的节点是黑色，我们可能会遇到麻烦。替换节点可能是红色的，在这种情况下，我们有破坏红色不变量的风险。这是一个简单的修复方法。我们可以将其涂成黑色，这样红色不变量就必然得到满足。如果它原本是红色，将其涂成黑色也会满足黑色不变量——我们用黑色替换节点替换了它的黑色父节点，从路径中移除了一个黑色节点，但随后我们将替换节点涂成黑色时又加回了一个。如果它已经是黑色，而我们又将其涂成黑色，那么我们就将其涂成了双黑，这是我们必须修复的问题。

代码（不含修复双黑节点的函数）看起来与上一章中预期的类似：

```python
def get_rightmost(node):
    while node.right is not EMPTY_TREE:
        node = node.right
    return node
def remove(tree, value):
    n = find_node(tree, value)
    if n.value != value:
        return # 树中不存在该值
    if n.left is not EMPTY_TREE and n.right is not EMPTY_TREE:
        rightmost = get_rightmost(n.left)
        n.value = rightmost.value
        remove(n.left, rightmost.value)
    else:
        replacement = n.left \
            if n.right is EMPTY_TREE \
            else n.right
        n.parent.replace_child(n, replacement)
        if n.is_black:
            if replacement.is_red:
                replacement.colour = BLACK
            else:
                replacement.colour = BLACK
                fix_double_black(replacement)
```

我们没有将任何节点涂成额外的黑色，而是像在持久化解决方案中那样，将颜色作为一种概念性的颜色，表示通向子树中叶节点的路径上的一个额外黑色节点。在那里，我们需要额外的颜色来进行模式匹配，但现在我们将从引用一个双黑节点开始每次变换，这为我们提供了关于它的所有必要信息。
根据我们是否有空树等情况（尽管为空的树设置虚拟节点有很大帮助），我们可能需要匹配许多树来进行变换。然而，我们可以做一个观察，这在一定程度上限制了数量。如果我们考虑双黑节点及其兄弟节点，我们会发现兄弟节点总是有两个非空子树。从规则到双黑节点子树中叶节点的路径，比到兄弟节点子树中叶节点的路径少一个黑色节点，并且双黑节点是黑色的。如果兄弟节点是黑色的，那么子树中的黑色路径必须与双黑节点子树中的路径计数相同，并且其长度至少为 2（包括它自身及其空子节点，如果它们为空的话）。因此，兄弟节点的子节点必须拥有（可能为空的）子树。如果兄弟节点是红色的，你可以用同样的论点，只是子节点必须更大。这意味着我们总是可以假设兄弟节点有非空子节点，并考虑由双黑节点、其父节点、其兄弟节点以及兄弟节点的子节点组成的树。
我们考虑所有双黑节点、其父节点、其兄弟节点以及兄弟节点子节点的组合，以制定新规则。这意味着所有满足红色不变量（即，如果父节点是红色，那么兄弟节点也不能是红色，等等）的颜色组合。我数了一下，组合有 18 种（但我可能数错了，所以你最好检查一下）。幸运的是，我们可以通过考虑对称性将其减半，并且事实证明，某些规则对某些颜色不敏感。你可以在图 15-9 中看到双黑节点是左子节点情况下的新变换规则。双黑节点是右子树的四种情况是对称的，我们可以使用 `mirror()` 函数来处理它们。
**练习：** 说服自己，这些规则及其镜像规则涵盖了双黑节点、其父节点、其兄弟节点以及兄弟节点子节点的所有组合。
灰色节点可以是红色或黑色，除了情况 2 之外，它们在变换中保留其颜色。在情况 2 中，根节点将通过变换被涂成黑色或双黑：如果 *y* 原本是红色，则涂成黑色；否则涂成双黑（可以将其视为将节点涂成黑色，但当你将一个黑色节点涂成黑色时，它就变成了双黑）。

这些规则并不总是将双黑节点向上推——之前的规则是这样做的，并且这显然保证了应用它们时某种程度的进展。现在，只有一条规则可能做到这一点。有一条规则，即情况 1，甚至将其向下推。那么，我们如何看出这些变换会引导我们走向终止呢？为此，我们必须看看每个变换为哪些后续变换打开了可能性。考虑情况 1：变换之后，双黑节点有一个红色父节点和一个黑色兄弟节点。这意味着下一个变换是其他三种情况之一。情况 2 会将双黑节点向上移动，或者当根节点为红色时完全消除它（我们稍后会解释原因）。如果我们从情况 1 进入情况 2，根节点是红色的，因此我们将在此时终止。情况 3 会给兄弟节点一个红色右子树，这意味着我们可以应用情况 4 来消除黑色子树。图 15-10 显示了这些情况是如何关联的。唯一可能循环的情况是情况 2；所有其他情况都会在恒定数量的转换后导致终止——而在情况 2 中，我们将双黑节点向上移动，限制了我们可以持续的时间。因此，最终应用这些变换将会终止。

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig9_HTML.png](img/511167_1_En_15_Fig9_HTML.png)

图 15-9
迭代删除的旋转规则

让我们详细检查它们，看看它们是否满足不变量。首先，红色不变量：对于情况 1，我们观察到只有一个红色节点，并且它在变换后具有黑色邻居。对于情况 2，我们引入了一个带有黑色子节点的红色节点，并且父节点将是黑色或双黑（也是黑色）。对于情况 3，我们必须检查节点 *w* 和树 *d*，这是唯一可能破坏不变量的地方。然而，*d* 在变换前位于一个红色节点之下，因此它不能有红色根节点。在情况 4 中，根节点的子节点是黑色的，并且与变换前根节点的颜色相同，因此它不会违反红色不变量。节点 *z* 的颜色和子节点与之前相同，因此我们也不会在那里遇到问题。

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig10_HTML.png](img/511167_1_En_15_Fig10_HTML.png)

图 15-10
删除节点时各情况之间的转换

请注意，由于只能多次进入情况 2，我们最多只能改变树拓扑结构三次（最长的路径是情况 1 到情况 3 再到情况 4），之后我们只改变节点的颜色。使用更复杂的 DSL（正如我在讨论插入时暗示的那样），你可以优化代码，只更新你严格需要的属性。由于更新颜色比旋转树时更新引用更快，因此如果你需要一个非常快速的搜索树，这是值得的。尽管如此，这对于我们的概念理解并非必要，因此我在此不再赘述。然而，作为开发更好 DSL 的练习，我想你会发现它很有趣。
对于黑色不变量，再次考虑这些情况，并计算每个终端树上方有多少个黑色节点。它们在变换前后必须相同。在情况 1 中，变换前后，*a* 和 *b* 上方有一个黑色节点和一个双黑节点，其他树上方有两个黑色节点。在情况 2 中，这取决于左侧根节点的颜色。如果它是红色，我们将右侧的根节点涂成黑色。这为之前以双黑节点为根的树增加了一个黑色节点，但这仅仅意味着我们找回了丢失的黑色节点，因此我们可以将双黑节点改为简单的黑色。对于其余的树，我们移除了节点 *w* 上的黑色，但将其添加到了根节点上，因此我们最终得到相同数量的黑色节点。通过这种变换，如果左侧的根节点是红色的，我们可以终止修复过程，因为双黑节点消失了。如果输入的根节点已经是黑色的，我们将新的根节点涂成双黑，为 *a* 和 *b* 保留了相同数量的黑色，但为其他树移除了一个黑色，并用双黑替换了它。这意味着它们比以前少了一个黑色（因为双黑意味着我们缺少一个黑色），但由于根节点是双黑，这匹配了计数。对于情况 3，变换前后，*a* 和 *b* 上方有一个双黑节点，*c* 和 *d* 上方有一个黑色节点，其余两棵树上方有两个黑色节点。最后，对于情况 4，我们在 *a* 和 *b* 上方有一个双黑节点。我们将其改为两个黑色节点，解决了缺失黑色的问题。对于其余的树，变换前后我们拥有相同数量的黑色节点。

我们可以像这样实现这些转换：

```python
def fix_double_black(node):
```

# 只有*真正*的根节点没有

# 祖父节点，如果我们到达那里，

# 就完成了。
while node.grandparent:
if node.sibling.is_red:

# 情况 1（兄弟节点为红色意味着父节点为黑色）
p = node.parent
node.sibling.rotate()
node.parent.colour = RED
node.grandparent.colour = BLACK
node.parent = p
continue

# 如果执行到这里，我们处于情况 2、3 或 4
if node.sibling.outer_child.is_red:

# 情况 4
node.sibling.colour = node.parent.colour
node.parent.colour = BLACK
node.sibling.outer_child.colour = BLACK
node.sibling.rotate()
return # 完成

# 现在我们知道兄弟节点的外侧子节点

# 是黑色，因此我们可以检查内侧子节点，以判断

# 是否处于情况 3
if node.sibling.inner_child.is_red:

# 情况 3
p = node.parent
node.sibling.colour = RED
node.sibling.inner_child.colour = BLACK
node.sibling.inner_child.rotate()
node.parent = p
continue



# 我们必然处于情况 2
`node.sibling.colour = RED`
if `node.parent.is_red`:
    `node.parent.colour = BLACK`
    return # 完成
else:
    `node.parent.colour = BLACK`
    `node = node.parent`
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
```
