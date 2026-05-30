# 12. 游戏动画

我看到你又回来接受更多挑战了——好样的！上一章相当精彩，如果我自己这么说的话。你不仅学到了一些核心的游戏开发理论和实践，还实际编写了一些代码！

而且，最重要的是，你见到了我的斗牛犬苏菲。她睡觉时是条好狗，也是个出色的宠物搭档。我的意思是，她确实倾向于在所有的行动中睡觉，但如果你需要有人吃掉所有食物并经常打嗝，嗯，你找不到更好的伙伴了。

上一期，我们学习了绘制形状和将图片插入到游戏中。我们还学习了游戏循环以及创建事件来允许用户与我们的游戏互动。

这一次，我们将学习游戏开发的另外两个关键方面。第一个是动画，这意味着让对象在屏幕上移动。第二个是*碰撞检测*，即当两个或多个对象接触，或者一个对象接触到游戏窗口边界时发生的情况。

我不会用冗长的介绍让你厌烦——哦，你说已经太晚了？

那我们就开始吧，聪明鬼！

## 在 Pygame 中创建动画

在游戏设计核心概念的学习以及如何使用 `pygame` 模块在 Python 中创建游戏方面，我们已经取得了长足的进步。到目前为止，我们学习了如何创建背景、添加图像或精灵、插入文本，以及监听——更重要的是，响应——诸如按键之类的事件。

创建可视化 2D 游戏真正的核心在于动画，这正是我们接下来要讨论的内容。与 Python 中的一切事物一样，在我们的 Pygame 中有很多方法可以实现动画，但由于这是一本面向初学者的书，我们只介绍最简单的方法。

我们上一个应用程序 `pygameExample.py` 已经变得相当庞大。为了避免混淆并节省一些空间，让我们创建一个全新的文件，命名为 `pygameAnimations.py`。

我们将复用 `pygameExample.py` 中的一些代码，所以如果某些代码看起来有点眼熟，不必担心。请记住：我们总是希望在合适且可能的情况下复用代码。特别是，我们的一些颜色变量以及模块导入/初始化部分。

我们将对游戏结构本身以及游戏循环做一些改动。由于处理动画可能会稍微复杂一些，我希望保持文件简洁明了，以便最好地解释其工作原理。除此之外，动画的结构往往与静态图像和文本有所不同。

将以下代码添加到你的 `pygameAnimation.py` 文件中，以搭建框架：

```python
# 导入我们的模块
import pygame
from pygame.locals import *
import sys
import random
# 初始化我们的 pygame 模块
pygame.init()
# 为我们的颜色创建元组
colorWHITE = (255,255,255)
colorBLACK = (0,0,0)
colorRED = (255,0,0)
# 创建我们的主游戏窗口 - 上次我们把它命名为 screen
# 这次我们给它换个名字
gameWindow = pygame.display.set_mode((800,600))
# 为我们的动画设置标题
pygame.display.set_caption('盒子动画师 5000')
```

由于我们在之前的应用程序中已经写过这个代码的版本，这里就不需要再重复了。只需知道这是最基本的代码，用于设置我们的屏幕，定义我们将在图像和文本上使用的颜色，以及导入和初始化我们的模块。我们还把窗口的标题改成了“盒子动画师 5000”。

接下来，我们要创建几个变量：

```python
gameQuit = False
move_x = 300
move_y = 300
```

第一个变量 `gameQuit` 将存储一个值，游戏循环会检查这个值以判断程序是否应该结束。只要 `gameQuit` *不等于* `True`，游戏就会继续；一旦它的值变为 `True`，游戏就会结束。

接下来的两个变量——`move_x` 和 `move_y`——用于设置我们将要绘制的矩形对象的初始位置。我们将这些值放在变量中，而不是直接在矩形的参数中定义它们，因为我们稍后会在应用程序中更改对象 XY 坐标的值。

`move_x` 代表对象的 X 位置，而 `move_y` 用于其 Y 位置。

接下来是我们的动画游戏的游戏循环。我们添加了一些新的事件，稍后将详细讨论。将以下内容添加到你的代码中：

```python
# 游戏循环
while not gameQuit:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            sys.exit()
        # 如果玩家按下 'q'，视为退出事件
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_q:
                pygame.quit()
                sys.exit()
        # 如果玩家按下 'ESC'，视为退出事件
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_ESCAPE:
                pygame.quit()
                sys.exit()
        # 如果按下左箭头键，将对象向左移动
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_LEFT:
                move_x -= 10
        # 如果按下右箭头键，将对象向右移动
            if event.key == pygame.K_RIGHT:
                move_x += 10
        # 如果按下上箭头键，将对象向上移动
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_UP:
                move_y -=10
        # 如果按下下箭头键，将对象向下移动
            if event.key == pygame.K_DOWN:
                move_y +=10
```

这个游戏循环的大部分内容应该很熟悉。我们有多个事件来处理用户退出的方式——他们可以按 `ESC` 或 `'q'` 键，或者点击红色的 `'X'` 按钮。

然后我们为 `LEFT`、`RIGHT`、`UP` 和 `DOWN` 箭头创建了按键事件。如果按下这些按钮中的任何一个，会发生以下情况：

*   如果按下 LEFT 键，`move_x` 的值减少 10，将对象向左移动 10 像素。

*   如果按下 RIGHT 键，`move_x` 的值增加 10，将对象向右移动 10 像素。

*   如果按下 UP 键，`move_y` 的值减少 10，将对象向上移动 10 像素。

*   如果按下 DOWN 键，`move_y` 的值增加 10，将对象向下移动 10 像素。

现在我们的游戏循环和事件已经就位，剩下的最后一项工作就是创建我们的窗口，用颜色填充它，绘制我们的形状，并更新显示：

```python
# 用白色填充 gameWindow
gameWindow.fill(colorWHITE)
# 绘制一个黑色矩形对象
pygame.draw.rect(gameWindow, colorBLACK, [move_x,move_y,50,50])
# 更新我们的屏幕
pygame.display.update()
```

大功告成——我们的第一个动画游戏！继续运行程序并测试一下。一定要按下每个箭头键，然后再运行几次来测试我们的每个“退出”事件。

你的屏幕应该看起来类似于图 12-1。

![img/468718_2_En_12_Fig1_HTML.jpg](img/468718_2_En_12_Fig1_HTML.jpg)

盒子动画师 5000 的截图。中间有一个正方形。

图 12-1

*测试退出事件*

这很酷，对吧？这种动画逻辑可以应用于各种游戏。例如，你可以制作一个赛车游戏，让汽车在街道上移动；一个格斗游戏，让角色在棋盘上移动，等等。

当然，目前我们的游戏相当无聊，但这里要学习的主要概念是在棋盘上移动一个对象。

尽管这段代码很简洁，但它确实缺少一些东西。你可能注意到的一点是，如果你将盒子向任何方向移动得太远，它就会移出屏幕并最终消失。从技术上讲，只要你向相反方向移动它，它就会回来，但你可以看到这会在我们的游戏中引起问题。

有几种方法可以解决这个问题，我们将在下一节中讨论。不过，现在让我们为矩形的移动再添加一种方式——随机传送！说到超能力！

在其余事件的底部，添加以下代码片段：

```python
# 如果按下 't' 键，随机传送对象
if event.type == pygame.KEYDOWN:
    if event.key == pygame.K_t:
        move_y = int(random.randint(1,600))
        move_x = int(random.randint(1,600))
```

细心的观察者可能已经注意到，我们在程序开头导入了`random`；原因如下。当用户按下`'t'`键时，我们希望随机生成矩形对象的XY坐标。为此，我们使用了`random.randint()`，如前面的示例所示。我们为其提供了一个`1`到`600`像素的范围，以确保它永远不会完全消失在屏幕之外。

到目前为止，你的代码应该如下所示；如果不是，或者你的代码无法运行，请确保所有内容都匹配，并且缩进设置正确：

```
# 导入我们的模块
import pygame
from pygame.locals import *
import sys
import random
# 初始化我们的 pygame 模块
pygame.init()
# 为颜色创建元组
colorWHITE = (255,255,255)
colorBLACK = (0,0,0)
colorRED = (255,0,0)
# 创建我们的主游戏窗口 - 上次我们将其命名为 screen
# 这次我们给它一个不同的名字
gameWindow = pygame.display.set_mode((800,600))
# 为我们的动画设置标题
pygame.display.set_caption('Box Animator 5000')
gameQuit = False
move_x = 300
move_y = 300
# 游戏循环
while not gameQuit:
for event in pygame.event.get():
if event.type == pygame.QUIT:
gameQuit = True
pygame.qui()
sys.exit()
# 如果玩家按下 'q'，则视为退出事件
if event.type == pygame.KEYDOWN:
if event.key == pygame.K_q:
pygame.quit()
sys.exit()
# 如果玩家按下 'ESC'，则视为退出事件
if event.type == pygame.KEYDOWN:
if event.key == pygame.K_ESCAPE:
pygame.quit()
sys.exit()
# 如果按下左箭头键，将对象向左移动
if event.type == pygame.KEYDOWN:
if event.key == pygame.K_LEFT:
move_x -= 10
# 如果按下右箭头键，将对象向右移动
if event.key == pygame.K_RIGHT:
move_x += 10
# 如果按下上箭头键，将对象向上移动
if event.type == pygame.KEYDOWN:
if event.key == pygame.K_UP:
move_y -=10
# 如果按下下箭头键，将对象向下移动
if event.key == pygame.K_DOWN:
move_y +=10
# 如果按下 't' 键，随机传送对象
if event.type == pygame.KEYDOWN:
if event.key == pygame.K_t:
move_y = int(random.randint(1,600))
move_x = int(random.randint(1,600))
# 将 gameWindow 填充为白色
gameWindow.fill(colorWHITE)
# 绘制一个黑色矩形对象
pygame.draw.rect(gameWindow, colorBLACK, [move_x,move_y,50,50])
# 更新我们的屏幕
pygame.display.update()
```

运行代码并传送，直到你的大脑爆炸！

## 碰撞检测：墙壁反弹

随着我们在游戏中创建更多对象，我们不可避免地会遇到如何处理对象相互接触时行为的问题。例如，如果我们有两个矩形被动画化以移动到窗口中心，那么在某个时刻，它们的路径将会交叉。

我们可以忽略这种接触，在某些情况下这可能是最佳选择。但更有可能的是，我们希望让我们的对象检测到这种碰撞并以某种方式做出反应。

碰撞检测是一门编程艺术，它让对象能够“感知”到何时撞上另一个对象，然后做出适当的反应。在某些情况下，我们可能希望对象只是停止向那个方向移动。在其他情况下，我们可能希望它们向后弹回几步，就像撞上了一堵强大的力场墙一样。

碰撞也可能由其他原因引起。例如，你可能创建了一个角色必须通过的迷宫。如果我们不设置碰撞检测，角色可能会直接穿过我们的墙壁。门也是如此。

事实上，即使你的屏幕上没有墙壁、门或任何其他对象，设置碰撞检测也是一个好主意。为什么？我们在动画化矩形时曾简要提到过这个话题；我们创建的可移动对象能够——并且将会——移动超出我们定义的屏幕边界。

虽然窗口本身没有墙壁边界，但它们实际上确实有一个边界。在这些情况下，窗口的高度和宽度就是边界。例如，假设我们有一个800 x 600像素的窗口。我们可以沿着这个窗口的边、顶部和底部设置应用程序的边界，使我们的对象在越线时从它们身上弹开。

最后，我们可能需要注意的另一种碰撞形式是故意碰撞。想象一个你向敌人发射子弹的游戏。每次那些子弹击中目标——或者说碰撞——我们都希望它们能造成伤害、得分或触发某种反应。

用最基本的话来说，当两个或多个对象相互接触时——无论是有意还是无意——就会发生碰撞。

## 碰撞检测：检测窗口边界

在创建`pygame`应用程序时，我们需要时刻留意窗口的边界。大多数情况下，我们希望对象保持在窗口或游戏屏幕的宽度和高度范围内。虽然偶尔会有例外，但就本文而言，我们将重点讨论如何确保对象始终处于玩家的视野之内。

在接下来的代码部分中，我们将检查并确保矩形对象不会超出窗口的宽度或高度。为此，我们需要在矩形对象移动时追踪其位置，并在其触及边界时让程序做出响应。

为了实现这一目标，我们将使用一系列`if`语句。这些语句将放置在游戏循环和事件监听器之后，并在我们创建`gameWindow.fill(colorWHITE)`之前。

请添加以下代码，并确保缩进正确：

```
# 检查是否与屏幕右边界碰撞
if move_x > 750:
move_x -= 50
pygame.display.set_caption('右侧碰撞')
if move_x  550:
move_y -= 50
pygame.display.set_caption('底部碰撞')
# 检查是否与屏幕顶部碰撞
if move_y < 1:
move_y += 50
pygame.display.set_caption('顶部碰撞')
```

别看代码量不大，它的作用可不小。让我们逐步分析一下。

第一个`if`语句表示：*如果*我们的矩形对象位于750像素或更大的位置，那么就将矩形对象向相反方向移动50像素，从而产生反弹效果。这是通过从`move_x`变量中减去`50`（`-=50`）来实现的，您还记得，`move_x`代表矩形对象的`X`坐标。

您可能已经注意到，我们没有让程序检查对象是否位于超过`800 X`的像素坐标。您可能会问，这是为什么呢？原因很简单：我们必须始终考虑要检测碰撞的对象的大小。我们必须从最高坐标值中减去其大小——在本例中为`50`。因此，如果我们的矩形是`50`像素，而屏幕宽度是`800`像素，为了让矩形能够触及边界而不超出，我们必须检查`X`坐标是否大于或等于`750`。

代码的下一部分再次处理`X`坐标。这次，我们检查的是与屏幕左侧的碰撞。在这里，我们要检查值是否小于`1`（请记住：屏幕左侧的边界位于`X`坐标`0`处）；同样，如果碰到这堵“墙”，矩形会向相反方向反弹`50`像素。

我们对`Y`坐标也采用同样的逻辑，检查窗口的顶部和底部碰撞。同样，如果检测到碰撞，矩形会向相反方向反弹`50`像素——这次是相应地向上或向下移动。

最后，为了让程序更有趣一些，每个`if`检查在检测到碰撞时还会更改窗口的标题，提醒您碰撞发生在哪个方向——上、下、左或右。

就是这样——我们的第一个碰撞检测功能！

现在保存程序并测试一下，确保每个边界都反弹正常。如果程序运行不正常，请确保它与以下完整的程序代码一致：

# 导入我们的模块
```python
import pygame
from pygame.locals import *
import sys
import random
```

# 初始化我们的 pygame 模块
```python
pygame.init()
```

# 为颜色创建元组
```python
colorWHITE = (255,255,255)
colorBLACK = (0,0,0)
colorRED = (255,0,0)
```

# 创建我们的主游戏窗口
这次我们给它换个名字。
```python
gameWindow = pygame.display.set_mode((800,600))
```

# 为我们的动画设置标题
```python
pygame.display.set_caption('盒子动画师 5000')
```

# 游戏循环
```python
gameQuit = False
move_x = 300
move_y = 300

while not gameQuit:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            gameQuit = True
            pygame.quit()
            sys.exit()
        # 如果玩家按下 'q'，视为退出事件
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_q:
                pygame.quit()
                sys.exit()
        # 如果玩家按下 'ESC'，视为退出事件
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_ESCAPE:
                pygame.quit()
                sys.exit()
        # 如果按下左箭头键，向左移动对象
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_LEFT:
                move_x -= 10
        # 如果按下右箭头键，向右移动对象
        if event.key == pygame.K_RIGHT:
            move_x += 10
        # 如果按下上箭头键，向上移动对象
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_UP:
                move_y -= 10
        # 如果按下下箭头键，向下移动对象
        if event.key == pygame.K_DOWN:
            move_y += 10
        # 如果按下 't'，随机传送对象
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_t:
                move_y = int(random.randint(1,600))
                move_x = int(random.randint(1,600))
    # 检查是否与屏幕右边界碰撞
    if move_x > 750:
        move_x -= 50
        pygame.display.set_caption('右侧碰撞')
    if move_x < 50:
        move_x += 50
        pygame.display.set_caption('左侧碰撞')
    # 检查是否与屏幕底部碰撞
    if move_y > 550:
        move_y -= 50
        pygame.display.set_caption('底部碰撞')
    # 检查是否与屏幕顶部碰撞
    if move_y < 1:
        move_y += 50
        pygame.display.set_caption('顶部碰撞')
    # 用白色填充游戏窗口
    gameWindow.fill(colorWHITE)
    # 绘制一个黑色矩形对象
    pygame.draw.rect(gameWindow, colorBLACK, [move_x,move_y,50,50])
    # 更新我们的屏幕
    pygame.display.update()
```

## 碰撞两个物体

现在我们已经设置了边界检测，可以继续学习另一种重要的碰撞检测类型——检测两个物体何时相互碰撞。如前所述，检测多个物体之间是否碰撞的原因有很多。除了判断两个角色是否接触或武器是否击中目标外，碰撞检测还可用于确定物体在感知空间中的位置。

例如，如果你有一个游戏，角色需要跳到物体上——就像在平台游戏中那样——你的游戏如何知道角色是站在一片草地上还是站在一个箱子上？你可以使用碰撞检测（或称命中检测）来实现这一目的。

在下一个示例中，我们将创建一个全新的 Python 文件，名为 `objectCollisionExample.py`。我们将借用 `pygameAnimations.py` 程序中的部分代码。我不会逐段讲解代码，而是先粘贴整个程序，然后逐步介绍我们对旧代码所做的新增和修改。

花点时间创建新文件，并将以下代码复制进去。在我解释之前，请务必阅读注释，看看你是否能理解程序的目的及其工作原理。和往常一样，请确保代码缩进正确，否则会报错：

```python
# 导入模块
import pygame
from pygame.locals import *
import sys

# 初始化 pygame 模块
pygame.init()

# 创建颜色元组
colorWHITE = (255,255,255)
colorBLACK = (0,0,0)
colorRED = (255,0,0)

# 创建主游戏窗口 - 上次我们命名为 screen
# 这次换个名字
gameWindow = pygame.display.set_mode((800,600))

# 设置动画的标题
pygame.display.set_caption('碰撞物体')

gameQuit = False

# 创建两个存储精灵矩形对象的变量
rect1 = pygame.sprite.Sprite()
rect1.rect = pygame.Rect(300,300,50,50)
rect2 = pygame.sprite.Sprite()
rect2.rect = pygame.Rect(100,100, 100,150)

# 游戏循环
while not gameQuit:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            gameQuit = True
            pygame.quit()
            sys.exit()
        # 如果玩家按下 'q'，视为退出事件
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_q:
                pygame.quit()
                sys.exit()
        # 如果玩家按下 'ESC'，视为退出事件
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_ESCAPE:
                pygame.quit()
                sys.exit()
        # 如果按下左箭头键，向左移动物体
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_LEFT:
                rect1.rect.x = rect1.rect.x - 10
        # 如果按下右箭头键，向右移动物体
        if event.key == pygame.K_RIGHT:
            rect1.rect.x = rect1.rect.x + 10
        # 如果按下上箭头键，向上移动物体
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_UP:
                rect1.rect.y = rect1.rect.y - 10
        # 如果按下下箭头键，向下移动物体
        if event.key == pygame.K_DOWN:
            rect1.rect.y = rect1.rect.y + 10
    # 使用 collide_rect 检测两个矩形对象是否碰撞
    # 如果检测到碰撞，通过改变 y 和 x 坐标来重新定位 rect1
    if pygame.sprite.collide_rect(rect1, rect2):
        rect1.rect.y = 400
        rect1.rect.x = 400
    # 检测是否与屏幕右边界碰撞
    # 如果是，将 rect1 移回 X 坐标 740
    if rect1.rect.x > 750:
        rect1.rect.x = 740
        pygame.display.set_caption('右侧碰撞')
    if rect1.rect.x < 50:
        rect1.rect.x = 50
        pygame.display.set_caption('左侧碰撞')
    # 检测是否与屏幕底部碰撞
    if rect1.rect.y > 550:
        rect1.rect.y = 540
        pygame.display.set_caption('底部碰撞')
    # 检测是否与屏幕顶部碰撞
    if rect1.rect.y < 1:
        rect1.rect.y = 50
        pygame.display.set_caption('顶部碰撞')
    # 将 gameWindow 填充为白色
    gameWindow.fill(colorWHITE)
    # 绘制我们的矩形对象
    pygame.draw.rect(gameWindow, colorBLACK, rect1)
    pygame.draw.rect(gameWindow, colorRED, rect2)
    # 更新屏幕
    pygame.display.update()
```

这段代码在大多数方面与之前的程序类似；我们创建了一个矩形对象——这次将其放入精灵中——使用箭头键在窗口中移动它。如果矩形碰到窗口的任何边缘或边界，它会从“墙壁”弹开几个像素。

除此之外，我们还创建了第二个矩形对象——`rect2`——它是静态的，不会在板上移动。我们还设置了代码来检测 `rect1` 是否撞到 `rect2`；如果是，则改变 `rect1` 的 `X` 和 `Y` 坐标值——就像它撞到墙一样。

这段代码与之前的命中检测示例的主要区别在于我们创建矩形对象的方式。这次我们不再简单地使用 `.rect` 并绘制矩形，而是创建一个变量来存储矩形对象。

此外，我们将这些矩形设为精灵，以便能够访问 `pygame.sprite.Sprite()` 附带的一些内置函数。`pygame.sprite` 模块有许多内置函数，遗憾的是本书篇幅有限无法全部介绍。不过，我们将涉及一个非常重要的函数，其目的是辅助碰撞检测。

通过将矩形对象存储在变量中并将其设为精灵，我们能够直接访问这些属性来改变它们的 XY 坐标。

例如，在程序代码中，你可能会看到类似 `rect1.rect.x = 100` 的语句。这行代码基本上是说，你要获取名为 `rect1` 的变量，访问其中存储的 `rect` 对象，并将其 `x` 值改为 `100`。

我们代码中的这一部分：

```
rect1 = pygame.sprite.Sprite()
rect1.rect = pygame.Rect(300,300,50,50)
rect2 = pygame.sprite.Sprite()
rect2.rect = pygame.Rect(100,100, 100,150)
```

用于创建我们的两个矩形对象——`rect1` 和 `rect2`。请注意，当我们使用 `pygame.Rect` 时，“R”是大写的，而在 `rect1.rect` 中使用时则不是。大小写错误会导致错误。

下一个变化是我们如何定义物体——特别是 `rect1`——在窗口中移动的方式。

由于我们的 `rect` 对象现在是精灵，我们必须以不同的方式访问其参数——例如 XY 坐标。现在，为了让物体移动，我们使用这种方法：

```
# 如果按下左箭头键，向左移动物体
if event.type == pygame.KEYDOWN:
    if event.key == pygame.K_LEFT:
        rect1.rect.x = rect1.rect.x - 10
```

注意，我们不再使用 `.move_ip` 方法，而是直接重新赋值 `rect1.rect.x` 的值，就像这行代码：

```
rect1.rect.x = rect1.rect.x - 10
```

意思是获取 `rect1` 当前的 `X` 坐标值并减去 `10`。

我们对四个方向键的每次按键事件都这样做，并根据用户移动矩形的方向改变 `rect1.rect.x` 和 `rect1.rect.y` 的值。

请记住，`X` 值代表左右移动，而 `Y` 值代表上下移动。

下一步是使用碰撞检测来查看 `rect1` 是否碰到 `rect2`。这就是将矩形对象定义为精灵的好处所在。精灵对象的内置函数之一是 `collide_rect`，它接受两个参数：你想要检测碰撞的两个对象的名称。

我们在 `if` 语句中使用它，以便检查物体是否相互接触或碰撞。如果发生碰撞，我们将 `rect1` 的 `X` 和 `Y` 坐标值改为 `400` x `400`，将其传送到远离 `rect2` 对象的位置。这一切都通过以下简单代码实现：

```
if pygame.sprite.collide_rect(rect1, rect2):
    rect1.rect.y = 400
    rect1.rect.x = 400
```

最后，我们对代码做出的改动是处理与游戏窗口边界碰撞的方式。这与之前大体相同，区别在于我们不再通过修改 `move_x` 和 `move_y` 的值来改变矩形的坐标，而是直接访问矩形的 XY 参数。

如果检测到墙壁碰撞，我们只需将矩形向后移动几个像素：

例如：

```
if rect1.rect.x > 750:
    rect1.rect.x = 740
    pygame.display.set_caption('Right Collision')
```

这段代码的意思是：如果 `rect1` 的 X 坐标大于 `750`，则将 `rect1` 移回 X 坐标 `740`，然后将窗口标题改为“右侧碰撞”。

现在请继续测试程序，确保通过尝试从顶部、底部、左侧和右侧将 `rect1` 对象移入 `rect2` 对象，来验证两个对象四个方向的碰撞检测是否正常。

然后测试窗口边界的碰撞检测，同样要确认顶部、底部、左侧和右侧的边界检测是否正常。

如果代码无法运行，请重新阅读并对比，确保代码完全匹配。

另外，一如既往地注意缩进。

## 本集要点！

在过去的两个章节中，你完成了一些真正了不起的事情，看起来你正在成长为一名势不可挡的英雄！虽然我们在这两章中没有涵盖所有可能的游戏主题——要完整覆盖这些内容可能需要一整本书（甚至更多）——但我们确实触及了足够多的信息，让你能够设计一个基础视频游戏，更重要的是，让你能够开始独立研究，创建属于自己的复杂游戏。

你的作业是什么？去创作一个有趣的游戏，或者至少搭建一个游戏框架。我期待在你成为世界闻名的游戏开发者时，能在 Playstation 402 或任何当时流行的系统上玩到它！