# 22. 项目 3：使用 XML-RPC 的文件共享

本章的项目是一个简单的文件共享应用程序。你可能已经从诸如臭名昭著的 Napster（已无法以原始形式下载）、Gnutella（可在[`www.gnutellaforums.com`](http://www.gnutellaforums.com)上查看有关可用客户端的讨论）、BitTorrent（可在[`www.bittorrent.com`](http://www.bittorrent.com)上获取）等应用程序中熟悉了文件共享的概念。我们将要编写的程序在很多方面与这些类似，尽管要简单得多。

我们将使用的主要技术是 XML-RPC。如第 15 章所述，这是一个远程调用过程（函数）的协议，可能跨越网络。如果你想，你可以相当容易地使用普通的套接字编程（可能采用第 14 章和第 24 章中描述的一些技术）来实现这个项目的功能。这甚至可能给你更好的性能，因为 XML-RPC 协议确实带来了一定的开销。然而，XML-RPC 非常容易使用，并且很可能会大大简化你的代码。

## 问题是什么？

我们想要创建一个点对点文件共享程序。“文件共享”基本上意味着在运行在不同机器上的程序之间交换文件（从文本文件到声音或视频剪辑等）。*点对点*是一个描述计算机程序之间交互的术语，这种交互与常见的*客户端-服务器*交互（客户端可以连接到服务器，但反之则不然）略有不同。在点对点交互中，任何节点都可以连接到任何其他节点。在这样的（虚拟）节点网络中，没有中央权威机构（如客户端/服务器架构中的服务器所代表），这使得网络更加健壮。除非你关闭大多数节点，否则网络不会崩溃。

构建点对点系统涉及许多问题。在类似于老式 Gnutella 的系统中，一个节点可能将其查询传播到其所有邻居（它所知道的其它节点），然后它们可能进一步传播查询。任何响应查询的节点都可以通过节点链将回复发送给初始节点。节点独立且并行工作。更近期的系统，如 BitTorrent，使用更聪明的技术，例如要求你上传文件才能允许你下载文件。为了简化问题，本项目中的系统将依次联系每个邻居，在继续之前等待其响应。这不如 Gnutella 的并行方法高效，但对于你的目的来说已经足够好了。

大多数点对点系统都有巧妙的方式来组织其结构——即哪些节点“靠近”哪些节点——以及这种结构如何随时间演变，因为节点连接和断开。在这个项目中，我们将保持这一点非常简单，但为改进留下空间。

以下是需要满足的文件共享程序的要求：

*   每个节点必须跟踪一组已知节点，从中它可以请求帮助。必须能够使一个节点向另一个节点介绍自己（从而将其包含在这个集合中）。
*   必须能够请求一个节点提供文件（通过提供文件名）。如果该节点拥有所讨论的文件，则应返回它；否则，它应依次向其每个邻居请求相同的文件（它们，反过来，可能向*它们的*邻居请求）。如果这些节点中的任何一个拥有该文件，则将其返回。
*   为了避免循环（A 请求 B，B 又请求 A）和避免过长的邻居链（A 请求 B 请求 C……请求 Z），在查询节点时必须能够提供*历史记录*。这个历史记录只是到目前为止参与查询的节点列表。通过不询问已经存在于历史记录中的节点，你可以避免循环，通过限制历史记录的长度，你可以避免过长的查询链。
*   必须有一种方法来连接到节点并表明自己是一个受信任的实体。通过这样做，你应该能够获得不受信任的实体（例如，点对点网络中的其他节点）不可用的功能。这些功能可能包括请求节点从网络中的其他节点下载并存储文件（通过查询）。
*   你必须有一些用户界面，允许你连接到节点（作为受信任的实体）并使其下载文件。它应该很容易扩展，实际上，替换这个界面。

所有这些都可能看起来有些苛刻，但正如你将看到的，实现它并不那么困难。而且你可能会发现，一旦你有了这个，添加功能也不会那么困难。

> 注意
>
> 如文档中所述，Python XML-RPC 模块不能抵御恶意构造的数据。尽管这个项目将“受信任”的节点与“不受信任”的节点分开，但这不应被视为任何形式的安全保证。在使用系统时，你应该避免连接到你不信任的节点。

## 有用的工具

在这个项目中，我们将使用相当多的标准库模块。

我们将使用的主要模块是 `xmlrpc.client` 和 `xmlrpc.server`。`xmlrpc.client` 的使用非常简单。你只需使用指向服务器的 URL 创建一个 `ServerProxy` 对象，你就可以立即访问远程过程。使用 `xmlrpc.server` 要复杂一些，正如你将在本章的项目中学习的那样。

对于文件共享程序的接口，我们将使用 `cmd` 模块。为了获得一些（非常有限的）并行性，我们将使用 `threading`，为了提取 URL 的组件，我们将使用 `urllib.parse`。这些模块将在本章的后面进行解释。

你可能还想复习的其它模块是 `random`、`string`、`time` 和 `os.path`。请参阅第 10 章，以及 Python 库参考，以获取更多详细信息。

## 准备工作

本项目使用的库不需要太多准备。如果你有一个相当新的 Python 版本，所有必要的库都应该可以直接使用。

你并不严格*必须*连接到网络才能使用本项目中的软件，但这会使事情更有趣。如果你可以访问两个（或更多）连接的（例如，都连接到互联网）单独的机器，你可以在每台机器上运行软件，并使它们相互通信（尽管你可能需要更改任何正在运行的防火墙规则）。为了测试目的，还可能在同一台机器上运行多个文件共享节点。

## 首次实现

在您能够编写`Node`类（系统中的单个节点或对等节点）的第一个原型之前，您需要了解一些关于`xmlrpc.server`中的`SimpleXMLRPCServer`类的工作方式。它使用形式为`(servername, port)`的元组进行实例化。服务器名称是服务器将在其上运行的主机名称。（您可以使用空字符串来表示 localhost，即您实际执行程序的主机。）端口号可以是您有权访问的任何端口号，通常是 1024 及以上。

在实例化服务器之后，您可以使用`register_instance`方法注册实现其“远程方法”的实例。或者，您可以使用`register_function`方法注册单个函数。当您准备好运行服务器（以便它可以响应对外部的请求）时，您调用其`serve_forever`方法。您可以轻松尝试此操作。

打开 Spyder IDE 并创建一个名为`chapt22`的新项目。一旦打开，除了默认提供的第一个 IPython 控制台外，您还可以通过从菜单中选择“Consoles”➤“New Console”或按 Ctrl+T 打开第二个控制台。第二个 IPython 控制台将添加到现有控制台的右下角，如图 22-1 所示。

![](img/118156_4_En_22_Fig1_HTML.jpg)

一个截取的窗口截图显示已选择控制台 2 的标签页。它包含 Python 和 I Python 及其相应版本、日期和常见有用的命令。

图 22-1

在 Spyder 中打开第二个 IPython 控制台

现在，已经打开了两个 IPython 控制台，在第一个控制台中，输入以下代码：

```python
In [ ]: from xmlrpc.server import SimpleXMLRPCServer
In [ ]: s = SimpleXMLRPCServer(("", 4242)) # 本地主机在 4242 端口
In [ ]: def twice(x): # 示例函数
...:     return x * 2
...:
In [ ]: s.register_function(twice) # 向服务器添加功能
In [ ]: s.serve_forever() # 启动服务器
```

执行最后一个语句后，解释器似乎“挂起”。实际上，它正在等待 RPC 请求。要发出此类请求，切换到另一个解释器并执行以下操作：

```python
In [ ]: from xmlrpc.client import ServerProxy # ... 或者如果您愿意，也可以使用 Server
In [ ]: s = ServerProxy('http://localhost:4242') # 再次本地主机...
In [ ]: s.twice(2)
```

相当令人印象深刻，对吧？特别是考虑到客户端部分（使用`xmlrpclib`）可以在不同的机器上运行。（在这种情况下，您需要使用服务器机器的实际名称而不是简单地使用 localhost。）正如您所看到的，要访问服务器实现的远程过程，所需的所有操作只是使用正确的 URL 实例化一个`ServerProxy`。这真的不能再简单了。

### 实现简单节点

现在我们已经涵盖了 XML-RPC 的技术细节，是时候开始编写代码了。（第一个原型的完整源代码可以在本节末尾的列表 22-1 中找到。）

为了了解从何开始，回顾本章早些时候的要求可能是个好主意。我们主要关注两件事：我们的`Node`必须持有哪些信息（属性），以及它必须能够执行哪些操作（方法）？

`Node`必须至少有以下属性：

*   一个目录名，以便它知道在哪里查找/存储其文件。
*   一个“秘密”（或密码），其他人可以使用它来识别自己（作为受信任的方）。
*   一组已知的对等节点（URL）。
*   一个 URL，它可以添加到查询历史记录中，或者可能提供给其他`Node`。（本项目不会实现后者。）

`Node`构造函数将简单地设置这四个属性。此外，我们还需要一个用于查询`Node`的方法、一个用于使其获取和存储文件的方法以及一个用于将其介绍给另一个`Node`的方法。让我们将这些方法称为`query`、`fetch`和`hello`。以下是这个类的伪代码：

```python
class Node:
    def __init__(self, url, dirname, secret):
        self.url = url
        self.dirname = dirname
        self.secret = secret
        self.known = set()
    def query(self, query):
        在邻居中查找文件（可能询问邻居），并返回它作为字符串
    def fetch(self, query, secret):
        如果秘密正确，执行常规查询并存储文件。换句话说，使节点找到文件并下载它。
    def hello(self, other):
        将其他节点添加到已知对等节点
```

假设已知的 URL 集合称为`known`，`hello`方法非常简单。它只是将`other`添加到`self.known`中，其中`other`是唯一参数（一个 URL）。但是，XML-RPC 要求所有方法都必须返回一个值；不接受`None`。因此，让我们定义两个结果“代码”，表示成功或失败。

```python
OK = 1
FAIL = 2
```

然后，`hello`方法可以按如下方式实现：

```python
def hello(self, other):
    self.known.add(other)
    return OK
```

当`Node`与`SimpleXMLRPCServer`注册时，将能够从“外部”调用此方法。

`query`和`fetch`方法稍微复杂一些。让我们从简单的`fetch`方法开始。它必须接受两个参数：查询和“秘密”，这是必需的，以便您的`Node`不能被任何人随意操作。请注意，调用`fetch`会导致`Node`下载一个文件。因此，对此方法的使用应该比例如`query`更受限制，`query`只是简单地传递文件。

如果提供的秘密不等于`self.secret`（启动时提供的秘密），则`fetch`简单地返回`FAIL`。否则，它调用`query`以获取与给定查询（文件名）对应的文件。但是`query`返回什么？当您调用`query`时，您希望知道查询是否成功，并且如果成功，您希望有相关文件的 内容返回。因此，让我们将`query`的返回值定义为对（元组）`code, data`，其中`code`是`OK`或`FAIL`之一，而`data`是所寻求的文件（如果`code`等于`OK`），存储在字符串中，否则是任意值（例如，空字符串）。

在`fetch`中，检索代码和数据。如果代码是`FAIL`，则`fetch`也简单地返回`FAIL`。否则，它打开一个新文件（以写入模式），其名称与查询相同，位于`self.dirname`（您使用`os.path.join`将这两个文件连接起来）目录中。数据被写入文件，文件被关闭，并返回`OK`。请参阅本节后面的列表 22-1 中的相对直接实现。

现在，将您的注意力转向`query`。它接收一个查询作为参数，但它也应该接受一个历史记录（其中包含不应查询的 URL，因为它们已经等待相同查询的响应）。由于在第一次调用`query`时此历史记录为空，因此您可以使用空列表作为默认值。

如果您查看列表 22-1 中的代码，您会发现它通过创建两个名为`_handle`和`_broadcast`的实用方法来抽象`query`的部分行为。请注意，它们的名称以下划线开头，这意味着它们不会通过 XML-RPC 访问。（这是`SimpleXMLRPCServer`的行为的一部分，而不是 XML-RPC 本身的一部分。）这很有用，因为这些方法不是为了向外部方提供单独的功能，而是为了结构化代码。

目前，让我们假设`_handle`负责查询的内部处理（检查特定`Node`上是否存在文件，获取数据等），并且它返回一个代码和一些数据，就像`query`本身应该做的那样。正如您可以从列表中看到的那样，如果`code == OK`，则立即返回`code, data`——文件已找到。然而，如果从`_handle`返回的`code`是`FAIL`，`query`应该做什么？然后它必须向所有其他已知的`Node`寻求帮助。这个过程的第一步是将`self.url`添加到`history`中。

> 注意
>
> 在更新历史记录时，既没有使用`+=`运算符，也没有使用`append`列表方法，因为这两个方法都会就地修改列表，而您不想修改默认值本身。

如果新的`history`太长，`query`返回`FAIL`（以及一个空字符串）。最大长度任意设置为 6，并保留在全局常量`MAX_HISTORY_LENGTH`中。

为什么`MAX_HISTORY_LENGTH`设置为 6？

想法是网络中的任何对等方都应该能够在最多六步内到达另一个对等方。当然，这取决于网络的架构（哪些对等方知道哪些），但得到了“六度分隔”假设的支持，该假设适用于人和他们认识的人。例如，有关此假设的描述，请参阅维基百科上的六度分隔文章（[`http://en.wikipedia.org/wiki/Six_degrees_of_separation`](http://en.wikipedia.org/wiki/Six_degrees_of_separation)）。

在您的程序中使用这个数字可能不是非常科学，但至少它看起来像是一个很好的猜测。另一方面，在具有许多节点的庞大网络中，您程序的顺序性质可能会导致`MAX_HISTORY_LENGTH`的大值导致性能不佳，因此您可能需要将其降低，如果事情变得缓慢。

如果`history`不太长，下一步是将查询广播到所有已知的对等方，这是通过`_broadcast`方法完成的。`_broadcast`方法并不复杂（请参阅列表 22-1）。它遍历`self.known`的一个副本。如果找到一个`peer`在`history`中，循环继续到下一个`peer`（使用`continue`语句）。否则，构建一个`ServerProxy`，并在其上调用`query`方法。如果查询成功，则使用其返回值作为`_broadcast`的返回值。可能会发生异常，由于网络问题、错误的 URL 或对等方不支持`query`方法。如果发生此类异常，则在对等方的 URL 将从`self.known`中删除（在包含查询的`try`语句的`except`子句中）。最后，如果控制达到函数的末尾（尚未返回任何内容），则返回`FAIL`，以及一个空字符串。

> 注意
>
> 您不应该简单地遍历`self.known`，因为集合可能在迭代过程中被修改。使用副本更安全。

`_start`方法创建一个`SimpleXMLRPCServer`（使用名为`get_port`的小型实用函数，该函数从 URL 中提取端口号），将`logRequests`设置为 false（您不想保留日志）。然后它使用`register_instance`注册`self`，并调用服务器的`serve_forever`方法。

最后，模块的`main`方法从命令行提取 URL、目录和秘密（密码）；创建一个`Node`；并调用其`_start`方法。

有关原型的完整代码，请参阅列表 22-1。要将此程序添加到项目中，将其保存为`simple_node.py`在 Spyder 中。

# 简单节点实现（simple_node.py）

```python
from xmlrpc.client import ServerProxy
from os.path import join, isfile
from xmlrpc.server import SimpleXMLRPCServer
from urllib.parse import urlparse
import sys
MAX_HISTORY_LENGTH = 6
OK = 1
FAIL = 2
EMPTY = ''
def get_port(url):
'从 URL 中提取端口'
name = urlparse(url)[1]
parts = name.split(':')
return int(parts[-1])
class Node:
"""
对等网络中的一个节点。
"""
def __init__(self, url, dirname, secret):
self.url = url
self.dirname = dirname
self.secret = secret
self.known = set()
def query(self, query, history=[]):
"""
执行对文件的查询，可能需要请求其他已知的节点帮助。返回文件作为字符串。
"""
code, data = self._handle(query)
if code == OK:
return code, data
else:
history = history + [self.url]
if len(history) >= MAX_HISTORY_LENGTH:
return FAIL, EMPTY
return self._broadcast(query, history)
def hello(self, other):
"""
用于将节点介绍给其他节点。
"""
self.known.add(other)
return OK
def fetch(self, query, secret):
"""
用于使节点查找文件并下载它。
"""
if secret != self.secret: return FAIL
code, data = self.query(query)
if code == OK:
f = open(join(self.dirname, query), 'w')
f.write(data)
f.close()
return OK
else:
return FAIL
def _start(self):
"""
用于内部启动 XML-RPC 服务器。
"""
s = SimpleXMLRPCServer(("", get_port(self.url)), logRequests=False)
s.register_instance(self)
s.serve_forever()
def _handle(self, query):
"""
用于内部处理查询。
"""
dir = self.dirname
name = join(dir, query)
if not isfile(name): return FAIL, EMPTY
return OK, open(name).read()
def _broadcast(self, query, history):
"""
用于内部将查询广播到所有已知的节点。
"""
for other in self.known.copy():
if other in history: continue
try:
s = ServerProxy(other)
code, data = s.query(query, history)
if code == OK:
return code, data
except:
self.known.remove(other)
return FAIL, EMPTY
def main():
url, directory, secret = sys.argv[1:]
n = Node(url, directory, secret)
n._start()
if __name__ == '__main__': main()
```

现在让我们看看这个程序可能如何使用的一个简单示例。

## 尝试第一个实现

假设你想要在同一台机器上运行两个节点。为它们各自创建一个目录，例如 `files1` 和 `files2`。在 Spyder 中，选择项目文件夹在项目文件管理器中，右键单击，然后从上下文菜单中选择 New ➤ Folder，如图 22-2 所示。

![](img/118156_4_En_22_Fig2_HTML.jpg)

一个裁剪的窗口截图，左侧有目录和文件面板，其中 `chapters 27` 文件夹被突出显示，并且其选项菜单已打开。菜单突出显示了新选项和从新子菜单中的文件夹选项。

图 22-2 向项目中添加新目录

在 `files2` 目录中创建一个名为 `test.txt` 的新文本文件。在这个文件中输入一行简单的文本，例如 `This is a test file`，如图 22-3 所示。

![](img/118156_4_En_22_Fig3_HTML.jpg)

一个裁剪的窗口截图，左侧有目录和文件面板，右侧有一个面板。面板顶部有文件路径，并选中了 `test.txt` 选项卡。标签上显示的文本为 this is a test file。

图 22-3 创建用于测试的简单文本文件

确保你有两个终端打开。（如果你使用 Spyder，请在外部打开它们。）然后，在一个终端中运行以下命令：

```
python simple_node.py http://localhost:4242 files1 secret1
```

在实际应用中，你会使用完整的机器名而不是 `localhost`，并且可能会使用一个比 `secret1` 更复杂的密钥。

这是你的第一个节点。现在创建另一个。在第二个终端中运行以下命令：

```
python simple_node.py http://localhost:4243 files2 secret2
```

正如你所看到的，这个节点从不同的目录提供文件，使用另一个端口号（4243），并且有一个不同的密钥。如果你遵循了这些说明，你应该有两个节点正在运行（每个都在单独的终端窗口中）。现在，在 Spyder 中，重新启动内核以获得一个全新的开始。为此，从菜单中选择 Console ➤ Restart Kernel。现在 IPython 将包含一个空单元格，如图 22-4 所示。

![](img/118156_4_En_22_Fig4_HTML.jpg)

一个裁剪的窗口截图，其中 console 3 slash A 选项卡被选中。它包含有关 Python 和 I Python 及其相应版本、日期和常用命令的信息。它还包括重启内核的消息。

图 22-4 在 IPython 控制台中重新启动内核

你现在可以输入以下命令：

```
In [ ]: from xmlrpc.client import *
In [ ]: mypeer = ServerProxy('http://localhost:4242') # 第一个节点
In [ ]: code, data = mypeer.query('test.txt')
In [ ]: code
```

正如你所看到的，当请求文件 `test.txt` 时，第一个节点失败了。（返回代码 `2` 代表失败，记得吗？）让我们用第二个节点尝试同样的事情。

```
In [ ]: otherpeer = ServerProxy('http://localhost:4243') # 第二个节点
In [ ]: code, data = otherpeer.query('test.txt')
In [ ]: code
```

这次，查询成功，因为文件 `test.txt` 在第二个节点的文件目录中找到了。如果你的测试文件不包含太多文本，你可以显示 `data` 变量的内容，以确保文件内容已正确传输。

```
In [ ]: data
'This is a test file'
```

到目前为止，一切顺利。关于将第一个节点介绍给第二个节点有什么看法？

```
In [ ]: mypeer.hello('http://localhost:4243') # 将 mypeer 介绍给 otherpeer
```

现在第一个节点知道了第二个节点的 URL，因此可能会向它寻求帮助。让我们再次查询第一个节点。这次，查询应该成功。

```
In [ ]: mypeer.query('test.txt')
[1, 'This is a test\n']
```

成功了！

现在只剩下一件事要测试：你能否让第一个节点实际上从第二个节点下载并存储文件？

```
In [ ]: mypeer.fetch('test.txt', 'secret1')
```

嗯，返回值（`1`）表示成功。如果你查看 `files1` 目录，你应该会看到文件 `test.txt` 竟然神奇地出现了。如果你愿意，可以启动几个节点（如果你想要的话，可以在不同的机器上），并将它们介绍给彼此。当你玩腻了，继续进行下一个实现。

## 第二个实现

第一个实现有很多缺陷和不足。我不会解决所有这些问题（一些可能的改进将在本章末尾的“进一步探索”部分中讨论），但这里有一些更重要的问题：

*   如果你尝试停止一个 `Node` 并重新启动它，你可能会收到一些关于端口号已被占用的错误消息。
*   你可能需要一个比 `xmlrpc.client` 在交互式 Python 解释器中更友好的用户界面。
*   返回代码不方便。如果找不到文件，更自然和 Pythonic 的解决方案是使用自定义异常。
*   `Node` 不检查它返回的文件是否实际上在文件目录中。通过使用路径，例如 `'../somesecretfile.txt'`，一个狡猾的破解者可能会非法访问你的其他任何文件。

第一个问题很容易解决。你只需将 `SimpleXMLRPCServer` 的 `allow_reuse_address` 属性设置为 true。

```
SimpleXMLRPCServer.allow_reuse_address = 1
```

如果你不想直接修改这个类，你可以创建自己的子类。其他更改更为复杂，将在以下章节中讨论。源代码将在本章后面的列表 22-2 和 22-3 中展示。（在继续之前，你可能想快速查看这些列表。）

### 创建客户端接口

客户端接口使用来自 `cmd` 模块的 `Cmd` 类。简单来说，你通过继承 `Cmd` 来创建一个命令行界面，并为每个你希望它能够处理的命令 `foo` 实现一个名为 `do_foo` 的方法。此方法将接收命令行剩余部分作为其唯一参数（作为一个字符串）。例如，如果你在命令行界面中输入以下内容：

```
say hello
```

则 `do_say` 方法将使用字符串 `'hello'` 作为其唯一参数被调用。`Cmd` 子类的提示符由 `prompt` 属性确定。

在你的接口中实现的唯一命令将是 `fetch`（用于下载文件）和 `exit`（用于退出程序）。`fetch` 命令简单地调用服务器的 `fetch` 方法，如果找不到文件则打印错误信息。`exit` 命令 `print` 一个空行（仅出于美观考虑）并调用 `sys.exit`。（`EOF` 命令对应于“文件结束”，这发生在用户在 UNIX 中按下 Ctrl+D 时。）

但是构造函数中所有这些操作是什么意思呢？好吧，你希望每个客户端都与自己的对等方相关联。你**可以**简单地创建一个 `Node` 对象并调用其 `_start` 方法，但这样你的 `Client` 就不能做任何事情，直到 `_start` 方法返回，这使得 `Client` 完全无用。为了解决这个问题，`Node` 在一个单独的 *thread* 中启动。通常，使用线程涉及大量的保护措施和与锁等同步。然而，由于 `Client` 只通过 XML-RPC 与其 `Node` 交互，你不需要这些。要在单独的线程中运行 `_start` 方法，你只需要在程序中的某个合适位置放入以下代码：

```
from threading import Thread
n = Node(url, dirname, self.secret)
t = Thread(target=n._start)
t.start()
```

注意：在重写此项目的代码时，你应该小心。一旦你的 `Client` 开始直接与 `Node` 对象或反之交互，你可能会因为线程问题而遇到麻烦。在这样做之前，请确保你完全理解线程。

为了确保在您使用 XML-RPC 连接到服务器之前服务器已经完全启动，您将给它一个提前量，并等待一段时间使用 `time.sleep`。

之后，您将遍历文件中的所有 URL 行，并使用 `hello` 方法将您的服务器介绍给它们。

你真的不希望被想出一个巧妙的密码所困扰。相反，你可以使用实用函数 `random_string`（在本书后面的列表 22-3 中展示），它生成一个随机密钥字符串，该字符串在 `Client` 和 `Node` 之间共享。

### 抛出异常

你不会返回表示成功或失败的代码，而是假设成功，并在失败的情况下抛出异常。在 XML-RPC 中，异常（或 *faults*）通过数字标识。对于此项目，我（任意地）选择了数字 100 和 200 分别用于普通失败（未处理的请求）和请求拒绝（访问拒绝）。

```
UNHANDLED     = 100
ACCESS_DENIED = 200
class UnhandledQuery(Fault):
"""
表示未处理查询的异常。
"""
def __init__(self, message="无法处理查询"):
super().__init__(UNHANDLED, message)
class AccessDenied(Fault):
"""
如果用户尝试访问他或她未经授权的资源，则抛出的异常。
"""
def __init__(self, message="访问拒绝"):
super().__init__(ACCESS_DENIED, message)
```

异常是 `xmlrpc.client.Fault` 的子类。当它们在服务器上抛出时，它们会携带相同的 `faultCode` 传递给客户端。如果在服务器中抛出了普通异常（如 `IOException`），则仍然会创建 `Fault` 类的实例，因此你在这里不能简单地使用任意异常。

如源代码所示，逻辑基本上仍然是相同的，但现在程序使用异常而不是 `if` 语句来检查返回代码。（因为只能使用 `Fault` 对象，你需要检查 `faultCodes`。当然，如果你不使用 XML-RPC，你会使用不同的异常类。）

### 验证文件名

最后要处理的问题是检查给定的文件名是否在给定的目录中。有几种方法可以做到这一点，但为了保持平台无关性（以便在 Windows、UNIX 和 macOS 等平台上工作），你应该使用模块 `os.path`。

这里采取的简单方法是创建从目录名和文件名到绝对路径（例如，`'/foo/bar/../baz'` 转换为 `'/foo/baz'`）；使用 `os.path.join` 将目录名与一个空文件名连接起来，以确保它以文件分隔符（如 `'/'`）结尾，然后我们检查绝对文件名是否以绝对目录名开头。如果是这样，文件实际上就在目录中。

第二实现的全源代码在服务器中显示在列表 22-2 中，在客户端中显示在列表 22-3 中。分别保存为 `server.py` 和 `client.py`。

```python
from xmlrpc.client import ServerProxy, Fault
from cmd import Cmd
from random import choice
from string import ascii_lowercase
from server import Node, UNHANDLED
from threading import Thread
from time import sleep
import sys
HEAD_START = 0.1 # Seconds
SECRET_LENGTH = 100
def random_string(length):
    """
    返回一个给定长度的字母随机字符串。
    """
    chars = []
    letters = ascii_lowercase[:26]
    while length > 0:
        length -= 1
        chars.append(choice(letters))
    return ''.join(chars)
class Client(Cmd):
    """
    Node 类的简单文本界面。
    """
    prompt = '> '
    def __init__(self, url, dirname, urlfile):
        """
        设置 url、dirname 和 urlfile，并在单独的线程中启动 Node 服务器。
        """
        Cmd.__init__(self)
        self.secret = random_string(SECRET_LENGTH)
        n = Node(url, dirname, self.secret)
        t = Thread(target=n._start, daemon=True)
        t.start()

        # 给服务器一个提前量：
        sleep(HEAD_START)
        self.server = ServerProxy(url)
        for line in open(urlfile):
            line = line.strip()
            self.server.hello(line)
    def do_fetch(self, arg):
        "调用服务器的 fetch 方法。"
        try:
            self.server.fetch(arg, self.secret)
        except Fault as f:
            if f.faultCode != UNHANDLED: raise
            print("找不到文件", arg)
    def do_exit(self, arg):
        "退出程序。"
        print()
        sys.exit()
    do_EOF = do_exit # 文件结束与 'exit' 同义
def main():
    urlfile, directory, url = sys.argv[1:]
    client = Client(url, directory, urlfile)
    client.cmdloop()
if __name__ == '__main__': main()
```
Listing 22-3 节点控制器接口（`client.py`）

```python
from xmlrpc.client import ServerProxy, Fault
from os.path import join, abspath, isfile
from xmlrpc.server import SimpleXMLRPCServer
from urllib.parse import urlparse
import sys
SimpleXMLRPCServer.allow_reuse_address = 1
MAX_HISTORY_LENGTH = 6
UNHANDLED     = 100
ACCESS_DENIED = 200
class UnhandledQuery(Fault):
    """
    一个表示未处理查询的异常。
    """
    def __init__(self, message="无法处理查询"):
        super().__init__(UNHANDLED, message)
class AccessDenied(Fault):
    """
    当用户尝试访问未经授权的资源时引发的异常。
    """
    def __init__(self, message="访问被拒绝"):
        super().__init__(ACCESS_DENIED, message)
def inside(dir, name):
    """
    检查给定的文件名是否位于指定的目录中。
    """
    dir = abspath(dir)
    name = abspath(name)
    return name.startswith(join(dir, ''))
def get_port(url):
    """
    从 URL 中提取端口号。
    """
    name = urlparse(url)[1]
    parts = name.split(':')
    return int(parts[-1])
class Node:
    """
    对等网络中的一个节点。
    """
    def __init__(self, url, dirname, secret):
        self.url = url
        self.dirname = dirname
        self.secret = secret
        self.known = set()
    def query(self, query, history=[]):
        """
        对文件进行查询，可能需要向其他已知的节点寻求帮助。返回文件作为字符串。
        """
        try:
            return self._handle(query)
        except UnhandledQuery:
            history = history + [self.url]
            if len(history) >= MAX_HISTORY_LENGTH: raise
            return self._broadcast(query, history)
    def hello(self, other):
        """
        用于将节点介绍给其他节点。
        """
        self.known.add(other)
        return 0
    def fetch(self, query, secret):
        """
        用于使节点查找文件并下载它。
        """
        if secret != self.secret: raise AccessDenied
        result = self.query(query)
        f = open(join(self.dirname, query), 'w')
        f.write(result)
        f.close()
        return 0
    def _start(self):
        """
        用于内部启动 XML-RPC 服务器。
        """
        s = SimpleXMLRPCServer(("", get_port(self.url)), logRequests=False)
        s.register_instance(self)
        s.serve_forever()
    def _handle(self, query):
        """
        用于内部处理查询。
        """
        dir = self.dirname
        name = join(dir, query)
        if not isfile(name): raise UnhandledQuery
        if not inside(dir, name): raise AccessDenied
        return open(name).read()
    def _broadcast(self, query, history):
        """
        用于内部向所有已知的节点广播查询。
        """
        for other in self.known.copy():
            if other in history: continue
            try:
                s = ServerProxy(other)
                return s.query(query, history)
            except Fault as f:
                if f.faultCode == UNHANDLED: pass
                else: self.known.remove(other)
            except:
                self.known.remove(other)
        raise UnhandledQuery
def main():
    url, directory, secret = sys.argv[1:]
    n = Node(url, directory, secret)
    n._start()
if __name__ == '__main__': main()
```
Listing 22-2 一个新的节点实现（`server.py`）

### 尝试第二种实现

首先，让我们重置工作环境。关闭之前示例中启动的两个终端，并在 Spyder 中重新启动内核。现在，在项目目录中创建两个文本文件，分别命名为`urls1.txt`和`urls2.txt`。

在`urls1.txt`中，添加以下行：

```
http://localhost:4243
```

在`urls2.txt`中，添加以下行：

```
http://localhost:4242
```

这对于我们的示例来说有效，因为我们在一个机器上运行了两个对等点。对于实际使用，这些文件将包含所有已知对等点的地址和监听端口，每行一个。您还应有两个名为`files1`和`files2`的目录，这些目录将包含对等点之间要共享的文件。请确保`test.txt`文件只存在于`files2`中。此时，项目目录应如图 22-5 所示。

![](img/118156_4_En_22_Fig5_HTML.jpg)
图 22-5 到目前为止的项目目录内容

打开两个新的终端。在第一个终端中，启动第一个对等点：

```
python client.py urls1.txt files1 http://localhost:4242
```

当你运行这个命令时，你应该会得到一个提示符，如下所示：

```
>
```

以同样的方式，在第二个 shell 中启动第二个对等点：

```
python client.py urls2.txt files2 http://localhost:4243
```

现在，在第一个终端中，尝试获取一个不存在的文件：

```
> fetch foo.txt
找不到文件 foo.txt
```

再次尝试该命令，但这次请求`test.txt`：

```
> fetch test.txt
```

提示符将再次出现，没有任何输出，但如果你检查`files1`目录，你会找到`test.txt`文件，该文件是从属于另一个对等点的`files2`目录中复制的（见图 22-6）。

![](img/118156_4_En_22_Fig6_HTML.jpg)
图 22-6 `test.txt`文件已复制到`files1`目录中

以同样的方式，您可以启动几个节点（在同一个机器上使用不同的端口或在不同的机器上），它们彼此了解（只需将所有 URL 放入 URL 文件中），并继续实验。当你对此感到厌烦时，继续下一节。

## 进一步探索

你可能已经想到了几种改进和扩展本章中描述的系统的方法。以下是一些想法：

*   添加缓存。如果你的节点通过调用`query`将文件中继，为什么不同时存储该文件？这样，你可以在下次有人请求相同的文件时更快地响应。您可能可以设置缓存的最大大小，删除旧文件等。

*   使用线程或异步服务器（有点困难）。这样，你可以同时向多个其他节点寻求帮助，而无需等待它们的回复，它们可以通过调用`reply`方法稍后给你回复。

*   允许更高级的查询，例如在文本文件的内容上进行查询。

*   更广泛地使用`hello`方法。当你通过调用`hello`发现一个新的对等点时，为什么不尽可能将它介绍给你所知道的每个对等点？也许你可以想出更多巧妙的方法来发现新的对等点？

*   了解分布式系统的表示状态转移（REST）哲学。REST 是 XML-RPC 等 Web 服务技术的替代方案。（例如，请参阅[`en.wikipedia.org/wiki/REST`](http://en.wikipedia.org/wiki/REST)）

*   使用`xmlrpc.client.Binary`包装文件，以使非文本文件的传输更安全。

*   阅读`SimpleXMLRPCServer`代码。查看`DocXMLRPCServer`类和`libxmlrpc`中的多调用扩展。

### 接下来是什么？

现在你已经有一个对等文件共享系统正在运行，如何让它更易于使用？在下一章中，你将学习如何添加 GUI 作为当前基于`cmd`界面的替代方案。