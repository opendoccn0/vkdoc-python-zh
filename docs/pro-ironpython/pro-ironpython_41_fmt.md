# Form1

```python
self.ClientSize = System.Drawing.Size(284, 264)
self.Controls.Add(self._btnDelete)
self.Controls.Add(self._txtDelEmployee)
self.Controls.Add(self._btnAdd)
self.Controls.Add(self._txtNewEmployee)
self.Controls.Add(self._btnSubmit)
self.Controls.Add(self._txtEmployeeID)
self.Name = 'Form1'
self.Text = 'Form1'
self.Load += self._Form1_Load
self.ResumeLayout(False)
self.PerformLayout()
```

```python
@accepts(Self(), System.Object, System.EventArgs)
@returns(None)
def _Form1_Load(self, sender, e):
    pass
```

```python
@accepts(Self(), System.Object, System.EventArgs)
@returns(None)
def _btnSubmit_Click(self, sender, e):
    employee = employeeBusiness()
    self._txtEmployeeID.Text = employee.GetEmployeeNameByID(self._txtEmployeeID.Text)
```

```python
@accepts(Self(), System.Object, System.EventArgs)
@returns(None)
def _btnAdd_Click(self, sender, e):
    employee = employeeBusiness()
    employee.InsertNewEmployee(self._txtNewEmployee.Text)
```

```python
@accepts(Self(), System.Object, System.EventArgs)
@returns(None)
def _btnDelete_Click(self, sender, e):
    employee = employeeBusiness()
    employee.DeleteEmployee(self._txtDelEmployee.Text)
```

## 第 7 章 数据操作

**清单 7-33.** 完整的业务层代码文件

```python
from employeeData import *

class employeeBusiness:
    "Employee 表的业务类。"

    def GetEmployeeNameByID(self, employeeID):
        emData = employeeData()
        return emData.GetEmployeeNameByID(employeeID)

    def InsertNewEmployee(self, employeeName):
        emData = employeeData()
        emData.InsertNewEmployee(employeeName)

    def DeleteEmployee(self, employeeID):
        emData = employeeData()
        emData.DeleteEmployee(employeeID)
```

**清单 7-34.** 完整的数据管理器代码文件

```python
import clr
clr.AddReference("System")
clr.AddReference("System.Data")

from System import *
from System.Data import *
from System.Data.SqlClient import *

class dataManager:
    "IronPython 测试应用程序的数据层管理器"

    def GetConnection(self):
        "获取一个新的 SqlConnection 对象"
        conn = SqlConnection("Data Source=ALAN-DEVPC\SQLEXPRESS;Integrated Security=True;Initial Catalog=IronPython;User Instance=False;Max Pool Size=100;Min Pool Size=5;Pooling=True")
        return conn

    def GetCommand(self, commandString, connection):
        "获取一个新的 SqlCommand 对象"
        comm = SqlCommand(commandString, connection)
        return comm
```

**清单 7-35.** 完整的员工数据代码文件

```python
import clr
clr.AddReference("System")
clr.AddReference("System.Data")

from System import *
from System.Data import *
from System.Data.SqlClient import *
from dataManager import *

class employeeData:
    "Employee 表的数据类。"

    def GetEmployeeNameByID(self, employeeID):
        result = String.Empty
        dm = dataManager()
        conn = dm.GetConnection()
        comm = dm.GetCommand("GetEmployeeNameByID", conn)
        comm.CommandType = CommandType.StoredProcedure
        try:
            conn.Open()
            comm.Parameters.AddWithValue("@employeeID", employeeID)
            reader = comm.ExecuteReader()
            if (reader.Read()):
                result = reader.GetString(0)
            reader.Close()
            conn.Close()
            return result
        except:
            conn.Close()
            if (conn.State == ConnectionState.Open):
                conn.Close()
            return result

    def InsertNewEmployee(self, employeeName):
        dm = dataManager()
        conn = dm.GetConnection()
        comm = dm.GetCommand("INSERT INTO Employee VALUES (1, @name, @birthDate, @hireDate)", conn)
        try:
            conn.Open()
            comm.Parameters.AddWithValue("@name", employeeName)
            comm.Parameters.AddWithValue("@birthDate", DateTime.Now.ToString())
            comm.Parameters.AddWithValue("@hireDate", DateTime.Now.ToString())
            comm.ExecuteNonQuery()
            conn.Close()
        except:
            conn.Close()
            if (conn.State == ConnectionState.Open):
                conn.Close()

    def DeleteEmployee(self, employeeID):
        dm = dataManager()
        conn = dm.GetConnection()
        comm = dm.GetCommand("DELETE FROM Employee WHERE employeeID = @employeeID", conn)
        try:
            conn.Open()
            comm.Parameters.AddWithValue("@employeeID", employeeName)
            comm.ExecuteNonQuery()
            conn.Close()
        except:
            conn.Close()
            if (conn.State == ConnectionState.Open):
                conn.Close()
```

**总结**

我们已经介绍了基本的 SQL 操作以及如何通过 IronPython 代码连接到 SQL Server，我们通过 RSS 源处理了 XML 并从头创建了一个文档，还处理了一个逗号分隔值文件。我们还探讨了如何构建高效的数据层，并创建了一个简单的 IronPython 数据层，以清晰地将表示层、业务层和数据层代码分离开来。

## 第 8 章 深陷网络

> “我计算过人类等待网页加载的总时间。这个时间足以抵消信息时代的所有生产力提升。有时我觉得网络是一个巨大的阴谋，目的是让像我这样的人远离正常社会。”
> —— 斯科特·亚当斯

很难否认，互联网的发明和传播具有里程碑式的意义，并且无疑是有史以来最重要的技术发展之一。它让人们能够以前所未有的速度进行沟通、开展商业交易和共享信息，其速度远超其诞生之初任何人的预测。在互联网的生命周期中，整个经济文化被创造又被摧毁。我们将探讨 IronPython 如何让我们快速、轻松地构建网站，在此过程中，你将看到我们迄今为止学到的所有知识如何同样有效地应用于 Web 开发和桌面开发。

### .NET、IIS 与通往今日之路

在过去的美好时光里（如果你喜欢戴着玫瑰色眼镜看问题的话），网页曾经是非常静态的实体。它们变化不大，为最终用户提供的交互极其有限，而且本质上，嗯，很丑。那时的网页和现在的网页主要都是使用 HTML（超文本标记语言）创建的。它在视觉上与我们上一章探讨的 XML 非常相似，都是使用标签来描述页面上的元素；不同之处在于，你的浏览器几乎能处理你扔给它的任何垃圾内容，而严格的 XML 则宽容度低得多。没有任何样式应用的 HTML 也极其平淡无奇（见图 8-1，清单 8-1）。

![Image 87](img/index-227_1.png)

**图 8-1.** *一个用 HTML 创建并在 Firefox 中查看的示例网页*

**清单 8-1.** *创建图 8-1 所示页面的 HTML*

```html
<html>
<head>
<title>一个示例 HTML 页面</title>
</head>
<body>
<h1>这是我页面的标题！</h1>
<h2>它并不是特别有趣。</h2>
<p>这是用于构建网页的语言。</p>
<!- - 这是一条注释。你不会在页面上看到它。 -- >
</body>
</html>
```

在同样那些过去的美好时光里，样式是直接应用于标记的，并且位于同一个文件中。虽然这确实允许对页面外观进行一定程度的控制，但它却造成了维护上的噩梦。当然，你可以创建一些独特且创新的样式，但即使只是简单地将页面上的某个字体大小改一下，也需要你修改使用该字体的每一个页面上的样式。就像一张坏掉的唱片，我多次提到保持代码分离的重要性；CSS（层叠样式表）的出现，尽管存在与之相关的问题，但在 Web 开发史上意义重大。CSS 允许 Web 开发者将标记与样式分离，使他们能够对单个样式表文件进行全站范围的更新，并在所有使用该样式表的页面上看到更新效果（见图 8-2，清单 8-2 和 8-3）。

![Image 88](img/index-228_1.png)

**图 8-2.** *应用了少量 CSS 的同一个网页*

**清单 8-2.** *修改后包含样式表链接的 HTML*

```html
<html>
<head>
<title>一个示例 HTML 页面</title>
<link href="styles.css" rel="stylesheet" type="text/css" />
</head>
<body>
<h1>这是我页面的标题！</h1>
<h2>它并不是特别有趣。</h2>
<p>这是用于构建网页的语言。</p>
<!- - 这是一条注释。你不会在页面上看到它。 -- >
</body>
</html>
```

**清单 8-3.** *我们创建的网页的 CSS*

```css
/* styles.css */
body { font-family: calibri; }
h1 { text-decoration: underline; font-style: italic; }
h2 { float: right; font-family: verdana; }
p { margin-left: 35px; border: 1px solid #000; width: 380px; }
```

> **提示** 如果你的计算机上由于某种原因没有安装 Internet 信息服务 (`IIS`)，我建议访问微软的 `IIS` 网站 `http://www.iis.net` 以下载和获取安装说明。它将允许你在 `.NET` 环境之外处理网页；否则，如果你尝试通过文件系统浏览，将看不到某些行为。

> **注意** CSS 存在哪些问题？在很长一段时间里，微软和网景公司陷入了一场浏览器大战。每个供应商都试图提供对方没有的功能，结果产生了专有的方法和代码，这些代码只能在一个浏览器中运行，而在另一个中则不行。简而言之，经过 10 多年的历史演变，CSS 是这场战争的牺牲品之一。截至本书撰写时，市场上没有一款浏览器能够精确支持 CSS 标准，Internet Explorer (`IE`) 有微软支持的条件标记语句，这样你可以编写在 `IE` 中显示但在 Firefox 或 Opera 中不显示的 CSS，等等。

这些并不是你作为开发者永远不会遇到的边缘问题。它们是日常的、“一线”的问题，人们为此写了整本书。如果你需要证据证明这些影响仍然存在，那么请访问 `http://www.htaccesstools.com/browser-check/`，看看你的浏览器向 Web 服务器发送了哪些信息。一个完美的例子是 Internet Explorer 7；如果你用 `IE7` 浏览这个页面，你会看到用户代理被报告为“Mozilla/4.0 (compatible; MSIE 7.0;)”，以及一些你系统配置特有的其他数据。这是浏览器战争的直接结果，当时一个浏览器会伪装成另一个浏览器。这确实是一个错综复杂的网络世界。

网页由 Web 服务器提供后交付给用户；用户的浏览器向服务器发出一个特殊格式的请求，请求特定的内容，服务器渲染该内容并将响应发送回用户。微软的旗舰 Web 服务器技术是 Internet 信息服务 (`IIS`) 平台。因此，微软投入了大量精力将 `.NET` 框架与 `IIS` 集成，这为开发者创造了一个相当强大的实体。由于微软将其 `.NET` 技术应用于其 `IIS` 服务器，你无需抛弃你的桌面开发知识；桌面开发和 Web 开发已成为关系并不疏远的表亲。

近年来，人们大力推动使 Web 应用程序在外观和感觉上更像桌面应用程序。Gmail、MapQuest、YouTube、MySpace 和 Facebook 只是高级 Web 应用程序的几个例子，它们提供的功能比仅仅几年前互联网的功能有了巨大的飞跃。它们是**服务器端**和**客户端代码**的混合体，有效地模糊了桌面软件和 Web 软件之间的界限。`.NET` 框架与 IronPython 和 `IIS` 结合，可用于创建功能强大且高级的 Web 应用程序，这些应用程序的行为类似于桌面应用程序，并且在某些情况下可以完成桌面应用程序难以完成的任务。它们还具有一些传统桌面应用程序所不具备的独特优势，使得维护变得轻而易举。

> **注意** *服务器端代码*是完全在服务器本身上执行的代码。你编写的 IronPython 代码将由 `IIS` 在服务器上执行；该执行的*结果*会被发送回用户。
>
> *客户端代码*则相反，它完全由客户端执行的代码。JavaScript 是最著名的客户端代码。JavaScript 由用户的浏览器执行，并且实际上也受到一些困扰 CSS 的浏览器战争效应的影响，即不同的浏览器支持 JavaScript 语言的自定义方法或片段。

如果你在 Windows 环境中待过一段时间，无疑会看到不时弹出的“自动更新”。实际情况是，微软开发人员正在为 Windows 操作系统修补代码，但你要想从这些补丁中受益，唯一的方法就是将代码下载到你的机器上，并将其应用到已有的文件中。如今技术已经相当先进，这一切通常都在后台为你完成。但问题依然存在：当微软的开发人员想要修复一个问题或提供一些新功能时，*最终用户必须执行额外的步骤才能从中受益*。这正是 Web 开发可以大放异彩的地方：如果我对 Web 应用程序中的代码或标记文件进行了更改，这些更改会立即对最终用户可见，并且无需他们进行额外操作。这应该被视为一件大事。

> **注意** 如果你自认为是“资历深厚”的开发人员，那么无疑你曾遇到过可怕的“DLL 地狱”。对于那些不熟悉这个概念的人来说，幸运的是，它发生在库彼此不兼容时，导致错误消息、不可预测的行为，或者一旦不同步，最终用户的功能完全丧失。当情况变得复杂时，诊断起来可能非常糟糕。Web 开发可以完全绕过这个问题，因为用户只能浏览到你提供给他们的内容，所以每个人在任何时候都应该看到相同的页面。事实上，这个问题是创建 `.NET` 程序集的主要动机之一。

### .ASPX 与你

网页通常具有`.htm`或`.html`的文件扩展名；你可能也见过`.php`、`.asp`、`.aspx`或其他各种扩展名。在`.NET`世界中，后台运行`.NET`代码的页面通常具有`.aspx`扩展名，这是对微软旧式网页`ASP`（即`Active Server Pages`）的致敬。

在`Visual Studio`中创建网站时，其过程与创建`Forms`应用程序非常相似。你仍然会有一个可以包含多个项目的解决方案，你仍然会有`.py`源代码文件，等等。你的大部分知识都可以顺利迁移到`Web`开发中，但会添加一些额外的细节。也许最好的入门方式是直接深入实践，所以我们要做的第一件事就是从微软获取示例项目，并在此基础上进行构建。

■**注意** 在我撰写本文时，还没有一套可用于`Visual Studio 2008`的`IronPython`项目模板。`CodePlex`网站表明这些模板将在未来的版本中提供。

但暂时我们还需要手动执行一些步骤。为简单起见，我们将使用微软提供的`IronPython for ASP .NET`示例项目；它是用`IronPython`进行`Web`开发的一个不错的起点。

你可以从`http://aspnet.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=17613`下载示例项目。你需要下载并解压“`ASP .NET WebForms IronPython Sample`”到你的桌面或任何方便的位置。打开`Visual Studio`，然后依次点击“文件”、“打开”、“网站”。导航到你解压项目文件的文件夹，并打开“`ironpython-webform-sample`”站点（见图 8-3）。

**图 8-3.** *在 Visual Studio 中打开一个网站*

![Image 90](img/index-232_1.png)

第 8 章 ■ 陷入 Web 之中

**209**

打开项目后，你将看到一个类似于图 8-4 的屏幕。在右侧的解决方案资源管理器中，注意已经存在各种文件夹和文件。双击`Default.aspx`打开该文件。将此文件中的标记与我们本章前面创建的`HTML`文件中的标记进行比较。你注意到哪些不同之处？

**图 8-4.** *项目初始外观，已打开 Default.aspx* 我特别想指出两件事：文件开头的`<%@ Page … %>`行以及出现在`<div>`标签之间的`<asp:Literal />`行。这些行是`.NET`特有的，并揭示了后台发生的一些情况。文件顶部`Page`指令的确切文本如清单 8-4 所示。

**清单 8-4.** *来自 Default.aspx 的 Page 指令*

```
<%@ Page Language="IronPython" CodeFile="Default.aspx.py" %>
```

一旦页面被渲染，你不会在页面的源代码中看到这行文本，也不会在页面上物理地看到它。这是一段“内联”代码，仅供服务器知晓和操作。它告诉服务器两件事：(1) 此页面中的任何服务器端代码都应作为`IronPython`处理（而不是`C#`、`VB .NET`或其他`.NET`语言）；(2) 此文件的`IronPython`代码可以在`Default.aspx.py`中找到。

**210**

第 8 章 ■ 陷入 Web 之中

■**注意** 代码隐藏文件是我将向你推崇的开发代码的方法。你实际上可以使用所谓的*内联方法*编写所有`IronPython`代码，这意味着`IronPython`代码和标记存储在同一个文件中，`IronPython`代码存储在结构特殊的`<script>`标签之间。

就个人而言，在大多数情况下我讨厌这种开发方法。我更喜欢将标记和代码分开。请注意，还有另一种方法，但我认为它不是更好的方法，我将使用代码隐藏风格。同样值得注意的是，微软也选择以这种方式构建他们的示例。

每个`*.aspx`页面至少会有一行位于`<% %>`括号内的代码，该行定义了`Page`元素、语言等。没有它，你就无法拥有一个功能正常的`*.aspx`页面。当我提到代码隐藏与内联时，我指的是将`IronPython`代码直接写在页面中，还是写在服务器上一个单独的`*.py`文件中。你可以混合使用这两种方式，在某些情况下这是一种合适的方法，但我强烈建议尽可能使用代码隐藏模型。

包含`Literal`控件的行如清单 8-5 所示。根据其对象类型，它有一些特殊的语法参数，我们接下来将介绍这些参数。

**清单 8-5.** *声明 Literal 控件的标记*

```
<asp:Literal ID="messageLiteral" runat="server" />
```

这个标签看起来有点像常规的`HTML`标签，但包含一些额外信息。首先，它带有前缀`asp`。这表示一个`ASP .NET`服务器控件，它与`HTML`标签不同；它在后台提供了额外的功能，以及样式信息和其他功能的挂钩。请注意，要使其正常工作，你*必须*在标签中包含`runat="server"`。如果此属性未正确设置，则代码甚至无法运行。

我们还定义了一个`ID`属性，并将其设置为"`messageLiteral`"。这唯一地标识了页面上的控件，以避免与任何其他控件冲突。因此，如果你有一个`ID`属性设置为`foo`的控件，则不能在同一个页面上有另一个`ID`为`foo`的控件。

现在是时候向你介绍`.NET Web`开发中一个可能一开始就让人困惑的方面了。按`F5`运行网站。如果你看到一条通知说调试未启用，请随意选择允许`Visual Studio`在`web.config`文件中启用调试的选项。页面的输出应类似于图 8-5。

![Image 91](img/index-234_1.png)

第 8 章 ■﻿ 陷入网络

**211**

**图 8-5.** *IronPython 网站应用程序的输出*

■**注意** 在示例中，我将使用`Mozilla Firefox`作为首选浏览器。除非另有说明，你使用`Internet Explorer`、`Opera`或其他浏览器都没有影响。你只会看到与示例图中略有不同的浏览器界面。

这段文本并不在页面的标记中。我们刚才只是看着它，页面上唯一存在的东西是一些结构标签（例如`divs`）和一个`Literal`控件。那么“`Hello Dynamic World!`”这段文本现在是如何出现的呢？查看此页面的源代码。在`Firefox`中，你可以按`Ctrl+U`；在`Internet Explorer`中，你可以右键单击页面并选择“查看源代码”。无论你使用哪种浏览器，你都应该看到与清单 8-6 非常相似的标记。

**清单 8-6.** *浏览器正在渲染的标记*

```
<!DOCTYPE html PUBLIC "- //W3C//DTD XHTML 1.0 Transitional//EN➥﻿

"http://www.w3.org/TR/xhtml1/DTD/xhtml1- transitional.dtd">

<html >

<head><title>

无标题页面

</title></head>
```

**212**

第 8 章 ■﻿ 陷入网络

```
<body>

<form name="form1" method="post" action="default.aspx" id="form1">

<div>

<input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE" value=➥

"/wEPDwUBMA9kFgICAw9kFgICAQ8WAh4EVGV4dAUUSGVsbG8gRHluYW1pYyBXb3JsZCF➥

kZC6yi9dXNE5UaiAWKDj0WcQXdRWj" />

</div>

<div>

Hello Dynamic World!

</div>

</form>

</body>

</html>
```

■**注意** 你的`ViewState`很可能并且将会与我的不同。这无需担心。

这实际上有很大的不同！`Literal`控件已被替换为文本“`Hello Dynamic World!`”，有一个名为"`__VIEWSTATE`"的隐藏输入标签，里面包含一堆乱七八糟的东西，并且`form`标签现在有了`method`和`action`属性。

发生了什么？

这就是服务器介入并施展其魔法的地方。在我们深入探讨`ViewState`之前，让我们先关闭浏览器并返回`Visual Studio`来结束我们的调试会话。打开`Default.aspx.py`；代码应该看起来像清单 8-7。

**清单 8-7.** *来自 Default.aspx.py 的代码*

```
def Page_Load(sender, e):

messageLiteral.Text = "Hello Dynamic World!"

pass
```

啊哈！一些 IronPython 代码正在后台运行。ASP .NET 页面生命周期定义了在不同时间发生的各种事件；在 `Page_Load` 事件期间执行了一些代码，这些代码将 `messageLiteral` 控件的 `Text` 属性更改为显示“Hello Dynamic World!”。这是由服务器处理的。服务器将适当的文本呈现给最终用户，因此最终用户看到的标记与开发者看到的完全不同。这很合理，但我们需要明确指出：ASP .NET 网页的标记通常包含技术上充当占位符元素的控件。你编写的 IronPython 代码可以显著且完全地改变最终用户看到的内容，以提供你所需的功能。

![Image 92](img/index-236_1.png)

## 第 8 章 ■ 陷入网络

**213**

让我们用我们自己的文本修改 `messageLiteral.Text` 属性，看看会发生什么。一旦你将代码修改为与清单 8-8 一致，再次运行应用程序（图 8-6）。

**清单 8-8.** *更新后的 Default.aspx.py 代码*

```python
def Page_Load(sender, e):
    messageLiteral.Text = "我们对代码隐藏文件做了一些修改；现在这个输出完全不一样了！"
    pass
```

**图 8-6.** *代码隐藏文件已被修改。*

### 视图的状态

根据定义，网页是无状态的。这意味着在向服务器的请求之间不存储任何信息。`ViewState` 旨在解决这个问题，并在请求之间保留页面的状态。清单 8-9 显示了我们渲染的页面中我的 `ViewState` 的样子。

**清单 8-9.** *来自图 8-5 页面的 ViewState 标签*

```html
<input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE" value=➥
"/wEPDwUBMA9kFgICAw9kFgICAQ8WAh4EVGV4dAUUSGVsbG8gRHluYW1pYyBXb3JsZCF➥
kZC6yi9dXNE5UaiAWKDj0WcQXdRWj" />
```

![Image 93](img/index-237_1.png)

**214**

第 8 章 ■ 陷入网络

这个标签是由 .NET 自动生成的，并且是页面本身的一个隐藏输入。你在查看页面时不会看到它，但可以在页面源代码中查看。如果你需要在请求之间持久化信息，你也可以在 `ViewState` 中存储和检索信息。

■**警告** 虽然页面控件的状态看起来像是加密的，但事实并非如此；它仅仅是经过*编码*的。

这意味着任何人都可以通过使用数量少得惊人的自定义代码或多种已有的用于解码 `ViewState` 并读取其内容的工具之一来解码这些信息。*绝对不要在 VIEWSTATE 中存储敏感或私人信息*。我怎么强调这一点都不为过。如果你不希望它以巨大的、闪烁的红色字母显示在页面上，让全世界都记下来并永远记住，那就不要把它存储在 `ViewState` 中。它不是一种安全的存储信息的方法。

让我们尝试在 `ViewState` 中存储一点文本，看看页面标记会发生什么变化（清单 8-10，图 8-7，清单 8-11）。

**清单 8-10.** *修改 Page_Load 事件以在 ViewState 中存储文本*

```python
def Page_Load(sender, e):
    messageLiteral.Text = "我们对代码隐藏文件做了一些修改；现在这个输出完全不一样了！"
    if (ViewState["test"] == None):
        ViewState["test"] = "添加到 ViewState！"
    pass
```

**图 8-7.** *输出相同，但 ViewState 标签中包含了额外信息。*

第 8 章 ■ 陷入网络

**215**

**清单 8-11.** *比较旧的 ViewState 和新的 ViewState*

**原始 ViewState：**

```html
<input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE" value=➥
"/wEPDwUBMA9kFgICAw9kFgICAQ8WAh4EVGV4dAUUSGVsbG8gRHluYW1pYyBXb3JsZCF➥
kZC6yi9dXNE5UaiAWKDj0WcQXdRWj" />
```

**新的 ViewState：**

```html
<input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE" value=➥
"/wEPDwUBMA8WAh4EdGVzdAUUQWRkaW5nIHRvIFZpZXdTdGF0ZSEWAgIDD2QWAgIBDx➥
YCHgRUZXh0BVNXZSBtYWRlIHNvbWUgY2hhbmdlcyB0byB0aGUgY29kZS1iZWhpbmQgZml➥
sZTsgbm93IHRoaXMgb3V0cHV0IGlzIFRPVEFMTFkgRElGRkVSRU5UIWRk5OjvdUOw5lXXT7➥
JLm7qYvLfariA=" />
```

由于我们添加的字符被编码，`ViewState` 现在稍微大了一些。

我们如何检索这些信息并使用它呢？幸运的是，获取数据是一件简单的事情。我们将从 `ViewState` 获取数据并将其附加到 `Literal` 标签中（清单 8-12，图 8-8）。

**清单 8-12.** *从 ViewState 标签检索数据*

```python
def Page_Load(sender, e):
    messageLiteral.Text = "我们对代码隐藏文件做了一些修改；现在这个输出完全不一样了！"
    if (ViewState["test"] == None):
        ViewState["test"] = "添加到 ViewState！"
    messageLiteral.Text += " – ViewState 还包含 " + ViewState["test"]
    pass
```

■**提示** 在 `ViewState` 中存储信息需要克制和判断。除了编码后的 `ViewState` 数据会增加最终用户的页面大小（因此会导致额外的带宽增加）之外，如果你在 `ViewState` 中存储更复杂的业务对象，你会发现由于对象被编码和解码，存储和检索会带来性能成本。请谨慎使用，仅在必要时使用，并尽可能优先使用更简单的对象。

![Image 94](img/index-239_1.png)

**216**

第 8 章 ■ 陷入网络

**图 8-8.** *我们存储在 ViewState 标签中的数据很容易被检索出来。*

### POST

.NET 添加到页面的代码片段之一是 `form` 标签中的一组额外参数（清单 8-13）。这些参数有两个功能：第一是指定将向服务器发出的请求类型，第二是定义我们将请求发送到哪个页面。你可以通过查看浏览器中网页的源代码来看到这一点。

**清单 8-13.** *修改后的 form 标签*

```html
<form name="form1" method="post" action="default.aspx" id="form1">
```

将请求发送回当前页面的行为被称为*回发（PostBack）*。在回发过程中，会使用动词 `POST` 发起一个 HTTP 请求。正如我们稍后将看到的，这个过程是 .NET Web 开发的基石。

■**注意** HTTP 动词有多种，包括 `POST`、`GET`、`PUT`、`HEAD` 等。它们服务于各种不同的目的；你最常处理的两个是 `GET` 和 `POST`。`GET` 和 `POST` 最明显的区别在于，`GET` 请求将所有表单数据编码到地址栏的 URL 中，而 `POST` 则将所有表单数据包含在消息体中，理论上是一种更安全的方法。另外请注意，`POST` 请求通常无法被缓存，而 `GET` 请求可以，这会影响性能方面的考量。

第 8 章 ■ 陷入网络之中

**217**

### 创建简单表单

我们可以非常简单地使用 IronPython 和 ASP.NET 创建一个基本表单。我们将创建一个简单的表单，用于从用户那里获取一些信息；然后通过 `POST` 请求提交这些信息，并讨论这种开发模型的一些优点和局限性。

我们的表单将作为用户为某个虚构在线应用程序创建账户的途径。

我们将创建一些基本的介绍性文本和标记，并观察 ASP.NET 页面生命周期中发生的情况。修改 `Default.aspx` 的标记，使其看起来像清单 8-14。

我们还需要从 `Default.aspx.py` 中移除一些现有代码，以便一切正常运行（清单 8-15）。

**清单 8-14.** *Default.aspx 的创建账户页面标记*

```html
<%@ Page Language="IronPython" CodeFile="Default.aspx.py" %>

<!DOCTYPE html PUBLIC "- //W3C//DTD XHTML 1.0 Transitional//EN"➥
"http://www.w3.org/TR/xhtml1/DTD/xhtml1- transitional.dtd">

<html >

<head runat="server">
    <title>创建账户</title>
</head>
```

# 第 8 章 陷入网络之中

## 清单 8-15. 修改后的 Default.aspx.py 文件

```python
def Page_Load(sender, e):
    pass
```

运行应用程序应该会生成一个类似图 8-9 的页面。

你可以用一些示例数据填写字段；然后点击“提交”按钮。你应该会看到页面“闪烁”；然后它会返回到相同的位置。这就是回发（PostBack）在起作用。

浏览器正在向服务器发送信息；服务器处理并执行任何服务器端代码，然后发送回响应。在我们的例子中，我们没有创建任何在回发时执行的代码，所以看起来什么都没发生（尽管密码字段现在很可能为空，这是现代浏览器出于安全考虑的设计特性，以防止人们复制粘贴）。

那么，当浏览器向服务器发送 POST 请求时，到底发生了什么？名为 Firebug 的出色 Firefox 插件可以帮助开发人员在 Web 开发过程中检查底层发生的情况。图 8-10 中的截图显示了在回发期间传输到服务器的内容。

> **提示** 如果你有兴趣为自己的开发工作获取 Firebug，可以在 http://getfirebug.com/ 找到它。它是 Firefox 的一个完全免费的插件，包含多种对 Web 开发者有用的功能。

![Image 95](img/index-242_1.png)
![Image 96](img/index-242_2.png)
![Image 97](img/index-242_3.png)

**图 8-9. 示例创建账户页面**

**图 8-10. 发送到服务器的 POST 内容**

![Image 98](img/index-243_1.png)

> **提示** 你有一双鹰眼吗？你可能注意到了图 8-10 中的`X-DLR-Version`服务器变量。这是 IronPython for ASP.NET 的新特性；它保存了当前所使用的动态语言运行时（DLR）的版本。在我的例子中，我使用的是 1.0 版本的社区技术预览版（CTP）。

可以清楚地看到，请求正发往我们的`Default.aspx`页面。现在，我们可以根据该 POST 请求的结果执行一项任务。打开`Default.aspx.py`文件，并将其修改为如代码清单 8-16 所示。

## 代码清单 8-16. 修改后的 Default.aspx.py 文件

```python
def Page_Load(sender, e):
    if (Page.IsPostBack):
        litFeedback.Text = "你 POST 回的数据：" + txtName.Text + " - " + txtPassword.Text
        pass
```

现在，我们可以再次运行应用程序，填入一些示例数据（图 8-11），然后点击提交按钮。

**图 8-11. 我们提交了“dog”和“boots”作为 POST 数据。**

## 了解你的局限

尽管有效，但这种开发模式并非没有局限性。我们创建的表单就是一个完美的例子。如果我们希望提交表单后跳转到一个“感谢”页面（这在网页中非常常见，毕竟，一点礼貌能让人走得更远），会发生什么呢？首先，让我们在项目中添加一个名为`thankYou.htm`的文件：右键点击解决方案，然后点击“添加新文件”。

修改该文件，使其标记看起来像代码清单 8-17。

## 代码清单 8-17. thankYou.htm 页面的标记

```html
<!DOCTYPE html PUBLIC "- //W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html>
<head>
    <title></title>
</head>
<body>
    <h1>谢谢！</h1>
    <p>我们已经为您创建了账户；您现在可以使用创建账户时提供的信息登录。</p>
</body>
</html>
```

现在，我们可以修改`Default.aspx.py`文件，使其在提交后使用这个页面（代码清单 8-18）。

## 代码清单 8-18. 修改 Default.aspx.py 以使用新的 thankYou.htm 页面

```python
def Page_Load(sender, e):
    if (Page.IsPostBack):
        Response.Redirect("~/thankYou.htm")
        pass
```

> **注意** `Response.Redirect` 是开发者用来将用户发送到特定页面的一个非常常见的方法，但它并非在所有情况下都完美适用，我们稍后会看到。

![图片 99](img/index-245_1.png)
![图片 100](img/index-245_2.png)

如果你再次运行应用程序，填写表单，然后点击提交按钮，你应该会发现你被带到了`thankYou.htm`页面（图 8-12）。理论上，这很棒。我们填写了表单，并得到了一个令人愉快的感谢。但我们是怎样到达那里的呢？

**图 8-12. 代码成功地将我们重定向到了 thankYou.htm 页面，但也许有更好的方法。**

打开 Firebug 并检查请求，就能揭示其中的过程（图 8-13）。

**图 8-13. 我们在到达 thankYou.htm 页面之前，将请求提交给了 Default.aspx。**

## 跨页面回发

在.NET 2.0 及更高版本中，有一种执行所谓*跨页面回发*的方法。较旧的版本，如 1.0 和 1.1，不允许执行这些操作，但我们生活在奢侈的时代。然而，这种奢侈的方法本身也有局限性，我们很快就会发现。

告诉.NET 你想要执行一个到不同 URL 的回发是非常容易的。

打开`Default.aspx`，并将按钮标记修改为如代码清单 8-19 所示。

![图片 101](img/index-246_1.png)

## 代码清单 8-19. 修改 Default.aspx 以在提交时使用不同的回发 URL

```html
<asp:Button ID="btnSubmit" runat="server" Text="提交"
PostBackUrl="~/thankYou.html" />
```

`PostBackUrl`属性告诉服务器我们想要 POST 到的位置，而不是默认的当前页面。再次运行应用程序，填写表单，然后点击提交（图 8-14）。发生了什么？

**图 8-14. 跨页面回发的局限性显现**

这里有一堵墙，虽然承认它只是一堵小墙。如果我们想执行跨页面回发，就必须将其发送到一个 ASP.NET 页面。我们可以轻松修改我们的`thankYou`页面以支持回发。首先，将文件名从`thankYou.htm`重命名为`thankYou.aspx`。Visual Studio 会提示你，更改文件扩展名可能导致文件无法使用。继续执行重命名操作。现在，将`thankYou.aspx`的标记修改为如代码清单 8-20 所示。

## 代码清单 8-20. 修改 thankYou.aspx 以接受回发

```html
<%@ Page Language="IronPython" CodeFile="thankYou.aspx.py" %>
<!DOCTYPE html PUBLIC "- //W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html>
<head>
    <title>感谢您！</title>
</head>
<body>
```

# 感谢您！

我们已为您创建账户；您现在可以使用注册时提供的信息登录。

最后一步是创建`thankYou.aspx.py`文件并提供必要的代码，你可以在代码清单 8-21 中找到这些代码。

**代码清单 8-21.** `thankYou.aspx.py`的代码

```python
def Page_Load(sender, e):
    pass
```

> **注意** 别忘了同时更新`Default.aspx`中的`PostBackUrl`；我们不再向`~/thankYou.htm`发送 POST 请求了。现在它将是`~/thankYou.aspx`。

现在你应该能够运行应用程序，填写表单，并提交到`thankYou.aspx`。你从头创建了一个`.aspx`页面以及对应的代码隐藏文件。我们不得不比平时采取更多的手动步骤，因为目前还没有微软提供的项目模板，但请放心，这些模板即将推出（可能在你读到这本书时就已经有了），届时任务将变得简单得多。

让我们用 Firebug 确认我们的工作是否成功（图 8-15）。

我们现在已经能够将数据 POST 到与当前页面不同的另一个页面，这消除了不必要的调用，并减少了应用程序的通信量。那么，考虑到这一点，我们如何访问上一页的数据呢？也许我们想像之前那样显示它。会这么简单吗？

> **提示** 这些是搜索引擎优化（SEO）领域的关键问题。搜索引擎看待你页面的方式与你截然不同，它们会强调那些对最终用户来说不太明显的东西。虽然关于 SEO 以及如何将这些原则应用于 .NET 的完整讨论本身就可以写满一本书，但值得指出的是，通过提供最直接、最合乎逻辑的路径，我们正在改善搜索引擎查看和索引我们页面的方式。消除不必要的重定向总是一个好主意。保持简单！

![图片 102](img/index-248_1.png)

第 8 章 ■ 陷入网络

**225**

**图 8-15.** *从流量角度来看，这干净多了。*

## 访问跨页面数据

不幸的是，我们之前问题的答案是否定的，显示上一页的数据并不像以前那么简单，因为我们现在位于一个不同的页面上。

好消息是，虽然不那么简单，但也并不复杂。首先，我们可以在`thankYou.aspx`页面中添加一个`Literal`控件，用于保存跨页面回发的结果（代码清单 8-22）。

**代码清单 8-22.** `thankYou.aspx`的新标记

```html
<%@ Page Language="IronPython" CodeFile="thankYou.aspx.py" %>

<!DOCTYPE html PUBLIC "- //W3C//DTD XHTML 1.0 Transitional//EN"➥
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html >
<head>
    <title>感谢您！</title>
</head>
<body>
    <h1>感谢您！</h1>
    <p>我们已为您创建账户；您现在可以使用注册时提供的信息登录。</p>
    <asp:Literal ID="litFeedback" runat="server" />
</body>
</html>
```

![图片 103](img/index-249_1.png)

**226**

第 8 章 ■ 陷入网络

现在我们可以使用`PreviousPage`方法来访问提交请求的页面中的控件（代码清单 8-23）。

**清单 8-23.** *在`thankYou.aspx.py`中访问上一页的数据*

```python
def Page_Load(sender, e):
    prevTxtName = PreviousPage.FindControl("txtName")
    prevTxtPassword = PreviousPage.FindControl("txtPassword")
    litFeedback.Text = prevTxtName.Text + prevTxtPassword.Text
    pass
```

在解决方案资源管理器中右键单击`Default.aspx`，然后选择“设置为起始页”。

当你按下 F5 时，该页面将出现在浏览器中。如果你现在运行应用程序并继续提交，你应该会看到一个类似图 8-16 的`thankYou.aspx`页面。

**图 8-16.** *我的值成功跨页面传递。*

## 验证（合理收费）

你可能已经发现了这个应用程序的一个肮脏的小秘密。这是一个严重的错误，而且比你可能意识到的更多应用程序都会犯这个错误。这个错误就是没有验证用户输入；即使用户不提供任何输入，应用程序也不会因此无法运行，但这并不意味着不需要某种类型的验证。验证通常至少包括以下任务。

**1.** 用户是否在所有必填字段中输入了数据？

**2.** 每个字段的数据是否符合我们对它的任何要求？（这是一个合理性检查。例如，用户是否在姓名字段中输入了电话号码，或者在邮政编码字段中输入了电子邮件地址？）

**3.** 我们是否确保了数据的安全性？如果我们将其显示在屏幕上或保存到数据库中，会发生什么？我们是否已经防范了安全漏洞？

我们可以自己编写自定义代码来执行这些任务。不幸的是，其中一些任务实际上相当复杂，尽管它们看起来很简单。.NET 框架确实附带了一些内置的安全功能；让我们将其中一些应用到我们的应用程序中，看看情况如何。

### 使用`RequiredFieldValidator`

.NET 提供的最易于使用的验证器之一是`RequiredFieldValidator`。你可以将此控件添加到你的页面，并将其连接到特定控件；如果当用户尝试 POST 页面时，`RequiredFieldValidator`正在监视的控件中没有输入，则页面将不会 POST。然后会显示你选择的错误消息，并且用户将停留在当前页面上。

打开`Default.aspx`文件，并在清单 8-24 中指出的位置添加粗体标记块；然后运行应用程序。

**清单 8-24.** *添加了一些`RequiredFieldValidator`的改进版`Default.aspx`页面*

```html
<%@ Page Language="IronPython" CodeFile="Default.aspx.py" %>

<!DOCTYPE html PUBLIC "- //W3C//DTD XHTML 1.0 Transitional//EN"➥
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html >
<head runat="server">
    <title>创建账户</title>
</head>

**228**

第 8 章 ■ 陷入网络

<body>
    <form id="form1" runat="server">
        <div id="intro">
            <h1>创建账户</h1>
            <p>要为这个虚构系统创建一个账户，请填写以下字段并单击提交。</p>
        </div>
        <div id="userInputForm">
            <table>
                <tr>
                    <td>用户名</td>
                    <td>
                        <asp:TextBox ID="txtName" runat="server"></asp:TextBox>
                    </td>
                    <td>
                        <asp:RequiredFieldValidator ID="txtNameRequired" runat="server" ControlToValidate="txtName" ErrorMessage="你必须提供一个用户名。"></asp:RequiredFieldValidator>
                    </td>
                </tr>
                <tr>
                    <td>密码</td>
                    <td>
                        <asp:TextBox ID="txtPassword" runat="server" TextMode="Password"></asp:TextBox>
                    </td>
                    <td>
                        <asp:RequiredFieldValidator ID="txtPasswordRequired" runat="server" ControlToValidate="txtPassword" ErrorMessage="你必须提供一个密码。"></asp:RequiredFieldValidator>
                    </td>
                </tr>
            </table>

![图片 104](img/index-252_1.png)

第 8 章 ■ 陷入网络

**229**

            <asp:Button ID="btnSubmit" runat="server" Text="提交" PostBackUrl="~/thankYou.aspx" /><br />
            <asp:Literal ID="litFeedback" runat="server" />
        </div>
    </form>
</body>
</html>
```

请尝试*不*在用户名或密码框中输入任何文本，直接点击“提交”按钮。您应该会立即看到框右侧出现错误消息（图 8-17）；请注意，页面并未回传自身。提交过程完全被验证控件中断了。

**图 8-17.** *RequiredFieldValidator 已被触发。*

要使用 `RequiredFieldValidator`，您必须提供要验证的控件名称；此外，对于每个需要验证的字段，都必须使用一个 `RequiredFieldValidator`。您不能将一个 `RequiredFieldValidator` 应用于多个控件。

**230**

第 8 章 ■ 陷入网络

■**提示** 您可能已经注意到，点击“提交”按钮时页面并没有“闪烁”；错误消息会立即出现。这是通过一些客户端 JavaScript 实现的，当标记创建并发送给用户时，.NET 会将这些脚本注入到页面中。如果用户未启用 JavaScript 或使用的浏览器不支持 JavaScript，会发生什么？当用户点击“提交”时，页面会看起来像回传了，但会刷新并显示错误消息。这是 .NET 框架为您省去一些麻烦的一个绝佳示例。

**处理错误**

到目前为止，我们的应用程序足够简单，还没有遇到太多错误。即使在页面上添加 `RequiredFieldValidator` 之前，缺少用户输入也并未真正中断应用程序的流程。我们可以人为地引发一个错误，看看用户会看到什么，这本身就足以证明需要谨慎地进行错误处理和报告。

打开 `thankYou.aspx.py` 并将其修改为清单 8-25 所示。

**清单 8-25.** *人为导致页面失败——除以零自动触发错误。*

```python
def Page_Load(sender, e):
    prevTxtName = PreviousPage.FindControl("txtName")
    prevTxtPassword = PreviousPage.FindControl("txtPassword")
    litFeedback.Text = prevTxtName.Text + prevTxtPassword.Text
    impossibleValue = 1 / 0
    pass
```

■**注意** 为什么 `1 / 0` 会触发错误？简而言之：因为数学公理 *x*( *y*/ *x*) = *y*；例如，2(3/2) = 3。然而，这个等式不适用于 0。它会得出 0(1/0) = 1，这是不成立的。因此，结果未定义，并会触发异常。不存在任何 *x* 值使得 *x* * 0 = 1。

运行应用程序并向 `Default.aspx` 页面提交一些值。当它重定向到“感谢”页面时，您将返回 Visual Studio，并且 `impossibleValue = 1 / 0` 这一行会被高亮显示。IDE 会通知您无法执行该操作。点击右上角的 X 关闭该对话框。

![图片 105](img/index-254_1.png)

第 8 章 ■ 陷入网络

**231**

按 F5 继续运行应用程序，并查看浏览器中显示的内容（图 8-18）。如果这是一个正在运行的生产应用程序，您的最终用户将会看到这个画面。

**图 8-18.** *除了用户体验不佳之外，我们还因泄露了大量当前进程信息而面临安全风险。*

我们有多种处理错误的选项。例如，我们可以将有问题的代码行包裹在 `Try/Catch` 块中，并在触发异常时执行某些任务。将潜在敏感的代码包裹在 `Try/Catch` 块中始终是一个好习惯。

然而，我们并不总能如此确定地知道错误何时以及如何被触发。我们可以告诉 .NET，当发生未处理的异常时，我们希望使用一个自定义错误页面。

首先，在项目中创建一个名为 `Error.aspx` 的新文件；向页面添加清单 8-26 所示的标记。

**清单 8-26.** *Error.aspx 页面标记*

```html
<%@ Page Language="IronPython" CodeFile="Error.aspx.py" %>
<!DOCTYPE html PUBLIC "- //W3C//DTD XHTML 1.0 Transitional//EN"➥
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html>
<head>
<title>发生错误。</title>
</head>
<body>
<h1>哎呀！</h1>
<h2>发生了完全意想不到的事情；别担心，我们认为这不是您的错。</h2>
<p>应用程序无法自动解决发生的错误。请点击浏览器的“后退”按钮重试，或者如果问题仍然存在，请联系技术支持。对于给您带来的不便，我们深表歉意。</p>
</body>
</html>
```

**232**

第 8 章 ■ 陷入网络

■**提示** 在每个步骤中鼓励您的用户总是好的。如果发生错误，安抚他们，让他们知道他们没有毁掉一切或破坏互联网，这并无坏处。（您会惊讶于人们认为自己在电脑上能做什么。）始终为他们提供一个可采取的行动，最好是简单易行的，并给他们提供一种与真人沟通的方式（如果可能的话）来解决他们遇到的问题。一点礼貌和安慰对于鼓励客户忠诚度和回头客大有裨益，即使在面对错误时也是如此。在理想情况下，您会通过自动电子邮件立即了解问题，该邮件会在问题发生时通知您；永远不要低估错误日志的重要性。

现在，我们需要创建一个基本的 `Error.aspx.py` 文件，其中包含清单 8-27 所示的代码。

**清单 8-27.** *Error.aspx.py 的开头部分*

```python
def Page_Load(sender, e):
    pass
```

有了一个基本的错误页面，是时候研究一个我们之前忽略的项目文件了：万能的 `web.config` 文件。该文件包含应用程序的各种配置设置。它采用 XML 格式（似乎一切都离不开 XML，不是吗？），而且，老实说，您不会经常修改它的许多部分。其中一些是真正不需要修改的样板代码；修改它，您的程序可能就无法运行了！不过别担心，熟悉它并不太难，设置错误处理也很简单。

打开 `web.config` 文件。您应该会看到相当多的配置信息。

向下滚动，直到找到清单 8-28 所示的文本块。

**清单 8-28.** *web.config 中的 `<customErrors>` 标签*

```xml
<!--
<customErrors> 部分用于配置
在请求执行期间发生未处理错误时
应执行的操作。具体来说，
它允许您配置要显示的 HTML 错误页面
以替代错误堆栈跟踪。
<customErrors mode="RemoteOnly" defaultRedirect="GenericErrorPage.htm">
<error statusCode="403" redirect="NoAccess.htm" />
<error statusCode="404" redirect="FileNotFound.htm" />
</customErrors>
-->
```

Visual Studio 友好地添加了一些注释来解释 `customErrors` 标签的作用，但它们也完全注释掉了 `customErrors` 部分！让我们将此部分调整为清单 8-29 所示。

**清单 8-29.** *web.config 中的 `<customErrors>` 标签，已配置为使用我们的页面*

```xml
<!--
<customErrors> 部分用于配置
在请求执行期间发生未处理错误时
应执行的操作。具体来说，
它允许您配置要显示的 HTML 错误页面
以替代错误堆栈跟踪。
-->
<customErrors mode="On" defaultRedirect="Error.aspx">
</customErrors>
```

■**注意** 其他错误代码（如 403 和 404）怎么了？HTTP 标准中有多种错误代码；例如，404 表示找不到文件。目前，我们没有支持各种错误代码的页面，因此最好将所有错误和异常都发送到 `Error.aspx` 页面。

您可以随时返回并向此部分添加特定于页面的错误处理。

![图片 106](img/index-257_1.png)

**234**

第 8 章 ■ 陷入网络

就是这样！您可以再次运行应用程序并提交一些信息。IDE 系统很可能会中断并通知你异常信息，但请关闭该窗口，然后按 F5 继续执行程序。此时你应该会看到我们之前创建的自定义错误页面（图 8-19）。这提供了更友好的用户体验。此外，我们没有暴露任何底层代码或实现的具体细节，这让我们处于更安全的位置。

**图 8-19.** *现在用户不会再被技术术语糊一脸了。*

# 第 8 章 陷入网络困境

## 提示
`customErrors` 标签中 `mode="On"` 与 `mode="RemoteOnly"` 的区别在于：如果模式设置为 `RemoteOnly`，那么登录到托管代码的服务器并浏览页面时，会显示难看的黄色错误页面，但从用户自己的机器浏览你的网站时，则会看到友好的错误页面。将其设置为 `On` 意味着无论用户身处何处，所有人都会看到友好的错误页面。通常在生产环境中，你会希望将 `customErrors` 设置为 `RemoteOnly`，这样你可以方便地登录服务器并亲自复现错误信息。

## 细微的安全漏洞

关于安全性和错误处理，最重要的一点是：事情看似运行正常，并不一定意味着一切完美。安全往往是一项持续性的工作，你和你的用户都不应该抱有“已经万无一失”的心态。更好的做法是假设某个地方存在微小的漏洞，并在风平浪静时持续努力改进，而不是等到漏洞已经暴露才行动。

根据我的经验，最难识别的安全漏洞之一是跨站脚本攻击（XSS）。这种攻击有多种形式，有些简单，有些极其复杂（甚至可以说是巧妙）。最简单的攻击形式是*会话劫持*。在会话劫持攻击中：

1. 用户 A 使用自己的凭据登录某个网站。
2. 用户 A 浏览了一个包含用户 B 创建的某种恶意代码的页面。
3. 当用户 A 浏览包含恶意代码的页面时，代码被执行，用户 A 的安全信息在不知情的情况下被发送给用户 B。
4. 用户 B 现在可以以用户 A 的身份在网站上操作。

如果用户 A 到达第 4 步，那么他几乎无法自卫，也无法阻止用户 B 利用他的个人信息进行破坏。这种攻击比你想象中更常见，部分原因是这类安全问题很容易被忽视，尤其是在 Web 应用日益复杂的情况下。那么，这到底有多容易呢？

## 注意
你可能会说，这些情况是我们自己制造出来的，如果我们不刻意去制造这些问题，它们就不会存在。在某种程度上，这是对的；也就是说，我们是为了演示目的而制造安全漏洞。在开发应用程序时，很容易犯下其中一些错误。我更倾向于在安全环境中人为地制造这些问题，并向你展示如何*在*代码发布到生产环境、事情变糟导致用户（以及你的老板）群情激愤*之前*，就减轻这些问题的方法。

## 任意代码执行

我们可以运行一个简单的示例来证明这种攻击有多容易。让我们再次打开 `thankYou.aspx.py` 并修改它，使其看起来像清单 8-30。

![图片 107](img/index-259_1.png)

### 清单 8-30. 在 `thankYou.aspx.py` 中添加一些不安全的代码以显示给用户
```python
def Page_Load(sender, e):
    prevTxtName = PreviousPage.FindControl("txtName")
    prevTxtPassword = PreviousPage.FindControl("txtPassword")
    litFeedback.Text = prevTxtName.Text + prevTxtPassword.Text
    Response.Write("<script type=\"text/javascript\">var _0x3774=[\"\x48\x65\x6C\x6C\x6F\x20\x69\x6E\x73\x65\x63\x75\x72\x65\x20\x77\x6F\x72\x6C\x64\x21\"];alert(_0x3774[0x0]);</script>");
    pass
```

如果你运行应用程序并向 `Default` 页面提交信息，那么点击“提交”按钮后，你应该会看到如图 8-20 所示的内容。

### 图 8-20. 我们执行了一些不安全的代码！

## 注意
你可以使用 `Response.Write` 直接写入输出流。如果你用 `Response.Write` 写入的是纯文本而非我们提供的 JavaScript，你会立即在页面顶部、所有其他内容之前看到它。我发现这通常是一种有用的调试方法；特别是对于在页面上显示值以进行测试来说非常方便。

例如，如果某个用户将那段特定字符串放到了你的某个页面或数据库中，那么每当用户浏览该页面时，它都会被执行。在我们的示例中，我们明确地提醒了用户代码的存在：一个巨大的警告框会弹出，通知用户发生了某些事情（我们甚至还在强调这一点！）。通常情况下，事情不会这么明显；事实上，大多数攻击的设计都让一切看起来运行正常，用户完全察觉不到任何异常。我们开发者在对抗中并非无能为力。说实话，削弱攻击的威力是相当容易的。

再次打开 `thankYou.aspx.py`，并按照清单 8-31 所示进行修改。

然后再次运行应用程序（图 8-21）。

### 清单 8-31. 添加一些要显示给用户的不安全代码
```python
def Page_Load(sender, e):
    prevTxtName = PreviousPage.FindControl("txtName")
    prevTxtPassword = PreviousPage.FindControl("txtPassword")
    litFeedback.Text = prevTxtName.Text + prevTxtPassword.Text
    Response.Write(Server.HtmlEncode("<script type=\"text/javascript\">var _0x3774=[\"\x48\x65\x6C\x6C\x6F\x20\x69\x6E\x73\x65\x63\x75\x72\x65\x20\x77\x6F\x72\x6C\x64\x21\"];alert(_0x3774[0x0]);</script>"));
    pass
```

### 图 8-21. `Server.HtmlEncode` 可以提供相当好的保护程度。

现在，不仅警告框没有弹出，而且我们实际上在页面上看到了 `Response.Write` 调用的文本。我们还可以看到，`Server.HtmlEncode` 方法已经获取了之前混淆的值，并替换成了最终结果 “Hello insecure world!”。快速查看一下源代码（清单 8-32）就能揭示发生了什么。

## 提示
与大多数操作一样，有一个命名巧妙的方法可以执行完全相反的操作。`Server.HtmlDecode` 会接受一个 HTML 编码的字符串，并将其还原为可执行的标记。在某些情况下你可能需要这种行为，但这种情况并不多。知道它存在总是好的。

### 清单 8-32. 许多字符已被 HTML 编码，从而阻止它们作为客户端代码执行。
```html
&lt;script type="text/javascript"&gt;var _0x3774=["Hello insecure world!"];alert(_0x3774[0x0]);&lt;/script&gt;
```

我们在第 7 章中确立了一个非常好的经验法则：假设所有用户输入都是不安全的。希望我们刚才所做的能强化这一点；我们的代码只是一个麻烦，向用户显示了一条令人讨厌的消息。恶意代码可能（并且经常）会导致灾难性的后果。

## 总结

使用 IronPython 开发网页不仅简单，而且功能强大。尽管为 Web 开发应用程序需要不同的方法和考虑因素，但 IronPython 受益于底层的 .NET 框架及其一致性，这意味着 Web 开发是桌面开发的远亲，而你的 IronPython 经验可以轻松地在两者之间迁移。我们创建了一个简单的 Web 应用程序，学习了 ViewState 以及如何使用它来存储和检索数据，展示了 PostBack 模型的局限性以及如何克服它们，学习了数据验证和自定义错误页面，最后介绍了如何保护自己免受向用户显示不安全内容的影响。

# 第 9 章 IronPython 实用技巧

*“没有需求或设计，编程就是往空文本文件里添加 Bug 的艺术。”* — 路易斯·斯莱格利

在开发生涯中，你经常会遇到这样的情况：某个问题似乎别人*一定*已经解决过了；在很多情况下，你的直觉是对的。既然可以直接利用现成的轮子，就没必要重新发明。

本章将介绍这些代码复用的秘诀以及一些实用的代码片段。希望随着你作为 IronPython 开发者的经验日益丰富，你能找到一些一目了然的小技巧，让你的工作更轻松。

## 如何使用本章

本章汇集了短小精悍、易于理解的 IronPython 代码片段。其核心理念是：你可以直接使用这些代码片段，几乎无需任何前期准备工作。许多代码片段可以在多个场景中复用；例如，无论是在控制台应用还是 Web 应用中，数据类型转换的方式都是相同的。当然，也有一些专门针对 Web 和桌面应用的代码片段无法互相通用，但我已尽力将它们区分开来，并提供了有用的路标，以便你快速找到所需信息。那么，让我们直接深入正题吧！

**注意** 我还想提一下，你偶尔会看到一些重复的代码；例如，在应用中添加 `CLR` 和 `System` 命名空间。这些必要的样板任务在许多情况下都需要执行，我更希望这些代码片段是“即用即弃”的，这样你就不必担心需要在何处导入哪些命名空间。所以，请原谅这少许的重复，但这应该能让你更方便地翻到任何一页并直接使用代码示例。如果某行代码你在别处见过而我这里没有包含，那说明你不需要它也能使用该片段；简而言之，电池已包含在内！

## 第 9 章 IronPython 实用技巧

除非另有说明，以下示例均可在 IronPython 解释器中直接运行。如果你需要提醒，可以在 IronPython 安装目录下找到它（对我来说是 `C:\Program Files\IronPython 2.0`）；解释器应用程序名为 `ipy.eye`。某些示例可能包含 *(按 Enter 键)* 字样，放在解释器等待你继续输入的地方，例如在定义类和方法时。我加入这个提示是为了避免你和解释器进行不必要的“大眼瞪小眼”。我发现，尽管我有四只眼睛，但解释器仍然在这场特殊的较量中获胜。

### 显示对象的字符串表示形式

显示对象的字符串表示形式通常非常有用（如清单 9-1 所示）。

在本书前面，我们探讨了如何为类添加自定义方法，以便轻松调用一个方法就能获取关于对象状态的字符串值。在 .NET 中，对象默认继承了调用 `.ToString()` 方法的能力，并返回该对象的字符串表示形式。由于 `object` 是所有 .NET 数据类型的基类，因此该功能在这些更具体的类型中也是可用的。

**清单 9-1.** 显示对象的字符串表示形式

```python
>>> import clr
>>> clr.AddReference("System")
>>> myAge = 25
>>> print myAge.ToString()
>>> class Human:
...     age = 25
...     name = "Alan Harris"
...     *(按 Enter 键)*
>>> me = Human()
>>> print me
<__main__.Human instance at 0x000000000000002B>
>>> print me.ToString()
<__main__.Human instance at 0x000000000000002B>
```

**提示** 在本书前面，我提到过为了方便，提供你自己的 `.ToString()` 方法是非常有用的。这就是证明；在类上使用 `.ToString()` 会返回该类的实例，但几乎不提供其他有用信息。请参阅本章后面关于“实现你自己的 `.ToString()` 方法”的讨论。

### 在两种基本数据类型之间转换

除了显示值的字符串表示形式外，有时可能还需要将一种类型的值转换为另一种类型（如清单 9-2 所示）。`System` 命名空间中的 `Convert` 类提供了多种易于访问的转换类型。不过，这里有一些需要注意的地方。

• 每种基本数据类型都有对应的转换方法：`Boolean`、`Char`、`SByte`、`Byte`、`Int16`、`Int32`、`Int64`、`UInt16`、`UInt32`、`UInt64`、`Single`、`Double`、`Decimal`、`DateTime` 和 `String`。

• 每种基本类型都可以转换为其他任何基本类型，但这些转换可能会抛出异常。进行转换并不意味着转换一定会成功。

• 如果数据类型不兼容，转换将会失败，例如将 `Char` 转换为 `DateTime` 对象。

• 如果最终的数据类型会导致数据丢失，转换将会失败。例如，`Int32` 的最大值大于 `Byte` 的最大值。将值为 2,147,483,647 的 `Int32` 转换为 `Byte` 将会失败，因为 `Byte` 的最大值是 255。

**清单 9-2.** 在两种基本数据类型之间进行转换

```python
>>> import clr
>>> clr.AddReference("System")
>>> import System
>>> myFloat = 1.23456789
>>> print System.Convert.ToInt32(myFloat)
>>> print System.Convert.ToBoolean(myFloat)
True
>>> print System.Convert.ToString(myFloat)
1.23456789
>>> myFloat2 = 0.0
>>> print System.Convert.ToBoolean(myFloat2)
False
```

**注意** 此示例中有两点值得注意：对数据类型调用 `System.Convert.ToString()` 在功能上等同于对该数据类型本身调用 `.ToString()` 方法。在大多数情况下，简写版本只是更方便。另外请注意，`.ToBoolean()` 仅当数据类型的值恰好为 0 时才会返回 `False`。非零值，即使是负数，也会返回 `True`。我不期望你会经常进行这种转换，但如果你事先不了解这种行为，它可能会让你感到惊讶。

### 实现你自己的 `.ToString()` 方法

正如我们在前面的示例中看到的，当应用于我们创建的类时，`.ToString()` 的默认实现并不是特别有用。为了方便你自己和其他开发者，通常最好在你的类中提供你自己的 `.ToString()` 方法（如清单 9-3 所示）。它使调试更容易；你可以简单地在一个类的实例上调用 `.ToString()`，并在一行中获取任何相关数据，并且它符合其他 .NET 开发者习惯的编码标准。

**清单 9-3.** 实现你自己的 `.ToString()` 方法

```python
>>> import clr
>>> clr.AddReference("System")
>>> import System
>>> class Foo:
...     age = 30
...     name = "Joe Plumber"
...     def ToString(self):
...         return "age: " + age.ToString() + " - name: " + name
...     *(按 Enter)*
>>> bar = Foo()
>>> print bar.ToString()
age: 30 - name: Joe Plumber
```

请注意，当我们在 `age` 变量上调用 `.ToString()` 时，使用的是整数的默认实现。这就是为什么在自定义类中提供你自己的实现几乎总是一个好主意；它只会应用于类本身的实例，而不会影响所有其他类和变量。这是一个在大多数类上实现起来都很简单的方法，并且它会很快带来回报。

### 从基类继承

根据设计，面向对象设计的固有优势之一是一个类能够从另一个类继承，并通过“是一个”和“有一个”关系（例如，汽车“是一种”交通工具并且“有”轮子）来获取该类的属性。在 IronPython 中，建立一个供其他类继承的基类非常简单（如清单 9-4 所示）。

**清单 9-4.** 从基类继承

```python
>>> class Vehicle:
...     weight = 100
...     def SetWeight(self, value):
...         self.weight = value
...     *(按 Enter)*
>>> class Car(Vehicle):
...     wheels = 4
...     def SetWheels(self, value):
...         self.wheels = value
...     *(按 Enter)*
>>> auto = Car()
>>> print auto.weight
>>> print auto.wheels
>>> auto.SetWeight(150)
>>> auto.SetWheels(6)
>>> print auto.weight
>>> print auto.wheels
```

`Car` 类继承自 `Vehicle` 类，并可以访问 `Vehicle` 类提供的属性和方法。我们不必实现 `weight` 属性或 `SetWeight` 方法；它们被自动引入了。如果使用得当，这可能是一种极其有效的软件设计技术，因为有效的设计允许你在许多情况下互换使用父类和子类，这被证明是基于组件的开发的绝佳基础。

### 从控制台获取用户输入

从控制台获取用户输入是控制台应用程序的常见任务。执行此任务的安全方法是通过 `raw_input()` 方法（如清单 9-5 所示）。请注意，在向用户显示结果时，我们还将调用如清单 9-1 所示的 `.ToString()` 方法，以便解释器理解我们希望将 `age` 变量视为字符串并进行连接，而不是将其添加到其他值。

**清单 9-5.** 从控制台获取用户输入


>>> `firstName` = `raw_input("What is your first name? ")`

What is your first name? Alan

>>> `lastName` = `raw_input("What is your last name? ")`

What is your last name? Harris

>>> `age` = `raw_input("What is your age? ")`

What is your age? 25

>>> `print firstName + " " + lastName + " is " + age.ToString() + " years old."`

Alan Harris is 25 years old.

## 使用 `StringBuilder` 高效连接字符串

一般来说，处理字符串是一组相当慢的操作。它也可能相当耗费资源，因为 .NET 中的字符串是不可变的。当你连接字符串时，实际发生的情况是在后台创建了多个字符串，最终结果是一个全新的字符串。这可能非常浪费，尤其是在某种循环中执行此操作时。.NET 提供的一个更好的方法是 `StringBuilder` 类，你可以使用它来连接字符串，而无需创建多个仅用于被删除的字符串（如清单 9-6 所示）。通常，应用 `StringBuilder` 的最后一步是将最终值转换为字符串，以便在代码的其他地方使用。

**清单 9-6.** 使用 `StringBuilder` 高效连接字符串

```python
>>> import clr

>>> clr.AddReference("System")

>>> import System

>>> import System.Text

>>> sb = System.Text.StringBuilder()

>>> sb.Append("This")
```

第 9 章 n﻿ IronPython 技巧

**245**

```
<System.Text.StringBuilder object at 0x000000000000002B [This]>

>>> sb.Append(" ")

<System.Text.StringBuilder object at 0x000000000000002B [This ]>

>>> sb.Append("appends")

<System.Text.StringBuilder object at 0x000000000000002B [This appends]>

>>> sb.Append(" ")

<System.Text.StringBuilder object at 0x000000000000002B [This appends ]>

>>> sb.Append("without additional strings.")

<System.Text.StringBuilder object at 0x000000000000002B➥

[This appends without additional strings.]>

>>> print sb.ToString()
```

This appends without additional strings.

n**提示** 在你 99.99% 的编码生涯中，这不会成就或破坏你的应用程序性能。如果字符串连接降低了应用程序的性能，很可能需要检查整个设计。然而，养成使用 `StringBuilder` 的习惯并不是一个坏习惯；它除了让你多打几个字之外不会带来任何成本，并且它能使你的底层内存使用更干净。使用 `+` 符号连接字符串*总是*会分配新内存，但 `StringBuilder` 仅在现有对象缓冲区没有足够空间容纳你要添加的内容时才会分配新内存。请注意，对于 `StringBuilder`，对象的地址始终相同（在我的例子中，位置是 2B）。

我曾听闻有人争论说，CLR 常常会做出更明智的决策，偶尔还会在幕后将字符串拼接代码转换为 `StringBuilder` 风格的拼接方式。虽然认为自己比编译器更聪明并非明智之举，但通过巧妙的设计决策尽可能帮助编译器，通常是一种良好的实践。一条经验法则是：如果你确切知道要拼接多少个字符串，那么使用常规的旧式字符串方式可能是安全的，因为 CLR 通常会将其自动转换为更高效的结构。如果你要拼接任意数量的字符串，那就坚持使用 `StringBuilder`。有关该主题的更多信息，请访问 MSDN 上关于 `StringBuilder` 类的文档，当前位于 `http://msdn.microsoft.com/en-us/library/system.text.stringbuilder.aspx`。

## 创建一组枚举

现代开发者在可能的情况下会尽量避免的一个概念是*魔法数字*。魔法数字是作为硬编码常量出现在源代码中的值。

数值本身毫无意义。枚举值允许你使用变量名来代替具体的值本身（清单 9-7）。除了让代码更清晰之外，如果将来需要更改该值，它还能使维护工作更轻松；你只需在定义该枚举的单一位置更改其值，而无需在整个应用程序中修改。

**246**

第 9 章 ■ IronPython 秘籍

**清单 9-7.** 创建一组枚举

```python
>>> class Enumerations:

... foo = 0

... bar = 1

... xyzzy = 2

... *(按 Enter)*

>>> enumValue = Enumerations.foo

>>> print enumValue

>>> enumValue = Enumerations.xyzzy

>>> print enumValue
```

n**注意** 随机冷知识：如果你曾经玩过古老的基于文本的游戏《巨穴冒险》，你可能会记得 `xyzzy` 是允许玩家在两个特定地点之间传送的魔法词。否则它会给出干巴巴的回应“什么都没发生”。这长期以来一直是开发者之间的一个玩笑。举个例子：Windows 自带的《扫雷》游戏曾长期将其用作作弊码。

## 检索命令行参数

许多（我甚至敢说是大多数）控制台应用程序会接受通过命令行传递的一个或多个参数。IronPython 解释器就是一个完美的例子；你可以单独运行 `ipy.exe` 来启动解释器，或者像本例中我们将做的那样，运行一个特定的脚本。你可以通过 `System.Environment.GetCommandLineArgs()` 方法访问命令行参数。在 `C:\Python` 文件夹中创建一个名为 `CommandLineTest.py` 的文件，并将清单 9-8 中的代码添加到其中。

**清单 9-8.** 检索命令行参数

```python
import clr

clr.AddReference("System")

import System
```

第 9 章 ■ IronPython 秘籍

**247**

```python
class CommandLineTest:

cmds = System.Environment.GetCommandLineArgs()

print cmds

print cmds.Length

if cmds.Length < 3:

print "You did not specify an argument for this program."

else:

print cmds[2]

CommandLineTest()
```

该代码将获取一个命令行参数列表，将这些参数显示给用户，显示列表中的参数数量，并根据提供的参数是否少于三个来显示不同的输出。为什么是三个？让我们以两种不同的方式运行这个示例来检查输出。

```
C:\Program Files\IronPython 2.0>ipy c:\python\CommandLineTest.py 1234

Arraystr)

C:\Program Files\IronPython 2.0>ipy c:\python\CommandLineTest.py

Arraystr)

You did not specify an argument for this program.
```

啊哈！`GetCommandLineArgs()` 方法在参数数组中包含了可执行文件的名称、被调用的脚本*以及*你的参数。因此，当以这种方式检查命令行参数时，请从数组元素 2 开始计数（请记住，在 IronPython 中，数组与 C 语言一样，从 0 开始而不是从 1 开始）。根据你处理的是控制台、桌面还是 Web 应用程序，你可能会发现命令行中的元素数量或多或少。

## 列出文件夹中的所有文件

在很多情况下，你可能想要列出特定文件夹中的所有文件。我立刻想到的一个场景是不久前我遇到的情况：我将 IronPython 用作现有应用程序的脚本语言，作为一种插件系统（有关一些实现思路和示例，请参见第 6 章），并且我想列出特定文件夹集合中的所有自定义 IronPython 插件。清单 9-9 展示了在 IronPython 中访问这些信息是多么容易。

**清单 9-9.** 列出文件夹中的所有文件

```python
>>> import clr

>>> clr.AddReference("System")

>>> import System

>>> import System.IO
```



>>> di = System.IO.DirectoryInfo("c:\python")

>>> files = di.GetFiles("*.*")

>>> for file in files:

... print file.Name

... *(按 Enter)*

CommandLineTest.py

form.py

helloConditional.py

helloDynamic.py

helloWorld.py

humanBeing.py

humanBeingTest.py

static.py

test - Copy.p2

test.py

`GetFiles()` 方法接受一个字符串作为参数；该参数表示你想要应用于文件夹的筛选器。你可以搜索所有文件、具有特定扩展名的文件、标题中包含特定字符的文件，等等。

## 便捷地检查字符串的状态

大量的数据验证工作都用于检查字符串是否 (1) 已被初始化为某个值（即非空值）以及 (2) 具有实际值。请注意，空字符串和值为“"的字符串之间存在区别。虽然它们看起来很相似，但设置为 null 的字符串根本没有被初始化任何值；而值为“"的字符串只是空白（也称为空字符串）。

.NET 提供了一个便捷的方法 `String.IsNullOrEmpty()`，它可以同时为你执行这两项检查，节省你一些输入工作，并允许你在所有应用程序代码中一致地执行此类检查（清单 9-10）。

### 清单 9-10. 便捷地检查字符串的状态

```python
>>> import clr

>>> clr.AddReference("System")

>>> import System

>>> myString = ""

>>> if (System.String.IsNullOrEmpty(myString)):

... print "myString is null or empty."

... else:

... print myString

... *(按 Enter)*

myString is null or empty.
```

**提示** .NET 中曾经有一个相当讨厌的 bug，在某些条件下，`IsNullOrEmpty()` 方法实际上会触发 `NullReferenceException`。如果你思考几秒钟，就会意识到当你使用 .NET 本身提供的空值检查方法时，却得到一个 `NullReferenceException`，这会有多烦人。幸运的是，这个 bug 在 .NET 2.0 Service Pack 1 中已被修复。如果你使用的是 .NET 2.0 SP1 或更高版本，应该不会遇到这个问题。有关该 bug 及其修复的更多信息，请查看 Microsoft 帮助和支持关于此主题的文章，当前位于 http://support.microsoft.com/kb/940900/。

如果你（在某个时候）使用的是 .NET 2.0 或更早版本，你可能不会遇到这个问题，除非你在循环中运行 `IsNullOrEmpty()`。不过，了解一下总是好的，以防万一你将来真的遇到它。

## 实现单例设计模式

有时在应用程序中，你会遇到一些本质上应该最多只存在一次且仅一次的对象；全局应用程序对象就是一个例子。（实际上，单例模式有时会因被美化为全局变量而受到批评，开发者对此不以为然，因为要确保该变量在任何地方状态都正确会带来更多麻烦。）

在 IronPython 中，我们会将类的实例存储在一个变量中以供引用；如果该实例变量为 null，则说明我们尚未创建单例的实例。

如果它不为 null，则应重用现有引用，而不是创建新引用。

在你的 `C:\Python` 文件夹中创建一个名为 `singleton.py` 的新文件，并输入清单 9-11 中的代码。

### 清单 9-11. 实现单例设计模式

```python
class SpecialResource:

    class Singleton:

        def identifyMyself(self):

            return id(self)

    __singletonInstance = None

    def __init__(self):

        if SpecialResource.__singletonInstance is None:

            SpecialResource.__singletonInstance = SpecialResource.Singleton()

    def __getattr__(self, attr):

        return getattr(self.__singletonInstance, attr)

resourceOne = SpecialResource()

print resourceOne.identifyMyself()

resourceTwo = SpecialResource()

print resourceTwo.identifyMyself()

resourceThree = SpecialResource()

print resourceThree.identifyMyself()
```

```
c:\Program Files\IronPython 2.0>ipy c:\python\singleton.py
```

你可以看到，尽管创建了三个不同的对象，但 `Singleton` 类只允许创建一个真正的实例；因此，三个对象的输出完全相同。你看到的具体数字可能与我的不同。关键在于你的输出中这些数字彼此匹配。如果它们不同，则表明每个对象都有唯一的 ID，因此这些对象就不是单例。还要记住，显示的值并非对象本身包含的值，而是对象本身的 ID。

**提示** 随着你作为 IronPython 开发者的水平不断提高，你可能会将注意力转向多线程软件开发（尤其是因为多核处理器正成为常态，即使在低端机器上也是如此）；上述单例实现的代码并非“线程安全”。虽然对多线程开发的深入讨论本身足以写成一本书（而且是一本很厚的书），但可以简单地说，如果你在多线程中应用这段代码，可能会遇到两个线程几乎同时创建单例实例的情况。这种情况实际上可能违反单例模式的设计规则，从而允许创建*两个*不同的实例。一个简单的解决方案是锁定修改私有 `__singletonInstance` 变量的代码，从而将访问权限限制在当前线程；第二个尝试创建实例的线程将看到正确的结果。这类线程条件问题可能非常难以诊断，因为从定义上讲，它们是随机的，且不易重现。

## 打开数据库连接

SQL Server 和 Oracle 等数据库充当数据存储库；因此，它们在快速且强大的数据访问方面极为高效。与这些数据库通信并执行与数据相关的任务，是通过数据库连接对象发起的（清单 9-12）。.NET 已经包含了针对各种数据库系统的多种数据提供程序；如果你正在与一个没有内置 .NET 支持的系统通信，它还提供了通用数据提供程序。通常，你应该使用与你所通信系统特定的数据提供程序，因为 .NET 中的各种工具都针对这些特定系统进行了尽可能快的配置。因此，你绝对应该充分利用这种性能优化。

本书全程使用 SQL Server，部分原因是它是一款非常稳定的数据库系统，同时也因为微软为开发者提供了免费版本，这降低了入门门槛。

### 清单 9-12. 打开数据库连接

```python
>>> import clr

>>> clr.AddReference("System.Data")

>>> from System.Data import *

>>> from System.Data.SqlClient import *

>>> conn = SqlConnection("Data Source=ALAN- DEVPC\SQLEXPRESS;Integrated Security=True;Initial Catalog=IronPython;User Instance=false")

>>> comm = SqlCommand("SELECT name FROM Employee", conn)

>>> conn.Open()

>>> reader = comm.ExecuteReader()

>>> if (reader.Read()):

… print (reader.GetString(0))

… *(按 Enter 键)*

Alan Harris

>>> reader.Close()

>>> conn.Close()
```

**注意** 清单 9-12 基于我们在第 7 章创建的表和数据集。如果你尚未创建此表或未向其中填充数据，请返回该章节进行操作。这只需几分钟时间，并且拥有一些可供操作的虚拟数据是很有帮助的。

## 对一组元素执行冒泡排序


对一组元素进行排序的方法有很多种，性能结果也各不相同。在计算机科学课程中，冒泡排序通常是排序算法中首先介绍的，因为它易于解释和实现。不幸的是，随着输入集合中元素数量的增加，性能会显著下降。此外，元素的初始排序也会产生影响；如果元素与其最终顺序中的位置相距甚远，那么由于需要执行更多的计算，性能将会变慢。

即便如此，冒泡排序仍然是一种有效的排序方法，也是一个值得探索的好算法。本质上，你是在遍历一组元素，将当前元素与集合中的下一个元素进行比较。如果下一个元素的值小于当前元素，则交换两者的位置。你继续这个过程，直到元素按从左到右的顺序排列（清单 9-13）。

**清单 9-13.** 对一组元素执行冒泡排序

```python
>>> def bubbleSort(elementList):
...     # 获取元素数量（记住：数组索引从零开始，所以是长度减 1）
...     maxIndex = len(elementList) - 1
...     # 设置一个标志，指示排序是否完成
...     unsorted = False
...     while not unsorted:
...         unsorted = True
...         # 对于数组中的每个元素，我们需要进行比较
...         for index in range(maxIndex):
...             # 如果下一个元素小于或等于当前元素...
...             if elementList[index + 1] <= elementList[index]:
...                 # ...则交换它们，并设置标志，以便过程继续。
...                 elementList[index], elementList[index + 1] = elementList[index + 1], elementList[index]
...                 unsorted = False
...     return elementList
...     *(按 Enter 键)*
>>> myList = [1, 10, 394, 812, 9, 54]
>>> print bubbleSort(myList)
[1, 9, 10, 54, 394, 812]
```

## 使用 `StopWatch` 类对操作进行计时

在应用程序性能方面，需要考虑很多因素。性能可能指消耗的资源量、特定操作完成的速度等等。一种简单且精度相当高的评估操作耗时的方法是使用 `StopWatch` 类。

`StopWatch` 类公开了一些相当直观的方法：`Start` 和 `Stop`，用于控制 `StopWatch` 的操作。时间使用 `System.TimeSpan` 类型的值进行测量，这让你可以精确地看到某件事完成所需的时间。

在你的 `C:\Python` 文件夹中创建一个新文件，并将其命名为 `stopWatchTest.py`。输入清单 9-14 中所示的代码。

**清单 9-14.** 使用 `StopWatch` 类对操作进行计时

```python
import clr
clr.AddReference("System")
import System
import System.Diagnostics

def stopWatchTest():
    stopWatch = System.Diagnostics.Stopwatch()
    stopWatch.Start()
    print "This takes place during the timing period."
    stopWatch.Stop()
    print stopWatch.ElapsedMilliseconds.ToString() + " milliseconds to perform the previous operation."
    print stopWatch.Elapsed.ToString() + " total time elapsed."

stopWatchTest()
```

```
c:\Program Files\IronPython 2.0>ipy c:\python\stopWatch.py
This takes place during the timing period.
12 milliseconds to perform the previous operation.
00:00:00.0121341 total time elapsed.
```

**注意** 你的操作完成所需的毫秒数很可能与我的不同。事实上，重复运行会产生不同的结果，具体取决于测量时系统的繁忙程度。这种差异是完全正常的。

## 烘焙 Cookie

长期以来，Cookie 在互联网上名声不佳，有些理由合理，有些则不合理。Cookie 本身是完全有用且安全的；真正让一些人感到困扰的是它们被使用的方式。本质上，`cookie` 是一个小型文本文件，Web 应用程序可以利用它在用户的硬盘上存储和检索少量数据（清单 9-15）。如果使用得当，它们可以为现代 Web 应用程序提供一些非常有用的功能；如果使用不当，它们会打开安全漏洞，并将用户的数据和系统置于风险之中。

**提示** 我已经强调过这一点几次了，但冒着听起来像老生常谈的风险，*不要*在 Cookie 中存储敏感信息。将 Cookie 视为你不介意暴露给全世界的对象。

你希望全世界看到你的信用卡号吗？不？那就不要把它存储在 Cookie 中。这是一个很好的经验法则。

![图片 109](img/index-278_1.png)

**清单 9-15.** 烘焙 Cookie

```python
import System

def Page_Load(sender, e):
    Response.Cookies["ironPythonCookie"]["dateTimeValue"] = System.DateTime.Now.ToString()
```

使用 Cookie 的一个好做法是设置过期日期；在你选择的日期之后，Cookie 将被用户的浏览器自动丢弃。过期日期显然会有所不同，具体取决于应用程序的需求；对于此示例，我们将过期日期设置为未来一年（清单 9-16）。

**清单 9-16.** 烘焙带有过期日期的 Cookie（续）

```python
import System

def Page_Load(sender, e):
    Response.Cookies["ironPythonCookie"]["dateTimeValue"] = System.DateTime.Now.ToString()
    Response.Cookies["ironPythonCookie"].Expires = System.DateTime.Now.AddDays(365)
```

现在我们可以查看 Cookie 的内容，看看是否成功（图 9-1）。

**图 9-1.** 成功将 Cookie 添加到当前会话。注意 2010 年的过期日期。

**提示** 我是如何生成图 9-1 中的输出的？我使用了 Firefox 的 Web Developer Toolbar 附加组件，在撰写本文时，可从 `https://addons.mozilla.org/en-US/firefox/addon/60`（版本 1.1.6）获取。这是一个在 Firefox 中非常流行且强大的工具，可以为你节省大量开发时间；最棒的是它的价格：完全免费。

## 读取 Cookie

将信息存储在 Cookie 中只是成功了一半（好吧，如果考虑到删除 Cookie，那只是三分之一，我们接下来会介绍）。如果你想检索 Cookie 的值，在尝试之前应始终检查该 Cookie 是否存在；如果用户禁用了 Cookie，它将不存在，并且会抛出异常（清单 9-17）。

**清单 9-17.** 读取 Cookie

```python
import System

def Page_Load(sender, e):
    Response.Cookies["ironPythonCookie"]["dateTimeValue"] = System.DateTime.Now.ToString()
```