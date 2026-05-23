# 4. Dictionaries: When Indices Won’t Do

你已经看到，列表在你想将值分组到结构中并通过数字引用每个值时很有用。在本章中，你将了解一种数据结构，你可以通过名称引用每个值。这种类型的结构称为映射。Python 中唯一的内置映射类型是字典。字典中的值没有特定的顺序，但存储在键下，键可以是数字、字符串，甚至是元组。

## 字典用法

字典这个名字应该能给你一些关于这个结构用途的线索。一本普通的书是为了从头到尾阅读而制作的。如果你愿意，你可以快速翻到任何一页。这有点像 Python 列表。另一方面，字典——无论是真实的还是 Python 的等价物——都是构建的，以便你可以轻松地查找特定的单词（键）以找到其定义（值）。

在许多情况下，字典比列表更合适。以下是一些 Python 字典用法的示例：

*   表示游戏板的状况，每个键都是一个坐标元组
*   存储文件修改时间，以文件名作为键
*   数字电话/地址簿

假设你有一份人员名单。

```python
>>> names = ['Alice', 'Beth', 'Cecil', 'Dee-Dee', 'Earl']
```

如果你想创建一个小型数据库，你可以存储这些人的电话号码——你将如何做到这一点？一种方法是为另一个列表创建。假设你只存储他们的四位数分机号。那么你将得到以下内容：

```python
>>> numbers = ['2341', '9102', '3158', '0142', '5551']
```

一旦创建了这些列表，你可以按如下方式查找 Cecil 的电话号码：

```python
>>> numbers[names.index('Cecil')]
'3158'
```

这可行，但有点不切实际。你真正想做的可能是以下这样：

```python
>>> phonebook['Cecil']
'3158'
```

猜猜看？如果`phonebook`是一个字典，你就可以这样做。

## 创建和使用字典

字典是这样写的：

```python
phonebook = {'Alice': '2341', 'Beth': '9102', 'Cecil': '3258'}
```

字典由键和它们对应的值组成的对（称为项）。在这个例子中，名字是键，电话号码是值。每个键与其值之间由冒号（`:`）分隔，项之间由逗号分隔，整个结构用花括号括起来。

一个空的字典（没有任何项）只需用两个花括号写成，如下所示：`{}`。

注意

字典中的键是唯一的（以及任何其他类型的映射）。值在字典中不需要是唯一的。

### dict 函数

你可以使用`dict`函数^(²¹)从其他映射（例如，其他字典）或从`(key, value)`对的序列中构建字典。

```python
>>> items = [('name', 'Gumby'), ('age', 42)]
>>> d = dict(items)
>>> d
{'name': 'Gumby', 'age': 42}
>>> d['name']
'Gumby'
```

它也可以用关键字参数使用，如下所示：

```python
>>> d = dict(name='Gumby', age=42)
>>> d
{'name': 'Gumby', 'age': 42}
```

尽管这可能是`dict`最有用的应用，但你也可以用它与映射参数一起使用，以创建具有与映射相同项的字典。（如果没有参数，它返回一个新的空字典，就像其他类似函数（如`list`、`tuple`和`str`）一样。）如果其他映射是字典（毕竟，这是唯一的内置映射类型），你可以使用本章后面描述的字典方法`copy`。

### 基本字典操作

在许多方面，字典的基本行为与序列类似。

*   `len(d)`返回`d`中项（键值对）的数量。
*   `d[k]`返回与键`k`关联的值。
*   `d[k] = v`将值`v`与键`k`关联。
*   `del d[k]`删除键为`k`的项。
*   `k in d`检查`d`中是否有具有键`k`的项。

尽管字典和列表共享一些共同的特征，但也有一些重要的区别：

*   **键类型：**字典键不必是整数（尽管它们可以是）。它们可以是任何不可变类型，例如浮点数（实数）、字符串或元组。
*   **自动添加：**你可以将值分配给键，即使该键最初不在字典中；在这种情况下，将创建一个新的项。你不能将值分配给列表范围之外的索引（不使用`append`或类似的方法）。
*   **成员资格：**表达式`k in d`（其中`d`是字典）查找键，而不是值。另一方面，表达式`v in l`（其中`l`是列表）查找值，而不是索引。这可能看起来有点不一致，但当你习惯了它，实际上是非常自然的。毕竟，如果字典有给定的键，检查相应的值是很容易的。

提示

在字典中检查键成员资格比在列表中检查成员资格更有效。这种差异随着数据结构的大小而增大。

第一个要点——键可以是任何不可变类型——是字典的主要优势。第二个要点也很重要。只需看看这里的差异：

```python
>>> x = []
>>> x[42] = 'Foobar'
Traceback (most recent call last):
File "", line 1, in ?
IndexError: list assignment index out of range
>>> x = {}
>>> x[42] = 'Foobar'
>>> x
{42: 'Foobar'}
```

首先，我尝试将字符串`'Foobar'`分配给空列表中的位置 42——显然是不可能的，因为该位置不存在。为了使这成为可能，我必须用`[None] * 43`或类似的东西初始化`x`，而不是简单地`[]`。然而，接下来的尝试却完美地完成了。在这里，我将`'Foobar'`分配给空字典的键 42。你可以看到这里没有问题。只需简单地添加一个新的项到字典中，我就可以继续我的工作。

列表 4-1 显示了电话簿示例的代码。

```python
# 一个简单的数据库

# 一个以人员名字为键的字典。每个人表示为另一个字典，其中键'phone'和'addr'分别表示他们的电话号码和地址。
people = {
    'Alice': {
        'phone': '2341',
        'addr': 'Foo drive 23'
    },
    'Beth': {
        'phone': '9102',
        'addr': 'Bar street 42'
    },
    'Cecil': {
        'phone': '3158',
        'addr': 'Baz avenue 90'
    }
}

# 电话号码和地址的描述性标签。这些将在打印输出时使用。
labels = {
    'phone': 'phone number',
    'addr': 'address'
}
name = input('Name: ')

# 我们是在查找电话号码还是地址？
request = input('Phone number (p) or address (a)? ')

# 使用正确的键：
if request == 'p': key = 'phone'
if request == 'a': key = 'addr'

# 只有在名称是字典中的有效键时才尝试打印信息：
if name in people: print("{}'s {} is {}.".format(name, labels[key], people[name][key]))
```

Listing 4-1 字典示例

以下是程序的示例运行：

```python
Name: Beth
Phone number (p) or address (a)? p
Beth's phone number is 9102.
```

### 使用字典进行字符串格式化

在第 3 章中，你看到了如何使用字符串格式化来格式化作为`format`方法单个（命名或未命名的）参数提供的值。有时，以字典的形式收集一组命名值可以使事情更容易。例如，字典可能包含各种信息，而你的格式化字符串将只选择它需要的。你必须指定你正在提供映射，通过使用`format_map`。

```python
>>> phonebook
{'Alice': '2341', 'Beth': '9102', 'Cecil': '3258'}
>>> "Cecil's phone number is {Cecil}.".format_map(phonebook)
"Cecil's phone number is 3258."
```

使用这种类型的字典时，你可以有任意数量的转换说明符，只要所有提供的键都在字典中。这种字符串格式化在模板系统中非常有用（在这种情况下使用 HTML）。

```python
>>> template = '''
... {title}
... 
... {title}
... {text}
... '''
>>> data = {'title': 'My Home Page', 'text': 'Welcome to my home page!'}
>>> print(template.format_map(data))

My Home Page

My Home Page
Welcome to my home page!
```

### 字典方法

和其他内置类型一样，字典也有方法。虽然这些方法非常有用，但你可能不会像列表和字符串方法那样经常使用它们。你可能首先想浏览一下这一节，了解哪些方法可用，然后在需要确切了解某个方法的工作方式时再回来。

#### clear

`clear` 方法从字典中移除所有项。这是一个原地操作（就像 `list.sort` 一样），所以它不返回任何内容（或者说，返回 `None`）。

```python
>>> d = {}
>>> d['name'] = 'Gumby'
>>> d['age'] = 42
>>> d
{'name': 'Gumby', 'age': 42}
>>> returned_value = d.clear()
>>> d
{}
>>> print(returned_value)
None
```

为什么这很有用？让我们考虑两种情况。首先是一个：

```python
>>> x = {}
>>> y = x
>>> x['key'] = 'value'
>>> y
{'key': 'value'}
>>> x = {}
>>> y
{'key': 'value'}
```

再来看第二种情况：

```python
>>> x = {}
>>> y = x
>>> x['key'] = 'value'
>>> y
{'key': 'value'}
>>> x.clear()
>>> y
{}
```

在这两种情况下，`x` 和 `y`最初都指向同一个字典。在第一种情况下，我通过将一个新的空字典赋值给`x`来“清除”它。这根本不影响`y`，因为`y`仍然指向原始字典。这可能正是你想要的行为，但如果你真的想删除原始字典的所有元素，你必须使用`clear`。正如你在第二种情况下所看到的，之后`y`也是空的。

#### copy

`copy` 方法返回一个新的字典，具有相同的键值对（这是一个浅拷贝，因为值本身是相同的，不是副本）。

```python
>>> x = {'username': 'admin', 'machines': ['foo', 'bar', 'baz']}
>>> y = x.copy()
>>> y['username'] = 'mlh'
>>> y['machines'].remove('bar')
>>> y
{'username': 'mlh', 'machines': ['foo', 'baz']}
>>> x
{'username': 'admin', 'machines': ['foo', 'baz']}
```

正如你所看到的，当你替换副本中的值时，原始值不受影响。然而，如果你修改一个值（就地，而不是替换它），原始值也会改变，因为那里存储的是相同的值（就像这个例子中的`'machines'`列表一样）。

避免这种问题的一种方法是通过创建深拷贝，复制值，以及它们包含的任何值，等等。你可以使用`copy`模块中的`deepcopy`函数来完成这个任务。

```python
>>> from copy import deepcopy
>>> d = {}
>>> d['names'] = ['Alfred', 'Bertrand']
>>> c = d.copy()
>>> dc = deepcopy(d)
>>> d['names'].append('Clive')
>>> c
{'names': ['Alfred', 'Bertrand', 'Clive']}
>>> dc
{'names': ['Alfred', 'Bertrand']}
```

#### fromkeys

`fromkeys` 方法使用给定的键创建一个新的字典，每个键都有一个默认的对应值为 `None`。

```python
>>> {}.fromkeys(['name', 'age'])
{'name': None, 'age': None}
```

这个例子首先构建了一个空字典，然后调用`fromkeys`方法来创建另一个字典——这是一个有些冗余的策略。相反，你可以直接在`dict`上调用该方法，正如之前提到的，`dict`是所有字典的类型。（关于类型和类的概念将在第 7 章节中更详细地讨论。）

```python
>>> dict.fromkeys(['name', 'age'])
{'name': None, 'age': None}
```

如果你不想使用`None`作为默认值，你可以提供自己的默认值。

```python
>>> dict.fromkeys(['name', 'age'], '(unknown)')
{'name': '(unknown)', 'age': '(unknown)'}
```

#### get

`get` 方法是一种宽容的方式来访问字典项。通常，当你尝试访问字典中不存在的项时，事情会变得非常糟糕。

```python
>>> d = {}
>>> print(d['name'])
Traceback (most recent call last):
File "", line 1, in ?
KeyError: 'name'
```

使用`get`的情况并非如此。

```python
>>> print(d.get('name'))
None
```

正如你所看到的，当你使用`get`来访问一个不存在的键时，不会抛出异常。相反，你得到值`None`。你可以提供一个自己的“默认”值，然后使用该值代替`None`。

```python
>>> d.get('name', 'N/A')
'N/A'
```

如果键存在，`get`的工作方式就像普通的字典查找。

```python
>>> d['name'] = 'Eric'
>>> d.get('name')
'Eric'
```

4-2 列表显示了 4-1 中程序的修改版本，该程序使用`get`方法来访问“数据库”条目。

```python
# 使用 get() 的简单数据库

# 在这里插入数据库（人员）从列表 4-1。
labels = {
    'phone': '电话号码',
    'addr': '地址'
}
name = input('姓名：')

# 我们是在查找电话号码还是地址？
request = input('电话号码（p）或地址（a）？')

# 使用正确的键：
key = request # 如果请求既不是 'p' 也不是 'a'
if request == 'p': key = 'phone'
if request == 'a': key = 'addr'

# 使用 get 提供默认值：
person = people.get(name, {})
label = labels.get(key, key)
result = person.get(key, 'not available')
print("{}的{}是{}。".format(name, label, result))
```

#### items

`items` 方法返回字典中所有项的列表，其中每个项的形式为 `(key, value)`。这些项没有返回任何特定的顺序。

```python
>>> d = {'title': 'Python 网站地址', 'url': 'https://www.python.org', 'spam': 0}
>>> d.items()
dict_items([('title', 'Python 网站地址'), ('url', 'https://www.python.org'), ('spam', 0)])
```

返回值是称为字典视图的特殊类型。字典视图可用于迭代（有关更多信息，请参阅第 5 章）。此外，你可以确定它们的长度并检查成员资格。

```python
>>> it = d.items()
>>> len(it)
3
>>> ('spam', 0) in it
True
```

关于视图的一个有用之处是它们不复制任何内容；它们始终反映底层字典，即使你修改了它。

```python
>>> d['spam'] = 1
>>> ('spam', 0) in it
False
>>> d['spam'] = 0
>>> ('spam', 0) in it
True
```

如果你更愿意将项复制到列表中（这在 Python 旧版本中使用 items 时发生了），你总是可以自己这样做。

```python
>>> list(d.items())
[('title', 'Python 网站地址'), ('url', 'https://www.python.org'), ('spam', 0)]
```

#### keys

`keys` 方法返回字典中键的字典视图。

```python
>>> list(d.keys())
['title', 'url', 'spam']
```

#### pop

`pop` 方法可用于获取与给定键对应的值，然后从字典中删除键值对。

```python
>>> d = {'x': 1, 'y': 2}
>>> d.pop('x')
1
>>> d
{'y': 2}
```

### popitem

`popitem` 方法与列表方法 `pop` 类似，它移除列表的最后一个元素。然而，与 `list.pop` 不同的是，`popitem` 移除一个任意项，因为字典没有“最后一个元素”或任何顺序。如果你想要以有效的方式（无需首先检索键列表）逐个删除和处理项，这可能非常有用。

```python
>>> d = {'url': 'http://www.python.org', 'spam': 0, 'title': 'Python 网站地址'}
>>> d.popitem()
('title', 'Python 网站地址')
>>> d
{'url': 'http://www.python.org', 'spam': 0}
```

尽管 `popitem` 与列表方法 `pop` 类似，但字典没有 `append` 方法的等价物（它将元素添加到列表的末尾）。因为字典没有顺序，这样的方法也没有意义。

### setdefault

`setdefault` 方法在某种程度上与 `get` 方法相似，因为它检索与给定键关联的值。除了 `get` 功能外，如果给定键尚未存在于字典中，`setdefault` 还会设置与该键对应的值。

```python
>>> d = {}
>>> d.setdefault('name', 'N/A')
'N/A'
>>> d
{'name': 'N/A'}
>>> d['name'] = 'Gumby'
>>> d.setdefault('name', 'N/A')
'Gumby'
>>> d
{'name': 'Gumby'}
```

如您所见，当键不存在时，`setdefault` 返回默认值并相应地更新字典。如果键存在，则返回其值，并且字典保持不变。默认值是可选的，与 `get` 一样；如果省略，则使用 `None`。

```python
>>> d = {}
>>> print(d.setdefault('name'))
None
>>> d
{'name': None}
```

提示：如果您想为整个字典设置全局默认值，请查看 `collections` 模块中的 `defaultdict` 类。

### update

`update` 方法使用另一个字典中的项更新一个字典。

```python
>>> d = {
...     'title': 'Python Web Site',
...     'url': 'http://www.python.org',
...     'changed': 'Oct 16 12:23:15 MET 2023'
...  }
>>> x = {'title': 'Python Language Website'}
>>> d.update(x)
>>> d
{'title': 'Python Language Website',
'url': 'http://www.python.org',
'changed': 'Oct 16 12:23:15 MET 2023'}
```

提供的字典中的项将被添加到旧字典中，替换掉任何具有相同键的项。

`update` 方法可以像前面章节中讨论的 `dict` 函数（或类型构造函数）一样调用。这意味着 `update` 可以用映射、`(key, value)` 对的序列（或其他可迭代对象）或关键字参数调用。

### values

`values` 方法返回字典中值的字典视图。

```python
>>> list(d.values())
['Python Web Site', 'http://www.python.org', 0]
```

## 摘要

在本章中，你学习了以下内容：

*   **映射**：映射允许你使用任何不可变对象为其元素标记，最常见的是字符串和元组。Python 中唯一的内置映射类型是字典。
*   **使用字典进行字符串格式化**：你可以通过使用 `format_map` 而不是使用 `format` 的命名参数来应用字符串格式化操作到字典。
*   **字典方法**：字典有很多方法，它们的调用方式与列表和字符串方法相同。

### 本章新函数

| 函数 | 描述 |
| --- | --- |
| `dict(seq)` | 从 `(key, value)` 对（或映射或关键字参数）创建字典 |

### 接下来是什么？

你现在已经了解了 Python 的基本数据类型以及如何使用它们来形成表达式。如你所记得的，从第 1 章节中，计算机程序还有另一个重要的组成部分——语句。它们将在下一章中详细介绍。

脚注 1