# 1. PyQt5 概述

你好！欢迎阅读《现代 PyQt》！当你构建一个应用程序时，无论是用于桌面、移动设备还是嵌入式设备，你的目标都是为用户创造无缝的体验。如果你正在设计一个供他人使用的程序，那么你应该始终考虑用户如何与软件交互以解决他们的问题。诸如网页浏览器、文字处理器和视频播放器等应用程序，都是为了丰富最终用户的生活，帮助他们简单高效地完成某些任务而创建的。

有些程序旨在执行最少数量的任务，例如电脑上的时钟。其他程序则集成了大量功能，允许人们以独特的方式与机器交互。照片编辑软件就是一个例子。这些应用程序通常的共同点是某种**用户界面**（**UI**），这是一个可视化窗口，展示人机交互的过程，向用户提供反馈，并辅助人类的决策过程。

我们仍然使用命令行界面与计算机交互。然而，人类自然越来越倾向于使用视觉控件而非文本提示的用户界面。这类用户界面被称为**图形用户界面**（**GUI**），它利用计算机的图形能力创建可视化窗口、菜单和其他元素，供用户与计算机交互。良好的 GUI 设计将这些视觉组件与直观的设计相结合，以改善功能性和用户体验。

在《现代 PyQt》中，我们将专注于使用 Python 编程语言和 PyQt 工具包构建 GUI 桌面应用程序。近年来，使用 Python 的熟练程序员和初学者数量都有所增长。Python 的应用广泛，涵盖通用编程、Web 开发、数据科学、机器学习、游戏开发等领域。因此，Python 也包含用于 UI 开发的库也就不足为奇了。

在本章中，你将：

*   了解 PyQt。

*   了解如何安装并开始使用 PyQt5。

*   通过两个实际应用程序了解 PyQt 中的一些关键概念：

    *   番茄钟计时器

    *   基本用户管理器 GUI

注意

本书将直接进入构建 GUI 的环节。希望你具备一些 Python 的先前经验，并且已经使用 PyQt 构建过用户界面，或者之前使用过其他 UI 开发工具包，例如 Tkinter 或 wxPython。虽然本章是对 PyQt 的概述，但本节仅简要介绍了开始使用 PyQt 和构建 UI 所需的许多基本主题。如果需要，请花点时间回顾 PyQt 的基础知识。后续章节和主题将以更慢的节奏进行讲解。

## 什么是 PyQt？

借助 PyQt 框架，你拥有构建用户界面的各种工具，这些界面可以与 SQL 数据库、2D 和 3D 图形、网络通信、多媒体等协同工作。

然而，PyQt 实际上是一组 Python 绑定，使得使用 Qt 公司的 Qt 应用程序框架成为可能。跨平台的 C++ 开发工具包 Qt 实际上包含了在 Windows、MacOS、Linux、Android 和嵌入式系统上构建应用程序所需的一切。

这意味着，通过将 Python 与 Qt 结合，你既能获得 C++ 工具包在构建应用程序方面的优势，例如丰富的 GUI 小部件集合、创建灵活 UI 和可重用软件元素的便捷性，又能享受到 Python 本身的简洁性和庞大的模块库。PyQt 就像是将两者粘合在一起的胶水。

在本文撰写时，PyQt5 的最新版本是 5.15。PyQt4 也存在，但截至本文撰写时，版本 4 将不再发布新版本。

要了解更多关于由 Riverbank Computing Limited 维护的 PyQt 的信息，请查看 [`www.riverbankcomputing.com/software/pyqt/`](http://www.riverbankcomputing.com/software/pyqt/)。

如果你有兴趣了解更多关于 Qt 框架的信息，请查阅 [`https://doc.qt.io/`](https://doc.qt.io/) 上的 Qt 文档。

注意

PyQt 包含许多 Qt 的类。然而，在某些情况下，PyQt 库中并不存在某个类。一个显著的例子是 Qt 的 `QList` 类。PyQt 不包含此类，而是充分利用了 Python 中的 `list` 数据结构。

### 安装 PyQt5

在安装 PyQt 之前，请花点时间确保你的计算机上已安装 Python v3.5 或更高版本。检查 Python 版本最简单的方法是在 Windows 的命令行或 MacOS/Linux 的终端中输入以下命令：

```
$ python --version
```

如果你发现版本需要更新，或者尚未安装 Python，获取最新版本最简单的方法是访问 [`https://python.org/downloads/`](https://python.org/downloads/) 并找到适用于你操作系统的安装程序。

与 Python 类似，也有几种下载 PyQt5 的方法。PyQt 同时提供通用公共许可证（GPL）版本和商业版本。在本指南中，我们将介绍如何使用 wheels 和 `pip` 包安装程序来安装最新的 GPL 版本 PyQt5。在 shell 中输入以下命令：

```
$ pip3 install PyQt5
```

支持你平台和 Python 版本的 wheel 将从 Python 包索引（PyPI）仓库下载。PyQt5 的 wheel 已经包含了所需的 Qt 部分以及 `sip` 模块。`sip` 只是一个将用 C++ 编写的 Qt 软件连接到 Python 的工具。

对于 Linux 用户（特别是 Ubuntu），请运行以下命令来安装 PyQt：

```
$ sudo apt install python3-pyqt5
```

注意

有关安装 PyQt5 的更多信息，请参考“引言”。

为了确保 PyQt5 已正确安装，请在命令行中输入 `python3` 打开 Python 解释器。然后输入

```
>>> import PyQt5
```

如果没有错误，那么你就可以开始创建自己的 UI 应用程序了。有关安装 PyQt5 的更多信息，请查看

[`www.riverbankcomputing.com/static/Docs/PyQt5/installation.html.`](http://www.riverbankcomputing.com/static/Docs/PyQt5/installation.html)

另外，如果你想知道计算机上安装的 PyQt5 版本，请在 Python shell 中输入以下两行：

```
>>> from PyQt5.Qt import PYQT_VERSION_STR
>>> print("PyQt version:", PYQT_VERSION_STR)
```

最后，如果你想找出系统中 PyQt 的路径，或查看已安装的 PyQt5 模块列表，请使用 Python 的 `help()` 函数：

```
>>> import PyQt5
>>> help(PyQt5)
```

安装好 PyQt5 后，你就可以继续学习本章的第一个应用程序——番茄钟。

## 项目 1.1：番茄钟

考虑到我们在管理工作、家庭和个人项目时都面临诸多干扰和挑战，将创建一个用于时间管理的桌面应用程序作为本书的第一个项目似乎是最合适的选择。

由弗朗西斯科·西里洛设计的番茄工作法 ^(¹) 是一种在尝试完成任务或赶截止日期时，用来提高专注力和生产力的技巧。选择使用番茄钟有助于让你全神贯注地投入一项任务。你将编写的计时器如图 1-1 所示。

西里洛最初使用的是一个番茄形状的厨房计时器。这种方法不是连续数小时地处理任务，而是将任务分解成多个时间间隔，通常为 25 分钟（或一个*番茄钟*）。每个工作时段之后都会有一段短暂的休息时间。

番茄工作法的典型流程包括以下六个步骤：

1.  选择一项你想要完成的任务。

2.  将番茄钟设置为 25 分钟。

3.  在计时器响铃之前，只专注于该任务。

4.  计时器响铃后，在纸上做一个标记。

5.  休息片刻。你可以出去走走、冥想或做几个俯卧撑。

6.  完成四个番茄钟周期后，你值得拥有一个更长的休息时间。如果需要，这段时间可以是 20 分钟，甚至 30 分钟。（对于本应用程序，长休息的计时器设置为 15 分钟。）重置你的标记，然后返回继续处理该任务或开始一个新任务。

    ![../images/499411_1_En_1_Chapter/499411_1_En_1_Fig1_HTML.jpg](img/499411_1_En_1_Fig1_HTML.jpg)

    图 1-1

    番茄钟 GUI 显示不同的标签页：番茄钟、短休息和长休息。`QLCDNumber` 小部件显示当前标签页的剩余时间。GUI 底部还为用户提供了一个输入当前任务和记录番茄钟周期数的字段

本项目将介绍使用 Python 和 PyQt 创建自己的 GUI 所需的一些主要工具和概念。番茄钟 GUI 演示了以下概念：

*   如何使用 PyQt 模块和小部件类来创建图形用户界面

*   布局管理类，包括 `QHBoxLayout` 和 `QVBoxLayout`

*   使用容器类来组织小部件组

*   PyQt 用于事件处理的信号与槽机制

*   如何使用 `Qt Style Sheets` 编辑小部件的外观

*   `QTimer` 类和事件循环

*   使用其他 Qt 类，如 `Qt` 和 `QIcon`

注意

本章的第一个程序很长，但不要气馁。希望你能够继续跟随学习，并发现这个应用程序的价值。通过自己构建这个程序，你将接触到一些创建自己 GUI 的新思路。

在下一节中，我们将分解构成界面的不同小部件，讨论布局，查看清单 1-1 中的代码，并探讨应用程序背后的逻辑。

## 番茄钟解决方案

请稍作停顿，回顾图 1-1。在窗口标题栏下方，您会注意到三个标签页，分别标记为“番茄钟”、“短休息”和“长休息”。每个标签页都有各自的时限——番茄钟标签页为 25 分钟，短休息为 5 分钟，长休息为 15 分钟。

当用户点击其中任意一个标签页时，即可使用不同的计时器。每个标签页通过不同的颜色加以区分（可使用 Qt 样式表修改控件的视觉属性）。用户随后可以通过 `QPushButton` 选择启动、停止或重置当前计时器。用户点击“启动”按钮后，该按钮将被禁用，直到点击“停止”或“重置”为止。当用户切换到其他标签页时，该标签页的设置和控件将被重置。

GUI 的上半部分包含标签页、计时器和按钮，与下半部分相互独立；下半部分中，用户可以输入当前任务，并查看已完成多少个番茄钟。如果完成四个周期，任务栏中将显示一条消息，提示用户进行更长时间的休息。每个部分的控件都通过容器控件进行分组，然后使用各种布局管理器进行组织。

以上所有要点及其他细节将在“说明”部分逐一解析。

清单 1-1 中创建的应用程序设计，受到了互联网上一些不同番茄钟计时器的启发。

# pomodoro.py

# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QLCDNumber, QPushButton, QLabel, QLineEdit, QGroupBox, QTabWidget, QVBoxLayout, QHBoxLayout)
from PyQt5.QtCore import Qt, QTimer
from PyQt5.QtGui import QIcon
from PomodoroStyleSheet import style_sheet

# 每个计时器的全局变量
POMODORO_TIME = 1500000 # 25 分钟，以毫秒为单位
SHORT_BREAK_TIME = 300000 # 5 分钟，以毫秒为单位
LONG_BREAK_TIME = 900000 # 15 分钟，以毫秒为单位

class PomodoroTimer(QWidget):
    def __init__(self): # 创建默认构造函数
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并将其内容显示到屏幕上。"""
        self.setMinimumSize(500, 400)
        self.setWindowTitle("1.1 - 番茄钟计时器")
        self.setWindowIcon(QIcon("images/tomato.png"))
        self.pomodoro_limit = POMODORO_TIME
        self.short_break_limit = SHORT_BREAK_TIME
        self.long_break_limit = LONG_BREAK_TIME
        self.setupTabsAndWidgets()
        # 与 GUI 窗口中当前选项卡和控件相关的变量
        self.current_tab_selected = 0
        self.current_start_button = self.pomodoro_start_button
        self.current_stop_button = self.pomodoro_stop_button
        self.current_reset_button = self.pomodoro_reset_button
        self.current_time_limit = self.pomodoro_limit
        self.current_lcd = self.pomodoro_lcd
        # 与用户当前任务相关的变量
        self.task_is_set = False
        self.number_of_tasks = 0
        self.task_complete_counter = 0
        # 创建计时器对象
        self.timer = QTimer(self)
        self.timer.timeout.connect(self.updateTimer)
        self.show()

    def setupTabsAndWidgets(self):
        """为不同的番茄钟阶段设置选项卡栏：番茄钟、短休息、长休息。"""
        # 创建选项卡栏以及每个选项卡的 QWidget（容器）
        self.tab_bar = QTabWidget(self)
        self.pomodoro_tab = QWidget()
        self.pomodoro_tab.setObjectName("Pomodoro")
        self.short_break_tab = QWidget()
        self.short_break_tab.setObjectName("ShortBreak")
        self.long_break_tab = QWidget()
        self.long_break_tab.setObjectName("LongBreak")
        self.tab_bar.addTab(self.pomodoro_tab, "番茄钟")
        self.tab_bar.addTab(self.short_break_tab, "短休息")
        self.tab_bar.addTab(self.long_break_tab, "长休息")
        self.tab_bar.currentChanged.connect(self.tabsSwitched)
        # 调用包含每个选项卡控件的函数
        self.pomodoroTab()
        self.shortBreakTab()
        self.longBreakTab()
        # 创建番茄钟任务栏的输入框和按钮控件及布局
        self.enter_task_lineedit = QLineEdit()
        self.enter_task_lineedit.setClearButtonEnabled(True)
        self.enter_task_lineedit.setPlaceholderText("输入你当前的任务")
        confirm_task_button = QPushButton(QIcon("images/plus.png"), None)
        confirm_task_button.setObjectName("ConfirmButton")
        confirm_task_button.clicked.connect(self.addTaskToTaskbar)
        task_entry_h_box = QHBoxLayout()
        task_entry_h_box.addWidget(self.enter_task_lineedit)
        task_entry_h_box.addWidget(confirm_task_button)
        self.tasks_v_box = QVBoxLayout()
        task_v_box = QVBoxLayout()
        task_v_box.addLayout(task_entry_h_box)
        task_v_box.addLayout(self.tasks_v_box)
        # 任务栏容器
        task_bar_gb = QGroupBox("任务")
        task_bar_gb.setLayout(task_v_box)
        # 创建并设置主窗口的布局
        main_v_box = QVBoxLayout()
        main_v_box.addWidget(self.tab_bar)
        main_v_box.addWidget(task_bar_gb)
        self.setLayout(main_v_box)

    def pomodoroTab(self):
        """设置番茄钟选项卡、控件和布局。"""
        # 转换起始时间以在计时器上显示
        start_time = self.calculateDisplayTime(self.pomodoro_limit)
        self.pomodoro_lcd = QLCDNumber()
        self.pomodoro_lcd.setObjectName("PomodoroLCD")
        self.pomodoro_lcd.setSegmentStyle(QLCDNumber.Filled)
        self.pomodoro_lcd.display(start_time)
        self.pomodoro_start_button = QPushButton("开始")
        self.pomodoro_start_button.clicked.connect(self.startCountDown)
        self.pomodoro_stop_button = QPushButton("停止")
        self.pomodoro_stop_button.clicked.connect(self.stopCountDown)
        self.pomodoro_reset_button = QPushButton("重置")
        self.pomodoro_reset_button.clicked.connect(self.resetCountDown)
        button_h_box = QHBoxLayout() # 按钮的水平布局
        button_h_box.addWidget(self.pomodoro_start_button)
        button_h_box.addWidget(self.pomodoro_stop_button)
        button_h_box.addWidget(self.pomodoro_reset_button)
        # 创建并设置番茄钟选项卡的布局
        v_box = QVBoxLayout()
        v_box.addWidget(self.pomodoro_lcd)
        v_box.addLayout(button_h_box)
        self.pomodoro_tab.setLayout(v_box)

    def shortBreakTab(self):
        """设置短休息选项卡、控件和布局。"""
        # 转换起始时间以在计时器上显示
        start_time = self.calculateDisplayTime(self.short_break_limit)
        self.short_break_lcd = QLCDNumber()
        self.short_break_lcd.setObjectName("ShortLCD")
        self.short_break_lcd.setSegmentStyle(QLCDNumber.Filled)
        self.short_break_lcd.display(start_time)
        self.short_start_button = QPushButton("开始")
        self.short_start_button.clicked.connect(self.startCountDown)
        self.short_stop_button = QPushButton("停止")
        self.short_stop_button.clicked.connect(self.stopCountDown)
        self.short_reset_button = QPushButton("重置")
        self.short_reset_button.clicked.connect(self.resetCountDown)
        button_h_box = QHBoxLayout() # 按钮的水平布局
        button_h_box.addWidget(self.short_start_button)
        button_h_box.addWidget(self.short_stop_button)
        button_h_box.addWidget(self.short_reset_button)
        # 创建并设置短休息选项卡的布局
        v_box = QVBoxLayout()
        v_box.addWidget(self.short_break_lcd)
        v_box.addLayout(button_h_box)
        self.short_break_tab.setLayout(v_box)

    def longBreakTab(self):
        """设置长休息选项卡、控件和布局。"""
        # 转换起始时间以在计时器上显示
        start_time = self.calculateDisplayTime(self.long_break_limit)
        self.long_break_lcd = QLCDNumber()
        self.long_break_lcd.setObjectName("LongLCD")
        self.long_break_lcd.setSegmentStyle(QLCDNumber.Filled)
        self.long_break_lcd.display(start_time)
        self.long_start_button = QPushButton("开始")
        self.long_start_button.clicked.connect(self.startCountDown)
        self.long_stop_button = QPushButton("停止")
        self.long_stop_button.clicked.connect(self.stopCountDown)
        self.long_reset_button = QPushButton("重置")
        self.long_reset_button.clicked.connect(self.resetCountDown)
        button_h_box = QHBoxLayout() # 按钮的水平布局
        button_h_box.addWidget(self.long_start_button)
        button_h_box.addWidget(self.long_stop_button)
        button_h_box.addWidget(self.long_reset_button)
        # 创建并设置长休息选项卡的布局
        v_box = QVBoxLayout()
        v_box.addWidget(self.long_break_lcd)
        v_box.addLayout(button_h_box)
        self.long_break_tab.setLayout(v_box)

    def startCountDown(self):
        """启动计时器。如果当前选项卡的时间为 00:00，则在用户按下开始按钮时重置时间。"""
        self.current_start_button.setEnabled(False)
        # 如果用户已完成四个番茄钟周期，则用于重置计数器标签
        if self.task_is_set == True and self.task_complete_counter == 0:
            self.counter_label.setText("{}/4".format(self.task_complete_counter))
        remaining_time = self.calculateDisplayTime(self.current_time_limit)
        if remaining_time == "00:00":
            self.resetCountDown()
        self.timer.start(1000)

    def stopCountDown(self):
        """如果计时器正在运行，则停止计时器。"""
        if self.timer.isActive() != False:
            self.timer.stop()
            self.current_start_button.setEnabled(True)

    def resetCountDown(self):
        """当选择重置按钮时，重置当前选项卡的时间。"""
        self.stopCountDown() # 如果计时器正在运行则停止倒计时
        # 重置当前选中选项卡的时间
        if self.current_tab_selected == 0: # 番茄钟选项卡
            self.pomodoro_limit = POMODORO_TIME
            self.current_time_limit = self.pomodoro_limit
            reset_time = self.calculateDisplayTime(self.current_time_limit)
        elif self.current_tab_selected == 1: # 短休息选项卡
            self.short_break_limit = SHORT_BREAK_TIME
            self.current_time_limit = self.short_break_limit
            reset_time = self.calculateDisplayTime(self.current_time_limit)
        elif self.current_tab_selected == 2: # 长休息选项卡
            self.long_break_limit = LONG_BREAK_TIME
            self.current_time_limit = self.long_break_limit
            reset_time = self.calculateDisplayTime(self.current_time_limit)
        self.current_lcd.display(reset_time)

    def updateTimer(self):
        """更新计时器和当前的 QLCDNumber 控件。同时，如果设置了任务，则更新任务计数器。"""
        remaining_time = self.calculateDisplayTime(self.current_time_limit)
        if remaining_time == "00:00":
            self.stopCountDown()
            self.current_lcd.display(remaining_time)
            if self.current_tab_selected == 0 and self.task_is_set == True:
                self.task_complete_counter += 1
                if self.task_complete_counter == 4:
                    self.counter_label.setText("该进行长休息了。 {}/4".format(self.task_complete_counter))
                    self.task_complete_counter = 0
                elif self.task_complete_counter < 4:
                    self.counter_label.setText("{}/4".format(self.task_complete_counter))
        else:
            # 通过将当前运行时间减少一秒来更新当前计时器
            self.current_time_limit -= 1000
            self.current_lcd.display(remaining_time)

    def tabsSwitched(self, index):
        """根据用户当前查看的选项卡，需要更新该选项卡的信息。此函数更新跟踪计时器、按钮、LCD 和其他控件的不同变量，并相应地更新它们。"""
        self.current_tab_selected = index
        self.stopCountDown()
        # 根据 current_tab_selected 重置变量、时间和控件
        if self.current_tab_selected == 0: # 番茄钟选项卡
            self.current_start_button = self.pomodoro_start_button
            self.current_stop_button = self.pomodoro_stop_button
            self.current_reset_button = self.pomodoro_reset_button
            self.pomodoro_limit = POMODORO_TIME
            self.current_time_limit = self.pomodoro_limit
            reset_time = self.calculateDisplayTime(self.current_time_limit)
            self.current_lcd = self.pomodoro_lcd
            self.current_lcd.display(reset_time)
        elif self.current_tab_selected == 1: # 短休息选项卡
            self.current_start_button = self.short_start_button
            self.current_stop_button = self.short_stop_button
            self.current_reset_button = self.short_reset_button
            self.short_break_limit = SHORT_BREAK_TIME
            self.current_time_limit = self.short_break_limit
            reset_time = self.calculateDisplayTime(self.current_time_limit)
            self.current_lcd = self.short_break_lcd
            self.current_lcd.display(reset_time)
        elif self.current_tab_selected == 2: # 长休息选项卡
            self.current_start_button = self.long_start_button
            self.current_stop_button = self.long_stop_button
            self.current_reset_button = self.long_reset_button
            self.long_break_limit = LONG_BREAK_TIME
            self.current_time_limit = self.long_break_limit
            reset_time = self.calculateDisplayTime(self.current_time_limit)
            self.current_lcd = self.long_break_lcd
            self.current_lcd.display(reset_time)

    def addTaskToTaskbar(self):
        """当用户点击加号按钮时，新任务的控件将被添加到任务栏。一次只允许输入一个任务。"""
        text = self.enter_task_lineedit.text()
        self.enter_task_lineedit.clear()
        # 如果你想在任务栏中添加更多任务，请更改 number_of_tasks
        if text != "" and self.number_of_tasks != 1:
            self.enter_task_lineedit.setReadOnly(True)
            self.task_is_set = True
            new_task = QLabel(text)
            self.counter_label = QLabel("{}/4".format(self.task_complete_counter))
            self.counter_label.setAlignment(Qt.AlignRight)
            cancel_task_button = QPushButton(QIcon("images/minus.png"), None)
            cancel_task_button.setMaximumWidth(24)
            cancel_task_button.clicked.connect(self.clearCurrentTask)
            self.new_task_h_box = QHBoxLayout()
            self.new_task_h_box.addWidget(new_task)
            self.new_task_h_box.addWidget(self.counter_label)
            self.new_task_h_box.addWidget(cancel_task_button)
            self.tasks_v_box.addLayout(self.new_task_h_box)
            self.number_of_tasks += 1

    def clearCurrentTask(self):
        """删除当前任务，并重置与任务相关的变量和控件。"""
        # 通过将 setParent()中的参数值设置为 None 来从父控件中移除项目
        self.new_task.setParent(None)
        self.counter_label.setParent(None)
        self.cancel_task_button.setParent(None)
        self.number_of_tasks -= 1
        self.task_is_set = False
        self.task_complete_counter = 0
        self.enter_task_lineedit.setReadOnly(False)

    def convertTotalTime(self, time_in_milli):
        """将时间转换为毫秒。"""
        minutes = (time_in_milli / (1000 * 60)) % 60
        seconds = (time_in_milli / 1000) % 60
        return int(minutes), int(seconds)

    def calculateDisplayTime(self, time):
        """计算应在 QLCDNumber 控件中显示的时间。"""
        minutes, seconds = self.convertTotalTime(time)
        amount_of_time = "{:02d}:{:02d}".format(minutes, seconds)
        return amount_of_time

# 运行主事件循环
if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setStyleSheet(style_sheet)
    window = PomodoroTimer()
    sys.exit(app.exec_())

清单 1-1
番茄钟计时器应用程序的代码

生成的 GUI 界面如图 1-1 和图 1-2 所示。通过点击窗口顶部标签栏中对应计时器的标签，即可访问不同的计时器。

![../images/499411_1_En_1_Chapter/499411_1_En_1_Fig2_HTML.jpg](img/499411_1_En_1_Fig2_HTML.jpg)

图 1-2

左侧图片显示的是用于短休息的标签，右侧图片显示的是用于长休息的标签

### 说明

图形用户界面可以由许多不同的组件协同工作组成，以实现某个目标。清单 1-1 中创建的番茄钟计时器就是一个很好的示例应用，它由不同的 PyQt 控件和类组成，这些控件和类会根据用户的操作而变化和更新。

让我们先来看看使用 Python 和 PyQt 创建一个空白 GUI 窗口所需的基本部分。

#### 创建一个空白窗口

为了能够跟随本书中的代码进行学习，你绝对需要基本了解面向对象编程（OOP）范式。OOP 并非编写一个按顺序执行任务的程序，而是在具有自身属性和行为的对象之间建立关系。每个对象都与其他对象存在关系。在 GUI 中，这些对象是由类创建的控件——类定义了对象能做什么及其属性——并且可以从父类继承属性和行为。

当你创建一个类的实例时，例如一个 `QPushButton` 控件，你实际上是在创建一个可以通过点击与之交互的按钮对象。该按钮不仅拥有自己的方法，还从其他类继承方法。

清单 1-2 中的示例代码展示了如何使用 PyQt 类，通过 OOP 方法开始构建一个空白窗口。这段代码也可以作为你未来可能创建的任何程序的一个良好起点。只需将代码复制粘贴到一个 Python 脚本中，然后开始创建你的应用程序即可。

```python
# 导入必要的模块
import sys
from PyQt5.QtWidgets import QApplication, QWidget
class ExampleClass(QWidget):
def __init__(self): # 创建默认构造函数
super().__init__()
self.initializeUI()
def initializeUI(self):
"""初始化窗口并将其内容显示到屏幕上。"""
self.setGeometry(100, 100, 500, 400)
self.setWindowTitle('PyQt 中的空白窗口')
self.show()
if __name__ == '__main__':
app = QApplication(sys.argv)
window = ExampleClass()
sys.exit(app.exec_())
```

清单 1-2
演示 PyQt GUI 应用程序基本结构的代码

首先，我们需要 `import` 几个插件：`sys` 和 `PyQt5`。`sys` 模块可用于向我们的应用程序传递命令行参数，并安全地退出程序。

创建桌面应用程序所需的 UI 元素位于 `QtWidgets` 模块中。从 `QtWidgets` 中，我们导入 `QApplication` 和 `QWidget`。`QApplication` 类管理应用程序的主事件循环、流程、控件的初始化和终结，并提供会话管理。每个程序只允许有一个 `QApplication` 实例。`QWidget` 是所有用户界面对象的基类。

Qt 类的功能可以通过 Python 类进行扩展。子类化 Qt 类允许你创建继承父类属性和方法的类。由于创建的类 `ExampleClass` 继承自 `QWidget`，我们也可以访问 `QWidget` 的各种属性和方法。`ExampleClass` 的默认构造函数使用 `__init__()` 创建，我们使用 `super()` 来继承自 `QWidget` 类。关于子类化 `QPushButton` 控件类的示例，请参见第 2 章。

接下来在 `initializeUI()` 中，使用 `setGeometry()` 设置窗口的大小和位置，并使用 `setWindowTitle()` 分配窗口的标题。`show()` 方法对于将窗口显示到屏幕上是必需的。

最后，在用户界面中创建任何其他对象之前，我们先创建 `QApplication` 实例。我们创建一个 `ExampleClass` 的实例，它将生成并显示 GUI 的窗口。最后，我们使用 `app.exec_()` 启动主事件循环。

在进一步深入之前，我们应该看看 PyQt 的模块和类是如何在番茄钟计时器中使用的。

#### PyQt 模块和类

Qt 框架拥有许多模块和类^(²)，用于构建各种不同的图形应用程序。

对于番茄钟计时器 GUI，我们需要导入：

*   `QtWidgets` – 包含主要用于桌面应用程序的传统用户界面组件

*   `QtCore` – 包含基本的非 GUI 功能，例如控件之间的通信和线程处理

*   `QtGui` – 提供用于图形、基本图像、字体等的类

这些只是我们将在本指南中探讨的少数几个模块。

PyQt 有数百个类，而番茄钟计时器只使用了其中几个，包括 `QWidget`、`QPushButton`、`QLabel` 和 `QLineEdit`。每个类都包含自己的属性和方法。例如，下面来自清单 1-1 的代码片段演示了如何为番茄钟计时器创建一个 `QLineEdit` 控件，并修改其一些属性，例如启用清除按钮（当在控件的输入字段中输入文本时显示）以及设置占位符文本：

```python
self.enter_task_lineedit = QLineEdit() # 创建对象
# QLineEdit 类的一些方法
self.enter_task_lineedit.setClearButtonEnabled(True)
self.enter_task_lineedit.setPlaceholderText("输入你当前的任务")
```

在此应用程序中可以看到的其他示例包括使用 `setMaximumWidth()` 设置 `QPushButton` 的最大宽度，或使用 `setSegmentStyle()` 修改 `QLCDNumber` 显示中段的外观。

番茄钟计时器中也包含了 `Qt` 和 `QIcon` 类。`Qt` 类包含来自 Qt 框架的众多杂项标识符。`QIcon` 可用于在 GUI 的标题栏或控件（如 `QPushButton`）上设置图标。以下是在番茄钟计时器标题栏中设置图标的示例：

```python
self.setWindowIcon(QIcon("images/tomato.png"))
```

结果如图 1-3 所示。

![../images/499411_1_En_1_Chapter/499411_1_En_1_Fig3_HTML.jpg](img/499411_1_En_1_Fig3_HTML.jpg)

图 1-3

在 Windows 和 Linux 上，可以在窗口的标题栏中看到一个图标。对于 Mac 用户，由于 MacOS 的指导原则，该图标将不会显示。

番茄钟计时器为三个不同的倒计时器分别使用了三个独立的 `QLCDNumber` 对象——`pomodoro_lcd`、`short_break_lcd` 和 `long_break_lcd`。不同的计时器如图 1-1 和图 1-2 所示。这些计时器通过它们各自的启动、停止和重置 `QPushButton` 对象进行控制。所有这些控件都使用 `QTabWidget` 类进行分隔和组织，该类充当一个容器。

##### 在 PyQt 中使用容器类

容器类是用于排列和控制控件组的一种手段。这对于管理相似的控件、组织对象以帮助用户在 GUI 中导航，或者仅仅是在控件之间添加装饰和间距非常有用。`QFrame`、`QGroupBox`、`QStackedWidget` 和 `QTabWidget` 只是容器类中的一部分，每个类都有其独特的功能来控制对象组。容器内分组的控件还需要使用布局管理器进行排列，这将在本章稍后讨论。

在我们的项目中，`PomodoroTimer` 类继承自 `QWidget`。在 `initializeUI()` 中设置了窗口的最小尺寸、窗口标题和图标后，我们需要创建一些变量来跟踪用户当前正在查看的标签页以及用户当前的任务。如果用户切换到另一个标签页，我们将需要更新这些变量。

程序启动时，用户总是从 Pomodoro 标签页开始。因此，清单 1-1 中的以下变量被初始化为与该标签页相关的值：

```python
# 每个标签页都有一个索引值。第一个标签页是 0。
self.current_tab_selected = 0
self.current_start_button = self.pomodoro_start_button
self.current_stop_button = self.pomodoro_stop_button
self.current_reset_button = self.pomodoro_reset_button
self.current_time_limit = self.pomodoro_limit
self.current_lcd = self.pomodoro_lcd
```

其他变量，`task_is_set`、`number_of_tasks` 和 `task_complete_counter`，也被实例化。由于程序启动时没有创建任务，因此 `task_is_set` 等于 `False`。

下一步是在 `setupTabsAndWidgets()` 方法中设置标签栏和每个标签页。要使用 `QTabWidget`，我们首先创建一个标签控件实例 `tab_bar`，并为每个标签页（也称为页面）创建 `QWidget` 容器。清单 1-1 中的以下代码片段展示了如何设置标签控件：

```
self.tab_bar = QTabWidget(self)
self.pomodoro_tab = QWidget()
```

接下来，我们使用 `addTab()` 将标签页添加到 `tab_bar`，并为标签页命名：

```
self.tab_bar.addTab(self.pomodoro_tab, "Pomodoro")
```

然后，我们调用包含每个页面控件的函数：

```
self.pomodoroTab()
```

这个过程对 `short_break_tab` 和 `long_break_tab` 重复进行。在 `pomodoroTab()` 方法中，创建了 `QLCDNumber` 和 `QPushButton` 对象。我们首先调用 `calculateDisplayTime()` 将 `pomodoro_limit` 从 `1500000` 毫秒转换为更易读的 25:00（分钟和秒）。返回的值 `start_time` 使用 `display()` 显示在 `QLCDNumber` 对象中。其他标签页的结构也类似。

尽管这些标签页相似，但创建了三个独立的方法，每个方法都有自己的显示和按钮控件。这确保了正确的标签页只拥有与其页面相关的控件。

最后，让我们简要了解一下用户可以在哪里输入他们当前正在处理的任务。在任务栏中，用户可以在 `QLineEdit` 控件 `enter_task_lineedit` 中输入文本。如果 `task_is_set` 为 `True`，那么每次 Pomodoro 计时器（不是短休息或长休息的计时器）归零时，任务栏中的 `QLabel` 控件将相应地反映这些情况。

所有这些控件都被添加到 `task_bar_bg QGroupBox` 容器中。你可以为 `QGroupBox` 对象分配一个用户可见的标签。清单 1-1 中的以下代码展示了如何操作：

```
task_bar_gb = QGroupBox("Tasks")
```

为了知道何时更新 `QLCDNumber` 显示和其他控件，我们需要一种方法来跟踪自计时器启动以来经过的时间。

### QTimer 类

每当你开始运行应用程序时，`QApplication.exec_()` 会启动主事件循环。在这个循环内部，程序的所有事件检查、控件更新以及其他任务都会发生。我们可以利用这个循环来创建定时器，以便定期或在指定时间过后处理事件。

`QTimer` 是 PyQt 中用于创建常规定时器的主要类。对于 Pomodoro 计时器，我们创建一个 `timer` 实例，它是 `PomodoroTimer` 类的子对象。这是通过将 `self` 作为参数传递给定时器来完成的。我们可以使用 `timeout()` 在时间归零时调用一个方法来执行某些任务。在这种情况下，`timeout()` 调用 `updateTimer()`，然后 `current_lcd` 将被更新以反映 `current_tab_selected` 的剩余时间。清单 1-1 中的以下代码片段展示了这个过程。请查看“使用信号与槽进行事件处理”部分，以了解更多关于信号、槽和 `connect()` 的信息：

```
self.timer = QTimer(self) # 创建定时器对象
self.timer.timeout.connect(self.updateTimer) # 将 QTimer 的信号 timeout() 连接到一个槽
```

当用户在任何标签页中点击“开始”按钮时，定时器开始运行。清单 1-1 中的定时器设置为每 1000 毫秒（即一秒）超时一次。这在 `startCountDown()` 中处理：

```
self.timer.start(1000)
```

因此，使用 `QTimer` 对象的基本模式是：

1.  创建一个 `QTimer` 实例。

2.  将定时器连接到 `timeout()`。

3.  启动定时器 `start()`。

Pomodoro 计时器中的 `updateTimer()` 方法也用于跟踪已经完成了多少个番茄钟。如果用户完成了四个周期，窗口中会显示一个标签，建议他们休息更长时间。

此应用程序只创建了一个定时器，并在三个不同的标签页之间共享。`timer` 会根据需要以及 `current_tab_selected` 的状态启动、停止和重置。

### 布局管理

**布局管理**指的是我们决定如何在应用程序窗口中排列控件的方式。PyQt 提供了几种不同的布局管理器类来组织控件——`QBoxLayout`、`QGridLayout` 和 `QFormLayout`。虽然这些类各有其规则，但它们对于处理控件的大小和定位、调整大小、添加或移除控件，以及高效利用窗口空间都非常有用。PyQt 还支持嵌套布局，让你能更好地控制并更灵活地排列对象。

`QBoxLayout` 可分为两个子类：

1.  `QHBoxLayout` 用于在窗口中水平排列控件

2.  `QVBoxLayout` 用于在窗口中垂直组织控件

番茄钟应用程序结合使用了这两个类来组织其控件。让我们看看清单 1-1 中一个简化版本的示例，了解如何在番茄钟标签页中使用 `QHBoxLayout` 和 `QVBoxLayout` 类创建嵌套布局：

```
button_h_box = QHBoxLayout() # 水平盒式布局
# 使用 addWidget() 向布局添加控件
button_h_box.addWidget(self.pomodoro_start_button)
# 为番茄钟标签页创建垂直盒式布局
v_box = QVBoxLayout()
v_box.addWidget(self.pomodoro_lcd)
v_box.addLayout(button_h_box) # 嵌套布局
self.pomodoro_tab.setLayout(v_box)
```

这段代码被简化了，仅展示创建布局管理器并将控件添加到正确布局的主要步骤。使用 `addWidget()` 向布局添加控件；使用 `addLayout()` 创建嵌套布局。根据你使用的管理器不同，向布局添加控件的方法可能会有所变化。但流程仍然相同：

1.  创建一个布局管理器对象。

2.  将控件和其他布局（如有必要）添加到当前布局。还有一些方法可用于向布局添加间距和拉伸，例如 `addSpacing()`。

3.  设置控件的布局。该控件可以是容器控件或主窗口。

番茄钟中每个标签页的控件以及窗口底部的任务栏，都以类似的方式添加到布局中。

### 使用信号与槽的事件处理

GUI 被设计为具有响应性。当用户点击按钮、在键盘上输入，或计时器超时时，这些操作会发出**事件**信号，并且必须由应用程序处理。这些事件通常会导致程序修改其行为。PyQt 中的事件处理通过信号与槽机制以及特殊的事件处理器来执行。

**信号**是在按钮被点击或标签页被切换时触发的事件。**槽**是响应信号而执行定义操作的方法。槽可以是 PyQt 的内置函数，也可以是专门为应用程序创建的 Python 方法。`connect()` 方法将发射的信号与其对应的槽关联起来。清单 1-1 中连接信号的一个示例如下：

```
self.tab_bar.currentChanged.connect(self.tabsSwitched)
```

番茄钟需要处理由以下情况引起的事件：

*   用户切换标签页。`tab_bar` 使用 `currentChanged()` 信号，在 `tabsSwitched()` 槽中更新与 `current_tab_selected` 相关的变量和控件。

*   在任何页面上点击开始、停止或重置按钮。这些按钮都会发射 `clicked()` 信号。开始按钮连接到 `startCountDown()` 槽并启动计时器。停止按钮连接到 `stopCountDown()` 并停止计时器。重置按钮连接到 `resetCountDown()`，并重置当前标签页的计时器和 LCD 显示。

*   点击任务栏中添加或删除任务的按钮。`confirm_task_button` 发送一个连接到 `addTaskToTaskbar()` 的信号。仅当用户在 `enter_task_lineedit` 中输入了文本时，这才会在任务栏中添加一个任务。如果存在任务，用户可以使用 `cancel_task_button` 删除该任务。

*   计时器超时。`timeout()` 信号连接到 `updateTimer()`。该槽首先检查 `remaining_time` 是否为 00:00。如果是，则更新相应的变量和控件。如果不是，则将 `current_time_limit` 减少 1000 毫秒，并更新到 `current_lcd_display` 中。

虽然你可以使用内置的信号和槽，但也可以在 PyQt 中自定义它们。你在这个项目中已经看到了如何创建自定义槽。

PyQt 还使用预定义的事件处理器将事件传递给控件。一个例子是用于显示窗口的 `show()` 方法。事件处理器用于响应鼠标移动、按键按下、窗口操作等。第 2 章演示了一个自定义事件处理器的示例。

### Qt 样式表

我们要考虑的最后一个工具对于自定义应用程序的外观和感觉非常有用。PyQt 使用 `QStyle` 类来模仿你平台的外观。使用 PyQt 创建的单个应用程序在 Windows、Mac 或 Linux 上会看起来不同，而无需你编写任何额外的代码。但是，你仍然可以通过创建自定义样式或使用 **Qt 样式表**，在控件当前样式之上应用自定义样式来修改 GUI 的外观。

Qt 样式表的格式类似于 HTML 层叠样式表 (CSS)，并针对 GUI 程序的使用进行了调整。你可以使用 `setStyleSheet()` 方法将样式表应用于整个 `QApplication` 或单个控件。

当我们在清单 1-1 的开头导入模块时，你可能注意到了下面这行代码：

```
from PomodoroStyleSheet import style_sheet
```

`PomodoroStyleSheet` 只是一个包含番茄钟 `style_sheet` 的 Python 脚本。样式表代码可以在清单 1-3 中看到。关于样式应用位置的信息，请查看代码中的注释。CSS 中的注释以 `/*` 开头，以 `*/` 结尾。

为了应用清单 1-1 中的样式表，我们使用：

```
app.setStyleSheet(style_sheet)
```

使用 Qt 样式表，你可以为应用程序添加相当多的自定义功能。有关 Qt 样式表的更多信息或示例，请参考 [`https://doc.qt.io/qt-5/stylesheet.html`](https://doc.qt.io/qt-5/stylesheet.html)。

注意

本项目展示了样式表可以有多详细。后续章节的程序将仅在少数情况下使用样式表，并将样式设计的任务留给你自己完成。

```
# PomodoroStyleSheet.py
# 番茄钟计时器 GUI 的样式表
style_sheet = """
QWidget{
background-color: #D8D3D3 /* 主窗口背景 */
}
QTabWidget:pane{ /* 标签页控件框架 */
border-top: 0px /* 宽度为 0 像素 */
}
QTabBar:tab{ /* 使用标签子控件和 QTabBar 设置标签样式 */
/* 为每个标签的颜色添加渐变效果 */
background: qlineargradient(x1: 0, y1: 0, x2: 0, y2: 1,
stop: 0 #E1E1E1, stop: 0.4 #DDDDDD,
stop: 0.5 #D8D8D8, stop: 1.0 #D3D3D3);
border: 2px solid #C4C4C3;
border-bottom-color: #C2C7CB;
border-top-left-radius: 4px;
border-top-right-radius: 4px;
min-width: 8ex;
padding: 2px;
}
QTabBar:tab:selected, QTabBar:tab:hover {
/* 为选中的标签以及用户悬停的其他标签使用相同的配色方案 */
background: qlineargradient(x1: 0, y1: 0, x2: 0, y2: 1,
stop: 0 #FAFAFA, stop: 0.4 #F4F4F4,
stop: 0.5 #E7E7E7, stop: 1.0 #FAFAFA);
}
QTabBar:tab:selected {
border-color: #9B9B9B;
border-bottom-color: #C2C7CB; /* 与面板颜色相同 */
}
QTabBar:tab:!selected {
margin-top: 2px; /* 使未选中的标签看起来更小 */
}
QWidget#Pomodoro{ /* 番茄钟标签页容器控件 */
background-color: #EF635C;
border: 1px solid #EF635C;
border-radius: 4px;
}
QWidget#ShortBreak{ /* 短休息标签页容器控件 */
background-color: #398AB5;
border: 1px solid #398AB5;
border-radius: 4px;
}
QWidget#LongBreak{ /* 长休息标签页容器控件 */
background-color: #55A992;
border: 1px solid #55A992;
border-radius: 4px;
}
QLCDNumber#PomodoroLCD{
background-color: #F48B86;
color: #FFFFFF;
border: 2px solid #F48B86;
border-radius: 4px;
}
QLCDNumber#ShortLCD{
background-color: #5CAFDC;
color: #FFFFFF;
border: 2px solid #5CAFDC;
border-radius: 4px;
}
QLCDNumber#LongLCD{
background-color: #6DD4B7;
color: #FFFFFF;
border: 2px solid #6DD4B7;
border-radius: 4px;
}
QPushButton{ /* QPushButton 的通用外观 */
background-color: #E1E1E1;
border: 2px solid #C4C4C3;
border-radius: 4px;
}
QPushButton:hover{
background-color: #F8F4F4
}
QPushButton:pressed{
background-color: #E9E9E9;
border: 2px solid #C4C4C3;
border-radius: 4px;
}
QPushButton:disabled{
background-color: #D8D3D3;
border: 2px solid #C4C4C3;
border-radius: 4px;
}
QGroupBox{ /* 番茄钟任务栏样式 */
background-color: #EF635C;
border: 2px solid #EF635C;
border-radius: 4px;
margin-top: 3ex
}
QGroupBox:title{
subcontrol-origin: margin;
padding: 2px;
}
QLineEdit{
background-color: #FFFFFF
}
QLabel{
background-color: #EF635C;
color: #FFFFFF
}
"""
```

清单 1-3
番茄钟计时器项目 3 中使用的样式表的 CSS 代码

更改控件的外观对于帮助用户区分对象和控件状态以及更轻松地在 GUI 中导航非常有用。使用样式表，您可以更改控件的属性、伪状态和子控件。一些可以修改的属性包括控件的背景和前景颜色、字体、边框宽度和样式或边距。要更改复杂控件的子控件，请确保在样式表中指定要调整的子控件。例如，要仅将更改限制为清单 1-3 中 `QTabBar` 的未选中标签，您可以使用

```
QTabBar:tab:!selected {/* 其他 CSS 代码 */}
```

在清单 1-1 中，在选择控件后包含了 `setObjectName()` 方法，以便为每个对象指定一个特定的名称，例如：

```
self.pomodoro_lcd.setObjectName("PomodoroLCD")
```

该对象名称可以在清单 1-3 的样式表中使用，以仅将该属性应用于该特定控件：

```
QLCDNumber#PomodoroLCD{/* 其他 CSS 代码 */}
```

对于本章的下一个项目，我们将探讨其他几个重要概念，即创建菜单、对话框以及 Qt 的模型/视图范式。

### 项目 1.2：用户管理器应用程序

存在许多用于管理客户个人数据的应用程序。通用 UI 允许用户查看和修改其个人信息。同时，管理应用程序的管理员可能被授予额外的权限，允许他们查看、编辑和更新客户信息，分配和创建用于组织客户的组，甚至禁用他人的帐户。

这些信息可以以多种格式呈现给管理员。对于图 1-4 中所示的用户管理器 GUI，您将学习构建一个简单的界面，演示如何使用 PyQt 和 Python 类创建表格。这个项目只是一个可能更大的项目的基础。

在接下来的几节中，您将了解

![../images/499411_1_En_1_Chapter/499411_1_En_1_Fig4_HTML.jpg](img/499411_1_En_1_Fig4_HTML.jpg)

图 1-4

用户管理器 GUI

*   PyQt 的模型/视图架构以及用于处理数据的类
*   使用菜单和 `QAction` 类
*   窗口和对话框的区别以及如何使用 `QDialog`
*   其他控件和布局类，特别是 `QComboBox` 和 `QFormLayout`

## 用户管理器应用程序解决方案

当用户打开应用程序时，会看到一个类似于图 1-4 的窗口。但是，表格将是空的。清单 1-4 展示了如何创建表格并将信息添加到其行和列中。

用户可以单击窗口中的“创建新用户”按钮。这将打开一个单独的对话框，如图 1-6 所示，用户可以在其中使用 `QLineEdit` 和 `QComboBox` 控件输入信息。用户完成向表格输入数据后，可以选择保存数据或使用“文件”菜单中的操作退出程序。

# user_manager.py

导入必要的模块：

```python
import sys, csv
from PyQt5.QtWidgets import (QApplication, QMainWindow, QPushButton, QLineEdit, QComboBox, QGroupBox, QTableView, QHeaderView, QHBoxLayout, QFormLayout, QVBoxLayout, QDialog, QFileDialog, QAction)
from PyQt5.QtGui import QIcon, QStandardItem, QStandardItemModel
from PyQt5.QtCore import Qt
```

```python
style_sheet = """
QGroupBox:title{
subcontrol-origin: margin;
padding: 0 10px;
} """
```

```python
class UserManager(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并将其内容显示到屏幕上。"""
        self.setGeometry(100, 100, 500, 300)
        self.setWindowTitle('1.2 - 用户管理器')
        self.setupModelView()
        self.setupMenu()
        self.show()

    def setupModelView(self):
        """设置控件、标准项模型和表格视图。"""
        user_gb = QGroupBox("用户")
        new_user_button = QPushButton(QIcon("images/plus.png"), "创建新用户")
        new_user_button.setMaximumWidth(160)
        new_user_button.clicked.connect(self.createNewUserDialog)
        self.list_of_table_headers = ["名", "姓", "个人资料名称", "位置"]
        self.model = QStandardItemModel()
        self.model.setHorizontalHeaderLabels(self.list_of_table_headers)
        table_view = QTableView()
        table_view.setModel(self.model)
        table_view.horizontalHeader().setSectionResizeMode(QHeaderView.Stretch)
        # 设置初始行和列的值
        self.model.setRowCount(0)
        self.model.setColumnCount(4)
        v_box = QVBoxLayout()
        v_box.addWidget(new_user_button, Qt.AlignLeft)
        v_box.addWidget(table_view)
        user_gb.setLayout(v_box)
        self.setCentralWidget(user_gb)

    def setupMenu(self):
        """设置菜单栏。"""
        # 创建文件菜单的动作
        save_act = QAction('保存', self)
        save_act.setShortcut('Ctrl+S')
        save_act.triggered.connect(self.saveTableToFile)
        exit_act = QAction('退出', self)
        exit_act.setShortcut('Ctrl+Q')
        exit_act.triggered.connect(self.close)
        # 创建菜单栏
        menu_bar = self.menuBar()
        # 对于 MacOS 用户，将菜单栏置于主窗口中
        menu_bar.setNativeMenuBar(False)
        # 创建文件菜单并添加动作
        file_menu = menu_bar.addMenu('文件')
        file_menu.addAction(save_act)
        file_menu.addSeparator()
        file_menu.addAction(exit_act)

    def createNewUserDialog(self):
        """设置允许用户输入新用户信息的对话框。"""
        self.new_user_dialog = QDialog(self)
        self.new_user_dialog.setWindowTitle("创建新用户")
        self.new_user_dialog.setModal(True)
        self.enter_first_line = QLineEdit()
        self.enter_last_line = QLineEdit()
        self.display_name_line = QLineEdit()
        locations_list = ["选择位置...", "阿尔及利亚", "阿根廷", "玻利维亚", "加拿大", "丹麦", "希腊", "伊朗", "利比里亚", "新西兰", "卡塔尔", "乌干达"]
        self.location_cb = QComboBox()
        self.location_cb.addItems(locations_list)
        create_button = QPushButton("创建用户")
        create_button.clicked.connect(self.addNewUserToTable)
        cancel_button = QPushButton("取消")
        cancel_button.clicked.connect(self.new_user_dialog.reject)
        button_h_box = QHBoxLayout()
        button_h_box.addWidget(create_button)
        button_h_box.addSpacing(15)
        button_h_box.addWidget(cancel_button)
        # 将控件添加到表单布局
        dialog_form = QFormLayout()
        dialog_form.setFormAlignment(Qt.AlignLeft)
        dialog_form.setFieldGrowthPolicy(QFormLayout.ExpandingFieldsGrow)
        dialog_form.addRow("名", self.enter_first_line)
        dialog_form.addRow("姓", self.enter_last_line)
        dialog_form.addRow("显示名称", self.display_name_line)
        dialog_form.addRow("位置", self.location_cb)
        dialog_form.addItem(button_h_box)
        self.new_user_dialog.setLayout(dialog_form)
        # 根据 dialog_form 的 sizeHint() 限制对话框的大小
        self.new_user_dialog.setMaximumSize(dialog_form.sizeHint())
        self.new_user_dialog.show()

    def addNewUserToTable(self):
        """将对话框输入控件中的信息添加到列表中。如果某个控件为空，则向列表追加 None。最后，向表格添加新行。"""
        new_user_info_list = []
        if self.enter_first_line.text() != "":
            new_user_info_list.append(QStandardItem(self.enter_first_line.text()))
        else:
            new_user_info_list.append(None)
        if self.enter_last_line.text() != "":
            new_user_info_list.append(QStandardItem(self.enter_last_line.text()))
        else:
            new_user_info_list.append(None)
        if self.display_name_line.text() != "":
            new_user_info_list.append(QStandardItem(self.display_name_line.text()))
        else:
            new_user_info_list.append(None)
        if self.location_cb.currentIndex() != 0:
            new_user_info_list.append(QStandardItem(self.location_cb.currentText()))
        else:
            new_user_info_list.append(None)
        # 向模型添加新行
        self.model.appendRow(new_user_info_list)
        self.new_user_dialog.close()

    def saveTableToFile(self):
        """将用户信息保存到 csv 文件。"""
        file_name, _ = QFileDialog.getSaveFileName(self, '保存表格', "", "CSV 文件 (*.csv)")
        # 如果 file_name 存在且表格中至少有一行，则保存
        if file_name and self.model.rowCount() != 0:
            with open(file_name, "w") as csv_wf:
                user_writer = csv.writer(csv_wf, delimiter=',')
                user_writer.writerow(self.list_of_table_headers)
                # 遍历表格中的每一行和每一列
                for row in range(self.model.rowCount()):
                    current_row_list = []
                    for column in range(self.model.columnCount()):
                        item = str(self.model.data(self.model.index(row, column)))
                        current_row_list.append(item)
                    user_writer.writerow(current_row_list)
```

```python
if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setStyleSheet(style_sheet)
    window = UserManager()
    sys.exit(app.exec_())
```

清单 1-4 用户管理器应用程序的代码

完整的用户管理器界面如图 1-4 所示。

### 说明

我们首先导入 Python 和 `PyQt5` 包。`csv` 模块提供了用于以逗号分隔值（CSV）格式读写表格数据的类。

从 `QtWidgets` 中，我们导入了用于控件的类，例如 `QLineEdit` 和 `QComboBox`；用于创建和处理表格的 `QTableView` 和 `QHeaderView`；包括 `QFormLayout` 在内的布局类；用于构建窗口和菜单的类 `QMainWindow` 和 `QAction`；以及用于创建对话框的 `QDialog` 和 `QFileDialog`。

`QtGui` 模块包含使用 Qt 的模型/视图范式来组织和显示数据所需的类 `QStandardItem` 和 `QStandardItemModel`。

下一步是开始构建 `UserManager` 类的构造函数。这次，我们的类将继承自 `QMainWindow`，而不是 `QWidget`。首先，使用 `setGeometry()` 初始化窗口在计算机上的位置和大小。然后使用 `setWindowTitle()` 设置 GUI 的标题。`show()` 将在用户屏幕上显示窗口。

为了创建 GUI 的表格视图，此应用程序使用了 Qt 的模型/视图编程架构。

#### Qt 的模型/视图架构

PyQt 提供了三个便捷控件，用于在 `QTableWidget`、`QListWidget` 和 `QTreeWidget` 中向用户展示数据。无论你是想以表格、列表还是树形层级格式显示信息，这些类都已包含处理数据所需的所有基本功能。

然而，如果你希望在大型项目中更灵活地控制数据的外观和编辑，或者需要同时以不同格式显示数据，那么你应该考虑 Qt 的模型/视图架构。**模型/视图编程**将数据处理工作分离到三个组件中，为开发者提供了更大的灵活性来呈现数据。这三个组件是：

*   **模型** – 负责与数据源通信、访问数据，并将数据与视图和委托类关联起来。

*   **视图** – 负责以列表、表格或树形格式向用户显示数据，从模型中检索数据，并处理用户的输入。

*   **委托** – 负责绘制数据项，并在视图中提供编辑器控件。如果视图中的数据被编辑，它会向模型报告，从而允许模型更新数据源。

用户管理器程序使用了 `QStandardItemModel` 模型类和 `QTableView` 视图类。对于这个图形界面，使用了默认的委托类 `QStyledItemDelegate`。

在 `setupModelView()` 方法中，`user_gb` `QGroupBox` 将包含主窗口的所有控件。如果用户点击 `new_user_button`，它将发送一个信号，调用 `createNewUserDialog()` 槽函数。

构建模型/视图表格非常简单。首先，创建一个模型对象：

```
self.model = QStandardItemModel()
```

你还可以为水平和垂直表头创建标签。要设置水平表头的标签，请使用 `setHorizontalHeaderLabels()`。该方法接受一个 Python 可迭代对象作为参数。

接下来，我们可以创建视图对象，并使用 `setModel()` 设置模型：

```
table_view = QTableView()
table_view.setModel(self.model)
```

你还可以让水平和垂直表头自动调整大小以适应视图，并设置表格的行数和列数。可以使用 `QStandardItem` 向表格添加项目。关于如何向表格追加项目和行的示例，可以在程序的 `addNewUserToTable()` 方法中看到。

最后，使用 `QVBoxLayout` 来组织 `user_gb` 中的控件。当使用 `QMainWindow` 时，请使用 `setCentralWidget()` 来设置主窗口的控件。对于 `QMainWindow` 类，必须设置中央控件。

此示例仅演示了 `QTableView`，但还有 `QListView`、`QTreeView` 以及许多其他模型和委托类。有关模型/视图编程的更多详细信息，请访问 [`https://doc.qt.io/qt-5/model-view-programming.html`](https://doc.qt.io/qt-5/model-view-programming.html)。

#### 创建菜单

图形界面越复杂，你需要添加到应用程序窗口的控件和功能就越多。如果不小心，你的图形界面可能会因功能过多而变得拥挤。幸运的是，菜单是组织和追踪所有这些组件的绝佳方式。

你可以使用多种菜单类型，例如菜单栏、工具栏、上下文菜单和停靠控件，每种类型都有其特定的用途。通过创建一个继承自 `QMainWindow` 的类，开发者可以访问这些类以及用于轻松构建和管理图形界面主窗口的框架。

用户管理器的 `setupMenu()` 方法演示了如何创建一个简单的菜单栏。由于菜单由一系列用于打开和保存文件、撤销操作或关闭应用程序的项目组成，我们需要一种方法来管理所有这些不同的任务。幸运的是，`QAction` 类定义了菜单和工具栏的操作，并为我们完成了管理工作。对于这个项目，我们只需要为菜单栏创建基础。

以下代码在菜单中创建了 `save_act` `QAction`，设置了快捷键，并在用户触发菜单栏中的信号时，将该操作连接到 `saveTableToFile()` 槽函数：

```
save_act = QAction('保存', self)
save_act.setShortcut('Ctrl+S')
save_act.triggered.connect(self.saveTableToFile)
```

我们可以使用 `menuBar()` 创建 `menu_bar` 对象，并使用 `addMenu()` 在菜单栏中创建各个菜单。要将我们的保存操作添加到“文件”菜单，请使用 `addAction()` 方法。`save_act` 会触发 `saveTableToFile()` 槽函数，打开一个对话框以输入 `file_name`。如果 `file_name` 不为空且表格中至少有一行，则 `csv.writer()` 会使用 CSV 格式将每一行写入输出文件。输出文件的示例如图 1-5 所示。

![../images/499411_1_En_1_Chapter/499411_1_En_1_Fig5_HTML.jpg](img/499411_1_En_1_Fig5_HTML.jpg)

图 1-5

用户管理器使用 CSV 格式的输出文件

#### 窗口和对话框

在 Qt 中，任何未放置在父控件内的控件都被视为**窗口**。应用程序的主窗口可以包含菜单栏、状态栏和其他控件，是用户看到的主要界面。**对话框**用于提示用户提供关于如何处理某种情况的反馈；它们是你在关闭应用程序或遇到错误时看到的小弹出窗口。

PyQt 有一些内置对话框用于处理不同情况。`QMessageBox` 创建通用对话框，用于向用户显示信息并通过按钮获取他们的反馈。`QFileDialog` 用于选择计算机上的本地文件或目录。`QDialog` 类是所有对话框的基类，可用于创建自定义对话框。本书将介绍其他对话框类。

对话框可以是**模态**的，即用户在关闭对话框之前无法与程序的其余部分交互；也可以是**非模态**的，即即使对话框仍处于打开状态，交互也不会被阻止。

当在主窗口中点击 `new_user_button` 时，会向用户显示一个如图 1-6 所示的对话框。`QDialog` 对象在 `createNewUserDialog()` 方法中创建：

```
self.new_user_dialog = QDialog(self)
```

将 `self` 作为参数传递，会使该对话框成为父窗口的子控件。

![../images/499411_1_En_1_Chapter/499411_1_En_1_Fig6_HTML.jpg](img/499411_1_En_1_Fig6_HTML.jpg)

图 1-6

用于输入新用户信息的对话框

`QLabel`、`QLineEdit` 和 `QComboBox` 控件被实例化，并通过 `QFormLayout` 和 `QHBoxLayout` 的组合在对话框中排列。使用 `addItems()` 和 Python 列表可以轻松地向 `QComboBox` 添加多个项目。下拉列表如图 1-7 所示。

控件通过 `addRow()` 以标签和对象的组合形式添加到 `QFormLayout` 中。例如，“名字”标签及其对应的控件通过以下方式添加：

```
dialog_form.addRow("名字", self.enter_first_line)
```

按钮“创建用户”和“取消”通过 `addItem()` 方法添加到对话框底部。如果点击“创建用户”按钮，则输入控件中的文本会被添加到一个列表中，然后使用 `appendRow()` 将该列表添加到表格中。随后对话框关闭。

![../images/499411_1_En_1_Chapter/499411_1_En_1_Fig7_HTML.jpg](img/499411_1_En_1_Fig7_HTML.jpg)

图 1-7

“创建新用户”对话框中的下拉`QComboBox`示例

## 总结

`PyQt`是创建跨平台图形用户界面应用程序的出色工具包。通过将`Python`代码的简洁性、已有的海量模块与`Qt`中丰富的控件和高度可定制性相结合，你能够创建出独具特色的程序。

在本章中，你通过两个不同的项目来总结使用`PyQt`创建界面的主要概念。第一个应用是番茄钟，它演示了如何利用`PyQt`的信号与槽机制创建控件，这些控件能够根据用户操作或应用内部逻辑触发的事件进行通信并更新其状态或外观。你还了解了许多有用的`PyQt`模块和类，用于布局管理、容器、创建定时器以及控件样式设置。

第二个 GUI 应用介绍了一些关键概念，我们将在后续章节中深入探讨 SQL 数据库和数据分析主题时进一步阐述，特别是模型/视图范式和菜单的创建。

当然，本章并未涵盖所有主题。在第 2 章中，我们将继续探索使用`PyQt`的拖放机制来创建项目管理界面的思路。

脚注 1   2   3