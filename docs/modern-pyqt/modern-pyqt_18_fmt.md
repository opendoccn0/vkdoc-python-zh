# 6. 可视化三维数据

人类是生活在三维世界中的生物，但眼睛只能看到二维。大脑利用从双眼接收到的视觉信息来感知深度，从而使人类拥有立体视觉。诸如明暗、阴影和透视等视觉线索也有助于我们感知深度。即使面对图像或视频，我们的眼睛也能理解三维空间。

研究人员收集的数据存在于三维世界中，而三维数据可视化非常适合创建模型和地图、开发游戏虚拟环境、构建仿真、实现机器人定位等。为我们在第 3 章创建的二维图表增加第三个维度，也有助于从不同角度观察数据。当数据不再局限于平面图像时，用户可以在场景中自由移动和操控对象，从而直观地看到二维图表有时缺乏的深度、大小及其他复杂关系。

借助 PyQt，你可以构建自己的三维图形用户界面。你所需的设计和构思三维数据的工具都已提供。选择合适的数据可视化方法，对于向他人有效传达你的数据结果至关重要。

本章将向你展示如何：

*   安装并开始使用 `PyQtDataVisualization` 模块来可视化三维数据。

*   使用公开数据集创建交互式三维条形图。

*   构建能够可视化多个数据集信息的三维图表。

*   使用内置函数控制图表中显示数据的各种参数。

在了解如何创建应用程序之前，我们先来进一步认识本章将要使用的模块。

## PyQtDataVisualization 模块

在第 3 章中，我们学习了如何处理二维数据以创建交互式 GUI。PyQt 还包含一个用于可视化三维数据的模块——`PyQtDataVisualization`。该模块是 Qt Data Visualization 库的 Python 绑定，允许你利用库中已内置的各种功能来创建流畅且响应迅速的三维应用程序。

使用 `PyQtDataVisualization`，你可以创建散点图、条形图和曲面图，甚至可以制作从数字传感器接收数据的动态应用程序。有关 `PyQtDataVisualization` 模块的更多信息，请访问 Riverbank Computing 的网站：[`www.riverbankcomputing.com/software/pyqtdatavisualization/intro`](http://www.riverbankcomputing.com/software/pyqtdatavisualization/intro)。

如果你还想了解更多关于 The Qt Company 的 Qt Data Visualization 库的信息，请查看 [`https://doc.qt.io/qt-5/qtdatavisualization-index.html`](https://doc.qt.io/qt-5/qtdatavisualization-index.html)。在那里，你将找到关于不同类的更多信息，并看到一些你可以构建的其他应用程序示例。

### 安装 PyQtDataVisualization

要从 PyPI 下载 `PyQtDataVisualization` 的 wheel 文件，请打开命令行应用程序并输入：

```
$ pip3 install PyQtDataVisualization
```

安装完成后，运行命令 `python3` 进入 Python 3 shell 环境。输入以下代码行以检查模块是否安装正确：

```
>>> import PyQt5.QtDataVisualization
```

如果没有错误，那么你就可以开始使用 PyQt 可视化三维数据了。

## 示例 6.1：创建三维条形图

条形图是比较不同数据组或展示随时间变化的有效工具。它们非常适合快速向用户直观地传达模式或趋势。在许多情况下，使用两个变量就足以捕捉数据中的含义，但有时为图表增加一个额外的坐标轴是更好地理解深度或体积的关键，而这只有通过包含第三个维度才能可视化。

你在图 6-1 中将要制作的 GUI 展示了如何使用 `Q3DBars` 类创建三维条形图。与数据的交互通过旋转场景、缩放图表或单击单个条形以获取特定项目的更多信息来实现。PyQt 允许用户使用鼠标直观地执行这些操作。还可以实现其他功能来创建信息更丰富、响应更灵敏的图表，例如允许用户一次性选择整行或整列数据。

![../images/499411_1_En_6_Chapter/499411_1_En_6_Fig1_HTML.jpg](img/499411_1_En_6_Fig1_HTML.jpg)

图 6-1

表示冰岛雷克雅未克 1990 年至 2000 年每月平均温度的条形图。单击某个条形将显示该项目的具体信息

正如我们在第 3 章中所做的那样，本章也将利用公开数据集来演示如何使用 PyQt 创建图表。

### 数据集速览

理解气候数据对于制作每日天气预报至关重要，从长期来看，它还能揭示全球或特定国家/城市的气候变化趋势。利用数十年间收集的数据，有助于为气候变化下未来可能发生的情况提供重要线索。图表和地图非常有用，能帮助科学家和研究人员为极端天气状况或未来能源需求做好规划。

在本示例中，我们将对冰岛雷克雅未克^(¹¹) 11 年间（1990–2000 年）的年均和月均气候数据进行可视化与比较。表 6-1 展示了雷克雅未克气候数据集的一个样本。

注意

本章的数据集可在 GitHub 上“引言”部分的链接中找到。

表 6-1

`Reykjavik_temp.csv` 文件的表头行及部分数据行。该数据集包含年份（`ar`）、月平均气温（°C）以及年平均气温（`arid`）信息。

| nr | ar | jan | feb | mar | apr | mai | jun | jul | aug | sep | oct | nov | des | arid |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1990 | 0.4 | -1.6 | -1.5 | 0.4 | 7.2 | 9.8 | 11.6 | 11.1 | 6.6 | 5 | 3.7 | -0.3 | 4.4 |
| 1 | 1991 | 1.1 | 2.2 | 1.8 | 1.3 | 6.8 | 9.5 | 13 | 11 | 7.7 | 4.7 | 0.2 | 1.3 | 5 |
| 1 | 1992 | 2.5 | 0.1 | 0.5 | 2.6 | 5.8 | 7.8 | 9.9 | 9.9 | 6.8 | 4.3 | 0.8 | -0.5 | 4.2 |
| 1 | 1993 | -2.3 | 0.7 | 1.3 | 3.7 | 5.4 | 9.1 | 10.1 | 9.3 | 9.1 | 4.8 | 3.5 | -1.6 | 4.4 |
| 1 | 1994 | -1.7 | -1.7 | -1.4 | 1.6 | 6.9 | 8 | 12 | 10.6 | 7 | 3.6 | 2.4 | -1 | 4.1 |

在代码清单 6-1 中，你将看到如何使用上述数据，通过 `PyQtDataVisualization` 创建一个三维条形图。

# bar_graph_3D.py

```python
# 导入必要的模块
import sys, csv
import numpy as np
from PyQt5.QtWidgets import QApplication, QWidget, QLabel, QVBoxLayout
from PyQt5.QtDataVisualization import (Q3DBars, QBarDataItem, QBar3DSeries, QValue3DAxis, Q3DCamera)
from PyQt5.QtCore import Qt
from PyQt5.QtGui import QColor

class SimpleBarGraph(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并显示其内容。"""
        self.setMinimumSize(800, 700)
        self.setWindowTitle('6.1 - 3D 条形图')
        self.setupGraph()
        self.show()

    def setupGraph(self):
        """加载数据并设置条形图窗口。"""
        header_label = QLabel("冰岛雷克雅未克 1990-2000 年月平均气温 (°C)")
        header_label.setAlignment(Qt.AlignCenter)

        # 从 CSV 文件加载雷克雅未克平均气温数据
        temperature_data = self.loadCSVFile()

        # 选取 11 个样本年份：1990-2000。不选取第一列和最后一列
        rows, columns = temperature_data.shape
        years = temperature_data[rows - 11:rows, 1]
        monthly_temps = temperature_data[rows - 11:rows, 2:columns - 1].astype(float)

        bar_graph = Q3DBars() # 创建条形图实例
        bar_graph.scene().activeCamera().setCameraPreset(Q3DCamera.CameraPresetFront)

        # 创建 QBarDataItem 对象列表
        data_items = []
        for row in monthly_temps:
            data_items.append([QBarDataItem(value) for value in row])

        months = ["一月", "二月", "三月", "四月", "五月", "六月",
                  "七月", "八月", "九月", "十月", "十一月", "十二月"]

        # 创建 QBar3DSeries 实例，更改基础颜色和选中项的颜色，并向序列添加数据和标签
        series = QBar3DSeries()
        series.setBaseColor(QColor("#17A4D9"))
        series.setSingleHighlightColor(QColor("#F8A307"))
        series.dataProxy().addRows(data_items)
        series.dataProxy().setRowLabels(years) # 行标签
        series.dataProxy().setColumnLabels(months) # 列标签

        # 创建数值标签。使用 QValue3dAxis 以便格式化坐标轴标签
        temperature_axis = QValue3DAxis()
        temperature_axis.setRange(-10, 20)
        temperature_axis.setLabelFormat(u"%.1f \N{degree sign}C")
        bar_graph.setValueAxis(temperature_axis)

        # 当图表中的项被选中时，其上方会显示一个包含该项信息的标签。设置标签中信息的格式
        series.setItemLabelFormat("雷克雅未克 - @colLabel @rowLabel: @valueLabel")
        bar_graph.addSeries(series)# 将序列添加到条形图

        # 3D 图形类继承自 QWindow，因此必须使用 createWindowContainer() 在窗口中为 3D 图形创建一个容器，因为它们不能作为普通小部件使用
        container = self.createWindowContainer(bar_graph)
        v_box = QVBoxLayout()
        v_box.addWidget(header_label)
        v_box.addWidget(container, 1)
        self.setLayout(v_box)

    def loadCSVFile(self):
        """使用 csv 和 numpy 从 CSV 格式文件加载数据。"""
        file_name = "files/Reykjavik_temp.csv"
        with open(file_name, "r") as csv_f:
            reader = csv.reader(csv_f)
            header_labels = next(reader)
            data = np.array(list(reader))
        return data

if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = SimpleBarGraph()
    sys.exit(app.exec_())
```

代码清单 6-1
使用 `PyQtDataVisualization` 模块创建基本条形图的代码

图 6-1 展示了代表冰岛雷克雅未克 1990 年至 2000 年月度和年度气温数据的三维条形图。

### 说明

首先，我们需要导入所需的模块。我们要使用的数据以 CSV 格式文件保存，因此需要包含 `csv`。我们将使用 `numpy` 来简化数据的加载和处理。关于安装 NumPy 的信息，请参见第 3 章。

接下来，我们从 `QtWidgets` 中导入 GUI 窗口所需的类。为了在 PyQt 中可视化 3D 数据，我们需要从 `QtDataVisualization` 中导入一些类，包括：

*   `Q3DBars` – 用于创建 3D 条形图的类
*   `QBarDataItem` – 用于保存图表中单个条形数据的类
*   `QBar3DSeries` – 表示 3D 条形图数据系列的类
*   `QValue3DAxis` – 用于操作图表坐标轴的类
*   `Q3DCamera` – 在 3D 空间中创建摄像机，用于旋转和缩放

`SimpleBarGraph` 类继承自 `QWidget`，将作为应用程序的主窗口。要开始设置图表，我们首先需要使用 `loadCSVFile()` 从 `Reykjavik_temp.csv` 加载 CSV 数据。这将返回一个包含 `temperature_data` 的 NumPy 数组。清单 6-1 中的以下代码说明了如何从表 6-1 所示的数据中选择年份和月份：

```python
# 获取数组的形状（行数 * 列数）
rows, columns = temperature_data.shape
# 选择最后 11 行和第二列（索引从 0 开始，因此使用 1 选择第二列）
years = temperature_data[rows - 11:rows, 1]
# 选择最后 11 行和所有月份列
monthly_temps = temperature_data[rows - 11:rows, 2:columns - 1].astype(float)
```

下一步是实例化 `Q3DBars` 和场景的摄像机。摄像机将允许用户旋转和缩放场景。图 6-2 展示了此功能的一个示例。

![../images/499411_1_En_6_Chapter/499411_1_En_6_Fig2_HTML.jpg](img/499411_1_En_6_Fig2_HTML.jpg)

图 6-2

在窗口中旋转图表将显示图形的底面

`Q3DCamera` 类有许多预设视图，包括 `CameraPresetLeft`、`CameraPresetRight` 和 `CameraPresetBehind`，我们可以使用 `setCameraPreset()` 进行设置，如下面来自清单 6-1 的代码行所示。总共有 25 个预设。我们将在项目 6.1 中探讨这些预设：

```python
bar_graph.scene().activeCamera().setCameraPreset(Q3DCamera.CameraPresetFront)
```

清单 6-1 中条形图的每个条形都表示为一个 `QBarDataItem`。要插入一行数据项，请使用 Python `for` 循环并将 `QBarDataItem` 对象附加到 `data_items` 列表：

```
for row in monthly_temps:
    data_items.append([QBarDataItem(value) for value in row])
```

每行有 12 个项目，对应每个月。PyQt 图表中显示的数据使用系列类表示。对于 `Q3DBars`，我们使用 `QBar3DSeries`。你可以在清单 6-1 中使用以下代码设置条形的基色和选中时的颜色：

```
series.setBaseColor(QColor("#17A4D9"))
series.setSingleHighlightColor(QColor("#F8A307"))
```

PyQt 数据代理类用于为 `QDataProxy` 类添加、插入、更改或删除数据行。在此示例中，我们将使用 `QBarDataProxy`。但是，也可以通过调用 `dataProxy()` 来访问清单 6-1 中的数据代理：

```
# 向系列添加数据，并设置行标签
series.dataProxy().addRows(data_items)
series.dataProxy().setRowLabels(years) # 行标签
series.dataProxy().setColumnLabels(months) # 列标签
```

要操作清单 6-1 中第三个坐标轴的范围和标签，请创建 `QValue3DAxis` 的实例，并使用 `setRange()` 和 `setLabelFormat()`：

```
temperature_axis = QValue3DAxis()
temperature_axis.setRange(-10, 20)
temperature_axis.setLabelFormat(u"%.1f \N{degree sign}C")
bar_graph.setValueAxis(temperature_axis) # 设置坐标轴
```

当单击图表中的条形时，会在所选项目上方向用户显示文本信息。可以使用 `setItemLabelFormat()` 修改显示的文本。以下来自清单 6-1 的代码显示了被单击项目的列、行和值信息：

```
series.setItemLabelFormat("Reykjavík - @colLabel @rowLabel: @valueLabel")
```

不同的标签、坐标轴和项目标签可以在图 6-1 和图 6-2 中看到。清单 6-1 中的最后一步是将 `series` 添加到 `bar_graph`，以便用户可以看到数据：

```
bar_graph.addSeries(series)
```

由于 `Q3DBars` 继承自 `QWindow` 类，如果你只想将图表显示为顶级窗口，则无需创建 `QApplication` 实例。相反，你可以使用 `QGuiApplication`，因为你不需要 `QApplication` 提供的小部件支持。如果要在 `QApplication` 中显示 3D 图表，请创建一个 `container` 小部件，并将图表对象作为参数传递给 `createWindowContainer()`。然后将 `container` 添加到布局中。

下一个应用程序演示了如何在 `Q3DBars` 中显示多个系列，以及如何调整不同的图表和系列属性。

## 项目 6.1：3D 数据可视化 GUI

示例 6.1 演示了如何可视化单个国家的气候数据。但是，如果你想在同一图表中比较多个国家或城市的数据，该怎么办？幸运的是，`Q3DBars` 也允许你同时绘制多个系列，即使这些系列具有不同的行和列大小。

图 6-3 中项目创建的 GUI^(¹²) 展示了如何使用从美国多个城市收集的气候数据，并在同一个 `Q3DBars` 实例中绘制它们。

![../images/499411_1_En_6_Chapter/499411_1_En_6_Fig3_HTML.jpg](img/499411_1_En_6_Fig3_HTML.jpg)

图 6-3

3D 数据可视化 GUI，显示了 1990 年至 2000 年美国三个不同城市的月平均温度数据

### 数据集概览

本示例中使用的气候数据^(¹³) 涉及美国的不同城市。这些城市——华盛顿州斯波坎、内华达州拉斯维加斯和弗吉尼亚州里士满——属于美国不同地区，具有不同的季节性气候。

原始数据集使用华氏度表示温度；本项目中的数据已转换为摄氏度。表 6-2 列出了里士满数据集中的几行。

表 6-2

来自 `Richmond_temp.csv` 文件的标题行和前五行。表中的月份使用缩写。数据集包含年份和弗吉尼亚州里士满的月平均温度（°C）信息。华盛顿州斯波坎和内华达州拉斯维加斯的数据集未显示，因为它们的设置方式类似

| 年份 | 一月 | 二月 | 三月 | 四月 | 五月 | 六月 | 七月 | 八月 | 九月 | 十月 | 十一月 | 十二月 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1990 | 7.6 | 8.5 | 10.8 | 14.1 | 18.4 | 23.6 | 26.3 | 24.2 | 20.5 | 16.9 | 11.1 | 7.6 |
| 1991 | 4.2 | 6.3 | 10.1 | 15.3 | 21.9 | 23.7 | 26.7 | 25.5 | 21.6 | 15.2 | 9.4 | 6.4 |
| 1992 | 4.4 | 5.6 | 8.1 | 14 | 16.2 | 21.2 | 26 | 22.8 | 20.9 | 13.1 | 10 | 4.7 |
| 1993 | 4.9 | 2.8 | 7.3 | 12.9 | 19.4 | 23.6 | 27.7 | 25.5 | 22.2 | 14.4 | 10.2 | 3.6 |
| 1994 | 0.4 | 4.2 | 9.1 | 16.9 | 16.9 | 25.2 | 26.9 | 23.8 | 20.3 | 13.9 | 11.1 | 7.2 |

## 3D 数据可视化 GUI 解决方案

清单 6-2 中的程序基于本章之前学到的概念构建。其中有许多显著差异，包括使用新数据集、在同一个 `Q3DBars` 图表中添加多个序列，以及使用 `QToolBox` 对象中的多个小部件来调整和控制图表及不同序列的属性。

# bar_3D_multiseries.py

## 导入必要的模块

```python
import sys, csv
import numpy as np
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QLabel, QSlider, QComboBox, QPushButton, QCheckBox, QToolBox, QHBoxLayout, QVBoxLayout)
from PyQt5.QtDataVisualization import (Q3DBars, QBarDataItem, QBar3DSeries, QValue3DAxis, QAbstract3DSeries, QAbstract3DGraph, Q3DCamera, Q3DTheme)
from PyQt5.QtCore import Qt, QObject, pyqtSignal
```

## 样式表定义

```python
style_sheet = """
QToolBox:tab { /* QToolBox 中标签页的样式 */
background: qlineargradient(x1: 0, y1: 0, x2: 0, y2: 1,
stop: 0 #E1E1E1, stop: 0.4 #DDDDDD,
stop: 0.5 #D8D8D8, stop: 1.0 #D3D3D3);
border-radius: 5px;
color: #777C80
}
QToolBox:tab:selected { /* 标签页被选中时的样式 */
background: qlineargradient(x1: 0, y1: 0, x2: 0, y2: 1,
stop: 0 #6FC7E8, stop: 0.4 #CC6E8,
stop: 0.5 #66BBDA, stop: 1.0 #60B9DA);
color: #FFFFFF
}"""
```

## GraphModifier 类

```python
class GraphModifier(QObject):
    # 创建 pyqtSignals，用于在主题更改时跟踪背景和网格的状态
    background_selected = pyqtSignal(bool)
    grid_selected = pyqtSignal(bool)

    def __init__(self, parent, bar_graph):
        super().__init__()
        self.graph = bar_graph
        self.parent = parent
        # 设置旋转和视觉变量
        self.horizontal_rotation = 0
        self.vertical_rotation = 0
        self.camera_preset = Q3DCamera.CameraPresetFront
        self.bar_style = QAbstract3DSeries.MeshBar
        self.bars_are_smooth = False

    def rotateHorizontal(self, rotation):
        self.graph.scene().activeCamera().setCameraPosition(
            rotation, self.vertical_rotation)

    def rotateVertical(self, rotation):
        self.graph.scene().activeCamera().setCameraPosition(
            self.horizontal_rotation, rotation)

    def changeCameraView(self):
        """通过循环切换 Qt 的不同预设相机视角来更改相机的预设（我们观察相机的角度）。"""
        self.graph.scene().activeCamera().setCameraPreset(self.camera_preset + 1)
        preset = int(self.camera_preset) + 1
        if preset > Q3DCamera.CameraPresetDirectlyBelow:
            # 将相机的预定义位置重置为 0 (CameraPresetFrontLow)
            self.camera_preset = Q3DCamera.CameraPresetFrontLow
        else:
            self.camera_preset = Q3DCamera.CameraPreset(preset)

    def showOrHideBackground(self, state):
        self.graph.activeTheme().setBackgroundEnabled(state)

    def showOrHideGrid(self, state):
        self.graph.activeTheme().setGridEnabled(state)

    def smoothenBars(self, state):
        """平滑所有系列中项目的边缘。"""
        self.bars_are_smooth = state
        for series in self.graph.seriesList():
            series.setMeshSmooth(self.bars_are_smooth)

    def changeTheme(self, theme):
        """更改图形的主题和外观。更新 QCheckbox 控件。"""
        active_theme = self.graph.activeTheme()
        active_theme.setType(Q3DTheme.Theme(theme))
        self.background_selected.emit(active_theme.isBackgroundEnabled())
        self.grid_selected.emit(active_theme.isGridEnabled())

    def changeBarStyle(self, style):
        """更改柱体的视觉样式。"""
        combo_box = self.sender()
        if isinstance(combo_box, QComboBox):
            self.bar_style = QAbstract3DSeries.Mesh(combo_box.itemData(style))
            for series in self.graph.seriesList():
                series.setMesh(self.bar_style)

    def showOrHideSeries(self, state):
        """显示或隐藏次要系列。seriesList()[1] 指 Spokane；seriesList()[2] 指 Richmond。"""
        checkbox = self.sender()
        if state == Qt.Checked and checkbox.text() == "显示第二个系列":
            self.graph.seriesList()[1].setVisible(True)
        elif state != Qt.Checked and checkbox.text() == "显示第二个系列":
            self.graph.seriesList()[1].setVisible(False)
        if state == Qt.Checked and checkbox.text() == "显示第三个系列":
            self.graph.seriesList()[2].setVisible(True)
        elif state != Qt.Checked and checkbox.text() == "显示第三个系列":
            self.graph.seriesList()[2].setVisible(False)

    def changeSelectionStyle(self, style):
        """选择用于选择数据的方式，按行、列或其他选项。"""
        combo_box = self.sender()
        if isinstance(combo_box, QComboBox):
            selection_style = combo_box.itemData(style)
            self.graph.setSelectionMode(QAbstract3DGraph.SelectionFlags(selection_style))

    def selectYears(self, year):
        """选择要查看的特定年份。"""
        if year >= len(self.parent.years):
            self.graph.axes()[1].setRange(0, len(self.parent.years) - 1)
        else:
            self.graph.axes()[1].setRange(year, year)

    def selectMonths(self, month):
        """选择要查看的特定月份。"""
        if month >= len(self.parent.months):
            self.graph.axes()[0].setRange(0, len(self.parent.months) - 1)
        else:
            self.graph.axes()[0].setRange(month, month)
```

## SimpleBarGraph 类

```python
class SimpleBarGraph(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并显示其内容。"""
        self.showMaximized()
        self.setMinimumSize(1000, 800)
        self.setWindowTitle('6.1 - 3D 柱状图多系列')
        self.setupWindow()
        self.show()

    def setupWindow(self):
        """窗口由两个主要部分组成：左侧的 Q3DBars 图形和右侧的 QToolBox，其中包含用于调整 Q3DBars 图形中不同设置的不同控件。"""
        header_label = QLabel("1990-2000 年美国部分城市月平均气温比较 (°C)")
        header_label.setAlignment(Qt.AlignCenter)

        # 加载并准备三个数据集的数据
        data_files = ["LasVegas_temp.csv", "Spokane_temp.csv", "Richmond_temp.csv"]
        temperature_data = {}
        # 创建一个字典，其中包含与每个城市和数据集相关的键值对
        for f in data_files:
            data_name = f.split("_")[0] + "_data" # 为每个城市创建一个字典键
            data = self.loadCSVFile("files/" + f)
            # 选择 11 年：1990-2000；每个文件的第一列是年份
            rows, columns = data.shape
            self.years = data[:, 0]
            monthly_temps = data[:, 1:columns].astype(float)
            temperature_data[data_name] = monthly_temps

        bar_graph = Q3DBars() # 创建柱状图实例
        bar_graph.setMultiSeriesUniform(True) # 柱体按比例缩放
        bar_graph.scene().activeCamera().setCameraPreset(Q3DCamera.CameraPresetFront)

        # 为每个城市创建 QBarDataItem 对象列表
        vegas_data_items = []
        for row in temperature_data["LasVegas_data"]:
            vegas_data_items.append([QBarDataItem(value) for value in row])
        spokane_data_items = []
        for row in temperature_data["Spokane_data"]:
            spokane_data_items.append([QBarDataItem(value) for value in row])
        richmond_data_items = []
        for row in temperature_data["Richmond_data"]:
            richmond_data_items.append([QBarDataItem(value) for value in row])

        self.months = ["一月", "二月", "三月", "四月", "五月", "六月",
                       "七月", "八月", "九月", "十月", "十一月", "十二月"]

        # 为每组数据创建 QBar3DSeries 实例；dataProxy() 处理系列中的数据修改
        vegas_series = QBar3DSeries()
        vegas_series.dataProxy().addRows(vegas_data_items)
        vegas_series.dataProxy().setRowLabels(self.years) # 行标签
        vegas_series.dataProxy().setColumnLabels(self.months) # 列标签
        spokane_series = QBar3DSeries()
        spokane_series.dataProxy().addRows(spokane_data_items)
        richmond_series = QBar3DSeries()
        richmond_series.dataProxy().addRows(richmond_data_items)

        # 创建数值标签
        temperature_axis = QValue3DAxis()
        temperature_axis.setRange(-10, 40)
        temperature_axis.setLabelFormat(u"%.1f \N{degree sign}C")
        bar_graph.setValueAxis(temperature_axis)

        # 设置点击项目时出现的标签格式
        vegas_series.setItemLabelFormat("拉斯维加斯 - @colLabel @rowLabel: @valueLabel")
        spokane_series.setItemLabelFormat("斯波坎 - @colLabel @rowLabel: @valueLabel")
        richmond_series.setItemLabelFormat("里士满 - @colLabel @rowLabel: @valueLabel")

        # 将三个系列添加到柱状图
        bar_graph.setPrimarySeries(vegas_series)
        bar_graph.addSeries(spokane_series)
        bar_graph.addSeries(richmond_series)

        # 创建一个仅包含图形的 QWidget
        graph_container = QWidget.createWindowContainer(bar_graph)
        main_h_box = QHBoxLayout() # 整个窗口的主布局
        graph_v_box = QVBoxLayout() # 包含图形的布局
        graph_v_box.addWidget(header_label)
        graph_v_box.addWidget(graph_container, 1)

        # 以下部分创建出现在窗口右侧的 QToolBox，其中包含用于与图形交互的控件
        self.modifier = GraphModifier(self, bar_graph) # 创建修改器实例
        settings_toolbox = QToolBox()
        settings_toolbox.setFixedWidth(300)
        settings_toolbox.setCurrentIndex(0) # 显示第一个标签页

        # 第一个标签页 - 用于旋转柱状图和更改相机的控件
        horizontal_rotation_slider = QSlider(Qt.Horizontal)
        horizontal_rotation_slider.setTickInterval(20)
        horizontal_rotation_slider.setRange(-180, 180)
        horizontal_rotation_slider.setValue(0)
        horizontal_rotation_slider.setTickPosition(QSlider.TicksBelow)
        horizontal_rotation_slider.valueChanged.connect(self.modifier.rotateHorizontal)

        vertical_rotation_slider = QSlider(Qt.Horizontal)
        vertical_rotation_slider.setTickInterval(20)
        vertical_rotation_slider.setRange(-180, 180)
        vertical_rotation_slider.setValue(0)
        vertical_rotation_slider.setTickPosition(QSlider.TicksBelow)
        vertical_rotation_slider.valueChanged.connect(self.modifier.rotateVertical)

        # 用于更改相机视角的 QPushButton
        camera_view_button = QPushButton("更改相机视角")
        camera_view_button.clicked.connect(self.modifier.changeCameraView)

        # 视图标签页（第一个标签页）的布局
        view_tab_container = QWidget()
        view_tab_v_box = QVBoxLayout()
        view_tab_v_box.setAlignment(Qt.AlignTop)
        view_tab_v_box.addWidget(QLabel("水平旋转"))
        view_tab_v_box.addWidget(horizontal_rotation_slider)
        view_tab_v_box.addWidget(QLabel("垂直旋转"))
        view_tab_v_box.addWidget(vertical_rotation_slider)
        view_tab_v_box.addWidget(camera_view_button)
        view_tab_container.setLayout(view_tab_v_box)
        settings_toolbox.addItem(view_tab_container, "视图")

        # 第二个标签页 - 用于更改图形外观的控件。如果主题已更改，则重新检查背景和网格复选框
        show_background_cb = QCheckBox("显示背景")
        show_background_cb.setChecked(True)
        show_background_cb.stateChanged.connect(self.modifier.showOrHideBackground)
        self.modifier.background_selected.connect(show_background_cb.setChecked)

        show_grid_cb = QCheckBox("显示网格")
        show_grid_cb.setChecked(True)
        show_grid_cb.stateChanged.connect(self.modifier.showOrHideGrid)
        self.modifier.grid_selected.connect(show_grid_cb.setChecked)

        smooth_bars_cb = QCheckBox("平滑柱体")
        smooth_bars_cb.stateChanged.connect(self.modifier.smoothenBars)

        # 用于选择 Qt 主题的 QComboBox
        themes = ["Qt", "主色", "Digia", "石苔", "军蓝",
                  "复古", "乌木", "伊莎贝尔"]
        select_theme_combo = QComboBox()
        select_theme_combo.addItems(themes)
        select_theme_combo.setCurrentIndex(0)
        select_theme_combo.currentIndexChanged.connect(self.modifier.changeTheme)

        # 用于选择柱体视觉样式的 QComboBox
        bar_style_combo = QComboBox()
        bar_style_combo.addItem("柱体", QAbstract3DSeries.MeshBar)
        bar_style_combo.addItem("棱锥", QAbstract3DSeries.MeshPyramid)
        bar_style_combo.addItem("圆柱", QAbstract3DSeries.MeshCylinder)
        bar_style_combo.addItem("球体", QAbstract3DSeries.MeshSphere)
        bar_style_combo.setCurrentIndex(0)
        bar_style_combo.currentIndexChanged.connect(self.modifier.changeBarStyle)

        # 样式标签页（第二个标签页）的布局
        style_tab_container = QWidget()
        style_tab_v_box = QVBoxLayout()
        style_tab_v_box.setAlignment(Qt.AlignTop)
        style_tab_v_box.addWidget(show_background_cb)
        style_tab_v_box.addWidget(show_grid_cb)
        style_tab_v_box.addWidget(smooth_bars_cb)
        style_tab_v_box.addWidget(QLabel("选择 Qt 主题"))
        style_tab_v_box.addWidget(select_theme_combo)
        style_tab_v_box.addWidget(QLabel("选择柱体样式"))
        style_tab_v_box.addWidget(bar_style_combo)
        style_tab_container.setLayout(style_tab_v_box)
        settings_toolbox.addItem(style_tab_container, "样式")

        # 第三个标签页 - 用于隐藏/显示不同系列以及更改项目查看和选择方式的控件
        second_series_cb = QCheckBox("显示第二个系列")
        second_series_cb.setChecked(True)
        second_series_cb.stateChanged.connect(self.modifier.showOrHideSeries)

        third_series_cb = QCheckBox("显示第三个系列")
        third_series_cb.setChecked(True)
        third_series_cb.stateChanged.connect(self.modifier.showOrHideSeries)

        # 用于更改柱状图中项目选择方式的 QComboBox
        selection_mode_combo = QComboBox()
        selection_mode_combo.addItem("无", QAbstract3DGraph.SelectionNone)
        selection_mode_combo.addItem("柱体", QAbstract3DGraph.SelectionItem)
        selection_mode_combo.addItem("行", QAbstract3DGraph.SelectionRow)
        selection_mode_combo.addItem("列", QAbstract3DGraph.SelectionColumn)
        selection_mode_combo.addItem("项目、行、列", QAbstract3DGraph.SelectionItemRowAndColumn)
        selection_mode_combo.setCurrentIndex(1)
        selection_mode_combo.currentIndexChanged.connect(self.modifier.changeSelectionStyle)

        # 用于选择要查看的年份的 QComboBox
        select_year_combo = QComboBox()
        select_year_combo.addItems(self.years)
        select_year_combo.addItem("所有年份")
        select_year_combo.setCurrentIndex(len(self.years))
        select_year_combo.currentIndexChanged.connect(self.modifier.selectYears)

        # 用于选择要查看的月份的 QComboBox
        select_month_combo = QComboBox()
        select_month_combo.addItems(self.months)
        select_month_combo.addItem("所有月份")
        select_month_combo.setCurrentIndex(len(self.months))
        select_month_combo.currentIndexChanged.connect(self.modifier.selectMonths)

        # 选择标签页（第三个标签页）的布局
        selection_tab_container = QWidget()
        selection_tab_v_box = QVBoxLayout()
        selection_tab_v_box.addWidget(second_series_cb)
        selection_tab_v_box.addWidget(third_series_cb)
        selection_tab_v_box.addWidget(QLabel("选择选择模式"))
        selection_tab_v_box.addWidget(selection_mode_combo)
        selection_tab_v_box.addWidget(QLabel("选择年份"))
        selection_tab_v_box.addWidget(select_year_combo)
        selection_tab_v_box.addWidget(QLabel("选择月份"))
        selection_tab_v_box.addWidget(select_month_combo)
        selection_tab_container.setLayout(selection_tab_v_box)
        settings_toolbox.addItem(selection_tab_container, "选择")

        # 设置设置工具箱的布局
        settings_v_box = QVBoxLayout()
        settings_v_box.addWidget(settings_toolbox, 0, Qt.AlignTop)
        main_h_box.addLayout(graph_v_box)
        main_h_box.addLayout(settings_v_box)
        main_widget = QWidget()
        main_widget.setLayout(main_h_box)
        self.setCentralWidget(main_widget)

    def loadCSVFile(self, file_name):
        """加载 CSV 文件。将数据作为 numpy 数组返回。"""
        with open(file_name, "r") as csv_f:
            reader = csv.reader(csv_f)
            header_labels = next(reader)
            data = np.array(list(reader))
            return data
```

## 主程序入口

```python
if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setStyleSheet(style_sheet)
    window = SimpleBarGraph()
    sys.exit(app.exec_())
```

清单 6-2
3D 数据可视化 GUI 的代码

3D 数据可视化应用的界面如图 6-3 所示。

### 说明

对于本项目，我们还需要包含几个用于调整图表参数的小部件类，包括`QSlider`、`QComboBox`、`QPushButton`和`QCheckBox`；`QToolBox`用于创建一个容器，将这些小部件排列在窗口侧边。

与创建`Q3DBars`图表相关的类以及一些新类都包含在内。`QAbstract3DSeries`是所有 3D 系列类型的基类，而`QAbstract3DGraph`则提供图表的窗口和渲染过程。`Q3DTheme`用于设置图表的视觉外观和参数。

`style_sheet`用于在选中或未选中时更改`QToolBox`小部件选项卡的外观。

#### 创建多个系列

我们先来看一下`setupWindow()`函数。与示例 6.1 一样，我们首先加载 CSV 数据，但这次是针对`data_files`列表中的三个文件路径。每个文件包含美国不同城市从 1990 年到 2000 年的温度数据。数据示例如表 6-2 所示。

对于清单 6-2 中的每个文件，都会根据文件路径创建一个名称，并将其用作`temperature_data`字典中的键：

```
for f in data_files:
    # 每个城市存储在 data_name 中的字典键
    data_name = f.split("_")[0] + "_data"
    data = self.loadCSVFile("files/" + f)
```

从 NumPy 数组`data`中为每个城市选取`years`和`monthly_temps`的数据。`years`用于图表中的标签；在遍历`for`循环时，`monthly_temps`包含当前城市的值。这些值通过以下方式分配给清单 6-2 中`temperature_date`字典的当前城市`data_name`：

```
temperature_data[data_name] = monthly_temps
```

遍历`for`循环后，`temperature_data`将包含三个键：`LasVegas_data`、`Spokane_data`和`Richmond_data`。每个键还将包含`monthly_temps`的值作为其对应的值，每行 12 个项目（月份），共 11 行（年份，1990–2000）。

现在我们可以创建`Q3DBars`实例并设置场景的相机预设。对于每个城市，我们还需要创建一个`QBarDataItem`对象列表。以下来自清单 6-2 的代码从`LasVegas_data`创建数据项：

```
vegas_data_items = []
for row in temperature_data["LasVegas_data"]:
    vegas_data_items.append([QBarDataItem(value) for value in row])
```

还为每个城市创建了一个`QBar3DSeries`对象。我们来看看清单 6-2 中拉斯维加斯的系列`vegas_series`。其他系列以类似方式设置：

```
vegas_series = QBar3DSeries()
vegas_series.dataProxy().addRows(vegas_data_items)
# 设置行和列标签
vegas_series.dataProxy().setRowLabels(self.years)
vegas_series.dataProxy().setColumnLabels(self.months)
```

数据代理用于将`QBarDataItem`的行添加到系列中。由于我们没有为`richmond_series`和`spokane_series`显式定义行和列轴，因此行和列的值取自第一个添加的系列。`temperature_axis`的设置方式与示例 6.1 相同。在清单 6-2 中，还使用`setItemLabelFormat()`函数为每个系列创建了项目标签。然后将这三个系列添加到`bar_graph`中：

```
bar_graph.setPrimarySeries(vegas_series)
bar_graph.addSeries(spokane_series)
bar_graph.addSeries(richmond_series)
```

注意`setPrimarySeries()`是如何用于`vegas_series`的。图表的主系列决定了行和列轴的标签。

此外，为了在窗口中放置 3D 图表，我们需要使用`createWindowContainer()`为`Q3DBars`创建一个`QWidget`包装器（因为它继承自 QWindow），从而使其能够放置在基于 QWidget 的应用程序中。

#### 设置 QToolBox

此应用程序由两个主要部分组成：图表和工具箱，工具箱容纳用于与图表中项目交互的小部件。`QToolBox`实例`settings_toolbox`是一个包含三个选项卡的列，用于对修改图表和系列属性的不同小部件进行分类。每个选项卡都有一个索引位置，可以通过`setCurrentIndex()`设置。

当应用程序启动时，用户将看到“视图”选项卡（如图 6-4 左侧所示）。在这里，他们可以使用两个滑块水平或垂直旋转图表，或单击`camera_view_button`循环浏览多个相机预设。选项卡中的小部件排列在`QVBoxLayout`中，并放置在`container QWidget`内。此步骤在以下来自清单 6-2 的代码中显示：

![../images/499411_1_En_6_Chapter/499411_1_En_6_Fig4_HTML.jpg](img/499411_1_En_6_Fig4_HTML.jpg)

图 6-4

工具箱中的三个选项卡：视图选项卡（左）、样式选项卡（中）和选择选项卡（右）

```
view_tab_container.setLayout(view_tab_v_box)
settings_toolbox.addItem(view_tab_container, "View")
```

下一个选项卡“样式”如图 6-4 中间图像所示。该选项卡包含用于显示图表背景或网格以及平滑柱形的`QCheckBox`小部件。`QComboBox`小部件用于选择不同的内置视觉主题，或选择不同的形状来描绘数据项（柱形、金字塔形、圆柱形或球形）。还有其他形状未包含在此项目中。

最后，图 6-4 右侧的图像显示了“选择”选项卡。在这里，用户可以使用`QCheckBox`隐藏或显示次要系列（里士满和斯波坎数据集）。三个`QComboBox`小部件允许选择如何选择图表中的数据项，以及显示特定年份或月份。在柱形图中选中的项目将以不同颜色突出显示。在此应用程序中，用户可以选择单个项目或整行、整列或两者。还有许多其他选择选项未包含在内。

所有这些小部件都连接到不同的信号，我们将在下一节中研究这些信号。

#### 使用控件调整属性

`GraphModifier` 类继承自 `QObject`，用于更新条形图及不同的序列，并通过 `pyqtSignal` 创建一些自定义信号。该类的实例 `modifier` 在 `SimpleBarGraph` 的 `setupWindow()` 函数中实例化。

以下列出了 `settings_toolbox` 中的 13 个不同控件、它们发射的信号，以及它们在 `GraphModifier` 类中所连接槽函数的相关信息：

*   `bar_style_combo` – 当选择不同的条形样式时，触发 `changeBarStyle()` 槽函数。使用 Python 函数 `isinstance()` 检查来自 `sender()` 的 `combobox` 对象是否为 `QComboBox` 类型。获取所选 `style` 的 `itemData()`，并为所有序列设置网格样式。

*   `second_series_cb` – 当状态改变时，调用 `showOrHideSeries()`。检查复选框的状态及其文本，以确定显示或隐藏哪个序列。

*   `third_series_cb` – 与 `second_series_cb` 相同。

*   `selection_mode_combo` – 当组合框的索引改变时，调用 `changeSelectionStyle()`，并使用 `isinstance()` 检查来自 `sender()` 的 `combo_box` 对象是否为 `QComboBox` 的成员。使用 `itemData()` 确定图形的 `selection_style`。

*   `horizontal_rotation_slider` – 当用户移动滑块并改变数值时发射信号。连接到 `rotateHorizontal()`。使用 `setCameraPosition()` 函数水平旋转场景的相机。

*   `vertical_rotation_slider` – 类似于 `horizontal_rotation_slider`。调用 `rotateVertical()` 并垂直旋转相机。

*   `camera_view_button` – 点击时，连接到 `changeCameraView()` 槽函数。循环切换不同的相机预设。每个预设关联一个整数值，1 代表 `CameraPresetFrontLow`，23 代表 `CameraPresetDirectlyBelow`。

*   `show_background_cb` – 选中时，在 `showOrHideBackground()` 槽函数中将 `setBackgroundEnabled()` 设置为 `True`。

*   `show_grid_cb` – 选中时，在 `showOrHideGrid()` 槽函数中将 `setGridEnabled()` 设置为 `True`。

*   `smooth_bars_cb` – 选中时，连接到 `smoothenBars()`。对于图形中的所有序列，使用 `setMeshSmooth()` 平滑条形形状。

*   `select_theme_combo` – 当选择新项目时发射信号。连接到 `changeTheme()`，并使用 `setType()` 更新主题。图 6-5 展示了其中一种不同的主题。此外，更改主题会重置图形的设置。发射自定义的 `background_selected()` 和 `grid_selected()` 信号以更新相应的 `QCheckBox`。

![../images/499411_1_En_6_Chapter/499411_1_En_6_Fig5_HTML.jpg](img/499411_1_En_6_Fig5_HTML.jpg)

图 6-5

选择内置主题以表示图形中不同序列的示例

隐藏次要序列并更改选择模式的示例如图 6-6 所示。

![../images/499411_1_En_6_Chapter/499411_1_En_6_Fig6_HTML.jpg](img/499411_1_En_6_Fig6_HTML.jpg)

图 6-6

隐藏 Spokane 和 Richmond 数据集的序列并更改选择模式的示例

*   `select_year_combo` – 如果当前索引改变，则调用 `selectYears()` 槽函数。首先检查用户是否选择了“所有年份”选项。使用 `setRange()` 设置图形的坐标轴。

*   `select_month_combo` – 当索引改变时发射信号，并调用 `selectMonths()` 槽函数。选择月份的过程与 `select_year_combo` 类似。

图 6-7 显示了使用 `select_year_combo` 控件选择 1997 年的结果。

![../images/499411_1_En_6_Chapter/499411_1_En_6_Fig7_HTML.jpg](img/499411_1_En_6_Fig7_HTML.jpg)

图 6-7

显示单一年份（1997 年）及全部 12 个月的数据

最后，用户还可以同时使用 `select_year_combo` 和 `select_month_combo` 控件，精确定位到特定年份的特定月份。这在图 6-8 中进行了演示。

![../images/499411_1_En_6_Chapter/499411_1_En_6_Fig8_HTML.jpg](img/499411_1_En_6_Fig8_HTML.jpg)

图 6-8

显示 1997 年 9 月所有三个序列的数据

还有许多其他可以调整的功能，例如标签的字体样式或大小，或者场景中的阴影质量。

## 总结

在我们所处的世界中，与底层数据进行交互和可视化的选项数不胜数。在前面的章节中，我们探讨了创建图形用户界面（GUI）以与二维数据集、数据库以及图像和视频格式进行交互的方法。然而，使用二维图表、表格和图像显示的数据，会失去三维环境所能提供的交互性。

使用 PyQt，您可以通过三维条形图、散点图和曲面图来显示数据。这些工具从一开始就具有动态性和交互性，并且可以通过 PyQt 的控件以及信号与槽机制进一步加以利用。本章中的示例演示了如何使用 PyQt 类创建三维条形图，来可视化全球不同城市的气候数据。

在第 7 章中，您将了解用于跨网络访问和共享数据的 PyQt 网络类。

脚注 1   2   3