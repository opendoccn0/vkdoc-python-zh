# 23. 游戏项目：问答挑战

本书的最后一个项目是一款双人沙发问答游戏。玩家将看到一系列选择题，并需要选出正确答案。游戏结合了 PyGame 与电子元件：题目显示在显示器上，所有输入来自两套各三个轻触开关。部分游戏画面如图 23-1 所示。

![../images/435550_2_En_23_Chapter/435550_2_En_23_Fig1_HTML.jpg](img/435550_2_En_23_Fig1_HTML.jpg)

图 23-1

问答游戏画面：启动画面、准备界面、题目界面和得分界面

在 `pygamebook` 文件夹的 `projects` 文件夹内新建一个名为 `quiz` 的子文件夹。本项目所需的所有脚本都将存放在此文件夹中。

## 电子元件

本游戏电路需要以下元件：

*   一块面包板

*   六个轻触开关

*   若干不同长度的导线

图 23-2 展示了本项目的电路图。电路由两套各三个轻触开关组成。每个轻触开关通过树莓派的引脚 31 接地。玩家 1 的按钮连接到 GPIO 引脚 4、17 和 22，玩家 2 的按钮连接到 GPIO 引脚 5、6 和 13。

![../images/435550_2_En_23_Chapter/435550_2_En_23_Fig2_HTML.jpg](img/435550_2_En_23_Fig2_HTML.jpg)

图 23-2

问答游戏电路图，显示了两组轻触开关

在面包板上搭建好电路并连接到树莓派后，我们将使用一个简短的程序来测试按钮。为此，程序将利用 PyGame 点亮屏幕上的显示内容。

### 测试按钮

测试程序如图 23-3 所示，显示了两组各三个圆形。当按下轻触开关时，对应的圆形会“亮起”，即红色圆点变为更亮的颜色。

![../images/435550_2_En_23_Chapter/435550_2_En_23_Fig3_HTML.jpg](img/435550_2_En_23_Fig3_HTML.jpg)

图 23-3

运行中的测试程序，显示有三个轻触开关被按下

在 `quiz` 文件夹内新建一个名为 `buttontest.py` 的脚本，并输入以下代码：

```python
#!/usr/bin/python3
import pygame, os, sys
from pygame.locals import *
from gpiozero import Button
```

标准 PyGame 导入以及 `gpiozero` 库的导入。

```python
def drawButtonState(surface, button, pos):
    color = 32
    if button.is_pressed:
        color = 192
    pygame.draw.circle(surface, (color, 0, 0), pos, 35)
```

绘制按钮状态。如果按钮被按下，则显示一个亮色圆形。

```python
def drawPlayerState(surface, buttons, startx):
    x = startx
    for b in buttons:
        drawButtonState(surface, b, (x, 240))
        x = x + 80
    return x
```

遍历给定的按钮，检测每个按钮是否被按下。调用 `drawButtonState` 函数。

```python
pygame.init()
fpsClock = pygame.time.Clock()
surface = pygame.display.set_mode((640, 480))
```

初始化 PyGame，创建屏幕和时钟。

```python
player1 = [ Button(4), Button(17), Button(22) ]
player2 = [ Button(5), Button(6), Button(13) ]
```

创建两个按钮列表。每个按钮连接到指定 GPIO 引脚上的轻触开关。

```python
background = (0, 0, 0) # 黑色
while True:
    surface.fill(background)
    for event in pygame.event.get():
        if event.type == QUIT:
            pygame.quit()
            sys.exit()
    x = 80
    x = drawPlayerState(surface, player1, x)
    x = x + 80
    drawPlayerState(surface, player2, x)
    pygame.display.update()
    fpsClock.tick(30)
```

保存并运行程序。按下并保持每个轻触开关。当开关被按下时，屏幕上的彩色圆形应会“亮起”。如果未出现此现象，请检查电路并重新运行程序。

如果电路工作正常，我们就可以进入项目的视觉部分。这需要我们创建一个状态机。

## 有限状态机

游戏中共有五个状态，其转换关系如图 23-4 所示。这五个状态分别是：

![../images/435550_2_En_23_Chapter/435550_2_En_23_Fig4_HTML.png](img/435550_2_En_23_Fig4_HTML.png)

图 23-4

问答游戏的有限状态机（FSM）

*   **启动画面** – 显示欢迎信息

*   **准备界面** – 显示“准备”信息

*   **选择题目** – 从列表中选取新题目

*   **显示题目** – 显示题目、三个选项及倒计时

*   **显示得分** – 显示两位玩家的当前得分

*   **游戏结束** – 与“显示得分”状态相同，但包含指示器显示最终获胜者

由于“显示得分”和“游戏结束”非常相似，我们只需为这两个状态以及“准备界面”和“启动画面”状态各创建一个类。状态之间的转换规则（也称为状态转换）如表 23-1 所示。

表 23-1. 游戏状态、转换规则及对应类

| 状态 | 下一状态 | 类 | 转换条件 |
| --- | --- | --- | --- |
| **启动画面** | 准备界面 | `HeaderTextScreen` | 任意一位玩家按下轻触开关 |
| **准备界面** | 选择题目 | `HeaderTextScreen` | 经过一定时长后自动进入下一状态 |
| **选择题目** | 显示题目 或 游戏结束 | `ChooseQuestion` | 自动进入下一状态。如果没有更多题目，则下一状态为“游戏结束” |
| **显示题目** | 显示得分 | `ShowQuestion` | 倒计时归零或两位玩家均已选择答案后，自动进入下一状态 |
| **显示得分** | 选择题目 | `ShowScore` | 经过一定时长后自动进入下一状态 |
| **游戏结束** | 无 – 游戏结束 | `ShowScore` | 无条件。游戏结束 |

## 制作游戏

除了前面提到的状态类之外，还需要构建一些额外的类，包括：

*   题目反序列化

*   基础状态类

*   游戏运行器

*   UI 辅助类

我们将逐一介绍这些内容。

### 问题

测验题目来源于 Pub Quiz Questions HQ（[`https://pubquizquestionshq.com/`](https://pubquizquestionshq.com/)），这是一个免费开放的题目资源库。题目以网页形式呈现，因此我花了一些时间将它们整理成 JSON 文件。生成的数据文件应保存为 `questions.json`，并放置在 `quiz` 文件夹中：

```
{
"questions":
[
{
"question": "纽约市政厅位于哪个行政区？",
"answer": "曼哈顿",
"answers": [
"皇后区",
"布鲁克林"
]
},
{
"question": "德克萨斯州第一支进入世界大赛的棒球队是哪支？",
"answer": "休斯顿太空人队",
"answers": [
"休斯顿油人队",
"德克萨斯游骑兵队"
]
},
{
"question": "德怀特·D·艾森豪威尔于 1953 年至 1961 年担任总统，他的副总统是谁？",
"answer": "理查德·尼克松",
"answers": [
"约翰·肯尼迪",
"林登·约翰逊"
]
},
{
"question": "自 2000 年 1 月开始的十年间，哪支 NFL 球队最为成功，赢得了 4 次超级碗？",
"answer": "新英格兰爱国者队",
"answers": [
"布法罗比尔队",
"圣迭戈闪电队"
]
},
{
"question": "为什么 1994 年没有举办世界大赛？",
"answer": "球员罢工",
"answers": [
"无人购票",
"棒球禁令"
]
},
{
"question": "兰辛是美国哪个北部州的州府？",
"answer": "密歇根州",
"answers": [
"伊利诺伊州",
"威斯康星州"
]
},
{
"question": "截至 2013 年，美国发行量最大的报纸是《华尔街日报》。它由哪家公司拥有？",
"answer": "新闻集团",
"answers": [
"芝加哥论坛报",
"康泰纳仕"
]
},
{
"question": "空中铁匠乐队成立于哪个城市？",
"answer": "波士顿",
"answers": [
"纽约",
"洛杉矶"
]
},
{
"question": "哪位未来的总统因在 1812 年战争中的角色而声名鹊起，最著名的是在新奥尔良战役中取得决定性胜利？",
"answer": "安德鲁·杰克逊",
"answers": [
"乔治·华盛顿",
"亚伯拉罕·林肯"
]
},
{
"question": "出生于马萨诸塞州，哪位画家的最著名作品是《灰与黑的排列 No.1》？",
"answer": "詹姆斯·阿博特·麦克尼尔·惠斯勒",
"answers": [
"安迪·沃霍尔",
"菲利普·斯塔克"
]
}
]
}
```

JSON 文件格式化为一个对象，其中包含一个名为 `questions` 的列表属性。数组中的每个对象具有以下属性：

*   `Question` – 题目文本
*   `Answer` – 题目的正确答案
*   `Answers` – 错误答案列表

我选择使用一个函数来创建题目数组。该函数从 `questions.json` 文件中加载题目，并填充一个 `Question` 对象列表。

创建一个名为 `questions.py` 的新文件，并输入以下内容：

```python
#!/usr/bin/python3
import json
import random
```

导入 JSON 序列化/反序列化模块。`random` 导入将用于随机打乱题目和答案的顺序。

```python
class Question(object):
    def __init__(self, jsonQuestion):
        self.question = jsonQuestion['question']
        self.answers = jsonQuestion['answers']
        self.answer = jsonQuestion['answer']
        self.answers.append(jsonQuestion['answer'])
        random.shuffle(self.answers)
        index = 0
        for a in self.answers:
            if a == jsonQuestion['answer']:
                self.answerIndex = index
            index = index + 1
```

`Question` 类用于存储题目文本、正确答案以及其他选项。同时还会存储正确答案的索引。这将使判断玩家是否选择了正确答案变得更容易：第一个按钮对应第一个选项，以此类推。为了增加趣味性，每次游戏开始时，答案都会通过 `random.shuffle()` 方法进行打乱。这个便捷的方法会打乱列表中的元素。我们将在接下来的 `loadQuestions()` 函数中看到它的使用。

```python
def loadQuestions(filename):
    f = open(filename)
    questionFile = json.load(f)
    f.close()
```

将题目文件的全部内容加载到内存中。

```python
questions = []
for q in questionFile['questions']:
    questions.append(Question(q))
```

对于文件中的每个题目，创建一个新的 `Question` 类实例，并将其追加到 `questions` 列表中。

```python
random.shuffle(questions)
return questions
```

当所有题目都添加到列表后，再次使用 `random.shuffle()` 方法重新排列题目顺序，以确保每次游戏都不相同。

```python
if __name__ == '__main__':
    questions = loadQuestions("questions.json")
    for q in questions:
        print(q.question)
        print("Answer index %d" % q.answerIndex)
        for a in q.answers:
            if a == q.answer:
                print("\t* %s" % a)
            else:
                print("\t%s" % a)
```

为了测试代码是否能运行，我在文件底部添加了一个测试桩。它会加载 `questions.json` 文件并显示题目和答案。正确答案会用星号（*）标记。

保存文件并运行它。在运行之前，你需要添加执行权限：

```bash
$ chmod +x questions.py
$ ./questions.py
```

你应该会在屏幕上看到一系列题目。如果没有看到，请检查代码。

### UI 辅助类

UI 辅助类包含在一个单独的文件中。这些类包括：

*   `Text` – 基础文本组件
*   `Question` – 显示问题和答案
*   `Countdown` – 显示一个从 30 秒倒计时到 0 的进度条

创建一个名为 `ui.py` 的新文件，并输入以下文本：

```python
import pygame
from pygame.locals import *
```

导入 PyGame 模块。

```python
class Text(object):
    def __init__(self, size, colour):
        self.size = size
        self.colour = colour
        self.font = pygame.font.Font(None, size)
    def draw(self, surface, msg, pos, centred = False):
        x, y = pos
        tempSurface = self.font.render(msg, True, self.colour)
        if centred:
            x = x - tempSurface.get_width() / 2
            y = y + tempSurface.get_height() / 4
        pos = (x, y)
        surface.blit(tempSurface, pos)
```

`Text` 类是对现有 PyGame Font 类的封装。它使得在屏幕上定位文本更加容易，并提供了一种便捷的方式将文本绘制到特定点的居中位置。

```python
class QuestionText(object):
    def __init__(self):
        self.questionText = Text(32, (255, 255, 0))
        self.answerText = Text(32, (255, 255, 255))
        self.disabledText = Text(32, (56, 56, 56))
```

`QuestionText` 类的构造函数。它创建了三个独立的 `Text` 实例：一个用于问题文本，一个用于答案文本，一个用于禁用状态。当回合结束时，正确答案会被高亮显示。禁用文本用于绘制两个错误答案。

```
def draw(self, surface, question, answer, answers, showAnswer = False):
y = 64
maxWidth = 60
lineHeight = 32
if len(question) > maxWidth:
question.split(" ")
temp = ""
for word in question:
temp = temp + word
if len(temp) > maxWidth:
pos = (400, y)
self.questionText.draw(surface, temp, pos, True)
temp = ""
y = y + lineHeight
self.questionText.draw(surface, temp, (400, y), True)
else:
self.questionText.draw(surface, question, (400, y), True)
```

如果问题文本长度超过屏幕宽度，它会被拆分成单独的单词。每个单词被添加到一个列表中，直到达到最大宽度。然后将该文本绘制到屏幕上。接着处理剩余的文本，直到整个问题显示完毕。如果问题文本长度小于屏幕宽度，则正常显示。

```
y = y + lineHeight * 2
label = "A"
for a in answers:
font = self.answerText
if showAnswer and a != answer:
font = self.disabledText
font.draw(surface, "%s. %s" % (label, a), (100, y), False)
labelChar = ord(label)
labelChar = labelChar + 1
label = chr(labelChar)
y = y + 40
```

每个答案前面都会加上 A、B 或 C 作为前缀。为了实现这种“效果”，我们首先需要将当前标签转换为数字——这就是 `ord()` 函数的作用。它会查询 ASCII（美国信息交换标准代码）表，并根据字符返回一个数字。循环第一次运行时，`label = 'A'`，因此 `ord()` 会返回 65，因为 'A' 在 ASCII 表中的位置是 65。该值递增以获取下一个字符，因此 65 会变成 66，然后使用 `chr()` 函数将其转换为字符。ASCII 中的 66 是 'B'。

```
class Countdown(object) :
def __init__(self, seconds, pos, width, height, innerColour, borderColour, text):
self.maxSeconds = seconds
self.seconds = seconds
self.pos = pos
self.width = width
self.height = height
self.finished = False
self.text = text
self.innerColour = innerColour
self.borderColour = borderColour
self.fullRect = Rect(pos, (width, height))
self.rect = Rect(pos, (width, height))
```

这个构造函数相当长！这些参数将用于绘制倒计时指示器，其形状为一个进度条，在屏幕上停留的时间越长，进度条就越短。

```
def draw(self, surface):
pygame.draw.rect(surface, self.innerColour, self.rect)
pygame.draw.rect(surface, self.borderColour, self.fullRect, 2)
```

为了绘制进度条，我们将使用 PyGame 提供的 `draw.rect()` 方法。它可以通过两种方式之一绘制：填充或带边框。进度条的“内部”将绘制为填充矩形，而进度条的“外部”将绘制为带边框的矩形。

倒计时的当前大小由 `self.rect` 决定，完整的矩形 `self.fullRect` 则绘制在其上方，如图 23-5 所示。

![../images/435550_2_En_23_Chapter/435550_2_En_23_Fig5_HTML.png](img/435550_2_En_23_Fig5_HTML.png)

图 23-5

问答游戏的进度条

```
x, y = self.pos
x = x + self.width / 2
pos = (x, y)
self.text.draw(surface, "%02d" % self.seconds, pos, True)
```

剩余的秒数绘制在进度条上方。

```
def reset(self):
self.finished = False
self.seconds = self.maxSeconds
```

每次显示问题时重置倒计时。

```
def update(self, deltaTime):
if self.seconds == 0:
return
self.seconds = self.seconds - deltaTime
if self.seconds < 0:
self.seconds = 0
self.finished = True
progressWidth = self.width * (self.seconds / self.maxSeconds)
self.rect = Rect(self.pos, (progressWidth, self.height))
```

通过递减 `self.seconds` 中的当前秒数来更新倒计时。如果秒数达到 0，则不进行更新。如果计时器归零，则将 `self.finished` 设置为 True。最后，计算进度条内部部分的当前宽度，并存储以供 `draw()` 方法使用。

保存文件。

### 游戏运行器与基础状态类

游戏运行器是一个非常基础的框架类，它允许游戏在不同状态之间进行转换。为了创建一个可编程的接口，需要创建一个基础状态类。这也将作为所有其他状态类的基础。

`NullState` 类将为游戏 FSM（有限状态机）中的其他状态提供基础。`GameRunner` 类将：

*   初始化 PyGame

*   更新当前状态

*   绘制当前状态

游戏更新方法也将在不同状态之间进行转换。我们稍后将编写一个程序的主入口点，用于创建 `GameRunner` 类的实例。

创建一个名为 `gamerunner.py` 的新文件，并输入以下内容：

```
import pygame
from pygame.locals import *
```

PyGame 的导入。

```
class NullState(object):
def update(self, deltaTime):
return None
def draw(self, surface):
pass
def onEnter(self):
pass
def onExit(self):
pass
```

`NullState` 类是游戏中其他状态的基础。它包含四个方法，用于：

*   更新

*   绘制

*   通知状态正在进入

*   通知状态正在退出

```
class GameRunner(object):
def __init__(self, dimensions, title, backColour, initialState):
self.state = initialState
self.clock = pygame.time.Clock()
self.backColour = backColour
self.surface = pygame.display.set_mode(dimensions)
pygame.display.set_caption(title)
```

初始化 PyGame 并创建一个时钟。这会创建显示窗口并设置窗口标题。

```
def update(self):
deltaTime = self.clock.tick(30) / 1000.0
if self.state != None:
self.state = self.state.update(deltaTime)
return self.state
```

计算上次运行此方法到现在的时间，并存储在 `deltaTime` 中。时间以毫秒为单位，因此要将其转换为秒，我们除以 1000。调用当前状态的 `update()` 方法。状态的 `update()` 方法返回要转换到的下一个状态。当前状态被返回给调用者。调用者将是稍后编写的主程序。

```
def draw(self):
self.surface.fill(self.backColour)
if self.state != None:
self.state.draw(self.surface)
pygame.display.update()
```

这会清除主表面，让当前状态在其上绘制自身，然后更新显示。

保存文件。
```

### 玩家输入

没有玩家输入的话，我们就是在制作电影了！在本游戏中，玩家输入通过`PlayerController`类来捕获。该类还包含玩家的当前得分。创建一个名为`playercontroller.py`的新文件，并输入以下文本：

```python
from gpiozero import Button
```

导入`gpiozero`库。

```python
class PlayerController(object):
    def __init__(self, pins):
        self.buttons = []
        self.score = 0
        for pin in pins:
            self.buttons.append(Button(pin))
```

`PlayerController`类的构造函数。注意，它会根据传入的`pins`列表创建一个按钮列表。

```python
def anyButton(self):
    for button in self.buttons:
        if button.is_pressed:
            return True
    return False
```

判断是否有任何按钮被按下的方法。

```python
def playerChoice(self):
    index = 0
    for button in self.buttons:
        if button.is_pressed:
            return index
        index = index + 1
    return -1
```

判断玩家答案选择的方法。如果玩家未做出选择，此方法返回 –1；否则返回玩家按下的按钮在`self.buttons`列表中的索引。

### 状态类

将为游戏中的状态创建以下类：

*   `ChooseQuestion`

*   `HeaderTextScreen`

*   `ShowQuestion`

*   `ShowScore`

每个游戏状态都是*可重入的*。这意味着该状态在程序执行期间可以运行任意多次。每个状态通过调用`onEnter()`方法被告知进入，通过调用`onExit()`方法被告知不再是当前状态。

当您创建自己的状态时，状态的设置代码应在`onEnter()`方法中执行，而拆卸（清理）操作应在`onExit()`方法中执行。

#### 区分状态与类

有限状态机（FSM）的状态是*类的一个实例*。无需仅仅因为代表不同状态就创建多个执行相同或类似操作的类。在本游戏中，有两个地方使用了相同的类：

*   `HeaderTextScreen` – 由“准备”和“启动画面”状态使用

*   `ShowScore` – 由“显示分数”和“游戏结束”状态使用

当我们创建主文件时，将再次讨论此主题。

#### 维护游戏状态

游戏的当前状态分为两部分：当前正在执行的动作以及该动作正在处理的数据。数据存储在当前问题和每个玩家的控制器中。我们已经为玩家（`PlayerController`）创建了单独的类，但还需要为当前问题创建一个类。创建一个名为`currentquestion.py`的新文件。此文件内部将包含当前显示问题的类定义。此信息将由`ChooseQuestion`状态修改，并由`ShowQuestion`状态显示。

需要注意的是，正如我们稍后将看到的，其他状态*不需要知道当前问题*，因此不会获得这些数据。

在`currentquestion.py`中输入以下代码：

```python
class CurrentQuestion(object):
    def __init__(self):
        self.question = ""
        self.answer = ""
        self.answerIndex = -1
        self.answers = []
```

就是这样；它只包含当前问题的信息。保存文件。

#### ChooseQuestion 类

`ChooseQuestion`状态负责选择问题。创建一个名为`choosequestion.py`的新文件。此类将用于从问题列表中选择当前问题。

```python
from gamerunner import NullState
```

`ChooseQuestion`类继承自`NullState`，因此我们必须将`NullState`导入此文件。

```python
class ChooseQuestion(NullState):
    def __init__(self, nextState, gameOverState, currentQuestion, questions):
        self.questions = questions
        self.nextState = nextState
        self.gameOverState = gameOverState
        self.current = -1
        self.currentQuestion = currentQuestion
```

构造函数接受四个参数。第一个是如果还有下一个问题时要转换到的默认游戏状态。从表 23-1 中可以看出，这通常是“显示问题”状态。但是，如果达到“游戏结束”条件，游戏将转换到`gameOverState`状态。

`currentQuestion`是*维护游戏状态*中讨论的游戏状态实例。最后一个参数是从包含问题的 JSON 文件加载的`Question`实例列表。

```python
def update(self, deltaTime):
    self.current = self.current + 1
    if self.current == len(self.questions):
        self.currentQuestion.question = ""
        self.currentQuestion.answer = ""
        self.currentQuestion.answerIndex = -1
        self.currentQuestion.answers = []
        return self.gameOverState
    else:
        question = self.questions[self.current]
        self.currentQuestion.question = question.question
        self.currentQuestion.answer = question.answer
        self.currentQuestion.answers = question.answers
        self.currentQuestion.answerIndex = question.answerIndex
        return self.nextState
```

索引`self.current`递增。如果该值等于`self.questions`的长度，则游戏结束。否则，设置当前问题的数据并返回`nextState`。

`ChooseQuestion`类没有`draw()`方法，因此我们无需在此处为其添加重写方法；`NullState`已经提供了一个基本的`draw()`方法。保存文件。

#### HeaderTextScreen 类

`HeaderTextScreen`由“启动画面”和“准备”状态使用，用于向玩家显示信息性文本。在启动画面的情况下，会显示游戏名称以及“按任意按钮”以继续。在“准备”状态下，会显示文本“准备”。这两种状态的区别在于，启动画面需要玩家输入，而“准备”实例会在设定时间后自动转换到下一个状态。

创建一个名为`headertextscreen.py`的新文件，并输入以下文本：

```python
from ui import *
from playercontroller import *
from gamerunner import NullState
```

所需的导入。

```python
class HeaderTextScreen(NullState):
    def __init__(self, nextState, player1, player2, waitTime = 0):
        self.nextState = nextState
        self.player1 = player1
        self.player2 = player2
        self.big = Text(128, (255, 192, 0))
        self.small = Text(36, (255, 255, 255))
        self.waitTime = waitTime
        self.currentTime = 0
        self.header = ""
        self.subHeader = ""
```

构造函数接受四个参数：下一个状态、玩家控制器以及等待时间。如果等待时间为零，则假定需要玩家交互，即其中一位玩家必须按下按钮才能进入下一个状态。

```python
def setHeader(self, header):
    self.header = header
```

设置标题文本。

```python
def setSub(self, subHeader):
    self.subHeader = subHeader
```

设置副标题文本。

```python
def setNextState(self, nextState):
    self.nextState = nextState
```

设置下一个状态。

```
def update(self, deltaTime):
    if self.waitTime > 0:
        self.currentTime = self.currentTime + deltaTime
        if self.currentTime >= self.waitTime:
            return self.nextState
    elif self.player1.anyButton() or self.player2.anyButton():
        return self.nextState
    return self
```

执行状态转换。如果 `self.waitTime` 大于零，则为自动倒计时版本；否则为用户控制版本。

```
def draw(self, surface):
    self.big.draw(surface, self.header, (400, 200), True)
    self.small.draw(surface, self.subHeader, (400, 300), True)
```

保存文件。

### ShowQuestion 类

“显示问题”状态会展示当前问题、答案以及一个倒计时。当倒计时归零（从 30 秒开始）或两位玩家都做出选择后，状态将转换到下一个状态。该状态使用了“PlayerController”；每位玩家对应一个控制器，以及一个“CurrentQuestion”实例。

创建一个名为 `showquestion.py` 的新文件，并输入以下文本：

```
from gamerunner import NullState
from ui import Text, QuestionText, Countdown
```

导入 `gamerunner` 文件以获取 `NullState` 类。该类使用了来自 `ui` 的 `Text`、`Countdown` 和 `QuestionText` 类。

```
class ShowQuestion(NullState):
    def __init__(self, nextState, currentQuestion, player1, player2):
        self.nextState = nextState
        self.player1 = player1
        self.player2 = player2
        self.player1Choice = -1
        self.player2Choice = -1
        self.currentQuestion = currentQuestion
        self.showAnswer = False
        self.endCount = 3
        self.questionText = QuestionText()
        text = Text(32, (255, 255, 255))
        self.countdown = Countdown(30, (80, 560), 640, 32, (128, 0, 0), (255, 0, 0), text)
```

`ShowQuestion` 的构造函数接收四个参数：要转换到的下一个状态、当前问题实例，以及用于获取输入的两个玩家控制器。

```
def calcScore(self):
    if self.player1Choice == self.currentQuestion.answerIndex:
        self.player1.score = self.player1.score + 1
    if self.player2Choice == self.currentQuestion.answerIndex:
        self.player2.score = self.player2.score + 1
```

用于计算玩家得分的辅助函数。

```
def update(self, deltaTime):
    if self.player1Choice == -1:
        p1 = self.player1.playerChoice()
        if p1 >= 0:
            self.player1Choice = p1
    if self.player2Choice == -1:
        p2 = self.player2.playerChoice()
        if p2 >= 0:
            self.player2Choice = p2
    if self.player1Choice >= 0 and self.player2Choice >= 0:
        self.showAnswer = True
    if not self.showAnswer:
        self.countdown.update(deltaTime)
        if self.countdown.finished:
            self.showAnswer = True
    else:
        self.endCount = self.endCount - deltaTime
        if self.endCount <= 0:
            self.calcScore()
            return self.nextState
    return self
```

`update` 方法在 `self.showAnswer` 为 `False` 时更新倒计时。当倒计时归零或两位玩家都做出选择后，`self.showAnswer` 会被设为 `True`。一旦玩家选择了答案，就不能再更改。

```
def draw(self, surface):
    self.questionText.draw(surface, self.currentQuestion.question, self.currentQuestion.answer, self.currentQuestion.answers, self.showAnswer)
    if not self.showAnswer:
        self.countdown.draw(surface)
```

绘制问题和答案，`self.showAnswer` 字段的值会被传递给 `questionText` 的 `draw()` 方法，以高亮显示正确答案。如果倒计时处于激活状态，则显示它。

```
def onExit(self):
    self.endCount = 3
    self.showAnswer = False
    self.countdown.reset()
```

在退出时清理当前状态。

```
def onEnter(self):
    self.player1Choice = -1
    self.player2Choice = -1
```

在进入状态时设置玩家数据。

保存文件。

### ShowScore 类

“显示分数”和“游戏结束”状态都共享此类。在每个问题之间，会显示玩家的分数。当显示“游戏结束”画面时，会显示分数以及“获胜者”或“平局”信息。“获胜者”标签会显示在赢得游戏的玩家下方。

对于这个文件，我创建了一个简单的测试桩来验证屏幕上文本的位置。

创建一个名为 `showscore.py` 的新文件，并输入以下文本：

```
#!/usr/bin/python3
import pygame
from pygame.locals import *
from gamerunner import NullState
from ui import Text
```

`ShowScore` 类所需的导入。

```
class ShowScore(NullState):
    def __init__(self, nextState, player1, player2, showWinner = False):
        self.nextState = nextState
        self.player1 = player1
        self.player2 = player2
        self.counter = 3
        self.showWinner = showWinner
        self.scoreText = Text(300, (255, 255, 0))
        self.playerText = Text(128, (255, 255, 255))
```

`ShowScore` 构造函数接收四个参数。第一个是要转换到的下一个状态，接下来是第一位和第二位玩家的控制器。这些参数用于访问 `PlayerController` 类中的 `score` 字段。最后，`showWinner` 参数用于根据所有问题问完后的游戏结束状态，显示“获胜者”或“平局”。

```
def update(self, deltaTime):
    self.counter = self.counter - deltaTime
    if self.counter <= 0:
        return self.nextState
    return self
```

分数屏幕只显示特定的一段时间。一旦时间到期，状态就会转换到下一个。

```
def draw(self, surface):
    self.playerText.draw(surface, "Player 1", (200, 85), True)
    self.playerText.draw(surface, "Player 2", (600, 85), True)
    self.scoreText.draw(surface, str(self.player1.score), (200, 150), True)
    self.scoreText.draw(surface, str(self.player2.score), (600, 150), True)
    if self.showWinner:
        winner = "WINNER!"
        pos = 200
        if self.player1.score == self.player2.score:
            winner = "TIE!"
            pos = 400
        elif self.player2.score > self.player1.score:
            pos = 600
        self.playerText.draw(surface, winner, (pos, 400), True)
```

绘制屏幕。

```
def onEnter(self):
    self.counter = 3
```

进入状态时，将当前计数器设置为 3 秒。

```
if __name__ == '__main__':
    import sys
    class P(object):
        def __init__(self, s):
            self.score = s
    pygame.init()
    fpsClock = pygame.time.Clock()
    surface = pygame.display.set_mode((800, 600))
    score = ShowScore(None, P(55), P(10), True)
    background = (0, 0, 0) # 黑色
    while True:
        surface.fill(background)
        for event in pygame.event.get():
            if event.type == QUIT:
                pygame.quit()
                sys.exit()
        deltaTime = fpsClock.tick(30) / 1000.0
        score.draw(surface)
        pygame.display.update()
```

测试桩。这将显示一个“游戏结束”状态。保存并运行文件即可看到。如果你想看到“显示分数”屏幕，请将这一行：

```
score = ShowScore(None, P(55), P(10), True)
```

改为：

```
score = ShowScore(None, P(55), P(10))
```

#### 主文件

主文件实际上只有几行代码，其中大部分是用于设置有限状态机。创建一个名为 `quiz.py` 的新文件，并输入以下文本：

```
#!/usr/bin/python3
import pygame
from gamerunner import GameRunner
from questions import *
from headertextscreen import HeaderTextScreen
from choosequestion import ChooseQuestion
from playercontroller import PlayerController
from showquestion import ShowQuestion
from showscore import ShowScore
from currentquestion import CurrentQuestion
```

程序的所有导入部分。

```
pygame.init()
player1 = PlayerController([4, 17, 22])
player2 = PlayerController([5, 6, 13])
currentQuestion = CurrentQuestion()
```

初始化 PyGame 并设置存储在 `PlayerController` 实例以及 `CurrentQuestion` 实例中的游戏状态数据。

```
questions = loadQuestions("questions.json")
```

从 JSON 文件加载问题。

```
showQuestion = ShowQuestion(None, currentQuestion, player1, player2)
gameOver = ShowScore(None, player1, player2, True)
chooseQuestion = ChooseQuestion(showQuestion, gameOver, currentQuestion, questions)
showScore = ShowScore(chooseQuestion, player1, player2)
showQuestion.nextState = showScore
```

`ShowQuestion`、`ShowScore` 和 `ChooseQuestion` 类用于构建游戏中使用的某些状态。由于状态的创建方式，无法为 `ShowQuestion` 设置初始状态，因此手动设置了 `showQuestion` 实例的 `nextState`，并将 `None` 传递给了 `ShowQuestion` 的构造函数。

```
interstitial = HeaderTextScreen(chooseQuestion, player1, player2, 3)
interstitial.setHeader("准备就绪！")
interstitial.setSub("")
splashScreen = HeaderTextScreen(interstitial, player1, player2)
splashScreen.setHeader("问答游戏！")
splashScreen.setSub("按任意按钮开始")
```

用于“准备就绪！”和启动画面的过渡（游戏间隙）屏幕。请注意，我们没有为启动画面和“准备就绪！”创建单独的类，它只是使用了 `HeaderTextScreen` 的两个不同实例。

当我们从一个状态转换到另一个状态时，我们是从一个类的*实例*转换到另一个类的实例。因此，无需为每个状态编写完全独立的类。

```
game = GameRunner((800, 600), "问答游戏", (0, 0, 0), splashScreen)
```

游戏运行器的实例被设置为一个 800×600 大小的窗口，背景为黑色 (0, 0, 0)，初始状态为启动画面实例 `splashScreen`。

```
lastState = None
while game.state != None:
    nextState = game.update()
    if nextState != lastState:
        if game.state != None:
            game.state.onExit()
        if nextState != None:
            nextState.onEnter()
    lastState = nextState
    game.draw()
pygame.quit()
```

主程序循环包括调用游戏的 `update()` 和 `draw()` 方法。可以说这个循环应该放在 `GameRunner` 的 `run()` 方法中，毕竟它的名字里就有“运行”。我将把这个留作给读者您的练习：在 `GameRunner` 上创建一个名为 `run()` 的方法来运行这个循环。

保存文件。

## 玩游戏

要玩游戏，您需要一个对手；毕竟这是一个沙发问答游戏。在沙发上坐好，然后运行 `quiz.py` 文件。您需要设置该文件的执行位：

```
$ chmod +x quiz.py
```

然后运行它：

```
$ ./quiz.py
```

游戏开始后，你们中的一人按下面包板上的按钮来开始问答。尝试回答出现的每个问题。如果您在 30 秒超时内没有回答，您将失去该分数。游戏结束时得分最高的人获胜。祝你好运！

## 结论

这是一个有趣的游戏，展示了如何构建与电子元件交互的基于 PyGame 的游戏。您可以重写早期项目（如打砖块、贪吃蛇和太空入侵者）的输入例程，使用轻触开关代替电脑按键进行输入。