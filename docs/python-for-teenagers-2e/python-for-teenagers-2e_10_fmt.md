# 10. Python 文件

到目前为止，我们主要是在单个文件中工作；也就是说，我们所有的代码都保存在一个 `.py` 文件中，并从该文件运行。然而，在现实世界中，我们的许多程序会存储在多个文件中。此外，我们很可能会将自己喜欢的代码片段和函数保存在文件中，以备将来使用。这正是我们程序员（现在也包括你）的工作方式。

使用多个代码文件的原因有很多。其中一些原因围绕着提高效率和减少代码错误——还记得我们关于将处理常见任务的程序部分保存下来，以便在其他程序中重复使用的讨论吗？我们在讨论函数和模块时已经深入探讨过这一点。

我们还可以保存类、对象、变量、数据列表，以及几乎任何我们能想到的常用代码类型。基本上，如果你认为将来会在某个程序中用到某些东西，并且它能为你节省时间，减少因输入（比如你在打击犯罪后疲惫不堪时输入代码）导致的用户错误，那么请帮自己一个大忙，将其复制到一个单独的文件中，以备后用。

哦，记得要详细记录这些代码，这样你才知道当初保存这些精彩代码的用途！

我们使用多个文件中代码的另一个原因与这样一个事实有关——在大型项目中尤其如此——我们往往不是唯一一个在程序上工作的程序员。我们可能只负责整个应用程序的一小部分。仅凭这一点，你就可能会发现自己需要处理大量的文件。

例如，如果你正在编写一个超级英雄角色扮演游戏，你可能负责监督整个项目。你的朋友保罗·科德曼可能负责处理战斗部分的代码。你的另一位朋友拉尔夫·程序员德森可能负责角色创建。而你办公室的死对头（每个人都需要一个这样的对手）可能整天坐在角落里，一边愤怒地瞪着你，一边吃着数量可疑的快餐。

为了将程序整合在一起，你可能会从保罗·科德曼的文件中调用一组函数，并从你的好兄弟拉尔夫·程序员德森装满代码的文件夹中引入角色创建引擎。最后，你的死对头会加入他的愤怒和尖刻。当所有这些组合在一起时，你就拥有了一个成功的角色扮演游戏所需的所有元素。

## 在 Python 中处理文件

如果你已经读到了本书的这一部分，我们假定你已经知道什么是文件系统。如果不知道，那就想想电脑桌面上那些存储文档、漫画、电子游戏以及你大量自拍的小文件夹吧。

当我们最初安装 Python 时，我们让它安装在默认位置。根据你的电脑、操作系统以及硬盘的设置方式，你的情况很可能与我的非常相似。例如，我的 Python 和 IDLE 安装在

```
C:\Users\James\AppData\Local\Programs\Python\Python311
```

你的可能略有不同，比如

```
C:\Users\YourName\Programs\Python\Python311
```

等等。

顺便提一下，我使用 IDLE 创建的所有 `.py` 或 Python 文件都会自动存储在同一位置。事实上，当我运行一个程序时，它会首先搜索这个文件夹，寻找这些文件。如果我要从我创建的 Python 程序中调用另一个文件，它会自动搜索这个文件夹，并期望在其中找到该文件。

以下是我的 Python 目录文件夹的示例，显示了我为本书编写的所有文件（见图 10-1）。

![](img/468718_2_En_10_Fig1_HTML.jpg)

Python 目录文件夹的截图。其中一些文件包括 count 10、learning text、list example、list test、logical operators example 和 math is hard。

图 10-1

Python 目录文件夹示例

因为这些文件都在我们称之为 `root` 目录的文件夹中，所以当我在一个 Python 程序中调用它们时，我不需要做任何特殊操作，比如更改目录或查找其他文件夹；我只需要在程序中指定文件名，它就会被导入——简单得像吃奶酪通心粉一样。

稍等一下，我现在得去吃奶酪通心粉了。

好了，我回来了。

在现实场景中，事情并不总是这么简单。我们通常会将每个程序的代码文件保存在特定的文件夹中，这样我们就不会混淆，也不会意外调用错误的文件。你可以想象，即使只过一年，你也可能会积累相当多的文件，因此你绝对需要一种方法来组织你的工作。

例如，如果你正在开发那个超级英雄角色扮演游戏，你可能会有一个名为 `SuperheroRPG` 的主文件夹。然后，在该文件夹中，你会有一组文件夹，用于存放游戏每个部分的文件。例如，考虑一下这个文件夹结构：

*   `SuperheroRPG`

    *   `CharacterCreationModules`

    *   `BattleEngine`

    *   `VillainProfiles`

    *   `AreaFiles`

    *   `RandomEncounterFunctions`

    *   `ItemLists`

    *   `SuperPowerLists`

    *   `VillainsDictionaries`

    *   `HeroClasses`

        *   `Mutate`

        *   `Human`

        *   `Robot`

        *   `Magician`

    *   `SidekickProfiles`

等等。这些文件夹中的每一个都存放着程序中负责执行相应部分功能的代码片段。例如，`BattleEngine` 文件夹将存放负责处理战斗场景、伤害结果等的函数和代码。

由于所有这些文件都存储在 `root` 文件夹*之外*，我们需要根据代码所在目录，将文件调用到我们的主程序中。

如果这听起来有点令人困惑，没关系；本章将详细介绍如何从一个程序中调用另一个程序——无论它位于何处。

既然你已经熟悉了文件夹结构以及 Python 文件可能存储在不同位置的基本概念，那么剩下的内容就简单了。

嗯……蛋糕。稍等一下，我得去吃块蛋糕。

### 文件类型

到目前为止，我们几乎只使用 `.py` 文件。实际上，我们可以在文本文件或 `.txt` 文件中编写代码，这是大多数程序员的做法，他们依赖 Windows 的记事本或另一个更强大的文本编辑器 Notepad++ 等程序。我们将在本书的最后两章讨论一些可用于编码的工具；现在，你只需要知道我们主要使用的是 `.py` 文件。

随着你在编程领域的拓展，开发自己的程序或开始为公司工作，你也会开始涉及其他文件类型。其中最常见的是 `.txt`、超文本标记语言（HTML）（用于开发网页）和逗号分隔值（CSV）文件——可以理解为电子表格数据。

当然，你也会处理其他语言的文件，比如 C 或 C++ 文件以及 JSON。这被称为扩展 Python，我们将在第 13 章简要介绍这个主题。

对于本章中的示例，我们将主要使用 `.txt` 和 `.py` 文件，但许多理论是通用的。

### 在 Python 代码中创建文本文件

本书接下来的部分，我们有几种不同的处理方式。首先，我们可以直接打开记事本或文本编辑器程序，创建一个新的文本文件，然后将其保存到你存放其他（目前）所有 `.py` 和 Python 编程文件的同一目录下。但这似乎有点偷懒。相反，我们采用另一种方法——用 Python 代码来创建一个新的文本文件。

在本节中，我们将学习一些新概念，所以如果一开始没有立刻理解，也不必过于担心；在掌握核心概念之后，我们会非常详尽地讲解所有内容。此外，请务必像往常一样阅读带注释的代码，以便了解每一行的用途。

请记住：我们在这个程序中的目标是使用 Python 创建一个新的*文本*文件。这些文件与我们迄今为止一直在创建的 `.py` 或 Python 文件不同。关键在于，我们将从 Python 文件内部创建一个文本文件，所以请确保不要混淆我们正在处理的是哪个文件。

首先，我们需要创建一个名为 `FunWithFiles.py` 的新 Python 文件。将以下代码添加到其中：

```python
# 这段代码用于打开一个文件
# 但是，由于该文件尚不存在
# Python 会替我们创建它
newFile = open("CreatedFile.txt", 'w')
# 这段代码类似于 print() 语句
# 不过，它不是将文本或输出写入用户的电脑屏幕
# 而是将其写入一个文件
newFile.write("看，我们用 Python 代码创建了一个全新的文件！")
# close() 函数会关闭我们正在处理的文件并保存它
# 在完成文件操作后，始终关闭文件非常重要
# 以确保我们不会进行任何意外的添加或破坏文件
newFile.close()
```

这段代码中有几点需要注意。首先，我们的目的是用代码创建一个名为 `CreatedFile.txt` 的新文本文件（即 `.txt` 文件）。我们首先创建了一个名为 `newFile` 的变量，并对它应用了 `open()` 函数。通常，我们使用 `open()` 来做你想象中它该做的事——打开一个文件，以便我们对其执行某种操作。然而，在这个例子中，由于 Python 找不到名为 `CreatedFile.txt` 的文件，它会假定我们想要创建一个新的 `.txt` 文件，并照此执行。请注意，即使存在一个同名的文件，它也会覆盖现有文件并使其内容为空，因此使用此方法时要小心！

在代码行

```python
open("CreatedFile.txt", 'w')
```

中，`"CreatedFile.txt"` 是我们希望打开/创建的文件的名称。`'w'` 部分被称为*参数*，是我们在 `open()` 函数中可以使用的几个参数之一。

在这个例子中，`'w'` 告诉 Python 你希望以*写入*模式打开文件；因此，Python 会以*写入模式*打开该文件。这种模式允许我们对相关文件进行修改或添加内容。

或者，我们可以使用 `'x'` 模式，它允许我们创建并写入一个新文件。但是，它会独占创建文件，这意味着如果文件名已存在，操作将失败并导致错误。要使用该模式，我们只需将代码改为：

```
open("CreatedFile.txt", 'x')
```

接下来在我们的代码中，我们想向新创建的文件中添加一些内容；当然，这不是必须的——我们也可以让它保持空白。不过，既然文件已经打开，我们不妨往里面放点东西。

代码行中的 `.write` 方法

```
newFile.write("看，我们用 Python 代码创建了一个全新的文件！")
```

用于将文本“看，我们用 Python 代码创建了一个全新的文件！”存储或写入到新创建的 `CreatedFile.txt` 文件中。

最后，我们总是希望在完成文件操作后关闭任何打开或创建的文件，以确保它不会以任何我们未预期的方式被损坏、更改或影响。为此，我们使用了 `close()` 函数，如下所示：

```
newFile.close()
```

### 在 Python 中读取文件

除了创建文件和向其中写入内容，我们也可以从中读取内容。既然我们已经创建了新文件 `CreatedFile.txt`，那么让我们创建一个程序来读取它。将以下代码添加到你的 `FunWithFiles.py` 文件中：

```
# 打开文件 CreatedFile.txt
read_me_seymour = open("CreatedFile.txt", 'r')
# 读取文件的内容
print(read_me_seymour.read())
CreatedFile.close()
```

在这里，我们使用 `open()` 打开了之前创建的文件，并向它传递了 `'r'` 即读取参数。然后，我们使用带有 `read` 方法的 `print()` 函数将文本打印到屏幕上，这样我们就能看到文件的内容了。

当文件中只有一行文本时，这种方法运行良好，但如果有多行呢？

修改 `FunWithFiles.py` 文件中的代码，使其与此示例匹配：

```
# 这段代码用于打开一个文件
# 但是，由于该文件尚不存在
# Python 会替我们创建它
# 请记住，如果文件名已存在，它将覆盖现有文件，并在此过程中擦除其内容。
newFile = open("CreatedFile.txt", 'w')
# 这段代码类似于 print() 语句
# 不过，它不是将文本或输出写入用户的电脑屏幕
# 而是将其写入一个文件
newFile.write("看，我们用 Python 代码创建了一个全新的文件！")
newFile.write("这是第二行文本！")
# close() 函数会关闭我们正在处理的文件并保存它
# 在完成文件操作后，始终关闭文件非常重要
# 以确保我们不会进行任何意外的添加或破坏文件
newFile.close()
# 打开文件 CreatedFile.txt
read_me_seymour = open("CreatedFile.txt", 'r')
# 读取文件的内容
print(read_me_seymour.read())
```

我们只向代码中添加了这一行：

```
newFile.write("这是第二行文本！")
```

当我们运行这个文件时，我们期望看到两行文本，例如：

```
看，我们用 Python 代码创建了一个全新的文件！
这是第二行文本！
```

然而，情况并非如此。相反，我们得到的输出是：

```
看，我们用 Python 代码创建了一个全新的文件！这是第二行文本！
```

但这是为什么呢？

有两个原因，我们都会讨论。首先，当我们最初向新创建的文件写入文本时，我们没有提供任何格式；`.write` 方法不会在文本末尾假设有回车符或换行符（相当于你在输入一句话后按下回车键）。

因此，为了确保我们的行不会连在一起，我们必须记得在文本末尾添加一个 `\n` *换行*符。本质上，你需要修改两个 `.write` 语句，使其看起来像这样：

```
newFile.write("看，我们用 Python 代码创建了一个全新的文件！\n")
newFile.write("这是第二行文本！\n")
```

继续修改你的 `FunWithFiles.py` 文件，使其与这些更改一致。现在再次尝试运行程序。这次，你应该得到如下结果：

```
看，我们用 Python 代码创建了一个全新的文件！
这是第二行文本！
```

#### 使用 `readline()` 和 `readlines()`

有时你只想读取文本文件中的某一行或某几行。`.read` 方法会读取文件的全部内容，因此在这种情况下不适用。相反，我们需要使用 `readline()`。

为了演示这一点，让我们修改代码，将

```
print(read_me_seymour.read())
```

改为

```
print(read_me_seymour.readline())
```

现在当你运行程序时，结果将是

```
Look, we created a brand new file using Python code!
```

这是因为 `readline()` 每次只读取一行文本。要读取文件中的下一行文本，只需再添加一个 `readline()` 实例即可。请继续操作，确保你当前的 `FunWithFiles.py` 副本与以下代码一致：

```
# This code is used to open a file
# However, since the file does not already exist
# Python instead creates it for us
newFile = open("CreatedFile.txt", 'w')
# This code is similar to a print() statement
# However, instead of writing text or output to a user's computer screen
# It writes it to a file instead
newFile.write("Look, we created a brand new file using Python code!\n")
newFile.write("Here is a second line of text!\n")
# The close() function closes the file we are working on and saves it
# It is important to always close a file when we are finished with it
# To ensure we do not make any additions or mess up the file in anyway
newFile.close()
# Open the file CreatedFile.txt
read_me_seymour = open("CreatedFile.txt", 'r')
# Read the contents of the file
# Read the first line in the txt file
print(read_me_seymour.readline())
# Read the second line in the txt file
print(read_me_seymour.readline())
# Close the file again
read_me_seymour.close()
```

除了 `readline()` 之外，还有一个名为 `readlines()` 的函数，它的操作方式略有不同，尽管看起来几乎一样。如果我们把代码改为（请不要真的改）`print(read_me_seymour.readlines())`，它不会打印出我们指定的 txt 文件中的一行文本，而是会打印出文件中所有行组成的列表。结果会像这样：

```
['Look, we created a brand new file using Python code!\n', 'Here is a second line of text!\n']
```

### 关于读写文件的警告

在继续深入之前，我们应该讨论一下写入文件的工作原理。当你第一次写入文件时，一切正常。但是，如果你尝试第二次打开文件并写入（使用 `'w'` 参数），你实际上会覆盖目标文件中已存在的所有内容。

例如，如果你编写了以下代码

# 文件操作与目录管理

## 文件写入模式

```
# This code is used to open a file
# However, since the file does not already exist
# Python instead creates it for us
newFile = open("CreatedFile.txt", 'w')
# This code is similar to a print() statement
# However, instead of writing text or output to a user's computer screen
# It writes it to a file instead
newFile.write("Look, we created a brand new file using Python code!\n")
newFile.write("Here is a second line of text!\n")
# Opening the File to add more text
addingToFile = open("CreatedFile.txt", 'w')
# Writing more text
addingToFile.write("This is new text.\n")
addingToFile.close()
```

并尝试打印结果，你认为结果会是什么？

虽然你可能期望得到类似这样的结果

```
Look, we created a brand new file using Python code!
Here is a second line of text!
This is new text.
```

但这是错误的。实际上，当我们第二次打开文件并开始写入时，我们会覆盖文件中已存在的所有文本，并插入新的文本行。在这种情况下，真正的答案是

```
This is new text.
```

所以，这里的寓意很简单：在处理文件时，始终要注意你当前所处的模式。

## 追加到文件

为了解决如何在不覆盖文件中现有文本的情况下写入文件的难题，我们只需将 `'w'` 参数切换为 `'a'`（即追加）参数。

假设我们想向 `FunWithFiles.py` 文件中添加另一行文本。我们需要做的就是重新打开文件并进入追加模式。让我们修改程序，使其与以下代码一致：

```
# This code is used to open a file
# However, since the file does not already exist
# Python instead creates it for us
newFile = open("CreatedFile.txt", 'w')
# This code is similar to a print() statement
# However, instead of writing text or output to a user's computer screen
# It writes it to a file instead
newFile.write("Look, we created a brand new file using Python code!\n")
newFile.write("Here is a second line of text!\n")
# The close() function closes the file we are working on and saves it
# It is important to always close a file when we are finished with it
# To ensure we do not make any additions or mess up the file in anyway
newFile.close()
# Open the file CreatedFile.txt
read_me_seymour = open("CreatedFile.txt", 'r')
print("THE ORIGINAL TEXT IN THE FILE")
print(read_me_seymour.readline())
print(read_me_seymour.readline())
# Closing the file
read_me_seymour.close()
# Opening the file again to write some text to it
addingToFile = open("CreatedFile.txt", 'a')
# Adding some text to the file in append mode
addingToFile.write("This is new text.")
# Closing the file
addingToFile.close()
# Opening the file yet again, to read it
# Now that we have appended a line
print("THE TEXT IN THE FILE AFTER WE APPEND")
appendedFile = open("CreatedFile.txt", 'r')
# This is another way we can print from a file
# Here we are using a for loop
# And using the keywords in and line to print each line
# In the text file
for line in appendedFile:
print(line)
# Closing the file again
appendedFile.close()
```

这次我们做了不少添加。不过，得益于良好的文档编写实践，所做的更改及其作用应该相当明显。

尽管如此，我们还是来讨论一下添加的一些代码。

首先，简要概述一下代码及其目的。代码的意图是：

*   创建一个新的 txt 文件

*   向文件写入两行文本

*   以读取模式打开文件以读取内容

*   打印文件中的行

*   以追加模式打开文件

*   向文件追加一行新文本

*   打印修改后文件的内容

在这些步骤之间，我们还关闭了文件。因此，对于每次打开文件进行读取、写入或追加操作，我们都要确保实践良好的编码习惯并关闭文件。这可能不是最高效的编码方式，但就我们这里的目的——仅仅是学习基础语言、编码原理和理论——而言，这是最合适的。

最后，你可能已经注意到，我们在代码末尾悄悄加入了一个小小的 `for` 循环。这只是我们打印文本文件中行的另一种方式。

## 操作目录

正如我们之前讨论的，到目前为止，我们只在最初安装 Python 的目录下工作。在本节中，我们将学习如何从计算机上的其他文件夹或目录中打开文件。

不过，在此之前，我们先来看一个简单的方法，来准确找出我们当前所在的目录。创建一个名为 `WorkingWithDirectories.py` 的新 Python 文件，并输入以下代码：

```
# 导入 os 模块
# 该模块用于处理操作系统相关信息
import os
# 使用 os 模块的 getcwd() 方法
# 查看我们当前所在的目录
os.getcwd()
```

运行这段代码后，你会得到一个与我的结果类似但又不完全相同的输出，因为我们的计算机系统和设置不同，但输出应该类似于这样：

```
C:\Users\James\AppData\Local\Programs\Python\Python311
```

掌握这些信息很重要，因为我们的文件可能位于不同的目录中。如果我们试图在当前目录中打开一个文件，但该文件不存在，那么我们要么会遇到错误，要么会意外地创建一个新版本的文件。当然，如果同一个文件在不同目录中有多个副本，这就会造成混乱。

既然知道了当前目录，我们*可以*切换到另一个目录并从那里打开文件。我说“可以”，是因为在真正尝试之前，我们需要先创建一个新目录来切换过去。如果你还记得，在本章开头，我向你展示了我当前的 Python 目录的样子。那张图片有点误导性，因为它没有包含我所有的目录或文件夹。下面是我真实的目录情况（见图 10-2）。

![](img/468718_2_En_10_Fig2_HTML.jpg)

Python 目录文件夹的截图。其中一些文件夹包括 scripts、tcl、doc 和 news。

图 10-2

我的真实 Python 目录视图，显示文件和文件夹

如果你一直跟着本书的进度并按照建议创建了文件，那么你的目录看起来会类似，只是会少一两个文件。

接下来，我们使用 `os` 模块的 `mkdir()` 方法创建一个名为 `newDirectory` 的新目录。将以下代码添加到你的 `WorkingWithDirectories.py` 文件中：

```
# 创建一个新目录或文件夹
os.mkdir("newDirectory")
```

现在，运行该文件，这将创建一个名为`newDirectory`的新文件夹。如果你打开 Python 目录文件夹，应该会看到它被添加到了列表中。

接下来这部分很重要！在切换目录之前，我们要先把刚才添加的代码注释掉。我们这样做是因为如果不注释，就会收到错误消息。为什么呢？因为如果目录已经存在，Python 就不会再创建它。而既然我们刚刚创建了它——嗯，你懂的！

修改你的代码，使其与我的代码一致，然后运行程序。

**注意**

请确保`("C:/Users/James/AppData/Local/Programs/Python/Python311/newDirectory")`与你自己的目录匹配，而不是我的；你可以使用本节第一个示例中我们首次学习如何使用`os.getcwd()`时返回的值。否则，你会收到错误。另外，请确保将目录路径中的反斜杠`\`改为正斜杠`/`，否则也会收到错误。

以下是代码：

```python
# 导入 os 模块
# 该模块用于处理操作系统相关信息
import os
# 使用 os 模块的 getcwd() 方法
# 查看我们当前所在的目录
os.getcwd()
# 创建一个新目录或文件夹
# 我们将其注释掉，因为之前已经创建了这个目录
# 如果不注释，Python 会尝试再次创建它
# 从而导致错误
# os.mkdir("newDirectory")
# 使用 chdir() 方法切换目录
os.chdir("C:/Users/James/AppData/Local/Programs/Python/Python311/newDirectory")
print(os.getcwd())
```

**警告！**如果你收到了错误消息，原因很可能是你试图切换到的目录不正确。如果你的代码与我的完全一致，那肯定就是这个原因。请记住，我们的目录是不同的，所以你必须填入你自己的目录。例如：

```python
os.chdir("C:/Users/James/AppData/Local/Programs/Python/Python311/newDirectory")
```

这是我切换目录的方式；你的可能更像是：

```python
os.chdir("C:/Users/YourName/Programs/Python/Python311/newDirectory")
```

它应该与本节第一个示例中`os.getcwd()`返回的结果一致，并加上`/newDirectory`。

此外，请记住将反斜杠改为正斜杠。例如，我原来的目录是

```
C:\Users\James\AppData\Local\Programs\Python\Python311
```

但在代码中编写时，应该是

```
C:/Users/YourName/Programs/Python/Python311/
```

一旦你的代码调整好并运行，你会得到类似如下的输出：

```
C:\Users\James\AppData\Local\Programs\Python\Python311\newDirectory
```

显示你切换到的目录。只要最后一部分显示`\newDirectory`，我们就知道代码运行成功了。

既然我们知道了如何创建新目录以及如何切换到不同目录，现在让我们切换回原始目录，这样我们就可以继续处理本书迄今为止创建的代码了。

要切换回去，我们只需再次使用`chdir()`方法，这次将其指向我们的原始目录。请记住，用你自己的原始目录替换我写的目录：

```python
# 使用 chdir() 方法切换目录
print("正在切换到 newDirectory 文件夹：")
os.chdir("C:/Users/James/AppData/Local/Programs/Python/Python311/newDirectory")
# 打印当前目录以验证是否已切换
print(os.getcwd())
# 切换回原始目录
# 请记住使用你自己的目录，而不是我的！
os.chdir("C:/Users/James/AppData/Local/Programs/Python/Python311")
# 验证我们已回到原始目录
print("已回到原始目录：")
print(os.getcwd())
```

这里，我们添加了几个`print()`函数来显示我们处于目录切换的哪个阶段。我们还添加了最后一次目录切换，以回到我们的原始目录。运行后的结果应该类似于

```
正在切换到 newDirectory 文件夹：
C:\Users\James\AppData\Local\Programs\Python\Python311\newDirectory
已回到原始目录：
C:\Users\James\AppData\Local\Programs\Python\Python311
```

在结束关于创建目录以及在目录之间来回切换的讨论之前，还有最后一件事。为了避免将来产生混淆，我们继续删除`newDirectory`文件夹。我们可以通过直接打开 Python 文件夹，点击该文件夹并选择删除来做到这一点。但是，我们现在是程序员了，正如程序员们所熟知的，我们应该用代码来替我们完成繁重的工作！

要删除一个目录，只需将以下代码添加到文件中：

```python
# 删除 newDirectory 目录
# 使用 rmdir() 方法
os.rmdir('newDirectory')
```

运行这段代码后，如果你查看 Python 文件夹，会发现`newDirectory`文件夹已经不存在了。请注意，我们不需要使用完整路径让 Python 找到该目录。这是因为该文件夹存在于我们指示 Python 搜索的当前根文件夹中（即`C:\Users\James\AppData\Local\Programs\Python\Python311`）。当使用`mkdir`和`chdir`切换到“newDirectory”文件夹时，这一点也同样适用。

### 额外奖励环节！

在本章中，我们学到了很多关于处理文件和浏览目录的知识，但还有一些操作需要掌握。我不想一下子给你灌输太多信息，所以这个特别的超级秘密奖励环节会短小精悍。

上一节我们学习了如何删除目录，那删除文件呢？删除文件非常简单，只需使用`remove()`方法，如下所示：

```python
# import os
import os
# Remove a file use the remove() method
os.remove('test.txt')
```

这段代码会从*当前*目录中删除`test.txt`文件。如果文件位于当前目录以外的其他目录，我们可以先切换到该目录再使用`remove()`，或者直接将文件路径和名称传递给`remove()`方法，如下所示：

```python
# import os
import os
# Remove a file use the remove() method
# If the file existed in the newDirectory folder
os.remove('C:\Users\James\AppData\Local\Programs\Python\Python311\newDirectory\test.txt')
```

其中，目录路径就是文件所在的目录路径。

最后，有时你可能想要更改文件名。我们可以使用另一个方法`rename()`来实现：

```python
# import os
import os
# Rename the file using the rename() method
# Rename requires two arguments
# The current filename and the new filename
os.rename('test.txt', 'newTest.txt')
```

这段代码会将当前目录中的`test.txt`文件重命名为`newTest.txt`。

### FunWithFiles.py 代码

以下是`FunWithFile.py`文件中所有代码的完整副本。请随意修改并实验这些代码，经常运行以查看修改结果！

# Python 文件与目录操作

## 文件操作示例

```python
# This code is used to open a file
# However, since the file does not already exist
# Python instead creates it for us
newFile = open("CreatedFile.txt", 'w')
# This code is similar to a print() statement
# However, instead of writing text or output to a user's computer screen
# It writes it to a file instead
newFile.write("Look, we created a brand new file using Python code!\n")
newFile.write("Here is a second line of text!\n")
# The close() function closes the file we are working on and saves it
# It is important to always close a file when we are finished with it
# To ensure we do not make any additions or mess up the file in anyway
newFile.close()
# Open the file CreatedFile.txt
read_me_seymour = open("CreatedFile.txt", 'r')
print("THE ORIGINAL TEXT IN THE FILE")
print(read_me_seymour.readline())
print(read_me_seymour.readline())
# Closing the file
read_me_seymour.close()
# Opening the file again to write some text to it
addingToFile = open("CreatedFile.txt", 'a')
# Adding some text to the file in append mode
addingToFile.write("This is new text.")
# Closing the file
addingToFile.close()
# Opening the file yet again, to read it
# Now that we have appended a line
print("THE TEXT IN THE FILE AFTER WE APPEND")
appendedFile = open("CreatedFile.txt", 'r')
# This is another way we can print from a file
# Here we are using a for loop
# And using the keywords in and line to print each line
# In the text file
for line in appendedFile:
print(line)
# Closing the file again
appendedFile.close()
```

## WorkingWithDirectories.py

以下是 `WorkingWithDirectories.py` 文件的完整代码。请注意，部分代码已被注释掉，因为多次使用会导致错误。这特别涉及到我们创建和删除新目录时——如果尝试创建一个已存在的目录，就会引发错误。

再次强调，请随意实验这些代码，最重要的是，享受其中的乐趣。毕竟，破坏代码——然后再修复它——正是我们成为真正强大的编码超级英雄的途径！

```python
# Import the module os
# This is used to work with operating system information
import os
# Use the getcwd() method of the os module
# To see what directory we are in
os.getcwd()
# Create a new directory or folder
# We commented this out because we created the directory earlier
# If we don't, Python will try to create it again
# Causing an error
# os.mkdir("newDirectory")
# Using the chdir() method to change directories
print("Changing to the newDirectory folder: ")
os.chdir("C:/Users/James/AppData/Local/Programs/Python/Python311/newDirectory")
# Print out the current directory to verify it changed
print(os.getcwd())
# Switching back to the original directory
# Remember to use your own directory, not mine!
os.chdir("C:/Users/James/AppData/Local/Programs/Python/Python311")
# Verifying that we are back to the original directory
print("Back to the original directory: " )
print(os.getcwd())
# Deleting the newDirectory directory
# Using the rmdir() method
os.rmdir('newDirectory')
```

## 本集回顾！

年轻的英雄，你在这次冒险中表现得非常勇敢！你学到的知识足以让智慧而邪恶的巨脑怪嫉妒不已。顺便说一句，你应该看看那家伙的额头——大得惊人！

尽管你聪明又有天赋，但回顾一下所学内容总是一个好主意。那么，闲话少说——在巨脑怪来抢你的风头之前——以下是本集的总结：

*   Python 能够处理多种文件类型，包括 `.py`、`.txt`、`.html`、`.c`、CSV 和 JSON。

*   `open()` 用于打开文件；如果同名文件不存在，你也可以使用 `open()` 创建文件。

*   使用 `open()` 的示例：`open("CreatedFile.txt", 'w')`。

*   `'w'` 参数用于以写入模式打开文件。

*   `'x'` 参数用于以创建/写入模式打开文件。

*   `.write` 方法允许我们向文件添加文本。

*   使用 `.write` 方法的示例：`newFile.write("Here is some text.")`。

*   使用完文件后，务必使用 `close()` 函数关闭文件。

*   使用 `close()` 的示例：`newFile.close()`。

*   `'r'` 参数用于以读取模式打开文件。

*   `.read()` 方法读取文件中的所有文本。

*   使用 `.read()` 方法的示例：`print(readMe.read())`。

*   我们使用 `readline()` 读取文件的单行内容。

*   `readline()` 的示例：`print(readMe.readline())`。

*   追加参数 `'a'` 应用于向现有文件写入内容。使用 `'w'` 会覆盖现有文件的内容。

*   要操作目录，我们必须导入 `os`。

*   我们使用 `getcwd()` 查看当前目录。

*   使用 `getcwd()` 的示例：`os.getcwd()`。

*   我们使用 `mkdir()` 创建新目录。例如：`os.mkdir("newDirectory")`。

*   我们使用 `chdir()` 切换目录。例如：`os.chdir("C:/Users/YourName/")`。

*   我们可以使用 `rmdir()` 删除目录。例如：`os.rmdir("newDirectory")`。

*   我们可以使用 `os.remove()` 删除文件。例如：`os.remove('test.txt')`。

*   我们可以使用 `os.rename()` 重命名文件。例如：`os.rename('test.txt', 'newTest.txt')`。