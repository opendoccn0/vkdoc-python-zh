# 5. 使用加速度计和指南针

micro:bit 板内置加速度计和指南针，允许您构建响应地球加速度和磁场的应用程序。

在本章中，您将学习如何读取内置的加速度计和指南针（磁力计）以使用 MicroPython 构建应用程序。

## 加速度计

micro:bit 有一个板载的 NXP/Freescale MMA8652 芯片（见图 5-1），这是一个三轴加速度计，可以用来测量加速度。加速度计内部连接到 micro:bit 的 I2C 总线。

![images/A454859_1_En_5_Fig1_HTML.jpg](img/A454859_1_En_5_Fig1_HTML.jpg)

图 5-1 micro:bit 加速度计

### 加速器读取

加速度计测量沿三个轴的加速度或运动（见图 5-2）：x 轴和 y 轴（水平面），以及 z 轴（垂直面），它相对于自由落体运动的经验。这通常被称为 g 力。使用 micro:bit 的加速度计，您将获得 mG（毫 G）的加速度值。

1000mG = 1G

![images/A454859_1_En_5_Fig2_HTML.jpg](img/A454859_1_En_5_Fig2_HTML.jpg)

图 5-2 加速度计的三个轴（图片来源：micro:bit 基金会）

当您将 micro:bit 板放置在地球表面时，它将测量由于地球重力产生的加速度，向上为 g ≈ 9.81 m/s²。micro:bit 加速度计可以测量 +2g 和 -2g 之间的加速度。这个范围适用于广泛的用途。

列表 5-1 展示了获取沿三个轴的值的 MicroPython 代码。

```python
from microbit import *
while True:
    x = accelerometer.get_x()
    y = accelerometer.get_y()
    z = accelerometer.get_z()
    print("x, y, z:", x, y, z)
    sleep(500)
```

将此代码输入 Mu 编辑器，然后单击 Repl 按钮，再单击 Flash 按钮将代码上传到 micro:bit。将 micro:bit 板平放，LED 在最高角，不要拔掉 USB 线。

您将得到类似于图 5-3 所示的输出。

![images/A454859_1_En_5_Fig3_HTML.jpg](img/A454859_1_En_5_Fig3_HTML.jpg)

图 5-3 x、y 和 z 平面的加速度计读取

您可以看到 x 和 y 轴的加速度值接近 0，而 z 轴的加速度值接近 1024。如果您沿 x 轴缓慢倾斜 micro:bit，您可以将其值改变为接近 0。值 0 表示您的 micro:bit 板处于水平状态。电子水平仪中也使用了类似的技术来检测 x 和 y 轴的水平状态。

您可以使用 `accelerometer.get_values()` 函数实现相同的结果。它以三个整数的元组形式输出 x、y 和 z 轴的加速度值。

注意：元组是 Python 不变对象的序列。元组的行为就像列表一样，但一旦分配了元组的元素，就不能更改。元组使用括号来包含对象。您还可以在元组中存储不同类型的对象。

`tuple = ([1,2], (3,4), "micropython", 2017)`

列表 5-2 展示了读取沿三个轴的加速度值的相同代码实现。

```python
from microbit import *
while True:
    result = accelerometer.get_values()
    print("Values:", result)
    sleep(500)
```

图 5-4 显示了当您将 micro:bit 平放，LED 在顶部时的输出。

![images/A454859_1_En_5_Fig4_HTML.jpg](img/A454859_1_En_5_Fig4_HTML.jpg)

图 5-4 沿三个轴读取加速度

### 构建水平仪

水平仪、气泡水平仪或简单地称为水平仪，是一种用于指示表面是否沿 x 轴水平的仪器。不同的水平仪可能被木匠、石匠、砖匠、其他建筑行业工人、测量员、机床工和其他金属工人以及在某些摄影或视频工作中使用。

列表 5-3 展示了如何编写简单水平仪的示例代码。

```python
from microbit import *
while True:
    val = accelerometer.get_x()
    if val > 0:
        display.show(Image.ARROW_W)
    elif val < 0:
        display.show(Image.ARROW_E)
    else:
        display.show(Image.YES)
```

当它检测到水平仪时，此代码将显示 `YES` 图像（勾号）。否则，它将显示左箭头或右箭头，您可以倾斜 micro:bit 以获得水平仪。

### 计算总加速度

总加速度可以使用勾股定理计算，如下所示。该公式使用 x 轴和 y 轴的加速度来计算总加速度。

![ $$ acceleration=\sqrt{x²+{y}²} $$ ](img/A454859_1_En_5_Chapter_Equa.gif)

如果您想的话，您还可以使用 x、y 和 z 轴的加速度来计算总加速度。

![ $$ acceleration=\sqrt{x²+{y}²+{z}²} $$ ](img/A454859_1_En_5_Chapter_Equb.gif)

列表 5-4 展示了使用所有三个轴的加速度值计算总加速度（毫 G）的 MicroPython 代码。

```python
from microbit import *
import math
while True:
    x = accelerometer.get_x()
    y = accelerometer.get_y()
    z = accelerometer.get_z()
    acceleration = math.sqrt(x**2 + y**2 + z**2)
    print("acceleration", acceleration)
    sleep(500)
```

图 5-5 显示了移动 micro:bit 板时的总加速度。

![images/A454859_1_En_5_Fig5_HTML.jpg](img/A454859_1_En_5_Fig5_HTML.jpg)

图 5-5 总加速度

### 手势检测

micro:bit 的内置加速度计还可以用于创建基于手势的交互式应用程序。以下手势由 micro:bit 识别。

*   向上
*   向下
*   向左
*   向右
*   面朝上
*   面朝下
*   自由落体
*   摇晃

图 5-6 显示了如何通过手持 micro:bit 来执行这些手势。

![images/A454859_1_En_5_Fig6_HTML.jpg](img/A454859_1_En_5_Fig6_HTML.jpg)

图 5-6 使用 micro:bit 执行手势（例如，向上）

除了这些基本手势外，您还可以使用 micro:bit 检测一些与重力相关的先进手势。它们是：

*   2G
*   4G
*   8G

### 检测当前手势

MicroPython 提供了一些有用的函数，您可以使用加速度计与手势检测一起工作。

列表 5-5 展示了如何使用 MicroPython 通过 micro:bit 检测当前手势的简单示例。

```python
from microbit import *
last_gesture = ""
while True:
    current_gesture = accelerometer.current_gesture()
    sleep(100)
    if current_gesture is not last_gesture:
        last_gesture = current_gesture
        print('>{g:s}<'.format(g=current_gesture))
```

在 Mu 编辑器中输入代码，然后将其闪存到 micro:bit 并通过 REPL 运行。当您用手握住 micro:bit 进行手势时，终端窗口将打印检测到的手势名称，如图 5-7 所示。您最后执行的手势可以在列表的末尾找到。

![images/A454859_1_En_5_Fig7_HTML.jpg](img/A454859_1_En_5_Fig7_HTML.jpg)

图 5-7 输出显示当前手势

`accelerometer.current_gesture()` 函数返回当前手势的名称作为字符串。列表 5-6 列出了您可以使用 MicroPython 使用的每个手势的有效名称。当您执行新的手势时，`accelerometer.current_gesture()` 函数将此值存储在 `current_gesture` 中。如果 `last_gesture` 不同，则将其更新为此新值，并在 REPL 屏幕上打印手势名称。

```
up
down
left
right
face up
face down
freefall
shake
3g
6g
8g
```

列表 5-7 展示了用于检测“向上”手势的 MicroPython 代码。如果它检测到“向上”手势，则 LED 屏幕将显示“HAPPY”图像；否则，将显示“ANGRY”图像。`accelerometer.current_gesture()` 函数返回您执行的手势名称。然后它将返回的手势名称与“向上”字符串进行比较。如果两者相等，则 LED 屏幕将显示“HAPPY”面容；否则，屏幕将显示“SAD”图像。

```
from microbit import *
while True:
    gesture = accelerometer.current_gesture()
    if gesture == "face up":
        display.show(Image.HAPPY)
    else:
        display.show(Image.ANGRY)
```

此代码可以使用 `accelerometer.is_gesture(name)` 函数重写以实现相同的应用，如列表 5-8 所示。

```
from microbit import *
while True:
    if accelerometer.is_gesture("face up"):
        display.show(Image.HAPPY)
    else:
        display.show(Image.ANGRY)
```

`accelerometer.is_gesture(name)` 函数如果给定的手势当前处于活动状态，则返回 true；否则，返回 false。

如果您想在用户完成后获取手势，可以使用 `accelerometer.was_gesture(name)`。列表 5-9 展示了获取先前手势的示例代码。

```
from microbit import *
while True:
    display.show('8')
    if accelerometer.was_gesture('shake'):
        display.clear()
        sleep(1000)
        display.scroll("shaked")
        sleep(10)
```

### 获取手势历史记录

您可以使用 `accelerometer.get_gestures()` 函数获取手势历史记录，如列表 5-10 所示。它返回一个包含手势历史记录的元组。最近的动作手势在元组中列在最后。

```
from microbit import *
gestList = []
while True:
    gestures = accelerometer.get_gestures()
    print(len(gestures))
    if len(gestures) == 1:
        gestList.append(gestures[0])
        sleep(500)
        print("History: "+str(gestList))
```

使用 Mu 编辑器，输入并闪存此代码到 micro:bit。然后打开 REPL 交互式外壳，用手握住 micro:bit 执行一些手势。您将获得图 5-8 所示的输出。

![images/A454859_1_En_5_Fig8_HTML.jpg](img/A454859_1_En_5_Fig8_HTML.jpg)

图 5-8 手势历史记录

注意：`get_gestures()` 方法可能存在错误，您可能无法在程序中获得预期的输出。当您使用列表 5-10 中的代码启动 REPL 会话时，Mu 编辑器有时可能看起来冻结或无响应。

## 罗盘

Micro:bit 配备了基于 NXP/Freescale MAG3110 的内置罗盘，它是一个三轴磁力计传感器，可以通过 I2C 总线访问。罗盘还可以作为金属探测器。图 5-9 显示了 NXP/Freescale MAG3110 芯片，您将在 micro:bit 板的背面看到它。

![images/A454859_1_En_5_Fig9_HTML.jpg](img/A454859_1_En_5_Fig9_HTML.jpg)

图 5-9 micro:bit 罗盘

### 校准罗盘

在使用罗盘之前，您应该校准它以确保正确的读取。每次在新的位置使用罗盘时进行校准也是明智的。

在某些情况下，当需要校准罗盘时，micro:bit 将自动提示用户进行校准。但是，也可以使用 `compass.calibrate()` 函数手动启动校准序列。

要校准罗盘，请将 micro:bit 旋转，直到在显示屏的外边缘绘制一个像素圆圈。

图 5-10 显示了校准 micro:bit 罗盘的过程。成功校准罗盘后，micro:bit 显示屏将显示一个笑脸在 LED 显示屏上。

![images/A454859_1_En_5_Fig10_HTML.jpg](img/A454859_1_En_5_Fig10_HTML.jpg)

图 5-10 校准 micro:bit 罗盘

### 读取罗盘值

当您想使用 micro:bit 罗盘确定方向时，您只需测量 x 和 y 轴上的磁场强度。图 5-11 显示了您可以使用以获取磁场强度的三个轴——x、y 和 z。

![images/A454859_1_En_5_Fig11_HTML.jpg](img/A454859_1_En_5_Fig11_HTML.jpg)

图 5-11 罗盘读取三个轴

列表 5-11 展示了用于读取 x 和 y 轴上磁场强度的示例代码。`compass.get_y()` 和 `compass.get_x()` 函数返回 x 和 y 轴上的磁场强度。

```
from microbit import *
compass.calibrate()
while True:
    x = compass.get_x()
    y = compass.get_y()
    print("x reading: ", x, ", y reading: ", y)
    sleep(500)
```

图 5-12 显示了使用 Mu 运行此代码时的输出。如您所见，更强的磁场用更大的值表示。

![images/A454859_1_En_5_Fig12_HTML.jpg](img/A454859_1_En_5_Fig12_HTML.jpg)

图 5-12 x 和 y 轴上的磁场

### 获取指南针方向

指南针方向表示从北开始，顺时针方向的角度，以度数表示，范围从 0 到 360 度。北设置为 0 度。例如，指南针方向 45 度表示西方方向。

micro:bit 指南针的 x 和 y 轴的磁场可以用来通过以下公式计算指南针方向值。

1.  首先，使用 `math.atan2()` 函数计算 x 和 y 值的反正切。你将得到以弧度为单位的结果。

    ```
    反正切 = math.atan2(y,x)
    ```

2.  然后，通过乘以 180 除以π将弧度转换为度。

    ```
    度数（指南针方向）= math.atan2(y,x) * 180 / math.pi
    ```

列表 5-12 展示了可以用来使用 x 和 y 值计算指南针方向的示例代码。相同的代码可以在 [`http://microbit-challenges.readthedocs.io/en/latest/tutorials/compass.html`](http://microbit-challenges.readthedocs.io/en/latest/tutorials/compass.html) 找到，并被本书用来演示输出。

```
import math
from microbit import *
compass.calibrate()
while True:
    x = compass.get_x()
    y = compass.get_y()
    angle = math.atan2(y,x) * 180 / math.pi
    print("x", x, " y", y)
    print("方向: ", angle)
    sleep(500)
```

图 5-13 展示了此代码的输出。它显示了 x 和 y 轴的磁场，以及计算出的指南针方向（方向）的度数。

![images/A454859_1_En_5_Fig13_HTML.jpg](img/A454859_1_En_5_Fig13_HTML.jpg)

图 5-13 x 和 y 轴以及指南针方向的输出

然而，使用 MicroPython，你可以使用 `compass.heading()` 函数轻松地获取从 0 到 360 度的指南针方向。

注意：当指南针需要校准时，`compass.heading()` 函数返回 `-1004`。

列表 5-13 展示了可以用来读取指南针方向的简单代码。

```
from microbit import *
compass.calibrate()
while True:
    heading = compass.heading()
    print("heading: ", heading)
    sleep(500)
```

图 5-14 展示了当使用 `Mu` 运行列表 5-13 时的输出。它显示了以度为单位的指南针方向值。

![images/A454859_1_En_5_Fig14_HTML.jpg](img/A454859_1_En_5_Fig14_HTML.jpg)

图 5-14

以度为单位的指南针方向值

你可以修改此代码以在 `micro:bit` 显示屏上显示指向北方的方位。列表 5-14 展示了可以用来使用 `ALL_CLOCKS` 图像列表显示指南针方向的示例 `micro:bit` 代码。

```python
from microbit import *
compass.calibrate()
while True:
    sleep(100)
    needle = ((15 - compass.heading()) // 30) % 12
    display.show(Image.ALL_CLOCKS[needle])
```

此代码在 `micro:bit` 显示屏上显示指南针方向（见图 5-15），并在你旋转 `micro:bit` 板时更新它。

![images/A454859_1_En_5_Fig15_HTML.jpg](img/A454859_1_En_5_Fig15_HTML.jpg)

图 5-15

指向西南方的指南针方向

## 摘要

在本章中，你使用 `micro:bit` 加速度计和指南针构建了几个应用程序。手势检测是 `MicroPython` 最有趣的功能之一，与加速度计结合使用。

在下一章中，你将学习如何连接扬声器并使用 `micro:bit` 的音乐库编写应用程序来制作旋律。