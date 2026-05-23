# 7. 使用配置文件

## 配方 7-1. 从配置文件生成对话框

### 问题

在我的博客上写了一篇关于出色的 `ConfigObj` 包的文章后，一位读者问我是否有一种方法可以使用配置文件来生成对话框。我接受了这个想法并决定尝试一下。对于这个配方，除了 `wxPython` 之外，你还需要安装 `ConfigObj`。如果你还没有 `ConfigObj`，只需使用 `pip` 安装它：

```
pip install configobj
```

现在你已经安装了 `ConfigObj`，我们可以继续了。我们需要做的第一件事是创建某种配置文件，用于生成对话框。将以下内容放入一个名为 `config.ini` 的文件中：

```
[Labels]
server = 更新服务器：
username = 用户名：
password = 密码：
update interval = 更新间隔：
agency = 机构过滤器：
filters = ""
[Values]
server = http://www.someCoolWebsite/hackery.php
username = ""
password = ""
update interval = 2
agency_choices = 包括所有机构，不包括, 包括所有机构，不包括, 排除所有机构，不包括
filters = ""
```

这个配置文件有两个部分：`Labels` 和 `Values`。`Labels` 部分包含我们将用于创建 `wx.StaticText` 控件的标签。`Values` 部分包含一些示例值，我们可以用于相应的文本控件和一个组合框。请注意，`agency_choices` 字段是一个列表。列表中的第一项将是组合框中的默认选项，其他两项是控件的实际内容。

### 解决方案

![A459092_1_En_7_Fig1_HTML.jpg](img/A459092_1_En_7_Fig1_HTML.jpg)

图 7-1 从配置文件生成的对话框

现在我们知道用户界面的基础是什么，我们可以编写代码了。代码完成后，你将得到一个类似于图 7-1 所示的对话框。现在让我们深入研究代码本身。

```
import configobj
import wx

class PreferencesDialog(wx.Dialog):
    """
    创建并显示一个偏好设置对话框，允许用户更改一些设置。
    """
    def __init__(self):
        """
        初始化对话框
        """
        wx.Dialog.__init__(self, None, title="Preferences",
                           size=(550,300))
        self.createWidgets()

    def createWidgets(self):
        """
        在对话框中创建并布局控件
        """
        lblSizer = wx.BoxSizer(wx.VERTICAL)
        valueSizer = wx.BoxSizer(wx.VERTICAL)
        btnSizer = wx.StdDialogButtonSizer()
        colSizer = wx.BoxSizer(wx.HORIZONTAL)
        mainSizer = wx.BoxSizer(wx.VERTICAL)

        iniFile = "config.ini"
        self.config = configobj.ConfigObj(iniFile)
        labels = self.config["Labels"]
        values = self.config["Values"]
        self.widgetNames = values

        font = wx.Font(12, wx.SWISS, wx.NORMAL, wx.BOLD)
        for key in labels:
            value = labels[key]
            lbl = wx.StaticText(self, label=value)
            lbl.SetFont(font)
            lblSizer.Add(lbl, 0, wx.ALL, 5)

        for key in values:
            print(key)
            value = values[key]
            if isinstance(value, list):
                default = value[0]
                choices = value[1:]
                cbo = wx.ComboBox(self, value=value[0],
                                 size=wx.DefaultSize, choices=choices,
                                 style=wx.CB_DROPDOWN|wx.CB_READONLY,
                                 name=key)
                valueSizer.Add(cbo, 0, wx.ALL, 5)
            else:
                txt = wx.TextCtrl(self, value=value, name=key)
                valueSizer.Add(txt, 0, wx.ALL|wx.EXPAND, 5)

        saveBtn = wx.Button(self, wx.ID_OK, label="Save")
        saveBtn.Bind(wx.EVT_BUTTON, self.onSave)
        btnSizer.AddButton(saveBtn)

        cancelBtn = wx.Button(self, wx.ID_CANCEL)
        btnSizer.AddButton(cancelBtn)
        btnSizer.Realize()

        colSizer.Add(lblSizer)
        colSizer.Add(valueSizer, 1, wx.EXPAND)
        mainSizer.Add(colSizer, 0, wx.EXPAND)
        mainSizer.Add(btnSizer, 0, wx.ALL | wx.ALIGN_RIGHT, 5)
        self.SetSizer(mainSizer)

    def onSave(self, event):
        """
        将值保存到磁盘
        """
        for name in self.widgetNames:
            widget = wx.FindWindowByName(name)
            if isinstance(widget, wx.ComboBox):
                selection = widget.GetValue()
                choices = widget.GetItems()
                choices.insert(0, selection)
                self.widgetNames[name] = choices
            else:
                value = widget.GetValue()
                self.widgetNames[name] = value

        self.config.write()
        self.EndModal(0)

class MyApp(wx.App):
    """"""
    def OnInit(self):
        """构造器"""
        dlg = PreferencesDialog()
        dlg.ShowModal()
        dlg.Destroy()
        return True

if __name__ == "__main__":
    app = MyApp(False)
    app.MainLoop()
```

### 工作原理

首先，我们继承 `wx.Dialog` 并调用其 `createWidgets` 方法。该方法会读取我们的配置文件，并利用其中的数据来创建显示界面。读取配置后，我们遍历 `Labels` 部分中的键，并根据需要创建静态文本控件。接着，我们遍历其他部分中的值，并使用条件语句检查控件类型。在本例中，我们只关心 `wx.TextCtrl` 和 `wx.Combobox`。这正是 `ConfigObj` 的用武之地，因为它实际上可以对配置文件中的某些条目进行类型转换。如果你使用 `configspec`，还可以实现更精细的控制，这可能是你扩展本教程时想要采用的方式。请注意，对于文本控件和组合框，我设置了 `name` 字段。这对于保存数据至关重要，我们稍后就会看到这一点。

总之，在两个循环中，我们都使用垂直的 `BoxSizer` 来容纳控件。你可能希望将其替换为 `GridBagSizer` 或 `FlexGridSizer`，以适应你的特定界面。我个人非常喜欢 `BoxSizer`。我还使用了 `StdDialogButtonSizer` 来放置按钮。如果你为按钮使用了正确的标准 ID，这个 sizer 会以跨平台的方式将它们按正确顺序排列。这非常方便，尽管它接受的参数不多。

我们关心的下一个方法是 `onSave`。这里用于保存用户输入的任何内容。

在程序的前面部分，我从配置中获取了控件名称，现在我们对这些名称进行遍历。我们调用 `wx.FindWindowByName` 来按名称查找控件。然后再次使用 `isinstance` 来检查我们拥有的是哪种控件。完成后，我们使用 `GetValue` 获取控件保存的值，并将该值赋给配置中的相应字段。循环结束后，我们将数据写入磁盘。最后一步是调用 `EndModal(0)` 来关闭对话框，进而关闭应用程序。

现在你已经了解了从配置文件生成对话框的基础知识。我认为使用某种包含控件类型名称（可能以字符串形式）的字典，可能是让此脚本与其他控件配合使用的一种简单方法。你还会注意到，本示例中完全没有进行验证！这是留给你来扩展这段代码的任务。发挥你的想象力，并告诉我你的成果。

## 配方 7-2. 将数据保存到配置文件

### 问题

在应用程序中持久化数据的方法有很多。在编写用户界面时，很多时候你都需要保存用户的偏好设置。你可以使用简单的数据库，比如 `SQLite`，也可以使用配置文件。在本例中，我们将选择配置文件。`Python` 内置了一个名为 `configparser` 的便捷库，你可以用它来创建和操作配置文件。不过，我更喜欢使用 `ConfigObj`，这是一个需要下载并安装的包。

### 解决方案

`ConfigObj` 比 `configparser` 更容易使用，并且也提供了验证功能。`ConfigObj` 还可以从配置文件中返回 `Python` 类型，而 `configparser` 只返回字符串。如果你没有安装 `ConfigObj`，可以使用 `pip` 进行安装。

```
pip install configobj
```

安装完成后，我们就可以继续创建一个简单的控制器，用于使用 `ConfigObj` 创建和访问我们的配置文件。

### 创建控制器

在设计用户界面时，遵循模型-视图-控制器（`MVC`）范式是很常见的。控制器通常包含实际执行操作的代码，例如从配置文件读取和写入数据。模型通常是对数据库甚至控件本身的描述，`wxPython` 通过 `XRC` 支持这一点。视图是绘制用户界面的代码，因此在本例中，它将是 `wxPython` 代码的主要部分。这次我们不需要关心模型，所以我们将从控制器开始。

```
# controller.py
import configobj
import os
import sys

appPath = os.path.abspath(os.path.dirname(os.path.join(sys.argv[0])))
inifile = os.path.join(appPath, "example.ini")

def create_config():
    """
    创建配置文件
    """
    config = configobj.ConfigObj()
    config.filename = inifile
    config['update server'] = "http://www.someCoolWebsite/hackery.php"
    config['username'] = ""
    config['password'] = ""
    config['update interval'] = 2
    config['agency filter'] = 'include'
    config['filters'] = ""
    config.write()

def get_config():
    """
    打开配置文件并返回一个 configobj 对象
    """
    if not os.path.exists(inifile):
        create_config()
    return configobj.ConfigObj(inifile)
```

### 工作原理

这段代码非常直接。在 `create_config` 函数中，它会在运行此脚本的同一目录下创建一个 `example.ini` 文件。该配置文件有六个字段，但没有分区。在 `get_config` 函数中，代码会检查配置文件是否存在，如果不存在则创建它。无论如何，该函数都会向调用者返回一个 `ConfigObj` 对象。我们将把这个脚本放入 `controller.py` 中。

### 创建视图

![A459092_1_En_7_Fig2_HTML.jpg](img/A459092_1_En_7_Fig2_HTML.jpg)

图 7-2

使用 wxPython 保存配置文件

对于我们的视图，我们需要做的就是继承 `wx.Dialog` 类来创建一个偏好设置对话框。这段代码有点长，所以我们分段来讲解。

```python
import controller
import os
import sys
import wx
from wx.lib.buttons import GenBitmapTextButton
appPath = os.path.abspath(os.path.dirname(os.path.join(sys.argv[0])))
class CloseBtn(GenBitmapTextButton):
    """
    创建一个可复用的带位图的关闭按钮
    """
    def __init__(self, parent, label="Close"):
        """构造函数"""
        font = wx.Font(16, wx.SWISS, wx.NORMAL, wx.BOLD)
        img = wx.Bitmap(r"%s/images/cancel.png" % appPath)
        GenBitmapTextButton.__init__(self, parent, wx.ID_CLOSE, img,
                                     label=label, size=(110, 50))
        self.SetFont(font)
```

第一段代码只是创建了一个简单的按钮来关闭应用程序。我们将其抽象出来，以便更简单地共享这段代码。例如，你甚至可以将这段代码放入它自己的模块中，供多个应用程序导入。现在让我们看看主对话框的代码。

```python
class PreferencesDialog(wx.Dialog):
    """
    创建并显示一个偏好设置对话框，允许用户更改一些设置。
    """
    def __init__(self):
        """
        初始化对话框
        """
        wx.Dialog.__init__(self, None, wx.ID_ANY, 'Preferences', size=(550,400))
        appPath = controller.appPath

        # 创建控件
        font = wx.Font(12, wx.SWISS, wx.NORMAL, wx.BOLD)
        serverLbl = wx.StaticText(self, label="Update Server:")
        self.serverTxt = wx.TextCtrl(self)
        self.serverTxt.Disable()
        usernameLbl = wx.StaticText(self, label="Username:")
        self.usernameTxt = wx.TextCtrl(self)
        self.usernameTxt.Disable()
        passwordLbl = wx.StaticText(self, label="Password:")
        self.passwordTxt = wx.TextCtrl(self,
                                       style=wx.TE_PASSWORD)
        self.passwordTxt.Disable()
        updateLbl = wx.StaticText(self, label="Update Interval:")
        self.updateTxt = wx.TextCtrl(self)
        minutesLbl = wx.StaticText(self, label="minutes")
        agencyLbl = wx.StaticText(self, label="Agency Filter:")
        choices = ["Include all agencies except",
                   "Exclude all agencies except"]
        self.agencyCbo = wx.ComboBox(
            self, value="Include all agencies except",
            choices=choices,
            style=wx.CB_DROPDOWN|wx.CB_READONLY)
        self.agencyCbo.SetFont(font)
        self.filterTxt = wx.TextCtrl(self, wx.ID_ANY, "")
        img = wx.Bitmap(r"%s/images/filesave.png" % appPath)
        saveBtn = GenBitmapTextButton(
            self, wx.ID_ANY, img, "Save", size=(110, 50))
        saveBtn.Bind(wx.EVT_BUTTON, self.savePreferences)
        cancelBtn = CloseBtn(self, label="Cancel")
        cancelBtn.Bind(wx.EVT_BUTTON, self.onCancel)

        # 设置控件的字体
        widgets = [serverLbl, usernameLbl, passwordLbl,
                   updateLbl, agencyLbl, minutesLbl,
                   self.serverTxt, self.usernameTxt,
                   self.passwordTxt, self.updateTxt,
                   self.agencyCbo, self.filterTxt, saveBtn,
                   cancelBtn]
        for widget in widgets:
            widget.SetFont(font)

        # 布局控件
        mainSizer = wx.BoxSizer(wx.VERTICAL)
        updateSizer = wx.BoxSizer(wx.HORIZONTAL)
        btnSizer = wx.BoxSizer(wx.HORIZONTAL)
        prefSizer = wx.FlexGridSizer(cols=2, hgap=5, vgap=5)
        prefSizer.AddGrowableCol(1)
        prefSizer.Add(serverLbl, 0, wx.ALIGN_LEFT | wx.ALIGN_CENTER_VERTICAL)
        prefSizer.Add(self.serverTxt, 0, wx.EXPAND)
        prefSizer.Add(usernameLbl, 0, wx.ALIGN_LEFT | wx.ALIGN_CENTER_VERTICAL)
        prefSizer.Add(self.usernameTxt, 0, wx.EXPAND)
        prefSizer.Add(passwordLbl, 0, wx.ALIGN_LEFT | wx.ALIGN_CENTER_VERTICAL)
        prefSizer.Add(self.passwordTxt, 0, wx.EXPAND)
        prefSizer.Add(updateLbl, 0, wx.ALIGN_LEFT | wx.ALIGN_CENTER_VERTICAL)
        updateSizer.Add(self.updateTxt, 0, wx.RIGHT, 5)
        updateSizer.Add(minutesLbl, 0, wx.ALIGN_LEFT | wx.ALIGN_CENTER_VERTICAL)
        prefSizer.Add(updateSizer)
        prefSizer.Add(agencyLbl, 0, wx.ALIGN_LEFT | wx.ALIGN_CENTER_VERTICAL)
        prefSizer.Add(self.agencyCbo, 0, wx.EXPAND)
        prefSizer.Add((20,20))
        prefSizer.Add(self.filterTxt, 0, wx.EXPAND)
        mainSizer.Add(prefSizer, 0, wx.EXPAND|wx.ALL, 5)
        btnSizer.Add(saveBtn, 0, wx.ALL, 5)
        btnSizer.Add(cancelBtn, 0, wx.ALL, 5)
        mainSizer.Add(btnSizer, 0, wx.ALL | wx.ALIGN_RIGHT, 10)
        self.SetSizer(mainSizer)

        # 添加一个面板，使其在所有平台上显示正常
        panel = wx.Panel(self, wx.ID_ANY)
        btn = wx.TextCtrl(panel, value="")
        btn.Bind(wx.EVT_CHAR, self.onCharEvent)
    def onCharEvent(self, event):
        keycode = event.GetKeyCode()
        controlDown = event.CmdDown()
        altDown = event.AltDown()
        shiftDown = event.ShiftDown()
        print(keycode)
        if keycode == wx.WXK_SPACE:
            print("你按下了空格键！")
        elif controlDown and altDown:
            print(keycode)
        event.Skip()
if __name__ == "__main__":
    app = wx.App(True)
    frame = MyForm()
    frame.Show()
    app.MainLoop()
```

我认为主要的不同之处在于，你需要检查重音符号或国际字符。因此，你需要编写复杂的条件判断，来检查某些键是否被按下以及按下的顺序。wxPython 的创建者 Robin Dunn 曾说过，`wxSTC` 会同时检查按键事件和字符事件。如果你计划支持美国以外的用户，你可能需要了解这一切是如何运作的。

Robin Dunn 进一步解释说：“如果你想获取按键事件以处理应用程序内的‘命令’，那么在 `EVT_KEY_DOWN` 处理器中使用原始值是合适的。然而，如果目的是处理‘文本’的输入，那么应用程序应该使用 `EVT_CHAR` 事件处理器中的‘加工后’值，以便正确处理非美式键盘和输入法编辑器。（注意：按键按下和释放事件被认为是‘原始’的，而字符事件已经为你‘加工’过了。）” 正如 Robin Dunn 向我解释的那样，“在非美式键盘上，将按键事件‘加工’成字符事件的部分工作，就是将物理按键映射到国家键盘布局，以生成带有重音、变音符号等的字符。”

当你实际使用这个演示程序时，你会看到它会在你按下按键时打印出键码。如果你想查看特殊的组合键码，可以尝试按下 `CTRL` 或 `SHIFT` 键再加上另一个键。你应该也能在这里捕获到 `ALT` 键，但我注意到这在我的 Windows 7 机器或 Macbook 上不起作用。

至此，你应该能够编写自己的桌面应用程序来捕获按键和字符事件了。你可能还想用 Google 搜索一下 wxPython 的 `AcceleratorTable`。这个类允许开发者捕获用户在运行程序时按下的组合键。有空的时候去了解一下吧。

## 配方 8-5. 了解焦点事件

### 问题

我见过的实际使用过的焦点事件其实只有两个：`wx.EVT_SET_FOCUS` 和 `wx.EVT_KILL_FOCUS`。当一个控件获得焦点时，例如当你点击一个空白面板或将光标放入一个 `TextCtrl` 控件中时，会触发 `EVT_SET_FOCUS` 事件。当你使用 Tab 键切换或点击一个已获得焦点的控件时，则会触发 `EVT_KILL_FOCUS` 事件。

在 wxPython 邮件列表中，我见过的一个少数“陷阱”是：`wx.Panel` 只有在没有可以接受焦点的子控件时，才会接受焦点。解释这一点的最佳方式是通过一系列示例。

![A459092_1_En_8_Fig5_HTML.jpg](img/A459092_1_En_8_Fig5_HTML.jpg)

图 8-5

让面板获得焦点

### 解决方案

让我们尝试编写一些代码，试图在 `wx.Panel` 对象上捕获焦点事件。

```python
import wx
class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title="焦点教程 1")
        panel = wx.Panel(self)
        panel.Bind(wx.EVT_SET_FOCUS, self.onFocus)
    def onFocus(self, event):
        print("面板收到焦点！")

# 运行程序
if __name__ == "__main__":
    app = wx.App(False)
    frame = MyForm().Show()
    app.MainLoop()
```

### 工作原理

这段代码将显示一个空白的、上面没有任何内容的面板。如果你在 Windows 或 Mac 上运行它，你会注意到标准输出立即打印出“面板收到焦点！”。如果你碰巧点击了面板，在 Linux 上也会看到同样的消息。现在，如果我们添加一个 `TextCtrl` 或 `Button`，它们将获得焦点，而 `OnFocus` 事件处理器将不会被触发。尝试运行下面的代码来观察实际效果：

![A459092_1_En_8_Fig6_HTML.jpg](img/A459092_1_En_8_Fig6_HTML.jpg)

图 8-6

让文本控件获得焦点

```python
import wx
class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title="焦点教程 1a")
        panel = wx.Panel(self)
        panel.Bind(wx.EVT_SET_FOCUS, self.onFocus)
        txt = wx.TextCtrl(panel, wx.ID_ANY, "")
    def onFocus(self, event):
        print("面板收到焦点！")
if __name__ == "__main__":
    app = wx.App(False)
    frame = MyForm().Show()
    app.MainLoop()
```

只是为了好玩，尝试在那里放一个 `StaticText` 控件而不是 `TextCtrl`。你认为哪个控件会获得焦点？根据你运行以下代码的平台不同，你最终可能会发现没有任何控件处于焦点状态。我在 Linux 上就遇到了这种情况。在 Windows 7 上，面板获得了焦点。在我以前使用 Windows XP 的时候，获得焦点的是框架。无论如何，让我们来看看代码。

![A459092_1_En_8_Fig7_HTML.jpg](img/A459092_1_En_8_Fig7_HTML.jpg)

图 8-7

让文本控件获得焦点

```python
import wx
class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title="焦点查找器")
        panel = wx.Panel(self, wx.ID_ANY)
        panel.Bind(wx.EVT_SET_FOCUS, self.onFocus)
        txt = wx.StaticText(
            panel, label="此标签无法接收焦点")
        self.timer = wx.Timer(self)
        self.Bind(wx.EVT_TIMER, self.onTimer)
        self.timer.Start(1000)
    def onFocus(self, event):
        print("面板收到焦点！")
    def onTimer(self, evt):
        print('获得焦点的窗口:', wx.Window.FindFocus())
if __name__ == "__main__":
    app = wx.App(False)
    frame = MyForm().Show()
    app.MainLoop()
```

这里的主要收获是，`wx.Window.FindFocus()` 是一个非常实用的函数，在试图弄清楚为什么焦点不在你期望的位置时非常有帮助。当然，有些人更想知道鼠标何时进入框架，这些信息可以通过 `EVT_ENTER_WINDOW` 获得（我在这里就不介绍了）。

## 失去焦点

现在让我们快速看一下 `wx.EVT_KILL_FOCUS`。我创建了一个只有两个控件的简单示例。猜猜看，如果你在它们之间使用 Tab 键切换会发生什么？

![A459092_1_En_8_Fig8_HTML.jpg](img/A459092_1_En_8_Fig8_HTML.jpg)

图 8-8 失去焦点

```python
import wx

class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title="失去焦点")

        # 添加面板，使其在所有平台上显示正常
        panel = wx.Panel(self, wx.ID_ANY)
        txt = wx.TextCtrl(panel, value="")
        txt.Bind(wx.EVT_SET_FOCUS, self.onFocus)
        txt.Bind(wx.EVT_KILL_FOCUS, self.onKillFocus)
        btn = wx.Button(panel, wx.ID_ANY, "Test")
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(txt, 0, wx.ALL, 5)
        sizer.Add(btn, 0, wx.ALL, 5)
        panel.SetSizer(sizer)

    def onFocus(self, event):
        print("widget received focus!")

    def onKillFocus(self, event):
        print("widget lost focus!")

if __name__ == "__main__":
    app = wx.App(False)
    frame = MyForm().Show()
    app.MainLoop()
```

你可能已经猜到，当你在它们之间切换焦点时，`TextCtrl` 要么触发失去焦点事件，要么触发获得焦点事件。如何知道是哪个控件触发了这些事件？看看我的 `Bind` 方法。只有文本控件绑定了焦点事件。作为练习，尝试将按钮也绑定到这些处理程序，并打印出是哪个控件触发了什么事件。

我要提到的最后一个焦点事件是 `wx.EVT_CHILD_FOCUS`，我从未使用过它。此事件用于确定子控件何时获得焦点，并找出是哪个子控件。据 Robin Dunn 所说，`wx.lib.scrolledpanel` 使用了此事件。我的一位读者告诉我一个关于 `wx.EVT_CHILD_FOCUS` 的实用场景：“你可以在框架上使用它，以便在点击任何其他子控件时简单地清除状态栏。这样，当你点击不同的子控件时，状态栏中就不会残留旧的‘错误’消息或类似文本。”

至此，你应该对 wxPython 中的焦点机制有了足够的了解，可以自己使用它了。你学习了如何在各种情况下获取焦点。我们还创建了一个能够判断自身何时获得焦点、何时失去焦点的应用程序。最后，我们学习了失去焦点，这在某些情况下也非常有用。