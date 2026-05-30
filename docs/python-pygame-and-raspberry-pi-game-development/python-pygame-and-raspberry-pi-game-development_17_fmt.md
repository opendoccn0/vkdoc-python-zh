# 17. 模型-视图-控制器

模型-视图-控制器（Model View Controller）在之前的“设计你的游戏”部分中提到过，用于描述不同对象之间的交互如何简化问题：将一个大问题分解成更小、更易于管理的块。见图 17-1。

![../images/435550_2_En_17_Chapter/435550_2_En_17_Fig1_HTML.png](img/435550_2_En_17_Fig1_HTML.png)

图 17-1

模型-视图-控制器设计模式

## 模型

模型代表与对象关联的数据或属性。例如，玩家拥有空间位置、生命值、护盾强度和分数。模型通常只有很少的方法，可能涉及将数据保存或序列化到廉价存储（如磁盘驱动器）中。这可用于保存游戏数据。然而，更常见的是，你会有一个保存控制器，它从模型中读取数据并进行存储。

## 视图

视图是游戏中每个模型的视觉表示。有些模型在游戏中没有直接的视觉表示。例如，与 RPG（角色扮演游戏）中的 NPC（非玩家角色）相关联的数据。

## 控制器

控制器是连接模型和视图的“粘合剂”。玩家与视图交互（点击按钮、移动玩家），这会调用控制器上的一个方法。反过来，控制器更新模型以表示新状态。

在计算术语中，状态是对象或值的当前值。例如，在一种状态下，玩家可能正在跳跃；在另一种状态下，他们可能正在奔跑。在每种状态下，内部变量（对象的字段）都被设置为特定值。

## 为什么要使用 MVC？

MVC 允许你（程序员）将对象的功能与其视觉表示和数据分离开来。由于每个职责由不同的类处理，因此很容易替换不同的控制器和视图。

作为 MVC 的一个说明性示例，让我们创建一个小游戏，使用光标键在屏幕上移动一个机器人。我们将添加第二个视图，其中包含雷达视图中的一个微小光点。我们将首先将类分离到不同的文件中，然后使用另一个文件作为“粘合代码”（即主游戏循环）将它们组合成一个游戏。见图 17-2。

![../images/435550_2_En_17_Chapter/435550_2_En_17_Fig2_HTML.jpg](img/435550_2_En_17_Fig2_HTML.jpg)

图 17-2

显示机器人位于中央的机器人“游戏”。雷达位于左上角

### 类

我们将要创建的类有：

*   `RadarView`

*   `RobotController`

*   `RobotGenerator`

*   `RobotModel`

*   `RobotView`

你不需要为你创建的每个类都添加“Model”、“View”和“Controller”，但在这个例子中，它清晰地表明了每个类执行什么用途。

#### RadarView

雷达视图显示一个微小的光点，该光点代表机器人，位于窗口左上角屏幕的缩小版本中。

#### RobotController

机器人控制器根据玩家的输入改变模型的状态。

#### RobotGenerator

机器人生成器在指定时间后，在屏幕上的随机位置生成一个机器人。机器人的最大数量也可以设置。

#### RobotModel

机器人模型保存机器人的状态。它没有任何方法，只有数据。

#### RobotView

机器人视图在屏幕上显示机器人。它不会改变机器人模型，只是从模型中读取数据，并根据模型的状态决定显示什么。

### 文件夹

在 `pygamebook` 文件夹内创建一个名为 `ch17` 的新目录。我们将在此目录中创建所有文件。

### 机器人模型

模型类名为 `RobotModel`，仅包含机器人的数据。该类的每个实例的更新将使用 `RobotController`（一个稍后定义的类）来完成。

创建一个名为 `robotmodel.py` 的新文件，并输入以下代码：

```
class RobotModel(object):
```

类仅通过名称定义。在我们的示例中，我们将在每个类名后添加其预期用途的后缀。你可能不想这样做，或者这样做可能没有意义。请自行判断你的类名。

```
def __init__(self, x, y, frame, speed):
```

`__init__` 方法（类定义内部的函数称为方法）是一个特殊的方法，称为构造函数。它接受四个参数：机器人的起始位置、当前动画帧及其更新速度。第一个参数 `self` 是 Python 所必需的，它引用正在创建的对象。

```
self.x = x
self.y = y
self.frame = frame
self.speed = speed
self.timer = 0
```

我们将使用 `timer` 成员字段来控制机器人的当前帧；它有一个“行走”动画。`RobotModel` 类的其余部分是用于访问和更改模型数据的方法：

```
def setPosition(self, newPosition):
    self.x, self.y = newPosition
def getPosition(self):
    return (self.x, self.y)
def getFrame(self):
    return self.frame
def nextFrame(self):
    self.timer = 0
    self.frame += 1
    self.frame %= 4
```

`nextFrame()` 方法由 `RobotController` 调用，用于将机器人移动到下一帧。它将帧计数加一，然后使用取模运算符（`%`）将 `self.frame` 字段限制在 0 到 3 之间。

```
def getTimer(self):
    return self.timer
def getSpeed(self):
    return self.speed
def setSpeed(self, speed):
    self.speed = speed
```

这些 getter 和 setter 方法将被 `RobotGenerator` 和 `RobotController` 类使用。

> *Getter 和 Setter 之所以如此命名，是因为它们以“get”或“set”开头，用于访问类实例中包含的数据。*

### 机器人视图

RobotView 类在机器人模型中的位置处显示机器人的大图形。机器人使用的图形包含四个帧，每帧为 32×32 像素。见图 17-3。

![../images/435550_2_En_17_Chapter/435550_2_En_17_Fig3_HTML.jpg](img/435550_2_En_17_Fig3_HTML.jpg)

图 17-3

机器人，一个 128×32 像素的图像，包含四个 32×32 的帧

当前帧在 RobotController 类中计算，我们稍后会看到。同时，创建一个名为 `robotview.py` 的新文件，并输入以下文本：

```
import pygame
from pygame.locals import *
```

我们需要这个导入来使用 Rect 类。

```
from robotmodel import RobotModel
```

我们的 RobotView 类使用了 RobotModel，因此我们需要导入该文件。

```
class RobotView(object):
def __init__(self, imgPath):
self.img = pygame.image.load(imgPath)
def draw(self, surface, models):
for model in models:
rect = Rect(model.getFrame() * 32, 0, 32, 32)
surface.blit(self.img, model.getPosition(), rect)
```

`draw()` 方法接收要绘制机器人的表面以及模型列表。`for` 循环遍历 `models` 中的每个机器人实例，并将它们绘制在表面上。

因为我们只想显示图像中一个 32×32 的小部分。要复制到屏幕的源区域是通过模型的帧计算得出的。模型有四个帧：0、1、2 和 3。如果将该值乘以 32，可能的矩形为 (0, 0, 32, 32)、(32, 0, 32, 32)、(64, 0, 32, 32) 和 (96, 0, 32, 32)，如图 17-4 所示。

![../images/435550_2_En_17_Chapter/435550_2_En_17_Fig4_HTML.jpg](img/435550_2_En_17_Fig4_HTML.jpg)

图 17-4

机器人动画每一帧的起始坐标

### 雷达视图

雷达视图在雷达屏幕上显示一个微小的光点（3×3 像素，白色）。雷达屏幕是一个 66×50 像素的图像，带有 1 像素的边框。见图 17-5。

![../images/435550_2_En_17_Chapter/435550_2_En_17_Fig5_HTML.png](img/435550_2_En_17_Fig5_HTML.png)

图 17-5

66×50 的雷达图像

雷达区域为 64×48 像素，但图形稍大以容纳外部的 1 像素边框。雷达的比例是主游戏区域（640×480 像素）的 1:10。这也是为什么光点是 3×3 像素，因为它近似于机器人 32×32 像素的实际尺寸。

创建一个名为 `radarview.py` 的新文件，并输入以下文本：

```python
import pygame
from robotmodel import RobotModel
class RadarView(object):
    def __init__(self, blipImagePath, borderImagePath):
        self.blipImage = pygame.image.load(blipImagePath)
        self.borderImage = pygame.image.load(borderImagePath)
```

构造函数接受两个参数：一个是光点图像路径，另一个是边框图像路径。图像被加载并存入字段中，供后续 `draw()` 方法使用。

```python
def draw(self, surface, robots):
    for robot in robots:
```

`draw` 方法接收要绘制机器人的表面以及机器人列表。

```python
x, y = robot.getPosition()
x /= 10
y /= 10
x += 1
y += 1
surface.blit(self.blipImage, (x, y))
```

表示机器人的“光点”需要我们做一些数学计算。我们需要将 x 轴上 0..639 之间、y 轴上 0..479 之间的坐标，转换为雷达 x 轴上 0..63 之间、y 轴上 0..47 之间的值。这意味着我们必须将机器人的位置除以 10，然后加 1，因为请记住，我们 1 像素的雷达边框不计入在内。

```python
surface.blit(self.borderImage, (0, 0))
```

最后，绘制边框，完成雷达视图。

### 机器人控制器

机器人控制器是连接模型和视图的粘合剂；它使用时钟更新当前帧，并轮询键盘以读取玩家的输入。它利用这些输入，根据机器人的速度（以像素/秒为单位）更新玩家的位置。

创建一个名为 `robotcontroller.py` 的新文件，并输入以下代码：

```python
from robotmodel import RobotModel
```

机器人的模型 `RobotModel` 从 `robotmodel.py` 文件中导入，因为控制器类会读取和写入机器人模型的值。

这意味着控制器会改变游戏中每个机器人的状态。

```python
class RobotController(object):
    def __init__(self, robots):
        self.robots = robots
```

`RobotController` 的构造函数接收一个机器人列表，它将每帧更新一次。不是对每个对象单独调用更新，而是调用一个单一的更新方法——`RobotController` 的 `update()` 方法，它会更新每个模型。这是一种处理多个相似项的高效方式。

```python
def update(self, deltaTime):
    for robot in self.robots:
        robot.timer += deltaTime
        if robot.getTimer() >= 0.125:
            robot.nextFrame()
```

每个机器人在一个循环中被处理。利用为每个机器人存储的数据，代码决定是更新下一帧，还是通过改变位置来移动对象（见下文）。

从上一次调用此方法到本次调用的时间差被添加到模型的 `timer` 字段中。如果 `timer` 大于或等于 0.125 秒，我们就告诉模型移动到下一帧。

```python
speed = self.multiply(robot.getSpeed(), deltaTime)
pos = robot.getPosition()
x, y = self.add(pos, speed)
sx, sy = robot.getSpeed()
```

模型的位置通过每秒像素数乘以上次调用方法以来的时间差来递增。详细解释如下：

```python
if x > 607:
    x = 607
    sx *= -1
if y > 447:
    y = 447
    sy *= -1
robot.setPosition((x, y))
robot.setSpeed((sx, sy))
```

在这系列 `if` 语句中，x 轴和 y 轴上的值被限制在屏幕范围内。然后，新的位置和速度被设置到当前机器人模型上。

```python
def multiply(self, speed, deltaTime):
    x = speed[0] * deltaTime
    y = speed[1] * deltaTime
    return (x, y)
def add(self, position, speed):
    x = position[0] + speed[0]
    y = position[1] + speed[1]
    return (x, y)
```

两个辅助函数，使处理元组更简单。元组是不可变的，这意味着我们不能更改任何元素的值。我们可以创建新的元组，但不能更改已有的元组。这两个辅助方法使元组的乘法和加法操作更简便。

### 机器人生成器

最后一个类不属于 MVC 模式，但我需要一种方法来生成随机位置和速度的机器人。为此，我创建了 `RobotGenerator` 类。新建一个名为 `robotgenerator.py` 的文件，并输入以下代码：

```python
import random
from robotmodel import RobotModel
class RobotGenerator(object):
    def __init__(self, generationTime = 1, maxRobots = 10):
        self.robots = []
        self.generationTime = generationTime
        self.maxRobots = maxRobots
        self.counter = 0
```

`RobotGenerator` 的构造函数允许调用者（即创建该类实例的代码部分）指定生成机器人的时间间隔（秒）以及最大机器人数量。`self.counter` 字段用于存储当前时间（以秒为单位）。如果 `self.counter` 大于或等于 `self.generationTime`，则会生成一个机器人（参见下面的更新）。

```python
def getRobots(self):
    return self.robots
```

获取机器人列表。该方法有两种访问方式：作为参数传递给 `RobotController` 构造函数，以及作为参数传递给 `RadarView` 和 `RobotView` 的 `draw()` 方法。

```python
def update(self, deltaTime):
    self.counter += deltaTime
```

计时器按 `deltaTime` 递增，而 `deltaTime` 本身是小于一秒的时间片段。

```python
if self.counter >= self.generationTime and len(self.robots) < self.maxRobots:
    self.counter = 0
    x = random.randint(36, 600)
    y = random.randint(36, 440)
    frame = random.randint(0, 3)
    sx = -50 + random.random() * 100
    sy = -50 + random.random() * 100
    newRobot = RobotModel(x, y, frame, (sx, sy))
    self.robots.append(newRobot)
```

如果计时器达到指定时间（`generationTime`）且机器人数量小于最大数量，我们就在场景中添加一个新机器人。生成机器人的位置和速度都是随机的。

## 确保恒定速度

我们希望确保物体移动时速度恒定。有时其他例程运行时间较长，我们无法保证这一点。例如，如果我们决定机器人应以每秒 200 像素的速度移动。假设我们的例程每秒被调用 30 次，那么我们应该每帧将速度增加 6.25。对吗？错！

机器人的位置应每秒变化 200 像素。如果玩家按住右光标键，机器人应在 1 秒后向右移动 200 像素。如果 `update` 方法每秒只被调用 15 次，会发生什么？这意味着我们的机器人每秒只能移动 15 × 6.25 = 93.75 像素。

还记得在“贪吃蛇”游戏中，我们使用时钟的毫秒滴答来更新需要更新的代码部分吗？我们可以利用这个增量时间（delta time）来计算在游戏单次“滴答”中需要移动的距离。一次滴答就是游戏循环一次。

这意味着即使帧率可变，你仍然能获得恒定速度，因为增量时间会确保你的速度随时间保持恒定。

使用增量时间后，即使每秒只更新 15 次，按住右光标键 1 秒后，位移仍然会是 200 像素。为什么？因为每次更新时，我们将期望速度乘以上次调用以来经过的时间片段（小于一秒）。对于 1/15 秒，即 66 毫秒。

`0.066 × 200 = 每次更新移动 13.2 像素`

*13.2 像素 × 15 次更新 = 每秒 198 像素*

这大致就是我们想要的速度。如果帧率提高到每秒 60 帧：

*每秒 60 帧即 16.67 毫秒*

*0.01667 × 200 = 每次更新移动 3.333 像素*

*3.333 像素 × 60 次更新 = 每秒 200.00 像素*

可以看到，在每秒 60 帧时，我们获得的速度比每秒 15 帧时精确得多。不过，就我们的目的而言，每秒 30 帧已经绰绰有余。

## 主机器人程序

主机器人程序将所有单独的类组合成一个“游戏”示例。新建一个名为`robot.py`的文件。在这个新文件中，添加以下代码：

```python
import pygame, sys
from pygame.locals import *
```

这是我们非常熟悉的导入语句，用于访问 PyGame 库中的例程和类，以及 Python 自带的 OS 和 System 库。

```python
from robotview import RobotView
from robotcontroller import RobotController
from robotgenerator import RobotGenerator
from radarview import RadarView
```

这些语句从各自文件中导入了`RobotModel`、`RobotView`、`RadarView`、`RobotGenerator`和`RobotController`。我们使用`from`关键字来尽量减少输入量。使用`from`后，我们只需输入类名，而无需输入`robotview.RobotView`。

```python
pygame.init()
fpsClock = pygame.time.Clock()
surface = pygame.display.set_mode((640, 480))
```

接下来，我们初始化 PyGame 并设置一个时钟，以便将帧率限制在每秒 30 帧。我们的测试游戏窗口大小为 640×480 像素。

```python
lastMillis = 0
```

`lastMillis`保存了帧与帧之间的毫秒数。该值由`fpsClock.tick()`返回。

```python
generator = RobotGenerator()
view = RobotView('robot.png')
radar = RadarView('blip.png', 'radarview.png')
controller = RobotController(generator.getRobots())
```

这里我们创建了各个类的实例。构造函数参数被传递进去。在这个例子中，我们只是使用了硬编码的值，但如果你愿意，也可以轻松地从文本文件中读取这些数据。

```python
while True:
    for event in pygame.event.get():
        if event.type == QUIT:
            pygame.quit()
            sys.exit()
```

我们的主循环包含了之前见过的“脱狱”退出机制；当用户关闭窗口时，我们退出 PyGame 并向操作系统发出信号，表明我们正在退出应用程序。

```python
deltaTime = lastMillis / 1000
generator.update(deltaTime)
controller.update(deltaTime)
```

通常，你应该在绘制类的可视化表示之前更新它们。生成器和控制器都需要调用更新，以便生成新的机器人并更新已生成的机器人。记住，所有控制器代码都在一个类中，如果我们修改了控制器类中的任何内容，所有机器人都会受到影响。这非常强大！

```python
surface.fill((0, 0, 0))
view.draw(surface, generator.getRobots())
radar.draw(surface, generator.getRobots())
```

接下来，屏幕被填充为黑色，`fill()`方法的元组代表颜色的红、绿、蓝分量，黑色是所有颜色都不存在，因此所有值都为零。首先绘制主视图，这样所有机器人都会以其当前位置和当前动画帧被绘制出来。然后，雷达视图被绘制在上面。

这被称为绘制顺序。先绘制到屏幕的图像会被后绘制的图像遮挡。可以想象成在桌子上放置照片。先放置的照片会被后放置在上面的照片遮盖。

```python
pygame.display.update()
lastMillis = fpsClock.tick(30)
```

我们在主游戏循环中的最后操作是翻转前后缓冲区，并将帧率限制在每秒 30 帧。`lastMillis`被存储起来，它将为我们提供生成上一帧所需的大致时间。这个时间将用于确定每个机器人的位置和动画帧。

保存并运行游戏。大约一秒钟后，一个机器人会出现，然后又一个，直到屏幕上出现十个机器人。注意，“雷达”视图会随着每个机器人的相对位置而更新。

## 结论

模型-视图-控制器（MVC）设计模式可用于将一个对象按功能拆分为三个独立的类。这使程序员能够自行决定后续如何组合这些类。例如，如果你在开发初期只想提供键盘支持，那么后期可以轻松添加一个支持摇杆的新控制器，而这一新增不会影响视图或模型类。

当屏幕上同时存在大量非玩家角色（NPC）时，MVC 是理想的选择。你可以用一个类存储它们的位置/帧数据（模型），一个类执行更新（控制器），另一个类负责显示（视图）。实际上，你可以根据 NPC 的类型使用不同的视图，例如`BlacksmithView`只绘制铁匠，`ChefView`只绘制厨师。这减少了内存中的数据量，因为只有一个类（`BlacksmithView`）持有铁匠图像的实例，也只有一个类（`ChefView`）持有厨师图像的实例。而在更传统的面向对象编程（OOP）设置中，位置和形状数据可能被放在一起，这意味着内存中可能同时存在数千张图像。