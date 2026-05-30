# 5. 计算机视觉的图形用户界面

当你看到图 5-1 中的下图时，你看到了什么？你可能会注意到行走的人群、路标、建筑物，甚至灯光和店面。从这张图片中，你或许会回忆起自己曾走过的类似繁华街道，或是与家人朋友在城市中度过的时光。图片中的细微细节，比如“限制停车区”的标识，可能会格外醒目；而其他信息，例如英国国旗，则会为你提供关于拍摄地点的线索和细节。此外，你还能在视觉上区分前景中所有不同的人物和衣物，尽管他们开始移动并与背景融为一体。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig1_HTML.jpg](img/499411_1_En_5_Fig1_HTML.jpg)

图 5-1

通过观察这张图片，你能推断出哪些信息？图片来自 [`unsplash.com`](https://unsplash.com)

这些我们轻易就能从一张图片中获取的记忆和视觉线索，对人类来说通常微不足道。然而，对于计算机而言，图 5-1 中的图像仅仅是一个像素数组，即一组排列在一起、代表红、绿、蓝颜色的数字。就像人类在没有上下文的情况下难以从充满数值的行列中获取意义一样，计算机也难以理解图像中物体和颜色所蕴含的含义。

让我们再看几个对人类来说易于理解、但对机器来说却颇具难度的图像示例。请看图 5-2 中的图像。所有图片都展示了同一个著名地标——悉尼歌剧院，尽管该建筑是从不同视角、在不同光照条件下拍摄的，我们仍然能够识别出它的结构。那些对我们来说可能只是细微变化的东西，比如视角或光照的视觉变化，也可能给计算机带来问题。正确匹配使物体或人物可识别的关键特征的能力，对计算机来说至关重要，尤其是在物体识别和图像配准方面。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig2_HTML.jpg](img/499411_1_En_5_Fig2_HTML.jpg)

图 5-2

从不同视角看到的澳大利亚新南威尔士州悉尼的悉尼歌剧院。图片来自 [`pixabay.com`](https://pixabay.com)

计算机面临的另一个复杂情况如图 5-3 所示。**遮挡**发生在两个或多个物体靠近移动，导致它们看起来融合在一起，或者一个物体在图像中部分或完全遮挡了另一个物体时。这可能会引发问题，尤其是在创建用于跟踪物体的计算机系统时。

幸运的是，近几十年来，一个名为计算机视觉的新研究领域应运而生，其目标是让计算机不仅能像人类一样理解照片，还能理解视频。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig3_HTML.jpg](img/499411_1_En_5_Fig3_HTML.jpg)

图 5-3

你看到了多少只羊？遮挡甚至对人类来说也可能具有挑战性。图片来自 [`unsplash.com`](https://unsplash.com)

计算机视觉被应用于许多不同的行业和研究领域。本章主要介绍一些基本概念，用于创建图形用户界面，以使用 PyQt 和 Python 解决计算机视觉问题。由于视觉数据可以通过图像（进而通过视频）进行可视化，本章也分为两部分来涵盖这两种数字媒体。

在本章中，你将：

*   了解计算机视觉领域。

*   学习并安装 OpenCV 库。

*   创建用于处理图像或视频数据的图形用户界面。

*   发现计算机视觉应用中使用的 OpenCV 函数，用于：

    *   图像处理

    *   人体检测与跟踪

*   简要了解如何在 PyQt 应用程序中使用 `QThread` 进行线程处理。

在接下来的几节中，你将学习一些关于计算机视觉、数字图像和 OpenCV 库的知识。

## 什么是计算机视觉？

**计算机视觉**^(⁹) 是计算机科学的一个领域，旨在创建能够解释从数字数据中获取的视觉信息并做出相应反应的计算机系统。利用二维或三维数字媒体，计算机视觉试图恢复三维结构并理解世界，从而更好地洞察视觉场景。该领域结合了工程、科学和统计方法，以解决对人类视觉系统来说轻而易举的复杂问题。

计算机视觉系统的实现已被用于提升许多行业的能力，包括计算机图形学、零售、医疗、监控、人脸和物体识别等。我们周围充斥着运用计算机视觉技术的应用：通过人脸识别解锁手机、整理和推荐图片，甚至管理和审核在线留言板中的图像内容。

机器也从计算机视觉技术中受益匪浅。应用于人工智能、机器学习和深度学习领域后，机器人开始更好地理解和与视觉世界互动。重复性任务可以通过机器实现自动化，自动驾驶汽车可以实时分析视频流，以精确导航并检测其他车辆、行人和道路。我们每天上传到互联网的大量视觉内容，加上近年来计算处理能力的提升，只会进一步改善智能计算机系统的潜力。

在进入代码之前，让我们先了解一下数字图像的基本结构，以帮助在 PyQt 中创建 GUI 应用程序。

### 数字图像概述

数字图像是我们所处环境的视觉呈现。作为人类，我们能够通过视觉感知并识别图像中的物体、人物或地点。然而，对于计算机而言，图像只是一个整数值数组。这一概念如图 5-4 所示。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig4_HTML.jpg](img/499411_1_En_5_Fig4_HTML.jpg)

图 5-4

计算机在灰度图像中仅看到数字的表示方式。值 0 和 255 分别代表黑色像素和白色像素，介于两者之间的值则代表不同深浅的灰色。修改后的图像原图来自 [`pixabay.com`](https://pixabay.com)

数字图像中存储的视觉信息实际上被编码为数值。每个整数代表给定颜色的强度值，范围从 0 到 255，并分配给一个像素，即图像中最小的元素。通过将像素组合并组织成一个二维像素矩阵，我们可以创建图像。矩阵中的行和列分别对应图像的高度和宽度。图像的**分辨率**指的是图像的大小或像素数量。

由于图像可以用矩阵来定义，因此也可以使用像素的具体坐标来访问和操作单个像素，我们将行值记为 x，列值记为 y。图像的左上角起始坐标为 (0, 0)，x 值沿行向下递增，y 值沿列向右递增。

对于灰度图像（如图 5-4 所示），像素值以 8 位整数表示像素的亮度，表达范围为 0–255 的可能值。彩色图像则具有第三个维度，即**通道**，通常使用三种颜色来指定：红色、绿色和蓝色（RGB）。每种颜色代表一个通道，这意味着 RGB 图像有三个通道。混合不同的 RGB 值可以产生新的颜色。PyQt 和 OpenCV 都提供了处理 RGB 以及其他颜色空间（如 BGR（蓝、绿、红）、HSV（色调、饱和度、明度）和灰度）的方法。

处理视频也同样直接，因为视频本质上是由一系列图像以极快的速度播放组合而成，从而产生运动的印象。

## OpenCV 简介

在本章中，我们将介绍一个非常流行的软件库——**OpenCV**，它支持包括 Python 在内的几种不同编程语言。OpenCV 既是开源的，也是跨平台的，包含大量经过优化的算法和模块，专为创建实时计算机视觉、机器学习和深度学习应用而设计，这些应用的处理过程可以利用 OpenCV 对图形处理单元（GPU）的支持来加速。该库的设计注重易用性，并被众多大大小小的公司公开使用。

OpenCV 中的图像以 `Mat` 对象的形式存储，这些容器矩阵包含了图像中的像素值。以下列表列出了 OpenCV 的部分用途：

*   图像处理功能，例如图像滤波、变换和色彩空间转换

*   相机标定和三维重建，用于从二维图像和视频中获取三维信息

*   分析视频以进行运动提取和特征跟踪

*   物体检测，其中也包括面部和人物识别

*   用于分类和回归分析的机器学习和深度学习

*   图像拼接，用于从多张图像创建全景图

更多关于 OpenCV 的信息可以在 [`https://opencv.org`](https://opencv.org) 找到。

接下来，让我们看看如何使用 `pip` 包管理器安装 OpenCV，然后开始创建我们的第一个用于显示图像的 GUI。

### 安装 OpenCV

下载 OpenCV 有几种选择。一种方法是从 OpenCV 官网或 GitHub 上的 [`https://github.com/opencv/opencv`](https://github.com/opencv/opencv) 下载源码并安装。也支持使用 Anaconda 包管理器安装 OpenCV。

值得庆幸的是，还有一个非官方的 PyPI wheel，可以让你在桌面电脑上使用 `pip3` 命令轻松下载 OpenCV。根据你的需求，有几种不同的选择。如果你只需要 OpenCV 的主要模块（包括图像处理、视频分析和机器学习），请打开电脑的命令行界面并运行：

```
$ pip3 install opencv-python
```

对于本章中的示例，此命令已足够。如果你想访问额外的模块，包括用于处理 GPU 的模块，请输入：

```
$ pip3 install opencv-contrib-python
```

截至本书出版时，OpenCV 的当前版本是 4.4.0。安装完成后，打开 Python 3 shell 并检查 OpenCV 是否正常工作。输入：

```
>>> import cv2
```

如果没有出现错误，那么你就可以开始使用 OpenCV 了。

**提示**

虽然现在你不会收到错误，但在运行第一个 GUI 程序后，你可能会收到关于 `PyQt` 和 `OpenCV` 需要使用共享 Qt 资源的错误。用于编译 `PyQt5` 的 Qt 版本与 `OpenCV` 使用的版本不同。如果发生这种情况，首先使用 `pip3 uninstall <opencv-package-name>` 卸载 `OpenCV`。然后，根据你的需求，使用 `pip3 install opencv-python-headless` 或 `opencv-contrib-python-headless` 安装无头环境。这些包不包含任何 GUI 功能。

对于在使用 `OpenCV` 和 `PyQt` 时遇到问题的 Linux 用户（特别是 Ubuntu），你也可以尝试使用 APT 包管理器。如果之前的安装选项仍然给你带来麻烦，请尝试运行以下代码来安装 `OpenCV`：

```
$ sudo apt install python3-opencv
```

更多关于安装的信息可以在 `OpenCV` 文档中找到，特别是网站上的“OpenCV 教程”部分，地址为 [`https://docs.opencv.org/master/`](https://docs.opencv.org/master/)。

**注意**

在继续之前，请确保你已经安装了 `NumPy` 库，用于处理 `OpenCV` 中的图像数据。安装 `NumPy` 的内容已在第 3 章中介绍过。

## 示例 5.1：在 PyQt 中显示来自 OpenCV 的图像

在第一个示例中，你将学习如何使用 `PyQt` 图像类和 `OpenCV` 函数来读取和显示图像。你将创建一个简单的 GUI，该 GUI 还将演示如何使用不同的色彩空间，以及如何转换 `OpenCV` 图像，使其能够通过 `PyQt` 小部件进行查看。图 5-5 展示了图像在应用程序窗口中的显示效果。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig5_HTML.jpg](img/499411_1_En_5_Fig5_HTML.jpg)

图 5-5

两张图像都使用 Qt 类显示在 `QLabel` 小部件上。左侧图像显示原始图像。右侧图像显示同一张图像，但使用的是 `OpenCV` 所用的 BGR 色彩空间

图 5-5 中描绘的 GUI 窗口（在代码清单 5-1 中创建）包含一个菜单栏，用户可以通过它从电脑中选择图像，以及几个用于显示图像和文本信息的 `QLabel` 小部件。

```
display_images.py
# 导入必要的模块
import sys, os, cv2
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QLabel, QFileDialog, QMessageBox, QHBoxLayout, QVBoxLayout, QAction)
from PyQt5.QtGui import QPixmap, QImage
from PyQt5.QtCore import Qt
style_sheet = """
QLabel#ImageLabel{
color: darkgrey;
border: 2px dashed darkgrey
}
QLabel{
qproperty-alignment: AlignCenter
}"""
class DisplayImage(QMainWindow):
def __init__(self):
super().__init__()
self.initializeUI()
def initializeUI(self):
"""初始化窗口并将其内容显示到屏幕上。"""
self.setMinimumSize(800, 500)
self.setWindowTitle('示例 5.1 - 显示图像')
self.setupWindow()
self.setupMenu()
self.show()
def setupWindow(self):
"""在主窗口中设置控件。"""
# 创建两个 QLabel，一个用于原始图像，一个用于显示 OpenCV 的示例
original_img_header = QLabel("原始图像")
self.original_label = QLabel()
self.original_label.setObjectName("ImageLabel")
opencv_img_header = QLabel("OpenCV 图像")
self.opencv_label = QLabel()
self.opencv_label.setObjectName("ImageLabel")
# 创建水平和垂直布局
original_v_box = QVBoxLayout()
original_v_box.addWidget(original_img_header)
original_v_box.addWidget(self.original_label, 1)
opencv_v_box = QVBoxLayout()
opencv_v_box.addWidget(opencv_img_header)
opencv_v_box.addWidget(self.opencv_label, 1)
main_h_box = QHBoxLayout()
main_h_box.addLayout(original_v_box, Qt.AlignCenter)
main_h_box.addLayout(opencv_v_box, Qt.AlignCenter)
# 创建容器控件并设置主窗口的控件
container = QWidget()
container.setLayout(main_h_box)
self.setCentralWidget(container)
def setupMenu(self):
"""简单的菜单栏，用于选择本地图像。"""
# 创建文件菜单的动作
open_act = QAction('打开...', self)
open_act.setShortcut('Ctrl+O')
open_act.triggered.connect(self.openImageFile)
# 创建菜单栏
menu_bar = self.menuBar()
menu_bar.setNativeMenuBar(False)
# 创建文件菜单并添加动作
file_menu = menu_bar.addMenu('文件')
file_menu.addAction(open_act)
def openImageFile(self):
"""打开一个图像文件，并在两个标签控件中显示其内容。"""
image_file, _ = QFileDialog.getOpenFileName(self, "打开图像", os.getenv('HOME'), "图像 (*.png *.jpeg *.jpg *.bmp)")
if image_file:
image = QImage() # 创建 QImage 实例
image.load(image_file)
# 使用 QImage 实例为 original_label 设置 pixmap
self.original_label.setPixmap(QPixmap.fromImage(image).scaled(
self.original_label.width(), self.original_label.height(), Qt.KeepAspectRatioByExpanding))
# 显示从 OpenCV Mat 对象转换为 Qt QImage 的图像
converted_image = self.convertCVToQImage(image_file)
self.opencv_label.setPixmap(QPixmap.fromImage(converted_image).scaled(
self.opencv_label.width(), self.opencv_label.height(), Qt.KeepAspectRatioByExpanding))
self.adjustSize() # 调整主窗口的大小以更好地适应其内容
else:
QMessageBox.information(self, "错误",
"未加载任何图像。", QMessageBox.Ok)
def convertCVToQImage(self, image_file):
"""演示如何加载 cv 图像并将其转换为 Qt QImage。显示 OpenCV 图像以供比较。返回转换后的 QImage。"""
cv_image = cv2.imread(image_file)
# 使用 imshow() 演示 cv_image 的外观
cv2.imshow('OpenCV 图像', cv_image)
cv2.waitKey(0) # 等待用户按下任意键
cv2.destroyAllWindows() # 关闭 cv 窗口
# 获取图像的形状：高度 * 宽度 * 通道数。BGR/RGB/HSV 图像有 3 个通道
height, width, channels = cv_image.shape # 格式：(行数, 列数, 通道数)
# 一行图像像素所需的字节数；取决于通道数
bytes_per_line = width * channels
# 使用 cv_image 的数据创建 QImage 实例
converted_Qt_image = QImage(cv_image, width, height, bytes_per_line, QImage.Format_RGB888)
return converted_Qt_image
if __name__ == '__main__':
app = QApplication(sys.argv)
app.setStyleSheet(style_sheet)
window = DisplayImage()
sys.exit(app.exec_())
```

清单 5-1 演示如何转换并显示从 OpenCV 加载到 `QLabel` 控件中的图像。

GUI 窗口如图 5-5 所示。

### 说明

首先，我们导入几个库，包括 `sys`、`os` 以及通过 `cv2` 导入的 OpenCV。从 `QtWidgets` 中，我们需要用于创建主窗口、控件、布局、对话框和菜单栏动作的类。`QPixmap` 和 `QImage` 将用于处理图像数据。

接下来，我们创建一个简单的 Qt 样式表，为使用 `ImageLabel` 标签的 `QLabel` 控件创建虚线边框。当应用程序首次启动时，标签控件将是空的，如图 5-6 所示，用户随后可以使用菜单栏选择要查看的图像。请注意，也可以将第 2 章中的拖放功能添加到此应用程序中，用于加载图像。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig6_HTML.jpg](img/499411_1_En_5_Fig6_HTML.jpg)

图 5-6 清单 5-1 的初始窗口。标签控件为空，并使用 Qt 样式表绘制轮廓

此 GUI 的设置非常简单。在 `setupWindow()` 中初始化主窗口的最小尺寸和标题后，我们创建了四个 `QLabel` 对象：两个用于在图像上方显示标题，两个用于显示图像，即 `original_label` 和 `opencv_label`。所有标签都通过结合使用 `QHBoxLayout` 和 `QVBoxLayout` 组织成嵌套布局。

此 GUI 还包括在 `setupMenu()` 中创建的菜单栏。图像文件通过 `open_act` 加载。当被选中时，`open_act` 会发出一个信号，调用 `openImageFile()` 槽函数，用于在窗口中加载和显示图像。

### 使用 PyQt 控件显示图像

PyQt 提供了几个不同的类来管理图像数据。在本章中，我们将重点介绍其中两个：`QPixmap` 和 `QImage`。`QPixmap` 是你在应用程序中用于显示二维图像的主要类。如果你只需要读取或写入图像而无需操作文件，那么可以创建一个 `QPixmap` 对象，并调用 `QLabel` 的 `setPixmap()` 函数来设置像素图并在屏幕上显示图像。但是，如果你需要修改图像数据，则需要将 `QPixmap` 转换为 `QImage`，执行操作，然后再转换回 `QPixmap` 来显示图像。以下来自清单 5-1 的代码演示了这一点：

```python
image = QImage() # 创建 QImage 实例
image.load(image_file) # 加载图像文件
# 使用 QImage 实例为标签设置像素图；使用 fromImage() 将 QImage 转换为 QPixmap
label.setPixmap(QPixmap.fromImage(image))
```

在 `openImageFile()` 中，我们看到了如何使用 `QFileDialog` 从使用过滤器 `"Images (*.png *.jpeg *.jpg *.bmp)"` 设置的四种图像格式中选择一个本地文件。如果用户选择了一张图像，我们使用 `QImage` 加载文件，将其转换为 `QPixmap`，并在左侧的 `original_label` 中设置像素图，如图 5-6 所示。图像还会使用 `scaled()` 函数和 `Qt.KeepAspectRatioByExpanding` 进行缩放，以适应标签控件，同时保持原始图像文件的宽高比。

右侧显示的图像也以类似方式创建。不过，该图像是使用 OpenCV 的 `imshow()` 函数加载的。在 OpenCV 中读取和显示图像的一般过程如清单 5-2 所示。

```python
cv_image = cv2.imread(image_file) # 加载文件
cv2.imshow('OpenCV Image', cv_image)
cv2.waitKey(0) # 等待用户按下任意键
cv2.destroyAllWindows() # 关闭 cv2 窗口
```

清单 5-2 演示如何使用 OpenCV 显示图像。

为了进行比较，`convertCVToQImage()` 函数中也包含了此过程。`imshow()` 的输出如图 5-7 所示。OpenCV 窗口出现后，按任意键即可关闭它。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig7_HTML.jpg](img/499411_1_En_5_Fig7_HTML.jpg)

图 5-7 使用 OpenCV 显示的图像。窗口中显示的图像来自 [`pixabay.com`](https://pixabay.com)

为了将 OpenCV 的 `Mat` 对象转换为 `QImage` 实例，我们需要图像的 `height`（高度）、`width`（宽度）和 `channels`（通道数）。这些值会连同 `bytes_per_line`（每行字节数）一起传递给 `QImage` 实例。返回 `converted_Qt_Image`，将其转换为 `QPixmap`，最后在 GUI 窗口中显示。

你会注意到，图 5-6 中 OpenCV 图像里的狐狸是蓝色的，但在图 5-7 中动物的颜色是正常的。这是因为 OpenCV 表示图像数据的方式。像素值使用 BGR 颜色空间存储，而不是更常用的 RGB。要使用除 OpenCV 之外的库显示 `Mat` 对象，你需要更改颜色空间。可以通过以下两种方式之一来处理颜色转换。

*   使用 `imread()` 加载图像后，对 `Mat` 对象使用 `cv2.cvtColor(image, cv2.COLOR_BGR2RGB)` 将图像像素值转换为 RGB 或其他颜色空间。

*   创建 `QImage` 对象时，传递 `QImage.Format_BGR888` 作为参数，将颜色从 BGR 反转为 RGB。

在接下来的项目中，我们将运用在示例 5.1 中学到的知识，看看如何创建一个用于图像处理的界面。

## 项目 5.1：图像处理 GUI

正如我们在第 3 章中讨论的那样，清理和组织数据的过程是数据可视化的必要步骤，即使处理图像和视频时也是如此。在计算机视觉系统中，清理图像有助于去除噪声或失真，或者更好地从图像数据中提取有用信息。图像处理的过程通常包括导入图像、分析并应用操作，以及输出处理后的图像或分析结果。

一些常见的图像处理技术包括：

*   几何变换，例如旋转、缩放、平移和剪切

*   用于像素和颜色变换的点算子

*   使用特征检测查找边缘、角点、线条和其他形状

*   用于平滑或锐化边缘以及去除噪声的图像滤波

*   用于改善图像质量的直方图均衡化

对于分辨率更高和图像数据集更大的图像，图像处理的成本可能会更高。

对于本项目，我们将创建一个 GUI，如图 5-8 所示，该 GUI 显示使用 OpenCV 加载的图像，执行一些基本的图像处理技术，然后将图像输出到 GUI 窗口中的 `QLabel` 控件上进行查看。

![../images/499411_1_En_5_Chapter/499411_1_En_5_Fig8_HTML.jpg](img/499411_1_En_5_Fig8_HTML.jpg)

图 5-8 原始图像（左）。应用了亮度、对比度和平滑技术后的修改图像（右）。窗口中显示的图像来自 [`pixabay.com`](https://pixabay.com)

## 图像处理 GUI 解决方案

这个 GUI 创建于清单 5-3 中，它建立在示例 5.1 中学到的概念之上。应用程序打开后，用户仍然可以使用菜单栏选择要在窗口中查看的图像。此外，还提供了保存修改后图像的功能。

图 5-8 中窗口右侧的侧面板利用了 OpenCV 中包含的众多图像处理函数中的一部分。用户可以使用两个旋转框来选择改变对比度和亮度的值；两个复选框用于应用平滑滤波器或边缘检测算法。可以使用“应用处理”按钮一次应用一个或多个操作。最后，侧面板底部包含一个按钮，用于重置图像设置。

```python
# image_processing.py
```