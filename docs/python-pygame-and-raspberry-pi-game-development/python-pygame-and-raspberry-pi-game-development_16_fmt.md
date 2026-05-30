# 16. 游戏项目：贪吃蛇

在我们的第二个游戏中，我们将重新创建经典的贪吃蛇游戏。贪吃蛇自 20 世纪 70 年代末就已存在，如果你曾拥有诺基亚手机，上面可能就有这个游戏的一个版本。你控制一条蛇，使用方向键在屏幕上移动。你必须吃水果来成长。你不能碰到外壁或自己的身体。我提到过你会不断成长吗？见图 16-1。

![../images/435550_2_En_16_Chapter/435550_2_En_16_Fig1_HTML.jpg](img/435550_2_En_16_Fig1_HTML.jpg)

图 16-1 贪吃蛇游戏运行中

在这个游戏中，我们将介绍以下内容：

*   类的声明和实例（对象）
*   文件输入
*   基于单元格的碰撞检测
*   函数
*   文本字体

贪吃蛇将使用更多函数而非面向对象技术。在大多数情况下，我们在这个游戏中的对象仅用于组织目的。涉及的面向对象编程非常少。

## 函数

定义了以下函数：

*   `drawData`
*   `drawGameOver`
*   `drawSnake`
*   `drawWalls`
*   `headHitBody`
*   `headHitWall`
*   `loadImages`
*   `loadMapFile`
*   `loseLife`
*   `positionBerry`
*   `updateGame`

我们可以创建一个如图 16-2 所示的结构图，展示这些函数是如何协同工作的。

![../images/435550_2_En_16_Chapter/435550_2_En_16_Fig2_HTML.png](img/435550_2_En_16_Fig2_HTML.png)

图 16-2 贪吃蛇游戏的结构图

结构图展示了每个函数如何相互交互。括号内的函数并不存在，它们用于将同类函数分组。例如，绘制游戏画面会调用三个独立的函数。我们也可以创建另一个函数——这个就留给读者自行斟酌了。

## 贪吃蛇框架

贪吃蛇游戏的基本框架如下所示。在你的工作文件夹中创建一个新文件，并将其命名为 `snake.py`。请严格按照以下内容输入代码。在输入过程中，不要忘记阅读注释，这有助于你理解代码的运行逻辑以及作者（也就是我）的意图。在本节稍后部分，我们会用代码替换掉部分注释。在输入代码时，你应该将注释也包含在你的代码清单中，这些注释将作为后续代码的占位符。

```python
#!/usr/bin/python
import pygame, os, sys
import random
from pygame.locals import *
```

现在，你应该能认出我们程序那熟悉的开头了！包括 hash-bang 以及我们需要的 Python 模块导入：PyGame、OS 和 System。我们还为这个游戏导入了一个新模块：Random。这个模块将允许我们为浆果生成一个随机的起始位置。

```python
pygame.init()
fpsClock = pygame.time.Clock()
surface = pygame.display.set_mode((640, 480))
font = pygame.font.Font(None, 32)
```

为了缩小地图尺寸，游戏将在一个 640×480 的窗口中运行。我们稍后会看到如何创建地图。我们的 PyGame 初始化以及用于将一切保持在每秒 30 帧的时钟也在这里初始化。最后一点初始化工作是使用默认字体创建一个大小为 32 像素的字体对象。

```python
class Position:
    def __init__(self, x, y):
        self.x = x
        self.y = y
```

我们的第一个类很简单：`Position`。它用于保存一个地图块的位置。我们使用构造函数（在 Python 中，即 `__init__()` 方法）来传入 x 和 y 坐标。

```python
class GameData:
    def __init__(self):
        self.lives = 3
        self.isDead = False
        self.blocks = []
        self.tick = 250
        self.speed = 250
        self.level = 1
        self.berrycount = 0
        self.segments = 1
        self.frame = 0
        bx = random.randint(1, 38)
        by = random.randint(1, 28)
        self.berry = Position(bx, by)
        self.blocks.append(Position(20,15))
        self.blocks.append(Position(19,15))
        self.direction = 0
```

`GameData` 保存了我们需要存储的关于游戏的大部分数据。这些数据中的大部分都与玩家的蛇有关。

*   `lives` – 玩家剩余的命数。
*   `isDead` – 当蛇头碰到蛇尾或墙壁时，该值被设置为 `True`。
*   `blocks` – 构成蛇尾的方块列表。
*   `tick` – 用于倒计时到下一帧动画的累计值，单位为毫秒。
*   `speed` – 默认的滴答速度，单位也是毫秒。
*   `level` – 当前难度等级。
*   `berrycount` – 蛇在本关卡中吃掉的浆果数量。
*   `segments` – 吃掉一个浆果后增加的身体节数。该值会随关卡变化。
*   `frame` – 用于绘制蛇头的当前动画帧。蛇有两帧动画，与吃豆人类似。
*   `direction` – 蛇当前的移动方向。0 表示右，1 表示左，2 表示上，3 表示下。蛇只能在这四个方向之一移动，并且不能反向移动。例如，如果蛇正在向右移动，玩家不能向左移动，但可以向上或向下移动，或者继续向右。

蛇初始有两个方块，由两个 `Position` 类的实例表示；这意味着它有一个头部节段和一个尾部节段。每次吃掉一个浆果，身体节数就会增加。

浆果的位置 `bx` 和 `by` 用于将浆果放置在游戏屏幕上的某个位置。这些值存储在 `GameData` 类的 `berry` 属性中。

```python
def loseLife(gamedata):
    pass
def positionBerry(gamedata):
    pass
def loadMapFile(fileName):
    return None
def headHitBody(gamedata):
    return False
def headHitWall(map, gamedata):
    return False
def drawData(surface, gamedata):
    pass
def drawGameOver(surface):
    pass
def drawWalls(surface, img, map):
    pass
def drawSnake(surface, img, gamedata):
    pass
def updateGame(gamedata, gameTime):
    pass
def loadImages():
    return {}
```

这些就是结构图中绘制出的所有函数。

当我们开始实现游戏功能时，将详细讨论这些内容。

```python
images = loadImages()
images['berry'].set_colorkey((255, 0, 255))
```

我们的图像通过 `loadImages()` 函数加载。图像存储在一个字典中，键是字符串值。给出的示例显示，我们将“berry”图像的色键设置为紫色（红色=255，绿色=0，蓝色=255）。PyGame 不会绘制该图像中与指定颜色匹配的任何像素。这意味着你可以在图像中拥有透明像素。这对于窗口或像浆果这样的复杂形状非常有用。

```python
snakemap = loadMapFile('map.txt')
data = GameData()
quitGame = False
isPlaying = False
```

这些局部变量（位于主游戏循环中）用于存储地图、创建 `GameData` 类的实例、一个控制变量用于判断用户是否退出游戏，以及最后一个变量用于判断用户是否正在玩游戏。默认值为 `False`，因为我们希望以“游戏结束”模式启动游戏，以便用户选择是玩游戏还是退出应用程序。

```python
while not quitGame:
    for event in pygame.event.get():
        if event.type == QUIT:
            pygame.quit()
            sys.exit()
```

在真正的游戏中，你可能不希望用户关闭窗口就退出游戏。或者，至少你会希望提示他们确认操作。然而，在这个简单的游戏中，我们只是关闭游戏并退出到桌面。

```python
if isPlaying:
    x = random.randint(1, 38)
    y = random.randint(1, 28)
```

我们的屏幕尺寸是横向 40 个方块，纵向 30 个方块。对于 640×480 的屏幕来说，这意味着每个方块的大小是 16×16 像素。这里生成的随机值将用于放置浆果，供玩家控制的蛇吃掉。

我们的随机值范围是 1 到 38，因为我们希望生成一个包含 1 和 38 在内的值。我们的地图将是一个实心方块，构成游戏区域的边界。我们将在后续章节中详细讨论这一点。

```
rrect = images['berry'].get_rect()
rrect.left = data.berry.x * 16
rrect.top = data.berry.y * 16
```

现在我们有了 x 和 y 坐标的随机值，我们将把它们分配给浆果图像矩形的 `left` 和 `top` 字段。

坐标乘以 16，因为每个单元格的大小是 16×16。

```
# Do update stuff here
```

我们的更新例程将放在这里。这只是一个占位注释。这类注释将在本书中反复出现。如果你在“输入”代码中看到注释，请将其包含在你自己的源代码中。我们将在后面的文本中回到这一点，如果你没有它，可能会导致混淆。

```
isPlaying = (data.lives > 0)
```

这是一种简洁的方式，如果玩家没有剩余生命，则将 `isPlaying` 变量设置为 `false`。你可以轻松地将其重写为 `if` 语句。你会怎么做呢？

```
if (isPlaying):
```

`isPlaying` 的值可能在前一行之后发生了变化。这就是为什么我们在这里再次对这个变量进行 `if` 检查。

```
surface.fill((0, 0, 0))
# Do drawing stuff here
else:
```

如果游戏*没有*在运行，那么它就处于“游戏结束”模式。注意这个 `else`，因为它与*前一个* `if` 语句配对。“游戏结束”模式会向用户显示一条消息。如果用户想再次玩游戏，他们必须按下键盘上的“空格”键。

```
keys = pygame.key.get_pressed()
if (keys[K_SPACE]):
    isPlaying = True
    data = None
    data = GameData()
```

如果用户按下空格键，我们将 `isPlaying` 标志设置为 `true`，并将 `data` 重置为 `GameData` 的新实例。当你使用完一个对象后，将指向它的变量设置为 `None` 是一个好习惯。

```
drawGameOver(surface)
```

通过调用 `drawGameOver()` 函数来绘制“游戏结束”屏幕。

```
pygame.display.update()
fpsClock.tick(30)
```

我们的最后几行代码刷新屏幕（双缓冲显示）并将帧率限制在每秒最多 30 帧。保存程序。程序现在还不能运行；我们需要先加载图像和地图数据，才能在屏幕上看到任何内容。

## 图像

游戏需要以下图像：

*   `berry.png` – 蛇吃的浆果
*   `snake.png` – 一个多帧图像，包含蛇使用的所有图像
*   `wall.png` – 蛇无法穿过的方块

我们的图像是 16×16 像素，除了 `snake.png` 是 144×16 像素。原因是蛇所需的所有图像都包含在同一个文件中。见图 16-3。

![../images/435550_2_En_16_Chapter/435550_2_En_16_Fig3_HTML.jpg](img/435550_2_En_16_Fig3_HTML.jpg)

图 16-3 蛇的帧

这些图像，与本书中的所有示例一样，可以从 [`http://sloankelly.net`](http://sloankelly.net) 下载。

### 加载图像

复制或制作图像，并将它们放在与 `snake.py` 相同的目录中。找到 `loadImages()` 函数并将其修改为如下所示：

```
def loadImages():
    wall = pygame.image.load('wall.png')
    raspberry = pygame.image.load('berry.png')
    snake = pygame.image.load('snake.png')
```

图像是分别加载的，但我们将把它们放入一个字典中，以便将所有图像保存在一起。

```
return {'wall':wall, 'berry':raspberry, 'snake':snake}
```

下一步是创建并加载构成游戏屏幕的地图。

## 游戏地图

游戏的地图保存在一个名为 `map.txt` 的文本文件中。在与 `snake.py` 相同的文件夹中创建一个名为 `map.txt` 的新文件。在此文件中输入以下文本：

```
111111111111111111111111111111
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
100000000000000000000000000001
111111111111111111111111111111
```

这是 30 行文本。顶部和底部的行是：

```
111111111111111111111111111111
```

其余的行是：

```
100000000000000000000000000001
```

如果你愿意，可以尝试不同的 0 和 1 模式。每个 `0` 代表蛇可以穿过的开放空间。每个 `1` 代表一个墙块，如果蛇碰到它就会死亡。保存此文件并打开 `snake.py`。找到 `loadMapFile()` 函数并将其修改为：

```
def loadMapFile(fileName):
    f = open(fileName, 'r')
    content = f.readlines()
    f.close()
    return content
```

`readlines()` 方法将文件中的每一行文本读入一个列表。保存 `snake.py` 文件。

## 绘制“游戏结束”画面

如果现在运行游戏，我们将看不到任何内容，因为我们还没有实现任何绘制方法。让我们从显示“游戏结束”画面开始。找到 `drawGameOver()` 函数，并将其修改为：

```
def drawGameOver(surface):
    text1 = font.render("Game Over", 1, (255, 255, 255))
    text2 = font.render("Space to play or close the window", 1, (255, 255, 255))
```

字体的 `render()` 方法会创建一个恰好能容纳该文本的 PyGame 表面。`render()` 方法接受的参数分别是：要显示的字符串、抗锯齿级别以及颜色。

抗锯齿意味着文本边缘不会出现锯齿状。在图 16-4 中，你可以看到抗锯齿效果与无抗锯齿效果的对比。

![../images/435550_2_En_16_Chapter/435550_2_En_16_Fig4_HTML.jpg](img/435550_2_En_16_Fig4_HTML.jpg)

图 16-4 抗锯齿版本的字体显示在图片的下半部分

图片从中间被分割，红线左侧显示的是抗锯齿文本，右侧显示的是锯齿文本。

```
cx = surface.get_width() / 2
cy = surface.get_height() / 2
textpos1 = text1.get_rect(centerx=cx, top=cy - 48)
textpos2 = text2.get_rect(centerx=cx, top=cy)
```

这里我们使用了命名参数，因为我们不需要指定文本位置的所有值。这两行代码创建了用于将文本放置在屏幕中央的矩形。

```
surface.blit(text1, textpos1)
surface.blit(text2, textpos2)
```

传递给函数的表面实例的 `blit()` 方法用于在表面上绘制文本。保存并运行游戏。现在运行游戏时，你应该会看到以下画面（如图 16-5 所示）：

![../images/435550_2_En_16_Chapter/435550_2_En_16_Fig5_HTML.jpg](img/435550_2_En_16_Fig5_HTML.jpg)

图 16-5 游戏启动时显示的“游戏结束”画面

完成后关闭窗口。如果你按下空格键，屏幕将变为空白且无任何反应，因为我们还没有添加更新或绘制屏幕的函数。现在让我们添加绘制函数。

## 绘制游戏

蛇、游戏区域以及游戏数据（玩家生命数、得分和关卡文本）的绘制由三个函数完成：

*   `drawWalls`
*   `drawSnake`
*   `drawData`

在 `snake.py` 中，向下滚动源代码，找到以下行：

```
# Do drawing stuff here
```

在该注释下方添加以下代码行。请确保每行的缩进（制表符）数量正确。每行的左列应直接对齐注释的 `#` 符号下方：

```
drawWalls(surface, images['wall'], snakemap)
surface.blit(images['berry'], rrect)
drawSnake(surface, images['snake'], data)
drawData(surface, data)
```

没有专门绘制浆果的例程，因此我们直接调用主表面的 `blit()` 方法。在屏幕上绘制内容是有顺序的。后绘制的图像会显示在先绘制的图像之上。因此，墙壁显示在蛇的后面，而蛇显示在生命数/得分显示的后面。

## 绘制墙壁

墙壁由 `drawWalls()` 函数绘制。在源代码中找到此函数，并将其修改为：

```
def drawWalls(surface, img, map):
```

该函数接受三个参数。第一个参数是我们要在上面绘制墙壁块的主表面。第二个参数是用于表示墙壁砖块的图像。第三个参数是地图数据，即我们之前从文件中加载的数据。

```
row = 0
for line in map:
    col = 0
    for char in line:
        if ( char == '1'):
```

我们检查行中的每个字符。如果字符是 `'1'`，我们就放置一个方块。由于我们记录了行（变量 `row`）和列（变量 `col`），计算屏幕上的位置只需将每个值乘以 16。为什么？因为我们的方块图像是 16×16 像素，而我们的文件并非按像素映射。相反，地图文件中的每个字符代表一个 16×16 的方块。

它是一个从零到我们给定的最大行和列的字符数组。在这个游戏中，最大范围是 40 个方块乘以 30 个方块。对于 640×480 的屏幕，每个方块就是 16×16 像素。

```
imgRect = img.get_rect()
imgRect.left = col * 16
imgRect.top = row * 16
surface.blit(img, imgRect)
```

每次绘制方块时，都会更改图像矩形的 `left` 和 `top` 值，以确保图像在表面上的正确位置绘制。

```
col += 1
row += 1
```

保存并运行游戏。当你按下空格键开始游戏时，你将看到游戏场地周围的墙壁和浆果。准备好后关闭游戏，让我们开始添加生命数、关卡和得分显示。见图 16-6。

![../images/435550_2_En_16_Chapter/435550_2_En_16_Fig6_HTML.jpg](img/435550_2_En_16_Fig6_HTML.jpg)

图 16-6

运行到此处代码时显示的墙壁和浆果

## 绘制玩家数据

玩家需要一些关于他们表现如何的反馈。这通常是指示他们的得分、剩余生命数以及当前关卡。我们将向 `drawData()` 函数添加代码，为玩家提供反馈。在代码中找到 `drawData()` 函数，并将其修改为：

```
def drawData(surface, gamedata):
```

该函数接受两个参数。第一个参数是我们要在上面绘制数据的表面。第二个参数是实际的游戏数据本身。这里引入了一个新的字符串函数，叫做 `format`。它类似于 `print()` 方法中使用的格式，但结果可以存储在变量中。与使用 `%d` 和 `%s` 表示数字和字符串不同，这里使用占位符。第一个变量是 `{0}`，第二个是 `{1}`，依此类推：

```
text = "Lives = {0}, Level = {1}"
info = text.format(gamedata.lives, gamedata.level)
text = font.render(info, 0, (255, 255, 255))
textpos = text.get_rect(centerx=surface.get_width()/2, top=32)
surface.blit(text, textpos)
```

数据通过使用元组将数据注入字符串的方式渲染为文本。这被称为字符串格式化，我们在之前章节讨论元组时见过这类代码。

此时保存程序。如果你愿意，可以运行它。这次，当游戏启动时，你将在屏幕顶部看到玩家的生命数和当前关卡。

## 绘制蛇

绘制蛇比我们之前的绘制函数要稍微复杂一些——这就是为什么我把它留到最后！我们的蛇图像（实际的 .png 文件）尺寸为 144×16 像素，这意味着它包含了九个 16×16 的图像。我们需要以某种方式将它们分割成独立的图像。

在代码中找到 `drawSnake()` 函数，并将其修改为：

```
def drawSnake(surface, img, gamedata):
```

该函数接收三个参数。第一个参数是蛇要绘制在上面的表面（`surface`）。第二个参数是蛇的图像，最后一个参数是 `GameData` 实例。它保存了关于蛇的所有信息。具体来说，`GameData` 类的 `blocks` 属性包含一个坐标列表，列的范围是 0..39，行的范围是 0..29。这些坐标以 `Position` 类的实例形式存储。

这些坐标是 `Position` 类的实例。`blocks` 属性是一个列表，随着蛇的增长，该列表中的项目数量也会增加。

```
first = True
```

这里将其设置为 `True`，因为绘制的第一个方块是特殊的。它是蛇的头部。我们在此处绘制的图像取决于：

*   蛇面对的方向

*   它的嘴是张开还是闭合

再次查看图 16-7 中的蛇图像。

![../images/435550_2_En_16_Chapter/435550_2_En_16_Fig7_HTML.jpg](img/435550_2_En_16_Fig7_HTML.jpg)

图 16-7

蛇图像包含了蛇头部和尾部的编码数据

子图像实际上是有规律的。最后一个单元格是普通的尾部方块。剩下的八个方块代表蛇的头部。它们在数组中的位置对应蛇的方向：

*   0 – 右

*   1 – 左

*   2 – 上

*   3 – 下

如果我们把方向编号（存储在 `GameData` 的 `direction` 属性中）乘以 2，就能得到我们想要图像的起始单元格编号。蛇的头部也是动画化的——它会张开和闭合。我们只需加上当前帧（`GameData` 的 `frame` 属性）就能得到所需的图像。

```
for b in gamedata.blocks:
    dest = (b.x * 16, b.y * 16, 16, 16)
```

我们遍历列表中蛇的所有方块（位置）。目标位置是一个简单的计算：位置乘以单个单元格的尺寸（16×16 像素），从而得到屏幕坐标。

```
if first:
    first = False
    src = (((gamedata.direction * 2) + gamedata.frame) * 16, 0, 16, 16)
```

如果我们在列表的头部，就绘制蛇的头部。请记住，我们可以通过指定一个元组来绘制图像的一部分，该元组表示子图像的起始 x 和 y 像素，以及它的宽度和高度。

对于我们的蛇，子图像的 x 坐标使用以下公式计算：

*((direction * 2) + animation_frame) * 16*

我们的图像取自精灵表的顶部，顶部是 y 坐标为 0（零）的位置。我们的宽度和高度尺寸也固定为 16×16 像素。

```
else:
    src = (8 * 16, 0, 16, 16)
```

对于普通方块，我们只想绘制 `snake.png` 文件中的最后一个图像。这是最右边的 16×16 方块，恰好是图像的第八帧。我们可以硬编码这个值，但在这种情况下，`8 * 16` 使代码更具描述性。

```
surface.blit(img, dest, src)
```

保存并运行游戏，你将看到蛇、墙壁和玩家数据，如图 16-8 所示。

![../images/435550_2_En_16_Chapter/435550_2_En_16_Fig8_HTML.jpg](img/435550_2_En_16_Fig8_HTML.jpg)

图 16-8

蛇、浆果和墙壁

## 更新游戏

静态画面虽然有趣，但无法替代实际玩游戏！然而，我们还没有实现任何用于获取玩家输入、检测碰撞或更新玩家数据的例程。找到下面这行代码：

```
# Do update stuff here
```

在这行代码之后，添加以下代码：

```
updateGame(data, fpsClock.get_time())
```

大部分更新代码位于 `updateGame()` 函数中。我们稍后将详细分析它。

```
crashed = headHitWall(snakemap, data) or headHitBody(data)
if (crashed):
    loseLife(data)
    positionBerry(data)
```

现在我们测试蛇的头部是否撞到了墙壁（`headHitWall()` 函数）或自己的身体（`headHitBody()` 函数）。如果是这种情况，玩家将失去一条生命，并且浆果会被重新放置。

### updateGame() 方法

这是游戏中最大的方法，也是工作量最大的方法。它的目的是：

*   更新蛇的头部和尾部

*   获取玩家输入

*   检查蛇的头部是否撞到了浆果

浏览到代码中看起来像这样的部分：

```
def updateGame(gamedata, gameTime):
    pass
```

将此函数修改为：

```
def updateGame(gamedata, gameTime):
    gamedata.tick -= gameTime
    head = gamedata.blocks[0]
```

游戏的每个部分可以以不同的速率更新。例如，你可能只想每秒更新游戏的某些部分一次，而其他部分你可能想每秒更新 30 次。这可以通过读取系统时钟并确定自上次调用代码以来的毫秒数来实现。在此方法中，我们传入自上次调用以来的时间差（以毫秒为单位）作为 `gameTime`。

`gamedata` 的 `tick` 减去当前游戏时间。当此计数器归零时，我们更新蛇的头部以显示其闭合（如果当前是张开）或张开（如果当前是闭合）。我们还会记下蛇头部的当前位置。这始终是 `gamedata` 的 `blocks` 属性的第零个元素。

```
if (gamedata.tick < 0):
gamedata.tick += gamedata.speed
gamedata.frame += 1
gamedata.frame %= 2
```

如果 `tick` 属性小于零，我们将 `speed` 加到它上面以重新启动计时器。然后我们将当前帧计数加一。我们使用取模运算将值限制为 0 或 1，因为我们只有两帧动画。在其他语言中，有 `switch` 或 `case` 语句。在 Python 中并非如此（抱歉），但使用嵌套的 `if/elif` 语句很容易实现。

```
if (gamedata.direction == 0):
move = (1, 0)
elif (gamedata.direction == 1):
move = (-1, 0)
elif (gamedata.direction == 2):
move = (0, -1)
else:
move = (0, 1)
```

在贪吃蛇游戏中，蛇总是在移动；玩家只控制方向。根据玩家希望蛇移动的方向，创建相应的元组。

```
newpos = Position(head.x + move[0], head.y + move[1])
```

然后使用这个元组生成并存储蛇头部的新位置。

```
first = True
for b in gamedata.blocks:
temp = Position(b.x, b.y)
b.x = newpos.x
b.y = newpos.y
newpos = Position(temp.x, temp.y)
```

蛇的尾部向前移动以跟随头部。这当然只是一种错觉；我们实际做的是将蛇的各个部分移动到前一个部分的位置。

### 蛇的移动

继续讲解 `updateGame()` 函数；蛇的移动被限制在四个方向之一：左、右、上、下。玩家实际上只能建议移动方向：蛇本身会自行移动。蛇的方向由玩家通过按下键盘上的方向键之一来选择。

为了获取键盘输入，我们获取当前按下的键列表：

```
keys = pygame.key.get_pressed()
```

`get_pressed()` 方法返回一个布尔值字典。现在我们有了按下的键，就可以测试每个方向键，看玩家是否按下了它。我们还必须确保玩家不会试图向相反方向移动。如果蛇已经向左移动，玩家就不能向右转；如果蛇已经向下移动，玩家就不能向上转，以此类推。

```
if (keys[K_RIGHT] and gamedata.direction != 1):
gamedata.direction = 0
elif (keys[K_LEFT] and gamedata.direction != 0):
gamedata.direction = 1
elif(keys[K_UP] and gamedata.direction != 3):
gamedata.direction = 2
elif(keys[K_DOWN] and gamedata.direction != 2):
gamedata.direction = 3
```

我们将当前方向存储在 `gamedata` 实例的 `direction` 字段中。

### 触碰浆果

`updateGame()` 函数的最后一部分是处理蛇头碰到浆果时的反应。为了推进游戏进程，玩家必须让蛇“吃掉”出现在游戏场地上的浆果。要“吃掉”浆果，玩家需要将蛇头引导到浆果所在的单元格。一旦浆果被“吞噬”，一个新的浆果会出现在屏幕上的另一个随机位置，并且蛇会增长一定数量的节段。节段的数量取决于玩家所处的关卡。关卡越高，蛇增加的节段就越多。

```
if (head.x == gamedata.berry.x and head.y == gamedata.berry.y):
lastIdx = len(gamedata.blocks) - 1
for i in range(gamedata.segments):
blockX = gamedata.blocks[lastIdx].x
blockY = gamedata.blocks[lastIdx].y
gamedata.blocks.append(Position(blockX, blockY))
```

如果蛇头与浆果位于同一个单元格，那么我们就将相应数量的节段追加到蛇的尾部。追加到尾部的节段数量取决于游戏中的关卡。关卡越高，增加的节段就越多。这使得游戏在后面的关卡中更加困难，因为每吃掉一个浆果，蛇的节段就会更多。

```
bx = random.randint(1, 38)
by = random.randint(1, 28)
gamedata.berry = Position(bx, by)
gamedata.berrycount += 1
```

接下来，我们生成一个新的位置，并将其设置为浆果的位置。我们还会增加一个计数器，记录蛇已经吃掉的浆果数量。

如果我们的蛇吃掉了十个浆果，我们就进入下一关。这会产生额外效果：增加蛇的移动速度（增加一点额外的刺激！），以及每次蛇吃掉浆果时增加到玩家身上的节段数量。

我们将节段数量限制为 64，并将更新速度（以毫秒为单位）限制为 100：

```
if (gamedata.berrycount == 10):
gamedata.berrycount = 0
gamedata.speed -= 25
gamedata.level += 1
gamedata.segments *= 2
if (gamedata.segments > 64):
gamedata.segments = 64
if (gamedata.speed < 100):
gamedata.speed = 100
```

## 碰撞检测

正如我们所见，这个游戏中的碰撞检测是基于单元格而非像素进行的。从某些方面来说，这使我们的工作更简单，因为我们只需要确定一个方块何时与另一个方块重叠，换句话说，它们占据了同一个单元格。

### 辅助函数

有四个函数我们还没有填充，但没有它们，我们将无法检测玩家是否撞到了墙壁，或者蛇是否碰到了自己。我们缺失的实现是：

*   `loseLife()`

*   `positionBerry()`

*   `headHitBody()`

*   `headHitWall()`

#### 失去一条命

当蛇头撞到自己的尾巴或墙壁时，玩家会失去一条命。发生这种情况时，我们会移除构成蛇尾的所有当前方块，并从生命数中减去 1。然后，我们向蛇添加两个方块，让玩家重新开始。在代码中找到 `loseLife` 并将其修改为如下所示：

```
def loseLife(gamedata):
gamedata.lives -= 1
gamedata.direction = 0
```

将生命数减一，并将方向重置为向右。

```
gamedata.blocks[:] = []
```

这行代码移除列表中的所有项目。

```
gamedata.blocks.append(Position(20,15))
gamedata.blocks.append(Position(19,15))
```

在默认位置向蛇添加两个新方块。

#### 重新定位浆果

当玩家死亡时，我们必须为浆果找到一个新位置。在代码中找到 `positionBerry` 函数并将其修改为如下所示：

```
def positionBerry(gamedata):
bx = random.randint(1, 38)
by = random.randint(1, 28)
found = True
```

首先，我们在游戏场地内生成一个随机数。然后，我们遍历所有游戏方块，确保不会在蛇身内部随机生成一个位置：

```
while (found):
found = False
for b in gamedata.blocks:
if (b.x == bx and b.y == by):
found = True
```

检查浆果是否与蛇的方块占据相同位置很容易。我们只需要检查两个值是否相等：浆果的 x 和 y 坐标与每个方块的 x 和 y 坐标。

```
if (found):
bx = random.randint(1, 38)
by = random.randint(1, 28)
```

如果浆果位于包含方块的单元格上，`found` 将被设置为 `True`。如果发生这种情况，我们为 `bx` 和 `by` 变量分配新值，然后重试。

```
gamedata.berry = Position(bx, by)
```

一旦我们找到一个不包含蛇身方块的单元格，就将该位置分配给游戏数据的 `berry` 字段。

#### 测试蛇身碰撞

蛇头不能“触碰”自己的身体。每次更新蛇时，我们还必须检查蛇头是否碰到了身体。我们基于单元格的碰撞检测使这变得容易。我们只需要将蛇头的 x 和 y 坐标与构成蛇身的其余方块的 x 和 y 坐标进行比较。找到 `headHitBody` 函数并将其修改为如下所示：

```python
def headHitBody(gamedata):
    head = gamedata.blocks[0]
```

创建一个变量来保存对构成蛇的方块列表中第一个方块的引用。这就是蛇头。

```python
for b in gamedata.blocks:
```

逐个遍历每个方块。

```python
if (b != head):
```

如果该方块不是蛇头，则检查蛇头是否与当前方块位于同一个单元格。

```python
if(b.x == head.x and b.y == head.y):
    return True
```

如果蛇头与蛇身上的某个方块位于相同位置，则向函数调用者返回 `True`。

```python
return False
```

否则，返回 `False`，向调用者指示没有发生碰撞。

#### 测试墙壁碰撞

我们需要填充的最后一个函数是测试蛇头是否撞到墙壁。找到 `headHitWall` 函数并将其修改为如下所示：

```python
def headHitWall(map, gamedata):
    row = 0
    for line in map:
        col = 0
        for char in line:
            if ( char == '1'):
```

对于行中的每个字符，我们检查它是否是墙壁字符。我们的地图文件包含 0 和 1；任何 `'1'` 都代表游戏场地中的一堵墙。我们的控制变量 `col` 和 `row` 会与方块列表中第零个元素（即蛇头）的当前位置进行比较。

```python
            if (gamedata.blocks[0].x == col and gamedata.blocks[0].y == row):
                return True
            col += 1
        row += 1
    return False
```

## 结论

保存游戏并运行它。你应该能够开始玩贪吃蛇了。如果遇到任何错误，请对照书中的文本检查代码，确保没有输错任何字母。记住，空白字符很重要：那些“制表符”必须放在正确的位置！最后一种选择是从 [`http://sloankelly.net`](http://sloankelly.net) 下载代码，并将你的代码与那里的代码进行比对。

作为练习，修改“生命/关卡”指示器，使其显示收集到的浆果数量。如果每个浆果值 5 分，并且进入下一关额外奖励玩家 100 分，会怎样？你需要在 `GameData` 中添加哪些变量？