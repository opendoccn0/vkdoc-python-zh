# 20. 游戏项目：太空入侵者

我们最后的街机风格游戏项目是太空入侵者，它汇集了到目前为止我们所做的一切。我们将声音、动画、MVC 和有限状态机整合在一个游戏中。见图 20-1。

![../images/435550_2_En_20_Chapter/435550_2_En_20_Fig1_HTML.jpg](img/435550_2_En_20_Fig1_HTML.jpg)

图 20-1. 太空入侵者游戏运行中

在开始之前，请在 `pygamebook` 文件夹内创建一个名为 `projects` 的新文件夹（如果尚不存在）。在 `projects` 文件夹内，再创建一个名为 `invaders` 的文件夹。本项目创建的所有文件都将存储在此处。本项目将使用多个文件，它们分别是：

*   `bitmapfont.py` – 包含位图字体的精灵表
*   `bullet.py` – 子弹类
*   `collision.py` – 碰撞类
*   `interstitial.py` – 过渡屏幕，即“准备”和“游戏结束”屏幕
*   `invaders.py` – 实际可运行的游戏；这是“主”程序，负责创建框架并实例化所有对象
*   `invadersgame.py` – 实际的“游戏进行中”状态类
*   `menu.py` – 菜单类
*   `player.py` – 玩家类
*   `raspigame.py` – 基础类，可用于扩展以创建自己的游戏
*   `swarm.py` – 外星人群类

我们的音效有三个 WAV 文件：

*   `aliendie.wav`
*   `playerdie.wav`
*   `playershoot.wav`

我们还有几个 PNG 文件，包含所有入侵者、玩家、显示字体（我们使用的是位图字体）和子弹的动画帧：

*   `alienbullet.png`
*   `bullet.png`
*   `explosion.png`
*   `fasttracker2-style_12×12.png`
*   `invaders.png`
*   `ship.png`

所有源代码和资源（图像和声音文件）都可以从 [sloankelly.​net](http://sloankelly.net) 网站的“资源”部分下载。

## 类

本项目将定义以下类：

*   `BitmapFont` – 允许在 PyGame 表面上绘制位图字体。
*   `BulletController`, `BulletModel`, `BulletView` – “子弹”实体的 MVC 类。子弹可以由外星人群或玩家“拥有”。
*   `CollisionController` – 处理游戏的碰撞检测。包括玩家/子弹、外星人/子弹以及玩家/外星人的碰撞检测。
*   `ExplosionController`, `ExplosionModel`, `ExplosionModelList`, `ExplosionView` – “爆炸”实体的 MVC 类。当外星入侵者或玩家死亡时，会在其位置显示爆炸效果。
*   `GameState` – 所有游戏状态的基类。
*   `InterstitialState` – 过渡屏幕用于在视频游戏中显示“游戏结束”或“准备”消息。这是程序的一种“存在状态”；因此，`InterstitialState` 派生自名为 `GameState` 的状态基类。
*   `InvaderModel`, `SwarmController`, `InvaderView` – 外星入侵者群体的 MVC 类。没有为每个外星人单独设置控制器；相反，`SwarmController` 更新每个外星人的位置，并确定哪个外星人正在向玩家开火。
*   `PlayGameState` – 游戏进行中状态。
*   `MainMenuState` – 主菜单状态。
*   `PlayerController`, `PlayerLivesView`, `PlayerModel`, `PlayerView` – “玩家”实体的 MVC 类。
*   `RaspberryPiGame` – 包含我们在之前程序中看到的主更新循环。这实际上就是有限状态管理器。

## 有限状态机

游戏使用有限状态机（FSM）进行控制。图 20-2 中的图表显示了不同的状态以及游戏如何在它们之间转换。

![../images/435550_2_En_20_Chapter/435550_2_En_20_Fig2_HTML.png](img/435550_2_En_20_Fig2_HTML.png)

图 20-2. “太空入侵者”游戏有限状态机

游戏从主菜单状态开始，以“退出”游戏状态结束。正如您将看到的，“退出”游戏状态实际上并不是一个状态；它实际上是状态的缺失；我们将游戏的当前状态设置为 `None`，代码通过优雅地退出程序来处理这种情况。在我们的实现中，每个状态的基类被定义为 `GameState`。

## MVC 与“太空入侵者”

每个实体（玩家、外星人群、外星人）都有对应的模型、视图和控制器类。对于外星入侵者，控制器处理多个外星人实体。

## 框架

基本状态类和状态机管理器定义在一个名为 `raspigame.py` 的文件中。请创建此文件并输入以下代码：

```python
import pygame, os, sys
from pygame.locals import *
class GameState(object):
```

游戏状态类定义了一个接口，供 `RaspberryPiGame` 类使用。每个状态管理游戏的一个特定功能。例如：主菜单、实际游戏过程以及插屏画面。`GameState` 类使用了新的类定义格式。每个使用新格式的类都必须继承自 `object`。在 Python 中，继承一个类意味着将基类的名称放在类名后的括号中。

```python
def __init__(self, game):
    self.game = game
```

初始化游戏状态类。每个子类型都必须调用此方法。它接受一个参数，即游戏实例。

```python
def onEnter(self, previousState):
    pass
```

基类 `GameState` 不包含 `onEnter()` 的任何代码。继承 `GameState` 的类需要提供自己的定义。当首次进入该状态时，游戏会调用此方法。

```python
def onExit(self):
    pass
```

基类 `GameState` 不包含 `onExit()` 的任何代码。继承 `GameState` 的类需要提供自己的定义。当离开该状态时，游戏会调用此方法。

```python
def update(self, gameTime):
    pass
```

基类 `GameState` 不包含 `update()` 的任何代码。继承 `GameState` 的类需要提供自己的定义。游戏会调用此方法，允许状态更新自身。`gameTime`（以毫秒为单位）是自上次调用此方法以来经过的时间。

```python
def draw(self, surface):
    pass
```

基类 `GameState` 不包含 `draw()` 的任何代码。继承 `GameState` 的类需要提供自己的定义。游戏会调用此方法，允许状态绘制自身。传入的 `surface` 是当前的绘制表面。

```python
class RaspberryPiGame(object):
```

适用于树莓派的基本游戏面向对象框架。用户创建“状态”来改变在特定时间屏幕上显示或更新的内容。这实际上只是一个功能增强的状态管理器。

```python
def __init__(self, gameName, width, height):
    pygame.init()
    pygame.display.set_caption(gameName);
    self.fpsClock = pygame.time.Clock()
    self.mainwindow = pygame.display.set_mode((width, height))
    self.background = pygame.Color(0, 0, 0)
    self.currentState = None
```

类构造函数接受游戏名称作为参数，该名称将用于更改窗口的标题栏。构造函数创建主窗口、FPS 时钟以及游戏的默认背景颜色。当前状态初始设置为 `None`。

```python
def changeState(self, newState):
    if self.currentState != None:
        self.currentState.onExit()
    if newState == None:
        pygame.quit()
        sys.exit()
    oldState = self.currentState
    self.currentState = newState
    newState.onEnter(oldState)
```

此方法用于从一个状态转换到另一个状态。如果存在现有状态，则会调用该状态的 `onExit()` 方法。这将清理当前状态，并执行状态在退出时需要完成的任何任务。除非 `newState` 为 `None`，否则会调用新状态的 `onEnter` 方法。如果 `newState` 为 `None`，则游戏将终止。

```python
def run(self, initialState):
    self.changeState( initialState )
    while True:
        for event in pygame.event.get():
            if event.type == QUIT:
                pygame.quit()
                sys.exit()
        gameTime = self.fpsClock.get_time()
        if ( self.currentState != None ):
            self.currentState.update( gameTime )
        self.mainwindow.fill(self.background)
        if ( self.currentState != None ):
            self.currentState.draw ( self.mainwindow )
        pygame.display.update()
        self.fpsClock.tick(30)
```

我们之前见过多次的主游戏循环，现在已被移入 `run()` 方法。它负责处理所有事件管理、状态更新和显示。

保存文件。

### 位图字体

在测试玩家的坦克和子弹之前，我们必须先定义位图字体类。普通字体包含每个字符的数学表示。位图字体则提供一个包含构成字体的所有单个字符的精灵表。然后我们利用 PyGame 的内置功能将精灵表“切割”成这些单个字符。参见图 20-3。

![../images/435550_2_En_20_Chapter/435550_2_En_20_Fig3_HTML.jpg](img/435550_2_En_20_Fig3_HTML.jpg)

图 20-3.

取自 [*https://opengameart.org/content/8x8-ascii-bitmap-font-with-c-source*](https://opengameart.org/content/8x8-ascii-bitmap-font-with-c-source) 的位图字体示例

感谢 OpenGameArt（一个很棒的资源！）上的用户 `darkrose` 提供了本例中使用的示例位图字体。从上图可以看出，字母表中的每个字母和符号都以网格形式显示。它们按照 ASCII（美国信息交换标准码）字符集中的顺序排列。第一个可打印字符是空格，讽刺的是，它打印出一个空白。空格是 ASCII 字符集中的第 33 个字符，由于我们从零开始编号，因此空格对应 ASCII 码 32。

#### 切割图像

为了访问空格旁边的感叹号（ASCII 33），我们使用取模和除法技巧来计算该字符的行和列。

行数通过取字符的 ASCII 值（此处为 33）并除以列数来计算：

```
33 / 16 = 2
```

列数通过取字符的 ASCII 值并对列数取模来计算：

```
33 mod 16 = 1
```

因此，我们的感叹号字符 (!) 位于第 2 行、第 1 列。然后我们将这些值乘以每个单元格的像素数。我们的字符由 8×8 网格生成，因此我们将每个值乘以 8：

```
2 * 8 = 16
1 * 8 = 8
```

构成感叹号字符的 8×8 网格起始点的 x 和 y 坐标是 (8, 16)，如图 20-4 所示。

![../images/435550_2_En_20_Chapter/435550_2_En_20_Fig4_HTML.jpg](img/435550_2_En_20_Fig4_HTML.jpg)

图 20-4.

位图字体特写，显示感叹号字符的 8×8 网格的像素起始位置

在“太空入侵者”游戏中，位图字体的显示由 `BitmapFont` 类处理。我们现在就来定义这个类。创建一个新文件并将其命名为 `bitmapfont.py`。输入以下代码并保存文件。

不过这里有一个小问题。“太空入侵者”项目附带的字体没有前 32 个不可打印字符。它从空格字符开始。这其实不是大问题，但它增加了一个额外的步骤，需要将字符向下移动 32 个位置。请注意 `toIndex()` 方法。

```python
import pygame, os, sys
from pygame.locals import *

class BitmapFont(object):
    def __init__(self, fontFile, width, height):
        self.image = pygame.image.load(fontFile)
        self.cellWidth = width
        self.cellHeight = height
        width = self.image.get_rect().width
        height = self.image.get_rect().height
        self.cols = width / self.cellWidth
        self.rows = height / self.cellHeight
```

构造函数加载文件，并根据每个字符的宽度和高度计算字符表的列数和行数。

```python
    def draw(self, surface, msg, x, y):
        for c in msg:
            ch = self.toIndex(c)
            ox = ( ch % self.cols ) * self.cellWidth
            oy = ( ch / self.cols ) * self.cellHeight
```

这部分代码计算消息中当前字符在位图中的 x 和 y 偏移量。

```python
            cw = self.cellWidth
            ch = self.cellHeight
            sourceRect = (ox, oy, cw, ch)
            surface.blit(self.image, (x, y, cw, ch), sourceRect)
            x += self.cellWidth
```

最后，将部分图像 blit 到表面。

```python
    def centre(self, surface, msg, y):
        width = len(msg) * self.cellWidth
        halfWidth = surface.get_rect().width
        x = (halfWidth - width) / 2
        self.draw(surface, msg, x, y)
```

`centre()` 方法计算消息的总宽度并将其居中显示在行上。

```python
    def toIndex(self, char):
        return ord(char) - ord(' ')
```

我们用于“太空入侵者”的位图字体从空格（ASCII 32）开始。我们使用 Python 提供的 `ord()` 函数来获取字符的 ASCII 值。减去空格的 ASCII 值即可得到我们在位图字体中的索引值。

### 插屏画面

插屏画面是在关卡之间（“准备！”）、显示暂停画面或玩家死亡时（即出现“游戏结束”画面）显示的图像。创建一个名为 `interstitial.py` 的新文件并输入以下代码：

```python
import pygame, os, sys
from pygame.locals import *
from bitmapfont import *
from raspigame import *

class InterstitialState(GameState):
```

我们的 `InterstitialState` 类继承自 `GameState`。请记住：如果我们从一个类继承，我们需要将父类（或基类）的名称放在类名后面的括号中。

```python
    def __init__(self, game, msg, waitTimeMs, nextState):
        super(InterstitialState, self).__init__(game)
```

必须调用基类的构造函数。在 Python 中，必须将子类名称和子类实例 `self` 传递给 `super()` 方法。Python 3.0 通过“语法糖”方式“修复”了这个问题，允许你直接调用 `super()`。但树莓派附带的 Python 版本并非如此。

我们还必须直接调用构造函数；这就是为什么调用的是 `__init__()` 方法。基类的构造函数需要一个 `RaspiGame` 实例，因此需要将其传递给基类的构造函数。

```python
        self.nextState = nextState
        self.font = BitmapFont('fasttracker2-style_12x12.png', 12, 12)
        self.message = msg
        self.waitTimer = waitTimeMs
```

插屏状态的字段被初始化。

```python
    def update(self, gameTime):
        self.waitTimer -= gameTime
        if ( self.waitTimer < 0 ):
            self.game.changeState(self.nextState)
```

`update` 方法等待计时器归零。当计时器归零时，游戏被告知进入下一个状态。

```
def draw(self, surface):
    self.font.centre(surface, self.message, surface.get_rect().height / 2)
```

保存文件。

### 主菜单

主菜单包含两个选项：

*   开始游戏

*   退出

与插屏画面一样，主菜单也是 `GameState` 的子类。创建一个名为 `menu.py` 的新文件并输入以下代码：

```
import pygame, os, sys
from pygame.locals import *
from raspigame import *
from bitmapfont import *
```

我们的主菜单状态使用位图字体类在屏幕上绘制文本，并导入 `raspigame` 文件，因为 `MainMenuState` 是 `GameState` 的子类。`GameState` 定义在 `raspigame.py` 文件中。

```
class MainMenuState(GameState):
    def __init__(self, game):
        super(MainMenuState, self).__init__(game)
        self.playGameState = None
        self.font = BitmapFont('fasttracker2-style_12x12.png', 12, 12)
        self.index = 0
        self.inputTick = 0
        self.menuItems = ['开始游戏', '退出']
```

当前选中的选项存储在 `index` 中，菜单选项包含在 `menuItems` 列表中。

```
def setPlayState(self, state):
    self.playGameState = state
```

当前游戏状态被设置为 `state`。

```
def update(self, gameTime):
    keys = pygame.key.get_pressed()
    if ( (keys[K_UP] or keys[K_DOWN]) and self.inputTick == 0):
        self.inputTick = 250
        if ( keys[K_UP] ):
            self.index -= 1
            if (self.index < 0):
                self.index = len(self.menuItems) -1
        elif ( keys[K_DOWN] ):
            self.index += 1
            if (self.index == len(self.menuItems)):
                self.index = 0
```

用户按下上下箭头键来选择菜单选项。为了防止菜单选择失控，更新被限制为每秒四次（250 毫秒）。

```
    elif ( self.inputTick >0 ):
        self.inputTick -= gameTime
        if ( self.inputTick < 0 ):
            self.inputTick = 0
```

通过更新 `inputTick` 控制变量来防止选择失控。一旦它归零，输入再次被允许。

```
    if ( keys[K_SPACE] ):
        if (self.index == 1):
            self.game.changeState(None) # 退出游戏
        elif (self.index == 0):
            self.game.changeState(self.playGameState)
```

当用户按下空格键时，会测试当前选中的索引。如果用户选择了第零个元素，游戏将切换到 `playGameState`。如果用户选择了第一个元素，游戏将退出。

```
def draw(self, surface):
    self.font.centre(surface, "太空入侵者！", 48)
    count = 0
    y = surface.get_rect().height - len(self.menuItems) * 160
    for item in self.menuItems:
        itemText = "  "
        if ( count == self.index ):
            itemText = "> "
        itemText += item
        self.font.draw(surface, itemText, 25, y)
        y += 24
        count += 1
```

每个菜单选项都绘制在屏幕上。选中的菜单选项前面会加上一个 `>` 字符，以向玩家指示该选项已被选中。

保存文件。

## 玩家与子弹

子弹类处理已发射子弹的位置和集合。与本游戏中的所有实体一样，子弹被拆分为独立的模型、视图和控制器类。MVC 在本游戏中扮演着重要角色！

### 子弹类

在 Invaders 文件夹中创建一个新的 Python 文件，命名为 `bullet.py`。输入以下文本：

```
import pygame, os, sys
from pygame.locals import *
class BulletModel(object):
```

我们的子弹模型非常简单。它是一个包含 x 和 y 坐标的类，用于表示子弹在二维空间中的位置。它只有一个方法，名为 `update()`，该方法接收一个增量值，并将其加到子弹位置的 y 坐标上。

```
    def __init__(self, x, y):
        self.x = x
        self.y = y
```

将子弹在屏幕上的位置设置为 (x, y)。

```
    def update(self, delta):
        self.y = self.y + delta
```

更新子弹的 y 坐标。

```
class BulletController(object):
```

子弹控制器包含一个子弹列表。每次调用 `update()` 方法时，每个子弹都会被更新。

```
    def __init__(self, speed):
        self.countdown = 0
        self.bullets = []
        self.speed = speed
```

构造函数创建一个空的子弹对象数组，并将每个子弹的速度设置为 `speed`。`countdown` 变量用作玩家的冷却时间。玩家每 1000 毫秒才能发射一颗子弹。

```
    def clear(self):
        self.bullets[:] = []
```

清空子弹列表。

```
    def canFire(self):
        return self.countdown == 0 and len(self.bullets) < 3
```

只有当冷却时间结束且活跃子弹少于三颗时，玩家才能开火。

```
    def addBullet(self, x, y):
        self.bullets.append(BulletModel(x, y))
        self.countdown = 1000
```

一颗子弹被添加到系统中，冷却时间重置为 1 秒（1000 毫秒）。当冷却时间归零时，玩家可以再次开火。`countdown` 字段在 `update()` 方法中更新。

```
    def removeBullet(self, bullet):
        self.bullets.remove(bullet)
```

当子弹击中外星人或移出屏幕顶部时，会从列表中移除。

```
    def update(self, gameTime):
        killList = []
```

`killList` 保存将在本次更新中被移除的子弹。移出屏幕顶部的子弹会从列表中移除。

```
        if (self.countdown > 0):
            self.countdown = self.countdown - gameTime
        else:
            self.countdown = 0
```

`gameTime`（以毫秒为单位）从 `countdown` 字段中减去。

当 `countdown` 字段归零时，玩家可以再次开火。

```
        for b in self.bullets:
            b.update( self.speed * ( gameTime / 1000.0 ) )
            if (b.y < 0):
                killList.append(b)
```

每个子弹都会被更新。如果它们的 y 坐标小于零（子弹已移出屏幕顶部），则标记为待移除。

```
        for b in killList:
            self.removeBullet(b)
```

我们最后的子弹类是视图类。它从子弹控制器获取所有数据，并在屏幕上显示每个子弹。

```
class BulletView(object):
    def __init__(self, bulletController, imgpath):
        self.BulletController = bulletController
        self.image = pygame.image.load(imgpath)
```

用子弹控制器和子弹图片路径初始化子弹视图。

```
def render(self, surface):
    for b in self.BulletController.bullets:
        surface.blit(self.image, (b.x, b.y, 8, 8))
```

保存文件。

### 玩家类

创建一个名为`player.py`的新文件，并输入以下代码。玩家实体的 MVC 组件都包含在这个文件中。

```python
import pygame, os, sys
from pygame.locals import *
from bullet import *
from bitmapfont import *

class PlayerModel(object):
    def __init__(self, x, y):
        self.x = x
        self.y = y
        self.lives = 3
        self.score = 0
        self.speed = 100 # 像素/秒
```

玩家模型包含玩家实体的所有数据：其在屏幕上的位置（以 x 和 y 坐标表示）、生命数、玩家得分以及移动速度（以像素/秒为单位）。请记住：通过使用像素/秒，我们可以确保无论机器速度如何，都能获得一致的移动速度。

```python
class PlayerController(object):
    def __init__(self, x, y):
        self.model = PlayerModel(x, y)
        self.isPaused = False
        self.bullets = BulletController(-200) # 像素/秒
        self.shootSound = pygame.mixer.Sound('playershoot.wav')
```

构造函数创建了一个玩家模型实例和一个`BulletController`实例。子弹控制器接收一个参数，表示移动速度（以像素/秒为单位）。这是一个负值，因为我们要向屏幕“上方”移动，即趋向于零。为什么？嗯，请记住，在计算机中，屏幕左上角是位置 (0, 0)，右下角是 x 轴和 y 轴的最大值。

```python
def pause(self, isPaused):
    self.isPaused = isPaused
```

阻止玩家移动坦克。

```python
def update(self, gameTime):
    self.bullets.update(gameTime)
    if ( self.isPaused ):
        return
    keys = pygame.key.get_pressed()
    if (keys[K_RIGHT] and self.model.x < 768):
        self.model.x += ( gameTime/1000.0 ) * self.model.speed
    if (keys[K_LEFT] and self.model.x > 0):
        self.model.x -= ( gameTime/1000.0 ) * self.model.speed
```

玩家可以使用键盘上的光标（方向）键左右移动。位置根据游戏时间按移动速度的百分比更新。这使我们无论 CPU 速度或帧率如何，都能获得平滑的移动。

```python
    if (keys[K_SPACE] and self.bullets.canFire()):
        x = self.model.x + 9 # 子弹为 8 像素
        y = self.model.y - 16
        self.bullets.addBullet(x, y)
        self.shootSound.play()
```

当玩家按下空格键时，一颗子弹被添加到当前子弹列表中，并播放子弹射击音效。射击受到`BulletController`类的`canFire()`方法的限制。

```python
def hit(self, x, y, width, height):
    return (x >= self.model.x and y >= self.model.y and x + width <= self.model.x + 32 and y + height <= self.model.y + 32)
```

此方法允许我们通过将对象简化为其最纯粹的形式（其在空间中的位置及其宽度和高度）来测试与任何其他对象的碰撞。

玩家有两个视图类：`PlayerView`在屏幕底部显示玩家的坦克，`PlayerLivesView`显示玩家剩余的生命数。

```python
class PlayerView(object):
    def __init__(self, player, imgpath):
        self.player = player
        self.image = pygame.image.load(imgpath)
    def render(self, surface):
        surface.blit(self.image, (self.player.model.x, self.player.model.y, 32, 32))
```

`PlayerView`类有一个名为`render`的主要方法。它在玩家位置显示坦克。玩家模型被传递给视图。

```python
class PlayerLivesView(object):
    def __init__(self, player, imgpath):
        self.player = player
        self.image = pygame.image.load(imgpath)
        self.font = BitmapFont('fasttracker2-style_12x12.png', 12, 12)
```

构造函数接收两个参数：玩家模型和一个表示位图字体图片路径的字符串。

```python
    def render(self, surface):
        x = 8
        for life in range(0, self.player.model.lives):
            surface.blit(self.image, (x, 8, 32, 32))
            x += 40
        self.font.draw(surface, '1UP SCORE: ' + str(self.player.model.score), 160, 12)
```

`render`方法绘制飞船图像`lives`次，然后将玩家得分显示为`1UP SCORE: 00000`。

### 测试玩家类

我们可以通过在`player.py`文件中添加以下代码来测试玩家类。这部分是可选的，但它提供了一个清晰的示例，说明类可以独立于主程序进行测试。如果你不想添加这些代码，可以直接保存文件并进入下一节。

```python
if ( __name__ == '__main__'):
```

每个 Python 文件在运行时都会被赋予一个名称。如果这是主文件，即被运行的文件，它会被赋予特殊的名称`'main'`。如果是这种情况，我们将初始化 PyGame 并编写代码来测试我们的类。

```python
    pygame.init()
    fpsClock = pygame.time.Clock()
    surface = pygame.display.set_mode((800, 600))
    pygame.display.set_caption('Player Test')
    black = pygame.Color(0, 0, 0)
    player = PlayerController(0, 400)
    playerView = PlayerView(player, 'ship.png')
    playerLivesView = PlayerLivesView(player, 'ship.png')
```

为我们的玩家分别创建一个控制器、一个视图和一个生命值视图。

```python
    while True:
        for event in pygame.event.get():
            if event.type == QUIT:
                pygame.quit()
                sys.exit()
        player.update(fpsClock.get_time())
        surface.fill(black)
        playerView.render(surface)
        playerLivesView.render(surface)
        pygame.display.update()
        fpsClock.tick(30)
```

我们的主循环会检查用户是否选择了“QUIT”（即关闭了窗口），如果没有，则调用`update()`方法并渲染每个显示内容。保存`player.py`文件。

## 外星人群类

创建一个名为`swarm.py`的新 Python 文件。我们将在该文件中实现以下类：

*   `InvaderModel`

*   `SwarmController`

*   `InvaderView`

```python
import pygame, os, sys
from pygame.locals import *
from bullet import *
```

需要引用 PyGame 库来进行图像处理。外星人群也会使用子弹，因此我们还需要导入`bullet.py`文件。我们的`InvaderModel`包含的代码很少；它主要只是用于向`AlienView`描述外星人的数据。

每种类型的外星人都有两帧动画，并且有两种外星人类型。

```
class InvaderModel(object):
    def __init__(self, x, y, alientype):
        self.x = x
        self.y = y
        self.alientype = alientype
        self.animframe = 0
```

构造函数接受三个参数，不包括 `self`。前两个是外星人的起始坐标，最后一个是外星人类型。有两种外星人类型：一种红色，一种绿色。它们被击中时得分不同，这就是为什么我们需要存储该模型代表的外星人类型。

```
def flipframe(self):
    if self.animframe == 0:
        self.animframe = 1
    else:
        self.animframe = 0
```

`flipframe()` 方法将当前动画帧从 0 切换到 1，再切换回 0。外星人只有两帧动画。

```
def hit(self, x, y, width, height):
    return (x >= self.x and y >= self.y and x + width <= self.x + 32 and y + height <= self.y + 32)
```

`hit()` 方法中的最后一行全部在一行内。`hit()` 方法由碰撞检测类使用，用于判断是否发生了碰撞。

`SwarmController` 类实际上是多个外星人的控制器。它使用了组合模式，因为每个单独的外星人都是由 `Swarm` 类创建和销毁的。

```
class SwarmController(object):
    def __init__(self, scrwidth, offsety, initialframeticks):
        self.currentframecount = initialframeticks
        self.framecount = initialframeticks
```

当前动画帧由此处控制。这确保了每个外星人都能与其他外星人同步“行进”。

```
self.invaders = []
self.sx = -8
self.movedown = False
self.alienslanded = False
```

当前外星人方向设置为负方向（向左）。当外星人碰到屏幕边缘需要向下移动时，`movedown` 标志会被设置。最后一个标志 `alienslanded` 表示当它为 `True` 时，玩家游戏结束。

```
self.bullets = BulletController(200) # 像素/秒
```

`BulletController` 类也是 `SwarmController` 的一部分。子弹速度的像素每秒值为正数，因为我们是向下移动屏幕。请记住，对于玩家来说，该值是负数，因为玩家的子弹是向上移动的。

```
self.alienShooter = 3 # 每第 3 个外星人（开始时）开火
self.bulletDropTime = 2500
self.shootTimer = self.bulletDropTime # 每颗子弹以此毫秒间隔发射
self.currentShooter = 0 # 当前射击的外星人
for y in range(7):
    for x in range(10):
        invader = InvaderModel(160 + (x * 48) + 8, (y * 32) + offsety, y % 2)
        self.invaders.append(invader)
```

嵌套的 `for` 循环用于生成外星人群。每个群体成员都是 `InvaderModel` 类的一个实例。

```
def reset(self, offsety, ticks):
    self.currentframecount = ticks
    self.framecount = ticks
    for y in range(7):
        for x in range(10):
            invader = InvaderModel(160 + (x * 48) + 8, (y * 32) + offsety, y % 2)
            self.invaders.append(invader)
```

`reset` 方法用于重置外星人群以进行下一次攻击，并加快其下降速度。

```
def update(self, gameTime):
    self.bullets.update(gameTime)
    self.framecount -= gameTime
    movesideways = True
```

`framecount` 成员字段用作计时器。从 `framecount` 的当前时间中减去 `gameTime`，当它减到零时，我们就会“滴答”一下外星人群。这就是我们控制对象更新速度的方式。我们可以指定不同的“滴答”时间。`framecount` 越小，更新发生得越快，因为我们需要减去的时间更少。

```
if self.framecount < 0:
    if self.movedown:
        self.movedown = False
        movesideways = False
        self.sx *= -1
        self.bulletDropTime -= 250
        if ( self.bulletDropTime < 1000 ):
            self.bulletDropTime = 1000
        self.currentframecount -= 100
        if self.currentframecount < 200: #clamp the speed of the aliens to 200ms
            self.currentframecount = 200
        for i in self.invaders:
            i.y += 32
```

如果需要向下移动，`if self.movedown` 下的代码段提供了将外星人群向下移动屏幕所需的步骤。当外星人群向下移动屏幕时，`currentframecount` 会被更新。这是因为每次外星人向玩家方向下降时，它们的速度都会加快。

```
self.framecount = self.currentframecount + self.framecount
for i in self.invaders:
    i.flipframe()
if movesideways:
    for i in self.invaders:
        i.x += self.sx
    x, y, width, height = self.getarea()
    if ( x = 800 and self.sx > 0 ):
        self.movedown = True
```

`getarea()` 方法用于确定所有剩余外星人在游戏区域中所占的范围。然后我们利用这些信息来判断该范围是否“碰到”了屏幕两侧。如果碰到了两侧，我们就标记外星人群在下一个时钟周期向下移动。

```
self.shootTimer -= gameTime
if ( self.shootTimer <= 0):
    self.shootTimer += self.bulletDropTime # 重置计时器
    self.currentShooter += self.alienShooter
    self.currentShooter = self.currentShooter % len(self.invaders)
    shooter = self.invaders[self.currentShooter]
    x = shooter.x + 9 # 子弹宽度为 8 像素
    y = shooter.y + 16
    self.bullets.addBullet(x, y)
```

射击计时器的工作时钟周期与帧更新不同。当计时器归零时，当前射击者会按 `alienShooter` 的值递增；因此它不属于主外星人群的时钟周期。

`currentShooter` 字段会被限制在剩余外星人的数量范围内。这确保了我们不会尝试访问列表之外的外星人。然后引用当前射击者，并在其位置添加一颗子弹。我选择 3（三）作为增量值，因为它能给射击带来一种伪随机的感觉。

```
def getarea(self):
    leftmost = 2000
    rightmost = -2000
    topmost = -2000
    bottommost = 2000
```

设置最大和最小边界。

```
for i in self.invaders:
    if i.x  rightmost:
        rightmost = i.x
    if i.y  topmost:
        topmost = i.y
```

通过一些简单的范围检查，我们计算出所有外星人中的最左、最右、最上和最下点。

```
width = ( rightmost - leftmost ) + 32
height = ( topmost - bottommost ) + 32
return (leftmost, bottommost, width, height)
```

我们最后的 `Invader` 类是视图类。它使用了聚合，因为它引用了 `SwarmController` 类。

```
class InvaderView:
    def __init__(self, swarm, imgpath):
        self.image = pygame.image.load(imgpath)
        self.swarm = swarm
```

构造函数接受两个参数。第一个是`SwarmController`实例，第二个是代表我们外星人精灵的图像文件路径。

```
def render(self, surface):
    for i in self.swarm.invaders:
        surface.blit(self.image, (i.x, i.y, 32, 32), (i.animframe * 32, 32 * i.alientype, 32, 32))
```

`render`方法遍历`SwarmController`的`swarm`字段中的所有入侵者，并将其显示在屏幕上。`Invader`模型的`animframe`字段用于控制从精灵表中向左裁剪多少。`alientype`字段则控制向上裁剪多少。

保存文件。我们将在碰撞检测中用到这个文件和其他文件。

## 碰撞检测

我们的碰撞检测类存储在`collision.py`文件中。创建一个新的空白文件，并将其命名为`collision.py`。该文件将包含以下类：

*   `ExplosionModel`

*   `ExplosionModelList`

*   `ExplosionView`

*   `ExplosionController`

*   `CollisionController`

我们将按照它们在文件中出现的顺序逐一检查每个类。

### 爆炸效果

动作游戏需要响亮的噪音和爆炸效果。我们的游戏也不例外！四个爆炸类——`ExplosionModel`、`ExplosionModelList`、`ExplosionView`和`ExplosionController`——被`CollisionController`用来创建和更新游戏中发生的各种爆炸。每个爆炸都使用一个由一系列动画帧组成的精灵表绘制在屏幕上。

我们的文件以一系列熟悉的导入语句开始：

```
import pygame, os, sys
from pygame.locals import *
from player import *
from bullet import *
from swarm import *
from interstitial import *
```

我们需要来自`player`、`bullet`、`swarm`和`interstitial`的自定义类。

```
class ExplosionModel(object):
    def __init__(self, x, y, maxFrames, speed, nextState = None):
        self.x = x
        self.y = y
        self.maxFrames = maxFrames
        self.speed = speed
        self.initialSpeed = speed
        self.frame = 0
        self.nextState = nextState
```

`ExplosionModel`类不包含任何方法，这与我们所有其他模型类似。它只包含描述爆炸的字段：位置、帧数、更新速度、当前帧和下一个状态。

```
class ExplosionModelList(object):
    def __init__(self, game):
        self.explosions = []
        self.game = game
    def add(self, explosion, nextState = None):
        x, y, frames, speed = explosion
        exp = ExplosionModel(x, y, frames, speed, nextState)
        self.explosions.append(exp)
    def cleanUp(self):
        killList = []
        for e in self.explosions:
            if ( e.frame == e.maxFrames ):
                killList.append(e)
        nextState = None
        for e in killList:
            if (nextState == None and e.nextState != None):
                nextState = e.nextState
            self.explosions.remove(e)
        if (nextState != None):
            self.game.changeState(nextState)
```

`cleanUp()`方法需要稍作解释。通过这种机制，我们可以在爆炸中编码将游戏切换到另一个状态的能力。例如，当玩家死亡且没有剩余生命时，我们可以将游戏状态更改为“游戏结束”。

```
class ExplosionView(object):
    def __init__(self, explosions, explosionImg, width, height):
        self.image = pygame.image.load(explosionImg)
        self.image.set_colorkey((255, 0, 255))
        self.explosions = explosions
        self.width = width
        self.height = height
    def render(self, surface):
        for e in self.explosions:
            surface.blit(self.image, ( e.x, e.y, self.width, self.height ), (e.frame * self.width, 0, self.width, self.height) )
```

`ExplosionView`遍历所有爆炸，并依次显示每一个。

```
class ExplosionController(object):
    def __init__(self, game):
        self.list = ExplosionModelList(game)
    def update(self, gameTime):
        for e in self.list.explosions:
            e.speed -= gameTime
            if ( e.speed < 0 ):
                e.speed += e.initialSpeed
                e.frame += 1
        self.list.cleanUp()
```

`ExplosionController`是我们遇到的最简单的控制器。它有一个初始化方法，用于创建一个`ExplosionModelList`（组合的一个示例）和一个`update()`方法。`update()`方法只需要增加帧计数。当计数达到最大帧数时，它会在`ExplosionModelList`类的`cleanUp()`方法中被自动移除。

### 碰撞控制器

`CollisionController`类不需要对应的模型或视图，因为它两者都不需要。它确实会使用其他控制器和模型来判断是否发生了碰撞。如果某个物体被击中，就会播放合适的音效，并执行一个动作。

```
class CollisionController(object):
    def __init__(self, game, swarm, player, explosionController, playState):
        self.swarm = swarm
        self.player = player
        self.game = game
        self.BulletController = player.bullets
        self.EnemyBullets = swarm.bullets
        self.expCtrl = explosionController
        self.playGameState = playState
        self.alienDeadSound = pygame.mixer.Sound('aliendie.wav')
        self.playerDie = pygame.mixer.Sound('playerdie.wav')
```

`CollisionController`的构造函数接收游戏实例、蜂群控制器、玩家控制器、爆炸控制器实例以及游戏进行状态。我们还加载了两个音效，分别用于玩家击中外星人（`aliendie.wav`）和外星人不幸击中玩家（`playerdie.wav`）的情况。

```
def update(self, gameTime):
    aliens = []
    bullets = []
    for b in self.BulletController.bullets:
        if (bullets.count(b)>0):
            continue
        for inv in self.swarm.invaders:
            if (inv.hit(b.x+3, b.y+3, 8, 12)):
                aliens.append(inv)
                bullets.append(b)
                break
```

收集所有玩家的子弹以及被击中的外星人。

```
for b in bullets:
    self.BulletController.removeBullet(b)
```

移除所有被检测到击中外星人的子弹。

```
for inv in aliens:
    self.swarm.invaders.remove(inv)
    self.player.model.score += (10 * (inv.alientype + 1))
    self.expCtrl.list.add((inv.x, inv.y, 6, 50))
    self.alienDeadSound.play()
```

移除所有被玩家子弹击中的外星人。这部分还会增加玩家的分数，并播放外星人死亡音效。

```
playerHit = False
for b in self.EnemyBullets.bullets:
    if ( self.player.hit (b.x+3, b.y+3, 8, 12 ) ):
        self.player.model.lives -= 1
        playerHit = True
        break
```

现在检查敌人的子弹。如果其中任何一颗击中了玩家，我们将 `playerHit` 标志设为 `True` 并跳出 `for` 循环。如果已经击中了玩家，就无需继续搜索剩余子弹。

```
if ( playerHit ):
    self.EnemyBullets.clear()
    self.player.bullets.clear()
    if ( self.player.model.lives > 0 ):
        self.player.pause(True)
        getReadyState = InterstitialState( self.game, 'Get Ready!', 2000, self.playGameState )
        self.expCtrl.list.add((self.player.model.x, self.player.model.y, 6, 50), getReadyState)
        self.playerDie.play()
```

如果玩家被击中，我们清除游戏中所有的子弹。如果玩家还有剩余生命，我们暂停玩家，将游戏状态切换到“准备”画面，并添加一个爆炸效果来显示玩家的坦克被摧毁。请记住：我们可以在爆炸后改变状态（参见 `ExplosionController` 类），而这里正是在进行相关设置。

我们快完成了！还剩两个文件。它们是主程序和主游戏状态。

## 主程序

主程序是一个名为 `invaders.py` 的单一文件。创建一个名为 `invaders.py` 的新文件，并输入以下代码。我们之前创建的 `RaspberryPiGame` 类期望接收一个初始状态。我们主程序的功能就是创建有限状态机（FSM）所使用的状态，并设置初始状态。

```
import pygame, os, sys
from pygame.locals import *
# 我们的导入
from raspigame import *
from interstitial import *
from menu import MainMenuState
from invadersgame import PlayGameState
```

我们通常导入操作系统和 PyGame 模块，以及我们自己的本地模块。我们从 `raspigame.py` 和 `interstitial.py` 中导入所有内容，但从 `menu.py` 中只导入 `MainMenuState`，从 `invadersgame.py` 中只导入 `PlayGameState`。

```
invadersGame = RaspberryPiGame("Invaders", 800, 600)
mainMenuState = MainMenuState( invadersGame )
gameOverState = InterstitialState( invadersGame, 'G A M E  O V E R !', 5000, mainMenuState )
playGameState = PlayGameState( invadersGame, gameOverState )
getReadyState = InterstitialState( invadersGame, 'Get Ready!', 2000, playGameState )
mainMenuState.setPlayState( getReadyState )
```

创建游戏中使用的状态实例：主菜单、游戏结束、游戏进行以及准备状态。

```
invadersGame.run( mainMenuState )
```

将游戏的初始状态设置为主菜单。就这样——这就是主程序。它的唯一目的是创建游戏状态之间的链接并设置初始状态，而这一切仅用六行代码就完成了。

保存这个文件。剩下的最后一个类是主游戏状态。

## 主游戏状态

创建一个名为 `invadersgame.py` 的新文件。输入以下代码：

```
import pygame, os, sys
from pygame.locals import *
from raspigame import *
from swarm import *
from player import *
from collision import *
```

模块导入。

```
class PlayGameState(GameState):
    def __init__(self, game, gameOverState):
        super(PlayGameState, self).__init__(game)
        self.controllers = None
        self.renderers = None
        self.player_controller = None
        self.swarm_controller = None
        self.swarmSpeed = 500
        self.gameOverState = gameOverState
        self.initialise()
```

我们的 `PlayGameState` 类继承自 `GameState`，因此构造函数必须调用基类的构造函数。控制器和“游戏结束”状态的字段被初始化。为了保持此方法尽可能简洁，调用了 `initialise()` 方法。

```
def onEnter(self, previousState):
    self.player_controller.pause(False)
```

`onEnter()` 方法是 `GameState` 类的一部分。我们唯一需要做的就是告诉玩家控制器它已取消暂停。

```
def initialise(self):
    self.swarm_controller = SwarmController(800, 48, self.swarmSpeed)
    swarm_renderer = InvaderView(self.swarm_controller, 'invaders.png')
    self.player_controller = PlayerController(0, 540)
    player_renderer = PlayerView(self.player_controller, 'ship.png')
    lives_renderer = PlayerLivesView(self.player_controller, 'ship.png')
    bullet_renderer = BulletView(self.player_controller.bullets, 'bullet.png')
    alienbullet_renderer = BulletView(self.swarm_controller.bullets, 'alienbullet.png')
    explosion_controller = ExplosionController(self.game)
    collision_controller = CollisionController(self.game, self.swarm_controller, self.player_controller, explosion_controller, self)
    explosion_view = ExplosionView(explosion_controller.list.explosions, 'explosion.png', 32, 32)
    self.renderers = [ alienbullet_renderer, swarm_renderer, bullet_renderer, player_renderer, lives_renderer, explosion_view ]
    self.controllers = [ self.swarm_controller, self.player_controller, collision_controller, explosion_controller ]
```

`initialise()` 方法包含创建每个控制器和渲染器实例的代码。然后将它们添加到 `renderers` 和 `controllers` 字段中。每个字段都是一个列表，我们可以在 `update()` 和 `draw()` 方法中对其进行迭代。

```
def update(self, gameTime):
    for ctrl in self.controllers:
        ctrl.update(gameTime)
```

遍历所有控制器，并对每个控制器调用`update()`方法。由于我们将控制器存储在列表中，更新每个控制器是一段相当简单的代码。

```
if ( self.player_controller.model.lives == 0 ):
    self.game.changeState( self.gameOverState )
```

如果玩家没有剩余生命，我们将游戏状态更改为“游戏结束”状态。就目前而言，后续是什么代码行并不重要，但你可能希望在此处添加一个`return`以退出该方法。

```
if ( len(self.swarm_controller.invaders) == 0 ):
    self.swarmSpeed -= 50
    if ( self.swarmSpeed < 100 ):
        self.swarmSpeed = 100
```

如果屏幕上没有更多外星人，则开始新关卡。外星人的速度会降低；这意味着更新之间的时间差会减少。这也意味着我们会得到速度更快的外星人。

```
self.swarm_controller.reset(48, self.swarmSpeed)
levelUpMessage = InterstitialState( invadersGame, 'Congratulations! Level Up!', 2000, self )
self.game.changeState ( levelUpMessage )
```

现在，我们开始一个新的面板（外星人群），告诉群控制器重置为新速度，并将游戏状态更改为显示“升级”消息。

```
def draw(self, surface):
    for view in self.renderers:
        view.render(surface)
```

最后一个方法绘制屏幕上的所有对象。

保存文件。我们完成了！你现在拥有一个完全可运行的“太空入侵者”游戏。

## 运行游戏

要运行游戏，请在`invaders.py`的代码编辑器中按 F5，或在`pygamebook/projects/invaders`文件夹内的命令提示符下输入以下内容：

```
$ python ./invaders.py
```

使用方向键选择菜单选项，然后按空格键进行选择，如图 20-5 所示。玩得开心，这是你应得的！

![../images/435550_2_En_20_Chapter/435550_2_En_20_Fig5_HTML.jpg](img/435550_2_En_20_Fig5_HTML.jpg)

图 20-5.

太空入侵者主菜单

## 结论

我们已经使用树莓派、Python 和 PyGame 构建了复杂的街机风格游戏。通过使用像 MVC（模型-视图-控制器）这样的模式，我们的程序类可以保持相对简短，并专注于做一件事，无论是渲染精灵、控制角色还是作为数据模型。

在本书的最后几章中，我们将结合所学到的 Python 和 PyGame 知识，利用树莓派的通用输入/输出（GPIO）引脚创建与环境的其他交互，以控制 LED 并接收来自按钮的输入。