# 15. 高尔夫第三部分：球进洞了

> “难以置信的场景，汤米·米勒的推杆只差一英寸就短了。所以现在米奇·约翰逊有这记 18 英尺的推杆来争夺公开赛冠军。交给你了，吉姆。”

> “是的，科里，当约翰逊站在球前时，观众们都屏住了呼吸。他把球推了出去，但力量够吗？球在滚动……球在滚动……”

> “它……”

> “进……”

> “洞……”

> “了！”

我们已经构建了高尔夫游戏的大部分机制。现在我们只需要添加最后一部分代码来完成它。剩下的步骤是：

1. 球进洞
2. 记分牌

## 步骤 7：球进洞

事实上，我们已经判断出球是否在洞中。回顾一下第 179 和 180 行，如果 `final_ball_location` 等于 `flag_distance`，我们将 `in_the_hole` 设置为 `True`。

首先，如果球在洞中，我们需要显示一条消息。我们将使用一个函数来实现这一点。将代码清单 11（图 15-1）中所示的 `in_hole_message` 函数添加到你的程序中。

![../images/482396_1_En_15_Chapter/482396_1_En_15_Fig1_HTML.jpg](img/482396_1_En_15_Fig1_HTML.jpg)

图 15-1

高尔夫代码清单 11

让我们更仔细地看看这个函数。我们可以将其分为三个主要部分：

* 第 229–234 行根据是否已完成所有三个洞来组成要显示的消息。
* 第 236–240 行创建一个矩形作为消息的背景，然后将其 `blit` 到屏幕上。
* 第 242–245 行计算出消息的显示位置，使其在水平方向上居中。

这里使用了一些有用的编码技巧，值得进一步研究。

### 连接字符串

再看一下第 230 行和第 233 行。它们使用变量 `message` 来存储要显示的消息。`message` 是一个字符串，由三部分组成：

* 起始字符串：‘In the hole in’
* 击球次数
* 结束字符串：‘. Press RETURN to play the next hole.’

如果玩家用四杆完成了该洞，`message` 将被赋值为：

> ‘In the hole in 4 strokes. Press RETURN to play the next hole.’

你注意到我们是如何使用加法符号（`+`）将多个字符串连接在一起的吗？

然而，虽然起始字符串和结束字符串已经是字符串，但变量 `hole_strokes` 是一个整数。（记住，整数存储的是整数）。在 Python 中，我们不能直接将整数连接到字符串上，所以我们必须先将整数转换为字符串。你可以看到我们使用 Python 的 `str()` 函数将 `hole_strokes` 转换为字符串。

### 绘制 Pygame 形状

在 Pygame 中，我们可以绘制一系列不同的形状，包括线条、圆形、多边形和矩形。

要绘制矩形，我们使用 `pygame.draw.rect()` 函数，它需要三个参数：

* 要绘制矩形的表面，在我们的例子中是 `game_screen`
* 颜色，在我们的例子中是 `GREY`
* 矩形对象，它包含要绘制矩形的左上角 x 坐标、左上角 y 坐标、宽度和高度

第 239 行创建矩形形状，而第 240 行实际绘制矩形。

### 文本居中

在我们所有的游戏中，我们都将文本在屏幕上居中，但我们是怎样做到的呢？这涉及四个步骤，我们可以通过查看高尔夫代码的第 238、246 和 247 行来演示：

1. 将文本渲染为一个表面对象（第 238 行）。
2. 使用 `get_rect()` 获取文本对象的矩形属性（第 246 行）。
3. 从整个屏幕宽度中减去文本矩形的宽度属性（`SCREEN_WIDTH - text_rect.width`，第 247 行）。
4. 将此值除以 2（第 247 行），这将给出文本应显示以使其居中的 x 坐标。

### 绘制 Pygame 文本

第 242–244 行计算出要显示的文本消息的 x 和 y 坐标，使其居中。

第 245 行将存储在变量 `text` 中的消息绘制到 `game_screen` 上的坐标 [`message_x`, `message_y`] 处。

### 进洞消息

我们需要编写代码来调用 `in_hole_message` 函数。

![../images/482396_1_En_15_Chapter/482396_1_En_15_Fig2_HTML.jpg](img/482396_1_En_15_Fig2_HTML.jpg)

图 15-2

高尔夫代码清单 12

添加图 15-2 所示的代码，以便在球进洞后显示一条消息。

到目前为止，我们的游戏只打一个洞的高尔夫，而我们希望最终的游戏能打三个洞。当球进洞后，我们需要用户按回车键继续。输入图 15-3 所示的代码。

![../images/482396_1_En_15_Chapter/482396_1_En_15_Fig3_HTML.jpg](img/482396_1_En_15_Fig3_HTML.jpg)

图 15-3

高尔夫代码清单 13

要使这段代码运行，第 123 行的 `elif` 语句必须满足两个条件：

* 必须按下了回车键。
* `in_the_hole` 必须为 `True`。

如果这两个条件都满足，那么我们在第 125 行检查游戏是否已经打了三个洞。如果三个洞都打完了：

* 我们在第 127 和 128 行设置一个新的最佳成绩（`best_round_strokes`）。这类似于我们在之前的游戏中设置新高分的方式，但当然，在高尔夫中，低分才是最佳成绩。
* 然后我们在第 130–132 行重置主要游戏变量 `hole`、`hole_strokes` 和 `round_strokes`，以便开始新游戏。

如果三个洞还没有打完，我们将运行第 134 行的 `else` 语句，并在第 135 行将当前的 `hole` 编号加一。

最后，无论是开始新游戏还是只开始新的一洞，我们都要为新的一洞设置变量，并确保能量计从位置 1 开始（第 137–148 行）。这里最重要的是，我们在第 145 和 146 行初始化了一个新的随机旗杆位置。

## 第 8 步：记分板

我们游戏的最后一个方面是显示记分板。在记分板上，我们希望显示：

* 三个洞中每个洞的击球次数
* 本轮击球的总数
* 任何一轮的最佳成绩

我们将使用两个函数来实现这一点：`display_scoreboard` 和 `display_scoreboard_data`。这些函数应插入到主程序之后，但在 `in_hole_message` 函数之前。请记住在每个函数之间使用双倍行距。代码清单 15（图 15-4）和代码清单 16（图 15-5）应添加到你的程序中。

![../images/482396_1_En_15_Chapter/482396_1_En_15_Fig5_HTML.jpg](img/482396_1_En_15_Fig5_HTML.jpg)

图 15-5

高尔夫代码清单 16

![../images/482396_1_En_15_Chapter/482396_1_En_15_Fig4_HTML.jpg](img/482396_1_En_15_Fig4_HTML.jpg)

图 15-4

高尔夫代码清单 15

记分板被分成十个等宽的列，由 `SCOREBOARD_COLUMNS` 定义。

函数 `display_scoreboard_data` 接受三个参数：

* 要显示的文本
* 文本应显示的列号
* 显示文本的行（0 或 1）

该函数对这些参数进行一些基本的算术运算，以计算出每个记分板元素的坐标。

然后我们可以用代码调用该函数，例如第 280 行：

```
display_scoreboard_data('Total', 6, 0)
```

这将在记分板第 0 行的第 6 列显示文本“Total”。

## 固定循环

在编程中，固定循环会重复执行一段代码特定的次数。在 Python 中，我们在编写固定循环时使用 `for` 关键字。

让我们仔细看看第 267 行的代码：

```
for hole_number in range (1, 4):
```

这段代码使用 `for` 循环来重复固定次数，这里是三次。每次循环时，变量 `hole_number` 都会增加 1。换句话说，`hole_number` 将会是：

* 第一次循环时为 1
* 第二次循环时为 2
* 第三次循环时为 3

请注意，循环将运行三次（而不是四次）。Python 的 `for` 循环会重复执行直到（但不包括）停止值，在这个例子中停止值是 4。所以我们的循环从 1 开始，一直增加到（但不包括）4。

可以为固定循环使用不同的起始值和停止值，例如：

* `for number in range (10, 20)` 将循环十次。`number` 从 10 开始，每次循环增加，结束于 19。

*   `for number in range (0, 10, 2)` 将循环五次，并以 2 为步长递增。随着循环重复，`number` 的值将为 0、2、4、6 和 8。

### 关键学习点

固定循环重复执行给定的次数。

在 Python 中，固定循环使用 `for` 关键字。

使用 `range` 为循环提供起始值和停止值。

## 显示记分板

我们需要添加一些代码来调用 `display_scoreboard` 函数并显示记分板。

![../images/482396_1_En_15_Chapter/482396_1_En_15_Fig6_HTML.jpg](img/482396_1_En_15_Fig6_HTML.jpg)

图 15-6

高尔夫代码清单 17

添加图 15-6 所示的代码并运行程序。拿起你的球杆，去打一轮高尔夫吧。

## 总结

恭喜你！如果你已经读到了本书的这里，那么你已经用 Python/Pygame 编写了四个电脑游戏。

如果你觉得代码的某些部分难以理解，请不要担心；这是意料之中的事。电脑编程并不容易，成为一名优秀的程序员需要时间和练习。

尝试运用你从本书中学到的一些技能，创建你自己的游戏。不要试图一次性完成所有事情，而是像我们在本书中所做的那样，逐步构建你的游戏。以这种方式构建游戏和程序，你可以先测试每个阶段，然后再进入下一个阶段。

祝你好运……

### 索引

### A

外星人入侵游戏

环境设置

代码

常量

显示背景

初始化变量

屏幕设计步骤

UFO

### B

Bug

### C

`check_ufo_hit` 函数

比较运算符

### D, E

调试

`def main()`

`display_game_over` 函数

`display_scoreboard_data` 函数

显示记分板，森林轰炸机

背景

代码

`game_screen` 信息

矩形值

高分

关卡

消息

条件

代码

`else` 语句

`level_cleared`

`plane_exploded`

Pygame 测试

分数

`display_scoreboard` 函数

投掷炸弹，森林轰炸机

布尔变量

`else if`

爆炸的树木

地面

关卡

`if` 语句

按键代码

`if` 语句

移动炸弹

`bomb_dropped` 代码

启动 Python 的比较运算符

`SCREEN_HEIGHT`

`SCREEN_WIDTH`

`TOTAL_LEVELS`

### F

森林轰炸机

背景显示

背景图像

`blit` 命令

游戏屏幕

Pygame 坐标系

显示记分板 参见显示记分板，森林轰炸机

绘制森林

代码

显示树木

树的位置

绘制飞机

`blit` 命令

代码

`if` 语句

`plane_exploded`

`plane_image`

`PLANE_START_X`

`PLANE_START_Y`

投掷炸弹 参见投掷炸弹，森林轰炸机

游戏环境

想法

关键学习点

元素

关卡 1

移动飞机 参见移动飞机，森林轰炸机

变量初始化

森林列表

分数和生命值

函数名

### G

`get_random_animal` 函数

高尔夫

构建游戏

进洞

文本居中

代码

在 Pygame 中绘制文本

`in_hole_message` 函数

连接字符串

`pygame.draw.rect()` 函数

初始化变量

代码

常量

显示背景

显示旗杆

变量命名约定

变量

移动球

`ball_distance` 代码

条件

绘制球

列表

能量计

代码

条件

`shot_power` 值

测试

`slider_direction` 变量

`slider_timer`

记分板

`display_scoreboard_data` 函数

`display_scoreboard` 函数

固定循环

函数

屏幕设计

设置游戏环境

代码

常量

### H

隐藏动物，Snapper 游戏中的 `animal_timer`、`animal_visible` 构建函数调用，函数代码修改定义参数，随机动物字典键值时间矩形，在 `while True` 循环中显示另一只动物

### I, J, K

缩进，`in_hole_message` 函数中的错误，集成开发环境（IDE）

### L

逻辑运算符，逻辑错误

### M, N, O

导弹发射车（MLV）代码条件，显示导弹驱动底座，《外星人入侵》代码比较运算符，Pygame 逻辑运算符，移动导弹射击 UFO，`check_ufo_hit` 函数代码返回直接命中，`display_game_over` 函数，`display_scoreboard_data` 函数消息参数，Pygame 的 `colliderect` 函数，`ray_time` 计时器，`update_hit_ufo` 函数，缺少冒号，移动飞机，《森林轰炸机》飞行代码，`plane.x` 重绘，`while True` 向下飞行代码，`if` 语句，`speed_boost`，`move_ufo` 函数，《外星人入侵》代码调用，函数显示屏幕按键参数，随机移动变化常量变量，`ufo_direction_chance`，停留在屏幕上

### P, Q

PyCharm Edu，Pygame 的 `colliderect` 函数，Pygame 的 `draw.rect` 命令，Pygame 的 `font.render` 命令，`pygame.key.get_pressed()`，Pygame 库，Pygame 的 `mouse.get_pos()` 函数，Python，Python 游戏编程，错误/调试，编码，IDE，PyCharm Edu，Python IDLE，Thonny，错误：括号/引号、大小写敏感、注释、缩进、缺少冒号、变量名，Python IDLE

### R

`random.choice` 函数，`random.randint()` 函数

### S

显示动物，Snapper 游戏中的 `animal` 变量、`animal_visible` 字典、前景覆盖层，Snapper 背景显示、`background_image` 代码、`foreground_image` 代码、`while True` 循环，设计游戏环境，隐藏动物（参见“隐藏动物，Snapper”），鼠标指针，`blit` 函数，`camera_image` 代码，`if` 语句值，显示动物（参见“显示动物，Snapper”），步骤，拍照代码，显示记分板，`else` 语句，游戏结束，矩形碰撞，运行程序，使用布尔变量，变量初始化（参见“变量初始化，Snapper”）

### T

Thonny

### U

不明飞行物（UFO），`update_hit_ufo` 函数

### V, W, X, Y, Z

变量初始化，Snapper 游戏中的布尔变量、代码字典、动物键值变量，变量名