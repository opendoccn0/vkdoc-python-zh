# 22. 游戏项目：记忆

“记忆”游戏是第一个 GPIO 项目。电路板设置有两排：一排有四个 LED，另一排有四个按钮，如图 22-1 所示的成品板。

![../images/435550_2_En_22_Chapter/435550_2_En_22_Fig1_HTML.jpg](img/435550_2_En_22_Fig1_HTML.jpg)

图 22-1

建议的面包板布局：两排，一排有四个 LED，另一排有四个按钮

当 LED 上播放序列时，玩家通过按下 LED 下方一排对应的按钮来重复该序列。游戏开始时只播放一个 LED，但随着游戏进行，会增加到四个 LED。

## 布置面包板

我们将按照特定顺序搭建面包板：先排好 LED 灯行，再排好轻触开关行。每完成一行后，编写一个小脚本来测试元件并确保接线正确。

### 放置 LED 灯

按照图 22-1 所示布置 LED 灯和轻触开关。LED 灯应排列整齐，使较长的引脚（阳极）位于右侧。这并非出于技术原因，而是为了保持设计一致性，并确保导线能插入电路板上正确的孔位。图 22-2 展示了 LED 灯应如何连接。

![../images/435550_2_En_22_Chapter/435550_2_En_22_Fig2_HTML.jpg](img/435550_2_En_22_Fig2_HTML.jpg)

图 22-2

GPIO 引脚与对应 LED 灯的连接

每个阴极（较短的引脚）通过一个 330Ω电阻连接到接地引脚 31。阳极（较长的引脚）则按照图示连接到特定的 GPIO 引脚编号。为了简化电路搭建，我放置了一个小型跳线——如图 22-3 所示——从引脚 31（接地）连接到面包板的负极导轨。这样，将电阻连接到引脚 31 就相当于将电阻连接到负极导轨。

![../images/435550_2_En_22_Chapter/435550_2_En_22_Fig3_HTML.jpg](img/435550_2_En_22_Fig3_HTML.jpg)

图 22-3

将接地引脚 31 连接到负极导轨可使电阻连接更简便

请注意，在较高的盒子中，面包板上只有三个裸露的孔与引脚 31（接地）相连。通过将负极导轨与引脚 31 连接，我们实际上拥有了大约 50 个相连的孔，具体数量取决于面包板的大小。

如图 22-3 所示，较浅颜色的导线连接到引脚 23、12、16 和 21。

## 测试电路

为了测试电路，我们将编写一个简单的 Python 脚本，按顺序点亮和熄灭 LED 灯。在‘pygamebook’文件夹内的‘projects’文件夹中创建一个名为‘memory’的新文件夹。在此文件夹内创建一个名为‘ledtest.py’的新 Python 脚本。这是一个非常简短的程序，它会依次点亮每个 LED 灯半秒钟，然后切换到下一个。

```python
from gpiozero import LED
from time import sleep
```

导入 `gpiozero` 库以访问 `LED` 类。导入 `time` 库以使用 `sleep` 函数。

```python
leds = [ LED(23), LED(12), LED(16), LED(21) ]
```

创建一个 `LED` 对象数组。请注意，这些数字的顺序与 LED 灯从左到右出现的顺序一致。

```python
while True:
    for led in leds:
        led.on()
        sleep(0.5)
        led.off()
```

该循环将使程序持续运行，循环遍历所有灯，依次将它们点亮然后熄灭。保存并运行程序。要退出程序，请按 `Ctrl+C`。

如果出现任何问题，请检查接线以及连接到 LED 灯的引脚。

### 放置轻触开关

按钮（或称轻触开关）放置在电路板上，并按照图 22-4 所示的（简化）示意图连接到 GPIO 引脚和接地。

![../images/435550_2_En_22_Chapter/435550_2_En_22_Fig4_HTML.jpg](img/435550_2_En_22_Fig4_HTML.jpg)

图 22-4

轻触开关与 GPIO 引脚和接地的连接

连接到引脚 31（接地）的导线，可以通过将导线从开关连接到负极导轨来实现，就像我们之前为 LED 灯所做的那样。

### 测试按钮电路

对于此测试，我们将编写一个脚本，当按下开关时点亮相应的 LED 灯。从逻辑角度来看，GPIO 4 上的按钮将点亮连接到 GPIO 23 的 LED 灯，GPIO 17 上的按钮将点亮连接到 GPIO 12 的 LED 灯，以此类推。

我们的程序将使用 `LED` 和 `Button` 类的元组。

在‘memory’文件夹内创建一个名为‘buttontest.py’的新脚本，并输入以下代码：

```python
from gpiozero import LED, Button
from time import sleep
```

程序的导入部分。`gpiozero` 用于 `LED` 和 `Button` 类，`time` 用于 `sleep` 函数。

```python
pair1 = (LED(23), Button(4))
pair2 = (LED(12), Button(17))
pair3 = (LED(16), Button(22))
pair4 = (LED(21), Button(6))
```

这些配对将每个 LED 灯与一个对应的按钮匹配。元组的第零个元素是 LED 灯，第一个元素是按钮。请记住：我们可以使用整数索引值来访问元组的部分。

```python
pairs = [ pair1, pair2, pair3, pair4 ]
```

为了使程序简短，我们将使用一个包含这些配对的列表，并对其进行循环。

```python
while True:
    for pair in pairs:
        if pair[1].is_pressed:
            pair[0].on()
        else:
            pair[0].off()
```

该循环在我们测试按钮时保持程序运行。列表中的每个配对都会被循环遍历。测试按钮的 `is_pressed` 属性，如果按钮被按下，则点亮相应的 LED 灯。否则，熄灭 LED 灯。

保存程序并运行。依次按下并按住每个开关。相应的 LED 灯应会点亮。如果没有，请检查接线并重试。

电路的完整接线如图 22-5 所示。

![../images/435550_2_En_22_Chapter/435550_2_En_22_Fig5_HTML.jpg](img/435550_2_En_22_Fig5_HTML.jpg)

图 22-5

游戏完整接线图，显示所有连接

现在我们已经搭建并测试了电路，可以开始制作游戏了。

## 记忆游戏

程序的基本算法如下：

*   以随机顺序依次选择一盏、两盏、三盏、四盏 LED 灯
*   播放 LED 灯的序列
*   等待玩家按顺序输入该序列
*   显示祝贺/遗憾消息（在控制台中）
*   继续下一个序列

在‘memory’文件夹内启动一个名为‘buttonled.py’的新 Python 脚本文件。这将包含我们项目的两个辅助类。第一个辅助类是一个 LED/按钮聚合类，第二个是此类实例的集合，用于处理随机序列的选择。

### `ButtonLED` 和 `ButtonLEDCollection` 类

输入以下代码：

```python
from gpiozero import LED, Button
import random
```

`ButtonLED` 和 `ButtonLEDCollection` 类的导入语句。导入 `gpiozero` 是为了使用 `LED` 和 `Button` 类，导入 `random` 是因为我们需要随机打乱 LED 列表，使每次游戏时序列都不同。

```python
class ButtonLED(object):
    def __init__(self, ledPin, buttonPin):
        self.led = LED(ledPin)
        self.button = Button(buttonPin)
```

构造函数接收两个参数：连接到 LED 的 GPIO 引脚编号和连接到轻触开关的 GPIO 引脚编号。

```python
    def on(self):
        self.led.on()
```

点亮 LED。

```python
    def off(self):
        self.led.off()
```

熄灭 LED。

```python
    def wait(self, timeout):
        self.button.wait_for_press(timeout)
        return self.button.is_pressed
```

`wait()` 方法将等待，暂停程序执行，直到按钮被按下。如果在 `timeout` 值（以秒为单位）之后按钮仍未按下，则程序将继续执行。按钮的当前按下状态将返回给调用者。主程序将使用此方法来判断玩家是否按正确顺序按下了按钮。

```
class ButtonLEDCollection(object):
    def __init__(self):
        led1 = ButtonLED(23, 4)
        led2 = ButtonLED(12, 17)
        led3 = ButtonLED(16, 22)
        led4 = ButtonLED(21, 6)
        self.items = [ led1, led2, led3, led4 ]
```

构造函数创建 `ButtonLED` 对象，并将它们添加到一个名为 `items` 的内部列表中。

```
def pick(self, count):
    leds = self.items
    random.shuffle(leds)
    picked = []
    for n in range(0, count):
        picked.append(leds[n])
    return picked
```

`pick()` 方法打乱 LED 的顺序，并选择前 `count` 个元素。假设初始序列指向 GPIO 引脚 6、7、8 和 9。打乱后可能变成 7、6、9 和 8。选择前三个将返回 7、6 和 9，即第二个、第一个和第四个 LED。此方法是创建记忆游戏随机 LED 序列的核心。

```
def waitForClick(self):
    isPressed = False
    while not isPressed:
        for led in self.items:
            isPressed = isPressed or led.button.is_pressed
```

此方法等待玩家按下任意一个轻触开关。这是一个阻塞调用，在按下按钮之前程序无法继续执行。

```
if __name__=='__main__':
    from time import sleep
    collection = ButtonLEDCollection()
    leds = collection.pick(4)
    for led in leds:
        led.on()
        sleep(1)
        led.off()
```

为了测试这些类并确保一切正常，我们创建了一个小的测试桩。它创建了一个 `ButtonLEDCollection` 类的实例，挑选四个 LED，并逐个点亮和熄灭它们。保存并运行脚本。如果你没有看到四个 LED 以随机顺序闪烁，则应检查程序和接线，确保所有连接和代码都正确无误。在继续主程序之前，请务必完成此步骤。

### 主程序

主程序是一个名为 `memorygame.py` 的新文件。创建这个新文件并输入以下代码：

```
#!/usr/bin/python3
import sys
from time import sleep
from buttonled import ButtonLEDCollection
```

游戏的导入语句包括上一部分创建的 `buttonled.py` 文件。这里只导入了两个类，我们本可以使用 `*`，但我选择在此实例中显式命名 `ButtonLEDCollection`，因为它是唯一需要的类。

```
collection = ButtonLEDCollection()
```

创建一个 `ButtonLEDCollection` 类的实例。

```
print ("Welcome to the Game of Memory!")
print ("A sequence of LEDs will flash, ")
print ("you will be asked to repeat the")
print ("pattern. Press any button to start")
```

向玩家显示欢迎信息。尽管大部分操作发生在面包板上，但在控制台上显示一些信息会有所帮助。

```
collection.waitForClick()
```

等待玩家按下任意一个轻触开关。

```
for n in range(1, 5):
```

请记住，虽然 `range` 的值是从 1 到 n，但实际值是从 1 到 n-1，这意味着此循环将遍历数字 1 到 4。

```
leds = collection.pick(n)
print ("Remember this sequence")
for led in leds:
    led.on()
    sleep(1)
    led.off()
```

挑选一个随机的 LED 序列。闪烁该序列并告诉玩家他们需要记住这个序列。

```
print("Your turn!")
for led in leds:
    if led.wait(1):
        led.on()
        sleep(0.5)
        led.off()
    else:
        print ("Missed! Game Over!")
        sys.exit()
```

现在轮到玩家了。再次遍历 `led` 对象——请记住，这些是 LED/按钮的聚合对象——并测试按钮。如果在给定的 1 秒时间内按下了按钮，则选择下一个 `led` 对象。否则，游戏结束。

```
print ("Congratulations!")
```

如果玩家正确记住了所有四个序列，则显示祝贺信息。保存文件。

通过输入以下命令运行程序：

```
$ python3 memorygame.py
```

或者，更改脚本的执行模式并自行运行：

```
$ chmod +x memorygame.py
$ ./memorygame.py
```

游戏将开始，你将依次看到包含一个、两个、三个，最后四个随机 LED 的序列。祝你好运！

## buttonled.py 完整代码

此处提供了 `buttonled.py` 的完整代码，以帮助你调试可能遇到的任何问题：

```
from gpiozero import LED, Button
import random

class ButtonLED(object):
    def __init__(self, ledPin, buttonPin):
        self.led = LED(ledPin)
        self.button = Button(buttonPin)
    def on(self):
        self.led.on()
    def off(self):
        self.led.off()
    def wait(self, timeout):
        self.button.wait_for_press(timeout)
        return self.button.is_pressed

class ButtonLEDCollection(object):
    def __init__(self):
        led1 = ButtonLED(23, 4)
        led2 = ButtonLED(12, 17)
        led3 = ButtonLED(16, 22)
        led4 = ButtonLED(21, 6)
        self.items = [ led1, led2, led3, led4 ]
    def pick(self, count):
        leds = self.items
        random.shuffle(leds)
        picked = []
        for n in range(0, count):
            picked.append(leds[n])
        return picked
    def waitForClick(self):
        isPressed = False
        while not isPressed:
            for led in self.items:
                isPressed = isPressed or led.button.is_pressed

if __name__=='__main__':
    from time import sleep
    collection = ButtonLEDCollection()
    leds = collection.pick(4)
    for led in leds:
        led.on()
        sleep(1)
        led.off()
```

## memorygame.py 完整代码

此处提供了 `memorygame.py` 的完整代码，以帮助你调试可能遇到的任何问题：

```
#!/usr/bin/python3
import sys
from time import sleep
from buttonled import ButtonLED, ButtonLEDCollection
collection = ButtonLEDCollection()
print ("Welcome to the Game of Memory!")
print ("A sequence of LEDs will flash, ")
print ("you will be asked to repeat the")
print ("pattern. Press any button to start")
collection.waitForClick()
for n in range(1, 5):
    leds = collection.pick(n)
    print ("Remember this sequence")
    for led in leds:
        led.on()
        sleep(1)
        led.off()
    print("Your turn!")
    for led in leds:
        if led.wait(1):
            led.on()
            sleep(0.5)
            led.off()
        else:
            print ("Missed! Game Over!")
            sys.exit()
    print ("Congratulations!")
```

## 结论

这是一个有趣的小游戏，旨在让你熟悉使用树莓派和 Python 编写硬件游戏。`gpiozero` 库使得访问 GPIO 引脚变得非常容易。

我始终建议为你的电路创建测试程序，以证明它们能正常工作，然后再着手编写实际的游戏。事实上，编写测试非常重要，你编写的测试越多，就越能证明你的程序将实现其预期目标。

为了增强记忆游戏，你可以添加一个专用的开始按钮来启动序列，而不是使用四个游戏按钮。此外，你可以让玩家选择他们的技能水平。传递给 `wait()` 方法的超时值可以更改：简单模式为 1.5 秒，普通模式为 1 秒，困难模式为 0.5 秒。