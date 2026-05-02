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

