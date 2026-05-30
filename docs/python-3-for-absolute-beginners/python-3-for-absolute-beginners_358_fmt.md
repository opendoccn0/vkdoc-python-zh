# 创建“Quit”按钮。

`self.quit_button = Tkinter.Button(frame, text="QUIT", fg="red", command=frame.quit)`

`self.quit_button.pack(side=Tkinter.LEFT)`

```python
def say_hi(self):
    print "hi there, everyone!"
```

下载于 WoweBook.Com

![](img/index-277_1.png)

![](img/index-277_2.png)

![](img/index-277_3.png)

![](img/index-277_4.png)

![](img/index-277_5.png)

![](img/index-277_6.png)

![](img/index-277_7.png)

![](img/index-277_8.png)

![](img/index-277_9.png)

![](img/index-277_10.png)

## 第 12 章 ■ 简单的窗口应用程序

```python
root = Tkinter.Tk()
app = HelloTk(root)
root.mainloop()
```

清单 12-1 将创建一个包含两个按钮的窗口，如图 12-1 所示。为了理解其工作原理，你需要从终端模拟器屏幕运行它。基本上，创建了两个类对象：`root`（`Tkinter.Tk()` 的一个实例）和 `app`（`HelloTk()` 的一个实例，其唯一参数是 `root`）。`root` 对象提供了一个名为 `mainloop()` 的方法，该方法显示在 `HelloTk()` 中定义的窗口实例，并等待用户以鼠标点击和按键形式输入。

点击 Hello 按钮将导致在终端屏幕上打印一条消息。

***图 12-1.** Hello World Tkinter 风格*

要初始化 Tkinter，你必须首先创建一个 Tk 根部件。这是一个普通的窗口，带有窗口管理器提供的标题栏和其他装饰。每个程序只应创建一个根部件，并且必须在创建任何其他部件之前创建它。

应用程序的其余部分已收集到 `HelloTk` 类中。在构造该类时，窗口会填充各种部件。第一项是一个框架，它将包含两个按钮。第一个参数是该部件要打包到的容器；在此实例中，它是根窗口。`Tkinter.Frame` 实例存储在一个名为 `frame` 的局部变量中。在 `frame` 上调用 `pack()` 方法会使其根据内容调整自身大小，然后使其可见。创建按钮的过程类似，不同之处在于 `Tkinter.Button()` 需要更多参数：按钮需要一些文本或图像作为标签来指示其用途，并且还需要一个在点击时运行的命令。第一个按钮运行 `self.say_hi()` 方法，第二个按钮运行 `Tkinter.Frame` 对象的 `frame.quit()` 方法，该方法会退出应用程序。你可以使用 `side` 选项指定打包方向；在这里，按钮被尽可能地向左打包。如果省略此选项，`side` 默认为 `Tkinter.TOP`。完成所有这些设置后，我们只需启动根窗口（其中包含你刚刚打包的所有部件），并进入 Tkinter 事件循环，该循环处理来自用户的事件以及 Tkinter 自身排队的事件。程序将停留在事件循环中，直到你关闭窗口，你可以通过点击 Quit 按钮来关闭它。

Tkinter 支持 15 个核心部件，如表 12-1 所述。

下载于 WoweBook.Com

### 第 12 章 ■ 简单的窗口应用程序

***表 12-1.** Tkinter 部件类*

| 部件 | 描述 |
| :--- | :--- |
| `Button` | 用于执行命令或其他操作的简单按钮。 |
| `Canvas` | 此部件可用于绘制图形和图表、创建图形编辑器以及实现自定义部件。 |
| `Checkbutton` | 表示一个可以有两个不同值的变量。点击按钮可在两个值之间切换。 |
| `Entry` | 文本输入字段。 |
| `Frame` | 一个容器部件。框架可以有边框和背景，用于在创建应用程序或对话框布局时对其他部件进行分组。 |
| `Label` | 显示文本或图像。 |
| `Listbox` | 显示备选项列表。列表框可以配置为具有单选按钮或复选框行为。 |
| `Menu` | 菜单窗格。用于实现下拉菜单和弹出菜单。 |
| `Menubutton` | 用于实现下拉菜单的菜单按钮。 |
| `Message` | 显示类似于标签部件的文本，但可以自动将文本换行到给定的宽度或宽高比。 |
| `Radiobutton` | 表示一个可以具有多个值之一的变量的一个值。点击按钮将该变量设置为该值，并清除所有其他与同一变量关联的单选按钮。 |
| `Scale` | 允许你通过拖动滑块来设置数值。 |
| `Scrollbar` | 用于画布、条目、列表框和文本部件的标准滚动条。 |
| `Text` | 格式化文本显示。允许你以各种样式和属性显示和编辑文本，并支持嵌入图像和窗口。 |
| `Toplevel` | 一个作为独立顶层窗口显示的容器部件。 |

如果你想使用 Tkinter 进一步开发应用程序，完整文档可在 http://www.pythonware.com/library/tkinter/introduction/index.htm 找到。

下载于 WoweBook.Com

### 第 12 章 ■ 简单的窗口应用程序

## 使用 PyGTK 说“Hello”

Tkinter 可用于制作功能性界面，但其呈现效果相当基础。Python 的 Gtk 绑定提供了对可换肤且可能更美观的 **PyGTK** 图形工具包的访问。你需要安装 `python-gtk2`；然后，你将遵循与使用 Tkinter 时类似的过程：将模块导入到你的程序中，并使用它提供的方法和部件。同样，主应用程序被抽象到 `HelloGtk` 类中（参见清单 12-2），它创建的对象由主窗口表示，该窗口显示在屏幕上。

***清单 12-2.** hellogtk.py*

```python
#!/usr/bin/env python

"""HelloGtk: 示例窗口应用程序。

用法: hellogtk.py

目标系统: GNU/Linux

接口: Gtk

功能需求: 显示一个包含两个按钮的 GUI 窗口，按下按钮时向标准输出写入消息。

"""

__version__ = 0.1

__maintainer__ = "maintainer@website.com"

__status__ = "Prototype"

__date__ = "12-01-2009"
```