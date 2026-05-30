# 2. 与显示器和图像一起工作

到目前为止，您应该对 micro:bit 的基础知识相当熟悉。您已经学会了如何设置开发环境，并使用在线 Python 编辑器和 Mu 编辑器编写简单的代码。

在本章中，您将了解 micro:bit 内置 LED 屏幕。您将看到如何在 micro:bit 显示器中打开和关闭 LED，以及如何控制 LED 的亮度。然后您将学习如何打开和关闭 LED 屏幕，以便使用与 LED 屏幕相关的 GPIO 引脚。之后，您将学习如何显示内置图像和图像列表，并创建自己的图像和图像列表。最后，您将了解如何使用内置图像列表和自己的图像列表创建动画。

## micro:bit 内置 LED 显示器

micro:bit 非常适合构建需要视觉输出的东西。您可以通过使用板子前面的内置 LED 显示器来实现这一点。内置显示器由 25 个红色 LED 组成，排列成 5x5 的网格。您可以使用这些 25 个 LED 显示文本、图像和动画，从而使您的项目更具交互性，并提供更丰富的用户体验。

您可以使用 x 和 y 坐标来指定网格中 LED 的位置。图 2-1 显示了与 LED 网格相关的列和行号。您可以沿着 x 轴读取列号（0 到 5），沿着 y 轴读取行号（0 到 5）。

![images/A454859_1_En_2_Fig1_HTML.jpg](img/A454859_1_En_2_Fig1_HTML.jpg)

图 2-1

内置 LED 显示器由列和行组成

可以使用相关的列号和行号来编写 LED 的地址。在创建代码时，您从 0 开始计数，因此五个 LED 的地址为 0、1、2、3 和 4。例如，图 2-2 显示了位于地址（3, 2）的显示器上的 LED，其中 3 是列号，2 是行号。

![images/A454859_1_En_2_Fig2_HTML.jpg](img/A454859_1_En_2_Fig2_HTML.jpg)

图 2-2

位于地址列 3 和行 2（3, 2）的 LED

### 打开和关闭 LED

本节从一个简单的示例开始，向您展示如何在 LED 屏幕中打开和关闭 LED。列表 2-1 中的代码闪烁地址为（3,2）的 LED。

```python
from microbit import *
while True:
    display.set_pixel(3, 2, 9) # 打开 LED
    sleep(1000) # 等待 1 秒
    display.set_pixel(3, 2, 0) # 关闭 LED
    sleep(1000) # 等待 1 秒
```

列表 2-1

打开和关闭 LED

`while True` 语句帮助您迭代其下方的代码块，作为一个无限循环。`display.set_pixel()` 函数允许您告诉 MicroPython LED 在 LED 屏幕中的位置，使用 x 和 y。第一个参数接受列号，第二个参数接受行号。第三个参数设置为 9 以打开 LED，设置为 0 以关闭 LED。您将在下一节了解 `display.set_pixel()` 函数的第三个参数。MicroPython 代码将打开 LED 一秒钟，关闭 LED 一秒钟。这个序列将不断进行，您可以看到一个闪烁效果。

注意

Python 使用缩进来标记代码块。您应该以相同的缩进量缩进代码块中的每一行。您可以使用键盘上的 Tab 键插入相同数量的缩进。

```
while True:
[TAB]display.set_pixel(3, 2, 9)
...
```

### 设置和获取 LED 的亮度

控制图像的亮度是图形和多媒体的关键因素。在 micro:bit 中，您可以通过 `display.set_pixel()` 函数的第三个参数设置或获取网格中任何 LED 的亮度级别。

#### 设置亮度

`display.set_pixel()` 函数的第三个参数接受一个介于 0-9 之间的 LED 亮度级别，其中 0 表示最小亮度（LED 关闭），9 表示最大亮度。

列表 2-2 中的代码将地址为 3 和 2 的 LED 的亮度级别设置为 5。

```python
from microbit import *
display.set_pixel(3,2,5) # 将亮度级别设置为 5
```

列表 2-2

设置 LED 亮度

#### 获取亮度

另一方面，`display.get_pixel()` 函数返回给定 LED 的亮度级别。列表 2-3 中的代码获取地址为 3 和 2 的 LED 的亮度级别。

```python
from microbit import *
display.set_pixel(3,2,5) # 首先将亮度级别设置为 5
pixel_brightness = display.get_pixel(3,2) # 然后获取当前亮度级别
display.scroll("亮度是: "+str(pixel_brightness))
```

列表 2-3

获取 LED 亮度

micro:bit 显示器将显示以下输出：

```
亮度是: 5
```

### 清除显示屏

`display.clear()` 函数允许您将所有 LED 的亮度设置为 0。当您想一次性关闭所有 LED 并清除显示屏时，这很有用。

列表 2-4 展示了清除显示屏、等待几秒钟，然后打开显示屏至全亮度的代码。

```python
from microbit import *
display.show('X')
sleep(5000) # 等待 5 秒
display.clear() # 将所有 LED 的亮度设置为 0
sleep(2000) # 等待 2 秒
for x in range(0, 5):
    for y in range(0, 5):
        sleep(100) # 慢慢执行代码，以便用户可以看到 LED 依次打开和关闭
        display.set_pixel(x,y,9) # 然后使用循环将所有 LED 的亮度设置为 9
```

列表 2-4

清除 LED 显示屏

`for` 命令可以用来创建循环，然后它会运行所需的代码 `n` 次数。

第一个 `for` 命令将创建一个循环并运行代码五次。次数可以通过 `range()` 函数定义。位于第一个 `for` 命令内部的第二个 `for` 命令将创建另一个循环并执行 `display.set_pixel()` 函数五次以打开 LED。亮度级别 9 用于将 LED 打开至全亮度。因此，这两个 `for` 循环将执行 `display.set_pixel()` 函数 25 次以打开每个 LED。

图 2-3 展示了执行两个循环的顺序。

![images/A454859_1_En_2_Fig3_HTML.jpg](img/A454859_1_En_2_Fig3_HTML.jpg)

图 2-3

执行两个 for 循环：x 和 y

### 打开和关闭显示屏

`display.off()` 函数关闭显示屏，并允许您使用与显示屏关联的 GPIO 引脚（3、4、6、7、9 和 10）进行其他用途。如图 2-4 所示，一些 GPIO 引脚连接到 LED 显示屏的行和/或列，因此如果您想使用它们，必须关闭显示屏。否则，它将不断切换引脚，您将看到意外的显示屏输出，具体取决于显示屏显示的内容。

![images/A454859_1_En_2_Fig4_HTML.jpg](img/A454859_1_En_2_Fig4_HTML.jpg)

图 2-4

GPIO 引脚 3、4、6、7、9 和 10 连接到 LED 屏幕

您可以通过发出 `display.on()` 函数来再次打开显示屏。这将使显示屏恢复到正常状态。您还可以使用 `display.is_on()` 函数获取显示屏的状态。如果显示屏打开，则返回 true；如果显示屏关闭，则返回 false。

列表 2-5 展示了关闭显示屏以进行 GPIO 模式，等待两秒钟，然后再次打开显示屏的代码。

```python
from microbit import *
display.scroll("关闭显示屏")
sleep(100)
display.off() # 关闭显示屏并进入 GPIO 模式
sleep(5000)
display.on() # 打开显示屏
if display.is_on():
    display.scroll("显示屏已打开")
```

列表 2-5

打开和关闭 LED 显示屏

### 使用内置图像

MicroPython 的 `Image` 类提供了 63 个内置图像，可以直接在您的代码中使用。列表 2-6 展示了您可以在 micro:bit 上使用的完整内置图像列表。

# 内置图像

```
Image.HEART
Image.HEART_SMALL
Image.HAPPY
Image.SMILE
Image.SAD
Image.CONFUSED
Image.ANGRY
Image.ASLEEP
Image.SURPRISED
Image.SILLY
Image.FABULOUS
Image.MEH
Image.YES
Image.NO
Image.CLOCK12, Image.CLOCK11, Image.CLOCK10, Image.CLOCK9, Image.CLOCK8, Image.CLOCK7, Image.CLOCK6, Image.CLOCK5, Image.CLOCK4, Image.CLOCK3, Image.CLOCK2, Image.CLOCK1
Image.ARROW_N, Image.ARROW_NE, Image.ARROW_E, Image.ARROW_SE, Image.ARROW_S, Image.ARROW_SW, Image.ARROW_W, Image.ARROW_NW
Image.TRIANGLE
Image.TRIANGLE_LEFT
Image.CHESSBOARD
Image.DIAMOND
Image.DIAMOND_SMALL
Image.SQUARE
Image.SQUARE_SMALL
Image.RABBIT
Image.COW
Image.MUSIC_CROTCHET
Image.MUSIC_QUAVER
Image.MUSIC_QUAVERS
Image.PITCHFORK
Image.XMAS
Image.PACMAN
Image.TARGET
Image.TSHIRT
Image.ROLLERSKATE
Image.DUCK
Image.HOUSE
Image.TORTOISE
Image.BUTTERFLY
Image.STICKFIGURE
Image.GHOST
Image.SWORD
Image.GIRAFFE
Image.SKULL
Image.UMBRELLA
Image.SNAKE
```

使用 MicroPython，任何图像都可以使用 `display.show()` 函数显示。`display.show()` 函数接受一个图像作为输入，并在 LED 屏幕上显示它。

列表 2-7 展示了在 micro:bit 显示屏上显示名为 `BUTTERFLY` 的内置图像的 MicroPython 代码。

```
from microbit import *
display.show(Image.BUTTERFLY)
```

现在，将此代码上传到 micro:bit 并运行，您应该会在 LED 网格上看到蝴蝶图像，如图 2-5 所示。

![images/A454859_1_En_2_Fig5_HTML.jpg](img/A454859_1_En_2_Fig5_HTML.jpg)

图 2-5 蝴蝶图像

作为练习，您可以修改代码以显示其他内置图像，并查看它们如何在网格上显示。

在下一节中，您将学习如何创建自定义图像。

## 创建您的自定义图像

MicroPython 的 `Image` 类允许您构建自己的图像。以下步骤指导您如何创建图像并将其转换为代码。

1.  从一个 5x5 网格开始，并根据您希望它如何发光来填充每个方块。

2.  要编码图像，使用以下规则读取网格上每行的每个方块：
    *   如果方块为空，则其值为 0。
    *   如果方块被填充，则其值为所需的亮度值，从 1 到 9。

在这个例子中，学习如何创建一个自定义图像，在 micro:bit 屏幕上显示鱼。

1.  在纸上画一个 5x5 网格，并填充每个方块，使其形成鱼的形状（见图 2-6）。

    ![images/A454859_1_En_2_Fig6_HTML.jpg](img/A454859_1_En_2_Fig6_HTML.jpg)

    图 2-6 创建鱼的形状

2.  使用以下规则对每个空方块进行编码 0（关闭）和每个填充方块进行编码 9（最大亮度级别），如图 2-7 所示。

    ![images/A454859_1_En_2_Fig7_HTML.jpg](img/A454859_1_En_2_Fig7_HTML.jpg)

    图 2-7 编码方块

3.  按照以下方式编写每行的编码值。

4.  将每个编码行放入代码格式。每个条目应以冒号结尾，除了最后一行，并且应放在双引号内，如下所示。

    ```
    "00900:""09909:""99999:""09909:""00900"
    ```

5.  命名图像（例如 `FISH`）并将编码行分配给它：

    ```
    FISH = Image ("00900:""09909:""99999:""09909:""00900")
    ```

6.  使用 `display.show()` 函数显示图像：

    ```
    display.show(FISH)
    ```

列表 2-8 展示了显示鱼图像及其最大亮度级别（9）的完整代码。

```
from microbit import *
FISH = Image("00900:"
"09909:"
"99999:"
"09909:"
"00900")
display.show(FISH)
```

您可以通过调整每个 LED 的亮度来创建图像上的不同阴影。图 2-8 展示了带有不同亮度级别的相同示例。

![images/A454859_1_En_2_Fig8_HTML.jpg](img/A454859_1_En_2_Fig8_HTML.jpg)

图 2-8 应用不同的亮度级别

该图像使用亮度级别 9 用于身体，7 用于鳍，5 用于尾巴以创建不同的阴影。亮度级别 0 用于通过关闭其他 LED 来创建背景。列表 2-9 展示了修改后的代码。

```
from microbit import *
FISH = Image("00700:"
"09905:"
"99955:"
"09905:"
"00700")
display.show(FISH)
```

## 列表和动画

MicroPython 图像库有两个预构建图像列表——`ALL_CLOCKS` 和 `ALL_ARROWS`。列表 2-10 和 2-11 展示了每个预构建图像列表中包含的图像列表。

```
Image.CLOCK12, Image.CLOCK11, Image.CLOCK10, Image.CLOCK9, Image.CLOCK8, Image.CLOCK7, Image.CLOCK6, Image.CLOCK5, Image.CLOCK4, Image.CLOCK3, Image.CLOCK2, Image.CLOCK1
```

```
Image.ARROW_N, Image.ARROW_NE, Image.ARROW_E, Image.ARROW_SE, Image.ARROW_S, Image.ARROW_SW, Image.ARROW_W, Image.ARROW_NW
```

`display.show()` 命令可以按顺序显示列表中的所有图像。列表 2-12 展示了显示和动画内置图像列表 `ALL_CLOCKS` 的完整代码。

```
from microbit import *
display.show(Image.ALL_CLOCKS, loop=True, delay=100)
```

`ALL_CLOCKS` 图像列表包含 12 个图像，可以用来显示从 1 到 12 每个小时。`loop = true` 使动画无限循环，而 `delay=100` 将减慢动画速度。

如果您愿意，可以显示图像列表中的选定图像，因为所有图像列表都是基于 0 索引。例如，`ALL_CLOCKS` 列表中的 12 个图像索引从 0 到 11，如下所示。

*   `CLOCK12`: 索引 0
*   `CLOCK1`: 索引 1
*   `CLOCK2`: 索引 2
*   `CLOCK3`: 索引 3
*   `CLOCK4`: 索引 4
*   `CLOCK5`: 索引 5
*   `CLOCK6`: 索引 6
*   `CLOCK7`: 索引 7
*   `CLOCK8`: 索引 8
*   `CLOCK9`: 索引 9
*   `CLOCK10`: 索引 10
*   `CLOCK11`: 索引 11

列表 2-13 展示了显示 `CLOCK6` 图像的代码，该图像位于 `ALL_CLOCKS` 列表中的索引 6。

```
from microbit import *
display.show(Image.ALL_CLOCKS[6]) # CLOCK6 的索引 6
```

列表 2-13 显示 CLOCK6 图像

列表 2-14 展示了使用图像索引 `/indices` 动画时钟的代码。

```
from microbit import *
for x in range(0,12):
    display.show(Image.ALL_CLOCKS[x])
    sleep(100)
```

列表 2-14 使用图像索引动画图像

列表 2-14 中的代码将显示每个 `CLOCK` 图像，从 12 小时到 11 小时（12, 1, 2, ..., 10, 11）。您可以按 `RESET` 按钮从开始处重新开始动画，或将 `while True` 语句添加到代码中。

您可以使用预构建图像创建自定义图像列表。例如，名为 `SPOOKY` 的列表包含三个预构建图像——`GHOST`、`SWORD` 和 `SKULL`。

```
spooky = [Image.GHOST, Image.SWORD, Image.SKULL]
```

您可以使用此列表简单地创建动画，如列表 2-15 所示。动画将无限循环，并显示每个图像一秒钟。

```
from microbit import *
spooky = [Image.GHOST, Image.SWORD, Image.SKULL]
display.show(spooky, loop=True, delay=1000)
```

列表 2-15 显示一个恐怖图像列表

您可以在图像之间添加延迟来安排图像的顺序，从而制作动画。列表 2-16 展示了在 micro:bit 上显示两个心形图像简单动画的代码。

```
from microbit import *
while True:
    display.show(Image.HEART)
    sleep(500)
    display.show(Image.HEART_SMALL)
    sleep(500)
```

列表 2-16 显示跳动的心

首先，`HEART` 图像将在屏幕上显示 500 毫秒。然后，`HEART_SMALL` 图像将在屏幕上显示 500 毫秒。`while True` 语句将不断重复这两个图像，从而创建闪烁效果。

列表 2-17 展示了显示带有 12 个单独 `CLOCK` 图像的动画时钟的代码。

```
from microbit import *
while True:
    display.show(Image.CLOCK12)
    sleep(100)
    display.show(Image.CLOCK1)
    sleep(100)
    display.show(Image.CLOCK2)
    sleep(100)
    display.show(Image.CLOCK3)
    sleep(100)
    display.show(Image.CLOCK4)
    sleep(100)
    display.show(Image.CLOCK5)
    sleep(100)
    display.show(Image.CLOCK6)
    sleep(100)
    display.show(Image.CLOCK7)
    sleep(100)
    display.show(Image.CLOCK8)
    sleep(100)
    display.show(Image.CLOCK9)
    sleep(100)
    display.show(Image.CLOCK10)
    sleep(100)
    display.show(Image.CLOCK11)
    sleep(100)
    display.show(Image.CLOCK12)
```

列表 2-17 使用单个图像显示时钟

在此代码中，使用 `display.show()` 函数和 `sleep()` 函数显示列表中的每个时钟图像 100 毫秒。`while True` 语句创建了一个连续循环，并使时钟的时针顺时针移动。

### 自定义动画

如果您有一系列自定义构建的图像，您可以在循环中显示它们，并基于自定义图像 `FISH` 生成简单的动画。让我们创建一系列图像，将鱼从右向左移动到 LED 显示屏上。图 2-9 展示了将鱼从初始位置向左移动的图像序列，这将模拟游泳效果。

![images/A454859_1_En_2_Fig9_HTML.jpg](img/A454859_1_En_2_Fig9_HTML.jpg)

图 2-9 动画鱼图像帧

列表 2-18 展示了创建动画所需的完整代码。

```
from microbit import *
FISH_1 = Image("00700:"
               "09905:"
               "99955:"
               "09905:"
               "00700")
FISH_2 = Image("07000:"
               "99050:"
               "99550:"
               "99050:"
               "07000")
FISH_3 = Image("70000:"
               "90500:"
               "95500:"
               "90500:"
               "70000")
FISH_4 = Image("00000:"
               "05000:"
               "55000:"
               "05000:"
               "00000")
FISH_5 = Image("00000:"
               "50000:"
               "50000:"
               "50000:"
               "00000")
FISH_6 = Image("00000:"
               "00000:"
               "00000:"
               "00000:"
               "00000")
ALL_FISH = [FISH_1, FISH_2, FISH_3, FISH_4, FISH_5, FISH_6]
display.show(ALL_FISH, loop=True, delay=250)
```

列表 2-18 创建一组自定义图像并动画它们

`ALL_FISH` 列表包含六个图像帧，可以用来模拟游泳效果。延迟设置为 250 毫秒以减慢动画速度。`loop=True` 语句使动画无限循环。

## 摘要

在本章中，您学习了如何使用图像和 LED 显示屏。您在 micro:bit LED 显示屏上显示了内置图像和自定义图像。然后，您基于预构建图像列表和自定义图像列表创建了动画。最后，您使用一组核心显示函数控制了 LED 显示屏。

下一章将解释如何使用按钮获取用户输入并控制程序的执行流程。