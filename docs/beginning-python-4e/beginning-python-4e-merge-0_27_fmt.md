# 27. 活动三：使用 Flask 构建一个 Web 应用

你已经在第 15 章中简要地接触过 Flask。简单来说，它是一个用于在 Python 中开发 Web 应用的框架。到目前为止分配的空间并不能完全体现它的价值。然而，Flask 允许你快速、轻松地开发 Web 应用，这使得它非常受 Python 程序员的欢迎。在这个活动中，我们将更深入地了解这个框架，并查看一系列示例，帮助你熟悉它。然后，你可以根据自己的需要决定是否深入研究，通过查阅文档或阅读关于该主题的许多书籍。

## Flask：Web 应用的轻量级微框架

Flask 是一个用于在 Python 中开发 Web 应用的轻量级框架，旨在简单且可扩展。其模块化结构和简约设计使其成为寻求在构建 Web 应用时具有灵活性和控制力的开发者的热门选择。当我们说 Flask 是一个小型、轻量级的框架时，这意味着它旨在为 Web 应用开发提供基本功能，而不增加太多复杂性或强加严格的架构。由于它非常简单，Flask 对初学者来说非常易于上手。学习曲线比一些更复杂的框架要平缓，它允许开发者快速开始构建 Web 应用，而无需一开始就处理大量高级内容。

要安装 Flask，你只需打开终端并输入以下命令：

```
$ pip install flask
```

安装完成后，打开 Jupyter Notebook（见第 2 章），从文件管理器创建一个 `chapt27` 文件夹，并在其中创建一个新的笔记本。一旦进入新创建的笔记本，让我们测试 Flask 安装是否正确。在一个新的单元中，输入以下内容并执行。

注意

在这里，我们使用感叹号来表示 shell 命令。如果你想，你可以在终端中执行命令，而不使用感叹号。

```
!flask --version
```

结果，你应该得到类似于以下文本的内容，显示相关组件的当前安装版本。

```
Python 3.11.6
Flask 3.0.0
Werkzeug 3.0.1
```

Werkzeug ([`https://werkzeug.palletsprojects.com`](https://werkzeug.palletsprojects.com)) 是 Flask 用于通过 Web 服务器网关接口 (WSGI) 与 Web 服务器通信的低级实用程序库。

因此，你已经验证了 Flask 的正确安装；现在你准备好开始使用了。你可以创建一个新的 Python 文件，导入 Flask，并开始定义你的 Web 应用。然而，为了进一步扩展你对开发项目和应用程序选项的了解，以及进行更多互动活动，让我们看看另一个工具！

## JupyterLab

JupyterLab 通过提供基于组件的界面扩展了笔记本概念，允许您灵活地组织和管理工作流程的数据分析和开发。它结合了我们在以文件为中心的 IDE（如 Spyder）中看到的所有功能，以及笔记本的逐步、可视化方法。与 Jupyter Notebook 一样，JupyterLab 也运行在浏览器中，并允许您创建笔记本`.ipynb`文件，但在同一环境中，它还为您提供了 Python 脚本`.py`文件的开发工具，如 Spyder 中的编辑器和文件管理器。JupyterLab 是`jupyter`包的一部分，因此如果您已经使用过 Jupyter Notebook，您已经安装了 JupyterLab。否则，您始终可以按照以下步骤安装它。

```
$ pip install jupyterlab
```

要运行它，只需在终端中执行以下命令：

```
$ jupyter lab
```

您的浏览器应该会打开 URL `http://localhost:8888`，加载如图 27-1 所示的应用程序。

![](img/118156_4_En_27_Fig1_HTML.jpg)

Jupyter Lab 界面的截图。在左侧，文件浏览器显示在 Python 目录中名为 first dot p y 的文件，修改于 7 分钟前，大小为 160 B。在右侧，启动器提供了打开笔记本、控制台、终端、文本文件、Markdown 文件或 Python 文件的选项。

Figure 27-1

JupyterLab

应用程序中有几个面板和工具栏，您将在本章的后续内容中熟悉它们。默认显示的第一个面板是启动器，它显示一系列与各种工具对应的图标。我们有终端来启动命令，Python File 来启动用于编辑`.py`文件的文本编辑器，Python 3（在笔记本下）来创建一个新的笔记本（`.ipynb`）文件，以及 Python 3（在控制台下）来启动一个 IPython 会话。

让我们首先创建一个文件夹，例如，您可以将其命名为`chapt27`。在上面的工具栏中，点击带有+号的文件夹图标，然后在文件管理器中命名新创建的文件夹，如图 27-2 所示。

![](img/118156_4_En_27_Fig2_HTML.jpg)

JupyterLab 文件浏览器截图。在顶部突出显示了新建文件夹按钮。目录 Documents Python E d 4 包含文件夹 chapter 25、chapter 26、chapter 27 和一个未命名的文件夹。已选择 chapter 27 文件夹，它于 19 分钟前被修改。

Figure 27-2

创建活动目录

现在我们已准备好开始构建我们的 Flask 应用程序。

## Flask 入门

Flask 被认为是一个轻量级框架。让我们看看生成一个带有简单、静态消息的网页有多容易。我们需要首先了解的概念是`路由`。这个术语指的是如何将 URL 映射到处理程序，或`视图函数`，当客户端（通常是浏览器）请求该 URL 时执行。本质上，URL 的路由（或 URL 规则）定义了 Web 应用程序应该如何响应对该 URL（或与 URL 规则匹配的任何 URL）的 HTTP 请求。

在许多 Python Web 应用程序中，包括 Flask，路由通常使用接受路径（或更通用的模式）作为参数的装饰器来定义。正如本书前面所看到的，装饰器是一个修改另一个函数行为的函数。让我们看看它是如何工作的。

从启动器面板中，点击 Python File 图标以创建一个 Python 脚本（`.py`文件）。将列表 27-1 中的代码输入到编辑器中，并将其保存为`chapt27`目录中的`first.py`，如图 27-3 所示。

```
from flask import Flask
app = Flask(__name__)
@app.route('/')
def home():
    return 'Welcome to Flask!'
if __name__ == '__main__':
    app.run(debug=True)
```

Listing 27-1
一个简单的路由（first.py）

从代码中可以看出，首先创建了一个`Flask`类的实例。`__name__`参数代表当前模块的名称，`Flask`使用它来确定应用程序的根。然后，将路径`/`路由到处理程序，或视图函数`home`。当应用程序收到对路径`/`的 HTTP 请求时，会调用`home`函数，它返回消息`<h1>Welcome to Flask!</h1>`。

最后，如果 Python 文件直接执行（即，不是作为另一个脚本中的模块导入），则使用`app.run(debug=True)`启动 Flask 应用程序。`debug=True`参数启用了调试模式，这在开发期间非常有用。

![](img/118156_4_En_27_Fig3_HTML.jpg)

带有左侧文件浏览器和右侧编辑器的 JupyterLab 界面。浏览器有 Python 目录中的 first dot p y 文件。编辑器显示 first dot p y 的内容，这是一个简单的 Flask 应用程序，它定义了一个返回“Welcome to Flask!”的 home 路由。

Figure 27-3

使用 JupyterLab 开发 Python 程序

简而言之，此代码创建了一个非常简单的 Flask Web 应用程序，它将单个路径（`/*`）路由到返回欢迎消息的视图函数。转到启动器面板，并点击终端图标。将出现一个新的面板，其中包含一个终端。从那里启动程序：

```
$ python first.py
```

输出将显示一条消息，表明一个新的 Flask Web 服务器已激活，正在端口 5000 上监听，如图 27-4 所示。

![](img/118156_4_En_27_Fig4_HTML.jpg)

带有 first dot p y 文件选中的 JupyterLab 界面。在右侧，一个终端使用 Flask 运行 first dot p y。服务器以调试模式在 127.0.0.1 ratio 5000 上运行，日志指示对根和 favicon 路径的请求。

Figure 27-4

在端口 5000 上监听的 Flask 服务器

为了查看路由的结果，我们需要从浏览器中调用它。我们将使用装饰器设置的路径；只需将`/`添加到服务器名称（`http://localhost:5000`）中，即可看到应用程序的实际运行情况。结果如图 27-5 所示。

![](img/118156_4_En_27_Fig5_HTML.jpg)

打开到 localhost colon 5000 的 Web 浏览器的截图。页面以大号、粗体文本显示 Welcome to Flask!，表明 Flask Web 服务器正在运行并正确地提供 home 路由。

Figure 27-5

home 处理程序的结果

如图所示，文本正确显示。这就是 Flask 的工作方式：URL 被路由到生成和返回页面的函数。简单、快速、直观！

## 扩展Flask应用代码

现在，让我们通过两个额外的页面扩展简单的起始示例。首先，我们扩展了`first.py`的代码，如列表 27-2 所示。

```python
from flask import Flask, render_template, request, redirect, url_for, session, flash
app = Flask(__name__, template_folder='htmls')
app.config['SECRET_KEY'] = 'secret_key'
@app.route('/')
def home():
return 'Welcome to Flask!' \
'Go to my first page'
@app.route('/page')
def page():
return render_template('page.xhtml', title='Flask Page',
content='This is the content of the page.')
@app.route('/form', methods=['GET', 'POST'])
def form():
if request.method == 'POST':
name = request.form['name']
session['user'] = name
flash(f'Ciao, {name}! You have filled out' \
' the form successfully.', 'success')
return redirect(url_for('form'))
return render_template('form.xhtml')
if __name__ == '__main__':
app.run(debug=True)
```
列表 27-2
`first.py` 的扩展版本

首先，我们导入了一些新事物：

*   `render_template`函数使用 Jinja 模板系统（包含在 Flask 中）来填充源文件（例如 HTML）中的占位符，这些占位符由动态提供的值填充。
*   我们使用`request`来获取有关传入 HTTP 请求的信息。
*   `redirect`函数用于创建 HTTP 重定向响应。
*   `url_for`用于从路径构造完整的 URL。
*   `session`用于会话处理，在请求之间存储信息。
*   `flash`用于在当前会话中存储临时消息，用于下一个请求。

导入之后，我们再次构建我们的 app 对象，这次添加了一个关键字参数，告诉它在哪里可以找到模板文件。然后我们添加一个密钥，它作为会话处理的一部分使用。

> **注意**
> 在实际应用中，你会用一些安全、随机的字符串替换`secret_key`。

我们通过添加链接扩展了主页，并为其他两个路由`/page`和`/form`添加了视图函数。第一个只是渲染一个用于普通网页的 HTML 模板，拼接`title`和`content`参数。（我们稍后会回到实际的模板文件。）第二个稍微复杂一些，本质上根据如何访问它扮演两个不同的角色。通常，当直接在浏览器中访问（使用 HTTP GET 方法）时，它将渲染模板文件`form.xhtml`，其中包含用户需要填写的 HTML 表单。但是，如果作为表单的操作访问（通过 HTTP POST 方法），它将存储提交的名称到当前会话中，存储一条消息给用户，然后重定向回正常的表单页面，此时消息现在作为模板渲染的一部分显示。（这种模式称为 Post/Redirect/Get，或简称 PRG。）

通过选择菜单中的文件➤保存 Python 文件来保存所做的更改。参见列表 27-3。

```html
<html>
<head><title>{{ title }}</title></head>
<body>
<h1>{{ title }}</h1>
<p>{{ content }}</p>
<p>请填写表格<a href="/form">here</a>.</p>
</body>
</html>
```
列表 27-3
Flask 应用中的网页（`page.xhtml`）

## 创建HTML模板文件

现在，让我们为两个新路由创建 HTML 模板文件。如列表 27-3 所示，它主要由普通 HTML 组成，但它也包含用双大括号包围的字段（如`{{field}}`）。这些将在渲染时用我们提供的值替换。

### 编写page.xhtml

从启动器中，点击文本文件图标。在新文本编辑器面板中，输入列表 27-3 中的代码。然后右键单击面板顶部的文件名以打开上下文菜单。选择重命名文本。然后输入名称`page.xhtml`并单击重命名按钮，如图 27-6 所示。将 HTML 文件移动到`htmls`目录。

![](img/118156_4_En_27_Fig6_HTML.jpg)

图 27-6
编写和保存 HTML 文件

### 编写form.xhtml

用列表 27-4 中的 HTML 代码做同样的事情，将其保存为`form.xhtml`（同样在`htmls`目录中）。

```html
<html>
<head><title>Flask 表单</title></head>
<body>
<h1>填写表格</h1>
{% with messages = get_flashed_messages() %}
{% if messages %}
<ul class="flashes">
{% for message in messages %}
<li>{{ message }}</li>
{% endfor %}
</ul>
{% endif %}
{% endwith %}
<form method="POST">
<div>姓名：<input type="text" name="name"></div>
<input type="submit" value="发送">
</form>
</body>
</html>
```
列表 27-4
Flask 应用中的表单页面（`form.xhtml`）

我们的表单页面的代码稍微复杂一些。它也有看起来像`{% like this %}`的字段，这些字段用于模板渲染中的简单编程。在这里，我们正在获取在当前请求之前保存到会话中的任何消息（使用`flash`），如果有，我们将遍历它们并在无序列表中显示它们。

## 在JupyterLab中管理文件

一旦完成，你的文件管理器应该看起来像图 27-7 所示。

> **提示**
> 由于文件路径直接对应于函数调用，因此保持 Web 服务器文件结构井井有条非常重要。Web 服务器可能管理许多文件，很容易出错，导致 404 错误等问题。

![](img/118156_4_En_27_Fig7_HTML.jpg)

图 27-7
JupyterLab 文件管理器中的文件

在 JupyterLab 中，有不同方式查看文件内容，并非所有都在启动器中直接可用。例如，如果你在文件管理器中右键单击一个 HTML 文件，你会发现两种不同的查看模式：HTML 查看器和编辑器。如果你选择编辑器，HTML 文件将以语法高亮显示——这种颜色使区分不同的语法元素更容易——就像编辑 Python 代码时一样（见图 27-8)。

![](img/118156_4_En_27_Fig8_HTML.jpg)

图 27-8
HTML 编辑器以不同颜色显示文本

如果你选择 HTML 查看器，你将获得 HTML 页面的预览，就像在普通浏览器中一样。请注意，这将文件视为纯静态 HTML，模板字段被视为纯文本。不会创建或显示动态内容（见图 27-9)。

![](img/118156_4_En_27_Fig9_HTML.jpg)

图 27-9
HTML 查看器有助于你理解渲染页面的结构

然而，拥有 HTML 查看器让你可以直接在 HTML 代码中进行开发并查看结果，而无需使用其他专门的 HTML 编辑应用程序，也无需打开另一个浏览器标签。事实上，你可以将带有 HTML 查看器的 JupyterLab 标签拖到（例如）标签区域底部，并同时看到编辑器和查看器。每次你保存 HTML 时，查看器中的渲染页面将自动更新。

同样，当我们对网络服务器可访问的文件进行更改时，Flask 会立即注意到这一点并更新自身，无需我们重新启动它。

## 在浏览器中测试应用

让我们直接在浏览器中查看我们刚才所做的结果。我们首先加载主页（`http://localhost:5000`）。结果如图 27-10 所示。

![](img/118156_4_En_27_Fig10_HTML.jpg)

图 27-10
带有指向第一个页面链接的新主页

现在点击链接访问第一个页面。如图 27-11 所示，您可以看到加载的页面，其中动态插入了视图函数的返回值。主要内容在模板渲染期间被拼接。

![](img/118156_4_En_27_Fig11_HTML.jpg)

图 27-11
我们的 Flask Web 应用的第一个页面

在动态文本下方，有一些静态文本，其中包含指向第二个 HTML 页面（即表单）的链接。点击链接将加载此页面，如图 27-12 所示。

![](img/118156_4_En_27_Fig12_HTML.jpg)

图 27-12
待填写的表单页面

输入您的姓名并点击发送按钮。您将看到表单页面动态更新为您的姓名，如图 27-13 所示。

![](img/118156_4_En_27_Fig13_HTML.jpg)

图 27-13
更新了您姓名的表单页面

## 添加数据库

Flask 高度模块化，核心有限，可以通过扩展来添加额外功能。例如，如果我们想向我们的 Web 应用添加登录功能，包括用户凭据和密码，并使用数据库来存储我们的数据，我们只需安装实现这两个功能的包即可。从 JupyterLab 终端运行以下两个命令：

```
$ pip install flask_sqlalchemy
$ pip install flask_login
```

现在我们可以扩展之前的 Web 应用，添加一个登录页面来访问网站内容，并将访问凭据存储在数据库中。为了简化代码，我们将删除管理表单的部分，而是添加一个登录页面。在列表 27-5 中，您将找到`page.xhtml`的代码，其中表单的链接已被登录页面的链接替换。

```
<html>
<head><title>{{ title }}</title></head>
<body>
<h1>{{ title }}</h1>
<p>{{ content }}</p>
<p><a href="/login">您需要登录</a><br>
才能访问网站</p>
</body>
</html>
```

列表 27-5
请求登录的第一个页面（page.xhtml）

接下来的一步是创建一个 HTML 页面，类似于之前的表单，用于登录，请求用户名（电子邮件地址）和密码。列表 27-6 包含所需的 HTML。将其输入到 JupyterLab 编辑器中，并将其保存为`login.xhtml`，位于`htmls`目录中。

```
<html>
<head><title>登录</title></head>
<body>
<h1>登录</h1>
{% with messages = get_flashed_messages() %}
{% if messages %}
<ul>
{% for message in messages %}
<li>{{ message }}</li>
{% endfor %}
</ul>
{% endif %}
{% endwith %}
<form method="post">
<p>电子邮件：<input type="text" name="email"></p>
<p>密码：<input type="password" name="password"></p>
<p><input type="submit" value="登录"></p>
</form>
</body>
</html>
```

列表 27-6
访问网站的登录页面（login.xhtml）

现在我们已经创建了网页，让我们继续实现我们的 Python 部分，基于上一节中的`first.py`构建。打开一个新的`.py`文件，并将列表 27-7 中的代码复制到其中，将其保存为`server.py`。

```
from flask import Flask, render_template, request, redirect, url_for, session, flash
from flask_sqlalchemy import SQLAlchemy
from flask_login import LoginManager, UserMixin, login_user, login_required, logout_user, current_user

app = Flask(__name__, template_folder='htmls')
app.config['SECRET_KEY'] = 'secret_key'
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///database.db'
db = SQLAlchemy(app)
login_manager = LoginManager(app)
login_manager.login_view = 'login'

class User(UserMixin, db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(80), nullable=False)
    email = db.Column(db.String(120), unique=True, nullable=False)
    password = db.Column(db.String(80), nullable=False)

@login_manager.user_loader
def load_user(user_id):
    return User.query.get(int(user_id))

with app.app_context():
    db.create_all()
    if not User.query.filter_by(email='test@example.com').first():
        user_test = User(name='TestUser',
                         email='test@example.com', password='password')
        db.session.add(user_test)
        db.session.commit()

@app.route('/')
def home():
    return 'Welcome to Flask!' \
           'Go to my first page'

@app.route('/page')
def page():
    return render_template('page.xhtml', title='Flask Page',
                           content='This is the content of the page.')

@app.route('/user/<name>')
@login_required
def user_profile(name):
    return f'Profile of {name}' \
           f'Login successful. Welcome {name}' \
           'This is your profile page' \
           '<a href="/logout">Logout</a>'

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        email = request.form['email']
        password = request.form['password']
        user = User.query.filter_by(email=email).first()
        if user and user.password == password:
            login_user(user)
            return redirect(url_for('user_profile', name=user.name))
        else:
            flash('Invalid credentials. Try again.', 'error')
    return render_template('login.xhtml')

@app.route('/logout')
@login_required
def logout():
    logout_user()
    return redirect(url_for('page'))

if __name__ == '__main__':
    app.run(debug=True)
```

列表 27-7
使用新数据库登录功能的 Web 应用

大部分的代码内容基本上与`first.py`网络应用相同。让我们详细地过一遍新增的部分。为了简化，我们选择使用 SQLite，一个非常轻量级且健壮的数据库管理系统（DBMS），它将每个数据库存储在一个单独的文件中，这使得它非常适合本地使用，无需专门的数据库服务器。一旦大型网络应用项目完成并投入生产，可以很容易地用更强大的 DBMS 替换它，这得益于我们在第 13 章中已经遇到的 SQLAlchemy。我们首先定义数据库 URL（在这种情况下，基本上是一个文件名），并设置 SQLAlchemy 作为我们的对象关系映射器（ORM）。

```
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///database.db'
db = SQLAlchemy(app)
```

然后我们开始使用我们添加的另一个扩展，为我们的应用定义一个登录管理器，它将处理登录、注销和跟踪已登录用户的会话。

```
login_manager = LoginManager(app)
login_manager.login_view = 'login'
```

一旦创建了 SQLite 数据库，就需要为登录凭证创建一个表。当启动网络应用时，我们定义一个模型，将其与 SQL 表进行适当的映射，并为可以访问该站点的每个用户定义了相应的属性，包括姓名、电子邮件地址和密码。

```
class User(UserMixin, db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(80), nullable=False)
    email = db.Column(db.String(120), unique=True, nullable=False)
    password = db.Column(db.String(80), nullable=False)
```

这个底层表将在不久的将来通过`db.create_all`创建（如果它还不存在）。我们还必须将登录管理器连接到我们的模型，以便它可以比较给定人员的凭证与登录表单中输入的凭证。

```
@login_manager.user_loader
def load_user(user_id):
    return User.query.get(int(user_id))
```

现在，我们只需要进行一些初始化，这些初始化是通过应用提供的上下文管理器执行的。我们将在数据库中创建必要的表（使用`db.create_all`），然后手动插入一个测试用户，如果它还没有在那里的话。在实际的生产应用中，这当然不是你该怎么做的方法，但这对我们的小型原型来说效果很好。

```
with app.app_context():
    db.create_all()
    if not User.query.filter_by(email='test@example.com').first():
        user_test = User(name='TestUser',
                         email='test@example.com', password='password')
        db.session.add(user_test)
        db.session.commit()
```

**注意**
在任何实际应用中，你不应该像这样未加密地存储密码。相反，你会在存储密码之前使用密码的加密散列，然后在用户登录时使用相同的散列并检查两个值是否相同。为此，你可以使用`werkzeug.security`中的`generate_password_hash`和`check_password_hash`，它是与`flask`一起自动安装的。有关更多详细信息，请参阅 Werkzeug 文档（[`https://werkzeug.palletsprojects.com`](https://werkzeug.palletsprojects.com)）。

现在让我们添加几个路由。第一个是为已登录用户的个人资料页面，它通过一个动态 URL 规则引用，该规则根据用户名变化并捕获用户名。另一个有一个视图函数，它检查登录凭证并渲染模板`login.xhtml`。

```
@app.route('/user/<name>')
@login_required
def user_profile(name):
    return f'Profile of {name}' \
           f'Login successful. Welcome {name}' \
           'This is your profile page' \
           '<a href="/logout">Logout</a>'

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        email = request.form['email']
        password = request.form['password']
        user = User.query.filter_by(email=email).first()
        if user and user.password == password:
            login_user(user)
            return redirect(url_for('user_profile', name=user.name))
        else:
            flash('Invalid credentials. Try again.', 'error')
    return render_template('login.xhtml')
```

我们还添加了`/logout`的处理程序，它（惊喜，惊喜）注销用户。

现在，我们已经准备好了所有东西，让我们在 JupyterLab 中打开一个终端并运行以下命令：

```
$ python server.py
```

新的网络应用将开始监听 5000 端口。打开一个新的浏览器标签页，打开 URL `http://localhost:5000` 来查看主页。页面应该看起来像之前的例子（见图 27-10）。现在点击链接，它会带你到`page.xhtml`。这个页面现在将显示一个登录链接，如图 27-14 所示。

![](img/118156_4_En_27_Fig14_HTML.jpg)

图 27-14
请求登录以访问数据库的页面

点击登录链接，你的浏览器将打开新的页面`login.xhtml`。将出现一个表单，包含两个输入字段，一个用于电子邮件，一个用于密码。输入我们在初始化过程中添加到数据库中的凭证，如图 27-15 所示，然后点击登录按钮。

![](img/118156_4_En_27_Fig15_HTML.jpg)

图 27-15
输入凭证以访问网站

电子邮件：`test@example.com`
密码：password

此时，定制的用户个人资料页面将加载，如图 27-16 所示，底部有一个注销链接。点击该链接离开网站。

![](img/118156_4_En_27_Fig16_HTML.jpg)

图 27-16
带有注销的用户个人资料页面

这将返回主页。再次点击登录按钮。现在尝试输入错误的凭证并点击登录按钮。输入错误的凭证会产生消息“Invalid credentials. Try again”，如图 27-17 所示。

![](img/118156_4_En_27_Fig17_HTML.jpg)

图 27-17
输入错误凭证后的登录页面

## 进一步探索

本章并不旨在全面处理 Flask 框架，而是给出其潜力的一个概念，并邀请你通过文档（[`https://flask.palletsprojects.com/en/3.0.x/`](https://flask.palletsprojects.com/en/3.0.x/)）深入了解该主题。还有许多关于该主题的专业书籍，尽管我建议你关注所涵盖的版本，因为新版本发布速度非常快，你不想学习已过时的或完全过时的方法，或者错过创新功能！

### 接下来是什么？

在下一章中，我们将探讨`asyncio`的异步编程，它最近在 Python 开发者中获得了相当多的关注，完全取代了旧的工作马`asyncore`和`asynchat`。