# 用于上传到 PyPI 的元数据

...

请注意，`setup.py` 已经要求了 Nose，因此它始终保证存在。该依赖本可以通过 `tests_require` 属性来指定。此属性指定了仅用于测试而安装的包。如果 Nose 是通过这些途径安装的，那么它通常不适用于开发工作。生产环境不需要 Nose，但将其捆绑在一起也无妨，并且它使得搭建开发环境变得更加容易。

$ python ./setup.py test

running test

running egg_info

writing requirements to src/RSReader.egg-info/requires.txt

writing src/RSReader.egg-info/PKG-INFO

writing top-level names to src/RSReader.egg-info/top_level.txt

writing dependency_links to src/RSReader.egg-info/dependency_links.txt writing entry points to src/RSReader.egg-info/entry_points.txt

writing manifest file 'src/RSReader.egg-info/SOURCES.txt'

running build_ext

test_many_urls_should_print_first_results (test.test_application. **➥**

AcceptanceTests) ... ok

test_no_urls_should_print_nothing (test.test_application. **➥**

AcceptanceTests) ... ok

test_should_get_one_URL_and_print_output (test.test_application. **➥**

AcceptanceTests) ... ok

![Image 76](img/index-192_1.jpg)

![Image 77](img/index-192_2.png)

9810ch06.qxd 5/22/08 4:20 PM Page 168

**168**

第 6 章 **■** 测试：马与车

Ran 3 tests in 0.014s

OK

下一步是通过 Eclipse 使完整的测试运行可用。Eclipse 可以在 IDE 内运行任意程序并报告结果。Eclipse 将这些程序称为*外部工具*。外部工具通过应用程序菜单或工具栏上的外部工具按钮和下拉菜单来创建和运行。外部工具选项是右下角带有工具箱的绿色小播放按钮。如图 6-10 所示。

**图 6-10.** *工具栏上的外部工具按钮*

您可以通过应用程序菜单，选择“运行 **➤** 外部工具 **➤** 外部工具对话框”菜单项来创建一个新的外部工具。从下拉按钮中，菜单项是“外部工具对话框”。这将弹出如图 6-11 所示的对话框。

**图 6-11.** *外部工具对话框*

窗口的右半部分包含入门的基本说明。那里的符号指的是左侧的工具栏。与构建器一样，有两个类别。一个调用 Java 的 Ant 并解释结果，另一个执行任意程序，例如 Python。

![Image 78](img/index-193_1.jpg)

9810ch06.qxd 5/22/08 4:20 PM Page 169

第 6 章 **■** 测试：马与车

**169**

单击工具栏上最左侧的图标，或双击“程序”菜单项，将创建一个新的程序配置，并用编辑面板替换说明。如图 6-12 所示。

**图 6-12.** *定义一个新的外部工具*

此窗口与构建器定义窗口非常相似。实际上，“主”窗格是相同的，只是名称默认为 `New_configuration`。在这种情况下，新配置的名称将是“运行完整的单元测试套件”。

*位置*：指向 Python 解释器。

*工作区目录*：指向顶级项目目录。与“单元测试”构建器一样，这是使用 Eclipse 变量 `${workspace_loc:/rsreader}` 指定的。

*参数*：Python 的参数是 `./setup.py test`。

“通用”选项卡允许指定多个选项。如图 6-13 所示，并选择了以下列表中描述的值。

![Image 79](img/index-194_1.jpg)

9810ch06.qxd 5/22/08 4:20 PM Page 170

**170**

第 6 章 **■** 测试：马与车

**图 6-13.** *外部工具的“通用”选项卡*

*另存为*：此部分确定工具定义是存储在本地 Eclipse 配置中还是项目配置中。除非您的站点有 Python 二进制的通用位置，否则我建议将其保留为“本地文件”。

*控制台编码*：设置控制台字符编码。如图 6-13 所示，应保持默认值不变。

*在收藏夹菜单中显示*：选中此部分中的“外部工具”复选框，会将此定义放入“外部工具”菜单中。这正是我们想要的，因此选中该复选框。

*标准输入和输出*：此部分选择输入和输出位置。默认分配一个控制台，这正是我们想要的。

选择好设置后，您可以单击“应用”按钮，这将创建外部工具条目。没有其他事情需要做了，因此您可以单击“关闭”按钮，这将关闭“外部工具”窗口并将焦点返回到工作台。新任务可以从应用程序菜单或外部工具下拉菜单中运行。在主菜单栏上，路径是“运行 **➤** 外部工具 **➤** “1 运行完整测试套件””，从下拉菜单中则只是“1 运行完整测试套件”。输出显示在控制台中，如图 6-14 所示。

![Image 80](img/index-195_1.png)

9810ch06.qxd 5/22/08 4:20 PM Page 171

第 6 章 **■** 测试：马与车

**171**

**图 6-14.** *“运行完整测试套件”的输出*

**使用单元测试的 Buildbot**

快速构建套件在每次更新前自动运行，开发人员可以在需要时运行完整的测试套件。Buildbot 需要在每次生成构建时运行完整套件。与刚刚展示的外部构建任务一样，Buildbot 调用 `python ./setup.py test`。

方便的是，`setup.py test` 返回一个有意义的退出码。在 UNIX 系统上，成功返回零值，失败返回非零值。成功定义为所有单元测试通过，失败定义为一个或多个单元测试失败。`ShellCommand` 构建步骤以相同的方式解释这些退出码。对 `master.cfg` 的更改只有一行。

def pythonBuilder(version):

python = python_(version)

site_bin = site_bin_(version)

site_pkgs = site_pkgs_(version)

...

f.addStep(ShellCommand,

command=[python, "./setup.py", "install",

"--install-scripts", site_bin],

description="Installing",

descriptionDone="Installed")

**f.addStep(ShellCommand,**

**command=[python, "./setup.py", "test"],**

**description="Running unit tests",**

**descriptionDone="Unit tests run")**

return f

保存更改，然后重新配置 Buildbot 主控：

$ buildbot reconfig /usr/local/buildbot/master/rsreader

sending SIGHUP to process 786

...

Reconfiguration appears to have completed successfully.

![Image 81](img/index-196_1.jpg)

9810ch06.qxd 5/22/08 4:20 PM Page 172

**172**

第 6 章 **■** 测试：马与车

提交最近的更改会触发一次构建，或者，如果更改已经提交，则可以从命令行触发构建。生成的成功构建如图 6-15 所示。

**图 6-15.** *当所有测试都成功时，测试步骤成功。*

构建成功，但必须证明它会失败。您可以通过添加一个总是失败的测试来轻松做到这一点。您提交更改，它会触发构建，然后构建失败。不成功的构建如图 6-16 所示。

![Image 82](img/index-197_1.jpg)

9810ch06.qxd 5/22/08 4:20 PM Page 173

第 6 章 **■** 测试：马与车

**173**

**图 6-16.** *当单元测试失败时，测试步骤失败。*

**总结**

单元测试验证被测试代码的行为。它们确保代码按程序员的预期工作。这使它们区别于确定代码是否按用户预期工作的客户测试或验收测试。单元测试由程序员编写，也为程序员服务。它们作为可编程验证的活文档。具体的单元测试好处包括更少的错误、更少的调试、活文档、对重构更有信心，以及在较小规模上更好的设计。

测试驱动开发（TDD）是一套自我强化的实践。测试在代码之前编写。测试和代码以非常短的周期编写——有时只有一行代码。只编写足够的代码使测试通过，没有相关测试的代码不会进入生产环境。单元测试自动执行，除非所有测试都成功，否则构建失败。代码库不断重构，并且对这些重构的走向没有限制。最后，当产品发布时，测试也随之发布。

9810ch06.qxd 5/22/08 4:20 PM Page 174

**174**

第 6 章 **■** 测试：马与车

设计应由客户驱动。应使用最简洁的沟通方法来指定设计，并应强调与现场客户的互动。

单元测试有一个共同的结构。它们基于断言，报告测试是成功还是失败。测试本身有四个部分：夹具设置、执行、结果验证和夹具拆卸。

两个用于编写、执行和报告单元测试的常见 Python 框架是 `unittest` 和 `Nose`。`unittest` 是一个标准的 Python 包，模仿了 Smalltalk 的 xUnit 测试框架。`Nose` 非常擅长单元测试的发现和执行。它非常可扩展，并且知道如何运行 `unittest` 测试。它是自动化单元测试执行的基础。在开发环境中，可以在每次更改后使用 Eclipse 外部构建器运行它，只执行快速运行的测试。只需一行代码即可将 Nose 连接到 Setuptools 的测试工具，这反过来又允许从 Buildbot 运行测试。

属性可用于标记测试方法，Nose 可以使用这些属性来驱动测试执行。一个非常有用的例子是跳过慢速测试。在本地开发环境中运行时经常这样做。可以通过使用 Python 装饰器来简化设置属性。

下一章在很大程度上是本章的延续。它将使用 TDD 技术充实 RSReader 应用程序，并重点介绍使用 TDD 和重构编写程序的过程。

9810ch07.qxd 6/3/08 2:08 PM Page 175

第 7 章

测试驱动开发与替身

**前**一章探讨了支持 TDD 的工具，但很少谈及 TDD 本身。本章将使用几个详细的示例来展示如何编写测试，并且在此过程中，您将看到如何执行重构。我们还将快速浏览一下 IDE 的重构支持。

一个贯穿始终的主题是通过替身实现代码隔离。*替身*，或称*测试替身*，是可用的最强大的单元测试技术之一。存在过度使用它们的强烈诱惑，但这可能导致过度指定的测试。

手动创建替身很痛苦，但有多个包可以最大限度地减少这种痛苦。大多数根据期望的指定方式分为两类。一类使用领域特定语言，另一类使用记录-回放模型。我将考察每个阵营的代表：pMock 和 PyMock。

我们将在本章的后半部分详细考察这些包，其中将介绍两个重要的示例。相同的代码将在第一个示例中使用 pMock 实现，在第二个示例中使用 PyMock 实现。在此过程中，我将讨论一些测试并演示一些重构。1 每个包都赋予生成的代码独特的风格，我们将探讨这些效果。

**超越验收测试**

目前，阅读器应用程序的所有逻辑都驻留在 `main()` 方法中。不过，这没关系，因为它毕竟只是个幌子。迭代设计方法侧重于获取任何功能性或半功能性代码，并对其进行更多充实。这个过程一直持续到某个时刻，代码不再是一个幌子，并且能够独立运行。

`main()` 方法是 Setuptools 和我们的应用程序类之间的一个钩子。目前，还没有应用程序类，因此现有的一点逻辑都包含在此方法中。接下来的步骤是创建应用程序类并将逻辑从 `main()` 中移出。

新的测试放在哪里？如果它们是应用程序测试，那么它们应该放在 `test_application.py` 中。然而，这个文件已经包含了许多验收测试。

1\. 在这里，我是在严格的数学意义上使用“一些”这个词。也就是说，它比整数集小。因为只能有*零*、*一*或*许多*个项目，所以*许多*大于整数。因此，*一些*小于*许多*（尽管这对任何人都没什么好处）。

**175**

9810ch07.qxd 6/3/08 2:08 PM Page 176

**176**

第 7 章 **■** 测试驱动开发与替身

两者应该分开，因此应将现有文件复制到 `acceptance_tests.py`。在 Eclipse 中，这是通过在资源管理器视图中选择 `test_application.py`，然后从上下文菜单中选择“团队 **➤** 复制到”来完成的。从命令行，使用 `svn copy` 进行复制。

应用程序测试作为原生的 Nose 测试实现。Nose 测试是模块（即 `.py` 文件）中的函数。测试模块从 `nose.tools` 包导入断言：

from nose.tools import *

'''Test the application class RSReader'''

新的应用程序类名为 `rsreader.application.RSReader`。您将功能从 `rsreader.application.main` 移动到 `rsreader.application.RSReader.main`。此时，您不需要创建任何测试，因为代码是重构的直接产物。文件 `test_application.py` 仅成为您未编写测试的占位符。

这个 `RSReader` 类有一个单一的方法 `main()`。应用程序的 `main()` 函数创建一个 `RSReader` 实例，然后将其委托给实例的 `main(argv)` 方法： def main():

**RSReader().main(sys.argv)**

**class RSReader(object):**

xkcd_items = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""

**def main(self, argv):**

**if argv[1:]:**

**print self.xkcd_items**

程序为每个 RSS 项输出一行。该行包含项目的日期、订阅源的标题和项目的标题。这是一个大小适中的功能块。它是一个操作，并且具有明确定义的输入和输出。测试断言看起来像这样： assert_equals(expected_line, computed_line)

您应该硬编码期望值。这已经在验收测试中完成了，因此您可以直接从那里逐字复制。

**expected_line = \**

**"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python"""**

assert_equals(expected_line, computed_line)

方法 `listing_from_item(item, feed)` 计算 `expected_line`。它使用日期、订阅源名称和漫画标题。您可以直接传入这些值，但这会暴露方法的内部工作原理给调用者。

9810ch07.qxd 6/3/08 2:08 PM Page 177

第 7 章 **■** 测试驱动开发与替身

**177**

expected_line = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python"""

**computed_line = RSReader().listing_from_item(item, feed)**

assert_equals(expected_line, computed_line)

那么项目和订阅源看起来像什么？这些值将来自 FeedParser。如第 6 章所述，它们都是字典。

expected_line = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python"""

**item = {'date': "Wed, 05 Dec 2007 05:00:00 -0000",**

**'title': "Python"}**

**feed = {'feed': {'title': "xkcd.com"}}**

computed_line = RSReader().listing_from_item(feed, title)

assert_equals(expected_line, computed_line)

这展示了测试的结构，但忽略了周围的模块。以下是其在更大上下文中的列表：

**from nose.tools import ***

**from rsreader.application import RSReader**

**'''Test the application class RSReader'''**

**def test_listing_from_item():**

expected_line = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python"""

item = {'date': "Wed, 05 Dec 2007 05:00:00 -0000",

'title': "Python"}

feed = {'feed': {'title': "xkcd.com"}}

computed_line = RSReader().listing_from_item(feed, title)

assert_equals(expected_line, computed_line)

方法 `list_from_item()` 尚未定义。当您运行测试时，它会失败并显示一个错误，指出这一点。错误消息中有趣的部分如下： test.test_application.test_list_from_item ... ERROR

======================================================================

ERROR: test.test_application.test_list_from_item

Traceback (most recent call last):

File "/Users/jeff/Library/Python/2.5/site-packages/**➥**

nose-0.10.0-py2.5.egg/nose/case.py", line 202, in runTest

self.test(*self.arg)

File "/Users/jeff/Documents/ws/rsreader/src/test/test_application.py", **➥**

line 13, in test_listing_from_item

9810ch07.qxd 6/3/08 2:08 PM Page 178

**178**

第 7 章 **■** 测试驱动开发与替身

computed_line = RSReader().listing_from_item(item, feed)

**AttributeError: 'RSReader' object has no attribute 'listing_from_item'**

Ran 4 tests in 0.003s

FAILED (errors=1)

这种技术称为*依赖编译器*。编译器通常知道哪里出了问题，运行测试让它有机会检查应用程序。遵循编译器的建议，您在 `application.py` 中定义了缺失的方法： def listing_from_item(self, feed, item):

return None

这次测试运行完成，但失败了：

FAIL: test.test_application.test_listing_from_item

Traceback (most recent call last):

File "/Users/jeff/Library/Python/2.5/site-packages/**➥**

nose-0.10.0-py2.5.egg/nose/case.py", line 202, in runTest

self.test(*self.arg)

File "/Users/jeff/Documents/ws/rsreader/src/test/test_application.py", **➥**

line 16, in test_listing_from_item

assert_equals(expected_line, computed_line)

**AssertionError: 'Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python' != None**

现在您确信测试正在检查正确的事情，您可以编写方法体： def list_from_item(self, feed, item):

**subst = (item['date'], feed['feed']['title'], item['title'])**

**return "%s: %s: %s" % subst**

当您再次运行测试时，它成功了：

test_many_urls_should_print_first_results**➥**

(test.acceptance_tests.AcceptanceTests) ... ok

test_no_urls_should_print_nothing**➥**

(test.acceptance_tests.AcceptanceTests) ... ok

test_should_get_one_URL_and_print_output**➥**

(test.acceptance_tests.AcceptanceTests) ... ok

test.test_application.testing_list_from_item ... ok

9810ch07.qxd 6/3/08 2:08 PM Page 179

第 7 章 **■** 测试驱动开发与替身

**179**

Ran 4 tests in 0.002s

OK

对这个过程的描述需要两页纸和几分钟来阅读。这看起来工作量很大，但实际上执行它只需要几秒钟。最后，我们得到了一个经过良好测试的函数，它与系统的其余部分隔离运行。

接下来需要做什么？需要组合来自订阅源中所有项目的输出。您需要知道这个输出会是什么样子。您已经在 `acceptance_tests.py` 中定义了它：

printed_items = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""

只要可能，就应该使用相同的测试数据。当需求发生变化时，测试数据很可能会发生变化。每个具有唯一测试数据的位置都需要独立修改，而每次更改都是引入新错误的机会。

这次，您将像上一个示例一样构建测试。这是我最后一次如此详细地讲解这个过程。此测试中的断言与上一个测试中的断言几乎相同：

printed_items = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""

**assert_equals(printed_items, computed_items)**

该函数根据订阅源和订阅源的项目计算 `printed_items`。项目列表可以直接从订阅源对象访问，因此它是唯一需要传入的东西。我立刻想到的名称是 `feed_listing()`。测试行如下： printed_items = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""

**computed_items = RSReader().feed_listing(feed)**

assert_equals(printed_items, computed_items)

该订阅源有两个项目。这些项目通过键 `'entries'` 索引：

printed_items = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""

**items = [{'date': "Wed, 05 Dec 2007 05:00:00 -0000",**

**'title': "Python"},**

**{'date': "Mon, 03 Dec 2007 05:00:00 -0000",**

**'title': "Far Away"}]**

**feed = {'feed': {'title': "xkcd.com"}, 'entries': items}**

computed_items = RSReader().feed_listing(feed)

assert_equals(printed_items, computed_items)

9810ch07.qxd 6/3/08 2:08 PM Page 180

**180**

第 7 章 **■** 测试驱动开发与替身

这是整个测试函数：

**def test_feed_listing(self):**

printed_items = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""

items = [{'date': "Wed, 05 Dec 2007 05:00:00 -0000",

'title': "Python"},

{'date': "Mon, 03 Dec 2007 05:00:00 -0000",

'title': "Far Away"}]

feed = {'feed': {'title': "xkcd.com"}, 'entries': items}

computed_items = RSReader().feed_listing(feed)

assert_equals(printed_items, computed_items)

当您运行测试时，它会抱怨方法 `feed_listing()` 未定义。不过，没关系——这就是编译器的用途。但是，如果您使用 Eclipse 和 Pydev，则不必依赖编译器来获得此反馈。编辑器窗口将在左边距显示一个红色的停止标志。定义缺失的方法然后保存更改将消除此问题。

您为 `feed_listing()` 提供的第一个定义应该导致断言失败。这证明了测试能够捕获错误结果。

def feed_listing(self, feed):

return None

再次运行测试会导致失败而不是错误，因此您现在知道测试是有效的。现在您可以创建一个成功的定义。最简单的可能实现是返回一个字符串常量。该常量已经定义：`xkcd_items`。

def feed_listing(self, feed):

return self.xkcd_items

现在再次运行测试，它应该成功。既然它工作了，您可以用一个更通用的实现来填充方法体：

def feed_listing(self, feed):

item_listings = [self.listing_for_item(feed, x) for x

in feed['entries']]

return "\n".join(item_listings)

当我在我的系统上运行这个测试时，它成功了。然而，有一个错误。在我提交此更改几分钟后，我收到了来自我的 Windows Buildbot（我在您不注意时设置的）的失败通知。错误表明 Windows 系统上的行分隔符是错误的。在那里，值是 `\r\n`，而不是 UNIX 系统上使用的 `\n`。解决方案是使用 `os.linesep` 而不是硬编码的值：

**import os**

...

def feed_listing(self, feed):

item_listings = [self.listing_for_item(feed, x) for x

9810ch07.qxd 6/3/08 2:08 PM Page 181

第 7 章 **■** 测试驱动开发与替身

**181**

in feed['entries']]

return **os.linesep**.join(item_listings)

此时，您会注意到几件事——测试数据中存在相当多的重复：

• `xkcd_items` 同时存在于 `acceptance_tests.py` 和 `application_tests.py` 中。

• 订阅源项目在两个应用程序测试中部分重复。

• 订阅源定义在两个应用程序测试中部分重复。

• 输出数据在两个测试中部分重复。

照目前的情况，预期结果的任何更改都需要在每个测试函数中进行更改。实际上，预期输出的更改不仅需要在多个函数中进行更改，还需要在多个文件中进行更改。数据结构输入的任何更改也需要在每个测试函数中进行更改。

第一步，您将从 `test_feed_listing` 中提取测试数据： **printed_items = \**

**"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python** **Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""**

def test_feed_listing(self):

items = [{'date': "Wed, 05 Dec 2007 05:00:00 -0000",

'title': "Python"},

{'date': "Mon, 03 Dec 2007 05:00:00 -0000",

'title': "Far Away"}]

feed = {'feed': {'title': "xkcd.com"}, 'entries': items}

computed_items = RSReader().feed_listing(feed)

assert_equals(printed_items, computed_items)

您保存更改并运行测试，它应该成功。定义 `printed_items` 的行在 `acceptance_tests.py` 和 `application_tests.py` 中是相同的，因此该定义可以并且应该移动到一个公共位置。该模块将是 `test.shared_data`：

$ ls tests -Fa

__init__.py acceptance_tests.pyc application_tests.pyc

__init__.pyc acceptance_tests.py application_tests.py

shared_data.py

$ cat shared_data.py

"""Data common to both acceptance tests and application tests"""

__all__ = ['printed_items']

9810ch07.qxd 6/3/08 2:08 PM Page 182

**182**

第 7 章 **■** 测试驱动开发与替身

printed_items = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""

$ cat acceptance_tests.py

...

from tests.shared_data import *

...

$ cat application_tests.py

...

from tests.shared_data import *

...

`__all__` 定义显式定义了模块的导出。这可以防止在使用通配符导入时，无关的定义污染客户端的命名空间。声明此属性被认为是一种礼貌的 Python 编程实践。

这里执行的重构称为*三角测量*。这是一种创建共享代码的方法。一开始并不创建公共实现。相反，在两个地方都添加了执行类似功能的代码。两个实现都被重写为相同的，然后这个精确重复的代码从两个位置提取出来并放入一个新的定义中。

这通过提供具体的演示来规避公共代码可能是什么的歧义。如果公共代码无法提取，那么一开始就试图识别它将是浪费时间。

测试 `test_listing_for_item` 使用了 `printed_items` 的一个子集。此函数测试输出的单独行，因此它用于将 `printed_items` 列表分解为字符串列表： expected_items = [

"Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python",

"Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away""",

]

printed_items = os.linesep.join(item_listings)

您保存对 `shared_data.py` 的更改，运行测试，测试成功。这验证了 `test_feed_listing()` 中使用的数据没有改变。现在数据处于更有用的形式，您可以更改 `test_listing_for_item()` 中的引用。您移除定义，断言现在使用 `expected_items`。

def test_listing_from_item():

item = {'date': "Wed, 05 Dec 2007 05:00:00 -0000",

'title': "Python"}

feed = {'title': "xkcd.com"}

computed_line = RSReader().listing_from_item(feed, item)

assert_equals(**expected_items[0]**, computed_line)

9810ch07.qxd 6/3/08 2:08 PM Page 183

第 7 章 **■** 测试驱动开发与替身

**183**

您运行测试，它成功了。期望值已被重构，因此现在是时候继续处理测试夹具了。`test_listing_from_item()` 所需的值已经在 `test_feed_listing()` 中定义，因此您将从该函数中提取它们并从另一个函数中移除它们：

from tests.shared_data import *

**items = [{'date': "Wed, 05 Dec 2007 05:00:00 -0000",**

**'title': "Python"},**

**{'date': "Mon, 03 Dec 2007 05:00:00 -0000",**

**'title': "Far Away"}]**

**feed = {'feed': {'title': "xkcd.com"}, 'entries': items}**

def test_feed_listing(self):

computed_items = RSReader().feed_listing(feed)

assert_equals(printed_items, computed_items)

def test_listing_from_item():

computed_line = RSReader().listing_from_item(feed, **items[0]**)

assert_equals(expected_items[0], computed_line)

**重命名**

纵观这些测试，似乎至少还有一个问题。名称 `printed_items` 并不完全准确。它是读取 xkcd 的预期输出，因此 `xkcd_output` 是一个更准确的名称。这将需要在多个位置进行更改，但这个过程将变得不那么繁重。重要的是名称要一致。

不准确或笨拙的名称是令人厌恶的。它们使得代码难以沟通和推理。每个新术语都是一个需要学习的新定义。每当读者遇到一个新定义时，她都必须弄清楚它真正意味着什么。这会打断思路，因此术语越不一致，审查代码就越困难。可读性至关重要，因此纠正误导性的名称很重要。

传统上，这很困难。有缺陷的名称散布在代码库中。如果代码是松散耦合的，这会有所帮助，因为这限制了更改的范围；单元测试也有助于确保更改是有效的，但两者都不能减少查找和替换的苦差事。这是 IDE 的另一个闪光点。

Pydev 理解代码的结构。它可以区分函数 `foo` 和属性 `foo`。它也可以区分类 `X` 中的方法 `foo` 和类 `Y` 中的方法 `foo`。这意味着它可以智能地重命名。

此功能可从重构菜单中获得，该菜单可从主菜单栏或上下文菜单中访问。要重命名一个程序元素，您可以在编辑器中选择其文本。在这种情况下，您正在重命名变量 `printed_items`。从主菜单栏中，选择“重构 **➤** 重命名”。（从上下文菜单中也是如此。）也有可用的键盘快捷键，了解它们很有用。

选择“重命名”菜单项会弹出如图 7-1 所示的窗口。输入新名称 **xkcd_output**。

![Image 83](img/index-208_1.png)

![Image 84](img/index-208_2.jpg)

9810ch07.qxd 6/3/08 2:08 PM Page 184

**184**

第 7 章 **■** 测试驱动开发与替身

**图 7-1.** *重命名重构窗口*

此时，您可以通过单击“预览”按钮来预览更改。这将弹出如图 7-2 所示的重构预览窗口。

**图 7-2.** *重构预览窗口*

每个候选重构都可以通过其左侧的复选框进行查看和独立选择或取消选择。Pydev 不仅检查代码本身，还检查字符串字面量和注释，因此即使是简单的重命名，预览也通常是必要的步骤。

我发现看到重构触及程序的多少个地方很有启发性。它提醒我重构后的代码是如何分布在程序中的，并传达了对代码耦合紧密程度的印象。

满意后，单击“确定”，重构将继续。几秒钟后，选定的更改将完成。

9810ch07.qxd 6/3/08 2:08 PM Page 185

第 7 章 **■** 测试驱动开发与替身

**185**

**覆盖现有方法：Monkeypatching**

将订阅源对象转换为文本的代码已经编写完成。下一步是将 URL 转换为订阅源对象。这是 FeedParser 提供的魔法。测试工具无法控制网络连接，并且没有一些相当复杂的网络黑客手段，就无法控制整个网络。更重要的是，测试不应依赖于外部资源，除非它们作为构建的一部分包含在内。

所有这些担忧都可以通过即时修改 FeedParser 来克服。它的 `parse` 例程被临时替换为一个行为符合预期的函数。首先定义测试： def test_feed_from_url():

[url = "http://www.xkcd.com/rss.xml"](http://www.xkcd.com/rss.xml)

assert_equals(feed, RSReader().feed_from_url(url))

测试方法运行，并失败，错误指出 `feed_from_url()` 尚未定义。该方法定义如下：

def feed_from_url(self, url):

return None

运行测试，并失败，消息指出 `feed` 与 `feed_from_url()` 返回的结果不匹配。现在是有趣的部分。在测试中定义了一个假的 `parse` 方法，并将其挂接到 FeedParser 中。在此之前，保存真正的 `parse` 方法，测试完成后，恢复保存的副本。

import feedparser

...

def test_feed_from_url():

url = ["http://www.xkcd.com/rss.xml"](http://www.xkcd.com/rss.xml)

def parse_stub(url): # define stub

return feed

real_parse = feedparser.parse # save real value

feedparser.parse = parse_stub # attach stub

try:

assert_equals(feed, RSReader().feed_from_url(url))

finally:

feedparser.parse = real_parse # restore real value

运行测试，它像以前一样失败。现在充实方法： import feedparser

...

def feed_from_url(self, url):

return feedparser.parse(url)

测试运行，并成功。

![Image 85](img/index-210_1.png)

![Image 86](img/index-210_2.png)

![Image 87](img/index-210_3.png)

![Image 88](img/index-210_4.jpg)

![Image 89](img/index-210_5.jpg)

![Image 90](img/index-210_6.jpg)

![Image 91](img/index-210_7.jpg)

![Image 92](img/index-210_8.jpg)

![Image 93](img/index-210_9.png)

![Image 94](img/index-210_10.png)

![Image 95](img/index-210_11.png)

![Image 96](img/index-210_12.jpg)

![Image 97](img/index-210_13.jpg)

![Image 98](img/index-210_14.jpg)

![Image 99](img/index-210_15.jpg)

9810ch07.qxd 6/3/08 2:08 PM Page 186

**186**

第 7 章 **■** 测试驱动开发与替身

**Monkeypatching 与导入**

为了使 monkeypatching 生效，测试用例中覆盖的对象和被测试对象调用的对象必须引用同一个对象。这通常意味着以下两种情况之一。

如果被测试对象导入包含要覆盖的对象的模块，那么测试也必须这样做。如图 7-3 所示。如果被测试对象从模块中导入要覆盖的对象，那么测试必须导入被测试对象的模块，并且必须覆盖被测试对象模块中的引用。这反映在图 7-4 中。

**图 7-3.** *当被测试对象导入包含该对象的整个模块时替换对象*

![Image 100](img/index-211_1.png)

![Image 101](img/index-211_2.png)

![Image 102](img/index-211_3.png)

![Image 103](img/index-211_4.jpg)

![Image 104](img/index-211_5.jpg)

![Image 105](img/index-211_6.jpg)

![Image 106](img/index-211_7.jpg)

![Image 107](img/index-211_8.png)

![Image 108](img/index-211_9.png)

![Image 109](img/index-211_10.png)

![Image 110](img/index-211_11.jpg)

![Image 111](img/index-211_12.jpg)

![Image 112](img/index-211_13.jpg)

![Image 113](img/index-211_14.jpg)

![Image 114](img/index-211_15.jpg)

9810ch07.qxd 6/3/08 2:08 PM Page 187

第 7 章 **■** 测试驱动开发与替身

**187**

**图 7-4.** *当被测试对象直接导入对象时替换对象* 将测试对象模块直接导入测试的命名空间是很诱人的。然而，这并不起作用。更改测试的引用并不会更改被测试对象的引用。这会导致如图 7-5 所示的情况，其中测试指向模拟对象，但其余代码仍然指向真实对象。这就是为什么有必要更改被测试对象模块中的引用，如图 7-4 所示。

![Image 115](img/index-212_1.png)

![Image 116](img/index-212_2.png)

![Image 117](img/index-212_3.png)

![Image 118](img/index-212_4.jpg)

![Image 119](img/index-212_5.jpg)

![Image 120](img/index-212_6.jpg)

![Image 121](img/index-212_7.jpg)

![Image 122](img/index-212_8.png)

![Image 123](img/index-212_9.png)

![Image 124](img/index-212_10.png)

![Image 125](img/index-212_11.jpg)

![Image 126](img/index-212_12.jpg)

![Image 127](img/index-212_13.jpg)

![Image 128](img/index-212_14.jpg)

![Image 129](img/index-212_15.jpg)

9810ch07.qxd 6/3/08 2:08 PM Page 188

**188**

第 7 章 **■** 测试驱动开发与替身

**图 7-5.** *为什么直接导入到测试命名空间的对象替换不起作用* **更改生效**

此时，URL 可以转换为订阅源，订阅源可以转换为输出。所有使应用程序工作所需的东西都已就绪。新的 `main()` 方法如下： def main(self, argv):

if argv[1:]:

**url = argv[1]**

**print self.listing_from_feed(self.feed_from_url(url))**

运行测试套件，验收测试失败：

test_many_urls_should_print_first_results**➥**

(test.acceptance_tests.AcceptanceTests) ... FAIL

test_no_urls_should_print_nothing (test.acceptance_tests.AcceptanceTests) ... ok **test_should_get_one_URL_and_print_output (test.acceptance_tests.AcceptanceTests)➥**

**... FAIL**

9810ch07.qxd 6/3/08 2:08 PM Page 189

第 7 章 **■** 测试驱动开发与替身

**189**

test.test_application.test_list_from_item ... ok

test.test_application.test_list_from_feed ... ok

test.test_application.test_list_from_url ... ok

test.test_application.test_feed_from_url ... ok

...

======================================================================

FAIL: test_should_get_one_URL_and_print_output**➥**

(test.acceptance_tests.AcceptanceTests)

Traceback (most recent call last):

File "/Users/jeff/Documents/ws/rsreader/src/test/acceptance_tests.py", **➥**

line 25, in test_should_get_one_URL_and_print_output

self.assertStdoutEquals(self.printed_items + "\n")

File "/Users/jeff/Documents/ws/rsreader/src/test/acceptance_tests.py", **➥**

line 38, in assertStdoutEquals

self.assertEquals(expected_output, sys.stdout.getvalue())

**AssertionError: 'Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com:➥**

**Python\nMon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away\n' != '\n'**

Ran 7 tests in 0.015s

FAILED (failures=2)

验收测试现在使用真实代码，并且测试用例存在问题。

**使用数据文件**

失败的测试正在尝试访问文件 `xkcd.rss.xml`。该文件不存在，因此代码崩溃了。这些文件应包含真实的 RSS 数据，这些数据已被精简以产生预期的结果。我已经完成了这项工作。您可以直接从 [www.theblobshop.com/famip/xkcd.rss.xml](http://www.theblobshop.com/famip/xkcd.rss.xml) 下载该文件到新目录 `src/test/data`。

有了这个文件，测试仍然失败。验收测试需要指定数据文件的完整路径。该路径相对于正在运行的测试，因此可以从测试模块的 `__file__` 属性中提取：

import StringIO

import sys

from unittest import TestCase

from test.shared_data import *

from rsreader.application import main

module = sys.modules[__name__]

this_dir = os.path.dirname(os.path.abspath(module.__file__))

9810ch07.qxd 6/3/08 2:08 PM Page 190

**190**

第 7 章 **■** 测试驱动开发与替身

xkcd_rss_xml = os.path.join(this_dir, 'data', 'xkcd.rss.xml')

class AcceptanceTests(TestCase):

def setUp(self):

self.old_value_of_stdout = sys.stdout

sys.stdout = StringIO.StringIO()

self.old_value_of_argv = sys.argv

def tearDown(self):

sys.stdout = self.old_value_of_stdout

sys.argv = self.old_value_of_argv

def test_should_get_one_URL_and_print_output(self):

sys.argv = ["unused_prog_name", xkcd_rss_xml]

main()

self.assertStdoutEquals(expected_output + "\n")

def test_no_urls_should_print_nothing(self):

sys.argv = ["unused_prog_name"]

main()

self.assertStdoutEquals("")

def test_many_urls_should_print_first_results(self):

sys.argv = ["unused_prog_name", xkcd_rss_xml, "excess"]

main()

self.assertStdoutEquals(expected_output + "\n")

def assertStdoutEquals(self, expected_output):

self.assertEquals(expected_output, sys.stdout.getvalue())

完成此更改后，测试运行，并且全部成功。应用程序的第一次迭代完成了。它可以安装并从命令行运行。

**隔离**

将被测试的组件与整个系统隔离开来是单元测试的一个主要主题。您已经在 `feed_from_url()` 方法中看到了这一点。它依赖于 `feedparser.parse()` 函数，该函数通过用假实现替换函数而暂时分离。

这些依赖关系主要有三种形式：

*依赖关系可以作为参数引入函数和方法*：在函数调用 `f(x)` 中，函数依赖于 `x`。该对象可以作为参数传递给其他可调用对象，可以对其调用方法，可以返回它，可以作为异常抛出，或者可以被捕获。当被捕获时，它可以被赋值给一个变量或属性，或者被捆绑到一个闭包中。

9810ch07.qxd 6/3/08 2:08 PM Page 191

第 7 章 **■** 测试驱动开发与替身

**191**

*依赖关系可以作为对全局实体的调用引入*：全局实体包括包、类和函数。在 C 和 Java 等语言中，这些是静态声明，在某种程度上对应于类型系统。在 Python 中，这些要动态得多。它们是一等对象，不仅可以通过全局命名空间引用——它们也可以通过参数引入。方法 `f(x)` 引入了对包 `os` 的依赖：

def f(filename):

x = os.listdir(filename)

*依赖关系可以间接引入*：它们作为函数和方法的返回值、作为异常以及作为从属性检索的值引入。在某种意义上，这些是前两个依赖类别的产物。对它们进行建模是准确建模第一个依赖类别的固有部分。

为了隔离测试，必须打破这些依赖关系。选择合适的设计是最好的方法。应限制作为参数传入的对象数量。也应限制访问的全局变量数量，并且应尽可能少地对返回值进行操作。更重要的是，应尽可能限制副作用（赋值）。然而，耦合是不可避免的。一个没有依赖关系和交互的类很少做任何有趣的事情。

其余的依赖关系通过一组称为模拟的技术来切断。*模拟*旨在用替身替换外部依赖关系。替身具有足够的功能，允许被测试单元运行。替身执行这些功能的子集：

• 满足参数要求

• 避免引用单元外部的对象

• 跟踪调用参数

• 强制返回值

• 强制异常

• 验证是否进行了调用

• 验证调用顺序

有四类替身：

*哑元*：这些是最小化的对象。创建它们是为了使整个系统能够运行。它们在静态类型语言中很重要。一个访问器方法可能存储一个派生类，但在所检查的代码库部分中不存在这样的类。从抽象基类派生出一个类，并创建所需的抽象方法，但它们什么都不做，并且在测试中永远不会被调用。这允许测试编译。在 Python 中，更常见的是在条件执行的情况下看到它们。一个参数可能只在条件的一个分支中使用。如果测试没有执行该路径，那么它会在该参数中传递一个哑元，并且该哑元在测试中永远不会被使用。

9810ch07.qxd 6/3/08 2:08 PM Page 192

**192**

第 7 章 **■** 测试驱动开发与替身

*存根*：这些比哑元更实质。它们实现最小的行为。在存根中，调用的结果是硬编码的或仅限于少数几个选择。`feed_from_url()` 的隔离就是一个明确的例子。参数没有被检查，也没有关于方法存根被调用频率的断言，甚至没有确保它被调用过。实现这些行为中的任何一个都需要编码。

*模拟对象*：这些类似于存根，但它们跟踪期望并验证期望是否得到满足。不同的参数可以产生不同的结果。对执行的调用、传递的参数以及这些调用执行的频率，甚至是否执行，都会进行断言。返回的值或抛出的异常也会被跟踪。手动执行所有这些操作很复杂，因此创建了许多模拟对象框架，其中大多数使用简洁的声明式表示法。

*伪造对象*：这些比模拟对象更广泛，通常也更实质。它们通常用于替换资源密集型或范围广泛的子系统。该子系统可能使用大量内存或时间，其中时间通常是测试的重要因素。该子系统可能在范围上很广泛，因为它依赖于外部资源，例如网络锁定服务、外部 Web 服务或打印机。数据库是伪造服务的典型例子。

**自己动手**

在 Python 中编写哑元很简单。由于 Python 不检查类型，在许多情况下，一个任意的字符串或数值就足够了。

在某些情况下，您会希望向现有类添加少量功能，或者使用哑元或存根覆盖现有功能。在这种情况下，测试代码可以创建被测试对象的子类。这在测试基类时很常见。这只需要很少的努力，但 Python 有另一种临时覆盖功能的方法，前面已经展示过。

Monkeypatching 获取一个现有的包、类或可调用对象，并临时用替身替换它。当测试完成时，monkeypatch 被移除。这种方法在大多数静态类型语言中并不容易，但在 Python 中几乎微不足道。对于作为测试夹具创建的实例，不需要恢复 monkeypatch，因为一旦单个测试完成，更改就会丢失。然而，包和类是不同的。对这些的更改会跨测试用例持续存在，因此必须恢复旧的功能。

手动进行 monkeypatching 有几个缺点。撤消补丁需要跟踪状态，并且问题并不简单——尤其是在涉及属性或子类时。更改本身需要构造替身，因此这增加了困难。

手动编写模拟对象很复杂。一次性完成会产生大量丑陋的设置代码。模拟方法内部的逻辑变得曲折。模拟对象最终会有一堆方法，将方法参数映射到输出值。同时，这与方法调用计数和方法执行验证相互作用。任何真正以通用方式解决问题的尝试都会让您半途而废地创建一个模拟对象包，而且市面上已经有大量的模拟对象包了。学习如何使用现有的模拟对象包比编写自己的模拟对象包要省时得多。

9810ch07.qxd 6/3/08 2:08 PM Page 193

第 7 章 **■** 测试驱动开发与替身

**193**

**Python 特性**

在 Java 和 C++ 等语言中，子类化往往比 monkeypatching 更受青睐。尽管 Python 使用继承，但程序员更多地依赖鸭子类型——如果它看起来像鸭子，叫起来像鸭子，那么它一定是鸭子。鸭子类型忽略了类之间的继承结构，因此可以说 monkeypatching 在某些方面更 Pythonic。

在许多其他语言中，实例变量和方法是不同的实体。没有办法拦截或修改赋值和访问。在这些语言中，实例变量直接暴露了类的实现。访问实例变量会将调用者永远绑定到给定对象的实现，并破坏了多态性。程序员被敦促通过 getter 和 setter 方法来访问实例值。

Python 中的情况不同。属性访问可以通过隐藏的 getter 和 setter 方法重定向，因此属性不会直接暴露底层实现。它们可以在以后更改，而不会影响客户端代码，因此在 Python 中，属性是有效的接口元素。

Python 也有运算符重载。运算符重载将特殊的语法特性映射到底层函数。在 Python 中，数组元素访问映射到函数 `__getitem__()`，加法映射到方法 `__add__()`。通常情况下，现代语言都有某种机制来实现这种魔法，Java 是一个教条式的例外。

Python 通过协议的概念将这一点更进一步。*协议*是为了实现语言特性而调用的特殊方法序列。这些包括生成器、`with` 语句和比较。通过理解这些协议，可以模拟 Python 许多更有趣的语言结构。

**模拟库**

模拟库在其提供的功能上有所不同。模拟构造的方法是最重要的区分因素。一些包使用领域特定语言，而另一些则使用记录-回放模型。

*领域特定语言（DSL*）*非常具有表现力。构造的模拟对象非常易于阅读。缺点是，对于模拟运算符重载和指定协议，它们往往非常冗长。DSL 驱动的模拟库通常源自 Java 的 jMock。它强烈倾向于只使用普通函数，并且衍生的 DSL 反映了这种倾向。

记录-回放由 Java 的 EasyMock 首创。测试以记录模式开始，创建模拟对象，并对它们执行预期的调用。这些调用被记录下来，模拟对象被置于回放模式，然后调用被回放。这种方法非常适合模拟运算符重载，但其实现充满了风险。不出所料，指定结果和限制所需的额外工作使得模拟设置比人们预期的更令人困惑。

本章将考察两个模拟库：pMock 和 PyMock。*pMock* 是一个基于 DSL 的模拟系统。它只适用于普通函数，其 DSL 清晰简洁。对模拟对象的参数可以任意约束，并且 pMock 具有出色的失败报告。然而，它在处理许多 Pythonic 特性方面表现不佳，并且 monkeypatching 超出了它的能力范围。

9810ch07.qxd 6/3/08 2:08 PM Page 194

**194**

第 7 章 **■** 测试驱动开发与替身

*PyMock* 结合了模拟、monkeypatching、属性模拟和生成器模拟。它主要基于记录-回放模型，并辅以 DSL。它处理生成器、属性和魔术方法。一个主要缺点是它的失败报告相当不透明。

在下一节中，示例将扩展以处理多个订阅源。该过程首先使用 pMock 演示，然后使用 PyMock 演示。

**聚合两个订阅源**

在此示例中，需要组合两个单独的订阅源，并且输出中的项目必须按日期排序。与前面的示例一样，订阅源的名称应与其标题一起包含，因此各个订阅源项目需要标识它们来自何处。一个会话可能如下所示：

$ [rsreader http://www.xkcd.com/rss.xml http://www.pvponline.com/rss.xml](http://www.xkcd.com/rss.xml)

Thu, 06 Dec 2007 06:00:36 +0000: PvPonline: Kringus Risen - Part 4

Wed, 05 Dec 2007 06:00:45 +0000: PvPonline: Kringus Risen - Part 3

Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away

订阅源必须单独检索。这是 FeedParser 的设计约束。它一次只拉取一个，并且没有办法让它组合两个订阅源。即使绕过该包，这仍然是一个设计约束。订阅源必须先单独解析，然后才能组合。在所有情况下，每个订阅源项目都需要被访问一次。

订阅源可以增量组合，但增量做事往往比批量工作更困难。有多种组合订阅源的方法，它们都从根本上回答一个问题：如何定位与项目关联的订阅源？

一种方法将智能放在订阅源之外。一个列表聚合订阅源或订阅源项目。一个字典将各个项目映射回其父订阅源。这可以包装到一个处理聚合和查找的单个类中。内部数据结构的数量很多，但它是有效的。

在另一种方法中，可以修补 FeedParser 对象。一个新的键指向父订阅源被添加到每个条目中。这涉及到修改属于第三方包的代码内部。

创建一组并行的数据结构（或新类）是另一种选择。聚合订阅源的有趣方面被建模，无趣的方面被忽略。缺点是我们在创建一个重复的对象层次结构，并且它复制了 FeedParser 中的一些功能。优点是使用模拟框架构建它非常容易，并且它会产生项目所需的确切对象和类。

需要哪些例程？确定这一点的方法有点类似于伪代码规划。从一张纸开始，勾勒出新代码部分的大纲，然后将大纲转化为一系列测试。这个列表并不完整或详尽——它只是作为一个起点。

9810ch07.qxd 6/3/08 2:08 PM Page 195

第 7 章 **■** 测试驱动开发与替身

**195**

def _pending_test_new_main():

"""Hooking in new code to main"""

def _pending_test_get_feeds_from_urls():

"""Should get a feed for every URL"""

def _pending_test_combine_feeds():

"""Should combine feeds into a list of FeedEntries"""

def _pending_test_add_single_feed():

"""Should add a single feed to a set of feeds"""

def _pending_test_create_entry():

"""Create a feed item from a feed and a feed entry"""

def _pending_test_feed_listing_is_sorted():

"""Should sort the aggregate feed listing"""

def _pending_test_feed_entry_listing():

"""Should produce a correctly formatted listing from a feed entry"""

每个测试前缀的字符串 `_pending_` 告诉阅读您代码的人这些测试尚未完成。开头的下划线告诉 Nose 该函数不是一个测试。当您开始编写测试时，字符串 `_pending_` 将被移除。

**一个简单的 pMock 示例**

使用命令 `easy_install pmock` 安装 pMock。它是一个纯 Python 包，因此无需编译，并且应该可以在任何系统上工作。

一个简单的测试展示了如何使用 pMock。该示例将计算三角形的周长： def test_perimeter():

assert_equals(4, perimeter(triangle))

pMock 模拟三角形对象：

def test_perimeter():

**triangle = Mock()**

assert_equals(4, perimeter(triangle))

需要模拟预期的 `triangle.side(0)` 和 `triangle.side(1)` 方法调用。它们分别返回 1 和 3。

def test_perimeter():

triangle = Mock()

**triangle.expects(once()).side(eq(0)).will(return_value(1))**

**triangle.expects(once()).side(eq(1)).will(return_value(3))**

assert_equals(4, perimeter(triangle))

9810ch07.qxd 6/3/08 2:08 PM Page 196

**196**

第 7 章 **■** 测试驱动开发与替身

每个期望都有三个部分。`expects()` 子句确定方法和参数的组合将被调用的次数。第二部分确定方法名称和参数约束。在这种情况下，调用有一个参数，并且它必须等于 0 或 1。`eq()` 和 `same()` 是最常见的约束，它们等同于 Python 的 `==` 和 `is` 运算符。可选的 `will()` 子句确定方法的操作。如果存在，该方法将返回一个值或抛出一个异常。

满足测试的最简单方法如下：

def perimeter(triangle):

return 4

当您运行测试时，即使它没有调用三角形的 `side()` 方法，它也会成功。您必须显式检查每个模拟对象以确保其期望已得到满足。调用 `triangle.verify()` 可以做到这一点：

def test_perimeter():

triangle = Mock()

triangle.expects(once()).side(eq(0)).will(return_value(1))

triangle.expects(once()).side(eq(1)).will(return_value(3))

assert_equals(4, perimeter(triangle))

**triangle.verify()**

现在当您运行测试时，它会失败。以下定义满足测试： def perimeter(triangle):

return triangle.side(0) + triangle.side(1)

**使用 pMock 实现**

要使用模拟对象，必须有一种方法将它们引入被测试的代码中。从测试中有四种可能的方法来做到这一点。它们可以作为类变量传递，可以作为实例变量赋值，可以作为参数传递，或者可以从全局环境中引入。

**测试：定义 combine_feeds**

模拟对 `self` 的调用会带来一个问题。这可以通过 monkeypatching 来完成，但这不是 pMock 提供的功能。相反，`self` 作为第二个参数传入，它引入了模拟对象。在这种情况下，辅助的 `self` 用于帮助聚合订阅源。

def test_combine_feeds():

""""Combine one or more feeds""""

aggregate_feed = Mock()

feeds = [Mock(), Mock()]

aggregate_feed.expects(once()).add_single_feed(same(feeds[0]))

aggregate_feed.expects(once()).add_single_feed(same(feeds[1]))

RSReader().combine_feeds(**aggregate_feed**, feeds)

aggregate_feed.verify()

9810ch07.qxd 6/3/08 2:08 PM Page 197

第 7 章 **■** 测试驱动开发与替身

**197**

测试失败。满足测试的方法定义如下： def combine_feeds(self, **aggregate_feed**, feeds):

for x in feeds:

aggregate_feed.add_single_feed(x)

测试现在成功。

**测试：定义 add_single_feed**

下一个测试是 `test_add_single_feed()`。它验证 `add_single_feed()` 为订阅源中的每个条目创建一个聚合条目：

def test_add_singled_feed():

"""Should add a single feed to a set of feeds"""

entries = [Mock(), Mock()]

feed = {'entries': entries}

aggregate_feed = Mock()

aggregate_feed.expects(once()).create_entry(same(feed), same(entries[0])) aggregate_feed.expects(once()).create_entry(same(feed), same(entries[1])) RSReader().add_single_feed(aggregate_feed, feed)

aggregate_feed.verify()

测试失败。定义了方法 `RSReader.add_single_feed()`：

def add_single_feed(self, feed_aggregator, feed):

for e in feed['entries']:

feed_aggregator.create_entry(e)

测试现在通过。但有一个问题。这两个测试对 `add_single_feed` 有不同的定义。在第一个中，它被调用为 `add_single_feed(feed)`。在第二个中，它被调用为 `add_single_feed(aggregator_feed, feed)`。在静态类型语言中，开发环境或编译器会捕获这一点，但在 Python 中，它不会被捕获。这既是福也是祸。福在于测试可以完全隔离单个方法调用与程序的其余部分。祸在于具有不匹配方法定义的测试套件可以成功运行。

第二个测试的定义显然是正确的，因此您修改第一个。同样明显的是，`create_entry` 也会存在同样的问题，因此您同时修复了这个期望。

def test_combine_feeds():

""""Combine one or more feeds""""

aggregate_feed = Mock()

feeds = [Mock(), Mock()]

**aggregate_feed.expects(once()).add_single_feed(same(aggregate_feed),** **same(feeds[0]))**

**aggregate_feed.expects(once()).add_single_feed(same(aggregate_feed),** **same(feeds[1]))**

subject = RSReader().combine_feeds(aggregate_feed, feeds)

aggregate_feed.verify()

9810ch07.qxd 6/3/08 2:08 PM Page 198

**198**

第 7 章 **■** 测试驱动开发与替身

def test_add_singled_feed():

"""Should add a single feed to a set of feeds"""

entries = [Mock(), Mock()]

feed = {'entries': entries}

aggregate_feed = Mock()

**aggregate_feed.expects(once()).create_entry(same(aggregate_feed),**

**same(feed), same(entries[0]))**

**aggregate_feed.expects(once()).create_entry(same(aggregate_feed),**

**same(feed), same(entries[1]))**

RSReader().add_single_feed(aggregate_feed, feed)

aggregate_feed.verify()

方法定义也发生了变化：

def combine_feeds(self, feed_aggregator, feeds):

for f in feeds:

**feed_aggregator.add_single_feed(feed_aggregator, f)**

def add_single_feed(self, feed_aggregator, feed):

for e in feed['entries']:

**feed_aggregator.create_entry(feed_aggregator, feed, e)**

在某种意义上，严格使用模拟对象会引发一种风格，这种风格消除了对 `self` 的需求。它非常接近于具有多重方法的语言。虽然第二个 `self` 副本在其他语言中仅仅是概念上的丑陋，但 Python 显式的 `self` 使其在排版上也很丑陋。

**重构：提取 AggregateFeed**

然而，第二个 `self` 变量是有目的的。如果命名以反映其用途，那么它指示该方法属于哪个类。如果该类不存在，那么它强烈表明应该创建它。在这种情况下，类是 `AggregateFeed`。

您创建新类，并逐个将方法从 `RSReader` 移过来。首先修改测试，然后移动相应的方法。重复此过程，直到所有适当的方法都被移动。

from rsreader.application import AggregateFeed, RSReader

...

def test_combine_feeds():

"""Should combine feeds into a list of FeedEntries"""

subject = AggregateFeed()

mock_feeds = [Mock(), Mock()]

aggregate_feed = Mock()

aggregate_feed.expects(once()).add_single_feed(same(aggregate_feed),

same(mock_feeds[0]))

aggregate_feed.expects(once()).add_single_feed(same(aggregate_feed),

same(mock_feeds[1]))

subject.combine_feeds(aggregate_feed, mock_feeds)

aggregate_feed.verify()

9810ch07.qxd 6/3/08 2:08 PM Page 199

第 7 章 **■** 测试驱动开发与替身

**199**

测试失败，因为类 `AggregateFeed` 未定义。定义了新类： class AggregateFeed(object):

"""Aggregates several feeds"""

pass

运行测试，它们仍然失败，但这次是因为方法 `AggregateFeed.combine_feeds()` 未定义。该方法被移动到新类： class AggregateFeed(object):

"""Aggregates several feeds"""

**def combine_feeds(self, feed_aggregator, feeds):**

**for f in feeds:**

**feed_aggregator.add_single_feed(feed_aggregator, f)**

现在测试成功。使用模拟对象，可以轻松地在类之间移动方法，而不会破坏整个测试套件。

**重构：移动 add_single_feed**

继续处理 `test_add_single_feed()`。您修改 `test_add_single_feed` 以创建 `AggregateFeed` 作为测试对象：

def test_add_single_feed():

"""Should add a single feed to a set of feeds"""

entries = [Mock(), Mock()]

feed = {'entries': entries}

aggregate_feed = Mock()

aggregate_feed.expects(once()).create_entry(same(aggregate_feed),

same(feed), same(entries[0]))

aggregate_feed.expects(once()).create_entry(same(aggregate_feed),

same(feed), same(entries[1]))

AggregateFeed().add_single_feed(aggregate_feed, feed)

aggregate_feed.verify()

测试失败。您将方法从 `RSReader` 移动到 `AggregateFeed` 来修复这个问题： class AggregateFeed(object):

"""Aggregates several feeds"""

def combine_feeds(self, feed_aggregator, feeds):

for f in feeds:

feed_aggregator.add_single_feed(feed_aggregator, f)

**def add_single_feed(self, feed_aggregator, feed):**

**for e in feed['entries']:**

**feed_aggregator.create_entry(feed_aggregator, feed, e)**

当您运行测试时，它现在成功了。

9810ch07.qxd 6/3/08 2:08 PM Page 200

**200**

第 7 章 **■** 测试驱动开发与替身

**测试：定义 create_entry**

下一个测试是 `test_create_entry()`。它接受一个现有的订阅源和该订阅源中的一个条目，并将其转换为新模型。新模型尚未定义。测试假设它使用一个工厂来生成新实例。这个工厂是 `AggregateFeed` 中的一个实例变量。由工厂创建的对象被添加到 `aggregate_feed()` 中：

def test_create_entry():

"""Create a feed item from a feed and a feed entry"""

agg_feed = AggregateFeed()

agg_feed.feed_factory = Mock()

(aggregate_feed, feed, entry, converted) = (Mock(), Mock(), Mock(), Mock()) agg_feed.feed_factory.expects(once()).from_parsed_feed(same(feed),

same(entry)).will(return_value(converted))

aggregate_feed.expects(once()).add(same(converted))

agg_feed.create_entry(aggregate_feed, feed, entry)

aggregate_feed.verify()

测试失败，因此您添加以下代码：

def create_entry(self, feed_aggregator, feed, entry):

""""Create a new feed entry and aggregate it"""

feed_aggregator.add(self.feed_factory.from_parsed_feed(feed, entry))

现在测试成功。

**测试：确保 AggregateFeed 创建一个 FeedEntry 工厂**

`create_entry` 催生了三个新测试：

def _pending_test_aggregate_feed_creates_factory():

"""Verify that the AggregateFeed object creates a factory when instantiated"""

def _pending_test_feed_entry_from_parsed_feed():

"""Factory method to create a new feed entry from a parsed feed"""

def _pending_test_add():

"""Add an a feed entry to the aggregate"""

检查 `AggregateFeed` 是否创建了一个工厂对我来说似乎是最简单的测试，因此我们将首先处理它，但这确实需要稍微考虑一下程序的更大结构。

订阅源中的每个条目将由类 `FeedEntry` 的一个实例表示。工厂可以是一个函数或另一个类，但这可能把事情搞得有点太复杂了。相反，它将是 `FeedEntry` 中的一个方法。

from rsreader.app import AggregateFeed, FeedEntry, RSReader

...

def test_aggregate_feed_creates_factory():

"""Verify that the AggregatedFed object creates a factory when instantiated"""

assert_equals(FeedEntry, AggregateFeed().feed_factory)

9810ch07.qxd 6/3/08 2:08 PM Page 201

第 7 章 **■** 测试驱动开发与替身

**201**

测试失败，因为 `FeedEntry` 类尚未定义。

class FeedEntry(object):

"""Combines elements of a feed and a feed entry.

Allows multiple feeds to be aggregated without losing

feed specific information."""

测试现在运行，但失败，因为 `AggregateFeed.__init__` 未定义。

class AggregateFeed(object):

"""Aggregates several feeds"""

**def __init__(self):**

**self.feed_factory = FeedEntry**

测试现在通过。

**测试：定义 add**

您将编写的下一个测试是 `test_add()`。`add()` 方法记录新聚合的方法。此时，测试变得非常具体。

from sets import Set

...

def test_add():

"""Add an a feed entry to the aggregate"""

entry = Mock()

subject = AggregateFeed()

subject.add(entry)

assert_equals(Set([entry]), subject.entries)

测试失败。相应的定义如下：

from sets import Set

...

def add(self, entry):

self.entries = Set([entry])

这次测试通过了。这个定义对于单个测试来说没问题，但它需要重构为更有用的东西。

**测试：AggregateFeed.entries 始终初始化为一个集合**

当创建订阅源时，应定义空集合。一个新测试确保了这一点： def test_entries_is_always_defined():

"""The entries set should always be defined"""

assert_equals(Set(), AggregateFeed().entries)

9810ch07.qxd 6/3/08 2:08 PM Page 202

**202**

第 7 章 **■** 测试驱动开发与替身

测试失败。您应该修改构造函数以满足预期条件： class AggregateFeed(object):

"""Aggregates several feeds"""

def __init__(self):

**self.entries = Set()**

self.feed_factory = FeedEntry

测试现在成功。下一步是重构 `add()`：

def add(self, entry):

self.entries.add(entry)

测试仍然成功，因此重构有效。

**测试：定义 FeedEntry.from_parsed_feed**

现在是时候验证 `FeedEntry` 工厂的操作了。所需的订阅源对象已经存在于测试中，您将在此处重用它们。

def test_feed_entry_from_parsed_feed():

"""Factory method to create a new feed entry from a parsed feed"""

feed_entry = FeedEntry.from_parsed_feed(xkcd_feed, xkcd_items[0])

assert_equals(xkcd_items[0]['date'], feed_entry.date)

assert_equals(xkcd_items[0]['title'], feed_entry.title)

assert_equals(xkcd_feed['feed']['title'], feed_entry.feed_title)

测试运行并失败。方法 `from_parsed_feed()` 定义如下：

@classmethod

def from_parsed_feed(cls, feed, entry):

"""Factory method producing a new object from an existing feed."""

feed_entry = FeedEntry()

feed_entry.date = entry['date']

feed_entry.feed_title = feed['feed']['title']

feed_entry.title = entry['title']

return feed_entry

**测试：定义 feed_entry_listing**

此时，`_pending_test_aggregate_item_listing()` 从待办测试列表中脱颖而出。它涉及 `FeedEntry`，并且看起来 `FeedEntry` 拥有所有需要的信息。

def test_feed_entry_listing():

"""Should produce a correctly formatted listing from a feed entry"""

entry = FeedEntry.from_parsed_feed(xkcd_feed, xkcd_items[0])

assert_equals(xkcd_listings[0], entry.listing())

9810ch07.qxd 6/3/08 2:08 PM Page 203

第 7 章 **■** 测试驱动开发与替身

**203**

测试失败。新方法 `FeedEntry.listing()` 定义如下： def listing(self):

return "%s: %s: %s" % (self.date, self.feed_title, self.title) 测试通过，因此示例离完成又近了一步。

**测试：定义 feeds_from_urls**

此时，还剩下几个测试。URL 必须转换为订阅源，订阅源条目必须转换为列表，并且所有新机制必须挂接到 `main()` 方法中。

此时，我们将尝试通过专注于 URL 到订阅源的转换来完成 `AggregateFeed`。

测试是 `test_get_feeds_from_urls()`。URL 通过 `feedparser.parse()` 转换为订阅源。这可以看作是一个工厂方法。依赖关系以类似于 `feed_factory()` 的方式初始化。

def test_get_feeds_from_urls():

"""Should get a feed for every URL"""

urls = [Mock(), Mock()]

feeds = [Mock(), Mock()]

subject = AggregateFeed()

subject.feedparser = Mock()

subject.feedparser.expects(once()).parse(same(urls[0])).will(

return_value(feeds[0]))

subject.feedparser.expects(once()).parse(same(urls[1])).will(

return_value(feeds[1]))

returned_feeds = subject.feeds_from_urls(urls)

assert_equals(feeds, returned_feeds)

subject.feedparser.verify()

测试失败。满足测试的定义如下：

def feeds_from_urls(self, urls):

"""Get feeds from URLs"""

return [self.feedparser.parse(url) for url in urls]

测试成功。

**测试：AggregateFeed 初始化 FeedParser 工厂**

方法 `feeds_from_urls()` 依赖于 `feedparser` 属性被初始化，因此测试必须确保这一点：

def test_aggregate_feed_initializes_feed_parser():

"""Ensure AggregateFeed initializes dependency on feedparser"""

assert_equals(feedparser AggregateFeed().feedparser)

9810ch07.qxd 6/3/08 2:08 PM Page 204

**204**

第 7 章 **■** 测试驱动开发与替身

测试失败。更新初始化方法：

def __init__(self):

self.entries = Set()

self.feed_factory = FeedEntry

**self.feedparser = feedparser**

测试现在成功。

**测试：定义 from_urls**

此时，您应该问自己以下问题：订阅源列表在哪里被聚合？每当您有类似的问题时，这表明您需要编写一个新的测试来回答这个问题。这个测试应该检查方法是否获取了 `feeds_from_urls()` 并且是否组合了这些订阅源。测试如下：

def test_from_urls():

"""Should get feeds from URLS and combine them"""

urls = Mock()

aggregate_feed = Mock()

feeds = Mock()

aggregate_feed.expects(once()).feeds_from_urls(same(urls)).\

will(return_value(feeds))

aggregate_feed.expects(once()).combine_feeds(same(aggregate_feed),

same(feeds))

AggregateFeed().from_urls(aggregate_feed, urls)

aggregate_feed.verify()

测试失败，因此您编写新方法：

def from_urls(self, feed_aggregator, urls):

"""Produce aggregated feeds from URLs"""

feeds = feed_aggregator.feeds_from_urls(urls)

feed_aggregator.combine_feeds(feed_aggregator, feeds)

测试成功。

**重构：重新实现 from_urls**

`AggregateFeed` 中是否还有任何未实现的功能？目前看来没有。然而，我对现有的代码感到不舒服——它似乎过于复杂。这种不适来自于 `from_urls()`、`feeds_from_urls()` 和 `combine_feeds()` 之间的交互。数据流呈现出 Y 形，如图 7-6 所示。

![Image 130](img/index-229_1.png)

![Image 131](img/index-229_2.png)

![Image 132](img/index-229_3.png)

![Image 133](img/index-229_4.png)

![Image 134](img/index-229_5.jpg)

![Image 135](img/index-229_6.jpg)

![Image 136](img/index-229_7.jpg)

![Image 137](img/index-229_8.png)

![Image 138](img/index-229_9.png)

9810ch07.qxd 6/3/08 2:08 PM Page 205

第 7 章 **■** 测试驱动开发与替身

**205**

**图 7-6.** *可疑的复杂数据流*

一组 URL 沿一条腿传递，它们被映射到订阅源，返回一组订阅源，然后该集合被送入另一条腿，在那里执行另一个映射。这导致了一层集合操作。这种数据流模式通常可以转换为一个顺序的映射集，只需一次迭代，如图 7-7 所示。

**图 7-7.** *简化的数据流*

9810ch07.qxd 6/3/08 2:08 PM Page 206

**206**

第 7 章 **■** 测试驱动开发与替身

这个重写的测试反映了数据流的变化：

def test_from_urls():

"""Should get feeds from URLs and combine them"""

urls = [Mock(), Mock()]

feeds = [Mock(), Mock()]

subject = AggregateFeed()

aggregate_feed = Mock()

subject.feed_factory = Mock()

#

subject.feed_factory.expects(once()).parse(same(urls[0])).will(

return_value(feeds[0]))

aggregate_feed.expects(once()).add_single_feed(aggregate_feed, feeds[0])

#

subject.feed_factory.expects(once()).parse(same(urls[1])).will(

return_value(feeds[1]))

aggregate_feed.expects(once()).add_single_feed(aggregate_feed, feeds[1])

#

subject.from_url(aggregate_feed, urls)

subject.feed_factory.verify()

aggregate_feed.verify()

测试惨败。`from_urls()` 的新定义如下： def from_urls(self, aggregate_feed, urls):

"""Produce aggregated feeds from URLs"""

for x in urls:

self.add_single_feed(aggregate_feed, self.feed_factory.parse(x))

测试通过。这个 `from_url()` 的定义绕过了 `feeds_from_urls()` 和 `combine_feeds()`。这两个方法以及相应的测试可以被移除。如果以后发现需要，被删除的代码总是可以从源代码仓库中检索出来。（您一直在定期检入代码，对吧？）

使用模拟对象的主要好处之一是在前面的示例中产生的风格。在这种风格中，映射被组合，并且组合操作本身被测试。没有模拟对象，为了可测试性而编写代码会迫使代码进入一种更扩展的风格，其中映射在序列上执行，并且结果序列被检查。然后一个额外的层协调这些序列操作。

**重构：合并一些测试**

还有什么需要做的？测试 `test_aggregate_feed_creates_factory()` 和 `test_aggregate_feed_initializes_feed_parser()` 都验证依赖关系是否正确初始化，因此它们可以合并。合并后的测试如下：

def test_aggregate_feed_dependency_initialization():

""""Should correctly initialize dependencies"""

assert_equals(FeedEntry, AggregateFeed().feed_factory)

assert_equals(feedparser, AggregateFeed().feedparser)

9810ch07.qxd 6/3/08 2:08 PM Page 207

第 7 章 **■** 测试驱动开发与替身

**207**

测试通过。另外两个测试被移除，所有测试仍然通过，并且 `AggregateFeed` 完成了。下一组测试检查打印。

**测试：格式化 Feed Entry 列表**

打印测试应验证单个订阅源列表是否正确组合，以及未排序的订阅源是否产生排序的列表。这些测试的大部分测试数据已经存在，因此可以重用。仅检查一个键的排序只需要两个数据点，因此只使用两个数据点。这些数据不是按排序顺序排列的。打印是一个独立的功能类别，因此打印方法将放在一个单独的类中。

from rsreader.application import AggregateFeed, FeedEntry, FeedWriter, RSReader

...

def test_aggregate_feed_listing_should_be_sorted():

"""Should produce a sorted listing of feed entries."""

unsorted = [FeedEntry.from_parsed_feed(xkcd_feed, xkcd_items[1]),

FeedEntry.from_parsed_feed(xkcd_feed, xkcd_items[0])]

aggregate_feed = AggregateFeed()

aggregate_feed.entries = unsorted

aggregate_listing = FeedWriter().entry_listings(aggregate_feed)

assert_equals(xkcd_output, aggregate_listing)

测试失败并出现错误，报告 `FeedWriter` 不存在。

class FeedWriter(object):

"""Prints an aggregate feed"""

def entry_listings(self, aggregate_feed):

"""Produce a sorted listing of an aggregate feed"""

return None

定义了 `FeedWriter` 和 `entry_listings()` 后，测试因相等性不匹配而失败。现在伪造结果：

def entry_listings(self, aggregate_feed):

"""Produce a sorted listing of an aggregate feed"""

entries = aggregate_feed.entries

return os.linesep.join([entries[1].listing(),

entries[0].listing()])

测试通过。现在的问题是如何按日期对条目进行排序。订阅源条目包含日期作为可打印字符串，因此不能直接比较它们。幸运的是，FeedParser 将它们转换为可比较的形式。

相关字段是 `date_parsed`。您将此字段放入测试数据中，然后修改 `FeedEntry` 转换例程。`shared_data.py` 中 `xkcd_items` 的定义变为：

xkcd_items = [{'date': "Wed, 05 Dec 2007 05:00:00 -0000",

**'date_parsed': mktime(2007, 12, 5, 5, 0, 0, 2, None),**

'title': "Python"},

9810ch07.qxd 6/3/08 2:08 PM Page 208

**208**

第 7 章 **■** 测试驱动开发与替身

{'date': "Mon, 03 Dec 2007 05:00:00 -0000",

**'date_parsed': mktime(2007, 12, 3, 5, 0, 0, 2, None),**

'title': "Far Away"}]

所有测试都通过。现在修改 `test_feed_entry_from_parsed_feed()`： def test_feed_entry_from_parsed_feed():

"""Factory method to create a new feed entry from a parsed feed"""

feed_entry = FeedEntry.from_parsed_feed(xkcd_feed, xkcd_items[0])

assert_equals(xkcd_items[0]['date'], feed_entry.date)

**assert_equals(xkcd_items[0]['date_parsed'], feed_entry.date_parsed)** assert_equals(xkcd_items[0]['title'], feed_entry.title)

assert_equals(xkcd_feed['feed']['title'], feed_entry.feed_title)

此测试失败，因此您按如下方式重写 `FeedEntry.from_parsed_feed()`：

@classmethod

def from_parsed_feed(cls, feed, entry):

""""Factory method producing a new feed entry from a feedparser entry"""

feed_entry = FeedEntry()

feed_entry.date = entry['date']

**feed_entry.date_parsed = entry['date_parsed']**

feed_entry.feed_title = feed['feed']['title']

feed_entry.title = entry['title']

return feed_entry

测试套件通过。您现在可以修改方法 `entry_listings()` 以支持排序：

def entry_listings(self, aggregate_feed):

"""Produce a sorted listing of an aggregate feed"""

**sorted_entries = sorted(aggregate_feed.entries,**

**key=lambda x: x.date_parsed,**

**reverse=True)**

return os.linesep.join([x.listing() for x in sorted_entries])

测试套件仍然通过。现在必须验证打印行为。

**测试：定义 print_entry_listings**

`print_entry_listings()` 从 `FeedWriter` 获取列表并将其打印到 stdout。stdout 将包含在一个实例变量中。测试需要模拟对 `FeedWriter` 的两次调用以捕获 stdout，并且需要模拟对 `FeedWriter.entry_listings()` 的调用。stdout 将包含在一个实例变量中。

def test_print_entry_listings():

"""Verify that a listing was printed"""

subject = FeedWriter()

(feed_writer, aggregate_feed, listings) = (Mock(), Mock(), Mock())

subject.stdout = Mock()

9810ch07.qxd 6/3/08 2:08 PM Page 209

第 7 章 **■** 测试驱动开发与替身

**209**

feed_writer.expects(once()).entry_listings(same(aggregate_feed)).\

will(return_value(listings))

subject.stdout.expects(once()).write(same(listings))

subject.stdout.expects(once()).write(eq(os.linesep))

subject.print_entry_listings(feed_writer, aggregate_feed)

feed_writer.verify()

subject.stdout.verify()

测试失败。实现了打印代码：

def print_entry_listings(self, feed_writer, aggregate_feed):

"""Print listing"""

self.stdout.write(feed_writer.entry_listings(aggregate_feed))

self.stdout.write(os.linesep)

测试成功。`FeedListing.stdout` 需要被初始化，下一个测试确保了这一点。

**测试：FeedWriter 初始化 stdout 属性**

当 `FeedWriter` 创建自身时，必须初始化 `stdout` 属性。

def test_feed_writer_intializes_stdout():

"""Ensure that feed writer initializes stdout from sys.stdout"""

assert_equals(sys.stdout, FeedWriter().stdout)

测试失败。初始化代码如下：

class FeedWriter(object):

"""Prints an aggregate feed"""

def __init__(self):

self.stdout = sys.stdout

测试成功。最后一个打印测试确保如果没有条目，则不打印任何内容。

**测试：空的 AggregateFeed 不产生输出**

当订阅源没有项目时，程序不应产生输出。此测试确保了这一点。

def test_feed_writer_prints_nothing_with_an_empty_feed(self):

"""Empty aggregate feed should print nothing"""

subject = FeedWriter()

(feed_writer, aggregate_feed) = (Mock(), Mock())

subject.stdout = Mock()

aggregate_feed.expects(once()).is_empty().will(return_value(True))

subject.print_entry_listing(feed_writer, aggregate_feed)

aggregate_feed.verify()

subject.stdout.verify()

9810ch07.qxd 6/3/08 2:08 PM Page 210

**210**

第 7 章 **■** 测试驱动开发与替身

测试失败。更新方法：

def print_entry_listings(self, feed_writer, aggregate_feed):

"""Print listing"""

**if not aggregate_feed.is_empty():**

self.stdout.write(feed_writer.entry_listings(aggregate_feed))

self.stdout.write(os.linesep)

测试成功，但 `test_print_entry_listing()` 失败，因为它没有模拟对 `aggregate_feed.is_empty()` 的调用。损坏的测试现在如下所示： def test_print_entry_listing():

"""Verify that a listing was printed"""

subject = FeedWriter()

(feed_writer, aggregate_feed, listings) = (Mock(), Mock(), Mock())

subject.stdout = Mock()

**aggregate_feed.expects(once()).is_empty().will(**

**return_value(False))**

feed_writer.expects(once()).entry_listings(same(aggregate_feed)).\

will(return_value(listings))

subject.stdout.expects(once()).write(same(listings))

subject.stdout.expects(once()).write(eq(os.linesep))

subject.print_listings(feed_writer, aggregate_feed)

feed_writer.verify()

subject.stdout.verify()

测试现在成功。必须测试新方法 `AggregateFeed.is_empty()`。

**测试：定义 is_empty**

前面的测试使用了 `is_empty()` 方法。现在是创建它的好时机。

def test_is_empty():

"""Unsure is empty works"""

aggregate_feed = AggregateFeed()

assert aggregate_feed.is_empty()

aggregate_feed.add("foo")

assert not aggregate_feed.is_empty()

测试失败，因此您按如下方式定义 `is_empty()`：

def is_empty(self):

"""True if set is empty, and False otherwise"""

return not self.entries

测试现在成功，打印完成。

**测试：定义 new_main**

`new_main()` 方法必须连接到现有程序中。它应该从一组 URL 获取 `AggregateFeed` 对象，然后打印它们。

9810ch07.qxd 6/3/08 2:08 PM Page 211

第 7 章 **■** 测试驱动开发与替身

**211**

当 `argv` 被传入方法时，它包含必须被移除的额外信息。第一个参数是程序名称，后续参数是要读取的 URL。此测试确保不需要的前导参数被剥离。

def test_new_main():

""""Main should create a feed and print results"""

args = ["unused_program_name", "x1"]

reader = RSReader()

reader.aggregate_feed = Mock()

reader.feed_writer = Mock()

reader.aggregate_feed.expects(once()).from_urls(same(reader.aggregate_feed), eq(["x1"]))

reader.feed_writer.expects(once()).print_listings(same(reader.aggregate_feed)) reader.new_main(args)

reader.aggregate_feed.verify()

reader.feed_writer.verify()

测试失败。`new_main()` 函数如下：

def new_main(self, argv):

self.aggregate_feed.from_urls(self.aggregate_feed, argv[1:])

self.feed_writer.print_listings(self.aggregate_feed)

测试成功。现在您必须检查 `aggregate_feed` 和 `feed_writer` 是否已初始化。

**测试：应用程序初始化依赖关系**

应用程序需要初始化其依赖关系，此测试确保它这样做： def test_rsreader_initializes_dependencies():

"""RSReader should initialize dependencies"""

reader = RSReader()

assert isinstance(reader.aggregate_feed, AggregateFeed)

assert isinstance(reader.feed_writer, FeedWriter)

测试失败。`__init__` 方法实现如下：

class RSReader(object):

"""The Application"""

def __init__(self):

self.aggregate_feed = AggregateFeed()

测试更进一步。方法被扩展：

def __init__(self):

self.aggregate_feed = AggregateFeed()

self.feed_writer = FeedWriter()

测试成功。此时，新的应用程序代码已完成，但脚本仍在执行旧的 `main()` 方法。

9810ch07.qxd 6/3/08 2:08 PM Page 212

**212**

第 7 章 **■** 测试驱动开发与替身

**重构：使 new_main 成为新的 main2**

您现在准备通过用 `main()` 替换 `new_main()` 来激活更改。这也发生在测试中——您将 `test_new_main()` 方法重命名为 `test_main()`： def test_main():

""""Main should create a feed and print results"""

args = ["unused_program_name", "x1"]

reader = RSReader()

reader.aggregate_feed = Mock()

reader.feed_writer = Mock()

reader.aggregate_feed.expects(once()).from_urls(same(reader.aggregate_feed), eq(["x1"]))

reader.feed_writer.expects(once()).print_listings(same(reader.aggregate_feed)) reader.main(args)

reader.aggregate_feed.verify()

reader.feed_writer.verify()

测试失败。您通过将 `new_main()` 重命名为 `main()` 来修复这个问题：

def main(self, argv):

self.aggregate_feed.from_urls(self.aggregate_feed, argv[1:])

self.feed_writer.print_listings(self.aggregate_feed)

新测试全部成功，验收测试也成功。旧测试失败，但没关系，因为您即将移除它们。您应该记下失败的测试，然后移除这些方法测试的多余代码。如果更多测试失败，那么您可能移除了太多。如果验收测试仍然通过，那么您应该移除旧功能的失败测试。此时，程序完成。

**一个简单的 PyMock 示例**

一个简单的测试展示了如何使用 PyMock。该示例将计算三角形的周长： def test_perimeter():

assert_equals(4, perimeter(triangle))

PyMock 必须在使用之前初始化。这是通过 `use_pymock` 装饰器完成的：

**@use_pymock**

def test_perimeter():

assert_equals(4, perimeter(triangle))

这里，PyMock 用于模拟三角形：

2\. 战争是新的和平。政治是新的八卦。粉色是新的黑色。鲸鱼是新的寿司。

9810ch07.qxd 6/3/08 2:08 PM Page 213

第 7 章 **■** 测试驱动开发与替身

**213**

@use_pymock

def test_perimeter():

**triangle = mock()**

assert_equals(4, perimeter(triangle))

PyMock 使用记录-回放机制。期望要么通过完全按照预期回放的方式执行调用来设置，要么通过使用类似于 pMock 的 DSL 来描述它们来设置。我将在此处演示前者：

@use_pymock

def test_perimeter():

triangle = mock()

**triangle.side[0]; returns(1); once()**

**triangle.side[1]; returns(3); once()**

assert_equals(4, perimeter(triangle))

直接记录使得记录多步序列变得容易。这里的操作有两个步骤：检索属性 `side`，然后调用 `side.__getitem__()`。3 PyMock 使用 `__eq__()` 来比较大多数参数，模拟对象是唯一的例外；它们通过身份进行比较。返回值和计数使用附加函数指定。

设置期望后，模拟对象从记录模式切换到回放模式：

@use_pymock

def test_perimeter():

triangle = mock()

triangle.side[0]; returns(1); once()

triangle.side[1]; returns(3); once()

**replay()**

assert_equals(4, perimeter(triangle))

以下是满足测试的最简单方法：

def perimeter(triangle):

return 4

测试通过，但它不应该通过。您想要验证三角形对象已被使用，并且您通过调用 `verify()` 来做到这一点。此函数检查所有记录的期望。这与 pMock 形成对比，在 pMock 中，必须为每个要检查的模拟对象调用 `verify()` 方法。

def test_perimeter():

triangle = Mock()

triangle.side[0]; returns(1); once()

triangle.side[1]; returns(3); once()

replay()

assert_equals(4, perimeter(triangle))

**verify()**

3\. 对模拟对象的每次调用都会返回一个新的模拟对象，除非您使用 `returns()` 或 `raises()` 指定了其他内容。

9810ch07.qxd 6/3/08 2:08 PM Page 214

**214**

第 7 章 **■** 测试驱动开发与替身

现在测试失败。以下定义满足测试：

def perimeter(triangle):

return triangle.side[0] + triangle.side[1]

值得注意的是，调用计数是可选的。如果未指定，则假定为 `once()`，因此以下代码等同于前面的测试：

def test_perimeter():

triangle = Mock()

**triangle.side[0]; returns(1)**

**triangle.side[1]; returns(3)**

**replay()**

assert_equals(4, perimeter(triangle))

verify()

**Monkeypatching**

PyMock 直接支持 monkeypatching 现有的类、属性和属性。这是 PyMock 和 pMock 之间的主要区别之一。这允许您的代码临时覆盖现有的包或属性，而无需显式注入依赖关系。Monkeypatching 使用 `override()` 函数完成，如下所示：

@use_pymock

def test_dirpaths(self):

root = 'path'

listed_directories = ['one', 'two']

expected_paths = [os.path.join(root, 'one'), os.path.join(root, 'two')]

override(os, 'listdir'); os.listdir(root); returns(listed_directories) replay()

assert_equals(expected_paths, dirpaths(root))

verify()

满足测试的定义是

def dirpatch(root):

return [os.path.join(root, x) for x in os.listdir(root)]

**用不同的方式表达相同的意思**

PyMock 支持第二种语法来定义期望。它更接近 pMock 的语法，并且受到类似的限制。它仅限于简单的函数调用，但在 monkeypatching 时更简洁。前面的测试变为：

@use_pymock

def test_dirpaths(self):

root = 'path'

listed_directories = ['one', 'two']

expected_paths = [os.path.join(root, 'one'), os.path.join(root, 'two')]

9810ch07.qxd 6/3/08 2:08 PM Page 215

第 7 章 **■** 测试驱动开发与替身

**215**

**override(os, 'listdir').expects(root).returns(listed_directories)**

replay()

assert_equals(expected_paths, dirpaths(root))

verify()

`override` 表达式现在完全指定了预期的调用。参数用 `expects()` 指定，返回值用 `returns()` 指定。

对模拟对象的调用使用 `method()` 函数指定：

def test_perimeter():

triangle = Mock()

**method(triangle, 'side').expects(0).returns(1)**

**method(triangle, 'side').expects(1).returns(3)**

replay()

assert_equals(4, perimeter(triangle))

verify()

此测试指定了此函数：

def perimeter(triangle):

return triangle.side(0) + triangle.side(1)

**使用 PyMock 实现**

使用 PyMock 的实现很大程度上反映了 pMock 的实现，但存在显著差异。Monkeypatching 消除了引入第二个变量来保存模拟对象的必要性。相反，模拟方法使用 `override()` 函数直接附加到实例。这导致了更简单的调用结构。

Monkeypatching 还允许测试就地模拟外部模块。在依赖关系预计永远不会改变的情况下，这会导致更简单的应用程序。模块被直接引用，而不是通过变量引用。4

测试将从 `from_urls()` 开始。这个方法最初不在头脑风暴的待办测试中。它是在过程中发现的，但它是一个很好的起点。它消除了对 `get_feeds_from_urls()` 和 `combine_feeds()` 的需求，因此这些待办测试被丢弃。`test_feed_entry_listing()` 与 `test_feed_listing_is_sorted()` 重复，因此也将被忽略。重复没有新见解的材料毫无意义，因此待办测试列表现在如下：

def _pending_test_new_main():

"""Hooking in new code to main"""

def _pending_test_from_urls():

"""Should retrieve feeds and add them to the aggregate"""

4\. 有些人可能会说，“而不是作为依赖关系注入”，但我们这里不是在处理 Java。

9810ch07.qxd 6/3/08 2:08 PM Page 216

**216**

第 7 章 **■** 测试驱动开发与替身

def _pending_test_get_feeds_from_urls():

"""Should get a feed for every URL"""

def _pending_test_combine_feeds():

"""Should combine feeds into a list of FeedEntries"""

def _pending_test_add_single_feed():

"""Should add a single feed to a set of feeds"""

def _pending_test_create_entry():

"""Create a feed item from a feed and a feed entry"""

def _pending_test_feed_listing_is_sorted():

"""Should sort the aggregate feed listing"""

def _pending_test_feed_entry_listing():

"""Should produce a correctly formatted listing from a feed entry"""

**测试：from_urls 和模拟外部模块**

从一开始，您就会大量使用 `override()`：

import feedparser

...

@use_pymock

def test_from_urls():

"""Should retrieve feeds and add them to the aggregate"""

urls = [dummy(), dummy()]

feeds = [dummy(), dummy()]

subject = RSReader()

#

override(feedparser, 'parse').expects(urls[0]).returns(feeds[0])

override(subject, 'add_single_feed').expects(feeds[0])

#

override(feedparser, 'parse').expects(urls[1]).returns(feeds[1])

override(subject, 'add_single_feed').expects(feeds[1])

#

replay()

subject.from_urls(urls)

verify()0

`dummy()` 调用创建哑元对象。它们是没有功能的替身，仅用作参数。实际上，从 `dummy()` 返回的对象是成熟的模拟对象——与从 `mock()` 返回的对象完全相同——但工厂方法向测试的读者明确了意图。

测试无法执行，但仅定义 `from_urls()` 是不够的。`override()` 函数验证了 `add_single_feed()` 的存在，因此它必须在测试运行之前定义：

9810ch07.qxd 6/3/08 2:08 PM Page 217

第 7 章 **■** 测试驱动开发与替身

**217**

def from_urls(self, feeds):

""""Combine a set of parsed feeds"""

def add_single_feed(self, feed):

"""Add a single parsed feed"""

测试现在引发了一个验证失败。满足测试的完整定义如下： def from_urls(self, feeds):

""""Combine a set of parsed feeds"""

**for f in feeds:**

**self.add_single_feed(f)**

def add_single_feed(self, feed):

"""Add a single parsed feed"""

测试运行，并成功。

**测试：定义 add_single_feed**

下一个测试描述了 `add_single_feed()`。方法 `add_single_feed()` 应该为调用者传入的订阅源中的每个条目调用一次 `create_entry()`。

@use_pymock

def test_add_single_feed():

"""Should create a new entry for each entry in the feed"""

reader = RSReader()

entries = [dummy(), dummy()]

feed = mock()

feed.entries; returns(entries)

override(reader, 'create_entry').expects(entries[0])

override(reader, 'create_entry').expects(entries[1])

replay()

reader.add_single_feed(feed)

verify()

测试无法执行，因为 `create_entry()` 尚未定义。这是一个最小定义：

def add_single_feed(self, feed):

"""Add a single parsed feed"""

**def create_entry(self, feed, entry):**

**"""Add a single entry"""**

测试现在因验证异常而失败。该方法定义如下： def add_single_feed(self, feed):

"""Add a single parsed feed"""

**for x in urls:**

**self.add_single_feed(feedparser.parse(x))**

9810ch07.qxd 6/3/08 2:08 PM Page 218

**218**

第 7 章 **■** 测试驱动开发与替身

def create_entry(self, feed, entry):

"""Add a single entry"""

测试现在通过。

**重构：将方法移动到新对象**

在 pMock 示例中，很明显这些方法属于它们自己的类。必须像第二个 `self` 一样传入的显式依赖关系不见了。Monkeypatching 绕过了注入依赖关系的需要，但正是这种依赖关系清楚地表明了这些方法属于哪里。5 权衡是生成的代码看起来更 Pythonic，更不陌生。

**重构：移动 add_single_feed**

将方法移动到另一个类突出了与愉快地使用 monkeypatching 相关的另一个区别。方法必须成对移动。一个方法被移动，monkeypatched 的方法被临时复制。我更喜欢从最后实现的方法开始。

测试变为：

from rsreader.app import AggregateFeed, RSReader

...

def test_add_single_feed():

"""Should create a new entry for each entry in the feed"""

**subject = AggregateFeed()**

entries = [dummy(), dummy()]

feed = mock()

feed.entries; returns(entries)

override(subject, 'create_entry').expects(feed, entries[0])

override(subject, 'create_entry').expects(feed, entries[1])

replay()

subject.add_single_feed(feed)

测试失败，因为 `AggregateFeed` 尚未创建。创建该类，然后测试失败，因为方法尚未定义。此时，我将移动方法 `add_single_feed()` 和 `create_entry()`。第一个是完整的方法，而第二个是存根。TDD 中的一个隐含目标是永远不要一次破坏多个测试。如果其他测试依赖于 `RSReader.create_entry()`，那么我会留下一个副本，并且只有在修改了这些测试之后才会移除它。

class RSReader(object):

"""The Application"""

def from_urls(self, urls):

"""Transform URLS into feeds"""

5\. 您可以将 `override()` 的使用限制在标准库模块（如 `os` 或 `sys`），但这在实践中似乎行不通——这个工具太诱人了。

9810ch07.qxd 6/3/08 2:08 PM Page 219

第 7 章 **■** 测试驱动开发与替身

**219**

for x in urls:

self.add_single_feed(feedparser.parse(x))

def add_single_feed(self, feed):

"""Add a single parsed feed"""

**class AggregateFeed(object):**

**"""Several parsed feeds combined"""**

**def add_single_feed(self, feed):**

**"""Add a single parsed feed"""**

**for e in feed.entries:**

**self.create_entry(feed, e)**

**def create_entry(self, feed, entry):**

**"""Add a single entry"""**

测试成功。

**重构：移动 from_urls()**

方法 `from_urls()` 属于类 `AggregateFeed`，因此您修改 `test_from_urls()` 以期望此更改：

@use_pymock

def test_from_urls():

"""Should retrieve feeds and add them to the aggregate"""

urls = [dummy(), dummy()]

feeds = [dummy(), dummy()]

**subject = AggregateFeed()**

#

override(feedparser, 'parse').expects(urls[0]).returns(feeds[0])

override(subject, 'add_single_feed').expects(feeds[0])

#

override(feedparser, 'parse').expects(urls[1]).returns(feeds[1])

override(subject, 'add_single_feed').expects(feeds[1])

#

replay()

subject.from_urls(urls)

verify()

测试失败，因此您将 `from_url()` 从 `RSReader` 移动到 `AggregateFeed`。不再有测试依赖于存根方法 `add_single_feed()`，因此您移除它： class RSReader(object):

"""The Application"""

9810ch07.qxd 6/3/08 2:08 PM Page 220

**220**

第 7 章 **■** 测试驱动开发与替身

class AggregateFeed(object):

"""Several parsed feeds combined"""

**def from_urls(self, urls):**

**"""Transform URLS into feeds"""**

**for x in urls:**

**self.add_single_feed(feedparser.parse(x))**

def add_single_feed(self, feed):

"""Add a single parsed feed"""

for e in feed.entries:

self.create_entry(feed, e)

def create_entry(self, feed, entry):

"""Add a single entry"""

测试成功。

**测试：create_entry() 和模拟类构造函数**

使用 pMock，有必要使用工厂来引入 `AggregateFeed.create_entry()` 与其生成的 `FeedEntry` 对象之间的关系。使用 PyMock，`FeedEntry` 的构造函数被直接模拟出来。

我可以争辩说，使用工厂通过显式捕获依赖关系可以产生更好的设计。我也可以争辩说，对于这个应用程序来说，这是矫枉过正。当类在多个地方被引用时，或者当需要引入第二种元素时，工厂可能是更好的选择。

import rsreader.application

...

@use_pymock

def test_create_entry():

"""Should create an entry and add it to the collection"""

subject = AggregateFeed()

(feed, entry) = (dummy(), dummy())

new_entry = dummy()

override(rsreader.application, 'FeedEntry')\

.expects(feed, entry)\

.returns(new_entry)

override(subject, 'add').expects(new_entry)

replay()

subject.create_entry(feed, entry)

verify()

测试无法运行，因为 `FeedEntry` 未定义。定义如下：

9810ch07.qxd 6/3/08 2:08 PM Page 221

第 7 章 **■** 测试驱动开发与替身

**221**

class FeedEntry(object):

"""Combines elements of a feed and a feed entry.

Allows multiple feeds to be aggregated without losing feed specific

information."""

测试在因错误失败之前又进行了一点。它现在抱怨 `add()` 未定义，因此您将其存根出来：

def create_entry(self, feed, entry):

"""Add a single entry"""

**def add(self, entry):**

**"""Add an entry"""**

测试现在因验证错误而失败。您完成 `create_entry()`： def create_entry(self, feed, entry):

"""Add a single entry"""

**self.add(FeedEntry(feed, entry))**

def add(self, entry):

"""Add an entry"""

使用此定义，测试成功。

**测试：定义 add 和 AggregateFeed.__init__**

这两个测试几乎与 pMock 完全相同，`add()` 实现之间只有细微的差别。我将在此处仅总结它们：

**from sets import Set**

from nose.tools import *

from pymock import mock, override, replay, returns, verify, use_pymock **from rsreader.application import AggregateFeed, FeedEntry, RSReader**

...

@use_pymock

def test_add():

"""Add an a feed entry to the aggregate"""

**entry = mock()**

subject = AggregateFeed()

subject.add(entry)

assert_equals(Set([entry]), subject.entries)

def test_entries_is_always_defined():

"""The entries set should always be defined"""

assert_equals(Set(), AggregateFeed().entries)

9810ch07.qxd 6/3/08 2:08 PM Page 222

**222**

第 7 章 **■** 测试驱动开发与替身

满足这些测试的代码如下：

**from sets import Set**

...

**def __init__(self):**

**self.entries = Set()**

...

def add(self, entry):

"""Add to the set of entries"""

**self.entries.add(entry)**

有了这些定义，测试再次成功运行完成。

**测试：定义 FeedEntry.__init__**

`FeedEntry` 的构造已被模拟出来，但 `FeedEntry` 构造函数尚不存在。使用 pMock，无法模拟 `__init__()`，因此构造函数是一个类方法。使用 PyMock，您可以直接模拟 `__init__()`：

def test_feed_entry_constructor():

"""Verify settings extracted from feed and entry"""

subject = FeedEntry(xkcd_feed, xkcd_items[0])

assert_equals(xkcd_items[0]['date'], subject.date)

assert_equals(xkcd_items[0]['title'], subject.title)

assert_equals(xkcd_feed['feed']['title'], subject.feed_title)

测试失败，因此您按如下方式重新定义 `__init__`：

def __init__(self, feed, entry):

self.date = entry['date']

self.feed_title = feed['feed']['title']

self.title = entry['title']

测试现在成功。

**测试：定义 listing**

下一个测试确保订阅源条目列表格式正确： def test_feed_entry_listing():

"""Should produce a correctly formatted listing form a feed item"""

subject = FeedEntry(xkcd_feed, xkcd_items[0])

assert_equals(xkcd_listings[0], subject.listing())

测试失败。生成正确列表的代码如下： def listing(self):

return "%s: %s: %s" % (self.date, self.feed_title, self.title) 测试成功。

9810ch07.qxd 6/3/08 2:08 PM Page 223

第 7 章 **■** 测试驱动开发与替身

**223**

**测试：entry_listings 应该被排序**

下一组测试实现打印。第一个测试以及由此产生的连锁变化与 pMock 示例中的几乎相同。这些测试如下： from rsreader.application import AggregateFeed, FeedEntry, FeedWriter, RSReader

...

def test_feed_entry_constructor():

"""Verify settings extracted from feed and entry"""

subject = FeedEntry(xkcd_feed, xkcd_items[0])

assert_equals(xkcd_items[0]['date'], subject.date)

**assert_equals(xkcd_items[0]['date_parsed'], subject.date_parsed)**

assert_equals(xkcd_items[0]['title'], subject.title)

assert_equals(xkcd_feed['feed']['title'], subject.feed_title)

...

**def test_aggregate_feed_listing_should_be_sorted():**

**"""Should produce a sorted listing of feed entries."""**

**unsorted_entries = [FeedEntry(xkcd_feed, xkcd_items[1]),**

**FeedEntry(xkcd_feed, xkcd_items[0])]**

**aggregate_feed = AggregateFeed()**

**aggregate_feed.entries = unsorted_entries**

**assert_equals(xkcd_output, FeedWriter().entry_listings(aggregate_feed))** 对测试数据进行了以下更改：

xkcd_items = [{'date': "Wed, 05 Dec 2007 05:00:00 -0000",

**'date_parsed': mktime(2007, 12, 5, 5, 0, 0, 2, None),**

'title': "Python"},

{'date': "Mon, 03 Dec 2007 05:00:00 -0000",

**'date_parsed': mktime(2007, 12, 3, 5, 0, 0, 2, None),**

'title': "Far Away"}]

与前面的测试同步进行的更改和添加如下： class FeedEntry(object):

"""Combines elements of a feed and a feed entry.

Allows multiple feeds to be aggregated without losing feed specific

information."""

def __init__(self, feed, entry):

self.date = entry['date']

**self.date_parsed = entry['date_parsed']**

self.feed_title = feed['feed']['title']

self.title = entry['title']

9810ch07.qxd 6/3/08 2:08 PM Page 224

**224**

第 7 章 **■** 测试驱动开发与替身

def listing(self):

return "%s: %s: %s" % (self.date, self.feed_title, self.title) **class FeedWriter(object):**

**"""Prints an aggregate feed"""**

**def entry_listings(self, aggregate_feed):**

**"""Produce a sorted listing of an aggregate feed"""**

**sorted_entries = sorted(aggregate_feed.entries,**

**key=lambda x: x.date_parsed,**

**reverse=True)**

**return os.linesep.join([x.listing() for x in sorted_entries])**

一旦这些更改完成，测试就成功了。

**测试：定义 print_entry_listings**

使用 pMock，打印是通过 `sys.stdout` 的本地副本执行的，该副本保存在 `FeedWriter.stdout` 中。这个实例变量被替换为一个模拟对象。PyMock 可以轻松地就地模拟该方法。

def test_print_agg_feed_listing_is_printed():

"""Should print listing of feed entries"""

unsorted_entries = [FeedEntry(xkcd_feed, xkcd_items[1]),

FeedEntry(xkcd_feed, xkcd_items[0])]

aggregate_feed = AggregateFeed()

aggregate_feed.entries = unsorted_entries

**override(sys.stdout, 'write').expects(xkcd_output + os.linesep)**

replay()

FeedWriter().print_entry_listings(aggregate_feed)

verify()

测试失败。它报告 `This object can't be modified`。有些对象 Python 无法进行 monkeypatch。因此，对象本身必须被模拟：

@use_pymock

def test_print_entry_listing():

"""Should print listing of feed entries"""

unsorted_entries = [FeedEntry(xkcd_feed, xkcd_items[1]),

FeedEntry(xkcd_feed, xkcd_items[0])]

aggregate_feed = AggregateFeed()

aggregate_feed.entries = unsorted_entries

**override(sys, 'stdout')**

**method(sys.stdout, 'write').expects(xkcd_output + os.linesep)**

replay()

FeedWriter().print_entry_listings(aggregate_feed)

verify()

9810ch07.qxd 6/3/08 2:08 PM Page 225

第 7 章 **■** 测试驱动开发与替身

**225**

测试失败，因为该方法尚未定义。方法声明如下： def print_entry_listings(self, aggregate_feed):

"""Print an entry_listing to sys.stdout"""

测试现在以期望的方式失败。该方法的完整定义如下： def print_entry_listings(self, aggregate_feed):

"""Print an entry_listing to sys.stdout"""

**sys.stdout.write(self.entry_listings(aggregate_feed) + os.linesep)** 测试成功，但该方法尚未完成。

**测试：print_entry_listings 在空订阅源时不应执行任何操作**

按照定义，当 `AggregateFeed` 为空时，该方法将打印 `os.linesep`。它应该什么都不打印。此测试表达了该要求：

def test_print_entry_listing_does_nothing_with_an_empty_aggregate():

"""Ensure that nothing is printed with an empty aggregate"""

empty_aggregate_feed = AggregateFeed()

**override(sys, 'stdout')**

replay()

FeedWriter().print_entry_listings(empty_aggregate_feed)

verify()

此测试使用了否定断言。在 `sys.stdout` 的模拟对象上没有定义任何操作，确保如果对其执行任何操作，将会出现错误。按照当前定义，`print_entry_listing()` 总是将 `os.linesep` 写入 `sys.stdout`，因此测试失败。被测试对象被重新定义如下：

def print_entry_listings(self, aggregate_feed):

"""Print an entry_listing to sys.stdout"""

**if not aggregate_feed.is_empty():**

entry_listings = self.entry_listings(aggregate_feed)

sys.stdout.write(entry_listings + os.linesep)

两个 `print_entry_listings()` 测试现在都失败，因为方法 `AggregateFeed.is_empty()` 不存在，因此您按如下方式定义该方法：

class AggregateFeed(object):

"""Several parsed feeds combined"""

def __init__(self):

"""Define factory"""

self.entries = Set()

**def is_empty(self):**

**"""True if empty, False otherwise"""**

**return not self.entries**

9810ch07.qxd 6/3/08 2:08 PM Page 226

**226**

第 7 章 **■** 测试驱动开发与替身

测试现在通过，但它们存在问题。

**测试：is_empty 和未经证实的测试**

`is_empty()` 方法仅被间接测试。如果它被破坏，故障将通过前两个测试间接显示出来。故障应该直接显示，因此需要直接测试它：

def test_is_empty():

"""Ensure that is_empty reports emptiness as expected"""

empty_aggregate_feed = AggregateFeed()

non_empty_aggregate_feed = AggregateFeed()

non_empty_aggregate_feed.add("foo")

assert empty_aggregate_feed.is_empty() is True

assert non_empty_aggregate_feed.is_empty() is False

测试成功，这是一个问题。尚未证明此测试会失败。有两种方法可以解决这个问题。一种是倒退几步，模拟出 `is_empty()`，然后慢慢构建测试。另一种方法是破坏 `is_empty()`，并验证测试是否破坏。您通过将返回值更改为 `None`，运行测试，验证它失败，将其更改为 `True`，运行测试，验证它再次失败，然后放回真正的实现。

当使用自动重构，特别是方法或类提取时，有时需要第二种方法。新创建的方法和类没有任何直接测试，因此必须从头开始创建这些测试。您通常必须通过破坏新重构的代码然后恢复它来验证测试是否失败。

**测试：new_main，将所有内容连接起来**

`new_main()` 的测试与 pMock 示例完全类似。它验证第一个参数被剥离，并且对 `AggregateFeed` 和 `FeedWriter` 对象进行了适当的调用。

@use_pymock

def test_new_main():

"""Hook components together"""

args = ["unused_program_name", "u1"]

subject = RSReader()

subject.aggregate_feed = mock()

subject.feed_writer = mock()

method(subject.aggregate_feed, 'from_urls').expects(["u1"]) method(subject.feed_writer, 'print_entry_listings').\

expects(subject.aggregate_feed)

replay()

subject.new_main(args)

verify()

9810ch07.qxd 6/3/08 2:08 PM Page 227

第 7 章 **■** 测试驱动开发与替身

**227**

测试失败。满足测试的方法如下：

def new_main(self, argv):

"""Read argument lists and coordinate aggregates"""

self.aggregate_feed.from_urls(argv[1:])

self.feed_writer.print_entry_listings(self.aggregate_feed)

测试成功。

**测试：RSReader 初始化**

还有一个测试。新的 `main()` 方法依赖于两个聚合对象。这些依赖关系必须被初始化并验证。测试如下： def test_rsreader_dependency_initialization():

"""Ensure that dependencies are correctly initialized"""

assert isinstance(RSReader().aggregate_feed, AggregateFeed)

assert isinstance(RSReader().feed_writer, FeedWriter)

测试失败。满足测试的方法如下：

class RSReader(object):

"""The Application"""

def __init__(self):

self.aggregate_feed = AggregateFeed()

self.feed_writer = FeedWriter()

测试成功。

**收尾：激活新功能**

新的 `main()` 函数完成了。整个新应用程序已与现有代码并行连接。现在是激活它的时候了。旧的 `test_main()` 不再需要。它被移除，并且 `test_new_main()` 被重命名为 `test_main()`。这是新的测试：

@use_pymock

def test_main():

"""Hook components together"""

args = ["unused_program_name", "u1"]

subject = RSReader()

subject.aggregate_feed = mock()

subject.feed_writer = mock()

method(subject.aggregate_feed, 'from_urls').expects(["u1"]) method(subject.feed_writer, 'print_entry_listings').\

expects(subject.aggregate_feed)

replay()

subject.main(args)

verify()

9810ch07.qxd 6/3/08 2:08 PM Page 228

**228**

第 7 章 **■** 测试驱动开发与替身

测试失败。旧的 `main()` 方法被移除，并且 `new_main()` 被重命名为 `main()`： def main(self, argv):

"""Read argument lists and coordinate aggregates"""

self.aggregate_feed.from_urls(argv[1:])

self.feed_writer.print_entry_listings(self.aggregate_feed)

至此，PyMock 应用程序完成。6

**其他 pMock 和 PyMock 特性**

pMock 和 PyMock 有许多此处未涉及的特性。最值得注意的是异常模拟和回放限制。PyMock 还支持 setter 模拟和生成器模拟。

**使用 pMock 引发异常**

pMock 在 `will` 子句中使用 `raise_exception(exc)` 函数来声明该方法在回放时引发异常：

def test_raising_exception():

"""Raise an exception"""

m = Mock()

**m.expects(once()).whoops().will(raise_exception(Exception()))**

assert_raises(Exception, m.whoops)

m.verify()

**使用 PyMock 引发异常**

PyMock 的等价物是 `raises(exc)` 方法和函数：

@use_pymock

def test_raising_exception():

"""Raise an exception"""

m = mock()

**method(m, 'whoops').expects().raises(Exception())**

replay()

assert_raises(Exception, m.whoops)

verify()

使用直接记录接口，同一个测试将是：

@use_pymock

def test_raising_exception():

"""Raise an exception"""

6\. 去休息一下。给自己拿杯啤酒。给某人写封信。给你的朋友打电话。你应得的。你挺过了那段艰难时期。几页后我也会这样做。我会赶上你的。

9810ch07.qxd 6/3/08 2:08 PM Page 229

第 7 章 **■** 测试驱动开发与替身

**229**

m = mock()

**m.whoops(); raises(Exception())**

replay()

assert_raises(Exception, m.whoops)

verify()

**使用 pMock 的回放计数**

pMock 识别三种不同的调用策略：`once()`、`at_least_once()` 和 `never()`。所有都在 `expects` 子句中使用。

**使用 PyMock 的回放计数**

PyMock 识别以下回放计数：`once()`（默认）、`one_or_more()`、`zero_or_more()`、`set_count(int)` 和 `at_least(int)`。只有最后两个需要解释。

调用 `set_count()` 指定预期的精确回放次数，调用 `at_least()` 指定预期的最小回放次数。

**使用 PyMock 模拟属性设置器**

PyMock 使用原始记录风格和声明式风格来模拟属性的获取和设置。以下是三个不同的 setter 表达式：

@use_pymock

def test_setting_attributes():

"""Set attributes"""

m = mock()

**m.f = 1**

**m.f = 2; raises(Exception())**

**set_attr(m, 'f', 3).once()**

replay()

m.f = 1

try:

m.f = 2

except Exception:

pass

m.f = 3

verify()

以下是两个 getter 表达式：

@use_pymock

def test_getting_attributes():

"""Get attributes"""

m = mock()

**m.g; returns(1)**

**get_attr(m, 'h').returns(2)**

replay()

9810ch07.qxd 6/3/08 2:08 PM Page 230

**230**

第 7 章 **■** 测试驱动开发与替身

assert_equals(m.g == 1)

assert_equals(m.h == 2)

verify()

**使用 PyMock 模拟生成器**

使用 PyMock，生成器最清晰地使用声明式风格进行模拟：

@use_pymock

def testGeneratesWithRaisedTermination(self):

m = mock()

**method(m, 'f').expects().generates(1, 2)**

replay()

g = m.f()

assert_equals(1, g.next())

assert_equals(2, g.next())

assert_raises(StopIteration, g.next)

您使用 `ending` 关键字指定一个终止异常：

@use_pymock

def testGeneratesWithRaisedTermination(self):

m = mock()

**method(m, 'f').expects().generates(1, 2, ending=StopMe())**

replay()

g = m.f()

assert_equals(1, g.next())

assert_equals(2, g.next())

assert_raises(StopMe, g.next)

如果您使用记录模式，第一个示例将是

generator(m.f(), [1, 2])

对于第二个示例，等效行将是

generator(m.f(), [1, 2], StopMe())

**将 PyMock 与 unittest 一起使用**

PyMock 定义了一个名为 `PyMockTestCase` 的 `unittest.TestCase` 子类。通过继承它，所有测试方法都会自动配置为使用 PyMock。有一个警告。`PyMockTestCase` 使用 `setUp()` 和 `tearDown()` 来配置模拟机制并恢复 monkeypatch。如果您定义了自己的 `setUp()` 或 `tearDown()` 方法，那么它们必须使用 `super` 来调用父类中的相应方法。

9810ch07.qxd 6/3/08 2:08 PM Page 231

第 7 章 **■** 测试驱动开发与替身

**231**

**总结**

在本章中，我引导您完成了几个 TDD 示例，详细演示了如何使用模拟对象。在整个章节中，展示了示例重构并进行了简要讨论。在此过程中，我简要介绍了 Pydev 中可用的自动重构工具。

本章的主要焦点是通过*替身*实现代码隔离。替身是替换应用程序对象的测试对象。替身，有时称为*测试替身*，有四种不同的风格。按复杂程度递增的顺序，它们是*哑元*、*存根*、*模拟对象*和*伪造对象*。

介绍了两个模拟对象包。它们反映了两种不同的思想流派。一种侧重于限制功能以改进设计，另一种侧重于测试的简便性。pMock 反映了第一种思想流派，PyMock 反映了第二种。

pMock 模仿了 Java 的 jMock 库。它使用*DSL* 来声明期望。PyMock 模仿了 Java 的 EasyMock 库，尽管它已经获得了一些 jMock 的特性。它使用记录-回放模型。通过执行调用来指定调用，然后将模拟对象切换到回放模式。

我通过使用每个包构建相同的示例来比较这两个包。结果明显不同，反映了每个包的能力和限制。这强调了 TDD 和模拟对象是设计工具。

在此过程中引入的一种技术是*monkeypatching*。Monkeypatch 替换现有对象的一部分以改变该部分的行为。我在本章的后半部分广泛演示了使用 PyMock 的 `override()` 函数的这种技术。

使用 TDD 可以带来更高的测试覆盖率，但很容易倒退。程序员往往是乐观主义者（如果不是，你会发疯的），所以他们倾向于高估测试覆盖率。

下一章将考察测量测试覆盖率的工具，以及如何在开发环境中部署它们。

如果多个人处理一个代码库，一致的风格也很重要。下一章还将研究如何通过 Subversion 预提交触发器来强制执行这些风格指南。总的来说，开发人员希望获得高测试覆盖率和一致的风格，但如果没有反馈，即使是最勤奋的人，错误也会潜入他们的工作中。自动化可以提供大部分这种反馈。

9810ch07.qxd 6/3/08 2:08 PM Page 232

9810ch08.qxd 6/3/08 2:12 PM Page 233

第 8 章

每个人都需要反馈

**开**发人员想要编写好的代码。然而，他们的代码往往比他们自己认为的要差。他们认为自己的测试覆盖了更多的情况，他们认为更多的代码被实际执行了。他们倾向于认为自己比实际更了解代码，并且认为自己产生的错误比实际更少。

这是因为程序员大体上是健康的乐观主义者。他们必须如此。真正理解即使是简单程序中的所有细节也需要多年的学习和经验，因此他们忽略了大部分细节。1

这并不是某种奇怪的、异常的行为。心理学研究一次又一次地表明，正常、快乐的人认为自己拥有的控制权比实际更多。抑郁的人似乎对他们对情况的控制有绝对准确的看法。这是否使他们成为更好的程序员？可能不会。抑郁的人往往创造力较低，并且他们很难激励自己。总的来说，做一个健康且功能正常的人更好，即使这会导致客观上不合理的乐观主义。

然而，一个有经验的程序员往往倾向于愤世嫉俗。经验有望带来对自己缺点和不足的理解。没有必要征服你的缺点，但有必要看到它们并与它们共事。第一步是获得反馈以理解这些缺陷是什么。一个故事可以说明这一点。

多年前，我有一个亲爱的女朋友。她是我见过的最聪明的人之一。她即将完成她在计算分子病毒学方面的博士学位。（之后，她去了兽医学院。）

她的实验室里有一个问题。生物化学家到处给东西贴标签——离心管、试管、烧杯、Eppendorf 管等等。在实验室里做任何事情都需要一支 Sharpie——一种不可磨灭的记号笔。而她实验室里的某个人正在偷所有的 Sharpie。

每当她需要一支时，她都得去寻找记号笔，这拖延了她的实验室工作，也打断了她的思路。

她不停地向任何愿意听的人抱怨那个偷走实验室所有 Sharpie 的不体贴的小偷。她喜欢发泄这件事。她也搞不清楚是谁，这使得事情更加神秘。

1\. 我最喜欢的系统管理员面试问题之一是“描述当你输入 [telnet www.google.com](http://www.google.com.%E2%80%9D) 时会发生什么。”无论一个人回答得多深入，你总是可以问更详细的问题。

**233**

9810ch08.qxd 6/3/08 2:12 PM Page 234

**234**

第 8 章 **■** 每个人都需要反馈

一天晚上，她打开卧室里的一个书桌抽屉，扔了一支笔进去。与大多数日子不同，她低头看了看抽屉。她大笑起来，并把我叫过去看。里面装满了 Sharpie。几十支，甚至几百支。

她就是那个 Sharpie 小偷。每天她离开实验室时，裤子里都带着两三支 Sharpie。每天她回到家，心不在焉地打开抽屉，把 Sharpie 扔进去，然后关上。（她的组织本能令人难以置信。）她从未注意到自己做了这件事。有了这个发现，Sharpie 不再从实验室消失了。

这个故事的寓意是反馈极其重要。没有适当的反馈，她可能永远不会意识到自己才是实验室问题的根源。没有反馈，你常常看不到自己的缺点。

开发人员需要什么反馈？嗯，开发人员有自己的 Sharpie 抽屉。每个人都有自己的易犯错误。我在句号后双倍空格，并且必须返回我的文档将它们删除。我的编辑很欣赏这一点。我还倾向于编写过于复杂和通用的代码。我必须力求简单。我难以选择合适的名称，并且我的注释往往不够深入。我倾向于要么过于迂腐，要么不够迂腐。有时我会条件反射地使用制表符，并且我的行往往远远超过 80 个字符。我倾向于遗漏简单的错误检查，并且我太喜欢模拟对象了。我必须留意这些事情。拥有有助于防止这些情况发生的工具、流程和环境是很好的。

本章考察了几个质量度量。有些是定量的，有些是定性的。在定性度量中包括编码标准。

从根本上说，开发有两种反馈。它们是社会性的和环境性的。*社会反馈*包括通过代码审查等程序进行的结构化批评，以及包括人际沟通模式和文档习惯在内的文化规范。奖励也是一种明确的社会反馈，我将稍微谈谈它们。

*环境反馈*涵盖了技术设备。您的项目工具应在社会反馈失效的地方为您提供反馈。它可以对小事产生精确、集中和即时的反馈：

• IDE 和编译器让您知道代码何时在语法上被破坏。

• 源代码仓库可以检查格式错误的代码并拒绝接受提交。

• 构建系统可以在条件不满足时使构建失败，我已在前面章节中结合单元测试演示了这一点。

所有这些都非常重要，因为它影响软件质量。软件质量关乎在减少错误的同时，使剩余的错误易于发现。换句话说，它关乎使软件易于维护而不会引入新错误。

关于开发人员所犯错误类型已有大量研究。不同的研究报告了不同的结果，很难达成一致的共识。一些人认为在这方面产生的硬数据非常可疑。许多努力都集中在分类错误及其相对频率上，并且已经揭示了一些普遍的主题。

大多数错误的范围似乎是有限的。许多错误超出了构造领域。大多数是程序员的错，其中很多是打字错误和拼写错误。

9810ch08.qxd 6/3/08 2:12 PM Page 235

第 8 章 **■** 每个人都需要反馈

**235**

一个反复出现的主题是未能理解问题领域和软件本身的设计。令人高兴的是，大多数错误似乎很容易修复。

研究之间量化结果差异的一个合理解释是，不同的环境，无论是社会性的还是技术性的，都会导致不同的错误。其中的个体可能也有贡献，因此基于组织的经验进行构建很重要。

我怀疑收集每个用户和每个组的信息以构建有针对性的缺陷配置文件是一个值得研究或商业化的领域。

有一些实践可以使错误易于发现。首先是广泛的测试套件，我已在前面章节中讨论过。测试提供反馈，但关于这些测试质量的进一步反馈将在本文中探讨。

简单设计，一个核心的敏捷实践，侧重于只构建允许程序满足用户需求的最小功能。有一些度量可以成功地捕获和量化程序复杂性的各个方面。

编写清晰的代码有助于定位错误。清晰的代码是以被阅读为目的而编写的。2 它侧重于向用户传达意图，计算机是次要的考虑因素。各种工具协助编写清晰的代码。它们检查是否符合编码标准和风格的一致性。

风格一致性是易于阅读的代码的标志之一。在这样的代码中，名称选择得当，并且以反映底层系统隐喻的方式选择。这些名称及其所体现的选择在整个代码库中传播。排版惯例在整个代码中保持一致，块在相同情况下以相同方式缩进，空格以相同方式添加或省略，等等。这些选择以简单且自洽的方式做出。

虽然工具可以在这些实践的某些方面提供帮助，但人眼和程序性或文化性实践通常是帮助实现这些目标的最佳方式。工具的问题在于确定这些实践的哪些方面可以被衡量。

**测量软件质量**

测量给您反馈。定量测量给出精确的数字来表征一个属性，而定性测量描述您正在研究的主题的一般属性。它们告诉您有什么，但不告诉您有多少。

定量测量具有吸引力，因为它们通常可以自动化。它们告诉您特定属性的精确值，但它们的特异性限制了它们的效用。结果可以以图形方式呈现，这使它们成为管理层的最爱。（有些人会爱上任何可以放入电子表格的东西。）它们有时会招致滥用，并且在错误的人手中，即使有值得讨论的点，也会使讨论变得毫无意义。

定性测量则模糊得多，但它们通常可以带来更深刻的见解。它们是诸如“代码很烂”或“风格很糟糕”之类的判断。它们对思想的限制较少，并且对它们的思考常常会引发对定量测量的想法。定性测量不适合自动化，因此那些偏爱自动化的人常常忽视它们。

2\. 正如 Tom Welsh（我的编辑）所说，“事实上，你的代码越成功，它被阅读的次数就越多——而且被更多的人阅读。”

9810ch08.qxd 6/3/08 2:12 PM Page 236

**236**

第 8 章 **■** 每个人都需要反馈

**测量**

对于任何测量，第一个问题是“我们试图测量什么？”有几个因素描述了测量：

有*属性*和*仪器*。潜在的现象可以通过可测量的属性来表征。确定这些属性，并决定测量的仪器。

仪器的结果必须被*报告*。必须决定存储和呈现的方式。它们可以被转储到数据库中并进行分析，或者它们可以被输出到 `sys.stderr`。呈现方式不必花哨，只需有效即可。

通常您测量是为了*影响改变*。所选的测量是否提供了有效的反馈？代码复杂度的测量是否导致了更简单的代码？测试覆盖率的测量是否导致了更好的测试覆盖率？它是否告诉您低质量代码位于何处？

测量通常有*副作用*。您的程序员现在是否在竞争看谁能获得最高的圈复杂度？程序员是否只是添加测试来增加覆盖率，而不是真正测试代码？这是否会导致该测量在识别低质量代码方面失去效力？

在开始测量之前，有一些基本问题需要理解其答案：

*测量的目的是什么*？您试图完成什么？这是为您自己使用，还是旨在改变每个人编码的方式？如果测量是为您自己使用，那么方差可能很高，并且该技术不需要太多理由；您可以马虎一些。如果测量旨在改变每个人编码的方式，那么您需要选择一个被充分理解的度量，并且您需要以一致的方式进行，因为您需要证明您的选择。

*范围是什么*？这个测量将被多广泛地使用？应用得越广泛，它可能产生的影响就越大，无论是通过积极的控制效果还是意想不到的副作用。

*正在测量什么属性*？关于正在测量什么的不精确想法很可能会产生不精确的结果。

*单位是什么*？除非您理解单位，否则您无法确定它与其他可量化值的关系。用英尺测量阿米巴原虫几乎毫无用处。用埃测量大象毫无意义（尽管它确实提出了一个有趣的问题：大象从哪里开始，到哪里结束）。

*属性的变异性如何*？除非您理解测量的变异性，否则您无法确定您的测量有多准确。

*测量仪器是什么*？不要用千分尺测量大象。不要用码尺测量阿米巴原虫。不要用代码行数测量程序复杂度。（也不要用浴室秤称大象。它会坏的。）

9810ch08.qxd 6/3/08 2:12 PM Page 237

第 8 章 **■** 每个人都需要反馈

**237**

*仪器的单位是什么*？这与前一个问题相关。仪器的单位必须与属性的单位兼容。

*读数的变异性如何*？大多数仪器是不完美的。它们有误差。网络问题会导致远程探针的采样问题。统计剖析器只能给出近似的使用报告。

*测量和属性如何交互*？通过建立 HTTP 连接从 Web 服务器检索页面计数会增加点击数。对于小型、低流量的网站，这可能是一个问题。通过执行来测量代码覆盖率会影响测试运行的速度。在检查覆盖率时，时序测试可能会表现出失败。

*可预见的副作用是什么*？页面点击量是否被人为夸大？时序测试是否神秘地失败？报告圈复杂度是否会导致代码混淆竞赛？报告代码覆盖率是否会导致代码覆盖率提高？您是否会因为侵犯老板的领地而被解雇？

**定量测量：橱窗里的小狗多少钱？**

有一些您可能已经接触过的常见定量测量。这些包括：

• 测试覆盖率

• 源代码行数（SLOC）

• 圈复杂度

• 变更率

• 记录的缺陷率

• 开发速度

我们将详细考察其中的三个：覆盖率、圈复杂度和开发速度。

**代码覆盖率**

代码覆盖率是一系列测量。有许多不同类型的代码覆盖率。Cem Kaner 在他的论文“Software Negligence and Testing Coverage”[(www.kaner.com/coverage.htm](http://www.kaner.com/coverage.htm)) 中涵盖了 101 种。100% 的语句覆盖率意味着程序中的所有语句都已被执行。这并不是说所有表达式都已被执行。这也不等同于说所有分支都已被执行。一个 `if-then-else` 语句即使只遍历了 `else` 块，也被认为是已执行。

9810ch08.qxd 6/3/08 2:12 PM Page 238

**238**

第 8 章 **■** 每个人都需要反馈

100% 的分支覆盖率意味着每个语句的每个分支都已被执行。在一个 `if-then-else` 语句中，`then` 块和 `else` 块都已被遍历。分支覆盖率是一个更强的指标，但它仍然不能保证所有表达式都已被评估。在某些定义中，即使第二个操作数从未被评估，短路逻辑运算符也被认为是已执行。

分支覆盖率在几个方面具有吸引力。它易于计数。在许多语言中，跟踪机制可用于获取此数字。它是明确的。当您说 70% 的语句已被执行时，几乎不需要进一步解释。易于解释是其吸引力的一部分。任何人都可以立刻理解它。

这些因素使得分支覆盖率具有诱惑力。有一种将其视为目标的诱惑，但它不是。它只是一个工具，并且像任何其他工具一样，它有局限性。

分支覆盖率对数据流一无所知。它不会告诉您变量从未被初始化，返回的是常量而不是您的代码花费数小时计算的值，或者每次进入循环时不变的值被重写。

100% 的分支覆盖率只覆盖那些已编写的分支，因此它不涵盖遗漏之过。必要的但未编写的代码对此指标是不可见的。根据一项调查研究，这些类型的错误占所有错误的 22% 到 54%。3

弱测试可能命中所有语句，但它们不会非常用力地命中它们。测试不会执行条件子句中的每个谓词。循环只执行一次，并且许多错误直到它们被执行多次才会出现。默认值被修改，新值泄漏到后续调用中，但测试框架每次都会清除它们。

模拟对象会短路方法之间的交互。在 Python 中，它们允许完全隔离，因此可能永远不会调用真正的函数。尽管语句已被执行，但它并未使用真实数据执行。

分支覆盖率不会报告需要一段时间才能显现的错误。它不会捕获环境交互。表驱动代码对于分支覆盖率工具来说是难以理解的，这些工具会错过所有嵌入的逻辑。它们会错过任何在数据而不是代码中完成工作的地方，并且分支覆盖率完全错过了中断和信号处理程序之间的交互。

有这么多问题，为什么还要使用分支覆盖率？因为它能产生有用的信息；但您必须意识到这些信息的局限性。如果您的测试覆盖率低，那么您可能有问题。您应该查看测试覆盖率缺失的地方，然后决定是否应该解决它。如果是经过良好调试且很少更改的旧代码，那么可能不值得将精力集中在那里。如果是在缺陷率高或变更率高的代码中，那么可能值得将测试工作集中在那里。

什么构成低测试覆盖率？低于 85% 是一个被广泛提及的数字，但似乎很少有学术依据。它可能是一个数字，某人在某个时候从帽子里挑出来的，然后一直被引用，就像一个都市传说。

您的代码的分支语句覆盖率是多少？除非您正在测量它，否则您可能高估了它。通常，单元测试只覆盖系统中 50% 到 60% 的代码。您可能可以查看我的代码并对其覆盖率有所感觉，但当您查看自己的代码时，您的估计会过高。人们倾向于对自己的弱点有盲点。第一次连接本章后面描述的工具之一时，很可能会有一刻的震惊。

3. Brian Marick, “Faults of Omission,” *Software Testing and Quality Engineering Magazine* (January,

[2000), www.testing.com/writings/omissions.pdf.](http://www.testing.com/writings/omissions.pdf)

9810ch08.qxd 6/3/08 2:12 PM Page 239

第 8 章 **■** 每个人都需要反馈

**239**

有些人对测量有反感。这真的没有借口。当您有可用的工具时拒绝测量意味着您故意无知，但有理由谨慎行事。测量有激励作用，这些作用可能是好的也可能是坏的。人们倾向于优化任何他们被评判的东西。人们喜欢看起来忙碌和高效，因此要小心地测量和报告。

**复杂度测量**

与代码覆盖率测量一样，有许多不同类型的复杂度测量。我们稍后将连接的示例称为圈复杂度，或 McCabe 复杂度，由 Thomas McCabe 于 1976 年开发。该度量几乎是该论文更大成就（定义什么是“非结构化程序”）的副产品。它通过检查程序的控制流图来确定每个函数或每个成员的复杂度。

控制流图以图形方式表示执行如何通过程序传递。在这些图中，不影响执行路径的语句被忽略。只有那些涉及决策点的语句被包括在内。以下程序的控制流图如图 8-1 所示。

def foo(x):

while x > 5:

if x < 2:

print "a"

else:

print "b"

圈复杂度算法添加了一条从程序结束到开始的链接。这在图 8-1 中以虚线显示。

用严格的数学术语来说，圈复杂度是跨越控制流图所需的最小线性独立路径数。当可以使用这些部分路径的组合来描述通过图的每条可能路径时，一组部分路径就跨越了一个图。跨越此图的一组路径如图 8-2 所示。通过此图的每条路径都可以通过组合这五个图来描述。

定义的下一个部分是*线性独立性*。如果您上过线性代数课，这应该很熟悉。如果无法同时以它们相互抵消的方式组合所有路径，则通过图的路径是线性独立的。

想象一下，当您沿着一个部分图行走时，您正在掉落面包屑。然后您尝试走连接到这个图的另一条路径，并且您继续这样做，直到您走过了所有部分路径。如果您可以捡起所有掉落的 breadcrumbs，那么您的路径就不是线性独立的。

![Image 139](img/index-264_1.jpg)

![Image 140](img/index-264_2.jpg)

![Image 141](img/index-264_3.png)

![Image 142](img/index-264_4.jpg)

![Image 143](img/index-264_5.jpg)

![Image 144](img/index-264_6.jpg)

![Image 145](img/index-264_7.jpg)

![Image 146](img/index-264_8.png)

![Image 147](img/index-264_9.png)

![Image 148](img/index-264_10.png)

![Image 149](img/index-264_11.jpg)

![Image 150](img/index-264_12.png)

![Image 151](img/index-264_13.jpg)

![Image 152](img/index-264_14.png)

![Image 153](img/index-264_15.jpg)

![Image 154](img/index-264_16.jpg)

![Image 155](img/index-264_17.png)

![Image 156](img/index-264_18.jpg)

![Image 157](img/index-264_19.jpg)

![Image 158](img/index-264_20.jpg)

![Image 159](img/index-264_21.jpg)

![Image 160](img/index-264_22.png)

![Image 161](img/index-264_23.png)

![Image 162](img/index-264_24.png)

![Image 163](img/index-264_25.jpg)

![Image 164](img/index-264_26.png)

![Image 165](img/index-264_27.jpg)

![Image 166](img/index-264_28.png)

![Image 167](img/index-264_29.jpg)

![Image 168](img/index-264_30.jpg)

![Image 169](img/index-264_31.png)

![Image 170](img/index-264_32.jpg)

![Image 171](img/index-264_33.jpg)

![Image 172](img/index-264_34.jpg)

![Image 173](img/index-264_35.jpg)

![Image 174](img/index-264_36.png)

![Image 175](img/index-264_37.png)

![Image 176](img/index-264_38.png)

![Image 177](img/index-264_39.jpg)

![Image 178](img/index-264_40.png)

![Image 179](img/index-264_41.jpg)

![Image 180](img/index-264_42.png)

![Image 181](img/index-264_43.jpg)

![Image 182](img/index-264_44.jpg)

![Image 183](img/index-264_45.png)

![Image 184](img/index-264_46.jpg)

![Image 185](img/index-264_47.jpg)

![Image 186](img/index-264_48.jpg)

![Image 187](img/index-264_49.jpg)

![Image 188](img/index-264_50.png)

![Image 189](img/index-264_51.png)

![Image 190](img/index-264_52.png)

![Image 191](img/index-264_53.jpg)

![Image 192](img/index-264_54.png)

![Image 193](img/index-264_55.jpg)

![Image 194](img/index-264_56.png)

![Image 195](img/index-264_57.jpg)

![Image 196](img/index-264_58.jpg)

![Image 197](img/index-264_59.png)

![Image 198](img/index-264_60.jpg)

![Image 199](img/index-264_61.jpg)

![Image 200](img/index-264_62.jpg)

![Image 201](img/index-264_63.jpg)

![Image 202](img/index-264_64.png)

![Image 203](img/index-264_65.png)

![Image 204](img/index-264_66.png)

![Image 205](img/index-264_67.jpg)

![Image 206](img/index-264_68.png)

![Image 207](img/index-264_69.jpg)

![Image 208](img/index-264_70.png)

![Image 209](img/index-264_71.jpg)

![Image 210](img/index-264_72.jpg)

![Image 211](img/index-264_73.jpg)

![Image 212](img/index-264_74.jpg)

![Image 213](img/index-264_75.jpg)

![Image 214](img/index-264_76.jpg)

![Image 215](img/index-264_77.jpg)

9810ch08.qxd 6/3/08 2:12 PM Page 240

**240**

第 8 章 **■** 每个人都需要反馈

**图 8-1.** *while 循环内 if-then-else 语句的控制流* 在图 8-2 中，右侧的三条路径（3、4 和 5）不是线性独立的。您可以沿着路径 3 走，然后沿着路径 4 走，沿途掉落面包屑，您将到达起点。然后您可以沿着路径 5 向后走，捡起沿途的面包屑，您将到达起点，并收集了所有面包屑。

**图 8-2.** *一个不是线性独立的生成集* 图 8-3 显示了一个线性独立的部分路径集，它跨越了该图。这不是唯一可能的，但三对于此图来说是最小的可能数字。没有两个部分路径的集合可以组合起来描述所有可能的路径，并且没有四个或更多部分路径的完整集合在跨越图时是线性独立的。每个有向闭图都可以这样描述。

![Image 216](img/index-265_1.jpg)

![Image 217](img/index-265_2.jpg)

![Image 218](img/index-265_3.png)

![Image 219](img/index-265_4.jpg)

![Image 220](img/index-265_5.jpg)

![Image 221](img/index-265_6.jpg)

![Image 222](img/index-265_7.jpg)

![Image 223](img/index-265_8.png)

![Image 224](img/index-265_9.png)

![Image 225](img/index-265_10.png)

![Image 226](img/index-265_11.jpg)

![Image 227](img/index-265_12.png)

![Image 228](img/index-265_13.jpg)

![Image 229](img/index-265_14.png)

![Image 230](img/index-265_15.jpg)

![Image 231](img/index-265_16.jpg)

![Image 232](img/index-265_17.png)

![Image 233](img/index-265_18.jpg)

![Image 234](img/index-265_19.jpg)

![Image 235](img/index-265_20.jpg)

![Image 236](img/index-265_21.jpg)

![Image 237](img/index-265_22.png)

![Image 238](img/index-265_23.png)

![Image 239](img/index-265_24.png)

![Image 240](img/index-265_25.jpg)

![Image 241](img/index-265_26.png)

![Image 242](img/index-265_27.jpg)

![Image 243](img/index-265_28.png)

![Image 244](img/index-265_29.jpg)

![Image 245](img/index-265_30.jpg)

![Image 246](img/index-265_31.png)

![Image 247](img/index-265_32.jpg)

![Image 248](img/index-265_33.jpg)

![Image 249](img/index-265_34.jpg)

![Image 250](img/index-265_35.jpg)

![Image 251](img/index-265_36.png)

![Image 252](img/index-265_37.png)

![Image 253](img/index-265_38.png)

![Image 254](img/index-265_39.jpg)

![Image 255](img/index-265_40.png)

![Image 256](img/index-265_41.jpg)

![Image 257](img/index-265_42.png)

9810ch08.qxd 6/3/08 2:12 PM Page 241

第 8 章 **■** 每个人都需要反馈

**241**

**图 8-3.** *一个线性独立的最小生成集*

所以这就是圈复杂度的真正含义。它是一段代码中有多少不同的控制流。您可以通过绘制图形并找出生成集来计算它，但有一个更简单的速记方法：

C = 1 + 决策数量

任何图中总是至少有一条直线，因此圈代码复杂度从 1 开始。每个决策点都会增加另一条可能的路径。某些构造会增加不止一个。每当遇到一个构造时，复杂度指数就会增加一个指定的量。一个简单的计算可能使用表 8-1。

**表 8-1.** *用于计算圈代码复杂度的示例分数* **构造**

**效果**

**原因**

If

+1

做出一个决策。

每个 elif

+1

做出一个决策。

If-else

+1

做出一个决策。（一个普通的 If 语句有一个隐式的但为空的 else 子句。）

While

+1

做出一个决策。

For

+1

做出一个决策。

Try

+1

异常生成一个新的控制流。

第一个 except

第一个已由 try 块计入。

后续的 except

+1

添加了一个新的选择。

Finally

所有路径在此汇合。

With

没有控制流对例程可见。

Decorators

程序流程没有改变。

9810ch08.qxd 6/3/08 2:12 PM Page 242

**242**

第 8 章 **■** 每个人都需要反馈

有多种方法可以推导出一个例程的圈复杂度。差异主要基于生成的控制流图。`if-then` 或 `while` 语句中的每个逻辑比较都可以被视为生成一个替代条件。这可能导致更高的圈复杂度数字。

通常，圈复杂度越低越好。1 到 5 范围内的值被认为是微不足道的。6 到 10 的值被认为是低风险的。11 到 20 之间的数字表示中等风险。21 到 50 之间的数字被认为是高风险。在 50 时，您应该考虑将您的例程提交给代码混淆竞赛，而不是提交到您的源代码仓库。在这种情况下，经常使用“不可测试”这个词。这些阈值有些随意，并且据我所知，除了经验和有根据的意见之外，没有其他依据。

**速度：我们什么时候完成？**

速度是一个定量指标，描述一个团队在给定时间内可以完成多少工作。速度是大多数敏捷方法论中容量估计的主要度量。它最常用于具有明确定义迭代的开发环境中。

在每个迭代开始时，可用的任务被放在一个板上。所有开发人员一起为每个任务分配一个工作量估计。估计来自一小套可能的选择，这些选择对应于点值。在迭代结束时，团队会看到他们完成了多少点的工作。团队的速度是完成的工作点数除以工作天数。4

第一次，团队是在盲目飞行。他们可以进行估计，但他们无法将这些工作量估计转换为时间估计。速度提供了这种转换。

在后续的迭代中，先前的速度测量被组合起来产生一个平均速度，并且这个值应该随着时间的推移变得更加准确。随着准确性的提高，团队可以使用这个数字来重新安排开发或适当地删除功能。

有不同的方法来分配估计。有些使用原始点数，有些在自然语言量表和点数之间进行映射（例如，小、中、大、以及太大无法估计）。无论细节如何，它们都使用一小组值，通常不超过四五个。

接下来，我将描述两个我有直接经验的量表。一个量表使用 0 到 3 的原始点范围。0 点的工作是微不足道的。3 点的工作可能应该被分解成更小的部分。这个量表中的数字不是线性的——一个 2 点的工作所需的工作量远远超过一个 1 点的工作的两倍，而一个 1 点的工作所需的工作量远远超过一个 0 点的工作。

另一个量表使用尺寸：特小、小、中、大和史诗。在频谱的一端是特小任务，它们是微不足道的，而在另一端是史诗任务，它们是无法估计的，需要分解成更易于管理的块。使用尺寸而不是点值的理由是，尺寸可以映射到非线性量表，因此小可能是 1 点，而大可能是 8 点。

4\. 这里的单位是每天点数。始终知道您的单位。

9810ch08.qxd 6/3/08 2:12 PM Page 243

第 8 章 **■** 每个人都需要反馈

**243**

Scrum 方法论使用以小时为单位的直接时间估计，其中没有任务花费超过一天的时间。所有这些都可以在一定程度上互换。

这些值故意模糊。每个组的定义都会略有不同。重要的是团队保持一致。随着时间的推移，速度计算——无论是点数、工作量还是小时数——都会变得更加准确。团队以足够小的增量工作，以至于每日站会和定期的冲刺回顾给他们及时的反馈，这允许改进估计。

**定性测量：这是一只西施犬！**

我们是反复无常的野兽，我们很少像我们愿意相信的那样理性。通常，定性测量才是真正对我们重要的事情。我可以拥有世界上最好的工作，但有些事情会出错。我的经理换了，而我的工作其他方面并没有真正改变。新来的人很亲切，实际上非常讨人喜欢。从工资、工作时间或职责清单的任何衡量标准来看，我的工作保持不变，但突然间我讨厌它了。上班成了一件苦差事。我经常感到压力。我完成工作的能力下降了。

有些事情变了，但我说不出来是什么。我无法衡量原因，但它是真实的，并且很重要。发生了一个质的变化，它正在毁掉我的工作。

**那真的是测量吗？**

在某个时候，我被问到定性判断是否真的可以被称为测量。我有生物化学背景，并且在实验室里度过了我生命中的一小部分。实验室笔记本充满了这样的定性测量：

试管 A：清澈

试管 B：浑浊

试管 C：有点模糊

试管 D：完全不透明

这些中的每一个都是一个测量。您正在确定某种数据并记录它。您可以类似地描述代码：

函数 A：糟糕的代码

函数 B：还不错

函数 C：相当好

函数 D：显然是 Noah Friedman 5

所以我认为说可读性、连续性和优雅性是测量是公平的，即使它们没有明显的数值表示。使某物成为测量的是系统的记录。

5\. Noah Friedman 编写了 Emacs 的大部分内容。阅读他代码的人曾因愉悦而大笑。我的编程技能以毫弗里德曼为单位测量。

9810ch08.qxd 6/3/08 2:12 PM Page 244

**244**

第 8 章 **■** 每个人都需要反馈

同样，有许多与软件相关的定性测量。这些是您凭直觉感受到的东西。这些是判断的要素。当您阅读程序列表并对边界检查的巧妙和清晰感到微笑时，那是一个定性判断。同样，当您查看 Bugzilla 的代码时突然感到厌恶，也是一个定性判断。这些判断是对命名适当性、这些名称之间的一致性以及控制流优雅性的衡量。

定性变化通常具有定量效应。糟糕的架构会导致较低的速度，许多其他有缺陷的开发方面也是如此。其中之一是可读性。难以阅读的代码难以修改。不一致的代码更难阅读。对一致性的需求导致了编码约定。

**编码约定**

编码约定有三个主要方面。排版标准决定了代码的外观。每个块缩进多少个空格？赋值中等号两边是否有空格？关键字赋值呢？

命名约定决定了如何选择变量、类和方法的名称。它们提供了一种通用的语法，并将系统隐喻映射到编程语言中。

结构约定决定了项目的布局。它们决定了数据和文档可以在哪里找到，以及代码和测试位于何处。它们提供了一种结构，以便开发人员和工具都可以检查代码库。

编码约定为您的项目提供了一种通用语言。它们允许您更多地视为理所当然。您不必决定文件将放在哪里。您只需要决定它是什么类型的文件。约定提供了位置。

编码约定有助于跨项目传递知识。当多个项目共享相同的约定时，开发人员可以利用彼此的知识。他们知道单元测试在哪里。他们知道 `ViewInterface` 命名了一个类而不是一个方法，并且 `view_interface` 定义了一个方法或变量。

这种一致性允许开发人员更快地学习新代码。

命名标准减少了名称的激增。一个 `linear_transformation` 可以合理地被称为 `linear_matrix`、`linear_transform`、`transform`、`scaling_matrix` 或 `rotation`。选择一个可以减少需要记忆的内容。

命名标准可以弥补语言的弱点。与 Java 不同，Python 不提供接口作为语言特性，但可以使用各种技术来模拟它们。标准可以声明用作接口的类应被赋予像 `FooInterface` 这样的名称。每当开发人员看到 `BarInterface` 时，他们就会知道它是如何被使用的。这允许开发人员将一种语言的有用特性带到另一种语言中，而无需新语言的正式支持。

命名标准也可以强调项目之间的关系。声明集合必须具有复数名称，并且集合中的每个元素必须通过该集合名称的单数形式来引用，这立即让阅读循环的用户清楚地了解变量之间的关系。

几乎任何约定都比没有好。约定可以被理解为一个梯度，指定的越多，需要推断的就越少。相反，指定的越少，需要推断的就越多，而每次推断都需要时间和脑力。任何多样性的减少都会有所帮助。

9810ch08.qxd 6/3/08 2:12 PM Page 245

第 8 章 **■** 每个人都需要反馈

**245**

这一切背后的原则是*结构是好的*。有些人认为选择是好事，但这是有道理的，但仅限于一定程度。超过那个点，人们就会被选择淹没。商店里太多的选择实际上会降低顾客购买东西的几率。我们的头脑无法再处理更多信息。它只是变成了精神噪音。编码约定通过清晰的指导方针减少了选择。

本书展示了约定的实用性——排版、命名和结构。当您看到字体和位置时，您会立刻知道这是主要叙述。当您看到双线部分时，您知道这是一个警告。当您看到侧边栏时，您知道它可能很有趣，但并非必不可少。想象一下，如果没有一致的约定，这本书会是什么样子。

一致性是好事，但某些一致性比其他一致性更重要。与整个世界的一致性很好，但项目内的一致性更重要，而一个包内的一致性则更为重要。反过来，模块内的一致性比包内的一致性更重要，类内的一致性比模块内的一致性更重要，而单个函数或方法内的一致性是最重要的。

通常，在编码标准方面，问题很重要。如果您有问题，请问您的搭档。如果她不在，请问您的队友。开放和即时的沟通渠道很有价值。物理接近总是最好的，但通常不可能。IRC 或其他共享频道聊天协议是遥远的第二选择。点对点聊天不太有用。穿过办公室很糟糕，电话更糟。但有时，这可能是唯一的选择。

一致的代码约定带来了非常实际的好处。应用时，它们减少了因重新格式化而产生的变更，并且文件修订之间的差异变得更小，从而节省了集成时的工作量。

有多种指定编码约定的选项。一端是灵活的指南，非常适合非常小的团队或具有多样化个性的非常大的团队。这些可能只是一些建议的集合。另一端是极其详细的文档，描述了每一个需要交叉和点亮的 *t* 和 *i*。在任何一种情况下，这些通常最好作为（或结合）一组演示所需标准的示例来实现。

当代码被维护或扩展时，编码约定是可取的。实际上，这意味着除了供自己使用的一次性代码之外，任何代码都应遵循明确定义的编码约定。当然，所有敏捷项目都属于这一类。结对编程自动涉及审查，而明确定义的系统隐喻为命名约定奠定了基础，该约定应扩展到整个代码库。

好代码的定义因人而异，但一个团队需要一个共享的定义。这个共享的定义应该来自哪里？回答这个问题需要一些关于软件项目如何工作的考虑。

软件项目依赖于两种权威：组织权威和技术权威。两者是独立的。*组织权威*来自公司的结构。*技术权威*来自经验和智慧。技术决策需要根据技术权威做出。

程序员往往鄙视管理层。反过来，管理层往往无视程序员的专业知识。但两个群体都为公司的更大目标做出贡献，并且彼此需要对方的专业知识。只有当它们相互尊重并相互倾听时，项目才能达到其最大潜力。

9810ch08.qxd 6/3/08 2:12 PM Page 246

**246**

第 8 章 **■** 每个人都需要反馈

在所有情况下，管理人员应参与开发，以清晰地传达公司的目标。识别明确定义的客户的敏捷实践解决了部分问题。客户被引入开发周期，并与开发人员密切合作。具有可预测工作量的短迭代为管理层提供了他们理解开发进度所需的反馈。

那么编码约定从何而来？如果编码风格声明来自非技术管理层，基于组织权威，那么它将被拒绝，因此它必须来自开发组织内部的技术权威职位。

有几件事可以使编码标准生效。首先也是最重要的，编码标准必须被传播和理解。必须提供编码标准的清晰示例。代码必须被视为共享资产，并且每个人都应期望他们的代码被阅读。此外，这种期望应该是真实的。每一行都应该被另一双眼睛看到。

所有代码都应该被多个人看到。编码标准有一些方面可以通过机器验证，所有这些都与排版结构有关。真正的内容必须由人来验证，这意味着不是唯一作者的人。这样的局外人对作者的缺点没有同样的盲点。

当代码被提交时，它应该满足质量指南。有些人认为代码应该由具有更多技术权威的人签字批准。关于如何做到这一点，存在一系列观点。一端是那些怀疑程序员能力并认为所有提交都必须得到批准的人。在这个连续体的另一点上，是那些组织中只有一大块代码必须提交批准的组织。一旦程序员通过了“这是我们在这里编程的方式”测试，他们就被允许自行提交代码。在量表的远端，是那些隐含地信任他们雇佣的人而不进行验证的人，我亲眼目睹过这种情况导致糟糕的代码。

有人建议，如果一个项目有一个技术经理，那么这个经理应该阅读所有代码。如果经理不能阅读代码，那么它需要被重写。在这种情况下，如果经理不是一个出色的程序员，并且作者必须降低到他的水平来编写代码，这对项目来说是一件好事。

编码标准有不同的形式程度。形式程度与项目人数直接相关。标准应尽可能非正式。已建立的项目应使用他们已有的指南。如果他们没有任何指南，则应建立指南。这些指南应尽可能与代码库的现有风格匹配。

偶尔您必须打破风格。这主要是在规则使代码可读性降低时进行的，即使对于了解规则的人来说也是如此。这应该是罕见的情况。另一个原因是为了与已经违反规则的现有代码保持一致，尽管在这些情况下，修复违规代码通常是更好的解决方案。它孵化得越久，风格感染就越有可能通过代码库的健康组织传播。

**欢迎回到 Python**

与许多其他语言不同，Python 对于编码标准有一个自然的权威。这就是 Python 的创建者 Guido van Rossum。他有时被称为终身仁慈独裁者（BDFL）。

9810ch08.qxd 6/3/08 2:12 PM Page 247

第 8 章 **■** 每个人都需要反馈

**247**

他的智慧被封装在几个 Python 增强提案（PEP）中。这些约定在 Python 开发的早期就已制定，因此它们得到了相当好的传播。

有五个与编码约定相关的文档：

• PEP 7：C 代码风格指南

• PEP 8：Python 代码风格指南

• PEP 20：Python 之禅

• PEP 257：文档字符串约定

• PEP 287：reStructuredText 文档字符串格式

第一个（PEP 7）仅与 C 代码相关，因此我在这些讨论中忽略它。最后两个（PEP 257 和 287）与文档字符串格式相关。reStructuredText（RST）是一种简单的标记语言，类似于许多 wiki 使用的语言。它用于复杂的文档字符串或当代码旨在自文档化时。

PEP 8 和 20 是真正的内容。PEP 20 解释了许多语言演变中做出的决策背后的哲学，并有助于理解为什么事情是这样的。它由 Tim Peters 编写，但他是在传达 BDFL 的思想。这是最好的起点。事实上，PEP 20 嵌入在 Python 解释器中：

>>> import this

Python 之禅，作者 Tim Peters

优美胜于丑陋。

明了胜于晦涩。

简单胜于复杂。

复杂胜于凌乱。

扁平胜于嵌套。

稀疏胜于稠密。

可读性很重要。

特殊情况不足以特殊到打破规则。

尽管实用性胜过纯粹性。

错误不应默默传递。

除非明确地沉默。

面对歧义，拒绝猜测的诱惑。

应该有一种——最好只有一种——显而易见的方法来做这件事。

尽管那种方式一开始可能并不明显，除非你是荷兰人。

现在做胜于永远不做。

尽管永远不做通常比*现在*就做要好。

如果实现难以解释，那是个坏主意。

如果实现易于解释，那可能是个好主意。

命名空间是一个绝妙的主意——让我们更多地使用它们吧！

这与提供多种方式执行相同任务的其他语言形成鲜明对比。这里只有一种方法来做这件事。

9810ch08.qxd 6/3/08 2:12 PM Page 248

**248**

第 8 章 **■** 每个人都需要反馈

PEP 8 是全局编码标准。所有团队都应尝试遵守它。Python 在缩进方法上令人耳目一新（有些人可能会说令人抓狂）。在大多数语言中，块分隔符的位置会导致各种粗略的布局决策。由于 Python 仅使用前导空格，因此没有块分隔符来引发神学辩论。

PEP 8 对块格式的总结归结为：每个级别缩进四个空格——不要使用制表符。该文档写得很好，可[在 www.python.org/dev/peps/pep-0008/ 获取](http://www.python.org/dev/peps/pep-0008/)。

命名是 Python 最不一致的领域。PEP 8 提倡的风格如表 8-2 所示。大多数情况下，新包都遵守这些。不幸的是，这些建议是在各种命名风格已经渗透到核心库之后很久才被采纳的。现在存在像字符串缓冲区 I/O 模块 `StringIO.StringIO` 这样的异常。

使用首字母小写的驼峰式命名（类似于 Java）的属性名称经常被看到，但这种风格是不被推荐的。尽管如此，很难摆脱这种风格，因为几个著名的包，包括 SQLObject，都使用它。

PEP 8 只涉及编写文档字符串的最基本方面。PEP 257 填补了细节，非常值得一读。它解释了格式化文档字符串的约定。PEP 258 更进一步。它定义了一种简单而有吸引力的标记语言，用于 Python 文档字符串和文档。

**表 8-2.** *Python 排版命名约定*

**实体**

**命名约定**

**示例**

包

小写字母，下划线分隔

my_package

类

驼峰式

MyClass

属性

小写字母，下划线分隔（LCUS）

my_var

函数

LCUS

my_func

私有类

驼峰式，前导下划线

_MyPrivateClass

私有属性

LCUS，前导下划线

_my_private_var

私有函数

LCUS，前导下划线

_my_private_func

真正私有的属性

LCUS，两个前导下划线

__my_var

所有这些标准都涉及编码约定的排版方面，但它们不涉及命名的语义方面。在某种程度上，我试图在前面的章节中为结构决策提供基础，但当涉及到语义方面时，您必须自己制定。您的命名方案的细节将高度依赖于您在项目中开发的系统隐喻。

**永远不要试图用技术解决方案解决社会问题**

对社会问题的技术修复通常是失败的。它们使人们感到沮丧。施加技术限制的人为失败付出代价，并且他们通常以尊重的货币支付。

在人们能够遵守标准之前，它必须是可用的。秘密的标准是无用的，因此它必须被发布，并且应该发布在一个众所周知的位置。通常，包含代码片段的代码目录比英文文档更好。一个由项目中真实代码组成的目录甚至更好。新的示例可以作为激励系统的一部分从代码库中获取。

奖励好的代码是一个混合的想法。它开启了整个奖励和惩罚的话题。奖励是一种衡量形式，并且像所有衡量一样，必须谨慎使用，因为它们特别容易产生意想不到的副作用。

任何奖励的目标都应该是提高整个团队的生产力。强调个人成就但破坏团队的奖励比没有奖励更糟糕。如果奖励个人，他们应该因对实现团队目标的贡献而获得奖励，并且以任何人都可以通过做好本职工作来获得奖励的方式进行。

选择您想要放大的目标，并且这些目标不会践踏其他目标。

如果您是经理并且您不理解什么是好的代码，那么不要做出那个判断，因为被奖励的代码应该异常出色。如果不是，那么您会看起来像个白痴。无论如何，奖励不应反映获得奖励的程序员的任何其他属性。如果程序员是一个为以色列安全公司工作的傲慢、气味难闻的反犹太主义者，但他编写了一段让人惊叹其美丽的代码，那么他获得奖励，无论政治后果如何。

奖励应该是程序员想要的东西。“好小子”式的奖励令人反感。为个人贡献而给予整个团队的奖励是一个有趣的想法，但我对此几乎没有经验。如果您有，我很乐意听取您的意见。个人奖励的问题在于它们在某种程度上与集体所有制的原则相冲突。

**代码审查**

代码审查是实现代码质量的极其有价值的工具。它们是最重要的定性测量形式之一，涵盖了代码的所有方面。此外，代码审查与敏捷原则紧密相连。它们分为两大类：正式和非正式审查。

结对编程并没有什么神奇之处。它涉及一个持续的代码审查过程。第二个开发人员可以在编写每一行代码时对其进行评论。结对提供了第二双眼睛来帮助执行编码标准。这就像将正式审查融入日常开发过程。结对确实带来了其他社会效益，但它们并不是主要质量效果的原因。

关于结对，有一些重要的事情要记住。它不应该 100% 的时间进行。有些事情最好单独完成。研究新技术、编写总结以及仅仅审查代码通常最好在个人层面上完成。

人际互动是一件微妙的事情。办公室中的大多数人能够与大多数其他人结对，但几乎肯定会有一些组合不能很好地合作。有些人可能会互相激怒，无法相互沟通，或者只是从内心深处不喜欢对方。这些人不应该被强迫结对。这简直是残忍，而且可能没有效率。

这并不是说一个拒绝与任何人结对或冒犯所有人的个人应该被容忍——但我特别指的是特定的成对互动。

如果一个项目不使用结对编程，那么应该建立正式的代码审查。

9810ch08.qxd 6/3/08 2:12 PM Page 250

**250**

第 8 章 **■** 每个人都需要反馈

**重命名**

命名约定有帮助，但您（或其他人）有时会选择不合适的名称。一旦您意识到有更好的名称，就立即重命名。一个名称在代码库中保留的时间越长，它就变得越僵化。其他名称被选择来与现有名称有意义且一致地关联，并且这些名称在重命名时也必须更改。

当更改范围有限时，重构工具非常有用。然而，它们（目前）还不能找到相关的名称，因此它们无法帮助定位一个成熟项目中的所有相互依赖的名称。但是，它们确实使更改每个名称变得微不足道，并且尽早进行更改变得不那么繁重。熟悉您的 IDE 的重命名工具。尽早重命名，总体上重命名的次数就会少得多。

**沟通**

项目应有可用的文档。它不必全面，但应指导开发人员了解整个系统。许多错误是由于开发人员不理解问题领域或项目的架构和实现造成的。这些方面的参考资料应该是可用的。

书面文档不足以在任何领域获得专业知识。由 French Laundry 的 Thomas Keller 准备的食谱与在家准备的相同食谱味道会非常不同。6 一位伟大的厨师依赖于需要多年才能获得的技能和判断力。

医生和兽医要经历漫长的实习期，音乐家们则花费无数时间相互练习。程序员也必须沟通。

好奇心是好的。应鼓励提问，并应鼓励信息交流的机会。当一个人初次进入公司时，导师会有所帮助。关于主要子系统的午餐学习会也是一个好主意，但如果由我决定，公司总是会提供午餐。7 与熟练开发人员的薪水相比，这确实是一笔最小的开支。

6\. Thomas Keller 被认为是最好的厨师之一，他的餐厅 French Laundry 一直位列世界前四。请参阅 [`en.wikipedia.org/wiki/Thomas_Keller。`](http://en.wikipedia.org/wiki/Thomas_Keller)

7\. 午餐学习会是（通常是非正式的）在公司场所进行的演讲。通常这些发生在午餐时间，而“午餐学习会”指的是每个人都自带午餐。这种安排在旧金山湾区的公司中很常见。

9810ch08.qxd 6/3/08 2:12 PM Page 251

第 8 章 **■** 每个人都需要反馈

**251**

**技术反馈：坏程序员，没有饼干**

在开发周期中有三个地方可以使用工具来提供反馈。在键盘旁，IDE 或命令行工具可以根据编码约定建议更改。当有缺陷的代码被提交时，版本控制钩子（也称为触发器）可以阻止它进入代码库或报告有问题的实践。当代码被构建时，执行需要整个代码库的分析。运行单元测试就是这样一个例子。

有些事情是绝对不能允许的，有些事情是不应该做的。绝对不能做的事情可以被阻止，不应该做的事情应该引发警告。将“不应该”视为“绝对不能”是一种罪过。它会使人们发疯和沮丧，并使您的项目变得不愉快。

在 Python 项目中，有些事情是绝对不能允许的。有些是排版约定。无法解析的代码、前导制表符、不一致的缩进和有问题的尾随空格绝不应被允许进入代码库。如果单元测试失败，构建绝不能成功，并且显著降低测试覆盖率是绝对不能允许的。

有些事情是被看不起的或表明其他问题的迹象。过于复杂的方法可能需要简化。低代码覆盖率表明测试不足。糟糕的风格可能表明代码审查不充分或思考不充分。这些事情应该被检查和建议，但它们不应触发提交或构建失败。

**键盘旁的强制**

Pydev 提供了多种功能来协助编写和分析代码。这些功能包括：

• 自动格式化

• 代码分析（使用 Pydev）

• 模板

• 单元测试执行

所有这些功能都可以从 Eclipse 的“首选项”窗口进行配置。在 Mac 上，您通过选择“Eclipse **➤** 首选项”打开它。在 Windows 上，它在“窗口 **➤** 首选项”下。

自动格式化是最有用但最不被考虑的功能之一。Pydev 提供了几个设置，所有这些设置的默认值都符合 PEP 8。其中最重要的是缩进设置，在“常规 **➤** 编辑器 **➤** 文本编辑器”下指定，如图 8-4 所示。

![Image 258](img/index-276_1.jpg)

9810ch08.qxd 6/3/08 2:12 PM Page 252

**252**

第 8 章 **■** 每个人都需要反馈

**图 8-4.** *在编辑器属性中更改缩进设置* 为了匹配 PEP 8，“显示的制表符宽度”应设置为 4，并且“插入空格作为制表符”应被选中。

在“Pydev **➤** 代码风格”下，有四个面板：块注释、代码格式化程序、文档字符串和文件类型。这些影响 Pydev 协助代码生成的方式。很明显，块注释和文档字符串如何修改格式。代码格式化程序只影响两个更改：它确定逗号后是否使用空格，以及括号前后是否使用空格。文件类型确定 Pydev 格式化工具操作的文件名扩展名，但这不影响编辑器和 Python 文件之间的关联。

在“Pydev **➤** 键入”下，您会发现更多影响 Pydev 执行的补全和格式化操作的设置。此面板如图 8-5 所示。

![Image 259](img/index-277_1.jpg)

![Image 260](img/index-277_2.jpg)

9810ch08.qxd 6/3/08 2:12 PM Page 253

第 8 章 **■** 每个人都需要反馈

**253**

**图 8-5.** *Pydev 键入设置*

商业版的 Pydev 扩展增加了大量的代码分析功能。这些功能通过“Pydev **➤** PyDev 扩展 **➤** 代码分析”访问。可用的选项卡是“选项”、“未使用”、“未定义”、“导入”和“其他”。与众不同是“选项”，它指定分析器何时运行。其余选项卡允许控制分析器本身的特定方面。列出的每个功能都可以发出错误或警告，或被忽略。“未使用”选项卡如图 8-6 所示。

**图 8-6.** *Pydev 代码分析面板上的“未使用”选项卡*

![Image 261](img/index-278_1.jpg)

9810ch08.qxd 6/3/08 2:12 PM Page 254

**254**

第 8 章 **■** 每个人都需要反馈

代码分析功能提供了关于代码中错误的即时反馈的最清晰示例。这些仅在最基本的语法级别，但它们有助于识别否则在运行单元测试时才会发现的问题。

模板是宏扩展机制。当您按 Ctrl+Enter 时，Pydev 会用模板替换您当前正在键入的单词。Pydev 为大多数 Python 控制结构定义了宏，但您也可以定义自己的宏。定义可以包含必须由用户提供的字段。

在我的环境中，我有一个名为 `pym` 的模板，用于启动一个 PyMock Nose 测试。模板通过图 8-7 所示的面板定义，其路径是“Pydev **➤** 代码补全 **➤** 模板”。

**图 8-7.** *显示 def 宏的 Pydev 模板面板* “编辑”按钮会打开“新建模板”窗口（如图 8-8 所示）。“名称”字段是用于在扩展发生时选择模板的字符串。“描述”字段仅用于“模板”面板。

![Image 262](img/index-279_1.jpg)

![Image 263](img/index-279_2.jpg)

9810ch08.qxd 6/3/08 2:12 PM Page 255

第 8 章 **■** 每个人都需要反馈

**255**

**图 8-8.** *创建一个新模板*

“模式”字段定义了模板主体。变量使用语法 `${foo}` 表示。有一些预定义的变量可以通过“插入变量”按钮列出。最常用的是 `${cursor}`，它是宏扩展完成后光标将停留的位置。未知变量在扩展时填充，如图 8-9 所示。

**图 8-9.** *正在扩展的 pym 模板*

开发人员用新方法的名称替换 `testCase`。当按下 Enter 时，焦点会传递到下一个未定义的变量。最后，光标被放置在 `cursor` 变量指示的位置。模板可以导出和导入。项目的模板主文件应导出到根目录并与源代码一起检入，并且当它更改时应导入。

9810ch08.qxd 6/3/08 2:12 PM Page 256

**256**

第 8 章 **■** 每个人都需要反馈

**当代码被提交时**

Subversion 提供了钩子来验证提交的代码。这些钩子在事务已提交且文件已复制到服务器之后，但在更改已提交之前发生。如果钩子失败，则提交失败，并且 `stderr` 被报告给提交者。

这是用于阻止格式极其错误的代码到达仓库，并提供关于违规代码报告的机制。

要进行设置，需要在 Subversion 钩子目录中创建一个 `pre-commit` 文件。在我的开发系统上，这是 `/usr/local/svn/respos/hooks`。该文件应该是可执行的。如果不是，它将失败。如果提交成功，此脚本返回零退出码。如果失败，脚本返回非零退出码，并且 `stderr` 被报告给提交者。`stdout` 被忽略。`precommit` 脚本充当执行实际工作的其他脚本的调度程序。

编写预提交钩子是一个公式化的过程，在任何语言中都大致相同。脚本必须快速完成，以防止仓库阻塞，因此运行完整编译来验证完整性是不可行的。

预提交钩子总是传递相同的两个参数：仓库路径和事务编号。这些与 `svnlook` 一起使用，以获取有关事务的信息。文件列表通过 `svnlook changes` 检索。遍历这些文件，并使用 `svnlook cat` 打印每个文件的内容。日志消息可以通过 `svnlook log` 访问。

虽然钩子应该检查项目中编写的代码，但有一些 Python 文件应该被忽略。这些是为了方便构建而检入的第三方文件，因此预提交脚本必须忽略这些子树。

令人惊讶的是，到目前为止这还没有被打包。然而，我作为本章的一部分完成了它。该包名为 `svnhooks`，可以使用 `easy_install` 安装。它提供了一个简单的框架来生成您自己的钩子。它可以终止构建或发送通知，并且它附带了一些钩子来检查以下内容：

• 前导制表符

• 不匹配的前导空格

• Windows 行尾

• 行尾 `\` 后的尾随空格

• 语法正确的 Python

• 通过 PyMetrics 检查的可疑复杂代码

• 通过 PyChecker 或 PyLint 检查的可疑语义

PyChecker 和 PyLint 是语义验证器。它们检查合法但有问题的构造。这些事情包括重新定义的方法或覆盖 Python 内置函数的局部变量。

**■注意** Svnhooks 支持 PyLint，但该包在 Python 2.5 下使用的状态存疑。截至 0.14.0 版本，除非手动修改源代码，否则它无法正确安装。

9810ch08.qxd 6/3/08 2:12 PM Page 257

第 8 章 **■** 每个人都需要反馈

**257**

我的项目的预提交脚本在缩进、语法或行长无效时失败。如果代码过于复杂或未通过 lint 检查，它会向 dev@sample.org 发送警告。文件如下：

$ cat

/usr/local/svn/repos/hooks/pre-commit

#!/bin/sh



