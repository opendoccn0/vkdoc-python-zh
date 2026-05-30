# 将管道输入的任何内容进行转换

```python
print(convert_string(sys.stdin.read()))
```

下载于 WoweBook.Com

## 第 11 章 ■ 使用模块和包复用代码

让我们运行以下命令：

```bash
% python convert.py "Hello, world."

Hello, world, me hearties!

% python convert.py example.txt

Mister Pudey, the very real problem is one of money, me hearties! Yarr, i'm afraid that the Ministry of Silly Walks is no longer getting the kind of support it needs!

Yarr, you see, there's Defence, Social Security, Health, Housing, Education, Silly Walks! They're all supposed to get the same!

% python convert.py < example.txt > example_converted.txt
```

我们将在“Python 模块内部机制”一节中讨论模块在 Python 中如何运行，以及它如何利用 `__name__` 变量来追踪代码执行时的上下文。

### 高级模块行为

现在你已经掌握了模块的基础知识，让我们来看一些稍微高级的模块主题。具体来说，我们将介绍如何重新加载模块，以便能够有效地测试它们，并了解 Python 如何在内部处理模块。

#### 动态重新加载模块的变更

当你在开发一个模块的过程中，并希望在交互式提示符下持续测试其功能的变更时，最常遇到的问题之一是：只有第一次 `import` 语句会访问该模块；后续的 `import` 语句只会获取存储在（或缓存于）Python 内存分配中的模块副本，并将其提供给你。这样做是为了加速处理跨多个相互关联模块的 `import` 语句。

然而，这种缓存机制意味着你通常会发现自己需要退出交互式提示符并重新运行，以清除 Python 内部已导入模块的缓存。不过，Python 自带的 `imp` 模块可以帮上忙：

```python
>>> import convert

>>> import imp

>>> convert.weightings

(0.20000000000000001, 0.29999999999999999)

>>> # 现在手动编辑 convert.py 中的 weightings

... # 将文件保存到磁盘并尝试再次导入

... import convert

>>> convert.weightings

(0.20000000000000001, 0.29999999999999999)

>>> # 值没有改变，因此使用 imp.reload() 强制重新加载

... imp.reload(covert)

<module 'convert' from 'convert.py'>

>>> convert.weightings

(0.10000000000000001, 0.59999999999999998)
```

下载于 WoweBook.Com

## 第 11 章 ■ 使用模块和包复用代码

`imp` 模块还提供了其他用于查找、加载和处理模块的高级功能。然而，通常你只需要使用本章前面讨论过的 `import` 关键字的变体：`imp` 暴露的功能通常只在程序执行期间模块被重新创建或重新编译时才有用。

另请注意，多次模块重新加载是累加性的：在模块中更改变量名可能会在重新加载后留下旧的变量。例如，如果你已经导入了 `convert` 模块，然后将 `convert()` 方法重命名为 `change()` 并使用 `imp.reload()`，你将看到以下行为：

```python
>>> import convert, imp

>>> convert.convert

<function convert at 0xb7c1a82c>

>>> # 将 convert() 方法重命名为 change() 并重新加载

... imp.reload(convert)

<module 'convert' from 'convert.py'>

>>> convert.change

<function change at 0xb7c6f62c>

>>> convert.convert

<function convert at 0xb7c1a82c>
```

如果你在重命名时还编辑了该方法，`convert.convert()` 仍将展现旧的功能。不过，旧的定义不会永久存储在任何地方，因此如果你重新启动交互式提示符，旧方法将会丢失。

如果你*已经*将 `convert()` 重命名为 `change()`，你可能想把它改回来，以避免在跟随本章示例时产生混淆！

### Python 模块内部机制

当你要求 Python 导入一个模块时，它会执行三个主要任务：首先，它通过查找多个特定目录在磁盘上找到模块文件。接着，它将模块加载到内存中，并将其解释为内部表示形式。最后，它执行这个表示形式。每个阶段都值得稍作解释，这样如果出现问题，你就能更清楚地了解 Python 在为你做什么。

Python 会在 `PYTHONPATH` 上的目录中找到任何模块。这与第 8 章讨论的 `PATH` 用途不同，`PATH` 告诉你的*操作系统*在哪里可以找到*可执行*文件。此外，你的系统上可能没有设置 `PYTHONPATH` 环境变量：这没关系，因为 Python 会将自己的默认值添加到路径中，这样它就能找到诸如自身标准模块之类的文件。

尝试在命令行中运行以下实验。注意，我们在下面使用 `-c` 选项运行 Python。这告诉 Python 将后面的字符串当作 Python 程序来执行。对于不想保存到文件或从交互式提示符运行的非常短的程序来说，这是一个方便的快捷方式。

```bash
% echo $PYTHONPATH # 如果未设置，则只会输出一个空的新行

% python -c "import sys; print(sys.path)"

['', '/opt/python3.0/lib/python30.zip', '/opt/python3.0/lib/python3.0',

'/opt/python3.0/lib/python3.0/plat-linux2', '/opt/python3.0/lib/python3.0/lib-dynload', '/opt/python3.0/lib/python3.0/site-packages']

% export PYTHONPATH=/home/jp:/home/jp/bin
```

下载于 WoweBook.Com

## 第 11 章 ■ 使用模块和包复用代码

```bash
% echo $PYTHONPATH

/home/jp:/home/jp/bin

% python -c "import sys; print(sys.path)"

['', '/home/jp', '/home/jp/bin', '/opt/python3.0/lib/python30.zip',

'/opt/python3.0/lib/python3.0', '/opt/python3.0/lib/python3.0/plat-linux2',

'/opt/python3.0/lib/python3.0/lib-dynload', '/opt/python3.0/lib/python3.0/site-packages']
```

当 Python 在代码中遇到 `import` 语句时，它会按列表顺序检查 `sys.path` 中的每个条目：它将从第一个与 `import` 语句匹配的模块导入。如你所见，列表总是以空字符串开头，因此 Python 总是首先在当前目录中查找。接下来在列表中的是 `PYTHONPATH` 中的冒号分隔项（如果已设置）。最后，如果在这些位置都未找到匹配项，**标准库**位置总是会被追加到列表中，因此这些库始终可供 Python 使用。然而，当前目录或 `PYTHONPATH` 上任何同名的模块都将覆盖它们。

当找到模块时，Python 解释器必须做一些工作，将你的文本转换为与 Python 代码内部表示相匹配的内容。这种编译*发生在它实际执行模块内容并暴露功能之前。由于它只需要执行一次——假设模块在 Python 执行周期内没有改变——那么它会尝试将编译后的版本保存为 `.pyc` 文件（*c* 代表 *compiled*）。*

*在跟随本章示例时，你应该已经看到过`.pyc`文件。编译后的文件是**字节码**，它是平台无关的：这意味着它们不依赖于你的操作系统。只有当你的文件位于网络共享上，或者可以被在多个操作系统下运行Python的人访问时，这才真正有用。请注意，当Python保存编译后的文件时，它只是在加速未来的编译阶段，因为它不必重新编译文件：Python的实际运行速度不会改变。反之亦然，因此如果你确实需要重新加载模块或重新编译其字节码版本，只要不频繁操作，就不会看到太大的性能影响。Python还会跟踪原始文本文件的时间戳（它将其记录在字节码中）。这样，如果你编辑了文本，Python会注意到时间戳的变化并重新编译字节码。

最后，Python实际执行你的模块。这可能会让你感到惊讶，因为你正在将模块化代码导入到你的程序中，并且你并不希望它像独立进程一样运行自身。但别担心：这是更广泛意义上的执行。当Python解释`def foo`语句或`class bar`语句时，它实际上是在执行该语句：它将方法或类定义打包成其内部表示形式，并将该包挂载到当前作用域下，分别命名为`foo`或`bar`。

这种行为的一个后果是，模块中的所有代码确实都被执行了！模块中的任何控制流、方法调用等（在类或方法定义之外）也会在此刻执行。实际上，你的模块可能需要在导入时运行一些设置任务，因此这可能是有用的行为。这就是为什么，如果你想将模块作为独立文件运行，你必须将该代码放在一个`if-else`语句中，该语句检查模块是否以`__name__ == "__main__"`方式运行。否则，`if-else`块中的代码也会在模块导入期间运行。

由于在Python中，*执行*可以意味着遵循某些控制流并向用户发送输出，也可以意味着定义新类：这对解释器来说都是一样的，重要的是要记住模块中没有任何魔法：`__name__ == "__main__"`块中没有魔法，弱内部变量中没有魔法；类或方法定义中也没有魔法。这不是魔法；这只是Python。

下载于WoweBook.Com

## 第11章 ■ 使用模块和包复用代码

### 将模块组合成包

在我们能够将模块组合成包之前，我们必须先了解什么是包，那么现在就来了解吧。

#### 理解包

看待**包**的一种方式是将其视为一个层次化的目录结构，其中可能包含非常多的`.py`文件，相似的文件位于相同的位置。另一种方式是将其视为一种便捷的方式，用于防止许多不同模块的名称在磁盘上以及导入时发生冲突。这两种方式是等价的。

例如，如果你想分发你的海盗语代码，首先你会为了方便而将`strings.py`和`convert.py`放在同一个目录中；你还会希望避免让你的代码用户遇到两个同名文件的问题。可能有人已经有一个名为`strings`的字符串格式化模块，或者可能做了大量自动图像处理并已经有一个`convert`模块。该用户不会乐意仅仅为了使用你的海盗语代码而不得不更改所有对这些模块的引用！

更准确地说，要使一组文件成为一个Python包，你需要满足以下条件：

• 一个顶级目录，加上任意子目录结构

• 你的`.py`文件位于该目录层次结构中的某个位置

• 包中每个目录下都有一个（可能为空的）名为`__init__.py`的文件

`__init__.py`文件告诉Python该目录是包的一部分，并且可以包含配置信息和方法。

#### 构建一个海盗语包

在`my_modules`中，创建一个名为`pirate`的子目录。将`strings.py`和`convert.py`放入其中，并添加一个空的`__init__.py`。然后，将当前目录更改为`my_modules`，并使用以下命令运行交互式提示符：

```python
>>> import pirate

>>> pirate

<module 'pirate' from 'pirate/__init__.py'>

>>> # 现在显式导入一个子模块

... from pirate import convert

>>> convert

<module 'pirate.convert' from 'pirate/convert.py'>

>>> # 这个子模块也会被添加到 pirate 中

... pirate.convert

<module 'pirate.convert' from 'pirate/convert.py'>

>>> # 但 strings 子模块还不存在

... dir(pirate)

['__builtins__', '__doc__', '__file__', '__name__', '__package__', '__path__',

'convert']

>>> # 如果我们也显式导入它，那么它就会出现在 pirate 中

... # 注意我们可以使用点符号直接导入它

... import pirate.strings

>>> dir(pirate)

['__builtins__', '__doc__', '__file__', '__name__', '__package__', '__path__',

'convert', 'strings']
```

从包中导入已经具有很大的灵活性。例如，使用点符号，你可以导入`pirate.strings`而不用担心`pirate.convert`中的内容。但是，如果`__init__.py`完全为空，导入子模块就会很麻烦：它们不会被隐式导入，并且`from pirate import *`什么也不做。

有两种主要方法可以使导入更容易：在`__init__.py`中运行`import`语句，以及在`__init__.py`中定义一个名为`__all__`的列表变量，该变量被解释为匹配`import *`通配符形式。这些方法通过清单11-5中`__init__.py`的示例内容以及其后交互式提示符下的示例进行了演示。

**清单11-5.** 示例`__init__.py`内容

```python
"""海盗语包"""
```