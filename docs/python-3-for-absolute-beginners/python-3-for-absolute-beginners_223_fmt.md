# -*- coding: UTF8 -*-

"""使用命令行参数

此脚本可以接收命令行参数

以及来自标准输入的数据。

任何命令的输出都可以通过管道符 `|` 输入到该脚本中。

```
$ echo "Foo" | ./sysargs.py bar baz
```

日期戳：

2008-11-12

命令行参数：

0 ./sysargs.py

1 bar

2 baz

标准输入：

Foo

"""

import sys

import time

now = time.strftime("%Y-%m-%d") # time 函数返回系统时间、日期等

def get_args():

result = ['\t'.join([str(i), str(arg)]) for i, arg in enumerate(sys.argv)]

return result

def get_input():

result = sys.stdin.read()

return result

def output(args, data):

arguments = "\n".join(args)

output_string = '\n'.join(["Datestamp: ", now,

"\nCommand-line arguments: ", arguments, "\nStdin: ",data]) sys.stdout.write(output_string)

return

if __name__ == '__main__':

Download at WoweBook.Com

第 8 章 ■ 可执行文件、组织与 Python 在 Web 上的应用

arguments = get_args()

data = get_input()

output(arguments, data)

在清单 8-2 中，第一个函数 `get_args()` 对 `sys.argv` 执行列表推导式。第二个函数 `get_input()` 从标准输入读取数据。它们的结果被 `output()` 函数整合并以美观的格式打印出来。清单 8-2 的功能与最初的 `hello_world.py` 基本相同，但这次使用了 `sys` 模块进行输入输出，而不是内置的 `input()` 和 `print()` 函数。

■ **提示** 有些模块的文档比其他模块更完善。你可以使用 `dir(object)` 或 `help(object)` 快速了解任何 Python 对象的可用方法和属性。

## 使用 `exec()` 和 `eval()`

既然我们谈到了动态应用，我想介绍两个相当有用但危险的內建函数：`exec(string)` 和 `eval(string)`。

`exec()` 函数在 Python 2.x 中是一个关键字和语句，但现在是一个函数。它允许你将任意字符串当作 Python 语句来执行。与 `print` 类似，`exec` 语句在 Python 3 中已被替换为 `exec()` 函数。

```
>>> list_numbers=[1,2,3,4]
>>>exec("for number in list_numbers: print(number)")
```

如果你在交互式提示符中输入上述代码，你会发现实际上是在 `exec()` 函数内部执行了一个命令字符串：你创建了一个列表，然后仅通过一个 `for` 循环遍历了列表中的项。`exec()` 函数是一个强大的特性，但应谨慎使用。

你绝对不应该做的事情之一是将 `exec()` 应用于 `input()` 函数的结果，或者允许用户直接访问此函数或程序的主命名空间。`exec()` 函数允许你动态构建代码字符串，因此你永远无法完全确定最终字符串会包含什么内容；这取决于代码字符串的组成部分来自何处。例如，如果输入字符串是由用户在运行时构建的，那么如果用户输入了无法运行或违反安全措施的代码，就可能出现问题。以下是前述代码的一个变体：

```
>>> list_numbers=[1,2,3,4]
>>>mycode="for number in list_numbers: print(number)"
>>>exec(mycode)
```

在这个例子中，我们只是创建了一个要执行的文本字符串。当然，它可以通过输入语句动态创建——但请先考虑安全问题！

使用 `eval()` 同样简单，它允许你评估一个语句。请看以下示例：172

Download at WoweBook.Com

第 8 章 ■ 可执行文件、组织与 Python 在 Web 上的应用

```
>>>t=3
>>>result=eval("t > 5") # 3 不大于 5
>>>print (result)
```

注意，我们正在评估一个代码字符串，即 `"t > 5"`，结果自然是 `False`。

这两个函数都提供了另一种做出选择和控制程序执行流程的可能性。这种方法是一个值得简要探索的有趣途径，在你进入下一章构建自己的类之前可能会有些用处。

■ **警告** 使用 `exec()` 和 `eval()` 会带来全新的安全风险。请务必严格控制发送给这两个函数的任何字符串的内容。

## 将 Python 部署到 Web 上

如果你运行自己的网站或有权访问服务器，你可能会对使用 Python 运行基于 Web 的服务感兴趣。你需要 FTP 访问权限才能尝试此示例。

■ **提示** 如果你运行的是 Linux 并拥有 root 权限（或者你运行的是支持 Apache 的其他操作系统），你可以安装 Apache 并将其配置为运行你自己的私有本地服务器，用作 Web 测试区域。请参考官方 Apache 文档，了解如何设置以运行 Python **通用网关接口（CGI）** 脚本。

判断服务器是否支持 Python 的最简单方法是上传一个 Python 脚本到你的 `cgi` 目录，看看它是否能运行。在网站根目录（如图 8-2 所示）中，你可能有一个 `html` 文件夹，其中存放着网站页面，以及一个可能仍然为空的 `cgi` 文件夹。如果目录结构不那么明显，你需要向托管服务提供商询问 `cgi` 目录的位置。

Download at WoweBook.Com

![](img/index-188_1.png)

第 8 章 ■ 可执行文件、组织与 Python 在 Web 上的应用

***图 8-2.** 网站根文件夹*

将清单 8-3 复制到一个文本文件中，并保存为 `hello.cgi`。将此文件上传到网站的 `cgi` 目录。确保网站上的 `hello.cgi` 副本具有正确的权限设置，正如我在 `myscript.py` 示例中所示。所有用户可能都需要能够读取和执行该文件，但只有你应该能够写入。可能可以进一步限制权限，因为 Web 服务器通常有一个用于运行程序的虚拟用户。你需要独立检查所有这些细节，因为它们会因情况而异。

***清单 8-3.** hello.cgi*

```
#! /usr/bin/env python
```