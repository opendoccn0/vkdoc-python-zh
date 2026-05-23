# 15. Python and the Web

This chapter tackles some aspects of web programming with Python. This is a really vast area, but I’ve selected two main topics for your amusement: screen scraping and CGI. (We’ll also dive into screen scraping in more detail in a dedicated activity in Chapter 29.)

In addition, I will give you some pointers for finding the proper toolkits for more advanced web application and web service development.

## 屏幕抓取

屏幕抓取，或称为`网络抓取`，是一个过程，其中你的程序下载网页并从中提取信息。这是一种有用的技术，适用于任何在线页面，其中包含你想要在程序中使用的信息。当然，如果相关的网页是动态的，即它会随时间变化，那么它就特别有用。否则，你只需下载一次，然后手动提取信息即可。（当然，理想的情况是，信息可以通过`网络服务`获得，如本章后面所讨论的。）

从概念上讲，这种技术非常简单。你下载数据并分析它。例如，你可以简单地使用`urllib3`获取网页的 HTML 源代码，然后使用正则表达式（见第 10 章）或其他技术提取信息。假设，例如，你想要从 Python 职位板（`http://python.org/jobs`）中提取各种雇主名称和网站。你浏览源代码，看到名称和 URL 可以像这样作为链接找到：

```html
<a href="...">Python Engineer</a>
```

列表 15-1 展示了使用`urllib`和`re`提取所需信息的示例程序。

```python
from urllib.request import urlopen
import re
p = re.compile('<a href="([^"]+?)">([^<]+?)</a>')
text = urlopen('http://python.org/jobs').read().decode()
for url, name in p.findall(text):
    print('{} ({})'.format(name, url))
```

代码当然可以改进，但它的工作效果相当不错。然而，这种方法至少有三个弱点。

*   正则表达式并不完全易读。对于更复杂的 HTML 代码和更复杂的查询，表达式可能会变得更加复杂，难以维护。
*   它没有处理 HTML 的特殊性，如 CDATA 部分和字符实体（如`&amp;`）。如果你遇到这样的怪物，程序很可能会失败。
*   正则表达式与 HTML 源代码的细节相关联，而不是某种更抽象的结构。这意味着网页结构的小变化可能会破坏程序。（在你阅读这本书的时候，它可能已经损坏了。）

以下几节将讨论基于正则表达式方法的两个可能的解决方案。第一个是使用一个名为 Tidy 的程序（作为 Python 库）以及 XHTML 解析。第二个是使用一个名为 Beautiful Soup 的库，专门设计用于屏幕抓取。

注意

还有其他用于屏幕抓取的 Python 工具。例如，你可能想查看 Ka-Ping Yee 的`scrape.py`（可在`http://zesty.ca/python`找到）。

### Tidy 和 XHTML 解析

Python 标准库提供了大量支持解析结构化格式，如 HTML 和 XML（见 Python 库参考的“结构化标记处理工具”部分）。我在第 22 章中更深入地讨论了 XML 和 XML 解析。在本节中，我只是给你提供处理 XHTML 所需的工具，XHTML 是 HTML 5 规范中描述的两种具体语法之一，它恰好是一种 XML 形式。所描述的大部分内容应该同样适用于普通 HTML。

如果每个网页都由正确和有效的 XHTML 组成，解析它的任务将非常简单。问题是，较老的 HTML 方言有些马虎，有些人甚至不关心这些马虎方言的约束。这可能是由于大多数网络浏览器相当宽容，会尽力渲染甚至最混乱、没有意义的 HTML。如果这看起来对页面作者来说是可接受的，他们可能会感到满意。这确实使屏幕抓取的工作变得更加困难。

在标准库中解析 HTML 的一般方法是事件驱动的；你编写事件处理程序，当解析器在数据中移动时会被调用。标准库模块`html.parser`将允许你以这种方式解析非常混乱的 HTML，但如果你要根据文档结构（如第二级标题后的第一个项目）提取数据，你需要做一些重型猜测，例如，如果缺少标签。当然，如果你喜欢这样做，你当然可以这样做，但还有另一种方法：Tidy。

### 什么是 Tidy？

Tidy 是一个用于修复格式不良和混乱 HTML 的工具。它可以以相当智能的方式修复一系列常见错误，做了你可能不愿意自己做的事情。它也非常可配置，允许你打开或关闭各种修正。

以下是一个充满错误的 HTML 文件示例，其中一些是老式的 HTML，一些是完全错误的（你能找出所有问题吗？）：

```html
<html>
<head><title>宠物店</title>
<body>
<h1>投诉
<p>我们绝对不能接受退货的鹦鹉。
<h2>死去的宠物
<p>我们的宠物有时可能会休息，但很少在保修期内死亡。
<h2>新闻
<p>我们刚刚收到一只非常漂亮的鹦鹉。
<p>它真的很漂亮。
<h3>挪威蓝
<h4>羽毛和哀鸣行为
<p><a href="info.html>更多信息</a>
<h4>特点：
<ul>
<li>美丽的羽毛
```

以下是 Tidy 修复后的版本：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>宠物店</title>
</head>
<body>
<h1>投诉</h1>
<p>我们绝对不能接受退货的鹦鹉。</p>
<h2>死去的宠物</h2>
<p>我们的宠物有时可能会休息，但很少在保修期内死亡。</p>
<h2>新闻</h2>
<p>我们刚刚收到一只非常漂亮的鹦鹉。</p>
<p>它真的很漂亮。</p>
<h3>挪威蓝</h3>
<h4>羽毛和</h4>
<h4>哀鸣行为</h4>
<p><a href="info.html">更多信息</a></p>
<h4>特点：</h4>
<ul>
<li>美丽的羽毛</li>
</ul>
</body>
</html>
```

当然，Tidy 不能修复 HTML 文件中的所有问题，但它确保它格式良好（即所有元素都正确嵌套），这使得你更容易解析它。

### 获取 Tidy

有几个 Python 包装器用于 Tidy 库，哪个是最新的似乎有些变化。如果你使用`pip`，你可以通过使用以下命令查看你的选项：

```bash
$ pip search tidy
```

一个好的候选者是 PyTidyLib，你可以按照以下方式安装：

```bash
$ pip install pytidylib
```

尽管如此，你并不*必须*安装库的包装器。如果你正在运行某种类型的 UNIX 或 Linux 机器，你很可能有 Tidy 的命令行版本。无论你使用什么操作系统，你都可以从 Tidy 网站（`http://html-tidy.org`）获取可执行二进制文件。一旦你有了二进制版本，你可以使用`subprocess`模块（或一些`popen`函数）来运行 Tidy 程序。例如，假设你有一个名为`messy.xhtml`的混乱 HTML 文件，并且你有 Tidy 的命令行版本在你的执行路径中，以下程序将运行 Tidy 并打印结果：

```python
from subprocess import Popen, PIPE
text = open('messy.xhtml').read()
tidy = Popen('tidy', stdin=PIPE, stdout=PIPE, stderr=PIPE)
tidy.stdin.write(text.encode())
tidy.stdin.close()
print(tidy.stdout.read().decode())
```

如果你`Popen`找不到`tidy`，你可能需要提供完整的可执行文件路径。

在实践中，你很可能不会打印结果，而是从其中提取一些有用的信息，如以下几节所示。

### 但为什么是 XHTML？

XHTML 与较老版本的 HTML（至少就我们当前的目的而言）的主要区别在于，XHTML 对显式关闭所有元素非常严格。所以在 HTML 中，你可能只是简单地通过开始另一个段落（使用`<p>`标签）来结束一个段落，但在 XHTML 中，你首先需要显式地关闭段落（使用`</p>`标签）。这使得 XHTML 更容易解析，因为你可以直接知道何时进入或离开各种元素。XHTML 的另一个优点（我在本章中不会真正充分利用）是它是一种 XML 方言，因此你可以使用各种 XML 工具来处理它，例如 XPath。（有关 XML 的更多信息，请参阅第 22 章；有关 XPath 的用途的更多信息，请参阅例如[`http://www.w3schools.com/xml/xml:xpath.asp`](http://www.w3schools.com/xml/xml:xpath.asp)。）

从 Tidy 获取的这种表现良好的 XHTML 的一个非常简单的解析方法是使用标准库模块`html.parser`中的`HTMLParser`类。

### 使用 HTMLParser

使用`HTMLParser`简单来说就是继承它并重写各种事件处理方法，如`handle_starttag`和`handle_data`。表 15-1 总结了相关方法及其被解析器（自动）调用的时机。

表 15-1 HTMLParser 回调方法

| **回调方法** | **何时调用？** |
| --- | --- |
| `handle_starttag(tag, attrs)` | 当找到起始标签时，`attrs`是一个`(name, value)`对的序列。 |
| `handle_startendtag(tag, attrs)` | 对于空标签；默认分别处理起始和结束。 |
| `handle_endtag(tag)` | 当找到结束标签时。 |
| `handle_data(data)` | 对于文本数据。 |
| `handle_charref(ref)` | 对于形式为`&#ref;`的字符引用。 |
| `handle_entityref(name)` | 对于形式为`&name;`的实体引用。 |
| `handle_comment(data)` | 对于注释；仅使用注释内容调用。 |
| `handle_decl(decl)` | 对于形式为`<!...>`的声明。 |
| `handle_pi(data)` | 对于处理指令。 |
| `unknown_decl(data)` | 当读取到未知声明时调用。 |

对于屏幕抓取的目的，你通常不需要实现所有解析器回调（事件处理程序），你可能也不需要构建整个文档的某些抽象表示（如文档树）来找到你想要的内容。如果你只是跟踪找到所需内容所需的最小信息，你就可以开始了。（有关此主题的更多信息，请参阅第 22 章，在 XML 解析与 SAX 的上下文中。）列表 15-2 显示了一个程序，它解决了列表 15-1 中相同的问题，但这次使用`HTMLParser`。

```python
from urllib.request import urlopen
from html.parser import HTMLParser

def isjob(url):
    try:
        a, b, c, d = url.split('/')
    except ValueError:
        return False
    return a == d == '' and b == 'jobs' and c.isdigit()

class Scraper(HTMLParser):
    in_link = False
    def handle_starttag(self, tag, attrs):
        attrs = dict(attrs)
        url = attrs.get('href', '')
        if tag == 'a' and isjob(url):
            self.url = url
            self.in_link = True
            self.chunks = []
    def handle_data(self, data):
        if self.in_link:
            self.chunks.append(data)
    def handle_endtag(self, tag):
        if tag == 'a' and self.in_link:
            print('{} ({})'.format(''.join(self.chunks), self.url))
            self.in_link = False

text = urlopen('http://python.org/jobs').read().decode()
parser = Scraper()
parser.feed(text)
parser.close()
```

有几件事值得注意。首先，我在这里放弃了使用 Tidy，因为网页中的 HTML 表现足够良好。如果你很幸运，你可能发现你甚至不需要使用 Tidy。另外，请注意，我使用了一个布尔*状态变量*（属性）来跟踪我是否在相关链接内。我在事件处理程序中检查和更新此属性。其次，`handle_starttag`的`attrs`参数是一个`(key, value)`元组的列表，所以我使用`dict`将它们转换为字典，这让我觉得更容易管理。

`handle_data`方法（以及`chunks`属性）可能需要一些解释。它使用了一种在 HTML 和 XML 等结构化标记的基于事件的解析中相当常见的技术。我不假设我会在`handle_data`的单次调用中获得所有需要的文本，我假设我可能会得到几个文本块，分布在多个调用中。这可能由几个原因造成——缓冲、字符实体、我忽略的标记等——我只需要确保我得到所有文本。然后，当我准备好呈现我的结果时（在`handle_endtag`方法中），我只需简单地`join`所有这些块。要实际运行解析器，我将文本传递给它的`feed`方法，然后调用它的`close`方法。

这种解决方案在某些情况下可能比使用正则表达式对输入数据的更改更稳健。然而，你可能会反对说它太冗长，可能不如正则表达式清晰或容易理解。对于更复杂的提取任务，这种解析方式的优点可能更令人信服，但人们仍然会感到似乎还有更好的方法。如果你不介意安装另一个模块，那么确实有……

### Beautiful Soup

Beautiful Soup 是一个用于解析和剖析你在网上有时会遇到的 HTML（即混乱和格式不良的 HTML）的小巧模块。正如 Beautiful Soup 网站（[`http://crummy.com/software/BeautifulSoup`](http://crummy.com/software/BeautifulSoup)）所说：

> *你没有编写那个糟糕的页面。你只是试图从中获取一些数据。Beautiful Soup 在这里帮助你。*

下载和安装 Beautiful Soup 非常简单。与大多数包一样，你可以使用`pip`。

```bash
$ pip install beautifulsoup4
```

你可能想进行`pip search`以查看是否有更新的版本。安装 Beautiful Soup 后，提取 Python 工作板上的 Python 工作的运行示例变得非常简单，并且非常易于阅读，如列表 15-3 所示。现在，我不再检查 URL 的内容，而是导航文档的结构。

```python
from urllib.request import urlopen
from bs4 import BeautifulSoup

text = urlopen('http://python.org/jobs').read()
soup = BeautifulSoup(text, 'html.parser')
jobs = set()
for job in soup.body.section('h2'):
    jobs.add('{} ({})'.format(job.a.string, job.a['href']))
print('\n'.join(sorted(jobs, key=str.lower)))
```

我只是实例化`BeautifulSoup`类，使用我想要抓取的 HTML 文本，然后使用各种机制提取解析树的结果部分。例如，我使用`soup.body`来获取文档的主体，然后访问其第一个`section`。我使用`'h2'`作为参数调用该对象，这相当于使用它的`find_all`方法，这给了我该部分内所有`h2`元素的集合。这些中的每一个代表一个工作，我对它包含的第一个链接`job.a`感兴趣。`string`属性是其文本内容，而`a['href']`是`href`属性。正如你注意到的，我在列表 15-3 中添加了`set`和`sorted`（使用一个忽略大小写差异的`key`函数）的使用。这与 Beautiful Soup 无关；这只是为了让程序更有用，通过消除重复并按顺序打印名称。

如果你想要将你的抓取用于 RSS 源（本章后面将讨论），你可以使用与 Beautiful Soup 相关的另一个工具，称为 Scrape 'N' Feed（在[`http://crummy.com/software/ScrapeNFeed`](http://crummy.com/software/ScrapeNFeed)）。

## 使用 CGI 的动态网页

本章的前一部分讨论了客户端技术，现在我们转换方向，处理服务器端。本节将介绍一种基本的网页编程技术：通用网关接口（CGI）。CGI 是一种标准机制，通过它，Web 服务器可以将您的查询（通常通过 Web 表单提供）传递给一个专用程序（例如，您的 Python 程序），并将结果作为网页显示。这是一种创建 Web 应用程序而不需要编写自己的专用应用程序服务器的简单方法。有关 Python 中 CGI 编程的更多信息，请参阅 Python 网站上的 Web 编程主题指南（[`http://wiki.python.org/moin/WebProgramming`](http://wiki.python.org/moin/WebProgramming)）。

Python CGI 编程中的关键工具是`cgi`模块。另一个在 CGI 脚本开发期间非常有用的模块是`cgitb`——关于这一点，我们将在“使用 cgitb 进行调试”一节中详细介绍。

在您可以通过 Web 访问（并运行）您的 CGI 脚本之前，您需要将它们放在 Web 服务器可以访问的地方，添加一个*井号感叹号*行，并设置正确的文件权限。以下各节将解释这三个步骤。

# CGI编程指南

### 第一步：准备 Web 服务器

我假设您有权访问 Web 服务器——换句话说，您可以将内容放在 Web 上。通常，这涉及到将您的网页、图像等放入特定目录（在 UNIX 中，通常称为`public_html`）。如果您不知道如何做，您应该咨询您的互联网服务提供商（ISP）或系统管理员。

**提示**

如果您正在运行 macOS，Apache Web 服务器是操作系统安装的一部分。您可以通过系统首选项中的共享偏好设置，通过选中 Web 共享选项来开启它。

如果您只是想进行一些实验，您可以直接使用 Python 中的`http.server`模块运行一个临时的 Web 服务器。作为一个模块，它可以通过在 Python 可执行文件中提供`-m`开关来导入和运行。如果您向模块添加`--cgi`，生成的服务器将支持 CGI。请注意，服务器将在您运行它的目录中提供文件，所以请确保您那里没有任何秘密内容。

```shell
$ python -m http.server --cgi
Serving HTTP on 0.0.0.0 port 8000 ...
```

如果您现在将浏览器指向`http://127.0.0.1:8000`或`http://localhost:8000`，您应该看到服务器运行目录的列表，如图 15-1 所示。您还应该看到服务器告诉您有关连接的信息。

![](img/118156_4_En_15_Fig1_HTML.png)

一个屏幕截图显示了目录列表主页。它列出了二十个目录，包括 Anaconda、cache、conda、condarc、continuum、docker、dotnet、keras、origin 和其他。

**图 15-1** `http.server` Web 服务器主页

您的 CGI 程序也必须放在一个可以通过 Web 访问的目录中。此外，它们必须以某种方式被识别为 CGI 脚本，这样 Web 服务器就不会仅仅将纯源代码作为网页提供。有两种典型的方法可以做到这一点：

*   将脚本放在名为`cgi-bin`的子目录中。
*   给您的脚本文件名添加`.cgi`扩展名。

具体如何操作因服务器而异——如果您不确定，请咨询您的 ISP 或系统管理员。（例如，如果您正在使用 Apache，您可能需要为相关目录打开`ExecCGI`选项。）如果您正在使用`http.server`模块中的服务器，您应该使用`cgi-bin`子目录。

### 第二步：添加井号感叹号行

当您已经将脚本放在了正确的位置（并且可能给它指定了特定的文件名扩展名）时，您必须在脚本的开头添加一个井号感叹号行。我在第 1 章中提到，这是一种在不显式执行 Python 解释器的情况下执行脚本的方法。通常，这只是为了方便，但对于 CGI 脚本来说，这是至关重要的——没有它，Web 服务器将不知道如何执行您的脚本。（对于它来说，脚本可能是用某种其他编程语言编写的，例如 Perl 或 Ruby。）一般来说，只需在脚本开头添加以下行即可：

```python
#!/usr/bin/env python
```

请注意，它必须是第一行。（前面没有空行。）如果不起作用，您需要找出 Python 可执行文件的确切位置，并在井号感叹号行中使用完整路径，如下所示：

```python
#!/usr/bin/python
```

如果仍然不起作用，可能是因为存在一些您看不到的问题，即该行以`\r\n`结尾而不是简单地`\n`，这使得您的 Web 服务器感到困惑。请确保您以纯 UNIX 样式文本文件保存文件。

在 Windows 上，您使用 Python 二进制的完整路径，如下例所示：

```python
#!C:\Python311\python.exe
```

### 第三步：设置文件权限

您需要做的最后一件事（至少如果您的 Web 服务器运行在 UNIX 或 Linux 机器上）是设置正确的文件权限。您必须确保每个人都可以*读取*和*执行*您的脚本文件（否则 Web 服务器无法运行），但同时也确保只有*您*可以*写入*它（这样就没有人可以更改您的脚本）。

**提示**

有时，如果您在 Windows 上编辑一个脚本，并且它存储在 UNIX 磁盘服务器上（您可能通过 Samba 或 FTP 等访问它），在您更改脚本后，文件权限可能会被破坏。因此，如果您的脚本无法运行，请确保权限仍然正确。

更改文件权限（或文件*模式*）的 UNIX 命令是`chmod`。只需使用您的正常用户账户运行以下命令（如果您的脚本名为`somescript.cgi`），或者可能是一个专门为这类 Web 任务设置的账户。

```shell
chmod 755 somescript.cgi
```

在完成所有这些准备工作后，您应该能够像打开网页一样打开脚本，并使其执行。

**注意**

您不应将脚本作为本地文件在浏览器中打开。您必须使用完整的 HTTP URL 打开它，这样您实际上是通过 Web（通过您的 Web 服务器）获取它的。

您的 CGI 脚本通常不允许修改您计算机上的任何文件。如果您想允许它更改文件，您必须明确授予它这样做的能力。您有两个选项。如果您有 root（系统管理员）权限，您可以为您脚本创建一个特定的用户账户，并更改需要修改的文件的所属权。如果您没有 root 访问权限，您可以设置文件的权限，以便系统上的所有用户（包括用于运行您的 CGI 脚本的 Web 服务器）都可以写入该文件。您可以使用以下命令设置文件权限：

```shell
chmod 666 editable_file.txt
```

**警告**

使用文件模式 666 是一个潜在的安全风险。除非您知道自己在做什么，否则最好避免使用它。

## CGI 安全风险

使用 CGI 程序与一些安全问题相关。如果您允许您的 CGI 脚本写入服务器上的文件，这种能力可能会被用来破坏数据，除非您仔细编写程序。同样，如果您将用户提供的作为 Python 代码（例如，使用`exec`或`eval`）或作为 shell 命令（例如，使用`os.system`或使用`subprocess`模块）提供的数据评估，您可能会执行任意命令，这是一个*巨大*（就像*巨大无比*）的风险。即使将用户提供的字符串作为 SQL 查询的一部分也是危险的，除非您在将其用于 SQL 查询之前对其进行彻底的清理；所谓的 SQL 注入是一种常见的攻击或入侵系统的方式。

## 一个简单的 CGI 脚本

最简单的 CGI 脚本可能看起来像列表 15-4。

```python
#!/usr/bin/env python
print('Content-type: text/plain')
print() # 打印一个空行，以结束头部
print('Hello, world!')
```

**列表 15-4** 一个简单的 CGI 脚本

如果你将此保存为名为`simple1.cgi`的文件，并通过你的 Web 服务器打开它，你应该会看到一个只包含纯文本“Hello, world!”的网页。要能够通过 Web 服务器打开此文件，你必须将其放置在 Web 服务器可以访问的位置。在典型的 UNIX 环境中，将其放在你的主目录中名为`public_html`的目录中，就可以通过 URL `http://localhost/~username/simple1.cgi`（用`username`替换你的用户名）打开它。向你的 ISP 或系统管理员咨询详细信息。如果你使用`cgi-bin`目录，你也可以将其命名为`simple1.py`。

正如你所看到的，程序写入标准输出的所有内容（例如，使用`print`）最终都会出现在结果网页中——至少*几乎*所有内容。事实上，你首先打印的是 HTTP 头部，这些是关于页面的信息行。我这里唯一关心的头部是`Content-type`。正如你所看到的，`Content-type`短语后面跟着一个冒号、一个空格和类型名`text/plain`。这表示页面是纯文本。要表示 HTML，此行应如下所示：

```python
print('Content-type: text/html')
```

打印完所有头部后，打印一个空行以表示文档本身即将开始。正如你所看到的，在这种情况下，文档只是字符串`'Hello, world!'`。

## 使用 cgitb 进行调试

有时编程错误会导致你的程序因为未捕获的异常而终止，并显示堆栈跟踪。当通过 CGI 运行程序时，这很可能会导致 Web 服务器显示一个无用的错误消息，或者甚至只是一个黑色页面。如果你可以访问服务器日志（例如，如果你使用`http.server`），你可以在那里获取一些信息。但是，为了帮助你一般地调试 CGI 脚本，标准模块包含一个有用的模块，称为`cgitb`（用于 CGI 回溯）。通过导入它并调用其`enable`函数，你可以获得一个非常有用的网页，其中包含有关出错信息的详细信息。列表 15-5 给出了如何使用`cgitb`模块的一个示例。

```python
#!/usr/bin/env python
import cgitb; cgitb.enable()
print('Content-type: text/html\n')
print(1/0)
print('Hello, world!')
```

**列表 15-5** 调用回溯的 CGI 脚本（`faulty.cgi`）

图 15-2 显示了通过浏览器（通过 Web 服务器）访问此脚本的结果。

![](img/118156_4_En_15_Fig2_HTML.png)

一个显示 CGI 模块页面的截图。页面标题为零除错误。标题下方有简短描述、一个链接、一个示例程序代码，最后是答案。Python 版本和日期位于屏幕左上角。

**图 15-2** `cgitb` 模块的 CGI 回溯

请注意，你可能希望在开发程序后关闭`cgitb`功能，因为回溯页面并不适合你的程序的非专业用户.^(³⁹)

## 使用 cgi 模块

到目前为止，程序只产生了输出；它们没有使用任何形式的输入。输入是通过 HTML 表单（将在下一节中描述）作为键值对或*字段*提供的。你可以使用`cgi`模块中的`FieldStorage`类在你的 CGI 脚本中检索这些字段。当你创建你的`FieldStorage`实例（你应该只创建一个）时，它会从请求中获取输入变量（或字段），并通过类似字典的接口将它们呈现给你的程序。可以通过普通键查找访问`FieldStorage`的值，但由于一些技术细节（与文件上传有关，我们在这里不会处理），`FieldStorage`的元素并不是你真正想要的值。例如，如果你知道请求包含一个名为`name`的值，你无法简单地这样做：

```python
form = cgi.FieldStorage()
name = form['name']
```

你需要这样做：

```python
form = cgi.FieldStorage()
name = form['name'].value
```

获取值的一个稍微简单的方法是`getvalue`方法，它类似于字典方法`get`，但它返回项目`value`属性的值。以下是一个示例：

```python
form = cgi.FieldStorage()
name = form.getvalue('name', 'Unknown')
```

在上面的示例中，我提供了一个默认值（`'Unknown'`）。如果你不提供，则默认值为`None`。如果字段未填写，则使用默认值。

列表 15-6 包含一个使用`cgi.FieldStorage`的简单示例。

```python
#!/usr/bin/env python
import cgi
form = cgi.FieldStorage()
name = form.getvalue('name', 'world')
print('Content-type: text/plain\n')
print('Hello, {}!'.format(name))
```

**列表 15-6** 从 `FieldStorage` 检索单个值的 CGI 脚本（`simple2.cgi`）

**不使用表单调用 CGI 脚本**

CGI 脚本的输入通常来自已提交的 Web 表单，但也可以直接使用参数调用 CGI 程序。你这样做是在你的脚本 URL 后添加一个问号，然后添加由与号(&)分隔的键值对。例如，如果列表 15-6 中脚本的 URL 是`http://www.example.com/simple2.cgi`，你可以通过 URL `http://www.example.com/simple2.cgi?name=Gumby&age=42`调用它。如果你这样做，你应该从你的 CGI 脚本中获得消息“Hello, Gumby!”而不是“Hello, world!”。（注意，`age`参数没有使用。）你可以使用`urllib.parse`模块的`urlencode`方法创建这种类型的 URL 查询：

```python
>>> urlencode({'name': 'Gumby', 'age': '42'})
'age=42&name=Gumby'
```

你可以在自己的程序中使用这种策略，结合`urllib`，创建一个可以实际与 CGI 脚本交互的屏幕抓取程序。但是，如果你正在编写这种装置的两端（即服务器和客户端），你可能会更倾向于使用某种形式的 Web 服务（如本章中“Web 服务：正确抓取”部分所述）。

## 简单表单

现在你已经有了处理用户请求的工具；是时候创建一个用户可以提交的表单了。这个表单可以是单独的页面，但我会把它全部放在同一个脚本中。

要了解更多关于编写 HTML 表单（或 HTML 的一般知识），你可能需要找一本好的 HTML 书籍（你当地的书店可能有好几本）。你还可以在网上找到大量相关信息。而且，一如既往地，如果你发现某个页面看起来是你想要做的很好的例子，你可以在浏览器中选择“查看源代码”或类似选项来检查它的源代码（取决于你使用的浏览器）。

**注意**

从 CGI 脚本获取信息主要有两种方式：GET 方法和 POST 方法。就本章而言，这两种方法之间的区别并不重要。基本上，GET 用于检索信息，并将其查询编码在 URL 中；POST 可以用于任何类型的查询，但查询的编码方式略有不同。

让我们回到我们的脚本。扩展版本可以在列表 15-7 中找到。

```python
#!/usr/bin/env python
import cgi
form = cgi.FieldStorage()
name = form.getvalue('name', 'world')
print("""Content-type: text/html

<html>
<head><title>Greeting Page</title></head>
<body>
<h1>Hello, {}!</h1>
<form action="simple3.cgi" method="post">
  <p>Change name: <input type="text" name="name"></p>
  <p><input type="submit" value="Submit"></p>
</form>
</body>
</html>
""".format(name))
```

**列表 15-7** 带有 HTML 表单的问候脚本（`simple3.cgi`）

在这个脚本的开头，与之前一样，使用默认值`'world'`检索 CGI 参数`name`。如果你只是打开脚本并在浏览器中提交任何内容，将使用默认值。

然后打印一个简单的 HTML 页面，其中包含`name`作为标题的一部分。此外，这个页面还包含一个 HTML 表单，其`action`属性设置为脚本的名称本身（`simple3.cgi`）。这意味着如果表单被提交，你将被带回到同一个脚本。表单中唯一的输入元素是一个名为`name`的文本字段。因此，如果你提交一个新名称的字段，标题应该会改变，因为`name`参数现在有了值。

图 15-3 显示了通过 Web 服务器访问列表 15-7 中的脚本的结果。

![](img/118156_4_En_15_Fig3_HTML.png)

一个示例问候页面的截图。它读取 hello world 感叹号。之后是更改名称选项和提交按钮。

**图 15-3** 执行列表 15-7 中的 CGI 脚本的结果

## 使用 Web 框架

大多数人不会直接为任何严肃的 Web 应用程序编写 CGI 脚本；相反，他们使用 Web 框架，它为你做了很多繁重的工作。有很多这样的框架可供选择，我稍后会提到其中的一些——但现在，让我们坚持使用一个简单但非常有用的框架，称为 Flask（[`http://flask.pocoo.org`](http://flask.pocoo.org)）。它可以通过`pip`轻松安装。

```
$ pip install flask
```

假设你已经编写了一个计算 2 的幂的激动人心的函数。

```
def powers(n=10):
    return ', '.join(str(2**i) for i in range(n))
```

现在你想要让这个杰作对全世界开放！要使用 Flask 做到这一点，你首先需要使用适当的名称实例化`Flask`类，并告诉它哪个 URL 路径对应于你的函数。

```
from flask import Flask
app = Flask(__name__)
@app.route('/')
def powers(n=10):
    return ', '.join(str(2**i) for i in range(n))
```

如果你的脚本名为`powers.py`，你可以让 Flask 以以下方式运行，假设使用 UNIX 风格的 shell：

```
$ export FLASK_APP=powers.py
```

如果你使用 Windows 控制台（`CMD.exe`），请使用以下替代方案：

```
> SET FLASK_APP=powers.py
```

然后，在两种情况下，使用 Flask 启动 Web 服务器：

```
$ flask run
* Serving Flask app "powers"
* Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
```

最后两行是 Flask 的输出。如果你在浏览器中输入 URL，你应该看到`powers`返回的字符串，如图 15-4 所示。

![](img/118156_4_En_15_Fig4_HTML.png)

图 15-4 Flask Web 服务器中幂函数的输出

你也可以为你的函数提供一个更具体的路径。例如，如果你使用`route('/powers')`而不是`route('/')`，函数将在`http://127.0.0.1:5000/powers`可用。然后，你可以设置多个函数，每个函数都有自己的 URL。

你甚至可以为你的函数提供参数。你使用尖括号指定参数，所以你可能使用`'/powers/<n>'`，例如。在斜杠之后指定的任何内容都将作为名为`n`的关键字参数提供。它将是一个字符串，但在我们这个例子中我们想要一个整数。我们可以通过使用`route('/powers/<int:n>')`来添加这个转换。然后，在重新启动 Flask 后，如果你访问 URL `http://127.0.0.1:5000/powers/3`，你应该得到输出`1, 2, 4`。

Flask 有很多其他功能，其文档易于阅读。如果你想尝试简单的服务器端 Web 应用程序开发，我建议你看看它。

### 其他 Web 应用程序框架

有大量其他 Web 框架可供选择，既有大型的也有小型的。其中一些相当不为人知，而另一些则有定期的会议专门讨论它们。一些流行的框架列在表 15-2 中；对于更全面的列表，你应该查阅 Python 网页（[`https://wiki.python.org/moin/WebFrameworks`](https://wiki.python.org/moin/WebFrameworks)）。

表 15-2 Python Web 应用程序框架

| **名称** | **网站** |
| --- | --- |
| Django | [`https://djangoproject.com`](https://djangoproject.com) |
| TurboGears | [`http://turbogears.org`](http://turbogears.org) |
| web2py | [`http://web2py.com`](http://web2py.com) |
| Grok | [`https://pypi.org/project/grok/`](https://pypi.org/project/grok/) |
| Zope | [`https://pypi.org/project/Zope/`](https://pypi.org/project/Zope/) |
| Dash | [`https://plotly.com/dash/`](https://plotly.com/dash/) |

## 网络服务：正确进行网络抓取

网络服务有点像对计算机友好的网页。它们基于标准和协议，使程序能够在网络中交换信息，通常是一个程序（客户端或服务请求者）请求某些信息或服务，另一个程序（服务器或服务提供者）提供这些信息或服务。是的，这显然是显而易见的事情，它似乎也与第 14 章中讨论的网络编程非常相似，但也有一些不同。

网络服务通常在相当高的抽象级别上工作。它们使用 HTTP（“网络的协议”）作为底层协议。在此基础上，它们使用更多面向内容的协议，例如一些 XML 格式来编码请求和响应。这意味着网络服务器可以是网络服务的平台。正如本节标题所示，这是将网络抓取提升到另一个层次。您可以将网络服务视为为计算机化客户端设计的动态网页，而不是为人类消费。

网络服务有标准，可以非常深入地捕捉各种复杂性，但您也可以用绝对的简单性完成很多事情。在本节中，我仅对主题进行了简要介绍，并提供了一些指向您可能需要的工具和信息的指针。

注意

由于实现网络服务的方法很多，包括多种协议，并且每个网络服务系统可能提供多种服务，有时有必要以客户端可以自动解释的方式描述服务——即元服务。这种描述的标准是网络服务描述语言（WSDL）。WSDL 是一种 XML 格式，描述了诸如哪些方法可以通过服务访问，以及它们的参数和返回值。许多，如果不是大多数，网络服务工具包将包括对 WSDL 的支持，以及实际的服务协议，如 SOAP。

### RSS 及其相关内容

RSS，代表丰富网站摘要、RDF 网站摘要或真正简单的聚合（根据版本号而定），在其最简单的形式中，是一种在 XML 中列出新闻条目的格式。使 RSS 文档（或源）比静态文档更像服务的是，它们预计会定期（或不定期）更新。它们甚至可能是动态计算的，例如，代表博客或类似内容的最新添加。用于同一目的的新格式是 Atom。有关 RSS 及其相关的资源描述框架（RDF）的信息，请参阅[`https://www.w3.org/RDF/`](http://www.w3.org/RDF/)。有关 Atom 的规范，请参阅[`https://datatracker.ietf.org/doc/html/rfc4287`](https://datatracker.ietf.org/doc/html/rfc4287)。

有许多 RSS 阅读器，并且它们通常还可以处理其他格式，如 Atom。由于 RSS 格式处理起来非常简单，因此开发人员不断为其提出新的应用。例如，一些浏览器（如 Mozilla Firefox）允许您将 RSS 源书签，然后为您提供动态书签子菜单，其中包含单个新闻条目作为菜单项。RSS 也是播客的基础；播客本质上是一个列出声音文件的 RSS 源。

问题是，如果您想编写一个处理来自多个站点的源的客户程序，您必须准备解析多种不同的格式，并且您甚至可能需要解析源条目中找到的 HTML 片段。尽管您可以使用`BeautifulSoup`（或其面向 XML 的版本之一）来处理这个问题，但使用 Mark Pilgrim 的通用源解析器（[`https://pypi.python.org/pypi/feedparser`](https://pypi.python.org/pypi/feedparser)）可能是一个更好的主意，它处理多种源格式（包括 RSS 和 Atom，以及一些扩展），并支持一定程度的内容清理。Pilgrim 还写了一篇有用的文章，“不惜一切代价解析 RSS”([`http://xml.com/pub/a/2003/01/22/dive-into-xml.xhtml`](http://xml.com/pub/a/2003/01/22/dive-into-xml.xhtml))，以防您想自己处理一些清理工作。

### 使用 XML-RPC 进行远程过程调用

在简单的下载并解析机制 RSS 之上，是远程过程调用。远程过程调用是基本网络交互的一种抽象。您的客户端程序请求服务器程序执行某些计算并返回结果，但它都被伪装成简单的过程（或函数或方法）调用。在客户端代码中，它看起来像调用普通方法，但实际上被调用的对象实际上位于完全不同的机器上。可能这种类型的过程调用最简单的机制是 XML-RPC，它使用 HTTP 和 XML 实现网络通信。由于该协议没有语言特定的内容，因此使用一种语言编写的客户端程序可以调用另一种语言编写的服务器程序上的函数。

提示

尝试进行网络搜索，以找到大量其他适用于 Python 的 RPC 选项。

Python 标准库包括对客户端和服务器端 XML-RPC 编程的支持。有关使用 XML-RPC 的示例，请参阅第 22 章。

RPC 和 REST

尽管这两种机制相当不同，但远程过程调用可以与所谓的表示状态转移（Representational State Transfer，REST）风格的网络编程进行比较。REST 基于（或 RESTful）程序也允许客户端以编程方式访问服务器，但假设服务器程序没有隐藏状态。返回的数据由给定的 URL（或 HTTP POST 的情况中，客户端提供的附加数据）唯一确定。

有关 REST 的更多信息在网上很容易找到。例如，您可以从维基百科上的文章开始，在[`http://en.wikipedia.org/wiki/Representational_State_Transfer`](http://en.wikipedia.org/wiki/Representational_State_Transfer)。在 RESTful 编程中广泛使用的简单而优雅的协议是 JavaScript 对象表示法（JavaScript Object Notation，JSON），它允许您以纯文本格式表示复杂对象。您可以在`json`标准库模块中找到对 JSON 的支持。

### SOAP

SOAP^(⁴⁰)也是一种交换消息的协议，其底层技术是 XML 和 HTTP。与 XML-RPC 一样，SOAP 支持远程过程调用，但 SOAP 规范比 XML-RPC 复杂得多。SOAP 是异步的，支持关于路由的元请求，并且有一个复杂的类型系统（与 XML-RPC 的简单固定类型集相比）。

Python 没有单一的 SOAP 工具包标准。您可能想考虑 Twisted ([`http://twistedmatrix.com`](http://twistedmatrix.com))、ZSI ([`http://pywebsvcs.sf.net`](http://pywebsvcs.sf.net))或 SOAPy ([`http://soapy.sf.net`](http://soapy.sf.net))。有关 SOAP 格式的更多信息，请参阅[`http://www.w3.org/TR/soap`](http://www.w3.org/TR/soap)。

## 摘要

以下是本章涵盖主题的总结：

*   **屏幕抓取**：这是自动下载网页并从中提取信息的实践。Tidy 程序及其库版本是修复在使用 HTML 解析器之前格式不正确的 HTML 的有用工具。另一个选择是使用 Beautiful Soup，它对混乱的输入非常宽容。
*   **CGI**：公共网关接口是一种创建动态网页的方式，通过使网络服务器运行并与你的程序通信来显示结果。`cgi`和`cgitb`模块是编写 CGI 脚本的有用工具。CGI 脚本通常从 HTML 表单中调用。
*   **Flask**：一个简单的 Web 框架，允许你将代码发布为 Web 应用程序，而不必过多担心 Web 方面的事情。
*   **Web 应用程序框架**：在 Python 中开发大型、复杂的 Web 应用程序时，Web 应用程序框架几乎是必需的。Flask 是简单项目的良好选择。对于更大的项目，你可能想考虑像 Django 或 TurboGears 这样的东西。
*   **Web 服务**：Web 服务对程序来说就像（动态）网页对人一样。你可以将其视为在更高层次抽象上进行网络编程的一种方式。常见的 Web 服务标准包括 RSS（及其相关技术，RDF 和 Atom）、XML-RPC 和 SOAP。

### 本章新功能

| 函数 | 描述 |
| --- | --- |
| `cgitb.enable()` | 启用 CGI 脚本中的跟踪回溯 |

### 接下来是什么？

我相信你已经通过运行它们来测试了你编写的程序。在下一章中，你将学习如何真正地测试它们——彻底和有系统地，也许甚至着迷（如果你幸运的话）。