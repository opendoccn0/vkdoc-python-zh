# 14. 网络编程

在本章中，我将向您展示 Python 如何帮助您编写使用网络（如互联网）作为重要组件的程序的各种方法。Python 是网络编程的一个非常强大的工具。许多库都提供了常见的网络协议及其各种抽象层的实现，因此您可以专注于程序的逻辑，而不是在电线间传输比特。此外，编写处理各种可能没有现有代码的协议格式的代码也很容易，因为 Python 在处理字节流模式方面非常出色（您已经在以各种方式处理文本文件时看到了这一点）。

由于 Python 提供了如此丰富的网络工具供您使用，我这里只能简要地介绍其网络功能。您可以在本书的其他地方找到一些其他示例。第 15 章讨论了面向 Web 的网络编程，而后续章节中的几个项目都使用了网络模块来完成工作。

在本章中，我将为您概述 Python 标准库中的一些网络模块。然后，我们将讨论`SocketServer`类及其相关内容，接着简要介绍同时处理多个连接的各种方法。最后，我将向您介绍 Twisted 框架，这是一个丰富且成熟的框架，用于在 Python 中编写网络应用程序。

**注意**

如果您有一个严格的防火墙，那么一旦您开始运行自己的网络程序并停止它们连接到网络时，它可能会警告您一次。您应该配置防火墙以允许 Python 执行其工作，或者如果防火墙具有交互式界面，则在被要求时简单地允许连接。请注意，尽管（或者尤其是）如果您自己编写了软件，但连接到网络的任何软件都可能是潜在的安全风险。

## 几个网络模块

在标准库中，您可以找到大量的网络模块，在其他地方还有更多。除了那些明显主要处理网络的模块之外，还有几个模块（例如，处理网络传输的各种数据编码形式的模块）可能被视为与网络相关。在这里，我们只需看看其中的一些核心模块。

### socket 模块

网络编程的基本组件是*套接字*。套接字基本上是一个“信息通道”，两端都有一个程序。这些程序可能位于不同的计算机上（通过网络连接），并且可以通过套接字相互发送信息。大多数 Python 网络编程都隐藏了`socket`模块的基本工作原理，并且不直接与套接字交互。

套接字有两种类型：服务器套接字和客户端套接字。创建服务器套接字后，您会告诉它等待连接。然后，它将在特定的网络地址（IP 地址和端口号的组合）上监听，直到客户端套接字连接。然后，它们可以开始通信。

处理客户端套接字通常比处理服务器端简单得多，因为服务器必须随时准备好处理客户端的连接，并且必须处理多个连接，而客户端只需连接、执行操作然后断开连接。在本章的后面部分，我将通过`SocketServer`类家族和 Twisted 框架讨论服务器编程。

套接字是`socket`模块中的`socket`类的实例。它使用最多三个参数进行实例化：地址族（默认为`socket.AF_INET`）、是否为流（`socket.SOCK_STREAM`，默认）或数据报（`socket.SOCK_DGRAM`）套接字，以及协议（默认为 0，这应该没问题）。对于普通的套接字，您实际上不需要提供任何参数。

服务器套接字使用其`bind`方法将其绑定到给定地址，然后调用`listen`方法。然后，客户端套接字可以使用其`connect`方法与`bind`中使用的相同地址连接到服务器。（在服务器端，例如，您可以使用`socket.gethostname`函数获取当前机器的名称。）在这种情况下，地址只是一个形式为`(host, port)`的元组，其中`host`是主机名（例如`www.example.com`）和`port`是端口号（一个整数）。`listen`方法接受一个单一参数，即其 backlog 的长度（在连接开始被拒绝之前允许排队等待接受连接的数量）。

一旦服务器套接字开始监听，它就可以开始接受客户端。这是通过`accept`方法完成的。此方法将阻塞（等待），直到客户端连接，然后它将返回一个形式为`(client, address)`的元组，其中`client`是客户端套接字，`address`是前面解释的地址。服务器可以按照自己的意愿处理客户端，然后再次调用`accept`开始等待新的连接。这通常在一个无限循环中完成。

**注意**

这里讨论的服务器编程形式称为*阻塞*或*同步*网络编程。在本章后面的“多个连接”部分，您将看到非阻塞或异步网络编程的示例，以及使用线程同时处理多个客户端的方法。

对于传输数据，套接字有两个方法：`send`和`recv`（表示“接收”）。您可以使用字符串参数调用`send`来发送数据，并可以使用所需的（最大）字节数调用`recv`来接收数据。如果您不确定使用哪个数字，1024 是一个不错的选择。

列表 14-1 和 14-2 显示了一个尽可能简单的客户端/服务器对示例。如果您在同一台机器上运行它们（首先启动服务器），服务器应该打印出有关获取连接的消息，然后客户端应该打印出从服务器接收到的消息。在这个简单的示例中，我们将在连接成功后关闭客户端和服务器。通常，服务器将保持活动状态并监听，同时为多个客户端提供服务。

**注意**

您使用的端口号通常受到限制。在 Linux 或 UNIX 系统中，您需要管理员权限才能使用小于 1024 的端口。这些低编号端口用于标准服务，例如，如果您有 Web 服务器，则端口 80 用于您的 Web 服务器。此外，如果您使用 Ctrl+C 停止服务器，例如，您可能需要等待一段时间才能再次使用相同的端口号（您可能会收到“地址已在使用中”的错误）。

```python
import socket
server_address = ('localhost', 12345)
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client_socket.connect(server_address)
data = client_socket.recv(1024)
print(f"Received from server: {data.decode()}")
client_socket.close()
```
Listing 14-2
一个简单的客户端

```python
import socket
server_address = ('localhost', 12345)
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_socket.bind(server_address)
server_socket.listen(1)
print(f"Waiting for connections on {server_address}")
client_socket, client_address = server_socket.accept()
print(f"Connecting from {client_address}")
message = "Hello, clients! Connection established."
client_socket.sendall(message.encode())
client_socket.close()
server_socket.close()
```
Listing 14-1
一个简单的服务器套接字

将服务器代码（Listing 14-1）保存为 `socket_server.py`，将客户端代码（Listing 14-2）保存为 `socket_client.py`。在 Listing 14-1 中，您可以看到服务器首先通过 IP（在本例中为 localhost，但您可以将其替换为 IP 地址）和端口号进行定义。然后，通过指定 IP 地址是 Internet 协议 v4 的 `socket.AF_INET` 参数以及它使用 TCP 协议的 `socket.SOCK_STREAM` 参数来创建服务器套接字。然后，使用 `socket.bind` 函数将套接字绑定到具有 IP 和端口号的服务器。代码的其余部分定义了与客户端套接字的监听和连接，以及随后的信息交换，在我们的情况下，这由简单的文本字符串组成。`socket.listen` 函数接受作为参数的最大套接字客户端数量，在我们的情况下是 1。

套接字客户端代码（Listing 14-2）要简单得多。首先定义您想要连接的服务器，包括 IP（localhost）和端口号。然后创建一个使用 TCP 协议的 IPv4 套接字，就像为服务器所做的那样。最后，连接到服务器。其余的是与文本字符串形式的信息交换相关的代码。

在每个程序的末尾，套接字都会关闭。

要测试此代码，您可以在同一台计算机上运行两个程序。首先打开一个终端并运行服务器代码：

```bash
$ python socket_server.py
```

如果一切顺利，以下消息将立即出现：

```
Waiting for connections on ('localhost', 12345)
```

然后服务器将监听来自客户端的连接。在第二个终端中，启动客户端程序：

```bash
$ python socket_client.py
```

此时，客户端连接到服务器，并将交换文本字符串，这些字符串将在终端中打印出来。最终，两个套接字都将关闭，程序将终止。示例如图 14-1 所示。

![](img/118156_4_En_14_Fig1_HTML.png)

图 14-1

在 Windows 命令提示符下，Python 套接字服务器在 localhost 端口 12345 上等待连接。客户端套接字连接，发送“Hello, clients!”感叹号连接已建立。服务器接收，可能打印。

图 14-1

套接字服务器和套接字客户端在两个不同的终端中执行

您可以在 Python 库参考和 Gordon McMillan 的 Socket Programming HOWTO（[`http://docs.python.org/dev/howto/sockets.xhtml`](http://docs.python.org/dev/howto/sockets.xhtml)）中找到有关 `socket` 模块的更多信息。

### urllib3 模块

在可用的网络库中，可能给您带来最大性价比的是 `urllib3`。它是一个 Python 库，提供了一种强大的接口来制作 HTTP 请求。它使您能够访问网络上的文件，就像它们位于您的计算机上一样。通过简单的函数调用，几乎您可以用统一资源定位符（URL）引用的任何内容都可以用作程序的输入。只需想象一下，如果您将此与 `re` 模块结合起来，您将获得哪些可能性：您可以下载网页，提取信息，并创建您发现内容的自动报告。

您可以几乎像打开本地文件一样打开远程文件；区别在于您只能使用只读模式，并且您使用 `urlopen` 从 `urllib.request` 模块而不是 `open`（或 `file`）。

```python
>>> import urllib3
>>> http = urllib3.PoolManager()
>>> response = http.request('GET', 'https://www.python.org')
>>> print(response.data)
```

如果您在线，则变量 `response` 现在应包含一个 HTTP 数据包。使用 `urllib3` 发出的请求返回的 HTTP 数据包是 `HTTPResponse` 类的对象。您可以通过此对象访问响应体、标题和其他有用的信息。例如，在 `response.data` 中，您可以获取 Python 网页的 HTML 代码（[`http://www.python.org`](http://www.python.org)）。

假设您想提取您刚刚打开的 Python 页面上的“Docs”链接的（相对）URL。对于这种类型的 HTML 页面工作，没有比 BeautifulSoup 更好的工具了。Listing 14-3 提供了如何做到这一点的示例。

```python
import urllib3
from bs4 import BeautifulSoup
http = urllib3.PoolManager()
response = http.request('GET', 'https://www.python.org')
if response.status == 200:
    soup = BeautifulSoup(response.data, 'html.parser')
    about_link = soup.find('a', string='Docs')
    if about_link:
        print(f"'Docs' link: {about_link.get('href')}")
    else:
        print("'Docs' link not found.")
else:
    print(f" Error in request: {response.status}")
```
Listing 14-3
在 HTML 页面上进行链接搜索

通过运行 Listing 14-3 中的代码，您将在输出中获得所需的链接。

```
链接 'Docs' : https://docs.python.org
```

通常，加载文本文件（TXT、CSV 等）的内容非常有用。例如，GitHub 托管了许多文本文件，例如源代码、readme 文件、配置文件等等。

让我们打开 GitHub 项目 `mechanismcomplex/d3.examples`。在这个项目中，有许多文件可供选择。让我们以一个小的文件为例，例如 `Readme.txt`。

转到链接 ([`https://github.com/meccanismocomplesso/d3.examples/blob/master/Readme.txt`](https://github.com/meccanismocomplesso/d3.examples/blob/master/Readme.txt)) 以加载页面，如图 14-2 所示。右键单击“Raw”按钮以获取上下文菜单，然后单击“复制链接地址”。使用您获得的任何链接。（它可能不同于示例中给出的链接。）

![](img/118156_4_En_14_Fig2_HTML.png)

在 d3 dot examples 公共存储库中的代码存储库中包含一个 Readme dot text 文件，其中包含内容。Ciao 感叹号。这是第一个 readme 文件。在代码屏幕右上角突出显示了“Raw”按钮。

图 14-2

GitHub 上共享的源文件

```python
>>> response = http.request('GET', \
'https://github.com/meccanismocomplesso/d3.examples/raw/master/Readme.txt')
>>> print(response.data.decode())
Ciao!
This is the first readme file
```

如您所见，您已检索到文件的内容。`decode` 函数使我们能够正确地读取它。

### 其他模块

如前所述，除了本章明确讨论的模块之外，Python 库和其他地方还有大量的网络相关模块。表 14-1 列出了 Python 标准库中的一些模块。

表 14-1

标准库中的部分网络相关模块

| 模块 | 描述 |
| --- | --- |
| `asynchat` | `asyncore` 的附加功能 |
| `asyncore` | 异步套接字处理器 |
| `cgi` | 基本的 CGI 支持 |
| `Cookie` | Cookie 对象操作，主要用于服务器 |
| `http.cookiejar` | 客户端 Cookie 支持 |
| `email` | 支持电子邮件消息（包括 MIME） |
| `ftplib` | FTP 客户端模块 |
| `gopherlib` | Gopher 客户端模块 |
| `http.client` | HTTP 客户端模块 |
| `imaplib` | IMAP4 客户端模块 |
| `mailbox` | 读取几种邮箱格式 |
| `mailcap` | 通过 mailcap 文件访问 MIME 配置 |
| `mhlib` | 访问 MH 邮箱 |
| `nntplib` | NNTP 客户端模块 |
| `poplib` | POP 客户端模块 |
| `robotparser` | 解析 Web 服务器 robot 文件的支持 |
| `xmlrpc.server` | 简单的 XML-RPC 服务器 |
| `smtpd` | SMTP 服务器模块 |
| `smtplib` | SMTP 客户端模块 |
| `telnetlib` | Telnet 客户端模块 |
| `xmlrpc.client` | XML-RPC 客户端支持 |

## socketserver 和 http.server

自从 Python 2 中的 `SocketServer` 模块以来，已经发生了许多变化。在 Python 3 中，该模块发生了巨大变化，并已拆分为两个新的模块：

*   `socketserver`
*   `http.server`

`socketserver` 模块提供了实现基于套接字的服务器的类。以下是一些主要类和概念：

*   `socketserver.TCPServer` 和 `socketserver.UDPServer`：这些类提供了创建 TCP 和 UDP 服务器的基类。您可以通过子类化它们来定制服务器行为。
*   `socketserver.BaseRequestHandler`：这是处理客户端请求的基类。您可以通过子类化它来定义服务器接收到请求时的自定义行为。
*   `socketserver.ThreadingMixIn` 和 `socketserver.ForkingMixIn`：这些是混入类，您可以使用它们来通过线程或进程启用请求的并发处理。

`http.server` 模块提供了实现 HTTP 服务器的框架。它是 Python 2 中的 `SimpleHTTPServer` 模块的更新和改进版本。以下是一些主要类和概念：

*   `http.server.HTTPServer`：该类表示 HTTP 服务器并处理传入的请求。
*   `http.server.BaseHTTPRequestHandler`：该基类提供了处理各种类型 HTTP 请求的方法，例如 GET 和 POST。您可以通过子类化它来定制服务器行为。
*   `http.server.SimpleHTTPRequestHandler`：这是 `BaseHTTPRequestHandler` 的子类，它处理 GET 和 HEAD 请求，为共享静态文件提供基本 HTTP 服务器功能。
*   `http.server.CGIHTTPRequestHandler`：这是 `BaseHTTPRequestHandler` 的子类，它添加了对运行 CGI 脚本的支持。此模块允许您执行服务器目录中存在的 CGI 脚本。

```
from http.server import HTTPServer, SimpleHTTPRequestHandler
if __name__ == "__main__":
    server_address = ('localhost', 8000)
    with HTTPServer(server_address, SimpleHTTPRequestHandler) as server:
        print(f"Server listening on {server_address}")
        server.serve_forever()
```

```
import socketserver
class MyTCPHandler(socketserver.BaseRequestHandler):
    def handle(self):
        data = self.request.recv(1024)
        self.request.sendall(data)
if __name__ == "__main__":
    server_address = ('localhost', 12345)
    with socketserver.TCPServer(server_address, MyTCPHandler) as server:
        print(f"Server listening on {server_address}")
        server.serve_forever()
```

列表 14-4 和列表 14-5 分别是使用 `socketserver` 和 `http.server` 模块实现的两个最小服务器版本。从代码中可以看出，使用 `socketserver` 时使用 `Handler` 类，而使用 `http.server` 时则不需要。

## 多重连接

到目前为止讨论的服务器解决方案都是 `同步的`：一次只能有一个客户端连接并处理其请求。如果某个请求需要一些时间，例如，例如一个完整的聊天会话，那么同时处理多个连接就很重要。

您可以通过三种主要方式处理多个连接：进程创建、线程和异步 I/O。进程创建和线程可以通过使用 `socketserver` 服务器中的混入类非常简单地处理。然而，`http.server` 模块并不自动处理 HTTP 请求的并发，这意味着它一次只能处理一个请求。在服务器必须处理许多并发请求的环境中，例如，在高流量生产环境中，这可能不是最佳选择。

为了处理并发，您可以将 `http.server` 模块与 `socketserver` 模块结合使用，具体来说，使用 `socketserver.ThreadingMixIn` 或 `socketserver.ForkingMixIn` 来启用跨线程或进程的请求并发处理。这些混入类是 `socketserver` 模块的一部分，可以与 `http.server` 结合使用以获得并发 HTTP 服务器（请参阅列表 14-6 和 14-7）。即使您想自己实现它们，这些方法也非常容易使用。然而，它们也有一些缺点。进程创建会占用资源，并且如果您有很多客户端，可能不会很好地扩展（尽管，对于合理数量的客户端，在现代 UNIX 或 Linux 系统上，进程创建相当高效，如果您有一个多 CPU 系统，则可能更加高效）。线程可能导致同步问题。我不会在这里详细讨论这些问题（也不会深入讨论多线程），但我会向您展示如何在以下部分中使用这些技术。

进程创建？线程？这一切都是什么意思？

以防您不知道进程创建或线程，这里有一些澄清。`进程创建` 是 UNIX 的术语。当您对进程（正在运行的程序）进行进程创建时，您基本上是复制它，两个结果进程从当前执行点开始运行，每个进程都有自己的内存副本（变量等）。一个进程（原始进程）将是 `父进程`，而另一个（副本）将是 `子进程`。如果您是科幻迷，您可能会想到平行宇宙；进程创建操作在时间线上创建了一个分支，您最终会得到两个宇宙（两个进程）独立存在。幸运的是，进程能够确定它们是原始的还是子进程（通过查看进程创建函数的返回值），因此它们可以采取不同的行动。（如果它们不能，这又有什么意义呢？两个进程都会做相同的工作，您只会使计算机过载。）

在进程创建服务器中，为每个客户端连接都会创建一个子进程。父进程继续监听新的连接，而子进程处理客户端。当客户端满意时，子进程简单地退出。因为创建的进程并行运行，所以客户端不需要互相等待。

因为分叉可能会消耗较多资源（每个分叉进程都需要自己的内存），所以存在一个替代方案：线程。`线程`是轻量级进程，或者说是子进程，它们都存在于同一个（真实）进程内，共享相同的内存。这种减少资源消耗的做法虽然有其缺点。由于线程共享内存，你必须确保它们不会相互干扰变量，或者同时尝试修改相同的东西，造成混乱。这些问题属于“同步”范畴。在现代操作系统（除了不支持分叉的微软 Windows）中，分叉实际上相当快，现代硬件可以更好地处理资源消耗。如果你不想麻烦同步问题，那么分叉可能是一个好的替代方案。

然而，最好的办法可能是完全避免这种并行性。在本章中，你将找到其他基于 `select` 函数的解决方案。避免线程和分叉的另一种方法是切换到无栈 Python(`http://stackless.com`)，这是一种专为能够快速且无痛苦地在不同上下文之间切换而设计的 Python 版本。它支持一种类似于线程的并行形式，称为`微线程`，其可扩展性比真实线程要好得多。例如，Stackless Python 微线程已被用于 EVE Online(`http://www.eve-online.com`)来服务数千名用户。

异步 I/O 在低级别实现上要困难一些。基本机制是 `select` 模块的 `select` 函数（在“使用 select 和 poll 进行异步 I/O”部分中描述），处理起来相当困难。幸运的是，存在一些在更高级别上与异步 I/O 一起工作的框架，它们提供了一个简单、抽象的接口，用于非常强大且可扩展的机制。这种类型的基本框架包含在标准库中，由 `asyncore` 和 `asynchat` 模块组成。Twisted（本章稍后讨论）是一个非常强大的异步网络编程框架。

### 使用 socketserver 框架增强 HTTP 服务器

使用 `socketserver` 框架从 HTTP 服务器创建分叉或线程服务器非常简单，几乎不需要任何解释。列表 14-6 和 14-7 展示了如何将列表 14-3 中的服务器分别转换为分叉和线程服务器。请注意，在 Windows 上分叉不起作用，所以你必须使用 `TreadingMixIn`。

```
from http.server import HTTPServer, SimpleHTTPRequestHandler
from socketserver import ForkingMixIn
class ForkingHTTPServer(ForkingMixIn, HTTPServer):
    pass
if __name__ == "__main__":
    server_address = ('localhost', 8000)
    with ForkingHTTPServer(server_address, SimpleHTTPRequestHandler) as server:
        print(f" Server listening on {server_address}")
        server.serve_forever()
```
Listing 14-7 一个线程服务器

```
from http.server import HTTPServer, SimpleHTTPRequestHandler
from socketserver import ThreadingMixIn
class ThreadedHTTPServer(ThreadingMixIn, HTTPServer):
    pass
if __name__ == "__main__":
    server_address = ('localhost', 8000)
    with ThreadedHTTPServer(server_address, SimpleHTTPRequestHandler) as server:
        print(f" Server listening on {server_address}")
        server.serve_forever()
```
Listing 14-6 一个分叉服务器

### 使用 asyncio 进行异步 I/O

在 Python 2 中，通常使用 `select` 和 `poll` 模块来处理多个 I/O 任务的异步操作。然而，需要注意的是，这两个模块在处理大量文件描述符时可能会变得效率低下。在这种情况下，最好考虑更高级的解决方案，如 Python 3 中的 `asyncio`，它提供了一个更现代和灵活的异步编程模型。`asyncio` 模块是 Python 标准库的组成部分，并得到社区的积极支持。较旧的 `select` 和 `poll` 模块可能不会得到相同级别的维护和支持。

`asyncio` 模块提供了比 `select` 和 `poll` 更高层次的抽象，使得编写异步代码更加容易，并提高了可读性。有几个原因选择 `asyncio`：

*   代码通常更易于阅读和理解（协程、`async`/`await` 和 `asyncio` 实用函数使得处理异步性更加容易）。
*   代码结构更清晰，接口更友好（`asyncio` 为开发异步应用程序提供了一个更完整的框架）。
*   `asyncio` 设计用于处理数千个并发连接而不会出现问题，这得益于其基于事件循环的实现。
*   它提供了一系列额外的功能（高级协议、传输、异步读取器和写入器、协程和可等待对象）。
*   它与其他异步库（如 `aiohttp`、`aioredis`）很好地集成。

让我们使用 `asyncio` 开发一个异步监听服务器，就像列表 14-8 中的那样。复制代码并将其保存为 `asyncio_server.py`。对于一组并发连接到服务器的客户端的模拟，请参考列表 14-9。复制此代码并将其保存为 `asyncio_clients.py`。

在列表 14-8 中，使用 `asyncio.start_server` 创建了一个监听本地主机（127.0.0.1）和端口 12345 的服务器。对于每个传入的连接，都会调用 `handle_client` 函数。在列表 14-9 中，你可以看到将创建三个不同的客户端，并将相互竞争以连接到服务器。这三个客户端中的每一个都通过 `messages` 列表中的不同消息进行标识。每个客户端都使用 `asyncio.open_connection` 连接到服务器。然后，它向服务器发送一条消息并接收一个响应。服务器和客户端都使用 `asyncio.run` 来执行它们的主要功能。

请注意，`asyncio.run` 仅从 Python 3.7 开始可用。如果你使用的是较旧版本，则可以使用 `asyncio.get_event_loop().run_until_complete(main())` 代替。

```
import asyncio
async def simulate_client(message):
    reader, writer = await asyncio.open_connection('localhost', 12345)
    print(f"Sending {message!r}")
    writer.write(message.encode())
    data = await reader.read(100)
    print(f"Received: {data.decode()!r}")
    print("Closing the connection")
    writer.close()
async def main():
    messages = ["Hello, Asyncio Server!", "How are you?", "Goodbye!"]
    await asyncio.gather(*[simulate_client(message) for message in messages])
if __name__ == "__main__":
    asyncio.run(main())
```
Listing 14-9 多个异步客户端（asyncio_clients.py）

```
import asyncio
async def handle_client(reader, writer):
    data = await reader.read(100)
    message = data.decode()
    addr = writer.get_extra_info('peername')
    print(f"Received {message} from {addr}")
    print("Sending a confirmation message to the client...")
    writer.write(data)
    await writer.drain()
    print("Connection with client closed.")
    writer.close()
async def main():
    server = await asyncio.start_server(
        handle_client, 'localhost', 12345)
    addr = server.sockets[0].getsockname()
    print(f"Server listening on {addr}")
    async with server:
        await server.serve_forever()
if __name__ == "__main__":
    asyncio.run(main())
```
Listing 14-8 一个异步服务器（asyncio_server.py）

要运行此代码，您需要在两个终端中打开，一个用于服务器，另一个用于客户端。首先在第一个终端中启动 asyncio 服务器：

```
$ python asyncio_server.py
Server listening on ('127.0.0.1', 12345)
```

您将获得对应于 localhost 的 IP 地址和监听端口。然后，在第二个终端中运行三个竞争的客户端。

```
$ python asyncio_clients.py
Sending 'Hello, Asyncio Server!'
Sending 'Goodbye!'
Sending 'How are you?'
Received: 'Hello, Asyncio Server!'
Closing the connection
Received: 'Goodbye!'
Closing the connection
Received: 'How are you?'
Closing the connection
```

所有三个竞争消息的发送顺序以及随后由服务器处理和重新发送的顺序将在每次执行中有所不同。从输出（参见图 14-3）中我们可以看到，在这种情况下，第三条消息是在第二条消息之前发送给服务器的，因此先被处理。您的结果可能会有所不同。

![](img/118156_4_En_14_Fig3_HTML.png)

两个命令提示符描述了一个 asynctio 服务器接收消息、发送确认和关闭连接。一个 asynctio 客户端发送消息、接收确认和相应地关闭连接。

图 14-3 两个不同终端上的 Asynctio 服务器和客户端

# Twisted

Twisted，来自 Twisted Matrix 实验室（[`http://twistedmatrix.com`](http://twistedmatrix.com)），是一个用于 Python 的事件驱动网络框架，最初是为网络游戏开发的，但现在被各种网络软件所使用。在 Twisted 中，您实现事件处理器，就像在 GUI 工具包中做的那样（参见第 12 章）。实际上，Twisted 与几个常见的 GUI 工具包（`Tk`、`GTK`、`Qt` 和 `wxWidgets`）配合得相当好。在本节中，我将介绍一些基本概念，并展示如何使用 Twisted 进行一些相对简单的网络编程。一旦您掌握了基本概念，您就可以查看 Twisted 文档（可在 Twisted 网站上找到，附带大量其他信息）来进行更严肃的网络编程。Twisted 是一个非常丰富的框架，支持许多其他功能，包括 Web 服务器和客户端、`SSH2`、`SMTP`、`POP3`、`IMAP4`、`AIM`、`ICQ`、`IRC`、`MSN`、`Jabber`、`NNTP`、`DNS` 等！

注意

在撰写本文时，Twisted 的全部功能仅适用于 Python 2，尽管框架的越来越多的部分正在被移植到 Python 3。本节剩余部分的代码示例使用 Python 2.7。

## 下载和安装 Twisted

安装 Twisted 非常简单。

```shell
$ pip install twisted
```

然后您就可以开始了。

## 编写 Twisted 服务器

本章前面编写的简单套接字服务器非常明确。其中一些具有显式的事件循环，用于查找新连接和新数据。基于 `SocketServer` 的服务器有一个隐式循环，其中服务器查找连接并为每个连接创建一个处理器，但处理器仍然必须显式地尝试读取数据。Twisted 使用更基于事件的方法。要编写一个基本服务器，您实现处理新客户端连接、新数据到达和客户端断开连接（以及许多其他事件）的情况的事件处理器。专用类可以从基本事件构建更精细的事件，例如包装“数据到达”事件，收集数据直到找到换行符，然后调度“一行数据到达”事件。

注意

在本节中我没有处理但 Twisted 有点典型的是 deferred 和延迟执行的概念。有关更多信息，请参阅 Twisted 文档（例如，请参阅 Twisted 文档的 HOWTO 页面上的名为“Deferreds are beautiful”的教程）。

您的事件处理器定义在协议中。您还需要一个工厂，当新连接到达时可以构建这样的协议对象。如果您只想创建自定义协议类的实例，可以使用 Twisted 中的 `Factory` 类，该类位于 `twisted.internet.protocol` 模块中。当您编写协议时，使用与您的超类相同的模块中的 `Protocol`。当您获得连接时，事件处理器 `connectionMade` 被调用。当您失去连接时，`connectionLost` 被调用。通过处理程序 `dataReceived` 从客户端接收数据。当然，您不能使用事件处理策略向客户端发送数据——为此您使用对象 `self.transport`，它有一个 `write` 方法。它还有一个 `client` 属性，其中包含客户端地址（主机名和端口）。

在列表 14-10 中，您将找到通用 twisted 服务器的代码。将其复制并保存为 `twisted_server.py`。列表 14-11 中有生成三个 twisted 客户端的代码，这些客户端将竞争与服务器通信。也将此代码复制并保存为 `twisted_clients.py`。

### 服务器代码

```python
from twisted.internet import reactor, protocol
class TwistedServer(protocol.Protocol):
    def connectionMade(self):
        print("Connection established with the client.")
    def dataReceived(self, data):
        print(f"Received: {data.decode()}")
        self.transport.write(data)
    def connectionLost(self, reason):
        print("Connection lost with the client.")
class TwistedServerFactory(protocol.Factory):
    def buildProtocol(self, addr):
        return TwistedServer()
if __name__ == "__main__":
    reactor.listenTCP(12345, TwistedServerFactory(), interface="127.0.0.1")
    reactor.run()
```

Listing 14-10
使用 Twisted 的简单服务器

Twisted 提供了广泛的功能，列表 14-8 中的服务器代码仅使用了其中的一些关键概念。函数 `reactor.listenTCP` 用于初始化一个监听特定端口（我们以 12345 为例）的 IP 地址 `127.0.0.1`（localhost）的 TCP 服务器。`TwistedServerFactory()` 是一个对象，每次接受新连接时都会创建 `TwistedServer` 类的新实例。

`TwistedServer` 类从 `protocol.Protocol` 继承。协议定义了连接一端的基本行为。`TwistedServerFactory` 类从 `protocol.Factory` 继承，并负责创建新的协议实例，即新的连接。我们使用 `self.transport.write` 向连接的客户端发送数据，并使用 `self.transport.loseConnection` 关闭连接。

The call to `reactor.run` starts Twisted’s event loop. The program will continue to loop and process events until `reactor.stop` is called. Twisted’s architecture is based on the concept of a “reactor pattern,” where an object called `reactor` handles all asynchronous events. Twisted takes care of many complexities related to event handling and concurrency, allowing you to focus on application logic.

### 客户端代码

```python
from twisted.internet import reactor, protocol, defer
class TwistedClient(protocol.Protocol):
    def __init__(self, message, deferred):
        self.message = message
        self.deferred = deferred
    def connectionMade(self):
        print("Connection established with the server.")
        print(f"Sending: {self.message}")
        self.transport.write(self.message.encode())
    def dataReceived(self, data):
        print(f"Received: {data.decode()}")
        self.transport.loseConnection()
    def connectionLost(self, reason):
        print("Connection lost with the server.")
        self.deferred.callback(None)
class TwistedClientFactory(protocol.ClientFactory):
    def __init__(self, message, deferred):
        self.message = message
        self.deferred = deferred
    def buildProtocol(self, addr):
        return TwistedClient(self.message, self.deferred)
    def clientConnectionFailed(self, connector, reason):
        print(f"Connection failed: {reason.getErrorMessage()}")
        self.deferred.errback(reason)
    def clientConnectionLost(self, connector, reason):
        print(f"Connection lost: {reason.getErrorMessage()}")
def simulate_concurrent_clients(messages):
    deferreds = []
    for message in messages:
        d = defer.Deferred()
        client = protocol.ClientCreator(reactor, TwistedClient)
        connector = reactor.connectTCP("127.0.0.1", 12345, TwistedClientFactory(message, d))
        deferreds.append(d)
    return defer.DeferredList(deferreds)
if __name__ == "__main__":
    # Simulate the concurrent activity of three clients
    messages = ["Hello, Twisted Server!", "How are you?", "Goodbye!"]
    d = simulate_concurrent_clients(messages)
    d.addCallback(lambda _: reactor.stop())
    reactor.run()
```

Listing 14-11
Multiple Concurrent Clients Using Twisted

Now let’s look a bit closer at the client code (Listing 14-11). `TwistedClientFactory` is responsible for creating new instances of the protocol when the client connects to the server. The `self.transport.write` call is similar to the server usage and is used to send data to the server. Similarly, `self.transport.loseConnection` is used to close the connection after receiving a response from the server.

The `reactor.connectTCP` function is used to connect to a TCP server, and the `TwistedClientFactory` is used to instantiate the client protocol and handle connection events. The use of `defer.Deferred` and `defer.DeferredList` is part of Twisted’s handling of asynchronous operations. A `Deferred` represents an ongoing asynchronous operation. In the code, `defer.DeferredList(deferreds)` is used to wait for all client connections to complete before stopping the reactor.

### 测试运行

Again, the best way to test the operation of these two programs will be to operate in two different terminals. In the first terminal we start the server with the following command:

```shell
$ python twisted_server.py
```

The server will not give any output messages but is active and waiting for clients. Then, in the other terminal we start the clients with the following command:

```shell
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

*   **Sockets and the `socket` module:** Sockets are information channels that let programs (processes) communicate, possibly across a network. The `socket` module gives you low-level access to both client and server sockets. Server sockets listen at a given address for client connections, while clients simply connect directly.
*   **`urllib3`:** This module lets you read and download data from various servers, given a URL to the data source.
*   **The `socketserver` and `http.server` frameworks:** This is a network of synchronous server base classes, found in the standard library, which lets you write servers quite easily. There is even support for simple web (HTTP) servers with CGI. If you want to handle several connections simultaneously, you need to use a `forking` or `threading` mix-in class.
*   **`asyncio`:** This module lets you handle a set of connections and find out which ones are ready for reading and writing, which means that you can serve several connections piecemeal, in a round-robin fashion. This gives the illusion of handling several connections at the same time and, although superficially a bit more complicated to code, is a much more scalable and efficient solution than threading or forking.
*   **`Twisted`:** This framework, from Twisted Matrix Laboratories, is very rich and complex, with support for most major network protocols. Even though it is large and some of the idioms used may seem a bit foreign, basic usage is very simple and intuitive. The `Twisted` framework is also asynchronous, so it’s very efficient and scalable. If you have `Twisted` available, it may very well be the best choice for many custom network applications.

### What Now?

You thought we were finished with network stuff now, huh? Not a chance. The next chapter deals with a quite specialized and much publicized entity in the world of networking: the Web.