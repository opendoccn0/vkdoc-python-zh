# 7. 使用 Qt Designer 创建 GUI

前几章重点介绍了如何使用 PyQt 手动编码 GUI。这样做是为了让您更好地理解创建简单应用程序所使用的代码和过程。第 2 章和第 3 章向您展示了如何从头开始创建自己的 GUI。在第 4 章中，您学习了布局以及如何通过编码来排列小部件。在第 5 章中，您学习了如何创建带有菜单和工具栏的应用程序，在第 6 章中学习了如何设置它们的样式。

虽然自己设置和排列 GUI 可以让您对设计过程有更多的控制，但并非每个人都需要或想要花费时间这样做。幸运的是，Qt 提供了一个用于设置布局和设计主窗口、小部件或对话框的出色应用程序。`Qt Designer` 是一个图形界面，其中包含用于构建 GUI 的 Qt 小部件和其他工具。使用 `Qt Designer` 应用程序的拖放界面，您可以创建和自定义自己的对话框、窗口和小部件。

您使用 `Qt Designer` 创建的小部件和其他应用程序将集成到编程代码中，使用 Qt 的信号和槽机制，这样您就可以轻松地将行为分配给小部件和图形元素。这意味着您不必将大部分时间都花在布局和设计上，而可以更快地开始编写应用程序的功能代码。

在第 7 章中，您将

*   了解 `Qt Designer` 用户界面

*   在 `Qt Designer` 中创建一个应用程序，包括如何设置布局、编辑对象属性、连接信号和槽以及生成 Python 代码

*   了解 `QFrame` 类用于包含其他小部件

*   介绍几个新的 Qt 类，包括 `QPalette` 和 `QIntValidator`

提示

有关下载和启动 `Qt Designer` 的更多信息（适用于 Windows、MacOS 和 Linux），请参阅附录 A。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig1_HTML.jpg](img/490796_1_En_7_Fig1_HTML.jpg)

图 7-1

`Qt Designer` 用户界面

提示

如果您使用的是独立的 `Qt Designer` 版本，则可以在 `设置` 中更改 `Qt Designer` 的配置。找到 `首选项` 菜单，在出现的对话框中，您可以将 `Qt Designer` 的外观从 `多顶层窗口` 用户界面更改为使用 `停靠窗口` 的用户界面。否则，多级布局仅在您使用 `Qt Creator` 时才可用，`Qt Creator` 是用于与 Qt 一起工作的集成开发环境（IDE）。

在您创建第一个应用程序之前，让我们了解图 7-1 中主窗口中显示的不同菜单、工具和模式。

### 探索 `Qt Designer` 的用户界面

当你第一次打开 `Qt Designer` 时，你会在窗口中央注意到一个标题为“新建表单”的对话框。这个对话框如图 7-2 所示。从这里，你可以选择创建主窗口、小部件或不同类型的对话框的模板。你还可以选择要添加到项目布局中的小部件类型。一旦选择了模板和应用程序的大小，就会出现一个空窗口，也称为“表单”，供你修改。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig2_HTML.jpg](img/490796_1_En_7_Fig2_HTML.jpg)

图 7-2

选择要构建的应用程序类型的“新建表单”对话框

在图 7-1 的主窗口顶部，你会注意到 `Qt Designer` 的菜单栏和工具栏，用于管理和编辑你的 GUI。在主窗口的左侧是“小部件框”浮动窗口，如图 7-3 所示，它提供了一个有组织的布局和小部件列表，可以拖放到 GUI 的所需位置。通过右键单击并打开各种上下文菜单，可以访问其他用于修改表单的功能。

另一个非常有用的浮动窗口是图 7-4 中显示的“属性编辑器”。可以使用“属性编辑器”更改窗口、小部件和布局的属性，例如对象名称、大小约束、状态提示等。添加到表单的每个小部件都将有自己的属性集以及从其他类继承的属性。要选择特定的小部件，你可以点击表单中的对象或“对象检查器”浮动窗口中的小部件名称。

“对象检查器”允许你查看当前正在使用的所有对象以及它们的层次布局。如图 7-5 所示，你可以看到“MainWindow”首先列出，然后是“centralwidget”及其所有小部件。如果你的表单还有一个菜单或工具栏，那么它们也会在“对象检查器”中列出，并列出它们对应的行为。

注意

你的 GUI 的主布局在“对象检查器”中不显示。如果未分配布局，则中央小部件或容器上会显示一个损坏的布局图标（一个带斜杠的红圈）。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig5_HTML.jpg](img/490796_1_En_7_Fig5_HTML.jpg)

图 7-5

对象检查器显示小部件、布局和菜单对象

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig4_HTML.jpg](img/490796_1_En_7_Fig4_HTML.jpg)

图 7-4

用于设置小部件属性的“属性编辑器”浮动窗口

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig3_HTML.jpg](img/490796_1_En_7_Fig3_HTML.jpg)

图 7-3

用于选择布局和小部件的“小部件框”浮动窗口

在 `Qt Designer` 中，还可以使用“信号/槽编辑器”创建、编辑和删除对象之间的信号和槽。你应该知道，尽管你可以连接信号和槽，但你并不总是能够完全配置你的小部件，有时你需要在代码中稍后自行完成。图 7-6 中显示了“信号/槽编辑器”。`Qt Designer` 还提供了一种连接小部件的编辑模式。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig6_HTML.jpg](img/490796_1_En_7_Fig6_HTML.jpg)

图 7-6

用于连接对象信号和槽的“信号/槽编辑器”

菜单、子菜单或工具栏中的项通过使用操作来分配命令。然后，可以将快捷键分配给这些操作，使它们可勾选，并执行更多操作。“操作编辑器”如图 7-7 所示，它为你提供了处理操作的方法。有关分配操作的更多信息，请参阅第 5 章。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig7_HTML.jpg](img/490796_1_En_7_Fig7_HTML.jpg)

图 7-7

用于管理菜单项操作的“操作编辑器”

最后，还有“资源浏览器”，它允许你指定和管理应用程序中需要使用的资源。这些资源可以包括图像和图标。“资源浏览器”浮动窗口如图 7-8 所示。

如果你需要添加资源，首先需要创建一个新的资源文件。为此，点击“资源浏览器”浮动窗口的左上角处的铅笔。这将打开一个类似于图 7-9 的“编辑资源”对话框。接下来，点击“创建新资源”按钮，导航到正确的目录，并为资源文件输入一个名称。文件将以 `.qrc` 扩展名保存，代表 Qt 资源集合，其中包含程序中使用的所有资源的列表。从这里，创建一个前缀来管理资源类型，并开始添加文件，如图像和图标。完成后，点击“确定”按钮，文件将被添加到“资源浏览器”。

要在代码中访问资源文件中的文件，请将“`:/`”追加到文件位置的起始处。例如，要使用 `new_file` 图标

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig9_HTML.jpg](img/490796_1_En_7_Fig9_HTML.jpg)

图 7-9

“编辑资源”对话框

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig8_HTML.jpg](img/490796_1_En_7_Fig8_HTML.jpg)

图 7-8

用于处理图像和图标等资源的“资源浏览器”

```
self.label.setPixmap(QtGui.QPixmap(":/icons/images/new_file.png"))
```

### `Qt Designer` 的编辑模式

在 `Qt Designer` 中，有四种不同的编辑模式，可以通过编辑菜单或从 `Qt Designer` 的工具栏访问。查看图 7-10 以帮助你在工具栏中定位小部件。

1.  `编辑小部件` – 小部件可以拖放到表单中，可以应用布局，并且可以在表单和“属性编辑器”中编辑对象。这是默认模式。

2.  `编辑信号/槽` – 连接小部件和布局的信号和槽。要创建连接，点击一个对象，将光标拖向将接收信号的对象。当鼠标光标移过它们时，可连接的项将被突出显示。创建连接后，释放鼠标按钮，此时将有一条带有箭头的线连接两个对象。然后配置信号和槽。使用“信号/槽编辑器”浮动窗口与编辑连接一起使用。

3.  `编辑伙伴` – 将 `QLabel` 小部件与输入小部件（如 `QLineEdit` 或 `QTextEdit`）的快捷键连接。输入小部件成为 `QLabel` 的“伙伴”。当用户输入标签的快捷键时，焦点将移动到输入小部件。

4.  `编辑标签顺序` – 设置按 `tab` 键时小部件接收焦点的顺序。这允许用户在不同的小部件之间导航，使应用程序更容易使用。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig10_HTML.jpg](img/490796_1_En_7_Fig10_HTML.jpg)

图 7-10

Qt Designer 的编辑模式（用红色突出显示）。（从左到右）编辑小部件、编辑信号/槽、编辑伙伴、编辑标签顺序

## 在 Qt Designer 中创建应用程序

在创建您的 GUI 窗口和小部件时，您可能需要在完成之前对应用程序进行一些细微的调整。幸运的是，您可以遵循一些步骤来简化构建过程。

1.  选择一个表单 – 在“新建表单”对话框（如图 7-2 所示）中，从可用的模板中选择，主窗口、小部件或对话框类型。您还可以添加和预览要包含在 GUI 中的小部件。

2.  在表单上排列对象 – 使用 Qt Designer 的拖放机制将小部件放置在表单上。然后为容器和主窗口分配布局。

3.  编辑对象的属性 – 在表单上单击对象，并在“属性编辑器”浮动窗口中编辑其功能。

4.  连接信号和槽 – 使用“信号/槽”编辑模式将信号链接到槽。

5.  预览您的 GUI – 在将其保存为具有 `.ui` 扩展名的 UI 文件之前，检查表单。

6.  创建和编辑 Python 代码 – 利用 `pyuic` 编译器将 UI 文件转换为可读和可编辑的 Python 代码。

以下项目将涵盖这些步骤，以及使用 Qt Designer 创建 GUI 的许多基本概念。

## 项目 7.1 – 键盘 GUI

为了帮助您开始使用 Qt Designer，本章的项目是一个简单的项目 – 键盘 GUI。键盘是一组按钮，带有数字、符号或字母，用作密码、电话号码等的输入设备。它们可以在许多设备上找到，例如计算器、手机和锁。图 7-11 显示了您将在本项目中创建的键盘 GUI。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig11_HTML.jpg](img/490796_1_En_7_Fig11_HTML.jpg)

图 7-11

键盘 GUI

## 键盘 GUI 解决方案

键盘应用程序由两个 Python 文件组成，`keypad_gui.py` 和 `keypad_main.py`。`keypad_gui.py` 包含使用 Qt Designer 创建的 UI 文件生成的所有 Python 代码。为了使用该代码，我们在单独的文件 `keypad_main.py` 中创建一个自定义类，以导入和设置 GUI。

键盘 GUI 由四个用于仅输入数字值的 `QLineEdit` 小部件、十二个 `QPushButton` 小部件和一个用于显示有关如何使用界面的信息的 `QLabel` 小部件组成。星号按钮允许用户清除当前输入，而井号按钮用于确认用户的四位输入。

此项目介绍了用于组织 Qt 小部件的 `QFrame` 容器。程序还利用嵌套布局来排列各种小部件和容器。

注意

以下 Python 代码（列表 7-1）是使用 `pyuic` 从 UI 文件生成的。它尚未更改。为了帮助您理解代码，列表 7-1 被分成几部分，并带有注释。

```
# keypad_gui.py
# 导入必要的模块
from PyQt5 import QtCore, QtGui, QtWidgets
class Ui_Keypad(object):
def setupUi(self, Keypad):
Keypad.setObjectName("Keypad")
Keypad.resize(302, 406)
Listing 7-1
从 keypad.ui 生成的键盘代码
```

从 `PyQt5` 导入模块并创建一个继承自 `QWidget`、`Keypad` 的类。该类 `Ui_Keypad` 的成员函数 `setupUi()` 用于在父小部件 `Keypad` 上构建小部件树。**小部件树**用于表示 UI 中小部件的组织。因此，`setupUi()` 方法根据我们用于创建它的小部件和连接以及从其父小部件继承的参数来组成 UI。

```
palette = QtGui.QPalette()
brush = QtGui.QBrush(QtGui.QColor(255, 255, 255))
brush.setStyle(QtCore.Qt.SolidPattern)
palette.setBrush(QtGui.QPalette.Active, QtGui.QPalette.Base, brush)
brush = QtGui.QBrush(QtGui.QColor(52, 48, 47))
brush.setStyle(QtCore.Qt.SolidPattern)
palette.setBrush(QtGui.QPalette.Active, QtGui.QPalette.Window, brush)
brush = QtGui.QBrush(QtGui.QColor(255, 255, 255))
brush.setStyle(QtCore.Qt.SolidPattern)
palette.setBrush(QtGui.QPalette.Inactive, QtGui.QPalette.Base, brush)
brush = QtGui.QBrush(QtGui.QColor(52, 48, 47))
brush.setStyle(QtCore.Qt.SolidPattern)
palette.setBrush(QtGui.QPalette.Inactive, QtGui.QPalette.Window, brush)
brush = QtGui.QBrush(QtGui.QColor(52, 48, 47))
brush.setStyle(QtCore.Qt.SolidPattern)
palette.setBrush(QtGui.QPalette.Disabled, QtGui.QPalette.Base, brush)
brush = QtGui.QBrush(QtGui.QColor(52, 48, 47))
brush.setStyle(QtCore.Qt.SolidPattern)
palette.setBrush(QtGui.QPalette.Disabled, QtGui.QPalette.Window, brush)
Keypad.setPalette(palette)
```

Qt 中的每个小部件都有一个调色板，其中包含有关它们如何在窗口中绘制的信息。`QPalette` 类包含每个小部件在三种可能状态之一（`Active`、`Inactive` 或 `Disabled`）期间的颜色组。前面的代码将主窗口的颜色更改为深灰色。如何在调色板中更改设置将在项目 7.1 的“说明”部分中介绍。您还可以在 Qt Designer 中创建样式表。

```
self.verticalLayout = QtWidgets.QVBoxLayout(Keypad)
self.verticalLayout.setObjectName("verticalLayout")
```

创建用于主窗口的垂直布局。

```
self.label = QtWidgets.QLabel(Keypad)
palette = QtGui.QPalette()
brush = QtGui.QBrush(QtGui.QColor(255, 255, 255))
brush.setStyle(QtCore.Qt.SolidPattern)
palette.setBrush(QtGui.QPalette.Active, QtGui.QPalette.WindowText, brush)
brush = QtGui.QBrush(QtGui.QColor(255, 255, 255))
brush.setStyle(QtCore.Qt.SolidPattern)
palette.setBrush(QtGui.QPalette.Inactive, QtGui.QPalette.WindowText, brush)
brush = QtGui.QBrush(QtGui.QColor(127, 127, 127))
brush.setStyle(QtCore.Qt.SolidPattern)
palette.setBrush(QtGui.QPalette.Disabled, QtGui.QPalette.WindowText, brush)
self.label.setPalette(palette)
font = QtGui.QFont()
font.setPointSize(20)
self.label.setFont(font)
self.label.setAlignment(QtCore.Qt.AlignCenter)
self.label.setObjectName("label")
self.verticalLayout.addWidget(self.label)
```

创建 `QLabel` 对象，修改其调色板设置，使字体颜色为浅灰色，并将标签添加到垂直布局中。

```
self.frame = QtWidgets.QFrame(Keypad)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Preferred, QtWidgets.QSizePolicy.Preferred)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(1)
sizePolicy.setHeightForWidth(self.frame.sizePolicy().hasHeightForWidth())
self.frame.setSizePolicy(sizePolicy)
self.frame.setFrameShape(QtWidgets.QFrame.NoFrame)
self.frame.setFrameShadow(QtWidgets.QFrame.Plain)
self.frame.setLineWidth(0)
self.frame.setObjectName("frame")
self.horizontalLayout = QtWidgets.QHBoxLayout(self.frame)
self.horizontalLayout.setObjectName("horizontalLayout")
```

第一个`QFrame`容器`frame`将包含四个`QLineEdit`小部件并使用水平布局。您可以使用`setFrameShape()`、`setFrameShadow()`和其他方法调整框架对象的样式。

```
self.line_edit1 = QtWidgets.QLineEdit(self.frame)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Expanding, QtWidgets.QSizePolicy.Expanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.line_edit1.sizePolicy().hasHeightForWidth())
self.line_edit1.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(30)
self.line_edit1.setFont(font)
self.line_edit1.setAlignment(QtCore.Qt.AlignCenter)
self.line_edit1.setObjectName("line_edit1")
self.horizontalLayout.addWidget(self.line_edit1)
self.line_edit2 = QtWidgets.QLineEdit(self.frame)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Expanding, QtWidgets.QSizePolicy.Expanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.line_edit2.sizePolicy().hasHeightForWidth())
self.line_edit2.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(30)
self.line_edit2.setFont(font)
self.line_edit2.setAlignment(QtCore.Qt.AlignCenter)
self.line_edit2.setObjectName("line_edit2")
self.horizontalLayout.addWidget(self.line_edit2)
self.line_edit3 = QtWidgets.QLineEdit(self.frame)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Expanding, QtWidgets.QSizePolicy.Expanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.line_edit3.sizePolicy().hasHeightForWidth())
self.line_edit3.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(30)
self.line_edit3.setFont(font)
self.line_edit3.setAlignment(QtCore.Qt.AlignCenter)
self.line_edit3.setObjectName("line_edit3")
self.horizontalLayout.addWidget(self.line_edit3)
self.line_edit4 = QtWidgets.QLineEdit(self.frame)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Expanding, QtWidgets.QSizePolicy.Expanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.line_edit4.sizePolicy().hasHeightForWidth())
self.line_edit4.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(30)
self.line_edit4.setFont(font)
self.line_edit4.setAlignment(QtCore.Qt.AlignCenter)
self.line_edit4.setObjectName("line_edit4")
self.horizontalLayout.addWidget(self.line_edit4)
self.verticalLayout.addWidget(self.frame)
```

每个四个行编辑小部件都设置了大小策略，允许它们在窗口垂直和水平方向调整大小时通过使用`QSizePolicy.Expanding`进行扩展。然后，它们被排列在框架容器的`horizontalLayout`中。然后，`frame`对象被添加到主窗口的`verticalLayout`中。

```
self.frame_2 = QtWidgets.QFrame(Keypad)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Preferred, QtWidgets.QSizePolicy.Preferred)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(2)
sizePolicy.setHeightForWidth(self.frame_2.sizePolicy().hasHeightForWidth())
self.frame_2.setSizePolicy(sizePolicy)
self.frame_2.setFrameShape(QtWidgets.QFrame.Box)
self.frame_2.setFrameShadow(QtWidgets.QFrame.Sunken)
self.frame_2.setLineWidth(2)
self.frame_2.setObjectName("frame_2")
self.gridLayout = QtWidgets.QGridLayout(self.frame_2)
self.gridLayout.setObjectName("gridLayout")
```

实例化第二个框架容器，并设置大小策略和样式属性。`frame_2`内部的布局包含十二个按钮，并使用网格布局。

```
self.button_7 = QtWidgets.QPushButton(self.frame_2)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Minimum, QtWidgets.QSizePolicy.Expanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.button_7.sizePolicy().hasHeightForWidth())
self.button_7.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(36)
self.button_7.setFont(font)
self.button_7.setObjectName("button_7")
self.gridLayout.addWidget(self.button_7, 0, 0, 1, 1)
self.button_8 = QtWidgets.QPushButton(self.frame_2)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Minimum, QtWidgets.QSizePolicy.MinimumExpanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.button_8.sizePolicy().hasHeightForWidth())
self.button_8.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(36)
self.button_8.setFont(font)
self.button_8.setObjectName("button_8")
self.gridLayout.addWidget(self.button_8, 0, 1, 1, 1)
self.button_9 = QtWidgets.QPushButton(self.frame_2)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Minimum, QtWidgets.QSizePolicy.MinimumExpanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.button_9.sizePolicy().hasHeightForWidth())
self.button_9.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(36)
self.button_9.setFont(font)
self.button_9.setObjectName("button_9")
self.gridLayout.addWidget(self.button_9, 0, 2, 1, 1)
self.button_4 = QtWidgets.QPushButton(self.frame_2)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Minimum, QtWidgets.QSizePolicy.MinimumExpanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.button_4.sizePolicy().hasHeightForWidth())
self.button_4.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(36)
self.button_4.setFont(font)
self.button_4.setObjectName("button_4")
self.gridLayout.addWidget(self.button_4, 1, 0, 1, 1)
self.button_5 = QtWidgets.QPushButton(self.frame_2)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Minimum, QtWidgets.QSizePolicy.MinimumExpanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.button_5.sizePolicy().hasHeightForWidth())
self.button_5.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(36)
self.button_5.setFont(font)
self.button_5.setObjectName("button_5")
self.gridLayout.addWidget(self.button_5, 1, 1, 1, 1)
self.button_6 = QtWidgets.QPushButton(self.frame_2)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Minimum, QtWidgets.QSizePolicy.MinimumExpanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.button_6.sizePolicy().hasHeightForWidth())
self.button_6.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(36)
self.button_6.setFont(font)
self.button_6.setObjectName("button_6")
self.gridLayout.addWidget(self.button_6, 1, 2, 1, 1)
self.button_3 = QtWidgets.QPushButton(self.frame_2)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Minimum, QtWidgets.QSizePolicy.Expanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.button_3.sizePolicy().hasHeightForWidth())
self.button_3.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(36)
self.button_3.setFont(font)
self.button_3.setObjectName("button_3")
self.gridLayout.addWidget(self.button_3, 2, 0, 1, 1)
self.button_2 = QtWidgets.QPushButton(self.frame_2)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Minimum, QtWidgets.QSizePolicy.Expanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.button_2.sizePolicy().hasHeightForWidth())
self.button_2.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(36)
self.button_2.setFont(font)
self.button_2.setObjectName("button_2")
self.gridLayout.addWidget(self.button_2, 2, 1, 1, 1)
self.button_1 = QtWidgets.QPushButton(self.frame_2)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Minimum, QtWidgets.QSizePolicy.Expanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.button_1.sizePolicy().hasHeightForWidth())
self.button_1.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(36)
self.button_1.setFont(font)
self.button_1.setObjectName("button_1")
self.gridLayout.addWidget(self.button_1, 2, 2, 1, 1)
self.button_star = QtWidgets.QPushButton(self.frame_2)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Minimum, QtWidgets.QSizePolicy.Expanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.button_star.sizePolicy().hasHeightForWidth())
self.button_star.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(36)
self.button_star.setFont(font)
self.button_star.setObjectName("button_star")
self.gridLayout.addWidget(self.button_star, 3, 0, 1, 1)
self.button_0 = QtWidgets.QPushButton(self.frame_2)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Minimum, QtWidgets.QSizePolicy.Expanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.button_0.sizePolicy().hasHeightForWidth())
self.button_0.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(36)
self.button_0.setFont(font)
self.button_0.setObjectName("button_0")
self.gridLayout.addWidget(self.button_0, 3, 1, 1, 1)
self.button_hash = QtWidgets.QPushButton(self.frame_2)
sizePolicy = QtWidgets.QSizePolicy(QtWidgets.QSizePolicy.Minimum, QtWidgets.QSizePolicy.MinimumExpanding)
sizePolicy.setHorizontalStretch(0)
sizePolicy.setVerticalStretch(0)
sizePolicy.setHeightForWidth(self.button_hash.sizePolicy().hasHeightForWidth())
self.button_hash.setSizePolicy(sizePolicy)
font = QtGui.QFont()
font.setPointSize(36)
self.button_hash.setFont(font)
self.button_hash.setObjectName("button_hash")
self.gridLayout.addWidget(self.button_hash, 3, 2, 1, 1)
self.verticalLayout.addWidget(self.frame_2)
```

The twelve `QPushButton` widgets are created, and their properties, such as their object names and font sizes, are adjusted. Every button is then added to the grid layout of `frame_2`, which is then added to the vertical layout of the main window.

```
self.retranslateUi(Keypad)
self.button_star.clicked.connect(self.line_edit1.clear)
self.button_star.clicked.connect(self.line_edit2.clear)
self.button_star.clicked.connect(self.line_edit3.clear)
self.button_star.clicked.connect(self.line_edit4.clear)
QtCore.QMetaObject.connectSlotsByName(Keypad)
```

The `retranslateUi()` method handles how to display text in the GUI in the situation where a different language is used. In the keypad, the user is given a way to delete their input and try again. When the `button_star` is clicked, it sends a signal to clear the text in all four `QLineEdit` widgets. This could be handled a different way, but for this example, this is used as an example to show how to connect signals to slots in Qt Designer.

```
def retranslateUi(self, Keypad):
    _translate = QtCore.QCoreApplication.translate
    Keypad.setWindowTitle(_translate("Keypad", "7.1 - Keypad GUI"))
    self.label.setText(_translate("Keypad", "Enter a passcode"))
    self.button_7.setText(_translate("Keypad", "7"))
    self.button_8.setText(_translate("Keypad", "8"))
    self.button_9.setText(_translate("Keypad", "9"))
    self.button_4.setText(_translate("Keypad", "4"))
    self.button_5.setText(_translate("Keypad", "5"))
    self.button_6.setText(_translate("Keypad", "6"))
    self.button_3.setText(_translate("Keypad", "3"))
    self.button_2.setText(_translate("Keypad", "2"))
    self.button_1.setText(_translate("Keypad", "1"))
    self.button_star.setText(_translate("Keypad", "*"))
    self.button_0.setText(_translate("Keypad", "0"))
    self.button_hash.setText(_translate("Keypad", "#"))
```

The following code in Listing 7-2 creates the class that inherits from `Ui_Keypad` and sets up the GUI application.

# keypad_main.py

```python
# Import necessary modules
import sys
from PyQt5 import QtCore, QtGui, QtWidgets
from PyQt5.QtWidgets import QMessageBox
from PyQt5.QtGui import QIntValidator
from keypad_gui import Ui_Keypad

class KeypadGUI(QtWidgets.QWidget):
    def __init__(self):
        super(KeypadGUI, self).__init__()
        self.ui = Ui_Keypad()
        self.ui.setupUi(self)
        self.initializeUI()
        self.show()

    def initializeUI(self):
        # Update other line_edit features
        self.ui.line_edit1.setMaxLength(1) # Set the max number of characters allowed
        self.ui.line_edit1.setValidator(QIntValidator(0, 9)) # User can only enter ints from 0-9
        self.ui.line_edit1.setFocusPolicy(QtCore.Qt.NoFocus) # Widget does not except focus
        self.ui.line_edit2.setMaxLength(1)
        self.ui.line_edit2.setValidator(QIntValidator(0, 9))
        self.ui.line_edit2.setFocusPolicy(QtCore.Qt.NoFocus)
        self.ui.line_edit3.setMaxLength(1)
        self.ui.line_edit3.setValidator(QIntValidator(0, 9))
        self.ui.line_edit3.setFocusPolicy(QtCore.Qt.NoFocus)
        self.ui.line_edit4.setMaxLength(1)
        self.ui.line_edit4.setValidator(QIntValidator(0, 9))
        self.ui.line_edit4.setFocusPolicy(QtCore.Qt.NoFocus)

        # 4-digit passcode
        self.passcode = 8618

        #### Add signal/slot connections for buttons ####
        self.ui.button_0.clicked.connect(lambda: self.numberClicked(self.ui.button_0.text()))
        self.ui.button_1.clicked.connect(lambda: self.numberClicked(self.ui.button_1.text()))
        self.ui.button_2.clicked.connect(lambda: self.numberClicked(self.ui.button_2.text()))
        self.ui.button_3.clicked.connect(lambda: self.numberClicked(self.ui.button_3.text()))
        self.ui.button_4.clicked.connect(lambda: self.numberClicked(self.ui.button_4.text()))
        self.ui.button_5.clicked.connect(lambda: self.numberClicked(self.ui.button_5.text()))
        self.ui.button_6.clicked.connect(lambda: self.numberClicked(self.ui.button_6.text()))
        self.ui.button_7.clicked.connect(lambda: self.numberClicked(self.ui.button_7.text()))
        self.ui.button_8.clicked.connect(lambda: self.numberClicked(self.ui.button_8.text()))
        self.ui.button_9.clicked.connect(lambda: self.numberClicked(self.ui.button_9.text()))
        self.ui.button_hash.clicked.connect(self.checkPasscode)

    def numberClicked(self, text_value):
        """
        When a button with a digit is pressed, check if the text for QLineEdit widgets
        are empty. If empty, set the focus to the correct widget and enter text value .
        """
        if self.ui.line_edit1.text() == "":
            self.ui.line_edit1.setFocus()
            self.ui.line_edit1.setText(text_value)
            self.ui.line_edit1.repaint()
        elif (self.ui.line_edit1.text() != "") and (self.ui.line_edit2.text() == ""):
            self.ui.line_edit2.setFocus()
            self.ui.line_edit2.setText(text_value)
            self.ui.line_edit2.repaint()
        elif (self.ui.line_edit1.text() != "") and (self.ui.line_edit2.text() != "") \
            and (self.ui.line_edit3.text() == ""):
            self.ui.line_edit3.setFocus()
            self.ui.line_edit3.setText(text_value)
            self.ui.line_edit3.repaint()
        elif (self.ui.line_edit1.text() != "") and (self.ui.line_edit2.text() != "") \
            and (self.ui.line_edit3.text() != "") and (self.ui.line_edit4.text() == ""):
            self.ui.line_edit4.setFocus()
            self.ui.line_edit4.setText(text_value)
            self.ui.line_edit4.repaint()

    def checkPasscode(self):
        """
        Concatenate the text values from the 4 QLineEdit widgets, and check to see if the passcode entered by user matches the existing passcode.
        """
        entered_passcode = self.ui.line_edit1.text() + self.ui.line_edit2.text() + \
        self.ui.line_edit3.text() +  self.ui.line_edit4.text()
        if len(entered_passcode) == 4 and int(entered_passcode) == self.passcode:
            QMessageBox.information(self, "Valid Passcode!", "Valid Passcode!", QMessageBox.Ok, QMessageBox.Ok)
            self.close()
        else:
            QMessageBox.warning(self, "Error Message", "Invalid Passcode.", QMessageBox.Close, QMessageBox.Close)
            self.ui.line_edit1.clear()
            self.ui.line_edit2.clear()
            self.ui.line_edit3.clear()
            self.ui.line_edit4.clear()
            self.ui.line_edit1.setFocus()

if __name__ == "__main__":
    app = QtWidgets.QApplication(sys.argv)
    Keypad = KeypadGUI()
    sys.exit(app.exec_())
```

Listing 7-2
Code for the keypad GUI created from `keypad.ui`

When you run the code, your GUI should look similar to Figure 7-11.

### 说明

为了利用使用 Qt Designer 创建的 `Ui_Keypad` 类，我们创建一个新的 Python 文件，`keypad_main.py`。在 `keypad_main.py` 中创建的 `KeypadGUI` 类将继承自 `Ui_Keypad` 类。

我们首先导入此项目所需的模块，包括 `Ui_Keypad` 类和新的 `Qt` 类，`QIntValidator`。Qt 提供了一些类，可用于验证输入文本的类型。`QIntValidator` 将用于检查输入到 `QLineEdit` 小部件中的值是否为整数。

`KeypadGUI` 类使用单继承方法创建，它从单个父类 `QWidget` 继承其属性。用户界面在 `__init__()` 方法中的以下行设置：

```
self.ui = Ui_Keypad()
self.ui.setupUi(self)
```

在 `initializeUI()` 方法中，对 `QLineEdit` 小部件进行了局部修改。在这里，将行编辑小部件的焦点策略设置为 `NoFocus`，这样用户就只能按正确顺序输入。

然后我们连接按钮小部件的信号和槽。当每个按钮被点击时，它发送一个连接到 `numberClicked()` 槽的信号。而不是为每个按钮创建一个单独的方法，我们使用 `lambda` 函数来重用方法以处理信号。`lambda` 调用 `numberClicked()` 函数，并每次传递一个新的参数，在这种情况下是每个按钮的特定文本。

当用户点击一个按钮时，该按钮的数字需要从左到右出现在正确的行编辑小部件中。如果小部件的 `text()` 值为空，则该小部件会接收焦点。在 MacOS 上，使用 `repaint()` 方法来更新 `QLineEdit` 小部件中的文本。`repaint()` 用于强制小部件更新自身。

最后，如果用户按下 `#` 按钮，`checkPasscode()` 方法会检查用户输入的密码是否与 `self.passcode` 匹配。如果不匹配，则重置行编辑小部件。该项目可以设计为从文件或数据库中读取密码。

我们已经查看了一个从 Qt Designer 创建的用户界面类及其继承的文件。下一节将详细说明如何在 Qt Designer 中创建 GUI。

#### 选择表单

首先打开 Qt Designer。从 `New Form` 对话框中选择 `Widget` 模板。我们将使用默认的屏幕大小。选择 `Create`。这将在 Qt Designer 界面中打开一个空白 GUI 窗口，其中包含一个网格点，如图 7-12 所示。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig12_HTML.jpg](img/490796_1_En_7_Fig12_HTML.jpg)

图 7-12

Qt Designer 界面显示工具栏及其不同的浮动窗口，用于管理 GUI。在中间是一个空白的 Widget 表单，将用于创建键盘

#### 在表单上排列对象

从这里，您可以立即开始调整表单的某些功能，例如窗口大小或背景颜色。相反，让我们首先通过从窗口左侧的 Widget 框中拖放它们到主窗口中，添加您可能需要的任何小部件来开始您的项目。

首先选择一个 `QLabel` 小部件和两个 `QFrame` 容器，并将它们放置在表单上，如图 7-13 所示。您可以单击它们并移动框架的边缘来调整框架的大小。然后拖动四个 `QLineEdit` 小部件，并将它们排列在顶部的 `QFrame` 容器中。它们将重叠，但在应用布局到框架和主窗口时将得到修复。当一个对象被拖放到它可以放置的容器上时，该容器将被突出显示，以指示您可以将小部件放入其中。此外，在底部框架中放置十二个 `QPushButton` 小部件。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig13_HTML.jpg](img/490796_1_En_7_Fig13_HTML.jpg)

图 7-13

带有标签和两个框架的表单（左）以及添加了行编辑小部件和按钮的表单（右）

##### QFrame 类

`QFrame` 类用作容器，用于分组和围绕小部件，或作为 GUI 应用程序中的占位符。您还可以将框架样式应用于 `QFrame` 容器，以在视觉上将其与附近的小部件分开。以下代码示例显示了如何创建框架对象、修改其属性以及添加小部件：

```
def frameUI(self):
self.frame = QFrame(self) # 创建 QFrame 对象
size_policy = QSizePolicy(QSizePolicy.Expanding, QSizePolicy.Preferred)
self.frame.setSizePolicy(size_policy)
self.frame.setFrameShape(QFrame.Box)
self.frame.setFrameShadow(QFrame.Raised)
self.frame.setLineWidth(3)
self.frame.setMidLineWidth(5)
# 为 QFrame 对象设置布局
self.grid = QGridLayout(self.frame)
# 通过在布局上调用 addWidget() 方法将其他小部件放置在框架内。
self.button = QPushButton("Enter", self)
self.grid.addWidget(self.button, 0, 0, 1, 0)
```

框架对象可以具有多种不同的框架样式，包括框、面板或线条。可以使用 `setFrameShadow()`、`setLineWidth()` 和 `setMidLineWidth()` 方法调整框架的样式。

##### 在 Qt Designer 中应用布局

下一步是为所有容器和主窗口添加布局。这很重要，以确保项目正确放置和调整大小。布局可以从工具栏或上下文菜单中添加。一旦设置，就可以向现有布局中添加更多小部件。

由于 Qt Designer 使用拖放界面，您只需将对象放置在表单上靠近您希望它们所在的位置，然后选择四种布局之一——`QGridLayout`、`QHBoxLayout`、`QVBoxLayout` 或 `QFormLayout`——Qt Designer 将使用小部件的大小提示来处理它们。有关 PyQt 中布局类型的更多信息，请参阅第 4 章。

右键单击最顶部的框架以打开上下文菜单。向下滚动到最后一个选项，`Lay out`，并选择 `Layout Out Horizontally`。对于底部框架，执行相同的操作，但这次选择 `Layout Out in a Grid`。这如图 7-14 所示。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig14_HTML.jpg](img/490796_1_En_7_Fig14_HTML.jpg)

图 7-14

打开上下文菜单以选择容器和窗口的布局

可以通过右键单击主窗口中的表单本身来设置表单的最顶层布局。对于键盘 GUI，选择 `Layout Out Vertically`。如果小部件未正确对齐，也可以打开上下文菜单，选择 `Break Layout` 并重新排列小部件。图 7-15 显示了应用了布局的表单。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig15_HTML.jpg](img/490796_1_En_7_Fig15_HTML.jpg)

图 7-15

应用了布局的键盘 GUI

#### 编辑对象的属性

一旦你准备好了布局，你应该开始编辑对象的特性。这一步也可以在你将对象放置到表单上时完成。

如图 7-4 所示的 `属性编辑器` 被组织成两列，`属性` 和 `值`。属性按照 Qt 类别组织。

要访问和修改特定的容器、小部件、布局，甚至是主窗口，你可以在表单或 `对象检查器` 中点击它们。如果在 `属性编辑器` 中编辑了属性，你可以通过以下模式找到它：

`Qt 类`（属性列）➤ `属性` 名称 ➤（如果有，`子菜单`）➤ `值`

以下是你可以在 Qt Designer 中创建按键 GUI 的步骤：

1.  修改窗口标题：`QWidget` ➤ `windowTitle` ➤ `7.1` ➤ `Keypad GUI`

2.  双击 `QLabel`。将文本更改为 `Enter a passcode`。

3.  修改 `QLabel` 属性：

    1.  `QWidget` ➤ `font` ➤ `font` ➤ `Point Size` ➤ `20`

    2.  要编辑调色板颜色，你需要找到打开对话框的 `palette` 属性。在这里，你可以更改对象不同部分的颜色。要更改标签对象中文本的颜色：`QWidget` ➤ `palette` ➤ `Change Palette` ➤ `Window Text` ➤ `white`

### 3. `QLabel` ➤ `alignment` ➤ `Horizontal` ➤ `AlignHCenter`

### 4. 修改顶部框架属性：

1.  `QWidget` ➤ `sizePolicy` ➤ `Vertical Stretch` ➤ `1`
2.  `QFrame` ➤ `frameShape` ➤ `NoFrame`
3.  `QFrame` ➤ `frameShadow` ➤ `Plain`

### 5. 对于每个四个 `QLineEdit` 小部件，修改它们的属性：

1.  `QWidget` ➤ `sizePolicy` ➤ `Vertical Policy` ➤ `Expanding`
2.  `QWidget` ➤ `font` ➤ `font` ➤ `Point Size` ➤ `30`
3.  `QLineEdit` ➤ `alignment` ➤ `Horizontal` ➤ `AlignHCenter`

### 6. 修改底部框架属性：

1.  `QWidget` ➤ `sizePolicy` ➤ `Vertical Stretch` ➤ `2`
2.  `QFrame` ➤ `frameShape` ➤ `Box`
3.  `QFrame` ➤ `frameShadow` ➤ `Sunken`
4.  `QFrame` ➤ `lineWidth` ➤ `2`

### 7. 双击每个按钮，并将它们的文本更改为 `0–9`、`∗` 和 `#`。

### 8. 编辑每个按钮的属性：

1.  `QWidget` ➤ `sizePolicy` ➤ `Vertical Policy` ➤ `Expanding`
2.  `QWidget` ➤ `font` ➤ `font` ➤ `Point Size` ➤ `36`

### 9. 调整主窗口的大小：

1.  `QWidget` ➤ `geometry` ➤ `Width` ➤ `302`
2.  `QWidget` ➤ `geometry` ➤ `Height` ➤ `406`

### 10. 点击表单并更改其背景颜色：`QWidget` ➤ `palette` ➤ `Change Palette` ➤ `Window` ➤ `dark gray`

### 11. 在 `对象检查器` 中，双击每个默认对象名称并编辑它们。对象名称用于在代码中引用对象。

在你跟随每个步骤之后，表单应该类似于图 7-11。

## 在 Qt Designer 中连接信号和槽

通过从工具栏中选择它来切换到 `编辑信号/槽` 模式。Qt Designer 有一个简单的界面来连接信号和槽。点击将发出信号的物体，并将其拖到将接收信号的物体，即槽。

对于按键 GUI，我们只进行一组连接。其余的信号和槽将通过手动编码处理。当点击 `∗` 按钮时，我们希望清除所有四个行编辑小部件。点击按钮并将红色箭头拖到第一个行编辑对象。会出现一个对话框（如图 7-16 所示），允许你选择信号和槽的方法。为按钮选择 `clicked()`，为行编辑选择 `clear()`。完成其他三个行编辑小部件的连接。参考图 7-17 作为连接小部件的指南。

**提示**

在连接信号和槽时，确保勾选“显示从 `QWidget` 继承的信号和槽”复选框，以便访问更多方法。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig17_HTML.jpg](img/490796_1_En_7_Fig17_HTML.jpg)

图 7-17

带有信号和槽连接的按键 GUI

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig16_HTML.jpg](img/490796_1_En_7_Fig16_HTML.jpg)

图 7-16

连接信号和槽的对话框

## 预览您的 GUI

在导出代码之前查看和交互表单通常很有用。这不仅有助于检查 GUI 的视觉外观，预览还可以确保信号和槽、调整窗口大小和其他功能正常工作。

要预览表单，打开 `表单` 菜单并选择 `预览` 或使用热键 `Ctrl+R`（Windows）或 `Cmd+R`（MacOS）。如果你对你的表单满意，将其保存为具有 `.ui` 扩展名的 UI 文件。Qt Designer UI 文件是用 XML 格式编写的，包含用于创建 GUI 的小部件树表示。

## 创建和编辑 Python 代码

Qt Designer 使用 Qt 工具用户界面编译器 (`uic`) 生成代码并创建用户界面。然而，由于你正在使用 PyQt5，你必须使用 `uic` Python 模块，`pyuic5`，来加载 `.ui` 文件并将 XML 文件转换为 Python 代码。

`pyuic5` 工具是与 `uic` 交互的命令行界面。在 Windows 中打开命令提示符或在 MacOS 中打开终端，并导航到包含 UI 文件的目录。转换为 Python 代码的格式是

```
pyuic5 filename.ui -o filename.py
```

要输出 Python 文件，你需要包含 `-o` 选项和要写入的 Python 文件，`filename.py`。此命令将生成一个单独的 Python 类。通常，你需要创建一个单独的文件来从你创建的新用户界面类继承。另一个选项是创建一个可以显示 GUI 的可执行文件。这可以通过包含 `-x` 选项来完成。

```
pyuic5 -x filename.ui -o filename.py
```

**注意**

如果你在创建 Python 文件后在 Qt Designer 中修改了 GUI，你需要再次在 UI 文件上调用 `pyuic5`。

**提示**

虽然可以在新生成的 Python 文件中编写新代码，但最好的做法是创建一个新文件，该文件导入新的用户界面类。如果你需要修改 Qt Designer 中的 GUI 并重新保存文件，它将擦除你编写的任何新代码。

## 使用 Qt Designer 的额外提示

以下部分简要介绍了两个额外的主题：

*   使用菜单创建 GUI
*   在 Qt Designer 中显示图像

### 设置主窗口和菜单

打开 Qt Designer 并从图 7-2 中的 `表单菜单` 选择 `主窗口` 模板。这会创建一个带有菜单栏和状态栏的主窗口。你可以在图 7-1 中看到主窗口表单。

### 在 Qt Designer 中添加菜单和子菜单

在 Qt Designer 中添加菜单非常简单。双击菜单栏中的“在此处输入”占位文本，并输入菜单的“标题”。此过程如图 7-18 所示。如果您想创建快捷键，也可以在菜单文本的开头添加“&”符号。这将更新“对象检查器”对话框中的“菜单栏”对象。您还可以在“属性编辑器”中编辑菜单的属性。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig18_HTML.jpg](img/490796_1_En_7_Fig18_HTML.jpg)

图 7-18

创建菜单和菜单项。在此处输入占位符（左上角）。双击占位符并输入菜单的标题（右上角）。添加新的菜单项（左下角）。新的菜单项（右下角）

从这里，您可以添加更多菜单、子菜单或操作。要添加子菜单，首先创建一个菜单项。然后单击菜单中新条目旁边的加号符号。这将添加一个新的菜单，该菜单从现有的菜单项分支出来。双击“在此处输入”占位符并输入新条目的文本。参见图 7-19。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig19_HTML.jpg](img/490796_1_En_7_Fig19_HTML.jpg)

图 7-19

添加子菜单。单击菜单项旁边的加号符号（左）。添加新条目（右）

### 在 Qt Designer 中添加工具栏

可以通过右键单击表单以打开上下文菜单来将工具栏添加到主窗口。单击“添加工具栏”选项。

工具栏中的操作作为工具栏按钮创建，可以在菜单和工具栏之间拖动。您还可以将图标添加到工具栏。此主题在“在 Qt Designer 中显示图像”部分中介绍。图 7-20 中显示了带有图标的工具栏示例。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig20_HTML.jpg](img/490796_1_En_7_Fig20_HTML.jpg)

图 7-20

带有打开工具栏按钮的工具栏

### 在 Qt Designer 中添加操作

当项目首次在菜单和工具栏中创建时，它们实际上是操作。可以在“操作编辑器”浮动小部件（如图 7-7 所示）中创建、删除、分配图标、指定快捷键热键以及使操作可勾选。操作还可以在菜单和工具栏之间共享。

要使操作在菜单和工具栏之间共享，以便两个对象都包含相同的项，请将菜单中已存在的操作从“操作编辑器”拖动到工具栏上。

## 在 Qt Designer 中显示图像

最后一节将简要介绍如何将图像和图标包含到您的应用程序中。无论您是想将图像添加到 `QLabel` 小部件，还是想尝试将图标添加到工具栏，添加图像的过程都是相似的。

例如，如果您在表单上有一个`QLabel`小部件，您可以在“属性编辑器”中访问其属性，如图 7-21 下所示。向下滚动，直到找到“pixmap”属性。单击其“值”，从这里您将能够搜索图像文件。如果您想添加图标，那么您将查找“icon”属性，而不是“pixmap”。

您有两个选项：“选择资源...”和“选择文件...”。如果您已将资源添加到项目中，则选择“选择资源...”。否则，您可以在计算机上搜索图像。

![../images/490796_1_En_7_Chapter/490796_1_En_7_Fig21_HTML.jpg](img/490796_1_En_7_Fig21_HTML.jpg)

图 7-21

使用`pixmap`属性将图像添加到您的应用程序

## 摘要

Qt Designer 无疑是创建 GUI 应用程序的有用工具。它提供了一个拖放界面，使得布局小部件、修改对象的参数、创建菜单、工具栏和浮动小部件、向菜单添加操作、生成可用于 Python 的代码等变得更加容易。Qt Designer 可以使设计过程更快、更简单。

虽然本章介绍了使用 Qt Designer 的基础知识，但还有其他用途，例如创建自己的自定义小部件，这些小部件可以包含在 Qt Designer 中，或生成对话框。

以下章节将开始探讨更多特定类，这些类可以进一步增强用户界面。第 8 章将探讨`QClipboard`类和创建具有拖放功能的小部件。