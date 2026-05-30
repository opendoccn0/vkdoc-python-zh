# 使用 `cv_image` 中的数据创建 `QImage` 实例

```python
converted_Qt_image = QImage(cv_image, width, height, bytes_per_line, QImage.Format_RGB888)

self.image_label.setPixmap(QPixmap.fromImage(converted_Qt_image).scaled(
    self.image_label.width(), self.image_label.height(), Qt.KeepAspectRatio))

if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setStyleSheet(style_sheet)
    window = ImageProcessingGUI()
    sys.exit(app.exec_())
```

清单 5-3

图像处理图形界面代码

图像处理应用程序如图 5-8 所示。

### 说明

首先，导入与示例 5.1 中相同的许多模块和类。这次，请务必导入`numpy`以及几个额外的小部件类——`QCheckbox`、`QSpinBox`、`QDoubleSpinBox`和`QFrame`。

`ImageProcessingGUI`类用于设置图 5-9 所示的主窗口。您可以在左侧看到空的图像标签，右侧有几个用于应用图像处理操作的小部件。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig9_HTML.jpg](img/499411_1_En_5_Fig9_HTML.jpg)

图 5-9

清单 5-3 的初始窗口

*   `contrast_spinbox` – 一个`QDoubleSpinBox`，用于选择修改图像对比度的`float`值。该小部件的范围是 0.0 到 4.0。连接到`adjustContrast()`槽。与`brightness_spinbox`配合使用。

*   `brightness_spinbox` – 一个`QSpinBox`，用于选择调整图像亮度的`int`值。该小部件的范围是–127 到 127。连接到`adjustBrightness()`槽。与`contrast_spinbox`配合使用。

*   `filter_2D_cb` – 一个`QCheckBox`，如果选中，则使用 2D 卷积应用平滑处理。连接到`imageSmoothingFilter()`槽。

*   `canny_cb` – 一个`QCheckBox`，如果选中，则应用 Canny 边缘检测算法。连接到`edgeDetection()`槽。

为每个小部件创建相应的布尔变量，并在每个槽中将其设置为`True`。我们通过检查标签是否设置了像素图来确认用户是否已选择图像，如清单 5-3 所示：

```python
if self.image_label.pixmap() != None:
    self.contrast_adjusted = True
```

如果已加载图像，则用户可以通过单击`apply_process_button`来应用任何不同的操作。`reset_button`将小部件和图像重置回其原始设置。这些小部件都排列在`side_panel_v_box`布局中。一个`QFrame`对象`side_panel_frame`充当不同小部件的容器。菜单栏包含两个操作：`open_act`和`save_act`：

*   `open_act` – 发出一个信号，调用`openImageFile()`。使用 OpenCV 的`imread()`加载图像，创建`Mat`对象`cv_image`，后续操作将在此对象上执行。重置图像时使用`copy_cv_image`。`processed_cv_image`是一个与`cv_image`维度相同的、用零填充的 NumPy 数组，用作对比度和亮度处理的目标图像。

*   `save_act` – 使用 OpenCV 的`imwrite()`函数保存当前的`cv_image`。

虽然 OpenCV 有许多用于操作图像的不同函数，但此 GUI 仅使用了其中几个来演示如何将 OpenCV 集成到您自己的项目中。

#### 几种图像处理技术

根据用户在侧面板中交互过的小部件，所选操作将在`applyImageProcessing()`中应用。操作完成后，输出将使用`convertCVToQImage()`显示在`image_label`上。有关使用 PyQt 图像类的信息，请参考示例 5.1。

现在，让我们花点时间讨论一下此应用程序中使用的图像处理技术。

##### 点运算符

**点运算符**是对图像中的像素执行以生成修改后输出图像的操作。对于项目 5.1，我们专门研究更改图像对比度和亮度的公式：

```
g(X) = af(X) + b
```

其中矩阵**X**指代由像素位置组成的图像，`a`是对比度参数且`a > 0`，`b`是亮度项，`f(`**X**`)`指代在某个有限范围内的操作（输入图像），`g(`**X**`)`是输出图像。

由于这些项是相关的，我们在清单 5-3 的以下代码中检查`contrast_spinbox`或`brightness_spinbox`的值是否已更改。如果至少有一个已更改，则我们可以对图像应用`convertScaleAbs()`函数来更改对比度或亮度。如果只有一个微调框的值被更改，我们仍然需要使用`value()`获取另一个值来执行计算：

```python
if self.contrast_adjusted == True or self.brightness_adjusted == True:
    contrast = self.contrast_spinbox.value()
    brightness = self.brightness_spinbox.value()
    self.cv_image = cv2.convertScaleAbs(self.cv_image, self.processed_cv_image, contrast, brightness)
```

##### 图像滤波器

**图像滤波**是一种非常有用的编辑图像属性的技术。滤波器有助于增强图像中的某些特征使其更清晰，或通过平滑图像来去除其他特征（如噪声）。

如果选中了`filter_2D_cb`，我们创建一个 5×5 的滤波器（或**核**），用 1 填充，并将所有值除以 25。因此，矩阵中的每个条目都等于 1/25。`filter2D()`函数使用提供的核和`cv_image`执行 2D 矩阵卷积。这在清单 5-3 的以下代码中显示：

```python
if self.image_smoothing_checked == True:
    kernel = np.ones((5, 5), np.float32) / 25
    self.cv_image = cv2.filter2D(self.cv_image, -1, kernel)
```

使用这个特定的核意味着，对于图像中的每个像素，5×5 矩阵以该像素为中心，对于落在核下的每个像素，将这些值求和然后除以 25。使用此核将使图像中的特征更平滑。您也可以修改核，以查看不同大小和值将如何影响输出。

OpenCV 还提供了其他图像滤波技术，包括高斯滤波和中值滤波。

##### 边缘检测

最后，让我们看看**边缘检测**，它对于收集图像中物体的边缘、边界和结构信息非常有用。对于此项目，我们将专门使用 Canny 边缘检测。需要注意的是，此方法减少了图像中的噪声量，从而提高了检测边缘的准确性。如果您有兴趣了解更多关于 Canny 边缘检测的信息，可以在 OpenCV 文档网站上找到更多信息。

如果选中了`canny_cb`，我们使用`Canny()`函数，将`cv_image`以及最小和最大阈值传递给它，以确定检测到的边缘是否真的是边缘，如清单 5-3 中的以下代码片段所示：

```python
if self.edge_detection_checked == True:
    self.cv_image = cv2.Canny(self.cv_image, 100, 200)
    self.convertCVToQImage(self.cv_image)
```

图 5-10 显示了在图像上使用边缘检测的结果。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig10_HTML.jpg](img/499411_1_En_5_Fig10_HTML.jpg)

图 5-10

窗口中显示的 Canny 边缘检测算法输出

前面的两个示例演示了在 PyQt GUI 中使用 OpenCV 可视化图像的方法。接下来，让我们看看如何处理视频数据。

## 示例 5.2：在 PyQt 中显示来自 OpenCV 的视频

在了解了如何创建用于处理图像的 GUI 之后，下一个示例（如图 5-11 所示）将解释如何使用 OpenCV 加载视频文件并在 PyQt 控件上播放视频。用户可以使用该应用程序查看视频文件，或使用计算机的内置摄像头。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig11_HTML.jpg](img/499411_1_En_5_Fig11_HTML.jpg)

图 5-11

使用计算机的网络摄像头在窗口中显示视频

清单 5-4 中创建的程序展示了如何显示使用 `OpenCV` 加载的视频，并介绍了关于线程的概念，同时演示了如何在应用程序中实现线程。

```markdown
# display_video.py

## 导入必要的模块

```python
import sys, os, cv2
from numpy import ndarray
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QLabel, QPushButton, QLineEdit, QFrame, QFileDialog, QMessageBox, QHBoxLayout, QVBoxLayout, QAction)
from PyQt5.QtGui import QPixmap, QImage
from PyQt5.QtCore import Qt, QThread, pyqtSignal
```

```python
style_sheet = """
QLabel#VideoLabel{
color: darkgrey;
border: 2px solid darkgrey;
qproperty-alignment: AlignCenter
}"""
```

## VideoWorkerThread 类

```python
class VideoWorkerThread(QThread):
    """用于捕获视频和执行人体检测的工作线程。"""
    frame_data_updated = pyqtSignal(ndarray)
    invalid_video_file = pyqtSignal()

    def __init__(self, parent, video_file=None):
        super().__init__()
        self.parent = parent
        self.video_file = video_file

    def run(self):
        """我们希望在线程中运行的代码（本例中使用 OpenCV 捕获视频）放置在此函数中。start() 之后会调用 run()。"""
        capture = cv2.VideoCapture(self.video_file) # 0 打开默认摄像头
        if not capture.isOpened():
            self.invalid_video_file.emit()
        else:
            while self.parent.thread_is_running:
                # 从摄像头读取帧
                ret_val, frame = capture.read()
                if not ret_val:
                    break # 出错或视频已结束
                else:
                    frame = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
                    self.frame_data_updated.emit(frame)
                # waitKey() 在指定时间内显示图像，此处为 30 毫秒
                cv2.waitKey(30)

    def stopThread(self):
        """在停止线程前处理所有待处理事件。"""
        self.wait()
        QApplication.processEvents()
```

## DisplayVideo 类

```python
class DisplayVideo(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并将其内容显示到屏幕上。"""
        self.setMinimumSize(800, 500)
        self.setWindowTitle('示例 5.2 - 显示视频')
        self.thread_is_running = False
        self.setupWindow()
        self.setupMenu()
        self.show()

    def setupWindow(self):
        """在主窗口中设置控件。"""
        self.video_display_label = QLabel()
        self.video_display_label.setObjectName("VideoLabel")
        self.display_video_path_line = QLineEdit()
        self.display_video_path_line.setClearButtonEnabled(True)
        self.display_video_path_line.setPlaceholderText("选择视频或使用网络摄像头")
        self.start_button = QPushButton("开始视频")
        self.start_button.clicked.connect(self.startVideo)
        stop_button = QPushButton("停止视频")
        stop_button.clicked.connect(self.stopCurrentVideo)
        # 创建水平和垂直布局
        side_panel_v_box = QVBoxLayout()
        side_panel_v_box.setAlignment(Qt.AlignTop)
        side_panel_v_box.addWidget(self.display_video_path_line)
        side_panel_v_box.addWidget(self.start_button)
        side_panel_v_box.addWidget(stop_button)
        side_panel_frame = QFrame()
        side_panel_frame.setMinimumWidth(200)
        side_panel_frame.setLayout(side_panel_v_box)
        main_h_box = QHBoxLayout()
        main_h_box.addWidget(self.video_display_label, 1)
        main_h_box.addWidget(side_panel_frame)
        # 创建容器控件并设置主窗口的控件
        container = QWidget()
        container.setLayout(main_h_box)
        self.setCentralWidget(container)

    def setupMenu(self):
        """用于选择本地视频的简单菜单栏。"""
        # 为文件菜单创建动作
        open_act = QAction('打开...', self)
        open_act.setShortcut('Ctrl+O')
        open_act.triggered.connect(self.openVideoFile)
        # 创建菜单栏
        menu_bar = self.menuBar()
        menu_bar.setNativeMenuBar(False)
        # 创建文件菜单并添加动作
        file_menu = menu_bar.addMenu('文件')
        file_menu.addAction(open_act)

    def startVideo(self):
        """创建并开始运行工作线程以播放视频。"""
        self.thread_is_running = True
        self.start_button.setEnabled(False)
        self.start_button.repaint()
        # 如果用户选择了本地文件，则创建工作线程实例
        if self.display_video_path_line.text() != "":
            video_file = self.display_video_path_line.text()
            self.video_thread_worker = VideoWorkerThread(self, video_file)
        else:
            # 使用网络摄像头
            self.video_thread_worker = VideoWorkerThread(self, 0)
        # 连接线程的信号以更新 video_display_label 中的帧
        self.video_thread_worker.frame_data_updated.connect(self.updateVideoFrames)
        self.video_thread_worker.invalid_video_file.connect(self.invalidVideoFile)
        self.video_thread_worker.start() # 启动线程

    def stopCurrentVideo(self):
        """停止当前视频，处理事件，并清除 video_display_label。"""
        if self.thread_is_running == True:
            self.thread_is_running = False
            self.video_thread_worker.stopThread()
            self.video_display_label.clear()
            self.start_button.setEnabled(True)

    def openVideoFile(self):
        """打开视频文件并在行编辑控件中显示文件路径。"""
        video_file, _ = QFileDialog.getOpenFileName(self, "打开视频", os.getenv('HOME'), "视频文件 (*.mp4 *.avi)")
        if video_file:
            self.display_video_path_line.setText(video_file) # 使用所选文件的路径
        else:
            QMessageBox.information(self, "错误", "未加载任何视频。", QMessageBox.Ok)

    def updateVideoFrames(self, video_frame):
        """视频是一系列快速连续播放的图像集合。对于视频中的每一帧（图像），将其转换为 QImage 对象以在 QLabel 控件中显示。"""
        # 获取帧的形状：高度 * 宽度 * 通道数。BGR/RGB/HSV 图像有 3 个通道
        height, width, channels = video_frame.shape # 格式：(行数, 列数, 通道数)
        # 一行中图像像素所需的字节数；取决于通道数
        bytes_per_line = width * channels
        # 使用视频文件中的数据创建 QImage 实例
        converted_Qt_image = QImage(video_frame, width, height, bytes_per_line, QImage.Format_RGB888)
        # 设置 video_display_label 的像素图
        self.video_display_label.setPixmap(QPixmap.fromImage(converted_Qt_image).scaled(
            self.video_display_label.width(), self.video_display_label.height(), Qt.KeepAspectRatioByExpanding))

    def invalidVideoFile(self):
        """显示对话框以通知用户加载视频时发生错误。"""
        QMessageBox.warning(self, "错误", "未加载任何视频。", QMessageBox.Ok)
        self.start_button.setEnabled(True)

    def closeEvent(self, event):
        """重新实现关闭事件以确保线程关闭。"""
        if self.thread_is_running == True:
            self.video_thread_worker.quit()
```

## 主程序入口

```python
if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setStyleSheet(style_sheet)
    window = DisplayVideo()
    sys.exit(app.exec_())
```

清单 5-4 演示如何在 PyQt 中显示使用 OpenCV 加载的视频
```

用于播放视频的完整应用程序如图 5-11 所示。

### 说明

使用 OpenCV 和 PyQt 创建用于显示视频的 GUI 需要更多的工作，因为 PyQt 中应用程序的创建方式有所不同。我们仍然需要其他示例中导入的许多相同包，以及一些额外的包。

从 `numpy` 中，我们导入 `ndarray` 类，用于创建数组来存储视频中每一帧的数据。`QThread` 用于创建与应用程序主线程分离的独立线程。`pyqtSignal` 在 PyQt 中用于创建自定义信号。

应用程序的主窗口由一个用于显示视频的 `QLabel` 和一个侧面板组成，侧面板包含一个用于显示所选视频文件路径的 `QLineEdit` 控件，以及两个用于播放和停止视频的 `QPushButton` 控件。图 5-12 显示了应用程序首次打开时的窗口。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig12_HTML.jpg](img/499411_1_En_5_Fig12_HTML.jpg)

图 5-12

清单 5-4 中创建的初始应用程序

运行视频与使用 OpenCV 显示图像类似。关键区别在于，我们需要创建一个循环来连续读取每一帧。如清单 5-5 所示。

```
capture = cv2.VideoCapture(0) # 视频捕获对象
while (True):
ret_val, frame = capture.read() # 读取帧
# 在视频中显示结果帧
cv2.imshow('Frame', frame)
# 以 1 毫秒的速度显示帧；按 q 键退出
if cv2.waitKey(1) & 0xFF == ord('q'):
break
capture.release() # 释放捕获对象
cv2.destroyAllWindows() # 销毁所有窗口
清单 5-5
在 OpenCV 中显示视频的示例代码
```

然而，如果我们要在 PyQt 中播放使用 OpenCV 加载的视频，我们需要首先考虑 PyQt 如何处理事件，以避免应用程序冻结。

#### PyQt 中的线程概述

当使用 `exec_()` 启动 PyQt 应用程序时，程序的事件循环开始。启动事件循环也会创建一个**线程**。该线程被称为**主线程**，应用程序中发生的所有事件（例如单击按钮或在行编辑控件中输入文本）都将使用计算机的中央处理器（CPU）和其他资源按顺序处理。

打开和显示来自 OpenCV 的视频会导致我们的应用程序因需要更多资源而挂起。由于 GUI 必须在主线程中运行，我们需要创建一个辅助线程（也称为**工作线程**），以从主线程卸载一些额外的处理工作，并保持应用程序的响应性。在 PyQt 中，主线程与任何辅助线程之间的通信通过信号和槽进行管理。

创建辅助线程的过程包括：

1.  继承 `QThread` 并重新实现 `run()` 函数

2.  在主线程中创建工作线程的实例，并调用 `start()` 开始运行该线程

`VideoWorkerThread` 将作为此应用程序的工作线程，负责打开视频文件和更新帧。虽然所有控件类都有自己内置的信号，但您也可以使用 `pyqtSignal` 为继承自 `QObject` 的类创建自定义信号。清单 5-4 中 `VideoWorkerThread` 类创建的两个自定义信号如下所示：

```
frame_data_updated = pyqtSignal(ndarray)
invalid_video_file = pyqtSignal()
```

每当需要更新视频帧时，就会发出 `frame_data_updated` 信号。有许多 PyQt 类（包括所有控件）无法在辅助线程中运行。为了在 `video_file` 路径不正确时使用 `QMessageBox` 向用户显示错误消息，`invalid_video_file` 用于在主线程中发出信号。

我们希望在辅助线程中执行的任何进程都需要添加到 `run()` 中。创建 `videoCapture` 实例并将 `video_file` 作为参数传递。使用 `isOpened()` 函数检查捕获是否有效；如果无效，我们发出 `invalid_video_file` 信号并调用主线程中的 `invalidVideoFile()` 槽来通知用户错误。

否则，只要 `thread_is_running` 为 `True`，就使用 `read()` 加载该 `frame` 的图像数据，从 BGR 颜色空间转换为 RGB，并发出 `frame_data_updated` 信号以更新 `updateVideoFrames()` 槽中的帧。

如果用户单击 `start_button`，我们创建一个 `VideoWorkerThread` 实例，将自定义的 `pyqtSignal` 连接到它们对应的槽，并通过调用清单 5-4 主线程中的 `start()` 来运行工作线程：

```
self.video_thread_worker.start() # 启动线程
```

最后，如果按下 `stop_button`，则调用 `stopThread()` 函数，使用 `wait()` 阻塞主线程直到 `run()` 完成。然后调用 `QApplication.processEvents()` 来处理主线程中所有待处理的事件。在 GUI 中播放视频的效果如图 5-13 所示。在项目 5.2 中，我们将了解如何应用目标识别技术来检测视频中的人。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig13_HTML.jpg](img/499411_1_En_5_Fig13_HTML.jpg)

图 5-13

在 GUI 窗口中显示选定的视频文件

## 项目 5.2：人体检测与跟踪 GUI

在图像和视频中检测物体，特别是人脸和人物，有许多实际应用，尤其是在视觉监控系统、摄影以及自动驾驶车辆的行人检测中。在图像和视频数据中检测和跟踪人是两个略有不同的任务。**人体检测**涉及查找图像中存在的所有人。在定位到人之后，**人体跟踪**可以利用视频序列中的检测结果来跟踪个体的路径。这在跟踪行走在充满其他移动物体和人的杂乱环境中的行人时特别有用。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig14_HTML.jpg](img/499411_1_En_5_Fig14_HTML.jpg)

图 5-14

集成到 PyQt 应用程序中的 HOG（方向梯度直方图）描述符。右侧图像显示了一个描述符错误预测检测到人的实例

在本项目中，您将使用常用工具的组合——方向梯度直方图（HOG）描述符和线性支持向量机（SVM）^(¹⁰)——创建一个简单的人体检测与跟踪应用程序，用于检测视频中的人。这些算法超出了本书的范围。有关更多信息，请查看 OpenCV 文档或本章脚注中提到的参考资料。

## 人体检测与跟踪 GUI 解决方案

清单 5-6 的结构与您在示例 5.2 中构建的应用程序类似，但移除了一些功能，最明显的是删除了菜单栏。这将使我们能够更专注于实现人体检测的功能。这次使用 `QThread` 来创建一个辅助线程，用于播放视频以及使用 HOG 描述符检测人体。

注意

请参考“引言”中的 GitHub 链接下载代码中使用的视频文件，或编辑清单 5-6 中的 `video_file` 路径以使用您自己的视频。

```
human_detection.py
# 导入必要的模块
import sys, cv2
from numpy import ndarray, array
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QLabel, QPushButton, QFrame, QHBoxLayout, QVBoxLayout)
from PyQt5.QtGui import QPixmap, QImage
from PyQt5.QtCore import Qt, QThread, pyqtSignal
style_sheet = """
QLabel#VideoLabel{
color: darkgrey;
border: 2px solid darkgrey;
qproperty-alignment: AlignCenter
}"""
class VideoWorkerThread(QThread):
    """用于捕获视频的工作线程。"""
    frame_data_updated = pyqtSignal(ndarray)
    def __init__(self, parent, video_file=None):
        super().__init__()
        self.parent = parent
        self.video_file = video_file
    def run(self):
        """我们希望在线程中运行的代码（此处为使用 OpenCV 捕获视频）放置在此函数中。start() 之后会调用 run()。"""
        self.capture = cv2.VideoCapture(self.video_file) # 0 打开默认摄像头
        while self.parent.thread_is_running:
            # 从摄像头读取帧
            ret_val, frame = self.capture.read()
            if not ret_val:
                break # 出错或视频已结束
            else:
                frame = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
                # 调整图像大小以加快检测速度
                frame = cv2.resize(frame, (600, 400))
                rects = self.createHOGDescriptor(frame)
                # 在帧中绘制检测结果（矩形）；tr 和 br 分别指检测到的矩形左上角和右下角。
                for (x_tr, y_tr, x_br, y_br) in rects:
                    frame = cv2.rectangle(frame, (x_tr, y_tr), (x_br, y_br), (0, 0, 255), 2)
                self.frame_data_updated.emit(frame)
    def createHOGDescriptor(self, frame):
        """函数创建用于人体检测的 HOG 描述符，并返回检测结果（矩形）。"""
        # 初始化 OpenCV 的 HOG 描述符和 SVM 分类器
        hog = cv2.HOGDescriptor()
        hog.setSVMDetector(cv2.HOGDescriptor_getDefaultPeopleDetector())
        # 检测图像中的人体并返回边界矩形。修改 detectMultiScale() 中的参数会影响检测精度。winStride 指滑动窗口在 x 和 y 方向移动的步数；对滑动窗口进行填充以提高精度；较小的 scale 值会提高检测精度，但也会增加处理时间
        rects, weights = hog.detectMultiScale(frame, winStride=(4, 4),
                                              padding=(8, 8), scale=1.1)
        # 对于图像中检测到的每个矩形，将矩形角点的值添加到一个数组中
        rects = array([[x, y, x + width, y + height] for (x, y, width, height) in rects])
        return rects
    def stopThread(self):
        """在停止线程之前处理所有待处理事件。"""
        self.wait()
        QApplication.processEvents()
class DisplayVideo(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()
    def initializeUI(self):
        """初始化窗口并在屏幕上显示其内容。"""
        self.setMinimumSize(800, 500)
        self.setWindowTitle('5.2 - 人体检测 GUI')
        self.thread_is_running = False
        self.setupWindow()
        self.show()
    def setupWindow(self):
        """在主窗口中设置控件。"""
        self.video_display_label = QLabel()
        self.video_display_label.setObjectName("VideoLabel")
        self.start_button = QPushButton("开始视频")
        self.start_button.clicked.connect(self.startVideo)
        stop_button = QPushButton("停止视频")
        stop_button.clicked.connect(self.stopCurrentVideo)
        # 创建水平和垂直布局
        side_panel_v_box = QVBoxLayout()
        side_panel_v_box.setAlignment(Qt.AlignTop)
        side_panel_v_box.addWidget(self.start_button)
        side_panel_v_box.addWidget(stop_button)
        side_panel_frame = QFrame()
        side_panel_frame.setMinimumWidth(200)
        side_panel_frame.setLayout(side_panel_v_box)
        main_h_box = QHBoxLayout()
        main_h_box.addWidget(self.video_display_label, 1)
        main_h_box.addWidget(side_panel_frame)
        # 创建容器控件并设置主窗口的控件
        container = QWidget()
        container.setLayout(main_h_box)
        self.setCentralWidget(container)
    def startVideo(self):
        """创建并启动工作线程以播放视频。"""
        self.thread_is_running = True
        self.start_button.setEnabled(False)
        self.start_button.repaint()
        # 使用本地视频文件创建工作线程实例
        video_file = "media/people_mall.mp4"
        self.video_thread_worker = VideoWorkerThread(self, video_file)
        # 连接到线程的信号，以更新 video_display_label 中的帧
        self.video_thread_worker.frame_data_updated.connect(self.updateVideoFrames)
        self.video_thread_worker.start() # 启动线程
    def stopCurrentVideo(self):
        """停止当前视频，处理事件，并清除 video_display_label。"""
        if self.thread_is_running == True:
            self.thread_is_running = False
            self.video_thread_worker.stopThread()
            self.video_display_label.clear()
            self.start_button.setEnabled(True)
    def updateVideoFrames(self, video_frame):
        """视频是快速连续播放的图像集合。对于视频中的每一帧（图像），将其转换为 QImage 对象以在 QLabel 控件中显示。"""
        # 获取帧的形状：高度 * 宽度 * 通道数。BGR/RGB/HSV 图像有 3 个通道
        height, width, channels = video_frame.shape # 格式：(行数, 列数, 通道数)
        # 一行图像像素所需的字节数；取决于通道数
        bytes_per_line = width * channels
        # 使用视频文件中的数据创建 QImage 实例
        converted_Qt_image = QImage(video_frame, width, height, bytes_per_line, QImage.Format_RGB888)
        # 设置 video_display_label 的 pixmap
        self.video_display_label.setPixmap(QPixmap.fromImage(converted_Qt_image).scaled(
            self.video_display_label.width(), self.video_display_label.height(), Qt.KeepAspectRatioByExpanding))
    def closeEvent(self, event):
        """重新实现关闭事件以确保线程关闭。"""
        if self.thread_is_running == True:
            self.video_thread_worker.quit()
if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setStyleSheet(style_sheet)
    window = DisplayVideo()
    sys.exit(app.exec_())
```

清单 5-6
人体检测与跟踪 GUI 的代码

图 5-14 展示了完成后的 GUI，其中包含人体检测的准确预测和错误预测示例。

### 说明

有关线程或设置此应用程序主窗口的更多信息，请参考示例 5.2。打开应用程序后（如图 5-15 所示），用户可以点击 `start_button` 开始播放视频。这将创建 `video_thread_worker` 实例并启动辅助线程，在该线程中更新帧并检测行人。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig15_HTML.jpg](img/499411_1_En_5_Fig15_HTML.jpg)

图 5-15

清单 5-6 中创建的人体检测与跟踪 GUI

在辅助线程的 `run()` 方法中，我们创建了 `videoCapture` 对象，并使用 `read()` 函数加载视频中的帧。根据计算机 CPU 的性能，运行视频和检测对象可能会显著影响播放速度。使用 `resize()` 将图像调整为更小的尺寸会影响应用程序的性能，但也可能导致图像信息丢失。

接下来，我们调用 `createHOGDescriptor()` 函数，在该函数中创建 `HOGDescriptor()` 实例，然后将其输入 SVM 检测器。`detectMultiScale()` 函数检测帧中的人体，并生成图 5-14 中不同检测结果周围的矩形边界值。使用列表推导式将单帧中的所有不同检测结果追加到 `rects` 列表中，返回后使用以下代码绘制在图像上：

```python
for (x_tr, y_tr, x_br, y_br) in rects:
    frame = cv2.rectangle(frame, (x_tr, y_tr), (x_br, y_br), (0, 0, 255), 2)
```

此过程会重复进行，直到用户点击 `stop_button` 或视频文件播放完毕。

## 摘要

计算机视觉的目标是创建能够理解视觉数据中信息的系统。通过利用图像、视频及其他数字格式，我们可以借助计算机视觉从二维场景中提取三维特征、结构及理解。将这些技术与人工智能和机器学习等其他研究领域相结合，就能创建出能够与环境交互的智能视觉系统。

尽管当前的计算机视觉系统仍缺乏更深层次的上下文理解和情境感知能力，但相关研究、数据量的增长以及更快的硬件设备正在持续提升现代技术的性能。

视觉数据可以以不同形式存储，包括图像和视频。基于此，本章创建了涵盖这两种格式的 PyQt 图形用户界面，并与 OpenCV 库进行了集成。本章的主要项目聚焦于图像处理和人形检测，介绍了计算机视觉中常用的一些方法。所创建的程序可作为更大型 GUI 应用程序的基础。同样值得注意的是，PyQt 拥有自己的模块来处理图像、视频甚至音频。我们将在第 9 章简要介绍 PyQt 的媒体类。

在第 6 章中，你将学习如何使用 PyQt5 构建用于可视化三维数据的 GUI。

脚注 1   2