# 4. 摆脱解释器

到目前为止，我们一直使用解释器编写代码。每输入一行，Python 程序就会解释它，并在屏幕上显示处理后的输出。从现在开始，我们将使用 IDLE。

要退出解释器（如果尚未退出），请按 `Ctrl+D` 或输入 `quit()`。不过请保持终端窗口打开！我们稍后会用到它。

## 什么是 IDLE？

在本书中，我们将使用 Raspbian 自带的集成开发环境（IDE）——IDLE，它是“集成开发与学习环境”（Integrated Development and Learning Environment）的缩写。

## 启动 IDLE

要启动 IDLE，请点击树莓派徽标，打开“编程”菜单，然后点击“Python 3 (IDLE)”。Python shell 将在一个新窗口中打开，如图 4-1 所示。

![../images/435550_2_En_4_Chapter/435550_2_En_4_Fig1_HTML.jpg](img/435550_2_En_4_Fig1_HTML.jpg)

图 4-1. 启动 IDLE 集成开发环境

## 新建文件

要新建文件，请点击“文件”➤“新建文件”，或按键盘上的 `Ctrl+N`（图 4-2）。

![../images/435550_2_En_4_Chapter/435550_2_En_4_Fig2_HTML.jpg](img/435550_2_En_4_Fig2_HTML.jpg)

图 4-2. 通过“文件”菜单选择“新建文件”来创建新的编辑器窗口

这将打开一个新的文本编辑器窗口，我们可以在其中输入构成程序的代码（图 4-3）。

![../images/435550_2_En_4_Chapter/435550_2_En_4_Fig3_HTML.jpg](img/435550_2_En_4_Fig3_HTML.jpg)

图 4-3. 用于编写 Python 程序的空白编辑器窗口

建议整理好你的工作，并知道如何轻松找到它。这里将展示一些基本的项目管理方法。我们首先在当前用户的主目录（通常是 `/home/pi`）中创建一个文件夹，并将这个新文件夹命名为“pygamebook”（不含引号）。我们将所有编写的程序都放在这个文件夹中。我们可能会为每个项目创建子文件夹，但“pygamebook”是我们的主文件夹。

在终端窗口/命令提示符中，输入以下命令，每行后按回车键，以创建 `pygamebook` 文件夹：

```
$ cd
$ mkdir pygamebook
```

第一行将确保“pygamebook”文件夹在你的主目录（`~`）中创建。第二行创建（`mkdir` 是“make directory”的缩写）一个名为“pygamebook”的目录。使用此文件夹保存你从本书中创建的所有文件。

## Hello, World!

大多数人编写的第一个计算机程序是在屏幕上显示“Hello, World!”消息的程序。本书也不例外！在空白窗口中输入以下代码，我们将逐行进行说明。

任何 Python 脚本文件的第一行都是 Python 解释器的位置。这被称为“hash-bang”，如下所示：

```
#!/usr/bin/python
```

所有程序都由 shell 运行。shell 是计算机操作系统的一部分，它控制程序对内存、磁盘驱动器等资源的访问。

由于源文件只是文本文件，这个 hash-bang 让 shell 知道这是一个脚本，应由位于 `/usr/bin/python` 的 Python 解释器运行。

现在我们已经有了这一行，可以开始编写程序了。在这个例子中，它非常简单；我们的标准“Hello World!”程序：

```
print("Hello, World!")
```

现在，你的编辑器窗口中应该有以下几行：

```
#!/usr/bin/python
print("Hello, World!")
```

通过点击“文件”➤“保存”或按键盘上的 `Ctrl+S` 来保存文件。当提示时，将文件保存为“hello.py”（不含引号），放到我们之前创建的“pygamebook”文件夹中。

### 从命令行运行

如果你想从命令提示符运行程序，还需要执行一个步骤。默认情况下，Raspbian 不会将文件设置为可执行；我们需要手动设置。在终端窗口中，进入“pygamebook”文件夹，并使用 `chmod` 命令使程序可执行。以下命令序列将完成此操作：

```
$ cd
$ cd pygamebook
$ chmod +x hello.py
```

这会将可执行标志添加到文件的属性中。没有此属性，操作系统将无法运行我们的程序。要在终端窗口中运行程序，请输入：

> *每个脚本只需添加一次可执行标志属性！*

```
$ ./hello.py
```

为什么我们要添加“./”？因为在 Raspbian 中，可执行文件是通过一系列路径搜索的。我们的新文件夹不在系统路径中，所以我们必须告诉系统它的位置。幸运的是，有一个快捷方式；当前目录被称为“.”。

如果你愿意，可以省略此步骤；实际上，只有像前面那样独立运行程序时才需要 hash-bang 行。如果省略该行，Raspbian shell 就不知道用什么程序来运行脚本。在这种情况下，你可以使用：

```
$ python hello.py
```

这将启动 python 并运行“hello.py”脚本（图 4-4）。

![../images/435550_2_En_4_Chapter/435550_2_En_4_Fig4_HTML.jpg](img/435550_2_En_4_Fig4_HTML.jpg)

图 4-4. 添加可执行属性并从命令行运行 `hello.py`

### 在 IDLE 中运行

要在 IDLE 中运行程序，请按键盘上的 `F5` 键，或单击菜单中的 Run ➤ Run Module（图 4-5）。

![../images/435550_2_En_4_Chapter/435550_2_En_4_Fig5_HTML.jpg](img/435550_2_En_4_Fig5_HTML.jpg)

图 4-5. 通过 Run 菜单选择 Run Module 或按键盘上的 `F5` 键来运行程序

程序运行时，你应该会在窗口中看到显示“Hello, World!”（图 4-6）。

![../images/435550_2_En_4_Chapter/435550_2_En_4_Fig6_HTML.jpg](img/435550_2_En_4_Fig6_HTML.jpg)

图 4-6. 在 IDLE 中运行 `hello.py`

从现在开始，本书将不再像前几章那样使用 Python 解释器，而是专注于为我们的 Python 程序编写脚本文件。

> *创建将从命令行运行的 Python 脚本文件时，始终将解释器的路径作为第一行，并以 hash-bang 形式呈现：`#!/usr/bin/python`*

在大多数情况下，我会在示例程序中省略这一行，并假设我们将从 IDLE 内部运行，或者使用 `python` 启动程序。

## 结论

Raspbian 包含一个名为 IDLE 的 Python IDE，可用于编辑和运行 Python 程序，而无需使用终端窗口。你仍然可以在终端窗口中运行使用 IDLE 创建的 Python 脚本，只需确保添加 hash-bang 行，以指明执行该脚本时应运行哪个 Python 解释器程序。

在整本书中，我会交替使用“脚本”和“程序”这两个术语。脚本是由程序解释以执行其中指令的文本文件。程序类似，但通常（但不总是）被编译为机器码。由于这些相似性，我不会在本书中纠结于 Python 源文件是称为程序还是脚本。