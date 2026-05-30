# 11. 项目：Simon 游戏

如果你喜欢复古电子游戏，你玩过一款名为 Simon 的游戏。¹⁹ 它是一款桌面游戏，顶部有四个大按钮。一个或多个玩家可以玩游戏，目标是记忆并重复一个序列。游戏以随机模式向玩家展示一串彩色灯光。玩家的目标是按下序列中每个颜色的按钮，在时间耗尽之前。如果玩家正确地重复了序列，游戏将继续并添加另一个灯光到序列中。游戏从单个灯光开始，所以早期级别相当简单，但随着序列变长，游戏变得更难。加入几个玩家，你就有了一个酷的、无网络的派对游戏！

在本章中，我们将看到如何使用 Grove 模块创建 Simon 游戏的版本，使用模拟、数字和 I2C 协议。让我们开始吧。

## 概述

本章的项目旨在演示如何在同一 Grove 主机适配器上使用模拟、数字和 I2C 设备来构建 Simon 游戏。它的工作方式与原始游戏非常相似，但增加了用于显示消息的 LCD。我们将使用 Grove 蜂鸣器发声，并使用两个 Grove 双按钮模块。对于灯光，我们将使用一个 Grove RGB LED 模块。

虽然这个项目看起来很简单，但使用的模块数量以及整合所有这些模块的代码使得这个项目成为本书中最雄心勃勃的项目。如果你还没有阅读并完成其他项目，你可能需要先完成前面的章节，然后在掌握了一些其他项目后再来做这个。

对于那些有 3D 打印机的人，我们还将看到一种简单的安装板，你可以打印并安装模块，以保护它们并使其更容易用于玩游戏。

让我们看看我们需要什么硬件。

## 所需组件

本项目的硬件需求列在表 11-1。我们将使用 Grove 双按钮、Grove 蜂鸣器、Grove LCD RGB 背光、Grove 双按钮模块和 Grove 可链式 RGB LED V2.0。

表 11-1

情绪检测器项目所需的硬件

| 组件 | 数量 | 描述 | 成本 | 链接 |
| --- | --- | --- | --- | --- |
| Grove 双按钮 | 3 | 按钮 | $2.20 | [www.seeedstudio.com/Grove-Dual-Button-p-4529.html](http://www.seeedstudio.com/Grove-Dual-Button-p-4529.html) |
| Grove 蜂鸣器 | 1 | 蜂鸣器 | $1.90 | [www.seeedstudio.com/Grove-Buzzer.html](http://www.seeedstudio.com/Grove-Buzzer.html) |
| Grove LCD RGB 背光 | 1 | LCD | $11.90 | [www.seeedstudio.com/Grove-LCD-RGB-Backlight.html](http://www.seeedstudio.com/Grove-LCD-RGB-Backlight.html) |
| Grove 可链式 RGB LED V2.0 | 1 | LED | $6.60 | [www.seeedstudio.com/Grove-Chainable-RGB-Led-V2-0.html](http://www.seeedstudio.com/Grove-Chainable-RGB-Led-V2-0.html) |
| Grove 线缆 | 5 | 线缆 | $0.95 | [www.sparkfun.com/products/14426](http://www.sparkfun.com/products/14426) |
| Grove Pi Pico V1.0 主机板 | 1 | 主机板 | $4.30 | [www.seeedstudio.com/Grove-Shield-for-Pi-Pico-v1-0-p-4846.html](http://www.seeedstudio.com/Grove-Shield-for-Pi-Pico-v1-0-p-4846.html) |

让我们简要讨论这些组件。我们将在本章的后面部分更详细地了解如何与硬件一起工作。我们在上一章中看到了 Grove Shield for Pico、Grove 蜂鸣器和 Grove 可链式 RGB LED，所以让我们看看本章的新 Grove 组件。

### Grove 双按钮

Grove 双按钮是一个具有两个瞬态按钮的数字模块。虽然模块上有两个按钮，但我们只需要一根 Grove 线缆连接到主机适配器。这是因为数字模块仅使用三根线：地线、3.3/5V 和一根用于信号。由于我们有四根线缆可用，我们可以使用额外的线缆为第二个按钮供电。

按钮附带一套彩色按钮帽，您可以使用它来帮助对按钮选择进行颜色编码，这是一个不错的选择。

您可能已经注意到我们需要三个这样的模块。两个模块用于四个颜色按钮，另一个用于模式和启动选项。我们将在开始编写项目代码时看到这些功能。

图 11-1 展示了 Grove 双按钮。

![](img/514495_1_En_11_Fig1_HTML.jpg)

图 11-1

Grove 双按钮（由 seeedstudio.com 提供）

### Grove LCD RGB 背光

如果您以前使用过单色 LCD 显示器，您可能会欣赏 Grove LCD RGB 背光上的有趣选项。虽然文本颜色保持深灰色，但您可以使用类似链式 RGB LED 的 RGB 颜色更改背景。图 11-2 展示了 Grove LCD RGB 背光。

![](img/514495_1_En_11_Fig2_HTML.jpg)

图 11-2

Grove LCD RGB 背光（由 seeedstudio.com 提供）

虽然这个模块没有提供选项，但一些 Grove I2C 模块支持通过在板底打开或关闭跳线来更改地址。现在，让我们看看如何连接这些组件。

## 硬件设置

再次强调，连接 Grove 项目的硬件非常简单。由于线缆有键，您不必担心连接错误。相反，我们必须考虑需要使用哪些 Grove 连接器。对于这个项目，我们需要为我们将使用的六个模块提供六个连接。连接及其类型如表 11-2 所示。

表 11-2

Simon 游戏连接

| 模块 | 描述 | Pico 面板连接器 |
| --- | --- | --- |
| 双按钮 1 | 开始/模式 | D16/D17 |
| 双按钮 2 | 红色/绿色按钮 | D18/D19 |
| 双按钮 3 | 白色/蓝色按钮 | D20/D21 |
| 蜂鸣器 | 声音 | A0 |
| RGB LCD | 显示 | I2C0 |
| 链式 RGB LED | 颜色提示 | I2C1 |

因此，我们需要六根 Grove 线缆，每根线缆将插入 Pico 面板的一个位置。图 11-3 展示了所有模块连接到 Pico 面板后的连接方式。

![](img/514495_1_En_11_Fig3_HTML.png)

图 11-3

Simon 游戏的连接

哇！这看起来有很多连接，对吧？然而，考虑到我们只使用了六根线缆，这并不是真的。如果我们使用面包板将所有东西都连接起来，我们会使用超过 30 根跳线！

注意

务必将 Pico 面板切换到 5V 设置。这是因为 Grove RGB LED 与 5V 电源配合使用效果最佳。

您可以用松散连接的模块玩游戏，但要获得最佳效果，您可能需要考虑使用一个大约 4 英寸宽、8 英寸长的小型板，使用小型木螺钉将模块固定。这将使游戏体验大大改善。

或者，更好的是，您可以自己制作一个安装板！

### 使用安装板

由于我们有这么多组件和许多将它们连接在一起的线缆，使用项目需要一点空间，而且所有这些模块都通过线缆连接到 Grove 主机适配器，您可能会不小心拔掉一个模块，或者更糟糕的是，模块上的电子设备可能会接触到导电材料。即便如此，使用它们来玩像 Simon 这样的游戏可能会变成耐心的一课。

您可以通过使用双面胶带将它们粘到桌子上来减轻这种情况，但更好的解决方案是创建一个安装板。我们可以创建一个完整的封装，但如您将看到的，将模块暴露出来会给项目带来真正的酷炫效果。

如果您有自己的 3D 打印机或可以访问 3D 打印机，您可以打印一个安装板。本章的源代码包括您需要创建一个简单封装的 3D 打印文件，以便以允许游戏的方式排列模块。图 11-4 展示了安装板。

图 11-4 展示了游戏的一个示例安装板。有地方可以安装所有模块以及 Pico 面板。

![](img/514495_1_En_11_Fig4_HTML.jpg)

图 11-4

Simon Says 项目的 3D 安装板设计

虽然这看起来就像一个垫子，但板底有脚和 M2 螺母的位置。实际上，您需要将这个板倒置打印。

还有一个需要按图 11-5 所示打印的垫圈组。

![](img/514495_1_En_11_Fig5_HTML.jpg)

图 11-5

Simon Says 项目的 3D 垫圈设计

注意，有（2）个用于蜂鸣器模块的短 M2 垫圈，（12）个用于双按钮模块和链式 RGB LED（每个需要 3 个）的中等垫圈，以及（4）个用于 LCD RGB 背光的长的垫圈。

要安装模块，您需要以下硬件。如果您找不到确切的尺寸，可以使用更长的螺栓，但请确保调整 `simon.scad` 文件中的 `FOOT_HEIGHT` 常量以允许额外的长度：

*   （22）个 M2 螺母

*   （6）个 M2x10mm 螺栓

*   （12）个 M2x12mm 螺栓

*   （4）个 M2x19mm 螺栓

要组装封装，首先安装双按钮和链式 RGB LED 模块。将安装板与 Pico 部分（正方形部分）朝向您（称为顶部）。找到与模块孔匹配的四个安装位置。

在板的远左侧安装一个双按钮模块（垂直方向），然后在底部边缘沿水平方向安装两个。按钮模块可以安装的最后位置在中心。这个位置是用于链式 RGB LED 的。在剩余的中心位置安装链式 RGB LED。您需要为每个模块使用三个螺栓和三个中等垫圈。将 M2 螺母放在安装板底部的螺母陷阱中并拧紧.^(²⁰)

接下来，使用两个小垫圈和两个螺栓和螺母将蜂鸣器安装到安装板的右侧。

接下来，使用四个长垫圈和长螺栓安装 LCD。务必将 LCD 定位，使 Grove 连接器与 RGB LED 在同一侧。

最后，安装 Pico 面板。您需要两个螺栓和螺母（不需要垫圈）。在安装 Pico 面板之前，您需要安装 Pico。当您安装好 Pico 面板后，插入 Pico。

现在，您已准备好运行 Grove 线缆。建议您按以下顺序连接，将线缆路由到 LCD 下面，以保持它们远离按钮：

1.  将最左侧的双按钮连接到 Pico 面板的 `D16/D17`。最上面的按钮将是模式按钮，下面的按钮是启动按钮。

2.  将下一个双按钮模块连接到 Pico 面板的 `D18/D19`。这是板底左侧的模块。

3.  将最后一个双按钮模块连接到 Pico 面板的 `D20/D21`。

4.  将可链式 RGB LED 连接到 Pico Shield 上的 `I2C0`。

5.  将 RGB LCD 连接到 Pico Shield 上的 `I2C1`。

6.  将蜂鸣器连接到 Pico Shield 上的 `A0`。

提示

如果您计划部分拆解游戏以暂时使用零件用于其他项目，请务必使用一小块油漆或遮蔽胶带标记每根电缆的使用位置。这样，您就可以更换模块并重新连接，而无需猜测连接方式。

双按钮模块配有按钮的彩色帽。我使用白色帽为模式按钮，蓝色帽为开始按钮（但任何颜色都适用）。游戏按钮帽从左到右应该是红色、绿色、白色和蓝色。

您还应该连接所有电缆，因为我们将在 LCD RGB 背光下布线。您可以使用小型扎带捆绑电缆，但请确保不要扭曲或对 Grove 连接器施加压力。图 11-6 显示了完成的 Simon 游戏。

![](img/514495_1_En_11_Fig6_HTML.png)

图 11-6

将模块安装到 3D 打印板上

如果您有创建 3D 打印模型的经验，请随意尝试创建自己的外壳——外壳中还包括电池，这样您就可以将项目变成便携式游戏。

现在我们更了解了本章的硬件，让我们编写代码！

## 编写代码

本项目的代码使用模拟和数字模块以及两个 I2C 设备。双按钮是数字的，蜂鸣器是模拟模块，RGB LCD 和可链式 RGB LED 是 I2C 设备。如您所见，代码并不复杂，但需要处理的代码很多，还有一些用于处理硬件的新模块。

像以前的项目一样，我们将使用类来封装我们的功能。我们将专注于将 Simon 游戏作为一个类，并在主代码中对其进行一般控制。我们还将创建多个类模块，这些模块将在查看主代码之前介绍。简而言之，我们需要三个类模块。我们将为蜂鸣器、按钮和游戏编写类模块。

让我们首先看看我们需要下载的软件库。

### 安装软件库

我们需要下载两个库，一个用于 RGB LCD，另一个用于可链式 RGB LED。

我们需要的 RGB LCD 库可以在一个中文 GitLab 网页上找到，该网页显示了代码模块的内容（`http://47.106.166.129/Embeded/pico-micropython-grove/blob/master/I2C/lcd1602.py`）。与其下载文件，您可以在 Thonny 中打开一个新文件，从网页复制代码，并将其粘贴到新文件中并保存为 `lcd1602.py`。一旦上传到 Pico，我们将使用未更改的代码库。

我们将使用与第 10 章（[`https://github.com/mcauser/micropython-p9813`](https://github.com/mcauser/micropython-p9813)）中相同的库。回想一下，为了下载库，我们使用命令 `git clone` `https://github.com/mcauser/micropython-p9813` 来创建一个副本（克隆）库，如下所示。这将包括示例和文档在内的所有文件复制到您的 PC 上：

```
$ git clone https://github.com/mcauser/micropython-p9813
Cloning into 'micropython-p9813'...
remote: Enumerating objects: 36, done.
remote: Total 36 (delta 0), reused 0 (delta 0), pack-reused 36
Unpacking objects: 100% (36/36), done.
```

一旦克隆了库，您可以在 `<root of clone>/micropython-p9813` 文件夹中找到 `p9813.py` 文件。然后您可以将该文件下载到您的 Pico 上。

现在，让我们看看项目的类模块。

### 创建类模块

虽然我们不会深入研究每一行代码，但我们将看到一些更复杂的代码，以及与您在 MicroPython 之旅中迄今为止可能遇到的内容有很大差异的区域。您可以在空闲时阅读代码并了解更多关于其工作原理的信息。

由于该项目有几个代码模块（文件），建议您创建一个项目文件夹（例如，命名为 `project5`），并将所有文件保存在那里。这将使稍后将其复制到 Pico 上更容易。

让我们从编写 `Buzzer` 类开始。

### 蜂鸣器类

`Buzzer` 类提供了一种播放音调的机制。具体来说，我们将为 Simon 游戏使用的每个声音创建函数。在这种情况下，我们需要以下音调（或音调序列）：

*   `play_theme_song()`：游戏开始时播放的介绍歌曲

*   `play_ready_set_go()`：表示玩家可以开始输入按钮序列的音调

*   `play_success()`：表示输入的序列与挑战序列匹配的音调

*   `play_failure()`：表示序列不正确且玩家回合结束的一组音调

*   `play_color()`：为四个 LED 按钮中的每个按钮播放独特的音调

除了这些函数之外，我们还将创建一个构造函数，以便我们可以设置类和额外的辅助函数：一个用于播放一组音调（歌曲），另一个用于获取音调的频率，另一个用于播放单个音调（音符）。

我们还将使用存储在私有变量中的音符和它们的频率的音阶。这样，我们可以将每个音调/声音的音符记录在变量中，然后使用频率函数检索音符的频率。频率定义了蜂鸣器将发出声音的时间。通过改变频率，我们可以得到不同的音符。

我们还可以定义每个音调保持（播放）的时间，这将帮助我们确定节奏或原始节奏。我们将称之为“节拍”，其中每个节拍是一个四分音符（因此我们将使用 4/4 拍）。因此，1 是一个四分音符，2 是二分音符等。我们还使用一个速度，我们可以用它来确定速度，我们将全局设置它，但您可以轻松修改代码以允许以不同速度播放不同的音调。这样，我们可以根据我们的审美要求使歌曲更快或更慢。

我们不会使用元组，而会使用 Python 更强大的数据存储之一，即字典。字典允许我们创建一个结构，其中我们可以存储一个或多个键值对，其中我们可以存储歌曲的所有部分、音符数量、音符和节拍。我们还将看到如何为每个歌曲存储速度。

以下显示了我们将为每个歌曲使用的字典布局。在这里，我们使用键 `tempo`、`num_notes`、`notes` 和 `beats`，这些将在代码中用于引用每个的值：

```
# 成功音调字典
self.success = {
'tempo': DEFAULT_TEMPO,
'num_notes': 3,
'notes': "CCC",
'beats': [1, 1, 1]
}
```

让我们开始编写代码。打开 Thonny Python IDE，在项目文件夹中创建一个名为 `buzzer.py` 的新文件。像往常一样，我们从导入和常量开始，然后是类定义。对于这个类，我们将在构造函数中定义我们将为 Simon 游戏使用的歌曲。除了默认速度外，我们还定义了代码模块中的 Pico GPIO 引脚。回想一下，我们正在使用 Pico Shield 上的模拟（`A0`）连接器，但我们将使用该引脚作为数字输出。这是完全可以的，因为该引脚可以用作模拟或数字引脚。我们通过引脚号（`26`）引用该引脚。实际上，我们将使用一种称为脉冲宽度调制（PWM）的技术，在一段时间内快速打开和关闭引脚，以改变产生的声音。

列表 11-1 显示了代码的前一部分，省略了文档以节省篇幅。

```
from machine import Pin
from utime import sleep
# 常量
DEFAULT_TEMPO = 0.095
BUZZER_PIN = 26
NOTES_IN_SCALE = 8
HIGH = 1
LOW = 0
def tone(buzzer_pin, frequency, duration):
    """在蜂鸣器上生成声音。"""
    half_wave = 1 / (frequency * 2)
    waves = int(duration * frequency)
    # pylint: disable=unused-variable
    for i in range(waves):
        buzzer_pin.on()
        sleep(half_wave)
        buzzer_pin.off()
        sleep(half_wave)
class Buzzer:
    """蜂鸣器类"""
    note_names = ['c', 'd', 'e', 'f', 'g', 'a', 'b', 'C']
    frequencies = [131, 147, 165, 175, 196, 220, 247, 262]
    failure = {}
    success = {}
    theme_song = {}
    ready_set_go = {}
    colors = [{}, {}, {}, {}]
    def __init__(self):
        """构造函数"""
        # 失败音调字典
        self.failure = {
            'tempo': DEFAULT_TEMPO,
            'num_notes': 5,
            'notes': "g c",
            'beats': [4, 1, 4, 1, 10]
        }
        # 成功音调字典
        self.success = {
            'tempo': DEFAULT_TEMPO,
            'num_notes': 3,
            'notes': "CCC",
            'beats': [1, 1, 1]
        }
        # 主题歌曲字典
        self.theme_song = {
            'tempo': DEFAULT_TEMPO,
            'num_notes': 18,
            'notes': "cdfda ag cdfdg gf ",
            'beats': [1, 1, 1, 1, 1, 1, 4, 4, 2,
                      1, 1, 1, 1, 1, 1, 4, 4, 2]
        }
        # 开始信号字典
        self.ready_set_go = {
            'tempo': DEFAULT_TEMPO,
            'num_notes': 1,
            'notes': "e",
            'beats': [2]
        }
        # 颜色音调
        for i in range(0, 4):
            self.colors[i]['tempo'] = DEFAULT_TEMPO
            self.colors[i]['num_notes'] = 1
            self.colors[i]['beats'] = [1]
            self.colors[0]['notes'] = "a"
            self.colors[1]['notes'] = "g"
            self.colors[2]['notes'] = "C"
            self.colors[3]['notes'] = "f"
        # 设置蜂鸣器
        self.buzzer_pin = Pin(BUZZER_PIN, Pin.OUT)
```

列表 11-1 蜂鸣器类（第 1 部分）

注意 `tone()` 函数。这个函数被 `play_song()` 函数用来在蜂鸣器上播放音符。注意这里我们首先进行了一些数学运算，得到频率的一半。我们得到正弦波的一半，这样我们就可以让蜂鸣器工作半个波，然后关闭半个波，即频率乘以持续时间，因此产生一个脉冲。再次强调，还有其他生成 PWM 的方法，但这种方法对蜂鸣器来说效果很好。

接下来是定义用来播放特定歌曲的各种函数。由于代码并不复杂，我们不会深入探讨。

列表 11-2 显示了类的其余代码，为了简洁，省略了文档。

```
...
def play_theme_song(self):
    """播放主题歌曲音调。"""
    self.play_song(self.theme_song)
def play_success(self):
    """播放成功音调。"""
    self.play_song(self.success)
def play_failure(self):
    """播放失败音调。"""
    self.play_song(self.failure)
def play_color(self, color):
    """播放按钮颜色音调。"""
    self.play_song(self.colors[color])
def play_ready_set_go(self):
    """播放准备就绪音调。"""
    self.play_song(self.ready_set_go)
def frequency(self, note):
    """获取音符的频率。"""
    # 在数组中搜索字母，并
    # 返回该音符的频率。
    for i in range(0, NOTES_IN_SCALE):
        if self.note_names[i] == note:
            return self.frequencies[i]
    return 0
def play_song(self, song):
    """播放一首歌曲。"""
    for i in range(0, song['num_notes']):
        duration = song['beats'][i] * song['tempo']
        if song['notes'][i] == ' ':
            sleep(duration)
        else:
            freq = self.frequency(song['notes'][i])
            tone(self.buzzer_pin, freq, duration)
            sleep(duration)
    sleep(song['tempo']/10)
```

列表 11-2 蜂鸣器类（第 2 部分）

现在，让我们看看 `Buttons` 类文件。

### 按钮类

`Buttons` 类被设计用来管理游戏中的六个按钮。由于读取每个按钮的代码是相同的，我们可以合并代码以使其更容易使用。我们还使用 GPIO 上的一个数字引脚来为每个按钮供电。我们使用一个数组来定义按钮和数组中按钮的索引，以引用特定的按钮。

该类有两个函数。我们将使用 `get_button_pressed()` 函数来返回被按下的按钮编号（如果没有按钮被按下，则返回 -1）和 `get_button_value()` 函数来返回特定按钮的当前状态。

我们还需要两个辅助函数来使按钮的使用更加容易。首先，我们将创建一个名为 `button_name()` 的函数，它简单地返回一个与按钮编号匹配的字符串。这是为了诊断目的，因为游戏不需要它来进行游戏，但它确实使调试更容易！

其次，我们创建一个名为 `debounce()` 的函数，它具有非常独特和关键的作用。当机械开关（按钮）被按下时，机械部件最初会产生很多噪音，因此其值会迅速变化。我们称之为“抖动”，这可能会使读取按钮变得困难。^(²²) 为了减少噪音，我们可以使用循环在短时间内采样按钮的值，以稳定波动。这个函数是我们实现这一目标的一种方法。

让我们看看这个类的完整代码。它并不复杂，不需要很多解释。然而，你应该检查 `debounce()` 代码，以便了解其工作原理，这样你就可以在其他使用按钮的项目中使用它。列表 11-3 显示了省略了文档的类的代码。

```
from machine import Pin
from utime import sleep

def button_name(button_num):
    """返回按钮的名称以进行诊断。"""
    name = ""
    if button_num == 0:
        name = "START_BUTTON"
    elif button_num == 1:
        name = "MODE_BUTTON"
    elif button_num == 2:
        name = "RED_BUTTON"
    elif button_num == 3:
        name = "GREEN_BUTTON"
    elif button_num == 4:
        name = "WHITE_BUTTON"
    else:
        name = "BLUE_BUTTON"
    return name

def debounce(pin):
    """去抖动按钮按下。"""
    # 等待引脚值改变
    # 它需要连续 20ms 稳定
    cur_value = pin.value()
    active = 0
    while active < 20:
        if pin.value() != cur_value:
            active += 1
        else:
            active = 0
        sleep(0.01)

class Buttons:
    """用于管理 Simon 游戏按钮的类。"""
    START_BUTTON = 0
    MODE_BUTTON = 1
    RED_BUTTON = 2
    GREEN_BUTTON = 3
    WHITE_BUTTON = 4
    BLUE_BUTTON = 5

    def __init__(self):
        self.button_list = []
        self.button_list.append(Pin(17, Pin.IN, Pin.PULL_UP))  # START
        self.button_list.append(Pin(16, Pin.IN, Pin.PULL_UP))  # MODE
        self.button_list.append(Pin(19, Pin.IN, Pin.PULL_UP))  # RED
        self.button_list.append(Pin(18, Pin.IN, Pin.PULL_UP))  # GREEN
        self.button_list.append(Pin(20, Pin.IN, Pin.PULL_UP))  # WHITE
        self.button_list.append(Pin(21, Pin.IN, Pin.PULL_UP))  # BLUE

    def get_button_pressed(self):
        """返回被按下的按钮（索引）。"""
        for button_num in range(0,6):
            if self.button_list[button_num].value() == 0:
                debounce(self.button_list[button_num])
                return button_num
        return -1

    def get_button_value(self, button_num):
        """检查按钮的状态。"""
        return self.button_list[button_num].value()
```

列表 11-3 按钮类

在这个时候，你可能会想知道如何编写这样的类，并期望它们与主代码一起使用时能够正常工作。确实，除非你进行一些测试和调试，否则这种情况不太可能顺利发生。

如果你还记得之前的项目，我们使用了一个`main()`函数和在模块末尾的条件来调用它，如果模块被执行。嗯，我们可以在类模块中这样做！以下展示了如何为这个类模块编写一个简短的测试。只需将其放置在文件末尾，然后执行代码。这段代码简单地运行一个循环，报告按下的按钮。你可以简单地连接三个双按钮模块并测试它们。这也是找出哪些按钮对应于按钮功能的一个极好方法。

```
...
if __name__ == '__main__':
    try:
        buttons = Buttons()
        while True:
            index = buttons.get_button_pressed()
            if index >= 0:
                print("{} = {} pressed".format(index, button_name(index)))
    except (KeyboardInterrupt, SystemExit) as err:
        print("\nbye!\n")
```

要创建类文件，在 Thonny 中打开一个新文件，并将其保存为项目文件夹中的`buttons.py`。

当你在这个 Thonny 中执行此代码时，你会看到以下类似的内容（为了这个例子，按钮是随机按下的）。现在我们看到`button_name()`函数在哪里派上用场！

```
>>> 0 = START_BUTTON pressed
>>> 4 = WHITE_BUTTON pressed
>>> 2 = RED_BUTTON pressed
>>> 1 = MODE_BUTTON pressed
>>> 3 = GREEN_BUTTON pressed
>>> 5 = BLUE_BUTTON pressed
...
```

现在，让我们看看`Simon`类文件。

### Simon 类

这个类负责运行 Simon 游戏。也就是说，它为玩家生成随机序列，然后检查结果以查看是否有匹配。如果序列匹配，游戏继续。

之前讨论的模式和开始按钮不属于这个类。相反，这个类只包含检测四个颜色按钮、可链式 RGB LED 和 RGB LCD 的代码。主代码将管理模式和开始按钮。

我们将使用函数来设置例程，我们可以在这里更改玩家的数量（`setup_mode()`），开始游戏（`start_game()`），显示玩家数量（`show_players()`），以及玩游戏（`play()`）。

除此之外，我们还需要一些更复杂的辅助函数。我们需要控制 LCD、播放挑战序列、从玩家读取按钮序列、使用`randint()`函数生成随机整数以对应按钮数组索引，以及确定多人模式的胜者。以下列出了私有函数及其用途：

*   `num_alive()`: 确定仍有活动的玩家数量（存活）

*   `reset_screen()`: 重置 LCD 并显示新消息

*   `show_winner()`: 在 LCD 上显示胜者

*   `generate_sequence()`: 生成挑战序列

*   `play_sequence()`: 通过打开相应的 LED 并播放按钮的音调来播放挑战序列

*   `read_sequence()`: 从玩家读取序列

最后，我们还需要一些变量来存储信息，包括 LCD 类的实例和按钮（存储为数组）。构造函数还需要添加以设置硬件。

由于类中有许多函数，我们首先将概述每个函数，然后详细说明一些更复杂的函数，但它们都不算特别困难。你可以通过练习发现其他函数是如何工作的。我们将从公共函数开始。

构造函数是我们设置类硬件的地方，包括新的`Buttons`类、蜂鸣器类、RGB LCD 和可链式 RGB LED。

我们还使用从模拟引脚读取的值初始化随机数生成器作为种子。这将模拟每次使用不同的种子，因为读取未初始化的引脚将生成不可预测的值。然后我们使用`setup_mode()`函数将游戏置于设置模式。

`start_game()`函数接受一个整数作为玩家的数量，简单地清零玩家得分，播放主题歌曲，并将 RGB LCD 设置为游戏开始。

`play()`函数稍微复杂一些。这里是编写游戏代码的地方。在最高级别，该函数循环生成挑战序列，将其播放给用户，然后读取玩家的响应。如果挑战被满足，循环继续，添加一个额外的按钮并生成一个新的随机序列（^(²³)）。

当有多个玩家时，循环依次遍历每个玩家。如果玩家错过了序列，该玩家将被从循环中移除（被认为是不再玩游戏或“存活”）。游戏继续，直到没有更多存活的玩家，确定胜者并结束游戏。当游戏结束时，代码暂停，然后重置游戏类以进行下一轮游戏。

接下来，让我们看看私有函数。回想一下，私有函数是在类内部使用的，对调用者不可见。

`num_alive()`函数遍历玩家得分以确定有多少玩家仍在玩游戏。它在`play()`函数中用于确定何时游戏结束。

`reset_screen()`函数接受一个参数，即要在 LCD 上显示的消息。该函数清除显示屏，然后添加消息。它在游戏过程中用于控制 LCD。

`show_winner()`函数遍历玩家得分以确定哪个玩家的得分最高。由于`play()`函数旨在一直进行，直到所有玩家都未能完成序列，因此可能有两个或更多玩家具有相同的得分。这是一个有意省略的部分，鼓励你作为练习来解决。提示：你可以简单地声明平局。

`generate_sequence()`函数接受一个参数，即按钮的数量，并返回一个从内存中分配的整数数组，其中包含一组 0 到 3 范围内的随机整数，以表示序列中的按钮。要创建该范围内的随机整数，我们调用`randint(0, 3)`，它返回正确的范围。

`play_sequence()`函数使用两个参数，一个用于按钮（挑战）序列，另一个用于音符数量。它简单地遍历数组，使用适当的颜色打开可链式 RGB LED，并使用延迟在每次之间播放每个按钮的音调。这用于`play()`函数向玩家展示挑战序列。

`read_sequence()`函数也使用两个参数，一个用于按钮（挑战）序列，另一个用于音符数量。它简单地遍历数组，从玩家读取按钮按下。如果按下正确的按钮，则读取下一个按钮，依此类推。如果所有按钮都按下了正确的顺序（按下的序列等于挑战序列），则函数返回`true`，或者在序列中的第一次错误按钮按下时返回`false`。这用于`play()`函数读取玩家的响应。

好的，有很多函数！现在让我们看看类的完整代码。花几分钟时间阅读它（代码很多），以确保你理解它的工作原理。

列表 11-4 显示了类的完整代码，为了简洁起见，省略了文档。花几分钟时间阅读代码，以确保你理解代码的所有部分。正如你将看到的，它并不复杂，但有很多代码需要筛选。

```python
import time
import urandom
from machine import ADC, I2C, Pin
from project5.buttons import Buttons
from project5.buzzer import Buzzer
from project5.lcd1602 import LCD1602_RGB, LCD1602
from project5.p9813 import P9813
# Constants
MIN_BEATS = 2        # Starting number of beats
MAX_PLAYERS = 4      # Max number of players
MAX_TIMEOUT = 5.0    # Seconds to wait to abort read
KEY_INTERVAL = 0.500 # Interval between button playback
# RGB Values
RED_LED = (255, 0, 0)
GREEN_LED = (0, 255, 0)
WHITE_LED = (200, 200, 200)
BLUE_LED = (0, 0, 255)
RGB_COLORS = (RED_LED, GREEN_LED, WHITE_LED, BLUE_LED)
def generate_sequence(num_notes):
    """Generate a new button sequence."""
    if num_notes == 0:
        return []
    # Create a new sequence adding a new beat
    challenge_sequence = []
    i = 0
    while i < num_notes:
        challenge_sequence.append(urandom.randint(0, 3))
        i = i + 1
    return challenge_sequence
class Simon:
    def __init__(self):
        """Initialize the Simon game."""
        self.lcd = LCD1602_RGB(16, 2)
        self.lcd.setCursor(0, 0)
        self.lcd.print("Simon Says!")
        self.lcd.setCursor(0, 1)
        self.lcd.print("Loading...")
        self.buttons = Buttons()
        self.buzzer = Buzzer()
        self.rgb_chain = P9813(4, 5, 6)
        self.num_players = 1
        self.player_scores = []
        self.current_player = 0
        self.game_over = False
        self.num_notes = MIN_BEATS
        self.challenge_sequence = []
        self.setup_mode()
    def setup_mode(self):
        """Enter setup mode."""
        self.lcd.clear()
        self.lcd.setCursor(0, 0)
        self.lcd.print("Simon Says!")
        self.lcd.setCursor(0, 1)
        self.lcd.print("Setup Mode")
    def show_players(self, num_players):
        """Show players."""
        self.lcd.clear()
        self.lcd.setCursor(0, 0)
        self.lcd.print("Simon Says!")
        self.lcd.setCursor(0, 1)
        if num_players == 1:
            self.lcd.print("single player")
        else:
            self.lcd.print(chr(num_players + 0x30))
            self.lcd.print(" players")
    def show_winner(self):
        """Show the winner."""
        winner = -1
        score = 0
        for player in range(0, self.num_players):
            if self.player_scores[player]['high_score'] > score:
                winner = player
                score = self.player_scores[player]['high_score']
        self.lcd.setCursor(0, 0)
        self.lcd.print("Player ")
        self.lcd.print(winner + 1)
        self.lcd.print("WON!")
        self.lcd.setCursor(0, 1)
        self.lcd.print("Score = ")
        self.lcd.print(score)
    def num_alive(self):
        """Number of players still playing."""
        count = 0
        for player in range(0, self.num_players):
            if self.player_scores[player]['is_alive']:
                count = count + 1
        return count
    def reset_screen(self, message):
        """Reset the LCD."""
        self.lcd.clear()
        self.lcd.setCursor(0, 0)
        self.lcd.print("Simon Says! (")
        self.lcd.print("{0}".format(self.num_players))
        self.lcd.print(")")
        self.lcd.setCursor(0, 1)
        self.lcd.print(message)
    def read_sequence(self, challenge_sequence, num_notes):
        """Read button sequence from the player."""
        def show_challenge_sequence():
            colors = ""
            for color in challenge_sequence:
                if color == 0:
                    colors += "R "
                elif color == 1:
                    colors += "G "
                elif color == 2:
                    colors += "W "
                elif color == 3:
                    colors += "B "
            return colors
        button_read = -1
        index = 0
        start_time = time.time()
        # Loop reading buttons and compare to stored sequence
        while index < num_notes:
            button_read = self.buttons.read()
            if button_read >= 0:
                # print(">", button_read, show_challenge_sequence())
                if challenge_sequence[index] != button_read:
                    self.buzzer.play_failure()
                    self.reset_screen("FAIL SEQUENCE")
                    time.sleep(5)
                    return False
                print("MATCH!")
                start_time = time.time()
                index = index + 1
                button_read = -1
            if (time.time() - start_time) > MAX_TIMEOUT:
                print("ERROR: Timeout!")
                self.buzzer.play_failure()
                self.reset_screen("FAIL TIMEOUT")
                time.sleep(5)
                return False
            time.sleep(0.050)
        return True
    def play_sequence(self, challenge_sequence, num_notes):
        """Play the tones and illuminate the buttons in the sequence."""
        for beat in range(0, num_notes):
            button_index = challenge_sequence[beat]
            self.rgb_chain[0] = RGB_COLORS[button_index]
            self.rgb_chain.write()
            self.buzzer.play_color(button_index)
            time.sleep(KEY_INTERVAL)
            self.rgb_chain[0] = (0, 0, 0) # turn RGB off
            self.rgb_chain.write()
            time.sleep(KEY_INTERVAL)
```

列表 11-4 Simon 类

要创建类文件，请在 Thonny 中打开一个新文件，并将其保存为项目文件夹中的`simon_says.py`。


注意这段代码的一个有趣特性。看看`read_sequence()`函数。注意在该函数内部声明了另一个名为`show_challenge_sequence()`的函数。这是一种常见的消除重复代码的技术。内部函数只是封装了几行代码，这些代码从外部函数中被重复调用。你可能会想，这个函数是干什么用的？它被放置在那里，以便你在调试代码时可以作弊。它只是将按钮序列打印到控制台，使你能够轻松评估游戏。我将由你决定在哪里调用这个函数。提示：寻找一行被注释掉的代码。很酷，对吧？

现在我们可以编写主代码了。

### 主代码模块

现在我们可以编写主代码了。打开一个新文件并将其命名为`main.py`。由于我们将大部分硬件工作放在Simon游戏类中，我们在这里只需要编写与Simon游戏类交互的代码。

我们使用一个简单的循环来控制*模式*按钮以设置玩家数量，以及*开始*按钮来启动游戏。我们将使代码在游戏未进行时允许使用模式按钮。

注意

*模式*按钮最靠近Grove连接器。如果你将模块的Grove连接器朝上放置，*模式*按钮是顶部按钮，*开始*是底部按钮。

记录玩家数量使用一个变量，我们允许最多四名玩家。因此，持续按下*模式*按钮将循环浏览选项（例如，1, 2, 3, 4, 1, 2, 3, 4…）。当玩家按下*开始*按钮时，我们将使用此值。

当按下*开始*按钮时，我们使用`Simon`类通过`start_game()`方法开始一个新游戏，并传入选定的玩家数量。然后我们调用`play()`函数，将控制权交给Simon类。一旦游戏结束，我们将Simon实例通过`setup_mode()`函数放回设置模式。添加了一些短暂的延迟以使游戏流程更好。^(²⁴)

通过将所有游戏控制放在自己的类中，我们简化了主代码。清单11-5显示了此项目主脚本的完整代码。你可以阅读它以了解所有代码是如何工作的。

```
from time import sleep
from project5.simon_says import Simon, MAX_PLAYERS
from project5.buttons import Buttons
def main():
    """Main"""
    print("Welcome to the Simon Says game!")
    simon = Simon()
    game_started = False
    start_button = False
    mode_button = False
    num_players = 1
    buttons = Buttons()
    while True:
        if not game_started:
            # Show number of players
            start_button = buttons.get_button_value(Buttons.START_BUTTON) == 0
            mode_button = buttons.get_button_value(Buttons.MODE_BUTTON) == 0
            if start_button:
                print("Start button pressed.")
                simon.start_game(num_players)
                sleep(1)
                simon.play()
                sleep(1)
                simon.setup_mode()
            elif mode_button:
                num_players = num_players + 1
                if num_players > MAX_PLAYERS:
                    num_players = 1
                print("Mode button pressed - {0} players."
                      "".format(num_players))
                sleep(0.050)
                simon.show_players(num_players)
                sleep(2)
                simon.setup_mode()
if __name__ == '__main__':
    try:
        main()
    except (KeyboardInterrupt, SystemExit) as err:
        print("\nbye!\n")
```

清单 11-5
主代码模块

好的，就是这样！我们已经编写了代码。我们现在准备好执行项目了！

## 执行

在花费了许多页面来探索Grove模块并编写与之交互的代码之后，现在是时候通过执行（运行）项目来测试项目了。回想一下，我们可以将所有代码复制到我们的Pico上。如果你还没有这样做，你应该在Pico上创建一个名为`project5`的文件夹，然后将`buttons.py`、`buzzer.py`、`lcd1602.py`、`p9813.py`和`simon_sys.py`文件上传到`project5`文件夹。接下来，将`main.py`文件上传到Pico的根目录。

回想一下，有两种方式可以测试或执行代码。我们可以使用Thonny连接到Pico并简单地运行`main.py`脚本。或者，我们可以通过从PC的USB端口拔下Pico并重新插入来重启Pico。

区别在于，如果你手动运行`main.py`文件，你将在Thonny的底部输出中看到调试语句。如果你不使用Thonny或类似的应用程序连接到Pico，自动运行脚本可能不会显示这些语句。

一旦程序开始运行，你将在终端中看到一些诊断信息。你还会在LCD上看到一个欢迎信息。然后你可以按*模式*按钮来设置玩家数量，准备好后，按开始按钮来*开始*游戏。图11-7展示了设置模式下的LCD示例。

![](img/514495_1_En_11_Fig7_HTML.jpg)

图 11-7

执行Simon Says项目

当你从Thonny运行代码时，你将看到类似以下输出的内容：


```
欢迎来到 Simon Says 游戏！
模式按钮按下 - 2 玩家。
模式按钮按下 - 3 玩家。
模式按钮按下 - 4 玩家。
模式按钮按下 - 1 玩家。
开始按钮按下。
播放主题...
...
```

如果一切按预期执行，恭喜你！你刚刚构建了你的第二个 Grove 项目。如果某些东西没有正常工作，请检查你的连接，确保你已正确连接了所有设备。

由于我们命名了主代码文件为 `main.py`，你可以重启 Pico 并在启动时运行游戏。如果你将电源连接到 Pico 或 5V 电池组，你可以作为手持游戏来玩游戏。酷！

## 进一步探索

虽然我们在这个章节中没有讨论它们，但有一些想法可以将这个项目变成一个物联网项目。以下是一些你可以尝试的建议，一旦我们学会了如何将我们的项目带到云端。发挥你的技能吧！

*   **完成外壳**：使用示例底板并为游戏创建一个盖子。

*   **手持版本**：找一个有 3D 打印机的人打印出安装板。组装完成后，购买一个便携式 5V 电池并将其安装在安装板的底部。这将允许你在没有 PC 或墙壁电源的情况下运行游戏。

*   **增加难度**：提高游戏玩法的一种方式是，随着游戏的进行，缩短玩家输入序列的超时时间。例如，对于前 n 个序列，使用默认的超时时间；对于下一个 n 个序列，减少一部分超时时间；等等，直到超时时间达到最小超时。如果你对用于播放挑战序列的延迟也这样做，这将确保游戏变得更加困难，也更加有趣。

## 总结

在本章中，我们完成了一个更复杂的项目来探索 Grove 模块。在这个过程中，我们学习了更多关于如何与 Grove 模块一起工作的知识，包括如何编写我们自己的类来管理多个模块和传感器（毕竟，按钮也是传感器）。

我们不是构建一个只有“好吧，这很酷”因素的东西，而是构建了一个我们可以和朋友一起玩的工作 Simon 游戏。由于我们为游戏编写了所有代码，我们也可以按我们的意愿扩展它，包括在游戏进行过程中使其更难玩。

使用本章中的示例，你将发现代码的其他用途，用于构建其他游戏和复制其他复古手持电子游戏。

在下一章中，我们将查看另一个使用 Grove 模块的项目，回到构建使用传感器的项目。我们将构建一个环境项目，允许你监控你的环境。

脚注 1 2 3 4 5 6