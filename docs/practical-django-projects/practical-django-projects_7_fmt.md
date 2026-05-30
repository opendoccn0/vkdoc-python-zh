# 取消下一行的注释以启用管理后台：

```python
(r'^admin/', include(admin.site.urls)),

(r'^tiny_mce/(?P<path>.*)$', 'django.views.static.serve',

{ 'document_root': '*path*to/tiny_mce/' }),

(r'', include('django.contrib.flatpages.urls')),

)
```

将 `*path*to/tiny_mce` 部分替换为你计算机上 `tiny_mce` 目录的实际位置。例如，如果该目录位于 `*Users*jbennett/javascript/TinyMCE/jscripts/tiny_mce`，则使用该路径。

**注意：生产环境与开发环境中的媒体文件**

在生产环境中，你通常希望避免让同一台 Web 服务器同时处理 Django 和静态媒体文件（如样式表或 JavaScript）。因为 Web 服务器进程需要在内存中保留 Django 代码和应用程序的副本，所以用同一个进程来处理简单的磁盘文件服务任务是一种资源浪费。

目前，我使用的是 Django 内置的一个辅助函数来提供静态文件服务，但请记住，这仅适用于在你自己的计算机上进行开发。在已部署的线上站点中使用它，会严重影响网站性能。当你将 Django 应用程序部署到线上 Web 服务器时，请查阅 [`docs.djangoproject.com/`](http://docs.djangoproject.com/) 上的官方 Django 文档，以获取针对特定服务器设置的说明。

现在，你只需将适当的 JavaScript 调用添加到用于添加和编辑平面页面的模板中。在上一章中，当你填写 `TEMPLATE_DIRS` 设置时，我提到 Django 也可以直接在应用程序内部查找模板，这种能力允许应用程序作者提供默认模板，同时仍允许各个项目使用自己的模板。这正是你在这里要利用的特性。管理后台应用程序不仅设计为使用自己的模板作为后备方案，而且如果你希望进行自定义，它还允许你提供自己的模板。

默认情况下，管理后台应用程序会在多个位置查找模板，并使用它找到的第一个模板。它查找的模板名称按以下顺序排列：

**1.** `admin/flatpages/flatpage/change_form.html`

**2.** `admin/flatpages/change_form.html`

**3.** `admin/change_form.html`

第 3 章 ■ 定制简易 CMS

**25**

**注意：从多个模板中选择**

通常，当你编写 Django 视图（即实际响应 HTTP 请求的函数）时，你会将其设置为使用单个模板来生成输出。（你在本书中编写的应用程序通常只需要为每个视图指定一个模板。）然而，有一个辅助函数 `django.template.loader.select_template`，它接受一个模板名称列表，搜索与该名称匹配的模板文件，并使用它找到的第一个文件。管理后台应用程序正是利用这个辅助函数来实现我在这里所做的这种自定义。如果你在编写应用程序时也需要做同样的事情，请记住这个函数。

管理后台应用程序只提供了此列表中的最后一个模板——`admin/change_form.html`——如果你不提供自定义模板，它将使用该模板进行所有项目的添加和编辑。

但正如你所见，还有其他几个选项。通过使用可能的模板名称列表（而不是单个预构建模板），管理后台应用程序允许你覆盖特定应用程序的界面（在本例中，通过提供模板 `admin/flatpages/change_form.html` 来覆盖 `flatpages` 应用程序），或覆盖特定数据模型的界面（通过提供模板 `admin/flatpages/flatpage/change_form.html`）。现在，你只想自定义一个特定模型的界面。因此，在你的模板目录中，创建一个 `admin` 子目录。然后在 `admin` 目录内创建一个 `flatpages` 子目录，并在 `flatpages` 目录内创建一个 `flatpage` 子目录。最后，将 Django 副本中 `django/contrib/admin/templates/admin/change_form.html` 的 `change_form` 模板复制到 `admin/flatpages/flatpage/` 目录下。

您刚刚创建的目录。

现在，您可以打开模板目录中的 `change_form.html` 模板并进行编辑，为其添加 TinyMCE 所需的 JavaScript。这个模板看起来会相当复杂——事实也确实如此，因为管理应用必须自我调整，以便为任何数据模型提供合适的表单——但您要做的修改却非常简单。在模板的第 6 行，您会看到以下内容：

```
{{ media }}
```

紧接在这行下面，添加以下内容：

```html
<script type="text/javascript" src="/tiny_mce/tiny_mce.js"></script> <script type="text/javascript">

tinyMCE.init({

mode: "textareas",

theme: "simple"

});

</script>
```

这将利用您为提供 TinyMCE 文件而设置的 URL。现在保存文件，然后返回您的网页浏览器。用于添加和编辑平面页面的表单现在将拥有基本的 TinyMCE 编辑器，它已附加到页面内容的文本区域，如图 3-1 所示。

![](img/index-44_1.png)

**26**

第 3 章 ■﻿ 自定义简单 CMS

TinyMCE 的可定制性极强。您可以重新排列编辑工具栏，选择应显示在工具栏上的众多内置控件，添加您自己的控件，并编写新主题来改变其外观。如果您想使用另一个 RTE 或对管理界面进行其他自定义，可以遵循相同的过程。

**图 3-1.** *带有富文本编辑器的平面页面管理表单*

**为 CMS 添加搜索系统**

到目前为止，您一直在使用 Django 自带的应用程序，并对它们使用的模板进行小幅自定义。到目前为止，这已经完成了不少工作，但对于大多数项目，您将需要用 Python 编写自己的应用程序。所以现在，您将为这个简单的 CMS 添加一个新功能——用 Python 编写：一个简单的搜索系统，允许用户输入查询，并返回所有标题或内容匹配的页面列表。

将此功能直接添加到 Django 自带的平面页面应用程序中是可行的，但这并非一个好主意，原因有二：

• 这会使升级 Django 变得麻烦。您添加了 Django 未自带的额外 Python 代码，并且需要在升级过程中保留这些代码。

• 像搜索系统这样有用的功能，以后可能需要扩展以处理其他类型的内容，在这种情况下，将其作为平面页面应用程序的一部分就不太合理了。

第 3 章 ■﻿ 自定义简单 CMS

**27**

因此，让我们将其做成一个独立的应用程序。转到您的项目目录并输入以下命令：`python manage.py startapp search`

就像 `django-admin.py` 的 `startproject` 命令创建了一个新的空项目目录一样，`manage.py` 的 `startapp` 命令会创建一个新的空应用程序模块。

它会在您的项目内创建 `search/` 目录，并向其中添加以下文件：

• `__init__.py`：就像项目目录中的那个一样，这个 `__init__.py` 文件最初是空的。它的作用是表明该目录也是一个 Python 模块。

• `models.py`：此文件将包含为应用程序定义的任何数据模型。在本章稍后部分，您将在此文件中编写您的第一个模型。

• `views.py`：此文件将包含视图函数，这些函数响应 HTTP 请求并完成用户交互的大部分工作。

• `tests.py`：您可以在此处放置单元测试，这些函数可以让您自动验证应用程序是否按预期工作。现在您可以暂时忽略这个文件。（您将在第 11 章中了解更多关于单元测试的内容。）

现在，您只需编写一个简单的视图，因此请打开 `views.py` 文件。第一步是导入您将要使用的内容。Python（以及 Django）的设计理念之一是，您应该能够清晰地看到正在发生的事情，尽可能减少隐式的“魔法”。

因此，每个文件都需要包含 Python 的 `import` 语句，用于从其他 Python 模块引用所需内容。首先，您需要三条 `import` 语句：

```python
from django.http import HttpResponse

from django.template import loader, Context

from django.contrib.flatpages.models import FlatPage
```

这些语句为您编写搜索视图提供了坚实的基础：

• `HttpResponse` 是 Django 用来表示 HTTP 响应的类。当 `HttpResponse` 作为视图的返回值时，Django 会自动将其转换为运行环境下的 Web 服务器所需的正确响应格式。

• `django.template` 中的 `loader` 模块提供了用于指定模板文件名称的函数，该文件（假设它在 `TEMPLATE_DIRS` 指定的目录中）将被定位、从磁盘读取并解析以供渲染。

• `Context` 是一个用于表示模板变量的类。您向它传递一个 Python 字典，其中包含变量的名称及其值。（如果您熟悉其他编程语言，Python 字典类似于某些语言中称为*哈希表*或*关联数组*的东西。）

• `FlatPage` 是代表 CMS 中页面的模型类。

**28**

第 3 章 ■﻿ 自定义简单 CMS

**注意：Python 命名风格**

每种编程语言都有一套关于如何命名事物的标准约定。例如，Java 倾向于使用驼峰命名法，即事物被命名为 `NamesThatLookLikeThis`，而 PHP 则倾向于使用下划线，即 `names_that_look_like_this`。

Python 的标准做法是：类名应使用大写字母开头——因此是 `Context`——并且对于多词名称（如 `HttpResponse` 或 `FlatPage`）使用驼峰命名风格。模块、函数和普通变量使用小写字母，并用下划线分隔名称中的多个单词。遵循此约定将帮助 Python 程序员（包括您）在首次阅读新代码时快速理解。

如果您有兴趣了解更多关于标准 Python 风格的信息，可以在线阅读官方 Python 风格指南，网址为 [www.python.org/dev/peps/pep-0008/](http://www.python.org/dev/peps/pep-0008/)。

现在，您已经准备好编写一个执行基本搜索的视图函数了。以下是代码，将放在您添加的 import 语句下方的 `views.py` 中：

```python
def search(request):
    query = request.GET['q']
    results = FlatPage.objects.filter(content__icontains=query)
    template = loader.get_template('search/search.html')
    context = Context({ 'query': query, 'results': results })
    response = template.render(context)
    return HttpResponse(response)
```

让我们逐行分解这段代码。首先，您使用关键字 `def` 定义了一个 Python 函数。函数名为 `search`，它接受一个名为 `request` 的参数。这将是一个 HTTP 请求（`django.http.HttpRequest` 类的实例），Django 会确保在需要时将其传递给视图函数。

接下来，查看 HTTP GET 变量 `q`，以了解用户搜索的内容。Django 会自动解析 URL，因此像这样的 URL：`http://www.example.com/search?q=foo`

会生成一个 `HttpRequest`，其 `GET` 属性是一个字典，包含名称 `q` 和值 `foo`。然后，您可以像访问任何 Python 字典一样从中读取该值。

下一行执行实际的搜索。`FlatPage` 类与几乎所有 Django 数据模型一样，有一个名为 `objects` 的属性，可用于对该模型执行查询。在这种情况下，您想要过滤所有平面页面，查找那些内容包含搜索词的页面。为此，您使用 `filter` 方法和参数 `content__icontains=query`，并将结果存储在一个名为 `results` 的变量中。这将提供一个与查询匹配的 `FlatPage` 对象列表。

第 3 章 ■﻿ 自定义简单 CMS

**29**

**注意：Django 数据库查找语法**

正如你很快会看到的，Django 数据模型拥有称为字段的特殊属性，这些字段通常对应数据库中列的名称。当你使用 Django 的对象关系映射器（ORM）执行查询时，查询中的每个参数都由字段名和查找运算符组合而成，两者之间用双下划线分隔。

在这个例子中，字段名是 `content`，因为这是 `FlatPage` 模型上代表页面内容的字段（每个 `FlatPage` 还有名为 `title`、`url` 等字段）。查找运算符是 `icontains`，它检查该列中的值是否包含你传递给它的字符串。开头的 `i` 表示该运算符执行不区分大小写的查找，例如，查询 `hello` 会同时匹配 `hello` 和 `Hello`。Django ORM 支持大量其他查找运算符，你将在本书中看到其中许多的实际应用。

现在你已经有了查询和结果，需要生成一些 HTML 并返回一个响应。因此，下一行使用你导入的 `loader` 模块中的 `get_template` 函数来加载一个名为 `search/search.html` 的模板。接下来，你需要给模板提供一些数据来处理，所以创建一个包含两个变量的 `Context`：`query` 是搜索查询，`results` 包含搜索结果。

然后，你使用模板的 `render` 方法，传入你创建的 `Context`，来生成响应的 HTML。最后，你将返回一个包含渲染后 HTML 的 `HttpResponse`。

现在保存 `views.py` 文件。稍后你会回来对其进行一些改进，但现在你需要创建一个模板，以便搜索视图能够生成其 HTML。

进入你的 `templates` 目录，创建一个名为 `search` 的新子目录，并在其中创建一个名为 `search.html` 的文件。接下来，打开 `search.html` 文件并添加以下内容：

```html
<html>
<head>
<title>Search</title>
</head>
<body>
<p>You searched for "{{ query }}"; the results are listed below.</p>
<ul>
{% for page in results %}
<li><a href="{{ page.get_absolute_url }}">{{ page.title }}</a></li>
{% endfor %}
</ul>
</body>
</html>
```

这利用了传递给它的两个变量。它使用 `{{ query }}` 来显示查询，并遍历结果以无序列表的形式显示它们。（记住，你可以通过将变量名包裹在双花括号中，直接在 Django 模板中输出变量。）**30**

第 3 章 ■ 定制简单 CMS

注意，我还使用了一个 Django 模板标签 `for`，它允许你遍历一系列事物并对每个事物执行操作。语法非常简单。实际上，它的意思是：“对于 `results` 变量中的每个 `page`，显示以下 HTML，并用该页面的值填充。”你大概能猜到，在 `for` 循环内部，`{{ page.title }}` 指的是循环中当前页面的 `title` 字段，但 `{{ page.get_absolute_url }}` 是新的。Django 模型类定义一个名为 `get_absolute_url()` 的方法是标准做法，该方法会输出一个用于引用该对象的 URL，而 `FlatPage` 模型正是这样做的。（它的 `get_absolute_url()` 方法简单地返回其 `url` 字段的值；其他模型可以并且会有更复杂的方法来计算它们的 URL。）

**警告：在 Django 模板中调用对象的方法**

Django 模板系统允许你以访问任何其他属性的方式访问 Python 对象上的方法：使用点号（`.`）字符。例如，`{{ page.get_absolute_url }}` 使用点号来调用 `get_absolute_url()` 方法。但请注意，在模板中调用方法时不要使用括号，并且不能向以这种方式调用的方法传递参数。这源于 Django 不允许在模板中进行过多“编程”的理念——那些复杂到需要传递参数的事情可能并非纯粹是表现层的。Django 模板系统还禁止访问会修改数据库中数据的方法。对这些方法的调用绝对应该放在视图函数中，而不是模板中。

你也可以使用相同的点语法从字典中访问值。与方法调用中缺少括号一样，这与你在 Python 代码中的做法不同（在 Python 中，字典访问使用方括号，例如 `request.GET['q']`），但它的优点是使 Django 模板语法极其统一。这种技术也提醒我们，Django 模板不仅仅是 Python 代码，因此不提供完整的编程语言。

另外，请注意，当你告诉 `for` 标签在循环内部要做什么之后，它需要一个匹配的 `endfor` 标签。大多数跨越模板某一部分的 Django 模板标签都需要一个显式的结束标签来声明何时结束。

现在打开你的 `flatpages/default.html` 模板，并在其中某处放置以下 HTML：

```html
<form method="get" action="*search*">
<p><label for="id_q">Search:</label>
<input type="text" name="q" id="id_q" />
<input type="submit" value="Submit" /></p>
</form>
```

这个 HTML 添加了一个搜索框，它会将正确的 GET 变量（`q`）提交到正确的 URL 以进行搜索查询。

最后，打开你的项目的 `urls.py`。在管理后台和 TinyMCE JavaScript 的行之后，但在扁平页面的全捕获模式*之前*，添加以下内容：

```python
(r'^search/$', 'cms.search.views.search'),
```

第 3 章 ■ 定制简单 CMS

**31**

记住，因为这个正则表达式以斜杠结尾，你在浏览器中输入地址时需要包含它。与你之前设置的 URL 模式（使用 `include` 指令引入其他 URLConf 模块）不同，这个模式将 URL `search/` 映射到一个特定的视图：你刚刚编写的搜索视图。保存 `urls.py` 文件后，你应该能够在 CMS 的任何页面上输入搜索查询，并得到匹配页面的列表。

**改进搜索视图**

对于如此简短的内容来说，搜索视图已经相当不错了：它只有大约六行代码，外加几个导入语句。但你可以让它更短，而且这样做是个好主意。

你会注意到，在搜索视图的六行实际代码中，有四行用于加载模板、创建 `Context`、渲染 HTML 和返回响应。这是你在几乎每个编写的视图中都需要经历的一系列步骤，因此 Django 提供了一个快捷函数 `django.shortcuts.render_to_response`，它可以一步完成整个过程。所以，编辑 `views.py` 文件，使其看起来像这样：

```python
from django.shortcuts import render_to_response
from django.contrib.flatpages.models import FlatPage

def search(request):
    query = request.GET['q']
    return render_to_response('search/search.html',
                              { 'query': query,
                                'results': FlatPage.objects.filter(
                                    content__icontains=query) })
```

`render_to_response` 函数在这里接收两个参数：

1.  模板文件的名称，`search/search.html`

2.  用于模板上下文的字典

基于此信息，它会处理加载模板、渲染输出以及创建 `HttpResponse` 的整个过程。另请注意，你不再需要单独一行来获取结果。这些结果仅用于模板上下文，因此你可以直接在字典内部执行查询，并相信其结果会被正确赋值给 `results` 变量。你还将参数（包括字典）拆分为多行。

Python 允许你在构建列表或字典时（以及其他几种情况下）随时这样做，这比将所有内容都挤在一长行中更易于阅读。

保存 `views.py` 文件，然后返回并再次执行搜索。你会注意到它的工作方式完全相同，只是现在的搜索视图更短、更简单。而且重要的是，它不再有模板加载和渲染过程中重复的“样板代码”。有时你可能需要手动执行此操作（例如，在返回响应之前插入一些额外处理），但通常情况下，应尽可能使用 `render_to_response` 快捷方式。

**32**

第 3 章 ■﻿ 自定义简单 CMS

另一个简单的改进是让搜索视图处理直接访问的情况。现在，如果你直接访问 URL *search*，而不是通过其他页面上的搜索框访问，你会看到一个丑陋的错误，提示在 `request.GET` 字典中找不到键 `q`（因为 `q` 变量来自执行搜索）。更友好的做法是直接显示一个空的搜索表单，因此让我们重写视图以执行以下操作：

```python
def search(request):
    query = request.GET.get('q', '')
    results = []
    if query:
        results = FlatPage.objects.filter(content__icontains=query)
    return render_to_response('search/search.html',
                              { 'query': query,
                                'results': results })
```

现在你使用 `request.GET.get('q', '')` 来读取 `q` 变量。`get()` 是任何 Python 字典都可用的方法，它允许你请求特定键的值，并在键不存在时指定一个默认值（此处的默认值只是一个空字符串）。然后你可以检查结果，看是否存在搜索查询。如果没有，则将 `results` 设置为空列表，并且不会更改。这意味着你可以像这样重写模板：

```html
<html>
<head>
    <title>Search</title>
</head>
<body>
    <form method="get" action="*search*">
        <p><label for="id_q">Search:</label>
        <input type="text" name="q" id="id_q" value="{{ query }}" />
        <input type="submit" value="Submit" /></p>
    </form>

    {% if results %}
        <p>You searched for "{{ query }}"; the results are listed below.</p>
        <ul>
        {% for page in results %}
            <li><a href="{{ page.get_absolute_url }}">{{ page.title }}</a></li>
        {% endfor %}
        </ul>
    {% else %}
        {% if query %}
            <p>No results found.</p>
        {% else %}
            <p>Type a search query into the box above, and press "Submit" to search.</p>
        {% endif %}
    {% endif %}
</body>
</html>
```

第 3 章 ■﻿ 自定义简单 CMS

**33**

现在 `search.html` 模板将显示与 CMS 中所有其他页面相同的搜索框，并且你会注意到搜索输入框的 HTML 中还添加了一个 `value` 属性。这样，如果存在查询，它将被填充以提醒用户搜索的内容。

我还使用了另一个新的模板标签：`if`。`if` 标签的工作方式类似于 Python 中的 `if` 语句，允许你测试某事物是否为真，并根据结果执行操作。它还有一个可选的 `else` 子句，我正用它来在用户尚未搜索任何内容时显示不同的消息。此外，就像 `for` 标签需要 `endfor` 标签一样，`if` 需要 `endif`。最后，请注意你可以嵌套 `if` 标签：在 `else` 子句内部，我使用了另一个 `if` 标签来区分结果为空是因为没有查询，还是因为没有页面匹配查询。

**警告：安全考虑**

Web 应用程序最常见的安全问题之一是跨站脚本攻击（XSS）漏洞。当你盲目接受用户输入并将其显示在网站页面上时（就像我对搜索查询所做的那样），就会出现此类漏洞。问题在于，黑客可以发送包含 HTML 和 JavaScript 的搜索查询，然后诱使某人访问该查询的页面。JavaScript 将被执行，就像它是你网站的一部分一样，并可能被用来劫持用户的帐户。

还存在另一种形式的攻击风险，称为 SQL 注入，黑客依赖网站将用户输入直接包含在数据库查询中。例如，黑客可能发送包含文本“DROP DATABASE;”的搜索查询，如果盲目执行，可能会删除该网站的整个数据库。

然而，Django 提供了一些内置保护来抵御这些类型的攻击。首先，Django 模板会自动“转义”你显示的任何变量的内容（例如，`<` 字符变为 `&lt`，从而消除了变量最终成为由 Web 浏览器渲染的 HTML 的可能性）。其次，Django 精心构造数据库查询，使得 SQL 注入不可能发生。

但是，你不应让这些机制麻痹自己，产生虚假的无敌感。任何时候处理用户提交的数据，都需要仔细确保采取适当措施来维护网站的安全。

## 使用关键词改进搜索功能

你刚刚添加到 CMS 的搜索功能非常方便，但你可以通过添加识别特定关键词并自动拉出特定页面作为响应的能力，使其变得更好。这将允许网站管理员为正在搜索的用户提供有用的提示，并创建你可能希望以后利用的有用元数据。

要添加此功能，你需要创建一个 Django 数据模型；模型放在 `models.py` 文件中，因此打开该文件。你会看到它顶部已经有一个导入语句：

```python
from django.db import models
```

此语句导入包含创建 Django 数据模型所需的所有类的模块，`startapp` 命令自动将其添加到 `models.py` 文件中以帮助你入门。在该行下方，添加以下内容：

```python
from django.contrib.flatpages.models import FlatPage

class SearchKeyword(models.Model):
    keyword = models.CharField(max_length=50)
    page = models.ForeignKey(FlatPage)

    def __unicode__(self):
        return self.keyword
```

这是一个简单的 Django 模型，包含两个字段：

*   `keyword`：这是一个 `CharField`，意味着它将接受短字符串。我指定了 `max_length` 为 50，这意味着该字段最多可以包含 50 个字符。在数据库中，Django 会将其转换为声明为 `VARCHAR(50)` 的列。

*   `page`：这是一个指向 `FlatPage` 模型的外键，意味着每个 `SearchKeyword` 都绑定到一个特定页面。Django 会将其转换为引用存储平面页面的表的外键列。

最后，此模型上有一个方法：`__unicode__()`。这是所有 Django 模型类都应定义的标准方法，每当需要 `SearchKeyword` 的（Unicode）字符串表示时就会使用它。如果你曾使用过 Java，这类似于 Java 类上的 `toString()` 方法。`__unicode__()` 方法应返回可以合理用作 `SearchKeyword` 表示的内容，因此它被定义为返回 `keyword` 字段的值。

### 警告：Python 的两种字符串类型

Python 实际上有两种不同的类来表示字符串：`str` 和 `unicode`。（还有一个父类 `basestring`，虽然不能直接实例化，但提供了一种检查某个对象是否为字符串类型的实用方法。）`str` 的实例有时被称为字节串，因为每个实例都对应特定字符编码中的特定字节序列。（Python 默认使用 ASCII 编码，但你也可以轻松创建其他编码的字符串。）而 `unicode` 的实例则是 Unicode 字符的字符串，在输出前需要转换为基于字节的编码，例如 UTF-8 或 UTF-16。（Unicode 本身并不是一种“编码”。）

因此，Python 类可以定义两个特殊命名的方法 `__str__()` 或 `__unicode__()` 来提供自身的字符串表示，或者在必要时同时定义这两个方法。Django 的所有内部机制都设计为使用 unicode 字符串，因此最好只定义 `__unicode__()`。

Django 模型存储的字符串在从数据库中检索时会转换为 unicode 字符串，而在生成 HTTP 响应输出时，Django 会自动将其转换为适当编码的字节串。

请注意，并非所有 Python 软件都能正确处理 unicode 字符串（甚至非 ASCII 编码的字节串）。当你编写依赖第三方软件的应用程序时，有时需要手动转换字符串来解决这个问题。Django 提供了一组实用函数来简化这一过程，在后续章节中你将看到它们的具体应用。

保存 `models.py` 文件，然后打开项目的 `settings.py` 文件，滚动到 `INSTALLED_APPS` 设置处。将 `cms.search` 添加到列表中，并保存文件。这将告诉 Django，`cms` 项目目录中的搜索应用程序现在是项目的一部分，并且应安装其数据模型。接下来，运行 `python manage.py syncdb`，Django 将为 `SearchKeyword` 模型创建新表。

### 注意：为什么搜索视图之前能正常工作？

你可能已经注意到，我之前在未将搜索应用程序添加到 `INSTALLED_APPS` 的情况下就使用了搜索视图。这之所以能工作，是因为在将 URL 路由到视图函数时，你可以利用计算机上的任何 Python 代码，无论它们是否位于 `INSTALLED_APPS` 列出的应用程序中。事实上，它们甚至不必是 Django 应用程序模块的一部分。这意味着，如果你确实需要，可以在计算机上保留独立的代码库，并从 Django 项目中调用它们。

然而，Django 确实需要确切知道要为哪些应用程序安装数据模型。因此，既然你有了一个模型，就必须将搜索应用程序添加到 `INSTALLED_APPS` 中，以便 Django 为其创建数据库表。还有一些其他功能要求你拥有一个应用程序并将其列在 `INSTALLED_APPS` 中。大多数情况下，无论是否严格必要（即使只是为了快速提醒你项目正在使用什么），你都应该这样做，但有时了解哪些操作需要这样做、哪些不需要，也是很有用的。

如果你手动连接到数据库并查看表结构（请查阅你使用的特定数据库系统的文档以了解如何操作），你会看到新创建的表有两列，分别对应 `SearchKeyword` 模型上的字段。该表还有第三列 `id`，它被声明为主键，并且是一个自增整数。如果你没有在模型中显式标记任何字段作为主键，Django 会自动为你完成此操作。

接下来，你需要为新模型启用管理界面。为此，创建一个名为 `admin.py` 的新文件，并在其中放入以下代码：

```python
from django.contrib import admin
from cms.search.models import SearchKeyword

class SearchKeywordAdmin(admin.ModelAdmin):
    pass

admin.site.register(SearchKeyword, SearchKeywordAdmin)
```

这段代码定义了一个名为 `SearchKeywordAdmin` 的子类，它继承自 `django.contrib.admin.ModelAdmin`。其中的 `pass` 语句表示你不想对这个子类进行任何自定义（不过稍后你将看到如何对此类进行一些修改）。

然后，`admin.site.register` 函数告诉 Django 的管理界面，将这个 `ModelAdmin` 子类与 `SearchKeyword` 模型关联起来。

现在，你可以再次启动开发服务器，就会看到新模型出现在索引页中。你可以像添加和编辑其他已安装应用的模型实例一样，添加和编辑关键词。遗憾的是，这个界面有点笨拙：关键词是在单独的页面上添加的，而且你必须明确选择每个关键词要关联的页面，如图 3-2 所示。

**图 3-2.** *搜索关键词的默认管理表单*

你真正想要的是，让搜索关键词的界面出现在添加和编辑页面的表单所在的同一页面上。你可以通过对 `SearchKeyword` 类进行一些小的修改来实现这一点，修改后的代码如下：

```python
from django.contrib import admin
from django.contrib.flatpages.admin import FlatPageAdmin
from django.contrib.flatpages.models import FlatPage
from cms.search.models import SearchKeyword

class SearchKeywordInline(admin.StackedInline):
    model = SearchKeyword

class FlatPageAdminWithKeywords(FlatPageAdmin):
    inlines = [SearchKeywordInline]
```


`admin.site.unregister(FlatPage)`

`admin.site.register(FlatPage, FlatPageAdminWithKeywords)`

这段代码做了几件事。首先，它定义了一种新类型的类：一个继承自`django.contrib.admin.StackedInline`的子类。这个类允许将用于添加或编辑一种模型类型的表单，嵌入到用于添加或编辑与之关联的模型的表单中。

（还有另一个用于此目的的类，叫做`TabularInline`；这两个类的区别在于嵌入后表单的外观样式。）在本例中，该类被告知其模型是`SearchKeyword`，这意味着它将嵌入一个用于添加或编辑搜索关键词的表单。

接下来，导入并继承了`FlatPage`模型的现有管理类，并为其添加了一个新选项：`inlines`声明，该声明应是一个要使用的内联类列表。这里只列出了你已定义的`SearchKeywordInline`类。最后，`admin.site.unregister`函数移除了`flatpages`应用提供的现有管理定义，而`admin.site.register`的调用则用你刚刚编写的新定义替换了它。

保存此文件后，你可以返回浏览器中的管理界面，会看到每个平面页面现在都有几个用于搜索关键词的内联表单（见图 3-3）。

**图 3-3.** 搜索关键词可以在平面页面旁边进行内联添加和编辑。

**38**

第 3 章 ■ 自定义简易内容管理系统

继续为数据库中的页面添加一些关键词；当你尝试改进后的基于关键词的搜索功能时，会需要用到它们。

在搜索视图中添加对关键词的支持非常简单。只需编辑视图，使其如下所示：

```python
def search(request):
    query = request.GET.get('q', '')
    keyword_results = []
    results = []
    if query:
        keyword_results = FlatPage.objects.filter( ➥
            searchkeyword__keyword__in=query.split()).distinct()
        results = FlatPage.objects.filter(content__icontains=query)
    return render_to_response('search/search.html',
                              { 'query': query,
                                'keyword_results': keyword_results,
                                'results': results })
```

你在上述代码中添加了第二个查询，该查询会查找其关联搜索关键词与查询条件匹配的页面。虽然乍一看可能有些吓人，但实际上它非常简单。

首先，你像在其他查询中一样使用了`filter`调用。不过，这个调用有点意思。它实际上“跨越”了`SearchKeyword`模型的外键，并查询了其中的`keyword`字段。只要模型之间存在这种关系，你就可以通过双下划线来跨关系进行链式查找：`searchkeyword__keyword`表示“关联的`SearchKeyword`模型上的`keyword`字段”。这里的查找操作符是`__in`，它接收一个待匹配的列表。你传入的是`query.split()`。

此时，`query`变量是一个字符串，Python 提供了`split()`方法，默认情况下它会按空格进行分割。这正是你所需要的——能够处理包含多个单词的查询。

接下来，`filter`调用后面跟着`distinct()`。这个查询的特性意味着，如果单个页面有多个匹配搜索的关键词，那么该页面会在结果中出现多次。你希望每个页面只出现一次，因此使用了`distinct()`方法，它会向数据库查询中添加 SQL 关键字`DISTINCT`。

最后，你将`keyword_results`添加到将要与模板一起使用的上下文中。模板需要更新。虽然由于需要处理多种情况，它变得稍微复杂了一些，但仍然相当容易理解：

```html
<html>
<head>
<title>搜索</title>
</head>
<body>
<form method="get" action="*search*">
<p><label for="id_q">搜索:</label>
<input type="text" name="q" id="id_q" value="{{ query }}" /> <input type="submit" value="提交" /></p>
</form>

第 3 章 ■ 定制简单 CMS

**39**

{% if keyword_results or results %}
<p>你搜索了 "{{ query }}"。</p>
{% if keyword_results %}
<p>推荐页面：</p>
<ul>
{% for page in keyword_results %}
<li><a href="{{ page.get_absolute_url }}">{{ page.title }}</a></li> {% endfor %}
</ul>
{% endif %}

{% if results %}
<p>搜索结果：</p>
<ul>
{% for page in results %}
<li><a href="{{ page.get_absolute_url }}">{{ page.title }}</a></li> {% endfor %}
</ul>
{% endif %}
{% endif %}

{% if query and not keyword_results and not results %}
<p>未找到结果。</p>
{% else %}
<p>在上面的框中输入搜索查询，然后按“提交”进行搜索。</p>
{% endif %}

</body>
</html>
```

复杂性实际上来自于处理各种情况所需的嵌套`if`标签，但这些嵌套标签让你能够覆盖所有可能性。另外，请注意`{% if keyword_results or results %}`这一行：`if`标签允许你执行一些简单的逻辑，以测试是否满足一组条件中的任何一个或全部。在这种情况下，它提供了一种简单的方法来处理存在*某种*结果的情况，然后根据需要分别处理不同的情况。如果你已经在数据库的页面中添加了一些关键词，现在尝试搜索这些关键词，你会看到相应的页面出现在搜索结果中。

在结束之前，让我们为搜索视图再添加一个有用的功能。如果只有一个结果精确匹配某个关键词，你将直接重定向到该页面，从而为用户节省一次鼠标点击。你可以通过使用`HttpResponseRedirect`来实现这一点，它是`HttpResponse`类的一个子类，用于向指定的 URL 发出 HTTP 重定向。打开`views.py`并在顶部添加以下行：

```python
from django.http import HttpResponseRedirect
```

这是必要的，因为 Python 要求你显式导入任何你打算使用的内容。现在像这样编辑搜索视图：

```python
def search(request):
    query = request.GET.get('q', '')
    keyword_results = results = []

**40**

第 3 章 ■ 定制简单 CMS

    if query:
        keyword_results = FlatPage.objects.filter( ➥
            searchkeyword__keyword__in=query.split()).distinct()
        if keyword_results.count() == 1:
            return HttpResponseRedirect(keyword_results[0].get_absolute_url())
        results = FlatPage.objects.filter(content__icontains=query)
    return render_to_response('search/search.html',
                              { 'query': query,
                                'keyword_results': keyword_results,
                                'results': results })
```


到目前为止，你一直将数据库查询的结果当作普通的 Python 列表来处理，虽然它们可以这样使用，但实际上它们构成了一种特殊类型的对象，称为 `QuerySet`。`QuerySet` 是 Django 用来表示数据库查询的一个类。每个 `QuerySet` 都拥有你目前见过的那些方法——`filter()` 和 `distinct()`——以及其他几个方法，你可以将它们“链式”组合起来，构建一个逐渐复杂的查询。`QuerySet` 还有一个 `count()` 方法，它会告诉你数据库中有多少行匹配了该查询。（它通过执行 `SELECT COUNT` 来找出这个数字，不过出于效率考虑，它也可以利用一些不需要额外查询的其他方法。）

**警告：Django 何时执行查询？**

`QuerySet` 最重要的一个特性是它是“惰性”的。最初，它除了记录最终应该在数据库中执行什么查询之外，什么也不做，这就是为什么你可以不断地将额外的东西链接到它上面，以添加过滤、`DISTINCT` 子句或其他条件。实际的数据库查询不会执行，直到你做了某些强制它执行的事情，比如（在这种情况下）对结果进行计数或循环遍历。

通过使用 `count()`，你可以查看关键词搜索是否恰好返回了一个结果，然后发出重定向。你重定向到的 URL 是 `keyword_results[0].get_absolute_url()`；这段代码提取出结果中的第一个（在这种情况下也是唯一一个）页面，并调用它的 `get_absolute_url()` 方法来获取 URL。

现在就去试试吧。添加一个对某个页面唯一的新搜索关键词，然后搜索它。如果你已经按照前面描述的方式设置了视图，你会立即被重定向到那个页面。

**展望未来**

在最后两章中，你从*一无所有*开始，构建了一个有用且功能齐全的 CMS，并带有一个易于使用的基于 Web 的管理界面。你添加了富文本编辑功能，以防止用户编写原始 HTML，并且添加了一个搜索系统，允许管理员设置基于关键词的结果。在此过程中，你实际编写的代码不到一百行。Django 完成了大部分繁重的工作，而你只需提供模板和少量代码来启用搜索功能。

最重要的是，你现在拥有一个简单、可重用的解决方案，用于一个常见的 Web 开发任务：一个宣传册风格的 CMS。任何时候你需要重新创建它，都可以设置 Django 并按照这些简单的步骤操作（或者甚至只需复制项目，在过程中更改适当的设置）。这样做将为你节省时间，并将你从相当重复的繁琐工作中解放出来。

请随意花些时间摆弄这个 CMS：为模板添加一些样式，进一步自定义管理页面，或者——如果你觉得足够有冒险精神——甚至可以尝试添加一些你自己的功能。如果你想要某种形式的作业，请查看 Django 数据库 API 文档（在线地址：[www.djangoproject.com/documentation/](http://www.djangoproject.com/documentation/) db-api/），看看你是否能弄清楚如何添加一个列出数据库中所有页面的索引视图。

当你准备好开始一个新项目时，请开始阅读下一章，你将在那里从头开始你的第一个应用程序：一个由 Django 驱动的博客。

## 第 4 章

## 一个由 Django 驱动的博客

**你**在前两章构建的简易 CMS 很好地展示了 Django 内置应用如何帮助你快速启动项目，且无需编写大量代码。但大多数时候，你开发的可能是 Django 自带预制应用无法完美覆盖的功能。即便如此，Django 仍能提供诸多帮助，主要是将大量重复性工作从你肩上卸下。在本书剩余章节中，你将从头开始编写应用，并见证 Django 的组件如何让这一过程变得轻松且少受折磨。让我们从任何组织上线网站时都迅速成为必需的功能开始：一个博客。

### 编译功能清单

真实世界的应用通常至少会有一个粗略的需求规格说明，我将遵循同样的流程。在坐下来编写博客应用之前，你需要预先决定它要实现哪些功能。当我为自己个人使用编写博客应用时，脑海中浮现的功能清单如下：

• 需要提供一种简便的方式，让你无需编写原始 HTML 即可添加和编辑条目。

• 应支持多位作者，并提供按作者区分条目的方法。

• 每个条目应允许在需要摘要时显示可选的简短摘录。

• 博客的作者应能创建分类，并将条目分配到这些分类中。

• 作者应能决定哪些条目公开显示，哪些不公开（例如，将未完成的条目标记为草稿，稍后再回来处理）。

• 条目应能被“精选”，并且这些条目应易于检索（例如，用于在博客首页显示）。

• 还应提供一个链接日志，用于发布有趣或值得关注的链接。

• 条目和链接都应支持*标签*——添加任意描述性词语以提供额外的元数据或组织方式。

• 链接日志应与 Delicious（一个位于 [`delicious.com/`](http://delicious.com/) 的社交书签网站）或其他流行的链接分享服务集成，以便发布到博客的链接自动出现在该服务上。

• 访客应能按日期、标签或（对于条目而言）按分类浏览条目和链接。

• 博客的访客应能对条目和链接发表评论。

• 评论应受到某种形式的审核，以避免垃圾评论。

你还可以在此添加更多功能，但这个清单足以让你忙活一阵子；它将用到 Django 的广泛功能。那么，让我们开始吧。

### 编写一个 Django 应用

在上一章中，当你为简易 CMS 添加搜索功能和 `SearchKeyword` 模型时，你构建了一个简单的 Django 应用——最初通过 `manage.py startapp` 命令创建——来容纳它们。当时我没有花太多时间详细说明 Django 应用包含哪些内容。然而，既然你即将开始做更复杂的事情，值得暂停一下来回顾它，以理解单个 Django 应用与 Django 项目之间的区别。

#### 项目 vs. 应用

正如你已经看到的，你通过其设置模块来配置一个 Django *项目*——该模块除其他事项外，指定了项目将连接的数据库以及它使用的应用列表。从某种意义上说，项目的定义性特征在于它是持有设置（包括设置模块和根 `URLConf` 模块，后者指定项目的基础 URL 配置）的“东西”。

如果合理，项目也可以包含其他代码，但这种情况相当罕见。通常，项目存在的意义是为一组 Django 应用提供一个协同工作的“容器”，而大多数项目除了 `django-admin.py startproject` 创建的初始文件外，永远不需要其他东西。

另一方面，一个 Django *应用*负责实际提供某些功能，并应尽可能专注于该功能。应用没有设置模块——那是使用它的项目的职责——但它确实提供了其他几样东西：

• 一个应用可以（并且经常）提供一个或多个数据模型。

• 一个应用通常提供一个或多个视图函数，这些函数通常与其数据模型以某种方式关联。

• 一个应用可以提供自定义模板标签库，通过额外的、应用特定的功能来扩展 Django 的模板系统。

• 一个应用可以（并且通常应该）提供一个适合“插入”到项目中的 `URLConf` 模块（通过 `include` 指令，正如你在 Django 自带的 `admin` 界面和 `flatpages` 应用中看到的那样）。

当然，一个应用还应提供任何支持自身所需的额外“工具”代码，或者应明确依赖于其他应用或提供该支持的第三方 Python 模块。

#### 独立应用与耦合应用

了解 Django 应用开发的两种不同方式之间的区别很重要。一种方法（我在上一章中使用过）使用 `manage.py startapp` 命令在项目目录内创建一个应用模块。虽然这简单方便，但确实有一些缺点，最显著的是它将应用“耦合”到了项目上。任何其他想要访问该应用的 Python 代码都需要知道它“位于”那个特定项目内部。（例如，要从一段独立的代码中导入 `SearchKeyword` 模型，你必须从 `cms.search.models` 导入，而不是仅仅从 `search.models` 导入。）任何时候你想重用该应用，你都需要复制整个项目，或者创建一组空目录来模拟项目的目录结构。

另一种方法是开发一个独立应用，它作为一个独立、自包含的 Python 模块运行，无需保存在项目目录内即可正常工作。独立应用更容易重用和分发，但设置起来确实需要多一些初始工作：除非你正在开发一个耦合到特定项目的应用，否则 `manage.py startapp` 命令无法自动为你创建东西。

有些情况下，你会开发一次性应用，这些应用不需要可重用或可分发。（在这些情况下，将它们开发并耦合在特定项目内完全没问题；但要注意，许多被认为是“一次性”的代码最终确实需要在其他地方重用。）但总的来说，开发可在多个不同项目中重用的独立应用会让你获益更多。这就是你在本书剩余部分将要采用的工作方式。

### 创建博客应用

由于这将是一个独立应用，你需要手动为其创建一个 Python 模块，而不是依赖 `manage.py startapp`，但这并不太难。你可能还记得，`startapp` 命令实际上所做的就是创建一个目录并在其中放入三个文件，而这就是你开始所需做的全部工作。

手动设置新应用模块时，你只需关注两件事：如何命名以及放在哪里。你可以为应用取任何符合 Python 模块命名规范的名称：Python 允许模块名由字母和数字的任意组合构成，并可用下划线分隔单词（但名称必须以字母开头）。由于 Django 以爵士音乐家命名，一些开发者喜欢延续这一传统，用著名爵士乐人物的名字来命名应用。（例如，我所在的公司销售一款名为 Ellington 的 CMS——以艾灵顿公爵命名；还有一款流行的开源电商应用叫 Satchmo，以纪念路易斯·阿姆斯特朗。）这并非强制要求，但在没有更合适的名称时，我倾向于这样做。

因此，当我编写自己的博客应用时，我将其命名为 Coltrane，取自约翰·科尔特兰。这似乎很合适，因为科尔特兰以作曲和即兴演奏闻名，而这两项技能也是优秀博主所需具备的。

## 第 4 章 ■ 基于 Django 的博客

将应用代码放在哪里是一个稍显棘手的问题。到目前为止你还没遇到这个问题，因为 Django 的 `manage.py` 脚本为了简化初始设置和开发，在一定程度上掩盖了 Python 代码的一个重要要求：代码必须放在 *Python 路径* 上的目录中。Python 路径只是一个目录列表，当 Python 遇到 `import` 语句时会在此列表中搜索。因此，需要被导入的代码（就像你的应用那样，为了作为 Django 项目的一部分使用）必须位于 Python 路径上。

当你安装 Python 时，系统会为你设置一个默认的 Python 路径，其中包含一个名为 `site-packages` 的目录。当你安装 Django 时，`setup.py` 安装脚本会将 Django 的所有代码放入该目录。如果你愿意，也可以将自己的代码放在 `site-packages` 中，但通常这不是一个好主意。`site-packages` 目录通常位于计算机文件系统中需要管理员权限才能写入的位置，频繁通过身份验证才能将文件放入其中会非常麻烦。因此，大多数 Python 程序员会创建一个目录来存放自己的代码，并将其添加到 Python 路径中，我们也这样做。既然你已经创建了一个目录来存放 Django 项目，那就直接将其添加到 Python 路径，并将独立的应用也放在其中。这样，你只需向 Python 路径添加一个目录，而无需将代码分散到计算机的多个位置。

### 警告：如何更改你的 PYTHON 路径

在 Mac OS X 以及大多数其他基于 UNIX 或 Linux 的系统中，更改 Python 路径很简单。你可以输入如下命令将目录添加到路径中：

```
export PYTHONPATH=/home/myuser/my-python-code:$PYTHONPATH
```

为了避免反复输入，你通常可以将它添加到主目录下的 `.profile` 或 `.bash_profile` 文件中。这样，每次打开命令行时它都会被执行（不过你可能还需要将其添加到 `.shrc` 或 `.bashrc` 文件中）。

在 Windows 上，设置过程稍微复杂一些。这主要是因为 Windows 不像基于 UNIX 的系统那样对命令行程序友好。在控制面板的“系统”区域中，在“高级”选项卡下，你可以设置环境变量。`PYTHONPATH` 变量应该已经设置好了 Python 提供的初始值，你可以向其中添加新的目录（列表中的目录应用分号分隔）。

现在，在你创建 `cms` 项目的同一目录中（即与 `cms` 同级，而非在 `cms` 内部），创建一个名为 `coltrane` 的新目录。在该目录内，创建四个空文件：

- `__init__.py`
- `models.py`
- `views.py`
- `admin.py`

目前你只需要这些：`__init__.py` 文件将告诉 Python，`coltrane` 目录是一个 Python 模块；`models.py` 和 `views.py` 文件将存放博客应用的初始代码；最后，`admin.py` 将让你为博客设置 Django 的管理界面。

### 设计模型

你需要几个模型来实现列表中的所有功能，其中一些会相对复杂。不过，你可以从一个简单的模型开始：用于表示条目分类的模型。打开博客应用的 `models.py` 文件，添加以下内容：

```python
from django.db import models

class Category(models.Model):
    title = models.CharField(max_length=250)
    slug = models.SlugField(unique=True)
    description = models.TextField()

    def __unicode__(self):
        return self.title
```

经过上一章对 Django 模型的初次尝试，这些内容大部分应该很熟悉了。`import` 语句引入了 Django 的 `models` 模块，其中包含了基础的 `Model` 类以及用于表示数据的各种字段定义。你已经见过 `CharField`（这里设置了更长的 `max_length` 以允许较长的分类名称）和 `__unicode__()` 方法（对于这个模型，它返回 `title` 字段的值）。但这里有两个新的字段类型：`SlugField` 和 `TextField`。

`TextField` 的含义相当直观。它用于存储大量文本（在数据库中会变成 `TEXT` 列），这里将用于提供分类的有用描述。

`SlugField` 则更有趣一些。它用于存储一个 *slug*：一段简短而有意义的文本，完全由可在 URL 中安全使用的字符组成。当你为特定对象生成 URL 时，会使用 `SlugField`。例如，这意味着你可以使用 `categories/programming/` 这样的 URL，而不是 `categories?category_id=47`。这对网站访问者很有用（因为它使 URL 更有意义且更容易记住），也有利于搜索引擎索引。包含相关词汇的 URL 在 Google 和其他搜索引擎中的排名通常高于不包含的 URL。术语 *slug*，正如 Django 的传统，源自报业，在预印生产和有时在电讯格式中用作新闻故事的较短标识符。

注意，我为 `SlugField` 添加了一个额外参数：`unique=True`。由于 `slug` 将用于 URL，而同一个 URL 不能指向两个不同的分类，因此它必须是唯一的。Django 的管理界面会强制该字段的唯一性，并且 `manage.py syncdb` 会为该列创建带有 `UNIQUE` 约束的数据库表。

你还希望能够通过 Django 的管理界面管理分类，因此在 `admin.py` 文件中添加以下内容：

```python
from django.contrib import admin
from coltrane.models import Category

class CategoryAdmin(admin.ModelAdmin):
    pass

admin.site.register(Category, CategoryAdmin)
```

在开发应用时，时不时停下来实际测试一下是很有用的。因此，回到 `cms` 项目，打开其 `settings` 文件，将 `coltrane`（新的博客应用）添加到 `INSTALLED_APPS` 设置中：

```python
INSTALLED_APPS = (
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.sites',
    'django.contrib.admin',
    'django.contrib.flatpages',
    'cms.search',
    'coltrane',
)
```

由于它直接位于 Python 路径上，只需添加 `coltrane` 即可。接下来，运行 `python manage.py syncdb` 来安装 `Category` 模型的表，并启动开发服务器。管理索引页面将如图 4-1 所示。

你可以看到 `Category` 模型已经显示出来了，但它被标记为“Categorys”。这不太对劲。Django 的管理界面会根据模型类的名称生成这个标签，并尝试通过添加“s”来将其变为复数形式，这在大多数情况下是有效的。不过，它并不总是能正确工作，当它出错时，Django 允许你指定正确的复数名称。回到 weblog 的 `models.py` 文件，将 `Category` 模型类修改为如下所示：

```python
class Category(models.Model):
    title = models.CharField(max_length=250)
    slug = models.SlugField(unique=True)
    description = models.TextField()

    class Meta:
        verbose_name_plural = "Categories"

    def __unicode__(self):
        return self.title
```

保存文件并在浏览器中刷新管理索引页面后，你应该会看到类似图 4-2 所示的内容。

![](img/index-67_1.png)

![](img/index-67_2.png)

第 4 章 ■﻿ 一个 Django 驱动的博客

**49**

**图 4-1.** *带有 Category 模型的 Django 管理界面*

**图 4-2.** *Category 模型的正确复数形式*

**50**

第 4 章 ■﻿ 一个 Django 驱动的博客

由于你经常需要为模型提供额外的元信息，Django 允许你添加一个名为 `Meta` 的内部类，它可以指定大量常用选项。在这里，你使用了一个名为 `verbose_name_plural` 的选项，它会在需要时返回模型类的复数名称。（还有一个 `verbose_name` 选项，如果单数形式与类名差异很大，可以用它来指定单数版本，但这里不需要。）随着你逐步完善博客的模型，你还会看到内部 `Meta` 类的许多其他有用选项。

如果你在管理界面中点击添加一个分类，你会看到一个漂亮的表单，其中包含相应的字段：标题、别名和描述。但通过这种方式添加分类会暴露出另一个缺点。大多数情况下，别名字段的值可能与标题字段的值相似甚至完全相同（例如，一个“编程”分类的别名很可能就是“programming”）。每次都手动输入别名会很繁琐，为什么不从标题自动生成别名，并在必要时允许用户手动修改呢？这很容易实现。在 `admin.py` 文件中，将 `CategoryAdmin` 类修改为如下所示：

```python
class CategoryAdmin(admin.ModelAdmin):
    prepopulated_fields = { 'slug': ['title'] }
```

然后保存 `admin.py` 文件并添加一个分类。`prepopulated_fields` 参数会在 Django 管理界面中启用一段有用的 JavaScript 代码，当你向标题字段输入值时，它会自动填入一个建议的别名。请注意，`prepopulated_fields` 接收的是一个列表：这意味着你可以指定多个字段来生成别名值，虽然不常见，但有时很有用。生成别名的 JavaScript 代码也足够智能，能够识别并省略诸如“a”、“an”、“the”等词语。这些被称为*停用词*，通常不适合出现在别名中。

另外，请注意，当 Django 为此模型创建数据库表时，它会为别名字段添加索引。你可以手动告诉 Django 为任何字段执行此操作（通过为该字段设置 `db_index=True` 选项），但 `SlugField` 会自动获得索引。这在常见场景下（即使用 URL 中的别名进行数据库查询）能提升性能。

**警告：别名与规范化**

如果你熟悉数据库规范化理论（即设计关系数据库以避免信息重复的指导原则），你可能会疑惑，如果别名只是从标题生成，为什么它还要有自己的字段？这看起来像是多余的重复，不是吗？

别名字段之所以独立存在，主要是因为它*不一定*依赖于标题。例如，对于某些较长的分类标题，别名可能会为了保持简短易记而有显著差异。此外，规范化的表并非绝对规则。只要谨慎操作，有意识地反规范化往往能带来重要的性能提升，你在编写条目模型时就会看到这一点。

在管理界面中查看分类的同时，让我们暂停一下，添加另一个有用的功能——提供帮助提示，让博客应用的用户在填写数据时获得更多信息。因此，在 `models.py` 中像这样修改 `title` 字段的定义：

```python
title = models.CharField(max_length=250, help_text='最多 250 个字符。')
```

![](img/index-69_1.png)

第 4 章 ■﻿ 一个 Django 驱动的博客

**51**

接下来，保存 `models.py` 文件并再次查看管理表单（见图 4-3）。

**图 4-3.** *用于添加分类的管理表单*

`help_text` 参数中提供的字符串会显示在标题字段文本框的下方，为用户提供关于可以输入什么内容的有用提示。你可以为模型中的任何字段添加 `help_text`，通常只要用户在输入数据时需要注意某些事项，添加它就是一个好主意。所以，我们也为别名字段添加它：

```python
slug = models.SlugField(help_text="➥
建议值从标题自动生成。必须唯一。")
```

接下来，保存 `models.py` 文件并再次刷新管理表单。你会看到该文本显示在别名字段的文本框下方，通知用户将会填入一个建议值，并提醒他们别名必须唯一。

在我继续之前，让我们再添加一项改进。如果你尝试添加几个分类，你可能会注意到列出所有分类的管理页面并没有按特定顺序排列它们。如果能按字母顺序显示，让用户可以快速浏览，那就更好了。同样，这也很容易实现。内部 `Meta` 类接受一个选项来指定模型的默认排序方式：

```python
class Meta:
    ordering = ['title']
    verbose_name_plural = "Categories"
```

**52**

第 4 章 ■﻿ 一个 Django 驱动的博客

插入该代码后保存 `models.py` 文件。当你刷新管理页面时，你会看到分类已按字母顺序排列。除非你在每次查询时特别覆盖，否则 Django 现在会对针对分类表的任何数据库查询附加 `ORDER BY title ASC` 子句，从而按正确的字母顺序返回分类。请注意，`ordering` 的值是一个列表。你可以在这里指定多个字段，它们会被正确地放入大多数查询的 `ORDER BY` 子句中。（管理应用在检索对象列表时只使用 `ordering` 选项中的第一个字段。）

另一个可以添加的有用功能是一个名为 `get_absolute_url()` 的特殊方法。在第 2 章中，你了解到这是 Django 模型指定自身 URL 的标准做法，每个打算在面向公众的视图中使用的模型都应该有一个 `get_absolute_url()` 方法。所以，让我们添加一个：

```python
def get_absolute_url(self):
    return "/categories/%s/" % self.slug
```

现在，只需将此方法放在 `Category` 类的底部；请记住它需要缩进以成为类的一部分。稍后你会看到如何保持 Django 模型类各部分的有序组织。

这个方法会返回一个字符串，其中分类的别名字段的值会被插入到正确的位置。添加此方法还会导致管理界面为每个分类显示一个“在站点中查看”按钮，不过目前它还不是很有用，因为你还没有设置任何 URL 或视图来实际显示它们。

**警告：Python 字符串格式化**

虽然可以通过*拼接*来创建字符串——逐个构建片段并使用加号（`+`）运算符将它们连接起来——但如果需要在最终结果中包含多个变量或生成的值，这会变得极其繁琐。因此，大多数语言（包括 Python）都提供了一种更简单的方法，使用特殊格式化字符将变量和值插入到字符串中。

这些格式化字符（以及在许多语言中，以这种方式构建字符串的函数名称）源自 C 语言标准库中的 `printf` 函数族。

但 Python 并不使用函数来实现此功能。相反，你只需写出包含适当格式化字符的字符串，然后在其后加上百分号（`%`）以及任何要插入到结果中的值。

Python 字符串格式化语法的完整规范（包括格式化字符列表）可在 Python 文档在线版中找到，网址为 [`docs.python.org/library/stdtypes.html#string-formatting-operations`](http://docs.python.org/library/stdtypes.html#string-formatting-operations)。

**构建条目模型**

现在你已经有了可以分配条目的分类，是时候为博客条目构建模型了。由于它将是此应用程序的核心关注点，它也将是你需要构建的最复杂的模型，所以让我们逐步进行。

第 4 章 ■﻿ 一个 Django 驱动的博客

**53**

**基本字段**

首先，你需要一些核心字段来保存条目标题、可选的摘要、条目正文以及条目发布日期。那么，我们就从这些开始。打开 `models.py` 文件，在 `Category` 模型类下方，开始添加新的 `Entry` 模型。

（*不要* 立即运行 `manage.py syncdb`。你还会向此模型添加更多字段，最好等完成后再让 Django 创建数据库表。）首先添加以下代码行：

```python
class Entry(models.Model):
    title = models.CharField(max_length=250)
    excerpt = models.TextField(blank=True)
    body = models.TextField()
    pub_date = models.DateTimeField()
```

此外，继续在 `admin.py` 中为此模型设置一个基本的管理定义。你需要修改导入 `Category` 模型的那行代码，使其也导入 `Entry`：

```python
from coltrane.models import Category, Entry
```

然后为 `Entry` 模型添加新的管理类：

```python
class EntryAdmin(admin.ModelAdmin):
    pass

admin.site.register(Entry, EntryAdmin)
```

这个新模型中的前三个字段——`title`、`excerpt` 和 `body`——都是你之前见过的类型。但 `pub_date` 字段有一个名为 `DateTimeField` 的新字段类型。它将表示条目的发布日期。与你目前见过的字段类型相比，`DateTimeField` 在几个方面是独特的：

-   当你将条目存入数据库或从数据库中检索时，无论它在数据库中实际如何存储（不同的数据库在内部会以略有不同的方式处理它），此字段的值都将是一个 Python `datetime` 对象（`datetime` 类位于 `datetime` 模块中，该模块是 Python 的标准组成部分）。

    Django 也提供了单独的字段类型，它们只存储日期或只存储时间，但 `DateTimeField` 同时处理两者。这意味着你不仅可以追踪条目发布的日期，还可以追踪时间（这样你最终可以显示类似“发布于 10 月 7 日晚上 10:00”的信息）。

-   为此字段创建的数据库列的确切类型会因数据库而异。到目前为止，你看到的字段无论使用何种数据库，都会一致地变成相同类型的列（例如，`CharField` 对应 `VARCHAR`）。然而，由于列类型的差异，Django 会酌情使用不同的选项。例如，`DateTimeField` 在 SQLite 中会变成 `DATETIME` 列，而在 PostgreSQL 中会变成 `TIMESTAMP` 列。

-   到目前为止，你处理的每种字段类型都直接对应管理界面中的一种表单输入，通常是一个文本框。然而，一个 `DateTimeField` 会变成两个表单输入：一个用于日期，一个用于时间。当你开始在管理界面中处理条目时，你会看到这一点。

**54**

第 4 章 ■﻿ 一个 Django 驱动的博客

`excerpt` 字段上还有一个你之前没见过的选项：`blank=True`。到目前为止，关于必填字段的问题还没有真正出现。你一直在处理简单的模型，其中不需要让某些字段成为可选项，因此 Django 的默认行为——在通过管理界面中的表单输入数据时使字段为必填，并在数据库中创建 `NOT NULL` 列——一直没问题。然而，在这种情况下，你需要使 `excerpt` 字段成为可选项，而 `blank=True` 选项告诉 Django，此字段不输入任何内容也是可以的。你可以将 `blank=True` 添加到 Django 模型中的任何类型字段。

**告诫：空白字段与 NULL 字段**

Django 实际上使用两个独立的选项来处理模型上的必填和非必填字段：`blank` 和 `null`。`blank` 选项仅影响显示给 Django 应用程序用户的表单，并防止在未输入值时表单显示验证错误。另一方面，`null` 选项将设置数据库以接受 `NULL` 值。如果你需要允许用户将字段留空 *并且* 在其数据库列中插入 `NULL`，则需要同时指定这两个选项。

如果这看起来很奇怪，请记住，存在一些非常常见的情况，你希望允许用户在表单中将字段留空（甚至完全隐藏一个字段），但仍然阻止 `NULL` 值进入数据库（如果用户未提供值，则为此字段生成一个值）。你将在本章后面看到一个示例。

此外，需要注意的是，对于基于文本的字段类型（`CharField`、`TextField` 等），Django 永远不会插入 `NULL`。对于这些字段类型，空白值将作为空字符串插入。这是为了避免该字段可能有两个不同的空白值（空字符串或 `NULL`）的情况，并确保检查空白值的代码可以保持简单。因此，你通常应避免在基于文本的字段类型上指定 `null=True`。

**Slug、有用的默认值和唯一性约束**

就像你为分类添加了 slug 一样，为条目添加一个 slug 并将其设置为从条目标题填充默认值也是一个好主意。因此，将以下内容添加到 `Entry` 模型：

```python
slug = models.SlugField()
```

然后修改 `EntryAdmin` 类以自动填充 slug：

```python
class EntryAdmin(admin.ModelAdmin):
    prepopulated_fields = { 'slug': ['title'] }
```

对于 `Category` 模型，你添加了 `unique=True` 来强制 slug 唯一，但对于条目来说，稍微不同的设置会更好。大多数优秀的博客软件构建的 URL 都包含条目的发布日期（因此它们看起来像 *2007*10/09/entry-title/），这意味着你真正需要的是 slug 和发布日期的 *组合* 是唯一的。Django 通过一个名为 `unique_for_date` 的选项提供了一种简单的方法来指定这一点：

```python
slug = models.SlugField(unique_for_date='pub_date')
```

**55**

第 4 章 ■﻿ 一个 Django 驱动的博客

这将告诉 Django，每个日期只允许使用一次特定的 slug。`unique_for_date` 约束是 Django 支持的三种基于日期的约束之一。另外两种是 `unique_for_month` 和 `unique_for_year`。`unique_for_date` 允许一个给定值每天只使用一次，而另外两种约束分别将值限制为每月使用一次和每年使用一次。

为 `pub_date` 字段提供一个合理的默认值也是个好主意。大多数情况下，条目会在录入的当天“发布”，因此默认使用当前日期和时间对博客作者来说会很方便。Django 允许你通过 `default` 选项为任何类型的字段指定默认值。唯一的问题是如何指定一个“当前时刻”的默认值。

答案在于 Python 的标准 `datetime` 模块。该模块提供了一个函数 `datetime.datetime.now()`，用于获取当前日期和时间，并返回适合填充 `DateTimeField` 的正确类型对象（如前所述，即一个 Python `datetime` 对象）。因此，在 `models.py` 文件顶部添加一条 import 语句，使 `datetime` 模块可用：

```python
import datetime
```

然后编辑 `pub_date` 字段以添加默认值：

```python
pub_date = models.DateTimeField(default=datetime.datetime.now)
```

注意这里没有括号——是 `datetime.datetime.now`，*而不是* `datetime.datetime.now()`。在指定默认值时，Django 允许你提供一个合适的值或一个函数，该函数会按需生成合适的值。在这个例子中，你提供了一个函数，Django 会在需要默认值时调用它。这确保了每次都能生成正确的当前日期时间。

**警告：函数 vs. 返回值**

Python 允许你直接引用函数，并将其作为“一等”对象传递，就像传递任何其他类型的值一样。区别仅仅在于你省略了括号，就像你对 `pub_date` 字段的默认值所做的那样。理解函数与调用函数返回值之间的区别，对于有效使用 Django 的许多部分至关重要。在这个例子中，如果默认值被指定为 `datetime.datetime.now()`，它只会在模型首次加载时被调用一次，之后便不再调用，从而产生一个看似不变的默认值。

通常，Python 程序员将这种操作称为传递一个*可调用对象*，即一个可以作为函数调用的值（尽管在 Python 的一些高级用法中，你可能会遇到一些可调用但并非真正函数的东西）。

还有其他一些情况（本书后面你会看到其中一些），这种区别很重要，并且可能导致应用程序中出现意想不到的细微错误，因此，在需要传递一个函数并让它被重复调用的情况下，一定要小心地省略括号。

**作者、评论和精选条目**

由于博客需要支持多位作者，你需要一种方法来标记每个条目的作者。在上一章中，当你实现搜索关键词时，你看到 Django 提供了 `ForeignKey` 字段用于关联一个模型到另一个模型（并将其转换为数据库中的外键）。显而易见的解决方案是创建一个代表作者的模型，并在每个条目上设置一个外键将其与作者关联。

这是 Django 能极大帮助你的一种情况。捆绑的应用程序 `django.contrib.auth` 提供了一个 `User` 模型。（这是你第一次运行 `manage.py syncdb` 时创建的用户账户，它作为 `User` 模型的一个实例存储在数据库中。）该模型位于模块 `django.contrib.auth.models` 中，因此你需要在博客的 `models.py` 文件中添加一条 import 语句。从 `django.contrib.auth.models` 中导入 `User`，然后向 `Entry` 模型添加外键：

```python
author = models.ForeignKey(User)
```

**警告：为什么不将当前用户指定为默认值？**

在费了一番功夫设置了自动填充的 slug 和默认当前日期时间的 `pub_date` 字段之后，你可能会想，为什么我不在这里使用默认值来在编写条目时填充当前用户呢？主要原因是，在管理界面中，Django 假设你只会授予你信任的人访问权限，因此他们会正确填写这类字段。如果你熟悉 Django 的管理界面，你可以将其设置为自动填充该字段（并强制执行各种其他限制，例如只允许用户编辑自己的条目）。但通常来说，在你不完全信任某人的情况下，最好不要使用管理界面。

相反，你应该设置自己的视图，以强制执行你想要的任何安全或其他行为（在第 9 章中，你将看到一个这样做的示例）。

另一个易于添加的功能是每个条目允许或禁止评论的方式。你还没有看到实际处理用户提交评论的代码（这将在稍后出现）；然而，你需要在 `Entry` 模型上添加一些东西，以便能够检查是否允许评论。那么，让我们为此添加一个字段：

```python
enable_comments = models.BooleanField(default=True)
```

`BooleanField` 只有两个可能的值——`True` 或 `False`——在基于 Web 的表单中，它将由一个复选框表示。我给它一个默认值 `True`，因为大多数人可能希望默认开启评论，但条目的作者可以在管理界面中取消选中该复选框以禁用评论。

在查看 `BooleanField` 时，请记住，你的功能列表中的一项是能够将条目标记为“精选”，以便它们可以被单独挑选出来进行特殊展示。

使用 `BooleanField` 也很容易实现：

```python
featured = models.BooleanField(default=False)
```

这次，将默认值设置为 `False`，因为只有少数特定的条目才应该是精选的。

**不同类型的条目**

你还需要支持标记为“草稿”的条目，这些条目不打算公开显示。这意味着你需要某种方式来记录条目的状态。一种方法是使用另一个 `BooleanField`，名称如 `is_draft` 或 `is_public`。然后你可以查询具有适当值的条目，作者可以选中或取消选中该复选框来控制条目是否公开显示。

但更好的做法是使用一些以后可以扩展的东西。如果将来需要增加一个可能的值，`BooleanField` 就无法工作了。理想的解决方案是某种方式来指定一个选项列表，并允许用户从中选择；这样，如果你需要更多选项，只需将它们添加到列表中即可。Django 通过一个名为 `choices` 的选项提供了一种简单的方法来实现这一点。以下是实现方式：

```python
STATUS_CHOICES = (
    (1, 'Live'),
    (2, 'Draft'),
)

status = models.IntegerField(choices=STATUS_CHOICES, default=1)
```

这里你使用了 `IntegerField`，顾名思义，它在数据库中存储一个数字——一个整数。但你使用了 `choices` 选项并为其定义了一组选项。传递给 `choices` 选项的值需要是一个列表或元组，其中的每个项目也需要是一个包含以下两个项目的列表或元组：

*   要存储在数据库中的实际值

*   代表该选项的人类可读名称

你还指定了一个默认值：与 `Live` 状态关联的值，该状态表示博客条目将在网站上实时显示。

你可以在 Django 的任何模型字段类型中使用 `choices`，但通常它在 `IntegerField`（你可以用它为一组数字选项提供有意义的名称）和 `CharField`（例如，你可以用它来在数据库中存储简短缩写，同时仍然跟踪它们所代表的完整单词或短语）中最有用。

如果你曾使用过其他支持枚举的编程语言，那么这与此概念类似。实际上，你可以（而且很可能应该）让它看起来更相似一些。编辑 `Entry` 模型，使其开头如下所示：

```python
class Entry(models.Model):
    LIVE_STATUS = 1
    DRAFT_STATUS = 2
    STATUS_CHOICES = (
        (LIVE_STATUS, 'Live'),
        (DRAFT_STATUS, 'Draft'),
    )
```

**58**

第 4 章 ■ 一个基于 Django 的博客

现在，在查询特定类型的条目时，无需再硬编码整数值，而是可以引用 `Entry.LIVE_STATUS` 或 `Entry.DRAFT_STATUS`，并确保其值为正确的。状态字段也可以更新：

```python
status = models.IntegerField(choices=STATUS_CHOICES, default=LIVE_STATUS)
```

而且，为了展示添加新选项是多么容易，我们再加入第三个选项：隐藏。

这个常见选项由流行的博客软件包提供，适用于条目并非草稿但也不应公开显示的情况。现在 `Entry` 模型的相关部分如下所示：

```python
LIVE_STATUS = 1
DRAFT_STATUS = 2
HIDDEN_STATUS = 3
STATUS_CHOICES = (
    (LIVE_STATUS, 'Live'),
    (DRAFT_STATUS, 'Draft'),
    (HIDDEN_STATUS, 'Hidden'),
)
```

正如你可以引用 `Entry.LIVE_STATUS` 和 `Entry.DRAFT_STATUS` 一样，现在你也可以引用 `Entry.HIDDEN_STATUS`。

**警告：小心“魔法数字”**

通常，每当你发现自己编写的代码依赖于某个特定的固定值（例如 `Entry` 类的状态值）时，更好的做法是创建一个变量来保存该值，并引用该变量。（这有时被称为*常量*，尽管 Python 对此没有任何特殊的语义。）这样，如果该值（许多程序员称这类值为“魔法数字”）需要更新，你只需在代码中修改一处即可。

在 Python（以及许多其他编程语言）中，这类常量的名称通常全部大写，以表明它们与其他变量具有不同的含义。

（你已经看到 Django 的设置全部使用大写名称；这就是原因。）

**对条目进行分类和打标签**

你还记得，功能列表要求两种类型的条目分组：分类（你已经通过 `Category` 模型为此打下了一些基础）和标签。设置 `Entry` 模型以使用分类很简单：

```python
categories = models.ManyToManyField(Category)
```

`ManyToManyField` 是关联两个模型的另一种方式。外键允许你仅关联另一个模型类的一个特定对象，而 `ManyToManyField` 则允许你关联任意数量的对象。在管理界面中，这将显示为一个 HTML `<select multiple>` 元素中的分类列表。

**59**

第 4 章 ■ 一个基于 Django 的博客

**警告：多对多关系如何工作**

在数据库层面，`ManyToManyField` 实际上由一个单独的*连接表*表示。该表中的每一行包含两个外键：一个指向关系的一侧，另一个指向另一侧。在这种情况下，该表将被称为 `coltrane_entry_categories`，每一行都有一个指向条目表的外键和一个指向分类表的外键。

你可能永远不需要显式地引用这个连接表。然而，了解它的存在并知道它是如何工作的，是一个好主意，哪怕只是为了提醒自己，对多对多关系的某些方面进行选择或过滤时，总是需要连接这个额外的表。（另一方面，基于外键的查询——取决于你进行查询时使用的具体参数——有时根本不需要执行连接操作。）

打标签则稍微复杂一些，因为标签最终需要应用于两个不同的模型：你正在编写的 `Entry` 模型和（下一章中）用于表示链接日志的 `Link` 模型。你可以定义两个 `Tag` 模型——一个用于条目，一个用于链接——或者设置多个多对多关系，使单个 `Tag` 模型足以满足两者，但 Django 以*通用关系*的形式提供了一个更简单的解决方案。

通用关系实际上涉及两种特殊的字段类型：`GenericForeignKey` 和 `GenericRelation`，它们允许一个模型与项目中安装的任何其他模型建立关系。由于实现这一功能所需的复杂性，它们的设置和使用可能有点棘手。在这个特定案例中你很幸运：有一个开源的 Django 应用程序通过通用关系实现了标签功能，并且已经完成了所有困难的工作。
```

这个应用程序叫做`django-tagging`，你可以从[`code.google.com/p/django-tagging/`](http://code.google.com/p/django-tagging/)下载它。获取一份副本并解压，使其提供的`tagging`模块位于你的Python路径中，然后将`tagging`添加到你的`INSTALLED_APPS`设置中。要向你的Entry模型添加标签，你需要导入`django-tagging`中定义的自定义字段类型，因此在weblog的`models.py`文件中添加以下导入语句：

```python
from tagging.fields import TagField
```

接下来，将以下内容添加到Entry模型中：

```python
tags = TagField()
```

这可能感觉有点奇怪，但实际上这是处理标签的正确方式，原因有二：

*   Django提供了许多内置字段类型供你添加到模型中，但它不可能涵盖你在模型类中可能需要表示的所有内容。因此，除了内置字段之外，Django还提供了一个用于编写自定义字段类型的API。`django-tagging`提供的`TagField`仅仅是这方面的一个例子。

*   将常见功能类型封装到可重用的“可插拔”应用程序中，正是Django试图鼓励的做法。在这种情况下，该应用程序是由其他人编写的，并且没有捆绑在`django.contrib`中，这不应成为阻碍。随着你更多地使用Django，你很可能会利用庞大的第三方应用程序生态系统，这些应用程序使你无需为许多常见功能重新发明轮子。

**60**

第4章 ■ 一个基于Django的博客

**警告：了解更多关于通用关系的信息**

我故意省略了通用关系如何工作的细节，因为它们有些复杂，并且需要比你现在所掌握的更深入的Django理解。如果你想了解更多关于它们的信息，相关代码位于Django捆绑的`django.contrib.contenttypes`应用程序中，完整的详细信息可在官方[Django文档](http://docs.djangoproject.com/en/dev/ref/contrib/contenttypes/)中找到。

**无需编写HTML即可撰写条目**

Entry模型的最后一个重要功能是能够在不使用原始HTML编写的情况下撰写条目。大多数流行的博客应用程序允许用户使用更简单的语法编写条目，该语法会根据需要自动转换为HTML。

有许多广泛使用的系统可以接收带有少量特殊语法的纯文本并执行转换。Textile、Markdown、BBCode和reStructuredText是最流行的。

一种处理方式是使用模板过滤器。正如你在上一章所见，Django的模板系统允许你对模板中的变量应用过滤器（就像你使用escape过滤器来防止跨站脚本攻击时那样）。Django内置了现成的模板过滤器，可以对模板中的任意文本应用Textile、Markdown和reStructuredText格式，这将是一个简单的解决方案。不幸的是，这也是一个*昂贵*的解决方案。每次显示条目时都运行文本到HTML的转换器，会不必要地消耗服务器上的CPU周期，尤其是因为生成的HTML每次都是相同的。更好的解决方案是只在条目保存到数据库时生成一次HTML，然后直接检索它用于显示。

你可以直接将生成的HTML存储在body和excerpt字段中，但这会失去使用更简单语法编写条目的好处。一旦你回去编辑条目，看到的将是HTML而不是生成它的纯文本。因此，你真正需要的是单独的一对字段来存储HTML，以及一段代码在每次保存条目时生成它。如果你之前担心数据库规范化——即信息不应被不必要地重复——那么这就是刻意反规范化很有用的一个好例子。在大多数消费级网络托管中，磁盘空间远比处理器时间丰富，因此接受数据库中的一点冗余以换取每次页面浏览时更少的处理，是一个很好的权衡。

首先，让我们添加字段：

```python
excerpt_html = models.TextField(editable=False, blank=True)

body_html = models.TextField(editable=False, blank=True)
```

与它们的纯文本对应字段一样，这两个字段都使用了`TextField`。它们也都使用了`blank`选项，因为你不想让用户在这些字段中输入任何内容。它们还添加了`editable=False`选项。这告诉Django在为Entry模型生成表单时不要显示这些字段，因为你会自动生成HTML放入其中。

第4章 ■ 一个基于Django的博客

**61**

在保存条目时生成HTML实际上相当简单。所有Django模型继承的基类`Model`定义了一个名为`save()`的方法，各个模型可以重写该方法以提供自定义行为。唯一困难的部分是选择要使用的文本到HTML转换器。我喜欢Markdown，所以我就用它。有一个开源的[Python Markdown转换器可用，你可以从https://sourceforge.](https://sourceforge)下载。它提供了一个名为`markdown`的模块，其中包含用于进行文本到HTML转换的`markdown`函数。这意味着你需要多使用一条import语句：

```python
from markdown import markdown
```

Entry模型内部的`save()`方法相当简短：

```python
def save(self, force_insert=False, force_update=False):

    self.body_html = markdown(self.body)

    if self.excerpt:

        self.excerpt_html = markdown(self.excerpt)

    super(Entry, self).save(force_insert, force_update)
```

这段代码对`body`字段运行Markdown，并将生成的HTML存储在`body_html`中。它还对`excerpt`字段进行类似的转换（在检查是否输入了摘要之后；记住它是可选的），然后保存条目。请注意，`save()`方法接受几个额外的参数。Django在内部使用这些参数来强制在保存到数据库时执行特定类型的查询。（在某些情况下，有必要强制执行INSERT或UPDATE查询。通常，Django会根据是保存新对象还是更新现有对象来简单地选择其中一个。）`save()`方法必须接受这些参数并将它们传递给基类实现。

**警告：使用super**

使用子类化的面向对象语言通常需要提供一种方式来访问父类的特性，即使这些特性正在被重写。不同语言的约定各不相同，但在Python中，标准做法是使用`super`，如前面的代码所示。

**收尾工作**

现在你已经拥有了处理条目功能列表所需的所有字段。花了一些时间才覆盖完整个列表，但如果你查看Entry模型，你会注意到它只有大约30行实际代码。Django设法在非常少量的代码中打包了大量功能。不过，在继续之前，让我们为这个模型添加一些额外的点缀，使其更易于使用。

你已经从Category模型中看到，Django在管理界面中显示模型名称时会尝试将其复数化，有时结果不正确。因此，让我们也为Entry模型添加一个复数名称：

```python
class Meta:

    verbose_name_plural = "Entries"
```

**62**

第4章 ■ 一个基于Django的博客

同时，你还可以为模型添加默认排序。在这种情况下，你希望条目按日期排序，最新的条目排在前面，因此你将在内部Meta类中添加一个`ordering`选项：

```python
ordering = ['-pub_date']
```

现在，当检索条目列表时，Django将使用`ORDER BY pub_date DESC`。

让我们继续添加一个`__unicode__()`方法，以便获得条目的简单字符串表示：

```python
def __unicode__(self):

    return self.title
```

为大多数字段添加`help_text`也是一个好主意。根据你的判断决定哪些字段需要它，但可以随意与本书中包含的Entry模型完整版本进行比较并借鉴。

最后，让我们再添加一个方法：`get_absolute_url()`。还记得第2章中，Django的标准约定是模型指定自己的URL。在这种情况下，你将返回一个包含条目发布日期及其slug的URL：

```python
def get_absolute_url(self):

    return "weblog/%s/%s/" % ➥

        (self.pub_date.strftime("%Y/%b/%d").lower(), self.slug)
```

再次，你使用了 Python 的标准字符串格式化。在这种情况下，你插入了两个值：条目的`pub_date`（通过 Python datetime 对象上可用的`strftime()`方法进行了一些额外格式化），以及条目的`slug`。这个特定的格式化字符串将产生一个类似`/weblog*2007*oct/09/my-entry/`的 URL。`strftime()`中的`%b`字符生成月份的三字母缩写（你使用`lower()`方法强制将其转换为小写，以确保 URL 始终小写）。通常，我更喜欢这种缩写而不是数字月份表示，因为它更具可读性。如果你希望月份用数字表示，请使用`%m`而不是`%b`。

## 到目前为止的博客模型

你现在已经拥有了所需三个模型中的两个。只剩下`Link`模型需要编写，你将在下一章中处理它。本章的其余部分将介绍博客中条目的视图和 URL。但在继续之前，让我们暂停一下，整理`models.py`文件，以便以后更容易理解和编辑。

我之前提到过 Python 有一个官方风格指南。在编写 Python 代码时遵循该指南是个好主意，因为它会使你的代码对任何需要阅读它的人（包括你自己）更清晰、更易理解。还有一个（更短的）Django 风格指南，它也提供了一些有用的约定来保持代码的可读性。模型类的指南是按以下顺序排列：

1. 任何常量和/或选项列表
2. 完整的字段列表
3. `Meta`类（如果存在）
4. `__unicode__()`方法
5. `save()`方法（如果被重写）
6. `get_absolute_url()`方法（如果存在）
7. 任何其他自定义方法

对于复杂模型，我还喜欢将字段列表拆分为逻辑组，并用简短注释说明每组的作用。通常，如果尽可能按字母顺序排列字段名称和选项，查找内容会更方便。基于此，以下是目前完整的`models.py`文件，经过整理和格式化，使其清晰易读：

```python
import datetime

from django.contrib.auth.models import User

from django.db import models

from markdown import markdown

from tagging.fields import TagField

class Category(models.Model):

    title = models.CharField(max_length=250,

                             help_text='最多 250 个字符。')

    slug = models.SlugField(unique=True, help_text="➥

建议值自动从标题生成。必须唯一。")

    description = models.TextField()

    class Meta:

        ordering = ["title"]

        verbose_name_plural = "Categories"

    def __unicode__(self):

        return self.title

    def get_absolute_url(self):

        return "/categories/%s/" % self.slug

class Entry(models.Model):

    LIVE_STATUS = 1

    DRAFT_STATUS = 2

    HIDDEN_STATUS = 3

    STATUS_CHOICES = (

        (LIVE_STATUS, 'Live'),

        (DRAFT_STATUS, 'Draft'),

        (HIDDEN_STATUS, 'Hidden'),

    )
```

```python
# 核心字段。

    title = models.CharField(max_length=250,

                             help_text="最多 250 个字符。")

    excerpt = models.TextField(blank=True,

                               help_text="条目的简短摘要。可选。")

    body = models.TextField()

    pub_date = models.DateTimeField(default=datetime.datetime.now)

# 用于存储生成的 HTML 的字段。

    excerpt_html = models.TextField(editable=False, blank=True)

    body_html = models.TextField(editable=False, blank=True)

# 元数据。

    author = models.ForeignKey(User)

    enable_comments = models.BooleanField(True)

    featured = models.BooleanField(default=False)

    slug = models.SlugField(unique_for_date='pub_date',

                            help_text="建议值自动从标题生成。➥

必须唯一。")

    status = models.IntegerField(choices=STATUS_CHOICES, default=LIVE_STATUS,

                                 help_text="只有状态为“Live”的条目➥

才会公开显示。")

# 分类。

    categories = models.ManyToManyField(Category)

    tags = TagField(help_text="用空格分隔标签。")

    class Meta:

        ordering = ['-pub_date']

        verbose_name_plural = "Entries"

    def __unicode__(self):

        return self.title

    def save(self, force_insert=False, force_update=False):

        self.body_html = markdown(self.body)

        if self.excerpt:

            self.excerpt_html = markdown(self.excerpt)

        super(Entry, self).save(force_insert, force_update)

    def get_absolute_url(self):

        return "/weblog/%s/%s/" % (self.pub_date.strftime("%Y/%b/%d").lower(), self.slug)
```

现在，在项目目录中运行`manage.py syncdb`。它将添加新的`Entry`模型表（以及它与`Category`模型多对多关系的连接表），以及你正在使用的`tagging`应用中的几个模型表。接下来，使用管理界面为博客添加几个测试条目；你即将开始为它们编写视图，因此需要一些条目来操作。

## 编写第一个视图

打开你在`coltrane`目录中创建的`views.py`文件，并在顶部添加几个 import 语句，以包含这些视图所需的内容：

```python
from django.shortcuts import render_to_response

from coltrane.models import Entry
```

第一行你已经见过：`render_to_response()`是一个快捷函数，负责加载和渲染模板，并返回一个`HttpResponse`。第二行导入你刚刚创建的`Entry`模型，这样你就能从数据库中检索条目进行显示。

对于你的第一个视图，从一个简单的索引开始，显示所有“已发布”的条目。代码如下：

```python
def entries_index(request):

    return render_to_response('coltrane/entry_index.html',

                              { 'entry_list': Entry.objects.all() })
```

接下来，在你的模板目录（你为 `cms` 项目设置的模板目录）中创建一个 `coltrane` 目录，并在其中放置一个 `entry_index.html` 文件。将以下 HTML 添加到文件中：

```html
<html>

<head>

<title>条目索引</title>

</head>

<body>

<h1>条目索引</h1>

{% for entry in entry_list %}

<h2>{{ entry.title }}</h2>

<p>发布于 {{ entry.pub_date|date:"F j, Y" }}</p>

{% if entry.excerpt_html %}

{{ entry.excerpt_html|safe }}

{% else %}

{{ entry.body_html|truncatewords_html:"50"|safe }}

{% endif %}

<p><a href="{{ entry.get_absolute_url }}">阅读完整条目</a></p> {% endfor %}

</body>

</html>
```

**66**

第 4 章 ■ 一个基于 Django 的博客

请注意，你在这里使用了一个过滤器来显示摘要。你会记得，Django 的模板系统会自动“转义”变量的内容，以防止跨站脚本攻击。虽然大多数时候你需要这种保护，但你知道这些变量的内容是安全的，因为它们来自受信任用户通过管理界面输入的数据。`safe` 过滤器让你告诉 Django，你信任某个特定变量，它不需要任何转义。

最后，你需要设置一个 URL。打开 `cms` 目录中的 `urls.py` 文件，在 URL 模式列表中，在用于平面页面的全捕获模式之前添加以下模式：

```python
(r'^weblog/$', 'coltrane.views.entries_index'),
```

此时，你应该能够[访问 http://127.0.0.1:8000/weblog/](http://127.0.0.1:8000/weblog/)。你将看到所有已创建的条目，并使用你刚刚创建的模板进行显示。关于该模板，有几点值得注意：

*   你使用了一个新的过滤器：`date`。这是你看到的第一个接受参数的过滤器，本例中参数是一个格式化字符串，用于描述如何呈现日期。其语法类似于 `strftime()` 方法的语法，只是它不使用百分号来标记格式化字符。“2007 年 10 月 10 日”是该格式化字符串产生结果的一个示例。

• 你正在使用 `if` 标签来测试每篇日志是否有摘要。如果有，则显示摘要；如果没有，则显示日志正文的前 50 个单词。

• 当没有摘要时，日志正文会通过 `truncatewords_html` 过滤器截断。该过滤器的参数指定允许保留的单词数量。达到限制后，过滤器会在文本片段末尾添加省略号（. . .），向读者提示完整日志中还有更多内容。顾名思义，`truncatewords_html` 过滤器能够识别 HTML 标签，并且不会将其计入单词数。同时，它还会跟踪未闭合的标签，如果在闭合标签之前截断文本，则会自动补全这些标签。（另一个独立的过滤器 `truncatewords` 则仅按指定单词数截断，不处理 HTML 标签。）

显示所有日志的索引页是一个不错的开端，但这仅仅是开始。你还需要能够显示单篇日志，并且需要根据从 URL 中读取的信息来查询它们。在本例中，`Entry` 模型上的 `get_absolute_url()` 方法会生成一个包含（格式化后的）`pub_date` 和日志 `slug` 的 URL。

在编写检索日志的视图之前，我们先来看看它的 URL 模式。这能提示你如何从 URL 中提取信息：

```
(r'^weblog/(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/(?P<slug>[-\w]+)/$', 'coltrane.views.entry_detail'),
```

这个模式比你之前见过的 URL 模式复杂得多。正则表达式要匹配多个部分，并且多次使用了奇怪的 `?P` 结构。让我们一步步来解析。

第 4 章 ■ 一个基于 Django 的博客

**67**

首先，在 Python 的正则表达式语法中，一组以 `?P` 开头、后跟方括号中的名称和模式的圆括号，用于匹配一个“命名组”。也就是说，URL 中匹配这些部分的任何文本都会被存入一个字典，其中键是方括号中的名称，值是匹配到的文本部分。因此，这个 URL 要查找四个命名组：`year`、`month`、`day` 和 `slug`。

一旦理解了这一点，这些命名组中使用的实际模式就相当简单了：

• `year` 的 `\d{4}` 会匹配四个连续的数字。

• `month` 的 `\w{3}` 会匹配三个连续的字母：你在 `get_absolute_url()` 方法中使用的 `%b` 格式化器会将月份返回为三个字母的字符串，例如 “oct” 或 “jun”。

• `day` 的 `\d{2}` 会匹配两个连续的数字。

• `slug` 的 `[-\w]+` 稍微复杂一些。它会匹配任意连续的字符序列，其中每个字符可以是字母、数字或连字符。这正好与 Django 在 `SlugField` 中允许的字符集相同。

当 URL 匹配此模式时，Django 会将命名组作为关键字参数传递给指定的视图函数。这意味着 `entry_detail` 视图将接收到名为 `year`、`month`、`day` 和 `slug` 的关键字参数，这将使查找日志的过程变得更加简单。让我们通过编写 `entry_detail` 视图来看看它是如何工作的：

```python
def entry_detail(request, year, month, day, slug):
    import datetime, time
    date_stamp = time.strptime(year+month+day, "%Y%b%d")
    pub_date = datetime.date(*date_stamp[:3])
    return render_to_response('coltrane/entry_detail.html',
                              { 'entry': Entry.objects.get(pub_date__year=pub_date.year,
                                                           pub_date__month=pub_date.month,
                                                           pub_date__day=pub_date.day,
                                                           slug=slug) })
```

这里唯一复杂的地方是解析日期。首先，你使用了 Python 标准 `time` 模块中的 `strptime` 函数。该函数接受一个表示日期或时间的字符串，以及一个类似于传递给 `strftime()` 的格式字符串，并将结果解析为一个时间元组。接下来，你只需将 `year`、`month` 和 `day` 拼接起来，并提供与 `get_absolute_url()` 方法中相同的格式字符串。然后，你可以将该结果的前三个元素传递给 `datetime.date`，从而得到一个日期对象。

**68**

第 4 章 ■ 一个基于 Django 的博客

**警告：理解 Python 函数参数**

Python 中的函数和方法可以通过两种形式传递和接收参数：*位置*参数（其含义由参数传递的顺序决定）和*关键字*参数（其名称直接与值一起包含）。

这与 Python 内置的列表和字典类型非常吻合，因此提供了两种简化参数传递的快捷方式。将列表作为参数传递，并在其前面加上一个星号（`*`），会导致列表中的每个项按顺序被用作单独的位置参数。将字典作为参数传递，并在其前面加上两个星号（`**`），会导致字典的键被用作单独关键字参数的名称，而字典的值则成为这些参数的值。

当 Python 函数需要接受任意集合的可选参数，或者根据不同的情况接受许多不同的参数时，通常这样定义：

```python
def my_func(*args, **kwargs):
```

该函数随后可以访问一个名为 `args` 的列表（包含传递给它的所有位置参数）和一个名为 `kwargs` 的字典（包含传递给它的所有关键字参数）。函数可以查看这些变量来确定需要做什么。

这就是 Django ORM 能够根据你的模型字段接受查找参数的方式。它的方法没有固定的参数签名；相反，这些方法接受定义为 `**kwargs` 的任意关键字参数集，然后查看这些参数来确定要查询哪些字段。

最后，你返回一个响应，其中模板上下文将是该日志。日志是通过查找参数检索到的，这些参数会查找与 URL 中的 `year`、`month`、`day` 和 `slug` 匹配的日志。

由于你在 `slug` 字段上使用了 `unique_for_date`，这个组合足以唯一标识数据库中的任何日志。你在这里使用的 `get` 方法也是新的。

`filter` 返回一个 `QuerySet`，表示所有匹配查询的对象集合，而 `get` 则尝试返回一个且仅一个对象。（如果没有对象匹配你的查询，或者有多个对象匹配，它会引发异常。）

现在，创建模板 `coltrane/entry_detail.html`，并以你喜欢的任何方式填充它。然后，如果尚未添加，请将新的 URL 模式添加到项目的 `urls.py` 文件中，在浏览器中重新加载日志索引页面，并点击其中一篇日志的链接，查看新视图的实际效果。

不过，这个视图并不完美。如果你为一个不存在的日志尝试一个格式正确的 URL（例如 `weblog/1946/sep/12/no-entry-here/`），你会收到一条错误消息和一个回溯信息。

这个异常是 `Entry.DoesNotExist`，这是 Django 告诉你没有匹配你条件的日志。在这种情况下，最好返回一个 HTTP 404“页面未找到”错误。你可以通过将查询包装在 `try` 块中，捕获 `DoesNotExist` 异常，然后返回适当的响应来手动实现。但这会是重复性的工作。尝试检索可能存在也可能不存在的内容，并在不存在时返回 404，是 Web 开发中经常需要做的事情。因此，与其手动操作，不如使用 Django 为此目的提供的辅助函数：`get_object_or_404()`。首先，将 `views.py` 顶部的导入语句修改为：

```python
from django.shortcuts import get_object_or_404, render_to_response
```

然后你可以像这样重写视图：

```python
def entry_detail(request, year, month, day, slug):
    import datetime, time
    date_stamp = time.strptime(year+month+day, "%Y%b%d")
    pub_date = datetime.date(*date_stamp[:3])
    entry = get_object_or_404(Entry, pub_date__year=pub_date.year,
                              pub_date__month=pub_date.month,
                              pub_date__day=pub_date.day,
                              slug=slug)
    return render_to_response('coltrane/entry_detail.html',
                              { 'entry': entry })
```

`get_object_or_404()` 快捷方式将使用你刚刚尝试过的相同 `get()` 查找，但它会捕获 `DoesNotExist` 异常并重新抛出 `django.http.Http404` 异常。Django 的 HTTP 处理代码会识别此异常，并将其转换为 HTTP 404 响应。

## 使用 Django 的通用视图

到目前为止，你只编写了两个视图——一个条目索引视图和一个条目详情视图——但这看起来已经可能变得繁琐和乏味。你还需要用于最新条目的视图；用于按日、月和年浏览条目的视图；以及用于按分类和标签浏览条目的视图。更糟糕的是，其中很多工作将非常重复：基于日期进行查询，并返回一个或多个条目作为结果。如果能避免手动完成所有这些工作，那岂不是很好？

事实证明，你可以通过使用 Django 内置的通用视图来实现这一点。无论 Web 应用呈现的内容类型如何，它们都需要几种极其常见的视图模式。因此，Django 包含了多组视图，这些视图旨在与任何模型配合使用，并处理这些常见任务。广义上讲，这些任务可分为四组：

• 执行简单的重定向，并仅根据 URL 渲染模板

• 显示对象列表和单个对象

• 创建基于日期的归档

• 创建、检索、更新和删除（有时称为 CRUD）对象

这个博客将严重依赖基于日期的归档，因此我将向你展示其工作原理。进入 `urls.py` 文件，删除指向你的 `entry_detail` 视图的模式。将其替换为：

```python
(r'^weblog/(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/(?P<slug>[-\w]+)/$', 'django.views.generic.date_based.object_detail', entry_info_dict),
```

这使用了一个名为 `entry_info_dict` 的变量，但你尚未定义它。因此，在 URL 模式列表上方（但在 import 语句下方），像这样定义它：

```python
entry_info_dict = {
    'queryset': Entry.objects.all(),
    'date_field': 'pub_date',
}
```

现在，对 `entry_detail.html` 模板做一处修改。任何引用变量 `entry`（你的视图之前提供的）的地方，都将其改为 `object`。你还可以删除之前编写的 `entry_detail` 视图，因为它不再需要。接下来，返回浏览器，点击进入一个条目的 URL。它将从数据库中正确检索，并按照模板中的指定进行显示。不存在的条目 URL 将返回 404，就像你开始使用 `get_object_or_404()` 后的 `entry_detail` 视图一样。

Django 是如何做到这一点的？答案其实相当简单。通用视图希望接收一些参数来告诉它需要做什么，然后它可以依赖这样一个事实：Django 数据库 API 和模板系统在所有情况下都以相同的方式工作。

`queryset` 参数是关键（正如你在第 3 章中记得的那样），因为 Django 的许多数据库查询方法实际上返回一种称为 `QuerySet` 的特殊对象，该对象在执行实际查询之前可以进一步过滤和修改。在这种情况下，你向通用视图传递了 `Entry.objects.all()`，这是一个代表数据库中所有条目的 `QuerySet`。你还提供了 `date_field` 参数，它告诉通用视图模型上的哪个字段代表你想要过滤的日期。其余必需的参数都在 URL 中：`year`、`month`、`day` 和 `slug` 由通用视图接收，方式与 `entry_detail` 视图接收它们的方式相同，并且它执行了你之前所做的相同数据库查询。

但是，由于你可以使用不同的参数集重用通用视图，因此你可以使用它为*任何*模型创建基于日期的归档，这意味着你不必一遍又一遍地编写所有重复的代码。（特别是，你可以使用不同的 `queryset` 参数值以及可能的 `date_field` 和/或 `slug_field` 来重用通用视图——如果模型的 slug 字段不叫 `slug` 的话。）你只需要设置正确的 URL 模式，并在字典中传递必要的参数集。

基于日期的通用视图都位于 `django.views.generic.date_based` 模块中。

共有七个，但你的博客功能只需要使用其中五个：

• `object_detail`：提供单个对象的视图（正如你已经看到的）。

• `archive_day`：提供给定日期的所有对象的视图。

• `archive_month`：提供给定月份的所有对象的视图。

• `archive_year`：提供给定年份中包含对象的月份列表，并可选择提供该年份所有对象的完整列表。（这是可选的，因为列表可能非常庞大。）

• `archive_index`：提供最新对象的列表。

那么，让我们重写 `urls.py` 文件，为条目使用通用视图。最终结果将如下代码所示（但为简单起见，我仍然使用已创建的 `cms` 项目）：

```python
from django.conf.urls.defaults import *
from django.contrib import admin
admin.autodiscover()
from coltrane.models import Entry

entry_info_dict = {
    'queryset': Entry.objects.all(),
    'date_field': 'pub_date',
}

urlpatterns = patterns('',
    (r'^admin/', include(admin.site_urls)),
    (r'^search/$', 'cms.search.views.search'),
    (r'^weblog/$', 'django.views.generic.date_based.archive_index',
     entry_info_dict),
    (r'^weblog/(?P<year>\d{4})/$',
```

你需要为每个视图创建模板。所有通用视图都接受一个可选参数来指定要使用的自定义模板名称（该参数恰如其分地命名为 `template_name`），但默认情况下它们将使用以下模板：

- `archive_index` 将使用 `coltrane/entry_archive.html`。
- `archive_year` 将使用 `coltrane/entry_archive_year.html`。
- `archive_month` 将使用 `coltrane/entry_archive_month.html`。
- `archive_day` 将使用 `coltrane/entry_archive_day.html`。
- `object_detail` 将使用 `coltrane/entry_detail.html`。

**警告：模板名称的确定方式**

Django 通用视图使用的默认模板名称均基于两条信息：通用视图所操作的模型，以及该模型所属的应用。在本例中，模型是 `Entry` 类，应用是 `coltrane`。为保持一致性，Django 在生成默认模板名称时会将两者均转换为小写。

如您所见，`object_detail` 视图会将条目放入名为 `object` 的变量中。在日归档和月归档视图中，您将获得一个条目列表，作为变量 `object_list`。在这两种情况下，您都可以通过一个名为 `template_object_name` 的可选参数来自定义这些视图。年归档视图——如前所述——默认只会为您提供一个包含已发布条目的月份列表。这将是模板中的变量 `date_list`。`archive_index` 视图会向其模板提供一个名为 `latest` 的变量，其中包含最新条目（最多 15 条）。您可以在相应的模板中使用 `for` 标签（就像之前在手动编写的条目索引中那样）来遍历这些列表。

日归档、月归档和年归档视图还会向模板提供一个额外的变量，用于表示它们所处理的日期或日期范围：分别是 `day`、`month` 和 `year`。正如您在手动编写的条目视图模板中已经看到的那样，您可以使用 `date` 模板过滤器，按照自己的喜好来格式化模板中显示的日期。

**警告：填充条目模板**

如果您想查看一套完整的（简单）示例模板，请查阅本书的示例代码（可从 Apress 网站下载）。请注意，这些模板确实使用了一些尚未介绍的功能，但您应该能够理解其中的大部分内容。

**解耦 URL**

至此，结合您已定义的模型、Django 的管理界面以及基于日期的通用视图，您已经拥有一个相当不错的博客应用了。但已经出现了一个大问题——它实际上不可重用，因为其 URL 与您所搭建的特定配置“耦合”在一起：

- 条目的 URL 模式集位于项目的 `urls.py` 文件中，这意味着您需要将它们复制到任何其他需要博客的项目中。
- URL 模式以及 `Entry` 和 `Category` 模型的 `get_absolute_url()` 方法（尽管您尚未为类别设置视图）都是硬编码的，并且假设了站点具有特定的 URL 布局。这是一个相当合理的布局，但某些用户可能想要不同的配置（例如，使用 *blog* 而不是 *weblog* 作为博客根目录）。

让我们来解决这个问题。首先，您已经看到 Django 提供了 `include()` 函数，用于在项目的特定位置插入一组 URL（就像您对管理应用所做的那样）。因此，让我们在博客应用内部创建一组可重用的 URL。进入其目录，创建一个名为 `urls.py` 的文件，然后将适当的导入语句和 URL 模式复制进去：

```python
from django.conf.urls.defaults import *
from coltrane.models import Entry

entry_info_dict = {
    'queryset': Entry.objects.all(),
    'date_field': 'pub_date',
}

urlpatterns = patterns('',
    (r'^$', 'django.views.generic.date_based.archive_index', entry_info_dict),
    (r'^(?P<year>\d{4})/$', 'django.views.generic.date_based.archive_year',
     entry_info_dict),
    (r'^(?P<year>\d{4})/(?P<month>\w{3})/$',
     'django.views.generic.date_based.archive_month',
     entry_info_dict),
    (r'^(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/$',
     'django.views.generic.date_based.archive_day',
     entry_info_dict),
    (r'^(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/➥
     (?P<slug>[-\w]+)/$',
     'django.views.generic.date_based.object_detail',
     entry_info_dict),
)
```

在项目的 `urls.py` 文件中，您可以移除对 `Entry` 模型的导入以及 `entry_info_dict` 变量，以及各条目的 URL 模式（以 `^weblog/` 开头的那些）。

你可以用一个 URL 模式来替换它们全部：

```python
(r'^weblog/', include('coltrane.urls')),
```

请注意，`weblog` 应用内部的 URLConf 模块在其任何 URL 模式中都不包含 `weblog/` 前缀。它依赖于项目来决定将这组 URL 放在何处。

你还可以在此处减少一些重复输入：`weblog` 的 URLConf 中使用的所有视图都以 `django.views.generic.date_based` 开头，反复输入这个并不有趣。同时，列表中第一个元素是一个显眼的空字符串。那个空字符串并不是一个 URL。它是一个特殊参数，允许你指定一个视图前缀，以防所有视图函数具有相同的模块路径。让我们利用这一点：

```python
urlpatterns = patterns('django.views.generic.date_based',
    (r'^$', 'archive_index', entry_info_dict),
    (r'^(?P<year>\d{4})/$', 'archive_year', entry_info_dict),
    (r'^(?P<year>\d{4})/(?P<month>\w{3})/$', 'archive_month', entry_info_dict),
    (r'^(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/$',
     'archive_day',
     entry_info_dict),
    (r'^(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/(?P<slug>[-\w]+)/$',
     'object_detail',
     entry_info_dict),
)
```

现在，Django 在尝试加载这些视图函数名称之前，会自动将 `django.views.generic.date_based` 添加到它们前面，这样就好多了。

现在你需要处理 `get_absolute_url()` 方法的问题。在 `Entry` 模型上，`get_absolute_url()` 返回一个硬编码了 *weblog* 的 URL，这不太好。有人可能会将这些 URL 插入到其网站 URL 布局的不同部分。解决方案是 Django 中的一对特性：一个允许你为 URL 模式命名，另一个允许你指定像 `get_absolute_url()` 这样的函数应通过查找具有特定名称的 URL 模式来实际返回一个值。

首先，你需要对 weblog 的 URLConf 再做一处修改：

```python
urlpatterns = patterns('django.views.generic.date_based',
    (r'^$', 'archive_index', entry_info_dict, 'coltrane_entry_archive_index'),
    (r'^(?P<year>\d{4}/$', 'archive_year', entry_info_dict, ➥
     'coltrane_entry_archive_year'),
    (r'^(?P<year>\d{4}/(?P<month>\w{3})/$', 'archive_month', entry_info_dict, ➥
     'coltrane_entry_archive_month'),
    (r'^(?P<year>\d{4}/(?P<month>\w{3})/(?P<day>\d{2}/)$', 'archive_day', ➥
     entry_info_dict, 'coltrane_entry_archive_day'),
    (r'^(?P<year>\d{4}/(?P<month>\w{3})/(?P<day>\d{2})/(?P<slug>[-\w]+)/$', ➥
     'object_detail', entry_info_dict, 'coltrane_entry_detail'),
)
```

你为这些 URL 模式中的每一个都添加了一个名称。这些名称由你的应用名称（以避免与其他应用中的 URL 模式名称冲突）和视图用途的描述组成。

现在你可以重写 `Entry` 模型上的 `get_absolute_url()` 方法：

```python
def get_absolute_url(self):
    return ('coltrane_entry_detail', (), { 'year': self.pub_date.strftime("%Y"), 'month': self.pub_date. ➥
     strftime("%b").lower(),
     'day': self.pub_date.strftime("%d"),
     'slug': self.slug })

get_absolute_url = models.permalink(get_absolute_url)
```

`get_absolute_url()` 方法现在返回一个元组，其元素如下：

*   你想要使用的 URL 模式的名称

*   一个包含要包含在 URL 中的任何位置参数的元组（在此例中，没有任何参数）

*   一个包含要包含在 URL 中的任何关键字参数的字典

最后一行是一个新概念：*装饰器*。装饰器是特殊的函数，它们本身不执行任何操作，但可用于改变其他函数的行为。你在此处使用的 `permalink` 装饰器（位于 `django.db.models` 中）实际上会重写 `get_absolute_url()` 函数以执行反向 URL 查找。它将扫描项目的 URLConf，查找具有指定名称的 URL 模式，然后使用该模式的正则表达式创建正确的 URL 字符串，并为需要嵌入到 URL 中的任何参数填入适当的值。

第 4 章 ■ 基于 Django 的博客系统

**75**

根据你为此项目设置的 URLConf，`permalink` 装饰器会找到 *weblog* 前缀，并跟随 `include()` 进入 `coltrane.urls`，在那里它会找到名为 `coltrane_entry_detail` 的模式，并用正确的值填充正则表达式。对于一篇发布于 2007 年 10 月 10 日、别名为 `test-entry` 的文章，此过程将生成 URL `/weblog/2007/oct/10/test-entry/`。如果你将根 URLConf 改为在 `blogs/` 下包含 `weblog` URL，则会生成 `/blogs/2007/oct/10/test-entry/`。

**警告：Python 装饰器语法**

在 Python 中，也可以使用略有不同的装饰器语法。你可以将其直接放在函数或方法定义的上方，并以 `at`（`@`）符号作为前缀。在这种情况下，这意味着将 `@models.permalink` 直接放在这行上方：

```python
def get_absolute_url(self):
```

此语法是在 Python 2.4 中引入的，因此如果你使用的是 2.4 或更高版本，它将正常工作。不过，我在 Django 应用程序中通常避免使用它，因为 Django 也支持 Python 2.3，而在该版本中，唯一可用的语法是在函数或方法定义下方调用装饰器。通常，编写代码时使其兼容尽可能多的 Python 版本是一个好主意。

现在，你已经完全将文章 URL 与项目以及任何关于特定站点 URL 布局的假设解耦了。这些 URL 可以插入到任何项目的 URL 层级中的任何位置，并且通过 `include()` 和 `permalink()` 装饰器，生成的 URL 将始终正确。

**展望未来**

再次强调，你在没有编写太多实际代码的情况下完成了大量工作。到目前为止，博客应用程序中最大的障碍仅仅是掌握第一个“真正”的 Django 应用程序的布局，以及 Django 提供的用于减少繁琐和重复代码的各种选项。它足够灵活，可以在任何需要博客的项目中重复使用。

至此，你已经掌握了 Django 的许多最重要概念——基本的模型/URL/视图/模板架构、每个组件的语法，以及解耦和代码复用的一般原则（有时称为 DRY，即“Don’t Repeat Yourself”的缩写，这是一条软件开发准则，规定只要可能，数据或功能的权威版本应该只有一个，且仅有一个）。你可能想在此暂停并回顾一下到目前为止所写的内容，因为你将开始加快节奏，更快地编写代码。一旦你对到目前为止介绍的概念和功能感到熟悉，就可以继续下一章了。在那里，你将通过编写 `Link` 类来完成博客模型，然后填充其余的基本视图。之后，你将更深入地研究 Django 的模板系统和一些更高级的功能。

第 5 章

扩展博客

**到**目前为止，你已经为博客应用程序编写了两个模型——`Category` 和 `Entry`——并设置了显示博客文章的视图。你还需要做一些工作来设置你希望用于文章的所有不同视图；然而，在此之前，让我们先回到博客的数据模型，通过添加最后一个模型类来完成它。

**编写 Link 模型**

正如 `Entry` 模型上的字段根据其使用方式逻辑上分为几组一样，你将用于表示链接的模型——一个名为 `Link` 的类——也需要用于几个不同目的的字段：

• **表示链接的核心字段**：标题、描述，当然还有要链接的 URL。

• **元数据**：这包括链接发布的日期和发布链接的用户名，以及是否允许对链接进行评论。

• **分类**：你将通过标签来实现这一点。

• **与外部链接发布服务的集成**：在本例中，你将使用 Delicious [(http://delicious.com)。](http://delicious.com)

让我们从模型的基本核心字段开始（与 `Category` 和 `Entry` 模型一样，此代码放在 `coltrane/models.py` 中）。和之前一样，你将逐步构建它（所以暂时不要运行 `syncdb`）：

```python
class Link(models.Model):
    title = models.CharField(max_length=250)
    description = models.TextField(blank=True)
    description_html = models.TextField(blank=True)
    url = models.URLField(unique=True)
```

这里有一个新的字段类型：`URLField`。顾名思义，它用于存储 URL。在数据库中，它只是一个 `VARCHAR` 列，就像大多数其他基于文本的字段类型一样，但在自动生成的表单（如管理界面显示的表单）中，将对此字段执行额外的验证：

**77**

**78**

第 5 章 ■ 扩展博客

• 输入的值将根据 HTTP URL 的语法进行检查，例如，它必须以 `http://` 或 `https://` 开头。

• 你将无法输入不存在或“损坏”的 URL。默认情况下，Django 会在验证期间向该 URL 发出 HTTP 请求，如果该 URL 返回 HTTP 错误状态（例如“404 Not Found”或“500 Internal Server Error”），则会拒绝接受该 URL。

你可以通过在设置 `URLField` 时使用关键字参数 `verify_exists=False` 来禁用此验证。

另外，请注意关键字参数`unique=True`。如第 4 章所述，这将在数据库级别生成一个`UNIQUE`约束，并且 Django 也会强制执行。此关键字参数将防止用户重复发布相同的链接。

最后，链接描述是可选的——你可能并不总是想输入一个。并且它使用了两个字段，就像`Entry`模型上的摘要和正文一样。稍后，你将添加一个自定义的`save()`方法来应用文本到 HTML 的转换。

你已经在`Entry`模型上看到了如何添加一个指向用户的外键来表示发布文章的人，并且你可以对`Link`模型执行相同的操作：

```python
posted_by = models.ForeignKey(User)
```

类似地，你可以添加发布日期和别名：

```python
pub_date = models.DateTimeField(default=datetime.datetime.now)
slug = models.SlugField(unique_for_date='pub_date')
```

你可以像对`Entry`模型那样添加标签：

```python
tags = TagField()
```

以及两个布尔字段：一个用于确定是否允许评论，另一个用于确定是否将链接发布到外部服务。在这两种情况下，你都将它们默认为`True`：

```python
enable_comments = models.BooleanField(default=True)
post_elsewhere = models.BooleanField('发布到 Delicious', default=True)
```

我使用 Delicious 作为我的链接聚合服务，所以我将其放入了字段的标签中；但稍后，如果你决定使用不同的服务，请随意更改。当你为此模型编写自定义的`save()`方法时，你将看到如何将链接发送到外部服务。

最后，让我们再添加几个字段来获取一些额外的元数据。记录你在哪里发现了一个有用的链接是很常见的，你可以使用描述字段来实现这一点（例如，你可以输入“通过 Slashdot 找到的链接”），但直接建模通常更方便。因此，你将添加两个字段：一个用于存储将你指向该链接的人或网站的名称，另一个用于存储你发现该链接的 URL。你将这两个字段都设为可选，以便在不适用时不必填写：

```python
via_name = models.CharField('来源', max_length=250, blank=True,
    help_text='你发现该链接的网站所有者姓名。可选。')
via_url = models.URLField('来源 URL', blank=True,
    help_text='你发现该链接的网站 URL。可选。')
```

你还可以添加一个按`pub_date`字段的默认排序：

```python
class Meta:
    ordering = ['-pub_date']
```

并添加一个`__unicode__()`方法，以便每个链接都能拥有有用的字符串表示形式。与条目类似，你将使用标题字段来实现这一点：

```python
def __unicode__(self):
    return self.title
```

最后，你将添加一个自定义的`save()`方法，该方法需要完成两件事：

• 如果描述字段有内容，`save()`应对其运行 Markdown 处理，并将结果存储在`description_html`字段中。

• 如果`post_elsewhere`字段为`True`，并且这是该链接首次被保存，那么`save()`方法还应将其发布到 Delicious。

第一部分很简单，你可以用处理条目可选摘要类似的方式来处理：

```python
def save(self):
    if self.description:
        self.description_html = markdown(self.description)
    super(Link, self).save()
```

第二部分则稍微棘手一些。你需要某种方式与 Delicious 提供的公共链接发布 API 进行通信。幸运的是，你可以使用一个名为`pydelicious`的开源 Python 模块来实现这一点；请从 http://code.google.com/p/pydelicious/ 下载它。

**注意：安装第三方 Python 模块**

Python 提供了一种打包和安装模块的机制，以便你可以轻松地分发和重用它们。你遇到的大多数第三方 Python 模块和 Django 应用程序都会采用这种方式，因此你可以下载一个包，解压它，然后在生成的目录中，输入`python setup.py install`来安装它。

`pydelicious`模块实际上实现了 Delicious API 中的许多实用方法，但你这里只需要用于发布链接的那个方法。它在`pydelicious`中实现为一个名为`add()`的函数，该函数接受五个参数：

• 要发布链接的账户的用户名

• 要发布链接的账户的密码

• 链接的 URL

• 链接的标题

• 链接的标签，以空格分隔的字符串形式提供

直接硬编码你自己的用户名和密码信息可能很诱人，但这会在后续引发问题：你无法与他人共享博客应用（因为他们会在代码中看到你的用户名和密码），并且你无法在多个发布到不同账户的博客中重用该应用。

解决这个问题的一个好方法是要求将用户名和密码放在 Django 设置文件中。这样，每个使用博客应用的站点都可以指定不同的用户名和密码。而且你无需担心安全问题，因为你本来就不会分发你的设置文件（它包含其他敏感信息，比如你的数据库凭据）。你将把这些设置命名为`DELICIOUS_USER`和`DELICIOUS_PASSWORD`，以明确其含义。

因此，在`models.py`顶部添加一行来导入你正在使用的 Django 设置：`from django.conf import settings`

**注意：访问设置**

你可以像访问任何其他 Python 模块一样访问你的 Django 设置文件——通过从其所在位置导入它（例如，使用`import cms.settings`）。然而，通常更好的做法是使用`from django.conf import settings`。这将启用 Django 的一个特性，即如果你没有填写某些设置，它会自动为许多设置提供默认值。

如果你觉得创建新设置很奇怪，别担心。为 Django 应用定义和使用额外的设置是完全正常且受到鼓励的做法（只要每个应用都记录其所需的任何额外设置）。此外，将所有 Django 项目的配置集中在一个地方——设置文件中——比将“Django”设置和“应用”设置分散在多个位置更容易理解和管理项目。

在编写完整的`save()`方法之前，我只需要再介绍一件事。Django 会将 URL、标题和标签表示为 Unicode 字符串。通常，Django 确保模型字段中存储的字符串是 Unicode 的做法是件好事：它消除了处理字符编码的许多麻烦。但在这种情况下，它也有点问题，因为 Unicode 字符串不能直接转换为二进制字节序列，因此不适合在基于 Web 的 API 调用中“通过网络”发送。

因此，你需要先将这些字段的值转换为基于字节的字符串，然后再传递给 Delicious API。Django 提供了一个辅助函数`django.utils.encoding.smart_str()`，它可以完成这项工作。在很多情况下，你可能也可以使用 Python 内置的`str()`函数并侥幸成功。然而，Django 的`smart_str()`可以处理一些`str()`无法处理的情况，并且它默认将结果编码为 UTF-8 而不是 ASCII（这是大多数 Python 安装的默认编码）。

所以现在你可以将适当的代码添加到`save()`方法中，这样就完成了：

```python
def save(self):
    if self.description:
        self.description_html = markdown(self.description)
    if not self.id and self.post_elsewhere:
        import pydelicious
        from django.utils.encoding import smart_str
        pydelicious.add(settings.DELICIOUS_USER, settings.DELICIOUS_PASSWORD,
            smart_str(self.url), smart_str(self.title),
            smart_str(self.tags))
    super(Link, self).save()
```

`if not self.id and self.post_elsewhere`这部分很重要，因为它处理了所有逻辑，以确定是否应将链接发布到外部。检查`self.id`是关键，因为它告诉你该链接是否是首次保存（每次保存时都重复发布链接是没有用的）。请记住，如果你没有为模型指定主键，Django 会自动在名为`id`的字段中添加一个。因此，如果该字段没有值，则说明它尚未保存到数据库中。

作为 Link 模型的收尾工作，你将添加一个 `get_absolute_url()` 方法。就像你对 Entry 模型所做的那样，你将使用 `permalink` 装饰器使其能够在项目的 URLConf 模块中执行反向查找：

```python
def get_absolute_url(self):
    return ('coltrane_link_detail', (), {
        'year': self.pub_date.strftime('%Y'),
        'month': self.pub_date.strftime('%b').lower(),
        'day': self.pub_date.strftime('%d'),
        'slug': self.slug
    })

get_absolute_url = models.permalink(get_absolute_url)
```

你尚未为链接定义任何 URL 模式，因此还没有名为 `coltrane_link_detail` 的模式。稍后你将添加它。

至此，你已经完整编写了 Link 模型，可以运行 `manage.py syncdb` 来安装其数据库表了。作为参考，以下是完整的模型定义，其中字段整齐排列，并混合了一些额外的 `help_text`，正如你在第 4 章中看到的 Entry 模型那样：

```python
class Link(models.Model):
    # 元数据。
    enable_comments = models.BooleanField(default=True)
    post_elsewhere = models.BooleanField('发布到 del.icio.us',
                                         default=True,
                                         help_text='如果选中，此链接将同时发布到你的博客和你的 del.icio.us 账户。')
    posted_by = models.ForeignKey(User)
    pub_date = models.DateTimeField(default=datetime.datetime.now)
    slug = models.SlugField(
        unique_for_date='pub_date',
        help_text='对于发布日期必须是唯一的。'
    )
    title = models.CharField(max_length=250)

    # 实际的链接位。
    description = models.TextField(blank=True)
    description_html = models.TextField(editable=False, blank=True)
    via_name = models.CharField('来源', max_length=250, blank=True,
                                help_text='你发现该链接的网站所属人的姓名。可选。')
    via_url = models.URLField('来源 URL', verify_exists=False, blank=True,
                              help_text='你发现该链接的网站 URL。可选。')
    tags = TagField()
    url = models.URLField('URL', unique=True)

    class Meta:
        ordering = ['-pub_date']

    def __unicode__(self):
        return self.title

    def save(self):
        if not self.id and self.post_elsewhere:
            import pydelicious
            pydelicious.add(settings.DELICIOUS_USER,
                            settings.DELICIOUS_PASSWORD,
                            smart_str(self.url),
                            smart_str(self.title),
                            smart_str(self.tags))
        if self.description:
            self.description_html = markdown(self.description)
        super(Link, self).save()

    def get_absolute_url(self):
        return ('coltrane_link_detail', (), {
            'year': self.pub_date.strftime('%Y'),
            'month': self.pub_date.strftime('%b').lower(),
            'day': self.pub_date.strftime('%d'),
            'slug': self.slug
        })

get_absolute_url = models.permalink(get_absolute_url)
```

另外，继续为 Link 模型启用管理界面。看看你是否能自己解决这个问题，像之前一样设置自动预填充的 `slug`。如果遇到困难，请查看本章的源代码（可从 Apress 网站的源代码/下载区域下载）。

## Link 模型的视图

你在上一章中看到，Django 内置的通用视图提供了一种处理常见视图类型的简便方法。通过将正确的参数传递给通用视图，当你只想显示模型对象列表或单个对象的详细信息时，通常可以节省相当多的时间和代码。

Link 模型的情况也是如此。你需要每个单独链接的详细视图，以及一个基于日期的归档，用于浏览数据库中的所有链接。

因此，打开 weblog 应用程序内的 `urls.py` 文件，并将这一行

```python
from coltrane.models import Entry
```

改为

```python
from coltrane.models import Entry, Link
```

然后，就像 Entry 模型一样，你需要定义一个包含通用视图参数的字典：

```python
link_info_dict = {
    'queryset': Link.objects.all(),
    'date_field': 'pub_date',
}
```

接下来，你可以向现有列表添加一组新的 URL 模式：

```python
(r'^links/$',
 'archive_index', link_info_dict,
 'coltrane_link_archive_index'),

(r'^links/(?P<year>\d{4})/$',
 'archive_year', link_info_dict,
 'coltrane_link_archive_year'),

(r'^links/(?P<year>\d{4})/(?P<month>\w{3})/$',
 'archive_month', link_info_dict,
 'coltrane_link_archive_month'),

(r'^links/(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/$',
 'archive_day', link_info_dict,
 'coltrane_link_archive_day'),

(r'^links/(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/(?P<slug>[-\w]+)/$',
 'object_detail', link_info_dict,
 'coltrane_link_detail'),
```

当你将它们用于 Entry 模型时，视图的模板名称是（按顺序）：

* `coltrane/entry_archive.html`
* `coltrane/entry_archive_year.html`
* `coltrane/entry_archive_month.html`
* `coltrane/entry_archive_day.html`
* `coltrane/entry_detail.html`

现在你也要为 Link 模型使用通用视图，因此你需要一组略有不同的模板：

* `coltrane/link_archive.html`
* `coltrane/link_archive_year.html`
* `coltrane/link_archive_month.html`
* `coltrane/link_archive_day.html`
* `coltrane/link_detail.html`

这些模板中可用的变量名称将与之前相同，因此你应该能够轻松地使用它们。例如，在详细视图中，Link 对象将在名为 `object` 的变量中可用。如果你愿意，现在就去设置模板，但在下一章中，你将更详细地了解 Django 的模板系统，以及它如何能大大减少编写模板时涉及的重复性工作。

## 为分类设置视图

至此，你已经设置了博客的大部分功能。模型已经编写完成，多亏了通用视图，你有了一个简单的方法来查看基于日期的条目和链接归档，以及它们各自详情页面上的单个 Entry 和 Link 对象。但是，你还需要处理两组视图：

* 按分类浏览条目的视图
* 按标签浏览条目和链接的视图

让我们从分类开始。你需要两个分类视图：一个用于显示所有使用中的分类列表，另一个用于显示特定分类中的条目列表。因此，打开 weblog 应用程序中的 `views.py` 文件，并在现有 import 语句之后添加以下内容：

```python
from coltrane.models import Category
```

编写显示分类列表的视图非常简单。你所要做的就是检索数据库中的列表并将其交给模板。为了与通用视图的处理方式保持一致，你将把分类列表传递给一个名为 `object_list` 的变量中的模板，并且你将使用模板名称 `coltrane/category_list.html`（原因很快就会明了）：

```python
def category_list(request):
    return render_to_response('coltrane/category_list.html',
                              { 'object_list': Category.objects.all() })
```

显示特定分类中的条目列表只是稍微复杂一点。因为每个分类都有一个适合在 URL 中使用的 `SlugField`，你将假设 URL 匹配一个名为 `slug` 的参数。你将使用它来查找分类（使用 `get_object_or_404()` 在 URL 中给出的 slug 没有匹配的分类时返回“404 Not Found”错误）。

一旦你有了 `Category` 对象，访问条目列表就很容易了。Django 知道 `Entry` 上的 `ManyToManyField` 建立的关系，它将确保每个 `Category` 都有一个名为 `entry_set` 的属性，该属性可用于访问已分配给它的条目。此属性的行为与 `Entry` 模型上的 `objects` 属性非常相似。它具有与 `Entry.objects` 相同的所有方法——例如 `all()` 和 `filter()`——只是它只返回分配给该特定 `Category` 的条目。

以下是视图，使用 `coltrane/category_detail.html` 作为模板名称，并再次使用名称 `object_list` 作为保存条目列表的变量：

```python
def category_detail(request, slug):
    category = get_object_or_404(Category, slug=slug)
    return render_to_response('coltrane/category_detail.html',
                              { 'object_list': category.entry_set.all(),
                                'category': category })
```

接下来，你可以在 weblog 应用程序的 `urls.py` 文件中再添加几个模式。

这里唯一棘手的是，你已经为那里的 URL 模式指定了一个前缀 `django.views.generic.date_based`，而这两个视图位于 `coltrane.views` 中。你可以移除前缀并手动将 `django.views.generic.date_based` 重新添加到所有这些视图中，但有一个更简单的方法来解决这个问题。请注意模式列表的开头是这样的：

```python
urlpatterns = patterns('django.views.generic.date_based',
```

这一行调用了一个名为 `patterns()` 的函数，该函数是从 `django.conf.urls.defaults` 导入的（如果你查看文件顶部，就会看到）。该函数解析传递给它的每个模式，然后以 Django 可以使用的标准化格式返回一个 URL 模式列表。该列表最终存储在一个名为 `urlpatterns` 的变量中。因为最终结果只是一个普通的 Python 列表，所以你可以继续使用它。在这种情况下，你将利用可以使用加号 (`+`) 运算符将 Python 列表相加这一事实。

你只需再次调用 `patterns()`，并将结果添加到已有的 `urlpatterns` 变量中。但是，这次你将使用不同的前缀：`coltrane.views`。因此，在 `urls.py` 的底部添加以下代码（你实际上使用的是 `+=` 而不是 `+`，因为它意味着代码稍短一些）：

```python
urlpatterns += patterns('coltrane.views',
    (r'^categories/$', 'category_list'),
    (r'^categories/(?P<slug>[-\w]+)/$', 'category_detail'),
)
```

现在你已经设置好了视图和 URL。你将在下一章处理它们的模板。现在，让我们专注于一些可以改进现有成果的方法。

### （再次）使用通用视图

这实际上比你需要的要做更多的工作。你已经看到了通用视图如何使设置基于日期的归档变得容易，而且它们在处理非基于日期的对象列表时也非常方便。模块 `django.views.generic.list_detail` 包含两个视图，它们产生非基于日期的结果：

*   `object_list` 简单地接受你已经见过的 `queryset` 参数并获取一个对象列表。
*   `object_detail`（值得一提，尽管你不会在此应用程序中使用它）接受 `queryset` 参数，以及对应于对象主键的 `object_id` 参数或 `slug_field` 和 `slug` 参数的组合，并返回单个对象的详细视图。

所以你实际上并不需要 `category_list` 视图。`object_list` 通用视图将执行相同的操作。回到 `urls.py` 文件，对导入 weblog 模型的 import 语句再做一次更改。将其从

```python
from coltrane.models import Entry, Link
```

改为

```python
from coltrane.models import Category, Entry, Link
```

然后回到你刚刚为分类添加的额外模式集，并将其更改为：

```python
urlpatterns += patterns('',
    (r'^categories/$',
     'django.views.generic.list_detail.object_list',
     { 'queryset': Category.objects.all() }),
    (r'^categories/(?P<slug>[-\w]+)/$',
     'coltrane.views.category_detail'),
)
```

默认情况下，`object_list` 通用视图使用模板名称 `coltrane/category_list.html`（这就是为什么从一开始就为原始的 `category_list` 视图选择这个名称是个好主意），并将分类列表传递给一个名为 `object_list` 的变量。这与你手动编写的视图具有相同的效果（你现在可以删除它）。

此时你可能想知道是否可以对分类中的条目列表使用通用视图。似乎没有办法告诉通用视图根据条目所属的分类来过滤它们，因为需要进行的精确过滤将根据你正在查看的分类而变化。

但是，*确实*有一种方法可以在这里使用通用视图。诀窍是要记住，在 Django 中，视图只是一个接受 `HttpRequest` 对象（以及可能的一组附加参数）并返回 `HttpResponse` 对象的 Python 函数。这意味着可以编写一个视图，该视图导入并调用另一个视图，并返回其响应。

如果这听起来令人困惑，以下是你如何编写一个使用 `object_list` 通用视图的 `category_detail` 视图变体：

```python
from django.views.generic.list_detail import object_list

def category_detail(request, slug):
    category = get_object_or_404(Category, slug=slug)
    return object_list(request, queryset=category.entry_set.all(),
                       extra_context={ 'category': category })
```

让我们分解一下这里发生的事情：

**1.** 你从 `django.views.generic.list_detail` 导入 `object_list` 通用视图（你将要使用的其他东西，如 `Category` 模型和 `get_object_or_404()` 快捷方式，已经在 `views.py` 文件中导入）。

**2.** 你定义你的视图函数 `category_detail`，以接受 HTTP 请求和一个 slug。

**3.** 你使用 `get_object_or_404()` 来获取与 `slug` 参数对应的 `Category`，或者返回“404 Not Found”错误。

**4.** 你直接调用 `object_list` 通用视图，传递 HTTP 请求，并将其 `queryset` 参数设置为该特定分类中的条目集，并直接返回响应。

**5.** 你传递一个额外的参数`extra_context`。Django 的大多数通用视图都接受这个参数，它允许你指定额外的变量和值，以便在模板中使用。在这种情况下，你添加了`Category`对象。

实际上，你是在另一个视图函数内部“包装”通用视图，该函数执行一些初步工作来过滤它最终将使用的`QuerySet`。

考虑到原始的`category_detail`视图非常简单，这可能看起来是一种奇怪的做法，并且对于这个特定情况，包装一个通用视图可能不值得。但是，这是一个极其强大的模式，值得牢记在心。很多时候，你需要类似通用视图的东西，但需要一点额外的过滤或处理。在更复杂的情况下，使用这种包装器通常可以显著减少你必须手动编写的代码量。

### 标签的视图

你仍然需要一组视图来处理按标签浏览条目和链接。然而，事实证明，你不需要编写它们。你正在使用的标签应用程序提供了一个名为`Tag`的模型来表示标签，你可以简单地使用`object_list`通用视图来显示它们的列表。

在`urls.py`文件的顶部添加一个 import 语句：

```python
from tagging.models import Tag
```

并在底部添加另一组 URL 模式：

```python
urlpatterns += patterns('',
    (r'^tags/$',
     'django.views.generic.list_detail.object_list',
     { 'queryset': Tag.objects.all() }),
)
```

标签应用程序还提供了一个视图——以与 Django 内置通用视图相同的风格编写——用于显示具有特定标签的特定模型的所有对象。这个视图是`tagging.views.tagged_object_list`，你需要给它三个参数：

• `queryset_or_model`：这将是你要查看其对象的模型类或`QuerySet`，你将直接在 URL 模式中传递它。

• `tag`：这可以是一个`Tag`对象或一个标签的名称，你将设置模式以便从 URL 中读取它。

• `template_name`：这是视图将使用的模板名称。如果未指定，它将默认为`tagging/tag_list.html`，因此你将使用一些描述性的名称来更容易地跟踪正在发生的事情。

所以你所要做的就是再添加两个模式：一个用于按标签浏览条目，一个用于按标签浏览链接。你从已经为标签列表设置的模式开始：

```python
urlpatterns += patterns('',
    (r'^tags/$',
     'django.views.generic.list_detail.object_list',
     { 'queryset': Tag.objects.all() }),
)
```

然后添加两个新模式：

```python
urlpatterns += patterns('',
    (r'^tags/$',
     'django.views.generic.list_detail.object_list',
     { 'queryset': Tag.objects.all() }),
    (r'^tags/entries/(?P<tag>[-\w]+)/$',
     'tagging.views.tagged_object_list',
     { 'queryset_or_model': Entry,
       'template_name': 'coltrane/entries_by_tag.html' }),
    (r'^tags/links/(?P<tag>[-\w]+)/$',
     'tagging.views.tagged_object_list',
     { 'queryset_or_model': Link,
       'template_name': 'coltrane/links_by_tag.html' }),
)
```

`tagged_object_list`视图实际上是`object_list`通用视图的一个包装器，类似于你之前看到的`category_detail`视图，但稍微复杂一些。（这是一个包装通用视图确实能显著减少代码量的情况。）因此，`tagged_object_list`视图将在一个名为`object_list`的变量中向模板提供对象列表，使其与你所有其他视图保持一致且方便。

### 清理 URLconf 模块

至此，weblog 应用程序中的`urls.py`文件开始变得难以管理。目前，它看起来如下：

```python
from django.conf.urls.defaults import *
from coltrane.models import Category, Entry, Link
from tagging.models import Tag

entry_info_dict = {
    'queryset': Entry.objects.all(),
    'date_field': 'pub_date',
}

link_info_dict = {
    'queryset': Link.objects.all(),
    'date_field': 'pub_date',
}

urlpatterns = patterns('django.views.generic.date_based',
    (r'^$', 'archive_index', entry_info_dict, 'coltrane_entry_archive_index'),
    (r'^(?P<year>\d{4})/$', 'archive_year',
     entry_info_dict,
     'coltrane_entry_archive_year'),
    (r'^(?P<year>\d{4})/(?P<month>\w{3})/$',
     'archive_month', entry_info_dict,
     'coltrane_entry_archive_month'),
    (r'^(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/$',
     'archive_day',
     entry_info_dict,
     'coltrane_entry_archive_day'),
    (r'^(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/(?P<slug>[-\w]+)/$', 'object_detail',
     entry_info_dict,
     'coltrane_entry_detail'),
    (r'^links/$',
     'archive_index',
     link_info_dict,
     'coltrane_link_archive_index'),
    (r'^links/(?P<year>\d{4})/$',
     'archive_year',
     link_info_dict,
     'coltrane_link_archive_year'),
    (r'^links/(?P<year>\d{4})/(?P<month>\w{3})/$',
     'archive_month', link_info_dict, 'coltrane_link_archive_month'),
    (r'^links/(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/$',
     'archive_day', link_info_dict, 'coltrane_link_archive_day'),
    (r'^links/(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/(?P<slug>[-\w]+)/$',
     'object_detail',
     link_info_dict,
     'coltrane_link_detail'),
)

urlpatterns += patterns('',
    (r'^categories/$',
     'django.views.generic.list_detail.object_list',
     { 'queryset': Category.objects.all() }),
    (r'^categories/(?P<slug>[-\w]+)/$',
     'coltrane.views.category_detail'),
)

urlpatterns += patterns('',
    (r'^tags/$', 'django.views.generic.list_detail.object_list',
     { 'queryset': Tag.objects.all() }),
    (r'^tags/entries/(?P<tag>[-\w]+)/$',
     'tagging.views.tagged_object_list',
     { 'queryset_or_model': Entry,
       'template_name': 'coltrane/entries_by_tag.html' }),
    (r'^tags/links/(?P<tag>[-\w]+)/$',
     'tagging.views.tagged_object_list',
     { 'queryset_or_model': Link,
       'template_name': 'coltrane/links_by_tag.html' }),
)
```


'tagging.views.tagged_object_list',

{ 'queryset_or_model': Link,

'template_name': 'coltrane/links_by_tag.html' }),

)

总而言之，你有四个模型，两个用于通用视图的关键字参数字典，以及三组 URL 模式，它们被加在一起构成最终的集合。这使得准确跟踪正在发生的事情有点棘手，所以让我们稍微重新组织一下。

在 weblog 应用程序的目录内，创建一个名为 `urls` 的目录，并在其中创建五个文件：

• `_*init*_.py`（表示这将是一个 Python 模块）

• `categories.py`

• `entries.py`

• `links.py`

• `tags.py`

你要做的是将当前的混乱局面分解为四个逻辑上的 URL 模式组，每个组都在自己的文件中。然后，你将能够使用 `include()` 指令将这些 URL 模式中的任何一个或全部添加到任何碰巧使用 weblog 应用程序的站点。让我们看看这在每个文件中是如何分解的。

`categories.py` 应包含以下内容：

```python
from django.conf.urls.defaults import *

from coltrane.models import Category

urlpatterns = patterns('',

(r'^$', 'django.views.generic.list_detail.object_list',

{ 'queryset': Category.objects.all() }),

(r'^(?P<slug>[-\w]+)/$', 'coltrane.views.category_detail'),

)
```

请注意，第三行以 `urlpatterns = patterns('',` 开头，而不是 `urlpatterns += patterns(''`。每个文件只有一组模式，因此你不需要像它们都在一个文件中时那样将模式相加。此外，URL 不再包含“categories/”字符串。因为 `categories.py` 文件现在旨在通过其他地方的 `include()` 指令访问，所以通过不要求 URL 包含“categories/”字符串，你可以获得更大的灵活性。

以下是新的 `entries.py` 文件应包含的内容：

```python
from django.conf.urls.defaults import *

from coltrane.models import Entry

entry_info_dict = {

'queryset': Entry.objects.all(),

'date_field': 'pub_date',

}

urlpatterns = patterns('django.views.generic.date_based',

(r'^$', 'archive_index', entry_info_dict, 'coltrane_entry_archive_index'),

(r'^(?P<year>\d{4})/$',

'archive_year', entry_info_dict,

'coltrane_entry_archive_year'),

(r'^(?P<year>\d{4})/(?P<month>\w{3})/$',

'archive_month',

entry_info_dict,

'coltrane_entry_archive_month'),

(r'^(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/$',

'archive_day',

entry_info_dict,

'coltrane_entry_archive_day'),

(r'^(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/(?P<slug>[-\w]+)/$', 'object_detail',

entry_info_dict,

'coltrane_entry_detail'),

)
```

并将以下内容放入 `links.py`：

```python
from django.conf.urls.defaults import *

from coltrane.models import Link

link_info_dict = {

'queryset': Link.objects.all(),

'date_field': 'pub_date',

}

urlpatterns = patterns('django.views.generic.date_based',

(r'^$', 'archive_index', link_info_dict, 'coltrane_link_archive_index'),

(r'^(?P<year>\d{4})/$',

'archive_year',

link_info_dict,

'coltrane_link_archive_year'),

(r'^(?P<year>\d{4})/(?P<month>\w{3})/$',

'archive_month', link_info_dict,

'coltrane_link_archive_month'),

(r'^(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/$', 'archive_day', link_info_dict,

'coltrane_link_archive_day'),

(r'^(?P<year>\d{4})/(?P<month>\w{3})/(?P<day>\d{2})/(?P<slug>[-\w]+)/$', 'object_detail',

link_info_dict,

'coltrane_link_detail'),

)
```

就像你对分类 URL 所做的那样，你已从这些模式中删除了“links/”部分。

并将此内容插入到 `tags.py` 中：

```python
from django.conf.urls.defaults import *

from coltrane.models import Entry, Link

from tagging.models import Tag

urlpatterns = patterns('',

(r'^$',

'django.views.generic.list_detail.object_list',

{ 'queryset': Tag.objects.all() }),

(r'^entries/(?P<tag>[-\w]+)/$',

'tagging.views.tagged_object_list',

{ 'queryset_or_model': Entry,

'template_name': 'coltrane/entries_by_tag.html' }),

(r'^links/(?P<tag>[-\w]+)/$',

'tagging.views.tagged_object_list',

{ 'queryset_or_model': Link,

'template_name': 'coltrane/links_by_tag.html' }),

)
```

同样，与分类和链接一样，“tags/”部分已经消失。

设置好这些文件后，你应该从 weblog 应用程序的文件夹中删除原始的 `urls.py`。

现在你可以回到项目的根 URLConf 模块，它有一个像这样的模式：

```python
(r'^weblog/', include('coltrane.urls')),
```

然后在你想要的地方引入各个部分：

```python
(r'^weblog/categories/', include('coltrane.urls.categories')),

(r'^weblog/links/', include('coltrane.urls.links')),

(r'^weblog/tags/', include('coltrane.urls.tags')),

(r'^weblog/', include('coltrane.urls.entries')),
```

尽管现在 weblog 应用程序中有几个 URLConf 文件，并且你需要多个 `include()` 指令来使用它们，但你获得了两个主要优势：

• weblog URL 现在更易于管理，因为它们被分解成只包含逻辑上属于一起的 URL 集的小单元。

• 因为它们不再混杂在一个文件中，所以很容易使用 `include()` 将特定的模式组放在站点 URL 层次结构的任何位置。这意味着如果你不想要，你不再受限于特定的前缀，例如“links/”或“tags/”。

作为一般规则，任何其 URL 模式逻辑上属于此类相关组的应用程序都应该出于这些原因将它们分解为多个单独的文件。其好处远远超过必须处理多个文件的缺点。

**处理实时条目**


在你进入博客的最后部分——模板和评论，我将在下一章介绍——之前，让我们再添加一个缺失的功能。

你会记得，当你设置 `Entry` 模型时，你给了它一个名为 `status` 的字段，它允许条目被标记为 `Live`、`Draft` 或 `Hidden`。目前，你的视图都没有考虑到这一点。如果你添加一个状态不是 `Live` 的条目，你会注意到它仍然显示在所有归档和详细视图中。

你已经看到可以使用 `filter()` 方法只获取符合特定条件的对象。起初，这似乎是一种简单的处理方法。在任何你使用以下代码的地方：

`Entry.objects.all()`

你可以将其替换为：

`Entry.objects.filter(status=Entry.LIVE_STATUS)`

请记住，你为不同的状态值定义了命名常量，以使这类查询更容易。但这将涉及大量的输入。你需要记住在任何查询条目的地方输入那个额外的查询参数。如果能有另一种查询条目的方法，只返回 `status` 字段设置为 `Live` 的对象，比如 `Entry.live.all()` 而不是 `Entry.objects.all()`，那就更好了。这实际上很容易做到，但它需要引入 Django 模型系统的另一个主要特性：*管理器*。

**94**

第 5 章 ■﻿ 扩展博客

到目前为止，我一直忽略了 Django 实际上是如何进行数据库查询的。我只是在讨论诸如 `Entry.objects.all()` 或 `FlatPage.objects.filter()` 之类的东西，而没有真正谈论那个名为 `objects` 的特殊属性或它来自哪里。

`objects` 属性是一个特殊类（`django.db.models.Manager`）的实例，它旨在“附加”到特定的模型类，并且知道如何执行各种数据库查询。除了你已经见过的方法——`all()` 和 `filter()`——它还有许多其他方法，可以返回单个特定对象、返回对象列表、返回与模型存储的数据相对应的其他数据结构、更改用于返回结果的排序，以及处理各种其他有用的任务。数据库 API 及其所有方法和选项的完整文档可在线获取，网址为 [`docs.djangoproject.com/`](http://docs.djangoproject.com/) en/dev/topics/db/models/。

如果你没有为模型指定管理器，Django 会添加一个并将其命名为 `objects`（这对于任何继承自 `django.db.models.Model` 的类都会自动发生）。但是，你可以自由地附加任何你喜欢的名称的管理器，如果你这样做，Django 就不会再自动创建默认的 `objects` 管理器。例如，你可以像这样定义一个模型：

```python
class MyModel(models.Model):
    name = models.CharField(max_length=50)
    object_fetcher = models.Manager()
```

然后，例如，你将使用 `MyModel.object_fetcher.all()` 而不是 `MyModel.objects.all()`。所有标准的查询方法都会在那里，只是在一个你指定的名称的属性中。

然而，关于管理器最重要的事情是，你可以通过编写 `django.db.models.Manager` 的子类并覆盖你想要自定义的方法，轻松地定义自己的管理器类并赋予它们自定义的行为。在这种情况下，你想要编写一个管理器，当附加到 `Entry` 模型时，它将只返回状态为 `Live` 的条目。你可以通过编写 `Manager` 的子类并覆盖一个方法 `get_query_set()` 来实现这一点，该方法返回 `all()`、`filter()` 以及所有其他查询方法将使用的初始 `QuerySet` 对象。这样做出奇地简单：

```python
class LiveEntryManager(models.Manager):
    def get_query_set(self):
        return super(LiveEntryManager, self).get_query_set().filter(
            status=self.model.LIVE_STATUS)
```

这里唯一棘手的一点是你使用 `self.model.LIVE_STATUS` 作为过滤值。每个已附加到模型的管理器都可以通过属性 `self.model` 访问该模型类。

将上述代码放在 `weblog` 应用程序的 `models.py` 文件中，位于 `Entry` 模型定义*之上*的某个位置。然后在 `Entry` 模型内部添加以下行：

```python
live = LiveEntryManager()
objects = models.Manager()
```

第 5 章 ■﻿ 扩展博客

**95**

这给了 `Entry` 模型*两个*管理器。一个名为 `objects`，只是每个模型通常获得的标准管理器。另一个是 `LiveEntryManager` 的一个实例，这意味着你现在可以编写

`Entry.live.all()`

它将精确地执行你希望它执行的操作。请注意，你必须手动定义 `objects`。当一个模型有自定义管理器时，Django 不会自动为你设置 `objects` 管理器。

现在，你可以简单地对 `weblog` 代码执行搜索和替换，将所有使用 `Entry.objects` 的地方更改为 `Entry.live`。这将处理任何你查询条目的情况（目前只有一个，但如果你继续下去，很容易会更多）。

不过，还有两个地方你需要担心只过滤实时条目——当你为特定分类或标签检索条目时。对于分类，你可以通过在 `Category` 模型上添加一个方法来解决这个问题：

```python
def live_entry_set(self):
    from coltrane.models import Entry
    return self.entry_set.filter(status=Entry.LIVE_STATUS)
```

现在，在任何你使用 `Category` 的 `entry_set` 属性的地方，你可以简单地将其替换为对 `live_entry_set()` 的调用。例如，`category_detail` 视图现在看起来像这样：

```python
def category_detail(request, slug):
    category = get_object_or_404(Category, slug=slug)
    return render_to_response('coltrane/category_detail.html',
        { 'object_list': category.live_entry_set() })
```

对于标签来说有点棘手，但你仍然可以使其工作。请记住，`tagged_object_list` 视图接收一个名为 `queryset_or_model` 的参数。这意味着你可以向视图传递一个模型类（如 `Link`）或一个 `QuerySet`。因此，在你使用 `tagged_object_list` 视图并将 `Entry` 模型作为参数的地方，将其更改为使用 `Entry.live.all()` 代替。

**展望未来**

`weblog` 应用程序现在几乎完成了。你只剩下几个功能要添加，对于这些功能，你将使用 Django 捆绑的应用程序加上一些自定义。我将在第 7 章中介绍这些内容，但在下一章中，你将更详细地了解 Django 的模板系统，为博客编写模板，甚至编写几个自定义模板标签。

如果你想在继续学习第 6 章之前暂停一下并试用 `weblog` 应用程序，请随意。即使没有评论系统和你在下一章中将介绍的模板技术，这个 `weblog` 应用程序也已经是一个相当可靠的软件，它提供了流行的现成博客系统（如 WordPress）功能的很大一部分子集（但代码量要少得多）。

第 6 章

博客的模板

**你**的 `weblog` 应用程序几乎完成了。在过去的几章中，你已经实现了条目、链接以及几乎所有你想要的相关功能。只剩下两个功能需要实现——评论系统和聚合订阅源——而 Django 将在这些方面为你提供相当大的帮助，正如你将在下一章中看到的那样。

但到目前为止，你几乎完全专注于网站的“后端”——为数据建模、从数据库检索数据、布局 URL 结构等的 Python 代码——而牺牲了“前端”，即你将向网站访问者显示的实际 HTML。

你已经看到 Django 的通用视图如何将你的数据库对象暴露给模板使用（例如，通过基于日期的归档中的 `object_list` 变量）。然而，从那里到一个有吸引力且可用的博客还有很长的路要走。让我们更深入地了解 Django 的模板系统，以及如何使用它使前端和后端一样容易。

**处理重复元素：继承的力量**

你正在使用 Django 的通用视图来显示条目和链接。无论你是在查看 `Entry` 还是 `Link` 的详细视图，所涉及的实际 Python 代码都是基于日期的 `object_detail` 通用视图，它向模板提供一个名为 `object` 的变量，并代表它检索到的数据库对象。最大的区别在于，通用视图将为 `Entry` 使用名为 `coltrane/entry_detail.html` 的模板，为 `Link` 使用名为 `coltrane/link_detail.html` 的模板。

因为上下文非常相似，所以模板最终看起来会非常相似；例如，一个简单的 `entry_detail` 模板可能如下所示：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="en" xml:lang="en">
<head>
<title>Weblog: {{ object.title }}</title>
</head>
<body>
<h1>{{ object.title }}</h1>
{{ object.body_html|safe }}
</body>
</html>
```

而一个简单的 `link_detail` 可能看起来像这样：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="en" xml:lang="en">
<head>
<title>Weblog: {{ object.title }}</title>
</head>
<body>
<h1>{{ object.title }}</h1>
{{ object.description_html|safe }}
<p><a href="{{ object.url }}">Visit site</a></p>
</body>
</html>
```

当然，对于一个完成的站点，你可能想要做更多的事情，但很明显存在大量的重复。有各种各样的 HTML 样板，在两个模板中都是相同的，甚至像 `<title>` 元素和 `<h1>` 标题这样的东西也有相同的内容。

一遍又一遍地输入所有这些将是非常乏味的，尤其是当 HTML 变得更加复杂时。如果你对网站的 HTML 结构进行了更改，你将不得不在每个模板中进行更改。到目前为止，Django 在帮助你避免 Python 方面的这种乏味和重复性工作方面做得很好，所以自然，如果它也能在 HTML 方面做到这一点，那就太好了。

它可以。Django 的模板系统支持一个称为*模板继承*的概念，其工作方式类似于普通 Python 代码中子类化的方式。本质上，Django 模板系统允许你编写一个模板，其中包含页面各部分的占位符（称为*块*）。这些块会从一个模板到另一个模板发生变化。然后你将编写模板来“扩展”该模板并填充占位符。

为了看到模板继承的实际应用，让我们通过一个简单的例子来操作。在项目的根模板目录中创建一个文件，并将其命名为 `base.html`。使用这个名称不是必需的，但这是一个常见的做法，将有助于其他人理解该文件的用途。在该文件中，放置以下代码：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="en" xml:lang="en">
<head>
<title>Weblog: {{ object.title }}</title>
</head>
<body>
<h1>{{ object.title }}</h1>
{% block content %}
{% endblock %}
</body>
</html>
```

现在，编辑 `coltrane/entry_detail.html` 模板，使其*只*包含以下内容：

```html
{% extends "base.html" %}
{% block content %}
{{ object.body_html|safe }}
{% endblock %}
```

接下来，编辑 `coltrane/link_detail.html`，使其只包含以下内容：

```html
{% extends "base.html" %}
{% block content %}
{{ object.description_html|safe }}
<p><a href="{{ object.url }}">Visit site</a></p>
{% endblock %}
```

最后，启动开发服务器并访问博客中的链接或条目，然后查看页面的 HTML 源代码。你将看到 `base.html` 中的所有 HTML 样板；请注意，包含空内容块的区域将根据你查看的是条目还是链接，由相应的结果填充。

这只是一个简单的例子。随着你的模板变得越来越复杂，像这样分解重复部分的能力将成为救命稻草。它将减少组装模板所需的时间，以及以后更改它们所需的时间（因为对单个“基础”模板的更改将自动显示在任何扩展它的模板中）。

### 模板继承的工作原理

模板继承围绕在前面的例子中看到的两个新标签展开：`{% block %}` 和 `{% extends %}`。本质上，`{% block %}` 标签允许你划分出模板的一个部分并为其命名，甚至可能提供一些默认内容。`{% extends %}` 标签允许你指定另一个模板的名称——该模板应包含一个或多个块——然后只需为你想要使用的任何块填充内容。其余内容，包括你未覆盖的任何块的默认内容，将自动从你正在扩展的模板中填充。此外，在一个块内，你将可以访问如果你没有提供自己的内容*本来会*放在那里的内容。此内容存储在一个名为 `block.super` 的特殊变量中。因此，如果你有一个包含以下内容的基础模板：

```html
{% block title %}My weblog:{% endblock %}
```

你可以编写一个扩展它的模板，并填充你自己的内容：

```html
{% block title %}My page{% endblock %}
```

使用 `block.super`，你可以访问父块中的默认内容，以获得最终值 `My weblog: My page`：

```html
{% block title %}{{ block.super }} My page{% endblock %}
```

### 模板继承的限制

当你开始使用模板中的继承时，你需要记住一些注意事项：

• 如果你使用 `{% extends %}` 标签，它必须是模板中的第一个内容。Django 需要预先知道你将扩展另一个模板。

• 每个命名的块，如果使用，在给定的模板中只能出现一次。就像 HTML 允许你在单个页面中只有一个具有给定 ID 的元素一样，Django 的模板系统允许你在单个模板中只有一个具有给定名称的块。

• 一个模板只能直接扩展另一个模板——在同一个模板中多次使用 `{% extends %}` 是无效的。但是，被扩展的模板又可以扩展另一个模板，从而形成一条通过多个模板向下继承的链。

这种“链接”继承模板的能力是模板开发中一种常见模式的关键。通常，一个站点会有多个部分或区域，它们之间差异不大，因此模板最终形成三层结构：

1. 一个包含所有页面通用 HTML 的单一基础模板。
2. 特定于部分的基础模板，填充适当的导航和/或主题。这些扩展了基础模板。
3. 将由视图加载和渲染的“实际”模板。这些扩展了适当的特定于部分的模板。

事实上，这种模式非常常见且有用，你将为你博客的模板使用它。让我们开始吧。

### 为博客定义基础模板

为站点构建有用的基础模板主要包括确定站点的整体外观和感觉，编写适当的 HTML 来支持它，然后确定哪些区域需要因页面而异，并将它们转换为块。

对于这个博客，让我们采用一种常见的视觉布局——页面顶部有一个标题区域，用于放置站点徽标，下面有两列。一列将包含页面的主要内容，另一列将有一个包含导航、元数据和其他有用信息的侧边栏。

用 HTML 术语来说，这相当于三个 `div` 元素：一个用于标题区域，一个用于内容区域，一个用于侧边栏。结构如下：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="en" xml:lang="en">
<head>
```

# 第 6 章 ■ 博客的模板

**101**

```html
<div id="header"></div>

<div id="content"></div>

<div id="sidebar"></div>
```

请注意，我已经在这些 `div` 标签上填写了一些 HTML `id` 属性，以便以后使用层叠样式表（CSS）轻松设置布局。

现在，一个突出的问题是 `title` 元素是空的。这绝对是会变化的东西，取决于你处于站点的哪个部分以及你在看什么，所以让我们在那里放一个块：

```html
<title>My weblog {% block title %}{% endblock %}</title>
```

当你扩展此模板时，你将在此处添加更多内容。最终效果将是得到一个像 `My weblog | Entries | February 2008` 这样的标题，你稍后会看到。

现在让我们填充标题。它可能不会变化太多，所以你不需要在这里放一个块：

```html
<div id="header">

<h1 id="branding">My weblog</h1>

</div>
```

同样，我添加了一个 `id` 属性，以便以后可以轻松地使用 CSS 来设置标题样式。例如，你可以使用图像替换技术将 `h1` 的文本替换为徽标。

因为主要内容会变化很大，你将把它做成一个块：

```html
<div id="content">

{% block content %}

{% endblock %}

</div>
```

剩下的就是侧边栏了。你首先需要的是一个指向不同博客功能的链接列表，以便访问者可以轻松地在站点中导航。你可以很容易地做到这一点（再次，使用 `id` 属性可以很容易地稍后回来设置侧边栏的样式）：

```html
<div id="sidebar">

<h2>Navigation</h2>

<ul id="main-nav">

<li id="main-nav-entries">

<a href="*weblog*">Entries</a></li>

<li id="main-nav-links">

<a href="*weblog*links/">Links</a></li>

<li id="main-nav-categories">

<a href="*weblog*categories/">Categories</a></li> <li id="main-nav-tags"><a href="*weblog*tags/">Tags</a></li> </ul>

</div>
```

**102**

第 6 章 ■ 博客的模板

但有一件事很突出：你这里有硬编码的 URL。它们与你之前在 `URLConf` 模块中设置的内容相匹配。但是，在你费了那么大力气在 Python 端模块化和解耦 URL 之后，仅仅回过头来将它们硬编码到你的模板中，那就太可惜了。

更好的解决方案是使用 `{% url %}` 模板标签，它——就像你在模型的 `get_absolute_url()` 方法上使用的 `permalink` 装饰器一样——可以在你的 `URLConf` 中执行反向查找以确定适当的 URL。这个标签提供了相当多的选项，但你现在关心的那个非常简单：你可以向它提供一个 URL 模式的名称，它将输出正确的 URL。

使用 `{% url %}` 标签，你可以像这样重写你的导航列表：

```html
<ul id="main-nav">

<li id="main-nav-entries">

<a href="{% url coltrane_entry_archive_index %}">Entries</a> </li>

<li id="main-nav-links">

<a href="{% url coltrane_link_archive_index %}">Links</a>

</li>

<li id="main-nav-categories">

<a href="{% url coltrane_category_list %}">Categories</a>

</li>

<li id="main-nav-tags">

<a href="{% url coltrane_tag_list %}">Tags</a>

</li>

</ul>
```

现在，如果你决定以后重新安排一些 URL，你就不必更改你的模板了。

在处理导航的同时，让我们在 `body` 标签内添加一个块：

```html
<body class="{% block bodyclass %}{% endblock %}">
```

在基于 CSS 的网页设计中，一种常见的技术是使用 `body` 标签上的 `class` 属性来触发页面样式的更改。例如，你将在侧边栏中有一个导航选项列表，代表博客的不同部分——条目、链接等等——并且能够突出显示访问者当前正在查看的部分会很好。通过更改站点不同部分中 `body` 标签的类，你可以轻松地使用 CSS 来突出显示导航列表中的正确项目。

对于侧边栏的其余内容，你可能想要对访问者正在查看的内容进行一些简短的解释，例如“我的博客中发表于 2008 年 2 月 7 日的一篇文章”或“分类‘Django’中的条目列表”。你也可以为此添加一个块：

```html
<h2>What is this?</h2>

{% block whatis %}

{% endblock %}
```

你暂时完成了基础模板。（稍后你会添加一些东西。）以下是它的样子：

第 6 章 ■ 博客的模板

**103**

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"

["http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">](http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd)

[<html lang="en" xml:lang="en">](http://www.w3.org/1999/xhtml)

<head>

<title>My weblog {% block title %}{% endblock %}</title>

</head>

<body class="{% block bodyclass %}{% endblock %}">

<div id="header">

<h1 id="branding">My weblog</h1>

</div>

<div id="content">

{% block content %}

{% endblock %}

</div>

<div id="sidebar">

<h2>Navigation</h2>

<ul id="main-nav">

<li id="main-nav-entries">

<a href="{% url coltrane_entry_archive_index %}">Entries</a> </li>

<li id="main-nav-links">

<a href="{% url coltrane_link_archive_index %}">Links</a>

</li>

<li id="main-nav-categories">

<a href="{% url coltrane_category_list %}">Categories</a>

</li>

<li id="main-nav-tags">

<a href="{% url coltrane_tag_list %}">Tags</a>

</li>

</ul>

<h2>What is this?</h2>

{% block whatis %}

{% endblock %}

</div>

</body>

</html>
```

## 设置部分模板

现在让我们设置一些模板，用于处理博客的不同主要区域。你需要为条目、链接、标签和分类各准备一个。你将条目的模板称为 `base_entries.html`，你真正需要做的就是扩展基础模板并填充几个块：

**104**

第 6 章 ■ 博客的模板

```html
{% extends "base.html" %}

{% block title %}| Entries{% endblock %}

{% block bodyclass %}entries{% endblock %}
```

如果你单独使用这个模板，你将得到来自 `base.html` 的输出，但有两个变化：

• `title` 标签的内容将是 `My weblog | Entries`。

• `body` 标签的 `class` 属性将具有值 `entries`，这意味着很容易在导航侧边栏中突出显示“Entries”项。

其余的部分模板很容易填充。例如，你可以像这样编写一个 `base_links.html`：

```html
{% extends "base.html" %}

{% block title %}| Links{% endblock %}

{% block bodyclass %}links{% endblock %}
```

你还需要一个 `base_tags.html` 模板和一个 `base_categories.html` 模板；你可以使用我刚才描述的模式来填充它们。这些模板稍微有些重复，并且可能永远都会如此，但是使用模板继承意味着你已经将重复的部分减少到了最低限度——你只指定了变化的部分，而不是保持不变的部分。

## 显示条目归档

为了显示条目，你需要五个模板：

• 显示最新条目的主（首页）页面

• 年度归档

• 月度归档

• 每日归档

• 单个条目

这些与你正在使用的通用视图直接对应。

## 条目索引

让我们从条目的主索引开始。你会记得通用视图将查找模板 `coltrane/entry_archive.html`，并提供一个名为 `latest` 的变量，其中包含最新条目的列表。因此，你可以如下填充模板 `coltrane/entry_archive.html`（记住扩展 `base_entries.html` 而不是 `base.html`）：

```
{% extends "base_entries.html" %}

{% block title %}{{ block.super }} | Latest entries{% endblock %}

{% block content %}

{% for entry in latest %}

<h2>{{ entry.title }}</h2>

<p>Published on {{ entry.pub_date|date:"F j, Y" }}</p>

{% if entry.excerpt_html %}

{{ entry.excerpt_html|safe }}

{% else %}

{{ entry.body_html|truncatewords_html:"50"|safe }}

{% endif %}

<p><a href="{{ entry.get_absolute_url }}">Read full entry. . .</a></p> {% endfor %}

{% endblock %}

{% block whatis %}

<p>This is a list of the latest {{ latest.count }} entries published in

my blog.</p>

{% endblock %}
```

这里的大部分内容应该相当熟悉。你使用 `{% for %}` 标签来遍历条目并显示每一个。在侧边栏中，你只有一个简短的段落描述此页面上显示的内容。代码依赖于 Django QuerySet 的 `count()` 方法来找出传递给模板的 `latest` 变量中有多少条目。

不过，这里有一些值得注意的新东西：

• 使用 `date` 过滤器格式化每个条目的 `pub_date`：此过滤器接受一个格式化字符串，类似于你已经见过的 `strftime()` 方法，并相应地输出日期。在这种情况下，日期将以 `February 6, 2008` 的形式打印出来。

• 使用 `truncatewords_html` 过滤器：此过滤器接受一个数字作为参数，并输出它所应用的变量的那么多单词，在末尾添加省略号（. . .）。这对于在条目没有填写其 `excerpt` 字段时生成简短的摘录很有用。

## 年度归档

生成年度归档的通用视图将提供两个变量：

• `year`：正在显示的年份。

• `date_list`：一个 Python `datetime` 对象列表，表示该年中有条目的月份。

这个通用视图将查找模板 `coltrane/entry_archive_year.html`，你可以如下填充它：

```
{% extends "base_entries.html" %}

{% block title %}{{ block.super }} | {{ year }}{% endblock %}

{% block content %}

<ul>

{% for month in date_list %}

<li>

<a href="*weblog*entries/{{ year }}/{{ month|date:"b" }}/">{{ month|date:"F" }}</a>

</li>

{% endfor %}

</ul>

{% endblock %}

{% block whatis %}

<p>This is a list of months in {{ year }} in which I published entries in

my blog.</p>

{% endblock %}
```

在这里，你遍历 `date_list`，并为每个月显示一个指向该月归档的链接。

但这里有一个问题：你可以通过使用 Django 内置的 `date` 过滤器来构建 URL，但你又硬编码了一个 URL。之前，你通过使用带有 URL 模式名称的 `{% url %}` 标签解决了这个问题。你可以再次这样做，但这次你需要提供一些额外的数据：生成月度归档的正确 URL 所需的年份和月份。

你所要做的就是向 `{% url %}` 标签传递第二个参数，其中包含它需要的值的逗号分隔列表，你甚至可以使用过滤器来确保 URL 格式正确：

```
<li><a href="{% url coltrane_entry_archive_month year,month|date:"b" %}"> {{ month|date:"F" }}

</a></li>
```

使用当前的 URL 设置，这个 HTML 将正确地输出像 `*weblog*2008/jan/`、`*weblog*2008/feb/` 等 URL。

## 月度归档和每日归档

生成月度归档和每日归档的通用视图非常相似。两者都将在一个名为 `object_list` 的变量中提供一个条目列表，唯一的区别在于一个将有一个名为 `month` 的变量（代表月度归档的月份），另一个将有一个名为 `day` 的变量（代表每日归档的日期）。

以下是月度归档模板，它将是 `coltrane/entry_archive_month.html`：

```
{% extends "base_entries.html" %}

{% block title %}

{{ block.super }} | Entries in {{ month|date:"F, Y" }}

{% endblock %}

{% block content %}

{% for entry in object_list %}

<h2>{{ entry.title }}</h2>

<p>Published on {{ entry.pub_date|date:"F j, Y" }}</p>

{% if entry.excerpt_html %}

{{ entry.excerpt_html|safe }}

{% else %}

{{ entry.body_html|truncatewords_html:"50"|safe }}

{% endif %}

<p><a href="{{ entry.get_absolute_url }}">Read full entry. . .</a></p> {% endfor %}

{% endblock %}

{% block whatis %}

<p>This is a list of entries published in my blog in

{{ month|date:"F, Y" }}.</p>

{% endblock %}
```

除了对变量名进行了一些更改以及使用 `date` 过滤器格式化月份（它将打印为 `February, 2008` 形式）之外，这与你已经看到的没有太大区别。每日归档模板（`coltrane/entry_archive_day.html`）除了使用变量 `day` 和适当的格式化之外，几乎完全相同，所以继续填写它。（你可以在 Django 模板文档中找到可用日期格式化选项的完整列表，[在线地址为 www.djangoproject.com/documentation/templates/](http://www.djangoproject.com/documentation/templates/)。）

## 条目详情

显示单个条目的通用视图使用模板 `coltrane/entry_detail.html` 并提供一个变量 `object`，它将是该条目。这个模板的第一部分很容易：

```
{% extends "base_entries.html" %}

{% block title %}{{ block.super }} | {{ object.title }}{% endblock %}

{% block content %}

<h2>{{ object.title }}</h2>

{{ object.body_html|safe }}

{% endblock %}
```

侧边栏有点棘手。你可以从显示条目的 `pub_date` 开始：

{% block whatis %}

<p>This is an entry posted to my blog on

{{ object.pub_date|date:"F j, Y" }}.</p>

现在，通过显示诸如“此条目属于‘Django’和‘Python’分类”之类的文本来显示分类会很好。但这里需要考虑几件事：

**108**

第 6 章 ■﻿ 博客的模板

• 对于一个只有一个分类的条目，你想说“属于分类”。但对于有多个分类的条目，你需要说“属于分类”。对于没有分类的条目，你需要说“此条目不属于任何分类”。

• 对于有超过两个分类的条目，你需要在分类名称之间加上逗号，并在最后一个分类之前加上“and”。但对于有两个分类的条目，你不需要逗号，而对于只有一个分类的条目，你不需要逗号或“and”。

如果一个条目没有任何分类，`{{ object.categories.count }}` 将为 0，这在 `{% if %}` 标签内是 False，所以你可以从测试开始：

```
{% if object.categories.count %}

. . .你稍后会填写这个. . .

{% else %}

<p>This entry isn't part of any categories.</p>

{% endif %}
```

现在你需要处理“category”和“categories”之间的区别。因为这是一个常见问题，Django 包含一个名为 `pluralize` 的过滤器，可以处理它。默认情况下，`pluralize` 过滤器如果应用于计算结果为数字 1 的变量，则不输出任何内容，否则输出“s”。它还接受一个参数，允许你指定要输出的其他文本。在这种情况下，你想要单数情况下的“y”和复数情况下的“ies”，所以你可以这样写：

```
{% if object.categories.count %}

<p>This entry is part of the

categor{{ object.categories.count|pluralize:"y,ies" }}
```

当只有一个分类时，你将得到“category”，否则得到“categories”。

最后，你需要遍历分类。一种选择是使用逗号连接分类列表。在 Python 代码中，你会这样写：

```
', '.join(object.categories.all())
```

Django 的模板系统提供了一个 `join` 过滤器，其工作方式相同：

```
{{ object.categories.all|join:", " }}
```

但是你想要在列表中的最后一个分类之前插入“and”这个词，而 `join` 无法做到这一点。解决方案是使用 `{% for %}` 标签，并利用它提供的一些有用的变量。在 `{% for %}` 循环内部，以下变量将自动可用：

• `forloop.counter`：循环的当前迭代，从 1 开始计数。例如，第四次循环时，这将是数字 4。

• `forloop.counter0`：与 `forloop.counter` 相同，但从 0 开始计数。例如，第四次循环时，这将是数字 3。

• `forloop.revcounter`：循环结束前剩余的迭代次数，倒数到 1。例如，当还剩四次迭代时，这将是数字 4。

• `forloop.revcounter0`：与 `forloop.revcounter` 相同，但倒数到 0 而不是 1。

第 6 章 ■﻿ 博客的模板

**109**

• `forloop.first`：一个布尔值——第一次循环时为 True，其余时间为 False。

• `forloop.last`：另一个布尔值——最后一次循环时为 True，其余时间为 False。

使用这些变量，你可以制定出适当的呈现方式。用英语表达，逻辑是这样的：

**1.** 显示指向分类的链接。

**2.** 如果这是最后一次循环，则不显示任何其他内容。

**3.** 如果这是倒数第二次循环，则显示单词“and”。

**4.** 否则，显示一个逗号。

以下是模板代码：

```
{% for category in object.categories.all %}

<a href="{{ category.get_absolute_url }}">{{ category.title }}</a> {% if forloop.last %}{% else %}

{% ifequal forloop.revcounter0 1 %}and {% else %}, {% endifequal %}

{% endif %}

{% endfor %}
```

这里有两个重要的点：

• `{% if forloop.last %}{% else %}`：如果你在最后一次循环中，这绝对不执行任何操作。

• `{% ifequal forloop.revcounter0 1 %}`：这确定你是否在倒数第二次循环中，以便在最后一个分类之前打印“and”。

以下是到目前为止完整的侧边栏块：

```
{% block whatis %}

<p>This is an entry posted to my blog on

{{ object.pub_date|date:"F j, Y" }}.</p>

{% if object.categories.count %}

<p>This entry is part of the

categor{{ object.categories.count|pluralize:"y,ies" }}

{% for category in object.categories.all %}

<a href="{{ category.get_absolute_url }}">{{ category.title }}</a> {% if forloop.last %}{% else %}

{% ifequal forloop.revcounter0 1 %}and {% else %}, {% endifequal %}

{% endif %}

{% endfor %}

</p>

{% else %}

<p>This entry isn't part of any categories.</p>

{% endif %}

{% endblock %}
```

**110**

第 6 章 ■﻿ 博客的模板

处理标签的方式大致相同。`{{ object.tags }}` 将返回 Entry 的标签，并且一段类似的模板代码可以处理它们。这样，你就有了一个相当不错的条目详情模板：

```
{% extends "base_entries.html" %}

{% block title %}{{ block.super }} | {{ object.title }}{% endblock %}

{% block content %}

<h2>{{ object.title }}</h2>

{{ object.body_html }}

{% endblock %}

{% block whatis %}

<p>This is an entry posted to my blog on

{{ object.pub_date|date:"F j, Y" }}.</p>

{% if object.categories.count %}

<p>This entry is part of the

categor{{ object.categories.count|pluralize:"y,ies" }}

{% for category in object.categories.all %}

<a href="{{ category.get_absolute_url }}">{{ category.title }}</a> {% if forloop.last %}{% else %}

{% ifequal forloop.revcounter0 1 %}and {% else %}, {% endifequal %}

{% endif %}

{% endfor %}

</p>

{% else %}

<p>This entry isn't part of any categories.</p>

{% endif %}

{% endblock %}
```

**为其他类型的内容定义模板**

用于在博客中显示链接的模板与显示博客条目的模板没有太大区别。当然，它们将扩展 `base_links.html` 而不是 `base_entries.html`，但各种模板中可用的变量名称将是相同的。唯一的区别在于，链接模板将可以访问 Link 对象，因此它们应该根据你在 Link 模型上定义的字段来显示链接。以下是 `coltrane/link_detail.html` 可能看起来的一个例子：

```
{% extends "base_links.html" %}

{% block title %}{{ block.super }} | {{ object.title }}{% endblock %}

{% block content %}

<h2>{{ object.title }}</h2>
```

{{ object.description_html }}

# 第 6 章 ■ 博客的模板

**111**

<p><a href="{{ object.url }}">Visit site</a></p> {% endblock %}

{% block whatis %}

<p>This is a link posted to my blog on {{ object.pub_date|date:"F j, Y" }}.</p> {% if object.tags.count %}

<p>This link is tagged with

{% for tag in object.categories.all %}

<a href="{{ tag.get_absolute_url }}">{{ tag.title }}</a>

{% if forloop.last %}{% else %}

{% ifequal forloop.revcounter0 1 %}and {% else %}, {% endifequal %}

{% endif %}

{% endfor %}

</p>

{% else %}

<p>This link doesn't have any tags.</p>

{% endif %}

{% endblock %}

请注意，因为链接有标签而不是分类，所以这个模板只是以与 `coltrane/entry_detail.html` 遍历分类相同的方式遍历标签。

类似地，分类和标签模板此时很容易设置。它们只需要为它们所代表的站点部分扩展正确的模板，并分别使用 `Category` 和 `Tag` 模型中的正确字段（尽管请记住，分类和标签的详细视图实际上将返回特定 `Category` 或 `Tag` 的 `Entry` 或 `Link` 对象列表）。你可以在本书的示例代码中找到完整的示例，可从 Apress 网站获取。

## 使用自定义标签扩展模板系统

现在，你的博客侧边栏中只有导航链接列表和每个页面的简短“这是什么？”说明。虽然这很简单且可用，但如果能模仿许多流行的预构建博客软件包的做法——在侧边栏下方显示最近条目和最近链接的列表，以便访问者可以快速找到新鲜内容，那就更好了。

但这带来了一个难题：似乎你需要回去重写你的每一个视图，以便也查询，比如说，最新的五条条目和最新的五个链接，然后使它们对模板可用。这将非常繁琐和重复，如果你以后想要更改显示的最新项目数量或向博客添加新类型的内容，情况会变得更糟。再一次，感觉 Django 应该提供一些简单的方法来处理这个问题，而无需大量重复的代码。

它确实提供了。事实上，Django 提供了两种简单的方法来做到这一点。一种机制是编写一个函数——称为*上下文处理器*——它可以向任何模板的上下文添加额外的变量。另一种方法是扩展 Django 的模板系统，以使用自定义模板标签添加获取最新内容的能力。使用这种方法，你可以简单地在 `base.html` 模板中使用适当的标签，而所有其他模板都将自动拥有它，这要归功于模板继承。

**112**

# 第 6 章 ■ 博客的模板

对于这种情况，让我们继续使用自定义模板标签，以了解在需要向 Django 的模板系统添加新功能时如何扩展它。

### 说明：关注点分离

你将要做的——编写一个从数据库中检索项目以进行显示的模板标签——可能感觉很奇怪，考虑到 Django 如此清晰地将数据检索和 HTML 显示等主要功能彼此分离。然而，有时模糊这种区别并不总是一件坏事。

在这种情况下，你检索这些项目纯粹是为了呈现目的。你还希望它们出现在任何地方，因此将功能编写为 Django 模板系统（处理内容呈现）的扩展，并利用模板继承，是一种很好的处理方式。不过，并非所有事情都最好作为模板系统的扩展来完成，因此你应该在开发过程中根据具体情况评估这样的决定。

## Django 模板的工作原理

在你深入编写自己的 Django 模板系统自定义扩展之前，你需要了解其背后的实际机制。了解事物“在引擎盖下”如何工作，使得编写自定义模板功能的过程简单得多。

Django 在加载模板时经历的过程——大致——如下：

**1. 读取实际的模板内容：** 大多数情况下，这意味着从磁盘上的模板文件中读取，但情况并非总是如此。Django 可以与任何提供字符串（包含你想要将其视为模板的内容）的东西一起工作。

**2. 解析模板，查找标签和变量：** 模板中的每个标签，包括所有 Django 内置标签，都将对应于某个地方定义的特定 Python 函数（对于内置标签，在 `django/template/defaulttags.py` 内部）。你稍后将看到如何告诉 Django 特定标签映射到特定函数。通常，这个函数被称为标签的*编译函数*，因为它是在 Django 编译最终模板内容列表时被调用的。

**3. 对于每个标签，调用适当的函数，传递两个参数：** 一个参数是正在读取模板的解析类（对于使用模板处理方式的技巧很有用），另一个是包含标签内容的字符串。例如，标签 `{% if foo %}` 导致 Django 向一个函数（在 Django 的默认标签库中称为 `do_if()`）传递一个解析类的实例和一个包含标签内容“if foo”的对象。

**4. 记录为每个标签调用的 Python 函数的返回值：** 每个函数都需要返回一个特殊类——`django.template.Node`——或其子类的实例，并根据特定标签选择适当的 Node 子类。

结果是类 `django.template.Template` 的一个实例，它包含一个 `Node` 实例（或 `Node` 子类的实例）列表。这是将实际被渲染以产生输出的“东西”。每个 `Node` 都需要有一个名为 `render()` 的方法，该方法接受当前模板上下文（模板可用变量的字典）的副本并返回一个字符串。模板的输出来自将这些字符串连接在一起。

# 第 6 章 ■ 博客的模板

**113**

## 一个简单的自定义标签

一开始，使用自定义模板标签扩展 Django 的模板系统可能有点棘手，所以让我们从简单的开始。你将编写一个标签，获取最新的五条条目并将它们放入一个名为 `latest_entries` 的模板变量中。

首先，你需要为这个标签的代码创建一个存放位置。在 `coltrane` 应用程序目录中，添加一个名为 `templatetags` 的新目录。在其中，创建两个空文件：`_*init*_.py`（记住，这是告诉 Python 一个目录包含可加载的 Python 代码所必需的）和 `coltrane_tags.py`，这将是你的自定义模板标签库所在的文件。

接下来，在 `coltrane_tags.py` 内部，在顶部添加几个 import 语句：

```python
from django import template
from coltrane.models import Entry
```

### 编写编译函数

这个自定义标签将被命名为 `get_latest_entries`——这样在模板中你最终将能够执行 `{% get_latest_entries %}`——但你可以随意命名它的编译函数（以及它的 `Node` 类）。不过，通常最好给函数起一个与其对应的标签相关的有意义的名字，所以将其命名为 `do_latest_entries()`：

```python
def do_latest_entries(parser, token):
```

这个函数的两个参数是模板解析器和一个 `token`。（你现在不会使用模板解析器，但在第 10 章中，你将编写一个使用它来实现更高级功能的标签。）`token` 是一个代表正在被解析的模板部分的对象。你现在也不需要它，但稍后在本章中，当你扩展这个标签的功能时，你将使用它来解析从模板传递给标签的参数。

这个函数唯一需要做的事情是返回一个 `django.template.Node` 的实例，或者 `Node` 的子类。你稍后将定义这个标签的 `Node`，但它将被命名为 `LatestEntriesNode`，所以继续填写：

```python
def do_latest_entries(parser, token):
    return LatestEntriesNode()
```

### 编写 Node

接下来，你需要编写 `LatestEntriesNode` 类。这必须是 `django.template.Node` 的子类，并且必须有一个名为 `render()` 的方法。Django 对这个方法有两个要求：

• 它必须接受一个模板上下文——模板可用变量的字典——作为参数。

• 它必须返回一个字符串，即使该字符串不包含任何内容。对于一个直接产生输出的标签，返回的字符串是输出进入最终模板输出的机制。

所以你可以开始编写你的 `Node`，如下所示：

```python
class LatestEntriesNode(template.Node):
    def render(self, context):
```

**114**

# 第 6 章 ■ 博客的模板

这个标签将简单地获取最新的五条条目，并将它们作为变量 `latest_entries` 添加到上下文中，因此它没有任何直接输出。它所做的只是将新项目添加到上下文字典中，然后返回一个空字符串：

```python
class LatestEntriesNode(template.Node):
```

def render(self, context):
    context['latest_entries'] = Entry.live.all()[:5]
    return ''

请注意，即使一个标签不直接输出任何内容，其 Node 的 `render()` 方法*必须*返回一个字符串。

## 注册新标签

最后，你需要告诉 Django，当在模板中遇到 `{% get_latest_entries %}` 标签时，应该使用这个编译函数。为此，你创建一个新的模板标签库，并用它注册你的函数，如下所示：

```python
register = template.Library()
register.tag('get_latest_entries', do_latest_entries)
```

这个语法很简单。一旦你创建了一个新的 `Library`，你只需调用它的 `tag()` 方法，并传递你想要给标签的名称以及将处理它的函数。

以下是 `coltrane_tags.py` 文件现在的完整样子：

```python
from django import template
from coltrane.models import Entry

def do_latest_entries(parser, token):
    return LatestEntriesNode()

class LatestEntriesNode(template.Node):
    def render(self, context):
        context['latest_entries'] = Entry.live.all()[:5]
        return ''

register = template.Library()
register.tag('get_latest_entries', do_latest_entries)
```

## 使用新标签

现在你的新标签已经准备好可以使用了。打开 `base.html` 模板并转到它的侧边栏部分，它看起来仍然像这样：

```html
<div id="sidebar">
    <h2>Navigation</h2>
    <ul id="main-nav">
        <li id="main-nav-entries">
            <a href="{% url coltrane_entry_archive_index %}">Entries</a>
        </li>
        <li id="main-nav-links">
            <a href="{% url coltrane_link_archive_index %}">Links</a>
        </li>
        <li id="main-nav-categories">
            <a href="{% url coltrane_category_list %}">Categories</a>
        </li>
        <li id="main-nav-tags">
            <a href="{% url coltrane_tag_list %}">Tags</a>
        </li>
    </ul>
    <h2>What is this?</h2>
    {% block whatis %}
    {% endblock %}
</div>
```

现在在“这是什么？”块下方添加最新条目的列表：

```html
{% load coltrane_tags %}
<h2>Latest entries in the weblog</h2>
<ul>
    {% get_latest_entries %}
    {% for entry in latest_entries %}
    <li>
        <a href="{{ entry.get_absolute_url }}">{{ entry.title }}</a>, posted {{ entry.pub_date|timesince }} ago.
    </li>
    {% endfor %}
</ul>
```

以下是正在发生的事情：

- `{% load coltrane_tags %}` 标签告诉 Django 你想要加载一个名为 `coltrane_tags` 的自定义模板标签库。当 Django 看到这个时，它将遍历你所有已安装的应用程序，查找包含名为 `coltrane_tags.py` 的文件的 `templatetags` 目录，并加载那里定义的任何标签。
- 一旦你的标签库被加载，就可以调用 `{% get_latest_entries %}` 标签。这个标签创建新的模板变量 `latest_entries`，其中包含最新的五条条目。
- 然后你只需使用 `{% for %}` 标签遍历 `latest_entries`，显示每个条目的链接并显示它何时发布。这里你使用了一个名为 `timesince` 的新过滤器。这个过滤器内置于 Django 中，它根据事件发生的时间来格式化日期和时间。结果（后面加上单词“ago”）将是像“3 days, 10 hours ago”这样的东西，并将让访问者了解博客最近更新的时间。

## 编写一个更灵活的带参数的标签

现在，你还想显示博客中发布的最新链接。你可以通过编写一个新的 `{% get_latest_links %}` 标签并让它向模板上下文添加一个 `latest_links` 变量来实现这一点。然而，这是一条漫长而乏味的道路的开始，每次你向站点添加新类型的内容时，你都必须编写一个新标签，因此最好将你现有的 `{% get_latest_entries %}` 标签变成一个稍微通用一点的 `{% get_latest_content %}` 标签，它可以获取几种类型的内容中的任何一种。

同时，通过让标签接受参数来指定要检索的项目数量以及将它们放入的变量名称，为标签添加一点灵活性也会很好。这样，你就可以拥有多个最新内容列表，而不会相互覆盖变量。你最终将得到一个像这样工作的标签：

```
{% get_latest_content coltrane.link 5 as latest_links %}
```

正如语法所示，它将获取 `coltrane` 应用程序中最近发布的五个 `Link` 对象，并将它们放入一个名为 `latest_links` 的模板变量中。

### 为新标签编写编译函数

你可以像处理自定义标签的第一个版本一样开始。也就是说，为你的新标签定义一个编译函数：

```python
def do_latest_content(parser, token):
```

但现在你需要读取一些参数。完整的参数内容，位于 `token.contents` 中，将是一个形式为 `get_latest_content coltrane.link 5 as latest_links` 的字符串。所以你可以使用 Python 内置的字符串分割函数（默认按空格分割）将字符串转换为参数列表：

```python
def do_latest_content(parser, token):
    bits = token.contents.split()
```

或者你可以使用 `split_contents`，它是 `token` 对象的一个方法，知道如何分割参数。这个方法的工作方式与 Python 的 `split()` 方法非常相似，但它知道如何处理一些特殊情况：

```python
def do_latest_content(parser, token):
    bits = token.split_contents()
```

现在变量 `bits` 应该包含一个看起来像 `["get_latest_content", "coltrane.link", "5", "as", "latest_links"]` 的列表。因为总共有五个参数，你可以检查 `bits` 的长度，如果没有找到正确数量的参数，则引发一个模板语法错误：

```python
def do_latest_content(parser, token):
    bits = token.split_contents()
    if len(bits) != 5:
        raise template.TemplateSyntaxError("'get_latest_content' tag takes exactly four arguments")
```

这确保了你永远不会尝试渲染标签的错误用法。请注意，语法错误说的是“four arguments”，而不是“five arguments”。尽管 `bits` 中有五个项目，但第一个项目是标签被调用时的名称，而不是一个参数。（有时编写一个编译函数并在不同名称下多次注册它很有用，允许它代表一系列相似的标签，并通过它接收到的标签名称来区分它们。）

接下来你想要返回一个 `Node`。它将被命名为 `LatestContentNode`，你需要向它传递一些信息：要从中检索内容的模型、要检索的项目数量以及存储结果的变量名称。当你稍后编写 `LatestContentNode` 时，你将设置其构造函数来接受这些信息：

```python
def do_latest_content(parser, token):
    bits = token.split_contents()
    if len(bits) != 5:
        raise template.TemplateSyntaxError("'get_latest_content' tag takes exactly four arguments")
```

tag takes exactly four arguments")

return LatestContentNode(bits[1], bits[2], bits[4])

请注意，因为 Python 列表的索引从 0 开始，所以模型名称——尽管它是 `bits` 中的第二个项目——是 `bits[1]`，项目数量是 `bits[2]`，依此类推。

**说明：多少错误检查才算太多？**

你还可以添加一个测试来确保 `bits` 中的第四个项目是单词“as”，如果没有看到则引发一个语法错误。但在这种情况下，不这样做也没关系。对于像这样的简单标签，通常只检查参数数量就足够了，而检查“as”只会增加可能不需要的代码。然而，对于更复杂的标签，在尝试从中返回任何内容之前，编写你的编译函数以确保标签被正确使用是一个好主意。

现在你需要确定要从中检索内容的模型。在原始的 `{% get_latest_entries %}` 标签中，你简单地导入了 `Entry` 模型并直接引用了它。然而，你的新标签将接收像 `coltrane.link` 或 `coltrane.entry` 这样的参数，因此你将需要动态地导入正确的模型类。

Python 通过一个名为 `__import__()` 的特殊内置函数提供了一种方法，该函数接受字符串作为参数。但是，动态加载模型类是一个足够常见的需求，Django 提供了一个辅助函数来更简洁地处理它。这个函数是 `django.db.models.get_model()`，它接受两个参数：

• 定义模型的应用程序的名称，作为字符串

• 模型类的名称，作为字符串

习惯上将这两个字符串都设为全小写，因为 Django 维护一个已安装模型的注册表，名称规范化为小写。如果你愿意，可以向 `get_model()` 传递混合大小写的名称，但由于它们无论如何都会被转换为小写，通常更容易从一开始就这样做。

要了解 `get_model()` 是如何工作的，请转到你的项目目录并运行命令 `python manage.py shell`。这将启动一个 Python 解释器。在其中，输入以下内容：

```python
>>> from django.db.models import get_model

>>> entry_model = get_model('coltrane', 'entry')
```

`get_model()` 函数将从 `coltrane` 应用程序中检索 `Entry` 模型，并将其赋值给变量 `entry_model`。从那里，你可以像正常导入一样进行查询。要验证这一点，请在解释器中输入以下内容：

```python
>>> entry_model.live.all()[:5]
```

你将看到这返回了最新的五条实时条目。

让我们继续更改 `do_latest_content` 编译函数，以使用 `get_model()` 函数并检索模型类。一种明显的方法如下：

```python
from django.db.models import get_model

def do_latest_content(parser, token):

    bits = token.split_contents()

    if len(bits) != 5:

        raise template.TemplateSyntaxError("'get_latest_content' tag takes exactly four arguments")

    model_args = bits[1].split('.')

    model = get_model(model_args[0], model_args[1])

    return LatestContentNode(model, bits[2], bits[4])
```

不过，这段代码有几个问题：

• 如果第一个参数不是由点 (`.`) 分隔的应用程序名称/模型名称对，或者如果它包含太少或太多的部分，则此代码可能检索到错误的模型或根本检索不到模型。

• 如果你传递给 `get_model()` 的参数实际上不对应于任何模型类，`get_model()` 将返回值 `None`，这将在 `LatestContentNode` 尝试检索内容时导致问题。

所以你需要一点错误检查。你想要验证以下内容：

• 当按点 (`.`) 字符分割时，第一个参数变成一个恰好包含两个项目的列表。

• 这些项目，当传递给 `get_model()` 时，确实返回一个模型类。

你可以在几行代码中做到这一点：

```python
model_args = bits[1].split('.')

if len(model_args) != 2:

    raise template.TemplateSyntaxError("First argument to 'get_latest_content' must be an 'application name'.'model name' string")

model = get_model(*model_args)

if model is None:

    raise template.TemplateSyntaxError("'get_latest_content' tag got an invalid model: %s" % bits[1])
```

如果你对以下这行感到疑惑：

```python
model = get_model(*model_args)
```

请记住，星号 (`*`) 是特殊的 Python 语法，用于获取一个列表（调用 `split()` 的结果）并将其转换为函数的参数集。以下是完成的编译函数：

```python
def do_latest_content(parser, token):

    bits = token.split_contents()

    if len(bits) != 5:

        raise template.TemplateSyntaxError("'get_latest_content' tag takes exactly four arguments")

    model_args = bits[1].split('.')

    if len(model_args) != 2:

        raise template.TemplateSyntaxError("First argument to 'get_latest_content' must be an 'application name'.'model name' string")

    model = get_model(*model_args)

    if model is None:

        raise template.TemplateSyntaxError("'get_latest_content' tag got an invalid model: %s" % bits[1])

    return LatestContentNode(model, bits[2], bits[4])
```

**编写 LatestContentNode**

你已经知道 `LatestContentNode` 需要在其构造函数中接受三个参数：

• 要从中检索项目的模型

• 要检索的项目数量

• 存储项目的变量名称

所以你可以从编写它的构造函数开始（记住 Python 对象的构造函数总是被称为 `__init__()`），并简单地将这些参数存储为实例变量：

```python
class LatestContentNode(template.Node):

    def __init__(self, model, num, varname):

        self.model = model

        self.num = int(num)

        self.varname = varname
```

请注意，你在这里强制将 `num` 转换为 `int`。所有传递给标签的参数都是以字符串形式传入的，所以在你可以使用 `num` 来控制要检索的项目数量之前，你需要将其转换为一个实际的数字。以下是你编写 `render()` 方法来实现这一点的一种简单方法：

```python
def render(self, context):

    context[self.varname] = self.model.objects.all()[:self.num]

    return ''
```

起初，这看起来没问题，但它有一个隐藏的问题。当你像这样调用模板标签时：

```
{% get_latest_content coltrane.entry 5 as latest_entries %}
```

它执行的查询将等同于

```
Entry.objects.all()[:5]
```

这不是你想要的。这将返回*任何*条目，包括不打算公开显示的条目。相反，你希望它执行等同于以下内容的操作：

```
Entry.live.all()[:5]
```

你可以编写特殊情况的代码来查看你何时在使用 `Entry` 模型，但这不是好的做法。如果你以后需要在其他有类似需求的模型上使用这个标签，你将不得不不断添加新的特殊情况代码。

解决方案是让 Django 使用模型的默认管理器。在模型类中定义的第一个管理器被赋予特殊状态。它成为该模型的默认管理器，除了它被定义时的名称之外。它也将作为属性 `_*default*_manager` 可用，所以你可以实际这样写：

```python
def render(self, context):
    context[self.varname] = self.model._*default*_manager.all()[:self.num]
    return ''
```

因为 `live` 管理器是在 `Entry` 模型中首先定义的，所以这将做正确的事情。

**说明：使用默认管理器**

当你事先不知道你将使用哪个模型时（就像这种情况，以及大多数使用 `get_model()` 的情况），使用 `_*default*_manager` 是一个好主意。当一个模型有多个管理器，或者定义了一个不叫 `objects` 的单个自定义管理器时，尝试通过 `objects` 属性进行查询可能是危险的。那可能不是查询应该通过的管理器（就像 `Entry` 及其特殊的 `live` 管理器的情况一样），事实上，`objects` 甚至可能不存在。请记住，当一个模型有自定义管理器时，Django 不会自动在其上设置 `objects` 管理器，因此尝试访问 `objects` 可能会引发异常。

**注册和使用新标签**

现在你可以简单地注册你的新标签，它就可以使用了。最终的 `coltrane_tags.py` 文件看起来像这样：

```python
from django.db.models import get_model
from django import template

def do_latest_content(parser, token):
    bits = token.split_contents()
    if len(bits) != 5:
        raise template.TemplateSyntaxError("'get_latest_content' tag takes exactly four arguments")
    model_args = bits[1].split('.')
    if len(model_args) != 2:
        raise template.TemplateSyntaxError("First argument to 'get_latest_content' must be an 'application name'.'model name' string")
    model = get_model(*model_args)
    if model is None:
        raise template.TemplateSyntaxError("'get_latest_content' tag got an invalid model: %s" % bits[1])
    return LatestContentNode(model, bits[2], bits[4])

class LatestContentNode(template.Node):
    def __init__(self, model, num, varname):
        self.model = model
        self.num = int(num)
        self.varname = varname

    def render(self, context):
        context[self.varname] = self.model._*default*_manager.all()[:self.num]
        return ''

register = template.Library()
register.tag('get_latest_content', do_latest_content)
```

所以你可以像这样重写 `base.html` 模板中的侧边栏：

```html
<div id="sidebar">
    <h2>Navigation</h2>
    <ul id="main-nav">
        <li id="main-nav-entries">
            <a href="{% url coltrane_entry_archive_index %}">Entries</a>
        </li>
        <li id="main-nav-links">
            <a href="{% url coltrane_link_archive_index %}">Links</a>
        </li>
        <li id="main-nav-categories">
            <a href="{% url coltrane_category_list %}">Categories</a>
        </li>
        <li id="main-nav-tags">
            <a href="{% url coltrane_tag_list %}">Tags</a>
        </li>
    </ul>
    <h2>What is this?</h2>
    {% block whatis %}
    {% endblock %}
    {% load coltrane_tags %}
    <h2>Latest entries in the weblog</h2>
    <ul>
        {% get_latest_content coltrane.entry 5 as latest_entries %}
        {% for entry in latest_entries %}
        <li>
            <a href="{{ entry.get_absolute_url }}">{{ entry.title }}</a>, posted {{ entry.pub_date|timesince }} ago.
        </li>
        {% endfor %}
    </ul>
    <h2>Latest links in the weblog</h2>
    <ul>
        {% get_latest_content coltrane.link 5 as latest_links %}
        {% for link in latest_links %}
        <li>
            <a href="{{ link.get_absolute_url }}">{{ link.title }}</a>, posted {{ link.pub_date|timesince }} ago.
        </li>
        {% endfor %}
    </ul>
</div>
```

这将确保每个页面都有最新的五条条目和链接的列表，并且它比原始的 `{% get_latest_entries %}` 标签提供了两个主要优势：

• 当你向博客添加新类型的内容时（在下一章中你将添加评论），你不必编写新标签。你可以使用不同的参数重用 `get_latest_content`。

• 如果你决定更改要显示的条目或链接的数量，或者你想要使用的变量，只需向 `{% get_latest_content %}` 标签发送不同的参数即可。你无需重写标签即可更改此设置。

**展望未来**

在下一章中，你将通过添加评论、审核和 RSS 订阅源来完成博客。不过，现在，请随意使用模板系统，让博客看起来完全符合你的要求。实现两列布局的示例样式表包含在本书的示例代码中（可从 Apress 网站下载），所以请随意尝试。要让 Django 将其作为普通文件提供，请在项目的根 URLConf 模块中添加以下 URL 模式（再次使用你在第 3 章中看到的静态文件服务视图）：

```python
(r'^media/(?P<path>.*)$',
 'django.views.static.serve',
 { 'document_root': '*path*to/stylesheet/directory' }),
```

只需填写样式表文件所在计算机上的目录路径，Django 就会提供它。（但请注意，对于 Django 的生产部署，最好不要让 Django 像这样提供静态文件。）

# 第 7 章 完成博客

现在你已经拥有了一套可靠的模板，更重要的是，对 Django 的模板系统有了扎实的理解，是时候完成博客的最后两个功能了：一个带有审核功能的评论系统，以及条目和链接的聚合订阅源。

尽管 Django 提供了处理这两个功能基本功能的应用程序——`django.contrib.comments` 和 `django.contrib.syndication`——但你要在此基础上更进一步，在过程中自定义和扩展它们的功能。这将涉及一些 Python 代码和一些模板编写，但正如你将看到的，这远没有从头开始实现这些功能所需的代码量多。那么，让我们直接开始吧。

## 评论和 django.contrib.comments

你已经看到`django.contrib`包含一些有用的应用程序。你正在使用的管理界面和认证系统都来自contrib中的应用程序，以及你在简单CMS中使用的flatpages应用程序。一般来说，在开始自己编写东西之前，先看看那里是个好主意。在我写这篇文章时，`django.contrib`包含17个应用程序，并且有计划将其扩展到包括来自Django社区的更多开源应用程序。即使contrib中的东西不能完全满足你的需求，你也经常会找到可以增强的东西，或者可以使棘手的代码变得更简单的东西。

评论也不例外。你将基于其构建的基线评论系统作为`django.contrib.comments`捆绑在一起。它支持启动和运行评论系统所需的基本功能，并为构建附加功能提供了基础。

## 实现模型继承和抽象模型

`django.contrib.comments`中包含一对模型——`BaseCommentAbstractModel`和`Comment`——它们代表了Django开发中的一个有用模式：具有具体子类的抽象模型。

**123**

**124**

第7章 ■ 完成博客

到目前为止，你一直在编写作为Django内置基本模型类的子类的模型，但Django也支持从其他模型类继承的模型。它允许你在进行此类子类化时使用两种常见模式中的任何一种：

• **具体继承：** 这是许多人在想象模型子类化如何工作时所想到的。在这种模式中，一个继承自另一个模型的模型将创建一个新的数据库表，该表通过外键链接回原始的“父”类表。子类化模型的实例将表现得好像它们同时拥有在“父”模型上定义的字段和在子类化模型本身上定义的字段（在底层，Django将根据需要从两个表中提取信息）。

• **抽象继承：** 当你定义一个新的模型类并使用内部类`Meta`声明填写其选项时，你可以添加属性`abstract=True`。当你这样做时，Django不会为该模型创建表，并且你将无法直接创建或查询该模型的实例。但是，该模型的任何子类（只要它们也不声明`abstract=True`）将创建自己的表，并将为来自抽象模型的字段添加列。

换句话说，具体继承像往常一样为每个模型创建一个表。抽象继承只创建*一个*表，即子类的表，并将所有字段放在其中。

通常，当你想要扩展现有模型的字段或功能时，具体继承很有用。另一方面，当你有一组常见的字段或方法（或两者），你希望在不一遍又一遍定义它们的情况下在多个模型上拥有它们时，抽象继承很有用。

Django捆绑的评论应用程序利用抽象继承提供了一个基本模型——`BaseCommentAbstractModel`——它定义了一组几乎所有类型评论都需要的常见字段，并将其声明为抽象的。它还提供了第二个模型——`Comment`——它继承自这个抽象模型，并用一组特定的功能充实了它。

## 安装评论应用程序

安装评论系统很容易。打开你的Django项目的设置文件（`settings.py`），并在`INSTALLED_APPS`列表中添加以下行：

```
'django.contrib.comments',
```

接下来运行`python manage.py syncdb`，Django将安装其模型。如果你启动开发服务器并访问管理界面，你将看到一个新的Comments部分，列出了Comment模型。（因为它继承的抽象模型不能直接实例化或查询，所以没有它的管理界面。）在项目的根URLConf文件（`urls.py`）中，添加一个新的URL模式：

```
(r'^comments/', include('django.contrib.comments.urls')),
```

你现在已经多次看到这种模式，总的来说，这是一个构建良好的Django应用程序的标志。安装它不应该涉及比以下更多的工作：

第7章 ■ 完成博客

**125**

**1.** 将其添加到`INSTALLED_APPS`并运行`syncdb`。

**2.** 添加一个新的URL模式以路由到其默认的URLConf。

**3.** 设置任何需要的模板。

编写一个开箱即用就能以这种方式工作的应用程序是一种极其强大的技术，因为它允许即使非常复杂的站点也能快速由可重用的应用程序构建而成，每个应用程序提供一项特定的功能。在编写你自己的应用程序时牢记这种模式，将有助于你生成高质量、有用的应用程序。在第11章中，你将研究一些超越这种基本设置风格来构建可配置性和灵活性的技术。

## 执行基本设置

要开始使用评论应用程序，你需要显示一个供访问者填写的评论表单。让我们从那里开始。

打开条目详情模板——`coltrane/entry_detail.html`——并转到主要内容块，它看起来像这样：

```
{% block content %}

<h2>{{ object.title }}</h2>

{{ object.body_html|safe }}

{% endblock %}
```

继续添加一个将区分评论表单的标题：

```
{% block content %}

<h2>{{ object.title }}</h2>

{{ object.body_html|safe }}

<h2>Post a comment</h2>

{% endblock %}
```

现在你只需要显示表单。评论系统包含一个自定义模板标签库，除其他外，它可以为你做到这一点。标签库叫做`comments`，所以你需要使用`{% load %}`标签加载它：

```
{% block content %}

<h2>{{ object.title }}</h2>

{{ object.body_html|safe }}

<h2>Post a comment</h2>

{% load comments %}

{% endblock %}
```

**126**

第7章 ■ 完成博客

现在，你想要的标签叫做`{% render_comment_form %}`，它的语法看起来像这样：

```
{% render_comment_form for object %}
```

换句话说，这个标签只需要一个包含评论将附加到的特定对象的变量，该变量将在`entry_detail`模板中作为变量`{{ object }}`可用。所以你可以像这样填充标签：

```
{% block content %}

<h2>{{ object.title }}</h2>

{{ object.body_html|safe }}

<h2>Post a comment</h2>

{% load comments %}

{% render_comment_form for object %}

{% endblock %}
```

请注意，你*不*在这里把大括号放在`object`周围。大括号，如`{{ object }}`，仅在你想要输出变量的值时使用。它们在模板标签中是不需要的，事实上，它们会导致错误。模板标签可以自己解析变量（正如你在第10章中编写几个执行此操作的标签时将会看到的那样）。

现在，去访问一个条目，你会看到评论表单出现。如果你填写评论并单击Preview按钮，你将看到评论的预览，通过Django附带的默认模板显示。事实上，`django.contrib.comments`包含了足够多的基本默认模板来支持你现在要做的所有事情；包含了用于预览和发布评论的模板，以及用于评论审核等更高级功能的模板。

但是当你开始部署实际的Django应用程序时，你会希望自定义这些模板以匹配你站点的布局。默认模板与评论应用程序捆绑在一起，位于你Django副本中的`contrib/comments/templates/comments`目录中。

为了了解这种自定义将如何工作，在你的项目的`templates`目录中创建一个名为`comments`的新目录，并将`preview.html`模板从Django评论应用程序复制到这个目录中。

这个模板的大部分内容都涉及显示评论表单和任何提交问题。例如，表单中的某些字段是必需的，如果它们留空，这个模板将显示一条错误消息（你将在第9章中了解更多关于Django的表单处理系统的信息）。不过，有一个部分显示了评论的实际预览（如果表单没有错误的话）。它看起来像这样：

```
<h1>{% trans "Preview your comment" %}</h1>

<blockquote>{{ comment|linebreaks }}</blockquote>

<p>

{% trans "and" %} <input type="submit" name="submit" class="submit-post" value="➥

{% trans "Post your comment" %}" id="submit" /> {% trans "or make changes" %}: </p>
```

第7章 ■ 完成博客

**127**

这里有一个不熟悉的标签——`trans`——但你暂时还不需要担心它。Django 包含了所谓的“国际化”设施，它允许将文本片段标记为翻译成其他语言。如果翻译可用并且访问者的网络浏览器指示了首选语言，它们将被自动替换。`trans` 标签为模板执行此功能。

评论的实际内容通过一个名为 `linebreaks` 的过滤器显示，它简单地将评论文本中的换行符转换为 HTML 段落标签。因为你已经在使用 Markdown 处理博客的内容，所以让访问者也为他们的评论使用它就好了。Django 提供了一个内置的模板过滤器来处理这个问题。

要启用该过滤器，你需要向你的 `INSTALLED_APPS` 设置中添加一个条目：`django.contrib.markup`，它包含用于处理常见文本到 HTML 转换系统（包括 Markdown）的工具。你不需要运行 `syncdb`，因为这个应用程序不提供模型；你只需要在 `INSTALLED_APPS` 中列出该应用程序，以便 Django 允许你使用它提供的模板过滤器。

一旦你完成了这个，更改你的 `preview.html` 模板副本，使显示评论内容的部分看起来像这样：

```
{% load markup %}

<blockquote>{{ comment|markdown: "safe" }}</blockquote>
```

这将把 Markdown 应用于评论的内容，并且还将启用 Markdown 的“安全模式”，该模式在生成最终 HTML 显示之前，会从评论中剥离任何原始的 HTML 标签。这很重要，因为 Django 正常的自动转义不适用于此过滤器；`markdown` 过滤器旨在返回 HTML，因此它会为其输出禁用自动转义。使用安全模式意味着用户试图提交的任何恶意 HTML 仍将被移除，并且不会导致你站点安全性的破坏。

## 检索要显示的评论列表

你现在需要做的就是检索评论并显示它们。就像 `django.contrib.comments` 提供了一个用于显示评论表单的自定义模板标签一样，它也提供了一个可以处理评论检索的标签。它的语法看起来像这样：

```
{% get_comment_list for object as comment_list %}
```

所以你可以在你的 `entry_detail.html` 模板中使用这个标签，如下所示：

```
<h2>Comments</h2>

{% load markup %}

{% get_comment_list for object as comment_list %}

{% for comment in comment_list %}

<p>On {{ comment.submit_date|date:"F j, Y" }},

{{ comment.name }} said:</p>

{{ comment.comment|markdown:"safe" }}

{% endfor %}
```

Django 默认的 Comment 模型会自动设置属性 `name` 以返回适当的值；如果评论是由登录用户发布的，`name` 将是该用户的用户名。如果评论是由未登录的人发布的，`name` 将是该人在评论表单中提供的任何名称。

所以你的 `entry_detail.html` 模板的完整内容块现在看起来像这样：

```
{% block content %}

<h2>{{ object.title }}</h2>

{{ object.body_html|safe }}

<h2>Comments</h2>

{% load comments %}

{% load markup %}

{% get_comment_list for object as comment_list %}

{% for comment in comment_list %}

<p>On {{ comment.submit_date|date:"F j, Y" }},

{{ comment.name }} said:</p>

{{ comment.comment|markdown:"safe" }}

{% endfor %}

<h2>Post a comment</h2>

{% render_comment_form for object %}

{% endblock %}
```

如果你想在侧边栏中添加一行来显示条目上的评论数量，`get_comment_count` 标签将为你检索它。你可以像这样使用它：

```
{% load comments %}

{% get_comment_count for object as comment_count %}

<p>So far, this entry has {{ comment_count }}

comment{{ comment_count|pluralize }}.</p>
```

### 说明：`{% load %}` 标签的作用域

由于 Django 模板继承的工作方式，通过 `{% load %}` 标签加载的自定义标签或过滤器库将仅在其被加载的块中可用。如果你需要在不同的块中重用同一个标签库，你需要再次加载它。

## 审核评论

开箱即用，Django 涵盖了评论的大部分需求：一种让访问者发布评论的简单方法，然后提取出“附加”到特定对象的评论列表。但是考虑到近年来网络上评论垃圾邮件的泛滥，你仍然需要某种自动审核系统来筛选传入的评论。

为此，你需要编写一些代码。

`django.contrib.comments` 中的两个评论模型都定义了一个名为 `is_public` 的 `BooleanField`，这就是审核系统应该使用的。现在，有几种非常有效的方法来过滤评论垃圾邮件：

• 每当评论发布在超过一定天数（比如 30 天）的条目上时，自动将其标记为非公开。绝大多数评论垃圾邮件都针对旧内容，部分原因是大多数内容都是旧的，部分原因是它不太可能被站点管理员注意到。

• 使用统计垃圾邮件检测系统。Akismet ([`akismet.com`](http://akismet.com/)) 是这方面的黄金标准，拥有超过 50 亿条垃圾评论的历史可供分析。最棒的是，Akismet 提供了一个基于 Web 的 API，可以估计一条评论是否是垃圾邮件。

在我的个人博客上，我每月收到大约六千条垃圾评论。这两种过滤技术的组合迄今为止阻止了除一两条之外的所有垃圾评论公开显示。

所以你想找到某种方法挂钩到评论提交系统，并在新评论看起来像是垃圾邮件时自动应用这两种过滤技术来设置 `is_public=False`。有几种明显的方法可以做到这一点：

• 就像你在我们自己的模型上定义了自定义的 `save()` 方法一样，你可以转到 Django 中的评论模型并编辑它们，以包含一个执行垃圾邮件过滤的自定义 `save()` 方法。

• 你可以编辑或替换处理评论提交的视图，并将垃圾邮件过滤放在那里。

但这两种方法都有主要缺点。要么你正在编辑 Django 自带的代码（这将使以后升级变得更加困难，并可能导致调试问题，因为你将拥有一个非标准的 Django 代码库），要么你正在复制 Django 已经提供的代码，以便添加一个小的修改。

如果你能只编写一些你自己的代码，然后以某种方式挂钩到 Django 中，确保它在正确的时刻运行，那不是很好吗？

### 使用信号和 Django 调度器

事实证明，确实有一种方法可以做到这一点。Django 包含一个名为 `django.dispatch` 的模块，它提供了两样东西：

• 一种方式，让 Django 中的任何代码，或者你自己的应用程序中的任何代码，通告某事已经发生

• 一种方式，让任何其他代码“监听”特定事件的发生并采取相应的行动

其工作方式非常简单：`django.dispatch` 提供了一个名为 `Signal` 的类，它代表某个事件的发生。每个 `Signal` 实例有两个重要的方法：

• `send`：调用此方法意味着“此事件已发生”。

• `connect`：调用此方法允许你注册一个函数，该函数将在信号被“发送”时被调用。

举一个简单的例子，转到 `cms` 项目目录并通过输入 `python manage.py shell` 启动一个 Python 解释器。然后输入以下内容：

```
>>> from coltrane.models import Entry

>>> from django.db.models.signals import post_save

>>> def print_save_message(sender, instance, **kwargs):

. . . print "An entry was just saved!"

>>> post_save.connect(print_save_message, sender=Entry)
```

现在，查询一个 Entry 并保存它：

```
>>> e = Entry.objects.all()[0]

>>> e.save()
```

你的 Python 解释器将突然打印出“An entry was just saved!”以下是发生的事情：

**1.** 你导入了调度器和一个`Signal`的实例，该实例在`django.db.models.signals`中定义。

**2.** 你编写了一个打印消息的函数。它接收的参数——`sender`和`instance`——最终将是`Entry`模型类（它将“发送”你正在监听的信号）和正在被保存的特定`Entry`对象。你没有对这些参数做任何操作，但当你构建评论审核系统时，你将看到它们如何被使用。该函数还接受`**kwargs`，表明它可以接受任何关键字参数。这是必要的，因为不同的信号提供不同的参数。

**3.** 你使用信号的`connect()`方法注册了该函数，以便在`Entry`模型发送`post_save`信号时被调用。

**4.** 当`Entry`被保存时，Django内部的代码——内置于所有模型继承自的基本`Model`类中——使用`post_save`信号的`send()`方法发送了它。

**5.** 调度器调用了你的自定义函数。

Django定义了大约十几个你可以立即使用的信号，并且定义和使用你自己的信号也很容易。你还可以使用调度器做一些更复杂的技巧，但到目前为止你所看到的，就是你构建一个有效的评论审核器实际需要的全部。

## 构建自动评论审核器

为了构建你的评论审核系统，你将编写一个函数，该函数知道如何查看传入的评论并判断它是否是垃圾邮件。然后你将使用调度器来确保每次新评论即将被保存时都调用该函数。就像你在前面的例子中使用了`post_save`信号一样，有一个`pre_save`信号你可以用来在对象被保存之前运行代码。

第 7 章 ■﻿ 完成博客

**131**

当你收到一条新评论时，你想做的第一件事是查看它被发布到的条目。如果该条目超过，比如说，30天，你将简单地将它的`is_public`字段设置为`False`，并且不再进行任何进一步的检查。这就是你的自定义函数的`instance`参数发挥作用的地方。从即将被保存的新评论对象中，你可以确定它被发布到的条目。以下是代码的样子：

```python
import datetime

def moderate_comment(sender, instance, **kwargs):
    if not instance.id:
        entry = instance.content_object
        delta = datetime.datetime.now() - entry.pub_date
        if delta.days > 30:
            instance.is_public = False
```

到目前为止，这个函数非常简单。你只在评论——它将是`instance`参数中的对象——还没有`id`时才进行检查，这意味着它还没有被保存到数据库。如果它确实有`id`，大概它已经被检查过了。再次检查它会使站点管理员很难手动批准评论，因为评论每次保存时都会继续经历这个过程，被标记为非公开。

首先，你使用`instance`参数来查找评论被发布到的条目。Django的评论模型有一个名为`content_object`的属性，它返回评论所涉及的对象。

接下来，你从当前日期和时间中减去条目的`pub_date`。Python的`datetime`类被设置成可以这样工作，结果是一个名为`timedelta`的类的实例，它具有表示两个涉及的`datetime`对象之间的天数、小时数等的属性。

接下来，你检查该`timedelta`对象上的`days`属性。如果它大于30，你将新评论的`is_public`字段设置为`False`。

此时，你已经可以挂钩这个函数，它将在防止垃圾邮件方面做得很好：

```python
from django.contrib.comments.models import Comment
from django.db.models import signals

signals.pre_save.connect(moderate_comment, sender=Comment)
```

## 添加 Akismet 支持

现在让我们添加第二层垃圾邮件预防：通过Akismet Web服务进行统计垃圾邮件分析。你首先需要一个Akismet API密钥——所有对Akismet服务的访问都需要这个密钥。幸运的是，对于个人非商业用途，它是免费的。只需按照[Akismet网站](http://akismet.com/personal/)上的说明获取一个密钥。一旦你有了它，打开`cms`项目的Django设置文件，并向其中添加以下行：

```python
AKISMET_API_KEY = 'your API key goes here'
```

**132**

第 7 章 ■﻿ 完成博客

通过将其设为自定义设置，你将能够在其他站点上重用Akismet垃圾邮件过滤，即使它们有不同的API密钥。

Akismet是一个基于Web的服务。你使用HTTP请求将有关评论的信息发送到该服务，它会发回一个HTTP响应，告诉你Akismet是否认为该评论是垃圾邮件。你可以自己构建执行此操作所需的代码，但是——正如你在使用Python时经常发现的那样——其他人已经完成了这项工作，并且免费提供了代码。

在这种情况下，它是一个名为`akismet`的模块，可从作者Michael Foord处获得，[网址为www.voidspace.org.uk/python/akismet_python.html](http://www.voidspace.org.uk/python/akismet_python.html)。继续下载并解压它（它应该以.zip文件形式提供）。这将给你一个名为`akismet.py`的文件，你可以将其放在你的Python导入路径上（理想情况下，与保存weblog应用程序的`coltrane`目录位于同一位置）。

`akismet`模块包含一个名为`Akismet`的类，它处理API。这个类有两个你将使用的方法：一个叫做`verify_key()`，用于确保你使用的是有效的API密钥；另一个叫做`comment_check()`，它将评论提交给Akismet，如果Akismet认为该评论是垃圾邮件，则返回`True`。

所以你需要做的第一件事是导入`Akismet`类：

```python
from akismet import Akismet
```

Akismet API需要你被分配的API密钥以及你提交评论的站点地址。你可以在这里硬编码你站点的URL，但这会损害代码的可重用性。更好的选择是使用Django捆绑的站点框架（它位于`django.contrib.sites`中），它提供了一个代表特定网站的模型，并且知道当前哪个站点是活动的。

你会记得，在第2章中，当你设置简单的CMS时，你编辑了一个`Site`对象，以便它“知道”你在哪里运行开发服务器。每当你使用这个数据库和设置文件运行时，你可以通过以下方式获取该`Site`对象：

```python
from django.contrib.sites.models import Site

current_site = Site.objects.get_current()
```

这是可行的，因为`Site`模型有一个定义了`get_current()`方法的自定义管理器。它返回的`Site`对象有一个名为`domain`的字段，你可以用它来填充Akismet想要的信息。这些信息是创建API实例时的关键字参数`blog_url`（以及来自你的设置文件的API密钥，它是关键字参数`key`）：

```python
from django.conf import settings
from django.contrib.sites.models import Site

akismet_api = Akismet(key=settings.AKISMET_API_KEY,
                       blog_url="http://%s/" % Site.objects.get_current().domain)
```

然后你可以使用`verify_key()`方法检查你的API密钥。如果它是有效的，你可以使用`comment_check()`方法提交评论进行分析。`comment_check()`方法期望三个参数：

第 7 章 ■﻿ 完成博客

**133**

• 要检查的评论文本

• 关于评论的一些额外“元数据”，放在一个字典中

• 一个布尔值（`True`或`False`）参数，告诉它是否尝试自行计算出额外的元数据

评论的文本很容易获得，因为它是评论本身的一个字段。元数据字典至少需要包含四个值，即使其中一些是空白的（因为你并不一定知道它们是什么）。这些值是评论类型（对于像这样的简单用途，就是字符串 `comment`）、HTTP Referer 标头值、发送评论的 IP 地址（也是评论模型上的一个字段）以及评论者的 HTTP User-Agent。最后，你将告诉 `akismet` 模块继续并找出它可以找到的任何额外元数据。更多信息意味着更好的准确性，特别是因为 `akismet` 模块在某些服务器设置下可以自动找到一些有用的信息。代码看起来像这样（如果 Akismet 认为评论是垃圾邮件，其 `comment_check()` 方法返回 `True`）：

```python
from django.utils.encoding import smart_str

if akismet_api.verify_key():
    akismet_data = {
        'comment_type': 'comment',
        'referrer': '',
        'user_ip': instance.ip_address,
        'user-agent': ''
    }
    if akismet_api.comment_check(smart_str(instance.comment),
                                 akismet_data,
                                 build_data=True):
        instance.is_public = False
```

请记住，Django 在任何地方都使用 Unicode 字符串，所以每当你使用外部 API 时，你应该使用辅助函数 `django.utils.encoding.smart_str()` 将 Unicode 字符串转换为字节串。

但这里有一个问题：你不知道 HTTP Referer 和 User-Agent 标头的值。虽然它们不是必需的，但这些值可以帮助 Akismet 更准确地判断评论是否是垃圾邮件。幸运的是，有一种方法可以获取这些值。

到目前为止，你只是使用了 Django 在任何模型被保存时发送的标准信号——`pre_save` 和 `post_save`。但是 `django.contrib.comments` 在设计时就考虑到了这样的用例，因此它也定义了几个自己的自定义信号，提供了更多信息。你在这里想要使用的信号是 `django.contrib.comments.signals.comment_will_be_posted`，它不仅传递模型类（`Comment`）和实际的评论对象，还传递评论被提交时的 Django `HttpRequest` 对象。

这意味着你将能够访问所有的请求标头，并且可以填写 Akismet 要求的所有信息。

要使用这个信号，首先你需要导入它：

```python
from django.contrib.comments.signals import comment_will_be_posted
```

然后你需要更改 `moderate_comment` 函数的定义，以适应这个信号发送的参数：

```python
def moderate_comment(sender, comment, request, **kwargs):
```

现在你可以重写将评论发送到 Akismet 进行垃圾邮件检查的代码部分：

```python
if akismet_api.verify_key():
    akismet_data = {
        'comment_type': 'comment',
        'referrer': request.META['HTTP_REFERER'],
        'user_ip': comment.ip_address,
        'user-agent': request.META['HTTP_USER_AGENT']
    }
    if akismet_api.comment_check(smart_str(instance.comment),
                                 akismet_data,
                                 build_data=True):
        comment.is_public = False
```

请注意，因为你重写了函数以接受一个名为 `comment` 的参数，所以你需要更改任何将其称为 `instance` 的地方。还要注意，HTTP 标头的值位于 `request.META` 中，这是一个字典。你可以通过将 HTTP 标头的名称转换为大写并加上前缀 `HTTP_` 来识别 `request.META` 中的大多数 HTTP 标头。这意味着，例如，HTTP Referer 标头在 `request.META` 中变成了 `HTTP_REFERER`。

一旦你把所有东西放在一起，完整的评论审核函数，同时包含基于年龄和统计的 Akismet 过滤，看起来像这样：

```python
import datetime
from akismet import Akismet
from django.conf import settings
from django.contrib.comments.models import Comment
from django.contrib.comments.signals import comment_will_be_posted
from django.contrib.sites.models import Site
from django.utils.encoding import smart_str

def moderate_comment(sender, comment, request, **kwargs):
    if not comment.id:
        entry = comment.content_object
        delta = datetime.datetime.now() - entry.pub_date
        if delta.days > 30:
            comment.is_public = False
    else:
        akismet_api = Akismet(key=settings.AKISMET_API_KEY,
                               blog_url="http://%s/" %
                               Site.objects.get_current().domain)
        if akismet_api.verify_key():
            akismet_data = {
                'comment_type': 'comment',
                'referrer': request.META['HTTP_REFERER'],
                'user_ip': comment.ip_address,
                'user-agent': request.META['HTTP_USER_AGENT']
            }
            if akismet_api.comment_check(smart_str(comment.comment),
                                         akismet_data,
                                         build_data=True):
                comment.is_public = False

comment_will_be_posted.connect(moderate_comment, sender=Comment)
```

放置这段代码的最佳位置是在 `coltrane/models.py` 的底部附近，这样当 weblog 的模型被导入时，`connect()` 行将被读取和执行。这也消除了至少一个导入的需要——`import datetime` 行——因为它已经在该文件中被导入了。

### 说明：导入路径和单个模块的多次导入

当你第一次导入一个 Python 模块时，它内部的所有代码都会被解析和执行。这就是为什么每当 weblog 的模型首次被导入时，`connect()` 行都会运行。但这打开了一个微妙的潜在错误：Python 为用于执行导入的每个唯一导入路径执行一次此操作。因此，例如，如果你正在导入你在第 3 章中为 CMS 编写的面向搜索的模型，那么如果你像这样进行导入，`cms_search_models.py` 中的代码将被评估一次：

```python
from cms.search import models
```

如果你后来像这样进行另一次导入，它将被再次评估：

```python
from search import models
```

Django 的 `manage.py` 实用程序为了方便起见更改了你的 Python 导入路径，这样做使得前面的两行都能工作。因此，一个项目最终以所示两种形式进行导入并不罕见。不幸的是，这意味着如果你有一段只想运行一次的代码——比如 `connect()` 行，因为你只想让该函数注册一次——它反而会为模块被导入的每种不同方式运行一次。

最好选择一种单一的导入风格并始终如一地使用它。作为一般规则，我通常坚持应用程序在我的 `INSTALLED_APPS` 设置中列出的方式。例如，如果我在 `INSTALLED_APPS` 中有 `cms.search`，我总是将导入写为 `from cms.search import models`。

### 发送电子邮件通知

许多允许评论的博客和 CMS 系统还包含一个功能，可以在发布新评论时自动通知站点管理员。这很有用，因为它让他们跟上活跃的讨论，也让他们发现任何问题——捣乱的评论者、失控的争论，或者只是偶尔漏过过滤器的垃圾邮件。你已经看到使用 Django 的调度器在发布评论时添加额外功能是多么容易，所以让我们继续添加电子邮件通知作为收尾工作。

**136**

第 7 章 ■﻿ 完成博客

从 Django 内部发送电子邮件相当容易，可以分解为几个简单的步骤：

**1.** 至少，在 Django 设置文件中填写设置 `EMAIL_HOST` 和 `EMAIL_PORT`。这些将用于确定 Django 连接以发送邮件的电子邮件（SMTP）服务器。如果你的邮件服务器需要用户名和密码才能发送邮件，也请填写 `EMAIL_HOST_USER` 和 `EMAIL_HOST_PASSWORD`。如果你的邮件服务器需要安全的 TLS 连接，请将 `EMAIL_USE_TLS` 设置为 `True`。

**2.** 填写设置 `DEFAULT_FROM_EMAIL`，作为自动发送电子邮件的默认发件人地址。

**3.** 从 `django.core.mail` 导入一个电子邮件发送函数并调用它。大多数情况下，你将使用 `django.core.mail.send_mail()`，它按顺序接受主题、消息、发件人地址和收件人列表。

**说明：验证电子邮件相关设置**

通常，你的托管服务提供商或你的互联网服务提供商（取决于谁提供你的电子邮件服务）将能够为你提供正确的值来填写像 `EMAIL_HOST` 这样的设置。为了仔细检查它们，你可以在 Python 解释器（在你的项目目录中使用 `python manage.py shell` 启动）中手动使用 `django.core.send_mail()` 给自己发送一条测试消息。如果设置正确，你将收到一封电子邮件。如果出现问题，Python 将在解释器中向你报告错误消息。

如果你希望抑制错误报告，你可以向任何 Django 的邮件发送函数传递关键字参数 `fail_silently=True`。请记住，然而，这将完全静默发送电子邮件期间的错误，这意味着你将无法知道任何给定的消息是否已成功发送。

现在，你可以使用 `send_mail()` 并硬编码一个或多个评论通知的收件人。但再一次，这会损害你代码的可重用性。使用此应用程序的两个不同站点可能希望两组不同的人接收评论通知。

幸运的是，有一个简单的解决方案。在 Django 设置文件中有两个设置——`ADMINS` 和 `MANAGERS`——可以帮助你处理这样的情况。`ADMINS` 设置应该是一个程序员或其他技术人员的列表，他们应该收到关于你站点问题的通知。当你部署到生产环境时，Django 会在发生服务器错误时自动向 `ADMINS` 中列出的人发送调试信息。另一方面，`MANAGERS` 设置应该是一个不一定是程序员，但参与站点管理的人员列表。每个设置都期望如下格式：

```
MANAGERS = (('Alice Jones', 'alice@example.com'),

('Bob Smith', 'bob@example.com'))
```

换句话说，它是一个元组或元组列表，其中每个元组包含一个名称和一个电子邮件地址。当这些被填写后，`django.core.mail` 中的两个函数——`mail_admins()` 和 `mail_managers()`——可以用作向这些人发送电子邮件的快捷方式。

第 7 章 ■﻿ 完成博客

**137**

所以要添加评论通知，你可以做如下事情：

```python
from django.core.mail import mail_managers

email_body = "%s posted a new comment on the entry '%s'."

mail_managers("New comment posted",

email_body % (comment.name,

comment.content_object))
```

这将向 `MANAGERS` 设置中列出的每个人发送一封电子邮件，通知他们新评论。

这样你就有了 `moderate_comment` 函数的最终版本：

```python
from akismet import Akismet

from django.conf import settings

from django.contrib.comments.models import Comment

from django.contrib.comments.signals import comment_will_be_posted

from django.contrib.sites.models import Site

from django.core.mail import mail_managers

from django.utils.encoding import smart_str

def moderate_comment(sender, comment, request, **kwargs):

    if not comment.id:

        entry = comment.content_object

        delta = datetime.datetime.now() - entry.pub_date

        if delta.days > 30:

            comment.is_public = False

        else:

            akismet_api = Akismet(key=settings.AKISMET_API_KEY,

                                  blog_url="http:/%s/" ➥

                                  %Site.objects.get_current().domain)

            if akismet_api.verify_key():

                akismet_data = { 'comment_type': 'comment',

                                 'referrer': request.META['HTTP_REFERER'],

                                 'user_ip': comment.ip_address,

                                 'user-agent': request.META['HTTP_USER_AGENT'] }

                if akismet_api.comment_check(smart_str(comment.comment),

                                             akismet_data,

                                             build_data=True):

                    comment.is_public = False

                    email_body = "%s posted a new comment on the entry '%s'."

                    mail_managers("New comment posted",

                                  email_body % (comment.name,

                                                comment.content_object))

comment_will_be_posted.connect(moderate_comment, sender=Comment)
```

一旦这个到位，你就不需要再做任何事了。你用来在模板中检索评论以进行显示的 `get_comment_list` 标签足够智能，可以在检索评论时考虑 `is_public` 字段，因此任何 `is_public` 设置为 `False` 的评论都将被自动排除。

**138**

第 7 章 ■﻿ 完成博客

**使用 Django 的 CommentModeration 功能**

此时，你有一个实现了特定审核规则集的评论审核系统，但不幸的是，它存在几个主要问题：

• 它与你的 weblog 应用程序中使用的模型紧密耦合。例如，它假设评论将附加到的对象上存在一个名为 `pub_date` 的字段。这意味着如果你向项目添加新模型（无论是在 weblog 应用程序中还是在另一个应用程序中）并允许对它们进行评论，审核系统可能会崩溃。

• 你正在使用的特定规则——30 天后审核所有评论，提交给 Akismet，将评论副本通过电子邮件发送给站点管理员——是硬编码到应用程序中的。这意味着在这些规则不适用的情况下重用此应用程序会很困难。

理想的是某种通用系统，它允许你决定哪些评论需要接受审核规则，并允许你基于每个模型指定审核规则。例如，这将允许你为 weblog 条目上的评论设置审核，但可能为其他类型的内容关闭它。这样的系统还将允许你为每种特定类型的内容定制特定的审核规则。

从你已经在你刚刚构建的审核系统中看到的内容，你可能可以弄清楚如何构建这样一个通用系统。主要是检查传入的评论将“附加”到哪种类型的内容，然后应用该类型内容的特定审核规则。但是因为这是一个相当常见的需求，Django 为你提供了这个基础设施，允许你只编写实现你自己特定审核规则所需的代码。

Django 内置审核系统的代码位于 `django.contrib.comments.moderation` 中，它提供了两个重要的代码片段：

• `django.contrib.comments.moderation.moderator` 充当了你正在使用的所有评论审核规则的中央注册表，并跟踪哪组规则与哪种类型的内容相关联。

• `django.contrib.comments.moderation.CommentModerator` 允许你为一种特定类型的内容指定规则。

在许多方面，Django 的审核系统的工作方式与其管理界面的工作方式相似。使用 admin，你编写 Django 的 `ModelAdmin` 类的子类，描述你想要的选项，并将其注册到管理界面。使用评论审核，你编写 `CommentModerator` 的子类，描述你想要的选项，并将其注册到审核系统。

例如，你可以将以下代码放在 `coltrane/models.py` 的底部，而不是使用你刚刚构建的评论审核系统，Django 的审核系统将自动在条目发布 30 天后将评论标记为非公开，并在条目上发布评论时自动通过电子邮件通知你的站点工作人员：

第 7 章 ■﻿ 完成博客

**139**

```python
from django.contrib.comments.moderation import CommentModerator, moderator

class EntryModerator(CommentModerator):
    auto_moderate_field = 'pub_date'
    moderate_after = 30
    email_notification = True

moderator.register(Entry, EntryModerator)
```

这将起作用，因为 `django.contrib.comments.moderation.moderator` 监听每次提交评论时发送的信号；然后它查找适当的规则并应用它们。

目前（截至 Django 1.1），内置的审核系统不支持 Akismet，因此你需要一点自定义代码来使其工作。以下是它的样子：

```python
from akismet import Akismet
from django.conf import settings
from django.contrib.comments.moderation import CommentModerator, moderator
from django.utils.encoding import smart_str

class EntryModerator(CommentModerator):
    auto_moderate_field = 'pub_date'
    moderate_after = 30
    email_notification = True

    def moderate(self, comment, content_object, request):
        already_moderated = super(EntryModerator, ➥
            self).moderate(comment, content_object)
        if already_moderated:
            return True

        akismet_api = Akismet(key=settings.AKISMET_API_KEY,
            blog_url="http:/%s/" % ➥
            Site.objects.get_current().domain)

        if akismet_api.verify_key():
            akismet_data = { 'comment_type': 'comment',
                'referrer': request.META['HTTP_REFERER'],
                'user_ip': comment.ip_address,
                'user-agent': request.META['HTTP_USER_AGENT'] }

            return akismet_api.comment_check(smart_str(comment.comment),
                akismet_data,
                build_data=True)

        return False

moderator.register(Entry, EntryModerator)
```

**140**

第 7 章 ■﻿ 完成博客

前面的代码在你的 `CommentModerator` 子类上定义了一个名为 `moderate()` 的方法。该方法将被传递三个参数：正在发布的评论、它将附加到的内容对象（对于 weblog 条目而言），以及评论被发布时的 HTTP 请求。这里要做的第一件事是使用 `super()` 调用父类（`CommentModerator`）的 `moderate()` 方法，因为它可能能够确定评论应该被审核，而无需将其发送到 Akismet。`moderate()` 的返回值是 `True` 或 `False`；如果是 `True`，则评论被审核（标记为非公开）。

如果父类的 `moderate()` 方法返回 `False`，那么你可以将评论发送到 Akismet，并返回从 Akismet 的 `comment_check()` 方法返回的任何值（因为当它认为评论是垃圾邮件时，它也返回 `True`）。但请注意你的 `moderate()` 方法的最后一行：它简单地返回 `False`。这很重要，因为你可能无法从 Akismet 获得有用的响应（例如，如果你的 API 密钥无效），但你的 `moderate()` 方法仍然需要返回 `True` 或 `False` 中的一个值。选择哪一个作为这种情况下的“最后手段”值取决于你；只有当 Akismet 的 `verify_key()` 检查失败时，才会执行这行代码。

**添加订阅源**

你希望为你的博客提供的最后一个功能是能够拥有条目和链接的 RSS 或 Atom 订阅源。你还希望拥有自定义订阅源，例如，处理特定分类中的条目。从头开始创建此功能——通过编写检索条目列表并渲染创建适当 XML 而不是 HTML 页面的模板的视图函数——不会太难。但是因为这是网站的一个常见需求，Django 再次通过捆绑的应用程序 `django.contrib.syndication` 提供了一些帮助来自动化这个过程。在其核心，`django.contrib.syndication` 提供了两样东西：

• 一组代表订阅源的类，可以被子类化以方便自定义

• 一个知道如何使用这些类生成和提供适当 XML 的视图

为了了解它是如何工作的，让我们从为发布到博客的最新条目设置一个 Atom 订阅源开始。

**创建 LatestEntriesFeed 类**

进入 `coltrane` 目录并创建一个新的空文件，命名为 `feeds.py`。在顶部，添加以下行：

```python
from django.utils.feedgenerator import Atom1Feed
from django.contrib.sites.models import Site
from django.contrib.syndication.feeds import Feed
from coltrane.models import Entry

current_site = Site.objects.get_current()
```

现在你可以开始为最新条目编写一个订阅源类。将其命名为 `LatestEntriesFeed`。它将是你在导入的 `django.contrib.syndication.feeds.Feed` 类的子类。

第 7 章 ■﻿ 完成博客

**141**

首先，你需要填写一些必需的元数据。这将是一个 Atom 订阅源，因此需要几个元素。（RSS 订阅源需要较少的元数据，但无论如何包含这些信息是个好主意，因为额外的元数据对于想要收集和处理订阅源信息的人来说更有用。）以下是一个例子：

```python
class LatestEntriesFeed(Feed):
    author_name = "Bob Smith"
    copyright = "http://%s/about/copyright/" % current_site.domain
    description = "Latest entries posted to %s" % current_site.name
    feed_type = Atom1Feed
    item_copyright = "http://%s/about/copyright/" % current_site.domain
    item_author_name = "Bob Smith"
    item_author_link = "http://%s/" % current_site.domain
    link = "*feeds*entries/"
    title = "%s: Latest entries" % current_site.name
```

继续为你自己的姓名和相关元数据填写适当的信息。请注意，虽然这里的大多数项目会根据当前站点自动变化，但我已经将值硬编码到了 `author_name`、`item_author_name` 和 `link` 字段中。

为了在各种各样的站点中实现可重用性，你可以继承这个订阅源类来只覆盖那些值。或者，如果你有一个可以为给定站点确定正确值的函数，你可以填写它。（例如，你可以使用反向 URL 查找来获取 `link` 字段。）有关这些字段的完整列表以及每个字段允许输入的内容，请查看 `django.contrib.syndication` 的完整文档，[在线地址为 www.djangoproject.com/documentation/syndication_feeds/。](http://www.djangoproject.com/documentation/syndication_feeds/)

现在你需要告诉订阅源如何找到它应该包含的项目——在我们的例子中，是最新的 15 条实时条目。你通过向订阅源类添加一个名为 `items()` 的方法来实现这一点，该方法将返回这些条目：

```python
def items(self):
    return Entry.live.all()[:15]
```

每个项目都需要在订阅源中列出一个日期。你使用一个名为 `item_pubdate()` 的方法来实现这一点，该方法将接收一个对象作为参数，并返回一个 `date` 或 `datetime` 对象用于该对象。（`Feed` 类将根据所使用的订阅源类型自动适当地格式化它。）对于 `Entry`，这只是 `pub_date` 字段的值：

```python
def item_pubdate(self, item):
    return item.pub_date
```

每个项目还需要一个唯一的标识符，称为 GUID（*全局唯一标识符*的缩写）。这可以是数据库中的 `id` 字段，但通常最好使用一些不那么短暂的东西。如果你要迁移到新服务器或不同的数据库，`id` 值可能在转换过程中发生变化，并且特定条目的 GUID 也会随之改变。

对于这种情况，理想的解决方案是称为*标签 URI* 的东西。标签 URI（统一资源标识符）提供了一种为标准方式生成某些互联网资源的唯一标识符，只要该互联网资源继续存在于同一地址，它就不会改变。如果你对标准的全部细节感兴趣，标签 URI 由 **142**

第 7 章 ■﻿ 完成博客

IETF RFC 4151 ([www.faqs.org/rfcs/rfc4151.html) 规定，但基本思想是项目的标签 URI 由三部分组成：](http://www.faqs.org/rfcs/rfc4151.html)

**1.** `tag:` 字符串

**2.** 项目的域，后跟逗号，后跟项目的相关日期，后跟冒号

**3.** 一个在该域和日期内唯一的标识字符串

对于日期，你将使用每个条目的 `pub_date` 字段。对于唯一的标识字符串，你将使用其 `get_absolute_url()` 方法的结果，因为这是要求唯一的。结果是，例如，[位于 www.example.com/2008/jan/12/example-entry/ 的条目](http://www.example.com/2008/jan/12/example-entry/)

最终将得到一个 GUID，如

```
tag:example.com,2008-01-12:/2008/jan/12/example-entry/
```

这满足了订阅源 GUID 的所有要求。为了实现这一点，你只需在你的订阅源类上定义一个名为 `item_guid()` 的方法。同样，它接收一个对象作为参数：

```python
def item_guid(self, item):
    return "tag:%s,%s:%s" % (current_site.domain,
                             item.pub_date.strftime('%Y-%m-%d'),
                             item.get_absolute_url())
```

你可以添加到订阅源的最后一件事是每个项目的分类列表。这将帮助订阅源聚合器对你发布的项目进行分类。你可以通过定义一个名为 `item_categories` 的方法来实现这一点：

```python
def item_categories(self, item):
    return [c.title for c in item.categories.all()]
```

那么，一个完整的示例订阅源类看起来像这样：

```python
class LatestEntriesFeed(Feed):
    author_name = "Bob Smith"
    copyright = "http://%s/about/copyright/" % current_site.domain
    description = "Latest entries posted to %s" % current_site.name
    feed_type = Atom1Feed
    item_copyright = "http://%s/about/copyright/" % current_site.domain
    item_author_name = "Bob Smith"
    item_author_link = "http://%s/" % current_site.domain
    link = "*feeds*entries/"
    title = "%s: Latest entries" % current_site.name

    def items(self):
        return Entry.live.all()[:15]

    def item_pubdate(self, item):
        return item.pub_date

    def item_guid(self, item):
        return "tag:%s,%s:%s" % (current_site.domain,
                                 item.pub_date.strftime('%Y-%m-%d'),
                                 item.get_absolute_url())

    def item_categories(self, item):
        return [c.title for c in item.categories.all()]
```

现在你可以为这个订阅源设置一个 URL。转到 `cms` 项目目录中的 `urls.py` 文件，并添加两样东西。首先，在文件顶部附近（在 URL 模式列表之上），添加以下 import 语句和字典定义：

```python
from coltrane.feeds import LatestEntriesFeed

feeds = { 'entries': LatestEntriesFeed }
```

接下来，向 URL 列表添加一个新模式：

```python
(r'^feeds/(?P<url>.*)/$',
 'django.contrib.syndication.views.feed',
 { 'feed_dict': feeds }),
```

这将把任何以 `*feeds*` 开头的 URL 路由到 `django.contrib.syndication` 中的视图，该视图处理订阅源。你设置的字典将订阅源 slug（如 `entries`）映射到特定的订阅源类。

你需要做的最后一件事是创建两个模板。`django.contrib.syndication` 使用 Django 模板系统来渲染订阅源中每个项目的标题和主体，以便你可以决定如何呈现每种类型的项目。因此，转到你一直为这个项目保存模板的目录，并在其中创建一个名为 `feeds` 的新目录。在其中创建两个新文件，命名为 `entries_title.html` 和 `entries_description.html`。（要使用的名称来自订阅源 slug 的组合——在本例中是 `entries`——以及模板是用于项目的标题还是描述。）每个模板都可以访问两个变量：

• `obj`：这是订阅源中包含的特定项目。

• `site`：这是当前的 Site 对象，由 `Site.objects.get_current()` 返回。

因此，对于项目标题，你可以简单地使用每个条目的标题。在 `entries_title.html` 模板中，放置以下内容：

```html
{{ obj.title }}
```

对于描述，你将使用与你在上一章中设置的条目归档模板相同的技巧。如果 `excerpt_html` 字段有内容，则显示它；否则，显示 `body_html` 的前 50 个单词。所以在 `entries_description.html` 中，填写以下内容：

```html
{% if obj.excerpt_html %}
    {{ obj.excerpt_html|safe }}
{% else %}
    {{ obj.body_html|truncatewords_html:"50"|safe }}
{% endif %}
```

**144**

第 7 章 ■﻿ 完成博客

请记住，Django 的模板系统会自动转义 HTML 中的变量，所以你仍然需要使用 `safe` 过滤器。有了模板，你可以启动开发服务器并访问 URL `*feeds*entries/` 来查看博客中最新条目的订阅源。

此时，为最新链接编写一个订阅源应该很容易。尝试自己编写`LatestLinksFeed`类并正确设置它。（请记住，链接没有与之关联的分类，因此你应该省略`item_categories()`方法，或者重写它以返回标签列表。）本书附带的示例代码中有一个完整的示例，所以如果你迷路了，可以参考它（你可以在 Apress 网站的源代码/下载区域找到本章的代码示例，[网址为 www.apress.com](http://www.apress.com)）。

## 按分类生成条目：一个更复杂的订阅源示例

现在，你还希望提供分类订阅源，以便对一两个特定主题感兴趣的读者可以订阅只列出他们喜欢分类中的条目的订阅源。但这有点棘手，因为它提出了两个问题：

• 订阅源中的项目列表当然应该知道如何找出它正在查看的`Category`，并确保它只返回该分类中的条目。

• 几个元数据字段——订阅源的标题、链接等——将需要根据分类动态更改。

不过，Django 的`Feed`类提供了一种处理这个问题的方法。一个`Feed`子类可以定义一个名为`get_object()`的方法，该方法将接收一个参数，其中包含 URL 中位于你注册订阅源的 slug 之后的部分，作为一个列表。因此，例如，如果你注册了一个 slug 为`categories`的订阅源，并访问了 URL `feeds/categories/django/`，你的订阅源的`get_object()`将被传递一个包含单项列表`["django"]`的参数。从那里你可以查找分类。

让我们首先向你的`feeds.py`文件顶部的 import 语句中添加两个项目，使其现在看起来像这样：

```python
from django.core.exceptions import ObjectDoesNotExist
from django.utils.feedgenerator import Atom1Feed
from django.contrib.sites.models import Site
from django.contrib.syndication.feeds import Feed
from coltrane.models import Category, Entry
```

这使你可以访问`Category`模型，以及`ObjectDoesNotExist`，这是 Django 定义的一个异常类。如果有人试图访问一个不存在分类的订阅源的 URL，你可以使用它。（当你引发`ObjectDoesNotExist`时，Django 将返回一个 HTTP 404“File Not Found”响应。）

现在你可以开始编写你的订阅源类。因为它与现有的`LatestEntriesFeed`有很多相似之处，你将简单地继承它并更改需要更改的部分：

```python
class CategoryFeed(LatestEntriesFeed):
    def get_object(self, bits):
        if len(bits) != 1:
            raise ObjectDoesNotExist
        return Category.objects.get(slug__exact=bits[0])
```

这将要么引发`ObjectDoesNotExist`，要么返回你需要显示条目的`Category`。现在你可以通过定义接收`Category`对象作为参数的方法来设置订阅源的标题、描述和链接（Django 的订阅源系统足够智能，能够识别出在调用方法时需要传递该对象）：

```python
def title(self, obj):
    return "%s: Latest entries in category '%s'" % (current_site.name, obj.title)

def description(self, obj):
    return "%s: Latest entries in category '%s'" % (current_site.name, obj.title)

def link(self, obj):
    return obj.get_absolute_url()
```

### 订阅源上的“普通”属性与方法

通常，对于订阅源元数据的任何各种位——标题、描述和链接，以及订阅源中单个项目的元数据——你可以使用正确名称的普通属性对它们进行硬编码，或者通过定义该名称的方法来动态生成它们。对于像`CategoryFeed`这样需要通过其`get_object()`方法查找某个对象（在本例中是`Category`）的订阅源，你可以定义一个期望接收该对象的方法。

同样，有关你可以在订阅源上使用的不同字段的完整列表——每个字段都将像这样工作——请查阅`django.contrib.syndication`的完整文档，[网址为 www.djangoproject.com/documentation/syndication_feeds/。](http://www.djangoproject.com/documentation/syndication_feeds/)

你也可以更改`items()`方法。同样，Django 的订阅源系统足够智能，知道需要传递`Category`对象，并且会确保这一点：

```python
def items(self, obj):
    return obj.live_entry_set()[:15]
```

请记住，你在`Category`模型上定义了`live_entry_set()`方法，以便它只返回状态为“live”的条目。

就是这样。现在你的`feeds.py`文件应该看起来像这样：

```python
from django.core.exceptions import ObjectDoesNotExist
from django.utils.feedgenerator import Atom1Feed
from django.contrib.sites.models import Site
from django.contrib.syndication.feeds import Feed
from coltrane.models import Category, Entry

current_site = Site.objects.get_current()

class LatestEntriesFeed(Feed):
    author_name = "Bob Smith"
    copyright = "http://%s/about/copyright/" % current_site.domain
    description = "Latest entries posted to %s" % current_site.name
    feed_type = Atom1Feed
    item_copyright = "http://%s/about/copyright/" % current_site.domain
    item_author_name = "Bob Smith"
    item_author_link = "http://%s/" % current_site.domain
    link = "feeds/entries/"
    title = "%s: Latest entries" % current_site.name

    def items(self):
        return Entry.live.all()[:15]

    def item_pubdate(self, item):
        return item.pub_date

    def item_guid(self, item):
        return "tag:%s,%s:%s" % (current_site.domain,
                                 item.pub_date.strftime('%Y-%m-%d'),
                                 item.get_absolute_url())

    def item_categories(self, item):
        return [c.title for c in item.categories.all()]

class CategoryFeed(LatestEntriesFeed):
    def get_object(self, bits):
        if len(bits) != 1:
            raise ObjectDoesNotExist
        return Category.objects.get(slug__exact=bits[0])

    def title(self, obj):
        return "%s: Latest entries in category '%s'" % (current_site.name, obj.title)

    def description(self, obj):
        return "%s: Latest entries in category '%s'" % (current_site.name, obj.title)

    def link(self, obj):
        return obj.get_absolute_url()

    def items(self, obj):
```

return `obj.live_entry_set()[:15]`

# 第 7 章 ■ 完成博客

你可以通过更改项目 `urls.py` 文件中的 import 行来注册这个订阅源，从

```python
from coltrane.feeds import LatestEntriesFeed
```

改为

```python
from coltrane.feeds import CategoryFeed, LatestEntriesFeed
```

并通过向 `feeds` 字典添加一行。将其从

```python
feeds = { 'entries': LatestEntriesFeed }
```

改为

```python
feeds = { 'entries': LatestEntriesFeed,
          'categories': CategoryFeed }
```

最后，你需要设置模板 `feeds/categories_title.html` 和 `feeds/categories_description.html`。因为它们只是显示条目，请随意复制并粘贴你用于 `LatestEntriesFeed` 的两个模板的内容。

编写按标签显示条目或链接的订阅源类将遵循相同的模式。示例包含在你可以为本书下载的示例代码中，但我再次建议你在偷看它是如何完成之前自己尝试一下。

## 展望未来

至此，你已经实现了你为博客设定的所有功能。但更重要的是，你已经涵盖了 Django 中大量的领域：模型、视图、URL 路由、模板和自定义模板扩展、评论，以及 Django 的信号系统和聚合订阅源。你现在应该对使用 Django 以及编写那些——如果你从头开始开发而没有 Django 的帮助——会相当复杂的功能感到更加得心应手了。

所以，请给自己一点鼓励，因为你现在已经掌握了很多有用的 Django 知识。也花一些时间使用你开发的 weblog 应用程序。尝试思考一个你想要添加的功能，然后看看你是否能弄清楚如何添加它。

当你准备好了，下一章将开始一个全新的应用程序：一个具有一些有用社交功能的代码共享站点，它将突出 Django 用于用户提交内容的表单处理系统，并展示数据库 API 的一些高级用法。

# 第 8 章 一个社交代码共享站点

到目前为止，你一直在使用 Django 构建*内容管理*应用程序。在这类应用程序中，管理员登录到特殊界面并发布一些内容，之后系统公开显示该内容，而普通网站访问者几乎不与之交互。虽然这种应用程序涵盖了大量的常见 Web 开发任务，但它并没有涵盖所有内容，也不是 Django 能力的极限。

因此，对于你的第三个 Django 应用程序，我将向你展示如何构建一个用户驱动的应用程序，它具有更多的交互性和一些社交风格的功能——具体来说，是一个基于社区的、有用且可重用代码的仓库。

你可以在 [www.djangosnippets.org/](http://www.djangosnippets.org/) 找到一个此类代码共享站点的在线示例，它面向 Django 用户。在接下来的几章中，你将看到如何构建一个类似的应用程序，你可以在任何时候需要多个用户彼此共享代码片段的地方部署它。

## 编译功能清单

与 weblog 应用程序一样，你应该做的第一件事是粗略了解你想要包含的功能。使用此功能列表作为起点：

• 带有完整功能描述的代码片段

• 按编程语言分类，并对渲染的代码进行完整的语言感知语法高亮

• 一个书签功能，以便用户可以轻松返回并找到他们最喜欢的片段

• 一个评分功能，让用户指示某段代码对他们是否有用

• 用于组织片段和查找相关代码片段的标签

• 按总体评分和书签次数排列的最受欢迎片段列表

• 最活跃作者（提交最多片段的用户）列表

为了保持以著名爵士音乐家命名应用程序的传统，我将把这个应用程序称为 `cab`，以纪念歌手/乐队领队 Cab Calloway。Calloway 以其拟声吟唱（scat singing）技巧而闻名——用有时无意义的单词的短音节演唱——这似乎非常适合一个专注于大量短代码片段的应用程序。

## 设置应用程序

再次，你需要创建一个新的 Python 模块来保存应用程序代码。它应该直接位于 Python 导入路径上，与你为 weblog 构建的 `coltrane` 应用程序位于同一目录中。既然你知道如何手动执行此操作，让我们走一条捷径。进入你想要创建应用程序的目录并输入：

```
django-admin.py startapp cab
```

请记住，在某些系统上，你需要输入 `django-admin.py` 命令的完整路径。

以前，你只在特定项目的上下文中遇到过 `startapp`，它在项目目录内创建了一个新的应用程序目录。然而，它对于创建独立的应用程序模块也非常适用，并且它消除了开始一个新应用程序时的一些繁琐工作。使用 `django-admin.py startapp` 命令会创建一个名为 `cab` 的新目录，并用一个空的 `_*init*_.py` 文件以及一个新的 Django 应用程序的基本 `models.py` 和 `views.py` 文件填充它。

随着时间的推移，你最终会用包含多个文件的 `views` 模块替换 `views.py` 文件，但对于更简单的应用程序，这种设置就是你所需要的全部。

在进一步操作之前，你需要设置另一件事。对于代码片段的语法高亮，你将使用一个名为 `pygments` 的 Python 库。其官方网站位于 [http://pygments.org/](http://pygments.org/)，那里有文档和交互式示例，但要下载它，请访问 [`pypi.python.org/pypi/Pygments`](http://pypi.python.org/pypi/Pygments)，这是 Python 包索引中 `pygments` 项目的页面（以前称为，有时仍被称为 Python Cheese Shop，以纪念一个著名的 Monty Python 喜剧小品）。

Python 包索引对于 Python 程序员来说是一个极其有用的资源。目前它跟踪了超过 6000 个用 Python 编写的第三方库和应用程序，全部进行了分类，并且有完整的发布历史。任何时候你发现自己在想 Python 是否有你需要的库时，你应该尝试在那里搜索——很可能已经有人至少编写了你所需的部分代码，并将其列在索引中。

在我写这篇文章时，`pygments` 的当前版本是 1.0，因此你应该能够下载一个名为 `Pygments-1.0.tar.gz` 的包。下载包后，打开它；在大多数操作系统上，你只需双击文件即可。这会创建一个名为 `Pygments-1.0` 的目录。在命令行上，进入该目录并输入：

```
python setup.py install
```

这会将 `pygments` 库安装到你的计算机上。完成后，你应该能够启动一个 Python 解释器并输入 `import pygments` 而不会看到任何错误。

## 构建初始模型

现在你已经设置好了应用程序模块并安装了 `pygments` 库，你可以开始构建你的模型了。逻辑上，你会想要一个模型来表示代码片段；让我们将这个模型称为 `Snippet`。你还会想要一个模型来表示特定代码片段所使用的语言。我们将该模型称为 `Language`。这将使存储一些额外的元数据、处理语法高亮以及按语言排序片段变得容易得多。我将首先介绍 Language 模型。

### Language 模型

打开 `cab` 目录中的 `models.py` 文件。`django-admin.py` 脚本已经填写了一个导入 Django 模型类的 import 语句，因此你可以立即开始工作。从代表不同编程语言的 `Language` 模型开始。它需要五个字段：

• 语言的名称

• 一个唯一的 slug，用于在 URL 中标识它

• 一个语言代码，`pygments` 可以使用它来加载适当的语法高亮模块

• 提供此语言片段下载时使用的文件扩展名

• 发送此语言片段文件时使用的 MIME 类型

基于你已经了解的 Django 模型系统，这很容易设置：

```python
class Language(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    language_code = models.CharField(max_length=50)
    mime_type = models.CharField(max_length=100)
```

因为进入这些字段的值（都是字符串）不会很长，所以我将字段长度保持得相当短。

现在，语言最合理的排序是按名称字母顺序，因此你可以添加它并设置 Language 的字符串表示为其名称：

```python
class Meta:
    ordering = ['name']

def _*unicode*_(self):
    return self.name
```

你还可以定义一个`get_absolute_url()`方法。即使你还没有设置任何视图或URL，继续使用`permalink`装饰器编写它，这样它会在时机成熟时执行反向URL查找。当你编写URL时，对应于特定`Language`的URL模式的名称将是`cab_language_detail`，并且它将接受`Language`的slug作为参数：

```python
def get_absolute_url(self):
    return ('cab_language_detail', (), { 'slug': self.slug })

get_absolute_url = models.permalink(get_absolute_url)
```

你还需要在`Language`模型上再添加一个方法来帮助`pygments`进行语法高亮。`pygments`通过使用一种称为*词法分析器*的专用代码片段来读取一段文本，该代码片段知道文本所编写的特定编程语言的规则。`pygments`下载包含大量语言的词法分析器，每种语言都由一个代码名称标识，并且`pygments`包含一个函数，给定语言的代码名称，返回该语言的词法分析器。

**说明：URL模式命名**

从技术上讲，Django对URL模式名称的唯一要求是它必须是一个字符串，并且在给定的项目中必须是唯一的。然而，作为一个通用约定，我喜欢让我的URL名称遵循一个基于应用程序名称、涉及的模型名称以及视图将采取的操作的可预测模式。因此，`cab`应用程序中`Language`的详细视图是`cab_language_detail`，而添加`Snippet`的视图，例如，是`cab_snippet_add`。

虽然你不必这样做，但我发现这对其他需要阅读代码的人有很大帮助，有时甚至对我自己也有帮助，当我回顾一段我最近没有处理过的自己的代码时。

让我们向`Language`模型添加一个方法，该方法使用该函数返回给定语言的适当词法分析器。你想要的函数是`pygments.lexers.get_lexer_by_name()`，这意味着你需要在`models.py`文件的顶部添加一个新的import语句：

```python
from pygments import lexers
```

然后你可以编写该方法：

```python
def get_lexer(self):
    return lexers.get_lexer_by_name(self.language_code)
```

现在`Language`模型完成了，你的`models.py`文件看起来像这样：

```python
from django.db import models
from pygments import lexers

class Language(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    language_code = models.CharField(max_length=50)
    mime_type = models.CharField(max_length=100)

    class Meta:
        ordering = ['name']

    def __unicode__(self):
        return self.name

    def get_absolute_url(self):
        return ('cab_language_detail', (), { 'slug': self.slug })

    get_absolute_url = models.permalink(get_absolute_url)

    def get_lexer(self):
        return lexers.get_lexer_by_name(self.language_code)
```

**Snippet模型**

现在你可以编写代表代码片段的类：`Snippet`。它需要有几个字段：

• 标题和描述。你将设置描述，使其有两个字段：一个用于存储原始输入，一个用于存储HTML版本。这类似于你在weblog中为`Entry`模型的`excerpt`和`body`字段设置的方式。

• 一个指向片段所用`Language`的外键。

• 一个指向Django的`User`模型的外键，代表片段的作者。

• 一个标签列表，你将使用你在weblog应用程序中看到的`TagField`。

• 实际的代码，同样，你将存储为两个字段，以便你可以将渲染的、语法高亮的HTML版本与原始输入分开保存。

• 一些元数据，包括片段首次发布的日期和时间，以及最后更新的日期和时间。

首先，你需要导入你之前使用过的`TagField`：

```python
from tagging.fields import TagField
```

你还需要Django的`User`模型：

```python
from django.contrib.auth.models import User
```

然后你可以构建基本字段：

```python
class Snippet(models.Model):
    title = models.CharField(max_length=255)
    language = models.ForeignKey(Language)
    author = models.ForeignKey(User)
    description = models.TextField()
    description_html = models.TextField(editable=False)
    code = models.TextField()
    highlighted_code = models.TextField(editable=False)
    tags = TagField()
    pub_date = models.DateTimeField(editable=False)
    updated_date = models.DateTimeField(editable=False)
```

请注意，你已经将其中几个字段标记为不可编辑。它们将由你稍后将编写的自定义`save()`方法自动填充。

片段的逻辑排序是按`pub_date`字段的降序。你还需要给`Snippet`模型一个字符串表示（它将使用片段的标题）：

```python
class Meta:
    ordering = ['-pub_date']

def __unicode__(self):
    return self.title
```

在编写`save()`方法之前，继续添加一个知道如何应用语法高亮的方法。为此，你需要来自`pygments`的另外两个项目：`formatters`模块，它知道如何以各种格式输出高亮代码；以及`highlight()`函数，它将所有内容组合在一起以产生高亮输出。因此，将import行从

```python
from pygments import lexers
```

改为

```python
from pygments import formatters, highlight, lexers
```

`pygments`的`highlight()`函数接受三个参数：要高亮的代码、要使用的词法分析器以及生成输出的格式化程序。代码来自`Snippet`模型上的`code`字段，词法分析器来自你在`Language`模型上定义的`get_lexer()`方法。然后只需使用`pygments`内置的HTML格式化程序作为输出格式化程序：

```python
def highlight(self):
    return highlight(self.code,
                     self.language.get_lexer(),
                     formatters.HtmlFormatter(linenos=True))
```

传递给格式化程序的`linenos=True`参数告诉`pygments`生成带有行号的输出，以便更容易阅读代码和识别特定行。

**说明：为什么不直接在save()中高亮？**

编写这样一个简短的方法似乎很奇怪，因为你可以直接将语法高亮代码放入模型的`save()`方法中。然而，将这样的事情分解成单独的方法通常是一个好主意。这样做意味着你可以在不保存`Snippet`的情况下高亮它，并且它还减少了对特定语法高亮方法的耦合。例如，如果你以后想切换到不同的语法高亮系统，你只需要重写这一个方法，而不是可能追踪到每个使用语法高亮的地方并全部更改它们。

在编写`save()`方法之前，继续导入Python的`markdown`模块，并使用它来生成描述的HTML版本：

```python
from markdown import markdown
```

你还需要Python的`datetime`模块：

```python
import datetime
```

现在你可以编写`save()`方法，它需要执行以下操作：

• 将纯文本描述转换为HTML，并将其存储在`description_html`字段中。

• 执行语法高亮，并将生成的 HTML 存储在 `highlighted_code` 字段中。

第 8 章 ■ 一个社交代码共享站点

**155**

• 如果这是片段第一次被保存，则将 `pub_date` 设置为当前日期和时间。

• 每当片段被保存时，将 `updated_date` 设置为当前日期和时间。

以下是代码：

```python
def save(self, force_insert=False, force_update=False):
    if not self.id:
        self.pub_date = datetime.datetime.now()
    self.updated_date = datetime.datetime.now()
    self.description_html = markdown(self.description)
    self.highlighted_code = self.highlight()
    super(Snippet, self).save(force_insert, force_update)
```

最后，添加一个 `get_absolute_url()` 方法。显示特定 `Snippet` 的视图称为 `cab_snippet_detail`，它接受 `Snippet` 的 `id` 作为参数：

```python
def get_absolute_url(self):
    return ('cab_snippet_detail', (), { 'object_id': self.id })

get_absolute_url = models.permalink(get_absolute_url)
```

完成的模型看起来像这样：

```python
class Snippet(models.Model):
    title = models.CharField(max_length=255)
    language = models.ForeignKey(Language)
    author = models.ForeignKey(User)
    description = models.TextField()
    description_html = models.TextField(editable=False)
    code = models.TextField()
    highlighted_code = models.TextField(editable=False)
    tags = TagField()
    pub_date = models.DateTimeField(editable=False)
    updated_date = models.DateTimeField(editable=False)

    class Meta:
        ordering = ['-pub_date']

    def __unicode__(self):
        return self.title

    def save(self, force_insert=False, force_update=False):
        if not self.id:
            self.pub_date = datetime.datetime.now()
        self.updated_date = datetime.datetime.now()
        self.description_html = markdown(self.description)
        self.highlighted_code = self.highlight()
        super(Snippet, self).save(force_insert, force_update)

    def get_absolute_url(self):
        return ('cab_snippet_detail', (), { 'object_id': self.id })

    get_absolute_url = models.permalink(get_absolute_url)

    def highlight(self):
        return highlight(self.code,
                         self.language.get_lexer(),
                         formatters.HtmlFormatter(linenos=True))
```

**156**

第 8 章 ■ 一个社交代码共享站点

这处理了应用程序的核心——按语言组织的代码片段——所以现在你可以暂停一下，开始编写一些初始视图，以了解事情会是什么样子。

继续创建一个 `admin.py` 文件，并为这些模型设置一个基本的管理界面，以便你可以开始使用它与应用程序进行交互。

**测试应用程序**

当你构建这些视图和 `cab` 代码共享应用程序的其余部分时，我将假设你已经设置了一个带有数据库和模板目录的 Django 项目。如果你愿意，你可以继续使用你为前两个应用程序使用的现有项目。然而，这个应用程序与简单的 CMS 或 weblog 并没有真正的关系，所以如果你现在想开始一个新项目来使用这个应用程序，请随意。无论哪种情况，你都需要做三件事：

**1. 将 `cab` 添加到你将用于测试和使用此应用程序的项目的 `INSTALLED_APPS` 列表中**：如果你正在开始一个新项目，你还需要将 `django.contrib.admin` 和 `tagging` 添加到列表中。

**2. 运行 `manage.py syncdb` 来安装你到目前为止编写的模型**：稍后，当你编写其余模型时，你可以再次运行它来安装它们。`syncdb` 命令知道如何找出哪些模型已经安装，并且只设置新的模型。

**3. 使用管理界面创建一些 `Language` 对象并填写一些 `Snippet`**：有关 `pygments` 支持的语言列表以及词法分析器的语言代码，请阅读 `pygments` 的在线词法分析器文档，网址为 http://pygments.org/docs/lexers/。

在下一章中，你将看到如何设置面向公众的视图，让普通用户无需使用管理界面即可提交片段。

**为 Snippets 和 Languages 构建初始视图**

在编写 weblog 应用程序时，你严重依赖 Django 的通用视图来提供基于日期的归档以及条目和链接的详细视图。对于这个应用程序，使用基于日期的浏览没有太大意义，但你当然可以从非基于日期的通用视图中受益。

第 8 章 ■ 一个社交代码共享站点

**157**

在 `cab` 目录中，创建一个名为 `urls` 的新目录，并在其中创建三个文件：

• `__init__.py`，将此目录标记为 Python 模块

• `snippets.py`，它将包含面向片段的视图的 URL

• `languages.py`，它将包含面向语言的视图的 URL

就像你对 weblog 的 URL 所做的那样，你将把这个应用程序的每组 URL 保存在自己的文件中。这意味着你将在 `cab/urls` 中有几个文件，但灵活性和可重用性的好处是值得的。

在 `urls/snippets.py` 中，填写以下代码：

```python
from django.conf.urls.defaults import *
from django.views.generic.list_detail import object_list, object_detail
from cab.models import Snippet

snippet_info = { 'queryset': Snippet.objects.all() }

urlpatterns = patterns('',
    url(r'^$',
        object_list,
        dict(snippet_info, paginate_by=20),
        name='cab_snippet_list'),
    url(r'^(?P<object_id>\d+)/$',
        object_detail,
        snippet_info,
        name='cab_snippet_detail'),
)
```

这设置了两件事：

• **一个片段列表，按发布顺序排列**：请注意你在这里传递的额外参数——`paginate_by`。这告诉通用视图你希望它一次只显示 20 个片段。你稍后将看到如何在模板中使用这种分页。

• **单个 `Snippet` 对象的详细视图**：这仅仅是 `object_detail` 通用视图。

你应该能够很容易地为此设置模板。列表模板得到一个名为 `{{ object_list }}` 的变量，它是一个 `Snippet` 实例的列表，而详细模板得到一个名为 `{{ object }}` 的变量，它是一个特定的 `Snippet`。通用视图查找 `cab/snippet_list.html` 和 `cab/snippet_detail.html` 模板。

唯一棘手的事情是处理列表视图中片段的分页。模板一次只获取 20 个片段，因此你需要显示“下一页”和“上一页”链接，让用户浏览它们。

**158**

第 8 章 ■ 一个社交代码共享站点

为了处理这个问题，通用视图提供了两个额外的变量：

`paginator`：这是`django.core.paginator.Paginator`的一个实例。它知道总共有多少页片段以及涉及的总片段数。

`page_obj`：这是`django.core.paginator.Page`的一个实例。它知道自己的页码，以及是否有下一页或上一页。

在`snippet_list.html`模板中，你可以使用类似这样的东西：

```
<p>{{ page }};

{% if page.has_previous %}

<a href="?page={{ page.previous_page_number }}">Previous page</a> {% endif %}

{% if page.has_next_page %}

<a href="?page={{ page.next_page_number }}">Next page</a>

{% endif %}</p>
```

你可以在本书提供的源代码中找到完整的示例（可从 Apress 网站下载）。

`object_list`通用视图知道在 URL 的查询字符串中查找`page`变量，并相应地调整它显示的片段。同时，`Page`对象知道如何智能地打印自身；在模板中，`{{ page }}`显示类似“Page 2 of 6”的内容。

要设置这些视图，在你的项目根`urls.py`文件中添加一个像这样的模式：

```
(r'^snippets/', include('cab.urls.snippets')),
```

## pygments 语法高亮的 CSS

你会注意到在 Snippet 详细视图中，代码示例实际上并没有以任何方式显示为高亮。这是因为`pygments`默认情况下只是生成带有一些类名的 HTML，以标记诸如语言关键字之类的东西。它期望你使用样式表来适当地更改呈现。

为了快速开始为高亮代码设置样式，请查看`pygments`在线演示中的一些示例，[网址为 http://pygments.org/demo/。`pygments`自带了几种内置样式，一旦你找到你喜欢的一种，你可以让它输出适当的 CSS。然后你可以将其保存到一个文件中，并将其用作你的样式表。](http://pygments.org/demo/)

以下是一个简单的示例，说明如何从`pygments`样式获取适当的 CSS 信息。这假设你已经创建了一个`pygments.css`文件，你将把样式写入其中，并且你决定喜欢“murphy”样式。打开一个 Python 解释器并输入：

```
>>> from pygments import formatters, styles

>>> style = styles.get_style_by_name('murphy')

>>> formatter = formatters.HtmlFormatter(style=style)

>>> outfile = open('pygments.css', 'w')

>>> outfile.write(formatter.get_style_defs())

>>> outfile.close()
```

`pygments.css`文件现在包含“murphy”样式的 CSS 样式规则列表。如果你愿意，可以稍微调整它们。如果你知道高亮块只会出现在某些页面元素内部，你也可以让`pygments`自动向其使用的 CSS 选择器添加更具体的信息。有关`get_style_defs()`方法如何工作的完整详细信息，请查阅`pygments`的`HtmlFormatter`类文档。

## 语言的视图

为了显示已提交片段的语言列表，你可以再次使用`object_list`通用视图。然而，显示特定 Language 的片段列表将需要一些代码。你需要编写一个通用视图的包装器，就像你在第 5 章中显示特定分类中的条目列表时所做的那样。

继续删除`cab`应用程序目录中的`views.py`文件，并创建一个`views`目录。在其中，放置这两个文件：

• `_*init*_.py`

• `languages.py`

`languages.py`是你将放置这个应用程序的第一个手写视图的地方。

在`views/languages.py`中，添加以下代码来设置通用视图的包装器：

```
from django.shortcuts import get_object_or_404

from django.views.generic.list_detail import object_list

from cab.models import Language

def language_detail(request, slug):

    language = get_object_or_404(Language, slug=slug)

    return object_list(request,

        queryset=language.snippet_set.all(),

        paginate_by=20,

        template_name='cab/language_detail.html',

        extra_context={ 'language': language })
```

这将返回特定语言的分页片段列表。现在你可以转到`urls/languages.py`并填写几个 URL 模式：

```
from django.conf.urls.defaults import *

from django.views.generic.list_detail import object_list

from cab.models import Language

from cab.views.languages import language_detail

language_info = { 'queryset': Language.objects.all(),

    'paginate_by': 20 }

urlpatterns = patterns('',

    url(r'^$',

        object_list,

        language_info,

        name='cab_language_list'),

    url(r'^(?P<slug>[-\w]+)/$',

        language_detail,

        name='cab_language_detail'),

)
```

同样，你应该能够轻松地设置一些基本模板来处理这些视图。模板名称是`cab/language_list.html`和`cab/language_detail.html`。

要查看这些视图的实际效果，请在项目的根`urls.py`文件中添加一行类似这样的内容：

```
(r'^languages/', include('cab.urls.languages')),
```

## 一个高级视图：Top Authors

因为应用程序的任何用户都将被允许提交代码片段，所以你会想要一种方法来显示提交了最多片段的用户的姓名。让我们编写一个名为`top_authors`的视图来处理这个问题。

在`cab/views`目录中，创建一个名为`popular.py`的新文件。你将使用这个文件来存放这个`top_authors`视图，以及稍后你将编写的其他一些视图，用于列出评分最高和书签最多的片段。

从`popular.py`文件开始，添加几个导入：

```
from django.contrib.auth.models import User

from django.views.generic.list_detail import object_list
```

在这里导入一个通用视图可能看起来有点奇怪，因为很难看出你能如何为这样的查询使用一个。事实上，即使你一直在阅读 Django 数据库 API 文档，也可能不清楚如何执行这个查询。所以首先，让我们考虑一下这个查询将如何工作。

Django 的数据库 API 允许你指定的不仅仅是返回模型实例的查询；你还可以编写利用数据库底层对更高级功能支持的查询。在这种情况下，你想要使用所谓的“聚合”查询，它计算诸如满足某些条件的数据库行数、行集合的平均值等。

Django 提供了许多内置的聚合过滤器，但你在这里想要的是`django.db.models.Count`，它允许你编写一个考虑特定作者已发布片段数量的查询。首先，你需要导入它：

```
from django.db.models import Count
```

然后你可以编写一个像这样的查询：

```
User.objects.annotate(score=Count('snippet')).order_by('score')
```

`annotate`方法告诉 Django 向此查询返回的每个 User 添加一个额外的属性：该属性将被命名为`score`，并且它将包含该用户发布的片段数量。`order_by`方法告诉 Django 如何对查询结果进行排序，并且它接收`score`作为参数。结果将是一个按发布片段数量从多到少排列的用户列表。

因为这是一个 Django QuerySet，你可以将其传递给 `object_list` 视图：

```python
def top_authors(request):
    top_authors_qs = User.objects.annotate(score=Count('snippet')).order_by('score')
    return object_list(request, queryset=top_authors_qs,
                       template_name='cab/top_authors.html',
                       paginate_by=20)
```

你最终将得到一个按片段数量排序的分页用户列表。然后你可以为它连接一个 URL。让我们在 `urls` 目录中添加一个新文件 `popular.py`，并将其用于所有这些顶级视图。在其中，放置以下内容：

```python
from django.conf.urls.defaults import *
from cab.views import popular

urlpatterns = patterns('',
    url(r'^authors/$',
        popular.top_authors,
        name='cab_top_authors'),
)
```

再次，你可以在项目的根 `urls.py` 文件中连接它：

```python
(r'^popular/', include('cab.urls.popular')),
```

在你创建了 `cab/top_authors.html` 模板之后，你将看到一些结果。当然，现在结果不会那么令人印象深刻，因为应用程序只有一个用户——你。然而，当在拥有多个用户的站点上实时部署时，`top_authors` 视图将是一个很好的功能。

## 改进 Top Authors 视图

你可以通过将 top-authors 查询封装在一种可重用的方式中，使这个功能变得更好。现在，它有点冗长，如果你以后需要重用，你不会想一遍又一遍地输入它。

让我们为 `Snippet` 模型编写一个自定义管理器，并将 top-authors 查询作为管理器上的一个方法。因为你最终会为这个应用程序编写几个自定义管理器，让我们继续在 `cab` 目录中创建一个 `managers.py` 文件。然后，在其中放置以下代码：

```python
from django.db import models
from django.contrib.auth.models import User
from django.db.models import Count

class SnippetManager(models.Manager):
    def top_authors(self):
        return User.objects.annotate(score=Count('snippet')).order_by('score')
```

在 `cab/models.py` 中，在顶部添加一个新的 import 语句：

```python
from cab import managers
```

在 `Snippet` 模型的定义中，添加自定义管理器：

```python
objects = managers.SnippetManager()
```

现在你可以像这样重写 `top_authors` 视图：

```python
from django.views.generic.list_detail import object_list
from cab.models import Snippet

def top_authors(request):
    return object_list(request, queryset=Snippet.objects.top_authors(),
                       template_name='cab/top_authors.html',
                       paginate_by=20)
```

这样好多了。

## 添加一个 top_languages 视图

在添加这些功能的同时，继续添加通过一个名为 `top_languages` 的视图显示最流行语言的能力。这将涉及一个类似于 `top_authors` 视图的查询，所以现在编写它很容易。

不过，一个重要的设计决策是，将执行此查询的方法放在哪里。你可以将其放在 `SnippetManager` 上，甚至可能将 `top_authors()` 方法重写为 `top_objects()` 方法。这个新方法可以根据接收到的参数返回顶级作者、顶级语言，或者——稍后当你为它们构建模型时——书签最多或评分最高的片段。这将减少你必须编写执行此类查询的方法的次数。然而，这种方法的一个缺点是，从逻辑上讲，顶级语言列表并不“属于” `Snippet` 模型；它属于 `Language` 模型。因为为应用程序的用户提供一个逻辑 API 比懒得编写代码更好，所以继续给 `Language` 一个自定义管理器，并将这个查询放在那里。

在 `cab/managers.py` 中，添加以下内容：

```python
class LanguageManager(models.Manager):
    def top_languages(self):
        return self.annotate(score=Count('snippet')).order_by('score')
```

在 `cab/models.py` 中，你可以在 `Language` 模型的定义中添加管理器：

```python
objects = managers.LanguageManager()
```

在 `cab/views/popular.py` 中，你可以将 import 语句从

```python
from cab.models import Snippet
```

改为

```python
from cab.models import Language, Snippet
```

编写这个视图：

```python
def top_languages(request):
    return object_list(request,
                       queryset=Language.objects.top_languages(),
                       template_name='cab/top_languages.html',
                       paginate_by=20)
```

并将 `cab/urls/popular.py` 更改为以下内容：

```python
from django.conf.urls.defaults import *
from cab.views import popular

urlpatterns = patterns('',
    url(r'^authors/$',
        popular.top_authors,
        name='cab_top_authors'),
    url(r'^languages/$',
        popular.top_languages,
        name='cab_top_languages'),
)
```

现在你可以创建 `cab/top_languages.html` 模板，并添加一些不同语言的片段来查看结果的变化。

## 展望未来

现在你已经有了这个代码共享应用程序的核心，你将在下一章中学习实现一些用户交互。一方面，你将了解 Django 的表单处理系统，这样你就可以看到如何让用户无需通过管理界面即可提交片段。

如果你在进入表单处理之前想要一点挑战，尝试编写一个视图，按使用它们的片段数量排序显示标签。查看标签应用程序以了解标签是如何工作的，并查阅 Django 的 contenttypes 框架文档 [(www.djangoproject.com/documentation/contenttypes/)](http://www.djangoproject.com/documentation/contenttypes/) 以了解标签使用的通用关系。如果你遇到困难，可以在本书附带的源代码中找到工作示例（从 Apress 网站的源代码/下载区域下载，[网址为 www.apress.com）。](http://www.apress.com)

# 第 9 章 代码共享应用程序中的表单处理

**到**目前为止，你所有的 Django 应用程序——除了 weblog 的评论系统——都完全专注于这样的系统：站点工作人员中受信任的成员通过 Django 的管理界面输入内容，而不是专注于让普通用户提交内容以显示的交互式功能。然而，对于这个新应用程序，你需要一种允许用户提交他们的代码片段的方法。你还需要确保他们的提交格式与你设置的数据模型兼容。

幸运的是，Django 将通过一个简单但强大的系统来显示和处理基于 Web 的表单，使这变得相当容易。在本章中，你将全面了解 Django 的表单处理系统，并使用它来构建人们将用来提交和编辑其代码示例的表单。

## Django 表单系统简要介绍

Django 的表单处理代码，位于模块 `django.forms` 中，提供了三个关键组件，它们共同涵盖了构建、显示和处理表单的各个方面：

• 一组*字段*类，类似于 Django 数据模型可用的字段类型，代表特定类型的数据并知道如何验证该数据

• 一组*小部件*类，它们知道如何渲染各种类型的 HTML 表单控件（文本输入、复选框等），并从 HTTP 表单提交中读出相应的数据

• 一个 `Form` 类，它将这些概念联系在一起，并为定义要收集的数据和高级验证规则提供了一个统一的接口

## 一个简单的例子

为了了解这是如何工作的，让我们看一个简单但常见的需求：用户注册。

**说明：这段代码放在哪里？**

这段特定的代码在逻辑上不属于你正在开发的 `cab` 应用程序，如果你以后确实开发了处理用户注册的代码，最好将该代码放在它自己的独立应用程序中。

不过，现在，不用担心将这些代码保存到 Python 文件中。它只是一个有用的示例，尽可能多地展示了 Django 表单处理系统的各个部分。

然而，如果你以后确实需要实现一个用户注册系统，请随意参考这段代码并根据你的需要进行调整。

基本注册需要一个注册表单，收集三条数据：

• 用户名

• 与新帐户关联的电子邮件地址

• 用户将用于登录的密码

此外，你会想要做一些自定义验证工作：

• 你会想要确保用户名尚未被使用，因为你不能有两个同名的用户。

• 显示两个密码字段并让用户输入两次相同的密码总是一个好主意。这将捕获拼写错误，并为确保新用户获得他们期望的密码提供一点额外的安全性。

从逻辑上讲，这相当于一个包含四个字段的 HTML `<form>` 元素：一个用于用户名，一个用于电子邮件地址，两个用于处理重复的密码。以下是你可能开始构建表单的方式：

```python
from django import forms

class SignupForm(forms.Form):
    username = forms.CharField(max_length=30)
    email = forms.EmailField()
    password1 = forms.CharField(max_length=30)
    password2 = forms.CharField(max_length=30)
```

除了使用来自 `django.forms` 而不是 `django.db.models` 的类之外，这开始看起来类似于你在 Django 中定义模型类的方式：只需继承适当的基类并添加适当的字段。

但代码并不完美。HTML 提供了一种特殊的表单输入类型来处理密码——`<input type="password">`——这将是渲染密码字段的更合适的方式。你可以通过稍微更改这两个字段来实现此输入类型：

```python
password1 = forms.CharField(max_length=30,
                            widget=forms.PasswordInput())
password2 = forms.CharField(max_length=30,
                            widget=forms.PasswordInput())
```

`PasswordInput` 小部件将自身渲染为 `<input type="password">`，这正是你想要的。这也展示了 Django 表单系统分离数据验证（由字段处理）和表单呈现（由小部件处理）方式的一个主要优势。遇到这样的情况相当常见：你有一个单一的底层验证规则，需要与多个字段一起工作，这些字段都变成不同类型的 HTML 输入。这种分离使其变得容易：你可以重用单个字段类型，只需更改小部件。

同时，让我们再做一次更改：

```python
password1 = forms.CharField(max_length=30,
                            widget=forms.PasswordInput(render_value=False))
password2 = forms.CharField(max_length=30,
                            widget=forms.PasswordInput(render_value=False))
```

传递给 `PasswordInput` 的 `render_value` 参数告诉它，即使它有一些数据，也不应该显示它。用户在输入密码时犯的错误应该完全清除该字段，以确保用户下次正确输入。

## 验证用户名

到目前为止，你指定的字段都有一些与之关联的隐式验证规则。用户名字段和两个密码字段都指定了最大长度，而 `EmailField` 将确认其输入看起来像一个电子邮件地址（通过应用正则表达式）。但你还需要确保用户名尚未被使用，因此你需要为用户名字段定义一些自定义验证。

你可以通过在表单上定义一个名为 `clean_username()` 的方法来实现这一点。在验证过程中，Django 的表单系统会自动查找任何名称以 `clean_` 开头并以表单字段名称结尾的方法，然后在字段的内置验证规则被应用后调用它。

以下是 `clean_username()` 方法的样子（假设 Django 用户模型已经使用 `from django.contrib.auth.models import User` 导入）：

```python
def clean_username(self):
    try:
        User.objects.get(username=self.cleaned_data['username'])
    except User.DoesNotExist:
        return self.cleaned_data['username']
    raise forms.ValidationError("This username is already in use. Please choose another.")
```

这段代码在几行中包含了大量信息。首先，只有在用户名字段已经满足其内置要求（包含少于 30 个字符的文本）时，才会调用此方法。在这种情况下，为用户名字段提交的值位于 `self.cleaned_data['username']` 中。属性 `cleaned_data` 是一个字典，包含任何已经通过验证的提交数据。

你查询一个用户名与提交给用户名字段的值完全匹配的用户。如果没有这样的用户，Django 将引发异常 `User.DoesNotExist`。这个异常告诉你用户名未被使用，因此你知道用户名字段的值是有效的。在这种情况下，你只需返回该值。

如果存在一个具有提交用户名的用户，你将引发异常 `ValidationError`。Django 的表单处理代码将捕获此异常并将其转换为你可以显示的错误消息。（你稍后将看到如何做到这一点，当你查看显示此表单的模板时。）

## 验证密码

验证密码有点棘手，因为它涉及同时查看两个字段并确保它们匹配。你可以通过为一个字段定义一个方法并让它查看另一个字段来实现这一点：

```python
def clean_password2(self):
    if self.cleaned_data['password1'] != self.cleaned_data['password2']:
        raise forms.ValidationError("You must type the same password each time")
    return self.cleaned_data['password2']
```

但有一种更好的方法可以做到这一点。Django 允许你定义一个验证方法——简单地称为 `clean()`——它适用于整个表单。以下是你如何编写它：

```python
def clean(self):
    if 'password1' in self.cleaned_data and 'password2' in self.cleaned_data:
        if self.cleaned_data['password1'] != self.cleaned_data['password2']:
            raise forms.ValidationError("You must type the same password each time")
    return self.cleaned_data
```

请注意，在这种情况下，你手动检查 `cleaned_data` 中是否有两个密码字段的值。如果在单个字段验证期间引发了任何错误，`cleaned_data` 将为空。因此，在引用你期望在其中找到的任何内容之前，你需要检查这一点。

**说明：表单字段默认是必需的**

Django 表单系统中内置的所有字段类型默认都是必需的，因此不能留空。如果两个密码字段中的任何一个留空，Django 会在调用 `clean()` 方法之前引发 `ValidationError`，因此你不需要引发额外的错误来要求一个值。

要将表单字段标记为可选，请向其传递关键字参数 `required=False`。

## 创建新用户

此时，你可以停止编写表单代码，并转向处理表单的视图。你可以编写视图，使其创建并保存新的 `User` 对象。但是，如果你以后需要在其他视图中重用此表单，你将不得不一遍又一遍地编写该代码。因此，最好在表单本身上编写一个知道如何处理有效数据的方法。因为该方法正在将一个新的 `User` 对象保存到数据库，让我们将其称为 `save()`。

**说明：`save()` 不仅仅用于数据库**

大多数情况下，表单用于创建和更新模型对象，在这种情况下，`save()` 是自然的选择。但表单可以用于其他目的（例如，联系表单可能会发送电子邮件消息而不是保存对象）。

Django 社区中的通用约定是，任何时候一个表单类有一个“知道”如何处理有效数据的方法，该方法都应该被称为 `save()`，即使它不将任何数据保存到你的数据库。给这种类型的方法一个一致且可识别的名称的好处，超过了它可能引起的任何初始混淆。

在 `save()` 方法中，你需要从提交给你的表单的用户名、电子邮件和密码创建一个 User 对象。假设你已经导入了 User 模型，你可以像这样做到这一点：

```python
def save(self):
    new_user = User.objects.create_user(
        username=self.cleaned_data['username'],
        email=self.cleaned_data['email'],
        password=self.cleaned_data['password1']
    )
    return new_user
```

## 说明：用户和密码

用户和密码数据库的一个大问题是，任何能够访问数据库的人都可以看到所有密码。因为许多人倾向于在多个网站上重复使用相同的密码，这可能会带来重大的安全风险。

为了帮助你保护你的用户，Django 避免存储用户实际用于登录的“明文”密码。相反，Django 使用一种称为哈希函数的数学技巧，它将密码转换成一个看起来随机（但实际上不是随机的）的字母和数字字符串。然后，该结果被存储在数据库中，而不是实际的密码。其优点是哈希函数只能单向工作：如果你知道密码，你可以应用哈希函数并始终得到相同的结果，但如果你只知道结果，你无法反向推导出密码。

这提供了一种相当安全的方式来存储密码。当你尝试登录时，Django 的认证系统将你输入的密码应用哈希函数，并将结果与数据库中的值进行比较。这意味着“明文”密码永远不必永久存储在任何地方。但是因为该系统有点棘手，Django 的 User 模型有一个自定义管理器，它定义了你在这里使用的 `create_user()` 方法。此方法处理将哈希函数应用于密码并存储正确值的工作。

## 以下是完成的表单

```python
from django.contrib.auth.models import User
from django import forms

class SignupForm(forms.Form):
    username = forms.CharField(max_length=30)
    email = forms.EmailField()
    password1 = forms.CharField(
        max_length=30,
        widget=forms.PasswordInput(render_value=False)
    )
    password2 = forms.CharField(
        max_length=30,
        widget=forms.PasswordInput(render_value=False)
    )

    def clean_username(self):
        try:
            User.objects.get(username=self.cleaned_data['username'])
        except User.DoesNotExist:
            return self.cleaned_data['username']
        raise forms.ValidationError("This username is already in use. Please choose another.")

    def clean(self):
        if 'password1' in self.cleaned_data and 'password2' in self.cleaned_data:
            if self.cleaned_data['password1'] != self.cleaned_data['password2']:
                raise forms.ValidationError("You must type the same password each time")
        return self.cleaned_data

    def save(self):
        new_user = User.objects.create_user(
            username=self.cleaned_data['username'],
            email=self.cleaned_data['email'],
            password=self.cleaned_data['password1']
        )
        return new_user
```

## 表单验证的工作原理

你将在视图中用于确定提交的数据是否有效的方法称为 `is_valid()`，它定义在所有 Django 表单派生的基类 Form 上。在 Form 类内部，`is_valid()` 通过调用 `full_clean()`（`django.forms` 中基类 Form 定义的另一个方法）来触发表单的验证例程，按特定顺序进行（见图 9-1）。

![验证方法应用于 Django 表单的顺序](img/index-189_1.png)

验证的顺序如下：

1.  首先，`full_clean()` 遍历表单上的字段。每个字段类都有一个名为 `clean()` 的方法，它实现了该字段的内置验证规则，并且这些方法中的每一个要么引发 `ValidationError`，要么返回一个值。如果引发了 `ValidationError`，则不再对该字段进行进一步验证（因为已知数据无效）。如果返回了一个值，它会进入表单的 `cleaned_data` 字典。

2.  如果字段的内置 `clean()` 方法没有引发 `ValidationError`，那么任何可用的自定义验证方法——名称以 `clean_` 开头并以字段名称结尾的方法——都会被调用。同样，这些方法可以引发 `ValidationError` 或返回一个值；如果它们返回一个值，它会进入 `cleaned_data`。

3.  最后，表单的 `clean()` 方法被调用。它也可以引发 `ValidationError`，尽管是不与任何特定字段关联的错误。如果 `clean()` 没有发现新错误，它应该返回表单的完整数据字典，通常通过执行 `return self.cleaned_data`。

4.  如果没有引发验证错误，表单的 `cleaned_data` 字典将完全填充有效数据。然而，如果存在验证错误，`cleaned_data` 将不存在，并且一个错误字典（`self.errors`）将被填充验证错误。每个字段都知道如何从这个字典中检索自己的错误，这就是为什么你可以在模板中做像 `{{ form.username.errors }}` 这样的事情。

5.  最后，`is_valid()` 返回 `False`（如果有验证错误）或 `True`（如果没有）。

理解这个过程是充分利用 Django 表单处理系统的关键。起初可能看起来有点复杂，但能够在多个地方将验证规则附加到表单，带来了巨大的灵活性，并使编写可重用代码变得更容易。例如，如果你发现自己需要一遍又一遍地使用特定类型的验证，你会注意到在每个表单上编写自定义方法变得乏味。你最好编写自己的字段类，在其上定义自定义的 `clean()` 方法，然后重用该字段。

类似地，区分特定于字段的方法和“表单级别”的 `clean()` 方法为一起验证多个字段开辟了许多有用的技巧。当只处理单个字段时，你不一定需要这些技巧。

## 处理表单

现在，让我们看看你可能用来显示和处理此表单的视图：

```python
from django.http import HttpResponseRedirect
from django.shortcuts import render_to_response

def signup(request):
    if request.method == 'POST':
        form = SignupForm(data=request.POST)
        if form.is_valid():
            new_user = form.save()
            return HttpResponseRedirect("/accounts/login/")
    else:
        form = SignupForm()
    return render_to_response('signup.html', {'form': form})
```

让我们一步一步地分解：

1.  首先，你检查传入 HTTP 请求的方法。通常，这将是 `GET` 或 `POST`。（还有其他 HTTP 方法，但它们不太常用，并且 Web 浏览器通常只支持用于表单提交的 `GET` 和 `POST`。）

**2.** 当且仅当请求方法是 `POST` 时，你实例化一个 `SignupForm` 并将其 `request.POST` 作为其数据传递。回顾第 3 章，当你编写一个简单的搜索函数时，你看到 `request.GET` 是一个随 `GET` 请求发送的数据字典；类似地，`request.POST` 是随 `POST` 请求发送的数据字典（在这种情况下，是表单提交）。

**3.** 你通过调用表单的 `is_valid()` 方法来检查提交的数据是否有效。在底层，这会将提交的数据与表单上的字段进行匹配，并根据每个字段的验证规则进行检查。如果数据通过验证，`is_valid()` 将返回 `True`，并且表单的 `cleaned_data` 字典将填充正确的值。否则，`is_valid()` 将返回 `False`，并且 `cleaned_data` 字典将不存在。

第 9 章 ■ 代码共享应用程序中的表单处理

**173**

**4.** 如果数据有效，你调用表单的 `save()` 方法，你之前已经定义过。然后你返回一个 HTTP 重定向——使用 `django.http.HttpResponseRedirect`——到一个新页面，该页面大概会连接到一个视图，让新用户登录。

每当你接受来自 HTTP POST 的数据时，你应该*始终*在成功处理后进行重定向。通过将用户带到新页面，你避免了刷新或单击 Web 浏览器中的“后退”按钮意外重新提交表单的常见陷阱。

**5.** 如果请求方法不是 `POST`，你实例化一个没有数据的 `SignupForm`。从技术上讲，这被称为*未绑定*表单（一个没有数据可处理的表单），与*绑定*表单（确实有一些数据要验证）相对。

**6.** 你渲染一个模板，将表单作为一个变量传递给它，并返回一个响应。

请注意，由于这个视图的编写方式，如果用户提交了有效数据，你永远不会到达这一步。在这种情况下，更上面的 `if` 语句已经确保返回了一个重定向。另外，请注意，无论是否有无效数据或根本没有数据，这一步都是相同的——`SignupForm` 对象不必根据不同的情况进行特殊处理。

最后，让我们看看你如何在这个视图使用的 `signup.html` 模板中显示此表单：

```html
<html>

<head>

<title>Sign up for an account</title>

</head>

<body>

<h1>Sign up for an account</h1>

<p>Use the form below to register for your new account; all

fields are required.</p>

<form method="post" action="">

{% if form.non_field_errors %}

<p><span class="error">

{{ form.non_field_errors|join:", " }}

</span></p>

{% endif %}

<p>{% if form.username.errors %}

<span class="error">{{ form.username.errors|join:", " }}</span> {% endif %}</p>

<p><label for="id_username">Username:</label>

{{ form.username }}</p>

<p>{% if form.email.errors %}

<span class="error">

{{ form.email.errors|join:", " }}

</span>

{% endif %}</p>

<p><label for="id_name">Your e-mail address:</label> {{ form.email }}</p>

<p>{% if form.password1.errors %}

<span class="error">

{{ form.passsword1.errors|join:", " }}

</span>

{% endif %}</p>

<p><label for="id_password1">Password:</label>

{{ form.password1 }}</p>

<p>{% if form.password2.errors %}

<span class="error">

{{ form.passsword2.errors|join:", " }}

</span>

{% endif %}</p>

<p><label for="id_password2">Password (again, to catch

typos): </label>

{{ form.password2 }}</p>

<p><input type="submit" value="Submit"></p> </form>

</body>

</html>
```

这里的大部分 HTML 都非常简单：一个标准的 `<form>` 标签，每个字段都有 `<label>` 标签，以及一个提交按钮。但请注意你实际显示字段的方式。每个字段都作为 `{{ form }}` 变量的一个属性来访问。你可以检查每个字段是否有任何错误，并显示错误消息（这些消息将在一个列表中，即使只有一条消息——因此你使用 `join` 模板过滤器，它可以使用指定的字符串作为分隔符来连接项目列表）。

不过，请注意，在表单顶部，你使用了 `{{ form.non_field_errors }}`。这是因为从 `clean()` 方法引发的错误不“属于”任何一个字段（因为它来自比较两个字段）。每当你有一个来自 `clean()` 方法的潜在验证错误时，你需要检查 `non_field_errors` 并在存在时显示它。

**编写用于添加代码片段的表单**

现在，用户注册示例已经让你对如何编写一个接受提交数据的表单有了相当好的了解，你可以编写一个用于添加你的 `Snippet` 模型实例的表单。你将简单地为你希望用户填写的信息设置字段，然后给它一个 `save()` 方法，该方法创建并保存新的片段。

但这里有一件你必须处理的新事情。你的 `Snippet` 模型上的 `author` 字段必须被填写，并且必须正确填写，但你不想将其显示给你的用户并让他们选择一个值。如果你那样做，任何用户都可以通过在一个片段上填写别人的名字来有效地冒充任何人。所以你需要某种方法来填写该字段，而不使其成为表单的公共部分。

幸运的是，这很容易做到：一个表单只是一个 Python 类。所以你可以添加你自己的自定义 `__init__()` 方法，并相信处理表单的视图函数会传入正确的、经过身份验证的用户的身份，你可以存储它并在保存片段时引用它。那么，让我们开始编写 `AddSnippetForm`。

第 9 章 ■ 代码共享应用程序中的表单处理

**175**

进入 `cab` 目录并创建一个名为 `forms.py` 的文件。在其中，你可以开始编写你的表单，如下所示：

```python
from django import forms

from cab.models import Snippet

class AddSnippetForm(forms.Form):

    def __init__(self, author, *args, **kwargs):

        super(AddSnippetForm, self).__init__(*args, **kwargs)

        self.author = author
```

除了接受一个额外的参数——`author`，你将其存储以备后用——你正在做两件重要的事情：

• 除了 `author` 参数之外，你指定 `__init__()` 方法接受 `*args` 和 `**kwargs`。这是 Python 的一种简写，表示它将接受任何组合的位置参数和关键字参数。

• 你使用 `super()` 来调用父类的 `__init__()` 方法，传递你的自定义 `__init__()` 接受的其他参数。这确保了来自基类 `Form` 的 `__init__()` 被调用，并正确设置了你表单上的其他所有内容。

使用这种技术——接受 `*args` 和 `**kwargs` 并将它们传递给父方法——是一种有用的简写，当你覆盖的方法接受很多参数时，尤其是当其中很多是可选的时候。基类 `Form` 的 `__init__()` 方法实际上接受多达七个参数，所有这些都是可选的，所以这是一个方便的技巧。

现在你可以添加你关心的字段：

```python
title = forms.CharField(max_length=255)

description = forms.CharField(widget=forms.Textarea())

code = forms.CharField(widget=forms.Textarea())

tags = forms.CharField(max_length=255)
```

请注意，你再次依赖于这样一个事实：你可以更改字段使用的小部件来改变其呈现。Django 的模型系统使用两个不同的字段——`CharField` 和 `TextField`——来表示不同大小的基于文本的字段（并且必须这样做，因为它们在底层数据库列中对应不同的数据类型），而表单系统只有一个 `CharField`。要将其转换为最终 HTML 中的 `<textarea>`，你只需将其小部件更改为 `Textarea`，就像你在示例用户注册表单中使用 `PasswordInput` 小部件一样。

这样就处理了除语言之外的所有内容，而语言突然看起来有点棘手。你想要做的是显示一个下拉列表（一个 HTML `<select>` 元素），其中包含可用的语言，并验证用户选择了其中之一。但是到目前为止你看到的字段类型都不能处理这个问题，所以你需要求助于新的东西。

你可以处理这个问题的一种方法是使用一种称为 `ChoiceField` 的字段类型。它接受一个选择列表（格式与接受选择的模型字段相同——例如，你已经在 weblog 的 `Entry` 模型上的 `status` 字段中看到过），并确保提交的值是其中之一。但是正确设置它，以便表单每次使用时都查询语言集（以防管理员向系统添加了新语言），将需要在 `__init__()` 方法中进行更多的修改。而像这样表示一个模型关系是一种非常常见的情况，所以你会期望 Django 提供一种简单的方法来处理它。

事实证明，Django 确实提供了一个简单的解决方案：一种称为 `ModelChoiceField` 的特殊字段类型。普通的 `ChoiceField` 只是接受一个选择列表，而 `ModelChoiceField` 接受一个 Django `QuerySet`，并从查询结果中动态生成其选择（每次使用时都重新执行）。要使用它，你需要更改文件顶部的模型导入，以同时引入 `Language` 模型：

```python
from cab.models import Snippet, Language
```

然后你可以简单地编写：

```python
language = forms.ModelChoiceField(queryset=Language.objects.all())
```

对于这个表单，除了字段本身提供的验证之外，你不需要任何特殊的验证，所以你可以直接编写 `save()` 方法并完成：

```python
def save(self):
    snippet = Snippet(title=self.cleaned_data['title'],
                      description=self.cleaned_data['description'],
                      code=self.cleaned_data['code'],
                      tags=self.cleaned_data['tags'],
                      author=self.author,
                      language=self.cleaned_data['language'])
    snippet.save()
    return snippet
```

因为创建对象并一步保存是 Django 中的常见模式，你实际上可以缩短一点。Django 提供的默认管理器类将包含一个名为 `create()` 的方法，它创建、保存并返回一个新对象。使用它，你的 `save()` 方法会短几行：

```python
def save(self):
    return Snippet.objects.create(title=self.cleaned_data['title'],
                                  description=self.cleaned_data['description'],
                                  code=self.cleaned_data['code'],
                                  tags=self.cleaned_data['tags'],
                                  author=self.author,
                                  language=self.cleaned_data['language'])
```

现在你的 `AddSnippetForm` 完成了：

```python
from django import forms
from cab.models import Snippet, Language

class AddSnippetForm(forms.Form):
    def __init__(self, author, *args, **kwargs):
        super(AddSnippetForm, self).__init__(*args, **kwargs)
        self.author = author

    title = forms.CharField(max_length=255)
    description = forms.CharField(widget=forms.Textarea())
    code = forms.CharField(widget=forms.Textarea())
    tags = forms.CharField(max_length=255)
    language = forms.ModelChoiceField(queryset=Language.objects.all())

    def save(self):
        return Snippet.objects.create(title=self.cleaned_data['title'],
                                      description=self.cleaned_data['description'],
                                      code=self.cleaned_data['code'],
                                      tags=self.cleaned_data['tags'],
                                      author=self.author,
                                      language=self.cleaned_data['language'])
```

## 编写一个视图来处理表单

现在你可以编写一个名为 `add_snippet` 的简短视图来处理提交。在 `cab/views` 目录中，创建一个名为 `snippets.py` 的文件，并在其中放置以下代码：

```python
from django.http import HttpResponseRedirect
from django.shortcuts import render_to_response
from cab.forms import AddSnippetForm

def add_snippet(request):
    if request.method == 'POST':
        form = AddSnippetForm(author=request.user, data=request.POST)
        if form.is_valid():
            new_snippet = form.save()
            return HttpResponseRedirect(new_snippet.get_absolute_url())
    else:
        form = AddSnippetForm(author=request.user)
    return render_to_response('cab/add_snippet.html',
                              {'form': form})
```

这段代码将实例化表单，验证数据，保存新的 `Snippet`，并返回一个重定向到该片段的详细视图。（同样，总是在成功的 POST 之后重定向。）起初这看起来很棒，但这里潜伏着一个问题。你正在引用 `request.user`，它将是当前登录的用户（当认证系统被正确激活时，Django 会自动设置它）。但是，如果填写此表单的人没有登录，会发生什么？

答案是你的数据实际上不会是有效的。当当前用户未登录时，`request.user` 是一个代表匿名用户的“虚拟”对象，它不能用作片段 `author` 字段的值。所以你需要某种方法来确保只有登录用户才能填写此表单。

幸运的是，Django 提供了一种简单的方法来处理这个问题，通过认证系统中的一个名为 `login_required` 的装饰器。你可以简单地导入它并将其应用于你的视图函数，任何未登录的人将被重定向到一个登录页面：

```python
from django.http import HttpResponseRedirect
from django.shortcuts import render_to_response
from django.contrib.auth.decorators import login_required
from cab.forms import AddSnippetForm

def add_snippet(request):
    if request.method == 'POST':
        form = AddSnippetForm(author=request.user, data=request.POST)
        if form.is_valid():
            new_snippet = form.save()
            return HttpResponseRedirect(new_snippet.get_absolute_url())
    else:
        form = AddSnippetForm(author=request.user)
```

return render_to_response('cab/add_snippet.html',
    { 'form': form })

add_snippet = login_required(add_snippet)

## 说明：设置登录/注销视图

Django 的认证系统，捆绑在 `django.contrib.auth` 中，包括你正确认证用户并登录所需的视图和表单。只要你只是在自己的计算机上测试应用程序，你可以通过 Django 的管理界面登录，然后访问任何你用 `login_required` 标记的视图。但对于实际的公开部署，你会希望为普通用户设置面向公众的登录/注销视图。

要了解如何使用内置的认证视图，请查阅 Django 认证系统的在线文档，[网址为 http://docs.djangoproject.com/en/dev/topics/auth/。](http://docs.djangoproject.com/en/dev/topics/auth/)

## 编写处理 add_snippet 视图的模板

从这里，你可以像这样编写 `cab/add_snippet.html` 模板：

```html
<html>
<head>
<title>Add a snippet</title>
</head>
<body>
<h1>Add a snippet</h1>
<p>Use the form below to submit your snippet; all fields are required.</p>
<form method="post" action="">
<p>{% if form.title.errors %}
<span class="error">
{{ form.title.errors|join:", " }}
</span>
{% endif %}</p>
<p><label for="id_title">Title:</label>
{{ form.title }}</p>
<p>{% if form.language.errors %}
<span class="error">
{{ form.language.errors|join:", " }}
</span>
{% endif %}</p>
<p><label for="id_languages">Language:</label>
{{ form.language }}</p>
<p>{% if form.description.errors %}
<span class="error">
{{ form.description.errors|join:", " }}
</span>
{% endif %}</p>
<p><label for="id_description">Description:</label></p>
<p>{{ form.description }}</p>
<p>{% if form.code.errors %}
<span class="error">
{{ form.code.errors|join:", " }}
</span>
{% endif %}</p>
<p><label for="id_code">Code:</label></p>
<p>{{ form.code }}</p>
<p>{% if form.tags.errors %}
<span class="error">
{{ form.tags.errors|join:", " }}
</span>
{% endif %}</p>
<p><label for="id_tags">Tags:</label>
{{ form.tags }}</p>
<p><input type="submit" value="Submit"></p>
</form>
</body>
</html>
```

## 从模型定义自动生成表单

尽管 Django 的表单系统让你在编写和使用这个表单时相当简洁，但你仍然没有达到理想的解决方案。为添加或编辑模型实例设置一个表单是一件非常常见的事情，一遍又一遍地编写这些样板表单会非常烦人（特别是当你已经在模型类的定义中指定了大部分或所有相关信息时）。

幸运的是，有一种方法可以显著减少你必须编写的代码量。只要你不需要表单提供太多自定义行为，Django 就提供了一个名为 `ModelForm` 的快捷类，它可以自动从模型定义生成一个适度可定制的表单，包括所有相关字段和必要的 `save()` 方法。在最基本的情况下，它是这样工作的：

```python
from django.forms import ModelForm
from cab.models import Snippet

class SnippetForm(ModelForm):
    class Meta:
        model = Snippet
```

继承 `ModelForm` 并提供一个指定了模型的内部 `Meta` 类，将设置这个新的 `SnippetForm` 类，使其自动从指定的模型派生其字段。并且 `ModelForm` 足够智能，可以忽略模型中定义为 `editable=False` 的任何字段，因此像描述的 HTML 版本这样的字段不会出现在这个表单中。唯一缺少的是 `author` 字段会显示出来。幸运的是，`ModelForm` 支持一些自定义，包括一个要从表单中特别排除的字段列表，因此你可以简单地将 `SnippetForm` 定义更改为：

```python
class SnippetForm(ModelForm):
    class Meta:
        model = Snippet
        exclude = ['author']
```

这样它就会把 `author` 字段排除在外。现在你可以简单地删除 `cab/forms.py` 并像这样重写 `cab/views/snippets.py`：

```python
from django.http import HttpResponseRedirect
from django.forms import ModelForm
from django.shortcuts import render_to_response
from django.contrib.auth.decorators import login_required
from cab.models import Snippet

class SnippetForm(ModelForm):
    class Meta:
        model = Snippet
        exclude = ['author']

def add_snippet(request):
    if request.method == 'POST':
        form = SnippetForm(data=request.POST)
        if form.is_valid():
            new_snippet = form.save()
            return HttpResponseRedirect(new_snippet.get_absolute_url())
    else:
        form = SnippetForm()
    return render_to_response('cab/add_snippet.html',
        { 'form': form })

add_snippet = login_required(add_snippet)
```

然而，这并不完全正确。`Snippet` 需要有一个作者被填写，但你已经将该字段排除在表单之外。你可以回去再次定义一个自定义的 `_*init*_()` 方法并传入 `request.user`，但 `ModelForm` 还有一个技巧。你可以让 `ModelForm` 创建 `Snippet` 对象并返回它而不保存；你通过向其 `save()` 方法传递一个额外的参数——`commit=False`——来实现这一点。当你这样做时，`save()` 仍然会返回一个新的 `Snippet` 对象，但*不会*将其保存到数据库。这将让你自由地自己添加用户，并手动将新的 `Snippet` 插入数据库：

```python
from django.http import HttpResponseRedirect
from django.forms import ModelForm
from django.shortcuts import render_to_response
from django.contrib.auth.decorators import login_required
from cab.models import Snippet

class SnippetForm(ModelForm):
    class Meta:
        model = Snippet
        exclude = ['author']

def add_snippet(request):
    if request.method == 'POST':
```

# 第 9 章 代码共享应用程序中的表单处理

## 说明：commit=False 和多对多关系

如果你正在处理的模型有一个 `ManyToManyField`（它将在表单中由一种称为 `ModelMultipleChoiceField` 的字段类型表示），当你使用 `ModelForm` 的 `save()` 方法并带有 `commit=False` 时，你需要采取一个额外的步骤。多对多关系只有在主对象被保存后才能建立（因为它们需要知道其在数据库中的 `id`）。因此，任何时候你在具有多对多关系的表单上使用 `commit=False`，表单都会有一个名为 `save_m2m()` 的方法，它存储最终多对多关系的数据。你需要在保存主对象后手动调用该方法（不带参数）。

现在你可以打开 `cab/urls/snippets.py` 并添加一个新的导入：

```python
from cab.views.snippets import add_snippet
```

和一个新的 URL 模式：

```python
url(r'^add/$', add_snippet, name='cab_snippet_add'),
```

## 简化显示表单的模板

前面概述的模板将继续工作，因为表单的字段没有改变。但是，如果 Django 提供一种简单的方法来在模板中显示表单，而不需要你编写所有重复的 HTML 并检查字段错误，那就太好了。你已经消除了定义表单类本身的繁琐工作，那么为什么不消除模板化的繁琐工作呢？

为了处理这个问题，每个 Django 表单都有几个附加的方法，它们知道如何将表单渲染成不同类型的 HTML：

- `as_ul()`：将表单渲染为一组 HTML 列表项（`<li>` 标签），每个字段一个项目
- `as_p()`：将表单渲染为一组段落（HTML `<p>` 标签），每个字段一个段落
- `as_table()`：将表单渲染为一个 HTML 表格，每个字段一个 `<tr>`

因此，例如，你可以将到目前为止你一直在做的模板化（一组 HTML 段落元素）替换为以下内容：

```django
{{ form.as_p }}
```

但是，使用这些方法时需要注意几点：

- 它们都不输出包围的 `<form>` 和 `</form>` 标签，因为表单不“知道”你打算如何或在何处提交表单。你需要自己填写这些标签，并带有适当的 `action` 和 `method` 属性。
- 它们都不输出任何用于提交表单的按钮。同样，表单不知道你希望如何提交它，因此你需要自己提供一个或多个 `<input type="submit">` 标签。
- `as_ul()` 方法不输出包围的 `<ul>` 和 `</ul>` 标签，`as_table()` 方法不输出包围的 `<table>` 和 `</table>` 标签。这是为了让你可以自己添加更多 HTML（这是表单呈现中的常见需求），所以你需要记住填写这些标签。
- 最后，这些方法不容易自定义。当你只需要表单的基本呈现时（特别是用于快速原型设计，以便你可以测试应用程序），它们非常方便，但如果你需要自定义呈现，你可能希望切换回手动模板化表单。

## 编辑片段

现在你已经有了一个系统，用户可以提交他们的代码片段，但如果有人想回去编辑一个呢？不可避免地，有人会意外提交一些有拼写错误或小错误的代码，或者找到特定任务的更好解决方案。在这些情况下，让用户编辑他们自己的片段会很好，所以让我们继续通过一个名为 `edit_snippet` 的视图来设置片段编辑。

幸运的是，这将很容易。`ModelForm` 也知道如何编辑现有对象，这处理了大部分繁重的工作。那么，你所要做的就是处理两件事：

- 找出要编辑哪个 `Snippet` 对象。
- 确保试图编辑 `Snippet` 的用户是其原始作者。

你可以相当容易地处理第一部分：你可以设置你的 `edit_snippet` 视图来接收 URL 中 `Snippet` 的 `id`，并在数据库中查找它。然后你可以将片段的 `author` 字段与当前登录用户的身份进行比较，以确保它们匹配。

那么，让我们首先在 `cab/views/snippets.py` 中添加几个导入：

```python
from django.shortcuts import get_object_or_404
from django.http import HttpResponseForbidden
```

`HttpResponseForbidden` 类表示一个 HTTP 响应，其状态码为 403，表明用户没有权限执行他试图执行的操作。当有人试图编辑一个他最初没有提交的片段时，你将使用它。

以下是 `edit_snippet` 视图：

```python
def edit_snippet(request, snippet_id):
    snippet = get_object_or_404(Snippet, pk=snippet_id)
    if request.user.id != snippet.author.id:
        return HttpResponseForbidden()
    if request.method == 'POST':
        form = SnippetForm(instance=snippet, data=request.POST)
        if form.is_valid():
            snippet = form.save()
            return HttpResponseRedirect(snippet.get_absolute_url())
    else:
        form = SnippetForm(instance=snippet)
    return render_to_response('cab/edit_snippet.html',
                              {'form': form})
```

要告诉 `ModelForm` 子类你希望它编辑一个现有对象，你只需将该对象作为关键字参数 `instance` 传递；表单将处理其余部分。请注意，因为 `Snippet` 已经有一个作者，并且该值不会改变，所以你不需要使用 `commit=False` 然后手动保存 `Snippet`。表单不会更改该值，因此你可以简单地让它按原样保存。

现在你可以为它添加一个 URL 模式。首先更改 `cab/urls/snippets.py` 中的 import 行，以同时导入这个视图：

```python
from cab.views.snippets import add_snippet, edit_snippet
```

然后添加 URL 模式：

```python
url(r'^edit/(?P<snippet_id>\d+)/$', edit_snippet, name='cab_snippet_edit'),
```

因为 `edit_snippet` 视图和 `add_snippet` 视图的表单将具有相同的字段，你可以通过只使用一个模板并传递一个指示你是添加还是编辑的变量（以便像页面标题这样的元素可以相应更改）来稍微简化模板化。所以让我们更改 `add_snippet` 视图的最后一行，以传递一个名为 `add` 的额外变量，将其值设置为 `True`，并将模板名称更改为 `cab/snippet_form.html`：

```python
return render_to_response('cab/snippet_form.html',
                          {'form': form, 'add': True})
```

然后你可以在 `edit_snippet` 视图中更改同一行，以使用 `cab/snippet_form.html` 并将 `add` 变量设置为 `False`：

```python
return render_to_response('cab/snippet_form.html',
                          {'form': form, 'add': False})
```

现在你可以只有一个模板——`cab/snippet_form.html`——它可以看起来像这样：

```html
<html>
<head>
    <title>{% if add %}Add a{% else %}Edit your{% endif %} snippet</title>
</head>
<body>
```

# 第 9 章 ■ 代码共享应用程序中的表单处理

**185**

现在你有了表单、视图和模板，可以让用户添加和编辑他们的代码片段。以下是完成的 `cab/views/snippets.py` 文件，供参考：

```python
from django.http import HttpResponseForbidden, HttpResponseRedirect
from django.forms import ModelForm
from django.shortcuts import get_object_or_404, render_to_response
from django.contrib.auth.decorators import login_required
from cab.models import Snippet

class SnippetForm(ModelForm):
    class Meta:
        model = Snippet
        exclude = ['author']

def add_snippet(request):
    if request.method == 'POST':
        form = SnippetForm(data=request.POST)
        if form.is_valid():
            new_snippet = form.save(commit=False)
            new_snippet.author = request.user
            new_snippet.save()
            return HttpResponseRedirect(new_snippet.get_absolute_url())
    else:
        form = SnippetForm()
    return render_to_response('cab/snippet_form.html',
                              {'form': form, 'add': True})

add_snippet = login_required(add_snippet)

def edit_snippet(request, snippet_id):
    snippet = get_object_or_404(Snippet, pk=snippet_id)
    if request.user.id != snippet.author.id:
        return HttpResponseForbidden()
    if request.method == 'POST':
        form = SnippetForm(instance=snippet, data=request.POST)
        if form.is_valid():
            snippet = form.save()
            return HttpResponseRedirect(snippet.get_absolute_url())
    else:
        form = SnippetForm(instance=snippet)
    return render_to_response('cab/snippet_form.html',
                              {'form': form, 'add': False})

edit_snippet = login_required(edit_snippet)
```

**186**

第 9 章 ■ 代码共享应用程序中的表单处理

## 展望未来

在继续之前，我建议花一点时间使用 Django 的表单系统。虽然你现在应该对基础知识有了很好的理解，但你可能会想花一些时间查看 `django.forms` 包的完整文档（在线地址为 http://docs.djangoproject.com/en/dev/topics/forms/），以了解其所有功能（包括完整的字段类型和小部件范围，以及用于自定义表单呈现的更高级技巧）。

当你准备好回来时，下一章将通过添加书签和评分功能来完成这个应用程序，包括最受欢迎片段的列表，以及确定用户是否已经为片段添加书签或评分的必要模板扩展。

# 第 10 章 完成代码共享应用程序

随着用户提交表单的添加，你的代码共享应用程序几乎完成了。从原始列表中只剩下三个功能需要实现。然后你可以用几个最终的视图来结束这个应用程序。让我们开始吧。

## 为片段添加书签

目前，你应用程序的用户可以通过在 Web 浏览器中为它们添加书签或将书签发布到像 Delicious 这样的服务来跟踪他们最喜欢的片段。然而，如果能让每个用户直接在站点上跟踪一个个性化的片段列表，那就太好了。这将减少每个用户通用书签中的混乱程度，并将提供一个有用的社交指标——书签最多的片段——你可以跟踪并公开显示。

为了支持这个功能，你首先需要一个代表用户书签的模型。这是一个非常简单的模型，因为它只需要跟踪几条信息：

• 书签所属的用户

• 用户书签标记的片段

• 用户书签标记片段的日期和时间

你可以通过打开 `cab/models.py` 并添加一个具有这三个字段的新 `Bookmark` 模型来管理这一点：

```python
class Bookmark(models.Model):
    snippet = models.ForeignKey(Snippet)
    user = models.ForeignKey(User, related_name='cab_bookmarks')
    date = models.DateTimeField(editable=False)

    class Meta:
        ordering = ['-date']

    def __unicode__(self):
        return "%s bookmarked by %s" % (self.snippet, self.user)

    def save(self):
        if not self.id:
            self.date = datetime.datetime.now()
        super(Bookmark, self).save()
```

**187**

**188**

第 10 章 ■ 完成代码共享应用程序

这里只使用了一个新功能，那就是指向 `User` 模型的外键的 `related_name` 参数。你创建了一个指向 `User` 的外键，这意味着 Django 将为每个 `User` 对象添加一个新属性，你将能够使用它来访问每个用户的书签。默认情况下，这个属性将根据你的 `Bookmark` 模型的名称被命名为 `bookmark_set`。例如，你可以像这样查询用户的书签：

```python
from django.contrib.auth.models import User
u = User.objects.get(pk=1)
bookmarks = u.bookmark_set.all()
```

然而，这可能会产生一个问题：如果你以后使用任何其他带有书签系统的应用程序，并且如果该应用程序将其模型命名为 `Bookmark`，你会得到一个命名冲突，因为 `User` 的 `bookmark_set` 属性不能同时引用两个不同的模型。

这个问题的解决方案是 `ForeignKey` 的 `related_name` 参数，它允许你手动指定 `User` 上新属性的名称，你将使用它来访问书签。在这种情况下，你将使用名称 `cab_bookmarks`。因此，一旦这个模型被安装并且你的数据库中有一些书签，你将能够运行像这样的查询：

```python
from django.contrib.auth.models import User
u = User.objects.get(pk=1)
bookmarks = u.cab_bookmarks.all()
```

通常，任何时候你从具有通用名称的模型创建关系时，使用 `related_name` 是一个好主意。

另外，请注意，因为用户将完全通过面向公众的视图来管理他们的书签，所以你不需要为 `Bookmark` 模型激活管理界面。

继续运行 `manage.py syncdb` 来将 `Bookmark` 模型安装到你的数据库中。同样，`syncdb` 足够智能，可以意识到它只需要创建一个新表。

## 添加基本书签视图

现在你可以添加几个视图，让用户为片段添加书签，并在以后如果他们愿意的话删除他们的书签。在 `cab/views` 中创建一个名为 `bookmarks.py` 的文件，并从 `add_bookmark` 视图开始：

```python
from django.http import HttpResponseRedirect
```

from django.shortcuts import get_object_or_404, render_to_response
from django.contrib.auth.decorators import login_required
from cab.models import Bookmark, Snippet

# 第 10 章 ■ 完成代码共享应用程序

**189**

```python
def add_bookmark(request, snippet_id):
    snippet = get_object_or_404(Snippet, pk=snippet_id)
    try:
        Bookmark.objects.get(user__pk=request.user.id,
                             snippet__pk=snippet.id)
    except Bookmark.DoesNotExist:
        bookmark = Bookmark.objects.create(user=request.user,
                                           snippet=snippet)
    return HttpResponseRedirect(snippet.get_absolute_url())

add_bookmark = login_required(add_bookmark)
```

这里的逻辑非常简单。你检查用户是否已经为此片段添加了书签，如果没有——在这种情况下会引发 `Bookmark.DoesNotExist` 异常——你就创建一个。无论哪种方式，你都会返回一个重定向回到该片段，当然，你确保用户必须登录才能执行此操作。

删除书签同样容易：

```python
def delete_bookmark(request, snippet_id):
    if request.method == 'POST':
        snippet = get_object_or_404(Snippet, pk=snippet_id)
        Bookmark.objects.filter(user__pk=request.user.id,
                                snippet__pk=snippet.id).delete()
        return HttpResponseRedirect(snippet.get_absolute_url())
    else:
        return render_to_response('cab/confirm_bookmark_delete.html',
                                  { 'snippet': snippet })

delete_bookmark = login_required(delete_bookmark)
```

在 `delete_bookmark` 视图中，你使用了两种重要的技术：

• 你没有查询以查看用户是否为此片段添加了书签，然后手动删除它（这会招致两次数据库查询的开销），而是简单地使用 `filter()` 创建一个匹配此用户和此片段的任何书签的 QuerySet。然后你调用该 QuerySet 的 `delete()` 方法。这只发出一个查询——一个 `DELETE` 查询，其 `FROM` 子句将其限制在正确的行（如果存在的话）。

• 你要求书签删除使用 HTTP POST。如果请求方法不是 POST，你改为显示一个确认页面。

最后一点值得强调，因为要求 HTTP POST 和确认屏幕来处理任何删除内容的事情——即使是像书签这样看似微不足道的内容——是一个极其重要的习惯。它不仅防止用户点击页面上的错误链接而意外删除，而且还增加了一小层针对一种常见类型的基于 Web 的攻击的安全性：跨站请求伪造（CSRF）。在 CSRF 攻击中，黑客引诱你站点的

# ... 此处可放置用于 SQLite 的其他设置
else:
    DATABASE_ENGINE = 'mysql'
    # ... 此处可放置用于 MySQL 的其他设置
```

这样一来，在本地开发与线上部署之间切换时，你只需修改 `DEBUG` 设置的值即可。这种方法同样适用于其他设置；例如，Django 包含一个缓存系统，通过将数据存储在多种缓存类型中的任意一种，可以显著提升网站性能。从复杂数据库查询的结果到完整渲染的网页，任何内容都可以被缓存。这意味着，如果你的页面变化不大或无需针对每个用户进行定制，就可以为服务器节省大量处理开销。缓存相关的设置之一名为 `CACHE_BACKEND`，你可以将其设置为 `dummy`（表示不进行缓存），或者设置为某个缓存的名称和位置，供 Django 使用。（完整详情请参阅 Django 缓存文档：http://docs.djangoproject.com/en/dev/topics/cache/。）

由于在开发环境中你可能不希望进行任何缓存，因此可以再次利用 `DEBUG` 作为提示来更改设置：

```python
if DEBUG:
    CACHE_BACKEND = 'dummy'
else:
    # ... 此处可放置实际站点缓存的设置
```

# 第 11 章 ■ 实用开发技巧

**219**

尽管这种方法对于更改少量设置的值很方便，但它仍然会引发几个问题：

• 由于需要根据 `DEBUG` 的值以不同方式设置各种选项，设置文件会变得越来越复杂。

• 你仍然需要记得更改 `DEBUG` 设置的值，并且——因为其他设置会随之改变——如果 `DEBUG` 未设为 `True`，你可能无法在本地对网站进行任何测试。

一个更灵活的解决方案是：像往常一样编写设置文件，包含实际 Web 服务器上用于线上部署的所有正确值，然后在文件末尾添加如下几行代码：

```python
try:
    from local_settings import *
except ImportError:
    pass
```

这段代码会尝试在与设置文件相同的目录下查找名为 `local_settings.py` 的文件。如果找到，它将导入该文件中定义的所有内容。如果文件不存在，则什么也不会发生。

这种解决方案的优势在于，你可以简单地创建一个 `local_settings.py` 文件，并在其中放置任何你希望在本地开发中覆盖的内容。当你实际部署网站时，该文件不存在，因此不会有任何内容被覆盖；但在你自己的计算机上，`local_settings.py` 中定义的值将优先于常规设置。

（由于这段代码位于 `settings.py` 的最底部，它导入的任何值都会覆盖文件中更靠前定义的设置。）这种解决方案还允许团队中的每位开发者维护自己的 `local_settings.py` 文件，这使得某些类型的定制变得更加容易。例如，某位开发者的计算机上可能实际运行着一个数据库服务器，因此她可以使用该数据库进行开发，而不是使用 SQLite 数据库文件。

你甚至可以更进一步，在设置文件中编写代码，根据其他参数在多个不同位置查找被覆盖的设置。再次强调，设置文件只是 Python 代码这一事实使得这一切变得极其简单。

## 对应用程序进行单元测试

之前我在解释使用版本控制系统的一些好处时，提到过一个常见情况：你对代码做了一些修改，然后它突然无法工作了。如果能有一种简单的方法，立即发现新的更改或新代码是否破坏了应用程序中的任何功能，从而快速修复，那就太好了。这正是单元测试能够为你做到的。

**220**

# 第 11 章 ■ 实用开发技巧

关于单元测试，可以（并且已经）写出整架整架的书，但简而言之，它涉及编写一小段代码来测试应用程序的不同部分。单元测试之所以得名，是因为每个测试都测试代码的某个“单元”——例如某个特定的函数或方法——通过调用它并检查输出是否符合预期。

Django 包含一个强大的单元测试框架，并鼓励你在编写代码的同时编写测试；这就是为什么 `startapp` 命令会为你创建一个 `tests.py` 文件。关于 Django 测试框架的完整文档可在 http://docs.djangoproject.com/en/dev/topics/testing/ 在线获取，但我将通过几个示例来介绍它的工作原理和实用性。

Django 的测试框架支持两种不同的编写测试方式，两者都基于 Python 自带的测试库。其中一种基于 Python 的 `doctest` 模块，允许你编写看起来像是在 Python 解释器中输入的内容的测试。也就是说，你编写几行代码，前面加上解释器的 `>>>` 提示符，然后跟一行显示预期结果的代码，如果实际运行结果匹配，则测试通过。

另一种编写测试的方法基于 Python 的 `unittest` 模块；设置起来需要多花些功夫，但能让更复杂的测试编写起来更简单。

以下是一个基于 unittest 的测试简单示例，它可能位于你的 coltrane 博客应用的 `tests.py` 文件中：

```python
from django.test import TestCase

class EntryTests(TestCase):
    def test_entry_archive_view(self):
        response = self.client.get('*weblog*')
        self.assertEqual(response.status_code, '200')
        self.assertTemplateUsed(response, 'coltrane/entry_archive.html')
```

这段代码设置了一个测试用例——一组需要一起运行的单元测试——其中包含一个测试。

该测试使用了 Django 测试框架的一个特性：每个 Django `TestCase` 对象都有一个名为 `client` 的属性，它可以向你的应用发送模拟 HTTP 请求，并检查返回的响应。具体来说，这个测试（针对博客的条目归档视图）向 URL `weblog` 发送了一个 HTTP GET 请求，该测试假定这个 URL 是博客条目的索引。

然后它进行了两个断言：该请求返回的 HTTP 响应状态码为 200（HTTP 将其定义为“OK”，表示未发生错误），并且该视图使用了模板 `coltrane/entry_archive.html`。

如果你将这段代码放在博客应用的 `tests.py` 文件中，并且有一个安装了该博客应用（并配置了相应 URL）的项目，你就可以运行：`python manage.py test coltrane`

然后上述测试就会被执行。如果测试中的任何一个断言失败（例如，因为视图返回了服务器错误或使用了错误的模板），Django 测试框架会告诉你哪个断言失败以及失败原因。如果两个断言都通过，测试框架会简单地显示一条消息，说明测试通过。

这个示例也展示了单元测试的基本原则：每个测试应该只覆盖应用代码的一个逻辑部分。这个 `TestCase` 中的单一方法 `test_entry_archive_view` 正是如此：它测试了一个视图的行为。一个完整的博客应用测试套件还应该包含其他方法来测试其他每个视图，以及额外的 `TestCase` 类来测试链接、分类和标签的视图，以及评论审核功能。

你应该通读 Django 的测试文档，以了解所有特性。除了 Python 内置测试库提供的功能外，Django 还增加了一些内容，包括：

• **测试 HTTP 客户端：** 这让你可以向应用发送请求并检查响应。

• **一些额外的断言：** 包括你在前面代码中看到的 `assertTemplateUsed`。这个断言验证 Django 视图是否使用了特定的模板。

你还可以对模板上下文的内容进行断言。

• **一个固件加载系统：** Django 的测试框架不会使用你的真实数据库，因为这可能会覆盖或删除你依赖的数据。相反，它会创建一个仅在测试运行期间存在的临时数据库。在 Django 的帮助下，你可以创建名为固件的文件，其中包含在测试运行期间加载的数据，以便测试执行数据库查询的代码。

• **一个模拟电子邮件系统：** 这让你可以验证发送电子邮件的应用的行为。

通常，在编写 Django 应用代码的同时编写测试是一个非常好的做法。这样，每次做出更改时，你都可以运行测试（使用 `manage.py test` 或 `django-admin.py test`）来验证没有破坏任何功能，并且你添加的任何新功能都能正常工作。

单元测试还可以方便地与你的版本控制系统（VCS）结合使用。许多 VCS 工具现在支持一种称为二分查找的功能，它可以帮助你精确定位引入 bug 的具体更改。执行二分查找需要三样东西：

• 一个能正常工作的代码版本的修订号

• 一个不能正常工作的代码版本的（较晚的）修订号

• 一个返回标准退出码（表示成功或失败）的命令（Django 的测试系统通过 `manage.py test` 实现了这一点）

然后 VCS 会从两个修订版本之间的中间点开始，运行指定的命令，并查看它是否失败。如果命令失败，VCS 会回退到“好”修订版本与刚刚测试的修订版本之间的中间点，并重复该过程。（如果命令成功，它则会向前移动到刚刚测试的修订版本与已知的“坏”修订版本之间的中间点。）通过这种方式移动，VCS 最终会确定代码停止工作的那个修订版本。

尽管需要更多的工作和严格的纪律，但为你编写的每个应用编写并维护一套全面的单元测试有如此多的好处，以至于它总是值得的。一个好的测试套件可以帮助你快速识别和修复错误，并让你有信心在部署应用时，它们能完全按照你的预期工作。

## 展望未来

在下一章（也是最后一章）中，我将介绍一套构建 Django 应用的原则，这些应用可以在多个项目中重复使用。虽然你已经接触过一些基本概念，但能够编写一次代码并多次重复使用是 Django 提供的最强大的功能之一，值得更深入的探讨。

不过，在继续之前，我鼓励你花些时间研究本章涵盖的一些通用主题，并思考如何将它们融入你的开发工作流程中。即使你最终从未部署过任何一个 Django 应用，我提到的大多数工具和技巧也能帮助你成为一名更优秀、更高效的通用程序员。

## 第 12 章 编写可复用的 Django 应用

到目前为止，本书主要关注在构建一组特定应用的背景下，介绍 Django 的各个方面。通过编写这些应用代码的过程，你已经看到了 Django 主要组件的实际应用，并了解了它们如何大幅减少构建有用 Web 应用所需的工作量。但这实际上只是 Django 帮助你减少开发时间和精力的一小部分。通过鼓励某些最佳实践，并让你在编写代码时更容易遵循这些实践，Django 还帮助你提高代码的质量、灵活性和可复用性。从长远来看，这才是更大的收获。

你一次又一次地看到，Django 包含的组件或与之捆绑的应用如何通过为你处理常见任务，帮助你快速启动新应用的开发过程。当你使用 Django 进行开发时，你无需担心编写大量代码来处理数据库查询。将特定 URL 路由到应用的各个部分，或通过模板生成 HTML 都很容易。当你使用 Django 捆绑的应用时，你可以“免费”获得大量功能。例如，你已经看到 Django 如何提供用户账户和认证、RSS 源生成、用户提交的评论，甚至是一个用于网站内容的动态管理界面。

由此，自然而然的下一步就是考虑如何编写可以反复复用的新应用，就像你复用 Django 自己的组件和 `django.contrib` 中的捆绑应用一样。`django.contrib` 中的应用是很好的参考范例，因为——除了它们包含在 Django 下载包中之外——它们并没有什么特别或神奇之处。所有这些应用，甚至包括管理界面，都只是以灵活性和可复用性为出发点编写的应用，因此它们与任何其他设计良好的 Django 应用并无不同。

随着你对 Django 的深入使用，并开始积累自己编写的应用库，你会发现开发可复用的应用出奇地简单。此外，这样做还能让你掌握一个强大的工具：无需在每次需要某个特定功能时重新实现，只需编写一次，便可反复复用。这能让你在每个新项目中都拥有令人瞩目的先发优势。

在本章中，我将深入探讨开发这类可复用应用的一些实用指南，并向你展示一些能让这个过程更轻松的具体技巧。

### 一次只做一件事

软件开发中有一句广为流传的格言：一个程序应该“只做一件事，并且把它做好”。这可以追溯到 UNIX 操作系统的早期，该系统由一系列小巧、简单的程序组成，用户可以将它们串联起来，创造出强大的效果。正因如此，UNIX 常常与那些倾向于使用功能繁多的大型复杂应用的操作系统形成对比。

虽然复杂应用自有其用武之地，但用一系列更小、更独立的部件来构建系统的哲学，却带来了极大的灵活性。当你需要新功能时，无需修改庞大复杂的软件，也无需追踪所有功能之间的交互影响；相反，你可以用不同的方式组合更简单的应用，只有在缺少构建所需功能的必要部件时，才编写新代码。

尽管 UNIX 最初将这一理念应用于文本处理等任务，但这种方法在应用于 Web 开发时同样强大。通过维护一个由小型、独立的应用组成的库，每个应用处理某个特定功能，你就能以不同的组合和配置反复复用它们，将它们作为构建新站点的基石。

### 保持专注

软件开发中最大的危险之一就是“功能蔓延”或“范围蔓延”。假设你有一个有趣功能的想法，它至少与你正在做的工作有些关联，于是你就着手添加它。但一旦那个功能就位，你就会开始构思如何在此基础上进行扩展，用更多的功能和能力来增强它，于是你开始编写越来越多的代码来支持这些功能。最终，你会得到一个庞大、混乱的烂摊子，它已经严重偏离了最初的目标。

然而，当你为 Django 这样的模块化系统编写代码时，通常更容易发现功能蔓延的警示信号，并回到正轨。一个拥有大量功能但 `INSTALLED_APPS` 中只列出了少量应用的复杂站点，通常表明它所使用的一个或多个应用试图承担过多职责。

类似地，Django 应用相对简单的结构——模型、视图、URL，或许还有一些自定义表单或模板标签——如果你试图塞入太多功能，很快就会感到杂乱无章。有时，你确实需要在一个应用中维护大量的模型类或逻辑上的视图与 URL 模式分组，但通常，为了保持如此多代码的有序性而需要做的簿记工作量，会暗示你的应用并没有它本可以做到的那样专注。

作为一般规则，保持正轨最简单的方法是回答一个简单的问题：“这个应用是做什么的？”不要列出每一个功能，只需尝试概括应用的目的。例如，对于博客应用，这个问题的答案可能是：“为网站工作人员提供一个简单的界面，用于在博客中发布文章和链接，并通过标签和主题分类来组织这些文章。”对于 `django.contrib.auth`，答案可能是：“提供一种机制来存储用户账户信息并验证用户身份，以便他们能与网站交互。”

如果你发现这个问题的答案变得很长——在很多情况下超过一两句话——那么可能是时候退一步，评估一下你的应用是否试图同时做太多事情了。

## 第 12 章 ■ 编写可复用的 Django 应用

一旦你有了这种心态，你会发现自己在面对新功能想法时会持怀疑态度。你不会仅仅从这些功能放在网站上会有多酷的角度来思考，还会开始思考它们与你应用目的的关系。这使得剔除那些不属于应用核心的功能变得容易得多，要么拒绝它们，要么将它们归档，留待其他地方实现。

### 高度专注应用的优势

一旦你开始以这种高度专注的方式开发应用，你会发现复用它们要容易得多。例如，一个专注的应用通常设置和安装起来要简单得多，因为你通常不必担心设置大量的模板，或者跟踪（并可能培训你的网站工作人员使用）大量新的数据模型。

你还会发现，当你遇到确实需要添加新功能或构建更多灵活性的情况时，调整一个专注的应用要容易得多，因为你通常需要审查和编辑的代码更少，而且这些代码通常组织得很好。许多极其有用的 Django 应用只由三四个简短的代码文件组成。

最后，你会注意到，处理应用试图解决的真实、具体问题时，你会突然轻松得多。当你不再需要在单个应用中维护大量不相关的功能时，你就可以更深入地审视其特定的问题领域，并提出更全面、更灵活的解决方案。

这方面的一个很好的现实例子是，扩展我在第 9 章中介绍的简单用户注册系统，当时是为了教你 Django 的表单处理系统。人们很容易从系统的基本注册表单和视图开始，然后开始添加与用户注册过程关系不大的功能。例如，你可以让用户填写特定于站点的用户资料，或设置偏好来控制网站如何呈现给他。

然而，这就是功能蔓延的开始。尽管用户资料和偏好系统是重要且有用的功能，但它们与用户注册过程本身关系不大，而仅仅是把注册过程做对，本身就可能已经足够复杂了。

另一方面，一个与注册过程更相关的功能可能是明确的激活步骤，即你向新用户发送一封电子邮件，指示她确认账户。

此外，如果你需要在多个站点上实现用户注册，你可能需要指定不同的方式来收集初始账户信息。例如，有些站点可能需要新用户阅读并同意服务条款或其他政策，而另一些站点则可能对注册用户有资格限制。最后，许多站点还希望采取某种方式防止垃圾机器人自动注册。许多垃圾机器人可以自动通过基于电子邮件的激活系统，因此你可能需要在注册流程中添加额外的环节，例如可选地生成一张包含某些文字的图片，并要求新用户阅读并输入图片中的文字到表单字段中。

这是应用开发中常见的场景：即使是乍看之下简单的事情，其表面之下也可能潜藏着大量复杂性。让你的应用保持高度聚焦，将有助于你集中精力处理这些复杂性，从而避免最终只得到最初想要解决问题的部分方案。

### 开发多个应用

任何给定的应用都应专注于做好一件事，这只是用小型、自包含的部件构建复杂系统过程的一半。另一半理念是，你应该从一个初始想法出发，最终开发出多个应用，分别实现该想法的不同部分。

从某种程度上说，这是开发高度聚焦应用的自然结果。如果你不允许自己在某个应用中陷入功能蔓延，你自然会得到一份你希望拥有、但逻辑上不属于该应用的功能列表。那么，显而易见的下一步就是，为你想实现的功能开发一个具有适当聚焦点的独立应用。

养成每当需要实现一组新功能时就“衍生”出新应用的习惯，起初可能有些棘手，这不仅因为容易陷入功能蔓延的陷阱，还因为人们极易将 Web 开发等同于“一个应用对应一个网站”。

当然，有时这并非坏主意。例如，许多流行的现成博客工具就采用这种方法，不仅提供条目和链接等基本功能，还提供自己的管理界面、用户与认证系统、模板系统等。对于某些情况——比如当某个应用面向非技术或仅中等技术水平的用户，他们只想下载并安装一个软件包就能立即运行网站时——开发一个提供网站所有功能的单一应用可能非常有用。

然而，当你编写的应用旨在被其他开发者（或你自己在不同项目中）使用和复用时，这种开发方法可能是一场灾难。你将很快失去在构建新站点时混合搭配特定功能的能力，通常不得不通过添加系统来为单个大型应用开发插件或其他附加功能来弥补。这只会增加代码的复杂性，以及每次需要添加或复用功能时的工作量。

另一种方法——将网站视为一组高度聚焦的应用的集合，每个应用提供某个特定功能或一组功能——则能带来更大的灵活性，并且通常能促进每个应用内部编写更好的代码，正如你已看到的那样。Django 的设计正是为了适应这种开发风格：

*   Django 并非通过单个单一应用处理所有事情，而是让你指定一个应用列表（`INSTALLED_APPS` 设置）：你还可以通过设置根 URL 配置来指定哪些应用负责哪些功能。

*   Django 不强制特定站点的所有代码都存在于单个特定目录中，而是使用标准的 Python 导入路径来查找你在 `INSTALLED_APPS` 中列出的应用：这避免了将代码绑定到任何特定目录结构，并允许你在多个项目中复用应用的单个副本，而不是要求你无休止地将其复制到新项目目录中，并在修改代码时保持所有副本同步更新。

*   通过诸如 `django.contrib.sites` 中的 `Site` 模型等抽象，Django 鼓励你考虑跨多个站点复用应用，即使这些站点共享一个数据库，甚至可能共享管理界面的单个实例：`django.contrib.admin` 可以通过一个名为 `ADMIN_FOR` 的设置轻松为多个站点提供管理功能，该设置列出了所有待管理站点的设置模块。

这样做的最终效果是，尽管如果你真的下定决心也可以，但试图将所有功能构建到一个大型应用中，往往会让你感觉是在逆水行舟。一旦你开始根据功能逻辑地拆分事物，你会发现开发变得容易得多。

### 划定应用之间的界限

当然，这引出了一个问题：如何判断何时应该拆分某个功能或一组功能，并开始开发一个或多个新的独立应用。在某种程度上，学会识别何时需要衍生新应用是经验之谈，但你可以遵循一些良好的通用准则来辅助决策过程。

需要开始开发一个新的独立应用的最明显标志是，当你发现有一个特定功能或一些相关功能是你想要的，但逻辑上不属于你正在开发的应用时。例如，你可能希望为前几章开发的代码分享应用配备某种形式的公开用户注册系统，但该系统显然不属于该应用，因此你应该单独开发它。

当你考虑至少有些相关的功能组时，这个决策过程会变得稍微棘手一些。上一节关于向注册系统添加用户资料和偏好的讨论就是一个很好的例子，因为所涉及的所有功能都在某种程度上与处理用户账户相关。你可以主张将它们一起处理，因为它们几乎总是被一起使用。大多数情况下，拥有通过公开注册系统让用户注册的站点，也会提供某种用户资料功能或偏好设置供用户使用。

在这些情况下，从*正交性*的角度思考通常很有帮助。一般来说，在软件开发中，如果对一个功能的更改不影响另一个功能，则这两个功能是正交的。因此，用户偏好与用户注册是正交的，因为你可以更改注册流程的工作方式（例如，添加显式的激活步骤或内置反垃圾机器人措施），而无需更改用户配置偏好的方式。当功能像这样明显彼此正交时，它们几乎总是应该属于不同的应用。

最后，**可复用性**可以成为判断某个特定功能是否值得拆分为独立应用的良好标准。如果你能想象在另一个网站上需要使用该功能，并且*仅仅*是该功能，那么它很可能应该被放在一个独立的应用中，以便更容易实现复用。

### 拆分代码分享应用

为了提供一个具有指导意义的示例来应用这些准则，请考虑你在前几章中开发的出租车代码分享应用。你将其开发为一个单一应用，但你可能已经注意到它包含几个可以轻松拆分为独立应用的功能（尽管如果你要公开部署一个实际的代码分享网站，所有这些功能都是必需的）。

例如，你开发的评分系统对于你想要的社交功能来说既实用又必要，但根据前面列出的所有三条准则（无关功能、正交性和可复用性），它将是成为独立应用的有力候选：

• **无关功能**：为用户提供对代码片段进行评分的机制，与应用的核心目的（即首先为用户提供提交和编辑代码片段的手段）关系并不密切。

• **正交性**：评分系统在很大程度上与应用的其他部分正交。例如，你可以将其从简单的“赞”或“踩”评分改为数字评分，或改为用户给出“四星中的三星”等评分的系统，而不会影响人们提交、编辑和收藏代码片段的方式。

• **可复用性**：很容易想象其他网站或项目需要用户对内容进行评分的系统，但未必需要同时具备代码片段功能。

书签系统也是如此，原因几乎完全相同：它与应用的“核心”目的（再次强调，即代码片段功能）无关。它与其他功能正交。并且，为用户提供收藏其喜爱网站内容的能力，在许多不同类型的网站上都会很有用。

### 为灵活性而构建

从逻辑上将功能拆分为多个应用只是实现功能可复用性过程的一部分。正如你已经看到的，很容易想象即使是一个看似“简单”的功能，在不同项目之间也可能存在相当大的差异。联系表单就是一个很好的例子。许多不同类型的网站都需要某种功能，让访问者填写表单并向网站工作人员提交信息，但用例可能千差万别。例如，有些网站可能希望有一个表单，让访问者向网站所有者发送消息以提供反馈或报告问题。其他网站，通常是商业网站，可能希望收集更多信息，甚至可能希望针对不同情况使用不同类型的表单。例如，一个表单可能处理销售咨询，而另一个表单可能处理客户服务请求。还有一些网站可能希望通过垃圾邮件检查（例如使用 Akismet 或其他形式的自动分析）来补充表单的验证规则。

起初，似乎无法开发一个能处理所有这些情况的单一应用（而这只是联系表单用例的一小部分）。你可能会怀疑，你只能硬着头皮，每次使用时都编写一个不同版本的应用。然而，通过一些规划和少量代码，Django 应用可以变得足够灵活，以处理所有这些基于底层主题的变体，甚至更多。

## 第 12 章 ■ 编写可复用的 Django 应用

### 灵活的表单处理

如果你要编写一个联系表单应用，可能会从定义一个简单的联系表单开始，就像这样：

```python
from django import forms
from django.core.mail import mail_managers

class ContactForm(forms.Form):
    name = forms.CharField(max_length=255)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea())

    def save(self):
        message = "%s (%s) wrote:\n\n%s" % (self.cleaned_data['name'],
                                             self.cleaned_data['email'],
                                             self.cleaned_data['message'])
        mail_managers(subject="Site feedback", message=message)
```

一个名为 `contact_form` 的简单视图可以处理这个表单：

```python
from django.http import HttpResponseRedirect
from django.shortcuts import render_to_response
from django.template import RequestContext

def contact_form(request):
    if request.method == 'POST':
        form = ContactForm(data=request.POST)
        if form.is_valid():
            form.save()
            return HttpResponseRedirect("contact/sent/")
    else:
        form = ContactForm()
    return render_to_response('contact_form.html',
                              { 'form': form },
                              context_instance=RequestContext(request))
```

对于最简单的情况，这已经足够了。但当你需要使用不同的表单——例如，带有额外字段或额外验证规则的表单时，该如何处理呢？

最简单的解决方案是记住：Django 视图本质上就是一个函数，你可以定义它来接受任何你需要的额外参数。你可以向视图添加一个新参数来指定要使用的表单类，并且在需要从视图内部实例化表单时引用该参数：

```python
def contact_form(request, form_class):
    if request.method == 'POST':
        form = form_class(data=request.POST)
        if form.is_valid():
            form.save()
            return HttpResponseRedirect("contact/sent/")
    else:
        form = form_class()
    return render_to_response('contact_form.html',
                              { 'form': form },
                              context_instance=RequestContext(request))
```

你可以通过为新参数提供默认值来稍微改进一下：

```python
def contact_form(request, form_class=ContactForm):
```

这正是 Django 通用视图中许多可选参数的工作方式：视图函数接受大量参数，并提供合理的默认值。然后，如果你需要稍微改变行为，只需传递相应的参数即可。

如果你正在开发一个希望通过表单处理销售咨询的商业网站，你可以定义一个表单类来处理——或许叫做 `SalesInquiryForm`——然后设置一个像这样的 URL 模式：

```python
url(r'^inquiries/sales/$',
    contact_form,
    { 'form_class': SalesInquiryForm },
    name='sales_inquiry_form'),
```

你在这里传递的 `form_class` 参数会覆盖 `contact_form` 视图中的默认值，并且——只要你记得在 `SalesInquiryForm` 类中定义 `save()` 方法——它就能正常工作。如果你需要多种不同类型的表单，你可以多次复用 `contact_form` 视图，每次传递不同的 `form_class` 参数，这与之前通过传递不同参数集来复用通用视图的方式非常相似。

### 灵活的模板处理

当然，仅仅更改表单类可能帮助不大，因为视图总是使用同一个模板——`contact_form.html`——来渲染它。但同样，你可以对视图做一个小改动，为模板处理增加一些灵活性。在这种情况下，你可以直接模仿 Django 的通用视图，它们都接受一个名为 `template_name` 的参数来覆盖它们默认使用的模板：

```python
def contact_form(request, form_class=ContactForm,
                 template_name='contact_form.html'):
    if request.method == 'POST':
        form = form_class(data=request.POST)
        if form.is_valid():
            form.save()
            return HttpResponseRedirect("contact/sent/")
    else:
        form = form_class()
    return render_to_response(template_name,
                              { 'form': form },
                              context_instance=RequestContext(request))
```

然后你可以更改 URL 模式来指定一个不同的模板：

```python
url(r'^inquiries/sales/$',
    contact_form,
    { 'form_class': SalesInquiryForm,
      'template_name': 'sales_inquiry.html' },
    name='sales_inquiry_form'),
```

能够同时更改视图使用的表单以及用于显示该表单的模板，这为复用此视图提供了极大的灵活性。现在，你可以轻松设置多个表单，并为每个表单定制模板，添加任何你想要的具体展示或说明。

### 灵活的表单后处理

这里还缺少一件事：无论你向视图传递什么参数，它在成功提交后总是会重定向到 URL `contact/sent/`。让我们通过添加最后一个名为 `success_url` 的参数来解决这个问题：

```python
def contact_form(request, form_class=ContactForm,
                 template_name='contact_form.html',
                 success_url='contact/sent/'):
    if request.method == 'POST':
        form = form_class(data=request.POST)
        if form.is_valid():
            form.save()
            return HttpResponseRedirect(success_url)
    else:
        form = form_class()
    return render_to_response(template_name,
                              { 'form': form },
                              context_instance=RequestContext(request))
```

现在，你可以完全控制显示、验证和处理表单的整个过程：

```python
url(r'^inquiries/sales/$',
    contact_form,
    { 'form_class': SalesInquiryForm,
      'template_name': 'sales_inquiry.html',
      'success_url': 'inquiries/sales/sent/' },
    name='sales_inquiry_form'),
```


'template_name': 'sales_inquiry.html',

'success_url': 'inquiries/sales/sent/' },

name='sales_inquiry_form'),

现在，你可以处理前面列出的所有情况——不同的表单组合、额外字段和额外验证——只需向 `contact_form` 视图传递正确的参数即可，这与你向 Django 通用视图传递参数的方式完全相同。你还可以通过模仿通用视图接受的其他一些常见参数来为这个视图增加更多灵活性。例如，支持 `extra_context` 参数会很方便，这样可以使额外的自定义模板变量可用。

当然，重要的是不要过度，添加太多参数以至于视图变得过于复杂而难以使用或编写，并且支持大量可选参数可能会很棘手。灵活性和复杂性之间的平衡会因情况而异，但你应该尝试至少支持几个参数。虽然你不必为它们使用以下名称，但选择一组标准的参数名称并坚持使用，将大大提高代码的可读性。此外，在编写视图时，最好给你的参数起与 Django 通用视图接受的类似参数相同的名称。在我自己的应用中，我通常尝试至少支持以下参数：

*   `form_class`，当我编写处理表单的视图时

*   `success_url`，当我编写成功处理（例如表单）后重定向的视图时

*   `template_name`，与通用视图相同

*   `extra_context`，也与通用视图相同

此外，我总是确保使用 `RequestContext` 进行模板渲染。这既启用了标准的上下文处理器集（它们会向上下文中添加内容，比如当前登录用户的身份），也启用了任何已添加到站点设置中的自定义上下文处理器。

## 灵活的 URL 处理

在前面的例子中，`success_url` 参数的默认值是一个硬编码的 URL。然而，在本书中你开发的应用里，你一直努力避免这样做。例如，在模型中，当你定义 `get_absolute_url()` 时，你总是使用 `permalink()` 装饰器来确保它基于当前的 URL 配置执行反向 URL 查找。而在你的模板中，你看到了如何使用 `{% url %}` 标签来执行类似的反向 URL 查找，并确保你总是输出正确的链接 URL。

你尚未在视图中遇到此问题，但到目前为止你看到的两种解决方案在此上下文中均不适用。不过，还有另一个函数可以实现你的需求：`django.core.urlresolvers.reverse()`。这实际上是 `permalink()` 装饰器和 `{% url %}` 标签的底层机制。使用 `reverse`，你可以轻松引用任何 URL 模式，并让它自动查找并生成正确的 URL。例如，如果你设置了一个名为 `contact_form_sent` 的 URL 模式，你可以像这样重写 `contact_form` 视图的参数列表（当然，前提是已导入 `reverse()`）：

```python
def contact_form(request, form_class=ContactForm,
                 template_name='contact_form.html',
                 success_url=reverse('contact_form_sent')):
```

而正确的 URL 将通过实时 URLConf 模块的反向查找自动填充。

每当你需要引用或返回一个 URL 时，都应始终使用适合当前编写场景的反向查找工具：

-   `django.db.models.permalink()`：在编写模型的 `get_absolute_url()` 方法或模型上其他返回 URL 的方法时，使用此装饰器。

-   `{% url %}`：在编写模板时使用此标签。

-   `django.core.urlresolvers.reverse()`：在任何其他 Python 代码中使用此函数。

为了使反向查找更易用，应用程序中包含的任何 URLConf 模块都应为所有 URL 模式指定有意义的名称（最好以应用程序名称作为前缀，以避免名称冲突，就像你之前对 `cab_snippet_detail` 等 URL 模式名称所做的那样）。

## 利用 Django 的 API

同样值得注意的是，Django 的许多自有 API 都以相同或极其相似的方式，适用于多种不同类型的模型。例如，无论 Django QuerySet 最终查询的是哪个模型，它都具有相同的方法——`all()`、`filter()`、`get()` 等。这意味着你通常可以编写接受 QuerySet 作为参数并直接对其应用标准方法的代码。

### 警告：QuerySet 求值

请记住，每个 QuerySet 对象仅对其查询进行一次求值并执行。之后，它只会存储其结果的一个副本。在许多情况下，这不会成为问题，因为你的代码会调用诸如 `filter()` 之类的方法，这些方法会修改原始 QuerySet，并在你请求结果时强制进行新的查询。

但是，如果你不修改 QuerySet，则应调用其 `all()` 方法，并使用它返回的新 QuerySet 对象。这将防止因已求值的 QuerySet 包含过时结果而可能产生的任何问题。

类似地，你可以使用在第 9 章中看到的 `ModelForm` 辅助工具，快速轻松地生成用于添加或编辑任何类型对象的表单。由于 `ModelForm` 对任何模型的工作方式都相同（尽管诸如 `exclude` 功能之类的自定义通常是在每个模型的基础上填写的），因此你可以将其与多个模型中的任何一个一起使用，即使你事先不知道将要处理哪个模型。

## 保持通用性

除了编写接受可选参数以自定义其行为的视图之外，你还可以通过不将非视图代码绑定到特定模型或特定工作方式，来为其构建灵活性。为了理解我的意思，回想一下博客应用程序：当你添加评论审核功能时，你做出了一些限制其灵活性的假设。该案例的解决方案是改用 Django 内置的审核系统，该系统被设计为真正通用的。

尽管 Django 的审核系统比你最初为博客编写的评论审核功能要复杂一些，但它带来了令人难以置信的灵活性。你可以为允许评论的每个模型设置不同的审核规则，并且当你需要支持 `CommentModerator` 类中代码未涵盖的自定义审核规则时，你可以对其进行子类化，为你的自定义审核规则编写适当的代码，然后使用该子类来处理你的评论审核。

这是 Django 应用程序开发中反复出现的一种情况：一个最初与特定应用程序甚至特定模型绑定的功能，后来被发现在其他上下文中也很有用，因此被重写为通用功能。事实上，这正是 Django 的评论审核系统的开发方式。它最初是一段与某个特定的第三方博客应用程序紧密耦合的代码，后来演变成一个可以与任何应用程序中的任何模型配合使用的通用审核系统。此时，它被分离出来，成为一个独立的（仍然是第三方的）应用程序，旨在增强和扩展 Django 的评论系统。该应用程序后来变得非常流行，因此在 Django 1.1 中，审核功能被直接整合到了 `django.contrib.comments` 中，这是它们最合乎逻辑的位置。

## 分发 Django 应用程序

一旦你编写了一个可以轻松复用的应用程序，最后一步就是使其易于分发。即使你从未打算公开发布你编写的应用程序，完成这一步仍然很有用。你将得到一个打包精美的应用程序版本，可以轻松地从一台计算机复制到另一台计算机，并且拥有一个简单的安装机制，从而确保应用程序最终位于 Python 导入路径上的某个位置。

创建易于分发的 Django 应用程序的第一步是确保你将应用程序开发为一个可以直接位于 Python 导入路径上的模块，而不是一个需要放在项目目录内的模块。以这种方式开发可以更轻松地将应用程序副本从一台计算机移动到另一台计算机，或者让多个项目使用同一个应用程序。你会记得，你在本书中构建的最后两个应用程序都遵循了这种模式，通常，你应该始终以这种方式开发独立的应用程序。

### 警告：与项目紧密耦合的代码

有时你会遇到与特定项目紧密耦合的代码。例如，编写一个处理网站首页的视图，并且该视图处理的需求是如此特定于站点，以至于在其他项目中复用该视图是没有意义的，这种情况比较常见。

如果你愿意，可以将此类代码放在项目目录内的应用程序中，但请记住，对于此类常见情况，并不需要应用程序。Django 不要求视图函数位于应用程序模块内（例如，Django 自己的通用视图就不在应用程序模块内）。因此，你可以直接将特定于项目的视图放在项目内部。只有在你还定义了模型或自定义模板标签时，才需要创建应用程序。

### Python 打包工具

由于 Django 应用程序只是 Python 代码的集合，因此你应该直接使用标准的 Python 打包工具来分发它。Python 标准库包含 `distutils` 模块，它提供了你所需的基本功能：创建包、安装包以及向 Python 包索引注册（如果你想向公众分发你的应用程序）。


**235**

使用 `distutils` 的主要方式是编写一个脚本——通常称为 `setup.py`——其中包含有关你的包的一些信息。然后你将使用该脚本生成包。在最简单的情况下，这是一个三步过程：

**1.** 在一个临时目录中（不在你的 Python 导入路径上），创建一个空的 `setup.py` 文件以及你的应用程序目录的副本，其中包含其代码。

**2.** 用适当的信息填写 `setup.py` 脚本。

**3.** 运行 `python setup.py sdist` 来生成包；这会创建一个名为 `dist` 的目录，其中包含该包。

**警告：持续打包的设置**

这个过程的一个小麻烦是，作为包的开发者，你必须将应用程序代码的副本放在与 `setup.py` 文件相同的目录中；否则，你将无法生成包。（如果你只是安装别人生成的包，则无需这样做。）虽然临时复制一份应用程序代码以便创建包很容易，但反复这样做可能会很繁琐。相反，我经常维护一个永久的目录结构，为我维护的每个包设置一个目录。在每个目录中，都有 `setup.py` 脚本、任何其他与打包相关的文件以及实际的应用程序代码。然后，我在 Python 导入路径上的一个目录中放置一个指向应用程序代码的链接（在 UNIX 系统上是符号链接，在 Windows 上是快捷方式）。

我发现这对于处理随时间演变的应用程序（因此需要为不同版本多次打包）来说要容易得多。你可以随意使用类似的技术或进行实验，以找到适合你的设置。

另一种常见的分发 Python 包的方法使用一个名为 `setuptools` 的系统。`setuptools` 与 `distutils` 有一些相似之处——两者都使用一个名为 `setup.py` 的脚本，并且使用该脚本创建和安装包的方式相同。但 `setuptools` 在标准 `distutils` 之上增加了大量功能，包括指定包之间依赖关系的方法，以及自动下载和安装包及其所有依赖项的方法。你可以在线了解更多关于 `setuptools` 的信息，网址是 [`peak.telecommunity.com/DevCenter/setuptools`](http://peak.telecommunity.com/DevCenter/setuptools)。不过，我们在这里的示例中使用 `distutils`，因为它是 Python 标准库的一部分，因此不需要你安装任何额外工具来生成包。

**使用 distutils 编写 setup.py 脚本**

为了了解 Python 的标准 `distutils` 库是如何工作的，让我们逐步完成一个简单应用程序的打包过程。进入一个*不在*你的 Python 导入路径上的目录，并在其中放置以下内容：

• 一个名为 `setup.py` 的空文件

• 一个名为 `hello.py` 的空文件

**236**

第 12 章 ■﻿ 编写可重用的 Django 应用程序

在 `hello.py` 中添加以下代码：

```python
print "Hello! I'm a packaged Python application!"
```

显然，这不是有史以来最有用的 Python 应用程序，但现在你已经有了一些代码，可以看看如何在 `setup.py` 中编写打包脚本：

```python
from distutils.core import setup

setup(name="hello",

      version="0.1",

      description="一个简单的打包 Python 应用程序",

      author="你的名字",

      author_email="你的电子邮件地址",

      url="你的网站 URL",

      py_modules=["hello"],

      download_url="下载此包的 URL")
```

现在你可以运行 `python setup.py sdist`，这会创建一个 `dist` 目录，其中包含一个名为 `hello-0.1.tar.gz` 的文件。这是一个 Python 包，你可以将其安装在任何安装了 Python 的计算机上。安装过程很简单：解压该包（该文件是一个标准的压缩归档文件，大多数操作系统都可以解压），它会创建一个名为 `hello-0.1` 的目录，其中包含一个 `setup.py` 脚本。在该目录中运行 `python setup.py install` 会将包安装到 Python 导入路径上。

当然，这是一个非常基础的示例，但它展示了创建 Python 包所需的大部分知识。`setup.py` 文件中 `setup` 函数的各种参数提供了关于包的信息，其余工作由 `distutils` 完成。只有当你的应用程序由多个模块或子模块组成，或者它还包含需要包含在包中的非 Python 文件（例如文档文件）时，才会变得复杂。

要处理多个模块或子模块，你只需在 `py_modules` 参数中列出它们。例如，如果你有一个名为 `foo` 的应用程序，其中包含一个名为 `foo.templatetags` 的子模块，你可以使用以下参数告诉 `distutils` 包含它们：

```python
py_modules=["foo", "foo.templatetags"],
```

`setup` 脚本期望 `foo` 模块与其位于同一目录中，因此它会在 `foo` 内部查找 `foo.templatetags` 以进行包含。

**包中应包含的标准文件**

当你创建前面的示例包时，`setup.py` 脚本可能会抱怨找不到一些标准文件。虽然从技术上讲它们不是必需的，但 Python 包通常会包含几个文件，当它们缺失时 `distutils` 会发出警告。至少，你应该在你计划分发的任何包中包含两个文件：

• **一个名为 LICENSE 或 LICENSE.txt 的文件**：应包含版权信息。对于许多 Python 包来说，这只是一个标准开源许可证的副本，其中适当填写了作者姓名。

• **一个名为 README 或 README.txt 的文件**：应提供一些关于包、其内容以及文档或更多信息指引的基本人类可读信息。

第 12 章 ■﻿ 编写可重用的 Django 应用程序

**237**

你可能还会在许多包中找到这些其他常见文件：

• **AUTHORS 或 AUTHORS.txt**：对于由贡献者团队开发的软件，这通常是所有贡献过代码的人员列表。对于大型项目，这可能会变得相当庞大。例如，Django 的 `AUTHORS` 文件列出了所有为该项目贡献过代码的人员，长达数百行。

• **INSTALL 或 INSTALL.txt**：通常包含安装说明。尽管所有 Python 包都提供标准的 `setup.py install` 机制，但某些包可能还提供替代安装方法或包含针对特殊情况的详细说明。

• **CHANGELOG 或 CHANGELOG.txt**：通常包含应用程序历史的简要摘要，记录每个发布版本之间的更改。

在 Python 包中包含这类文件相当容易。虽然 `setup.py` 脚本指定了要打包的 Python 模块，但你可以将此类附加文件列在一个名为 `MANIFEST.in` 的文件中（与 `setup.py` 位于同一目录）。该文件的格式非常简单，通常如下所示：

```
include LICENSE.txt
include README.txt
include CHANGELOG.txt
```

每个 `include` 语句单独占一行，并指定要包含在包中的文件名。对于高级用法，例如打包一个文档文件目录，你可以使用 `recursive-include` 语句。例如，如果文档文件位于名为 `docs` 的目录中，你可以使用以下语句将它们包含在包中：

```
recursive-include docs *
```

**为应用程序编写文档**

最后，一个可分发、可重用的 Django 应用程序最重要的部分之一就是良好的文档。我之前没有过多谈论文档，因为我主要关注代码，但每当你编写可能被其他人使用（或者你可能在一段时间不看后需要再次使用）的代码时，文档是必不可少的。

在你的应用程序包中包含一些文档文件是你可以做、也经常应该做的事情。通常你可以假设其他开发者了解 Python 和 Django 的工作原理，因此你无需记录诸如如何使用 `setup.py install` 或如何将应用程序添加到 Django 项目的 `INSTALLED_APPS` 列表等内容。然而，你应该解释你的应用程序是做什么的以及它是如何工作的，并且至少应该对以下各项给出一个概要说明：

• 你的应用程序提供的所有模型、它们的预期用途，以及你为它们设置的任何自定义管理器或有用的自定义方法

• 你的应用程序中的视图列表，以及它们期望的模板名称和在模板上下文中提供的任何变量

• 你提供的任何自定义模板标签或过滤器的列表，以及它们的功能

• 你提供的任何自定义表单的列表及其用途

• 你的应用程序所依赖的任何第三方 Python 模块或 Django 应用程序的列表，以及如何获取它们的信息

除了这些概要说明之外，或者更常见的是，作为这些概要说明的前置步骤，你还应该直接在代码中包含文档。Python 通过为你的 Python 模块、类和函数提供*文档字符串*，使得在编写代码的同时提供文档变得很容易。文档字符串只是一个文本字符串，作为模块、类或函数定义中的第一个内容。要查看其工作原理的示例，请启动 Python 解释器并输入：

```
>>> def add(n1, n2):
...     """
...     将两个数相加并返回结果。
...
...     """
...     return n1 + n2
...
```

这定义了一个简单的函数并为其提供了一个文档字符串。你使用三引号（文档字符串开头和结尾的 `"""`），因为 Python 允许三引号字符串跨越多行。

文档字符串在三个主要方面非常有用：

• **任何阅读你代码的人都可以看到文档字符串并从中获取额外信息**：这是可能的，因为它们直接包含在代码中。

• **Python 的自动帮助工具知道如何读取文档字符串并向你显示有用的信息**：在前面的示例中，你可以在解释器中输入 `help(add)`，Python 会显示函数的参数签名并打印其文档字符串。

• **其他工具可以读取文档字符串并将其自动组装成多种格式的文档**：例如，一些标准或半标准工具可以通读整个应用程序，并从文档字符串中以 HTML 或 PDF 格式打印出组织良好的文档。

### Django 内显示的文档

最后一点尤其重要，因为 Django 可以筛选你的代码以查找文档字符串，并使用它们向用户显示有用的文档。管理界面通常包含一个标有“文档”的链接（位于主页的右上角），该链接会将用户带到一个页面，列出 Django 可以生成的所有文档（如果必要的 Python 文档工具可用；详情请参阅下一节）。

这包括：

• **所有已安装模型的列表，按它们所属的应用程序组织**：对于每个模型，Django 会显示一个表格，列出模型上定义的字段和任何自定义方法，以及模型类的文档字符串。

• **所有 URL 模式及其映射到的视图的列表**：对于每个视图，Django 会显示其文档字符串。

• **所有可用的模板标签和过滤器的列表，包括 Django 自身内置的以及已安装应用程序中包含的任何自定义标签库**：对于每个标签或过滤器，Django 会显示其文档字符串。

最后，为你的代码提供良好的文档字符串可以让你在生成应用程序的独立文档时抢占先机。无论如何，编写有用的文档字符串都是一个好习惯，因为 Python 中有很多工具都会用到它们。一旦你有了这些文档字符串，你就可以将它们复制到文件中，作为独立的参考文档与你的应用程序一起分发。

### 需要记录什么

一般来说，你应该慷慨地为代码中的类和函数编写文档字符串。拥有不需要的文档总比需要文档时却没有要好。通常，唯一*不应该*担心为某物提供文档字符串的情况是当你编写标准且众所周知的内容时。例如，你不需要为模型的 `get_absolute_url()` 方法提供文档字符串，因为这是在模型上定义的标准方法，你可以相信阅读你代码的人会知道它为什么存在以及它的作用。然而，如果你提供了一个自定义的 `save()` 方法，你通常*应该*记录它，因为对其提供的任何特殊行为的解释将对阅读你代码的人有用。

通常，一个好的文档字符串会简要概述相关代码的功能。例如，类的文档字符串应该解释该类代表什么，以及它预期如何使用。函数或方法的文档字符串应该解释它的功能，并提及对参数或返回值的任何约束。

此外，在编写文档字符串时，你应该牢记以下特定于 Django 的事项：

• **模型类应包含有关附加到模型的任何自定义管理器的信息**：但是，它们不需要在文档字符串中包含字段列表，因为这是自动生成的。

• **视图函数的文档字符串应始终提及将要使用的模板名称**：此外，它们还应提供模板可用的变量列表。

• **自定义模板标签的文档字符串应解释标签期望的语法和参数**：理想情况下，它们还应至少给出一个标签如何工作的示例。

在管理界面中，如果你安装了 Python 的 `docutils` 模块（如果你的计算机上尚未安装，可以从 [`docutils.sourceforge.net/`](http://docutils.sourceforge.net/) 获取），Django 可以自动为你格式化大部分此类文档。`docutils` 包包含一种名为 reStructuredText（通常缩写为 reST）的轻量级语法，Django 知道如何将其转换为 HTML。如果你愿意，可以在文档字符串中使用这种语法来获得格式良好的文档。

Django 还使用了 reST 语法的一些自定义扩展，使你可以轻松引用 Django 特定的元素，例如模型类或视图函数。要了解其工作原理，请考虑一个可能放入你的 `coltrane` weblog 应用程序中的简单视图：

```python
def latest_entries(request):
    return render_to_response('coltrane/entry_archive.html',
                              { 'latest': Entry.objects.all()[:15] })
```

现在，你永远不需要编写这个视图，因为 Django 提供了一个服务于相同目的的通用视图，但你可以用它来展示一些文档技巧。以下是带有有用文档字符串的相同视图：

```python
def latest_entries(request):
    """
    最近发布的 15 条条目的视图。这类似于
    :view:`django.views.generic.date_based.archive_index`
    通用视图。

    **模板：**

    ``coltrane/entry_archive.html``

    **上下文：**

    ``latest``
    :model:`coltrane.Entry` 对象的列表。
    """
    return render_to_response('coltrane/entry_archive.html',
                              { 'latest': Entry.live.all()[:15] })
```

这里发生的大部分事情都相当简单：在 HTML 格式的文档中，换行符会变成段落分隔符；双星号会变成标题的粗体文本；上下文变量列表会变成一个 HTML 定义列表，其中变量名 `latest`（用反引号包围）会以等宽字体显示。

**注意：学习 reStructuredText**

对于大多数用途，你不需要了解比示例中更多的 reST 语法。不过，如果你想了解更多，完整的入门指南和详尽的文档（正如你对一个[旨在让文档编写变得简单的工具](http://docutils.sourceforge)所期望的那样）可以在线获取，网址是 `http://docutils.sourceforge.net/docs/user/rst/quickstart.html`。`docutils` 包还包含一些工具，用于读取用 reST 语法编写的文件，并生成格式良好的 HTML 或其他格式的输出。这是一个非常实用的工具，值得熟悉，并且它可以扩展到大型文档项目。例如，我最初就是用 reST 语法编写和编辑本书的文本，然后才将其翻译成其他格式出版。

第 12 章 ■ 编写可复用的 Django 应用

**241**

然而，这里发生了两个特殊的事情：提到了一个通用视图，以及提到了 `Entry` 模型。它们利用了 Django 特定的扩展，并分别被转换为指向通用视图文档和 `Entry` 模型文档的链接。

除了上一个示例中展示的 `:view:` 和 `:model:` 快捷方式外，还有另外三个可用：

• `:tag:`：其后应跟模板标签的名称。它会链接到该标签的文档。

• `:filter:`：其后应跟模板过滤器的名称。它会链接到该过滤器的文档。

• `:template:`：其后应跟模板名称。它会链接到一个页面，该页面要么显示你项目中 `TEMPLATE_DIRS` 设置中可以找到该模板的位置，要么在找不到模板时什么也不显示。

**展望未来**

关于如何开发 Django 应用以最大限度地利用和复用它们，还有很多可以说的，但我在这里介绍的内容是一个很好的起点。

学习何时将这些通用原则应用于特定应用——以及同样重要的是，何时*不*应用它们（软件开发没有放之四海而皆准的规则）——最好通过编写和使用 Django 应用的经验来实现。考虑列出一些你感兴趣的应用想法，并尝试其中几个，即使你最终从未在任何严肃的场景中使用它们。随时可以回过头来修改你在本书中构建的应用。有很大的空间来扩展它们并添加新功能，甚至可以从它们中衍生出全新的应用。此外，请记住，已经有一个由 Django 应用组成的完整生态系统，它们已经编写完成并可以在线获取，为你提供了大量可供学习的代码库。

永远记住，Django 拥有一个庞大而友好的开发者和用户社区，他们会在邮件列表和聊天室中回答问题。所以，每当你遇到难题时（我们都会偶尔遇到难题），你可以向他们寻求帮助。

最重要的是，记住我在第 1 章中提到的，当你第一次接触 Django 时：Django 的工作是通过让你摆脱传统上作为开发过程一部分的所有繁琐和重复的忙碌工作，让 Web 开发再次变得*有趣*。所以，找一两个你喜欢的想法，让 Django 为你处理繁重的工作，然后尽情享受编写代码的乐趣吧。

索引

**符号**

应用

`#`（井号）用于 Python 注释，13

为灵活性而构建，228

`% extends %` 标签，99

开发多个应用，226–228

`?P` 结构，66

与 Django 中的项目对比，44–45

`__import__()` 函数, 117

将其分离的理由, 228

`_*init*_.py` 文件, 7, 27

认识到需要拆分出新模块, 227

`_*unicode* ()` 方法, 34, 62, 198

开发可复用模块的技术, 224

`*default*`管理器, 120

高度聚焦, 225

`+=`（加等于）在 `Link` 模型中, 85

单元测试, 219–221

`% for %` 循环, 108–109

`archive_day`, 71

`% free_comment_form %` 标签, 126

`archive_index`, 71

`% if_bookmarked %` 模板标签, 191–192

`archive_month`, 71

`% load %` 标签, 128

`archive_year`, 71

`% url %` 模板标签, 102, 232

参数，为新参数提供默认值，

500 内部服务器错误, 78

230

`as_li()` 方法, 183

**A**

`as_p()` 方法, 182

抽象继承, 124

`as_table()` 方法, 182–183

激活脚本, 211

`as_ul()` 方法, 182

`add()` 函数，参数, 79

关联数组, 27

`add_snippet` 视图, 178–179, 184

Atom 订阅源, 140–141, 147

管理应用

`AUTHORS/AUTHORS.txt` 文件, 237

向其中添加新平面页面, 15–16

模板与, 24–25

**B**

管理文档系统, 22

`base_entries.html` 模板, 103

管理表单

`base_links.html` 模板, 104

用于添加分类, 51

`base_tags.html` 模板, 104

用于搜索关键词, 36

`BaseCommentAbstractModel`, 123

管理界面，向其中添加分类, 51

`base.html` 模板, 98

`admin/` URL 模式, 13

二分查找功能（版本控制系统）, 221

`admin/change_form.html` 模板, 25

Bitbucket, 208

`admin/flatpages/change_form.html` 模板

空白字段与空值字段, 54

plate, 25

`block.super` 变量, 99

`admin/flatpages/flatpage/change_form.html`

博客

模板, 25

在 `body` 标签中添加块, 102

管理界面

`blog_url` 关键字参数, 132

首页, 13

填充其头部, 101

模板/目录被其使用, 19

侧边栏块, 109

`admin.py` 文件, 156

`Bookmark` 模型

`ADMINS` 设置, 136

查询用户的书签, 188

`aggregate` 方法, 199

对其运行查询, 188

聚合查询, 160

`bookmark_set` 属性, 188

`Akismet` API 密钥, 131

书签功能

`Akismet` 类

基础书签视图, 188

导入, 132

删除书签, 189

方法, 132

代码片段, 187–188

`annotate` 方法, 161

布尔字段, 56

API, Django, 233

花括号, 在模板标签中使用, 126

**243**

**244**

索引

宣传网站, 9

逗号, 尾部, 20

构建工具, 212–214

评论模型, 123

字节码, Python 存储, 8

评论审核员, 130

`comment_check()` 方法, 133

**C**

在 `akismet` 模块中, 132

`cab` 应用, 149–150

期望的参数, 132

`cab/models.py`, 187

评论功能, 123

`cab/snippet_form.html` 模板, 184

评论审核功能, 134

`cab/templatetags/snippets.py`, 192

评论审核系统, 特性,

`cab/urls/popular.py`, 163

138–140

`cab/urls/snippets.py`

`CommentModerator` 类, 233

向其中添加新的 URL 模式, 182

评论

修改导入行, 184

允许和禁止, 56

`cab/views` 文件, 188–189

应用 (Django), 124–125

`cab/views/popular.py`, 163

评论标签库, 125

`cab/views/snippets.py` 文件

评论提交系统, 129

添加用于编辑代码片段的导入, 183

电子邮件通知, 135

完成, 185

审核, 129

分类

Python, 13

分类模型, 95

检索和显示, 127

分类对象, 85

表单中的 `commit=False`, 182

`CategoryAdmin` 类, 50

编译函数

显示时的注意事项, 108

更改为检索模型类, 118

循环遍历, 108

错误检查, 119

为其设置视图, 84–85

更改时的问题, 118

链接模型的分类, 77

为 `% if_bookmarked %` 标签编写, 193

分类化订阅源

具体继承, 124

向导入语句添加项目, 144

`connect` 方法, 130

相关问题, 144

`contact_form` 视图

为其编写订阅源类, 144

参数, 重写, 232

`change_form.html` 模板, 25

传递正确参数的效果,

`CHANGELOG/CHANGELOG.txt` 文件, 237

231–232

`CharField`, 57

联系表单应用

`choices` 选项, 57

为灵活性构建, 228–229

`clean()` 方法, 171

灵活的表单后处理, 231–232

`clean()` 验证方法, 168

用于处理的简单视图, 229

`clean_username()` 方法, 167

`Context` 类, 27

`cleaned_data` 字典, 171

上下文处理器函数, 111, 196

CMS 项目

转换程序, HTML, 60

选择模板目录，19–20

`count()` 方法（`QuerySet`），40

自定义简单模板，23

`create()` 方法，176

整合，12–18

`create_user()` 方法，169

创建 `cms` 子目录，6

跨站请求伪造（CSRF），189–190

`code`

自定义标签

与项目耦合，234

创建简单标签，113

用于添加代码片段的表单，174–176

注册新标签，114

使用版本控制系统追踪，205–209

为标签编写编译函数，113

`coltrane` 目录，65–66

`coltrane_tags.py` 文件，114

**D**

`coltrane/entry_archive_year.html` 模板，

数据库

105

`DATABASE` 设置，9–10, 217

`coltrane/entry_archive.html` 模板，104

使用不同的数据库，10

`coltrane/entry_detail.html` 模板

`weblog` 应用的日期过滤器，66

向模板添加评论表单头部，125

基于日期的归档，70

创建模板，68

Django 支持的基于日期的约束，

编辑模板，99

55

`coltrane/link_detail.html` 模板，99, 111

`datetime` 类，53

索引

**245**

`datetime` 模块，154

`django.template` 模块，18

`DateTimeField`，53

`django.template.Context` 类，196

`.db` 文件扩展名，10

`django.template.loader.select_template`，

`DEBUG` 设置（Django），218–219

25

装饰器，74

`django.template.Node`，114

`def` 关键字，28

`django.template.Template` 类，112

`default.html` 文件，20

`django.utils.encoding.smart_str()` 函数

`del.icio.us`，77

，80, 133

`Delicious`，77–78

`django.views.generic.date_based` 模块，

部署工具，214–215

70

Django 开发流程

`django.views.generic.list_detail` 模块，86

设置中的相对路径，217–218

在开发流程中显示的文档，238–239

随环境变化的设置，218–219

平面页面示例，20

数据库查询的处理，94

安装，4–5

单元测试应用，219–221

介绍，5

无项目开发，215–216

展望，8

`distinct()` 方法，38

分发 Django 应用，234

打包版本 vs. 开发代码，4

`distutils` 模块

加载模板的流程，112

用于分发 Django 应用，234

服务器错误页面，17

使用 `distutils` 编写 `setup.py` 脚本，235–236

在开发流程中设置数据库，8, 11

`div` 标签（元素），100–101

使用 reST 语法的自定义扩展

Django

，240

访问设置文件, 80

Django 应用

API, 233

分发, 234

构建第一个站点, 9

文档中应包含的内容, 239

内置管理脚本, 6

编写, 44

其中的贡献应用, 12

Django 项目

数据库查询语法, 29

更改地址和端口, 6

由...创建的默认站点对象, 15

配置 CMS, 9–12

开发, 2

创建, 5

`DJANGO_SETTINGS_MODULE` 环境

探索, 8

变量, 215–216

Django 模板

`django-admin.py`, 9, 150, 216

用于分类, 109

`django.contrib`, 123

提前解析, 192

`django.contrib.admin` 应用, 12

工作原理, 112

`django.contrib.auth`, 11, 56

文档字符串, Python, 238–240

`django.contrib.comments`, 123, 126, 127

文档

`django.contrib.comments.moderation.CommentModerator`, 138

用于可分发的应用, 237

链接, 22

`django.contrib.flatpages` 应用, 12

`django.contrib.sites`, 11, 15

**E**

`django.contrib.syndication` 应用,

编辑

123

`edit_snippet` 视图, 197

`django.contrib.syndication.feeds.Feed`

代码片段, 183–186

类, 141

电子邮件

`django.core.mail`, 137

从 Django 内部发送, 136

`django.core.urlresolvers.reverse()` 函

验证设置, 136

数, 232

条目

`django.db.models.Count`, 160

添加最新列表, 115

`django.db.models.get_model()` 函数,

分类和标记, 58

117

`entries.py` 文件, 分解, 91

`django.db.models.permalink()`, 232

条目详情, 107

`django.db.models.Sum` 过滤器, 198

条目索引, 104, 105

`django.shortcuts.render_to_response`

`Entry` 模型类, 61–62, 130

函数, 31

条目模板, 72

`django-tagging` 应用, 59

`entry_detail` 模板, 97

**246**

索引

`entry_detail` 视图, 67

**G**

`entry_detail.html` 模板, 127–128

通用关系, 59, 60

`entry_info_dict` 变量, 69

通用视图, 86–87, 230

`Entry.HIDDEN_STATUS`, 58

`get_absolute_url()` 方法

`Entry.LIVE_STATUS`, 58

添加到管理界面, 62

`Entry.objects.all()`, 70

添加到模型, 52

使用状态字段设置为 Live 进行查询, 93

定义, 151

类型, 57

在 `Entry` 模型上, 66

无需 HTML 编写, 60

在 `Entry` 模型上重写, 74

错误检查, 117

`get_comment_list` 标签, 137

`excerpt` 字段, 54

`get_content_object()` 方法, 131

**F**

`get_model()` 方法, 117–118

`get_object()` 方法, 144

Fabric 软件, 214, 215

`get_object_or_404()` 函数, 68

功能蔓延, 224

`get_template` 函数, 29–30

精选条目, 55–56

GitHub, 208

Feed 类示例, 142

Google 项目托管, 208

Feed GUID, 142

GUID（全局唯一标识符）, 141–142

Feeds

添加到博客应用, 140

**H**

分类, 144–147

哈希表, 27

目录，在其中创建文件, 143

`help_text`

`feeds.py` 文件, 145, 147

添加到管理界面字段, 62

字段

参数，添加到模型中的字段, 51

`django.newforms` 模块中的类, 165

隐藏选项, 58

`Link` 模型所需的核心字段, 77–78

高亮代码，样式设置, 158

在 Django 中, 29, 34

平面页面上的“历史”按钮, 16

`filter()` 方法

托管选项（版本控制系统）, 208

在 `QuerySet` 中, 40

HTML，添加用于存储的字段, 60

用于条目, 93

HTTP（超文本传输协议）

`:filter` 快捷方式, 241

标头, 134

`fixtures`（文件）, 221

`HttpResponse` 类, 27

`FlatPage` 类, 27–28

`HttpResponseForbidden` 类, 183

`FlatPage` 对象, 21

`flatpages/default.html` 模板, 30

**I**

`flatpage.title` 变量, 21

幂等 HTTP 方法, 190

Foord, Michael, 132

`if` 标签, 33, 66

`ForeignKey` 字段, 55

`IfRatedNode`, 200

`for/endfor` 标签, 30

`import` 语句，为 `Rating` 更改

`Form` 类

模型, 200

添加字段到, 175

`include()` 指令, 90

在 `django.newforms` 模块中, 165

`include()` 函数, 72

表单

索引页，列出的项目, 15

用于添加代码片段, 174

继承

添加自定义 `*init*()` 方法到, 174

抽象, 124

字段，要求, 168

具体, 124

`form` 和 `/form` 标签, 182

模板, 98–99

`django.newforms` 中的表单处理代码

`input type=`, 166, 182

模块, 165

`INSTALL` 或 `INSTALL.txt` 文件, 237

`forms.py`, 175

`INSTALLED_APPS` 设置

从模型定义生成, 179–182

将应用添加到, 12–13

在代码共享应用中处理, 165

将 `coltrane` 应用添加到, 48

渲染为不同类型的 HTML, 182

更改, 11

简化显示这些的表单的模板, 182–183

实例参数, 131

验证, 170–172

`IntegerField`, 57

`full_clean()` 方法, 171

`is_public` 字段, 131

函数 vs. 返回值, 55

`item_pubdate()` 方法, 141

索引

**247**

`items()` 方法

`Manager`，编写子类, 94

添加到 feed 类, 141

`MANAGERS` 设置, 136

为分类 feed 更改, 145

`managers.py` 文件, 161

**J**

多对多关系

`commit=False` 与, 182

`jscripts/` 目录, 23

工作原理, 59

**K**

`ManyToManyField`, 58–59

`markdown` 过滤器, 127

关键字参数

媒体文件, 24

在 Python 中, 68

`Mercurial` 软件, 208, 214

由其生成的唯一约束, 78

*Mercurial: The Definitive Guide*, 209

关键字

`Meta` 类, 50

使用关键字改进 CMS 搜索功能, 33

元数据, 78

Django 数据模型中的关键字字段, 34

`mod_wsgi` 模块, 211

`keyword_results[0].get_absolute_url()`

`ModelForm` 类

方法, 40


为其添加 URL 模式, 184

**L**

支持的自定义功能, 180

告知编辑现有对象, 184

语言模型, 151, 176

使用, 180

`LatestContentNode`，编写, 119–120

模型

`LatestEntriesFeed`，设置, 140

为博客应用设计, 47–52

`pygments` 下载中的词法分析器, 151

模型类, 62–63

Django 库, 2–3

模型定义, 179–182

`LICENSE/LICENSE.txt` 文件, 236

`ModelChoiceField`, 175

`linebreaks` 过滤器, 127

`ModelForm` 辅助工具, 233

`Link` 类, 77–81

从中检索内容, 117–119

`Link` 模型

`models.py` 文件

为其添加自定义的 `save()` 方法, 79

为其添加分类, 50

为其添加外键, 78

在其中创建 Django 数据模型, 33–34

为其添加更多模式, 88

博客应用的部分内容, 63

基本核心字段, 77

`moderate_comment` 函数, 134

为通用视图定义字典, 83

设置审核规则, 233

完整模型定义, 81

用于筛选传入评论的审核系统

为其安装数据库表, 81

评论, 129

`link_detail` 模板, 98

月度归档模板, 107

链接聚合服务, 78

月度/每日归档, 106

`links.py` 文件, 91–92

开发多个应用, 226–228

用于通用视图的模板, 97

`MyModel.object_fetcher.all()` 方法, 94

与 `unicode()` 方法一起使用, 79

写作, 77–83

**N**

动态条目, 93–95

加载器模块, 27

Python 命名风格, 28

`login_required` 装饰器, 177–178

`newforms` 包, 186

登录/注销视图, 178

`NodeList`, 194

空字段与空白字段, 54

**M**

**O**

魔法数字, 58

`mail_managers()` 函数, 136–137

`object_detail` 通用视图, 86, 97

`manage.py` 文件, 7

`object_detail` 视图, 72

`manage.py` 脚本, 6, 216

`object_list` 通用视图, 86, 158

`manage.py startapp` 命令, 45

对象关系映射器 (ORM), 22

`manage.py syncdb`

`objects` 属性 (`django.db.models.Manager`

由...创建的数据库表, 13

类), 94

使用...安装 `Category` 模型表, 48

`ORDER BY title ASC`, 52

运行, 12

URL 模式的顺序, 17

运行以将模型安装到数据库中, 188

`order_by` 方法, 161

管理器

正交性, 227–228

在 Django 模型系统中, 94

`os.path` 模块 (Python), 217

**248**

n 索引

**P**

Python 包

`?P` 结构, 66

索引, 150

打包工具, Python, 234–235

打包工具, 234–235

`page` 字段 (Django 数据模型), 34

应包含的标准文件, 236–237

页面未找到错误, 17

Python 路径

`page/paginator` 变量 (`Snippet` 模型),

更改, 46

158

将代码放入目录中, 46

`parser` 参数, 193

密码

**Q**

`PasswordInput` 小部件, 167

`q` 变量, 32

验证, 168

查询

`patterns()` 函数, 85

聚合, 160

`permalink` 装饰器, 74, 81

执行 (Django), 40

权限错误, 6

`QuerySet`

`pip` 软件, 212, 214

类 (Django), 40

占位符, 使用...编写模板, 98

对象, 方法, 233

馈送的普通属性与方法, 145

`queryset` 参数, 70

`post_save` 信号, 130

`queryset_or_model` 参数, 88

`pre_save` 信号, 131

`prepopulated_fields` 参数, 50

**R**

`preview.html` 模板, 126

`Rating` 模型/对象, 199

主键, 35

`README/README.txt` 文件 (Python), 236

项目

递归包含语句, 237

在 Django 中 vs. 应用, 44–45

正则表达式, 14

`Reinhardt`, Django, 2

`pub_date` 字段

`related_name` 参数, 188

为其添加默认排序, 79

设置中的相对路径, 217–218

为...提供默认值, 55

`render()` 方法, 113, 194–195

为博客显示, 107

`render_to_response` 函数, 31

`py_modules` 参数, 236

可重现构建, 212

`.pyc` 扩展名, 8

`RequestContext`

`pydelicious` 模块, 79

对比 `Context`, 196

`pygments`

导入, 196

`highlight` 函数, 154

使用其填充模板变量, 197

`pygments.lexers.get_lexer_by_name()`

用于模板渲染, 232

方法, 152

重复使用, 197

Python 库, 150

为其编写快捷方式, 197

语法高亮, 158–159

`request.GET.get('q', '')` 方法, 32

Python

`resolve()` 方法, 194

关于学习的建议, 3

`reStructuredText` (reST)

装饰器语法, 75

学习, 240

阅读教程的重要性, 9

语法, 240

交互式解释器, 3

返回值与函数, 55

介绍, 3–4

富文本编辑器 (RTEs), 23–26

用于软件管理的隔离环境, 209, 211

**S**

`Markdown` 模块, 导入, 154

安全的 HTTP 方法, 190

命名应用程序, 45

`SalesInquiryForm` 示例, 230

命名风格, 28

`save()` 方法

`python setup.py install`, 236

为 `Link` 模型添加代码, 80–81

`python setup.py sdist`, 236

使用其创建 `User` 对象, 169

正则表达式语法, 66–67

在 `Model` 类中, 61

停止服务器, 7

不在其中进行高亮的原因, 154

理解函数参数, 68

使用其保存新的 `User` 对象, 169

Python 模块

为 `Snippet` 模型编写, 154–155

为其编写文档字符串, 238

范围蔓延, 224

安装第三方, 79

`search/` 目录, 27

索引

**249**

搜索关键词, 36, 45

代码片段

搜索系统

自动生成用于添加的表单,

添加到 CMS 项目, 26

182

为其编写搜索视图, 27

收藏书签, 187–188

搜索视图

编辑, 183–186

向其中添加 `HttpResponseRedirect`, 39–40

和语言, 156

向其中添加 `keyword_results`, 38–39

逻辑排序, 153

在其中添加关键词支持, 38

评分, 199

改进 CMS 项目中的, 31–33

`SnippetManager`, 199

重写以显示空搜索表单, 32

`Snippets` 应用程序

无需添加到 `INSTALLED_APPS` 即可工作,

拆分, 228

35

测试, 156

Web 应用程序中的安全考虑, 33

社交代码分享网站

`SELECT COUNT` 方法 (`QuerySet`), 40

在 Django 中构建, 149

检查 `self.id`, 81

构建初始模型, 150

`self.post_elsewhere+`, 81

功能清单, 149

`send` 方法, 130

设置应用程序, 150

服务器错误页面 (Django), 17

软件开发

设置

保持正轨的一般规则, 224

随环境变化, 218–219

保持专注的重要性, 224–225

访问文件 (Django), 80

范围蔓延, 224

相对路径, 217, 218

在 Django 中编写可复用的应用程序,

`settings.py` 文件, 8

223

`setup.py` 脚本

过滤垃圾评论, 129

用于持续打包, 235

`split_contents` 方法, 116

用于生成分发包, 235

`SQL` 注入攻击, 33

使用 `distutils` 编写, 235–236



# SQLite, 10

# setuptools 系统 (Python 包), 235

# 堆栈跟踪, 18

# 侧边栏

## 独立与耦合应用程序, 45

## 在其中添加说明, 102

## `startapp` 命令, 27–31

## 添加行, 128

## `startproject` 命令 (`django-admin.py`), 7

### 用于博客, 101–102

### 统计垃圾邮件分析, 131–135

### 在 `base.html` 模板中重写, 121

## 状态字段, 58, 93

# 信号

## `slug` 字段中的停用词, 50

## 类, 130

## `str()` 与 `smart_str()` 函数 (Django), 80

## 与 Django 调度器, 129–130

## 字符串 (Python)

### 注册表单, 170

### 格式化, 52

### `signup.html` 模板, 173

### 类型, 34

## `Site` 对象, 132

## `strptime` 函数 (Python), 67

## `site-packages` 目录, 46

## 样式指南 (Python), 62

## `slug` 字段

### Subversion, 208

### 更改定义, 50

### `success_url` 参数, 231

### 字段类型, 47

### `super()` 方法

#### 调用, 175

#### 使用, 61

#### 与规范化, 50

### `syncdb` 命令, 156

## `Snippet` 模型

### 在定义中添加自定义管理器, 162

### 标签应用程序, 87

### 构建基本字段, 153

### `tagging.views.tagged_object_list` 视图, 88

### 代码片段的额外变量, 157

### 标签

#### 字段, 153

#### 添加到 `Link` 模型, 78

#### 填写作者字段, 174

#### 应用于模型, 59

#### 完成, 155–156

#### 条目详情模板, 110

#### 完成的表单, 176

#### 使用自定义标签扩展模板系统, 111

#### 为代码片段设置模板, 157

#### `snippet_list` 模板, 158

#### 由 Django 模板系统提供, 19

### 注册并使用新的, 120–122

### `truncatewords_html` 过滤器, 66

### `tag()` 方法, 114

### 元组

#### 用其表示项目序列, 20

#### Python 用于版本号, 5

### `tag` URI, 141–142

### `TagField`，导入到 `Snippet` 模型, 153

### `tagging.views.tagged_object_list` 视图, 88

### 取消注释代码, 13

### `tags.py` 文件, 92

### `unique_for_date` 约束

#### 使用新的, 114–115

#### Django 支持的, 54

#### 视图, 87–88

#### 用于 `slug` 字段, 68

#### 为其编写编译函数, 116–117

### `unique_for_year` 约束, 55

### 编写更灵活的带参数版本, 115–116

### 唯一性约束, 54–55

### 单元测试应用程序, 27, 219–221

### 模板

#### 在其中调用对象的方法, 30

#### 链式继承, 100

#### 更改为指定不同的模板, 230–231

#### 从多个中选择, 25

#### 创建以生成 HTML, 29–30

#### 顺序, 17

#### 为博客定义基础, 100

#### 替换, 73

#### 用于显示条目, 104

#### 为 `Rating` 模型设置, 200

#### 使用其显示表单, 182–183

### `URLConf` 模块

#### 过滤器，应用, 60

#### 清理, 93

#### 灵活处理, 230

#### 对 weblog 进行更改, 74

#### 名称如何确定, 71

#### 由 Django 应用程序提供, 44

#### 继承, 97–100

#### 将各个部分提取到其中, 93

#### 用于 `Link` 模型通用视图, 84

#### 在 weblog 应用程序中, 88–90

#### 加载器, 19

### URL（统一资源定位符）

#### 配置, 14

#### 快捷方式, 241

#### 解耦, 72–75

#### `tagging.views.tagged_object_list` 视图, 88

#### 目录, 157

#### `TEMPLATE_CONTEXT_PROCESSORS` 设置, 196

#### 灵活处理, 232–233

#### 模式命名, 152

#### `TEMPLATE_DIRS`, 19

#### 设置用于添加和删除书签, 190

#### `template.Node`, 193–195

#### `templates/` 目录, 19–20

#### `TemplateSyntaxError`, 193

### `URLConf` 文件 (`urls.py`), 124

### `templatetags` 目录, 192

### `URLField` (`Link` 模型), 77–79

### Django 中的模板系统, 18–22

### `urls/snippets.py`, 157

### 变量, 196

### 连接, 192

### 测试（单元测试）应用程序，27， 219， 221

### `urls.py` 文件

#### 向其中添加新行，23–24

#### 文本到 HTML 转换器

##### Markdown 作为，61

#### 应用 `save()` 方法，78

#### 修复，17

#### 第三方 Python 模块，安装，79

#### 重写以使用条目的通用视图，70

### `TIME_ZONE` 设置，11

### 在 `cms` 目录中设置，66

### `timedelta` 类实例，131

### 用户

#### 创建新用户，168

#### 未将当前指定为默认，56

#### 和密码，169

#### 评分系统，198–202

#### 工具，VCS，208

#### 注册，165–167

#### 顶级作者，160–161

#### 用户模型，导入到 `Snippet` 模型，153

#### `top_languages` 视图，162–163

#### `top_user` 视图，重写，162

#### `User.DoesNotExist` 异常，167

#### 使用 VCS 跟踪代码，205–209

#### 用户名字段，验证，167–168

#### 尾随逗号，20

#### `del.icio.us` 中的用户名/密码，80

### `trans` 标签，127

### 变量，196

# `pip`，212

# 验证

## `virtualenv` 工具，210

## 注册表单的自定义验证，166

## `zc.buildout`，212

## 表单，显示/处理，172–174

## 网站，更多信息

### 验证顺序，171–172

### Akismet 网络服务，129，131

### `ValidationError` 异常，168

### Apress 源代码/下载区域，163

### 变量

#### Django 模板系统提供的，19

#### 内容类型框架文档，163

#### `Variable` 类，194

#### Django 认证系统文档，178

#### `verbose_name` 选项，50

#### Django 数据库 API 文档，41，94

#### `verify_key()` 方法，132

#### Django 安装说明，10

### 版本控制系统 (VCS)

#### 选择/使用，208–209

#### 示例，206–207

#### 概述，205–206

#### 工具和托管选项，208

#### 使用 Subversion 进行版本控制，209

### 视图函数，28

### 查看站点按钮，16

### 视图

#### 向视图添加新参数 (Django)，229–230

#### 将 `top_languages` 添加到 `Snippet` 模型，163

#### 创建用于评分代码片段的文件，199–200

#### 更改手写视图的缺点，196

#### 通用视图 (Django)，70，233

#### 处理项目特定视图，234

#### 用于 `HttpResponseForbidden` 类，183–184

#### 改进顶级作者视图，161–162

#### 语言视图，159–160

#### 列出当前用户书签的视图，191

#### 登录/注销视图，178

#### 查询书签最多的代码片段，191

#### `Django` 驱动的，43

#### 设置类别，84–85

#### 设置 `Snippet` 模型，158

#### 指定视图前缀，73

#### 从简单索引开始，65

#### 标签视图，87–88

#### 通用视图任务，69

### 博客应用程序

#### 基本字段，53–54

#### 构建条目模型，52

#### 创建独立应用程序，45–47

#### 为每个视图创建模板，71–72

#### 在其中创建 `urls` 目录，90

#### 扩展，77–95

#### 功能清单，43–44

#### 完成，61–62，123

### `django.contrib.syndication` 应用程序，141

### `django.newforms` 文档，186

### `django-tagging` 应用程序，59

### `docutils` 模块，240

### 用于下载 Django，4

### 用于下载 Python，3

### Google 项目托管，208

### IETF RFC 4151 标准，141

### Mercurial，208

### `pydelicious`，79

### `pygments` Python 库，150

### Python 文档，52

### Python 风格指南在线版，28

### `setuptools` 系统信息，235

### `snippets` 应用程序，149

### TinyMCE RTE，23


# 文档大纲

*   前言
*   内容速览
*   目录
*   关于作者
*   关于技术审校
*   引言
*   欢迎使用 Django
    *   什么是 Web 框架，为什么我需要它？
    *   向 Django 问好
    *   向 Python 问好
    *   安装 Django
    *   使用 Django 迈出第一步
    *   探索你的 Django 项目
    *   展望未来
*   你的第一个 Django 站点：一个简单的 CMS
    *   配置你的第一个 Django 项目
    *   构建 CMS
    *   介绍 Django 模板系统
    *   展望未来
*   自定义简单的 CMS
    *   添加富文本编辑功能
    *   为 CMS 添加搜索系统
    *   改进搜索视图
    *   使用关键词改进搜索功能
    *   展望未来
*   基于 Django 的博客
    *   整理功能清单
    *   编写 Django 应用
    *   创建博客应用
    *   设计模型
    *   构建条目模型
    *   博客模型一览
    *   编写第一个视图
    *   使用 Django 的通用视图
    *   解耦 URL
    *   展望未来
*   扩展博客
    *   编写模型
    *   为模型编写视图
    *   为分类设置视图
    *   （再次）使用通用视图
    *   为标签编写视图
    *   清理 `urlconf` 模块
    *   处理实时条目
    *   展望未来
*   博客的模板
    *   处理重复元素：继承的力量
    *   定义博客的基础模板
    *   设置章节模板
    *   显示条目归档
    *   为其他类型的内容定义模板
    *   使用自定义标签扩展模板系统
    *   展望未来
*   完成博客
    *   评论与实现模型继承与抽象模型
    *   审核评论
    *   添加订阅源
    *   展望未来
*   一个社交代码分享网站
    *   整理功能清单
    *   设置应用
    *   构建初始模型
    *   测试应用
    *   为代码片段和语言构建初始视图
    *   展望未来
*   代码分享应用中的表单处理
    *   Django 表单系统简介
    *   编写用于添加代码片段的表单
    *   根据模型定义自动生成表单
    *   简化显示表单的模板
    *   编辑代码片段
    *   展望未来
*   完成代码分享应用
    *   收藏代码片段
    *   添加基本的收藏视图
    *   创建一个新的模板标签：使用自动填充模板变量
    *   添加用户评分系统
    *   展望未来
*   实用开发技巧
    *   使用版本控制系统追踪代码
    *   使用隔离的 Python 环境管理软件
    *   使用构建工具
    *   使用部署工具
    *   简化你的 Django 开发流程
    *   展望未来
*   编写可复用的 Django 应用
    *   一次只做一件事
    *   开发多个应用
    *   为灵活性而构建
    *   分发 Django 应用
    *   展望未来
*   索引

# 索引

## A
使用 `coltrane/category_detail`，85

## C
安装 `django.contrib.comments`，69，86–87

## G
`GitHub`，208

## V
使用通用视图 (Django)，124–125
`views.py` 文件，27，65

## W
编写链接模型，62–65
Web 应用程序，安全与，33
编写第一个视图，65–69
Web 开发，226–228
小部件类 (`django.newforms` 模块)，165
Web 框架
定义与使用，1–2
Windows 中的时区，11
使用 Django 作为，1–8
网页，Django 与手写，19
Web 服务器，启动以查看管理界面，13

## Y
年度归档，105–106
网站，用于下载 `Fabric` 软件，214

## Z
`zc.buildout` 软件，212
`zoneinfo` 格式，11

优惠有效期至 12 月 9 日。