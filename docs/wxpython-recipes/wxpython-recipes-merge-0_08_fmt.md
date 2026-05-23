# 9. 拖放

## 配方 9-1. 如何使用拖放

### 问题

如今，大多数计算机用户都会本能地使用拖放（`DnD`）。本周你可能就用它把一些文件从一个文件夹转移到了另一个文件夹！`wxPython` GUI（图形用户界面）工具包内置了 `DnD` 功能。在本配方中，我们将看到实现它有多么简单！

### 解决方案

`wxPython` 提供了几种不同类型的拖放。你可以使用以下类型之一：

*   `wx.FileDropTarget`
*   `wx.TextDropTarget`
*   `wx.PyDropTarget`

前两种不言自明。最后一种，`wx.PyDropTarget`，只是对 `wx.DropTarget` 本身的一个松散封装。它添加了几个普通的 `wx.DropTarget` 所没有的额外便捷方法。我们将从一个 `wx.FileDropTarget` 示例开始。

### 创建 FileDropTarget

![A459092_1_En_9_Fig1_HTML.jpg](img/A459092_1_En_9_Fig1_HTML.jpg)

图 9-1 一个 FileDropTarget 示例

`wxPython` 工具包使得创建放置目标变得非常简单。你确实需要重写一个方法才能使其正常工作，但除此之外，它非常直接。让我们花点时间看一下这个示例代码，然后我会花些时间解释它。

```python
import wx
class MyFileDropTarget(wx.FileDropTarget):
    """"""
    def __init__(self, window):
        """构造函数"""
        wx.FileDropTarget.__init__(self)
        self.window = window
    def OnDropFiles(self, x, y, filenames):
        """
        当文件被放下时，写入放下位置以及文件路径本身
        """
        self.window.SetInsertionPointEnd()
        self.window.updateText("\n%d 个文件被放在 %d,%d:\n" %
                               (len(filenames), x, y))
        for filepath in filenames:
            self.window.updateText(filepath + '\n')
        return True
class DnDPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent=parent)
        file_drop_target = MyFileDropTarget(self)
        lbl = wx.StaticText(self, label="将一些文件拖到这里：")
        self.fileTextCtrl = wx.TextCtrl(self,
                                        style=wx.TE_MULTILINE|wx.HSCROLL|wx.TE_READONLY)
        self.fileTextCtrl.SetDropTarget(file_drop_target)
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(lbl, 0, wx.ALL, 5)
        sizer.Add(self.fileTextCtrl, 1, wx.EXPAND|wx.ALL, 5)
        self.SetSizer(sizer)
    def SetInsertionPointEnd(self):
        """
        将插入点置于文本控件末尾，以防止覆盖
        """
        self.fileTextCtrl.SetInsertionPointEnd()
    def updateText(self, text):
        """
        将文本写入文本控件
        """
        self.fileTextCtrl.WriteText(text)
class DnDFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, parent=None, title="DnD 教程")
        panel = DnDPanel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = DnDFrame()
    app.MainLoop()
```

### 工作原理

这并不太难，对吧？首先要做的是继承 `wx.FileDropTarget`，我们通过 `MyFileDropTarget` 类来实现。在该类中，我们有一个重写的方法 `OnDropFiles`。它接受鼠标的 `x/y` 位置以及被放下的文件路径，然后将这些信息写入文本控件。要将放置目标连接到文本控件，你需要查看 `DnDPanel` 类，我们在其中调用了文本控件的 `SetDropTarget` 方法，并将其设置为我们的放置目标类的一个实例。在我们的面板类中，还有两个方法供放置目标类调用来更新文本控件：`SetInsertionPointEnd` 和 `updateText`。请注意，由于我们将面板对象作为放置目标传递，我们可以随意命名这些方法。如果 `TextCtrl` 本身是放置目标，我们就必须采用不同的方式，这将在下一个示例中看到！

### 创建 TextDropTarget

![A459092_1_En_9_Fig2_HTML.jpg](img/A459092_1_En_9_Fig2_HTML.jpg)

图 9-2 一个 TextDropTarget 示例

当你希望能够将选中的文本拖放到文本控件中时，可以使用 `wx.TextDropTarget`。最常见的例子可能是将网页上的 `URL` 拖到地址栏，或者将一些文本拖到 `Firefox` 的搜索框中。让我们花些时间学习如何在 `wxPython` 中创建这种类型的放置目标！

```python
import wx
class MyTextDropTarget(wx.TextDropTarget):
    def __init__(self, textctrl):
        wx.TextDropTarget.__init__(self)
        self.textctrl = textctrl
    def OnDropText(self, x, y, text):
        self.textctrl.WriteText("(%d, %d)\n%s\n" % (x, y, text))
        return True
    def OnDragOver(self, x, y, d):
        return wx.DragCopy
class DnDPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent=parent)
        lbl = wx.StaticText(self, label="将一些文本拖到这里：")
        self.myTextCtrl = wx.TextCtrl(
            self, style=wx.TE_MULTILINE|wx.HSCROLL|wx.TE_READONLY)
        text_dt = MyTextDropTarget(self.myTextCtrl)
        self.myTextCtrl.SetDropTarget(text_dt)
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(self.myTextCtrl, 1, wx.EXPAND)
        self.SetSizer(sizer)
    def WriteText(self, text):
        self.text.WriteText(text)
class DnDFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(
            self, parent=None, title="DnD 文本教程")
        panel = DnDPanel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = DnDFrame()
    app.MainLoop()
```

我们再次需要继承拖放目标类。在本例中，我将其命名为 `MyTextDropTarget`。在该类中，我们必须重写 `OnDropText` 和 `OnDragOver` 方法。我未能找到关于后者的满意文档，但我猜测它只是返回被拖拽数据的副本。`OnDropText` 方法将文本写入文本控件。请注意，由于我们已将拖放目标直接绑定到文本控件（参见面板类），因此必须使用名为 `WriteText` 的方法来更新文本控件。如果你更改它，将会收到一条错误消息。

### 使用 PyDropTarget 实现自定义拖放

![A459092_1_En_9_Fig3_HTML.jpg](img/A459092_1_En_9_Fig3_HTML.jpg)

图 9-3 一个 PyDropTarget 示例

如果你还没猜到，这些示例是对官方 `wxPython` 演示中拖放示例稍作修改的版本。我们将使用基于其 `URLDragAndDrop` 演示的一些代码来解释 `PyDropTarget`。这个演示的有趣之处在于，你不仅可以创建一个能接受拖拽文本的控件，还可以将另一个控件中的文本拖拽回你的浏览器！让我们来看一下。

```python
import  wx
class MyURLDropTarget(wx.PyDropTarget):
    def __init__(self, window):
        wx.PyDropTarget.__init__(self)
        self.window = window
        self.data = wx.URLDataObject();
        self.SetDataObject(self.data)
    def OnDragOver(self, x, y, d):
        return wx.DragLink
    def OnData(self, x, y, d):
        if not self.GetData():
            return wx.DragNone
        url = self.data.GetURL()
        self.window.AppendText(url + "\n")
        return d
class DnDPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent=parent)
        font = wx.Font(12, wx.SWISS, wx.NORMAL, wx.BOLD, False)

        # 创建并设置第一组控件
        lbl = wx.StaticText(self,
                            label="从浏览器拖拽一些 URL 到这里：")
        lbl.SetFont(font)
        self.dropText = wx.TextCtrl(
            self, size=(200,200),
            style=wx.TE_MULTILINE|wx.HSCROLL|wx.TE_READONLY)
        dt = MyURLDropTarget(self.dropText)
        self.dropText.SetDropTarget(dt)
        firstSizer = self.addWidgetsToSizer([lbl, self.dropText])

        # 创建并设置第二组控件
        lbl = wx.StaticText(self, label="将此 URL 拖拽到你的浏览器：")
        lbl.SetFont(font)
        self.draggableURLText = wx.TextCtrl(self,
                                            value="http://www.mousevspython.com")
        self.draggableURLText.Bind(wx.EVT_MOTION, self.OnStartDrag)
        secondSizer = self.addWidgetsToSizer([lbl, self.draggableURLText])

        # 将尺寸器添加到主尺寸器
        mainSizer = wx.BoxSizer(wx.VERTICAL)
        mainSizer.Add(firstSizer, 0, wx.EXPAND)
        mainSizer.Add(secondSizer, 0, wx.EXPAND)
        self.SetSizer(mainSizer)
    def addWidgetsToSizer(self, widgets):
        """
        返回一个充满控件的尺寸器
        """
        sizer = wx.BoxSizer(wx.HORIZONTAL)
        for widget in widgets:
            if isinstance(widget, wx.TextCtrl):
                sizer.Add(widget, 1, wx.EXPAND|wx.ALL, 5)
            else:
                sizer.Add(widget, 0, wx.ALL, 5)
        return sizer
    def OnStartDrag(self, evt):
        """"""
        if evt.Dragging():
            url = self.draggableURLText.GetValue()
            data = wx.URLDataObject()
            data.SetURL(url)
            dropSource = wx.DropSource(self.draggableURLText)
            dropSource.SetData(data)
            result = dropSource.DoDragDrop()
class DnDFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, parent=None,
                          title="DnD URL 教程", size=(800,600))
        panel = DnDPanel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = DnDFrame()
    app.MainLoop()
```

第一个类是我们的放置目标类。这里我们创建了一个 `wx.URLDataObject` 来存储我们的 `URL` 信息。然后在 `OnData` 方法中，我们提取 `URL` 并将其追加到绑定的文本控件中。在我们的面板类中，我们以与其他两个示例相同的方式连接放置目标，因此我们将跳过这部分，直接进入新内容。第二个文本控件是我们需要关注的地方。在这里，我们通过 `EVT_MOTION` 将文本控件绑定到鼠标移动事件。在鼠标移动事件处理程序（`OnStartDrag`）中，我们检查以确保用户正在拖拽。如果是，则从文本框中获取值并将其添加到新创建的 `URLDataObject` 中。接下来，我们创建一个 `DropSource` 实例，并将我们的第二个文本控件传递给它，因为它是源。我们将源的数据设置为 `URLDataObject`。最后，我们在拖拽源（文本控件）上调用 `DoDragDrop`，它将通过移动、复制、取消或失败来响应。如果你将 `URL` 拖拽到浏览器的地址栏，它将会复制。否则，它可能无法工作。现在，让我们运用所学知识，创建一些原创的东西！

> 注意
> 某些网页浏览器可能无法与此代码配合使用。例如，我可以在 `Linux` 上的 `Google Chrome` 中正常使用，但在 `Mozilla Firefox` 中则不行。

## 创建自定义拖放应用

![A459092_1_En_9_Fig4_HTML.jpg](img/A459092_1_En_9_Fig4_HTML.jpg)

图 9-4 一个自定义的拖放应用程序

我认为将文件放置目标演示程序改造成一个带有 `ObjectListView` 控件（一个 `ListCtrl` 包装器）的程序会很有趣，这个控件可以告诉我们拖入其中的文件的一些信息。我们将显示以下信息：文件名、创建日期、修改日期和文件大小。代码如下。

```python
import os
import stat
import time
import wx
from ObjectListView import ObjectListView, ColumnDefn

class MyFileDropTarget(wx.FileDropTarget):
    """"""
    def __init__(self, window):
        """构造函数"""
        wx.FileDropTarget.__init__(self)
        self.window = window

    def OnDropFiles(self, x, y, filenames):
        """
        当文件被放下时，更新显示
        """
        self.window.updateDisplay(filenames)
        return True

class FileInfo(object):
    """"""
    def __init__(self, path, date_created, date_modified, size):
        """构造函数"""
        self.name = os.path.basename(path)
        self.path = path
        self.date_created = date_created
        self.date_modified = date_modified
        self.size = size

class MainPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent=parent)
        self.file_list = []
        file_drop_target = MyFileDropTarget(self)
        self.olv = ObjectListView(
            self, style=wx.LC_REPORT|wx.SUNKEN_BORDER)
        self.olv.SetDropTarget(file_drop_target)
        self.setFiles()
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(self.olv, 1, wx.EXPAND)
        self.SetSizer(sizer)

    def updateDisplay(self, file_list):
        """"""
        for path in file_list:
            file_stats = os.stat(path)
            creation_time = time.strftime(
                "%m/%d/%Y %I:%M %p",
                time.localtime(file_stats[stat.ST_CTIME]))
            modified_time = time.strftime(
                "%m/%d/%Y %I:%M %p",
                time.localtime(file_stats[stat.ST_MTIME]))
            file_size = file_stats[stat.ST_SIZE]
            if file_size > 1024:
                file_size = file_size / 1024.0
                file_size = "%.2f KB" % file_size
            self.file_list.append(FileInfo(path,
                                           creation_time,
                                           modified_time,
                                           file_size))
        self.olv.SetObjects(self.file_list)

    def setFiles(self):
        """"""
        self.olv.SetColumns([
            ColumnDefn("名称", "left", 220, "name"),
            ColumnDefn("创建日期", "left", 150, "date_created"),
            ColumnDefn("修改日期", "left", 150, "date_modified"),
            ColumnDefn("大小", "left", 100, "size")
        ])
        self.olv.SetObjects(self.file_list)

class MainFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None,
                          title="OLV DnD 教程", size=(800,600))
        panel = MainPanel(self)
        self.Show()

def main():
    """"""
    app = wx.App(False)
    frame = MainFrame()
    app.MainLoop()

if __name__ == "__main__":
    main()
```

这里的大部分内容你之前都见过。我们有 `FileDropTarget` 子类，我们将面板连接到它，然后将 `ObjectListView` 控件连接到放置目标实例。我们还有一个用于保存文件相关数据的通用类。如果你运行此程序并将文件夹拖入其中，你将无法获得正确的文件大小。你可能需要遍历文件夹并累加其中文件的大小才能使其正常工作。请随意自行修复。无论如何，程序的核心在于 `updateDisplay` 方法。在这里，我们获取文件的关键统计信息，并将其转换为更易读的格式，因为大多数人无法理解以秒为单位（从纪元开始）的日期。一旦我们对数据进行了处理，就将其显示出来。这难道不是很酷吗？

现在，你应该知道如何在 wxPython 中执行至少三种不同类型的拖放操作了。理想情况下，你会负责任地使用这些新信息，并在不久的将来创建一些全新的开源应用程序。祝你好运！

## 配方 9-2. 如何将文件从你的应用拖放到操作系统

### 问题

你会遇到的一个比较常见的用例是，需要能够将文件从你自己的自定义应用程序拖放到文件系统。在之前的配方中，你看到了将文件拖入应用程序的示例。现在，我们将研究如何将文件拖出。

### 解决方案

![A459092_1_En_9_Fig5_HTML.jpg](img/A459092_1_En_9_Fig5_HTML.jpg)

图 9-5 一个自定义的 DnD 应用程序

你可能会想使用 `wx.ListCtrl` 或 `ObjectListView` 控件，因为它们是最常用于显示文件信息的控件。在本例中，我们将使用 `wx.ListCtrl`。让我们来看一些代码。

```python
import wx
import os
import time

class MyListCtrl(wx.ListCtrl):
    def __init__(self, parent, id):
        wx.ListCtrl.__init__(self, parent, id,
                             style=wx.LC_REPORT)
        files = os.listdir('.')
        self.InsertColumn(0, '名称')
        self.InsertColumn(1, '扩展名')
        self.InsertColumn(2, '大小',
                          wx.LIST_FORMAT_RIGHT)
        self.InsertColumn(3, '修改时间')
        self.SetColumnWidth(0, 220)
        self.SetColumnWidth(1, 70)
        self.SetColumnWidth(2, 100)
        self.SetColumnWidth(3, 420)
        j = 0
        for i in files:
            (name, ext) = os.path.splitext(i)
            size = os.path.getsize(i)
            sec = os.path.getmtime(i)
            self.InsertStringItem(j, "{}{}".format(name, ext))
            self.SetStringItem(j, 1, ext)
            self.SetStringItem(j, 2, str(size) + ' B')
            self.SetStringItem(
                j, 3, time.strftime('%Y-%m-%d %H:%M',
                                    time.localtime(sec)))
            if os.path.isdir(i):
                self.SetItemImage(j, 1)
            elif 'py' in ext:
                self.SetItemImage(j, 2)
            elif 'jpg' in ext:
                self.SetItemImage(j, 3)
            elif 'pdf' in ext:
                self.SetItemImage(j, 4)
            else:
                self.SetItemImage(j, 0)
            if (j % 2) == 0:
                self.SetItemBackgroundColour(j, 'light blue')
            j = j + 1

class DnDFrame(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title='DnD 文件')
        panel = wx.Panel(self)
        p1 = MyListCtrl(panel, -1)
        p1.Bind(wx.EVT_LIST_BEGIN_DRAG, self.onDrag)
        sizer = wx.BoxSizer()
        sizer.Add(p1, 1, wx.EXPAND)
        panel.SetSizer(sizer)
        self.Center()
        self.Show(True)

    def onDrag(self, event):
        """"""
        data = wx.FileDataObject()
        obj = event.GetEventObject()
        id = event.GetIndex()
        filename = obj.GetItem(id).GetText()
        dirname = os.path.dirname(os.path.abspath(
            os.listdir(".")[0]))
        fullpath = os.path.join(dirname, filename)
        data.AddFile(fullpath)
        dropSource = wx.DropSource(obj)
        dropSource.SetData(data)
        result = dropSource.DoDragDrop()
        print(fullpath)

if __name__ == '__main__':
    app = wx.App(False)
    frame = DnDFrame()
    app.MainLoop()
```

### 工作原理

这里有几点很重要。首先，你需要绑定到 `EVT_LIST_BEGIN_DRAG` 以捕获相应的事件。然后，在你的处理程序中，你需要创建一个 `wx.FileDataObject` 对象，并使用其 `AddFile` 方法将完整路径追加到其内部文件列表中。根据 wxPython 文档，`AddFile` 仅适用于 Windows；然而，由于 wxPython 的创建者 Robin Dunn 推荐此方法，我采用了它。我还要指出，它在 Xubuntu 14.04 上对我也是有效的。无论如何，我们还需要定义 `DropSource` 并调用其 `DoDragDrop` 方法，这样就完成了。

至此，你应该对如何让你的应用程序能够将文件拖放到桌面有了一个概念。这真的很酷，我认为这是对你应用程序的一个非常巧妙的补充。