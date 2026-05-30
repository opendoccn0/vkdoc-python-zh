# 6. 美化您的 GUI

您迄今为止创建的 GUI 都主要关注功能，而较少关注外观和定制。创建一个布局以有组织地组织小部件与修改每个小部件的外观和感觉一样重要。通过选择正确的样式、颜色和字体，用户也可以更轻松地导航用户界面。

在本章中，我们将探讨为什么定制小部件、窗口和操作的外观对于设计出色的 GUI 也是必要的。

在本章的最后部分，我们将再次查看 PyQt 中的事件处理，并了解我们如何修改信号和槽来创建自定义信号，以进一步提高应用程序的潜力。

第 6 章说明了如何

*   使用 `Qt Style Sheets` 修改小部件的外观

*   利用新的 Qt 小部件和类，包括 `QRadioButton`、`QGroupBox` 和 `QTabWidget`

*   重写事件处理程序

*   使用 `pyqtSignal` 和 `QObject` 创建自定义信号

## 使用 Qt 风格表更改 GUI 外观

当您使用 PyQt 时，您应用程序的外观由 Qt 的 `QStyle` 类处理。`QStyle` 包含许多子类，它们模仿应用程序运行的系统外观。这使得您的 GUI 看起来像本地的 MacOS、Linux 或 Windows 应用程序。可以通过修改现有的 `QStyle` 类、创建新类或使用 Qt 风格表来创建自定义样式。

本章将探讨如何通过使用样式表来创建自定义样式。**Qt 风格表**提供了一种自定义小部件外观的技术。Qt 风格表使用的语法受 HTML 级联样式表 (CSS) 的启发。

使用样式表，您可以自定义许多不同的小部件属性、伪状态和子控件的外观。您可以修改的一些属性包括背景颜色、字体大小和字体颜色、边框类型、宽度或样式，以及为小部件添加填充。**伪状态**用于定义小部件的特殊状态，例如当鼠标悬停在控件上或当控件从活动状态变为禁用状态时。**子控件**允许您访问小部件的子元素并更改其外观、位置或其他属性。例如，您可以在 `QCheckButton` 被选中或取消选中时将其指示器颜色更改为不同的颜色。

自定义可以通过使用 `setStyleSheet()` 将其应用于单个小部件或通过使用 `QApplication` 对象。

### 自定义单个小部件属性

让我们先看看如何将更改应用于小部件。以下代码将背景颜色更改为蓝色：

```
line_edit.setStyleSheet("background-color: blue")
```

样式表中的颜色可以使用十六进制、RGB 或颜色关键字格式指定。要更改小部件的前景色（文本颜色）

```
line_edit.setStyleSheet("color: rgb(244, 160, 25") # orange
```

对于某些小部件以及主窗口，您甚至可以设置背景图像。

```
self.setStyleSheet("background-image: url(images/logo.png)")
```

现在让我们看看一个更详细的示例。对于以下 `QLabel` 小部件，我们将看到如何更改颜色、边框、一些字体属性以及文本对齐方式。结果如图 6-1 所示。

```
label = QLabel("Test", self)
label.setStyleSheet("""background-color: skyblue;
color: white;
border-style: outset;
border-width: 3px;
border-radius: 5px;
font: bold 24px 'Times New Roman';
qproperty-alignment: AlignCenter""")
```

当然，这只是一个例子。Qt 中不同类型的小部件都有自己的参数可以自定义。有关 Qt 风格表支持的属性列表，请参阅附录 A。

![../images/490796_1_En_6_Chapter/490796_1_En_6_Fig1_HTML.jpg](img/490796_1_En_6_Fig1_HTML.jpg)

图 6-1

具有天蓝色背景和圆角的定制 `QLabel` 小部件

### 自定义 `QApplication` 风格表

如果您在应用程序中具有多个相同类型的小部件，则可以逐个设置每个小部件的样式。但是，如果这些小部件具有相同的属性，则可以指定所有修改一次，这是一个更简单的方法。

```
app = QApplication(sys.argv)
app.setStyleSheet("QPushButton{background-color: #C92108}")
```

这将将 GUI 中所有 `QPushButton` 小部件的颜色设置为红色。但是，如果您只想将属性应用于特定的 `QPushButton`，则可以使用 `setObjectName()` 给它一个 ID 选择器。以下代码片段显示了如何使用 ID 选择器引用特定的按钮。当按钮被 `pressed` 时，将使用不同的背景颜色。

```
style_sheet = """
QPushButton#Warning_Button{
background-color: #C92108;
border-radius: 10px;
padding: 6px;
color: #FFFFFF
}
QPushButton#Warning_Button:pressed{
background-color: #F4B519;
}
"""
button = QPushButton("Warning!", self)
button.setObjectName("Warning_Button") # Set ID selector
app = QApplication(sys.argv)
app.setStyleSheet(style_sheet) # Set QApplication style
```

前面的代码还演示了如何创建一个包含每个小部件不同属性的 `style_sheet` 变量。要添加不同类型的类，只需包含小部件类型，例如 `QCheckBox`，然后是更改的属性。

## 项目 6.1 - 食物订购 GUI

食品配送服务应用程序无处不在 `–` 在您的手机上、在互联网上，甚至当您亲自去餐厅时在自助服务亭上。它们简化了订购过程，同时让用户对自己的选择有更多的控制感，让我们在浏览组织良好的类别列表时选择自己的食物和商品。

这类 GUI 可能需要包含数百种不同的商品，这些商品分为多个组。与其将所有产品都扔到界面中，让用户浪费时间在商品中排序，不如通常将商品放入类别中，这些类别通常由标签区分。这些标签包含对应页面上可以找到的产品标题，例如冷冻食品或水果/蔬菜。

本项目中的 GUI 允许用户订购披萨。它为食品订购应用程序奠定了基础，使用标签小部件将项目组织到单独的页面上。该项目还展示了如何使用样式表使使用 PyQt5 创建的 GUI 更具视觉吸引力。应用程序如图 6-2 所示。

![../images/490796_1_En_6_Chapter/490796_1_En_6_Fig2_HTML.jpg](img/490796_1_En_6_Fig2_HTML.jpg)

图 6-2

食物订购 GUI。GUI 包含两个标签，披萨（顶部）和鸡翅（底部），以将客户一次可以看到的食物类型分开。可以选中的选项，即 `QRadioButton` 小部件，使用 `QGroupBox` 小部件分开。主窗口具有红色背景，每个标签具有米色背景。这些颜色和其他样式是通过使用样式表创建的

### 设计食物订购 GUI

此应用程序由两个主要标签（如图 6-3 所示）组成，但可以轻松添加更多。每个标签都包含一个 `QWidget`，它作为所有其他小部件的容器。第一个标签，披萨，包含图像和文本，向用户传达标签的目的。这后面跟着两个 `QGroupBox` 小部件，每个小部件都包含多个 `QRadioButton` 小部件。虽然“饼底”组框中的单选按钮是互斥的，但“配料”组框中的单选按钮不是，这样用户就可以一次选择多个选项。

第二个标签，鸡翅，以类似的方式设置，其中“口味”单选按钮是互斥的。

每个页面的底部都有一个“添加到订单” `QPushButton`，它将更新窗口右侧的小部件中的用户订单。

![../images/490796_1_En_6_Chapter/490796_1_En_6_Fig3_HTML.jpg](img/490796_1_En_6_Fig3_HTML.jpg)

图 6-3

食物订购 GUI 的设计

在我们查看食物订购 GUI 的代码之前，让我们花点时间了解本项目中的新 Qt 类 - `QGroupBox`、`QRadioButton` 和 `QTabWidget`。

### `QRadioButton` 控件

`QRadioButton` 类允许您创建选项按钮，当选中时可以打开，当未选中时可以关闭。每个单选按钮由一个圆形按钮和相应的标签或图标组成。单选按钮通常用于需要向用户提供多个选择，但一次只能选择一个选项的情况。当用户选择新的单选按钮时，其他单选按钮将被取消选中。

当您在父控件中放置多个单选按钮时，这些按钮变为`自动互斥`，这意味着它们自动成为该组的互斥成员。如果父控件内部有一个单选按钮被选中，则所有其他按钮都将被取消选中。要更改此功能，可以将`setAutoExclusive()`属性设置为`False`。

此外，如果您想将多个互斥的单选按钮组放置在同一个父控件中，则可以使用`QButtonGroup`类来保持不同的组分开。有关`QButtonGroup`的信息，请参阅第 4 章。

单选按钮在发出信号时与`QCheckBox`类类似。单选按钮在选中或取消选中时发出`toggled()`信号，可以将此信号连接到以触发操作。

创建`QRadioButton`控件的示例可以在列表 6-1 中看到。

### QGroupBox 类

`QGroupBox`控件为将具有相似目的的其他控件组合在一起提供了一个容器。组框有一个带有标题的边框。标题也可以是可复选的，这样当复选框被选中或取消选中时，组框内的子控件可以被启用或禁用。

组框对象可以包含任何类型的控件。由于`QGroupBox`不会自动布局其子控件，因此您需要应用布局，例如`QHBoxLayout`或`QGridLayout`。以下代码片段演示了如何创建`QGroupBox`控件，添加两个单选按钮，并应用布局：

```
effects_gb = QGroupBox("Effects") # 标题可以设置在构造函数中，也可以使用 setTitle() 方法
# 创建单选按钮实例
effect1_rb = QRadioButton("Strikethrough")
effect2_rb = QRadioButton("Outline")
# 设置布局并将子控件添加到布局中
h_box = QHBoxLayout()
h_box.addWidget(effect1_rb)
h_box.addWidget(effect2_rb)
# 设置组框的布局
effects_gb.setLayout(h_box)
```

有关 PyQt 中另一种类型容器的示例，请参阅第 7 章的`QFrame`类。

### QTabWidget 类

有时您可能需要将相关信息组织到单独的页面上，而不是创建一个杂乱的 GUI。`QTabWidget`类提供了一个标签栏（由`QTabBar`类创建），每个标签下都有一个区域（称为页面）来展示与每个标签相关的信息和控件。一次只显示一个页面，用户可以通过单击标签或使用快捷键（如果为标签设置了快捷键）来查看不同的页面。

有几种不同的方式可以与不同的标签进行交互并跟踪它们。例如，如果用户切换到不同的标签，则发出`currentChanged()`信号。您还可以使用`currentIndex()`跟踪当前页面的索引，或使用`currentWidget()`跟踪当前页面的控件。还可以使用`setTabEnabled()`方法启用或禁用标签。

提示

如果您想创建一个具有多个页面但没有标签栏的界面，那么您应该考虑使用`QStackedWidget`。但是，如果您使用`QStackedWidget`，则需要提供其他一些方法来在窗口之间切换，例如`QComboBox`或`QListWidget`，因为没有标签。

以下示例创建了一个简单的应用程序，其中包含`QRadioButton`、`QGroupBox`、`QTabWidget`和其他几个类。该程序展示了如何设置标签控件并在不同的页面上组织其他控件。

```
# contact_form.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QTabWidget, QLabel, QRadioButton, QGroupBox, QLineEdit, QHBoxLayout, QVBoxLayout)
class ContactForm(QWidget):
def __init__(self):
super().__init__()
self.initializeUI()
def initializeUI(self):
"""
初始化窗口并将其内容显示到屏幕上。
"""
self.setGeometry(100, 100, 400, 300)
self.setWindowTitle('联系表单示例')
self.setupTabs()
self.show()
def setupTabs(self):
"""
设置标签栏和不同的标签控件。每个标签都是一个 QWidget，用作每个页面的容器。
"""
# 创建标签栏和不同的标签
self.tab_bar = QTabWidget(self)
self.prof_details_tab = QWidget()
self.background_tab = QWidget()
self.tab_bar.addTab(self.prof_details_tab, "个人详情")
self.tab_bar.addTab(self.background_tab, "背景")
# 调用包含每个标签的控件的方法
self.profileDetailsTab()
self.backgroundTab()
# 创建主窗口的布局
main_h_box = QHBoxLayout()
main_h_box.addWidget(self.tab_bar)
# 设置主窗口的布局
self.setLayout(main_h_box)
def profileDetailsTab(self):
"""
创建个人详情标签。允许用户输入他们的姓名、地址并选择他们的性别。
"""
# 设置标签和行编辑控件
name_label = QLabel("姓名")
name_entry = QLineEdit()
address_label = QLabel("地址")
address_entry = QLineEdit()
# 创建包含单选按钮的组框
sex_gb = QGroupBox("性别")
male_rb = QRadioButton("男")
female_rb = QRadioButton("女")
# 创建并设置 sex_gb 控件的布局
sex_h_box = QHBoxLayout()
sex_h_box.addWidget(male_rb)
sex_h_box.addWidget(female_rb)
sex_gb.setLayout(sex_h_box)
# 将所有控件添加到个人详情页面布局中
tab_v_box = QVBoxLayout()
tab_v_box.addWidget(name_label)
tab_v_box.addWidget(name_entry)
tab_v_box.addStretch()
tab_v_box.addWidget(address_label)
tab_v_box.addWidget(address_entry)
tab_v_box.addStretch()
tab_v_box.addWidget(sex_gb)
# 设置个人详情标签的布局
self.prof_details_tab.setLayout(tab_v_box)
def backgroundTab(self):
"""
创建背景标签。用户可以选择
"""
# 设置包含单选按钮的组框
self.education_gb = QGroupBox("最高学历")
# education_gb 的布局
ed_v_box = QVBoxLayout()
# 创建并添加单选按钮到 ed_v_box
education_list = ["高中文凭", "副学士学位", "学士学位", "硕士学位", "博士学位或更高"]
for ed in education_list:
self.education_rb = QRadioButton(ed)
ed_v_box.addWidget(self.education_rb)
# 设置组框的布局
self.education_gb.setLayout(ed_v_box)
# 创建并设置背景标签
tab_v_box = QVBoxLayout()
tab_v_box.addWidget(self.education_gb)
self.background_tab.setLayout(tab_v_box)
if __name__ == '__main__':
app = QApplication(sys.argv)
window = ContactForm()
sys.exit(app.exec_())
```

列表 6-1 展示如何使用`QTabWidget`、`QRadioButton`和`QGroupBox`类的示例

图 6-4 展示了每个标签的 GUI 应该看起来是什么样子。

![../images/490796_1_En_6_Chapter/490796_1_En_6_Fig4_HTML.jpg](img/490796_1_En_6_Fig4_HTML.jpg)

图 6-4

联系表单 GUI。个人详情标签（左）包含两个标签和两个行编辑控件，以及一个包含两个单选按钮的组框。背景标签（右）由一个包含五个单选按钮的单选按钮容器组成

#### 解释

让我们看看在这个例子中如何设置标签小部件及其子小部件。

我们首先从`QtWidgets`模块导入必要的类，包括`QRadioButton`、`QTabWidget`和`QGroupBox`。接下来，我们设置`ContactForm`类并初始化窗口的大小和标题。

下一步是在`setupTabs()`方法中设置标签小部件和每个页面。使用`QTabWidget`的过程是首先创建一个标签小部件的实例。在这里，我们创建了`tab_bar`。然后，为标签栏中的每个页面创建一个`QWidget`对象。本项目有两个页面，`profile_details_tab`和`background_tab`。

使用`addTab()`将两个页面插入到标签小部件中。为每个标签提供一个合适的标签。

最后，为每个页面创建子小部件，并使用布局来排列它们。创建了两个单独的方法，`profileDetailsTab()`和`backgroundTab()`，来组织两个不同的页面。标签和行编辑小部件的设置像平常一样。对于`QRadioButton`对象，它们被添加到各自页面的分组框中。在`backgroundTab()`方法中，使用`for`循环实例化每个单选按钮并将其添加到页面的布局中。

## 食物订购 GUI 解决方案

现在我们已经查看本章中的新小部件，我们可以最终转向列表 6-2 中食物订购界面的代码。

# food_order.py

# 导入必要的模块
import sys
from PyQt5.QtWidgets import (QApplication, QWidget, QTabWidget, QLabel, QRadioButton, QButtonGroup, QGroupBox, QPushButton, QVBoxLayout, QHBoxLayout, QGridLayout)
from PyQt5.QtGui import QPixmap
from PyQt5.QtCore import Qt

# 为整个 GUI 设置样式表
style_sheet = """
QWidget{
background-color: #C92108;
}
QWidget#Tabs{
background-color: #FCEBCD;
border-radius: 4px
}
QWidget#ImageBorder{
background-color: #FCF9F3;
border-width: 2px;
border-style: solid;
border-radius: 4px;
border-color: #FABB4C
}
QWidget#Side{
background-color: #EFD096;
border-radius: 4px
}
QLabel{
background-color: #EFD096;
border-width: 2px;
border-style: solid;
border-radius: 4px;
border-color: #EFD096
}
QLabel#Header{
background-color: #EFD096;
border-width: 2px;
border-style: solid;
border-radius: 4px;
border-color: #EFD096;
padding-left: 10px;
color: #961A07
}
QLabel#ImageInfo{
background-color: #FCF9F3;
border-radius: 4px
}
QGroupBox{
background-color: #FCEBCD;
color: #961A07
}
QRadioButton{
background-color: #FCF9F3
}
QPushButton{
background-color: #C92108;
border-radius: 4px;
padding: 6px;
color: #FFFFFF
}
QPushButton:pressed{
background-color: #C86354;
border-radius: 4px;
padding: 6px;
color: #DFD8D7
}
"""

class FoodOrderGUI(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上。
        """
        self.setMinimumSize(600, 700)
        self.setWindowTitle('6.1 – 食物订单 GUI')
        self.setupTabsAndLayout()
        self.show()

    def setupTabsAndLayout(self):
        """
        设置标签栏和不同的标签小部件。
        同时，创建侧边小部件以显示选定的项目。
        """
        # 创建标签栏、不同的标签页和设置对象名称
        self.tab_bar = QTabWidget(self)
        self.pizza_tab = QWidget()
        self.pizza_tab.setObjectName("Tabs")
        self.wings_tab = QWidget()
        self.wings_tab.setObjectName("Tabs")
        self.tab_bar.addTab(self.pizza_tab, "Pizza")
        self.tab_bar.addTab(self.wings_tab, "Wings")

        # 调用包含每个标签小部件的方法
        self.pizzaTab()
        self.wingsTab()

        # 设置侧边小部件（不是标签小部件的一部分）
        self.side_widget = QWidget()
        self.side_widget.setObjectName("Tabs")
        order_label = QLabel("YOUR ORDER")
        order_label.setObjectName("Header")
        items_box = QWidget()
        items_box.setObjectName("Side")
        pizza_label = QLabel("Pizza Type: ")
        self.display_pizza_label = QLabel("")
        toppings_label = QLabel("Toppings: ")
        self.display_toppings_label = QLabel("")
        extra_label = QLabel("Extra: ")
        self.display_wings_label = QLabel("")

        # 为侧边小部件中的对象设置网格布局
        items_grid = QGridLayout()
        items_grid.addWidget(pizza_label, 0, 0, Qt.AlignRight)
        items_grid.addWidget(self.display_pizza_label, 0, 1)
        items_grid.addWidget(toppings_label, 1, 0, Qt.AlignRight)
        items_grid.addWidget(self.display_toppings_label, 1, 1)
        items_grid.addWidget(extra_label, 2, 0, Qt.AlignRight)
        items_grid.addWidget(self.display_wings_label, 2, 1)
        items_box.setLayout(items_grid)

        # 为侧边小部件设置主布局
        side_v_box = QVBoxLayout()
        side_v_box.addWidget(order_label)
        side_v_box.addWidget(items_box)
        side_v_box.addStretch()
        self.side_widget.setLayout(side_v_box)

        # 将小部件添加到主窗口并设置布局
        main_h_box = QHBoxLayout()
        main_h_box.addWidget(self.tab_bar)
        main_h_box.addWidget(self.side_widget)
        self.setLayout(main_h_box)

    def pizzaTab(self):
        """
        创建披萨标签。允许用户使用单选按钮选择披萨类型和配料。
        """
        # 设置小部件和布局以向用户显示有关页面的信息
        tab_pizza_label = QLabel("构建您的披萨")
        tab_pizza_label.setObjectName("Header")
        description_box = QWidget()
        description_box.setObjectName("ImageBorder")
        pizza_image_path = "images/pizza.png"
        pizza_image = self.loadImage(pizza_image_path)
        pizza_desc = QLabel()
        pizza_desc.setObjectName("ImageInfo")
        pizza_desc.setText("为您构建一个定制的披萨。从您最喜欢的饼底开始，添加任何配料，再加上完美的奶酪和酱汁。")
        pizza_desc.setWordWrap(True)
        h_box = QHBoxLayout()
        h_box.addWidget(pizza_image)
        h_box.addWidget(pizza_desc)
        description_box.setLayout(h_box)

        # 创建包含饼底选择的分组框
        crust_gbox = QGroupBox()
        crust_gbox.setTitle("选择您的饼底")
        # 分组框用于将小部件分组在一起，
        # 而按钮组用于获取有关哪个单选按钮被选中
        self.crust_group = QButtonGroup()
        gb_v_box = QVBoxLayout()
        crust_list = ["手抛", "扁平", "填充"]
        # 创建不同饼底的单选按钮并将其添加到布局中
        for cr in crust_list:
            crust_rb = QRadioButton(cr)
            gb_v_box.addWidget(crust_rb)
            self.crust_group.addButton(crust_rb)
        crust_gbox.setLayout(gb_v_box)

        # 创建包含配料选择的分组框
        toppings_gbox = QGroupBox()
        toppings_gbox.setTitle("选择您的配料")
        # 设置配料单选按钮的按钮组
        self.toppings_group = QButtonGroup()
        gb_v_box = QVBoxLayout()
        toppings_list = ["意大利辣肠", "香肠", "培根", "加拿大培根", "牛肉", "菠萝", "蘑菇", "洋葱", "橄榄", "青椒", "番茄", "菠菜", "奶酪"]
        # 创建不同配料的单选按钮并将其添加到布局中
        for top in toppings_list:
            toppings_rb = QRadioButton(top)
            gb_v_box.addWidget(toppings_rb)
            self.toppings_group.addButton(toppings_rb)
        self.toppings_group.setExclusive(False)
        toppings_gbox.setLayout(gb_v_box)

        # 创建按钮，当点击时将信息添加到侧边小部件
        add_to_order_button1 = QPushButton("添加到订单")
        add_to_order_button1.clicked.connect(self.displayPizzaInOrder)

        # 创建披萨标签的布局（页面 1）
        page1_v_box = QVBoxLayout()
        page1_v_box.addWidget(tab_pizza_label)
        page1_v_box.addWidget(description_box)
        page1_v_box.addWidget(crust_gbox)
        page1_v_box.addWidget(toppings_gbox)
        page1_v_box.addStretch()
        page1_v_box.addWidget(add_to_order_button1, alignment=Qt.AlignRight)
        self.pizza_tab.setLayout(page1_v_box)

    def wingsTab(self):
        # 设置小部件和布局以向用户显示有关页面的信息
        tab_wings_label = QLabel("尝试我们的美味鸡翅")
        tab_wings_label.setObjectName("Header")
        description_box = QWidget()
        description_box.setObjectName("ImageBorder")
        wings_image_path = "images/wings.png"
        wings_image = self.loadImage(wings_image_path)
        wings_desc = QLabel()
        wings_desc.setObjectName("ImageInfo")
        wings_desc.setText("6 块味道浓郁的白色鸡肉，让您回味无穷。")
        wings_desc.setWordWrap(True)
        h_box = QHBoxLayout()
        h_box.addWidget(wings_image)
        h_box.addWidget(wings_desc)
        description_box.setLayout(h_box)

        wings_gbox = QGroupBox()
        wings_gbox.setTitle("选择您的口味")
        self.wings_group = QButtonGroup()
        gb_v_box = QVBoxLayout()
        wings_list = ["Buffalo", "Sweet-Sour", "Teriyaki", "Barbecue"]
        # 创建不同口味的单选按钮并将其添加到布局中
        for fl in wings_list:
            flavor_rb = QRadioButton(fl)
            gb_v_box.addWidget(flavor_rb)
            self.wings_group.addButton(flavor_rb)
        wings_gbox.setLayout(gb_v_box)

        # 创建按钮，当点击时将信息添加到侧边小部件
        add_to_order_button2 = QPushButton("添加到订单")
        add_to_order_button2.clicked.connect(self.displayWingsInOrder)

        # 创建鸡翅标签的布局（页面 2）
        page2_v_box = QVBoxLayout()
        page2_v_box.addWidget(tab_wings_label)
        page2_v_box.addWidget(description_box)
        page2_v_box.addWidget(wings_gbox)
        page2_v_box.addWidget(add_to_order_button2, alignment=Qt.AlignRight)
        page2_v_box.addStretch()
        self.wings_tab.setLayout(page2_v_box)

    def loadImage(self, img_path):
        """
        加载并缩放图像。
        """
        try:
            with open(img_path):
                image = QLabel(self)
                image.setObjectName("ImageInfo")
                pixmap = QPixmap(img_path)
                image.setPixmap(pixmap.scaled(image.size(), Qt.KeepAspectRatioByExpanding, Qt.SmoothTransformation))
                return image
        except FileNotFoundError:
            print("Image not found.")

    def collectToppingsInList(self):
        """
        创建所有选中的配料单选按钮的列表。
        """
        toppings_list = [button.text() for i, button in enumerate(self.toppings_group.buttons()) if button.isChecked()]
        return toppings_list

    def displayPizzaInOrder(self):
        """
        从披萨页面选中的单选按钮中收集文本。在侧边小部件中显示文本。
        checkedButton() 返回 QButtonGroup 中选中的按钮。
        """
        try:
            pizza_text = self.crust_group.checkedButton().text()
            self.display_pizza_label.setText(pizza_text)
            toppings = self.collectToppingsInList()
            toppings_str = '\n'.join(toppings)
            self.display_toppings_label.setText(toppings_str)
            self.repaint()
        except AttributeError:
            print("No value selected.")
            pass

    def displayWingsInOrder(self):
        """
        从鸡翅页面选中的单选按钮中收集文本。在侧边小部件中显示文本。
        """
        try:
            text = self.wings_group.checkedButton().text() + " Wings"
            self.display_wings_label.setText(text)
            self.repaint()
        except AttributeError:
            print("No value selected.")
            pass

if __name__ == '__main__':
    app = QApplication(sys.argv)
    app.setStyleSheet(style_sheet)
    window = FoodOrderGUI()
    sys.exit(app.exec_())

Listing 6-2
食物订单 GUI 的代码

当完成时，你的 GUI 应该看起来与图 6-2 中的类似。

### 说明

首先，让我们导入这个项目所需的模块。接下来，在`style_sheet`变量中准备这个应用程序中小部件的属性。我们很快就会了解到这是如何工作的。

在`setupTabsAndLayout()`中创建标签的结构和主窗口的布局。设置用于标签页的`QTabWidget`和`QWidget`对象实例。两个标签是`pizza_tab`，用于显示构建你自己的披萨的选择，以及`wings_tab`，用于显示鸡翅口味的选项。

在这个 GUI 中的一些小部件使用`setObjectName()`方法赋予了一个 ID 选择器。例如，`pizza_tab`被赋予了`Tabs` ID 选择器。这个名称将在`style_sheet`中使用，以区分这个小部件和其他具有不同样式的`QWidget`对象。

```python
self.pizza_tab = QWidget()
self.pizza_tab.setObjectName("Tabs")
```

`side_widget`用于向用户反馈他们的选择，即使在用户切换标签时也可以看到。然后，将`side_widget`的所有子小部件排列在一个嵌套布局中，并添加到主`QHBoxLayout`。

`pizzaTab()`方法创建并排列第一个标签`pizza_tab`的子小部件。第一页的顶部使用图像和文本向用户提供有关标签目的的信息。`wingsTab()`方法以类似的方式设置。

使用分组框将`QRadioButton`小部件分组在一起。这允许每个分组都有一个标题。`QGroupBox`类确实为单选按钮提供了排他性，但要获取查找哪些按钮被选中并返回它们的文本值的功能，还需要使用`QButtonGroup`将`QRadioButton`对象分组。有关`QButtonGroup`的更多信息，请参阅第 4 章。虽然`Crust`组中只能选择一个单选按钮，但用户需要能够选择多个配料。这是通过将`toppings_group`的排他性设置为`False`来实现的。

```python
self.toppings_group.setExclusive(False)
```

如果用户在任一页面上按下`add_to_order_button`，则从选中的单选按钮中显示的文本将在`side_widget`中显示。使用 Python `try-except`子句来确保用户已选择单选按钮。

#### 应用样式表

如果未将样式表应用于食品订购 GUI，则它将使用系统的本地设置来样式化应用程序。图 6-5 显示了在 MacOS 上的外观。

![../images/490796_1_En_6_Chapter/490796_1_En_6_Fig5_HTML.jpg](img/490796_1_En_6_Fig5_HTML.jpg)

图 6-5

应用样式表之前的食品订购 GUI

在程序开始时，你会注意到包含所有不同小部件不同样式规范的`style_sheet`变量。

要为一种类型的小部件应用通用样式，你只需要指定类。例如，以下代码给所有`QWidget`对象一个红色背景：

```css
QWidget{
background-color: #C92108;
}
```

但如果`QWidget`对象有一个指定的 ID 选择器，例如`Tabs`，则它将获得米色背景和圆角。

```css
QWidget#Tabs{
background-color: #FCEBCD;
border-radius: 4px
}
```

以类似的方式设置其他小部件的属性。通过在`QApplication`对象上调用`setStyleSheet()`来将样式表应用于整个应用程序。

```python
app.setStyleSheet(style_sheet)
```

带有自定义颜色、边框和字体的最终 GUI 可以在图 6-2 中看到。

## PyQt 中的事件处理

PyQt 中的信号和槽的概念在第 3 章中简要介绍。PyQt 中的事件处理使用信号和槽在对象之间进行通信。信号通常由用户的操作生成，而槽是响应信号执行的方法。例如，当`QPushButton`被按下时，它发出一个`clicked()`信号。这个信号可以连接到 PyQt 槽`close()`，这样用户在按钮被按下时就可以退出应用程序。

`clicked()`信号只是许多预定义 Qt 信号之一。可以发出的信号类型根据小部件类而异。PyQt 通过调用特定的、预定义的处理函数将事件传递给小部件。这些可以是从窗口操作相关的函数，如`show()`或`close()`，到使用`setStyleSheet()`的 GUI 外观，再到鼠标按下和释放事件，等等。

事件处理程序处理事件的方式也可以重新实现。你可以在第 3 章中看到这个例子，当时修改了`closeEvent()`函数，在关闭应用程序之前显示对话框。

以下示例，列表 6-3，展示了如何重新实现`keyPressEvent()`函数的一个非常简单的例子。

```python
# close_event.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import QApplication, QMainWindow
from PyQt5.QtCore import Qt

class Example(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上。
        """
        self.setGeometry(100, 100, 300, 200)
        self.setWindowTitle('事件处理示例')
        self.show()

    def keyPressEvent(self, event):
        if event.key() == Qt.Key_Escape:
            print("应用程序已关闭。")
            self.close()

if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = Example()
    sys.exit(app.exec_())
```

### 说明

每当用户在键盘上按下一个键时，它都会向计算机发送一个信号。如果你想给某些键赋予能力，那么你需要使用`keyPressEvent()`。

`keyPressEvent()`函数检查事件，在这种情况下是来自键的信号。如果按下的键是`Escape`键，则应用程序调用`close()`函数来退出应用程序。

当然，你可以使用`keyPressEvent()`检查任何类型的键，并使其执行任何数量的操作。

## 创建自定义信号

我们已经查看了一些 PyQt 的预定义信号和槽。在前几章的许多项目中，我们也创建了自定义槽来处理从小部件发出的信号。

现在让我们看看如何使用`pyqtSignal`创建一个自定义信号，以在列表 6-4 中更改小部件的样式表。

# color_event.py

# 导入必要的模块
import sys
from PyQt5.QtWidgets import QApplication, QMainWindow, QLabel
from PyQt5.QtCore import Qt, pyqtSignal, QObject

class SendSignal(QObject):
    """
    定义一个不带参数的 change_style 信号。
    """
    change_style = pyqtSignal()

class Example(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """
        初始化窗口并将其内容显示到屏幕上。
        """
        self.setGeometry(100, 100, 300, 200)
        self.setWindowTitle('创建自定义信号')
        self.setupLabel()
        self.show()

    def setupLabel(self):
        """
        创建标签并将自定义信号连接到槽。
        """
        self.index = 0 # 列表中的项目索引
        self.direction = ""
        self.colors_list = ["red", "orange", "yellow", "green", "blue", "purple"]
        self.label = QLabel()
        self.label.setStyleSheet("background-color: {}".format(self.colors_list[self.index]))
        self.setCentralWidget(self.label)
        # 创建 SendSignal 类的实例，并将 change_style 信号连接到槽。
        self.sig = SendSignal()
        self.sig.change_style.connect(self.changeBackground)

    def keyPressEvent(self, event):
        """
        重新实现按键事件的处理方式。
        """
        if (event.key() == Qt.Key_Up):
            self.direction = "up"
            self.sig.change_style.emit()
        elif event.key() == Qt.Key_Down:
            self.direction = "down"
            self.sig.change_style.emit()

    def changeBackground(self):
        """
        当 keyPressEvent 信号发出时，更改标签小部件的背景。
        """
        if self.direction == "up" and self.index > 0:
            self.index = self.index - 1
            self.label.setStyleSheet("background-color: {}".format(self.colors_list[self.index]))

if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = Example()
    sys.exit(app.exec_())

列表 6-4
创建一个自定义信号以更改 QLabel 小部件的背景颜色

此示例创建了一个简单的 GUI，其中 `QLabel` 小部件是主窗口的中心小部件。

### 说明

`pyqtSignal` 工厂和 `QObject` 类从 `QtCore` 模块导入。`QtCore` 模块和 `QObject` 类提供了信号和槽的机制。

`SendSignal` 类使用 `pyqtSignal` 工厂创建了一个名为 `change_style` 的新信号。此信号将在用户按下向上箭头键或向下箭头键时生成。通过按下向上或向下箭头，用户可以更改 `QLabel` 对象的背景颜色。

```python
self.sig.change_style.connect(self.changeBackground)
```

当用户按下 `Key_Up` 时，`direction` 被设置为 `"up"`，并发出 `change_style` 信号。

```python
self.sig.change_style.emit()
```

此信号连接到 `changeBackground()` 槽，该槽通过调用 `setStyleSheet()` 方法更新标签的颜色。

当按下向下键时，它的工作方式类似。

## 总结

在本章中，我们了解了如何使用 Qt 样式表来修改小部件的外观，以更好地适应应用程序的目的和外观。以一致和细致的方式应用自定义设置可以极大地影响用户界面的可用性。

允许用户也能在一定程度上控制窗口的外观可以改善用户体验。这可以通过多种方式实现——通过菜单或工具栏，使用上下文菜单，甚至通过简单的键盘按键。

第 7 章将介绍 Qt Designer，这是一个将使设计 GUI 的过程变得更加简单的工具。