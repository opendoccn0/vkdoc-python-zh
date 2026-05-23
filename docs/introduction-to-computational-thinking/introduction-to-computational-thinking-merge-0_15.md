## 15. 红黑搜索树

有许多平衡搜索树的策略，以确保其操作的对数运行时间。所有方法都涉及在插入或删除元素时修改树并重新平衡以最小化其高度，在本章中，我将向你展示一种技术：*红黑搜索树*。这是一种搜索树，我们为每个节点添加两种*颜色*之一，即*红色*或*黑色*：

```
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

*   *红色不变性*：没有红色节点可以有红色父节点。

*   *黑色不变性*：从节点到其任何叶子的所有路径必须经过相同数量的黑色节点。

这两个不变性保证了树是平衡的。如果我们忽略红色节点，黑色不变性表明从根到叶子的所有路径具有相同数量的节点，这意味着树是完全平衡的。红色不变性表明最长路径不能任意长于最短路径，因为它最多可以有两倍数量的节点——即我们可以合法地添加到黑色节点路径上的红色节点。
出于实际目的，我们将所有空树赋予相同的颜色。如果我们使用 `None` 来表示空树，那么我们就必须为其定义颜色，因为我们无法向 `None` 添加属性，但即使我们使用自己的类来表示空树，定义空树的颜色而不是拥有显式属性也有好处。如果这样做，我们必须将空树的颜色定义为黑色。

**练习：** 尝试绘制一个包含两个值的搜索树，即有两个非空子树，其中一个有两个空子节点，另一个有一个空子节点。尝试将空树涂成红色。你能给非空节点着色，使树满足两个颜色不变性吗？如果将空树涂成黑色呢？

当我们在红黑搜索树中搜索时，我们使用上一章中看到的函数。红黑搜索树只是一棵搜索树，除非我们担心平衡问题。我们只在插入或删除元素时才进行平衡操作，本章将介绍如何确保在修改树的这两个操作结束时维持不变性。

一种持久化递归解决方案
我们的第一个解决方案将采用持久化数据结构，即在执行操作时构建新树。自然地，这将基于递归函数实现。我们沿着树向下进行插入或删除操作，就像在普通搜索树的持久化解决方案中所做的那样，但这次在从递归调用返回时，我们将重构树。每当发现不变量被违反时，我们就会对当前树进行变换，使其满足不变量。

插入
插入是最简单的操作，因此我们先处理它。与之前一样，我们向下搜索，直到找到应添加新节点的位置。根据定义，新节点将替换的空树是黑色的，其子节点也将是黑色的。如果将其着色为黑色，那么它的子节点将比我们替换的叶子节点低一个黑色节点，这违反了不变量。因此，我们将其着色为红色。现在第一个不变量满足了，但如果新节点的父节点是红色，我们就违反了第二个不变量。当从递归返回时，我们将通过重新排列树来消除作为红色节点父节点的红色节点。除非我们在返回时添加额外的红色节点（我们不会这样做），否则最多只会出现一个这样的情况，因此我们只需要检查这种情况。图 15-1 中的转换规则将对违反红色不变量的树进行重构。如果你遇到边缘处的任何一棵树，需要将其转换为中间的树。所有树 a、b、c 和 d 都满足红色和黑色不变量，因为整棵树满足黑色不变量，而唯一违反红色不变量的地方是图中看到的两个红色节点。当我们变换树时，从 a、b、c 和 d 到叶子节点的黑色节点数量保持不变。我们移除它们上方的一个黑色节点，并用另一个替换；我们得到了两个新的黑色节点，但它们不在同一条路径上。a、b、c 或 d 中是否有红色根节点并不重要，因为在变换后的树中，它们的根节点的父节点是黑色的。我将留给你去验证树的顺序是否保持不变。变换之后，我们消除了连续的两个红色节点，但创建了一个带有红色根节点的树，如果其父节点是红色的，那么当我们从递归调用返回时，就会再次遇到需要处理的情况之一。不过，这没问题；我们一路向上进行变换，直到根节点。我们可能仍然在根节点处有连续的两个红色节点——变换仅适用于根节点为黑色的树。如果最终出现两个红色节点，我们需要修复它以保持不变量。但这很简单：每次从插入返回时，只需将根节点着色为黑色。将红色根节点着色为黑色会向所有路径添加一个黑色节点，但由于这是针对*所有*路径的，因此不变量得以满足。

插入代码（除了平衡部分）如下所示：

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig1_HTML.png](img/511167_1_En_15_Fig1_HTML.png)

图 15-1
红黑搜索树插入的平衡规则

```
def insert_rec(node, value):
if node is None:
return Node(value, colour = RED)
```

```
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

```
Node("z", BLACK,
Node("x", RED,
"a",
Node("y", RED, "b", "c")),
"d")
```

而中间的树看起来像这样：

```
Node("y", RED,
Node("x", BLACK, "a", "b"),
Node("z", BLACK, "c", "d"))
```

我们使用完全相同的 `Node` 类，但对于不属于模式的值和子树（即 a、b、c 和 d），我们使用字符串。

你现在可能会反对说这算不上什么编程语言，你说得对，但这在领域特定语言中很常见。它们是小型语言。然而，正如有些人可能会说的，重要的不是大小，而是你用它能做什么。我们要做的是将第一个树规范与真实树进行匹配，如果能够匹配且颜色相符，我们将提取值和子树，并将它们放入一个表中：

```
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

```
def build_from_pattern(pattern, table):
if type(pattern) is str:
return table[pattern]
val = table[pattern.value]
col = pattern.colour
return Node(val, col,
left = build_from_pattern(pattern.left, table),
right = build_from_pattern(pattern.right, table)
)
```

将两者结合，我们就得到了一个转换函数：

```
def transform(from_pattern, to_pattern, tree):
match_table = match(from_pattern, tree)
return build_from_pattern(to_pattern, match_table)
```

现在我们可以遍历源模式（图中边缘的四棵树）并尝试转换它们。如果转换成功，则返回结果；但如果所有尝试都失败，则返回原始树：

```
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

```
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

```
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

```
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

我们将模式结构中的节点作为第一个参数，一个可以从中提取值的变量作为第二个参数，以及一个用于存放代码的列表。最后返回该列表，以便在`transformation_rule()`函数中更容易获取。其思路是：为节点的所有子树命名，这样我们就可以用这些名称提取嵌套信息。在创建的函数中首次调用时，节点是`tree`，我们会将`tree`赋值给一个与模式中值同名的变量。如果仅此而已，那就完成了。我们已经将变量赋值为所需的值。但如果它是一个节点，我们会在子树上递归，并告诉它们应从左子树和右子树获取值。递归完成后，我们将变量改为其值，因为这才是输出树中需要的值。

返回值应该只是树。我们不能使用`Node`类的`__repr__()`方法，因为它会将字符串用`""`引号括起来，而且无法处理仅包含字符串的树。但这是一个简单的递归：

```
def output_string(output):
if type(output) is str:
return output
value = output.value + ".value"
return 'Node(' + value + ', ' \
+ str(output.colour) + ', ' \
+ output_string(output.left) + ', ' \
+ output_string(output.right) + ')'
```

指定转换规则并不比以前更简洁：

```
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

但仍然比手动编写函数简单。不过`balance()`函数更加简洁：

```
def balance(tree):
for rule in transformations:
try:
return rule(tree)
except MatchError:
pass

# 没有匹配到任何模式，因此返回树
return tree
```

现在，后续添加更多转换也变得更加直接。我们需要为它们创建规则函数，但我们的处理流程可以处理任何转换，因此添加起来很容易。我们可能在开发 DSL 上多花了一点时间，但这很快就会得到回报，因为现在我们需要实现删除操作，并且必须添加更多规则。

不过，还有另一个问题我们最好也处理一下。树中存在对称性——左右子树是垂直镜像的，上下子树也是如此（如果你忽略我们给节点和子树起的名称）。如果我们手动编写模式匹配，就必须处理所有四种情况，但有了我们的 DSL，我们可以编写一个镜像树的函数并使用它们。我们需要显式实现的转换越少越好，这包括在 DSL 中指定它们。这既繁琐又容易出错，因此如果可以的话，我们希望避免编写对称的情况，而我们当然可以做到。计算机擅长像镜像树这样简单的事情——我们只需要镜像一个节点的子节点，然后交换左右子树。对于转换，我们需要同时镜像“目标”树，这样策略才能生效，否则我们会把值和子树放错顺序；我将把这个留给勤奋的学生作为练习。

我们可以像这样指定所有四种转换：

```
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

**练习：** 请确认，如果你同时翻转左侧树和中间树，你会得到与右侧规则相同的转换；如果你镜像顶部树和中间树，你会得到与底部规则相同的转换。
当然，这次并没有节省我们的工作量，因为我们已经实现了所有四个规则，所以如果这就是我们要做的全部工作，那么现在想出这个更聪明的解决方案就没有太大意义了。这是我们之前就应该考虑的事情，但现在为时已晚。然而，如果我们需要添加更多转换，它可能会派上用场。

删除

在删除元素方面，我们对红黑树采用与普通搜索树相同的方法。我们定位要删除的节点，如果它至少有一个空树作为子节点，我们就立即处理它；如果没有，我们就获取左子树中最右侧的子节点并替换它。平衡的问题在于，我们可能会破坏黑色不变量，并从某些路径中移除一个黑色节点。考虑图 15-2。顶部三种情况不会引起任何问题。如果删除前黑色不变量满足，那么删除后它也满足。但底部情况是有问题的。如果我们删除一个只有黑色叶子节点的黑色节点，我们会得到一个新的叶子节点，它比所有其他叶子节点更靠近根节点。我们需要它在路径上有相同数量的黑色节点，所以我们通过将其着色为“双黑”来模拟。它携带的黑色值比应有的多一个，我们将把它向上移动到树中，直到可以消除多余的黑色：

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig2_HTML.png](img/511167_1_En_15_Fig2_HTML.png)

图 15-2
在红黑搜索树中删除叶子节点

```
RED = 0
BLACK = 1
DOUBLE_BLACK = 2
```

现在我们可以检查所有可能的内部节点配置，其中节点有一个双黑子节点。有很多种情况，所以我将忽略叶子节点，并假设*所有*节点都有左子树和右子树。那么，完整的情况集如图 15-3 所示。如果你看着它并认为它并不详尽，因为还有更多的颜色变化，请记住，当我们知道其中一个子树必须是双黑时，在这些树中有两个红色节点是不可能的。这会违反红色不变量，并且在执行删除操作之前，树中已经满足了该不变量。在没有双黑节点的树部分也必须满足该不变量，因为该子树是我们在执行删除操作时唯一更改的部分。

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig3_HTML.png](img/511167_1_En_15_Fig3_HTML.png)

图 15-3
双黑节点的父节点情况

但是，我可以在代码中忽略空子树的情况吗？可以，如果我重新定义树为空的意义。我将使用实际节点作为空树，并说如果一棵树的左右子树都是`None`，那么它就是空的。我不允许一棵树有一个`None`子树而另一个不是，但用特殊的节点变体来表示空树并没有什么问题。这只是引入一个虚拟元素来简化代码的另一种方法。

如果我不使用这个技巧，并且给空树赋予子树，那么图 15-3 中的任何情况都无法匹配初始的空双黑树。使用这个技巧，所有此类情况都会被捕获。在转换中，我必须小心，不要获取一个`None`子树并将其放置在一个非`None`兄弟节点的地方，但我们会看到，在制定规则时不会发生这种情况：

```
class Node(object):
def __init__(self, value,
colour,
left,
right):
self.value = value
self.colour = colour
self.left = left
self.right = right
if (self.left is None) != (self.right is None):
raise TypeError("一个子节点为 None，另一个不是。")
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

使用这个类，并通过将具有`None`子树的树视为空树，我可以对空树的子树进行模式匹配。只要这些子树回到同一个节点，我就可以在模式匹配转换规则期间更改叶子节点的颜色。如果我创建了一个非空但具有`None`子节点的节点，就会遇到麻烦，但我会在构造函数中检查是否发生这种情况，并在发生时抛出异常。我们将应用的规则都不会这样做。你可能会争辩说，因为我只在构造函数中检查子树，所以没有什么能阻止我们显式地将子树设置为`None`，这是正确的。然而，在我们当前实现的持久化版本的红黑搜索树中，这种情况不会发生。一旦节点被创建，我们就永远不会更改它。

为了方便起见，我将定义我们将允许的两种类型的空树，这样我就不必在每次使用时都输入完整的初始化代码。这降低了错误创建空树的风险：

```
EmptyTree = Node(None, BLACK, None, None)
DoubleBlackEmptyTree = Node(None, DOUBLE_BLACK, None, None)
```

如果我们能将`EmptyTree`用作`Node`构造函数的默认参数，那就太好了，但这是不可能的。在定义`Node`之前，我们无法创建`EmptyTree`，而到那时，设置默认参数已经不可能了。（嗯，有一些技巧，相信我，但我不想深入探讨。）
现在依次考虑这些情况，从具有红色根节点的两种情况开始。在这些情况下，我们可以将黑色节点移动到顶部。我们保留它的一个子节点，该子节点的子树必须满足不变量，因为它在删除操作中没有改变（该更改一定发生在具有双黑节点的子树中）。我们将其保留在黑色根节点下，因此不会引入违反红色规则的情况，并且由于它上面的黑色节点数量与之前相同，黑色不变量也得以保留。我们将另一个子节点放在红色节点下。它不会在通往根节点的路径上添加或移除任何黑色节点，因此黑色不变量得以保留。红色不变量现在可能被违反，因此我们需要平衡树——我们稍后会处理。对于双黑树，我们可以将其更改为黑色。我们在它上面添加了一个黑色节点，这补偿了双黑节点中缺失的黑色节点。你可以在图 15-4 的顶行看到这些转换。我们将双黑节点的子树保留在同一棵树中：`a`和`b`留在左侧的`x`下；`c`和`d`留在右侧的`z`下。这意味着即使黑色节点是空的并且这些树是`None`，我们也不会冒险将`None`移动到树中更高的节点。如果双黑树是空的，那么新的黑色树也是空的，但我们不会创建会使我们关于`None`子树的规则失效的新树。

对于有两个黑色节点的情况，我们无法消除双黑节点，但我们可以将其向上移动到树中——如果我们将其移动到根节点，我们总是可以通过将根节点设置为黑色来消除它。如果我们这样做，所有路径将具有相同数量的黑色节点。因此，我们将双黑节点移动到顶部，将原本是黑色的子树放在原始根节点下方，并将原始根节点涂成红色。见图 15-4 的第二行。由于根节点位于双黑节点下方但变成了红色，它上面的黑色数量与之前相同，黑色子树也是如此，因为我们将黑色节点直接移动到它上面，并将额外的黑色放入新根节点的双黑节点中。`y`节点现在可能有一个红色子节点，因为左侧的`c`或右侧的`b`可能有红色根节点。因此，我们再次需要在转换后平衡树。我们将双黑节点下的树保持原样，因此前面关于`None`子树的观察也适用于此。

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig4_HTML.png](img/511167_1_En_15_Fig4_HTML.png)

图 15-4
删除操作的旋转规则

如果我们有一个黑色根节点和一个红色子树，我们无法仅通过这个来转换树。你可以尝试不同的转换，你会发现它们不起作用。然而，我们可以再往下看一点红色子树。由于红色不变量（并且因为空树是黑色或双黑的，所以红色树必须有子树），红色子树将有黑色子节点。如果我们计算这些树中黑色节点的数量，我们还必须得出结论，红色节点的子节点不是空的。从根节点到双黑节点的子节点的路径上至少有三个黑色节点，一个用于根节点，两个用于双黑节点。因此，从根节点，经过红色节点，向下到叶子节点，也必须有至少三个黑色节点。如果红色节点的任何子节点是空的，那么从根节点到叶子节点将只有两个黑色节点，所以它们不可能是空的。这意味着移动红色节点子节点的子树是安全的。双黑树可能是空的，所以它的子节点可能是`None`，但我们在转换中将它们保持在一起，所以那里也不会有问题。要看到转换将保留黑色不变量，你只需计算向下到子树`a–e`有多少个黑色节点。我将把这个留作你的练习。执行转换后，我们可能违反了红色不变量。我们在左侧的`c`树上方放置了一个红色节点，而`c`可能有一个红色节点，因为它之前有一个黑色父节点。在右侧，我们也在`c`树上方放置了一个红色节点，同样的道理——我们可能在一个红色节点之上放置了一个红色节点。因此，我们再次需要在之后平衡树。
这些转换，我们称之为*旋转*，可以消除双黑节点或将其向上移动到根节点，在那里我们可以消除它。它们都满足黑色不变量，但所有转换都可能违反红色不变量。顶行可以通过我们为插入操作准备的平衡规则来处理。它们处理所有情况，其中有一个黑色根节点和两个红色节点沿着一条路径向下。这些规则无法处理第二行。它们不知道如何处理双黑根节点。别担心，有两种情况我们可能有一个双黑根节点和连续两个红色节点，我们可以轻松地重新平衡它们；见图 15-5。
对于最后一行，我们可以再次应用插入平衡规则；我们只需要对根节点的子树执行此操作，左侧是`y`，右侧是`z`。这些是具有黑色根节点的树，其中可能连续有两个红色节点。

现在我们准备实现旋转和新的平衡规则。然而，首先，我们仔细看看旋转的最后一行，并注意一个问题。

![../images/511167_1_En_15_Chapter/511167_1_En_15_Fig5_HTML.png](img/511167_1_En_15_Fig5_HTML.png)

图 15-5
双黑平衡规则

在那里，我们需要在转换的子树（而不是整棵树）上调用`balance()`。我们可以像对`balance()`函数一样使用`transformation_rule()`来实现旋转，然后在旋转转换后调用`balance()`，但这对于最后两个规则来说不够好。在那里，我们需要在转换过程中调用`balance()`。而我们的 DSL 无法处理这种情况。
这种情况经常发生。你编写了一个 DSL、一个函数或一个类来处理到目前为止你遇到的情况，然后出现了一些超出你原先认为所有规则的情况。不过，别担心，通常修复起来很简单。并非总是如此，有时你最初的想法存在根本性缺陷，当你遇到新情况时，这一点就会变得明显，但*通常*，你可以稍微扩展或泛化你的代码来处理新情况。

对于我们的 DSL，我们需要一种方法来指定在转换过程中调用一个函数，这意味着在我们生成的规则的`return`语句中，我们必须能够在构建的树上添加函数调用。事实证明这很简单。我们创建一个包装函数的调用，并用它来生成一个函数调用字符串。在指定转换的树时，我们不能直接使用函数，因为那样会在规范上调用它，而不是在转换结果上调用，这很可能会灾难性地失败。但我们可以包装我们需要的信息。我选择实现这个类来包装一个函数：

```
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

我可以使用一个函数名来创建它，我将把它插入到为规则函数创建的字符串中。然后我有一个`call()`方法，用于调用语法。这样，它就能很好地与转换规则语法配合。我从`call()`返回一个`FunctionCall`实例，因为我想要一个对象，一旦调用它，我就可以从中获取函数名和表达式。在这些转换中，我只需要一个函数，但如果将来需要添加更多函数，这个类可以处理任何函数调用。我像这样包装`balance()`函数：

```
Balance = Function("balance")
```

仅仅为了向转换模式添加平衡功能而添加两个类可能有点过头，但这并不是复杂的代码，而且它使表达式易于阅读。因此，如果我需要在许多模式中调用函数，这项工作将很快得到回报。

在规则代码生成中，我为`FunctionCall`对象添加了一个情况：

```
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

如果我们想要能够镜像模式，我们还需要更新`mirror()`：

```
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

```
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

```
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
"d"))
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

```
RED = 0
BLACK = 1
DOUBLE_BLACK = 2
class Node(object):
def __init__(self,
value,
colour,
left,
right):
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
def __init__(self, seq = ()):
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

## Python 中的模式匹配

我们为转换树而编写的 DSL 基于匹配树的模式，然后对树进行转换。这种模式匹配内置于某些编程语言中，但在我撰写本文时，它尚未在 Python 中实现。不过，它正在被添加，因此当你阅读本文时，它可能已经存在了。当它已经成为语言的一部分时，我们就不需要自己实现它了。

我不能保证它看起来会与下面的代码完全一样，但 Python 当前的测试版看起来与我即将展示的类似。要匹配一个模式，你需要使用 `match` 关键字，然后在其后列出要匹配的模式列表。

对于我们的树，我们不能使用像 `RED` 和 `BLACK` 这样的简单整数变量来进行匹配。Python 会认为我们试图将变量赋值给它们。但我们可以将它们封装在一个类中，然后通过“点”操作来访问它们，从而使模式匹配生效。你可以像这样定义颜色：

```
from enum import Enum
class Colour(Enum):
RED = 0
BLACK = 1
```

然后，要对一个类进行模式匹配，你必须告诉 Python 该对象包含哪些变量。你可以使用如下所示的语法来实现：

```
class Node(object):
value: object
colour: Colour
left: Node
right: Node
__match_args__ = ("value", "colour", "left", "right")
def __init__(self, value,
colour = Colour.RED,
left = None, right = None):
self.value = value
self.colour = colour
self.left = left
self.right = right
```

类定义中的前四行告诉 Python 我们可以匹配哪些变量以及它们的类型。`__match_args__` 指定了这些变量的顺序。如果你省略它，仍然可以进行模式匹配，但此时必须在匹配中使用命名变量。

有了颜色和节点的定义后，处理双红违规的平衡函数将如下所示：

```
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

```
class Node(object):
parent = WeakRefProperty()
```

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

```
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

```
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

```
class EmptyTree(Node):
    def __init__(self):
        self.colour = BLACK
EMPTY_TREE = EmptyTree()
class Tree(Node):
    def __init__(self, value,
                 colour = RED,
                 left = EMPTY_TREE,
                 right = EMPTY_TREE):
        self.value = value
        self.colour = colour
        self.parent = None
        self.left = left
        self.right = right
```

这虽然不美观，但能完成任务，并允许我们将递归类型定义的基础设为该类型本身的一个实例。

检查值是否在搜索树中

除非我们添加或删除节点，否则无需担心平衡问题。如果在搜索之前红黑树的不变量成立，那么搜索之后它们仍然成立。因此 `find_node()` 和 `contains()` 与我们在第 14 章中编写的相同：

```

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
如果 n.right 是 EMPTY_TREE：
    返回 n
n = n.right
def contains(tree, value):
    return find_node(tree, value).value == value
```

插入操作

插入操作的大部分逻辑与通用搜索树相同：我们沿树向下搜索，找到必须插入新值的节点。我们找到一个最多只有一个子树的节点——因为否则我们可以继续沿其中一个子树向下搜索——然后在该位置创建一个带有空子树的新节点。由于我们处理的是红黑搜索树而非简单搜索树，因此必须为新节点赋予颜色，并确保插入后满足不变量。我们将其着色为红色，因为它隐式地拥有两个黑色子树，并且它替换了一个黑色的空树。由于它是红色的，其子树的黑色深度与被替换的树相同，因此黑色不变量得以满足。然而，它的父节点可能也是红色的，因此我们需要修复红色不变量：

```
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

```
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

```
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

```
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

# 将一棵树链接为另一棵树的第一个子节点
assert x.rank == y.rank
if x.value < y.value:
return BT(x.value, x.rank + 1, children = sib(y, x.children))
else:
return BT(y.value, y.rank + 1, children = sib(x, y.children))
```

我们必须将根值较大的树添加到根值较小的树上，以满足堆的性质，因此在链接树之前，我们先比较它们的值。在这个函数中，我们为原本会修改的树创建了新节点。我们并非必须这样做，也可以直接更新属性，但为了获得持久化数据结构，我会全程采用这种方式。
在这里，当我们把一棵树链接到另一棵树下时，我们只能访问某个节点的第一个子节点。稍后，我们希望树的列表能按秩排序。实际上，我们希望它们按递增顺序排序，但我们也希望能在常数时间内完成链接；而当我们链接时，新添加的子节点的秩会比之前的第一个子节点大 1（因为它的秩与我们要修改的树在修改前的秩相同）。因此，我们的做法是让子节点按秩递减排序，这样就能在常数时间内完成链接；当我们需要它们按秩递增排序时，再将其反转。需要反转的操作代价较高，但反转操作不会改变渐近运行时间。

如果你将秩为 *r* 的树视为二进制数，其中第 *r* 位为 1，其余位为 0，那么以这种方式链接两棵秩为 *r–*1 的树，就相当于将这两个位相加，产生一个在第 *r* 位为 1 的数。二进制加法与十进制加法类似，因此将这两个数相加时，第 0 到 *r–*2 位相加结果均为 0，然后在第 *r–*1 位相加得到 1 + 1。这在二进制中会得到一个 0 以及一个需要进位到第 *r* 位的进位位。对于这两个数，该进位位为 0，因此我们将进位位放在第 *r* 位。最终结果是一个第 *r* 位为 1、其余位均为 0 的数，这与将二项树视为二进制数中 1 位的思路一致。

我们不能直接使用二项树来实现堆，因为只有当 *n* 是 2 的幂时，它们才能恰好容纳 *n* 个值。然而，正如我们可以用二进制表示任何数一样，我们也可以将 *n* 个值分布到一个包含 *k* 棵二项树的列表中，这些树分别为 *t*[1], *t*[2], … , *t*[*k*]，且它们具有不同的秩 *r*[1], *r*[2], … , *r*[*k*]，这样每个秩对应的位就与 ![$$ n:n={\sum}_{i=1}^k{2}^{ri} $$](img/511167_1_En_17_Chapter_TeX_IEq16.png) 的二进制表示相匹配；参见图 17-3。

![../images/511167_1_En_17_Chapter/511167_1_En_17_Fig3_HTML.png](img/511167_1_En_17_Fig3_HTML.png)

图 17-3
包含零到五个值的二项树列表

我们将堆表示为按秩排序的二项树列表（所有树的秩均不同）。由于二项树与数的二进制表示之间存在关联，显然我们可以将 *n* 个元素放入列表中的这些树里，使得列表的长度为 *O*(log *n*)——表示数 *n* 只需要 [log[2] *n*] 个位。

如果所有操作的时间复杂度都与树列表的长度成线性关系，那么这些操作的运行时间就是 *O*(log *n*)，其中 *n* 是堆中元素的数量。检查堆是否为空非常简单——只需检查列表是否为空——因此我们将其留到后面，在将列表封装到 `Heap` 类中时再处理。在其他操作中，向堆中添加新值是最简单的。我们将实现一个更通用的函数，用于将一棵树插入堆中。这个函数稍后会很有用，而插入一个值只需要将其放入一棵秩为 0 的树中，然后再插入这棵树即可。

要理解如何设计这个函数，你必须再次牢记二进制数。如果我们插入一棵秩为 *r* 的树，就相当于在列表所表示的数中的第 *r* 位添加一个 1。如果该位为 0，我们可以直接插入这棵树，操作完成。如果该位为 1，则必须将其置为 0，然后进位。对于树来说，进位意味着链接两棵树，并继续处理一棵秩为 *r* + 1 的树。

我们编写的函数不会处理将任意树插入堆的情况。插入的树的秩必须小于或等于列表中最小树的秩。对于向堆中插入新值来说，这永远不会成为问题，因为我们从秩为 0 的树开始，而秩不可能比这更小。稍后当我们使用该函数合并更大的堆时，我们会发现这个性质同样成立。这个要求只是为了简化函数的编写；如果你愿意，也可以扩展该函数，跳过那些秩更小的树。但我们不需要处理这种情况，所以就不费心了。这意味着我们可以从列表头部开始，检查要插入的树是否具有更小的秩；如果是，则直接返回该树和列表。否则，我们将该树与列表中的第一棵树链接，然后继续在列表的剩余部分进行插入：

```
def insert_tree(t, trees):

# trees 必须按非递减顺序排序。

# t 的秩不能大于 trees 的秩。
if trees is None: return t
if t.rank < trees.rank:
return sib(t, trees)
else:
return insert_tree(link(t, trees), trees.sibling)
```

显然，该函数的时间复杂度与列表大小成线性关系，因此为 *O*(log *n*)。这样，我们就能在对数时间内插入元素。

从注释中可以看出，这个函数要求 `trees` 按递增秩排序，因此你不能直接将其用于树的子节点——不过，无论如何，你也不能在不违反二项树不变量的情况下，向一棵二项树的子节点中添加单棵树。它已经拥有了允许的子节点数量。我们只在拥有已排序树列表时使用 `insert_tree()`，而不会用它向其他树添加子节点。我们只使用 `link()` 来完成后者。

我们也可以在 *O*(log *n*) 时间内获取最小元素。具体做法是遍历二项树列表。所有二项树都满足堆性质，因此每棵树中的最小值都在根节点；所以，所有树中根节点的最小值就是堆中的最小值：

```
def get_smallest(trees):

# trees 必须非空
x = trees
y = trees.sibling
while y is not None:
if y.value < x.value:
x = y
y = y.sibling
return x
def get_min(trees):
return get_smallest(trees).value
```

这个复杂度比左偏堆要差，*O*(log *n*) 对比 *O*(1)，但我们稍后会在 `Heap` 类中缓存最小值，从而获得常数时间的操作。

这次我们没有使用 `merge()` 进行插入，而是使用了 `insert_tree()`，但在删除操作和线性时间构建堆时，我们仍然需要 `merge()` 函数。

我们按如下方式实现 `merge()`：

```
def merge(x, y):

# x 和 y 必须按非递减秩排序。
if x is None: return y
if y is None: return x
if x.rank < y.rank:
return sib(x, merge(x.sibling, y))
if x.rank > y.rank:
return sib(y, merge(x, y.sibling))
else: # x.rank == y.rank:
return insert_tree(link(x, y), merge(x.sibling, y.sibling))
```

这是一个直接的合并函数，当两个节点的秩不同时，我们将秩较小的节点放在秩较大的节点前面。然而，当秩相同时，我们需要多做一点工作。此时，我们将两个节点链接起来，创建一个秩比两者都大 1 的新节点；然后合并剩余的列表，并将这个新节点插入其中。为什么这样可行，以及当我们嵌套调用 `merge()` 和 `insert_tree()` 时运行时间是多少，这并不简单，但此时思考二进制数会有所帮助。合并两个树列表也对应于二进制数的操作；在这种情况下，我们是在对它们进行加法运算。当你将两个二进制数相加时，你从最低有效位开始，然后逐位相加，直到最高有效位。当你看到 0 + 0 时，得到 0 位；当你看到 0 + 1 或 1 + 0 时，得到 1 位；当你看到 1 + 1 时，得到 0 位，但需要向下一位置进位。这与你学习二进制加法的方式完全相同，只不过在二进制中只有 0 和 1。

当我们合并树时，我们只显式地表示我们概念上相加的数字中的 1 位位置，但做法是相同的。我们从最低秩开始向上扫描。当我们有两棵树，其中一棵的秩小于另一棵时，我们是在加一个 0 和一个 1（我们看不到 0+0 的位置，因为我们没有表示它们）。对于这些 0+1 和 1+0 的情况，我们有一个 1 位，即秩较小的那棵树，然后我们继续前进。当我们看到两棵秩相同的树时，我们遇到了 1 + 1 的加法。我们概念上在当前秩位置放一个 0，即不在列表中放置任何树，然后创建一个新树作为进位位。它的秩比当前大 1，类似于进位在加法中向上移动一位的方式。

按照你学习加法的方式，你可能会在加下一位数字的同时立即处理进位，但我们不必这样做。我们可以按任意顺序相加，所以你可以先处理完剩余的加法，然后在最后应用额外的进位。我们这里采用的就是后一种方法。这简化了函数，因为我们不需要在合并过程中跟踪一个“进位树”，只要我们在合并完成后插入进位树，就能得到相同的结果。

这会影响运行时间吗？如果你在数字中移动并视需要处理进位位，你显然只花费与数字位数成正比的时间。使用我们的函数，我们首先计算剩余列表的合并，这可能需要 *O*(log *n*) 时间，然后我们再进行一次 `insert_tree()` 调用，这也可能需要 *O*(log *n*) 时间。如果我们多次嵌套这些调用，最终会不会得到像 *O*(log *n* × log *n*) 这样的时间？

随身携带进位树会更高效，这样你就不需要事后修改合并的结果，但这样做需要更多的簿记工作。如果渐进运行时间更差，我们会这样做，但事实并非如此。要理解这一点，请考虑进位位能传播多远。只要单位加法结果大于 1，我们就必须进位。当我们插入进位位时，我们向合并结果添加了一个位，并且只要合并结果中还有一个 1 位，我们就会继续进位。但是，如果列表中有另一个位置我们引入了一个“进位树”，那么该位置就没有树；它是一个 0 位。进位位无法传播到超过下一个进位开始的位置。我们通过 `insert_tree()` 更新的列表部分不会重叠，因此这个 `merge()` 最坏情况下花费在更新列表上的时间，最多是携带进位位情况下的两倍（而且不处理进位位的更简单代码运行更快，所以我们甚至没有花费那么多额外时间）。

这个 `merge()` 实现之所以能在这个时间内运行，是因为我们使用了链表。如果我们使用 Python 的列表，那么更新 `merge()` 的结果将不会与我们在 `insert_tree()` 调用中修改的前缀成正比。如果我们必须复制 Python 列表的后缀，运行时间会更差，并且使用 Python 列表的实现会更复杂。你仍然可以用类似的方式处理进位位，首先确定需要进位的位置，然后在块内处理不带进位位的加法，但这会更复杂。

要删除最小元素，我们找到包含该元素的树并将其从列表中移除。当然，这移除的不仅仅是该树根节点的元素，所以我们还需要找回其他值。为此，我们将子节点合并到堆树中。一个节点的子节点按秩递减排序，而合并需要它们按秩递增排序，所以我们需要先反转它们。然而，实现起来相对简单：

```
def delete_tree(t, trees):
if trees is None: return None
if trees == t: return trees.sibling
trees.sibling = delete_tree(t, trees.sibling)
return trees
def reverse_trees(x):
res = None
while x:
res = sib(x, res)
x = x.sibling
return res
def delete_min(trees):
t = get_smallest(trees)
trees = delete_tree(t, trees)
return merge(reverse_trees(t.children), trees)
```

在合并之前反转子节点不会比合并操作本身花费更多，因此不会影响渐进运行时间。

以上就是这些操作。我们可以添加元素、获取最小值以及移除最小值（并且我们总能检查列表是否为空）。现在剩下的就是将操作封装到一个类中：

```
class Heap(object):
def __init__(self, seq = ()):
self.trees = None
self.min = None
for x in seq: # 这是 O(n)，见下文
self.add(x)
def is_empty(self):
return self.trees is None
def __bool__(self):
return not self.is_empty()
def get_min(self):
return self.min
def add(self, x):
if self.min is None or x < self.min:
self.min = x
self.trees = insert_tree(BT(x), self.trees)
def delete_min(self):
t = get_smallest(self.trees)
min_val = t.value
self.trees = delete_tree(t, self.trees)
self.trees = merge(reverse_trees(t.children), self.trees)
```

# 缓存新的最小值
if not self.is_empty():
    t = get_smallest(self.trees)
    self.min = t.value
    return min_val
```

这里唯一的新内容是，我们显式地将堆中的最小值存储起来，以实现常数时间的 `get_min()`。当我们从一组值构建堆时，需要在构造函数中获取它；当我们添加元素时，可能需要更新它；当我们删除最小值时，需要用下一个最小值替换它。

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

我们实现左偏堆的方式，得到了一种持久化数据结构——除非我们将其包装在 `Heap` 类中。然而，这很容易修改，以使该类上的操作也具有持久性。我们实现二项堆时使用了会改变堆的操作，但你可以将其转变为持久化数据结构作为练习。我们将要看到的下一个堆实现——*二叉堆*^(³⁷)——由于我们以连续内存列表的方式表示结构，因此不容易实现持久化。我们不会得到对数时间的 `merge()` 操作，但会得到 *O*(1) 的 `get_min()` 和 `is_empty()`，以及 *O*(log *n*) 的 `add()` 和 `delete_min()`。尽管没有 `merge()` 操作，我们仍然能够从 *n* 个元素在 *O*(*n*) 时间内构建一个堆。我们需要实现的操作比我们已经见过的堆要简单得多。类似于快速排序通常比其他 *O*(*n* log *n*) 排序算法更快，因为它使用的操作更简单，这个堆通常也比那些具有更复杂操作的堆更快。如果你不需要持久化数据结构或二项堆的常数时间插入，那么这个堆应该是你的首选；它简单且快速。

我们仍然将堆视为一棵树，再次是一棵二叉树，具有堆性质，因此每个节点的值都小于或等于其所有子节点的值。这次我们将尽可能保持树的平衡。这意味着我们逐层填充树，或者如果你愿意，逐代填充，也就是说，在添加深度为 *k*–1 的所有可能节点之前，你不会添加深度为 *k* 的节点。在根节点同时拥有左子节点和右子节点之前，你不能添加根节点的孙节点。在添加完所有孙节点之前，你不能添加曾孙节点，依此类推；参见图 17-4。我们不会显式地将堆表示为树，只是在概念上这样认为。我们可以将值按广度优先顺序排列在一个列表中。你总是可以对一棵树这样做，但对于像这样平衡的树，我们还可以使用索引算术来确定节点的子节点和父节点的位置。索引为 *j* 的子节点的父节点位于 (*j* – 1)//2，其中除法是整数除法。索引为 *i* 的节点的左子节点位于 2*i* + 1，右子节点位于 2*i* + 2：

```
def parent(j):
    return (j - 1) // 2
def left(i):
    return 2 * i + 1
def right(i):
    return 2 * i + 2
```

![../images/511167_1_En_17_Chapter/511167_1_En_17_Fig4_HTML.png](img/511167_1_En_17_Fig4_HTML.png)

图 17-4
二叉堆及其列表表示

不需要用类来表示节点；这三个函数和一个列表包含了我们本应放在 `Node` 类中的所有信息。如果我们将值放在一个 `list` 中，我们可以在常数时间内从列表末尾添加和删除值，因此我们将利用这一点。当我们添加一个值时，我们将其追加到列表末尾。当我们删除一个值时，我们将最小元素（列表第一个索引处的元素）与列表末尾的元素交换，然后弹出最后一个值。你可以确信这会在列表中保留正确的值，但当然，这些操作很可能会破坏堆性质，因此我们需要恢复它。

考虑插入操作；参见图 17-5。我们将要添加的值追加到列表末尾，在树表示中，这意味着我们将其添加到最底层的右侧，或者如果最底层已满，则作为下一层的第一个节点。无论哪种情况，我们现在可能有一个节点的值小于其父节点。如果发生这种情况，我们交换该节点及其父节点中的值。这样不会破坏父节点另一个子节点的堆不变性，因为那里的所有元素都小于父节点，因此也小于我们放在那里的新值。

现在新值在树中高了一层，在那里它仍然可能小于其父节点。在我们插入新值之前，新值子树下的所有值都小于父节点，因此它们仍然如此。因此，我们可以将新值与其父节点交换，而不会违反该子树中的堆性质。父节点另一个子节点中的所有值都小于父节点，因此将新值（小于父节点）向上交换也不会违反那里的性质。我们可以继续这样做，在新值所在位置之外的所有地方保持堆性质，直到我们到达根节点或找到一个比该值更小的父节点。当我们做到这一点时，我们就恢复了堆性质。此操作的时间显然受树的高度限制，对于一棵完美平衡的二叉树，高度为 *O*(log *n*)。

我们可以用以下两种方法实现添加（其中 `self.nodes` 是保存值的列表）：

```
def fix_up(self, j):
    n = self.nodes  # 为了简写
    while j > 0:
        i = parent(j)
        if n[j] >= n[i]:
```

# 我们满足堆的性质
```

```

# 属性，因此完成
break

# 交换值
n[i], n[j] = n[j], n[i]
j = i # 从父节点继续
def add(self, x):
self.nodes.append(x)
self.fix_up(len(self.nodes) - 1)
```

![../images/511167_1_En_17_Chapter/511167_1_En_17_Fig5_HTML.png](img/511167_1_En_17_Fig5_HTML.png)

图 17-5
向二叉堆添加元素

`fix_up()` 函数
在文献中常被称为 *swim*，但我认为 `fix_up()` 更能
说明其功能。

对于删除
最小值，我们首先将根节点与列表中最右侧的值交换，
然后弹出最小值；见图 17-6。现在，我们有一个
可能比其子节点都大的根节点。如果我们取其最小的子节点
并与之交换，那么另一个子节点的堆性质得以保持——
降低其父节点的值不会改变该子树中所有值都更小的事实。
我们可能仍然会违反所处新子树的堆性质，但只需
继续执行相同的过程。我们一直持续，直到找到一个
我们比两个子节点都大的位置，或者到达底层。
此时，我们就恢复了堆性质。同样，
运行时间受树高的限制，因此为 *O*(log *n*)。渐近地，这两个
操作耗时相同，但当你向下移动一个值时，需要
将其与两个子节点进行比较，而向上移动时，只需
将该值与父节点比较，因此插入实际上
比删除快一倍。

![../images/511167_1_En_17_Chapter/511167_1_En_17_Fig6_HTML.png](img/511167_1_En_17_Fig6_HTML.png)

图 17-6
在二叉堆中删除元素

我们可以像这样实现删除最小元素：

```
def fix_down(self, i):
n = self.nodes # 简写符号
while i = len(self.nodes):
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

# 我们满足堆的性质

# 属性，因此完成
break

# 交换值
n[i], n[j] = n[j], n[i]
j = i # 从父节点继续
def add(self, x):
self.nodes.append(x)
self.fix_up(len(self.nodes) - 1)
def fix_down(self, i):
n = self.nodes # 简写符号
while i = len(self.nodes):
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
但你自然也可以将每个子堆中的最大元素放在根节点，并改用 `delete_max()`
操作。
如果你有一个值列表并想对其进行排序，你可以
首先从中构建一个堆，这仅涉及重新排列值。
然后你迭代地删除最大值，这包括
将其放在列表的末尾。不要 `pop()` 最后一个
元素，只需保留一个索引来指示当前节点
末尾的位置。当你不断移除元素时，它们会按排序顺序
添加到列表的末尾。当你移除最后一个元素时，
你的列表就排序完成了。这提供了一种堆排序，它使用的空间
不超过输入本身。使用归并排序时，你会使用额外的内存，
而使用快速排序时，你只能得到预期的 *O*(*n* log
*n*) 运行时间，
但使用这种方法，你只需 *O*(1) 额外空间和
最坏情况 *O*(*n* log *n*) 时间。
实现这个排序算法。
二叉堆上的操作与作为搜索树实现的堆具有相同的
均摊复杂度，不同之处在于我们可以
在线性时间内从序列构建堆，而搜索树需要
*O*(*n* log *n*)，因此使用二叉堆合并堆
会比使用搜索树更快。然而，即使我们不需要这一点，
堆在实践中也更快——我们无需在修改树后
花费时间恢复平衡。

添加键和值
我们将优先队列用于堆排序之外的更多用途，在大多数
应用中，我们需要向队列添加额外的值。在这种情况下，
我们迄今为止称为值的实际上是每个*值*关联的*优先级*。
当我们想要最小元素时，我们想要的是与最小优先级关联的值。
我们将值放入队列，以便按优先级顺序取出它们，
但实际的优先级通常不那么重要。

当我们将值与优先级关联时，在某些情况下，我们还需要
根据值来操作优先队列。接下来，我将区分
我们可能放入堆中的值、用于引用它们的键，以及
决定堆顶部元素的优先级。键在优先队列中必须是唯一的，
因为我们将使用它们来索引队列。在插入数据时，我们会用到
所有这三者。我们使用键从堆中访问数据。
这与映射（在 Python 中实现为字典，我们在第 14 章末尾看到了如何构建自己的映射）没有区别。
然而，我们向堆添加了操作，允许我们使用键来操作堆。
我们将添加一个基于键删除数据的操作——当我们
在优先队列中安排了某个事件等，但不再需要它时，可能会执行此操作。
我们将添加另一个操作来更改键的优先级，使其
更接近或远离堆的顶部，该操作在许多算法中使用。
更新后的堆接口如下：

```
class Heap(object):
def __init__(self, seq):
```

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

# 删除优先级最小的值并

# 返回该值
def delete_key(self, key):

# 从堆中移除键、值、优先级

# 三元组
def updated_priority(self, key, priority):

# 更改键所对应的值的优先级
```

我将展示如何使用**二叉堆**完整实现这个新接口，解释如何用**左偏堆**和**二项堆**执行这些操作，并将实现留作练习。我将完全留作练习，让你修改**搜索树**以支持这些新操作。

## 二叉堆

为了在堆中跳转，我们需要之前实现的这些函数。由于我们添加了新操作，它们没有改变：

```
def parent(j):
return (j - 1) // 2
def left(i):
return 2 * i + 1
def right(i):
return 2 * i + 2
```

为了在堆中组合键、值和优先级，我将创建一个 `Node` 类。使用元组或为这三部分数据分别使用列表同样简单，但使用类可以更明确地表示数据是如何关联的：

```
class Node(object):
def __init__(self, key, value, priority):
self.key = key
self.value = value
self.priority = priority
```

在堆的构造函数中，我们添加一个字典，以便在键和节点之间建立映射。对于在数组中对节点执行的操作，使用数组索引比使用节点引用更方便，因此我们将索引存储在表中。如果输入是一个序列，我们遍历它，创建节点，将它们追加到底层列表中，并将键指向索引。之后构建堆的方式与之前相同：

```
class HeapMap(object):
def __init__(self, seq = ()):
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

```
def is_empty(self):
return len(self.nodes) == 0
def get_min(self):
return self.nodes[0].value
```

在插入或删除后恢复堆属性依赖于 `fix_up()` 和 `fix_down()`。唯一的变化是，我们需要查看节点的优先级而不是节点本身，并且在交换两个节点时需要更新从键到索引的映射：

```
def swap(self, i, j):
ni, nj = self.nodes[i], self.nodes[j]
self.key_map[ni.key] = j
self.key_map[nj.key] = i
self.nodes[i], self.nodes[j] = nj, ni
def fix_up(self, j):
while j > 0:
i = parent(j)
if self.nodes[j].priority >= \
self.nodes[i].priority:

# 我们满足堆

# 属性，因此完成
break

# 翻转值
self.swap(i, j)
j = i # 从父节点继续
def fix_down(self, i):
while i = len(self.nodes):
break # 我们没有子节点，因此完成
if k >= len(self.nodes):

# 我们有左子节点但没有右子节点
if self.nodes[i].priority > \
self.nodes[j].priority:
self.swap(i, j)
break # 完成
if self.nodes[i].priority <= self.nodes[j].priority \
and self.nodes[i].priority <= self.nodes[k].priority:

# 子节点更大，因此我们完成
break

# 与最小的子节点交换
if self.nodes[j].priority < self.nodes[k].priority:
self.swap(i, j)
i = j
else:
self.swap(i, k)
i = k
```

当添加数据时，我们必须将其包装成一个节点，并更新从键到索引的映射，但除此之外，添加操作与之前相同：

```
def add(self, key, value, priority):
n = len(self.nodes)
node = Node(key, value, priority)
self.key_map[key] = n
self.nodes.append(node)
self.fix_up(n)
```

更新优先级可以直接使用这两个修复方法。当我们更改节点的优先级时，根据优先级的变化方向进行上浮或下沉修复：

```
def fix(self, i, previous_priority, new_priority):
if previous_priority  new_priority:

# 我们替换成了更小的值，

# 因此我们必须向上修复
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

```
def delete_index(self, i):
del self.key_map[self.nodes[i].key]
old_priority = self.nodes[i].priority
new_priority = self.nodes[-1].priority
self.swap(i, -1)
self.nodes.pop()
self.fix(i, old_priority, new_priority)
```

接口中的两个删除操作都是基于这个更通用的方法实现的：

```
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

```
def rank(node):
if node is None:
return 0
else:
return node.rank
class Node(object):
parent = WeakRefProperty()
def __init__(self, key, value, priority,
left = None, right = None):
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

```
def make_node(self, key, value, priority,
left = None, right = None):
node = Node(key, value, priority, left, right)
self.key_map[key] = node
return node
```

你仍然需要记得在删除根节点时从表中删除一个键，但你可以在那里显式地处理它。对堆的这些更改不会影响操作的运行时间。有一个常数时间的表查找（假设你使用 Python 的 `dict` 类，它实现为哈希表），并且所有操作都一样。

在你更新了整个堆之后，剩下的任务是删除和更新优先级。如果我们能高效地删除，我们也能高效地更新优先级——我们删除现有值并插入一个新值：

```
def updated_priority(self, key, priority):
value = self.key_map[key].value
self.delete_key(key)
self.add(key, value, priority)
```

这就是我们将在这里做的。如果我们像对二叉堆那样尝试向上和向下修复值，我们将无法控制运行时间。左偏堆在右侧较短，但在其他路径上可能任意长，因此用这种方法我们能保证的最好结果是 *O*(*n*) 操作。然而，我们可以在对数时间内删除。如果有一个我们想要删除的节点，我们可以移除它，并用其两个子节点合并的结果来替换它。堆属性将得以维持，因为合并后的树的根小于其新的父节点，但右路径上的不变量可能被违反，必须修复。我们不知道合并后的树是缩小还是增长；它可能根据合并结果朝任一方向发展，因此在修复堆时我们需要考虑许多情况。我们可以通过不立即放入合并后的树，而是先修复它，来避免大部分情况。考虑图 17-7，其中灰色节点代表我们要删除的节点。我们将剪掉整个子树，将其兄弟节点作为父节点的左子树，并将子树 *a* 和 *b* 放在一边供以后使用。我们将从这里开始修复整个左偏不变量，完成后，我们将结果与 *a* 和 *b* 的合并结果合并。此时所有三个堆都将满足左偏堆不变量，因此我们可以在 *O*(log *n*) 时间内合并它们。如果我们能在 *O*(log *n*) 时间内修复树，那么我们就可以在对数时间内删除任意节点。由于我们将被删除节点的兄弟节点移到了左侧，如有必要，我们可以假设在向上移动时，修改后的堆始终是右子节点，

应用图 17-8 中的规则。在该图中，以及图 17-7 中，箭头指向我们必须处理的节点。我们已经修改过的树始终是该节点的右子节点。在第一行中，左侧树的秩大于右侧树的秩（我们指向的树的秩是树 *b* 的秩加一），我们无需再修复。这里我们最终没有将修改后的树放在右侧，但我们也不会继续处理。在下一行中，我们违反了左偏属性，必须交换指向的树与其兄弟节点。然后该树位于下一个要处理的节点的右侧。在最后一行中，我们已经处于右侧树中。我们不必交换树，因为这里我们已经满足了左偏堆属性，但我们必须继续处理，因为我们可能在树中更高的位置违反了它。

![../images/511167_1_En_17_Chapter/511167_1_En_17_Fig7_HTML.png](img/511167_1_En_17_Fig7_HTML.png)

图 17-7
在左偏堆中剪出一个子树

我们需要一个限制，关于我们在堆中向上移动时将要处理多远。堆不是平衡的，因此我们不能简单地依赖它来给我们一个对数算法。然而，当我们停止修复堆时，是因为我们已经恢复了左偏不变量。这意味着修复后的堆的最右侧路径不能长于 *O*(log *n*)。正如你将注意到的，图中所有我们处理过的节点都必须位于该路径上。如果我们接触的所有节点都位于一条不长于 *O*(log *n*) 的路径上，那么我们所做的工作不可能超过对数级别。因此，我们得出结论，我们可以在 *O*(log *n*) 时间内删除（因此也可以更新节点的优先级）。
**练习：** 实现删除算法。记得在删除时更新键表，并在完成堆修复后将已删除节点的子节点合并回堆。
如果你采用左偏堆的惰性实现，即允许堆中存在死节点，并在 `delete_min()` 中合并时处理它们，那么你可以更轻松地删除。只需将节点标记为死节点即可。你可以在常数时间内完成此操作，但稍后必须为此付出代价。当你合并时，你现在需要处理死节点。之前你不需要这样做，因为我们在进行（急切）合并*之前*收集要合并的堆时就已经清除了它们。如果你现在合并，你需要在遇到死堆时修复它们，并在修复后继续合并。在合并中，你为每次已完成的删除支付 *O*(log *n*) 的代价，因此你支付相同的代价——但实现要简单得多。

二项堆
**练习：** 使用键、值和优先级更新现有实现。所有操作的复杂度保持不变，因为添加数据不会改变数据结构的拓扑结构，因此也不会改变任何操作。
在左偏堆中更改优先级是有问题的，但可以通过删除和插入来解决。对于二项树，我们需要一种不同的方法。在这里，降低节点的优先级变得容易，而删除的最简单实现是通过降低优先级。对于提高优先级，我们将删除然后重新插入，就像我们对左偏堆所做的那样。
如果不经过降低优先级操作，删除特定节点并不简单。二项树只能有节点数为 2 的幂，

因此我们必须完全分裂一棵树并重建它，才能移除树中间的某个节点。然而，如果我们可以将节点的优先级更改为负无穷大，那么我们可以使用 `delete_min()` 来摆脱它，而且我们知道这可以在 *O*(log *n*) 时间内完成：

```
def delete_key(self, key):
self.update_priority(key, float("-Inf"))
self.delete_min()
```

![../images/511167_1_En_17_Chapter/511167_1_En_17_Fig8_HTML.png](img/511167_1_En_17_Fig8_HTML.png)

图 17-8
剪切后修复左偏属性

这里我使用了 `float("-Inf")` 来表示负无穷大。
这适用于数字，但不适用于其他数据类型。如果你想要一个通用的解决方案，你可以实现一个比所有其他类都小的类，就像我们在第 14 章中对搜索树所做的那样。
如果我们能在对数时间内更新优先级，那么我们也能在对数时间内进行删除。降低优先级类似于我们对二叉堆所做的：更改节点中的优先级并向上修复。当你“向上修复”时，你应该交换节点的属性，而不是节点本身。如果你尝试交换节点，你需要更新子节点列表，这需要对数时间。如果你有一个从节点到其父节点的指针，并且你交换节点中的值，你可以在常数时间内交换它们。
**练习：** 为二项堆实现 `fix_up()`。对于 `fix_up()`，你需要一个父指针。
关于 `fix_up()` 的复杂度，请注意，每次你移动到节点的父节点时，你都会发现自己处于一个节点数翻倍的树中。因此，每向上一步，元素数量就翻倍，如果你从一个节点开始，在你达到 *n* 个节点之前，你最多只能翻倍 *O*(log *n*) 次。这意味着从叶子到根的任何路径最多有 *O*(log *n*) 个节点，因此，我们可以在对数时间内运行 `fix_up()`。
要提高优先级，我们可以使用类似于二叉堆中的 `fix_down()`。显然，与 `fix_up()` 一样，我们也知道从根到叶子的路径最多为 *O*(log *n*) 长。每次我们从父节点移动到子节点时，我们考虑的子树的节点数至少减半。但是我们需要在每个节点中搜索多达 *O*(log *n*) 个子节点以找到最小值，以便你可以与之交换。这需要时间 *O*((log *n*)⋅(log *n*))（我们通常写作 *O*(log²*n*)）。不过，我们不必通过这种方式提高优先级；我们总是可以先通过键删除，然后用新优先级插入来更改优先级。我们已经可以在 *O*(log *n*) 时间内删除（通过将优先级降低到 –∞ 然后 `delete_min()`），并且我们知道可以在 *O*(log *n*) 时间内插入，因此我们可以用这种方法来提高优先级。

搜索树
如果你完成以下练习，你将使搜索树适应新的优先队列接口。
**练习：** 向搜索树添加键和值，并实现使用它们与你已有的堆操作所需的簿记工作。
**练习：** 当删除任意节点时，请记住，你在搜索树中删除是基于节点中我们排序的值，即优先级，而不是键。仅仅使用搜索树的 `delete()` 是行不通的。但是，如果映射为你提供了键对应的节点，你可以像搜索到它一样删除该节点。如果你在节点和最右侧节点之间交换值，你还必须更新键映射。如果你交换节点本身，最右侧节点的键映射仍然有效；该节点只是位于树中的另一个位置。不过，你仍然需要从映射中删除原始键。为搜索树堆实现 `delete_key()`。
**练习：** 在搜索树中，最简单的方法是为 `update_priority()` 执行删除和重新插入（因为将节点移动到树中完全不同的部分很困难）。删除时，请记住键不是优先级，搜索树删除操作需要节点中的优先级。实现 `update_priority()`。

比较
掌握了四种堆实现后，我们可以比较它们的理论性能。最佳选择总是取决于给定的应用，理论性能将有助于指导你做出最佳选择。尽管如此，渐近复杂度隐藏了每个操作的确切成本，因此你还应该记住，理论上具有相同性能的操作在实践中可能有很大差异。

搜索树

假设搜索树是平衡的，我们得到以下复杂度：

*   `build_heap()`：
    *O*(*n* log *n*)，通过将元素逐个插入搜索树来构建堆。

*   `merge()`：
    *O*(*n* log *n*)，通过将一个堆中的元素逐个添加到另一个堆中。如果一个堆中的所有元素都小于另一个堆中的所有元素，则可以更快地合并搜索树，但这里并非如此。

*   `add()`：
    *O*(log *n*)，使用搜索树插入。

*   `get_min()`：
    *O*(log *n*)，如果我们搜索最左边的元素；*O*(1)，如果我们缓存最小元素。

*   `delete_min()`：
    *O*(log *n*)，通过找到最左边的节点并删除它。

*   `delete_key()`：
    *O*(log *n*)，使用搜索树删除。

*   `update_priority()`：
    *O*(log *n*)，通过删除元素然后再次插入。

左偏堆

对于关键操作，即添加、获取和删除最小值，左偏堆与搜索树具有相同的复杂度，因此如果你不需要从现有元素集高效地构建堆或合并堆，那么这种数据结构没有太多好处。然而，如果你需要合并，它是一个简单的数据结构，具有合理的性能：

*   `build_heap()`：
    *O*(*n*)，通过按递增顺序合并子堆。

*   `merge()`：
    *O*(log *n*)，通过沿右路径合并。

*   `add()`：
    *O*(log *n*)，通过合并。

*   `get_min()`：
    *O*(1)，因为最小元素位于堆的根。

*   `delete_min()`：
    *O*(log *n*)，通过合并。

*   `delete_key()`：
    *O*(log *n*)，通过删除一棵树，修复左偏属性，然后插入我们删除的树的子节点。

*   `update_priority()`：
    *O*(log *n*)，通过 `delete_key()`。

如果你不需要 `delete_key()` 和 `update_priority()`，直接的实现会给你一个持久化数据结构。

二项堆

二项堆改进了 `add()` 的渐近复杂度（均摊），因此如果你需要大量添加操作，它是比其他两种更好的选择。在实践中，它通常也比左偏堆更快，尽管它看起来是一个更复杂的数据结构，操作也更昂贵。它们只是在描述时显得复杂；一旦实现，它们就很快了。如果你将堆实现为惰性数据结构，你还可以获得常数时间的合并：

*   `build_heap()`：
    *O*(*n*)，要么利用常数时间插入将元素逐个插入堆，要么按递增顺序合并子堆。

*   `merge()`：
    *O*(log *n*)，通过（急切）合并（类似于二进制加法）；或者在惰性实现中为均摊 *O*(1)。

*   `add()`：
    均摊 *O*(1)，只要你不交错插入和删除。如果你使用惰性实现，即使交错插入和删除，也能获得均摊常数时间。

*   `get_min()`：
    *O*(log *n*)，如果我们搜索堆树的根；*O*(1)，如果我们缓存最小元素。

*   `delete_min()`：
    *O*(log *n*)，通过合并子节点。

*   `delete_key()`：
    *O*(log *n*)，如果你将优先级降低到负无穷大，然后使用 `delete_min()`。

*   `update_priority()`：
    *O*(log *n*)，其中你要么在降低优先级时使用 `fix_up()`，要么使用 `delete_key()` 后跟 `add()`。

与我们考虑的其他三种堆相比，二项堆改进了理论性能，但实践中的相对性能将取决于你的应用和你的堆实现。
如果你不需要 `delete_key()` 和 `update_priority()`，并且你使用链表而不是可变的 Python 列表，那么自然的实现会给你一个持久化数据结构（在我们介绍该数据结构时留作练习）。

二叉堆

如果你不需要 `build_heap()` 和 `merge()`——它们的使用频率低于其他操作——这个堆与搜索树具有相同的复杂度，但没有与平衡搜索树以保持操作在对数时间内相关的开销。由于堆是自然平衡的，操作在实践中更快：

*   `build_heap()`：
    *O*(*n*)，通过从较小到较大的子堆构建堆。

*   `merge()`：
    *O*(*n*)，如果我们从两个堆中取出所有元素并从中重建一个新堆。

*   `add()`：
    *O*(*n*)，通过将值添加到下一个可用槽位并修复堆属性。

*   `get_min()`：
    *O*(1)，因为最小元素位于顶部。

*   `delete_min()`：
    *O*(log *n*)，通过用底层最右侧的叶子替换最小元素，然后修复堆属性。

*   `delete_key()`：(log *n*)，类似于 `delete_min()`。

*   `update_priority()`：
    *O*(log *n*)，通过更改节点的优先级并使用 `fix_up()` 或 `fix_down()` 修复堆属性。

二叉堆的性质排除了持久化结构，因为我们将值排列在一个列表中，并在其中交换元素。

其他堆
更复杂的堆数据结构改进了理论复杂度。除了 `delete_min()` 操作之外，所有操作都可以获得常数时间。通常是均摊的，但是，例如，*Brodal 队列* 在最坏情况下为你提供常数时间的操作。然而，这种数据结构仅具有理论意义，因为它过于复杂，在实践中无法高效。*严格斐波那契堆* 也提供了除 `delete_min()` 之外所有操作的常数时间，虽然你可以在实践中使用它，但通常认为它比它所基于的 *斐波那契堆* 慢，而斐波那契堆仅提供均摊常数时间的 `update_priority()` 和对数时间的 `delete_min()`。一个能为我们提供所有操作常数时间的堆是不可能的——那将给我们一个线性时间的堆排序——因此，除了 `delete_min()` 之外，能为我们提供所有操作常数时间的堆在理论上是最优的。在实践中，更简单的堆数据结构胜过更复杂的，除非你有非常大的数据集，因为我们在 big-Oh 表示法中忽略的隐藏常数更小。

哈夫曼编码
许多算法依赖于优先队列，尤其是在更高级的搜索技术中，但不幸的是，本书没有足够的篇幅来包含它们。相反，我将向你展示一个简单但有用的数据结构，用于编码字符串，其中我们需要一个堆。
*哈夫曼编码* 是一种用于压缩字符串或最小化网络带宽（通过压缩数据）的方法。其思想是：你有一个字符串，`aabac`，并且你想用尽可能少的比特来表示它。这意味着你应该为字符串中最频繁的字母使用尽可能少的比特，但代价是为不频繁的字母使用更多的比特。为了实现这一点，我们构建一个二叉树，字母位于叶子节点。当我们想要输出一个字母的编码时，我们沿着树向下走，如果向左走则发出一个 0，如果向右走则发出一个 1。我们可以构建一个表，将每个字母映射到比特串/树中的路径以进行编码，当我们读回生成的比特串时，我们可以沿着树向下走，直到到达一个叶子节点，写下在那里找到的字母，然后返回根节点开始解码下一个字母。
在字符串 `aabac` 中，字母 `a` 是最频繁的——它出现了三次——而 `b` 和 `c` 只出现一次。因此，我们应该倾向于用更少的比特来编码 `a`。对于三个字母，我们可以用 2 比特来编码它们（因为我们可以用 2 比特表示最多四个字母），我们可以将 `a` 编码为 `1`，并为 `b` 和 `c` 使用 2 比特，例如，`00` 表示 `c`，`01` 表示 `b`。相应的树如图 17-9 所示。最优编码不是唯一的；你可以翻转比特，在更大的例子中，对于树中更深层的字母可以有不同编码，但它能高效地压缩字符串。对于逐符号编码字符串是最优的，但如果你将较大的字符串作为单个符号压缩，则有更好的方法。

你可以像表示任何二叉树一样表示哈夫曼树，但要在叶子节点中添加一个字母：

```
class HuffmanTree(object):
def __init__(self,
left = None, right = None,
letter = None):
self.left = left
self.right = right
self.letter = letter
```

然后你可以像这样创建图 17-9 中的树：

```
tree = HuffmanTree(
HuffmanTree(
```

```
HuffmanTree(letter = 'c'),
HuffmanTree(letter = 'b')
),
HuffmanTree(letter = 'a')
)
```

![../images/511167_1_En_17_Chapter/511167_1_En_17_Fig9_HTML.png](img/511167_1_En_17_Fig9_HTML.png)

图 17-9
“aabac”的哈夫曼编码

为了编码，我们可以通过树遍历构建一个字母到位串的表

```
def build_table(tree, bits = None, table = None):
```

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
```

并逐字母对字符串进行编码：

```
def encode(tree, string):
table = build_table(tree)
bits = [table[x] for x in string]
return ''.join(bits)
```

要解码一个字符串，需要沿着树向下移动，直到找到叶子节点（包含字母的节点），输出该字母，然后返回根节点：

```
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

正是在构建树的时候，堆（heap）就派上了用场。你可以创建一个初始堆，其中包含每个字母的出现次数，以及包含该字母的叶子节点。出现次数最少的字母将具有最高优先级，但我们要自底向上构建树，所以这正是我们需要的。现在，你反复取出两棵树并将它们合并，赋予新树的优先级是子树中出现次数之和。正是因为我们需要使用计数之和，所以我们将计数和树都作为值存储在堆中（如果 `delete_min()` 同时返回优先级和存储在堆中的值，那么我们可以从那里获取它，但我们实现的堆并非如此）。当你以这种方式构建哈夫曼树时，出现频率较低的字母会位于树的底部，而出现频率较高的字母则更靠近根节点：

```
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

脚注

18. 结论

好了，就是这样。你已经读到了本书的结尾。但我希望你的编程和算法生涯并未就此结束。我们在本书中介绍的技术应该能让你更好地理解计算机如何存储和操作数据，以及你在实现这些操作时所做的不同选择将如何影响所编写程序的性能。我们使用 Python 来实现所探索的算法，但这些技术是通用的。不同编程语言的内置数据结构会有所不同，不同的软件库也会提供不同的算法和数据结构。尽管如此，你现在应该能够理解在不同选择之间进行权衡的利弊。

最常用的算法和数据结构在任何高级编程语言环境中通常都是可用的，因此你很少需要自己实现它们。然而，了解不同选择的优缺点对于有效使用你的编程环境至关重要，而这很可能是你从本书中学到的最重要的一课。当你无法使用编程环境中现成的算法和数据结构时，你现在也具备了根据需求调整它们的能力，并且在必要时，能够实现更适合你需求的替代方案。

Python 是一种非常高级的编程语言，它拥有许多强大的特性，使得使用它进行编程更加高效。在本书中，我只使用了其中少数必要的构造来编写 Python 程序员期望阅读的代码，因此你在这里学到的内容很可能在需要时直接迁移到其他编程语言。话虽如此，不同的编程语言有其惯用的解决问题的方式。如果你学习一门新的编程语言，那么学习这些惯用法是值得的。你不应该简单地将 Python 中的构造照搬到另一种语言中。如果你只是使用从 Python 中学到的语言构造，你可以在其他语言中编写程序，但你将只使用 Python 和其他语言共有的那部分构造，而这并不是最有效的方法。了解你所使用语言的惯用法总是值得的。由于本书主要关注计算和算法思维，我使用了 Python 中最简单的构造来完成工作。尽管如此，如果你想成为一名高效的 Python 程序员，你应该学习该语言中更高级的特性。同样，如果你想成为一名高效的 R 语言、Ruby 语言或任何其他语言的程序员，你应该学习这些语言中解决问题的惯用方式。然而，你需要处理的计算问题将是相同的。

Python 并不是一种特别快的语言，我的意思是，Python 程序可能比用更底层语言编写的类似程序运行得更慢。作为一般经验法则，情况通常如此；用高级语言编写的程序可能比用低级语言编写的程序运行得更慢。这并非总是如此，并且很大程度上取决于你使用的解释器或编译器，但通常情况如此。如果你想完全控制程序的执行方式，以便从计算机中获得极致性能，你将需要使用非常底层的语言进行编程——正如我们所说，接近硬件。然而，这通常不是解决问题的有效方式。用低级语言编写的程序可能运行得更快，但这会以程序员的时间为代价——用高级语言编写程序要快得多。程序员效率和程序效率之间总是存在权衡，而在底层进行优化很少值得付出努力。

偶尔，通过用较低级语言重写程序中的关键热点来进行优化是值得的，但选择正确的算法和正确的数据结构要重要得多。在处理大量数据时，一个慢速算法的低级实现总是会被用高级语言实现的更智能算法所超越。你现在已经具备了评估算法并为你的任务选择最佳算法的技能。这比用低级语言编程的技能重要得多。

下一步该往哪里走
读完本书后，你应该已经熟悉了基础编程和一些更高级的编程技巧；你应该能够构建并推理算法，理解计算机如何表示和操作数据。这些都是编写高效程序和有效分析数据的基石。然而，要最优地使用计算机和 Python，还有更多东西需要学习。

要成为更优秀的程序员或数据科学家，下一步该怎么做，取决于你未来使用 Python 希望达成什么目标。如果你已经对编程产生了兴趣，并想开始开发软件，那么你应该找一些关于 Python 编程的书籍来读。本书只涵盖了教授算法和数据结构所需的 Python 知识。Python 有许多特性可以让你的编程更高效，或旨在让你的软件更具可复用性。至少，你应该进一步学习面向对象编程，了解如何利用类和对象来开发软件，使其能够扩展以解决比最初设计时更多的问题。

如果你的目标是从事高强度的科学计算，那么你需要学习一些数值分析知识，这样才能理解处理浮点数时可能遇到的问题。你还需要熟悉线性代数，可能还有张量。你的下一步几乎肯定是熟悉`numpy`和`scipy`。

如果你更想学习 Python 中的数据科学，那么下一步应该是学习`pandas`包。这是一个用于操作和分析结构化数据的 Python 包，这类数据在数据分析项目中很常见。

如果你想进入机器学习领域，那么`scikit-learn`和`tensorflow`是不错的起点。之后，你可能想学习`keras`包，它是*深度学习神经网络*的一种非常高效的实现，这项技术被用于许多备受瞩目的人工智能项目中。

如果你对进一步学习算法和计算复杂性更感兴趣，那么你应该找一些关于这些主题的教科书。有很多好书涵盖了超出本书范围的主题，但它们通常不是基于 Python 的。大多数通用的算法书籍与语言无关，使用伪代码而非真实的编程语言。

从这里出发有很多方向可走，如果你想了解更多关于计算和 Python 的知识，上面这些就是你可能想探索的一些方向。

本书到此结束，祝你好运。如果你觉得本书有用，我很乐意收到你的反馈。

索引

A

抽象数据结构

抽象

访问属性

add_two 函数

算法效率

摊销复杂度

添加元素

分析

append 操作

银行家方法

廉价操作

数据结构

昂贵操作

单个操作

内存布局

操作

势能方法

Python 的列表

规则

空间

统计属性

分析

猜数字游戏

if 语句

操作

运行时间

最佳情况

数据规模

经验性的

输入数据

输入规模

测量不确定性

绘图

范围

sleep() 函数

理论性的

验证

可变大小数据

最坏情况

数字序列

类型

平均情况复杂度

最佳情况复杂度

最坏情况复杂度

算法

抽象层次

检查

组合

比较

基于比较的

复杂度

计算问题

密码协议

设计

抽象

断言

比特

城市

计算问题

计算

数据

距离

for 循环

实现

索引

不变量

列表

循环条件

地图

系统模型

运算符

输出

成对距离

后置条件

前置条件

进展

还原论方法

参见还原论方法

道路

终止函数

while 循环

效率

停机问题

实现

难解的

列表

改变数值进制

最长子序列

最长子串

合并

幂集

埃拉托斯特尼筛法

测量

操作

最优的

P 与 NP 问题

原始操作

问题复杂度

程序员时间

属性

顺序的

稳定/不稳定

任务

技术

终止

Timsort

不可判定

`append()` 方法

`apply()` 函数

算术运算

断言

渐近运行时间

参见大 O 记号

属性

B

贝叶斯统计

大 O 记号

数字相加

算术

加法规则

二分查找

复杂度

函数

内层循环

插入排序

区间

低/高范围

乘法

非零常数

外层循环

二次时间

运行时间

求和

传递性规则

渐近行为

大Θ

二分查找

类别

复杂度类

算法

常数时间

三次时间

指数时间

增长

线性时间

对数时间

线性对数时间

属性

二次时间

函数增长

函数

插入排序

最长子串

合并

操作

阶类

推理

埃拉托斯特尼筛法

对称性

上界

二叉堆

二分查找算法

`bind1st()` 函数

分箱

二项式系数

二项分布

二项堆

数字相加

添加树

平摊分析

二进制加法

二进制数

二项树

构建树

进位树

常数时间

常数时间操作

创建节点

数据结构

删除

`delete_min()`

设计

短暂的

`get_min()`

堆类

实现

插入/删除

`insert_tree()`

*对比* 左倾堆

链接

`merge()`

操作

Python 列表

排序

运行时间

兄弟/子节点属性

排序

值

广度优先树遍历

定义

实现

中序与广度优先

内置可变数据结构

C

`__call__()` 魔术方法

`__call__()` 方法

按引用调用

按值调用

类

类层次结构

类变量

`compare()` 函数

比较排序

冒泡排序

渐近复杂度

鸡尾酒摇匀算法

比较

`for` 循环

形式

内层循环

*对比* 插入排序

不变量

位置

交换

终止

变量

变体

`while` 循环

最坏情况复杂度

插入排序

渐近复杂度

最佳情况

连续区域

`for` 循环

实现

内层循环

不变量保证

迭代

逆序

运行时间

交换

最坏情况

选择排序

`for` 循环

保证

实现

迭代

不稳定

运行时间

策略

交换

复杂度理论

计算思维

提供数据

语言选择

自然科学

问题解决

计算机

缓存

计算

核心

内存层次结构

寄存器

运行时间

具体数据结构

条件独立性

条件概率

常数时间操作

构造函数

`contains()` 函数

`counter()` 函数

D

数据对象

数据结构

解码问题

深度学习神经网络

`def` 函数

默认方法

默认参数

设计算法

分布排序算法

分治法

定义

浮点数

归并排序

快速排序

递归

领域特定语言 (DSL)

双下划线方法

双向链表

添加哑结点

创建链表

哑链接

首/尾

`get_at_index()`

新链接

`__repr__()` 方法

`set_at_index()`

添加引用

`append()`

循环的

常数时间操作

创建哑结点

哑结点指向

`dummy.next.next`

优雅的解决方案

`extend()`

一般情况

`get_at_index()`

`insert_after()`

`insert_sequence_at()`

链表实现

`ListSequence` 类

新链接

`prepend()`

前驱指针

Python 列表

移除

首元素

尾元素

`__repr__()`

`set_at_index()`

特殊情况

动态规划

编辑距离

回溯

实现

记忆化

递归

斐波那契数

线性算法

记忆化

划分

定义

记忆化

递归

递归

动态规划算法

E

发射概率

`enqueue()` 操作

短暂数据结构

错误处理

异常

底层

`evaluate()`

`Exception()` 表达式

异常

*表达式参数

表达式栈与栈机器

调用运算符

CPython

`EmptyStack` 异常

内内层函数

`LOAD_CONST` 操作

`operator` 模块

运算符

Python 特性

RAM 模型

寄存器

逆波兰表示法

`extend` 方法

F

`fib()` 函数

一等对象

先进先出 (FIFO)

浮点数

弗洛伊德-沃舍尔算法

`format()` 方法

前向算法

重新缩放

缩放因子

前向递归

函数式编程

函数 *对比* 函数实例

函数实例

函数参数 *对比* 局部变量

G

垃圾回收

上下文管理器

`__del__()` 方法

双向链表

垃圾回收器

gc 模块

gc.collect()

问题

对象

open() 函数

previous 属性

property 类

Python

引用

添加

循环

计数

previous/next

弱

资源

触发

with 语法

垃圾回收器

生成器

animals()

错误

计数器

定义

for 循环

无限序列

实例

__iter__()

迭代器

链表

列表

修改

修饰符

输出

square_counts

语法

take()

测试

yield

yield from 命令

__getattribute__() 方法

get_node() 函数

全局作用域

全局变量

H

停机问题

__hash__() 方法

哈希字典

哈希函数

哈希表数据结构

分析

冲突

哈希函数

调整大小

堆

二叉堆

添加

平衡

delete_max() 操作

删除

除法

fix_down() 函数

fix_up() 函数

实现

插入

列表表示

merge() 操作

操作

运行时分析

值

定义

树表示

二叉树

复杂度

delete_min() 函数

删除

get_min()

实现

插入

is_empty()

merge()

节点值

隐马尔可夫模型 (HMMs)

依赖图

发射概率

可观测状态

概率

层次结构

类

概念性

设计

表达式

更高层次的抽象

高阶函数

高级语言

哈夫曼编码

aabac

构建表

解码

定义

哈夫曼树

字母

出现次数

I, J

identity() 函数

自变量

基于索引的排序算法

桶排序

算法

比较排序

计数排序

定义

内层循环

迭代

线性时间排序算法

列表推导式

列表对象

列表

内存使用

修改

嵌套循环

输出

Python 的 list 类

排序键

转换

值

内存使用

基数排序

组件

迭代

字典序

列表

负整数

相反顺序

正整数

运行

有效字节

子键

32 位整数

元组顺序

可变长度键

指示函数

继承

类

代码

定义

示例

表达式超类

运算符

字符串

子类

子类方法

超类构造函数

类型

__init__() 方法

内部函数

应用

调用函数

组合

计数器函数

柯里化

装饰器

效率

全局作用域

实例

lambda 表达式

递归实例

搜索算法

thunk

insertion_sort() 函数

指令指针

不变量

迭代解法

均摊分析

构造函数

删除

黑色不变量

黑色节点

情况

组合

核心思想

双黑节点

DSL

空树

实现

顺序

父引用

模式匹配

红色不变量

红色节点

旋转规则

兄弟节点

拓扑结构

变换

转换

DSLs

空树

实现

插入

情况

fix_red_red()

修改

红色不变量

规则

搜索树

测试

转换

插入规则

is_red/is_black 属性

左/右旋转

Node 类

节点定义

属性类

@property 装饰器

rotate() 方法

旋转操作

搜索树

set 类

子树

对称情况

变换规则

变换

树结构

WeakRefProperty 类

迭代器

代码

计数

定义

索引

列表实现

ListSequenceIterator

next() 方法

Python

序列类

序列数据结构

K

*k* 阶马尔可夫链

keras 包

KeyError 异常

关键字参数

k-select

L

Lambda

后进先出 (LIFO)

lazy() 函数

左偏堆

build_heap() 函数

死节点

定义

delete_min ()

fix_dead_heaps() 函数

get_min ()

get_rightmost() 函数

Heap 类

实现

左倾

层级

合并

非惰性

队列

排名

右步

单例堆

__len__() 方法

LibraryItem

线性时间算法

链表

分析

append()

连接

常数时间

哑元

extend() 方法

列表实现

其他序列

Python 列表

self.last

定义

哑元

get_at_index()

__init__() 方法

接口

迭代解法

append()

get_at_index()

LinkedListSequence

set_at_index()

while 循环

名称

None

递归数据结构

remove_first()

remove_last() 方法

实现

next 引用

pop() 方法

扫描

self.last 引用

__repr__() 方法

set_at_index()

包装器

link_iterator() 函数

ListSet 类

局部变量

logged() 函数

logger 装饰器

逻辑移位

低级错误处理

低级语言

M

魔法方法

映射操作

边缘化

边缘概率

马尔可夫模型

条件概率

边缘概率

参数

序列

状态图

转移概率

矩阵

记忆化

merge() 函数

merge() 的返回值

merge_sort() 包装函数

归并排序算法

算法

求值栈

函数

栈帧

栈机器

merge_sort_right() 函数

元类

方法

计数器值

列表

对象

minus() 函数

混入类

定义

派生类

梯度下降

实现

统计模型

模块

__mult__() 方法

多项分布

多重继承

构造函数

定义

层次结构

实现

编程语言

mult_positive() 测试

N

嵌套函数

非 None 节点

nonlocal 关键字

NotImplementedError

np.log() 函数

干扰变量

数字表示

计算机字

提取字节

字节布局

大端计算机

按位与运算

计算

字节序

提取字节

硬件

小端计算机

掩码操作

Python 整数

RAM 模型

右移运算

移位运算

32 位整数

负数

模加法

算术

位模式

逻辑/算术移位

反码

正数

符号-数值表示法

有符号数

补码

无符号数

基数排序

子密钥

numpy 和 scipy

NumPy 的对数函数

O

面向对象编程

可观测变量

P

pandas 包

partition() 函数

Patient() 构造函数

持久化数据结构

持久化递归解法

删除

balance() 函数

平衡规则

黑色不变量

黑色节点

call() 方法

情况

双黑节点

双黑根节点

双黑树

空树

FunctionCall 对象

实现

叶子节点

mirror()

节点配置

None 子树

红色不变量

红色子树

return 语句

旋转规则

包装

领域特定语言

balance() 函数

构建树

创建函数

定义

提取信息

辅助函数

实现

Node 类

对象

模式

物有所值

__repr__()

规则函数

规范

对称性

变换函数

transformation_rule() 函数

变换规则

值/子树

插入

balance()

平衡规则

黑色不变量

黑色节点

黑色根节点

检查

代码

空树

红色不变量

红色节点

红色根节点

分裂

子树

拓扑结构

模式匹配

平衡函数

类定义

颜色

领域特定语言

match 关键字

__match_args__

Python

多态

形状类型

类型特定代码

多项式

位置参数

位置形参

PositiveException

后验解码

后缀/逆波兰表示法

print() 函数

优先队列

基于比较的排序算法

比较

二叉堆

二项堆

斐波那契堆

左偏树

线性时间堆

搜索树

创建

delete_min()

删除

get_min()

堆

参见“堆”

堆排序

实现

插入

键/值

访问数据

二叉堆

二项堆

接口

左偏堆

最小元素

搜索树

list 类

运行时间

搜索树

概率论

Python

Anaconda

条件语句

elif 语句

if 语句

方言

除法运算符

下载

编辑器

表达式

算术

整数除法

逻辑/布尔

模运算类

括号

幂运算

余数

输入/输出 (IO)

file.txt

int/float 函数

关键字参数

open

print 函数

read 方法

readline 方法

迭代器/接口

创建

数据结构

数据类型

for 循环

__getitem__()

IndexError

iter() 函数

iterator()

len() 函数

线性搜索

线性时间操作

链表序列

列表序列

方法

序列类

序列类型

__setitem__()

while 循环

列表

append 方法

内置排序方法

定义

del 命令

insert 方法

len 函数

乘法运算符

可变结构

pop 方法

range 函数

引用

remove 方法

切片

步长

更新

循环

for 结构

列表推导式

while 结构

matplotlib

模块

numpy

纯文本文件

运行

集合与字典

元组

变量

Python 程序

Q

qsort_rec 函数

二次时间构造函数

量子力学效应

快速排序

数据

函数

混合算法

实现

迭代函数

O(n) 组件

操作

分区

基准

递归方程

递归函数

运行时间

R

raise 关键字

raises_error() 函数

RAM 模型

累加器

数字相加

算法

分支操作

计算机字

常数时间

关键属性

for 循环

len 函数

循环条件

基本操作

计数

时间

透明视图

Python 构造

while 循环

随机存取存储器 (RAM)

range() 函数

递归

情况

续延

代码

函数

嵌套函数

递归调用

递归函数

变量

续延、thunk、蹦床

定义

函数

迭代

连接与切片

函数

实现

循环

merge 函数

解法

栈

add_two 函数

调用帧

示例

阶乘函数

线性搜索与二分搜索

局部变量

内存位置

Python

尾调用

递归数据结构

红黑搜索树

黑色不变量

颜色

空树

迭代解法

参见“迭代解法”

非空树

持久化递归解法

参见“持久化递归解法”

红色不变量

reduce() 函数

约简法

添加道路

情况

城市

距离表

距离

inf 变量

迭代

嵌套循环

措辞

需求

路线

经验法则

解决问题

零或一

引用计数

寄存器

remove() 算法

__repr__() 方法

return_point 函数

reversed() 函数

S

scikit-learn 与 tensorflow

搜索

二分

元素

线性

搜索函数

搜索树

分析

哑元

垃圾回收

生成器

缩进值

迭代实现

迭代器

节点

持久化操作

qsort

删除元素

限制

栈

在集合类中包装操作

yield

self.used 参数

序列

抽象数据结构

设计决策

实现

IndexError

接口

链表

参见“链表”

ListSequence

负索引

__repr__() 函数

集合

字典

内置列表

signature() 函数

排序

字母顺序

方法

桶排序

分类

cmp() 函数

比较函数

比较排序

参见“比较排序”

数据项

破坏性/非破坏性

第一顺序

functools 模块

保证

实现

原地排序

键函数

键

len 函数

词典顺序

对象

偏序

前缀/后缀

Python 2

Python 3

哨兵

sort 与 sorted 函数

稳定

全序

栈/队列

collections 模块

定义

出队

入队

实现

索引更新

接口

列表实现

内存

内存布局

混入类

操作

调整大小

统计建模

随机变量

字符串

参数

调用方法

连接

花括号

格式化字符串

函数调用

索引

乘法运算符

负数

占位符

单引号/双引号

切片

子串

下标

__str__() 方法

__sub__() 方法

sum_of_areas() 函数

super() 函数

超类

T

尾递归函数

临时变量

times() 与 minus() 函数

拓扑排序

trampoline()

tree_iter() 函数

元组

U

全域哈希

V, W, X, Y, Z

变量

维特比算法

