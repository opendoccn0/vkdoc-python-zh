# 其他注释代码在此处。

(r '^catalog/$', 'ecomstore.views.catalog', )

基于此，如果您导航到 http://localhost:8000*catalog*，您将看到您之前创建的欢迎信息。虽然这可能不是一个能帮您找到理想工作的代码示例，但它确实说明了 Django 视图的基本概念。

当然，面对我们示例中的这种简单性，这种方法的明显缺点是显而易见的，任何在网络上编码超过五分钟的人都会立即意识到。首先，您应该注意的是，我们只是将页面的基本 HTML 标签硬编码在一个 Python 字符串中。这对于“Hello World！”示例来说很合适，但绝对不适合实际应用。

这就是 Django 模板发挥作用的地方。在几乎所有实际情况下，您都会将项目目录中的一个文件加载到 Django 模板对象中，以便在响应中使用。这个文件将包含页面上的所有 HTML 标记，以及变量的占位符。

您还会注意到，我们使用了 Python 字符串格式化语法传递了站点的名称。

对于需要传递大量变量的较大页面，这可能会很快变成一个难以管理的头痛问题。幸运的是，Django 模板使用特殊对象*上下文*来管理它们的变量。

上下文对象接受一个可选参数，即一个包含名称-值对的 Python 字典。

这些值是您可以在模板中使用并在返回到响应时通过名称引用的变量。

因此，如果我们重构之前的行为以遵循 Django 标准，我们可能会在项目的模板目录（我们尚未创建）中创建一个名为 sample.html 的文件，包含以下 HTML：

<html><body>欢迎来到 {{ site_name }}。</body></html>

然后，我们将修改我们的 Python 视图函数，使其看起来像这样：

def catalog(request):
    my_context = Context({'site_name': 'Modern Musician'})
    response_html = return_to_string('sample.html', my_context)
    return HttpResponse(response_html)

这使得事情变得更加简单和灵活。您创建一个上下文对象，并传递一个包含一个条目的 Python 字典：您站点的名称。然后，您调用 return_to_string()函数，传递模板的名称和您创建的上下文对象。然后，像之前一样，您返回响应。

如果您现在对 Django 中事物如何真正结合在一起感到完全困惑，请不要担心。您可能想知道 Django 在加载模板文件时是如何知道去哪里查找的，或者为什么我们会在单个视图函数中的局部变量中指定我们站点的名称。我只是提供了这些示例，以便您了解如何创建模板以及传递任何变量的方法。

特别是，请注意模板中的双大括号：{{ site_name }}。这是 Django 的变量语法。当 Django 模板引擎解析此代码时，它将您的站点名称（在这种情况下，“Modern Musician”）放入{{ site_name }}占位符中。

高级模板与继承

作为 Django 程序员，您在开发网站时会非常频繁地加载模板和创建上下文对象。因此，您希望采取尽可能简单的方法。我们现在将离开理论示例的领域，并实现一个真正的页面，使用这些策略将贯穿本书的其余部分。

Django 中的模板通过称为*模板继承*的功能变得更加容易。如果您熟悉面向对象编程，模板继承与类继承非常相似：子模板继承其父模板的内容，并且可以在子模板中添加自定义内容以覆盖和扩展父模板的内容。



让我们将这个想法付诸实践。首先，在你的项目根目录下创建一个新的文件夹，命名为

templates。然后打开你的 settings.py 文件，找到变量 TEMPLATE_DIRS，默认情况下它应该是一个空元组。你需要将你的系统目录的绝对路径放入你计划存放模板文件的目录或目录中。在我使用的 Ubuntu 机器上，它看起来像这样：

"*home*smoochy/eclipse/workspace/ecomstore/templates",

在 Windows 机器上，你的路径可能以 C:/开头，并且应该只使用正斜杠。

确保不要从资源管理器窗口复制反斜杠，因为它们不起作用。

关于我们刚才所做的事情，我想说几句：我们选择将模板文件放在项目内部的一个目录中。根据你的具体需求，这可能不是你想要的。Django 社区以及整个 Python 社区都以其最大的灵活性而自豪，能够重用你在其他 Django 项目中已经完成的工作是这种灵活性的重要组成部分。你的模板目录必须在你的项目内部...它几乎可以在你的系统上的任何地方，只要你的用户账户有适当的权限访问。

我选择将它们包含在我们的项目中，以保持简单和方便，并且因为我相当确信我将来要编写的任何网站都将有截然不同的布局需求，我想这样设置，以便在以后需要编辑一个网站时，我不必编辑所有网站。我更喜欢每个项目的模板与所有其他模板解耦，并且任何基本相似性都可以在开发初期从其他项目中复制。尽管有这种理念，如果你认为你将进行很多其他项目并且想将它们放在目录之外，我会是第一个坚持这样做的人。

通常，为了在模板方面给自己留出一些“回旋余地”，Django 模板应该有三层深度。第一层的模板包含你网站上所有 HTML 页面共有的所有元素，如打开和关闭 html、head 和 body 标签，以及 head 标签内的任何 meta、link 或 script 标签。直接位于其下的模板将包含你网站整体布局结构的 HTML，并使用 id 和 class 属性进行 CSS 样式标记。第三层和最后一层应包含特定于单个页面的内容。为了开始创建我们的模板，让我们看看将是对你网站上大多数 HTML 页面基本的需求。你可以安全地假设你将有一个文档类型声明，以及打开和关闭 html、head、body、title 和 meta 标签。在你的新创建的 templates 目录中创建一个文件，命名为 base.html。将以下代码放入该文件：

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "XHTML1-s.dtd" ><html xmlns= *"http://www.w3.org/1999/xhtml"* xml:lang= *"en"* lang= *"en"* > 25

第二章 ■ 创建 Django 网站

<head>

<meta http-equiv="ContentType" content="text/html; charset=utf-8" />

<title>{% block title %}{% if page_title %}{{ page_title }} - {% endif %}

{{ site_name }}{% endblock %}</title>

<meta name= *"keywords"* content= *"* {{ meta_keywords }} *"* />

<meta name= *"description"* content= *"* {{ meta_description }} *"* />

</head>

<body>

{% block site_wrapper %}{% endblock %}

</body></html>

好的，我看到教室后面有些人的手开始举起来了。我意识到我使用了双大括号来覆盖模板变量的占位符，但你还没有看到 Django 模板块。Django 在父模板中的块是为子模板中的内容预留的空间。所以，如果你创建一个继承自 base.html 的模板，你将能够在子模板中指定一个名为 site_wrapper 的块，并将你想要放入的内容放入其中。每当这些子模板之一被渲染时，site_wrapper 的内容将嵌套在你的 base.html 模板中。

不错，对吧？



Django 模板中我们定义的第一个模板块，称为 title，包含了一些用于我们网站 head 元素中相应标签的逻辑和变量。我们稍后会回到{% if %} Django 模板块，但基本上，它们允许你以与代码相同的方式在你的模板中放置逻辑。当然，你放在模板中的实际逻辑量应该很小。尽管 Django 模板配备了处理编程流程的功能，但它们旨在作为应用程序的薄层表示。你应该将其使用量保持在最低，以保持模板简单易维护。

在这种情况下，我们的模板正在检查一个名为 page_title 的变量的存在，如果存在，则在该网站名称之前渲染它，并用破折号将它们分开。确保标题块只在一行上，因为换行符将被包含在标签的内容中。

在标准 meta 标签内部还有两个用于元关键词和元描述的变量，我们将在编写视图函数时设置它们。

下一级应该包含将被网站上的大多数页面（如主页、分类和产品页面以及任何静态内容页面，如“关于我们”或“隐私政策”页面）使用的布局。这个布局将包括一个包含额外内容的侧边栏。当我们开始制作结账页面时，我们可能会创建一个不同的二级模板。我们希望给自己留出这样的选项，以便根据我们的需求更改页面。例如，我们可能会从结账页面中移除侧边栏，这样用户在结账过程中就不太可能分心并点击其他地方。

在你的模板目录中创建一个名为 catalog.html 的新文件，并放入以下内容：

{% extends "base.html" %}

{% block site_wrapper %}

<div id="main">

<a href="#content" class="skip_link">跳转到主要内容</a>

<div id="banner">

<div class="bannerIEPadder">

<div class="cart_box">

[此处链接到购物车]

</div>

第二章 ■ 创建 Django 网站

现代音乐家

</div>

</div>

<div id="navigation">

<div class="navIEPadder">

[此处放置导航]

</div>

</div>

<div id="middle">

<div id="sidebar">

<div class="sidebarIEPadder">

[此处放置搜索框]

<br />

[此处放置分类列表]

</div>

</div>

<div id="content">

<a name="content"></a>

<div class="contentIEPadder">

{% block content %}{% endblock %}

</div>

</div>

</div>

<div id="footer">

<div class="footerIEPadder">

[此处放置页脚]

</div>

</div>

</div>

{% endblock %}

关键是要确保{% extends "base.html" %}是文件的第一行。这是告诉 catalog.html 从 base.html 继承的指令。

在文件的其余部分，你可以看到我们已经用一些用于网站布局的标记覆盖了 site_wrapper 块的内容。我们还创建了一个名为 content 的新内容块，我们将用它来放置单个页面的内容。我们稍后将看到伴随这些标记的 CSS。

最后，在你的模板目录中创建第三个模板，我们将用它来制作主页，并将其命名为传统的 index.html。在该模板中，放入以下内容：

{% extends "catalog.html" %}

{% block content %}

<h2>欢迎！</h2>

{% endblock %}

第二章 ■ 创建 Django 网站

我们的内容块包含一个友好的欢迎信息。仔细查看这三个模板，确保你理解从上到下的流程。稍后，我们将看到它们组合在一起的样子。

在继续之前，值得回顾我们的步骤并检查模板中用大括号和百分号开闭的块。我们使用它们在模板中创建块，但这些标签在 Django 模板中用途更广泛。它们用于 if 语句、for 循环、包括模板代码块以及其他与之前看到的{% extends... %}类似的指令。

我们将在本书的各个地方回到这些其他用途。



现在使用 render_to_response() 更方便

我们已经完成了所有这些设置模板的工作，现在我们必须测试它们，看看是否一切都已正确完成。我们还有更多的工作要做，但让我们先快速浏览一下到目前为止的布局。

Django 项目中的代码位于名为 apps 的单个子目录中，我们将在下一章中了解更多关于它们的信息。现在，我们将创建一个应用程序来存储这个简单预览的代码。在你的项目根目录中，执行以下命令来创建一个名为 preview 的应用程序：$ python manage.py startapp preview

在这个新应用程序目录中，你应该会找到一个名为 views.py 的文件。打开该文件，并添加以下代码以创建一个单独的视图函数：

from django.shortcuts import render_to_response

def home(request):

return render_to_response("index.html")

这很有趣。使用 render_to_response() 确实 *看起来* 比我们之前查看的示例视图要快得多。实际上，Django 开发者创建了 render_to_response() 函数，以便在我们编写 Django 视图函数时为我们做繁重的工作，这使得我们只需一行代码就能处理一个非常常见的用例。在我们的情况下，我们只是传递了要渲染的模板名称，但它还接受一个可选的第二个参数：一个包含变量的 Python 字典。render_to_response() 函数接收模板，用变量填充它，然后以 HttpResponse 的形式将生成的内容返回给我们。

在大多数 Web 框架中，例如 ASP.NET、PHP 和 Ruby on Rails，URL 被映射到文件系统中的一个 *文件*，该文件包含应用程序代码，例如 Default.aspx 或 index.php。在 Django 中，你的 URL 最终会被映射到 Python 代码中的一个 *函数*，该函数反过来在文件系统上渲染一个模板文件。这是一种不同的做事方式，但你会很快习惯的，所以不要担心。

因此，我们有一个简单的视图来测试我们的主页。不幸的是，我们还没有一种方法可以导航到它，所以打开你的 urls.py 文件并添加以下行：

urlpatterns += patterns( *''* ,

#其他注释代码在这里

(r *'^catalog/$'* , *'preview.views.home'* ),

)

有了这个，回到 shell 并启动服务器（如果它还没有运行的话）：

$ python manage.py runserver

第 2 章 ■ 创建 Django 网站

一旦启动，打开浏览器并导航到 http://localhost:8000*catalog*。你应该会看到一些黑白文本，没有任何格式：

跳转到主要内容

[链接到购物车这里]

现代音乐家

[导航这里]

[搜索框这里]

[类别列表这里]

欢迎！

[页脚这里]

我们没有看到特别漂亮的东西，是因为我们还没有添加我们的 CSS 文件。没关系...我故意省略了这一步，这样我们就可以检查没有 CSS 标记的网站看起来如何。记住，有些人使用特殊的浏览器，这些浏览器不渲染 CSS，你不想阻止他们方便地使用你的网站。当然，产品页面的前面标记可能有些尴尬，但流程仍然良好，我们没有阻止任何人查看。

确保在开发的各个阶段检查你的网站，以确保布局看起来不错，元素在逻辑上是有序的，而不需要任何 CSS 样式。实际上，你不必每次都从模板代码中删除 CSS 链接来做这件事。如果你使用的是安装了 Firefox Accessibility Extension 工具栏的 Firefox，你可以通过切换“作者 CSS”设置来轻松地从“样式”菜单中禁用 CSS。

添加 CSS

还有一个谜团尚未解决，那就是 catalog.html 中的布局 CSS。要添加 CSS，在 Django 项目的根目录中创建一个名为 static 的目录，并在你的新 static 文件夹中创建一个名为 css.css 的文件。输入以下 CSS：

*{
margin:0;
padding:0;
}

html{



font-size:medium;

}

html,body{

background-color:银色;

}

.cb{

clear:both;

}

.fr{

float:right;

}

.fl{

CHAPTER 2 ■ 创建 DJANGO 网站

float:left;

}

.bn{

border:none;

}#main{

margin: 0 auto;

width:900px;

background-color:白色;

}

.bannerIEPadder, .sidebarIEPadder, .contentIEPadder{

padding:10px;

}

.navIEPadder, .footerIEPadder{

padding:5px;

}

#banner{

width:900px;

height:75px;

background-color:深橙色;

color:白色;

font-size:36px;

font-weight:bold;

position:relative;

}

div.cart_box{

position:absolute;

top:10px;

right:10px;

font-size:medium;

}

div.cart_box a{

color:white;

}

#sidebar{

width:200px;

float:left;;

}

#content{

width:700px;

float:left;

}

#footer{

clear:both;

background-color:#98AC5E;

color:白色;

text-align:center;

}

CHAPTER 2 ■ 创建 DJANGO 网站

a.skip_link{

position:absolute;

left:-1000px;

top:-1000px;

}

一些浏览器自带一些默认设置，例如元素的边距和填充。这些默认样式可能导致浏览器之间外观上的差异，因此解决方案是使用 CSS 重置将所有填充和边距设置为零。前面的代码包含一个 CSS 重置（即与星号 * 字符关联的样式），我将使用的一些基本类，以及我们 HTML 标记中包含的更具体的类和属性。可能让您感到惊讶的是，我们在页面顶部设置的“跳转到主要内容”链接。您会注意到我们正在使用 CSS 来隐藏此链接。

为什么是隐藏链接？

这是出于可访问性的考虑。视力受损的用户可能正在听页面标记被读给他们听，并且每当他们导航到新页面时，他们都必须从头开始听。这意味着在到达内容之前，他们可能需要听到横幅、导航和侧边栏的标记。在页面顶部放置跳转链接使他们能够直接跳转到页面内容的开始，从而使您的网站对使用屏幕阅读器的人更加易于使用。您会看到当 CSS 启用时，此链接对所有用户都是不可见的，因此它不会分散或干扰不需要它的人。如果 CSS 不可用或渲染，例如屏幕阅读器的情况，则它将出现在页面的顶部，位于标志之上。

**为什么有“填充器”类？**

您可能已经注意到，我在布局 div 中嵌套了一些 div，并且类名以“填充器”开头。我这样做是为了适应 IE 6 的盒模型问题。这与任何具有固定宽度和指定边框或填充的 div 元素有关。

例如，如果您有一个 500 像素宽的 div，并且有 10 像素的填充，符合标准的浏览器会将框扩展到总共 520 像素宽。然而，IE 6 将使您的 div 宽度为 500 像素，并在其中填充 10 像素，您的内容将被压缩到一个 480 像素宽的区域。简单的解决方案是不向具有固定宽度的任何元素添加填充、边框或边距。

我不是设计师或 CSS 专业人士，但这是我在尝试在主要浏览器之间保持布局一致性时看到的新手 CSS 开发者感到非常沮丧的问题之一。虽然这可能会或可能不会影响您（官方来说，IE 6 没有这个问题，尽管我在“正常”条件下遇到过），我认为了解这一点是有帮助的。您可以在以下位置了解更多关于此问题的信息：http://en.wikipedia.org/wiki/Internet_Explorer_box_model_bug。

现在我们需要将 CSS 文件附加到我们的模板文件中。这很简单，但在我们这样做之前，我们需要解决一个问题。当您在单台机器上开发您的网站时，所有内容都在该计算机上运行：数据库、图像、样式表、JavaScript 文件等等。然而，在实际部署到生产环境的网站中，这些项目通常被拆分到不同的机器上。Django 的创建者认为（并且有充分的理由）出于可扩展性的原因，提供您网站页面的服务器不应该提供托管和提供静态媒体（如样式表或图像）的服务器。

在开发阶段，配置 Apache 这样的完整 Web 服务器来提供您的网站静态媒体可能有点麻烦，因此在您本地开发时有一个解决方案。进入您的 urls.py 文件，并添加以下条目以引用包含您的 CSS 文件的静态目录：31

urlpatterns = patterns('',

