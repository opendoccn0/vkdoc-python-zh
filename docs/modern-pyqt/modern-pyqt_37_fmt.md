# 9. 部署 PyQt 应用程序

你做到了！你的应用程序终于完成了，你准备好与世界分享它了。好消息是，有很多选项可以打包你的 Python 代码，并让你的应用程序准备好进行分发。然而，你需要找到最适合你需求的打包软件。

在选择之前，你需要考虑许多因素，包括你的目标受众是谁，你的应用程序需要哪些 Python 库或其他第三方模块，以及你希望如何与他人分享你的代码——是通过可下载的独立应用程序、创建开源项目，还是通过像 PyPI 这样的软件仓库分享你的代码。

在最后一章中，我们将逐步介绍一个专门为演示如何编码和构建独立应用程序而创建的简单 PyQt GUI。你将了解：

*   使用 PyQt 的`QtMultimedia`类构建一个用于录制音频的动态桌面应用程序

*   使用 PyQt5 的资源系统创建资源文件

*   在系统托盘中添加交互式应用程序图标

*   使用 PyInstaller 模块生成可执行的应用程序文件

让我们从本章的项目开始——一个音频录制器。

## 项目 9.1：音频录制器 GUI

我们在第 5 章中看到了如何使用计算机视觉库在 PyQt GUI 中导入视觉数据。PyQt 有自己的模块支持处理多媒体，包括视频、音频或摄像头。`QtMultimedia`模块建立在用户计算机平台的多媒体实用程序之上。这意味着对某些 PyQt 媒体类或功能的支持可能因平台而异。

对于这个项目，我们将使用`QtMultimedia`中的音频类创建一个用于录制语音、对话和其他声音的 GUI 应用程序。界面如图 9-1 所示。

![../images/499411_1_En_9_Chapter/499411_1_En_9_Fig1_HTML.jpg](img/499411_1_En_9_Fig1_HTML.jpg)

图 9-1

音频录制器应用程序的 GUI。左侧图像显示 GUI 的第一个“屏幕”，用于开始录制；在第二个“屏幕”中，出现不同的控件，允许用户停止录制并返回第一个“屏幕”

## 音频录制器 GUI 解决方案

清单 9-1 中的项目并非一个非常精致的界面。它使用了几个基本小部件以及`QtMultimedia`模块中的类来处理音频数据。应用程序启动时，用户可以选择音频文件的存储位置。点击绿色开始按钮后，用户会看到一组不同的小部件，这些部件会提供当前录制时间的反馈。通过点击窗口底部的停止按钮，用户可以返回第一个“屏幕”并重新开始录制。如果用户没有指定新的文件位置，则之前的文件将被覆盖。

# audio_recorder.py

```python
# 导入必要的模块
import sys, os
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel, QPushButton, QMessageBox, QMenu, QFileDialog, QVBoxLayout, QSystemTrayIcon)
from PyQt5.QtMultimedia import QAudioRecorder, QAudioEncoderSettings, QMultimedia
from PyQt5.QtCore import Qt, QUrl
from PyQt5.QtGui import QIcon, QFont
from AudioRecorderStyleSheet import style_sheet
import resources

class AudioRecorder(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并将其内容显示到屏幕上。"""
        self.setFixedSize(360, 540)
        self.setWindowTitle('9.1 - 音频录制器')
        self.audio_path = "" # 用于存储音频文件路径的空变量
        self.setupWindow()
        self.setupSystemTrayIcon()
        self.show()

    def setupWindow(self):
        """在主窗口中设置小部件和 `QAudioRecorder` 实例。"""
        # 设置两个按钮（应用程序的第一个“屏幕”）
        self.select_path_button = QPushButton("选择音频路径")
        self.select_path_button.setObjectName("SelectFile")
        self.select_path_button.setFixedWidth(140)
        self.select_path_button.clicked.connect(self.selectAudioPath)

        self.start_button = QPushButton()
        self.start_button.setObjectName("StartButton")
        self.start_button.setEnabled(False)
        self.start_button.setFixedSize(105, 105)
        self.start_button.clicked.connect(self.startRecording)

        # 设置标签和停止按钮（应用程序的第二个“屏幕”）
        self.recording_label = QLabel("正在录制...")
        self.recording_label.setFont(QFont("Helvetica [Cronyx]", 32))
        self.recording_label.setVisible(False)
        self.recording_label.setAlignment(Qt.AlignHCenter)

        self.time_label = QLabel("00:00")
        self.time_label.setFont(QFont("Helvetica [Cronyx]", 18))
        self.time_label.setObjectName("Time")
        self.time_label.setVisible(False)
        self.time_label.setAlignment(Qt.AlignHCenter)

        self.stop_button = QPushButton()
        self.stop_button.setObjectName("StopButton")
        self.stop_button.setFixedSize(65, 65 )
        self.stop_button.setVisible(False)
        self.stop_button.clicked.connect(self.stopRecording)

        # 设置主布局
        self.main_v_box = QVBoxLayout()
        self.main_v_box.setAlignment(Qt.AlignHCenter)
        self.main_v_box.addWidget(self.select_path_button)
        # 强制 `select_path_button` 在窗口中居中
        self.main_v_box.setAlignment(self.select_path_button, Qt.AlignCenter)
        self.main_v_box.addStretch(3)
        self.main_v_box.addWidget(self.start_button)
        self.main_v_box.setAlignment(self.start_button, Qt.AlignCenter)
        self.main_v_box.addWidget(self.recording_label)
        self.main_v_box.addWidget(self.time_label)
        self.main_v_box.addStretch(3)
        self.main_v_box.addWidget(self.stop_button)
        self.main_v_box.setAlignment(self.stop_button, Qt.AlignCenter)
        self.main_v_box.addStretch(1)
        self.setLayout(self.main_v_box) # 设置初始布局

        # 指定音频编码器设置
        audio_settings = QAudioEncoderSettings()
        # 根据您的平台或可用的编解码器，您可能需要更改编解码器。对于 Linux 用户，如果遇到问题，请使用 "audio/x-vorbis"，然后在保存文件时选择 .ogg 扩展名
        audio_settings.setCodec("audio/wav")
        audio_settings.setQuality(QMultimedia.HighQuality)

        # 创建 `QAudioRecorder` 实例用于录制音频
        self.audio_recorder = QAudioRecorder()
        # 取消注释以发现您平台上支持的编解码器
        #print(self.audio_recorder.supportedAudioCodecs())
        self.audio_recorder.setEncodingSettings(audio_settings)
        self.audio_recorder.durationChanged.connect(self.displayTime)

    def setupSystemTrayIcon(self):
        """设置系统托盘图标和上下文菜单。如果窗口被关闭，用户可以通过托盘菜单重新打开窗口或退出应用程序。"""
        self.tray_icon = QSystemTrayIcon(QIcon(":/resources/images/mic_icon.png"))
        # 为托盘图标创建操作和上下文菜单
        tray_menu = QMenu()
        open_act = tray_menu.addAction("打开")
        open_act.triggered.connect(self.show)
        tray_menu.addSeparator()
        quit_act = tray_menu.addAction("退出")
        quit_act.triggered.connect(QApplication.quit)
        self.tray_icon.setContextMenu(tray_menu)
        self.tray_icon.show()

    def selectAudioPath(self):
        """打开文件对话框，选择保存音频文件的目录。"""
        path, _ = QFileDialog.getSaveFileName(self, "保存音频文件",
                                              os.getenv("HOME"), "WAV (*.wav)")
        if path:
            self.audio_path = path
            self.start_button.setEnabled(True)
        else:
            QMessageBox.information(self, "错误",
                                    "未选择目录。", QMessageBox.Ok)

    def startRecording(self):
        """设置音频输出文件位置，重置小部件状态。
        同时启动计时器并开始录制。"""
        self.audio_recorder.setOutputLocation(QUrl.fromLocalFile(self.audio_path))
        # 设置小部件状态
        self.select_path_button.setVisible(False)
        self.start_button.setVisible(False)
        self.recording_label.setVisible(True)
        self.time_label.setVisible(True)
        self.time_label.setText("00:00") # 更新标签
        self.stop_button.setVisible(True)
        # 启动计时器并开始录制
        self.audio_recorder.record()

    def stopRecording(self):
        """停止录制，停止计时器，并重置小部件状态。"""
        self.audio_recorder.stop()
        # 重置小部件状态
        self.select_path_button.setVisible(True)
        self.start_button.setVisible(True)
        self.recording_label.setVisible(False)
        self.time_label.setVisible(False)
        self.stop_button.setVisible(False)

    def displayTime(self, duration):
        """计算 `time_label` 小部件中显示的时间。"""
        minutes, seconds = self.convertTotalTime(duration)
        time_recorded = "{:02d}:{:02d}".format(minutes, seconds)
        self.time_label.setText(time_recorded)

    def convertTotalTime(self, time_in_milli):
        """将时间从毫秒转换。"""
        minutes = (time_in_milli / (1000 * 60)) % 60
        seconds = (time_in_milli / 1000) % 60
        return int(minutes), int(seconds)

    def closeEvent(self, event):
        """当主窗口关闭时，在系统托盘中显示一条消息。"""
        self.tray_icon.showMessage("通知", "音频录制器仍在运行。", 8000)

if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setWindowIcon(QIcon(":/resources/images/mic_icon.png"))
    app.setQuitOnLastWindowClosed(False) # 关闭窗口不会关闭应用程序
    app.setStyleSheet(style_sheet)
    window = AudioRecorder()
    sys.exit(app.exec_())
```

清单 9-1 音频录制器应用程序的代码

完成的应用程序如图 9-1 所示。

### 说明

对于本项目，我们需要导入多种不同的资源——几个标准的 Python 模块、一些来自 PyQt 的类，以及我们自己创建的若干附加脚本。几个值得注意的 PyQt 类包括：`QMenu`（用于创建上下文菜单）、`QSystemTrayIcon`（用于在计算机系统托盘中为应用程序提供图标），以及来自 `QtMultimedia` 模块的类：

*   `QAudioRecorder` – 用于录制音频的类
*   `QAudioEncoderSettings` – 提供处理数字音频和音频编码功能的类
*   `QMultimedia` – 在使用 `QtMultimedia` 模块时提供各种标识符的类

`AudioRecorderStyleSheet` 包含应用程序的样式表设置。我们还需要导入 `resources` 脚本，以包含与应用程序相关的图像和其他资源。这两个导入都将在后续章节中介绍。

程序的主类 `AudioRecorder` 继承自 `QWidget`。在这里，我们设置小部件、`QAudioRecorder` 实例以及应用程序主窗口的函数。该应用程序有两个“屏幕”，如图 9-1 所示。当应用程序首次启动时，用户可以看到两个按钮：一个用于选择保存音频文件的路径，另一个用于开始录制过程（该按钮最初通过 `start_button.setEnabled(False)` 被禁用）。

用户通过 `select_path_button` 选择目录。点击该按钮时，它会发出一个连接到 `selectAudioPath()` 的信号。一旦选择了路径，`start_button` 就会被启用。然后，用户可以通过点击 `start_button` 并调用 `startRecording()` 槽来开始录制。

当此操作发生时，会执行几个动作：`audio_recorder` 对象调用 `setOutputLocation()` 来设置音频文件的目标位置；第一个“屏幕”的小部件被禁用，第二个“屏幕”的小部件被启用；`audio_recorder` 调用 `record()` 并开始录制。

在录制过程中，用户可以看到第二个“屏幕”的小部件——`recording_label`、`time_label` 和 `stop_button`。`QAudioRecorder` 类没有使用 `QTimer` 来跟踪已过去的时间，而是提供了一个信号 `durationChanged()`，我们可以在 `displayTime()` 槽中利用它来在录制时更新 `time_label` 的文本。如果用户点击 `stop_button`，则会向 `stopRecording()` 发送一个信号。在这里，我们使用 `audio_recorder.stop()` 来停止录制并切换回第一个“屏幕”。

所有这些小部件都排列在 GUI 窗口的同一个布局 `main_v_box` 中。

#### 使用 QAudioRecorder 类

要使用 `QAudioRecorder` 类创建一个非常简单的音频录制器，我们首先创建一个 `QAudioEncoderSettings` 的实例。需要一个音频编码器来将用户产生的模拟声音转换为数字音频格式。在以下来自清单 9-1 的代码中，你可以看到如何使用 `setCodec()` 来指定音频编解码器格式，在本例中为 `wav`。`setQuality()` 函数用于设置音频编码质量：

```
# 指定音频编码器设置
audio_settings = QAudioEncoderSettings()
audio_settings.setCodec("audio/wav")
audio_settings.setQuality(QMultimedia.HighQuality)
```

接下来，使用 `setEncoderSettings()` 函数将音频编码器设置传递给 `QAudioRecorder` 实例，并设置输出音频文件的路径：

```
audio_recorder = QAudioRecorder()
audio_recorder.setEncodingSettings(audio_settings)
audio_recorder.setOutputLocation(QUrl(path_to_file))
```

要开始录制，调用

```
audio_recorder.record()
```

要结束录制，调用

```
audio_recorder.stop()
```

在清单 9-1 中，`QAudioRecorder` 对象的设置方式类似。

#### 创建应用程序图标

许多桌面应用程序的一个非常常见的功能是在计算机的任务栏中包含一个图标。根据你使用的平台，这些图标有时被称为**系统托盘**或菜单栏，它们是位于计算机桌面顶部或底部的栏。诸如互联网连接、日期、时间和音量等信息通常显示在系统托盘中。应用程序图标也可以放置在系统托盘中，以便方便地访问应用程序或使用菜单执行附加功能。

注意

`QSystemTrayIcon` 类支持 Windows 和 Mac，如果你使用的是 Linux，图标可能不会显示。要检查你的系统是否有可用的系统托盘，请创建一个 `QSystemTrayIcon` 实例（在本例中称为 `tray_icon`），然后运行 `print(tray_icon.isSystemTrayAvailable())`。

要创建系统托盘图标，首先，像清单 9-1 中那样创建一个 `QSystemTrayIcon` 实例：

```
tray_icon = QSystemTrayIcon(QIcon("images/mic_icon.png"))
```

然后，创建菜单实例，添加动作，并将菜单实例传递给 `setContextMenu()`。以下来自清单 9-1 的几行代码展示了如何创建用于关闭程序的动作。**上下文菜单**作为弹出菜单，用于方便地显示与应用程序交互的命令列表：

```
tray_menu = QMenu()
quit_act = tray_menu.addAction("退出")
quit_act.triggered.connect(QApplication.quit)
self.tray_icon.setContextMenu(tray_menu)
self.tray_icon.show()
```

最后，使用 `show()` 使图标在系统托盘中可见。应用程序的图标和上下文菜单如图 9-2 所示。

![../images/499411_1_En_9_Chapter/499411_1_En_9_Fig2_HTML.jpg](img/499411_1_En_9_Fig2_HTML.jpg)

图 9-2

MacOS 上的系统托盘图标及其上下文菜单

程序的典型响应是在关闭主窗口时退出应用程序。使用 PyQt 时，`app.exec_()` 运行应用程序的主循环。关闭主窗口将返回一个值 `0`，表示应用程序成功关闭。这就是 PyQt 应用程序使用以下代码关闭的原因：

```
sys.exit(app.exec_())
```

在清单 9-1 中调用了 `setQuitOnLastWindowClosed()` 函数，以演示在本项目中如何更改此行为：

```
app.setQuitOnLastWindowClosed(False)
```

当窗口关闭时，会显示一条状态通知消息（如图 9-3 所示），告知用户程序仍在后台运行。该通知是使用 `closeEvent()` 中的 `showMessage()` 函数创建的。然后，用户可以使用图 9-2 中所示的上下文菜单重新打开窗口或退出程序。

![../images/499411_1_En_9_Chapter/499411_1_En_9_Fig3_HTML.jpg](img/499411_1_En_9_Fig3_HTML.jpg)

图 9-3

MacOS 上状态通知消息的示例

另一个常见功能是在窗口的左上角显示应用程序图标，或者在 Mac 上显示在 Dock 区域。对于 Windows 和 Linux 用户，通常可以在应用程序主窗口类的初始化过程中设置应用程序图标，使用

```
self.setWindowIcon(QIcon(':/resources/images/mic_icon.png'))
```

要为 Mac 设置图 9-4 中所示的应用程序图标，请使用

```
app.setWindowIcon(QIcon(":/resources/images/mic_icon.png"))
```

注意

Windows 通常使用 ICO 格式的位图文件（`.ico`）作为图标图像，而 MacOS 使用图标资源文件（`.icns`）。为方便起见，项目的 `resources/icons` 文件夹中包含了这两种格式。

![../images/499411_1_En_9_Chapter/499411_1_En_9_Fig4_HTML.jpg](img/499411_1_En_9_Fig4_HTML.jpg)

图 9-4

MacOS Dock 中显示的录音机 GUI 图标

关于设置应用程序图标的更多信息，请参阅 [`https://doc.qt.io/qt-5/appicon.html`](https://doc.qt.io/qt-5/appicon.html)。

### 创建 `.qrc` 资源文件

你可能注意到了，在上一节以及代码清单 9-1 或 9-3 中加载图标路径时，使用了冒号和正斜杠 `:/`。Qt 提供了一个资源管理系统，用于将应用程序的资源（如图像、图标、样式表和其他数据资源）存储在二进制文件中。该文件随后可被包含在应用程序的可执行文件中，确保我们所需的资源不会丢失。

让我们来看看录音机所需的文件。下面，你可以看到应用程序的 Python 脚本和样式表。`images` 和 `icons` 文件夹位于 `resources` 目录下。`AudioRecorder.spec` 文件是构建应用程序可执行文件的结果。最后，你会注意到两个资源文件：`resources.py` 和 `resources.qrc`。其他文件包括 `__init__.py` 和 `README` 文本文件：

```
AudioRecorder
├── __init__.py
├── audio_recorder.py
├── AudioRecorder.spec
├── AudioRecorderStyleSheet.py
├── README.txt
├── resources
│   └── icons
│       ├── mic_icon.icns
│       ├── mic_icon.ico
│   └── images
│       ├── mic_disabled.png
│       ├── mic_hover.png
│       ├── mic_icon.png
│       ├── mic_pressed.png
│       ├── mic.png
│       ├── stop_hover.png
│       ├── stop_pressed.png
│       └── stop.png
├── resources.py
└── resources.qrc
```

Qt 使用资源收集文件（`.qrc`），这些文件采用可扩展标记语言（XML）格式编写，用于在标签之间封装信息。XML 的语法类似于 HTML。代码清单 9-2 显示了为此项目创建的 `.qrc` 文件。

```
# resources.qrc

<file>resources/images/mic_disabled.png</file>
<file>resources/images/mic_hover.png</file>
<file>resources/images/mic_icon.png</file>
<file>resources/images/mic_pressed.png</file>
<file>resources/images/mic.png</file>
<file>resources/images/stop_hover.png</file>
<file>resources/images/stop_pressed.png</file>
<file>resources/images/stop.png</file>
<file>resources/icons/mic_icon.ico</file>
<file>resources/icons/mic_icon.icns</file>

代码清单 9-2
录音机应用程序中使用的资源收集文件代码
```

我们所需的每个资源相对于 `.qrc` 文件的路径都放在 `<file>` 和 `</file>` 标签之间。由于我们使用的是 PyQt，在使用 `.qrc` 文件之前还需要执行一个额外的步骤——我们需要使用 `pyrcc5` 工具从 `.qrc` 文件生成一个 Python 模块。要创建该模块，请导航到项目目录，并在命令行中输入以下代码：

```
$ pyrcc5 resources.qrc -o resources.py
```

这会输出（`-o`）一个名为 `resources.py` 的资源文件。如有必要，你可以指定其他名称。下一步是在我们的应用程序中使用 `import resources` 导入该模块。

**注意**

`resources.py` 文件已包含在内，方便你使用。你可以从“引言”中的 GitHub 链接下载，或使用 `pyrcc5` 生成。

导入模块后，你现在可以使用前缀 `:/` 来访问文件。因此，文件路径 `resources/images/stop.png` 将变为 `:/resources/images/stop.png`。使用 `.qrc` 访问资源还有其他一些功能。例如，如果路径名很长，你可以使用 `file` 标签的 `alias` 属性来访问文件。例如，让我们使用

```
<file alias="mic-img.png">resources/images/mic.png</file>
```

在程序中，此图像可以以 `:/mic-img.png` 的形式访问。

完成后，运行程序以确保访问资源没有问题。此外，如果你在任何时候更新或修改了资源或目录，请务必更新 `.qrc` 文件并重新运行 `pyrcc5` 以更新二进制文件。有关创建资源文件的更多信息，请参阅 [`https://doc.qt.io/qt-5/resources.html`](https://doc.qt.io/qt-5/resources.html)。

### 录音机的样式表

本应用程序中使用的 Qt 样式表代码位于一个单独的 Python 脚本中，如代码清单 9-3 所示。样式表可以应用于 PyQt 应用程序，以创建更具视觉吸引力且响应更快的 GUI。对于录音机 GUI，如果用户将鼠标悬停或点击按钮，`QPushButton` 控件将改变其外观。对于 `start_button` 和 `stop_button` 对象，会根据其状态从资源文件中选择不同的图像。

```
# AudioRecorderStyleSheet.py
# 录音机 GUI 的样式表
style_sheet = """
QWidget {
    background-color: #FFFFFF
}
QPushButton {
    background-color: #AFAFB0;
    border: 2px solid #949495;
    border-radius: 4px;
    padding: 5px
}
QPushButton:hover {
    background-color: #C2C2C4;
}
QPushButton:pressed {
    background-color: #909091;
}
/* 设置开始按钮在正常、悬停
和按下状态下的外观。 */
QPushButton#StartButton {
    background-color: #FFFFFF;
    image: url(:/resources/images/mic.png);
    border: none
}
QPushButton#StartButton:hover {
    image: url(:/resources/images/mic_hover.png);
}
QPushButton#StartButton:pressed {
    image: url(:/resources/images/mic_pressed.png);
}
QPushButton#StartButton:disabled {
    image: url(:/resources/images/mic_disabled.png);
}
/* 设置停止按钮在正常、悬停
和按下状态下的外观。 */
QPushButton#StopButton {
    background-color: #FFFFFF;
    image: url(:/resources/images/stop.png);
    border: none
}
QPushButton#StopButton:hover {
    image: url(:/resources/images/stop_hover.png);
}
QPushButton#StopButton:pressed {
    image: url(:/resources/images/stop_pressed.png);
}
"""
代码清单 9-3
包含录音机应用程序样式表设置的代码
```

在下一节中，你将了解如何打包你的 PyQt 应用程序，以便轻松与他人共享。

### 共享你的 PyQt 应用程序

如今，打包和分发 Python 应用程序的方法有很多。较旧的软件共享方法通常涉及将代码和依赖项打包成一个单独的文件进行分发。以这种方式创建的软件可以被视为成品，开发者无需担心用户的技术能力。

更现代的软件部署选项包括分发开源程序，其他程序员可以在 GitHub 等平台上下载并为其做出贡献，或者将你完成的应用程序上传到 PyPI 仓库，供其他人使用 `pip` 包管理系统安装。这些方法的一个显著缺点是，你可能还需要下载其他 Python 库，这可能导致与你已安装的其他包发生冲突。有关打包 Python 项目最佳实践的更多信息，请访问 Python 打包管理局（PyPA）网站 [`www.pypa.io`](http://www.pypa.io)。

为了创建用户可以立即打开并开始使用的桌面应用程序，我们将研究如何使用 PyInstaller 创建独立的可执行文件。

### 使用 PyInstaller 创建可执行文件

`PyInstaller` 是一款应用程序，可用于将 Python 脚本转换为独立的可执行文件。这意味着 `PyInstaller` 会获取你的 Python 脚本、Python 解释器，然后搜索所有必要的模块和库（甚至包括 PyQt5 模块），并将它们打包在一起，生成一个可以共享的文件夹（或单个可执行文件）。

虽然 `PyInstaller` 可以在 MacOS、Windows、Linux 和其他平台上使用，但值得注意的是，生成的可执行文件仅适用于其创建时所处的系统。要为另一个操作系统创建应用程序，你需要在该操作系统上使用 Python 运行 `PyInstaller`。

还有其他用于打包和分发 Python 应用程序的选项。一些例子包括 `PyOxidizer`、`Briefcase` 和 `fman` 构建系统 (`fbs`)。Riverbank Computing Limited 也有自己的专门用于部署 PyQt 应用程序的软件——`pyqtdeploy`。如果你对使用 `pyqtdeploy` 感兴趣，请查看 [`https://riverbankcomputing.com/software/pyqtdeploy/intro`](https://riverbankcomputing.com/software/pyqtdeploy/intro)。

关于 `PyInstaller` 的更多信息，请访问 [`www.pyinstaller.org`](http://www.pyinstaller.org)。

#### 安装 PyInstaller

要安装最新版本的 `PyInstaller`，请打开电脑的 shell 并运行：

```
$ pip3 install pyinstaller
```

接下来，在命令行中输入以下命令以验证安装是否成功：

```
$ pyinstaller --version
```

这将在控制台中打印出你的 `PyInstaller` 版本，在撰写本文时，版本为 4.0。现在，你可以开始打包你的 Python 应用程序了。

> **注意**
> 在撰写本文时，`PyInstaller` 仅适用于 Python 3.5–3.7 版本。如果你运行的是最新版本的 Python v3.8，则可能需要回退到之前的安装版本，或者选择前面提到的其他打包应用程序。

#### 构建可执行文件

要开始创建可执行文件，首先，导航到应用程序用于运行程序的主文件所在位置。该文件通常称为 `main.py`。对于本项目，主文件是 `audio_recorder.py`：

```
$ cd path/to/AudioRecorder
```

如果你不需要指定任何选项或资源，使用 `PyInstaller` 创建可执行文件几乎不费吹灰之力。在命令行中输入：

```
$ pyinstaller audio_recorder.py
```

运行此命令将创建一个与指定 Python 文件同名的 `.spec` 文件，以及两个新文件夹——`build` 和 `dist`。`.spec` 文件包含 `PyInstaller` 用于构建应用程序的配置设置和指令；`build` 包含准备和分析包所需的日志文件和工作文件；`dist` 包含包含可执行文件的文件夹（或可选地单个文件），该文件夹可以压缩并分发给其他人。

我们可以到此为止，但我们还有一些其他选项可用于指定 `PyInstaller` 输出的可执行文件的参数。下面列出了一些常用的标志：

*   `--windowed, --noconsole` – 创建一个窗口化应用程序，并阻止 shell 窗口随应用程序一起打开（最适合 GUI）。

*   `--onefile` – 将应用程序打包成单个文件，可以分发给其他人，这意味着用户无需安装任何其他包甚至 Python 即可运行该应用程序。

*   `--onedir` – 将应用程序打包到单个文件夹中（默认）。

*   `--icon` – 设置可执行文件的应用程序图标。在 Windows 上使用 `.ico`，在 Linux 上使用 `.png`，在 Mac 上使用 `.icns` 图像文件。

*   `--add-data` – 指定应用程序所需的包含资源（如图像）的其他非二进制文件或文件夹。该选项可以多次使用，并且需要为每个资源进行声明。

*   `--name` – 为 `.spec` 文件和可执行文件创建名称。

让我们看看如何使用它们。在以下命令中，我们指定在运行应用程序时不希望显示 shell 窗口，设置图标的路径，为程序创建名称，并指定主脚本：

```
$ pyinstaller --windowed --icon=resources/icons/mic_icon.icns --name AudioRecorder audio_recorder.py
```

新创建的 `.spec` 文件以及 `build` 和 `dist` 文件夹如图 9-5 所示。你还可以看到 `dist` 文件夹的内容以及带有图标的应用程序。

如果你在 `dist` 文件夹中运行可执行文件，你会注意到我们的图像毫无问题地显示出来。这就是使用 Qt 资源系统和 `resources.qrc` 文件的原因。否则，你需要使用 `--add-data` 标志指定每个资源，或者寻找其他导入数据文件的方法。

> **注意**
> 在 GitHub 和清单 9-4 中找到的 `AudioRecorder.spec` 反映了此构建。

![../images/499411_1_En_9_Chapter/499411_1_En_9_Fig5_HTML.jpg](img/499411_1_En_9_Fig5_HTML.jpg)

图 9-5

使用 `PyInstaller` 和默认的 `--onedir` 标志创建的带有其应用程序图标的音频录制器项目

最后一点，如果你希望在 `dist` 文件夹中创建一个单独的可执行文件，请确保包含 `--onefile` 标志：

```
$ pyinstaller --windowed --onefile --icon=resources/icons/mic_icon.icns --name AudioRecorder audio_recorder.py
```

#### 使用 .spec 文件创建可执行文件

当你运行 `PyInstaller` 时，将根据你指定的选项自动生成一个 `.spec` 文件。该文件也可以在运行 `PyInstaller` 之前使用 `pyi-makespec`（包含在 `PyInstaller` 中）创建，然后用于创建你的可执行文件。

查看清单 9-4 中的注释，了解运行 `PyInstaller` 时修改了哪些设置。

```
# AudioRecorder.spec
# -*- mode: python -*-
block_cipher = None
a = Analysis(['audio_recorder.py'],
# 确保设置路径名
pathex=['/path.to/AudioRecorder'],
binaries=[],
# 使用 datas 指定不在 .qrc 中的资源
datas=[],
hiddenimports=[],
hookspath=[],
runtime_hooks=[],
excludes=[],
win_no_prefer_redirects=False,
win_private_assemblies=False,
cipher=block_cipher,
noarchive=False)
pyz = PYZ(a.pure, a.zipped_data,
cipher=block_cipher)
exe = EXE(pyz,
a.scripts,
[],
exclude_binaries=True,
# 设置可执行文件的名称
name='AudioRecorder',
debug=False,
bootloader_ignore_signals=False,
strip=False,
upx=True,
# 通过将其值设置为 False 来隐藏控制台
# 设置可执行文件的图标
console=False , icon='resources/icons/mic_icon.icns')
coll = COLLECT(exe,
a.binaries,
a.zipfiles,
a.datas,
strip=False,
upx=True,
name='AudioRecorder')
app = BUNDLE(coll,
# 设置应用程序的名称
name='AudioRecorder.app',
# 设置应用程序的图标
icon='resources/icons/mic_icon.icns',
bundle_identifier=None)
```

清单 9-4 音频录制器应用程序的规范文件

你可以通过仅使用 GitHub 上 `AudioRecorder` 目录中的文件和资源来重新创建可执行文件，方法是打开 `.spec` 文件，将清单 9-4 中的 `pathex` 设置为电脑上 `AudioRecorder` 的位置，导航到该文件夹，然后在命令行中输入以下行：

```
$ pyinstaller AudioRecorder.spec
```

Windows 用户需要使用 `mic_icon.ico`；Linux 用户可以使用 `mic_icon.png`。现在，你有了一个可以分发给其他人的可执行文件。

## 下一步是什么？

一旦你拥有了一个可执行文件，你的冒险可能就结束了。不过，对于你们中的一些人来说，你可能需要偶尔更新你的应用程序以修复问题、添加新功能、更新软件，或者将你的可执行文件打包成一个安装程序。前面提到的一些工具，如 Briefcase 和 fbs，包含了打包准备分发到桌面平台的应用程序所需的工具。

还有其他可用的特定平台工具，例如用于创建 macOS 磁盘镜像（`.dmg`）的 `dmgbuild`，用于构建 Windows 可执行文件（`.exe`）的 InstallForge 或 Nullsoft 脚本化安装系统（NSIS），以及用于为 Linux 生成 Debian 源码包（`.deb`）的 `stdeb` 或 `fpm`。

**提示**

在分发软件包之前，请务必检查你所使用软件的许可证。例如，PyQt5 使用两种许可证——Riverbank 商业许可证和 GPL v3。使用 GPL，你可以免费分发你的应用程序，但不能用于商业目的。关于 PyQt 商业版本的更多信息，请访问 [`www.riverbankcomputing.com/commercial/`](http://www.riverbankcomputing.com/commercial/)。关于 GPL 的更多细节，请访问 [`www.gnu.org`](http://www.gnu.org)。

## 总结

构建应用程序的最佳方式始终是站在用户的角度思考。用户不一定是一个人。他们可能是一个由几个人组成的小企业，或者是一个由数百人组成的大企业。重要的是要记住，你构建的应用程序可以作为简化他们生活、为他们省钱或赚钱、或建立新关系的解决方案。

在本章中，我们利用 PyQt 的 `QtMultimedia` 模块构建了一个可用的音频录制器。下一步是使用 PyInstaller 演示如何构建一个可执行文件，以便将你的应用程序分发给其他人。打包和部署 Python 代码没有单一的解决方案，最好找到适合你和你的用户需求的解决方案。

Qt 和 PyQt 是不可思议的工具；正如我们在本指南中所看到的，在构建应用程序时，有大量的第三方库和其他软件为它们提供支持。

在你离开之前，我想感谢你。我希望本书中的课程和项目在某种程度上帮助你解决了自己的问题。感谢你与我一起踏上这段旅程。你的反馈和问题总是受欢迎的。祝你好运！

## 索引

A, B
`add_argument()` 方法
`addNewUserToTable()` 方法
`appendMessage()` 函数
人工智能 (AI)
算法
音频录制器 GUI 应用程序
图标
代码
`QAudioRecorder` 类
`.qrc` 资源文件
`QtMultimedia` 模块
样式表

C
图表类型
数据集
NumPy
散点图
`ChartView` 类
构造函数
聊天机器人
AI 算法
企业
定义
GUI
GUI 解决方案
代码
`createChatbot()`
创建 GUI
绘制消息
库
NLP
`chatButtonPressed()`
计算机视觉
定义
实现
`connectToDatabase()`
槽
容器类
`convertCVToQImage()` 函数
`createHOGDescriptor()` 函数

D
数据分析
数据可视化
代码
数据集
事件
Matplotlib
多线系列
主题/动画
缩放/滚动
数字图像
`DisplayDatabase` 类
拖放机制
示例
图形提示
图像
PyQt
`QDrag` 和 `QMimeData` 类
来源
小部件
可拖动小部件

E
边缘检测
`enterUserMessage()`
`exec_()` 函数

F
FishingStores 数据库
`customers` 表
QtSql 模型
fman 构建系统 (fbs)

G
`get()` 方法
图形用户界面 (GUI)

H
方向梯度直方图 (HOG)
人体检测
人体跟踪
超文本标记语言 (HTML)

I, J, K
图像滤波
`ImageProcessingGUI` 类
图像处理技术
代码
边缘检测
图像滤波
初始窗口
核
点运算符

L
布局管理
`linearRegression()` 函数
`LoginGUI` 类

M
主线程
Matplotlib
图表类型
安装
导航工具栏
PyQt
可视化
`mousePressEvent()` 函数

N
自然语言处理 (NLP)
网络
定义
电子邮件发送器 GUI
电子邮件发送器 GUI 解决方案
代码
`smtplib`
PyQt 网络类
`requestingHTML`
网页
GET 请求 GUI
HTTP
安装
Beautiful Soup
`PyQtWebEngine` 模块
设置
工具栏
Nullsoft 脚本化安装系统 (NSIS)

O
遮挡
OpenCV
BGR 颜色空间
显示图像
人体检测
安装
Mat 对象
播放视频
初始应用程序
PyQt 线程
PyQt
`QLabels`
Qt 样式表
显示图像
使用
开放数据库连接 (ODBC)

P
支付 *vs.* 索赔
点运算符
番茄工作法计时器
休息
代码
创建空窗口
事件处理器
布局管理
PyQt 模块和类
容器
`QTimer`
Qt 样式表
信号
槽
`prepare()` 函数
项目管理 GUI
样式表
任务
Pyqt 应用程序
构建可执行文件
PyInstaller
`.spec` 文件
`PyQtChart` 模块
图表类型
安装
PyQt 框架
Python 打包权威机构 (PyPA)

Q
`QImage`
`QMimeData` 类
`QPixmap`
`QSqlQueryModel`
`QSqlRelationalTableModel`
`QSqlTableModel`
`QtChart` 类
`QTimer` 类

R
`readAll()` 函数
关系数据库管理系统 (RDBMS)
分辨率

S
`setAlternatingRowColors()` 函数
`setObjectName()` 方法
`setQuality()` 函数
`setQuitOnLastWindowClosed()` 函数
`setStyleSheet()` 方法
`setupWindow()` 函数
`SimpleBarGraph` 的 `setupWindow()` 函数
简单线性回归
简单折线图
创建图表
CSV 格式文件
数据集
公共社会支出
PyQt
简单邮件传输协议 (SMTP)
`sizeHint()` 函数
`smtplib` 库
启动画面
SQL 命令
SQL 管理器 GUI
代码
JSON 文件
登录脚本
查询
脚本
启动画面
`stopThread()` 函数
结构化查询语言 (SQL)

T
3D 数据可视化
创建条形图
CSV 数据
数据集
GUI
`Q3DBars`
`Q3DCamera` 类
GUI
GUI 解决方案
代码
创建多个系列
`settings_toolbox` 小部件, 调整属性
`PyQtDataVisualization` 模块
`trainingFinished()` 函数

U, V
用户界面 (UI)
用户管理器应用程序
创建菜单
CSV 格式
对话框
模型/视图编程
窗口
用户管理器 GUI

W, X, Y, Z
工作线程