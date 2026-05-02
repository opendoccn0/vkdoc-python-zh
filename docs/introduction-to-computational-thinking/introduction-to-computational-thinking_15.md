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

只有 `parent = WeakRefProperty()` 这一行发生了变化。其余代码完全保持不变。类变量改变了访问 `parent` 属性的行为，但我们在代码中使用它的方式与普通对象属性完全相同。

哈希表
*哈希表*数据结构是 Python 的集合（set）和字典（dict）实现的基础，它拥有本章中我们将看到的集合实现中最快的操作速度。至少平均而言是如此。它类似于快速排序，其分析基于概率期望。其最坏情况复杂度是线性时间操作，但期望是常数时间。该数据结构基于一个简单的想法：你有一种方法可以将数据映射到数组的索引，从而在常数时间内访问到它。要让其工作，你只需要处理两件事：你需要弄清楚如何将值映射到索引，并且如果恰好将两个不同的值映射到同一个索引，你需要一种处理冲突的方法。这两方面都有许多变体，仅其中几种就能写满一整本书——我知道这一点，因为我写过这样一本书——但我们不会深入探讨它们。

Python 已经为基本类型实现了映射操作。对于你自己的类型，默认行为使用对象标识，但如果你有不同的相等运算符，我会解释你需要做什么来为你的类型实现它。不过，这其中有技巧，我们不会深入探讨。对于冲突管理，我们将看到一种最简单的方法，我们已经具备了所需的所有材料。但首先，让我们探索该数据结构背后的基本思想。

如果我们能为每个对象分配一个列表中的唯一索引，并且可以在常数时间内访问所有索引，那么将对象放入集合就是将其分配到该索引。测试元素是否在集合中就是检查它是否在其索引处，而移除它就是从其索引处移除——所有这些都是常数时间操作。

这个想法有两个问题：第一，我们如何为所有可能的对象分配唯一索引？第二，如果必须处理所有可能的对象，我们的列表将非常长。由于我们必须初始化这样一个列表，创建一个空集合将花费极其大量的时间。不过，这不太可能成为问题，因为列表无论如何都无法放入内存；它必须为我们可以想象插入到集合中的每一个可能对象都有一个索引，这将比我们拥有的内存还要大。

对于第一个问题，即为对象分配索引，我们放宽了要求，不要求所有对象都获得唯一索引。我们希望两个对象获得相同索引的可能性很小，但只要我们可以将对象映射到一个可以视为索引的数字，我们就满意了。这种映射被称为*哈希函数*。

对于第二个问题，我们将使用一个长度会根据放入列表的对象数量进行调整的小列表，并接受某些对象最终会落在同一个索引上。由于同一个索引可能包含多个元素，我们现在将这些索引称为*桶*。为了处理发生的冲突，我们需要一个*冲突策略*。

哈希函数
哈希函数是一种将对象映射为数字的函数。我们不需要一个能将任何对象映射为数字的函数，但对于我们想要放入哈希表的所有对象，必须有一个哈希函数能为我们提供一个数字。

我们使用哈希函数来选择对象应该位于列表中的哪个桶，因此，每当我们认为两个对象相等时，该函数必须将它们映射到同一个数字。我们还必须要求，无论我们对同一个对象做什么，它总是映射到相同的哈希值。否则，我们可能会在某个时刻基于哈希函数将其放入一个索引，但在之后修改对象并改变其哈希值后，尝试查找它时却找不到。

我们希望函数能将对象分散在列表的范围内，这样对象就不太可能落入同一个桶中。处理位于同一个桶中的对象需要时间，所以我们希望尽量减少这种情况的发生。一个能在索引范围内均匀分布对象的函数是最优的，哈希表的效率分析通常假设情况如此。当然，在现实世界中，这很难实现。索引集合小于所有可能对象的集合，因此，如果你选择一个特定的函数，那么某个对手可能会带着他们想要放入你集合的元素出现，并且他们可以选择这些元素，使得它们全部冲突，即映射到同一个索引。

有一种方法可以绕过这个问题，称为*通用哈希*，我们随机选择哈希函数并时不时地更换它们，这样平均行为将始终与我们假设有一个将对象映射到随机索引的函数相同。本书不会深入探讨这一点。在实践中，人们编写出似乎对他们所需数据类型效果良好的函数，然后祈求好运。Python 也是这么做的。

我更喜欢将哈希函数视为两个独立的操作。一个将对象映射到某个巨大的整数范围，第二个将这些数字映射到小得多的索引范围。如果你这样看，我将用“哈希函数”来指代第一步，并将第二步称为*分桶*。通过分离这两个步骤，我们可以编写一个通用的、独立于哈希表中列表大小的对象哈希函数，然后让哈希表实现来处理分桶。

第一步，即哈希，Python 已经通过 `hash()` 函数支持了。尝试执行以下代码：

```
print(hash(42))
print(hash("foobar"))
print(hash(tuple()))
```

第一个会输出 42，因为 Python 将数字哈希为其自身。另外两个会输出一些大的正数或负数。

你可以通过哈希内置数据类型得到数字，但并非所有类型都可以。对列表、字典或集合进行哈希会报错。这是为什么呢？还记得我说过哈希函数必须始终将同一个对象映射到相同的哈希值，并且如果我们认为两个对象相等，它们必须具有相同的哈希值吗？这对于 Python 中的所有数据结构来说并不一定成立。

不可变的类型不是问题。我们可以构造一个函数，遍历数据结构中的数据并返回一个值。如果我们从不改变对象，我们总是将其哈希到相同的值。但是，例如 `list`、`set` 和 `dict` 会随时间变化。我们可以使用它们的对象标识，这永远不会改变（即使我们修改其属性，对象也始终是同一个）。但这样一来，我们就不能认为包含相同值的两个不同集合是相同的；它们会有不同的哈希值，而不同的哈希值必然意味着不同的值。

出于这个原因，Python 没有为其内置的可变数据结构实现 `hash()`。哈希值不能依赖于数据，因为那样它可能会在我们将其插入桶和之后查找它之间发生变化。而如果它不依赖于数据，我们如何确保具有相同属性的两个对象映射到相同的哈希值呢？一般来说，我们做不到。

还记得本章开头我们为其实现了相等方法的 `Patient` 吗？如果我们没有那样做，我们可以对其进行哈希：

```
class Patient(object):
    def __init__(self, name, height, weight):
        self.name = name
        self.height = height
        self.weight = weight
hash(Patient("Henry", 173, 72))
```

但添加 `__eq__()` 后，我们就不能了：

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
hash(Patient("Henry", 173, 72)) # 报错
```

默认情况下，相等意味着对象标识相等，因此一个对象只等于它自身。如果是这种情况，Python 有一个仅依赖于对象标识的默认哈希函数。将此类对象放入哈希表没有问题——它们永远不会改变标识，因此它们不能改变哈希值，并且我们永远不必担心在集合意义上将两个不同的对象视为相同。

如果你想为你自己的数据结构实现相等运算符，并且希望能够对它们进行哈希，你还必须实现一个 `__hash__()` 方法。`hash()` 函数在需要对对象进行哈希时会调用该方法。你应该实现它，使其依赖于你用于相等判断的属性，因为你绝对不希望你认为相等的两个对象哈希到不同的哈希值。将不相等的对象哈希到相同的哈希值不是问题，尽管出于效率原因，你应该尽量避免这样做。但是，如果你希望以后能在集合中再次找到该对象，*永远不要*更改你在 `__hash__()` 方法中使用的属性。

对于 `Patient` 类，我们可以像这样实现 `__hash__()` 方法：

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
    def __hash__(self):
        return hash(self.name) + \
               hash(self.height) + \
               hash(self.weight)
```

好了，现在假设我们有一个用于要放入集合的对象的 `hash()` 函数。它们至少可能给我们很大的数字，但我们希望将它们用作一个更小列表中的索引。这意味着我们需要从大空间投影到更小的范围，如果你有一个大数字 `n` 想要放入大小为 `m` 的更小范围，你可以通过取余数 `n % m` 来实现。

如果哈希函数不是均匀的并且其中存在某种信号，那么为 `m` 选择一个质数可以在一定程度上分散索引，因此经验法则认为这是一个好的选择。不过，我不会这样做。因为按 2 的幂次调整大小更容易（参见本节末尾的调整大小），我的 `m` 是 2 的幂。然后，我可以从哈希值中提取低位，从而将大范围映射到小范围。如果我有随机分布的数字，那么每个位随机为 0 或 1，因此低位也是随机分布的。当然，2 的幂只有在 `m=2` 时才是质数，所以这两个规则的想法并不兼容。如果你有一个 `m` 是 2 的幂，并且有一个质数 *p >> m*，你可以将哈希值 `v` 映射为 `(v % p) % m`，从而两全其美。不过，如果你有一个好的哈希函数，这并非必要。

**练习：** 说服你自己，如果你提取一个数字的低位，你会得到 2 的幂的余数。如果你想对 `m` 取余，你可以使用位运算 `n & (m - 1)` 来实现。如果 `m` 是 2 的幂，那么它只有一个位被设置。在这种情况下，`m - 1` 是低于该位的所有位被设置，其余位为零。与 `n` 进行逻辑与运算会提取出低位。位运算比取余数快得多，因此你可以用它来实现非常快速的索引分桶。不过，在 Python 中这并不重要，因为它不会给我们提供那种闪电般快速的代码，使得这种优化有意义。为了保持简单，我在代码中只会使用取余数。

冲突策略
现在我们可以将一个对象映射到一个哈希值，然后映射到列表中的一个桶，但是当有多个对象进入同一个桶时，我们该怎么办？文献中有许多策略，但最简单的是显而易见的那个：在每个桶中放置一个可以容纳元素的数据结构。在那里放一个集合是显而易见的选择，但由于我们现在正在实现一个集合，这样做感觉有点循环。我将使用 Python 的 `list`，但任何结构都可以。链表是一个常见的选择，因为它们简单且对于我们需要的操作来说速度很快。

所有操作首先通过哈希值和索引映射获取一个桶，然后添加、移除或检查元素是否在桶中。哈希表集合的整体可以像这样实现：

```
class HashTableSet(object):
    def __init__(self, seq = ()):
```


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

```
[[] for _ in range(self.size)]
```

创建了 `self.size` 个新列表。
不要写成 `[[]] * self.size`，因为那只会给你 `self.size` 个指向
同一个列表的引用。
仅凭其简洁性，这种数据结构就颇具吸引力，而且正如我们所见，它
也很高效。然而，其分析依赖于对哈希函数工作效果的假设。
那么，复杂度是多少呢？我们所有的操作都包含一次哈希函数求值，
然后对同一个槽执行相同的操作。我们无法对哈希函数做出任何断言，
因为它们依赖于数据本身，而非集合的实现方式；但如果你无法实现一个
高效的哈希函数，那么这种数据结构就不适合你。我们暂且假设它是常数时间，
这应该是合理的，因为哈希函数当然不能依赖于我们向表中添加了多少元素。
它可能非常慢，但仍然是常数时间。
那么，所有操作的复杂度就与对列表的操作相同，而这些都是线性时间。
是的，我们可以在 `add()` 中以常数时间向列表追加元素，
但我们需要先搜索列表以避免插入时重复，所以即使在那里，我们也付出了线性代价。
线性时间的操作听起来并不吸引人，那么我为什么说它是一种高效的数据结构呢？
因为我们会扩展表，使得每个槽中预期的元素数量保持为常数。

分析
在分析哈希表时，我们通常使用术语*负载*，即表中元素数量除以表的大小，
作为分析的一个参数。对于某些冲突解决策略，当负载增加时，性能会急剧下降，
但我们的策略会优雅地降级。这并不意味着它是更好的策略——其他策略在低负载时表现更优——
但这确实意味着，如果我们向表中放入过多元素，不必担心运行时间会大幅爆炸。

如果你将 *n* 个元素放入大小为 *m* 的表中，并且哈希函数和索引映射
在 0 到 *m –* 1 范围内给我们一个均匀分布，那么每个槽预计会有
*n/m* 个元素（即负载）。这不是常数时间，但至少我们将线性时间操作
除以了一个因子 *m*。
如果我们能将 *n/m* 保持在一个常数以下，就能获得常数时间操作，
而要做到这一点，只需让 *m* 随着 *n* 的增长而增长。
我们可以选择任何阈值，但例如，如果我们总是希望 *n* ≤ *m/*2，
那么每个槽预计少于一个元素，操作预计就是常数时间。

调整大小
每次添加元素时调整表的大小很简单，但调整大小并不便宜。
我们必须移动*所有*对象，因为它们映射到的索引可能已经改变。
它们的哈希值相同，但当我们例如比之前多看一个比特位时，映射就会改变。
因此，我们必须调整大小，但不能太频繁，才能获得常数时间操作。
调整大小操作将花费线性时间，因为我们必须移动所有对象（并用新大小初始化一个新列表）。
所以我们无法做出*所有*操作都是常数时间的分析。相反，我们可以进行*摊销*分析，
这意味着当我们完成 *n* 次操作时，我们对花费的总时间设定一个上限。
这种分析与我们在第 4 章中讨论的类似，当时我们论证了可以
以常数时间向列表追加元素。
每次我们插入一个元素时，这是一个常数时间操作，但我们假装它比实际稍贵一些。
例如，我们可以说插入操作花费了一次“计算”，但我们还在银行里存了四次，
因此该操作的成本是“五次”计算（仍然是常数时间）。经过 *n/*2 次操作后，
我们在银行里有 2*n* 可用于调整大小。因此，如果我们以两倍因子扩展表，
花费 2*n* 时间，在插入 *n*/2 个元素后，我们只用了
5*n* 次“计算”，所以总时间在 *O*(*n*) 内。由于 *n* 次操作在 *O*(*n*) 内，
我们就获得了摊销常数时间性能。
那么当元素数量减少时，调整大小又如何呢？拥有一个包含少量元素的大表本身并没有什么问题，
只是浪费内存，但既然我们已经在处理调整大小，我们也不妨考虑缩小表的大小。
这里我们必须小心。如果每次 *n* = *m/*2 时我们都扩展表，
那么当 *n* 小于 *m/*2 时，我们不能缩小它。如果我们在添加和删除元素之间切换，
就有可能在扩展和缩小之间交替。我们需要一个比 *m*/2 更低的阈值来进行缩小。

如果你有一系列操作，最终得到一个大小为 *m* 的表，那么你执行的最少操作次数是
*m/*2 次插入，但你已经将这些操作花费在了调整大小上。
表中有 *n* = *m/*2 个元素，你的银行账户是空的。你可能在过程中删除了元素，
那么银行里会多一点，但这是最坏的情况。如果我们规定当 *n* = *m/*4 时缩小，
我们或许就能为这次操作存够钱，这次操作将花费 *m/*2 来为表构建新列表。
最坏的情况是你只进行删除。如果我们在过程中添加插入操作，就能为银行存更多钱。
因此，要从 *m/*2 降到 *m/*4，我们至少要进行 *m/*4 次删除，
这本身花费 *m/*4，然后还要为 *m/*2 存钱。所以每次删除存两次计算，
我们就再次获得了摊销常数时间。

我在下面用调整大小功能扩展了哈希表：

```
def next_power_of_two(n):

# 不是最高效的解决方案

# 但可能是最简单的
power = 1
while power  initial_size:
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

**练习：** 为集合实现 `__len__()` 方法。

**练习：** 当我们调整大小时，会重新计算所有对象的哈希值。计算哈希值可能是一项昂贵的操作，而且该值对于对象来说从不改变，因此这似乎有些浪费。你能更新实现，将哈希值与对象一起保存，并在调整大小时使用它吗？当然，你仍然需要进行桶映射，但可以重用哈希值。

## 字典

从集合过渡到字典并不是一个棘手的步骤。你可以将字典视为一个保存键值对的集合。它并不*完全*是这样，因为对于集合，我们需要通过整个数据来访问元素，而不仅仅是键，但差异可以忽略不计。下面，我基于哈希表集合实现了一个字典。我鼓励你尝试基于我们见过的其他集合之一来实现字典。

Python 中字典的语法是：

```
table[key] = val
print(table[key])
key in table
del key
```

分别用于添加键值映射、获取与键关联的值、检查键是否在字典中，以及删除键值绑定。
要实现这些功能，我们需要实现的魔法方法是 `__setitem__()`、`__getitem__()`、`__contains__()` 和 `__delitem__()`。
设置键值绑定相当于向集合中添加元素。集合没有“获取值”的操作，但我们有 `__contains__()`。我们曾使用 `remove()` 方法来删除集合中的元素，但现在我们将使用 Python 的语法。

除了桶中包含键值对，并且我们需要更新键值对而不是仅仅从列表中删除元素之外，与之前的哈希表相比没有太多变化。我相信你能解读代码并理解哈希字典的工作原理：

```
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


