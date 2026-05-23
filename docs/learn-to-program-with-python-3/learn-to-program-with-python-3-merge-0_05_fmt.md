# 5. if、else 和 elif 语句

到目前为止，我们看过的所有代码本质上都是`线性`的。也就是说，代码的执行从顶部开始，一直到底部。对这种线性执行性质的唯一改变是当我们进行函数调用时。这样做会将控制权转移到函数，但函数内部的所有代码也是从顶部一直执行到底部。然而，代码最强大的功能之一就是能够做出决策，并根据该决策选择执行路径。

本章讨论以下主题：

*   流程图绘制
*   `if` 语句
*   比较运算符
*   `if` 语句示例
*   嵌套 `if` 语句
*   `else` 语句
*   在函数内部使用 `if/else`
*   `elif` 语句
*   使用多个 `elif` 语句
*   成绩评定程序示例
*   示例程序：绝对值
*   编程挑战
*   条件逻辑
*   逻辑 `not` 运算符
*   逻辑 `and` 运算符
*   逻辑 `or` 运算符
*   `if` 语句中的布尔值
*   计算运费的程序

在现实世界中，我们会提出问题，并根据问题的答案采取行动。以下是一些使用 if/then 风格格式化的示例：

*   如果我饿了，那么我就吃饭。
*   如果今天是星期一，那么我就去上班。
*   如果我累了，那么我就去睡觉。
*   如果我想在 8:00 见我的朋友，并且到那里需要 30 分钟，那么我应该在 7:30 出发。
*   如果我要去很远的地方，并且我有一辆能用的车，那么我就用我的车。
*   如果我在披萨和肝泥香肠之间选择，那么我会选择披萨。

## 流程图绘制

为了演示诸如此类的问题和答案，以及由此采取的行动，我们将使用一种称为`流程图绘制`的技术。`流程图`是对一个过程中所有可能路径的表示。一个典型的流程图有一个起点、一个或多个终点，以及两种主要类型的组件：动作（通常显示为矩形）和决策（通常显示为菱形）。图 5-1 和 5-2 是两个使用流程图绘制的过程示例。

![images/371269_2_En_5_Fig2_HTML.jpg](img/371269_2_En_5_Fig2_HTML.jpg)

图 5-2 典型工作日上午例程的流程图

![images/371269_2_En_5_Fig1_HTML.jpg](img/371269_2_En_5_Fig1_HTML.jpg)

图 5-1 商店结账流程图

图 5-1 所示的流程图展示了在商店结账的过程。提出的主要问题是：*现金？* 如果你用现金支付，那么你走左边的路径。否则，假设你用信用卡支付，你走右边的路径。如果你的信用卡刷卡失败，那么你返回并选择用现金支付或尝试另一张信用卡。

图 5-2 所示的流程图展示了一个典型工作日上午的例程。在这个流程图中，你首先判断是否有时间锻炼。如果有，那么根据是否下雨，你会走其中一个分支。稍后，有一个决策框来判断是否有时间吃早餐。

这些流程图的细节并不重要——它们只是简单的例子。重要的是看到决策菱形的使用。这些菱形中的每个问题都是一个是/否问题。根据每个问题的答案，流程会走不同的路径。我们将使用这样的流程图来演示控制 Python 程序执行流程的语句。

## if 语句

流程图中的决策框在 Python 中由 `if` 语句实现。使用 `if` 语句，程序员可以提出一个是/否问题，如果答案是肯定的，那么一些代码将会运行。图 5-3 展示了 `if` 语句的流程图。

![images/371269_2_En_5_Fig3_HTML.jpg](img/371269_2_En_5_Fig3_HTML.jpg)

图 5-3 `if` 语句的流程图

以下是 Python 中 `if` 语句的语法：

```
if <布尔表达式>:     # 注意行尾的冒号
  # 任意数量的缩进行
```

在这个规范中，你看到了 `<布尔表达式>`。将布尔表达式想象成一个只有两个可能答案的问题：是或否，真或假，1 或 0，等等。具体来说，布尔表达式是产生布尔值 `True` 或 `False` 的表达式。例如：

```
if authorsFirstName == 'Irv':
    teachingPython = True
    print('Pay attention to his wisdom')
    respectPoints = respectPoints + 10
```

假设我们有一个名为 `authorsFirstName` 的变量，它（毫不奇怪地）包含了本书作者的名字。在这个例子中，我们将该变量与字符串 `'Irv'` 进行比较。那是我的名字，所以这个比较的结果是 Python 值 `True`。因为结果是 `True`，所有缩进的代码行都会运行。这是另一个例子：

```
if nReadersUnderstandingPython == 0:
    fireIrv()
    getNewAuthor()
```

在这个例子中，我们将一个名为 `nReadersUnderstandingPython` 的变量与 0 进行比较。如果结果是 0 个读者理解 Python，那么缩进的代码将会运行，我们会调用 `fireIrv()` 函数，接着调用 `getNewAuthor()` 函数。

请注意，所有在布尔表达式为 `True` 时执行的代码都是缩进的。这与我们使用 `def` 语句创建函数时发生的情况完全相同。当你输入一个 `if` 语句（以冒号结尾）时，IDLE 会自动缩进你随后输入的任何行。当你完成输入应在布尔表达式求值为 `True` 时执行的行后，按 Backspace 键（Windows）或 Delete 键（Mac）将光标移回匹配的 `if` 语句的缩进级别。

## 比较运算符

需要注意的是，在进行相等性比较时，Python 要求使用两个等号（`==`），这通常被称为`比较运算符`。在朗读代码时，这个运算符读作“等于等于”——例如，“如果 `myVariable` 等于等于 5……”。请记住，单个等号（`=`）被称为`赋值运算符`。如果你尝试在 `if` 语句中使用单个等号，Python 会报错。示例如下：

```
myVariable = 1
if myVariable = 1:     # 这是一个错误，应该使用等于等于
    print('The value of myVariable is one.')
```

如果你尝试运行这段代码，会收到一条错误消息：“你的程序中存在错误：无效语法。”在源代码窗口中，IDLE 会高亮显示 `if` 语句中的单个等号，表明这就是错误发生的位置。

除了等于等于运算符之外，你还可以在 `if` 语句中使用许多其他运算符进行比较。表 5-1 列出并解释了这些运算符。

表 5-1 在 `if` 语句中使用的运算符

| 运算符 | 含义 | 示例 |
| --- | --- | --- |
| `==` | 等于 | `if a == b:` |
| `!=` | 不等于 | `if a != b:` |
| `<` | 小于 | `if a < b:` |
| `>` | 大于 | `if a > b:` |
| `<=` | 小于或等于 | `if a <= b:` |
| `>=` | 大于或等于 | `if a >= b:` |

## if 语句示例

让我们来看一些在简短的代码片段中使用这些运算符的 `if` 语句示例。

在第一个示例中，我们可能正在为二十一点游戏编写代码。这里我们比较庄家手牌的总点数与玩家手牌的总点数，以判断玩家是否获胜：

```
if dealersTotal < playersTotal:
    print('You win')
```

在下面的示例中，我们检查一个人的年龄是否大于或等于 18 岁。如果是，我们将另外两个变量设置为 `True`，以表示并记住此人被允许投票且被视为成年人：

```
if age >= 18:
    allowedToVote = True
    consideredAnAdult = True
```

在下一个片段中，我们检查用户是否有足够的钱购买一加仑汽油。如果有，我们调用一个函数来购买一加仑汽油，并将用户的金额减少一加仑汽油的成本：

```
if cashInWallet > costOfGasPerGallon:
    purchaseGallonOfGas(1)
    cashInWallet = cashInWallet - costOfGasPerGallon
```

任何尝试登录网站账户的人都应该理解下一个片段。当你提供密码时，程序会检查你输入的密码是否与你设置账户时提供的密码匹配。如果不匹配，你会看到一条错误消息，如下所示：

```
if userPassword != savedPassword:
    giveErrorMessageAboutPassword()
```

在下面的片段中，我们通过调用 `input()` 向用户提问。当用户回答问题时，响应被存入 `answer` 变量。在 `if` 语句中，我们检查用户是否输入了单词 *yes*：

```
answer = input('Are you ready (yes or no)? ')
if answer == 'yes':
    print('OK, here we go.')
```

## 嵌套 if 语句

当 `if` 语句中的布尔表达式求值为 `True` 时，缩进的代码块会运行。但缩进的代码块可以包含另一个 `if` 语句。如果缩进的 `if` 语句中的布尔表达式也求值为 `True`，那么与该 `if` 语句关联的缩进代码块就会运行。例如：

```
# 在加油站购物
totalGasPurchase = priceOfGas * nGallons
amountLeftOver = startingAmountOfMoney – totalGasPurchase

# 看看我们是否有足够的钱买一张强力球彩票
if amountLeftOver > 2:
    feeling = evaluateEmotions()
    if feeling == 'lucky':
        buyPowerballTicket()
        amountLeftOver = amountLeftOver - 2
```

在这个示例中，我们计算在加油站购买汽油的花费。支付汽油费用后，第一个 `if` 语句检查我们是否还剩超过两美元。如果是，则运行缩进的代码块。在该代码块中，我们调用一个函数来确定我们的整体情绪状态。然后我们使用一个嵌套的 `if` 语句来询问另一个问题：我们是否感到幸运。如果是，则运行与该 `if` 语句关联的缩进代码块。我们调用一个函数来购买一张强力球彩票，并调整我们剩余的钱数。你可以根据需要多次嵌套 `if` 语句。然而，过多的嵌套会使代码难以阅读。

## else 语句

当你提出一个只有两种答案的问题（是或否、真或假、1 或 0 等）时，你通常希望根据得到的答案执行不同的操作。正如我们在之前的流程图中看到的，像这样分叉处理是非常常见的。在 `if` 语句中，我们经常需要根据布尔表达式的结果是 `True` 还是 `False` 来执行不同的代码块。图 5-4 展示了这一流程。

![images/371269_2_En_5_Fig4_HTML.jpg](img/371269_2_En_5_Fig4_HTML.jpg)

图 5-4 `if/else` 流程图

正如你之前所见，在一个简单的 `if` 语句中，如果布尔表达式的结果为 `True`，则左侧的代码块会执行。新增的部分是：如果布尔表达式的结果为 `False`，则右侧的代码块会执行。这一新增功能是通过使用 `else` 语句实现的。以下是 `if/else` 的语法：

```
if <布尔表达式>:
    <代码块>
else:   # 注意这里也有冒号
    <代码块>
```

`else` 语句及其关联的代码块通常被称为 `else` 子句。`else` 子句是可选的。与 `if` 语句类似，`else` 语句后面必须有一个冒号。冒号始终告诉 IDLE，程序员接下来将提供缩进的一行或多行代码。在这种情况下，只有当 `if` 语句中的原始布尔表达式结果为 `False` 时，缩进的代码才会执行。

下面是一个简单的例子。假设我们正在构建一个数学游戏，并提出了一个问题：*4 后面的整数是什么？* 显而易见的正确答案是 5。以下展示了如何使用 `if/else` 来评估用户的回答：

```
# 假设问题的正确答案是 5
if answerToQuestion == 5:
    print('答对了')
    print('你真是个天才')
else:
    print('不对')
    print('该回幼儿园了')
```

在这段代码中，如果答案正确，与 `if` 语句关联的代码块将执行。如果答案错误，与 `else` 语句关联的代码块将执行。

现在让我们构建一个交互式版本：

```
usersAnswer = input('6 + 3 等于多少？ ')  # 获取用户的答案
usersAnswer = int(usersAnswer)    # 转换为整数
if usersAnswer == 9:
    print('没错，老兄')
    print('你真是个天才')
else:
    print('抱歉，答案不正确')
    print('正确答案是 9')
```

我们在顶部添加了代码，通过调用 `input()` 向用户提问。然后使用 `int()` 函数将用户输入的答案（以字符串形式输入）转换为整数。

接下来是一个简单的例子，用于打印购买一定数量小部件的费用：

```
COST_PER_WIDGET = 7.49   # 每个小部件的固定价格
nWidgets = input('你想买多少个小部件？ ')
nWidgets = int(nWidgets)    # 转换为整数
if nWidgets == 1:
    print('一个小部件将花费你 $', COST_PER_WIDGET)
else:
    cost = nWidgets * COST_PER_WIDGET
    print(nWidgets, '个小部件将花费你 $', cost)
```

在这段代码中，根据用户是想购买一个小部件还是多个小部件，我们走不同的分支。对于多个小部件，我们进行简单的乘法运算，并输出带有恰当措辞的消息。

下面是一个根据年龄执行不同代码的例子：

```
if age < 21:
    okToOrderBeer = False
    print('抱歉，你太年轻了！')
else:
    okToOrderBeer = True
    beerOrder = input('你喜欢喝哪种啤酒？ ')
```

在这个例子中，我们检查一个名为 `age` 的变量，以确定用户是否被允许点啤酒。如果 `age` 的值小于 21，我们打印一条消息，表示此人太年轻。我们通过将布尔变量 `okToOrderBeer` 设置为 `False` 来记住这一事实。否则，我们将布尔变量设置为 `True`，并询问用户想要哪种啤酒。

接下来，我们有另一个关于决定申请哪种类型公司的例子：

```
if gpa >= 3.5:
    applyToWorkAtTopLevelCompany()
else:
    if gpa > 3.0:
        applyToWorkAtMediumLevelCompany()
    else:
        applyToWorkAtLowLevelCompany()
```

在这段代码中，我们根据平均绩点的值来决定申请哪种类型的公司。请注意，如果我们的 GPA 低于 3.5，则代码会执行 `else` 子句。而 `else` 子句中又包含了一个嵌套的 `if/else`。

## 在函数内部使用 if/else

`if` 语句和 `if/else` 语句可以在函数内部使用。让我们通过一个例子来学习。在这个例子中，我们将编写一个“垃圾邮件发送器”程序的雏形。也就是说，我们想开始编写一个程序，用于构建要发送给任意数量人员的消息标题行。为了使消息看起来个性化，如果我们认为此人是男性，我们希望将消息称呼为 `Mr. <姓名>`。如果我们认为此人是女性，我们将称呼为 `Ms. <姓名>`。为了实现这一点，我们将构建一个函数，该函数接受姓名和性别（`'m'` 表示男性，`'f'` 表示女性），并返回问候语的标题行作为字符串：

```
def createHeader(fullName, gender):
    if gender == 'm':
        title = 'Mr.'
    else:
        title = 'Ms.'
    header = 'Dear ' + title + ' ' + fullName + ','  # 使用字符串拼接
    return header

# 对函数进行几次测试调用
print(createHeader('Joe Smith', 'm'))
print(createHeader('Susan Jones', 'f'))
print(createHeader('Henry Jones', 'm'))
```

以下是生成的输出：

```
Dear Mr. Joe Smith,
Dear Ms. Susan Jones,
Dear Mr. Henry Jones,
```

在这个程序中，传入性别为 `'m'` 的调用会返回包含 `Mr.` 的标题行，而传入性别为 `'f'` 的调用会返回包含 `Ms.` 的字符串。

## elif 语句

有时一个问题会有两个以上的答案，而你需要根据每个可能的答案执行不同的操作。举个简单的例子，在我们的 Spaminator 程序中，假设有一个名字，我们不确定其性别是男是女。也许我们想给一个名叫 Chris Smith 的人发送消息，但我们不知道 Chris Smith 是男性还是女性。如果我们不知道性别，我们就会在消息中称呼其为“Mr. or Ms. Chris Smith”。在调用函数时，对于这样的名字，我们可以传入名字和一个问号 `'?'`，以表示我们不知道此人的性别。

根据当前的代码，如果我们传入一个问号作为性别，程序会检查是否为男性，检查失败后，会假定为女性，并打印“Dear Ms. Chris Smith”。问题在于，该函数需要检查三种可能的值：男性、女性或未知，每种情况都有其期望的输出结果。

事实证明，你经常需要检查三种、四种、五种或任意数量的不同情况。为了处理这种情况，Python 为 `if` 语句提供了另一个补充，称为 `elif` 语句。`elif` 是一个合成词，由单词 `else if` 合并而成——所以它实际上就是 `else if` 的意思。要了解其工作原理，请看图 5-5 所示的流程图。

![images/371269_2_En_5_Fig5_HTML.jpg](img/371269_2_En_5_Fig5_HTML.jpg)

图 5-5 `if/elif/else` 的流程图

基本思想是，你可以提出多个布尔问题，当有一个匹配时（即布尔表达式求值为 `True`），就会执行与该情况关联的代码块。以下是 Python 中的语法格式：

```
if <条件>:
    <代码块>
elif <条件>:
    <代码块>
elif <条件>:
    <代码块>

# 根据需要添加任意多个 elif ...
else:
    <代码块>
```

一旦某个布尔表达式求值为 `True`，其下方缩进的代码就会运行。当该代码块执行完毕后，控制权会传递给 `if/elif/else` 之后的第一条语句。

让我们看看使用 `if/elif/else` 的 `createHeader` 函数会是什么样子：

```
def createHeader(fullName, gender):
    if gender == 'm':
        title = 'Mr.'
    elif gender == 'f':
        title = 'Ms.'
    else:    # 不确定，可能是男性或女性
        title = 'Mr. or Ms.'
    header = 'Dear ' + title + ' ' + fullName + ',' # 使用字符串拼接
    return header

print(createHeader('Joe Smith', 'm'))
print(createHeader('Susan Jones', 'f'))
print(createHeader('Henry Jones', 'm'))
print(createHeader('Chris Smith', '?'))  # 不确定是男性还是女性
```

注意，前三次调用中传入的 `gender` 值是 `'m'` 或 `'f'`。但在最后一次调用中，我们不知道性别。在这次调用中，我们传入了一个问号。（实际上，任何不是 `'m'` 或 `'f'` 的值都可以正常工作。）这是输出的结果：

```
Dear Mr. Joe Smith,
Dear Ms. Susan Jones,
Dear Mr. Henry Jones,
Dear Mr. or Ms. Chris Smith,
```

## 使用多个 elif 语句

想象一下，如果有六种性别需要检查，而不是只有两种，代码会是什么样子。在这种情况下，我们可以用一个 `if` 语句检查男性，一个 `elif` 检查女性，再用四个 `elif` 语句检查其他性别。如果性别仍然无法识别（即与我们要检查的任何性别都不匹配），那么我们会有一个 `else` 子句作为默认情况来捕获它。

下面是一个很好的例子，它使用 `if/elif/else` 结构进行了多次不同的检查。在这个函数中，我们传入一个温度，函数返回一个字符串，描述适合该温度穿着的衣物：

```
def whatToWear(temperature):
    if temperature > 90:
        clothes = 'swim suit'
    elif temperature > 70:
        clothes = 'shorts'
    elif temperature > 50:
        clothes = 'long pants'
    else:
        clothes = 'thermal underwear and long pants'
    return 'Put on ' + clothes

print(whatToWear(100))
print(whatToWear(40))
print(whatToWear(71))
```

当我们运行这段代码时，会得到以下输出：

```
Put on swim suit
Put on thermal underwear and long pants
Put on shorts
```

代码会依次检查 `if` 和 `elif` 语句中的每个条件，寻找第一个求值为 `True` 的条件。当某个条件结果为 `True` 时，该条件下方缩进的代码块就会运行。然后执行会跳转到 `if/elif/else` 语句之后的第一条语句。如果所有条件的结果都不是 `True`，那么与 `else` 关联的代码块就会执行。这样，`else` 块就起到了“兜底”的作用。在这个例子中，当我们传入值为 40 时，所有 `if` 和 `elif` 条件的结果都是 `False`，因此执行了 `else` 块的代码。

下面是一个很好的例子，展示了你可能在何处使用 `if/elif/elif/ ... /else` 结构。假设你正在编写一个游戏程序。该程序需要响应键盘上的多个不同按键。例如，你可以打印一个单字母命令菜单，并让用户输入一个字母（然后按回车键）来继续。程序被设计为对菜单中的每个字母执行不同的操作。要编写这样的代码，你会使用一系列 `if/elif/... elif/else` 比较来判断按下了哪个键，并根据按下的键调用不同的函数来执行某个操作。在商业游戏中，左、右、上、下箭头键通常用于在屏幕上按相应方向移动角色。实现这一功能的编码就是通过一系列 `if/elif/ ... elif/else` 语句完成的。

### 注意

如果你熟悉其他计算机语言，如 C 或 Java，你可能会认出这类似于 `switch/case` 语句。Python 的开发者认为没有必要用两种不同的方法来做同一件事。因此，Python 中没有单独的 `switch/case` 结构。

## 一个评分程序

下面是一个使用 `if/elif/else` 语句的实际例子。教师通常使用 0 到 100 的数字量表来给考试、项目和家庭作业评分。在学期末，最终的评分数字需要转换为字母等级。以下是一个可用于进行此转换的示例函数：

```
# 将数字分数转换为字母等级：
def letterGrade(score):
    if score >= 90:
        letter = 'A'
    elif score >= 80:
        letter = 'B'
    elif score >= 70:
        letter = 'C'
    elif score >= 60:
        letter = 'D'
    else:
        letter = 'F'  # 兜底或默认情况
    return letter

grade1 = letterGrade(75)
print(grade1)
grade2 = letterGrade(82)
print(grade2)
print(letterGrade(95))  # 在一行语句中调用并打印
```

为简单起见，此函数仅生成完整的字母等级——它不涉及加号和减号。不过，添加像 A–、B+、B– 这样的等级只是一个简单的扩展，只需添加更多的 `elif` 行来检查变量 `score` 的更多值即可。

## 一个小示例程序：绝对值

现在，我将提供一些涉及使用 `if/else` 或 `if/elif/else` 结构的小型编程挑战及其解决方案。我会先和你一起完成第一个，然后给你一些其他问题，每个问题都会增加复杂度。

在尝试构建或修复某些东西之前，先思考一下方法总是一个好主意，然后再开始实际工作。这在计算机编程中尤其如此，并且有一个专门的词与之相关：算法。

### 定义

算法是解决问题的一系列步骤。

在编程中，你应该在编写任何代码之前先理清思路，并用英语描述你的方法。在接下来的每个编程挑战中，都应该养成先思考问题、制定合适的算法，再将算法转化为 Python 代码的常规做法。

第一个程序包含一个用于计算给定数字绝对值的函数。虽然绝对值可能不是一个日常术语，但它简单定义为距离零点的距离。也就是说，3 的绝对值是 3，而 -3 的绝对值也是 3。绝对值函数不应打印任何内容，只需返回起始数字的绝对值。

我们首先想出一个合适的算法。以下是一个可行的方案：

*   如果值为正数，那么结果就是起始值本身。
*   如果值为负数，那么结果就是起始值乘以 -1。

就是这样。这是一个非常简单的算法。现在，让我们将其转化为代码。编写这些小程序的通用方法是先构建一个函数来完成核心工作，然后构建多个对该函数的调用，传入测试数据以测试函数的所有路径。以下是实现绝对值的代码：

```
# 绝对值程序

# 生成数字绝对值的函数
def absoluteValue(valueIn):
    if valueIn >= 0 :
        valueOut = valueIn
    else:  # 必为负数，乘以负一得到正值
        valueOut = -1 * valueIn
    return valueOut

# 测试用例
result = absoluteValue(10.5)
print('10.5 的绝对值是', result)
result = absoluteValue(-8)
print('-8 的绝对值是', result)
```

以下是运行此程序的输出：

```
10.5 的绝对值是 10.5
-8 的绝对值是 8
```

这个 `absoluteValue` 函数展示了 Python 的一个强大特性。在第一次调用中，我们传入了一个浮点数。在第二次调用中，我们传入了一个整数。该函数只有一个参数变量 `valueIn`，它被设置为传入的任何参数的值。这很好地演示了变量如何根据赋予它的数据类型而具有任何类型。

为了扩展主代码，我们可以添加一个交互式组件。也就是说，我们可以要求用户输入一个数字，在调用函数时使用该数字，并打印结果。以下是在主代码末尾添加此功能的修改版本：

```
# 绝对值程序

# 生成数字绝对值的函数
def absoluteValue(valueIn):
    if valueIn >= 0 :
        valueOut = valueIn
    else:
        valueOut = -1 * valueIn
    return valueOut

# 测试用例
result = absoluteValue(10.5)
print('10.5 的绝对值是', result)
result = absoluteValue(-8)
print('-8 的绝对值是', result)

# 获取用户输入并转换为浮点数
userNumber = input('请输入一个数字：')
userNumber = float(userNumber)

# 使用用户输入的数字调用函数并打印结果
result = absoluteValue(userNumber)
print(userNumber, '的绝对值是', result)
```

以下是运行此程序的输出：

```
10.5 的绝对值是 10.5
-8 的绝对值是 8
请输入一个数字：-123.456
-123.456 的绝对值是 123.456
```

### 注意

Python 实际上拥有一整套专门的数学函数——包括一个用于计算绝对值的函数——可供 Python 程序员使用。但像这样构建自己的函数是很好的练习，并能加深你的理解。我们稍后会讨论像这样的包。

## 编程挑战

现在轮到你了。我将提出一系列详细的挑战供你实现。一旦你理解了规范，就思考问题并制定算法来解决它。然后自己编写代码，使用与绝对值程序相同的风格：构建一个函数和少量测试用例，以证明你的函数工作正常。每个问题的解决方案都在该问题之后的页面中提供。

### 负数、正数、零

创建一个程序，其中包含一个名为 `negativePositiveZero` 的函数。它接收一个数值参数（整数或浮点数）。该函数应返回以下字符串值之一：

*   如果数字为负数，返回 `'negative'`
*   如果数字为正数，返回 `'positive'`
*   如果数字为零，返回 `'zero'`

该函数不应打印任何内容。编写一些主程序代码，用测试值调用该函数，然后打印返回的结果。对于每个测试，程序应输出如下内容：

```
xxx is negative
```

或：

```
xxx is positive
```

或：

```
xxx is zero
```

为了额外练习，允许用户输入一个值。在函数调用中使用该值，然后打印结果。

`negativePositiveZero` 函数的算法很简单。比较数字是否小于零；如果不是，则比较是否大于零；如果不是，则默认它必须为零。以下是实现代码：

```
# 判断一个数字是负数、正数还是零

# 判断负数、正数或零的函数
# 返回相应的字符串
def negativePositiveZero(value):
    if value < 0.0:
        answer = 'negative'
    elif value > 0.0:
        answer = 'positive'
    else:   # 不是负数，不是正数，必为零
        answer = 'zero'
    return answer

# 测试用例
result = negativePositiveZero(-25.7)
print('-25.7 is', result)
result = negativePositiveZero(0.0)
print('0.0 is', result)
result = negativePositiveZero(123.45)
print('123.45 is', result)

# 获取用户输入并调用函数。
userValue = input('请输入一个数字：')
userValue = float(userValue)
userResult = negativePositiveZero(userValue)
print(userValue, 'is', userResult)
```

为了编写算法，使用 `if/elif/else`，其中 `if` 和 `elif` 分别比较负数和正数，留下默认情况为零。每次测试后，适当设置一个变量，并在函数末尾返回该变量的值。

### isSquare

创建一个程序，其中包含一个名为 `isSquare` 的函数。该函数接收两个参数，分别代表一个形状的长度和宽度。为简单起见，假设我们讨论的是一个矩形，其顶部和底部的边宽度相同，左侧和右侧的边长度相同，且所有角均为 90 度角。`isSquare` 应返回以下内容之一：

*   `True`，如果边长代表一个正方形
*   `False`，如果边长不代表一个正方形

该函数不应打印任何内容。

编写一些主程序代码，使用测试值调用该函数，并根据返回的结果打印以下内容：

```
xxx 和 yyy 代表一个正方形
```

或

```
xxx 和 yyy 不代表一个正方形
```

为了额外练习，允许用户输入值。在函数调用中使用这些值，然后根据结果打印。

请确保为用户输入和函数中使用的参数使用不同的变量名。

该函数的算法很简单。如果两个数字（长度和宽度）相等，则它们代表一个正方形。如果不相等，则这两个数字不代表正方形：

```python
# 判断两个数字是否代表一个正方形

# 函数用于判断长度和宽度是否代表一个正方形
def isSquare(length, width):
    if length == width:
        itsASquare = True
    else:
        itsASquare = False
    return itsASquare

# 测试用例
result = isSquare(5, 5)
if result:
    print('5 和 5 代表一个正方形')
else:
    print('5 和 5 不代表一个正方形')

if isSquare(7.5, 8.5):
    print('7.5 和 8.5 代表一个正方形')
else:
    print('7.5 和 8.5 不代表一个正方形')

# 获取用户输入，转换为浮点数并调用函数。
userLength = input('输入一个长度：')
userLength = float(userLength)
userWidth = input('输入一个宽度：')
userWidth = float(userWidth)

if isSquare(userLength, userWidth):
    print(userLength, '和', userWidth, '代表一个正方形')
else:
    print(userLength, '和', userWidth, '不代表一个正方形')
```

函数体是一个简单的 `if/else` 语句；然后返回结果。

在主代码中，注意在第一次调用中，我们将 `result` 变量设置为调用返回的值。在第二次调用中，我们稍微以不同的方式构建了代码。因为返回的值是布尔值，所以我们直接在 `if` 语句中编写了函数调用。两种方法都可以。如果我们需要记住调用的结果以便在将来的某个语句中使用，我们需要将答案赋值给一个变量。在这个小程序中，我们没有在其他地方使用这个答案，所以将调用放在 `if` 语句内部是完全可行的。

然而，请注意，报告每次函数调用结果的代码有很多重复。每当你看到这种重复时，通常可以构建另一个函数来消除它。以下是对之前代码的轻微重写，以消除冗余：

```python
# 判断两个数字是否代表一个正方形

# 函数用于判断长度和宽度是否代表一个正方形
def isSquare(length, width):
    if length == width:
        itsASquare = True
    else:
        itsASquare = False
    return itsASquare

# 中间函数，用于检查是否为正方形并打印结果
def printSquare(aLength, aWidth):
    theResult = isSquare(aLength, aWidth)
    if theResult:
        print(aLength, '和', aWidth, '代表一个正方形')
    else:
        print(aLength, '和', aWidth, '不代表一个正方形')

# 测试用例
printSquare(5, 5)
printSquare(7.5, 8.5)

# 获取用户输入，转换为浮点数并调用函数。
userLength = input('输入一个长度：')
userLength = float(userLength)
userWidth = input('输入一个宽度：')
userWidth = float(userWidth)
printSquare(userLength, userWidth)
```

在这个列表中，注意 `isSquare` 函数完全没有改变。但我们引入了一个名为 `printSquare` 的新中间函数。该函数调用 `isSquare` 函数并根据结果进行适当的打印。这是一个函数如何调用另一个函数的好例子。报告逻辑已被移入中间函数，而不是像早期版本那样重复代码。使用这个中间函数使得主代码变得小得多。

### isEven

编写一个程序，其中包含一个名为 `isEven` 的函数。该函数接收一个数值（整数）参数。`isEven` 应返回如下内容：

*   `True`，如果数字是偶数（...，–6，–4，–2，0，2，4，6，8，...）
*   `False`，如果数字是奇数（...，–5，–3，–1，1，3，5，7，9，...）

注意，负整数可以被视为偶数或奇数，就像正整数一样。此外，0 被视为偶数。该函数不应打印任何内容。相反，构建一个中间函数，就像你在解决 `isSquare` 问题时所做的那样。

对于每个值，程序应输出以下内容：

```
xxx 是偶数
```

或：

```
xxx 是奇数
```

编写你的主代码，对函数进行两次调用，首先用一个偶数测试，然后用一个奇数测试。然后允许用户输入一个值，并在对中间函数的调用中使用该值，以便打印结果。

请确保为用户输入和函数中使用的参数使用不同的变量名。

这里的算法有点棘手。当我们看一个整数时，我们可能很明显地知道这个数字是偶数还是奇数，但我们需要一种方法让计算机能够针对给定的数字判断出来。如果你在尝试提出算法时遇到困难，请思考你将如何向一个 5 岁的孩子解释如何知道一个数字是偶数还是奇数。你必须将问题分解成非常简单的步骤。

这里的算法是这样的：如果一个数能被 2 整除，那么它就是偶数。

那么问题就变成了如何在 Python 中实现“能被 2 整除”。还记得模运算符——百分号（`%`）吗？模运算符给出除法的余数。如果我们取一个数并对它使用模 2，我们可以得到除以 2 后的余数。如果余数为 0，那么原始数能被 2 整除——因此它是偶数。否则，余数必定是 1，原始数是奇数：

```python
# 判断一个给定的整数是偶数还是奇数：

# 函数用于判断一个数是偶数还是奇数
def isEven(valueIn):
    remainder = valueIn % 2
    if remainder == 0:
        return True
    else:
        return False

def printEvenOrOdd(someValue):
    if isEven(someValue):
        print(someValue, '是偶数')
    else:
        print(someValue, '是奇数')

# 测试用例
printEvenOrOdd(10)
printEvenOrOdd(11)

# 获取用户输入并转换为整数
userNumber = input('输入一个整数：')
userNumber = int(userNumber)

# 传入用户的数字
printEvenOrOdd(userNumber)
```

模运算符使我们能够构建非常简洁的代码。我们使用一个中间函数来调用 `isEven` 函数并打印结果。

### isRectangle

编写一个程序，其中包含一个名为 `isRectangle` 的函数。该函数接收四个参数，分别代表一个图形四条边的长度，顺序为左、上、右、下。你可以假设所有角都是 90 度角。`isRectangle` 应返回以下内容：

*   `True`，如果这些边能构成一个矩形
*   `False`，如果这些边不能构成一个矩形

该函数不应打印任何内容。

对于每组四个数字，程序应输出以下内容：

```
, , , 和  构成一个矩形
```

或以下内容：

```
, , , 和  不构成一个矩形
```

编写一些主程序代码，使用测试值调用该函数。使用像 5, 6, 5, 6 这样能构成矩形的测试值，以及像 5, 6, 7, 8 这样不能构成矩形的其他值。然后允许用户输入四个值。在调用你的中间函数（用于打印结果）时使用这些值。

请确保为用户输入和函数中使用的参数使用不同的变量名。

该函数的算法如下：如果左边等于右边，并且上边等于下边，那么它就是一个矩形；否则，这些数字不能构成一个矩形：

```python
# 判断四条边长是否构成一个矩形：

# 函数用于判断四条边是否构成一个矩形

# 如果左边等于右边，并且上边等于下边，则为矩形
def isRectangle(left, top, right, bottom):
    if left == right:
        if top == bottom:
            return True
    return False

def printRectangle(someLeft, someTop, someRight, someBottom):
    if isRectangle(someLeft, someTop, someRight, someBottom):
        print(someLeft, someTop, someRight, someBottom, '构成一个矩形')
    else:
        print(someLeft, someTop, someRight, someBottom, '不构成一个矩形')

# 测试用例
printRectangle(5, 6, 5, 6)
printRectangle(5, 6, 7, 8)

# 获取用户输入并调用函数。
userLeft = input('请输入左边长度：')
userLeft = int(userLeft)
userTop = input('请输入上边长度：')
userTop = int(userTop)
userRight = input('请输入右边长度：')
userRight = int(userRight)
userBottom = input('请输入下边长度：')
userBottom = int(userBottom)

printRectangle(userLeft, userTop, userRight, userBottom)
```

该实现使用了一个嵌套的 `if` 语句。首先，检查左边是否等于右边。如果通过该测试，另一个 `if` 语句会检查上边是否等于下边。如果通过该测试，则返回 `True`。在函数中间放置一个 `return` 语句是可以的，并且一旦执行，函数中 `return` 语句之后的所有行都不会运行。此时函数结束，控制权返回给调用者。

如果我们一直执行到最后一个 `return` 语句，我们将返回一个 `False` 值，表示这些数字不能构成一个矩形。

## 条件逻辑

到目前为止，我们在 `if` 语句中展示的所有比较都使用了单个运算符（`==`、`!=`、`>`、`<`、`<=`、`>=`）。但有时，我们希望在单个 `if` 语句中执行多个比较，使用布尔表达式会更方便。为了创建可以包含多个比较的表达式，有三个逻辑运算符关键字：`not`、`and` 和 `or`。

### 逻辑非运算符

我们从最简单的开始：`not` 运算符。请记住，布尔值只能为 `True` 或 `False`。`not` 运算符接受一个布尔值并将其反转。如果布尔值为 `False`，应用 `not` 运算符会将其值变为 `True`。如果值为 `True`，`not` 会将其值变为 `False`。`not` 运算符通常用于 `if` 语句中，以使逻辑更清晰。

`not` 运算符直接放在任何布尔变量或表达式的前面。如果与简单变量一起使用，则不需要括号。如果你想将 `not` 运算符应用于更复杂的表达式，你应该用括号将表达式括起来以形成分组，并将 `not` 运算符放在括号前面。以下是一些示例：

```python
if not open:
    # 已关闭
if not broken:
    # 正常工作

# 以下是在 if 语句中的典型用法
if not(width == length):
    # 不是正方形

# 可以在赋值语句中使用它：
alive = not dead

# 使用 not 来反转函数的输出：
isOdd = not isEven(value)
```

表 5-2 是 `not` 运算符的所谓真值表。它显示了将 `not` 运算符应用于输入布尔值时会发生什么。`not` 的真值表非常简单。

表 5-2

*`not` 运算符的真值表*

|     | 输入   | 结果    |
| --- | ------ | ------- |
| `not` | `True`  | `False` |
| `not` | `False` | `True`  |

### 逻辑与运算符

`and` 运算符作用于两个布尔值之间。它允许你在单个 `if` 语句中进行多个比较。只有当 `and` 运算符两侧的表达式都计算为 `True` 时，`if` 语句后面的缩进代码块才会执行。以下是一些示例：

```python
if (age >= 12) and (height >= 48):
    # 可以乘坐游乐园的过山车
if (location == '汉堡餐厅') and (nDollars > 4):
    # 可以买一个汉堡和薯条
if (x >= 5) and (x <= 10):
    # x 在 5 到 10 之间

# 假设三个布尔变量都已适当设置
if learningPython and studyingHard and workingThroughExamples:
    # 可以成为一名专业的 Python 程序员
```

表 5-3 是 `and` 运算符的真值表。它显示了当两个布尔表达式用 `and` 组合在一起时会发生什么。

表 5-3

*`and` 运算符的真值表*

| 输入 1   |     | 输入 2   | 结果    |
| ------- | --- | ------- | ------- |
| `False` | `and` | `False` | `False` |
| `False` | `and` | `True`  | `False` |
| `True`  | `and` | `False` | `False` |
| `True`  | `and` | `True`  | `True`  |

请注意，除了两个输入都为 `True` 的情况外，其他所有情况的结果都是 `False`。另一种理解方式是：只有当所有输入值都为 `True` 时，结果才为 `True`。

为了理解这个表的应用，思考第一个编码示例：

```python
if (age >= 12) and (height >= 48):
    # 可以乘坐游乐园的过山车
```

`if` 语句会计算 `and` 运算符两侧的比较结果。一个人能够乘坐过山车的唯一条件是，他必须年满 12 岁或以上并且身高至少达到 48 英寸。如果任一比较结果为 `False`，或者两者都为 `False`，那么 `and` 的结果就是 `False`，这个人就不被允许乘坐。

在本章前面部分，有一个编程挑战是编写代码来判断一个图形的四条边是否构成一个矩形。使用 `and` 运算符，可以更自然、更清晰地编写矩形检查代码：

```python
def isRect(left, top, right, bottom):
    if (left == right) and (top == bottom):
        return True
    else:
        return False
```

### 逻辑或运算符

`or` 运算符同样适用于两个布尔值，并且允许你在单个 `if` 语句中进行多次比较。如果 `or` 运算符的任意一侧求值为 `True`，则 `if` 语句后面缩进的代码块将会执行。以下是一些示例：

```python
if (nDollars > 4) or dateIsPaying:
    # 可以买圣代冰淇淋
if (studyingHoursPerDay > 4) or payOffTeacherForGoodGrade:
    # 你会在课堂上表现出色（开玩笑！）
if (userCommand == 'q') or (userCommand == 'quit'):
    # 退出程序
if (age > 65) or disabled:
    # 可以获得政府福利
```

表 5-4 是 `or` 运算符的真值表。它展示了当两个布尔表达式通过 `or` 组合在一起时会发生什么。

表 5-4

*`or` 运算符的真值表*

| 输入 1 |   | 输入 2 | 结果 |
| --- | --- | --- | --- |
| `False` | `or` | `False` | `False` |
| `False` | `or` | `True` | `True` |
| `True` | `or` | `False` | `True` |
| `True` | `or` | `True` | `True` |

请注意，除了两个输入都为 `False` 的情况外，结果都是 `True`。另一种理解方式是：当任意输入值为 `True` 时，结果即为 `True`。

### 注意

Python 使用英文单词作为逻辑运算符 `and`、`or` 和 `not`，而其他计算机语言（如 C 和 Java）则使用符号：`&&` 表示 and，`||` 表示 or，`!` 表示 not。对这些运算符使用简单的英文单词使得 Python 代码对新手来说更具可读性。

## 比较运算符和逻辑运算符的优先级

第 2 章讨论了标准数学运算（加法、乘法、减法和除法）的运算顺序。随着许多比较运算符和三个逻辑运算符的引入，优先级规则变得更加复杂。考虑以下包含许多逻辑运算符和比较运算符的 `if` 语句。这个 `if` 语句旨在判断你是否有资格在加州硅谷购买房屋：

```
if not inJail and cash >= 1000000 or haveHighPayingJob and downPayment >= 90000:
    # 可以在硅谷买房
```

但这相当令人困惑。`or` 的优先级高于 `and` 吗？`not` 运算符何时应用？代码是比较 `downPayment >= 90000` 吗？还是先进行 `haveHighPayingJob and downPayment` 的逻辑与运算？

与我们讨论数学运算符的运算顺序类似，我们可以通过使用括号来强制比较运算符和逻辑运算符的顺序，从而消除所有这些问题。添加一组或多组括号可以通过创建分组来明确你的意图：

```
if not(inJail) and ((cash >= 1000000) or (haveHighPayingJob and (downPayment >= 90000))):
    # 可以在硅谷买房
```

在 `if` 语句中，额外的括号会影响求值顺序。添加括号后，前面那个复杂的 `if` 语句的含义就变得清晰了。只要你没有入狱，并且要么有一百万美元现金，要么有一份高薪工作*并且*有九万美元的首付，那么恭喜你——你可以在硅谷买房了！

## if 语句中的布尔值

关于在 `if` 语句中使用布尔值，还有一点补充说明。程序员经常使用布尔变量来记住早期计算或设置的结果。然后，代码会测试该布尔值，以确定应该运行哪段代码。例如，考虑一个需要判断用户是否为成年女性的程序。我们可能在程序开始时询问用户的年龄和性别。一旦获得用户的回答，我们可能会这样设置一个布尔值：

```
if (age > 21) and (gender == 'f'):
    adultFemale = True
else:
    adultFemale = False
```

然后，在程序的后面部分，如果用户是成年女性，我们可能想给出一些评论或建议。既然我们已经将这个信息捕获到一个单一的布尔变量中，我们就可以在下一个 `if` 语句中使用该变量。许多初学程序员会写出类似这样的代码：

```
if adultFemale == True:
    # 给出一些特殊的评论/建议
```

这样写没问题。然而，将布尔值与 `True` 进行比较并非必要。以下写法完全等效：

```
if adultFemale:
    # 给出一些特殊的评论/建议
```

第一种形式——将布尔值与 `True` 比较——并没有错。如果这样写对你来说更清晰，请随意使用。但随着你对布尔值的运用越来越熟练，你会认识到第二种方法，即仅使用布尔值本身，更为简单。

## 运费计算程序

让我们将本章学到的许多概念整合起来，构建一个程序。设想我们有一家销售小零件的公司。用户填写表单或回答一系列问题，提供要购买的小零件数量和收货国家。程序应根据这两个信息生成运费。运费取决于收货国家和小零件数量。该公司仅支持运往美国或加拿大。如果用户要求运往其他国家，公司必须拒绝订单。费用详见表 5-5。

表 5-5
*基于国家和数量的运费*

| 美国 |   | 加拿大 |   |
| --- | --- | --- | --- |
| 数量 | 费用 | 数量 | 费用 |
| <= 50 | 6.25 | <= 50 | 8.25 |
| <= 100 | 9.50 | <= 100 | 12.50 |
| <= 150 | 12.75 | <= 150 | 18.75 |
| 其他情况 | 15.00 | 其他情况 | 25.00 |

本程序的关键在于构建一个计算运费的函数。调用该函数时，需要传入两个数据：收货国家和小零件购买数量。函数将返回计算出的运费。本质上，我们需要将表 5-5 中的数据转化为代码。我们先从代码框架开始：

```
NOT_YET = 'We don\'t ship there yet'

#  根据国家和数量确定运费的函数
def calculateShipping(country, nWidgets):
    if (country == 'USA') or (country == 'US') or (country == 'United States'):
        # 计算美国运费
    elif country == 'Canada':
        # 计算加拿大运费
    else:
        # 我们不运往其他国家
        shippingCost = NOT_YET  #  特殊值，表示我们不运往此国家
    return shippingCost
```

在代码的初次尝试中，我们决定先根据国家来查看表格。（我们也可以先根据小零件数量再根据国家来分解问题，但前一种方法似乎更符合逻辑。）用户输入其国家，因此我们的代码允许美国有三种可接受的拼写或缩写形式。接下来，我们检查用户的国家是否为加拿大。如果国家既不是美国也不是加拿大，程序将执行 `else` 子句。在那里，我们将常量 `NOT_YET` 的特殊值赋给运费，以表示我们不运往指定国家。调用方必须检查并处理这个特殊值。如果函数返回 `NOT_YET`，那么调用代码必须告知用户我们无法运往该国。

现在让我们构建 `calculateShipping` 函数的其余部分：

```
NOT_YET = 'We don\'t ship there yet'

#  根据国家和数量确定运费的函数
def calculateShipping(country, nWidgets):
    if (country == 'USA') or (country == 'US') or (country == 'United States'):
        if nWidgets < 50:
            shippingCost = 6.25
        elif nWidgets < 100:
            shippingCost = 9.50
        elif nWidgets < 150:
            shippingCost = 12.75
        else:
            shippingCost = 15.00
    elif country == 'Canada':
        if nWidgets < 50:
            shippingCost = 8.25
        elif nWidgets < 100:
            shippingCost = 12.50
        elif nWidgets < 150:
            shippingCost = 18.00
        else:
            shippingCost = 25.00
    else:
        # 我们不运往其他国家
        shippingCost = NOT_YET  #  特殊值，表示我们不运往此国家
    return shippingCost
```

针对美国和加拿大，我们通过嵌套的 `if/elif/else` 语句实现了额外的代码。对于这两个国家，我们检查订购的小零件数量，并将相应的值赋给 `shippingCost` 变量。在函数末尾，我们返回计算出的费用。最后，我们编写向用户提问的主代码，如下所示：

```
# 获取用户输入，然后调用上述函数
userWidgets = input('您要购买多少个小零件？ ')
userWidgets = int(userWidgets) # 转换为整数
userCountry = input('您要运往哪个国家？ ')

# 此处可添加关于运输的其他问题

# 调用函数查看运费
amountForShipping = calculateShipping(userCountry, userWidgets)
if amountForShipping == NOT_YET:
    print('抱歉，我们不运往', userCountry)
else:
    print('运送您的包裹将花费 $', amountForShipping)

# 此处可添加处理运输的更多代码
```

主代码从用户处获取信息，利用这些信息调用函数，然后返回运费金额。请注意，主代码中包含一个检查（使用 `if` 语句），以确认我们是否获得了有效的运费值。如果是，我们告知用户运费，程序可以继续执行。如果我们得到特殊常量，则知道无法运往指定国家，并打印相应的消息。通过将所有运费计算逻辑封装在函数内部，我们以后可以修改该函数以添加更多可运往的国家，而无需对调用代码做任何更改。

## 小结

本章从流程图开始，介绍了分支的概念。然后，我展示了流程图中的判断框如何通过 `if` 语句、`if/else` 语句和 `if/elif/else` 语句来实现。我给出了许多示例，说明如何使用嵌套的 `if` 语句、函数内部的 `if` 语句以及带有多个 `elif` 分支的 `if` 语句。如果你完成了挑战题，就能通过编写包含 `if` 语句的相对简单的函数来获得良好的练习。

接下来，我介绍了三个逻辑运算符：`and`、`or` 和 `not`。我展示了每个运算符的真值表，并演示了如何使用这些运算符来创建更复杂但通常更自然的 `if` 语句。

本章以一个很好的示例结束，该示例在运费计算程序中使用了嵌套的 `if/elif/else` 语句。