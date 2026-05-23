# 28. 活动四：使用 asyncio 进行异步编程

## 使用 asyncio 进行异步编程

在本章中，我们将使用 `asyncio` 库来进行一些异步编程。这个库取得了巨大的成功，尽管它是新的，但已经迅速成为 Python 编程的必备工具——如此之快，以至于它取代了其他库，如 `asyncore`，并在标准库中占据了应有的位置。

## asyncio 库

`asyncio` 的主要目标是让开发者能够高效地编写并发和并行代码，特别是对于输入/输出密集型（I/O-bound）的应用程序，例如通过网络进行通信的应用程序。它在 Python 3.4 版本中添加到标准库中，经过几轮发布后，它成为了此类编程的主要工具，这得益于任务、协程、锁、队列和信号量的特性。它的操作基于标准化的事件循环，该循环与兼容的外部库集成，例如处理异步网络通信的 `aiohttp` 和处理异步访问 PostgreSQL 数据库的 `asyncpg`。在撰写本文时，`asyncio` 已达到 3.4 版本，由于用户社区的持续增长，在短时间内进行了许多更改。所有这些发展都导致了一个清晰直观的 API，它越来越多地取代了常用中的 `asyncore` 模块——如此之多，以至于后者已被宣布过时，并将从 Python 3.12 标准库中删除。

## asyncio 的基本概念

在开始活动并编写示例代码之前，我们应该看看 `asyncio` 的一些基本特性；了解使用的组件应该有助于实际开发。

协程是 `asyncio` 的核心，使用 `async def` 语法定义。它们是特殊的函数，可以被中断——主要是等待 I/O 时——以便其他协程可以异步执行。

```python
async def my_coroutine():
    print("协程开始 ")
    await asyncio.sleep(1)
    print("协程结束")
```

`事件循环` 协调并安排一组协程的执行，根据需要在这些协程之间切换。

```python
async def main():
    # ...定义和启动协程...

# 运行主协程，隐式创建一个新的事件循环
asyncio.run(main())
```

`任务` 代表在事件循环中执行协程。您可以为异步运行协程创建任务。

```python
task = asyncio.create_task(my_coroutine())
```

`未来` 是一个对象，它表示异步操作的结果，甚至在它实际返回之前。例如，以下将返回一个未来作为占位符，要获取实际的结果，您必须等待协程完成和未来实现，使用 `await`：

```python
async def async_operation():
    return result
result = await async_operation()
```

队列、锁和信号量允许您在异步上下文中协调对共享资源的访问，以避免在代码的某些关键部分中断。

```python
async def example_with_lock():
    async with asyncio.Lock():
        # 代码的关键部分
        result = await async_operation()
```

`asyncio` 库还提供了对执行异步 I/O 操作的强大支持，例如文件读写、网络操作等。还有扩展这些功能的库，例如专门处理网络通信的 `aiohttp`。

```python
async def async_network_operation():
    async with aiohttp.ClientSession() as session:
        async with session.get('https://example.com') as response:
            return await response.text()
```

总的来说，`asyncio` 是编写异步代码的强大工具，让您在 I/O 操作占主导地位的场景中充分利用系统资源。对于那些想深入了解这个主题的人来说，我强烈建议阅读官方文档（[`https://docs.python.org/3/library/asyncio.xhtml`](https://docs.python.org/3/library/asyncio.xhtml)）。

## PyCharm

PyCharm 有两个版本，一个是需要许可证才能访问的专业版，从安装之日起提供 30 天的试用期，还有一个有限的免费版。要安装免费版，您可以参考本书附录 C。一旦下载了可执行文件，您就可以将其安装到您的系统上。然后通过点击出现在您桌面上的图标或使用以下终端命令启动它：

```bash
$ pycharm
```

一个应用程序介绍窗口将出现在您的屏幕上，提示您创建一个新项目或打开一个现有项目。创建一个新项目并将其保存，例如，如图 28-1 所示的 `chapt28`。请记住取消选择创建 `main.py` 文件。如图所示，PyCharm 允许您在虚拟环境中打开项目。这使您可以使用与系统默认版本不同的 Python 版本，并允许您安装包而不会影响全局系统上安装的包。

![PyCharm 新项目设置窗口。它配置在指定位置的新项目，使用新的虚拟环境，基础解释器设置为 Python 311 python dot e x e。未选中继承全局 site-packages 和创建 main.py 脚本选项。](img/118156_4_En_28_Fig1_HTML.jpg)

图 28-1 PyCharm 创建新项目

一旦创建项目，PyCharm IDE 将打开，显示一系列工具，如图 28-2 所示。

![PyCharm 的截图，其中打开了 Python 项目。项目文件夹包含一个虚拟环境和文件。代码定义了三个异步任务和一个异步主函数，该函数使用 asyncio dot gather 并发运行这些任务。asyncio dot run 调用执行主函数。](img/118156_4_En_28_Fig2_HTML.jpg)

图 28-2 PyCharm IDE

PyCharm 比 Spyder 更复杂，尤其是在其专业（付费）版本中。如果您作为 Python 开发者在公司工作，您可能会使用这种类型的专业 IDE 或非常类似的东西。在这个活动中，您可以尝试一下，以拓宽您对 Python 开发工具的经验，并了解哪一个可能适合您。

## 使用 asyncio 入门

现在让我们开始实际的活动。列表 28-1 包含三个不同的任务，它们似乎并行执行，相互竞争以完成它们的执行。

```python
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
```

列表 28-1 三个任务并发执行（simple_async.py）

让我们逐步分析代码。在 `main` 函数的主体中，使用 `asyncio.gather` 异步地创建并启动了协程 `task1`、`task2` 和 `task3`。协程是单独定义的。为了模拟 I/O 源的变量延迟，我们使用了 `asyncio.sleep` 函数。三个协程按顺序启动，但可能以不同的顺序、不可预测的方式终止。`asyncio.gather` 函数在程序本身结束执行之前等待所有三个任务完成。

通过菜单选择文件➤新建，选择文件类型为 Python 文件。在下一个对话框中，输入文件名 `simple_async.py`，如图 28-3 所示。

![在 PyCharm 中创建新文件](img/118156_4_En_28_Fig3_HTML.jpg)

图 28-3 在 PyCharm 中创建新文件

在右侧的编辑器中会出现一个新文件。将列表 28-1 中的代码复制到其中，并按 `Ctrl+S` 或使用文件➤全部保存菜单项保存。现在我们只需运行脚本。在顶部有一个带有绿色三角形图标的按钮，旁边有一个表示要执行的脚本的下拉菜单。单击三角形按钮以执行程序，如图 28-4 所示。或者，您可以选择菜单项运行➤运行‘simple_async.py’。

![在 PyCharm 中运行 Python 脚本](img/118156_4_En_28_Fig4_HTML.jpg)

图 28-4 在 PyCharm 中运行 Python 脚本

这将打开 IDE 底部的新面板，显示脚本的输出，如图 28-5 所示。

![simple_async.py 执行的输出](img/118156_4_En_28_Fig5_HTML.jpg)

图 28-5 simple_async.py 执行的输出

如您所见，三个任务逐个启动。在此之后，它们似乎并行运行，但在 Python 中，这实际上是不可能的。相反，它们争夺执行时间，因此结果可能每次运行都不同。

> 注意
>
> CPython 解释器有一个名为全局解释器锁（GIL）的组件，它防止多个 Python 线程在单个进程中同时执行指令。这意味着 Python 线程通常无法充分利用多核处理器。

## 在异步编程中使用队列

让我们通过 `asyncio` 提供的同步机制之一：队列，扩展前面的示例。队列是在异步编程中常用的机制，允许不同的协程或任务以安全且同步的方式通信。列表 28-2 显示了扩展后的代码，其中添加了一个队列。

```python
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
```

列表 28-2 在异步 Python 脚本中使用队列（async.py）

从代码中可以看出，引入了一个名为 `data_queue` 的队列，允许协程 `task1`、`task2` 和 `task3` 将它们的结果发送到主协程。在其执行的最后阶段，每个任务都会将一条消息放入队列 `data_queue`。在所有协程执行完毕后，主函数使用 `while` 循环和 `get` 方法从队列中获取结果。在这种相当简单的情况下，我们本可以像以前一样让任务返回它们的值，但如果它们要产生多个值，将它们收集到共享数据结构中是有意义的。`asyncio.Queue` 类比仅说列表更安全，因为它确保当多个协程同时尝试追加它们的值时，不会出现任何碰撞或竞态条件。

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

```bash
$ pip install aiohttp
```

然而，由于我们正在使用虚拟环境，我们需要在这个环境中安装这个新包。我们可以通过使用 PyCharm 终端来完成此操作。单击底部左侧工具栏中的终端图标以打开一个，如图 28-6 所示。然后运行 `pip` 命令来安装 `aiohttp`。

![在 PyCharm 中打开的 Windows PowerShell 终端截图。终端位于虚拟环境中。它显示一条消息，提示安装最新版本的 PowerShell 以获取新功能和改进。终端选项卡突出显示。](img/118156_4_En_28_Fig6_HTML.jpg)

图 28-6 在项目虚拟环境中打开的终端

使用虚拟环境让我们可以无忧无虑地安装所有我们想要的库，例如这些 `asyncio` 扩展，以开发使用异步编程的代码。然后，在项目结束时，我们可以删除项目及其虚拟环境（甚至可以将其导出为文件并分发）并找到我们的系统像开始时一样干净。

让我们继续扩展项目，添加这个新功能。在 PyCharm 中，创建一个名为 `http_async.py` 的新文件，并将列表 28-3 中的代码复制到其中。

```python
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