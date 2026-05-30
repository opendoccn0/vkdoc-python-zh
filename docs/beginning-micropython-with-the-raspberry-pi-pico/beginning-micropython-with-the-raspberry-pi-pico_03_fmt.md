# 4. 低级硬件支持

前几章为我们提供了在 MicroPython 中编程 Pico 时可能实现的基础。然而，关于 Pico 的内容远不止前几章所展示的。事实上，Pico 硬件支持有很多层，包括包含您需要与连接到 Pico 的硬件一起使用的有用构造和类的库。

虽然我们已经快速浏览了如何处理 Pico，包括关于几种 Python 项目形式的展示和 Python 编程教程，但我们只是刚刚开始了解 Pico 的潜力。现在是时候学习更多关于可用于项目的 MicroPython 硬件相关软件库了。

在本章中，我们将查看可用于项目的 MicroPython 库，并简要了解 MicroPython 为 Pico 提供的低级硬件支持。最后，我们还将重新审视使用分线板，以展示前几章中讨论的一些库和硬件协议和技术。

在我们深入研究 Pico 硬件和支撑软件之前，让我们更详细地看看 GPIO 引脚和引脚。

## Pico GPIO 引脚头

在上章中，我们简要了解了通用输入/输出（GPIO）引脚头以及包含的引脚。GPIO 引脚按照非常特定的布局排列，并非完全线性。更具体地说，GPIO 引脚号并不直接对应物理引脚号。

人们可能会犯的错误是不知道（或未验证）GPIO 引脚头布局，这可能导致使用错误的引脚进行电子设备，并可能导致意外行为、完全无法工作，甚至损坏组件。因此，就像所有成功的努力一样，在开始之前你需要查阅一份地图。图 4-1 展示了一张说明 Pico 上可用的 GPIO 引脚的图纸。

![图 4-1](img/514495_1_En_4_Fig1_HTML.png)

图 4-1 Pico GPIO 引脚（由 raspberrypi.org 提供）

在这里，我们可以看到引脚（从靠近电路板的位置开始编号）被标记为物理编号、逻辑 GPIO 名称/编号，然后是支持的任何低级接口或机制。一些引脚可以编程为在不同的模式下或为不同的硬件功能操作。例如，看看物理引脚 31 和 32。在这里，我们看到这些引脚可以作为模拟引脚（用 ADC 表示）以及 I2C 接口（稍后详细介绍）。此外，请注意，有许多标记为地（GND）的引脚，以及位于物理引脚 36、37、39 和 40 的与电源相关的引脚。

现在，让我们看看可用的核心 MicroPython 软件库，这些库提供了我们可以在项目中利用的高级功能。

> **注意**
> 本章仅包含在 [`datasheets.raspberrypi.org/pico/pico-datasheet.pdf`](https://datasheets.raspberrypi.org/pico/pico-datasheet.pdf) 中找到的更大文档的一个子集。

## MicroPython 库

MicroPython 中的库与 Python 中的库相对应。事实上，固件（有时称为应用程序编程接口或 API 或固件 API）包含了许多与 Python 相同的库。

对于标准库，MicroPython 中有一个等效的库，但已被重命名以区分 Python 库。在这种情况下，库已通过删除较少使用的功能或以某种方式修改以适应 MicroPython 平台来缩小范围（节省空间）。

还有一些库是针对 MicroPython 和硬件特定的，提供可能在某些通用 Python 版本中存在或不存在的功能。这些库旨在使与微控制器和硬件的交互更加容易。

因此，固件中有三种类型的库：那些标准库，与 Python 中的库大部分相同；那些特定于 MicroPython 的库；以及那些特定于硬件的库。还有一种类型的库有时称为用户提供的库或简称自定义库。这些是我们自己创建的库（API），我们可以将其部署到我们的板上，从而使功能可供所有项目使用。在本节中，我们将概述所有类型的库。

我们不会简单地改写或（天哪）复制现有的文档，而是以快速参考表的形式查看库的概述，您可以使用这些表来熟悉可用的内容。我们还将查看一些代码片段，旨在帮助您学习如何使用一些更常见的库。

让我们从查看 MicroPython 中那些“标准”Python 库的库开始。

### 内置和标准库

MicroPython 是我们可以在 PC 上使用的 Python 的专用和精简版本。它包含与 Python 相同的大量库，但有一些差异。我们称这些库为“内置”，但更准确地说，应将其命名为“标准”库，因为这些库与 Python 中的库相同。

它们具有与 Python 中相同的类和函数。因此，您可以在 PC 上编写脚本并在那里执行它，然后在不做任何更改的情况下在 MicroPython 板上执行相同的脚本。太棒了！正如您所料，这极大地有助于开发复杂项目。

在本节中，我们将从简要概述可用的内容开始，然后详细介绍如何使用一些更常见的库。

> **提示**
> 有关 Pico 上 MicroPython 内置库的完整文档，请参阅 [`datasheets.raspberrypi.org/pico/raspberry-pi-pico-python-sdk.pdf`](https://datasheets.raspberrypi.org/pico/raspberry-pi-pico-python-sdk.pdf)。您还可以查看 [`docs.micropython.org/en/latest/rp2/quickref.html`](https://docs.micropython.org/en/latest/rp2/quickref.html) 中的概述。

#### 概述

MicroPython 的标准库包含了一些对象，您可以使用它们来执行数学函数、操作编程结构、通过 JSON 与可移植文档（文档存储）交互、与操作系统和其他系统功能交互，甚至进行时间计算。

表 4-1 包含了当前标准 MicroPython 库的列表。第一列是我们导入语句中使用的名称，第二列是简短描述，第三列包含指向在线文档的链接，为了简洁起见，链接被缩写。

> **注意**
> 所有链接都以 `https://docs.micropython.org/en/latest/` 开始。

表 4-1 MicroPython 中的标准 Python 库

| 库 | 描述 | 文档 |
| --- | --- | --- |
| `cmath` | 复数的数学函数 | `library/cmath.html` |
| `gc` | 控制垃圾回收器 | `library/gc.html` |
| `math` | 数学函数 | `library/math.html` |
| `uarray` | 数值数据数组 | `library/uarray.html` |
| `uasyncio` | 异步 I/O 调度器 | `library/uasyncio.html` |
| `ubinascii` | 二进制/ASCII 转换 | `library/ubinascii.html` |
| `ucollections` | 集合和容器类型 | `library/ucollections.html` |
| `uerrno` | 系统错误代码 | `library/uerrno.html` |
| `uhashlib` | 哈希算法 | `library/uhashlib.html` |
| `uio` | 输入/输出流 | `library/uio.html` |
| `ujson` | JSON 编码和解码 | `library/ujson.html` |
| `uos` | 基本操作系统服务 | `library/uos.html` |
| `ure` | 简单正则表达式 | `library/ure.html` |
| `uselect` | 在一组流上等待事件 | `library/uselect.html` |
| `ustruct` | 打包和拆包原始数据类型 | `library/ustruct.html` |
| `usys` | 系统特定函数 | `library/usys.html` |
| `utime` | 时间相关函数 | `library/utime.html` |
| `uzlib` | zlib 解压缩 | `library/uzlib.html` |
| `_thread` | 多线程支持 | `library/_thread.html` |

> **注意**
> MicroPython 标准库包括一些目前尚未包含在 Pico 固件中的库。例如，`uheapq`、`ussl` 和 `usocket` 库目前尚未包含在内，但可能在以后的版本中添加。

如您所见，有许多以 `u` 开头的库，表示它们是 Python 相应库的特殊版本。也就是说，如果您需要访问原始 Python 版本（如果存在），您仍然可以通过使用原始名称（不带 `u` 前缀）来访问它。在这种情况下，MicroPython 将尝试通过原始名称查找模块，如果不存在，则默认使用 MicroPython 版本。例如，如果我们想使用原始的 `io` 库，我们可以使用 `import io`。但是，如果平台上没有名为 `io` 的模块，MicroPython 将使用名为 `uio` 的 MicroPython 版本。

接下来，我们将查看一些更常用的标准库，并展示每个库的一些代码示例。但首先，我们应该讨论标准函数的两种类别。

库的交互式帮助

名为`help()`的一个不为人知的函数在了解MicroPython中的库时非常有用。您可以在REPL会话中使用此函数来获取有关库的信息。以下显示了`uos`库输出的摘录：

```
>>> help(uos)
object  is of type module
__name__ -- uos
uname -- 
urandom -- 
chdir -- 
getcwd -- 
listdir -- 
mkdir -- 
remove -- 
rename -- 
rmdir -- 
stat -- 
statvfs -- 
ilistdir -- 
mount -- 
umount -- 
VfsFat -- 
VfsLfs2 -- 
>>>
```

注意，我们看到所有函数的名称，如果有的话，还包括常量。这在学习库及其包含的内容时非常有帮助。试试看！

现在让我们看看一些更常用的标准库的示例。以下只是每个库可以做什么的采样。请参阅在线文档以获取所有功能的完整描述。

### sys

`sys`库提供了对执行系统（如常量、变量、命令行选项、流（`stdout`、`stdin`、`stderr`）等）的访问。库的大多数功能都是常量或列表。流可以直接访问，但通常我们使用`print()`函数，该函数默认将数据发送到`stdout`流。以下显示了该库中最常用的函数，列表4-1包含了`sys`库的演示：

*   `sys.argv`：从命令行传递给脚本的参数列表
*   `sys.exit(r)`：退出程序，将值`r`返回给调用者
*   `sys.modules`：已加载（导入）的模块列表
*   `sys.path`：搜索模块的路径列表 – 可以修改
*   `sys.platform`：显示平台信息，如Linux、MicroPython等。
*   `sys.stderr`：标准错误流
*   `sys.stdin`：标准输入流
*   `sys.stdout`：标准输出流
*   `sys.version`：当前正在执行的Python版本

```
# Beginning MicroPython - 第 4 章：列表 4-1
# sys 库的示例使用
import sys
print("已加载的模块: " , sys.modules)
sys.path.append("/my_libs")
print("路径: ", sys.path)
sys.stdout.write("平台: ")
sys.stdout.write(sys.platform)
sys.stdout.write("\n")
sys.stdout.write("版本: ")
sys.stdout.write(sys.version)
sys.stdout.write("\n")
sys.exit(1)
列表 4-1
sys 库功能的演示
```

注意，我们以导入语句开始，然后我们可以使用`print()`函数打印`sys`库中的常量和变量。我们还看到如何使用`sys.path.append()`函数将路径添加到我们的搜索路径中。如果我们创建自己的目录放在闪存驱动器上以放置代码，这将非常有用。如果没有这个添加，导入语句将失败，除非代码模块在`lib`目录中。

在示例的末尾，我们看到如何使用`stdout`流将内容写入屏幕。请注意，您必须提供回车（换行）命令以将输出推进到新行（`\n`）。`print()`函数会为我们处理这一点。以下是在Pico上运行此脚本的输出：

```
已加载的模块:  {'rp2': }
路径:  ['', '/lib', '/my_libs']
平台: rp2
版本: 3.4.0
```

注意`my_libs`文件夹的添加。我们添加这个文件夹是为了能够从该目录导入模块。如果您将模块放在子文件夹中，并且没有在`import`语句中包含子文件夹，则必须将文件夹添加到系统路径中。

### uio

`uio`库包含了一些用于处理流和类似流对象的功能。其中有一个名为`uio.open()`的函数，你可以用它来打开文件（但大多数人使用内置的`open()`函数），以及用于字节和字符串流的类。实际上，这些类具有类似的文件功能，例如`read()`、`write()`、`seek()`、`flush()`、`close()`，以及一个`getvalue()`函数，该函数返回包含数据的流缓冲区的内容。列表4-2展示了`uio`库的演示。

```
# Beginning MicroPython - Chapter 4: Listing 4-2
# Example use of the uio library
# Note: change uio to io to run this on your PC!
import uio
try:
fio_out = uio.open('data.bin', 'wb')
fio_out.write(b"\x5F\x9E\xAE\x09\x3E\x96\x68\x65\x6C\x6C\x6F")
fio_out.write(b"\x00")
fio_out.close()
except Exception as err:
print("ERROR (writing):", err)
# Read the binary file and print out the results in hex and char.
try:
fio_in = uio.open('data.bin', 'rb')
print("Raw,Dec,Hex from file:")
byte_val = fio_in.read(1)  # read a byte
while byte_val:
print(byte_val, ",", ord(byte_val), hex(ord(byte_val)))
byte_val = fio_in.read(1)  # read a byte
fio_in.close()
except Exception as err:
print("ERROR (reading):", err)
Listing 4-2
Demonstration of the uio Library Features
```

在这个例子中，我们首先打开一个新文件用于写入，并将字节数组写入文件。使用的技术是将每个字节的十六进制值传递给`write()`函数。当你从传感器读取数据时，它们通常是二进制形式（一个字节或字节字符串）。你可以使用如示例中所示的转义`\x`来表示字节。

在将数据写入文件后，我们通过将1传递给`read()`函数逐字节读取文件。然后，我们以原始形式（从`read(1)`调用返回的值）打印读取的值，作为十进制值和十六进制值。写入的字节包含一个秘密单词（通过使用十六进制值隐藏的一个），你能看到它吗？

这就像你使用我们在上一章中看到的正常内置函数一样。以下是在Pico上运行时的输出：

```
Raw,Dec,Hex from file:
b'_' , 95 0x5f
b'\x9e' , 158 0x9e
b'\xae' , 174 0xae
b'\t' , 9 0x9
b'>' , 62 0x3e
b'\x96' , 150 0x96
b'h' , 104 0x68
b'e' , 101 0x65
b'l' , 108 0x6c
b'l' , 108 0x6c
b'o' , 111 0x6f
b'\x00' , 0 0x0
```

如果你对文件的外观感到好奇，可以使用`hexdump`这样的实用程序来打印内容，如下所示。你能看到隐藏的信息吗？

```
$ hexdump -C data.bin
00000000  5f 9e ae 09 3e 96 68 65  6c 6c 6f 00              |_...>.hello.|
0000000c
```

### ujson

`ujson`库是你在处理物联网项目中的数据时可能会频繁使用的库之一。它提供了JavaScript对象表示法（JSON）文档的编码和解码功能。这是因为许多可用的物联网服务要么需要，要么可以处理JSON文档。因此，你应该养成将数据格式化为JSON的习惯，以便更容易与其他系统集成。该库实现了以下函数，你可以使用这些函数来处理JSON文档：

*   `ujson.dumps(obj)`: 从JSON对象返回一个字符串
*   `ujson.loads(str)`: 解析JSON字符串并返回一个JSON对象。如果格式不正确，将引发错误
*   `ujson.load(fp)`: 解析文件指针的内容（包含JSON文档的文件字符串）。如果格式不正确，将引发错误

回想一下，我们在上一章中简要地看到了JSON文档的例子。那个例子是专门为PC编写的，但通过一个小改动就可以在Pico上运行。让我们看看一个类似的例子。列表4-3展示了使用`ujson`库的示例。

# Beginning MicroPython - Chapter 4: Listing 4-3

## Example use of the ujson library

Note: change `ujson` to `json` to run it on your PC!

```python
import ujson
# 准备一个包含宠物的 JSON 文档列表，通过将 JSON 转换为字典
vehicles = []
vehicles.append(ujson.loads('{"make":"Chevrolet", "year":2015, "model":"Silverado", "color":"Pull me over red", "type":"pickup"}'))
vehicles.append(ujson.loads('{"make":"Yamaha", "year":2009, "model":"R1", "color":"Blue/Silver", "type":"motorcycle"}'))
vehicles.append(ujson.loads('{"make":"SeaDoo", "year":1997, "model":"Speedster", "color":"White", "type":"boat"}'))
vehicles.append(ujson.loads('{"make":"TaoJen", "year":2013, "model":"Sicily", "color":"Black", "type":"Scooter"}'))
# 现在，将这些条目写入文件。注意：会覆盖文件
json_file = open("my_vehicles.json", "w")
for vehicle in vehicles:
    json_file.write(ujson.dumps(vehicle))
    json_file.write("\n")
json_file.close()
# 现在，让我们读取车辆列表并打印其数据
my_vehicles = []
json_file = open("my_vehicles.json", "r")
for vehicle in json_file.readlines():
    parsed_json = ujson.loads(vehicle)
    my_vehicles.append(parsed_json)
json_file.close()
# 最后，打印车辆的摘要
print("Year Make Model Color")
for vehicle in my_vehicles:
    print(vehicle['year'],vehicle['make'],vehicle['model'],vehicle['color'])
```

Listing 4-3: Demonstration of the `ujson` Library Features

以下是在 Pico 上运行脚本的输出：

```
Year Make Model Color
2015 Chevrolet Silverado Pull me over red
2009 Yamaha R1 Blue/Silver
1997 SeaDoo Speedster White
2013 TaoJen Sicily Black
```

## uos

`uos` 库实现了一组用于与基本操作系统工作的函数。如果你为你的 PC 编写过程序，其中一些函数可能很熟悉。大多数函数允许你进行文件和目录操作。以下列出了几个更常用的函数：

*   `uos.chdir(path)`: 更改当前目录
*   `uos.getcwd()`: 返回当前工作目录
*   `uos.listdir([dir])`: 如果缺少 `dir`，则列出当前目录，否则列出指定的目录
*   `uos.mkdir(path)`: 创建新目录
*   `uos.remove(path)`: 删除文件
*   `uos.rmdir(path)`: 删除目录
*   `uos.rename(old_path, new_path)`: 重命名文件
*   `uos.stat(path)`: 获取文件或目录的状态

在这个例子中，我们看到了如何更改工作目录，以便我们可以简化我们的导入语句。我们还看到了如何创建新目录、重命名它、在新目录中创建文件、列出目录，最后清理（删除）更改。列表 4-4 展示了使用 `uos` 库函数的示例。

```python
# Beginning MicroPython - Chapter 4
# uos 库的使用示例
# 注意：将 uos 改为 os 以在您的 PC 上运行！
import sys
import uos
# 创建一个函数来显示目录中的文件
def show_files():
    files = uos.listdir()
    sys.stdout.write("\nShow Files Output:\n")
    sys.stdout.write("\tname\tsize\n")
    for file in files:
        stats = uos.stat(file)
        # 打印带有 "d" 前缀的目录及其大小
        is_dir = True
        if stats[0] > 16384:
            is_dir = False
        if is_dir:
            sys.stdout.write("d\t")
        else:
            sys.stdout.write("\t")
        sys.stdout.write(file)
        if not is_dir:
            sys.stdout.write("\t")
        sys.stdout.write(str(stats[6]))
        sys.stdout.write("\n")
# 列出当前目录
show_files()
# 创建目录
uos.mkdir("test")
show_files()
```

Listing 4-4: `uos` 库功能演示

虽然这个例子有点长，但它展示了几个有趣的技巧。注意，我们创建了一个函数来打印目录列表，而不是打印返回的文件列表。我们还检查了文件的状态以确定文件是否为目录，如果是，我们打印一个 `d` 来表示名称指的是目录。我们还使用了 `stdout` 流来使用制表符 (`\t`) 和换行符 (`\n`) 控制格式。

现在让我们看看输出。以下是在 Pico 上运行时的输出。注意：如果您再次运行此代码，请确保删除创建的新目录。

```
Show Files Output:
name     size
data.bin     12
example1.py     632
example2.py     946
example3.py     939
fibonacci.py     2259
hello_pico.py     25
listing_04_01.py     380
listing_04_02.py     794
listing_04_03.py     1411
listing_04_04.py     907
my_data.json     268
my_vehicles.json     377
roman.py     621
roman_numerals.py     1839
Show Files Output:
name     size
data.bin     12
example1.py     632
example2.py     946
example3.py     939
fibonacci.py     2259
hello_pico.py     25
listing_04_01.py     380
listing_04_02.py     794
listing_04_03.py     1411
listing_04_04.py     907
my_data.json     268
my_vehicles.json     377
roman.py     621
roman_numerals.py     1839
```

还有一些不是任何特定库部分的内置函数，以及允许我们捕获错误条件的异常。在我们深入研究一些更常用的标准库之前，让我们先看看这些。

### 内置函数和类

Python 随带了许多内置函数——你可以直接从你的脚本中调用这些函数而无需导入它们。有许多类可以用来定义变量、处理数据等。它们是对象，因此你可以使用它们来包含数据并在数据上执行操作（函数）。我们已经在之前的例子中看到了一些。

让我们看看一些主要的内置函数和类。表 4-2 包含了每个的简要描述。你应该查看这个列表，探索那些你感兴趣的链接，并在开发你的项目时参考这个列表，以便你可以使用最合适的函数或类。你可能会惊讶于有多少是“内置”的。

**表 4-2: MicroPython 内置函数和类**

| 名称 | 描述 |
| --- | --- |


| `abs(x)` | 返回一个数字的绝对值 |
| `all(iterable)` | 如果可迭代对象的元素全部为真（或可迭代对象为空），则返回 True |
| `any(iterable)` | 如果可迭代对象中任何元素为真，则返回 True |
| `bin(x)` | 将一个整数转换为二进制字符串 |
| `class bool([x])` | 返回一个布尔值，即 True 或 False 之一 |
| `class bytearray([source[, encoding[, errors]]])` | 返回一个新的字节数组 |
| `class bytes([source[, encoding[, errors]]])` | 返回一个新的“bytes”对象，它是一个不可变的整数序列，范围是 0 <= x < 256 |
| `callable(object)` | 如果对象参数看起来可调用，则返回 True，否则返回 False |
| `chr(i)` | 返回一个字符的字符串表示，其 Unicode 代码点是整数 i |
| `classmethod(function)` | 返回一个函数的类方法 |
| `class complex([real[, imag]])` | 返回一个复数，其值为 real + imag*1j 或将字符串或数字转换为复数 |
| `delattr(obj, name)` | 这是 `setattr()` 的一个相关函数。参数是一个对象和一个字符串。该字符串必须是对象属性之一的名字 |
| `class dict()` | 创建一个新的字典 |
| `dir([object])` | 无参数时，返回当前局部作用域中的名称列表。有参数时，尝试返回该对象的有效属性列表 |
| `divmod(a,b)` | 将两个（非复数）数字作为参数，并返回一个包含它们的商和余数的数字对 |
| `enumerate(iterable, start=0)` | 返回一个枚举对象。可迭代对象必须是序列、迭代器或支持迭代的其他对象 |
| `eval(expression, globals=None, locals=None)` | 使用全局和局部字典作为局部命名空间中的字典来评估一个表达式 |
| `exec(object[, globals[, locals]])` | 使用全局和局部字典作为局部命名空间中的字典来执行一组 Python 语句或对象 |
| `filter(function, iterable)` | 从可迭代对象中构建一个迭代器，对于函数返回为真的元素 |
| `class float([x])` | 返回一个由数字或字符串构造的浮点数 |
| `class frozenset([iterable])` | 返回一个新的 frozenset 对象，可选地包含从可迭代对象中取出的元素 |
| `getattr(object, name[, default])` | 返回对象命名属性的值。名称必须是字符串 |
| `globals()` | 返回一个表示当前全局符号表的字典 |
| `hasattr(object, name)` | 参数是一个对象和一个字符串。如果字符串是该对象属性之一的名字，则结果为 True，否则为 False |
| `hash(object)` | 返回对象的哈希值（如果有的话）。哈希值是整数 |
| `hex(x)` | 将一个整数转换为以“0x”为前缀的小写十六进制字符串 |
| `id(object)` | 返回对象的“身份” |
| `input([prompt])` | 如果有提示参数，则将其写入标准输出，不带换行符。然后函数从输入中读取一行，将其转换为字符串（删除尾随换行符），并返回该字符串 |
| `class int(x)` | 从数字或字符串 x 构造一个整数对象，如果没有提供参数，则返回 0 |
| `isinstance(object, classinfo)` | 如果对象参数是 classinfo 参数的实例或其（直接、间接或虚拟）子类，则返回 True |
| `issubclass(class, classinfo)` | 如果类是 classinfo 的子类（直接、间接或虚拟），则返回 True |
| `iter(object[, sentinel])` | 返回一个迭代器对象 |
| `len(s)` | 返回对象长度（元素数量） |
| `class list([iterable])` | 列表序列 |
| `locals()` | 更新并返回一个表示当前局部符号表的字典 |
| `map(function, iterable, ...)` | 返回一个迭代器，它将函数应用于可迭代对象的每个元素，并产生结果 |
| `max([iterable&#124;arg*])` | 返回可迭代对象中的最大项或两个或多个参数中的最大值 |
| `class memoryview(obj)` | 从给定的参数返回一个“内存视图”对象 |
| `min([iterable&#124;arg*])` | 返回可迭代对象中的最小项或两个或多个参数中的最小值 |
| `next(iterator[, default])` | 通过调用迭代器的 `__next__()` 方法从迭代器中检索下一个项 |
| `class objectO` | 返回一个新的无特性对象。该对象是所有类的基类 |
| `oct(x)` | 将一个整数转换为八进制字符串 |
| `open(file, mode="r", buffering=-1, encoding=None, errors=None, newline=None, closefd=True, opener=None)` | 打开一个文件并返回相应的文件对象。使用 `close()` 关闭文件 |
| `ord(c)` | 给定一个表示一个 Unicode 字符的字符串，返回该字符的 Unicode 代码点表示的整数 |
| `pow(x, y[, z])` | 返回 x 的 y 次幂；如果 z 存在，则返回 x 的 y 次幂，模 z（比 `pow(x, y) % z` 计算更有效） |
| `print(*objects, sep=' ', end="\n", file=sys.stdout, flush=False)` | 将对象打印到文本流文件，由 sep 分隔，后跟 end。sep、end、file 和 flush，如果有，必须作为关键字参数提供 |
| `class property(fget=None, fset=None, fdel=None, doc=None)` | 返回一个属性属性 |
| `range([stop&#124;[start, stop[, step]]])` | 范围序列 |
| `repr(object)` | 返回一个包含对象的可打印表示的字符串 |
| `reversed(seq)` | 返回一个反向迭代器 |
| `round(number[, ndigits])` | 返回一个四舍五入到小数点后 ndigits 精度的数字 |
| `class set([iterable])` | 返回一个新的集合对象，可选地包含从可迭代对象中取出的元素 |
| `setattr(object, name, value)` | 这是 `getattr()` 的对应函数。参数是一个对象、一个字符串和一个任意值 |
| `class slice(start, stop[, step])` | 返回一个表示由 `range(start, stop, step)` 指定的索引集合的切片对象 |
| `sorted(iterable[, key][, reverse])` | 从可迭代对象中的项目返回一个新的排序后的列表 |
| `staticmethod(function)` | 返回一个函数的静态方法 |
| `class str(object)` | 返回一个对象的 str 版本 |
| `sum(iterable[, start])` | 将 start 和可迭代对象从左到右的项相加，并返回总和 |
| `super([type[, object-or-type]])` | 返回一个代理对象，将函数调用委托给 type 的父类或兄弟类 |
| `class tuple([iterable])` | 元组序列 |
| `type(object)` | 返回对象的类型 |
| `zip(*iterables)` | 创建一个迭代器，它将每个可迭代对象的元素聚合在一起 |

现在让我们谈谈我们谈论得不太多的一个主题——异常。异常是 Python 内置模块的一部分，可以是一个非常重要的编程技术，你可能会想使用它。也许不是立刻，但最终你会欣赏在代码中使用异常的强大和便利性。

### 异常处理


在 Python（以及 MicroPython）中，我们还有一个强大的机制可以用来在发生错误时管理或捕获事件，并执行特定错误的代码。这个结构被称为异常，我们可以捕获的异常被称为异常类。它使用一种特殊的语法，称为 `try` 语句（也称为子句，因为它至少需要一个其他子句来形成一个有效的语句），以帮助我们捕获在生成时出现的错误。

异常可以在代码的任何位置通过 `raise()` 函数生成。也就是说，如果出现问题，程序员可以“引发”一个特定的、命名的异常，并且可以使用 `try` 语句通过 `except` 或 `else` 子句来捕获它。表 4-3 展示了 MicroPython 中可用的异常类列表，以及异常可能在何时（如何）引发。

### 表 4-3 MicroPython 异常类

| 异常类 | 使用描述 |
| --- | --- |
| `AssertionError` | `assert()` 语句失败 |
| `AttributeError` | 属性引用失败 |
| `Exception` | 基础异常类 |
| `ImportError` | 一个或多个模块导入失败 |
| `IndexError` | 索引超出范围 |
| `KeyboardInterrupt` | 发出或模拟了键盘 `CTRL`+`C` |
| `KeyError` | 字典中的键映射不在键列表中 |
| `MemoryError` | 内存不足条件 |
| `NameError` | 未找到局部或全局名称（变量、函数等） |
| `NotImplementedError` | 遇到抽象函数（它是不完整的） |
| `OSError` | 来自操作系统的任何系统相关错误 |
| `RuntimeError` | 执行过程中遇到的可能是致命的错误 |
| `StopIteration` | 迭代器的下一个函数在可迭代对象中发出没有更多值 |
| `SyntaxError` | 遇到代码语法错误 |
| `SystemExit` | 调用了 `sys.exit()` 函数或模拟 |
| `TypeError` | 函数或操作应用于不适当类型（如类型不匹配） |
| `ValueError` | 找到正确的类型但错误的值（如超出范围） |
| `ZeroDivisionError` | 数学函数导致除以零 |

`try` 语句的语法如下所示。结构的每个部分都称为子句：

```
try_stmt  ::=  try1_stmt | try2_stmt
try1_stmt ::=  "try" ":" 代码块
("except" [表达式 ["as" 标识符]] ":" 代码块)+
["else" ":" 代码块]
["finally" ":" 代码块]
try2_stmt ::=  "try" ":" 代码块
"finally" ":" 代码块
```

请注意，这里有四个子句：`try`、`except`、`else` 和 `finally`。`try` 子句是我们放置代码的地方（代码块）——一个或多个将被包含在异常捕获中的代码行。只能有一个 `try`、`else` 和 `finally`，但可以有任意数量的 `except` 子句命名异常类。

实际上，`except` 和 `else` 是一起使用的，这样如果检测到 `try` 子句中的任何代码行出现异常，它将搜索 `except` 子句，并且只有在没有 `except` 子句匹配的情况下，它才会执行 `else` 子句。`finally` 子句用于在处理和执行所有异常之后执行。

请注意，这里有语句的两个版本：一个包含一个或多个 `except` 和可选的 `else` 和 `finally`，另一个只包含 `try` 和 `finally` 子句。

让我们看看我们可以使用该语句捕获代码中错误的一种方法。假设你正在从一批传感器中读取数据，并且这些传感器的库（模块）在读取的值超出范围或无效时引发 `ValueError`。也可能的情况是，如果你有一个或多个传感器失败，你不想从任何其他传感器读取数据。因此，我们可以使用如下代码来“尝试”读取每个传感器，如果出现 `ValueError`，则发出警告并继续，或者如果遇到其他错误，则在读取时将其标记为错误。请注意，通常我们不会在那个点停止程序；相反，我们通常会记录它并继续。研究以下内容，直到你确信异常很酷：

```
values = []
print("开始传感器读取。")
try:
    values.append(read_sensor(pin11))
    values.append(read_sensor(pin12))
    values.append(read_sensor(pin13))
    values.append(read_sensor(pin17))
    values.append(read_sensor(pin18))
except ValueError as err:
    print("警告：一个或多个传感器无法读取正确的值。", err)
except:
    print("错误：读取传感器时遇到致命错误。")
finally:
    print("传感器读取完成。")
```

我们可以使用异常的另一种方式是在我们想要导入一个模块（库）但不确定它是否存在时。例如，假设有一个名为 `piano.py` 的模块，它有一个名为 `keys()` 的函数，你想要导入，但该模块可能存在于系统上。在这种情况下，我们可能可以使用其他代码来代替创建自己的 `keys()` 函数版本。为了测试模块是否可以导入，我们可以将我们的 `import` 放在一个 `try` 块中，如下所示。然后我们可以检测导入是否失败，并采取适当的步骤：

```
# 尝试从 piano 导入 keys() 函数。如果不存在，
# 使用模拟的 keys() 函数版本。
try:
    from piano import keys
except ImportError as err:
    print("警告：", err)
    def keys():
        return(['A','B','C','D','E','F','G'])
print("键：", keys())
```

如果我们添加了这样的代码，并且模块不存在，我们不仅可以响应警告消息，还可以定义自己的函数来使用，如果模块不存在。

最后，你可以引发任何你想要的异常，包括创建你自己的异常。创建自定义异常是一个高级主题，但让我们看看我们如何引发异常，因为如果我们编写自己的自定义库，我们可能需要这样做。假设你有一段读取值的代码块，但可能一个值可能超出范围。也就是说，对于整数来说太大，对于期望的有效值范围来说太小等。你可以简单地使用 `raise` 语句和有效的异常类声明来 `raise` `ValueError`，传递你的自定义错误消息，如下所示：

```
raise ValueError("ERROR：从传感器读取的值 ({0}) 不在范围内。".format(val_read))
```

然后你可以使用 `try` 语句来捕获这种条件，因为你知道这是可能的，并围绕它编写你的代码。例如，如果你正在读取数据，你可以选择跳过读取并继续——继续循环。然而，如果在运行代码时遇到此异常并且没有 `try` 语句，你可能会得到以下错误，尽管是致命的，但仍然是有信息的：

```
Traceback (most recent call last):
  File "", line 1, in 
ValueError: ERROR：从传感器读取的值 (-12) 不在范围内。
```

你可以使用这里所示的技术来使你的 MicroPython 代码更加健壮和容错。更好的是，你可以编写代码来预测错误，并以优雅、受控的方式对它们做出反应。

### MicroPython 特定库

还有一些库是专门为 MicroPython 系统构建的。这些库旨在帮助在硬件上使用 MicroPython，并且针对 MicroPython 的 Python 实现是特定的。让我们看看一些更常见的 MicroPython 库，并查看每个库的代码示例。以下只是你可以使用每个库做什么的样本。请参阅在线文档以获取所有功能的完整描述。

#### 机器

`machine` 库包含与硬件相关的函数，提供了一个抽象层，您可以通过编写代码与硬件交互。因此，这个库是您将主要使用的库，用于访问定时器、通信协议、CPU 等功能。由于此功能直接与硬件通信，您在实验时应小心行事，以避免更改或甚至可能损坏您的板子的性能或配置。例如，不正确地使用库可能导致死机、重启或崩溃。

**注意**

在处理低级 `machine` 库时，请注意，以避免更改或甚至可能损坏您的 Pico 的性能或配置。

由于 `machine` 库是低级硬件抽象，我们将在本章中不深入探讨它。相反，我们将在下一章中更多地了解硬件功能。同时，让我们通过向您展示如何通过帮助函数发现库包含的内容来探索 MicroPython 知识的另一个有趣之处。例如，列表 4-5 展示了当我们在 Pico 上发出 `help(machine)` 命令时，通过 REPL 控制台报告的内容摘录。虽然它不能取代详细的解释或甚至完整的示例，但在首次遇到库时非常有用。

```
>>> help(machine)
>>> object  is of type module
__name__ -- umachine
unique_id -- 
soft_reset -- 
reset -- 
reset_cause -- 
bootloader -- 
freq -- 
idle -- 
lightsleep -- 
deepsleep -- 
disable_irq -- 
enable_irq -- 
time_pulse_us -- 
mem8 -- 
mem16 -- 
mem32 -- 
ADC -- 
I2C -- 
SoftI2C -- 
Pin -- 
PWM -- 
RTC -- 
Signal -- 
SPI -- 
SoftSPI -- 
Timer -- 
UART -- 
WDT -- 
PWRON_RESET -- 1
WDT_RESET -- 3
Listing 4-5
机器库帮助
```

注意，这里有很多信息！这给我们提供的大部分是我们可以用来与硬件交互的类列表。在这里，我们看到有 `UART`、`SPI`、`I2C`、`PWM` 等类的类。

#### 自定义库

构建您自己的自定义库可能看起来是一项艰巨的任务，但实际上并非如此。可能有点挑战的是确定您想要库做什么，并使库抽象（足够）以供任何脚本使用。编程的规则和最佳实践在这里发挥作用，例如数据抽象、API 不可变性等。

在本节中，我们将探讨如何将我们的代码模块组织到一个库（包）中，我们可以将其部署（复制）到我们的 Pico 并在所有程序中使用。虽然这个例子很 trivial，但它是一个完整的示例，如果您决定制作自己的自定义库，您可以使用它作为模板。

对于这个例子，我们将创建一个包含两个模块的库：一个包含执行传感器值转换的代码，另一个包含我们项目的辅助函数——我们想要重用的通用函数。我们将命名库为 `my_helper`。它将包含两个代码模块：`sensor_convert.py` 和 `helper_functions.py`。回想一下，我们还需要一个 `__init__.py` 文件来帮助 MicroPython 正确导入函数，但我们将稍后再回到这一点。让我们看看第一个代码模块。

我们将文件放在一个名为 `my_helper` 的目录中（与库名称相同）。这是一个典型约定，但您可以放置任何您想要的名称，但您必须记住它，因为我们将在我们的代码中导入库时使用该名称。

创建文件有两种方法。您可以在您的 PC 上创建它们，然后上传到 Pico，或者您可以直接使用 Thonny 在 Pico 上创建它们。我们将使用 Thonny 方法。

首先，将您的 Pico 连接到您的 PC，然后打开 Thonny。确保它连接到 Pico。然后，我们在 Pico 上创建一个名为 `my_helper` 的新文件夹。您可以通过在 Thonny 的文件查看器的 Pico 部分上右键单击并选择 *New directory…* 来完成此操作。一旦创建了文件夹，双击它，然后在 Pico 上创建一个名为 `__init__.py` 的新文件并保存它。以相同的方式创建其他文件：`sensor_convert.py` 和 `helper_functions.py`。一旦创建，您应该看到目录和三个文件，如图 4-2 所示。

![](img/514495_1_En_4_Fig2_HTML.jpg)

图 4-2

新目录和文件（Thonny）

现在让我们看看代码。第一个模块命名为 `helper_functions.py`，包含一个辅助函数，用于格式化时间数据结构以打印更令人愉悦的格式。列表 4-6 显示了该模块的完整代码。

```
#
# Beginning MicroPython - Chapter 4
#
# my_helper 库的示例模块
# 此模块包含通用辅助函数。
#
# 格式化时间（纪元）以获得更好的视图
def format_time(tm_data):
# 使用特殊快捷方式解包元组：*tm_data
return "{0}-{1:0>2}-{2:0>2} {3:0>2}:{4:0>2}:{5:0>2}".format(*tm_data)
Listing 4-6
helper_functions.py 模块
```

第二个代码模块命名为 `sensor_convert.py`，包含将传感器原始值转换为字符串以进行定性比较的有用函数。例如，函数 `get_moisture_level()` 根据原始值的阈值返回一个字符串。

传感器的数据表将定义此类值，您应使用这些值在您的代码中，直到您能够校准传感器为止。在这种情况下，如果值小于下限，土壤干燥，如果大于上限，土壤湿润。列表 4-7 显示了该模块的完整代码。

```
#
# 微 Python 入门 - 第四章
#
# my_helper 库的示例模块
# 此函数将传感器读取的值转换为字符串，用于确定读取的湿度级别。
# 常量 - 调整以“调整”您的传感器
_UPPER_BOUND = 400
_LOWER_BOUND = 250
def get_moisture_level(raw_value):
if raw_value = _UPPER_BOUND:
return("wet")
return("ok")
列表 4-7
sensor_convert.py 模块
```

现在让我们来看看 `__init__.py` 文件。这是一个非常神秘的文件，开发者们经常对此感到非常困惑。如果您不在库目录中包含一个，您应该手动导入您想要使用的模块。也就是说，使用类似 `import my_helper.helper_functions` 的东西。但是有了这个文件，您可以一次性导入所有导入，允许使用简单的 `import my_helper` 语句，这将导入所有文件。让我们看看 `__init__.py` 文件。以下显示了文件的内容：

```
# 元数据
__name__ = "Chuck 的 Python 辅助库"
__all__ = ['format_time', 'get_moisture_level']
# 库级别导入
from my_helper.helper_functions import format_time
from my_helper.sensor_convert import get_moisture_level
```

注意，在第一行我们使用一个特殊常量来设置库的名称。下一个常量限制了 `*`（`all`）选项导入的内容。由于它列出了所有方法，这只是一个练习，但这是一个好习惯，尤其是如果您的库和模块包含许多您不希望其他人使用的内部函数。最后两行显示了用于从模块导入函数的导入语句，使它们对任何导入库的人可用。以下是一个简短的示例，说明如何做到这一点，以及如何使用别名。在这里，我们使用 `myh` 作为 `my_helper` 的别名：

```
>>> import my_helper as myh
>>> myh.get_moisture_level(375)
'ok'
>>> myh.get_moisture_level(35)
'dry'
>>> myh.get_moisture_level(535)
'wet'
```

如果您想知道，帮助函数也适用于这个自定义库！

```
>>> help(myh)
object  is of type module
__path__ -- my_helper
get_moisture_level -- 
__name__ -- Chuck 的 Python 辅助库
__file__ -- my_helper/__init__.py
format_time -- 
helper_functions -- 
__all__ -- ['format_time', 'get_moisture_level']
sensor_convert -- 
```

一旦您开始尝试使用 MicroPython 并完成几个项目，您可能会开始积累一些您不时重用的函数。这些是放入库中的完美候选者。如果函数不是更大类或对象的一部分，那么这完全没问题。只要您将它们组织成类似功能的模块，您可能不需要担心将它们做成类。另一方面，如果涉及数据或函数集在数据集上工作，您应该考虑将这些函数集做成类，以便更容易使用和编写更好的代码。

### 低级库

虽然 MicroPython 固件在最基本的功能上对所有支持的通用 Python 语言和许多内置函数都是相同的，但 MicroPython 固件中的某些库在不同板之间有一些细微的差异。

在某些情况下，某些板上的库或类比其他板上的更多，或者类组织方式不同，但大多数以某种形式实现了相同的核心库。在低级硬件抽象层，这并不一定成立。这是因为一个板厂商可能实现与其他厂商不同的硬件。在某些情况下，板上有其他板没有的功能。例如，一些板支持网络，但 Pico（目前）不支持。为了简洁起见，我们将探索 Pico 的特定板库。

提示

您可以在其他板的低级库支持差异中看到[`docs.micropython.org/en/latest/library/index.html`](https://docs.micropython.org/en/latest/library/index.html)，点击其他板列出的链接，如 pyboard、ESP8266 和 WiPy。Pico 库在[`docs.micropython.org/en/latest/library/rp2.html`](https://docs.micropython.org/en/latest/library/rp2.html)的 RP2040 部分列出。

Pico 的低级库（也称为 RP2040 特定库）封装在一个名为`rp2`的单个库中。此库包含执行可编程输入/输出任务（PIO）、直接访问文件系统（闪存驱动器）或与状态机一起工作的类和函数。类的定义如下：

*   `Flash`：内置闪存存储

*   `PIO`：高级 PIO

*   `StateMachine`：支持 RP2040 的可编程 I/O 接口

`PIO`和`StateMachine`类提供了添加额外接口或协议的能力，例如额外的串行通信支持。这不太可能是大多数 Pico 项目所需的功能，但如果有需要，它就在那里。您可以使用这些类创建自己的自定义低级硬件访问机制。例如，如果您有一个需要特定时序来读取数据比现有硬件和软件库支持更快或需要特定命令或响应序列的传感器，您可以使用这些类来使用软件来形成硬件接口。这些特殊的代码段在特殊的处理核心中加载和运行，允许最多运行八个进程。您可以在 RP2040 数据表手册的第 3 章中找到使用 PIO 的完整指南([`datasheets.raspberrypi.org/rp2040/rp2040-datasheet.pdf`](https://datasheets.raspberrypi.org/rp2040/rp2040-datasheet.pdf))。

同样，`Flash`类提供了直接与闪存文件系统一起工作的能力。如果您想进行一些低级数据存储，这可能很有用，但通常建议您使用现有的高级 MicroPython 库来读取和写入文件。

如果您想更详细地探索这些类，或者您想了解更多关于 PIO 支持的信息，您可以在[`github.com/raspberrypi/pico-micropython-examples/tree/master/pio`](https://github.com/raspberrypi/pico-micropython-examples/tree/master/pio)找到示例代码。

## 与低级硬件一起工作

与低级硬件（有些人可能只是说“硬件”或“设备”）一起工作是 MicroPython 使用中所有动作和重点（以及相对难度）的地方。MicroPython 和分线板供应商已经为我们做了很好的工作，但在解释方面还有改进的空间。

也就是说，在线文档在提供使用低级硬件的示例方面有点简略。这部分原因是示例通常需要额外的、特定的硬件和软件。例如，要使用 I2C 接口，您需要一个具有 I2C 功能的分线板以及一个软件库（或驱动程序）来“与板通信”。因此，在线示例只提供了最基本示例和解释。

除了板载传感器外，大多数低级通信将通过 I2C、单线、模拟或数字引脚，或使用 SPI 接口进行。I2C 和 SPI 接口是您可能会遇到最多困难与硬件一起工作的接口。这是因为您使用的每个设备（分线板）都需要一个非常特定的协议。也就是说，设备可能需要特殊的序列来触发传感器或与其他分线板不同的设备功能。因此，与 I2C 或 SPI（以及一些其他）类型设备一起工作可能是一个挑战，以弄清楚如何“与它们通信”。

### 驱动程序和库的拯救！

幸运的是，有少数人正在制作类和函数集来帮助我们与这些设备一起工作。这些被称为库，更常见的是驱动程序，它们以一个或多个代码模块的形式出现，您可以下载、复制到您的板上，并将功能导入到您的程序中。驱动程序的开发者已经为您做了所有繁重的工作，使得使用设备变得非常容易。

因此，对于大多数刚开始使用 MicroPython 并希望与某些传感器、设备、分线板等一起工作的用户，您应该将您计划使用的限制在那些您可以找到与之兼容的驱动程序的范围之内。那么，您如何找到设备的驱动程序呢？有几个地方可以寻找。

首先，您应该查看 MicroPython 的论坛和文档。在这种情况下，不要仅限于那些迎合您选择的板的论坛。相反，查看所有论坛！您很可能会找到一个只需要进行少量修改即可适应的库。大多数库都可以在下载并复制到板上后，几乎不需要任何努力或甚至不需要任何努力即可使用。

以下列出了您在寻找驱动程序时应经常访问的顶级论坛和文档：

*   `MicroPython 论坛`：[`forum.micropython.org/`](https://forum.micropython.org/)

*   `MicroPython 文档`：[`docs.micropython.org/en/latest/`](https://docs.micropython.org/en/latest/)

*   `Adafruit 学习`：[`learn.adafruit.com/`](https://learn.adafruit.com/)

*   `Pico 文档`：[`www.raspberrypi.org/documentation/rp2040/getting-started/`](http://www.raspberrypi.org/documentation/rp2040/getting-started/)

还有许多您可以下载和离线阅读的文档。以下是一些重要的 Pico 文档：

*   `Pico 数据表`：[`datasheets.raspberrypi.org/pico/pico-datasheet.pdf`](https://datasheets.raspberrypi.org/pico/pico-datasheet.pdf)

*   `RP2040 数据表`：[`datasheets.raspberrypi.org/rp2040/rp2040-datasheet.pdf`](https://datasheets.raspberrypi.org/rp2040/rp2040-datasheet.pdf)

*   `硬件设计指南`：[`datasheets.raspberrypi.org/rp2040/hardware-design-with-rp2040.pdf`](https://datasheets.raspberrypi.org/rp2040/hardware-design-with-rp2040.pdf)

*   `Pico MicroPython 手册`：[`datasheets.raspberrypi.org/pico/raspberry-pi-pico-python-sdk.pdf`](https://datasheets.raspberrypi.org/pico/raspberry-pi-pico-python-sdk.pdf)

其次，使用您喜欢的互联网搜索引擎并搜索硬件的示例。在您的搜索中使用硬件设备的名称和“MicroPython”。如果设备是新的，您可能不会在搜索词中找到任何结果。务必探索其他搜索词。

一旦找到驱动程序，乐趣就开始了！您应该下载驱动程序并将其复制到您的板上进行测试。务必遵循驱动程序中提供的示例，以避免以意想不到的方式使用驱动程序。

这让人想起了一个您在决定是否要使用驱动程序时应该考虑的重要事项。如果驱动程序有良好的文档和示例——特别是如果示例是为 Pico 编写的——您应该感到安全使用它。然而，如果驱动程序没有文档，或者没有或几乎没有示例代码，或者是为特定板编写的，您可能不想使用它。它很可能是不完整的、过时的、正在进行的工程，或者只是编写得不好。并非所有分享的人都能很好地分享和沟通。

随着我们在这本书中的示例项目中进行工作，我们将看到几个库的示例。正如您将看到的，它们并不像下载和使用那样简单。

我们接下来需要的一项技能是理解分线板及其使用方法。让我们看看如何使用 I2C 和 SPI 协议与分线板通信。

## 使用分线板

分线板是爱好者和爱好者在创建 MicroPython（或任何基于微控制器的）物联网解决方案时将使用的关键元素之一。这是因为分线板是包含支持功能所需所有组件的小型电路板，例如传感器、网络接口，甚至显示器。分线板还支持需要仅少量布线的几种通信协议，这使得它们非常容易使用。一般来说，它们可以节省开发者大量时间，试图弄清楚如何设计电路来支持传感器或芯片。

处理分线板有两种方法：找到您可以使用或构建自己的驱动程序。对于 MicroPython 和 I2C 或 SPI 的新手来说，不建议构建自己的驱动程序。花时间搜索您可以使用（或修改）的驱动程序比尝试自己编写要容易得多。这是因为您必须能够获取、阅读和理解分线板如何通信（理解其协议）。每个板都将根据支持的传感器或设备以不同的方式通信。也就是说，BMP180 传感器的驱动程序看起来或工作方式可能不会与 BME280 传感器的驱动程序相同。在定位和使用驱动程序时，您必须非常具体。

搜索驱动程序可能是一项繁琐的任务，需要一些耐心，也许需要在论坛上使用不同的搜索词进行多次搜索，例如“`micropython BME280`”。一旦找到驱动程序，您可以通过查看包含的示例快速判断它是否是一个可行的选项。如前所述，如果没有示例或示例与您在这本书或在线文档中看到的内容不相似，请不要使用它。

让我们看看两个分线板的示例：一个使用 I2C 协议，另一个使用 SPI 协议。我们将遵循本书中使用的解释示例的模式，介绍项目、展示所需组件、向您展示如何设置硬件（连接一切）、编写代码，最后执行它。

### 互连集成电路 (I2C)

I2C 协议可能是您在分线板上找到的最常见的协议。我们在前面的章节中遇到了这个术语几次，因此我们知道它是一种通信协议。那么，它是什么？

#### 什么是 I2C？

I2C 是一种使用两根线（加上电源和地）从电路（或设备）读取数据的快速数字协议。该协议旨在允许使用单个主设备（MicroPython 板）使用多个从设备（奴隶）。因此，每个 I2C 分线板都将有自己的地址或身份，您将在驱动程序中使用它来连接和与设备通信。

提示

查看[`learn.sparkfun.com/tutorials/i2c`](https://learn.sparkfun.com/tutorials/i2c)以深入了解 I2C。

#### 概述

让我们看看如何使用 I2C 分线板的一个例子。在这个例子中，我们想使用 Adafruit 的 RGB 传感器（[`www.adafruit.com/product/1334`](http://www.adafruit.com/product/1334)）来读取物体的颜色。是的，你可以让你的 Pico 看到颜色！

代码将展示从传感器读取的四个值。我们将看到红、绿、蓝光谱的值以及清晰光值的值。红、绿、蓝值的组合定义了颜色。你可以使用来自多个网站（如[`www.rapidtables.com/web/color/RGB_Color.html`](http://www.rapidtables.com/web/color/RGB_Color.html)）的颜色选择器控件来显示颜色。这个 RGB 传感器可能无法提供 100% 的颜色匹配，但你可能会惊讶于它区分颜色有多好。让我们开始吧。

#### 必要组件

如果你没有或不想购买 Adafruit RGB 传感器分线板（尽管它并不贵），请不要担心。这个例子提供了一个使用 I2C 分线板的教程。我们将在本书后面的示例项目中使用另一个 I2C 分线板。图 4-3 展示了 Adafruit RGB 传感器。请注意，这个传感器没有焊接引脚，所以你需要在将其与 Pico 一起使用之前在分线板上焊接一个引脚。

![](img/514495_1_En_4_Fig3_HTML.jpg)

图 4-3

Adafruit RGB 传感器（由 adafruit.com 提供）

#### 设置硬件

由于我们只需要电源、地、SCL 和 SDA 连接，所以连接分线板也非常简单。SCL 是时钟信号，SDA 是数据信号。这些引脚在 Pico（或文档）上以及分线板上都有标签。当你连接分线板时，确保电源要求匹配。也就是说，一些分线板可以接受 5V，但许多分线板限制在 3 或 3.3V。如果有任何疑问，请检查供应商的网站。

我们只需要连接 3V、地、SDA、SCL 和 LED 引脚。LED 引脚用于打开分线板上的明亮 LED，以表示它已准备好读取。我们将保持它开启十秒钟，以便有时间读取颜色值并显示它。然后我们将等待另外五秒钟进行下一次读取。

但要使这正常工作，我们需要将分线板连接到 Pico。如果你订购了带有引脚的 Pico 或者在 Pico 上焊接了自己的引脚，我们可以使用所谓的面包板来容纳 Pico，并使用称为跳线（jumper wires）的线将 Pico GPIO 引脚连接到分线板上的引脚。

注意

我们将在下一章中更详细地讨论面包板及其使用。

一旦你将 Pico 放在面包板上，你可以使用（5）根公对母跳线将其连接到分线板。图 4-4 展示了你需要进行的连接。

![](img/514495_1_En_4_Fig4_HTML.jpg)

图 4-4

连接 RGB 传感器

我们将使用的连接如表 4-4 所示，其中第一列到第三列显示了 Pico 的引脚，描述、物理引脚和 GPIO 号码，最后一列显示了分线板上的引脚。记住，物理引脚从 USB 连接器的左侧开始编号为 1-20，从底部开始编号为 21-40。

表 4-4

RGB 传感器的连接

| Pico | 物理引脚 | GPIO 号码 | RGB 传感器 |
| --- | --- | --- | --- |
| 功能 | 引脚标签 |
| --- | --- |
| OUT | 20 | GP15 | LED |
| I2C SDA | 11 | GP8 | SDA |
| I2C SCL | 12 | GP9 | SCL |
| 3V3 | 37 | N/A | 3V3 |
| GND | 38 | N/A | GND |

#### 编写代码

一旦硬件连接好，将其放在一边。在我们可以进一步实验之前，我们需要下载驱动程序并将其复制到板上。你可以在 GitHub 上找到驱动程序的下载链接：[`https://github.com/adafruit/micropython-adafruit-tcs34725`](https://github.com/adafruit/micropython-adafruit-tcs34725)。这是一个完全工作、经过测试的驱动程序，展示了如何轻松使用 I2C 分线板。

注意

这个库已被 Adafruit 放弃，以专注于他们版本的 MicroPython，即 CircuitPython。但不要担心，这个库仍然工作得很好。我们只是不太可能看到代码的任何更新。

那么，我们如何找到 I2C 分线板的地址呢？回想一下，I2C 总线要求每个设备都有一个唯一的地址。I2C 固件使用这个地址来知道它与哪个设备通信，而设备本身也只会识别针对该特定地址的消息。

我们可以查看文档，或者我们可以检查库的代码。如果你打开你下载的库，你可以阅读它，并在初始化代码（或构造函数）中查找库使用的地址。在这种情况下，我们发现库中的地址是 `0x29`，如下所示，但既然地址是一个参数，你可以覆盖它，如果你有另一个地址不同的相同 RGB 传感器的分线板，这意味着你可以使用多个 RGB 传感器与相同的驱动程序！

```


```python
class TCS34725:
    def __init__(self, i2c, address=0x29):
```

要下载驱动程序，你首先导航到[`https://github.com/adafruit/micropython-adafruit-tcs34725`](https://github.com/adafruit/micropython-adafruit-tcs34725)，然后点击 *Download* 按钮，然后点击 *Download Zip* 按钮。一旦文件下载完成，解压它。在生成的文件夹中，你应该会找到一个名为 `tcs34725.py` 的文件。这是驱动程序代码模块。准备好后，将模块复制到你的 Pico 并将其放置在根文件夹中（与示例代码相同的文件夹）。

现在驱动程序已复制到我们的板上，我们可以编写代码。在这个例子中，我们将设置与分线板的 I2C 连接，并运行一个循环来从传感器读取值。听起来很简单，但其中有一些技巧。我们将省略对代码的详细讨论，而是提供一些关键方面，让你自己阅读代码以了解它是如何工作的。

关键组件是设置 I2C、传感器、控制 LED 的引脚和从传感器读取。板上的 LED 可以通过设置引脚为高（开启）或低（关闭）来打开和关闭。首先，I2C 代码如下。在这里，我们初始化一个对象，然后调用 `init()` 函数，将总线设置为主模式。`scan()` 函数返回总线上找到的地址列表。然后我们可以打印出设备地址。注意，我们定义了 SDA 和 SCL I2C 操作的引脚。

**提示**

如果你看到一个空集合显示，你的 I2C 连接不正确。检查它并再次尝试代码。
