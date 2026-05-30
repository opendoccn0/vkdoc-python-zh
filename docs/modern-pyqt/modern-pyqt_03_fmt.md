# 3. 数据可视化与分析

除非你在过去几十年里与世隔绝，否则你一定知道收集和理解数据变得多么重要。**数据科学**（一门致力于从数据中提取知识和模式的研究领域）的发展，正不断扩展其影响力并渗透到大多数其他行业中。

我们的世界不断为数据找到新的用途，从互联网搜索算法到产品推荐、图像和语音识别等等。我们可以通过研究和理解数据来创建的应用程序似乎是无穷无尽的。然而，数据通常不会以精美的包装形式呈现。如果未经组织和可视化呈现，数据通常是非结构化的，并且人类大脑难以理解。

**数据可视化**使我们能够看到以视觉形式呈现的数据，帮助我们洞察信息中的模式，并基于此做出有效的决策。当通过图表、表格和图形以图形方式查看时，这个过程使人类更容易辨别变量之间的关系。目前已有几种可用于处理数据的编程语言，包括 Python、Java、SQL 和 R。

在本章中，我们将探讨 PyQt 提供的一些用于创建 2D 图表以可视化和分析数据的工具。虽然本章涵盖了一些基本的数据可视化概念，但主要目的是作为使用 PyQt 进行数据可视化 GUI 开发的入门介绍。本章涵盖的一些主题包括：

*   了解并安装用于创建 2D 图表的 `PyQtChart` 模块

*   使用公共数据集创建各种用于数据可视化的 GUI

*   了解修改图表外观的各种技术

*   利用 `PyQtChart` 类执行线性回归

*   了解另外两个常用于 Python 数据科学的库——NumPy 和 Matplotlib

*   构建一个结合 PyQt 和 Matplotlib 的数据可视化 GUI

在继续创建图表之前，理解收集、处理、可视化和分析数据所需的步骤非常重要。

## 数据分析步骤

**数据分析**是收集、清理、整理和建模数据的过程，目的是发现可用于决策过程的有用信息。数据可视化只是整个操作的一部分。

目前已经存在许多用于处理、可视化和操作数据，以及分析数据集之间相关性的数据分析工具。数据分析的一般过程如图 3-1 所示。虽然单个项目的过程通常是周期性的，但诸如数据量不足或数据处理不正确等问题，可能会导致研究人员重复之前的步骤。

![../images/499411_1_En_3_Chapter/499411_1_En_3_Fig1_HTML.jpg](img/499411_1_En_3_Fig1_HTML.jpg)

图 3-1 数据分析过程示意图

不同的文献可能以略微不同的方式看待构建数据分析项目的过程，但一般过程如下：

*   **设计数据问题** – 确定收集数据的目的和参数。决定您的项目要解决什么问题，需要哪种类型的数据，并确定可能的数据收集来源。

*   **数据收集** – 根据上一步设定的指导原则收集信息。可能的数据来源包括数据库或从网站抓取。

*   **数据处理与清理** – 此步骤包括组织、管理和存储您的数据。处理后，您可以开始通过删除空格、重复项或错误来清理数据。

*   **数据分析** – 数据清理完毕后，您可以开始探索数据，并测试不同的分析和可视化技术，以寻找模式并提出新问题，从而更好地理解底层数据。可能还需要不同的统计技术来识别数据中的关系。您可能还需要返回之前的步骤以进行进一步的数据收集或清理。

*   **数据评估** – 进一步深入数据，以回答特定于您的问题。评估您的预测模型并确保结果准确。

*   **报告结果** – 向他人传达和展示分析结果。这可能涉及使用数据可视化技术来帮助他人看到数据中的关系。在许多情况下，此步骤还可能涉及部署您的模型供他人使用。项目完成后，返回设计新的数据问题。

在对数据分析过程有了基本了解之后，让我们继续前进，开始了解如何使用 PyQt 来帮助我们可视化自己的数据集。

## PyQtChart 模块

Qt 库包含一个用于创建图表的广泛库——Qt Chart。**PyQtChart** 模块是一组 Python 绑定，允许您将 2D 图表无缝集成到您的 Python 程序中。使用 `PyQtChart`，您可以创建可定制且交互式的数据可视化 GUI。图表和图形是使用 Qt 图形视图框架创建的，使开发人员能够包含动画、集成交互元素并创建动态绘图。

在本章的后续部分中，您将了解如何安装 `PyQtChart` 模块，然后开始构建用于处理数据的界面。

> **注意**
> 如果您对 3D 数据可视化感兴趣，PyQt 还包含一组用于 Qt 数据可视化库的绑定，我们将在第 6 章中探讨。

有关 Riverbank Computing 的 `PyQtChart` 模块的更多信息，请查看 [`https://riverbankcomputing.com/software/pyqtchart`](https://riverbankcomputing.com/software/pyqtchart)。

如果您想了解更多关于 Qt 公司的 Qt Chart 库的信息，或者想了解一些使用 Qt Chart 的其他方法示例，请查看 [`https://doc.qt.io/qt-5/qtcharts-index.html`](https://doc.qt.io/qt-5/qtcharts-index.html)。

### 图表类型概览

`PyQtChart` 提供了许多易于使用的类来构建图表。在创建以数据为中心的应用程序时，可以使用 `QChart` 类来显示不同类型的信息，这些信息通过采用表 3-1 中列出的不同图表类型之一来呈现。

每种图表类型都继承自众多 `QAbstractSeries` 派生类之一。一旦数据被添加到系列类实例中，就可以使用 `QChart` 对数据进行可视化。不同类型的系列可以显示在同一个图表中。当使用数据集时，您还可以考虑使用模型映射器类（例如 `QDataWidgetMapper`）作为数据源来创建可编辑的图表。

表 3-1 PyQtChart 模块的图表类型。创建不同图表类型所需的类也包含在表中

| 图表类型 | 描述 | PyQtChart 类 |
| --- | --- | --- |
| 面积图 | 基于折线图，线条下方的区域被填充。用于强调组间差异的规模。 | `QAreaSeries`；线条之间的边界由 `QLineSeries` 创建。 |
| 柱状图 | 使用水平或垂直的条形表示数据。也可以创建水平或堆叠柱状图。用于比较离散值。 | 使用 `QBarSet` 创建一组条形；然后使用 `QBarSeries`、`QBarHorizontalSeries` 或 `QStackedBarSeries`。 |
| 箱线图 | 将数据表示为带有须线的四分位数（箱须图），以可视化数据值中的变异和异常值。 | 使用 `QBoxSet` 创建单个箱须图项，然后使用 `QBoxPlotSeries`。 |
| 蜡烛图 | 将数据表示为箱体，箱体的尾部描绘数据中的高点和低点波动。通常用于金融图表。 | 使用 `QCandlestickSet` 创建蜡烛，然后使用 `QCandlestickSeries`。 |
| 折线图、样条图 | 将数据表示为一系列由线条连接的数据点。用于比较连续值。 | `QLineSeries`、`QSplineSeries`。 |
| 散点图 | 将数据显示为点的集合。用于显示两个变量之间是否存在关系。 | `QScatterSeries`。 |
| 饼图 | 将数据表示为分成若干扇区的饼。用于显示每个部分相对于总值的份额。 | `QPieSeries`；使用 `QPieSlice` 添加扇区。 |
| 极坐标图 | 在圆形图中显示数据，其中系列由从中心开始的闭合曲线表示。数据点的位置基于到极点（中心）的径向距离和角度。 | 使用 `QPolarChart`，它继承自 `QChart`，并支持折线、样条和散点系列。 |

有关不同图表类型的更多信息，请访问 [`https://doc.qt.io/qt-5/qtcharts-overview.html`](https://doc.qt.io/qt-5/qtcharts-overview.html)。

### 安装 PyQtChart

PyQt 框架有许多附加组件，这些组件在安装 PyQt5 时不会同时安装。用于可视化 2D 数据的 `PyQtChart` 恰好是其中之一，幸运的是，安装该模块非常简单。

要从 PyPI 仓库获取 `PyQtChart` 模块，请打开计算机的 shell 并输入

```
$ pip3 install PyQtChart
```

安装完成后，通过在命令行中输入 `python3` 进入 Python shell。然后输入

```
>>> import PyQt5.QtChart
```

如果没有出现错误，那么您就可以开始在您自己的应用程序中使用 PyQt 的 `PyQtChart` 模块了。

## 示例 3.1：创建一个简单图表

首先，我们将了解如何使用 `PyQtChart` 模块创建一个简单的折线图，如图 3-2 所示。折线图对于可视化一个变量（在垂直 y 轴上表示，称为因变量）如何随另一个变量（在水平 x 轴上表示，称为自变量）变化非常有用。折线图非常适合描绘通常与时间相关的连续值。通过观察任何给定线段线条的斜率，用户可以了解数据趋势的方向。

通过本示例，您将了解如何：

*   使用 `QChart` 和 `QChartView` 创建一个简单的图表。

*   将数据添加到`PyQtChart`系列中，即`QLineSeries`。

*   设置图表的轴、图例和其他与图表相关的功能。

*   从 CSV 格式的文件加载真实数据以进行数据可视化。

只需对清单 3-1 中的程序进行少量修改，例如文件名的路径、为自变量和因变量选择的列以及轴中显示的值，本示例即可快速适应您自己的数据可视化项目。

### 快速浏览数据集

与其为本章节中的示例创建合成数据，更好的方法可能是实际展示如何收集和利用公共数据集进行数据可视化。使用 PyQtChart 设置和查看数据的分步过程将在本示例的“说明”部分中介绍。

在开始创建图表之前，您需要决定要使用哪种图表类型。数据将以**系列**的形式表示——一组相关的数据项。您可以将系列视为从数据集中选择的一列。在本示例中，我们将使用`QLineSeries`类来表示我们的数据系列。

让我们看看我们将使用 PyQt 可视化的数据，如表 3-2 所示。政府能够通过公共支出来支付发展项目、教育、医疗保健、基础设施以及其他商品和服务。对于像瑞典这样的早期工业化国家，其公共支出占 GDP 的一部分用于社会支出，^(⁵) 并且支出金额随着时间的推移而增加。20 世纪末的快速增长可能与教育和医疗保健资金的投入强度有关。

注意

本章的数据集可以在 GitHub 上“引言”部分的链接中找到。

表 3-2

`social_spending_sweden.csv`文件中的标题行和前五行。每个国家的代码列包含在原始数据集中

| 实体 | 代码 | 年份 | 社会支出占 GDP 百分比(%) |
| --- | --- | --- | --- |
| 瑞典 | SWE | 1880 | 0.72 |
| 瑞典 | SWE | 1890 | 0.85 |
| 瑞典 | SWE | 1900 | 0.85 |
| 瑞典 | SWE | 1910 | 1.03 |
| 瑞典 | SWE | 1920 | 1.14 |

公共社会支出随时间增加的趋势既可以在表 3-2 的数据中看到，也可以在图 3-2 的折线图中看到。年份列中的值将作为自变量，社会支出占 GDP 百分比(%)列中的值将作为我们图表的因变量。

![../images/499411_1_En_3_Chapter/499411_1_En_3_Fig2_HTML.jpg](img/499411_1_En_3_Fig2_HTML.jpg)

图 3-2

一个简单的折线图，显示了 1880 年至 2016 年瑞典公共社会支出的增长情况

要了解如何根据实际数据集创建图 3-2 中所示的图表，请按照清单 3-1 和“说明”部分进行操作。

```python
# simple_line_chart.py
# 导入必要的模块
import sys, csv
from PyQt5.QtWidgets import QApplication, QWidget, QVBoxLayout
from PyQt5.QtChart import QChart, QChartView, QLineSeries, QValueAxis
from PyQt5.QtCore import Qt
from PyQt5.QtGui import QPainter

class DisplayGraph(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并显示其内容。"""
        self.setMinimumSize(600, 400)
        self.setWindowTitle("示例 3.1 - 折线图示例")
        self.setupChart()
        self.show()

    def setupChart(self):
        """设置 GUI 的图形折线系列类型、图表实例、图表坐标轴和图表视图控件。"""
        # 从 CSV 文件中收集 x 和 y 数据值
        x_values, y_values = self.loadCSVFile()

        # 创建图表对象
        chart = QChart()
        chart.setTitle("瑞典公共社会支出占 GDP 的比重，1880 年至 2016 年")
        chart.setAnimationOptions(QChart.SeriesAnimations)
        chart.legend().hide() # 隐藏图表的图例

        line_series = QLineSeries() # 本例使用折线图
        # 循环遍历对应的 x 和 y 值，并将其添加到折线图中
        for value in range(0, self.row_count - 1):
            line_series.append(x_values[value], y_values[value])

        chart.addSeries(line_series) # 将折线系列添加到图表实例

        # 指定 x 轴和 y 轴的参数
        axis_x = QValueAxis()
        axis_x.setLabelFormat("%i")
        axis_x.setTickCount(10)
        axis_x.setRange(1880, 2016)
        chart.addAxis(axis_x, Qt.AlignBottom)
        line_series.attachAxis(axis_x)

        axis_y = QValueAxis()
        axis_y.setLabelFormat("%i" + "%")
        axis_y.setRange(0, 40)
        chart.addAxis(axis_y, Qt.AlignLeft)
        line_series.attachAxis(axis_y)

        # 创建用于显示图表的 QChartView 对象
        chart_view = QChartView(chart)
        chart_view.setRenderHint(QPainter.Antialiasing)

        # 创建布局并为窗口设置布局
        v_box = QVBoxLayout()
        v_box.addWidget(chart_view)
        self.setLayout(v_box)

    def loadCSVFile(self):
        """从 CSV 文件加载折线图数据。
        选择 x 和 y 值并将其存储到 Python 列表对象中。
        返回 x_values 和 y_values 列表。"""
        x_values, y_values = [], []
        file_name = "files/social_spending_sweden.csv "
        with open(file_name, "r") as csv_f:
            reader = csv.reader(csv_f)
            header_labels = next(reader) # 跳过标题行
            for row in reader:
                x = int(row[2])
                x_values.append(x)
                y = float(row[3])
                y_values.append(y)

        # 统计 CSV 文件中的行数。将读取器的当前位置重置回文件开头
        csv_f.seek(0)
        self.row_count = len(list(reader))

        return x_values, y_values

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = DisplayGraph()
    sys.exit(app.exec_())
```

清单 3-1

在 PyQt 中绘制简单折线图的代码

这个简单示例的 GUI 如图 3-2 所示。

### 说明

对于这个程序，我们首先导入创建 GUI 所需的 Python 和 PyQt 类，包括`sys`、`QApplication`、`QWidget`、一个布局类（本例中为`QVBoxLayout`）和`Qt`。除了这些类，我们还需要导入`csv`来处理 CSV 数据文件。

`QtChart`模块包含了创建二维图表和图形所需的所有类。让我们导入`QChart`和`QChartView`。`QChart`类负责处理应用程序中使用的系列的图形表示，以及其他相关对象，包括坐标轴和图例。`QChartView`类是一个便捷类，也可以用作显示图表的独立控件。

根据应用程序的需求，你可以选择：

*   创建一个简单的`QChartView`对象。

*   创建一个`QChart`实例，并通过将图表添加到`QChartView`对象来显示数据。

*   创建一个继承自`QGraphicsWidget`的`QChart`，并在`QGraphicsScene`中显示图表。这样做的好处是提供了更多用于以图形方式修改应用程序的工具，但如果你只是想简单地可视化数据，可能就没必要了。

我们将使用`QLineSeries`来创建折线系列，并使用`QValueAxis`来操作图表的坐标轴。`QPainter`是用于绘制 PyQt 对象的类。

导入所需的类后，我们现在可以在`DisplayGraph`类中开始初始化应用程序的窗口。

#### 创建图表

使用`QChart`可视化数据的一般过程如下：

1.  创建一个`QChart`对象。

2.  实例化系列（例如 `QLineSeries` 或 `QSplineSeries`），用于在图表中可视化数据，并将数据添加到系列中。

3.  将系列添加到图表实例。

4.  指定图表坐标轴的参数。这可以通过使用 `createDefaultAxes()` 方法（如示例 3.2 所示）或显式声明边界来完成。

5.  创建一个视图来显示图表，例如 `QChartView` 或 `QGraphicsScene`。

在 `setupChart()` 函数中，我们首先从 CSV 文件加载数据点。我们将在本节后面介绍 `loadCSVFile()` 函数的工作原理。完成此步骤后，创建 `chart` 对象。使用 `setTitle()` 创建图表的标题。由于 `QChart` 继承自 Qt 的图形类，你可以将动画整合到图表中。使用 `setAnimationOptions()` 函数来使用内置动画。

图例是图表中的一个区域，用于解释图表中不同的符号、标记和其他图形元素。在 PyQt 中，图例是一个可以被图表引用的对象。实现这一点的最简单方法是像下面这行代码一样调用对图例的引用：

```
chart.legend().setAlignment(Qt.AlignRight)
```

这会将图例放置在图表的右侧。`QLegend` 类还包括用于设置颜色、标记形状、边框样式等其他方法。

下一步是为图表类型创建系列，并使用 `append()` 添加点，如清单 3-2 所示。

```
line_series = QLineSeries()
line_series.append(1, 2)
line_series.append(3, -3)
清单 3-2
向系列添加点
```

添加大量点的最快方法是使用 `for` 循环。将所有点追加到系列后，你可以使用 `addSeries()` 将系列添加到清单 3-1 中的图表：

```
chart.addSeries(line_series)
```

项目 3.1 向你展示了如何向单个图表添加多个系列。添加系列后，你现在可以创建坐标轴了。提供了几个不同的类用于创建坐标轴，包括用于数值、类别、条形类别、日期和时间以及对数值的类。以下代码演示了如何在清单 3-1 中创建 x 轴。y 轴以类似方式设置：

```
axis_x = QValueAxis() # 创建数值轴实例
axis_x.setLabelFormat("%i") # 显示整数值
axis_x.setTickCount(10) # 绘制的网格线数量
axis_x.setRange(1880, 2016) # 设置坐标轴范围
chart.addAxis(axis_x, Qt.AlignBottom) # 将坐标轴添加到图表
line_series.attachAxis(axis_x) # 将坐标轴附加到系列
```

最后一步是创建 `QChartView` 对象，以便我们可以查看图表，并将视图控件添加到布局中：

```
chart_view = QChartView(chart) # 将图表添加到视图
```

#### 从 CSV 文件加载数据

我们在第 1 章中简要介绍了如何将 PyQt 表格中存储的信息写入 CSV 格式的文件。在本例中，你将看到如何使用 `reader()` 函数从文件中读取信息。

使用 `reader()`，你可以遍历文件中的各行。对于此应用程序，我们需要某种方法来为自变量和因变量选择特定列，然后将这些值存储到列表中。在遍历文件内容时，可以通过指定列的索引值来选择特定列：

```
for row in reader: # 遍历文件中的每一行
# 查看第三列中的项目；索引从 0 开始
x = int(row[2])
```

`csv` 模块还包含用于使用 Python 字典处理文件信息的类——`DictReader` 和 `DictWriter`。如果你选择使用这两种方法中的任何一种，则需要指定列的标题值，而不是索引值。

注意

本章中的数据已经过清理，以满足示例的需求。因此，从文件读取数据时不会执行空值或缺失值检查，以便将更多精力集中在创建 GUI 应用程序上。

有关在 Python 中处理 CSV 文件的更多信息，请访问 [`https://docs.python.org/3/library/csv.html`](https://docs.python.org/3/library/csv.html)。

## 项目 3.1：数据可视化 GUI

现在我们已经了解了如何使用 `QChart` 可视化单个数据系列，接下来可以继续在同一图表上可视化多个系列。本项目如图 3-3 所示，将基于你在示例 3.1 中学到的知识，进一步向你展示 PyQtChart 的更多可能性。

在单个图表中绘制多条线有助于比较不同系列之间的趋势。对于此应用程序，你将：

*   在单个 `QChart` 实例中绘制多个系列。

*   学习如何使用不同的内置 Qt 主题和样式来自定义图表的外观。

*   了解如何使用 Qt 的模型/视图框架在表格中可视化数据。

*   了解如何子类化 `QChartView` 以实现滚动和拖拽功能。

本节中的程序演示了如何开始构建你自己的应用程序，以满足用户的数据可视化需求。

### 数据集速览

本项目使用与示例 3.1 相同的数据源，并同样侧重于研究公共社会支出与时间之间的关系。不过，此应用程序还可视化了多个不同国家的信息。

![../images/499411_1_En_3_Chapter/499411_1_En_3_Fig3_HTML.jpg](img/499411_1_En_3_Fig3_HTML.jpg)

图 3-3

用于在同一图表中可视化多个数据系列的 GUI 应用程序。左侧的停靠窗口部件包含用于更改图表不同视觉参数的控件，以及一个用于查看不同系列数值的表格

表 3-3 展示了数据文件中列出的几个不同国家的示例。我们将使用 `Entity`、`Year` 和 `SocialExpenditureGDP(%)` 列。`Entity` 列中的值将用于区分不同的线系列以及图表图例中的标签。

表 3-3

来自 `social_spending_simplified.csv` 的示例数据，显示了标题行和五个随机选择的行。表中的“行值”仅作为在 CSV 文件中定位该行的参考

| 行值 | 实体 | 代码 | 年份 | 社会支出占 GDP 百分比(%) |

| --- | --- | --- | --- | --- |

| 12 | 澳大利亚 | AUS | 1964 | 5.976754619 |

| 48 | 加拿大 | CAN | 1963 | 8.290315209 |

| 114 | 法国 | FRA | 1978 | 19.45212529 |

| 201 | 日本 | JPN | 1900 | 0.17 |

| 281 | 英国 | GBR | 1965 | 11.0674075 |

让我们花点时间更好地理解 GUI 主窗口的不同组成部分。

## 数据可视化 GUI 解决方案

本项目的主要目标是演示如何将使用 PyQtChart 创建的图表集成到你的 GUI 应用程序中。该窗口包含一个 `QDockWidget`，其中包含各种用于修改图表外观和图表功能的 PyQt 控件^(⁶)。这些控件包括：

*   用于在窗口中选择不同 Qt 样式、动画样式和图例位置的 `QComboBox` 控件

*   用于打开和关闭抗锯齿功能的 `QCheckBox`

*   用于重置图表坐标轴的 `QPushButton`

*   用于显示与绘制的线系列相关的颜色编码数据的 `QTableView`

可以使用菜单栏隐藏或显示该停靠窗口部件。

在本项目中，你将看到如何为数据集中表示的每个不同国家创建不同的线系列。每个国家在图表中用不同的颜色表示。此外，与示例 3.1 类似，只需对清单 3-3 中的程序稍作修改，你也可以部署该应用程序来查看其他数据集。

# data_visualization.py

```python
# 导入必要的模块
import sys, csv, random
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QPushButton, QComboBox, QCheckBox, QFormLayout, QDockWidget, QTableView, QHeaderView, QGraphicsView)
from PyQt5.QtChart import QChart, QChartView, QLineSeries, QValueAxis
from PyQt5.QtCore import Qt
from PyQt5.QtGui import QPainter, QColor, QStandardItemModel, QStandardItem

class ChartView(QChartView):
    def __init__(self, chart):
        super().__init__(chart)
        self.chart = chart
        # 鼠标按下事件的起始位置
        self.start_pos = None

    def wheelEvent(self, event):
        """重新实现鼠标滚轮事件，用于缩放图表。"""
        zoom_factor = 1.0 # 控制缩放总量的简单方法
        scale_factor = 1.10 # 图表缩放比例
        if event.angleDelta().y() >= 120 and zoom_factor < 10.0:
            zoom_factor *= 1.2
            self.chart.zoom(scale_factor)
        elif event.angleDelta().y() <= -120 and zoom_factor > 0.5:
            zoom_factor *= 0.8
            self.chart.zoom(1 / scale_factor)

    def mousePressEvent(self, event):
        """如果按下鼠标按钮，更改鼠标光标并获取点击坐标。"""
        if event.button() == Qt.LeftButton:
            self.setDragMode(QGraphicsView.ScrollHandDrag)
            self.start_pos = event.pos()

    def mouseMoveEvent(self, event):
        """重新实现 `mouseMoveEvent`，使用户可以滚动图表区域。"""
        if (event.buttons() == Qt.LeftButton):
            delta = self.start_pos - event.pos()
            self.chart.scroll(delta.x(), -delta.y())
            self.start_pos = event.pos()

    def mouseReleaseEvent(self, event):
        self.setDragMode(QGraphicsView.NoDrag) # 不显示鼠标光标

class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并显示其内容。"""
        self.setMinimumSize(1200, 600)
        self.setWindowTitle("3.1 - 数据可视化图形界面")
        self.setupChart()
        self.setupToolsDockWidget()
        self.setupMenu()
        self.show()

    def setupChart(self):
        """设置图形界面的图表系列类型、图表实例、图表轴和图表视图控件。"""
        random.seed(50) # 为随机数创建种子
        # 创建模型实例并设置表头
        self.model = QStandardItemModel()
        self.model.setColumnCount(3)
        self.model.setHorizontalHeaderLabels(["年份", "社会支出占 GDP 百分比", "国家"])
        # 从 CSV 文件收集 x 和 y 数据值及标签
        xy_data_and_labels = self.loadCSVFile()
        # 创建 x、y 值和标签的独立列表
        x_values, y_values, labels = [], [], []
        # 将项目追加到相应列表
        for item in range(len(xy_data_and_labels)):
            x_values.append(xy_data_and_labels[item][0])
            y_values.append(xy_data_and_labels[item][1])
            labels.append(xy_data_and_labels[item][2])
        # 使用列表推导式从标签列表中移除所有重复项。
        # 此列表将用于创建图表图例中的标签。
        set_of_labels = []
        [set_of_labels.append(x) for x in labels if x not in set_of_labels]
        # 创建图表对象
        self.chart = QChart()
        self.chart.setTitle("公共社会支出占 GDP 比重，1880 年至 2016 年")
        self.chart.legend().hide() # 初始时隐藏图例
        # 指定 x 轴和 y 轴的参数
        self.axis_x = QValueAxis()
        self.axis_x.setLabelFormat("%i")
        self.axis_x.setTickCount(10)
        self.axis_x.setRange(1880, 2016)
        self.chart.addAxis(self.axis_x, Qt.AlignBottom)
        self.axis_y = QValueAxis()
        self.axis_y.setLabelFormat("%i" + "%")
        self.axis_y.setRange(0, 40)
        self.chart.addAxis(self.axis_y, Qt.AlignLeft)
        # 创建一个 Python 字典，将标签与各个折线系列关联起来
        series_dict = {}
        for label in set_of_labels:
            # 从数据创建标签并将其添加到 Python 字典
            series_label = 'series_{}'.format(label)
            series_dict[series_label] = label # 为每个折线系列创建标签值
        # 对于字典中的每个键，创建一个折线系列
        for keys in series_dict.keys():
            # 使用 `get()` 访问键对应的值
            label = series_dict.get(keys)
            # 创建折线系列实例并设置其名称和颜色值
            line_series = QLineSeries()
            line_series.setName(label)
            line_series.setColor(QColor(random.randint(10, 254), random.randint(10, 254), random.randint(10, 254)))
            # 将 x 和 y 坐标追加到系列
            for value in range(len(xy_data_and_labels)):
                if line_series.name() == xy_data_and_labels[value][2]:
                    line_series.append(x_values[value], y_values[value])
                    # 创建项目并添加到模型（用于在表格中显示）
                    items = [QStandardItem(str(item)) for item in xy_data_and_labels[value]]
                    color = line_series.pen().color()
                    for item in items:
                        item.setBackground(color)
                    self.model.insertRow(value, items)
            self.chart.addSeries(line_series)
            line_series.attachAxis(self.axis_x)
            line_series.attachAxis(self.axis_y)
        # 创建用于显示图表的 `ChartView` 对象
        self.chart_view = ChartView(self.chart)
        self.setCentralWidget(self.chart_view)

    def setupMenu(self):
        """创建一个简单的菜单来管理停靠控件。"""
        menu_bar = self.menuBar()
        menu_bar.setNativeMenuBar(False)
        # 创建视图菜单并添加动作
        view_menu = menu_bar.addMenu('视图')
        view_menu.addAction(self.toggle_dock_tools_act)

    def setupToolsDockWidget(self):
        """设置停靠控件，显示用于与图表交互的不同工具和主题。同时在一个表格视图对象中显示数据值。"""
        tools_dock = QDockWidget()
        tools_dock.setWindowTitle("工具")
        tools_dock.setMinimumWidth(400)
        tools_dock.setAllowedAreas(Qt.LeftDockWidgetArea | Qt.RightDockWidgetArea)
        # 为停靠控件区域创建控件
        themes_cb = QComboBox()
        themes_cb.addItems(["浅色", "蔚蓝色", "深色", "沙棕色", "NCS 蓝", "高对比度", "冰蓝色", "Qt"])
        themes_cb.currentTextChanged.connect(self.changeChartTheme)
        self.animations_cb = QComboBox()
        self.animations_cb.addItem("无动画", QChart.NoAnimation)
        self.animations_cb.addItem("网格动画", QChart.GridAxisAnimations)
        self.animations_cb.addItem("系列动画", QChart.SeriesAnimations)
        self.animations_cb.addItem("全部动画", QChart.AllAnimations)
        self.animations_cb.currentIndexChanged.connect(self.changeAnimations)
        self.legend_cb = QComboBox()
        self.legend_cb.addItem("无图例")
        self.legend_cb.addItem("左对齐", Qt.AlignLeft)
        self.legend_cb.addItem("顶部对齐", Qt.AlignTop)
        self.legend_cb.addItem("右对齐", Qt.AlignRight)
        self.legend_cb.addItem("底部对齐", Qt.AlignBottom)
        self.legend_cb.currentTextChanged.connect(self.changeLegend)
        self.antialiasing_check_box = QCheckBox()
        self.antialiasing_check_box.toggled.connect(self.toggleAntialiasing)
        reset_button = QPushButton("重置图表轴")
        reset_button.clicked.connect(self.resetChartZoom)
        # 创建表格视图并设置其模型
        data_table_view = QTableView()
        data_table_view.setModel(self.model)
        data_table_view.horizontalHeader().setSectionResizeMode(QHeaderView.Stretch)
        data_table_view.verticalHeader().setSectionResizeMode(QHeaderView.Stretch)
        dock_form = QFormLayout()
        dock_form.setAlignment(Qt.AlignTop)
        dock_form.addRow("主题:", themes_cb)
        dock_form.addRow("动画:", self.animations_cb)
        dock_form.addRow("图例:", self.legend_cb)
        dock_form.addRow("抗锯齿", self.antialiasing_check_box)
        dock_form.addRow(reset_button)
        dock_form.addRow(data_table_view)
        # 创建 `QWidget` 对象作为停靠控件的容器
        tools_container = QWidget()
        tools_container.setLayout(dock_form)
        tools_dock.setWidget(tools_container)
        self.addDockWidget(Qt.LeftDockWidgetArea, tools_dock)
        # 处理停靠控件的可见性
        self.toggle_dock_tools_act = tools_dock.toggleViewAction()

    def changeChartTheme(self, text):
        """更改图表主题的槽函数。图表主题由 Qt 库指定的数值表示。"""
        themes_dict = {"浅色": 0, "蔚蓝色": 1, "深色": 2, "沙棕色": 3, "NCS 蓝": 4, "高对比度": 5, "冰蓝色": 6, "Qt": 7}
        theme = themes_dict.get(text)
        if theme == 0:
            self.setupChart()
        else:
            self.chart.setTheme(theme)

    def changeAnimations(self):
        """更改图表动画样式的槽函数。"""
        animation = QChart.AnimationOptions(
            self.animations_cb.itemData(self.animations_cb.currentIndex()))
        self.chart.setAnimationOptions(animation)

    def changeLegend(self, text):
        """关闭图例或更改其位置的槽函数。"""
        alignment = self.legend_cb.itemData(self.legend_cb.currentIndex())
        if text == "无图例":
            self.chart.legend().hide()
        else:
            self.chart.legend().setAlignment(Qt.Alignment(alignment))
            self.chart.legend().show()

    def toggleAntialiasing(self, state):
        """如果 `self.antialiasing_check_box.isChecked()` 为 `True`，则开启抗锯齿。"""
        if state:
            self.chart_view.setRenderHint(QPainter.Antialiasing, on=True)
        else:
            self.chart_view.setRenderHint(QPainter.Antialiasing, on=False)

    def resetChartZoom(self):
        """重置图表和轴。"""
        self.chart.zoomReset()
        self.axis_x.setRange(1880, 2016)
        self.axis_y.setRange(0, 40)

    def loadCSVFile(self):
        """从 CSV 文件加载图表数据。
        选择并存储 x 和 y 值及标签到 Python 列表对象中。
        返回 `xy_data_and_labels` 列表。"""
        file_name = "files/social_spending_simplified.csv"
        with open(file_name, "r") as csv_f:
            reader = csv.reader(csv_f)
            header_labels = next(reader)
            row_values = [] # 存储当前行值
            xy_data_and_labels = [] # 存储所有值
            for i, row in enumerate(reader):
                x = int(row[2])
                y = float(row[3])
                label = row[0]
                row_values.append(x)
                row_values.append(y)
                row_values.append(label)
                # 将 `row_values` 添加到 `xy_data_and_labels`，然后重置 `row_values`
                xy_data_and_labels.append(row_values)
                row_values = []
        return xy_data_and_labels

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = MainWindow()
    sys.exit(app.exec_())
```

清单 3-3 数据可视化应用程序的代码

数据可视化 GUI 如图 3-3 所示。

### 说明

首先，让我们导入所需的 Python 和 PyQt5 模块。创建 GUI 窗口需要从`QtWidgets`中导入多个控件类。本应用程序中仅使用`QGraphicsView`在`QChartView`中显示拖动手柄，作为用户的视觉反馈。

导入`QTableView`是为了能够使用 Qt 的模型/视图范式，从模型`QStandardItemModel`中查看数据。如需复习，可参考第 1 章中“Qt 的模型/视图架构”一节。为了向模型添加项目，还需要从`QtGui`模块中导入`QStandardItem`。

#### 在 QChartView 中实现拖拽与滚动

在开始设置应用程序的主类以显示 GUI 窗口之前，我们先来看一下继承自`QChartView`的`ChartView`类。通过继承`QChartView`，我们可以修改该类的事件处理器，从而在窗口的`QChartView`区域专门实现拖拽和滚动功能。

在`ChartView`类的构造函数中，`chart`作为一个参数被包含进来，以便我们能够访问一些 QChart 类的函数，主要是`zoom()`和`scroll()`。在该类中，重新实现了以下事件：

*   `wheelEvent()` – 使用鼠标滚轮在图表上放大或缩小。控制用户可以在图表区域内滚动进入或退出的程度。`angleDelta()`表示滚轮旋转的角度，单位为八分之一度。由于大多数鼠标类型以 15 度为步长旋转，我们使用因子 120 来判断是否应进行缩放（即 120 单位 * 1/8 = 15 度）。根据滚轮的方向，图表的缩放基于`scale_factor`值。

*   `mousePressEvent()` – 向用户显示一个手形光标，表示拖拽已启用。

*   `mouseMoveEvent()` – 拖拽图表。使用`scroll()`在图表区域内移动。

*   `releaseMouseEvent()` – 一旦鼠标按钮释放，隐藏拖动手柄。

图 3-4 展示了在图表中拖拽和滚动的结果。您还可以创建动态图表，允许用户通过点击图表视图区域来添加或删除数值。

![../images/499411_1_En_3_Chapter/499411_1_En_3_Fig4_HTML.jpg](img/499411_1_En_3_Fig4_HTML.jpg)

图 3-4

图表视图中缩放和滚动的示例

#### 设置图表以显示多条折线序列

在继承自`QMainWindow`的`MainWindow`类中，我们设置将在 GUI 中显示的控件和其他参数。`setupChart()`函数用于创建`QStandardItemModel`实例以访问数据，调用`loadCSVFile()`加载数据，并设置`QChart`对象、多个`QLineSeries`实例以及用于显示数据的`QChartView`对象。

`loadCSVFile()`函数与示例 3.1 有几个显著的不同之处。首先，我们从每一行所需的数据存储在一个单独的列表`xy_data_and_labels`中。需要包含数据集中的标签，以便创建与每个国家相关的独立折线序列和图例标签。加载数据集后，我们将较大的列表分解为独立的`x_values`、`y_values`以及对应的国家`labels`。执行此步骤是为了提高清单 3-2 的可读性。

`set_of_labels`的目的有三：从数据集中创建将显示在图例中的标签；为每个标签创建独立的折线序列；以及使用`line_series.name()`根据标签将数据中的不同值与对应的折线序列匹配。

数据准备完成后，设置`chart`对象、创建坐标轴以及可视化数据的过程与示例 3.1 类似，只是这次我们还需要处理多条折线序列。对于`set_of_labels`中的每个标签，创建一个独立的`QLineSeries`实例，并使用`setName()`和`setColor()`为其指定特定的名称和颜色。

接下来，使用`for`循环遍历`xy_data_and_labels`中的项目。如果`name()`对应于`xy_data_and_labels`中索引`2`处的标签值，则将 x 和 y 坐标值追加到`line_series`中。同时，对于`line_series`中添加的每个`value`，创建一个由数据点和标签组成的`QStandardItem`，并使用`insertRow()`将相应的`items`添加到`model`中。每个`item`的颜色将与`line_series.pen().color()`相同，并通过`setBackground()`方法设置。

将点和标签添加到各自的`line_series`中，并将所有`items`添加到`model`后，将`line_series`添加到图表中，并使用`attachAxis()`将 x 和 y 轴附加到序列上。

遍历`series_dict`中的`keys`后，创建`QChartView`实例，并将`chart`作为参数传递。

#### 更改图表主题、动画及其他设置

用于更改`chart`主题、动画样式和图例位置、切换抗锯齿开关以及显示数据的工具，都位于`tools_dock QDockWidget`中。你可以使用`setAllowedAreas()`方法指定该停靠窗口在窗口中的放置位置。

停靠窗口内包含多个不同的小部件，具体如下：

*   `themes_cb` – 一个`QComboBox`，用于在`QtChart`预定义的不同主题间切换。通过`addItems()`向组合框添加项目。当选中某个项目时，会向`changeChartTheme()`槽发送信号。由于更改主题会覆盖之前对图表所做的自定义设置，因此当用户选择`Light`（默认）主题时，会通过调用`setupChart()`重新创建原始图表。图 3-5 展示了不同图表主题的一些示例。

    ![../images/499411_1_En_3_Chapter/499411_1_En_3_Fig5_HTML.jpg](img/499411_1_En_3_Fig5_HTML.jpg)

    图 3-5

    Qt 内置的几种不同图表主题示例。这些主题可以通过停靠窗口中的`QComboBox`在图形界面中更改。

*   `animations_cb` – 一个`QComboBox`，用于选择图表的动画样式。用户可以选择无动画、网格线动画、序列动画或两者皆有。通过`addItem()`函数指定要显示的字符串和`userData`来向组合框添加项目。`userData`指定了在组合框中选中该项目时要使用的`role`，例如`QChart.NoAnimation`。通过`itemData()`，我们可以检索该`role`并将正确的动画类型应用于图表。

*   `legend_cb` – 一个`QComboBox`，用于将图例对齐到图表的不同侧边，其设置方式与`animations_cb`类似。图 3-6 展示了一个示例。

    ![../images/499411_1_En_3_Chapter/499411_1_En_3_Fig6_HTML.jpg](img/499411_1_En_3_Fig6_HTML.jpg)

    图 3-6

    演示将图例对齐到图表左侧

*   `antialiasing_check_box` – 一个`QCheckBox`，用于根据小部件的`state`切换抗锯齿的开启或关闭。

*   `reset_button` – 一个`QPushButton`，当`clicked()`时调用`resetChartZoom()`槽，并通过`zoomReset()`将图表重置为其原始设置。同时，它还会重置`chart`的坐标轴。

*   `data_table_view` – 一个`QTableView`实例，用于显示表格数据。视图的`model`通过`setModel()`设置。

小部件通过`QFormLayout`排列在`tools_dock`中。可以通过`setupMenu()`创建的菜单栏来显示或隐藏该停靠窗口。

在本项目中，我们了解了如何创建同一类型的多个序列，并在单个图表中查看它们。接下来，我们将学习如何在一个图表中显示不同类型的序列。

### 示例 3.2：组合不同的图表类型

你可能会经常发现，单个图表或分布在多个视图中的几个图表，无法清晰地描绘两个变量之间的关系。在单个视图中组合两种甚至更多图表类型，有助于以不同方式分析数据，或直观地验证两个变量之间的关系。甚至可以将不同类型的数据组合到一个图表中。

根据你的需求，你可能会觉得混合搭配不同的图表类型（例如柱状图和折线图）是合适的。在接下来的示例（见代码清单 3-3）中，我们不仅会研究如何组合两种不同的图表类型，还会探讨如何使用统计方法来分析数据。

我们将使用一个不同的 PyQtChart 序列：`QScatterSeries`。散点图（或散点图）有助于可视化和检验两个变量之间的相关性。散点图中具有某种关系的数据点会沿着一条直线或曲线分布。数据点与这条线拟合得越紧密，它们的相关性就越强。散点图中的关系可以根据数据中呈现的模式进行分类。

重要的是要记住，仅仅观察到两个变量之间存在关系，并不意味着一个变量的变化导致了另一个变量的变化。可能还存在一些尚未考虑到的其他潜在因素，才是看似相关关系的真正原因。如果已经确定了相关性，你就可以开始使用分析技术（例如回归分析）来评估数据中变量之间的关系。

### 线性回归简介

统计方法通常应用于可视化数据，以分析和发现潜在的模式和趋势。一种常用的统计方法是`回归分析`。回归分析的目标是根据某些自变量来理解或预测因变量的值。

想象一下，取一组绘制的点，并在它们中间画一条线。这条线通常被称为`回归线`或`最佳拟合线`，它代表了自变量和因变量之间的关系，并且可以在一定的不确定性下，用于对新数据进行准确的预测。图 3-7 展示了一个最佳拟合线的示例。

出于本示例的目的，我们将使用一种基本的回归分析技术——`简单线性回归`，通过回归线来建立变量之间的因果关系。直线的方程表示为：

```
Y = a + bX
```

其中，`Y` 表示因变量的值，`a` 是 y 轴截距，`b` 是直线的斜率，`X` 表示自变量的值。使用数据集中的自变量和因变量，我们可以计算斜率和 y 轴截距的值，并绘制出最适合数据点的直线。然后，得到的方程可用于预测。

![../images/499411_1_En_3_Chapter/499411_1_En_3_Fig7_HTML.jpg](img/499411_1_En_3_Fig7_HTML.jpg)

图 3-7

散点图显示瑞典保险数据集中赔付额与索赔数的关系及最佳拟合线

#### 快速浏览数据集

瑞典汽车保险数据集^(⁷)研究了可能影响客户提出汽车保险索赔可能性的因素，以及在发生事故的情况下，潜在赔付金额的大小。

在本示例中，我们将绘制保险索赔数量与以瑞典克朗计的总赔付金额之间的关系。从图 3-7 可以明显看出，对于瑞典的不同地理区域，赔付金额随索赔数量线性增加。利用散点图中的数据点（表 3-4 列出了几行），我们可以绘制一条回归线，用于预测给定新索赔时的赔付金额。

表 3-4

`auto_insurance_sweden.csv` 文件的前五行。为避免过度绘制，所使用的数据并未包含原始数据集中的所有信息。此文件不包含标题行。

| x（索赔总数） | y（索赔总赔付额，单位：千瑞典克朗） |
| --- | --- |
| 108 | 392.5 |
| 19 | 46.2 |
| 13 | 15.7 |
| 124 | 422.2 |
| 40 | 119.4 |

这次，我们将使用一个非常有用的库 NumPy，将数据集整理成数组而不是 Python 列表。这将简化代码清单 3-3 中计算回归线所需的代码。

### 安装 NumPy

`NumPy` 是 Python 中广泛使用的科学计算包。该库允许你轻松地将数据格式化为数组，这些数组与 Python 列表有一些相似之处。然而，NumPy 数组是同质的，这使得管理和处理大量数据的任务更加快速。NumPy 还包含一些数学函数，用于与您创建的数组进行交互。更多关于 NumPy 的信息可以在 [`https://numpy.org`](https://numpy.org) 找到。

如果你的设备上尚未安装 NumPy，你可以从 PyPI 仓库下载 wheel 文件。要安装 NumPy，请在命令行中输入以下命令：

```
$ pip3 install numpy
```

接下来，让我们验证安装是否成功。你可以在 Python shell 中输入 `import numpy`，或者使用 `show` 命令：

```
$ pip3 show numpy
```

你也可以使用 `show` 来查看当前安装的 NumPy 版本。在撰写本文时，当前版本是 1.19。升级到当前版本的 NumPy 可以通过以下命令完成：

```
$ pip3 install --upgrade numpy
```

安装好 NumPy 后，你就可以学习如何创建结合了不同 PyQtChart 系列类型的图表，如清单 3-4 所示。

# combine_charts.py

```python
# 导入必要的模块
import sys, csv
import numpy as np
from PyQt5.QtWidgets import QApplication, QWidget, QVBoxLayout
from PyQt5.QtChart import QChart, QChartView, QScatterSeries, QLineSeries
from PyQt5.QtCore import Qt
from PyQt5.QtGui import QColor

def linearRegression(x_values, y_values):
    """找到最适合数据的回归线。
    计算 m（直线斜率）和 b（方程 Y = a + bX 中的 y 轴截距）的值。"""
    # 计算 x 和 y 的平均值
    mean_x, mean_y = np.mean(x_values), np.mean(y_values)
    # 计算斜率的协方差和方差；covariance_xy 描述了变量变化时的线性关系；variance_x 计算观测到的 x_values 与 mean_x 的差异程度
    covariance_xy = np.sum((x_values - mean_x) * (y_values - mean_y))
    variance_x = np.sum((x_values - mean_x) ** 2)
    # 计算斜率 m 和 y 轴截距 b
    b_slope = covariance_xy / variance_x
    a_intercept = mean_y - b_slope * mean_x
    return (a_intercept, b_slope)

class DisplayGraph(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并显示其内容。"""
        self.setMinimumSize(700, 500)
        self.setWindowTitle("示例 3.2 - 组合图表")
        self.row_count = 0 # CSV 文件中的行数
        self.setupChart()
        self.show()

    def setupChart(self):
        """设置 GUI 的系列和图表。"""
        # 从 CSV 文件中收集 x 和 y 数据值
        x_values, y_values = self.loadCSVFile()
        # 获取最大的 x 和 y 值；用于设置图表的轴
        x_max, y_max = max(x_values), max(y_values)
        # 从 x 和 y 值创建 numpy 数组
        x_values = np.array(x_values)
        y_values = np.array(y_values)
        # 计算回归线
        coefficients = linearRegression(x_values, y_values)
        # 创建图表对象
        chart = QChart()
        chart.setTitle("瑞典地理区域的汽车保险")
        chart.legend().hide()
        # 创建散点系列并向系列添加点
        scatter_series = QScatterSeries()
        scatter_series.setName("数据点")
        scatter_series.setMarkerSize(9.0)
        scatter_series.hovered.connect(self.displayPointInfo)
        for value in range(0, self.row_count - 1):
            scatter_series.append(x_values[value], y_values[value])
        scatter_series.setBorderColor(QColor('#000000'))
        # 创建折线系列并向系列添加点
        line_series = QLineSeries()
        line_series.setName("回归线")
        # 计算回归线
        for x in x_values:
            y_pred = coefficients[0] + coefficients[1] * x
            line_series.append(x, y_pred)
        # 将两个系列添加到图表并创建 x 和 y 轴
        chart.addSeries(scatter_series)
        chart.addSeries(line_series)
        chart.createDefaultAxes()
        axis_x = chart.axes(Qt.Horizontal)
        axis_x[0].setTitleText("索赔数量")
        axis_x[0].setRange(0, x_max)
        axis_x[0].setLabelFormat("%i")
        axis_y = chart.axes(Qt.Vertical)
        axis_y[0].setTitleText("瑞典克朗总支付额（千）")
        axis_y[0].setRange(0, y_max + 20)
        # 创建用于显示图表的 QChartView 对象
        chart_view = QChartView(chart)
        v_box = QVBoxLayout()
        v_box.addWidget(chart_view)
        self.setLayout(v_box)

    def displayPointInfo(self, point):
        """演示可以与系列进行交互。"""
        print("(X: {}, Y: {})".format(point.x(), point.y()))

    def loadCSVFile(self):
        """从 CSV 文件加载数据用于散点图。
        选择 x 和 y 值并将其存储到 Python 列表对象中。
        返回 x_values 和 y_values 列表。"""
        x_values, y_values = [], []
        file_name = "files/auto_insurance_sweden.csv"
        with open(file_name, "r") as csv_f:
            reader = csv.reader(csv_f)
            for row in reader:
                x = float(row[0])
                x_values.append(x)
                y = float(row[1])
                y_values.append(y)
        # 统计 CSV 文件中的行数。将读取器的当前位置重置回文件顶部
        csv_f.seek(0)
        self.row_count = len(list(reader))
        return x_values, y_values

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = DisplayGraph()
    sys.exit(app.exec_())
```

清单 3-4 演示如何在同一个 `QChart` 对象中显示不同系列类型的代码。

图 3-7 显示了示例 3.2 的图形用户界面，同时展示了散点图数据和最佳拟合线。

### 说明

首先，让我们导入所需的模块和 PyQt 类。常见的做法是导入 `numpy` 并将其别名设置为 `np`。

从 `QtWidgets` 模块中，我们需要一些基础类来创建 GUI 窗口并设置布局。我们还需要导入 `QChart` 和 `QChartView` 来创建图表。本示例将同时使用 `QLineSeries` 和 `QScatterSeries` 类。

`linearRegression()` 函数构建了用于计算回归线的方程，该回归线表示数据集中自变量 `x_values` 与因变量 `y_values` 之间的关系。您可以参考本示例的介绍以及清单 3-3 中的代码，来理解线性回归方程的基本原理。

接下来，我们开始构建 GUI 主窗口的类 `DisplayGraph`。在初始化主窗口的标题和最小尺寸后，让我们设置用于可视化数据的图表。使用 `loadCSVFile()` 函数，创建两个 Python 列表 `x_values` 和 `y_values`，它们将分别保存各自的 x 和 y 坐标值。请参考表 3-5 查看数据集中的几行示例。在本示例中，`x_values` 对应第 `0` 列，即报告索赔数量；`y_values` 对应第 `1` 列，即以瑞典克朗计的总保险赔付金额。这些数据将用于创建散点图中的点。

现在，我们可以为 x 和 y 值创建 NumPy 数组。这些数组作为参数传递给 `linearRegression()` 函数，该函数以 Python 元组的形式返回系数值 `a_intercept` 和 `b_slope`。这些值将用于计算 `QLineSeries`（即 `line_series`）的回归线。自变量与因变量之间的关系通过图表上的回归线进行总结，其方程为：

`总赔付金额 = 19.994 + 3.414 * 索赔数量`

在准备好用于可视化的数据并估算出线性回归方程的值之后，我们现在可以创建 `QChart` 对象，设置其标题，并隐藏 `chart` 的图例。使用 `QScatterSeries`，我们可以可视化数据集中变量之间的关系。在一个 `for` 循环中，使用 `append()` 方法将所有点添加到 `scatter_series` 中。

当 PyQt 在散点图中创建点、在柱状图中创建柱形，或创建图表中的任何其他图形对象时，您实际上可以利用 PyQt 的信号与槽机制使它们具有交互性。在此程序中，添加到散点系列中的点通过内置的 `hovered()` 信号连接到 `displayPointInfo()` 槽。当用户将鼠标悬停在点上时，其值将打印在 shell 窗口中。如图 3-8 所示。当然，这只是一个示例，用于演示如何使用信号与槽连接图表中的对象。使用 `QPainter` 和其他图形类，您实际上可以创建在 GUI 窗口中显示数据点或值的可视化对象。

![../images/499411_1_En_3_Chapter/499411_1_En_3_Fig8_HTML.jpg](img/499411_1_En_3_Fig8_HTML.jpg)

图 3-8

PyQt 的信号与槽可用于可视化散点图中不同点的值

现在，我们可以创建用于绘制回归线的 `QLineSeries` 对象。利用斜率和 y 截距的系数值，我们可以计算回归线的预测 y 值。在清单 3-4 中，向一个 `QChart` 实例添加两个或更多系列非常简单，只需在同一图表实例上多次调用 `addSeries()` 即可：

```
chart.addSeries(scatter_series)
chart.addSeries(line_series)
```

与本章前两个应用程序不同，本示例展示了如何使用 `createDefaultAxes()` 创建图表的坐标轴，该方法会根据添加到图表中的系列的值自动创建坐标轴。此函数应在所有系列添加完毕后调用。为系列创建的坐标轴特定于该系列的类型。调用 `axes()` 方法并指定 `Qt` 方向来访问和修改特定的坐标轴。以下代码片段来自清单 3-4：

```
axis_x = chart.axes(Qt.Horizontal)
axis_x[0].setRange(0, x_max)
```

最后，创建一个 `QChartView` 实例，并将 `chart` 作为参数传递。将 `chart_view` 添加到窗口的布局中，并使用 `show()` 在屏幕上显示 GUI。

## 项目 3.2：使用 Matplotlib 可视化数据

在前面的章节中，我们主要关注使用 PyQtChart 类进行数据可视化。然而，根据应用程序的需求，这并非创建美观且交互式图表的唯一选择。

对于本章的最终项目，如图 3-9 所示，您将了解 Matplotlib，这是一个常用的 Python 绘图库。如果您已经熟悉该库，希望利用 Matplotlib 提供的丰富绘图工具，或者需要将现有的 Matplotlib 项目迁移到 PyQt 应用程序中，那么使用 Matplotlib 代替 PyQtChart 可能是更好的选择。

在深入解决方案之前，让我们简要了解一下 Matplotlib 工具包以及本次将使用的数据集。

![../images/499411_1_En_3_Chapter/499411_1_En_3_Fig9_HTML.jpg](img/499411_1_En_3_Fig9_HTML.jpg)

图 3-9

嵌入了多个 Matplotlib 画布的 PyQt 应用程序。左图显示了花萼长度与宽度之间的关系；右上图显示了花瓣尺寸的回归线；右下图显示了鸢尾花花瓣尺寸分布的直方图

### Matplotlib 简介

Python 中已经存在一个用于数据可视化的流行库——**Matplotlib**。与 PyQtChart 一样，该框架包含用于以不同类型图表和图形绘制数据的工具。同样与 PyQt 类似，使用 Matplotlib 创建的图形可以是静态的、动态的或交互式的。它还包含用于 3D 数据可视化的功能。

Matplotlib 基于 NumPy 数组构建，并包含许多重要功能，用于处理不同的图形后端（例如 Qt）以渲染绘图。这就是您可以轻松地将 Matplotlib 绘图嵌入到 PyQt 应用程序中的原因。Matplotlib 的默认后端是 `Agg`。

更多信息请访问 [`https://matplotlib.org`](https://matplotlib.org)。

#### 安装 Matplotlib

本书中使用 Matplotlib 的任何项目均使用版本 3.3，这是撰写本书时的当前版本。要安装 Matplotlib 库，请打开计算机的 shell 环境并输入以下命令：

```
$ pip3 install matplotlib
```

如果一切顺利，接下来您可以通过在 Python shell 中输入 `import matplotlib` 或使用 `show` 命令来验证 Matplotlib 是否安装正确：

```
$ pip3 show matplotlib
```

您也可以使用 `show` 来检查已安装的 Matplotlib 版本。如果需要升级 Matplotlib 版本，请输入：

```
$ pip3 install -U matplotlib
```

一旦 Matplotlib 安装完成，您就可以开始将 Matplotlib 嵌入到您的 PyQt 应用程序中了。

### 数据集速览

在本章的最终程序中，我们将使用一个著名的数据集——鸢尾花数据集^(⁸)——来学习如何将 Matplotlib 图表嵌入到 PyQt5 应用程序中。该数据集最初于 1936 年在罗纳德·费舍尔的研究论文《分类学问题中多重测量的应用》中提出，包含了三种鸢尾花植物的信息，每种收集了 50 个样本。各列分别记录了不同鸢尾花样本的花萼和花瓣的长度与宽度数据。

表 3-5 列出了从鸢尾花数据集中选取的几行数据。

表 3-5

iris.csv 文件中选取的六行数据（每种鸢尾花的前两行）。鸢尾花各部位的测量单位均为厘米

| sepal.length | sepal.width | petal.length | petal.width | variety |
| --- | --- | --- | --- | --- |
| 5.1 | 3.5 | 1.4 | 0.2 | Setosa |
| 4.9 | 3 | 1.4 | 0.2 | Setosa |
| 7 | 3.2 | 4.7 | 1.4 | Versicolor |
| 6.4 | 3.2 | 4.5 | 1.5 | Versicolor |
| 6.3 | 3.3 | 6 | 2.5 | Virginica |
| 5.8 | 2.7 | 5.1 | 1.9 | Virginica |

## 使用 Matplotlib 可视化数据的解决方案

以下清单 3-5 中的项目探讨了如何将 Matplotlib 图形嵌入到 PyQt 应用程序中，用于数据可视化和分析。您还将了解如何使用不同的 Matplotlib 图表（主要是折线图、散点图和直方图）来分析如何运用不同技术可视化同一数据集。

# pyqt_matplotlib.py

## 导入必要的模块

```python
import sys, csv
from PyQt5.QtWidgets import QApplication, QMainWindow, QWidget, QVBoxLayout, QHBoxLayout
import numpy as np
import matplotlib
matplotlib.use('Qt5Agg') # 配置后端以使用 Qt5
from matplotlib.backends.backend_qt5agg import FigureCanvasQTAgg, NavigationToolbar2QT
from matplotlib.figure import Figure
```

## 创建画布类

```python
class CreateCanvas(FigureCanvasQTAgg):
    def __init__(self, parent=None, nrow=1, ncol=1):
        # 创建 Matplotlib Figure 对象
        figure = Figure(figsize=(6, 5), dpi=100)
        # 为子图预留宽度和高度空间
        figure.subplots_adjust(wspace= 0.3, hspace=0.4)
        # 创建坐标轴并设置子图的行数/列数
        self.axes = figure.subplots(nrow, ncol)
        super(CreateCanvas, self).__init__(figure)
```

## 创建主窗口类

```python
class DisplayGraph(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并显示其内容。"""
        self.setMinimumSize(1000, 800)
        self.setWindowTitle("3.2 - PyQt5 + Matplotlib")
        self.setupChart()
        self.show()

    def setupChart(self):
        """设置 GUI 窗口及嵌入 Matplotlib 图形的小部件。"""
        # 从 CSV 文件加载鸢尾花数据集
        iris_data = self.loadCSVFile()
        # 为鸢尾花数据集中的每一列创建不同的特征变量
        sepal_length, sepal_width = iris_data[:, 0].astype(float), iris_data[:, 1].astype(float)
        petal_length, petal_width = iris_data[:, 2].astype(float), iris_data[:, 3].astype(float)
        labels = iris_data[:, 4].astype(str)
        # 将目标标签转换为编码标签，用于散点图中点的颜色编码
        encoded_labels = []
        for label in labels:
            if label == "Setosa":
                encoded_labels.append(0)
            elif label == "Versicolor":
                encoded_labels.append(1)
            elif label == "Virginica":
                encoded_labels.append(2)
        # 创建一个画布对象，用于可视化 sepal_length 和 sepal_width 之间关系的散点图
        scatter_canvas = CreateCanvas(self)
        scatter_canvas.axes.set_title('花萼长度 vs. 花萼宽度', fontsize=16)
        scatter_canvas.axes.scatter(sepal_length, sepal_width, s=100 * petal_width,
                                   c=encoded_labels, cmap="viridis", alpha=0.4)
        scatter_canvas.axes.set_xlabel("花萼长度 (cm)", fontsize=12)
        scatter_canvas.axes.set_ylabel("花萼宽度 (cm)", fontsize=12)
        self.addToolBar(NavigationToolbar2QT(scatter_canvas, self))
        # 花瓣长度 vs. 花瓣宽度的回归线
        reg_line = np.polyfit(petal_length, petal_width, 1)
        poly_reg_line = np.poly1d(reg_line)
        # 创建一个画布对象，用于可视化 petal_length 和 petal_width 之间关系的散点图和直方图
        mixed_canvas = CreateCanvas(self, nrow=2, ncol=1)
        mixed_canvas.axes[0].scatter(petal_length, petal_width, alpha=0.5,
                                     c=encoded_labels, cmap="viridis")
        mixed_canvas.axes[0].set_title("鸢尾花花瓣回归分析", fontsize=14)
        mixed_canvas.axes[0].plot(petal_length, poly_reg_line(petal_length), c="black")
        mixed_canvas.axes[0].set_xlabel("花瓣长度 (cm)", fontsize=12)
        mixed_canvas.axes[0].set_ylabel("花瓣宽度 (cm)", fontsize=12)
        mixed_canvas.axes[0].grid(True)
        # 创建花瓣长度的直方图
        mixed_canvas.axes[1].hist(petal_length[:50], bins=15, color="purple", alpha=0.6, label="Setosa")
        mixed_canvas.axes[1].hist(petal_length[51:100], bins=15, color="lightgreen", alpha=0.6, label="Versicolor")
        mixed_canvas.axes[1].hist(petal_length[101:149], bins=15, color="yellow", alpha=0.6, label="Virginica")
        mixed_canvas.axes[1].set_title("鸢尾花花瓣直方图", fontsize=14,)
        mixed_canvas.axes[1].set_xlabel("花瓣长度 (cm)", fontsize=12)
        mixed_canvas.axes[1].set_ylabel("花瓣宽度 (cm)", fontsize=12)
        mixed_canvas.axes[1].legend()
        self.addToolBar(NavigationToolbar2QT(mixed_canvas, self))
        charts_h_box = QHBoxLayout()
        charts_h_box.addWidget(scatter_canvas)
        charts_h_box.addWidget(mixed_canvas)
        main_v_box = QVBoxLayout()
        main_v_box.addLayout(charts_h_box)
        container = QWidget()
        container.setLayout(main_v_box)
        self.setCentralWidget(container)

    def loadCSVFile(self):
        """加载鸢尾花数据集并将数据存储到 numpy 数组中。"""
        file_name = "files/iris.csv"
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
    window = DisplayGraph()
    sys.exit(app.exec_())
```

清单 3-5
使用 PyQt5 和 Matplotlib 创建用于数据可视化的 GUI 应用程序

嵌入了 Matplotlib 画布的 PyQt GUI 如图 3-9 所示。

### 解释说明

在这个项目中，我们将再次使用 `csv` 模块来处理数据。我们还需要从 `QtWidgets` 中导入一些基本类来创建 GUI 窗口。`numpy` 模块用于将鸢尾花数据集中的数据配置为 NumPy 数组，从而更方便地在 Matplotlib 中处理数据，并用于计算最佳拟合线。

接下来，让我们看看嵌入 Matplotlib 所需的类。我们需要确保使用 `use()` 函数为此项目配置 `Qt5Aff` 后端。从 `backend_qt5aff` 中，我们导入：

*   `FigureCanvasQTAgg` – 创建画布对象，用于放置渲染后的图形。该画布经过修改以从 Qt5 后端导入，同时也是一个 Qt 小部件。

*   `NavigationToolbar2QT` – 工具栏小部件，允许用户与图表进行交互。

`Figure` 对象是 Matplotlib 中图表的最外层容器，可以包含一个或多个 `Axes`。在 Matplotlib 中，`Axes` 对象实际上是用于生成图表的矩形区域。

### 在 PyQt 中嵌入 Matplotlib 画布

如果你只想在 PyQt GUI 中快速显示一个 Matplotlib 图表，那么清单 3-6 中的简短代码将向你展示如何轻松地开始创建图形、画布和坐标轴。

```python
# 导入必要的 PyQt5 和 matplotlib 模块
import sys
from PyQt5.QtWidgets import QApplication, QMainWindow
from matplotlib.backends.backend_qt5agg import FigureCanvasQTAgg
from matplotlib.figure import Figure

class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        # 创建将使用 Qt5 后端在画布中渲染的图形。figsize 可用于设置图形的大小（以英寸为单位）。
        figure = Figure(figsize=(6, 5))
        canvas = FigureCanvasQTAgg(figure)
        # 在第 1 行第 1 列的子图 1 上创建一个子图
        axes = figure.add_subplot(111)
        # 使用 plot() 或其他函数向 axes 实例添加图形
        axes.plot([1, 2, 1, 3, 0])
        axes.set_title("创建基本绘图")
        axes.grid(True)
        axes.set_xlabel("自变量")
        axes.set_ylabel("因变量")
        self.setCentralWidget(canvas)
        self.show()

app = QApplication(sys.argv)
window = MainWindow()
sys.exit(app.exec_())
```

清单 3-6 在 PyQt 应用程序中嵌入 Matplotlib 图表

代码的输出结果如图 3-10 所示。

![../images/499411_1_En_3_Chapter/499411_1_En_3_Fig10_HTML.jpg](img/499411_1_En_3_Fig10_HTML.jpg)

图 3-10 嵌入在 PyQt GUI 中的基本 Matplotlib 图表

对于这个示例，让我们创建继承自 `FigureCanvasQTAgg` 的 `CreateCanvas` 类。在这里，我们构建画布，设置 `figure`，并通过指定行数 `nrow` 和列数 `ncol` 来设置画布中有多少个子图，从而创建 `axes`。`dpi` 关键字指定图形的分辨率。清单 3-6 中的 `subplot()` 函数用于根据行和列创建坐标轴：

```python
self.axes = figure.subplots(nrow, ncol)
```

在程序后面，当有多个子图时，我们将使用索引来处理每个不同的 `axes`。你也可以使用 `add_subplot()` 或 `add_axes()` 向图形添加绘图。

`DisplayGraph` 类设置 GUI 的主窗口。在 `setupChart()` 中，我们首先加载鸢尾花数据集并创建一个 NumPy 数组 `data` 来保存信息。接下来，我们根据鸢尾花特征和标签列将数据拆分为单独的数组。`labels` 数组的一个示例见清单 3-6 中的以下代码，其中 `[:, 4]` 表示我们要使用第 `4` 列中的所有行，并将数据类型转换为字符串：

```python
labels = iris_data[:, 4].astype(str)
```

**标签编码** 是预处理数据中常用的一种技术。该过程将字符串类型的标签转换为数值表示。针对此问题，我们对标签进行编码，以便在两个不同的图表中更好地可视化数据。

#### 使用不同的 Matplotlib 图表类型

清单 3-4 中创建的 GUI 使用了三种不同的图表类型：散点图、折线图和直方图。创建了两个独立的 `CreateCanvas` 类实例 `scatter_canvas` 和 `mixed_canvas`，以演示如何在同一个画布对象上创建子图。让我们看看如何在清单 3-6 中创建散点图，以可视化图 3-9 左侧所示的鸢尾花萼片大小之间的关系：

```python
scatter_canvas = CreateCanvas(self) # 创建画布对象
# 设置绘图（坐标轴）的标题
scatter_canvas.axes.set_title('萼片长度 vs. 萼片宽度', fontsize=16)
# 根据 sepal_length 和 sepal_width 数据创建散点图。s 指每个点的标记大小；c 是每个点的颜色；我们使用内置的颜色映射（cmap）；alpha 指点的透明度
scatter_canvas.axes.scatter(sepal_length, sepal_width, s=100 * petal_width, c=encoded_labels, cmap="viridis", alpha=0.4)
# 设置 x 轴和 y 轴的标签
scatter_canvas.axes.set_xlabel("萼片长度 (cm)")
scatter_canvas.axes.set_ylabel("萼片宽度 (cm)")
```

在第一个图表之后，我们创建 `mixed_canvas` 来可视化与鸢尾花花瓣长度和宽度相关的数据。清单 3-6 中的这个画布有两行一列：

```python
mixed_canvas = CreateCanvas(self, nrow=2, ncol=1)
```

下一个散点图的生成方式与第一个类似，只是我们使用 `mixed_canvas` 的 `axes` 索引来生成图形：

```python
mixed_canvas.axes[0].scatter(petal_length, petal_width, alpha=0.5, c=encoded_labels, cmap="viridis")
```

在示例 3.2 中，计算回归线的函数是从头开始编写的。NumPy 已经包含了一个用于执行相同任务的函数 `polyfit()`。`poly1d()` 用于处理一维多项式。这在清单 3-6 的以下代码中进行了演示：

```python
reg_line = np.polyfit(petal_length, petal_width, 1)
poly_reg_line = np.poly1d(reg_line)
```

然后，回归线 `poly_reg_line` 通过以下方式绘制在同一个坐标轴上：

```python
mixed_canvas.axes[0].plot(petal_length, poly_reg_line(petal_length), c="black")
```

最后，我们可以使用 `hist()` 创建直方图。直方图类似于条形图，但显示数据中事件发生的频率。为了在同一张图中显示所有三种鸢尾花类型的数据，我们创建了三个独立的直方图实例。以下来自清单 3-6 的代码片段显示了 Setosa 鸢尾花类型的示例。`bins` 关键字指用于可视化数据的条数：

```python
mixed_canvas.axes[1].hist(petal_length[:50], bins=15, color="purple", alpha=0.6, label="Setosa")
```

可以通过以下方式为 `axes` 中的每个标签创建图表的图例：

```python
mixed_canvas.axes[1].legend()
```

还为每个画布对象创建了一个工具栏小部件，并将其添加到主窗口中。

### 创建导航工具栏

对于这两个画布，会创建一个单独的 `NavigationToolbar2QT` 对象，并使用 `addToolBar()` 将其作为小部件添加到主窗口中：

```python
self.addToolBar(NavigationToolbar2QT(scatter_canvas, self))
```

如果你需要包含 Matplotlib 的导航工具栏（见图 3-11），则已包含以下按钮和功能（从左到右查看）：

![../images/499411_1_En_3_Chapter/499411_1_En_3_Fig11_HTML.jpg](img/499411_1_En_3_Fig11_HTML.jpg)

图 3-11 `NavigationToolbar2QT` 工具栏


*   `主页` – 当用户在图表上平移或放大/缩小时，其外观会发生变化。单击`主页`将撤消对图表执行的所有操作。

*   `后退`/`前进` – 用于撤消或重做对图表执行的上一操作。

*   `平移`/`缩放` – 此按钮有两种模式：1) 使用鼠标左键，用户可以在图表中的数据周围平移。2) 使用鼠标右键，用户可以在选定区域放大和缩小。

*   `缩放到矩形` – 用户可以在视图中定义一个矩形区域并放大到该区域。

*   `子图配置` – 配置图表的外观。

*   `图形配置` – 配置图形的外观。如果创建了多个图形，用户将能够选择要修改的坐标轴。

*   `保存` – 打开一个文件对话框，用于保存当前图形的图像。

工具栏也可以移动并放置在 GUI 窗口内的不同位置。有关 Matplotlib 导航工具栏的更多信息，请参阅 [`https://matplotlib.org/3.1.1/users/navigation_toolbar.html`](https://matplotlib.org/3.1.1/users/navigation_toolbar.html)。

## 摘要

数据科学是一个快速发展的领域，我们用于理解和可视化数据的工具种类繁多，数量也在不断增加。为了构建一个识别数据模式的项目，数据分析过程为收集、处理和清洗、可视化以及部署供公众使用的数据模型制定了一些指导原则。

可视化数据并处理不同分析和统计场景的图表类型有很多，例如折线图、条形图或 K 线图。可以安装一个额外的模块`PyQtChart`，用于创建用于二维数据可视化的 PyQt 图形用户界面。由于 PyQt 图表是基于 Qt 的图形视图框架和`QPainter` API 构建的，开发者不仅可以将图表集成到应用程序中，还可以使其具有交互性、动态性，甚至风格化。

在本章中，我们了解了如何设置基本的折线图，创建用于生成和交互多个折线序列的用户界面，以及如何在单个图表上显示不同的图表类型以进行回归分析。我们还逐步介绍了如何使用流行的绘图工具 Matplotlib 与 PyQt 结合来创建以数据为中心的程序。

在第 4 章中，你将学习如何使用关系数据库管理系统创建用于数据库处理的图形用户界面。

脚注 1   2   3   4
