# NotQuitePad

```python
self.ClientSize = System.Drawing.Size(284, 264)
self.Controls.Add(self._txtUserText)
self.Name = 'NotQuitePad'
self.Text = 'NotQuitePad'
self.Load += self._NotQuitePad_Load
self.Resize += self._ResizeFormEvent
self.ResumeLayout(False)
self.PerformLayout()

@accepts(Self(), System.Object, System.EventArgs)
@returns(None)
def _NotQuitePad_Load(self, sender, e):
    self._HandleResizing()

def _ResizeFormEvent(self, sender, e):
    self._HandleResizing()

def _HandleResizing(self):
    newDimensions = interface()
    newDimensions.MoveInputBox(self._txtUserText)
    newDimensions.ResizeInputBox(self._txtUserText, self.Size)
```

> **注意** IronPython 对参数之间的空格非常敏感。如果参数之间没有用空格分隔，它会报错。

![图 45](img/index-120_1.png)

![图 46](img/index-120_2.png)

## 第 5 章 ■ 与 CLR 混合与交融

如果你现在运行 *NotQuitePad* 应用程序，应该会看到类似图 5-10 的效果。如果你调整窗口大小，应该会看到文本框不仅保持固定在窗体的左上角，而且还会调整大小，占据整个窗体。

如果没有，请确保你的代码与我们目前创建的内容一致，然后重新运行应用程序。

**图 5-10.** *我们的重构工作成功了；我们在不改变行为的情况下清理了代码。*

### 我想看看菜单

我们实现的下一步是创建菜单栏。我们不需要一次性实现所有功能；可以先简单地在屏幕上显示菜单栏。

在 Visual Studio 中打开主窗体，向下滚动左侧窗格中的工具栏选项，展开“菜单和工具栏”，然后双击“MenuStrip”。菜单将自动出现在窗体顶部，即 Windows 中菜单通常出现的位置。菜单将是空白的，只有一个写着“请在此处键入”的框。单击该框并键入 **&文件**。与号 (&) 前缀允许用户按 Alt+F 打开“文件”菜单。

> **提示** 在设计菜单时，牢记你已设置为键盘快捷键的键非常重要，这样可以避免热键设置之间的冲突。另一个最佳实践是使用给定系统用户所熟悉和通用的快捷键。例如，Windows 用户通常非常习惯使用 Alt+F 打开“文件”菜单，以及使用 Ctrl+P 打开“打印”对话框。不要与普通用户习惯的心理模式相悖。

在“文件”标题下方，继续添加几个菜单选项；添加“新建”、“打开...”、“另存为...”和“退出”，这样你应该会得到一个如图 5-11 所示的菜单。

![图 47](img/index-121_1.png)

**图 5-11.** *放置一些基本的菜单选项*

之前我提到过，当我们在 *interface* 类中编写代码将文本框控件定位在原点（窗体上的点 0,0）时，我们没有为菜单留出空间，因为我们不知道它会有多大。如果你现在运行 *NotQuitePad*，你会看到虽然我们创建了一个菜单，但它并不可见；应用程序看起来仍然只包含一个文本框控件。我们需要找出菜单的高度，然后调整我们的 *interface* 方法。

在 Visual Studio 设计窗口中单击菜单；然后滚动右下角的“属性”窗口，直到看到 `Size` 属性。在我的屏幕上，菜单的大小是 `284, 24`，这意味着我们需要调整定位代码，使文本框从原点开始**向下偏移 25 像素**。在这样做之前，让我们将菜单的 `Name` 属性从 `menuStrip1` 改为 `mainMenu`，以便于识别。

> **注意** 为什么是 25 像素而不是 24 像素？原因是菜单条本身高 24 像素；如果我们向下移动 24 像素，我们的文本框实际上会截断一行水平像素。这是一个很多人都会忽略的小问题。

打开 `Interface.py`，修改 `MoveInputBox` 方法，将初始位置设置为 `Point(0, 25)`。如果你一直包含文档字符串，请确保更新其内容，使描述与实现相匹配。

![Image 48](img/index-122_1.png)

**代码清单 5-11.** *更新了 MoveInputBox 方法的 Interface.py*

```python
from System import *
from System.Windows.Forms import *
from System.Drawing import *

class interface:
    "与 NotQuitePad 用户界面逻辑相关的代码"

    def MoveInputBox(self, box):
        "将对象的位置更改为原点，为菜单留出空间（点 0, 25）"
        box.Location = Point(0, 25)

    def ResizeInputBox(self, box, windowSize):
        "将对象的大小调整为与另一个对象相同"
        box.Size = windowSize
```

再次运行程序，查看你时髦的新菜单（图 5-12）。记得调整几次大小，并快速进行质量保证测试，确保一切按预期工作。

**图 5-12.** *菜单已就位，文本框为其留出了空间。*

### 读取、写入、算术运算

我们的界面已经相当不错了。我们成功构建了一个满足需求的东西，并且与 Windows 内置的同类程序有不止一点相似之处。虽然我们现在还可以添加更多的界面花哨功能，但我们应该花一些时间将后端功能与前端连接起来；就像任何结构一样，在我们关心美观之前，地基必须牢固。我们将通过在 `business` 文件夹中创建一个名为 `fileOperations.py` 的新 `class` 文件来开始这项任务。

在本章开头，我们列出了应用程序的需求。最关键的一个显然是在文件系统中进行创建、读取和更新操作。

在我们规划类所需的方法之前，明智的做法是先决定我们的命名约定。我们需要决定是坚持使用这组方法的名称，还是选择与文件操作更相关的方法名称。目前，我打算采用标准的文件操作命名约定：`New`、`Open`、`Save`。请查看代码清单 5-12，了解我的意思。

**代码清单 5-12.** *fileOperations.py 的初始设计*

```python
from System import *
from System.IO import *

class fileOperations:
    "包含 NotQuitePad 的文件系统操作。"

    def New(self):
        "在 NotQuitePad 中创建一个新文件。"
        pass

    def Open(self):
        "处理打开对话框窗口。"
        pass

    def _OpenFileFromDisk(self, fileName):
        "打开与文件系统的连接以打开文件。"
        pass

    def Save(self):
        "处理保存对话框窗口。"
        pass

    def _WriteFileToDisk(self, fileName, fileContents):
        "执行 Save 方法后，将文件和内容写入所需位置。"
        pass
```

这里有一个有趣的点：我们的方法签名以下划线字符开头。这是为了表明我们希望此方法是“私有的”。我们希望发生的是，当用户在菜单中点击“另存为”时，它将执行 `Save` 方法，该方法应打开熟悉的 Windows 保存文件对话框。一旦选择了文件名和位置，我们希望 `Save` 方法调用一个名为 `_WriteFileToDisk` 的内部方法；我们不希望代码以错误的顺序访问此方法。此外，我们可能希望在以后的某个日期在此过程中添加额外的步骤。如果我们允许 `Save` 调用一个更深层的私有方法，那么我们就为整个过程增加了一层抽象，并为不可预见的设计变更提供了灵活性。

我们是在指示自己和他人不要直接调用 `WriteFileToDisk`。同样的场景也适用于 `Open` 和 `_OpenFileFromDisk` 方法。

### 芝麻开门

显示一个适合打开或保存文件的功能性对话框窗口的任务本质上是样板代码。.NET 的伟大之处之一在于它提供了一个庞大的样板代码片段库，用于执行所有基本的 Windows 任务。因此，不仅显示打开和关闭对话框窗口很简单，而且它们的外观也是标准化的，这样用户在使用我们应用程序的基本操作时几乎没有任何学习曲线。

让我们开始使用这些代码片段，学习如何从磁盘打开一个文件。对话框窗口促进了通用的用户体验，并允许我们轻松访问用户选择的特定文件。最好通过一个示例来演示这一点。打开`fileOperations.py`并将其修改为代码清单 5-13 所示。

**代码清单 5-13.** `带有基本打开文件对话框窗口的 FileOperations.py`

```python
from System import *
from System.Windows.Forms import *
from System.Windows import *
from System.IO import *

class fileOperations:
    "包含 NotQuitePad 的文件系统操作。"

    def New(self):
        "在 NotQuitePad 中创建一个新文件。"
        pass

    def Open(self):
        "处理打开对话框窗口。"
        dialog = OpenFileDialog()
        dialog.Title = "Load File"
        if dialog.ShowDialog() == DialogResult.OK:
            pass

    def _OpenFileFromDisk(self, fileName):
        "打开与文件系统的连接。"
        pass

    def Save(self):
        "处理保存对话框窗口。"
        pass

    def _WriteFileToDisk(self, fileName, fileContents):
        "执行 Save 方法后，将文件和内容写入所需位置。"
        pass
```

这里发生的事情非常简单。我们创建了一个`OpenFileDialog`对象的实例，将标题设置为`Load File`，并检查用户按下了哪个按钮。如果用户按下了“确定”，我们最终会在这里编写代码来实际打开文件并从磁盘读取其内容。这可能看起来违反直觉，但在 .NET 中，*文件打开*和*文件保存*对话框与物理文件本身有些分离。它们提供了一种与磁盘交互的方法；开发人员需要利用流来实际写入或读取磁盘。*流*这个词意味着单向通信。

如果我们正在从磁盘读取数据流，我们从开头开始，按顺序读取任意数量的字节。

在我们深入处理流之前，让我们先试试这个对话框窗口。回到`NotQuitePad.py`，点击菜单中的“文件”，然后双击“打开”菜单选项。IronPython Studio 将自动创建一个名为`_openToolStripMenuItem_Click`的方法，该方法在点击“打开”菜单选项时触发。向该方法添加代码清单 5-14 中的代码。接下来，在文件顶部导入`fileOperations`类，以便 IronPython 能够引用你创建的代码。现在运行应用程序（图 5-13）。

**代码清单 5-14.** `从界面调用我们的对话框方法`

```python
def _openToolStripMenuItem_Click(self, sender, e):
    openDialog = fileOperations()
    openDialog.Open()
```

![Image 49](img/index-126_1.png)

**图 5-13.** `我们的对话框菜单显示了，但它不会自动对所选文件执行任何操作。`

尽管对话框窗口确实显示了，并且我们可以选择一个文件，但当我们打开它时，什么也没有发生。原因有两个：（1）我们没有将文件打开代码连接到界面代码，以便显示文件内容；（2）我们还没有实际从磁盘读取文件内容。首先要做的修改是在`_openToolStripMenuItem_Click`方法中。将方法修改为代码清单 5-15 所示。

**代码清单 5-15.** `在可用时用数据填充文本框`

```python
def _openToolStripMenuItem_Click(self, sender, e):
    openDialog = fileOperations()
    self._txtUserText.Text = openDialog.Open()
```

现在我们已经提供了一种方法，通过从磁盘读取的文件内容来更新用户界面；下一步是打开一个流，读取用户在对话框中选择的指定文件内容。打开`fileOperations.py`并修改它，使其看起来像清单 5-16 所示。

**清单 5-16.** `处理从磁盘的物理读取`

```python
from System import *
from System.Windows.Forms import *
from System.Windows import *
from System.IO import *

class fileOperations:
    "包含 NotQuitePad 的文件系统操作。"

    def New(self):
        "在 NotQuitePad 中创建一个新文件。"
        pass

    def Open(self):
        "处理打开对话框窗口。"
        dialog = OpenFileDialog()
        dialog.Title = "打开"
        if dialog.ShowDialog() == DialogResult.OK:
            contents = self._OpenFileFromDisk(dialog.FileName)
            return contents

    def _OpenFileFromDisk(self, fileName):
        "打开到文件系统的连接。"
        file = File.OpenText(fileName)
        data = file.ReadToEnd().ToString()
        file.Close()
        return data

    def Save(self):
        "处理保存对话框窗口。"
        pass

    def _WriteFileToDisk(self, fileName, fileContents):
        "执行保存方法后，将文件和内容写入所需位置。"
        pass
```

**提示** 如果你有任何 Python 编程经验，你可能已经注意到 .NET 打开文件的方法与 Python 的方法惊人地相似。你可以在`_OpenFileFromDisk`方法中替换以下 Python 代码，并得到完全相同的结果。从技术上讲，.NET 会根据内容中的任何不可打印字符（如换行符）为你应用一些格式，但访问文件内容的最终结果对于相同数量的代码来说是相同的。

```python
file = open(fileName)
data = file.read()
file.close()
return data
```

如果需要，你可以在 IronPython 中任何地方使用传统的 Python 方法来执行几乎任何任务。但你可能发现，这样做时，你需要编写更多代码来执行基本的样板操作（想想在屏幕上创建窗体、制作功能菜单栏等）。

这正是之前关于将文件打开代码与对话框代码分离的“实践出真知”的证明。现在工作负载被干净利落地划分了；`Open`方法处理对话框窗口本身，并调用`_OpenFileFromDisk`来完成繁重的工作，并将所需文件的内容发送回用户界面代码。如果所有内容都混杂在界面窗体代码中，你可以想象事情会变得多么臃肿，即使我们为这个设计在记事本级别的程序引入了有限的功能。希望你已经从易于维护的角度看到了这一点。

这段代码是我们首次在 .NET 中低层次接触`System.IO`命名空间。这个命名空间暴露了许多专门处理文件系统的功能。该命名空间中的`File.OpenText()`方法负责打开到磁盘上文件的连接，而`.ReadToEnd()`则以单向方式读取该文件的全部内容，直到遇到 EOF（文件结束）标记。`File`类还暴露了其他用于从文件中读取单行或单个字节的方法。我们调用`.ToString()`方法将流内容转换为文本框能够正确显示的数据类型。

**注意** 文件系统的连接是昂贵的资源。如果你打开了它们，请确保关闭它们！这同样适用于数据库连接等资源。没有什么比使用完连接后不关闭它们更能快速扼杀数据库性能（以及随之而来的应用程序性能）的了。

我们将在本书中介绍正确的关闭和释放模式，但最好的建议是我父母常对我说的：“关上门！我们不是在给整个社区供暖。”

![Image 50](img/index-129_1.png)

如果你现在运行应用程序，点击“文件”，然后选择“打开”，再从你的驱动器中选择一个文本文件（这里用 IronPython 源代码文件效果很好）。我打开了这个特定文件的源代码，屏幕显示如图 5-14 所示。

**图 5-14.** `有了文件流代码，“打开”功能就能正常工作了。`

**我甚至无法保存自己**

在编写了从磁盘打开文本文件并处理流的 IronPython 代码后，我们现在已经掌握了足够的知识来编写将文本保存回磁盘的代码。但我们还需要考虑一些额外的问题；一个很好的例子就是回答这个问题：“如果目标文件已存在，我们是取消还是覆盖目标文件？”我们要做的是询问用户是否希望覆盖现有文件（如果确实存在的话）；如果用户同意，我们将清除原有内容并用新内容替换。如果用户选择不覆盖，我们将不会追加任何内容；只是停留在对话框窗口。

■**注意** 根据用户输入，我们实际上只有两个选择：(1) 如果用户取消，则不做任何操作；(2) 如果用户选择保存，则用新内容覆盖整个文件。你总是可以追加到文件中，也就是说可以在现有文件末尾添加额外文本。但这种行为与记事本的操作方式不符，也违背了典型最终用户对此类操作的预期，因此我们只采用这两个主要选择。

第 5 章 ■ 与 CLR 混合交融

**107**

值得庆幸的是，.NET 框架的开发人员非常友好地遵循了通用的命名约定；之前我们使用 `OpenFileDialog` 来浏览文件系统并选择文件，现在我们将使用 `SaveFileDialog` 来执行相反的操作，将文件保存回磁盘。

在我们这边，我们将坚持自己的约定，将写入磁盘的物理任务与查找保存位置的交互任务分离开来。

■**注意** 我想你会喜欢接下来这部分内容有多么简单。这正是那种一开始的良好设计会在后续带来巨大回报的时刻之一。

首先，打开 `fileOperations.py`，并将清单 5-17 中的代码添加到 `Save` 方法中。这段代码看起来应该很熟悉；它本质上与我们之前在 `Open` 方法中所做的相同，只是稍作修改以保存文件而非打开文件。

**清单 5-17.** *在 `fileOperations.py` 中设置保存文件对话框*

```python
def Save(self, fileContents):
    "处理保存对话框窗口。"
    dialog = SaveFileDialog()
    dialog.Title = "另存为"
    if dialog.ShowDialog() == DialogResult.OK:
        pass
```

现在返回 `NotQuitePad.py` 的设计视图，点击“文件”菜单选项，然后双击“另存为”。与“打开”选项一样，IronPython Studio 会创建一个方法签名来处理该选项的点击事件。我们需要创建一个 `fileOperations` 类的实例，并调用 `Save` 方法，将文本框的内容作为参数传递（清单 5-18）。

**清单 5-18.** *从用户界面调用保存文件对话框*

```python
def _saveAsToolStripMenuItem_Click(self, sender, e):
    saveDialog = fileOperations()
    saveDialog.Save(self._txtUserText.Text)
```

运行应用程序，试试“另存为”菜单选项。与“打开”菜单选项一样，在流程的这个阶段，我们还没有将所有部分连接起来，因此，虽然对话框菜单会显示，但它还不会保存文件（图 5-15）。你可以随意输入一些文本，并尝试将其保存到磁盘；你会发现没有错误，但文件并没有被保存。我们现在就来解决这个问题。

![图片 51](img/index-131_1.png)

**108**

第 5 章 ■ 与 CLR 混合交融

**图 5-15.** *历史重演；在我们把 UI 连接到业务层之前，这只是一个摆设。*

打开 `fileOperations.py`，并将其修改为清单 5-19 所示。保存文件的代码再次与我们打开文件时所做的几乎相同。

**清单 5-19.** *实现了另存为功能的 `fileOperations.py`*

```python
from System import *
from System.Windows.Forms import *
from System.Windows import *
from System.IO import *

class fileOperations:
    "包含 NotQuitePad 的文件系统操作。"

    def New(self):
        "在 NotQuitePad 中创建一个新文件。"
        pass

    def Open(self):
        "处理“打开”对话框窗口。"
        dialog = OpenFileDialog()
        dialog.Title = "打开"
        if dialog.ShowDialog() == DialogResult.OK:
            contents = self._OpenFileFromDisk(dialog.FileName)
            return contents

    def _OpenFileFromDisk(self, fileName):
        "打开与文件系统的连接。"
        file = File.OpenText(fileName)
        data = file.ReadToEnd().ToString()
        file.Close()
        return data

    def Save(self, fileContents):
        "处理“保存”对话框窗口。"
        dialog = SaveFileDialog()
        dialog.Title = "另存为"
        if dialog.ShowDialog() == DialogResult.OK:
            self._WriteFileToDisk(dialog.FileName, fileContents)

    def _WriteFileToDisk(self, fileName, fileContents):
        "执行保存方法后，将文件及其内容写入目标位置。"
        file = File.CreateText(fileName)
        file.Write(fileContents)
        file.Close()
```

这里发生的是，我们使用一个名为 `file` 的 `StreamWriter` 对象将文本框的内容写回文件系统，并确保在最后调用 `.Close()` 方法来清理资源。按 F5 再次运行应用程序，创建一个文档，然后验证“另存为”和“打开”功能是否按预期工作（图 5-16）。

![图 52](img/index-133_1.png)

![图 53](img/index-133_2.png)

**110**

第 5 章 ■ 与 CLR 混合与交融

**图 5-16.** *“另存为”功能正常工作；我打开了一个用 NotQuitePad 创建的文件。*

**打印，拜托**

我们的用户被宠坏了；他们实际上喜欢*打印*他们创建的文档。我想我们可以满足他们这一次。首先，让我们转到主 `NotQuitePad` 窗体的设计视图，并在下拉菜单中添加一个“打印”选项。

第 5 章 ■ 与 CLR 混合与交融

**111**

单击“文件”选项打开菜单，您会看到一个空白框，其中包含“退出”选项下方的文本“在此处键入”。在该框中，键入**打印**，然后按 Enter。“打印”选项将被添加到菜单中，但它位于底部，这不是用户期望找到它的位置。因此，左键单击并将其拖到“另存为”和“退出”之间。接下来，双击该“打印”选项，以便我们可以为其连接一些功能。

IDE 会忠实地为您创建一个代码片段供您开始使用，我们在清单 5-20 中对其进行了修改，以调用我们的 `fileOperations` 类，并使用一个我们将很快创建的 `.Print()` 方法，该方法接受我们的文本框文本作为参数。

**清单 5-20.** *“打印”选项菜单点击的代码*

```python
@accepts(Self(), System.Object, System.EventArgs)
@returns(None)
def _printToolStripMenuItem_Click(self, sender, e):
    printDialog = fileOperations()
    printDialog.Print(self._txtUserText.Text)
```

打开 `fileOperations` 类。为了打印文档，我们将使用 .NET 提供的另一种对话框，称为 `PrintDialog`。它的工作方式与我们目前使用的对话框非常相似。让我们看一个完整的实现并分解代码（清单 5-21）。

**清单 5-21.** *调用打印对话框*

```python
def Print(self, fileContents):
    "处理“打印”对话框窗口。"
    dialog = PrintDialog()
    if dialog.ShowDialog() == DialogResult.OK:
        doc = PrintDocument()
        dialog.Document = doc
        self._PrintDocument(doc, fileContents)

def _PrintDocument(self, printDocument, fileContents):
    "将文档发送到选定的打印设备。"
    printDocument.Print()
```

*PrintDialog* 期望向其传递一个 *PrintDocument* 对象，我们将其定义为 *doc*。该文档被传递给我们的私有 *_PrintDocument* 处理程序，该处理程序负责与文档实际打印相关的任何任务（图 5-17）。

![图 54](img/index-135_1.png)

**112**

第 5 章 ■ 与 CLR 混合与交融

**图 5-17.** *运行中的打印对话框*

**一点面向对象编程**

我们还有一个菜单选项没有触及，即“新建”选项，它用于创建一个新文档。我们可以通过多种方式实现这一点，包括盲目地删除主文本框中的任何文本，这确实不是最优雅的方式。更好、更灵活的方法是创建一个代表我们文档的类，并公开一些方法，让调用代码了解文档工作流的状态。

在项目的 *business* 文件夹中，创建一个名为 *document.py* 的新类。为了跟踪文档自保存以来（如果已保存过）是否被修改，我们将创建两个方法：*IsDirty()* 和 *SetDirty()*。这些方法将允许我们在需要决定向用户显示什么内容时，快速检查文档的状态（清单 5-22）。

**清单 5-22.** *文档类的实现*

```python
from System import *

class document:

    "表示 NotQuitePad 中的一个文档。"
```