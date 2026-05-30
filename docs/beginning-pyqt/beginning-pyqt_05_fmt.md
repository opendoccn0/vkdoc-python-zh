# 5. 菜单、工具栏及其他

随着您向应用程序添加越来越多的功能，您将需要一种方式来向用户展示所有单个选项。**菜单**是一系列计算机程序可以执行的命令列表，以一种更易于管理和组织的方式呈现。无论您使用什么类型的设备或应用程序，无论它有什么样的菜单系统，如果它有一个菜单，其作用就是帮助您导航各种操作，以便帮助您选择您希望执行的任务。

图形用户界面有各种类型的菜单，如上下文菜单或下拉菜单，可以包含各种文本和符号。这些符号可以被选中以向计算机发出指令。想想一个文本编辑程序，上面有各种各样的图标，例如，打开文件、保存文件、选择字体或选择颜色。所有这些符号和文本都代表应用程序可以执行的任务，以促进更好的易用性的方式呈现给用户。

在本章中，我们将探讨如何在 PyQt5 中为 GUI 应用程序创建菜单和工具栏。到目前为止，所有这些内容都用于构建用户界面的基础，从 PyQt 类和控件到布局设计。

与前面的章节不同，在这里我们将探讨如何制作完全功能化的程序，一个记事本 GUI 和一个简单的照片编辑 GUI。这些应用程序可以直接使用，也可以作为构建您自己的 GUI 程序的起点。本章涵盖了大量的信息，从新概念到额外的控件和类。

对于使用 PyQt 的菜单，您将了解：

1.  用于设置主窗口的`QMainWindow`类

2.  创建`QMenubar`和`QMenu`对象

3.  使用`QAction`类向菜单添加操作

4.  使用`QStatusBar`设置状态栏以显示关于操作的信息

5.  使用`QDockWidget`构建可分离的控件以容纳应用程序的工具

6.  如何创建子菜单和可勾选的菜单项

其他涵盖的概念和控件包括：

*   使用`QIcon`设置和更改主窗口和控件上的图标

*   新类型的对话框，包括`QInputDialog`、`QColorDialog`、`QFontDialog`和`QMessageBox`的“关于”对话框

*   如何使用`QPixmap`和`QTransform`类处理和操作图像

*   如何使用`QPrinter`和`QPainter`打印图像

让我们直接进入编码一个基本的菜单框架，这将帮助您了解如何使用 PyQt5 创建菜单以及一些新类，`QMainWindow`和`QMenu`。

## 创建基本菜单

对于这部分，我们将探讨如何创建一个简单的菜单栏。**菜单栏**是一组下拉菜单，包含列表命令，我们可以使用它来与程序交互。在这个程序中，菜单栏将包含一个只有一个命令的菜单，即`退出`（列表 5-1）。

```python
# menu_framework.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QMainWindow, QAction)
class BasicMenu(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()
    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上
        """
        self.setGeometry(100, 100, 350, 350) # x, y, width, height
        self.setWindowTitle('基本菜单示例')
        self.createMenu()
        self.show()
    def createMenu(self):
        """
        创建具有菜单栏的骨架应用程序
        """
        # 为文件菜单创建操作
        exit_act = QAction('退出', self)
        exit_act.setShortcut('Ctrl+Q')
        exit_act.triggered.connect(self.close)
        # 创建菜单栏
        menu_bar = self.menuBar()
        menu_bar.setNativeMenuBar(False)
        # 创建文件菜单并添加操作
        file_menu = menu_bar.addMenu('文件')
        file_menu.addAction(exit_act)
        # 运行程序
if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = BasicMenu()
    sys.exit(app.exec_())
```

图 5-1 显示了在 MacOS 上添加简单菜单的外观。注意在左边的图像中，`文件`显示在菜单栏中，当我们用鼠标悬停在其上时，右边的图像显示了`退出`选项。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig1_HTML.jpg](img/490796_1_En_5_Fig1_HTML.jpg)

图 5-1

创建菜单栏（左）并显示我们的文件菜单。显示一个包含一个命令的下拉菜单（右），即退出

### 说明

这个程序的框架不包含任何控件，但它显示了如何设置一个简单的位于 GUI 左上角的`文件`菜单。看看程序的开头，注意从`QtWidgets`导入的类。我们仍然导入`QApplication`，但还有两个新的类，`QMainWindow`和`QAction`。您也可能注意到这次没有`QWidget`。

`QMainWindow`类提供了构建应用程序图形用户界面所需的所有工具。注意前面代码中的`BasicMenu`类是如何编写的：

```python
class BasicMenu(QMainWindow)
```

构建我们窗口的类从`QMainWindow`继承，而不是从`QWidget`继承。

#### QMainWindow 与 QWidget

**QMainWindow**类专注于创建和管理应用程序主窗口的布局。它允许您设置一个带有状态栏、工具栏、浮动小部件或其他预定义位置的菜单选项的窗口，所有这些都是为了围绕主窗口应具有的功能而设计的。

`QWidget`类是 Qt 中所有用户界面对象的基类。控件是 GUI 的基本构建块。它是交互式的，允许用户与计算机通信以执行某些任务。您已经查看的大多数控件，如 QPushButton 和 QTextEdit，都是`QWidget`的子类，它们为您的程序提供了功能。

应用程序中的窗口实际上只是一个不是嵌入在父控件中的控件。重要的是要理解`QMainWindow`实际上是从`QWidget`类继承的。它是一个具有特殊用途的类，主要专注于创建菜单并在您的程序中容纳控件。在图 5-2 中，您可以看到`QMainWindow`可以使用的不同控件具有专门分配给它们的位置。看看图片，看看菜单栏、浮动小部件和中心控件是如何在主窗口内部排列的。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig2_HTML.jpg](img/490796_1_En_5_Fig2_HTML.jpg)

图 5-2

QMainWindow 类的示例布局（改编自[*https://doc.qt.io/*](https://doc.qt.io/)网站）

如果您打算使用`QMainWindow`作为基类，则必须在窗口中心设置中心控件。例如，您可以使用单个 QTextEdit 控件或创建一个 QWidget 对象作为多个其他控件的父控件，然后使用`setCentralWidget()`，为主窗口设置中心控件。

#### 创建菜单栏和添加操作

在图 5-1 的窗口顶部，您将看到包含一个菜单 `File` 的菜单栏。为了创建菜单栏，您必须创建一个 **QMenuBar** 类的实例，我们通过以下方式创建：

```python
menu_bar = self.menuBar()
```

您也可以通过直接调用 QMenuBar 类来创建菜单栏，但使用 QMainWindow 提供的 `menuBar()` 函数创建菜单栏同样简单。

注意

由于 MacOS 系统设定的指南，您必须将属性设置为使用平台的本地设置 `False`。否则，菜单将不会出现在窗口中。您可以使用 `menu_bar.setNativeMenuBar(False)` 来完成此操作。对于使用 Windows 或 Linux 的用户，您可以取消注释此行或从代码中完全删除它。

在 PyQt 中，将菜单添加到菜单栏也非常简单：

```python
file_menu = menu_bar.addMenu('File')
```

在这里，我们使用 `addMenu()` 方法将名为 `File` 的菜单添加到 `menu_bar`。使用 `addMenu()` 方法将 **QMenu** 对象添加到我们的菜单栏。再次强调，使用 QMainWindow 类提供的函数同样简单。

菜单包含一系列操作项，如打开、关闭和查找。在 PyQt 中，这些操作由 `QAction` 类创建，为菜单和工具栏定义操作。应用程序中的许多操作也提供了快捷键，以便更容易执行任务，例如，Ctrl+V 用于粘贴操作（在 MacOS 上为 Cmd+V）或 Ctrl+X 用于剪切操作（在 MacOS 上为 Cmd+X）。请看看如何创建 `Exit` 操作并将其添加到 `file_menu`。

```
exit_act = QAction('Exit', self)
exit_act.setShortcut('Ctrl+Q')
exit_act.triggered.connect(self.close)
```

`Exit` 操作，`exit_act`，是 `QAction` 类的一个实例。在下一行中，使用 `setShortcut()` 方法显式设置了 `exit_act` 的快捷键，使用 Ctrl+Q 键组合。另一种设置快捷键的方法是在您想要用作快捷键的字母前使用连字符键，`&`。例如，

```
open_act = QAction('&Open', self)
```

注意

默认情况下，在 MacOS 上禁用快捷键。使用 `setShortcut()` 是使用它们最好的方法。

与 `QPushButtons` 类似，菜单中的操作会发出信号，需要连接到槽才能执行操作。这是使用 `triggered.connect()` 完成的。使用 `QAction` 类非常实用，因为许多常见命令可以通过菜单、工具栏或快捷键调用，并且需要能够正确执行，无论哪个小部件调用操作。

## 使用 `QIcon` 类设置图标

在 GUI 应用程序中，图标是代表用户可以执行的操作的小型图形图像或符号。它们通常用于帮助用户更快地定位常见操作并更好地导航应用程序。例如，在 Microsoft Word 这样的字处理程序中，GUI 顶部的工具栏包含大量图标，每个图标都有图标和文本描述。

第 2 章简要介绍了 `QPixmap` 类，它用于处理图像。`QIcon` 类提供了可以使用位图并修改其样式或大小以在应用程序中使用的方法。`QIcon` 的一个非常好的用途是将表示操作的图标的外观设置为活动或禁用。

设置图标不仅对工具栏中的操作非常有用，还可以设置在 GUI 窗口的标题栏中显示的应用程序图标。操作可以处于四种状态，由图标表示：正常、禁用、活动或选中。`QIcon` 还可以在设置其他小部件的图标时使用。

列表 5-2 展示了如何重置主窗口中显示的应用程序图标以及如何在 `QPushButton` 上设置图标。

注意

对于 MacOS 用户，由于系统指南，无法更改应用程序窗口。尽管如此，您仍然应该查看此程序，因为它还展示了如何在 PyQt 中设置其他小部件的图标。

```
# change_icons.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QLabel, QWidget, QPushButton, QVBoxLayout)
from PyQt5.QtGui import QIcon
from PyQt5.QtCore import QSize
import random
class ChangeIcon(QWidget):
def __init__(self):
super().__init__()
self.initializezUI()
def initializezUI(self):
self.setGeometry(100, 100, 200, 200)
self.setWindowTitle('设置图标示例')
self.setWindowIcon(QIcon('images/pyqt_logo.png'))
self.createWidgets()
self.show()
def createWidgets(self):
"""
设置小部件。
"""
info_label = QLabel("点击按钮并选择一个水果。")
self.images = [
"images/1_apple.png",
"images/2_pineapple.png",
"images/3_watermelon.png",
"images/4_banana.png"
]
self.icon_button = QPushButton(self)
self.icon_button.setIcon(QIcon(random.choice(self.images)))
self.icon_button.setIconSize(QSize(60, 60))
self.icon_button.clicked.connect(self.changeButtonIcon)
# 创建垂直布局并添加小部件
v_box = QVBoxLayout()
v_box.addWidget(info_label)
v_box.addWidget(self.icon_button)
# 设置窗口的主布局
self.setLayout(v_box)
def changeButtonIcon(self):
"""
当按钮被点击时，将图标更改为列表中的其中一个图像。
"""
self.icon_button.setIcon(QIcon(random.choice(self.images)))
self.icon_button.setIconSize(QSize(60, 60))
# 运行程序
if __name__ == '__main__':
app = QApplication(sys.argv)
window = ChangeIcon()
sys.exit(app.exec_())
```

您可以在图 5-3 中看到应用程序在 Windows 上的外观。通常在窗口左上角显示的应用程序图标在右图中被更改为 PyQt 标志。注意 MacOS 版本中图 5-4 中的应用程序图标在标题区域中缺失。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig4_HTML.jpg](img/490796_1_En_5_Fig4_HTML.jpg)

图 5-4

在 MacOS 系统的标题区域中不显示应用程序图标

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig3_HTML.jpg](img/490796_1_En_5_Fig3_HTML.jpg)

图 5-3

窗口左上角显示的原始应用程序图标（左）可以使用 `setWindowIcon()` 方法设置为新的图标（右）。在 Windows 和 Linux 系统上，更改图标不是问题

### 说明

前面的示例包含一个简单的按钮，当点击时，将从 `images` 列表中随机选择一个图像。

通过调用 `setWindowIcon()` 方法并设置 `QIcon` 的参数为图像文件的位置，可以设置主窗口的应用程序图标。这可以在以下行中看到：

```
self.setWindowIcon(QIcon('images/pyqt_logo.png'))
```

如果创建了一个可以显示图标的小部件，那么在该小部件上调用 `setIcon()` 方法将允许您在其上显示图像。

```
icon_button.setIcon(QIcon(random.choice(self.images)))
icon_button.setIconSize(QSize(60, 60))
```

在这里，`icon_button` 的图标随机选择并传递给 `QIcon` 作为参数。在 widget 上调用 `setIconSize()` 方法可以用来更改图标的大小。PyQt 将根据您在主窗口中的参数处理 widget 的大小和样式。然后按钮连接到一个用于更改图标的槽。

最后，使用 `QVBoxLayout` 安排标签和按钮小部件，并将其设置为窗口的主布局。

## 项目 5.1 – 富文本记事本 GUI

对于第一个项目，让我们来看看如何改进我们在第 4 章节中看到的记事本 GUI。实际上构建一个完整的程序对于学习如何从头到尾制作自己的 GUI 非常重要。

这次我们将添加一个合适的菜单栏，包括菜单和操作。用户还将能够打开和保存他们的文本，无论是作为 HTML 还是纯文本，并编辑文本的字体、颜色或大小，以给他们的笔记带来更多功能和创造力。

图 5-5 展示了一个完成的应用示例，其中包含不同大小、颜色、字体和突出显示的文本。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig5_HTML.jpg](img/490796_1_En_5_Fig5_HTML.jpg)

图 5-5

带有菜单栏和 `QTextEdit` 小部件的记事本 GUI

### 设计富文本记事本 GUI

通常在创建界面之前，你应该思考并规划出你希望应用程序具有的功能类型，以及为了实现这些任务可能需要的哪些小部件。

对于文本编辑应用程序，布局通常非常基本——窗口顶部的菜单栏，包含用于各种功能和工具的不同菜单，以及用于显示和编辑文本的区域。对于文本字段，我们将使用 `QTextEdit` 小部件，它也将作为 `QMainWindow` 对象的中心小部件。

此应用程序将包含菜单栏中的四个菜单——“文件”、“编辑”、“工具”和“帮助”。在菜单栏中拥有不同的菜单可以帮助将操作组织到不同的类别中，同时也有助于用户更容易地找到他们想要使用的操作。请参阅图 5-6，以了解此项目中将包含的各种菜单项。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig6_HTML.jpg](img/490796_1_En_5_Fig6_HTML.jpg)

图 5-6 显示记事本 GUI 布局以及不同菜单和操作的示意图

## PyQt 中的更多类型对话框

在这个项目中，使用了多个 PyQt 原生对话框，包括 `QInputDialog`、`QFileDialog`、`QFontDialog`、`QColorDialog` 和 `QMessageBox`。让我们花一点时间熟悉一些新的对话框类型，并了解如何将它们包含到我们的代码中。

### `QInputDialog` 类

`QInputDialog` 是 PyQt 中的一个原生对话框，可以用来接收用户的输入。输入是一个单值，可以是字符串、数字或列表中的项。

要创建一个输入对话框并从用户那里获取文本：

```
find_text, ok = QInputDialog.getText(self, "Search Text", "Find:")
```

在这个例子中，如图 5-7 所示，通过调用 `QInputDialog` 创建了一个输入对话框对象。`getText()` 方法从用户那里获取单个字符串输入。第二个参数 `"Search Text"` 是对话框的标题，`Find:` 是对话框中显示的消息。输入对话框返回两个值——用户的输入和一个布尔值。如果点击了 OK 按钮，则 `ok` 变量被设置为 `True`。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig7_HTML.jpg](img/490796_1_En_5_Fig7_HTML.jpg)

图 5-7 `QInputDialog` 对话框示例

对于其他类型的输入，你可以使用以下方法之一：

*   `getMultiLineText()` —— 从用户那里获取多行字符串的方法
*   `getInt()` —— 从用户那里获取整数的方法
*   `getDouble()` —— 从用户那里获取浮点数的方法
*   `getItem()` —— 允许用户从字符串列表中选择一个项的方法

### `QFontDialog` 类

`QFontDialog` 提供了一个允许用户选择和操作不同类型字体的对话框。要创建一个字体对话框并选择一个字体，使用 `getFont()` 方法。PyQt 原生的字体对话框如图 5-8 所示。

```
font, ok = QFontDialog.getFont()
```

`font` 关键字是 `getFont()` 返回的特定字体，`ok` 是一个布尔变量，用于检查用户是否选择了字体并点击了 OK 按钮。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig8_HTML.jpg](img/490796_1_En_5_Fig8_HTML.jpg)

图 5-8 `QFontDialog` 对话框

当用户点击 OK 时，会选择一个字体。然而，如果点击了取消，则返回初始字体。如果你有一个默认字体，希望在用户未选择 OK 的情况下使用，可以这样做：

```
font, ok = QFontDialog.getFont(QFont("Helvetica", 10), self)
self.text_edit_widget.setCurrentFont(font)
```

为了在选择了新字体后更改字体，使用 `setCurrentFont()` 方法并将其更改为新字体。

### `QColorDialog` 类

`QColorDialog` 类创建了一个如图 5-9 所示的对话框，用于选择颜色。选择颜色对于更改文本颜色、窗口背景颜色等操作非常有用。

要创建一个颜色对话框并选择颜色，使用以下代码行：

```
color = QColorDialog.getColor()
```

然后使用 `isValid()` 方法检查用户是否选择了颜色并点击了 OK 按钮。如果是这样，可以使用 `setTextColor()` 来更改文本颜色或使用 `setBackgroundColor()` 来更改背景颜色。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig9_HTML.jpg](img/490796_1_En_5_Fig9_HTML.jpg)

图 5-9 `QColorDialog` 对话框

```
if color.isValid():
    self.text_field.setTextColor(color)
```

### 关于对话框

在许多应用程序中，你通常可以在菜单中找到一个“关于”项。点击此项将打开一个对话框，显示有关应用程序的信息，例如软件的标志、标题、最新版本号和其他法律信息。

我们在第 3 章节中讨论的 `QMessageBox` 类也提供了一个 `about()` 方法，用于创建用于显示标题和文本的对话框。要创建一个如图 5-10 所示的关于对话框，尝试以下操作：

```
QMessageBox.about(self, "About Notepad", "Beginner's Practical Guide to PyQt\n\nProject 5.1 - Notepad GUI")
```

你还可以在窗口中显示应用程序图标。如果没有提供图标，`about()` 方法将尝试从父小部件中找到它。要提供图标，请在程序的 `main()` 方法中对 `QApplication` 对象调用 `setWindowIcon()` 方法。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig10_HTML.jpg](img/490796_1_En_5_Fig10_HTML.jpg)

图 5-10 记事本 GUI 中的示例关于对话框

```
app.setWindowIcon(QIcon("images/app_logo.png"))
```

## 富文本记事本 GUI 解决方案

`QTextEdit` 小部件已经提供了在纯文本或富文本格式中写入的功能。在这个程序中，你将探索如何使用 `QTextEdit` 的不同方法，如 `undo()` 和 `redo()`，以及不同的对话框类来创建记事本应用程序。此程序还允许你将文本保存为纯文本格式或 HTML 格式，如果你想要保留富文本（列表 5-3）。

# richtext_notepad.py

## 导入必要的模块

```python
import sys
from PyQt5.QtWidgets import (QApplication, QMainWindow, QAction, QMessageBox, QTextEdit, QFileDialog, QInputDialog, QFontDialog, QColorDialog)
from PyQt5.QtGui import QIcon, QTextCursor, QColor
from PyQt5.QtCore import Qt
```

## Notepad 类

```python
class Notepad(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()
```

### initializeUI 方法

```python
    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上
        """
        self.setGeometry(100, 100, 400, 500)
        self.setWindowTitle('5.1 – 富文本记事本 GUI')
        self.createNotepadWidget()
        self.notepadMenu()
        self.show()
```

### createNotepadWidget 方法

```python
    def createNotepadWidget(self):
        """
        设置 QMainWindow 的中心小部件，即记事本的 QTextEdit 小部件。
        """
        self.text_field = QTextEdit()
        self.setCentralWidget(self.text_field)
```

### notepadMenu 方法

```python
    def notepadMenu(self):
        """
        创建记事本 GUI 的菜单
        """
        # 创建文件菜单的动作
        new_act = QAction(QIcon('images/new_file.png'), '新建', self)
        new_act.setShortcut('Ctrl+N')
        new_act.triggered.connect(self.clearText)
        open_act = QAction(QIcon('images/open_file.png'), '打开', self)
        open_act.setShortcut('Ctrl+O')
        open_act.triggered.connect(self.openFile)
        save_act = QAction(QIcon('images/save_file.png'), '保存', self)
        save_act.setShortcut('Ctrl+S')
        save_act.triggered.connect(self.saveToFile)
        exit_act = QAction(QIcon('images/exit.png'), '退出', self)
        exit_act.setShortcut('Ctrl+Q')
        exit_act.triggered.connect(self.close)
        # 创建编辑菜单的动作
        undo_act = QAction(QIcon('images/undo.png'),'撤销', self)
        undo_act.setShortcut('Ctrl+Z')
        undo_act.triggered.connect(self.text_field.undo)
        redo_act = QAction(QIcon('images/redo.png'),'重做', self)
        redo_act.setShortcut('Ctrl+Shift+Z')
        redo_act.triggered.connect(self.text_field.redo)
        cut_act = QAction(QIcon('images/cut.png'),'剪切', self)
        cut_act.setShortcut('Ctrl+X')
        cut_act.triggered.connect(self.text_field.cut)
        copy_act = QAction(QIcon('images/copy.png'),'复制', self)
        copy_act.setShortcut('Ctrl+C')
        copy_act.triggered.connect(self.text_field.copy)
        paste_act = QAction(QIcon('images/paste.png'),'粘贴', self)
        paste_act.setShortcut('Ctrl+V')
        paste_act.triggered.connect(self.text_field.paste)
        find_act = QAction(QIcon('images/find.png'), '查找', self)
        find_act.setShortcut('Ctrl+F')
        find_act.triggered.connect(self.findTextDialog)
        # 创建工具菜单的动作
        font_act = QAction(QIcon('images/font.png'), '字体', self)
        font_act.setShortcut('Ctrl+T')
        font_act.triggered.connect(self.chooseFont)
        color_act = QAction(QIcon('images/color.png'), '颜色', self)
        color_act.setShortcut('Ctrl+Shift+C')
        color_act.triggered.connect(self.chooseFontColor)
        highlight_act = QAction(QIcon('images/highlight.png'), '高亮', self)
        highlight_act.setShortcut('Ctrl+Shift+H')
        highlight_act.triggered.connect(self.chooseFontBackgroundColor)
        about_act = QAction('关于', self)
        about_act.triggered.connect(self.aboutDialog)
        # 创建菜单栏
        menu_bar = self.menuBar()
        menu_bar.setNativeMenuBar(False)
        # 创建文件菜单并添加动作
        file_menu = menu_bar.addMenu('文件')
        file_menu.addAction(new_act)
        file_menu.addSeparator()
        file_menu.addAction(open_act)
        file_menu.addAction(save_act)
        file_menu.addSeparator()
        file_menu.addAction(exit_act)
        # 创建编辑菜单并添加动作
        edit_menu = menu_bar.addMenu('编辑')
        edit_menu.addAction(undo_act)
        edit_menu.addAction(redo_act)
        edit_menu.addSeparator()
        edit_menu.addAction(cut_act)
        edit_menu.addAction(copy_act)
        edit_menu.addAction(paste_act)
        edit_menu.addSeparator()
        edit_menu.addAction(find_act)
        # 创建工具菜单并添加动作
        tool_menu = menu_bar.addMenu('工具')
        tool_menu.addAction(font_act)
        tool_menu.addAction(color_act)
        tool_menu.addAction(highlight_act)
        # 创建帮助菜单并添加动作
        help_menu = menu_bar.addMenu('帮助')
        help_menu.addAction(about_act)
```

### openFile 方法

```python
    def openFile(self):
        """
        打开一个文本或 html 文件，并在文本编辑字段中显示其内容。
        """
        file_name, _ = QFileDialog.getOpenFileName(self, "打开文件",
                                                  "", "HTML 文件 (*.html);;文本文件 (*.txt)")
        if file_name:
            with open(file_name, 'r') as f:
                notepad_text = f.read()
                self.text_field.setText(notepad_text)
        else:
            QMessageBox.information(self, "错误",
                                    "无法打开文件.", QMessageBox.Ok)
```

### saveToFile 方法

```python
    def saveToFile(self):
        """
        如果点击了保存按钮，将显示对话框询问用户是否要将文本编辑字段中的文本保存到文本文件中。
        """
        file_name, _ = QFileDialog.getSaveFileName(self, '保存文件',
                                                  "", "HTML 文件 (*.html);;文本文件 (*.txt)")
        if file_name.endswith('.txt'):
            notepad_text = self.text_field.toPlainText()
            with open(file_name, 'w') as f:
                f.write(notepad_text)
        elif file_name.endswith('.html'):
            notepad_richtext = self.text_field.toHtml()
            with open(file_name, 'w') as f:
                f.write(notepad_richtext)
        else:
            QMessageBox.information(self, "错误",
                                    "无法保存文件.", QMessageBox.Ok)
```

### clearText 方法

```python
    def clearText(self):
        """
        如果点击了新建按钮，将显示对话框询问用户是否要清除文本编辑字段。
        """
        answer = QMessageBox.question(self, "清除文本",
                                      "您想要清除文本吗?", QMessageBox.No | QMessageBox.Yes,
                                      QMessageBox.Yes)
        if answer == QMessageBox.Yes:
            self.text_field.clear()
        else:
            pass
```

### findTextDialog 方法

```python
    def findTextDialog(self):
        """
        在 QTextEdit 小部件中搜索文本
        """
        # 显示输入对话框以询问用户要搜索的文本
        find_text, ok = QInputDialog.getText(self, "搜索文本", "查找:")
        extra_selections = []
        # 检查文本是否可以修改
        if ok and not self.text_field.isReadOnly():
            # 将光标移动到文本编辑字段的开头
            self.text_field.moveCursor(QTextCursor.Start)
            color = QColor(Qt.yellow)
            # 查找文本的下一个出现
            while(self.text_field.find(find_text)):
                # 使用 ExtraSelections 将要搜索的文本标记为黄色
                selection = QTextEdit.ExtraSelection()
                selection.format.setBackground(color)
                # 设置选择的光标
                selection.cursor = self.text_field.textCursor()
                # 将选择添加到列表中
                extra_selections.append(selection)
                # 在文本编辑小部件中突出显示选择
            for i in extra_selections:
                self.text_field.setExtraSelections(extra_selections)
```

### chooseFont 方法

```python
    def chooseFont(self):
        """
        选择文本的字体
        """
        current = self.text_field.currentFont()
        font, ok = QFontDialog.getFont(current, self, options=QFontDialog.DontUseNativeDialog)
        if ok:
            self.text_field.setCurrentFont(font) # 使用 setFont() 将所有文本设置为一种字体
```

### chooseFontColor 方法

```python
    def chooseFontColor(self):
        """
        选择文本的颜色
        """
        color = QColorDialog.getColor()
        if color.isValid():
            self.text_field.setTextColor(color)
```

### chooseFontBackgroundColor 方法

```python
    def chooseFontBackgroundColor(self):
        """
        选择文本背景的颜色
        """
        color = QColorDialog.getColor()
        if color.isValid():
            self.text_field.setTextBackgroundColor(color)
```

### aboutDialog 方法

```python
    def aboutDialog(self):
        """
        显示有关程序的对话框
        """
        QMessageBox.about(self, "关于记事本", "PyQt 初学者实用指南\n\n 项目 5.1 - 记事本 GUI")
```

## 运行程序

```python
if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = Notepad()
    sys.exit(app.exec_())
```

Listing 5-3
富文本记事本 GUI 代码

您的程序及其菜单栏和不同菜单应类似于图 5-11 中的图像。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig11_HTML.jpg](img/490796_1_En_5_Fig11_HTML.jpg)

图 5-11

显示不同菜单的记事本 GUI，文件菜单（左），编辑菜单（中），工具菜单（右）

### 说明

对于记事本应用程序，需要导入相当多的类。从`QtWidgets`模块中，我们需要导入`QMainWindow`和`QAction`来创建菜单栏和菜单项。我们还需要包含不同的 PyQt 对话框类，如`QFileDialog`和`QInputDialog`。从`QtGui`模块，它提供了创建 GUI 应用程序的基本类，`QIcon`用于处理图标，`QTextCursor`可以用于获取文本文档中光标的信息，`QColor`提供了在 PyQt 中创建颜色的方法。

主窗口在继承自`QMainWindow`的`Notepad`类中初始化。`createNotepadWidget()`方法创建一个`QTextEdit`小部件，并使用以下方式将其设置为`QMainWindow`的中心小部件：

```python
self.setCentralWidget(self.text_field)
```

接下来，`notepadMenu()`方法设置菜单栏对象以及不同的菜单项。记事本应用程序的菜单，如图 5-10 所示，包含四个菜单，`文件`、`编辑`、`工具`和`帮助`。大部分菜单都有自己的菜单项，基于我们期望的应用程序指南。例如，一个通用的`文件`菜单创建操作，允许用户打开、保存、导入、导出或打印文件。

以下代码展示了如何创建打开文件的操作：

```python
open_act = QAction(QIcon('images/open_file.png'), '打开', self)
open_act.setShortcut('Ctrl+O')
open_act.triggered.connect(self.openFile)
```

`open_act`对象由`QAction`类生成。`QIcon`用于在菜单中设置动作文本旁边的图标。然后给动作提供显示的文本，`打开`。记事本程序中的许多动作都使用`setShortcut()`提供了文本快捷键。最后，我们将`open_act`信号连接到槽，在这种情况下是`openFile()`方法。其他动作以类似的方式创建。

`QTextEdit`已经预定义了槽，如`cut()`、`copy()`和`paste()`，用于与文本交互。对于`编辑`菜单中的大多数操作，它们的信号连接到这些特殊槽，而不是创建新的槽。

一旦定义了所有操作，就创建`menu_bar`，并使用`addMenu()`方法创建不同的菜单。

```python
file_menu = menu_bar.addMenu('文件')
```

通过在适当的菜单上调用`addAction()`方法，将每个动作添加到菜单中。要在菜单中的类别之间添加分隔符，请使用`addSeparator()`。

```python
file_menu.addAction(new_act)
file_menu.addSeparator()
```

当点击菜单项时，会调用许多函数。每个函数都会打开一个对话框，并从用户那里返回某种类型的输入，例如新文件、文本或背景颜色，或者使用`QInputDialog`类从文本搜索中获取关键字。

## 项目 5.2 - 简单照片编辑器 GUI

随着智能手机的引入，这些手机拥有最新的技术来拍摄惊人的照片，每天拍摄和修改的图片越来越多。然而，并非每张照片在拍摄时都是完美的，技术也为我们提供了编辑这些图像的工具。一些照片编辑器非常简单，允许用户旋转、裁剪或向图像添加文本。其他编辑器允许用户更改对比度和曝光度，减少噪声，甚至添加特殊效果。

在以下项目中，我们将探讨如何创建一个基本的图像编辑器，如图 5-12 所示，这将为构建您自己的应用程序提供一个基础。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig12_HTML.jpg](img/490796_1_En_5_Fig12_HTML.jpg)

图 5-12

显示菜单栏在顶部、工具栏在菜单栏下方、中央小部件显示图像、状态栏在底部以及包含编辑照片简单工具的右侧停靠小部件的照片编辑器 GUI。地球照片来自[*nasa.org*](http://nasa.org)

### 设计照片编辑器 GUI

与项目 5.1 类似，此 GUI 也将有一个包含各种菜单（`文件`、`编辑`和`查看`）的菜单栏。此项目的布局如图 5-13 所示。在菜单栏下方是使用`QToolBar`类创建的工具栏，其中包含代表用户可以执行的操作的图标，例如打开文件、保存文件和打印。此项目还将介绍`QDockWidget`类，用于创建可以停靠在主窗口内部或左浮动的小部件，`QStatusBar`类用于向用户显示信息，以及可勾选的菜单项，我们将使用它来隐藏或显示停靠小部件。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig13_HTML.jpg](img/490796_1_En_5_Fig13_HTML.jpg)

图 5-13

照片编辑器 GUI 的布局。主窗口比以前更繁忙，包含工具栏、停靠小部件和状态栏

## QDockWidget、QStatusBar 以及其他

让我们看看在照片编辑程序中将要引入的一些重要功能：

*   `QDockWidget` 类

*   `QStatusBar` 类

*   创建子菜单

*   创建可勾选的菜单项

列表 5-4 创建了一个更详细的 GUI 框架，展示了这些概念。

# menu_framework2.py

# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QMainWindow, QStatusBar, QAction, QTextEdit, QToolBar, QDockWidget)
from PyQt5.QtCore import Qt, QSize
from PyQt5.QtGui import QIcon

class BasicMenu(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并在屏幕上显示其内容
        """
        self.setGeometry(100, 100, 350, 350) # x, y, width, height
        self.setWindowTitle('基本菜单示例 2')
        # 设置主窗口的中心部件
        self.setCentralWidget(QTextEdit())
        self.createMenu()
        self.createToolBar()
        self.createDockWidget()
        self.show()

    def createMenu(self):
        """
        创建菜单栏和菜单操作
        """
        # 为文件菜单创建操作
        self.exit_act = QAction(QIcon('images/exit.png'), '退出', self)
        self.exit_act.setShortcut('Ctrl+Q')
        self.exit_act.setStatusTip('退出程序')
        self.exit_act.triggered.connect(self.close)

        # 为视图菜单创建操作
        full_screen_act = QAction('全屏', self, checkable=True)
        full_screen_act.setStatusTip('切换到全屏模式')
        full_screen_act.triggered.connect(self.switchToFullScreen)

        # 创建菜单栏
        menu_bar = self.menuBar()
        menu_bar.setNativeMenuBar(False)

        # 创建文件菜单并添加操作
        file_menu = menu_bar.addMenu('文件')
        file_menu.addAction(self.exit_act)

        # 创建视图菜单、外观子菜单并添加操作
        view_menu = menu_bar.addMenu('视图')
        appearance_submenu = view_menu.addMenu('外观')
        appearance_submenu.addAction(full_screen_act)

        # 在状态栏中显示有关工具、菜单和视图的信息
        self.setStatusBar(QStatusBar(self))

    def createToolBar(self):
        """
        创建 GUI 的工具栏
        """
        # 设置工具栏
        tool_bar = QToolBar("主工具栏")
        tool_bar.setIconSize(QSize(16, 16))
        self.addToolBar(tool_bar)

        # 将操作添加到工具栏
        tool_bar.addAction(self.exit_act)

    def createDockWidget(self):
        """
        创建停靠部件
        """
        # 设置停靠部件
        dock_widget = QDockWidget()
        dock_widget.setWindowTitle("示例停靠部件")
        dock_widget.setAllowedAreas(Qt.AllDockWidgetAreas)

        # 为停靠部件设置主部件
        dock_widget.setWidget(QTextEdit())

        # 设置停靠部件在主窗口中的初始位置
        self.addDockWidget(Qt.LeftDockWidgetArea, dock_widget)

    def switchToFullScreen(self, state):
        """
        如果状态为 True，则显示主窗口为全屏。
        否则，返回到正常状态。
        """
        if state:
            self.showFullScreen()
        else:
            self.showNormal()

# 运行程序
if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = BasicMenu()
    sys.exit(app.exec_())

Listing 5-4
演示如何创建停靠部件、状态栏和工具栏的代码

您从该程序创建的 GUI 应该与图 5-14 中的类似。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig14_HTML.jpg](img/490796_1_En_5_Fig14_HTML.jpg)

图 5-14

创建具有工具栏、状态栏和停靠部件的 GUI 的框架程序。当鼠标悬停在工具栏中的退出图标上时，底部状态栏显示文本“退出程序”

### 说明

从 `QtWidgets` 模块导入了几个新类，包括 `QStatusBar`、`QToolBar` 和 `QDockWidget`。了解这些类将有助于创建更复杂的 GUI。

#### QStatusBar 类

在图 5-14 的 GUI 底部，有一个带有“退出程序”文本的水平条，这个条称为状态栏，它是由 `QStatusBar` 类创建的。有时一个图标或菜单项的功能并不明确。这个部件对于向用户显示关于操作功能的额外信息非常有用。

要创建状态栏对象，可以使用 `setStatusBar()` 方法，这是 `QMainWindow` 类的一部分。为了创建一个空的状态栏，将 `QStatusBar` 作为参数传递。

```
self.setStatusBar(QStatusBar(self))
```

第一次调用此方法时，它将创建状态栏，后续调用将返回状态栏对象。

为了在鼠标悬停在图标上时在状态栏中显示消息，需要调用操作对象的 `setStatusTip()` 方法。例如：

```
exit_act.setStatusTip('退出程序')
```

当鼠标悬停在 `exit_act` 图标或菜单命令上时，将显示文本“退出程序”。

要在程序开始或调用函数时在状态栏中显示文本，使用 `showMessage()` 方法。

```
self.statusBar().showMessage('欢迎回来！')
```

#### QToolBar 类

当用户执行许多常规任务时，需要多次打开菜单来选择操作可能会变得繁琐。幸运的是，`QToolBar` 类提供了创建带有图标、文本或标准 Qt 小部件的工具栏的方法，以便快速访问常用命令。

工具栏通常位于菜单栏下方，如图 5-14 所示，但也可以垂直放置或放置在主窗口底部，位于状态栏上方。参见图 5-2 了解主窗口中不同小部件的排列方式。

一个 GUI 只能有一个菜单栏，但可以有多个工具栏。要创建工具栏对象，创建 `QToolBar` 类的实例并给它一个标题，然后使用 `QMainWindow` 的 `addToolBar()` 方法将其添加到主窗口。

```
tool_bar = QToolBar("主工具栏")
tool_bar.setIconSize(QSize(16, 16))
self.addToolBar(tool_bar)
```

您应该使用 `QSize()` 和 `setIconSize()` 方法设置工具栏中图标的尺寸，以避免 PyQt 在自行确定排列时产生额外的填充。

要将操作添加到工具栏，请使用 `addAction()`：

```
tool_bar.addAction(self.exit_act)
```

如果您需要在工具栏中添加小部件，也应使用 `QAction`，以利用类处理多个界面元素的能力。

#### The QDockWidget Class

`QDockWidget` 类用于创建可分离或浮动工具面板或小部件面板。停靠小部件是次要窗口，为 GUI 窗口提供附加功能。

要创建停靠小部件对象，创建一个 `QDockWidget` 实例，并使用 `setWindowTitle()` 方法设置小部件的标题。

```
dock_widget = QDockWidget()
dock_widget.setWindowTitle("示例停靠窗口")
```

当停靠小部件停靠在主窗口内部时，PyQt 处理停靠窗口和中央小部件的调整大小。您还可以使用 `setAllowedAreas()` 方法指定您想要停靠放置在主窗口中的区域。

```
dock_widget.setAllowedAreas(Qt.AllDockWidgetAreas)
```

在上面的代码行中，停靠小部件可以放置在窗口的四个侧面中的任何一个。要限制允许的停靠区域，请使用以下 Qt 方法：

*   `LeftDockWidgetArea`


`RightDockWidgetArea`

`TopDockWidgetArea`

`BottomDockWidgetArea`

停靠小部件可以使用`setWidget()`方法作为单个小部件的父级。

```
dock_widget.setWidget(QTextEdit())
```

为了在停靠窗口内放置多个小部件，您可以使用单个`QWidget`作为多个子小部件的父级，并使用第 4 章中介绍的一种布局管理器来排列它们。然后，将那个`QWidget`作为`setWidget()`方法的参数传递。

最后，为了设置停靠小部件在主窗口中的初始位置，使用

```
self.addDockWidget(Qt.LeftDockWidgetArea, dock_widget)
```

在此应用程序中，如果关闭停靠小部件，则无法将其恢复。在“Photo Editor GUI Solution”中，我们将探讨如何使用可勾选菜单项来隐藏或显示停靠小部件。

#### 使用可勾选菜单项创建子菜单

当应用程序变得非常复杂且充满操作时，其菜单也可能开始变得杂乱无章。使用**子菜单**，我们可以将类似类别组织在一起，并简化菜单系统。图 5-15 显示了一个子菜单的示例。

与创建常规菜单类似，使用`addMenu()`方法创建子菜单。

```
view_menu = menu_bar.addMenu('视图')
appearance_submenu = view_menu.addMenu('外观')
appearance_submenu.addAction(full_screen_act)
```

在这里，我们首先创建`View`菜单并将其添加到菜单栏。然后创建`appearance_submenu`并将其添加到`View`菜单。不要忘记使用`addAction()`方法将操作添加到子菜单。

示例中的`appearance_submenu`添加了一个`full_screen_act`操作，允许用户在全屏和正常屏幕模式之间切换。菜单项也可以创建，使其能够像开关一样打开和关闭。要将操作设置为可勾选，请将`checkable=True`选项包含在`QAction`参数中。

```
full_screen_act = QAction('全屏', self, checkable=True)
```

然后，当操作被点击时，它将发送一个信号，您可以使用槽来检查菜单项的状态，是开启还是关闭。这可以用于显示或隐藏停靠小部件或状态栏。

要使操作从开始就处于勾选和激活状态，可以在操作上调用`trigger()`方法。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig15_HTML.jpg](img/490796_1_En_5_Fig15_HTML.jpg)

图 5-15

包含用于在全屏和正常模式之间切换的可勾选操作的示例子菜单

## Photo Editor GUI Solution

现在我们已经介绍了如何设置不同类型的菜单，我们最终可以开始编写照片编辑应用程序的代码（列表 5-5）。


# photo_editor.py

## 导入必要的模块

```python
import sys
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QLabel, QAction, QFileDialog, QDesktopWidget, QMessageBox, QSizePolicy, QToolBar, QStatusBar, QDockWidget, QVBoxLayout, QPushButton)
from PyQt5.QtGui import QIcon, QPixmap, QTransform, QPainter
from PyQt5.QtCore import Qt, QSize, QRect
from PyQt5.QtPrintSupport import QPrinter, QPrintDialog
```

## 类定义

```python
class PhotoEditor(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并在屏幕上显示其内容
        """
        self.setFixedSize(650, 650)
        self.setWindowTitle('5.2 - Photo Editor GUI')
        self.centerMainWindow()
        self.createToolsDockWidget()
        self.createMenu()
        self.createToolBar()
        self.photoEditorWidgets()
        self.show()

    def createMenu(self):
        """
        创建照片编辑器 GUI 的菜单
        """
        # 创建文件菜单的动作
        self.open_act = QAction(QIcon('images/open_file.png'),"打开", self)
        self.open_act.setShortcut('Ctrl+O')
        self.open_act.setStatusTip('打开新图像')
        self.open_act.triggered.connect(self.openImage)

        self.save_act = QAction(QIcon('images/save_file.png'),"保存", self)
        self.save_act.setShortcut('Ctrl+S')
        self.save_act.setStatusTip('保存图像')
        self.save_act.triggered.connect(self.saveImage)

        self.print_act = QAction(QIcon('images/print.png'), "打印", self)
        self.print_act.setShortcut('Ctrl+P')
        self.print_act.setStatusTip('打印图像')
        self.print_act.triggered.connect(self.printImage)
        self.print_act.setEnabled(False)

        self.exit_act = QAction(QIcon('images/exit.png'), '退出', self)
        self.exit_act.setShortcut('Ctrl+Q')
        self.exit_act.setStatusTip('退出程序')
        self.exit_act.triggered.connect(self.close)

        # 创建编辑菜单的动作
        self.rotate90_act = QAction("旋转 90°", self)
        self.rotate90_act.setStatusTip('顺时针旋转图像 90°')
        self.rotate90_act.triggered.connect(self.rotateImage90)

        self.rotate180_act = QAction("旋转 180°", self)
        self.rotate180_act.setStatusTip('顺时针旋转图像 180°')
        self.rotate180_act.triggered.connect(self.rotateImage180)

        self.flip_hor_act = QAction("水平翻转", self)
        self.flip_hor_act.setStatusTip('沿水平轴翻转图像')
        self.flip_hor_act.triggered.connect(self.flipImageHorizontal)

        self.flip_ver_act = QAction("垂直翻转", self)
        self.flip_ver_act.setStatusTip('沿垂直轴翻转图像')
        self.flip_ver_act.triggered.connect(self.flipImageVertical)

        self.resize_act = QAction("缩小一半", self)
        self.resize_act.setStatusTip('将图像缩小到原始大小的一半')
        self.resize_act.triggered.connect(self.resizeImageHalf)

        self.clear_act = QAction(QIcon('images/clear.png'), "清除图像", self)
        self.clear_act.setShortcut("Ctrl+D")
        self.clear_act.setStatusTip('清除当前图像')
        self.clear_act.triggered.connect(self.clearImage)

        # 创建菜单栏
        menu_bar = self.menuBar()
        menu_bar.setNativeMenuBar(False)

        # 创建文件菜单并添加动作
        file_menu = menu_bar.addMenu('文件')
        file_menu.addAction(self.open_act)
        file_menu.addAction(self.save_act)
        file_menu.addSeparator()
        file_menu.addAction(self.print_act)
        file_menu.addSeparator()
        file_menu.addAction(self.exit_act)

        # 创建编辑菜单并添加动作
        edit_menu = menu_bar.addMenu('编辑')
        edit_menu.addAction(self.rotate90_act)
        edit_menu.addAction(self.rotate180_act)
        edit_menu.addSeparator()
        edit_menu.addAction(self.flip_hor_act)
        edit_menu.addAction(self.flip_ver_act)
        edit_menu.addSeparator()
        edit_menu.addAction(self.resize_act)
        edit_menu.addSeparator()
        edit_menu.addAction(self.clear_act)

        # 创建查看菜单并添加动作
        view_menu = menu_bar.addMenu('查看')
        view_menu.addAction(self.toggle_dock_tools_act)

        # 在状态栏中显示有关工具、菜单和查看的信息
        self.setStatusBar(QStatusBar(self))

    def createToolBar(self):
        """
        创建照片编辑器 GUI 的工具栏
        """
        tool_bar = QToolBar("照片编辑器工具栏")
        tool_bar.setIconSize(QSize(24,24))
        self.addToolBar(tool_bar)

        # 将动作添加到工具栏
        tool_bar.addAction(self.open_act)
        tool_bar.addAction(self.save_act)
        tool_bar.addAction(self.print_act)
        tool_bar.addAction(self.clear_act)
        tool_bar.addSeparator()
        tool_bar.addAction(self.exit_act)

    def createToolsDockWidget(self):
        """
        使用“查看”->“编辑图像工具”菜单并点击停靠部件的开启或关闭。
        工具停靠部件可以放置在主窗口的左侧或右侧。
        """
        # 设置 QDockWidget
        self.dock_tools_view = QDockWidget()
        self.dock_tools_view.setWindowTitle("编辑图像工具")
        self.dock_tools_view.setAllowedAreas(Qt.LeftDockWidgetArea |
                                             Qt.RightDockWidgetArea)

        # 创建容器 QWidget 来容纳停靠部件内的所有小部件
        self.tools_contents = QWidget()

        # 创建工具按钮
        self.rotate90 = QPushButton("旋转 90°")
        self.rotate90.setMinimumSize(QSize(130, 40))
        self.rotate90.setStatusTip('顺时针旋转图像 90°')
        self.rotate90.clicked.connect(self.rotateImage90)

        self.rotate180 = QPushButton("旋转 180°")
        self.rotate180.setMinimumSize(QSize(130, 40))
        self.rotate180.setStatusTip('顺时针旋转图像 180°')
        self.rotate180.clicked.connect(self.rotateImage180)

        self.flip_horizontal = QPushButton("水平翻转")
        self.flip_horizontal.setMinimumSize(QSize(130, 40))
        self.flip_horizontal.setStatusTip('沿水平轴翻转图像')
        self.flip_horizontal.clicked.connect(self.flipImageHorizontal)

        self.flip_vertical = QPushButton("垂直翻转")
        self.flip_vertical.setMinimumSize(QSize(130, 40))
        self.flip_vertical.setStatusTip('沿垂直轴翻转图像')
        self.flip_vertical.clicked.connect(self.flipImageVertical)

        self.resize_half = QPushButton("缩小一半")
        self.resize_half.setMinimumSize(QSize(130, 40))
        self.resize_half.setStatusTip('将图像缩小到原始大小的一半')
        self.resize_half.clicked.connect(self.resizeImageHalf)

        # 设置垂直布局来包含所有按钮
        dock_v_box = QVBoxLayout()
        dock_v_box.addWidget(self.rotate90)
        dock_v_box.addWidget(self.rotate180)
        dock_v_box.addStretch(1)
        dock_v_box.addWidget(self.flip_horizontal)
        dock_v_box.addWidget(self.flip_vertical)
        dock_v_box.addStretch(1)
        dock_v_box.addWidget(self.resize_half)
        dock_v_box.addStretch(6)

        # 设置 QWidget 的主布局，tools_contents，
        # 然后设置停靠部件的主小部件
        self.tools_contents.setLayout(dock_v_box)
        self.dock_tools_view.setWidget(self.tools_contents)

        # 设置停靠部件的初始位置
        self.addDockWidget(Qt.RightDockWidgetArea, self.dock_tools_view)

        # 处理停靠部件的可见性
        self.toggle_dock_tools_act = self.dock_tools_view.toggleViewAction()

    def photoEditorWidgets(self):
        """
        设置照片编辑器 GUI 小部件的实例
        """
        self.image = QPixmap()
        self.image_label = QLabel()
        self.image_label.setAlignment(Qt.AlignCenter)
        # 使用 setSizePolicy 指定小部件可以如何调整大小，水平方向和垂直方向。在这里，图像将水平拉伸，但不会垂直拉伸。
        self.image_label.setSizePolicy(QSizePolicy.Expanding, QSizePolicy.Ignored)
        self.setCentralWidget(self.image_label)

    def openImage(self):
        """
        打开图像文件并在标签小部件中显示其内容。
        如果无法打开图像，则显示错误消息。
        """
        image_file, _ = QFileDialog.getOpenFileName(self, "打开图像", "",
            "JPG 文件 (*.jpeg *.jpg );;PNG 文件 (*.png);;位图文件 (*.bmp);;\
            GIF 文件 (*.gif)")
        if image_file:
            self.image = QPixmap(image_file)
            self.image_label.setPixmap(self.image.scaled(self.image_label.size(),
                Qt.KeepAspectRatio, Qt.SmoothTransformation))
        else:
            QMessageBox.information(self, "错误",
                "无法打开图像。", QMessageBox.Ok)
        self.print_act.setEnabled(True)

    def saveImage(self):
        """
        保存图像。
        如果无法保存图像，则显示错误消息。
        """
        image_file, _ = QFileDialog.getSaveFileName(self, "保存图像", "",
            "JPG 文件 (*.jpeg *.jpg );;PNG 文件 (*.png);;位图文件 (*.bmp);;\
            GIF 文件 (*.gif)")
        if image_file and self.image.isNull() == False:
            self.image.save(image_file)
        else:
            QMessageBox.information(self, "错误",
                "无法保存图像。", QMessageBox.Ok)

    def printImage(self):
        """
        打印图像。
        """
        # 创建打印机对象并打印由平台定义的输出。
        # 程序正在运行的平台上。
        # QPrinter.NativeFormat 是默认值
        printer = QPrinter()
        printer.setOutputFormat(QPrinter.NativeFormat)

        # 创建打印机对话框以配置打印机
        print_dialog = QPrintDialog(printer)

        # 如果用户接受对话框，开始打印
        if (print_dialog.exec_() == QPrintDialog.Accepted):
            # 使用 QPainter 输出 PDF 文件
            painter = QPainter()
            # 开始绘画设备
            painter.begin(printer)
            # 设置 QRect 来保存 painter 的当前视口，即
            # image_label
            rect = QRect(painter.viewport())
            # 获取 image_label 的大小并使用它来设置视口的大小
            # 使用它来设置视口的大小
            size = QSize(self.image_label.pixmap().size())
            size.scale(rect.size(), Qt.KeepAspectRatio)
            painter.setViewport(rect.x(), rect.y(), size.width(), size.height())
            painter.setWindow(self.image_label.pixmap().rect())
            # 缩放 image_label 以适应 rect 源 (0, 0)
            painter.drawPixmap(0, 0, self.image_label.pixmap())
            # 结束绘画
            painter.end()

    def clearImage(self):
        """
        清除 QLabel 小部件中的当前图像
        """
        self.image_label.clear()
        self.image = QPixmap() # 重置 pixmap 以使 isNull() = True

    def rotateImage90(self):
        """
        顺时针旋转图像 90°
        """
        if self.image.isNull() == False:
            transform90 = QTransform().rotate(90)
            pixmap = QPixmap(self.image)
            rotated = pixmap.transformed(transform90, mode=Qt.SmoothTransformation)
            self.image_label.setPixmap(rotated.scaled(self.image_label.size(),
                Qt.KeepAspectRatio, Qt.SmoothTransformation))
            self.image = QPixmap(rotated)
            self.image_label.repaint() # 重新绘制子小部件
        else:
            # 没有图像可以旋转
            pass

    def rotateImage180(self):
        """
        顺时针旋转图像 180°
        """
        if self.image.isNull() == False:
            transform180 = QTransform().rotate(180)
            pixmap = QPixmap(self.image)
            rotated = pixmap.transformed(transform180, mode=Qt.SmoothTransformation)
            self.image_label.setPixmap(rotated.scaled(self.image_label.size(),
                Qt.KeepAspectRatio, Qt.SmoothTransformation))
            # 为了保持可以旋转图像，将旋转后的图像设置为 self.image
            self.image = QPixmap(rotated)
            self.image_label.repaint() # 重新绘制子小部件
        else:
            # 没有图像可以旋转
            pass

    def flipImageHorizontal(self):
        """
        沿水平轴镜像图像
        """
        if self.image.isNull() == False:
            flip_h = QTransform().scale(-1, 1)
            pixmap = QPixmap(self.image)
            flipped = pixmap.transformed(flip_h)
            self.image_label.setPixmap(flipped.scaled(self.image_label.size(),
                Qt.KeepAspectRatio, Qt.SmoothTransformation))
            self.image = QPixmap(flipped)
            self.image_label.repaint()
        else:
            # 没有图像可以翻转
            pass

    def flipImageVertical(self):
        """
        沿垂直轴镜像图像
        """
        if self.image.isNull() == False:
            flip_v = QTransform().scale(1, -1)
            pixmap = QPixmap(self.image)
            flipped = pixmap.transformed(flip_v)
            self.image_label.setPixmap(flipped.scaled(self.image_label.size(),
                Qt.KeepAspectRatio, Qt.SmoothTransformation))
            self.image = QPixmap(flipped)
            self.image_label.repaint()
        else:
            # 没有图像可以翻转
            pass

    def resizeImageHalf(self):
        """
        将图像调整到当前大小的一半。
        """
        if self.image.isNull() == False:
            resize = QTransform().scale(0.5, 0.5)
            pixmap = QPixmap(self.image)
            resized = pixmap.transformed(resize)
            self.image_label.setPixmap(resized.scaled(self.image_label.size(),
                Qt.KeepAspectRatio, Qt.SmoothTransformation))
            self.image = QPixmap(resized)
            self.image_label.repaint()
        else:
            # 没有图像可以调整大小
            pass

    def centerMainWindow(self):
        """
        使用 QDesktopWidget 类访问有关屏幕的信息
        并使用它来居中应用程序窗口。
        """
        desktop = QDesktopWidget().screenGeometry()
        screen_width = desktop.width()
        screen_height = desktop.height()
        self.move((screen_width - self.width()) / 2, (screen_height - self.height()) / 2)
```

## 运行程序

```python
if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setAttribute(Qt.AA_DontShowIconsInMenus, True)
    window = PhotoEditor()
    sys.exit(app.exec_())
```

Listing 5-5
照片编辑器代码

一旦完成，你的应用程序应该看起来与图 5-12 中的类似。

### 说明

照片编辑应用程序从不同的模块导入了一系列新类。从 `QtWidgets` 中有两个新类，`QDesktopWidget` 和 `QSizePolicy`。`QDesktopWidget` 类用于访问您计算机上的屏幕信息。我们稍后会使用它来学习如何将 GUI 居中在您的桌面上。`QSizePolicy` 类用于调整小部件的大小。

从 `QtGui` 模块中，我们使用 `QPixmap` 处理图像，`QTransform` 对图像进行变换，以及 `QPainter`，它对绘图、绘画和打印非常有用。

`QRect` 来自 `QtCore`，用于创建矩形。这将在 `printImage()` 方法中使用。

`QPrintSupport` 模块及其类提供了跨平台支持，用于访问打印机和打印文档。

窗口的初始化与之前类似，但这次使用 `setFixedSize()` 方法设置窗口的几何形状，使其不能调整大小。

所有菜单、操作、图标和状态提示都是在 `createMenu()` 方法中创建的。需要注意的是，在这个应用程序中，只有工具栏显示图标，而不是在菜单中。这是通过以下方式设置的：

```
app.setAttribute(Qt.AA_DontShowIconsInMenus, True)
```

`文件` 菜单包含 `打开`、`保存`、`打印` 和 `退出` 操作。将 `print_act` 的 `setEnabled()` 方法设置为 `False` 显示一个禁用的菜单项和图标在工具栏中。`print_act` 只在 `openImage()` 方法中打开图像后变为启用。

#### 在 PyQt 中处理图像

`编辑` 菜单包含旋转、翻转、调整大小和清除图像的工具。

```
self.image = QPixmap(image_file)
self.image_label.setPixmap(self.image.scaled(self.image_label.size(), Qt.KeepAspectRatio, Qt.SmoothTransformation))
```

当使用 `QFileDialog` 打开图像文件时，我们使用该图像创建一个 `QPixmap` 对象，然后对 `image_label` 调用 `setPixmap()` 来缩放并设置图像在 `QLabel` 小部件中。最后，将标签设置为主窗口中的中央小部件，并根据 `setSizePolicy()` 方法中的参数进行调整大小。Pixmap 和其他处理图像的类将在第 9 章中进一步介绍。

`QTransform` 类提供了一些方法来在图像上使用变换。照片编辑应用程序提供了五个用于操作图像的操作：翻转 90°、翻转 180°、水平翻转、垂直翻转和调整大小一半。图 5-16 显示了一个图像被旋转 90° 的示例。

`编辑` 菜单中的工具也可以位于工具栏中。相反，它们被放置在一个包含不同操作的推按钮的停靠小部件中，作为如何创建停靠小部件的示例。停靠小部件也可以在 `视图` 菜单中切换开和关。要处理当停靠小部件在菜单中被选中或取消选中，或者如果用户使用关闭按钮关闭了停靠小部件时的情况，请使用 `QDockWidget` 方法 `toggleViewAction()`。

![../images/490796_1_En_5_Chapter/490796_1_En_5_Fig16_HTML.jpg](img/490796_1_En_5_Fig16_HTML.jpg)

图 5-16

照片编辑 GUI 中 90° 旋转的示例。图像被水平拉伸以适应主窗口

#### `QPrinter` 类

如果您需要为您的应用程序创建打印方法，照片编辑程序包含一个从 Qt 文档网站采用的函数.^(¹)

查看代码和注释，了解如何使用 `QPrinter` 类设置打印机，并使用 `QPainter` 设置要打印的 PDF 文件。

#### 将 GUI 应用程序居中到您的桌面上

以下代码片段显示了如何使用 `QDesktopWidget` 类来获取您正在使用的屏幕信息，以便在应用程序启动时将小部件居中在屏幕上：

```
desktop = QDesktopWidget().screenGeometry() # 创建 QDesktopWidget
screen_width = desktop.width() # 获取屏幕宽度
screen_height = desktop.height() # 获取屏幕高度
# 使用绝对定位将 GUI 放置在屏幕中心
self.move((screen_width - self.width()) / 2, (screen_height - self.height()) / 2)
```

### 摘要

通过向您展示一些具有工作菜单的实际程序示例，我的希望是您可以看到为了制作一个单一的应用程序，需要多少个类协同工作。本章中的示例远非可以用菜单完成的所有事情。还有许多其他方法可以组织您自己的项目中的操作和小部件，包括上下文菜单（通常称为弹出菜单）、带有 `QToolBox` 类的选项卡小部件、使用 `QStackedWidget` 类的堆叠小部件，等等。

第 5 章重点介绍了 `QMainWindow` 类，以便轻松地将菜单集成到 GUI 中。菜单栏由几个菜单组成，每个菜单都分解为几个命令。这些命令中的每一个本身也可以是可复选的，甚至是子菜单。工具栏通常由允许用户更容易找到命令的图标组成。`QDockWidget` 类创建可移动和浮动的小部件，可以用来存放许多不同的工具、小部件或命令。最后，从 `QStatusBar` 类创建的状态栏为每个菜单项提供了进一步文本信息的空间。

充当所有不同功能粘合剂并跟踪它们是否被触发的类是 `QAction` 类。`QAction` 类管理这些操作，以确保无论操作是从菜单、工具栏还是从快捷键触发的，应用程序都可以执行下一个适当的操作。

在第 6 章中，我们将了解如何使用样式表修改小部件的外观，并了解如何在 PyQt 中创建自定义信号。

脚注 1