# 19. 有限状态机

状态可以描述为程序或实体的一种状况。有限则意味着程序或实体只能由固定数量的状态来定义。实体由一系列规则控制，这些规则决定了程序或实体接下来应进入哪个状态。

有限状态机在视频游戏中用于人工智能（AI），也用于菜单系统和整体游戏状态。

## 游戏状态

游戏是一种计算机程序，具有独特、离散且分门别类的状态，例如：启动画面、游戏进行中、游戏结束、主菜单和选项菜单。每个部分都可以视为一个独立的状态。

## 菜单系统

用于控制游戏各个方面的菜单系统也可以划分为独立的状态，例如：主菜单、显示选项、控制选项和声音选项。这些都是独立的状态。

## 非玩家角色人工智能

这是有限状态机（FSM）最常见的用途，也是大多数人联想到 FSM 的方面。在基本层面上，玩家遇到的每个敌人都附带一个有限状态机。所谓“附带”，是指它通过成员变量（例如`self.fsm`）引用了一个有限状态机。

敌人的 FSM 可以独立运行，也可以有一个总体的“群体 AI”来控制一系列敌人。例如，你可能拥有十个敌人，但“群体 AI”会控制其中多少个敌人用于攻击玩家，多少个会“逃跑”等。

具体来说，我们以一名守卫为例。他可能有两种状态：巡逻和攻击。守卫保持在巡逻状态，直到敌人（玩家）进入一定范围（比如 50 个单位），然后切换到攻击状态。

FSM 通常用图表来描述。每个方块代表一个状态，每个箭头显示规则和转换方向。也就是说，如果满足该规则，箭头指向实体应使用的状态。见图 19-1。

![../images/435550_2_En_19_Chapter/435550_2_En_19_Fig1_HTML.png](img/435550_2_En_19_Fig1_HTML.png)

图 19-1.

展示敌人 AI 简单两状态巡逻/攻击的有限状态机

如果守卫处于巡逻状态，且玩家进入近战范围，守卫将切换到攻击状态。这无疑会包含攻击玩家的代码。同样，如果守卫处于攻击状态，且玩家移出近战范围，它将转换回巡逻状态。

## 一个有限状态机示例

这个示例展示了一个三状态的 FSM。每个状态都有以下方法：

*   `enter()`

*   `exit()`

*   `update()`

有一个 FSM 管理器控制程序的当前状态。该管理器有两个方法：

*   `changeState()`

*   `update()`

`changeState()`方法将实体从一个状态转换到另一个状态，而`update()`方法则调用当前状态的`update()`方法。

在下一节中，我们将创建一个示例有限状态机（FSM）。在`pygamebook`文件夹内创建一个名为`ch19`的新文件夹。在`ch19`文件夹内，创建一个名为`fsm.py`的新 Python 文件。完成后，你将看到以下输出：

```
进入状态一
来自状态一的问候！
来自状态一的问候！
来自状态一的问候！
来自状态一的问候！
来自状态一的问候！
退出状态一
进入状态二
来自状态二的问候！
来自状态二的问候！
来自状态二的问候！
来自状态二的问候！
来自状态二的问候！
退出状态二
进入退出状态
正在退出...
```

如果没有看到，请重新检查你的代码。

### 有限状态机管理器

有限状态机管理器的类定义如下。请务必显式地输入它（以及其余代码！）。之后你可以随意修改任何内容，但首先请完全按照所见的代码输入。

FSM 管理器控制实体的当前状态。在我们的示例中，将有三个状态。前两个状态显示“hello”消息，最后一个状态退出应用程序。转换规则如下图 19-2 所示。

![../images/435550_2_En_19_Chapter/435550_2_En_19_Fig2_HTML.png](img/435550_2_En_19_Fig2_HTML.png)

图 19-2.

FSM 示例状态机，展示转换过程

当计数达到零时，`StateOne`转换为`StateTwo`。当计数达到零时，`StateTwo`转换为`StateQuit`。`StateQuit`调用 Python 的`exit()`方法来退出应用程序。

```
class FsmManager:
def __init__(self):
self.currentState = None
```

当前状态被设置为`None`。我们将在下面程序的主部分显式调用`changeState()`方法。

```
def update(self):
if (self.currentState != None):
self.currentState.update()
```

`update()`方法检查我们是否有一个当前状态，如果有，则调用它的`update()`方法。请注意，这里我们使用了 Python 的鸭子类型。

```
def changeState(self, newState):
if (self.currentState != None):
self.currentState.exit()
```

当我们改变状态时，我们希望在转换到新状态之前，给当前状态一个“关闭”或“清理”的机会。`exit()`方法正是做这件事的，或者至少，这取决于实现该状态的开发者将想要放入`exit()`方法中的代码。

```
self.currentState = newState
self.currentState.enter()
```

类似地，当我们进入一个新状态时，我们需要让该状态知道这个事件已经发生。如果每个状态的开发者想要对该事件做出响应，他们会在`enter()`方法中放置代码。

```
class StateOne:
```

通常来说，除了屏幕上显示的文本消息不同之外，`StateOne`和`StateTwo`之间几乎没有区别。

```
class StateOne:
def __init__(self, fsm):
self.count = 5
self.fsm = fsm
self.nextState = None
```

我们将在程序的主部分设置`nextState`字段。这是当前状态将要转换到的下一个状态。还有更复杂的 FSM 系统，它们将规则应用于各种状态，从而形成更灵活的系统。作为一个简单的例子，我们将规则内置于每个状态中。

```
def enter(self):
print("Entering State One")
```

`enter()`方法用于为当前状态设置各种值。在这个例子中，我们只是向屏幕输出一条消息。

```
def exit(self):
print("Exiting State One")
```

`exit()`方法可用于在转换到新状态之前清理当前状态。在这个例子中，我们显示一条简单的消息。

```
def update(self):
print("Hello from StateOne!")
self.count -= 1
if (self.count == 0):
fsm.changeState(self.nextState)
```

`update()`方法由 FSM 管理器调用。在我们的示例中，我们进行倒计时，直到计数达到零，然后转换到下一个状态。

```
class StateTwo:
def __init__(self, fsm):
self.count = 5
self.fsm = fsm
self.nextState = None
def enter(self):
print("Entering State Two")
def exit(self):
print("Exiting State Two")
def update(self):
print("Hello from StateTwo!")
self.count -= 1
if (self.count == 0):
fsm.changeState(self.nextState)
```

`StateOne`和`StateTwo`没有太大区别。退出状态也非常简单；它只是退出应用程序。

```
class StateQuit:
def __init__(self, fsm):
self.fsm = fsm
def enter(self):
print("Entering Quit")
def exit(self):
print("Exiting Quit")
def update(self):
print("Quitting...")
exit()
```

我们不需要更新任何变量；此时我们只是退出应用程序。

```
fsm = FsmManager()
stateOne = StateOne(fsm)
stateTwo = StateTwo(fsm)
stateQuit = StateQuit(fsm)
```

这里我们创建了 FSM 管理器和各个状态。每个状态都将 FSM 管理器作为构造函数的一个参数。

```
stateOne.nextState = stateTwo
stateTwo.nextState = stateQuit
```

为`stateOne`和`stateTwo`分配了下一个状态。`StateOne`的下一个状态是`stateTwo`，`stateTwo`的下一个状态是`stateQuit`。

```
fsm.changeState(stateOne)
```

我们将 FSM 管理器的初始状态设置为 `StateOne`。

```
while True:
    fsm.update()
```

我们的 `while` 循环非常简单；只需调用 FSM 管理器的 `update()` 方法。仅此而已。我们的状态从那里开始处理程序流程。

保存并运行该文件，你应该会看到我们在本章开头展示的输出。

## 结论

任何面向对象模式的目标都是使类和主程序尽可能小。这减少了你必须为特定类阅读的代码量，使其更容易理解。每个类应该只有一个目的。我们的 FSM 管理器类只有一个目的：运行当前选定的状态。每个状态也只有一个目的：执行某些操作，直到规则改变，然后转换到一个新状态。

FSM 非常适合人工智能（AI），因为你可以基于已知标准设计相当复杂的交互：用户是否在武器射程内？我能否开火？玩家能看到我吗？等等，等等。

你也可以使用 FSM 来控制程序状态。让我们以一个典型游戏应用程序的流程为例。见图 19-3。

![../images/435550_2_En_19_Chapter/435550_2_En_19_Fig3_HTML.png](img/435550_2_En_19_Fig3_HTML.png)

图 19-3.

游戏的 FSM

入口状态是 `SplashScreen`，该屏幕在 3 秒后转换到主菜单。主菜单给用户两个选择：玩游戏或退出到操作系统。如果用户正在玩游戏并死亡，游戏会转换到 `GameOver` 状态。它在此状态停留 3 秒，之后，游戏转换到 `MainMenu` 状态。

我们的下一个项目“Invaders”将把我们关于模型-视图-控制器（MVC）和有限状态机（FSM）的知识结合起来。