# 无需提及数据类型

```python
number = 10          # 这可以工作

number = "10"        # 这也可以工作
```

所以目前，变量 `number` 的值是 `"10"`。

## 代码缩进

缩进就是一行代码之前的制表符或空格。在 C++ 中，我们可能会使用缩进来组织代码块，但这并非强制要求。即使我们不保留任何缩进，C++ 代码也能编译，但在 Python 中则不同。我们应该将代码块保持在同一缩进级别；否则，会显示缩进错误。当缩进成为强制要求时，代码看起来整洁且可读性强。

## 分号

在 C/C++ 中，每条语句末尾的分号是强制性的，但在 Python 中则不是。你可以在 Python 中使用分号作为分隔符，而不是终止符；例如，如果你想在一行中编写一组代码，你可以用分号分隔来编写。这在 C++ 中也可以做到。

## Python 变量

你已经看到了 Python 如何处理变量。图 3-9 展示了如何赋值和打印基本数据类型，例如 `int`、`float` 和 `string`。这些示例在 Python 3.8 版本中测试过。

![图 3-9 Python 中的基本变量处理](img/453257_2_En_3_Fig9_HTML.jpg)

类似于 C/C++ 中的数组，Python 提供了*列表*和*元组*。列表中的值可以通过列表索引使用方括号（`[]`）来访问；例如，列表中的第一个元素可以通过 `a[0]` 下标访问，这与 C/C++ 中的数组类似。

图 3-10 和 3-11 展示了 Python 的列表和元组。

![图 3-10 Python 中的列表处理](img/453257_2_En_3_Fig10_HTML.jpg)

图 3-11 展示了我们如何使用 Python 元组。

![图 3-11 Python 中的元组处理](img/453257_2_En_3_Fig11_HTML.jpg)

元组的工作方式与列表类似，但元组用圆括号（`()`）括起来，而列表用方括号（`[]`）括起来。元组是一个只读列表，因为其值一旦初始化就无法更新，但在列表中，我们可以更新值。

Python 提供的下一个内置数据类型是字典。类似于实际的字典，它有一个键和与之关联的值。例如，在我们的字典中，有一个单词及其对应的含义。这里的单词是键，其含义是值。

图 3-12 展示了 Python 字典的工作原理。

![图 3-12 Python 中的字典处理](img/453257_2_En_3_Fig12_HTML.jpg)

如果我们给出字典中的键，它会返回与该键关联的值。

在下一节中，我们将介绍 Python 的条件语句。

## Python 输入与条件语句

与 C++ 类似，Python 也有 `if/else` 语句来检查条件。在下面的示例中，你将看到 Python 如何处理用户输入并根据输入做出决策。

程序的逻辑很简单。程序要求用户输入命令来移动机器人。如果用户输入了有效的命令，例如 `move_left`、`move_right`、`move_forward` 或 `move_backward`，程序会打印正在移动；否则，它会打印 `Invalid command`（参见图 3-13）。

![图 3-13 Python 中的输入处理和条件语句](img/453257_2_En_3_Fig13_HTML.jpg)

要从用户那里获取输入，我们可以使用 `input()` 函数。`input()` 函数接受任何类型的数据。以下是 `input()` 函数的语法：

```python
var = input("输入消息")
```

存储用户输入后，我们将输入与命令列表进行比较。以下是 `if/else` 语句的语法：

```python
if 表达式 1:
    语句(s1)
elif 表达式 2:
    语句(s2)
else:
    语句(s3)
```

每个表达式以冒号结束，之后你必须使用缩进来编写语句。如果不使用缩进，你会得到一个错误。

## Python：循环

Python 默认有 `while` 和 `for` 循环，但没有 `do while` 循环。图 3-14 展示了 Python 中 `while` 循环和 `for` 循环的用法。在这个例子中，机器人在 x 和 y 方向上的位置递增，如果到达特定位置，程序在打印一条消息后终止。

![图 3-14 Python 中 while 循环的用法](img/453257_2_En_3_Fig14_HTML.jpg)

以下是 `while` 循环的语法：

```python
while 表达式:
    语句(s)
```

在前面的例子中，表达式是 `(robot_x < 2 and robot_y < 2)`。

表达式中有两个条件。我们在两个条件之间执行 AND 逻辑。在 Python 中，`and` 和 `or` 是逻辑 AND 和逻辑 OR。

如果条件为真，则执行内部的语句。如前所述，我们必须对这个块使用正确的缩进。当表达式为假时，它退出循环并打印消息 `Destination is reached`。

如果我们运行这段代码，会得到如图 3-15 所示的输出。

![图 3-15 while 循环 Python 代码的输出](img/453257_2_En_3_Fig15_HTML.jpg)

我们可以使用 Python 中的 `for` 循环来实现相同的应用。图 3-16 展示了 `for` 循环的工作原理。

![图 3-16 Python for 循环代码](img/453257_2_En_3_Fig16_HTML.jpg)

在前面的代码中，`for` 循环从 0 执行到 100，递增 `robot_x` 和 `robot_y`，并检查机器人的位置是否在限制范围内。如果超出限制，它会打印消息并跳出 `for` 循环。

以下是 Python 中 `for` 循环的语法：

```python
for 迭代变量 in 序列:
    语句(s)
```

图 3-17 是前面代码的输出。

![图 3-17 Python for 循环代码的输出](img/453257_2_En_3_Fig17_HTML.jpg)

## Python：函数

众所周知，若想用不同的数据重复执行一段代码，可以将其编写为函数。大多数编程语言都具备定义函数的功能。

以下是在 Python 中定义函数的格式：

```python
def function_name(parameter):
    "function_docstring"
    function_code_block
    return [expression]
```

在 Python 中，函数定义的顺序很重要。函数调用应位于函数定义之后。`docstring` 函数本质上是一个注释，包含对函数的描述以及函数用法的示例。Python 中的注释使用单行 `#`，但如果注释位于代码块或文档字符串中，则应使用以下样式：

```python
'''
'''
```

图 3-18 展示了 Python 中函数的一个示例。

![图 3-18 Python 函数示例代码](img/453257_2_En_3_Fig18_HTML.jpg)

在图 3-18 中，你可以看到如何在 Python 中定义函数以及如何调用它。你可能会对 `if __name__ == "__main__"` 的用法感到困惑。这基本上是一种常见做法，类似于在 C++ 中使用 `int main()`。即使没有这行代码，程序也能运行。

如果你输入任何命令，它会调用相应的函数。函数定义在代码的顶部。同时请注意每个代码块中的缩进。图 3-19 中定义的函数没有任何参数，但你可以根据需要向函数传递参数。

![图 3-19 Python 函数的输出](img/453257_2_En_3_Fig19_HTML.jpg)

## Python：异常处理

异常是中断程序指令正常流程的事件。当 Python 遇到问题时，它会引发异常。如果我们捕获到一个异常，意味着程序遇到了错误。如果代码引发了异常，它可以处理该异常或终止程序。在本节中，我们将了解如何在 Python 中处理异常。

`try-except` 语句的一个简单示例是除零操作。图 3-20 展示了 `try-except` 的示例代码。

![图 3-20 Python try-except 示例](img/453257_2_En_3_Fig20_HTML.jpg)

每当用户为值 `b` 输入零时，由于除零操作会引发异常，并且该异常由 `except` 内部的语句处理。

## Python：类

本节展示如何在 Python 中编写类。如前所述，Python 是一种面向对象的编程语言，类似于 C++。两种语言中的 OOP 概念是相同的。以下是类定义的语法：

```python
class ClassName:
    'Optional class documentation string'
    class_suite
```

```
这里，文档字符串是一个可选组件，而 `class_suite` 包含类成员、数据属性和函数。Python 中的类是一个广泛的概念。让我们以图 3-21 作为入门类的基本示例。

![](img/453257_2_En_3_Fig21_HTML.jpg)

图 3-21 Python 类示例

图 3-21 展示了一个让机器人向前、向左、向右和向后移动的示例。该程序仅打印一条消息，并未实际移动机器人。让我们分析程序的每个部分。

以下代码是 Python 类的构造函数。每当我们创建此类的对象时，它都会首先执行。`self` 指的是当前对象。

```python
def __init__(self):
    print ("Started Robot")
```

以下函数是类的析构函数。每当对象被销毁时，就会调用析构函数。

```python
def __del__(self):
    print ("Robot stopped")
```

我们可以在类内部定义方法，这就是我们定义它的方式。在所有方法中，第一个参数应该是 `self`，这使得该函数成为类内部的函数。我们可以在函数中传递参数；在以下示例中，`distance` 是参数：

```python
def move_forward(self,distance):
    print ("Robot moving forward: "+str(distance)+"m")
```

在这个函数中，还有用于向后、向右和向左移动的函数。

现在让我们看看如何创建类的对象。以下代码行创建了对象。当创建对象时，会调用类的构造函数。

```python
obj = Robot()
```

初始化后，我们可以使用以下方法调用类内部的每个函数：

```python
obj.move_forward(2)
obj.move_backward(2)
obj.move_left(2)
obj.move_right(2)
```

当程序终止时，对象会调用析构函数。

图 3-22 显示了前面示例的输出。

![](img/453257_2_En_3_Fig22_HTML.jpg)

图 3-22 Python 类示例的输出

在下一节中，我们将学习如何在 Python 中处理文件。

### Python：文件

在机器人应用中，文件的写入和读取非常重要。你可能需要记录来自传感器的数据或编写配置文件。本节提供了一个在 Python 中向文件写入文本和从文件读取文本的示例程序（见图 3-23）。

![](img/453257_2_En_3_Fig23_HTML.jpg)

图 3-23 Python 文件 I/O 示例

当我们运行代码时，它会要求输入文本。文本数据保存到文件中，随后读取并打印在屏幕上。Python 代码的解释如下。

以下命令以读写模式创建文件句柄。与 C/C++ 类似，有几种文件操作模式，例如读取、写入和追加。在本例中，我们使用 `w+` 模式，在该模式下我们可以读取/写入文件。如果存在现有文件，它将被覆盖。

```python
file_obj = open("test.txt","w+")
```

要写入文件，我们可以使用以下命令。它将文本写入文件。

```python
file_obj.write(text)
```

要关闭文件，我们可以使用以下语句：

```python
file_obj.close()
```

要再次读取文件，我们可以使用 `'r'` 模式，如下所示：

```python
file_obj = open("test.txt",'r')
```

要从文件中读取一行，我们可以使用 `readline()` 函数：

```python
text = file_obj.readline()
```

图 3-24 显示了前面示例的输出。

![](img/453257_2_En_3_Fig24_HTML.jpg)

图 3-24 Python 文件 I/O 输出

### Python：模块

C++ 使用头文件来引入一个新的类或一组类。在 Python 中，我们使用*模块*来代替头文件。一个模块可以包含一个类、一个函数或变量。我们可以使用 `import` 命令将模块包含到代码中。以下是 `import` 语句的语法：

```python
import <module_name>
# 示例：import os; import sys
```

这些是 Python 中的标准模块。

如果一个模块中包含一系列类，而我们只需要某个特定的类，可以使用以下代码行：

```python
from <module_name> import <class_name>
# 示例：from os import system
```

模块本身就是 Python 代码，但我们也可以创建自己的模块。图 3-25 展示了一个测试模块，它可以被导入到我们的代码中并执行其内部的函数。

![](img/453257_2_En_3_Fig25_HTML.jpg)

图 3-25 自定义 Python 测试模块

`test.py` 文件包含一个名为 `execute()` 的函数，该函数会打印作为函数参数传入的文本。

Python 解释器中的一行代码展示了如何使用这个测试模块（见图 3-26）。

![](img/453257_2_En_3_Fig26_HTML.jpg)

图 3-26 Python 测试模块

需要注意的是，`test.py` 文件必须与程序或 Python shell 位于同一路径下；例如，如果 `test.py` 在 `Home` 文件夹中，那么 shell 的当前路径也应在同一文件夹中。

测试时，我们使用 `import` 语句导入测试模块。

我们通过以下语句创建一个名为 `obj` 的对象：

```python
obj = test.Test()
```

这会访问 `test` 模块内部的 `Test()` 类。创建对象后，我们就可以访问 `execute()` 函数。

简单的 Python 教程可在 [`www.tutorialspoint.com/python/`](http://www.tutorialspoint.com/python/) 获取。

### Python：处理串口

当我们构建机器人时，可能需要将各种传感器或微控制器板连接到笔记本电脑或树莓派等单板计算机上。大多数连接是通过 USB 或 UART 通信实现的（[`https://learn.sparkfun.com/tutorials/serial-communication`](https://learn.sparkfun.com/tutorials/serial-communication)）。使用 Python，我们可以对 PC 上的串口进行读写操作。这有助于从传感器/执行器读取数据，并向执行器写入控制命令。

Python 有一个名为 `PySerial` 的模块，用于与 PC 上的串口/COM 端口通信（[`https://pythonhosted.org/pyserial/`](https://pythonhosted.org/pyserial/)）。这个模块非常易于使用。让我们看看如何在 Ubuntu 中使用 Python 对串口进行读写操作。

### 在 Ubuntu 20.04 中安装 PySerial

在 Ubuntu 中安装 PySerial 是一项非常简单的任务。

方法 1：

```bash
$ sudo apt update
$ sudo apt install python3-serial
```

方法 2：

首先，在 Ubuntu 20.04 上为 Python 3 安装 `pip`，然后安装 PySerial。只需按照以下命令进行安装：

```bash
$ sudo apt update
$ sudo apt install python3-pip
$ sudo python -m pip install pyserial
```

安装模块后，插入你的串行设备；它可以是 USB 转串行设备，也可以是真正的串行设备。USB 转串行设备将 USB 协议转换为 UART 协议。以下是市场上两种最流行的 USB 转串行芯片：

*   `FTDI`：[`www.ftdichip.com`](http://www.ftdichip.com)
*   `Prolific`：[`www.prolific.com.tw/US/company.aspx?id=1`](http://www.prolific.com.tw/US/company.aspx%253Fid%253D1)

当你在基于 Linux 的系统中插入带有这些芯片的设备时，系统会自动加载设备驱动程序并创建一个串行设备。FTDI 和 Prolific 设备驱动程序在 Linux 内核中可用。你可以通过执行 `dmesg` 命令获取串行设备名称。该命令会显示内核消息（另见图 3-27）：

![](img/453257_2_En_3_Fig27_HTML.jpg)

图 3-27 `dmesg` 的输出显示了串行设备名称

```bash
$ dmesg
```

当你将串行设备插入 PC 并执行 `dmesg` 时，你会看到串行设备名称。在本例中，它是 `/dev/ttyACM1`。

要与设备通信，你可能需要更改设备权限。你可以使用 `chmod` 更改权限，或者将当前用户添加到 `dialout` 组，该组授予对串口的访问权限。

### 更改串行设备的权限

```
$ sudo chmod 777 /dev/ttyACM1
```

### 将用户添加到 dialout 组

```
$ sudo adduser $USER dialout
```

完成此操作后，使用图 3-28 中所示的代码来访问串口。

![图 3-28 向串口写入数据的 Python 示例代码](img/453257_2_En_3_Fig28_HTML.jpg)

在上述代码中，你可以看到通过以下代码导入 `serial` 模块：

```
import serial
```

以下是以给定波特率打开串口的命令：

```
ser = serial.Serial('/dev/ttyACM1',9600)
```

以下是向串口写入数据的命令：

```
ser.write(str.encode('Hello'))
```

以下是从串口读取数据的函数：

```
text = ser.readline()
```

你也可以使用以下命令：

```
text = ser.read()  # 这将读取 1 字节数据

text = ser.read(10)  # 读取 10 字节串行数据
```

上述代码可以与 Arduino、树莓派以及其他串行传感器设备进行交互。你可以在 [`http://pyserial.readthedocs.io/en/latest/shortintro.html`](http://pyserial.readthedocs.io/en/latest/shortintro.html) 了解更多关于 Python 串行编程的信息。

## Python：科学计算与可视化

在本节中，你将了解一些用于科学计算和可视化的流行 Python 库：

*   `Numpy` ([`www.numpy.org`](http://www.numpy.org))：科学计算的基础包
*   `Scipy` ([`www.scipy.org`](http://www.scipy.org))：用于数学、科学和工程的开源软件
*   `Matplotlib` ([`http://matplotlib.org`](http://matplotlib.org))：一个 Python 2D 绘图库，可生成出版质量的图形

### Python：机器学习与深度学习

Python 在实现机器学习和深度学习方面非常著名。以下是 Python 中流行的库：

*   `TensorFlow` ([`www.tensorflow.org`](http://www.tensorflow.org))：一个使用数据流图进行数值计算的开源库
*   `Keras` ([`https://keras.io/`](https://keras.io/))：一个高级神经网络 API，能够使用 `TensorFlow` 或 `Theano` 作为后端
*   `Caffe` ([`http://caffe.berkeleyvision.org`](http://caffe.berkeleyvision.org))：由伯克利 AI 研究（BAIR）和社区贡献者开发的深度学习框架
*   `Theano` ([`http://deeplearning.net/software/theano/`](http://deeplearning.net/software/theano/))：一个 Python 库，允许你高效地定义、优化和评估涉及多维数组的数学表达式
*   `Scikit-learn` ([`http://scikit-learn.org/`](http://scikit-learn.org/))：Python 中的一个简单机器学习库

### Python：计算机视觉

有两个与 Python 兼容的流行计算机视觉库：

*   `OpenCV` ([`https://opencv.org`](https://opencv.org/))：开源计算机视觉库，对学术和商业用途免费。它提供 C++、C、Python 和 Java 接口，并支持 Windows、Linux、macOS、iOS 和 Android。
*   `PIL` ([`www.pythonware.com/products/pil/`](http://www.pythonware.com/products/pil/))：Python 图像库，为你的 Python 解释器添加图像处理能力。

### Python：机器人学

Python 通过 `ROS` 为机器人编程提供了良好的接口。你可以在 [`http://wiki.ros.org/rospy`](http://wiki.ros.org/rospy) 探索更多关于 Python 使用 `ROS` 的能力。

### Python：集成开发环境（IDE）

有一些流行的集成开发环境（IDE）可以加快开发和调试速度。以下是三种常见的 IDE。

*   `PyCharm`：[`www.jetbrains.com/pycharm/`](http://www.jetbrains.com/pycharm/)
*   `Geany`：[`www.geany.org`](http://www.geany.org)
*   `Spyder`：[`https://github.com/spyder-ide`](https://github.com/spyder-ide)

## 总结

本章讨论了在 Ubuntu Linux 中进行 Python 编程的基础知识。掌握 Python 编程知识是使用 `ROS` 的前提条件。我们从 Ubuntu 中的 Python 解释器开始，了解了如何使用它。在学习了解释器之后，我们了解了如何创建 Python 脚本并在 Ubuntu 上运行它。接着，我们讨论了 Python 的基础知识，例如处理输入、输出、Python 循环、函数和类操作。在这些主题之后，我们了解了如何使用 Python 模块与串行设备进行通信。在本章末尾，我们介绍了用于科学计算、机器学习、深度学习和机器人学的 Python 库。

下一章将讨论机器人操作系统的基础知识及其重要的技术术语。

# 4. 使用 ROS 快速启动机器人编程

前三章讨论了使用机器人操作系统（`ROS`）编程机器人的前提条件。我们讨论了 Ubuntu Linux 的基础知识、`bash` 命令、C++ 编程的基本概念以及 Python 编程的基础知识。在本章中，我们将开始使用 `ROS`。在讨论 `ROS` 概念之前，我们先来讨论机器人编程以及如何进行编程。之后，我们将进一步了解 `ROS`、如何安装 `ROS` 及其架构。

接着，我们将了解 `ROS` 概念、`ROS` 命令行工具以及演示 `ROS` 功能的 `ROS` 示例。之后，我们将讨论 `ROS` GUI 工具和 `Gazebo` 模拟器的基础知识。最后，我们将学习如何在 `ROS` 中设置 `TurtleBot 3` 模拟器。

## 什么是机器人编程？

如你所知，机器人是一种包含传感器、执行器（电机）和计算单元的机器，它根据用户控制做出行为，或者可以根据传感器输入自行做出决策。我们可以说机器人的大脑就是计算单元。它可以是微控制器或 PC。机器人的决策和动作完全取决于运行在机器人大脑上的程序。这个程序可以是运行在微控制器上的固件，也可以是运行在 PC 或单板计算机（如树莓派）上的 C/C++ 或 Python 代码。机器人编程就是通过为机器人的大脑（即处理单元）编写程序，从而使机器人工作的过程。

图 4-1 展示了一个通用的机器人框图，其中包括编程部分。

![](img/453257_2_En_4_Fig1_HTML.png)

图 4-1

机器人的通用框图

任何机器人的主要组件都是执行器和传感器。执行器移动机器人的关节，提供旋转或直线运动。伺服电机、步进电机和直流减速电机都是执行器的类型。传感器提供机器人的状态和环境信息。机器人传感器的示例包括轮式编码器、超声波传感器和摄像头。

执行器由电机控制器控制，并与微控制器/PLC（可编程逻辑控制器）连接。有些执行器通过 PC 的 USB 直接控制。传感器也与微控制器或 PC 连接。超声波传感器和红外传感器与微控制器连接。像摄像头和激光扫描仪这样的高端传感器可以直接与 PC 连接。有一个电源/电池为所有机器人组件供电。还有一个紧急停止按钮用于停止/重置机器人的操作。机器人内部需要编程的两个主要部分是 PC 和微控制器/PLC。PLC 主要用于工业机器人。

简而言之，我们可以说机器人编程就是对机器人内部的 PC/SBC 和微控制器/PLC 进行编程，以便利用执行器和来自各种传感器的反馈来执行特定应用。机器人应用包括物体的拾取和放置、将机器人从 A 点移动到 B 点。多种编程语言都可以用于机器人编程。C/C++、Python、Java、C# 等语言用于 PC。微控制器使用嵌入式 C、Wiring 语言（基于 C++，用于 Arduino）以及 Mbed 编程（[`https://os.mbed.com`](https://os.mbed.com/)）。工业机器人应用使用 SCADA 或供应商的专有编程语言，例如 ABB 和 KUKA。这种编程是在工业机器人的示教器上完成的。`RAPID` 是 ABB 工业机器人中用于自动化机器人应用的编程语言。

机器人编程为机器人创造了自我决策的智能，实现了诸如 PID 等控制器来移动关节，自动化重复任务，并创建了机器人视觉应用。

## 为何机器人编程与众不同

机器人编程是计算机编程的一个子集。大多数机器人都有一个能做出决策的“大脑”，它可以是微控制器或个人电脑。机器人编程与传统编程的区别在于输入和输出设备。输入设备包括机器人传感器、示教器和触摸屏，输出设备则包括液晶显示器和执行器。

任何编程语言都可以用于机器人编程，但良好的社区支持、性能和原型开发速度使得 C++ 和 Python 成为最常用的语言。

以下是编程机器人所需的一些特性：

*   *线程*：如机器人框图所示，机器人中有许多传感器和执行器。为了在不同线程中处理不同的传感器和执行器，我们可能需要一种支持多线程的编程语言。这被称为*多任务处理*。每个线程可以相互通信以交换数据。
*   *高级面向对象编程*：如你所知，面向对象编程语言更具模块化，代码易于重用。与非面向对象编程语言相比，代码维护也更简单。这些特性为机器人打造了更好的软件。
*   *底层设备控制*：高级编程语言也能访问底层设备，例如 GPIO（通用输入/输出）引脚、串口、并口、USB、SPI 和 I2C。像 C/C++ 和 Python 这样的编程语言可以与底层设备协同工作，这也是它们更青睐树莓派和 Odroid 这类单板计算机的原因。
*   *易于原型开发*：快速构建机器人算法原型的能力，无疑是选择编程语言时的一个重要考量。Python 是快速构建机器人算法原型的一个好选择。
*   *进程间通信*：机器人拥有大量传感器和执行器。我们可以使用多线程架构，或者为每个任务编写独立的程序；例如，一个程序从摄像头获取图像并检测人脸，另一个程序将数据发送到嵌入式板卡。这两个程序可以相互通信以交换数据。这种特性催生了多个程序而非单一多线程系统的架构。多线程系统比并行运行多个程序更为复杂。套接字编程就是进程间通信的一个例子。
*   *性能*：如果我们使用高带宽传感器，例如深度摄像头和激光扫描仪，处理数据所需的计算资源显然很高。一门好的编程语言能够恰当地分配计算资源，而不会造成资源过载。C++ 语言是处理这类场景的好选择。
*   *社区支持*：在为机器人编程选择任何编程语言时，请确保该语言有足够的社区支持，包括论坛和博客。
*   *第三方库的可用性*：第三方库的可用性可以使我们的开发变得简单；例如，如果我们想做图像处理，可以使用像 `OpenCV` 这样的库。如果你的编程语言支持 `OpenCV`，那么开发图像处理应用就会更容易。
*   *现有机器人软件框架的支持*：有一些现成的机器人软件框架，如 `ROS`，可用于编程机器人。如果你的编程语言支持 `ROS`，那么构建机器人应用原型就会更容易。

## ROS 入门

到目前为止，我们已经讨论了机器人编程及其与其他计算机编程的不同之处。在本节中，我们将介绍一个独特的机器人编程软件平台：机器人操作系统，即 `ROS`（[`www.ros.org`](http://www.ros.org)）。

`ROS` 是一个免费且开源的机器人软件框架，用于商业和研究应用。`ROS` 框架提供了以下机器人编程能力：

*   *进程间的消息传递接口*：`ROS` 提供了一个消息传递接口，用于两个程序或进程之间的通信。例如，一个摄像头处理图像并找到图像中的坐标，然后将这些坐标发送给一个跟踪进程。跟踪进程通过使用电机来跟踪图像。如前所述，这是编程机器人所需的功能之一。这被称为*进程间通信*，因为两个进程正在相互通信。
*   *类似操作系统的特性*：顾名思义，`ROS` 并非真正的操作系统。它是一个元操作系统，提供了一些操作系统的功能。这些功能包括多线程、底层设备控制、包管理和硬件抽象。硬件抽象层使程序员能够对设备进行编程。其优势在于，我们可以为某个传感器编写代码，使其在不同供应商的产品上以相同方式工作。因此，当我们使用新传感器时，无需重写代码。包管理帮助用户以称为*包*的单元来组织软件。每个包都包含用于特定任务的源代码、配置文件或数据文件。这些包可以分发并安装到其他计算机上。
*   *高级编程语言支持和工具*：`ROS` 的优势在于它支持机器人编程中常用的编程语言，包括 C++、Python 和 Lisp。对 C#、Java、Node.js 等语言也有实验性支持。完整列表请参见 [`http://wiki.ros.org/Client%20Libraries`](http://wiki.ros.org/Client%2520Libraries)。`ROS` 为这些语言提供了客户端库，这意味着程序员可以在上述语言中获取 `ROS` 功能。例如，如果用户想要实现一个使用 `ROS` 功能的 Android 应用程序，可以使用 `rosjava` 客户端库。`ROS` 还提供了构建机器人应用程序的工具。借助这些工具，我们可以通过单个命令构建许多包。这种灵活性有助于程序员减少为应用程序创建构建系统所花费的时间。
*   *第三方库的可用性*：`ROS` 框架与大多数流行的第三方库集成；例如，集成了 `OpenCV`（[`https://opencv.org`](https://opencv.org/)）用于机器人视觉，集成了 `PCL`（[`http://pointclouds.org`](http://pointclouds.org)）用于 3D 机器人感知。这些库使 `ROS` 更加强大，程序员可以在其基础上构建强大的应用程序。
*   *现成算法*：这是一个非常有用的特性。`ROS` 实现了流行的机器人算法，例如 PID（[`http://wiki.ros.org/pid`](http://wiki.ros.org/pid)）、SLAM（同步定位与地图构建）（[`http://wiki.ros.org/gmapping`](http://wiki.ros.org/gmapping)），以及路径规划器如 A*、Dijkstra（[`http://wiki.ros.org/global_planner`](http://wiki.ros.org/global_planner)）和 AMCL（自适应蒙特卡洛定位）（[`http://wiki.ros.org/amcl`](http://wiki.ros.org/amcl)）。`ROS` 中实现的算法列表还在不断增加。这些现成算法缩短了构建机器人原型的开发时间。
*   *原型设计便捷*：`ROS` 的优势之一在于其现成的算法。此外，`ROS` 拥有可轻松复用于任何机器人的功能包；例如，我们可以通过定制 `ROS` 仓库中现有的移动机器人功能包，快速搭建自己的移动机器人原型。由于大多数功能包都是开源的，且可用于商业和研究目的，因此我们可以轻松复用 `ROS` 仓库。这有助于缩短机器人软件开发时间。
*   *生态系统/社区支持*：`ROS` 流行和发展的主要原因是社区支持。`ROS` 开发者遍布全球，他们积极开发和维护 `ROS` 功能包。庞大的社区支持包括开发者提出与 `ROS` 相关的问题。`ROS Answers` 是一个用于 `ROS` 相关查询的平台（[`https://answers.ros.org/questions/`](https://answers.ros.org/questions/)）。`ROS Discourse` 是一个在线论坛，`ROS` 用户在此讨论各种话题并发布与 `ROS` 相关的新闻（[`https://discourse.ros.org`](https://discourse.ros.org/)）。
*   *丰富的工具和模拟器*：`ROS` 内置了许多命令行和 GUI 工具，用于调试、可视化和模拟机器人应用。这些工具对于处理机器人任务非常有用。例如，`Rviz`（[`http://wiki.ros.org/rviz`](http://wiki.ros.org/rviz)）工具用于可视化摄像头、激光扫描仪、惯性测量单元等数据。对于机器人模拟，则有 `Gazebo`（[`http://gazebosim.org`](http://gazebosim.org)）等模拟器。

### ROS 方程式

`ROS` 项目可以用一个简单的方程式来定义，如图 4-2 所示。

![](img/453257_2_En_4_Fig2_HTML.jpg)

图 4-2

ROS 方程式

“管道”即消息传递接口。

`ROS` 还有许多其他功能，我们将在后续章节中探讨。

### ROS 前后的机器人编程

让我们看看自 `ROS` 项目启动以来，机器人编程领域发生了哪些变化。

### ROS 的历史

以下是 `ROS` 项目的一些历史里程碑：

*   `ROS` 项目于 2007 年在斯坦福大学启动，由机器人专家 Morgan Quigly（[`http://people.osrfoundation.org/morgan/`](http://people.osrfoundation.org/morgan/)）领导。最初，它是一组为斯坦福大学机器人开发的软件。
*   2007 年晚些时候，一家名为 Willow Garage（[`www.willowgarage.com/`](http://www.willowgarage.com/)）的机器人研究初创公司接管了该项目，并命名为 `ROS`，即机器人操作系统（Robot Operating System）的缩写。
*   2009 年，`ROS 0.4` 发布，并开发了一个名为 `PR2` 的可运行的 `ROS` 机器人。
*   2010 年，`ROS 1.0` 发布。其许多功能至今仍在使用。
*   2010 年，`ROS C Turtle` 发布。
*   2011 年，`ROS Diamondback` 发布。
*   2011 年，`ROS Electric Emys` 发布。
*   2012 年，`ROS Fuerte` 发布。
*   2012 年，`ROS Groovy Galapagos` 发布。
*   2012 年，开源机器人基金会（`OSRF`）接管了 `ROS` 项目。
*   2013 年，`ROS Hydro Medusa` 发布。
*   2014 年，`ROS Indigo Igloo` 发布；这是第一个长期支持（`LTS`）版本，意味着在很长一段时间内（通常为五年）提供更新和支持。
*   2015 年，`ROS Jade Turtle` 发布。
*   2016 年，`ROS Kinetic Kame` 发布。这是 `ROS` 的第二个 `LTS` 版本。
*   2017 年，`ROS Lunar Loggerhead` 发布。
*   2018 年 5 月，`ROS` 的第 12 个版本 `Melodic Morenia` 发布。
*   2020 年 5 月，`ROS Noetic Ninjemys` 发布。

`ROS` 项目的时间线和更详细的历史可在 [`www.ros.org/history/`](http://www.ros.org/history/) 查阅。

`ROS` 的每个版本都称为一个 `ROS` 发行版。你可能熟悉 Linux 发行版，例如 Ubuntu、Debian、Fedora 等。

图 4-3 展示了 `ROS` 发行版的完整列表（[`http://wiki.ros.org/Distributions`](http://wiki.ros.org/Distributions)）。

![](img/453257_2_En_4_Fig3_HTML.jpg)

图 4-3

ROS 发行版

如果你追求最新的 `ROS` 功能，可以选择新发行版；如果你需要稳定的功能包，可以选择 `LTS` 版本。在图 4-3 中，推荐的发行版是 `ROS Noetic Ninjemys`。本书中的示例均使用 `Noetic Ninjemys`。

`ROS` 现在由 Open Robotics（前身为开源机器人基金会）开发和维护（[`www.osrfoundation.org`](http://www.osrfoundation.org)）。

## ROS 前后对比

在 `ROS` 项目之前，机器人领域已有活跃的开发，但缺乏一个通用的平台和社区来开发机器人应用。每个开发者都为自己的机器人创建软件，而这些软件在大多数情况下无法复用于其他机器人。开发者必须为每个机器人从头编写代码，这非常耗时。此外，大部分代码没有得到积极维护，因此软件缺乏支持。同时，开发者需要自行实现标准算法，这进一步延长了机器人原型开发的时间。

`ROS` 项目之后，情况发生了变化。现在有了一个开发机器人应用的通用平台。它免费且开源，可用于商业和研究目的。现成的算法随手可得，无需再自行编码。庞大的社区支持使开发变得更加容易。简而言之，`ROS` 项目改变了机器人编程的面貌。

## 为何使用 ROS？

这是开发者在寻找编程平台时常问的问题。尽管 `ROS` 功能众多，但在某些领域，`ROS` 仍无法使用或不推荐使用。例如，在自动驾驶汽车领域，我们可以使用 `ROS` 制作原型，但开发者不推荐使用 `ROS` 来制造实际产品。这是由于各种问题，如安全性、实时处理等。`ROS` 可能在某些领域不太适用，但在其他领域则完全契合。在企业机器人研究中心和大学里，`ROS` 是原型设计的理想选择。并且，经过大量微调后，`ROS` 也被用于某些机器人产品中（但不包括自动驾驶汽车）。

一个名为 `ROS 2.0` 的项目正在开发现有 `ROS` 的改进版本，在安全性和实时处理方面表现更佳（[`https://github.com/ros2/ros2/wiki`](https://github.com/ros2/ros2/wiki)）。`ROS 2.0` 未来可能成为机器人产品的良好选择。

## 安装 ROS

这是 `ROS` 开发中的一个重要步骤。在你的电脑上安装 `ROS` 是一个直接了当的过程。在安装之前，你应该了解支持 `ROS` 的各种平台。

图 4-4 展示了可以安装 `ROS` 的各种操作系统。如前所述，`ROS` 并非一个操作系统，但它需要一个宿主操作系统才能运行。

![](img/453257_2_En_4_Fig4_HTML.jpg)

图 4-4

支持 ROS 的操作系统

Ubuntu Linux 是安装 `ROS` 最受青睐的操作系统。如图 4-4 所示，`ROS` 支持 Ubuntu 32 位和 64 位系统，以及 ARM 32 位和 64 位系统。这意味着 `ROS` 可以在 PC/台式机以及像树莓派（[`http://raspberrypi.org`](http://raspberrypi.org)）、Odroid（[`www.hardkernel.com/main/main.php`](http://www.hardkernel.com/main/main.php)）和 NVIDIA TX1/TX2（[`www.nvidia.com/en-us/autonomous-machines/embedded-systems/`](http://www.nvidia.com/en-us/autonomous-machines/embedded-systems/)）这样的单板计算机上运行。Debian Linux（[`www.debian.org`](http://www.debian.org)）对 `ROS` 也有良好的支持。

在 OS X 和其他操作系统中，`ROS` 仍处于实验阶段，这意味着 `ROS` 的功能尚不完善。

让我们继续安装步骤。如果你使用的是运行 Ubuntu armhf 或 arm64 的 PC 或 ARM 板，可以按照 [`http://wiki.ros.org/ROS/Installation`](http://wiki.ros.org/ROS/Installation) 上的步骤进行操作。

当你访问这个 wiki 页面时，它会询问你需要安装哪个 `ROS` 版本。图 4-5 是一个典型的网站截图。

![](img/453257_2_En_4_Fig5_HTML.jpg)

图 4-5

选择 ROS 发行版

如前所述，我们选择 `ROS Noetic Ninjemys`，因为它是最新的 `LTS` 稳定版本。

点击你想要的发行版后，你会看到支持该发行版的操作系统列表。`ROS Noetic` 支持的操作系统列表如图 4-4 所示。

选择 Ubuntu 20.04 操作系统。当你选定操作系统后，会得到一组安装说明。位于 [`http://wiki.ros.org/noetic/Installation`](http://wiki.ros.org/noetic/Installation) 的 wiki 页面提供了在 Ubuntu 中设置 `ROS` 的直接指南。

我们可以通过两种方式安装 `ROS`：二进制安装或源码编译。第一种方法简单且耗时较少。二进制安装允许你直接从预构建的二进制文件安装 `ROS`。而源码编译则需要通过编译 `ROS` 源代码来生成可执行文件。这需要更多时间，并且取决于你电脑的配置。

本书中，我们将采用二进制安装方式。

以下是安装步骤：

1.  *配置 Ubuntu 软件源*：Ubuntu 软件源是 Ubuntu 软件的组织存放地，通常位于服务器上，用户可以访问并安装其中的应用程序。以下是 Ubuntu 中的软件源：
    1.  *Main*：Ubuntu 官方支持的自由开源软件。
    2.  *Universe*：社区维护的自由开源软件。
    3.  *Restricted*：包含专有设备驱动程序。
    4.  *Multiverse*：受版权和法律问题限制的软件。

要安装 `ROS`，我们必须启用对所有软件源的访问权限，以便 Ubuntu 能够从这些软件源中获取软件包。图 4-6 展示了如何操作。只需在 Ubuntu 中搜索“Software & Updates”（软件与更新）即可。

![](img/453257_2_En_4_Fig6_HTML.jpg)

图 4-6

在 Ubuntu 中搜索“Software & Updates”应用程序

图 4-7 展示了如何启用对每个软件源的访问。你也可以选择服务器位置。你可以使用你所在国家的服务器，也可以使用 Ubuntu 主服务器。

![](img/453257_2_En_4_Fig7_HTML.jpg)

图 4-7

Ubuntu 中的“Software & Updates”应用程序

好的，你已经完成了第一步。

1.  *设置你的 `sources.list`*：这是 `ROS` 安装中的一个重要步骤。它会添加存储二进制文件的 `ROS` 仓库信息。完成此步骤后，Ubuntu 就能获取这些软件包。以下是用于此操作的命令：

```
```


# 安装 ROS Noetic

## 1. 添加 ROS 软件源

在终端中执行以下命令：

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```

此命令会创建一个名为 `/etc/apt/sources.list.d/ros-latest.list` 的新文件，并向其中添加以下行：

```
deb http://packages.ros.org/ros/ubuntu xenial main
```

如果我们在 `sources.list` 文件夹中创建此文件并添加此行，那么只有 Ubuntu 包管理器才能获取该包列表。

**注意**：如果你在终端中执行 `$ lsb_release -sc`，你会得到输出 “`xenial`”。

## 2. 安装依赖工具

### 2.1 安装 curl

`curl`（cURL-client URL）是一个用于向服务器传输数据或从服务器接收数据的命令行工具。我们需要这个命令来设置安装 ROS debian 软件包的密钥。

```bash
sudo apt install curl
```

### 2.2 添加密钥

在 Ubuntu 中，如果我们想下载一个二进制文件或软件包，我们必须向系统添加一个安全密钥来验证下载过程。使用这些密钥进行身份验证的软件包是可信的。以下是添加密钥的命令：

```bash
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add –
```

## 3. 更新软件包列表

当我们更新列表时，来自 ROS 仓库的软件包也会被列出。我们使用以下命令来更新 Ubuntu 仓库：

```bash
sudo apt-get update
```

## 4. 安装 ROS Noetic 软件包

获取列表后，我们使用以下命令下载并安装软件包：

```bash
sudo apt install ros-noetic-desktop-full
```

此命令会安装 ROS 中的所有必要软件包，包括工具、模拟器和基本的机器人算法。下载和安装所有这些软件包需要一些时间。

## 5. 初始化 rosdep

安装完所有软件包后，我们需要安装一个名为 `rosdep` 的工具，它对于安装 ROS 软件包的依赖包非常有用。例如，一个典型的 ROS 软件包可能需要一些依赖包才能正常工作。`rosdep` 会检查依赖包是否可用，如果不可用，它会自动安装它们。

以下命令安装 `rosdep` 工具：

```bash
sudo rosdep init
rosdep update
```

## 6. 设置 ROS 环境

这是安装 ROS 后的一个重要步骤。如前所述，ROS 附带了许多工具和库。为了访问这些命令行工具和软件包，即使它们已经安装在我们的系统上，我们也必须设置 ROS 环境才能访问这些命令。以下命令会在你的 home 文件夹中的 `.bashrc` 文件中添加一行，该行会在每个新终端中设置 ROS 环境：

```bash
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
```

接下来，输入以下命令将环境添加到当前终端：

```bash
source ~/.bashrc
```

是的，你快要完成了。还剩一小步。

## 7. 设置构建软件包的依赖项

这一步的用途可以通过一个例子来解释。想象一下，你正在使用一个拥有超过 100 个软件包的机器人。如果你想在一台计算机上设置这些软件包，那么管理安装这些软件包所需的所有依赖项是很困难的。在这种情况下，像 `rosinstall` 这样的工具就很有用。这个工具可以用一条命令安装所有软件包。在这一步中，我们实际上就是在安装这类工具。

```bash
sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential
```

## 8. 验证安装

恭喜，你已经完成了安装。你可以使用以下命令来验证你的安装是否正确：

```bash
rosversion -d
```


如果你得到 `noetic` 作为输出，那么你的安装就一切就绪了。

## 支持 ROS 的机器人和传感器

图 4-8 展示了一些使用 ROS 的流行机器人。在 ROS 中工作的机器人完整列表位于 [`http://robots.ros.org`](http://robots.ros.org)。

![](img/453257_2_En_4_Fig8_HTML.jpg)

图 4-8 在 ROS 中工作的机器人

以下是图 4-8 中展示的机器人：

1.  `Pepper` ([`www.ald.softbankrobotics.com/en/robots/pepper`](http://www.ald.softbankrobotics.com/en/robots/pepper))：一种用于以多种方式协助人们的服务机器人。
2.  `REEM-C` ([`http://pal-robotics.com/en/products/reem-c/`](http://pal-robotics.com/en/products/reem-c/))：一种主要用于研究目的的全尺寸人形机器人。
3.  `TurtleBot 2` ([`www.turtlebot.com/turtlebot2/`](http://www.turtlebot.com/turtlebot2/))：一种主要用于研究和教育目的的简单移动机器人平台。
4.  `Robonaut 2` ([`https://robonaut.jsc.nasa.gov/R2/`](https://robonaut.jsc.nasa.gov/R2/))：一种 NASA 机器人，旨在自动化国际空间站上的各种任务。
5.  `Universal Robot` 机械臂 ([`www.universal-robots.com/products/ur5-robot`](http://www.universal-robots.com/products/ur5-robot))：一种流行的半工业机器人，广泛用于自动化制造业中的各种任务。

ROS 也支持多种传感器。这些传感器的完整列表可在 [`http://wiki.ros.org/Sensors`](http://wiki.ros.org/Sensors) 找到（见图 4-9）。

![](img/453257_2_En_4_Fig9_HTML.jpg)

图 4-9 支持 ROS 的流行传感器

以下描述了图 4-9 中展示的每个传感器：

1.  `Velodyne` ([`http://velodynelidar.com`](http://velodynelidar.com))：主要用于自动驾驶汽车的流行激光雷达。
2.  `ZED Camera` ([`www.stereolabs.com`](http://www.stereolabs.com))：一种流行的立体深度相机。
3.  `TeraRanger` ([`www.terabee.com`](http://www.terabee.com))：一种用于 2D 和 3D 深度感知的新型传感器。
4.  `Xsense MTi IMU` ([`www.xsens.com/products/`](http://www.xsens.com/products/))：一种精确的 IMU 解决方案。
5.  `Hokuyo Laser` ([`www.hokuyo-aut.jp/`](http://www.hokuyo-aut.jp/))：一种流行的激光扫描仪。
6.  `Intel RealSense` ([`https://realsense.intel.com`](https://realsense.intel.com/))：用于机器人导航和地图构建的 3D 深度传感器。

## 流行的 ROS 计算平台

图 4-10 展示了一些常用的兼容 ROS 的计算平台。

![](img/453257_2_En_4_Fig10_HTML.jpg)

图 4-10 运行 ROS 的流行计算单元

1.  `NVIDIA TX1/TX2` ([`www.nvidia.com/en-us/autonomous-machines/embedded-systems-dev-kits-modules/`](http://www.nvidia.com/en-us/autonomous-machines/embedded-systems-dev-kits-modules/))：能够运行深度学习应用和计算密集型应用。该板卡具有基于 ARM 的 64 位处理器，可以运行 Ubuntu。该平台在自主机器人应用（尤其是无人机）中非常流行。
2.  `Raspberry Pi 3` ([`www.raspberrypi.org/products/raspberry-pi-3-model-b/`](http://www.raspberrypi.org/products/raspberry-pi-3-model-b/))：用于教育和研究的非常流行的单板计算机。机器人技术是一个关键领域。
3.  `Intel NUC` ([`www.intel.com/content/www/us/en/products/boards-kits/nuc.html`](http://www.intel.com/content/www/us/en/products/boards-kits/nuc.html))：基于 x86_64 平台，基本上是台式电脑的微型版本。
4.  `Odroid XU4` ([`www.hardkernel.com/main/main.php`](http://www.hardkernel.com/main/main.php))：Odroid 系列板卡与 Raspberry Pi 类似，但具有更好的配置和性能。它基于 ARM 架构。

## ROS 架构与概念

我们已经讨论了 ROS、它的特性以及如何安装。在本节中，我们将深入探讨 ROS 的架构及其重要概念。基本上，ROS 是一个用于两个程序或进程之间通信的框架。例如，如果程序 A 想要向程序 B 发送数据，而程序 B 也想要向程序 A 发送数据，我们可以使用 ROS 轻松实现。那么问题来了，我们是否可以直接使用 Socket 编程来实现呢？是的，可以，但如果我们构建越来越多的程序，它会变得复杂，因此 ROS 是进程间通信的一个好选择。

在机器人中，我们真的需要进程间通信吗？没有它，我们能对机器人进行编程吗？第一个问题的答案在图 4-11 中解释。

![](img/453257_2_En_4_Fig11_HTML.jpg)

图 4-11 一个带有执行器和传感器的典型机器人模块

一个机器人可能有许多传感器和执行器，以及一个计算单元。我们如何控制这么多执行器并处理如此多的传感器数据？我们能在单个程序中完成吗？是的，但这不是一个好的做法。更好的方法是，我们可以编写独立的程序来处理传感器数据和控制执行器，并且通常，我们可能需要在这些程序之间交换数据。这就是我们使用 ROS 的场景。

那么，没有 ROS 我们能对机器人进行编程吗？是的，但软件的复杂性会随着执行器和传感器数量的增加而增加。

让我们看看在 ROS 中两个程序之间是如何进行通信的。图 4-12 展示了 ROS 的基本框图。

![](img/453257_2_En_4_Fig12_HTML.jpg)

图 4-12 ROS 通信框图

图 4-12 显示了两个程序，分别标记为节点 1 和节点 2。当任何一个程序启动时，一个节点会与一个名为 `ROS Master` 的 ROS 程序进行通信。该节点将其所有信息发送给 `ROS Master`，包括它发送或接收的数据类型。发送数据的节点称为*发布者节点*，接收数据的节点称为*订阅者节点*。`ROS Master` 拥有在计算机上运行的所有发布者和订阅者的信息。如果节点 1 发送一个名为“A”的特定数据，并且节点 2 需要相同的数据，那么 `ROS Master` 会将信息发送给这些节点，以便它们能够相互通信。

ROS 节点可以相互发送不同类型的数据，包括基本数据类型，如整数、浮点数、字符串等。被发送的不同数据类型称为 *ROS 消息*。使用 ROS 消息，我们可以发送单一数据类型的数据，或者包含不同数据类型的多个数据。这些消息通过一个称为 *ROS 话题*的消息总线或路径发送。每个话题都有一个名称；例如，一个名为“chatter”的话题发送一个字符串消息。

当一个 ROS 节点发布一个话题时，它会发送一个带有 ROS 消息的 ROS 话题，并且该消息包含与消息类型对应的数据。

在图 4-12 中，ROS 话题正在被节点 1 和节点 2 发布和订阅。这个过程在 `ROS Master` 相互交换节点详细信息时开始。

接下来，让我们了解一些在使用 ROS 时用到的重要概念和术语。它们可以分为三类：ROS 文件系统、ROS 计算概念和 ROS 社区。

## ROS 文件系统

ROS 文件系统包括包、元包、包清单、仓库、消息类型和服务类型。

ROS 包是 ROS 软件的独立单元，或者说*原子单元*。所有源代码、数据文件、构建文件、依赖项和其他文件都组织在包中。一个 ROS 元包为一特定应用将一组相似的包分组。ROS 元包没有任何源文件或数据文件。它包含相似包的依赖项。ROS 元包用于组织一组包。

*包清单*是一个放置在 ROS 包内部的 XML 文件。它包含 ROS 包的所有主要信息，包括包名称、描述、作者、依赖项等。一个典型的 `package.xml` 文件如下所示：

```

test_pkg

0.0.1

The test package

robot

BSD

catkin

.................           ............... .

catkin

....... .                    ............ .

```

*ROS 仓库*是共享一个通用版本控制系统的 ROS 包的集合。

*消息类型描述*是对新 ROS 消息类型的定义。ROS 中有现成的数据类型可以直接用于我们的应用，但如果我们想创建一个新的 ROS 消息，也是可以的。新的消息类型可以定义并存储在包内的 `msg` 文件夹中。

与消息类型类似，*服务类型定义*包含我们自己的服务定义。它存储在 `srv` 文件夹中。

图 4-13 展示了一个典型的 ROS 包文件夹。

![](img/453257_2_En_4_Fig13_HTML.jpg)

图 4-13

一个典型的 ROS 包结构

## ROS 计算概念

这些是与 ROS 计算概念相关的术语：

*   *ROS 节点*：使用 ROS API 执行计算的进程。
*   *ROS Master*：连接 ROS 节点的中间程序。
*   *ROS 参数服务器*：一个通常与 ROS Master 一起运行的程序。用户可以在该服务器上存储各种参数或值，所有节点都可以访问它。用户也可以设置参数的隐私性。如果是公共参数，所有节点都有访问权限；如果是私有参数，则只有特定节点可以访问该参数。
*   *ROS 话题*：ROS 节点可以在其中发送消息的命名总线。一个节点可以发布或订阅任意数量的话题。
*   *ROS 消息*：消息基本上是通过话题传输的。存在基于基本数据类型的现有消息，用户也可以编写自己的消息。
*   *ROS 服务*：我们已经了解了 ROS 话题，它拥有发布和订阅机制。ROS 服务则拥有请求/回复机制。服务调用是一个函数，可以在客户端节点发送请求时被调用。创建服务调用的节点称为服务端节点，而调用该服务的节点称为客户端节点。
*   *ROS Bag*：一种用于保存和回放 ROS 话题的有用方法。也用于记录来自机器人的数据以便后续处理。

## ROS 社区

以下是用于交换 ROS 软件和知识的术语：

*   *ROS 发行版*是版本化包的集合。
*   *ROS Wiki* 包含关于如何设置和编程 ROS 的教程。
*   *ROS Answers* ([`https://answers.ros.org/questions/`](https://answers.ros.org/questions/)) 提供 ROS 的查询和解决方案，类似于 Stack Overflow。
*   *ROS Discourse* ([`https://discourse.ros.org`](https://discourse.ros.org/)) 是一个论坛，开发者可以在其中分享新闻并提出与 ROS 相关的问题。

如果你想了解更多关于 ROS 概念的信息，请访问 [`http://wiki.ros.org/ROS/Concepts`](http://wiki.ros.org/ROS/Concepts)。

## ROS 命令行工具

本节讨论 ROS 命令行工具。这些工具有什么用？它们能让我们的工作更轻松。我们可以使用不同的 ROS 工具来探索 ROS 的各个方面。几乎所有的 ROS 功能都可以通过这些工具来实现。命令行工具在 Linux 终端中执行；与 Linux 中的其他命令一样，我们也可以使用 ROS 命令工具。

`roscore` 命令是 ROS 中一个非常重要的工具。当我们在终端中运行此命令时，它会启动 ROS 主节点、参数服务器和一个日志节点。运行此命令后，我们就可以运行任何其他 ROS 程序/节点了。因此，在一个终端窗口中运行 `roscore`，并使用另一个终端窗口输入下一个命令来运行一个 ROS 节点。如果你在终端中运行 `roscore`，可能会看到如图 4-14 所示的消息。

![](img/453257_2_En_4_Fig14_HTML.jpg)

图 4-14

`roscore` 消息

你可以在终端中看到关于启动 ROS 主节点的消息。你还会看到 ROS 主节点的地址。

`rosnode` 命令用于探索 ROS 节点的所有方面。例如，我们可以列出系统上运行的 ROS 节点数量。如果你输入任何命令，都会获得该工具的完整帮助信息。

以下是 `rosnode` 的常见用法：

```
$ rosnode list
```

图 4-15 显示了系统上正在运行的节点列表。这是 `rosnode list` 的典型输出。

![](img/453257_2_En_4_Fig15_HTML.jpg)

图 4-15

`rosnode list` 命令的输出

`rostopic` 命令提供有关系统中发布/订阅的话题的信息。此命令对于列出话题、打印话题数据和发布数据非常有用。

```
$ rostopic list
```

如果有一个名为 `/chatter` 的话题，我们可以使用以下命令打印/回显话题数据：

```
$ rostopic echo /chatter
```

如果我们想发布一个带有数据的话题，可以轻松地使用此命令：

```
$ rostopic pub topic_name msg_type data
```

以下是一个示例：

```
$ rostopic pub /hello std_msgs/String "Hello"
```

发布后，你也可以回显同一个话题。请注意，如果你在一个终端中运行这些命令，`roscore` 应该正在运行。

图 4-16 是 `rostopic echo` 和 `publish` 的截图。

![](img/453257_2_En_4_Fig16_HTML.jpg)

图 4-16

`rostopic echo` 和 `publish` 的输出

图 4-16 是 Terminator ([`https://launchpad.net/terminator`](https://launchpad.net/terminator)) 应用程序，其中屏幕被分割成多个独立的终端会话。一个会话正在运行 `roscore`。第二个会话正在发布一个话题。第三个会话正在回显同一个话题。

`rosversion` 命令用于检查你的 ROS 版本。

以下命令检索当前的 ROS 版本：

```
$ rosversion -d
输出: noetic
```

`rosparam` 命令提供参数服务器中加载的参数列表。

你可以使用以下命令列出系统中的参数：

```
$ rosparam list
```

图 4-17 展示了如何设置和获取参数。

![](img/453257_2_En_4_Fig17_HTML.jpg)

图 4-17

`rosservice set` 和 `get` 的输出

你可以在此处获取命令：

```
设置参数
$ rosparam set parameter_name value
例如: $ rosparam set hello "Hello"

获取参数
$ rosparam get parameter_name
$ rosparam get hello
输出: "Hello"
```

`roslaunch` 命令在 ROS 中也很有用。如果你想同时运行超过十个 ROS 节点，逐个启动它们非常困难。在这种情况下，我们可以使用 `roslaunch` 文件来避免这种困难。ROS 启动文件是 XML 文件，你可以在其中插入你想要运行的每个节点。`roslaunch` 命令的另一个优点是它会同时执行 `roscore` 命令，因此我们无需为运行节点而额外运行 `roscore` 命令。

以下是运行 `roslaunch` 文件的语法。“`roslaunch`” 是运行启动文件的命令，同时我们必须指定包名和启动文件名。

```
$ roslaunch ros_pkg_name launch_file_name
```

`roslaunch roscpp_tutorials talker_listener.launch` 是一个示例。

要运行一个 ROS 节点，你必须使用 `rosrun` 节点。它的用法非常简单。

```
$ rosrun ros_pkg_name node_name
```

```
`rosrun roscpp_tutorials talker` 是一个示例。

## ROS 演示：Hello World 示例

本节演示一个基本的 ROS 示例。该示例已安装在 ROS 中。

有两个节点：`talker` 和 `listener`。`talker` 节点发布一个字符串消息。`listener` 节点订阅它。在此过程的示例中，`talker` 发布一条 Hello World 消息，`listener` 订阅它并打印出来。

图 4-18 展示了这两个节点的示意图。如前所述，两个节点都需要与 ROS 主节点通信以获取来自另一个节点的信息。

![](img/453257_2_En_4_Fig18_HTML.jpg)

图 4-18

`talker` 和 `listener` 节点之间的通信

让我们使用以下命令开始示例。

在 ROS 中启动任何节点的第一步是 `roscore`。

```
$ roscore
```

在另一个终端中使用以下命令启动 `talker` 节点：

```
$ rosrun roscpp_tutorials talker
```

现在你会看到消息打印在终端屏幕上。如果你使用以下命令列出话题，你会看到一个名为 `/chatter` 的新话题：

```
$ rostopic list
输出: /chatter
```

现在使用以下命令启动 `listener` 节点：

```
$ rosrun roscpp_tutorials listener
```

两个节点之间的订阅开始（见图 4-19）。

![](img/453257_2_En_4_Fig19_HTML.jpg)

图 4-19

`talker-listener` 示例

如果你想同时运行这两个节点，请使用 `roslaunch` 命令：

```
$ roslaunch roscpp_tutorials talker_listener.launch
```

`roscpp_tutorials` 是 ROS 中已有的包，`talker_listener.launch` 是启动文件。

### ROS 演示：turtlesim

本节演示一个用于学习 ROS 概念的有趣应用程序。该应用程序称为 `turtlesim`，它是一个包含一只海龟的 2D 模拟器。你可以使用 ROS 话题、ROS 服务和参数来移动海龟、读取海龟的当前位置、更改海龟的图案等。在使用 `turtlesim` 时，你会更好地了解如何使用 ROS 控制机器人。

`turtlesim` 应用程序已安装在 ROS 上。你可以使用以下命令启动此应用程序：

```
启动 roscore
$ roscore

启动 Turtlesim 应用程序
$ rosrun turtlesim turtlesim_node
```

出现如图 4-20 所示的屏幕表示一切正常。

![](img/453257_2_En_4_Fig20_HTML.jpg)

图 4-20

Turtlesim

现在你可以打开一个新终端，并通过发布 `turtlesim` 节点来列出话题：

```
$ rostopic list
```

你会看到如图 4-21 所示的话题。

![](img/453257_2_En_4_Fig21_HTML.jpg)

图 4-21

Turtlesim 话题

图 4-22 列出了由 `turtlesim` 节点创建的服务。你可以使用以下命令列出服务：

![](img/453257_2_En_4_Fig22_HTML.jpg)

图 4-22

ROS 服务列表

```
$ rosservice list
```

使用以下命令列出 ROS 参数（见图 4-23）：

![](img/453257_2_En_4_Fig23_HTML.jpg)

图 4-23

ROS 参数列表

```
$ rosparam list
```

### 移动海龟

若想移动海龟，请在另一个终端中通过以下命令启动另一个 ROS 节点。此命令必须在另一个终端中启动。

```
$ rosrun turtlesim turtle_teleop_key
```

你可以使用键盘的方向键控制机器人。按下方向键时，它会向 `/turtle1/cmd_vel` 发布速度信息，从而使海龟移动（见图 4-24）。

![](img/453257_2_En_4_Fig24_HTML.jpg)

图 4-24

海龟移动的路径

若想查看这些节点的后端，请查看图 4-25 中的示意图。它展示了发送到 `turtlesim` 的话题数据。

![](img/453257_2_En_4_Fig25_HTML.jpg)

图 4-25

Turtlesim 与 teleop 节点后端

## 让海龟沿方形移动

本节展示如何让海龟沿方形路径移动。按 `Ctrl+C` 关闭所有正在运行的节点，然后使用以下命令启动一个新的 `turtlesim` 会话（见图 4-26）：

![](img/453257_2_En_4_Fig26_HTML.jpg)

图 4-26

在 turtlesim 中绘制方形

```
启动 roscore
$ roscore

启动 turtlesim 节点
$ rosrun turtlesim turtlesim_node

启动绘制方形的节点
$ rosrun turtlesim draw_square
```

如果我们想清空 `turtlesim`，可以调用一个名为 `/reset` 的服务：

```
$ rosservice call /reset
```

这会重置海龟的位置。

下一节，我们将介绍 ROS 的 GUI 工具。

## ROS GUI 工具：Rviz 和 Rqt

除了命令行工具，ROS 还提供了用于可视化传感器数据的 GUI 工具。一个流行的 GUI 工具是 `Rviz`（见图 4-27）。使用 `Rviz`，我们可以可视化图像数据、3D 点云、机器人模型，以及变换数据等。本节将探索 `Rviz` 工具的基础知识，该工具随 ROS 安装包一同提供。

![](img/453257_2_En_4_Fig27_HTML.jpg)

图 4-27

Rviz

使用以下命令启动 `Rviz`：

```
启动 roscore
$ roscore

启动 rviz
$ rosrun rviz rviz
```

以下是对 `Rviz` 中各部分的描述：

*   `3D 视口`：用于可视化来自传感器的 3D 数据、机器人变换数据、3D 模型数据以及其他类型的 3D 信息的区域。

*   `显示面板`：显示各种传感器数据。

*   `视图面板`：根据应用需求提供查看 3D 视口的选项。

*   `工具栏`：提供与 3D 视口交互、测量机器人位置、设置机器人导航目标以及更改相机视图的选项。

*   `时间面板`：显示 ROS 时间和已用时间的信息。此时间戳可能对处理传感器数据有用。

*   `Rqt`：提供可视化 2D 数据、记录话题、发布话题、调用服务等功能的选项。

启动 `Rqt` GUI 的方法如下：

```
启动 roscore
$ roscore

启动 rqt_gui
$ rosrun rqt_gui rqt_gui
```

你会得到一个带有一些菜单的空白 GUI。你可以从下拉菜单中添加自己的插件。图 4-28 是加载了插件的 `rqt_gui` 截图。

![](img/453257_2_En_4_Fig28_HTML.jpg)

图 4-28

Rqt GUI

## 总结

本章讨论了机器人操作系统的基础知识。我们从机器人编程开始，解释了它为何与其他软件应用不同。接着，我们探讨了可以安装 ROS 的不同操作系统平台，并详细介绍了在 Ubuntu 上的安装说明。我们了解了与 ROS 兼容的不同机器人和传感器，并讨论了 ROS 的架构。我们还学习了重要的 ROS 概念以及一个名为 `turtlesim` 的模拟器。最后，我们熟悉了诸如 `Rqt` 和 `Rviz` 等 ROS GUI 工具。

在下一章中，我们将学习如何使用 ROS 进行编程，以及如何使用 C++ 和 Python 创建 ROS 应用程序。

# 5. 使用 ROS 进行编程

前一章讨论了机器人操作系统的基础知识，在本章中，你将使用 ROS 进行编程。我们将使用的主要编程语言是 C++ 和 Python。我们已经在第 [2](http://dx.doi.org/10.1007/978-1-4842-3405-1_2) 章和第 [3](http://dx.doi.org/10.1007/978-1-4842-3405-1_3) 章中讨论了 C++ 和 Python 的基础知识。这些基本概念可以应用于此处，以开始使用 ROS。你将看到 Python 和 C++ 的示例，从而对这两种语言有一个基本的了解。

本章涵盖创建 ROS 工作空间、ROS 包和 ROS 节点。在创建包和基本的 ROS 节点之后，你将看到如何对前一章中的 `turtlesim` 模拟器进行编程。接下来，你将了解 `Gazebo` 模拟器和 `TurtleBot` 机器人仿真，并创建基本的 ROS 节点来在仿真中移动 `TurtleBot`。之后，你将学习如何使用 ROS 连接并编程 `Arduino` 和 `Tiva-C Launchpad`。这些教程在我们创建自己的机器人时非常有用。在本章末尾，你将看到如何在 `Raspberry Pi 3` 上设置 ROS 并进行编程。

## 使用 ROS 进行编程

我们已经介绍了使用 C++ 和 Python 进行基本编程。那么使用 ROS 进行编程意味着什么？这意味着 ROS 提供了一些内置函数来实现 ROS 功能。例如，如果我们想实现一个新的 ROS 话题、一个新的 ROS 消息或一个 ROS 服务，我们可以直接调用这些 ROS 内置函数来创建它。我们不需要从头开始实现 ROS 特性。使用 ROS 内置函数/API（应用程序编程接口）的程序被称为 *ROS 节点*。

在本章中，我们将为不同的应用创建 ROS 节点。ROS 维基提供了关于创建 ROS 节点的广泛文档。作为初学者，可能很难理解 ROS 维基上提到的大部分主题。本章将简要介绍这些内容，以帮助你入门 ROS 编程。

在进行 ROS 编程之前，我们需要采取一些步骤。第一步是创建一个 ROS 工作空间。下一节将讨论 ROS 工作空间以及如何创建它。

## 创建 ROS 工作空间与功能包

ROS 开发的第一步是创建 ROS 工作空间，这是存放 ROS 功能包的地方。我们可以创建新功能包、安装现有功能包，以及构建并生成新的可执行文件。

你必须首先创建一个 ROS 工作空间文件夹。你可以为其任意命名，也可以将其创建在任何位置。通常，它位于 Ubuntu 的 `home` 文件夹中。

在一个新终端中，输入以下命令。这将创建一个名为 `catkin_ws` 的文件夹，其中包含另一个名为 `src` 的文件夹。ROS 工作空间也被称为 *catkin 工作空间*。你将在下一节中了解更多关于 catkin 的内容。

```
$ mkdir -p ~/catkin_ws/src
```

`src` 文件夹的名称不应更改。不过，你可以更改工作空间文件夹的名称。

输入命令后，使用 `cd` 命令切换到 `src` 文件夹：

```
$ cd catkin_ws/src
```

以下命令用于初始化一个新的 ROS 工作空间。如果不初始化工作空间，你将无法正确创建和构建功能包。

```
$ catkin_init_workspace
```

执行此命令后，你应该会在终端上看到图 5-1 所示的信息。

![](img/453257_2_En_5_Fig1_HTML.jpg)

图 5-1

`catkin_init_workspace` 的输出

`src` 文件夹内有一个 `CMakeLists.txt` 文件。

初始化 catkin 工作空间后，你可以构建该工作空间。即使没有任何功能包，你也可以构建工作空间。要构建工作空间，请从 `catkin_ws/src` 文件夹切换到 `catkin_ws` 文件夹。

```
$ ~/catkin_ws/src$ cd ..
```

构建 catkin 工作空间的命令是 `catkin_make`：

```
$ ~/catkin_ws$ catkin_make
```

输入此命令后，你将得到如图 5-2 所示的输出。

![](img/453257_2_En_5_Fig2_HTML.jpg)

图 5-2

`catkin_make` 的输出

现在，除了 `src` 文件夹之外，你还可以看到几个文件夹（见图 5-3）。

![](img/453257_2_En_5_Fig3_HTML.jpg)

图 5-3

执行 `catkin_make` 命令后的 `catkin_ws` 文件夹

关于构建过程的更多信息将在下一节介绍。

`src` 文件夹是我们存放功能包的地方。如果你想创建或构建一个功能包，必须将这些功能包复制到 `src` 文件夹中。

创建完工作空间后，添加工作空间环境是一件重要的事情。这意味着你必须设置工作空间路径，以便工作空间内的功能包变得可访问和可见。为此，你需要执行以下步骤。

打开 `home` 文件夹中的 `.bashrc` 文件，并在文件末尾添加以下行。

在终端中，切换到 `home` 文件夹并选择 `.bashrc` 文件：

```
$ gedit .bashrc
```

在 `.bashrc` 文件末尾添加以下行（见图 5-4）：

![](img/453257_2_En_5_Fig4_HTML.png)

图 5-4

将 `catkin_ws` 添加到 `.bashrc` 文件

```
source ~/catkin_ws/devel/setup.bash
```

如你所知，当新的终端会话启动时，`home` 文件夹中的 `.bashrc` 脚本会执行。因此，插入到 `.bashrc` 文件中的命令也会执行。

以下命令中的 `setup.bash` 包含要添加到 Linux 环境中的变量：

```
source ~/catkin_ws/devel/setup.bash
```

当我们引用此文件时，工作空间路径会被添加到当前终端会话中。现在，当我们使用任何终端时，都可以访问此工作空间内的功能包。

在讨论创建功能包之前，我们需要讨论 ROS 中的 catkin 构建系统。当你了解 catkin 构建系统后，就能更好地理解构建过程。

## ROS 构建系统

第 [2](http://dx.doi.org/10.1007/978-1-4842-3405-1_2) 章和第 [3](http://dx.doi.org/10.1007/978-1-4842-3405-1_3) 章讨论了构建系统，它本质上是一组用于编译源代码并从中生成目标可执行文件的工具。目标可以是可执行文件或库。在 ROS 中，有一个用于编译 ROS 功能包的构建系统。我们使用的构建系统名为 `catkin` ([`http://wiki.ros.org/catkin`](http://wiki.ros.org/catkin))。`catkin` 是一个基于 CMake 构建系统和 Python 脚本的自定义构建系统。那么为什么不直接使用 CMake 呢？答案很简单：构建一组 ROS 功能包很复杂。这种复杂性会随着功能包数量和功能包依赖关系的增加而增加。`catkin` 构建系统负责处理所有这些事情。

你可以在 [`http://wiki.ros.org/catkin/conceptual_overview`](http://wiki.ros.org/catkin/conceptual_overview) 阅读更多关于 `catkin` 构建系统的信息。

### ROS Catkin 工作空间

我们已经创建了一个 `catkin` 工作空间，但尚未讨论它是如何工作的。该工作空间包含几个文件夹。让我们来看看每个文件夹的功能。

### src 文件夹

`catkin` 工作空间文件夹内的 `src` 文件夹是你可以创建新功能包或从代码仓库克隆功能包的地方。只有当 ROS 功能包位于 `src` 文件夹中时，它们才会被构建并生成可执行文件。当我们从工作空间文件夹执行 `catkin_make` 命令时，它会检查 `src` 文件夹内部并构建每个功能包。

### build 文件夹

当我们从 ROS 工作空间运行 `catkin_make` 命令时，`catkin` 工具会在 `build` 文件夹内创建一些构建文件和中间缓存 CMake 文件。这些缓存文件有助于防止在运行 `catkin_make` 命令时重新构建所有功能包；例如，如果你构建了五个功能包，然后将一个新功能包添加到 `src` 文件夹，那么在下一次执行 `catkin_make` 命令时，只会构建这个新功能包。这是因为 `build` 文件夹中的那些缓存文件。如果你删除 `build` 文件夹，所有功能包将再次被构建。

### devel 文件夹

当我们运行 `catkin_make` 命令时，每个功能包都会被构建，如果构建过程成功，则会生成目标可执行文件。该可执行文件存储在 `devel` 文件夹内，该文件夹包含用于将当前工作空间添加到 ROS 工作空间路径的 shell 脚本文件。只有运行此脚本，我们才能访问当前工作空间的功能包。通常，使用以下命令来完成此操作：

```
source ~//devel/setup.bash
```

我们将此命令添加到 `.bashrc` 文件中，以便我们可以在所有终端会话中访问工作空间的功能包。如果你按照设置 `catkin` 工作空间的步骤操作，就会看到这些步骤。

### install 文件夹

在本地构建目标可执行文件后，运行以下命令来安装该可执行文件：

```
$ catkin_make install
```

该命令必须从 ROS 工作空间文件夹执行。如果这样做，你会在工作空间中看到 `install` 文件夹。此文件夹保存安装目标文件。当我们运行可执行文件时，它会从 `install` 文件夹执行。

关于 `catkin` 工作空间的更多信息，请访问 [`http://wiki.ros.org/catkin/workspaces#Catkin_Workspaces`](http://wiki.ros.org/catkin/workspaces%2523Catkin_Workspaces)。

## 创建 ROS 功能包

我们已经完成了 ROS 工作空间的创建。接下来，让我们看看如何创建一个 ROS 功能包。ROS 功能包是组织 ROS 节点、库等内容的场所。我们可以使用以下命令来创建一个 `catkin` ROS 功能包：

```
语法：
$ catkin_create_pkg ros_package_name package_dependencies
```

我们用来创建功能包的命令是 `catkin_create_pkg`。该命令的第一个参数是功能包名称，其后跟着功能包的依赖项；例如，我们将创建一个名为 `hello_world` 的功能包并包含其依赖项。我们将在下一节中详细讨论依赖项。

你必须在 `catkin` 工作空间的 `src` 文件夹中执行该命令：

```
$ /catkin_ws/src$ catkin_create_pkg hello_world roscpp rospy std_msgs
```

该命令的输出如图 5-5 所示。这就是我们创建 ROS 功能包的方法。

![](img/453257_2_En_5_Fig5_HTML.jpg)

图 5-5 `catkin_create_pkg` 命令的输出

ROS 功能包的结构如图 5-6 所示。

![](img/453257_2_En_5_Fig6_HTML.jpg)

图 5-6 `catkin_create_pkg` 命令的输出

功能包内部包含 `src` 文件夹、`package.xml`、`CMakeLists.txt` 和 `include` 文件夹：

*   `CMakeLists.txt`：该文件包含构建功能包内 ROS 源代码并创建可执行文件的所有命令。
*   `package.xml`：这基本上是一个 XML 文件。它主要包含功能包的依赖项、信息等。
*   `src`：ROS 功能包的源代码存放在此文件夹中。通常，C++ 文件存放在 `src` 文件夹中。如果你想存放 Python 脚本，可以在 `package` 文件夹内创建另一个名为 `scripts` 的文件夹。
*   `include`：此文件夹包含功能包的头文件。它可以自动生成，或者用于存放第三方库文件。

下一节将讨论用于创建 ROS 节点的 ROS 客户端库。

## 使用 ROS 客户端库

我们已经介绍了各种 ROS 概念，如话题、服务、消息等。我们如何实现这些概念呢？答案是使用 ROS 客户端库。ROS 客户端库是一组包含实现 ROS 概念功能的代码集合。我们可以简单地将这些库函数包含到我们的代码中，使其成为一个 ROS 节点。客户端库提供了用于构建 ROS 应用程序的内置函数，从而节省了开发时间。

我们可以用任何编程语言编写 ROS 节点。如果该编程语言有对应的 ROS 客户端，那么创建 ROS 节点会更容易；否则，我们可能需要自行实现 ROS 概念。

以下是主要的 ROS 客户端库：

*   `roscpp`：这是用于 C++ 的 ROS 客户端库。由于其高性能，它被广泛用于开发 ROS 应用程序。
*   `rospy`：这是用于 Python 的 ROS 客户端库（[`http://wiki.ros.org/rospy`](http://wiki.ros.org/rospy)）。它的优势在于节省开发时间。与 `roscpp` 相比，我们可以在更短的时间内创建一个 ROS 节点。它非常适合快速原型开发，但性能不如 `roscpp`。ROS 中的大多数命令行工具（如 `roslaunch`、`roscore` 等）都是使用 `rospy` 编写的。
*   `roslisp`：这是 Lisp 语言的 ROS 客户端库。它主要用于 ROS 上的运动规划库，但不如 `roscpp` 和 `rospy` 流行。

还有一些实验性的客户端库，包括 `rosjava`、`rosnodejs` 和 `roslua`。完整的 ROS 客户端库列表请参见 [`http://wiki.ros.org/Client%20Libraries`](http://wiki.ros.org/Client%2520Libraries)。

我们将主要使用 `roscpp` 和 `rospy`。下一节将展示使用 `roscpp` 和 `rospy` 创建的 ROS 节点的基本示例。

## roscpp 和 rospy

本节讨论使用 `roscpp` 和 `rospy` 等客户端库编写节点的各个方面。这包括 ROS 节点中使用的头文件和模块、初始化 ROS 节点、发布和订阅话题等。

## 头文件和 ROS 模块

当你用 C++ 编写代码时，第一部分包含头文件。类似地，当你编写 Python 代码时，第一部分导入 Python 模块。在本节中，我们将了解需要导入到 ROS 节点中的重要头文件和模块。

要创建一个 ROS C++ 节点，我们必须包含以下头文件：

```
#include "ros/ros.h"
```

`ros.h`包含了实现ROS功能所需的所有头文件。如果不包含这个头文件，我们就无法创建ROS节点。

ROS节点中使用的另一种头文件是ROS消息头文件。如果我们想在节点中使用特定的消息类型，就必须包含该消息的头文件。ROS有一些内置的消息定义，用户也可以创建新的消息定义。ROS中有一个名为`std_msgs`的内置消息包，它包含了标准数据类型（如int、float、string等）的消息定义。例如，如果我们想在代码中包含一个字符串消息，可以使用以下代码行：

```cpp
#include "std_msgs/String.h"
```

这里，第一部分是功能包名称，下一部分是消息类型名称。如果有自定义消息类型，我们可以使用以下语法调用它：