# NotQuitePad

```python
self.ClientSize = System.Drawing.Size(284, 264)
self.Controls.Add(self._txtUserText)
self.Name = 'NotQuitePad'
self.Text = 'NotQuitePad'
self.Load += self._NotQuitePad_Load
self.Resize += self._ResizeInputBox
self.ResumeLayout(False)
self.PerformLayout()
```

```python
@accepts(Self(), System.Object, System.EventArgs)
@returns(None)
def _NotQuitePad_Load(self, sender, e):
    self._ResizeInputBox(sender, e)
```

```python
def _ResizeInputBox(self, sender, e):
    self._txtUserText.Size = self.Size
    self._txtUserText.Location = Point(0,0)
```

**警告** 如果你眼尖，可能会注意到两件事：(1) 我们没有为菜单预留空间；(2) 当我们在 `_NotQuitePad_Load` 方法中调用 `_ResizeInputBox` 时，并没有像方法签名所要求的那样传递 `self`。关于第一点，没有为这个元素预留空间并不重要，因为我们还不知道它会有多大，而且调整我们的起始 `Point` 值是一件微不足道的事情。关于方法签名（第二点），请记住 `self` 是隐式传递的，会自动添加。

为了证明这一点，请在调用 `_ResizeInputBox` 时，在 `sender` 之前添加 `self`，然后运行应用程序。IronPython 会告诉你多提供了一个参数。

![Image 43](img/index-114_1.png)

![Image 44](img/index-114_2.png)

## 第 5 章 ■ 与 CLR 混合与交融

**图 5-9.** *这是我们为应用程序指定的行为。*

### 不良实践

尽管应用程序运行正常，但我们却打破了自己设定的一条规则：我们将代码直接塞进了窗体本身。如果你没有注意到我们在这样做，那你并不孤单；当你快速推进工作或处理不熟悉的任务，且注意力没有放在代码的整体组织上时，这些坏习惯很容易悄然滋生。如果你确实注意到了，我希望你主动去纠正它！我们其他人会在继续前进之前清理这个烂摊子。

在 IDE 中，右键单击 `NotQuitePad` 项目（它显示为 `NotQuitePad` 解决方案中的第一个元素），然后依次单击“添加”和“新建文件夹”。将此文件夹命名为 `business` 并按 Enter 键。右键单击 `business` 文件夹，然后依次单击“添加”和“新建项”。

我们想向项目中添加一个类，其中包含调整窗体大小的代码；我们尚不清楚应用程序未来会有怎样的发展，因此我们将这个类命名为 `Interface.py`，以表明与用户界面相关的代码都包含在其中。

按 Enter 键，IronPython 将创建包含清单 5-7 中代码的文件。

**清单 5-7.** *我们全新的 Interface.py 类*

```python
class interface:
    "Description of class"
```

修改 `Interface.py` 文件，使你的代码看起来像清单 5-8 所示。如果你愿意，可以随意重写**文档字符串**；我建议你这样做。

**清单 5-8.** *更新后的 Interface.py*

```python
from System import *
from System.Windows.Forms import *
from System.Drawing import *

class interface:
    "与 NotQuitePad 用户界面逻辑相关的代码"

    def MoveInputBox(self, box):
        "将对象的位置更改为原点（点 0, 0）"
        box.Location = Point(0, 0)

    def ResizeInputBox(self, box, windowSize):
        "将对象的大小调整为与另一个对象相同"
        box.Size = windowSize
```

**注意** *文档字符串*本质上是一种代码文档类型。在本书前面，我们介绍了 IronPython 中的 `help` 函数，你可以用它来获取关于如何使用某段代码的信息；任何提供了文档字符串的代码块，当用户调用该代码的 `help` 信息时，都会显示该字符串。

值得指出的是，根据定义，我们对代码做出了一些隐式的设计决策，需要逐一审视。首先，由于我们将使用 .NET 框架提供的一些功能，因此我们首先导入了相关模块。我们如何知道需要哪些模块？最佳信息来源是微软开发者网络网站 http://msdn.microsoft.com/en-us/，该网站精确详细地提供了框架中的每个方法、命名空间和参数。

请将其加入书签，并将其视为你深入框架核心的救命稻草。

我们创建了两个方法：`MoveInputBox` 和 `ResizeInputBox`。请注意，这些是描述性很强的名称，能清晰地表明各自的功能。但根据其命名约定，我们将它们与特定用途（即调整特定类型对象的大小）绑定在一起。或者，我们也可以给它们起更通用的名称，例如 `MoveBox` 或 `ResizeBox`。值得注意的是，在你习惯构建和使用应用程序编程接口（API）之前，诸如此类的决策可能会非常微妙。随着经验的积累，你会逐渐培养出一种直觉，知道何时应该让方法具体化，何时应该保持其通用性。

`MoveInputBox` 方法接受一个名为 `box` 的对象作为参数。该方法的唯一目的是设置对象的 `Location` 参数。在 IronPython 中，每个对象都是**按引用传递**，而非按值传递，因此此更改会反映回调用方法中，文本框会立即被放置在原点，即窗体中的点 (0,0)。

**注意** 在编程术语中，对象可以按引用或按值传递。因此，如果我按引用传递一个对象，当程序执行返回到我时，原始对象可能已被修改。如果我按值传递一个对象，则原始对象完全保持不变。

同样，`ResizeInputBox` 接受一个名为 `box` 的对象作为参数，但此外它还接受一个名为 `windowSize` 的参数。此参数将保存窗体本身的 `Size` 参数值；该方法的唯一目的是将文本框的大小设置为该 `Size` 值。如果你还记得 IronPython 是按引用传递对象的，那么应该很明显，这种大小的更改会立即反映回我们的窗体上。

**提示** 现在是提及应用程序开发中一个非常重要的概念的好时机：*重构*。重构是在不改变程序功能或外观的情况下清理程序底层结构的实践；如果你正在重构一个应用程序，你不应该添加一个花哨的新功能。这有点像清理房间，目的是为了购买新家具。房间越干净，就越容易添加你心仪已久的那张时髦沙发。

从技术上讲，我们可以重构我们的代码并进行一些底层清理；单一职责原则指出，一个类应该只有一个引起变化的原因。我们的 `interface` 类从技术上讲有两个变化原因：(1) 设置文本框的位置和 (2) 调整其大小。我们可以将这个类重构为两个类，一个负责在窗体上移动对象，另一个负责调整对象大小。

现在我们已经设计了代码，是时候连接接口了，以便我们的代码可以在程序的事件循环期间被正确调用。我们应该做的第一件事是删除任何现有的调整大小代码，将应用程序恢复到清单 5-9 的状态。我们希望消除现有的调整大小代码以减少潜在错误，而且稍后它也会变得过时，因为我们已经决定采用更好的方法来实现相同的结果。

**注意** 并不总是需要像这样“彻底清理”你的代码；事实上，很多时候这并不实际。然而，我们在这个特定文件中没有做太多改动，所以这是一个相当容易的修订。

**清单 5-9.** *恢复到初始状态的 NotQuitePad.py*

```python
import System
from System.Windows.Forms import *
from System.ComponentModel import *
from System.Drawing import *
from clr import *

class NotQuitePad: # 命名空间
    class NotQuitePad(System.Windows.Forms.Form):
        """type(_txtUserText) == System.Windows.Forms.TextBox"""
        __slots__ = ['_txtUserText']

        def __init__(self):
            self.InitializeComponent()

        @accepts(Self(), bool)
        @returns(None)
```

```python
def Dispose(self, disposing):
    super(type(self), self).Dispose(disposing)

@returns(None)
def InitializeComponent(self):
    self._txtUserText = System.Windows.Forms.TextBox()
    self.SuspendLayout()
```