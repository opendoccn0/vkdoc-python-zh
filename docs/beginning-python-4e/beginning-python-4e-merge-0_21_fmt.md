# 21. 项目 2：适用于所有场合的 XML

在第 11 章和项目 1 中简要提到了 XML。现在，是时候更详细地研究它了。在这个项目中，您将看到 XML 可以用来表示许多种类的数据，以及如何使用简单 XML API（SAX）处理 XML 文件。这个项目的目标是生成一个完整的网站，该网站由一个描述各种网页和目录的单一 XML 文件生成。

在本章中，我假设您知道 XML 是什么以及如何编写它。如果您了解一些 HTML，您已经熟悉了基础知识。XML 实际上不是一个特定的语言（如 HTML），而是一组定义`类别`语言的规则。基本上，您仍然以与 HTML 相同的方式编写标签，但在 XML 中，您可以自己发明标签名称。这样的特定标签名称集及其结构关系可以在`文档类型定义`或`XML 模式`中描述——这里不会讨论这些。

有关 XML 的简要描述，请参阅万维网联盟（W3C）的“XML 10 点”（`https://www.w3.org/XML/1999/XML-in-10-points-19990327`）。更详细的教程可以在 W3Schools 网站上找到（`http://www.w3schools.com/xml`）。有关 SAX 的更多信息，请参阅官方 SAX 网站（`http://www.saxproject.org`）。

## 问题是什么？

在这个项目中，你将面临的一般问题是解析（读取和处理）XML 文件。因为你可以使用 XML 来表示几乎所有的事物，并且在解析时可以随心所欲地处理数据，所以应用范围非常广泛（正如本章标题所示）。本章要解决的具体问题是，从一个包含网站结构和每个页面基本内容的单个 XML 文件中生成一个完整的网站。

在继续这个项目之前，我建议你花几分钟时间了解一下 XML 及其应用。这可能会让你更好地理解在什么情况下它可能是一个有用的文件格式，在什么情况下可能会过度。毕竟，当只需要纯文本文件时，它们完全可以胜任。

你说了什么？

你可能对使用 XML 能真正表示什么持怀疑态度。好吧，让我给你举几个它的用例：

*   为普通文档处理标记文本——例如，以 XHTML（`http://www.w3.org/TR/xhtml1`）或 DocBook XML（`http://www.docbook.org`）的形式
*   表示音乐（`https://www.musicxml.com/`）
*   表示人类情绪、情感和性格特征（`http://xml.coverpages.org/humanML.xhtml`）
*   描述任何物理对象（`http://xml.coverpages.org/pml-ons.xhtml`）
*   在网络上调用 Python 方法（使用 XML-RPC，在第 27 章中演示）

在 XML Cover Pages（`http://xml.coverpages.org/xml.xhtml#applications`）上可以找到 XML 现有应用的样本。

让我们为这个项目定义具体的目标。

*   整个网站应该由一个单一的 XML 文件描述，该文件应包含有关单个网页和目录的信息。
*   程序应根据需要创建目录和网页。
*   应该很容易更改整个网站的一般设计，并使用新设计重新生成所有页面。

最后这一点可能足以使一切变得值得，但还有其他好处。通过将所有内容放在一个单一的 XML 文件中，你可以轻松编写其他程序，这些程序使用相同的 XML 处理技术来提取各种类型的信息，例如目录、自定义搜索引擎的索引等。即使你不使用它来创建网站，你也可以用它来创建基于 HTML 的幻灯片演示（或者，通过使用像 ReportLab 这样的工具，如前一章所述，你甚至可以创建 PDF 幻灯片演示）。

## 有用的工具

Python 有一些内置的 XML 支持，但如果你使用的是旧版本，你可能需要自己安装一些额外的组件。在这个项目中，你需要一个功能正常的 SAX 解析器。为了检查你是否有一个可用的 SAX 解析器，尝试执行以下操作：

```python
>>> from xml.sax import make_parser
>>> parser = make_parser()
```

在执行此操作时，很可能会不会抛出任何异常。在这种情况下，你已经准备就绪，可以继续到“准备”部分。

提示

有很多 Python 的 XML 工具。一个非常有意思的“标准”`PyXML`框架的替代方案是 Fredrik Lundh 的`ElementTree`（以及 C 实现，`cElementTree`），它也包含在 Python 标准库的最近版本中，在包`xml.etree`中。它非常强大且易于使用，如果你认真考虑在 Python 中使用 XML，那么它绝对值得一看。

如果你遇到异常，你必须安装`PyXML`；网络搜索应该能指引你找到正确的方向（除非你的 Python 版本非常古老，尽管它应该自带 XML 支持）。

## 准备

在编写处理你的 XML 文件的程序之前，你必须设计你的 XML 格式。你需要哪些标签，它们应该有什么属性，哪些标签应该放在哪里？为了找出这些，让我们首先考虑你希望你的格式描述的内容。

主要概念是网站、目录、页面、名称、标题和内容。

*   你不会存储有关网站本身的任何信息，所以`网站`只是包含所有文件和目录的最高级元素。
*   一个`目录`主要是文件和其他目录的容器。
*   一个`页面`是一个单独的网页。
*   目录和网页都需要`名称`。这些将被用作目录名和文件名，它们将出现在文件系统和相应的 URL 中。
*   每个网页都应该有一个`标题`（与它的文件名不同）。
*   每个网页还将有一些`内容`。我们在这里将使用纯 XHTML 来表示内容。这样，我们就可以简单地将其传递到最终的网页中，让浏览器进行解释。

简而言之，你的文档将包含一个单一的`website`元素，其中包含多个`directory`和`page`元素，每个目录元素可以包含更多的页面和目录。`directory`和`page`元素将有一个名为`name`的属性，其中包含它们的名称。此外，`page`标签有一个`title`属性。`page`元素包含 XHTML 代码（与 XHTML `body`标签内找到的类型相同）。列表 21-1 显示了一个示例文件。

```xml
<website>
    <page name="index.html" title="欢迎来到我的主页">
        <content>
            <p>Hi, there. My name is Mr. Gumby, and this is my home page.</p>
            <p>Here are some of my interests:</p>
            <ul>
                <li>Shouting</li>
                <li>Sleeping</li>
                <li>Eating</li>
            </ul>
        </content>
    </page>
    <directory name="interests">
        <page name="shouting.html" title="Mr. Gumby's Shouting Page">
            <content>...</content>
        </page>
        <page name="sleeping.html" title="Mr. Gumby's Sleeping Page">
            <content>...</content>
        </page>
        <page name="eating.html" title="Mr. Gumby's Eating Page">
            <content>...</content>
        </page>
    </directory>
</website>
```

列表 21-1
一个简单的网站表示为 XML 文件（`website.xml`）

打开 Spyder 并创建一个名为，例如，`chapt21`的新项目。

## 第一次实现

到目前为止，我们还没有查看 XML 解析的工作方式。我们在这里使用的方法（称为 SAX）包括编写一组事件处理器（就像在 GUI 编程中一样），然后让现有的 XML 解析器在读取 XML 文档时调用这些处理器。

关于 DOM？

在 Python（以及其他编程语言）中处理 XML 有两种常见方法：SAX 和文档对象模型（DOM）。SAX 解析器遍历 XML 文件，并告诉你它看到了什么（文本、标签和属性），一次只存储文档的一小部分。这使得 SAX 简单、快速且内存高效，这就是为什么我选择在本章中使用它。DOM 采用另一种方法：它构建一个数据结构（`文档树`），它表示整个文档。这较慢且需要更多的内存，但如果你想操纵文档的结构，例如，它可能是有用的。

### 创建简单的内容处理器

在用 SAX 解析时，有几种事件类型可用，但让我们限制自己使用三种：元素开始（打开标签的出现）、元素结束（关闭标签的出现）和纯文本（字符）。为了解析 XML 文件，让我们使用`xml.sax`模块中的`parse`函数。这个函数负责读取文件并生成事件，但在生成这些事件时，它需要一些事件处理器来调用。这些事件处理器将被实现为内容处理器对象的`方法`。您将继承自`xml.sax.handler`模块中的`ContentHandler`类，因为它实现了所有必要的事件处理器（作为没有效果的占位操作），并且您可以仅覆盖您需要的那些。

让我们从一个最小的 XML 解析器开始（假设您的 XML 文件名为`website.xml`）。

# Python XML 解析：从基础到高级页面生成

```python
from xml.sax.handler import ContentHandler
from xml.sax import parse
class TestHandler(ContentHandler): pass
parse('website.xml', TestHandler())
```

如果您执行此程序（例如，在 Spyder 中的 IPython 控制台中，如图 21-1 所示），似乎没有发生任何事情，但您也不应该收到任何错误消息。在幕后，XML 文件被解析，默认事件处理器被调用，但由于它们没有做任何事情，您不会看到任何输出。

![](img/118156_4_En_21_Fig1_HTML.jpg)

图 21-1：在 IPython 控制台中尝试代码

让我们尝试一个简单的扩展。将以下方法添加到 `TestHandler` 类中：

```python
class TestHandler(ContentHandler):
    def startElement(self, name, attrs):
        print(name, attrs.keys())
```

这覆盖了默认的 `startElement` 事件处理器。参数是相关的标签名及其属性（保存在一个类似字典的对象中）。如果您再次运行程序（使用列表 21-1 中的 `website.xml`），您将得到图 21-2 中所示的结果。

![](img/118156_4_En_21_Fig2_HTML.jpg)

图 21-2：解析 XML 文件的结果

这样做的原理应该很清楚。除了 `startElement` 之外，我们还将使用 `endElement`（它只接受一个标签名作为其参数）和 `characters`（它接受一个字符串作为其参数）。

列表 21-2 提供了一个示例，它使用这三种方法构建网站文件的标题（`h1` 元素）列表。在 Spyder 中将代码保存为 `chapt21` 项目中的 `xmlparser.py`。

```python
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

请注意，`HeadlineHandler` 跟踪它是否正在解析位于一对 `h1` 标签内的文本。这是通过在 `startElement` 找到 `h1` 标签时将 `self.in_headline` 设置为 `True`，并在 `endElement` 找到 `h1` 标签时将其设置为 `False` 来实现的。当解析器找到一些文本时，`characters` 方法会自动调用。只要解析器在两个 `h1` 标签之间（`self.in_headline` 为 `True`），`characters` 就会将字符串（可能是标签之间的文本的一部分）追加到 `self.data`，这是一个字符串列表。将这些文本片段连接起来，将它们追加到 `self.headlines`（作为一个单独的字符串），并将 `self.data` 重置为空列表的任务也落在 `endElement` 上。这种通用方法（使用布尔变量来指示您是否正在“内部”给定标签类型）在 SAX 编程中相当常见。

再次运行此程序（再次使用列表 21-1 中的 `website.xml` 文件），您将得到图 21-3 中所示的结果。

![](img/118156_4_En_21_Fig3_HTML.jpg)

图 21-3：`xmlparser` 程序的结果

## 创建 HTML 页面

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

```python
from xml.sax.handler import ContentHandler
from xml.sax import parse

class PageMaker(ContentHandler):
    passthrough = False
    def startElement(self, name, attrs):
        if name == 'page':
            self.passthrough = True
            self.out = open(attrs['name'] + '.xhtml', 'w')
            self.out.write('\n')
            self.out.write('<h1>{}</h1>\n'.format(attrs['title']))
            self.out.write('<p>\n')
        elif self.passthrough:
            self.out.write('<{}>'.format(name))
    def endElement(self, name):
        if name == 'page':
            self.passthrough = False
            self.out.write('</p>\n\n')
            self.out.close()
        elif self.passthrough:
            self.out.write('</{}>'.format(name))
    def characters(self, chars):
        if self.passthrough: self.out.write(chars)

parse('website.xml', PageMaker())
```

列表 21-3：一个简单的页面制作脚本（`pagemaker.py`）

如果你运行程序，项目目录中将生成几个 HTML 文件，如图 21-4 所示。注意，即使两个页面位于两个不同的 `directory` 元素中，它们最终也会在同一个真实目录中。（这将在我们的第二个实现中修复。）

![](img/118156_4_En_21_Fig4_HTML.jpg)

图 21-4：项目目录显示了四个新的 HTML 文件

再次使用列表 21-1 中的文件 `website.xml`，你将得到四个 HTML 文件。列表 21-4 显示了文件 `index.xhtml` 的内容。

```html
<html>
<head>
    <title>首页</title>
</head>
<body>
    <h1>欢迎来到我的首页</h1>
    <p>
        嗨，这里。我叫 Mr. Gumby，这是我首页。以下是我的一些兴趣：
        <ul>
            <li>尖叫</li>
            <li>睡觉</li>
            <li>吃东西</li>
        </ul>
    </p>
</body>
</html>
```

列表 21-4：生成的首页（`index.xhtml`）

图 21-5 展示了在浏览器中查看此页面时的样子。

![](img/118156_4_En_21_Fig5_HTML.jpg)

图 21-5：生成的网页

查看代码，两个主要弱点应该很明显。

## 第二次实现

由于 SAX 机制非常底层和基本，你可能会经常发现编写一个混合类来处理一些管理细节很有用，例如收集字符数据、管理布尔状态变量（如 `passthrough`）或将事件分派到你的自定义事件处理器。在这个项目中，状态和数据处理相当简单，所以让我们专注于事件处理器分派。

### 分派混合类

而不是需要在标准通用事件处理器（如 `startElement`）中编写大的 `if` 语句，你只需编写你自己的特定语句（如 `startPage`），并自动调用它们。你可以在混合类中实现这种功能，然后与 `ContentHandler` 一起子类化混合类。

> **注意**
> 如第 7 章所述，*混合类* 是一个具有有限功能且旨在与其他更实质性的类一起子类化的类。

你希望在程序中实现以下功能：

*   当 `startElement` 被调用时，带有名称如 `'foo'`，它应尝试找到名为 `startFoo` 的事件处理器，并使用给定的属性调用它。
*   类似地，如果 `endElement` 被调用时带有 `'foo'`，它应尝试调用 `endFoo`。
*   如果在这些方法中的任何一种中，给定的处理器找不到，如果存在，将调用名为 `defaultStart`（或 `defaultEnd`）的方法。如果默认处理器也不存在，则不执行任何操作。

此外，还应注意参数。自定义处理器（例如，`startFoo`）不需要标签名称作为参数，而自定义默认处理器（例如，`defaultStart`）需要。此外，只有起始处理器需要属性。

困惑了吗？让我们从编写类的最简单部分开始。

```python
class Dispatcher:
    # ...
    def startElement(self, name, attrs):
        self.dispatch('start', name, attrs)
    def endElement(self, name):
        self.dispatch('end', name)
```

在这里，基本事件处理器被实现，并且它们只是简单地调用一个名为 `dispatch` 的方法，该方法负责找到适当的事件处理器，构造参数元组，然后使用这些参数调用事件处理器。以下是 `dispatch` 方法的代码：

```python
def dispatch(self, prefix, name, attrs=None):
    mname = prefix + name.capitalize()
    dname = 'default' + prefix.capitalize()
    method = getattr(self, mname, None)
    if callable(method):
        args = ()
    else:
        method = getattr(self, dname, None)
        args = name,
    if prefix == 'start':
        args += attrs,
    if callable(method):
        method(*args)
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

```python
class TestHandler(Dispatcher, ContentHandler):
    def startPage(self, attrs):
        print('开始页面', attrs['name'])
    def endPage(self):
        print('结束页面')
```

因为分派混合类处理了大部分的管道，所以内容处理器相当简单且易于阅读。（当然，我们稍后会添加更多功能。）

### 提取标题、页脚和默认处理

本节比前一节简单得多。我们不再直接在事件处理程序中调用 `self.out.write`，而是为写入标题和页脚创建单独的方法。这样，我们可以通过子类化事件处理程序轻松覆盖这些方法。让我们使默认的标题和页脚尽可能简单。

```python
def writeHeader(self, title):
    self.out.write("<html>\n <head>\n ")
    self.out.write("<title>{}</title>".format(title))
    self.out.write("</head>\n <body>\n")
def writeFooter(self):
    self.out.write("</body>\n</html>\n")
```

对 XHTML 内容的处理也与原始处理程序联系过于紧密。现在，XHTML 将由 `defaultStart` 和 `defaultEnd` 处理。

```python
def defaultStart(self, name, attrs):
    if self.passthrough:
        self.out.write('<{}>'.format(name))
def defaultEnd(self, name):
    if self.passthrough:
        self.out.write('</{}>'.format(name))
```

这和之前一样工作，只不过我将代码移动到了单独的方法中（这通常是好事）。现在，让我们继续解决最后一部分。

### 目录支持

要创建必要的目录，你需要 `os.makedirs` 函数，该函数在给定路径中创建所有必要的目录。例如，`os.makedirs('foo/bar/baz')` 在当前目录中创建 `foo` 目录，然后在 `foo` 中创建 `bar` 目录，最后在 `bar` 中创建 `baz` 目录。如果 `foo` 已经存在，则只创建 `bar` 和 `baz`，如果 `bar` 也存在，则只创建 `baz`。然而，如果 `baz` 也存在，通常会引发异常。为了避免这种情况，我们提供关键字参数 `exist_ok=True`。另一个有用的函数是 `os.path.join`，它使用正确的分隔符（例如 UNIX 中的 `/` 等）连接几个路径。

在整个处理过程中，始终将当前目录路径保持为以目录名为列表，通过变量 `directory` 引用。当你进入目录时，添加其名称；当你离开时，从列表中删除名称。假设 `directory` 设置正确，你可以定义一个函数来确保当前目录存在。

```python
def ensureDirectory(self):
    path = os.path.join(*self.directory)
    os.makedirs(path, exist_ok=True)
```

注意，我在将目录列表提供给 `os.path.join` 时使用了参数拆分（使用星号运算符 `*`）。

我们网站的基础目录（例如，`public_html`）可以作为参数传递给构造函数，它看起来像这样：

```python
def __init__(self, directory):
    self.directory = [directory]
    self.ensureDirectory()
```

### 事件处理程序

最后，我们来到了事件处理程序。你需要四个：两个用于处理目录，两个用于处理页面。目录处理程序简单地使用 `directory` 列表和 `ensureDirectory` 方法。

```python
def startDirectory(self, attrs):
    self.directory.append(attrs['name'])
    self.ensureDirectory()
def endDirectory(self):
    self.directory.pop()
```

页面处理程序使用 `writeHeader` 和 `writeFooter` 方法。此外，它们设置 `passthrough` 变量（以传递 XHTML），也许最重要的是，它们打开和关闭与页面关联的文件。

```python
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

```python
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
            self.out.write('<{}>'.format(name))
    def defaultEnd(self, name):
        if self.passthrough:
            self.out.write('</{}>'.format(name))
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
        self.out.write('\n<html>\n <head>\n  <title>')
        self.out.write(title)
        self.out.write('</title>\n </head>\n <body>\n')
    def writeFooter(self):
        self.out.write('\n </body>\n</html>\n')
parse('website.xml', WebsiteConstructor('public_html'))
```
*Listing 21-5 网站构造函数 (`website.py`)*

在运行代码之前，请删除项目目录中之前生成的 HTML 文件。运行程序将生成相同的 HTML 文件，但这次放置在如图 21-6 所示的目录结构中。

![](img/118156_4_En_21_Fig6_HTML.jpg)
*图 21-6 HTML 文件将在目录内排序*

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