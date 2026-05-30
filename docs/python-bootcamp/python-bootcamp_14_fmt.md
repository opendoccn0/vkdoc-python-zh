# 7. 函数与模块

本章涵盖用户自定义函数、lambda 函数和模块。使用它们，你可以更好地组织代码。

## 函数概述

你可以将函数视为执行特定任务的逻辑语句集合。使用函数，你可以将代码划分为可管理的模块，这有助于优化和复用代码。当你在别人的代码中看到函数用法时，你会注意到以下几点：

*   他们定义函数来描述某种行为。

*   他们单次或多次调用该函数。

### 特点

普通函数有名称和主体。在进一步讨论函数之前，先说明以下几点：

**函数定义以** `def` **关键字开头**。然后，输入函数名及参数（如果有）。最后，`def` 语句以冒号结尾。下面是一个简单的函数示例：

```python
def print_hello():
    print("Hello")
```

你可以使用以下代码调用此函数：`print_hello()`。一旦调用此函数，它将输出 `Hello`。稍后你将看到完整的演示。

**函数体中的语句需要缩进。** 这种格式用于表明所有这些语句都属于该函数。

要点提示

如果你使用 PyCharm IDE，按下回车键换行时会自动缩进。不过，缩进多少个空格由你自己决定。例如，你可以使用制表符或空格，但不应混用两者。

之前你看到的函数不接受任何参数。然而，**一个函数可以有零个、一个或多个参数**。例如，考虑以下名为 `print_details` 的函数，它接受两个参数——第一个是 `name`，第二个是 `age`：

```python
def print_details(name, age):
    print(f"Hello {name}! How are you?")
    print(f"You are now {age}.")
```

要调用此函数，你可以使用以下代码行：

```python
print_details("Bob", 20)
```

执行此代码后，你将看到以下输出：

```
Hello Bob! How are you?
You are now 20.
```

**你可以为函数添加文档**。函数文档有助于他人理解函数的功能。你也可以使用 `print_details.__doc__` 打印此文档。注意这里使用了双下划线。为了理解这一点，让我为之前的函数添加一些文档，如下所示：

```python
def print_details(name, age):
    """
    This function takes two parameters.
    You can supply the name and age of the user
    in this function.
    """
    print(f"Hello {name}! How are you?")
    print(f"You are now {age}.")
```

现在，如果你愿意，可以使用以下代码行打印此文档：`print(print_details.__doc__)`。

#### 演示 7.1

请仔细阅读以下演示。它包含了我迄今为止讨论的所有函数及相关代码：

```python
# 以下函数不接受任何参数
def print_hello():
    print("Hello")

# 以下函数有两个参数。
def print_details(name, age):
    """
    This function takes two parameters.
    You can supply the name and age of the user
    in this function.
    """
    print(f"Hello {name}! How are you?")
    print(f"You are now {age}.")

print("调用无参数函数。")
print_hello()
print("现在，调用有两个参数的函数。")
print_details("Bob", 20)
```

#### 输出

以下是输出结果：

```
Calling the function that has no parameter.
Hello
Now, calling the function that has two parameters.
Hello Bob! How are you?
You are now 20.
```

#### 分析

请注意，当我调用 `print_details("Bob", 20)` 时，我在函数调用中传递了两个参数。第一个是字符串，第二个是数字。这表明函数可以有多个不同类型的参数。

**你可以重复调用函数，并且可以改变参数。** 在演示 7.1 中，你看到了以下代码行：

```python
print_details("Bob", 20)
```

你可以根据需要重复该行任意多次。你也可以改变函数的参数。因此，以下代码段

```python
def print_details(name, age):
    """
    This function takes two parameters.
    You can supply the name and age of the user
    in this function.
    """
    print(f"Hello {name}! How are you?")
    print(f"You are now {age}.")

print_details("Bob", 20)
# 你可以重复调用函数。
print_details("Bob", 20)
# 你可以改变函数的参数
print_details("Sam", 35)
```

可以产生以下输出：

```
Hello Bob! How are you?
You are now 20.
Hello Bob! How are you?
You are now 20.
Hello Sam! How are you?
You are now 35.
```

#### 问答环节

**Q7.1 你使用了参数和实参这两个词。它们有区别吗？**

开发者经常互换使用实参和参数这两个词。然而，专业程序员对此非常讲究。函数定义中的变量被称为函数的参数。例如，当你看到以下函数定义

```python
def print_details(name, age):
    # 一些代码
```

`name` 和 `age` 被称为 `print_details` 函数的参数（或**形式参数**）。但是，当你使用代码 `print_details("Bob", 20)` 调用函数时，我们说 `"Bob"` 和 `20` 是你传递给该函数的实参。类似地，在 `print_details("Sam", 30)` 这一行中，`"Sam"` 和 `30` 是实参。许多开发者也将它们称为**实际参数**。

你可以说我们将实参传递给函数。这些值被赋值给函数参数。不过，我之前提到过，有些程序员并不太强调这些术语的区别。因此他们会互换使用这些术语。

## 关于函数实参的讨论

你现在已经熟悉了函数实参和参数。这对于理解接下来的部分至关重要。现在让我们更深入地探讨函数实参。

### 位置实参

在前面的代码段中，如果你不写 `print_details("Bob", 20)`，而是写

```python
print_details(20, "Bob") # 意外结果
```

你将得到以下输出：

```
Hello 20! How are you?
You are now Bob
```

哦……不！这怎么可能？是的，你猜对了。你需要按正确的顺序传递实参。例如，在这个例子中，`20` 被赋值给了 `name` 参数（因为它在函数定义中处于第一个位置），而 `"Bob"` 被赋值给了 `age` 参数（在函数定义中处于第二个位置）。除非你另有指定，否则默认情况下，Python 期望你按照函数定义中参数定义的顺序传递实参。当值以这种方式匹配时，我们就说你使用的是**位置实参**。

### 关键字实参

让我们以不同的方式调用函数。这次，我使用以下代码行：

```python
print_details(age=20, name="Bob") # 预期结果
print_details(name="Bob", age=20) # 同样是预期结果
```

如注释中所述，在这两种情况下，你都会得到预期的结果。执行代码时可以验证结果。例如，在前面的演示中，执行以下两行代码。你将看到以下输出：

```
Hello Bob! How are you?
You are now 20
Hello Bob! How are you?
You are now 20
```

所以我们现在看到的是，当你以这种名称-值对的形式传递实参时，你总是会得到预期的结果。在编程中，这些被称为**关键字实参**。

### 使用默认值

除了为每个参数提供值之外，你还可以向它们传递一些默认值。为了演示，让我们将之前的函数定义修改如下：

```python
# 在函数中使用默认值
def print_details(name="Sam", age=35):
    """
    该函数接受两个参数。
    你可以在此函数中提供用户的姓名和年龄。
    默认情况下，姓名为'Sam'，年龄为 35。
    """
    print(f"你好 {name}! 你怎么样？")
    print(f"你现在{age}岁了。")
```

请注意更新后的函数中出现了 `(name="Sam",age="35")`。你可以看到，我还在函数文档中添加了以下一行：

```
默认情况下，姓名为'Sam'，年龄为 35。
```

你知道这是一个文档注释，它是**可选的**。但修改后的函数定义告诉我们，从现在开始，你可以带参数或不带参数地调用该函数。这是因为你已经为所有这些参数提供了默认值。

#### 演示 7.2

让我们通过执行以下程序来验证理解（为了便于理解，我保留了辅助注释）：

```
# 在函数中使用默认值
def print_details(name="Sam",age=35):
"""
该函数接受两个参数。
你可以在此函数中提供用户的姓名和年龄。
默认情况下，姓名为'Sam'，年龄为 35。
"""
print(f"你好 {name}! 你怎么样？")
print(f"你现在{age}岁了。")
print_details()  # 将使用两个默认值
print_details(name="Jack")  # 将使用 age=35 作为默认值
print_details(age=45)  # 将使用 name="Sam" 作为默认值
# 以下行中不会考虑任何默认值
print_details("Bob", 20)
```

#### 输出

执行程序后，你将看到以下输出：

```
你好 Sam! 你怎么样？
你现在 35 岁了。
你好 Jack! 你怎么样？
你现在 35 岁了。
你好 Sam! 你怎么样？
你现在 45 岁了。
你好 Bob! 你怎么样？
你现在 20 岁了。
```

#### 警告

在 Python 中，没有默认值的函数参数不能跟在有默认值的函数参数后面。举例来说，如果你编写如下代码：

```
def print_details(name="Sam",age): # 错误
# 函数体
```

你将看到以下错误：

```
def print_details(name="Sam",age):
^^^
SyntaxError: 没有默认值的参数跟在有默认值的参数后面
```

要解决此错误，你需要在函数定义中调整它们的位置。例如，以下代码段显示了正确的顺序：

```
def print_details(age, name="Sam"): # 正确
# 函数体
```

#### 问答环节

**问 7.2 在函数中使用默认值有哪些好处？**

以下是一些典型的好处：

*   有时，你可能不想在函数调用中传递所有值，这样可以少打一些字。

*   你可能会发现，在某些特定的函数调用中，某个参数不会发生变化。

*   当函数执行时，你不确定要传递什么。

### 可变参数

到目前为止，你已经见过不返回任何值的函数。然而，大多数情况下，你会使用返回值的函数。例如，如果你执行以下代码：

```
def calculate_sum(x, y):
return x + y
total = calculate_sum(12, 15)
print(f"12 和 15 的和是: {total}")
```

你将看到以下输出：

```
12 和 15 的和是: 27
```

你可以看到 `calculate_sum` 函数毫无问题地计算了两个数的和。但是，如果你尝试计算三个数的和，如下所示：

```
total = calculate_sum(12, 15, 25) # 错误
```

你将看到如下错误信息：

```
TypeError: calculate_sum() 接受 2 个位置参数，但给出了 3 个
```

这个错误不言自明：该函数只能处理两个有效参数。在这种情况下，值得注意的是，你可以向函数提供可变数量的参数。然而，**在这种情况下，你需要通过在参数前加一个星号来表明你的意图**。让我们看看下面的演示。

#### 演示 7.3

下面的演示使用了一个名为 `repeat_sum` 的函数，该函数接受可变数量的参数：

```
def repeat_sum(*args):
current_total=0
for num in args:
current_total=current_total+num
return current_total
total = repeat_sum(12, 15)
print(f"12 和 15 的和是: {total}")
total = repeat_sum(20.5, 37,100)
print(f"20.5、37 和 100 的和是: {total}")
```

#### 输出

以下是输出：

```
12 和 15 的和是: 27
20.5、37 和 100 的和是: 157.5
```

#### 分析

这个程序展示了一些典型特征。让我们来看看：

首先，你可以看到我使用了 `repeat_sum` 来计算 `12` 和 `15` 的和。使用同一个函数，我计算了 `20.5`、`37` 和 `100` 的总和。你可以看到我不需要重复编写编程逻辑。**这个程序也演示了使用函数进行代码复用的概念。**

接下来，请关注以下几行：

```
total = repeat_sum(12, 15)
print(f"12 和 15 的和是: {total}")
```

这段代码表明，`repeat_sum` 函数将两个数字作为参数，将它们相加，并将结果存储到另一个名为 `total` 的变量中。随后，我显示了 `total` 变量中的值。**它描述了一个事实：当你使用函数时，不需要立即打印结果。相反，你可以将从函数返回的值存储到另一个变量中**。这个值被称为函数的**返回值**。

#### 问答环节

**问 7.3 一个函数可以返回多个值吗？**

你经常看到函数只返回一个值。然而，通过巧妙的编程，你也可以从一个函数中返回多个值。让我们看看下面的演示。

#### 演示 7.4

在这个例子中，你将看到一个名为 `initial_list` 的简单列表，其中包含数字 `1`、`2`、`3`、`4` 和 `5`。我还有一个名为 `make_double()` 的函数。这个函数将一个列表作为参数，并将元素翻倍。最后，它将结果追加到另一个名为 `resultant_list` 的列表中，该列表最初是空的。现在让我们看看程序：

```
def make_double(input_list):
"""
这是一个可以返回多个值的函数。
此函数会将列表中的每个元素翻倍。
"""
for element in input_list:
resultant_list.append(2 * element)
initial_list=[1,2,3,4,5]
resultant_list=[]
print(f"初始列表是: {initial_list}")
print("现在正在调用函数 make_double。")
make_double(initial_list)
print(f"结果列表是: {resultant_list}")
print(f"初始列表是: {initial_list}")
```

#### 输出

以下是输出：

```
初始列表是: [1, 2, 3, 4, 5]
现在正在调用函数 make_double。
结果列表是: [2, 4, 6, 8, 10]
初始列表是: [1, 2, 3, 4, 5]
```

#### 分析

`resultant_list` 的内容显示了最初通过列表提供的所有原始整数的两倍值。但是，你必须注意，`make_double` 函数应该只对数字起作用。你可以很容易地推断出，为了使程序简短明了，这里忽略了输入验证。

#### 问答环节

**问 7.4 在之前的演示中，你没有修改初始列表。这是有意为之吗？**

好眼力。保持原始列表不变是安全的。如果你不想保留它，你也可以直接更新该列表。然而，这可能会有风险。在本章中，我给了你一个练习（E7.6），在创建新列表的同时，你也会更新原始列表。

## Lambda 函数

现在让我快速介绍一下匿名函数（也称为 lambda 函数）。简单来说，lambda 函数是一个没有名称的简短内联函数。这个函数可以接受一个或多个参数，但只能有一个表达式。

### 如何使用？

普通函数以 `def` 关键字开头。Lambda 函数则以 `lambda` 关键字开头。你可能还会注意到，使用 lambda 函数时，看不到 `return` 语句。这是因为表达式的值会自动返回。让我们来看一个演示。

#### 演示 7.5

以下演示使用了两个 lambda 函数。第一个不接收任何参数，仅打印 `Hello, Reader!`。第二个接收一个参数，可用于将数字翻倍。以下是完整程序：

```
print("Lambda function example and uses-1.")
say_hello = lambda: print("Hello, Reader!")
say_hello()
print("Lambda function example and uses-2.")
make_double = lambda x: x * 2
print(f"Double of 10 is: {make_double(10)}")
print(f"Double of 25.35 is: {make_double(25.35)}")
```

#### 输出

以下是输出结果：

```
Lambda function example and uses-1.
Hello, Reader!
Lambda function example and uses-2.
Double of 10 is: 20
Double of 25.35 is: 50.7
```

#### 问答环节

**问 7.5 我理解 lambda 函数很简短。不过，我想知道使用它们的主要好处是什么。**

首先，我要告诉你，这里展示的例子仅用于简单说明。然而，你通常会将 lambda 函数用作典型的微型一次性函数，这些函数常作为函数参数传递给其他函数，以组织更复杂的操作。事实上，当你只需要执行一次简单任务时，使用 lambda 函数比创建一个全新的函数更有利。它有助于避免不必要的函数声明，并提高可读性。

**作者注：** 尽管 lambda 函数是一种流行的选择，但在使用前必须分析具体场景。如果函数逻辑复杂且跨越多行，我建议你使用文档字符串来解释函数的用法。

**问 7.6 你能演示一个将 lambda 函数作为参数传递的例子吗？**

在下面的例子中，我使用了内置的 `map` 函数。这个 `map` 函数需要一个函数对象和任意数量的可迭代对象（如列表或字典）。因此，这里我将一个 lambda 函数和一个列表作为参数传递。初始列表包含一些数字。我使用 lambda 函数将列表中的每个数字增加 100。

#### 演示 7.6

现在来看以下演示：

```
numbers = [1, 2, 3, 4, 5]
# Adds 100 to each item in the list
new_numbers= list(map(lambda x: x + 100, numbers))
print(f"The original list: {numbers}")
print(f"The updated list: {new_numbers}")
```

#### 输出

以下是输出结果：

```
The original list: [1, 2, 3, 4, 5]
The updated list: [101, 102, 103, 104, 105]
```

## 模块

模块用于组织大型项目。经过研究你会发现，Python 标准库也是按模块划分的。模块还能帮助你复用代码。

对于小型应用，你可能不需要使用模块。然而，与其将所有内容放在一个文件中使其变得庞大，不如将代码组织成模块。现在的问题是：什么是模块？让我们从官方文档中检索定义（参见 [6. 模块 – Python 3.13.3 文档](https://docs.python.org/3/tutorial/modules.html%2523tut-modules)）：

> *模块是一个包含 Python 定义和语句的文件。文件名是模块名加上后缀 `.py`。*

现在你明白了，模块不过是一个包含一些代码（如变量、函数和类）的文件。模块准备好后，你可以使用 `import` 语句从当前文件中访问这些代码。

### 创建模块

让我们从一个包含一些 Python 变量和函数的简单模块开始讨论。首先，创建一个名为 `bootcamp_library.py` 的文件，并将以下代码放入其中。你可以看到，这个文件包含一个列表、一个字典和两个函数：

注意

在本书中，我按章节组织了代码。例如，我将第 7 章的所有程序都存放在名为 `chapter07` 的目录中。我也将库文件放在了这个目录下。

```
# A simple list
numbers = [1, 2.2, 3.3, 4, 5.5]
# A simple dictionary
employees = {1: "Jack", 2: "Kate", 3: "Bob"}
def double_the_total(first, second):
"""
This function takes two numbers, adds them
and doubles the result
"""
total = first + second
return total * 2
def make_average(first, second, third=0):
"""
This function takes three numbers and returns
the average. The third number is optional.
"""
total = first + second + third
return total / 3
```

### 导入部分内容

现在在 `chapter07` 目录中创建另一个文件，并写入以下代码行：

注意

以下代码可在 `ch07_d07_partial_import.py` 中找到。

```
from bootcamp_library import numbers, employees
print(f"Available numbers are:{numbers}")
print(f"The third number is: {numbers[2]}")
print(f"The working employees are: {employees}")
```

如果你运行这段代码，会看到以下输出：

```
Available numbers are:[1, 2.2, 3.3, 4, 5.5]
The third number is: 3.3
The working employees are: {1: 'Jack', 2: 'Kate', 3: 'Bob'}
```

你可以看到，我能够从这个文件（`ch07_d07_partial_import.py`）中访问列表和字典元素，尽管这些元素存放在另一个文件（`bootcamp_library.py`）中。我之所以能访问它们，是因为我在文件开头使用了 `import` 语句。同样地，你也可以访问在 `bootcamp_library.py` 中定义的 `double_the_total` 函数。

让我们在下面的演示中重新审视并验证所有这些要点。

#### 演示 7.7

以下是 `ch07_d07_partial_import.py` 的内容供你参考：

```
from bootcamp_library import numbers, employees, double_the_total
# Using the list from the library.
print(f"Available numbers are:{numbers}")
print(f"The third number is: {numbers[2]}")
# Using the dictionary from the library.
print(f"The working employees are: {employees}")
print(f"The employee with ID 2 is: {employees[2]}")
# Using the double_the_total function from the library now.
result = double_the_total(20, 30.5)
print(f"Two times of 20 + 30.5 is: {result}")
```

#### 输出

以下是输出结果：

```
Available numbers are:[1, 2.2, 3.3, 4, 5.5]
The third number is: 3.3
The working employees are: {1: 'Jack', 2: 'Kate', 3: 'Bob'}
The employee with ID 2 is: Kate
Two times of 20 + 30.5 is: 101.0
```

### 导入全部内容

在之前的演示中，使用以下代码行

```
from bootcamp_library import numbers, employees, double_the_total
```

我让 `numbers`、`employees` 和 `double_the_total` 函数在当前程序文件中可用。这行代码已经很长了。你已经看到 `bootcamp_library.py` 中还包含一个函数（实际上，它可能包含更多函数和变量）。按照同样的方法，如果你想访问那些额外内容，导入语句的行也会变得更长。因此，让我们看看另一种方法。

# Python 模块导入与使用

Python 允许你以另一种方式将文件中的全部内容（少数内容除外）导入到当前程序中。例如，以下代码行将导入 `bootcamp_library.py` 的全部内容：

```python
import bootcamp_library
```

不过，这次你需要在访问模块内容之前加上模块名称，以确保“名称安全”。以下是一个带有内联注释的代码片段，供你直接参考：

```python
print(f"Available numbers are: {numbers}") # 现在会报错
print(f"Available numbers are:{bootcamp_library.numbers}") # 正常
```

## 演示 7.8

让我们看看之前程序的另一个版本，关键更改已用粗体标出：

```python
import bootcamp_library
# 使用库中的列表。
print(f"Available numbers are:{bootcamp_library.numbers}")
print(f"The third number is: {bootcamp_library.numbers[2]}")
# 使用库中的字典。
print(f"The working employees are: {bootcamp_library.employees}")
print(f"The employee with ID 2 is: {bootcamp_library.employees[2]}")
# 现在使用库中的 double_the_total 函数。
result = bootcamp_library.double_the_total(20, 30.5)
print(f"Two times of 20 + 30.5 is: {result}")
```

如果你运行这个程序，你会看到与之前演示相同的输出。

### 记住要点

你可以导入整个模块，也可以从模块中导入特定函数。我已经向你展示了这两种方法。如果你导入整个模块，你需要使用语法 `module_name.function_name()` 来访问模块中的函数。同样的规则也适用于模块中的变量和类。第 11 章将更详细地讨论模块。

## 问答环节

**问 7.7 在之前的演示中，导入全部内容很简单。但是，每当我使用模块的函数或变量时，都需要加上模块名称。这种设计背后有什么特别的考虑吗？**

一个程序可以导入多个模块。假设有两个模块，每个模块都有一个名为 `flag` 的变量。再假设你已经将这两个模块都导入到当前程序中。现在如果你引用 `flag`，就无法指出你引用的是哪个 `flag`。但是，如果你写成 `<module_name>.flag`，就不会发生名称冲突；很明显你引用的是那个特定模块中的 `flag` 变量。所以你可以理解，通过添加模块名称前缀，Python 确保了名称安全。

**问 7.8 模块只包含 Python 代码吗？**

大多数情况下，答案是肯定的。但也有例外。例如，除了 Python 源代码之外，模块还可以包含编译好的 C/C++ 目标文件。

**问 7.9 如果能强调一下使用模块的主要优点，会很有帮助。**

请阅读以下要点：

*   你可以让当前程序文件变小，并专注于该文件中的高级逻辑。
*   内部工作逻辑位于一个单独的文件中，用户不能直接看到。
*   一旦创建了模块，你就可以重用代码。

## 别名

反复输入一个很长的模块名称是一件很无聊的事情。为了避免这种情况，你可以使用别名。你可以将别名视为函数或模块的简短名称。

让我们测试一个函数别名。在下面的演示中，我为函数 `double_the_total` 创建了一个别名。取每个单词的首字母，我选择了别名 `dtt`。这就是为什么你会看到以下代码行：

```python
from bootcamp_library import double_the_total as dtt
```

程序的其余部分很容易理解。请仔细阅读。

### 演示 7.9

以下是完整的程序：

```python
from bootcamp_library import double_the_total as dtt
# 现在使用库中的 double_the_total 函数。
result = dtt(20, 30.5)
print(f"Two times of 20 + 30.5 is: {result}")
```

### 输出

执行程序后，你应该会看到以下输出：

```
Two times of 20 + 30.5 is: 101.0
```

你也可以测试模块别名。我希望你自己尝试一下。否则，你可以下载文件 `ch07_d10_module_alias.py`，我在其中使用模块别名展示了演示 7.8 的另一个版本。

## 补充说明

本节将提醒你注意两个有用的说明。让我们来看看。

### 导入的一般形式

在演示 7.7 中，如果你将以下代码行

```python
from bootcamp_library import numbers, employees, double_the_total
```

替换为以下代码行

```python
from bootcamp_library import *
```

你会看到相同的输出。这是导入语句的一种通用形式。但是，我没有使用它，原因如下：

*   你需要小心。如果你使用这种语句导入多个模块，可能会发生名称冲突。
*   读者很难识别来源。
*   这种导入方式不会导入名称以下划线开头的对象。

### 将程序作为主程序执行

如果你和我一样，有 C# 或 Java 背景，那么我要告诉你，Python 在程序启动时并不会自动寻找某个特定函数。因此，在某些特定情况下看到输出结果时，你可能会感到惊讶。我来举个例子。

当你下载源代码时，你会看到示例 7.1 的代码包含在名为 `ch07_d01_basic_functions.py` 的文件中。让我们尝试在另一个名为 `ch07_reusing_demo1.py` 的文件中重用这段代码，如下所示：

```python
import ch07_d01_basic_functions as demo1
print("正在重用示例 7.1 的代码")
demo1.print_hello()
```

执行这段代码后，你将看到以下输出：

```
调用无参数的函数。
Hello
现在调用有两个参数的函数。
Hello Bob! How are you?
你现在 20 岁了。
正在重用示例 7.1 的代码
Hello
```

你可能只期望看到这个输出的最后两行。但实际上，你看到了开头多出来的几行。这是为什么？它们之所以出现，是因为示例 7.1（被导入的程序）也被执行了。然而，你可能并不想看到这些额外的输出。为了防止不必要地执行被导入的程序，你可以像下面这样重构示例 7.1（关键变化以粗体显示）：

```python
# 函数定义没有变化
def main():
    print("调用无参数的函数。")
    print_hello()
    print("现在调用有两个参数的函数。")
    print_details("Bob", 20)

if __name__ == "__main__":
    main()
```

如果你现在执行示例 7.1，你会看到与本章开头相同的输出。然而，这次在执行 `ch07_reusing_demo1.py` 时，你将看到以下输出：

```
正在重用示例 7.1 的代码
Hello
```

这是如何实现的？让我从官方文档（[`https://docs.python.org/3/library/__main__.html`](https://docs.python.org/3/library/__main__.html)）中摘取两行重要的说明：

*   当导入一个 Python 模块或包时，`__name__` 会被设置为该模块的名称。通常，这就是 Python 文件本身的名称，不含 `.py` 扩展名。
*   然而，如果该模块在顶层代码环境中执行，其 `__name__` 会被设置为字符串 `'__main__'`。

在前面的代码片段中，我使用了这个 `if` 语句来验证：在加载模块后，解释器是否将 `__name__` 变量赋值为 `__main__`。因此，你可以看到 `if` 块帮助我区分了以下两种情况：

*   Python 文件是否被包含在另一个程序中
*   Python 代码是否作为其自身的程序执行

例如，当你执行示例 7.1 时，它是作为主程序执行的。然而，当你执行 `ch07_reusing_demo1.py` 时，被导入的文件并没有作为主程序执行。

我希望你已经明白了！**从现在开始，如果需要，你也可以重构之前所有的示例。事实上，我推荐这种做法。** 如果你感兴趣，可以从官方文档中了解更多关于这个主题的内容：[__main__ – 顶层代码环境 – Python 3.13.3 文档](https://docs.python.org/3/library/__main__.html)。

## 总结

本章通过不同的代码示例介绍了函数和模块。完成本章后，你将知道以下问题的答案：

*   如何在程序中使用函数？
*   如何使用位置参数、关键字参数、默认值和函数的返回值？

# 练习 7

是时候做练习了。你可以假设所有这些程序都是作为主程序执行的。

## E7.1 你能预测以下代码段的输出吗？

```python
def print_x(x):
    print(int(x)+5)
def main():
    print_x('25')
main()
```

## E7.2 你能预测以下代码段的输出吗？

```python
def print_me(x):
    print(x+2)
def print_me(x):
    print(x+3)
print_me(5)
```

## E7.3 你能预测以下代码段的输出吗？

```python
def make_total(type, *args):
    """
    此函数可以接受多个参数。
    然而，它只考虑整数、浮点数和字符串数据类型。
    """
    if type=='strings':
        total=' '
    elif type == 'numbers':
        total = 0.0
    # 遍历参数
    for item in args:
        total= total + item
    return total
result = make_total("numbers",2.5,3)
print(result)
result = make_total("strings","2.75","3")
print(result)
```

## E7.4 你能预测以下代码段的输出吗？

```python
x = 10
print(f"x = {x}")
def print_me(x):
    x += 2
    print(f"现在 x 是: {x}")
print_me(x)
print(f"这里 x 是: {x}")
```

## E7.5 你能预测以下代码段的输出吗？

```python
def print_me(x):
    print(x)
def print_me(x,y):
    print(x+y)
print_me(5)
print_me(5,7)
```

## E7.6 示例 7.4 将给定列表中的每个数字加倍，并将这些数字放入一个新列表中。但是，你没有修改原始列表。现在，我希望你修改程序，从初始列表中移除元素，将它们加倍，然后放入一个新列表中。因此，最后当你检查原始列表时，它应该是空的。你能编写这个程序吗？

## E7.7 假设你有一个数字列表。使用 lambda 函数，你能将每个数字增加 5% 吗？

### 练习 7 答案

以下是参考答案集。

#### E7.1

你将看到以下输出：

```
30
```

**解释**：这很简单。`main` 函数调用了另一个函数 `print_x`，该函数将输入字符串 `'25'` 转换为整数并加 5。

#### E7.2

你将看到以下输出：

```
8
```

**解释**：如果你对两个函数使用相同的名称，Python 不会显示任何错误，但它会调用最新的那个。在这个练习中，Python 认为你重新声明了 `print_me` 函数，其中该函数将 `x` 的值增加了 `3`。这就是为什么 `print_me(5)` 的结果是 `5 + 3 = 8`。

#### E7.3

输出如下：

```
5.5
2.753
```

**解释：** 这个例子让你了解函数如何表现出不同的行为。如果你熟悉 Java 或 C# 中的方法重载，那么你已经对这种行为很熟悉了。Python 默认不支持方法重载。然而，在 Python 中有不同的方法来实现这个概念。这个例子演示了其中一种方法（尽管它不是最高效的）。

#### E7.4

输出结果如下：

```
x = 10
现在 x 是: 12
这里 x 是: 10
```

**解释：** `x` 的初始值是 `10`。然后我调用了 `print_me` 函数，该函数将值递增为 `12`。然而，这个变化发生在函数体内部。这意味着我操作的是 `x` 的一个局部副本。因此，当我从函数体出来时，`x` 的值又变回了 10。换句话说，我在函数调用之间丢失了局部变量的值。

你也可以在不同的函数中使用相同的局部变量。简单来说，局部变量的内存在其作用域内被使用。当离开作用域时，内存就会被释放。

有时，你可能希望有一个变量在程序结束前不会消亡。在这种情况下，你可以使用 `global` 变量。由于 `global` 变量不专属于任何特定函数，你可以将它们放在所有函数的外部。在 Python 中，`global` 是一个保留字。为了说明这一点，让我修改 E7.4 如下（注意 `print_me` 函数内部出现了 `global` 关键字，该函数现在不接受任何参数）：

注意

我将以下代码放在了 `ch07_use_of_global_variable.py` 中，你可以从 Apress 网站下载。

```python
print("Example of a global variable.")
x = 10
print(f"x = {x}")
def print_me():
    global x
    x += 2
    print(f"Now x is: {x}")
print_me()
print(f"Here x is: {x}")
```

现在你可以得到以下输出：

```
Example of a global variable.
x=10
Now x=12
Here x=12
```

#### E7.5

执行程序后，你会看到以下错误：

```
TypeError: print_me() missing 1 required positional argument: 'y'
```

**解释：** 练习 E7.2 解释过，如果你有多个同名函数，Python 会采用最新的那个。因此，在这种情况下，你需要提供两个参数，因为 `print_me` 函数的最新定义有两个参数。

#### E7.6

示例程序如下：

```python
def transform_lists():
    """
    这是一个可以返回多个值的函数。
    此函数会将 initial_list 中的每个元素加倍。
    """
    global initial_list
    global resultant_list
    # 首先，在调用 pop() 之前反转列表
    initial_list.reverse()
    #print(f"The list becomes:{input_list}")
    while initial_list:
        for element in initial_list:
            element = initial_list.pop()
            # print(element)
            resultant_list.append(2 * element)
initial_list = [1,2,3,4,5]
resultant_list=[]
print(f"The initial_list is: {initial_list}")
print("Calling the function transform_lists now.")
transform_lists()
print(f"The initial_list is: {initial_list}")
print(f"The resultant list is: {resultant_list}")
```

输出结果如下：

```
The initial_list is: [1, 2, 3, 4, 5]
Calling the function transform_lists now.
The initial_list is: []
The resultant list is: [2, 4, 6, 8, 10]
```

#### E7.7

```python
initial_numbers= [100, 200, 300, 400, 500]
print(f"The original numbers are {initial_numbers}")
# 将列表中的每个元素增加 5%
new_numbers = list(map(lambda x: x * 1.05, initial_numbers))
print(f"The updated numbers are {new_numbers}")
```

输出结果如下：

```
The original numbers are [100, 200, 300, 400, 500]
The updated numbers are [105.0, 210.0, 315.0, 420.0, 525.0]
```

## 案例研究

让我们为以下案例研究提供解决方案。

### CS7.1 问题描述

这次，我希望你制作一个计算器。使用这个计算器，你应该能够执行基本运算：加法、减法、乘法和除法。这里，我为你提供一个用户输入有效值时的示例输出：

```
=========================
This is a simple calculator.
It supports the following operations:
i) Addition
ii) Subtraction
iii) Multiplication and
iv) Division.
=========================
Enter the first number: 12.5
Enter the next number: 3
Enter an operator(+,-,*,/): *
The final result is:37.5
```

**作者注：**

第 8 章可以帮助你评估所有有效输入。在这个项目中，你可以添加一个简单的验证，检查用户是否提供了无效的运算符。在这种情况下，你的应用程序应该通知用户这个错误。以下是这个负面场景的示例输出：

```
=========================
This is a simple calculator.
It supports the following operations:
i) Addition
ii) Subtraction
iii) Multiplication and
iv) Division.
=========================
Enter the first number: 2
Enter the next number: 5
Enter an operator(+,-,*,/): >
Invalid operator. Cannot compute the result.
```

### CS7.2 问题描述

你可以更好地组织 CS6.2 的实现。你猜对了。我希望你在实现中使用函数。

## 示例实现

让我们看看案例研究的示例实现。

### CS7.1 实现

在这个实现中，我使用了许多小函数。在计算结果之前，我将有效的操作数转换为 `float`。所以你会看到这样的代码：

```python
usr_input1 = input("Enter first number:")
first_number = float(usr_input1)
```

我将有效的运算符存储在一个列表中。代码如下：

```python
valid_operators = ["+", "-", "*", "/"]
```

如果运算符不在此列表中，我会报告一个错误。我使用一个 `if-else` 链来完成这个任务：

```python
if usr_opr in valid_operators:
    compute(first_number, usr_opr, second_number)
else:
    print("Invalid operator. Cannot compute the result.")
```

其余代码很容易理解。如果需要，请参考附带的注释。以下是完整的实现：

```python
print("=" * 25)
print("This is a simple calculator.")
print("It supports the following operations:")
print("i) Addition")
"\nii) Subtraction"
"\niii) Multiplication and "
"\niv) Division.")
print("=" * 25)
valid_operators = ["+", "-", "*", "/"]
def add_numbers(num1, num2):
    """
    Adds the numbers.
    """
    return num1 + num2
def subtract_numbers(num1, num2):
    """
    Subtracts the numbers.
    """
    return num1 - num2
def multiply_numbers(num1, num2):
    """
    Multiplies the numbers.
    """
    return num1 * num2
def divide_numbers(num1, num2):
    """
    Divide num1 by num2.
    """
    return num1 / num2
def compute(num1, operator, num2):
    """
    This function computes the final result.
    """
    result = 0  # the default value
    if operator == '+':
        result = add_numbers(num1,num2)
    elif operator == '-':
        result = subtract_numbers(num1,num2)
    elif operator == '*':
        result = multiply_numbers(num1,num2)
    else:
        result = divide_numbers(num1, num2)
    print(f"The final result is:{result}")
def main():
    """
    This is the top-level function.
    It calls the compute() function.
    """
    usr_input1 = input("Enter the first number:")
    first_number = float(usr_input1)
    usr_input2 = input("Enter the next number:")
    second_number = float(usr_input2)
    usr_opr = input("Enter an operator(+,-,*,/): ")
    if usr_opr in valid_operators:
        compute(first_number, usr_opr, second_number)
    else:
        print("Invalid operator. Cannot compute the result.")
if __name__ == "__main__":
    main()
```

#### 可能的改进

**为了改进实现**，当你学习异常处理机制时，可以尝试验证所有用户输入。你将在第 8 章的末尾看到一个示例实现。

**为了改进项目**，你可以在计算器中支持更多运算。

### CS7.2 实现

以下是一个针对 CS6.2 进行改进并组织后的函数解决方案：

```python
# 为避免重复，初始部分未展示。
# 即 question1、question2、question3 和 question_bank 变量
# 均未发生变化
def run_test(questions):
    """
    该函数将题库作为参数。
    你可以在该函数中提供带有答案的题库。
    """
    print("欢迎参加选择题测试。")
    print("=" * 25)
    score = 0  # 初始值
    for key in questions:
        print(key)
        user_input = input("请输入你的答案(a/b/c/d)：")
        if user_input == question_bank[key]:
            score += 1
    print(f"\n 你的得分：{score} / {len(questions)}")
if __name__ == "__main__":
    run_test(question_bank)
```

注意

你可以下载文件 `ch07_cs02.py` 来查看完整程序。

#### 可能的改进

为了改进实现，你可以在学习第 8 章的异常处理机制时，对所有用户输入进行验证。