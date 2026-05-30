# 会同时显示出来。

```python
self.button2.show()
self.box1.show()
self.window.show()

def main():
    gtk.main()

if __name__ == "__main__":
    hello = HelloGtk()
    main()
```

这个脚本比使用 Tkinter 的等效脚本要长，部分原因是 Gtk 提供了更多选项。

本质上，它完成的是相同的工作。当 `HelloGtk` 类被实例化时，会创建一个新的 Gtk 窗口

下载于 WoweBook.Com

![](img/index-281_1.png)
![](img/index-281_2.png)
![](img/index-281_3.png)
![](img/index-281_4.png)
![](img/index-281_5.png)
![](img/index-281_6.png)
![](img/index-281_7.png)
![](img/index-281_8.png)
![](img/index-281_9.png)

## 第 12 章 ■ 简单的窗口应用程序

其参数为 `gtk.WINDOW_TOPLEVEL`。这个参数会创建一个受窗口管理器控制的窗口，带有常规的装饰和按钮。你可以使用 `gtk.Window.set_title()` 方法设置窗口标题，并使用 `gtk.Window.connect()` 方法将命令附加到窗口上。

`gtk.Hbox` 控件的工作方式类似于 `Tkinter.Frame`，它为控件创建一个容器，这些控件会水平排列。要获得更复杂的布局，你可以将几个垂直排列其内容的 `gtk.Vbox` 控件嵌套在一个 `gtk.Hbox` 控件中，反之亦然。然后，创建按钮，将它们连接到相应的回调方法，并将它们打包到盒子中。你需要对每个控件调用 `show()` 方法才能使其显示，从按钮等细节开始，最后向外扩展到主窗口。调用 `main()` 会调用 Gtk 主事件处理循环，该循环处理鼠标、键盘和窗口事件。最后，一个小的 Gtk 窗口应该会出现在你的桌面上，如图 12-2 所示。

**图 12-2.** 一个小型 Gtk 窗口

### 捕获信号

Gtk 不仅提供了漂亮的图形构建块，还监控用户输入和其他事件。

每个控件都可以响应不同的**信号**，例如鼠标点击和文本输入。Gtk 提供了大量的控件，详情请访问 http://www.pygtk.org/pygtk2reference/gtk-class-reference.html。请熟悉理解此参考文档的内容。每个页面都提供了简要描述、控件对象可用的方法列表、带解释的属性列表以及它可以接收的信号列表。每个方法的完整语法在页面末尾都有解释。

为了理解之前使用的各种 `gtk.Button` 方法所给定的参数，你需要查看 `gtk.Button` 页面。首先，你应该阅读“构造函数”部分。你还应该记下它可以接收的信号（例如点击和右键点击）。你会看到 `gtk.Button` 可以接受三个可选参数：`label`、`stock` 和 `use_underline`。大多数情况下，你只需要给它贴上一个标签，而标签就是一个纯文本字符串。`stock` 参数用于使用预格式化的 Gtk 库存图标；可用选项列表位于 http://www.pygtk.org/pygtk2reference/gtk-class-reference.html。`use_underline` 是一个函数，允许你在标签中为字母添加下划线，作为按键组合的助记符。

要查找某些方法的语法，你需要追溯这些对象的继承关系。例如，`connect()` 方法的起源可以追溯到 `gobject.GObject` 类，它是 Gtk 中所有图形对象的父类。`gobject.GObject.connect(detailed_signal, handler, . . .)` 是给定的语法：`detailed_signal` 是一个文本字符串，用于标识要响应的信号。在此上下文中，`gtk.Button` 控件可以理解 `activate`、`clicked`、`enter`、`leave`、`pressed` 或 `released`（在清单 11-2 中使用了值 `"clicked"`）。你已经指定的 `handler` 方法是在接收到信号时要运行的命令。在此实例中，`handler` 是 `self.callback` 方法。所有后续参数都会传递给该方法。

下载于 WoweBook.Com

## 第 12 章 ■ 简单的窗口应用程序

`show()` 方法继承自 `gtk.Widget`，幸运的是它不接受任何参数。由于类层次结构的组织方式，你可以假设所有控件都具有 `connect()` 和 `show()` 方法，并且它们的工作方式完全相同。

按钮使用 `gtk.Hbox` 继承自 `gtk.Box` 的 `gtk.Box.pack_start(child, expand, fill, padding)` 方法进行打包：`child` 是要打包的控件，`expand` 和 `fill` 是布尔值，指示子控件是否根据容器的打包方向填充每个方向上的可用空间。而 `padding` 是每个控件之间的像素数。

这个图形化的 Hello World 示例并不是特别庞大或巧妙，但它确实很好地展示了面向对象图形应用程序的工作原理。这些原则对于中小型应用程序来说扩展性很好，并且 Gtk 库提供了标准窗口应用程序所期望的大部分功能，因此构建更大的应用程序只是添加更多构建块的问题。

### 构建复杂界面

现在，你知道如何将一个带有几个按钮的小窗口放到屏幕上了。创建图形界面的目的是提供一个令人放心的、用户友好的窗口，用户可以在其中指向和点击，而不必遵循某些神秘的命令行过程。对于本章的最后一个示例，我将向你展示如何将一些命令行指令封装在一个智能的 Gtk 界面中。

我的主要功能需求是应用程序应该在一个窗口中显示一些系统信息。我还希望能够将该信息保存为文本文件。我有一个一直在使用的 Bash 脚本，用于为我的音频系统提供诊断。这个脚本对于习惯命令行的人来说很好，但这些音频信息对完全初学者也可能有用，所以我想创建一个图形化的、可点击的版本。

我将按原样使用 Bash 脚本片段，通过导入 `commands` 模块；`commands.getoutput()` 允许我运行 Bash 命令并将结果传回 Python。这个程序还将使用 `os.system()` 来启动外部应用程序。

此类应用程序的伪代码大纲可能如下所示：