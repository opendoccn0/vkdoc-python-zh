# 7. 使用语音

在前一章中，你学习了如何使用 `micro:bit` 的音乐库通过音乐库产生音乐来使用 `micro:bit` 的音频功能。除了这些，`micro:bit` 还提供了一个语音库，用于处理文本到语音转换，可以通过调整各种参数来产生类似于人类声音的声音。

## 连接扬声器

你可以使用与第 6 章“使用音乐”中相同的布线图将扬声器连接到 `micro:bit`。你可以在 `micro:bit` 的引脚 0 和 GND 之间连接扬声器，而不是使用 `micro:bit` 的引脚 0 和 1 来连接扬声器，如图 7-1 所示。

![images/A454859_1_En_7_Fig1_HTML.jpg](img/A454859_1_En_7_Fig1_HTML.jpg)

图 7-1

将扬声器连接到引脚 0 和 1

语音库提供了处理语音和语音相关项目所需的所有功能。你可以在程序开头添加 `import speech` 语句来导入语音库。

让我们从简单的代码开始，该代码用于将文本转换为语音（参见列表 7-1）。它将文本 `Hello, World` 转换为语音，你可以从扬声器中听到它。

```
from microbit import *
import speech
speech.say("Hello, World")
```

列表 7-1
文本到语音转换

`speech.say()` 函数将英语文本转换为语音并从连接的扬声器播放。当你使用 `micro:bit` 运行此代码时，你可以听到一个类似于机器人的声音，英语发音半准确。声音质量并不令人惊叹，但相当可用。此外，`speech.say()` 函数提供了一些参数，你可以使用它们来更改默认声音。

### 音色

音乐声音或声音的品质或特性称为音色。你可以通过覆盖语音合成器用于产生它的某些参数来更改默认声音的品质。

#### 音高

音高定义了声音有多高或多低。可接受的值是 0（高）到 255（低）。你可以通过听以下歌手的声乐来了解音高。

*   最高音高：Adam Lopez Costa 在 [`www.youtube.com/results?search_query=Adam+Lopez+Costa`](https://www.youtube.com/results?search_query=Adam+Lopez+Costa)

*   最低音高：Barry White 在 [`www.youtube.com/results?search_query=Barry+White`](https://www.youtube.com/results?search_query=Barry+White)

默认音高值为 64。列表 7-2 显示了你可以使用来设置声音音高的值类别。

```
0-20 不实用
20-30 非常高
30-40 高
40-50 高正常
50-70 正常
70-80 低正常
80-90 低
90-255 非常低
```

列表 7-2
音高类别和值

列表 7-3 显示了产生不同音高类别的声音的 MicroPython 代码。该代码使用每个类别中的平均值。

```
from microbit import *
import speech
speech.say("Hello, World")#默认音高为 64
sleep(1000)
speech.say("Hello, World", pitch=10)# 不实用
sleep(1000)
speech.say("Hello, World", pitch=25)# 非常高
sleep(1000)
speech.say("Hello, World", pitch=35)# 高
sleep(1000)
speech.say("Hello, World", pitch=45)# 高正常
sleep(1000)
speech.say("Hello, World", pitch=60)# 正常
sleep(1000)
speech.say("Hello, World", pitch=75)# 低正常
sleep(1000)
speech.say("Hello, World", pitch=85)# 低
sleep(1000)
speech.say("Hello, World", pitch=170)# 非常低
```

列表 7-3
音高级别

#### 速度

速度定义了设备交流的速度。可接受的值从 0（不可能）到 255（类似于睡前故事）。默认值是 72。列表 7-4 显示了定义速度的分类和值。

```
0-20 不切实际
20-40 非常快
40-60 快
60-70 快速对话
70-75 正常对话
75-90 叙事
90-100 慢
100-225 非常慢
```

列表 7-4
速度分类和值

列表 7-5 显示了以不同速度说出文本“Hello, World”的代码。

```
from microbit import *
import speech
speech.say("Hello, World")#默认速度是 72
sleep(1000)
speech.say("Hello, World", speed=10) # 不切实际
sleep(1000)
speech.say("Hello, World", speed=30) # 非常快
sleep(1000)
speech.say("Hello, World", speed=50) # 快
sleep(1000)
speech.say("Hello, World", speed=65) # 快速对话
sleep(1000)
speech.say("Hello, World", speed=73) # 正常对话
sleep(1000)
speech.say("Hello, World", speed=83) # 叙事
sleep(1000)
speech.say("Hello, World", speed=95) # 慢
sleep(1000)
speech.say("Hello, World", speed=175) # 非常慢
sleep(1000)
```

列表 7-5
以不同速度说话

#### 嘴巴

嘴巴定义了声音听起来是紧闭的还是过于清晰的（0 = 紧闭，255 = 雾号公鸡）。

*   紧闭：最极端的例子是口技表演者，他们改变自己的声音，使其听起来像是从别处传来的。

*   过于清晰：一个很好的例子是雾号公鸡，他是华纳兄弟的《洛 oney Tunes》和《Merrie Melodies》卡通片中的一个卡通人物。（参见[`www.youtube.com/results?search_query=Foghorn+Leghorn`](https://www.youtube.com/results?search_query=Foghorn+Leghorn) 。）

列表 7-6 显示了带有 `mouth` 参数的一些示例代码。

```
from microbit import *
import speech
speech.say("Hello, World", mouth=200)
```

列表 7-6
控制嘴巴参数

#### 喉咙

喉咙定义了声音的音调是放松的还是紧张的（0 = 分崩离析，255 = 完全放松）。

列表 7-7 显示了带有 `throat` 参数的一些示例代码。

```
from microbit import *
import speech
speech.say("Hello, World", throat=100)
```

列表 7-7
控制喉咙参数

### 示例：创建机器人声音

语音合成器产生的默认声音可以通过刚刚讨论的参数（音调、速度、嘴巴和喉咙）进行调整，以产生机器人声音。

列表 7-8 显示了可以用来产生类似机器人声音的一些示例代码。`speech.say()` 函数结合所有给定的参数，为给定的文本产生声音。

```
from microbit import *
import speech
speech.say("I am a baker bot", speed=120, pitch=100, throat=100, mouth=200)
```

列表 7-8
机器人声音

### 标点符号

标点符号可以使声音更加逼真。使用语音库，您可以使用五种类型的标点符号来改变语音的传达方式。它们如下：

*   连字符：在语音中创建短暂的停顿。

    ```
    speech.say("I am a baker bot – crazy cooking", speed=120, pitch=100, throat=100, mouth=200)
    ```

*   逗号：添加的停顿大约是连字符的两倍。

    ```
    speech.say("I am a baker bot, crazy cooking", speed=120, pitch=100, throat=100, mouth=200)
    ```

*   句号：创建停顿并导致音调下降。

    ```
    speech.say("I am a baker bot – crazy cooking.", speed=120, pitch=100, throat=100, mouth=200)
    ```

*   问号：创建停顿并导致音调上升。

    ```
    speech.say("I am a baker bot. Who are you?", speed=120, pitch=100, throat=100, mouth=200)
    ```

### 音素

音素可以用来将英语单词翻译成正确的声音。它们是语言的构建块。`speech.pronounce()`函数允许您将任何音素翻译成英语的正确声音。

一个例子，单词“Hello”可以用音素写成`/HEHLOW`。列表 7-9 显示了用于使用音素产生声音的 MicroPython 代码。

```
from microbit import *
import speech
speech.pronounce("/HEHLOW")  # "Hello"
列表 7-9
音素
```

您可以使用`speech.translate()`函数（参见列表 7-10）将任何英语文本转换为音素字符串。然后，您可以调整音素以产生更自然的语音。

```
from microbit import *
import speech
print(speech.translate("Hello"))
列表 7-10
将文本转换为音素
```

以下表格列出了合成器理解的音素（来源：[`microbit-micropython.readthedocs.io/en/latest/speech.html`](http://microbit-micropython.readthedocs.io/en/latest/speech.html) ）。

![images/A454859_1_En_7_Figa_HTML.jpg](img/A454859_1_En_7_Figa_HTML.jpg)

以下是非标准符号的列表：

![images/A454859_1_En_7_Figb_HTML.jpg](img/A454859_1_En_7_Figb_HTML.jpg)

以下是某些不常用音素组合的列表：

![images/A454859_1_En_7_Figc_HTML.jpg](img/A454859_1_En_7_Figc_HTML.jpg)

#### 使用 lmtool

lmtool（参见[`www.speech.cs.cmu.edu/tools/lmtool-new.html`](http://www.speech.cs.cmu.edu/tools/lmtool-new.html)）提供了一种将英语文本转换为音素的简单方法。使用以下步骤使用 lmtool 将文本文件转换为发音词典文件。

1.  使用文本编辑器创建一个包含您的句子（或许多句子）的文件。您应该在文件中包含至少两个单词，否则编译将失败。然后，将文件保存在您的计算机上（参见图 7-2）。

    ![images/A454859_1_En_7_Fig2_HTML.jpg](img/A454859_1_En_7_Fig2_HTML.jpg)

    图 7-2

    文本源文件

2.  点击选择文件按钮（参见图 7-3），浏览并定位保存的文件。

3.  点击编译知识库按钮（参见图 7-3）。

    ![images/A454859_1_En_7_Fig3_HTML.jpg](img/A454859_1_En_7_Fig3_HTML.jpg)

    图 7-3

    上传和编译文本文件

4.  在结果页面上，点击具有`.dic`扩展名的文件名（参见图 7-4）。这是发音词典文件。

    ![images/A454859_1_En_7_Fig4_HTML.jpg](img/A454859_1_En_7_Fig4_HTML.jpg)

    图 7-4

    发音词典文件

5.  文件包含句子中每个单词的音素（参见图 7-5）。如您所见，该工具为单词“Hello”建议了两个音素。为您的 micro:bit 应用程序选择最相关的音素。

    ![images/A454859_1_En_7_Fig5_HTML.jpg](img/A454859_1_En_7_Fig5_HTML.jpg)

    图 7-5

    每个单词的音素

### 重音标记

重音标记可以用来创建更具表现力的声音。它们范围从 1-8。您可以在元音后插入所需数字以创建重音。例如，`/HEHLOW`缺乏表现力可以通过插入重音标记 3 后跟元音`EH`来改进，如`/HEH3LOW`。列表 7-11 显示了重音标记列表。

```
1- 非常情感重音
2- 非常强调重音
3- 相当强烈重音
4- 普通重音
5- 紧张重音
6- 中性（无音调变化）重音
7 - 音调下降重音
8- 极端音调下降重音
列表 7-11
重音标记
```

列表 7-12 显示了通过插入重音标记来改进单词“Hello”声音的 MicroPython 代码。

```
from microbit import *
import speech
speech.pronounce("/HEH3LOW")  # "Hello"
列表 7-12
重音标记
```

### 使用音素唱歌

`sing()` 函数可以用来唱音素。列表 7-13 展示了快乐生日歌的歌词。

```
Happy Birthday to You
Happy Birthday to You
Happy Birthday Dear Micro Bit
Happy Birthday to You
列表 7-13
快乐生日歌的歌词
```

首先，你需要将文本转换为音素，如列表 7-14 所示。你可以使用 `speech.translate()` 函数或 lmtool 将文本转换为音素。

```
HH AE P IY B ER TH D EY T UW Y UW
HH AE P IY B ER TH D EY T UW Y UW
HH AE P IY B ER TH D EY D IH R M AY K R OW B IH T
HH AE P IY B ER TH D EY T UW Y UW
列表 7-14
快乐生日歌的音素
```

列表 7-15 展示了用于使用音素唱快乐生日歌的 MicroPython 代码。

```
from microbit import *
import speech
speech.sing("#115 /H AE P IY B ER TH D EY T UW Y UW", speed=100)
speech.sing("#115 /H AE P IY B ER TH D EY T UW Y UW", speed=100)
speech.sing("#115 /H AE P IY B ER TH D EY D IH R M AY K R OW B IH T", speed=100)
speech.sing("#115 /H AE P IY B ER TH D EY T UW Y UW", speed=100)
列表 7-15
使用音素唱歌
```

你可以更改`speed`参数的值来控制歌曲的速度。使用数字 115 作为注释与音高数字一起使用（用哈希 `#115` 表示）。你还可以添加其他参数，例如音高、嘴型和喉咙，以改变声音的音质。

## 摘要

在本章中，你学习了如何使用 micro:bit 语音库生成声音和歌曲。你学习了如何通过改变声音的特性来模拟不同的声音。

下一章将解释如何使用 micro:bit 的内部存储来存储和操作文件。