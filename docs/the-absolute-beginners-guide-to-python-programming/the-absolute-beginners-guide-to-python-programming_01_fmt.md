# 1. 计算机编程导论

什么是计算机程序？计算机是一种处理指令以完成任务的设备。这组指令被称为计算机程序。

计算机程序通常接收一些数据（例如字符串或数字）并执行计算以产生结果。我们通常将数据称为程序的输入，将结果称为程序的输出。

为了编写计算机程序，我们使用计算机编程语言。有许多不同的语言，例如 BASIC、C、C++和 Python。在本指南中，我们将重点介绍 Python 编程语言。

每个计算机程序都会操作数据以产生结果，因此大多数语言允许程序员为每个数据项选择名称。这些数据项被称为变量或常量。顾名思义，变量是在程序执行时可以包含不同值的项。常量则保持不变。

例如，如果我们编写一个计算球体体积的程序，我们可以为半径设置一个变量，为结果设置一个变量。我们还可以为圆周率 Pi 设置一个常量，因为它永远不会改变。

在较大的程序中，我们通常需要根据用户输入、计算结果或条件做出决策。在这种情况下，我们使用 `if` 语句。这被称为选择。

某些代码块可能还需要重复执行；在这种情况下，我们使用循环。这被称为重复。

Python 编程语言具有特定的功能，使我们能够实现前面概述的概念。本书将在后续章节中介绍其中的许多功能。

## 什么是 Python

Python 是一种高级语言，由吉多·范罗苏姆于 20 世纪 80 年代末开发，用于 Web 开发、科学应用、游戏、人工智能，并且非常适合用于计算机编程教学。

Python 被设计为一种易于阅读的语言。因此，它采用简洁的格式风格，并且经常在其它语言使用符号的地方使用英语关键字。

Python 是一种解释型编程语言，这意味着 Python 程序在文本编辑器中编写，然后通过 Python 解释器执行。

Python 被用于人工智能领域，并且可以在许多日常应用中找到。像 Spotify 这样的流媒体服务使用 Python 进行数据分析，特别是分析用户的收听习惯，以便提供关于关注哪位艺术家、特定用户可能对其他哪些音乐感兴趣等建议。Python 还被用于 Netflix 的机器学习算法中，用于向用户推荐相关内容、监控浏览习惯和营销。

在游戏开发领域，Python 被用作辅助语言，这意味着 Python 脚本用于为核心游戏引擎添加自定义功能、编写 AI 行为脚本或服务器端元素。Python 的性能不足以编写图形密集型的高端游戏；但是，您可以使用 `pygame` 模块用 Python 创建简单的游戏。

Python 用于 Web 开发，允许 Web 开发人员非常快速地开发动态 Web 应用程序。

Python 是一种多平台语言，可用于 Windows、MacOS、Linux 和 Raspberry Pi。

![](img/533819_1_En_1_Figa_HTML.jpg)

一张程序员在其笔记本电脑的软件窗口中输入计算机代码的照片。

要开始编码，您需要一台计算机——Windows、MacOS 或 Linux——以及一个带有 Python 解释器的集成开发环境（IDE）。

## 入门

在本节中，我们将了解如何安装 Python 解释器和开发环境。您可以在 Windows、Mac 或 Linux 上安装 Python。

### 环境设置

在开始编写程序之前，我们需要设置开发环境。我们将了解如何在 Windows、Mac 和 Linux 上安装 Python。

### 在 Windows 上安装

在我们的实验室中，使用的是 Windows 工作站，因此需要安装适用于 Windows 的 Python 集成开发环境。

打开网页浏览器，并访问以下网站：

[www.​python.​org/​downloads/​windows](https://www.python.org/downloads/windows)

在下载页面中，选择最新稳定版本的“可执行安装程序”。

![](img/533819_1_En_1_Figb_HTML.jpg)

下载网页上标记为“Python releases for windows”的部分，突出显示了稳定版本下的可执行安装程序。

当浏览器提示时，点击“运行”。如果你使用的是 Chrome 浏览器，则点击“python-x.x.x-amd64.exe”。

![](img/533819_1_En_1_Figc_HTML.jpg)

下载网页上标记为“Python releases for windows”的部分，展示了浏览器窗口底部已下载的文件。

安装程序启动后，请确保勾选“Add Python 3.x to PATH”，然后点击“Customize installation”并按照步骤完成安装。

![](img/533819_1_En_1_Figd_HTML.jpg)

一个标记为“Python 3.8.1, 64-bit setup”的软件安装程序对话框，展示了安装软件的说明。

请确保勾选所有可选功能对应的复选框。

![](img/533819_1_En_1_Fige_HTML.jpg)

一个标记为“Python 3.8.1, 64-bit setup”的软件安装程序对话框，展示了可选功能的复选框。

点击“Next”。

确保对话框顶部的“Install for all users”已选中。点击“Install”开始安装。

![](img/533819_1_En_1_Figf_HTML.jpg)

一个标记为“Python 3.8.1, 64-bit setup”的对话框，展示了高级选项的复选框，列表顶部是“为所有用户安装”。

点击“Disable path length limit”以确保 Python 在 Windows 上顺畅运行，并允许使用长文件名。

![](img/533819_1_En_1_Figg_HTML.jpg)

一个标记为“Python 3.8.1, 64-bit setup”的安装完成对话框，包含教程和文档的超链接，以及禁用路径长度限制的选项。

点击“Close”完成安装。

你可以在开始菜单的 Python 文件夹中找到 Python 集成开发环境（IDLE）和 Python 解释器。

![](img/533819_1_En_1_Figh_HTML.jpg)

Windows 开始菜单展示了展开的 Python 3.7 文件夹，其中包含 IDLE、Python 3.7、手册和模块文档，位于应用程序列表中。

我们将使用 IDLE Python 来编写程序。这是 Python 的集成开发环境。

![](img/533819_1_En_1_Figi_HTML.jpg)

标记为“Python 3.7.3 shell”和“starter dot p y”的 Shell 和代码编辑器窗口，展示了用户界面以及每个窗口顶部的选项。

在这里，你可以在编辑器中编写代码，然后执行和调试代码。你还会注意到代码编辑器提供了语法高亮功能，即关键字和文本以不同颜色突出显示，使代码更易于阅读。

### 在 MacOS 上安装

要使用官方安装程序安装 Python 3，请打开网页浏览器并访问以下网站：

[www.​python.​org/​downloads/​macos](https://www.python.org/downloads/macos)

点击 Download Python。

![](img/533819_1_En_1_Figj_HTML.png)

图片包含下载网页的一部分，标记为“下载 Mac OS 的最新版本”，突出显示了“Download Python 3.10.5”按钮。

你会在“下载”文件夹中找到该软件包。双击该软件包开始安装。

![](img/533819_1_En_1_Figk_HTML.png)

一个“下载”文件夹窗口突出显示了适用于 macOS 的 Python 3.10.5 安装程序包。

运行安装向导。点击“Continue”。

![](img/533819_1_En_1_Figl_HTML.jpg)

一个标记为“install Python”的软件安装程序对话框，展示了安装向导的欢迎页面，并附有软件介绍。

安装完成后，你可以在 Finder 或启动台中的“应用程序”文件夹中找到 Python。

### 在 Linux 上安装

如果你运行的是 Ubuntu 等 Linux 发行版，或者使用的是树莓派，你可以通过终端安装 Python。你可以在应用程序中找到终端应用。你也可以按键盘上的 **Control+Alt+T**。

![](img/533819_1_En_1_Figm_HTML.jpg)

一个 Linux 终端命令提示符窗口，展示了用于输入安装 Python 命令的字段。

在终端命令提示符下，输入以下命令。每行输入后按 Enter 键。

```
sudo apt update
sudo apt upgrade
```

输入以下命令来安装 Python：

```
sudo apt install python3 -y
```

Python 安装完成后，我们需要安装开发环境 IDLE。为此，请在提示符下输入以下命令：

```
sudo apt-get install idle3 -y
```

安装完成后，你可以在应用程序中找到 IDLE。

![](img/533819_1_En_1_Fign_HTML.png)

一个 Linux 应用程序菜单，通过点击屏幕左侧垂直停靠栏上的网格按钮打开，在应用程序列表中突出显示了 IDLE。

或者，你也可以在提示符下输入以下命令：

```
idle
```

排列你的窗口，以便同时看到代码窗口和 Shell。

![](img/533819_1_En_1_Figo_HTML.png)

标记为“untitled”和“IDLE shell 3.10.4”的代码编辑器和 Shell 窗口，展示了用户界面以及每个窗口顶部的选项。

## 总结

*   Python 是一种高级语言，其代码由解释器执行以产生输出。

*   Python 是一种跨平台语言，可用于 Windows、MacOS、Linux 和树莓派。

*   为了编写程序，我们使用 IDLE Python。这是 Python 的集成开发环境。