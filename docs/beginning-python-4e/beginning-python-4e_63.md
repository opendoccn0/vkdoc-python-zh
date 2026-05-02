# 代码的关键部分
result = await async_operation()
```

`asyncio` 库还提供了对执行异步 I/O 操作的强大支持，例如文件读写、网络操作等。还有扩展这些功能的库，例如专门处理网络通信的 `aiohttp`。

```
async def async_network_operation():
async with aiohttp.ClientSession() as session:
async with session.get('https://example.com') as response:
return await response.text()
```

总的来说，`asyncio` 是编写异步代码的强大工具，让您在 I/O 操作占主导地位的场景中充分利用系统资源。对于那些想深入了解这个主题的人来说，我强烈建议阅读官方文档（[`https://docs.python.org/3/library/asyncio.xhtml`](https://docs.python.org/3/library/asyncio.xhtml)）。

## PyCharm

PyCharm 有两个版本，一个是需要许可证才能访问的专业版，从安装之日起提供 30 天的试用期，还有一个有限的免费版。要安装免费版，您可以参考本书附录 C。一旦下载了可执行文件，您就可以将其安装到您的系统上。然后通过点击出现在您桌面上的图标或使用以下终端命令启动它：

```
$ pycharm
```

一个应用程序介绍窗口将出现在您的屏幕上，提示您创建一个新项目或打开一个现有项目。创建一个新项目并将其保存，例如，如图 28-1 所示的 `chapt28`。请记住取消选择创建 `main.py` 文件。如图所示，PyCharm 允许您在虚拟环境中打开项目。这使您可以使用与系统默认版本不同的 Python 版本，并允许您安装包而不会影响全局系统上安装的包。

![](img/118156_4_En_28_Fig1_HTML.jpg)

PyCharm 新项目设置窗口。它配置在指定位置的新项目，使用新的虚拟环境，基础解释器设置为 Python 311 python dot e x e。未选中继承全局 site-packages 和创建 main.py 脚本选项。

图 28-1

使用 PyCharm 创建新项目

一旦创建项目，PyCharm IDE 将打开，显示一系列工具，如图 28-2 所示。

![](img/118156_4_En_28_Fig2_HTML.jpg)

PyCharm 的截图，其中打开了 Python 项目。项目文件夹包含一个虚拟环境和文件。代码定义了三个异步任务和一个异步主函数，该函数使用 asyncio dot gather 并发运行这些任务。asyncio dot run 调用执行主函数。

图 28-2

PyCharm IDE

PyCharm 比 Spyder 更复杂，尤其是在其专业（付费）版本中。如果您作为 Python 开发者在公司工作，您可能会使用这种类型的专业 IDE 或非常类似的东西。在这个活动中，您可以尝试一下，以拓宽您对 Python 开发工具的经验，并了解哪一个可能适合您。



## 使用 asyncio 入门

现在让我们开始实际的活动。列表 28-1 包含三个不同的任务，它们似乎并行执行，相互竞争以完成它们的执行。

```
import asyncio
async def task1():
print("Starting Task 1")
await asyncio.sleep(2)
print("Ending Task 1")
async def task2():
print("Starting Task 2")
await asyncio.sleep(1)
print("Ending Task 2")
async def task3():
print("Starting Task 3")
await asyncio.sleep(3)
print("Ending Task 3")
async def main():
await asyncio.gather(task1(), task2(), task3())
asyncio.run(main())
列表 28-1
三个任务并发执行（simple_async.py）
```

让我们逐步分析代码。在主函数的主体中，使用 `asyncio.gather` 异步地创建并启动了协程 `task1`、`task2` 和 `task3`。协程是单独定义的。为了模拟 I/O 源的变量延迟，我们使用了 `asyncio.sleep` 函数。三个协程按顺序启动，但可能以不同的顺序、不可预测的方式终止。`asyncio.gather` 函数在程序本身结束执行之前等待所有三个任务完成。

通过菜单选择文件➤新建，选择文件类型为 Python 文件。在下一个对话框中，输入文件名 `simple_async.py`，如图 28-3 所示。

![](img/118156_4_En_28_Fig3_HTML.jpg)

图 28-3

在 PyCharm 中创建新文件

在右侧的编辑器中会出现一个新文件。将列表 28-1 中的代码复制到其中，并按 Ctrl+S 或使用文件➤全部保存菜单项保存。现在我们只需运行脚本。在顶部有一个带有绿色三角形图标的按钮，旁边有一个表示要执行的脚本的下拉菜单。单击三角形按钮以执行程序，如图 28-4 所示。或者，您可以选择菜单项运行➤运行‘simple_async.py’。

![](img/118156_4_En_28_Fig4_HTML.jpg)

图 28-4

在 PyCharm 中运行 Python 脚本

这将打开 IDE 底部的新面板，显示脚本的输出，如图 28-5 所示。

![](img/118156_4_En_28_Fig5_HTML.jpg)

图 28-5

simple_async.py 执行的输出

如您所见，三个任务逐个启动。在此之后，它们似乎并行运行，但在 Python 中，这实际上是不可能的。相反，它们争夺执行时间，因此结果可能每次运行都不同。

注意

CPython 解释器有一个名为全局解释器锁（GIL）的组件，它防止多个 Python 线程在单个进程中同时执行指令。这意味着 Python 线程通常无法充分利用多核处理器。

## 在异步编程中使用队列

让我们通过 `asyncio` 提供的同步机制之一：队列，扩展前面的示例。队列是在异步编程中常用的机制，允许不同的协程或任务以安全且同步的方式通信。列表 28-2 显示了扩展后的代码，其中添加了一个队列。

```
import asyncio
async def task1(queue):
print("Starting Task 1")
await asyncio.sleep(2)
await queue.put("Task 1 completed")
print("Ending Task 1")
async def task2(queue):
print("Starting Task 2")
await asyncio.sleep(1)
await queue.put("Task 2 completed")
print("Ending Task 2")
async def task3(queue):
print("Starting Task 3")
await asyncio.sleep(3)
await queue.put("Task 3 completed")
print("Ending Task 3")
async def main():
data_queue = asyncio.Queue()
tasks = [task1(data_queue), task2(data_queue), task3(data_queue)]
await asyncio.gather(*tasks)
results = []
while not data_queue.empty():
result = await data_queue.get()
results.append(result)
print("Results:")
for result in results:
print(result)
asyncio.run(main())
列表 28-2
在异步 Python 脚本中使用队列（async.py）
```

从代码中可以看出，引入了一个名为 `data_queue` 的队列，允许协程 `task1`、`task2` 和 `task3` 将它们的结果发送到主协程。在其执行的最后阶段，每个任务都会将一条消息放入队列 `data_queue`。在所有协程执行完毕后，主函数使用 while 循环和 get 方法从队列中获取结果。在这种相当简单的情况下，我们本可以像以前一样让任务返回它们的值，但如果它们要产生多个值，将它们收集到共享数据结构中是有意义的。`asyncio.Queue` 类比仅说列表更安全，因为它确保当多个协程同时尝试追加它们的值时，不会出现任何碰撞或竞态条件。

请注意，这仅是 `Queue` 类型的有限用途，其中我们等待所有生产者完成，然后才消费任何值。更普遍的是，您可以有生产者和消费者协程并发运行，消费者自动等待有值可以消费等。

虽然我们可以将 `data_queue` 只是一个普通的列表，而不是 `asyncio.Queue` 对象，但使用队列可以提供对所谓的竞态条件等问题的保护。

运行此程序将给出以下输出，可能有一些顺序上的差异：

```
Starting Task 1
Starting Task 2
Starting Task 3
Ending Task 2
Ending Task 1
Ending Task 3
Results:
Task 2 completed
Task 1 completed
Task 3 completed
```



## 使用 aiohttp 扩展

到目前为止，一切都很简单，但也许有点抽象。真正运行代码的并发部分有什么用呢？让我们更具体一点。在程序执行过程中，它需要的所有资源并不会立即准备好和可用。这些资源可能正忙于执行其他操作，或者可能完全位于不同的系统上。在这些情况下，将会有一些延迟，程序将不得不等待以获取继续执行所需的数据。一个纯串行程序会阻塞，直到它得到所需的内容，而异步程序能够在开始等待外部服务（可以是数据库、网络服务、打印机等）的响应时切换到其他任务，让其他任务继续执行。用户通常不会因为 I/O 而体验到程序的阻塞或延迟，而是会得到流畅且连续的执行，没有中断。

为了说明这一点，让我们扩展我们之前的程序，以同时管理多个 HTTP 请求，例如通过网络加载 JSON 文件。对于这些类型的调用，有一个专门扩展 `asyncio` 的模块，称为 `aiohttp`。

我们像安装任何其他模块一样安装 `aiohttp`：

```
$ pip install aiohttp
```

然而，由于我们正在使用虚拟环境，我们需要在这个环境中安装这个新包。我们可以通过使用 PyCharm 终端来完成此操作。单击底部左侧工具栏中的终端图标以打开一个，如图 28-6 所示。然后运行 `pip` 命令来安装 `aiohttp`。

![](img/118156_4_En_28_Fig6_HTML.jpg)

在 PyCharm 中打开的 Windows PowerShell 终端截图。终端位于虚拟环境中。它显示一条消息，提示安装最新版本的 PowerShell 以获取新功能和改进。终端选项卡突出显示。

图 28-6

在项目虚拟环境中打开的终端

使用虚拟环境让我们可以无忧无虑地安装所有我们想要的库，例如这些 `asyncio` 扩展，以开发使用异步编程的代码。然后，在项目结束时，我们可以删除项目及其虚拟环境（甚至可以将其导出为文件并分发）并找到我们的系统像开始时一样干净。

让我们继续扩展项目，添加这个新功能。在 PyCharm 中，创建一个名为 `http_async.py` 的新文件，并将列表 28-3 中的代码复制到其中。

```
import asyncio
import aiohttp
async def fetch_data(url, queue):
async with aiohttp.ClientSession() as session:
async with session.get(url) as response:
data = await response.text()
await queue.put(f"Result of the HTTP Request: {data}")
async def main():
data_queue = asyncio.Queue()
tasks = [
fetch_data("https://jsonplaceholder.typicode.com/todos/1", data_queue),
fetch_data("https://jsonplaceholder.typicode.com/todos/2", data_queue),
fetch_data("https://jsonplaceholder.typicode.com/todos/3", data_queue)
]
await asyncio.gather(*tasks)
results = []
while not data_queue.empty():
result = await data_queue.get()
results.append(result)
print("Results:")
for result in results:
print(result)
asyncio.run(main())
```

从代码中可以看出，我们将三个原始任务替换为对网络上可用的 JSON 文件的三个不同 HTTP 请求。为了进行测试，我们将连接到 JSON Placeholder 网站 ([`https://jsonplaceholder.typicode.com/`](https://jsonplaceholder.typicode.com/))，它提供了许多我们可以使用的测试文件。为此，我添加了 `fetch_data` 协程，该协程使用 `aiohttp` 执行异步 HTTP 请求并将结果放入共享队列。

运行代码应该会给出以下结果，尽管顺序可能不同：

```
Results:
Result of the HTTP Request: {
"userId": 1,
"id": 1,
"title": "delectus aut autem",
"completed": false
}
Result of the HTTP Request: {
"userId": 1,
"id": 3,
"title": "fugiat veniam minus",
"completed": false
}
Result of the HTTP Request: {
"userId": 1,
"id": 2,
"title": "quis ut nam facilis et officia qui",
"completed": false
}
```

## 进一步探索

显然，这项活动只是触及了异步编程和 `asyncio` 库的表面，但更深入的讨论超出了本书的范围。您可以通过网络上的优秀文档或许多可用的书籍深入了解。

### 接下来是什么？

在下一章中，我们将重新探讨网络爬虫（或屏幕爬虫）的主题，我们在第 15 章节中提到了这个主题。我们将使用 Requests 和 BeautifulSoup，这两个互补的工具可以以 HTML 代码的形式加载网页，然后解析该代码以提取我们想要的数据——在这种情况下，是名人的引言！

# 29. 活动五：使用 Requests 和 BeautifulSoup 进行网络爬虫

在第 11 章节中，您对 BeautifulSoup 进行了介绍，在第 15 章节中，您看到了如何使用它进行一些简单的网络爬虫。然而，鉴于 Python 开发社区对这个主题的兴趣，我认为为这个主题专门进行一个活动是很好的，回顾一些已经讨论的主要思想，并介绍几个新的思想。

## 网络爬虫

网络爬虫涉及从网站中提取数据。这是一种强大且通用的技术，允许您从不同的在线来源收集信息。网络爬虫的过程包括向网站发送 HTTP 请求，下载其 HTML 内容，并解析此 HTML 以提取结构化数据。这种做法在各个行业中都很普遍，包括商业、研究、数据分析和应用开发。

网络爬虫最有趣的一个方面是它能够从没有提供公共 API 的网站上提取数据。虽然一些平台提供了用于结构化访问其数据的 API，但许多其他平台没有，这就是网络爬虫发挥作用的地方。然而，需要注意的是，网络爬虫必须谨慎和负责任地进行，尊重网站的条款和条件，并确保数据提取不违反任何法律或法规。

从技术角度来看，Python 编程语言通常被用于网络爬虫，这得益于 BeautifulSoup 和 Requests 等强大的库。BeautifulSoup 简化了 HTML 文档的解析，允许程序员轻松地遍历 DOM 树并提取特定数据。另一方面，Requests 是一个用于发送 HTTP 请求的库，这对于获取要分析的网络页面内容至关重要。

网络爬虫的常见应用之一是从分析中提取数据并创建数据集。例如，公司可以使用网络爬虫来监控竞争对手的价格、分析客户评论或收集市场数据。在研究中，网络爬虫用于从在线来源收集信息并分析趋势和模式。然而，随着人们对网络爬虫相关的伦理和法律问题的认识不断提高，许多公司和开发人员正在尝试采用更负责任的方法。这包括使用更道德的爬虫技术，例如限制请求频率，并不过载目标网站的服务器。



## 请求和 BeautifulSoup 库

Requests 和 BeautifulSoup 是两个在网页抓取和分析网页数据方面广泛使用的 Python 库。它们都提供了独特的功能，使得从在线资源获取和操作数据变得更加容易。

Requests 库主要是一个用于发送 HTTP 请求的接口。使用 Requests，你可以执行 GET、POST 请求以及其他 HTTP 操作，获取网页内容或将数据发送到服务器。它支持会话管理，允许你在请求之间保持状态，例如当你需要在后续请求之间保持 cookie 时。它还允许你轻松地在请求中传递参数，例如自定义网站查询的结果。

BeautifulSoup 是一个 HTML 和 XML 解析库。它允许你以简单且 Pythonic 的方式导航、搜索和编辑 HTML 或 XML 文档的内容。它解析 HTML 和 XML 文档，创建一个可以轻松导航的 DOM 树，并提供高级搜索功能，可以根据标签、类、标识符和其他属性查找项目。

通常，这两个库会一起使用。Requests 用于获取网页的 HTML 内容，然后由 BeautifulSoup 解析以提取特定信息。因此，在网页抓取过程中，通常同时使用这两个库，充分利用它们的互补功能。

## 开始使用 Requests 和 BeautifulSoup

让我们开始吧。首先，打开 PyCharm 并创建一个新的项目，例如命名为`chapt29`。然后，通过在 PyCharm 内部打开一个终端并输入以下命令，将 BeautifulSoup4 安装到项目的虚拟环境中：

```
$ pip install bs4
```

我们还需要 Requests 模块来使一切正常工作，所以一旦你安装了 BeautifulSoup，也要安装这个包。

```
$ pip install requests
```

我们的活动目的是从网站获取数据。为了教育目的，有一些网站提供了测试数据，可用于我们的网页抓取项目。一个例子是 Quotes to Scrape ([`http://quotes.toscrape.com/`](http://quotes.toscrape.com/))，它提供了一系列名人的引言。

注意

请记住，该网站是为教育和演示目的而设计的。在抓取真实网站时，请务必遵守网站的服务条款，不要违反任何法律或道德规则或指南。

现在一切准备就绪，让我们开始编写代码。将列表 29-1 中的代码在 PyCharm 中保存为`first_scrap.py`。

```
from bs4 import BeautifulSoup
import requests
url = 'http://quotes.toscrape.com'
response = requests.get(url)
html_content = response.text
soup = BeautifulSoup(html_content, 'html.parser')
quotes = soup.find_all('span', class_='text')
for quote in quotes:
print(quote.get_text())
Listing 29-1
从网页中提取引言（first_scrap.py）
```

让我们一起分析这段代码。它真的非常简单直观。首先，你定义一个要访问的 URL，然后通过`requests`获取网页内容，从中只提取 HTML 内容。（这是实际显示的内容。）

```
response = requests.get(url)
html_content = response.text
```

现在我们有了网页的 HTML 源代码，是时候使用 BeautifulSoup 了。让我们创建一个`BeautifulSoup`对象，传入 HTML 内容和我们要使用的解析器（在这种情况下是`html.parser`）。

```
soup = BeautifulSoup(html_content, 'html.parser')
```

我们使用 BeautifulSoup 的`find_all`方法查找所有带有`text`类的`span`标签。这些标签包含实际的引言文本。作为返回值，你得到一个引用列表。

```
quotes = soup.find_all('span', class_='text')
```

然后我们遍历提取的引言列表，使用`get_text`方法打印每个引言的文本。

```
for quote in quotes:
print(quote.get_text())
```

到此为止，你只需运行脚本。作为输出（在 PyCharm 的底部），你将得到一系列引言——如果你在浏览器中查看网页，将得到相同的引言（见图 29-1)。

![](img/118156_4_En_29_Fig1_HTML.jpg)

这是 Quotes to Scrape 页面的截图，其中包含来自阿尔伯特·爱因斯坦、J. K. 罗琳和玛丽莲·梦露等名人的五个文本框引言。J. K. 罗琳的引言是：“哈利，是我们的选择，而不是我们的能力，真正地展示了我们是谁。”

图 29-1

Quotes to Scrape 的主页



```
"我们所创造的世界是我们思维的过程。如果不改变我们的思维，就无法改变它。"
"哈利，真正显示我们真正是什么的是我们的选择，而不是我们的能力。"
"生活只有两种方式。一种是将一切都视为理所当然。另一种是将一切都视为奇迹。"
"一个对好小说没有乐趣的人，无论他是绅士还是女士，都是无法容忍的愚蠢。"
"不完美是美，疯狂是天才，绝对荒谬总比绝对无聊要好。"
"不要试图成为一个成功的人。而要成为一个有价值的人。"
"宁愿被人恨你所是，也不愿被人爱你所不是。"
"我没有失败。我只是找到了一万种行不通的方法。"
"女人就像茶包；除非它在热水中，否则你永远不会知道它有多强大。"
"没有阳光的一天就像，你知道的，夜晚。"
```

但是，如果你看一下图 29-1，你会发现不仅有引言，还有其他信息，如作者和标签。如果没有提到作者，那么这根本不是一句引言！让我们看看如何使用我们的代码提取这些信息。为此，我们留在浏览器中，查看页面的源代码。大多数浏览器都有一个选项，可以在菜单中查看加载页面的 HTML 源代码。通常，您也可以右键单击页面并选择“查看页面源代码”或类似选项。然后，您应该会看到一个类似于图 29-2 所示的视图。

![](img/118156_4_En_29_Fig2_HTML.jpg)

Chrome 中 Quotes to Scrape 主页的 HTML 源代码截图。在引言中给出了标题、主体和类元素。

图 29-2

Quotes To Scrape 主页的 HTML 源代码

注意

在 macOS 上的 Safari 中，默认情况下不可用查看页面源代码的选项。要启用它，请打开 Safari 首选项的高级选项卡，并选择“显示 Web 开发者功能。”

现在看看 HTML 代码中的标签，并专注于引言部分。正如你所看到的，每个引言都被一个由`<div class="quote"> </div>`标签定义的特定块所包围。你可以在图 29-3 中看到这样的第一个块。

![](img/118156_4_En_29_Fig3_HTML.jpg)

Quotes to Scrape 页面的 HTML 代码引言块的截图。在代码中给出了类和元类项，以及类标签。

图 29-3

HTML 代码中的第一个引言块

在块内部，引言的文本位于`<span class="text">`标签内，这是我们之前使用`find_all`函数提取引言文本的地方，其中参数由标签（`span`）和一个具有特定值的属性指定。

```
quotes = soup.find_all('span', class_='text')
```

特定的参数让解析器能够识别我们想要在整个 HTML 代码中识别的特定标签，其中可能有数百个标签，其中许多可能是`span`，但没有`text`类。使用相同的技术，我们可以修改之前的文本，添加作者到引言中。在图 29-3 中的源代码中，我们看到作者的名字被一个具有“author”类的`<small>`标签所包围。换句话说，如果我们想提取作者，我们应该在代码中添加以下调用：

```
authors = soup.find_all('small', class_='author')
```

现在我们知道了该怎么做，更新你的副本，使其与列表 29-2 相匹配。

```
from bs4 import BeautifulSoup
import requests
url = 'http://quotes.toscrape.com'
response = requests.get(url)
html_content = response.text
soup = BeautifulSoup(html_content, 'html.parser')
quotes = soup.find_all('span', class_='text')
authors = soup.find_all('small', class_='author')
for quote, author in zip(quotes, authors):
print(f'引言: {quote.get_text()}')
print(f'作者: {author.get_text()}\n')
列表 29-2
从网络中提取引言及其作者（first_scrap.py）
```

正如你所看到的，代码与之前非常相似。这次有两个不同的`find_all`函数调用，一个用于引言，一个用于作者。从解析 HTML 代码中获得的数据被放置在相应的列表中。引言列表和作者列表的顺序相同，因此我们通过扫描两个列表来关联引言和作者，使用`zip`。运行代码，我们得到以下输出：

```
引言: "我们所创造的世界是我们思维的过程。如果不改变我们的思维，就无法改变它。"
作者: 阿尔伯特·爱因斯坦
引言: "哈利，真正显示我们真正是什么的是我们的选择，而不是我们的能力。"
作者: J.K. 罗琳
引言: "生活只有两种方式。一种是将一切都视为理所当然。另一种是将一切都视为奇迹。"
作者: 阿尔伯特·爱因斯坦
引言: "一个对好小说没有乐趣的人，无论他是绅士还是女士，都是无法容忍的愚蠢。"
作者: 简·奥斯汀
引言: "不完美是美，疯狂是天才，绝对荒谬总比绝对无聊要好。"
作者: 玛丽莲·梦露
引言: "不要试图成为一个成功的人。而要成为一个有价值的人。"
作者: 阿尔伯特·爱因斯坦
引言: "宁愿被人恨你所是，也不愿被人爱你所不是。"
作者: 安德烈·纪德
引言: "我没有失败。我只是找到了一万种行不通的方法。"
作者: 托马斯·A·爱迪生
引言: "女人就像茶包；除非它在热水中，否则你永远不会知道它有多强大。"
作者: 埃莉诺·罗斯福
引言: "没有阳光的一天就像，你知道的，夜晚。"
作者: 史蒂夫·马丁
```

这个例子展示了你可以如何从网页中提取相当具体的信息。然而，重要的是要注意，网页的结构差异很大，因此你需要根据你正在分析的具体网站来调整你的代码。



## 异常处理和数据保存

在网页抓取时，我们会在相关网页的 HTML 结构深处寻找数据。为了识别感兴趣的数据，我们向解析器提供，例如，一个标签和一个属性，而这些可能根本不存在于网页中！由于我们编写了程序，标签结构可能已经改变，或者页面可能无法访问，因为服务器已关闭，或者它已不存在，或者你无法访问网络。所有这些情况都会在运行网页抓取程序时导致异常。这些程序通常自动运行，而且并不总是有人在场解决问题，因此适当地管理每个异常非常重要。

我们的程序另一个局限性是它只适用于单个页面。通常网页抓取是在一系列页面上进行的，而不仅仅是单个页面。

此外，在我们的示例中，我们迄今为止只提取了几行文本，但通常提取的信息可能相当广泛。我们可能不希望它通过变量或打印的文本逐渐积累在内存中。更好的管理方式是将它保存到适合的格式的文件中，例如 CSV。

因此，我们通过这些新功能扩展了示例，如列表 29-3 所示。在 PyCharm 中打开一个新文件，将代码复制到其中，并保存为`web_scraper.py`。

```
from bs4 import BeautifulSoup
import requests
import csv
def scrape_quotes(url):
try:
response = requests.get(url)
response.raise_for_status()
html_content = response.text
soup = BeautifulSoup(html_content, 'html.parser')
quotes = soup.find_all('span', class_='text')
authors = soup.find_all('small', class_='author')
with open('quotes.csv', 'a', newline='', encoding='utf-8') as csvfile:
csv_writer = csv.writer(csvfile)
for quote, author in zip(quotes, authors):
cleaned_quote = quote.get_text().replace('"', '"').replace('"', '"')
csv_writer.writerow([cleaned_quote, author.get_text()])
print(f'Saved Data with success from {url}')
except requests.exceptions.HTTPError as errh:
print(f"HTTP Error: {errh}")
except requests.exceptions.ConnectionError as errc:
print(f"Connection Error: {errc}")
except requests.exceptions.Timeout as errt:
print(f"Request Timeout: {errt}")
except requests.exceptions.RequestException as err:
print(f"Error during Request: {err}")
except Exception as e:
print(f"General Error: {e}")
for page_number in range(1, 6):
url = f'http://quotes.toscrape.com/page/{page_number}'
scrape_quotes(url)
Listing 29-3
一个用于提取和保存数据的网页抓取脚本（web_scraper.py）
```

如果你阅读这段代码，你会注意到与之前的示例相比有很多变化。首先，之前的代码被封装在一个名为`scrape_quote`的函数中，该函数接受要分析的页面的 URL 作为参数。这允许你在单次运行中解析不同的页面，将每个页面的 URL 作为参数传递。具体如何做可能会有所不同。你可以从之前准备好的列表中读取不同的 URL，从文件中读取它们，或者简单地自动化 URL 的生成，当（在罕见情况下）页面编号或遵循某种明显的模式时。

在函数内部，首先添加的是对`requests`模块中的`raise_for_status`的调用。这允许你为 HTTP 错误引发异常。

```
response.raise_for_status()
```

然后，这些错误将通过 try-except 结构处理，区分不同的可能情况。

```
except requests.exceptions.HTTPError as errh:
print(f"HTTP Error: {errh}")
except requests.exceptions.ConnectionError as errc:
print(f"Connection Error: {errc}")
except requests.exceptions.Timeout as errt:
print(f"Request Timeout: {errt}")
except requests.exceptions.RequestException as err:
print(f"Error during Request: {err}")
except Exception as e:
print(f"General Error: {e}")
```

最后，是代码将结果写入 CSV 文件的部分。在导入此类数据时，检查它是否包含可能引起问题的特殊字符非常重要。为了说明这一点，我们将使用`replace`函数将左和右（Unicode）花括号引号替换为直的 ASCII 引号。

```
with open('quotes.csv', 'a', newline='', encoding='utf-8') as csvfile:
csv_writer = csv.writer(csvfile)
for quote, author in zip(quotes, authors):
cleaned_quote = quote.get_text().replace('"', '"').replace('"', '"')
csv_writer.writerow([cleaned_quote, author.get_text()])
```

在扫描多个页面时，这通过函数外的`for`循环处理，遍历从 1 到 5 的数字以读取网站前五页上的所有引文。

```
for page_number in range(1, 6):
url = f'http://quotes.toscrape.com/page/{page_number}'
scrape_quotes(url)
```

如果你运行`web_parser.py`，你应该得到以下输出。

```
Saved Data with success from http://quotes.toscrape.com/page/1
Saved Data with success from http://quotes.toscrape.com/page/2
Saved Data with success from http://quotes.toscrape.com/page/3
Saved Data with success from http://quotes.toscrape.com/page/4
Saved Data with success from http://quotes.toscrape.com/page/5
```

你也应该看到在项目目录中有一个名为`quotes.csv`的新 CSV 文件。在这个文件中，所有引文都将列出，作者的名字在末尾用逗号分隔。

## 进一步探索

现在你应该对网页抓取的基本知识相当熟悉了。然而，关于这个主题还有很多东西可以学习。首先，有其他网页抓取工具，例如 Scrap ([`https://scrapy.org`](https://scrapy.org))。如果你需要访问由 JavaScript 动态生成的网页，有浏览器自动化工具，如 Selenium ([`https://www.selenium.dev`](https://www.selenium.dev))，它可以从 Python 中使用。如果你想完全沉浸在这个主题中，实际上有几本书专门介绍使用 Python 进行网页抓取（例如，Gábor László Hajba 的《Website Scraping with Python》，Ryan Mitchell 的《Web Scraping With Python》，或 Jay M. Patel 的《Getting Structured Data from the Internet》，仅举几例）。

### 接下来是什么？

嗯，就是这样。你已经完成了这本书的最后一个活动——最后一个章节。如果你回顾一下你所取得的成就（假设你已经完成了所有项目和活动），你应该会对自己感到非常满意。涵盖的主题范围让你对 Python 编程世界的可能性有了初步的了解。我希望你到目前为止的旅程很愉快，并祝愿你在 Python 程序员的道路上好运连连。



索引 A abc 模块 抽象基类 抽象 具体和特定说明 函数创建 函数定义 返回语句 抽象方法 访问器方法 糖果代码 获取高度 矩形类 设置高度 大小属性 访问器 动作方法 实际参数 添加函数 添加过滤器方法 加法（加号）运算符 高级排序 空手道 aiohttp 算法描述 配料 流程/食谱 安纳托利亚象形文字 Apache Parquet 追加方法 args 参数 算术序列 ASCII 编码 ASCII 标准 ASCII *与* UTF-8 断言 断言语句 赋值 async def 异步客户端 异步服务器 asyncio 模块 aiohttp 异步 HTTP 请求 异步 I/O 操作 概念 事件循环 特点 目标 PyCharm 队列，异步编程 运行 Python 脚本，PyCharm 任务 编写异步代码 asyncio.gather 函数 Asynciomodule asyncio.Queue 类 asyncio.sleep 函数 asyncio.start_server asyncpg AttributeError 属性 增量赋值 B 回溯 基本文件方法 字符 close 方法 enter__ 方法 exit__ 方法 flush 方法 管道字符 管道 python somescript.py read() readline() seek and tell somefile.txt 流程 string with 语句 篮子.__init__ 方法 包含一切客户端 db hello.py 模块 客户端 db 代码重用 绘图函数 全局作用域 hello 函数 hello2.py hello4.py 主程序 操作系统 包路径变量 pprint 函数 site-packages 语句 sys.path 测试 .py 扩展 重载函数 标准库 BeautifulSoup “两者兼得”论点 二进制分发包 二进制编码 二进制数 二分查找 Bird.__init__(self) bisect 模块 BitTorrent 块 生成器 块传输 布尔表达式 布尔运算符 布尔值 Boost.Python Break 语句 乳腺癌威斯康星（诊断）数据集 _ 广播方法 内置异常 __builtins__ 字典 内置类型 C 计算器类 加利福尼亚房价数据集 可调用函数 回调方法 capwords 函数 捕获所有异常 捕获异常 catchall 条件语句和循环 else 子句 错误处理 exception.py 程序 finally 子句 看，没有参数！更多的 except 子句 try/except 语句 try 子句 try 将两个异常组合在一个块中 中心方法 连锁赋值 检查密码散列类语句 类定义 类 属性、函数和方法 定义 继承 多个超类 对象覆盖 自定义类创建 隐私重访 指定超类 子类 经典 C 实现 分类分析 分类数据集 特征 目标 分类问题 类命名空间 CLASSPATH 变量 类作用域变量 清除方法 客户端接口 close 方法 关闭对象类 cls 参数 决定系数（R²） 集合模块 collections.abc 模块 命令行界面（CLI） 逗号分隔值（CSV）文件 注释 公共网关接口（CGI） cgi 模块 调试，cgitb 定义 文件权限 HTML 表单名称参数 磅符号行脚本执行 脚本安全风险 网络服务器 比较运算符 连锁相等运算符 身份运算符 成员运算符 复数 复合语句 函数定义的类定义 如果 try while with 连接字符串 连接方法 条件方法 条件执行 条件语句 冲突函数 控制台应用程序 构造函数调用 未绑定超类创建 描述 IDLE 重载方法 参数 超函数 容器 内容处理器类 continue 语句 转换标志 转换指定符 复制方法 复制粘贴编程 相关矩阵 计数方法 CounterList 类 覆盖率 create_widgets 方法 csc.exe 编译器 ctypes 游标 Cython D 数据分析 Kaggle 泰坦尼克号数据集 数据库 API（DB API） 提交方法 connect 函数 连接对象 构造函数/特殊值 游标方法 游标对象属性 异常 全局变量 回滚方法 类型/特殊值 版本 数据库驱动应用程序 数据库管理系统（DBMS） 数据库 ABBREV.txt 文件和数据集页面 编程指南 结果表 创建 填充 USDA DataFrame data_queue 数据集 数据结构 db.create_all 调试 Decorators def 语句 del 语句 __del__ 方法 __delattr__(self, name) __delitem__(self, key)方法 describePerson.py 程序 开发工具，Python 分析工具 IDLE IPython JupyterLab Jupyter Notebook Jupyter QtConsole 笔记本 PyCharm Python 脚本文件通过终端 Spyder 终端会话 文本编辑器 dict 函数 __dict__ 属性 __dict__ 方法 字典 特征 dict 函数 Foobar 不可变类型—is 操作 对象字符串格式化 使用 字典推导 字典方法 clear 方法 copy 方法 fromkeys 方法 get 方法 items 方法 keys 方法 popitem 方法 pop 方法 setdefault 方法 update 方法 values 方法 字典视图 分派方法 dist 目录 dist 子目录 分发包 div.py 程序 Docker 优势 命令 数据库 安装 PostgreSQL docstring doctest Doctest 和 unittest 模块 文档 文档对象模型（DOM） 双击 双端队列 Duck 类型 E “编辑、编译、运行”循环 elif 子句 else 子句 嵌入方法 空字典 封装 属性定义 OpenObject 类 “隐私重访” set_name 和 get_name 方法 编码和解码方法 编码 enumerate 函数 环境 目录 等于运算符 错误——只有失败 转义引号 伦理爬虫技术 eval 函数 事件处理 事件循环 except 子句 异常 自定义类定义 exceptions.py IDLE 应用程序交互模式 raise 语句 运行模块 traceback 异常类 异常 异常处理机制 异常对象 异常和函数 exceptions.py 程序 exec 函数 可执行二进制文件 表达式 表达式语句 extend 方法 Extend 和 extendleft 方法 eXtensible Markup Language (XML) 首次实现 创建 HTML 页面 创建简单内容处理器 生成主页（index.xhtml） 生成网页结果，xmlparser 程序 SAX 简单页面生成器脚本（pagemaker.py） 解析器（xmlparser.py） 准备工作 SAX 解析器 第二次实现 默认标题目录 分发器 混入类 事件处理器 标题和页脚 HTML 文件，项目目录 网站构造函数（website.py） 扩展方法 扩展哲学 极端编程（XP） F factorial(n)函数 阶乘递归函数 feed 方法 fetch 方法 斐波那契数列 字段名 fileinput.close() Fileinput.input Fileinput 模块函数 fileinput.nextfile() 文件对象 文件共享，XML-RPC BitTorrent 客户端-服务器交互 第一次实现 创建目录 节点 register_instance 方法 test.txt xmlrpclib 节点控制器接口（client.py） 对等网络准备要求 第二次实现 创建客户端接口 新节点实现（server.py） 抛出异常 test.txt 文件 urls1.txt urls2.txt 验证文件名 工具 过滤方法 过滤类 filterwarnings 函数 find 方法 find_all 方法 find_all 方法 首先入，先出（FIFO） Flask Flask，Web 应用程序 添加数据库 数据库登录功能 扩展版本，first.py 表单页面 主页 HTML 查看器 JupyterLab 微型框架 端口 5000 结果路由 视图函数 网页 flatten 函数 灵活性 Flit 二进制分发包 命令行工具定义 目录结构 动态字段 文件和目录 项目依赖检测 PyPI pyproject.toml 配置文件 源代码分发包 字体函数 foo 函数 食品数据库查询程序 for 循环 for 语句 分叉服务器 形式参数 格式方法 格式说明符 格式字符串 冻结 fromkeys 方法 Frozenset 构造函数 Frozenset 类型 水果.csv 文件 水果.txt 水果.xml 文件 f-strings 函数 函数式编程 函数定义 函数 Functools 模块 G 垃圾收集 Gefense 技术 generate_password_hash 生成器 生成器推导式 GeneratorExit 异常 生成器表达式 生成器函数 生成器迭代器 生成器组件 定义 GeneratorExit 异常 迭代器制作方法 递归返回语句 send 刺激 yield 语句 泛型方法 get 方法 __get__ 方法 __getattr__ 方法 __getattribute__ 方法 __getattribute__(self, name) __getattr__(self, name) __getitem__ 方法 __getitem__(self, key)方法 get_size 方法 get_surface 函数 get_text 方法 获取用户输入 global 语句 全局解释器锁（GIL） globals()[‘parameter’] 全局变量 图形用户界面（GUI） 按钮类 config 方法 元素 事件处理 最终程序 第一次实现 初始探索 布局 mainloop 函数 消息打包方法 准备工作 要求 第二次实现 文本编辑器 文本字段 Tk 对象 Tkinter 工具包 tkinter 小部件 窗口，Tkinter H Hacking 停机定理 halts 模块 处理异常 处理程序 handler.sub_emphasis 方法 Hash (#)选项 Hash 符号 (#) 标题文件 Heapify 函数 Heappop 函数 Heap 属性 Heappush 函数 Heapq Heapreplace 函数 hello 函数 hello 方法 ./hello.py help 函数 鲤鱼和说话者 十六进制数 高级语言 Julia HTML HTML 表单 http.server 模块 HTTP 服务器 http.server 模块 HyperdriveError 类 hyperdrive 超载异常 超文本标记语言 I if 语句 ignore_exception 虚数 import 语句 import … as …语句 导入某些内容 导入包 Inaccessible 包含子目录 index，列表方法 index 方法 索引 0 引用 IndexError 索引 索引表示法 工业级速度 继承 init 函数 __init__ 方法 __init__.py 文件 输入函数 插入方法 实例.method 实时标记 第一次实现 创建简单标记脚本 查找块，文本 目标 LaTeX 准备 第二次实现 过滤器 处理程序 解析器类 规则 规则和过滤器 规则超类 文本元素 工具 整数除法 集成开发和学习环境（IDLE） 集成开发环境（IDE） copy 模块 Python Interactive 解释器 命令行版本 错误消息 >>> thingy 命令 help()输出 接口 互联网服务提供商（ISP） 解释器提示 解释器窗口 反省 “无形”字典 IPython IPython 外壳 IronPython IronPython 安装 IronPython 会话 IronPythonTest.cs IronPythonTest.dll is 运算符 isinstance 类 is my string 方法 issubclass 项目访问 基本序列和映射协议 子类化列表、字典、str 项目赋值 Items 方法 iter 函数 __iter__ 方法 可迭代对象 迭代 迭代实用工具 编号迭代 并行迭代 逆序和排序迭代 迭代器协议 迭代器 J JavaBean 属性 Java 编译器 javac Java 开发工具包（JDK） JavaScript 对象表示法（JSON） join 方法 柔道 拳击 JupyterLab Jupyter Notebook 单元内容类型 创建目录 文件管理器 图表和表格 简介 标记文本 标记文本选择 内核可视化数据，DataFrame 网络环境 Jupyter QtConsole Jython Jython 目录 Jython 文档 Jython 安装 Jython 安装程序 Jython 会话 JythonTest.java K Kaggle CLI 数据集 功能 加载泰坦尼克号数据集 设置 Key 参数 KeyboardInterrupt KeyError 异常 Keys 方法 关键字参数 L Lambda 表达式 LaTeX 懒惰行迭代 __len__(self)方法 libpython311.a 库 libpython.a 库 行 线性回归模型 Linux 系统 列表构造函数 ListableNode 列表推导式 列表函数 列表方法 高级排序 添加方法 清除方法 复制方法 计数方法 定义 扩展方法 索引方法 插入方法 pop 方法 remove 方法 reverse 方法 排序方法 列表操作 删除元素 元素赋值 切片赋值 文字面值 本地作用域 本地变量 逻辑表达式 长字符串 循环 break continue 语句 else 子句 for 循环 迭代字典 迭代实用工具 while 循环 while True/break 惯用语 下划线和大写默认值 下划线方法 低级语言 M 机器学习 人工智能（AI） 乳腺癌威斯康星数据集 类别 分类问题 数据分析，分类目标 模型训练，分类过程 回归问题 scikit-learn 魔法方法 映射 MatchObject math 模块 Matplotlib 均方误差（MSE） 成员属性 成员值 成员资格 消息.eml 文件 方法解析顺序（MRO） 模块 复杂数字 copy.py 文件 dir 函数 dir(copy) 列表扩展 从模块导入函数 虚拟数字 import 库 math 模块.function PyStringMap 源代码 sqrt 函数 取模运算符（%） MongoDB 连接 数据定义 文档 图片 插入过程 mycollection pymongo 查询 MuffledCalculator.py 多行编辑 多个连接 异步 I/O 分叉线程 多重继承 multiplyByFactor 函数 my_math N 命名空间/作用域 命名存储程序 嵌套+‘’表达式 嵌套子句 嵌套 网络库 网络模块 socket 模块 urllib3 模块 网络编程 网络工具 __next__ 方法 nextX 参数 节点 None 非局部关键字 nonlocal 语句 “非返回的就地更改”方法 什么都没发生！ 编号迭代 数字和表达式 NumPy O 对象.method(arg1, arg2) 面向对象接口 面向对象模型 面向对象程序设计 面向对象编程定义 封装 继承 对象和内容 多态 实际对象建模 对象关系映射器（ORM） 对象 内置类型 Obsessive profiling 八进制数 旧式类 打开函数或表达式 覆盖 P 包配置文件（setup.py） 打包工具 palindrome.c palindrome.h palindrome.i palindrome.py palindrome_wrap.c Pandas 并行迭代 参数练习 参数更改默认值 修改对象值 Parquet 文件 parse 方法 解析器类 pass 语句 “传递”参数 PATH 环境变量 皮尔逊相关系数 对等文件共享程序 对等系统 纯文本标记 Playful Programming 配置 配置文件 提取常量 常数 灵活性 IDE 拳击 日志原型 Spyder Spyder IDE SQLAlchemy SQLite close 方法 commit 编译 cursor 目录 sqlite3 SQL 语句 栈 独立应用程序创建 标准库 args.reverse() 连接字符串方法 os 模块 os.linesep os.pathsep os.startfile os.system .py 文件 rstrip sys 模块 sys.argv[0] sys.exit sys.modules 映射 sys.platform urandom 函数 标准私有方法 “标准”真值 星号参数 开始和结束方法 _start 方法 语句 assert 赋值 增量赋值 break 复合 continue del 表达式 global 导入 nonlocal pass raise 返回 yield 静态方法和 classmethod 类 super 函数 超类 super 对象 监督学习 Surface 函数 暂停生成器 符号常数 SystemExit T talk 方法 说话者子类 .tar.gz 文件 模板.txt 测试用例类 Test 覆盖率 测试驱动开发过程 测试驱动编程 测试优先，然后编码 1-2-3（和 4）计划变更 需求规范 测试用例 测试处理程序 TestHandler 类 测试 doctest 分析源代码检查 测试优先，然后编码 unittest 测试用例类 Text 编辑器 “类命名空间” 八皇后 基本情况 寻找冲突 生成器和回溯 输出 prettyprint 问题 递归情况 状态表示 千位分隔符 “你应该注释” 线程服务器 throw 方法 时间模块 泰坦尼克号数据集 title 方法 Tkinter Tkinter 工具包 train_test_split 函数 翻译方法 翻译表 真值 try/except 语句 try/finally try 子句 try 子句 try 语句 元组 逗号 空元组 重要性 序列 单个值 切片元组 函数 Turtle 模块 Turtle 图形 Twisted 文档 下载事件处理器 事件 安装 reactor.connectTCP 函数 reactor.listenTCP 函数 reactor 模式 服务器/客户端 测试 twisted_clients.py TwistedServer 类 twisted_server.py Twisted Matrix Laboratories TypeError U Unicode Unicode 转换格式 32 位（UTF-32） 统一资源定位符（URL） 联合方法 美国农业部（USDA） 单元测试 UNIX-like 系统 UNIX 外壳 无监督学习 update 方法 update 函数 update_list 方法 Urllib3 UserWarning UTF-8 编码 UTF-32 编码 V 值方法 变量编码 Variables vars 函数 虚拟环境 结合打包和安装工具 myenv 目录 pip 命令 pipenv poetry Python 项目 shell 提示 venv 模块 版本 W warn 函数 warnings 模块 Warnings Weave Web 应用程序框架 基于 Web 的数据源，Pandas 生态系统 webbrowser 模块 Web 框架 Web 爬虫 BeautifulSoup 收集信息，在线来源 创建，数据集 数据提取，分析 数据保存 伦理爬虫技术 异常处理 提取数据，网站 Requests 库 工具 Web 服务描述语言（WSDL） Web 服务 Werkzeug while 循环 while 语句 while True/break 惯用语 while True/break 技术 wheel 格式 (.whl) without_stars 函数 with_stars 函数 世界 Wide Spam 写回参数 X XHTML Y yield 表达式 yield 语句 Z 除零错误 ZeroDivisionError 除零错误异常 zip 函数 脚注 1 2 3
