# 3. 为界面添加更多功能

在第二章中，我们探讨了如何开始使用 PyQt，设置主窗口，并学习了如何创建和排列多个 `QLabel` 小部件以创建一个简单的应用程序。然而，我们所做的一切都没有太多的交互性。如果用户界面只能让人瞪眼，那还有什么用呢？

幸运的是，本章将带你走上创建更交互性和响应性界面的道路。我们将探讨一些新的基本小部件，这些小部件将帮助我们构建下一个项目，一个功能性的登录 GUI。为了使内容更清晰，更容易跟随，登录 GUI 将分为两部分，实际的登录界面和一个新的用户注册窗口。

在我们开始之前，让我们看看本章将涵盖的新小部件和有用概念。

1. 了解新的小部件和类，包括

    1. `QPushButton` – 给我们的计算机下达简单命令的最常见小部件之一

    2. `QLineEdit` – 为用户提供输入信息的字段

    3. `QCheckBox` – 可以作为二进制开关

    4. `QMessageBox` – 用于显示警报或信息对话框

2. 了解 PyQt 中的 `Signals` 和 `Slots` 事件处理。

3. 在创建 UI 时，了解窗口和对话框之间的区别。

## 项目 3.1 – 登录 GUI

虽然登录 GUI 或登录屏幕可能看起来并不复杂，但它可能是你日常交互中最常见的界面之一。登录你的电脑、在线银行账户、电子邮件或社交媒体账户、登录你的手机，或注册新的应用程序，登录 GUI 无处不在。

登录 GUI 可能看起来是一个非常简单的用户界面。然而，由于许多原因，它实际上非常复杂。首先，它作为允许我们访问我们自己的个人数据的界面。你希望创建一个 GUI，其小部件有清晰的标签，区分登录和注册新账户的地方，并帮助用户更好地导航通过潜在的错误，例如如果大小写锁定键开启或用户名不正确。其次，登录 GUI 的外观和我们登录设备的方法在过去的几年中发生了巨大变化，允许用户使用 Touch ID 或他们的社交媒体账户登录。这意味着没有一种设计可以适用于每个平台。

对于这个项目，我们将专注于创建一个简单的登录 UI，它

*   允许用户输入他们的用户名和密码，并调用一个函数来检查他们的信息是否与存储在文本文件中的信息匹配

*   根据登录是否成功、是否发生错误或我们只是想关闭窗口来显示适当的消息

*   通过点击复选框显示或隐藏密码

*   允许用户通过点击“注册”按钮创建新账户，该按钮将打开一个新窗口

注意

本章有两个项目，即“登录 GUI”和“创建新用户 GUI”。它们实际上是整个项目，但被分成两部分，以便更容易跟随，或者对于那些只需要项目的一部分而不是另一部分的人来说。

在跟随本章内容后，你将能够制作出如图 3-1 所示的登录 GUI。

![../images/490796_1_En_3_Chapter/490796_1_En_3_Fig1_HTML.jpg](img/490796_1_En_3_Fig1_HTML.jpg)

图 3-1

简单的登录 GUI

### 设计登录 GUI

虽然登录 GUI 的外观和布局可能在平台之间有所不同，但它们通常有一些关键组件是通用的，例如

*   用户名和密码输入字段

*   可能记住用户的登录信息或显示密码的复选框

*   用户可以点击以登录或甚至注册新账户的按钮

对于这个项目，我们将专注于尝试实现这些功能中的大多数。（在许多登录 GUI 中常见的“记住我”复选框超出了本章的范围，因为它涉及使用 cookie 或与 PyQt 的 `QSettings` 类一起工作。）

我们的登录 GUI 布局如图 3-2 所示。对于这个项目，我们需要创建几个 `QLabel` 来帮助用户理解这个应用程序的目的，并为用户名和密码输入字段提供标题。

![../images/490796_1_En_3_Chapter/490796_1_En_3_Fig2_HTML.jpg](img/490796_1_En_3_Fig2_HTML.jpg)

图 3-2

登录 GUI 的布局

对于用户将输入信息的地方，我们创建了两个单独的 `QLineEdit` 小部件。在密码行编辑小部件下方有一个复选框，用户可以勾选以查看或隐藏他们输入的密码。

有两个 `QPushButton`，一个用户可以点击以登录，另一个可以注册新账户。当用户点击登录按钮时，我们将创建一个函数来检查用户是否存在。如果用户信息正确，我们将显示一个 `QMessageBox`，告诉用户登录成功。否则，将显示另一个 `QMessageBox` 来提醒用户出现错误。

如果用户的信息不存在，他们可以点击注册按钮，将出现一个新窗口，他们可以在其中输入他们的信息。这部分将在“项目 3.2 – 创建新用户 GUI”部分中介绍。

最后，我们将学习如何更改用户关闭窗口时的事件处理程序。而不是仅仅关闭应用程序，我们将首先显示一个对话框，以确认用户是否真的想要退出。

### `QPushButton` 小部件

首先，让我们看看一个基础的小部件，你可能在创建的几乎每个 GUI 中都会用到，那就是 `QPushButton`。`QPushButton` 可以用来命令计算机执行某种操作或回答问题。当你点击 `QPushButton` 小部件时，它会发送一个信号，该信号可以连接到一个函数。你可能会遇到的常见按钮包括 OK、Next、Cancel、Close、Yes 和 No。

按钮通常显示为文本标签或图标，用于描述其动作或目的。可以创建多种不同类型的按钮，包括 `QToolButtons` 和 `QRadioButtons`，它们具有不同的用途。

在我们的第一个例子中，我们将看看如何设置一个 `QPushButton`，当点击时，将调用一个关闭应用程序的函数（列表 3-1）。

```python
# button.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import QApplication, QWidget, QLabel, QPushButton

class ButtonWindow(QWidget):
    def __init__(self):
        super().__init__()  # 创建 QWidget 的默认构造函数
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将内容显示到屏幕上。
        """
        self.setGeometry(100, 100, 200, 150)
        self.setWindowTitle('QPushButton 小部件')
        self.displayButton()  # 调用我们的 displayButton 函数
        self.show()

    def displayButton(self):
        '''
        设置按钮小部件。
        '''
        name_label = QLabel(self)
        name_label.setText("不要按按钮。")
        name_label.move(60, 30)  # 安排标签

        button = QPushButton('按我', self)
        button.clicked.connect(self.buttonClicked)
        button.move(80, 70)  # 安排按钮

    def buttonClicked(self):
        '''
        当按钮被点击时，向终端打印消息，并关闭窗口。
        '''
        print("窗口已被关闭。")
        self.close()

# 运行程序
if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = ButtonWindow()
    sys.exit(app.exec_())
```

列表 3-1

将 `QPushButton` 小部件添加到应用程序的代码

完成时，你的窗口应该看起来类似于图 3-3。

![../images/490796_1_En_3_Chapter/490796_1_En_3_Fig3_HTML.jpg](img/490796_1_En_3_Fig3_HTML.jpg)

图 3-3

`QPushButton` 小部件的示例

#### 说明

我们首先导入 `sys` 和必要的 PyQt 类，包括 `QApplication` 和 `QWidget`，用于创建应用程序对象和窗口。对于这个程序，我们还将导入 `QLabel` 和 `QPushButton` 小部件，它们也是 `QtWidgets` 模块的一部分。

接下来，让我们创建自己的`ButtonWindow`类，它继承自`QWidget`。在这里，我们将初始化窗口和 GUI 所需的控件。`ButtonWindow`类有两个函数，`displayButton`和`buttonClicked`。在`displayButton`函数中，我们创建一个标签并使用`setText()`设置其文本。如果你查看创建`button`的代码部分，我们使用`QPushButton`的参数设置了按钮上的文本。我们也可以如下设置文本：

```
button.setText("不要按按钮。")
```

当你用鼠标点击`QPushButton`时，它会发出`clicked()`信号。在我们创建按钮后，使用

```
button.clicked.connect(self.buttonClicked)
```

将信号连接到按钮要执行的操作，在这种情况下是`self.buttonClicked`。`QPushButton`小部件也可以设置为通过空格键或使用键盘快捷键激活。`buttonClicked`函数调用`self.close()`来关闭应用程序。

注意

在先前的例子中，信号`clicked()`被连接到我们的函数。`QPushButton`还可以发出其他类型的信号，包括当按钮按下时发出的`pressed()`，当按钮释放时发出的`released()`，或者可以像二进制开关一样使用的`toggled()`。

### 事件、信号和槽

在我们继续之前，你应该了解在 PyQt 中构建 GUI 应用程序时的一个重要概念。GUI 是**事件驱动的**，这意味着它们会对用户创建的事件做出响应，这些事件来自键盘或鼠标，或者由系统引起的事件，例如计时器或连接到蓝牙。无论它们是如何产生的，应用程序都需要监听这些事件并以某种方式对它们做出响应，这被称为**事件处理**。例如，当调用`exec_()`时，应用程序开始监听事件，直到它被关闭。

在 PyQt 中，事件处理是通过信号和槽来完成的。**信号**是在小部件状态改变时发生的事件，例如当按钮被点击或复选框被切换开或关时。然后需要以某种方式处理这些信号。**槽**是响应信号而执行的方法。槽是连接到事件并执行信号发生时的 Python 函数或内置 PyQt 函数。

看看以下来自先前 `QPushButton` 程序的代码：

```
button.clicked.connect(self.buttonClicked)
```

当我们按下按钮时，会发出`clicked()`信号。为了使用该信号，我们必须`connect()`到某个可调用的函数，在这种情况下是`buttonClicked()`，它是槽。

简单来说，小部件发出信号，我们通过槽收集和使用它们来使应用程序执行某些操作。

许多小部件都有预定义的信号和槽，这意味着你只需调用它们，就可以获得你想要的应用程序的行为。

信号和槽以及如何创建自定义信号的主题将在第 6 章中更详细地介绍，并附有示例。

### `QLineEdit` 控件

接下来我们要探讨的控件是 `QLineEdit` 控件。对于我们的登录图形用户界面，我们需要创建用户可以输入用户名和密码文本的单行区域。`QLineEdit` 还支持常规的文本编辑功能，例如剪切、复制和粘贴，以及重做或撤销，如果您需要将这些功能添加到您的程序中。

`QLineEdit` 控件还具有许多方法，可以为您的高级图形用户界面添加更多功能，例如在输入时隐藏文本，使用占位文本，甚至设置可以输入的文本长度的限制。

在列表 3-2 中，我们将探讨如何设置 `QLineEdit` 控件，使用 `text()` 函数检索文本，以及如何清除用户输入的文本。

注意

如果您需要多行输入文本，请使用 `QTextEdit`。

```python
# lineedit.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QWidget,
QLabel, QLineEdit, QPushButton)
from PyQt5.QtCore import Qt
class EntryWindow(QWidget): # 继承 QWidget
def __init__(self): # 构造函数
super().__init__() # 初始化器，调用 QWidget 的构造函数
self.initializeUI() # 调用用于设置窗口的函数
def initializeUI(self):
"""
初始化窗口并将内容显示到屏幕上
"""
self.setGeometry(100, 100, 400, 200)
self.setWindowTitle('QLineEdit Widget')
self.displayWidgets()
self.show()
def displayWidgets(self):
'''
设置 QLineEdit 和其他控件。
'''
# 创建名称标签和行编辑控件
QLabel("请在下方输入您的姓名。", self).move(100, 10)
name_label = QLabel("姓名：", self)
name_label.move(70, 50)
self.name_entry = QLineEdit(self)
self.name_entry.setAlignment(Qt.AlignLeft) # 默认对齐方式为 AlignLeft
self.name_entry.move(130, 50)
self.name_entry.resize(200, 20) # 更改输入字段的大小
self.clear_button = QPushButton('清除', self)
self.clear_button.clicked.connect(self.clearEntries)
self.clear_button.move(160, 110)
def clearEntries(self):
'''
如果按钮被按下，则清除行编辑输入字段。
'''
sender = self.sender()
if sender.text() == '清除':
self.name_entry.clear()
# 运行程序
if __name__ == '__main__':
app = QApplication(sys.argv)
window = EntryWindow()
sys.exit(app.exec_())
```

列表 3-2
将 `QLineEdit` 控件添加到应用程序的代码

查看图 3-4 以了解您的 GUI 应该看起来像什么。

![../images/490796_1_En_3_Chapter/490796_1_En_3_Fig4_HTML.jpg](img/490796_1_En_3_Fig4_HTML.jpg)

图 3-4

如何使用 `QLineEdit` 和 `QPushButton` 控件的示例

#### 说明

用户可以将他们的姓名输入到 `QLineEdit` 控件中，然后点击“清除” `QPushButton` 来清除他们的文本。其他功能可能包括在按钮点击时清除多个控件的状态，或者检查输入的文本是否符合您在应用程序中需要的指南。

我们首先导入必要的控件，这次确保包含 `QLineEdit` 控件，它是 `QtWidgets` 模块的一个成员。我们还从 `QtCore` 模块导入 `Qt`。`Qt` 包含创建 GUI 的各种杂项方法。在 `EntryWindow` 类中初始化我们的窗口后，调用 `displayWidgets()` 函数来设置标签、行编辑和按钮控件。当文本输入到 `name_entry` 控件中时，默认情况下，文本从左侧开始，垂直居中。

```
self.name_entry.setAlignment(Qt.AlignLeft)
```

如果您想更改此设置，可以将 `SetAlignment` 中的标志从 `Qt.AlignLeft` 更改为 `Qt.AlignRight` 或 `Qt.AlignHCenter`。

当 `clear_button` 被点击时，它发出一个连接到 `clearEntries()` 函数的信号。为了确定您的应用程序中信号的来源，您还可以使用 `sender()` 方法。在这里，信号是在按钮被点击时从我们的按钮发出的，如果 `sender` 上的文本是 '`清除`'，则 `name_entry` 控件会对信号做出反应并清除其当前文本。

### `QCheckBox` 控件

`QCheckBox` 控件是一个可选按钮，通常有两个状态，开或关。由于复选框通常只有两个状态，因此它们非常适合表示您的 GUI 中的功能，这些功能可以是启用或禁用，或者用于从调查中选择一系列选项。

`QCheckBox` 还可以用于更动态的应用程序。例如，您可以使用复选框在启用时更改窗口标题或标签的文本。

列表 3-3 展示了如何设置类似于调查的窗口。用户可以选中所有适用的复选框，并且每次用户点击一个框时，我们都会调用一个函数来展示如何确定控件的当前状态。

注意

`QCheckBox` 中的复选框不是互斥的，这意味着您可以选择多个复选框。要使它们互斥，请将复选框添加到 `QButtonGroup` 对象中。

# checkboxes.py

# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QCheckBox, QLabel)
from PyQt5.QtCore import Qt

class CheckBoxWindow(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将内容显示到屏幕上。
        """
        self.setGeometry(100, 100, 250, 250)
        self.setWindowTitle('QCheckBox Widget')
        self.displayCheckBoxes()
        self.show()

    def displayCheckBoxes(self):
        '''
        设置复选框和其他控件。
        '''
        header_label = QLabel(self)
        header_label.setText("您能工作哪些班次？（请选择所有适用的选项）")
        header_label.setWordWrap(True)
        header_label.move(10, 10)
        header_label.resize(230, 60)

        # 设置复选框
        morning_cb = QCheckBox("上午 [8 AM-2 PM]", self) # 文本，父级
        morning_cb.move(20, 80)
        #morning_cb.toggle() # 如果您想以示例的形式显示已选中的框，请取消注释
        morning_cb.stateChanged.connect(self.printToTerminal)

        after_cb = QCheckBox("下午 [1 PM-8 PM]", self) # 文本，父级
        after_cb.move(20, 100)
        after_cb.stateChanged.connect(self.printToTerminal)

        night_cb = QCheckBox("晚上 [7 PM-3 AM]", self) # 文本，父级
        night_cb.move(20, 120)
        night_cb.stateChanged.connect(self.printToTerminal)

    def printToTerminal(self, state): # 传递复选框的状态
        '''
        简单的函数，展示如何确定复选框的状态。
        通过确定哪个控件正在发送信号来打印复选框的文本标签。
        '''
        sender = self.sender()
        if state == Qt.Checked:
            print("{} 已选中。".format(sender.text()))
        else:
            print("{} 已取消选中。".format(sender.text()))

# 运行程序
if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = CheckBoxWindow()
    sys.exit(app.exec_())

列表 3-3
将 `QCheckBox` 控件添加到应用程序的代码

图 3-5 展示了我们的应用程序，允许用户选择多个复选框。

![../images/490796_1_En_3_Chapter/490796_1_En_3_Fig5_HTML.jpg](img/490796_1_En_3_Fig5_HTML.jpg)

图 3-5

`QCheckBox` 控件的示例

#### 说明

本应用的大部分内容与之前类似，因此让我们直接进入`CheckBoxWindow`类中的`displayCheckBoxes()`方法。

创建了一个`QLabel`小部件，以便查看窗口的人可以理解 GUI 的目的。然后创建了三个复选框，每个复选框的变量名都代表了小部件的功能。由于小部件是以类似的方式创建的，我们只需查看第一个，即`morning_cb`。

```
morning_cb = QCheckBox("Morning [8 AM-2 PM]", self)
morning_cb.move(20, 80) # 在窗口中排列小部件
#morning_cb.toggle() # 如果您想使框在程序启动时处于选中状态，请取消注释此处代码，此处仅作为示例。
morning_cb.stateChanged.connect(self.printToTerminal)
```

复选框是通过调用`QCheckBox`类创建的，然后将其参数设置为将出现在实际复选框及其父窗口旁边的文本。可以使用`toggle()`方法切换复选框，取消注释代码将使小部件在程序启动时处于启用状态。当复选框的状态发生变化时，而不是像 `QPushButton` 一样使用`clicked()`，我们可以使用`stateChanged()`来发送信号，然后`connect`到我们的函数`printToTerminal()`。

`printToTerminal()`函数将`state`作为参数，即复选框的状态。如果复选框被选中，我们可以通过使用`isChecked()`方法来找出。如果按钮的`state`是`isChecked()`，则使用`sender()`方法来找出哪个按钮正在发送信号，并将它的`text`值打印到终端窗口。终端输出的示例可以在图 3-6 中看到。

![../images/490796_1_En_3_Chapter/490796_1_En_3_Fig6_HTML.jpg](img/490796_1_En_3_Fig6_HTML.jpg)

图 3-6

从 `QCheckBox` 示例程序到终端的输出

### QMessageBox 对话框

当用户即将关闭应用程序、保存他们的工作或发生错误时，通常会弹出一个对话框并显示某种关键信息。然后用户可以与该对话框交互，通常是通过点击按钮来响应提示。

`QMessageBox`对话框不仅可以用来提醒用户某种情况，还可以让他们决定如何处理问题。例如，如果您刚刚修改的文档关闭，您可能会看到一个对话框询问您是否保存、不保存或取消。

PyQt 中有四种预定义的 `QMessageBox` 小部件类型。有关更多详细信息，请参阅表 3-1。

表 3-1

PyQt 中的四种 `QMessageBox` 小部件类型。图片来自[`www.riverbankcomputing.com`](http://www.riverbankcomputing.com)

| `QMessageBox` 图标 | 类型 | 详情 |
| --- | --- | --- |
| ![../images/490796_1_En_3_Chapter/490796_1_En_3_Figa_HTML.jpg](img/490796_1_En_3_Figa_HTML.jpg) | 问题 | 向用户提问。 |
| ![../images/490796_1_En_3_Chapter/490796_1_En_3_Figb_HTML.jpg](img/490796_1_En_3_Figb_HTML.jpg) | 信息 | 在正常操作期间显示信息。 |
| ![../images/490796_1_En_3_Chapter/490796_1_En_3_Figc_HTML.jpg](img/490796_1_En_3_Figc_HTML.jpg) | 警告 | 报告非关键错误。 |
| ![../images/490796_1_En_3_Chapter/490796_1_En_3_Figd_HTML.jpg](img/490796_1_En_3_Figd_HTML.jpg) | 严重 | 报告严重错误。 |

#### 窗口与对话框

在创建 GUI 应用程序时，您很可能会遇到窗口和对话框这两个术语。然而，窗口和对话框并不相同。在应用程序中使用对话框可以使您更容易开发 GUI，并使用户更好地理解和导航应用程序。

**窗口**通常包括菜单、工具栏以及其中包含的其他类型的控件，这些控件通常可以作为 GUI 应用程序中的主界面。

**对话框**会在用户需要提供额外信息以继续操作时出现，通常是为了收集输入，如图像或文件。在提供这些信息之后，对话框通常会被销毁。对话框还可以在用户在主窗口中工作时显示选项或信息。大多数类型的对话框都将有一个父窗口，该窗口将用于确定对话框相对于其所有者的位置。这也意味着窗口和对话框之间发生通信，并允许在主窗口中进行更新。

有两种类型的对话框，即**模态对话框**和**非模态对话框**。模态对话框在对话框关闭之前阻止用户与程序的其他部分进行交互。非模态对话框允许用户与对话框和应用程序的其他部分进行交互。

对话框的显示和使用方式通常受您使用的操作系统及其指南的影响。

#### 如何显示 QMessageBox

`QMessageBox` 类生成一个模态对话框，在列表 3-4 中，我们将查看如何使用两种预定义的 `QMessageBox` 消息类型，即`Question`和`Information`。

# dialogs.py

# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel,
QMessageBox, QLineEdit, QPushButton)
from PyQt5.QtGui import QFont

class DisplayMessageBox(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI() # 调用我们用于设置窗口的函数

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上
        """
        self.setGeometry(100, 100, 400, 200)
        self.setWindowTitle('QMessageBox 示例')
        self.displayWidgets()
        self.show()

    def displayWidgets(self):
        """
        设置小部件。
        """
        catalogue_label = QLabel("作者目录", self)
        catalogue_label.move(20, 20)
        catalogue_label.setFont(QFont('Arial', 20))

        auth_label = QLabel("输入您要搜索的作者姓名：", self)
        auth_label.move(40, 60)

        # 创建作者标签和行编辑小部件
        author_name = QLabel("姓名：", self)
        author_name.move(50, 90)
        self.auth_entry = QLineEdit(self)
        self.auth_entry.move(95, 90)
        self.auth_entry.resize(240, 20)
        self.auth_entry.setPlaceholderText("姓 名")

        # 创建搜索按钮
        search_button = QPushButton("搜索", self)
        search_button.move(125, 130)
        search_button.resize(150, 40)
        search_button.clicked.connect(self.displayMessageBox)

    def displayMessageBox(self):
        """
        当按钮被点击时，在作者目录中搜索名称。
        如果找到名称，则显示“作者找到”对话框。
        如果没有找到，则显示“作者未找到”对话框。
        """
        # 检查 authors.txt 是否存在
        try:
            with open("files/authors.txt", "r") as f:
                # 将每一行读入列表
                authors = [line.rstrip('\n') for line in f]
        except FileNotFoundError:
            print("文件找不到。")

        # 在列表中检查名称
        not_found_msg = QMessageBox() # 创建 not_found_msg 对象以避免造成“在赋值之前引用”错误
        if self.auth_entry.text() in authors:
            QMessageBox().information(self, "作者找到", "在目录中找到作者！", QMessageBox.Ok, QMessageBox.Ok)
        else:
            not_found_msg = QMessageBox.question(self, "作者未找到", "在目录中未找到作者。\n 您希望继续吗？", QMessageBox.Yes | QMessageBox.No, QMessageBox.No)
            if not_found_msg == QMessageBox.No:
                print("关闭应用程序。")
                self.close()
            else:
                pass

# 运行程序
if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = DisplayMessageBox()
    sys.exit(app.exec_())

图 3-7 显示了 QMessageBox 示例的 GUI。

![../images/490796_1_En_3_Chapter/490796_1_En_3_Fig7_HTML.jpg](img/490796_1_En_3_Fig7_HTML.jpg)

图 3-7 在文本文件中搜索作者姓名的 GUI

#### 说明

本例中的 GUI 由几个`QLabel`小部件、一个`QLineEdit`小部件和一个单独的`QPushButton`组成。对于这个例子，你还将看到如何使用`setPlaceholderText()`在`QLineEdit`小部件中设置占位文本。这可能有多个原因，比如使窗口看起来不那么杂乱，或者为用户提供额外信息，帮助他们理解输入文本的格式。

`search_button`发送一个信号，调用`displayMessageBox()`函数。如果用户输入的名称包含在`authors.txt`文件中，则会出现一个信息对话框，如图 3-8 中的第一个图像。否则，会出现一个询问对话框（图 3-8 中的第二个图像），询问用户是否想要再次搜索或退出程序。让我们看看如何使用`QMessageBox`类创建对话框。

```
not_found_msg = QMessageBox.question(self, "Author Not Found", "Author not found in catalogue.\nDo you wish to continue?", QMessageBox.Yes | QMessageBox.No, QMessageBox.No)
```

要创建一个`QMessageBox`对话框，我们首先调用`QMessageBox`并选择预定义类型之一，在本例中为`question`。然后我们设置对话框标题，`"Author Not Found"`，以及我们希望在对话框中显示的文本。这应该通知用户当前情况，并在必要时通知他们可以采取的行动。接下来是将在对话框中出现的按钮类型，每个按钮由管道键分隔，`|`。其他类型的按钮包括打开、保存、取消和重置。最后，您可以指定您想要突出显示并设置为默认按钮的按钮。

注意

在 Mac OS X 上，当消息框出现时，标题通常会被忽略，因为这是 Mac OS X 指南的规定。如果您正在使用 Mac，并且没有在对话框中看到标题，请不要担心！您没有做错任何事情。

您也可以通过调用`setText()`、`setWindowTitle()`和其他方法在单独的行中指定这些字段。

![../images/490796_1_En_3_Chapter/490796_1_En_3_Fig8_HTML.jpg](img/490796_1_En_3_Fig8_HTML.jpg)

图 3-8 信息对话框（顶部）告知用户搜索成功。然而，如果作者不存在，则会出现一个询问对话框，询问用户通过点击按钮采取某种行动（底部）

### 登录 GUI 解决方案

现在我们已经介绍了本章中的关键小部件以及如何实现对话框，我们应该掌握了所有必要的概念，可以处理登录 GUI（列表 3-5）。请参考图 3-1 和 3-2 以了解登录 GUI 的外观和布局。

# loginUI.py

## 导入必要的模块

```python
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel, QMessageBox, QLineEdit, QPushButton, QCheckBox)
from PyQt5.QtGui import QFont
from PyQt5.QtCore import Qt
from Registration import CreateNewUser # 导入注册模块
```

## 类定义

```python
class LoginUI(QWidget):
    def __init__(self): # 构造函数
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并在屏幕上显示其内容
        """
        self.setGeometry(100, 100, 400, 230)
        self.setWindowTitle('3.1 – 登录 GUI')
        self.loginUserInterface()
        self.show()

    def loginUserInterface(self):
        """
        创建登录 GUI。
        """
        login_label = QLabel(self)
        login_label.setText("login")
        login_label.move(180, 10)
        login_label.setFont(QFont('Arial', 20))

        # 用户名和密码标签以及行编辑小部件
        name_label = QLabel("username:", self)
        name_label.move(30, 60)
        self.name_entry = QLineEdit(self)
        self.name_entry.move(110, 60)
        self.name_entry.resize(220, 20)

        password_label = QLabel("password:", self)
        password_label.move(30, 90)
        self.password_entry = QLineEdit(self)
        self.password_entry.move(110, 90)
        self.password_entry.resize(220, 20)

        # 登录按钮
        sign_in_button = QPushButton('login', self)
        sign_in_button.move(100, 140)
        sign_in_button.resize(200, 40)
        sign_in_button.clicked.connect(self.clickLogin)

        # 显示显示密码复选框
        show_pswd_cb = QCheckBox("show password", self)
        show_pswd_cb.move(110, 115)
        show_pswd_cb.stateChanged.connect(self.showPassword)
        show_pswd_cb.toggle()
        show_pswd_cb.setChecked(False)

        # 显示注册标签和按钮
        not_a_member = QLabel("not a member?", self)
        not_a_member.move(70, 200)
        sign_up = QPushButton("sign up", self)
        sign_up.move(160, 195)
        sign_up.clicked.connect(self.createNewUser)

    def clickLogin(self):
        """
        当用户点击登录按钮时，检查用户名和密码是否与 users.txt 文件中现有的任何配置文件匹配。
        如果它们存在，显示消息框并关闭程序。
        如果它们不存在，显示错误消息框。
        """
        users = {} # 创建空字典以存储用户信息

        # 检查 users.txt 文件是否存在，如果不存在则创建新文件
        try:
            with open("files/users.txt", 'r') as f:
                for line in f:
                    user_fields = line.split(" ")
                    username = user_fields[0]
                    password = user_fields[1].strip('\n')
                    users[username] = password
        except FileNotFoundError:
            print("文件不存在。创建新文件。")
            f = open ("files/users.txt", "w")

        username = self.name_entry.text()
        password = self.password_entry.text()

        if (username, password) in users.items():
            QMessageBox.information(self, "Login Successful!", "Login Successful!", QMessageBox.Ok, QMessageBox.Ok)
            self.close() # 关闭程序
        else:
            QMessageBox.warning(self, "Error Message", "The username or password is incorrect.", QMessageBox.Close, QMessageBox.Close)

    def showPassword(self, state):
        '''
        如果复选框被启用，则查看密码。
        否则，隐藏密码，以便其他人无法看到它。
        '''
        if state == Qt.Checked:
            self.password_entry.setEchoMode(QLineEdit.Normal)
        else:
            self.password_entry.setEchoMode(QLineEdit.Password)

    def createNewUser(self):
        """
        当点击注册按钮时，打开一个新窗口，允许用户创建新账户。
        """
        self.create_new_user_dialog = CreateNewUser()
        self.create_new_user_dialog.show()

    def closeEvent(self, event):
        """
        当询问用户是否想要退出程序时，显示一个 QMessageBox。
        """
        # 设置消息框
        quit_msg = QMessageBox.question(self, "Quit Application?",
            "Are you sure you want to Quit?", QMessageBox.No | QMessageBox.Yes,
            QMessageBox.Yes)
        if quit_msg == QMessageBox.Yes:
            event.accept() # 接受事件并关闭应用程序
        else:
            event.ignore() # 忽略关闭事件
```

## 运行程序

```python
if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = LoginUI()
    sys.exit(app.exec_())
```

列表 3-5 登录 GUI 的代码

您的 GUI 应类似于图 3-1 中显示的窗口。

## 说明

在导入必要的 PyQt5 模块，包括 `QtWidgets`、`QtGui` 和 `QtCore` 之后，我们还需要导入我们的 `Registration` 模块，这将允许新用户创建一个新账户，然后返回到登录 GUI 进行登录。`Registration` 模块在本章的 3.2 项目中有所介绍。

在我们的继承自 `QWidget` 的 `LoginUI` 类中，我们初始化我们的 GUI 并创建小部件。请参考图 3-2 了解布局。我们创建了一些 `QLabel` 小部件来保存有关我们的 GUI 的信息，以及用于用户名和密码的 `QLineEdit` 小部件的标签。使用 `move()` 方法在窗口中排列小部件。

当点击 `sign_in_button` 时，它发送一个连接到 `clickLogin()` 方法的信号。此函数打开 `users.txt` 文件（如果不存在则创建一个）并将每一行存储到一个 Python 字典中，键是用户名，字典的值是密码。然后使用 `text()` 方法从两个 `QLineEdit` 小部件中检索输入，并检查它们是否与 `users` 字典中的任何键/值对匹配。虽然这不是最实用的方法，但这个例子非常小，演示了如何使用简单的文本文件与您的应用程序一起使用。稍后我们将在第 10 章节中看看如何使用 SQL 在数据库中搜索。

如果用户名和密码与文件中的键/值对匹配，则显示一个信息 `QMessageBox` 对话框，告诉用户他们操作成功。如果他们愿意，可以退出程序（在实际应用程序的这个阶段，您将启动程序的主窗口）。否则，如果用户名或密码不正确，则显示一个警告 `QMessageBox`。这两个对话框可以在图 3-9 中看到。

![../images/490796_1_En_3_Chapter/490796_1_En_3_Fig9_HTML.jpg](img/490796_1_En_3_Fig9_HTML.jpg)

图 3-9

可以显示的 `QMessageBox` 对话框。信息对话框（顶部）让用户知道他们的信息是正确的。另一个对话框（底部）显示一个警告 `QMessageBox`

### 隐藏 `QLineEdit` 的输入

登录 UI 代码中的 `stateChanged` 信号连接到 `showPassword()` 函数。如果 `show_pswd_cb` `QCheckBox` 被勾选，则使用 `SetEchoMode()` 显示密码。

```
self.password_entry.setEchoMode(QLineEdit.Normal)
```

如果没有勾选，则使用以下方式隐藏：

```
self.password_entry.setEchoMode(QLineEdit.Password)
```

如果您需要将 `QLineEdit` 小部件中的文本隐藏在其他人的视线之外，使用 `SetEchoMode()` 可以更改文本的外观。默认情况下，`setEchoMode()` 设置为 `QLineEdit.Normal`。

### 如何打开新窗口

如果用户想要创建新账户，他们可以点击 GUI 底部的 `sign_up` 按钮。此按钮发送一个连接到 `createNewUser()` 方法的信号，该方法从 `Registration` 模块调用我们的 `CreateNewUser` 类。然后使用 `show()` 打开一个新窗口，用户可以输入他们的个人信息。

### 更改关闭事件的工作方式

最后，目前当我们想要退出程序时，我们只是通过点击窗口顶角上的按钮来退出。然而，一个好的做法是显示一个对话框来确认用户是否真的想要退出。在大多数程序中，这将防止用户忘记保存他们最新的工作。

在 PyQt 中关闭 `QWidget` 时，会生成一个 `QCloseEvent`。因此，我们需要更改处理 `closeEvent()` 方法的方式。为此，我们创建了一个名为 `closeEvent()` 的新方法，它接受一个事件作为参数。

在这个函数中，我们创建一个 `QMessageBox`，询问用户他们是否确定要退出。然后他们可以在对话框中点击是或否按钮。然后我们检查存储在 `quit_msg` 变量中的值的变量。如果 `quit_msg` 是 `Yes`，则接受关闭 `event` 并关闭程序。否则，忽略 `event`。

## 项目 3.2 – 创建新用户 GUI

当某人第一次使用您的应用程序时，您可能希望他们注册并创建自己的用户名和密码。当然，这可以让他们个性化他们的账户，并在下次登录时保存这些信息。您需要从用户那里获取的信息类型可以从非常简单的姓名和性别，到极其私密的，如社会保障号码或银行账户信息。确保他们输入的信息是正确的非常重要。

### 创建新的用户 GUI 解决方案

对于以下项目，我们将让用户输入他们想要的用户名、他们的真实姓名、一个密码，然后重新输入该密码以确认其正确性。当用户点击注册按钮时，将检查密码字段中的文本是否匹配，如果匹配，则将信息保存到文本文件中。然后用户可以返回登录屏幕并登录。

创建新用户 GUI 项目包含许多相同的控件，包括 `QLabel` 控件、`QLineEdit` 控件、`QPushButton`，以及登录 UI 项目中的一部分概念。因此，我们将直接讨论列表 3-6 中显示的代码。完成的 GUI 可以在图 3-10 中看到。

![../images/490796_1_En_3_Chapter/490796_1_En_3_Fig10_HTML.jpg](img/490796_1_En_3_Fig10_HTML.jpg)

图 3-10

创建新用户 GUI

# Registration.py

## 导入必要的模块

```python
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QMessageBox, QPushButton, QLabel, QLineEdit)
from PyQt5.QtGui import QFont, QPixmap
```

## 创建新用户窗口类

```python
class CreateNewUser(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()  # 调用我们用于设置窗口的函数

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上
        """
        self.setGeometry(100, 100, 400, 400)
        self.setWindowTitle('3.2 - 创建新用户')
        self.displayWidgetsToCollectInfo()
        self.show()

    def displayWidgetsToCollectInfo(self):
        """
        创建用于从用户收集信息以创建新账户的控件。
        """
        # 创建用于图像的标签
        new_user_image = "images/new_user_icon.png"
        try:
            with open(new_user_image):
                new_user = QLabel(self)
                pixmap = QPixmap(new_user_image)
                new_user.setPixmap(pixmap)
                new_user.move(150, 60)
        except FileNotFoundError:
            print("图像未找到。")

        login_label = QLabel(self)
        login_label.setText("创建新账户")
        login_label.move(110, 20)
        login_label.setFont(QFont('Arial', 20))

        # 用户名和全名标签以及行编辑控件
        name_label = QLabel("用户名：", self)
        name_label.move(50, 180)
        self.name_entry = QLineEdit(self)
        self.name_entry.move(130, 180)
        self.name_entry.resize(200, 20)

        name_label = QLabel("全名：", self)
        name_label.move(50, 210)
        name_entry = QLineEdit(self)
        name_entry.move(130, 210)
        name_entry.resize(200, 20)

        # 创建密码和确认密码标签以及行编辑控件
        pswd_label = QLabel("密码：", self)
        pswd_label.move(50, 240)
        self.pswd_entry = QLineEdit(self)
        self.pswd_entry.setEchoMode(QLineEdit.Password)
        self.pswd_entry.move(130, 240)
        self.pswd_entry.resize(200, 20)

        confirm_label = QLabel("确认：", self)
        confirm_label.move(50, 270)
        self.confirm_entry = QLineEdit(self)
        self.confirm_entry.setEchoMode(QLineEdit.Password)
        self.confirm_entry.move(130, 270)
        self.confirm_entry.resize(200, 20)

        # 创建注册按钮
        sign_up_button = QPushButton("注册", self)
        sign_up_button.move(100, 310)
        sign_up_button.resize(200, 40)
        sign_up_button.clicked.connect(self.confirmSignUp)

    def confirmSignUp(self):
        """
        当用户点击注册时，检查`pswd_entry`和`confirm_entry QLineEdit`对象中的文本是否匹配。
        如果不匹配，则显示类似于图 3-11 的`QMessageBox`。
        否则，将`name_entry`和`pswd_entry`字段中的文本保存到`users.txt`文件的换行符中，如图 3-12 所示。
        """
        pswd_text = self.pswd_entry.text()
        confirm_text = self.confirm_entry.text()

        if pswd_text != confirm_text:
            # 显示密码不匹配时的消息框
            QMessageBox.warning(self, "错误信息",
                                "您输入的密码不匹配。请重试。", QMessageBox.Close, QMessageBox.Close)
        else:
            # 如果密码匹配，将密码保存到文件并返回登录界面
            # 并测试是否可以使用新用户信息登录。
            with open("files/users.txt", 'a+') as f:
                f.write(self.name_entry.text() + " ")
                f.write(pswd_text + "\n")
            self.close()
```

## 运行程序

```python
if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = CreateNewUser()
    sys.exit(app.exec_())
```

列表 3-6 创建新用户账户 GUI 的代码

完成的创建新用户 GUI 可以在图 3-10 中看到。

### 说明

创建新用户 GUI 主要由几个`QLabel`控件、四个`QLineEdit`控件和一个用户在表单完成时可以点击的`QPushButton`控件组成，如图 3-10 所示。

用户输入信息并点击`sign_up_button`后，将调用`confirmSignUp()`函数，首先检查`pswd_entry`和`confirm_entry QLineEdit`对象中的文本是否匹配。如果不匹配，则显示类似于图 3-11 的消息框。否则，将`name_entry`和`pswd_entry`字段中的文本保存到`users.txt`文件的换行符中，如图 3-12 所示。

![图 3-11](img/490796_1_En_3_Fig11_HTML.jpg)

图 3-11 如果输入的密码不匹配时显示的警告对话框

如果用户完成表单并点击`sign_up_button`或关闭窗口以完成表单，则窗口将关闭，但登录 UI 仍然保持打开状态。如果表单已完成，用户可以尝试将新用户名和密码输入到登录 GUI 中以登录。

![图 3-12](img/490796_1_En_3_Fig12_HTML.jpg)

图 3-12 原始的`users.txt`文件（顶部）和包含新用户名和新密码的更新文件（底部）

## 总结

在本章中，我们查看了一些新的控件，`QPushButton`、`QLineEdit`、`QCheckBox` 和 `QMessageBox` 类。当您想在应用程序外部收集用户信息或向用户传达重要细节时，使用对话框框在程序中非常重要。但您也不应该为每一个小细节或非常少的有助于信息而弹出对话框。

本章中的应用程序绝对不是完整的。它们是您开始制作自己的 GUI 的框架。例如，您可以确保用户的密码包含大写和小写字母以及其他字符，使其更安全。另一个可能性是让用户知道他们想要创建的用户名是否已存在。一旦您学会了如何实现菜单，您甚至可以让用户搜索他们的文件以找到个人头像。我鼓励您尝试实现一些这些想法或您自己的想法。

在下一章中，我们将学习 PyQt 中的布局管理。