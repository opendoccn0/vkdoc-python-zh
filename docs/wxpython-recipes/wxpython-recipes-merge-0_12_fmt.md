# 13. 在控件中使用对象

## 配方 13-1. 使用 ObjectListView 替代 ListCtrl

### 问题

wxPython 的 `ListCtrl` 是一个非常方便的控件。不幸的是，它用起来也很麻烦。这一发现促使在莫桑比克传教的 Phillip Piper 编写了 ObjectListView，它是 `wx.ListCtrl` 的一个封装。现在由 wxPython 社区的其他成员维护。

ObjectListView 实际上增加了功能，因为它使用对象来创建行，从而使得从多个列获取信息变得更加容易。Piper 先生还添加了许多其他便利功能，例如更容易添加自定义编辑器、交替行颜色、自动排序行等等！本章将帮助你学习使用 ObjectListView 的一些基础知识，以便你能够在未来的项目中使用它。本章并非对该控件的详尽介绍，因为它的文档实际上已经非常完善了。

需要注意的是，ObjectListView 并不能直接替代标准的列表控件。其设置方式有很大不同。幸运的是，你可以通过 pip 安装 ObjectListView：

> pip install objectlistview

### 解决方案

让我们看一个相当简单的例子。我们将首先创建一个简单的类，ObjectListView 将把它用作数据模型。

```
class Book(object):
    """
    Book 对象的模型
    包含以下属性：
    'ISBN', 'Author', 'Manufacturer', 'Title'
    """
    def __init__(self, title, author, isbn, mfg):
        self.isbn = isbn
        self.author = author
        self.mfg = mfg
        self.title = title
```

你可以将此代码放入一个单独的文件中，或者将其添加到我们接下来要查看的 wxPython 代码中。这个类所做的只是定义我们的数据模型，它将与 ObjectListView 控件中的列相匹配。现在我们准备查看 wxPython 代码。

```
import wx
from ObjectListView import ObjectListView, ColumnDefn

class MainPanel(wx.Panel):
    def __init__(self, parent):
        wx.Panel.__init__(self, parent=parent, id=wx.ID_ANY)
        self.products = [Book("wxPython in Action", "Robin Dunn",
                              "1932394621", "Manning"),
                         Book("Hello World", "Warren and Carter Sande",
                              "1933988495", "Manning")
                         ]
        self.dataOlv = ObjectListView(self, wx.ID_ANY,
                                      style=wx.LC_REPORT|wx.SUNKEN_BORDER)
        self.setBooks()

        # 允许双击编辑单元格值（代码后有解释）
        self.dataOlv.cellEditMode = ObjectListView.CELLEDIT_SINGLECLICK

        # 创建一个更新按钮
        updateBtn = wx.Button(self, wx.ID_ANY, "Update OLV")
        updateBtn.Bind(wx.EVT_BUTTON, self.updateControl)

        # 创建一些尺寸器
        mainSizer = wx.BoxSizer(wx.VERTICAL)
        mainSizer.Add(self.dataOlv, 1, wx.ALL|wx.EXPAND, 5)
        mainSizer.Add(updateBtn, 0, wx.ALL|wx.CENTER, 5)
        self.SetSizer(mainSizer)

    def updateControl(self, event):
        """
        更新对象列表视图控件
        """
        print("updating...")
        product_dict = [
            {"title":"Core Python Programming", "author":"Wesley Chun",
             "isbn":"0132269937", "mfg":"Prentice Hall"},
            {"title":"Python Programming for the Absolute Beginner",
             "author":"Michael Dawson", "isbn":"1598631128",
             "mfg":"Course Technology"},
            {"title":"Learning Python", "author":"Mark Lutz",
             "isbn":"0596513984", "mfg":"O'Reilly"}
        ]
        data = self.products + product_dict
        self.dataOlv.SetObjects(data)

    def setBooks(self, data=None):
        self.dataOlv.SetColumns([
            ColumnDefn("Title", "left", 220, "title"),
            ColumnDefn("Author", "left", 200, "author"),
            ColumnDefn("ISBN", "right", 100, "isbn"),
            ColumnDefn("Mfg", "left", 180, "mfg")
        ])
        self.dataOlv.SetObjects(self.products)

class MainFrame(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, parent=None, id=wx.ID_ANY,
                          title="ObjectListView Demo", size=(800,600))
        panel = MainPanel(self)

class GenApp(wx.App):
    def __init__(self, redirect=False, filename=None):
        wx.App.__init__(self, redirect, filename)

    def OnInit(self):
        # 在此处创建框架
        frame = MainFrame()
        frame.Show()
        return True

def main():
    """
    运行演示程序
    """
    app = GenApp()
    app.MainLoop()

if __name__ == "__main__":
    main()
```

### 工作原理

如果你运行这段代码，应该会看到一个类似图 13-1 所示的应用程序界面。

![A459092_1_En_13_Fig1_HTML.jpg](img/A459092_1_En_13_Fig1_HTML.jpg)

图 13-1 ObjectListView 控件运行示例

现在让我们看看这一切是如何实现的。首先，我创建了一个通用的 `Book` 类，包含以下属性：`isbn`、`author`、`mfg` 和 `title`。我们将使用这个类在 ObjectListView 中创建行。接着，我们创建一个标准面板，并在其上放置一个 ObjectListView 和一个按钮控件。你还会注意到有一个简短的“Book”对象列表。ObjectListView 通过 `LC_REPORT` 样式标志设置为报表模式。它还有其他模式，但这里不做介绍。报表模式看起来最像 Windows 资源管理器中的详细信息模式。

下一段代码有点特别。

```
self.dataOlv.cellEditMode = ObjectListView.CELLEDIT_SINGLECLICK
```

这段代码告诉我们的控件，允许通过双击来编辑行中的所有单元格（第一个单元格除外）。我不明白为什么这样设计，因为看起来只需单击一下就应该能编辑。甚至文档也说单击一次就足够了。也许这是 Windows 的限制。无论如何，要编辑任意行的第一个单元格，只需选中它并按 F2 键。

初始化方法中的最后几行只是将控件放入尺寸管理器中。下一段有趣的代码在 `updateControl` 方法中，我们在这里实际更新 ObjectListView 的内容。我展示了两种不同的更新方式。第一种是直接使用 `Book` 对象的产品列表，并将该列表传递给 ObjectListView 的 `SetObjects` 方法。第二种方式是使用字典。字典的键必须与 `ColumnDefn` 的 `valueGetter` 名称匹配（我们将在 `setBooks` 方法中看到这一点）。字典的值可以是任何你想要的内容。在我的示例中，我实际上将 `Book` 对象列表和字典列表合并，并对结果调用 `SetObjects`。

在 `setBooks` 方法中，我们定义 ObjectListView 的列。这是通过将 `ColumnDefn` 对象列表传递给 ObjectListView 的 `SetColumns` 方法完成的。`ColumnDefn` 有很多参数，但我们只介绍前四个。参数一是列的标题；参数二是列的整体对齐方式；参数三是列的宽度；参数四是 `valueGetter` 名称。这个名称必须与之前提到的字典方法中的键，或者你使用的类（本例中是我的 `Book` 类）的属性相匹配。否则，某些数据将不会显示在控件中。

如果你想了解如何访问行对象的一些数据，可以在此应用程序中添加另一个按钮，并将其绑定到以下函数：

```
def getRowInfo(self, event):
    """"""
    rowObj = self.dataOlv.GetSelectedObject()
    print(rowObj.author)
    print(rowObj.title)
```

现在，你可以选择一行，并使用 ObjectListView 的 `GetSelectedObject` 方法获取行对象。获取后，你就可以访问该对象的属性，比如 `author` 和 `title`，以及你定义的任何其他属性。这比使用 `ListCtrl` 要简单得多，在 `ListCtrl` 中你必须获取列和行才能找到每个项目的信息。

以上涵盖了使用 ObjectListView 的基础知识。请务必下载源代码，因为它包含许多有趣的演示，其中包括一个允许用户使用自绘组合框编辑某些单元格的示例！文档也非常详尽且组织良好。如果我需要 `ListCtrl`，我总是选择使用 ObjectListView，因为我觉得它功能更丰富，而且更容易使用。

## 配方 13-2：在 ComboBox 或 ListBox 中存储对象

### 问题

这个配方的灵感来源于 wxPython IRC 频道上关于如何在 `wx.ListBox` 中存储对象的讨论。随后在同一天，StackOverflow 上出现了关于同样问题的提问，但这次是关于 `wx.ComboBox` 的。幸运的是，这两个控件都继承自 `wx.ItemContainer`，并包含 `Append` 方法，该方法允许你将一个对象与控件中的某个项目关联起来。在本章中，你将了解如何实现这一点。

### 解决方案

![A459092_1_En_13_Fig2_HTML.jpg](img/A459092_1_En_13_Fig2_HTML.jpg)

图 13-2 向 wx.ListBox 添加对象

我们从 `ListBox` 开始（见图 13-2）。让我们直接进入代码，因为我认为这样你会理解得更快。

```
import wx

class Car(object):
    """"""
    def __init__(self, id, model, make, year):
        """构造方法"""
        self.id = id
        self.model = model
        self.make = make
        self.year = year

class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title="ListBox 对象教程")
        panel = wx.Panel(self, wx.ID_ANY)

        ford = Car(0, "Ford", "F-150", "2008")
        chevy = Car(1, "Chevrolet", "Camaro", "2010")
        nissan = Car(2, "Nissan", "370Z", "2005")

        sampleList = []
        lb = wx.ListBox(panel,
                        size=wx.DefaultSize,
                        choices=sampleList)
        self.lb = lb
        lb.Append(ford.make, ford)
        lb.Append(chevy.make, chevy)
        lb.Append(nissan.make, nissan)
        lb.Bind(wx.EVT_LISTBOX, self.onSelect)

        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(lb, 0, wx.ALL, 5)
        panel.SetSizer(sizer)

    def onSelect(self, event):
        """"""
        selection = self.lb.GetStringSelection()
        if selection:
            print("你选择了：" + selection)
            obj = self.lb.GetClientData(self.lb.GetSelection())
            text = """
            该对象的属性是：
            %s  %s    %s  %s
            """ % (obj.id, obj.make, obj.model, obj.year)
            print(text)

if __name__ == "__main__":
    app = wx.App(False)
    frame = MyForm()
    frame.Show()
    app.MainLoop()
```

### 工作原理

那么，这是如何工作的呢？让我们花点时间来解析这个示例。首先，我们创建一个非常简单的 `Car` 类，其中定义了四个属性：`ID`、`model`、`make` 和 `year`。然后，我们创建一个简单的框架，包含一个面板和 `ListBox` 控件。如你所见，我们使用 `ListBox` 继承的 `Append` 方法，先添加每个 `Car` 对象的“make”字符串，然后添加对象本身。这样，我们就可以将列表框中的每个项目与一个对象关联起来。最后，我们将 `ListBox` 绑定到 `EVT_LISTBOX`，以便了解当从控件中选择一个项目时如何访问该对象。

要了解如何实现这一点，请查看 `onSelect` 方法。在这里，我们可以看到需要调用 `ListBox` 的 `GetClientData` 方法，并将当前选中的项目传递给它。这将返回我们之前关联的对象。现在，我们可以访问该方法的每个属性。在这个示例中，我们只是将所有内容打印到标准输出。现在，让我们看看如何使用 `wx.ComboBox` 实现同样的功能。

## 向 `wx.ComboBox` 添加对象

![A459092_1_En_13_Fig3_HTML.jpg](img/A459092_1_En_13_Fig3_HTML.jpg)

图 13-3

向 `wx.ComboBox` 添加对象

`wx.ComboBox` 的代码几乎相同，所以为了有趣，我们来做一点重构。请看下面的代码。

```python
import wx
class Car:
    """"""
    def __init__(self, id, model, make, year):
        """构造函数"""
        self.id = id
        self.model = model
        self.make = make
        self.year = year
class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title="教程")
        panel = wx.Panel(self, wx.ID_ANY)
        cars = [Car(0, "福特", "F-150", "2008"),
                Car(1, "雪佛兰", "科迈罗", "2010"),
                Car(2, "日产", "370Z", "2005")]
        sampleList = []
        self.cb = wx.ComboBox(panel,
                              size=wx.DefaultSize,
                              choices=sampleList)
        self.widgetMaker(self.cb, cars)
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(self.cb, 0, wx.ALL, 5)
        panel.SetSizer(sizer)
    def widgetMaker(self, widget, objects):
        """"""
        for obj in objects:
            widget.Append(obj.make, obj)
        widget.Bind(wx.EVT_COMBOBOX, self.onSelect)
    def onSelect(self, event):
        """"""
        print("你选择了: " + self.cb.GetStringSelection())
        obj = self.cb.GetClientData(self.cb.GetSelection())
        text = """
该对象的属性为:
%s  %s    %s  %s
""" % (obj.id, obj.make, obj.model, obj.year)
        print(text)
if __name__ == "__main__":
    app = wx.App(False)
    frame = MyForm()
    frame.Show()
    app.MainLoop()
```

在这个例子中，步骤完全相同。但如果我们有多个需要执行此类操作的 `ComboBox` 呢？那将产生大量冗余代码。因此，我们编写一个名为 `widgetMaker` 的简单辅助方法，由它来替我们完成追加和事件绑定操作。我们还可以让它构建控件、将控件添加到 `sizer` 中，甚至执行其他操作，但为了简化本例，我们保持其功能简单。总之，要使其工作，我们需要传入 `ComboBox` 控件以及要添加到该控件中的对象列表。`widgetMaker` 会替我们将这些对象追加到 `ComboBox` 中。其余代码保持不变，只是需要绑定的事件略有不同。

如你所见，这是一个相当简单的小练习，但它能让你的图形用户界面更加健壮。你可以在数据库应用程序中应用此方法。我可以想象自己在处理 `SqlAlchemy` 结果集时使用它。发挥你的创造力，我相信你也能找到它的绝佳用途。