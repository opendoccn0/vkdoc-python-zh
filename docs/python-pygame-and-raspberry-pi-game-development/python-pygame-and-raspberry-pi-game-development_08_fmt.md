# 8. 综合实践：井字棋

在我们开始学习 PyGame 以及如何创建街机风格游戏之前，我们应该退一步，将前几章所学的内容应用到一款简单的 ASCII 控制台井字棋游戏中——这是一款双人游戏。

## 游戏规则

对于那些之前没玩过井字棋的人，以下是规则：

在一张纸上画一个有九个格子的棋盘，人们通常通过画两条平行的水平线，再画两条平行且垂直于水平线的垂直线，形成一个井号（#）形状（图 8-1）。

![../images/435550_2_En_8_Chapter/435550_2_En_8_Fig1_HTML.png](img/435550_2_En_8_Fig1_HTML.png)

图 8-1. 井字棋棋盘布局

第一位玩家使用标记 X，第二位玩家使用标记 O。从 X 开始，每位玩家将自己的标记放在棋盘的一个格子上。一个格子只能放置一个标记！当一位玩家放置的标记在水平、垂直或对角线上形成三个连成一线时，游戏结束，如图 8-2 中的示例所示。

![../images/435550_2_En_8_Chapter/435550_2_En_8_Fig2_HTML.png](img/435550_2_En_8_Fig2_HTML.png)

图 8-2. 井字棋棋盘上的获胜连线

## 程序结构

程序将按以下通用部分进行布局：

*   变量声明与初始化——创建变量并赋予初始值
*   显示欢迎信息——简单的文本，说明程序的功能及游戏玩法
*   显示棋盘
*   获取玩家输入——玩家希望将棋子放在棋盘上的哪个位置
*   测试输入的有效性——如果输入无效，则持续询问玩家
*   将棋子放置在棋盘上
*   检查玩家是否获胜——如果获胜，显示祝贺信息并结束游戏
*   如果仍有空位可放置棋子，则跳回“显示棋盘”步骤

在本程序中，我们将使用 `while` 循环和 `if` 语句。`while` 循环将在仍有空位或无人获胜时保持游戏进行。`if` 语句将用于判断是否有赢家或玩家的输入是否有效。

## 变量

我们需要在程序运行时存储数据的地方，并需要决定将使用哪些变量。表 8-1 显示了将声明的变量及其用途。

表 8-1. 声明的变量

| 变量 | 用途 |
| --- | --- |
| `board` | 初始包含字符 1 到 9，将存储棋盘上 X 和 O 标记的位置，并用于在屏幕上绘制棋盘 |
| `currentToken` | 当前标记，即当前玩家，将包含 X 或 O |
| `winningToken` | 控制变量之一，用于在所有玩家回合中保持游戏进行。当设置为 X 或 O 时，程序将退出 |
| `slotsFilled` | 有可能无人获胜——这有时被称为“猫局”。在这种情况下，如果无法再进行其他移动，我们需要一种退出 `while` 循环的方法。每当玩家移动时，此第二个控制变量将递增 |

## 游戏

在“pygamebook”文件夹内创建一个名为“ch8”的新文件夹。在“ch8”文件夹内创建一个名为“tictactoe.py”的新文件。在 Python IDLE 中打开该文件，并输入以下文本。我会在代码中添加注释，以帮助说明代码的功能。

```python
#!/usr/bin/python
#
# 程序:      井字棋示例
# 作者:      Sloan Kelly
```

头部信息非常有用，因为它可以快速识别该程序或脚本的用途以及编写者。

```python
board = ['1', '2', '3', '4', '5', '6', '7', '8', '9']
currentToken = 'X'
winningToken = ""
slotsFilled = 0
```

程序使用的变量被声明并初始化。`board` 变量包含一个字符串数组，其中包含符号 1 到 9。这些符号有两个用途：向玩家显示他们可以输入的数字，以及让程序判断某个格子是否已被棋子占用。

`currentToken` 被设置为第一位玩家的棋子，`winningToken` 和 `slotsFilled` 分别被设置为默认值空字符串（`""`）和 0。后两个变量用于控制游戏，确保在没有赢家且棋盘上还有空格可填时，游戏能持续进行。

```python
print ("Tic-Tac-Toe by Sloan Kelly")
print ("Match three lines vertically, horizontally or diagonally")
print ("X goes first, then O")
```

程序会向玩家显示一些基本信息。这些信息让玩家了解程序名称、作者以及一些基本游戏规则。

```python
while winningToken == "" and slotsFilled < 9:
```

这是一个哨兵 `while` 循环的示例，它确保在无人获胜且还有空格可填时，游戏能持续运行。

```python
print("\n")
print("%s|%s|%s" % (board[0], board[1], board[2]))
print("-+-+-")
print("%s|%s|%s" % (board[3], board[4], board[5]))
print("-+-+-")
print("%s|%s|%s" % (board[6], board[7], board[8]))
```

向玩家显示棋盘。随着时间的推移，棋盘上的条目会逐渐被 X 和 O 填满，但在第一回合，棋盘上显示的是数字 1 到 9。玩家随后会输入那个数字，我们需要将其减 1，因为在 Python 中数组索引从 0 开始，而不是从 1 开始。

另外——别忘了缩进！

```python
pos = -1
while (pos == -1):
```

这个 `while` 循环会在玩家为格子选择了无效值时，让玩家停留在循环内。

```python
pos = int(input("\n%s's turn. Where to? : " % currentToken))
if pos < 1 or pos > 9:
    pos = -1
    print ("Invalid choice! 1-9 only.")
```

提示玩家输入，然后通过确保输入在 1 到 9 之间（包含 1 和 9）来验证输入。如果不在范围内，则显示错误消息，并将 `pos` 变量重置为 -1（无效输入），这会使玩家停留在 `while` 循环内，直到输入正确的值。

```python
pos = pos - 1
```

将 `pos` 减 1，使其处于 `board` 数组的 0 到 8 范围内。

```python
if board[pos] == 'X' or board[pos] == 'O':
    pos = -1
    print("That spot has already been taken by %s! Try again" % board[pos])
```

检查棋盘上 `pos` 位置的格子是否已被玩家占用，如果是，则显示警告信息。

```python
board[pos] = currentToken
slotsFilled = slotsFilled + 1
```

否则，将棋盘上索引为 `pos` 的格子设置为当前棋子，并递增 `slotsFilled` 变量。注意，这两行代码位于 `while` 循环之外，因为此时 `pos` 变量已经过验证。

```python
row1 = board[0] == currentToken and board[1] == currentToken and board[2] == currentToken
row2 = board[3] == currentToken and board[4] == currentToken and board[5] == currentToken
row3 = board[6] == currentToken and board[7] == currentToken and board[8] == currentToken
```

为了让程序更整洁，我将棋盘、列和对角线的检查分散到多行代码中。第一组代码用于判断行的状态。

```python
col1 = board[0] == currentToken and board[3] == currentToken and board[6] == currentToken
col2 = board[1] == currentToken and board[4] == currentToken and board[7] == currentToken
col3 = board[2] == currentToken and board[5] == currentToken and board[8] == currentToken
```

第二组代码用于判断列的状态。

```python
diag1 = board[0] == currentToken and board[4] == currentToken and board[8] == currentToken
diag2 = board[2] == currentToken and board[4] == currentToken and board[6] == currentToken
```

最后一组代码用于判断对角线的状态。

```
row = row1 or row2 or row3
col = col1 or col2 or col3
diag = diag1 or diag2
```

将这些组的结果合并到单个变量中，以便于进行 `if` 检查。

```
if (row or col or diag):
```

如果玩家获得了一行、一列或一条对角线，他们就获胜了，游戏进入结束状态。

```
print("\n")
print("%s|%s|%s" % (board[0], board[1], board[2]))
print("-+-+-")
print("%s|%s|%s" % (board[3], board[4], board[5]))
print("-+-+-")
print("%s|%s|%s" % (board[6], board[7], board[8]))
```

再次显示棋盘，向玩家展示谁获胜了。

```
print("Congratulations %s! You won!!" % currentToken)
winningToken = currentToken
```

显示“恭喜！”消息并设置获胜棋子。请记住——这是主 `while` 循环（顶部的循环）使用的哨兵控制变量之一。如果此变量被设置为非空值（即我们将其设置为 `currentToken` 的内容），主循环就会结束。

```
if currentToken == 'X':
    currentToken = 'O'
else:
    currentToken = 'X'
```

如果游戏仍在进行，则需要将当前棋子切换为相反的棋子。如果当前棋子是 `X`，则切换为 `O`，反之亦然。

```
if slotsFilled == 9 and winningToken == "":
    print("No one won :( Better luck next time, players!")
```

我们最后的 `if` 检查位于主循环之外，如果双方都未获胜，则显示一条消息。

## 保存并运行

保存并运行程序。如果你想从命令行运行程序，需要在终端中定位到该文件夹，例如：

```
$ cd ~
$ cd pygamebook
$ cd ch8
```

然后输入 `chmod` 命令，确保程序可以执行：

```
$ chmod +x tictactoe.py
```

最后，输入以下命令来运行游戏：

```
$ ./tictactoe.py
```

如果你想在 IDLE 内部运行游戏，请按键盘上的 `F5` 键，或者从“Run”菜单中选择“Run Module”。

## 结论

这不是我们的第一个 2D 图形游戏，但它是我们的第一个游戏！这是一次用 Python 编写游戏的温和入门。我们使用了本书前几章讨论过的结构来构建这个游戏。尽管这些构建块——变量、循环、条件和容器——很简单，但它们可以帮助我们构建复杂的软件。