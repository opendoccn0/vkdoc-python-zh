# 8. 与剪贴板一起工作

GUI 的一大优点是能够创建可以与您的系统和应用程序进行视觉交互的程序。前面的章节展示了如何使用对话框打开和保存文件到您的计算机，更改字体或颜色，以及将图像发送到打印机。在第 8 章中，您将了解如何使用剪贴板和拖放功能进一步扩展您程序的功能。

**剪贴板**是您计算机内存中的一个位置，用于临时存储从应用程序复制或剪切的数据。剪贴板可以存储多种不同类型的数据，包括文本、图像、GIF 等。存储在系统剪贴板上的信息可以粘贴到其他应用程序，只要它知道如何处理存储在剪贴板中的数据类型。

`QClipboard` 是一个 PyQt 类，用于与您的系统剪贴板交互，允许您在 GUI 之间复制和粘贴。

第 8 章介绍了以下内容：

*   `QClipboard` 和 `QMimeData` 类

*   PyQt 中的拖放系统

*   用于显示基于项的列表的 `QListWidget` 类

## The QClipboard Class

`QClipboard` 类使您的系统剪贴板可用，以便您可以在应用程序之间复制和粘贴数据，例如文本、图像和 HTML 文本。Qt 小部件，如 `QLineEdit`、`QTextEdit` 和 `QListWidget`，可以用于操作文本信息，支持使用剪贴板。如果您想将剪贴板中的图像粘贴到应用程序中，请确保使用支持图形的控件，如 `QLabel`。

在 PyQt 中包含剪贴板非常简单。为了在应用程序中访问 `QClipboard` 对象，通过以下方式创建剪贴板的实例：

```python
clipboard = QApplication.clipboard()
```

要查看检索已复制到剪贴板的图像的一种方法，请查看以下代码：

```python
self.label = QLabel() # 创建用于保存图像的标签
self.clipboard = QApplication.clipboard() # 创建 cb 对象
self.label.setPixmap(self.clipboard.pixmap())
```

文本或 HTML 文本的过程类似。另一种获取数据的方法是使用 `QMimeData` 类，这将在本例的“说明”部分中介绍。

使用 PyQt 构建的应用程序与系统之间发生的事件由 `QApplication` 处理。`clipboard` 使您能够在应用程序中发送或接收数据。这意味着您不仅可以从其他程序获取数据，还可以将其发送出去。然而，剪贴板一次只能保存一个对象。因此，如果您将图像复制到剪贴板，然后再复制文本，则只有文本将可用，图像将被删除。

在列表 8-1 中，您将看到如何设置剪贴板，并在从另一个窗口复制文本后能够可视化其内容。

```python
# clipboard_ex.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QMainWindow, QPushButton, QTextEdit, QDockWidget, QVBoxLayout, QFrame)
from PyQt5.QtCore import Qt, QSize

class ClipboardEx(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上
        """
        self.setMinimumSize(QSize(500, 300))
        self.setWindowTitle("Clipboard Example")
        self.central_widget = QTextEdit()
        self.setCentralWidget(self.central_widget)
        self.createClipboard()
        self.show()

    def createClipboard(self):
        """
        设置剪贴板和浮动窗口小部件以显示剪贴板中的文本。
        """
        # 创建浮动窗口小部件
        clipboard_dock = QDockWidget()
        clipboard_dock.setWindowTitle("Display Clipboard Contents")
        clipboard_dock.setAllowedAreas(Qt.TopDockWidgetArea)
        dock_frame = QFrame()
        self.cb_text = QTextEdit()
        paste_button = QPushButton("Paste")
        paste_button.clicked.connect(self.pasteText)
        dock_v_box = QVBoxLayout()
        dock_v_box.addWidget(self.cb_text)
        dock_v_box.addWidget(paste_button)
        # 设置浮动窗口小部件的主布局，
        # 然后设置浮动窗口小部件的主控件
        dock_frame.setLayout(dock_v_box)
        clipboard_dock.setWidget(dock_frame)
        # 设置浮动窗口小部件的初始位置
        self.addDockWidget(Qt.TopDockWidgetArea, clipboard_dock)
        # 创建剪贴板的实例
        self.clipboard = QApplication.clipboard()
        self.clipboard.dataChanged.connect(self.copyFromClipboard)

    def copyFromClipboard(self):
        """
        获取系统剪贴板的内容。
        """
        mime_data = self.clipboard.mimeData()
        if mime_data.hasText():
            self.cb_text.setText(mime_data.text())
            #self.cb_text.repaint() # 如果文本未更新，取消注释

    def pasteText(self):
        """
        如果按钮被点击，则从剪贴板粘贴文本。
        """
        self.central_widget.paste()
        #self.central_widget.repaint() # 如果文本未更新，取消注释

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = ClipboardEx()
    sys.exit(app.exec_())
```

完成的应用程序可以在图 8-1 中看到。顶部的文本编辑小部件显示剪贴板的当前内容。然后用户可以将它粘贴到主窗口中，即底部的文本编辑小部件。

![../images/490796_1_En_8_Chapter/490796_1_En_8_Fig1_HTML.jpg](img/490796_1_En_8_Fig1_HTML.jpg)

图 8-1

允许用户在顶部浮动窗口小部件中查看剪贴板内容的示例 GUI

### 说明

在某些应用程序中，您可能实际上希望在将内容粘贴到主窗口之前在单独的窗口中查看剪贴板的内容。浮动窗口小部件，特别是可以独立于主窗口浮动的窗口小部件，是作为剪贴板管理器的完美选择。

在导入类和设置窗口之后，我们将主窗口的 `central_widget` 设置为 `QTextEdit` 小部件。中央小部件是我们将编辑从剪贴板粘贴的文本的地方。

`clipboard_dock` 小部件被设置成可以浮动或附加到主窗口的顶部。我们需要使用 `QFrame` 容器来容纳 `cb_text` 和 `paste_button` 小部件。如果从另一个应用程序复制了新文本，则 `cb_text` 将显示文本。如果用户想要保留文本，则可以将它粘贴到 `central_widget`。

使用单行，PyQt 使将剪贴板包含在应用程序中变得简单。

```python
self.clipboard = QApplication.clipboard() # 创建剪贴板对象
self.clipboard.dataChanged.connect(self.copyFromClipboard)
```

`dataChanged()` 方法在剪贴板内容发生变化时发出信号。如果发生更改，则使用 `copyFromClipboard()` 方法更新 `cb_text` 小部件以显示新的剪贴板文本。要检查剪贴板中存储的数据类型，我们使用 `QMimeData` 类。

`QMimeData` 类用于 PyQt 中的剪贴板和拖放系统，后者将在本章后面介绍。多用途互联网邮件扩展 (MIME) 格式不仅支持文本，还支持 HTML、URL、图像和颜色数据。从 `QMimeData` 类创建的对象确保信息可以在应用程序之间以及同一应用程序中的对象之间安全地移动。

```python
mime_data = self.clipboard.mimeData()
```

`mimeData()` 方法返回有关当前剪贴板中数据的信息。要检查对象是否可以返回纯文本，我们使用 `hasText()` 方法。如果数据是文本，则使用 `mime_data.text()` 获取文本，并使用 `setText()` 将文本设置为 `QTextEdit` 小部件。类似的过程也用于使用 `QMimeData` 访问其他类型的数据。

最后，在 `pasteText()` 中调用 `QTextEdit` 的 `paste()` 方法以获取剪贴板中的文本，如果按钮被按下。使用 `repaint()` 方法强制小部件的文本更新。

## 项目 8.1 – 粘贴便签 GUI

有时您有一个想法、一个笔记或一些您需要快速记下的信息。也许您需要提醒自己一个约会，并需要给自己记一个笔记。您只需要一个小巧、临时，甚至可能是彩色的区域来帮助您构思和组织这些想法。便签纸是这些用途的完美选择。

便签纸 GUI，如图 8-2 所示，允许您打开任意数量的窗口。您可以单独编辑每个便签的文本，更改便签的颜色，还可以从剪贴板粘贴文本。此项目演示了剪贴板类的实际用途，并作为如果您选择构建自己的便签纸应用程序的基础。

![../images/490796_1_En_8_Chapter/490796_1_En_8_Fig2_HTML.jpg](img/490796_1_En_8_Fig2_HTML.jpg)

图 8-2 便签纸 GUI

## 粘贴笔记 GUI 解决方案

粘贴笔记 GUI 相对简单，由一个 `QTextEdit` 小部件组成，该小部件作为主窗口的中心小部件（见列表 8-2）。菜单系统允许您创建一个新的笔记、清除文本编辑器中的文本、退出应用程序、更改背景颜色以及从剪贴板粘贴文本。

```python
# stickynotes.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QMainWindow, QAction, QTextEdit)
from PyQt5.QtCore import QSize

class StickyNotes(QMainWindow):
    # 静态变量
    note_id = 1
    notes = []

    def __init__(self, note_ref=str()):
        super().__init__()
        self.note_ref = note_ref
        StickyNotes.notes.append(self)
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上
        """
        self.setMinimumSize(QSize(250, 250))
        self.setWindowTitle("8.1 - 粘贴笔记 GUI")
        self.central_widget = QTextEdit()
        self.setCentralWidget(self.central_widget)
        self.createMenu()
        self.createClipboard()
        self.show()

    def createMenu(self):
        """
        创建简单的菜单栏和菜单操作
        """
        # 为文件菜单创建操作
        self.new_note_act = QAction('新建笔记', self)
        self.new_note_act.setShortcut('Ctrl+N')
        self.new_note_act.triggered.connect(self.newNote)

        self.close_act = QAction('清除', self)
        self.close_act.setShortcut('Ctrl+W')
        self.close_act.triggered.connect(self.clearNote)

        self.quit_act = QAction('退出', self)
        self.quit_act.setShortcut('Ctrl+Q')
        self.quit_act.triggered.connect(self.close)

        # 为颜色菜单创建操作
        self.yellow_act = QAction('黄色', self)
        self.yellow_act.triggered.connect(lambda: self.changeBackground(self.yellow_act.text()))

        self.blue_act = QAction('蓝色', self)
        self.blue_act.triggered.connect(lambda: self.changeBackground(self.blue_act.text()))

        self.green_act = QAction('绿色', self)
        self.green_act.triggered.connect(lambda: self.changeBackground(self.green_act.text()))

        # 为粘贴菜单创建操作
        self.paste_act = QAction('粘贴', self)
        self.paste_act.setShortcut('Ctrl+V')
        self.paste_act.triggered.connect(self.pasteToClipboard)

        # 创建菜单栏
        menu_bar = self.menuBar()
        menu_bar.setNativeMenuBar(False) # 取消注释以在 MacOS 上显示菜单

        # 创建文件菜单并添加操作
        file_menu = menu_bar.addMenu('文件')
        file_menu.addAction(self.new_note_act)
        file_menu.addAction(self.close_act)
        file_menu.addAction(self.quit_act)

        # 创建颜色菜单并添加操作
        file_menu = menu_bar.addMenu('颜色')
        file_menu.addAction(self.yellow_act)
        file_menu.addAction(self.blue_act)
        file_menu.addAction(self.green_act)

        # 创建粘贴菜单并添加操作
        file_menu = menu_bar.addMenu('粘贴')
        file_menu.addAction(self.paste_act)

    def createClipboard(self):
        """
        设置剪贴板。
        """
        self.clipboard = QApplication.clipboard()
        self.clipboard.dataChanged.connect(self.copyToClipboard)

    def newNote(self):
        """
        创建 StickyNotes 类的实例。
        """
        self.note_ref = str("note_%d" % StickyNotes.note_id)
        StickyNotes().show()
        StickyNotes.note_id += 1

    def clearNote(self):
        """
        删除当前笔记的文本。
        """
        self.central_widget.clear()

    def copyToClipboard(self):
        """
        获取系统剪贴板的全部内容。
        """
        return self.clipboard.text()

    def pasteToClipboard(self):
        """
        获取系统剪贴板的内容并将其粘贴到笔记中。
        """
        text = self.copyToClipboard()
        self.central_widget.insertPlainText(text + '\n')

    def changeBackground(self, color_text):
        """
        更改笔记的背景颜色。
        """
        if color_text == "Yellow":
            self.central_widget.setStyleSheet("background-color: rgb(248, 253, 145)")
        elif color_text == "Blue":
            self.central_widget.setStyleSheet("background-color: rgb(145, 253, 251)")
        elif color_text == "Green":
            self.central_widget.setStyleSheet("background-color: rgb(148, 253, 145)")

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = StickyNotes()
    sys.exit(app.exec_())
```

列表 8-2 粘贴笔记 GUI 的代码

完成的项目可以在图 8-2 中看到。

### 说明

粘贴笔记 GUI 是一个很好的项目，可以介绍**单文档界面**（**SDI**）的概念。SDI 是一种将 GUI 组织成独立处理的单个窗口的方法。尽管粘贴笔记应用程序允许您同时创建多个 GUI 实例，但每个窗口都是独立的，与其他窗口无关。与之形成对比的是**多文档界面**（**MDI**），其中单个父窗口包含并控制多个嵌套的子窗口。MDI 的一个例子可以在第 12 章中找到。

我们为 GUI 创建了`StickyNotes`类，并首先包含了两个静态变量，`note_id`，用于为每个新窗口提供一个唯一的名称，以及`notes`，通过将它们附加到一个列表中来跟踪许多不同的窗口。静态变量由类的所有实例共享。

菜单系统设置与之前章节类似。`颜色`菜单允许用户为每个笔记选择一个背景颜色。如果用户想要将文本从剪贴板粘贴到小部件中，他们可以使用`粘贴`菜单项或热键`Ctrl+V`。

让我们看看不同的类方法。`clipboard`对象在`createClipboard()`中使用`dataChanged()`信号创建和更新。每个新笔记在创建时都会根据当前的`note_id`值获得一个新的名称`note_ref`。其他函数允许您与文本和剪贴板交互或编辑`central_widget`的背景颜色。

## PyQt 中的拖放操作

拖放机制允许用户通过选择项目，例如图标或图像，并将它们移动到另一个窗口或另一个对象上来在 GUI 中执行任务。PyQt 还使得在应用程序中包含这种行为变得非常简单。为了允许小部件具有拖放功能，您只需将它们的`setAcceptDrops()`和`setDragEnabled()`属性设置为`True`。

启用拖放功能后，您可以在 PyQt 中将项目从一个文本编辑器、列表或表格对象移动到另一个对象。`QMimeData`也可以用来处理自定义数据类型。

列表 8-3 说明了如何在同一 GUI 窗口中的两个`QListWidget`对象之间拖放图标。

```python
# drag_drop.py
# 导入必要的模块
import sys, os
from PyQt5.QtWidgets import (QApplication, QWidget, QListWidget, QLabel, QGridLayout, QListWidgetItem)
from PyQt5.QtCore import QSize
from PyQt5.QtGui import QIcon

class DragAndDropGUI(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并在屏幕上显示其内容
        """
        self.setGeometry(100, 100, 500, 300)
        self.setWindowTitle("拖放示例")
        self.setupWidgets()
        self.show()

    def setupWidgets(self):
        """
        在窗口中创建和排列小部件
        """
        icon_label = QLabel("ICONS", self)
        icon_widget = QListWidget()
        icon_widget.setAcceptDrops(True)
        icon_widget.setDragEnabled(True)
        icon_widget.setViewMode(QListWidget.IconMode)

        image_path = "images"
        for img in os.listdir(image_path):
            list_item = QListWidgetItem()
            list_item.setText(img.split(".")[0])
            list_item.setIcon(QIcon(os.path.join(image_path,
                                "{0}").format(img)))
            icon_widget.setIconSize(QSize(50, 50))
            icon_widget.addItem(list_item)

        list_label = QLabel("列表", self)
        list_widget = QListWidget()
        list_widget.setAlternatingRowColors(True)
        list_widget.setAcceptDrops(True)
        list_widget.setDragEnabled(True)

        # 创建网格布局
        grid = QGridLayout()
        grid.addWidget(icon_label, 0, 0)
        grid.addWidget(list_label, 0, 1)
        grid.addWidget(icon_widget, 1, 0)
        grid.addWidget(list_widget, 1, 1)
        self.setLayout(grid)

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = DragAndDropGUI()
    sys.exit(app.exec_())
```

拖放 GUI 如图 8-3 所示。

![../images/490796_1_En_8_Chapter/490796_1_En_8_Fig3_HTML.jpg](img/490796_1_En_8_Fig3_HTML.jpg)

图 8-3

用于演示拖放的两个`QListWidget`对象

### 说明

创建了两个`QListWidget`类的实例，`icon_widget`和`list_widget`。`icon_widget`对象以`IconMode`显示对象，通过以下代码设置：

```python
icon_widget.setViewMode(QListWidget.IconMode)
```

`QListWidget`的默认设置以列表形式显示项目。要为`icon_widget`设置拖放功能，请调用`setAcceptDrops()`和`setDragEnabled()`方法。然后对`list_widget`重复此过程。

```python
icon_widget = QListWidget()
icon_widget.setAcceptDrops(True)
icon_widget.setDragEnabled(True)
```

当将加载到`icon_widget`中的图标之一拖放到`list_widget`上时，列表更新其内容以包含新项目。从一个`QListWidget`到另一个的拖放操作向该列表添加一个新项目。

下一节介绍了`QListWidget`类及其一些方法。

#### QListWidget 类

`QListWidget`类创建了一个具有基于项目的接口的小部件，这使得添加和删除项目变得简单。项目可以在小部件在代码中创建时添加，也可以稍后添加。`QListWidgetItem`类与`QListWidget`一起使用，作为可以与列表一起使用的项目。在前面的示例中，`list_item`创建了一个项目，包括要使用`addItem()`方法添加到列表中的文本和图标。

列表 8-4 简要说明了如何向`QListWidget`添加、插入、删除和清除所有项目。

# listwidget_ex.py

# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QListWidget, QPushButton, QHBoxLayout, QVBoxLayout, QListWidgetItem, QInputDialog)

class GroceryListGUI(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并在屏幕上显示其内容
        """
        self.setGeometry(100, 100, 400, 200)
        self.setWindowTitle("QListWidget 示例")
        self.setupWidgets()
        self.show()

    def setupWidgets(self):
        """
        在窗口中创建和排列小部件
        """
        self.list_widget = QListWidget()
        self.list_widget.setAlternatingRowColors(True)

        # 初始化 QlistWidget 并添加项目
        grocery_list = ["葡萄", "西兰花", "大蒜", "奶酪", "培根", "鸡蛋", "华夫饼", "米饭", "汽水"]
        for item in grocery_list:
            list_item = QListWidgetItem()
            list_item.setText(item)
            self.list_widget.addItem(list_item)

        # 创建按钮
        add_button = QPushButton("添加")
        add_button.clicked.connect(self.addListItem)

        insert_button = QPushButton("插入")
        insert_button.clicked.connect(self.insertItemInList)

        remove_button = QPushButton("删除")
        remove_button.clicked.connect(self.removeOneItem)

        clear_button = QPushButton("清除")
        clear_button.clicked.connect(self.list_widget.clear)

        # 创建布局
        right_v_box = QVBoxLayout()
        right_v_box.addWidget(add_button)
        right_v_box.addWidget(insert_button)
        right_v_box.addWidget(remove_button)
        right_v_box.addWidget(clear_button)

        left_h_box = QHBoxLayout()
        left_h_box.addWidget(self.list_widget)
        left_h_box.addLayout(right_v_box)

        self.setLayout(left_h_box)

    def addListItem(self):
        """
        向列表小部件添加单个项目。
        """
        text, ok = QInputDialog.getText(self, "新项目", "添加项目:")
        if ok and text != "":
            list_item = QListWidgetItem()
            list_item.setText(text)
            self.list_widget.addItem(list_item)

    def insertItemInList(self):
        """
        在列表小部件中插入单个项目到当前高亮行下方。
        """
        text, ok = QInputDialog.getText(self, "插入项目", "插入项目:")
        if ok and text != "":
            row = self.list_widget.currentRow()
            row = row + 1  # 选择当前行下面的行
            new_item = QListWidgetItem()
            new_item.setText(text)
            self.list_widget.insertItem(row, new_item)

    def removeOneItem(self):
        """
        从列表小部件中删除单个项目。
        """
        row = self.list_widget.currentRow()
        self.list_widget.takeItem(row)

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = GroceryListGUI()
    sys.exit(app.exec_())

Listing 8-4
使用 `QListWidget` 类管理列表中项目的示例

您的 GUI 应类似于图 8-4 中的 GUI。

![../images/490796_1_En_8_Chapter/490796_1_En_8_Fig4_HTML.jpg](img/490796_1_En_8_Fig4_HTML.jpg)

图 8-4

`QListWidget` 可用于显示库存中的对象或目录中的项目

### 说明

`QListWidget` 允许您管理在 GUI 窗口中显示的项目。为了交替行颜色，将`setAlternatingRowColors()`方法设置为`True`。

当程序开始时，`list_widget`对象使用列表中的项目进行填充。使用右侧的按钮，用户可以编辑列表项目。`GroceryListGUI`类中的每个方法都用于演示以下`QListWidget`方法：

*   `addItem()` – 向列表末尾添加项目
*   `insertItem()` – 在指定行插入项目
*   `takeItem()` – 从指定行删除项目
*   `clear()` – 从列表中删除所有项目

## 摘要

`QClipboard` 类允许 GUI 应用程序从系统剪贴板接收和发送数据。拖放是 GUI 可以利用的另一种功能，用于在小部件和其他程序之间传递数据。只需几行代码，拖放功能就可以很容易地包含到您的项目中。`QMimeData` 类处理剪贴板和拖放系统中的各种数据类型，确保正确的数据处理。

PyQt 中许多用于编辑文本的小部件已经包含了与剪贴板交互的能力，因此您通常不需要在程序中包含剪贴板的代码。

在下一章中，我们将看到如何将动画和图形实现到 PyQt 应用程序中，并学习如何创建自定义小部件。