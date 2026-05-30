# 12. 额外项目

本书试图采用一种实用的方法来创建 GUI。随着您越来越多地使用 PyQt5 和 Python，您会发现自己在学习其他模块和类，这些模块和类是您在应用程序中需要的。每一章都设立了一个想法，并努力将这些项目分解为其基本部分，以便您在过程中学习新想法。

PyQt5 有相当多的模块，用于各种目的，本书中的章节只是触及了设计 GUI 的许多可能性。

在第 12 章中，我们将查看一些额外的示例，以提供其他项目的想法或帮助您创建新的用户界面类型。这些项目不会深入细节，而是侧重于解释每个新程序的关键点，并留给你去研究您不确定的细节，无论是通过在其他章节中找到答案，还是通过在网上搜索帮助。

本章中的项目将探讨以下概念：

*   使用`QFileSystemModel`类显示目录和文件

*   与多文档界面（MDI）应用程序和`QCamera`类一起工作

*   使用`QDate`和`QTime`创建一个简单的时钟 GUI

*   探索`QCalendarWidget`类

*   使用`QPainter`和其他 PyQt 类构建猜谜游戏

*   使用`QtWebEngineWidgets`模块构建网页浏览器的框架

## 项目 12.1 – 目录查看器 GUI

对于每个操作系统，都需要一种方法让用户访问其中存储的数据和文件。这些文件存储在分层文件系统中，以分组的形式显示驱动器、目录和文件，以便您只能查看您感兴趣看到的文件。

无论您使用的是命令行界面还是图形用户界面，都需要一种方法来创建、删除和重命名文件和目录。然而，如果您已经与一个界面进行交互，那么在当前应用程序中定位您需要的文件或目录可能比打开新窗口或其他程序更方便。

这个项目向您展示了如何设置一个用于查看本地系统上文件的界面。在这个项目中，将介绍两个关键类 – `QFileSystemModel`，它使您能够访问计算机上的文件系统，以及`QTreeView`，它使用树状结构提供数据的视觉表示（见清单 12-1）。

```python
# display_directory.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QMainWindow, QFileSystemModel, QTreeView, QFrame, QAction, QFileDialog, QVBoxLayout)
class DisplayDirectory(QMainWindow):
def __init__(self):
super().__init__()
self.initializeUI()
def initializeUI(self):
"""
初始化窗口并将其内容显示到屏幕上。
"""
self.setMinimumSize(500, 400)
self.setWindowTitle('12.1 – 查看目录 GUI')
self.createMenu()
self.setupTree()
self.show()
def createMenu(self):
"""
设置菜单栏。
"""
open_dir_act = QAction('打开目录...', self)
open_dir_act.triggered.connect(self.chooseDirectory)
root_act = QAction("返回根目录", self)
root_act.triggered.connect(self.returnToRootDirectory)
# 创建菜单栏
menu_bar = self.menuBar()
#menu_bar.setNativeMenuBar(False) # Uncomment for MacOS
# 创建文件菜单并添加操作
dir_menu = menu_bar.addMenu('目录')
dir_menu.addAction(open_dir_act)
dir_menu.addAction(root_act)
def setupTree(self):
"""
设置 QTreeView，使其显示本地文件系统的内容。
"""
self.model = QFileSystemModel()
self.model.setRootPath('')
self.tree = QTreeView()
self.tree.setIndentation(10) # 项的缩进
self.tree.setModel(self.model)
# 设置容器和布局
frame = QFrame()
frame_v_box = QVBoxLayout()
frame_v_box.addWidget(self.tree)
frame.setLayout(frame_v_box)
self.setCentralWidget(frame)
def chooseDirectory(self):
"""
选择要显示的目录。
"""
file_dialog = QFileDialog(self)
file_dialog.setFileMode(QFileDialog.Directory)
directory = file_dialog.getExistingDirectory(self, "打开目录", "", QFileDialog.ShowDirsOnly)
self.tree.setRootIndex(self.model.index(directory))
def returnToRootDirectory(self):
"""
重新显示根目录的内容。
"""
self.tree.setRootIndex(self.model.index(''))
if __name__ == '__main__':
app = QApplication(sys.argv)
window = DisplayDirectory()
sys.exit(app.exec_())
```

清单 12-1
目录查看器 GUI 的代码

目录查看器应用程序如图 12-1 所示。

![../images/490796_1_En_12_Chapter/490796_1_En_12_Fig1_HTML.jpg](img/490796_1_En_12_Fig1_HTML.jpg)

图 12-1

目录查看器显示本地系统的目录

### 说明

首先，导入此 GUI 所需的必要模块。对于此项目，我们将需要使用模型/视图范式来查看计算机上的数据。有关模型/视图编程的更多信息，请参阅第 10 章。

`QFileSystemModel`类提供了我们需要的模型来访问本地文件系统上的数据。虽然此项目不包括，但您也可以使用`QFileSystemModel`来重命名或删除文件和目录，创建新目录，或将其与其他显示小部件一起使用，作为浏览器的一部分。

`QTreeView`类将用于以分层树视图显示模型的内容。

对于此 GUI，我们将创建一个`目录`菜单，其中包含允许用户查看特定目录或返回到根目录的操作。菜单系统如图 12-2 所示。

创建`QFileSystemModel`类的实例`model`，并将目录设置为系统上的根路径。

```python
self.model.setRootPath('') # 设置路径为系统的根路径
```

将`tree`对象的模型设置为使用`setModel()`显示文件系统的内容。要选择不同的目录，用户可以从菜单中选择`打开目录...`，将出现文件对话框。然后可以选择一个新的`directory`并将其设置为要显示在`tree`对象中的新根路径。

```python
self.tree.setRootIndex(self.model.index(directory))
```

![../images/490796_1_En_12_Chapter/490796_1_En_12_Fig2_HTML.jpg](img/490796_1_En_12_Fig2_HTML.jpg)

图 12-2

目录查看器 GUI 的菜单

## 项目 12.2 – 相机 GUI

在创建 GUI 时，有多种方法可以处理多个窗口的界面问题。你可以使用堆叠或标签式小部件，但这些方法一次只能显示一个窗口。另一种选择是使用停靠小部件，允许窗口浮动或用作辅助窗口。

对于这个项目，你将了解如何使用`QMdiArea`类设置多窗口 GUI。`QMdiArea`提供显示 MDI 窗口的区域。多文档界面（MDI）是一种允许用户同时处理多个窗口的界面类型。MDI 应用程序需要较少的内存资源，并使子窗口布局过程变得更加简单。

让我们看看如何使用`QCamera`类创建 MDI 应用程序（见列表 12-2）。

# camera.py

# 导入必要的模块
import os, sys
from PyQt5.QtWidgets import (QApplication, QMainWindow, QListWidget, QListWidgetItem, QLabel, QGroupBox, QPushButton, QVBoxLayout, QMdiArea, QMdiSubWindow,)
from PyQt5.QtMultimedia import QCamera, QCameraInfo, QCameraImageCapture
from PyQt5.QtMultimediaWidgets import QCameraViewfinder
from PyQt5.QtCore import Qt

class Camera(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上
        """
        self.setGeometry(100, 100, 600, 400)
        self.setWindowTitle('12.2 – Camera GUI')
        self.setupWindows()
        self.show()

    def setupWindows(self):
        """
        设置 QMdiArea 父窗口和子窗口。
        将本地系统上可用的相机作为列表小部件的项目。
        """
        # 如果不存在，则创建图像目录
        path = 'images'
        if not os.path.exists(path):
            os.makedirs(path)

        # 设置将显示在计算机上识别的
        # 相机的列表小部件。
        picture_label = QLabel("按 '空格键' 拍照。")
        camera_label = QLabel("可用相机")
        self.camera_list_widget = QListWidget()
        self.camera_list_widget.setAlternatingRowColors(True)

        # 将可用相机添加到列表中，以便在
        # 列表小部件中显示。使用 QCameraInfo() 列出可用相机。
        self.cameras = list(QCameraInfo().availableCameras())
        for camera in self.cameras:
            self.list_item = QListWidgetItem()
            self.list_item.setText(camera.deviceName())
            self.camera_list_widget.addItem(self.list_item)

        # 创建允许用户选择相机的按钮
        choose_cam_button = QPushButton("选择相机")
        choose_cam_button.clicked.connect(self.selectCamera)

        # 创建用于相机控制的子窗口的子小部件和布局
        controls_gbox = QGroupBox()
        controls_gbox.setTitle("相机控制")
        v_box = QVBoxLayout()
        v_box.addWidget(picture_label, alignment=Qt.AlignCenter)
        v_box.addWidget(camera_label)
        v_box.addWidget(self.camera_list_widget)
        v_box.addWidget(choose_cam_button)
        controls_gbox.setLayout(v_box)

        controls_sub_window = QMdiSubWindow()
        controls_sub_window.setWidget(controls_gbox)
        controls_sub_window.setAttribute(Qt.WA_DeleteOnClose)

        # 创建视图窗口子窗口
        self.view_finder_window = QMdiSubWindow()
        self.view_finder_window.setWindowTitle("相机视图")
        self.view_finder_window.setAttribute(Qt.WA_DeleteOnClose)

        # 创建用于管理子窗口的 QMdiArea 小部件
        mdi_area = QMdiArea()
        mdi_area.tileSubWindows()
        mdi_area.addSubWindow(self.view_finder_window)
        mdi_area.addSubWindow(controls_sub_window)

        # 将 mdi_area 小部件设置为窗口的中心小部件
        self.setCentralWidget(mdi_area)

    def setupCamera(self, cam_name):
        """
        创建并设置相机功能。
        """
        for camera in self.cameras:
            # 通过将 cam_name 与相机列表中的设备之一匹配来选择相机。
            if camera.deviceName() == cam_name:
                self.cam = QCamera(camera) # 构造 QCamera 设备
                # 创建相机视图窗口小部件并将其添加到视图窗口。
                self.view_finder = QCameraViewfinder()
                self.view_finder_window.setWidget(self.view_finder)
                self.view_finder.show()
                # 将视图窗口设置为显示视频
                self.cam.setViewfinder(self.view_finder)
                # QCameraImageCapture() 用于拍照或录制。
                self.image_capture = QCameraImageCapture(self.cam)
                # 配置相机以捕获静态图像。
                self.cam.setCaptureMode(QCamera.CaptureStillImage)
                self.cam.start() # 插槽以启动相机
            else:
                pass

    def selectCamera(self):
        """
        选择列表小部件中显示的可用相机之一的槽。
        """
        try:
            if self.list_item.isSelected():
                camera_name = self.list_item.text()
                self.setupCamera(camera_name)
            else:
                print("未选择相机。")
                pass
        except:
            print("未检测到相机。")

    def keyPressEvent(self, event):
        """
        处理按键事件，以便相机拍照。
        """
        if event.key() == Qt.Key_Space:
            try:
                self.cam.searchAndLock()
                self.image_capture.capture("images/")
                self.cam.unlock()
            except:
                print("视图中没有相机。")

# 运行程序
if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = Camera()
    sys.exit(app.exec_())

列表 12-2
创建 MDI 应用程序的示例代码

你的 GUI 应该与图 12-3 中的类似。

![../images/490796_1_En_12_Chapter/490796_1_En_12_Fig3_HTML.jpg](img/490796_1_En_12_Fig3_HTML.jpg)

图 12-3

相机 GUI 由多个窗口组成，允许用户选择可用相机并查看相机的视图窗口

### 说明

对于这个项目，我们将导入一些新的类。从 `QtWidgets` 模块，`QMdiArea` 和 `QMdiSubWindow` 类用于创建 MDI 窗口。

`QtMultimedia` 模块提供了访问音频、视频和相机功能等多种多媒体工具的接口。`QCamera` 类提供了与相机设备交互的接口。`QCameraInfo` 提供有关可用相机的信息。`QCameraImageCapture` 用于录制媒体。

从 `QtMultimediaWidgets` 模块，`QCameraViewfinder` 类设置相机视图窗口小部件。在摄影中，视图窗口用于聚焦和查看被拍摄的物体。

此应用程序包含两个子窗口，一个用于显示视图窗口，另一个用于列出您可以在 `QListWidget` 对象中选择的可用的相机。在 `setupWindows()` 方法中，标签、列表小部件和按钮被安排在 `QGroupBox` 小部件内部。用户可以从列表中选择相机。`选择相机` 按钮发出一个信号，该信号连接到 `selectCamera()` 槽。接下来，创建用于容纳子窗口的 `QMdiArea` 对象 `mdi_area`。这将是主窗口的中心小部件。

子窗口是 `QMdiSubWindow` 的实例。`mdi_area` 中的子窗口是相互关联的。在这个项目中，它们使用 `tileSubWindows()` 作为平铺排列。另一种选择是使用级联样式排列。

```
mdi_area.cascadeSubWindows()
```

提示

也可以向主窗口添加一个菜单栏来控制子窗口。例如，可以将子窗口设置为可复选的，以便关闭或重新打开它们。或者，菜单项可以允许用户在平铺或级联窗口之间切换。

如果用户单击按钮并选择了一个可用相机，则将调用 `setupCamera()` 方法。请参阅代码中的注释以了解如何设置视图窗口。此方法是从 Qt 文档网站改编的。⁴

使用 `QCameraImageCapture()`，用户还可以拍摄视图窗口的图片。图像捕获由 `keyPressEvent()` 处理。当按下空格键时，会拍照并保存到 `"images/"` 文件夹。如果该文件夹不存在，则会创建它。

## 项目 12.3 – 简单时钟 GUI

PyQt5 还提供了处理日期的类 `QDate`，或时间的类 `QTime`。`QDateTime` 类提供了处理日期和时间的函数。这三个类都包括处理时间相关特性的方法。

让我们简要了解一下 `QDateTime` 类。以下代码片段创建了一个 `QDateTime` 实例，使用 `currentDateTime()` 方法返回当前日期和时间：

```
date_time = QDateTime.currentDateTime()
print(date_time.toString(Qt.DefaultLocaleLongDate)))
```

当前日期和时间以以下格式（使用 `Qt.DefaultLocaleLongDate` 设置）打印到屏幕上：

```
2020 年 2 月 15 日 2:32:31 下午 CST
```

还有其他格式，包括更短的格式、ISO 8601 格式或 UTC 格式。`toString()` 方法将日期和时间作为字符串返回。`QDateTime` 还处理夏令时、不同的时区和时间的操作，如添加或减去月份、天数或小时。

如果您只需要处理单个日期和时间，`QDate` 和 `QTime` 也提供了类似的功能，您将在列表 12-3 中看到。

```
# clock.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel,
QVBoxLayout)
from PyQt5.QtCore import Qt, QDate, QTime, QTimer)
class DisplayTime(QWidget):
def __init__(self):
super().__init__()
self.initializeUI()
def initializeUI(self):
"""
初始化窗口并将其内容显示到屏幕上。
"""
self.setGeometry(100, 100, 250, 100)
self.setWindowTitle('12.3 – QDateTime 示例')
self.setStyleSheet("background-color: black")
self.setupWidgets()
# 创建计时器对象
timer = QTimer(self)
timer.timeout.connect(self.updateDateTime)
timer.start(1000)
self.show()
def setupWidgets(self):
"""
设置将显示当前日期和时间的标签。
"""
current_date, current_time = self.getDateTime()
self.date_label = QLabel(current_date)
self.date_label.setStyleSheet("color: white; font: 16px Courier")
self.time_label = QLabel(current_time)
self.time_label.setStyleSheet("""color: white;
border-color: white;
border-width: 2px;
border-style: solid;
border-radius: 4px;
padding: 10px;
font: bold 24px Courier""")
# 创建布局并添加小部件
v_box = QVBoxLayout()
v_box.addWidget(self.date_label, alignment=Qt.AlignCenter)
v_box.addWidget(self.time_label, alignment=Qt.AlignCenter)
self.setLayout(v_box)
def getDateTime(self):
"""
返回当前日期和时间。
"""
date = QDate.currentDate().toString(Qt.DefaultLocaleLongDate)
time = QTime.currentTime().toString("hh:mm:ss AP")
return date, time
def updateDateTime(self):
"""
更新日期和时间值的槽。
"""
date = QDate.currentDate().toString(Qt.DefaultLocaleLongDate)
time = QTime.currentTime().toString("hh:mm:ss AP")
self.date_label.setText(date)
self.time_label.setText(time)
return date, time
if __name__ == '__main__':
app = QApplication(sys.argv)
window = DisplayTime()
sys.exit(app.exec_())
```

列表 12-3
时钟 GUI 的代码

时钟应用程序如图 12-4 所示。

![../images/490796_1_En_12_Chapter/490796_1_En_12_Fig4_HTML.jpg](img/490796_1_En_12_Fig4_HTML.jpg)

图 12-4

显示当前日历日期和时钟时间的时钟 GUI

### 说明

首先导入必要的模块，包括来自 `QtCore` 模块的 `QDate`、`QTime` 和 `QTimer`。`QTimer` 类将用于创建 `timer` 对象以跟踪经过的时间并相应地更新包含日期和时间的标签。`timer` 在 `initializeUI()` 中设置，其 `timeout()` 信号连接到 `updateDateTime()` 槽。`timeout()` 信号每秒触发一次。

为了获取当前日期和时间，使用 `getDateTime()` 方法中的 `currentDate()` 和 `currentTime()` 方法检索值。然后返回并设置为 `current_date` 和 `current_time`。

```
current_date, current_time = self.getDateTime()
```

`date` 设置为使用 `Qt.DefaultLocaleLongDate` 格式，而 `time` 使用一系列字符创建一个格式字符串，显示小时（`hh`）、分钟（`mm`）、秒（`ss`）和上午或下午（`AP`）。

```
time = QTime.currentTime().toString("hh:mm:ss AP")
```

然后实例化、样式化和添加到布局中的标签将显示日期和时间。使用 `updateDateTime()` 方法更新标签的值。

## 项目 12.4 – 日历 GUI

本项目探讨了如何设置 `QCalendarWidget` 类并使用其一些功能。PyQt 使得将月历添加到您的应用程序变得非常容易。代码在列表 12-4 中提供，日历如图 12-5 所示。

`QCalendarWidget` 类提供了一个已经内置了许多其他有用的小部件和功能的日历。例如，日历已经包括一个水平标题，其中包含用于更改月份和年份的小部件，以及一个垂直标题，显示周数。该类还包括在日历上的日期、月份和年份更改时发出的信号。

在此应用程序中，`QDateEdit` 小部件用于限制用户可以选择的值，指定最小和最大值。

```
# 列表 12-4
# 日历 GUI 的代码
```

# calendar.py

导入必要的模块：

```python
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel, QCalendarWidget, QDateEdit, QGroupBox, QHBoxLayout, QGridLayout)
from PyQt5.QtCore import Qt, QDate
from PyQt5.QtGui import QFont
```

```python
style_sheet = """
QLabel{
padding: 5px;
font: 18px
}
QLabel#DateSelected{
font: 24px
}
QGroupBox{
border: 2px solid gray;
border-radius: 5px;
margin-top: 1ex;
font: 14px
}
"""
```

```python
class CalendarGUI(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并显示其内容到屏幕上。
        """
        self.setMinimumSize(500, 400)
        self.setWindowTitle('12.4 – 日历 GUI')
        self.createCalendar()
        self.show()

    def createCalendar(self):
        """
        设置日历、其他小部件和主窗口的布局。
        """
        self.calendar = QCalendarWidget()
        self.calendar.setGridVisible(True)
        self.calendar.setMinimumDate(QDate(1900, 1, 1))
        self.calendar.setMaximumDate(QDate(2200, 1, 1))
        # 当当前选定的日期改变时连接到 newDateSelection 信号槽
        self.calendar.selectionChanged.connect(self.newDateSelection)

        current = QDate.currentDate().toString(Qt.DefaultLocaleLongDate)
        self.current_label = QLabel(current)
        self.current_label.setObjectName("DateSelected")

        # 创建当前、最小和最大 QDateEdit 小部件
        min_date_label = QLabel("最小日期:")
        self.min_date_edit = QDateEdit()
        self.min_date_edit.setDisplayFormat("MMM d yyyy")
        self.min_date_edit.setDateRange(self.calendar.minimumDate(), self.calendar.maximumDate())
        self.min_date_edit.setDate(self.calendar.minimumDate())
        self.min_date_edit.dateChanged.connect(self.minDatedChanged)

        current_date_label = QLabel("当前日期:")
        self.current_date_edit = QDateEdit()
        self.current_date_edit.setDisplayFormat("MMM d yyyy")
        self.current_date_edit.setDate(self.calendar.selectedDate())
        self.current_date_edit.setDateRange(self.calendar.minimumDate(), self.calendar.maximumDate())
        self.current_date_edit.dateChanged.connect(self.selectionDateChanged)

        max_date_label = QLabel("最大日期:")
        self.max_date_edit = QDateEdit()
        self.max_date_edit.setDisplayFormat("MMM d yyyy")
        self.max_date_edit.setDateRange(self.calendar.minimumDate(), self.calendar.maximumDate())
        self.max_date_edit.setDate(self.calendar.maximumDate())
        self.max_date_edit.dateChanged.connect(self.maxDatedChanged)

        # 将小部件添加到组框并添加到网格布局
        dates_gb = QGroupBox("设置日期")
        dates_grid = QGridLayout()
        dates_grid.addWidget(self.current_label, 0, 0, 1, 2, Qt.AlignAbsolute)
        dates_grid.addWidget(min_date_label, 1, 0)
        dates_grid.addWidget(self.min_date_edit, 1, 1)
        dates_grid.addWidget(current_date_label, 2, 0)
        dates_grid.addWidget(self.current_date_edit, 2, 1)
        dates_grid.addWidget(max_date_label, 3, 0)
        dates_grid.addWidget(self.max_date_edit, 3, 1)
        dates_gb.setLayout(dates_grid)

        # 创建并设置主窗口的布局
        main_h_box = QHBoxLayout()
        main_h_box.addWidget(self.calendar)
        main_h_box.addWidget(dates_gb)
        self.setLayout(main_h_box)

    def selectionDateChanged(self, date):
        """
        当日历的选定日期改变时更新 current_date_edit。
        """
        self.calendar.setSelectedDate(date)

    def minDatedChanged(self, date):
        """
        更新日历的最小日期。
        更新 max_date_edit 以避免与最大和最小日期冲突。
        """
        self.calendar.setMinimumDate(date)
        self.max_date_edit.setDate(self.calendar.maximumDate())

    def maxDatedChanged(self, date):
        """
        更新日历的最大日期。
        更新 min_date_edit 以避免与最小和最大日期冲突。
        """
        self.calendar.setMaximumDate(date)
        self.min_date_edit.setDate(self.calendar.minimumDate())

    def newDateSelection(self):
        """
        当用户选择新日期时更新 current_label 和 current_date_edit 小部件中的日期。
        """
        date = self.calendar.selectedDate().toString(Qt.DefaultLocaleLongDate)
        self.current_date_edit.setDate(self.calendar.selectedDate())
        self.current_label.setText(date)
```

```python
if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setStyleSheet(style_sheet)
    window = CalendarGUI()
    sys.exit(app.exec_())
```

Listing 12-4 日历 GUI 代码

你的日历外观将很大程度上取决于你运行应用程序的平台。图 12-5 中展示了 MacOS 上日历的一个示例。

![../images/490796_1_En_12_Chapter/490796_1_En_12_Fig5_HTML.jpg](img/490796_1_En_12_Fig5_HTML.jpg)

图 12-5 显示日历、当前日期以及允许用户在指定时间范围内搜索日期的小部件的日历 GUI

### 说明

在导入用于日历 GUI 的模块后，使用 `style_sheet` 准备了 `QLabel` 和 `QGroupBox` 小部件的样式。

创建 `QCalendarWidget` 实例非常简单。

```python
self.calendar = QCalendarWidget()
```

接下来，我们设置了一些`calendar`对象的参数。将`setGridVisible()`设置为`True`将使网格线可见。为了指定用户可以在日历中选择的日期范围，我们设置了最小和最大日期值。

```
self.calendar.setMinimumDate(QDate(1900, 1, 1))
self.calendar.setMaximumDate(QDate(2200, 1, 1))
```

每当在`calendar`小部件中选择一个日期时，它都会发出一个`selectionChanged()`信号。此信号连接到`newDateSelection()`信号槽，该槽更新`current_label`和`current_date_edit`小部件上的日期。在`current_date_edit`小部件中选择一个值也会更改其他值。

`QCalendarWidget`类还具有许多函数，允许您配置其行为和外观。对于此项目，我们创建了三个`QDateEdit`小部件，允许用户更改日期范围的最小和最大值，以及日历中选定的当前日期。

可以使用`setDisplayFormat()`设置`QDateEdit`小部件中日期的显示格式。日期编辑对象还使用`setDateRange()`设置日期范围。以下代码是设置`min_date_edit`小部件日期范围的示例，使用之前为`calendar`对象设置的日期范围：

```
self.min_date_edit.setDateRange(self.calendar.minimumDate(), self.calendar.maximumDate())
```

当日期编辑小部件中的日期更改时，它会产生一个`dateChanged()`信号。每个`QDateEdit`小部件都连接到一个相应的槽，该槽将根据更改的日期编辑小部件更新日历的最小、最大或当前日期值。更改日期的方法改编自Qt文档网站.^(⁵)

最后，将标签和日期编辑小部件排列在`QGroupBox`中。

## 项目 12.5 – 挂挂人 GUI

PyQt可以用来创建各种不同类型的应用程序。在整个书中，我们已经看到了许多构建GUI的想法。对于下一个项目，我们将探讨如何使用`QPainter`和其他几个类来构建一个游戏 - 挂挂人。虽然挂挂人是一个简单的游戏，但它可以用来教授使用PyQt创建游戏的一些基本概念。代码在列表12-5中给出，界面如图12-6所示。

对于此应用程序，玩家可以从二十六个英文字母中选择一个来猜测未知单词中的一个字母。随着每个字母的选择，它们将在窗口中禁用。如果字母正确，它将被揭示给玩家。否则，在屏幕上绘制挂挂人身体的一部分。如果所有字母都正确猜测，则玩家获胜。总共有六次机会。

无论玩家赢还是输，都会显示一个对话框来通知玩家，并允许他们退出或继续游戏。

# hangman.py

导入必要的模块

```python
import sys, random
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QPushButton, QLabel, QFrame, QButtonGroup, QHBoxLayout, QVBoxLayout, QMessageBox, QSizePolicy)
from PyQt5.QtCore import Qt, QRect, QLine
from PyQt5.QtGui import QPainter, QPen, QBrush, QColor
```

样式表定义

```python
style_sheet = """
QWidget{
background-color: #FFFFFF
}
QLabel#Word{
font: bold 20px;
qproperty-alignment: AlignCenter
}
QPushButton#Letters{
background-color: #1FAEDE;
color: #D2DDE1;
border-style: solid;
border-radius: 3px;
border-color: #38454A;
font: 28px
}
QPushButton#Letters:pressed{
background-color: #C86354;
border-radius: 4px;
padding: 6px;
color: #DFD8D7
}
QPushButton#Letters:disabled{
background-color: #BBC7CB
}
"""
```

## 绘图标签类

挂人游戏在 `QLabel` 对象上绘制，而不是在主窗口上。这个类处理绘制。

```python
class DrawingLabel(QLabel):
    def __init__(self, parent):
        super().__init__(parent)
        # 变量用于定位绘制
        self.height = 200
        self.width = 300
        # 变量用于跟踪错误的猜测
        self.incorrect_letter = False
        self.incorrect_turns = 0
        # 存储身体部分的列表
        self.part_list = []

    def drawHangmanBackground(self, painter):
        """
        绘制绞刑架。
        """
        painter.setBrush(QBrush(QColor("#000000")))
        # drawRect(x, y, width, height)
        painter.drawRect((self.width / 2) - 40, self.height, 150, 4)
        painter.drawRect(self.width / 2, 0, 4, 200)
        painter.drawRect(self.width / 2, 0, 60, 4)
        painter.drawRect((self.width / 2) + 60, 0, 4, 40)

    def drawHangmanBody(self, painter):
        """
        创建并绘制挂人游戏的身体部分。
        """
        if "head" in self.part_list:
            head = QRect((self.width / 2) + 42, 40, 40, 40)
            painter.setPen(QPen(QColor("#000000"), 3))
            painter.setBrush(QBrush(QColor("#FFFFFF")))
            painter.drawEllipse(head)
        if "body" in self.part_list:
            body = QRect((self.width / 2) + 60, 80, 2, 55)
            painter.setBrush(QBrush(QColor("#000000")))
            painter.drawRect(body)
        if "right_arm" in self.part_list:
            right_arm = QLine((self.width / 2) + 60, 85,
                              (self.width / 2) + 50, (self.height / 2) + 30)
            pen = QPen(Qt.black, 3, Qt.SolidLine)
            painter.setPen(pen)
            painter.drawLine(right_arm)
        if "left_arm" in self.part_list:
            left_arm = QLine((self.width / 2) + 62, 85,
                             (self.width / 2) + 72, (self.height / 2) + 30)
            painter.drawLine(left_arm)
        if "right_leg" in self.part_list:
            right_leg = QLine((self.width / 2) + 60, 135,
                              (self.width / 2) + 50, (self.height / 2) + 75)
            painter.drawLine(right_leg)
        if "left_leg" in self.part_list:
            left_leg = QLine((self.width / 2) + 62, 135,
                             (self.width / 2) + 72, (self.height / 2) + 75)
            painter.drawLine(left_leg)
        # 重置变量
        self.incorrect_letter = False

    def paintEvent(self, event):
        """
        构建 `QPainter` 并处理绘图事件。
        """
        painter = QPainter(self)
        self.drawHangmanBackground(painter)
        if self.incorrect_letter == True:
            self.drawHangmanBody(painter)
        painter.end()
```

## 主窗口类

```python
class Hangman(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上。
        """
        self.setFixedSize(400, 500)
        self.setWindowTitle('12.5 - Hangman GUI')
        self.newGame()
        self.show()

    def newGame(self):
        """
        创建新的挂人游戏。
        """
        self.setupHangmanBoard()
        self.setupWord()
        self.setupBoard()

    def setupHangmanBoard(self):
        """
        设置用于显示挂人游戏的标签对象。
        """
        self.hangman_label = DrawingLabel(self)
        self.hangman_label.setSizePolicy(QSizePolicy.Expanding, QSizePolicy.Expanding)

    def setupWord(self):
        """
        打开单词文件并选择随机单词。
        创建将显示'_'的标签，取决于单词的长度。
        """
        words = self.openFile()
        self.chosen_word = random.choice(words).upper()
        #print(self.chosen_word)
        # 跟踪正确的猜测
        self.correct_counter = 0
        # 跟踪标签对象。
        # 用于更新标签上的文本
        self.labels = []
        word_h_box = QHBoxLayout()
        for letter in self.chosen_word:
            self.letter_label = QLabel("___")
            self.labels.append(self.letter_label)
            self.letter_label.setObjectName("Word")
            word_h_box.addWidget(self.letter_label)
        self.word_frame = QFrame()
        self.word_frame.setLayout(word_h_box)

    def setupBoard(self):
        """
        设置键盘和主窗口的对象和布局。
        """
        top_row_list = ["A", "B", "C", "D", "E", "F", "G", "H"]
        mid_row_list = ["I", "J", "K", "L", "M", "N", "O", "P", "Q"]
        bot_row_list = ["R", "S", "T", "U", "V", "W", "X", "Y", "Z"]
        # 创建按钮组以跟踪字母
        self.keyboard_bg = QButtonGroup()
        # 设置顶部行的键
        top_row_h_box = QHBoxLayout()
        for letter in top_row_list:
            button = QPushButton(letter)
            button.setObjectName("Letters")
            top_row_h_box.addWidget(button)
            self.keyboard_bg.addButton(button)
        top_frame = QFrame()
        top_frame.setLayout(top_row_h_box)
        # 设置中间行的键
        mid_row_h_box = QHBoxLayout()
        for letter in mid_row_list:
            button = QPushButton(letter)
            button.setObjectName("Letters")
            mid_row_h_box.addWidget(button)
            self.keyboard_bg.addButton(button)
        mid_frame = QFrame()
        mid_frame.setLayout(mid_row_h_box)
        # 设置底部行的键
        bot_row_h_box = QHBoxLayout()
        for letter in bot_row_list:
            button = QPushButton(letter)
            button.setObjectName("Letters")
            bot_row_h_box.addWidget(button)
            self.keyboard_bg.addButton(button)
        bot_frame = QFrame()
        bot_frame.setLayout(bot_row_h_box)
        # 将按钮组中的按钮连接到槽
        self.keyboard_bg.buttonClicked.connect(self.buttonPushed)
        keyboard_v_box = QVBoxLayout()
        keyboard_v_box.addWidget(top_frame)
        keyboard_v_box.addWidget(mid_frame)
        keyboard_v_box.addWidget(bot_frame)
        keyboard_frame = QFrame()
        keyboard_frame.setLayout(keyboard_v_box)
        # 创建主布局并添加小部件
        main_v_box = QVBoxLayout()
        main_v_box.addWidget(self.hangman_label)
        main_v_box.addWidget(self.word_frame)
        main_v_box.addWidget(keyboard_frame)
        # 创建主窗口的中心小部件
        central_widget = QWidget()
        central_widget.setLayout(main_v_box)
        self.setCentralWidget(central_widget)

    def buttonPushed(self, button):
        """
        处理按钮组和游戏逻辑。
        """
        button.setEnabled(False)
        body_parts_list = ["head", "body", "right_arm",
                           "left_arm", "right_leg", "left_leg"]
        # 当用户猜测错误且错误次数不等于 6（身体部分的数量）时。
        if button.text() not in self.chosen_word and self.hangman_label.incorrect_turns <= 5:
            self.hangman_label.incorrect_turns += 1
            index = self.hangman_label.incorrect_turns - 1
            self.hangman_label.part_list.append(body_parts_list[index])
            self.hangman_label.incorrect_letter = True
        # 当选择正确的字母时，更新标签和
        # 正确计数器。
        elif button.text() in self.chosen_word and self.hangman_label.incorrect_turns <= 5:
            self.hangman_label.incorrect_letter = True
            for i in range(len(self.chosen_word)):
                if self.chosen_word[i] == button.text():
                    self.labels[i].setText(button.text())
                    self.correct_counter += 1
            # 在检查获胜条件之前调用 update
            self.update()
            # 用户获胜时，正确字母的数量等于
            # 单词的长度。
            if self.correct_counter == len(self.chosen_word):
                self.displayDialogs("win")
        # 如果错误次数等于身体部分的数量，则游戏结束。向用户显示单词。
        if self.hangman_label.incorrect_turns == 6:
            for i in range(len(self.chosen_word)):
                self.labels[i].setText(self.chosen_word[i])
            self.displayDialogs("game_over")

    def openFile(self):
        """
        打开 `words.txt` 文件。
        """
        try:
            with open("files/words.txt", 'r') as f:
                word_list = f.read().splitlines()
                return word_list
        except FileNotFoundError:
            print("File Not Found.")
            ex_list = ["nofile"]
            return ex_list

    def displayDialogs(self, text):
        """
        显示获胜和游戏结束对话框。
        """
        if text == "win":
            message = QMessageBox().question(self, "Win!",
                                             "You Win!\nNEW GAME?", QMessageBox.Yes | QMessageBox.No, QMessageBox.No)
        elif text == "game_over":
            message = QMessageBox().question(self, "Game Over",
                                             "Game Over\nNEW GAME?", QMessageBox.Yes | QMessageBox.No, QMessageBox.No)
        if message == QMessageBox.No:
            self.close()
        else:
            self.newGame()
```

## 主程序入口

```python
if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setStyleSheet(style_sheet)
    window = Hangman()
    sys.exit(app.exec_())
```

Listing 12-5
这是挂人 GUI 的代码

The finished hangman GUI can be seen in Figure 12-6.

![../images/490796_1_En_12_Chapter/490796_1_En_12_Fig6_HTML.jpg](img/490796_1_En_12_Fig6_HTML.jpg)

图 12-6

Hangman 应用程序。你能救他吗？

### 说明

Hangman GUI 中使用了多种类，包括来自 `QtWidgets` 的不同小部件，以及来自 `QtCore` 和 `QtGui` 的用于绘制的类。然后我们创建了一个样式表来设置小部件的样式属性，并处理按钮被按下时的外观。

此程序包含两个类，`DrawingLabel` 和 `Hangman`。

#### 创建绘图类

`DrawingLabel` 类从 `QLabel` 继承，并处理将在主窗口的标签对象上绘制的不同绘制事件。在从 `QLabel` 继承的类中调用 `paintEvent()` 函数，这样绘制事件就会在标签上发生，不会被主窗口覆盖。

为了使用此类，在 `Hangman` 类中创建了一个实例：

```
self.hangman_label = DrawingLabel(self)
```

`paintEvent()` 函数设置 `QPainter` 并处理两种绘制方法，`drawHangmanBackground()`，它将 Hangman 游戏的绞刑架绘制到标签上，以及 `drawHangmanBody()`，它只绘制包含在 `part_list` 中的身体部分。

#### 创建主窗口类

Hangman 类首先初始化 GUI 窗口并调用 `newGame()` 方法。首先，创建 Hangman 板作为 `DrawingLabel` 类的实例。然后，`setupBoard()` 从 `words.txt` 文件中选择一个随机单词。代表所选单词字母的标签被替换为下划线字符，追加到 `labels` 列表，并添加到 `word_frame` 对象的水平布局中。

最后，我们需要在 `setupBoard()` 中设置键盘按钮、布局和游戏逻辑。由一个 `QButtonGroup` 对象 `keyboard_bg` 控制的三排按钮代表字母表中的字母。当按下按钮时，它生成一个信号，调用 `buttonPushed` 槽。

当按下按钮时，它被禁用。

```
button.setEnabled(False)
```

身体部分列表包含六个身体部分名称。如果玩家猜错了字母，名称将被追加到 `part_list` 并在 `drawHangmanBody()` 函数中检查。使用此方法确保在调用 `paintEvent()` 时，所有必要的部分都以其不同的样式绘制。否则，如果玩家猜对了，标签将更新以显示正确的字母在适当的位置。

如果玩家赢了或输了，将出现一个 `QMessageBox`，允许用户关闭应用程序或继续。如果选择“是”，则调用 `newGame()`。

## 项目 12.6 - 网络浏览器 GUI

网络浏览器是一个图形用户界面，允许访问万维网上的信息（见清单 12-6）。用户可以在地址栏中输入统一资源定位符（URL），并从网络服务器请求网站内容，在本地设备上显示，包括文本、图像和视频数据。URL 通常以 `http` 前缀开头，用于获取和传输请求的网页，或以 `https` 开头，用于浏览器和网站之间的加密通信。

Qt 提供了大量的网络通信、WebSocket 支持、访问万维网支持等类。此项目介绍了 PyQt 的用于将 Web 集成到 GUI 中的类。

对于以下项目，我们将查看 `QtWebEngine`，特别是用于创建基于小部件的 Web 应用程序的 `QtWebEngineWidgets` 模块。`QtWebEngine` 提供了一个可以用于将 Web 内容嵌入到应用程序中的 Web 浏览器引擎。`QtWebEngine` 模块使用 Chromium 作为其后端。Chromium 是来自 Google 的开源软件，可用于创建网络浏览器。

网络浏览器 GUI 作为创建自己的网络浏览器的框架，包括以下功能：

*   能够通过使用应用程序菜单或快捷键热键打开多个窗口和标签页

*   由后退、前进、刷新、停止和主页按钮以及用于输入 URL 的地址栏组成的导航栏

*   使用 `QWebEngineView` 创建的 Web 引擎视图小部件

*   状态栏

*   进度条向用户传达有关加载网页的反馈

注意

当您运行此程序时，如果收到“没有模块名为：`PyQt5.QtWebEngineWidgets`”的错误消息，则需要安装 `QtWebEngineWidgets` 模块。要解决这个问题，请在命令行中输入以下命令：`pip3 install PyQtWebEngine`。

# web_browser.py

导入必要的模块

```python
import os, sys
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QLabel, QLineEdit, QDesktopWidget, QTabWidget, QHBoxLayout, QVBoxLayout, QAction, QToolBar, QProgressBar, QStatusBar)
from PyQt5.QtCore import QSize, QUrl
from PyQt5.QtGui import QIcon
from PyQt5.QtWebEngineWidgets import QWebEngineView
```

```python
style_sheet = """
QTabWidget:pane{
border: none
}
"""
```

```python
class WebBrowser(QMainWindow):
    def __init__(self):
        super().__init__()
        # 创建列表来跟踪新窗口、标签页和 URL
        self.window_list = []
        self.list_of_web_pages = []
        self.list_of_urls = []
        self.initializeUI()

    def initializeUI(self):
        self.setMinimumSize(300, 200)
        self.setWindowTitle("12.6 – 网络浏览器")
        self.setWindowIcon(QIcon(os.path.join('images', 'pyqt_logo.png')))
        self.positionMainWindow()
        self.createMenu()
        self.createToolbar()
        self.createTabs()
        self.show()

    def createMenu(self):
        """
        设置菜单栏。
        """
        new_window_act = QAction('新建窗口', self)
        new_window_act.setShortcut('Ctrl+N')
        new_window_act.triggered.connect(self.openNewWindow)

        new_tab_act = QAction('新建标签页', self)
        new_tab_act.setShortcut('Ctrl+T')
        new_tab_act.triggered.connect(self.openNewTab)

        quit_act = QAction("退出浏览器", self)
        quit_act.setShortcut('Ctrl+Q')
        quit_act.triggered.connect(self.close)

        # 创建菜单栏
        menu_bar = self.menuBar()
        menu_bar.setNativeMenuBar(False)

        # 创建文件菜单并添加操作
        file_menu = menu_bar.addMenu('文件')
        file_menu.addAction(new_window_act)
        file_menu.addAction(new_tab_act)
        file_menu.addSeparator()
        file_menu.addAction(quit_act)

        self.status_bar = QStatusBar()
        self.setStatusBar(self.status_bar)

    def createToolbar(self):
        """
        设置导航工具栏。
        """
        tool_bar = QToolBar("地址栏")
        tool_bar.setIconSize(QSize(30, 30))
        self.addToolBar(tool_bar)

        # 创建工具栏操作
        back_page_button = QAction(QIcon(os.path.join('icons', 'back.png')), "后退", self)
        back_page_button.triggered.connect(self.backPageButton)

        forward_page_button = QAction(QIcon(os.path.join('icons', 'forward.png')), "前进", self)
        forward_page_button.triggered.connect(self.forwardPageButton)

        refresh_button = QAction(QIcon(os.path.join('icons', 'refresh.png')), "刷新", self)
        refresh_button.triggered.connect(self.refreshButton)

        home_button = QAction(QIcon(os.path.join('icons', 'home.png')), "主页", self)
        home_button.triggered.connect(self.homeButton)

        stop_button = QAction(QIcon(os.path.join('icons', 'stop.png')), "停止", self)
        stop_button.triggered.connect(self.stopButton)

        # 设置地址栏
        self.address_line = QLineEdit()
        # addAction()在这里仅用于在行编辑中显示图标
        self.address_line.addAction(QIcon('icons/search.png'), QLineEdit.LeadingPosition)
        self.address_line.setPlaceholderText("输入网站地址")
        self.address_line.returnPressed.connect(self.searchForUrl)

        tool_bar.addAction(home_button)
        tool_bar.addAction(back_page_button)
        tool_bar.addAction(forward_page_button)
        tool_bar.addAction(refresh_button)
        tool_bar.addWidget(self.address_line)
        tool_bar.addAction(stop_button)

    def createTabs(self):
        """
        创建 `QTabWidget` 对象和不同的页面。
        处理标签页关闭的情况。
        """
        self.tab_bar = QTabWidget()
        self.tab_bar.setTabsClosable(True) # 在标签页上添加关闭按钮
        self.tab_bar.setTabBarAutoHide(True) # 当标签页少于 2 个时隐藏标签栏
        self.tab_bar.tabCloseRequested.connect(self.closeTab)

        # 创建标签页
        self.main_tab = QWidget()
        self.tab_bar.addTab(self.main_tab, "新建标签页")

        # 调用设置每个页面的方法
        self.setupTab(self.main_tab)
        self.setCentralWidget(self.tab_bar)

    def setupWebView(self):
        """
        创建用于查看网页的 `QWebEngineView` 对象。设置主页面，并处理 `web_view` 信号。
        """
        web_view = QWebEngineView()
        web_view.setUrl(QUrl("https://google.com"))

        # 创建在状态栏中显示的页面加载进度条。
        self.page_load_pb = QProgressBar()
        self.page_load_label = QLabel()
        web_view.loadProgress.connect(self.updateProgressBar)

        # 在地址栏中显示 URL
        web_view.urlChanged.connect(self.updateUrl)

        ok = web_view.loadFinished.connect(self.updateTabTitle)
        if ok:
            # 网页加载完成
            return web_view
        else:
            print("请求超时。")

    def setupTab(self, tab):
        """
        创建单个标签页和小部件。将标签页的 URL 和 `web_view` 添加到相应的列表中。
        更新地址栏，如果用户切换标签页。
        """
        # 创建将在页面上显示的 `web_view`。
        self.web_page = self.setupWebView()
        tab_v_box = QVBoxLayout()
        # 设置布局的左、上、右、下边距。
        tab_v_box.setContentsMargins(0,0,0,0)
        tab_v_box.addWidget(self.web_page)

        # 将新的 `web_page` 和 URL 添加到相应的列表中
        self.list_of_web_pages.append(self.web_page)
        self.list_of_urls.append(self.address_line)
        self.tab_bar.setCurrentWidget(self.web_page)

        # 如果用户切换页面，更新地址栏以反映当前页面。
        self.tab_bar.currentChanged.connect(self.updateUrl)
        tab.setLayout(tab_v_box)

    def openNewWindow(self):
        """
        创建 `WebBrowser` 类的新的实例。
        """
        new_window = WebBrowser()
        new_window.show()
        self.window_list.append(new_window)

    def openNewTab(self):
        """
        创建新的标签页。
        """
        new_tab = QWidget()
        self.tab_bar.addTab(new_tab, "新建标签页")
        self.setupTab(new_tab)

        # 更新 `tab_bar` 索引以跟踪新的标签页。
        # 加载新页面的 URL。
        tab_index = self.tab_bar.currentIndex()
        self.tab_bar.setCurrentIndex(tab_index + 1)
        self.list_of_web_pages[self.tab_bar.currentIndex()].load(QUrl("https://google.com"))

    def updateProgressBar(self, progress):
        """
        更新状态栏中的进度条。
        这为用户提供反馈，表明页面仍在加载。
        """
        if progress < 100:
            self.page_load_pb.setVisible(progress)
            self.page_load_pb.setValue(progress)
            self.page_load_label.setVisible(progress)
            self.page_load_label.setText("正在加载页面... ({}/100)".format(str(progress)))
            self.status_bar.addWidget(self.page_load_pb)
            self.status_bar.addWidget(self.page_load_label)
        else:
            self.status_bar.removeWidget(self.page_load_pb)
            self.status_bar.removeWidget(self.page_load_label)

    def updateTabTitle(self):
        """
        更新标签页的标题以反映网站。
        """
        tab_index = self.tab_bar.currentIndex()
        title = self.list_of_web_pages[self.tab_bar.currentIndex()].page().title()
        self.tab_bar.setTabText(tab_index, title)

    def updateUrl(self):
        """
        更新地址栏中的 URL 以反映当前显示的页面。
        """
        url = self.list_of_web_pages[self.tab_bar.currentIndex()].page().url()
        formatted_url = QUrl(url).toString()
        self.list_of_urls[self.tab_bar.currentIndex()].setText(formatted_url)

    def searchForUrl(self):
        """
        发送请求以加载 URL。
        """
        url_text = self.list_of_urls[self.tab_bar.currentIndex()].text()
        # 将 http 添加到 URL
        url = QUrl(url_text)
        if url.scheme() == "":
            url.setScheme("http")
        # 请求 URL
        if url.isValid():
            self.list_of_web_pages[self.tab_bar.currentIndex()].page().load(url)
        else:
            url.clear()

    def backPageButton(self):
        tab_index = self.tab_bar.currentIndex()
        self.list_of_web_pages[tab_index].back()

    def forwardPageButton(self):
        tab_index = self.tab_bar.currentIndex()
        self.list_of_web_pages[tab_index].forward()

    def refreshButton(self):
        tab_index = self.tab_bar.currentIndex()
        self.list_of_web_pages[tab_index].reload()

    def homeButton(self):
        tab_index = self.tab_bar.currentIndex()
        self.list_of_web_pages[tab_index].setUrl(QUrl("https://google.com"))

    def stopButton(self):
        tab_index = self.tab_bar.currentIndex()
        self.list_of_web_pages[tab_index].stop()

    def closeTab(self, tab_index):
        """
        当点击标签页上的关闭按钮时发出此信号。
        索引是要删除的标签页的索引。
        """
        self.list_of_web_pages.pop(tab_index)
        self.list_of_urls.pop(tab_index)
        self.tab_bar.removeTab(tab_index)

    def positionMainWindow(self):
        """
        使用 `QDesktopWidget` 类访问有关您屏幕的信息，并在启动新应用程序时使用它来定位应用程序窗口。
        """
        desktop = QDesktopWidget().screenGeometry()
        screen_width = desktop.width()
        screen_height = desktop.height()
        self.setGeometry(0, 0, screen_width, screen_height)
```

```python
if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setStyleSheet(style_sheet)
    window = WebBrowser()
    app.exec_()
```

Listing 12-6 网络浏览器 GUI 代码

您的应用程序应类似于图 12-7。

![../images/490796_1_En_12_Chapter/490796_1_En_12_Fig7_HTML.jpg](img/490796_1_En_12_Fig7_HTML.jpg)

图 12-7

显示菜单栏、工具栏、不同标签页、我的博客 RedHuli 的标志以及底部进度条的网页浏览器 GUI

### 说明

在这个应用程序中引入了两个新的类——`QUrl` 用于管理和构建 URL，`QWebEngineView` 用于创建渲染 Web 内容的主要组件，即网页引擎视图（在代码中用 `web_view` 表示）。

在调用 `initializeUI()` 之前，我们需要实例化几个列表，这些列表将包含新的窗口、查看的网页以及每个标签的 URL。此项目还调用 `setWindowIcon()` 来包含应用程序图标，但由于系统指南，它将不会在 MacOS 上显示。

`initializeUI()` 中调用了三个主要方法。第一个是 `createMenu()`，用于设置主菜单和状态栏。菜单包括创建新窗口、新标签页和关闭应用程序的操作和快捷键。

接下来是 `createToolbar()` 方法，用于创建网页浏览器的导航栏。`tool_bar` 包含在网页之间导航的按钮，以及用于输入和显示 URL 的 `QLineEdit` 小部件。每个按钮在 `triggered` 时都会发出一个信号，该信号连接到适当的槽。例如，如果按下 `back_page_button`，则将调用 `backPageButton()` 槽。

```python
def backPageButton(self):
    tab_index = self.tab_bar.currentIndex()
    self.list_of_web_pages[tab_index].back()
```

我们正在查看的标签的当前索引存储在 `tab_index` 中。然后在该当前标签的 `web_view` 对象上调用 `back()` 方法。如果 `tab_index` 不是 `0`，则用户可以通过之前查看的网页进行导航。`back()` 方法是 `QWebEngineView` 类中包含的几个功能之一。其他导航方法包括 `forward()`、`reload()` 和 `stop()`，这些方法也用于其他 `tool_bar` 按钮。

当用户在 `QLineEdit` 小部件中输入网址并按下回车键时，我们会检查 URL 是否以正确的方案（如 `http`、`https` 或 `file`）开头。如果没有有效的方案，则将 `http` 添加到 URL 的开头。如果 URL 符合标准编码规则，则发送请求到 `load()` 网站。

#### 创建网页浏览器的标签页

第三个方法 `createTabs()` 用于处理创建标签小部件和网页视图对象。首先，我们需要创建一个 `QTabWidget`，它将显示每个单独标签的网页视图。有关设置标签小部件的更多详细信息，请参阅第 6 章。

更改了 `tab_bar` 小部件的一些参数，以便每个标签都包含一个关闭按钮，并且如果只剩下一个标签，则标签栏将不会显示。这有助于确保主窗口中始终至少有一个标签。如果关闭标签，则调用 `closeTab()` 槽。该标签的相应 URL 和网页视图项也将从 `list_of_urls` 和 `list_of_web_pages` 列表中删除。

创建 `main_tab` 标签，将其添加到 `tab_bar` 中，然后传递给 `setupTab()` 方法。将 `tab_bar` 小部件设置为主窗口的中心小部件。在设置标签页的页面时，我们首先需要创建一个网页视图对象。

##### 创建网页视图

`setupWebView()` 函数创建 `QWebEngineView` 类的实例 `web_view`，并将网页视图的 URL 设置为显示 Google 网页。

```python
web_view.setUrl(QUrl("https://google.com"))
```

要在应用程序中创建基本网页视图实例，您只需要创建一个 `QWebEngineView` 对象，使用 `load()` 方法将网页加载到网页视图小部件中，然后调用 `show()`。以下代码显示了设置简单网页视图小部件的过程：

```python
web_view = QWebEngineView()
web_view.load(QUrl("https://google.com"))
web_view.show()
```

网页加载完成后，连接到 `updateUrl()` 的 `urlChanged()` 信号会更改 `address_line` 中显示的 URL。我们可以使用 `loadFinished()` 信号来告诉当前标签使用 `updateTabTitle()` 槽更新其标题并返回 `web_view` 小部件。

接下来，创建用于容纳网页视图小部件的布局，将当前标签的 URL 和 `web_page` 对象添加到 `list_of_urls` 和 `list_of_web_pages` 列表中，并设置当前标签页的布局。`web_page` 对象是从 `setupWebView()` 返回的 `web_view` 小部件，并在标签页的页面中显示。

最后，为了处理用户在标签之间切换的情况，`QTabWidget` 有 `currentChanged()` 信号。如果选择不同的标签，则连接的槽 `updateUrl()` 将更改 `address_line` 中显示的 URL。

##### 将 `QProgressBar` 添加到状态栏

在 `setupWebView()` 中，还创建了一个进度条和标签，它们将用于在浏览器状态栏中显示网页的加载进度。当生成 `loadProgress()` 信号时，将调用 `updateProgressBar()` 槽。

```python
web_view.loadProgress.connect(self.updateProgressBar)
```

`loadProgress()` 函数返回一个 `int` 值，我们可以用它来跟踪页面加载了多少。当 `progress` 小于 `100` 时，进度条和标签都会显示，并且它们的值都会设置。以下代码显示了显示进度条的代码：

```python
self.page_load_pb.setVisible(progress)
self.page_load_pb.setValue(progress)
```

然后将小部件添加到状态栏。

```python
self.status_bar.addWidget(self.page_load_pb)
```

当页面加载完成时，我们调用 `removeWidget()` 来删除进度条和标签。图 12-7 的底部可以看到进度条的示例。

> **注意**
>
> 创建网页浏览器是一个非常庞大的任务。有许多主题没有包含在这个项目中，例如使用 `QtWebEngineCore` 访问 HTTP 饼干、使用 `QWebEngineHistory` 与浏览器历史记录一起工作、管理连接和客户端证书、使用 `QNetworkProxy` 支持代理、使用 JavaScript、从网站下载内容等。如果您需要使用 `QtWebEngine` 进行更高级的项目，我们绝对鼓励您研究这些主题。

### 摘要

在本章中，您看到了构建更大项目结构的不同 GUI 应用程序，例如相机 GUI 或网页浏览器 GUI。其他项目介绍了您可能能够包含在其他程序中的组件，例如目录查看器 GUI、时钟 GUI 或日历 GUI。在 Hangman GUI 的情况下，创建了一个完整的程序，希望这能为您提供设计其他程序的想法。

我们探讨了使用 PyQt5 和 Python 设计图形用户界面的各种主题，包括不同类型的控件、类和布局。我们看到了如何美化界面，如何添加菜单，以及如何使用 Qt Designer 使创建应用程序更加简单。

我们还涵盖了几个高级主题，例如使用剪贴板、SQL 和多线程应用程序。

附录 A 将详细介绍本书中使用的 PyQt5 类，以及一些在前几章中没有空间包含的其他类。

附录 B 用于刷新您对本书中使用的关键 Python 概念的了解。

您的反馈和问题总是受欢迎的。非常感谢您与我一起踏上这段旅程，为您创建此指南。

# 脚注 1 2 索引 A

`about()` 方法

账户管理 GUI 编辑数据输入/更新/删除项目部分

`QSqlQuery` `QSqlRelationalDelegate` `QSqlRelationalTableModel` 类 `QSqlTableModel` 类 表账户

`动作编辑停靠小部件`

`addAction()` 方法

`addBindValue()` 方法

`addButton()` 方法

`addDatabase()` 函数

`addItem()` 方法

`addLayout()` 方法

`addMenu()` 方法

`addStretch()` 方法

`addWidget()/addLayout()` 方法

`addWidget()` 方法

# B

`backgroundTab()` 方法

绑定

布尔数据类型

`buttonClicked()` 函数

按钮小部件

`ButtonWindow` 类

# C

`calculateTotal()` 方法

日历 GUI

导入模块

摄像头 GUI

MDI 应用程序

摄像头的取景器

层叠样式表 (CSS)

`cb_text` 小部件

中央处理单元 (CPU)

`central_widget`

`changeHeader()` 方法

类别

对话框

事件处理

布局管理器

`QApplication` `QWidget`

`clearEntries()` 函数

`clicked()` 信号

`clickLogin()` 方法

剪贴板

`clipboard_dock` 小部件

`closeEvent()` 方法

`close()` 函数

条件语句

`if-elif-else` `for` 循环 `while` 循环

`confirmSignUp()` 函数

快捷菜单/下拉菜单

`copyFromClipboard()` 方法

`createClipboard()` 方法

`createConnection()` 方法

`createMenu()` 方法

`createNewUser()` 方法

`createNotepadWidget()` 方法

`createTable()` 方法

`cubicTo()` 方法

`currentChanged()` 信号

`currentColumn()` 方法

`currentDate()` 方法

`currentDateTime()` 方法

`current_date_edit` 小部件

`currentTime()` 方法

自定义信号

# D

`dataChanged()` 方法

`dateChanged()` 信号

数据结构

字典

列表

集合

元组

`def()` 语句

对话框

目录查看器 GUI

嵌套文件系统

菜单

模型/视图范式

`displayButton` 函数

`displayCheckBoxes()` 方法

`displayLabels()` 方法

`displayMessageBox()` 方法

显示小部件

`QGraphicsView` `QLabel` `QLCDNumber` `QProgressBar`

`drawBackground()` 方法

`drawCurves()` 方法

`drawLine()` 方法

`drawOnCanvas()` 方法

`drawPoint()` 方法

`drawRect()` 方法

`drawText()` 方法

动态绑定

# E

`EntryWindow` 类

事件处理

# F

食物订购 GUI

应用样式表

代码设计配置文件详细信息选项卡

`QGroupBox` 小部件

`QRadioButton` `QTabWidget` 类类型

`formWidgets()` 方法

# G

`getDouble()` 方法

`getInt()` 方法

`getItem()` 方法

`getMultiLineText()` 方法

`getOpenFileName()` 方法

`getPixelValues()` 方法

`getText()` 方法

渐变

图形用户界面 (GUI)

图形视图框架

GUI，拖放

GUI，便签

# H

挂挂人 GUI 代码

`DrawingLabel` 类

`newGame()` 方法

`hasText()` 方法

# I, J

`ImageDemo` 类

`initializeUI()` 函数

`__init__()` 方法

输入小部件

`QComboBox` 类 `QLineEdit`

接口设计

解释型语言

`isChecked()` 方法

`isValid()` 方法

项目视图

# K

键盘 GUI

应用布局，Qt Designer

创建/编辑 Python 代码

编辑信号/槽模式

框架对象

网格布局

`keypad.ui`

`New Form` 对话框

属性

属性编辑器

`QFrame` 小部件

`QLineEdit` 小部件

`QPushButton` 小部件

`retranslateUi()` 方法

`setupUi()` 方法

样式表创建

垂直布局

`keyPressEvent()` 函数

# L

Lambda 函数

布局管理绝对定位，`move()`

记事本 GUI

`QFileDialog` 小部件

`QTextEdit` 小部件

小部件定义方法

嵌套记事本 GUI，解决方案代码

`QTextEdit` 小部件

`QHBoxLayout/QFormLayout` 类

`QTextEdit` 小部件

Widgets/classes

布局管理器

列表推导式

`loadCSVLayout()` 方法

`loadProgress()` 函数

登录 GUI 代码

关键组件

布局

`QLineEdit` 小部件

`LoginUI` 类

# M

`menuBar()` 函数

菜单定义

拉下

`QAction` 类 `QIcon` 类

应用程序图标

`icon_button`

位图

`QPushButtons`，代码设置

`QMainWindow` 类 *vs.* `QWidget`

`QMenuBar` 类

结构子菜单，可勾选项

使用 PyQt

模型-视图-控制器 (MVC)

模型-视图编程组件

CSV 文件

PyQt 表创建

`mouseMoveEvent()` 方法

`mousePressEvent()` 方法

`move()` 方法

`moveMouseEvent()` 方法

多文档界面 (MDI)

多用途互联网邮件扩展 (MIME)

多线程

# N

`name_entry` 小部件

嵌套布局

新用户 GUI 代码创建

`notepadMenu()` 方法

`numberClicked()` 插槽

数值数据类型

# O

`对象检查器停靠小部件`

面向对象编程 (OOP)

`openImage()` 方法

# P

Painter GUI

画布类创建

鼠标移动工具提示

变量/对象

`PainterWindow` 类

`paintEvent()` 方法

`paste_button` 小部件

`paste()` 方法

`pasteText()` 方法

照片编辑器 GUI

`pixmap` 属性

`pizzaTab()` 方法

`prepare()` 方法

`printImage()` 方法

`printToTerminal()` 函数

假状态

PyQt

关于对话框类

事件

`exec_()` 框架定义

Qt 设计器

要求

信号/槽机制

源代码

Tkinter

使用

`QColorDialog` `QFontDialog` `QInputDialog`

PyQt5

Anaconda 发行版

类别

SeeClasses

Linux(Ubuntu)

MacOS

模块

窗口

Python

异常处理功能

Linux

MacOS

打开/写入，文件

使用

windows

Python 包索引 (PyPI)

`pyuic5` 工具

# Q

`QAnimationProperty` 类

`QApplication`

`QApplication` 样式表，`QBrush` 类

`QCalendarWidget` 类

`QCamera` 类

`QCheckBox` 小部件

`QClipboard` 类

`QColor` 类

`QDateEdit` 小部件

`QDockWidget` 类

`QFileSystemModel` 类

`QFormLayout` 类

应用程序表单 GUI

解决方案

GUI 应用程序对象

`QSpinBox/QComboBox` 小部件

`setInputMask()`

`setPrefix()`

`QFrame` 容器

`QFrame` 小部件

`QGraphicsItem.setPos()` 方法

`QGridLayout` 布局管理器定义

待办事项 GUI

待办事项 GUI 解决方案

`ToDoList` 类

`todo_title` `QLabel` 小部件

`QGroupBox` 小部件

`QHBoxLayout/QVBoxLayout` 类

`DisplaySurvey` 类

GUI

`QButtonGroup` 类

`QHBoxLayout` 对象样式

调查 GUI

`QLabel` 小部件

`QLCDNumber` 小部件

`QLinearGradient` 类

`QLineEdit` 小部件

`QListWidget` 方法

`QMainWindow` 类

`QMdiArea` 类

`QMessageBox` 小部件

代码

对话框 GUI 类型

窗口 *vs* . 对话框

`QMimeData` 类

`QPainter` 类

`QPen` 类

`QPolygon` 类

`QProgressBar` 小部件

`QPropertyAnimation` 类

`QPushButton` 小部件

代码

事件

`QRadioButtons` `QToolButtons`

信号槽

窗口

`QRadioButton` 小部件

`QSlider` 类

`QSqlRelationalTableModel` 类

`QSqlTableModel` 类

`QTableWidget` 类

右键菜单

功能

表菜单

Qt Designer

操作

添加菜单/子菜单

创建应用程序

定义

编辑

工具

功能

键盘 GUI

SeeKeypad GUI

主窗口模板

多级布局

`QLabel` 小部件

工具栏

用户界面

动作编辑器

表单对话框

对象检查器

属性编辑器

停靠小部件

资源浏览器小部件框

`QTextEdit` 小部件

`QtMultimediaWidgets` 模块

`QToolBar` 类

`QTreeView` 类

Qt 样式表

单个小部件属性

技术

`QtWebEngine` 模块

`QtWidgets` 模块

# R

`redValue()` 函数

`注册模块`

关系数据库管理系统 (RDBMS)

`repaint()` 方法

`resizeEvent()` 事件处理程序

`资源浏览器停靠小部件`

RGB 滑块

添加方法

颜色更新

自定义小部件演示

处理图像数据

`QSlider` 类

`QSlider/QSpinBox`

富文本记事本 GUI

应用程序设计

菜单栏/`QTextEdit` 小部件

解决方案代码

`open_act` 对象

PyQt，图像

`QDesktopWidget` 类

`QPrinter` 类

`QPrintSupport` 模块

`QTextEdit` 小部件

`QtGui` 模块

# S

`selectionChanged()` 信号

`self.close()` 方法

`sender()` 方法

`setAcceptDrops()` 方法

`setAlternatingRowColors()` 方法

`setAutoExclusive()` 属性

`setColumnCount()` 方法

`setContentMargins()` 方法

`setdefault()` 方法

`setDragEnabled()` 方法

`SetEchoMode()` 方法

`setEnabled()` 方法

`setFixedSize()` 方法

`setHeaderData()` 方法

`setIconSize()` 方法

`setInputMask()` 方法

`setItem()` 方法

`setKeyValueAt()` 方法

`setModel()` 方法

`setMouseTracking()` 方法

`setObjectName()` 方法

`setPlaceholderText()` 方法

`setRowCount()` 方法

`setShortcut()` 方法

`setSizePolicy()` 方法

`setStopPoint()` 方法

`setText()` 方法

`setToolTip()` 方法

`setupCamera()` 方法

`setupTab()` 方法

`setupWidgets()` 方法

`setupWindows()` 方法

`setWindowIcon()` 方法

`setWindowTitle()` 方法

`showPassword()` 函数

`信号/槽编辑器`

简单时钟 GUI

日历

日期/时钟

时间代码

单文档界面 (SDI)

SIP 绑定生成器

滑块小部件

滚动框小部件

字符串数据类型

不变方法

结构化查询语言 (SQL)

命令

关键字/函数

RDMBS

# T

标签栏小部件

文本编辑类

`text()` 方法

线程定义

GUI，文件重命名

目录，代码

`QFileDialog` `QLineEdit` 小部件

`QTextEdit/QProgressBar` 小部件

`QThread`

重命名文件 GUI 类

并行性

`timeout()` 信号

`toggled()` 信号

`toggle()` 方法

`toString()` 方法

`trigger()` 方法

`triggered.connect()`

类型转换

# U, V

统一资源定位符 (URL)

用户界面 (UI)

用户配置文件 GUI

空窗口，创建代码

修改操作系统

`QApplication` `QtWidgets` 模块

布局设计

`QLabel` 小部件

解决方案，代码

用户个人数据

# W, X, Y, Z

网络浏览器 GUI

返回页按钮() 插槽代码

创建选项卡

功能

`initializeUI()`

`QLineEdit` 小部件

`setupWebView()` 函数

`updateProgressBar()` 插槽

URL

`Widget Box` 停靠小部件