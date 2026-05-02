# 20. 项目 1：即时标记

在这个项目中，你将看到如何使用 Python 出色的文本处理能力，包括使用正则表达式将纯文本文件转换为 HTML 或 XML 等语言标记的能力。如果你想在需要内容标记的系统中使用由不熟悉这些语言的人编写的文本，你需要这些技能。

如果你不精通 XML，不用担心——如果你只是对 HTML 有浅显的了解，你将在本章中做得很好。如果你需要 HTML 的介绍，你应该在网上找到大量的教程。有关 XML 使用的示例，请参阅第 22 章。

让我们先实现一个简单的原型，进行基本处理，然后扩展该程序以使标记系统更具灵活性。

## 问题是什么？

你想要给一个纯文本文件添加一些格式。假设你从某人那里得到了这个文件，他们懒得用 HTML 编写，你需要将文档用作网页。你不想手动添加所有必要的标签，而是想让你的程序自动完成。

注意

近年来，这种“纯文本标记”实际上已经变得相当普遍，这可能是由于 wiki 和博客软件的爆炸性增长，这些软件具有纯文本界面。有关更多信息，请参阅本章末尾的“进一步探索”部分。

你的任务基本上是对各种文本元素进行分类，例如标题和强调文本，并清楚地标记它们。在本文档中解决的具体问题中，你添加 HTML 标记到文本中，因此生成的文档可以在网页浏览器中显示并用作网页。然而，一旦你构建了基本引擎，就没有理由不能添加其他类型的标记（例如各种形式的 XML 或 LaTeX 标记）。在分析文本文件后，你甚至可以执行其他任务，例如提取所有标题以创建目录。

注意

LaTeX 是另一种标记系统（基于 TeX 排版程序），用于创建各种类型的技术文档。我在这里仅将其作为程序其他用途的示例。如果你想了解更多，可以访问 TeX 用户组网站[`www.tug.org`](http://www.tug.org)。

你提供的文本可能包含一些线索（例如，强调文本被标记为`*like this*`），但你可能需要一些独创性来让你的程序猜测文档的结构。

在开始编写原型之前，让我们定义一些目标。

*   输入不应需要包含人工代码或标签。

*   你应该能够处理不同的块，例如标题、段落和列表项，以及内联文本，例如强调文本或 URL。

*   虽然这个实现处理 HTML，但它应该很容易扩展到其他标记语言。

你可能无法在程序的第一版中完全达到这些目标，但这就是原型的目的。你编写原型是为了发现你原始想法中的缺陷，并更多地了解如何编写解决你问题的程序。

提示

如果你能，修改你的原始程序而不是从头开始可能是更好的主意。为了清晰起见，我在这里提供了两个完全独立的程序版本。

## 有用的工具

考虑在编写此程序时可能需要的工具。

*   你当然需要从文件中读取和写入（请参阅第 11 章），或者至少从标准输入（`sys.stdin`）读取并使用`print`输出。

*   你可能需要遍历输入的行（请参阅第 11 章）。

*   你需要一些字符串方法（请参阅第 3 章）。

*   可能你会使用一个或两个生成器（请参阅第 9 章）。

*   你可能需要`re`模块（请参阅第 10 章）。

如果你对其中任何概念感到陌生，你可能需要花点时间刷新你的记忆。



## 准备工作

在你开始编码之前，你需要一种方式来评估你的进度；你需要一个测试套件*.* 在这个项目中，一个单独的测试可能就足够了：一个测试 *文档*（纯文本格式）。列表 20-1 包含了你想要自动标记的示例文本。

```
欢迎来到全球垃圾邮件公司。
这是全球垃圾邮件公司*全球垃圾邮件*的官方网站。我们希望您在这里的停留愉快，并且尝试我们许多产品。
公司简史
全球垃圾邮件公司成立于 2000 年夏季。业务概念是利用互联网泡沫，通过群发邮件和在线销售罐头肉来赚钱。
在收到几起客户对群发邮件不满意的不满后，全球垃圾邮件公司调整了其定位，100%专注于罐头食品。如今，他们是世界上第 13,892 个在线 SPAM 供应商。
目的地
从本页你可以访问我们几个有趣的网页：
- 什么是 SPAM？（http://wwspam.fu/whatisspam）
- 他们是如何制作的？（http://wwspam.fu/howtomakeit）
- 为什么我应该吃它？（http://wwspam.fu/whyeatit）
如何联系我们
您可以通过多种方式与我们联系：打电话（555-1234），发电子邮件（wwspam@wwspam.fu）或访问我们的客户反馈页面（http://wwspam.fu/feedback）。
列表 20-1
一个示例纯文本文档（test_input.txt）
```

为了测试你的实现，只需将此文档作为输入，并在网页浏览器中查看结果，或者也许直接检查添加的标签。

注意

通常，拥有一个自动化的测试套件比手动检查测试结果要好。 (你看到任何自动化此测试的方法吗？)

## 第一次实现

你需要做的第一件事是将文本拆分成段落。从列表 20-1 可以明显看出，段落是通过一个或多个空行分隔的。比“段落”更好的词可能是“块”，因为这个名称可以应用于标题和列表项。

### 查找文本块

找到这些块的一个简单方法是在遇到空行之前收集所有遇到的行，然后返回你迄今为止收集到的行。那将是一个块。然后，你可以重新开始。你不需要收集空行，并且你不会返回空块（你遇到了多个空行）。此外，你应该确保文件的最后一行是空的；否则，你将不知道最后一个块何时结束。（当然，还有其他方法可以找到它。）

列表 20-2 展示了这种方法的实现。

```
def blocks(file_path):
    block = []
    with open(file_path, 'r') as file:
        for line in file:
            line = line.strip()
            if line:
                if not line.endswith("\n"):
                    block.append(line)
                    yield '\n'.join(block)
                    block = []
            else:
                block.append(line)
                else:
                    if block:
                        yield '\n'.join(block)
                        block = []
    Listing 20-2
    从文本文件中读取文本行的生成器（util.py）
```

`blocks` 生成器实现了所描述的方法。当一个块被产生时，其行被连接，结果字符串被清除，给你一个表示块的单一字符串，其中两端（如列表缩进或换行符）的过多空白被移除。（如果你不喜欢这种方式查找段落，我确信你可以想出几种其他方法。甚至可能很有趣，看看你能想出多少。）

**生成器**

在 Python 中，*生成器*是一种特殊的迭代器，可以用来迭代一系列值，而无需在内存中存储整个序列。这使得它在资源使用方面非常高效，尤其是在处理大型数据集时。

要创建生成器，你使用与函数定义相同的语法，但不是使用`return`关键字，而是使用`yield`。这个关键字返回一个值给调用者，并暂停函数的执行，以便可以从它停止的状态继续执行。

```
def some_generator():
    some iteration:
    yield value
```

一旦定义了生成器，它就可以在`for`循环中使用，以迭代它产生的值。

```
values = some_generator()
for value in values:
    print(value)
```

由于生成器一次产生一个值并保持状态，因此在内存使用方面比完整的值列表更高效。这在处理大型数据集时特别有益。

你还可以使用所谓的*生成器表达式*来创建生成器，这些表达式与列表推导式类似，但返回一个生成器：

```
generator_expr = (x for x in range(5))
```

**send() 方法**

Python 中的生成器支持`send`方法，允许你在生成器在`yield`命令暂停时向生成器发送一个值。这可以用来控制生成器的流程。

```
>>> def generator_with_send():
...        x = yield 1
...        yield x
>>> gen = generator_with_send()
>>> next(gen)     # 运行生成器直到第一个 yield

>>> gen.send(10)  # 向生成器发送 10 并获取第二个 yield 的结果

```

这些只是关于 Python 中生成器的一些基本概念。它们在需要处理大型数据集或想要实现懒加载迭代的情况下非常有用，即仅在需要时计算值。打开 Spyder IDE 并创建一个新的项目，例如命名为`chapt20`。在编辑器中复制列表 20-2 中的代码，并将其保存为`util.py`，这意味着你可以在程序中稍后导入这些实用生成器。以同样的方式，复制列表 20-1 中的文本，并将其保存为`test_input.txt`，如图 20-1 所示。

![](img/118156_4_En_20_Fig1_HTML.jpg)

一个屏幕截图显示了具有几个打开标签的编辑器界面，包括第 20 章、handlers dot p y、markup dot p y 和 u till dot p y。在 u till dot p y 中，有一个名为 blocks 的函数，它似乎正在处理来自文件的文本块。

图 20-1

Spyder IDE 中的 chapt20 项目

提示

从终端，你可以以后台方式启动 spyder（就像任何其他应用程序一样）。在 Windows 上，你可以使用此命令：`start /b spyder`。在 Linux 上，你可以使用`spyder &`。



### 添加一些标记

从列表 20-2 中的基本功能出发，你可以创建一个简单的标记脚本。这个程序的基本步骤如下：

1.  打印一些开始标记。

2.  对于每个块，打印在段落标签中封装的块。

3.  打印一些结束标记。

这并不难，但也不是非常有用。假设你不再将第一个块封装在段落标签中，而是将其封装在顶层标题标签（`h1`）中。此外，你将任何在星号中封装的文本替换为强调文本（使用`em`标签）。至少这有点用。给定`blocks`函数和`re.sub`，代码非常简单。请参见列表 20-3。

```
import sys, re
from util import blocks
print('...')
title = True
for block in blocks(sys.argv[1]):
block = re.sub(r'\*(.+?)\*', r'\1', block)
if title:
print('')
print(block)
print('')
title = False
else:
print('')
print(block)
print('')
print('')
```

在 Spyder 中，将列表 20-3 中的代码复制到编辑器中，并将其保存为`simple_markup.py`，添加到项目中（见图 20-1）。然而，在开始运行此程序之前，让我们再迈出一小步。我们正在向 Spyder 添加添加常规终端以及默认的 IPython 控制台的功能。这将使我们能够更好地控制我们将要使用输入和输出流执行文件。为此，你可以通过输入以下命令安装此扩展^(⁵⁰)：

```
$ pip install spyder-terminal
```

如果你重新启动 Spyder，你应该在右下角找到一个新的终端面板。通常，你可以通过菜单项查看 ➤ 面板 ➤ 终端访问它，如图 20-2 所示。

![](img/118156_4_En_20_Fig2_HTML.jpg)

一个截图显示了具有面板和工具的集成开发环境。查看菜单提供了管理面板的选项，例如编辑器、Python 控制台、变量浏览器、帮助和性能分析器。控制台显示了 Windows 命令提示符和 Python 控制台历史记录。

图 [20-2]

Spyder 终端面板

在终端中，切换到项目的当前工作目录，然后最终，你可以按照以下方式执行程序：

```
$ python simple_markup.py test_input.txt > test_output.xhtml
```

你应该会看到文件`test_output.xhtml`出现，其中包含生成的 HTML 代码。图 20-3 显示了在网页浏览器中打开时的样子。

![](img/118156_4_En_20_Fig3_HTML.jpg)

一个截图显示了包含与全球垃圾邮件相关的文本内容的文本文档。它包括有关公司、其历史、产品和联系方式的详细信息，以及提供更多信息的网页链接。

图 [20-3]

生成网页的第一尝试

虽然不太令人印象深刻，但这个原型确实执行了一些重要的任务。它将文本分成可以单独处理的块，并逐个对每个块应用过滤器（由对`re.sub`的调用组成）。这似乎是在你的最终程序中使用的好方法。

现在，如果你尝试扩展这个原型会发生什么？你可能会在`for`循环内添加检查，以查看块是否是标题、列表项或其他内容。你会添加更多的正则表达式。它可能会迅速变成一团糟。更重要的是，将很难使其输出除了 HTML 以外的任何内容；而这个项目的目标之一是使其易于添加其他输出格式。让我们假设你想要重构你的程序并对其进行一些不同的结构化。

## 第二次实现

那么，从第一次实现中你学到了什么？为了使其更易于扩展，你需要使你的程序更**模块化**（将功能划分为独立的组件）。实现模块化的方法之一是通过面向对象设计（参见第 7 章）。你需要找到一些抽象来使你的程序在复杂性增长时更容易管理。让我们首先列出一些可能的组件。

*   **解析器：** 添加一个对象来读取文本并管理其他类。

*   **规则：** 你可以为每种类型的块创建一个规则。规则应该能够检测适用的块类型并适当地格式化它。

*   **过滤器：** 使用过滤器封装一些正则表达式来处理内联元素。

*   **处理器：** 解析器使用处理器来生成输出。每个处理器可以生成不同类型的标记。

尽管这不是一个非常详细的设计，但至少它给了你一些关于如何将代码划分为更小的部分以及如何使每个部分可管理的想法。

### 处理器

让我们从处理器开始。处理器负责生成结果标记文本，但它从解析器接收详细的指令。假设它为每种块类型有一对方法：一个用于开始块，一个用于结束块。例如，它可能具有`start_paragraph`和`end_paragraph`方法来处理段落块。对于 HTML，这些可以如下实现：

```
class HTMLRenderer:
def start_paragraph(self):
print('')
def end_paragraph(self):
print('')
```

当然，你需要为其他块类型提供类似的方法。（有关`HTMLRenderer`类的完整代码，请参见本章后面的列表 20-4。）这看起来足够灵活。如果你想要其他类型的标记，你只需创建另一个具有其他开始和结束方法实现的处理器（或渲染器）。

注意

术语*处理器*（与*渲染器*等相对）被选择用来表示它处理解析器生成的调用方法（参见下一节“处理器基类”）。它不必像`HTMLRenderer`那样在某种标记语言中渲染文本。在 XML 解析方案 SAX 中，也使用了类似的处理器机制，这在第 21 章中解释。

你如何处理正则表达式？你可能还记得，`re.sub`函数可以将其第二个参数（替换）接受为一个函数。这个函数使用`match`对象调用，并将其返回值插入到文本中。这与之前讨论的处理器哲学非常吻合——你只需让处理器实现替换方法。例如，强调可以这样处理：

```
def sub_emphasis(self, match):
return '{}'.format(match.group(1))
```

如果你不理解`group`方法的作用，也许你应该再次查看第 10 章中描述的`re`模块。

除了`start`、`end`和`sub`方法之外，我们还将有一个名为`feed`的方法，我们使用它将实际文本馈送到处理器。在你的简单 HTML 渲染器中，让我们这样实现它：

```
def feed(self, data):
print(data)
```



### 一个处理器超类

为了提高灵活性，让我们添加一个`Handler`类，它将成为你处理器的超类，并负责一些管理细节。有时，您可能不需要通过完整名称（例如，`start_paragraph`）来调用方法，而是将块类型作为字符串（例如，`'paragraph'`）处理，并将这些提供给处理器。您可以通过添加一些通用方法来实现这一点，例如`start(type)`、`end(type)`和`sub(type)`。此外，您可以让`start`、`end`和`sub`检查相应的（例如，`start('paragraph')`的`start_paragraph`）方法是否真的实现了，如果没有找到这样的方法，则不执行任何操作。以下是一个`Handler`类的实现示例。（此代码来自稍后显示的模块`handlers`，见列表 20-4。）

```
class Handler:
def callback(self, prefix, name, *args):
    method = getattr(self, prefix + name, None)
    if callable(method): return method(*args)
def start(self, name):
    self.callback('start_', name)
def end(self, name):
    self.callback('end_', name)
def sub(self, name):
    def substitution(match):
        result = self.callback('sub_', name, match)
        if result is None: match.group(0)
        return result
    return substitution
```

这段代码中有几个地方需要解释。

*   `callback`方法负责根据前缀（例如，`'start_'`）和名称（例如，`'paragraph'`）找到正确的方法（例如，`start_paragraph`）。它通过使用`getattr`并设置`None`作为默认值来执行其任务。如果`getattr`返回的对象是可调用的，则使用提供的任何附加参数调用它。因此，例如，调用`handler.callback('start_', 'paragraph')`将调用存在的情况下`handler.start_paragraph`方法，不提供任何参数。

*   `start`和`end`方法只是调用`callback`的辅助方法，分别使用相应的`start_`和`end_`前缀。

*   `sub`方法略有不同。它不直接调用`callback`，而是返回一个新的函数，该函数用作`re.sub`（这是为什么它只接受一个匹配对象作为其唯一参数）中的替换函数。

让我们考虑一个例子。假设`HTMLRenderer`是`Handler`的一个子类，并且它实现了上一节中描述的方法`sub_emphasis`（有关`handlers.py`中实际代码的详细信息，请参阅列表 20-4）。假设你有一个名为`handler`的`HTMLRenderer`实例。

```
>>> from handlers import HTMLRenderer
>>> handler = HTMLRenderer()
```

那么`handler.sub('emphasis')`会做什么呢？

```
>>> handler.sub('emphasis')

```

它返回一个函数（`substitution`），当你调用它时，基本上会调用`handler.sub_emphasis`方法。这意味着您可以在`re.sub`语句中使用此函数：

```
>>> import re
>>> re.sub(r'\*(.+?)\*', handler.sub('emphasis'), 'This *is* a test')
'This is a test'
```

神奇！（正则表达式匹配由星号括起来的文本出现，我将在稍后讨论。）但为什么要这样做呢？为什么不直接使用`r'<em>\1</em>'`，就像简单版本一样？因为那样，您就会承诺使用`em`标签，但您希望处理器能够决定使用哪种标记。例如，如果您的处理器是一个（假设的）`LaTeXRenderer`，您可能会得到完全不同的结果。

```
>> re.sub(r'\*(.+?)\*', handler.sub('emphasis'), 'This *is* a test')
'This \\emph{is} a test'
```

标记已经更改，但代码没有更改。

我们还有一个后备方案，以防没有实现替换。`callback`方法尝试找到一个合适的`sub_something`方法，但如果找不到，则返回`None`。因为您的函数是`re.sub`的替换函数，您*不*希望它返回`None`。相反，如果没有找到替换方法，您只需返回原始匹配项而不进行任何修改。如果回调返回`None`，则`substitution`（在`sub`内部）返回原始匹配文本（`match.group(0)`）。

### 规则

现在，您已经使处理器非常灵活和可扩展，是时候转向解析（原始文本的解释）了。不要像简单标记程序那样使用一个包含各种条件和操作的庞大`if`语句，而是让我们将规则作为单独的对象类型。

规则由主程序（解析器）使用，它必须确定适用于给定块的规则，然后让每个规则执行所需的转换。换句话说，规则必须能够执行以下操作：

*   识别适用于其的块（*条件*）

*   转换块（*操作*）

因此，每个规则对象必须有两个方法：`condition`和`action`。

`condition`方法只需要一个参数：相关的块。它应该返回一个布尔值，指示规则是否适用于给定的块。

提示

对于复杂的规则解析，您可能希望给规则对象提供一些状态变量，以便它了解到目前为止发生了什么，或者哪些其他规则已被应用或未应用。

`action`方法也需要块作为参数，但为了能够影响输出，它还必须能够访问处理器对象。

在许多情况下，可能只有一个规则适用；也就是说，如果您发现使用了标题规则（表示该块是标题），则不应尝试使用段落规则。这种简单实现的示例可以是解析器逐个尝试规则，一旦触发其中一个规则，就停止处理该块。这在一般情况下是可行的，但如您将看到的，有时一个规则可能不会阻止其他规则的执行。因此，我们向我们的`action`方法添加了另一项功能：它返回一个布尔值，指示是否应停止当前块的规则处理。（您也可以使用异常来完成此操作，类似于迭代器的`StopIteration`机制。）

标题规则的伪代码可能如下所示：

```
class HeadlineRule:
def condition(self, block):
    if the block fits the definition of a headline, return True;
    otherwise, return False.
def action(self, block, handler):
    call methods such as handler.start('headline'), handler.feed(block) and
    handler.end('headline').
    because we don't want to attempt to use any other rules,
    return True, which will end the rule processing for this block.
```

### 规则超类

尽管您不一定需要一个共同的规则超类，但许多规则可能共享相同的一般操作——调用处理器的`start`、`feed`和`end`方法，并使用适当类型字符串作为参数，然后返回`True`（以停止规则处理）。假设所有子类都有一个名为`type`的属性，其中包含此类型名称作为字符串，您可以根据以下代码实现超类。（`Rule`类位于`rules`模块中；完整的代码将在稍后列表 20-5 中显示。）

```
class Rule:
def action(self, block, handler):
    handler.start(self.type)
    handler.feed(block)
    handler.end(self.type)
    return True
```

`condition`方法由每个子类负责。`Rule`类及其子类位于`rules`模块中。

### 过滤器

您不需要为过滤器创建一个单独的类。给定`Handler`类的`sub`方法，每个过滤器都可以用一个正则表达式和一个名称（例如，`emphasis`或`url`）表示。您将在下一节中看到如何处理解析器。




### 解析器

我们已经来到了应用程序的核心：`Parser` 类。它使用处理程序和一组规则和过滤器将纯文本文件转换为标记文件——在这个特定案例中，是一个 HTML 文件。它需要哪些方法？它需要一个构造函数来设置一切，一个添加规则的方法，一个添加过滤器的方法，以及一个解析给定文件的方法。

以下是对 `Parser` 类的代码（来自列表 20-6，本章后面将详细介绍 `markup.py`）：

```
class Parser:
"""
一个解析器读取文本文件，应用规则并控制处理程序。
"""
def __init__ (self, handler):
self.handler = handler
self.rules = []
self.filters = []
def add_rule(self, rule):
self.rules.append(rule)
def add_filter(self, pattern, name):
def filter(block, handler):
return re.sub(pattern, handler.sub(name), block)
self.filters.append(filter)
def parse(self, file):
self.handler.start('document')
for block in blocks(file):
for filter in self.filters:
block = filter(block, self.handler)
for rule in self.rules:
if rule.condition(block):
last = rule.action(block, self.handler)
if last: break
self.handler.end('document')
```

尽管这个类中有很多东西需要消化，但其中大部分并不复杂。构造函数只是将提供的处理程序分配给实例变量（属性），然后初始化两个列表：一个是规则列表，另一个是过滤器列表。`add_rule` 方法将规则添加到规则列表中。然而，`add_filter` 方法却做了一些更多的工作。像 `add_rule` 一样，它将过滤器添加到过滤器列表中，但在这样做之前，它创建了那个过滤器。过滤器只是一个函数，它使用适当的正则表达式（模式）应用 `re.sub`，并使用处理程序的替换，通过 `handler.sub(name)` 访问。

`parse` 方法虽然看起来可能有点复杂，但可能是最容易实现的方法，因为它只是做了你一直计划要做的事情。它首先在处理程序上调用 `start('document')`，然后调用 `end('document')` 结束。在这两个调用之间，它遍历文本文件中的所有块。对于每个块，它应用过滤器和规则。应用过滤器只是调用带有块和处理程序作为参数的 `filter` 函数，并将块变量重新绑定到结果，如下所示：

```
block = filter(block, self.handler)
```

这使得每个过滤器都能完成其工作，即用标记文本（如将 `*this*` 替换为 `<em>this</em>`）替换文本的一部分。

规则循环中还有一些更复杂的逻辑。对于每个规则，都有一个 `if` 语句，通过调用 `rule.condition(block)` 检查规则是否适用。如果规则适用，则使用块和处理程序作为参数调用 `rule.action`。记住，`action` 方法返回一个布尔值，指示是否完成该块的规则应用。完成规则应用是通过将变量 `last` 设置为 `action` 的返回值，然后有条件地跳出 `for` 循环来完成的。

```
if last: break
```

注意

您可以将这两个语句合并为一个，消除 `last` 变量。

`if rule.action(block, self.handler): break`

是否这样做在很大程度上取决于个人喜好。删除临时变量可以使代码更简单，但保留它可以清楚地标记返回值。

### 构建规则和过滤器

现在您已经有了所有需要的工具，但您还没有创建任何特定的规则或过滤器。您之前编写的代码背后的动机是使规则和过滤器尽可能灵活，就像处理程序一样。您可以编写几个独立的规则和过滤器，并通过 `add_rule` 和 `add_filter` 方法将它们添加到解析器中，确保在处理程序中实现适当的方法。

复杂的规则集可以使处理复杂的文档成为可能。然而，让我们现在保持简单。让我们创建一个标题规则，一个其他标题规则，一个列表项规则。因为列表项应该作为一个列表整体处理，所以您将创建一个单独的列表规则，它处理整个列表。最后，您可以创建一个默认规则用于段落，它覆盖了之前规则未处理的所有块。

我们可以用非正式的术语指定规则如下：

*   标题是一个只包含一行，长度不超过 70 个字符的块。如果块以冒号结尾，则不是标题。

*   标题是文档中的第一个块，前提是它是一个标题。

*   列表项是一个以破折号开头的块。

*   列表在非列表项块和随后的列表项块之间开始，在列表项和随后的非列表项块之间结束。

这些规则遵循了我对文本文档结构的某些直觉。您对这一点（以及您的文本文档）的看法可能不同。此外，规则有弱点（例如，如果文档以列表项结束会发生什么？）。请随意改进它们。规则的完整源代码将在后面的列表 20-5（`rules.py`，它还包含基本的 `Rule` 类）中显示。让我们从标题规则开始：

```
class HeadingRule(Rule):
"""
标题是一行，长度最多 70 个字符，且不以冒号结尾。
"""
type = 'heading'
def condition(self, block):
return not '\n' in block and len(block) <= 70 and not block[-1] == ':'
```

属性 `type` 已设置为字符串 `'heading'`，它由 `Rule` 继承的 `action` 方法使用。条件只是检查块不包含换行符（`\n`），其长度不超过 70，并且最后一个字符不是冒号。

标题规则与标题规则类似，但只适用于第一个块。在那之后，它忽略所有块，因为其属性 `first` 已设置为 `False`。

```
class TitleRule(HeadingRule):
"""
标题是文档中的第一个块，前提是它是一个标题。
"""
type = 'title'
first = True
def condition(self, block):
if not self.first: return False
self.first = False
return HeadingRule.condition(self, block)
```

列表项规则的条件是前面说明的直接实现。

```
class ListItemRule(Rule):
"""
列表项是一个以破折号开头的段落。作为格式的一部分，破折号将被删除。
"""
type = 'listitem'
def condition(self, block):
return block[0] == '-'
def action(self, block, handler):
handler.start(self.type)
handler.feed(block[1:].strip())
handler.end(self.type)
return True
```

它的动作是对 `Rule` 中的动作的重新实现。唯一的区别是它从块中删除第一个字符（破折号）并从剩余文本中删除多余的空白。标记提供了自己的“列表项目符号”，因此您不再需要破折号。

到目前为止，所有规则动作都返回 `True`。列表规则不返回 `True`，因为它在遇到非列表项块之后的列表项或遇到列表项之后的非列表项块时被触发。因为它实际上并没有标记这些块，只是指示列表的开始和结束（一组列表项），因此您不希望停止规则处理——所以它返回 `False`。



```
class ListRule(ListItemRule):
"""
一个列表从非列表项的块开始，并在随后的列表项之后结束。
"""
type = 'list'
inside = False
def condition(self, block):
return True
def action(self, block, handler):
if not self.inside and ListItemRule.condition(self, block):
handler.start(self.type)
self.inside = True
elif self.inside and not ListItemRule.condition(self, block):
handler.end(self.type)
self.inside = False
return False
```

The list rule might require some further explanation. Its condition is always true because you want to examine all blocks. In the action method, you have two alternatives that may lead to action.

*   如果属性 `inside`（表示解析器是否当前位于列表中）为假（如初始状态），并且列表项规则的条件为真，则你刚刚进入了一个列表。调用处理器的适当 `start` 方法，并将 `inside` 属性设置为 `True`。

*   相反，如果 `inside` 为真且列表项规则的条件为假，则你刚刚离开了一个列表。调用处理器的适当 `end` 方法，并将 `inside` 属性设置为 `False`。

在此处理之后，函数返回 `False` 以允许规则处理继续。（这意味着，当然，规则的顺序至关重要。）

最后的规则是 `ParagraphRule`。其条件始终为真，因为它是一个“默认”规则。它作为规则列表的最后一个元素添加，处理所有其他规则未处理的块。

```
class ParagraphRule(Rule):
"""
一个段落只是一个没有被其他规则覆盖的块。
"""
type = 'paragraph'
def condition(self, block):
return True
```

过滤器只是正则表达式。让我们添加三个过滤器：一个用于强调，一个用于网址，一个用于电子邮件地址。让我们使用以下三个正则表达式：

```
r'\*(.+?)\*'
r'(http://[\.a-zA-Z/]+)'
r'([\.a-zA-Z]+@[\.a-zA-Z]+[a-zA-Z]+)'
```

第一个模式（强调）匹配一个星号后跟一个或多个任意字符（尽可能少地匹配，因此使用问号），然后是另一个星号。第二个模式（URLs）匹配字符串 `'http://'`（在这里，你可以添加更多协议）后跟一个或多个字符，这些字符是点、字母或斜杠。（此模式不会匹配所有合法的 URL—请随意改进它。）最后，电子邮件模式匹配一系列字母和点，后面跟着一个符号（`@`），然后是更多字母和点，最后是一系列字母，确保不以点结尾。（同样，请随意改进它。）

### 将所有内容组合在一起

你现在只需要创建一个 `Parser` 对象，并添加相关的规则和过滤器。让我们通过创建一个在构造函数中初始化的 `Parser` 子类来实现这一点。然后，让我们使用它来解析 `sys.stdin`。最终的程序如列表 20-4 通过 20-6 所示。（这些列表依赖于列表 20-2 中的实用代码。）

```
import sys, re
from handlers import *
from util import blocks
from rules import *
class Parser:
"""
解析器读取文本文件，应用规则并控制处理器。
"""
def __init__(self, handler):
self.handler = handler
self.rules = []
self.filters = []
def add_rule(self, rule):
self.rules.append(rule)
def add_filter(self, pattern, name):
def filter(block, handler):
return re.sub(pattern, handler.sub(name), block)
self.filters.append(filter)
def parse(self, file):
self.handler.start('document')
for block in blocks(file):
for f in self.filters:
block = f(block, self.handler)
for rule in self.rules:
if rule.condition(block):
last = rule.action(block,
self.handler)
if last: break
self.handler.end('document')
class BasicTextParser(Parser):
"""
一个特定的解析器，它在构造函数中添加规则和过滤器。
"""
def __init__(self, handler):
Parser.__init__(self, handler)
self.add_rule(ListRule())
self.add_rule(ListItemRule())
self.add_rule(TitleRule())
self.add_rule(HeadingRule())
self.add_rule(ParagraphRule())
self.add_filter(r'\*(.+?)\*', 'emphasis')
self.add_filter(r'(http://[\.a-zA-Z/]+)', 'url')
self.add_filter(r'([\.a-zA-Z]+@[\.a-zA-Z]+[a-zA-Z]+)', 'mail')
handler = HTMLRenderer()
parser = BasicTextParser(handler)
parser.parse(sys.argv[1])
Listing 20-6
主程序（markup.py）
```

```
class Rule:
"""
所有规则的基础类。
"""
def action(self, block, handler):
handler.start(self.type)
handler.feed(block)
handler.end(self.type)
return True
class HeadingRule(Rule):
"""
一个标题是一行最多 70 个字符，且不以冒号结尾的行。
"""
type = 'heading'
def condition(self, block):
return not '\n' in block and len(block) <= 70 and not block[-1] == ':'
class TitleRule(HeadingRule):
"""
标题是文档中的第一个块，前提是它是一个标题。
"""
type = 'title'
first = True
def condition(self, block):
if not self.first: return False
self.first = False
return HeadingRule.condition(self, block)
class ListItemRule(Rule):
"""
列表项是一个以破折号开始的段落。作为格式的一部分，破折号被移除。
"""
type = 'listitem'
def condition(self, block):
return block[0] == '-'
def action(self, block, handler):
handler.start(self.type)
handler.feed(block[1:].strip())
handler.end(self.type)
return True
class ListRule(ListItemRule):
"""
列表从非列表项的块开始，并在随后的列表项之后结束。
"""
type = 'list'
inside = False
def condition(self, block):
return True
def action(self, block, handler):
if not self.inside and ListItemRule.condition(self, block):
handler.start(self.type)
self.inside = True
elif self.inside and not ListItemRule.condition(self, block):
handler.end(self.type)
self.inside = False
return False
class ParagraphRule(Rule):
"""
一个段落只是一个没有被其他规则覆盖的块。
"""
type = 'paragraph'
def condition(self, block):
return True
```
Listing 20-5
规则（rules.py）
```



```
class Handler:
"""
一个处理从解析器接收方法调用的对象。
解析器在每个块的开始处将调用 start()和 end()方法，并传递适当的块名称作为参数。
sub()方法将用于正则表达式替换。当使用类似于'emphasis'的名称调用时，它将返回一个适当的替换函数。
"""
def callback(self, prefix, name, *args):
    method = getattr(self, prefix + name, None)
    if callable(method): return method(*args)
def start(self, name):
    self.callback('start_', name)
def end(self, name):
    self.callback('end_', name)
def sub(self, name):
    def substitution(match):
        result = self.callback('sub_', name, match)
        if result is None: match.group(0)
        return result
    return substitution
class HTMLRenderer(Handler):
"""
用于渲染 HTML 的特定处理程序。
HTMLRenderer 中的方法通过超类 Handler 的 start()、end()和 sub()方法访问。它们实现了 HTML 文档中使用的标记的基本功能。
"""
def start_document(self):
print('...')
def end_document(self):
print('')
def start_paragraph(self):
print('')
def end_paragraph(self):
print('')
def start_heading(self):
print('')
def end_heading(self):
print('')
def start_list(self):
print('')
def end_list(self):
print('')
def start_listitem(self):
print('')
def end_listitem(self):
print('')
def start_title(self):
print('')
def end_title(self):
print('')
def sub_emphasis(self, match):
return '{}'.format(match.group(1))
def sub_url(self, match):
return '{}'.format(match.group(1), match.group(1))
def sub_mail(self, match):
return '{}'.format(match.group(1), match.group(1))
def feed(self, data):
print(data)
Listing 20-4
The Handlers (handlers.py)
```
将上述代码从这些列表中保存到`chapt20`项目目录中相应的文件中。然后在终端中运行以下命令：

```
$ python markup.py test_input.txt > test_output.xhtml
```

您可以在图 20-4 中看到程序在示例文本上运行的结果。

![](img/118156_4_En_20_Fig4_HTML.jpg)

一个屏幕截图显示了一个包含与世界范围内的垃圾邮件公司相关的内容的文本文档。它包括有关公司历史、产品和联系方式的详细信息，以及提供更多信息的各种网页链接。

图 20-4

生成网页的第二次尝试

第二次实现显然比第一个版本更复杂、更广泛。增加的复杂性是值得的，因为生成的程序更加灵活和可扩展。适应新的输入和输出格式仅仅是子类化和初始化现有类的问题，而不是从头开始重写一切，就像您在第一个原型中必须做的那样。

## 进一步探索

该程序有几种可能的扩展。以下是一些可能性：

*   添加对表格的支持。找到所有对齐的左单词边框并将块拆分为列。

*   添加将所有大写单词解释为强调的支持。（为了正确执行此操作，您需要考虑首字母缩略词、标点符号、名称和其他大写单词。）

*   添加对 LaTeX 输出的支持。

*   编写一个执行除标记之外的操作的处理程序。也许编写一个以某种方式分析文档的处理程序。

*   创建一个脚本来自动将目录中的所有文本文件转换为 HTML 文件。

*   查看一些现有的纯文本格式，例如 Markdown、reStructuredText 或维基百科中使用的格式。

### 接下来是什么？

经过这个艰巨（但理想上是有用的）项目后，是时候换换节奏了。在下一章中，我们将使用具有结构化标记的文件作为我们的*输入*来生成一个整个网站，从一个单一的 XML 文件中！

脚注 1

# 21. 项目 2：适用于所有场合的 XML

在第 11 章和项目 1 中简要提到了 XML。现在，是时候更详细地研究它了。在这个项目中，您将看到 XML 可以用来表示许多种类的数据，以及如何使用简单 XML API（SAX）处理 XML 文件。这个项目的目标是生成一个完整的网站，该网站由一个描述各种网页和目录的单一 XML 文件生成。

在本章中，我假设您知道 XML 是什么以及如何编写它。如果您了解一些 HTML，您已经熟悉了基础知识。XML 实际上不是一个特定的语言（如 HTML），而是一组定义*类别*语言的规则。基本上，您仍然以与 HTML 相同的方式编写标签，但在 XML 中，您可以自己发明标签名称。这样的特定标签名称集及其结构关系可以在*文档类型定义*或*XML 模式*中描述——这里不会讨论这些。

有关 XML 的简要描述，请参阅万维网联盟（W3C）的“XML 10 点”（`https://`[`www.w3.org/XML/1999/XML-in-10-points-19990327`](http://www.w3.org/XML/1999/XML-in-10-points-19990327)）。更详细的教程可以在 W3Schools 网站上找到（[`http://www.w3schools.com/xml`](http://www.w3schools.com/xml)）。有关 SAX 的更多信息，请参阅官方 SAX 网站（[`http://www.saxproject.org`](http://www.saxproject.org)）。
```



## 问题是什么？

在这个项目中，你将面临的一般问题是解析（读取和处理）XML 文件。因为你可以使用 XML 来表示几乎所有的事物，并且在解析时可以随心所欲地处理数据，所以应用范围非常广泛（正如本章标题所示）。本章要解决的具体问题是，从一个包含网站结构和每个页面基本内容的单个 XML 文件中生成一个完整的网站。

在继续这个项目之前，我建议你花几分钟时间了解一下 XML 及其应用。这可能会让你更好地理解在什么情况下它可能是一个有用的文件格式，在什么情况下可能会过度。毕竟，当只需要纯文本文件时，它们完全可以胜任。

你说了什么？

你可能对使用 XML 能真正表示什么持怀疑态度。好吧，让我给你举几个它的用例：

*   为普通文档处理标记文本——例如，以 XHTML（`http://`[`www.w3.org/TR/xhtml1`](http://www.w3.org/TR/xhtml1)）或 DocBook XML（[`http://www.docbook.org`](http://www.docbook.org)）的形式

*   表示音乐（[`https://www.musicxml.com/`](https://www.musicxml.com/]）

*   表示人类情绪、情感和性格特征（[`http://xml.coverpages.org/humanML.xhtml`](http://xml.coverpages.org/humanML.xhtml]）

*   描述任何物理对象（[`http://xml.coverpages.org/pml-ons.xhtml`](http://xml.coverpages.org/pml-ons.xhtml]”）

*   在网络上调用 Python 方法（使用 XML-RPC，在第 27 章中演示）

在 XML Cover Pages（[`http://xml.coverpages.org/xml.xhtml#applications`](http://xml.coverpages.org/xml.xhtml#applications)）上可以找到 XML 现有应用的样本。

让我们为这个项目定义具体的目标。

*   整个网站应该由一个单一的 XML 文件描述，该文件应包含有关单个网页和目录的信息。

*   程序应根据需要创建目录和网页。

*   应该很容易更改整个网站的一般设计，并使用新设计重新生成所有页面。

最后这一点可能足以使一切变得值得，但还有其他好处。通过将所有内容放在一个单一的 XML 文件中，你可以轻松编写其他程序，这些程序使用相同的 XML 处理技术来提取各种类型的信息，例如目录、自定义搜索引擎的索引等。即使你不使用它来创建网站，你也可以用它来创建基于 HTML 的幻灯片演示（或者，通过使用像 ReportLab 这样的工具，如前一章所述，你甚至可以创建 PDF 幻灯片演示）。

## 有用的工具

Python 有一些内置的 XML 支持，但如果你使用的是旧版本，你可能需要自己安装一些额外的组件。在这个项目中，你需要一个功能正常的 SAX 解析器。为了检查你是否有一个可用的 SAX 解析器，尝试执行以下操作：

```
>>> from xml.sax import make_parser
>>> parser = make_parser()
```

在执行此操作时，很可能会不会抛出任何异常。在这种情况下，你已经准备就绪，可以继续到“准备”部分。

提示

有很多 Python 的 XML 工具。一个非常有意思的“标准”PyXML 框架的替代方案是 Fredrik Lundh 的 ElementTree（以及 C 实现，cElementTree），它也包含在 Python 标准库的最近版本中，在包`xml.etree`中。它非常强大且易于使用，如果你认真考虑在 Python 中使用 XML，那么它绝对值得一看。

如果你遇到异常，你必须安装 PyXML；网络搜索应该能指引你找到正确的方向（除非你的 Python 版本非常古老，尽管它应该自带 XML 支持）。

## 准备

在编写处理你的 XML 文件的程序之前，你必须设计你的 XML 格式。你需要哪些标签，它们应该有什么属性，哪些标签应该放在哪里？为了找出这些，让我们首先考虑你希望你的格式描述的内容。

主要概念是网站、目录、页面、名称、标题和内容。

*   你不会存储有关网站本身的任何信息，所以*网站*只是包含所有文件和目录的最高级元素。

*   一个*目录*主要是文件和其他目录的容器。

*   一个*页面*是一个单独的网页。

*   目录和网页都需要*名称*。这些将被用作目录名和文件名，它们将出现在文件系统和相应的 URL 中。

*   每个网页都应该有一个*标题*（与它的文件名不同）。

*   每个网页还将有一些*内容*。我们在这里将使用纯 XHTML 来表示内容。这样，我们就可以简单地将其传递到最终的网页中，让浏览器进行解释。

简而言之，你的文档将包含一个单一的`website`元素，其中包含多个`directory`和`page`元素，每个目录元素可以包含更多的页面和目录。`directory`和`page`元素将有一个名为`name`的属性，其中包含它们的名称。此外，`page`标签有一个`title`属性。`page`元素包含 XHTML 代码（与 XHTML `body`标签内找到的类型相同）。列表 21-1 显示了一个示例文件。

```
欢迎来到我的主页
Hi, there. My name is Mr. Gumby, and this is my home page.
Here are some of my interests:

Shouting
Sleeping
Eating

Mr. Gumby's Shouting Page
...

Mr. Gumby's Sleeping Page
...

Mr. Gumby's Eating Page
...

列表 21-1
一个简单的网站表示为 XML 文件（website.xml）
```

打开 Spyder 并创建一个名为，例如，`chapt21`的新项目。

## 第一次实现

到目前为止，我们还没有查看 XML 解析的工作方式。我们在这里使用的方法（称为 SAX）包括编写一组事件处理器（就像在 GUI 编程中一样），然后让现有的 XML 解析器在读取 XML 文档时调用这些处理器。

关于 DOM？

在 Python（以及其他编程语言）中处理 XML 有两种常见方法：SAX 和文档对象模型（DOM）。SAX 解析器遍历 XML 文件，并告诉你它看到了什么（文本、标签和属性），一次只存储文档的一小部分。这使得 SAX 简单、快速且内存高效，这就是为什么我选择在本章中使用它。DOM 采用另一种方法：它构建一个数据结构（*文档树*），它表示整个文档。这较慢且需要更多的内存，但如果你想操纵文档的结构，例如，它可能是有用的。



### 创建简单的内容处理器

在用 SAX 解析时，有几种事件类型可用，但让我们限制自己使用三种：元素开始（打开标签的出现）、元素结束（关闭标签的出现）和纯文本（字符）。为了解析 XML 文件，让我们使用`xml.sax`模块中的`parse`函数。这个函数负责读取文件并生成事件，但在生成这些事件时，它需要一些事件处理器来调用。这些事件处理器将被实现为内容处理器对象的**方法**。您将继承自`xml.sax.handler`模块中的`ContentHandler`类，因为它实现了所有必要的事件处理器（作为没有效果的占位操作），并且您可以仅覆盖您需要的那些。

让我们从一个最小的 XML 解析器开始（假设您的 XML 文件名为`website.xml`）。

```
from xml.sax.handler import ContentHandler
from xml.sax import parse
class TestHandler(ContentHandler): pass
parse('website.xml', TestHandler())
```

如果您执行此程序（例如，在 Spyder 中的 IPython 控制台中，如图 21-1 所示），似乎没有发生任何事情，但您也不应该收到任何错误消息。在幕后，XML 文件被解析，默认事件处理器被调用，但由于它们没有做任何事情，您不会看到任何输出。

![](img/118156_4_En_21_Fig1_HTML.jpg)

Python 控制台窗口中的 XML 代码截图。下面的代码解析了一个测试处理器类。

图 21-1

在 IPython 控制台中尝试代码

让我们尝试一个简单的扩展。将以下方法添加到`TestHandler`类中：

```
class TestHandler(ContentHandler):
def startElement(self, name, attrs):
print(name, attrs.keys())
```

这覆盖了默认的`startElement`事件处理器。参数是相关的标签名及其属性（保存在一个类似字典的对象中）。如果您再次运行程序（使用列表 21-1 中的`website.xml`），您将得到图 21-2 中所示的结果。

![](img/118156_4_En_21_Fig2_HTML.jpg)

Python 控制台窗口中的 XML 代码截图。给出了一个测试处理器类，其中包含打印标签名和属性键的命令。

图 21-2

解析 XML 文件的结果

这样做的原理应该很清楚。除了`startElement`之外，我们还将使用`endElement`（它只接受一个标签名作为其参数）和`characters`（它接受一个字符串作为其参数）。

列表 21-2 提供了一个示例，它使用这三种方法构建网站文件的标题（`h1`元素）列表。在 Spyder 中将代码保存为`chapt21`项目中的`xmlparser.py`。

```
from xml.sax.handler import ContentHandler
from xml.sax import parse
class HeadlineHandler(ContentHandler):
in_headline = False
def __init__(self, headlines):
super().__init__()
self.headlines = headlines
self.data = []
def startElement(self, name, attrs):
if name == 'h1':
self.in_headline = True
def endElement(self, name):
if name == 'h1':
text = ''.join(self.data)
self.data = []
self.headlines.append(text)
self.in_headline = False
def characters(self, string):
if self.in_headline:
self.data.append(string)
headlines = []
parse('website.xml', HeadlineHandler(headlines))
print('以下元素被找到：')
for h in headlines:
print(h)
```

请注意，`HeadlineHandler`跟踪它是否正在解析位于一对`h1`标签内的文本。这是通过在`startElement`找到`h1`标签时将`self.in_headline`设置为`True`，并在`endElement`找到`h1`标签时将其设置为`False`来实现的。当解析器找到一些文本时，`characters`方法会自动调用。只要解析器在两个`h1`标签之间（`self.in_headline`为`True`），`characters`就会将字符串（可能是标签之间的文本的一部分）追加到`self.data`，这是一个字符串列表。将这些文本片段连接起来，将它们追加到`self.headlines`（作为一个单独的字符串），并将`self.data`重置为空列表的任务也落在`endElement`上。这种通用方法（使用布尔变量来指示您是否正在“内部”给定标签类型）在 SAX 编程中相当常见。

再次运行此程序（再次使用列表 21-1 中的`website.xml`文件），您将得到图 21-3 中所示的结果。

![](img/118156_4_En_21_Fig3_HTML.jpg)

程序输出的 5 行。找到的元素被列出。第二行是“欢迎来到我的主页”。第 3 到 5 行列出 Gumby 先生的页面。

图 21-3

xmlparser 程序的结果



### 创建 HTML 页面

现在你已经准备好制作原型了。目前，让我们忽略目录，专注于创建 HTML 页面。你需要创建一个稍微装饰过的事件处理器，它执行以下操作：

*   在每个 `page` 元素的开始处，使用给定的名称打开一个新文件，并将适当的 HTML 标题写入其中

*   在每个 `page` 元素的末尾，将适当的 HTML 页脚写入文件，并关闭它

*   在 `page` 元素内部，遍历所有标签和字符而不修改它们（按原样写入文件）

*   在不在 `page` 元素内部时，忽略所有标签（如 `website` 和 `directory`）

大部分内容都很直接（至少如果你对 HTML 文档的结构有点了解的话）。然而，有两个问题可能并不完全明显。

*   你不能简单地“传递”标签（直接将它们写入你正在构建的 HTML 文件中），因为你只给出了它们的名称（以及可能的一些属性）。你必须自己重新构造标签（包括尖括号等）。

*   SAX 本身没有提供任何方法让你知道你是否目前“在”一个 `page` 元素内部。

你必须自己跟踪这类事情（就像你在 `HeadlineHandler` 示例中所做的那样）。对于这个项目，你只对是否传递标签和字符感兴趣，所以你会使用一个名为 `passthrough` 的布尔变量，你将在进入和离开页面时更新它。

参见列表 21-3 中的简单程序的代码。将其添加到 Spyder 项目中作为 `pagemaker.py`。

```
from xml.sax.handler import ContentHandler
from xml.sax import parse
class PageMaker(ContentHandler):
passthrough = False
def startElement(self, name, attrs):
if name == 'page':
self.passthrough = True
self.out = open(attrs['name'] + '.xhtml', 'w')
self.out.write('\n')
self.out.write('{}\n'.format(attrs['title']))
self.out.write('\n')
elif self.passthrough:
self.out.write('')
def endElement(self, name):
if name == 'page':
self.passthrough = False
self.out.write('\n\n')
self.out.close()
elif self.passthrough:
self.out.write(''.format(name))
def characters(self, chars):
if self.passthrough: self.out.write(chars)
parse('website.xml', PageMaker())
Listing 21-3
一个简单的页面制作脚本（pagemaker.py）
```
如果你运行程序，项目目录中将生成几个 HTML 文件，如图 21-4 所示。注意，即使两个页面位于两个不同的目录元素中，它们最终也会在同一个真实目录中。（这将在我们的第二个实现中修复。）

![](img/118156_4_En_21_Fig4_HTML.jpg)

项目目录下拉菜单的截图。项目第 21 章包括一些文件，如 eating dot h t m l 和 index dot h t m l。

图 21-4

项目目录显示了四个新的 HTML 文件

再次使用列表 21-1 中的文件 `website.xml`，你将得到四个 HTML 文件。列表 21-4 显示了文件 `index.xhtml` 的内容。

```
首页

欢迎来到我的首页
嗨，这里。我叫 Mr. Gumby，这是我首页。以下是我的一些兴趣：

尖叫
睡觉
吃东西

Listing 21-4
生成的首页（index.xhtml）
```
图 21-5 展示了在浏览器中查看此页面时的样子。

![](img/118156_4_En_21_Fig5_HTML.jpg)

浏览器窗口中的首页截图。页面上的标题为“欢迎来到我的首页”。

图 21-5

生成的网页

查看代码，两个主要弱点应该很明显。

*   它使用 `if` 语句来处理各种事件类型。如果你需要处理许多此类事件类型，你的 `if` 语句将变得很大且难以阅读。

*   HTML 代码是硬编码的。它应该很容易替换。

这两个弱点将在第二个实现中解决。

## 第二次实现

由于 SAX 机制非常底层和基本，你可能会经常发现编写一个混合类来处理一些管理细节很有用，例如收集字符数据、管理布尔状态变量（如 `passthrough`）或将事件分派到你的自定义事件处理器。在这个项目中，状态和数据处理相当简单，所以让我们专注于事件处理器分派。

### 分派混合类

而不是需要在标准通用事件处理器（如 `startElement`）中编写大的 `if` 语句，你只需编写你自己的特定语句（如 `startPage`），并自动调用它们。你可以在混合类中实现这种功能，然后与 `ContentHandler` 一起子类化混合类。

注意

如第 7 章所述，*混合类* 是一个具有有限功能且旨在与其他更实质性的类一起子类化的类。

你希望在程序中实现以下功能：

*   当 `startElement` 被调用时，带有名称如 `'foo'`，它应尝试找到名为 `startFoo` 的事件处理器，并使用给定的属性调用它。

*   类似地，如果 `endElement` 被调用时带有 `'foo'`，它应尝试调用 `endFoo`。

*   如果在这些方法中的任何一种中，给定的处理器找不到，如果存在，将调用名为 `defaultStart`（或 `defaultEnd`）的方法。如果默认处理器也不存在，则不执行任何操作。

此外，还应注意参数。自定义处理器（例如，`startFoo`）不需要标签名称作为参数，而自定义默认处理器（例如，`defaultStart`）需要。此外，只有起始处理器需要属性。

困惑了吗？让我们从编写类的最简单部分开始。

```
Class Dispatcher:
# ...
def startElement(self, name, attrs):
self.dispatch('start', name, attrs)
def endElement(self, name):
self.dispatch('end', name)
```

在这里，基本事件处理器被实现，并且它们只是简单地调用一个名为 `dispatch` 的方法，该方法负责找到适当的事件处理器，构造参数元组，然后使用这些参数调用事件处理器。以下是 `dispatch` 方法的代码：

```
def dispatch(self, prefix, name, attrs=None):
mname = prefix + name.capitalize()
dname = 'default' + prefix.capitalize()
method = getattr(self, mname, None)
if callable(method): args = ()
else:
method = getattr(self, dname, None)
args = name,
if prefix == 'start': args += attrs,
if callable(method): method(*args)
```

以下是发生的事情：

1.  从一个前缀（例如 `'start'` 或 `'end'`）和一个标签名称（例如，`'page'`）中，构建处理器的名称（例如，`'startPage'`）。

2.  使用相同的前缀，构建默认处理器的名称（例如，`'defaultStart'`）。

3.  使用 `getattr` 尝试获取处理器，使用 `None` 作为默认值。

4.  如果结果是可调用的，将空元组分配给 `args`。

5.  否则，尝试使用 `getattr` 获取默认处理器，再次使用 `None` 作为默认值。同时，将 `args` 设置为只包含标签名称的元组（因为默认处理器需要那个）。

6.  如果你正在处理起始处理器，将属性添加到参数元组（`args`）中。

7.  如果你的处理器是可调用的（即它要么是一个有效的特定处理器，要么是一个有效的默认处理器），则使用正确的参数调用它。

明白了吗？这基本上意味着你现在可以像这样编写内容处理器：

```
class TestHandler(Dispatcher, ContentHandler):
def startPage(self, attrs):
print('开始页面', attrs['name'])
def endPage(self):
print('结束页面')
```

因为分派混合类处理了大部分的管道，所以内容处理器相当简单且易于阅读。（当然，我们稍后会添加更多功能。）



### 提取标题、页脚和默认处理

本节比前一节简单得多。我们不再直接在事件处理程序中调用 `self.out.write`，而是为写入标题和页脚创建单独的方法。这样，我们可以通过子类化事件处理程序轻松覆盖这些方法。让我们使默认的标题和页脚尽可能简单。

```
def writeHeader(self, title):
self.out.write("\n \n ")
self.out.write(title)
self.out.write("\n \n \n")
def writeFooter(self):
self.out.write("\n \n\n")
```

对 XHTML 内容的处理也与原始处理程序联系过于紧密。现在，XHTML 将由 `defaultStart` 和 `defaultEnd` 处理。

```
def defaultStart(self, name, attrs):
if self.passthrough:
self.out.write('')
def defaultEnd(self, name):
if self.passthrough:
self.out.write(''.format(name))
```

这和之前一样工作，只不过我将代码移动到了单独的方法中（这通常是好事）。现在，让我们继续解决最后一部分。

### 目录支持

要创建必要的目录，你需要 `os.makedirs` 函数，该函数在给定路径中创建所有必要的目录。例如，`os.makedirs('foo/bar/baz')` 在当前目录中创建 `foo` 目录，然后在 `foo` 中创建 `bar` 目录，最后在 `bar` 中创建 `baz` 目录。如果 `foo` 已经存在，则只创建 `bar` 和 `baz`，如果 `bar` 也存在，则只创建 `baz`。然而，如果 `baz` 也存在，通常会引发异常。为了避免这种情况，我们提供关键字参数 `exist_ok=True`。另一个有用的函数是 `os.path.join`，它使用正确的分隔符（例如 UNIX 中的 `/` 等）连接几个路径。

在整个处理过程中，始终将当前目录路径保持为以目录名为列表，通过变量 `directory` 引用。当你进入目录时，添加其名称；当你离开时，从列表中删除名称。假设 `directory` 设置正确，你可以定义一个函数来确保当前目录存在。

```
def ensureDirectory(self):
path = os.path.join(*self.directory)
os.makedirs(path, exist_ok=True)
```

注意，我在将目录列表提供给 `os.path.join` 时使用了参数拆分（使用星号运算符 `*`）。

我们网站的基础目录（例如，`public_html`）可以作为参数传递给构造函数，它看起来像这样：

```
def __init__(self, directory):
self.directory = [directory]
self.ensureDirectory()
```

### 事件处理程序

最后，我们来到了事件处理程序。你需要四个：两个用于处理目录，两个用于处理页面。目录处理程序简单地使用 `directory` 列表和 `ensureDirectory` 方法。

```
def startDirectory(self, attrs):
self.directory.append(attrs['name'])
self.ensureDirectory()
def endDirectory(self):
self.directory.pop()
```

页面处理程序使用 `writeHeader` 和 `writeFooter` 方法。此外，它们设置 `passthrough` 变量（以传递 XHTML），也许最重要的是，它们打开和关闭与页面关联的文件。

```
def startPage(self, attrs):
filename = os.path.join(*self.directory + [attrs['name'] + '.xhtml'])
self.out = open(filename, 'w')
self.writeHeader(attrs['title'])
self.passthrough = True
def endPage(self):
self.passthrough = False
self.writeFooter()
self.out.close()
```

`startPage` 的第一行可能看起来有点令人畏惧，但它基本上和 `ensureDirectory` 的第一行一样，只不过你添加了文件名（并给它添加了 `.xhtml` 后缀）。

列表 21-5 显示了程序的完整源代码。将此代码作为 `website.py` 添加到项目中。

```
from xml.sax.handler import ContentHandler
from xml.sax import parse
import os
class Dispatcher:
def dispatch(self, prefix, name, attrs=None):
mname = prefix + name.capitalize()
dname = 'default' + prefix.capitalize()
method = getattr(self, mname, None)
if callable(method): args = ()
else:
method = getattr(self, dname, None)
args = name,
if prefix == 'start': args += attrs,
if callable(method): method(*args)
def startElement(self, name, attrs):
self.dispatch('start', name, attrs)
def endElement(self, name):
self.dispatch('end', name)
class WebsiteConstructor(Dispatcher, ContentHandler):
passthrough = False
def __init__(self, directory):
self.directory = [directory]
self.ensureDirectory()
def ensureDirectory(self):
path = os.path.join(*self.directory)
os.makedirs(path, exist_ok=True)
def characters(self, chars):
if self.passthrough: self.out.write(chars)
def defaultStart(self, name, attrs):
if self.passthrough:
self.out.write('')
def defaultEnd(self, name):
if self.passthrough:
self.out.write(''.format(name))
def startDirectory(self, attrs):
self.directory.append(attrs['name'])
self.ensureDirectory()
def endDirectory(self):
self.directory.pop()
def startPage(self, attrs):
filename = os.path.join(*self.directory + [attrs['name'] + '.xhtml'])
self.out = open(filename, 'w')
self.writeHeader(attrs['title'])
self.passthrough = True
def endPage(self):
self.passthrough = False
self.writeFooter()
self.out.close()
def writeHeader(self, title):
self.out.write('\n \n ')
self.out.write(title)
self.out.write('\n \n \n')
def writeFooter(self):
self.out.write('\n \n\n')
parse('website.xml', WebsiteConstructor('public_html'))
Listing 21-5
网站构造函数（website.py）
```

在运行代码之前，请删除项目目录中之前生成的 HTML 文件。运行程序将生成相同的 HTML 文件，但这次放置在如图 21-6 所示的目录结构中。

![](img/118156_4_En_21_Fig6_HTML.jpg)

项目目录下拉菜单的截图。项目第 21 章包括几个 HTML 文件，如 website dot p y 和 website dot x m l。

图 21-6

HTML 文件将在目录内排序

## 进一步探索

现在你有了基本程序。你能用它做什么？以下是一些建议：

*   创建一个新的 `ContentHandler`，用于生成网站的内容表或菜单（带有链接）。

*   向网页添加导航辅助工具，告诉用户他们目前在哪个目录。

*   创建一个 `WebsiteConstructor` 的子类，覆盖 `writeHeader` 和 `writeFooter` 以提供定制设计。

*   创建另一个 `ContentHandler`，从 XML 文件构建单个网页。

*   创建一个 `ContentHandler`，以某种方式总结你的网站，例如，在 RSS 中。

*   查看其他用于转换 XML 的工具，特别是 XML 转换（XSLT）。

*   使用 ReportLab 的 Platypus（[`http://www.reportlab.org`](http://www.reportlab.org)）等工具，根据 XML 文件创建一个或多个 PDF 文档。

*   使通过 Web 界面编辑 XML 文件成为可能（见第 25 章）。

### 接下来是什么？

如果你认为编写自己的网站生成器很酷，那么编写自己的对等文件共享程序（如 BitTorrent）怎么样？好消息是，在下一个项目中，你将做这件事。而且，由于远程过程调用的奇妙之处，它将相当直接。




