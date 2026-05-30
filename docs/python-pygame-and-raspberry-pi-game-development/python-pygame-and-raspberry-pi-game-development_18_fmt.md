# 18. 音频

音频是制作游戏的重要组成部分。你可以拥有世界上最棒的视觉效果、最出色的机制，但总感觉少了点什么——那就是音频！在本章中，我们将探讨如何播放一次性音效（如爆炸声或特效音）以及音乐。

声音通过 PyGame 内置的混音器对象播放。与 PyGame 类似，使用前必须先初始化声音混音器。

```
pygame.mixer.init()
```

同样，当你停止使用声音混音器时，应通过调用 `quit` 方法优雅地关闭它：

```
pygame.mixer.quit()
```

你可以通过调用 `get_busy()` 方法来检查混音器是否正在播放声音：

```
pygame.mixer.get_busy()
```

该方法会返回布尔值 `True` 或 `False`，以指示混音器是否仍在工作。我们将在两个示例程序中使用它来保持程序运行。

`Sound` 类的 `init()` 方法接受一个参数，通常只是磁盘上声音文件的路径。你也可以传入缓冲区等其他内容，但我们只传入声音文件的路径。

```
shootSound = pygame.mixer.Sound('playershoot.wav')
```

与其他类一样，调用构造函数（即 `init()` 方法）会返回一个类的实例。`Sound` 类只能加载 Ogg Vorbis 或 WAV 文件。Ogg 文件是压缩格式，因此更适合空间要求紧张的机器。

## 播放声音

在 `pygamebook` 文件夹内创建一个名为 `ch18` 的新文件夹。在该文件夹中创建一个名为 `testsound.py` 的新 Python 脚本文件。输入以下代码并运行以播放声音。`playershoot.wav` 文件可在网站（[`http://sloankelly.net`](http://sloankelly.net)）的资源部分找到。如果你不想下载该文件，也可以使用自己的文件。

```
import pygame, os, sys
from pygame.locals import *
```

导入常用模块。

```
pygame.mixer.init()
```

初始化声音混音器。

```
shootSound = pygame.mixer.Sound('playershoot.wav')
```

加载 `playershoot.wav` 声音文件并将其命名为 `shootSound`。

```
shootSound.play()
```

通过调用 `play()` 方法播放声音。

```
while pygame.mixer.get_busy():
    pass
```

这是一个虚拟的 `while` 语句，用于在声音播放期间保持程序运行。还记得 `pass` 关键字吗？它类似于 Python 中不执行任何操作的空语句。你可以用它来为函数创建桩代码，或者像本例中这样创建空的 `while` 循环。

```
pygame.mixer.quit()
```

完成音频处理后，务必退出混音器。保存并运行程序，你将听到一声“pew！”的响声，然后程序关闭。这是一个一次性音效的示例。这是游戏音频的一部分。第二部分是音乐，我们接下来将介绍。

## 播放、暂停和调节音量

声音对象允许你更改音乐播放的音量。混音器还可以执行平滑的淡出效果。以下程序将开始播放一段音乐，并允许玩家控制音量，同时可以播放/暂停音乐。播放完毕后，音乐将淡出，程序停止。

在本节中，我们将介绍：

*   `pygame.mixer.fadeout()`

*   `pygame.mixer.pause()`

*   `pygame.mixer.unpause()`

*   `Sound.set_volume()`

在 `ch18` 文件夹内创建一个名为 `playsong.py` 的新 Python 脚本，并添加以下代码。像往常一样，我会边讲解边进行：

```
import pygame
from pygame.locals import *
```

PyGame 运行所需的导入。

```
class Print:
    def __init__(self):
        self.font = pygame.font.Font(None, 32)
    def draw(self, surface, msg, position):
        obj = self.font.render(msg, True, (255, 255, 255))
        surface.blit(obj, position)
```

这是一个小型辅助类，用于在主代码中更轻松地打印文本。它创建了一个 `Font` 实例，`draw()` 方法将给定文本渲染到一个表面，然后该表面被 blit 到给定的表面上。

```
pygame.init()
pygame.mixer.init()
```

初始化 PyGame 和声音混音器。

```
fpsClock = pygame.time.Clock()
surface = pygame.display.set_mode((640, 480))
out = Print()
```

创建时钟、主绘图表面和 `Print` 对象的实例。显示窗口为 640×480 像素，因为本项目不需要显示太多信息。

```
song = pygame.mixer.Sound('bensound-theelevatorbossanova.ogg')
song.play(-1)
```

将歌曲加载到内存中并立即播放。注意，`play()` 方法传入的参数为 –1，这意味着它将不断重复播放，直到被告知停止。

```
running = True
paused = False
fading = False
volume = 1
```

这些控制变量依次为：

*   在音乐播放期间保持程序运行

*   音乐是否暂停

*   音乐是否正在淡出

*   音乐音量

进入主循环：

```
while running:
    for event in pygame.event.get():
        if event.type == QUIT:
            pygame.mixer.fadeout(1000)
```

主循环通过检查 `running` 变量来保持运行。如果该变量包含 `True`，程序将不断循环并执行循环体。循环体的第一部分是 `for` 循环，用于确定游戏应处于何种状态。第一个检查（如上所示）是查看玩家是否退出了游戏（即他们点击了窗口上的 X 按钮）。如果是，我们指示混音器在 1000 毫秒（即 1 秒）内淡出音乐。

```
        elif event.type == KEYDOWN:
```

下一个检查是查看玩家是否按下了某个键。如果是，我们希望做出响应：空格键用于暂停/取消暂停音乐，[ 和 ] 键分别用于降低和增加音量，退出键（ESC）用于退出游戏。

```
            if event.key == pygame.K_SPACE:
                paused = not paused
                if paused:
                    pygame.mixer.pause()
                else:
                    pygame.mixer.unpause()
```

如果玩家按下空格键，`paused` 变量被设置为其当前值的相反值。这意味着如果它是 `True`，将被设置为 `False`，反之亦然。然后对混音器对象调用相应的方法来暂停/取消暂停音乐。

```
            elif event.key == pygame.K_ESCAPE and not fading:
                fading = True
                pygame.mixer.fadeout(1000)
```

如果玩家按下了退出键且游戏未在淡出音乐，则将 `fading` 设置为 `True`，以防止玩家重复淡出音乐，并通知 PyGame 混音器音乐应在 1 秒（1000 毫秒）内从最大音量淡出到零。`fadeout()` 方法接受一个以毫秒为单位的数值。

```
            elif event.key == pygame.K_LEFTBRACKET:
                volume = volume - 0.1
                if volume < 0:
                    volume = 0
                song.set_volume(volume)
```

音量值在 0 到 1 之间（含边界值）。0 表示关闭（静音），1 表示最大音量。当玩家按下左方括号键 [ 时，音量应降低。为此，我们从当前音量中减去 0.1。随后会进行检查，确保音量保持在 0..1 范围内，然后调用 `song` 对象的 `set_volume()` 方法来应用这个新音量。这里的 `song` 对象就是我们之前加载的 `.ogg` 文件。

```
            elif event.key == pygame.K_RIGHTBRACKET:
                volume = volume + 0.1
                if volume > 1:
                    volume = 1
                song.set_volume(volume)
```

当玩家按下右方括号键 ] 时，音量应增大。为此，我们在当前音量上增加 0.1。随后会进行检查，确保音量保持在 0..1 范围内，然后调用 `song` 对象的 `set_volume()` 方法来应用这个新音量。

处理完事件后，最后的更新步骤是检查是否仍在播放音频，如果未播放，则应退出循环：

```
if not pygame.mixer.get_busy():
    running = False
```

如果`running`为`False`，游戏将退出。

```
surface.fill((0, 0, 0))
out.draw(surface, "按  暂停/继续播放音乐", (4, 4))
out.draw(surface, "按  淡出并关闭程序", (4, 36))
out.draw(surface, "按 [ 和 ] 调整音量", (4, 68))
out.draw(surface, "当前音量: {0:1.2f}".format(volume), (4, 100))
pygame.display.update()
fpsClock.tick(30)
```

在屏幕上绘制文本，让玩家了解要按哪些按键。

```
pygame.mixer.quit()
pygame.quit()
```

游戏结束时，请确保同时退出混音器和`PyGame`。

保存并运行程序；你应该会看到类似图 18-1 所示的输出。同时你也会听到正在播放的音乐。

![../images/435550_2_En_18_Chapter/435550_2_En_18_Fig1_HTML.jpg](img/435550_2_En_18_Fig1_HTML.jpg)

图 18-1.

`playsong.py`脚本的输出

## 结论

这只是对`PyGame`声音混音器所能实现功能的一个简单介绍。为游戏添加音频非常重要，因为它能增强趣味性，并有效传达（例如）物体的重量或已承受的伤害程度。

请记住，游戏结束时一定要退出混音器！