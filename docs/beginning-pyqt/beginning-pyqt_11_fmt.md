# 11. 线程管理

我们都经历过运行某些过程，如在不同目录之间复制文件或启动应用程序的新实例时，程序会短暂地减慢速度，在某些情况下甚至会完全冻结。然后我们被迫等待当前任务完成或使用 Ctrl+Alt+Delete 退出。当您创建 GUI 时，您应该了解如何处理，或者更理想的是，如何预见并避免这些情况。

本章的动机有两个方面——帮助您设计更健壮的 GUI 应用程序，并告知您如何处理应用程序需要运行长时间过程的情况。任何导致应用程序事件处理停滞的操作都会对用户体验产生负面影响。

本章将探讨以下内容：

*   如何使用 `QThread` 实现多线程

*   一些处理耗时过程的技巧

*   `QProgressBar` 小部件用于提供任务进度的视觉反馈

## 线程简介

计算机的性能可以通过其执行程序指令的准确性、效率和速度来衡量。现代计算机可以利用其多核处理器并行运行这些指令，从而提高那些旨在利用多核架构的应用程序的性能。

以同步方式执行任务的想法，即一次只处理一个任务，直到完成后再进行下一个任务，可能效率低下，尤其是对于较大的操作。我们需要的是一种并发执行操作的方法。这就是线程和进程发挥作用的地方。

线程和进程不是一回事。不深入技术术语，让我们尝试理解两者之间的区别。**进程**是应用程序的一个实例，它需要内存和计算机资源来运行。打开电脑上的文字处理器来写文章是一个进程。在写文章的同时，你可能还需要在互联网上搜索信息。现在，你的电脑上独立并行运行着两个不同的进程。一个进程中的事情不会影响另一个进程。当然，你在网页浏览器中打开了多个标签页，每个标签页都在加载和更新信息；这些标签页与网页浏览器并排工作。这就是线程变得重要的地方。

**线程**是单个进程内并发的基础。当一个进程开始时，它只有一个线程，但可以在单个进程中启动多个线程。这些线程，就像进程一样，由 CPU 管理。**多线程**发生在 CPU 可以在一个进程中同时处理多个执行线程时。这些线程是独立的，但也共享进程的资源。使用多线程可以使应用程序在后台进行其他操作时对用户输入更加响应，并更好地利用系统资源。

在只有一个 CPU 的系统上，真正的并行性实际上是无法实现的。在这些情况下，CPU 在进程或线程之间共享。为了在线程之间切换，使用上下文切换来中断当前线程，保存其状态，然后恢复下一个线程的状态。这给用户一种并行性的假象。

为了实现真正的并行性和创建一个真正并发的系统，多核处理器将允许多线程应用程序中的线程分配到不同的处理器。

### PyQt 中的线程

基于 Qt 的应用程序是事件驱动的。当使用 `exec_()` 启动事件循环时，会创建一个线程。这个线程被称为 GUI 的主线程。主线程中发生的任何事件，包括 GUI 本身，都在主事件循环中同步运行。为了利用线程，我们需要创建一个辅助线程来从主线程卸载处理操作。

PyQt 通过信号和槽使主线程和辅助线程（也称为工作线程）之间的通信变得简单。这可以用于传递反馈，允许用户中断一个进程，并通知主线程一个进程已完成。由于线程使用相同的地址空间，它们可以非常容易地共享数据。

然而，如果多个线程同时尝试访问共享数据或资源，这可能会导致崩溃或内存损坏。如果两个线程因为等待资源而被阻塞，还可能发生死锁。PyQt 提供了一些类，例如 `QMutex`、`QReadWriteLock` 和 `QSemaphore`，以避免这些问题。

注意

Python 也有许多模块用于处理线程和任务，包括 `_thread`、`threading`、`asyncio` 和 `multiprocessing`。虽然你也可以使用这些模块，但 PyQt 的 `QThread` 和其他类允许你在主线程和工作线程之间发出信号。

### PyQt 中处理长事件的方法

虽然本章重点介绍使用 `QThread`，但最好记住，在尝试在 GUI 中使用线程之前，还有其他你可能想要尝试的方法。实现线程可能导致并发问题和错误识别。结合信号和槽，PyQt 提供了一些不同的方法来处理耗时操作。

选择哪种方法最适合你的应用程序取决于你的情况。处理这些类型事件的主要方法，包括线程，如下所示：

1.  如果你的应用程序中有一个导致其冻结的进程，检查该进程是否可以分解成更小的步骤并按顺序执行。手动处理长时间操作，并显式调用 `QApplication.processEvents()` 来处理挂起的事件。如果操作可以使用单个线程处理，则此方法效果最佳。

2.  使用 `QTimer` 和信号和槽，可以安排在未来的某个时间间隔内执行操作。

3.  使用 `QThread` 创建一个工作线程，在该线程中执行长时间操作。从 `QThread` 派生一个类，重新实现 `run()`，并使用 PyQt 的信号和槽机制与主线程通信。此方法可以帮助避免阻塞主事件循环。

4.  `QThreadPool` 和 `QRunnable` 类可以用来将工作分配到你的电脑上的 CPU。创建一个 `QRunnable` 的子类并重新实现 `run()` 函数；然后可以将 `QRunnable` 的实例传递给由 `QThreadPool` 管理的线程。`QThreadPool` 为你处理 `QRunnable` 实例的排队和执行。

还有其他一些选项，这取决于你的应用程序需求。记住，虽然使用线程可能有助于你的应用程序，但如果使用不当，它们也可能减慢应用程序的速度或导致错误。

## 项目 11.1 - 文件重命名 GUI

本章的项目，如图 11-1 所示，实际上源于我的个人经验。为训练神经网络创建数据集通常涉及编写 Python 脚本来标记数千张图像和数据文件。这些脚本通常编写为在命令行中向用户提供有关过程进展的某种视觉反馈。

对于这个项目，我们将创建一个 GUI，允许我们选择本地目录并编辑具有指定扩展名的文件名。该界面包括 `QTextEdit` 和 `QProgressBar` 小部件，作为关于文件标记过程的两种不同反馈方式。此应用程序还利用了 `QThread` 类，以便用户在后台操作执行时仍能与界面进行交互。

![../images/490796_1_En_11_Chapter/490796_1_En_11_Fig1_HTML.jpg](img/490796_1_En_11_Fig1_HTML.jpg)

图 11-1

所选目录中重命名文件的界面

### QProgressBar 小部件

`QProgressBar` 小部件可以直观地向用户传达长时间操作的状态。这种反馈也可以用作确认，表明诸如下载、安装或文件传输之类的进程仍在运行。可以控制的设置包括小部件的方向和范围。

请参阅本章中的项目，以设置进度条。

## 文件重命名 GUI 解决方案

GUI 窗口包含各种按钮和编辑小部件，允许用户管理文件重命名。用户可以使用 `QFileDialog` 选择一个目录。他们还可以在 `QLineEdit` 小部件中输入新文件名。使用组合框，他们可以选择要更改的文件的文件扩展名。

应用程序使用多线程来更新进度条并显示正在更改的文件的信息，并执行实际的重命名操作。所有这些操作都是使用信号和槽完成的。文件重命名应用程序的代码可以在列表 11-1 中找到。

# file_rename_threading.py

```python
import os, sys, time
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel, QProgressBar, QLineEdit, QPushButton, QTextEdit, QComboBox, QFileDialog, QGridLayout)
from PyQt5.QtCore import pyqtSignal, QThread

style_sheet = """
QProgressBar{
background-color: #C0C6CA;
color: #FFFFFF;
border: 1px solid grey;
padding: 3px;
height: 15px;
text-align: center;
}
QProgressBar::chunk{
background: #538DB8;
width: 5px;
margin: 0.5px
}
"""

# 创建用于运行更新进度条、重命名照片、在文本编辑小部件中显示信息等任务的工人线程
class Worker(QThread):
    updateValueSignal = pyqtSignal(int)
    updateTextEditSignal = pyqtSignal(str, str)

    def __init__(self, dir, ext, prefix):
        super().__init__()
        self.dir = dir
        self.ext = ext
        self.prefix = prefix

    def run(self):
        """
        线程从这里开始运行。run()仅在 start()之后被调用。
        """
        for (i, file) in enumerate(os.listdir(self.dir)):
            _, file_ext = os.path.splitext(file)
            if file_ext == self.ext:
                new_file_name = self.prefix + str(i) + self.ext
                src_path = os.path.join(self.dir, file)
                dst_path = os.path.join(self.dir, new_file_name)
                # os.rename(src, dst): src 是待重命名文件的原始地址，dst 是新名称的目标位置。
                os.rename(src_path, dst_path)
                #time.sleep(0.2) # 如果过程太快并且想看到更新，则取消注释。
                self.updateValueSignal.emit(i + 1)
                self.updateTextEditSignal.emit(file, new_file_name)
            else:
                pass
        self.updateValueSignal.emit(0) # 重置进度条值

class RenameFilesGUI(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上。
        """
        self.setMinimumSize(600, 250)
        self.setWindowTitle('11.1 - 改变文件名 GUI')
        self.directory = ""
        self.cb_value = ""
        self.setupWidgets()
        self.show()

    def setupWidgets(self):
        """
        设置界面的小部件和布局。
        """
        dir_label = QLabel("选择目录:")
        self.dir_line_edit = QLineEdit()
        dir_button = QPushButton('...')
        dir_button.setToolTip("选择文件目录。")
        dir_button.clicked.connect(self.setDirectory)

        self.change_name_edit = QLineEdit()
        self.change_name_edit.setToolTip("文件将附加数字值。例如：filename01.jpg")
        self.change_name_edit.setPlaceholderText("更改文件名...")
        rename_button= QPushButton("重命名文件")
        rename_button.setToolTip("开始重命名目录中的文件。")
        rename_button.clicked.connect(self.renameFiles)

        file_exts = [".jpg", ".jpeg", ".png", ".gif", ".txt"]
        # 创建用于选择文件扩展名的组合框。
        ext_cb = QComboBox()
        self.cb_value = file_exts[0]
        ext_cb.setToolTip("只有具有此扩展名的文件将被更改。")
        ext_cb.addItems(file_exts)
        ext_cb.currentTextChanged.connect(self.updateCbValue)

        # 文本编辑用于显示更新的文件名。
        self.display_files_edit = QTextEdit()
        self.display_files_edit.setReadOnly(True)

        self.progress_bar = QProgressBar()
        self.progress_bar.setValue(0)

        # 设置布局和小部件。
        grid = QGridLayout()
        grid.addWidget(dir_label, 0, 0)
        grid.addWidget(self.dir_line_edit, 1, 0, 1, 2)
        grid.addWidget(dir_button, 1, 2)
        grid.addWidget(self.change_name_edit, 2, 0)
        grid.addWidget(ext_cb, 2, 1)
        grid.addWidget(rename_button, 2, 2)
        grid.addWidget(self.display_files_edit, 3, 0, 1, 3)
        grid.addWidget(self.progress_bar, 4, 0, 1, 3)
        self.setLayout(grid)

    def setDirectory(self):
        """
        选择目录。
        """
        file_dialog = QFileDialog(self)
        file_dialog.setFileMode(QFileDialog.Directory)
        self.directory = file_dialog.getExistingDirectory(self, "打开目录", "", QFileDialog.ShowDirsOnly)
        if self.directory:
            self.dir_line_edit.setText(self.directory)
            # 设置进度条的最大值等于目录中文件的最大数量。
            num_of_files = len([name for name in os.listdir(self.directory)])
            self.progress_bar.setRange(0, num_of_files)

    def updateCbValue(self, text):
        """
        更改组合框值。值代表不同的文件扩展名。
        """
        self.cb_value = text

    def renameFiles(self):
        """
        创建用于处理文件重命名过程的工人线程实例。
        """
        prefix_text = self.change_name_edit.text()
        if self.directory != "" and prefix_text != "":
            self.worker = Worker(self.directory, self.cb_value, prefix_text)
            self.worker.updateValueSignal.connect(self.updateProgressBar)
            self.worker.updateTextEditSignal.connect(self.updateTextEdit)
            self.worker.start()
        else:
            pass

    def updateProgressBar(self, value):
        self.progress_bar.setValue(value)

    def updateTextEdit(self, old_text, new_text):
        self.display_files_edit.append("[INFO] {} 更改为 {}.".format(old_text, new_text))

if __name__ == "__main__":
    app = QApplication(sys.argv)
    app.setStyleSheet(style_sheet)
    window = RenameFilesGUI()
    sys.exit(app.exec_())
```

Listing 11-1
使用多线程在目录中重命名文件的 GUI 代码

应用程序的 GUI 可以在图 11-1 中看到。

### 说明

我们从导入 Python 和 PyQt 类开始。样式表用于修改 `QProgressBar` 的外观。

让我们先看看 `RenameFileGUI` 类。在这里，我们设置窗口和其他小部件，包括用于选择目录和开始重命名文件过程的推按钮，行编辑小部件，以及用于传达反馈的文本编辑和进度条小部件。

用户可以使用 `QFileDialog` 选择一个目录。一旦选择了目录，用户就可以在 `change_name_edit` 中输入新文件名，并在组合框中选择要更改的文件类型的文件扩展名。

文件重命名可以在主线程中进行。对于少量文件，这不会成问题。然而，如果用户想要处理大量文件，这将导致 GUI 在操作完成之前被锁定。因此，文件重命名的过程，包括更新进度条和文本编辑小部件，是在工作线程中执行的。

对于这个项目，我们子类化了 `QThread`。`QThread` 类的一个实例只管理一个线程。创建了两个自定义信号来更新进度条和文本编辑小部件。

```
updateValueSignal = pyqtSignal(int)
updateTextEditSignal = pyqtSignal(str, str)
```

重写的 `QThread` 方法 `run()` 开始执行线程。耗时的操作——遍历目录、重命名文件和发出更新 `QProgressBar` 和 `QTextEdit` 的信号——在 `run()` 中执行。但是，这个方法不是直接调用的。使用 `QThread` 方法 `start()` 与工作线程通信，并通过调用 `run()` 开始执行线程。在 `renameFiles()` 中调用 `start()` 方法。

### 摘要

在处理长时间操作时防止 GUI 冻结对于用户体验非常重要。在您的应用程序中，有几种方法可以有效地处理阻塞，包括使用计时器和线程。PyQt 通过 `QThread` 和信号与槽机制使使用线程看起来相对简单。然而，在使用 `QThread` 时必须小心，以确保线程保护对其自身数据的访问。虽然在本章的简短项目中没有显示，但 `QThread` 也有 `started()`、`finished()`、`wait()` 和 `quit()` 等方法来管理线程。

在第 12 章中，我们将探讨一系列利用不同 PyQt 类的项目。