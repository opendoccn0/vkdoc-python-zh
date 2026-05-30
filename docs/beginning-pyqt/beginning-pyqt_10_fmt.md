# 10. 数据库处理简介

数据是现代商业、通信、科学以及甚至我们个人生活变化方式的基础。我们从在线购物、社交媒体帖子、搜索引擎查询和位置数据中创建的信息被收集、管理和分析，可用于多种原因，包括跟踪消费者模式、训练人工智能算法，甚至研究特定事件（如疾病）的地理分布。

数据分析是一个重要的过程，本章将探讨用于 GUI 开发的结构化数据处理。数据可以存储在许多不同的格式中，包括文本、视觉和多媒体。

为了分析数据，我们需要将其组织成我们可以存储的结构，然后通过计算机系统电子访问。有时你可能只处理一个包含一个或两个文件的小数据集。其他时候，你可能需要访问一个包含大量私人信息的整个数据库的某些部分。**数据库**是多个数据集的有序集合。

我们通常将文件和数据库中的数据视为表格。表格的行和列通常最适合处理数据文件中的数据样式。如果我们有一个公司员工的数据库，每一行可能代表公司中的单个员工，而每一列描述了每个员工的属性类型，例如他们的年龄、薪水和员工 ID 号码。

本章将仅关注使用 PyQt 的表格类来显示和操作数据。我们将看到如何使用表格为电子表格编辑器创建基础，如何处理 CSV 文件，以及如何处理 SQL 数据库管理语言。当然，还有其他查看数据格式，即列表和树，如果它们更适合您的应用程序需求。

在第 10 章中，我们将探讨创建 GUI，这些 GUI 将

*   查看 PyQt 的便利类`QTableWidget`用于制作表格

*   了解如何向 GUI 应用程序添加上下文菜单

*   了解 Qt 的模型/视图架构，使用`QTableView`类处理数据

*   看一个 PyQt 中处理 CSV 文件的例子

*   介绍`QtSql`模块，用于处理 SQL 和数据库

## QTableWidget 类

`QTableWidget`类提供了一种以表格形式显示和组织数据的方法，以行和列的形式呈现信息。使用表格将数据分解成更易于阅读的布局。PyQt 表格的一个例子可以在图 10-1 中看到。

`QTableWidget`为您提供创建表格所需的标准工具，包括编辑单元格、设置行数和列数以及添加垂直或水平表头标签的能力。

要创建一个`QTableWidget`对象，您可以将行数和列数作为参数传递给`QTableWidget`，如下面的代码所示：

```
table_widget = QTableWidget(10, 10, self)
```

或者，您可以使用`setRowCount()`和`setColumnCount()`方法构建一个表格。

```
table_widget = QTableWidget()
# 设置初始行和列值
table_widget.setRowCount(10)
table_widget.setColumnCount(10)
```

您还可以使用`setItem()`方法程序化地向表格中添加项。这允许您设置行和列值，并使用`QTableWidgetItem`设置单元格的项。在以下代码中，项`Kalani`被插入到行`0`和列`0`：

```
self.table_widget.setItem(0,0, QTableWidgetItem("Name"))
self.table_widget.setItem(1,0, QTableWidgetItem("Kalani"))
```

设置水平或垂直表头标签使用`setHorizontalHeaderItem()`或`setHorizontalHeaderLabels()`。对于垂直表头，将`Horizontal`改为`Vertical`。

在本章的第一个示例（列表 10-1）中，我们将查看如何使用`QTableWidget`创建电子表格编辑应用程序的基础，以及如何使用上下文菜单操作表格小部件的内容。

# spreadsheet.py

导入必要的模块

```python
import sys
from PyQt5.QtWidgets import (QApplication, QMainWindow,
QTableWidget, QTableWidgetItem, QMenu, QAction,
QInputDialog)
```

## `SpreadsheetFramework` 类

```python
class SpreadsheetFramework(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initUI()
    def initUI(self):
        self.setMinimumSize(1000, 500)
        self.setWindowTitle("电子表格 - 表格示例")
        # 用于复制和粘贴操作
        self.item_text = None
        self.createMenu()
        self.createTable()
        self.show()
    def createTable(self):
        """
        设置表格小部件。
        """
        self.table_widget = QTableWidget()
        # 设置初始行和列值
        self.table_widget.setRowCount(10)
        self.table_widget.setColumnCount(10)
        # 将焦点设置在表格中的单元格
        self.table_widget.setCurrentCell(0, 0)
        # 当水平表头被双击时，发出信号
        self.table_widget.horizontalHeader().sectionDoubleClicked.connect(self.changeHeader)
        self.setCentralWidget(self.table_widget)
    def createMenu(self):
        """
        设置菜单栏。
        """
        # 创建文件菜单操作
        quit_act = QAction("退出", self)
        quit_act.setShortcut('Ctrl+Q')
        quit_act.triggered.connect(self.close)
        # 创建表格菜单操作
        self.add_row_above_act = QAction("在上方添加行", self)
        self.add_row_above_act.triggered.connect(self.addRowAbove)
        self.add_row_below_act = QAction("在下方添加行", self)
        self.add_row_below_act.triggered.connect(self.addRowBelow)
        self.add_col_before_act = QAction("在左侧添加列", self)
        self.add_col_before_act.triggered.connect(self.addColumnBefore)
        self.add_col_after_act = QAction("在右侧添加列", self)
        self.add_col_after_act.triggered.connect(self.addColumnAfter)
        self.delete_row_act = QAction("删除行", self)
        self.delete_row_act.triggered.connect(self.deleteRow)
        self.delete_col_act = QAction("删除列", self)
        self.delete_col_act.triggered.connect(self.deleteColumn)
        self.clear_table_act = QAction("清除所有", self)
        self.clear_table_act.triggered.connect(self.clearTable)
        # 创建菜单栏
        menu_bar = self.menuBar()
        menu_bar.setNativeMenuBar(False)
        # 创建文件菜单并添加操作
        file_menu = menu_bar.addMenu('文件')
        file_menu.addAction(quit_act)
        # 创建表格菜单并添加操作
        table_menu = menu_bar.addMenu('表格')
        table_menu.addAction(self.add_row_above_act)
        table_menu.addAction(self.add_row_below_act)
        table_menu.addSeparator()
        table_menu.addAction(self.add_col_before_act)
        table_menu.addAction(self.add_col_after_act)
        table_menu.addSeparator()
        table_menu.addAction(self.delete_row_act)
        table_menu.addAction(self.delete_col_act)
        table_menu.addSeparator()
        table_menu.addAction(self.clear_table_act)
    def contextMenuEvent(self, event):
        """
        创建上下文菜单和操作。
        """
        context_menu = QMenu(self)
        context_menu.addAction(self.add_row_above_act)
        context_menu.addAction(self.add_row_below_act)
        context_menu.addSeparator()
        context_menu.addAction(self.add_col_before_act)
        context_menu.addAction(self.add_col_after_act)
        context_menu.addSeparator()
        context_menu.addAction(self.delete_row_act)
        context_menu.addAction(self.delete_col_act)
        context_menu.addSeparator()
        copy_act = context_menu.addAction("复制")
        paste_act = context_menu.addAction("粘贴")
        context_menu.addSeparator()
        context_menu.addAction(self.clear_table_act)
        # 执行上下文菜单并返回选中的操作。mapToGlobal() 将窗口坐标的位置转换为全局屏幕坐标。这样我们就可以检测到是否在 GUI 内部发生了右键点击，并显示上下文菜单。
        action = context_menu.exec_(self.mapToGlobal(event.pos()))
        # 检查上下文菜单中选中的操作是否在菜单栏中创建。
        if action == copy_act:
            self.copyItem()
        if action == paste_act:
            self.pasteItem()
    def changeHeader(self):
        """
        通过输入对话框返回文本来更改水平表头。
        """
        col = self.table_widget.currentColumn()
        text, ok = QInputDialog.getText(self, "输入表头", "表头文本:")
        if ok and text != "":
            self.table_widget.setHorizontalHeaderItem(col, QTableWidgetItem(text))
        else:
            pass
    def copyItem(self):
        """
        如果当前选中的单元格不为空，则存储文本。
        """
        if self.table_widget.currentItem() != None:
            self.item_text = self.table_widget.currentItem().text()
    def pasteItem(self):
        """
        为选定的单元格设置项。
        """
        if self.item_text != None:
            row = self.table_widget.currentRow()
            column = self.table_widget.currentColumn()
            self.table_widget.setItem(row, column, QTableWidgetItem(self.item_text))
    def addRowAbove(self):
        current_row = self.table_widget.currentRow()
        self.table_widget.insertRow(current_row)
    def addRowBelow(self):
        current_row = self.table_widget.currentRow()
        self.table_widget.insertRow(current_row + 1)
    def addColumnBefore(self):
        current_col = self.table_widget.currentColumn()
        self.table_widget.insertColumn(current_col)
    def addColumnAfter(self):
        current_col = self.table_widget.currentColumn()
        self.table_widget.insertColumn(current_col + 1)
    def deleteRow(self):
        current_row = self.table_widget.currentRow()
        self.table_widget.removeRow(current_row)
    def deleteColumn(self):
        current_col = self.table_widget.currentColumn()
        self.table_widget.removeColumn(current_col)
    def clearTable(self):
        self.table_widget.clear()
```

## 主程序入口

```python
if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = SpreadsheetFramework()
    sys.exit(app.exec_())
```

Listing 10-1
使用 `QTableWidget` 类及其一些函数的示例代码

图 10-1 显示了该应用程序的 GUI，包括带有已输入数据的 `QTableWidget` 的示例，以及水平表头。

![../images/490796_1_En_10_Chapter/490796_1_En_10_Fig1_HTML.jpg](img/490796_1_En_10_Fig1_HTML.jpg)

图 10-1

`QTableWidget` 类的表格示例

### 说明

在程序开始时导入类时，我们需要确保包含 `QTableWidget` 和 `QTableWidgetItem`，它们用于为表格小部件创建项目。表格由一组单元格组成，项目是每个单元格中的文本信息片段。`QTableWidget` 包含多个信号，用于检查单元格或项目是否被点击、双击，甚至更改。

接下来，创建包含 `文件` 和 `表格` 菜单的菜单栏。`QTableWidget` 包含一些用于操作表格对象的方法。`表格` 菜单创建操作，以使用这些方法。这些操作包括

*   使用 `insertRow()` 在当前选定行上方或下方添加行

*   使用 `insertColumn()` 在当前选定列上方或下方添加列

*   使用 `removeRow()` 或 `removeColumn()` 删除当前行或列

*   使用 `clear()` 清除整个表格，包括项目和标题

由于我们正在处理表格，如果我们将要操作行或列，我们首先需要知道当前选定了哪一行或列。例如，当点击 `add_row_above_act` 时，它触发一个调用 `addRowAbove()` 的信号。我们首先使用 `currentRow()` 查找选定的行。

```
current_row = self.table_widget.currentRow()
self.table_widget.insertRow(current_row)
```

然后在新行位置插入一行，导致所有其他行向下移动。对于操作列的方法，使用 `currentColumn()` 方法。

在 `QTableWidget` 中更改标题标签可以直接在代码中完成，也可以使用稍微间接的方法。表格的标题使用 `QTableView` 类中的 `QHeaderView` 创建（我们将在本章的项目中稍后介绍）。由于 `QTableWidget` 继承自 `QTableView` 类，我们也可以访问其功能。在以下代码行中，我们能够使用 `table_widget.horizontalHeader()` 获取 `QHeaderView` 对象。从那里，我们可以连接到 `QHeaderView` 信号 `sectionDoubleClicked()`，检查用户是否双击了标题部分。如果他们双击了，则触发 `changeHeader()` 方法。

```
self.table_widget.horizontalHeader().sectionDoubleClicked.connect(self.changeHeader)
```

从那里，我们获取当前标题的列，并显示一个 `QInputDialog` 以从用户那里获取标题标签。最后，使用 `setHorizontalHeaderItem()` 设置水平标题的项目。

#### 创建上下文菜单

此应用程序还介绍了如何创建上下文菜单，有时称为弹出菜单，它会在用户交互时出现在窗口中，例如当右键单击时。**上下文菜单**显示一系列命令，例如“返回页面”或“重新加载页面”，使与 GUI 的交互更加方便。上下文菜单还可以用于管理特定的小部件。

由于上下文菜单是由事件引起的，我们可以重新实现 `contextMenuEvent()`。

```
def contextMenuEvent(self, event):
context_menu = QMenu(self)
context_menu.addAction(self.add_row_above_act)
```

上下文菜单通常使用 `QMenu()` 创建。您可以使用在菜单栏或工具栏中创建的现有操作，也可以创建新的操作。在先前的示例中，创建了两个专门用于上下文菜单的操作，`copy_act` 和 `paste_act`。如果表格中的单元格不为空，我们将文本“复制”到 `item_text`。在 `pasteItem()` 槽中，检查当前选定单元格的 `row` 和 `column`。然后使用 `setItem()` “粘贴”项目。复制和粘贴操作也可以使用 `QClipboard` 实现。

使用 `exec_()` 显示上下文菜单。我们将 `self.mapToGlobal()` 作为参数传递，以获取鼠标相对于屏幕的坐标。上下文菜单的示例可以在图 10-2 中看到。

![../images/490796_1_En_10_Chapter/490796_1_En_10_Fig2_HTML.jpg](img/490796_1_En_10_Fig2_HTML.jpg)

图 10-2

显示编辑表格小部件操作的上下文菜单示例

实际上，`QTableWidget` 是一个**便利类**，提供对其他类（即 `QTableView` 和 `QAbstractModel`）的简化访问。在学习使用 PyQt 访问数据库之前，您应该花点时间熟悉 Qt 使用的模型/视图架构。

## 模型/视图编程简介

Qt，因此 PyQt，需要一个系统来访问、显示和管理可以呈现给用户的数据。用于管理数据与其用户界面视觉表示之间关系的较老技术是**模型-视图-控制器**（**MVC**）软件设计模式。MVC 将程序逻辑分为三个相互关联的组件 – 模型、视图和控制器。

PyQt 使用基于 MVC 的类似设计模式，即模型/视图架构。

### 模型/视图架构的组件

**模型/视图编程**也将在三个组件之间分离逻辑，但结合了视图和控制器对象，并引入了一个新元素 – 代理。架构的图示可以在图 10-3 中看到。

*   模型 – 与数据源通信的类，访问数据，并在数据、视图和代理之间提供连接点。

*   视图 – 负责以列表、表格或树格式向用户显示数据的类，并使用模型索引从模型检索数据项。视图还具有与 MVC 模式中的**控制器**相似的功能，它处理用户与视图显示的项目之间的交互。

*   代理 – 负责在视图中绘制项目并提供编辑器的类。代理还会在项目被编辑时与模型通信。

使用模型/视图结构具有许多优点，特别是非常适合开发大型应用程序，提供更多对数据项外观和编辑的控制，简化显示数据的框架，并能够同时显示模型的多个视图。

![../images/490796_1_En_10_Chapter/490796_1_En_10_Fig3_HTML.jpg](img/490796_1_En_10_Fig3_HTML.jpg)

图 10-3

模型从数据源访问数据并向视图提供数据。视图呈现模型中存储的项目，并反映模型中数据的变化。代理负责在视图中绘制项目，并处理模型中数据的编辑。 (改编自 [*https://doc.qt.io/*](https://doc.qt.io/) 网站)

### PyQt 的模型/视图类

`QTableWidget` 是 PyQt 提供的一些方便类之一，用于处理数据。`QTableWidget` 创建一个项目表，`QListWidget` 显示一个项目列表，而 `QTreeWidget` 提供了一个层次结构树形结构。可以在第 8 章中看到 `QListWidget` 的示例。这些小部件提供了处理数据所需的所有工具，并且视图、模型和代理类都组合在一个类中。然而，这些类更侧重于基于项目的接口，并且与使用模型/视图结构相比，它们不太灵活。这些小部件中的每一个都从抽象类 `QAbstractItemView` 继承行为，创建选择项目和管理工作表的行为。

**抽象类**提供了与其他组件之间的连接点，称为**接口**，提供功能并提供功能的默认实现。抽象类还可以用于创建自定义模型、视图或代理。

*   模型 – 所有模型都基于 `QAbstractItemModel` 类，定义了视图和代理访问数据的接口，可以用于处理列表、表格或树。数据可以采取多种形式，包括 Python 数据结构、单独的类、文件或数据库。其他一些模型类包括 `QStandardItemModel`、`QFileSystemModel` 和与 SQL 相关的模型。

*   视图 – 所有视图都基于 `QAbstractItemView`，用于显示数据源中的数据项，包括 `QListView`、`QTableView` 和 `QTreeView`。

*   代理 – 基类是 `QAbstractItemDelegate`，负责从模型绘制项目，并提供用于修改项目的编辑器小部件。例如，在编辑表格中的单元格时，编辑器小部件（如 `QLineEdit`）直接放置在项目上方。

以下示例（列表 10-2）演示了如何使用模型/视图类通过表格显示数据。第 12 章包含一个额外的示例，展示了如何使用 `QFileSystemModel` 和 `QTreeView` 显示计算机上目录的内容。

模型、视图和代理之间的通信由信号和槽处理。模型使用信号通知视图有关数据更改的情况。视图生成信号，提供有关用户如何与项目交互的信息。在编辑项目时，代理的信号被发出，以通知模型和视图编辑器的状态。

以下程序说明了如何使用模型/视图编程在表格视图中显示小型 CSV 文件的内容。

# model_view_ex.py

# 导入必要的模块
import sys, csv
from PyQt5.QtWidgets import (QApplication, QWidget, QTableView, QVBoxLayout)
from PyQt5.QtGui import QStandardItemModel, QStandardItem

class DisplayParts(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上。
        """
        self.setGeometry(100, 100, 450, 300)
        self.setWindowTitle('模型和视图示例')
        self.setupModelView()
        self.show()

    def setupModelView(self):
        """
        设置标准项目模型和表格视图。
        """
        self.model = QStandardItemModel()
        table_view = QTableView()
        # 从 QAbstractItemView.ExtendedSelection = 3
        table_view.SelectionMode(3)
        table_view.setModel(self.model)
        # 设置初始行和列值
        self.model.setRowCount(3)
        self.model.setColumnCount(4)
        self.loadCSVFile()
        v_box = QVBoxLayout()
        v_box.addWidget(table_view)
        self.setLayout(v_box)

    def loadCSVFile(self):
        """
        从 CSV 文件加载标题和行。
        在将项目添加到表格之前构建项目。
        """
        file_name = "files/parts.csv"
        with open(file_name, "r") as csv_f:
            reader = csv.reader(csv_f)
            header_labels = next(reader)
            self.model.setHorizontalHeaderLabels(header_labels)
            for i, row in enumerate(csv.reader(csv_f)):
                items = [QStandardItem(item) for item in row]
                self.model.insertRow(i, items)

if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = DisplayParts()
    sys.exit(app.exec_())

使用模型/视图编程创建的简单 GUI 如图 10-4 所示。

![../images/490796_1_En_10_Chapter/490796_1_En_10_Fig4_HTML.jpg](img/490796_1_En_10_Fig4_HTML.jpg)

图 10-4

使用模型/视图架构创建的表格

### 说明

前面的示例在表格视图中显示了 CSV 文件的内容，并展示了使用模型/视图范式是多么简单。表格可以用来组织和显示各种类型的数据，例如员工或库存信息。

我们首先导入类，包括来自`QtWidgets`模块的`QTableView`，以及来自`QtGui`的`QStandardItemModel`和`QStandardItem`类。`QStandardItemModel`将提供基于项目的模型，我们需要用它来处理数据；`QStandardItem`提供在模型中使用的项目。

创建了使用`QStandardItemModel`作为模型的实例以及`QTableView`类的实例。用户在表格视图中选择项目的方式有多种。`SelectionMode()`处理视图如何响应用户的选择。`ExtendedSelection`允许用户在按住 Ctrl 键（在 MacOS 上为 Cmd）的同时单击视图中的项目来选择多个项目，或者使用 Shift 键选择多个项目。要设置视图以显示模型中的项目，只需调用`setModel()`方法即可。

```
table_view.setModel(self.model)
```

在先前的示例中，我们查看`QTableWidget`时，在表格小部件上调用`setRowCount()`和`setColumnCount()`方法。当使用`QTableView`时，这些方法不是内置的，而是调用在模型上。

```
self.model.setRowCount(3)
```

接下来，我们调用`loadCSVFile()`来读取数据文件的内容，并将项目添加到模型中，以便在视图中显示。将`table_view`小部件添加到`QVBoxLayout`。

在`loadCSVLayout()`方法中，我们可以看到如何从 CSV 文件中读取标题和数据。逗号分隔值（CSV）是一种非常常见的格式，用于存储电子表格和数据集的数据。我们打开文件，设置`reader`以读取文件中的序列，获取标题，并跳到下一行。对于此示例，我们假设 CSV 文件将包含标题标签。使用第一行的项目列表设置模型的水平标签。

```
self.model.setHorizontalHeaderLabels(header_labels)
```

对于剩余的行，我们使用列表推导来读取每行的项目到列表中，并使用`insertRow()`将`items`列表插入到`i`行。图 10-5 显示了`parts.csv`文件的内容。

![../images/490796_1_En_10_Chapter/490796_1_En_10_Fig5_HTML.jpg](img/490796_1_En_10_Fig5_HTML.jpg)

图 10-5

CSV 文件中存储的数据示例

## 在 PyQt 中处理 SQL 数据库

现在我们已经了解了 PyQt 的模型/视图架构和`QTableView`类，让我们继续前进，开始探讨如何使用 SQL 来处理结构化数据。

### 什么是 SQL？

**结构化查询语言**（**SQL**）是一种用于与数据库通信的编程语言。数据库中存储的数据被组织成一系列表。表的行被称为**记录**，列被称为**字段**。每一列只能存储特定类型的信息，例如名称、日期或数字。

使用 SQL，我们可以**查询**存储在**关系数据库**中的数据——一组数据项，它们在多个表之间具有预定义的关系，这些关系通过称为**外键**的唯一标识符标记。在关系数据库中，多个表组成一个**模式**，多个模式组成一个数据库，这些数据库存储在服务器上。关系数据库允许多个用户同时处理数据。因此，访问数据库通常需要用户使用用户名和密码登录以连接到数据库。

本节将仅关注使用 SQL 以及 PyQt 的`QtSql`模块中的类来创建一个非常基本的数据库管理系统界面。

#### 与数据库管理系统一起工作

`QtSql`模块为许多**关系数据库管理系统**（**RDBMS**）提供了驱动程序，包括 MySQL、Oracle、Microsoft SQL Server、PostgreSQL 和 SQLite 版本 2 和 3。RDBMS 是允许用户使用 SQL 与关系数据库交互的软件。

以下示例中，我们将使用 SQLite 3，因为库已经与 Python 一起打包，并且包含在 Qt 中。SQLite 不是一个客户端-服务器数据库引擎，因此我们不需要数据库服务器。SQLite 在单个文件上运行，主要用于小型桌面应用程序。

#### 熟悉 SQL 命令

SQL 已经有自己的命令来从数据库生成查询。使用这些命令，用户可以执行许多不同的操作来与数据库表交互。例如，SQL 的 `SELECT` 语句可以用于从表中检索记录。如果您有一个包含名为 `dog_registry` 的表的狗识别登记数据库，您可以使用以下语句选择表中的所有记录：

```
SELECT * FROM dog_registry
```

在创建查询时，您应该考虑您从哪里获取数据，包括哪个数据库或表。您应该记住您将使用哪些字段。并且要留意任何选择条件。例如，您需要显示数据库中的所有宠物，还是仅显示特定品种的狗？

```
SELECT name FROM dog_registry WHERE breed = 'shiba inu'
```

使用不同的驱动程序可能需要使用不同的 SQL 语法，但 PyQt 可以处理这些差异。以下表格列出了本章示例中将使用的一些常见 SQLite 3 命令。

表 10-1

本章中可以找到的一些常见 SQLite 关键字和函数列表^(³)

| SQLite 关键字 | 描述 |
| --- | --- |
| `AUTOINCREMENT` | 在将新记录插入表时自动生成唯一数字。 |
| `CREATE TABLE` | 在数据库中创建新表。 |
| `DELETE` | 从表中删除一行。 |
| `DROP TABLE` | 删除数据库中已存在的表。 |

| `FOREIGN KEY` | 连接两个表的约束。 |
| `FROM` | 在选择或删除数据时指定要交互的表。 |
| `INTEGER` | 有符号整数数据类型。 |
| `INSERT INTO` | 将新行插入到表中。 |
| `MAX()` | 查找指定列的最大值的函数。 |
| `NOT NULL` | 确保列不接受 NULL 值的约束。 |
| `PRIMARY KEY` | 唯一标识表中记录的约束。 |
| `REFERENCES` | 与 `FOREIGN KEY` 一起使用，用于指定与第一个表有关系的另一个表。 |
| `SELECT` | 从数据库中选择数据。 |
| `SET` | 标识应更新的列和值。 |
| `UNIQUE` | 确保列中所有值都是唯一的约束。 |
| `UPDATE` | 更新行中的现有值。 |
| `VALUES` | 定义 `INSERT INTO` 语句的值。 |
| `VARCHAR` | 字符串的变量字符数据类型。 |
| `WHERE` | 过滤查询结果，仅包括满足特定条件的记录。 |

在以下各节中，我们将看到如何创建一个用户界面，用于在表格视图中查看数据库信息。

## 项目 10.1 – 账户管理 GUI

对于这个项目，我们将采用不同的方法来设计账户管理 GUI。本节通过一系列较小的示例程序逐步构建最终项目。有很多信息需要理解，如果您第一次使用 SQL，尤其是使用 PyQt 构建界面，那么与数据库一起工作的过程可能会变得有些不清楚。

想象一下，您拥有一家公司，并想创建一个数据库来跟踪员工的个人信息。您想包括他们的姓名、员工 ID、电子邮件地址、部门以及他们工作的国家。（这可以扩展到包括更多信息，例如薪水、电话号码和入职日期。）最初，一个小型数据库是合适的。然而，随着您的工作人员的增加，信息也会增加。一些员工可能有相同的名字或姓氏，或者在同一国家工作。您需要一种方法来管理所有这些员工，以确保数据库中的字段填充了正确的信息和数据类型。

使用关系数据库，我们可以避免数据完整性的问题。我们可以设置多个表，一个用于不同员工的 `accounts`，另一个用于 `countries`。对于这个例子，我们只使用重复的国家名称来演示如何使用 PyQt 的类来处理关系数据库。图 10-6 显示了账户管理 GUI。

该项目分为以下部分：

1.  介绍如何使用 `QSqlDatabase` 连接到数据库以及 `QSqlQuery` 创建查询
2.  一些使用 `QSqlQuery` 与数据库交互的示例
3.  介绍 `QSqlTableModel` 用于无外键的数据库处理
4.  展示如何使用 `QSqlRelationalTableModel` 创建具有外键支持的表
5.  创建账户管理 GUI

![../images/490796_1_En_10_Chapter/490796_1_En_10_Fig6_HTML.jpg](img/490796_1_En_10_Fig6_HTML.jpg)

图 10-6

账户管理 GUI。表的最后一行显示正在将新记录添加到数据库

### 使用 QtSql

在这个第一个示例中，我们将看到如何使用 `QSqlQuery` 创建一个小的数据库，我们将在账户管理 GUI 中查看这个数据库。该数据库有两个表，`accounts` 和 `countries`。这两个表通过 `accounts` 表中的 `country_id` 字段和 `countries` 表中的 `id` 字段相互链接。

# create_database.py

## 导入必要的模块

```python
import sys, random
from PyQt5.QtSql import QSqlDatabase, QSqlQuery
```

## 创建数据库

```python
class CreateEmployeeData:
    """
    创建项目示例数据库。
    该类演示了如何连接到数据库，创建查询，并在这些表中创建表和记录。
    """
    # 创建到数据库的连接。如果数据库文件不存在，
    # 将创建一个新的数据库文件。
    database = QSqlDatabase.addDatabase("QSQLITE") # SQLite 版本 3
    database.setDatabaseName("files/accounts.db")
    if not database.open():
        print("无法打开数据源文件。")
        sys.exit(1) # 错误代码 1 - 表示错误
    query = QSqlQuery()
    # 删除数据库内容，以免有重复
    query.exec_("DROP TABLE accounts")
    query.exec_("DROP TABLE countries")
    # 创建 accounts 表
    query.exec_("""CREATE TABLE accounts (
        id INTEGER PRIMARY KEY AUTOINCREMENT UNIQUE NOT NULL,
        employee_id INTEGER NOT NULL,
        first_name VARCHAR(30) NOT NULL,
        last_name VARCHAR(30) NOT NULL,
        email VARCHAR(40) NOT NULL,
        department VARCHAR(20) NOT NULL,
        country_id VARCHAR(20) REFERENCES countries(id))""")
    # 使用位置绑定将记录插入到数据库中
    query.prepare("""INSERT INTO accounts (
        employee_id, first_name, last_name,
        email, department, country_id)
        VALUES (?, ?, ?, ?, ?, ?)""")
    first_names = ["Emma", "Olivia", "Ava", "Isabella", "Sophia", "Mia", "Charlotte", "Amelia", "Evelyn", "Abigail", "Valorie", "Teesha", "Jazzmin", "Liam", "Noah", "William", "James", "Logan", "Benjamin", "Mason", "Elijah", "Oliver", "Jason", "Lucas", "Michael"]
    last_names = ["Smith", "Johnson", "Williams", "Brown", "Jones", "Garcia", "Miller", "Davis", "Rodriguez", "Martinez", "Hernandez", "Lopez", "Gonzalez", "Wilson", "Anderson", "Thomas", "Taylor", "Moore", "Jackson", "Martin", "Lee", "Perez", "Thompson", "White", "Harris"]
    employee_ids = random.sample(range(1000, 2500), len(first_names))
    countries = {"USA": 1, "India": 2, "China": 3, "France": 4, "Germany": 5}
    country_names = list(countries.keys())
    country_codes = list(countries.values())
    departments = ["Production", "R&D", "Marketing", "HR",
                   "Finance", "Engineering", "Managerial"]
    # 将值添加到要插入 accounts 的查询中
    for f_name in first_names:
        l_name = last_names.pop()
        email = (l_name + f_name[0]).lower() + "@job.com"
        country_id = random.choice(country_codes)
        dept = random.choice(departments)
        employee_id = employee_ids.pop()
        query.addBindValue(employee_id)
        query.addBindValue(f_name)
        query.addBindValue(l_name)
        query.addBindValue(email)
        query.addBindValue(dept)
        query.addBindValue(country_id)
        query.exec_()
    # 创建第二个表，countries
    country_query = QSqlQuery()
    country_query.exec_("""CREATE TABLE countries (
        id INTEGER PRIMARY KEY AUTOINCREMENT UNIQUE NOT NULL,
        country VARCHAR(20) NOT NULL)""")
    country_query.prepare("INSERT INTO countries (country) VALUES (?)")
    # 将值添加到要插入 countries 的查询中
    for name in country_names:
        country_query.addBindValue(name)
        country_query.exec_()
    print("[INFO] 数据库成功创建。")
    sys.exit(0)
```

```python
if __name__ == "__main__":
    CreateEmployeeData()
```

**Listing 10-3** 显示如何使用 `QSqlQuery` 创建查询的示例代码。

要查看此程序创建的数据在表格视图中的示例，请参阅图 10-6。

## 说明

此程序不创建 GUI，所以我们只需要从 `QtSql` 导入 `QSqlDatabase` 和 `QSqlQuery` 类。我们将使用 `QSqlDatabase` 创建允许访问数据库的连接；`QSqlQuery` 可以用于在 PyQt 中执行 SQL 语句。

我们首先在 `CreateEmployeeData` 类中创建到数据库的连接。`addDatabase()` 函数允许您指定要使用的 SQL 驱动程序。本章中的示例使用 SQLite 3，因此我们传递 `QSQLITE` 作为参数。一旦创建 `database` 对象，我们就可以设置其他连接参数，包括我们将要使用的数据库、用户名、密码、主机名和连接端口。对于 SQLite 3，我们只需要使用 `setDatabaseName()` 指定数据库的名称。您还可以创建到数据库的多个连接。

```python
database = QSqlDatabase.addDatabase("QSQLITE")
database.setDatabaseName("files/accounts.db")
```

**注意**

连接是通过其名称引用的，而不是通过数据库的名称。如果您想给数据库命名，请在 `addDatabase()` 方法中将其作为参数传递。如果没有指定名称，则该连接成为默认连接。

如果 `accounts.db` 文件不存在，则将创建该文件。一旦设置参数，就必须调用 `open()` 来激活到数据库的连接。连接在打开之前不能使用。

现在连接已经建立，我们可以开始查询我们的数据库。您通常可能从已经包含数据的数据库开始，但在这个示例中，我们将看到如何使用 SQL 命令创建数据库。要使用 PyQt 查询数据库，我们首先需要创建 `QSqlQuery` 的实例。然后，我们调用 `exec_()` 方法来执行 `query` 中的 SQL 语句。在下面的行中，我们想要删除表 `accounts`：

```python
query = QSqlQuery()
query.exec_("DROP TABLE accounts")
```

接下来，让我们使用 `exec_()` 和 `CREATE TABLE accounts` 创建一个新的 `accounts` 表。每个表条目都将使用 `AUTOINCREMENT` 有自己的唯一 `id`。`accounts` 表将包含有关员工 ID、姓名、姓氏、电子邮件、部门和所在国家的信息。我们还创建了一个 `countries` 表，它包含员工的国籍名称，并使用以下行链接到 `accounts` 表：

```sql
country_id VARCHAR(20) REFERENCES countries(id))
```

`country_id` 引用了 `countries` 表的 `id`。图 10-7 展示了两个表之间的关系。

![../images/490796_1_En_10_Chapter/490796_1_En_10_Fig7_HTML.jpg](img/490796_1_En_10_Fig7_HTML.jpg)

图 10-7

`accounts` 和 `countries` 表之间关系的说明

接下来要做的是将记录插入到我们的表中。我们可以继续使用 `exec_()` 来执行查询，但如果数据库很大，这将变得繁琐。为了同时插入多个记录，我们使用占位符和 `prepare()` 方法将查询与实际插入的值分开。占位符将作为临时变量，允许用户使用相同的 SQL 查询提供不同的数据。在以下代码中，位置占位符是 `?`。PyQt 支持两种占位符语法：ODBC 风格使用 `?` 和 Oracle 风格使用 `:field_name`。

```
query.prepare("""INSERT INTO accounts (
employee_id, first_name, last_name,
email, department, country_id)
VALUES (?, ?, ?, ?, ?, ?)""")
```

每个字段，如 `employee_id` 或 `first_name`，都与一个占位符相关联。由于我们为 `id` 使用了 `AUTOINCREMENT`，因此我们不需要在查询中包含该字段或占位符。

`prepare()` 方法使查询准备就绪以执行。如果查询成功准备，则可以使用 `addBindValue()` 方法将值绑定到字段。

接下来，我们使用 Python 列表和字典创建 `first_name`、`last_name` 和其他字段的值。然后使用 `for` 循环将值绑定到占位符。在每个迭代结束时调用 `exec_()` 将值插入到 `accounts` 表中。以类似的方式准备 `countries` 表。

一旦表被填充，我们调用 `sys.exit(0)` 来退出程序。

### 使用 QSqlQuery 的示例查询

列表 10-4 中的以下代码对于会计经理 GUI 不是必需的，但它提供了更多示例，以了解如何在 PyQt 应用程序中使用 SQL 输入、更新和删除记录。

```
# query_examples.py
# 导入必要的模块
import sys
from PyQt5.QtSql import QSqlDatabase, QSqlQuery
class QueryExamples:
    def __init__(self):
        super().__init__()
        self.createConnection()
        self.exampleQueries()
    def createConnection(self):
        """
        创建到数据库的连接。
        """
        database = QSqlDatabase.addDatabase("QSQLITE")
        database.setDatabaseName("files/accounts.db")
        if not database.open():
            print("无法打开数据源文件。")
            sys.exit(1) # 错误代码 1 - 表示错误
    def exampleQueries(self):
        """
        与数据库交互的示例。
        """
        # 执行一个简单的查询
        query = QSqlQuery()
        query.exec_("SELECT first_name, last_name FROM accounts WHERE employee_id > 2000")
        # 导航结果集
        while (query.next()):
            f_name = str(query.value(0))
            l_name = str(query.value(1))
            print(f_name, l_name)
        # 将单个新记录插入到数据库中
        query.exec_("""INSERT INTO accounts (
employee_id, first_name, last_name,
email, department, country_id)
VALUES (2134, 'Robert', 'Downey', 'downeyr@job.com', 'Managerial', 1)""")
        # 更新数据库中的记录
        query.exec_("UPDATE accounts SET department = 'R&D' WHERE employee_id = 2134")
        # 从数据库中删除记录
        query.exec_("DELETE FROM accounts WHERE employee_id <= 1500")
        sys.exit(0)
if __name__ == "__main__":
    QueryExamples()
```

此代码将修改列表 10-3 中创建的数据库。要查看更改，请运行此代码，然后运行以下示例之一中的代码，以查看表是如何被操作的。

#### 说明

此示例也没有 GUI 窗口。如果您在运行列表 10-3 中的程序之后运行此程序，您将注意到这里的查询是如何修改数据库的。

我们首先创建到 SQLite 3 驱动程序的连接，并添加之前程序中创建的数据库 `accounts.db`。接下来，我们使用 `open()` 完成连接。

在 `exampleQueries()` 中，让我们看看如何使用 `QSqlQuery` 类和 SQL 命令查询数据库。我们创建一个新的 `QSqlQuery` 实例来搜索员工 ID 大于 `2000` 的员工的姓名和姓氏。

```
query.exec_("SELECT first_name, last_name FROM accounts WHERE employee_id > 2000")
```

使用此 `query`，我们可以使用 `first_name` 和 `last_name` 的值来更新或删除记录。要遍历查询的结果，我们使用 `next()`。还可以使用 `previous()`、`first()` 和 `last()` 等其他方法来导航结果。

要插入单个记录，我们可以使用 `INSERT` SQL 命令。您也可以将多个记录添加到数据库中。请参阅列表 10-3 了解如何操作。在此查询中，我们为每个字段插入特定的值。要更新记录，使用 `UPDATE`。我们更新刚插入的员工的 `department` 值。最后，要删除记录，使用 `DELETE`。

### 使用 QSqlTableModel 处理数据

我们最终将创建一个用于可视化数据库内容的 GUI。在这个表中，我们只将可视化 `accounts` 表来演示 `QSqlTableModel` 类，这是一个在您只需要使用单个表且没有与其他表链接时，用于读取和写入数据库记录的有用接口。以下程序将演示如何使用模型/视图编程来查看 SQL 数据库的内容。

我们可以使用 `QSqlQuery` 来完成所有数据库工作，但将此类与 PyQt 的模型/视图范例结合使用，可以让我们设计出使数据管理过程更简单的 GUI。

# table_model.py

导入必要的模块

```python
import os, sys
from PyQt5.QtWidgets import (QApplication, QWidget, QTableView, QVBoxLayout, QMessageBox, QHeaderView)
from PyQt5.QtSql import QSqlDatabase, QSqlTableModel
```

```python
class TableDisplay(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上。
        """
        self.setMinimumSize(1000, 500)
        self.setWindowTitle('SQL Table Model')
        self.createConnection()
        self.createTable()
        self.show()

    def createConnection(self):
        """
        设置数据库连接。
        检查所需的表。
        """
        database = QSqlDatabase.addDatabase("QSQLITE")
        database.setDatabaseName("files/accounts.db")
        if not database.open():
            print("无法打开数据源文件。")
            sys.exit(1) # 错误代码 1 - 表示错误

        # 检查所需的表是否存在于数据库中
        tables_needed = {'accounts'}
        tables_not_found = tables_needed - set(database.tables())
        if tables_not_found:
            QMessageBox.critical(None, 'Error',
                                  f'数据库中缺少以下表：{tables_not_found}')
            sys.exit(1) # 错误代码 1 – 表示错误

    def createTable(self):
        """
        使用模型/视图架构创建表。
        """
        # 创建模型
        model = QSqlTableModel()
        model.setTable('accounts')
        table_view = QTableView()
        table_view.setModel(model)
        table_view.horizontalHeader().setSectionResizeMode(QHeaderView.Stretch)

        # 使用数据填充模型
        model.select()

        # 主布局
        main_v_box = QVBoxLayout()
        main_v_box.addWidget(table_view)
        self.setLayout(main_v_box)

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = TableDisplay()
    sys.exit(app.exec_())
```

Listing 10-5
使用 `QSqlTableModel` 查看 SQL 数据库的代码

图 10-8 显示了数据库内容在表视图中的显示。注意，表头标签显示了在创建数据库时使用的字段名称。我们将在稍后看到如何设置表头标签。此外，`country_id` 列目前只显示与 `countries` 表中不同名称关联的数字。如果您只想显示特定列，以下代码允许您选择要显示的列：

![../images/490796_1_En_10_Chapter/490796_1_En_10_Fig8_HTML.jpg](img/490796_1_En_10_Fig8_HTML.jpg)

图 10-8

使用 `QSqlTableModel` 创建的表

```python
model.setQuery(QSqlQuery("SELECT id, employee_id, first_name, last_name FROM accounts"))
```

#### 说明

首先，通过导入 PyQt 类，包括`QSqlTableModel`，开始使用 PyQt。接下来，创建`TableDisplay`类以显示数据库的内容。

在`createConnection()`方法中，我们连接到数据库，并通过`open()`激活连接。这次，让我们检查我们想要使用的表是否在数据库中。如果找不到这些表，则将显示一个对话框来通知用户，并且程序将关闭。

`QSqlTableModel`和`QTableView`的实例在`createTable()`方法中创建。对于`model`，我们需要使用`setTable()`设置我们想要使用的数据库表。

```python
model.setTable('accounts')
```

接下来，使用`setModel()`设置`table_view`的模型。为了使表格水平扩展以适应视图，我们使用以下行：

```python
table_view.horizontalHeader().setSectionResizeMode(QHeaderView.Stretch)
```

此行还处理窗口调整大小时表格的扩展。

最后，使用`select()`使用数据填充模型。如果您已更改表中的内容但尚未提交，则`select()`将使编辑的项目返回到其先前状态。

### 使用 `QSqlRelationalTableModel`

接下来，我们将看到如何使用 PyQt 的 `QSqlRelationalTableModel` 来处理关系数据库。`QSqlRelationalTableModel`类提供了一个用于查看和编辑 SQL 表中数据的模型，并支持使用外键。外键是用于将表链接在一起的 SQL 约束。列表 10-6 中的应用程序基于列表 10-5 中的先前示例。

# relational_model.py

# 导入必要的模块
import os, sys
from PyQt5.QtWidgets import (QApplication, QWidget, QTableView, QVBoxLayout, QMessageBox, QHeaderView)
from PyQt5.QtSql import (QSqlDatabase, QSqlRelationalTableModel, QSqlRelation)

class TableDisplay(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上。
        """
        self.setMinimumSize(1000, 500)
        self.setWindowTitle('关系表模型')
        self.createConnection()
        self.createTable()
        self.show()

    def createConnection(self):
        """
        设置数据库连接。
        检查所需的表。
        """
        database = QSqlDatabase.addDatabase("QSQLITE")
        database.setDatabaseName("files/accounts.db")
        if not database.open():
            print("无法打开数据源文件。")
            sys.exit(1) # 错误代码 1 - 表示错误
        # 检查我们需要的表是否存在于数据库中
        tables_needed = {'accounts', 'countries'}
        tables_not_found = tables_needed - set(database.tables())
        if tables_not_found:
            QMessageBox.critical(None, '错误',
                                  f'数据库中缺少以下表：{tables_not_found}')
            sys.exit(1) # 错误代码 1 – 表示错误

    def createTable(self):
        """
        使用模型/视图架构创建表。
        """
        # 创建模型
        model = QSqlRelationalTableModel()
        model.setTable('accounts')
        # 设置外键的关系
        model.setRelation(model.fieldIndex('country_id'), QSqlRelation('countries', 'id', 'country'))
        table_view = QTableView()
        table_view.setModel(model)
        table_view.horizontalHeader().setSectionResizeMode(QHeaderView.Stretch)
        # 使用数据填充模型
        model.select()
        # 主布局
        main_v_box = QVBoxLayout()
        main_v_box.addWidget(table_view)
        self.setLayout(main_v_box)

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = TableDisplay()
    sys.exit(app.exec_())

Listing 10-6
使用 `QSqlRelationalTableModel` 查看 SQL 数据库的代码

如果您将图 10-9 与图 10-8 进行比较，您会注意到最后一列的数据已更新为显示国家名称，并且标题已更改为`country`。

![../images/490796_1_En_10_Chapter/490796_1_En_10_Fig9_HTML.jpg](img/490796_1_En_10_Fig9_HTML.jpg)

图 10-9

使用 `QSqlRelationalTableModel` 创建的表格

#### 说明

这次，由于我们正在处理关系数据库和外键，我们需要导入`QSqlRelationalModel`。此外，`QSqlRelation`存储有关 SQL 外键的信息。

我们像以前一样连接到数据库，但这次我们检查了`accounts`和`countries`两个表。接下来，我们创建`QSqlRelationalModel`和`QTableView`类的实例。使用`setTable()`方法，使`model`获取`accounts`表的详细信息。

`accounts`中的`country_id`字段映射到`countries`的 ID 字段。使用`setRelation()`，我们可以使`table_view`向用户展示`countries`的`country`字段。以下代码显示了如何执行此操作，结果如图 10-9 所示：

```
model.setRelation(model.fieldIndex('country_id'), QSqlRelation('countries', 'id', 'country'))
```

程序的其他部分与列表 10-5 相同。

## 账户管理 GUI 解决方案

账户管理 GUI 使用 `QSqlRelationalModel` 来管理`accounts`和`countries`表。我们使用前面学到的概念，并设计了一个具有直接管理数据库功能的 GUI。

账户管理 GUI 允许用户添加、删除和排序表格内容。添加或删除的行也将更新数据库。此示例还简要说明了如何创建用于编辑数据的代理。账户管理 GUI 的代码可以在列表 10-7 中找到。

```
# account_manager.py

# 导入必要的模块
import sys, os
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel,
QPushButton, QComboBox, QTableView, QHeaderView,
QHBoxLayout, QVBoxLayout, QSizePolicy, QMessageBox)
from PyQt5.QtSql import (QSqlDatabase, QSqlQuery,
QSqlRelationalTableModel, QSqlRelation,
QSqlRelationalDelegate)
from PyQt5.QtCore import Qt
from PyQt5.QtGui import QIcon

class AccountManager(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并显示其内容到屏幕上。
        """
        self.setMinimumSize(1000, 600)
        self.setWindowTitle('10.1 – 账户管理 GUI')
        self.createConnection()
        self.createTable()
        self.setupWidgets()
        self.show()

    def createConnection(self):
        database = QSqlDatabase.addDatabase("QSQLITE") # SQLite 版本 3
        database.setDatabaseName("files/accounts.db")
        if not database.open():
            print("无法打开数据源文件。")
            sys.exit(1) # 错误代码 1 - 表示错误
        # 检查所需的表是否存在于数据库中
        tables_needed = {'accounts', 'countries'}
        tables_not_found = tables_needed - set(database.tables())
        if tables_not_found :
            QMessageBox.critical(None, 'Error',
            f'以下表在数据库中缺失: {tables_not_found}')
            sys.exit(1) # 错误代码 1 - 表示错误

    def createTable(self):
        """
        设置模型、表头并填充模型。
        """
        self.model = QSqlRelationalTableModel()
        self.model.setTable('accounts')
        self.model.setRelation(self.model.fieldIndex('country_id'), QSqlRelation('countries', 'id', 'country'))
        self.model.setHeaderData(self.model.fieldIndex('id'), Qt.Horizontal, "ID")
        self.model.setHeaderData(self.model.fieldIndex('employee_id'), Qt.Horizontal, "员工 ID")
        self.model.setHeaderData(self.model.fieldIndex('first_name'), Qt.Horizontal, "名")
        self.model.setHeaderData(self.model.fieldIndex('last_name'), Qt.Horizontal, "姓")
        self.model.setHeaderData(self.model.fieldIndex('email'), Qt.Horizontal, "电子邮件")
        self.model.setHeaderData(self.model.fieldIndex('department'), Qt.Horizontal, "部门")
        self.model.setHeaderData(self.model.fieldIndex('country_id'), Qt.Horizontal, "国家")
        # 使用数据填充模型
        self.model.select()

    def setupWidgets(self):
        """
        创建小部件实例、表格视图并设置布局。
        """
        icons_path = "icons"
        title = QLabel("账户管理系统")
        title.setSizePolicy(QSizePolicy.Fixed, QSizePolicy.Fixed)
        title.setStyleSheet("font: bold 24px")
        add_record_button = QPushButton("添加员工")
        add_record_button.setIcon(QIcon(os.path.join(icons_path, "add_user.png")))
        add_record_button.setStyleSheet("padding: 10px")
        add_record_button.clicked.connect(self.addRecord)
        del_record_button = QPushButton("删除")
        del_record_button.setIcon(QIcon(os.path.join(icons_path, "trash_can.png")))
        del_record_button.setStyleSheet("padding: 10px")
        del_record_button.clicked.connect(self.deleteRecord)
        # 设置排序组合框
        sorting_options = ["按 ID 排序", "按员工 ID 排序", "按名排序", "按姓排序", "按部门排序", "按国家排序"]
        sort_name_cb = QComboBox()
        sort_name_cb.addItems(sorting_options)
        sort_name_cb.currentTextChanged.connect(self.setSortingOrder)
        buttons_h_box = QHBoxLayout()
        buttons_h_box.addWidget(add_record_button)
        buttons_h_box.addWidget(del_record_button)
        buttons_h_box.addStretch()
        buttons_h_box.addWidget(sort_name_cb)
        # 包含编辑按钮的小部件
        edit_buttons = QWidget()
        edit_buttons.setLayout(buttons_h_box)
        # 创建表格视图并设置模型
        self.table_view = QTableView()
        self.table_view.setModel(self.model)
        self.table_view.horizontalHeader().setSectionResizeMode(QHeaderView.Stretch)
        self.table_view.verticalHeader().setSectionResizeMode(QHeaderView.Stretch)
        self.table_view.setSelectionMode(QTableView.SingleSelection)
        self.table_view.setSelectionBehavior(QTableView.SelectRows)
        # 实例化代理
        delegate = QSqlRelationalDelegate(self.table_view)
        self.table_view.setItemDelegate(delegate)
        # 主布局
        main_v_box = QVBoxLayout()
        main_v_box.addWidget(title, Qt.AlignLeft)
        main_v_box.addWidget(edit_buttons)
        main_v_box.addWidget(self.table_view)
        self.setLayout(main_v_box)

    def addRecord(self):
        """
        向表格的最后一行添加新记录。
        """
        last_row = self.model.rowCount()
        self.model.insertRow(last_row)
        id = 0
        query = QSqlQuery()
        query.exec_("SELECT MAX (id) FROM accounts")
        if query.next():
            id = int(query.value(0))

    def deleteRecord(self):
        """
        从表格中删除整行。
        """
        current_item = self.table_view.selectedIndexes()
        for index in current_item:
            self.model.removeRow(index.row())
        self.model.select()

    def setSortingOrder(self, text):
        """
        对表格中的行进行排序。
        """
        if text == "按 ID 排序":
            self.model.setSort(self.model.fieldIndex('id'), Qt.AscendingOrder)
        elif text == "按员工 ID 排序":
            self.model.setSort(self.model.fieldIndex('employee_id'), Qt.AscendingOrder)
        elif text == "按名排序":
            self.model.setSort(self.model.fieldIndex('first_name'), Qt.AscendingOrder)
        elif text == "按姓排序":
            self.model.setSort(self.model.fieldIndex('last_name'), Qt.AscendingOrder)
        elif text == "按部门排序":
            self.model.setSort(self.model.fieldIndex('department'), Qt.AscendingOrder)
        elif text == "按国家排序":
            self.model.setSort(self.model.fieldIndex('country'), Qt.AscendingOrder)
        self.model.select()

if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = AccountManager()
    sys.exit(app.exec_())
```

Listing 10-7
账户管理 GUI 的代码

您的 GUI 应类似于图 10-6 中显示的 GUI。

### 说明

在导入所有需要的 PyQt 类并设置 `AccountManager` 类之后，接下来我们需要连接到 `accounts` 数据库，就像我们之前所做的那样。`createTable()` 方法实例化并设置 `model`，在两个表之间创建外键。`setHeaderData()` 方法通过使用 `fieldIndex()` 定位给定字段名的索引，为每个列应用标签。以下是一个示例：

```
self.model.setHeaderData(self.model.fieldIndex('id'), Qt.Horizontal, "ID")
```

`QTableView` 对象 `table_view` 在 `setupWidgets()` 方法中创建，同时还有 GUI 的标签、按钮和组合框。对于 `table_view`，我们设置了模型和一些参数。表的垂直和水平标题将扩展以适应窗口。`QAbstractItemView.SingleSelection` 只允许用户一次选择一个项目。`QAbstractItemView.SelectRows` 只允许在表中选择行。

两个按钮 `add_record_button` 和 `del_record_button` 发出信号，用于在表中添加和删除行。对于 `addRecord()`，我们使用 `rowCount()` 检查表中的行数，并使用 `insertRow()` 在表视图的末尾插入一个空行。我们查询数据库以找出最大的 `id` 值。如果用户没有在行中输入 `id` 值，则新记录的 `id` 等于最高的 `id` 值加一。对于 `deleteRecord()`，我们获取当前选中行的索引，并使用 `removeRow()` 删除该行。然后我们使用 `select()` 更新模型。

对于 `QComboBox`，当选择更改时，小部件会发出 `currentTextChanged()` 信号。我们使用 `text` 来确定如何设置视图的顺序以显示记录。

在模型/视图架构中，代理提供在视图中绘制项目数据以及为项目模型提供编辑小部件的默认工具。项目代理的外观和编辑小部件可以自定义。对于账户管理 GUI，使用的代理是 `QSqlRelationalDelegate`。此类为其他表的外键字段提供编辑数据的组合框。

```
delegate = QSqlRelationalDelegate(self.table_view)
self.table_view.setItemDelegate(delegate)
```

代理使用的组合框示例可以在图 10-6 的右下角看到。当用户需要从将在视图中显示的 `countries` 表中选择国家时，小部件会出现。

## 摘要

PyQt 为列表、表格和树提供了便利类。当需要查看一般情况下的数据时，`QListWidget`、`QTableWidget` 和 `QTreeWidget` 都很有用。虽然它们对于创建快速编辑数据的界面来说很实用，但如果需要在应用程序中显示一个数据集的多个小部件，则还必须创建一个过程来保持数据集和小部件的一致性。更好的选择是使用 PyQt 的模型/视图架构。

使用模型/视图范式，您可以在单个应用程序中拥有多个视图，它们协同工作以查看和更新数据库。您还可以通过代理对编辑小部件和视图中的项目的外观有更多的控制。

有不同格式的存储和管理数据。一个例子是 CSV 格式，它方便读取、解析和存储较小的数据集。然而，对于包含多个具有关系特性的表的较大数据库，使用 SQL 的关系数据库管理系统是管理数据的更佳选择。SQL 允许用户选择可能在不同表中共享的信息，以及轻松地插入、更新和删除现有记录。

模型/视图架构对于与 SQL 数据库一起使用非常有用，提供了连接数据库和查看其内容的必要工具。PyQt 为与 SQL 数据库一起使用提供了三个模型。对于没有外键支持的可编辑数据模型，请使用 `QSqlTableModel`。如果您有具有关系属性的表，请使用 `QSqlRelationalTableModel`。最后，当您只需要读取查询的结果而不进行编辑时，`QSqlQueryModel` 非常有益。

在本书的整个过程中，我们查看了一些可以通过使用 SQL 连接到数据库而受益极大的应用程序。第 3 章的登录 GUI 可以连接到数据库以检索用户名和密码。第 4 章的待办事项 GUI 可以完全重新设计，包括一个 `QCalendarWidget`（在第 12 章中介绍），该小部件通过使用数据库来跟踪事件。还有第 6 章的披萨订购 GUI。您可以为存储客户信息实现数据库，使用关系数据库添加新客户、更新现有客户并防止数据重复。

在第 11 章中，我们将简要介绍 PyQt 中的多线程。

脚注 1