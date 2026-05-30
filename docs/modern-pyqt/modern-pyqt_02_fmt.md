# 2. 创建用于项目管理的 GUI

我们都有需要投入时间和精力的项目。其中一些任务可能是个人性质的，比如找时间写小说或学习一门新的编程语言。另一些则可能与工作相关，例如帮助构建公司网站或推出新产品。为了组织和确定任务的优先级，我们需要某种方式来跟踪它们的进度。

需要记住的重要一点是，所有这些项目都只是临时性的工作。它们有开始，也有结束。通过管理不同的资源——时间、人力、财务、风险等——你或你的公司有望创造出独特的服务、产品或成果。

项目管理使我们能够将知识、技能和工具应用于这些项目，从而实现既定目标。值得庆幸的是，现代技术为我们提供了更好地利用时间和资产的新方法。现有的应用程序已经帮助我们构思想法、开始执行计划的不同步骤、进行协作、管理团队并将任务分配给特定成员、跟踪进度并提供反馈，以及全程跟进直至完成。

项目管理的一般流程如下：

1.  构思并启动项目。
2.  通过设定目标、制定时间表以及必要时与他人沟通来定义和规划项目。
3.  按照计划中勾勒的步骤执行创建项目所需的工作，并在需要时留出一定的余地。
4.  监控、控制项目的绩效和质量，并提供反馈。
5.  完成项目并进行维护或更新。

为项目管理应用程序创建的用户界面风格各异。它们可能包含按钮、表格、图表、日历以及一系列其他功能，以便团队成员跟踪项目进度。对于许多直观且响应迅速的 GUI，尤其是项目管理应用程序而言，一个关键特性就是拖放机制。

本章开始探讨并使用这一重要工具，为你提供如何将其应用于桌面和移动应用程序的思路。你将：

*   了解如何使用 PyQt 应用拖放，以便：
    *   将计算机上的图像拖放到 PyQt 控件上。
    *   将控件拖放到其他 PyQt 对象上。
    *   构建一个简单的项目管理 GUI。
*   学习 `QDrag` 和 `QMimeData` 类。
*   了解如何创建 PyQt 控件类的子类。
*   了解如何重新实现 PyQt 事件处理器。

虽然本章确实讨论了一些与项目管理相关的主题，但主要焦点是使用 PyQt 的拖放系统。项目管理作为背景，帮助我们可视化和编写可以应用拖放操作的代码示例。

## 拖放基础

通过**拖放**机制，可以使用指针“抓取”虚拟对象，将其在屏幕上拖动到新位置，然后在该位置放下对象，从而触发某些预定义的操作。如果设计得当，这将创建一个直观的界面，可以加快完成重复性任务所需的时间。常见的拖放示例包括：

*   在文件夹或目录之间移动或复制文件
*   选择并拖动文本
*   在 GUI 中重新排列控件以自定义其布局
*   将颜色或其他属性拖放到图形对象上以更改其外观
*   在 Web 浏览器中重新排列标签页

如果没有明确指示哪些项目可拖动或对象可以放置在哪里，GUI 通常会受到影响。一个设计良好的、使用拖放的 GUI 会给出清晰的视觉提示，表明哪些对象可以被抓取，向用户反馈对象正在被拖动，并指示放置区域的位置。一些常用的图形提示包括：

*   使用不同的颜色、轮廓或边框来标识拖放选项。
*   在目标位置添加文本注释。
*   为正在拖动的项目指定特定的状态样式。这可以通过样式表来实现。
*   当鼠标悬停在可拖动的对象上时，改变鼠标光标的外观。
*   在用户开始拖动项目后，使用占位符视觉效果显示放置区域。占位符位置可以用虚线或点线勾勒出来。

当然，这些只是你可以在自己的程序中使用的部分视觉选项。需要记住的重要一点是，始终在你的应用程序中使用一致的提示。

### 使用 PyQt 实现拖放功能

拖放提供了一种直观的机制，用于在窗口之间甚至同一窗口内复制或移动信息。对于使用 PyQt 创建的应用程序，许多小部件已经包含了对拖放操作的部分支持。例如，`QTextEdit` 对象已经支持纯文本、富文本和 HTML 格式的拖放。此外，Qt 模型/视图框架中的项目视图类以及图形视图类也包含了拖放功能。

对于某些小部件，启用拖放功能只需调用两个方法：`setAcceptDrops()` 和 `setDragEnabled()`，并将其值设置为 `True`。下面的代码清单 2-1 以 `QTableWidget` 为例进行了说明。

```
table_widget = QTableWidget()
table_widget.setAcceptDrops(True)
table_widget.setDragEnabled(True)
```

代码清单 2-1：设置拖放功能的简单代码

然而，并非所有小部件都继承这些方法。例如，你可以在 `QLabel` 对象上调用 `setAcceptDrops()`，但并没有 `setDragEnabled()` 函数。对于这种情况，如果你要使用的小部件缺少拖放功能（或者你想修改这些行为），那么你可能需要重新实现某些事件处理器。

由于拖放操作通常是在用户点击某个项目时启动的，因此你需要考虑修改以下函数：

*   `mousePressEvent()` – 当用户点击小部件时触发的事件
*   `mouseMoveEvent()` – 当小部件被移动时使用
*   `mouseReleaseEvent()` – 当鼠标按钮被释放时生成的事件

以下函数用于处理拖放动作进入目标区域时的事件：

*   `dragEnterEvent()` – 当拖拽动作正在进行且鼠标进入目标小部件时调用的事件
*   `dragMoveEvent()` – 当拖拽正在进行且光标进入目标小部件，或光标在小部件内部移动时使用
*   `dragLeaveEvent()` – 当拖拽正在进行且鼠标离开目标小部件区域时调用
*   `dropEvent()` – 当被拖拽的对象被放置到目标小部件上时调用的事件

当数据最终被放置到目标区域时，开发者需要决定如何处理该事件。如果接受数据，则使用 `Qt.DropAction` 标志来决定数据是通过 `Qt.MoveAction` 从源移动到目标，还是通过 `Qt.CopyAction` 复制，或者选择其他操作。否则，如果不接受该项目，则使用 `ignore()` 等函数或将 `setAccepted()` 设置为 `False` 来拒绝拖放操作。

### QDrag 和 QMimeData 类

由于我们将在本章中创建自己的拖放功能，因此了解一些关于 `QDrag` 和 `QMimeData` 类的知识非常重要。可以在应用程序内部或之间移动的数据可以采用多种格式：纯文本或格式化文本、文档、图像、视频、声音文件、颜色数据等。为了确定正在移动的是哪种类型的数据，使用多用途互联网邮件扩展（MIME）格式来标识对象的内容类型。

`QMimeData` 类充当容器，用于将存储在剪贴板中或通过拖放传输的数据类型与其兼容的 MIME 类型关联起来。`QMimeData` 处理不同的数据类型，并允许数据在应用程序内部和之间安全地移动和复制。

`QDrag` 的作用是提供对使用拖放操作传输 `QMimeData` 对象的支持。PyQt 中的拖放系统围绕 `QDrag` 类展开。在代码清单 2-2 中，你可以看到 `QDrag` 对象如何通过 `setMimeData()` 获取 `QMimeData` 对象的所有权。

```
drag = QDrag(self) # 创建 QDrag 对象
mimedata = QMimeData() # 创建 QMimeData 对象
mimedata.setText(self.text()) # 数据类型为纯文本
drag.setMimeData(mimedata) # 分配 mimedata
# exec_() 使用指定的放置动作开始拖放操作
drag.exec_(Qt.MoveAction)
```

代码清单 2-2：设置 `QDrag` 和 `QMimeData`

如果被拖拽的对象被放置到一个接受文本数据类型的区域，则放置操作被接受。否则，放置操作将失败。

在接下来的两节中，你将看到如何创建两个独立的、具有拖放功能的示例 GUI：一个演示如何接受来自外部源的放置，另一个演示如何使用 PyQt 小部件创建可拖拽的项目和放置区域。

## 示例 2.1：从其他来源拖放数据

许多现代 GUI 的一个重要功能是能够从其他来源将数据（例如文本或图像）拖拽到应用程序中。这是网页浏览器、照片编辑应用程序和媒体播放器的一个非常常见的功能。

一个明智的 GUI 设计思路是告知用户窗口内可以拖放甚至导入图像或其他类型数据的区域。像图 2-1 那样清晰地指示放置区域非常重要。这可以通过多种不同的技术来实现。在下面的代码清单 2-3 示例中，你将看到如何：

![../images/499411_1_En_2_Chapter/499411_1_En_2_Fig1_HTML.jpg](img/499411_1_En_2_Fig1_HTML.jpg)

图 2-1：一个充当放置区域以显示图像文件的 `QLabel` 小部件示例

*   对 PyQt 小部件进行子类化，以赋予它们拖放功能。
*   使用 Qt 样式表创建放置区域的视觉指示器。

由于 `QLabel` 小部件可用于显示文本、图像或视频，因此标签对象非常适合充当放置区域。

# drag_drop_image.py

导入必要的模块

```python
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel, QPushButton, QVBoxLayout, QFileDialog)
from PyQt5.QtGui import QPixmap
from PyQt5.QtCore import Qt
```

```python
style_sheet = """
QLabel#TargetLabel{
color: darkgrey;
border: 2px dashed darkgrey;
font: 24px 'Helvetica';
qproperty-alignment: AlignCenter
}
QLabel{
color: darkgrey;
font: 18px 'Helvetica';
qproperty-alignment: AlignCenter
}
QPushButton{
border: 1px solid;
border-radius: 3px;
font: 18px 'Helvetica'
}
QPushButton:pressed{
background-color: skyblue
}"""
```

```python
class TargetLabel(QLabel):
    def __init__(self):
        super().__init__()
        # 创建界面和布局
        self.setText("拖放文件到此处")
        self.setObjectName("TargetLabel")
        self.or_label = QLabel("或")
        self.select_image_button = QPushButton("选择文件")
        self.select_image_button.setFixedSize(150, 50)
        self.select_image_button.clicked.connect(self.selectImageFile)
        label_v_box = QVBoxLayout()
        label_v_box.addStretch(3)
        label_v_box.addWidget(self.or_label)
        label_v_box.addWidget(self.select_image_button, 0, Qt.AlignCenter)
        label_v_box.addStretch(1)
        self.setLayout(label_v_box)

    def setPixmap(self, image):
        """重新实现 `setPixmap()` 方法，使图像能够显示在 `TargetLabel` 类创建的对象上。隐藏其他控件。"""
        # 调用父类的方法。否则图像将不可见。
        super().setPixmap(image)
        self.or_label.setVisible(False)
        self.select_image_button.setVisible(False)

    def selectImageFile(self):
        """打开一个图像文件并将其显示在标签控件上。"""
        image_file, _ = QFileDialog.getOpenFileName(self, "打开图像", "",
            "JPG 文件 (*.jpeg *.jpg );;PNG 文件 (*.png);;位图文件(*.bmp);;\
GIF 文件 (*.gif)")
        if image_file:
            self.setPixmap(QPixmap(image_file))
            self.setScaledContents(True)
```

```python
class DropTargetEx(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并将其内容显示到屏幕上。"""
        self.setMinimumSize(500, 400)
        self.setWindowTitle("示例 2.1 - 拖放图像")
        self.setAcceptDrops(True)
        self.setupWidgets()
        self.show()

    def setupWidgets(self):
        """设置拖放后显示图像的标签控件以及主布局。"""
        self.target_label = TargetLabel()
        main_v_box = QVBoxLayout()
        main_v_box.addWidget(self.target_label)
        self.setLayout(main_v_box)

    def dragEnterEvent(self, event):
        """重新实现事件处理器，检查拖放到控件上的项目的数据类型。"""
        if event.mimeData().hasImage:
            event.setAccepted(True)
        else:
            event.setAccepted(False)

    def dropEvent(self, event):
        """重新实现事件处理器，处理项目被拖放到目标上的情况。如果 `mimeData` 是图像，则接受该项目。"""
        if event.mimeData().hasImage:
            event.setDropAction(Qt.CopyAction)
            image_path = event.mimeData().urls()[0].toLocalFile()
            self.setImage(image_path)
            # 接受拖放操作
            event.setAccepted(True)
        else:
            event.setAccepted(False)

    def setImage(self, image_file):
        """当项目被拖放到目标区域时，设置标签的 `pixmap`。"""
        self.target_label.setPixmap(QPixmap(image_file))
        self.target_label.setScaledContents(True)
```

```python
if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setStyleSheet(style_sheet)
    window = DropTargetEx()
    sys.exit(app.exec_())
```

清单 2-3 演示如何将图像从其他来源拖放到 PyQt 控件上的代码

图 2-2 展示了图像被拖放到标签上后标签的外观。请注意 `QLabel` 文本和 `QPushButton` 是如何隐藏的。

![../images/499411_1_En_2_Chapter/499411_1_En_2_Fig2_HTML.jpg](img/499411_1_En_2_Fig2_HTML.jpg)

图 2-2 该 GUI 显示了一张使用 PyQt 的拖放系统拖放到窗口上的图像

### 说明

首先，我们将导入 `sys` 和一些我们需要的用于控件和布局的 `PyQt5` 类。由于在本示例中我们将处理图像，我们还需要从 `QtGui` 模块导入 `QPixmap`。

接下来，让我们设置一个简单的样式表。如果你查看图 2-1，可以看到有一个虚线边框和文本 `"拖放文件到此处"`，作为向用户提示图像可以拖放到此区域的指示器。这些是许多应用程序中用于指示拖放区域的常用方法。其他控件的视觉属性也在 `style_sheet` 中进行了设置。

本示例中有两个类：`TargetLabel` 和 `DropTargetEx`。`TargetLabel` 类继承自 `QLabel`，充当其他控件的容器，并为拖放区域创建视觉提示。我们需要子类化 `QLabel`，以便重新实现 `setPixmap()` 方法，从而在图像被拖放到主窗口时显示图像。如果拖放了图像，则通过将 `setVisible()` 设置为 `False` 来隐藏文本和按钮控件。

也可以使用 `select_image_button` 在 `TargetLabel` 对象中显示图像。这会打开一个 `QFileDialog` 实例，供用户选择本地文件。

`TargetLabel` 中的控件都使用 `QVBoxLayout` 进行组织。为了自定义布局，可以使用诸如 `addStretch()` 之类的方法在控件之间添加可伸缩空间。

在 `DropTargetEx` 中，分配了主窗口的属性，并使用 `show()` 将 GUI 显示到屏幕上。接下来，我们在 `setupWidgets()` 中实例化 `target_label` 对象并将其排列在主窗口中。

要启用控件上的拖放功能，需要将 `setAcceptDrops()` 设置为 `True`。还需要重新实现 `dragEnterEvent()` 和 `dropEvent()` 事件处理器。`dragEnterEvent()` 函数可用于告知 PyQt 控件可以接受哪种类型的数据。以下来自清单 2-3 的代码展示了如何重新实现 `dragEnterEvent()`，以便我们的控件只能接收图像数据类型：

```
def dragEnterEvent(self, event):
    # 检查拖放事件的 mimeData 类型是否为图像。如果是，则接受拖放。否则忽略。
    if event.mimeData().hasImage:
        event.setAccepted(True)
    else:
        event.setAccepted(False)
```

在 `dropEvent()` 中，如果 `mimeData()` 类型是图像，那么我们希望从 `image_path` 复制拖放的图像数据。清单 2-3 中事件的拖放操作类型由以下代码分配：

```
event.setDropAction(Qt.CopyAction)
```

通过调用重新实现的 `setPixmap()` 方法来设置 `target_label` 的 pixmap。最后，使用 `setScaledContents()` 将拖入窗口的图像缩放以适应当前标签的大小。

## 示例 2.2：拖放控件

在第一个示例中，你看到了 PyQt 如何简化重新实现事件处理器以向控件添加拖放功能的过程。现在我们将看看如何使用相同的思路来创建可以在同一应用程序窗口内移动的控件。跟随本示例还将使你在本章后面更容易理解项目管理器应用程序。

示例 2.2 演示了创建可拖放控件以及构建可接收数据拖放的容器类所需的基本步骤。该程序的 GUI 如图 2-3 所示。

![../images/499411_1_En_2_Chapter/499411_1_En_2_Fig3_HTML.jpg](img/499411_1_En_2_Fig3_HTML.jpg)

图 2-3

GUI 窗口由两个可以处理 `QPushButton` 拖放的容器组成。图像中的鼠标指针显示正在将一个按钮拖入左侧容器。指针下方的小方块是 PyQt 在控件被拖动时给出的基本反馈。

对于清单 2-4，创建了一个简单的程序来帮助你理解如何子类化不同的 PyQt 类，以便赋予它们拖放或拖拽能力。

```python
# drag_drop_widget.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QPushButton, QHBoxLayout, QVBoxLayout, QFrame)
from PyQt5.QtGui import QDrag
from PyQt5.QtCore import Qt, QMimeData

style_sheet = """
QFrame#Containers{
background-color: lightgrey;
border: 2px solid black
}"""

# 可拖动对象的类
class DragButton(QPushButton):
    def __init__(self, text):
        super().__init__(text)
        self.setText(text)

    def mousePressEvent(self, event):
        """重新实现对象被按下时的事件处理程序。"""
        if event.button() == Qt.LeftButton:
            self.drag_start_postion = event.pos()

    def mouseMoveEvent(self, event):
        """重新实现对象被拖动时的事件处理程序。"""
        drag = QDrag(self) # 创建基于 MIME 的拖放操作的拖动对象
        mime_data = QMimeData()
        drag.setMimeData(mime_data)
        # 开始拖放操作并设置放置动作的类型
        drag.exec_(Qt.MoveAction)

# 目标：被拖动对象放置的位置
class DropTargetWidget(QFrame):
    def __init__(self):
        super().__init__()
        # 启用放置事件
        self.setAcceptDrops(True)
        self.setObjectName("Containers")
        # 创建放置目标类的布局
        self.container_v_box = QVBoxLayout()
        self.container_v_box.setAlignment(Qt.AlignTop)
        self.setLayout(self.container_v_box)

    def addButton(self, button):
        """将 QPushButton 小部件添加到容器类布局中。"""
        self.container_v_box.addWidget(button, 0, Qt.AlignCenter)

    def dragEnterEvent(self, event):
        """当对象被拖入小部件时接受拖放操作。"""
        event.acceptProposedAction()

    def dropEvent(self, event):
        """检查鼠标事件的来源。如果来源（小部件上的点击位置）尚未存在于目标小部件中，则接受放置。"""
        event.setDropAction(Qt.MoveAction)
        source = event.source() # 鼠标事件的来源
        if source not in self.children():
            event.setAccepted(True)
            self.container_v_box.addWidget(source, 0, Qt.AlignCenter)
        else:
            event.setAccepted(False)

class DragDropWidgetsEx(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并将其内容显示到屏幕上。"""
        self.setMinimumSize(500, 400)
        self.setWindowTitle("示例 2.2 - 拖放小部件")
        self.setupWidgets()
        self.show()

    def setupWidgets(self):
        """设置左右两个 DropTargetWidget 对象，每个对象添加一个 DragButton 对象，并创建 GUI 的主布局。"""
        left_target = DropTargetWidget()
        left_label = DragButton("左侧")
        left_target.addButton(left_label)

        right_target = DropTargetWidget()
        right_label = DragButton("右侧")
        right_target.addButton(right_label)

        main_h_box = QHBoxLayout()
        main_h_box.addWidget(left_target)
        main_h_box.addWidget(right_target)
        self.setLayout(main_h_box)

if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setStyleSheet(style_sheet)
    window = DragDropWidgetsEx()
    sys.exit(app.exec_())
```

清单 2-4 演示如何子类化 PyQt 类并重新实现拖放事件处理程序。

拖放 GUI 如图 2-3 所示。

### 说明

首先，我们从 `QtWidgets`、`QtGui` 和 `QtCore` 中导入所需的类。

在本例中，我们还将开始使用 `QDrag` 和 `QMimeData` 类。

此处的 Qt 样式表仅用于使 `QFrame` 小部件在视觉上从窗口背景中突出显示。

#### 创建可拖动小部件

继承自 `QPushButton` 的 `DragButton` 类设置了属性，并重新实现了创建可拖动小部件所需的基本事件处理程序函数。从此类创建的对象将在 GUI 窗口中充当可拖动的小部件。对于此类，`mousePressEvent()` 和 `mouseMoveEvent()` 函数都被重新实现，以便我们能够区分点击和拖动。

`mousePressEvent()` 函数开始拖放操作，并存储鼠标点击小部件的位置。如果用户在点击 `DragButton` 对象后开始拖动鼠标，则 `mouseMoveEvent()` 将创建 `QDrag` 和 `QMimeData` 对象，设置 `drag` 对象的 `mime_data`，最后通过 `exec_()` 开始拖放操作。指定的放置动作是 `Qt.MoveAction`。

#### 创建放置目标

在示例 2.1 中，整个主窗口充当放置区域。一旦图像被放入窗口，`QLabel` 小部件将更新以向用户显示该图像。在本例中，我们将研究子类化 PyQt 类以用作放置区域。然后可以将此类的多个实例添加到单个应用程序中，以创建独立的放置区域。

`DropTargetWidget` 类继承自 `QFrame`。在类构造函数中，`setAcceptDrops()` 被设置为 `True`，以便该类能够接收数据放置。接下来，我们创建一个简单的布局 `container_v_box`。当用户通过使用类的 `addButton()` 方法或将按钮放置到 `DropTargetWidget` 对象上来添加按钮时，它们将被添加到布局中。

我们的下一步是重新实现 `dragEnterEvent()` 和 `dropEvent()` 事件处理程序。通常，您会使用 `dragEnterEvent()` 来确定小部件可以接收哪些类型的数据。这里我们使用此函数来接受建议的动作（即 `Qt.MoveAction`），而不检查数据类型。

在 `dropEvent()` 中，我们使用鼠标事件的 `source`（来源）来决定是否接受放置。如果拖放的 `source` 来自小部件外部，则将 `source` 添加到 `container_v_box` 布局中，并接受移动动作。成功拖放的结果如图 2-4 所示。

![../images/499411_1_En_2_Chapter/499411_1_En_2_Fig4_HTML.jpg](img/499411_1_En_2_Fig4_HTML.jpg)

图 2-4

显示将右侧 `QPushButton` 拖放到左侧 `QFrame` 小部件上的结果

最后一步是创建 `DragDropWidgetsEx` 类来初始化和显示 GUI 窗口，并设置 `DropTargetWidget` 和 `DragButton` 对象。

## 项目 2.1：项目管理 GUI

项目管理应用程序的设计以易用性为核心。无论是用于跟踪待办事项列表、想法还是团队项目，没有用户希望被混乱的界面分散注意力。简洁的布局、定义清晰的小部件和其他交互元素，以及诸如拖放之类的直观机制，对于像图 2-5 中所示的项目管理 GUI 来说非常重要。

![../images/499411_1_En_2_Chapter/499411_1_En_2_Fig5_HTML.jpg](img/499411_1_En_2_Fig5_HTML.jpg)

图 2-5

项目管理 GUI

由于没有两个项目是完全相同的，这类应用程序通常具有相当高的可定制性。您或您的团队可能有不同的目标、时间线或资源。因此，显示信息的不同小部件最好是可更新的，并且能够将更改反映给用户。

## 项目管理图形界面解决方案

大多数项目管理图形界面的界面通常简洁无冗余。每个显示的控件仅提供必要的视觉或文本信息，让用户了解特定项目的基本细节，例如项目名称、参与成员、截止日期以及当前进度。只有当用户点击某个特定任务时，才能访问显示更多信息或提供项目编辑工具的控件，通常是通过展开控件大小或打开对话框来实现。

清单 2-5 中的项目^(⁴)仅聚焦于开始制作此类应用所需的基本需求。通过这样做，我们可以专注于让许多拖放机制正常工作。

图 2-5 中的窗口显示了四个独立类别，用于表示项目可能经历的流程：从概念化到执行，再到审查，最后完成。每个部分底部的按钮可用于向类别中添加不同任务。创建新任务后，用户可以通过打开另一个对话框来添加该任务的附加信息。点击每个任务标签旁显示的 `QPushButton` 即可访问此对话框。此外，任务可以在不同容器之间拖放。

还有其他功能，例如删除任务或创建自定义类别，这些功能留待您自行实现。

# project_manager.py

导入必要的模块

```python
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel, QFrame, QPushButton, QLineEdit, QTextEdit, QHBoxLayout, QVBoxLayout, QDialog)
from PyQt5.QtCore import Qt, QMimeData, QSize
from PyQt5.QtGui import QDrag, QIcon, QPixmap, QPainter, QTextCursor
from ProjectManagerStyleSheet import style_sheet
```

## `TaskWidget` 类

```python
class TaskWidget(QFrame):
    def __init__(self, title):
        super().__init__()
        self.setMinimumHeight(32)
        self.setObjectName("Task")
        self.title = title
        self.task_description = ""
        task_label = QLabel(title)
        task_label.setObjectName("TaskLabel")
        edit_task_button = QPushButton(QIcon("images/three_dots.png"), None)
        edit_task_button.setIconSize(QSize(28, 28))
        edit_task_button.setMaximumSize(30, 30)
        edit_task_button.clicked.connect(self.specifyTaskInfo)
        task_h_box = QHBoxLayout()
        task_h_box.addWidget(task_label)
        task_h_box.addWidget(edit_task_button)
        self.setLayout(task_h_box)

    def specifyTaskInfo(self):
        """创建对话框，用户可在其中为当前选中的任务编写更多信息。"""
        self.task_info_dialog = QDialog(self)
        task_header = QLabel(self.title)
        task_header.setObjectName("TaskHeader")
        description_label = QLabel("描述")
        description_label.setObjectName("DescriptionLabel")
        self.enter_task_desc_text = QTextEdit()
        self.enter_task_desc_text.setText(self.task_description)
        # 光标将出现在文本编辑输入字段的末尾
        self.enter_task_desc_text.moveCursor(QTextCursor.End)
        save_button = QPushButton("保存")
        save_button.clicked.connect(self.confirmTaskDescription)
        cancel_button = QPushButton("取消")
        cancel_button.clicked.connect(self.task_info_dialog.reject)
        # 为对话框的按钮创建布局
        button_h_box = QHBoxLayout()
        button_h_box.addWidget(save_button)
        button_h_box.addSpacing(15)
        button_h_box.addWidget(cancel_button)
        # 创建布局并为对话框添加控件
        dialog_v_box = QVBoxLayout()
        dialog_v_box.addWidget(task_header)
        dialog_v_box.addWidget(description_label, Qt.AlignLeft)
        dialog_v_box.addWidget(self.enter_task_desc_text)
        dialog_v_box.addItem(button_h_box)
        self.task_info_dialog.setLayout(dialog_v_box)
        self.task_info_dialog.show() # 显示对话框

    def confirmTaskDescription(self):
        """当用户选择保存时，将文本编辑控件中写入的信息保存到 `task_description` 变量中。"""
        text = self.enter_task_desc_text.toPlainText()
        if text == "":
            pass
        elif text != "":
            self.task_description = text
            self.task_info_dialog.close() # 关闭对话框

    def mousePressEvent(self, event):
        """重新实现用户点击控件时的行为。"""
        if event.button() == Qt.LeftButton:
            self.drag_start_position = event.pos()

    def mouseMoveEvent(self, event):
        """重新实现如何处理控件被拖拽。当用户开始拖拽对象时更改鼠标图标。"""
        drag = QDrag(self)
        # 当用户开始拖拽对象时，更改光标图标并设置拖放动作
        drag.setDragCursor(QPixmap("images/drag.png"), Qt.MoveAction)
        mime_data = QMimeData()
        drag.setMimeData(mime_data)
        # 创建将绘制被拖拽控件的 `QPainter` 对象
        pixmap = QPixmap(self.size()) # 获取对象的大小
        painter = QPainter(pixmap) # 设置绘制器的像素图
        # 绘制像素图；`grab()` 将控件渲染到由 `rect()` 指定的像素图中
        painter.drawPixmap(self.rect(), self.grab())
        painter.end()
        drag.setPixmap(pixmap) # 设置像素图以表示拖拽动作
        drag.setHotSpot(event.pos())
        drag.exec_(Qt.MoveAction)
```

## `TaskContainer` 类

```python
class TaskContainer(QWidget):
    def __init__(self, title, bg_color):
        super().__init__()
        self.setAcceptDrops(True)
        self.setObjectName("ContainerWidget")
        container_label = QLabel(title) # 容器的标题
        # 设置容器标签的背景颜色
        container_label.setStyleSheet("background-color: {}".format(bg_color))
        container_frame = QFrame() # 用于容纳所有 `TaskWidget` 对象的主容器
        container_frame.setObjectName("ContainerFrame")
        self.new_task_button = QPushButton("+ 添加新任务")
        self.new_task_button.clicked.connect(self.createNewTask)
        self.tasks_v_box = QVBoxLayout()
        self.tasks_v_box.insertWidget(-1, self.new_task_button)
        container_frame.setLayout(self.tasks_v_box)
        # 容器类的主布局
        container_v_box = QVBoxLayout()
        container_v_box.setSpacing(0) # 控件之间无间距
        container_v_box.setAlignment(Qt.AlignTop)
        container_v_box.addWidget(container_label)
        container_v_box.addWidget(container_frame)
        container_v_box.setContentsMargins(0, 0, 0, 0)
        self.setLayout(container_v_box)

    def createNewTask(self):
        """设置允许用户创建新任务的对话框。"""
        self.new_task_dialog = QDialog(self)
        self.new_task_dialog.setWindowTitle("创建新任务")
        self.new_task_dialog.setModal(True) # 创建模态对话框
        self.enter_task_line = QLineEdit()
        self.enter_task_line.setPlaceholderText("为此任务输入标题...")
        self.add_task_button = QPushButton("添加任务")
        self.add_task_button.clicked.connect(self.confirmTask)
        cancel_button = QPushButton("取消")
        cancel_button.clicked.connect(self.new_task_dialog.reject)
        # 为对话框的按钮创建布局
        button_h_box = QHBoxLayout()
        button_h_box.addWidget(self.add_task_button)
        button_h_box.addSpacing(15)
        button_h_box.addWidget(cancel_button)
        # 创建布局并为对话框添加控件
        dialog_v_box = QVBoxLayout()
        dialog_v_box.addWidget(self.enter_task_line)
        dialog_v_box.addItem(button_h_box)
        self.new_task_dialog.setLayout(dialog_v_box)
        self.new_task_dialog.show()

    def confirmTask(self):
        """如果用户在对话框中点击添加任务，则创建一个新的 `TaskWidget` 对象并将其插入到容器的布局中。"""
        if self.enter_task_line.text() != "":
            new_task = TaskWidget(self.enter_task_line.text())
            self.tasks_v_box.insertWidget(0, new_task, 0)
            self.new_task_dialog.close()

    def dragEnterEvent(self, event):
        """接受控件上的拖拽事件。"""
        event.setAccepted(True)

    def dropEvent(self, event):
        """检查鼠标事件的来源。如果来源尚未存在于目标控件中，则允许拖放。"""
        event.setDropAction(Qt.MoveAction)
        source = event.source()
        if source not in self.children():
            event.setAccepted(True)
            self.tasks_v_box.addWidget(source)
        else:
            event.setAccepted(False)
        # 每当放下一个控件时，确保 `new_task_button` 保持在容器的底部
        self.tasks_v_box.insertWidget(-1, self.new_task_button)
```

## `ProjectManager` 类

```python
class ProjectManager(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并将其内容显示到屏幕上。"""
        self.setMinimumSize(800, 400)
        self.showMaximized()
        self.setWindowTitle('2.1 - 项目管理器')
        self.setupWidgets()
        self.show()

    def setupWidgets(self):
        """设置窗口的容器和主布局。"""
        possible_container = TaskContainer("可能项目", "#0AC2E4") # 蓝色
        progress_container = TaskContainer("进行中", "#F88A20") # 橙色
        review_container = TaskContainer("审核中", "#E7CA5F") # 黄色
        completed_container = TaskContainer("已完成项目", "#10C94E") # 绿色
        main_h_box = QHBoxLayout()
        main_h_box.addWidget(possible_container)
        main_h_box.addWidget(progress_container)
        main_h_box.addWidget(review_container)
        main_h_box.addWidget(completed_container)
        self.setLayout(main_h_box)
```

## 主程序入口

```python
if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setStyleSheet(style_sheet)
    window = ProjectManager()
    sys.exit(app.exec_())
```

清单 2-5 项目管理 GUI 的代码

完整应用程序的 GUI 如图 2-5 所示。

### 说明

在本项目中，我们将使用前几个示例中学到的许多概念。与示例 2.2 类似，将使用一个 Python 类来处理拖放操作，另一个类则作为拖放操作的目标区域。

首先，从`QtWidgets`模块中导入窗口小部件、布局和对话框类。`QDrag`和`QMimeData`类将分别用于创建拖放机制以及在应用程序中的窗口小部件之间传输数据。

我们需要包含的其他类有：用于设置和调整图标大小的`QIcon`和`QSize`；用于重新创建和绘制用户正在拖动的窗口小部件图像的`QPixmap`和`QPainter`；以及用于与`QTextEdit`窗口小部件中的光标进行交互的`QTextCursor`。最后，我们从`ProjectManagerStyleSheet`导入 GUI 的`style_sheet`。

让我们从继承自`QFrame`并充当可拖动窗口小部件的`TaskWidget`类开始。该容器由两个窗口小部件组成：用于显示任务标题的`task_label`和用户可点击以打开对话框的`edit_task_button`。

`edit_task_button`的`clicked()`信号连接到`specifyTaskInfo()`槽。这会打开一个`QDialog`对象，供用户在`QTextEdit`窗口小部件中输入描述文本。该对话框如图 2-6 所示。如果用户点击对话框中的“保存”按钮，他们输入的文本将保存到`confirmTaskDescription()`中的`task_description`变量中。下次用户打开此对话框时，他们可以从中断处继续，进行新的更改或向描述中添加注释。

![../images/499411_1_En_2_Chapter/499411_1_En_2_Fig6_HTML.jpg](img/499411_1_En_2_Fig6_HTML.jpg)

图 2-6

供用户输入特定任务更详细信息的对话框

该类重新实现了`mousePressEvent()`和`mouseMoveEvent()`函数，与示例 2.2 类似。但是，存在一些显著差异。当用户开始拖动窗口小部件时，鼠标光标的图标会发生变化，以让用户知道他们已经开始移动窗口小部件。这是通过以下代码清单 2-5 中的`setDragCursor()`方法实现的：

```
drag.setDragCursor(QPixmap("images/drag.png"), Qt.MoveAction)
```

此外，该程序演示了如何在拖动选定的`TaskWidget`对象时显示其图像。图 2-7 展示了更改后的拖动光标图标以及当前正在拖动的任务的视觉反馈。请参考`mouseMoveEvent()`中的代码和注释，了解如何使用`QPixmap`和`QPainter`类创建此类反馈。

如果您开始拖动窗口小部件，鼠标会自动吸附到其左上角。为避免这种情况，您可以使用`setHotSpot()`方法设置鼠标的热点。对于清单 2-5 中的项目，热点反映了拖动事件的位置（鼠标点击窗口小部件的位置）：

```
drag.setHotSpot(event.pos())
```

`TaskContainer`实例充当`TaskWidget`对象的放置区域。当应用程序首次启动时，除了`new_task_button`之外，容器将为空。不是使用`addWidget()`将窗口小部件附加到布局，而是使用`insertWidget()`将按钮添加到布局。在清单 2-5 的下一段代码中，`-1`参数确保`new_task_button`始终出现在`TaskContainer`的底部：

![../images/499411_1_En_2_Chapter/499411_1_En_2_Fig7_HTML.jpg](img/499411_1_En_2_Fig7_HTML.jpg)

图 2-7

可以通过不同方式向用户提供拖放操作的视觉反馈。更改鼠标光标图标、在拖动窗口小部件时显示其图像以及使用样式表指示对象可被拖动，这些只是项目管理器 GUI 中使用的几种方法。

```
self.tasks_v_box.insertWidget(-1, self.new_task_button)
```

当用户想要通过点击`new_task_button`添加新任务时，会出现一个对话框，如图 2-8 所示。然后，用户可以输入任务的`title`并点击“添加任务”，向`confirmTask()`槽发送信号，在该槽中将创建一个新的`TaskWidget`对象。事件处理程序`dragEnterEvent()`和`dropEvent()`的实现方式与示例 2.2 非常相似。

![../images/499411_1_En_2_Chapter/499411_1_En_2_Fig8_HTML.jpg](img/499411_1_En_2_Fig8_HTML.jpg)

图 2-8

用于创建新任务的对话框

创建了可拖动窗口小部件和放置区域类之后，就可以构建主窗口的类了。在`ProjectManager`类中，生成四个`TaskContainer`对象并将其添加到`main_h_box`布局中。

#### 项目管理器的样式表

Qt 样式表对于自定义桌面和移动应用程序的外观、赋予它们新颖独特的设计非常有用。项目管理 GUI 操纵多个不同窗口小部件的外观，以在视觉上分隔不同的容器，并帮助用户轻松地在窗口中导航。在清单 2-6 中，您可以找到 CSS 代码以及注释，以帮助您更好地理解对不同 PyQt 类所做的修改。

```
# ProjectManagerStyleSheet.py
# 项目管理器 GUI 的样式表
style_sheet = """
QWidget{ /* 主窗口的背景颜色 */
background-color: #ACADAD
}
QFrame#ContainerFrame{ /* TaskContainer 类的样式边框 */
background-color: #8B8E96;
border-bottom-left-radius: 4px;
border-bottom-right-radius: 4px
}
QFrame:hover#Task{ /* 指示当用户悬停在该对象上时，该对象是可交互的并且可以被拖动 */
border: 3px solid #2B2B2B
}
QLabel#TaskHeader{ /* 对话框的样式标题 */
background-color: #8B8E96;
qproperty-alignment: AlignLeft;
padding: 0px 0px;
}
QLabel#TaskLabel{ /* 设置 TaskWidget 类中 QLabel 的对齐方式 */
qproperty-alignment: AlignLeft;
}
QLabel#DescriptionLabel{ /* 对话框中标签的样式 */
background-color: #8B8E96;
qproperty-alignment: AlignLeft;
padding: 0px 0px;
font: 13px
}
QLabel{ /* TaskContainer 标题的 QLabel 对象样式 */
color: #EFEFEF;
qproperty-alignment: AlignCenter;
border-top-left-radius: 4px; border-top-right-radius: 4px;
padding: 10px 0px;
font: bold 15px
}
QPushButton{
color: #4E4C4C;
font: 14px 'Helvetica'
}
QPushButton#Task{
color: #EFEFEF
}
QDialog{
background-color: #8B8E96
}
QLineEdit{
background-color: #FFFFFF
}
QTextEdit{
background-color: #FFFFFF
}"""
```

清单 2-6

项目管理器应用程序样式表的代码

`style_sheet`由清单 2-3 中的项目管理 GUI 导入，然后通过以下方式应用于应用程序：

```
app.setStyleSheet(style_sheet)
```

### 摘要

拖放机制是许多桌面和移动应用程序中的重要功能。通过直观的拖放控件，可以更简便地选择程序内部或外部来源的文件、图像或文本，并在图形用户界面（GUI）的特定位置应用命令和工具。拖放利用了人类通常通过点击操作和鼠标移动与计算机交互的方式，并将其与图形提供的视觉上下文和提示相结合，从而创建更流畅、更友好的用户界面。

在本章中，我们学习了如何使用拖放功能将图像从本地系统移动到 PyQt 应用程序中。我们还学习了如何对 PyQt 类进行子类化，并重新实现事件处理器，以便在 PyQt 类之间来回拖放控件。我们将这些思路应用于项目管理应用程序的概念中，因为这类用户界面需要具有可定制性，并且能够被具有不同技术水平的广大用户所使用。

PyQt 用于拖放的核心类是 `QDrag`。该类可以与 `QMimeData` 结合使用，从而能够通过拖放安全地在应用程序之间传输任何类型的信息。使用 MIME 数据的一个好处是，拖放操作不仅限于文本或图像。使用 PyQt，您还可以创建自己的数据类型。有关如何执行此操作的更多信息，请查看 [`https://doc.qt.io/qt-5/dnd.html`](https://doc.qt.io/qt-5/dnd.html)。

在下一章中，我们将开始了解用于创建图表和图形以可视化和分析数据的其他 PyQt 模块。

脚注 1