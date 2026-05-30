# 类将在下一章中介绍。

```python
def code_layout():
    """缩进

    下载于 WoweBook.Com

    第 8 章 ■ 可执行文件、组织与 Web 上的 Python

    每个缩进级别使用 4 个空格

    切勿混用制表符和空格

    实际上，只用空格即可。

    """
    line_length = "将所有行限制在最多 79 个字符，对于大段文本，建议使用 72 个字符。你可以使用 () [] 和 {} 内的隐式行延续或反斜杠 \ 来换行长文本。"

    # 当代码更改时，始终更新注释，
    # 删除旧的、不相关的注释。
    # 注释应为完整的语法陈述。

    ###
    ## 代码存根或开发说明
    ## 在程序发布前应删除。

## 此函数不执行任何操作。（注：……或许有一天这里会有一个 def 函数。
###
return

def naming_conventions(functions = "lower case with underscores"):
    """变量命名

    选择人们可能猜到的名称，完整的单词很好，但不要太长。使用单数名称描述单个事物，使用复数名称描述集合。单个字母仅适用于临时变量。

    """
    variable_names = "lower case with underscores"
    a, b, c = 0, 1, 2
    int_variables = [a, b, c]
    x, y ,z = 0.5, 1.65, 2.42
    float_variables = [x, y, z]
    result = [i + j for i in int_variables for j in float_variables]
    if result is not None:
        return result

def main_func():
    """文档字符串：标题本身应具有意义。

    函数的文档字符串应：
    总结函数的行为；
    下载于 WoweBook.Com
    第 8 章 ■ 可执行文件、组织与 Python 在 Web 上的应用
    记录其参数；
    返回值；
    副作用；
    引发的异常；
    以及函数何时可以及不可以被调用的限制。
    如果可选参数和关键字是接口的一部分，也应加以解释。

    """
    result = naming_conventions()
    return result

if __name__ == '__main__':
    results = main_func()
    print("\n 风格得分：")
    for result in reversed(sorted(results)):
        print('\t', result)
    print()
```

你可能会从双下划线的使用中猜到有魔法在发生。如果程序是直接运行的，而不是作为模块导入的，那么魔法变量`__name__`将包含值`'__main__'`。在这种情况下，会调用`main_func()`并输出结果。如果脚本是作为模块导入的，那么实际上没有任何代码会直接可用，但如果函数被声明为公开的，则所有函数都对调用过程可用。

```python
>>> import style_guide
>>> help(style_guide)
```

如果你确实想要程序的输出，你必须显式调用`style_guide`的`main_func()`。

```python
>>> style_guide.main_func()
[0.5, 1.6499999999999999, 2.4199999999999999, 1.5, 2.6499999999999999, 3.4199999999999999, 2.5, 3.6499999999999999, 4.4199999999999999]
```

你会注意到，用空行分隔函数定义是标准做法，对于类及其方法也是如此，你将在下一章中看到。使用额外的空行来将相关函数和代码的逻辑部分分组在一起是可以接受的。

你应该避免在括号内、逗号、冒号和分号前以及表达式内部立即放置额外的空白字符——主要的例外是，你*应该*在运算符两侧各加一个空格。你还应尽量避免双重和三重嵌套循环；尝试将嵌套块重构为函数以减少缩进量。

下载于 WoweBook.Com

第 8 章 ■ 可执行文件、组织与 Python 在 Web 上的应用

## 导入模块

模块通过`import`语句导入，可以在交互式命令行中或脚本开头进行。例如，`import foo_module`。

```python
>>> import sys
```

这将从名为`sys`的模块中导入所有内容。`sys`模块包含一些非常有用的动态对象：

- `sys.argv`：命令行参数列表，`argv[0]`包含脚本本身的路径
- `sys.stdin`：标准输入文件对象，由`input()`使用
- `sys.stdout`：标准输出文件对象，由`print()`使用
- `sys.stderr`：用于错误消息的标准错误对象

这些对象允许你通过命令行参数（如`sys.argv`）或通过`sys.stdin`管道传入数据。我稍后会向你展示如何操作。

模块的对象、函数和属性通常使用点号表示法访问，因此你可以编写`module.object`来在你的脚本中使用模块中的对象。例如，如果你想从`stdin`读取数据，你可以编写`sys.stdin.read()`，它会在模块`sys`中类似文件的对象`stdin`上调用`read()`方法。

`import`语句还可以采用其他几种形式。第一种是：

```python
>>> from sys import argv
```

这将只导入`argv`对象，因此现在可以在不写模块名称和点号的情况下访问它，如下所示：

```python
>>> argv
['']
```

列表为空，因为我是在命令行中查看它。

正如我所提到的，`import`语句提供了一种替代版本，以防导入类似内容会与你已在脚本中使用的名称发生冲突。

```python
>>> from sys import argv as arguments
>>> arguments
['']
```

这为你将函数和对象导入程序提供了很多选择。

Python 拥有大量可以从模块导入的专业化和扩展功能，这些模块由其他程序员预先编写并测试过。你已经看到过`re`和`time`模块的实际应用，并且已经导入过自己的脚本以查看其`help()`输出。在第 11 章中，我将向你概述一些最常用的模块。清单 8-2 展示了一个如何使用命令行参数以及如何从`stdin`读取信息并写入`stdout`的简单示例。

下载于 WoweBook.Com

第 8 章 ■ 可执行文件、组织与 Python 在 Web 上的应用

***清单 8-2.** `sysargs.py`*

```python
#! /usr/bin/env python
```