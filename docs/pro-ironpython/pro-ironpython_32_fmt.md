# 文档的属性

`_isDirty = False`

`_contents = String.Empty`

## 第 5 章 ■ 与 CLR 的混合与交融

**113**

```python
def IsDirty(self):
    "获取文档自修改后是否已被保存。"
    return self._isDirty

def SetDirty(self, value):
    "设置文档自修改后是否已被保存。"
    self._isDirty = value
```

■**注意** 目前，我们只打算将文档状态检查代码连接到“新建”菜单选项。

在设计视图中再次打开主 *NotQuitePad* 窗体，并像之前一样双击“新建”菜单选项来创建点击存根。出于应用程序设计的考虑，我们应该遵循迄今为止所采用的设计模式，尽可能将代码从界面中剥离出来，以免用户界面（UI）承担过多的决策负担。修改点击方法，如清单 5-23 所示。

**清单 5-23.** *处理“新建”菜单选项*

```python
@accepts(Self(), System.Object, System.EventArgs)
@returns(None)
def _newToolStripMenuItem_Click(self, sender, e):
    newDocument = fileOperations()
    if newDocument.New() == True:
        self._txtUserText.Text = String.Empty
    else:
        newDocument.Save(self._txtUserText.Text)
        self._txtUserText.Text = String.Empty
```

通过向下调用 `fileOperations` 类，UI 永远不需要知道（也不会知道）文档的 `_isDirty` 标志是否设置为 `True`。它只知道如何基于更底层的抽象决策树来处理内容。我们在这里所做的是，如果 `.New()` 方法返回 `True`，则完全清除文本框。这表明文件未被标记为脏，也不需要保存。否则，我们需要显示 `.Save()` 对话框，让用户选择是否保存其工作。

我们需要在 `fileOperations` 类中建立一个 `document` 对象，以便在整个应用程序中维护文档工作流状态。在 `fileOperations` 类的顶部，紧接在 `.New()` 方法下方，添加清单 5-24 中所示的行。

**114**

第 5 章 ■ 与 CLR 的混合与交融

**清单 5-24.** *为类创建一个文档对象以供使用*

```python
doc = document()
```

下一步是填充我们很久以前在 `fileOperations.py` 中创建的 `.New()` 方法。其实现如清单 5-25 所示。

**清单 5-25.** *在 fileOperations.py 中充实 New 命令*

```python
def New(self):
    "在 NotQuitePad 中创建一个新文件。"
    if self._CheckIfFileIsDirty() == True:
        msg = MessageBox.Show("是否保存对文件的更改？", "NotQuitePad", MessageBoxButtons.YesNo)
        if msg == DialogResult.Yes:
            return False
        else:
            return True
    else:
        return True

def _CheckIfFileIsDirty(self):
    "调用文档类以查明文档是否已被标记为脏并需要保存。"
    return self.doc.IsDirty()
```

首先值得注意的是私有方法 `_CheckIfFileIsDirty()`，它向下调用 `document` 类以查明文档是否被标记为脏。我们特别希望将这类功能保留在 `.New()` 方法*之外*；最好将与文档工作流检查相关的任何功能分开保存，以防将来发生变化。当点击“新建”菜单选项时，会调用 `.New()` 方法。

它会立即检查文档是否已被标记为脏，如果是，则创建一个 `MessageBox` 对象，询问用户是否要保存对文件的更改。如果是，代码向 UI 返回 `False`，以指示该方法确定文件尚未准备好保存，并且用户希望保存它。如果文件一开始就不是脏的，该方法返回 `True`，以指示可以清除文本框的内容。

■**注意** `MessageBox.Show()` 方法有多个不同的重载，它们公开了不同的选项。在本例中，我们使用的是带有参数 `(String, String, MessageBoxButtons)` 的重载。有关更多信息，请参阅 http://msdn.microsoft.com/en-us/library/system.windows.forms.messagebox.show.aspx。

第 5 章 ■ 与 CLR 的混合与交融

**115**

接下来，我们需要一种方法来告诉文档类，我们的文档应被标记为脏。为此，在设计视图中打开主窗体，然后双击文本框。这应该会创建一个名为 `_txtUserText_TextChanged()` 的存根。每当文本框的内容发生变化时，就会触发此事件；我们将调用我们的 `fileOperations.py` 类，以便 UI 保持对文档代码的无知（清单 5-26）。

**清单 5-26.** *TextChanged 事件调用 fileOperations 类*

```python
@accepts(Self(), System.Object, System.EventArgs)
@returns(None)
def _txtUserText_TextChanged(self, sender, e):
    file.SetDirty(True)
```

接下来，我们需要在 `fileOperations.py` 中实现 `.SetDirty()` 方法（清单 5-27）。

**清单 5-27.** *在 fileOperations.py 中的 SetDirty 实现*

```python
def SetDirty(self, value):
    "调用文档类以设置文档的脏属性。"
    self.doc.SetDirty(value)
```

此过程的最后一步是修改 UI 代码，以便 `fileOperations` 类知道在成功创建新文档后将 Dirty 标志设置为 `False`（清单 5-28）。

**清单 5-28.** *让 UI 知道传递文档不再为脏的信息*

```python
@accepts(Self(), System.Object, System.EventArgs)
@returns(None)
def _newToolStripMenuItem_Click(self, sender, e):
    newDocument = fileOperations()
    if newDocument.New() == True:
        self._txtUserText.Text = String.Empty
    else:
        newDocument.Save(self._txtUserText.Text)
        self._txtUserText.Text = String.Empty
    newDocument.SetDirty(false)
```

**116**

第 5 章 ■ 与 CLR 的混合与交融

## 退出策略

你已经完成了让记事本基本版本运行的所有艰苦工作；幸运的是，让它关闭要简单得多。尽管将退出应用程序的代码放入 UI 中很诱人，因为它非常简短，但我们应该坚持我们的设计模式，并将其移动到一个抽象的位置。这段代码的最佳归宿是在本章前面创建的 `Interface.py` 文件中，与其他 UI 代码放在一起。将清单 5-29 所示的方法添加到该文件中。

**清单 5-29.** *退出应用程序*

```python
def AppExit(self):
    "退出当前应用程序"
    Application.Exit()
```

现在，我们可以从主窗体下拉菜单中的“退出”命令调用此方法（清单 5-30）。

**清单 5-30.** *在 interface 类中调用自定义退出代码*

```python
def AppExit(self):
    ui = interface()
    ui.AppExit()
```

■**注意** 此应用程序退出代码是添加 `.IsDirty()` 检查以方便用户的绝佳候选。

## 美化

NotQuitePad 收尾工作的最后步骤之一是提供更美观的字体。在设计视图中打开主窗体，然后单击文本框。将字体设置为 Lucinda Console，大小为 10（如果你的机器上有该字体）；如果没有，请选择你喜欢的字体。

接下来，我们需要设置垂直滚动条，以便当文本对于显示窗口来说太大时出现滚动条，因此将 `Scrollbars` 属性滚动到 `Vertical`。

回想一下，在我们的 `interface` 代码中，我们将文本框的宽度和高度设置为与窗体相同。现在的问题是，我们看不到滚动条（请随时快速运行应用程序自行查看）。让我们打开 `Interface.py` 文件，对调整大小的代码进行一些调整，以容纳滚动条（清单 5-31，图 5-18）。

![Image 55](img/index-140_1.png)

第 5 章 ■ 与 CLR 的混合与交融

**117**

**清单 5-31.** 为滚动条留出空间

```python
def ResizeInputBox(self, box, windowSize):
    """将对象的大小调整为等于另一个对象的大小"""
    windowSize.Height = windowSize.Height - 60
    windowSize.Width = windowSize.Width – 15
    box.Size = windowSize
```

**图 5-18.** 并排比较

**项目回顾**

好吧，希望这不会太痛苦！开发 IronPython 应用程序实际上是直接且合乎逻辑的。既然我们已经有了一个功能性的应用程序，我们应该回顾一下本章前面的计划需求，看看我们做得如何。

1.  应用程序应包含一个单一窗体。**完成**。
2.  应用程序应能够对文件系统执行 CRUD 操作。**完成**。
3.  应用程序应能处理纯文本文档。**完成**。
4.  应用程序应使用纯 IronPython 编写；不允许使用其他语言！**完成**。
5.  应用程序应能够打印文档。**完成**。
6.  应用程序应尽可能像记事本一样运行，尽管它不需要实现原始程序的每一个方面。**完成**。

**118**

第 5 章 ■ 与 CLR 的混合与交融

尽管我们没有实现记事本的每一个功能，但我们确实成功地满足了本章开始时为自己设定的要求，并且该应用程序足够稳定，可以进行一些初步测试。

**总结**

从设计模式到具体实现，我们在一个章节内从空项目走到了基本文本编辑器。我们研究了面向对象编程的概念，编写了将来可以轻松扩展的代码，并了解了 IronPython 如何连接到 .NET 框架以扩展 Python 和 .NET 本身的功能。

第 6 章

高级开发

*“添加一个功能的成本不仅仅是编写它所花费的时间。成本还包括为未来的扩展增加了一个障碍。诀窍在于选择那些不会相互冲突的功能。”*

— 约翰·卡马克

**到**目前为止，我们已经构建了相当线性的应用程序，这些应用程序并非真正的基于组件。尽管我们在设计时考虑到了未来的维护，但我们并没有考虑到以后可能希望在相关（或完全不同）的应用程序中重用我们应用程序的某些部分。如果我们不研究如何在 IronPython 中进行这种开发，那将是对我们自己的一种亏待。

> **注意** 本章的主要焦点是与 C#（.NET 家族中的另一种语言）进行交互。我们将研究如何使用 IronPython 作为插件架构来扩展应用程序，并且一些 C# 语法相当高级。不要太纠结于 C#；按照说明，完全按照代码所示输入即可。这里重要的是研究像 C# 这样的静态类型语言如何与像 IronPython 这样的动态类型语言进行交互。另一方面，如果你熟悉 C#（或者你想学习它），那么希望这能向你介绍一些（我认为）非常酷的概念。

**用于乐趣和利润的基类（又名“底部的乐高积木并不真正存在”）**

面向对象软件开发的一个便利之处是多态性，我们在本书前面简要介绍过。*多态性*，用最简单的术语来说，是一种类型的对象能够无缝地替代另一种类型的对象的能力。在 IronPython 中，这种功能很容易实现；实际上，大多数现代语言都支持这一点。然而，动态语言和 **119**

**120**

第 6 章 ■ 高级开发

静态语言之间的区别在于实际实现方式。动态语言根据类中存在的方法隐式地执行多态操作，而静态语言需要显式的类型信息，并且需要抽象基类实现或接口实现。

呼！这读起来像看立体声音响说明书一样令人费解，不是吗？一点代码可能有助于澄清问题。让我们从 C# 开始，这样我们可以看到静态类型语言如何处理多态性（我保证绕道 C# 是暂时的，但很有用；我们将在下一章回到纯 IronPython）。暂时假设对于我们当前的应用程序，我们需要实现一个代表人类的基本对象（我们可以更深入，从“生物”开始，但这足以满足我们的目的）。在 C# 中，我们有几种方法可以做到这一点。一种方法是通过**抽象基类**。任何子类，为了正确编译，都必须继承并完全实现基类的成员。

> **注意** *抽象基类* 是一个不能被实例化的类，仅用于其他类继承，因此称为 *抽象*。它通常作为需要实现一些公共方法的各种子类的起点。

让我们打开 Visual Studio 或免费的 Microsoft Visual C# 2008 Express Edition。我们将创建一个控制台应用程序，但使用 C#（图 6-1）。在“文件”➤“新建项目”下，选择“控制台应用程序”。将此应用程序命名为。为了将我们的项目放在一起，我将其放在 `C:\Python` 目录中。如果你愿意，可以将其放在其他位置；这不会造成任何影响。在继续之前保存项目。

创建项目后，您将看到一个类似于图 6-2 的屏幕。虽然我不期望你懂 C#，但应该突出的是，应用程序文件结构和代码本身都与我们用 IronPython 编写的程序结构非常相似。创建的初始 C# 文件添加了一些对 .NET 命名空间的引用，并定义了一个类和一个带有一些参数的方法。语法上有所不同，但底层任务是相同的。

![Image 56](img/index-144_1.png)

![Image 57](img/index-144_2.png)

第 6 章 ■ 高级开发

**121**

**图 6-1.** 创建一个 C# 控制台应用程序

**图 6-2.** Visual Studio 为我们创建了一个基本结构。

![Image 58](img/index-145_1.png)

**122**

第 6 章 ■ 高级开发

尽管 Visual Studio 好心地为我们创建了一些代码，但我们还是要从创建一个新文件开始。在解决方案资源管理器中右键单击 `AbstractBase` 项目，单击“添加”，然后单击“类”。这将打开一个用于向项目添加新类文件的窗口。将其命名为 `humanBeing.cs` 并单击“添加”（图 6-3）。

**图 6-3.** 将 `humanBeing.cs` 文件添加到项目中

像往常一样，Visual Studio 会做一些准备工作，并在文件中提供一些骨架代码。您可以完全清除该代码，并将其替换为清单 6-1。

> **提示** C# 在语法方面非常非常挑剔。这不是坏事；这只是要求你的语言非常明确。如果在输入此代码后发现错误，请确保所有分号相对于括号的位置正确，正确的内容已大写，等等。但是，它*不*关心缩进。

第 6 章 ■ 高级开发

**123**

**清单 6-1.** 一个示例 `humanBeing.cs` C# 人类抽象基类

```csharp
using System;

namespace AbstractBase
{
    abstract class humanBeing
    {
        public string name { get; private set; }
        public DateTime? dateOfBirth { get; private set; }

        public void SetName(string _name)
        {
            if (String.IsNullOrEmpty(_name)) { throw new Exception("名称不能为空。"); }
            name = _name;
        }

        public void SetDateOfBirth(DateTime? _dateOfBirth)
        {
            if (!_dateOfBirth.HasValue) { throw new Exception("出生日期不能为空。"); }
            dateOfBirth = _dateOfBirth;
        }

        public abstract void Initialize();
        public abstract void CleanUp();
        public new abstract string ToString();
    }
}
```

这比我们习惯看到的打字要多得多。事实上，作为一种静态类型语言，C# 确实需要相当多的阐述才能正常运行。有些人对此深信不疑，有些人则深恶痛绝。在接下来的几页中，有趣的是看到 C# 及其所有显式类型，如何与 IronPython 的自由奔放特性巧妙地交互。

**124**

第 6 章 ■ 高级开发

> **注意** 为什么在变量和类使用不同样式时，项目名称要大写？这实际上只是我个人习惯。变量和类使用所谓的*驼峰式大小写*，之所以这样命名，是因为首字母不大写，从而创建了一个看起来有一个或多个驼峰的单词。一个例子是 `calculateSalesTax`。我认为使用这种样式的项目名称看起来有点奇怪，所以我将首字母大写。

就上下文而言，我们编写的 `humanBeing` 基类为实体定义了几个属性：姓名和出生日期。我们将 `dateOfBirth` 设置为可为空，以便我们可以检查是否提供了有效值，这是 .NET 中的一个新特性。我们将**修改器**标记为私有，以便只能通过我们的公共方法修改属性。如果我们允许调用代码直接设置参数，这将阻止我们进行有效性检查和其他有用的任务。

**注意** `修改器` 是极客编程术语 `修改器` 和 `访问器` 的一半，它们的名称确实太酷了。`修改器` 允许您更改属性的值，而 `访问器` 允许您检索这些值。在我们的例子中，我们的访问器（“get”）是公共的，因为我们希望代码轻松访问这些变量，但修改器（“set”）是私有的，因此调用代码必须通过我们定义的渠道，这让我们可以进行一些控制。

我们定义了几个抽象方法来处理类的初始化和清理。我们做的最后一件事是重写 `.ToString()` 方法，以便子类需要实现它们自己的版本；我们必须使用 “new” 关键字来标识我们想要重写 .NET 提供的基本版本。

**提示** 如果你只从整本书中接受一条开发建议，请接受这一条：*始终*在你的自定义类中包含一个 `.ToString()` 重写方法。没有什么比使用别人的组件，对其调用 `.ToString()`，却只得到像 “MyClass.MethodName” 这样的东西而不是有用的输出更糟糕的了。此外，它对于调试目的非常有用，我们稍后会看到。MSDN 文档对此有如下说明：“当您创建自定义类或结构时，您应该重写 `ToString` 方法，以便向客户端代码提供有关您的类型的信息。”有关更多详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms173154(VS.80).aspx。

有了基类，我们可以创建一个类来实现该基类，方式与我们之前在 IronPython 中所做的非常相似。向项目添加一个新的类文件 `person.cs`，并输入清单 6-2 中的代码。确保删除 Visual Studio 最初为您提供的代码。

**清单 6-2.** 一个示例 `person.cs` C# 类，它实现了人类基类

```csharp
using System;
using System.Reflection;
using System.Text;

namespace AbstractBase
{
    class person : humanBeing
    {
        public override void Initialize()
        {
            SetName("Alan Harris");
            SetDateOfBirth(Convert.ToDateTime("1/1/2009"));
        }

        public override string ToString()
        {
            PropertyInfo[] p = GetType().GetProperties();
            StringBuilder sb = new StringBuilder();
            foreach (PropertyInfo pi in p)
            {
                sb.Append(pi.Name);
                sb.Append(": ");
                sb.Append(pi.GetValue(this, null));
                sb.Append("\r\n");
            }
            return sb.ToString();
        }

        public override void CleanUp()
        {
            // 在此处执行任何清理任务...
        }
    }
}
```

![Image 59](img/index-149_1.png)

最后一步实际上是调用 `person` 类的一个实例，看看我们得到什么输出。我们可以修改项目中的 `Program.cs` 文件，使其看起来像清单 6-3。完成后，按 F5 运行应用程序（图 6-4）。

**清单 6-3.** 在 `Program.cs` 中使用基类

```csharp
using System;

namespace AbstractBase
{
    class Program
    {
        static void Main(string[] args)
        {
            person p = new person();
            p.Initialize();
            Console.WriteLine(p.ToString());
            Console.ReadLine();
            p.CleanUp();
        }
    }
}
```

**提示** 注意在图 6-4 中，我们将此文件的命名空间更改为 `CSharpTestbed`，这与我们之前创建的类文件相匹配。如果不更改命名空间，您会发现 C# 会抱怨找不到 `person` 类。如果由于某种原因您不想更改命名空间，可以在 `Program.cs` 文件的顶部添加 `using CSharpTestbed;` 并保留命名空间不变。这与 IronPython 的 `import` 关键字非常相似，它告诉 C# 在特定位置查找代码。

**图 6-4.** 我们的调用类实现了基类。

不用担心 C# 中的语法或实现。这里重要的是 `person` 对象**可以替代它实现的基类**。清单 6-4 中的代码在 C# 中是完全有效的。创建一个名为 `accepts.cs` 的新类文件，并向其中添加清单 6-4 中的代码。

**清单 6-4.** 在 `accepts.cs` 中演示基类的多态性

```csharp
using System;

class accepts
{
    public string AcceptsTypes(humanBeing h)
    {
        return h.name;
    }
}
```

这段代码期望将一个 `humanBeing` 类型的对象传递给它。如果我们提供一个 `person` 对象会发生什么？修改 `Program.cs` 文件，使其看起来像清单 6-5 中的代码，然后按 F5 尝试一下。

**清单 6-5.** 将 `Person` 对象传递给 `accepts` 类

```csharp
person p = new person();
p.Initialize();
Console.WriteLine(p.ToString());
p.CleanUp();

accepts a = new accepts();
Console.WriteLine(a.AcceptsTypes(p));
Console.ReadLine();
```

尽管 `accepts` 类正在寻找一个 `humanBeing` 类型的对象，但我们能够替换一个 `person` 类型的对象，这是一个更具体的子类。执行清单 6-5 中的代码会呈现图 6-5 中的输出。

![Image 60](img/index-151_1.png)

**图 6-5.** 通过接受 `humanBeing` 的 “a” 对象打印名称。

注意我们必须来回传递多少信息，以及这些信息被多么严格地监管和检查。这一切都非常明确。IronPython 采取了不同的方法。让我们看一个类似的骨架结构，看看 IronPython 如何处理它。

您不需要创建新项目或清单 6-6 中的 IronPython 类文件；它们只是用于说明，最终结果将与您刚才在 C# 中所做的非常相似。只需跟随并比较 C# 的做法就足够了。

**清单 6-6.** 一个极简的 IronPython 基类

```python
from System import *

class humanBeing(object):
    "人类基类。"

    def SetName(self, _name):
        self.__name = _name

    def GetName(self):
        return self.__name

    def SetDateOfBirth(self, _dateOfBirth):
        self.__dateOfBirth = _dateOfBirth

    def GetDateOfBirth(self):
        return self.__dateOfBirth

    def Initialize(self):
        pass

    def CleanUp(self):
        pass

    def ToString(self):
        pass

    name = property(GetName, SetName)
    dateOfBirth = property(GetDateOfBirth, SetDateOfBirth)
```

现在，您可以在任何对其进行操作的代码中，用任何继承自 `humanBeing` 的类替换 `humanBeing`。首先，让我们看一个简单的 `person` 实现（清单 6-7）。

**清单 6-7.** 一个 `Person` 的实现

```python
from System import *
from humanBeing import *

class person(humanBeing):
    "一个继承自 humanBeing 的人"

    def Initialize(self):
        SetName("Alan Harris")
        SetDateOfBirth(Convert.ToDateTime("1/1/2009"))

    def ToString(self, p):
```