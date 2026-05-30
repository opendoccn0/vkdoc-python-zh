# 用于获取人类属性的方法

```python
def getAge(self):
    return self.age

def getName(self):
    return self.name

def getWeight(self):
    return self.weight

def getInfo(self):
    print "人类", self.name, "今年", self.age, "岁，体重", self.weight, "磅。"
```

■**注意** 我们在清单 3-12 中随处可见的“self”究竟是何物？简单来说，`self` 是您所使用的对象实例引用自身数据和方法的途径。稍后当我们讲解实例化时，您会更清楚地理解我的意思。

**3.** 输入 `ipy c:\python\humanBeing.py` 并按回车键。您应该会看到类似以下截图的结果，这表明解释器已成功运行。如果解释器在您的代码中发现错误，请确认所有内容与清单 3-12 一致，然后重新执行此步骤。

请注意，这并不能确保您的代码正常运行！此步骤仅有助于捕获语法错误。

![Image 17](img/index-74_1.png)

![Image 18](img/index-74_2.png)

第 3 章 ■﻿ 高级 IronPython

**51**

**4.** 输入 `ipy` 并按回车键。这应会打开 IronPython 解释器。

**5.** 在 `>>>` 提示符下，输入 `import sys` 并按回车键。您应立即看到另一个提示符（如下一张截图所示）。`import` 命令用于提供额外的代码和功能以供使用。IronPython 功能众多，但我们并非总是需要全部功能。在接下来的步骤中，您将看到如何使用它来访问您为 `Human` 类创建的代码。

**6.** 现在输入 `sys.path.append('c:\python')` 并按回车键。这是我在本书前面推荐的用于存储 IronPython 代码的路径。如果您将代码放在其他位置，请替换为正确的路径。您应立即看到另一个提示符。

![Image 19](img/index-75_1.png)

**52**

第 3 章 ■﻿ 高级 IronPython

■**注意** 我们刚才做了什么？刚刚执行的步骤告诉 IronPython 解释器，我们希望将 `C:\Python` 位置作为导入模块的有效路径。如果不这样做，解释器将不知道我们在该位置有代码，下一步就会出错。

**7.** 输入 `import humanBeing` 并按回车键。这告诉 IronPython 解释器，您希望将名为 `humanBeing.py` 的文件中的所有代码添加到当前环境中，以便使用它。`.py` 扩展名是默认的，因此您无需添加。输入并按回车键后，您的屏幕应类似以下截图。

**8.** 成功将 `humanBeing.py` 文件导入环境后，让我们来试用一下，看看它能为我们做什么。文件名 `humanBeing` 会自动为我们创建的代码建立一个**命名空间**，因此在使用我们创建的类时，需要将该命名空间作为前缀。

■**注意** *命名空间* 不过是一种分组方式，用于将命名冲突降至最低。假设您创建了几个类，其名称与其他人的类名相同。如果您尝试在代码中引用其中一个，解释器将无法知道您想要哪一个！计算机功能强大但很笨拙；它们需要您的明确指令才能理解您要完成的任务。提供命名空间可以让您为类添加一个有意义的名称前缀，从而使解释器能够说：“哦，我明白了，您想要实现*这个*特定功能。”

第 3 章 ■﻿ 高级 IronPython

**53**

**9.** 现在我们已经告诉解释器在哪里找到我们的类并成功导入，让我们来尝试一下。

```python
>>> neighbor = humanBeing.Human()
```

**10.** 当我们拥有一个类时，它尚未指向任何特定对象。我们有一个名为 `Human` 的类，但我们说的是哪个人类呢？因此，在这个例子中，我们创建了一个 `neighbor` 对象并将其**实例化**为 `Human`，这意味着 `neighbor` 对象现在是 `Human` 类的一个实例。我们可以根据需要实例化任意多个 `Human` 对象，稍后就会这样做，但首先我们应该尝试使用 `Human` 类提供的一个方法。

■**注意** 还记得我说过您会更清楚地看到 `self` 参数的用法吗？如果您看看我们刚才的操作以及 `humanBeing.py` 文件中 `humanBeing` 类的基础 `Human()` 方法，您就会明白 `self` 的作用。我们将 `Human` 类实例化为一个名为 `neighbor` 的对象，而 `neighbor` 被传入方法中以满足 `self` 参数的要求，并告诉解释器我们正在处理哪个 `Human` 对象。您实际上不必使用 `self` 这个词；您可以随意命名。我使用 `self` 是因为它很方便，而且我知道许多其他开发者和作者都使用它，因此我希望在您阅读他人代码时保持某种约定。

```python
>>> neighbor.getInfo()
人类 Alan Harris 今年 25 岁，体重 190 磅。
```

**11.** `Human` 类有一个名为 `getInfo` 的方法，用于显示我们所拥有的特定 `Human` 实例的信息。在这种情况下，我们没有提供任何覆盖默认值的详细信息，因此它返回了这些默认值。方法的调用格式为 `object.methodName`。

**12.** 现在让我们使用 `Human` 类来创建另一个具有不同特征的 `Human` 实例。

```python
>>> friend = humanBeing.Human()
>>> friend.setAge(55)
>>> friend.setName('Tom Smith')
>>> friend.setWeight(160)
```

**13.** 我们现在创建了两个 `Human` 对象，一个叫 `neighbor`，一个叫 `friend`。它们都是 `Human`，但它们是具有独特数据的特定 `Human` 实例。让我们来证明这一点。

```python
>>> neighbor.getInfo()
人类 Alan Harris 今年 25 岁，体重 190 磅。
>>> friend.getInfo()
人类 Tom Smith 今年 55 岁，体重 160 磅。
```

![Image 20](img/index-77_1.png)

**54**

第 3 章 ■﻿ 高级 IronPython

**14.** 这真是太酷了。如果您一直在电脑上跟着操作，您的屏幕应该类似下图。

**15.** 让我们让事情更具体一些。我们将修改代码，创建一个比 `Human` 更具体的类，名为 `Employee`。`Employee` 将继承 `Human` 的特性（因为反过来显然行不通！）。通过创建 `Employee`，我们将创建一个默认同时也是 `Human` 实例的 `Employee` 实例。输入 `exit()` 并按回车键退出解释器。打开您的 `humanBeing.py` 文件，在文件末尾添加清单 3-13 中的代码，然后保存。

**清单 3-13.** `humanBeing.py` 续

```python
class Employee(Human):
```