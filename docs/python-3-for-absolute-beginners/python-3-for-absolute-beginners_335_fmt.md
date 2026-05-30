# Global 意为“模块内全局”，并非真正的全局变量 `global _config`

`_config = val`

下载自 WoweBook.Com

## 第 11 章 ■ 通过模块和包复用代码

让我们来试试看：

```python
>>> from internals import *

>>> return_config()

True

>>> set_config({'foo': 'bar'})

>>> return_config()

{'foo': 'bar'}

>>> # _config 并未被导入：试试看！

... _config

Traceback (most recent call last):

File "<stdin>", line 1, in <module>

NameError: name '_config' is not defined

>>> # 在本地赋值不会改变模块变量

... _config = {'where': 'local'}

>>> return_config()

{'foo': 'bar'}

>>> # 在模块中赋值也不会改变本地变量

... set_config({'where': 'internal'})

>>> _config

{'where': 'local'}

>>> # 但如果现在显式导入它，存储的模块变量就会出现

... from internals import _config

>>> _config

{'where': 'internal'}

>>> # 这是同一个对象：在本地修改它，也会在模块中修改它

... _config['test'] = ['success']

>>> _config

{'test': ['success'], 'where': 'internal'}

>>> return_config()

{'test': ['success'], 'where': 'internal'}

>>> # 本地赋值仍然不会改变模块对象

... _config = {'new': True}

>>> return_config()

{'test': ['success'], 'where': 'internal'}

>>> # 反之亦然：set_config() 不会改变本地对象

>>> set_config({'even_newer': True})

>>> _config

{'new': True}
```

作用域的相互作用——模块内外独立的变量集合——在清单 11-3 中展示得相当复杂，但别担心：关键在于，我们可以看到 `_config` 变量隐藏在模块内部，直到我们显式导入它，你可以在自己的代码中利用这一点，将内部变量对外部世界隐藏起来。

此外，你可能注意到 Python *记住了*模块中 `_config` 的值，以至于当你最终导入它时，Python *不会*重新读取文件并判断它实际上是 `True`，而是使用已记住的值。这意味着，如果你想重新加载磁盘上文本已更改的模块内容，Python 会忽略这些更改，除非你使用本章后面介绍的高级技术。

如果你编写的内容需要其他人——或者几个月后的你自己——能够一目了然地理解，而无需阅读整个文件，那么自文档化代码就比平时更加重要。如果你在模块中，以及模块包含的类和方法中加入了文档字符串（在第 6 章中讨论过），那么任何将你的模块导入交互式提示符的人都能获得关于该模块的大量详细信息。

当我们编写 `strings.py` 和 `convert.py` 时，我们尽可能添加了文档字符串。因此，这两个模块都能在交互式提示符下生成详细的文档，如下例所示：

```python
>>> import strings

>>> help(strings)

Help on module strings:

NAME

strings - 将字符串转换为海盗语的模块

FILE

/home/jp/ch11/my_modules/strings.py

FUNCTIONS

me_hearties(str)

在简短句子的末尾追加 'me hearties!'

piratify(str)

对整个段落进行通用海盗化处理，通过感叹一切来实现！

yarr(str)

在简短句子的开头追加 'Yarr' 并进行海盗化处理 (END)
```

最后，你的模块可以包含对模块变量 `__name__` 的引用。这在第 8 章中首次讨论过，其最常见的用途是将代码放入模块中，这些代码仅在模块在命令提示符下独立执行时运行。

在 `convert.py` 的底部，添加清单 11-4 中的代码。然后，你可以通过不同的方式在命令提示符下执行整个文件，如下方输出块所示。

**清单 11-4.** 需添加到 `convert.py` 末尾的可执行代码块