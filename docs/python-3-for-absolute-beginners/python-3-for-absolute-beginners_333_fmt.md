# 现在进行分割，丢弃所有空字符串

```python
return [ s for s in (sen.strip() for sen in text.split("!")) if s != ""]
```

下载于 WoweBook.Com

## 第 11 章 ■ 使用模块和包复用代码

```python
def convert_string(content):
    """将字符串转换为海盗语"""
    return "".join([ random_pirate(txt) for txt in to_stubs(content) ])

def convert_file(filename):
    """将文件转换为海盗语"""
    return convert_string(open(filename).read())
```

接下来，保存一些你想要转换为海盗语的文本。你可以随意命名该文件，但为了示例输出的目的，我将其命名为 `example.txt`。仍然在与所有这些文件相同的目录下，运行交互式提示符，并输入以下命令：

```python
>>> import convert

>>> convert.convert_string("He sleeps all night and he works all day.")
'He sleeps all night and he works all day, me hearties! '

>>> open('example.txt').read()
"Mister Pudey, the very real problem is one of money. I'm afraid that the Ministry of Silly Walks is no longer getting the kind of support it needs. You see, there's Defence, Social Security, Health, Housing, Education, Silly Walks. They're all supposed to get the same."

>>> convert.convert_file('example.txt')
"Yarr, mister Pudey, the very real problem is one of money! I'm afraid that the Ministry of Silly Walks is no longer getting the kind of support it needs, me hearties! You see, there's Defence, Social Security, Health, Housing, Education, Silly Walks! Yarr, they're all supposed to get the same! "
```

现在，`convert` 模块可以与 `strings` 模块结合使用，将大段文本转换为海盗语。你可以修改 `convert` 中的 `weightings` 变量，以调整特定海盗语转换的概率。目前仍需在交互式提示符中使用它，但我们稍后会扩展此模块，使其更加实用。

## 日常模块使用

在使用模块时，你通常希望灵活地将其导入到应用程序中。幸运的是，Python 提供了几种选项，我们将在下一节中介绍。此外，你还需要组织好模块，以免失控，因此我们也会探讨这一点。

## 灵活导入

一旦将代码放入模块，你就有多种灵活的方式使用 `import` 关键字来访问模块的内容。这意味着你只需导入特定项目所需的内容。

要自动从模块中导入所有内容，可以使用以下两种 Python 结构之一。

`import modulename` 会在当前作用域中创建一个名为 `modulename` 的对象，该对象的所有模块内容都作为该对象的属性。或者，`from modulename import *` 会将模块中的所有方法、类或变量作为独立变量放入当前作用域（并非全部，稍后你会看到）。

下载于 WoweBook.Com

### 第 11 章 ■ 使用模块和包复用代码

```python
>>> # 导入模块 'convert'，其内部方法可被引用
... import convert

>>> convert
<module 'convert' from 'convert.py'>

>>> convert.convert_string
<function convert at 0xb7c1b82c>

>>> convert.weightings
(0.20000000000000001, 0.29999999999999999)

>>> # 现在从 'convert' 中导入每个方法到当前作用域
... from convert import *

>>> convert_string
<function convert at 0xb7c1b82c>

>>> weightings
(0.20000000000000001, 0.29999999999999999)
```

这使用起来很简单，但并非良好的实践：无论是否使用，所有内容都会从模块中导入；在第二种情况下，某些内容可能会覆盖现有变量。相反，你可以指定要导入的每个项目，甚至可以使用上述 `from` 语法的变体来指定导入时的名称：

```python
>>> # 单个基本导入子句：一个方法
... from convert import piratify

>>> piratify
<function piratify at 0xb7c6b0ac>

>>> # 导入子句，使用 'as' 子句重命名方法
... # 这可以避免覆盖作用域中现有的 'convert_string'
... from convert import convert_string as convertiferize

>>> convertiferize
<function convert_string at 0xb7c0f82c>

>>> # convert 本身将 random 模块导入到其自己的命名空间
... # 因此你可以反过来从 convert 导入 random 模块！
... from convert import random

>>> random
<module 'random' from '...'>

>>> # 多个子句（包括重命名）可以用逗号分隔
>>> from convert import yarr, weightings as weightables

>>> (yarr, weightables)
(<function yarr at 0xb7c6b12c>, (0.20000000000000001, 0.29999999999999999))
```

你还可以在代码中的任何位置从模块导入。实际上，你可以在条件语句中导入；这样，在某些条件下，导入根本不会发生。但是请注意，通配符版本的导入语法（即 `from modulename import *`）只能在程序或模块的主体内使用。如果你尝试在方法中使用它，Python 会引发语法错误。

最后，所有这些 `import` 关键字的调用都依赖于内部方法 `__import__`。例如，以下两条语句是等价的（即它们在 Python 中的内部表示结构相似）：

```python
>>> import convert as foo

>>> foo = __import__('convert')
```

下载于 WoweBook.Com

### 第 11 章 ■ 使用模块和包复用代码

关于 `__import__` 参数的更多信息，高级用户可以通过内置方法 `help()` 获取。你几乎永远不需要使用 `__import__`，但一个有用的应用场景是导入一个在程序运行时才知道名称的模块。在第二个示例中，模块名称 `convert` 实际上是一个字符串，因此它可以设置为另一个变量，甚至可以根据用户输入来设置：

```python
>>> my_module_name = 'convert'

>>> foo = __import__(my_module_name)
```

## 组织模块

从广义上讲，如果你想把一个已经可以运行的程序变成模块，你不需要以不同的方式组织代码。当然，这意味着你的模块代码在语法上必须已经是正确的！然而，如果你想充分利用 Python 的模块支持，你应该在模块中遵循一些约定。

从可读性的角度来看，将任何导入语句放在模块顶部会有所帮助，这样该模块对其他代码的许多依赖关系就一目了然了。

当然，条件导入语句必须放在有条件执行它们的控制结构内部。接下来应该放置任何重要的变量，无论是用于导出还是模块内部使用。

Python 中变量命名的大多数风格约定都只是风格上的。Python 不介意你是使用驼峰命名法还是带下划线的小写字母来命名类。然而，有一个例外：Python 对以单下划线开头的模块变量的处理方式与其他模块变量略有不同。此类变量被视为仅供模块内部使用，并且不会被 `from modulename import *` 导入。但是，你可以通过指定其名称来显式导入该变量：因此这些变量被称为**弱内部变量**。

将清单 11-3 中的代码保存为 `internals.py`，然后运行其后的交互式代码。

**清单 11-3.** 弱内部变量