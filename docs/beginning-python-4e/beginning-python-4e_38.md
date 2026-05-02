# 将更新的 HTML 写入一个新的文件
with open('example_updated.xhtml', 'w') as file_writing:
file_writing.write(str(soup))
Listing 11-21
向 HTML 文件添加标签及其内容
```

在新生成的 HTML 文件 example.xhtml 上运行此代码，我们将得到如图 11-10 所示的结果。

![](img/118156_4_En_11_Fig10_HTML.jpg)

一个截图显示了右侧的 h t m l 代码片段，突出显示 h 1、段落和 d i v 标签内的文本。在左侧提供了不同格式和样式的相应标签的文本。

图 11-10

浏览器显示的更新后的 HTML 文件及其源代码

## JSON 文件

我们已经看到了包含表格或树形结构数据的文本文件。JSON（JavaScript 对象表示法）文件包含类似于 Python 列表和字典的结构化文本数据。也有针对此格式的特定模块，称为 `json`。列表 11-22 包含一个使用此模块创建小型 JSON 文件的非常简单的示例。要安装模块，您可以在终端中输入以下命令：

```
import json
data = {'name': 'John Smith', 'age': 30, 'city': "Rome"}
with open("file.json", "w") as file_json:
json.dump(data, file_json)
Listing 11-22
创建 JSON 文件
```

```
$ pip install json
```

要读取新创建的 JSON 文件的全部内容，您可以使用列表 11-23 中的代码。

```
import json
with open("file.json", "r") as file_json:
data = json.load(file_json)
print(data)
Listing 11-23
读取 JSON 文件
```

运行此代码，您将得到 JSON 文件的内容作为结果。

```
{"name": "John Smith", "age": 30, "city": "Rome"}
```

与上述其他模块不同，json 仅用于通用地加载和写入文件内容。一旦加载了 JSON 文件的内容，返回的值可以像正常的 Python 字典、列表、数字或字符串一样使用。一旦修改，它可以再次保存为 JSON 文件。

JSON 是语言无关的，并在各种环境中使用，包括 Web 开发、API、应用程序配置，甚至在某些 NoSQL 数据库中的数据存储。它还常用于基于 REST（表示状态传输）的 API，在客户端和服务器之间传输数据。



## Apache Parquet

最近最受欢迎的格式之一是 Apache Parquet，这是一种针对数据分析优化的列式存储格式。它通常用于数据工程和大数据环境中。以下是一个 Parquet 文件可能结构的简化示例。

假设我们有一组表格数据，表示有关人员的信息，包括“姓名”、“年龄”和“城市”等列。Parquet 文件的结构可能如下所示：

```
root
|-- Name: string (nullable = true)
|-- Age: integer (nullable = true)
|-- City: string (nullable = true)
```

这表示 Parquet 文件包含一个具有三个列的表：“姓名”为字符串类型，“年龄”为整数类型，“城市”为字符串类型。当您使用 Parquet 特定的工具或库探索或描述文件时，通常会看到这种 Parquet 文件结构信息。

Parquet 格式是列式的，这意味着数据是按列而不是按行组织的。这为某些分析操作提供了性能优势，尤其是在您只需要选择数据的一小部分列时。

需要注意的是，Parquet 文件中的实际数据表示是二进制格式，并针对压缩和读写效率进行了优化。上面提供的结构描述更多的是数据的语义表示，而不是 Parquet 文件中数据的物理表示。

对于这种新型数据，有一个名为 pyarrow 的特定模块。您可以使用以下命令从终端安装它：

```
$ pip install pyarrow
```

一旦您下载并安装了`pyarrow`模块，您就可以运行第 11-24 节中所示的示例代码。在它里面，定义了一个简单的字典，然后将其保存到 Parquet 文件中。格式的转换是隐式发生的。

```
import pyarrow as pa
import pyarrow.parquet as pq
data = [
{'name': 'Alice', 'age': 25},
{'name': 'Bob', 'age': 30},
{'name': 'Charlie', 'age': 35}
]
data_structured = {col: [row[col] for row in data] for col in data[0]}
table = pa.table(data_structured)
pq.write_table(table,'file.parquet')
Listing 11-24
在 Parquet 文件中写入数据
```

代码执行后，在您的当前工作目录中会生成一个新的 file.parquet 文件。现在您可以使用第 11-25 节中包含的代码读取您刚刚创建的文件的内容。

```
import pyarrow as pa
import pyarrow.parquet as pq
table = pq.read_table('file.parquet')
compress_data = {col: table[col].to_pylist() for col in table.column_names}
data = [dict(zip(compress_data.keys(), row)) for row in zip(*compress_data.values())]
print(data)
Listing 11-25
在 Parquet 文件中读取数据
```

运行此代码后，将打印出我们最初保存的相同字典：

```
[{'name': 'Alice', 'age': 25}, {'name': 'Bob', 'age': 30}, {'name': 'Charlie', 'age': 35}]
```

在这个例子中，字典列表被转换为列表字典，然后用于创建 pyarrow 表。将此表写入 Parquet 文件后，从 Parquet 文件中读取表，并将数据转换回字典列表。

## 摘要

在本章中，您了解了如何通过文件和类似文件的对象与环境交互，这是 Python 中 I/O 最重要的技术之一。以下是本章的一些亮点：

*   **类似文件的对象：**类似文件的对象是一个（非正式地）支持一组方法的对象，例如`read`和`readline`（以及可能的`write`和`writelines`）。

*   **打开和关闭文件：**您可以使用`open`函数通过提供文件名来打开一个文件。如果您想确保文件已关闭，即使发生错误，您也可以使用`with`语句。

*   **模式和文件类型：**当打开文件时，您还可以提供一种*模式*，例如`'r'`用于读取模式或`'w'`用于写入模式。通过在模式后附加`'b'`，您可以以二进制文件打开文件，关闭 Unicode 编码和新行替换。

*   **标准流：**`sys`模块中的三个标准文件（`stdin`、`stdout`和`stderr`）是类似文件的对象，它们实现了 UNIX *标准 I/O*机制（在 Windows 中也可用）。

*   **读取和写入：**您使用`read`方法从文件或类似文件的对象中读取。您使用`write`方法写入。

*   **读取和写入行：**您可以使用`readline`和`readlines`从文件中读取行。您可以使用`writelines`写入文件。

*   **遍历文件内容：**有许多遍历文件内容的方法。最常见的是遍历文本文件的行，您可以通过简单地遍历文件本身来实现这一点。还有其他方法，例如使用`readlines`，这些方法与 Python 的较旧版本兼容。

*   **专用文件格式：**有几种专用文件格式，Python 中有相应的模块，例如 CSV、XML、HTML、JSON 和 Apache Parquet。

### 本章新函数

| 函数 | 描述 |
| --- | --- |
| `open(name, ...)` | 打开一个文件并返回一个文件对象 |

### 接下来是什么？

现在您已经知道如何通过文件与环境交互，但如何与用户交互呢？到目前为止，我们只使用了`input`和`print`，除非用户在文件中写入程序可以读取的内容，否则您实际上没有其他创建用户界面的工具。下一章将改变这种情况，我将介绍图形用户界面（GUI），包括窗口、按钮和文本字段等。

脚注 1

# 12. 图形用户界面

在本章中，您将学习如何为 Python 程序创建图形用户界面（GUI）的基础知识——您知道，带有按钮和文本字段等的窗口。Python 事实上的标准 GUI 工具包是 Tkinter，它是 Python 标准发行版的一部分。然而，还有其他几个工具包可用。这有其优点（更大的选择自由度）和缺点（其他人无法使用您的程序，除非他们安装了相同的 GUI 工具包）。幸运的是，Python 可用的各种 GUI 工具包之间没有冲突，因此您可以安装尽可能多的不同 GUI 工具包。

本章简要介绍了如何使用 Tkinter，我们将在第 28 章中继续这一内容。Tkinter 易于使用，但如果要使用其所有功能，则需要学习很多。在这里，我将只触及表面，以帮助您开始；对于更详细的信息，您应查阅标准库参考中的图形用户界面部分。在那里，您将找到 Tkinter 的文档，以及指向更多深入信息和建议使用其他 GUI 包的网站的链接。



## 构建一个示例 GUI 应用程序

为了演示使用 Tkinter，我将向您展示如何构建一个简单的 GUI 应用程序。您的任务是编写一个基本程序，使您能够编辑文本文件。我们不会编写一个完整的文本编辑器，而是坚持基本功能。毕竟，目标是演示 Python 中 GUI 编程的基本机制。

这个最小文本编辑器的需求如下：

*   它必须允许您通过文件名打开文本文件。

*   它必须允许您编辑文本文件。

*   它必须允许您保存文本文件。

*   它必须允许您退出。

在编写 GUI 程序时，绘制一个您希望其外观的草图通常很有用。图 12-1 显示了一个简单的布局，它满足了我们文本编辑器的要求。

![](img/118156_4_En_12_Fig1_HTML.jpg)

屏幕截图显示了要在此处输入文件名、打开、保存和编辑文本的 GUI。

图 12-1

文本编辑器的草图

界面的元素可以使用以下方式：

*   在按钮左侧的文本字段中输入文件名，然后单击“打开”以打开文件。

文件中的文本将放入底部的文本字段中。

*   您可以在大文本字段中随心所欲地编辑文本。

*   如果您想保存更改，请单击“保存”按钮，它再次使用包含文件名的文本字段，并将大文本字段的内容写入文件。

*   没有退出按钮——我们将使用默认 Tkinter 菜单中的退出命令。

这可能看起来是一个有点令人畏惧的任务，但实际上它非常简单。

### 初始探索

首先，您必须导入 `tkinter`。为了保持其命名空间独立但节省一些输入，您可能想要重命名它。

```
import tkinter as tk
```

如果您更喜欢，直接导入其所有内容也没有什么坏处。为了进行一些初始探索，我们只需使用交互式解释器。

```
>>> from tkinter import *
```

为了启动 GUI，我们可以创建一个顶层组件，或 *小部件*，它将充当我们的主窗口。我们通过实例化一个 `Tk` 对象来完成此操作。

```
>>> top = Tk()
```

此时，应该会出现一个窗口，如图 12-2 所示。

![](img/118156_4_En_12_Fig2_HTML.jpg)

屏幕截图显示了空的 T K G U I 屏幕。

图 12-2

Tkinter 生成的空窗口

在一个普通程序中，我们会在这里插入一个调用 `mainloop` 函数的调用，以进入 Tkinter *主事件循环*，而不是简单地退出程序。在交互式解释器中不需要这样做，但您可以尝试一下。

```
>>> mainloop()
```

在 GUI 仍在工作时，解释器似乎会挂起。要继续，请退出 GUI 并重新启动解释器。

各种小部件都提供了一些相当明显的名称。例如，要创建一个按钮，您需要实例化 `Button` 类。如果没有 `Tk` 实例，创建小部件也会实例化 `Tk`，因此您可以立即开始。

```
>>> from tkinter import *
>>> btn = Button()
```

此时，按钮不会可见——您需要使用 *布局管理器*（也称为 *几何管理器*）来告诉 Tkinter 将其放置在哪里。我们将使用 *pack* 管理器，它在其最简单的形式中仅涉及调用 `pack` 方法。

```
>>> btn.pack()
```

小部件具有各种我们可以用来修改其外观和行为的功能。属性就像字典字段一样可用，因此如果我们想给我们的按钮一些文本，只需进行赋值即可。

```
>>> btn['text'] = '点击我！'
```

到目前为止，您应该有一个看起来像图 12-3 所示的窗口。

![](img/118156_4_En_12_Fig3_HTML.jpg)

屏幕截图显示了 T K G U I 屏幕上的“点击我”按钮。

图 12-3

Tkinter 生成的窗口中的按钮

给按钮添加一些行为也非常简单。

```
>>> def clicked():
...     print('我被点击了！')
...
>>> btn['command'] = clicked
```

如果您现在点击按钮，应该会看到打印出消息，如图 12-4 所示。

![](img/118156_4_En_12_Fig4_HTML.jpg)

屏幕截图显示了 IDLE 会话中的输出，读取为 command = clicked。在下一行，我被点击了。

图 12-4

点击按钮后在 IDLE 会话中的输出

您可以使用 `config` 方法一次性设置多个属性，而不是单个赋值。

```
>>> btn.config(text='点击我！', command=clicked)
```

您还可以使用构造函数配置小部件。

```
>>> Button(text='也点击我！', command=clicked).pack()
```

### 布局

当我们对一个小部件调用 `pack` 时，它将在其父小部件（或 *主*）内部进行布局。主小部件可以是构造函数中提供的可选第一个参数；如果我们不提供，则使用主顶层窗口，如下面的代码片段所示：

```
>>> Label(text="我在第一个窗口中！").pack()
>>> second = Toplevel()
>>> Label(second, text="我在第二个窗口中！").pack()
```

`Toplevel` 类代表主窗口之外的顶层窗口，`Label` 简单地是一个文本标签。执行前面的代码将为您提供两个窗口，如图 12-5 所示。

![](img/118156_4_En_12_Fig5_HTML.jpg)

屏幕 1. 两个按钮分别标记为“点击我感叹号”和“也点击我感叹号”，文本为“我在第一个窗口感叹号”。屏幕 2. 相同的按钮，文本为“我在第二个窗口感叹号”。

图 12-5

Tkinter 生成的两个窗口

如果没有参数，`pack` 将简单地堆叠小部件，形成一个单列，从窗口顶部开始。例如，以下代码将导致一个高而瘦的窗口，其中包含一列按钮：

```
>>> for i in range(10):
...     Button(text=i).pack()
...
```

图 12-6 显示了结果。

![](img/118156_4_En_12_Fig6_HTML.jpg)

屏幕截图显示了两个按钮，分别标记为“点击我”和“也点击我”，其下方为“我在第一个窗口”文本。此外，还有从 0 到 9 的数字垂直列出。

图 12-6

窗口中添加了一列按钮

幸运的是，您可以调整小部件的位置和拉伸。您放置小部件的 *侧面* 由 `side` 参数给出，您向其提供 `LEFT`、`RIGHT`、`TOP` 或 `BOTTOM`。如果您想使小部件填充分配给它的 *x* 或 *y* 方向的空间，请指定 `fill` 值为 `X`、`Y` 或 `BOTH`。如果您想使其随着父元素（在这种情况下，是窗口）的增长而增长，可以将 `expand` 设置为 true。还有其他选项，用于指定锚定和填充，但在这里我不会使用它们。要快速了解，您可以使用以下内容：

```
>>> help(Pack.config)
```

还有其他布局管理器选项，可能更适合您的口味，即 `grid` 和 `place`。您可以在您正在布局的小部件上调用这些方法，就像调用 `pack` 一样。为了避免麻烦，您应该为容器（例如窗口）坚持使用单个布局管理器。

`grid` 方法允许您通过将对象放置在不可见表格的单元格中来进行布局；您通过指定 `row` 和 `column` 以及可能的 `rowspan` 或 `columnspan` 来完成此操作，如果小部件跨越多个行或列。`place` 方法允许您通过指定坐标 `x` 和 `y` 以及小部件的 `height` 和 `weight` 来手动放置小部件。这很少是一个好主意，但有时可能需要。这两个几何管理器都有其他参数，您可以通过以下内容找到：

```
>>> help(Grid.config)
>>> help(Place.config)
```



### 事件处理

正如你所看到的，我们可以通过设置`command`属性来为按钮提供一个动作。这是一种特殊形式的*事件处理*，Tkinter 也提供了一个更通用的机制：`bind`方法。你可以在你想要处理特定类型事件的部件上调用这个方法，指定事件的名称和要使用的函数。以下是一个示例：

```
>>> from tkinter import *
>>> top = Tk()
>>> def callback(event):
...     print(event.x, event.y)
...
>>> top.bind('', callback)
'4322424456callback'
```

在这里，`<Button-1>`是使用左键（按钮 1）进行鼠标点击（或等效操作）的名称。我们将其绑定到回调函数，每当我们在顶层窗口内部点击时，都会调用该函数。事件对象会传递给回调函数，并且它具有各种属性，具体取决于事件的类型。例如，对于鼠标点击，它提供了*x*和*y*坐标，如本例中所示，如图 12-7。

![](img/118156_4_En_12_Fig7_HTML.jpg)

Python 代码定义了一个回调函数，当触发时打印坐标事件 x 和事件 y。然后，它将此回调函数绑定到顶层部件的按钮 1 事件，这很可能是一个 GUI 元素。第三行读取 29、38、39、41、5、72、15 和 100。

Figure 12-7

获取你在窗口上点击的 x,y 坐标

许多其他类型的事件都是可用的。你可以通过使用以下命令找到列表：

```
>>> help(Tk.bind)
```

并且可以通过查阅前面描述的源代码来获取更多信息。

### 最终程序

到目前为止，我们已经大致了解了编写程序所需的内容。我们只需要确定用于小文本字段和较大文本区域的部件名称。快速查看文档告诉我们，`Entry`是我们想要的单行文本字段。可以通过组合`Text`和`Scrollbar`来构建多行、可滚动的文本区域，但`tkinter.scrolledtext`模块中已经有了可用的实现。可以使用`Entry`的`get`方法提取`Entry`的内容，而对于`ScrolledText`对象，我们将使用`delete`和`insert`方法，并使用适当的参数来指示文本中的位置。在我们的例子中，我们将使用`'1.0'`来指定第一行和第一个字符（即第一个字符之前），使用`END`来表示文本的末尾，使用`INSERT`来表示当前插入点。最终的程序如列表 12-1 和图 12-8 所示。

![](img/118156_4_En_12_Fig8_HTML.png)

一个简单编辑器的窗口屏幕，右上角有打开和保存按钮。

Figure 12-8

最终的文本编辑器

```
from tkinter import *
from tkinter.scrolledtext import ScrolledText
def load():
with open(filename.get()) as file:
contents.delete('1.0', END)
contents.insert(INSERT, file.read())
def save():
with open(filename.get(), 'w') as file:
file.write(contents.get('1.0', END))
top = Tk()
top.title("Simple Editor")
contents = ScrolledText()
contents.pack(side=BOTTOM, expand=True, fill=BOTH)
filename = Entry()
filename.pack(side=LEFT, expand=True, fill=X)
Button(text='Open', command=load).pack(side=LEFT)
Button(text='Save', command=save).pack(side=LEFT)
mainloop()
Listing 12-1
简单 GUI 文本编辑器
```

你可以按照以下步骤尝试使用编辑器：

1.  运行程序。你应该会得到一个类似于之前运行的窗口。

2.  在大文本区域中输入一些内容（例如，`Hello, world!`）。

3.  在小文本字段中输入文件名（例如，`hello.txt`）。确保该文件不存在，否则它将被覆盖。

4.  点击保存按钮。

5.  退出程序。

6.  重新启动程序。

7.  在小文本字段中输入相同的文件名。

8.  点击打开按钮。文件的内容应该重新出现在大文本区域中。

9.  编辑文件，直到满意，然后再次保存。

现在你可以继续打开、编辑和保存，直到你厌倦为止。然后你可以开始考虑改进。比如，让你的程序使用`urllib`模块下载文件怎么样？

当然，你也可以考虑在你的程序中使用更面向对象的设计。例如，你可能希望将主应用程序作为一个自定义应用程序类的实例来管理，该类具有设置各种部件和绑定的方法。请参阅第 28 章中的示例。并且与任何 GUI 包一样，Tkinter 为你提供了大量的小部件和其他类供你使用。你应该使用`help(tkinter)`或查阅文档来获取任何你想要使用的图形元素的信息。

## 使用其他工具

大多数 GUI 工具包的基本原理大致相同。然而，不幸的是，在学习如何使用新包时，需要花费时间来了解所有细节，以便能够做到你想要做的事情。因此，在决定你想要与之合作的包之前，你应该花些时间（例如，查看 Python 标准库参考中关于其他 GUI 包的部分），然后深入其文档并开始编写代码。我希望本章已经为你提供了理解这些文档所需的基本概念。

## 总结

再次回顾本章我们所学的内容：

*   **图形用户界面（GUIs）：** GUIs 有助于使你的程序更具用户友好性。并非所有程序都需要它们，但每当你的程序与用户交互时，GUI 可能非常有帮助。

*   **Tkinter：** Tkinter 是 Python 的一个成熟且广泛可用的跨平台 GUI 工具包。

*   **布局：** 你可以通过直接指定它们的几何形状来简单地定位组件。然而，为了使它们在包含窗口调整大小时表现良好，你需要使用某种布局管理器。

*   **事件处理：** 用户执行的操作会在 GUI 工具包中触发*事件*。为了有用，你的程序可能需要设置以响应某些事件；否则，用户将无法与之交互。在 Tkinter 中，事件处理程序通过`bind`方法添加到组件中。

### 接下来是什么？

就是这样。你现在知道如何编写可以通过文件和 GUI 与外界交互的程序。在下一章中，你将学习许多程序系统的重要组件之一：数据库。



# 13. 数据库支持

使用简单的纯文本文件可以让你走得很远。是的，它们*可以*让你走得很远，但到了某个时候，你可能需要一些额外的功能。你可能想要一些自动序列化，你可以转向`shelve`（见第 10 章）和`pickle`（`shelve`的近亲）。但你可能想要的功能甚至超出了这些。例如，你可能希望自动支持对数据的并发访问，也就是说，允许多个用户读取和写入基于磁盘的数据，而不会导致任何损坏的文件等问题。或者你可能希望能够同时使用多个数据字段或属性执行复杂的搜索，而不是`shelve`的简单单键查找。有大量的解决方案可供选择，但如果你希望它能够扩展到大量数据，并且希望解决方案容易被其他程序员理解，选择一种相对标准的*数据库*形式可能是个好主意。

本章讨论了 Python 数据库 API，这是一种连接 SQL 数据库的标准方式，并演示了如何使用此 API 执行一些基本的 SQL。最后一节还讨论了一些替代数据库技术。

我不会给你提供关系数据库或 SQL 语言的教程。大多数数据库（如 PostgreSQL 或 MySQL，或本章中使用的 SQLite）的文档应该涵盖你需要知道的内容。如果你之前没有使用过关系数据库，你可能想查看[`www.sqlcourse.com`](http://www.sqlcourse.com)（或者只需在网上搜索该主题）或 Clare Churcher 的《Beginning SQL Queries》，第 2 版（Apress，2016 年）。

本章所使用的简单数据库（SQLite）当然不是唯一的选择——远远不是。有几个流行的商业选择（如 Oracle 或 Microsoft SQL Server），以及一些坚实且广泛使用的开源数据库（如 MySQL、PostgreSQL 和 Firebird）。要查看 Python 包支持的数据库列表，请查看[`https://wiki.python.org/moin/DatabaseInterfaces`](https://wiki.python.org/moin/DatabaseInterfaces)。当然，关系型（SQL）数据库并不是唯一的选择。还有对象数据库，如 Zope 对象数据库（ZODB，[`http://zodb.org`](http://zodb.org)），紧凑的基于表的数据库，如 Metakit ([`http://equi4.com/metakit`](http://equi4.com/metakit))，甚至更简单的*键值*数据库，如 UNIX DBM ([`https://docs.python.org/3/library/dbm.xhtml`](https://docs.python.org/3/library/dbm.xhtml))。还有各种越来越受欢迎的*NoSQL 数据库*，如 MongoDB ([`http://mongodb.com`](http://mongodb.com))、Cassandra ([`http://cassandra.apache.org`](http://cassandra.apache.org))和 Redis ([`http://redis.io`](http://redis.io))，所有这些都可以从 Python 访问。

虽然本章重点介绍相对低级的数据库交互，但你也可以找到几个高级库来帮助你抽象掉一些繁琐的工作（例如，查看[`http://sqlalchemy.org`](http://sqlalchemy.org)或[`http://sqlobject.org`](http://sqlobject.org)，或在网上搜索其他所谓的 Python 对象关系映射器）。

## Python 数据库 API

正如我提到的，你可以选择各种 SQL 数据库，其中许多在 Python 中都有相应的客户端模块（一些数据库甚至有几个）。所有数据库的基本功能都是相同的，所以编写用于其中之一的应用程序可能很容易——理论上——可以与另一个一起使用。在不同提供相同功能（或多或少）的模块之间切换的问题通常是它们的接口（API）不同。为了解决 Python 中数据库模块的这个问题，已经达成了一项标准数据库 API（DB API）。API 的当前版本（2.0）在 PEP 249 中定义，即 Python 数据库 API 规范 v2.0（可在[`http://python.org/peps/pep-0249.xhtml`](http://python.org/peps/pep-0249.xhtml)找到）。

本节为您提供了基础知识概述。我不会涵盖 API 的可选部分，因为它们并不适用于所有数据库。你可以在提到的 PEP 中找到更多信息，或在官方 Python Wiki 中的数据库编程指南中找到更多信息（可在[`http://wiki.python.org/moin/DatabaseProgramming`](http://wiki.python.org/moin/DatabaseProgramming)找到）。如果你对 API 的所有细节不感兴趣，你可以跳过这一节。

### 全局变量

任何符合 DB API（即符合 2.0 版本的 DB API）的数据库模块都必须有三个全局变量，这些变量描述了模块的特有属性。这样做的原因是 API 被设计得非常灵活，并且能够在不进行太多包装的情况下与几种不同的底层机制一起工作。如果你想让你的程序与多个不同的数据库一起工作，这可能会很麻烦，因为你需要覆盖许多不同的可能性。在许多情况下，更现实的行动方案是简单地检查这些变量，看看给定的数据库模块是否适合你的程序。如果不适合，你可以简单地退出并显示适当的错误消息，例如，或者引发一些异常。全局变量总结在表 13-1 中。

表 13-1

Python DB API 的模块属性

| 变量名称 | 用途 |
| --- | --- |
| `apilevel` | 正在使用的 Python DB API 版本 |
| `threadsafety` | 模块的线程安全性 |
| `paramstyle` | SQL 查询中使用的参数样式 |

API 级别（`apilevel`）是一个简单的字符串常量，给出正在使用的 API 版本。根据 DB API 2.0 版本，它可以是`'1.0'`或`'2.0'`的值。如果变量不存在，则模块不是 2.0 兼容的，你应该（根据 API）假设正在使用 DB API 1.0。也许编写代码允许这里有不同的值（谁知道 DB API 3.0 何时会出来？）。

线程安全性级别（`threadsafety`）是一个从 0 到 3 的整数。0 表示线程根本不能共享模块，3 表示模块是完全线程安全的。1 表示线程可以共享模块本身但不能共享连接（见本章后面的“连接和游标”），2 表示线程可以共享模块和连接但不能共享游标。如果你不使用线程（你大多数时候可能不会），你根本不必担心这个变量。

参数样式（`paramstyle`）指示在执行数据库执行多个类似查询时如何将参数拼接到 SQL 查询中。`'format'`值表示标准字符串格式化（使用基本格式代码），所以你可以在需要拼接参数的地方插入`%s`，例如。`'pyformat'`值表示扩展格式代码，如旧式字典拼接中使用的格式代码，例如`%(foo)s`。除了这些 Python 样式之外，还有三种编写拼接字段的方式：`'qmark'`表示使用问号，`'numeric'`表示形式为`:1`或`:2`的字段（其中数字是参数的编号），`'named'`表示形式为`:foobar`的字段，其中`foobar`是参数名称。如果参数样式看起来很复杂，不要担心。对于基本程序，你不需要它们，如果你需要了解特定数据库接口如何处理参数，相关的文档可能会解释它。



### 异常

API 定义了几个异常，以便实现细粒度的错误处理。然而，它们是按层次定义的，因此您也可以使用单个 `except` 块捕获几种类型的异常。（当然，如果您期望一切顺利，并且不介意在出现错误的情况下程序意外关闭，您可以完全忽略异常。）

表 13-2 展示了异常层次结构。这些异常应在给定的数据库模块中全局可用。有关这些异常的更深入描述，请参阅 API 规范（之前提到的 PEP）。

表 13-2

Python DB API 中指定的异常

| 异常 | 超类 | 描述 |
| --- | --- | --- |
| `StandardError` |  | 所有异常的通用超类 |
| `Warning` | `StandardError` | 如果发生非致命问题则引发 |
| `Error` | `StandardError` | 所有错误条件的通用超类 |
| `InterfaceError` | `Error` | 与接口相关，而非数据库相关的错误 |
| `DatabaseError` | `Error` | 与数据库相关的错误超类 |
| `DataError` | `DatabaseError` | 与数据相关的问题；例如，值超出范围 |
| `OperationalError` | `DatabaseError` | 数据库操作内部的错误 |
| `IntegrityError` | `DatabaseError` | 关系完整性受损；例如，键检查失败 |
| `InternalError` | `DatabaseError` | 数据库内部的错误；例如，无效的光标 |
| `ProgrammingError` | `DatabaseError` | 用户编程错误；例如，表未找到 |
| `NotSupportedError` | `DatabaseError` | 请求不支持的功能（例如，回滚） |

### 连接和游标

要使用底层数据库系统，您必须首先 *连接* 到它。为此，您使用名为 `connect` 的函数。它接受几个参数；确切的数量取决于数据库。API 将参数定义在表 13-3 中作为指南。它建议它们可以作为关键字参数使用，并且应遵循表中的顺序。所有参数都应为字符串。

表 13-3

connect 函数的常见参数

| 参数名称 | 描述 | 可选？ |
| --- | --- | --- |
| `dsn` | 数据源名称。具体含义取决于数据库。 | 否 |
| `user` | 用户名。 | 是 |
| `password` | 用户密码。 | 是 |
| `host` | 主机名。 | 是 |
| `database` | 数据库名。 | 是 |

您将在本章后面的“入门”部分以及第 26 章中看到使用 `connect` 函数的具体示例。

`connect` 函数返回一个连接对象。这代表您与数据库的当前会话。连接对象支持表 13-4 中所示的方法。

表 13-4

连接对象方法

| 方法名称 | 描述 |
| --- | --- |
| `close()` | 关闭连接。连接对象及其游标现在不可用。 |
| `commit()` | 提交挂起的交易，如果支持则执行；否则，不执行任何操作。 |
| `rollback()` | 回滚挂起的交易（可能不可用）。 |
| `cursor()` | 返回连接的游标对象。 |

`rollback` 方法可能不可用，因为并非所有数据库都支持事务。(*事务* 是一系列操作的序列。)如果存在，它将“撤销”任何未提交的交易。

`commit` 方法始终可用，但如果数据库不支持事务，则实际上不执行任何操作。如果您关闭连接并且仍有未提交的交易，它们将隐式回滚——但仅当数据库支持回滚时！因此，如果您不希望依赖于此，您应该在关闭连接之前始终提交。如果您提交，您可能不需要太担心关闭连接；当它被垃圾回收时，它会自动关闭。如果您想确保安全，那么调用 `close` 也不会花费您太多按键。

`cursor` 方法引出了另一个主题：游标对象。您使用游标执行 SQL 查询并检查结果。游标支持比连接更多的方法，并且可能在您的程序中更加突出。表 13-5 提供了游标方法的概述，表 13-6 提供了属性的概述。

表 13-6

游标对象属性

| 名称 | 描述 |
| --- | --- |
| `description` | 结果列描述的序列。只读。 |
| `rowcount` | 结果中的行数。只读。 |
| `arraysize` | `fetchmany` 中返回的行数。默认为 1。 |

表 13-5

游标对象方法

| 名称 | 描述 |
| --- | --- |
| `callproc(name[, params])` | 使用给定的名称和参数（可选）调用命名数据库过程。 |
| `close()` | 关闭游标。游标现在不可用。 |
| `execute(oper[, params])` | 执行 SQL 操作，可能带有参数。 |
| `executemany(oper, pseq)` | 对序列中的每个参数集执行 SQL 操作。 |
| `fetchone()` | 将查询结果集的下一行作为序列检索，或 `None`。 |
| `fetchmany([size])` | 检索查询结果集的几行。默认大小为 `arraysize`。 |
| `fetchall()` | 将所有（剩余）行作为序列的序列检索。 |
| `nextset()` | 跳到下一个可用的结果集（可选）。 |
| `setinputsizes(sizes)` | 用于预定义参数的内存区域。 |
| `setoutputsize(size[, col])` | 设置获取大数据值的缓冲区大小。 |

其中一些方法将在随后的文本中更详细地解释，而一些（如 `setinputsizes` 和 `setoutputsizes`）将不会讨论。有关更多详细信息，请参阅 PEP。

### 类型

为了与底层 SQL 数据库正确交互，这些数据库可能对插入到某些类型列中的值提出各种要求，DB API 定义了用于特殊类型和值的某些构造函数和常量（单例）。例如，如果您想向数据库添加日期，则应使用（例如）相应数据库连接模块的 `Date` 构造函数构建。这允许连接模块在幕后执行任何必要的转换。每个模块都必须实现表 13-7 中所示的构造函数和特殊值。某些模块可能不完全符合。例如，`sqlite3` 模块（将在下面讨论）不导出表 13-7 中的特殊值（`STRING` 通过 `ROWID`）。

表 13-7

DB API 构造函数和特殊值

| 名称 | 描述 |
| --- | --- |
| `Date(year, month, day)` | 创建一个包含日期值的对象 |
| `Time(hour, minute, second)` | 创建一个包含时间值的对象 |
| `Timestamp(y, mon, d, h, min, s)` | 创建一个包含时间戳值的对象 |
| `DateFromTicks(ticks)` | 从纪元以来的滴答创建一个包含日期值的对象 |
| `TimeFromTicks(ticks)` | 从滴答创建一个包含时间值的对象 |
| `TimestampFromTicks(ticks)` | 从滴答创建一个包含时间戳值的对象 |
| `Binary(string)` | 创建一个包含二进制字符串值的对象 |
| `STRING` | 描述基于字符串的列类型（例如 `CHAR`） |
| `BINARY` | 描述二进制列（例如 `LONG` 或 `RAW`） |
| `NUMBER` | 描述数字列 |
| `DATETIME` | 描述日期/时间列 |
| `ROWID` | 描述行 ID 列 |



## SQLite 和 PySQLite

如前所述，许多 SQL 数据库引擎可供选择，并对应有相应的 Python 模块。这些数据库引擎大多旨在作为服务器程序运行，甚至安装它们也需要管理员权限。为了降低使用 Python DB API 的门槛，我选择使用一个名为 SQLite 的小型数据库引擎，它不需要作为独立服务器运行，可以直接在本地文件上工作，而不是使用某种集中式数据库存储机制。

在最近的 Python 版本（从 2.5 版本开始）中，SQLite 的优势在于其包装器（PySQLite，以 `sqlite3` 模块的形式）包含在标准库中。除非你自己从源代码编译 Python，否则很可能数据库本身也包含在内。你可能只想尝试“入门”部分中的程序片段。如果它们能正常工作，你就不需要分别安装 PySQLite 和 SQLite。

注意

如果你不使用标准库版本的 PySQLite，你可能需要修改导入语句。有关更多信息，请参阅相关文档。

获取 PySQLite

如果你使用的是较旧的 Python 版本，在使用 SQLite 数据库之前，你需要安装 PySQLite。你可以从以下网址下载它：[`github.com/ghaering/pysqlite`](https://github.com/ghaering/pysqlite)。

对于具有包管理系统的 Linux 系统，你很可能可以直接从包管理器获取 PySQLite 和 SQLite。你也可以使用 Python 的包管理器 `pip`。你还可以获取 PySQLite 和 SQLite 的源代码包，并自行编译它们。

如果你使用的是较新的 Python 版本，你肯定会有 PySQLite。如果缺少任何东西，那将是数据库本身，SQLite（但同样，这也可能已经可用）。你可以从 SQLite 网页获取源代码，[`sqlite.org`](http://sqlite.org)。（确保你获取的是已经执行了自动代码生成的源代码包之一。）编译 SQLite 主要是一个遵循包含的 README 文件中的说明的问题。在随后的 PySQLite 编译过程中，你需要确保编译过程可以访问 SQLite 库和包含文件。如果你在某个标准位置安装了 SQLite，那么 PySQLite 分发中的设置脚本可能可以自己找到它。在这种情况下，你只需要执行以下命令：

```
python setup.py build
python setup.py install
```

你可以简单地使用后面的命令，该命令将自动执行构建。如果你收到大量的错误消息，那么很可能是安装脚本没有找到所需的文件。确保你知道包含文件和库的安装位置，并将它们明确地提供给安装脚本。假设我在名为 `/home/mlh/sqlite/current` 的目录中就地编译了 SQLite；那么头文件可以在 `/home/mlh/sqlite/current/src` 中找到，库在 `/home/mlh/sqlite/current/build/lib` 中。为了让安装过程使用这些路径，编辑设置脚本 `setup.py`。在这个文件中，你想要设置变量 `include_dirs` 和 `library_dirs`。

```
include_dirs = ['/home/mlh/sqlite/current/src']
library_dirs = ['/home/mlh/sqlite/current/build/lib']
```

在重新绑定这些变量后，前面描述的安装过程应该可以无错误地工作。

### 入门

你可以将 SQLite 作为名为 `sqlite3` 的模块导入（如果你使用的是 Python 标准库中的版本）。然后，你可以通过提供文件名（可以是文件的相对或绝对路径）直接连接到数据库文件——如果它不存在，将会创建该文件。

```
>>> import sqlite3
>>> conn = sqlite3.connect('somedatabase.db')
```

然后，你可以从这个连接获取一个游标。

```
>>> curs = conn.cursor()
```

然后，你可以使用这个游标执行 SQL 查询。一旦你完成，如果你做了任何更改，确保你提交它们，以便它们实际上被保存到文件中。

```
>>> conn.commit()
```

你可以（并且应该）在每次修改数据库时提交，而不仅仅是当你准备好关闭它时。当你准备好关闭它时，只需使用 `close` 方法。

```
>>> conn.close()
```

### 一个示例数据库应用程序

作为一个例子，我将演示如何构建一个小型营养数据库，基于美国农业部（USDA）农业研究服务（[`www.ars.usda.gov`](https://www.ars.usda.gov)）的数据。他们的链接会移动一点，但你应该能够按照以下方式找到相关的数据集。在其网页上，找到通往数据库和数据集页面（应该可以从 *Research* 下拉菜单中找到），然后跟随链接到营养数据实验室。参见图 13-1 以供参考。

![](img/118156_4_En_13_Fig1_HTML.jpg)

美国农业部农业研究服务网站的屏幕截图显示了研究、媒体、关于 A R S 和与我们合作菜单。研究菜单被选中，其下拉选项数据库和数据集被突出显示。

图 13-1

如何从 USDA 主页访问数据库和数据集页面

在那个页面上，你应该找到一个进一步链接到 USDA 国家标准参考营养数据库，在那里你应该找到许多不同格式的纯文本（ASCII）数据文件，正如我们所喜欢的。遵循下载链接，并下载标题下 ASCII 链接引用的 zip 文件。现在你应该得到一个包含名为 `ABBREV.txt` 的文本文件和描述其内容的 PDF 文件的 zip 文件。如果你在查找这个特定文件时遇到困难，任何旧数据都行。只需修改源代码以适应即可。

`ABBREV.txt` 文件中的数据每行有一个数据记录，字段由菱形符号（`^`）分隔。数值字段直接包含数字，而文本字段在其字符串值两侧用波浪号（`~`）引号。以下是一个简化的示例行：

```
~07276~^~HORMEL SPAM ... PORK W/ HAM MINCED CND~^ ... ^~1 serving~^^~~⁰
```

将此类行解析为单个字段就像使用 `line.split('^')` 一样简单。如果一个字段以波浪号开头，你知道它是一个字符串，可以使用 `field.strip('~')` 来获取其内容。对于其他（数值）字段，`float(field)` 应该可以解决问题，当然，当字段为空时除外。以下几节开发的程序将把 ASCII 文件中的数据传输到你的 SQL 数据库中，并允许你对其执行一些（半）有趣的查询。



### 创建和填充表格

实际上创建数据库的表格并填充它们，编写一个完全独立的单次运行程序可能是最简单的解决方案。你可以运行这个程序一次，然后忘记它和原始数据源（`ABBREV.txt`文件），尽管保留它们可能是个好主意。

示例 13-1 中显示的程序创建了一个名为`food`的表格，包含一些合适的字段，读取`ABBREV.txt`文件，解析它（通过分割行并使用一个名为`convert`的实用函数转换单个字段），然后使用`curs.execute`调用中的 SQL `INSERT`语句将读取的文本字段值插入到数据库中。

注意

使用`curs.executemany`，提供从数据文件中提取的所有行的列表，本来是可能的。这在这个情况下可能会带来一点速度提升，但如果使用网络客户端/服务器 SQL 系统，可能会带来更显著的提升。

```
import sqlite3
def convert(value):
    if value.startswith('~'):
        return value.strip('~')
    if not value:
        value = '0'
    return float(value)
conn = sqlite3.connect('food.db')
curs = conn.cursor()
curs.execute('''
CREATE TABLE food (
id TEXT PRIMARY KEY,
desc    TEXT,
water   FLOAT,
kcal    FLOAT,
protein FLOAT,
fat     FLOAT,
ash     FLOAT,
carbs   FLOAT,
fiber   FLOAT,
sugar   FLOAT
)
''')
query = 'INSERT INTO food VALUES (?,?,?,?,?,?,?,?,?,?)'
field_count = 10
for line in open('ABBREV.txt'):
    fields = line.split('^')
    vals = [convert(f) for f in fields[:field_count]]
    curs.execute(query, vals)
conn.commit()
conn.close()
Listing 13-1
将数据导入数据库（importdata.py）
```

注意

在示例 13-1 中，我使用了“qmark”版本的`paramstyle`，即使用问号作为字段标记。如果你使用的是较旧的 PySQLite 版本，你可能需要使用`%`字符。

当你运行这个程序（`ABBREV.txt`文件位于同一目录下）时，它将创建一个名为`food.db`的新文件，包含数据库的所有数据。

我鼓励你尝试使用这个示例，使用其他输入，添加`print`语句等。

### 搜索和处理结果

使用数据库非常简单。再次，你创建一个连接并从该连接获取一个游标。使用`execute`方法执行 SQL 查询，并使用例如`fetchall`方法提取结果。示例 13-2 显示了一个小程序，它接受一个 SQL `SELECT`条件作为命令行参数，并以记录格式打印出返回的行。你可以使用以下命令行尝试它：

```
$ python food_query.py "kcal = 10 ORDER BY sugar"
```

当你运行这个程序时，你可能注意到一个问题。第一行，未加工的橙皮，似乎完全没有糖。这是因为该字段在数据文件中缺失。你可以改进导入脚本以检测此条件，并插入`None`而不是实际值，以表示缺失数据。然后你可以使用如下条件：

```
"kcal = 10 AND sugar ORDER BY sugar"
```

这要求返回的任何行中都必须有糖字段的实际数据。实际上，这种策略也适用于当前的数据库，因为此条件将丢弃糖含量为零的行。

你可能想尝试一个使用 ID 搜索特定食品项的条件，例如使用 Cocoa Pebbles 的`08323`。问题是 SQLite 以相当非标准的方式处理其值。实际上，内部所有值都是字符串，数据库和 Python API 之间进行了一些转换和检查。通常，这会正常工作，但这是一个你可能遇到麻烦的例子。如果你提供值`08323`，它将被解释为数字`8323`，然后转换为字符串`"8323"`——一个不存在的 ID。人们可能期望在这里得到一个错误消息，而不是这种令人惊讶且不太有帮助的行为，但如果你小心并首先使用字符串`"08323"`，你将没问题。

```
import sqlite3, sys
conn = sqlite3.connect('food.db')
curs = conn.cursor()
query = 'SELECT * FROM food WHERE ' + sys.argv[1]
print(query)
curs.execute(query)
names = [f[0] for f in curs.description]
for row in curs.fetchall():
    for pair in zip(names, row):
        print('{}: {}'.format(*pair))
    print()
Listing 13-2
食品数据库查询程序（food_query.py）
```

警告

此程序从用户那里获取输入并将其拼接到 SQL 查询中。只要用户是你，并且你没有输入任何奇怪的内容，这就可以了。但是，使用此类输入偷偷地插入恶意 SQL 代码来破坏数据库是破解计算机系统的一种常见方式，称为 SQL 注入。除非你了解自己在做什么，否则不要将数据库或任何其他东西暴露于原始用户输入。

### SQLAlchemy

SQLAlchemy 是一个用于简化与关系数据库交互的极其有用的 Python 库。它由两个主要部分组成：核心 SQL 和对象关系映射（ORM）。SQLAlchemy 的核心 SQL 提供了一种灵活且强大的方式来处理 SQL 语句。在实践中，这意味着你可以以更声明性的方式构建 SQL 查询，使你的代码更易于阅读和 Python 化。通过核心 SQL，你可以创建表格、执行查询以及管理数据库连接和事务。

然而，SQLAlchemy 最显著的特点是其 ORM 模块。该组件允许你直接将 Python 对象映射到数据库表格。换句话说，你不需要编写 SQL，而是使用 Python 对象与数据库交互。定义 Python 类来表示数据库表格，这些类的对象对应于表格行。ORM 处理查询、关系以及对象如何保存和从数据库中检索的复杂性。SQLAlchemy 还高效地管理数据库连接和会话。使用会话，它极大地简化了数据插入、更新和删除操作。

SQLAlchemy 的另一个优点是其对不同数据库方言的兼容性。你可以编写相同的 SQLAlchemy 代码，并使用各种关系数据库，如 PostgreSQL、MySQL 或 SQLite，而无需进行任何重大更改。此外，该库提供了一种数据库透明度。这意味着你的代码可以独立于底层数据库类型编写。这个特性在你想更改数据库类型而无需重写大量代码时特别有用。



## 使用 Docker 在容器中运行数据库

Docker 是一个平台，它使得管理和部署应用程序变得更加容易，其强大的功能之一就是能够在容器中运行数据库。这种方法在便携性、隔离性和易于管理方面提供了许多优势。实际上，一旦数据库被封装在容器中，它就可以在任何上下文中启动和使用，就像普通文件一样保存和复制，以便稍后在同一台 PC 或不同 PC 上重新启动。

这种方法有几个实际优势。首先，它通过消除在每个需要运行应用程序的系统上手动安装数据库的需要，简化了应用程序部署过程。此外，容器提供的隔离性确保数据库及其依赖项与系统其余部分保持分离，减少了潜在冲突并简化了版本管理。

Docker 还通过允许在单独的容器中创建多个数据库实例，使得扩展数据库驱动应用程序变得容易。这在资源需求动态变化的环境中特别有用。这样，你可以在系统中使用 PostgreSQL、MySQL 和 OracleDB 等数据库作为真正的服务器，通过网络访问，而无需担心安装、配置和卸载它们。只需下载包含所需数据库版本的容器，启动它，然后随时停止它；最后，将其删除或保存为简单文件。

要在您的系统上安装 Docker，只需从官方网站下载最新版本（[`https://docs.docker.com/get-docker/`](https://docs.docker.com/get-docker/)）。Docker 将作为服务启动，您将通过终端能够下载与所有所需数据库以及许多其他类型的服务器应用程序相关的容器（作为镜像），这些应用程序对在 Python 中开发项目的人来说很有用。图 13-2 显示了包含一些数据库的示例 Docker 应用程序。

![](img/118156_4_En_13_Fig2_HTML.png)

屏幕截图显示了 Docker 桌面，其中包含更新到最新版本、登录、查看容器、提供反馈和了解更多关于容器的选项。它列出了 Post g r e S Q L、p g Admin 4、My S Q L 和 Mongo D B 等容器，以及它们各自的相关详细信息，如镜像、状态、端口和启动时间。

图 13-2

运行一些数据库的 Docker 应用程序

### 使用 Docker 设置 PostgreSQL 数据库

在众多可用的数据库中，PostgreSQL 是一个不错的选择。PostgreSQL 是一个强大、免费且开源的关系型数据库管理系统（RDBMS）。它以其可靠性、可扩展性和符合 SQL 标准而闻名。它的一个重要特性是它根据开源许可证（PostgreSQL 许可证）分发，这允许开发者自由使用、修改和分发它。

从头开始安装 PostgreSQL 需要大量时间和资源，但您可以使用 Docker 下载其镜像。打开一个终端会话，并输入以下命令：

```
$ docker pull postgres:latest
```

一旦启动命令，将开始下载镜像组件，如图 13-3 所示。

![](img/118156_4_En_13_Fig3_HTML.jpg)

代码显示了从 Docker Hub 存储库中拉取带有标签 15 的 Postgre S Q L Docker 镜像的过程。进度指示了下载镜像每一层的状态。

图 13-3

在 Docker 中下载 PostgreSQL 数据库的镜像

如您所见，您正在安装数据库的 15 版本，尽管目前已经发布了 16 版本。（问题是后者在编写时与驱动程序和其他应用程序存在一些兼容性问题。）如果我们想下载最新版本，只需在容器名称后不写数字标签（`docker pull release:tag`）或明确写出`:latest`作为标签即可。

有关可用版本和启动和配置 PostgreSQL 数据库的 docker 命令的信息，请参阅[`https://hub.docker.com/_/postgres`](https://hub.docker.com/_/postgres)。

一旦容器镜像下载完成，我们需要在 Docker 中启动它。您可以通过在启动命令中添加额外的参数来以特定配置启动 PostgreSQL 容器的实例。对于我们将要查看的示例，您可以运行以下命令：

```
$ docker run --name postgres -e POSTGRES_USER=myusername -e POSTGRES_PASSWORD=mypassword -p 5432:5432 -v /data:/var/lib/postgresql/data -d postgres:latest
```

返回值是一个唯一数字，代表新启动的数据库实例。在 Docker 中，您将找到一个名为`postgres`的新数据库，它在 5432 端口上监听，您可以使用命令中指定的用户名和密码访问它，如图 13-4 所示。

![](img/118156_4_En_13_Fig4_HTML.png)

屏幕截图显示了名为 postgres 的 Docker 容器正在运行 postgres latest 镜像。它一分钟前启动，目前正在监听端口 5432。

图 13-4

PostgreSQL 容器在 Docker 上运行

现在，您已经在容器中启动了一个数据库实例，您可以使用一系列命令来找出如何访问它。要开始，请登录到容器的 bash shell。

```
$ docker exec -it postgres bash
```

立即，您将以 root 身份访问容器的文件系统。从这里，您可以访问安装的数据库及其配置文件。

```
