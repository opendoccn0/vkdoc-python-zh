# 所有检查都通过，因此允许提交。

exit 0

为了测试目的，可以使用 -r 标志针对已知修订版运行检查。当我想要进行成功的测试时，我经常在我的系统上针对修订版 29 运行空白检查：

$ whitespace_check -r 29 /usr/local/svn/repos '[^\/]+/(?!thirdparty)/.+'

$ echo $?

9810ch08.qxd 6/3/08 2:12 PM Page 258

**258**

第 8 章 **■** 每个人都需要反馈

**Buildbot 和覆盖率**

当我介绍 Buildbot 时，展示了如何结合 Nose 运行单元测试。

然而，Nose 可以做更多。与 coverage 包一起使用，它生成覆盖率报告。Coverage 与 easy_install 一起使用…… sort of。目前（版本 2.78），它略有损坏。问题是已知的，并且有一个补丁。

我们构建的构建包都存储在本地。这意味着可以使用本地修补版的 coverage。从其分发站点检索包是第一步。这位于 [通过咨询 http://pypi.python.org](http://pypi.python.org)，Python 包库。

将包下载下来，本地解包，提交到源代码控制，然后进行修补。版本号从 2.78 更改为 2.78p1，以表明它已被修补。

使用 python ./setup.py sdist 生成新的包，并将生成的包文件 dist/coverage-2.78p1.tar.gz 复制到项目的 thirdparty 目录。在 setup.py 中将 coverage-2.78p1 的依赖项添加到项目的 requires 属性。

使用 python ./setup.py install 在本地安装项目，并通过 Nose 成功运行覆盖率测试。这很简单，只需在调用 nosetests 时添加 --with-coverage 选项。现在已知包的更改可以正常工作，因此修补的文件和新的第三方包被提交到各自的仓库。

通过 Nose 对 svnhooks 的早期版本运行覆盖率，产生以下报告：

$ nosetests -w src/test --with-coverage

...............................

名称

语句

执行

覆盖率

缺失

decorator 40 32 80% 62, 76-83, 123

getopt 103 15 14% 43-45, 48, 79-93, 110-143, 146-162, 168-186, 189-201, 204-207, 210-211

pickle 854 262 30% 84, 95-96, 197-207, 218, 222-225, 242-247, 251-257, 261-267, 271-331, 335, 339-343, 350-420, 427, 431-434, 438-458,

...

1358-1359, 1362, 1365-1367, 1370, 1373-1374, 1379-1380, 1383

pymock 73 52 71% 31, 47-48, 66-67, 74-75, 80-81, 86-87, 92, 95, 98, 101, 106, 109, 112, 117, 122, 127

pymock.pymock 493 329 66% 78-81, 92-93, 101-103, 106, 116-123, 127, 144, 150, 153-154, 159, 162, 165-166, 171, 176, 181-182, 185-188, 191-193, 206,

...

734-735, 739-743, 747-750, 754-755, 759-760, 781, 789, 797, 806, 818, 824, 835-836

sets 286 67 23% 60-79, 93-94, 101, 108, 114-117, 124, 132, 150-153, 156-159, 165-167, 178-185, 201-203, 210-212, 219-221, 228-235,

...

493-495, 499-505, 511, 515, 524-530, 537-543, 550-553, 557, 561, 565, 573-574, 577

subprocess 496 42 8% 368-369, 371, 375-398, 410, 415-417, 422-429, 443, 456-462, 493-530, 540-622, 626-628, 632-639, 653-667, 674-909,

...

9810ch08.qxd 6/3/08 2:12 PM Page 259

第 8 章 **■** 每个人都需要反馈

**259**

1083-1089, 1095-1103, 1109-1112, 1116-1181, 1188-1222, 1229-1239, 1243-1246

svnhooks 0 0 100%

svnhooks.indent 46 23 50% 17, 23-24, 28-31, 39-46, 49-51, 54-60

svnhooks.precommit 78 70 89% 32-33, 47-48, 51-52, 90, 99

svnhooks.syntax 18 17 94% 32

tabnanny 173 29 16% 28, 36-40, 44-58, 66, 68, 70, 72, 84-130, 156-176, 181-182, 199-203, 208, 215-223, 239-249, 256-264, 267-271, 274-325, 329

term

100%

term.framework 814 0 0% 3-1123

总计

27%

运行了 31 个测试，耗时 0.089 秒

OK

第一列是包的名称。第二列是文件中的语句数，然后是执行数，然后是从这两个数计算出的百分比。

最后一列是未覆盖的行和行范围列表。



覆盖率报告有一个明显的弱点。它没有区分内置包和主题包。报告简单地包括了所有导入的模块。

代码覆盖率报告可以轻松地集成到 Buildbot 中。第五章中创建的配置所需的更改如下，以粗体显示：

**def python_(version):**

**return "../../python%s/bin/python" % version**

def nosetests_(version):

return "../../python%s/bin/nosetests" % version

def site_bin_(version):

return "../../python%s/site-bin" % version

def site_pkgs_(version):

subst = {'v': version}

path = "../../python%(v)s/lib/python%(v)s/site-packages"

return path % subst

def pythonBuilder(version):

python = python_(version)

**nosetests = nosetests_(version)**

site_bin = site_bin_(version)

site_pkgs = site_pkgs_(version)

9810ch08.qxd 6/3/08 2:12 PM Page 260

**260**

C H A P T E R 8 **■** E V E R Y B O D Y N E E D S F E E D B A C K

f = factory.BuildFactory()

f.addStep(SVN, baseURL="svn://repos/rsreader/",

defaultBranch="trunk",

mode="clobber",

timeout=3600)

f.addStep(ShellCommand,

command=["rm", "-rf", site_pkgs],

description="removing old site-packages",

descriptionDone="site-packages removed")

f.addStep(ShellCommand,

command=["mkdir", site_pkgs],

description="creating new site-packages",

descriptionDone="site-packages created")

f.addStep(ShellCommand,

command=["rm", "-rf", site_bin],

description="removing old site-bin",

description="site-bin removed")

f.addStep(ShellCommand,

command=["mkdir", site_bin],

description="creating new site-bin",

descriptionDone="site-bin created")

f.addStep(ShellCommand,

command=[python, "./setup.py", "setopt",

"--command", "easy_install",

"--option", "allow-hosts",

"--set-value", "None"],

description="Setting allow-hosts to None",

descriptionDone="Allow-hosts set to None")

f.addStep(Compile, command=[python, "./setup.py", "build"]) f.addStep(ShellCommand,

command=[python, "./setup.py", "install",

"--install-scripts", site_bin],

description="Installing",

descriptionDone="Installed")

f.addStep(ShellCommand,

command=[python, "./setup.py", "test"],

description="Running unit tests",

descriptionDone="Unit tests run")

**f.addStep(ShellCommand,**

**command=[nosetests, "./src/test", "--with-coverage"],** **description="Determining code coverage",**

**descriptionDone="Code coverage determined")**

return f

9810ch08.qxd 6/3/08 2:12 PM Page 261

C H A P T E R 8 **■** E V E R Y B O D Y N E E D S F E E D B A C K

**261**

**Summary**

人们容易犯错，并且倾向于高估自己的能力（当然，这不包括你和我）。程序员是人，因此他们也带有同样的缺陷。没有足够的反馈，他们无法准确评估自己的表现，因此获取反馈至关重要。

获取反馈意味着衡量和报告开发过程中的某个方面。这些度量分为两大类。定量度量回答了“有多少？”的问题。它们是产生硬性数字的东西，并且很容易被计算机分析。定性度量描述了某物是什么，它们往往是人们擅长确定的东西。

度量有许多方面，在投入时间和精力之前需要考虑。你必须了解你所测量的特征，你所使用的仪器的特征，以及两者之间的相互作用。你必须了解这些度量的含义，衡量带来的影响，以及可能的负面后果。

定量度量通常具有非常狭窄的定义，并且只适用于有限的范围内。许多定量度量需要得到对软件项目整体状况的准确评估。其中常见的是代码覆盖率、圈复杂度和速度。

定性度量通常具有更广泛的应用，并且可以更深入地了解项目的状况。由于它们需要人为干预，并且系统地收集它们通常需要程序支持，因此它们也难以确定。所有定性度量制度中的“老大哥”是代码审查，尽管在敏捷开发环境中，结对编程经常取代正式审查。

这种度量制度提供了关于我们的行为和工作反馈。反馈可以通过社会或技术手段实现，但你应该警惕使用技术来解决社会问题的诱惑，因为文化规范和同伴压力通常是塑造行为更有效的方法。

技术解决方案具有有限的领域，但使用得当时常有效。有许多工具可以帮助提供反馈。Eclipse、Pydev、Subversion 和 Buildbot 都可以在正确使用时提供有用的反馈。

第 9 章将探讨数据库。数据库是一个小世界，在敏捷开发中它们提出了棘手的问题。对实时数据库进行增量升级和降级的议题在很大程度上已经解决，但只是以临时的方式。此外，这些要求与今天用于访问数据库的对象关系映射器非常不同的机制。

9810ch08.qxd 6/3/08 2:12 PM Page 262

9810ch09.qxd 6/4/08 9:47 AM Page 263

C H A P T E R 9

Databases

**D**atabases havetraditionally been treated as entities distinct from the larger code base. This is reflected organizationally; a firm wall often exists between developers and database administrators (DBAs); the DBAs work in parallel with the rest of the organization.

This is rooted in the historical nature of the technology. In the past, databases have been expensive both in terms of software and hardware, and this means that there haven’t been very many of them. With so few resources, very few people acquired the skills to work with them. Dedicated staff were required to gate access to these limited resources, and to prevent the naive from doing stupid things. Additionally, most products were very hard to configure.

Getting acceptable performance required much tuning, and thus even more expertise. The company jewels were often stored in these mines, and had to be protected from clumsy hands and untested scripts.

In recent years, the technical landscape has changed. Over the last ten years, free database implementations have blossomed, as have computing and storage capabilities.

This has given rise to a proliferation of databases. SQL databases have evolved from creatures with complex interacting processes and dedicated raw filesystem drivers to server-less libraries that can be linked and embedded within shipping code. Examples of these include HSQLDB, embedded MySQL, and SQLite. As of Python 2.5, SQLite even ships in the standard library.

Every developer can now have a database on the desktop (or laptop or palmtop). The consequences of this have been slow to sink in. Agile software development techniques have a long history behind them, but agile database development techniques do not.

**A New Religion**

The ultimate goal of any development organization is delivering business value. While the immediate goal of development is producing software and the immediate goal of a database is organizing data for retrieval, these are not the ultimate organizational goals. If the CEO could get the same information more cheaply and reliably by calling a televangelist, then she’d be doing it.

**263**

9810ch09.qxd 6/4/08 9:47 AM Page 264

**264**

C H A P T E R 9 **■** D ATA B A S E S



没有彼此的帮助，发展目标和 DBA 组织的目标都没有意义。发展希望利用数据库为公司完成有意义的工作，而 DBAs 希望确保公司的数据得到保护。1 这两个组织在应该协同工作以满足整体组织需求时，往往处于对立状态。

敏捷开发认识到不同的业务组有不同的需求和优先级，并且这些会随着时间的推移而变化。代码必须改变以反映这些现实，这导致了持续重构的需求。数据模型也是如此。就像代码一样，如果不定期维护，它们会腐烂。

数据库组需要与客户密切合作，了解这些问题。就像开发一样，他们需要关注最大的回报问题。工作应该优先排序，有些事情会被搁置。总会出现新的问题，所以数据库组织不应该试图解决所有问题。关键是不要试图消除和解决所有问题，而是设计一个能够将新问题视为正常情况的过程。

**模糊边界**

只有通过创建集成和完全自动化的流程，组织才能满足短迭代所需的快速周转，这只能通过将自动化集成到从始至终的整个生产周期来实现。敏捷开发打破了开发、运营和管理之间的一些分离。因此，敏捷开发对 DBA 组织产生了重大影响：

数据库设计成为一个*进化过程*。由于变化是持续的压力，数据库模式永远不会完整。这些变化必须迅速从开发传播到生产。这必须以可以复制的方式进行，而且不能有人为干预。

数据库通过*重构*得到改进。这些是改善数据库结构而不改变其功能的更改。适应实时变化的需要强加了一些在代码中不存在的设计约束。

代码必须尽可能与底层数据模型*隔离*。关于对象-关系不匹配有很多讨论。我并不认同这种观点，就像我不认同对象-文件系统不匹配或对象-线程不匹配的观点一样。

关系数据库很复杂，但这并不意味着存在根本的不匹配。这意味着需要大量的机械来神奇地统一这两个系统。

*测试*必须进行。必须对数据库进行更改。还必须对使用数据库的代码进行更改。为了完成这些测试，使用了各种技术。其中一些只需要在前面章节中讨论过的机械，而另一些则需要新的软件类别。

1.  DBAs 应确保公司的数据可用并保护其免受损失。通常，第一个被遗忘，但如果没有人使用生产数据库进行有用的工作，那么要么数据库是多余的，要么公司处于困境。无论如何，DBAs 都处于困境。

9810ch09.qxd 6/4/08 9:47 AM Page 265

第 9 章 **■** 数据库

**265**

开发人员和 DBAs 都在其中扮演着角色，但由于许多工具位于软件开发过程中，DBAs 必须更多地了解这些工具和流程。同时，开发人员也必须更多地了解 DBA 的工作。DBA 的工作不再是裁决更改，而是提供专业知识和反对绝对愚蠢的建议。由于没有明确的组织边界，DBAs 必须与开发人员密切合作，以确保遵守适当的程序边界。

**隐藏数据访问**

在某个时候，你的代码必须与数据库通信。在这一点上，代码需要了解数据的细节。它必须知道如何定位数据源并开始对话。它必须知道数据的结构以执行有效的查询。它需要在不同类型之间进行转换，并再次转换，并且它必须知道何时以及如何写入更改。它必须能够识别过时的结果，并且通常需要缓存从数据库检索昂贵的数据。

当数据结构发生变化时，访问该数据的代码也需要更改。

如果数据访问代码散布在整个程序中，那么每次更改都需要找到这些点并重写访问代码。这是耗时且容易出错的。

因此，处理数据库的代码应该位于中央位置。这一层协调所有对数据库的访问。它可以像所需的那样简单或复杂。在一端，它可能只是几个读取和写入字符串到文件的方法。在另一端是映射关系数据库和程序中的类或对象的系统。

这样的库被称为对象-关系映射器（ORM）。这些子系统提供了一个复杂的框架，隐藏了底层查询机制的细节。它们使得与底层数据库系统接口变得容易。有了好的 ORM，编写数据库访问代码比处理文件更容易。

**对象-关系映射器**

ORM 通常有四个方面：

• 数据库模式的描述

• 模式与应用程序对象之间的映射

• 选择数据的方式

• 写入更改的机制

ORM 在这些方面处理的方式差异很大。在某些情况下，它们是手动指定的。在其他情况下，它们是从运行系统自动导出的。在某些情况下，运行系统的配置是从 ORM 定义中导出的。

我将讨论两个领先的 Python ORM：SQLObject 和 SQLAlchemy。在讨论它们时，有三个常见的模式是有用的：

9810ch09.qxd 6/4/08 9:47 AM Page 266

第 9 章 **■** 数据库

**266**

• 活动记录模式

• 数据映射模式

• 工作单元模式

**活动记录模式**

活动记录模式描述了数据库和编程语言之间简单的关系。数据库表对应于一个类，表中的一行对应于类的实例，一列对应于属性。

查询返回对象，值从属性中读取。写入属性更新数据库。创建实例插入一行。删除对象删除行。

活动记录模式内在的想法是每行都有一个身份。

这个模式容易描述和理解。它结合了描述数据库模式和产生模式与应用程序对象之间映射的步骤。它有一个优点，就是对于小型到中型案例工作得非常好。

虽然它容易映射表、行和列，但它不容易映射其他数据库对象，如存储过程结果、视图、连接、列选择和多表或多数据库结果。

活动记录模式的最大问题是，产生的代码与数据库模式紧密对应。当数据库结构发生变化时，代码也必须改变，这些更改分布在代码的各个部分。解决这个问题需要一层间接层。

**数据映射模式**

数据映射模式将列映射到任意对象。底层结构被描述，然后指定存储实体与应用程序对象之间的映射。

这种间接性将数据库与应用程序分离。存储格式可以更改，而对象保持不变，反之亦然。更改数据库结构不再需要更改应用程序代码，并且可以合理地映射任意 SQL 结果。



另一方面，设置起来稍微复杂一些。它通过将数据库访问和结构分布到你的代码中，隐藏了数据库访问和结构。一个地方属性与另一个地方属性之间的关系可以被隐藏。在某些情况下，理解正在发生的事情会稍微困难一些。

**工作单元模式**

在这个模式中，代码跟踪已做的更改，并在单个事务中批量提交这些更改。

与数据库的通信代价很高。每次更改批次都会产生显著的时间延迟。

通常，应用程序的大部分时间都花在等待数据库的结果上。我亲眼见过这样的情况，一个应用程序的响应时间中有超过 90%是在等待数据库。实际的代码运行只需要微秒，但每次往返数据库却需要毫秒。将更改批量提交可以显著减少这种开销。

由于数据库事务仅保持批量连接的长度，因此查询之间的竞争较少，死锁的机会也较少。应用程序快速使用并返回连接，因此运行中的应用程序需要较少的数据库连接才能达到相同的吞吐量。

应用程序控制提交，因此它知道何时出现问题。提交点还提供了一个处理回滚的自然点。

尽管如此，控制是以努力和预见为代价的。

开发者必须意识到何时提交更改以及如何构建批次。可能，应用程序可以继续运行，而未提交的更改尚未回滚，导致数据库视图不一致，甚至可能丢失数据。应用程序可能响应较慢。虽然其整体性能可能提高，但立即执行方法的低延迟可能值得提高响应性。

对于许多小型应用程序来说，直接立即访问的策略是有用且合适的。

**Python ORM**

Python 中有许多 ORM，但有两个是重量级的。它们是 SQLObject 和 SQLAlchemy。SQLObject 比 SQLAlchemy 存在的时间要长得多，但后者正在变得越来越受欢迎。虽然对于新手来说更复杂，但在处理实际生产问题时，它的能力要强得多。

**SQLObject**

SQLObject 基于活动记录模式。它对工作单元模式的支持最少，许多人只是直接写入数据库。它默认具有积极的缓存策略，并使用简单的声明性格式来指定模式和映射。它真的希望使用数字键作为数据库记录。

像往常一样，获取包是第一步：

$ easy_install -U SQLObject

Searching for SQLObject

[Reading http://pypi.python.org/simple/SQLObject/](http://pypi.python.org/simple/SQLObject)

...

Processing dependencies for SQLObject

Finished processing dependencies for SQLObject

我使用了一个经典的例子——学校的学生的例子。学生表看起来像图 9-1。

![Image 264](img/index-292_1.png)

![Image 265](img/index-292_2.jpg)

![Image 266](img/index-292_3.jpg)

![Image 267](img/index-292_4.jpg)

9810ch09.qxd 6/4/08 9:47 AM Page 268

**268**

C H A P T E R 9 **■** D ATA B A S E S

**图 9-1.** *学生表*

这个表的模式可能由以下 SQL 生成：

CREATE TABLE student (
ID INTEGER PRIMARY KEY AUTOINCREMENT,
full_name VARCHAR(64) NOT NULL,
username VARCHAR(16) NOT NULL
);

这个表可以这样描述给 SQLObject：

from sqlobject import SQLObject, StringCol

class Student(SQLObject):
username = StringCol(length=16)
fullName = StringCol(length=64)

连接到数据库

下一步是建立与数据库的连接。SQLObject 使用标准的连接 URI 语法：

scheme://[user[:password]@]host[:port]/database[?parameters]

以下是一些示例：



• mysql://jeff:myPasswordHere@localhost/test_db

• postgres://bob@my.host.com/another_db?debug=1&cache=0

• postges:///path/to/socket/db_name

• sqlite:///path/to/the/database

自 0.9 版本起，通用参数如下：

• debug

• debugOutput

• debugThreading

• cache

9810ch09.qxd 6/4/08 9:47 AM Page 269

第 9 章 **■** 数 据 库

**269**

• autoCommit

• logger

• logLevel

由于 SQLite 随 Python 一同发布，我将用它来演示示例。以下代码片段建立了一个 SQLite 连接：

filename = "test_db"

abs_path = os.path.abspath(filename)

connection_uri = 'sqlite://' + abs_path

connection = sqlobject.connectionForURI(connection_uri)

sqlobject.sqlhub.processConnection = connection

你可以将其转换为以下方法：

def sqlite_connect(abs_path):

connection_uri = 'sqlite://' + abs_path

connection = sqlobject.connectionForURI(connection_uri)

sqlobject.sqlhub.processConnection = connection

重要的是，你需要将 `processConnection` 变量设置为正确的连接。如果将其转换为方法，相应的测试如下：

@use_pymock

def test_sqlite_connect():

f = '/x'

uri = 'sqlite:///x'

connection = dummy()

override(sqlobject, 'connectionForURI').expects(uri).\

returns(connection)

replay()

sqlite_connect(f)

assert sqlobject.sqlhub.processConnection is connection

verify()

创建行

新行通过实例化对象来创建。以下是一个简单的测试：s1 = Student(username="jeff", fullName="Jeff Younker") assert s1.username == "jeff"

assert s1.fullName == "Jeff Younker"

不过，还需要进行大量的设置和清理工作。必须创建一个新的数据库文件，并建立与该数据库的连接。在测试结束时，应删除该文件，清除对象缓存以防止其他测试干扰你的测试，最后关闭连接。

9810ch09.qxd 6/4/08 9:47 AM Page 270

**270**

第 9 章 **■** 数 据 库

**■注意** 连接中心的缓存会严重干扰 SQLite 驱动程序，因此测试每次都会生成一个随机命名的新连接。

import random

...

def random_string(length):

seq = [chr(x) for x in range(ord('a'), ord('z')+1)]

return ''.join([x for x in random.sample(seq, length)])

def test_creating_student():

f = os.path.abspath(random_string(8) + '.db')

if os.path.exists(f):

os.unlink(f)

sqlite_connect(f)

try:

**s1 = Student(username="jeff", fullName="Jeff Younker")** **assert s1.username == "jeff"**

**assert s1.fullName == "Jeff Younker"**

finally:

sqlobject.sqlhub.processConnection.cache.clear()

sqlobject.sqlhub.processConnection.close()

del sqlobject.sqlhub.processConnection

os.unlink(f)

运行此代码时，会出现以下错误：

Traceback (most recent call last):

File "/Library/Python/2.5/site-packages/nose-0.10.0-py2.5.egg/nose/case.py", **➥**

line 202, in runTest

self.test(*self.arg)

...

File "/Users/jeff/Library/Python/2.5/site-packages/SQLObject-0.10.0b2-py2.5.egg/**➥**

sqlobject/sqlite/sqliteconnection.py", line 177, in _executeRetry raise OperationalError(ErrorMessage(e))

OperationalError: no such table: student

换句话说，模式尚未定义。测试可以直接创建模式，但这会使它们与单元测试所使用的特定数据库绑定。幸运的是，SQLObject 实例知道如何创建自身。一条命令即可创建这个新表。

修改后的测试方法如下：

def test_creating_student():

f = os.path.abspath('test_db')

if os.path.exists(f):

os.unlink(f)

9810ch09.qxd 6/4/08 9:47 AM Page 271

第 9 章 **■** 数 据 库

**271**

sqlite_connect(f)

try:

**Student.createTable()**

s1 = Student(username="jeff", fullName="Jeff Younker") assert s1.username == "jeff"

assert s1.fullName == "Jeff Younker"

finally:

sqlobject.sqlhub.processConnection.cache.clear()

sqlobject.sqlhub.processConnection.close()

del sqlobject.sqlhub.processConnection

os.unlink(f)



现在测试可以成功运行到结束。不过，代码还很混乱，而且将来还会编写更多这样的测试。可以将设置和清理重构为一个装饰器：**from decorator import decorator**

...

**@decorator**

**def with_sqlobject(tst):**

f = os.path.abspath(random_string(8) + '.db')

if os.path.exists(f):

os.unlink(f)

sqlite_connect(f)

try:

Student.createTable()

**tst()**

finally:

sqlobject.sqlhub.processConnection.cache.clear()

sqlobject.sqlhub.processConnection.close()

os.unlink(f)

**@with_sqlobject**

def test_writing_student():

s1 = Student(username="jeff", fullName="Jeff Younker") assert s1.username == "jeff"

assert s1.fullName == "Jeff Younker"

最终的测试代码简洁得多。前面的代码使用了 `decorator` 模块，这是一个简化装饰器编写的第三方模块。大多数装饰器通常至少涉及创建一个闭包，而且这个闭包几乎总是相同的。下面是一个装饰器，它先打印信息，然后执行被包装的函数：def before(f):

def wrapper(*args, *kw):

print "before"

return f(*args, **kw)

return wrapper

9810ch09.qxd 6/4/08 9:47 AM Page 272

**272**

第 9 章 **■** 数据库

`decorator` 模块提供了必要的闭包机制：

**from decorator import decorator**

...

**@decorator**

**def before(f, *args, **kw)**

print "before"

return f(*args, **kw)

我发现这样得到的装饰器更加清晰，也更容易理解。

将模式定义放在合适的位置

目前只有一个表，但最终会有很多表。每添加一个新表，`with_sqlobject()` 中的模式定义就会增长。这些模式创建信息在程序本身中也可能有用，尤其是在需要安装程序时，因此应该将其放在包含模式声明的文件中。

from sqlobject_ex import create_schema

...

@decorator

def with_sqlobject(**tst**):

f = os.path.abspath(random_string(8) + '.db')

if os.path.exists(f):

os.unlink(f)

sqlite_connect(f)

try:

**create_schema()**

tst()

finally:

sqlobject.sqlhub.processConnection.cache.clear()

sqlobject.sqlhub.processConnection.close()

os.unlink(f)

而 `create_schema()` 方法应该放在 `sqlobject_ex.py` 中：

def create_schema():

Student.createTable()

属性默认值

如果省略了某个学生属性，会发生什么？例如

>>> Student(fullName="Jeff Younker")

会引发以下错误：

9810ch09.qxd 6/4/08 9:47 AM Page 273

第 9 章 **■** 数据库

**273**

Traceback (most recent call last):

...

ValueError: Unknown SQL builtin type: <type 'classobj'> for <class sqlobject.sql**➥**

builder.NoDefault at 0xde05d0>

除非定义了默认值，否则所有属性都是必需的。换句话说，除非使用 `default` 属性另行声明，否则所有属性都被假定为 NOT NULL。以下代码使 `username` 成为可选属性：

class Student(SQLObject):

**username = StringCol(length=16, default=None)**

fullName = StringCol(length=64)

选择对象

SQLObject 有三种从数据库中检索对象的方法。`get()` 方法通过 ID 检索单个对象。属性 `id` 映射到字段 ID。它由 ORM 透明地管理。所有映射的表都必须有一个 ID 字段。

@with_sqlobject

def test_get():

s1 = Student(username="jeff", fullName="Jeff Younker") **s2 = Student.get(s1.id)**

assert s1 is s2

类方法 `select()` 用于选择一个或多个对象。不带参数时，它返回表中的所有实例。

from sets import Set

...

@with_sqlobject

def test_select():

s1 = Student(username="jeff", fullName="Jeff Younker") s2 = Student(username="doug", fullName="Doug McBride") **students = list(Student.select())**

assert len(students) == 2

assert Set(students) == Set([s1, s2])

`select()` 方法接受一个 SQLBuilder 表达式。SQLBuilder 是 SQLObject 的一部分。你可以通过调用 SQLBuilder 来构建 SQL 查询。该包大量使用了运算符重载，因此在简单情况下，查询看起来就像普通的 Python 比较表达式。

@with_sqlobject

def test_select_using_full_name():



s1 = Student(username="jeff", fullName="Jeff Younker") unused_s2 = Student(username="doug", fullName="Doug McBride") **students = Student.select(Student.q.fullName == "Jeff Younker")** assert list(students) == [s1]

9810ch09.qxd 6/4/08 9:47 AM Page 274

**274**

第 9 章 **■** 数据库

类变量 Student.q 包含列描述。这些描述用于 SQLBuilder 查询。上述表达式会转换为以下 SQL 语句：

select * from student where full_name = "Jeff Younker"

对于简单的比较，你永远不需要直接访问 SQLBuilder，但更复杂的表达式则需要更直接的干预。以下代码使用类似 SQL 的表达式来搜索所有全名中包含 *ou* 的学生。

**from sqlobject.sqlbuilder import LIKE**

...

@with_sqlobject

def test_select_using_partial_name():

s1 = Student(username="jeff", fullName="Jeff Younker") s2 = Student(username="doug", fullName="Doug McBride") unused_s3 = Student(username="amy", fullName="Amy Woodward") **students = Student.select(LIKE(Student.q.fullName, '%ou%'))**

assert Set(students) == Set([s1, s2])

selectBy() 方法是一种简洁的查询精确列匹配的方法。关键字指定要比较的属性，值则是用于比较的值。

@with_sqlobject

def test_selectBy_full_name():

s1 = Student(username="jeff", fullName="Jeff Younker") unused_s3 = Student(username="amy", fullName="Amy Woodward") **students = Student.selectBy(fullName="Jeff Younker")**

assert list(students) == [s1]

与 select() 类似，如果不提供任何参数，它将返回整个表：

@with_sqlobject

def test_selectBy_all():

s1 = Student(username="jeff", fullName="Jeff Younker") s2 = Student(username="doug", fullName="Doug McBride") **students = Student.selectBy()**

assert Set(students) == Set([s1, s2])

更新字段

通过简单的赋值来修改值：

@with_sqlobject

def test_modify_values():

s1 = Student(username="jeff", fullName="Jeff Younker") **s1.fullName = "Jeff M. Younker"**

students = Student.selectBy(fullName="Jeff M. Younker")

assert list(students) == [s1]

![Image 268](img/index-299_1.png)

![Image 269](img/index-299_2.jpg)

![Image 270](img/index-299_3.jpg)

![Image 271](img/index-299_4.jpg)

![Image 272](img/index-299_5.png)

![Image 273](img/index-299_6.jpg)

![Image 274](img/index-299_7.jpg)

![Image 275](img/index-299_8.jpg)

9810ch09.qxd 6/4/08 9:47 AM Page 275

第 9 章 **■** 数据库

**275**

删除行

所有 SQLObject 实例都有一个 destroySelf() 方法。调用此方法会从数据库中删除关联的行：

@with_sqlobject

def test_delete():

s1 = Student(username="jeff", fullName="Jeff Younker") **s1.destroySelf()**

students = Student.select()

assert list(students) == []

destroySelf() 方法不会执行级联删除，但可以通过重写此方法来实现。

一对多关系

SQLObject 声明式地指定连接（特别是内连接）。连接的结果会作为实例变量中包含的数组出现。为了演示，我扩展了模式，为每个学生添加了一个电子邮件地址。每个学生可以有多个电子邮件地址（见图 9-2）。

**图 9-2.** *学生与电子邮件地址之间的多对一关系* 新表对应的 SQL 如下：

CREATE TABLE email (

ID INTEGER PRIMARY KEY AUTOINCREMENT,

address VARCHAR(255) NOT NULL,

studentID INTEGER NOT NULL,

FOREIGN KEY studentID REFERENCES student(id)

);

外键

新表在 sqlobject_ex.py 中定义如下：

from sqlobject import ForeignKey, SQLObject, StringCol

...

class Email(SQLObject):

email = StringCol(length=255)

9810ch09.qxd 6/4/08 9:47 AM Page 276

**276**

第 9 章 **■** 数据库

student = ForeignKey('Student')

...

def create_schema():

Student.createTable()

Email.createTable()

ForeignKey 将属性 student 定义为指向 Student 类的链接。当访问此属性时，键 studentID 会被解引用，并且相应的行会被实例化。ID 的处理在底层完成。



@with_sqlobject

def test_email_creation():

s1 = Student(username="jeff", fullName="Jeff Younker") s2 = Student(username="doug", fullName="Doug McBride") e1 = Email(address="jeff@not.real.org", student=s1)

assert e1.student is s1

e1.student = s2

assert e1.student is s2

SQLObject 的外键总是期望以 ID 结尾。这是使用 SQLObject 的缺点之一。底层的外键可以通过属性直接访问：

@with_sqlobject

def test_direct_id_access():

s1 = Student(username="jeff", fullName="Jeff Younker") s2 = Student(username="doug", fullName="Doug McBride") e1 = Email(address="jeff@not.real.org", student=s1)

assert e1.studentID == s1.id

e1.studentID = s2.id

assert e1.student is s2

多重连接

到目前为止，如果代码中有一个 Email 对象，它可以找到关联的 Student 对象，但无法反向查找。MultipleJoin 类提供了这一功能。你可以像这样修改 Student 类：

from sqlobject import ForeignKey, MultipleJoin, SQLObject, StringCol

...

class **Student**(SQLObject):

fullName = StringCol(length=64)

username = StringCol(length=16)

emails = MultipleJoin('Email')

访问 emails 属性会返回一个关联的 Email 对象列表：

9810ch09.qxd 6/4/08 9:47 AM 第 277 页

第 9 章 **■** 数据库

**277**

@with_sqlobject

def **test_multiple_join**():

s1 = Student(username="jeff", fullName="Jeff Younker") e1 = Email(address="jeff@not.real.org", student=s1)

assert s1.emails == [e1]

如果没有对象，则返回一个空列表：

@with_sqlobject

def **test_multiple_join_empty_returns_empty_list**():

s1 = Student(username="jeff", fullName="Jeff Younker") assert s1.emails == []

该属性看起来应该是可变的，但你无法对其进行赋值：

@with_sqlobject

def **test_multiple_join_cant_assign**():

s1 = Student(username="jeff", fullName="Jeff Younker") e1 = Email(address="jeff@not.real.org", student=s1)

try:

s1.emails = [e1]

assert False

except AttributeError:

pass

MultipleJoin 属性是只读的。改变其内容的唯一方法是修改外键：

@with_sqlobject

def **test_changing_a_multiple_join**():

s1 = Student(username="jeff", fullName="Jeff Younker") s2 = Student(username="doug", fullName="Doug McBride") e1 = Email(address="jeff@not.real.org", student=s1)

e2 = Email(address="doug@not.real.org", student=s2)

assert s1.emails == [e1]

e2.student = s1

assert Set(s1.emails) == Set([e1, e2])

多对多关系

学生属于多个班级，班级包含多个学生。这种关系被称为多对多关系。在关系型数据库中，这种关系通过中间表来表达。每个条目本质上是一个指向其所关联表的双端指针（见图 9-3）。

![Image 276](img/index-302_1.png)

![Image 277](img/index-302_2.jpg)

![Image 278](img/index-302_3.jpg)

![Image 279](img/index-302_4.jpg)

![Image 280](img/index-302_5.png)

![Image 281](img/index-302_6.jpg)

![Image 282](img/index-302_7.jpg)

![Image 283](img/index-302_8.jpg)

![Image 284](img/index-302_9.png)

![Image 285](img/index-302_10.jpg)

![Image 286](img/index-302_11.jpg)

![Image 287](img/index-302_12.jpg)

![Image 288](img/index-302_13.png)

![Image 289](img/index-302_14.jpg)

![Image 290](img/index-302_15.jpg)

![Image 291](img/index-302_16.jpg)

9810ch09.qxd 6/4/08 9:47 AM 第 278 页

**278**

第 9 章 **■** 数据库

**图 9-3.** *学生与班级之间的多对多关系* 在 SQLite 中定义这些表的 SQL 语句如下：

CREATE TABLE course (

ID INTEGER PRIMARY KEY AUTOINCREMENT,

name VARCHAR(64) NOT NULL

);

CREATE TABLE student_course_assc (

studentID INTEGER NOT NULL,

courseID INTEGER NOT NULL,

FOREIGN KEY studentID REFERENCES student(ID),

FOREIGN KEY courseID REFERENCES course(ID)

);



仅定义了目标类。中间表隐式地包含在 `RelatedJoin` 声明中。与连接相关的组件以粗体显示：

from sqlobject import ForeignKey, MultipleJoin, **RelatedJoin,** \ SQLObject, RelatedJoin, StringCol

...

def create_schema():

Student.createTable()

Email.createTable()

Course.createTable()

...

9810ch09.qxd 6/4/08 9:47 AM Page 279

第 9 章 **■** 数据库

**279**

class Student(SQLObject):

fullName = StringCol(length=64)

username = StringCol(length=16)

emails = MultipleJoin('Email')

**courses = RelatedJoin('Course')**

...

class Course(SQLObject):

name = StringCol(length=64)

**students = RelatedJoin('Student')**

连接学生和课程

连接语句会创建添加和移除方法。这些方法以被连接的类命名。在 `Student` 类中，它们分别是 `addCourse()` 和 `removeCourse()`。与多重连接一样，该属性返回一个关联对象的列表：

from sqlobject_ex import Course, Email, sqlite_connect, Student, create_schema

...

@with_sqlobject

def test_related_join_add():

s1 = Student(username="jeff", fullName="Jeff Younker") c1 = Course(name="Modern Algebra")

c2 = Course(name="Biochemistry")

s1.addCourse(c1)

s1.addCourse(c2)

assert Set(s1.courses) == Set([c1, c2])

assert c1.students == [s1]

assert c2.students == [s1]

这种关系可以从任意一端建立：

@with_sqlobject

def test_related_join_add_in_other_order():

s1 = Student(username="jeff", fullName="Jeff Younker") c1 = Course(name="Modern Algebra")

c2 = Course(name="Biochemistry")

s1.addCourse(c1)

c2.addStudent(s1)

assert Set(s1.courses) == Set([c1, c2])

assert c1.students == [s1]

assert c2.students == [s1]

关系通过 `remove` *Foo*`()` 方法移除：

9810ch09.qxd 6/4/08 9:47 AM Page 280

**280**

第 9 章 **■** 数据库

@with_sqlobject

def test_related_join_remove():

s1 = Student(username="jeff", fullName="Jeff Younker") c1 = Course(name="Modern Algebra")

c2 = Course(name="Biochemistry")

s1.addCourse(c1)

s1.addCourse(c2)

assert Set(s1.courses) == Set([c1, c2])

c2.removeStudent(s1)

s1.removeCourse(c1)

assert s1.courses == []

assert c1.students == [] and c2.students == []

添加操作可以执行多次，并且会生成多条记录：

@with_sqlobject

def test_related_join_multiple_adds():

s1 = Student(username="jeff", fullName="Jeff Younker") c1 = Course(name="Modern Algebra")

s1.addCourse(c1)

s1.addCourse(c1)

assert s1.courses == [c1, c1]

assert c1.students == [s1, s1]

移除操作会移除所有重复项：

@with_sqlobject

def test_related_join_removing_multiples():

s1 = Student(username="jeff", fullName="Jeff Younker") c1 = Course(name="Modern Algebra")

s1.addCourse(c1)

s1.addCourse(c1)

s1.removeCourse(c1)

assert s1.courses == []

多重关系

两个表之间经常创建多重关系。例如，一个学生可能已注册某门课程，或者已完成某门课程。相应的模式如图 9-4 所示。

![Image 292](img/index-305_1.png)

![Image 293](img/index-305_2.jpg)

![Image 294](img/index-305_3.jpg)

![Image 295](img/index-305_4.jpg)

![Image 296](img/index-305_5.png)

![Image 297](img/index-305_6.jpg)

![Image 298](img/index-305_7.jpg)

![Image 299](img/index-305_8.jpg)

![Image 300](img/index-305_9.png)

![Image 301](img/index-305_10.jpg)

![Image 302](img/index-305_11.jpg)

![Image 303](img/index-305_12.jpg)

![Image 304](img/index-305_13.png)

![Image 305](img/index-305_14.jpg)

![Image 306](img/index-305_15.jpg)

![Image 307](img/index-305_16.jpg)

![Image 308](img/index-305_17.png)

![Image 309](img/index-305_18.jpg)

![Image 310](img/index-305_19.jpg)

![Image 311](img/index-305_20.jpg)

9810ch09.qxd 6/4/08 9:47 AM Page 281

第 9 章 **■** 数据库

**281**

**图 9-4.** *学生可以注册某门课程，也可能已完成某门课程。*

SQLObject 模型被修改以反映这一点：

class Student(SQLObject):

fullName = StringCol(length=64)

username = StringCol(length=16)

emails = MultipleJoin('Email')

**enrolled = RelatedJoin('Course',**

**intermediateTable="enrolled_assc",**

**joinColumn="studentID",**

**otherColumn="courseID",**

**addRemoveName="Enrolled")**



**completed = RelatedJoin('Course',**

**intermediateTable="completed_assc",**

**joinColumn="studentID",**

**otherColumn="courseID",**

**addRemoveName="Completed")**

class Email(SQLObject):

address = StringCol(length=255)

student = ForeignKey('Student')

9810ch09.qxd 6/4/08 9:47 AM Page 282

**282**

第 9 章 **■** 数据库

class Course(SQLObject):

name = StringCol(length=64)

**enrolled = RelatedJoin('Student',**

**intermediateTable="enrolled_assc",**

**joinColumn="courseID",**

**otherColumn="studentID",**

**addRemoveName="Enrolled")**

**completed = RelatedJoin('Student',**

**intermediateTable="completed_assc",**

**joinColumn="courseID",**

**otherColumn="studentID",**

**addRemoveName="Completed")**

与简单的 `RelatedJoin` 一样，第一个参数是与包含类进行关联的类。包含关系的表通过 `intermediateTable` 关键字指定。`joinColumn` 和 `otherColumn` 关键字指定关系表中的列名。`join` 列指向包含类，而 `other` 列链接到被包含类。如果不加干预，`SQLObject` 会根据类名生成 `add` 和 `remove` 方法。`addRemoveName` 关键字则用于提供不同的方法名。

**■注意** 这些定义不必是对称的。如果你的应用程序只会向学生添加课程，并且可以保证永远不会查询课程中包含哪些学生，那么可以在课程中省略相关的关联。

此时，所有涉及 `Course` 实例与 `Student` 实例关联的测试都已失效，需要将其移除。运行测试套件可以指示出哪些测试应该被移除。

新的 `enrolled` 关联及其 `add` 和 `remove` 方法如下所示：

@with_sqlobject

def test_enrollment_add_and_remove():

s1 = Student(username="jeff", fullName="Jeff Younker") c1 = Course(name="Modern Algebra")

s1.addEnrolled(c1)

assert s1.enrolled == [c1]

s1.removeEnrolled(c1)

assert s1.enrolled == []

很明显，这两个新关联指向了不同的表：

@with_sqlobject

def test_enrollment_relations_are_separate():

s1 = Student(username="jeff", fullName="Jeff Younker") c1 = Course(name="Modern Algebra")

c2 = Course(name="Biochemistry")

s1.addEnrolled(c1)

![Image 312](img/index-307_1.png)

9810ch09.qxd 6/4/08 9:47 AM Page 283

第 9 章 **■** 数据库

**283**

s1.addCompleted(c2)

assert s1.enrolled == [c1]

assert s1.completed == [c2]

**SQLAlchemy**

`SQLObject` 专注于让简单的事情变得简单，但困难的事情依然困难。`SQLAlchemy` 需要更多的配置，但它在功能上给予了回报。任意连接或选择语句的结果都可以映射到对象。该包提供了对对象图加载和保存的细粒度控制。它提供了连接池和底层数据库接口。甚至在需要时，生成的 SQL 也可以被自定义查询替换。

可以通过 `easy_install` 获取：

$ easy_install SQLAlchemy

Searching for SQLAlchemy

[Reading http://pypi.python.org/simple/SQLAlchemy/](http://pypi.python.org/simple/SQLAlchemy/)

...

Installed /Users/jeff/Library/Python/2.5/site-packages/SQLAlchemy-0.4.3-py2.5.egg Processing dependencies for SQLAlchemy

Finished processing dependencies for SQLAlchemy

与 `SQLObject` 一样，这里的示例将使用 `SQLite`。由于没有 `SQLObject` 的缓存问题，可以安全地使用内存数据库。应用程序代码定义在 `sqlalchemy_ex.py` 中，测试定义在 `test_sqlalchemy_ex.py` 中。

使用 `SQLAlchemy` 时，设置连接非常简单，以至于不值得将其封装成代码：

from sqlalchemy import create_engine

def test_connection():

engine = create_engine('sqlite:///:memory:')

学生表的模式如图 9-5 所示。该表定义在 `sqlachemy_ex.py` 中。

**图 9-5.** *学生表（再次展示）*

9810ch09.qxd 6/4/08 9:47 AM Page 284

**284**

第 9 章 **■** 数据库

from sqlalchemy import Column, Integer, MetaData, Table, String

schema = MetaData()



```python
student_table = Table('student', schema,
    Column('id', Integer, primary_key=True),
    Column('username', String(16)),
    Column('full_name', String(64)),
)
```

`MetaData` 类描述了一个连接。`Table()` 方法描述了表的模式，并将其与 `MetaData` 对象（称为 schema）关联起来。这种声明方式看起来非常像 SQL 表语句。与 SQLObject 不同，主键的标识和类型不是默认假定的，必须显式声明。

以下测试在已连接的数据库中创建模式：

```python
from sqlalchemy_ex import schema
...
def test_schema_creation():
    engine = create_engine('sqlite:///:memory:')
    schema.create_all(engine)
```

这会创建一个模式，但目前还没有办法修改数据。要完成此操作需要两个步骤。

首先，必须声明一个类，然后将表映射到该类。这种关联是通过表列名和对象属性名之间的对应关系实现的。

```python
from sqlalchemy import Column, Integer, MetaData, Table, String
from sqlalchemy.orm import mapper

schema = MetaData()
student_table = \
    Table('student', schema,
        Column('id', Integer, primary_key=True, nullable=False),
        Column('username', String(16), nullable=False),
        Column('full_name', String(64), nullable=False),
    )

class Student(object):
    def __init__(self, username, full_name):
        self.username = username
        self.full_name = full_name

mapper(Student, student_table)
```

请注意，主键 `id` 是隐式映射的。SQLAlchemy 理解主键的重要性，映射器会自动为您管理它。SQLAlchemy 区分了创建对象和将其保存到数据库这两个操作。在对象被保存之前，`id` 的值为 `None`。

9810ch09.qxd 6/4/08 9:47 AM Page 285

第 9 章 **■** 数据库

**285**

SQLObject 的列默认假定为 `IS NOT NULL`，而 SQLAlchemy 的列则默认假定相反。`nullable` 关键字允许代码更改此设置。在刚刚定义的表里，每一列都显式地将 `nullable` 设置为 `False`。

```python
def test_create_unsaved_student():
    s1 = Student(username="jeff", full_name="Jeff Younker")
    assert s1.username == "jeff"
    assert s1.full_name == "Jeff Younker"
    assert s1.id is None
```

操作数据需要一个会话。会话来自 `Session` 类，而 `Session` 类又由 `sessionmaker()` 函数创建。会话必须在某个时刻绑定到一个数据库引擎，这可以在创建时或创建之后完成。以下测试演示了这两种方法：

```python
from sqlalchemy.orm import sessionmaker
...
def test_getting_a_session():
    engine = create_engine('sqlite:///:memory:')
    schema.create_all(engine)
    Session = sessionmaker(bind=engine, autoflush=True,
                           transactional=True)
    unused_session = Session()

def test_getting_a_session_and_binding_later():
    engine = create_engine('sqlite:///:memory:')
    schema.create_all(engine)
    Session = sessionmaker(autoflush=True, transactional=True)
    Session.configure(bind=engine)
    unused_session = Session()
```

保存一个对象会将其添加到会话中，但会话不会立即将更改刷新到数据库。可以手动强制刷新：

```python
def test_create_and_save_student():
    engine = create_engine('sqlite:///:memory:')
    schema.create_all(engine)
    Session = sessionmaker(bind=engine, autoflush=True, \
                           transactional=True)
    session = Session()
    s1 = Student(username="jeff", full_name="Jeff Younker")
    session.save(s1)
    assert s1.id is None
    session.flush()
    assert s1.id is not None
```

此时，测试方法变得有些笨重，因此重构代码是个好主意。数据库和会话配置被重构到一个新方法中：

9810ch09.qxd 6/4/08 9:47 AM Page 286

**286**

第 9 章 **■** 数据库

```python
def session_from_new_db():
    engine = create_engine('sqlite:///:memory:')
    schema.create_all(engine)
    Session = sessionmaker(bind=engine, autoflush=True,
                           transactional=True)
    return Session()

def test_create_and_save_and_flush_student():
    session = session_from_new_db()
    s1 = Student(username="jeff", full_name="Jeff Younker")
    session.save(s1)
    assert s1.id is None
    session.flush()
    assert s1.id is not None
```



上述代码中需要执行刷新（flush）操作，但在正常运行期间，自动刷新（autoflush）会在适当的时候触发刷新。

下一个测试保存一个学生记录，然后将其检索出来：

def test_retrieve_from_database():

session = session_from_new_db()

s1 = Student(username="jeff", full_name="Jeff Younker") session.save(s1)

f = session.query(Student).filter_by(username="jeff").first() assert f is s1

assert s1.id is not None

很明显，在查询之前立即执行了一次刷新，因为它找到了新记录，并且 `id` 已经被设置。

在事务模式下工作时，需要提交更改才能使其永久生效：

def test_commit_changes():

session = session_from_new_db()

s1 = Student(username="jeff", full_name="Jeff Younker") session.save(s1)

session.commit()

提交会话会在单个事务中刷新所有已保存的更改，关闭该事务，并开始一个新事务。

与 SQLObject 一样，属性映射到数据库中的底层列，并且可以像实例变量一样进行修改：

def test_set_and_modify_database():

session = session_from_new_db()

s1 = Student(username="jeff", full_name="Jeff Younker") session.save(s1)

#

f = session.query(Student).filter_by(full_name=\

"Jeff M. Younker").first()

9810ch09.qxd 6/4/08 9:47 AM Page 287

第 9 章 **■** 数据库

**287**

assert f is None

#

s1.full_name = "Jeff M. Younker" # 在查询之前执行刷新 f = session.query(Student).filter_by(full_name=\

"Jeff M. Younker").first()

assert f is s1

查询

所有查询都以 `query()` 方法开始；这一点之前已经展示过，但并未特别说明。

查询的不同之处在于后续的过滤命令。如果不进行过滤，查询会返回表中的所有行：

def test_query_all_rows():

session = session_from_new_db()

s1 = Student(username="jeff", full_name="Jeff Younker") s2 = Student(username="doub", full_name="Doug McBride") session.save(s1)

session.save(s2)

f = session.query(Student)

assert Set(f) == Set([s1, s2])

选择结果

可以选择结果的一个切片。到目前为止，可能看起来结果是以列表形式返回的。

但事实并非如此；它们实际上是可迭代的结果集。可以通过切片获取子集。所选结果是使用 SQL 的 `LIMIT` 和 `OFFSET` 指令获得的。这使得可以从大型结果集中高效地返回一个有限的子集，而无需传输整个查询。

def test_query_slice():

session = session_from_new_db()

s1 = Student(username="jeff", full_name="Jeff Younker") s2 = Student(username="doub", full_name="Doug McBride") s3 = Student(username="amy", full_name="Amy Woodward") for s in [s1, s2, s3]:

session.save(s)

sliced = session.query(Student)[1:3]

assert [s2, s3] == list(sliced)

assert [s2, s3] != sliced

对单个元素进行切片不会返回结果集；它会立即返回所请求的元素：

def test_query_results_with_index():

session = session_from_new_db()

s1 = Student(username="jeff", full_name="Jeff Younker") s2 = Student(username="doub", full_name="Doug McBride")

9810ch09.qxd 6/4/08 9:47 AM Page 288

**288**

第 9 章 **■** 数据库

session.save(s1)

session.save(s2)

f = session.query(Student)[0]

assert s1 == f

上述测试的数据被重复使用。提取出 `prepare_two_students()` 方法后，得到以下代码：

def prepare_two_students(session):

s1 = Student(username="jeff", full_name="Jeff Younker") s2 = Student(username="doub", full_name="Doug McBride") session.save(s1)

session.save(s2)

return (s1, s2)

def test_query_results_with_index():

session = session_from_new_db()

(s1, s2) = prepare_two_students(session)

f = session.query(Student)[0]

assert f == s1

`all()`、`first()` 和 `one()` 方法用于立即选择结果集的一部分。`all()` 将所有结果作为一个集合返回：

def test_query_results_all():

session = session_from_new_db()

(s1, s2) = prepare_two_students(session)

f = session.query(Student).all()

assert f == [s1, s2]

`first()` 方法返回结果集中的第一个元素。它等同于使用



[0]，但更具表现力。

def test_query_results_first():

session = session_from_new_db()

(s1, s2) = prepare_two_students(session)

f = session.query(Student).first()

assert f == s1

如果查询只返回一个结果，那么 `one()` 方法的行为与 `first()` 类似：def test_query_results_one_with_one_result():

session = session_from_new_db()

(s1, s2) = prepare_two_students(session)

f = session.query(Student).filter_by(username="jeff").one() assert f == s1

如果查询没有精确返回一个结果，那么 `one()` 会引发 `InvalidRequestError`。

9810ch09.qxd 6/4/08 9:47 AM Page 289

**第 9 章 ■ 数据库**

**289**

from nose.util import assert_raises

from sqlalchemy.orm.exceptions import InvalidRequestError

...

def test_query_results_one_raises_error_with_multiple_results():

session = session_from_new_db()

(s1, s2) = prepare_two_students(session)

assert_raises(InvalidRequestError, session.query(Student).one)

使用 SQL 查询进行过滤

在最简单的情况下，`filter()` 方法的工作方式类似于 SQLObject 的 `select()` 方法。在这些情况下，它接受一个参数，该参数是一个用 Python 表达式编写的查询表达式。这些列名来自映射类或相应表对象的 `c` 属性中的列列表。以下测试中的两个查询是等价的：

from sqlalchemy_ex import schema, Student, student_table

...

def test_simple_filter_expressions():

session = session_from_new_db()

(s1, s2) = prepare_two_students(session)

**f = session.query(Student).filter(Student.username == "jeff")** **g = session.query(Student).\**

**filter(student_table.c.username == "jeff")**

**assert list(f) == list(g) == [s1]**

SQLObject 需要从 `SQLBuilder` 库导入 SQL 表达式构造函数。

在 SQLAlchemy 下，这类运算符可以直接从列访问：def test_sql_filter_expressions():

session = session_from_new_db()

(s1, s2) = prepare_two_students(session)

f = session.query(Student).filter(Student.username.like('%ef%'))

assert list(f) == [s1]

`filter()` 也接受原始的 SQL where 表达式。这允许你在需要时生成手动调优的查询。这些查询可以包含会被展开的变量。以下测试中的两个字符串查询是等价的：

def test_simple_literal_sql_filter_expressions():

session = session_from_new_db()

(s1, s2) = prepare_two_students(session)

f = session.query(Student).filter("username = 'jeff'")

g = session.query(Student).\

filter("username = :un").params(un="jeff")

assert list(f) == list(g) == [s1]

9810ch09.qxd 6/4/08 9:47 AM Page 290

**290**

**第 9 章 ■ 数据库**

在第二个查询中，字符串 `:un` 被展开为 `jeff`。这种展开会执行适当的转义。如果你需要在查询中替换变量，请始终使用此形式来抵御 SQL 注入攻击。

通过 `from_statement()` 方法，手动调优更进一步。它接受完整的 SQL from 语句：

def test_from_statement():

session = session_from_new_db()

(s1, s2) = prepare_two_students(session)

query = "SELECT * FROM student WHERE username like :match"

f = session.query(Student).from_statement(query).\

params(match='%ou%').one()

assert f == s2

关键字查询

`filter_by()` 方法直接类似于 SQLObject 的 `selectBy()` 方法。关键字是列名，值将被精确匹配。其用法已经演示过，但这里再提醒一下：

def test_filter_by():

session = session_from_new_db()

(s1, s2) = prepare_two_students(session)

f = session.query(Student).filter_by(username="jeff").one() assert f == s1

链式调用

`query()` 方法生成一个查询对象。每个过滤方法都会生成另一个查询对象作为其结果，因此过滤表达式可以链式连接。链式表达式通过逻辑与（and）组合。

def test_chained_filters():

session = session_from_new_db()

s1 = Student(username="jeff", full_name="Jeff Younker") s2 = Student(username="jeffs", full_name="Jeff Smith") session.save(s1)

session.save(s2)



f = session.query(Student).\

filter(Student.full_name.like('Jeff%')).\

filter_by(username="jeffs").one()

assert f == s2

打印查询对象会显示生成的 SQL：

![图片 313](img/index-315_1.png)

![图片 314](img/index-315_2.jpg)

![图片 315](img/index-315_3.jpg)

![图片 316](img/index-315_4.jpg)

![图片 317](img/index-315_5.png)

![图片 318](img/index-315_6.jpg)

![图片 319](img/index-315_7.jpg)

![图片 320](img/index-315_8.jpg)

9810ch09.qxd 6/4/08 9:47 AM 第 291 页

第 9 章 **■** 数据库

**291**

>>> print session.query(Student).filter_by(username="fool") SELECT student.id AS student_id, student.username AS**➥**

student_username, student.full_name AS student_full_name

FROM student

WHERE student.username = :student_username_1 ORDER BY student.id

一对多关系

一对多关系及其共轭的多对一关系是从一对多这一侧指定的。在 SQLObject 中，外键会自动生成相应类型的实例，而在 SQLAlchemy 中，在从关联表建立连接之前，只能获取到键值。这种关系通过映射器（mapper）来声明。本示例所用的模式如图 9-6 所示。

**图 9-6.** *email 表指向 student 表。*

这里添加了 email 表，但尚未建立一对多关系： from sqlalchemy import Column, **ForeignKey,** Integer, MetaData, \ Table, String

from sqlalchemy.orm import mapper

schema = MetaData()

student_table = Table('student', schema,

Column('id', Integer, primary_key=True),

Column('username', String(16), nullable=False),

Column('full_name', String(64), nullable=False),

)

**email_table = Table('email', schema,**

**Column('id', Integer, primary_key=True),**

**Column('address', String(255), nullable=False),**

**Column('student_id', Integer, \**

**ForeignKey('student.id'), nullable=False),**

**)**

9810ch09.qxd 6/4/08 9:47 AM 第 292 页

**292**

第 9 章 **■** 数据库

class Student(object):

def __init__(self, username, full_name):

self.username = username

self.full_name = full_name

**class Email(object):**

**def __init__(self, address):**

**self.address = address**

mapper(Student, student_table)

**mapper(Email, email_table)**

以下测试表明，外键并不会自动生成一个指向关联 Student 实例的属性：

def test_email_doesnt_have_student_attribute():

e1 = Email(address="jeff@not.real.com")

assert_raises(AttributeError, getattr, e1, 'student')

针对 student 表的 mapper() 指令建立了 Student 与 Email 之间的一对多关系：

from sqlalchemy.orm import mapper, **relation**

...

mapper(Student, student_table, properties={

'emails': relation(Email, backref="student")

})

之前的测试现在会失败，因此将其改为验证该属性存在的测试：

def test_email_now_has_student_attribute():

e1 = Email(address="jeff@not.real.com")

assert e1.student is None

现在，可以从连接的任意一端建立关系。在 Student 端，一对多连接表现为一个列表，这与 SQLObject 类似——但在 SQLObject 中它是一个只读属性。不过在这里它是可写的，向其中添加对象会为被添加的对象设置相应的外键：

def test_email_adding_via_one_to_many_side():

session = session_from_new_db()

s1 = Student(username="jeff", full_name="Jeff Younker")

e1 = Email(address="jeff@not.real.com")

session.save(s1)

s1.emails.append(e1)

9810ch09.qxd 6/4/08 9:47 AM 第 293 页

第 9 章 **■** 数据库

**293**

session.flush()

assert s1.emails == [e1]

assert e1.student == s1

如前所述，从另一个方向也能正常工作：

def test_email_adding_via_many_to_one_side():

session = session_from_new_db()

s1 = Student(username="jeff", full_name="Jeff Younker")

e1 = Email(address="jeff@not.real.com")

session.save(s1)

e1.student = s1

assert s1.emails == [e1]

assert e1.student == s1



元素也可以像操作普通列表一样从连接属性中删除。如果 email 表中的外键允许为空，那么以下测试将能通过：

def test_email_removing_via_many_to_one_side():

session = session_from_new_db()

s1 = Student(username="jeff", full_name="Jeff Younker")

e1 = Email(address="jeff@not.real.com")

session.save(s1)

s1.emails.append(e1)

session.flush()

del s1.emails[0]

session.flush()

assert s1.emails == []

**多对多关系**

与一对多关系类似，创建最简单的多对多关系比使用 SQLObject 要稍微复杂一些，因为中间表必须显式地描述。

这里描述的 schema 如图 9-7 所示。

course_table = Table('course', schema,

Column('id', Integer, primary_key=True),

Column('name', String(64), nullable=False),

)

enrolled_assc_table = \

Table('enrolled_assc', schema,

Column('student_id', Integer, ForeignKey('student.id')),

Column('course_id', Integer, ForeignKey('course.id')),

)

...

![Image 321](img/index-318_1.png)

![Image 322](img/index-318_2.jpg)

![Image 323](img/index-318_3.jpg)

![Image 324](img/index-318_4.jpg)

![Image 325](img/index-318_5.png)

![Image 326](img/index-318_6.jpg)

![Image 327](img/index-318_7.jpg)

![Image 328](img/index-318_8.jpg)

![Image 329](img/index-318_9.png)

![Image 330](img/index-318_10.jpg)

![Image 331](img/index-318_11.jpg)

![Image 332](img/index-318_12.jpg)

![Image 333](img/index-318_13.png)

![Image 334](img/index-318_14.jpg)

![Image 335](img/index-318_15.jpg)

![Image 336](img/index-318_16.jpg)

9810ch09.qxd 6/4/08 9:47 AM Page 294

**294**

第 9 章 **■** 数据库

class Course(object):

def __init__(self, name):

self.name = name

...

mapper(Course, course_table, properties={

'enrolled': relation(Student, **secondary=enrolled_assc_table**)

})

**图 9-7.** *学生选修课程。*

关键字 `secondary` 表示这是一个多对多关系。与 SQLObject 不同，在声明关系时无需描述这个中间类的细节，因为这在表定义中已经完成了。

上述声明仅创建了从 Course 对象到 Student 对象的链接。

要创建从 Student 对象回到 Course 对象的链接，必须使用 `backref` 关键字：

mapper(Course, course_table, properties={

'enrolled': relation(Student,

secondary=enrolled_assc_table,

backref='enrolled')

})

现在，可以从任意一侧查看该关系，如下一个测试所示。接下来的几个测试需要一对 Course 实例，因此你将创建一个方法来准备所需的测试数据。

from sqlalchemy_ex import **Course**, Email, schema, Student, student_table

...

def prepare_two_courses(session):

c1 = Course('Modern Algebra')

c2 = Course('Biochemistry')

9810ch09.qxd 6/4/08 9:47 AM Page 295

第 9 章 **■** 数据库

**295**

session.save(c1)

session.save(c2)

return (c1, c2)

def test_enrolled_adding():

session = session_from_new_db()

(s1, unused_s2) = prepare_two_students(session)

(c1, c2) = prepare_two_courses(session)

s1.enrolled.append(c1)

c2.enrolled.append(s1)

session.flush()

assert Set(s1.enrolled) == Set([c1, c2])

assert c1.enrolled == [s1]

assert c2.enrolled == [s1]

**查询关系**

SQLAlchemy 比 SQLObject 提供了更好的关系查询支持。这是通过 `join()` 查询方法实现的：

def test_select_student_by_course():

session = session_from_new_db()

(s1, s2) = prepare_two_students(session)

(c1, c2) = prepare_two_courses(session)

s1.enrolled.append(c1) # 课程 "Modern Algebra"

s2.enrolled.append(c2) # 课程 "Biochemistry"

session.flush()

f = session.query(Student).join('enrolled').\

filter(Course.name=="Biochemistry").one()

assert f == s2

**删除操作**

删除操作通过 session 的 `delete()` 方法来调度：

def test_delete_student():

session = session_from_new_db()

(s1, s2) = prepare_two_students(session)

session.flush()

session.delete(s1)

students = session.query(Student).all()

assert students == [s2]



默认情况下，删除操作不会级联。删除与其他实体关联的实体会留下孤立记录和悬空的外键。级联删除是关系的一种属性，通过 `cascade` 关键字声明：

9810ch09.qxd 6/4/08 9:47 AM 第 296 页

**296**

第 9 章 **■** 数据库

def test_delete_cascade():

session = session_from_new_db()

s1 = Student(username="jeff", full_name="Jeff Younker")

e1 = Email(address="jeff@not.real.com")

session.save(s1)

s1.emails.append(e1)

session.flush()

session.delete(s1)

session.flush()

email = session.query(Email).all()

assert email == []

在设置双向关系的级联删除时，应密切关注哪个对象是期望的父对象。

**深入探索 SQLAlchemy**

我试图涵盖使用 SQLAlchemy 所需的最基本知识。关于它，完全可以写一整本书。

幸运的是，它有出色的文档。文档既简洁清晰，又内容详实。

值得进一步研究的主题包括：

• 构建 SQL 表达式
• 使用原始连接作为更好的 DBI 层
• 从关系中返回自定义集合
• 加载策略
• 将类映射到任意查询结果
• 将类映射到多个表
• 表继承

**构建数据库**

敏捷开发意味着短迭代周期。在短迭代中更新数据库需要自动化。没有时间手动调整开发环境、QA 环境和生产环境之间的变更。唯一合理的方式是在整个过程中使用相同的系统。

数据库由模式（schema）和测试数据组成。数据库设置必须包含两者——然而，模式与测试数据必须可分离。模式将进入 QA 和生产环境，但测试数据不会。用于在开发环境中生成数据库的相同机制，也必须用于在 QA 和生产环境中生成数据库。否则，开发流程前期产生的变更将不得不适应后期使用的机制和流程。这会导致错误、延迟和浪费精力。

9810ch09.qxd 6/4/08 9:47 AM 第 297 页

第 9 章 **■** 数据库

**297**

数据库模式是源代码的一部分。代码依赖于特定的模式版本。如果应用程序代码无法访问数据库，那么其中存储的数据可能毫无价值。没有运行相应模式版本的数据库，代码便毫无用处；而没有相应的代码，数据库中的信息也毫无用处；两者密不可分。由于数据库模式是代码库的一部分，它由团队共同拥有，并进行版本控制。

尽管数据库的修改次数更多，但在整个过程中使用相同的迁移机制意味着需要投入更少的运维工作。Martin Fowler 曾提到过一个拥有 30 名开发人员和 1 名 DBA 的项目。他还指出，许多项目通过让具备数据库技能的开发人员替代专职 DBA，从而减少了专职 DBA 的数量。

敏捷数据库开发所涉及的大部分工作，都集中在数据库与单个应用程序紧密耦合的组织中。一些生产环境拥有服务于多个应用程序的数据库。老牌金融机构就是这种情况，潜在的医疗记录系统也是如此。在这些情况下，数据库模式可能不会随单个应用程序一起迁移。在这些领域所做的工作较少，但为管理增量式数据库变更而开发的技术仍然可以应用于它们。

**测试**

与数据库交互的程序具有共同要素，测试每个要素需要不同的方法。这些要素包括：

• 应用程序与映射层的交互
• 映射层与数据库的交互
• 应用程序与数据库之间的功能交互
• 嵌入式代码
• 数据库迁移



*应用层与映射层的交互*通常最容易通过常规的单元测试隔离技术来处理；映射后的对象通常可以用替身来替代。

在测试较大的子系统时，假数据库可能很有用，尽管嵌入式数据库和内存数据库的存在减少了对它们的需求。

*映射层与数据库的交互*通常受益于使用某种真实数据库。在集成之前，可以识别或验证各种目标数据库之间的行为差异。要做到这一点，需要为每个开发人员提供可用的运行实例。如今，多 CPU 的桌面计算机拥有足够的性能来运行多个虚拟机，这些虚拟机可以承载“真正的”数据库，例如 Oracle、Microsoft SQL Server 或 Sybase。对于映射层的基本健全性检查，使用像 SQLite 这样的工具通常就足够了。

**■警告** 绝不应针对生产数据库进行任何开发工作。这是灾难的根源。错误很容易破坏生产数据；成功的修改会使数据库脱离已知状态，这有可能破坏自动化。如果某个问题无法在开发或质量保证环境中复现，那就表明开发和质量保证资源存在问题。

9810ch09.qxd 6/4/08 9:47 AM 第 298 页

**298**

第 9 章 **■** 数据库

*应用程序与数据库之间的功能交互*通过使用真实数据库来处理。如前所述，虚拟机对此很有用。事实上，我知道有几个组织，其整个生产网络的缩略版本运行在每个开发人员的桌面上。在接下来的几年里，我预计这种完整的环境模拟会变得更加普遍。

*嵌入式代码*指的是在数据库中运行的代码。触发器和存储过程是最常用的嵌入式代码类型。测试这类代码的唯一方法是使用一个真实的数据库。

数据库迁移必须针对其目标数据库进行测试。这些迁移必须同时针对数据库模式和真实数据集进行测试。如何做到这一点构成了本章剩余部分的主要内容。

**重构**

重构是对数据库进行的、旨在改善其结构的修改。与代码重构一样，这些是增量式的变更。它们可以应用于现有数据库，以达到期望的最终状态。与源代码重构不同，它们还必须考虑数据。

如果你幸运的话，可以在软件升级和当前数据库重构期间，将数据库完全关闭。如果你在 7x24 小时的环境中工作，或者有多个应用程序使用同一个数据库，那么这通常是不可能的。在这些情况下，重构必须分两步进行。

第一步调整数据库，使得应用程序的旧版本和新版本都能继续与新数据库协同工作。这被称为过渡期。

在此期间，依赖于旧模式的应用程序会被升级。

一旦应用程序升级完成，就不再需要与旧模式兼容。此时可以安全地将数据库转换到最终状态。

考虑将列名从 Foo 重命名为 Bar。当应用此变更时，会添加一个新列 Bar。应用程序代码或数据库机制会镜像 Bar 和 Foo 之间的变更，以便旧代码继续运行。一旦所有正在运行的应用程序都引用了 Bar，镜像机制就会被关闭，列 Foo 就会被移除。

几乎所有真实的生产数据库环境都是增量升级的，因此重构符合数据库管理员（DBA）的自然操作模式。

“但是我在 Foo 服务器上运行一个 Java 集群，它会一次性切换所有已部署的版本！”不，它不会。我所见过的每一种 Java 集群机制都是在旧连接终止后切换到新版本。连接到每台机器的连接终止速率是不同的。

这意味着集群中的每个成员会在不同的时间切换到你的应用程序的新版本。结果是，通常会有几秒钟的时间，你的集群中一部分运行着版本 n，而另一部分运行着版本 n+1。

**迁移**

所有开发人员的数据库应该保持同步。这可以通过两种方式之一实现：要么从中心位置更新每个开发人员的实例，要么通过构建过程重建数据库。这两种方式也并不互斥。

我更喜欢第二种方式，即通过构建过程重建数据库。中央权威数据源的迁移是必须完成的，因此它需要以可复现的方式进行。如果它能被完成一次，那么它就能被完成多次，并且只需要一种机制。

在过去的几年里，关于如何执行数据库迁移开始形成共识。数据库会记录它当前运行的架构版本。开发人员编写一组指令，描述如何从一个版本升级到下一个版本。一个工具会查询数据库的当前版本和目标版本，确定需要应用哪组指令，然后应用它们。

这些指令从不手动应用——只通过自动化方式应用。它们在发布时被批量应用到生产环境。通常，还会提供回滚脚本，以便在需要时可以回滚生产数据库。

**指令**

生成迁移指令主要有两种体系：使用*显式迁移*，开发人员声明将要执行的步骤。在某些情况下，这是通过 XML 声明完成的。在其他情况下，是通过 DSL（例如 Rails Migrations）完成的。有时是用应用程序语言代码完成的，而通常是用原始 SQL 完成的。前三种技术的优点是数据库无关性。

最后一种技术则不是，但它的优点是能直接访问许多数据库特性，包括应用安全性。

使用*派生迁移*，指令是根据目标架构与当前架构之间的差异推导出来的。有时目标状态编码在完整的架构中。更常见的是，它位于 DSL 中，XML 是其中一种比较常见的格式。

在某些系统中，差异是通过比较目标架构与数据库本身来推导的。

派生迁移很有吸引力，但在实践中，经验丰富的开发人员似乎对它们非常谨慎。即使派生迁移有效，数据迁移代码通常仍然需要编写。必须提供一个用于运行这些代码的框架，而这正是运行显式迁移所必需的框架。如果你已经有了一个，为什么还要用另一个来使其复杂化呢？显式迁移还提供了对迁移过程代码进行审查的机会。

**对迁移进行编号和回放**

在最简单的情况下，迁移脚本按照单调递增的整数序列（1, 2, 3 等）进行编号。数据库会记录最近应用的脚本。所有编号低于该值的脚本都被认为已经应用，而高于该值的则没有。当进行迁移时，当前版本和目标版本之间的所有脚本都会被回放，并记录最后一个脚本的编号。

这种简单的编号序列适用于在单个代码线上工作的小团队。

当这两个假设不成立时，序列编号也会失效。编号现在成了一种稀缺资源，开发人员必须协调对它们的访问。当发生合并时，重复的编号会发生冲突，迁移脚本必须重新编号，如果它们已经被应用到共享资源上，那可就麻烦了。出错的可能性会迅速变得很大。



解决方案是使用碰撞概率较低的数字：时间戳。它们是单调递增的整数，两个人恰好选择同一秒创建迁移文件的可能性很小。迁移系统也无需了解这些数字代表什么，因为它们只是一种特殊的整数。一个典型的时间戳可能是 20080204080953（2008 年 2 月 4 日，08:09:53）。

不过，这并不能完全解决合并问题。考虑这样一种情况：一个分支已经应用到数据库，而另一个分支被合并进来。这两个分支是同时开发的，因此它们的时间戳是交错排列的。这些迁移很可能是相互独立的，所以你应该能够成功地将它们依次执行。

当某些新合并的迁移版本低于当前版本时，问题就出现了。在尝试进行新的迁移时，这些迁移将不会被执行。这可以通过追踪所有已应用的修订版本（而不仅仅是最近应用的修订版本）来解决。当进行迁移时，会确定目标版本，查阅已应用的迁移列表，然后将所有低于目标版本的未应用迁移应用到数据库中。

**迁移机制的放置位置**

应用迁移可以被视为安装程序的一部分、应用程序的一部分，或者是一个专门管理数据库升级的特殊应用程序的职责。这完全取决于你正在使用的应用程序及其预期用途。除了集群应用程序的情况外，我没有特别强烈的看法。在这些环境中，协调部署是一个主要难题，我认为迁移职责应归属于应用程序或一个专门的数据库迁移管理应用程序。无论你将其放在哪里，都需要一个机制来管理迁移尝试。

**DBMigrate：一种迁移机制**

编写迁移机制本身是件痛苦的事。虽然看起来不是特别复杂，但它有许多需要处理的边界情况。这个问题在 Ruby 世界中已经通过 Rails Migrations 得到了解决。在 Java 世界中，PatchDB 是一个著名的例子，此外还有很多其他方案。Python 世界此前一直没有这样的机制……直到现在。在为我的雇主工作期间，我不得不编写一个这样的机制，我的一个熟人也编写了一个。我结合了我的代码和他的代码中的一些方面，并发布了 DBMigrate。

使用 DBMigrate

DBMigrate 通过 `easy_install dbmigrate` 安装。迁移和测试数据被编写为 Python 包。这些迁移可以通过以下方式应用：

*   命令行工具
*   Setuptools 指令
*   在你的程序中嵌入引擎
*   单元测试

该工具支持测试数据导入。已应用的迁移会被单独追踪，而不是使用单个计数器。该应用程序支持数据库的引导启动和完全拆除。迁移是显式的，它们被编写为原始 SQL、Python 函数，或两者的混合。不同类型的数据库可以有不同迁移；

MySQL 可能有一套迁移，而 SQLite 则有另一套。在这种情况下，MySQL 可能会设置用户权限。SQLite 没有用户权限，因此这些迁移会被跳过。

从头开始

数据库必须先创建才能使用。对于 SQLite 来说，这不是问题——文件就是数据库。然而，对于其他数据库，DBMigrate 必须能够以拥有创建数据库权限的用户身份连接，并且在许多情况下，还需要能够授予权限。DBMigrate 称此用户为*管理员用户*；管理员用户有一个关联的管理员密码。这与在生产环境或测试期间将连接到数据库的应用程序用户是不同的。

在整个应用程序中，会引用以下关键字：

`scheme`：数据库连接方案（例如，`sqlite` 或 `mysql`）。
`admin_user`：拥有创建数据库、创建用户和授予权限权限的数据库用户。
`admin_pw`：管理员用户的密码。
`user`：应用程序连接时使用的数据库用户。在运行迁移之前，此用户可能不存在。如果省略，则假定与 `admin_user` 相同。
`pw`：应用程序用户的密码。如果省略，则假定与 `admin_pw` 相同。
`db`：要创建的数据库的名称。
`host`：数据库服务器运行的主机名。
`port`：数据库服务器监听的端口号。
`socket`：数据库监听的套接字路径。
`versiontable`：包含已应用修订版本的表名。

这些值通过字典传递给迁移脚本。这是一组数据库的*扩展*。

创建迁移

第一个迁移必须始终设置记录表。迁移存储在表中。

```
$ python ./setup.py make_migration --package apptest.db.schema**➥**
--name create_db
Migration apptest.db.schema.migrate_20080218151301_create_db created.
$ more apptest/db/schema/migrate_20080218151301_create_db.py
# Migration template created by DBMigrate at 2008/02/18 at 15:13:01 UTC.
migration = []
```

迁移被指定为一个原子列表。原子是元组。原子的第一个组件是执行升级的单个 SQL 语句。第二个组件是撤销第一个操作的单个 SQL 语句。两者都可以是空字符串或 `None`。

升级时，原子按从第一个到最后一个的顺序应用。降级时，则按相反顺序应用。

下面是一个示例迁移，用于创建本章前面提到的 `student` 表。我认为在这种情况下，为了可读性而打破惯例是值得的。

```
migration = [("""
CREATE TABLE student (
    id INTEGER PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(64) NOT NULL,
    username VARCHAR(16) NOT NULL
)
""", """
DROP TABLE student
"""),
]
```

迁移字符串在执行前会被扩展。这是通过使用命名参数（例如 `%(foo)s`）的 Python 字符串扩展来完成的。具体的扩展集取决于所构建的数据库类型。SQLite 仅使用最小的扩展集：`scheme` 和 `versiontable`。具有多个账户的数据库将始终扩展 `user` 和 `pw`。具有多个数据库的数据库服务器还会扩展 `db`。

```
migration = [("""
**CREATE TABLE %(db)s.student (**
    id INTEGER PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(64) NOT NULL,
    username VARCHAR(16) NOT NULL
)
""", """
**DROP TABLE %(db)s.student**
"""),
]
```

迁移也可以是函数。这些函数接收一个 SQLAlchemy 连接参数。该函数可选地接受一个扩展字典。迁移函数和迁移字符串可以自由混合使用。

```
def my_data_migration_up(connection, expansions):
    # This just happens to accept an expansions dictionary
    pass

def my_data_migration_down(connection):
    pass
```


