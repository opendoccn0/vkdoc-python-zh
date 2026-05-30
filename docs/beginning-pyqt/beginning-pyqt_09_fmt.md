# 9. PyQt 中的图形和动画

在前面几章中介绍了构建 GUI 的基础知识后，第 9 章最终允许您通过 PyQt5 中的绘制和动画来探索您的创造力和艺术天赋。

PyQt 中的图形主要使用 `QPainter` API 完成。PyQt 的绘图系统处理文本、图像和矢量图形的绘制，可以在多种表面上进行，包括 `QImage`、`QWidget` 和 `QPrinter`。使用 `QPainter`，您可以增强现有小部件的外观或创建自己的小部件。

PyQt 绘图系统的主要组件是 `QPainter`、`QPaintDevice` 和 `QPaintEngine` 类。`QPainter` 执行绘图操作；`QPaintDevice` 是二维空间的抽象，充当 `QPainter` 可以在其上绘制的表面；`QPaintEngine` 是 `QPainter` 和 `QPaintDevice` 类用于绘图的内部接口。

在本章中，我们将探讨 2D 图形，涵盖绘制简单线条和形状、设计自己的绘图应用程序以及动画等主题。如果您对创建与 3D 视觉交互的 GUI 感兴趣，Qt 也支持 OpenGL，这是一种可以渲染 2D 和 3D 图形的软件。

本章引入的新概念包括：

*   `QPainter` 及其他用于绘制的 PyQt 类的介绍
*   使用 `QToolTip` 创建工具提示
*   使用 `QPropertyAnimation` 和 `pyqtProperty` 动画对象
*   如何设置图形视图和图形场景以与 GUI 窗口中的项目交互
*   一个用于在有限范围内选择值的新的小部件 `QSlider`
*   使用事件处理器处理鼠标事件
*   PyQt 的四个图像处理类
*   使用 PyQt 创建自己的自定义小部件

## QPainter 类的介绍

每当您需要在 PyQt 中绘制某些内容时，您很可能会需要与 `QPainter` 类一起工作。`QPainter` 提供了绘制简单点、线条、复杂形状、文本和位图的函数。我们在前面的章节中已经看到了在需要显示图像的应用程序中使用的位图。`QPainter` 还允许您自定义其各种设置，例如渲染质量或更改画家的坐标系。绘图可以在**绘图设备**上进行，这些是使用 `QPainter` 可以绘制其上的由不同 PyQt 类创建的二维对象。

绘图依赖于坐标系来指定点和形状的位置，通常在窗口的绘制事件中处理。绘图设备的默认坐标系以左上角为原点，从 (0, 0) 开始。x 值向右增加，y 值向下增加。每个 (x, y) 坐标定义了单个像素的位置。

以下示例说明了几个绘图函数，展示了如何使用 `QPen` 和 `QBrush` 类，以及如何设置 `paintEvent()` 函数以在窗口上绘制。

# paint_basics.py

## 导入必要的模块

```python
import sys
from PyQt5.QtWidgets import QApplication, QWidget
from PyQt5.QtGui import (QPainter, QPainterPath, QColor, QBrush, QPen, QFont, QPolygon, QLinearGradient)
from PyQt5.QtCore import Qt, QPoint, QRect
```

## 类定义

```python
class Drawing(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()
```

## 初始化方法

```python
    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上。
        """
        self.setFixedSize(600, 600)
        self.setWindowTitle('QPainter 基础')
        # 创建一些笔颜色
        self.black = '#000000'
        self.blue = '#2041F1'
        self.green = '#12A708'
        self.purple = '#6512F0'
        self.red = '#E00C0C'
        self.orange = '#FF930A'
        self.show()
```

## 绘制事件处理

```python
    def paintEvent(self, event):
        """
        创建 QPainter 对象并处理绘制事件。
        """
        painter = QPainter()
        painter.begin(self)
        # 使用抗锯齿来平滑曲线边缘
        painter.setRenderHint(QPainter.Antialiasing)
        self.drawPoints(painter)
        self.drawDiffLines(painter)
        self.drawText(painter)
        self.drawRectangles(painter)
        self.drawPolygons(painter)
        self.drawRoundedRects(painter)
        self.drawCurves(painter)
        self.drawCircles(painter)
        self.drawGradients(painter)
        painter.end()
```

## 绘制点

```python
    def drawPoints(self, painter):
        """
        使用 QPainter 绘制点的示例。
        """
        pen = QPen(QColor(self.black))
        for i in range(1, 9):
            pen.setWidth(i * 2)
            painter.setPen(pen)
            painter.drawPoint(i * 20, i * 20)
```

## 绘制不同样式的线

```python
    def drawDiffLines(self, painter):
        """
        使用 QPainter 绘制线的示例。
        """
        pen = QPen(QColor(self.black), 2)
        painter.setPen(pen)
        painter.drawLine(230, 20, 230, 180)
        pen.setStyle(Qt.DashLine)
        painter.setPen(pen)
        painter.drawLine(260, 20, 260, 180)
        pen.setStyle(Qt.DotLine)
        painter.setPen(pen)
        painter.drawLine(290, 20, 290, 180)
        pen.setStyle(Qt.DashDotLine)
        painter.setPen(pen)
        painter.drawLine(320, 20, 320, 180)
        # 改变笔的颜色和粗细
        blue_pen = QPen(QColor(self.blue), 4)
        painter.setPen(blue_pen)
        painter.drawLine(350, 20, 350, 180)
        blue_pen.setStyle(Qt.DashDotDotLine)
        painter.setPen(blue_pen)
        painter.drawLine(380, 20, 380, 180)
```

## 绘制文本

```python
    def drawText(self, painter):
        """
        使用 QPainter 绘制文本的示例。
        """
        text = "Don't look behind you."
        pen = QPen(QColor(self.red))
        painter.setFont(QFont("Helvetica", 15))
        painter.setPen(pen)
        painter.drawText(420, 110, text)
```

## 绘制矩形

```python
    def drawRectangles(self, painter):
        """
        使用 QPainter 绘制矩形的示例。
        """
        pen = QPen(QColor(self.black))
        brush = QBrush(QColor(self.black))
        painter.setPen(pen)
        painter.drawRect(20, 220, 80, 80)
        painter.setPen(pen)
        painter.setBrush(brush)
        painter.drawRect(120, 220, 80, 80)
        red_pen = QPen(QColor(self.red), 5)
        green_brush = QBrush(QColor(self.green))
        painter.setPen(red_pen)
        painter.setBrush(green_brush)
        painter.drawRect(20, 320, 80, 80)
        # 展示如何改变 alpha 通道以包含透明度
        blue_pen = QPen(QColor(32, 85, 230, 100), 5)
        blue_pen.setStyle(Qt.DashLine)
        painter.setPen(blue_pen)
        painter.setBrush(green_brush)
        painter.drawRect(120, 320, 80, 80)
```

## 绘制多边形

```python
    def drawPolygons(self, painter):
        """
        使用 QPainter 绘制多边形的示例。
        """
        pen = QPen(QColor(self.blue), 2)
        brush = QBrush(QColor(self.orange))
        points = QPolygon([QPoint(240, 240), QPoint(380, 250),
                            QPoint(230, 380), QPoint(370, 360)])
        painter.setPen(pen)
        painter.setBrush(brush)
        painter.drawPolygon(points)
```

## 绘制圆角矩形

```python
    def drawRoundedRects(self, painter):
        """
        使用 QPainter 绘制圆角矩形的示例。
        """
        pen = QPen(QColor(self.black))
        brush = QBrush(QColor(self.black))
        rect_1 = QRect(420, 340, 40, 60)
        rect_2 = QRect(480, 300, 50, 40)
        rect_3 = QRect(540, 240, 40, 60)
        painter.setPen(pen)
        brush.setStyle(Qt.Dense1Pattern)
        painter.setBrush(brush)
        painter.drawRoundedRect(rect_1, 8, 8)
        brush.setStyle(Qt.Dense5Pattern)
        painter.setBrush(brush)
        painter.drawRoundedRect(rect_2, 5, 20)
        brush.setStyle(Qt.BDiagPattern)
        painter.setBrush(brush)
        painter.drawRoundedRect(rect_3, 15, 15)
```

## 绘制曲线

```python
    def drawCurves(self, painter):
        """
        使用 QPainterPath 绘制曲线的示例。
        """
        pen = QPen(Qt.black, 3)
        brush = QBrush(Qt.white)
        path = QPainterPath()
        path.moveTo(30, 420)
        path.cubicTo(30, 420, 65, 500, 30, 560)
        path.lineTo(163, 540)
        path.cubicTo(125, 360, 110, 440, 30, 420)
        path.closeSubpath()
        painter.setPen(pen)
        painter.setBrush(brush)
        painter.drawPath(path)
```

## 绘制椭圆

```python
    def drawCircles(self, painter):
        """
        使用 QPainter 绘制椭圆的示例。
        """
        height, width = self.height(), self.width()
        center_x, center_y = (width / 2), height - 100
        radius_x, radius_y = 60, 60
        pen = QPen(Qt.black, 2, Qt.SolidLine)
        brush = QBrush(Qt.darkMagenta, Qt.Dense5Pattern)
        painter.setPen(pen)
        painter.setBrush(brush)
        painter.drawEllipse(QPoint(center_x, center_y), radius_x, radius_y)
```

## 绘制渐变

```python
    def drawGradients(self, painter):
        """
        使用渐变填充形状的示例。
        """
        pen = QPen(QColor(self.black), 2)
        gradient = QLinearGradient(450, 480, 520, 550)
        gradient.setColorAt(0.0, Qt.blue)
        gradient.setColorAt(0.5, Qt.yellow)
        gradient.setColorAt(1.0, Qt.cyan)
        painter.setPen(pen)
        painter.setBrush(QBrush(gradient))
        painter.drawRect(420, 420, 160, 160)
```

## 主程序入口

```python
if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = Drawing()
    sys.exit(app.exec_())
```

此代码提供了使用 `QPainter` 类进行绘制的示例。

不同 `QPainter` 绘图函数的结果可以在图 9-1 中看到。

![../images/490796_1_En_9_Chapter/490796_1_En_9_Fig1_HTML.jpg](img/490796_1_En_9_Fig1_HTML.jpg)

图 9-1

窗口展示了 `QPainter` 类的一些不同功能。从左上角开始，第一行展示了点、线和文本；第二行展示了形状和图案，包括矩形、多边形和圆角矩形；最后一行展示了绘制曲线、圆和渐变填充。

### 说明

此程序引入了许多新的类，其中大多数来自 `QtGui` 模块。`QtGui` 提供了我们进行 2D 图形、图像和字体所需的工具。从 `QtCore` 模块导入的 `QPoint` 和 `QRect` 类用于定义在窗口平面中由坐标值指定的点和矩形。

`Drawing` 类继承自 `QWidget`，所有绘制都将在小部件的表面上进行。

#### `paintEvent()` 方法

对于一般用途，绘制是在 `paintEvent()` 函数中处理的。让我们看看以下代码如何设置 `QPainter` 以绘制简单的线条：

```python
def paintEvent(self, event):
    painter = QPainter() # 构造画家
    painter.begin(self)
    painter.drawLine(260, 20, 260, 180)
    painter.end()
```

绘制发生在 `self` 引用的绘制设备上的 `begin()` 和 `end()` 方法之间。绘制在两个方法之间处理。使用 `begin()` 和 `end()` 不是必需的。您可以构造一个接受绘制设备作为参数的画家。但是，`begin()` 和 `end()` 可以用来捕获画家失败时可能发生的任何错误。

在绘制事件期间也可以调用其他方法。由于一次只能允许一个画家，在前面的示例中，我们调用了不同的方法，它们都接受画家对象作为参数。

```python
self.drawPoints(painter)
self.drawLines(painter)
```

我们可以更改 `QPainter` 的一个设置是使用渲染提示来更改渲染质量。`QPainter.Antialiasing` 创建看起来更平滑的曲线边缘。

```python
painter.setRenderHint(QPainter.Antialiasing)
```

#### `QColor`、`QPen` 和 `QBrush` 类

可以修改的一些设置包括用于绘制线条和形状的颜色、宽度和样式。`QColor` 类提供了访问不同的颜色方案，例如 RGB、HSV 和 CMYK 值。颜色可以通过使用 RGB 十六进制字符串、`'#112233'`；预定义的颜色名称、`Qt.blue` 或 `Qt.darkBlue`；或 RGB 值、`(233, 12, 43)` 来指定。`QColor` 还包括一个用于提供颜色透明度的 alpha 通道，其中 0 是完全透明的，255 是完全不透明的。列表 9-1 展示了这三种类型。

`QPen` 用于绘制线条和形状的轮廓。以下代码创建了一个黑色笔，宽度为 2 像素，用于绘制虚线。默认样式是 `Qt.SolidLine`。

```python
pen = QPen(QColor('#000000'), 2, Qt.DashLine)
painter.setPen(pen)
```

`QBrush` 定义了如何绘制，即填充形状。画笔可以具有颜色、图案、渐变或纹理。以下代码创建了一个具有 `Dense5Pattern` 样式的品红色画笔。默认样式是 `Qt.SolidPattern`。

```python
brush = QBrush(Qt.darkMagenta, Qt.Dense5Pattern)
painter.setBrush(brush)
```

如果您希望使用不同的笔和画笔创建多行或形状，请确保每次它们需要更改时都调用 `setPen()` 和/或 `setBrush()`。否则，`QPainter` 将继续使用前一次调用中的笔和画笔设置。

> **注意**
> 调用 `QPainter.begin()` 将将所有画家设置重置为默认值。

#### 绘制点和线条

`drawPoint()` 方法可用于绘制单个像素。通过更改笔的宽度，可以绘制更宽的点。x 和 y 值可以是显式定义的，也可以使用 `QPoint` 指定。图 9-2 展示了点的示例。

```python
pen.setWidth(3)
painter.setPen(pen)
painter.drawPoint(10, 15)
```

> **注意**
> 使用整数值指定 `drawPoint()` 和其他方法。一些绘图方法还允许您使用浮点值。而不是导入 `QPoint` 和 `QRect` 类，您应该使用 `QPointF` 和 `QRectF`。

对于绘制线条，有 `drawLine()` 或 `drawLines()` 方法。图 9-2 中显示的每条线都显示不同的样式、宽度或颜色。通过指定一组点，起始 `x1` 和 `y1` 值以及结束 `x2` 和 `y2` 值来创建线条。

![../images/490796_1_En_9_Chapter/490796_1_En_9_Fig2_HTML.jpg](img/490796_1_En_9_Fig2_HTML.jpg)

图 9-2

使用 `QPainter` 绘制的点和线条的示例

```python
pen.setStyle(Qt.DashLine) # 指定样式
painter.setPen(pen) # 设置笔
painter.drawLine(260, 20, 260, 180) # x1, y1, x2, y2
```

#### 绘制文本

`drawText()` 方法用于在绘图设备上绘制文本。图 9-3 中可以看到绘制文本的示例。我们可以使用 `setFont()` 应用不同的字体设置。

```python
painter.setFont(QFont("Helvetica", 15))
painter.setPen(pen)
painter.drawText(420, 110, text)
```

文本通过首先指定绘图设备上的左上角坐标（将文本视为放置在矩形内部）来绘制。这是绘制文本的最简单方法。对于多行或换行文本，请使用 `QRect` 矩形来包含文本。

![../images/490796_1_En_9_Chapter/490796_1_En_9_Fig3_HTML.jpg](img/490796_1_En_9_Fig3_HTML.jpg)

图 9-3

使用 `QPainter` 绘制文本的简单示例

#### 绘制二维形状

使用 `drawRect()` 方法可以通过几种不同的方式绘制四边形。对于此示例，我们将指定形状的左上角坐标，然后是宽度和高度。

```python
painter.drawRect(120, 220, 80, 80)
```

对于图 9-4 顶部左角的每个正方形，我们首先设置笔和画笔值，然后调用 `drawRect()` 来绘制形状。第一个形状具有没有画笔的黑笔；第二个调用 `setBrush()` 来填充正方形。下一个形状使用红色笔和绿色画笔。最后，最后一个正方形显示了如何将笔对象颜色的透明度设置为 `100`。

```python
blue_pen = QPen(QColor(32, 85, 230, 100), 5)
```

要绘制不规则多边形，可以使用 `QPolygon` 类，通过指定每个角落的点坐标。在 `QPolygon` 对象中创建点的顺序是它们绘制的顺序。然后使用 `drawPolygon()` 绘制多边形对象。多边形可以在图 9-4 顶部行中间看到。

```python
painter.drawPolygon(points)
```

`QPainter` 还可以绘制具有圆角的矩形。绘制它们的过程与绘制普通矩形类似，但我们需要指定角落的 x 和 y 半径值。图 9-4 顶部右角可以看到示例。以下代码片段显示了如何通过首先创建 `QRect` 矩形然后指定样式来创建圆角矩形：

```python
rect_1 = QRect(420, 340, 40, 60) # x, y, width, height
brush.setStyle(Qt.Dense1Pattern)
painter.setBrush(brush)
painter.drawRoundedRect(rect_1, 8, 8) # rect, x_rad, y_rad
```

对于绘制抽象形状，我们需要使用 `QPainterPath`。由不同组件（如线条、矩形或曲线）组成的对象称为**画家路径**。图 9-4 底部左角可以看到画家路径的示例。

![../images/490796_1_En_9_Chapter/490796_1_En_9_Fig4_HTML.jpg](img/490796_1_En_9_Fig4_HTML.jpg)

图 9-4

使用 `QPainter` 绘制的不同形状

在先前程序的`drawCurves()`方法的`drawCurves()`中，我们首先创建了一个黑色`pen`、一个白色`brush`和一个`QPainterPath`实例。`moveTo()`方法移动到窗口中的位置而不绘制任何其他组件。我们将从这个位置开始绘制，`(30, 420)`。

```
path.cubicTo(30, 420, 65, 500, 30, 560)
path.lineTo(163, 540)
path.cubicTo(125, 360, 110, 440, 30, 420)
```

`cubicTo()`方法可以用来绘制从移动到的起始位置到结束位置`(30, 560)`的参数曲线，也称为贝塞尔曲线。`cubicTo()`中的前两个点`(30, 420)`和`(65, 500)`用于影响线条在起始点和结束点之间曲线的方式。`path`的下一个组件是使用`lineTo()`绘制的线条和另一个曲线。使用`closeSubpath()`关闭抽象形状，并使用`drawPath()`绘制路径。

我们将要查看的最后一种形状是椭圆，它使用`drawEllipse()`绘制。对于椭圆，我们需要四个值，中心的位置和x和y方向的两个半径值。如果半径值相等，我们可以绘制一个圆，如图9-4底部右角所示。以下代码显示了如何使用`QPoint`作为中心坐标来绘制椭圆，但形状也可以通过定义`QRect`来绘制。

```
painter.drawEllipse(QPoint(center_x, center_y), radius_x, radius_y)
```

#### 绘制渐变

渐变可以与`QBrush`一起使用来填充形状的内部。PyQt中有三种不同的渐变样式：线性、径向和圆锥形。在这个例子中，我们将使用`QLinearGradient`类在两个起点和终点之间插值颜色。结果可以在图9-5中看到。

`QLinearGradient`构造函数接受作为参数的渐变发生的画笔设备区域，由`x1`、`y1`、`x2`、`y2`坐标指定。

```
gradient = QLinearGradient(450, 480, 520, 550)
```

我们可以使用`setStopPoint()`创建起点和终点来开始和停止绘制颜色。此方法定义了一个颜色结束和另一个颜色开始的位置。

![../images/490796_1_En_9_Chapter/490796_1_En_9_Fig5_HTML.jpg](img/490796_1_En_9_Fig5_HTML.jpg)

图9-5

将渐变应用于正方形

## 项目9.1 - 绘图界面

现在有许多数字艺术应用程序，其中充满了用于绘制、绘画、编辑以及在计算机上创建自己的艺术作品的工具。使用`QPainter`，您可以手动逐个编码每条线和形状。然而，与其通过这个过程痛苦地创建数字艺术作品，绘图界面项目为创建您的绘图应用程序奠定了基础，这可以为更平滑的绘图过程铺平道路。界面可以在图9-6中看到。

对于这个第一个项目，我们将结合您在前几章中学到的许多概念，包括菜单栏、工具栏、状态栏、对话框、创建图标和重新实现事件处理器，并将它们与`QPainter`类结合起来。除此之外，我们还将加入一些新想法，重点关注如何创建工具提示和跟踪鼠标的位置。

![../images/490796_1_En_9_Chapter/490796_1_En_9_Fig6_HTML.jpg](img/490796_1_En_9_Fig6_HTML.jpg)

图9-6

绘图界面，窗口左侧有工具栏，状态栏显示鼠标的当前坐标

## 绘图界面解决方案

对于列表9-2中的绘图界面，用户可以使用铅笔或标记工具绘制，使用橡皮擦擦除，并使用`QColorDialog`选择颜色。菜单中的项目允许用户清除当前画布、保存他们的绘画、退出，以及打开或关闭抗锯齿。

# painter.py

## 导入必要的模块

```python
import os, sys
from PyQt5.QtWidgets import (QApplication, QMainWindow, QAction, QLabel, QToolBar, QStatusBar, QToolTip, QColorDialog, QFileDialog)
from PyQt5.QtGui import (QPainter, QPixmap, QPen, QColor, QIcon, QFont)
from PyQt5.QtCore import Qt, QSize, QPoint, QRect
```

## 创建要绘制的部件

```python
class Canvas(QLabel):
    def __init__(self, parent):
        super().__init__(parent)
        width, height = 900, 600
        self.parent = parent
        self.parent.setFixedSize(width, height)
        # 创建作为画布的 pixmap 对象
        pixmap = QPixmap(width, height)  # width, height
        pixmap.fill(Qt.white)
        self.setPixmap(pixmap)
        # 跟踪鼠标以获取鼠标坐标
        self.mouse_track_label = QLabel()
        self.setMouseTracking(True)
        # 初始化变量
        self.antialiasing_status = False
        self.eraser_selected = False
        self.last_mouse_pos = QPoint()
        self.drawing = False
        self.pen_color = Qt.black
        self.pen_width = 2

    def selectDrawingTool(self, tool):
        """
        确定工具栏中选中的工具。
        """
        if tool == "pencil":
            self.eraser_selected = False
            self.pen_width = 2
        elif tool == "marker":
            self.eraser_selected = False
            self.pen_width = 8
        elif tool == "eraser":
            self.eraser_selected = True
        elif tool == "color":
            self.eraser_selected = False
            color = QColorDialog.getColor()
            if color.isValid():
                self.pen_color = color

    def mouseMoveEvent(self, event):
        """
        处理鼠标移动。
        跟踪窗口中鼠标的坐标并在状态栏中显示。
        """
        mouse_pos = event.pos()
        if (event.buttons() and Qt.LeftButton) and self.drawing:
            self.mouse_pos = event.pos()
            self.drawOnCanvas(mouse_pos)
            self.mouse_track_label.setVisible(True)
            sb_text = "鼠标坐标: ({}, {})".format(mouse_pos.x(), mouse_pos.y())
            self.mouse_track_label.setText(sb_text)
            self.parent.status_bar.addWidget(self.mouse_track_label)

    def drawOnCanvas(self, points):
        """
        在画布上执行绘制。
        """
        painter = QPainter(self.pixmap())
        if self.antialiasing_status:
            painter.setRenderHint(QPainter.Antialiasing)
        if self.eraser_selected == False:
            pen = QPen(QColor(self.pen_color), self.pen_width)
            painter.setPen(pen)
            painter.drawLine(self.last_mouse_pos, points)
        # 更新鼠标的位置以供下一次移动
        self.last_mouse_pos = points
        elif self.eraser_selected == True:
            # 使用橡皮擦
            eraser = QRect(points.x(), points.y(), 12, 12)
            painter.eraseRect(eraser)
            painter.end()
        self.update()

    def newCanvas(self):
        """
        清除当前画布。
        """
        self.pixmap().fill(Qt.white)
        self.update()

    def saveFile(self):
        """
        保存当前 pixmap 区域的 .png 图像文件。
        """
        file_format = "png"
        default_name = os.path.curdir + "/untitled." + file_format
        file_name, _ = QFileDialog.getSaveFileName(self, "另存为",
                                                 default_name, "PNG 格式 (*.png)")
        if file_name:
            self.pixmap().save(file_name, file_format)

    def mousePressEvent(self, event):
        """
        处理鼠标按下。
        """
        if event.button() == Qt.LeftButton:
            self.last_mouse_pos = event.pos()
            self.drawing = True

    def mouseReleaseEvent(self, event):
        """
        处理鼠标释放。
        检查是否不再使用橡皮擦。
        """
        if event.button() == Qt.LeftButton:
            self.drawing = False
        elif self.eraser_selected == True:
            self.eraser_selected = False

    def paintEvent(self, event):
        """
        创建 QPainter 对象。
        这是为了防止在用户更改窗口时绘画丢失。
        """
        painter = QPainter(self)
        target_rect = QRect()
        target_rect = event.rect()
        painter.drawPixmap(target_rect, self.pixmap(), target_rect)
```

## 创建主窗口

```python
class PainterWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上。
        """
        #self.setMinimumSize(700, 600)
        self.setWindowTitle('9.1 – Painter GUI')
        QToolTip.setFont(QFont('Helvetica', 12))
        self.createCanvas()
        self.createMenu()
        self.createToolbar()
        self.show()

    def createCanvas(self):
        """
        创建继承自 QLabel 的画布对象。
        """
        self.canvas = Canvas(self)
        # 将主窗口的中心部件设置为画布
        self.setCentralWidget(self.canvas)

    def createMenu(self):
        """
        设置菜单栏和状态栏。
        """
        # 创建文件菜单操作
        new_act = QAction('新建画布', self)
        new_act.setShortcut('Ctrl+N')
        new_act.triggered.connect(self.canvas.newCanvas)
        save_file_act = QAction('保存文件', self)
        save_file_act.setShortcut('Ctrl+S')
        save_file_act.triggered.connect(self.canvas.saveFile)
        quit_act = QAction("退出", self)
        quit_act.setShortcut('Ctrl+Q')
        quit_act.triggered.connect(self.close)
        # 创建工具菜单操作
        anti_al_act = QAction('抗锯齿', self, checkable=True)
        anti_al_act.triggered.connect(self.turnAntialiasingOn)
        # 创建菜单栏
        menu_bar = self.menuBar()
        menu_bar.setNativeMenuBar(False)
        # 创建文件菜单并添加操作
        file_menu = menu_bar.addMenu('文件')
        file_menu.addAction(new_act)
        file_menu.addAction(save_file_act)
        file_menu.addSeparator()
        file_menu.addAction(quit_act)
        # 创建工具菜单并添加操作
        file_menu = menu_bar.addMenu('工具')
        file_menu.addAction(anti_al_act)
        self.status_bar = QStatusBar()
        self.setStatusBar(self.status_bar)

    def createToolbar(self):
        """
        创建包含绘画工具的工具栏。
        """
        tool_bar = QToolBar("绘画工具栏")
        tool_bar.setIconSize(QSize(24, 24))
        # 将工具栏的朝向设置为左侧
        self.addToolBar(Qt.LeftToolBarArea, tool_bar)
        tool_bar.setMovable(False)
        # 创建操作和工具提示并将它们添加到工具栏
        pencil_act = QAction(QIcon("icons/pencil.png"), '铅笔', tool_bar)
        pencil_act.setToolTip('这是铅笔。')
        pencil_act.triggered.connect(lambda: self.canvas.selectDrawingTool("pencil"))
        marker_act = QAction(QIcon("icons/marker.png"), '记号笔', tool_bar)
        marker_act.setToolTip('这是记号笔。')
        marker_act.triggered.connect(lambda: self.canvas.selectDrawingTool("marker"))
        eraser_act = QAction(QIcon("icons/eraser.png"), "橡皮擦", tool_bar)
        eraser_act.setToolTip('使用橡皮擦使其全部消失。')
        eraser_act.triggered.connect(lambda: self.canvas.selectDrawingTool("eraser"))
        color_act = QAction(QIcon("icons/colors.png"), "颜色", tool_bar)
        color_act.setToolTip('从颜色对话框中选择颜色。')
        color_act.triggered.connect(lambda: self.canvas.selectDrawingTool("color"))
        tool_bar.addAction(pencil_act)
        tool_bar.addAction(marker_act)
        tool_bar.addAction(eraser_act)
        tool_bar.addAction(color_act)

    def turnAntialiasingOn(self, state):
        """
        打开或关闭抗锯齿。
        """
        if state:
            self.canvas.antialiasing_status = True
        else:
            self.canvas.antialiasing_status = False

    def leaveEvent(self, event):
        """
        当鼠标离开屏幕空间时被调用的 QEvent 类。如果鼠标离开窗口，则隐藏状态栏中的鼠标坐标。
        """
        self.canvas.mouse_track_label.setVisible(False)
```

## 主程序入口

```python
if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setAttribute(Qt.AA_DontShowIconsInMenus, True)
    window = PainterWindow()
    sys.exit(app.exec_())
```

Listing 9-2 创建画家 GUI 的代码

The final GUI can be seen in Figure 9-6.

### 解释

画家 GUI 允许用户在画布区域绘制图像。与之前示例中在主部件上绘制绘画不同，在这个示例中，我们将看到如何从 `QLabel` 继承并重新实现其绘画和鼠标事件处理程序。此应用程序中一些事件处理程序的实现借鉴了 Qt 文档网站。^(²)

程序包含两个类——用于绘制的 `Canvas` 类和用于创建菜单和工具栏的 `PainterWindow` 类。

#### 创建 Canvas 类

通过继承 `QLabel` 并重新实现其 `paintEvent()` 方法，是管理在标签对象上绘制的一种更简单的方式。然后我们创建一个 `pixmap` 并将其传递给 `setPixmap()`。由于 `QPixmap` 可以用作 `QPaintDevice`，使用 pixmap 使得处理像素的绘制和显示变得更加简单。此外，使用 `QPixmap` 意味着我们可以使用 `fill()` 设置初始背景颜色。

接下来，我们需要初始化一些变量和对象。

*   `mouse_track_label` – 用于显示鼠标当前位置的标签

*   `eraser_selected` – 如果选择了橡皮擦，则为 `True`

*   `antialiasing_status` – 如果用户已勾选使用抗锯齿的菜单项，则为 `True`

*   `last_mouse_pos` – 当按下鼠标左键或鼠标移动时，跟踪鼠标的最后一个位置

*   `drawing` – 如果按下鼠标左键，表示用户可能正在绘制，则为 `True`

*   `pen_color`, `pen_width` – 保存笔和画刷初始值的变量

由于用户将在 GUI 窗口中使用鼠标绘制，我们需要处理鼠标按钮按下或释放以及鼠标移动的事件。我们可以使用 `setMouseTracking()` 来跟踪鼠标光标并在 `mouseMoveEvent()` 中返回其坐标。这些坐标在状态栏中显示。

如果用户在光标位于窗口内时按下鼠标左键，我们将 `drawing` 设置为 `True` 并将当前鼠标值存储在 `last_mouse_pos` 中。然后在 `moveMouseEvent()` 中调用 `drawOnCanvas()`。

用户在工具栏中有四个选择，包括铅笔、记号笔、橡皮擦和颜色选择器。如果用户从工具栏中选择一个工具，将触发 `selectDrawingTool()` 槽，更新当前工具和画家设置。

实际的绘制在 `drawOnCanvas()` 中处理。创建了一个 `QPainter` 实例，用于在 `pixmap` 上绘制。我们还检查 `eraser_selected` 是否为 `True` 或 `False` 以测试我们是否可以绘制或擦除。`paintEvent()` 的重新实现为画布区域创建了一个画家，并使用 `drawPixmap()` 绘制 pixmap。通过在 `drawOnCanvas()` 方法中首先在 `QPixmap` 上绘制，然后在 `paintEvent()` 中将 `QPixmap` 复制到屏幕上，我们可以确保如果窗口最小化，我们的绘制不会丢失。

`Canvas` 类还包括清除和保存 pixmap 的方法。

#### 创建 PainterWindow 类

`PainterWindow` 类创建主菜单、工具栏中每个按钮的工具提示以及 `Canvas` 类的实例。

文件菜单包含清除画布、保存图像和退出应用程序的操作。工具菜单包含一个可勾选的菜单项，用于打开或关闭抗锯齿。

工具栏创建绘图工具的操作和图标。如果单击按钮，它将触发 `Canvas` 类的 `selectDrawingTool()` 槽。

重新实现的 `leaveEvent()` 处理鼠标光标移出主窗口的情况，并将 `mouse_track_label` 的可见性设置为 `False`。

#### 处理鼠标移动事件

此项目在状态栏中显示鼠标的当前 x 和 y 坐标。您可能不需要此类功能，以下代码显示了开启鼠标跟踪并设置 `mouseMoveEvent()` 返回 x 和 y 值的基本方法：

```python
# 开启鼠标跟踪
self.setMouseTracking(True)
def mouseMoveEvent(self, event):
    mouse_pos = event.pos()
    pos_text = "鼠标坐标: ({}, {})".format(mouse_pos.x(), mouse_pos.y())
    print(pos_text)
```

鼠标移动事件在鼠标移动或鼠标按钮按下或释放时发生。

#### 为小部件创建工具提示

用户可能会经常想知道应用程序中某些小部件或菜单或工具栏中的操作的实际功能。工具提示是有用的文本片段，可以显示以告知某人小部件的功能。工具提示可以通过使用 `setToolTip()` 方法应用于任何小部件。提示可以显示如以下代码示例和图 9-7 所示的富文本格式化的字符串。工具提示的字体样式和外观可以调整以适应您的偏好。

![../images/490796_1_En_9_Chapter/490796_1_En_9_Fig7_HTML.jpg](img/490796_1_En_9_Fig7_HTML.jpg)

图 9-7

当用户悬停在橡皮擦按钮上时显示的工具提示

```python
eraser_act.setToolTip('使用橡皮擦将其全部擦除。')
```

## 项目 9.2 – 使用 QPropertyAnimation 进行动画

以下项目作为 Qt 图形视图框架和 `QAnimationProperty` 类的介绍。使用该框架，可以创建允许用户与窗口中的项目交互的应用程序。

图形视图由三个组件组成：

1.  由 `QGraphicsScene` 类创建的 **场景**。场景创建用于管理 2D 图形项的表面，并且必须与视图一起创建以可视化场景。

2.  `QGraphicsView` 提供用于可视化场景元素的 **视图** 小部件，创建一个滚动区域，允许用户在场景中导航。

3.  场景中的 **项目** 基于类 `QGraphicsItem`。用户可以通过鼠标和键盘事件、拖放与图形项交互。项目还支持碰撞检测。

`QAnimationProperty` 用于动画小部件和项目的属性。GUI 中的动画可以用于动画小部件。例如，您可以动画一个按钮，使其增长、缩小或旋转，或使文本在窗口中平滑移动，或创建淡入淡出或改变颜色的控件。`QAnimationProperty` 仅与继承自 `QObject` 类的对象一起使用。`QObject` 是 PyQt 中创建的所有对象的基类。

Qt 提供了许多继承自 `QGraphicsItem` 的简单项目，包括基本形状、文本和 pixmap。这些项目已经提供了鼠标和键盘交互的支持。然而，`QGraphicsItem` 不继承自 `QObject`。因此，如果您想使用 `QPropertyAnimation` 动画图形项，您必须首先创建一个新的类，该类继承自 `QObject` 并为项目定义新的属性。

图 9-8 显示了我们将在此项目中创建的场景示例。

![../images/490796_1_En_9_Chapter/490796_1_En_9_Fig8_HTML.jpg](img/490796_1_En_9_Fig8_HTML.jpg)

图 9-8

在窗口中移动穿过场景的汽车和树对象

## 动画解决方案

在以下应用程序中，您将了解如何使用 `pyqtProperty` 为项目创建新属性，学习如何使用 `QPropertyAnimation` 类来动画化对象，并创建一个 Qt 图形视图来显示项目和动画。创建简单动画的代码可以在列表 9-3 中找到。

# animation.py

导入必要的模块：

```python
import sys
from PyQt5.QtWidgets import (QApplication, QGraphicsView, QGraphicsScene, QGraphicsPixmapItem)
from PyQt5.QtCore import (QObject, QPointF, QRectF,
QPropertyAnimation, pyqtProperty)
from PyQt5.QtGui import QPixmap
```

创建 `Objects` 类，该类使用 `pyqtProperty` 定义了类的实例的位置属性。

```python
class Objects(QObject):
    def __init__(self, image_path):
        super().__init__()
        item_pixmap = QPixmap(image_path)
        resize_item = item_pixmap.scaledToWidth(150)
        self.item = QGraphicsPixmapItem(resize_item)
    def _set_position(self, position):
        self.item.setPos(position)
    position = pyqtProperty(QPointF, fset=_set_position)
```

```python
class AnimationScene(QGraphicsView):
    def __init__(self):
        super().__init__()
        self.initializeView()
    def initializeView(self):
        """
        初始化图形视图并将内容显示到屏幕上。
        """
        self.setGeometry(100, 100, 700, 450)
        self.setWindowTitle('9.2 - 动画示例')
        self.createObjects()
        self.createScene()
        self.show()
    def createObjects(self):
        """
        创建 Objects 类的实例，并设置对象的动画。
        """
        # 包含所有动画的列表。
        animations = []
        # 创建汽车对象和汽车动画。
        self.car = Objects('images/car.png')
        self.car_anim = QPropertyAnimation(self.car, b"position")
        self.car_anim.setDuration(6000)
        self.car_anim.setStartValue(QPointF(-50, 350))
        self.car_anim.setKeyValueAt(0.3, QPointF(150, 350))
        self.car_anim.setKeyValueAt(0.6, QPointF(170, 350))
        self.car_anim.setEndValue(QPointF(750, 350))
        # 创建树木对象和树木动画。
        self.tree = Objects('images/trees.png')
        self.tree_anim = QPropertyAnimation(self.tree, b"position")
        self.tree_anim.setDuration(6000)
        self.tree_anim.setStartValue(QPointF(750, 150))
        self.tree_anim.setKeyValueAt(0.3, QPointF(170, 150))
        self.tree_anim.setKeyValueAt(0.6, QPointF(150, 150))
        self.tree_anim.setEndValue(QPointF(-150, 150))
        # 将动画添加到动画列表中，并在程序开始运行时启动动画。
        animations.append(self.car_anim)
        animations.append(self.tree_anim)
        for anim in animations:
            anim.start()
    def createScene(self):
        """
        创建图形场景并将 Objects 实例添加到场景中。
        """
        self.scene = QGraphicsScene(self)
        self.scene.setSceneRect(0, 0, 700, 450)
        self.scene.addItem(self.car.item)
        self.scene.addItem(self.tree.item)
        self.setScene(self.scene)
    def drawBackground(self, painter, rect):
        """
        重写 QGraphicsView 的 drawBackground() 方法。
        """
        scene_rect = self.scene.sceneRect()
        background = QPixmap("images/highway.jpg")
        bg_rectf = QRectF(background.rect())
        painter.drawPixmap(scene_rect, background, bg_rectf)
```

```python
if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = AnimationScene()
    sys.exit(app.exec_())
```

列表 9-3 Qt 的图形视图框架中对象动画的代码

动画项目的静态图像如图 9-8 所示。

### 说明

由于我们将创建一个图形场景，我们需要导入 `QGraphicsScene`、`QGraphicsView` 和 `QGraphicsItem` 类中的一个。对于这个程序，我们导入 `QGraphicsPixmapItem`，因为我们将会处理位图。可以使用 `pyqtProperty` 创建新的 Qt 属性。

由于 `QObject` 没有位置属性，我们需要在 `Objects` 类中使用 `pyqtProperty` 定义一个。`QGraphicsPixmapItem()` 创建一个可以添加到 `QGraphicsScene` 中的位图。我们创建一个 `position` 属性，允许我们使用 `fset` 设置和更新对象的位置。`_set_position()` 将 `position` 传递给 `QGraphicsItem.setPos()` 方法，将项目位置设置为 `QPointF` 指定的坐标。变量、方法或类名前的下划线用于表示私有函数。

```python
def _set_position(self, position):
    self.item.setPos(position)
    position = pyqtProperty(QPointF, fset=_set_position)
```

这个项目的目标是动画化两个项目，一个汽车和一个树，在 `QGraphicsScene` 中。让我们首先创建场景中将放置的对象和动画。对于这个场景，两个项目将同时移动。Qt 提供了其他类来处理动画组，但在这个例子中，使用 `QPropertyAnimation` 和 `animations` 列表来跟踪多个动画。

创建 `car` 项目作为 `Objects` 类的实例，并将 `car` 和 `position` 设置器传递给 `QPropertyAnimation()`。`QPropertyAnimation` 将更新 `position` 的值，使 `car` 在场景中移动。要动画化项目，使用 `setDuration()` 设置对象移动的毫秒数，并使用 `setStartValue()` 和 `setEndValue()` 指定属性的起始和结束值。汽车的动画是 6 秒，从屏幕左侧开始，向右移动。树木的设置方式类似，但方向相反。

`setKeyValueAt()` 方法允许我们在给定的步骤创建具有指定 `QPointF` 值的关键帧。使用关键帧，汽车和树木看起来在场景中通过时速度会减慢。使用 `start()` 方法开始动画。

设置场景很简单。创建 `scene` 的实例，设置场景的大小，使用 `addItem()` 添加对象和它们的动画，然后调用 `setScene()`。

最后，可以使用 `QBrush` 给场景添加背景。如果您想使用背景图像，您需要像我们在这个例子中那样重写 `QGraphicView` 的 `drawBackground()` 方法。

## 项目 9.3 - RGB 滑块自定义小部件

对于本章的最后一个项目，我们将探讨在 PyQt 中创建自定义、功能性的小部件。虽然 PyQt 提供了各种小部件来构建 GUI，但有时您可能需要创建自己的小部件。创建自定义小部件的一个好处是，您可以设计一个通用的、可以由许多不同应用程序使用的 widget，或者创建一个特定于应用程序的 widget，以解决特定问题。

您可以使用许多技术来创建自己的小部件，其中大多数我们在之前的例子中已经看到过。

*   通过使用内置方法修改 PyQt 小部件的属性，例如 `setAlignment()`、`setTextColor()` 和 `setRange()`
*   创建样式表来更改小部件的现有行为和外观
*   子类化小部件并重写事件处理程序，或动态地向 `QObject` 类添加属性
*   创建复合小部件，它由两种类型的小部件组成，并使用布局将它们排列在一起
*   设计一个全新的小部件，该小部件是 `QWidget` 的子类，并具有其独特的属性和外观

图 9-9 中显示的 RGB 滑块实际上是通过结合前面列出的几种技术创建的。该小部件使用 Qt 的 `QSlider` 和 `QSpinBox` 小部件来选择 RGB 值，并在 `QLabel` 上显示颜色。通过使用样式表修改了滑块的外观。然后将所有小部件组装到一个父小部件中，然后我们可以将其导入到其他 PyQt 应用程序中。

### PyQt 的图像处理类

在之前的示例中，我们只使用了 `QPixmap` 来处理图像数据。Qt 实际上提供了四个不同的类来处理图像，每个类都有其特定的用途。

`QPixmap` 是显示屏幕上图像的首选选择。位图可以用在 `QLabel` 小部件上，甚至可以用在可以显示图标的按钮和其他小部件上。`QImage` 针对读取、写入和操作图像进行了优化，允许直接访问图像的像素数据。`QImage` 还可以作为绘图设备。

`QImage` 和 `QPixmap` 之间的转换也是可能的。使用这两个类一起的一个可能的方法是使用 `QImage` 加载图像文件，操作图像数据，然后在显示到屏幕上之前将其转换为位图。RGB 滑动条小部件展示了如何在这两个类之间进行转换的示例。

`QBitmap` 是 `QPixmap` 的子类，提供单色（1 位深度）位图。`QPicture` 是一个绘图设备，可以回放 `QPainter` 命令，也就是说，你可以从你正在绘制的任何设备创建一个图片。使用 `QPicture` 创建的图片是分辨率无关的，在任何设备上看起来都一样。

![../images/490796_1_En_9_Chapter/490796_1_En_9_Fig9_HTML.jpg](img/490796_1_En_9_Fig9_HTML.jpg)

图 9-9

一个用于使用滑动条和微调框选择颜色的自定义小部件

我们的自定义小部件使用两种类型的控件来选择 RGB 值——`QSpinBox`，它在第 4 章中介绍过，以及一个新的控件，`QSlider`。

### `QSlider` 小部件

`QSlider` 类为开发者提供了一个工具，用于在有限范围内选择整数值。滑动条为用户提供了一种方便的方法，只需移动一个简单的手柄即可快速选择值或更改设置。默认情况下，滑动条是垂直排列的，但可以通过将 `Qt.Horizontal` 传递给构造函数来更改。

在下面的代码片段中，你可以看到如何创建 `QSlider` 的一个实例，设置滑动条的最大范围值，并将 `valueChanged()` 连接到以在滑动条的值更改时发出信号：

```python
slider = QSlider(Qt.Horizontal, self)
# 默认值从 0 到 99
slider.setMaximum(200)
slider.valueChanged[int].connect(self.printSliderValue)
def printSliderValue(self, value):
    print(value)
```

图 9-9 展示了样式化滑动条小部件的示例。

## RGB 滑动条解决方案

可以在列表 9-4 中找到的 RGB 滑动条是一个自定义小部件，它通过组合 Qt 的一些内置小部件——`QLabel`、`QSlider` 和 `QSpinBox`——创建的。滑动条的外观通过样式表进行调整，以便向用户提供有关他们正在调整哪个 RGB 值的视觉反馈。滑动条和微调框连接在一起，以便它们的值保持同步，并且用户可以在 RGB 刻度上看到整数值。RGB 值还转换为十六进制格式并在小部件上显示。

滑动条和微调框可以用来查找颜色的 RGB 或十六进制值，或者使用重新实现的 `mousePressEvent()` 方法，以便用户可以单击图像中的一个像素来查找其值。这可以在列表 9-5 中看到，你也会看到如何在演示应用程序中导入 RGB 滑动条。

# rgb_slider.py

导入必要的模块：

```python
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel,
QSlider, QSpinBox, QHBoxLayout, QVBoxLayout, QGridLayout)
from PyQt5.QtGui import QImage, QPixmap, QColor, qRgb, QFont
from PyQt5.QtCore import Qt
```

样式表：

```css
QSlider:groove:horizontal{
border: 1px solid #000000;
background: white;
height: 10 px;
border-radius: 4px
}
QSlider#Red:sub-page:horizontal{
background: qlineargradient(x1: 1, y1: 0, x2: 0, y2: 1,
stop: 0 #FF4242, stop: 1 #1C1C1C);
background: qlineargradient(x1: 0, y1: 1, x2: 1, y2: 1,
stop: 0 #1C1C1C, stop: 1 #FF0000);
border: 1px solid #4C4B4B;
height: 10px;
border-radius: 4px;
}
QSlider::add-page:horizontal {
background: #FFFFFF;
border: 1px solid #4C4B4B;
height: 10px;
border-radius: 4px;
}
QSlider::handle:horizontal {
background: qlineargradient(x1:0, y1:0, x2:1, y2:1,
stop:0 #EEEEEE, stop:1 #CCCCCC);
border: 1px solid #4C4B4B;
width: 13px;
margin-top: -3px;
margin-bottom: -3px;
border-radius: 4px;
}
QSlider::handle:horizontal:hover {
background: qlineargradient(x1:0, y1:0, x2:1, y2:1,
stop:0 #FFFFFF, stop:1 #DDDDDD);
border: 1px solid #393838;
border-radius: 4px;
}
QSlider#Green:sub-page:horizontal{
background: qlineargradient(x1: 1, y1: 0, x2: 0, y2: 1,
stop: 0 #FF4242, stop: 1 #1C1C1C);
background: qlineargradient(x1: 0, y1: 1, x2: 1, y2: 1,
stop: 0 #1C1C1C, stop: 1 #00FF00);
border: 1px solid #4C4B4B;
height: 10px;
border-radius: 4px;
}
QSlider#Blue:sub-page:horizontal{
background: qlineargradient(x1: 1, y1: 0, x2: 0, y2: 1,
stop: 0 #FF4242, stop: 1 #1C1C1C);
background: qlineargradient(x1: 0, y1: 1, x2: 1, y2: 1,
stop: 0 #1C1C1C, stop: 1 #0000FF);
border: 1px solid #4C4B4B ;
height: 10px;
border-radius: 4px;
}
```

## RGBSlider 类

```python
class RGBSlider(QWidget):
    def __init__(self, _image=None, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self._image = _image
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并显示其内容到屏幕上。
        """
        self.setMinimumSize(225, 300)
        self.setWindowTitle('9.3 - RGB Slider')
        # 存储当前像素值
        self.current_val = QColor()
        self.setupWidgets()
        self.show()

    def setupWidgets(self):
        """
        创建小部件实例并将它们排列在布局中。
        """
        # 将显示当前颜色集的图像
        self.color_display = QImage(100, 100, QImage.Format_RGBX64)
        self.color_display.fill(Qt.black)
        self.cd_label = QLabel()
        self.cd_label.setPixmap(QPixmap.fromImage(self.color_display))
        self.cd_label.setScaledContents(True)

        # 创建 RGB 滑块和微调框
        red_label = QLabel("Red")
        red_label.setFont(QFont('Helvetica', 14))
        self.red_slider = QSlider(Qt.Horizontal)
        self.red_slider.setObjectName("Red")
        self.red_slider.setMaximum(255)
        self.red_spinbox = QSpinBox()
        self.red_spinbox.setMaximum(255)

        green_label = QLabel("Green")
        green_label.setFont(QFont('Helvetica', 14))
        self.green_slider = QSlider(Qt.Horizontal)
        self.green_slider.setObjectName("Green")
        self.green_slider.setMaximum(255)
        self.green_spinbox = QSpinBox()
        self.green_spinbox.setMaximum(255)

        blue_label = QLabel("Blue")
        blue_label.setFont(QFont('Helvetica', 14))
        self.blue_slider = QSlider(Qt.Horizontal)
        self.blue_slider.setObjectName("Blue")
        self.blue_slider.setMaximum(255)
        self.blue_spinbox = QSpinBox()
        self.blue_spinbox.setMaximum(255)

        # 使用十六进制标签以十六进制格式显示颜色值
        hex_label = QLabel("Hex Color ")
        self.hex_values_label = QLabel()
        hex_h_box = QHBoxLayout()
        hex_h_box.addWidget(hex_label, Qt.AlignRight)
        hex_h_box.addWidget(self.hex_values_label, Qt.AlignRight)
        hex_container = QWidget()
        hex_container.setLayout(hex_h_box)

        # 创建用于滑块和微调框的网格布局
        grid = QGridLayout()
        grid.addWidget(red_label, 0, 0, Qt.AlignLeft)
        grid.addWidget(self.red_slider, 1, 0)
        grid.addWidget(self.red_spinbox, 1, 1)
        grid.addWidget(green_label, 2, 0, Qt.AlignLeft)
        grid.addWidget(self.green_slider, 3, 0)
        grid.addWidget(self.green_spinbox, 3, 1)
        grid.addWidget(blue_label, 4, 0, Qt.AlignLeft)
        grid.addWidget(self.blue_slider, 5, 0)
        grid.addWidget(self.blue_spinbox, 5, 1)
        grid.addWidget(hex_container, 6, 0, 1, 0)

        # 使用 [] 将参数传递给 valueChanged 信号
        # 每个颜色的滑块和微调框应显示相同的值，并同时更新。
        self.red_slider.valueChanged['int'].connect(self.updateRedSpinBox)
        self.red_spinbox.valueChanged['int'].connect(self.updateRedSlider)
        self.green_slider.valueChanged['int'].connect(self.updateGreenSpinBox)
        self.green_spinbox.valueChanged['int'].connect(self.updateGreenSlider)
        self.blue_slider.valueChanged['int'].connect(self.updateBlueSpinBox)
        self.blue_spinbox.valueChanged['int'].connect(self.updateBlueSlider)

        # 创建 rgb 小部件的容器
        rgb_widgets = QWidget()
        rgb_widgets.setLayout(grid)
        v_box = QVBoxLayout()
        v_box.addWidget(self.cd_label)
        v_box.addWidget(rgb_widgets)
        self.setLayout(v_box)

    # 以下方法更新红色、绿色和蓝色
    # 滑块和微调框。
    def updateRedSpinBox(self, value):
        self.red_spinbox.setValue(value)
        self.redValue(value)

    def updateRedSlider(self, value):
        self.red_slider.setValue(value)
        self.redValue(value)

    def updateGreenSpinBox(self, value):
        self.green_spinbox.setValue(value)
        self.greenValue(value)

    def updateGreenSlider(self, value):
        self.green_slider.setValue(value)
        self.greenValue(value)

    def updateBlueSpinBox(self, value):
        self.blue_spinbox.setValue(value)
        self.blueValue(value)

    def updateBlueSlider(self, value):
        self.blue_slider.setValue(value)
        self.blueValue(value)

    # 根据 RGB 值的变化创建新颜色
    def redValue(self, value):
        new_color = qRgb(value, self.current_val.green(), self.current_val.blue())
        self.updateColorInfo(new_color)

    def greenValue(self, value):
        new_color = qRgb(self.current_val.red(), value, self.current_val.blue())
        self.updateColorInfo(new_color)

    def blueValue(self, value):
        new_color = qRgb(self.current_val.red(), self.current_val.green(), value)
        self.updateColorInfo(new_color)

    def updateColorInfo(self, color):
        """
        更新图像中显示的颜色并相应地设置十六进制值。
        """
        self.current_val = QColor(color)
        self.color_display.fill(color)
        self.cd_label.setPixmap(QPixmap.fromImage(self.color_display))
        self.hex_values_label.setText("{}".format(self.current_val.name()))

    def getPixelValues(self, event):
        """
        该方法重写了 mousePressEvent 方法。
        要使用，将小部件的 mousePressEvent 设置为 getPixelValues，如下所示：
        image_label.mousePressEvent = rgb_slider.getPixelValues
        如果 _image != None，则用户可以在图像中选择像素，并更新滑块以查看颜色，并获取
        rgb 和十六进制值。
        """
        x = event.x()
        y = event.y()
        # valid() 返回 true 如果所选点是在图像内的有效坐标对
        if self._image.valid(x, y):
            self.current_val = QColor(self._image.pixel(x, y))
            red_val = self.current_val.red()
            green_val = self.current_val.green()
            blue_val = self.current_val.blue()
            self.updateRedSpinBox(red_val)
            self.updateRedSlider(red_val)
            self.updateGreenSpinBox(green_val)
            self.updateGreenSlider(green_val)
            self.updateBlueSpinBox(blue_val)
            self.updateBlueSlider(blue_val)
```

Listing 9-4
RGB 滑块自定义小部件的代码

一个独立小部件的示例可以在图 9-9 中看到。

### 解释

我们需要导入相当多的类。其中一个值得注意的类是 `qRgb`，它实际上是一个创建表示 RGB 值三元组（r, g, b）的无符号整数的 typedef。

在导入之后跟随的样式表用于更改滑块的显示外观。我们希望修改它们的显示方式，以便用户能够获得更多关于正在更改的 RGB 值的反馈。每个滑块都使用 `setObjectName()` 方法分配了一个 ID 选择器。如果在样式表中未使用 ID 选择器，则该样式应用于所有 `QSlider` 对象。滑块使用线性渐变，以便用户可以直观地看到红色、绿色和蓝色颜色使用了多少。回顾第 6 章以刷新关于样式表的知识。

`RGBSlider` 类继承自 `QWidget`。对于这个类，用户可以在构造函数中传递图像和其他参数。

```python
class RGBSlider(QWidget):
    def __init__(self, _image=None, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self._image = _image
```

在 `setupWidgets()` 中，创建了一个 `QImage` 对象，该对象将显示由 RGB 值创建的颜色。为了在窗口中显示图像，使用以下方式将 `QImage` 转换为 `QPixmap`：

```python
self.cd_label.setPixmap(QPixmap.fromImage(self.color_display))
```

然后，将标签的内容缩放到适合窗口大小。

接下来，我们创建每个红色、绿色和蓝色的 `QSlider` 和 `QSpinBox` 小部件以及显示十六进制值的标签。由于 RGB 值的范围是 0–255，因此将滑块的最大值设置为 `255`。然后使用 `QGridLayout` 来排列这些小部件。

#### 更新滑块和微调框

`QSlider` 和 `QSpinBox` 都可以发出 `valueChanged()` 信号。我们可以连接滑块和微调框，使它们的值相互关联。例如，当 `red_slider` 发出信号时，它会触发 `updateRedSpinBox()` 插槽，然后使用 `setValue()` 更新 `red_spinbox value`。对于 `red_spinbox` 以及绿色和蓝色滑块和微调框，也会发生类似的过程。

```python
red_slider.valueChanged['int'].connect(self.updateRedSpinBox)
red_spinbox.valueChanged['int'].connect(self.updateRedSlider)

def updateRedSpinBox(self, value):
    self.red_spinbox.setValue(value)
    self.redValue(value)
```

这些小部件包含在 `rgb_widgets QWidget` 中。最后一件要做的事情是将小部件排列在主布局中。

#### 更新颜色

当信号触发插槽时，它使用 `value` 更新相应的滑块或微调框，然后调用一个函数，该函数将创建一个新的颜色，该颜色由红色、绿色或蓝色值组成。以下代码中显示的 `redValue()` 函数使用新的红色 `value` 和 `current_val` 的 `green()` 和 `blue()` 颜色创建一个新的 `qRgb` 颜色。`current_val` 是 `QColor` 的一个实例。`QColor` 类有我们可以用来访问图像的 RGB（或其他颜色格式）值的函数。

```python
def redValue(self, value):
    new_color = qRgb(value, self.current_val.green(), self.current_val.blue())
    self.updateColorInfo(new_color)
```

然后，将 `new_color` 传递给 `updateColorInfo()`。以类似的方式处理绿色和蓝色颜色。接下来，我们必须从 `qRgb` 值创建一个 `QColor` 并将其存储在 `current_val` 中。使用 `fill()` 更新 `QImage color_display`，然后将其转换为 `QPixmap` 并在 `cd_label` 上显示。

最后一件要做的事情是使用 `QColor.name()` 更新十六进制标签。此函数返回颜色的名称，格式为“#RRGGBB”。

#### 向自定义小部件添加方法

可以为自定义小部件创建的方法有很多。一个选项是创建允许用户修改自定义小部件的行为或外观的方法。另一个选项是使用事件处理程序来检查键盘或鼠标事件，这些事件可以用于与 GUI 交互。

`getPixelValue()` 是 `mousePressEvent()` 事件处理程序的重新实现。如果将图像传递到 `RGBSlider` 构造函数中，则 `_image` 不是 `None`，用户可以单击图像中的点以获取相应的像素值。`QColor.pixel()` 获取一个像素的 RGB 值。然后，我们更新 `current_val` 以使用所选像素的红色、蓝色和绿色值。然后，将这些值传递回将更新滑块、微调框、标签和 `QImage` 的函数。

以下示例演示了如何实现颜色选择功能。

## RGB 滑块演示

创建自定义小部件的一个原因是可以将其用于其他应用程序。以下程序是一个简短的示例，说明如何导入和设置 Project 9.3 中显示的 RGB 滑块。对于此示例，在窗口中显示图像的同时显示 RGB 滑块。用户可以在图像内单击点，并实时看到 RGB 和十六进制值的变化。

此简短程序的 GUI 如图 9-10 所示。

```python
# rgb_demo.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel,
QHBoxLayout)
from PyQt5.QtGui import QPixmap, QImage
from PyQt5.QtCore import Qt
from rgb_slider import RGBSlider, style_sheet

class ImageDemo(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将内容显示到屏幕上。
        """
        self.setMinimumSize(225, 300)
        self.setWindowTitle('9.3 - 自定义小部件')
        # 加载图像
        image = QImage("images/chameleon.png")
        # 创建 RGB 滑块小部件的实例，并将图像作为参数传递给 RGBSlider
        rgb_slider = RGBSlider(image)
        image_label = QLabel()
        image_label.setAlignment(Qt.AlignTop)
        image_label.setPixmap(QPixmap().fromImage(image))
        # 重新实现标签的鼠标按下事件
        image_label.mousePressEvent = rgb_slider.getPixelValues
        h_box = QHBoxLayout()
        h_box.addWidget(rgb_slider)
        h_box.addWidget(image_label)
        self.setLayout(h_box)
        self.show()

if __name__ == '__main__':
    app = QApplication(sys.argv)
    # 使用 rgb_slider 中的 style_sheet
    app.setStyleSheet(style_sheet)
    window = ImageDemo()
    sys.exit(app.exec_())
```

RGB 滑块是一个通用小部件，可以导入到不同类型的程序中。一个示例可以在图 9-10 中看到。

![../images/490796_1_En_9_Chapter/490796_1_En_9_Fig10_HTML.jpg](img/490796_1_En_9_Fig10_HTML.jpg)

图 9-10

在应用程序中包含自定义 RGB 滑块的示例

### 解释

让我们从导入我们需要的类开始，包括从 `rgb_slider.py` 中导入的 RGB 滑块和样式表。

```
from rgb_slider import RGBSlider, style_sheet
```

在`ImageDemo`类中，设置窗口，创建 RGB 滑块的实例，并加载图像。对于此应用程序，我们仍然将图像创建为`QImage`的实例，然后将其转换为`QPixmap`。使用`QImage`是为了我们可以获取访问图像的像素信息。

如果您只想使用滑块来获取不同的 RGB 或十六进制值，则应用程序已完成。或者，您可以在自己的项目中添加其他功能到 RGB 滑块。

但是，我们也可以重新实现`QLabel`对象的鼠标事件处理程序。当鼠标在标签的点上方单击时，我们可以使用`event`的`x`和`y`坐标来更新 RGB 滑块小部件中的值，使用`RGBSlider`类的`getPixelValues()`方法。

```
image_label.mousePressEvent = rgb_slider.getPixelValues
```

## 摘要

PyQt5 的图形和绘图系统是一个庞大的主题，可以单独成为一本书。`QPainter`类对于在小部件和其他绘图设备上执行绘图非常重要。`QPainter`与`QPaintEngine`和`QPaintDevice`类协同工作，为您提供创建二维绘图应用程序所需的工具。

在第 9 章中，我们查看了一些`QPainter`的绘图线条、原始和抽象形状的函数。与`QPen`、`QBrush`和`QColor`一起，`QPainter`能够创建一些相当漂亮的数字图像。为了实现这一概念，我们创建了一个简单的绘图应用程序。希望您使用该应用程序并添加更多绘图功能。

我们还看到了如何为从`QObject`类创建的对象创建属性，然后在 Qt 图形视图框架中动画化这些对象。这在本书中没有涉及，但您可以使用图形视图创建具有交互项的 GUI。

最后，PyQt 的一个优势在于能够自定义内置小部件或创建自己的小部件，然后可以无缝地将其导入到其他应用程序中。

在第 10 章中，我们将学习使用数据库和 PyQt 进行数据处理。

脚注 1