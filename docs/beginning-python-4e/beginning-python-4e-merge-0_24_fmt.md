# 24. 项目 5：DIY 街机游戏

欢迎来到最终项目。现在您已经尝试了 Python 的许多功能，是时候大显身手了。在本章中，您将学习如何使用 Pygame，这是一个扩展，它使您能够使用 Python 编写完整的全屏街机游戏。虽然易于使用，但 Pygame 非常强大，它由 Pygame 网站上（[`pygame.org`](http://pygame.org)）提供的 Pygame 文档中详细描述的几个组件组成。本项目向您介绍了 Pygame 的一些主要概念，但由于本章仅作为起点，我已跳过了许多有趣的功能，例如声音和视频处理。我建议您在熟悉基础知识后，自己调查其他功能。您还可能想看看 Will McGugan 和 Harrison Kinsley 的 *Beginning Python Games Development*（Apress，2015）或 Paul Craven 的 *Program Arcade Games with Python and Pygame*（Apress，2016）。

## 问题是什么？

那么，你该如何编写一个电脑游戏呢？基本的设计过程与编写任何其他程序时使用的过程类似，但在你能够开发对象模型之前，你需要设计游戏本身。它的角色是什么，它的背景是什么，它的目标是什么？

我会尽量保持这里的简单，以免弄乱基本 Pygame 概念的展示。如果你喜欢，可以自由地创建一个更复杂的游戏。

我们将创建的游戏基于著名的蒙提·派森素描“对抗新鲜水果的自我防卫”。在这段素描中，一名中士（约翰·克立斯）正在向他的士兵们教授如何用新鲜水果（如石榴、糖浆芒果、李子和香蕉）进行自卫。自卫技巧包括使用枪支、释放老虎和将 16 吨重的物体压在攻击者身上。在这个游戏中，我们将扭转局面——玩家控制一根香蕉，它正拼命地完成自卫课程，避免上方掉落的 16 吨重物。我想这个游戏的合适名字可能是“挤压”。

注意

如果你在跟随本章时想尝试自己制作的游戏，请随意尝试。如果你只想改变游戏的外观和感觉，只需替换图形（一些 GIF 或 PNG 图像）和一些描述性文本即可。

这个项目的具体目标围绕着游戏设计。游戏应该按照设计运行（香蕉应该是可移动的，16 吨重的物体应该从上方掉落）。此外，代码应该是模块化的，易于扩展（就像总是那样）。一个有用的要求可能是，*游戏状态*（如游戏介绍、各种游戏级别和“游戏结束”状态）应该是设计的一部分，并且新的状态应该容易添加。

## 有用的工具

在这个项目中，你需要的新工具是 Pygame，你可以从 Pygame 网站下载（[`http://pygame.org`](http://pygame.org)）。

为了在 UNIX 中使 Pygame 的工作正常，你可能需要安装一些额外的软件，但所有这些都在 Pygame 安装说明书中进行了说明（也可从 Pygame 网站获取）。最简单的方法可能是，与大多数 Python 包一样，只需使用 `pip` 安装 Pygame。

```
$ pip install pygame
```

Pygame 发行版包含几个模块，其中大多数你在这个项目中不需要。以下各节描述了你需要用到的模块。（这里只讨论了你将需要的具体函数或类。）除了以下各节中描述的函数外，还使用了各种对象（如表面、组和精灵），它们具有几个有用的方法，我将在实现部分使用时进行讨论。

### pygame

`pygame` 模块自动导入所有其他 Pygame 模块，所以如果你在程序顶部放置 `import pygame`，你可以自动访问其他模块，如 `pygame.display` 和 `pygame.font`。

`pygame` 模块包含（以及其他事物）`Surface` 函数，它返回一个新的表面对象。表面对象是给定大小的空白图像，你可以用它进行绘制和位图。要位图（调用表面对象的 `blit` 方法）就是将一个表面内容传输到另一个表面。(*blit* 一词来自技术术语 *block transfer* 的缩写，BLT。)

`init` 函数是任何 Pygame 游戏的核心。它必须在你的游戏进入主事件循环之前调用。此函数自动初始化所有其他模块（如 `font` 和 `image`）。

当你想要捕获 Pygame 特定的错误时，你需要 `error` 类。

### pygame.locals

`pygame.locals` 模块包含你可能在自己的模块作用域中想要使用的名称（变量）。它包含事件类型、键、视频模式等的名称。它设计为在导入所有内容时安全使用（`from pygame.locals import *`），尽管如果你知道你需要什么，你可能想更具体一些（例如，`from pygame.locals import FULLSCREEN`）。

### pygame.display

`pygame.display` 模块包含处理 Pygame 显示的函数，这些显示可能包含在正常窗口中，也可能占用整个屏幕。在这个项目中，你需要以下函数：

*   `flip`：更新显示。通常，当你修改当前屏幕时，你分两步进行。首先，你执行所有必要的修改到从 `get_surface` 函数返回的表面对象，然后调用 `pygame.display.flip` 来更新显示以反映你的更改。

*   `update`：当只想更新屏幕的一部分时，使用 `flip` 的替代品。它可以与从 `RenderUpdates` 类的 `draw` 方法返回的矩形列表一起使用，作为其唯一参数。

*   `set_mode`：设置显示大小和显示类型。有几种可能的变体，但在这里你将限制自己使用 `FULLSCREEN` 版本和默认的“在窗口中显示”版本。

*   `set_caption`：设置 Pygame 程序的标题。`set_caption` 函数主要用于在窗口中运行你的游戏（而不是全屏）时，因为标题用作窗口标题。

*   `get_surface`：返回一个表面对象，你可以在调用 `pygame.display.flip` 或 `pygame.display.blit` 之前在其上绘制图形。在这个项目中，用于绘制的唯一表面方法是 `blit`，它将一个表面对象中找到的图形传输到另一个表面，在给定位置。此外，`Group` 对象的 `draw` 方法将用于将 `Sprite` 对象绘制到显示表面。

### pygame.font

`pygame.font` 模块包含 `Font` 函数。字体对象用于表示不同的字体。它们可以用来渲染文本，然后可以作为 Pygame 中的正常图形使用。

### pygame.sprite

`pygame.sprite` 模块包含两个非常重要的类：`Sprite` 和 `Group`。

`Sprite` 类是所有可见游戏对象的基类——在这个项目的案例中，是香蕉和 16 吨重的物体。要实现你自己的游戏对象，你从 `Sprite` 继承，覆盖其构造函数来设置其 `image` 和 `rect` 属性（这些属性决定了 `Sprite` 的外观和位置），并覆盖其 `update` 方法，该方法在精灵可能需要更新时被调用。

`Group` 类的实例（及其子类）用于作为 `Sprite` 的容器。通常，使用组是件好事。在简单的游戏（如在这个项目中），只需创建一个名为 `sprites`、`allsprites` 或类似名称的组，并将所有你的 `Sprite` 添加到其中。当你调用 `Group` 对象的 `update` 方法时，所有你的 `Sprite` 对象的 `update` 方法将自动被调用。此外，`Group` 对象的 `clear` 方法用于擦除它包含的所有 `Sprite` 对象（使用回调来执行擦除），并且 `draw` 方法可以用来绘制所有 `Sprite`。

在这个项目中，你将使用 `RenderUpdates` 子类的 `Group`，其 `draw` 方法返回一个受影响的矩形列表。然后可以将这些传递给 `pygame.display.update`，以仅更新需要更新的显示部分。这可能会大大提高游戏性能。

### pygame.mouse

在 Squish 中，你将使用 `pygame.mouse` 模块仅用于两件事：隐藏鼠标光标和获取鼠标位置。你可以使用 `pygame.mouse.set_visible(False)` 隐藏鼠标，使用 `pygame.mouse.get_pos()` 获取位置。

### pygame.event

`pygame.event` 模块负责跟踪各种事件，例如鼠标点击、鼠标移动、按键的按下或释放等。要获取最近事件的列表，请使用函数 `pygame.event.get`。

注意

如果您仅依赖于状态信息，例如 `pygame.mouse.get_pos` 返回的鼠标位置，则不需要使用 `pygame.event.get`。然而，您需要定期调用函数 `pygame.event.pump` 以保持 Pygame 更新（同步）。

### pygame.image

`pygame.image` 模块用于处理图像，例如存储在 GIF、PNG、JPEG 以及其他几种文件格式中的图像。在本项目中，您只需要 `load` 函数，该函数读取图像文件并创建包含图像的表面对象。

## 准备工作

现在您已经了解了一些不同的 Pygame 模块的功能，几乎可以开始编写第一个原型游戏了。然而，在您能够运行原型之前，还有一些准备工作需要做。首先，您应该确保已经安装了 Pygame，包括 `image` 和 `font` 模块。（您可能需要在交互式 Python 解释器中导入这两个模块，以确保它们可用。）

您还需要一些图像。如果您想坚持本章中展示的游戏主题，您需要一张描绘 16 吨重量的图像和一张描绘香蕉的图像，它们都显示在图 24-1 中。它们的精确大小并不那么重要，但您可能希望将它们保持在 100 × 100 到 200 × 200 像素的范围。使用截图工具从图 24-1 中获取这些图像，或从网络中寻找类似图像。图像必须具有白色背景，并且必须以 PNG 格式保存。打开 Spyder 并创建一个名为 `chapt29` 的项目。将 `weight.png` 和 `banana.png` 文件复制到项目目录中。

![](img/118156_4_En_24_Fig1_HTML.jpg)

图 24-1 显示了一个标有 16 的重量块和香蕉的插图。

## 首次实现

当您使用像 Pygame 这样的新工具时，通常最好将第一个原型保持尽可能简单，并专注于学习新工具的基本知识，而不是程序的复杂性。让我们将 Squish 的第一个版本限制为从上方下落的 16 吨重量动画。为此所需的步骤如下：

1. 使用 `pygame.init`、`pygame.display.set_mode` 和 `pygame.mouse.set_visible` 初始化 Pygame。使用 `pygame.display.get_surface` 获取屏幕表面。使用 `fill` 方法用纯白色填充屏幕表面，并调用 `pygame.display.flip` 来显示此更改。

2. 加载重量图像。

3. 使用图像创建一个自定义的 `Weight` 类（`Sprite` 的子类）的实例。将此对象添加到名为（例如）`sprites` 的 `RenderUpdates` 组中。（这将在处理多个精灵时特别有用。）

4. 使用 `pygame.event.get` 获取所有最近的事件。依次检查所有事件。如果找到类型为 `QUIT` 的事件或找到表示 escape 键（`K_ESCAPE`）的类型为 `KEYDOWN` 的事件，则退出程序。（事件类型和键存储在事件对象的 `type` 和 `key` 属性中。例如 `QUIT`、`KEYDOWN` 和 `K_ESCAPE` 这样的常量可以从 `pygame.locals` 模块导入。）

5. 调用 `sprites` 组的 `clear` 和 `update` 方法。`clear` 方法使用回调来清除所有精灵（在这种情况下，重量），而 `update` 方法调用 `Weight` 实例的 `update` 方法。（您必须自己实现后者方法。）

6. 使用屏幕表面作为参数调用 `sprites.draw` 以在当前位置绘制 `Weight` 精灵。（此位置每次调用 `update` 时都会改变。）

7. 使用从 `sprites.draw` 返回的矩形列表调用 `pygame.display.update` 以仅更新显示的正确位置。（如果您不需要性能，您可以使用 `pygame.display.flip` 来更新整个显示。）

8. 重复步骤 4 到 7。

请参阅实现这些步骤的代码列表 24-1。如果用户退出游戏（例如，关闭窗口），则会出现 `QUIT` 事件。将列表 24-1 中的代码复制并保存为 `weights.py`。

```
import sys, pygame
from pygame.locals import *
from random import randrange
class Weight(pygame.sprite.Sprite):
def __init__(self, speed):
pygame.sprite.Sprite.__init__(self)
self.speed = speed

# image and rect used when drawing sprite:
self.image = weight_image
self.rect = self.image.get_rect()
self.reset()
def reset(self):
"""
将重量移动到屏幕顶部的随机位置。
"""
self.rect.top = -self.rect.height
self.rect.centerx = randrange(screen_size[0])
def update(self):
"""
更新重量，以便在下一帧中显示。
"""
self.rect.top += self.speed
if self.rect.top > screen_size[1]:
self.reset()

# 初始化设置
pygame.init()
fps = 100
clock = pygame.time.Clock()
screen_size = 800, 600
pygame.display.set_mode(screen_size, FULLSCREEN)
pygame.mouse.set_visible(0)

# 加载重量图像
weight_image = pygame.image.load('weight.png')
weight_image = weight_image.convert() # ... 以匹配显示

# 你可能想要不同的速度，当然
speed = 5

# 创建精灵组并添加一个重量
sprites = pygame.sprite.RenderUpdates()
sprites.add(Weight(speed))

# 获取屏幕表面并填充它
screen = pygame.display.get_surface()
bg = (255, 255, 255) # 白色
screen.fill(bg)
pygame.display.flip()

# 用于擦除精灵的回调函数：
def clear_callback(surf, rect):
surf.fill(bg, rect)
while True:
clock.tick(fps)

# 检查退出事件：
for event in pygame.event.get():
if event.type == QUIT:
sys.exit()
if event.type == KEYDOWN and event.key == K_ESCAPE:
sys.exit()

# 擦除之前的精灵位置：
sprites.clear(screen, clear_callback)

# 更新所有精灵：
sprites.update()

# 绘制所有精灵：
updates = sprites.draw(screen)

# 更新显示的必要部分：
pygame.display.update(updates)
Listing 24-1
一个简单的“下落重量”动画（weights.py）
```

在打开外部终端并使用以下命令运行此程序之前，请确保`weights.py`和`weight.png`（重量图像）都在当前目录中：

```
$ python weights.py
```

您应该确保在执行此命令时，`weights.py`和`weight.png`（重量图像）都在当前目录中。图 24-2 显示了结果的截图。

![](img/118156_4_En_24_Fig2_HTML.jpg)

一个标记为 16 的重量块的插图。

图 24-2

下落重量的简单动画

大部分代码应该不言自明。然而，以下几点需要一些解释：

*   所有精灵对象都应该有两个属性，称为`image`和`rect`。前者应包含一个表面对象（一个图像），后者应包含一个矩形对象（只需使用`self.image.get_rect()`来初始化它）。这两个属性将在绘制精灵时使用。通过修改`self.rect`，您可以移动精灵。

*   表面对象有一个名为`convert`的方法，可以用来创建具有不同颜色模型的副本。您不需要担心细节，但使用不带任何参数的`convert`创建的表面将针对当前显示进行优化，显示速度将尽可能快。

*   颜色通过 RGB 三元组（红-绿-蓝，每个值都是 0-255）指定，因此元组`(255, 255, 255)`表示白色。

您可以通过将属性（如`self.rect`）赋值给其属性（`top`、`bottom`、`left`、`right`、`topleft`、`topright`、`bottomleft`、`bottomright`、`size`、`width`、`height`、`center`、`centerx`、`centery`、`midleft`、`midright`、`midtop`和`midbottom`）或调用方法（如`inflate`或`move`）来修改矩形。这些方法都在 Pygame 文档中进行了描述（在`http://pygame.org/docs/ref/rect.xhtml`）。

现在，Pygame 的技术细节已经就绪，是时候扩展和重构游戏逻辑了。

## 第二次实现

在本节中，我不再一步一步地引导您进行设计和实现，而是在源代码中添加了大量的注释和文档字符串，如列表 24-2 到 24-4 所示。您可以检查源代码（“使用源代码”，记住？）以了解其工作原理，但以下是关键要点（以及一些不太直观的细节）：

*   游戏由五个文件组成：`config.py`，其中包含各种配置变量；`objects.py`，其中包含游戏对象的实现；`squish.py`，其中包含主要的`Game`类和各种游戏状态类；以及`weight.png`和`banana.png`，这是游戏中使用的两个图像。
*   矩形方法`clamp`确保矩形位于另一个矩形内，如果需要，将其移动。这用于确保香蕉不会移出屏幕。
*   矩形方法`inflate`通过给定像素数在水平和垂直方向上调整矩形的大小。这用于缩小香蕉边界，以便在击中（或“挤压”）之前允许香蕉和重量之间有一些重叠。
*   游戏本身由一个游戏对象和多个游戏状态组成。游戏对象一次只有一个状态，状态负责处理事件并在屏幕上显示自己。状态还可以告诉游戏切换到另一个状态。（例如，`Level`状态可能会告诉游戏切换到`GameOver`状态。）

就是这样。在 Spyder IDE 中，将列表 24-2 中的代码复制到编辑器中，并将其保存为`config.py`，将列表 24-3 中的代码复制到编辑器中，并将其保存为`objects.py`，最后将列表 24-4 中的代码复制到编辑器中，并将其保存为`squish.py`。所有这些文件都必须添加到`chapt24`项目中。

```
"此模块包含 Squish 游戏的主要游戏逻辑。"
import os, sys, pygame
from pygame.locals import *
import objects, config
class State:
    """
    一个通用的游戏状态类，可以处理事件并在给定的表面上显示自己。
    """
    def handle(self, event):
        """
        默认事件处理仅处理退出。
        """
        if event.type == QUIT:
            sys.exit()
        if event.type == KEYDOWN and event.key == K_ESCAPE:
            sys.exit()
    def first_display(self, screen):
        """
        用于首次显示 State。用背景颜色填充屏幕。
        """
        screen.fill(config.background_color)

        # 记得调用 flip，以便使更改可见：
        pygame.display.flip()
    def display(self, screen):
        """
        用于在已显示一次之后显示 State。默认行为是不做任何事情。
        """
        pass
class Level(State):
    """
    一个游戏关卡。负责计算已掉落的重量数量，移动精灵，以及与游戏逻辑相关的其他任务。
    """
    def __init__(self, number=1):
        self.number = number

        # 本关卡剩余要躲避的重量数量？
        self.remaining = config.weights_per_level
        speed = config.drop_speed

        # 每超过 1 级，增加一个 speed_increase：
        speed += (self.number-1) * config.speed_increase

        # 创建重量和香蕉：
        self.weight = objects.Weight(speed)
        self.banana = objects.Banana()
        both = self.weight, self.banana # 这可能包含更多的精灵...
        self.sprites = pygame.sprite.RenderUpdates(both)
    def update(self, game):
        "从上一帧更新游戏状态。"

        # 更新所有精灵：
        self.sprites.update()

        # 如果香蕉碰到重量，告诉游戏切换到 GameOver 状态：
        if self.banana.touches(self.weight):
            game.next_state = GameOver()

        # 否则，如果重量已着陆，重置它。如果本关的所有重量都已躲避，告诉游戏切换到 LevelCleared 状态：
        elif self.weight.landed:
            self.weight.reset()
            self.remaining -= 1
            if self.remaining == 0:
                game.next_state = LevelCleared(self.number)
    def display(self, screen):
        """
        在首次显示（简单地擦除屏幕）之后显示状态。与 firstDisplay 相反，此方法使用 pygame.display.update 与需要更新的矩形列表，由 self.sprites.draw 提供。
        """
        screen.fill(config.background_color)
        updates = self.sprites.draw(screen)
        pygame.display.update(updates)
class Paused(State):
    """
    一个简单的暂停游戏状态，可以通过按键盘键或鼠标按钮退出。
    """
    finished = 0 # 用户是否结束暂停？
    image = None # 如果你想设置一个文件名，请设置此为文件名
    text = ''    # 设置为一些有用的文本
    def handle(self, event):
        """
        通过委托给 State（处理一般退出）并响应按键和鼠标点击来处理事件。如果按下了键或点击了鼠标（即 self.finished 为 true），则设置 self.finished 为 true。
        """
        State.handle(self, event)
        if event.type in [MOUSEBUTTONDOWN, KEYDOWN]:
            self.finished = 1
    def update(self, game):
        """
        更新关卡。如果按下了键或点击了鼠标（即 self.finished 为 true），告诉游戏移动到由 self.next_state()表示的状态（应由子类实现）。
        """
        if self.finished:
            game.next_state = self.next_state()
    def first_display(self, screen):
        """
        首次显示 Paused 状态时，绘制图像（如果有）并渲染文本。
        """

        # 首先，通过用背景颜色填充屏幕来清除屏幕：
        screen.fill(config.background_color)

        # 创建一个具有默认外观和指定大小的 Font 对象：
        font = pygame.font.Font(None, config.font_size)

        # 获取 self.text 中的文本行，忽略顶部或底部的空行：
        lines = self.text.strip().splitlines()

        # 计算文本的高度（使用 font.get_linesize()获取每行文本的高度）：
        height = len(lines) * font.get_linesize()

        # 计算文本的位置（在屏幕上居中）：
        center, top = screen.get_rect().center
        top -= height // 2

        # 如果要显示图像...
        if self.image:

            # 加载它：
            image = pygame.image.load(self.image).convert()

            # 获取其矩形：
            r = image.get_rect()

            # 将文本向下移动图像高度的一半：
            top += r.height // 2

            # 将图像放置在文本上方 20 像素处：
            r.midbottom = center, top - 20

            # 将图像绘制到屏幕上：
            screen.blit(image, r)
        antialias = 1   # 平滑文本
        black = 0, 0, 0 # 以黑色渲染

        # 渲染所有行，从计算出的 top 开始，每行向下移动 font.get_linesize()像素：
        for line in lines:
            text = font.render(line.strip(), antialias, black)
            r = text.get_rect()
            r.midtop = center, top
            screen.blit(text, r)
            top += font.get_linesize()

        # 显示所有更改：
        pygame.display.flip()
class Info(Paused):
    """
    一个简单的暂停状态，显示有关游戏的一些信息。它后面跟着一个 Level 状态（第一个关卡）。
    """
    next_state = Level
    text = '''
在这个游戏中，你是一个香蕉，
试图在自卫课程中生存下来，
参与者将用 16 吨的重量来“自卫”。
'''
class StartUp(Paused):
    """
    一个暂停状态，显示启动图像和欢迎信息。它后面跟着一个 Info 状态。
    """
    next_state = Info
    image = config.splash_image
    text = '''
欢迎来到 Squish，
水果自卫游戏。”
class LevelCleared(Paused):
    """
    一个暂停状态，通知用户他已经通过了一关。它后面跟着下一级状态。
    """
    def __init__(self, number):
        self.number = number
        self.text = '''Level {} cleared
Click to start next level'''.format(self.number)
    def next_state(self):
        return Level(self.number + 1)
class GameOver(Paused):
    """
    一个状态，通知用户他已经输掉了游戏。它后面跟着第一个关卡。
    """
    next_state = Level
    text = '''
Game Over
Click to Restart, Esc to Quit'''
class Game:
    """
    一个游戏对象，负责处理主事件循环，包括在不同游戏状态之间切换。
    """
    def __init__(self, *args):

        # 获取游戏和图像所在的目录：
        path = os.path.abspath(args[0])
        dir = os.path.split(path)[0]

        # 移动到该目录（以便稍后可以打开图像文件）：
        os.chdir(dir)

        # 开始时没有状态：
        self.state = None

        # 在第一次事件循环迭代中移动到 StartUp：
        self.next_state = StartUp()
    def run(self):
        """
        此方法使事情开始。它执行一些重要的初始化任务，并进入主事件循环。
        """
        pygame.init() # 这需要初始化所有 pygame 模块
        clock = pygame.time.Clock()

        # 决定是否在窗口中显示游戏或使用全屏：
        flag = 0                  # 默认（窗口）模式
        if config.full_screen:
            flag = FULLSCREEN     # 全屏模式
        screen_size = config.screen_size
        screen = pygame.display.set_mode(screen_size, flag)
        pygame.display.set_caption('Fruit Self Defense')
        pygame.mouse.set_visible(False)

        # 主循环：
        while True:
            clock.tick(config.fps)

            # (1) 如果 nextState 已更改，移动到新状态，并显示它（首次显示）：
            if self.state != self.next_state:
                self.state = self.next_state
                self.state.first_display(screen)

            # (2) 将事件处理委托给当前状态：
            for event in pygame.event.get():
                self.state.handle(event)

            # (3) 更新当前状态：
            self.state.update(self)

            # (4) 显示当前状态：
            self.state.display(screen)
if __name__ == '__main__':
    game = Game(*sys.argv)
    game.run()
```
Listing 24-4
主游戏模块（`squish.py`）

```
"此模块包含 Squish 游戏的游戏对象。"
import pygame, config, os
from random import randrange
class SquishSprite(pygame.sprite.Sprite):
    """
    Squish 中所有精灵的通用超类。构造函数负责加载图像、设置精灵矩形以及允许其移动的区域。该区域由屏幕大小和边距控制。
    """
    def __init__(self, image):
        super().__init__()
        self.image = pygame.image.load(image).convert()
        self.rect = self.image.get_rect()
        screen = pygame.display.get_surface()
        shrink = -config.margin * 2
        self.area = screen.get_rect().inflate(shrink, shrink)
class Weight(SquishSprite):
    """
    一个下落的重量。它使用 SquishSprite 构造函数设置其重量图像，并以构造函数中给出的速度下落。
    """
    def __init__(self, speed):
        super().__init__(config.weight_image)
        self.speed = speed
        self.reset()
    def reset(self):
        """
        将重量移动到屏幕顶部（刚好看不见）并放置在随机的水平位置。
        """
        x = randrange(self.area.left, self.area.right)
        self.rect.midbottom = x, 0
    def update(self):
        """
        垂直（向下）移动与速度相对应的距离。同时根据是否到达屏幕底部设置 landed 属性。
        """
        self.rect.top += self.speed
        self.landed = self.rect.top >= self.area.bottom
class Banana(SquishSprite):
    """
    一个绝望的香蕉。它使用 SquishSprite 构造函数设置其香蕉图像，并将保持在屏幕底部附近，其水平位置由当前鼠标位置（在一定的限制内）控制。
    """
    def __init__(self):
        super().__init__(config.banana_image)
        self.rect.bottom = self.area.bottom

        # 这些填充代表图像中无香蕉的部分。如果重量移动到这些区域，则不构成击中（或者说，更确切地说，是挤压）：
        self.pad_top = config.banana_pad_top
        self.pad_side = config.banana_pad_side
    def update(self):
        """
        将香蕉的中心 x 坐标设置为当前鼠标 x 坐标，然后使用 rect 方法 clamp 确保香蕉保持在允许的运动范围内。
        """
        self.rect.centerx = pygame.mouse.get_pos()[0]
        self.rect = self.rect.clamp(self.area)
    def touches(self, other):
        """
        确定香蕉是否接触另一个精灵（例如，一个重量）。除了使用 rect 方法 colliderect 之外，首先计算一个新的矩形（使用 rect 方法 inflate 与侧边和顶部填充），不包括香蕉顶部和侧面的“空”区域。
        """

        # 使用适当的填充缩小边界：
        bounds = self.rect.inflate(-self.pad_side, -self.pad_top)

        # 将边界移动到香蕉的底部：
        bounds.bottom = self.rect.bottom

        # 检查边界是否与另一个对象的 rect 相交：
        return bounds.colliderect(other.rect)
```
Listing 24-3
Squish 游戏对象（`objects.py`）

# Squish 配置文件

# -----------------------------

# 随意修改以下配置变量以适应您的口味。如果游戏速度过快或过慢，请尝试修改速度变量。

# 将这些更改为使用游戏中的其他图像：
`banana_image` = 'banana.png'
`weight_image` = 'weight.png'
`splash_image` = 'weight.png'

# 将这些更改为影响外观：
`screen_size` = 800, 600
`background_color` = 255, 255, 255
`margin` = 30
`full_screen` = 1
`font_size` = 48

# 这些影响游戏的行为：
`drop_speed` = 1
`banana_speed` = 10
`speed_increase` = 1
`weights_per_level` = 10
`banana_pad_top` = 40
`banana_pad_side` = 20

# 游戏速度

fps = 100

Listing 24-2
Squish 配置文件（`config.py`）

现在，打开外部终端并运行游戏，如下执行`squish.py`文件：

```
$ python squish.py
```

游戏的一些截图如图 24-3 至 24-6 所示。

![](img/118156_4_En_24_Fig6_HTML.jpg)

一块文本显示“游戏结束，点击重新开始，E s c 退出”。

图 24-6 “游戏结束”屏幕

![](img/118156_4_En_24_Fig5_HTML.jpg)

一块文本显示“42 级已通过，点击开始下一级”。

图 24-5 “关卡通过”屏幕

![](img/118156_4_En_24_Fig4_HTML.jpg)

一个标有 16 的重量块和香蕉的插图。重量在香蕉上方。

图 24-4 即将被挤压的香蕉

![](img/118156_4_En_24_Fig3_HTML.jpg)

一个标有 16 的重量块的插图。下面有文本“欢迎来到 Squish，水果自卫游戏”。

图 24-3 Squish 开场屏幕

## 进一步探索

以下是一些您可以改进游戏的思路：

*   为其添加声音。
*   记录分数。每个躲避的重量可能值 16 分，例如。是否保留高分文件？或者甚至一个在线高分服务器？
*   同时让更多对象下落。
*   改变逻辑：让玩家尝试被击中而不是躲避，就像 Peter Goode 的旧 Memotech 游戏 Egg Catcher 一样，这是 Squish 的主要灵感来源。
*   给玩家多条“生命”。
*   创建您游戏的独立可执行文件。（见第 18 章的详细信息。）

对于 Pygame 编程的一个更详细（并且非常有趣）的例子，请查看 Pygame 维护者 Pete Shinners 的 SolarWolf 游戏（[`http://www.pygame.org/shredwheat/solarwolf/index.xhtml`](http://www.pygame.org/shredwheat/solarwolf/index.xhtml)）。您可以在 Pygame 网站上找到大量信息和几个其他游戏。如果您对 Pygame 着迷，想要进行游戏开发，您可能想查看像[`http://www.gamedev.net`](http://www.gamedev.net)或[`http://gamedev.stackexchange.com`](http://gamedev.stackexchange.com)这样的网站。网络搜索应该会给出许多类似的网站。

### 接下来是什么？

嗯，就是这样。您已经完成了最后一个项目。如果您回顾一下您所取得的成就（假设您已经遵循了所有项目），您应该会对自己感到非常满意。所涉及主题的广度让您领略了 Python 编程世界中等待您的可能性。我希望您已经享受了到目前为止的旅程！最后五章提供了与这些前五章类似的内容，尽管它们更具探索性，而不是专注于创建单个程序。