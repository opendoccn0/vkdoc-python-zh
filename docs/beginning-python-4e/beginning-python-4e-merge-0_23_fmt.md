# 23. 项目 4：文件共享 II——现在有了 GUI！

这个项目相对较短，因为大部分你需要的功能已经在第 22 章中编写了。在本章中，你将看到将 GUI 添加到现有 Python 程序是多么容易。

## 问题是什么？

在这个项目中，我们将扩展第 22 章节中开发的文件共享系统，并添加一个图形用户界面客户端。这将使程序更容易使用，这意味着更多的人可能会选择使用它（当然，多个用户共享文件是程序的主要目的）。这个项目的次要目标是证明一个具有足够模块化设计的程序可以很容易地进行扩展（使用面向对象编程的一个论点）。

GUI 客户端应满足以下要求：

*   它应允许您输入一个文件名并将其提交给服务器的`fetch`方法。
*   它应列出服务器文件目录中当前可用的文件。

就这样。因为您已经拥有大部分系统正在运行，所以 GUI 部分是一个相对简单的扩展。

## 有用的工具

除了第 22 章节中使用的工具外，您还需要 Tkinter 工具包，它通常包含在大多数 Python 安装中。有关 Tkinter 的更多信息，请参阅第 12 章。如果您想使用另一个 GUI 工具包，请随意使用。本章的示例将向您展示如何使用您喜欢的工具构建自己的实现。

## 准备工作

在开始此项目之前，您应该拥有第 22 章节中的项目 3，并安装了一个可用的 GUI 工具包，如前所述。除此之外，此项目不需要进行任何重大的准备工作。

## 第一次实现

如果您想查看第一次实现的完整源代码，可以在本节后面的列表 23-1 中找到。大部分功能与上一章的项目非常相似。客户端通过一个接口（`fetch`方法）提供用户访问服务器功能的方式。让我们回顾一下代码中的 GUI 特定部分。

第 22 章节中的客户端是`cmd.Cmd`的子类；本章中描述的`Client`是`tkinter.Frame`的子类。虽然您不需要将`tkinter.Frame`作为子类（您可以创建一个完全独立的`Client`类），但这可以是一种自然地组织代码的方式。与 GUI 相关的设置放置在一个单独的方法中，该方法称为`create_widgets`，在构造函数中被调用。它创建一个用于文件名的输入框，以及一个用于获取指定文件的按钮，按钮的动作设置为`fetch_handler`方法。此事件处理器与第 22 章节中的`do_fetch`处理器非常相似。它从`self.input`（文本字段）检索查询。然后，在`try`/`except`语句中调用`self.server.fetch`。

列表 23-1 显示了第一次实现的源代码。在 Spyder 中，打开`chapt22`项目，在编辑器中输入列表 23-1 中的代码，并将其保存为`simple_guiclient.py`。

```python
from xmlrpc.client import ServerProxy, Fault
from server import Node, UNHANDLED
from client import random_string
from threading import Thread
from time import sleep
from os import listdir
import sys
import tkinter as tk

HEAD_START = 0.1 # Seconds
SECRET_LENGTH = 100

class Client(tk.Frame):
    def __init__(self, master, url, dirname, urlfile):
        super().__init__(master)
        self.node_setup(url, dirname, urlfile)
        self.pack()
        self.create_widgets()

    def node_setup(self, url, dirname, urlfile):
        self.secret = random_string(SECRET_LENGTH)
        n = Node(url, dirname, self.secret)
        t = Thread(target=n._start, daemon=True)
        t.start()

        # Give the server a head start:
        sleep(HEAD_START)
        self.server = ServerProxy(url)
        for line in open(urlfile):
            line = line.strip()
            self.server.hello(line)

    def create_widgets(self):
        self.input = input = tk.Entry(self)
        input.pack(side='left')
        self.submit = submit = tk.Button(self)
        submit['text'] = "Fetch"
        submit['command'] = self.fetch_handler
        submit.pack()

    def fetch_handler(self):
        query = self.input.get()
        try:
            self.server.fetch(query, self.secret)
        except Fault as f:
            if f.faultCode != UNHANDLED: raise
            print("Couldn't find the file", query)

def main():
    urlfile, directory, url = sys.argv[1:]
    root = tk.Tk()
    root.title("File Sharing Client")
    client = Client(root, url, directory, urlfile)
    client.mainloop()

if __name__ == "__main__": main()
```

Listing 23-1
一个简单的 GUI 客户端（`simple_guiclient.py`）

除了前面解释的相对简单的代码之外，GUI 客户端的工作方式与第 22 章节中的基于文本的客户端相同。您也可以以相同的方式运行它。在外部打开两个终端到 Spyder IDE。清理`files1`目录，删除文件`test.txt`。在第一个终端启动第一个对等端：

```
$ python client.py urls2.txt files2 http://localhost:4243
```

在第二个终端，这次启动刚刚创建的 GUI 客户端：

```
$ python simple_guiclient.py urls1.txt files1 http://localhost:4242
```

如您所见，事情与第 22 章节几乎相同。区别在于这次，文件名是通过图形用户界面提供的，并且通过图形用户界面触发了`fetch`命令，如图 23-1 所示。

![](img/118156_4_En_23_Fig1_HTML.jpg)

一个 GUI 客户端窗口的截图。一个文本字段显示文本，test dot t x t。右侧有一个获取按钮。

图 23-1
简单的 GUI 客户端

这种实现是可行的，但它只完成了部分工作。它还应列出服务器文件目录中可用的文件。为此，必须扩展服务器（`Node`）本身。

## 第二种实现

第一个原型非常简单。它作为一个文件共享系统完成了任务，但并不太友好。如果用户能看到他们可用的文件（无论是程序启动时位于文件目录中，还是随后从另一个 `Node` 下载的），那就帮很大忙了。第二种实现将解决这个文件列表问题。您可以在列表 23-2 中找到完整的源代码。

要从 `Node` 获取列表，您必须添加一个方法。您可以像对 `fetch` 所做的那样用密码保护它，但使其公开可用可能很有用，并且它不表示任何真正的安全风险。扩展对象非常简单：您可以通过子类化来实现。您只需构造一个名为 `ListableNode` 的 `Node` 子类，它有一个额外的 `list` 方法，该方法使用 `os.listdir` 方法，该方法返回目录中所有文件的列表。

```python
class ListableNode(Node):
    def list(self):
        return listdir(self.dirname)
```

为了访问此服务器方法，客户端添加了 `update_list` 方法。

```python
def update_list(self):
    self.files.Set(self.server.list())
```

属性 `self.files` 指的是一个列表框，它已在 `create_widgets` 方法中添加。在创建列表框的地方调用 `update_list` 方法，并在每次调用 `fetch_handler` 时再次调用（因为调用 `fetch_handler` 可能会更改文件列表）。

```python
from xmlrpc.client import ServerProxy, Fault
from server import Node, UNHANDLED
from client import random_string
from threading import Thread
from time import sleep
from os import listdir
import sys
import tkinter as tk

HEAD_START = 0.1 # Seconds
SECRET_LENGTH = 100

class ListableNode(Node):
    def list(self):
        return listdir(self.dirname)

class Client(tk.Frame):
    def __init__(self, master, url, dirname, urlfile):
        super().__init__(master)
        self.node_setup(url, dirname, urlfile)
        self.pack()
        self.create_widgets()

    def node_setup(self, url, dirname, urlfile):
        self.secret = random_string(SECRET_LENGTH)
        n = ListableNode(url, dirname, self.secret)
        t = Thread(target=n._start, daemon=True)
        t.start()

        # Give the server a head start:
        sleep(HEAD_START)
        self.server = ServerProxy(url)
        for line in open(urlfile):
            line = line.strip()
            self.server.hello(line)

    def create_widgets(self):
        self.input = input = tk.Entry(self)
        input.pack(side='left')
        self.submit = submit = tk.Button(self)
        submit['text'] = "Fetch"
        submit['command'] = self.fetch_handler
        submit.pack()
        self.files = files = tk.Listbox()
        files.pack(side='bottom', expand=True, fill=tk.BOTH)
        self.update_list()

    def fetch_handler(self):
        query = self.input.get()
        try:
            self.server.fetch(query, self.secret)
            self.update_list()
        except Fault as f:
            if f.faultCode != UNHANDLED: raise
            print("Couldn't find the file", query)

    def update_list(self):
        self.files.delete(0, tk.END)
        self.files.insert(tk.END, self.server.list())

def main():
    urlfile, directory, url = sys.argv[1:]
    root = tk.Tk()
    root.title("File Sharing Client")
    client = Client(root, url, directory, urlfile)
    client.mainloop()

if __name__ == '__main__': main()
```

Listing 23-2
完成的 GUI 客户端 (`guiclient.py`)

在 Spyder 中，删除 `files1` 目录中的 `test.txt` 文件，并让其他对等端监听端口 4243（如果需要，可以重新启动它），就这样。现在您有一个具有 GUI 的对等文件共享程序，可以使用以下命令运行：

```
$ python guiclient.py urls1.txt files1 http://localhost:4242
```

新的 GUI 与之前非常相似，有一个新的文本字段显示 `files1` 目录的内容。一开始它是空的。在文本字段中写入 `test.txt` 并点击获取按钮。过了一会儿，文件将出现在 GUI 的底部，如图 23-2 所示。

![](img/118156_4_En_23_Fig2_HTML.jpg)

GUI 客户端窗口的截图。一个文本字段显示文本，test dot t x t。右侧有一个获取按钮。底部给出了带有测试文件的输出结果。

图 23-2
完成的 GUI 客户端

当然，有很多方法可以扩展程序。有关一些想法，请参阅下一节。除此之外，只需让你的想象力自由驰骋。

## 进一步探索

本章 22 中给出了一些扩展文件共享系统的想法。以下是一些更多想法：

*   让用户选择所需的文件，而不是输入其名称。
*   添加一个状态栏，显示诸如“下载中”或“找不到文件 foo.txt”之类的消息。
*   找出 `Node` 如何共享它们的“朋友”。例如，当一个 `Node` 被介绍给另一个 `Node` 时，它们可以互相介绍对方已知的 `Node`。此外，在 `Node` 关闭之前，它可能告诉所有当前邻居它所知道的 `Node`。
*   将已知 `Node`（URL）的列表添加到 GUI 中。使其能够添加新的 URL 并将它们保存到 URL 文件中。

### 接下来是什么？

您已经编写了一个完整的具有 GUI 的对等文件共享系统。虽然听起来很具挑战性，但实际上并不那么困难，对吧？现在，是时候面对更大的挑战了：编写您自己的街机游戏！