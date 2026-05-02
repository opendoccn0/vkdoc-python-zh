# 2. 机器人编程的 C 语言基础

在上一章中，我们详细介绍了在 VirtualBox 和实体 PC 上安装 Ubuntu 的步骤。我们还练习了在构建机器人时将使用的重要 Shell 命令。操作机器人的下一个重要需求是学习几种编程语言。通过使用这些语言，我们可以为不同的应用场景编写机器人程序。用于创建机器人应用程序的流行编程语言包括 C++ 和 Python。这并不意味着我们不会使用其他语言。像 Java 和 C# 这样的编程语言也用于机器人领域，但最常用的语言是 C++ 和 Python。

本章将讨论 C++ 的一些基本概念及其编译过程。这些概念在你开始使用 ROS 时一定会有所帮助。基础知识主要包括面向对象编程（OOP）概念以及使用 Make 和 CMake 工具编译代码。本章假设你对 C 编程语言有基本的了解。那么，让我们开始学习 C++ 基础吧。

## C++ 入门

我们可以将 C++ 定义为 C 编程语言的超集，或者称之为“带类的 C”。C++ 编程语言项目最初名为“带类的 C”，由计算机程序员比雅尼·斯特劳斯特鲁普于 1979 年启动。他的主要工作是在保持 C 语言可移植性的同时，将面向对象编程引入其中，且不牺牲速度或底层功能。与 C 语言一样，C++ 是一种编译型语言。它需要一个编译器将源代码转换为可执行代码。

## C++ 语言发展时间线

1983 年，“带类的 C”项目更名为 C++。++ 运算符用于递增变量，因此 C++ 意味着它是具有新特性的 C 语言。1990 年，Borland 的 Turbo C++ 编译器作为商业产品发布。1998 年，C++ 标准以 C++ ISO/IEC 14882:1992 或 C++98 的形式发布。2005 年，C++ 标准委员会发布了一份关于最新 C++ 标准新增功能的报告。2011 年，C++11 发布。2017 年，C++17 发布。C++ 的最新版本是 C++20。Boost 库（[`www.boost.org`](http://www.boost.org)）对新标准产生了相当大的影响。Boost C++ 库是一组用于 C++ 编程的库，为线性代数、多线程、图像处理、正则表达式和单元测试等任务和结构提供支持。

## Ubuntu Linux 中的 C/C++

Ubuntu Linux 自带一个名为 GCC/G++ 的内置 C/C++ 编译器。GCC 代表 GNU 编译器套件。它包括用于 C、C++、Objective-C、Fortran、Ada 和 Go 的编译器，以及这些语言的库。GCC 由理查德·斯托曼为 GNU 项目（[`www.gnu.org/gnu/thegnuproject.html`](http://www.gnu.org/gnu/thegnuproject.html)）编写。

## GCC 和 G++ 编译器简介

让我们从 GCC/G++ 编译器开始。最新的 Ubuntu Linux 预装了 C 和 C++ 编译器。Linux 中的 C 编译器是 GCC，C++ 编译器是 G++；`gcc` 和 `g++` 是这些编译器的 Shell 命令。你可以在终端中输入此命令查看效果（见图 2-1）。

![](img/453257_2_En_2_Fig1_HTML.jpg)

图 2-1

在终端中测试 gcc 和 g++ 命令

如果你没有看到图 2-1 中所示的消息，则说明这些编译器未预装在系统中。别担心！你可以使用 `apt-get` 命令安装这些编译器。

### 安装 C/C++ 编译器

首先，你可能需要使用以下命令从软件仓库更新 Ubuntu 软件包列表：

```
$ sudo apt-get update
```

现在安装获取编译器的软件包：

```
$ sudo apt-get install build-essential
```

`build-essential` 软件包与在 Ubuntu Linux 中开发软件的众多软件包相关联。

### 验证安装

安装上述软件包后，你可以使用以下命令验证安装是否正确：

```
$ whereis gcc
$ whereis g++
```

这些命令定位 `gcc`/`g++` 命令及其手册页的路径。

以下命令打印我们将要使用的 GCC 编译器并显示命令的路径：

```
$ which gcc
$ which g++
```

以下命令打印我们将要使用的 GCC 的当前版本：

```
$ gcc --version
$ g++ --version
```

图 2-2 显示了上述命令的输出。

![](img/453257_2_En_2_Fig2_HTML.jpg)

图 2-2

在终端中测试 gcc 和 g++ 命令

## GNU 项目调试器（GDB）简介

让我们来看看 C/C++ 的调试工具。那么，什么是调试器？调试器是一个运行并控制另一个程序的程序，它检查每一行代码以检测问题或错误。

Ubuntu Linux 自带一个名为 GNU 调试器的调试器，也称为 GDB（[`www.gnu.org/software/gdb/`](http://www.gnu.org/software/gdb/)）。它是 Linux 系统上流行的 C 和 C++ 程序调试器之一。

### 在 Ubuntu Linux 中安装 GDB

以下是在 Ubuntu 中安装 GDB 的命令。最新版本的 Ubuntu 已预装该工具。如果你使用的是其他版本，可以使用以下命令进行安装：

```
$ sudo apt-get install -y gdb-source
```



### 验证安装

要检查 GDB 是否已在你的电脑上正确安装，请使用以下命令。当你在终端中输入 **gdb** 后，将显示如图 2-3 所示的信息。

![](img/453257_2_En_2_Fig3_HTML.jpg)

图 2-3

测试 gdb 命令

```
$ gdb
```

你可以使用以下命令来验证 GDB 的版本：

```
$ gdb --version
```

当你输入 `gdb` 命令时，也会显示版本信息。

在下一节中，我们将要在 Ubuntu 中编写第一个 C++ 代码。我们将编译并调试它，以找出代码中的错误。

## 编写你的第一个代码

让我们开始在 Ubuntu Linux 中编写第一个程序。要编写代码，你可以使用 Ubuntu 中的文本编辑器。你可以选择 gedit 或 nano 终端文本编辑器。gedit 是 Ubuntu 中一个流行的 GUI 文本编辑器。我们在第一章中已经使用过 `nano`，现在让我们来看看 gedit。

在 Ubuntu 中，搜索 gedit（见图 2-4），然后从搜索结果中选择。

![](img/453257_2_En_2_Fig4_HTML.jpg)

图 2-4

在 Ubuntu 搜索中搜索 gedit 文本编辑器

点击文本编辑器后，你将看到如图 2-5 所示的窗口。

![](img/453257_2_En_2_Fig5_HTML.jpg)

图 2-5

gedit 文本编辑器

这个编辑器与 Windows 中的记事本或写字板非常相似。你可以在这个文本编辑器中编写你的第一个 C++ 代码。

图 2-6 展示了我们将在 Linux 中编译的第一个 C++ 代码。

![](img/453257_2_En_2_Fig6_HTML.jpg)

图 2-6

gedit 文本编辑器

在文本编辑器中编写代码，并将其保存为 `hello_world.cpp`。

### 代码解释

`hello_world.cpp` 代码将打印消息 “Hello Ubuntu Linux”。`#include <iostream>` 是一个 C++ 头文件，用于输入/输出函数，例如从键盘获取输入或打印消息。在这个程序中，我们只使用打印函数来打印消息，因此 `iostream` 就足够了。下一行是 `using namespace std`。

命名空间（[`www.geeksforgeeks.org/namespace-in-c/`](http://www.geeksforgeeks.org/namespace-in-c/)）是 C++ 中用于将一组实体分组的一个特殊特性。`std` 命名空间用于 `iostream` 库。当我们使用 `using namespace std` 时，我们可以访问 `std` 命名空间中包含的函数或其他实体，例如 `cout` 和 `cin` 这样的函数。如果我们不使用这行代码，则必须使用 `std::` 来访问该命名空间内的函数，例如，`std::cout` 是一个用于打印消息的函数。

在讨论了头文件和其他代码行之后，我们可以讨论 main 函数中包含的内容。我们使用 `cout<<"Hello Ubuntu Linux"<<endl` 来打印该消息。`endl` 在打印消息后添加一个新行。打印消息后，函数返回 0 并退出程序。

### 编译你的代码

保存代码后，下一步是编译代码。以下步骤将帮助你编译代码。

你可以打开一个新终端，并将终端路径切换到代码保存的文件夹。在本例中，我们将代码保存到了 `/home/<user>/Desktop` 文件夹。要将终端路径切换到 `Desktop` 文件夹，你必须使用 “`cd`” 命令，如下所示：

```
$ cd Desktop
```

如果你将代码保存在 `home` 目录中，则无需运行此命令。

切换到 `Desktop` 文件夹后，输入 **ls** 列出其中的文件（见图 2-7）：

![](img/453257_2_En_2_Fig7_HTML.jpg)

图 2-7

列出 Desktop 文件夹中的文件

```
$ ls
```

如果你的代码在该文件夹中，你可以使用以下命令进行编译：

```
$ g++ hello_world.cpp
```

G++ 编译器会检查代码，如果没有错误，它会创建一个名为 `a.out` 的可执行文件。你可以使用以下命令运行此文件（见图 2-8）：

![](img/453257_2_En_2_Fig8_HTML.jpg)

图 2-8

运行输出的可执行文件

```
$ ./a.out
```

它将显示输出为

```
Hello Ubuntu Linux
```

恭喜！你已经成功编译并执行了你的第一个 C++ 代码。现在让我们检查一些 g++ 选项。这在接下来的章节中会很有用。

如果你想创建一个具有特定名称的可执行文件，可以使用以下命令：

```
$ g++ hello_world.cpp -o hello_world
```

`-o` 参数指定了输出的可执行文件名。因此，上述命令创建了一个名为 `hello_world` 的可执行文件。你可以使用以下命令运行它：

```
$./hello_world
```

上述命令的输出如图 2-9 所示。

![](img/453257_2_En_2_Fig9_HTML.jpg)

图 2-9

运行 hello_world 输出可执行文件

### 调试你的代码

使用调试器工具，我们可以逐行检查代码并检查每个变量的值。图 2-10 展示了计算两个变量之和的 C++ 代码。让我们将此代码保存为 `sum.cpp`。

![](img/453257_2_En_2_Fig10_HTML.jpg)

图 2-10

用于求两个数之和的 C++ 代码

要调试/检查每一行代码，你必须使用带有 `-g` 选项的 `g++` 来编译 `sum.cpp`。这会使用调试符号构建代码，并使其能够与 GDB 一起工作。

以下命令有助于使用调试符号编译代码：

```
$ g++ -g sum.cpp -o sum
```

编译后，你可以通过运行以下命令来执行它：

```
$. /sum
```

对于调试，请使用 GDB。上述命令集的输出如图 2-11 所示。

![](img/453257_2_En_2_Fig11_HTML.jpg)

图 2-11

编译 sum.cpp

创建可执行文件后，你可以使用以下命令调试该可执行文件：

```
$ gdb sum
```

`sum` 是可执行文件的名称。输入命令后，你必须使用 GDB 命令来继续调试。以下是需要记住的重要 GDB 命令：

*   `b 行号`：在给定的行号处创建一个断点。调试时，调试器会停在这个断点处。

*   `n`：执行下一行代码。

*   `r`：运行程序直到断点处。

*   `p 变量名`：打印变量的值。

*   `q`：退出调试器。

让我们尝试这些命令。每个命令的输出如图 2-12 所示。

![](img/453257_2_En_2_Fig12_HTML.jpg)

图 2-12

调试 sum 应用程序

现在你已经学习了编译和调试的基础知识，让我们开始学习 C++ 中 OOP 概念的基础知识。下一节将讨论一些在后续章节中需要了解的重要概念。

## 通过示例学习 OOP 概念

如果你已经了解 C 语言的结构体，那么学习 OOP 概念将不会花费太多时间。在 C 语言的结构体中，我们可以将不同的数据类型（例如整数、浮点数和字符串）组合成一个单一的用户自定义数据类型。与结构体类似，C++ 有一个增强版的结构体，它提供了定义函数的功能。这个增强版的结构体被称为 C++ 类。C++ 类的每个实例被称为一个*对象*。对象就是实际类的一个副本。与对象相关的有几个属性，这些属性被称为*面向对象编程概念*。接下来将用 C++ 代码解释主要的 OOP 概念。



### 类与结构体的区别

在深入探讨面向对象编程概念之前，我们先来看看结构体与类的基本区别。清单 2-1 有助于区分它们。

```
#include 
#include 
using namespace std;
struct Robot_Struct
{
int id;
int no_wheels;
string robot_name;
};
class Robot_Class
{
public:
int id;
int no_wheels;
string robot_name;
void move_robot();
void stop_robot();
};
void Robot_Class::move_robot()
{
cout<<"Moving Robot"<<endl;
}
void Robot_Class::stop_robot()
{
cout<<"Stopping Robot"<<endl;
}
int main()
{
Robot_Struct robot_1;
Robot_Class robot_2;
robot_1.id = 2;
robot_1.robot_name = "Mobile robot";
robot_2.id = 3;
robot_2.robot_name = "Humanoid robot";
cout<<"ID="<<robot_1.id<<"\t"<<"Robot       Name"<<robot_1.robot_name<<endl;
cout<<"ID="<<robot_2.id<<"\t"<<"Robot Name"<<robot_2.robot_name<<endl;
robot_2.move_robot();
robot_2.stop_robot();
return 0;
}
清单 2-1
演示 C++ 类与结构体的示例代码
```

这段代码定义了一个结构体和一个类。结构体名为 `Robot_Struct`，类名为 `Robot_Class`。

图 2-13 展示了如何定义一个结构体。它定义了一个包含 id、名称和轮子数量等变量的结构体。

![](img/453257_2_En_2_Fig13_HTML.jpg)

图 2-13

在 C++ 中定义结构体

如你所知，结构体有一个名称，所有变量的声明都在其内部。接下来，我们检查一下类的定义（见图 2-14）。

![](img/453257_2_En_2_Fig14_HTML.jpg)

图 2-14

在 C++ 中定义类

那么，两者之间的区别是什么？结构体只能定义不同的变量，而类既能定义不同的变量，也能声明函数。图 2-14 中所示的类除了变量之外，还声明了两个函数。那么每个函数的定义在哪里？我们既可以在类内部定义函数，也可以在类外部定义函数。标准做法是将定义放在类定义的外部，以保持类定义的简洁。

图 2-15 展示了类内部所提及函数的定义。

![](img/453257_2_En_2_Fig15_HTML.jpg)

图 2-15

类内部函数的外部定义

在函数定义中，第一项是返回数据类型，接着是类名，然后是函数名，后面跟着 `::`，这表示该函数位于类内部。在函数定义内部，我们可以添加自己的代码。这段特定的代码用于打印一条消息。

你已经了解了类内部的函数定义。下一步是学习如何对变量和函数进行读写操作。

### C++ 类与对象

本节解释如何对结构体和类进行读写操作。图 2-16 展示了完成此任务的代码行。

![](img/453257_2_En_2_Fig16_HTML.jpg)

图 2-16

创建结构体和类实例

与结构体实例类似，我们可以创建一个类的实例，这被称为对象。

让我们看看 `Robot_Class robot_2`；这里，`robot_2` 是一个对象，而 `robot_1` 是结构体的一个实例。通过这个实例或对象，我们可以访问每个变量和函数。我们可以使用 `.` 运算符来访问每个变量。结构体和类的变量都是通过 `.` 运算符来访问的。如果你使用结构体或类指针，则必须使用 `->` 运算符来访问每个变量。清单 2-2 是一个示例。

```
Robot_Class *robot_2;
robot_2 = new Robot_Class;
robot_2->id - 2;
robot_2->name = "Humanoid Robot";
清单 2-2
创建 C++ 对象并通过引用访问对象
```

`new` 运算符为 C++ 对象分配内存。我们可以访问类内部的函数，并通过使用 `.` 运算符打印所有值。图 2-17 展示了如何操作。

![](img/453257_2_En_2_Fig17_HTML.jpg)

图 2-17

打印值并调用函数

我们可以将代码保存为 `class_struct.cpp`，并使用以下命令进行编译：

```
$ g++ class_struct.cpp -o class_struct
$. /class_struct
```

图 2-18 展示了代码的输出结果。

![](img/453257_2_En_2_Fig18_HTML.jpg)

图 2-18

程序的输出

如需进一步参考，请访问 [`www.tutorialspoint.com/cplusplus/cpp_classes_objects.htm`](http://www.tutorialspoint.com/cplusplus/cpp_classes_objects.htm)。

### 类访问修饰符

在类内部，你可能已经看到了一个名为 `public:` 的关键字。它被称为*访问修饰符*。图 2-19 是清单 2-1 中使用的访问修饰符的代码片段。

![](img/453257_2_En_2_Fig19_HTML.jpg)

图 2-19

公有访问关键字的使用

这个特性也被称为*数据隐藏*。通过设置访问修饰符，我们可以限制对其内部定义的函数的使用。类中有三种类型的访问修饰符：

*   `public`：公有成员可以在程序内从类外部的任何地方访问。我们甚至无需编写函数就可以直接访问公有变量。

*   `private`：私有变量或函数无法从类外部访问，甚至无法查看。只有类和友元函数可以访问私有成员。

*   `protected`：受保护成员的访问与私有成员非常相似，但区别在于子类可以访问这些成员。子类/派生类的概念将在下一节讨论。

访问修饰符帮助你分组变量，你可以选择在类中将这些变量保持可见或隐藏。



### C++ 继承

继承是面向对象编程中的另一个重要概念。如果你有两个或更多类，并且希望在一个新类中拥有这些类的函数，就可以使用继承特性。通过使用继承，你可以在新类中复用现有类中的函数。将要继承现有类的新类称为*派生类*。现有的类称为*基类*。

一个类可以通过公有、保护或私有继承来继承。以下解释每种继承类型：

*   *公有继承*：当我们从一个公有基类派生一个类时，基类的公有成员成为派生类的公有成员，基类的保护成员成为派生类的保护成员。基类的私有成员永远不能在派生类中访问。但可以通过调用基类的公有和保护成员来间接访问。

*   *保护继承*：当我们使用保护基类进行继承时，基类的公有和保护成员都成为派生类的保护成员。

*   *私有继承*：当从一个私有基类派生时，基类的公有和保护成员都成为派生类的私有成员。

清单 2-3 给出了一个公有继承的简单示例。

```
#include 
#include 
using namespace std;
class Robot_Class
{
public:
int id;
int no_wheels;
string robot_name;
void move_robot();
void stop_robot();
};
class Robot_Class_Derived: public Robot_Class
{
public:
void turn_left();
void turn_right();
};
void Robot_Class::move_robot()
{
cout<<"Moving Robot"<<endl;
}
void Robot_Class::stop_robot()
{
cout<<"Stopping Robot"<<endl;
}
void Robot_Class_Derived::turn_left()
{
cout<<"Robot Turn left"<<endl;
}
void Robot_Class_Derived::turn_right()
{
cout<<"Robot Turn Right"<<endl;
}
int main()
{
Robot_Class_Derived robot;
robot.id = 2;
robot.robot_name = "Mobile robot";
cout<<"Robot ID="<<robot.id<<endl;
cout<<"Robot Name="<<robot.robot_name<<endl;
robot.move_robot();
robot.stop_robot();
robot.turn_left();
robot.turn_right();
return 0;
}
清单 2-3
C++ 公有继承示例
```

因此，在这个例子中，我们创建了一个名为 `Robot_Class_Derived` 的新类，它派生自一个名为 `Robot_Class` 的基类。公有继承是通过使用 `public` 关键字后跟基类名来完成的（见图 2-20）。派生类名后面应该有一个 `:`，然后是 `public` 关键字和基类名。

![](img/453257_2_En_2_Fig20_HTML.jpg)

图 2-20

公有继承的代码片段

如果你选择了公有继承，就可以访问基类（此处为 `Robot_Class`）的公有和保护变量及函数。

我们使用的是第一个例子中使用的同一个类。派生类中每个函数的定义如图 2-21 所示。

![](img/453257_2_En_2_Fig21_HTML.jpg)

图 2-21

派生类内部的函数定义

现在让我们看看如何访问派生类内部的函数（见图 2-22）。

![](img/453257_2_En_2_Fig22_HTML.jpg)

图 2-22

访问派生类对象

这里，我们创建了一个名为 `robot` 的 `Robot_Class_Derived` 对象。如果你通读代码，就会明白我们没有在 `Robot_Class_Derived` 中声明 `id` 和 `robot_name` 变量，但它们是在 `Robot_Class` 中定义的。利用继承特性，我们可以在其派生类中访问 `Robot_Class` 的变量。

让我们看看代码的输出。我们可以将此代码保存为 `class_inherit.cpp`，并使用以下命令进行编译：

```
$ g++ class_inherit.cpp -o class_inherit
./class_inherit
```

这将给出如图 2-23 所示的输出，且不会显示任何错误。这意味着公有继承工作正常。

![](img/453257_2_En_2_Fig23_HTML.jpg)

图 2-23

派生类程序的输出

如果你查看输出，我们会得到来自基类和派生类中定义的所有函数消息。我们还可以访问基类变量并设置其值。

我们已经介绍了一些重要的面向对象编程概念。要探索更多概念，请参考 [`www.tutorialspoint.com/cplusplus`](http://www.tutorialspoint.com/cplusplus)。

### C++ 文件与流

让我们讨论一下 C++ 中的文件操作以及如何向文件读写数据。我们已经讨论过用于文件操作的 `iostream` 头文件。我们还需要另一个名为 `fstream` 的标准 C++ 库。`fstream` 中包含以下三种数据类型：

*   `ofstream`：代表*输出文件流*。用于创建文件并向其中写入数据。
*   `ifstream`：代表输入文件流。用于从文件中读取数据。
*   `fstream`：同时具有读写能力。

清单 2-4 演示了使用 C++ 函数写入和读取文件。

```
#include 
#include 
#include 
using namespace std;
int main()
{
ofstream out_file;
string data = "Robot_ID=0";
cout> data;
cout<<"Read data:"<<data<<endl;
in_file.close();
return 0;
}
清单 2-4
用于从文件读/写的 C++ 代码示例

我们需要包含 `fstream` 头文件才能获得 C++ 中的读写数据类型。我们创建了一个 `ofstream` 类对象，该对象中有一个名为 `open()` 的函数用于打开文件。打开文件后，我们可以使用 `<<` 运算符向其中写入数据。写入数据后，我们关闭文件以进行读取操作。对于读取，我们使用 C++ 中的 `ifstream` 类对象，并通过 `ifstream` 类中的 `open("file_name")` 函数打开文件。打开文件后，我们可以使用 `>>` 运算符从文件中读取数据。读取后，数据会被打印到终端上。我们要写入的文件名是 `Config.txt`，数据是一个机器人参数。图 2-24 显示了编译并运行代码后的输出。

![](img/453257_2_En_2_Fig24_HTML.jpg)

图 2-24

文件读/写程序

你可以看到 `Config.txt` 已在 `Desktop` 文件夹中创建。

更多信息，请访问 [`www.tutorialspoint.com/cplusplus/cpp_files_streams.htm`](http://www.tutorialspoint.com/cplusplus/cpp_files_streams.htm)。



### C++ 中的命名空间

命名空间的概念在之前的 `Hello World` 代码中已经提及。在本节中，你将学习如何创建、在何处使用以及如何访问命名空间。清单 2-5 提供了一个创建和使用两个命名空间的示例。

```
#include 
using namespace std;
namespace robot {
void process(void)
{
cout<<"Processing by Robot"<<endl;
}
}
namespace machine {
void process(void)
{
cout<<"Processing by Machine"<<endl;
}
}
int main()
{
robot::process();
machine::process();
}
清单 2-5
C++ 命名空间示例代码
```

要创建命名空间，请使用 `namespace` 关键字，后跟命名空间的名称。在清单 2-5 中，我们定义了两个命名空间。如果你仔细阅读代码，会发现每个命名空间内部都定义了相同的函数。命名空间用于将执行特定操作的一组函数或类组织在一起。我们可以通过命名空间名称后跟 `::` 和函数名来访问命名空间内的成员。在这段代码中，我们调用了名为 `robot` 和 `machine` 的两个命名空间内的函数。

图 2-25 展示了清单 2-5 中代码的输出结果。该代码保存为 `namespace.cpp`。

![](img/453257_2_En_2_Fig25_HTML.jpg)

图 2-25
命名空间代码的输出结果

如需更多参考，请访问 [`www.tutorialspoint.com/cplusplus/cpp_exceptions_handling.htm`](http://www.tutorialspoint.com/cplusplus/cpp_exceptions_handling.htm)。

### C++ 异常处理

C++ 中的异常处理是一种处理用户输入导致意外输出情况的新方法。异常可能在运行时发生。清单 2-6 是 C++ 异常处理特性的一个示例。

```
#include 
using namespace std;
int main()
{
try
{
int no_1 = 1;
int no_2 = 0;
if(no_2 == 0)
{
throw no_1;
}
}
catch(int e)
{
cout<<"Exception found:"<<e<<endl;
}
}
清单 2-6
C++ 异常处理示例
```

为了处理异常，我们主要使用三个关键字：

*   `try`：在 `try` 块内部，我们可以编写可能引发异常的代码。

*   `catch`：如果 `try` 块引发了异常，`catch` 块会捕获该异常。我们可以决定如何处理该异常。

*   `throw`：当问题开始显现时，我们可以从 `try` 块中抛出异常。如果执行了 `throw` 语句，它会引发一个异常，并被 `catch` 块捕获。

清单 2-7 展示了通用结构。

```
try
{
//我们的代码片段
}
catch (Exception name)
{
//异常处理块
}
清单 2-7
异常处理的通用结构
```

清单 2-6 中的代码正在检查 `num_2` 是否为 0。如果 `num_2` 为 0，则通过使用 `throw` 关键字抛出 `num_1` 来引发异常，这样 `catch` 块就可以接收 `num_1` 的值进行检查。

图 2-26 展示了清单 2-6 的输出结果。

![](img/453257_2_En_2_Fig26_HTML.jpg)

图 2-26
异常代码的输出结果

在 catch 块内部，我们打印异常值（即 `num_1` 的值，为 1）。

异常处理被广泛用于方便地调试程序。

如需进一步参考，请访问 [`www.geeksforgeeks.org/exception-handling-c/`](http://www.geeksforgeeks.org/exception-handling-c/)。

### C++ 标准模板库

如果你想使用诸如列表、栈、数组等数据结构，最好了解一下标准模板库（STL）。STL 提供了计算机科学中各种标准算法的实现，例如排序和搜索，以及向量、列表和队列等数据结构。这是一个高级的 C++ 概念。建议查阅 [`www.geeksforgeeks.org/the-c-standard-template-library-stl/`](http://www.geeksforgeeks.org/the-c-standard-template-library-stl/) 上的信息。

## 构建一个 C++ 项目

现在你已经学习了一些重要的面向对象编程（OOP）概念，让我们来看看如何构建一个 C++ 项目。想象一下，你有成百上千行源代码，需要编译和链接它们。你该怎么做？本节将讨论这个问题。

如果你正在处理多个源代码，建议查阅并使用以下工具来编译和构建你的项目。



## 创建 Linux Makefile

Linux makefile 是一种工具，可以通过单个命令编译一个或多个源文件并构建可执行文件。下面我们通过一个简单的项目来演示 makefile 的功能。

我们将编写一个用于两数相加的代码。对于加法运算，我们首先创建一个类。在使用 C++ 类时，我们在主源代码中编写类的声明和定义。另一种方法是在头文件和 `.cpp` 文件中声明和定义类，然后在主代码中包含该头文件以使用该类。这种方法有助于实现整个项目的模块化。因此，我们的项目包含三个文件：

*   `main.cpp`：我们将要构建的主代码。
*   `add.h`：`add` 类的头文件。它包含了类的声明。
*   `add.cpp`：该文件包含了 `add` 类的完整定义。

使用类名作为头文件和 `.cpp` 文件的名称是一个好习惯。这里，我们创建了 `add` 类，因此头文件名为 `add.h`，源文件名为 `add.cpp`。

清单 2-8 到 2-10 提供了每个文件的代码。

```
#include "add.h"
using namespace std;
int main()
{
add obj;
int result = obj.compute(43,34);
cout<<"The Result:="<<result<<endl;
return 0;
}
清单 2-10
main.cpp
```

```
#include "add.h"
int add::compute(int a, int b)
{
return(a+b);
}
清单 2-9
add.cpp
```

```
#include 
class add
{
public:
int compute(int no_1,int no_2);
};
清单 2-8
add.h
```

在 `main.cpp`（参见清单 2-10）中，我们包含了 `add.h` 头文件以访问 `add` 类。我们创建了一个 `add` 类的对象，向 `compute` 函数传递两个数字，并打印结果。

我们可以使用以下命令编译并执行清单 2-10 中的代码：

```
$ g++ add.cpp main.cpp -o main
$ ./main
```

`g++` 命令对于编译单个源代码来说很容易使用，但如果要编译多个源代码，`g++` 命令就不太方便了。Linux makefile 是一种通过单个命令编译多个源代码的方法。清单 2-10 展示了如何编写一个 makefile 来编译代码。

清单 2-11 中的代码需要保存为 makefile。

```
CC = g++
CFLAGS = -c
SOURCES =  main.cpp add.cpp
OBJECTS = $(SOURCES:.cpp=.o)
EXECUTABLE = main
all: $(OBJECTS) $(EXECUTABLE)
$(EXECUTABLE) : $(OBJECTS)
$(CC) $(OBJECTS) -o $@
.cpp.o: *.h
$(CC) $(CFLAGS) $< -o $@
clean :
-rm -f $(OBJECTS) $(EXECUTABLE)
.PHONY: all clean
清单 2-11
一个 Linux Makefile
```

将清单 2-11 中的代码保存为 makefile 后，您需要执行以下命令来构建它：

```
$ make
```

这将构建源代码，如图 2-27 所示。

![](img/453257_2_En_2_Fig27_HTML.jpg)

图 2-27

make 命令的输出

使用 `make` 命令构建后，您可以使用以下命令执行程序。结果如图 2-28 所示。

![](img/453257_2_En_2_Fig28_HTML.jpg)

图 2-28

主代码的输出

```
$. /main
```

您可以在 [`www.bogotobogo.com/cplusplus/gnumake.php`](http://www.bogotobogo.com/cplusplus/gnumake.php) 了解更多关于 makefile 的信息。

### 创建 CMake 文件

CMake ([`cmake.org`](https://cmake.org/)) 是构建 C++ 项目的另一种方法。CMake 代表*跨平台 makefile*。它是一个用于在多个操作系统平台上构建、测试和打包软件的开源工具。

使用以下命令安装 CMake：

```
$ sudo apt-get install cmake
```

安装后，您可以将清单 2-12 保存为 `CMakeLists.txt`。

```
cmake_minimum_required(VERSION 3.0)
set(CMAKE_BUILD_TYPE Release)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++14")
project(main)
add_executable(
main
add.cpp
main.cpp
)
清单 2-12
CMakeLists.txt 文件
```

这段代码不言自明。它基本上设置了 C++ 标志，并从源代码 `add.cpp` 和 `main.cpp` 创建了一个名为 `main` 的可执行文件。CMake 命令列表可在 [`cmake.org/documentation/`](https://cmake.org/documentation/) 找到。

将上述命令保存为 `CMakeLists.txt` 后，我们必须创建一个用于构建项目的文件夹。您可以为该文件夹选择任意名称。这里，我们使用 `build` 作为该文件夹的名称：

```
$ mkdir build
```

创建文件夹后，切换到 `build` 文件夹，并从 `build` 文件夹打开终端。

从 `build` 文件夹路径执行以下命令：

```
$ cmake ..
```

此命令会解析项目路径中的 `CMakeLists.txt`。`cmake` 命令可以将 `CMakeLists.txt` 转换为 makefile，之后我们就可以构建该 makefile。基本上，它自动化了创建 Linux makefile 的过程。

如果在执行 `cmake ..` 命令后一切顺利，您应该会看到如图 2-29 所示的消息。

![](img/453257_2_En_2_Fig29_HTML.jpg)

图 2-29

cmake 命令的输出

之后，您可以通过输入 make 命令（`$ make`）来构建项目。

如果成功，您可以执行项目可执行文件（`$. /main`）。图 2-30 显示了 `make` 命令和可执行文件的输出。

![](img/453257_2_En_2_Fig30_HTML.jpg)

图 2-30

make 命令和可执行文件的输出

## 总结

本章讨论了 C++ 编程语言的基础知识以及如何在 Ubuntu Linux 中使用 C++ 语言进行编程。掌握 C++ 知识是使用 ROS 的先决条件。本章首先讨论了 Ubuntu 中的 C++ 编译器以及如何使用编译器编译 C++ 文件。在了解编译过程之后，我们介绍了 C++ 中的面向对象概念。我们讨论了 C++ 类与 C 语言中结构体的基本区别，以及重要的面向对象编程概念，例如访问修饰符和继承。我们还展示了这些概念的示例。然后，我们介绍了 C++ 中的文件操作、命名空间、异常处理和标准模板库。本章末尾介绍了如何使用 Linux makefile 和 `CMakeLists.txt` 文件编译 C++ 源代码。

在下一章中，我们将了解如何在 Ubuntu Linux 中使用 Python。

# 3. 机器人编程的 Python 基础

上一章讨论了 C++ 的基本概念以及用于编程机器人的面向对象编程概念。在本章中，我们将介绍 Python 编程语言的基础知识，该语言可用于编程机器人。

C++ 和 Python 是机器人编程中常用的语言。如果您偏好性能，那么应该使用 C++；但如果优先考虑编程的简易性，则应选择 Python。例如，如果您计划开发机器人视觉应用，C++ 是一个不错的选择，因为它可以使用更少的计算资源更快地执行应用程序。同时，该应用程序可以使用 Python 快速进行原型设计，但可能会消耗更多的计算资源。基本上，为机器人应用选择编程语言是在性能和开发时间之间进行权衡。



## Python 入门指南

Python 编程语言是一种通用、高级、面向对象的常用编程语言，在编写脚本方面广受欢迎。与 C++ 相比，Python 是一种解释型语言，它逐行执行代码。Python 由 Guido van Rossum 创建，他于 1989 年开始开发，并于 1990 年发布了第一个内部版本。它是一个开源软件，由非营利组织 Python 软件基金会（[`www.python.org/psf/`](http://www.python.org/psf/)）管理。

Python 的主要设计理念是代码和语法的可读性，这使得程序员能够用更少的代码行来表达他们的概念。

在机器人应用中，Python 通常用于计算量较小的场景，例如使用串行通信协议向设备写入数据、记录传感器数据、创建用户界面等。

## 时间线：Python 语言

以下是 Python 编程语言的主要里程碑：

*   项目始于 1989 年。
*   第一个版本于 1994 年发布。
*   第二个版本于 2000 年发布。
*   Python 的一个流行版本 2.7 于 2010 年发布。
*   第三个版本于 2008 年发布。
*   Python 的最新版本 3.9 于 2020 年发布。

## Ubuntu Linux 中的 Python

### Python 解释器简介

让我们开始在 Ubuntu Linux 中进行 Python 编程。与 GNU C/C++ 编译器类似，Python 解释器已预装在 Ubuntu 中。图 3-1 所示的命令将打开默认的 Python 版本解释器。

![](img/453257_2_En_3_Fig1_HTML.jpg)

图 3-1

终端中的 Python 解释器

```
$ python
```

默认的 Python 版本是 3.8.5。如果上述命令出错，请查看下一节，将 Python 3 设置为默认版本。在输入 Python 命令后，按两次 Tab 键，您还可以看到已安装的 Python 版本列表。Ubuntu 中可用的 Python 版本列表如图 3-2 所示。

![](img/453257_2_En_3_Fig2_HTML.jpg)

图 3-2

Ubuntu 上安装的 Python 版本列表

### 在 Ubuntu 20.04 LTS 上设置 Python 3

如前所述，Python 已预装在 Ubuntu 上，但以下命令会将 python 3 设置为默认的 Python 解释器。

```
$ sudo apt install python-is-python3
```

### 验证 Python 安装

本节介绍如何检查 Python 可执行文件的路径和版本。

以下命令检查 `python` 和 `python3` 命令的当前路径（另请参见图 3-3）：

![](img/453257_2_En_3_Fig3_HTML.jpg)

图 3-3

Python 解释器的位置

```
$ which python
$ which python3.8
```

如果您想查看 Python 二进制文件、源代码和文档的位置，请使用以下命令（另请参见图 3-4）：

![](img/453257_2_En_3_Fig4_HTML.jpg)

图 3-4

Python 解释器、源代码和文档的位置

```
$ whereis python
$ whereis python3.8
```

## 编写你的第一段代码

我们的第一个程序将是打印一条 Hello World 消息。让我们看看如何使用 Python 实现它。在进入编程之前，让我们看看可以用 Python 编程的两种方式：

*   直接在 Python 解释器内部编程
*   编写 Python 脚本并使用解释器运行

这两种方法的工作方式相同。第一种方法在解释器内部逐行执行。脚本方法将所有代码写入一个文件，并使用同一个解释器执行。

标准做法是使用 Python 脚本。我们可能会使用 Python 解释器 shell 来测试一些命令。

让我们在 Python 解释器 shell 中打印 'hello world' 消息（参见图 3-5）。

![](img/453257_2_En_3_Fig5_HTML.jpg)

图 3-5

在 Python 3.8 中运行 Hello World

图 3-5 显示在 Python3.8 中打印一条消息非常简单。只需使用 `print` 语句，将消息放在圆括号和单引号内，然后按 Enter 键即可。

```
>>> print ('hello world')
```

让我们开始使用 Python 编写脚本。通过脚本，我们将代码写入一个扩展名为 `.py` 的文件中。

编写 Python 代码的标准方式在 [`www.python.org/dev/peps/pep-0008/`](http://www.python.org/dev/peps/pep-0008/) 中有说明。

我们将创建一个名为 `hello_world.py` 的文件，并将代码写入该文件（参见图 3-6）。您可以使用 gedit 编辑器或任何文本编辑器来完成此操作。

![](img/453257_2_En_3_Fig6_HTML.jpg)

图 3-6

hello_world.py 脚本

您可能想知道与 `print` 语句相比，脚本中额外行的用途。为了使 Python 脚本更具可读性、可维护性，并包含我们创建的软件的所有信息，需要遵循某些标准。

Python 中的第一行（`#!/usr/bin/env`）称为 Shebang。如果我们执行 Python 代码，程序加载器会解析这一行，并使用该环境执行其余代码。在这里，我们将 Python 设置为环境，因此其余代码将在 Python 解释器中执行。

Google 在 [`https://google.github.io/styleguide/pyguide.html`](https://google.github.io/styleguide/pyguide.html) 上推荐了一些编码风格。

让我们看看如何执行上述代码。

## 运行 Python 代码

您可以将 `hello_world.py` 保存在您的主文件夹或 `Desktop` 文件夹中。如果您在 Desktop 中，则必须将路径切换到 Desktop。

图 3-7 显示了 `hello_world.py` 代码的执行过程。

![](img/453257_2_En_3_Fig7_HTML.jpg)

图 3-7

执行 hello_world.py 脚本

目前，代码位于 `home` 文件夹中，您可以使用以下命令执行代码：

```
$ python hello_world.py
```

如果您的代码没有任何错误，它将显示如图 3-8 所示的输出。

还有另一种执行 Python 文件的方法。使用以下命令：

```
$ chmod a+x hello_world.py
```

通过使用 `chmod` 命令，您正在为给定的 Python 代码赋予可执行权限。

您可以在 [`www.tutorialspoint.com/unix_commands/chmod.htm`](http://www.tutorialspoint.com/unix_commands/chmod.htm) 进一步了解 `chmod` 命令。

授予权限后，您可以使用以下命令简单地执行 Python 代码：

```
$ ./hello_world.py
```

图 3-8 也展示了如何执行 C++ 可执行文件。

![](img/453257_2_En_3_Fig8_HTML.jpg)

图 3-8

执行 hello_world.py 脚本

至此，您已经了解了如何编写并执行 Python 脚本。接下来，我们将讨论 Python 的基础知识。这实际上是一个很大的话题，但我们可以通过示例来讨论 Python 的各个方面，以加速学习。



## 理解 Python 基础

Python 语言的流行主要归功于其易于上手的特点。代码简短，我们能用 Python 比其他语言更快地构建算法原型。由于其流行性，网上有大量的 Python 教程。有活跃的社区为你提供支持。还有丰富的库来实现你的应用。Python 库的可用性是选择该语言而非其他语言的原因之一。使用库，你可以通过利用现有函数来减少开发时间。

Python 是一种跨平台语言，广泛应用于研究、网络、图形、游戏、机器学习、数据科学和机器人技术等领域。许多公司使用这种语言来自动化任务，因此用 Python 找工作相对容易。

那么学习这门语言有多难呢？如果你能为一个任务编写伪代码，那么你就能用 Python 编码，因为它与伪代码非常相似。

## Python 的新特性是什么？

如果你了解 C++，学习 Python 会很容易，但在编写 Python 代码时，你需要注意一些事项。

### 静态类型与动态类型

Python 是一种动态类型语言，这意味着我们在编程时无需提供变量的数据类型；它将每个变量视为一个对象。我们可以将任何类型的数据赋值给一个名称。在 C++ 中，我们必须先为变量指定一个数据类型，然后才能将那种类型的数据赋值给该变量。

C++ 是一种静态类型语言；例如，在 C++ 中，我们可以这样赋值：

```
int number;
number = 10;   // 这可以工作
number = "10"  // 这无法工作
```

但在 Python 中，我们可以这样赋值：

```
