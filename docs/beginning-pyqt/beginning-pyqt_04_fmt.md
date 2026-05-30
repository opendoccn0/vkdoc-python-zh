# 4. 学习布局管理

前几章为您在 PyQt5 中开始学习打下了基础，您学习了如何通过添加按钮（`QPushButton`）和复选框（`QCheckBox`）等小部件来创建具有更多功能的 GUI。为了避免继续向您展示 PyQt 的众多小部件，我们花点时间学习一下各种布局管理器，这将有助于我们今后少些麻烦。

**布局管理**是我们安排窗口中小部件的方式。这可能涉及许多不同的因素，包括大小和位置、调整大小处理以及添加或删除小部件。对于查看您应用程序的用户来说，布局管理也非常重要。在互联网上快速搜索“最差的 GUI 布局”，您将看到许多应用程序被挤满了小部件，没有任何明确的理由。

**布局管理器**是一个包含我们可以用来在窗口内排列小部件的方法的类。它们对于在子小部件和父小部件之间进行通信以更有效地利用窗口空间非常有用。

在本章中，我们将探讨 PyQt 中可用于布局管理的四种方法：

1. 使用 `move()` 进行绝对定位。
2. `QBoxLayout`，它对于创建具有水平或垂直布局的简单 GUI 非常有用。
3. `QFormLayout` 是一个方便的布局，用于制作应用程序表单。
4. `QGridLayout` 允许通过指定 x 和 y 坐标值来更精确地控制小部件的排列。

本章还将涵盖嵌套布局的概念，以创建更复杂的应用程序。

我们还将查看一些新的小部件和类：

*   `QTextEdit` – 与 `QLineEdit` 类似，但创建了一个具有更多空间文本输入字段
*   `QFileDialog` – PyQt 的原生文件对话框，允许用户打开或保存文件
*   `QButtonGroup` – 用于组织按钮和复选框小部件
*   `QSpinBox` – 一个显示用户可以循环的整数值的文本框
*   `QComboBox` – 以下拉式小部件的形式呈现选项列表

为了使本章的内容更容易理解，让我们首先查看一些使用布局管理器的关键概念。

## 选择布局管理器

设置布局管理器或更改我们想要在应用程序中使用的布局管理器并不困难。

当您在程序开始时导入模块时，请确保还包括您想要使用的布局管理器，如下所示：

```python
from PyQt5.QtWidgets import (QApplication, QWidget, QHBoxLayout, QFormLayout)
```

在这里，我们导入了来自 `QtWidgets` 的 `QHBoxLayout` 和 `QFormLayout` 类。然后，为了在父窗口或小部件内设置特定的布局管理器，我们首先必须创建该布局管理器的一个实例。在下面的代码中，我们调用 `QVBoxLayout` 并使用 `setLayout()` 在父窗口中设置布局。

```python
v_box = QVBoxLayout()
parent_window.setLayout(v_box)
```

使用布局管理器不是必需的，但为了使您的应用程序更容易组织并在必要时重新排列，这绝对是一个好主意。

### 自定义布局

您已经选择了布局管理器。您已经创建了小部件。您如何将它们添加到窗口中？

```python
name = QTextEdit()
v_box.addWidget(name)
```

在这段代码中，我们创建了一个 `QTextEdit` 小部件，然后调用 `addWidget()` 方法将其添加到布局中。在添加子小部件之前，请务必考虑父窗口或小部件正在使用哪种类型的布局管理器。对于每个布局管理器，某些参数可能会更改，或者您可能需要调用不同的方法来添加小部件，但概念是相同的 – 创建一个小部件，然后将该小部件添加到您的布局中。我们将在介绍每个特定管理器时详细介绍。

如果您需要创建一个更复杂的应用程序，其中小部件以水平、垂直或甚至以网格的形式排列，那么在 PyQt 中嵌套布局也是可能的。**嵌套布局**涉及在一个布局管理器内部放置另一个布局管理器。这可以通过调用 `addLayout()` 方法并传递布局名称作为参数来实现。

使用布局管理器的一个好处是，当您调整窗口大小时，窗口中的小部件将相应地调整。然而，每个布局管理器都有自己确定小部件间距、对齐、大小或边框的方式。这些都可以进行操作，我们将在即将到来的项目中查看其中的一些方法。

## 绝对定位 – Move( )

虽然许多人会推荐使用布局管理器，但您当然可以不使用它们来创建布局。这种想法被称为**绝对定位**，它涉及为每个小部件指定大小和位置值。这是我们之前在章节中使用 `move()` 来排列小部件时所使用的方法。

如果您决定使用绝对定位，请记住一些缺点。首先，调整主窗口大小不会导致其中小部件调整其大小或位置。另一件需要记住的事情是操作系统之间的差异，例如字体和字体大小可能会极大地改变我们 GUI 的外观和布局。

绝对定位对于设置包含在其他小部件中的小部件的位置和大小值非常有用。

### 项目 4.1 – 基本记事本 GUI

对于我们的第一个项目，让我们看看如何创建一个简单的界面，一个记事本 GUI，以演示如何使用绝对定位。记事本是一种捕捉我们的想法或做笔记的方式。它通常从空白开始，我们逐行填写信息。数字记事本的优点是我们可以比用真正的纸张更容易地输入和编辑文本。电子记事本不仅包括一个空白区域来书写，而且还在 GUI 窗口的顶部提供工具，可以帮助打开、保存或编辑笔记。

该项目，如图 4-1 所示，为我们记事本 GUI 打下了基础。在第 5 章，我们将探讨如何通过创建菜单界面和添加编辑工具来改进此示例。

![../images/490796_1_En_4_Chapter/490796_1_En_4_Fig1_HTML.jpg](img/490796_1_En_4_Fig1_HTML.jpg)

图 4-1 基本记事本 GUI

### QTextEdit 小部件

如果我们要创建一个记事本 GUI，那么我们需要一个文本输入字段，允许我们一次输入和编辑多行文本。

`QTextEdit` 小部件允许用户输入文本，无论是纯文本还是富文本，并允许编辑，如复制、粘贴或剪切。该小部件可以处理字符或文本段落。段落只是被折叠到小部件中并带有换行符的长字符串。`QTextEdit` 还适用于显示列表、图像和表格或使用 HTML 显示文本的界面。

查看记事本 GUI 的解决方案代码，了解如何创建 `QTextEdit` 小部件。

### The QFileDialog Class

`QFileDialog` 类可以用来选择您计算机上找到的文件或目录。这可以用于定位和打开文件，或者查找一个目录来保存文件并为文件命名。

要打开文件，我们调用 `getOpenFileName()` 方法，设置父窗口，为对话框创建标题，显示特定目录的内容，并显示与字符串 `"All Files (*);;Text Files (*.txt)"` 中给出的模式匹配的文件。您还可以显示图像或其他文件类型。

```python
file_name = QFileDialog.getOpenFileName(self, 'Open File', "/Users/user_name/Desktop/","All Files (*);;Text Files (*.txt)")
```

保存文件的方式类似。

```python
file_name = QFileDialog.getSaveFileName(self, 'Save File', "/Users/user_name/Desktop/","All Files (*);;Text Files (*.txt)")
```

出现的对话框的外观也将反映您所使用的系统类型。要更改这些属性，您可以访问 `QFileDialog.Options()` 并更改对话框属性和外观。

```python
options = QFileDialog.Options()
options = QFileDialog.DontUseNativeDialog # 默认使用原生对话框
```

### Basic Notepad GUI Solution

对于这个项目，GUI 将由三个小部件组成，两个 `QPushButton` 和一个 `QTextEdit` 字段（见清单 4-1）。用户可以选择新按钮来清除行编辑字段中的文本，或者通过点击保存按钮并打开对话框来保存文本。

# notepad.py

## 导入必要的模块

```python
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QPushButton, QTextEdit, QMessageBox, QFileDialog)
```

## Notepad 类

```python
class Notepad(QWidget):
    def __init__(self): # 构造函数
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上
        """
        self.setGeometry(100, 100, 300, 400)
        self.setWindowTitle('4.1 – 记事本 GUI')
        self.notepadWidgets()
        self.show()

    def notepadWidgets(self):
        """
        创建记事本 GUI 的小部件并将它们排列在窗口中
        """
        # 创建用于编辑菜单的按钮
        new_button = QPushButton("新建", self)
        new_button.move(10, 20)
        new_button.clicked.connect(self.clearText)

        save_button = QPushButton("保存", self)
        save_button.move(80, 20)
        save_button.clicked.connect(self.saveText)

        # 创建文本编辑字段
        self.text_field = QTextEdit(self)
        self.text_field.resize(280, 330)
        self.text_field.move(10, 60)

    def clearText(self):
        """
        如果点击了新建按钮，将显示对话框询问用户是否要清除文本编辑字段。
        """
        answer = QMessageBox.question(self, "清除文本",
            "您想要清除文本吗？", QMessageBox.No | QMessageBox.Yes,
            QMessageBox.Yes)
        if answer == QMessageBox.Yes:
            self.text_field.clear()
        else:
            pass

    def saveText(self):
        """
        如果点击了保存按钮，将显示对话框以将文本编辑字段中的文本保存到文本文件。
        """
        options = QFileDialog.Options()
        notepad_text = self.text_field.toPlainText()
        file_name, _ = QFileDialog.getSaveFileName(self, '保存文件', "","All Files (*);;Text Files (*.txt)", options=options)
        if file_name:
            with open(file_name, 'w') as f:
                f.write(notepad_text)

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = Notepad()
    sys.exit(app.exec_())
```

清单 4-1 创建记事本 GUI 的代码

我们的记事本如图 4-1 所示。小部件中显示的文本表明 `QLineEdit` 小部件可以支持不同的字体、颜色和文本大小。

### 解释

当您使用绝对定位时，可以将窗口视为一个网格，其中左上角具有 x 和 y 坐标（0, 0）。如果您创建一个高度等于 100 且宽度也等于 100 的窗口，则右下角的值为（99, 99）。要使用 `move()` 方法排列小部件，您需要指定在高度和宽度范围内的值。

例如，`new_button` 按钮创建并定位如下：

```python
new_button = QPushButton("新建", self)
new_button.move(10, 20) # x = 10, y = 20
```

清单 4-1 中创建了三个小部件，两个按钮和一个用于输入文本的 `QTextEdit` 小部件。我们可以使用按钮来清除文本或保存我们输入的文本。

当用户点击 `save_button` 时，将调用 `saveText()` 方法，该方法显示类似于图 4-2 所示的 `QFileDialog`。

![../images/490796_1_En_4_Chapter/490796_1_En_4_Fig2_HTML.jpg](img/490796_1_En_4_Fig2_HTML.jpg)

图 4-2 打开以从记事本 GUI 保存文本的 `QFileDialog` 窗口

文本文件的显示如图 4-3 所示。由于我们将文件保存为文本文件，它丢失了一些信息，但仍然保留了间距和由换行符分隔的段落。为了保留丰富的文本信息，您可以使用 HTML 保存文件。这将在第 5 章中介绍。

![../images/490796_1_En_4_Chapter/490796_1_En_4_Fig3_HTML.jpg](img/490796_1_En_4_Fig3_HTML.jpg)

图 4-3 显示从记事本 GUI 保存的文本的文本文件

## The QHBoxLayout and QVBoxLayout Classes

使用 `QBoxLayout` 类可以轻松地排列小部件。PyQt 有两种不同的 `QBoxLayout` 样式，`QHBoxLayout` 和 `QVBoxLayout`：

*   **`QHBoxLayout`** – 用于在窗口中从左到右水平排列小部件
*   **`QVBoxLayout`** – 用于在窗口中从上到下垂直排列小部件

仅使用其中一种布局管理器即可创建基本的 GUI，但真正的潜力来自于能够将两者结合起来创建更复杂的布局。我们可以将它们结合起来，以及使用 `addStretch()` 方法，将小部件放置在窗口的任何位置。将 `addStretch()` 视为一个可调整的空白空间，可用于帮助排列小部件相对于彼此或帮助将小部件放置在窗口中。

在以下项目中，我们将探讨如何在同一个程序中使用 `QHBoxLayout` 和 `QVBoxLayout` 来创建一个简单的调查 GUI 应用程序。

### 项目 4.2 – 调查 GUI

创建一个调查以从用户收集数据对于企业或研究非常有用。在以下项目中，我们将探讨如何使用 `QBoxLayout` 类创建一个简单的窗口，该窗口向用户显示一个问题，并允许他们选择一个答案。

根据个人经验，Python 语言非常适合自动化重复性任务。在大学期间，我需要从近一千名参与者那里收集数据，以研究他们如何在体育赛事中花钱的市场趋势。为了我的研究，我决定创建一个应用程序，该应用程序会向用户提问，然后将他们的答案存储在 Python 列表中。当参与者完成调查时，他们的答案将被写入文件。这极大地帮助了我在需要使用相同数据创建图表和图表时。

图 4-4 显示了我们在项目 4.2 中将要制作的程序。

![../images/490796_1_En_4_Chapter/490796_1_En_4_Fig4_HTML.jpg](img/490796_1_En_4_Fig4_HTML.jpg)

图 4-4 调查 GUI

### QButtonGroup 类

你可能经常需要将几个复选框或按钮分组在一起，以便更容易地管理它们。幸运的是，PyQt 提供了 `QButtonGroup` 类来帮助您不仅可以将按钮分组和排列在一起，而且还可以使按钮互斥。如果您只想一次只允许一个复选框被选中，这也很有用。

`QButtonGroup` 实际上不是一个小部件，而是一个容器，您可以在其中添加小部件。因此，您实际上不能将 `QButtonGroup` 添加到布局中。以下代码显示了如何在您的应用程序中导入和设置 `QButtonGroup` 的方法：

```python
from PyQt5.QtWidgets import QButtonGroup, QCheckBox

b_group = QButtonGroup() # 创建 QButtonGroup 实例

# 创建两个复选框
cb_1 = QCheckBox("CB 1")
cb_2 = QCheckBox("CB 2")

# 将复选框添加到 QButtonGroup
b_group.addButton(cb_1)
b_group.addButton(cb_2)

# 将组中的所有按钮连接到一个信号
b_group.buttonClicked.connect(cbClicked)

def cbClicked(cb):
    print(cb)
```

在上面的代码中，我们创建了两个 `QCheckBox` 小部件，并使用 `addButton()` 方法将它们添加到 `QButtonGroup` 中。为了使按钮互斥，我们检查是否发送信号的不是每个单独的按钮，而是按钮组。这是通过以下方式完成的：

```python
b_group.buttonClicked.connect(cbClicked)
```

### 调查 GUI 解决方案

调查 GUI 由 `QLabel` 小部件组成，用于显示标题、问题和每个复选框的评分标签。对于窗口中的复选框，每个标签旁边的文本可以留空，但数字被保留作为对用户的视觉提示。一旦用户选择了一个选项，他们可以使用 `QPushButton`（见清单 4-2）关闭窗口。

```python
# survey.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel, QPushButton, QCheckBox, QButtonGroup, QHBoxLayout, QVBoxLayout)
from PyQt5.QtGui import QFont

class DisplaySurvey(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并显示其内容到屏幕
        """
        self.setGeometry(100, 100, 400, 230)
        self.setWindowTitle('4.2 – Survey GUI')
        self.displayWidgets()
        self.show()

    def displayWidgets(self):
        """
        使用 QHBoxLayout 和 QVBoxLayout 设置小部件。
        """
        # 创建标签和按钮小部件
        title = QLabel("Restaurant Name")
        title.setFont(QFont('Arial', 17))
        question = QLabel("How would you rate your service today?")

        # 创建水平布局
        title_h_box = QHBoxLayout()
        title_h_box.addStretch()
        title_h_box.addWidget(title)
        title_h_box.addStretch()

        ratings = ["Not Satisfied", "Average", "Satisfied"]

        # 创建复选框并将它们添加到水平布局，并在小部件两侧添加可伸缩空间
        ratings_h_box = QHBoxLayout()
        ratings_h_box.setSpacing(60) # 设置水平布局中小部件之间的间距
        ratings_h_box.addStretch()
        for rating in ratings:
            rate_label = QLabel(rating, self)
            ratings_h_box.addWidget(rate_label)
        ratings_h_box.addStretch()

        cb_h_box = QHBoxLayout()
        cb_h_box.setSpacing(100) # 设置水平布局中小部件之间的间距
        # 创建按钮组以包含复选框
        scale_bg = QButtonGroup(self)
        cb_h_box.addStretch()
        for cb in range(len(ratings)):
            scale_cb = QCheckBox(str(cb), self)
            cb_h_box.addWidget(scale_cb)
            scale_bg.addButton(scale_cb)
        cb_h_box.addStretch()

        # 当复选框被点击时检查信号
        scale_bg.buttonClicked.connect(self.checkboxClicked)

        close_button = QPushButton("Close", self)
        close_button.clicked.connect(self.close)

        # 创建垂直布局并将小部件和 h_box 布局添加到其中
        v_box = QVBoxLayout()
        v_box.addLayout(title_h_box)
        v_box.addWidget(question)
        v_box.addStretch(1)
        v_box.addLayout(ratings_h_box)
        v_box.addLayout(cb_h_box)
        v_box.addStretch(2)
        v_box.addWidget(close_button)

        # 设置窗口的主布局
        self.setLayout(v_box)

    def checkboxClicked(self, cb):
        """
        打印选中的复选框的文本。
        """
        print("{} Selected.".format(cb.text()))

if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = DisplaySurvey()
    sys.exit(app.exec_())
```

清单 4-2 创建调查 GUI 的代码

调查 GUI 可以在图 4-4 中看到。

#### 说明

在导入所有 PyQt 类并设置 `DisplaySurvey` 类之后，我们首先创建了一些标签，设置了评分标签的文本，并创建了 `close_button`。

该应用程序由三个单独的 `QHBoxLayout` 对象组成——`title_h_box`、`ratings_h_box` 和 `cb_h_box`——以及一个单一的 `QVBoxLayout` 布局，`v_box`。对于此 GUI，`v_box` 将作为所有其他小部件和布局的容器，从上到下垂直排列。

##### 组合盒布局和排列小部件

当我们说组合布局时，我们真正意味着的是将一种类型的盒布局嵌套在另一种类型中，以获得垂直或水平布局的好处。

以下代码片段显示了如何创建一个 `QHBoxLayout` 对象并向其中添加一个小部件：

```python
# 创建水平布局
title_h_box = QHBoxLayout()
title_h_box.addStretch()
title_h_box.addWidget(title)
title_h_box.addStretch()
```

`addStretch()` 方法类似于一个不可见的小部件，可以用来帮助在布局管理器中排列小部件。`QHBoxLayout` 中的小部件按从左到右的顺序组织，因此 `title_h_box` 中添加了 `addStretch` 到左侧，`title` 在中间，另一个 `addStretch` 到右侧。这使 `title` 在 `title_h_box` 中居中。

为了将评分标签和复选框添加到窗口中，为每个标签和复选框创建了一个单独的 `QHBoxLayout`。使用 `setSpacing()` 方法在小部件之间添加了间距，这对于在布局内部创建固定数量的空间很有用。

将布局或小部件添加到父布局与更改调用的方法一样简单。

```python
v_box = QVBoxLayout() # 创建垂直布局
v_box.addLayout(title_h_box) # 添加水平布局
v_box.addWidget(question) # 添加小部件
```

## `QFormLayout` 类

在第 3 章节中，我们探讨了如何创建新的用户 GUI（项目 3.2），该 GUI 会收集用户的信息。在那个项目中，每一行都由左侧的 `QLabel` 小部件和右侧的 `QLineEdit` 小部件组成。然后，它们使用绝对定位排列在窗口中。

对于需要创建表单以从用户收集信息的情况，PyQt 提供了 `QFormLayout` 类。它是一个布局类，将子小部件排列成两列布局，左侧列包含标签，右侧列包含输入字段小部件，如 `QLineEdit` 或 `QSpinBox`。`QFormLayout` 类使设计这类 GUI 非常方便。

### 项目 4.3 – 应用表单 GUI

我们都在某个时候填写过申请表，比如申请工作、申请上大学、申请汽车保险或开设新银行账户。

对于这个项目，让我们看看如何创建一个可以用于在医院预约的申请表，如图 4-5 所示。在填写电子申请时，您可以将许多不同的小部件组合起来，不仅可以减小窗口的大小，还可以最大限度地减少通常在纸质申请上看到的文本的杂乱。

在开始创建申请表之前，我们应该了解两个新小部件——`QSpinBox` 和 `QComboBox`——我们将它们用于应用程序 GUI。

![../images/490796_1_En_4_Chapter/490796_1_En_4_Fig5_HTML.jpg](img/490796_1_En_4_Fig5_HTML.jpg)

图 4-5 应用表单 GUI

### `QSpinBox` 和 `QComboBox` 小部件

与其使用 `QLineEdit` 小部件让用户输入信息，有时你可能希望他们只能从预定的值列表中选择。`QSpinBox` 和 `QComboBox` 小部件都非常有用，可以处理这类任务。

`QSpinBox` 创建一个类似于文本框的对象，但允许用户通过在控件中输入值或单击上下箭头来选择整数值。您还可以编辑值的范围，设置箭头被单击时的步长，设置起始值，甚至可以在框中添加前缀或后缀。PyQt 中还有其他类型的微调框，例如 `QDateEdit`，用于选择日期和时间值。

**QComboBox** 是一种显示用户可以选择的选项列表的方式。当用户单击箭头按钮时，会弹出一个下拉列表，显示可能的选项集合。

在列表 4-3 中，我们将查看如何创建这两种类型的对象，将它们添加到我们的布局中，并了解如何使用 `QSpinBox` 中的值来更新 GUI 窗口中的其他控件。

```python
# spin_combo_boxes.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel, QComboBox, QSpinBox, QHBoxLayout, QVBoxLayout)
from PyQt5.QtGui import QFont
from PyQt5.QtCore import Qt

class SelectItems(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并在屏幕上显示其内容
        """
        self.setGeometry(100, 100, 300, 200)
        self.setWindowTitle('ComboBox 和 SpinBox')
        self.itemsAndPrices()
        self.show()

    def itemsAndPrices(self):
        """
        创建控件，以便用户可以从组合框中选择一个项目，并从微调框中选择一个价格
        """
        info_label = QLabel("Select 2 items you had for lunch and their prices.")
        info_label.setFont(QFont('Arial', 16))
        info_label.setAlignment(Qt.AlignCenter)

        self.display_total_label = QLabel("Total Spent: $")
        self.display_total_label.setFont(QFont('Arial', 16))
        self.display_total_label.setAlignment(Qt.AlignRight)

        # 创建食品项目列表并将这些项目添加到两个单独的组合框中
        lunch_list = ["egg", "turkey sandwich", "ham sandwich", "cheese", "hummus", "yogurt", "apple", "banana", "orange", "waffle", "baby carrots", "bread", "pasta", "crackers", "pretzels", "pita chips", "coffee", "soda", "water"]
        lunch_cb1 = QComboBox()
        lunch_cb1.addItems(lunch_list)
        lunch_cb2 = QComboBox()
        lunch_cb2.addItems(lunch_list)

        # 创建两个单独的价格微调框
        self.price_sb1 = QSpinBox()
        self.price_sb1.setRange(0,100)
        self.price_sb1.setPrefix("$")
        self.price_sb1.valueChanged.connect(self.calculateTotal)

        self.price_sb2 = QSpinBox()
        self.price_sb2.setRange(0,100)
        self.price_sb2.setPrefix("$")
        self.price_sb2.valueChanged.connect(self.calculateTotal)

        # 创建水平框以容纳组合框和微调框
        h_box1 = QHBoxLayout()
        h_box2 = QHBoxLayout()
        h_box1.addWidget(lunch_cb1)
        h_box1.addWidget(self.price_sb1)
        h_box2.addWidget(lunch_cb2)
        h_box2.addWidget(self.price_sb2)

        # 将控件和布局添加到 QVBoxLayout
        v_box = QVBoxLayout()
        v_box.addWidget(info_label)
        v_box.addLayout(h_box1)
        v_box.addLayout(h_box2)
        v_box.addWidget(self.display_total_label)
        self.setLayout(v_box)

    def calculateTotal(self):
        """
        计算并显示从微调框中得到的总价，并更改 QLabel 中显示的值
        """
        total = self.price_sb1.value() + self.price_sb2.value()
        self.display_total_label.setText("Total Spent: ${}".format(str(total)))

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = SelectItems()
    sys.exit(app.exec_())
```

列表 4-3
创建 `QSpinBox` 和 `QComboBox` 小部件的代码

您的窗口应类似于图 4-6 中所示。

![../images/490796_1_En_4_Chapter/490796_1_En_4_Fig6_HTML.jpg](img/490796_1_En_4_Fig6_HTML.jpg)

图 4-6
显示如何创建 `QSpinBox` 和 `QComboBox` 小部件的 GUI

#### 说明

此应用程序的代码也是 PyQt 中创建嵌套布局的另一个示例。在这里，我们创建了两个 `QHBoxLayout` 实例并将它们添加到一个垂直布局中。

我们创建了两个单独的组合框，`lunch_cb1` 和 `lunch_cb2`，并使用 `addItems()` 方法将我们想要显示的项目列表添加到每个组合框中。然后创建了两个单独的微调框，`price_sb1` 和 `price_sb2`。

```python
self.price_sb1.setRange(0,100)
self.price_sb1.setPrefix("$")
```

`setRange()` 方法用于设置微调框的上限和下限，而 `setPrefix()` 可以用于在文本框中显示其他文本，在这种情况下是一个美元符号。这可以帮助用户更好地了解控件的目的。所有这些控件都添加到两个单独的水平布局 `h_box1` 和 `h_box2` 中。

注意
由于两个 `QComboBox` 对象和两个 `QSpinBox` 对象都包含相同的值，你可能会有这样的冲动：在将它们添加到 `QVBoxLayout` 时重复使用它们。这是不可行的。当你将一个项目添加到一个控件或布局中时，该控件就拥有了该项目的所有权。这意味着你不能将一个项目添加到多个控件或布局中。你需要创建一个新的实例。

最后，当我们更改微调框中的值时，它们都会发送一个连接到 `calculateTotal()` 方法的信号。这将动态更新窗口中 `display_total_label` 的值。

### 应用表单 GUI 解决方案

应用表单 GUI 由多个不同的小部件组成，包括 `QLabel`、`QLineEdit`、`QSpinBox`、`QComboBox`、`QTextEdit` 和 `QPushButton`（列表 4-4）。使用 `QFormLayout` 管理器也可以嵌套布局。

# application.py

# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel, QPushButton, QFormLayout, QLineEdit, QTextEdit, QSpinBox, QComboBox, QHBoxLayout)
from PyQt5.QtGui import QFont
from PyQt5.QtCore import Qt

class GetApptForm(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并显示其内容到屏幕
        """
        self.setGeometry(100, 100, 300, 400)
        self.setWindowTitle('4.3 – 应用表单 GUI')
        self.formWidgets()
        self.show()

    def formWidgets(self):
        """
        创建将在应用表单中使用的部件。
        """
        # 创建部件
        title = QLabel("预约提交表单")
        title.setFont(QFont('Arial', 18))
        title.setAlignment(Qt.AlignCenter)

        name = QLineEdit()
        name.resize(100, 100)

        address = QLineEdit()

        mobile_num = QLineEdit()
        mobile_num.setInputMask("000-000-0000;")

        age_label = QLabel("年龄")
        age = QSpinBox()
        age.setRange(1, 110)

        height_label = QLabel("身高")
        height = QLineEdit()
        height.setPlaceholderText("cm")

        weight_label = QLabel("体重")
        weight = QLineEdit()
        weight.setPlaceholderText("kg")

        gender = QComboBox()
        gender.addItems(["男", "女"])

        surgery = QTextEdit()
        surgery.setPlaceholderText("用逗号分隔")

        blood_type = QComboBox()
        blood_type.addItems(["A", "B", "AB", "O"])

        hours = QSpinBox()
        hours.setRange(1, 12)

        minutes = QComboBox()
        minutes.addItems([":00", ":15", ":30", ":45"])

        am_pm = QComboBox()
        am_pm.addItems(["上午", "下午"])

        submit_button = QPushButton("提交预约")
        submit_button.clicked.connect(self.close)

        # 创建水平布局并将年龄、身高和体重添加到 h_box
        h_box = QHBoxLayout()
        h_box.addSpacing(10)
        h_box.addWidget(age_label)
        h_box.addWidget(age)
        h_box.addWidget(height_label)
        h_box.addWidget(height)
        h_box.addWidget(weight_label)
        h_box.addWidget(weight)

        # 创建水平布局并添加时间信息
        desired_time_h_box = QHBoxLayout()
        desired_time_h_box.addSpacing(10)
        desired_time_h_box.addWidget(hours)
        desired_time_h_box.addWidget(minutes)
        desired_time_h_box.addWidget(am_pm)

        # 创建表单布局
        app_form_layout = QFormLayout()

        # 将所有部件添加到表单布局
        app_form_layout.addRow(title)
        app_form_layout.addRow("全名", name)
        app_form_layout.addRow("地址", address)
        app_form_layout.addRow("手机号码", mobile_num)
        app_form_layout.addRow(h_box)
        app_form_layout.addRow("性别", gender)
        app_form_layout.addRow("既往手术", surgery)
        app_form_layout.addRow("血型", blood_type)
        app_form_layout.addRow("期望时间", desired_time_h_box)
        app_form_layout.addRow(submit_button)

        self.setLayout(app_form_layout)

if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = GetApptForm()
    sys.exit(app.exec_())
```

列表 4-4
创建应用表单 GUI 的代码

完成时，你的 GUI 应类似于图 4-5。

注意

根据你所工作的系统，窗口中部件的外观和布局可能会有所不同。

## 说明

使用 `QFormLayout` 类相当简单。在 `formWidgets()` 方法中，将用于此 GUI 的部件在开始时实例化。需要指出的是 `mobile_num` 行编辑对象。

任何类型的字符都可以自然地输入到 `QLineEdit` 输入字段中。但是，如果你想限制字符的类型、大小或输入方式，则可以通过调用 `setInputMask()` 方法创建一个输入掩码。`setInputMask()` 还可以用来设置字符的最大数量。

此应用程序的两个部分部件是水平排列的。对于这些部件，我们将它们添加到 `QHBoxLayout` 对象中。

通过以下方式创建 `QFormLayout` 对象：

```python
app_form_layout = QFormLayout()
```

接下来，使用 `addRow()` 方法将所有部件和布局添加到表单布局中。最后，使用 `self.setLayout(app_form_layout)` 设置窗口的布局。

以下是可以将部件和布局添加到 `QFormLayout` 对象的方式：

```python
form_layout.addRow(QWidget)
form_layout.addRow("text", QWidget)
form_layout.addRow(layout)
```

第一个将添加一个部件，并可能导致它拉伸以适应窗口。第二个将文本及其部件放入两列布局中。最后一个可以用来嵌套布局。

## `QGridLayout` 类

`QGridLayout` 布局管理器用于将部件排列成行和列，类似于电子表格或矩阵。布局管理器将其父窗口或部件内的空间根据该行（或列）中部件的大小进行划分。在部件之间添加空间、创建边框或拉伸部件跨越多行或多列也是可能的。

了解如何使用 `QGridLayout` 添加和操作部件也更容易。布局管理器的网格从值 `(0, 0)` 开始，这是最左上角的单元格。要添加位于其下方的部件（下一行），只需将 1 加到左值上，`(1, 0)`。要继续向下移动行，继续增加左值。要移动到列，增加右值。

让我们看看如何使用 `QGridLayout` 制作待办事项列表。

### 项目 4.4 – 待办事项列表 GUI

我们都有每天必须做的事情，我们中的许多人需要一种方法来帮助我们组织繁忙的生活。对于这个项目，我们将查看创建待办事项列表的基本布局。

一些待办事项列表按一天的小时数、按目标的重要性或按我们可能需要在该天、一周甚至一个月内完成的各项任务进行划分。一旦目标完成，我们需要某种方法来勾选任务或删除它。

该项目将包括一个由两部分组成的待办事项列表，左侧是你必须做的事情列表，右侧是日常预约。必须做的事情将包括 `QCheckBox` 和 `QLineEdit` 小部件。预约将分为上午、中午和晚上三个部分，并使用 `QTextEdit` 小部件为用户提供一个区域来写下他们的任务。您可以在图 4-7 中看到我们将要构建的 GUI。

![../images/490796_1_En_4_Chapter/490796_1_En_4_Fig7_HTML.jpg](img/490796_1_En_4_Fig7_HTML.jpg)

图 4-7

待办事项列表 GUI

### 待办事项列表 GUI 解决方案

对于这个项目（列表 4-5），我们将主要关注如何使用 `QGridLayout` 类作为主布局来创建 GUI 和排列小部件。此项目还包括用于“预约”布局的嵌套 `QVBoxLayout`。

# todolist.py

```python
# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QLabel, QTextEdit, QLineEdit, QPushButton, QCheckBox, QGridLayout, QVBoxLayout)
from PyQt5.QtGui import QFont
from PyQt5.QtCore import Qt

class ToDoList(QWidget):
    def __init__(self): # 构造函数
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并显示其内容到屏幕
        """
        self.setGeometry(100, 100, 500, 350)
        self.setWindowTitle('4.4 – 待办事项列表 GUI')
        self.setupWidgets()
        self.show()

    def setupWidgets(self):
        """
        创建待办事项列表 GUI 的小部件并将它们排列在窗口中
        """
        # 创建网格布局
        main_grid = QGridLayout()
        todo_title = QLabel("待办事项列表")
        todo_title.setFont(QFont('Arial', 24))
        todo_title.setAlignment(Qt.AlignCenter)
        close_button = QPushButton("关闭")
        close_button.clicked.connect(self.close)

        # 创建待办事项列表的分区标签
        mustdo_label = QLabel("必须完成")
        mustdo_label.setFont(QFont('Arial', 20))
        mustdo_label.setAlignment(Qt.AlignCenter)
        appts_label = QLabel("预约")
        appts_label.setFont(QFont('Arial', 20))
        appts_label.setAlignment(Qt.AlignCenter)

        # 创建必须完成的部分
        mustdo_grid = QGridLayout()
        mustdo_grid.setContentsMargins(5, 5, 5, 5)
        mustdo_grid.addWidget(mustdo_label, 0, 0, 1, 2)

        # 创建复选框和行编辑小部件
        for position in range(1, 15):
            checkbox = QCheckBox()
            checkbox.setChecked(False)
            linedit = QLineEdit()
            linedit.setMinimumWidth(200)
            mustdo_grid.addWidget(checkbox, position, 0)
            mustdo_grid.addWidget(linedit, position, 1)

        # 创建预约部分的标签
        morning_label = QLabel("上午")
        morning_label.setFont(QFont('Arial', 16))
        morning_entry = QTextEdit()
        noon_label = QLabel("中午")
        noon_label.setFont(QFont('Arial', 16))
        noon_entry = QTextEdit()
        evening_label = QLabel("晚上")
        evening_label.setFont(QFont('Arial', 16))
        evening_entry = QTextEdit()

        # 创建垂直布局并添加小部件
        appt_v_box = QVBoxLayout()
        appt_v_box.setContentsMargins(5, 5, 5, 5)
        appt_v_box.addWidget(appts_label)
        appt_v_box.addWidget(morning_label)
        appt_v_box.addWidget(morning_entry)
        appt_v_box.addWidget(noon_label)
        appt_v_box.addWidget(noon_entry)
        appt_v_box.addWidget(evening_label)
        appt_v_box.addWidget(evening_entry)

        # 将其他布局添加到主网格布局
        main_grid.addWidget(todo_title, 0, 0, 1, 2)
        main_grid.addLayout(mustdo_grid, 1, 0)
        main_grid.addLayout(appt_v_box, 1, 1)
        main_grid.addWidget(close_button, 2, 0, 1, 2)
        self.setLayout(main_grid)

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = ToDoList()
    sys.exit(app.exec_())
```

列表 4-5 待办事项列表 GUI 的代码

完成时，你的 GUI 应类似于图 4-7。

## 说明

在这里，我们首先创建我们的`ToDoList`类，它从`QWidget`继承。在`setupWidgets()`方法中，创建了一些`QLabel`小部件，它们将作为 GUI 和不同部分的标题标签。还实例化了一个`QPushButton`，它将关闭程序。

必须完成的部分使用`QGridLayout`类。可以使用`setContentsMargins()`方法设置一个边框来包围布局。

```python
mustdo_grid.setContentsMargins(5, 5, 5, 5)
```

每个整数指定了像素大小的边框大小，（左，上，右，下）。

然后创建布局管理器`mustdo_grid`和`appt_v_box`及其小部件，并将它们添加。最后，将标题、两个布局和关闭按钮添加到`main_grid`布局中，并使用`setLayout()`将`main_grid`设置为主布局。

### 使用 QGridLayout 添加小部件和跨行跨列

由于小部件将被放置在类似网格的结构中，因此当你向布局添加新对象时，你必须指定`addWidget()`或`addLayout()`方法的参数作为行和列值。看看以下行：

```python
main_grid.addWidget(todo_title, 0, 0)
main_grid.addLayout(mustdo_grid, 1, 0)
main_grid.addLayout(appt_v_box, 1, 1)
```

`todo_title` `QLabel`小部件被添加到`main_grid`布局中，位置在行等于 0，列等于 0 的位置，这也是左上角。然后，通过将行值增加到 1 并保持列值等于 0，将`mustdo_grid`直接添加到其下方。最后，通过将列值设置为 1，将`appt_v_box`布局向右移动一个列。如果你想要使用`QGridLayout`构建包含更多小部件的 GUI，那么你只需继续这种方式，从 0，0 开始移动。

但是，如果你有一个小部件在列或行中紧挨着另一个需要垂直或水平方向上占用更多空间的小部件，会发生什么？`QGridLayout`允许我们指定我们想要一个单独的小部件或布局**跨**的行数或列数。跨行可以想象成将小部件水平或垂直拉伸以帮助我们更好地排列 GUI。

```python
main_grid.addWidget(clear_button, 2, 0, 1, 3)
```

最后的两个参数，1 和 3，告诉布局管理器我们想要跨一个行和三个列。这会导致小部件水平拉伸。

## 总结

花时间学习布局管理将在你编写自己的 GUI 应用程序时节省时间和精力。在本章中，我们回顾了使用`move()`方法进行的绝对定位，并学习了 PyQt 的三个布局管理器——`QBoxLayout`、`QFormLayout`和`QGridLayout`。这些类各有其特殊用途，但 PyQt 的一个真正强大的功能是它如何方便地将它们嵌套到其他布局中，以创建更复杂的 GUI。

需要注意的是，`QWidget`的任何子类也可以使用布局管理器来管理其子项。使用布局管理器的优点包括

*   子小部件的位置
*   设置窗口的默认大小
*   处理窗口的调整大小
*   当某些内容发生变化时，如字体类型、字体大小、隐藏、显示或删除子小部件时，在窗口或父小部件中更新内容

实际上，你可以使用 Qt Designer 应用程序图形化地设计和布局你的界面。我们将在第 7 章简要介绍如何做到这一点。

在第 5 章中，我们将探讨如何向我们的应用程序添加菜单。