# 11. Python 游戏开发

我们专门用一章来讨论如何用 Python 制作电子游戏，这再合适不过了——毕竟，正是这份兴趣让我在多年前还是个孩子时，就开始了编程之旅。自那时起，情况已经发生了巨大变化；当时的电脑游戏还是基于文本的，仅有的图像要么是质量极差的图形，要么更糟，是用 ASCII 字符拼凑出来的。

就连音效也非常简陋：无非是单音调的“嘟”、“哔”和“啵”声。至于动画？嗯，严格来说它们确实存在——想了解我那个时代真正高科技电脑游戏的典范，可以去 YouTube 上找找像《卡门·圣地亚哥在哪里？》以及我最爱的《俄勒冈小径》这类游戏的视频。

去吧，我等着。笑完了？很好，我们继续。

这并不是说当时没有质量更好的电子游戏。雅达利（Atari）那时已经存在很久了，任天堂娱乐系统（NES）、世嘉（Sega）和康懋达（Commodore）也都已问世。我甚至拥有一台任天堂游戏机，并对当时高科技的 8 位图形和尖端音效惊叹不已。

尽管那些游戏很棒——其中一些至今仍经久不衰，比我 PS5 上运行的许多游戏更有趣——但这些主机游戏缺少了我电脑游戏所拥有的一点：我能够破解它们，更重要的是，能在电脑上创建自己的版本。

现在情况不同了。如果你愿意，可以为主流游戏机购买开发者套件，只要拥有合适的资源和技能，就能开始开发自己的游戏。这些游戏最终能否在游戏商店中面世，谁也说不准，但关键在于，如今从技术上讲，你确实可以制作主机游戏了。

而在那个年代，以我当时年龄，是做不到的。

电子游戏是学习计算机编程技能的好方法。只要游戏足够复杂，你就能真正施展编程才华。你会以平时可能想不到的方式运用代码，而且在编写游戏代码之前，必须仔细规划——这部分至关重要，尤其是当你创作一个带有故事情节的游戏时。

但对我来说更重要的是，电子游戏能够激发一个人的热情。我希望，即使本书中其他内容没能点燃你的想象力或让你对编程感到兴奋，那么制作自己的游戏一定能做到。

即使你完全没有制作游戏的欲望，而是对安全、桌面应用、数据科学或 Web 框架更感兴趣，我仍然鼓励你跟随本章内容学习。虽然不会涉及大量深入的编码，但我们确实会涵盖一些游戏之外也能使用的概念，比如处理声音、图像，甚至动画。

此外，每个英雄都需要尽可能多地了解自己的能力。我的意思是，人们说超人能一跃跳过摩天大楼，但你见过他这么做几次呢？

不过，也许有一天他再也飞不起来了（也许他丢了飞行员执照），到那时，他又该如何登上楼顶，去阻止那只大脑发达的大猩猩在大都会市中心举办那场酷炫但极其邪恶的屋顶派对呢？

## Python 游戏开发

诚然，提到电子游戏编程，Python 并不是你首先想到的语言。尽管如此，它确实被用于一些大型游戏中——《战地》就是一个很好的例子，这款在 PC 和主机上运行的游戏就使用了 Python。

如果你真的想成为一名游戏开发者，你需要尽可能多地学习 C++ 和 Java。这是目前大多数游戏使用的两种顶级语言。其他语言，比如用于 Unity 的 C#（可通过 Python 扩展），也有使用，但说真的，你应该把重点放在 C++ 上，尤其是如果你想同时涉足主机和 PC 游戏开发的话。

如果你计划开发基于网页的游戏，那么你需要掌握 HTML5、CSS3、JavaScript 和 SQL（一种数据库语言）。

当然，你可以用多种语言开发游戏，但这里列出的都是重量级选手。

尽管如此，如果你想学习核心概念，甚至制作自己的游戏——无论是为了娱乐、与朋友分享，还是作为作品集的一部分——Python 都是一个相当不错的选择。Python 比 C++ 容易学得多，而且如果你已经读到了本书的这个位置，说明你已经对编程基础有了相当不错的掌握。

Python 还有一个非常实用的 `pygame` 模块，我们在本书前面已经安装过。它实际上是一系列不同模块的集合，让你能够用 Python 创建自己的游戏和动画。

由于这是一本关于 Python 的书，我们将重点介绍如何用 Python 创建游戏；但我不希望你忽略一个事实：一旦你掌握了 Python，还应该将其他语言加入你的技能库。

### 你能用 Python 编写的游戏类型

用 Python 能创建的游戏*类型*实际上没有限制——至少在理论上是这样。你可以制作角色扮演游戏（RPG）、第一人称射击游戏（FPS）、平台游戏、解谜游戏等等。这些游戏可以是基于文本的，也可以是简单图形、声音和文本的混合体，可以是动画、2D 横向卷轴游戏（想想 NES 上的《魂斗罗》），甚至可以是 3D 游戏。

如果你想拓展到制作 3D 游戏，你需要学习一些额外的技术，比如 Panda3D（[`www.panda3d.org/`](http://www.panda3d.org/)）。我们不会在这里深入探讨游戏开发，但要知道这个选项是存在的。

虽然 Python 能帮你制作出很棒的游戏，但那些真正资源密集型的游戏——需要大量内存和处理能力的游戏——更适合用 C++ 来创建，因为 C++ 能让你更直接地访问处理器和图形硬件。

要真正了解你能用 Python 开发哪些类型的游戏——特别是我们将在本章中介绍的、能用 `pygame` 模块编程的游戏类型——请访问 Pygame 官方网站的项目库，浏览那里托管的大量游戏：[`www.pygame.org/tags/all`](http://www.pygame.org/tags/all)。

你可以按类型、使用的库等条件查看 Python 程序员开发的游戏。这是一个获取创意和灵感的好地方，同时也能玩一些游戏，享受很多乐趣！

### Pygame 简介

如果你一直跟着本书的进度，我们已经安装好了 `pygame` 模块，但别担心——我们会再次介绍安装方法，以防你跳过了那部分，或者想重新学习如何安装。

不过，首先我们应该简单谈谈 Pygame 的历史以及它到底是什么。

虽然我们把 `pygame` 称为一个模块，但实际上，它是一组专门为电子游戏开发而创建的模块。由 Pete Shinners 开发，第一个版本于 2000 年 10 月发布。这些模块是使用 Python、C 和汇编语言的混合体编写的。

除了在 PC 上开发游戏，Pygame 还可以用于使用一个名为 PGS4A 的子集为 Android 设备开发游戏；你可以访问 [`http://pygame.renpy.org/`](http://pygame.renpy.org/) 来了解更多关于使用这个特定子集进行移动端游戏开发的信息。



### 安装 Pygame

如前所述，我们已经安装了 `pygame` 模块。但为了清晰起见，这里还是再说明一下如何安装它，以防你不想翻回前面几章去查看第 7 章。

要安装一个模块——特别是 `pygame`——请打开你的命令提示符或 CMD 窗口，并在命令提示符下输入以下内容：

```
python -m pip install Pygame
```

如果你尚未安装 pygame，稍后你会在 CMD 窗口中看到该包的下载和安装过程开始。显示的信息将类似于图 11-1。

![](img/468718_2_En_11_Fig1_HTML.jpg)

命令提示符窗口的截图。它展示了 pygame 的安装过程。

图 11-1

安装 pygame

就是这么简单！

### 为游戏设置 Pygame 的基本框架

我们首先需要的是一个用于创建 Pygame 程序的结构。为此，我们可以使用一个基本引擎——姑且这么称呼——它看起来像这样：

```
import pygame
from pygame.locals import *
import sys
# 初始化所有 Pygame 模块，以便稍后使用
pygame.init()
# 创建游戏屏幕，并设置为 800 x 600 像素
screen = pygame.display.set_mode((800, 600))
# 创建一个循环，使游戏持续运行
# 直到用户决定退出
while True:
# 以事件的形式获取玩家的反馈
for event in pygame.event.get():
# 如果玩家点击了红色的 'x'，则视为退出事件
if event.type == QUIT:
pygame.quit()
sys.exit()
```

这是一个使用 `pygame` 模块的非常基础的游戏版本。虽然这段代码中没有真正可玩的游戏，但它确实为我们构建游戏创建了一个系统。该代码的工作方式如下。

在导入我们需要的模块——`pygame` 和 `sys`——之后，我们还会导入 `pygame` 中包含的所有额外模块。导入 `pygame` 应该就足够了，但有时——取决于你的系统——`pygame` 捆绑的所有模块可能不会加载，因此我们使用：

```
from pygame.locals import *
```

来确保我们导入所有内容，以防万一。

现在模块已加载，我们需要初始化所有 `pygame` 模块。我们使用以下代码来实现：`pygame.init()`。

到目前为止，在我们的程序中，我们都是使用 IDLE 运行代码，并在 Python Shell 中显示结果。然而，当我们使用 Pygame 编写游戏时，由于我们处理的是图形，我们需要创建一个实际的屏幕来显示我们的程序。我们使用 `.display.set_mode()` 来创建一个窗口或屏幕。这行代码：`screen = pygame.display.set_mode((800, 600))`

创建了一个宽 800 像素、高 600 像素的屏幕或窗口。稍后我们将把图像、图形和文本绘制——或者说 `blit`——到这个屏幕上。

这段代码的最后一部分——也是你为所有游戏创建时都需要的东西——被称为游戏循环。这个结构的目的相当简单：接收用户的输入，形式为鼠标点击和键盘按键，这些被称为*事件*。

当我们创建一个交互式游戏时，我们需要一种方式让用户告诉游戏他们玩完了并退出。游戏循环也服务于这个目的。

以 `while True` 开头的 `while` 循环启动了游戏循环。然后程序等待用户执行操作——创建一个事件。目前，我们设置游戏只查找一个 `QUIT` 事件。

`QUIT` 事件意味着用户已使用窗口右上角的红色 X 关闭了窗口。一旦发生这种情况，我们使用两个至关重要的函数，同样，所有 Pygame 都必须包含它们：`pygame.quit()` 和 `sys.exit()`。这两个事件分别用于结束 Pygame 和退出游戏。你必须同时使用两者；否则，你的窗口将会冻结或卡住。

如果你现在运行这个程序，会弹出一个带有黑色背景的窗口。不会发生其他任何事情。当你点击红色 X 时，窗口会关闭，程序也会结束。

### 为我们的游戏骨架添加内容

现在我们的 Pygame 游戏骨架已经就位，如果我们想增加一点趣味，可以给它添加一些亮点。毕竟，我们是超级英雄，而英雄怎能没有点风采呢？

首先，让我们创建一个名为 `pygameExample.py` 的新文件。将以下代码添加到其中：

```
import pygame
from pygame.locals import *
import sys
# 创建一个元组来保存 RGB（红、绿、蓝）值
# 以便我们稍后可以将屏幕涂成蓝色
colorBLUE = (0, 0, 255)
# 初始化所有 Pygame 模块，以便稍后使用
pygame.init()
# 创建游戏屏幕，并设置为 800 x 600 像素
screen = pygame.display.set_mode((800, 600), 0, 32)
# 为我们的窗口设置一个标题
pygame.display.set_caption("超级搭档：斗牛犬苏菲！")
# 在我们的屏幕/窗口上绘制蓝色背景
screen.fill(colorBLUE)
# 将现在为蓝色的窗口绘制到屏幕上
pygame.display.update()
# 创建一个变量来保存游戏是否应该结束的值
running = True
# 创建一个循环，使游戏持续运行
# 直到用户决定退出
# 当他们退出时，会将 running 的值改为 False，从而结束游戏
while True:
# 以事件的形式获取玩家的反馈
for event in pygame.event.get():
# 如果玩家点击了红色的 'x'，则视为退出事件
if event.type == QUIT:
pygame.quit()
sys.exit()
```

这段代码与我之前展示的示例类似。我确实在代码中添加了几行，目的是美化窗口，让它看起来更好一些。

我添加的第一段代码是：

```
colorBLUE = (0, 0, 255)
```

正如注释所说，这是一个元组，其值代表 RGB（红、绿、蓝）值，稍后我们将用这些值来给屏幕着色。我们必须将这些值作为元组值传递给我们的 `screen` 对象/变量，因为这是它接受的数据类型。

RGB 值背后的原理是这样的：通过组合红色、绿色和蓝色，你可以制造出人眼可见的任何颜色。在我们的例子中，第一个值 `0` 表示我们的颜色中红色为零。第二个值 `0` 表示我们的颜色中绿色为零。最后，第三个值 `255` 是我们能添加的最大蓝色量。例如，如果我们使用 `(0,0,0)`，我们最终会得到黑色，这是一种没有任何颜色的状态。反过来，`(255,255,255)` 等于白色，因为白色是所有颜色的组合。

接下来，我们想为我们创建的窗口添加一个标题或题注，我们通过使用 `.display.set_caption()` 来实现，就像这行代码：

```
pygame.display.set_caption("超级搭档：斗牛犬苏菲！")
```

这段代码将创建一个如下所示的题注，位于窗口顶部，如图 11-2 所示。

![](img/468718_2_En_11_Fig2_HTML.png)

Pygame 窗口的截图。文本如下：超级搭档：斗牛犬苏菲。

图 11-2

窗口题注示例

之后，我们想要实际用蓝色填充背景/屏幕。为此，我们使用了 `.fill()`：

```
screen.fill(colorBLUE)
```

请注意，这实际上还没有向窗口添加任何内容。在蓝色背景被实际绘制之前，我们需要使用 `.display.update()` 来更新显示：

```
pygame.display.update()
```

现在，当我们保存程序并运行它时，会弹出一个蓝色屏幕，与之前黑色的不同，并且带有我们程序的题注/标题！快去试试吧；记得点击红色 X 退出程序。



### 在 Pygame 中添加图像和精灵

现在我们已经知道如何格式化游戏窗口并设置基本的游戏循环，接下来要学习的是如何处理图像。毕竟，使用 `pygame` 模块的全部目的就是为了创建电子游戏，对吧？

当我们讨论二维（2D）电子游戏中的图像时，我们将其称为**精灵**。这只是对精灵概念的简单理解，但对我们当前的目的来说已经足够了。

电子游戏中的精灵通常指代角色、敌人或代表玩家的图像。精灵也可以是游戏中的物体，例如子弹、树木、岩石等等。

这些精灵可以是静态的（不移动）或动画的。在本节中，我们将只讨论静态精灵。你可能已经注意到我们的窗口标题写着：“超级搭档：斗牛犬苏菲”；这绝非偶然！

很多超级英雄都有动物搭档。由于害怕被起诉并失去我庞大的财富和收藏的一批半新摩托车，我不能点名道姓，但请相信我，这样的英雄比比皆是。

为什么你我就不能与众不同呢？难道我们就不配拥有一个动物搭档吗？我的搭档恰好是一只名叫苏菲的斗牛犬，它的超能力是打嗝、睡觉、咬我的脚趾，以及打鼾声音特别响。

在我们代码的这一部分，我将在游戏窗口中添加一张斗牛犬苏菲的图片。如果你想，可以跟着做。更好的是，如果你有你自己的动物——或者任何你想作为搭档的动物——的图片，请将图片保存在你的 `pygameExample.py` 文件所在的同一个文件夹中；否则，你的程序将无法找到它。

最后一点说明：请确保你使用的是你自己的文件名，而不是我在程序中输入的名称。例如，我使用的图片名为“`SophieTheBullDog.jpg`”；你的图片可能名称不同。

将以下代码添加到你的 `pygameExample.py` 文件中，放在你使用 `screen.fill` 的代码段下方，以及使用 `pygame.display.update()` 的代码段之前：

```
sidekick = pygame.Rect(100,100, 200, 200)
sophie = pygame.image.load('SophieTheBullDog.jpg')
thumbnail_sophie = pygame.transform.scale(sophie, (200,200))
screen.blit(thumbnail_sophie, sidekick)
```

在解释完这部分之后，我会贴出完整的、更新后的代码，这样你就可以将你的文件与我的进行比较。

我们要做的第一件事是创建另一个表面，用于在上面**blit**（即绘制）我们的图像。我们通过这行代码实现：`sidekick = pygame.Rect(100,100, 200, 200)`。

这行代码创建了一个矩形窗口，它位于屏幕的 100 x 100 *XY 坐标*处，大小为 200 x 200 像素（高和宽）。

XY 坐标与对象在屏幕上显示的位置有关。我们在 Pygame 中创建的表面由像素组成，每个像素都位于一个与其 XY 位置相关的网格上。窗口的最左上角位于 XY 位置 (0, 0)。因此，当我们在位置 (100, 100) 绘制矩形时，本质上就是说它将位于横向第 100 个像素和纵向第 100 个像素的位置。

如果这部分让你感到困惑，不用太担心；几分钟后当你运行程序时，一切就会变得清晰。

下一行代码：

```
sophie = pygame.image.load('SophieTheBullDog.jpg')
```

将名为 `'``SophieTheBullDog.jpg``'` 的图像存储在变量 `sophie` 中。再次提醒，你的图片名称会与我的不同，所以只需将我的图片名称替换成你的即可。

由于我的 `'``SophieTheBullDog.jpg``'` 图片非常大——尺寸为 1400 x 1400——以当前大小显示在游戏窗口中会太大，更不用说显示在我们为它创建的矩形表面上了。因此，我们需要将其缩小到合适的尺寸。

我们使用 `.transform.scale()` 来实现这一点，它通过将图像缩放到我们指定的大小来转换图像。

我们的这行代码：

```
thumbnail_sophie = pygame.transform.scale(sophie, (200,200))
```

将图像缩小到 200 x 200 像素，这与我们创建的 `sidekick` 对象矩形表面的大小完全相同；如果我们将其缩放到比表面更大，我们将无法看到完整的图像，所以始终确保图像的尺寸与你为显示它而创建的表面尺寸相匹配。

最后，最后一步是实际绘制——或者记住，是 `blit`——调整大小后的图像到我们创建的 `sidekick` 矩形表面上。为此，我们输入了：

```
screen.blit(thumbnail_sophie, sidekick)
```

括号 () 中的第一个参数是我们想要 `blit` 的对象的名称；第二个参数是我们想要将图像 `blit` 到的对象（包括其位置）。

以下是最终代码的样子；请修改你的代码使其与我的相同，务必根据你的图片名称更改图片名称。同时确保将你的图片移动到与 `pygameExample.py` 文件相同的文件夹中，否则，它同样无法工作：

```
import pygame
from pygame.locals import *
import sys
# 创建一个元组来保存 RGB（红、绿、蓝）值
# 以便我们稍后可以将屏幕绘制成蓝色
colorBLUE = (0, 0, 255)
# 初始化所有 Pygame 模块，以便我们稍后使用它们
pygame.init()
# 创建游戏屏幕并设置为 800 x 600 像素
screen = pygame.display.set_mode((800, 600), 0, 32)
# 为我们的窗口设置标题
pygame.display.set_caption("超级搭档：斗牛犬苏菲！")
# 在我们的屏幕/窗口上绘制蓝色背景
screen.fill(colorBLUE)
# 创建一个表面来容纳我们的图像
sidekick = pygame.Rect(100,100, 200, 200)
# 创建一个对象来加载我们的图像
sophie = pygame.image.load('SophieTheBullDog.jpg')
# 调整图像大小，使其适合我们将要
# blit 或绘制图像的表面
thumbnail_sophie = pygame.transform.scale(sophie, (200,200))
# 将图像 blit 或绘制到屏幕上
screen.blit(thumbnail_sophie, sidekick)
# 将现在为蓝色的窗口绘制到屏幕上
pygame.display.update()
# 创建一个变量来保存
# 游戏是否应该结束的值
running = True
# 创建一个循环，使游戏持续运行
# 直到用户决定退出
# 当他们退出时，会将 running 的值
# 改为 False，从而结束游戏
while True:
# 以事件的形式获取玩家的反馈
for event in pygame.event.get():
# 如果玩家点击红色的 'x'，则视为退出事件
if event.type == QUIT:
pygame.quit()
sys.exit()
```

保存代码并运行。你的结果会与我的不同，因为我使用的图片与你不同，但你的结果应该与图 11-3 类似。

![](img/468718_2_En_11_Fig3_HTML.jpg)

Pygame 窗口的截图。中心是一张狗的照片。

图 11-3

向 Pygame 游戏窗口添加图像

在我们继续之前，请务必更改 `sidekick` 矩形表面的 XY 坐标，以便了解 XY 坐标是如何工作的。例如，将这一行：

```
sidekick = pygame.Rect(100,100, 200, 200)
```

改为

```
sidekick = pygame.Rect(200,200, 200, 200)
```

等等。



### 向 Pygame 游戏窗口添加文本

为游戏添加图片很棒，但文本呢？我们也可以添加文本，这正是本节要做的。

向 Pygame 游戏窗口添加文本的过程与添加图片类似；也就是说，你必须先创建一个表面（surface）来绘制文本。然后，在将文本`blit`（绘制）到该表面之前，你需要指定该表面在窗口中的位置。

将以下代码添加到 `pygameExample.py` 文件中，放在我们使用 `screen.fill(colorBLUE)` 代码的下一行：

```
# 准备用于文本的字体
myFont = pygame.font.SysFont('None', 40)
# 创建一个文本对象
firstText = myFont.render("Sophie The Bulldog", True, colorRED, colorBLUE)
# 创建用于写入文本的表面及其位置
firstTextRect = firstText.get_rect()
firstTextRect.left = 100
firstTextRect.top = 75
# 将文本 blit 到窗口
screen.blit(firstText, firstTextRect)
```

我们还将定义一个新颜色 `colorRED`，用于我们的文本。将此代码放在你定义 `colorBLUE` 的代码下方：

```
colorRED = (255, 0, 0)
```

在我解释完这些最新添加的代码后，我会展示包含当前编辑内容的代码，供你对比。

首先，我们创建了一个对象来存储字体，一旦我们创建了文本对象，就会将此字体应用于它。我们在以下代码行中完成此操作：

```
myFont = pygame.font.SysFont('None', 40)
```

`pygame.font.SysFont()` 的参数是 `'None'` 和 `40`。第一个参数告诉 Pygame 使用哪种字体。我们本可以使用像 `'Arial'` 这样的字体名称，但我选择通过使用 `'None'` 来让 Pygame 使用其默认系统字体。参数 `40` 告诉 Pygame 在渲染（或绘制）文本时使用多大的字体。

接下来，我们实际创建文本对象：

```
firstText = myFont.render("Sophie The Bulldog", True, colorRED, colorBLUE)
```

在这个例子中，`myFont.render()` 有四个参数。第一个参数是我们实际想要打印到屏幕上的文本。第二个参数 `True` 告诉 Pygame 你是否希望文本抗锯齿。这意味着你是否希望文本平滑；`True` 表示平滑；`False` 表示不平滑。

第三个参数（`colorRED`）是我们希望文本显示的颜色，它基于我们在程序开头声明的颜色元组。第四个也是最后一个参数是文本背景的颜色。我将其设置为 `colorBLUE`，以便与窗口的颜色匹配并融合。

接下来，我们定义表面，它是一个矩形，我们将把文本对象打印到该表面上。然后我们设置该表面的位置，类似于我们决定图像出现位置的方式。

`firstTextRect.left = 100` 告诉 Pygame 从屏幕左侧 100 像素处绘制矩形表面。`firstTextRect.top = 75` 告诉 Pygame 从屏幕顶部向下 75 像素处绘制矩形表面。

重要的是，我们要记住之前绘制的图像与我们放置文本的位置之间的关系。

例如，你可能还记得，我们的图像放置在距离顶部 100 像素、距离左侧 100 像素的位置。

通过将文本表面也设置为距离左侧 100 像素，我们确保它与图像正确对齐。我们将文本的顶部设置为 75，这样它就正好位于图像上方。

最后，我们使用 `screen.blit(firstText, firstTextRect)` 将文本绘制到屏幕上。

应用新代码后，我的图像看起来是这样的——你的应该类似于图 11-4。

![](img/468718_2_En_11_Fig4_HTML.jpg)

Pygame 游戏窗口的截图。一只狗的照片位于中央。其上方显示以下文本：Sophie The Bull dog。

图 11-4

向 Pygame 游戏窗口添加文本

以下是添加了图像和文本后的当前版本代码。确保你的代码与我的匹配：

```
import pygame
from pygame.locals import *
import sys
# 创建一个元组来保存 RGB（红、绿、蓝）值
# 以便稍后我们可以将屏幕涂成蓝色
# 并将文本涂成红色
colorBLUE = (0, 0, 255)
colorRED = (255, 0, 0)
# 初始化所有 Pygame 模块，以便我们稍后使用它们
pygame.init()
# 创建游戏屏幕并设置为 800 x 600 像素
screen = pygame.display.set_mode((800, 600), 0, 32)
# 为窗口设置标题
pygame.display.set_caption("超级搭档：斗牛犬苏菲！")
# 在屏幕/窗口上绘制蓝色背景
screen.fill(colorBLUE)
# 准备用于文本的字体
myFont = pygame.font.SysFont('None', 40)
# 创建一个文本对象
firstText = myFont.render("Sophie The Bulldog", True, colorRED, colorBLUE)
# 创建用于写入文本的表面及其位置
firstTextRect = firstText.get_rect()
firstTextRect.left = 100
firstTextRect.top = 75
# 将文本 blit 到窗口
screen.blit(firstText, firstTextRect)
# 创建一个表面来容纳我们的图像
sidekick = pygame.Rect(100,100, 200, 200)
# 创建一个对象来加载我们的图像
sophie = pygame.image.load('SophieTheBullDog.jpg')
# 调整图像大小，使其适合我们将要
# blit 或绘制图像的表面
thumbnail_sophie = pygame.transform.scale(sophie, (200,200))
# 将图像 blit 或绘制到屏幕
screen.blit(thumbnail_sophie, sidekick)
# 将现在为蓝色的窗口绘制到屏幕
pygame.display.update()
# 创建一个变量来保存
# 游戏是否应该结束的值
running = True
# 创建一个循环，使游戏持续运行
# 直到用户决定退出
# 当他们退出时，会将 running 的值
# 更改为 False，从而结束游戏
while True:
# 以事件的形式获取玩家的反馈
for event in pygame.event.get():
# 如果玩家点击红色的 'x'，则视为退出事件
if event.type == QUIT:
pygame.quit()
sys.exit()
```



### 在 Pygame 中绘制形状

在 Pygame 游戏中插入图像和精灵是添加场景、角色和物品的好方法，但这并非处理图形的唯一选择，也并非总是最佳选择。你还可以使用一些相当简单的代码来绘制形状。

首先，让我们在程序中添加几种颜色。在我们之前定义颜色的代码下方，添加以下代码片段：

```
colorPINK = (255,200,200)
colorGREEN = (0,255,0)
colorBLACK = (0,0,0)
colorWHITE = (255,255,255)
colorYELLOW = (255,255,0)
```

接下来，我们将绘制最初的几个形状。我们将绘制三个圆——每个圆都以独特的方式与其他圆不同。在文件中的 `pygame.display.update()` 这一行之前，添加以下代码：

```
# 绘制一个圆
pygame.draw.circle(screen, colorRED, (330, 475), 15, 1)
pygame.draw.circle(screen, colorYELLOW, (375, 475), 15, 15)
pygame.draw.circle(screen, colorPINK, (420, 475), 20, 10)
```

`.draw.circle` 方法接受几个参数。第一个参数是我们想要绘制圆的表面；在本例中，我们将其绘制在 `screen` 上，这是我们之前创建的用于保存程序表面对象的变量名。

下一个参数是颜色，我们使用 `colorRed` 定义了它。接着，我们告诉 Python 我们希望圆位于哪个像素或 XY 坐标位置——在本例中，即圆的中心位置。

最后两个参数决定了圆的半径（本例中为 `15`）和线条的粗细。

这里值得注意的有趣之处是，如果我们只创建第一个圆后运行程序，我们会看到一个未填充颜色的圆。这是因为我们将最后一个参数（线条粗细）设置为 `1`。如果我们想用颜色完全填充圆，就需要让线条粗细等于半径。

我们以绘制的第二个圆为例进行对比，它的半径是 `15`，粗细也是 `15`。

最后，我们绘制第三个圆，这次我们将圆的粗细值设为其半径的一半，只是为了看看会发生什么。我猜最终这个圆看起来会像一个甜甜圈。让我们看看我猜得对不对。保存程序并运行它。你应该会看到类似于图 11-5 的结果：

你的结果应该和我的类似。

![](img/468718_2_En_11_Fig5_HTML.jpg)

Pygame 窗口的截图。顶部有一张狗的照片，底部有三个圆。

图 11-5
在 Pygame 游戏窗口中绘制形状

以下是一些你可以绘制的不同形状的示例（暂时不要将它们添加到你的文件中）：

*   圆形：pygame.draw.circles(surface, color, (x,y), radius, thickness)

*示例：pygame.draw.circle(screen, colorYELLOW, (375, 475), 15, 15)*

*   矩形：pygame.draw.rect(surface, color, (x,y,width,height), thickness)

*示例：pygame.draw.rect(screen, colorYELLOW, (455, 470, 20, 20), 4)*

*   线条：pygame.draw.line(surface, color, (X,Y Coordinates for the Beginning of the line),(X,Y Coordinates for the End of the Line), thickness)

*示例：pygame.draw.line(screen, colorRED, (300, 500), (500,500),1)*

继续，将以下代码行添加到你的文件中，放在我们放置创建圆的代码的正下方：

```
pygame.draw.rect(screen, colorYELLOW, (455, 470, 20, 20), 4)
pygame.draw.line(screen, colorRED, (300, 500), (500,500),1)
pygame.draw.line(screen, colorYELLOW, (300, 515), (500,515),1)
pygame.draw.line(screen, colorRED, (300, 530), (500,530),1)
```

如果你运行这段代码，你的结果将类似于图 11-6。

![](img/468718_2_En_11_Fig6_HTML.jpg)

Pygame 窗口的截图。顶部有一张狗的照片，底部有三个几何形状。

图 11-6
在 Pygame 游戏窗口中添加一些线条

### 添加更多事件

一个游戏如果无法响应用户，那还有什么意义？再者，什么样的程序只允许用户通过点击屏幕右上角的红色“X”来退出呢——这不太直观，对吧？

Pygame 程序能够响应大量的事件。这些事件可以是鼠标点击、滚轮滚动、按下键盘上的方向键，或者按下标准键盘上的任意键等等，仅举几例。

在我们离开 `pygameExample.py` 文件之前，让我们再向程序添加几个事件，以便更好地理解事件是如何运作的。

如果你一直跟着操作，你的 `pygameExample.py` 代码应该与以下内容一致；如果不一致，请花点时间确保一致：

```
import pygame
from pygame.locals import *
import sys
import random
# 创建一个元组来保存 RGB（红、绿、蓝）值
# 以便我们稍后可以将屏幕涂成蓝色
# 并将文本设为红色
colorBLUE = (0, 0, 255)
colorRED = (255, 0, 0)
colorPINK = (255,200,200)
colorGREEN = (0,255,0)
colorBLACK = (0,0,0)
colorWHITE = (255,255,255)
colorYELLOW = (255,255,0)
# 初始化所有 Pygame 模块，以便我们稍后使用它们
pygame.init()
# 创建游戏屏幕并设置为 800 x 600 像素
screen = pygame.display.set_mode((800, 600), 0, 32)
# 为窗口设置标题
pygame.display.set_caption("超级搭档：斗牛犬苏菲！")
# 在屏幕/窗口上绘制蓝色背景
screen.fill(colorBLUE)
# 准备用于文本的字体
myFont = pygame.font.SysFont('None', 40)
# 创建一个文本对象
firstText = myFont.render("斗牛犬苏菲", True, colorRED, colorBLUE)
# 创建用于写入文本的表面及其位置
firstTextRect = firstText.get_rect()
firstTextRect.left = 100
firstTextRect.top = 75
# 将文本 blit 到窗口
screen.blit(firstText, firstTextRect)
# 创建一个表面来保存我们的图像
sidekick = pygame.Rect(100,100, 200, 200)
# 创建一个对象来加载我们的图像
sophie = pygame.image.load('SophieTheBullDog.jpg')
# 调整图像大小，使其适合我们将要
# blit 或绘制图像的表面
thumbnail_sophie = pygame.transform.scale(sophie, (200,200))
# 将图像 blit 或绘制到屏幕
screen.blit(thumbnail_sophie, sidekick)
# 绘制形状
pygame.draw.circle(screen, colorRED, (330, 475), 15, 1)
pygame.draw.circle(screen, colorYELLOW, (375, 475), 15, 15)
pygame.draw.circle(screen, colorPINK, (420, 475), 20, 10)
pygame.draw.rect(screen, colorYELLOW, (455, 470, 20, 20), 4)
pygame.draw.line(screen, colorRED, (300, 500), (500,500),1)
pygame.draw.line(screen, colorYELLOW, (300, 515), (500,515),1)
pygame.draw.line(screen, colorRED, (300, 530), (500,530),1)
# 将现在为蓝色的窗口绘制到屏幕
pygame.display.update()
# 创建一个变量来保存游戏是否应该结束的值
running = True
# 创建一个循环，使游戏持续运行
# 直到用户决定退出
# 当他们退出时，会将 running 的值
# 改为 False，从而结束游戏
while True:
# 以事件的形式从玩家那里获取反馈
for event in pygame.event.get():
# 如果玩家点击红色 'x'，则视为退出事件
if event.type == QUIT:
pygame.quit()
sys.exit()
```

我们将要添加事件的那部分代码是我们的游戏循环，为了提醒你，它是代码的这一部分：

```
# 创建一个变量来保存游戏是否应该结束的值
running = True
# 创建一个循环，使游戏持续运行
# 直到用户决定退出
# 当他们退出时，会将 running 的值
# 改为 False，从而结束游戏
while True:
# 以事件的形式从玩家那里获取反馈
for event in pygame.event.get():
# 如果玩家点击红色 'x'，则视为退出事件
if event.type == QUIT:
pygame.quit()
sys.exit()
```



就游戏循环而言，这段代码非常简单。如前所述，它目前只处理一个事件。我们首先要做的是，为用户添加另一种退出应用程序的方式。我们将采用两种方法来实现。首先，如果用户在键盘上按下‘q’键，应用程序将关闭。其次，如果用户按下 ESC 键，游戏也会关闭。一旦我们的代码更新完毕，用户将正式拥有三种退出应用程序的方式。

修改游戏循环部分的代码，使其与以下内容匹配。注意：请务必注意正确的缩进：

```
# 创建一个变量来保存游戏是否应该结束的值
running = True
# 创建一个循环，使游戏持续运行
# 直到用户决定退出
# 当用户退出时，它会将 running 的值改为 False，从而结束游戏
while True:
# 以事件的形式获取玩家的反馈
for event in pygame.event.get():
# 如果玩家点击了红色的'x'，则视为退出事件
if event.type == QUIT:
pygame.quit()
sys.exit()
if event.type == pygame.KEYDOWN:
if event.key == pygame.K_q:
pygame.quit()
sys.exit()
if event.type == pygame.KEYDOWN:
if event.key == pygame.K_ESCAPE:
pygame.quit()
sys.exit()
```

保存代码并多次运行你的程序。在重新运行程序时，请务必按下`'q'`键、点击红色的`'X'`以及按下`ESC`键，以确保每个退出选项都能正常工作。

请注意，在我们的新代码中，我们有两种新的事件类型。第一种是`pygame.KEYDOWN`，当我们等待——或者说监听——用户按下键盘上的某个键时，就会用到它。

在`我们的 pygame.KEYDOWN`事件类型下方缩进的是`event.key`，它定义了程序正在监听的*具体*是哪个键。键盘上的大多数字母和数字都是通过输入`pygame.K_`后跟字母或数字来定义的。

例如，要监听`'a'`键，你可以使用：

```
if event.type == pygame.KEYDOWN:
if event.key == pygame.K_a:
执行某些操作...
```

你可以通过访问以下网址查看完整的键盘常量列表：[`www.pygame.org/docs/ref/key.html`](http://www.pygame.org/docs/ref/key.html)。此外，这里列出了一些你可以监听的常用键盘常量：

*   上箭头：K_UP

*   下箭头：K_DOWN

*   右箭头：K_RIGHT

*   左箭头：K_LEFT

*   空格键：K_SPACE

*   回车键：K_RETURN

*   数字键：K_0, K_1, K_2, 等。

*   字母键：K_a, K_b, K_c, K_d, 等。

在进入下一节之前，让我们在`pygameExample.py`文件中再添加一项内容。让我们监听另一个事件——键盘字符‘b’。当用户按下该按钮时，程序将在屏幕上打印一些文本。

为了实现这一点，让我们将以下内容添加到游戏循环中，放在我们最后一个 if 块的正下方：

```
if event.type == pygame.KEYDOWN:
if event.key == pygame.K_b:
barkText = myFont.render("Bark!", True, colorRED, colorBLUE)
barkTextRect = barkText.get_rect()
barkTextRect.left = 300
barkTextRect.top = 175
screen.blit(barkText, barkTextRect)
pygame.display.update()
```

到现在为止，你应该对这段代码的作用有了相当好的理解。如果没有，那也没关系——我们将一步一步地讲解。

首先，我们监听一个`KEYDOWN`事件类型——也就是说，有人在键盘上按下一个键。接下来，我们告诉 Pygame 我们在监听哪个键：

```
if event.key == pygame.K_b:
```

这行代码表示我们正在寻找被按下的`'b'`键。注意`KEYDOWN`事件和`KEYUP`事件之间的区别很重要。如前所述，`KEYDOWN`事件发生在用户按下键盘上的某个键时；`KEYUP`事件则发生在他们释放该键时。如果没有监听`KEYUP`事件，那么用户释放键后就不会发生任何事情。

接下来，我们定义如果用户按下`'b'`键会发生什么。首先，创建一个名为`barkText`的文本对象。我们设置文本对象的参数——文本应该说什么，是否启用抗锯齿，文本的颜色，以及文本背景的颜色。

接着，在下面这行代码中：

```
barkTextRect = barkText.get_rect()
```

我们定义了文本将驻留的表面。然后，我们使用以下代码指示该表面的位置：

```
barkTextRect.left = 300
barkTextRect.top = 175
```

最后，我们将文本对象及其表面`blit`到屏幕上，并更新显示以展示我们新创建的文本。

如果你保存这段代码并运行它，在应用程序加载后按下`'b'`键，你将得到类似于图 11-7 所示的结果：

![](img/468718_2_En_11_Fig7_HTML.jpg)

Pygame 窗口的截图。顶部是一只狗的照片，底部是三个几何形状。文本内容如下：Sophie The Bulldog. Bark.

图 11-7

让“斗牛犬苏菲”叫起来

没错——斗牛犬苏菲叫了！显然，她不喜欢我们之前画的那些讨厌的圆形、矩形和线条！

由于我们`'b'`按钮事件中的“bark”文本被放置在了游戏循环内，从技术上讲，每次你按下`'b'`，文本都会重新加载到屏幕上。然而，你将无法看到这一过程发生，因为替换的“bark”文本是瞬间完成的，并且大小、形状和颜色都相同。

有多种方法可以让文本在用户每次按下`'b'`键时都显示出来。最简单的方法之一是使用一种错觉——这无疑会让阴险的*数学魔法师*感到自豪！

为了实现这种错觉，我们将添加另一个按键事件。按键仍然是`'b'`，但我们将添加一个`KEYUP`事件，而不是`KEYDOWN`事件。

下一部分代码背后的想法很简单：一旦用户释放`'b'`按钮，“bark!”就会消失。

实际情况是，我们只是简单地将单词“bark!”的颜色改为与背景完全相同的颜色，使其看起来像是消失了，而实际上，它只是隐藏在背景中。

当用户再次按下`'b'`时，颜色将再次变为红色并变得可见。每次用户按下`'b'`，这个循环就会继续，直到他们退出应用程序。

将此代码添加到你定义最后一个`KEYDOWN`事件的正下方，保存它，然后运行程序。请务必多次按下‘b’按钮，直到你看腻了苏菲叫为止！

注意

确保你正确缩进，使你的第一个 if 语句与之前的 if 语句对齐。

```
if event.type == pygame.KEYUP:
if event.key == pygame.K_b:
barkText = myFont.render("Bark!", True, colorBLUE, colorBLUE)
barkTextRect = barkText.get_rect()
barkTextRect.left = 300
barkTextRect.top = 175
screen.blit(barkText, barkTextRect)
pygame.display.update()
```

如果你的代码不起作用，请花点时间确保它与以下代码匹配。以下是包含我们所有最新添加内容的`pygameExample.py`的完整代码：



```
import pygame
from pygame.locals import *
import sys
import random
# 创建一个元组来存储 RGB（红、绿、蓝）值
# 这样我们稍后可以将屏幕涂成蓝色
# 并将文字设为红色
colorBLUE = (0, 0, 255)
colorRED = (255, 0, 0)
colorPINK = (255,200,200)
colorGREEN = (0,255,0)
colorBLACK = (0,0,0)
colorWHITE = (255,255,255)
colorYELLOW = (255,255,0)
# 初始化所有 Pygame 模块，以便稍后使用
pygame.init()
# 创建游戏屏幕，并设置为 800 x 600 像素
screen = pygame.display.set_mode((800, 600), 0, 32)
# 为窗口设置标题
pygame.display.set_caption("超级搭档：斗牛犬苏菲！")
# 在屏幕/窗口上绘制蓝色背景
screen.fill(colorBLUE)
# 准备用于文字的字体
myFont = pygame.font.SysFont('None', 40)
# 创建一个文字对象
firstText = myFont.render("斗牛犬苏菲", True, colorRED, colorBLUE)
# 创建用于写入文字的表面及其位置
firstTextRect = firstText.get_rect()
firstTextRect.left = 100
firstTextRect.top = 75
# 将文字绘制到窗口上
screen.blit(firstText, firstTextRect)
# 创建一个用于存放图片的表面
sidekick = pygame.Rect(100,100, 200, 200)
# 创建一个对象来加载图片
sophie = pygame.image.load('SophieTheBullDog.jpg')
# 调整图片大小，使其适合我们将要绘制或贴图的表面
thumbnail_sophie = pygame.transform.scale(sophie, (200,200))
# 将图片绘制或贴到屏幕上
screen.blit(thumbnail_sophie, sidekick)
# 绘制形状
pygame.draw.circle(screen, colorRED, (330, 475), 15, 1)
pygame.draw.circle(screen, colorYELLOW, (375, 475), 15, 15)
pygame.draw.circle(screen, colorPINK, (420, 475), 20, 10)
pygame.draw.rect(screen, colorYELLOW, (455, 470, 20, 20), 4)
pygame.draw.line(screen, colorRED, (300, 500), (500,500),1)
pygame.draw.line(screen, colorYELLOW, (300, 515), (500,515),1)
pygame.draw.line(screen, colorRED, (300, 530), (500,530),1)
# 将现在为蓝色的窗口绘制到屏幕上
pygame.display.update()
# 创建一个变量来存储游戏是否应该结束的值
running = True
# 创建一个循环，使游戏持续运行
# 直到用户决定退出
# 当他们退出时，会将 running 的值改为 False，从而结束游戏
while True:
# 以事件的形式获取玩家的反馈
for event in pygame.event.get():
# 如果玩家点击红色'x'，则视为退出事件
if event.type == QUIT:
pygame.quit()
sys.exit()
if event.type == pygame.KEYDOWN:
if event.key == pygame.K_q:
pygame.quit()
sys.exit()
if event.type == pygame.KEYDOWN:
if event.key == pygame.K_ESCAPE:
pygame.quit()
sys.exit()
if event.type == pygame.KEYDOWN:
if event.key == pygame.K_b:
barkText = myFont.render("汪汪！", True, colorRED, colorBLUE)
barkTextRect = barkText.get_rect()
barkTextRect.left = 300
barkTextRect.top = 175
screen.blit(barkText, barkTextRect)
pygame.display.update()
if event.type == pygame.KEYUP:
if event.key == pygame.K_b:
barkText = myFont.render("汪汪！", True, colorBLUE, colorBLUE)
barkTextRect = barkText.get_rect()
barkTextRect.left = 300
barkTextRect.top = 175
screen.blit(barkText, barkTextRect)
pygame.display.update()
```

### 本集内容

哇，多么激动人心——尽管令人费解——的一章！如果你读完这一章，只是因为在桌上轻轻撞头而受了点小伤，那干得不错！本章涵盖的主题可能是最难掌握的；至少，它们与类和对象一样复杂，并且很可能是你在 Python 中需要理解的最具挑战性的内容之一。

干得好！

但先别沾沾自喜。下一章将继续讨论 Pygame，并深入探讨创建自己游戏的另外两个困难但强大且回报丰厚的方面：动画和碰撞检测。如果你想成为一名游戏开发者，或者想接受编程挑战，你绝对不想跳过下一章！

由于本章和下一章内容相互关联，且主题广泛，我们将跳过通常在每章末尾进行的总结；用要点概括重要内容不足以体现该主题的价值。

相反，请练习本章学到的技能以及下一章将要学习的技能，并根据需要反复阅读。

而且，一如既往，要不断实验、实验。

这 literally 就是游戏的名字！

