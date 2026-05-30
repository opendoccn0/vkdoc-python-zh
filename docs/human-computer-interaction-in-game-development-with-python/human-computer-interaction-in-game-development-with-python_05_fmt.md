# 5. 使用 Python 开发游戏

本章涉及一个真实视频游戏的开发。由于游戏引擎主题过于高级，因此不会使用，但会使用并解释 Python 语言，特别是其名为 Pygame 的模块。

为了说明前几章阐述的概念，本视频游戏将使用 Python 编程语言，特别是 Pygame 模块，在可视化的集成开发环境中进行开发。

你可以通过以下链接访问游戏代码：

[`https://github.com/JosephThachilGeorge/TopScan-master`](https://github.com/JosephThachilGeorge/TopScan-master)

## Python 与 Pygame

Python 是一种动态的、面向对象的编程语言。动态语言允许你在运行时执行许多通常在编译期间进行的操作，例如类型检查。

Python 由吉多·范罗苏姆于 90 年代初创建，是一种多范式语言。它支持面向对象编程，并具有函数式编程的许多特性。它基于三个原则：动态性、简单性和灵活性。除了 Python 与伪代码的相似性之外，这些原则使其成为那些想要开始编程的人首先学习的语言之一。

Python 有一个*标准库*，这是一组随其安装的附加模块，用于执行特定任务。这些模块不会立即激活，而是通过指定的语法加载，在项目中用于加载 `random`、`math` 和 `pygame` 模块。它们包含了模拟随机性、数学函数以及与视频游戏开发相关的函数的方法。

```python
import random
import pygame
import math
from pygame.locals import *
```

`pygame` 模块本身由非常专业的子模块组成，可以通过以下语法访问：

```
pygame.sub-module.
```

其中包括用于绘制形状、加载和渲染字体（`font`）、与键盘交互（`key`）、加载声音（`mixer`）以及处理时间的函数。

## 设计视频游戏

你首先必须收集想法并开发一个*概念*，以定义视频游戏的主题和类型。本章中的视频游戏受到了另一款著名游戏 *Space Invaders* 玩法的启发，这是一款垂直卷轴射击游戏，其中一艘宇宙飞船位于屏幕底部。它必须通过消灭天空中缓慢逼近的数十个敌人来拯救地球。

![](img/523918_1_En_5_Fig1_HTML.jpg)

图 5-1

游戏设计概览

这款名为 *TopScan* 的视频游戏采用了相同的焦点和类型，但增加了 *Aces of Luftwaffe* 中的机制，例如敌人的顺序出现以及关卡末尾的巨大 Boss。至于场景设置，各个关卡将让玩家飞越森林、沙漠，最后是海洋。

## 开发团队

下一步是确定 *TopScan* 开发所需的角色。作为一个纯粹出于演示目的而设计的 2D 视频游戏，第 3 章中介绍的许多重要角色，如项目经理、3D 建模师和动画师，都不是必需的。该游戏也是由一位开发者设计的，这意味着游戏编程中涉及的不同角色，包括概念艺术家和关卡设计师的角色，都由一位开发者承担。

## 游戏设计文档与制作

GDD 是一份文档，如第 4 章所述，必须在开始制作阶段之前起草，并且必须特别包含对游戏玩法的分析、游戏的主要元素以及一些草图。首席设计师和/或关卡设计师专注于游戏玩法的开发，但如前所述，TopScan 融合了 *Space Invaders* 和 *Aces of Luftwaffe* 的机制。现在有必要编写攻略，这是一份关于如何完成游戏的简单指南。为 *TopScan* 编写的攻略如下：

*   “玩家发现自己身处一艘宇宙飞船中，目标是消灭三个强大的 Boss 并拯救地球。玩家可以通过按“d”和“a”键左右移动飞船，而按“空格键”则发射子弹。敌人出现在屏幕顶部，并沿着特定路径向下移动，到达玩家所在位置。玩家有两种生存方式——他们可以躲避各种敌人，或者用子弹击中他们。每消灭一个敌人都会获得分数，该分数会在关卡结束时保存。当玩家击败成群的敌人后，会出现一个 Boss，它是一个更具攻击性且更难杀死的对手。”

最后，在以下段落中，确定了主要元素，并用实现代码（如果存在）和图形来支持它们。

## 游戏菜单

在 *TopScan* 中有三个菜单。有一个初始菜单，玩家可以在其中选择开始新游戏或继续之前保存的游戏（见图 5-2）。在击败 Boss 后会出现一个菜单，玩家可以在其中保存进度。还有一个菜单会在玩家被击败时弹出，告知他们游戏结束并显示最终得分（见图 5-3）。在最后一种情况下，游戏会保持等待状态，直到玩家按下某个键，然后他们将返回到初始菜单。

![](img/523918_1_En_5_Fig2_HTML.jpg)

图 5-2

TopScan 主菜单

前两个屏幕特别使用了 `drawTextLikeSprite()` 函数，该函数将文本生成为精灵，并利用了 `Rect` 对象的一种特定方法，该方法用于确定坐标是否在对象内部。

![](img/523918_1_En_5_Fig3_HTML.jpg)

图 5-3

TopScan 中的游戏结束画面

## Pygame 简介

Pete Shinners 创建了 Pygame，这是一个用于 SDL 的 Python 封装库。这意味着你可以使用 Pygame 来开发 Python 游戏或其他多媒体应用，这些应用可以在 SDL 支持的任何平台上无需修改地运行。

Pygame 可能易于掌握，但图形编程的世界对于新手来说可能会令人困惑。我撰写本文是为了浓缩我在过去一年左右使用 Pygame 及其前身 PySDL 时积累的实用知识。我尝试按优先级顺序排列这些建议，但任何一条建议的相关性都取决于你的背景和你工作的具体细节。

要使用 Pygame 库的方法，你必须首先导入该模块：

```python
import pygame
```

这些菜单是通过以下函数实现的：

```python
def showGOScreen (score, group, player, background):
    updateGameScreen (background)
    restart (group, player, False)
    drawText (window, "GAME OVER", 64, 660, 300, WHITE, False)
    drawText (window, "Press key back to start menu", 18, 670, 500, False)
    drawText (window, "Score: {}". format (score), 48, 735, 400, WHITE, False)
    waiting = True
    while waiting:
        updateScreen ()
        for ev in pygame.event.get ():
            if ev.type == pygame.QUIT or ev.type == KEYDOWN and ev.key == K_ESCAPE:
                pygame.quit ()
            if ev.type == pygame.KEYDOWN:
                waiting = False

def mainMenu ():
    global level, score
    game = True
    while game:
        for ev in pygame.event.get ():
            if ev.type == pygame.QUIT or ev.type == KEYDOWN
            and ev.key == K_ESCAPE:
                pygame.quit ()
            elif ev.type == MOUSEBUTTONDOWN and ev.button == 1:
                click = if necessary
                if newGame.rect.collidepoint (click):
                    score = 0
                    level = 1
                    levels (level)
                elif toContinue.rect.collidepoint (click):
                    str = ""
                    savedata = open ("savedata.txt", "r")
                    capture = savedata.readline ()
                    for char in range (len (capture)):
                        if capture [char] .isdecimal () == True:
                            str = str + capture [char]
                    level = int (str)
                    str = ""
                    capture = savedata.readline ()
                    for char in range (len (capture)):
                        if capture [char] .isdecimal () == True:
                            str = str + capture [char]
                    score = int (str)
                    savedata.close ()
                    levels (level)
        newGame = drawTextLkSprite (screen, text, "New Game", 32, 1000, 570)
        toContinue = drawTextLkSprite (screen, text, "Cont", 32, 1000, 620)
        text.draw (window)
```

## 游戏界面

作为一名 UI 程序员，有必要为 `TopScan` 的用户界面定义一个规范，即一个允许玩家与游戏之间进行通信的系统。因此，决定创建一个非叙事性的、独立于游戏世界之外的界面，并将数据叠加在屏幕上。

*   `drawShield()` 函数用于显示玩家的护盾和 Boss 的生命值。它最初绘制在一个外部矩形中，然后根据当前生命值或护盾的百分比，用内部矩形填充。`flag` 用于选择是显示 Boss 的名称还是护盾符号。

*   分数根据每个被击败敌人的特定属性值增加，其纯粹目的是在不同玩家之间创造健康的竞争。`drawText()` 函数利用 `font` 模块在屏幕上绘制分数。

```
def drawShield (surface, x, y, percentage, image, flag, maxLife):
if flag:
drawText (surface, name, 36, x - 20, y - 12, WHITE, True)
else:
image = pygame.transform.scale (image, (20, 20))
surface.blit (image, (x - 30, y))
if percentage <0:
percentage = 0
length = 200
height = 20
fill = (percentage / maxLife) * length
outlineRect = pygame.Rect (x, y, length, height)
fillRect = pygame.Rect (x, y, fill, height)
pygame.draw.rect (surface, RED, fillRect)
pygame.draw.rect (surface, WHITE, outlineRect, 4)
```

```
def drawText (surface, text, size, x, y, color, flag):
font = pygame.font.SysFont ("Arial", size, bold = True)
textSurface = font.render (text, True, color)
textRect = textSurface.get_rect ()
surface.blit (textSurface, textRect)
```

玩家的生命值与其一个属性密切相关，由位于游戏右侧的缩略图表示。`drawLives()` 函数生成一个带有选定图像的表面，并使用 `blit()` 方法将其与一个 `rect`（一个与表面尺寸相同的抽象区域，用于放置对象）关联起来。

```
def drawLives (surface, x, y, lives, image):
for i in range (lives):
image = pygame.transform.smoothscale (image, (30, 30))
imageRect = image.get_rect ()
imageRect.right = x
imageRect.bottom = y - 50 * i
surface.blit (image, imageRect)
```

## 玩家

如前所述，`TopScan` 中的玩家控制一艘由 `Player` 类实现的宇宙飞船，该类是 `pygame.sprite.Sprite` 的子类。飞船的速度是通过改变每个屏幕在 x 轴上的位置来实现的。除了速度之外，还定义了其他参数，例如护盾值、生命数、发射的子弹数量（`numBull`）以及屏幕上同时存在的最大子弹数量（`maxNumBull`）。

`update()` 方法使用 `faster`、`speedTimer`、`numTwoShot` 和 `numThreeShot` 变量来更新玩家的位置以及加速道具和新武器的持续时间。最后，`hidden` 和 `hideTimer` 变量管理当玩家护盾降至 `0` 并因此失去一条生命时出现的消失/出现效果。

```
class Player (pygame.sprite.Sprite):
def __init __ (self, image):
pygame.sprite.Sprite .__ init __ (self)
self.image = image
self.rect = image.get_rect ()
self.velx = 5
self.shield = 100
self.lives = 3
self.maxLife = 100
self.numBull = 1
self.maxNumBull = 5
self.numTwoShot = 0
self.numThreeShot = 0
self.shootDelay = 400
self.lastShot = pygame.time.get_ticks ()
self.hidden = False
self.hideTimer = pygame.time.get_ticks ()
self.faster = False
self.speedTimer = pygame.time.get_ticks ()
def update (self):
if self.numBull == 3 and self.numThreeShot> 5:
self.numBull = 1
self.numThreeShot = 0
elif self.numBull == 2 and self.numTwoShot> 5:
self.numBull = 1
self.numTwoShot = 0
if self.hidden and pygame.time.get_ticks () - self.hide Timer> 500: self.hidden = False self.rect.topleft = (320, 500) self.shield = 100
if self.faster and pygame.time.set_ticks () - self.speedTimer> POWUP: self.faster =
False self.velx = 5
keystate = pygame.key.get_pressed ()
if keystate [pygame.K_a] or keystate [pygame.K_LEFT]:
if self.velx> 0:
self.velx * = -1
self.rect.x + = self.velx
elif keystate [pygame.K_d] or keystate [pygame.K_RIGHT]:
if self.velx  screen.get_width ():
self.rect.right = screen.get_width ()
elif self.rect.left  self.shootDelay:
self.lastShot = now
if self.numBull == 1:
self.shootDelay = 400
bullet = Bullet (self.rect.centerx, self.rect.top, image)
allSprites.add (bullet)
bullets.add (bullet)
if self.numBull == 2:
self.shootDelay = 200
bullet1 = Bullet (self.rect.left, self.rect.centery, image)
bullet2 = Bullet (self.rect.right, self.rect.centery, image)
allSprites.add (bullet1)
allSprites.add (bullet2)
bullets.add (bullet1)
bullets.add (bullet2)
self.numTwoShot + = 1
```

## 能量增强

游戏中与能量增强道具对应的图像被加载并插入到 `poweImage` 列表中。

```
poweImage = {}
poweImage ["speed"] = pygame.image.load ("Image / Player / speed.png")
poweImage ["shield"] = pygame.image.load ("Image / Player / shield.png")
poweImage ["extra"] = pygame.image.load ("Image / Player / extraLife.png")
poweImage ["toxic"] = pygame.image.load ("Image / Player / toxic.png")
poweImage ["newGun"] = pygame.image.load ("Image / Player / newGun.png")
```

`power` 类是 `pygame.sprite.Sprite` 的子类，它在创建时通过随机方法 `choice()` 随机选择类型来生成能量增强道具实例。`update()` 方法则负责更新能量增强道具在 y 轴上的移动。

```
class Power(pygame.sprite.Sprite):
    def __init__(self, center):
        pygame.sprite.Sprite.__init__(self)
        self.type = random.choice(["shield", "speed", "extra", "toxic", "newGun"])
        self.image = pygame.transform.smoothscale(poweImage[self.type], (40, 40))
        self.rect = self.image.get_rect()
        self.rect.center = center
        self.vely = 5

    def update(self):
        self.rect.y += self.vely
        if self.rect.top > screen.get_height():
            self.kill()
```

`usePowerUp()` 函数实现了某些增强效果在游戏中的作用。`shield` 提供 20 点额外的护盾值，`speed` 在短时间内提升玩家速度，`extra` 和 `toxic` 分别增加和减少玩家一条生命，`newGun` 则增加同时发射的子弹数量。

```
def usePowerUp(power, player):
    if power.type == "shield":
        if player.shield < 100:
            player.shield = 100
    elif power.type == "speed":
        player.velx = 10
        player.faster = True
        player.speedTimer = pygame.time.get_ticks()
    elif power.type == "extra":
        if player.lives > 1:
            player.lives -= 1
    elif power.type == "newGun":
        player.numBer += 1
```

最后，当敌人被消灭时，能量增强道具会被绘制到屏幕上。然而，为了模拟行动的随机性，只有当 `random.random()` 方法返回的数字大于 `0.7` 时，才会创建它们。

```
if random.random() > 0.7:
    power = Power(hit.rect.center)
    allSprites.add(power)
    power.add(power)
```

## 敌人

`Enemy` 类代表了 *TopScan* 中敌人的原型。它由多个子类扩展，包括 `Invaders`、`Rollers` 和 `Rare`。它们的属性包括生命值、造成的伤害以及玩家消灭敌人后获得的分数（`score`）。`update()` 方法更新敌人在屏幕上的位置。该方法通常在子类中被重写，以允许不同的敌人遵循不同的移动轨迹。

```
class Enemy(pygame.sprite.Sprite):
    def __init__(self, image, position, name, lives, damage, score):
        pygame.sprite.Sprite.__init__(self)
        self.image = image
        self.rect = image.get_rect()
        self.rect.bottomleft = position
        self.name = "none"
        self.velx = 0
        self.vely = 0
        self.lives = lives
        self.damage = damage
        self.score = score

    def update(self):
        self.rect.x += self.velx
        self.rect.y += self.vely
        if self.rect.top > screen.get_height():
            self.kill()
```

作为此类子类的一个例子，我们来分析 `Rollers`。这个类从 `Enemy` 类继承了生命值、伤害和分数等属性。然而，它也重写了 `update()` 方法，通过这样做，使得这些对象能够遵循锯齿形轨迹。这种轨迹是通过同时更新敌人在 x 轴和 y 轴上的位置，并使用一个名为 `offset` 的新变量来控制其反弹点来实现的。

```
class Rollers(Enemy):
    def __init__(self, image, position, vel, lives, damage, score, offset):
        super().__init__(image, position, name, lives, damage, score)
        self.velx = vel[0]
        self.vely = vel[1]
        self.name = "Roller"
        self.offset = offset

    def update(self):
        if self.velx > 0:
            self.rect.x += self.velx
            self.rect.y = self.rect.x / 4 + self.offset
            if self.rect.right > screen.get_width():
                self.velx *= -1
                self.offset += 355
        elif self.velx < 0:
            self.rect.x += self.velx
            self.rect.y = self.rect.x / 4 + self.offset
            if self.rect.left < 0:
                self.velx *= -1
                self.offset -= 355
        if self.rect.top > screen.get_height():
            self.kill()
```

## Boss

与敌人一样，*TopScan* 中的 Boss 由 `Boss` 类的子类生成。`Boss` 类定义了它们的生命值（`lives`）、对玩家造成的伤害（`damage`）、消灭 Boss 获得的分数（`score`），以及用于 `shoot()` 和 `obstaclesAtk()` 方法的另外四个属性：`lastShot`、`lastObstacles`、`existsObstacles` 和 `obstaclesDelay`。

```
class Boss(pygame.sprite.Sprite):
    def __init__(self, image, position, lives, maxLife, damage, score, vel):
        pygame.sprite.Sprite.__init__(self)
        self.image = image
        self.rect = image.get_rect()
        self.rect.midleft = position
        self.lives = lives
        self.maxLife = maxLife
        self.damage = damage
        self.score = score
        self.velx = vel[0]
        self.vely = vel[1]
        self.split = False
        self.lastShot = pygame.time.get_ticks()
        self.lastObstacles = pygame.time.get_ticks()
        self.existsObstacles = False
        self.obstaclesDelay = 50000

    def update(self):
        self.rect.x += self.velx
        self.rect.y += self.vely

    def hit(self):
        pass

    def shoot(self):
        pass

    def obstaclesAtk(self):
        pass
```

现在有必要分析实现三种 Boss 结局的三个子类。这些类的结构非常相似，但 Boss 拥有独特的特征，例如移动类型和攻击方式。因此，只有方法实现了这些特征。

*移动。* 第一个 Boss，Gorgodusa，使用了 `Enemy` 类中包含的 `movement` 方法，因此它可以从右向左移动，并在接触到屏幕左侧或右侧时改变方向。

相反，*Golem* Boss 沿着锯齿形轨迹移动，由以下代码实现。屏幕被理想地划分为多个区间，这些区间对应于模拟移动所需的不同轨迹。这些区间内的位移存储在 `counter` 中，当达到某个边界时，`counter` 会重置。`fall` 则为对角轨迹的长度提供了一个限制，而 `molt` 用于管理其倾斜度。

```
def update(self):
    if self.rect.left < screen.get_width():
        self.rect.right = screen.get_width()
        self.velx *= -1
        self.right = False
    self.rect.x += self.velx
    self.rect.y = self.set - self.molt * self.counter * self.inversion
    self.counter += self.velx
    if self.rect.y == self.position[1] + self.fall:
        self.set = self.position[1] + self.fall - 1
        if self.right:
            self.inversion = 1
        else:
            self.inversion = -1
        self.counter = 0
```

最后一个 Boss，`Bidramon`，使用了大量类似于 x 的正弦函数的移动，正是通过 `math` 模块的 `sin()` 方法，我们才能模拟它的步调。`position` 则用于存储 Boss 在 y 轴上的位置，即 Boss 接触到屏幕右侧或左侧时的位置。

```
def update(self):
    if self.rect.left < screen.get_width() and self.velx > 0:
        self.rect.right = screen.get_width()
        self.velx *= -1
    self.rect.x += self.velx
    if self.velx > 0:
        self.rect.y = self.position[1] + math.sin(self.rect.x * math.pi * screen.get_width() / 100 / (screen.get_width() - self.image.get_width())) * 50
    elif self.velx < 0:
        self.rect.y = self.position[1] - math.sin(self.rect.x * math.pi * screen.get_width() / 100 / (screen.get_width() - self.image.get_width())) * 50
```

`hit()` 方法根据承受的伤害量定义了不同的 Boss 反应。每个 Boss 都有三到四个阶段：轻微、中等、严重或致命伤害，每个阶段都会修改各种属性，例如耐力、攻击间隔时间、生成的弹射物数量等。当生命值降至临界水平时，三个 Boss 都会发动特殊攻击。`Gorgodusa` 会降低玩家的速度属性，模拟玩家时间变慢的效果。`Golem` 会降低其 `fall` 属性的值，以便向玩家俯冲。最后，`Bidramon` 的生命值降至 200 点时会消失，然后生成两个由 `Bidramon` 类实现的小 Boss，因此它们能够像 `Bidramon` 一样移动和攻击。

```
def hit(self):
    # 轻微伤害
    if self.lives == 310:
        self.shotDelay = 1500
    # 严重伤害
    elif self.lives == 220:
        self.obstaclesAtk()
        self.obstaclesDelay = 4000
    # 致命伤害
    elif self.lives == 100:
        self.shotDelay = 800
        player.velx = 2

def hit(self):
    # 轻微伤害
    if self.lives == 400:
        self.numBull = 12
    # 严重伤害
    elif self.lives == 200:
        self.resistence = 30
        self.obstaclesAtk()
        self.obstaclesDelay = 5000
    # 致命伤害
    elif self.lives == 100:
        self.numBull = random.randrange(10, 16, 2)
        self.fall = 400
        self.molt = 4

def hit(self):
    # 轻微伤害
    if self.lives == 500:
        self.shotDelay = 1400
    # 中等伤害
    elif self.lives == 400:
        self.shotDelay = 1200
    # 严重伤害
    elif self.lives == 300:
        self.obstaclesAtk()
        self.obstaclesDelay = 6000
    # 致命伤害
    elif self.lives == 200:
        self.kill()
        self.split = True
```

`shoot()` 方法简单地定义了 Boss 攻击的主要模式。不同的子弹都由 `EnemyBullet` 类管理，该类决定了子弹的速度和对玩家造成的伤害。`update()` 方法根据方向属性值更新子弹的位置。特别地，`Bidramon` 使用的 `sin` 类型子弹通过随机修改原点轴和波的振幅来移动。

```
class EnemyBullet(pygame.sprite.Sprite):
    def __init__(self, x, y, image, vel, direction, damage):
        pygame.sprite.Sprite.__init__(self)
        self.image = image
        self.rect = image.get_rect()
        self.rect.bottom = y
        self.rect.centerx = x
        self.direction = direction
        self.velx = vel[0]
        self.vely = vel[1]
        self.damage = damage
        self.sinAxis = x
        self.gap = random.randrange(50, 150, 10)

    def update(self):
        if self.direction == "center":
            self.rect.y += self.vely
        elif self.direction == "right":
            self.rect.x += self.velx
            self.rect.y += self.vely
        elif self.direction == "left":
            self.rect.x += self.velx
            self.rect.y += self.vely
        elif self.direction == "sin":
            self.rect.y += self.vely
            self.rect.x = self.sinAxis + math.sin(self.rect.y * math.pi * screen.get_height() / 100 / (screen.get_height() - self.image.get_height())) * self.gap
            if self.rect.x < self.sinAxis - 5:
                self.gap = random.randrange(50, 150, 10)
        if self.rect.bottom < 0:
            self.kill()
```

图 5-6 展示了 `Gorgodusa` 的攻击。

`obstaclesAtk()` 方法与之前的方法类似，定义了一种备用的 Boss 攻击。通过 `Obstacles` 类，它成为了 `pygame.sprite.Sprite` 的一个子类。`owner` 标识了生成该障碍物的 Boss，并代表该障碍物对玩家造成的伤害。`False` 阻止障碍物伤害玩家，而 `damageDelay` 和 `timeToNewDamage` 则防止玩家受到障碍物的持续伤害。

```
class Obstacles(pygame.sprite.Sprite):
    def __init__(self, position, image, vely, damage, damageDelay, owner):
        pygame.sprite.Sprite.__init__(self)
        self.image = image
        self.rect = image.get_rect()
        self.rect.centerx = position[0]
        self.rect.top = position[1]
        self.vely = vely
        self.owner = owner
        self.dangerous = True
        self.damage = damage
        self.damageDelay = damageDelay
        self.timeToNewDamage = pygame.time.get_ticks()
        self.back = False

    def update(self):
        if self.owner == "Gorgodusa":
            if self.rect.y > screen.get_height() + 20:
                self.kill()
            if not self.back:
                self.rect.y -= self.vely
            else:
                self.rect.y += self.vely
        elif self.owner == "Golem" or self.owner == "Bidramon":
            self.rect.y += self.vely
            if self.rect.top > screen.get_height():
                self.kill()

    def hitPlayer(self):
        self.dangerous = False
        now = pygame.time.get_ticks()
        if now - self.timeToNewDamage > self.damageDelay:
            self.dangerous = True
```

## 碰撞管理

作为物理程序员，需要建立构成游戏的各个元素之间的交互。这些代码部分彼此非常相似，都基于将导致碰撞的对象（无论是子弹、敌人还是障碍物）插入到列表中。然后它们执行各种操作，例如伤害玩家、消灭敌人、使子弹消失，或利用列表中元素的属性。特别地，玩家可能因与敌人、敌方子弹或 Boss 生成的障碍物直接接触而受到伤害。敌人和 Boss 在被玩家或子弹击中时会受到伤害，如果生命值降至 0 则会被消灭。

为了检测碰撞，Pygame 内置了诸如 `groupcollide` 和 `spritecollide` 之类的方法。在 PyGame 中，基本的碰撞检测可以通过 Pygame 完成。`Rect` 对象有几种方法用于检测与矩形对象之间的碰撞。

值得注意的是，矩形物体与圆形物体（例如 *Pong* 游戏中的挡板和球）的碰撞，可以粗略地通过两个矩形物体（挡板和球的包围矩形）的碰撞来检测。

子弹在与敌人和其他弹射物接触时会消失，在前一种情况下会造成伤害。障碍物与子弹之间的接触会导致子弹消失。

```python
hits = pygame.sprite.groupcollide(allEnemies, bullets, False, True)
for hit in hits:
    hit.lives -= 1
    if hit.lives <= 0:
        updateDex(enemyDex, hit.name)
        score += hit.score
        hit.kill()

hits = pygame.sprite.spritecollide(player, obstacles, False)
for hit in hits:
    if hit.dangerous:
        hit.hitPlayer()
        player.shield -= hit.damage
        hit.timeToNewDamage = pygame.time.get_ticks()
        if player.shield <= 0:
            player.shield = 0
            player.lives -= 1
            if player.lives == 0:
                done = True
                win = False
                player.hide()

for boss in bosses:
    hits = pygame.sprite.spritecollide(boss, bullets, True)
    for hit in hits:
        boss.lives -= (hit.bulletDamage - boss.resistant)
        boss.hit()
        if boss.lives <= 0:
            score += boss.score
            updateDex(enemyDex, boss.name)
            boss.kill()
            done = True
            win = True
```

## 关卡设计

最后，作为关卡设计师，必须专注于构建游戏关卡。考虑到游戏类型和简洁性，各个关卡通过加载背景图像，并使用 `updateGameScreen()` 函数将其插入包含游戏区域的表面来生成。

```python
def updateGameScreen(background):
    window.blit(title, ((20, 20)))
    window.blit(border, ((window.get_width() - 820) / 1.2,
                         (window.get_height() - 620) / 1.5))
    border.fill(YELLOW)
    border.blit(screen, (10, 10))
    title.blit(titleImg, (0, 0))
    screen.blit(background, (0, 0))
```

下一步是选择不同敌人的生成点和生成时间。分析以下代表第一关的代码，可以看出这是通过使用一个能够分析不同事件的 `for` 循环来实现的。此外，还通过 `pygame` 时间模块设置了五个计时器，每个计时器负责一个自定义事件。

在以下情况中，第一个事件最多生成十个 `invader` 敌人，然后重置第一个计数器和第一个计时器，并激活第二个计时器。该对象生成 `USEREVENT + 2` 事件，负责创建 14 个 `rollers`。通过这种方式，当 `USEREVENT + 4` 出现时，最终生成 Boss。

```
for ev in pygame.event.get():
    if ev.type == USEREVENT + 1:
        if level == 1:
            if numEnemy1 < 10:
                pygame.time.set_timer(USEREVENT + 1, random.randrange(700, 1000))
                invader = Invader(enemy1Img, (random.randrange(0, screen.get_width() - 98 + 1), -1), (0, 4), 1, 10, 10)
                allEnemies.add(invader)
                numEnemy1 += 1
            elif numEnemy1 == 10:
                pygame.time.set_timer(USEREVENT + 1, 0)
                pygame.time.set_timer(USEREVENT + 2, 1500)
                numEnemy1 = 0
    elif ev.type == USEREVENT + 2:
        if level == 1:
            if numEnemy2 < 14:
                pygame.time.set_timer(USEREVENT + 2, random.randrange(2000, 3000))
                rollers1 = Rollers(enemy2Img, (0, -1), (4, 0), 2, 20, 20, 0)
                allEnemies.add(rollers1)
                numEnemy2 += 1
                rollers2 = Rollers(enemy2Img, (screen.get_width() - 98 + 1, -1), (4, 0), 2, 20, 20, -180)
                allEnemies.add(rollers2)
                numEnemy2 += 1
            elif numEnemy2 == 14:
                pygame.time.set_timer(USEREVENT + 2, 0)
                pygame.time.set_timer(USEREVENT + 3, 8000)
                numEnemy2 = 0
    elif ev.type == USEREVENT + 3:
        if level == 1:
            if numEnemy1 < 10:
                pygame.time.set_timer(USEREVENT + 3, random.randrange(900, 1200))
                invader = Invader(enemy1Img, (random.randrange(0, screen.get_width() - 98 + 1), -1), (0, 4), 2, 30, 20)
                allEnemies.add(invader)
                numEnemy1 += 1
            elif numEnemy1 == 10:
                pygame.time.set_timer(USEREVENT + 3, 0)
                pygame.time.set_timer(USEREVENT + 4, 7000)
    elif ev.type == USEREVENT + 4:
        if level == 1:
            if not existsBoss:
                boss = Gorgodusa(bossImg, (400, 75), 400, 400, 30, 150, (5, 0), "Gorgodusa")
                bosses.add(boss)
                existsBoss = True
        elif level == 2:
            if not existsBoss:
                boss = Golem(bossImg2, (400, 75), 500, 500, 30, 250, (3, 0), "Golem")
                bosses.add(boss)
                existsBoss = True
        elif level == 3:
            if not existsBoss:
                boss = Bidramon(bossImg3, (400, 75), 600, 600, 30, 400, (5, 0), "Bidramon")
                bosses.add(boss)
                existsBoss = True
    elif ev.type == USEREVENT + 5:
        if level == 1:
            rare = Rare(pygame.image.load("Image/Enemies/enemyShip.png"), (-1, random.randrange(ciao.get_height(), screen.get_width() / 2, 10)), 1, 150)
            allEnemies.add(rare)
            pygame.time.set_timer(USEREVENT + 5, random.randrange(25000, 35000))
```

图 5-4 至 5-6 展示了 `TopScan` 各关卡的游戏画面。

![图 5-6](img/523918_1_En_5_Fig6_HTML.jpg)

图 5-6

`Gorgodusa` Boss 攻击！

![图 5-5](img/523918_1_En_5_Fig5_HTML.jpg)

图 5-5

`TopScan` 飞船在第一关与 `Shinopines` 交战

![图 5-4](img/523918_1_En_5_Fig4_HTML.jpg)

图 5-4

`TopScan` 飞船在第一关与 `Mothsions` 交战

## 总结

通过创建这个项目，你观察了游戏开发的不同方面。开发电子游戏被证明是计算机领域中最困难的方面之一。拥有基础知识往往不足以取得成功。竞争激烈，标准很高，很少有游戏能够脱颖而出或被大型发行商注意到。

然而，目前较小的团队和个人可以利用免费游戏引擎提供的服务，这些引擎简化了设计的某些方面。他们还可以利用众筹平台，这些平台提供了获得资金的可能性，以及由发行商（如索尼、微软和 Steam 的 Greenlight）运营的倡议，Greenlight 为有前景的项目提供了获得知名度和资金支持的展示平台。

`TopScan` 的开发为游戏开发世界提供了初步接触。然而，缺乏团队分担工作以及单一使用 Python 语言拖慢了开发进度，并阻碍了创建更完整、更复杂作品的可能性。

在开发游戏时，有必要使用人机交互技术来提高其有效性。多年来，许多人试图定义游戏化。有些说法比其他说法更广为人知，在某些情况下，该现象的特定方面被赋予了更多权重。在下一章中，我们将描述基本游戏界面设计的流程图。