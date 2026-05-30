# 12. Python Web 开发

Python 被广泛用于开发使用 .NET 和 PHP 无法构建的大型 Web 应用程序。

Python 支持通过不同框架执行的功能，例如 Django、Flask、Pyramid 和 CherryPy，这些框架常用于 Spotify 和 Mozilla 等网站。

你还需要 `Chapter11` 目录中的源文件。

## Web 服务器

大多数 Python Web 应用程序通过一个名为 WSGI（Web 服务器网关接口）的接口在 Web 服务器上执行。其他 Python 脚本通过 CGI（通用网关接口）执行。

这里，我们安装了 Python 解释器并为 Apache Web 服务器启用了 WSGI 适配器模块。

![](img/533819_1_En_12_Fig1_HTML.png)

一个图表展示了一台标有“客户端 Web 浏览器”的笔记本电脑连接到一台标有“服务器 192.168.1.3”的台式电脑。

图 12-1 连接到另一台机器上的 Web 服务器的示例

在本节中，你需要访问一个支持 Python 的 Web 服务器。

Aprelium 提供了一个名为 Abyss Web Server X1 的免费 Web 服务器，你可以将其安装在电脑上用于开发和测试网站：

`aprelium.com/downloads/`

![](img/533819_1_En_12_Fig2_HTML.png)

Abyss Web 服务器控制台的截图显示了一个主机表。它包括服务器和 console 配置、SSL/TLS 证书、服务器统计信息、服务器活动、帮助与支持，以及关于服务器选项的信息。

图 12-2 在本地计算机上运行的 Aprelium Web 服务器

## 安装 Web 服务器

1.  打开你保存软件包的目录。
2.  双击软件包图标。
3.  取消选择你不想安装的组件。自动启动 使 Abyss Web Server 在 Windows 会话启动时自动启动——取消选择此项。开始菜单快捷方式 允许在开始菜单中添加 Abyss Web Server 快捷方式。文档 安装帮助文件。
4.  点击下一步。
5.  选择你想要安装 Abyss Web Server 文件的目录。从现在起，`<Abyss Web Server 目录>` 将指代此目录。
6.  点击安装。

## 设置 Python 支持

1.  打开 Abyss Web Server 的控制台。确保 Web 服务器正在运行，然后打开您的 Web 浏览器，在顶部的地址栏中输入：`127.0.0.1:9999`。输入您在安装服务器时创建的管理员密码。
2.  在“主机”表中，点击您想要添加 Python 支持的主机所在行的“配置”。
3.  选择“脚本参数”。
4.  勾选“启用脚本执行”。
5.  在“解释器”表中，点击“添加”。
6.  将“接口”设置为 CGI/ISAPI。
7.  在“解释器”字段中，点击“浏览...”，转到您安装 Python 的目录，然后点击 `python.exe`。
8.  勾选“使用关联扩展名自动更新脚本路径”。
9.  在“关联扩展名”表中，点击“添加”。
10. 在“扩展名”字段中输入 `py`，然后点击“确定”。
11. 在解释器界面点击“确定”。
12. 在“脚本参数”界面点击“确定”。
13. 选择“索引文件”。
14. 在“索引文件”表中，点击“添加”。
15. 在“文件名”字段中输入 `index.pj`，点击“确定”。然后在索引文件界面点击“确定”。
16. 点击“重启”以重启服务器。

将您的脚本上传到服务器上的 `public_html` 目录；然后在您的计算机上，打开 Web 浏览器并输入您脚本的 URL：

`http://server-name/script-name.py`

例如：

`http://titan/script.py`

如果您在自己的计算机上使用 aprelium 个人服务器，您可以使用

```
http://localhost/script.py
```

要开始编写 Python 脚本，您需要告诉 Web 服务器在哪里可以找到 Python 解释器。这通常是

```
#!/python/python
```

或者在 Linux 服务器上是

```
#!/usr/bin/python
```

这是您脚本的第一行。

## 执行脚本

让我们看一个例子。查看 `script.py`。在这里，我们编写了一个脚本来输出一个简单的 HTML 页面。

![](img/533819_1_En_12_Figa_HTML.jpg)

一个 script.py 窗口包含一个 12 行代码，用于输出一个 HTML 页面。

这个页面简单地输出了标题“It works!!”。将脚本上传到您 Web 服务器上的 `public_html` 目录，然后在您的计算机上使用 Web 浏览器导航到该脚本的 URL。

![](img/533819_1_En_12_Figb_HTML.jpg)

一个 Python 标签页的窗口包含文本输入，显示“it works”，并带有两个感叹号。

在我们的实验室 URL 中，这将是

`http://titan/script.py`

让我们看一个实际的例子。在这里，我们正在创建一个简单的联系表单。用户会看到一个 HTML 表单，要求输入他们的姓名、电子邮件地址和一条消息。

![](img/533819_1_En_12_Figc_HTML.png)

一个 29 行代码窗口包含一个框起来的 9 行代码，用于创建一个联系表单，包含需要填写的详细信息，如姓名、电子邮件和消息。

当用户点击“提交”按钮时，HTML 表单会调用一个名为 `contactus.py` 的 Python 脚本。

![](img/533819_1_En_12_Figd_HTML.jpg)

一个浏览器窗口，其中包含个人详细信息的框，指向 contactus.py 窗口中一个框起来的 3 行联系表单代码。

Python 脚本处理从 HTML 表单传递过来的数据，并将其存储在一个表单对象中。

然后我们可以获取从 HTML 表单传递过来的值，并将它们存储在这个对象中。

Python 脚本使用 `print` 语句生成另一个 HTML 页面，作为对用户的响应。

![](img/533819_1_En_12_Fige_HTML.jpg)

一个 contactus.py 窗口包含一个框起来的 14 行代码，用于生成一个响应页面。

您可以在以下浏览器中看到输出。

![](img/533819_1_En_12_Figf_HTML.jpg)

一个浏览器窗口，位于 Titan 的 contact us 标签页，显示来自代码的输出，内容关于一条消息。

## Python Web 框架

如果您在 Web 开发中使用 Python，您很可能会使用 Python Web 框架，而不是我们在上一节中看到的旧式 CGI。

Python Web 框架是一组工具、库和技术的集合，允许您构建 Web 应用程序。

Python Web 框架的一个例子是 Django（发音为“Jango”）。

![](img/533819_1_En_12_Figg_HTML.png)

一个 Django 管理窗口包含一个导航窗格，其中包含功能、商店、公司、测试页面和元数据等标题，每个标题下都有列出的详细信息。

另一个例子是 Flask。让我们看看如何使用这个框架创建一个简单的 Web 应用程序。

如果您还没有安装 Flask 模块，您需要做的第一件事就是安装它。在管理员命令提示符中使用以下命令：

```
pip install Flask
```

如果您使用的是基于 Linux 的机器，请使用以下命令：

```
sudo pip install Flask
```

让我们创建一个应用程序。我们需要做的第一件事是创建我们的主程序。为此，我们创建一个名为 `app.py` 的新文件。我们已将这些文件全部包含在资源文件的 Flask 目录中。

![](img/533819_1_En_12_Figh_HTML.jpg)

一个关于 Flask Web 应用程序的 7 行代码，位于 app.py 窗口。

在这里，我们导入了 Flask 模块。

现代 Web 应用程序使用一种称为路由的技术。这意味着，我们不再使用指向页面的 URL

```
localhost/resources.php
```

而是使用一个路由

```
localhost/resources/
```

因此，我们的第一个路由是我们网站的根目录，通常是索引页面。我们使用 `@app.route('/')` 来定义它。

“/” 表示网站的根目录：

```
http://localhost:5000/
```

`def index()` 是您为之前定义的路由指定的名称。这个路由被称为 index，因为它是网站的索引（或主页）。

`host='0.0.0.0'` 意味着该应用程序可以从网络上的任何机器访问。

要运行和测试应用程序，我们需要使用开发环境打开它。这是一个简单的 Web 服务器，允许您在 Web 浏览器中打开应用程序进行测试。

为此，请在命令提示符中打开您的应用程序目录。在这个特定的例子中，应用程序文件位于 `OneDrive/Documents/Flask`。

![](img/533819_1_En_12_Figi_HTML.jpg)

命令提示符窗口中的代码显示：`D:\OneDrive\Documents\Flask>`

要启动应用程序，请输入

```
python app.py
```

一旦您按下回车键，服务器就会启动。

![](img/533819_1_En_12_Figj_HTML.jpg)

一个命令提示符窗口，`python app.py`，显示了一个正在运行的 Python 应用程序的 8 行代码。

您可以在 Web 浏览器中打开该应用程序。在您自己的工作站上，您可以使用 `localhost:5000`：

![](img/533819_1_En_12_Figk_HTML.jpg)

一个浏览器窗口，其中包含文本“This is a Flask web app”。一个箭头指向地址栏中的文本“localhost:5000”。

要添加另一个页面，请添加另一个路由。

![](img/533819_1_En_12_Figl_HTML.jpg)

一个 3 行代码，用于添加另一个路由以添加一个页面。

现在在 Web 浏览器中，您可以使用

```
localhost:5000/shop
```

现在我们有了基础应用程序，我们可以开发供应用程序调用的网页。这些网页被称为模板，我们将它们存储在模板目录中。这是我们创建并保存在模板目录中的一个简单 HTML 页面。

![](img/533819_1_En_12_Figm_HTML.jpg)

一个 10 行代码的 HTML 页面，包含关于 Elluminet Press 的详细信息，位于 `index.html` 窗口。

让我们从应用程序中调用我们的 HTML 页面。我们可以使用 `render_template()` 函数。

![](img/533819_1_En_12_Fign_HTML.jpg)

一个 7 行代码，用于 Flask 中的模板，位于 `app02.py` 窗口。

当我们在浏览器中查看该页面时，我们将看到 HTML 页面的渲染版本。

![](img/533819_1_En_12_Figo_HTML.jpg)

Elluminet Press 页面上的浏览器窗口中有一个文本输入框，其标题显示为“Welcome to Elluminate Press L t d”。

你可以将变量传递到 HTML 模板中。为此，请在 HTML 中使用 `{{variable-name}}` 嵌入变量。

然后将该变量作为参数添加到 `render_template()` 函数中：

```
render_template('index.html', variable-name = "...")
```

让我们来看一个示例。打开文件 `app3.py` 和 `index2.html`。

![](img/533819_1_En_12_Figp_HTML.png)

一个 `app 03 dot p y` 窗口代码指向 `index 2 dot h t m l` 窗口中的标题和价格代码。同时展示了 Elluminet Press 欢迎页面的窗口。

在这里，我们将标题和价格作为变量传递给了 HTML 模板。

你可以使用 HTML 和 CSS 代码向模板中添加图像。你也可以嵌入 Python 代码。

## 总结

在本章中，你了解到：

*   Django、Flask、Pyramid 和 CherryPy 是常见的 Python Web 开发框架。

*   大多数 Python Web 应用程序通过一个名为 WSGI（Web 服务器网关接口）的接口在 Web 服务器上执行。

## 索引 A

Animation `.blit()` 方法

direction

edges

frames

`len()` 函数

`.load()` 方法

`.move_ip()` 方法

program

`.rect ()` 方法

speed

values

Arithmetic operators

performing

precedence

## B

BIDMAS

Binary file

file modes

`open()` 方法

`pickle.dump()` 方法

`pickle.read()` 方法

`.write()` 方法

Bitwise operators

BODMAS

Boolean operators

`break` 语句

## C

Classes

Class inheritance

child class

definition

dot notation

lecturer object

Person class

`super()` class

Common gateway interface (CGI)

Comparison operators

Computer programming

install on Linux

install on MacOS

install on windows

languages

Python

variables/constants

`continue` 语句

## D

Data type

casting

dictionary

floating point number

integer

lists

sets

strings

tuples

## E

`elif` 语句

`else` 语句

Exceptions

catching

definition

raising

types

uses

## F

File access

`.seek()` 方法

text file

values

Flow control

`for` 循环

Functions

declaration

definition

recursive

## G

Global variables

Graphical user interface

designing

command button

`convert()` 函数

`.current()` 方法

`.get()` 方法

`.grid()` 方法

label

logo

Program, run

text field

window

`.geometry()` 方法

`.grid()` 方法

parameters

result

`Tk()` 函数

Tkinter widgets

SeeWidgets

window creation

`.mainloop()` 方法

position

size

`.title()` 方法

## H

High-level language

## I, J, K

`if` 语句

Input data

Integrated development environment (IDE)

Integrated development environment (IDLE)

Iteration

`for` 循环

`while` 循环

## L

Language classification

high-level

low-level

Lists

Local variables

Logical operators

Low-level language

## M, N

Method overriding

Modules

creation

definition

importing

dot notation

`forward()` 函数

`import` 关键字

namespace

output

`right()` 函数

turtle commands

## O

Object-oriented programming (OOP)

abstraction

encapsulation

inheritance

polymorphism

Objects

Output data

## P, Q

Polymorphic classes

Polymorphism

Pygame

event loop

`elif` 语句

`.get()` 方法

`if` 语句

parameters

program termination

game loop

image, adding

installation

window, opening

Python

Python language syntax

code fragment

comments

escape character

identifiers

indentation

input

output

reserved words

write a program

Python supports

## R

Recursive function

## S

Scope

global

local

`script.py`

contact form

`contactus.py`

HTML output

uploading

URL

Selection

elif 语句

if/else 语句

Sequence

Sets

Second-generation programming language

Shapes

Streaming services

Strings

T, U

Text file

characters

`.close( )` 方法

file modes

`open( )` 方法

`.read()` 方法

`.write ( )` 方法

Two-dimensional lists

V

Variables

global

local

W, X, Y, Z

Web frameworks

`app3.py/index2.html`

definition

Django

Flask

`render_ template()` 函数

templates

variable, adding

web app

`app.py`

`def index()`

Flask module

localhost

routing

run/test

Web server gateway interface (WSGI)

Web servers

Abyss Web Server X1

connections

installation

while 循环

Widgets

buttons

canvas

checkboxes

images

LabelFrame

labels

listbox

menus

message boxes

text field