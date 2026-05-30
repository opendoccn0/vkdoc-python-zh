# 首先检查 Cookie 是否存在

```python
if (Response.Cookies["ironPythonCookie"] == None):
    pass
else:
    Response.Write(Response.Cookies["ironPythonCookie"]["dateTimeValue"])
```

**提示** 为什么不直接用 `Try-Catch-Finally` 块来包装读取 Cookie 的调用呢？在本书前面讨论异常时，我曾提到通常不建议围绕异常来构建代码。在这种情况下，简单地检查是否为 `None`（`null`）就足够了。根据定义，异常应该只存在于异常情况。Cookie 不存在并非异常情况，它只是一种我们应当测试的正常可能性。

## 第 9 章 IronPython 秘籍

### 删除 Cookie

在用户机器上存储 Cookie 固然很好。但如果你想彻底删除那个 Cookie，会发生什么呢？

惊喜——你做不到！实际上，这只说对了一半。你无法直接从用户机器上删除 Cookie。但你可以将该 Cookie 的过期时间设置为过去的时间，这会触发用户的浏览器为你删除该 Cookie（列表 9-18）。

**列表 9-18.** 删除 Cookie

```python
import System

def Page_Load(sender, e):
    Response.Cookies["ironPythonCookie"].Expires = System.DateTime.Now.AddDays(-1)
```

### 在会话状态中存储数据

根据定义，HTTP 是一种无状态协议。正因如此，在很长一段时间里，网页都是静态的（坦白说，相当乏味）。我们已经取得了长足的进步，服务器技术使我们有了在请求之间持久化数据的选项。在 .NET 中，其中一种方式就是会话状态。

会话状态是内存中的一个临时存储库，你可以在其中存储对象和数据，以便在多个页面之间使用。它最适合存储小型对象和数据。

此外，默认情况下会话有过期时间（通常约为 20 分钟），所以不要想当然地认为会话中的信息会一直存在。

**列表 9-19.** 在会话状态中存储数据

```python
import System

def Page_Load(sender, e):
    Session["myName"] = "Alan Harris"
    Response.Write(Session["myName"])
```

会话状态在所有情况下都是完美的解决方案吗？并非如此。假设你为你时髦的新应用程序创建了一个三页的注册表单，并且在每一步都将所有数据存储在会话状态中。一个正在填写你超棒的新注册表单的用户，如果中途离开 30 分钟，当用户离开期间会话过期，那么用户将不得不从头开始。

不要因此而气馁，放弃使用会话状态。它比 Cookie 更安全，因为其中包含的信息永远不会传输到客户端（它存储在服务器端内存中），并且它可以解决很多问题。

**提示** 根据你的配置和环境，你实际上可以将会话数据持久化到数据库中，使其基本上成为永久数据，或者你可以将其存储在与应用程序运行服务器完全不同的另一台服务器的内存中。由于需要额外的配置和软件要求，我在此选择介绍最简单（也是最常见）的会话配置。有关会话配置方式的更多信息，请参阅 MSDN 上关于此主题的文章，网址为 `http://msdn.microsoft.com/en-us/library/ms972429.aspx`。

### 以编程方式添加 Web 控件

在 .NET 中，你可以在运行时动态定义页面；你不必预先构建整个页面。该框架有一个名为 `PlaceHolder` 的控件，它作为一个容器，用于在运行时轻松填充控件。`PlaceHolder` 控件本身没有外观；当你将其添加到页面时，不会向用户发送任何新的标记。它纯粹是一个抽象容器。

要使用它，我们首先需要将其添加到页面的 HTML 标记中（列表 9-20）。

**列表 9-20.** 在 `Default.aspx` 中以编程方式添加 Web 控件

```html
<%@ Page Language="IronPython" CodeFile="Default.aspx.py" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html>
<head runat="server">
    <title>编程控件</title>
</head>
<body>
    <form id="form1" runat="server">
        <asp:PlaceHolder ID="plc1" runat="server"></asp:PlaceHolder>
    </form>
</body>
</html>
```

![图片 110](img/index-282_1.png)

在代码隐藏文件中，我们现在可以向这个 `PlaceHolder` 添加控件（列表 9-21），这些控件将呈现给客户端。

**列表 9-21.** 以编程方式添加 Web 控件（续）

```python
import System

def Page_Load(sender, e):
    lblHello = System.Web.UI.WebControls.Label()
    lblHello.Text = "Hello World!"
    plc1.Controls.Add(lblHello)
```

当用户查看页面时，`Label` 控件会作为 `PlaceHolder` 控件的子元素呈现，并应用你在代码中设置的任何属性（图 9-2）。你可以在运行时添加各种对象，从简单到复杂。此功能（以及随后在代码中其他位置引用这些对象的能力）提供了极其强大的页面创建选项。

**图 9-2.** 标签已呈现，但请注意 `PlaceHolder` 没有标记。

**注意** 你注意到标签被渲染为 `<span>` 标签了吗？`span` 是一个内联元素，在 HTML 和 CSS 控制方面具有一些特定行为。在某些情况下，你可能不希望使用 `span`。框架有一个名为 `HtmlGenericControl` 的控件，我们稍后会介绍，它允许更灵活地控制输出到屏幕的内容。然而，标签始终会渲染为 `span`。

### 告诉 .NET 渲染符合 XHTML 标准的标记

#### 使用 `Web.Config`

默认情况下，.NET 会向客户端发送某种“最低公分母”的标记。出于各种原因，你可能希望标记能通过 XHTML Strict 验证。对此的控制是在 `web.config` 文件中名为 `<xhtmlConformance>` 的元素中设置的（列表 9-22）。将该标签放置在 `web.config` 文件中 `<system.web>` 元素内的任意位置。

**列表 9-22.** 使用 `web.config` 告诉 .NET 渲染符合 XHTML 标准的标记

```xml
<xhtmlConformance mode="Strict" />
```

**提示** 你也可以指定 `Transitional` 或 `Legacy`，不过据我所知，如果你尝试使用 ASP .NET AJAX，`Legacy` 模式会有些古怪。请查看 Scott Guthrie 关于此主题的博客文章，网址为 `http://weblogs.asp.net/scottgu/archive/2006/12/10/gotcha-don-t-use-xhtmlconformance-mode-legacy-with-asp-net-ajax.aspx`。

我们如何知道它生效了？我在上一个代码片段“以编程方式添加控件”的项目中的 `web.config` 文件里添加了该标签。如果你查看该片段的输出标记，你会看到 `Form` 标签同时具有 `name` 和 `id` 属性；这对于 XHTML 1.0 Strict 是无效的。比较图 9-3 中的结果，你会看到 `name` 属性不再出现在 `Form` 标签中。输出现在被指定为符合 Strict 标准。很多时候这些变化相对较小，但有时可能非常显著。如果你计划以 XHTML 1.0 Strict 为目标，我建议你在创建项目后立即在 `web.config` 中设置该属性。如果你不这样做，并且构建了 CSS 来设计页面样式，你可能会发现在应用该属性后 CSS 不再起作用，从而导致更多的工作。尽早设置它，省去你的麻烦（尽管你完全不需要设置它）。

![图片 111](img/index-284_1.png)

**图 9-3.** 标记已更改为符合标准。

### 通过 `HtmlGenericControl` 实现自定义 HTML

之前我们研究了如何以编程方式向网页添加控件；具体来说，我们添加了一个标签，它被渲染在 `<span>` 标签之间。如果你需要对生成的标记有更多控制，可以使用 `HtmlGenericControl` 来输出特定的标签。

和之前一样，我们需要在页面上放置一个*占位符*来容纳我们将要添加的控件（如清单 9-23 所示）。

**清单 9-23.** *通过 `HtmlGenericControl` 实现自定义 HTML*

```html
<%@ Page Language="IronPython" CodeFile="Default.aspx.py" %>

<!DOCTYPE html PUBLIC "- //W3C//DTD XHTML 1.0 Transitional//EN"➥

"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html >

<head runat="server">

<title>编程式控件</title>

</head>

<body>

<form id="form1" runat="server">

<asp:PlaceHolder ID="plc1" runat="server"></asp:PlaceHolder>

</form>

</body>

</html>
```

![图片 112](img/index-285_1.png)

**262**

第 9 章 n﻿ IrONpYthON 秘籍

添加了*占位符*之后，添加 `HtmlGenericControl` 的语法与以编程方式添加任何其他控件的方法非常相似。请注意，我们可以选择指定要呈现的标签类型；在本例中，我们将呈现一个 `h1` 标签（如清单 9-24、图 9-4 所示）。

n**注意** 如果你不指定要呈现的标签类型，默认情况下它将是一个 `span` 标签。

**清单 9-24.** *通过 `HtmlGenericControl` 实现自定义 HTML（续）*

```python
import System

def Page_Load(sender, e):

    lblHello = System.Web.UI.HtmlControls.HtmlGenericControl("h1")

    lblHello.InnerHtml = "Hello World!"

    plc1.Controls.Add(lblHello)
```

**图 9-4.** *`HtmlGenericControl` 会按照我们作为参数指定的类型进行呈现。*

![图片 113](img/index-286_1.png)

第 9 章 n﻿ IrONpYthON 秘籍

**263**

**通过 `QueryString` 传递信息**

URL 中的 `QueryString` 部分是指文件扩展名之后的那一段（如果存在的话）。在诸如 `http://www.domain.com/default.aspx?id=1&dummy=2` 这样的 URL 中，`QueryString` 参数是 `id` 和 `dummy`。我们可以使用 `QueryString` 在页面之间传递信息（如清单 9-25、图 9-5 所示）。

在尝试对 `QueryString` 参数执行操作之前，检查它是否为空总是一个好主意。此外，由于当用户将鼠标悬停在链接上时，以及用户浏览到该链接后，`QueryString` 在地址栏中都是公开可见的，因此它完全不适用于敏感信息。

**清单 9-25.** *通过 `QueryString` 传递信息*

```python
import System

def Page_Load(sender, e):

    if (Request.QueryString["id"] <> None):

        Response.Write("id 参数的 QueryString 值为 "➥

                       + Request.QueryString["id"])

    else:

        pass
```

**图 9-5.** *你可以使用 `QueryString` 在页面之间传递信息。*

**264**

第 9 章 n﻿ IrONpYthON 秘籍

**缓存机制**

可以说，如今的 Web 性能在很大程度上得益于智能缓存。被*缓存*的数据和页面存储在内存或物理驱动器上，以便更快地检索，从而避免在每个请求时都重新构建。你可以考虑将搜索的结果集存储在缓存中，这样用户在翻看结果页面时就不必每次都查询数据库。这可以大大减轻服务器的负载，在高流量情况下，这*将*决定你网站的成败。明智（但谨慎）地使用缓存可以成为性能的救星。幸运的是，在 .NET 中这非常容易实现（如清单 9-26 所示）。

与 `Session` 状态一样，缓存也有一个你可以调整的过期时间（但一定不要禁用它，也不要将其设置为异常长的生存期；那会很快耗尽你的资源，让你比开始时更糟）。

**清单 9-26.** *缓存机制*

```python
import System

def Page_Load(sender, e):

    if (Cache["id"] <> None):

        Response.Write("缓存中 id 变量的当前值为 "➥

                       + Cache["id"].ToString() + "。")

    else:

        Cache["id"] = 12345

        Response.Write("已向缓存中插入一个值。")
```

n**提示** 这是检查空值非常重要的时刻之一。如果你在没有值的情况下对 `Cache["id"]` 元素调用 `.ToString()`，.NET 将抛出异常，你会看到非常难看的黄屏死机。

第一次运行清单 9-26 中的代码时，缓存中没有任何名为 `id` 的内容，因此你将看到如图 9-6 所示的输出。

![图片 114](img/index-288_1.png)

![图片 115](img/index-288_2.png)

第 9 章 IronPython 配方

**265**

**图 9-6.** *首次运行时缓存值*

如果刷新屏幕，您应该会看到如图 9-7 所示的输出，这表明代码正在从缓存中检索适当的信息。

**图 9-7.** *从缓存中检索数据*

**提示** .NET 缓存存储在正在运行的 ASP.NET 工作进程中。当您运行仅在单台服务器上运行的 Web 应用程序时，缓存工作正常。如果您要横向扩展至多台 Web 服务器，分布式缓存解决方案是更好的选择。在这种情况下，使用 .NET 缓存的命中率可能过低，甚至不值得考虑。

**266**

第 9 章 IronPython 配方

**在运行时设置 HTML 属性**

在某些情况下，作为开发人员，您可能希望在特定控件上执行运行时任务；例如，您可能想为按钮附加一点 JavaScript，或者更改文本框的 CSS 类等。.NET 通过使用*属性*来提供此功能。

您可以修改元素 HTML 中的多种属性。在此示例中，我们将为按钮附加一段 JavaScript，以便用户单击按钮时弹出消息框。首先，我们需要创建一个包含按钮控件的页面（清单 9-27）。

**清单 9-27.** *在运行时设置 HTML 属性*

```html
<%@ Page Language="IronPython" CodeFile="Default.aspx.py" %>

<!DOCTYPE html PUBLIC "- //W3C//DTD XHTML 1.0 Transitional//EN"➥

"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html >

<head runat="server">

<title>程序化控件</title>

</head>

<body>

<form id="form1" runat="server">

<asp:Button ID="btnSubmit" runat="server" Text="点击我！" />

</form>

</body>

</html>
```

如果运行此代码，您将看到类似图 9-8 所示的页面输出。单击按钮只会导致页面回发，但除了快速闪烁外，您不会看到任何特定事件发生。

![Image 116](img/index-290_1.png)

第 9 章 IronPython 配方

**267**

**图 9-8.** *除了回发之外，该按钮几乎没有其他功能。*

现在，在代码隐藏文件中，我们可以修改控件以添加一点 JavaScript，以便在单击按钮时弹出消息（清单 9-28）。

**清单 9-28.** *在运行时设置 HTML 属性（续）*

```python
import System

def Page_Load(sender, e):

    btnSubmit.Attributes.Add("onclick", "javascript:alert('已动态添加！');return false;")
```

再次运行代码，当单击按钮时，将出现消息“已动态添加！”供用户点击（图 9-9）。

![Image 117](img/index-291_1.png)

**268**

第 9 章 IronPython 配方

**图 9-9.** *附加 JavaScript 增强了按钮的客户端行为。*

**提示** 即使 JavaScript 对您来说像天书一样，`alert()` 方法的功能可能也相当直接。但末尾的 `return false;` 是怎么回事？如果您删除这部分，您会注意到页面将进行回发。请随意尝试；我们将在下一个代码片段中使用此功能。

**使用 JavaScript 确定服务器端操作**

JavaScript 不仅仅用于向客户端发送数据；我们也可以用它来获取信息。最直接的方法之一是通过 JavaScript 的 `confirm()` 方法，它会显示一个“确定”和“取消”窗口，供用户做出决定。

我们可以使用上一个示例中的相同 HTML 标记，但我们将修改代码隐藏文件以调整按钮的行为（清单 9-29，图 9-10）。

**清单 9-29.** 在运行时设置 HTML 属性

```python
import System

def Page_Load(sender, e):
    btnSubmit.Attributes.Add("onclick", "javascript:return confirm('您是否要确认此操作？');")
```

![Image 118](img/index-292_1.png)

![Image 119](img/index-292_2.png)

```python
if (IsPostBack):
    Response.Write("您已确认操作！")
else:
    pass
```

**图 9-10.** 确认结果反映在代码隐藏操作中。

**屏幕抓取**

*屏幕抓取*是指编写代码，通过加载网页本身来读取其标记的过程。它有多种用途，有些是合法的，有些则不然。最广为人知（且极其有益）的用途之一是在搜索引擎中。搜索引擎读取 HTML 页面的内容，运用多种过滤技术提取关键词，并对内容之间的关联性做出逻辑判断。

在 .NET 中进行屏幕抓取非常简单。你只需打开与页面的连接，获取标记，然后执行所需的任何处理。让我们打开 Google 的主页，并将内容粘贴到我们页面的一个控件中。首先，我们需要设置一个页面来容纳该内容（清单 9-30）。

**清单 9-30.** 屏幕抓取

```html
<%@ Page Language="IronPython" CodeFile="Default.aspx.py" %>
<!DOCTYPE html PUBLIC "- //W3C//DTD XHTML 1.0 Transitional//EN"➥
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html >
<head runat="server">
    <title>程序化控件</title>
</head>
<body>
    <form id="form1" runat="server">
        <asp:Literal ID="litContent" runat="server" />
    </form>
</body>
</html>
```

现在我们可以打开 Google 的主页并将其呈现在我们的页面上（清单 9-31，图 9-11）。

**清单 9-31.** 屏幕抓取（续）

```python
import System
import System.Net
import System.IO

def Page_Load(sender, e):
    request = System.Net.HttpWebRequest.Create("http://www.google.com")
    response = request.GetResponse()
    sr = System.IO.StreamReader(response.GetResponseStream())
    litContent.Text = sr.ReadToEnd()
    sr.Close()
```

![Image 120](img/index-294_1.png)

**图 9-11.** 抓取并显示在我们页面中的 Google 主页内容

**注意** 为什么图片缺失了？Google 的主页正在相对于其文档的正确位置查找这些图片，这意味着这些链接在我们的本地机器上无法工作。屏幕抓取是一门不完美的艺术！通常，你不太可能以这种方式进行抓取；更常见的是，为了查找页面内的链接或内容，并收集这些信息以供其他地方使用。

**设置表单的默认按钮**

应用程序开发过程中的一项常见任务是设置表单的默认按钮，以便当用户按下 Enter 键时，触发特定的按钮事件。你可以通过设置页面表单的 `DefaultButton` 属性轻松实现这一点（清单 9-32）。

**清单 9-32.** 设置表单的默认按钮

```html
<%@ Page Language="IronPython" CodeFile="Default.aspx.py" %>
<!DOCTYPE html PUBLIC "- //W3C//DTD XHTML 1.0 Transitional//EN"➥
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html >
<head runat="server">
    <title>程序化控件</title>
</head>
<body>
    <form id="form1" runat="server" defaultbutton="btnLogin">
        用户名: <asp:TextBox ID="txtName" runat="server"></asp:TextBox>
        密码: <asp:TextBox ID="txtPassword" runat="server"➥
        TextMode="Password"></asp:TextBox>
        <asp:Button ID="btnLogin" runat="server" Text="登录" />
        <asp:Button ID="btnCancel" runat="server" Text="取消" />
    </form>
</body>
</html>
```

**注意** 对于这个示例，你不需要在*代码隐藏*文件中添加任何花哨的内容；在 `Form_Load` 方法中使用“pass”即可正常工作。

**查看页面的跟踪信息**

在调试 .NET 应用程序时，查看关于请求的跟踪信息非常有用。此属性可以在 `*.aspx` 页面的最顶部设置（清单 9-33，图 9-12）。

**清单 9-33.** 查看页面的跟踪信息

```html
<%@ Page Language="IronPython" CodeFile="Default.aspx.py" Trace="true" %>
<!DOCTYPE html PUBLIC "- //W3C//DTD XHTML 1.0 Transitional//EN"➥
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html >
<head runat="server">
    <title>程序化控件</title>
</head>
<body>
    <form id="form1" runat="server">
    </form>
</body>
</html>
```

![Image 121](img/index-296_1.png)

**图 9-12.** 最近请求的跟踪信息

**提示** 尽管追踪在性能调优和调试中非常有用，但不应随意使用。在每个请求上收集这些信息会带来性能开销，我建议在生产应用中避免使用。

**执行对 SEO 友好的 301 重定向**

默认情况下，.NET 中的 `Response.Redirect()` 方法是从一个资源到另一个资源的临时重定向。使用不当，这可能会对搜索引擎分配给页面的排名产生负面影响；通常，具有许多入站链接且长期位于同一位置的页面会获得更高的评分。对某个资源的多次临时重定向可能会向搜索引擎表明该内容不会长期驻留，从而导致排名下降。更好的选择是使用 301 重定向，它表示资源已永久移动（列表 9-34）。

**注意** 这当然假设该资源*确实*应该进行永久重定向；如果内容是临时位于某个位置，或者不希望被搜索引擎索引，那么临时重定向不会造成任何损害。这又是需要根据具体情况做出的判断。

![图片 122](img/index-297_1.png)

**列表 9-34.** 执行对 SEO 友好的 301 重定向

```python
newPath = "http://www.mydomain.com/someNewPage.aspx"
Response.Status = "301 Moved Permanently"
Response.AddHeader("Location", newPath)
```

**遍历服务器变量**

大量信息隐藏在发往和来自服务器的请求中。其中一些信息特定于您的机器，一些特定于服务器本身，而大部分则与当前的具体请求相关。

.NET 中的 `ServerVariables` 集合以易于快速检索的格式存储所有这些信息。在我们的示例中，我们将遍历所有服务器变量并将其名称显示在屏幕上（列表 9-35，图 9-13）。

**列表 9-35.** 遍历服务器变量

```python
import System

def Page_Load(sender, e):

    for i in Request.ServerVariables:

        Response.Write(i + "<br/>")
```

**图 9-13.** 此系统的服务器变量完整列表

第 9 章 n IronPython 秘籍

**275**

n**提示** 服务器变量有很多，有些是特定于服务器类型、托管服务（例如 IIS、Apache）以及在该服务上运行的代码的。如果您想知道何时会用到它们，一个很好的例子可能是记录谁在访问您的网页。您可以使用 `Request.ServerVariables["HTTP_REFERER"]` 来查找引用页面，从而了解用户是来自搜索引擎、竞争对手网站等。

您可能已经注意到 `_REFERER` 部分拼写错误。它应该是 `_REFERRER`，但这是一个非常常见的拼写错误，以至于在很久以前就被纳入了 HTTP 规范。您会经常看到它被使用，因为浏览器背后的开发者们越来越努力地遵循 HTTP 规范文档。

**总结**

就是这样！我们正式完成了。希望在本章中，我能够为您提供大量可重用的 IronPython 构建块，您可以轻松地将它们放入应用程序中直接使用，或者作为更复杂操作和设计的起点。

我们涵盖了控制台、桌面和 Web 应用程序开发任务，以及每种开发类型中的具体技巧和窍门。我衷心感谢您与我一起踏上这段动态语言的探索之旅；IronPython 是.NET 中一个令人兴奋的补充，并且正在飞速发展。对于像我这样固守静态语言的开发者来说，IronPython 是一次真正的学习经历，也是一次个人挑战，让我暂时放下旧方法，尝试新事物。我希望它也能为您打开像为我打开的那样多的门。

索引

**数字和符号**

程序集, 65

第三范式, 164

属性，运行时设置，第 266–268 页

301 重定向，第 273 页

自动更新，第 207 页

反斜杠（`\`）字符，第 56 页

**B**

加号（`+`），第 86 页

下划线（`_`）字符，第 101 页

基类

抽象，第 120–125 页，第 140–147 页

用于插件，第 140–147 页

**A**

继承自，第 243 页

`abs()` 函数，第 26 页

在 IronPython 中，第 128–130 页

绝对值，第 26 页

多态性，第 119–130 页

抽象基类，第 120–125 页，第 140–147 页

布尔值，第 48 页

访问器，第 124 页

断点，第 77 页

活动服务器页面 (ASP)，第 207 页

浏览器大战，第 206 页

应用程序

冒泡排序，第 252 页

添加文件操作，第 100–101 页

内置逗号，第 37 页

向菜单栏添加，第 97–99 页

内置函数，第 26–37 页

高级开发，第 119–161 页

业务层，第 21–22 页

代码设计，第 91–93 页

业务逻辑，第 186 页

控制台，第 63 页，第 244 页

按钮控件

创建复杂，第 44–46 页

命名，第 72–73 页

设计，第 81 页

在窗体上设置默认，第 271–272 页

桌面，第 206 页

连接，第 73 页

开发，第 82–117 页

**C**

对话框窗口，第 101–102 页

退出代码，第 116 页

C#，第 3–4 页，第 119 页

规划，第 80–81 页

从 C# 调用 IronPython 代码，第 130–131 页，

重构，第 93–97 页

第 134–140 页

Web。*参见* Web 开发

多态性，第 119–128 页

应用层，第 22 页

语法，第 122 页

参数

缓存，第 264–265 页

命令行，第 246–247 页

驼峰式大小写，第 124 页

传递，第 148–151 页

层叠样式表 (CSS)，第 204–206 页

数组，第 30 页，第 41 页，第 45 页

大小写敏感性，第 78 页

ASCII 值，第 27 页，第 32 页

类型转换，第 20 页

ASP .NET 服务器控件，第 210 页

字符

ASP .NET 网页

转义，第 39–41 页

开发，第 207–213 页

从字符串中提取，第 41–42 页

表单创建，第 217–224 页

返回字符串中的字符数，第 42 页

`.aspx` 文件扩展名，第 207–213 页

`_CheckIfFileIsDirty()` 方法，第 114 页

**277**

**278**

索引

`chr()` 函数，第 27 页

公共语言基础结构，第 3–4 页

CIL。*参见* 公共中间语言

公共语言运行时 (CLR)，第 2–4 页，

类

第 79–80 页

继承，第 243 页

公共组件，第 71 页

实例化，第 53 页

连接，第 18 页，第 244–245 页

多重继承，第 55 页

条件语句，第 19–20 页，第 26 页

命名，第 52 页

`confirm()` 方法，第 268 页

OOP 和，第 48–59 页

连接池，第 179–180 页，第 187 页

类文件，创建，第 74 页

连接。*参见* 数据库连接

类库，第 133 页

连接字符串变量，第 179–180 页

添加引用，第 134–140 页

控制台应用程序，第 63 页，第 244 页

依赖关系，第 140 页

控件

类模板，第 74–75 页

命名，第 72–73 页，第 82 页

客户端代码，第 206 页

定位，第 86 页

`.Close()` 方法，第 109 页

调整大小，第 85–88 页

CLR。*参见* 公共语言运行时

连接，第 72–73 页

CLR 程序集，导入，第 65 页

控制结构，第 15 页

`clr` 模块，第 28 页

数据类型之间的转换，第 241–242 页

代码

`Convert` 类，第 241–242 页

断点，第 77 页

Cookie

从 C# 调用 IronPython，第 130–131 页，

创建，第 254–256 页

第 134–140 页

删除，第 257 页

清理，第 74–78 页

过期日期，第 255 页，第 257 页

客户端，第 206 页

读取，第 256 页

内聚性，第 44 页

耦合，第 43–44 页

耦合，第 43–44 页

CPython，第 3 页，第 41 页，第 45 页

解耦，第 81 页

跨页面数据，访问，第 225–226 页

为应用程序设计，第 91–93 页

跨页面回发，第 222–224 页

重复，第 95 页

跨站脚本 (XSS) 攻击，第 235–238 页

错误，第 50 页，第 76 页

CRU 操作，第 80 页

内联编写方法，第 210 页

密码学，第 35 页

分离为方法，第 43–44 页

CSS（层叠样式表），第 204–206 页

服务器端，第 206 页

`customErrors` 标签，第 233 页，第 234 页

代码隐藏文件，第 210 页

通过 `HtmlGenericControl` 自定义 HTML，

代码注释，第 137 页

CodePlex 网站，第 11 页，第 67 页，第 208 页

代码片段，第 239–240 页

**D**

数据

列，第 163 页

访问跨页面，第 225–226 页

添加，第 193–194 页

缓存，第 264–265 页

命令行参数，检索，第 246–247 页

删除，第 173–174 页，第 195 页

`CommandType` 参数，第 188 页

插入到表中，第 169–171 页

逗号分隔值 (CSV)，第 184–186 页

修改现有，第 172–173 页

注释，第 137 页

规范化，第 164 页

公共控件选项卡，第 71 页

从表中检索，第 171–172 页

公共中间语言 (CIL)，

存储在 Cookie 中，第 254–256 页

第 2–4 页，第 79 页

索引

**279**

存储在会话状态中，第 257–258 页

文档

存储在视图状态中，第 214–215 页

创建新，第 112–115 页

验证，第 191 页

打印，第 110–111 页

可见性，第 5 页

鸭子类型，第 130 页

数据库连接，第 105 页，第 179 页，第 251–252 页

重复代码，第 95 页

数据库

动态类型语言，第 6–7 页，第 77 页，

访问数据，第 187–190 页

第 119–120 页

连接池，第 179–180 页，第 187 页

动态类型，第 17–19 页

创建，第 167 页

设计，第 164–165 页

**E**


打开连接，第 251–252 页

元素，对执行冒泡排序，第 252 页

参数化查询，第 175–176 页

封装，49

示例，165–169

`EngineManager` 类，135, 137–138,

`SQL`，163–180

145–146

数据库表。*参见* 表

枚举，28, 245–246

数据定义语言 (`DDL`)，168

错误代码，233

数据层

错误处理，21–26, 230–234

创建，186–201

代码中的错误，50, 76

功能，22

转义字符，39–41

`dataManager` 类，187–189

事件驱动编程模型，64

数据修改语言 (`DML`)，168

触发事件，86

数据提供程序，251

异常处理，24–26, 191–193

数据存储，163, 184–186

异常，21–24, 256

数据流，102

`Execute` 方法，137–138, 145–146, 149

数据类型，15

`ExecuteNonQuery()` 命令，170

类型转换，241–242

`ExecutePlugin` 方法，143–146, 148–149

不可变类型，45

退出代码，116

`.NET`，60

`Exit` 命令，116

调试，77

`exit()` 方法，54, 57

十进制数，31

可扩展标记语言。*参见* `XML`

解耦代码，81

可扩展性，4

`DefaultButton` 属性，271–272

**F**

`DELETE` 命令，173–174

桌面应用程序，206

`Facebook`，206

对话框窗口，101–102, 105

文件系统，105

`dict()` 函数，27–28

`File` 类，105

字典，27–28, 32–33, 45

`File.OpenText()` 方法，105

`dir()` 函数，28–29

文件操作，29, 100–101

磁盘

`fileOperations` 类，113, 115

从磁盘读取，103–105

文件

保存到磁盘，106–109

代码隐藏文件，210

`DLL Hell`，207

列出文件夹中的文件，247–248

`DML`。*参见* 数据修改语言

打开文件，101–102

文档字符串，91, 92

覆盖文件，106

创建文档对象，113–114

打印文件，110–111

从文件读取，105

保存到文件，106–109

**280**

索引

`FileSystemWatcher` 对象，152, 156–158

`HTML` 属性，运行时设置，

`finally` 块，25–26

266–268

`find` 方法，45

`HtmlGenericControl`，260, 261

`Firebug`，218

`HTML`（超文本标记语言），

定点数，46

203, 261

浮点数，34, 37, 46–47

`HTTP` 请求，216

列出文件夹中的所有文件，247–248

`Hugunin, Jim`，2

字体更改，116

外键，164

**I**

`for` 循环，30–31

`ID` 属性，210

格式化输出，39–41

`IDE`（集成开发环境），63

表单

向表单添加对象，71

`IIS`（互联网信息服务），205，

向表单添加“感谢”页面，221–222

创建简单表单，217–220

不可变数据类型，45

跨页面回发，222–224

`import` 命令，51

表单开发，82–90

`Imports` 语句，77

继承

从基类继承，243

从表单提取字符，41–42

多重继承，55

表单实现，64–66

对象继承，49

表单输入验证，226–230

`Initialize` 方法，136–137

表单介绍，70–72

内联方法，210

表单控件命名，72–73

`input()` 函数，21

表单定位，86

输入验证，226–230

表单大小调整，70, 85–70, 88

`INSERT INTO` 命令，169–171

设置表单默认按钮，271–272

`form` 标签，216, 260

`IronPython` 安装，11–12

`FSWatcher` 应用程序，151–160

实例化，53

内置函数，26–37

整数，17–19

整数值，32, 46

**G**

集成开发环境 (`IDE`)，63

`GET`，216

集成，4

`GetBoolean` 方法，171

接口，55

`GetChar` 方法，171

互联网的影响，203

`GetCommandLineArgs()` 方法，246–247

`Internet Explorer 7`，206

`.GetFiles()` 方法，247–248

互联网信息服务 (`IIS`)，205，

`GetString` 方法，171

`Google Mail`，206

解释器，50, 52

细粒度方法，43–44

`int()` 方法，20, 32

`GroupBox`，153–154

`IPEngine` 类库，133

**H**

`ipy.exe`，12

`Hello World!` 程序，16

`IronPython`

`help()` 函数，31

高级特性，39–62

十六进制数，31–32

优势，4–5

`hex()` 函数，31–32

基类，128–130

高级语言，5

与 `CPython` 的兼容性，41, 45

索引

**281**

创建，2–3

**M**

下载与安装，11–12

机器码，5

作为动态类型语言，6–7,

魔法数字，245

17–19

`MapQuest`，206

安装，11–12

`math` 模块，35

解释器，50, 52

`max()` 函数，33

介绍，1–14

创建菜单栏，97–99

陷阱，5

`MenuStrip`，97

作为插件引擎，130–160

`MessageBox` 对象，114

多态性，128–130

`MessageBox.Show` 对象，114

语法，15–38

元数据，181

系统要求，10–11

方法

`IronPython 2.0`，11

细粒度方法，43–44

`IronPython` 应用程序。*参见* 应用程序

松散耦合方法，44

`IronPython` 类，编写基本类，152

方法命名，92, 100

`IronPython` 代码，从 `C#` 调用，130–

私有，101

131, 134–140

*另请参阅具体方法*

`IronPython.dll`, 131

`Microsoft Developer Network`, 92

`IronPython` 解释器，12–14

`Microsoft.Scripting.Core.dll`, 131

`IronPython.Modules.dll`, 131

`Microsoft.Scripting.dll`, 131

`IronPython Studio`, 63–78

`min()` 函数，33

优势，68, 71

模块，导入，23

下载与安装，66–70

`Multiline` 属性，85

错误检测，76

现成代码模板，74–75

多重继承，55

多线程软件开发，251

`IsDirty()` 方法，112

修改器，124

迭代，30–31

`MySpace`, 206

**J**

**N**

`JavaScript`, 207, 230, 268–269

名称，控件，72–73

`Jython`, 2

命名空间，52

**K**

本机代码，79

`.NET 3.5`, 10

键盘快捷键，97

`.NET` 代码模块，导入，28

键

`.NET` 数据类型，60

外键，164

`.NET` 框架，2–4

主键，164

其提供的样板代码，101

键值对，45

跨页回发，222–224

**L**

数据库连接与，165

语言无关性，3

`IIS` 集成与，206

`len()` 函数，32, 42

信息来源，92

`list()` 函数，28, 32–33

与 `Python` 混合使用，61–62

列表，迭代，30–31

引用类型，60

`Literal` 控件，210–212

`System.IO` 命名空间，105

逻辑错误，21–22

验证控件，227–230

低级语言，5

值类型，60

**282**

索引

`.New()` 方法，113, 114

**P**

换行符，添加，40–41

`Page` 指令，209

`New` 菜单选项，112–114

参数化查询，175–176

规范化数据，164

参数，44, 148–151

`NullReferenceException`, 249

父解决方案，131

空值，264

按引用传递，92–93

数字

性能问题，5

十进制，31

圆周率 `pi`, 35

定点数，46

`PlaceHolder` 控件，258–261

插件架构，130–160

浮点数，34, 37, 46–47

优势，147–148

十六进制，31–32

应用示例，151–160

整数，46

基类，140–147

幻数，245

调用 `IronPython` 代码，134–140

伪随机数，35

创建，131–133

随机数，35



四舍五入，36–37

用于测试的 IronPython 类，

**O**

138–140

重载方法，148–151

项目创建，131–133

对象处理，多态与，

插件，131

119–130

Points, 87

对象实例化，53

多态

`ObjectOperations` 对象，135

在 IronPython 中，128–130

面向对象编程 (OOP)，

OOP 与，119–130

48–59

原则，49

代码示例，49–59

在静态类型语言中，

封装，49

119–128

继承，49, 55

POST, 216, 220

多态，49

回发，216, 218, 222–224

对象，48–49

`PostBackUrl` 属性，223

通用，71

`pow()` 函数，34

显示字符串表示形式，240

表示层，22

封装，49

主键，164

继承与，49, 55

`PrintDialog`, 110–111

.NET, 60

`_PrintDocument` 处理程序，111

按引用传递，92–93

`PrintDocument` 对象，111

按值传递，93

私有方法，指示，101

多态与，49

程序执行，条件语句与，19–20

打开对话框窗口，101–102

程序流程，7

`OpenFileDialog`, 107

项目生成顺序，140

`open()` 函数，29

原型设计，4

`Open` 函数，101–103, 106

伪代码，4

操作，计时，253–254

伪随机数，35

`ord()` 函数，27, 33–34

Python, 1–2, 140

输出，格式化，39–41

索引

**283**

**Q**

搜索引擎优化 (SEO)，224

二次公式，34

搜索引擎，屏幕抓取与，

查询，参数化，175–176

269–270

`QueryString`, 263

安全问题，174–176, 234–238

引号，转义，39–41

`SELECT` 命令，171–172

`self` 参数，50, 53

**R**

语义，5

`random()` 函数，35

关注点分离，43–44

`random` 模块，35, 36

`Server.HtmlDecode`, 238

随机数，35

`Server.HtmlEncode`, 237

`randrange()` 函数，36

服务器端代码，206

`raw_input()` 函数，20, 21, 244

服务器端操作，使用 JavaScript 确定，

可读性，4, 7–8

268

`.ReadToEnd()` 方法，105

服务器变量，循环遍历，274–275

记录，163

`ServerVariables` 集合，274–275

添加，169–171, 193–194

`Session` 状态，在其中存储数据，257–258

删除，173–174, 195

会话劫持，235–238

检索，171–172

`SetDirty()` 方法，112, 115

选择全部，172

单例设计模式，实现，

更新，172–173

249–251

重构，96–97

`_singletonInstance` 变量，251

引用类型，60

软件开发，43–44

关系数据库管理系统

软件开发生命周期 (SDLC)，

(RDBMS)，163

79–80

关系，在面向对象编程中，56

源代码，SQL 在其中的使用，176–177

`RequiredFieldValidator`，227–230

`span` 标签，261, 260

`Response.Redirect()` 方法，221, 273

`SqlConnections`，179

`Response.Write()` 方法，236, 237

`SqlDataReader`，171, 172, 179

`return` 关键字，43–44

SQL 注入，21

Rossum, Guido van，1

SQL 注入攻击，174–176

`round()` 函数，36–37

SQL Server，163

四舍五入，36–37

连接池，179–180

行，163

登录到，166

RSS 源，使用 XML 检索，181–183

查询执行，由，177

SQL Server 2008，11

**S**

SQL（结构化查询语言），21，

`Sandbox` 项目，63

163–180

另存为菜单选项，107

`DELETE` 命令，173–174

`SaveFileDialog`，107

`INSERT INTO` 命令，169–171

`Save` 方法，107

示例数据库，165–169

保存操作，106–109

屏幕抓取，269–271

存储过程，176–179

`ScriptEngine` 类，131, 135

`TRUNCATE TABLE` 命令，174

`ScriptScope` 对象，135

`UPDATE` 命令，172–173

`ScriptSource` 对象，135

状态，会话，257–258

滚动条，116

静态类型语言，6–8, 119–128

**284**

索引

`StopWatch` 类，253–254

行，163

存储过程，176–179, 186

更新，172–173

流，102

标签，XML，181

`StreamWriter` 对象，109

测试平台，63

`StringBuilder` 类，244–245

文本，存储在 `ViewState` 中，214–215

`String.IsNullOrEmpty()` 方法，248–249

`TextChanged` 事件，115

字符串操作，39–43

`Timer` 控件，158

字符串，16

工具箱，71

检查其状态，248–249

`.ToString()` 方法，105, 124, 145, 240, 242

连接，18, 244–245

跟踪信息，查看，272–273

确定其长度，42

`TRUNCATE TABLE` 命令，174

将对象显示为，240

`try-catch` 块，25, 231

转义，39–41

`try-catch-finally` 块，24–26, 29

从中提取字符，41–42

字体，116

结构化查询语言。*参见* SQL

样式表，CSS，204–206

语法，15–38

**U**

内置函数，26–37

下划线 (`_`) 字符，101

C#，122

`uniform()` 函数，36, 37

条件语句，19–20

`UPDATE` 命令，172–173

用户输入

控制结构，15

从控制台检索，244

数据类型，15

验证，226–230

错误处理，21–26

用户界面，更新，103

错误，21–22, 50

`using` 关键字，126

异常处理，24–26

`using` 语句，77

异常，21–24

工具类，75, 77

整数，17–19

`sys` 模块，28

字符串，16

**V**

`System.Convert.ToString()` 方法，242

验证，226–230

`System.Data` 命名空间，165

值类型，60

`System.Environment.GetCommand`

变量，服务器，274–275

LineArgs()` 方法，246

`ViewState`，213–215

`System.IO` 命名空间，105

Visual Studio，在其中创建网站，

系统要求，10–11

207–213

Visual Studio 2008，10

**T**

**W**

表，163

监视，77

向其中添加记录，169–171, 193–194

Web 应用程序，206

列，163

`web.config` 文件，232–234, 260

创建，168–169

Web 控件，以编程方式添加，

从中删除记录，173–174, 195

258–260

设计，164–165

Web Developer 工具栏，256

外键，164

Web 开发

用数据填充，169

错误处理，230–234

主键，164

表单创建，217–224

从中检索数据，171–172

历史，203–207

索引

**285**

安全问题，234–238

Windows，自动更新，207

验证，226–230

单词查找应用程序（示例），44–46

在 Visual Studio 中，207–213

Web 页面

**X**

访问跨页数据，225–226

`X-DLR-Version` 服务器变量，220

`.aspx`，207–213

符合 XHTML 标准的标记，260

跨页数据，225–226

`<xhtmlConformance>` 标签，260

开发，207–213

XML（可扩展标记语言），

错误处理，使用，230–234

180–184

HTML，203–204, 263

格式化规则，181

回发，216, 222–225

优缺点，181

重定向，273

使用其检索 RSS 源，181–183

屏幕抓取，269–271

示例文档，180–181



无状态，213, 257

将文件写入磁盘，183–184

静态，203

`XmlTextReader`，183

查看其跟踪信息，

**Y**

272–273

YouTube，206

`ViewState`标签和，213–215

**Z**

Web 服务器，206

基于零的数组，41, 45

`WHERE`子句，173

您需要随附电子书

购买本书后，您只需支付 10 美元即可购买随附的 PDF 版本电子书。随身携带这本轻便的电子书。

我们相信这本 Apress 书籍将非常实用，以至于您会想随身携带它，这就是为什么我们向现在购买本书的客户提供 10 美元的随附电子书（PDF 格式）。PDF 版本方便且可完全搜索，任何内容丰富、页数繁多的 Apress 书籍的 PDF 版本都是您编程库的宝贵补充。您可以轻松查找和复制代码——或者通过在说明和应用程序之间快速切换来执行示例。甚至同时处理甜甜圈、无糖汽水和复杂代码，使用免提电子书也变得简单！

购买本书后，获取 10 美元的随附电子书很简单：

1. 访问`www.apress.com/promo/tendollars/`。
2. 填写基本注册表，以接收一个关于本书的随机生成问题。
3. 在 60 秒内正确回答问题，您将收到一个促销代码，可用于兑换 10.00 美元的电子书。

2855 TELEGRAPH AVENUE SUITE 600 BERKELEY, CA 94705

所有 Apress 电子书均受版权保护。未经版权所有者及出版商的书面许可，不得以任何形式或通过任何方式（电子或机械）复制或传播其任何部分，包括影印、录制或任何信息存储或检索系统。购买者可以为自己非商业用途打印全部或部分作品。购买者可以将电子书标题放置在其任何个人计算机上，供其个人阅读和参考。

优惠有效期至 12/09。
