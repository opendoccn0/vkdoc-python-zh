

![](img/978-1-4842-4533-0_CoverFigure.jpg)

ISBN 978-1-4842-4532-3 e-ISBN 978-1-4842-4533-0 [`doi.org/10.1007/978-1-4842-4533-0`](https://doi.org/10.1007/978-1-4842-4533-0) © Sloan Kelly 2019 Standard Apress 本书中可能出现商标名称、标识和图像。为避免在每次出现商标名称、标识或图像时都使用商标符号，我们仅在编辑风格下使用这些名称、标识和图像，以维护商标所有者的利益，且无意侵犯商标权。本出版物中使用的商品名称、商标、服务标记及类似术语，即使未明确标识，也不应被视为对其是否受专有权利保护的表达。尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能存在的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的担保。本书通过 Springer Science+Business Media New York 在全球图书贸易中发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家特拉华州公司。

*献给安娜玛丽*

引言

本书面向任何想学习如何编写游戏程序的人。它特别适合希望在树莓派上学习 Python 和 PyGame 的学生。虽然并非必需，但本书主要针对树莓派计算机进行了优化。

Python 编程语言非常适合初学者和专家。你在本书中学到的技能也很容易迁移到其他计算机语言。

如果你不熟悉树莓派，有几本不错的电子书指南可以帮助你入门，包括我写的《树莓派切片》，可在各大电子书零售商处购买。

本书假设你熟悉树莓派计算机，并且已安装树莓派基金会推荐的 Raspbian 操作系统。Raspbian 是基于 Debian Linux 操作系统专为树莓派构建的发行版。该发行版包含所有软件开发工具包（SDK），其中包括一个包含 PyGame 的 Python SDK。如果你没有安装 Raspbian，则必须确保系统上已安装 Python 和 PyGame。

没有树莓派？别担心，你仍然可以学习 Python 和 PyGame。本书中的代码可以在安装了 Python 和 PyGame 的其他操作系统上运行；Python 是一种平台无关的语言。

你可以从 [`www.python.org`](https://www.python.org) 获取更多信息并下载 Python 版本。PyGame 可以从 [`www.pygame.org/`](https://www.pygame.org/) 获取。

本书中的项目使用了 Ari Feldman 的 SpriteLib 中的精灵图。

## 本书的组织方式

本书按章节组织，涵盖以下内容：

*   Python 语言简介
*   Python 中的容器
*   IDLE 集成开发环境
*   PyGame 库简介
*   设计你的游戏
*   用户自定义函数
*   文件输入/输出
*   面向对象设计与编程
*   模型-视图-控制器设计模式
*   有限状态机
*   与电子设备交互

本书包含五个完整的游戏项目，所有代码和资源均可在网站 [`www.sloankelly.net/`](http://www.sloankelly.net/) 上找到。这五个游戏是：

*   打砖块
*   贪吃蛇
*   太空入侵者
*   模仿者
*   沙发问答

全书包含许多代码行，你可以输入这些代码来让计算机执行操作，或向文件添加文本。在书中，这些代码行将如下所示：

```
print 'hello world'
```

Python 使用空白字符（尤其是制表符）来表示代码块。由于这是一本电子书，无法预知制表符在你的设备上如何渲染，而空白字符对 Python 非常重要，因此请记住使用“Tab”键按如下方式缩进代码行：

```
name='Sloan'
if (name=='Sloan'):
    print ('Hello', name)
```

以“print”开头的行已使用“Tab”键缩进。

需要在终端等命令窗口中输入的操作系统命令将以“$”符号开头：

```
$ ls -al
```

文本中包含了屏幕截图和其他图形来说明输出，但当只有文本时，它将显示在一个框中，如下所示：

> *这是命令的输出。*
> 
> *它可以显示在一行或多行上。*

最后，任何重要内容都会出现在如下格式的注释中：

> *请留意此消息*

致谢

我要感谢 Divya Modi、Spandana Chatterjee 以及 Apress 的整个团队，感谢他们给我机会撰写本书的第二版。特别感谢 Divya 在整个过程中让我保持信息同步。我还要感谢 John Watson 在审阅文本时提供的反馈。

同时感谢 Eben Upton，他给了我们这台可以用来制作游戏和探索电子设备的小机器；感谢 Pete Shinners 创建了 PyGame，并感谢社区一直维护它。最后，衷心感谢 Guido van Rossum 设计了优秀的 Python 语言，亲爱的读者，你即将学习并享受这门语言。

### 关于作者与技术审稿人

### 关于作者

### 关于技术审稿人

