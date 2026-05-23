# 6. 抽象

在本章中，你将学习如何将语句组合成函数，这使你能够告诉计算机如何做某事，并且只需告诉它一次。你不需要反复给出相同的详细指令。本章提供了对参数和作用域的全面介绍，你将了解递归是什么以及它能为你的程序做什么。

## 懒惰是一种美德

到目前为止，你编写的程序都相当小，但如果你想制作更大的东西，你很快就会遇到麻烦。考虑一下，如果你在一个地方编写了一些代码，但需要在另一个地方也使用它会发生什么。例如，假设你编写了一段计算一些*斐波那契数*（一个数列，其中每个数都是前两个数的和）的代码片段。让我们打开一个 IPython 或 QtConsole 会话，并编写以下代码：

```
In [ ]: fibs = [0, 1]
...: for i in range(8):
...:    fibs.append(fibs[-2] + fibs[-1])
...:
```

运行后，`fibs`包含前 10 个斐波那契数。

```
In [ ]: fibs
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

如果你只想计算一次前 10 个斐波那契数，这没问题。你甚至可以将`for`循环改为使用动态范围，由用户提供的序列长度决定。

```
In [ ]: fibs = [0, 1]
...: num = int(input('你想要多少个斐波那契数？ '))
...: for i in range(num-2):
...:    fibs.append(fibs[-2] + fibs[-1])
...: print(fibs)
你想要多少个斐波那契数？ 10
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

但如果你还想将这些数字用于其他目的呢？你当然可以在需要时再次编写相同的循环，但如果你编写了一个更复杂的代码块，比如下载一组网页并计算所有单词的频率，你还会想每次都重写所有代码吗？当然不会。真正的程序员不会这样做。真正的程序员是懒惰的——不是指懒惰的坏方式，而是指他们不做不必要的工作。

那么真正的程序员会怎么做呢？他们会使他们的程序更加*抽象*。你可以将前面的程序更抽象地表示如下：

```
num = input('你想要多少个数？ ')
print(fibs(num))
```

在这里，只有*这个程序*特有的部分是具体编写的（读取数字并打印结果）。实际上计算斐波那契数是以一种抽象的方式进行的：你只是告诉计算机去计算。你不需要具体说明如何去做。你创建一个名为`fibs`的函数，并在需要小斐波那契程序功能时使用它。如果你需要在多个地方使用它，这可以节省你很多精力。

## 抽象和结构

抽象可以作为一个节省劳动的工具，但它实际上比这更重要。它是使计算机程序对人类可理解的关键（无论你是编写它们还是阅读它们都是必不可少的）。计算机本身对非常具体和特定的指令感到非常满意，但人类通常不是。例如，如果你问我去电影院的方向，你不会希望我回答，“向前走 10 步，向左转 90 度，再走 5 步，向右转 45 度，再走 123 步。”你很快就会失去方向，不是吗？

现在，如果我告诉你，“沿着这条街走到一座桥，过桥，电影院就在你的左边，”你当然会理解我。重点是，你已经知道如何沿着街道走和如何过桥。你不需要关于如何做这两件事的明确指示。

你以类似的方式构建计算机程序。你的程序应该相当抽象，比如“下载页面，计算频率，并打印每个单词的频率。”这是很容易理解的。事实上，让我们现在将这个高级描述翻译成 Python 程序。

```
page = download_page()
freqs = compute_frequencies(page)
for word, freq in freqs:
print(word, freq)
```

从阅读中，任何人都可以理解程序做什么。然而，你没有明确说明*如何*去做。你只是告诉计算机下载页面并计算频率。这些操作的详细信息需要写在其他地方——在单独的*函数定义*中。

## 创建自己的函数

函数是你可以调用的（可能带有一些参数——你放在括号中的东西），它执行一个动作并返回一个值。²⁶ 从前面的章节中，你知道创建函数是结构化编程的核心。那么你如何定义一个函数呢？你使用`def`（或“函数定义”）语句来做这件事。

```
In [ ]: def hello(name):
...:     return 'Hello, ' + name + '!'
```

运行此语句后，你有一个新的函数可用，名为`hello`，它返回一个字符串，包含对给定作为唯一参数的名称的问候。你可以像使用内置函数一样使用这个函数。

```
In [ ]: print(hello('world'))
Hello, world!
In [ ]: print(hello('Gumby'))
Hello, Gumby!
```

这很酷，不是吗？考虑一下如何编写一个返回斐波那契数列的函数。很简单！你只需使用之前的代码，但不是从用户那里读取数字，而是将其作为参数接收。

```
In [ ]: def fibs(num):
...:     result = [0, 1]
...:     for i in range(num-2):
...:         result.append(result[-2] + result[-1])
...:     return result
...:
```

运行这个语句后，你基本上告诉了解释器如何计算斐波那契数。现在你不再需要担心细节了。你只需使用`fibs`函数。

```
In [ ]: fibs(10)
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
In [ ]: fibs(15)
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377]
```

在这个例子中，`num`和`result`的名称相当随意，但`return`很重要。`return`语句用于从函数中返回某些内容（这也是你如何在前面的`hello`函数中使用它的）。

### 函数文档

如果你想为你的函数编写文档，以便你确信其他人以后会理解它们，你可以添加注释（以井号开始，`#`）。另一种编写注释的方法是简单地写字符串。这样的字符串在某些地方特别有用，例如在`def`语句之后（以及在模块或类的开头——你将在第 7 章中了解更多关于类的内容，在第 10 章中了解更多关于模块的内容）。如果你在函数的开始处放置一个字符串，它将作为函数的一部分存储，并称为*文档字符串*。以下代码演示了如何向函数添加文档字符串：

```
In [ ]: def square(x):
...:    '计算数字 x 的平方。'
...:    return x * x
...:
```

文档字符串可以这样访问：

```
In [ ]: square.__doc__
'计算数字 x 的平方。'
```

注意

`_ _doc_ _` 是一个函数属性。你将在第 7 章中了解更多关于属性的内容。属性名称中的双下划线意味着这是一个特殊属性。像这样的特殊或“魔法”属性在第 9 章中讨论。

一个名为`help`的特殊内置函数非常有用。如果你在交互式解释器中使用它，你可以获取有关函数的信息，包括其文档字符串。

```
In [ ]: help(square)
Help on function square in module __main__:
square(x)
计算数字 x 的平方。
```

你将在第 10 章再次遇到`help`函数。

### 并非真正的函数

在数学意义上，函数总是返回从其参数计算得到的结果。在 Python 中，有些函数不返回任何内容。在其他语言（如 Pascal）中，这样的函数可能被称为其他名称（如*过程*），但在 Python 中，函数就是函数，即使它在技术上不是。不返回任何内容的函数只是没有`return`语句。或者，如果它们*确实*有`return`语句，那么在`return`一词之后没有值。

```
In [ ]: def test():
...:     print('This is printed')
...:     return
...:     print('This is not')
```

在这里，`return`语句仅用于结束函数：

```
In [ ]: x = test()
This is printed
```

正如你所见，第二个`print`语句被跳过了。（这有点像在循环中使用`break`，但不同的是，你跳出的是函数。）但如果`test`不返回任何内容，`x`指的是什么？让我们看看：

```
In [ ]: x
```

`In [ ]:` 没有内容。让我们更仔细地看看。

```
In [ ]: print(x)
None
```

这是一个熟悉的价值：`None`。所以所有函数*确实*返回一些内容；只是当你不告诉它们返回什么时，它们返回`None`。

注意

不要让这种默认行为让你困惑。如果你从`if`语句等内部返回值，确保你已经涵盖了所有情况，以免意外返回`None`，而调用者期望的是一个序列。

## 参数的魔力

使用函数相当直接，创建它们也不太复杂。然而，参数的工作方式可能需要一些时间来适应。首先，让我们从基础知识开始。

### 值从哪里来？

有时，在定义函数时，你可能会想知道参数的值是从哪里来的。

一般来说，你不必担心这个问题。编写函数是向你的程序（以及可能的其他程序）的任何部分提供服务的任务。你的任务是确保当函数被提供可接受的参数时，它能够完成其工作，如果参数不正确，则最好以明显的方式失败。（你通过`assert`或异常来实现这一点。你将在第 8 章中了解更多关于异常的内容。）

注意

你在`def`语句中函数名称后面写的变量通常被称为函数的*形式参数*。你调用函数时提供的值被称为*实际参数*或*参数*。一般来说，我不会太在意这个区别。如果很重要，我会将实际参数称为*值*以区分它们，形式参数更像是变量。

### 我能改变一个参数吗？

所以你的函数通过其参数获得一组值。你能改变它们吗？如果你改变了它们会发生什么？嗯，参数只是像所有其他变量一样，所以这就像你预期的那样工作。在函数内部将新值赋给参数不会对外部世界产生任何影响。

```
In [ ]: def try_to_change(n):
...:     n = 'Mr. Gumby'
...:
...: name = 'Mrs. Entity'
...: try_to_change(name)
...: name
'Mrs. Entity'
```

在`try_to_change`内部，参数`n`得到了一个新值，但正如你所见，这并没有影响变量`name`。毕竟，它是一个完全不同的变量。这就像你做了类似这样的事情：

```
In [ ]: name = 'Mrs. Entity'
...: n = name             # 这就像传递参数时发生的事情
...: n = 'Mr. Gumby'      # 这是在函数内部完成的
...: name
'Mrs. Entity'
```

在这里，结果很明显。当变量`n`被改变时，变量`name`并没有改变。同样，当你在一个函数内部重新绑定（赋值）参数时，函数外部的变量将不会受到影响。

注意

参数被保存在称为*局部作用域*的地方。作用域将在本章后面讨论。

字符串（以及数字和元组）是*不可变的*，这意味着你不能修改它们（也就是说，你只能用新值替换它们）。因此，作为参数，关于它们没有太多可说的。但考虑一下如果你使用一个可变的数据结构，比如列表会发生什么。

```
In [ ]: def change(n):
...: n[0] = 'Mr. Gumby'
...: names = ['Mrs. Entity', 'Mrs. Thing']
...: change(names)
...: names
['Mr. Gumby', 'Mrs. Thing']
```

在这个例子中，参数被改变了。与前面的例子相比，有一个关键的区别。在前面的例子中，我们只是给局部变量赋了一个新值，但在这个例子中，我们实际上*修改*了变量`names`所绑定的列表。这听起来奇怪吗？其实并不奇怪。让我们再次不调用函数来做这件事。

```
In [ ]: names = ['Mrs. Entity', 'Mrs. Thing']
...: n = names            # 再次假装传递 names 作为参数
...: n[0] = 'Mr. Gumby'   # 修改列表
...: names
['Mr. Gumby', 'Mrs. Thing']
```

你以前见过这种事情。当两个变量指向同一个列表时，它们 . . . 指向同一个列表。这真的很简单。如果你想避免这种情况，你必须对列表进行*复制*。当你对一个序列进行切片时，返回的切片始终是副本。因此，如果你对整个列表进行切片，你得到一个副本。

```
In [ ]: names = ['Mrs. Entity', 'Mrs. Thing']
...: n = names[:]
```

现在`n`和`names`包含两个*独立*（非相同）的列表，它们是*相等*的。

```
In [ ]: n is names
False
In [ ]: n == names
True
```

如果你现在改变`n`（就像你在函数`change`内部做的那样），它不会影响`names`。

```
In [ ]: n[0] = 'Mr. Gumby'
...: n
['Mr. Gumby', 'Mrs. Thing']
In [ ]: names
['Mrs. Entity', 'Mrs. Thing']
```

让我们用`change`尝试这个技巧。

```
In [ ]: change(names[:])
...: names
['Mrs. Entity', 'Mrs. Thing']
```

现在参数`n`包含一个副本，你的原始列表是安全的。

注意

如果你想知道，函数内的局部名称（包括参数），包括函数外的名称（即全局名称）不会发生冲突。有关更多信息，请参阅本章后面关于作用域的讨论。

### 我为什么要修改我的参数？

使用函数来更改数据结构（例如列表或字典）是向程序中引入抽象的一种好方法。假设你想编写一个程序来存储姓名，并允许你通过他们的名字、中间名或姓氏来查找人员。你可能使用如下这样的数据结构：

```
In [ ]: storage = {}
...: storage['first'] = {}
...: storage['middle'] = {}
...: storage['last'] = {}
```

数据结构 `storage` 是一个包含三个键的字典：`'first'`、`'middle'` 和 `'last'`。在每个键下，你存储另一个字典。在这些子字典中，你将使用姓名（名字、中间名或姓氏）作为键，并将人员列表作为值插入。例如，要将我添加到这个结构中，你可以这样做：

```
In [ ]: me = 'Magnus Lie Hetland'
...: storage['first']['Magnus'] = [me]
...: storage['middle']['Lie'] = [me]
...: storage['last']['Hetland'] = [me]
```

在每个键下，你存储一个人员列表。在这种情况下，列表中只包含 `me`。

现在，如果你想获取所有注册的、中间名为 Lie 的人员列表，你可以这样做：

```
In [ ]: storage['middle']['Lie']
['Magnus Lie Hetland']
```

正如你所看到的，将人员添加到这个结构中有点繁琐，尤其是当你有更多具有相同名字、中间名或姓氏的人员时，因为你需要扩展已经存储在该名称下的列表。让我们添加我的妹妹，并假设你不知道数据库中已经存储了什么。

```
In [ ]: my_sister = 'Anne Lie Hetland'
...: storage['first'].setdefault('Anne', []).append(my_sister)
...: storage['middle'].setdefault('Lie', []).append(my_sister)
...: storage['last'].setdefault('Hetland', []).append(my_sister)
...: storage['first']['Anne']
['Anne Lie Hetland']
In [ ]: storage['middle']['Lie']
['Magnus Lie Hetland', 'Anne Lie Hetland']
```

想象一下编写一个充满这种更新的大型程序。它会很快变得相当难以管理。

抽象的目的是隐藏所有更新的血腥细节，你可以通过函数来实现这一点。让我们首先编写一个初始化数据结构的函数。

```
In [ ]: def init(data):
...:     data['first'] = {}
...:     data['middle'] = {}
...:     data['last'] = {}
```

在前面代码中，我仅仅将初始化语句移动到了函数内部。你可以这样使用它：

```
In [ ]: storage = {}
...: init(storage)
...: storage
{'first': {}, 'middle': {}, 'last': {}}
```

正如你所看到的，函数已经处理了初始化，使代码更加易于阅读。

在编写存储姓名的函数之前，让我们先编写一个获取姓名的函数。

```
In [ ]: def lookup(data, label, name):
...:     return data[label].get(name)
```

使用 `lookup`，你可以获取一个标签（例如 `'middle'`）和一个姓名（例如 `'Lie'`），并返回一个全名列表。换句话说，假设我的名字被存储了，你可以这样做：

```
In [ ]: lookup(storage, 'middle', 'Lie')
['Magnus Lie Hetland']
```

重要的是要注意，返回的列表是存储在数据结构中的相同列表。所以如果你更改列表，更改也会影响数据结构。（如果找不到人员，则不是这种情况；你只需返回 `None`。）

现在，是时候编写将姓名存储到你的结构中的函数了（如果你立即不理解它，请不要担心）。

```
In [ ]: def store(data, full_name):
...:     names = full_name.split()
...:     if len(names) == 2: names.insert(1, '')
...:     labels = 'first', 'middle', 'last'
...:     for label, name in zip(labels, names):
...:         people = lookup(data, label, name)
...:         if people:
...:             people.append(full_name)
...:         else:
...:             data[label][name] = [full_name]
...:
```

`store` 函数执行以下步骤：

1.  你通过 `data` 和 `full_name` 参数从外部世界接收一些值进入函数。

2.  你通过分割 `full_name` 创建一个名为 `names` 的列表。

3.  如果 `names` 的长度为 2（你只有一个名字和姓氏），你插入一个空字符串作为中间名。

4.  你将字符串 `'first'`、`'middle'` 和 `'last'` 存储为 `labels` 中的元组。（你当然可以使用列表；这里省略括号只是方便。）

5.  你使用 `zip` 函数将标签和姓名组合起来，使它们正确对齐，并对每个 `(label, name)` 对，你执行以下操作：
    *   获取给定标签和名称所属的列表。

*   将 `full_name` 追加到该列表中，如果需要则插入新列表。

让我们试试：

```
In [ ]: MyNames = {}
...: init(MyNames)
...: store(MyNames, 'Magnus Lie Hetland')
...: lookup(MyNames, 'middle', 'Lie')
['Magnus Lie Hetland']
```

看起来它似乎工作得很好。让我们再试几个：

```
In [ ]: store(MyNames, 'Robin Hood')
...: store(MyNames, 'Robin Locksley')
...: lookup(MyNames, 'first', 'Robin')
['Robin Hood', 'Robin Locksley']
In [ ]: store(MyNames, 'Mr. Gumby')
...: lookup(MyNames, 'middle', '')
['Robin Hood', 'Robin Locksley', 'Mr. Gumby']
```

正如你所看到的，如果更多的人共享相同的名字、中间名或姓氏，你可以一起检索他们。

注意

这种类型的应用非常适合面向对象编程，这将在下一章中解释。

## 如果我的参数是不可变的怎么办？

在某些语言（如 C++、Pascal 和 Ada）中，重新绑定参数并使这些更改影响函数外的变量是家常便饭。在 Python 中，这是不可能的；你只能修改参数对象本身。但如果你有一个不可变的参数，比如一个数字呢？

抱歉，但这是不可能的。你应该从你的函数中返回所有需要的值（如果有多个，则作为元组）。例如，一个将变量的数值增加一的函数可以写成这样：

```
In [ ]: def inc(x): return x + 1
In [ ]: foo = 10
...: foo = inc(foo)
...: foo

```

如果你 *真的* 想要修改你的参数，你可以使用一个技巧，比如将你的值包裹在一个列表中，如下所示：

```
In [ ]: def inc(x): x[0] = x[0] + 1
In [ ]: foo = [10]
...: inc(foo)
...: foo
[11]
```

简单地返回新值将是一个更干净的解决方案。
```

### 关键字参数和默认值

我们之前使用的参数被称为**位置参数**，因为它们的**位置**很重要——实际上比它们的名称更重要。本节中介绍的技术让您可以完全跳过位置，虽然这可能需要一些适应，但您很快就会看到随着程序规模的扩大，它们是多么有用。

考虑以下两个函数：

```
In [ ]: def hello_1(greeting, name):
...:    print('{}, {}!'.format(greeting, name))
In [ ]: def hello_2(name, greeting):
...:    print('{}, {}!'.format(name, greeting))
```

它们都**完全**做同样的事情，只是参数名称的顺序相反。

```
In [ ]: hello_1('Hello', 'world')
Hello, world!
In [ ]: hello_2('Hello', 'world')
Hello, world!
```

有时（尤其是如果您有很多参数），顺序可能很难记住。为了使事情更容易，您可以提供参数的**名称**。

```
In [ ]: hello_1(greeting='Hello', name='world')
Hello, world!
```

这里的顺序根本不重要。

```
In [ ]: hello_1(name='world', greeting='Hello')
Hello, world!
```

然而，名称确实很重要（正如您可能已经猜到的）。

```
In [ ]: hello_2(greeting='Hello', name='world')
world, Hello!
```

以这种方式提供的参数被称为**关键字参数**。就其本身而言，关键字参数的关键优势是它们可以帮助澄清每个参数的作用。您不需要使用一些奇怪而神秘的调用，例如：

```
store('Mr. Brainsample', 10, 20, 13, 5)
```

您可以使用这个：

```
store(patient='Mr. Brainsample', hour=10, minute=20, day=13, month=5)
```

尽管需要多打一些字，但每个参数的作用绝对清晰。此外，如果您搞混了顺序，那也无关紧要。

然而，真正让关键字参数变得出色的是，您可以为参数提供默认值。

```
In [ ]: def hello_3(greeting='Hello', name='world'):
...:     print('{}, {}!'.format(greeting, name))
```

当参数具有这样的默认值时，您在调用函数时不需要提供它！您可以根据情况提供全部、部分或全部参数。

```
In [ ]: hello_3()
Hello, world!
In [ ]: hello_3('Greetings')
Greetings, world!
In [ ]: hello_3('Greetings', 'universe')
Greetings, universe!
```

如您所见，这与位置参数配合得很好，但您必须提供问候语才能提供名称。如果您只想提供**名称**，而将默认值留给问候语，我相信您现在已经猜到了。

```
In [ ]: hello_3(name='Gumby')
Hello, Gumby!
```

非常巧妙，不是吗？而且这还不是全部。您可以组合位置参数和关键字参数。唯一的要求是所有位置参数都必须先出现。如果它们不这样做，解释器将不知道它们是哪些（即它们应该处于什么位置）。

注意

除非您知道自己在做什么，否则您可能想避免混合位置参数和关键字参数。这种方法通常用于您有少量必需参数和许多具有默认值的修改参数时。

例如，我们的`hello`函数可能需要一个名称，但允许我们（可选地）指定问候语和标点符号。

```
In [ ]: def hello_4(name, greeting='Hello', punctuation='!'):
...:    print('{}, {}{}'.format(greeting, name, punctuation))
```

此函数可以通过多种方式调用。以下是一些示例：

```
In [ ]: hello_4('Mars')
Hello, Mars!
In [ ]: hello_4('Mars', 'Howdy')
Howdy, Mars!
In [ ]: hello_4('Mars', 'Howdy', '...')
Howdy, Mars...
In [ ]: hello_4('Mars', punctuation='.')
Hello, Mars.
In [ ]: hello_4('Mars', greeting='Top of the morning to ya')
Top of the morning to ya, Mars!
In [ ]: hello_4()
TypeError                                 Traceback (most recent call last)
Cell In[66], line 1
----> 1 hello_4()
TypeError: hello_4() missing 1 required positional argument: 'name'
```

注意

如果我将`name`也设置为默认值，则最后一个示例不会引发异常。

这非常灵活，不是吗？而且我们实际上也没有做太多就能实现它。在下一节中，我们将变得更加灵活。

### 收集参数

有时允许用户提供任意数量的参数可能很有用。例如，在名称存储程序（在本章前面的“我为什么要修改我的参数？”部分中描述）中，你一次只能存储一个名称。能够存储更多名称会更好，如下所示：

```
store(data, name1, name2, name3)
```

为了使其有用，你应该能够提供你想要的任意数量的名称。实际上，这是完全可能的。

尝试以下函数定义：

```
In [ ]: def print_params(*params):
...:     print(params)
```

在这里，我似乎只指定了一个参数，但它在前面有一个奇怪的星号（或星号）。这意味着什么？让我们用单个参数调用该函数，看看会发生什么。

```
In [ ]: print_params('Testing')
('Testing',)
```

你可以看到打印出来的内容是一个元组，因为它里面有一个逗号。所以使用参数前面的星号将其放入一个元组？`params`中的复数形式应该能给你一些线索。

```
In [ ]: print_params(1, 2, 3)
(1, 2, 3)
```

参数前面的星号将所有值放入同一个元组中。换句话说，它将它们收集起来。当然，你已经在上一章的序列解包讨论中看到了这种行为。在赋值中，带星号的变量将多余的值收集到一个列表中而不是一个元组中，但除此之外，这两种用法非常相似。让我们再写一个函数：

```
In [ ]: def print_params_2(title, *params):
...:     print(title)
...:     print(params)
```

然后尝试它：

```
In [ ]: print_params_2('Params:', 1, 2, 3)
Params:
(1, 2, 3)
```

所以星号的意思是“收集剩余的所有位置参数”。如果你不提供任何参数来收集，`params`将是一个空元组。

```
In [ ]: print_params_2('Nothing:')
Nothing:
()
```

就像赋值一样，带星号的参数可以出现在除了最后一个以外的其他位置。然而，与赋值不同，你必须做一些额外的工作，并按名称指定最终参数。

```
In [ ]: def in_the_middle(x, *y, z):
...:    print(x, y, z)
...:
In [ ]: in_the_middle(1, 2, 3, 4, 5, z=7)
1 (2, 3, 4, 5) 7
In [ ]: in_the_middle(1, 2, 3, 4, 5, 7)
TypeError                                 Traceback (most recent call last)
Cell In[74], line 1
----> 1 in_the_middle(1, 2, 3, 4, 5, 7)
TypeError: in_the_middle() missing 1 required keyword-only argument: 'z'
```

星号不会收集关键字参数。

```
In [ ]: print_params_2('Hmm...', something=42)
TypeError                                 Traceback (most recent call last)
Cell In[75], line 1
----> 1 print_params_2('Hmm...', something=42)
TypeError: print_params_2() got an unexpected keyword argument 'something'
```

我们可以用双星号来收集这些。

```
In [ ]: def print_params_3(**params):
...:    print(params)
...:
In [ ]: print_params_3(x=1, y=2, z=3)
{'x': 1, 'y': 2, 'z': 3}
```

正如你所见，我们得到的是一个字典而不是一个元组。这些各种技术可以很好地一起工作。

```
In [ ]: def print_params_4(x, y, z=3, *pospar, **keypar):
...:     print(x, y, z)
...:     print(pospar)
...:     print(keypar)
```

这正如预期的那样工作：

```
In [ ]: print_params_4(1, 2, 3, 5, 6, 7, foo=1, bar=2)
1 2 3
(5, 6, 7)
{'foo': 1, 'bar': 2}
In [ ]: print_params_4(1, 2)
1 2 3
()
{}
```

通过结合所有这些技术，你可以做很多事情。如果你想知道某些组合可能如何工作（或者是否允许），只需尝试一下！（在下一节中，你将看到`*`和`**`如何在函数调用时使用，无论它们是否在函数定义中使用。）

现在，回到原始问题：如何在名称存储示例中使用它。解决方案如下所示：

```
In [ ]: def store(data, *full_names):
...:     for full_name in full_names:
...:         names = full_name.split()
...:         if len(names) == 2: names.insert(1, '')
...:         labels = 'first', 'middle', 'last'
...:         for label, name in zip(labels, names):
...:             people = lookup(data, label, name)
...:             if people:
...:                 people.append(full_name)
...:             else:
...:                 data[label][name] = [full_name]
```

使用这个函数与使用之前只接受一个名称的版本一样简单。

```
In [ ]: d = {}
...: init(d)
...: store(d, 'Han Solo')
```

但现在你也可以这样做：

```
In [ ]: store(d, 'Luke Skywalker', 'Anakin Skywalker')
...: lookup(d, 'last', 'Skywalker')
['Luke Skywalker', 'Anakin Skywalker']
```

### 反向过程

现在你已经了解了如何收集元组和字典中的参数，但实际上也可以使用相同的两个运算符`*`和`**`来做“相反”的事情。参数收集的相反可能是什么？假设我们有以下函数可用：

```
In [ ]: def add(x, y):
...:     return x + y
```

注意

你可以在`operator`模块中找到一个更有效的版本。

另外，假设你有一个包含两个数字的元组，你想将它们相加。

```
In [ ]: params = (1, 2)
```

这基本上是我们之前所做事情的相反。我们不是收集参数，而是想*分发*它们。这很简单，只需在“另一端”使用`*`运算符——即在调用函数而不是定义函数时。

```
In [ ]: add(*params)

```

这也可以用于参数列表的一部分，只要展开的部分是最后的。你可以使用相同的技巧与字典一起使用，使用`**`运算符。假设你之前已经定义了`hello_3`，你可以这样做：

```
In [ ]: params = {'name': 'Sir Robin', 'greeting': 'Well met'}
...: hello_3(**params)
Well met, Sir Robin!
```

使用`*`（或`**`）在定义和调用函数时都会简单地传递元组或字典，所以你甚至可以不费劲。

```
In [ ]: def with_stars(**kwds):
...:    print(kwds['name'], 'is', kwds['age'], 'years old')
...:
In [ ]: def without_stars(kwds):
...:    print(kwds['name'], 'is', kwds['age'], 'years old')
...:
In [ ]: args = {'name': 'Mr. Gumby', 'age': 42}
...: with_stars(**args)
Mr. Gumby is 42 years old
In [ ]: without_stars(args)
Mr. Gumby is 42 years old
```

正如你所见，在`with_stars`中，我在定义和调用函数时都使用了星号。在`without_stars`中，我在两个地方都没有使用星号，但达到了完全相同的效果。所以星号只有在以下情况下才是真正有用的：*要么*在定义函数时使用（以允许不同数量的参数）*要么*在调用函数时使用（以“插入”一个字典或一个序列）。

提示

使用这些切片运算符“传递”参数可能很有用，不必太担心参数的数量等。以下是一个例子：

```
def foo(x, y, z, m=0, n=0):
print(x, y, z, m, n)
def call_foo(*args, **kwds):
print("Calling foo!")
foo(*args, **kwds)
```

这特别有用当调用超类构造函数时（有关更多信息，请参阅第 9 章）。

## 参数练习

在提供和接收参数的多种方式中，很容易感到困惑。所以，让我用一个例子来把这些都联系起来。首先，让我们定义一些函数。

```
In [ ]: def story(**kwds):
...:     return 'Once upon a time, there was a ' \
...:            '{job} called {name}.'.format_map(kwds)
In [ ]: def power(x, y, *others):
...:     if others:
...:         print('Received redundant parameters:', others)
...:     return pow(x, y)
In [ ]: def interval(start, stop=None, step=1):
...:     'Imitates range() for step > 0'
...:     if stop is None:                 # If the stop is not supplied ...
...:         start, stop = 0, start       # shuffle the parameters
...:     result = []
...:     i = start                        # We start counting at the start index
...:     while i < stop:
...:         result.append(i)
...:         i += step
...:     return result
```

现在让我们试试它们。

```
In [ ]: print(story(job='king', name='Gumby'))
Once upon a time, there was a king called Gumby.
In [ ]: print(story(name='Sir Robin', job='brave knight'))
Once upon a time, there was a brave knight called Sir Robin.
In [ ]: params = {'job': 'language', 'name': 'Python'}
...: print(story(**params))
Once upon a time, there was a language called Python.
In [ ]: del params['job']
...: print(story(job='stroke of genius', **params))
Once upon a time, there was a stroke of genius called Python.
In [ ]: power(2, 3)

In [ ]: power(3, 2)

In [ ]: power(y=3, x=2)

In [ ]: params = (5,) * 2
...: power(*params)

In [ ]: power(3, 3, 'Hello, world')
Received redundant parameters: ('Hello, world',)

In [ ]: interval(10)
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
In [ ]: interval(1, 5)
[1, 2, 3, 4]
In [ ]: interval(3, 12, 4)
[3, 7, 11]
In [ ]: power(*interval(3, 7))
Received redundant parameters: (5, 6)

```

你可以自由地尝试这些函数以及你自己的函数，直到你确信你理解了这些功能是如何工作的。

## 范围

变量到底是什么？你可以把它们看作是引用值的名称。所以，在赋值 `x = 1` 之后，名称 `x` 指的是值 1。这几乎就像使用字典一样，其中键引用值，但你使用了一个“隐形”的字典。实际上，这并不离真相太远。有一个内置函数叫做 `vars`，它返回这个字典：

```
In [ ]: x = 1
...: scope = vars()
...: scope['x']

In [ ]: scope['x'] += 1
...: x

```

注意

一般来说，你不应该修改 `vars` 返回的字典，因为根据官方 Python 文档，结果是不确定的。换句话说，你可能得不到你想要的结果。

这种“隐形字典”被称为命名空间或作用域。那么，有多少命名空间？除了全局作用域之外，每个函数调用都会创建一个新的。

```
In [ ]: def foo(): x = 42
In [ ]: x = 1
...: foo()
...: x

```

在这里 `foo` 改变了（重新绑定）了变量 `x`，但当你最后看它时，它并没有改变。这是因为当你调用 `foo` 时，会创建一个新的命名空间，该命名空间用于 `foo` 内部的块。`x = 42` 的赋值是在这个内部作用域（局部命名空间）中执行的，因此它不会影响外部（全局）作用域中的 `x`。在函数内部使用这种方式使用的变量被称为局部变量（与全局变量相对）。参数的工作方式就像局部变量一样，所以没有问题，可以有与全局变量同名的一个参数。

```
In [ ]: def output(x): print(x)
In [ ]: x = 1
...: y = 2
...: output(y)

```

到目前为止，一切顺利。但如果你想在函数内部访问全局变量怎么办？只要你想只读取变量的值（也就是说，你不想重新绑定它），通常没有问题。

```
In [ ]: def combine(parameter): print(parameter + external)
In [ ]: external = 'berry'
...: combine('Shrub')
Shrubberry
```

注意

以这种方式引用全局变量是许多错误的原因。谨慎使用全局变量。

阴影问题

读取全局变量的值通常没有问题，但有一件事可能会使其变得有问题。如果存在一个与你想访问的全局变量同名的地方变量或参数，你就不能直接访问它。全局变量被局部变量*阴影*了。

如果需要，你仍然可以通过使用函数 `globals`（`vars` 的一个近亲），它返回一个包含全局变量的字典来访问全局变量。（`locals` 返回一个包含局部变量的字典。）

例如，如果你在先前的例子中有一个名为 `parameter` 的全局变量，你无法从 `combine` 内部访问它，因为你有一个同名参数。然而，在紧急情况下，你可以将其称为 `globals()['parameter']`。

```
In [ ]: def combine(parameter):
...:    print(parameter + globals()['parameter'])
...:
...: parameter = 'berry'
...: combine('Shrub')
Shrubberry
```

重新绑定全局变量（使它们指向某个新值）是另一回事。如果你在函数内部给变量赋值，它自动成为局部变量，除非你告诉 Python 否则。你认为你如何告诉它使变量成为全局变量？

```
In [ ]: x = 1
In [ ]: def change_global():
...:    global x
...:    x = x + 1
...:
In [ ]: change_global()
...: x

```

小菜一碟！

嵌套作用域

Python 函数可以是嵌套的——你可以把一个放在另一个里面。以下是一个例子：

```
def foo():
def bar():
print("Hello, world!")
bar()
```

嵌套通常不是非常有用，但有一个特定的应用非常突出：使用一个函数来“创建”另一个函数。这意味着你可以（以及其他事情）编写如下函数：

```
In [ ]: def multiplier(factor):
...:     def multiplyByFactor(number):
...:         return number * factor
...:     return multiplyByFactor
```

一个函数在另一个函数内部，外部函数*返回*内部函数；也就是说，函数本身被返回——它没有被调用。重要的是，返回的函数仍然可以访问其定义的作用域；换句话说，它携带其环境（以及相关的局部变量）与它一起！

每次外部函数被调用时，内部函数都会被重新定义，每次，变量 `factor` 可能有一个新的值。由于 Python 的嵌套作用域，这个变量可以从外部的局部作用域（`multiplier` 的）在后来的内部函数中访问，如下所示：

```
In [ ]: double = multiplier(2)
...: double(5)

In [ ]: triple = multiplier(3)
...: triple(3)

In [ ]: multiplier(5)(4)

```

像 `multiplyByFactor` 这样的函数，它存储其封装的作用域，被称为*闭包*。

通常，你不能重新绑定外部作用域中的变量。但是，如果你想，你可以使用 `nonlocal` 关键字。它与 `global` 的用法非常相似，并允许你将变量分配给外部（但非全局）作用域。

## 递归

你已经学到了很多关于创建函数和调用它们的知识。你也知道函数可以调用其他函数。可能会让你感到惊讶的是，函数可以调用**自己**。

如果你之前没有遇到过这种情况，你可能想知道这个单词**递归**是什么意思。它只是指引用（或者，在我们的情况下，“调用”）自己。一个常见的（虽然可以说是愚蠢的）定义是这样的：

```
递归 \ri-'k&r-zh&n\ n: see recursion.
```

如果你在谷歌上搜索“递归”，你会看到类似的内容。

递归定义（包括递归函数定义）包括对它们所定义的术语的引用。根据你对此的经验，递归可以是令人困惑的，也可以是非常直接的。为了更深入地理解它，你可能需要为自己购买一本好的计算机科学教科书，但使用 Python 解释器进行实验当然是有帮助的。

一般来说，你不想有像我给出的**递归**这个词的定义那样的递归定义，因为你不会得到任何结果。你查找递归，它又告诉你查找递归，如此等等。一个类似的功能定义将是

```
def recursion():
return recursion()
```

很明显，这**什么也不做**——它和模拟字典定义一样愚蠢。但是，如果你运行它会发生什么？你可以尝试一下。你会发现程序在一段时间后简单地崩溃（引发异常）。从理论上讲，它应该简单地无限期地运行。然而，每次函数被调用时，它都会消耗一点内存，在之前的调用返回之前，已经没有空间了，程序以错误消息“超过最大递归深度”结束。

你在函数中拥有的这种递归称为**无限递归**（就像以`while True`开始的循环，其中不包含`break`或`return`语句，是一个**无限循环**），因为它永远不会结束（在理论上）。你想要的递归函数应该是有用的。一个有用的递归函数通常由以下部分组成：

*   一个**基本情况**（对于可能的最小问题），此时函数直接返回一个值

*   一个**递归情况**，它包含对问题**较小部分的**一个或多个递归调用

这里的要点是通过将问题分解成更小的部分，递归不能无限期地进行，因为你最终总是得到可能的最小问题，它由基本情况覆盖。

所以，你有一个函数在调用自己。但这怎么可能呢？这实际上并不像它可能看起来那么奇怪。正如我之前说的，每次函数被调用时，都会为该特定调用创建一个新的命名空间。这意味着当函数调用“它自己”时，你实际上在谈论两个不同的函数（或者，更确切地说，是具有两个不同命名空间的同一个函数）。你可能把它想象成同一物种的两个生物之间的对话。

### 两个经典案例：阶乘和幂

在本节中，我们将探讨两个经典的递归函数。首先，假设你想计算数字**n**的**阶乘**。**n**的阶乘定义为**n** × (*n–*1) × (*n–*2) × . . . × 1。它在许多数学应用中都有用（例如，在计算将**n**个人排成一行有多少种不同方式时）。你怎么计算它？你可以始终使用循环。

```
In [ ]: def factorial(n):
...:     result = n
...:     for I in range(1, n):
...:         result *= i
...:     return result
...:
```

这行得通，是一个直接的实施。如果你调用该函数并传递数字 4 作为值，你将得到它的阶乘。

```
In [ ]: factorial(4)

```

基本上，它所做的就是：首先，将结果设置为**n**；然后，结果依次乘以从 1 到**n–*1**的每个数字；最后，返回结果。但如果你愿意，你可以这样做。关键是阶乘的数学定义，可以表述如下：

*   1 的阶乘是 1。

*   大于 1 的数字**n**的阶乘是**n**和**n–*1**的阶乘的乘积。

正如你所看到的，这个定义与本节开头给出的定义完全等价。

现在考虑如何将这个定义作为函数实现。一旦你理解了定义本身，这实际上是非常直接的。

```
In [ ]: def factorial(n):
...:     if n == 1:
...:        return 1
...:     else:
...:        return n * factorial(n - 1)
...:
```

这是一个直接实现定义。只需记住，函数调用`factorial(n)`与调用`factorial(n - 1)`是不同的实体。

让我们考虑另一个例子。假设你想计算幂，就像内置函数`pow`或运算符`**`一样。你可以以几种不同的方式定义一个数字的（整数）幂，但让我们从一个简单的开始：`power(x, n)`（`x`的**n**次幂）是数字`x`乘以自身`n - 1`次（因此`x`被用作因子`n`次）。换句话说，`power(2, 3)`是 2 乘以自身两次，即 2 × 2 × 2 = 8。

这很容易实现。

```
In [ ]: def power(x, n):
...:     result = 1
...:     for i in range(n):
...:         result *= x
...:     return result
...:
```

同样，如果你调用该函数以获取，例如，2 的 4 次幂的值，你将得到正确的值。

```
In [ ]: power(2, 4)

```

这是一个简单而美妙的小函数，但同样，你可以将定义改为递归的：

*   `power(x, 0)`对所有数字`x`都是`1`。

*   对于`n > 0`的`power(x, n)`是`x`和`power(x, n - 1)`的乘积。

正如你所看到的，这给出了与更简单的迭代定义完全相同的结果。

理解定义是最困难的部分——实现它很容易。

```
In [ ]: def power(x, n):
...: if n == 0:
...:     return 1
...: else:
...:     return x * power(x, n - 1)
```

再次，我只是将我的定义从稍微正式的文本描述翻译成编程语言（Python）。

提示

如果一个函数或算法复杂且难以理解，在真正实现之前用你自己的话清楚地定义它可能非常有帮助。这种“几乎编程语言”的程序通常被称为**伪代码**。

那么递归的目的是什么呢？你难道不能只用循环吗？事实是，你可以，而且在大多数情况下，它可能（至少稍微）更有效。但在许多情况下，递归可以更易于阅读——有时**非常**易于阅读——特别是如果你理解函数的递归定义。即使你可能会避免永远编写递归函数，作为一个程序员，你很可能至少需要理解其他人创建的递归算法和函数。

## 另一个经典：二分查找

作为递归在实际应用中的最后一个例子，让我们看看被称为*二分查找*的算法。

你可能知道一个游戏，你通过问 20 个是非问题来猜测某人正在想什么。为了充分利用你的问题，你试图将可能性数量（或多或少）减半。例如，如果你知道主题是一个人，你可能会问，“你在想一个女性吗？”你不会一开始就问，“你在想约翰·克立斯吗？”除非你有一个非常强烈的预感。对于那些更倾向于数字的人来说，这个游戏的版本是猜测一个数字。例如，你的搭档正在想一个介于 1 到 100 之间的数字，你必须猜出它是哪一个。当然，你可以用 100 次猜测来完成，但你实际上需要多少次？

实际上，你只需要七个问题。第一个问题可能是这样的：“这个数字大于 50 吗？”如果是，那么你可能会问，“它大于 75 吗？”你继续将区间（取平均值）减半，直到找到数字。你可以不用太多思考就能做到这一点。

同样的策略可以在许多不同的环境中使用。一个常见的问题是要找出一个数字是否在一个（排序的）序列中，甚至找出它的位置。再次，你遵循相同的程序：“这个数字在序列中间的右边吗？”如果不是，那么“它在第二四分之一（在左半部分的中间右边）吗？”等等。你保持一个上限和一个下限，以确定数字*可能*的位置，并且每次提问时都将这个区间分成两半。

关键是这个算法自然地适合递归定义和实现。让我们首先回顾一下定义，以确保我们知道我们在做什么：

*   如果上限和下限相同，它们都指向数字的正确位置，因此返回它。

*   否则，找到区间的中间（上限和下限的平均值），并找出数字是在右半部分还是左半部分。在适当的半部分继续搜索。

递归问题的关键是数字是有序的，所以当你找到中间元素时，你只需将其与你要找的数字进行比较。如果你的数字更大，那么它必须在右边，如果它更小，那么它必须在左边。递归部分是“在适当的半部分继续搜索”，因为搜索将以定义中描述的精确方式进行。（注意，搜索算法返回数字*应该*在的位置——如果它不在序列中，这个位置自然会由另一个数字占据。）

你现在可以开始实现二分查找了。

```
In [ ]: def search(sequence, number, lower, upper):
...:     if lower == upper:
...:          assert number == sequence[upper]
...:          return upper
...:     else:
...:         middle = (lower + upper) // 2
...:         if number > sequence[middle]:
...:             return search(sequence, number, middle + 1, upper)
...:         else:
...:             return search(sequence, number, lower, middle)
...:
```

这正好符合定义所说的：如果`lower == upper`，则返回`upper`，这是上限。注意，你假设（`assert`）你要找的数字（`number`）实际上已经被找到了（`number == sequence[upper]`）。如果你还没有达到基本案例，你找到`middle`，检查你的数字是在左边还是右边，然后以新的限制递归调用`search`。你甚至可以使这更容易使用，通过使限制指定可选的。你只需给出`lower`和`upper`默认值，并在函数定义的开始添加以下条件：

```
In [ ]: def search(sequence, number, lower=0, upper=None):
...:     if upper is None: upper = len(sequence) - 1
...:     if lower == upper:
...:          assert number == sequence[upper]
...:          return upper
...:     else:
...:         middle = (lower + upper) // 2
...:         if number > sequence[middle]:
...:             return search(sequence, number, middle + 1, upper)
...:         else:
...:             return search(sequence, number, lower, middle)
...:
```

现在，如果你不提供限制，它们将被设置为序列的第一个和最后一个位置。让我们看看这是否有效。

```
In [ ]: seq = [34, 67, 8, 123, 4, 100, 95]
...: seq.sort()
...: seq
[4, 8, 34, 67, 95, 100, 123]
In [ ]: search(seq, 34)

In [ ]: search(seq, 100)

```

但为什么要费这么大的劲呢？一方面，你可以简单地使用列表方法`index`，如果你想自己实现它，你只需从开始迭代直到找到数字。

当然，使用`index`是完全可以的。但使用简单的循环可能有点低效。记住我曾经说过，你需要七个问题来在 100 个数字（或位置）中找到其中一个。而循环在最坏的情况下显然需要 100 个问题。“那又怎样？”你说。但如果列表有 100,000,000,000,000,000,000,000,000,000,000,000 个元素，并且有与循环相同数量的问题（可能是一个不太现实的 Python 列表大小），这类事情就开始变得重要了。二分查找只需要 117 个问题。效率高吧？^(²⁷)

提示

你实际上可以在`bisect`模块中找到一个标准的二分查找实现。

到处扔函数

到现在为止，你可能已经习惯了像其他对象（字符串、数字、序列等）一样使用函数，将它们分配给变量、将它们作为参数传递，并从其他函数中返回它们。一些编程语言（如 Scheme 或 Lisp）使用函数以这种方式来完成几乎所有的事情。尽管你通常不会在 Python 中那样严重地依赖函数（你通常制作自己的对象类型——关于这一点将在下一章中详细介绍），但你*可以*。

Python 有几个函数对于这种“函数式编程”很有用：`map`、`filter`和`reduce`。`map`和`filter`函数在当前版本的 Python 中并不是特别有用，你可能会选择使用列表推导式。你可以使用`map`将序列的所有元素传递给一个给定的函数。

```
In [ ]: list(map(str, range(10))) # 等价于 [str(i) for i in range(10)]
['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
```

你使用`filter`根据布尔函数过滤项目。

```
In [ ]: def func(x):
...:    return x.isalnum()
...:
In [ ]: seq = ["foo", "x41", "?!", "***"]
...: list(filter(func, seq))
['foo', 'x41']
```

对于这个例子，使用列表推导式意味着你不需要定义自定义函数。

```
In [ ]: [x for x in seq if x.isalnum()]
['foo', 'x41']
```

实际上，有一个叫做 lambda 表达式^(²⁸)的功能，它允许你定义简单的函数（主要用于`map`、`filter`和`reduce`）。

```
In [ ]: list(filter(lambda x: x.isalnum(), seq))
['foo', 'x41']
```

尽管如此，列表推导式更易读，对吧？

`reduce`函数不能轻易地用列表推导式替换，但你可能不会经常（如果有的话）需要它的功能。它将序列的前两个元素与一个给定的函数组合起来，然后将结果与第三个元素组合，依此类推，直到整个序列都被处理，只剩下一个结果。例如，如果你想将序列中的所有数字相加，你可以使用`reduce`与`lambda x, y: x+y`（仍然使用相同的数字).^(²⁹)

```
In [ ]: numbers = [72, 101, 108, 108, 111, 44, 32, 119, 111, 114, 108, 100, 33]
...: from functools import reduce
...: reduce(lambda x, y: x + y, numbers)

```

当然，这里你也可以使用内置函数`sum`。

## 摘要

在本章中，你学习了关于抽象的一般知识，特别是函数：

*   **抽象**：抽象是隐藏不必要细节的艺术。你可以通过定义处理细节的函数来使你的程序更加抽象。

*   **函数定义**：函数使用`def`语句定义。它们是接收来自“外部世界”的值（参数）的语句块，并且可能返回一个或多个值作为其计算的结果。

*   **参数**：函数以参数的形式接收它们需要知道的信息——在函数被调用时设置的变量。Python 中有两种参数类型：位置参数和关键字参数。可以通过给它们提供默认值来使参数成为可选的。

*   **作用域**：变量存储在作用域（也称为*命名空间*）中。Python 中有两个主要的作用域：全局作用域和局部作用域。作用域可能是嵌套的。

*   **递归**：一个函数可以调用自身——如果它这样做，就称为*递归*。你可以用递归做的一切都可以用循环来做，但有时递归函数更易于阅读。

*   **函数式编程**：Python 有一些用于函数式编程的设施。其中包含 lambda 表达式和`map`、`filter`和`reduce`函数。

## 本章新函数

| 函数 | 描述 |
| --- | --- |
| `map(func, seq[, seq, ...])` | 将函数应用于序列中的所有元素 |
| `filter(func, seq)` | 返回函数为真的元素的列表 |
| `reduce(func, seq[, initial])` | 等价于 `func(func(func(seq[0], seq[1]), seq[2]), ...)` |
| `sum(seq)` | 返回`seq`中所有元素的总和 |
| `apply(func[, args[, kwargs]])` | 调用函数，可选地提供参数 |

## 接下来是什么？

下一章将抽象提升到另一个层次，通过*面向对象编程*。你将学习如何创建自己的类型（或*类*）的对象，以使用 Python 提供的那些（如字符串、列表和字典），并学习如何这使你能够编写更好的程序。一旦你完成了下一章的学习，你将能够编写一些真正*大*的程序，而不会在源代码中迷失方向。

脚注 1   2   3   4

