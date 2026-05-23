# 20. 附加食谱

## 食谱 20-1. 从任何地方捕获异常

### 问题

如果你经常使用 `wxPython`，你很快就会意识到有些异常很难捕获。之所以如此困难，是因为 `wxPython` 是一个名为 `wxWidgets` 的 `C++` 包的封装。因此，你的应用程序中混合了 `C++` 和 `Python` 代码。这意味着事件会从 `C++` 冒泡到 `Python`，然后再返回。异常发生的位置（`C++` 端还是 `Python` 端）决定了我们是否能够捕获它。

### 解决方案

一种在许多情况下都有效的解决方案是使用 `Python` 的 `sys.excepthook`。在本节中，我们将花一些时间深入分析一些代码，展示如何使用这个功能。

```python
import sys
import traceback
import wx
import wx.lib.agw.genericmessagedialog as GMD

class Panel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
        btn = wx.Button(self, label="引发异常")
        btn.Bind(wx.EVT_BUTTON, self.onExcept)

    def onExcept(self, event):
        """
        引发一个错误
        """
        1/0

class Frame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="异常")
        sys.excepthook = MyExceptionHook
        panel = Panel(self)
        self.Show()

class ExceptionDialog(GMD.GenericMessageDialog):
    """
    用于显示异常的对话框
    """
    def __init__(self, msg):
        """构造函数"""
        GMD.GenericMessageDialog.__init__(self, None, msg, "异常！",
                                          wx.OK|wx.ICON_ERROR)

def MyExceptionHook(etype, value, trace):
    """
    所有未处理异常的处理程序。
    :param `etype`: 异常类型（`SyntaxError`、`ZeroDivisionError` 等）；
    :type `etype`: `Exception`
    :param string `value`: 异常错误消息；
    :param string `trace`: 回溯头部（如果有的话，否则打印标准的 `Python` 头部：``Traceback (most recent call last)``）。
    """
    frame = wx.GetApp().GetTopWindow()
    tmp = traceback.format_exception(etype, value, trace)
    exception = "".join(tmp)
    dlg = ExceptionDialog(exception)
    dlg.ShowModal()
    dlg.Destroy()

if __name__ == "__main__":
    app = wx.App(False)
    frame = Frame()
    app.MainLoop()
```

### 工作原理

在这个例子中，我们将创建一个带按钮的面板，该按钮会故意引发一个异常。我们通过将 `sys.excepthook` 重定向到我们的 `MyExceptionHook` 函数来捕获异常。

这个函数将使用 `Python` 的 `traceback` 模块将异常格式化为人类可读的形式，然后显示一个包含异常信息的对话框。

## 创建异常捕获装饰器

`wxPython` 的创建者 `Robin Dunn` 认为，如果有人能想出一个可以用来捕获异常的装饰器，并将其作为示例添加到 `wxPython` 的 `wiki` 页面，那将是一件好事。我最初对装饰器的想法如下：

```python
import logging
import wx

class ExceptionLogging(object):
    def __init__(self, fn):
        self.fn = fn

        # 创建日志记录实例
        self.log = logging.getLogger("wxErrors")
        self.log.setLevel(logging.INFO)

        # 创建日志文件处理器/格式化器
        log_fh = logging.FileHandler("error.log")
        formatter = logging.Formatter("%(asctime)s - %(name)s - %(message)s")
        log_fh.setFormatter(formatter)
        self.log.addHandler(log_fh)

    def __call__(self, evt):
        try:
            self.fn(self, evt)
        except Exception, e:
            self.log.exception("Exception")

class Panel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
        btn = wx.Button(self, label="触发异常")
        btn.Bind(wx.EVT_BUTTON, self.onExcept)

    @ExceptionLogging
    def onExcept(self, event):
        """
        引发一个错误
        """
        1/0

class Frame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="异常处理")
        panel = Panel(self)
        self.Show()

if __name__ == "__main__":
    app = wx.App(False)
    frame = Frame()
    app.MainLoop()
```

在这段代码中，我们创建了一个用于生成日志实例的类。然后我们重写了 `__call__` 方法，将方法调用包裹在异常处理器中，以便捕获异常。本质上，我们在这里创建的是一个`类装饰器`。接下来，我们用异常日志记录类来装饰事件处理器。但这并非 `Dunn` 先生所期望的效果，因为装饰器需要能够同时包装其他函数。因此我稍作修改，提出了以下微调方案：

```python
import logging
import wx

class ExceptionLogging(object):
    def __init__(self, fn, *args, **kwargs):
        self.fn = fn

        # 创建日志实例
        self.log = logging.getLogger("wxErrors")
        self.log.setLevel(logging.INFO)

        # 创建日志文件处理器/格式化器
        log_fh = logging.FileHandler("error.log")
        formatter = logging.Formatter("%(asctime)s - %(name)s - %(message)s")
        log_fh.setFormatter(formatter)
        self.log.addHandler(log_fh)

    def __call__(self, *args, **kwargs):
        try:
            self.fn(self, *args, **kwargs)
        except Exception as e:
            self.log.exception("Exception")

class Panel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
        btn = wx.Button(self, label="触发异常")
        btn.Bind(wx.EVT_BUTTON, self.onExcept)

    @ExceptionLogging
    def onExcept(self, event):
        """
        引发一个错误
        """
        1/0

class Frame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="异常处理")
        panel = Panel(self)
        self.Show()

if __name__ == "__main__":
    app = wx.App(False)
    frame = Frame()
    app.MainLoop()
```

这次 `__call__` 方法可以接受任意数量的参数或关键字参数，这使其具备了更高的灵活性。但这仍然不是 `Robin Dunn` 想要的效果，于是他编写了以下示例：

```python
from __future__ import print_function
import logging
import wx

print(wx.version())

def exceptionLogger(func, loggerName=''):
    """
    一个简单的装饰器，用于捕获并记录可能发生的任何异常到根日志记录器。
    """
    assert callable(func)
    mylogger = logging.getLogger(loggerName)

    # 包装一个围绕可调用对象的新函数
    def logger_func(*args, **kw):
        try:
            if not kw:
                return func(*args)
            return func(*args, **kw)
        except Exception:
            mylogger.exception('Exception in %s:', func.__name__)

    logger_func.__name__ = func.__name__
    logger_func.__doc__ = func.__doc__
    if hasattr(func, '__dict__'):
        logger_func.__dict__.update(func.__dict__)
    return logger_func

def exceptionLog2Logger(loggerName):
    """
    一个装饰器，用于捕获并记录可能发生的任何异常到指定的日志记录器。
    """
    import functools
    return functools.partial(exceptionLogger, loggerName=loggerName)

class Panel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
        btn = wx.Button(self, label="触发异常")
        btn.Bind(wx.EVT_BUTTON, self.onExcept)

    @exceptionLog2Logger('testLogger')
    def onExcept(self, event):
        """
        引发一个错误
        """
        print(self, event)
        print(isinstance(self, wx.Panel))

        # 触发一个异常
        1/0

class Frame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="异常处理")
        panel = Panel(self)
        self.Show()

if __name__ == "__main__":

    # 设置默认日志记录器
    log = logging.getLogger('testLogger')
    log.setLevel(logging.INFO)

    # 创建日志文件处理器/格式化器
    log_fh = logging.FileHandler("error.log")
    formatter = logging.Formatter("%(asctime)s - %(name)s - %(message)s")
    log_fh.setFormatter(formatter)
    log.addHandler(log_fh)

    app = wx.App(False)
    frame = Frame()
    app.MainLoop()
```

他的代码展示了几个不同的装饰器示例。这个示例演示了更传统的装饰器构建方法，不过其中包含了一些元编程。第一个示例检查传入的参数是否确实是可调用的。然后它创建一个日志记录器，并用异常处理器包装该可调用对象。在返回包装后的函数之前，会对该函数进行修改，使其与传入的原始函数具有相同的名称和文档字符串。我认为你可以省略这一步，改用 `functools.wraps`，但在教程中显式地写出来可能更好。

注意

如果你在 `Python 3` 中运行最后一个代码示例，可以移除 `from __future__ import`，因为它已不再需要。不过即使忘记移除，也不会造成任何影响。

现在你已经了解了如何以几种不同的方式捕获异常。希望这对你自己的应用程序设计有所帮助。祝编程愉快！

## 食谱 20-2. `wxPython` 的上下文管理器

### 问题

`wxPython` 工具包在几年前就为其代码库添加了上下文管理器，但出于某种原因，你很少看到它们的使用示例。在本章中，我们将探讨 `wxPython` 中上下文管理器的三个示例。首先，我们将自己构建一个上下文管理器，然后介绍 `wxPython` 中几个内置上下文管理器的示例。

### 解决方案

![A459092_1_En_20_Fig1_HTML.jpg](img/A459092_1_En_20_Fig1_HTML.jpg)

图 20-1

在 `wxPython` 中创建自定义上下文管理器

在 `wxPython` 中创建自己的上下文管理器相当简单。我们将使用 `wx.FileDialog` 作为上下文管理器的示例。

```python
import os
import wx

class ContextFileDialog(wx.FileDialog):
    """"""
    def __enter__(self):
        """"""
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.Destroy()
```

## 工作原理

在这个示例中，我们继承了 `wx.FileDialog`，所做的只是重写 `__enter__()` 和 `__exit__()` 方法。当我们使用 Python 的 `with` 语句调用它时，这将使我们的 `FileDialog` 实例变成一个上下文管理器。现在让我们添加一些代码来使用我们全新版本的文件对话框。

```python
class MyPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
        btn = wx.Button(self, label='打开文件')
        btn.Bind(wx.EVT_BUTTON, self.onOpenFile)

    def onOpenFile(self, event):
        """"""
        style = 0
        try:
            # wxPython 3+ 语法
            style = wx.FD_OPEN | wx.FD_MULTIPLE | wx.FD_CHANGE_DIR
        except AttributeError:
            # wxPython <= 2.8
            style = wx.OPEN | wx.MULTIPLE | wx.CHANGE_DIR

        wildcard = "Python 源代码 (*.py)|*.py|" \
                   "所有文件 (*.*)|*.*"

        kwargs = {'message':"选择一个文件",
                  'defaultDir':os.path.dirname(os.path.abspath( __file__ )),
                  'defaultFile':"",
                  'wildcard':wildcard,
                  'style':style
                  }

        with ContextFileDialog(self, **kwargs) as dlg:
            if dlg.ShowModal() == wx.ID_OK:
                paths = dlg.GetPaths()
                print("您选择了以下文件：")
                for path in paths:
                    print(path)

class MyFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title='wxPython 上下文')
        panel = MyPanel(self)
        self.Show()

if __name__ == '__main__':
    app = wx.App(False)
    frame = MyFrame()
    app.MainLoop()
```

来看看 `MyPanel` 中的代码。在这里，我们可以看到在 `MyPanel` 类中的 `onOpenFile` 事件处理器里使用了 Python 的 `with` 语句。现在让我们继续，看看 wxPython 的一些内置示例！

![A459092_1_En_20_Fig2_HTML.jpg](img/A459092_1_En_20_Fig2_HTML.jpg)

图 20-2 使用 wxPython 的内置上下文管理器

wxPython 包支持在继承自 `wx.Dialog` 的任何类以及以下控件中使用上下文管理器：

*   `wx.BusyInfo`
*   `wx.BusyCursor`
*   `wx.WindowDisabler`
*   `wx.LogNull`
*   `wx.DCTextColourChanger`
*   `wx.DCPenChanger`
*   `wx.DCBrushChanger`
*   `wx.DCClipper`
*   `wx.Freeze` / `wx.Thaw`

可能还有更多控件，但这个列表展示了具备此能力的大部分控件。让我们来看几个示例。

```python
import time
import wx

class MyPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
        self.frame = parent
        main_sizer = wx.BoxSizer(wx.VERTICAL)

        dlg_btn = wx.Button(self, label='打开颜色对话框')
        dlg_btn.Bind(wx.EVT_BUTTON, self.onOpenColorDialog)
        main_sizer.Add(dlg_btn, 0, wx.ALL|wx.CENTER)

        busy_btn = wx.Button(self, label='打开忙碌信息')
        busy_btn.Bind(wx.EVT_BUTTON, self.onOpenBusyInfo)
        main_sizer.Add(busy_btn,0, wx.ALL|wx.CENTER)

        self.SetSizer(main_sizer)

    def onOpenColorDialog(self, event):
        """
        创建并打开 wx.ColourDialog
        """
        with wx.ColourDialog(self) as dlg:
            if dlg.ShowModal() == wx.ID_OK:
                data = dlg.GetColourData()
                color = str(data.GetColour().Get())
                print('您选择了：%s\n' % color)

    def onOpenBusyInfo(self, event):
        """
        创建并打开一个 BusyInfo 实例
        """
        msg = '此应用当前正忙！'
        self.frame.Hide()
        with wx.BusyInfo(msg) as busy:
            time.sleep(5)
        self.frame.Show()

class MyFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title='上下文管理器')
        panel = MyPanel(self)
        self.Show()

if __name__ == '__main__':
    app = wx.App(False)
    frame = MyFrame()
    app.MainLoop()
```

在上述代码中，我们有两个 wxPython 上下文管理器的示例。第一个在 `onOpenColorDialog` 事件处理器中。这里我们创建了一个 `wx.ColourDialog` 实例，然后如果用户按下“确定”按钮，就获取所选颜色。第二个示例稍微复杂一点，它在显示 `BusyInfo` 实例之前隐藏了框架。坦率地说，我认为这个示例可以通过将框架的隐藏和显示操作放入上下文管理器本身来改进，但我将把它留给读者作为练习。

wxPython 的上下文管理器非常方便，而且用起来很有趣。我希望您很快就能在自己的代码中使用它们。请务必尝试 wxPython 中的其他上下文管理器，看看它们是否适合您的代码库，或者仅仅是为了让您的代码更简洁。

## 食谱 20-3：将 wx.DateTime 转换为 Python datetime

### 问题

wxPython GUI（图形用户界面）工具包包含自己的日期/时间功能。大多数情况下，您可以直接使用 Python 的 `datetime` 和 `time` 模块，这完全没问题。但偶尔您会发现需要将 wxPython 的 `wx.DateTime` 对象转换为 Python 的 `datetime` 对象。当您使用 `wx.DatePickerCtrl` 控件时，可能会遇到这种情况。

### 解决方案

幸运的是，wxPython 的 `calendar` 模块提供了一些辅助函数，可以帮助您在 wxPython 和 Python 之间来回转换 `datetime` 对象。让我们来看一下。

```python
def _pydate2wxdate(date):
    import datetime
    assert isinstance(date, (datetime.datetime, datetime.date))
    tt = date.timetuple()
    dmy = (tt[2], tt[1]-1, tt[0])
    return wx.DateTimeFromDMY(*dmy)

def _wxdate2pydate(date):
    import datetime
    assert isinstance(date, wx.DateTime)
    if date.IsValid():
        ymd = map(int, date.FormatISODate().split('-'))
        return datetime.date(*ymd)
    else:
        return None
```

### 工作原理

您可以在自己的代码中使用这些便捷函数来帮助进行转换。我可能会将它们放入一个控制器或工具脚本中。我还会稍微重写一下，这样就不用在函数内部导入 Python 的 `datetime` 模块了。示例如下：

```python
import datetime
import wx

def pydate2wxdate(date):
    assert isinstance(date, (datetime.datetime, datetime.date))
    tt = date.timetuple()
    dmy = (tt[2], tt[1]-1, tt[0])
    return wx.DateTimeFromDMY(*dmy)

def wxdate2pydate(date):
    assert isinstance(date, wx.DateTime)
    if date.IsValid():
        ymd = map(int, date.FormatISODate().split('-'))
        return datetime.date(*ymd)
    else:
        return None
```

这使得从 Python `datetime` 格式转换为 wxWidgets `datetime` 格式变得极其简单。

正如我在开头提到的，大多数情况下，在使用 wxPython 工具包时，您甚至不需要担心日期或时间的转换。但如果您碰巧使用了 wxPython 的某个日期或时间相关控件，那么了解如何处理这种情况就非常有帮助了。顺便提一下，我还应该指出，数据库有时也有自己的 `datetime` 格式，这可能会给整个过程增加额外的复杂性，您需要对此有所了解。

## 食谱 20-4：创建 URL 缩短器

### 问题

早在 2009 年，我曾是 Ars Technica 的常客读者。他们偶尔会发表关于 Python 的文章，我碰巧看到一篇关于使用 PyGTK 缩短 URL 的文章。当时在 Windows 上安装 PyGTK 有点麻烦，而且那时 Windows 是我的主要编程环境，所以我决定改用 wxPython。因此，在本章中，我们将先看一个非常简单的应用程序，用于缩短 URL，然后创建一个稍微复杂一点的。

### 解决方案

![A459092_1_En_20_Fig3_HTML.jpg](img/A459092_1_En_20_Fig3_HTML.jpg)

图 20-3 基于 Ars Technica 示例的 URL 缩短器

这个简单的缩短器大致基于 Ars 作者所写的那个。代码非常简短而精妙。让我们看一下 Python 2 版本的代码。

```python
# Python 2 版本
import re
import urllib
import urllib2
import wx

class ArsShortener(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, wx.ID_ANY,
                          'wxArsShortener', size=(300,70))

        # 添加面板以确保在所有平台上显示正确
        panel = wx.Panel(self, wx.ID_ANY)
        self.txt = wx.TextCtrl(panel, wx.ID_ANY, "", size=(300, -1))
        self.txt.Bind(wx.EVT_TEXT, self.onTextChange)
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(self.txt, 0, wx.EXPAND, 5)
        panel.SetSizer(sizer)

    def onTextChange(self, event):
        """"""
        text = self.txt.GetValue()
        textLength = len(text)
        if re.match("^https?://[^ ]+", text) and textLength > 20:
            apiURL = "http://is.gd/api.php?" + urllib.urlencode(dict(longURL=text))
            shortened_URL = urllib2.urlopen(apiURL).read()
            self.txt.SetValue(shortened_URL)

if __name__ == '__main__':
    app = wx.App(False)
    frame = ArsShortener()
    frame.Show()
    app.MainLoop()
```

这是一段相当简短的代码。你只需要一个框架、一个面板和一个 `TextCtrl`。`BoxSizer` 并非必需，但有了它可以让 `TextCtrl` 拉伸至框架的整个宽度，因此是个不错的补充。重点应放在我们的事件处理程序 `onTextChange` 上。在这里，我们获取粘贴到 `TextCtrl` 中的文本，然后使用正则表达式判断它是否为有效的 URL。我们还会检查文本长度是否大于 20。如果这两项检查都通过，我们就使用 [`https://is.gd/`](https://is.gd/) 网站来缩短该 URL。

> 注意
> 此示例仅适用于开箱即用的 Windows 系统。否则你可能会收到 SSL 错误。如果遇到这种情况，你可能需要升级和/或配置你的 openSSL 包。你可能还需要检查 Python 与 openSSL 的绑定。

在 Python 3 中，`urllib` 库被合并为一个，因此之前的代码需要相应地进行修改。以下是更新后的代码。

```python
# Python 3
import re
import urllib.parse
import urllib.request
import wx

class ArsShortener(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, wx.ID_ANY,
                          'wxArsShortener', size=(300,70))

        # 添加面板以确保在所有平台上显示正确
        panel = wx.Panel(self, wx.ID_ANY)
        self.txt = wx.TextCtrl(panel, wx.ID_ANY, "", size=(300, -1))
        self.txt.Bind(wx.EVT_TEXT, self.onTextChange)
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(self.txt, 0, wx.EXPAND, 5)
        panel.SetSizer(sizer)

    def onTextChange(self, event):
        """"""
        text = self.txt.GetValue()
        textLength = len(text)
        if re.match("^https?://[^ ]+", text) and textLength > 20:
            apiURL = "http://is.gd/api.php?" + urllib.parse.urlencode(dict(longURL=text))
            shortened_URL = urllib.request.urlopen(apiURL).read()
            self.txt.SetValue(shortened_URL)

if __name__ == '__main__':
    app = wx.App(False)
    frame = ArsShortener()
    frame.Show()
    app.MainLoop()
```

这与之前的版本几乎相同。只需注意我们现在需要如何导入 `urllib`，以及我们必须在代码中更改其所有用法以匹配。

## 使用其他短链接服务缩短 URL

![A459092_1_En_20_Fig4_HTML.jpg](img/A459092_1_En_20_Fig4_HTML.jpg)
图 20-4：一个自定义的 URL 缩短应用程序

市面上还有许多其他的 URL 缩短服务。例如，你可能更喜欢 Bit.ly 或 tinyURL。对于几乎所有流行的服务，都有相应的 Python 封装库。在我们的下一个示例中，我们将使用 `tinyurl` 包和 `bitly` 包。你可以使用 `pip` 安装这两个包。

```bash
pip install tinyurl bitly
```

请注意，对于 Bit.ly，你需要获取一个 API（应用程序编程接口）密钥才能使其正常工作。还有一个我想提到的包叫做 `pyshorteners`。它实际上在一个包中支持了许多此类协议。因此，它绝对值得一看。

现在让我们继续看一些代码！请注意，此代码使用的是 Python 2 的 `urllib`，因此如果你恰好安装了 Python 3，则需要像我们在本技巧的前一部分中所做的那样更新此示例。

```python
# Python 2
import re
import urllib
import urllib2
import wx

bitlyFlag = True
tinyURLFlag = True

try:
    import bitly
except ImportError:
    bitlyFlag = False

try:
    import tinyurl
except ImportError:
    tinyURLFlag = False

class MainPanel(wx.Panel):
    """
    """
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent=parent, id=wx.ID_ANY)
        self.frame = parent

        # 创建控件
        self.createLayout()

    def createLayout(self):
        """
        创建控件并布局
        """
        choices = ["is.gd"]
        if bitlyFlag:
            choices.append("bit.ly")
        if tinyURLFlag:
            choices.append("tinyURL")
        choices.sort()

        # 创建控件
        self.URLCbo = wx.ComboBox(self, wx.ID_ANY, "is.gd",
                                  choices=choices,
                                  size=wx.DefaultSize,
                                  style=wx.CB_DROPDOWN)
        self.inputURLTxt = wx.TextCtrl(self, value="在此粘贴长 URL")
        self.inputURLTxt.Bind(wx.EVT_SET_FOCUS, self.onFocus)
        self.outputURLTxt = wx.TextCtrl(self, style=wx.TE_READONLY)
        shortenBtn = wx.Button(self, label="缩短 URL")
        shortenBtn.Bind(wx.EVT_BUTTON, self.onShorten)
        copyBtn = wx.Button(self, label="复制到剪贴板")
        copyBtn.Bind(wx.EVT_BUTTON, self.onCopy)

        # 创建尺寸器
        mainSizer = wx.BoxSizer(wx.VERTICAL)
        btnSizer = wx.BoxSizer(wx.HORIZONTAL)

        # 布局控件
        mainSizer.Add(self.URLCbo, 0, wx.ALL, 5)
        mainSizer.Add(self.inputURLTxt, 0,
                      wx.ALL|wx.EXPAND, 5)
        mainSizer.Add(self.outputURLTxt, 0,
                      wx.ALL|wx.EXPAND, 5)
        btnSizer.Add(shortenBtn, 0, wx.ALL|wx.CENTER, 5)
        btnSizer.Add(copyBtn, 0, wx.ALL|wx.CENTER, 5)
        mainSizer.Add(btnSizer, 0, wx.ALL|wx.CENTER, 5)
        self.SetSizer(mainSizer)

    def onCopy(self, event):
        """
        将数据复制到剪贴板，如果剪贴板无法访问则显示错误对话框。
        """
        text = self.outputURLTxt.GetValue()
        self.do = wx.TextDataObject()
        self.do.SetText(text)
        if wx.TheClipboard.Open():
            wx.TheClipboard.SetData(self.do)
            wx.TheClipboard.Close()
            status = "已将 %s 复制到剪贴板" % text
            self.frame.statusbar.SetStatusText(status)
        else:
            wx.MessageBox("无法打开剪贴板", "错误")

    def onFocus(self, event):
        """
        当控件获得焦点时，清空其内容
        """
        self.inputURLTxt.SetValue("")

    def onShorten(self, event):
        """
        使用指定的服务缩短 URL。
        然后将文本控件设置为新的 URL。
        """
        text = self.inputURLTxt.GetValue()
        textLength = len(text)
        if re.match("^https?://[^ ]+", text) and textLength > 20:
            pass
        else:
            wx.MessageBox("URL 已经够短了！", "错误")
            return

        URL = self.URLCbo.GetValue()
        if URL == "is.gd":
            self.shortenWithIsGd(text)
        elif URL == "bit.ly":
            self.shortenWithBitly(text)
        elif URL == "tinyurl":
            self.shortenWithTinyURL(text)

    def shortenWithBitly(self, text):
        """
        使用 bit.ly 缩短文本控件中的 URL
        需要 bit.ly 账户和 API 密钥
        """
        bitly.API_LOGIN = "username"
        bitly.API_KEY = "api_key"
        URL = bitly.shorten(text)
        self.outputURLTxt.SetValue(URL)

    def shortenWithIsGd(self, text):
        """
        使用 URLlib 和 URLlib2 通过 is.gd 缩短 URL
        """
        apiURL = "http://is.gd/api.php?" + urllib.urlencode(dict(longURL=text))
        shortURL = urllib2.urlopen(apiURL).read()
        self.outputURLTxt.SetValue(shortURL)

    def shortenWithTinyURL(self, text):
        """
        使用 tinyURL 缩短 URL
        """
        print("in tinyurl")
        URL = tinyurl.create_one(text)
        self.outputURLTxt.SetValue(URL)

class URLFrame(wx.Frame):
    """
    wx.Frame 类
    """
    def __init__(self):
        """构造函数"""
        title = "URL 缩短器"
        wx.Frame.__init__(self, None, wx.ID_ANY,
                          title=title, size=(650, 220))
        panel = MainPanel(self)
        self.statusbar = self.CreateStatusBar()
        self.SetMinSize((650, 220))

if __name__ == "__main__":
    app = wx.App(False)
    frame = URLFrame()
    frame.Show()
    app.MainLoop()
```

这段代码比我简单的示例要长得多，但它内置了更多的逻辑。首先，我实现了一些异常处理，以防程序员没有安装某个缩短模块。如果没有安装，则会设置一个标志，阻止添加这些选项。你将在 `MainPanel` 类的 `createLayout` 方法中看到这一点。正是在那里，我们将选项添加到组合框将要使用的选择列表中。根据你安装的内容，下拉列表中会显示一到三个选项。

下一个有趣的地方是输入 URL 文本控件绑定到一个焦点事件。我们利用这个事件，在将 URL 粘贴到控件中时清空它。同时请注意，输出文本控件被设置为只读模式。这可以防止用户弄乱新的 URL。最后，我们来到了最后两个控件：**缩短 URL** 和**复制到剪贴板**按钮。

让我们快速看一下 `onCopy` 方法中的操作，因为接下来就是它。

```python
def onCopy(self, event):
    """
    将数据复制到剪贴板，如果剪贴板无法访问则显示错误对话框。
    """
    text = self.outputURLTxt.GetValue()
    self.do = wx.TextDataObject()
    self.do.SetText(text)
    if wx.TheClipboard.Open():
        wx.TheClipboard.SetData(self.do)
        wx.TheClipboard.Close()
        status = "已将 %s 复制到剪贴板" % text
        self.frame.statusbar.SetStatusText(status)
    else:
        wx.MessageBox("无法打开剪贴板", "错误")
```

如你所见，它从输入文本控件中获取当前文本，并据此创建一个 `TextDataObject`。然后我们尝试打开剪贴板，如果成功，就使用剪贴板的 `SetData` 方法将 `TextDataObject` 放入其中。最后，我们通过更改框架的状态栏文本来提醒用户我们做了什么。

在 `onShorten` 方法中，我复用了 Ars 程序中的正则表达式来检查用户是否粘贴了有效的 URL，同时我们还检查长度，以确定 URL 是否真的需要缩短。我们从组合框中获取缩短器 URL 类型，然后使用条件语句将需要缩短的 URL 传递给相应的缩短方法。`shortenWithIsGd` 方法与第一个示例基本相同，所以我们跳过它。`shortenWithBitly` 方法表明，在缩短 URL 之前，我们需要设置 `LOGIN` 和 `API_KEY` 属性。完成之后，我们只需调用 `bitly` 的 `shorten()` 方法。在 `shortenWithTinyURL` 方法中，它甚至更简单：你只需要调用 `tinyURL` 的 `create_one()` 方法。

现在你已经了解了使用多种方法缩短长 URL 的基础知识。欢迎添加你自己的功能，或尝试其他缩短 API，以改进应用程序供自己使用。编码愉快！

## A

- `AboutBox` 控件在 wxPython Phoenix 中使用 `HtmlWindow` 的缺点、问题、解决方案及工作方式
- `wx.AboutDlgInfo`
- `AddPage` 方法
- 应用程序编程接口 (`API`)

## B

- 背景图像添加
- `ColourDB.py` 演示 `StaticBitmap` 控件在 wxPython 面板上的问题、解决方案及工作方式
- `BytesIO` 类

## C

- `__call__` 方法
- `CheckForUpdate` 函数
- `ColumnDefn` 对象
- 配置文件对话框：从问题、解决方案到工作方式、保存数据、创建控制器、创建视图、问题、解决方案、工作方式
- `config.ini`

## D

- `darkRowFormatter` 函数
- `Destroy()` 方法
- `dictConfig` 方法
- 不要重复自己 (`DRY`) 原则
- 拖放 (`DnD`)：从应用到操作系统的文件
- `ObjectListView` 控件：问题、解决方案、工作方式、使用自定义应用
- `FileDropTarget`：创建、问题、解决方案
- `TextDropTarget`：使用 `PyDropTarget` 创建、工作方式

## E

- `Esky`
- `CheckForUpdate`：构建与分发、下载文件夹、`setup.py` 脚本、`SoftwareUpdate` 类、功能、文件夹创建、`image_viewer.exe` 安装、`Python` 脚本、重启、`setup.py`、状态栏
- 事件处理：绑定多个控件：问题、解决方案、工作方式；触发：问题、解决方案、工作方式
- 事件：捕获字符：问题、解决方案、工作方式；捕获按键：问题、解决方案、工作方式；焦点丢失：问题、解决方案、工作方式；名称：问题、解决方案、工作方式
- 异常捕获：`__call__` 方法、类装饰器、`sys.excepthook`、`wxPython` 维基页面、`wxWidgets`

## F

- 虚拟间隔器
- 框架：禁用关闭按钮、最大化全屏：问题、解决方案、工作方式；单实例：问题、解决方案、工作方式；保持置顶、不可调整大小、无标题、无最大化/最小化按钮：`wx.Frame` 样式：问题、解决方案、工作方式

## G, H

- `GetEventObject` 方法
- `GetID()` 方法
- `GetSelectedCells` 方法
- 全局解释器锁 (`GIL`)
- 图形用户界面 (`GUI`)
- 网格：单元格选择同步、滚动

## I, J, K

- `InsertStringItem` 方法
- 实例变量

## L, M

- `Layout()` 方法
- `ListBox` 控件
- `LoadFrame` 方法
- `loadPreferences` 方法
- 登录对话框

## N

- 非线程安全方法

## O

- 对象
- `ObjectListView`：问题、解决方案、工作方式
- `wx.ComboBox`
- `wx.ListBox`：问题、解决方案、工作方式
- `onCancel` 方法
- `onCopy` 方法
- `onDragSelection`
- `onGetSelection`
- `onShorten` 方法
- `onSwitchPanels` 事件处理

## P, Q

- 面板：自销毁：问题、解决方案、工作方式；切换：问题、解决方案、工作方式
- `printSelectedCells()` 方法
- 发布-订阅 (`PubSub`) 模式：`myListener` 方法、`onSendAndClose` 方法、`sendMessage` 命令、问题
- `PyDispatcher` 解决方案
- `PyDispatcher`：`myListener` 方法、`onSendAndClose` 方法、问题
- `PyPlot`：条形图、`drawBarGraph` 函数、使用保存的数据绘图、`PlotCanvas`、`PlotGraphics` 实例、点图（数千个点）、`PolyLine` 方法、问题、正弦/余弦图、解决方案
- `PyQt` 工具包
- `Python 2`
- `Python 3`
- `Python` 的 `datetime` 和 `time` 模块

## R

- `Raise()` 方法
- `reload()` 功能
- 富文本格式 (`RTF`)

## S

- `savePreferences` 方法
- `ScrollSync` 类
- `SetData` 方法
- `SetForegroundColour` 方法
- `SetStringItem` 方法
- `shortenWithBitly` 方法
- `shortenWithIsGd` 方法
- 简单笔记本控件：`DemoFrame` 类、事件、问题、重构、解决方案
- 尺寸器：动态添加/移除控件：问题、解决方案、工作方式；居中控件：`AddStretchSpacer` 方法：问题、解决方案、工作方式（无嵌套尺寸器）；子控件：问题、解决方案、工作方式；控件换行：问题、解决方案、工作方式
- 幻灯片功能
- `SoftwareUpdate` 类
- 特殊效果：背景颜色重置：问题、解决方案、工作方式；深色模式：切换按钮（切换后、切换前、导入）：问题、解决方案、工作方式；淡入窗口/对话框：`SetTransparent()` 方法：问题、解决方案、工作方式；文本闪烁：更改文本：问题、解决方案、工作方式
- `StringIO` 模块
- 订阅者
- 系统托盘：最小化应用程序：问题、解决方案、工作方式

## T

- 任务栏图标：经典：问题、工作方式
- `wxPython 4`
- `TestThread` 类
- 文本：剪贴板、重定向 `stdout/stderr`、非线程安全方法、线程安全方法
- `TextDataObject`
- 线程与定时器：多个定时器、进程 `ID`、进度条对话框：`MyFrame` 类、`onButton()` 方法、`wxPython 2.8.12.1 PubSub`、`self.start()`、`wx.CallAfter`、`wx.PostEvent`、`wxPython 3.0.2.0` 及更新版本、`wxPython 3.0 Classic` 及更新版本、`wx.Timer`：编码、创建、`Notify` 方法实现
- 标题栏：图像：`Python` 代码：问题、解决方案、工作方式（使用自定义图像）
- `Tkinter` 工具包

## U, V

- `updateControl` 方法
- `URL` 缩短器应用：`Ars Technica`、编码、`bitly` 包、`onCopy` 方法、`onShorten` 方法、`shortenWithBitly` 方法、`shortenWithIsGd` 方法、`tinyurl` 包、`urllib` 库
- `PyGTK`
- `Python 2` 代码
- `TextDataObject`
- 用户界面 (`UI`)

## W

- 向导：禁用“下一步”按钮：`onUpdate` 方法：问题、解决方案、工作方式
- `wxPython 4/phoenix`：通用：问题、解决方案、工作方式；简单：`PyWizardPage` 解决方案：工作方式
- `WrapSizer`
- `write()` 方法
- `wxPython 4 TaskBarIcon` 更新
- `wxPython` 应用截图：`onTakeScreenShot` 方法：问题、快照打印机脚本、解决方案
- `wxPython ListCtrl`
- `wxPython` 的上下文管理器：创建、`MyPanel` 类、`onOpenColorDialog` 事件处理、`wx.Dialog`、`wx.FileDialog`
- `wxPython` 工具包
- `wx.StaticText` 控件
- `wx.WrapSizer`

## X, Y, Z

- `XML`：从 `RichTextCtrl` 提取：问题、解决方案、工作方式（为 `wxPython 4` 更新）
- `XmlResource` 方法
- `XRC`：在外部添加控件、在网格中创建笔记本：问题、解决方案、工作方式；问题、解决方案、工作方式
- `XRCed`：创建 `wx.Notebook`、文档与演示包、生成 `Python` 代码、`GUI`
- `PlateButton`：问题、解决方案、控件窗口、工作方式