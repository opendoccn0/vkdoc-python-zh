# 7. PyQt 网络入门

我们通过一个网络之网以前所未有的方式连接在一起。网络是我们沟通交流、与家人朋友联系、开展业务、发送照片以及与素未谋面的人玩电子游戏的方式。它们让我们能够分享突发新闻，聆听来自世界各地的精彩故事。网络在我们的日常生活中已经变得如此普遍，以至于我们大多数人可能甚至经常注意不到它们。要构建这个庞大的相互交织的系统集合，我们需要快速的技术和一套规则来维护它们。

由于网络的存在，思想的传播变得更加迅速。互联网是人类创造的最大网络之一。您的项目、照片和视频可以被上传、分享，并被他人点赞。本书中编写的项目都可以通过某种方式与其他应用程序连接。即使您想创建并分享一个仅在他人计算机上本地运行的小型应用程序，您仍然需要一种方法让他人能够找到、下载并安装您的应用程序。

在本章中，我们将：

*   学习一些关于网络的基础知识。

*   了解 PyQt5 中用于网络的类。

*   使用 `QtNetwork` 模块和 `QWebEngineView` 类创建一个简单的网络浏览器，用于显示请求的 HTML 代码。

*   构建一个使用 Python `smtplib` 模块发送电子邮件的 PyQt GUI。

## 什么是网络？

**网络**是一组相互连接的计算机，用于共享资源、实现组内通信，并允许授权成员之间交换信息。构成网络的系统是硬件和软件的结合，它们协同工作，使所有拥有访问权限的人都能安全地通信和请求信息。网络涉及电话通话、短信、通过互联网流式传输视频等等。

为了使网络正常运行并保持安全，它必须依赖一组**协议**，这些规则决定了同一网络中不同节点之间如何共享数据。无论底层硬件如何，这些设备仍然需要能够协同工作。有许多协议，包括用于显示网页和在客户端与服务器之间交换信息的**超文本传输协议**（**HTTP**）。**传输控制协议/互联网协议**（**TCP/IP**）是另一种用于在 IP 网络上传输信息的有用互联网协议。这仅仅触及了网络的表面，但足以让我们开始本章的学习。

### PyQt 网络类

PyQt5 在其 `QtNetwork` 模块中提供了高级和低级的网络类。较低级别的类允许开发人员与 TCP/IP 客户端和服务器紧密协作。这些类包括用于处理 TCP（`QTcpSocket` 和 `QTcpServer`）和 UDP（`QUdpSocket`）的功能。TCP 比 UDP 更可靠，因此在客户端-服务器应用程序中最常用。`QTcpSocket` 类可用于执行标准网络协议。

在高级别上，诸如 `QNetworkAccessManager`、`QNetworkRequest` 和 `QNetworkReply` 之类的类非常适合处理 HTTP。这三个类协同工作，网络应用程序只有一个 `QNetworkAccessManager` 实例。`QNetworkRequest` 充当请求信息的容器，包括**头部**（包含有关其所携带数据的协议信息）和**主体**（包含实际数据）。`QNetworkAccessManager` 类保持网络请求的顺序，并使用信号和槽来跟踪请求的进度。发出请求后，`QNetworkReply` 将信息发送回管理类，并发送有关请求进度的更新。

请查看 [`https://doc.qt.io/qt-5/topics-network-connectivity.html`](https://doc.qt.io/qt-5/topics-network-connectivity.html) 以获取有关 Qt 网络类的更多信息。

## 示例 7.1：从网页请求 HTML

在本章的第一个程序中，我们将创建一个简单的应用程序，以展示使用不同 QtNetwork 类通过 HTTP 获取和发布数据的过程。**超文本标记语言**（**HTML**）是创建旨在在 Web 浏览器上显示的文档的语言。HTTP 有自己的一套请求数据的方法。有几种不同的方法，但通用的两种是 GET（用于从服务器收集信息或资源）和 POST（用于向服务器发送数据）。

如果您想在浏览器中查看网站的 HTML 代码，只需右键单击页面，然后从出现的上下文菜单中选择适当的选项。您将要构建的应用程序如图 7-1 所示。此示例显示网页的 HTML 代码，并在每次查看新网页时自动更新。

![../images/499411_1_En_7_Chapter/499411_1_En_7_Fig1_HTML.jpg](img/499411_1_En_7_Fig1_HTML.jpg)

图 7-1

用于显示网页并查看底层 HTML 代码的 GUI

在进入本节示例代码之前，我们需要安装一些额外的 Python 和 PyQt 模块。

### 安装 Beautiful Soup

我们将要安装的第一个包 Beautiful Soup 通常用于**网页抓取**，即从互联网收集有用数据（如图像、文本文件甚至视频）的过程。访问这些数据通常意味着解析网页的 HTML 代码，寻找我们需要下载的特定信息片段。在此示例中，我们不会进行网页抓取。相反，我们将使用 Beautiful Soup 来解析代码，使其更易于阅读。

要使用 PyPI wheel 获取 Beautiful Soup，请运行以下命令：

```
$ pip3 install beautifulsoup4
```

Debian 或 Linux 用户可能需要使用以下命令来安装该库：

```
$ sudo apt-get install python3-bs4
```

要检查一切是否正常工作，请打开 Python 3 并输入

```
>>> import bs4
```

Beautiful Soup 库已经支持 Python 使用的 HTML 解析器。如果您有兴趣了解支持哪些其他 HTML 解析器，请查看 `lxml` 或 `html5lib`。

Beautiful Soup 的文档可以在 [`www.crummy.com/software/BeautifulSoup/bs4/doc/`](http://www.crummy.com/software/BeautifulSoup/bs4/doc/) 找到。

### 安装 PyQtWebEngine

您可能还需要安装 **PyQtWebEngine** 模块，这是 Qt WebEngine 库的 Python 绑定集合。使用 PyQtWebEngine，您可以创建能够将 Web 浏览器嵌入图形界面的应用程序。当前版本的 Qt WebEngine 基于 Google 的 Chromium 软件构建。就我们的目的而言，我们只需要在基于 QtWidgets 的应用程序中显示一个网页以及构成该页面的 HTML。这听起来像是一项艰巨的任务，但实际上并非如此。

要开始安装 PyQtWebEngine，请打开计算机的 shell 界面并输入以下命令：

```
$ pip3 install pyqtwebengine
```

要测试安装是否成功，请打开 Python 3 shell 并尝试使用以下代码行导入该包：

```
>>> import PyQt5.QtWebEngine
```

仅此而已！您现在已准备好开始创建连接到互联网的应用程序。有关 PyQtWebEngine 模块的更多信息，请访问 [`https://riverbankcomputing.com/software/pyqtwebengine`](https://riverbankcomputing.com/software/pyqtwebengine)。

在清单 7-1 中，我们将探讨如何使用 HTTP 请求方法来检索和查看网页的 HTML 代码。

# request_html.py

# 导入必要的模块
import sys
from bs4 import BeautifulSoup
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QSplitter, QTextEdit, QToolBar, QHBoxLayout, QAction)
from PyQt5.QtNetwork import QNetworkAccessManager, QNetworkRequest, QNetworkReply
from PyQt5.QtWebEngineWidgets import QWebEngineView
from PyQt5.QtCore import Qt, QUrl, QSize
from PyQt5.QtGui import QFont, QIcon

class DisplayWebContent(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并显示其内容。"""
        self.showMaximized() # 窗口启动时最大化
        self.setMinimumSize(1000, 500)
        self.setWindowTitle('示例 7.1 - 请求 HTML')
        self.setupWindow()
        self.setupToolbar()
        self.show()

    def setupWindow(self):
        """设置主窗口中的控件。"""
        home_page_url = "https://www.google.com"
        # 创建 Web 浏览器视图实例
        self.web_view = QWebEngineView()
        self.web_view.setUrl(QUrl(home_page_url))
        self.web_view.urlChanged.connect(self.loadHTML)
        self.html_text_edit = QTextEdit()
        self.html_text_edit.setText("正在加载 HTML...")
        self.html_text_edit.setFont(QFont('Courier', 12))
        # 创建分割器容器并排列控件
        splitter = QSplitter()
        splitter.setOrientation(Qt.Vertical)
        splitter.addWidget(self.web_view)
        splitter.addWidget(self.html_text_edit)
        main_h_box = QHBoxLayout()
        main_h_box.addWidget(splitter)
        main_container = QWidget()
        main_container.setLayout(main_h_box)
        self.setCentralWidget(main_container)

    def setupToolbar(self):
        """创建用于浏览网页的工具栏。"""
        toolbar = QToolBar()
        toolbar.setIconSize(QSize(24, 24))
        toolbar.setMovable(False)
        self.addToolBar(toolbar)
        # 创建动作
        back_act = QAction(QIcon("icons/back.png"), "后退按钮", toolbar)
        back_act.triggered.connect(self.web_view.back)
        forward_act = QAction(QIcon("icons/forward.png"), "前进按钮", toolbar)
        forward_act.triggered.connect(self.web_view.forward)
        # 将动作添加到工具栏
        toolbar.addAction(back_act)
        toolbar.addAction(forward_act)

    def loadHTML(self):
        """发送 GET 请求以检索当前网页及其数据。"""
        # 获取当前页面的 URL
        url = self.web_view.url()
        request = QNetworkRequest(QUrl(url))
        # 创建 `QNetworkAccessManager` 来发送请求；发射 `finished()` 信号以连接到 `replyFinished()` 并显示页面的 HTML
        self.manager = QNetworkAccessManager()
        self.manager.finished.connect(self.replyFinished)
        self.manager.get(request)

    def replyFinished(self, reply):
        """获取回复数据。检查加载网页时是否发生任何错误。"""
        error = reply.error()
        if error == QNetworkReply.NoError:
            # 函数 `readAll()` 返回包含请求数据的字节数组
            data = reply.readAll()
            # 使用 `BeautifulSoup` 在显示前“美化”HTML
            soup = BeautifulSoup(data, features="html5lib")
            beautified_html = soup.prettify()
            self.html_text_edit.setPlainText(beautified_html)
        else:
            error = "[信息] 错误: {}".format(str(error))
            self.html_text_edit.setPlainText(error + "\n" + reply.errorString())

if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = DisplayWebContent()
    sys.exit(app.exec_())

清单 7-1
演示如何使用 PyQt 网络类执行 HTTP 请求的代码

最终的 GUI 显示网页和 HTML 代码，如图 7-1 所示。

### 解释

我们像往常一样，从导入应用程序所需的模块开始。我们将从 `bs4` 导入 `BeautifulSoup`。从 `QtWidgets` 中，`QSplitter` 将用作 `QWebEngineView`（用于查看网页并与之交互的控件）和 `QTextEdit` 控件的容器。应用程序的 `QToolBar` 将包含两个按钮，用于在之前查看过的网页之间切换。

从 `QtNetwork` 中，网络操作将由 `QNetworkAccessManager`、`QNetworkRequest` 和 `QNetworkReply` 执行。

让我们首先看看 `setupWindow()` 中主窗口是如何布局的。当应用程序首次打开时，用户将被引导至 Google。下一步是创建 `QWebEngineView` 实例并将其 URL 设置为 `home_page_url`。每当我们访问一个新网站时，都会发射 `urlChanged()` 信号。这会调用 `loadHTML()`。我们稍后会讨论这个函数。

我们从每个网站请求查看的 HTML 会显示在 `html_text_edit` 中。`web_view` 和 `html_text_edit` 都包含在一个 `QSplitter` 控件中。

#### 设置工具栏

示例中的 `toolbar` 非常简单。它包含两个按钮，`back_act` 和 `forward_act`，用于像普通 Web 浏览器一样浏览网页。其他工具，如导航栏，留给读者自行实现。`QWebEngineView` 已经内置了用于浏览互联网的函数。清单 7-1 中的以下代码说明了如何实现用于返回之前查看过的网页的按钮：

```python
back_act = QAction(QIcon("icons/back.png"), "后退按钮", toolbar)
back_act.triggered.connect(self.web_view.back)
```

用于前进的按钮以类似的方式设置。

#### 发送 GET 请求

虽然此示例仅演示了如何执行 GET 请求，但 `QNetworkAccessManager` 类也允许您执行其他 HTTP 操作。GET 请求对于接收数据且不影响网页内容非常有用。

当用户查看一个新网站时，使用清单 7-1 中的以下代码检索新的 `url`：

```python
url = self.web_view.url()
```

此`url`被传递给`QNetworkRequest`。接下来是创建应用程序的`QNetworkAccessManager`实例，以管理请求中数据的发送和检索。由于`QNetworkAccessManager`是异步工作的，我们应该在`get()`方法之后立即调用`readAll()`。`readAll()`函数用于读取数据并以字节数组的形式返回；`get()`发布`request`并返回一个用于读取的`reply`。但是，此时请求尚未发出。因此，我们需要将`manager`连接到`finished()`信号，并在连接到该信号的槽`replyFinished()`中执行读取操作。可以使用清单 7-1 中的以下代码完成简单的网络下载：

```
manager = QNetworkAccessManager()
manager.finished.connect(self.replyFinished)
manager.get(QNetworkRequest(QUrl("https://www.google.com")))
```

下一步是使用 Beautiful Soup 使返回的`data`（HTML 代码）对人类可读。然后`html_text_edit`将更新并显示返回的代码。

## 项目 7.1：电子邮件发送器 GUI

Python 已经内置了许多类，可以轻松地开始连接服务器、发送电子邮件以及使用不同的网络协议。在此项目中，您将看到如何创建图 7-2 所示的 PyQt 应用程序，并了解如何使用 Python 模块`smtplib`通过 SMTP（简单邮件传输协议）发送电子邮件。

![../images/499411_1_En_7_Chapter/499411_1_En_7_Fig2_HTML.jpg](img/499411_1_En_7_Fig2_HTML.jpg)

图 7-2

电子邮件发送器 GUI。`QTextEdit`控件可用于创建和显示富文本

让我们首先看看为了创建发送电子邮件的应用程序，我们需要使用的网络协议。

### 什么是简单邮件传输协议 (SMTP)？

存在不同种类的通信协议，它们为网络中节点之间可以传输何种数据设定了规则。**简单邮件传输协议**（**SMTP**）用于在用户之间发送电子邮件。想要发送电子邮件的客户端会打开到 SMTP 服务器的 TCP 连接，该服务器的主要目的是在服务器上发送、接收或中继用户之间的邮件。

### 设置 Gmail 安全设置

由于本项目使用 Gmail，我们需要配置 Google 的安全设置。否则，你会收到错误提示，邮件将无法发送。登录你的 Gmail 账户，点击页面顶部用户图标所在位置，然后选择“管理你的 Google 账户”。在下一页中，找到“安全性”（在撰写本文时，它位于窗口左侧）。此链接也可直接带你进入安全页面：[`https://myaccount.google.com/security`](https://myaccount.google.com/security)。

现在，有两种方法可以使用 Python 发送电子邮件。第一种是开启“允许不够安全的应用”的访问权限。虽然不推荐这样做，但对于像本示例这样的简短应用来说，应该没问题。只需在完成后再次关闭该访问权限即可。

第二种方法是启用两步验证。这需要几分钟时间，完成后你会获得一个 16 位字符的密码。在运行清单 7-2 中的程序时，当出现图 7-4 所示的对话框后，请使用你收到的安全密码进行验证，而不是使用你的常规密码。这样既能发送邮件，又能保证你的电子邮件账户安全。

## 电子邮件发送器 GUI 解决方案

本示例将演示如何使用 Python 的`smtplib`模块连接 SMTP 服务器并发送电子邮件。为了创建安全连接，我们将使用**安全套接层**（**SSL**）在客户端和服务器之间建立加密链路。

清单 7-2 中创建的 GUI 也相对简单，由几个用于输入发件人、收件人电子邮件地址和主题行的 QLineEdit 控件、一个用于编写邮件正文的 QTextEdit 控件以及一个用于发送邮件的 QPushButton 按钮组成。点击“发送”后，系统会提示用户输入其 Gmail 账户密码。如果邮件发送成功，窗口底部的状态栏中会显示一条消息。否则，将显示一条错误消息。

此应用程序中的`smtplib`库也已配置为始终发送富文本。

提示

当你发送大邮件或网络连接不佳时，可能会注意到 GUI 会冻结片刻，直到请求完成。缓解此问题的一种方法是使用 PyQt 的低级网络线程类，而不是`smtplib`。

# 导入必要的模块
import sys, smtplib
from email.message import EmailMessage
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QLabel, QPushButton, QLineEdit, QTextEdit, QDialog, QMessageBox, QDialogButtonBox, QStatusBar, QGridLayout, QHBoxLayout, QVBoxLayout)
from PyQt5.QtGui import QFont
from PyQt5.QtCore import Qt

class `PasswordDialog`(`QDialog`):
    def `__init__`(self, parent):
        super().__init__()
        # [信息] 此行仅检查发件人和收件人输入框是否为空。你还可以进行其他检查，例如是否存在 @ 符号，或者电子邮件扩展名是否有效。
        if parent.sender_address.text() != "" and parent.recipient_address.text() != "":
            self.setWindowTitle("提交 Gmail 密码")
            self.setFixedSize(300, 100)
            self.setModal(True)
            enter_password_label = QLabel("输入密码：")
            self.enter_password_line = QLineEdit()
            self.enter_password_line.setEchoMode(`QLineEdit.Password`)
            # 为输入密码的控件和 `QDialogButtonBox` 创建嵌套布局
            password_h_box = QHBoxLayout()
            password_h_box.addWidget(enter_password_label)
            password_h_box.addWidget(self.enter_password_line)
            buttons = `QDialogButtonBox.Ok` | `QDialogButtonBox.Cancel`
            button_box = `QDialogButtonBox`(buttons)
            button_box.accepted.connect(self.accept)
            button_box.rejected.connect(self.reject)
            dialog_v_box = QVBoxLayout()
            dialog_v_box.addLayout(password_h_box)
            dialog_v_box.addWidget(button_box)
            self.setLayout(dialog_v_box)
        else:
            QMessageBox.information(self, "信息缺失",
                "发件人或收件人信息为空。", QMessageBox.Ok)

class `EmailGUI`(`QMainWindow`):
    def `__init__`(self):
        super().__init__()
        self.initializeUI()

    def `initializeUI`(self):
        """初始化窗口并显示其内容。"""
        self.setMinimumSize(800, 500)
        self.setWindowTitle('7.2 - 电子邮件 GUI')
        self.setupWindow()
        self.show()

    def `setupWindow`(self):
        """设置用于输入邮件标题和正文的控件。"""
        window_label = QLabel("发送一封简单的电子邮件")
        window_label.setFont(QFont("Courier", 24))
        window_label.setAlignment(Qt.AlignCenter)
        sender_label = QLabel("发件人：")
        self.sender_address = QLineEdit()
        self.sender_address.setPlaceholderText("your_email@gmail.com")
        recipient_label = QLabel("收件人：")
        self.recipient_address = QLineEdit()
        self.recipient_address.setPlaceholderText("friend@email.com")
        subject_label = QLabel("主题：")
        self.subject_line = QLineEdit()
        # 发件人、收件人和主题控件的布局
        header_grid = QGridLayout()
        header_grid.addWidget(sender_label, 0, 0)
        header_grid.addWidget(self.sender_address, 0, 1)
        header_grid.addWidget(recipient_label, 1, 0)
        header_grid.addWidget(self.recipient_address, 1, 1)
        header_grid.addWidget(subject_label, 2, 0)
        header_grid.addWidget(self.subject_line, 2, 1)
        self.email_body = QTextEdit() # 用于创建邮件内容的输入控件
        send_button = QPushButton("发送")
        send_button.clicked.connect(self.inputPassword)
        bottom_h_box = QHBoxLayout()
        bottom_h_box.addWidget(QWidget(), 1)
        bottom_h_box.addWidget(send_button)
        # 所有控件和布局的嵌套布局
        main_v_box = QVBoxLayout()
        main_v_box.addWidget(window_label)
        main_v_box.addSpacing(10)
        main_v_box.addLayout(header_grid)
        main_v_box.addWidget(self.email_body)
        main_v_box.addLayout(bottom_h_box)
        container = QWidget()
        container.setLayout(main_v_box)
        self.setCentralWidget(container)
        self.status_bar = QStatusBar(self)
        self.setStatusBar(self.status_bar) # 创建状态栏

    def `inputPassword`(self):
        """创建 `PasswordDialog` 类的实例并输入 Gmail 账户密码。"""
        self.password_dialog = `PasswordDialog`(self)
        if self.password_dialog.exec_() and self.password_dialog.enter_password_line.text() != "":
            self.password_dialog.close()
            self.sendEmail()
        else:
            pass

    def `sendEmail`(self):
        """编写邮件标题和内容。使用 `smtplib` 登录你的 Gmail 账户并发送电子邮件。成功或错误将相应地显示在状态栏中。"""
        # 定义邮件的标题和内容
        message = EmailMessage()
        message['Subject'] = self.subject_line.text()
        message['From'] = self.sender_address.text()
        message['To'] = self.recipient_address.text()
        # 将 `QTextEdit` 中的文本转换为 HTML
        message.add_alternative(self.email_body.toHtml(), subtype="html")
        with smtplib.SMTP_SSL("smtp.gmail.com", 465) as smtp:
            try:
                # 使用你的 Gmail 用户名和密码登录
                smtp.login(self.sender_address.text(), self.password_dialog.enter_password_line.text())
                smtp.send_message(message)
                # 在状态栏中显示反馈并清除输入控件
                self.status_bar.showMessage("你的邮件已发送！", 5000)
                self.subject_line.clear()
                self.recipient_address.clear()
                self.email_body.clear()
            except smtplib.SMTPResponseException as error:
                error_message = "邮件发送失败：{}, {}".format(error.smtp_code, error.smtp_error)
                self.status_bar.showMessage(error_message, 20000) # 显示错误信息 20 秒

if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = EmailGUI()
    sys.exit(app.exec_())

清单 7-2
电子邮件发送器应用程序的代码

用于发送电子邮件的 GUI 如图 7-2 所示。

### 说明

在本例中，我们无需从 `QtNetwork` 导入任何类，因为我们将使用 `smtplib` 来连接服务器并发送邮件。为了创建用户编写邮件所需的头部和结构，我们导入了 `email` 模块。`email` 不仅可以用于处理邮件内容，还能管理我们通过邮件发送的数据类型，无论是纯文本、富文本、PDF、图片，甚至是视频。`email.message` 是用于创建邮件的主要类。

主窗口在 `EmailGUI` 类中创建。在 `setupWindow()` 方法中，行编辑框和其他小部件被实例化并排列在 GUI 中。最值得注意的部分是该函数底部创建的 `QStatusBar` 对象。这也是 `EmailGUI` 继承自 `QMainWindow` 的原因。主窗口如图 7-3 所示。

![../images/499411_1_En_7_Chapter/499411_1_En_7_Fig3_HTML.jpg](img/499411_1_En_7_Fig3_HTML.jpg)

图 7-3

带有占位文本的邮件发送者主窗口。虽然用户只能使用其 Gmail 账户发送邮件，但收件人不受此限制

一旦用户填写了发件人和收件人邮箱地址字段以及其他输入区域，他们可以点击 `send_button`。这会发射一个信号，调用 `inputPassword()`。如图 7-4 所示的对话框将出现，要求用户输入其 Gmail 密码。`QDialog` 被子类化，以便用户可以接受密码、关闭对话框并同时调用 `sendEmail()` 函数。

![../images/499411_1_En_7_Chapter/499411_1_En_7_Fig4_HTML.jpg](img/499411_1_En_7_Fig4_HTML.jpg)

图 7-4

输入 Gmail 密码的对话框

#### 使用 smtplib 模块

我们首先设置邮件的头部和正文，并从主窗口的小部件中收集信息。创建邮件主题、发件人（`'From'`）和收件人（`'To'`）的过程如下列代码清单 7-2 所示：

```python
# 定义邮件的头部和内容
message = EmailMessage()
message['Subject'] = self.subject_line.text()
message['From'] = self.sender_address.text()
message['To'] = self.recipient_address.text()
```

准备好邮件头部后，接下来是正文。在本例中，我们始终使用 `toHtml()` 来格式化 `email_body` 的文本。你可以更改此部分，仅发送纯文本或其他数据类型。使用 HTML 是为了让用户能够为文本添加颜色或样式。`add_alternative()` 函数可用于将一种或多种数据类型组合到单个正文中：

```python
# 将 QTextEdit 中的文本转换为 HTML
message.add_alternative(self.email_body.toHtml(), subtype="html")
```

最后要做的是使用安全加密的连接连接到 SMTP 服务器。这通过 `SMTP_SSL()` 完成。请查看以下来自代码清单 7-2 的代码：

```python
with smtplib.SMTP_SSL("smtp.gmail.com", 465) as smtp:
    try:
        # 使用你的 Gmail 用户名和密码登录
        smtp.login(self.sender_address.text(), self.password_dialog.enter_password_line.text())
        smtp.send_message(message)
```

SMTP 服务器的域名是邮件提供商域名的名称。在本例中，它是 `smtp.gmail.com`。你可以使用不同的域名连接到其他服务器。由于我们使用 SSL，因此需要使用的端口是 `465`。否则，使用常规连接时，我们可以使用 587。

建立加密连接后，我们可以使用 `sender_address.text()` 中的用户名和 `password_dialog.enter_password_line.text()` 中的密码登录到我们的 Gmail 账户。如果传输成功，`QStatusBar` 中会显示一条消息，如图 7-5 所示。

![../images/499411_1_En_7_Chapter/499411_1_En_7_Fig5_HTML.jpg](img/499411_1_En_7_Fig5_HTML.jpg)

图 7-5

状态栏将显示文本，告知用户邮件发送成功，或者如果出现问题则显示错误

一封新邮件将出现在收件人的 Gmail 收件箱中，如图 7-6 所示。

![../images/499411_1_En_7_Chapter/499411_1_En_7_Fig6_HTML.jpg](img/499411_1_En_7_Fig6_HTML.jpg)

图 7-6

Gmail 收件箱中的一封新邮件

邮件内容将显示富文本。示例如图 7-7 所示。

![../images/499411_1_En_7_Chapter/499411_1_En_7_Fig7_HTML.jpg](img/499411_1_En_7_Fig7_HTML.jpg)

图 7-7

邮件内容。等不及要去度假了

## 总结

沟通、协作以及我们的生活方式都依赖于网络。互联网改变了人类看待自身的方式，创建了全球性的社区，这些社区不再受制于时间或地点。协议有助于共享信息并维护这些网络的安全性。

在本章中，我们了解了如何使用 `QtNetwork` 类构建一个连接到服务器并请求网页 HTML 内容的 Web 浏览器。电子邮件仍然是我们生活中必不可少的一部分。我们还使用 PyQt 小部件和 `smtplib` 模块构建了一个 GUI 应用程序，创建了一个可用的电子邮件应用程序。

在第 8 章中，我们将探讨如何利用人工智能和机器学习算法构建一个聊天机器人。