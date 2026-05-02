# Simulate the concurrent activity of three clients
messages = ["Hello, Twisted Server!", "How are you?", "Goodbye!"]
d = simulate_concurrent_clients(messages)
d.addCallback(lambda _: reactor.stop())
reactor.run()
Listing 14-11
Multiple Concurrent Clients Using Twisted
```
Now let’s look a bit closer at the client code (Listing 14-11). `TwistedClientFactory` is responsible for creating new instances of the protocol when the client connects to the server. The `self.transport.write` call is similar to the server usage and is used to send data to the server. Similarly, `self.transport.loseConnection` is used to close the connection after receiving a response from the server.

The `reactor.connectTCP` function is used to connect to a TCP server, and the `TwistedClientFactory` is used to instantiate the client protocol and handle connection events. The use of `defer.Deferred` and `defer.DeferredList` is part of Twisted’s handling of asynchronous operations. A `Deferred` represents an ongoing asynchronous operation. In the code, `defer.DeferredList(deferreds)` is used to wait for all client connections to complete before stopping the reactor.

Again, the best way to test the operation of these two programs will be to operate in two different terminals. In the first terminal we start the server with the following command:

```
$ python twisted_server.py
```
The server will not give any output messages but is active and waiting for clients. Then, in the other terminal we start the clients with the following command:

```
$ python twisted_clients.py
```
Once the clients have started, the two terminals will be filled with messages corresponding to the connections established and the texts exchanged with the server, as shown in Figure 14-4.

![](img/118156_4_En_14_Fig4_HTML.png)
Two command prompts depict a twisted server and clients. Clients establish connections, send messages, receive responses, and close connections. Server receives messages and handles connections accordingly.

Figure 14-4
The twisted server and clients are running in the two terminals

As noted earlier, there is a lot more to the Twisted framework than what I’ve shown you here. If you’re interested in learning more, you should check out the online documentation, available at the Twisted website ([`http://twistedmatrix.com`](http://twistedmatrix.com)).

## Summary

This chapter has given you a taste of several approaches to network programming in Python. Which approach you choose will depend on your specific needs and preferences. Once you’ve chosen, you will, most likely, need to learn more about the specific method. Here are some of the topics this chapter touched upon:

*   **Sockets and the socket module:** Sockets are information channels that let programs (processes) communicate, possibly across a network. The `socket` module gives you low-level access to both client and server sockets. Server sockets listen at a given address for client connections, while clients simply connect directly.

*   **Urllib3:** This module lets you read and download data from various servers, given a URL to the data source.

*   **The socketserver** **and http.server** **frameworks:** This is a network of synchronous server base classes, found in the standard library, which lets you write servers quite easily. There is even support for simple web (HTTP) servers with CGI. If you want to handle several connections simultaneously, you need to use a *forking* or *threading* mix-in class.

*   **Asyncio:** This module lets you handle a set of connections and find out which ones are ready for reading and writing, which means that you can serve several connections piecemeal, in a round-robin fashion. This gives the illusion of handling several connections at the same time and, although superficially a bit more complicated to code, is a much more scalable and efficient solution than threading or forking.

*   **Twisted:** This framework, from Twisted Matrix Laboratories, is very rich and complex, with support for most major network protocols. Even though it is large and some of the idioms used may seem a bit foreign, basic usage is very simple and intuitive. The Twisted framework is also asynchronous, so it’s very efficient and scalable. If you have Twisted available, it may very well be the best choice for many custom network applications.

### What Now?

You thought we were finished with network stuff now, huh? Not a chance. The next chapter deals with a quite specialized and much publicized entity in the world of networking: the Web.

# 15. Python and the Web

This chapter tackles some aspects of web programming with Python. This is a really vast area, but I’ve selected two main topics for your amusement: screen scraping and CGI. (We’ll also dive into screen scraping in more detail in a dedicated activity in Chapter 29.)

In addition, I will give you some pointers for finding the proper toolkits for more advanced web application and web service development.



## 屏幕抓取

屏幕抓取，或称为*网络抓取*，是一个过程，其中你的程序下载网页并从中提取信息。这是一种有用的技术，适用于任何在线页面，其中包含你想要在程序中使用的信息。当然，如果相关的网页是动态的，即它会随时间变化，那么它就特别有用。否则，你只需下载一次，然后手动提取信息即可。（当然，理想的情况是，信息可以通过*网络服务*获得，如本章后面所讨论的。）

从概念上讲，这种技术非常简单。你下载数据并分析它。例如，你可以简单地使用`urllib3`获取网页的 HTML 源代码，然后使用正则表达式（见第 10 章）或其他技术提取信息。假设，例如，你想要从 Python 职位板（`http://python.org/jobs`）中提取各种雇主名称和网站。你浏览源代码，看到名称和 URL 可以像这样作为链接找到：

```
Python Engineer
```

列表 15-1 展示了使用`urllib`和`re`提取所需信息的示例程序。

```
from urllib.request import urlopen
import re
p = re.compile('(.*?)')
text = urlopen('http://python.org/jobs').read().decode()
for url, name in p.findall(text):
print('{} ({})'.format(name, url))
```

代码当然可以改进，但它的工作效果相当不错。然而，这种方法至少有三个弱点。

*   正则表达式并不完全易读。对于更复杂的 HTML 代码和更复杂的查询，表达式可能会变得更加复杂，难以维护。

*   它没有处理 HTML 的特殊性，如 CDATA 部分和字符实体（如`&`）。如果你遇到这样的怪物，程序很可能会失败。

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

```
宠物店
投诉
我们绝对不能接受退货的鹦鹉。
死去的宠物
我们的宠物有时可能会休息，但很少在保修期内死亡。
新闻
我们刚刚收到一只非常漂亮的鹦鹉。
它真的很漂亮。
挪威蓝
羽毛和哀鸣行为
更多信息
特点：

美丽的羽毛
```

以下是 Tidy 修复后的版本：

```

宠物店
投诉
我们绝对不能接受退货的鹦鹉。
死去的宠物
我们的宠物有时可能会休息，但很少在保修期内死亡。
新闻
我们刚刚收到一只非常漂亮的鹦鹉。
它真的很漂亮。

挪威蓝
羽毛和

哀鸣行为
更多信息
特点：

美丽的羽毛
```

当然，Tidy 不能修复 HTML 文件中的所有问题，但它确保它格式良好（即所有元素都正确嵌套），这使得你更容易解析它。

### 获取 Tidy

有几个 Python 包装器用于 Tidy 库，哪个是最新的似乎有些变化。如果你使用 pip，你可以通过使用以下命令查看你的选项：

```
$ pip search tidy
```

一个好的候选者是 PyTidyLib，你可以按照以下方式安装：

```
$ pip install pytidylib
```

尽管如此，你并不*必须*安装库的包装器。如果你正在运行某种类型的 UNIX 或 Linux 机器，你很可能有 Tidy 的命令行版本。无论你使用什么操作系统，你都可以从 Tidy 网站（`http://html-tidy.org`）获取可执行二进制文件。一旦你有了二进制版本，你可以使用`subprocess`模块（或一些`popen`函数）来运行 Tidy 程序。例如，假设你有一个名为`messy.xhtml`的混乱 HTML 文件，并且你有 Tidy 的命令行版本在你的执行路径中，以下程序将运行 Tidy 并打印结果：

```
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

表 15-1

HTMLParser 回调方法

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

```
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

```
$ pip install beautifulsoup4
```

你可能想进行`pip search`以查看是否有更新的版本。安装 Beautiful Soup 后，提取 Python 工作板上的 Python 工作的运行示例变得非常简单，并且非常易于阅读，如列表 15-3 所示。现在，我不再检查 URL 的内容，而是导航文档的结构。

```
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

### 第一步：准备 Web 服务器

我假设您有权访问 Web 服务器——换句话说，您可以将内容放在 Web 上。通常，这涉及到将您的网页、图像等放入特定目录（在 UNIX 中，通常称为`public_html`）。如果您不知道如何做，您应该咨询您的互联网服务提供商（ISP）或系统管理员。

提示

如果您正在运行 macOS，Apache Web 服务器是操作系统安装的一部分。您可以通过系统首选项中的共享偏好设置，通过选中 Web 共享选项来开启它。

如果您只是想进行一些实验，您可以直接使用 Python 中的`http.server`模块运行一个临时的 Web 服务器。作为一个模块，它可以通过在 Python 可执行文件中提供`-m`开关来导入和运行。如果您向模块添加`--cgi`，生成的服务器将支持 CGI。请注意，服务器将在您运行它的目录中提供文件，所以请确保您那里没有任何秘密内容。

```
$ python -m http.server --cgi
Serving HTTP on 0.0.0.0 port 8000 ...
```

如果您现在将浏览器指向`http://127.0.0.1:8000`或`http://localhost:8000`，您应该看到服务器运行目录的列表，如图 15-1 所示。您还应该看到服务器告诉您有关连接的信息。

![](img/118156_4_En_15_Fig1_HTML.png)

一个屏幕截图显示了目录列表主页。它列出了二十个目录，包括 Anaconda、cache、conda、condarc、continuum、docker、dotnet、keras、origin 和其他。

图 15-1

http.server Web 服务器主页

您的 CGI 程序也必须放在一个可以通过 Web 访问的目录中。此外，它们必须以某种方式被识别为 CGI 脚本，这样 Web 服务器就不会仅仅将纯源代码作为网页提供。有两种典型的方法可以做到这一点：

*   将脚本放在名为`cgi-bin`的子目录中。

*   给您的脚本文件名添加`.cgi`扩展名。

具体如何操作因服务器而异——如果您不确定，请咨询您的 ISP 或系统管理员。（例如，如果您正在使用 Apache，您可能需要为相关目录打开`ExecCGI`选项。）如果您正在使用`http.server`模块中的服务器，您应该使用`cgi-bin`子目录。

### 第二步：添加井号感叹号行

当您已经将脚本放在了正确的位置（并且可能给它指定了特定的文件名扩展名）时，您必须在脚本的开头添加一个井号感叹号行。我在第 1 章中提到，这是一种在不显式执行 Python 解释器的情况下执行脚本的方法。通常，这只是为了方便，但对于 CGI 脚本来说，这是至关重要的——没有它，Web 服务器将不知道如何执行您的脚本。（对于它来说，脚本可能是用某种其他编程语言编写的，例如 Perl 或 Ruby。）一般来说，只需在脚本开头添加以下行即可：

```
#!/usr/bin/env python
```

请注意，它必须是第一行。（前面没有空行。）如果不起作用，您需要找出 Python 可执行文件的确切位置，并在井号感叹号行中使用完整路径，如下所示：

```
#!/usr/bin/python
```

如果仍然不起作用，可能是因为存在一些您看不到的问题，即该行以`\r\n`结尾而不是简单地`\n`，这使得您的 Web 服务器感到困惑。请确保您以纯 UNIX 样式文本文件保存文件。

在 Windows 上，您使用 Python 二进制的完整路径，如下例所示：

```
#!C:\Python311\python.exe
```

### 第三步：设置文件权限

您需要做的最后一件事（至少如果您的 Web 服务器运行在 UNIX 或 Linux 机器上）是设置正确的文件权限。您必须确保每个人都可以*读取*和*执行*您的脚本文件（否则 Web 服务器无法运行），但同时也确保只有*您*可以*写入*它（这样就没有人可以更改您的脚本）。

提示

有时，如果您在 Windows 上编辑一个脚本，并且它存储在 UNIX 磁盘服务器上（您可能通过 Samba 或 FTP 等访问它），在您更改脚本后，文件权限可能会被破坏。因此，如果您的脚本无法运行，请确保权限仍然正确。

更改文件权限（或文件*模式*）的 UNIX 命令是`chmod`。只需使用您的正常用户账户运行以下命令（如果您的脚本名为`somescript.cgi`），或者可能是一个专门为这类 Web 任务设置的账户。

```
chmod 755 somescript.cgi
```

在完成所有这些准备工作后，您应该能够像打开网页一样打开脚本，并使其执行。

注意

您不应将脚本作为本地文件在浏览器中打开。您必须使用完整的 HTTP URL 打开它，这样您实际上是通过 Web（通过您的 Web 服务器）获取它的。

您的 CGI 脚本通常不允许修改您计算机上的任何文件。如果您想允许它更改文件，您必须明确授予它这样做的能力。您有两个选项。如果您有 root（系统管理员）权限，您可以为您脚本创建一个特定的用户账户，并更改需要修改的文件的所属权。如果您没有 root 访问权限，您可以设置文件的权限，以便系统上的所有用户（包括用于运行您的 CGI 脚本的 Web 服务器）都可以写入该文件。您可以使用以下命令设置文件权限：

```
chmod 666 editable_file.txt
```

警告

使用文件模式 666 是一个潜在的安全风险。除非您知道自己在做什么，否则最好避免使用它。

### CGI 安全风险

使用 CGI 程序与一些安全问题相关。如果您允许您的 CGI 脚本写入服务器上的文件，这种能力可能会被用来破坏数据，除非您仔细编写程序。同样，如果您将用户提供的作为 Python 代码（例如，使用`exec`或`eval`）或作为 shell 命令（例如，使用`os.system`或使用`subprocess`模块）提供的数据评估，您可能会执行任意命令，这是一个*巨大*（就像*巨大无比*）的风险。即使将用户提供的字符串作为 SQL 查询的一部分也是危险的，除非您在将其用于 SQL 查询之前对其进行彻底的清理；所谓的 SQL 注入是一种常见的攻击或入侵系统的方式。



### 一个简单的 CGI 脚本

最简单的 CGI 脚本可能看起来像列表 15-4。

```
#!/usr/bin/env python
print('Content-type: text/plain')
print() # 打印一个空行，以结束头部
print('Hello, world!')
列表 15-4
一个简单的 CGI 脚本
```

如果你将此保存为名为`simple1.cgi`的文件，并通过你的 Web 服务器打开它，你应该会看到一个只包含纯文本“Hello, world!”的网页。要能够通过 Web 服务器打开此文件，你必须将其放置在 Web 服务器可以访问的位置。在典型的 UNIX 环境中，将其放在你的主目录中名为`public_html`的目录中，就可以通过 URL `http://localhost/~username/simple1.cgi`（用`username`替换你的用户名）打开它。向你的 ISP 或系统管理员咨询详细信息。如果你使用`cgi-bin`目录，你也可以将其命名为`simple1.py`。

正如你所看到的，程序写入标准输出的所有内容（例如，使用`print`）最终都会出现在结果网页中——至少*几乎*所有内容。事实上，你首先打印的是 HTTP 头部，这些是关于页面的信息行。我这里唯一关心的头部是`Content-type`。正如你所看到的，`Content-type`短语后面跟着一个冒号、一个空格和类型名`text/plain`。这表示页面是纯文本。要表示 HTML，此行应如下所示：

```
print('Content-type: text/html')
```

打印完所有头部后，打印一个空行以表示文档本身即将开始。正如你所看到的，在这种情况下，文档只是字符串`'Hello, world!'`。

### 使用 cgitb 进行调试

有时编程错误会导致你的程序因为未捕获的异常而终止，并显示堆栈跟踪。当通过 CGI 运行程序时，这很可能会导致 Web 服务器显示一个无用的错误消息，或者甚至只是一个黑色页面。如果你可以访问服务器日志（例如，如果你使用`http.server`），你可以在那里获取一些信息。但是，为了帮助你一般地调试 CGI 脚本，标准模块包含一个有用的模块，称为`cgitb`（用于 CGI 回溯）。通过导入它并调用其`enable`函数，你可以获得一个非常有用的网页，其中包含有关出错信息的详细信息。列表 15-5 给出了如何使用`cgitb`模块的一个示例。

```
#!/usr/bin/env python
import cgitb; cgitb.enable()
print('Content-type: text/html\n')
print(1/0)
print('Hello, world!')
列表 15-5
调用回溯的 CGI 脚本（faulty.cgi）
```

图 15-2 显示了通过浏览器（通过 Web 服务器）访问此脚本的结果。

![](img/118156_4_En_15_Fig2_HTML.png)

一个显示 CGI 模块页面的截图。页面标题为零除错误。标题下方有简短描述、一个链接、一个示例程序代码，最后是答案。Python 版本和日期位于屏幕左上角。

图 15-2

cgitb 模块的 CGI 回溯

请注意，你可能希望在开发程序后关闭`cgitb`功能，因为回溯页面并不适合你的程序的非专业用户.^(³⁹)

### 使用 cgi 模块

到目前为止，程序只产生了输出；它们没有使用任何形式的输入。输入是通过 HTML 表单（将在下一节中描述）作为键值对或*字段*提供的。你可以使用`cgi`模块中的`FieldStorage`类在你的 CGI 脚本中检索这些字段。当你创建你的`FieldStorage`实例（你应该只创建一个）时，它会从请求中获取输入变量（或字段），并通过类似字典的接口将它们呈现给你的程序。可以通过普通键查找访问`FieldStorage`的值，但由于一些技术细节（与文件上传有关，我们在这里不会处理），`FieldStorage`的元素并不是你真正想要的值。例如，如果你知道请求包含一个名为`name`的值，你无法简单地这样做：

```
form = cgi.FieldStorage()
name = form['name']
```

你需要这样做：

```
form = cgi.FieldStorage()
name = form['name'].value
```

获取值的一个稍微简单的方法是`getvalue`方法，它类似于字典方法`get`，但它返回项目`value`属性的值。以下是一个示例：

```
form = cgi.FieldStorage()
name = form.getvalue('name', 'Unknown')
```

在上面的示例中，我提供了一个默认值（`'Unknown'`）。如果你不提供，则默认值为`None`。如果字段未填写，则使用默认值。

列表 15-6 包含一个使用`cgi.FieldStorage`的简单示例。

```
#!/usr/bin/env python
import cgi
form = cgi.FieldStorage()
name = form.getvalue('name', 'world')
print('Content-type: text/plain\n')
print('Hello, {}!'.format(name))
列表 15-6
从 FieldStorage 检索单个值的 CGI 脚本（simple2.cgi）
```

不使用表单调用 CGI 脚本

CGI 脚本的输入通常来自已提交的 Web 表单，但也可以直接使用参数调用 CGI 程序。你这样做是在你的脚本 URL 后添加一个问号，然后添加由与号(&)分隔的键值对。例如，如果列表 15-6 中脚本的 URL 是`http://www.example.com/simple2.cgi`，你可以通过 URL `http://www.example.com/simple2.cgi?name=Gumby&age=42`调用它。如果你这样做，你应该从你的 CGI 脚本中获得消息“Hello, Gumby!”而不是“Hello, world!”。（注意，`age`参数没有使用。）你可以使用`urllib.parse`模块的`urlencode`方法创建这种类型的 URL 查询：

```
>>> urlencode({'name': 'Gumby', 'age': '42'})
'age=42&name=Gumby'
```

你可以在自己的程序中使用这种策略，结合`urllib`，创建一个可以实际与 CGI 脚本交互的屏幕抓取程序。但是，如果你正在编写这种装置的两端（即服务器和客户端），你可能会更倾向于使用某种形式的 Web 服务（如本章中“Web 服务：正确抓取”部分所述）。



### 简单表单

现在你已经有了处理用户请求的工具；是时候创建一个用户可以提交的表单了。这个表单可以是单独的页面，但我会把它全部放在同一个脚本中。

要了解更多关于编写 HTML 表单（或 HTML 的一般知识），你可能需要找一本好的 HTML 书籍（你当地的书店可能有好几本）。你还可以在网上找到大量相关信息。而且，一如既往地，如果你发现某个页面看起来是你想要做的很好的例子，你可以在浏览器中选择“查看源代码”或类似选项来检查它的源代码（取决于你使用的浏览器）。

注意

从 CGI 脚本获取信息主要有两种方式：GET 方法和 POST 方法。就本章而言，这两种方法之间的区别并不重要。基本上，GET 用于检索信息，并将其查询编码在 URL 中；POST 可以用于任何类型的查询，但查询的编码方式略有不同。

让我们回到我们的脚本。扩展版本可以在列表 15-7 中找到。

```
#!/usr/bin/env python
import cgi
form = cgi.FieldStorage()
name = form.getvalue('name', 'world')
print("""Content-type: text/html

问候页面

你好， {}！

更改名称

""".format(name))
列表[15-7]
带有 HTML 表单的问候脚本（simple3.cgi）
```

在这个脚本的开头，与之前一样，使用默认值`'world'`检索 CGI 参数`name`。如果你只是打开脚本并在浏览器中提交任何内容，将使用默认值。

然后打印一个简单的 HTML 页面，其中包含`name`作为标题的一部分。此外，这个页面还包含一个 HTML 表单，其`action`属性设置为脚本的名称本身（`simple3.cgi`）。这意味着如果表单被提交，你将被带回到同一个脚本。表单中唯一的输入元素是一个名为`name`的文本字段。因此，如果你提交一个新名称的字段，标题应该会改变，因为`name`参数现在有了值。

图 15-3 显示了通过 Web 服务器访问列表 15-7 中的脚本的结果。

![](img/118156_4_En_15_Fig3_HTML.png)

一个示例问候页面的截图。它读取 hello world 感叹号。之后是更改名称选项和提交按钮。

图 15-3

执行列表 15-7 中的 CGI 脚本的结果

## 使用 Web 框架

大多数人不会直接为任何严肃的 Web 应用程序编写 CGI 脚本；相反，他们使用*Web 框架*，它为你做了很多繁重的工作。有*很多*这样的框架可供选择，我稍后会提到其中的一些——但现在，让我们坚持使用一个简单但非常有用的框架，称为 Flask（[`http://flask.pocoo.org`](http://flask.pocoo.org)）。它可以通过`pip`轻松安装。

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

Flask Web 服务器的示例输出页面的截图。它读取 1, 2, 4, 8, 16, 32, 64, 128, 256 和 512。

图 15-4

Flask Web 服务器中幂函数的输出

你也可以为你的函数提供一个更具体的路径。例如，如果你使用`route('/powers')`而不是`route('/')`，函数将在`http://127.0.0.1:5000/powers`可用。然后，你可以设置多个函数，每个函数都有自己的 URL。

你甚至可以为你的函数提供参数。你使用尖括号指定参数，所以你可能使用`'/powers/<n>'`，例如。在斜杠之后指定的任何内容都将作为名为`n`的关键字参数提供。它将是一个字符串，但在我们这个例子中我们想要一个整数。我们可以通过使用`route('/powers/<int:n>')`来添加这个转换。然后，在重新启动 Flask 后，如果你访问 URL `http://127.0.0.1:5000/powers/3`，你应该得到输出`1, 2, 4`。

Flask 有很多其他功能，其文档易于阅读。如果你想尝试简单的服务器端 Web 应用程序开发，我建议你看看它。

### 其他 Web 应用程序框架

有大量其他 Web 框架可供选择，既有大型的也有小型的。其中一些相当不为人知，而另一些则有定期的会议专门讨论它们。一些流行的框架列在表 15-2 中；对于更全面的列表，你应该查阅 Python 网页（[`https://wiki.python.org/moin/WebFrameworks`](https://wiki.python.org/moin/WebFrameworks)）。

表 15-2

Python Web 应用程序框架

| **名称** | **网站** |
| --- | --- |
| Django | [`https://djangoproject.com`](https://djangoproject.com) |
| TurboGears | [`http://turbogears.org`](http://turbogears.org) |
| web2py | [`http://web2py.com`](http://web2py.com) |
| Grok | [`https://pypi.org/project/grok/`](https://pypi.org/project/grok/) |
| Zope | [`https://pypi.org/project/Zope/`](https://pypi.org/project/Zope/) |
| Dash | [`https://plotly.com/dash/`](https://plotly.com/dash/) |



## 网络服务：正确进行网络抓取

网络服务有点像对计算机友好的网页。它们基于标准和协议，使程序能够在网络中交换信息，通常是一个程序（客户端或*服务请求者*）请求某些信息或服务，另一个程序（服务器或*服务提供者*）提供这些信息或服务。是的，这显然是显而易见的事情，它似乎也与第 14 章中讨论的网络编程非常相似，但也有一些不同。

网络服务通常在相当高的抽象级别上工作。它们使用 HTTP（“网络的协议”）作为底层协议。在此基础上，它们使用更多面向内容的协议，例如一些 XML 格式来编码请求和响应。这意味着网络服务器可以是网络服务的平台。正如本节标题所示，这是将网络抓取提升到另一个层次。您可以将网络服务视为为计算机化客户端设计的动态网页，而不是为人类消费。

网络服务有标准，可以非常深入地捕捉各种复杂性，但您也可以用绝对的简单性完成很多事情。在本节中，我仅对主题进行了简要介绍，并提供了一些指向您可能需要的工具和信息的指针。

注意

由于实现网络服务的方法很多，包括多种协议，并且每个网络服务系统可能提供多种服务，有时有必要以客户端可以自动解释的方式描述服务——即*元*服务。这种描述的标准是网络服务描述语言（WSDL）。WSDL 是一种 XML 格式，描述了诸如哪些方法可以通过服务访问，以及它们的参数和返回值。许多，如果不是大多数，网络服务工具包将包括对 WSDL 的支持，以及实际的服务协议，如 SOAP。

### RSS 及其相关内容

RSS，代表丰富网站摘要、RDF 网站摘要或真正简单的聚合（根据版本号而定），在其最简单的形式中，是一种在 XML 中列出新闻条目的格式。使 RSS 文档（或*源*）比静态文档更像服务的是，它们预计会定期（或不定期）更新。它们甚至可能是动态计算的，例如，代表博客或类似内容的最新添加。用于同一目的的新格式是 Atom。有关 RSS 及其相关的资源描述框架（RDF）的信息，请参阅`https://`[`www.w3.org/RDF/`](http://www.w3.org/RDF/)。有关 Atom 的规范，请参阅[`https://datatracker.ietf.org/doc/html/rfc4287`](https://datatracker.ietf.org/doc/html/rfc4287)。

有许多 RSS 阅读器，并且它们通常还可以处理其他格式，如 Atom。由于 RSS 格式处理起来非常简单，因此开发人员不断为其提出新的应用。例如，一些浏览器（如 Mozilla Firefox）允许您将 RSS 源书签，然后为您提供动态书签子菜单，其中包含单个新闻条目作为菜单项。RSS 也是播客的基础；播客本质上是一个列出声音文件的 RSS 源。

问题是，如果您想编写一个处理来自多个站点的源的客户程序，您必须准备解析多种不同的格式，并且您甚至可能需要解析源条目中找到的 HTML 片段。尽管您可以使用`BeautifulSoup`（或其面向 XML 的版本之一）来处理这个问题，但使用 Mark Pilgrim 的通用源解析器（[`https://pypi.python.org/pypi/feedparser`](https://pypi.python.org/pypi/feedparser)）可能是一个更好的主意，它处理多种源格式（包括 RSS 和 Atom，以及一些扩展），并支持一定程度的内容清理。Pilgrim 还写了一篇有用的文章，“不惜一切代价解析 RSS”([`http://xml.com/pub/a/2003/01/22/dive-into-xml.xhtml`](http://xml.com/pub/a/2003/01/22/dive-into-xml.xhtml))，以防您想自己处理一些清理工作。

### 使用 XML-RPC 进行远程过程调用

在简单的*下载并解析*机制 RSS 之上，是远程过程调用。远程过程调用是基本网络交互的一种抽象。您的客户端程序请求服务器程序执行某些计算并返回结果，但它都被伪装成简单的过程（或函数或方法）调用。在客户端代码中，它看起来像调用普通方法，但实际上被调用的对象实际上位于完全不同的机器上。可能这种类型的过程调用最简单的机制是 XML-RPC，它使用 HTTP 和 XML 实现网络通信。由于该协议没有语言特定的内容，因此使用一种语言编写的客户端程序可以调用另一种语言编写的服务器程序上的函数。

提示

尝试进行网络搜索，以找到大量其他适用于 Python 的 RPC 选项。

Python 标准库包括对客户端和服务器端 XML-RPC 编程的支持。有关使用 XML-RPC 的示例，请参阅第 22 章。

RPC 和 REST

尽管这两种机制相当不同，但远程过程调用可以与所谓的表示状态转移（Representational State Transfer，REST）风格的网络编程进行比较。REST 基于（或 RESTful）程序也允许客户端以编程方式访问服务器，但假设服务器程序没有隐藏状态。返回的数据由给定的 URL（或 HTTP POST 的情况中，客户端提供的附加数据）唯一确定。

有关 REST 的更多信息在网上很容易找到。例如，您可以从维基百科上的文章开始，在[`http://en.wikipedia.org/wiki/Representational_State_Transfer`](http://en.wikipedia.org/wiki/Representational_State_Transfer)。在 RESTful 编程中广泛使用的简单而优雅的协议是 JavaScript 对象表示法（JavaScript Object Notation，JSON），它允许您以纯文本格式表示复杂对象。您可以在`json`标准库模块中找到对 JSON 的支持。

### SOAP

SOAP^(⁴⁰)也是一种交换消息的协议，其底层技术是 XML 和 HTTP。与 XML-RPC 一样，SOAP 支持远程过程调用，但 SOAP 规范比 XML-RPC 复杂得多。SOAP 是异步的，支持关于路由的元请求，并且有一个复杂的类型系统（与 XML-RPC 的简单固定类型集相比）。

Python 没有单一的 SOAP 工具包标准。您可能想考虑 Twisted ([`http://twistedmatrix.com`](http://twistedmatrix.com))、ZSI ([`http://pywebsvcs.sf.net`](http://pywebsvcs.sf.net))或 SOAPy ([`http://soapy.sf.net`](http://soapy.sf.net))。有关 SOAP 格式的更多信息，请参阅`http://`[`www.w3.org/TR/soap`](http://www.w3.org/TR/soap)。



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

脚注 1 2

# 16. 测试，1-2-3

你怎么知道你的程序工作正常？你能一直依赖自己编写无瑕疵的代码吗？不冒犯之意，我猜这不太可能。当然，在大多数时候，用 Python 编写正确的代码很容易，但你的代码可能存在错误。

调试是程序员生活中的一件事——编程工艺的一个组成部分。然而，开始调试的唯一方法就是*运行你的程序*。对吗？仅仅运行你的程序可能还不够。例如，如果你编写了一个以某种方式处理文件的程序，你需要一些文件来运行它。或者如果你编写了一个包含数学函数的实用库，你需要为这些函数提供参数才能使代码运行。

程序员一直在做这类事情。在编译型语言中，循环类似于“编辑、编译、运行”，来回反复。在某些情况下，甚至让程序编译出来可能都是一个问题，因此程序员只是在不同地编辑和编译之间切换。在 Python 中，没有编译步骤——你只需编辑和运行。运行你的程序就是测试的全部内容。

在本章中，我讨论了测试的基础知识。我给你一些关于如何让测试成为你的编程习惯的注意事项，并展示了编写测试的有用工具。除了标准库中的测试和配置文件工具之外，我还展示了如何使用代码分析器 PyChecker 和 PyLint。

有关编程实践和哲学的更多信息，请参阅第 19 章。在那里，我还提到了日志记录，它与测试有些相关。

## 先测试，后编码

为了规划变化和灵活性，这对于你的代码能够存活到你的开发过程结束至关重要，为程序的各种部分设置测试（所谓的单元测试）非常重要。这也是设计应用程序的一个非常实用和实际的方面。与其直观的“编写一点代码，测试一点”实践相比，极限编程群体引入了高度有用但有些反直觉的格言“测试一点，编码一点”。

换句话说，先测试后编码。这也被称为*测试驱动编程*。虽然这种做法一开始可能不熟悉，但它可以带来许多优势，并且随着时间的推移会逐渐适应。最终，一旦你使用了一段时间的测试驱动编程，编写没有测试的代码可能会显得非常落后。

### 精确的需求规范

在开发软件时，你必须首先知道软件应该解决什么问题——它应该达到什么目标。你可以通过编写*需求规范*来明确程序的目标，这是一份文档（或只是一些快速笔记），描述程序必须满足的要求。然后，在稍后的某个时间点，很容易检查这些要求是否确实得到满足。但许多程序员不喜欢编写报告，通常更喜欢让计算机尽可能多地完成他们的工作。好消息是：你可以在 Python 中指定需求，让解释器检查它们是否得到满足！

注意

有许多类型的需求，包括像客户满意度这样的模糊概念。在本节中，我专注于*功能性需求*——即对程序功能的要求。

想法是先编写一个测试程序，然后编写一个通过测试的程序。测试程序是你的需求规范，并帮助你坚持这些要求，在开发程序时。

让我们以一个简单的例子来说明。假设你想编写一个模块，该模块包含一个函数，该函数将计算给定高度和宽度的矩形的面积。在你开始编码之前，你编写一个单元测试，其中包含一些你知道答案的示例。你的测试程序可能看起来像列表 16-1 中的那样。

```
from area import rect_area
height = 3
width = 4
correct_answer = 12
answer = rect_area(height, width)
if answer == correct_answer:
print('Test passed ')
else:
print('Test failed ')
```

在这个例子中，我调用函数`rect_area`（我还没有编写）在高度 3 和宽度 4 上，并将答案与正确答案 12 进行比较。^(⁴¹)

如果你然后草率地实现`rect_area`（在文件`area.py`中）如下，并尝试运行测试程序，你会得到一个错误消息：

```
def rect_area(height, width):
return height * height # 这是不正确的 ...
```

然后你可以检查代码以查看哪里出了问题，并将返回的表达式替换为`height * width`。

在编写代码之前编写测试不仅是为了找到错误——也是为了看看你的代码是否真的能工作。这有点像古老的禅宗公案：“如果没有人听到，一棵树在森林里倒下会发出声音吗？”当然，它会（对不起，禅宗僧侣），但声音对你或其他人没有任何影响。对于你的代码来说，问题是，“直到你测试它，它实际上*真的*做了什么？”抛开哲学不谈，采用一种态度，即一个特性在编写测试之前并不真正存在（或不是真正的特性）可能是有用的。然后你可以清楚地证明它存在，并且正在做它应该做的事情。这不仅对最初开发程序有用，而且在以后扩展和维护代码时也很有用。
```



### 变更规划

除了在编写程序时提供大量帮助外，自动化测试还有助于你在引入变更时避免累积错误，这对于程序规模的增长尤为重要。正如第 19 章所讨论的，你应该准备好更改代码，而不是疯狂地坚持你已有的代码，但变更有其风险。当你更改代码的一部分时，你往往无意中引入了一个或两个未预见的错误。如果你已经很好地设计了你的程序（具有适当的抽象和封装），变更的影响应该是局部的，只影响代码的一小部分。这意味着，如果你能发现错误，调试会更容易。

**代码覆盖率**

**覆盖率**的概念是测试知识库的重要组成部分。当你运行测试时，你很可能不会运行代码的所有部分，尽管那将是理想的情况。（实际上，理想的状况是运行程序的所有可能状态，使用所有可能的输入，但这真的不太可能发生。）一个好的测试套件的目标之一是获得良好的覆盖率，确保这一点的一种方法就是使用覆盖率工具，该工具测量测试期间实际运行的代码百分比。在撰写本文时，Python 还没有一个真正标准化的覆盖率工具，但通过搜索“test coverage python”之类的关键词，应该会找到一些选项。一个选项是 Python 发行版中包含的程序`trace.py`。你可以将其作为命令行程序运行（可能使用`-m`开关，这样你就不必费心查找文件），或者你可以将其导入为模块。有关如何使用它的帮助，你可以运行带有`--help`开关的程序，或者在解释器中执行`help(trace)`。

有时，你可能觉得需要广泛测试一切的要求让你感到不知所措。别担心——你不必测试数百种输入和状态变量的组合，至少一开始不必。测试驱动编程最重要的部分是，你在编码时实际上反复运行你的方法（或函数或脚本），以持续获得关于你做得如何的反馈。如果你想增加对代码正确性的信心（以及覆盖率），你总是可以在以后添加更多测试。

关键是，如果你没有一套彻底的测试，你可能甚至直到后来才发现你引入了错误，那时你已不知道错误是如何引入的。没有一套好的测试，确定确切错误所在会困难得多。除非你看到它们即将到来，否则你无法应对。获得良好**测试覆盖率**的一种方法是通过遵循测试驱动编程的原则。如果你确保在编写函数之前编写了测试，你可以确信每个函数都经过了测试。

### 测试的 1-2-3（和 4）

在我们深入编写测试的细节之前，这里是对测试驱动开发过程（至少是其中一种版本）的分解：

1.  确定你想要的新功能。可能记录下来，然后为它编写一个测试。

2.  为该功能编写一些骨架代码，以便程序可以运行，没有任何语法错误或其他类似错误，但你的测试仍然失败。看到你的测试失败很重要，这样你才能确信它实际上**可以**失败。如果测试有问题，无论发生什么情况都会成功（这发生在我身上很多次），那么你实际上并没有进行测试。这一点需要重复：在尝试使其成功之前，先看到你的测试**失败**。

3.  为你的骨架编写一些占位符代码，只是为了安抚测试。这不需要准确实现功能；只需让测试通过即可。这样，你可以在开发过程中始终让所有测试通过（记住，除了第一次运行测试时？），即使最初实现功能。

4.  重写（或**重构**）代码，使其真正完成它应该做的事情，同时确保你的测试始终成功。

当你离开代码时，应该保持代码处于健康状态——不要让它有任何测试失败（或者，更确切地说，使用占位符代码成功），这是他们所说的。我发现我有时会留下**一个**测试失败，这是我现在正在工作的点，作为一种“待办”或“继续此处”的自我提示。如果你与其他人一起开发，这实际上是非常糟糕的。你永远不应该将失败的代码检查到公共代码库中。

## 测试工具

你可能认为编写大量测试以确保程序每个细节都正确工作听起来像是一项繁琐的任务。好消息是：标准库中有帮助（难道不是总是这样吗？）。有两个出色的模块可用于自动化测试过程。

*   `unittest`：一个通用的测试框架

*   `doctest`：一个更简单的模块，旨在检查文档，但非常适合编写单元测试

让我们先看看`doctest`，这是一个很好的起点。



### doctest

在这本书中，我使用了直接从交互式解释器中提取的示例。我发现这是一种展示事物工作原理的有效方法，而且当你有这样的示例时，自己测试它也很容易。事实上，交互式解释器会话可以是一种有用的文档形式，可以放入文档字符串中。例如，假设我编写了一个用于平方数字的函数，并在其文档字符串中添加了一个示例。

```
def square(x):
'''
平方一个数字并返回结果。
>>> square(2)

>>> square(3)

'''
return x * x
```

正如你所见，我在文档字符串中也包含了一些文本。这与测试有什么关系？假设`square`函数定义在`my_math`模块中（即名为`my_math.py`的文件）。然后你可以在底部添加以下代码：

```
if __name__ =='__main__':
import doctest, my_math
doctest.testmod(my_math)
```

这并不多，对吧？你只需导入`doctest`和`my_math`模块本身，然后从`doctest`运行`testmod`（代表“测试模块”）函数。这会做什么？让我们试试。

```
$ python my_math.py
$
```

看起来好像什么都没发生，但这是一件好事。`doctest.testmod`函数读取模块中所有的文档字符串，并寻找任何看起来像交互式解释器示例的文本。然后它检查示例是否代表现实。

注意

如果我在这里编写一个真正的函数，我会（或者根据我之前设定的规则，我应该）首先编写文档字符串，使用 doctest 运行脚本以查看测试失败，添加一个占位符版本（例如使用`if`语句处理文档字符串中的特定输入）以使测试成功，然后才开始着手实现正确的实现。另一方面，如果你打算进行“先测试后编码”的全功能编程，`unittest`框架（稍后讨论）可能更适合你的需求。

要获取更多信息，你可以在脚本中给出`-v`（代表“详细”）开关。

```
$ python my_math.py -v
```

这个命令将产生图 16-1（在 IDLE 中运行）所示的输出。

![](img/118156_4_En_16_Fig1_HTML.png)

一个屏幕截图展示了测试框架输出的摘录，可能是 Python 的单元测试或文档测试。它展示了来自`my math`模块的名为`square`的函数的测试案例。两个测试，`square 2`产生 4 和`square 3`产生 9，都成功通过。

图 16-1

testmod 的执行测试报告

正如你所见，幕后发生了很多事情。`testmod`函数检查了模块文档字符串（如你所见，其中不包含测试）和函数文档字符串（其中包含两个测试，都成功了）。

有了测试，你可以安全地更改你的代码。假设你想要使用 Python 的指数运算符而不是普通的乘法，并使用`x ** 2`而不是`x * x`。你编辑代码，但意外地忘记输入数字 2，结果变成了`x ** x`。试试看，然后运行脚本测试代码。会发生什么？你得到的输出如图 16-2 所示。

![](img/118156_4_En_16_Fig2_HTML.png)

一个代码屏幕截图似乎是一个失败的 Python 文档测试案例。来自`my math dot p y`模块的`square`函数正在被测试。`square 3`的测试失败，因为预期的输出是 9，但实际输出是 27。

图 16-2

testmod 的执行失败报告

因此，错误被捕获，你得到了一个非常清晰的错误描述。现在修复问题应该不会很难。

警告

不要盲目相信你的测试，并确保测试足够多的案例。正如你所见，使用`square(2)`的测试没有捕获到错误，因为对于`x == 2`，`x ** 2`和`x ** x`是相同的！

有关`doctest`模块的更多信息，你应该再次查看库参考。



### unittest

虽然`doctest`非常易于使用，但`unittest`（基于流行的测试框架 JUnit，用于 Java）更加灵活和强大。`unittest`可能比`doctest`的学习曲线更陡峭，但我建议您看看这个模块，因为它允许您以更结构化的方式编写非常庞大和详尽的测试集。

在这里，我将为您提供一个简单的介绍。`unittest`包括一些您可能不需要用于大多数测试的功能。

提示

标准库中的单元测试工具的几个有趣替代品是`pytest`（`pytest.org`）和`nose`（`nose.readthedocs.io`）。

再次，让我们看看一个简单的例子。您将编写一个名为`my_math`的模块，其中包含一个用于计算乘积的函数，称为`product`。那么您从哪里开始呢？当然是从一个测试开始（在一个名为`test_my_math.py`的文件中），使用`unittest`模块中的`TestCase`类（见列表 16-2）。

```
import unittest, my_math
class ProductTestCase(unittest.TestCase):
def test_integers(self):
for x in range(-10, 10):
for y in range(-10, 10):
p = my_math.product(x, y)
self.assertEqual(p, x * y, 'Integer multiplication failed')
def test_floats(self):
for x in range(-10, 10):
for y in range(-10, 10):
x = x / 10
y = y / 10
p = my_math.product(x, y)
self.assertEqual(p, x * y, 'Float multiplication failed')
if __name__ == '__main__':
unittest.main()
```

列表 16-2
使用 unittest 框架的简单测试（test_my_math.py）

函数`unittest.main`负责为您运行测试。它将实例化所有`TestCase`的子类，并运行所有以`test`开头的方法。

提示

如果您定义了名为`setUp`和`tearDown`的方法，它们将在每个测试方法之前和之后执行。您可以使用这些方法为所有测试提供公共的初始化和清理代码，这被称为*测试固定装置*。

运行此测试脚本将当然只是给出一个异常，表明模块`my_math`没有名为`product`的函数，如图 16-3 所示。`assertEqual`等方法检查条件以确定给定的测试是成功还是失败。`TestCase`类有许多其他类似的方法，例如`assertTrue`、`assertIsNotNone`和`assertAlmostEqual`。

![](img/118156_4_En_16_Fig3_HTML.jpg)

一个截图显示了产品测试用例类中测试浮点数和测试整数的测试结果，可能使用了一个测试框架，如 Python 中的单元测试。两个测试都失败了，错误表明模块 my math 没有名为 product 的属性。

图 16-3

Unittest 报告模块缺少被调用的函数

`unittest`模块区分了*错误*，其中引发异常，以及*失败*，这源于对`failUnless`等函数的调用。下一步是编写骨架代码，这样我们不会得到错误——只有失败。这意味着创建一个名为`my_math`的模块（即一个名为`my_math.py`的文件），其中包含以下内容：

```
def product(x, y):
pass
```

全部都是填充内容，没有乐趣。如果您现在运行测试，应该会得到两个`FAIL`消息，如图 16-4 所示。

![](img/118156_4_En_16_Fig4_HTML.jpg)

一个截图显示了产品测试用例类中测试浮点数和测试整数的测试结果，可能来自 Python 测试框架，如单元测试。两个测试都失败了。对于测试浮点数，期望的乘积是 1.0，但没有返回。同样，对于测试整数，期望的乘积是 100，但没有返回。

图 16-4

Unittest 报告执行期间出现两次失败

这都在意料之中，所以不必过于担心。现在，至少您知道测试确实与代码相关联——代码是错误的，测试失败了。太棒了。

下一步是让它工作。在这种情况下，当然没有多少事情要做：

```
def product(x, y):
return x * y
```

现在输出就像图 16-5 所示。

![](img/118156_4_En_16_Fig5_HTML.png)

一个代码截图显示了产品测试用例类中测试浮点数和测试整数的测试结果。两个测试都成功通过，如 ok 所示。总共运行了 2 个测试，耗时 0.017 秒，结果为 O K。

图 16-5

Unittest 报告完美代码执行两次

为了好玩，将`product`函数修改为对于特定的参数 7 和 9 失败。

```
def product(x, y):
if x == 7 and y == 9:
return 'An insidious bug has surfaced!'
else:
return x * y
```

如果您再次运行测试脚本，应该会得到一个失败，如图 16-6 所示。

![](img/118156_4_En_16_Fig6_HTML.png)

一个代码截图表明浮点数测试成功通过，但整数测试失败。失败是因为期望的结果是“一个隐秘的 bug 已经出现”，但实际结果是 63。总共运行了 2 个测试，耗时 0.022 秒，有 1 个失败。

图 16-6

*Unittest* *报告一半执行失败*

提示

对于面向对象的代码的更高级测试，请查看模块`unittest.mock`。

## 超出单元测试

测试显然很重要，对于任何稍微复杂的项目，它们绝对是必不可少的。即使您不想麻烦结构化的单元测试套件，您也真的需要一种运行程序的方法来查看它是否工作。在您进行大量编码之前就具备这种能力可以节省您大量的工作（和痛苦）。

还有其他方法来测试您的程序，这里我将向您展示几个用于此目的的工具：源代码检查和性能分析。源代码检查是一种查找代码中常见错误或问题的方法（有点像编译器可以为静态类型语言做的事情，但远远超出那个范围）。性能分析是一种找出程序实际运行速度的方法。我按此顺序讨论这些主题是为了尊重古老的规则，“先让它工作，再让它更好，最后让它更快。”单元测试有助于让它工作；源代码检查可以帮助让它更好；最后，性能分析可以帮助让它更快。



### 使用 PyLint 检查源代码

Pylint 是 Python 程序员的一个必备工具，专注于静态代码分析。该工具在项目开发过程中识别和报告各种关键方面起着至关重要的作用。通过详细分析，它标记潜在问题，有助于消除错误并提高软件的健壮性。这都是在遵循 PEP 8 风格指南的同时进行的，该指南为编写 Python 代码确立了最佳实践。除了报告错误和风格问题外，Pylint 还为每个模块分配一个数值分数，提供代码质量的总体评分。这个分数可以作为软件质量的指标，指导开发者找到改进的区域。

安装 Pylint 非常简单。

```
$ pip install pylint
```

完成此操作后，它应作为命令行脚本和 Python 模块（具有相同的名称）可用。

要在命令行上使用 PyLint 检查文件，您使用模块（或包）名称作为参数，如下所示：

```
pylint 模块
```

您可以使用 `-h` 命令行开关获取更多信息。当运行 PyLint 时，您可能会得到相当多的输出。然而，它可以根据您想要获取（或抑制）的警告进行相当大的配置；有关更多信息，请参阅文档。

自动检查的局限性：何时才会结束？

虽然自动检查器如 PyLint 可以揭示许多令人惊讶的问题，但其能力有限。虽然它在发现错误和问题的广度上相当令人印象深刻，但它无法知道您的程序最终要做什么；因此，始终需要定制单元测试。但除了这个明显的障碍之外，自动检查器还有其他局限性。如果您喜欢稍微理论化的奇特之处，您可能会对计算理论世界中称为“停机定理”的结果感兴趣。让我们考虑一个假设的检查程序，我们可以像这样运行它：

```
halts.py myprog.py data.txt
```

正如您可能猜到的，检查器应该检查 `myprog.py` 在 `data.txt` 输入下运行时的行为。我们只想检查一件事：无限循环（或任何等效情况）。换句话说，程序 `halts.py` 应该确定 `myprog.py` 在 `data.txt` 上运行时是否会停止（停机）。鉴于现有的检查程序可以分析代码并确定各种变量必须是什么类型才能使事物正常工作，检测如此简单的事情如无限循环似乎轻而易举，对吧？抱歉，但至少在一般情况下不是这样。

不要只听我的话——推理实际上相当简单。假设我们 *确实* 有一个工作的停机检查器，并且假设（为了简单起见）它被编写为一个 Python 模块。现在，让我们假设我们编写以下这个小恶意的程序，命名为 `trouble.py`。

```
import halts, sys
name = sys.argv[1]
if halts.check(name, name):
while True: pass
```

它使用 `halts` 模块的功能来检查是否将程序作为第一个命令行参数提供给 `halts.py` 时会停止。它可以像这样运行，例如：

```
trouble.py myprog.py
```

这将确定 `myprog.py` 在将 `myprog.py`（即自身）作为输入时是否会停止。如果确定它会停止，`trouble.py` 将进入无限循环。否则，它将简单地完成（即停止）。

现在考虑以下场景：

```
halts.py trouble.py trouble.py
```

我们正在检查 `trouble.py` 在 `trouble.py`（即自身）作为输入时是否会停止。这本身并不那么令人费解。但结果会是什么？如果 `halts.py` 说“是”——即 `trouble.py trouble.py` 会停止——那么 `trouble.py trouble.py` 被定义为 *不会* 停止。如果我们得到“否”，我们会遇到相同的（相反）问题。无论如何，`halts.py` 都注定要出错，而且无法修复。我们开始故事时假设检查器实际上有效，现在我们遇到了矛盾，这意味着我们的假设是错误的。

这并不意味着我们无法检测 *任何* 类型的无限循环。例如，看到没有 `break`、`raise` 或 `return` 的 `while True` 将是一个强烈的线索。只是无法在一般情况下检测到这一点。遗憾的是，许多其他类似属性也无法在一般情况下自动分析。^(⁴²) 因此，即使有像 PyLint 这样的巧妙工具，我们仍需要依靠基于我们对程序特殊情况的了解的手动调试。也许，我们还应该尝试避免故意编写像 `trouble.py` 这样的棘手程序。



### 性能分析

现在你的代码已经运行正常，可能比初始版本还要好，那么可能就是时候让它更快了。然而，也可能不是。正如唐纳德·克努特所说，转述 C. A. R. 霍尔的观点：“过早的优化是编程中所有邪恶（至少是大部分邪恶）的根源。”如果你真的、真的不需要它们，就不用担心那些巧妙的优化技巧。如果程序已经足够快，那么干净、简单、易于理解的代码的价值可能远高于稍微快一点的程序。毕竟，几个月后，更快的硬件可能无论如何都会出现。

但如果你确实需要优化你的程序，因为它简单地不够快以满足你的要求，那么在采取任何其他措施之前，你绝对应该对其进行性能分析。这是因为除非你的程序非常简单，否则很难猜测瓶颈在哪里。而且如果你不知道是什么减慢了你的程序，那么你很可能会优化错误的东西。

标准库包含一个名为`profile`的不错的性能分析模块，以及一个更快的 C 版本，称为`cProfile`。使用性能分析器很简单。只需使用字符串参数调用其`run`方法。

```
>>> import cProfile
>>> from my_math import product
>>> cProfile.run('product(1, 2)')
```

这将给出一个打印输出，其中包含有关各种函数和方法被调用的次数以及在不同函数中花费的时间的信息，如图 16-7 所示。

![](img/118156_4_En_16_Fig7_HTML.png)

代码截图使用 c profile 模块对 my math dot p y 模块中的 product(1,2)函数调用进行性能分析。它显示有 4 次函数调用，总共花费了 0.000 秒。调用按标准名称排序，没有调用花费了显著的时间。

图 16-7

cProfile 在函数执行上的输出

如果你将文件名，例如，`'my_math.profile'`作为`run`方法的第二个参数提供，`results`将被保存到文件中。

```
>>> cProfile.run('product(1, 2), 'my_math.profile'')
```

然后你可以稍后使用`pstats`模块来检查性能分析结果。

```
>>> import pstats
>>> p = pstats.Stats('my_math.profile')
```

使用这个`Stats`对象，你可以以编程方式检查结果。（有关 API 的详细信息，请参阅标准库文档。）例如，如果你想查看整个内容，你可以调用如图 16-8 所示的`print_stats()`函数。

![](img/118156_4_En_16_Fig8_HTML.jpg)

截图显示了 c profile 模块的 print stats 函数的输出。它描述了有 4 次函数调用在 0.000 秒内完成，以随机顺序列出。统计信息包括调用次数 n 调用、函数中花费的总时间以及函数及其子函数累计花费的时间。

图 16-8

Stats 对象的内容

提示

标准库还包含一个名为`timeit`的模块，这是一个简单的方式来计时 Python 代码的小片段。`timeit`模块并不真正适用于详细的性能分析，但它可以是一个很好的工具，当你只想找出代码执行所需的时间时。自己尝试这样做往往会导致不准确的结果（除非你知道你在做什么）。使用`timeit`通常是更好的选择。

现在，如果你真的担心你程序的运行速度，你*可以*添加一个单元测试来分析你的程序并强制执行某些约束（例如，如果程序运行时间超过一秒则失败）。这可能是一件有趣的事情去做，但我并不推荐。过度的性能分析很容易让你分心，从而忽略了真正重要的事情，比如干净、易于理解的代码。如果程序真的慢，你无论如何都会注意到，因为你的测试将永远无法完成。

## 摘要

本章涵盖了以下主要内容：

*   **测试驱动编程**：基本上，测试驱动编程意味着先测试，后编码。测试让你有信心重写代码，使开发和维护更加灵活。

*   **doctest 和 unittest 模块**：如果你想在 Python 中进行单元测试，这些是必不可少的工具。`doctest`模块旨在检查 docstrings 中的示例，但可以很容易地用于设计测试套件。为了在套件中获得更大的灵活性和结构，`unittest`框架非常有用。

*   **PyLint**：这个工具读取源代码并指出潜在（和实际）的问题。它检查从短变量名到不可达代码片段的一切。

*   **性能分析**：如果你真的关心速度并想优化你的程序（只有在绝对必要时才这样做），你应该首先对其进行性能分析。使用`profile`或`cProfile`模块来找到代码中的瓶颈。

### 本章新函数

| 函数 | 描述 |
| --- | --- |
| `doctest.testmod(module)` | 检查 docstring 示例。（接受许多其他参数。） |
| `unittest.main()` | 运行当前模块中的单元测试。 |
| `profile.run(stmt[, filename])` | 执行并分析`statement`。可选地将结果保存到`filename`。 |

### 接下来做什么？

现在你已经看到了你可以使用 Python 语言和标准库做的一切。你已经看到了如何探测和调整你的代码，直到它尖叫（如果你认真对待性能分析，尽管我警告过你）。如果你*仍然*没有得到你需要的动力，那么是时候打开盖子，使用一些低级工具调整引擎了。

脚注 1   2

