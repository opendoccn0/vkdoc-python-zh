# 6. 与音乐一起工作

在本章中，你将学习如何使用 `micro:bit` 音乐库构建和播放简单的曲调。音乐库允许你通过组合音符、八度、节拍（持续时间）、升降号（降调和升调）等来构建音乐。你还可以在你的应用程序中使用内置的旋律。

默认情况下，音乐模块期望扬声器通过 `micro:bit` 的引脚 0 连接。然而，你可以通过定义输出引脚来覆盖默认的引脚 0，使用任何模拟引脚连接扬声器（或多个扬声器）。

## 连接扬声器

您可以通过边缘连接器将扬声器连接到 `micro:bit` 的引脚 0。一个 8 欧姆的扬声器与 `micro:bit` 配合使用以产生音频是理想的。图 6-1 显示了可以与 `micro:bit` 一起使用的小型 8 欧姆扬声器（[`https://www.kitronik.co.uk/3341-thin-speaker.html`](https://www.kitronik.co.uk/3341-thin-speaker.html)）。

![images/A454859_1_En_6_Fig1_HTML.jpg](img/A454859_1_En_6_Fig1_HTML.jpg)

图 6-1

0.25W 8-ohm 40mm 薄型扬声器的前后视图（图片由 Kitronik 提供，[`https://www.kitronik.co.uk`](https://www.kitronik.co.uk)）

扬声器有两根线，正极（红色）和负极（黑色）。一些扬声器使用不同颜色的代码来区分正负极。在使用某些扬声器之前，您必须将电线焊接在焊盘上。图 6-2 显示了如何使用边缘连接器扩展板将扬声器与 `micro:bit` 连接。扬声器不使用单独的电源线，而是从引脚 0 获取电源。

![images/A454859_1_En_6_Fig2_HTML.jpg](img/A454859_1_En_6_Fig2_HTML.jpg)

图 6-2

`micro:bit` 和扬声器之间的接线

1.  将扬声器的正极连接到 `micro:bit` 的引脚 0。

2.  将扬声器的负极连接到 `micro:bit` 的 GND。

只需使用鳄鱼夹（[`https://www.kitronik.co.uk/2407-crocodile-leads-pack-of-10.html`](https://www.kitronik.co.uk/2407-crocodile-leads-pack-of-10.html)）来建立这些连接（见图 6-3）。

![images/A454859_1_En_6_Fig3_HTML.jpg](img/A454859_1_En_6_Fig3_HTML.jpg)

图 6-3

使用鳄鱼夹将 `micro:bit` 和扬声器连接起来（图片归功于 learnlearn.uk 的 `micro:bit`）

当将鳄鱼夹连接到 `micro:bit` 时，请确保夹子与板垂直，以免接触 `micro:bit` 边缘连接器上的任何相邻连接器（见图 6-4）。

![images/A454859_1_En_6_Fig4_HTML.jpg](img/A454859_1_En_6_Fig4_HTML.jpg)

图 6-4

将鳄鱼夹垂直连接到板上的 `micro:bit`（图片归功于 Monk Makes，[`https://www.monkmakes.com/`](https://www.monkmakes.com/)）

或者，您可以使用边缘连接器扩展板来使设置更整洁，如图 6-5 所示。除了构建设置外，您还需要以下组件。

![images/A454859_1_En_6_Fig5_HTML.jpg](img/A454859_1_En_6_Fig5_HTML.jpg)

图 6-5

将鳄鱼夹垂直连接到板上的 `micro:bit`（图片由 Kitronik 提供，[`https://www.kitronik.co.uk`](https://www.kitronik.co.uk)）

*   边缘连接器扩展板

*   面板

*   公/母跳线（[`https://www.kitronik.co.uk/4129-jumper-wires-premium-mf-pack-of-10.html`](https://www.kitronik.co.uk/4129-jumper-wires-premium-mf-pack-of-10.html)）

您无法控制 `micro:bit` 发出的声音的音量。但是，您可以通过向 `micro:bit` 添加电位器（音量控制）来控制音量，如图 6-6 所示。

![images/A454859_1_En_6_Fig6_HTML.jpg](img/A454859_1_En_6_Fig6_HTML.jpg)

图 6-6

向 `micro:bit` 添加电位器以控制音量

一些供应商提供内置放大器的扬声器以产生更大的声音。如果您需要，Monk Makes 出售带有内置放大器的 `micro:bit` 扬声器（[`https://www.monkmakes.com/mb_speaker/`](https://www.monkmakes.com/mb_speaker/)）。您可以使用鳄鱼夹将其连接到 `micro:bit`。如图 6-7 所示，它使用三根线进行连接，并从 `micro:bit` 的 3V 引脚获取额外的电源。表 6-1 显示了两个板之间的引脚连接。

![images/A454859_1_En_6_Fig7_HTML.jpg](img/A454859_1_En_6_Fig7_HTML.jpg)

图 6-7

Monk Makes 为 `micro:bit` 设计的扬声器（图片归功于 Monk Makes，[`https://www.monkmakes.com/`](https://www.monkmakes.com/)）

表 6-1

Monk Makes 扬声器与 `micro:bit` 之间的接线

| 扬声器 | `micro:bit` |
| --- | --- |
| IN | 引脚 0 |
| 3V | 3V |
| GND | GND |

如果您想通过多个扬声器播放声音，可以通过不同的模拟引脚将多个扬声器连接到 `micro:bit`。但是，您必须在代码中仔细定义每个扬声器的输出引脚。

### 使用耳机

如果您没有扬声器，您仍然可以使用 `micro:bit` 和耳机。您可以通过切断耳机插头并将引线连接到 `micro:bit` 的 GND 和引脚 0 来连接耳机。

您还可以使用鳄鱼夹将扬声器连接到 `micro:bit`，而无需切断插头。以下列表解释了如何连接鳄鱼夹到耳机插头，如图 6-8 所示。

![images/A454859_1_En_6_Fig8_HTML.jpg](img/A454859_1_En_6_Fig8_HTML.jpg)

图 6-8

将耳机连接到 `micro:bit`

1.  取两根鳄鱼夹（黑色和红色）。

2.  将黑色鳄鱼夹的一端连接到 `micro:bit` 的 GND，另一端连接到耳机插头的底部。

3.  将红色鳄鱼夹的一端连接到 `micro:bit` 的引脚 0，另一端连接到耳机插头的尖端。

但是，有现成的音频线可以快速将耳机或耳机连接到 `micro:bit`。图 6-9 显示了一根带有 3.5mm 插孔和两个鳄鱼夹的音频线。您只需将耳机插头连接到音频线的 3.5mm 插孔，并将两个鳄鱼夹连接到 `micro:bit`。

![images/A454859_1_En_6_Fig9_HTML.jpg](img/A454859_1_En_6_Fig9_HTML.jpg)

图 6-9

`micro:bit` 音频线（图片由 Kitronik 提供，[`https://www.kitronik.co.uk/5622-audio-cable-for-bbc-microbit.html`](https://www.kitronik.co.uk/5622-audio-cable-for-bbc-microbit.html)）

### 内置旋律

开始使用 `micro:bit` 音乐库的最简单方法就是使用内置旋律。它提供了一套内置旋律，您可以使用简单的 MicroPython 代码来播放。

以下列表展示了您可以用来播放音乐的几个有趣的内置旋律。（来源：[`http://microbit-micropython.readthedocs.io/en/latest/music.html`](http://microbit-micropython.readthedocs.io/en/latest/music.html) `.`）

*   `DADADADUM`：贝多芬 C 小调第 5 交响曲的开头。

*   `ENTERTAINER`：斯科特·乔普林的拉格泰姆经典作品《娱乐者》的开头片段。

*   `PRELUDE`：巴赫的 48 首前奏曲与赋格曲中 C 大调第一首前奏曲的开头。

*   `ODE`：贝多芬 D 小调第 9 交响曲《欢乐颂》的主题。

*   `NYAN`：Nyan Cat 主题（[`http://www.nyan.cat/`](http://www.nyan.cat/)）。作曲者未知。这是为了教育目的的合理使用。

*   `RINGTONE`：听起来像手机铃声的东西。用来表示有新消息到来。


*   `FUNK`：为特工和犯罪大师准备的 funk 低音线。

*   `BLUES`：布鲁斯 12 小节摇摆低音线。

*   `BIRTHDAY`：“祝你生日快乐……”。关于版权状态，请参阅[`http://www.bbc.co.uk/news/world-us-canada-34332853`](http://www.bbc.co.uk/news/world-us-canada-34332853)。

*   `WEDDING`：瓦格纳歌剧《罗恩格林》中的婚礼进行曲。

*   `FUNERAL`：“葬礼进行曲”，也称为肖邦的 B 小调第 2 号钢琴奏鸣曲，作品 35。

*   `PUNCHLINE`：表示一个笑话已经讲完的有趣片段。

*   `PYTHON`：约翰·菲利普·苏萨的进行曲《自由钟》。这是“蒙提·派森飞行马戏团”的主题，Python 编程语言就是以它命名的。

*   `BADDY`：默片时代坏人的入场。

*   `CHASE`：默片时代的追逐场景。

*   `BA_DING`：表示有事情发生的短信号。

*   `WAWAWAWAA`：非常悲伤的长号声。

*   `JUMP_UP`：用于游戏，表示向上移动。

*   `JUMP_DOWN`：用于游戏，表示向下移动。

*   `POWER_UP`：表示解锁成就的欢快号角。

*   `POWER_DOWN`：表示失去成就的悲伤号角。

让我们编写简单的 MicroPython 代码来播放旋律`BIRTHDAY`。列表 6-1 展示了完整的 MicroPython 代码。

```
from microbit import *
import music
music.play(music.BIRTHDAY)
```

列表 6-1

播放旋律

代码的第二行从 MicroPython 中导入音乐库。然后，它使用`music.play()`函数播放“祝你生日快乐……”内置旋律。您必须提供旋律名称（即`BIRTHDAY`）作为输入。您可以使用不同的旋律名称修改代码。

您可以通过添加`loop=True`关键字来连续播放旋律，如列表 6-2 所示。

```
from microbit import *
import music
music.play(music.BIRTHDAY, loop=True)
```

列表 6-2

连续播放旋律

默认情况下，音乐模块期望扬声器通过引脚 0 连接。如果您想将扬声器连接到不同的引脚，比如引脚 1（见图 6-10），请编写列表 6-3 中所示的代码。

![images/A454859_1_En_6_Fig10_HTML.jpg](img/A454859_1_En_6_Fig10_HTML.jpg)

图 6-10

将扬声器连接到引脚 1

```
from microbit import *
import music
music.play(music.BIRTHDAY, pin=pin1, loop=True)
```

列表 6-3

通过将扬声器连接到引脚 1 来播放旋律

### 创建自己的旋律

在音乐中，音符是声音的音调和持续时间。以下是与英语音乐一起使用的基音符。

C, D, E, E, F, G, A, B

在新拉丁音乐中，同样的事情可以写成以下形式。

Do, Re, Me, Fa, Sol, La, Si

使用 MicroPython，您可以轻松地播放单个音符或一组音符的序列。

让我们从一个单个音符开始。列表 6-4 展示了播放音乐音符 C 的 MicroPython 代码。使用此代码，您可以通过按下 micro:bit 板上的内置按钮 A 来播放音符。在用 micro:bit 运行您的代码之前，请将鳄鱼夹连接回引脚 0。

```
from microbit import *
import music
while True:
    if button_a.is_pressed():
        # 播放 'C'
        music.play('C')
```

列表 6-4

播放单个音乐音符

您还可以按顺序播放多个音乐音符以制作旋律。列表 6-5 中所示的代码播放了五个基本音乐音符。

```
from microbit import *
import music
while True:
    if button_a.is_pressed():
        # 播放 'C'
        music.play('C')
        # 播放 'D'
        music.play('D')
        # 播放 'E'
        music.play('E')
        # 播放 'F'
        music.play('F')
        # 播放 'G'
        music.play('G')
        # 播放 'A'
        music.play('A')
        # 播放 'B'
        music.play('B')
```

列表 6-5

播放音乐音符

列表 6-5 中的代码也可以用几行代码来产生相同的结果，如列表 6-6 所示。

```
from microbit import *
import music
tune = ["C", "D", "E", "F", "G"]
music.play(tune)
```

列表 6-6

播放音乐音符

您可以使用音符名称 R 在旋律中创建静音。例如，列表 6-7 中的代码将在音乐音符 E 和 F 之间添加静音。

```
from microbit import *
import music
tune = ["C", "D", "E", "R", "F", "G"]
music.play(tune)
```

### 使用八度

在音乐中，八度或完美八度是一个音符与另一个音符之间的间隔，其频率是前者的一半或两倍。图 6-11 显示了一个有四个八度的键盘，从八度 2 到八度 5。

![images/A454859_1_En_6_Fig11_HTML.jpg](img/A454859_1_En_6_Fig11_HTML.jpg)

图 6-11

有四个八度的键盘

每个八度有七个音乐音符，可以用字母后跟八度数来表示。

例如，音乐音符 C 属于八度 3，可以写成 C3。

列表 6-8 中的代码展示了播放八度 4 中的音乐音符 C 的代码。

```
from microbit import *
import music
while True:
    if button_a.is_pressed():
        # 播放 'C3'
        music.play('C3')
```

默认情况下，micro:bit 在八度 4 中播放音乐音符，除非您明确定义它，然后是音乐音符。换句话说，音乐音符 C 正好等同于 C4。

除了八度外，升降号（降调和升调）可以用音乐音符表示。降调用小写 b 表示，升调用#表示。列表 6-9 中的代码播放降 A 和升 C。

```
from microbit import *
import music
while True:
    if button_a.is_pressed():
        # 播放 'A-flat'
        music.play('Ab')
        # 播放 'C-sharp'
        music.play('C#')
```

列表 6-9

使用升降号播放音乐音符

注意

八度的默认状态是 4。例如，如果您在代码中写入音乐音符 C，它将明确成为 C4。

### 拍子

在音乐中，拍子是时间的基本单位。您可以使用以下方式指定带有拍子的音乐音符：

`NOTE[octave][:duration]`

持续时间指定由节奏设置函数定义的任意长度的时间（请参阅“设置节奏”部分）。

如果您想在八度 4 中播放音乐音符 C 三拍，您可以使用 MicroPython（列表 6-10）来编写它。

```
from microbit import *
import music
while True:
    if button_a.is_pressed():
        # 播放 'C4:3'
        music.play('C4:3')
```

列表 6-10

使用拍子播放音乐音符

默认情况下，micro:bit 以四拍长播放音乐音符，除非您明确定义拍子数。

### 设置节拍

`music.set_tempo()` 函数可以将节拍（音乐作品的节奏）设置为你说得快或慢。使用此函数，你可以设置构成一个节拍的 tick 数。每个节拍以每分钟的特定频率播放，这种频率更熟悉，称为 bpm（每分钟节拍数）。让我们看看如何使用不同的参数设置节拍的几个示例。

如果你只需要更改节拍的定义，可以使用 `music.set_tempo()` 函数输入你想用来定义节拍的 tick 数（参见列表 6-11）。

```
from microbit import *
import music
music.set_tempo(ticks=8) # 将 tick 设置为 8
music.play('C4:3')
```

列表 6-11

定义 tick 数

如果你想更改节拍，设置每分钟的节拍数，如列表 6-12 所示。

```
from microbit import *
import music
music.set_tempo(bpm=180) # 将 bpm 设置为 180
music.play('C4:3')
```

列表 6-12

定义每分钟节拍数


你可以使用不带任何参数的`music.set_tempo()`函数来重置节拍为默认值`ticks = 4`和`bpm = 120`（参见列表 6-13）。

```
from microbit import *
import music
music.set_tempo() # 将 bpm 设置为 120，tick 设置为 4
music.play('C4:3')
列表 6-13
将节拍设置为默认值
```

### 获取节拍

`music.get_tempo()`函数返回当前节拍作为整数元组。列表 6-14 显示了显示当前节拍的 MicroPython 代码。

```
from microbit import *
import music
music.set_tempo(bpm=180, ticks=8) # 将 bpm 设置为 180，tick 设置为 8
tempo = music.get_tempo()
print("Current Tempo: ", tempo)
列表 6-14
获取当前节拍
```

首先，使用`music.set_tempo()`函数和`bpm=180`、`ticks=8`设置节拍。然后使用`music.get_tempo()`函数显示当前节拍。此代码将产生图 6-12 中所示的输出。

![images/A454859_1_En_6_Fig12_HTML.jpg](img/A454859_1_En_6_Fig12_HTML.jpg)

图 6-12

显示当前节拍

输出显示当前节拍为 180，后面跟着的 tick 数为 8。此函数可用于确认你在旋律中使用的是正确的节拍。

### 重置属性

任何时候，你都可以使用`music.reset()`函数将以下音乐属性重置为默认值。它们如下：

*   `ticks = 4`

*   `bpm = 120`

*   `duration = 4`

*   `octave = 4`

### 播放音高

在音乐中，音符的音高意味着音符有多高或多低。音符的音高可以用赫兹（Hertz）这个单位来衡量。使用 MicroPython，你可以使用`music.pitch()`函数来设置音符的频率。此函数与您使用的`music.play()`函数非常相似。`music.pitch()`函数最重要的输入是频率和持续时间。

列表 6-15 显示了播放频率为 440Hz 的音调一秒钟的代码。持续时间在代码中表示为`length`，它应该是以毫秒为单位。

```
from microbit import *
import music
music.pitch(440, 1000)
列表 6-15
播放已知持续时间的音高
```

如果你想连续播放音高，直到阻塞调用被中断，或者，在后台调用的情况下，设置新的频率或调用`stop`，则将`len`设置为负数（即，-1）。列表 6-16 显示了在 440Hz 上连续播放音高的代码。

```
from microbit import *
import music
music.pitch(440, -1)
列表 6-16
连续播放音高
```

## 摘要

在本章中，你学习了如何以各种方式将扬声器连接到 micro:bit。然后你学习了如何使用 micro:bit 的内置旋律和 micro:bit 音乐库构建新的旋律来编码以产生音乐。在下一章中，你将学习如何使用 micro:bit 的语音 API 将文本转换为语音，带有标点符号、音调和音素。