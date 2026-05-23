# 13. 喂饱你的脸：Fooderator，服务器端

作为一个已婚男人，有一位处理这类事情的好妻子，我知道为家人制定菜单有多难（她是一名专业厨师，所以这算是她的专长），然后根据菜单制作购物清单，这一切都要基于那些也许孩子们喜欢一些但我讨厌的食谱，或者对我健康但孩子们因为健康而不喜欢的食谱，等等。

所以，当我思考一个项目来演示我接下来想涵盖的内容时，这个难题浮现在我的脑海中，我对自己说：“老兄，这听起来像是天作之合！”

因此，在本章中，我们将为自己构建一个我妻子会喜欢的应用，我们称之为 Fooderator（因为我觉得它听起来很有硅谷范儿）。它的目标是通过为我们提供一个存储食谱、根据食谱构建菜单、然后自动生成购物清单的地方，让这个挑战变得稍微容易一些。在这个过程中，我们将学习许多新东西，包括一个新的 React 小部件库、一些帮助我们完成工作的新工具，以及一整套新的服务器端技术栈！

**等等，我们要构建什么？！**

好的，我已经大致描述了我们要构建的应用，但让我给您更多细节。

Fooderator 将允许用户创建和更新三种类型的数据：

*   **食谱** – 一个食谱包含四条信息：名称、描述、评分（1-5 星）以及可供多少人食用。因此，一个披萨食谱可能看起来像这样：

名称=披萨

描述=可能是有史以来最好的食物

评分=5

供几人食用=2

*   **食材** – 当然，没有食材的食谱价值不大！因此，每个食谱都会有一定数量的食材，每种食材包含三条信息：名称、数量和数量单位。因此，一种食材可能看起来像这样：

名称=奶酪

数量=5

数量单位=杯

每个食谱都有一些食材作为“子项”。



*   **菜单项** – 有了菜谱后，我们希望可以用它们来构建菜单，菜单本质上就是一份我们想要制作的菜谱列表。可以把菜单想象成几天的晚餐安排，每天一道不同的菜。因此，每一天对应一个菜单项，它实际上只是对某个菜谱的引用。

这些数据元素中的每一个都将是服务器（以及最终的客户端）要操作的一种数据类型。因此，我们需要一个 API 来创建、读取、更新和删除（即基本的 CRUD 操作）菜谱（其中包含食材），以及一个 API 来创建、读取和删除菜单项（我们不打算允许更新，因为菜单项只是对菜谱的引用，没有更新的必要）。最后，我们还需要一个可调用的函数，它的功能是：“嘿，把菜单上的所有菜谱都拿过来，汇总所有需要的食材，然后作为购物清单返回。”这样，我妻子就能清楚地知道她需要去杂货店买什么，才能做出本周菜单上的所有菜品！

虽然本章不会涉及客户端，但我只想让你大致了解它的功能。可以说，用户将拥有三种不同的“视图”：一种用于菜谱，一种用于菜单，一种用于购物清单。菜谱视图允许他们查看菜谱列表、编辑、删除或添加新菜谱。菜单视图允许他们将菜谱添加到菜单中，或从菜单中移除已有的菜谱。最后，购物清单视图则根据菜单显示食材列表（这是一个只读视图）。从根本上说，这是一个相当简单的项目。但它包含了足够多的内容，可以展示相当多的新知识。

这让你对服务器端代码需要做什么以及客户端代码将向用户提供什么有了一个基本的概念，但显然还有很多细节尚未提及，我也不指望你现在就对一切了然于胸。不过，正如俗话所说，我们目前处于三万英尺的高空，只是从非常高的层面讨论我们在构建什么，仅此而已，所以这完全没问题。我们稍后会更详细地讨论这些数据将如何表示、如何存储，当然还有如何构建 API 来操作所有这些数据，而下一整章都将围绕客户端展开。

但在讨论这些之前，我们需要先谈一些更基础的新东西，首先是一门全新的语言！

**Python 悄然登场**

之前的两个项目在客户端和服务器端都只使用了 Node 和 JavaScript/TypeScript。在这个项目中，我想稍微拓展一下你的视野，引入一门全新的语言：Python。

请明确一点：本章绝无可能、也无意成为 Python 的完整教程。事实上，关于 Python 的书籍汗牛充栋；我不可能在一章之内教会你所有东西。实际上，除了做一些简短的介绍外，我主要会向你展示代码，然后边讲解边解释——包括相关的 Python 概念。学完本章后，你肯定不会成为 Python 专家，但我认为你至少会打下一定的基础，如果你愿意，可以借助其他资源在这个基础上继续学习。而且，Python 本质上并不难学，所以我认为你在学习过程中理解起来不会有任何困难。

Python 是当今最流行的语言之一。事实上，我看过的大多数调查都显示它仅次于 JavaScript/TypeScript，排名第二。它在人工智能和机器学习领域占据重要地位，在编写各种 DevOps 类型的脚本时非常流行，并且越来越成为编程入门课程的首选。这是因为 Python 是一门相当简单且富有表现力的语言。

如果你以前从未见过 Python，一个简单的 Python 程序长什么样呢？嗯，这里有一个例子（清单 13-1）。

```
import random
import sqlite3
import time
def getRandomID():
return round((time.time() * 1000) + random.randrange(10, 100000, 1))
conn = sqlite3.connect("C:\\temp\\test.db")
conn.execute("""
CREATE TABLE IF NOT EXISTS users (
id INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
name TEXT,
age INTEGER
);
""")
sql = "INSERT INTO users (id, name, age) VALUES (?, ?, ?)"
data = [
(getRandomID(), "Alice", 21),
(getRandomID(), "Bob", 22),
(getRandomID(), "Chris", 23)
]
conn.executemany(sql, data)
data = conn.execute("SELECT * FROM users WHERE age <= 22")
for row in data:
print(row)
清单 13-1
一个比“Hello, world!”稍微复杂一点的 Python 程序
```


我敢打赌，即使你是第一次接触 Python，也能理解这段代码的大部分内容。不过，我们还是来稍微拆解一下。

首先要指出的，或许就是 Python 最不寻常的一点：缩进至关重要，并且没有块分隔符（花括号）。稍微往后看，注意以 `def` 开头的那一行下面的那一行。先别管它是什么或做什么，但要注意第二行缩进了四个空格。这一点至关重要！如果你的缩进不一致或不正确，Python 程序就无法运行，至少不会按你预期的方式运行。与大多数其他语言不同，空白字符很重要！你看到的缩进划定了代码块；换句话说，它定义了一个作用域。所有具有相同缩进的行都属于同一个代码块，如果某个块嵌套在另一个块中，那么只需将嵌套的块缩进更多即可。缩进多少通常由你决定（尽管每个块缩进四个空格非常典型，也是我通篇使用的），但必须保持一致，如果弄错了，Python 会抛出一个 `IndentationError`，或者你的代码无法按预期工作。想象一下，如果你有一个 `if` 语句，而你*期望*仅在条件为真时才执行的一行代码，*实际上*却*始终*在执行，因为你没有正确缩进，导致它实际上不属于 `if` 代码块！这需要一些时间来适应，因为大多数其他语言会忽略空白字符，但 Python 不会，无论好坏！

现在我们来分解这段代码。首先，我们看到一些 import 语句。这就像在 JavaScript 中一样，允许我们导入代码包（或有时被称为模块）来使用。这个示例将处理一个数据库，具体来说是 SQLite（它随 Python 一起打包，这对未来是个提示！），我们还需要根据当前时间生成一些随机数，因此用到了 `random` 和 `time` 包。

导入之后，我们看到了 `def` 这一行，这是 Python 表示“我想定义一个函数”的方式。这里，它是一个名为 `getRandomID()` 的函数，我们稍后会调用它来在数据库中创建记录。它使用了 `round()` 函数——这是 Python 中的一个全局可用函数——来对结果进行四舍五入：将当前时间（调用我们导入的 `time` 包的 `time()` 函数）乘以 1000 得到一个更有用的范围，然后通过调用 `random.randrange()` 函数，将其与一个 10 到 100,000 之间（按 1 递增）的随机数相加。从根本上说，它看起来和 JavaScript 并没有太大不同，对吧？

记住，缩进很重要！如果那个函数有不止一行代码，它们都需要缩进四个空格。然后，如果其中有像 `if` 语句或 `for` 循环这样的结构，那么这些块中的代码需要再缩进四个空格（或者两个空格，或者六个空格——缩进多少个空格由你决定，但必须保持一致）。

之后，我们的可执行代码就开始了。Python 中没有 main 函数，因此执行就从文件的顶部开始，一直向下进行。导入和函数定义之后的第一段代码连接到一个数据库。如果你不熟悉它，SQLite 是一个简单的嵌入式关系数据库，因此我们将在这里使用 SQL。你只需要将它指向一个文件，并调用 `sqlite3` 包（你会注意到这就是我们导入的包）的 `connect()` 函数，该文件就会被打开（如果不存在则创建）。是的，这一行代码就创建了一个数据库！

注意，Python 处理字符串的方式几乎和其他所有语言一样：引号表示一个字符串（而像你在这里看到的三个引号允许你将字符串跨越多行代码）。但是，你还应该知道 Python 被认为是动态类型的。注意，我并没有需要定义那个 `conn` 变量的类型（或者，如果你往前看几行，`sql` 变量也是如此）。Python 会在代码行执行时进行类型检查，所以如果你尝试做一些像把数字加到字符串上之类的事情，你会得到一个运行时错误。而且，变量的类型可以在其生命周期内改变。在这方面，Python 再次与 JavaScript 非常相似。

回到代码，现在我们有了一个数据库，我们需要一个表。使用了 `conn` 对象上的 `create()` 函数（这个对象是从调用 `sqlite3.open()` 返回给我们的），我们向它传递基本的 SQL 来创建一个表。

这里我假设你至少有一些 SQL 知识——但是，这实际上是你在本书中能找到的唯一 SQL，所以如果这对你来说是新的，别担心，你之后不再需要了解它——但是，除了那里你可能不认识的一些关键字之外，我敢打赌 SQL 是相当容易理解的：它只是命名了一个表（users），包含三列（id, name, 和 age），并提供了它们的类型（分别是数字、文本和另一个数字）。

你可以看到 Python 支持另一种形式的字符串：三引号字符串。这用于将字符串拆分成多行，而无需进行字符串拼接。这是一种非常简洁的方法。

现在我们有了一个表，我们想向其中添加记录。首先，我们定义一个名为 `sql` 的变量，它保存了用于向表中添加记录的 SQL 插入语句。同样，即使你是 SQL 新手，它也应该是不言自明的，除了那些问号可能有点费解。这些是占位符，它们将在几行之后发挥作用。

不过在此之前，我们需要一些要插入的数据，这就是接下来几行的作用。`data` 变量引用了一个数组，Python 使用与大多数其他语言相同的方括号表示法。数组的元素是元组，用于在单个变量中存储多个值，圆括号表示这一点。这些元素包含了三个人的 ID、姓名和年龄。



现在我们有了数据，接下来将其插入到表中！`conn` 对象上的 `executemany()` 函数允许我们通过传入要执行的 SQL 语句和要使用的数据列表来实现这一点。对于数据数组中的每个元素，我们之前定义的 SQL 语句都会被执行，并且值会按照每个元组中出现的顺序替换问号。因此，Python 最终会执行三条 SQL 语句：

```
INSERT INTO users (id, name, age) VALUES (, 'Alice', 21)
INSERT INTO users (id, name, age) VALUES (, 'Bob', 22)
INSERT INTO users (id, name, age) VALUES (, 'Chris', 23)
```

其中 `<id>` 是一个随机生成的 ID 值。这样一来，表中就有了数据，我们可以通过查询表来验证这一点——下一行代码正是这样做的：调用 `conn` 对象上的 `execute()` 函数，并将返回的数据捕获到 `data` 变量中。这个 `data` 是一个可迭代的集合，这意味着我们可以使用 `for` 语句来遍历它，并对每个对象调用 `print()`（其中 `print()` 是另一个全局可用的函数）。这种形式的 `for` 循环不需要任何索引变量，因为 `data` 是可迭代的；在其他情况下，你可以为索引变量构建一个更典型的 for 循环。

请注意，在整个过程中，Python 变量和函数的命名方式与 JavaScript 类似，因此无需考虑任何特殊之处。

信不信由你，你刚刚已经学到了本项目所需 Python 知识的大约一半！剩下的内容我们将在编写服务器端代码时逐步介绍。

呃，我能拥有 Python 吗？！
但当然，我遗漏了一个非常重要的事情：究竟如何在你自己的机器上安装 Python？
因为我确信你想尝试上面的示例代码，对吧？

幸运的是，这很简单：访问 python.org，在撰写本文时，该网站看起来像图 13-1 所示。

![](img/491030_2_En_13_Fig1_HTML.png)

Python 窗口的截图。它列出了下载选项，包括 Python 3.10.5 版本及其相关参数。

图 13-1
python.org 网站

在那里，将鼠标悬停在“Download”链接上，你应该会看到一个大型菜单出现，其中会推荐适合你系统的下载版本。按照说明下载并安装。请注意，如果你使用的是 Windows 系统，请务必勾选“Add Python 3.10 to PATH”复选框，并在最后点击“Disable path length limit”选项。这些操作对于确保后续一切正常运行是必要的。

完成后，打开命令提示符并启动 Python 解释器。根据安装方式和操作系统，你需要输入 `py`、`python` 或 `python3.10`（或你下载的具体版本号）并按回车键（如果这些都不行，网站应该会提供正确的说明，但其中一种肯定*应该*有效）。完成后，你将进入 Python 解释器或 REPL（读取-求值-输出-循环）界面。要测试它，只需输入：

```
print("Yes, it worked!")
```

并按回车键。文本应该会回显给你。然后你可以输入 `quit()` 并按回车键退出。回到命令提示符后，输入 `pip` 并按回车键。你应该会看到一些使用信息。暂时不用担心这是什么，只需确保 `pip` 命令至少能被找到即可。

如果一切正常，那么你现在已经设置好 Python，可以开始本项目了。接下来我们需要讨论的是如何编写一个基于 Python 的 Web 应用，为此，我们将使用一个名为 Django 的流行框架。

请注意，在撰写本文时，Python 的最新可用版本是 3.10.4。只要仍然是 3.10.x 版本，较新的版本应该也没问题，但如果你遇到任何问题，也可以从网站下载确切版本以确保不是版本问题，不过你需要稍微深入查找下载选项才能找到它。



被解救的姜戈
昆汀·塔伦蒂诺看到这个章节标题一定会非常自豪！
当你用 Node 编写服务端代码时，你有一个选择。首先，你可以从头开始编写，除了 Node 本身提供的库之外，不引入任何其他库。这对于小型项目来说效果不错，但一旦项目规模变大，开发者往往会选择第二种方案，即寻找一个库或框架作为基础来构建。例如，你在之前的项目中见过 Express，尽管它只是众多选择之一（尽管可能是最流行的）。

Python 的情况也大致相同。Python 开箱即用地提供了足够的基础管道代码，可以说，你可以从“第一性原理”出发编写自己的服务器。但大多数情况下，开发者往往希望使用更健壮的东西，以省去所有真正基础、样板化的编码工作。Django 正是为此而生。

Django 是一个 Web 开发框架，旨在帮助你避免为琐碎细节操心，从而专注于应用程序的核心逻辑。它是一个相当固执己见的框架，为大多数事情提供了合理的默认值，并将你需要编写的样板代码减少到，坦率地说，几乎为零。

如何开始使用 Django？嗯，这很简单，答案与大多数你可能想要添加的其他 Python 包相同：`pip`。Pip 代表 Python 的包安装器（Package Installer for Python），它的基本用途与 Node 的 NPM 相同。就像 NPM 一样，你可以列出已安装的包：

```
pip list
```

这些是全局安装的包。对于 Python，有一个名为虚拟环境（或 venv）的概念，它在概念上很像 Node 和 NPM 中带有 `package.json` 文件的目录，因为这样的项目可以拥有自己特定的一组依赖项。然而，为了简单起见，我们在这个项目中不会折腾 venv，而是将所有内容全局安装。我们要安装的第一件事就是 Django，使用以下命令：

```
pip install django==4.0.4
```

Pip 会去执行它的工作，然后你可以再次列出包以确认它已安装（你还会看到一些其他包，这些是 Django 依赖的包，所以它们也被安装了）。

请注意，如果发布了更新版本并且你想要升级，你可以执行：

```
pip install django --upgrade
```

这将根据需要升级 Django 及其所有依赖项。

创建 Django 项目

现在你已经安装了 Python 和 Django，让我们看看启动一个 Django 项目需要什么。与当今大多数框架一样，这样做需要在命令提示符下执行一两个命令。在某处创建一个空目录，并在命令提示符下导航到该目录，然后输入以下命令并按回车：

```
django-admin startproject fooderator
```

你会发现它似乎什么都没做！但实际上，一个新的 Django 项目已经启动了！一个名为 `fooderator` 的新目录将被创建。导航到该目录并查看其内容。你应该会看到一个 `manage.py` 文件和一个 `fooderator` 目录。这就是你的新项目！

而且，它此时已经是一个完全可以工作的项目了！要启动它，输入以下命令并按回车：

```
python manage.py runserver
```

这就是你以后在所有情况下启动服务器的方式，它会显示一些启动信息，包括要在浏览器中打开的 URL。这样做，你应该会看到如图 13-2 所示的内容。

![](img/491030_2_En_13_Fig2_HTML.png)

Django 4.0 版本页面的截图。下方有 Django 文档、一个投票应用教程以及 Django 社区。

图 13-2
一个默认的 Django Web 应用

让一个可用的应用启动并运行就这么简单！当然，接下来做什么取决于你，但首先理解为你创建的基本应用结构是有帮助的——实际上是必要的！

*   外层的 `fooderator` 根目录是你的项目的容器。它的名称对 Django 来说无关紧要，所以你可以随意重命名它。
*   `manage.py` 是一个命令行实用程序，它允许你以多种方式与此 Django 项目交互，比如你看到的启动服务器。
*   内层的 `fooderator` 目录是你的项目实际的 Python 包。它的名称是你需要用来导入其内部任何内容的 Python 包名（例如，`import fooderator.urls`）。
*   `fooderator/__init__.py` 只是一个空文件，告诉 Python 这个目录应被视为一个 Python 包。这对于本项目来说不是特别重要，但了解一下是好的。
*   `fooderator/settings.py` 包含此 Django 项目的各种设置和配置。我们不需要在这里改动任何东西；默认设置就很好。
*   `fooderator/urls.py` 是一个包含此 Django 项目 URL 声明的文件。实际上，它是你 Django 驱动网站的“目录”。
*   `fooderator/asgi.py` 是 ASGI 兼容的 Web 服务器为你的项目提供服务的入口点。这对 Fooderator 没有影响，但 ASGI 是 WSGI 的精神继承者，而 WSGI 是……
*   `fooderator/wsgi.py` 是 WSGI 兼容的 Web 服务器为你的项目提供服务的入口点。WSGI 是 Web 服务器、框架和应用程序之间的一个 Python 标准，允许服务器将请求转发给基于 Python 的应用程序（ASGI 也是如此，只是 WSGI 的一个更新、更健壮的版本）。与 `asgi.py` 一样，这与我们这里的工作无关。

只是出于好奇，ASGI 代表异步服务器网关接口（Asynchronous Server Gateway Interface），而 WSGI 代表 Web 服务器网关接口（Web Server Gateway Interface）。对本项目不重要，但也许能在某个知识竞赛中为你赢得一杯免费啤酒！
显然，这里我跳过了很多细节，比如可用的设置和配置。幸运的是，Django 有相当不错的文档，你可以在这里找到：[`www.djangoproject.com`](http://www.djangoproject.com)。当你需要时，这份文档会为你提供所有这些细节以及更多信息。但是，正如我所说，Django 的吸引力之一在于它不需要大量配置；它的默认值可能适用于 95% 的情况，当然也适用于本项目。

创建应用

现在你已经建立了一个环境——换句话说，一个项目——我们需要向其中添加一个应用（实际上，对于 Fooderator 来说，是两个应用）。一个 Django 项目可以由一个或多个应用组成，这些应用通常以某种方式相关联。对于拥有哪些应用，没有真正的规则，完全取决于你觉得怎样最合理。例如，也许你想拥有一个包含一些博客文章的网站，外加一个用于创建文章的管理界面。那么，你可能会决定为此创建两个应用，一个用于查看文章，一个用于管理功能。也许你还想让用户能够查看和添加对文章的评论，那么你可能会选择创建第三个应用。这完全取决于你。

和之前一样，Django 通过你用来创建项目的 `manage.py` 脚本提供了创建应用的命令行工具。只需两个快速命令即可设置我们需要的两个应用：

```
python manage.py startapp client
python manage.py startapp restapi
```

现在，你可能会问，这些应用是什么？Fooderator 将由两部分组成：一个服务于客户端（构成 Fooderator 客户端的 HTML、CSS、JS、图像等）的应用，以及一个作为 REST API 的应用，客户端将调用该 API 来存储和操作我之前描述的数据元素。`client` 应用将使用所有 Django 默认设置，这意味着我们实际上不需要在那里编写任何代码。嗯，当然，除了客户端代码本身之外没有其他代码，但那将是下一章的内容。



为了让 Django 对这个应用执行任何操作，我们需要告知它该应用的存在。这需要在 `fooderator/fooderator` 目录下的 `settings.py` 文件中完成（是的，没错：请记住，与项目目录同名的目录中存储着 Django 项目的配置，而在此例中，我们需要配置项目使其知晓这个新应用）。具体来说，我们需要向 `INSTALLED_APPS` 数组添加一个元素：

```
INSTALLED_APPS = [
'django.contrib.admin',
'django.contrib.auth',
'django.contrib.contenttypes',
'django.contrib.sessions',
'django.contrib.messages',
'django.contrib.staticfiles',
]
```

这是你默认会看到的内容。你只需向该数组添加一个元素：

```
'client'
```

另一个应用，即 `restapi` 应用，也以相同方式添加，而该应用正是我们需要编写实际代码的地方（这也是本章剩余部分我们将重点关注的）。不过，得益于我们将添加的另一个包——DRF，最终所需的代码量并不会太多。
由于 Django 项目中的所有应用都服务于同一个域名，这意味着我们的客户端将能够调用我们的 REST API，而不会违反任何 CORS 限制。因此，通过将项目拆分为两个应用，我们实现了良好的关注点分离，同时避免了 CORS 有时可能带来的所有麻烦。

### 使用 DRF 构建 REST API

我还没有向你展示具体方法，但使用 Django，你可以非常轻松地将一个 URL 映射到一个能生成 HTML 的 Python 函数。别担心，稍后你会看到如何操作。但既然知道这是可行的，你可以想象如何用 Django 编写一个 RESTful API。
你可能会有多个函数，有些处理 POST 请求，有些处理 GET 请求，等等。你可能会读取一些文件来获取数据，使用基本的字符串操作生成 JSON，然后将其返回。你当然可以完成所有这些工作，并最终得到一个可用的 REST API。
但是，即使代码并不特别复杂，自己编写所有这些代码也需要相当的工作量。由于编写 REST API 在当今非常普遍，我们有一种更好的方法：DRF。
DRF 代表 Django REST Framework，它是一个附加包，能够减少我们需要编写的代码量，在某些情况下甚至只需一两行！

首先，我们需要安装 DRF。你已经知道如何操作：

```
pip install djangorestframework==3.13.1
```

完成此操作后，你就可以将 DRF 添加到一个现有应用中。在此例中，我们将把它添加到 `restapi` 应用。

具体如何操作呢？与你添加 `client` 和 `restapi` 应用的方式相同：通过向 `INSTALLED_APPS` 数组添加一个新元素：

```
'rest_framework'
```

一旦完成，DRF 就可以使用了。但是，我们还需要安装一个与 DRF 相关的包，名为 Core API。
这个包稍后将用于处理我们的数据（它将成为一个机制的一部分，该机制能自动将包含食谱、菜单和购物清单项目数据的对象与 JSON 格式相互转换）。因此，接下来安装它：

```
pip install coreapi==2.3.3
```

然后也将其添加到 `INSTALLED_APPS` 数组中：

```
'coreapi'
```

安装好这两个包后，我们就可以开始编写我们的 Fooderator REST API 了。

### 设置 API

第一步是告知 Django 我们的 API。更具体地说，我们必须描述 Django 应路由到 `restapi` 应用的 URL 模式。这通过编辑 `fooderator/fooderator.urls.py` 文件来完成。默认情况下，它看起来像这样：

```
from django.contrib import admin
from django.urls import path
urlpatterns = [
path('admin/', admin.site.urls),
]
```

导入的 `path()` 函数用于提供一个适当类型的对象，以便包含在 `urlpatterns` 数组中。本质上，它表示“这个特定的 URL 路径由这个特定的视图处理”，其中“视图”可以指由其他代码提供的一组其他视图，就像 `admin/` 路径的情况一样。在代码层面，视图是一个 Python 函数（或者一个类，稍后你会看到），它为特定的 URL 生成输出。

默认情况下，你会获得一个管理界面（这就是它被导入的原因），用于应用的一些管理功能，这正是第一个导入所引入的内容。你可以通过 `http://127.0.0.1:8000/admin` 访问它。不过，在此之前，你必须创建一个“超级用户”账户。为此，请执行以下命令：

```
python manage.py createsuperuser
```

按照提示设置用户名和密码，然后重新启动服务器，你就可以登录了。不过，这个管理界面对于我们这里的目的用处不大，所以让我们回到手头的主要任务：为我们的 API 添加一个路径。为此，我们需要添加一个导入：

```
from django.urls import include
```

然后，为 API 添加一个映射：

```
path("api/v1/", include("restapi.urls")),
```

这样做的作用是，任何对 Django 服务器发起的、以 `/api/v1/`（域名之后）开头的请求，都将被映射到 `restapi` 应用，更具体地说，是映射到它定义的 URL 模式。这就是我们接下来要添加的内容！

### 添加端点

将 `/api/v1/` URL 模式指向 restapi 应用后，下一步是告知该应用，哪些特定的 URL 模式映射到我们 Python 代码中的哪些函数（当然，这些函数我们还没写）。我们通过 `fooderator/fooderator/restapi` 目录下的 `urls.py` 文件来完成。我知道这可能会让人困惑，但请注意，这个 `urls.py` 文件与我们在上一节中编辑的那个不同，那个文件位于 `fooderator/fooderator` 目录下。这有点奇怪，但你会习惯的！

但是，等等！`fooderator/fooderator/restapi` 目录下并没有 `urls.py` 文件！这是怎么回事？！嗯，Django 在创建应用时并不知道其中会有什么内容，所以它没有为我们创建这个文件；我们需要自己创建。不过，这相当简单：

```
from django.urls import path
from restapi import views
```

和之前一样，我们需要 `path()` 函数，但现在我们还需要从 `restapi` 包中导入 `views` 对象。这也是我们尚未编写的内容，但我们会编写的！简而言之，`views` 对象将包含为每个端点提供服务的函数。

之后，我们只需向 `urlpatterns` 添加条目：

```
urlpatterns = [
path("recipe/", views.RecipeListCreateAPIView.as_view()),
path("recipe/<int:pk>/", views.RecipeUpdateDeleteAPIView.as_view()),
path("menuitem/", views.MenuItemListCreateAPIView.as_view()),
path("menuitem/<int:pk>/", views.MenuItemDeleteAPIView.as_view())
]
```



如你所见，每个条目都是调用 `path()` 函数后的返回值。与之前一样，每个条目的第一个参数是 Django 用于匹配并确定调用哪个函数的 URL 模式。请注意，这些模式可以包含尖括号内的值，例如 `recipe/<int:pk>/`，其作用是捕获 URL 的一部分，并将数据作为关键字参数传递给视图。在 Python 中，你可以通过 `XXX=YYY` 的形式向函数传递参数，其中 `XXX` 是你喜欢的任意名称，`YYY` 是一个值。通过这种方式，你可以在代码中按名称引用这些参数。这听起来与普通参数没有太大区别（你当然也可以在函数代码中按名称引用它们），但主要区别（也是优势）在于，你可以按任意顺序传递此类参数，因为最终起作用的是名称，而非它们在参数列表中的位置。对于像 `/recipe/<int:pk>/` 这样用于更新或删除食谱的端点，我们需要根据 REST 语义将食谱的 ID 作为 URL 的一部分传递，因此此模式会生成一个整数（`int`，它是几种可指定的转换函数之一，用于将从 URL 解析出的字符串转换为其他数据类型或形式），该整数即为主键（`pk`），它从 URL 中被解析出来，并以 `pk` 的名称传递给视图。主键是数据库中食谱的唯一标识符——不过我先不展开讲，请暂时把这个细节放在一边！
`path()` 的第二个参数是为该端点生成响应的视图函数或类，它们取自我们稍后将介绍的 `views` 对象。对于每个视图，我们需要调用其 `as_view()` 方法，以返回一个适合 Django 使用的函数。
我们在此设置的是针对食谱和菜单项的四种基本 CRUD 操作的端点。这意味着我们可以创建、更新、删除和检索食谱列表，以及对菜单项执行相同操作。你可能会疑惑为什么每种模型类型只定义了两个端点。这是因为列出和创建食谱的 URL 是相同的；它们仅通过 HTTP 方法加以区分。菜单项也是如此。同样，对于更新和删除食谱或菜单项，URL 也是相同的，仅 HTTP 方法不同。由于这里我们无需关心 HTTP 方法，只关注 URL，因此每种模型类型只需要两个映射。这也是视图名称如此命名的原因：`RecipeListCreateAPIView` 表示它处理列表和创建功能，而 `RecipeUpdateDeleteAPIView` 表示它处理更新和删除功能（当然，我们可以随意命名，但我觉得这些名称很合理）。
请注意，我们不需要为食材设置端点，因为我们会将它们作为食谱的一部分来处理；我们也不需要在此处为生成购物清单设置端点，因为那将以不同的方式处理，你将在稍后的几个章节中看到。
有了这些 URL 模式，我们现在需要编写将为每个模式调用的视图。不过，这些函数需要处理数据，因此在真正编写它们之前，我们需要讨论数据将如何被存储以及我们的代码如何访问这些数据。

创建模型以建模数据
Django 和 DRF 的奇妙之处之一在于，它们使数据处理变得异常简单。它们采用 ORM 方法（如果你之前没听说过，它代表对象关系映射），使其或多或少地自动化。
Django 开箱即用，支持 SQLite 数据库。SQLite 是一个简单但功能相当强大的关系型数据库，因此我们通常处理的是与其他表中的行相关联的数据表和行。SQLite 是一个简单的基于文件的数据库，内嵌于 Django 中，这意味着你无需操心单独的服务器。
更棒的是，ORM 方法意味着你甚至无需自己创建数据库和表结构，也无需自己编写 SQL（结构化查询语言）！你只需定义一些类（是的，Python 也支持），告诉 Django 它们的存在，然后 Django 就会为你处理所有细节，只需执行几个管理命令即可。

现在，我们正在讨论 ORM 以及你无需自己构建数据库，但了解数据库的模式结构仍然很有帮助。图 13-3 展示了这一点。

![](img/491030_2_En_13_Fig3_HTML.jpg)

数据库模式示意图。对话框列出了 Restapi 食谱下的选项，包含食材和菜单项两个类别。

图 13-3
我们最终希望拥有的数据库模式

当 Django 为我们创建这些时，表名会以应用名称为前缀，例如 `restapi_recipe`。请注意这里的关键关系：食材和菜单项都通过 id 字段引用一个食谱。就食材而言，这是一对多（一个食谱对应多个食材）的关系。对于菜单项，一个菜单项引用一个食谱，但当然可以有多个菜单项，因此图表显示了一对多关系（或多对一，取决于你如何看待它）。
如前所述，这种结构是我们编写代码的副产品，我们无需自己创建它。我们通过向 `restapi` 项目中添加一个名为 `models.py` 的新文件来开始这个过程。模型是我们用来“建模”数据的类的称呼。简单来说，它就是你定义代码将处理的实体类型的地方。在 Fooderator 中，这意味着食谱、食材和菜单项。

这个新文件以一个导入语句开始：

```
from django.db import models
```

`models` 对象包含多个常量和函数，我们需要它们来告诉 Django 我们对象中拥有的数据类型。而我们将创建的第一个此类对象——更准确地说，第一个类——是食谱模型的模型：

```
class Recipe(models.Model):
    name = models.CharField(max_length=100)
    description = models.CharField(max_length=500)
    rating = models.IntegerField(default=1)
    serves = models.IntegerField(default=1)
    def __str__(self):
        return f"Recipe: " + \
               f"name={self.name}, description={self.description}, rating={self.rating}, serves={self.serves}"
```



在 Python 中，可以使用 `class` 关键字来定义类。你需要为类指定一个名称，如果愿意，还可以指定一个你正在扩展的现有类。这里，我们基于 `models.Model` 类创建了一个名为 `Recipe` 的新类，这个类是我们之前导入的，由 Django 提供，它为我们的类提供了成为数据模型类所需的基本框架。

关于 Python 中的类，有一个有趣的点：它们也是对象！当你像这样定义一个类时，你也会自动创建一个实例。Python 的类和面向对象的概念源自 Smalltalk，因此与其他面向对象编程语言相比，有时可能会显得有些奇怪。幸运的是，对于我们在本项目中所做的事情，你可以将它们视为与你熟悉的任何其他基于类的语言类似；你需要注意的差异很小——但我想指出的是，在 Python 中，如果你愿意自己深入探索，还有更多内容等待你去发现。

之后，我们需要向类中添加字段。正如“等等，我们在构建什么？！”部分所述，我们需要四个字段：`name`、`description`、`rating` 和 `serves`。我们还需要告诉 Django 它们的类型，而允许的类型恰好是我们导入的 `models` 对象上的属性。对于每个字段，你可以提供各种附加信息，不过大部分是可选的，并且因类型而异。这里，我们在 `CharField`（即字符串值字段）上定义了最大长度，并为 `IntegerField`（显然用于存储整数）设置了一些默认值。如果你查看这些内容并将其与之前的数据库模式进行比较，你应该能看出其中的关系。有了这个模型类，Django 就拥有了自动为我们创建该模式所需的所有信息（当然，目前只是 `restapi_recipe` 表）。

`def __str__(self)` 这一行在类上定义了一个方法，在这种情况下，这是一个特殊方法，每当你想获取该类的字符串表示时，Python 都会使用它（如果你用过 Java，这类似于 `toString()` 方法，该方法在 JavaScript 中也存在——在所有情况下基本思路相同）。一个类可以通过定义具有特殊名称的方法来实现某些由特殊语法（例如算术运算、下标或切片）调用的操作。这是 Python 实现运算符重载的方式，允许类针对语言运算符定义自己的行为。

对于 `__str__` 方法，Python 的默认实现并不是特别有用，因为它不知道你真正想展示什么，所以它会提供一些内部信息，这些信息很可能不是你想要的或需要的。因此，我们定义了一个版本来覆盖默认实现，该版本会显示被展示的类实例的所有信息（例如，将其传递给 `print()` 函数）。请注意这里使用了 `f""` 字符串表示法。这允许我们将标记插入到字符串中，例如 `{self.name}`。`self` 关键字始终是对执行该方法的类实例的引用，因此通过这种方式可以轻松访问这些字段。

现在我们有了一个食谱模型，接下来为食材创建一个模型：

```
class Ingredient(models.Model):
    recipe = models.ForeignKey(Recipe, on_delete=models.CASCADE)
    name = models.CharField(max_length=100)
    amount = models.IntegerField(default=0)
    amount_unit = models.CharField(max_length=50)
    def __str__(self):
        return f"Ingredient: " + \
               f"name={self.name}, amount={self.amount}, amount_unit={self.amount_unit}, recipe_id={self.recipe_id}"
```

如你所见，除了一个地方之外，它与 `Recipe` 类几乎完全相同：那就是 `recipe` 字段。`ForeignKey` 字段类型是我们为 Django 定义关系的方式，否则它无法知道食材与食谱之间的关系，甚至不知道它们之间是否存在关联。通过将此字段定义为 `ForeignKey`，并将与之关联的类的名称传递给该函数，就建立了一种多对一的关系。

有趣的是，请注意我们没有定义这两个实体中的任何一个的键。如果你自己构建数据库，那么食谱表中需要有一些键字段（或多个字段），供食材记录引用来建立这种关系。在这里，只需告诉 Django 食材关联到哪个类就足够了，因为它会为我们处理键的细节（你可以在模式中看到它：就是 `id` 字段，你会注意到这些字段不在我们的模型中——Django 由于 `ForeignKey` 关系而自动创建了它们）。

此外，我们希望确保如果删除了一个食谱，其下的食材也会被删除（无需我们手动操作）。这就是 `on_delete` 参数的作用所在。`models.CASCADE` 值告诉 Django，我们希望删除一个食谱时，这种删除操作能够“级联”到所有相关的食材记录。

值得注意的是，Django 只支持多对一关系，这就是为什么你必须在子实体（食材）上定义关系，而不是在父实体（食谱）上。这有时看起来有些反直觉，但事实就是如此，因为 ORM 中的关系通常可能很复杂，而这是一种让实现稍微简单一点的方法。

在 `__str__` 方法中，你会注意到反斜杠。这是 Python 中的行继续标记，用于将长代码行拆分成多行。

最后，我们需要为菜单项添加一个模型：

```
class MenuItem(models.Model):
    recipe = models.ForeignKey(Recipe, on_delete=models.CASCADE)
    def __str__(self):
        return f"MenuItem: " + \
               f"recipe_id={self.recipe_id}, recipe={self.recipe}"
```

与食材一样，菜单项与食谱相关联，因此我们同样需要建立这种关系，并且同样希望当食谱被删除时，菜单项也被删除（如果菜单项仍然引用一个已经不存在的食谱，那将是一个错误）。除此之外，这是三个模型类中最简单的一个。

迁移

定义了这些模型类之后，Django 实际上就拥有了为我们创建数据库所需的所有信息！但是，我们仍然需要告诉它去执行，这只需要两个命令，从以下命令开始：

```
manage.py makemigrations
```

迁移是 Django 将你对模型所做的更改传播到数据库的方式，而此命令会创建这些迁移。在这种情况下，我们还没有*任何*数据库，因此我们要迁移到数据库中的是初始模型结构本身。你可以将这个命令视为准备要对数据库进行的更改。执行时，Django 会计算出所有必要的 SQL 语句并记录下来（此时你会在 restapi 项目中找到一个 `migrations` 文件夹——你可以忽略它，因为通常你不应该去动它，但这就是它的用途）。要实际实施这些更改，你需要第二个命令：

```
manage.py migrate
```

这告诉 Django 继续执行并实际进行更改。由于此时我们还没有数据库，因此会创建一个新的数据库文件 `db.sqlite3`，位于 fooderator 项目文件的根目录下。



为了证明这一点，我建议你下载一个名为 DBeaver Community Edition 的应用。这是一款非常出色且免费（至少社区版是免费的）的数据库管理工具，可用于处理各种类型的数据库。你可以从这里获取：[`https://dbeaver.io/`](https://dbeaver.io/)。  
它是一款基于 Java 的应用，因此你还需要确保已安装 Java。安装完成后，或者运行我推荐的免安装便携版后，启动它，你应该会看到类似图 13-4 的界面，不过你的界面大部分会是空的。

![](img/491030_2_En_13_Fig4_HTML.png)

DBeaver 22.1.1 窗口截图。页面列出了 Restapi 方案下的选项，包括 id、name、description、rating 和 serves。

图 13-4  
DBeaver

要让界面不再空白并更像你在这里看到的画面，第一步是创建一个到 SQLite 数据库的连接。为此，点击工具栏中圈出的图标，然后查找 SQLite，它应该位于可连接数据库列表的顶部附近。点击它，然后浏览到之前创建的 `db.sqlite3` 文件。你可以使用“测试连接”按钮确保没有错误，如果没有错误，则保存连接，它应该会出现在左侧的“数据库导航器”部分。  
然后，你可以直接展开它，再展开“表”，此时你应该会看到多个表，如图 13-4 所示，包括 `restapi_recipe`、`restapi_ingredient` 和 `restapi_menuitem` 表。接着，你可以点击这些表，在右侧查看详细信息、浏览和编辑数据，甚至还能看到之前的 ER 图。  
DBeaver 是一款极其有价值的工具，尤其是在使用像 Django 这样的 ORM 时，因为它有时能非常直观地展示已创建的结构，帮助你验证模型代码是否正确，或者当你想在代码之外进行修改以测试某些功能时也很有用。

每当你修改模型类后，都需要再次运行 `makemigrations` 和 `migrate`。Django 随后会在数据库中执行必要的更改。但请注意，很容易遇到更改过大无法正常执行的情况，或者与现有结构发生冲突，导致运行这些命令时 Django 报错。在开发阶段，解决方案很简单：删除 `db.sqlite3` 文件和 `migrations` 目录，这样你就可以从头开始。显然你会丢失数据，但至少能让系统恢复到可工作状态。

现在，我们有了可在代码中使用的模型类，以及存储这些实体的数据库，这很棒。当然，这些都是让 Fooderator 的 REST API 运行起来的必要条件！然而，目前还不足以构建 REST 接口。我们还需要处理另一个东西，叫做序列化器。

### 用于处理模型的序列化器

序列化器允许将复杂数据（对我们来说最重要的是模型实例）转换为 Python 原生数据类型，同时也提供反序列化功能，即反向操作，将解析后的数据转换回复杂类型。仔细想想，REST API 需要这两者，因为 REST 所基于的 HTTP 协议始终是基于字符串的。你可能会向 RESTful 端点 POST JSON 数据，但 JSON 本身就是一个字符串。这个字符串需要被转换为 API 所用语言能够处理的原生数据类型，然后还需要一种机制将原生数据类型转换回 JSON（或 XML，或任何其他通过 HTTP 返回给客户端的格式）。这就是序列化器在 Django 世界中的用武之地。

要创建序列化器，我们首先在 `restapi` 应用中添加另一个新文件，命名为 `serializers.py`（Django 的命名规则总是这么可预测，对吧？）。然后，和 `models.py` 一样，我们先进行一些导入：

```
from rest_framework import serializers
from restapi.models import Ingredient, MenuItem, Recipe
```

首先，和模型类一样，我们将使用 Django 提供的几个功能，它们都在 `serializers` 对象中。接着，我们需要导入之前创建的模型类，因为我们即将编写的序列化器类会引用它们。

第一个类（总共会有三个，分别对应我们的 `Recipe`、`Ingredient` 和 `MenuItem` 模型类）是 `IngredientSerializer`（类名必须遵循“`<模型类名>Serializer`”的格式）：

```
class IngredientSerializer(serializers.ModelSerializer):
    class Meta:
        model = Ingredient
        fields = ("id", "name", "amount", "amount_unit")
```

首先，你可能会疑惑为什么在代码中，`Ingredient` 模型类的序列化器排在 `Recipe` 模型类的序列化器之前，而在 `models.py` 文件中我们是先定义 `Recipe` 类的。通常顺序无关紧要，但在这里*确实*重要，因为接下来要看的 `RecipeSerializer` 引用了 `IngredientSerializer`，如果顺序颠倒，就会报错。  
序列化器类继承自 `serializers.ModelSerializer` 类，和模型类一样，它赋予我们的类一些由 Django 定义的基本行为，并实际上将其“转变”为一个序列化器。  
另一个重要部分是 `class Meta:` 这一行，这需要一些解释。  
Python 支持*元编程*的概念。其中包含元类的概念，元类是一种帮助实例化其他类的类。这个概念的一部分是能够在代码之外提供关于类的信息（如果你见过 Java 中的注解，那你就见过元编程的一种形式）。对于这个序列化器，我们实际上是在 `IngredientSerializer` 类上声明了一个名为 `Meta` 的内部类（是的，Python 允许内部类或嵌套类），这是一个特殊情况，因为 Django 知道它并知道如何使用它。然后，在它下面，我们向 Django 提供了一些选项，这样当它创建这些序列化器实例时，就知道如何配置该实例。在这里，我们告诉它这个序列化器知道如何序列化和反序列化哪个模型对象（`Ingredient`），并且我们告诉它在执行这些操作时要包含哪些字段，因为你可能并不总是希望包含所有字段（稍后会详细说明！）。

现在，Django 拥有了序列化和反序列化 `Ingredient` 对象所需的所有信息。  
类似地，我们对 `Recipe` 模型类也做同样的操作，但这次需要多做一点工作。不过在此之前，开头部分是一样的：

```
class RecipeSerializer(serializers.ModelSerializer):
    class Meta:
        model = Recipe
        fields = "__all__"
```

在这个例子中，我们希望序列化所有字段，`__all__` 值是一个方便的快捷方式，可以告诉 Django 这一点。实际上，除非你有特定的理由不这样做，否则这应该是你默认使用的设置。

接下来，我们需要向序列化器添加一个字段：

```
ingredient_set = IngredientSerializer(many=True)
```



这是一个用于存储 `Ingredient` 对象集合的字段，
因为如果一份食谱不告诉你该用什么食材，那它显然没什么用！
请注意，该字段引用了 `IngredientSerializer`，
这就是为什么它必须被首先定义（因为请记住 Python
是自上而下执行代码的）。这个构造函数调用（也就是这里的写法）
指定了该字段可以引用该对象的 `多个` 实例。
这就是为什么我们不能在 `IngredientSerializer` 中使用 `__all__` 快捷方式的原因。
如果我们那样做了，稍后尝试向我们的 REST API 发送 POST 请求创建食谱时，就会产生错误。

接下来，我们必须处理这样一个事实：用于创建食谱而 POST 过来的 JSON 数据可以（并且通常也会）包含一个食材数组。
Django 不知道如何自动处理这种嵌套数据，尤其是当涉及到我们必须在序列化器中编写特殊代码来处理的关系时。
因此，为了让这一切正常工作，我们必须编写 Django 和 DRF 在创建 `Recipe` 实例时将使用的代码。
幸运的是，这段代码并不复杂：

```
def create(self, validated_data):
ingredient_validated_data = validated_data.pop("ingredient_set")
recipe = Recipe.objects.create(**validated_data)
ingredient_set_serializer = self.fields["ingredient_set"]
for each in ingredient_validated_data:
each["recipe"] = recipe
ingredient_set_serializer.create(ingredient_validated_data)
return recipe
```

我们重写了 `create()` 方法，该方法接收一个对序列化器实例的引用以及发送到序列化器中的已验证数据。Django 和 DRF 具备以多种方式验证（和转换）传入数据的能力，但 Fooderator 除了默认的验证（例如根据需要将字符串转换为数值）之外，没有做任何其他事情，所以这部分很简单。
因此，第一步是获取食材的数据。如果你思考一下稍后这里会发生什么，客户端最终会向我们的 REST API 的食谱创建端点 POST 一个 JSON 数据，并且该 JSON 将包含一个食材数组。Django 会解析所有这些数据，并将数据提供给我们，放在 `ingredient_set` 字段中。
所以，我们获取它，因为我们会用到它。接下来，我们调用 `Recipe.objects.create()` 方法。这使用了 `**` 符号，它为你提供了所有的关键字参数（除了那些对应形式参数的参数）。这是 Python 中的一个快捷方式，允许你向函数传递一个可变的关键字参数列表，正如这里所示。
有了这些数据，Django 知道如何创建一个实例，所以我们得到了一个填充了数据字段的 `Recipe` 模型类实例。这就是我们一对多关系中的“一”。Django 不仅知道如何创建模型类实例，还知道如何在数据库中创建一条食谱记录。然而，它不知道如何创建与该食谱记录相关的食材记录。我们必须自己来做这件事。为此，我们首先需要一个 `IngredientSerializer` 实例，我们可以通过引用 `RecipeSerializer` 实例中的 `ingredient_set` 字段来获得它（请记住，根据前面的内容，它实际上就是一个 `IngredientSerializer` 实例）。
接下来，我们遍历 Django 解析出来的食材列表。在这里，你可以看到 Python 中 `for` 循环的样子，或者至少是它的其中一种形式。由于 `ingredient_validated_data` 是一个可迭代的列表，我们可以像这样轻松地将其放入一个 `for` 循环中。然后，对于列表中的每个食材，我们将 `recipe` 字段设置为引用几行前创建的 `Recipe` 对象。这满足了一对多关系中的“多”这一部分，因为由于 Django 只支持多对一关系，这意味着每个子对象必须引用父对象（每个“多”必须引用每个“一”），现在它做到了（Django 知道如何在数据库中创建食材记录，但它处理不了的是创建时的关系）。
最后一步是使用我们之前获得的那个 `IngredientSerializer` 实例，并要求它对食材列表进行序列化。然后，我们只需返回 `Recipe` 实例，因为这就是 `create()` 方法必须返回的内容：序列化器所处理的模型类的一个实例。完成这些之后，我们现在就在数据库中保存了一份食谱，以及它的所有食材（因为得益于 Django 的 ORM 方法，这一切都在幕后自动为我们完成了）。

类似地，当更新一份食谱时，我们也必须更新食材，原因与我们在 `create()` 方法中必须自己处理它是一样的。然而，为了简单起见，我选择的方法是实际删除所有现有的食材记录，然后重新创建它们。这比尝试更新每种食材要简单，但最终效果实际上是相同的。因此，我们必须编写的 `update()` 方法中的代码看起来与 `create()` 方法非常相似，只是多了几行代码：



```
def update(self, instance, validated_data):
instance.name = validated_data["name"]
instance.description = validated_data["description"]
instance.rating = validated_data["rating"]
instance.serves = validated_data["serves"]
instance.save()
for ingredient in instance.ingredient_set.all():
ingredient.delete()
ingredient_set_serializer = self.fields["ingredient_set"]
ingredient_validated_data = validated_data.pop("ingredient_set")
for each in ingredient_validated_data:
each["recipe"] = instance
ingredient_set_serializer.create(ingredient_validated_data)
return instance
```

由于我们重写了 Django 默认会为我们执行的操作，因此必须确保实现与默认实现等效的功能，这意味着要将四个字段设置为通过 `validated_data` 集合传入的新值。完成后，我们需要在实例上调用 `save()` 方法，该方法会更新数据库（在 `create()` 方法中，我们无需自行执行此操作，因为它是 `Recipe.objects.create()` 调用的一部分）。

接下来，我们必须从数据库中删除食材记录。为此，我们将使用可用的多个查询函数之一，在本例中是 `instance.ingredient_set.all()`，因为我们当然要处理所有食材。这会执行一条 SQL 查询，返回一个名为 `QuerySet` 的对象，它本质上是以可迭代形式呈现的 SQL 查询结果，这意味着我们可以再次使用 `for` 循环对其进行迭代。对于每个结果，我们可以调用其 `delete()` 方法从数据库中删除该记录。

因此，此时数据库中有一条已更新的食谱记录，但没有食材记录。所以，和之前一样，我们需要创建这些食材记录，代码与 `create()` 方法中的相同，因为实际上，我们*正在*创建新的食材记录。最后，返回实例（一个 `Recipe` 模型类实例），以满足 `update()` 方法的约定。就这样，大功告成！

最后一个序列化器用于购物清单上的菜单项：

```
class MenuItemSerializer(serializers.ModelSerializer):
class Meta:
model = MenuItem
fields = "__all__"
```

这是最简单的序列化器，因为我们不需要执行任何特殊逻辑，也不需要从序列化中排除任何字段，所以它几乎是最精简的，但完全能够胜任工作。

最后：添加我承诺的那些视图！
现在我们已经有了模型类以及能够处理它们的序列化器，是时候编写支持每个 RESTful 端点的代码了。这些被称为“视图”，在 Fooderator 项目中，它们是相对简单的组件，你之前已在 `urls.py` 文件中将它们映射到了 URL。

首先，像通常情况一样，我们需要进行一些导入：

```
from django.http import HttpResponse
from rest_framework import status
from rest_framework.response import Response
import rest_framework.generics
import json
from restapi.models import Ingredient, MenuItem, Recipe
from restapi.serializers import MenuItemSerializer, RecipeSerializer
```

由于这些函数将提供某种 HTTP 响应，我们需要从 `django.http` 包中导入 `HttpResponse` 对象来协助完成。此外，由于我们讨论的是 REST 端点，HTTP 状态码具有特定含义，我们需要使用它们，这可以通过 DRF 包中的 `status` 对象实现。显然，我们需要渲染响应，因此也需要 `Response` 对象。我们从 DRF 需要的最后一个导入是 `generics` 对象，它提供了用于告知 DRF 我们的视图将支持哪种 HTTP 请求类型的函数，这对于构建 REST API 至关重要。然后，由于我们知道将返回 JSON 格式的数据，因此导入 Python 原生提供的 `json` 包来帮助我们生成 JSON。之后，我们当然还需要模型对象和序列化器，因此将它们全部导入。

食谱

至此，我们准备编写第一个视图，用于列出和创建食谱，代码如下：

```
class RecipeListCreateAPIView(rest_framework.generics.ListCreateAPIView):
"""此端点允许列出数据库中的所有食谱（GET），或创建一个食谱（POST）"""
queryset = Recipe.objects.all()
serializer_class = RecipeSerializer
```

呃，等等，这是一个类，而不是函数，对吧！？确实如此！这被视为“基于类的视图”（与稍后我们将看到的基于函数的视图相对），其优势在于，由于类可以继承其他类，因此它们可以自动获得功能（稍后你将看到一个“裸”Python 函数作为视图的对比示例）。在本例中，我们的 `RecipeListAPIView` 继承了 `rest_framework.generics.ListCreateAPIView` 类。这一点很重要，因为该类告诉 Django，此视图将分别处理用于列出食谱的 GET 请求和用于创建食谱的 POST 请求。你可以继承多个类，稍后你还会看到一两个，但这完全取决于你希望给定视图类处理哪些 HTTP 方法。
你在类定义后面看到的那个带有三个引号的奇怪字符串被称为*文档字符串*，它是一个字面字符串，可以跟在函数、方法、类或模块定义之后。正如我之前简要提到的，Python 中的三个引号允许你拥有跨越多行的字符串，无论它是否是文档字符串。在这里，它全部在一行上，但由于它跟在类定义之后，因此它是一个文档字符串。顾名思义，文档字符串用于记录代码（通常供各种工具使用，这通常是它们与常规 `#` 注释的区别），在我们的例子中，稍后你会看到，它们会引出一个相当强大的机制。但现在，只需注意它如何记录此函数的功能即可。
类内部的代码（在构造实例时执行）是实际执行工作的部分。默认情况下，像这样的构造函数中的代码将处理 GET 请求。`Recipe.objects.all()` 函数返回一个包含数据库中所有食谱记录的 `QuerySet`。通过将 `serializer_class` 变量设置为 `RecipeSerializer` 的实例，Django 可以为我们序列化该 `QuerySet`，并自动以 JSON 格式返回响应。正是因为这个类继承了 Django 提供的视图类，Django 才知道如何完成所有这些操作，这使得我们只需编写很少的代码就能实现此端点所需的功能。

对于创建食谱，涉及的工作稍多一些，因此我们需要自己编写代码：

```
def post(self, request, *args, **kwargs):
if serializer.is_valid():
recipe = serializer.save()
serializer = RecipeSerializer(recipe)
return Response(serializer.data, status=status.HTTP_201_CREATED)
return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
```



如你所见，`post()` 方法被重写了。我们之所以需要这样做，原因与之前在 `Recipe` 序列化器中编写代码相同：因为存在一对多关系。不过，这里要做的事情少一些，因为大部分工作都由基类完成了。

`post()` 方法接收一个类的引用、传入的请求对象以及各种参数。第一步是确保序列化器能够通过调用其 `is_valid()` 方法，将传入的 JSON 字符串解析成一个 Recipe 对象。假设验证通过，我们便请求序列化器将菜谱保存到数据库（由 Django 的 ORM 功能处理）。之后，我们获取该序列化器的引用，并将刚刚创建并保存的 `Recipe` 模型对象传递给它。我们之前看到的序列化器代码已经负责确保：如果菜谱 JSON 中传入了任何食材记录，这些记录将被创建到数据库中，并正确关联到菜谱记录，从而建立关系。最后，我们只需返回新创建的菜谱，因为这是我们的创建端点所承诺的约定。为此，我们返回一个新的 `Response` 对象，并在构造时传递序列化器的 `data` 属性（它会自动为我们生成 JSON）以及一个合适的 HTTP 状态码，此处为 201 CREATED。如果由于某种原因序列化器无法解析传入的数据，我们将返回 400 BAD REQUEST。

这样就处理了菜谱的列表和创建功能。那么更新和删除菜谱呢？事实证明，这要简单得多：

```
class RecipeUpdateDeleteAPIView(rest_framework.generics.RetrieveUpdateDestroyAPIView):
"""此端点允许通过传入 ID 来更新菜谱"""
queryset = Recipe.objects.all()
serializer_class = RecipeSerializer
```

是的，仅此而已！基类——这次是 `RetrieveUpdateDestroyAPIView`，因为它处理更新和删除（也处理单个菜谱的检索，尽管我们在 Fooderator 中没有使用该功能，但在撰写本文时，似乎没有专门*只*用于更新和删除的基类）——几乎为我们处理了一切。我们唯一需要做的就是提供一个 `QuerySet` 供其操作，以及要使用的序列化器类。之后，Django 及其 ORM 魔法就知道如何从该 `QuerySet` 中删除和更新菜谱了，所以我们可以放心了！

菜单项

处理菜单项要容易得多，因为无需担心嵌套数据，所以基类几乎会为我们处理所有事情。我们只需要两个精简的类，从这一个开始：

```
class MenuItemListCreateAPIView(rest_framework.generics.ListCreateAPIView):
"""此端点列出数据库中的所有菜单项"""
queryset = MenuItem.objects.all()
serializer_class = MenuItemSerializer
```

与菜谱一样，一个类同时处理菜单项的列表和创建。我们再次只需提供一个 `QuerySet` 和要使用的序列化器类，其余的都是自动完成的。

与菜谱不同，我们无法更新菜单项，因此我们只需要一个用于删除的类：

```
class MenuItemDeleteAPIView(rest_framework.generics.DestroyAPIView):
"""此端点允许通过传入 ID 从数据库中删除菜单项"""
queryset = MenuItem.objects.all()
serializer_class = MenuItemSerializer
```

`DestroyAPIView` 基类正是我们所需要的。但是，您可能会注意到，这个类——除了基类之外——与 `MenuItemListCreateAPIView` 类完全相同，并想知道为什么它们不能合并成一个类。理论上可以，但在实践中，我找不到一个同时支持列表和删除的基类，所以我们需要两个独立的类来完成这项工作。
有一个 `GenericView` 基类，理论上您可以通过重写 `get()`、`post()`、`delete()` 等方法，在一个类中实现所有功能。但这样一来，我们实际上并没有充分利用 Django 和 DRF 的潜力，因为其意义在于让我们自己编写尽可能少的代码。不过，如果您有需要，这确实是一个选择。
就是这样！我们现在有了能够处理菜谱和菜单项所有四种 CRUD 操作的视图！
接下来，让我们在下一章讨论我们需要为客户端提供的最后一个 REST API 功能。

特殊情况：购物清单
为了向用户显示购物清单，我们必须进行一些计算。计算很简单：遍历数据库中的菜单项，对于它们引用的每个菜谱，收集所有菜谱中所有唯一的食材及其数量。食材通过名称和计量单位的组合（忽略大小写差异）来判定是否“唯一”。换句话说，一杯胡萝卜被认为与一磅胡萝卜是不同的食材。我这样做是因为用户可以自由输入单位，并且他们可能希望根据这些单位将食材视为不同的东西（我的妻子，一位专业厨师，建议这样处理，而我几乎连微波炉都不会用，所以我听从了她的建议！）。这也意味着“carrots”和“caruts”也是不同的食材，这类拼写错误完全由用户负责。

这个 API 函数的不同之处在于，我们实际上不需要 DRF 来实现它，我们需要完全自己编写一个函数。而且，这次我确实指的是函数，而不是类。我将逐段讲解，但以下代码是一个完整的函数：

```
def make_shopping_list(request):
menuitems = MenuItem.objects.all()
```

因此，我们首先定义一个函数，其参数是一个 `request` 对象，由 Django 提供。然后，函数中做的第一件事是获取数据库中所有菜单项的 `QuerySet`。

接下来，我们创建一个字典：

```
dict_shopping_list = {}
```

Python 中的字典是一个键值对象，本质上与 JavaScript 中的对象字面量相同。这个特定的字典将用于存储要在购物清单中向用户展示的食材。字典中的每一项都将以“<食材名称><计量单位>”的小写形式作为键，如前所述。每个条目的值本身将是一个对象，包含该食材的名称、计量单位和数量。

接下来，我们开始遍历菜单项：

```
for menuitem in menuitems:
print(menuitem)
ingredients = Ingredient.objects.filter(recipe_id=menuitem.recipe_id)
print(ingredients)
print(ingredient)
key = ingredient.name.lower() + ingredient.amount_unit.lower()
if key in dict_shopping_list:
print(dict_shopping_list[key])
dict_shopping_list[key]["amount"] = dict_shopping_list[key]["amount"] + ingredient.amount
else:
dict_shopping_list[key] = {
"name": ingredient.name, "amount_unit": ingredient.amount_unit, "amount": ingredient.amount
}
print("dict_shopping_list", dict_shopping_list)
```



对于每一项，我们使用 `print()` 输出它（这调用了我们在模型类上编写的自定义 `__str__` 函数），仅用于调试目的。接下来，我们按照之前描述的方式，在字典中构建配料的 `key`。Python 字符串提供了多个函数，其中之一是 `lower()`，用于转换为小写。

之后的 `if` 语句检查该键是否已存在于字典中。如果存在，则通过方括号表示法（就像在 JavaScript 中一样）从字典中按键检索对象，`print()` 输出当前值，然后 `amount` 会按当前正在处理的配料数量增加。如果在字典中未找到该键（`else` 块），则创建一个新对象，并将其作为该键在字典中的值。

在该次迭代结束时，`print()` 输出字典，以便我们确保一切符合预期。

最后一步是创建一个对象数组返回给客户端，因为我们的客户端代码需要显示这些内容，正如你将在下一章中看到的：

```
arr_shopping_list = []
for ingredient in dict_shopping_list:
arr_shopping_list.append(dict_shopping_list[ingredient])
print("arr_shopping_list", arr_shopping_list)
```

创建了一个新数组，然后我们遍历字典中的条目，使用 Python 数组提供的 `append()` 方法将对象添加到数组末尾。

完成后，我们可以轻松地将其返回给客户端：

```
return HttpResponse(json.dumps(arr_shopping_list, indent=4))
```

Python 提供了一个内置的 `json` 包，其中包含多个用于处理将 Python 类型转换为 JSON 的函数，而 `dumps()` 可能是最重要的一个。你只需将想要转换为 JSON 的内容传入，并可选地指定缩进使用的空格数（这仅在调试时便于阅读 JSON 时重要，使用它的代码并不关心），它会返回一个字符串，即生成的 JSON。在这里，我们将其传递给 `HttpResponse` 函数，以将该 JSON 返回给客户端（这与之前的 `Response` 函数不同，因为这是一个“裸”HTTP 响应，不是 Django 和 DRF 为我们创建的）。请注意，状态码将自动设置为 200，因此开发人员无需对响应状态码进行特殊处理。

我们需要做的最后一件事是添加一种通过 URL 访问此函数的方法，因为目前我们还无法做到。为此，我们必须回到 `fooderator/fooderator/urls.py` 文件中，并向 `urlpatterns` 添加一个条目：

```
from restapi.views import make_shopping_list
path("makeShoppingList/", make_shopping_list)
```

这不是由 DRF 处理的，这就是为什么它必须添加在这里，而不是在 `restapi` 应用本身中。我们还需要导入该函数，否则无法在调用 `path()` 时引用它。至此，我们拥有了一个功能齐全（至少满足 Fooderator 的需求）的 REST API，可以开始使用了！现在，让我们讨论与之相关的另外两件事：记录我们的 API 和测试我们的 API。

自动生成文档
将 DRF 与 Django 结合使用的最佳之处在于，我们可以为 REST API 自动生成一些非常不错的文档。不仅仅是文档，我们还可以自动获得一个页面，在其中可以与 API 交互以轻松测试它。

要实现这些巧妙的功能，我们需要添加一些内容。首先，在 `fooderator/fooderator/settings.py` 文件中，我们需要添加一个设置：

```
REST_FRAMEWORK = {
'DEFAULT_SCHEMA_CLASS': 'rest_framework.schemas.coreapi.AutoSchema'
}
```

这告诉 DRF 使用 `AutoSchema` 类来内省我们的视图并为其生成文档——即所谓的 API 模式。要使这一切正常工作，需要多个部分，但此设置是我们*必须*指定的唯一一项；其他所有内容都使用智能默认值自动完成（当然，如果你愿意，可以覆盖它们，甚至可以提供 `AutoSchema` 的子类来执行完全不同的操作）。

完成此操作并重新启动应用后，文档将生成，但我们仍然需要一种访问它的方式。我们可以通过在 `fooderator/fooderator/urls.py` 文件中添加一个导入和一个新的 `urlpatterns` 数组元素来实现。首先，新的导入：

```
from rest_framework.documentation import include_docs_urls
```

然后，新的元素：

```
path("docs/", include_docs_urls(title="Fooderator REST API")),
```

这两者共同作用，添加了一个 URL，Django 将通过将请求发送到 DRF 提供的 `include_docs_urls` 视图来处理它。指定的 `title` 只是文档页面上显示的标题，如果你项目中有多个 API 需要记录，这会很方便。

完成所有这些后，可以通过 URL `http://127.0.0.1:8000/docs` 访问文档页面。访问时看到的内容如图 13-5 所示。

![](img/491030_2_En_13_Fig5_HTML.png)

Fooderator REST API 的截图。该页面列出了 recipe 下的选项，包括 list 和 create，以及相关参数。

图 13-5
自动生成的 API 模式文档页面

你可以在左侧看到我们之前指定的标题，我展开了 recipe 部分并向下滚动了一点，以显示 list 和 create 端点。此处还显示了 recipe 和 menu items 的其他端点（但请注意，用于生成购物清单的视图没有显示，因为请记住该函数不是 DRF REST 端点）。如你所见，它显示了要使用的 URL 和 HTTP 方法，并且还显示了你在前面代码中看到的那些文档字符串。对于创建 recipe 的情况，它还显示了正文内容必须是什么。依我看，这真是一份非常不错的文档！

更棒的是，你可以单击每个端点旁边的“Interact”按钮。例如，查看图 13-6，我在 recipe list 端点上进行了此操作。

![](img/491030_2_En_13_Fig6_HTML.png)

列表对话框的截图。recipe 的程序代码，以及底部的发送请求选项，该选项被高亮显示。

图 13-6
使用 list 端点

我继续单击了“Send Request”按钮，这就是为什么你会在右侧看到响应（不用担心你看到的实际数据，这只是我在测试代码时使用的虚拟数据，所以它看起来不像一个合适的 recipe，至少不是我想吃的！）

对于 create 端点，图 13-7 显示了接受数据的端点的样子。

![](img/491030_2_En_13_Fig7_HTML.png)

创建页面的截图。ingredients 集合、name、description、rating 和 serves，以及 recipe 的程序代码。

图 13-7
创建新 recipe



左侧的所有字段均由系统自动提供，因为 DRF 和 Django 拥有模型类可供使用，因此它们知道需要哪些数据。对于配料集合而言，由于它需要我们在前面看到的额外代码，而不仅仅是模型中的字段，因此系统无法智能地为我们提供这些字段。不过，我们可以手动输入正确的 JSON 格式数据，然后点击“发送请求”按钮，就像我刚刚做的那样。响应结果同样显示在右侧。

因此，这个文档页面非常有用，甚至可以用来测试我们的 REST API。当然，你也可以像前面章节讨论的那样，使用 curl 来完成测试。但是，有一种事实上的行业标准工具，它能提供比单独使用 curl 或这个文档页面更强大的功能，我想现在就来讨论一下。

**使用 Postman 进行测试**

Postman（你可以在 postman.com 获取）实际上是一个多功能的工具，但就我们这里的目的而言，唯一重要的是它是一个用于处理 API 的工具。不仅仅是 REST API，任何可以通过 HTTP 调用的 API 都可以在 Postman 中使用。

这个应用长什么样呢？至少在 Windows 机器上，它看起来像图 13-8。

![](img/491030_2_En_13_Fig8_HTML.png)

我的工作区页面截图。该页面列出了食谱列表下的选项，包含 GET 和 Body 代码以及相应的参数。

**图 13-8** 首次接触 Postman

Postman 是那种可以专门写一整本书的工具——我无法在这里涵盖所有内容。但我可以指出一些最关键的元素。

首先，左侧是你的工作区。一个工作区可以包含任意数量的集合，这些集合是包含若干请求的组。从概念上讲，我倾向于将集合视为我正在处理的项目。一个集合下可以有请求和文件夹，你可以按照任何你喜欢的方式组织内容；没有固定的规则。在这里，你可以看到我设置了几个集合，一个用于我正在处理的一些针对亚马逊云服务中 Lambda 函数的测试请求。另一个用于我名为“我的应用”的秘密项目。还有 Postman Echo 集合，这个集合在你安装 Postman 后会自动出现，它允许你使用 Postman 自身提供的 API 来熟悉这个工具。

当然，还有 Fooderator 本身。在它下面，你可以看到我有两个文件夹，一个用于与食谱相关的请求，另一个用于与菜单项相关的请求。我还有一个用于生成购物清单的请求，它没有放在文件夹里，这是一个很好的例子，证明你可以在这里放置任何你喜欢的请求，而不仅仅是 RESTful 风格的请求。

在右侧，你可以看到可以同时打开多个请求，每个请求都成为一个标签页。这里，我正位于食谱列表端点的标签页上，并通过点击右侧的“发送”按钮调用了该端点。结果显示在下方。你可以查看响应本身，以及通过 JSON 上方的标签页查看响应的 Cookies 和 Headers。响应本身可以以原始形式查看，也可以以“美化”形式查看，这通常是你查看 JSON 时最希望的方式。

在响应上方，你会看到一个区域，你可以在其中输入查询参数或 Body 内容（如果你将 URL 旁边的 HTTP 方法更改为 GET 之外的其他方法）。还可以通过点击 URL 下方的标签页，向请求中添加授权数据、Headers 和 Cookies。每个标签页都有合适的输入区域供你输入数据。

你可以右键点击左侧树状结构中的元素，那里会有创建集合、文件夹和请求的选项。这就是我为 API 中的每个端点所做的操作。然后，对于每个端点，你只需输入 URL，选择正确的 HTTP 方法，根据需要提供查询参数或 Body 内容，就可以开始使用了！

这听起来已经很方便了，但 Postman 实际上还能做更多事情。例如，可以用 JavaScript 编写测试脚本，并针对你的 API 执行这些脚本，这样在创建 API 时就可以使用测试驱动开发方法。你甚至可以创建模拟服务器，来模拟你的服务器端代码最终会执行的操作。如果你想先专注于客户端代码，而暂时不过多考虑服务器端代码，这会非常方便。

而且，也许最棒的部分是：所有这些都存储在云端！你可以从一台机器切换到另一台机器，只要你创建了 Postman 账户，你所有的集合、配置以及所有内容都可以跟随你跨机器使用！

这实际上只是对 Postman 的一个高级介绍；它还能为你做更多的事情。正如我在开头提到的，Postman 是这类工具的事实标准，但它并不是唯一的选择。Insomnia（`insomnia.rest`）是一个与 Postman 类似的工具，和 Postman 一样，它提供免费版本，如果你的需求需要，也有几个付费版本。功能是相似的，尽管我个人认为 Postman 更精致、更强大一些。但在过去几年里，我也经常使用 Insomnia，从未觉得它在任何重要方面有所欠缺。

无论如何，这类工具虽然非常有用，但并非必需。你总是可以使用好用的老牌工具 curl，当然，DRF 生成的文档页面也相当不错。如果你是 VS Code 的粉丝——现在很多人都是——那么有很多用于处理 REST API 的扩展（在市场中快速搜索“rest client”，你会找到目前最流行的扩展，而且还有更多选择）。关键是，有很多方法可以测试和开发你的 REST API；Postman 只是其中之一——尽管它是一个非常好的选择！



在 API 旁提供静态内容
下一章我们将处理客户端代码，但先快速讨论如何提供静态内容——因为到目前为止，我们只讨论了构建 RESTful API。

实际上，Django 开箱即用即可提供静态内容。你只需在任意应用目录下添加一个`static`目录，以我们的`client`应用目录为例。完成此操作后，即可通过以下方式访问这些文件：

```
http://127.0.0.1:8000/static/
```

没错，就这么简单，你就拥有了一个小型网页服务器！
此时，如果你已下载本书代码，应该能够运行服务器（假设已安装 Python、Django、DRF 和 Core API）。在进入下一章前，请确保你能成功运行服务器，并最好能用 Postman 与 API 进行交互。

建议练习
关于 Fooderator 服务端，我只有三个建议，但如果你尝试完成它们，将会颇具挑战性，更重要的是，这将迫使你更深入地学习 Django、Python 和 DRF：

*   为每个菜单项添加存储宾客数量的功能，并据此计算购物清单数量。目前，我们知道每份食谱可供多少人食用，如果晚餐宾客数量恰好固定，这固然很好。但若能针对特定菜单项设定“20 人共进晚餐”，并自动计算所需食材数量，让你购买足够食物，那就更好了。

*   虽然 SQLite 是个不错的小型数据库引擎（说实话，这个评价可能还低估了它），但通常你不会在生产环境中使用它。那么，不妨尝试搭建 MySQL 服务器并将 Fooderator 连接上去？你需要研究如何配置 Django 应用以使用独立数据库，但 Django 完全支持此功能，且大部分情况下只需修改配置，很可能无需改动代码。

*   还记得有些端点我们其实并不需要吗？你能找出如何配置 Django 应用来禁用这些端点而不破坏其他功能吗？

本章小结
在本章中，我们构建了 Fooderator 应用的服务端。在此过程中，你学到了不少知识：从 Python 基础，到 Django 框架，再到如何结合 DRF 构建 RESTful 接口，以及如何用 Postman 测试 API。
下一章，我们将自然转向构建 Fooderator 客户端，这同样会带来一批新知识！

