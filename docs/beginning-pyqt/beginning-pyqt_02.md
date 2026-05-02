# 2. PyQt 入门

你好！如果你是第一次尝试制作任何类型的 UI，那么你可能想知道从哪里开始。幸运的是，在本章中，我们将在进行大量工作之前，先从学习一些基础知识开始。

创建任何类型的 UI 可能看起来是一项艰巨的任务，因为有许多不同的布局、窗口和小部件需要考虑。小部件是按钮、菜单、滑块和其他将构成我们用户界面的组件。因此，在每一章中，我们都会讨论如何构建一个或多个项目，并将它们分解成增量步骤和任务，以便更好地帮助您理解更大的程序。

例如，在本章中，我们将探讨如何使用 PyQt 创建用户配置文件 GUI。首先，我们将讨论用户配置文件通常由什么组成，以及我们需要为该项目使用哪些小部件。然后，我们将逐步学习如何构建一个基本窗口，并将图像和文本添加到 GUI 中。一旦完成，您将拥有一个如图 2-1 所示的应用程序。

![../images/490796_1_En_2_Chapter/490796_1_En_2_Fig1_HTML.jpg](img/490796_1_En_2_Fig1_HTML.jpg)

图 2-1

显示供他人查看的信息的用户配置文件

注意

对于那些已经有项目想法或只需要学习如何在应用程序中包含某些小部件的人来说，许多章节将包括专注于如何编码它们的较小程序。

## 项目 2.1 - 用户配置文件 GUI

用户配置文件指的是用于展示特定用户个人数据的一种视觉显示。配置文件上的数据有助于将某些特征与该用户关联起来，并允许他人收集有关该个人的信息。用户配置文件可以在许多不同的平台上找到，包括计算机程序、在线社交网络网站，如领英或 Facebook，或操作系统。根据您查看的环境，配置文件的外观将根据该应用程序的目标、规则和需求进行调整。

用户配置文件通常有许多参数，这些参数是强制性的或可选的，允许在一定程度上进行自定义，以适应用户的偏好，例如配置文件图像或背景颜色。其中许多包含通常可以在所有类型的配置文件中找到的功能，例如用户的姓名和“关于”部分，以分享有关用户的一些信息。

对于这个项目，您将

1.  在 PyQt 中创建一个空窗口，并了解
    1.  设置 GUI 所需的基本类和模块

    2.  如何修改窗口大小和标题

1.  了解创建小部件
    1.  特别是 `QLabel`，用于将文本和图像添加到您的 GUI

    2.  如何使用 `move()` 方法在窗口中组织小部件

### 设计 GUI 布局

让我们分解用户配置文件 GUI，并规划您需要哪些小部件以及它们如何在窗口中排列，如图 2-2 所示。

![../images/490796_1_En_2_Chapter/490796_1_En_2_Fig2_HTML.jpg](img/490796_1_En_2_Fig2_HTML.jpg)

图 2-2

用户配置文件 GUI 的布局

在实际用户配置文件应用程序中，通常会有不同类型的小部件的组合。其中一些是交互式的，允许查看者点击配置文件中的链接或“点赞”按钮，而其他小部件仅用于阅读，不能被查看者更改。在本章中，我们正在设计一个基本的 PyQt 界面，展示如何使用 **QLabel** 小部件在窗口中显示信息。

用户界面可以分为两部分：

1.  顶部背景图像和配置文件图像。

2.  以及底部用户的姓名和信息。底部的文本可以进一步通过使用不同的字体大小划分为更小的部分。




### 创建一个空窗口

一个 GUI 应用程序通常由一个主窗口和一个或多个**对话框**组成。您程序中的主窗口可以包含菜单栏、状态栏和其他小部件，而对话框则由按钮组成，用于向用户传达信息并提示他们输入。弹出窗口询问您是否要保存文档更改的示例就是一个对话框。对话框将在第 3 章中进一步介绍。

列表 2-1 将指导您完成创建空 GUI 窗口的步骤。

```
# basic_window.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import QApplication, QWidget
class EmptyWindow(QWidget):
    def __init__(self):
        super().__init__()  # 创建 QWidget 的默认构造函数
        self.initializeUI()
    def initializeUI(self):
        """
        初始化窗口并将内容显示到屏幕上。
        """
        self.setGeometry(100, 100, 400, 300)
        self.setWindowTitle('PyQt 中的空窗口')
        self.show()
# 运行程序
if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = EmptyWindow()
    sys.exit(app.exec_())
```

您的初始窗口应与图 2-3 中的类似，具体取决于您的操作系统。

![../images/490796_1_En_2_Chapter/490796_1_En_2_Fig3_HTML.jpg](img/490796_1_En_2_Fig3_HTML.jpg)

图 2-3

使用 PyQt5 创建的空窗口

#### 解释

通过分析代码，我们首先导入创建窗口所需的`sys`和`PyQt5`模块。我们通常使用`sys`将命令行参数传递给我们的应用程序，并关闭它们。

`QtWidgets`模块提供了一组 UI 元素，可用于创建桌面风格的 GUI。从`QtWidgets`模块中，我们导入了两个类，`QApplication`和`QWidget`。您只需要创建一个`QApplication`类的实例，该类管理应用程序的主事件循环、流程、初始化和最终化，以及会话管理。快速看一下

```
app = QApplication(sys.argv)
```

`QApplication`将`sys.argv`作为参数。如果您知道您的程序不会接受任何命令行参数，您也可以传递一个空列表

```
app = QApplication([])
```

接下来，我们创建一个继承自我们创建的类`EmptyWindow`的`window`对象。我们的类实际上继承自`QWidget`，这是所有其他用户界面对象的基础类。

我们需要在`window`对象上调用`show()`方法来将其显示到屏幕上。这位于`EmptyWindow`类中的`initializeUI()`函数内部。您会在程序的最后一行注意到`app.exec_()`。此函数启动事件循环，并会一直运行，直到您退出应用程序。`sys.exit()`确保了干净的退出。

如果所有这些都有些令人困惑，不知道为什么我们必须在创建窗口之前创建应用程序，请将`QApplication`视为包含我们的窗口的框架。我们的 GUI，即`window`，是通过`QWidget`创建的。在我们能够创建我们的 GUI 之前，我们必须创建一个`QApplication`实例，我们可以将`window`放入其中。请看一下以下代码，以更好地了解使用过程式编程在 PyQt5 中创建窗口的顺序：

```
# 1. 导入必要的模块
import sys  # 使用 sys 接受命令行参数
from PyQt5.QtWidgets import QApplication, QWidget
app = QApplication(sys.argv)  # 2. 创建应用程序对象
window = QWidget()  # 3. 创建窗口
window.show()  # 4. 调用 show 来查看 GUI
sys.exit(app.exec_())  # 启动事件循环并使用 sys.exit 来关闭应用程序
```

#### 修改窗口

前面的`EmptyWindow`类包含一个名为`initializeUI()`的函数，该函数根据我们指定的参数创建窗口。`initializeUI()`函数如下所示：

```
def initializeUI(self):
    """
    初始化窗口并将内容显示到屏幕上。
    """
    self.setGeometry(100, 100, 400, 300)
    self.setWindowTitle('PyQt 中的空窗口')
    self.show()
```

`setGeometry()`定义了窗口在您的计算机屏幕上的位置及其尺寸，宽度和高度。因此，我们刚刚开始的窗口位于窗口中的 x=100, y=100，宽度=400 和高度=300。`setWindowTitle()`用于更改窗口的标题。

我们将在第 4 章中进一步介绍窗口布局的进一步定制，在第 6 章中介绍外观。

注意

在整个书中，我们将查看使用**面向对象编程（OOP）**编写的 Python 代码。如果您需要 OOP 的快速复习，可以在附录 B 中找到。

### QLabel 小部件

现在我们已经对创建窗口的基本知识有了基本的了解，我们可以继续使用小部件添加更多功能，使用**QLabel**。QLabel 对象充当不可编辑的占位符，用于显示文本、图像或电影。它还用于在周围创建标签以指定其他小部件的角色或给它们命名。QLabel 小部件还可以显示纯文本、超链接或富文本。

在列表 2-2 中，我们将查看如何通过显示如何创建文本和图像标签来扩展窗口的功能。

```
# labels.py
# 导入必要的模块
import sys
from PyQt5.QtWidgets import QApplication, QWidget, QLabel
from PyQt5.QtGui import QPixmap
class HelloWorldWindow(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()
    def initializeUI(self):
        """
        初始化窗口并将内容显示到屏幕上。
        """
        self.setGeometry(100, 100, 250, 250)
        self.setWindowTitle('QLabel 示例')
        self.displayLabels()
        self.show()
    def displayLabels(self):
        """
        使用 QLabels 显示文本和图像。
        检查图像文件是否存在，如果不存在，则抛出异常。
        """
        text = QLabel(self)
        text.setText("Hello")
        text.move(105, 15)
        image = "images/world.png"
        try:
            with open(image):
                world_image = QLabel(self)
                pixmap = QPixmap(image)
                world_image.setPixmap(pixmap)
                world_image.move(25, 40)
        except FileNotFoundError:
            print("图像未找到。")
# 运行程序
if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = HelloWorldWindow()
    sys.exit(app.exec_())
```

运行程序后，您应该看到一个类似于图 2-4 的窗口。

![../images/490796_1_En_2_Chapter/490796_1_En_2_Fig4_HTML.jpg](img/490796_1_En_2_Fig4_HTML.jpg)

图 2-4

使用 QLabel 小部件创建图像和文本的示例



#### 说明

我们从首先导入必要的 PyQt 模块开始。为了创建窗口，我们需要导入 `QtWidgets` 类，由于这次我们将使用 `QLabel` 小部件，因此我们还需要将其包含在我们的导入语句中。

这次我们还需要导入 `QtGui` 模块。`QtGui` 处理许多图形元素。`QPixmap` 是一个针对在屏幕上显示图像进行优化的 Qt 类。

然后我们通过创建我们的应用程序，创建一个从 `QWidget` 基类继承的 `HelloWorldWindow` 类，使用 `setGeometry()` 初始化窗口的大小以及我们的 GUI 的标题。然后我们使用 `show()` 方法显示窗口，并使用 `exec_()` 开始事件循环。最后，使用 `sys.exit()` 关闭我们的程序。

`HelloWorldWindow` 类包含一个 `displayLabels()` 函数，我们将使用它来显示文本和图像。首先，你必须创建一个 `QLabel` 对象，并使用 `setText()` 指定标签将显示的内容。在这里，文本设置为“Hello”。在下一行中，我们使用 `move()` 函数将标签排列在窗口中：

```
text = QLabel(self)
text.setText("Hello")
text.move(105, 15)
```

PyQt5 有许多布局方法，包括水平布局、网格布局以及**绝对定位**。对于本章创建的程序，我们将使用 `move()` 方法进行绝对定位。使用 `move()`，你只需要指定小部件左上角的 x 和 y 像素值，就可以将其排列在窗口中。对于我们的文本标签，我们指定的值是 x=105 和 y=15。

我们的图像以类似的方式加载，创建一个 `QLabel` 以放置在主窗口中。然后我们构建图像的 `QPixmap` 并使用 `setPixmap()` 在 `world_image` 标签上显示图像。使用 `move()` 设置标签的绝对位置。

PyQt 的每个不同类都有自己的方法，可以用来自定义和更改其外观和功能。在附录 B 中，你可以找到本书中使用的所有小部件列表以及一些你可能会用来修改它们的更常见方法。

### 用户配置文件 GUI 解决方案

你现在已经学会了创建用户配置文件 GUI 所需的许多基本工具。该项目由所有 QLabel 小部件组成，其目标是帮助你学习在 PyQt5 中创建 GUI 的基础知识。QLabel 小部件用于显示用户指定的个人信息。

在你跟随了列表 2-3 之后，我们鼓励你练习修改窗口的大小，添加自己的文本或图像，并练习使用其他 QLabel 方法，以了解所有不同的部分是如何一起工作以创建 GUI 窗口的。

```
# user_profile.py
# 导入必要的模块
import sys, os.path
from PyQt5.QtWidgets import QApplication, QLabel, QWidget
from PyQt5.QtGui import QFont, QPixmap
class UserProfile(QWidget):
    def __init__(self):
        super().__init__()
        self.initializeUI()
    def initializeUI(self):
        """
        初始化窗口并将内容显示到屏幕上。
        """
        self.setGeometry(50, 50, 250, 400)
        self.setWindowTitle("2.1 - 用户配置文件 GUI")
        self.displayImages()
        self.displayUserInfo()
        self.show()
    def displayImages(self):
        """
        显示背景和配置文件图像。
        检查图像文件是否存在，如果不存在则抛出异常。
        """
        background_image = "images/skyblue.png"
        profile_image = "images/profile_image.png"
        try:
            with open(background_image):
                background = QLabel(self)
                pixmap = QPixmap(background_image)
                background.setPixmap(pixmap)
        except FileNotFoundError:
            print("图像未找到。")
        try:
            with open(profile_image):
                user_image = QLabel(self)
                pixmap = QPixmap(profile_image)
                user_image.setPixmap(pixmap)
                user_image.move(80, 20)
        except FileNotFoundError:
            print("图像未找到。")
    def displayUserInfo(self):
        """
        创建要显示的用户配置文件标签。
        """
        user_name = QLabel(self)
        user_name.setText("John Doe")
        user_name.move(85, 140)
        user_name.setFont(QFont('Arial', 20))
        bio_title = QLabel(self)
        bio_title.setText("传记")
        bio_title.move(15, 170)
        bio_title.setFont(QFont('Arial', 17))
        about = QLabel(self)
        about.setText("我是一名拥有 8 年经验的软件工程师，擅长编写优秀的代码。")
        about.setWordWrap(True)
        about.move(15, 190)
        skills_title = QLabel(self)
        skills_title.setText("技能")
        skills_title.move(15, 240)
        skills_title.setFont(QFont('Arial', 17))
        skills = QLabel(self)
        skills.setText("Python  |  PHP  |  SQL  |  JavaScript")
        skills.move(15, 260)
        experience_title = QLabel(self)
        experience_title.setText("经验")
        experience_title.move(15, 290)
        experience_title.setFont(QFont('Arial', 17))
        experience = QLabel(self)
        experience.setText("Python 开发者")
        experience.move(15, 310)
        dates = QLabel(self)
        dates.setText("2011 年 3 月 - 至今")
        dates.move(15, 330)
        dates.setFont(QFont('Arial', 10))
        experience = QLabel(self)
        experience.setText("披萨递送员")
        experience.move(15, 350)
        dates = QLabel(self)
        dates.setText("2015 年 8 月 - 2017 年 12 月")
        dates.move(15, 370)
        dates.setFont(QFont('Arial', 10))
        # 运行程序
        if __name__ == '__main__':
            app = QApplication(sys.argv)
            window = UserProfile()
            sys.exit(app.exec_())
列表 2-3
用户配置文件 GUI 的代码
```

#### 说明

如果你跟随了本章的内容，那么这个项目只是一个包含背景图像和更多文本标签的更长的版本。使用 Python 的 `try-except` 语句加载标签的图像。

这里有一些新内容如下：

*   我们从 `QtGui` 模块导入了 `QFont` 类，允许我们使用 QLabel 的 `setFont()` 方法修改应用程序中字体的大小和类型。

*   使用 `move()`，我们可以轻松地重叠图像。查看 `displayImages()` 函数，了解如何使用绝对定位来完成此操作。

## 总结

到这一点，你应该对使用 PyQt5 创建自己的 GUI 有一个基本的理解。我们查看使用 QApplication 和 QWidget 类设置基本窗口，对窗口的外观进行了一些简单的修改，学习了如何使用 QLabel 创建文本和图像标签，并了解了如何使用 `move()` 方法在窗口中排列它们。在随后的章节中，我们将继续学习更多的小部件和类，并学习如何使用它们来满足我们希望创建的应用程序的需求。

值得注意的是，这个用户配置文件远非完整。用户的配置文件通常更具有交互性，包括链接、按钮和菜单。随着你学习其他章节，你应该回来改进用户配置文件 GUI，作为应用你所学知识的一种方式。



