# 附录 A：补充材料

第 2 章讨论了运算符。本附录将对其进行详细讨论。在第 10 章中，你了解了面向对象编程（OOP）原则。此后，你在许多演示中使用了实例方法。当你深入学习 Python 编程时，你还会看到静态方法和类方法的使用。本附录也将讨论如何使用它们。

## 更多关于运算符的内容

让我们测试一些常见的运算符。这些很容易理解。我将在 PyCharm 终端中执行它们。

### 算术运算符

这些运算符用于执行常见的数学运算。可能我们大多数人都熟悉这些运算符。在使用算术运算符之前，我先使用两个变量 `x` 和 `y`。我将它们的初始值分别赋为 25 和 10，如下所示：

```
>>> x=25
>>> y=10
```

**加法运算符 (`+`)：**

```
>>> x+y
```

**减法运算符 (`-`)：**

```
>>> x-y
```

**乘法运算符 (`*`)：**

```
>>> x*y
```

**除法运算符 (`/`)：**

```
>>> x/y
2.5
```

**取模（或求余）运算符 (`%`)：**

```
>>> x%y
```

**解释**：如果你将 25 除以 10，余数是 5。

**幂运算符 (`**`)：**

```
>>> y**4
```

**解释**：10*10*10*10=10000

**整除 (`//`) 运算符：**

```
>>> print(x//y)
```

**解释**：你得到的结果是最接近的整数。考虑另一个例子：14/3=4.666（约等于）。所以 14//3 给你的结果是 4。

### 赋值运算符

你可以使用这些运算符为变量赋值。通常，你将它们用于将表达式右侧的值赋给左侧的操作数。例如，要将 5 赋给 `x`，你编写 `x=5`。

通常，你也可以使用它们来减少输入。例如，`x+=3` 是 `x = x+3` 的简写。类似地，`x -=5` 是 `x = x-5` 的简写。

让我们测试常见的赋值运算符：

**将 3 赋给 `x` 并验证结果：**

```
>>> x=3
>>> x
```

**现在，将 10 赋给一个新变量 (`a`)。将此新变量赋给 `x` 的最新值并验证结果：**

```
>>> a=10
>>> x=a
>>> x
```

**将 `x` 的最新值增加 2：**

```
>>> x+=2
>>> x
```

**将 `x` 的最新值减少 3：**

```
>>> x-=3
>>> x
```

**将 `x` 的最新值乘以 7：**

```
>>> x*=7
>>> x
```

**将 `x` 的最新值除以 10：**

```
>>> x/=10
>>> x
6.3
```

**为 `x` 设置一个新值 (13) 并应用取模赋值运算符 (`%=`)：**

```
>>> x=13
>>> x%=5
>>> x
```

**为 `x` 设置一个新值 (25) 并应用整除赋值运算符 (`//=`)：**

```
>>> x=25
>>> x//=7
>>> x
```

**为 `x` 和 `y` 设置两个值并测试幂赋值：**

```
>>> x=5
>>> y=4
>>> x**=y
>>> x
```

**解释**：如果你将 5 乘以自身四次，你会得到 5*5*5*5=625。

### 比较（或关系）运算符

这些运算符用于比较两个值（或操作数）的相等性（或不相等性）。比较的结果是一个布尔值，即 `True` 或 `False`。你可以参考**表 A-1**。

表 A-1

关系运算符

| 运算符名称 | 运算符符号 | 示例 | 预期结果 |
| --- | --- | --- | --- |
| 严格大于 | `>` | `10>7` | `True` |
| 严格小于 | `<` | `10<7` | `False` |
| 大于或等于 | `>=` | `19>=12` | `True` |
| 小于或等于 | `<=` | `19<=12` | `False` |
| 等于 | `==` | `25 == (18+7)` | `True` |
| 不等于 | `!=` | `25 != (18+7)` | `False` |

**将 7 赋给 `x`，5 赋给 `y`，然后让我们对比较运算符做一些练习：**

```
>>> x=7
>>> y=5
>>> x==y
False
>>> x!=y
True
>>> x==y+2
True
>>> x!=y+2
False
```

### 逻辑运算符

当你处理条件语句时，可以使用这些运算符。你可以通过使用“**逻辑与**”、“**逻辑或**”和“**逻辑非**”运算符组合简单的布尔表达式来创建复杂的布尔表达式。为了理解这些，假设你正在测试两个语句：

*   对于逻辑或，如果至少有一个语句为真，则组合结果为 `True`；否则为 `False`。你使用 `or` 表示逻辑或。

*   对于逻辑与，如果两个语句都为真，则组合结果为 `True`；否则为 `False`。你使用 `and` 表示逻辑与。

*   逻辑非则相反——它反转结果。例如，如果结果是 `True`，它将其反转为 `False`，反之亦然。你使用 `not` 表示逻辑非。

让我在 Python shell 中向你展示一些示例：

```
>>> 25>21 and 34>29.5
True
>>> 25>21 and 34>> 25>21 or 34>> not(45>23)
False
>>> not(25.2>34 and 12>> x,y=10,20
>>> x>3 and y>19
True
>>> not (x>3 or y<15)
False
```

### 身份运算符

你可以使用 `is` 和 `is not` 运算符来测试对象的身份。让我们来理解它们的用法。

下面的程序定义了一个 `Student` 类。然后创建了两个 `Student` 对象 `jack` 和 `bob`。最后，验证它们是否为同一个对象。以下是带有注释的完整程序：

```
# 定义 Student 类
class Student:
def __init__(self,name):
self.name= name
# 创建两个对象
jack = Student("Jack")
bob = Student("Bob")
# 验证对象的身份
print(f"jack 和 bob 是同一个对象吗？{jack is bob}")
print(f"jack 和 bob 是不同的对象吗？{jack is not bob}")
```

执行此程序后，你应该会看到以下输出：

```
jack 和 bob 是同一个对象吗？False
jack 和 bob 是不同的对象吗？True
```

现在，按如下方式创建另一个对象 `jack2`：

```
jack2=Student("Jack")
```

你可以看到 `jack` 和 `jack2` 的名字相同：**Jack**。**但是，它们是同一个对象吗？** 让我们通过执行以下代码行来验证：

```
print(f"jack 和 jack2 是同一个对象吗？{jack is jack2}")
```

上一行代码将产生以下输出：

```
jack 和 jack2 是同一个对象吗？False
```

你感到惊讶吗？让我们查阅官方文档页面（[6. 表达式 – Python 3.13.3 文档](https://docs.python.org/3/reference/expressions.html%2523is)），其中指出：

> *运算符* `is` *和* `is not` *用于测试对象的身份：当且仅当 x 和 y 是同一个对象时，x is y 为真。**对象的身份通过*** `id()` ***函数确定。**x is not y 返回相反的真值。*

`id()` 函数是如何工作的？让我从 `builtins.py` 中选取该函数的文档：

```
def id(*args, **kwargs): # 真实签名未知
"""
返回对象的身份。
这保证在同时存在的对象中是唯一的。
（CPython 使用对象的内存地址。）
"""
pass
```

该函数文档不言自明。为了确认，让我们尝试通过执行以下代码来打印对象 `jack` 和 `jack2` 的 ID：

```
print(f"jack 的 ID 是 {id(jack)}")
print(f"jack2 的 ID 是 {id(jack2)}")
```

以下是示例输出（在你的计算机上 ID 可能不同）：

```
jack 的 ID 是 2198121512112
jack2 的 ID 是 2198124721360
```

**现在你明白了，`jack` 和 `jack2` 指向不同的内存位置。因此，它们不是同一个对象！**

有趣的是，你还可以使用 `is` 和 `is not` 运算符来检查变量是否属于某种类型。例如，如果你现在检查以下代码行：

```python
print(f"jack 是 Student 对象吗？{type(jack) is Student}")
print(f"jack 是 int 类型吗？{type(jack) is int}")
print(f"bob 不是 int 类型吗？{type(bob) is not int}")
```

你将看到以下输出：

```
jack 是 Student 对象吗？True
jack 是 int 类型吗？False
bob 不是 int 类型吗？True
```

**作者注：** 你可以下载程序 `app1_d01_identity_operator.py` 来执行完整程序。

**注意点**

在某些情况下，你可能会注意到 `is` 运算符的异常行为。官方文档 [6. 表达式 – Python 3.13.3 文档](https://docs.python.org/3/reference/expressions.html%2523is) 通过以下陈述提到了这一点：

> *由于自动垃圾回收、空闲列表和描述符的动态特性，你可能会注意到在某些使用* `is` *运算符的情况下出现看似异常的行为，例如涉及实例方法或常量的比较。请查阅它们的文档以获取更多信息。*

### 成员运算符

你可以使用 `in` 和 `not in` 来测试一个元素是否存在于（或不存在于）序列中，例如字符串、列表、元组或字典。`in` 运算符在序列中找到该元素时返回 `True`，否则返回 `False`。`not in` 运算符则相反。在第 6 章中，当你看到以下代码和相关输出时，你已经看到了一个用法。

**代码：**

```python
# 检查元素是否存在于列表中
names = ["John", "Sam","Bob", "Ester"]
print(f"'Sam' 在列表中吗？{'Sam' in names} ")
print(f"'sam' 在列表中吗？{'sam' in names} ")
# 检查元素是否不在列表中
print(f"'Jeniffer' 不在列表中吗？{'Jennifer' not in names}")
```

**输出：**

```
'Sam' 在列表中吗？True
'sam' 在列表中吗？False
'Jeniffer' 不在列表中吗？True
```

让我们也对字符串、元组和字典执行类似的测试。让我们执行以下代码（相关输出显示在内联注释中）：

```python
# 字符串
message = "Welcome"
print(f"字符串是：{message}")
print(f"'com' 在字符串中吗？{'com' in message}")
print(f"'com' 不在字符串中吗？{'com' not in message}")
print("-"*10)
# 元组
numbers = (1, 2, 3)
print(f"元组的内容是：{numbers}")
print(f"1 在元组中吗？{1 in numbers}")
print(f"2 不在元组中吗？{2 not in numbers}")
print("-"*10)
# 字典
sample_dict = {"key1": 10, "key2": 25}
print(f"字典的内容是：{sample_dict}")
print(f"key1 是字典中的键吗？{'key1' in sample_dict}")
print(f"20 是字典中的值吗？{20 in sample_dict.values()}")
```

以下是输出：

```
字符串是：Welcome
'com' 在字符串中吗？True
'com' 不在字符串中吗？False

元组的内容是：(1, 2, 3)
1 在元组中吗？True
2 不在元组中吗？False

key1 是字典中的键吗？True
20 是字典中的值吗？False
```

**作者注：** 你可以从 Apress 网站下载 `app1_d02_membership_operators.py` 来执行此程序。

### 位运算符

我们将这些运算符用于二进制数。这里，操作数是整数，但 Python 将它们视为二进制数字。由于我们逐位比较二进制代码，因此称它们为位运算符。常见的位运算符有：

*   **按位或**：使用 `|` 表示按位**或**。比较两个位时，如果两个位中至少有一个为 1，则结果位为 1。

*   **按位与**：使用 `&` 表示按位**与**。比较两个位时，如果两个位都为 1，则结果位为 1。

*   **按位异或**：使用 `^` 表示按位**异或**。比较两个位时，如果两个位中**只有**一个为 1，则结果位为 1。

*   **按位取反**：使用 `~` 表示按位**非**。此运算符反转二进制数中的所有位（即，将每个位的 1 改为 0，0 改为 1）。

*   **左移**：使用 `<<` 表示零填充左移运算符。这里，`x<<y` 简单意味着结果 `x` 的位将向左移动 `y` 位。右侧插入 0 作为新位。

*   **右移**：使用 `>>` 表示带符号右移运算符。这里 `x>>y` 简单意味着结果 `x` 的位将向右移动 `y` 位，并在空位补 0。

让我们更好地理解这一点。考虑两个数字 3 和 5。在 8 位数字系统中，3 可以用二进制表示为 `0000 0011`。类似地，5 可以用二进制表示为 `0000 0101`。你可以使用 `bin()` 函数将十进制数转换为二进制数。例如，请参见以下在 Python shell 中执行的代码：

```python
>>> bin(3)
'0b11'
>>> bin(5)
'0b101'
```

#### 特别说明

在线链接 [`https://wiki.python.org/moin/BitwiseOperators`](https://wiki.python.org/moin/BitwiseOperators) 指出：

> *Python 采用补码二进制形式，这与正整数的经典二进制表示相同，但对于负数则略有不同。*

上述链接还确认：

> *Python 不使用 8 位数字。它过去曾使用与机器原生位数相同的位数，但由于这种方式不可移植，自 Python 3 起，整数采用任意精度。因此，-5 这个数字在位运算符看来，就如同写成了“……1111111111111111111011”。*

**正如你容易理解的，为了便于讨论，我从经典二进制形式和 8 位数字系统开始讨论**。现在让我们开始研究这些运算符。

**首先，我们对这些数字应用“按位或”运算符：**

```
0000 0011
0000 0101
_______________
0000 0111
```

因此结果为 `1*2^0 + 1*2^1 + 1*2^2 = 1+2+4=7`。

现在我们在 Python 交互环境中测试一下：

```python
>>> 3|5
```

**现在我们对数字（3 和 5）应用“按位与”运算符：**

```
0000 0011
0000 0101
_______________
0000 0001
```

因此结果为 `1*2^0 = 1`。

现在我们在 Python 交互环境中测试一下：

```python
>>> 3&5
```

**现在我们对数字（3 和 5）应用“按位异或”运算符：**

```
0000 0011
0000 0101
_______________
0000 0110
```

因此结果为 `0*2^0 + 1*2^1 + 1*2^2 = 0+2+4=6`。

因此，在 Python 交互环境中，你会看到以下结果：

```python
>>> 3^5
```

**现在我们对数字 3 和 5 应用 `<<` 运算符：**

`3` 的二进制形式是 `0000 0011`

现在 `3<<2` 变为：`0000 1100`，即 `12`

`5` 的二进制形式是 `0000 0101`

因此，`5<<1` 变为 `0000 1010`，即 `10`

因此，在 Python 交互环境中，你会看到以下结果：

```python
>>> 3<<2
>>> 5<<1
```

**现在我们对数字 3 和 5 应用 `>>` 运算符：**

`3` 的二进制形式是 `0000 0011`

现在 `3>>2` 变为：`0000 0000`，即 `0`

同样地，`5>>2` 变为 `0000 0001`，即 `1`

同样地，`5>>1` 变为 `0000 0010`，即 `2`

现在我们在 Python 交互环境中测试一下：

```python
>>> 3>>2
>>> 5>>2
>>> 5>>1
```

理解“**按位取反**”运算符并不总是那么容易。链接 [BitwiseOperators - Python Wiki](https://wiki.python.org/moin/BitwiseOperators) 解释了以下要点：

> 负数以开头的 1 而非 0 来书写。因此，如果你只使用 8 位来表示补码数字，那么你会将“00000000”到“01111111”的模式视为 0 到 127 的整数，并保留“1xxxxxxx”用于书写负数。负数 -x 是通过对 (x-1) 的位模式进行全部位取反（将 1 变为 0 或 0 变为 1）来书写的。因此，-1 是 complement (1 - 1) = complement (0) = “11111111”，而 -10 是 complement (10 - 1) = complement (9) = complement (“00001001”) = “11110110”。这意味着负数一直向下延伸到 -128（“10000000”）。

根据上述信息，你可以说：

`-4` = 对 `(4-1)= 3` 取补，即 `~3` 等于 `-4`

`-6` = 对 `(6-1)= 5` 取补，即 `~5` 等于 `-6`

因此，在 Python 交互环境中，你会看到以下结果：

```
>>> ~5

>>> ~3

```

## 静态方法

在面向对象编程中，实例方法的使用很常见，你对此已经熟悉。现在我将向你展示静态方法和 Python 特有的类方法。当你学习 Python 高级编程时，这些方法会很有用。一开始可能看起来复杂，但仔细分析能让你更容易理解。

让我们从一个包含初始化器和实例方法的类开始：

```
class Color:
    fav_color = "Green"
    def __init__(self, color):
        self.fav_color = color
    def instance_method(self):
        print("实例方法被调用。")
        print(f"我最喜欢的颜色是：{self.fav_color}")
```

你知道可以创建一个 `Color` 类的对象并调用 `instance_method`。以下是一个示例代码片段：

```
# 从 Color 类创建一个对象
favorite_color = Color("Blue")
# 调用实例方法
favorite_color.instance_method()
```

如果你运行这段代码，可以得到以下输出：

```
实例方法被调用。
我最喜欢的颜色是：Blue
```

### 如何使用？

到目前为止，一切都很简单。现在我在 `Color` 类中引入一个静态方法。Python 的静态方法具有以下特点：

*   方法定义前有一个装饰器 `@staticmethod`。

*   类定义中没有 `self` 参数。

*   静态方法可以在不创建类对象的情况下调用。你使用类名来调用静态方法。

    注意点

    静态方法对于在类上下文中有意义的**实用函数**（或操作）非常有用。这些方法不需要访问任何实例/类属性。

    示例如下：

    ```
    @staticmethod
    def static_method():
        print("静态方法被调用。")
        print("你可以在不创建实例的情况下调用我。")
        print(f"我最喜欢的颜色是：{Color.fav_color}")
    ```

    如果 `Color` 类包含这个静态方法，以下代码片段可以这样调用该方法：

    ```
    Color.static_method()
    ```

    并产生以下输出：

    ```
    静态方法被调用。
    你可以在不创建实例的情况下调用我。
    我最喜欢的颜色是：Green
    ```

    注意

    静态方法的概念也存在于许多其他编程语言中，例如 Java 和 C#。

#### 问答环节

**QA1.1 我应该在什么时候考虑使用静态方法？**

你已经看到，静态方法可以在不创建任何实例的情况下调用。这意味着它们不是特定于实例的。这给了你一个提示：如果你需要一个逻辑上属于某个类但不需要访问或修改实例状态的函数，你可以将其设为静态。例如，如果你创建一个 `Person` 类并想检查一个人是否成年，你可以将该函数设为静态。这是因为成年的标准并非特定于某个人；它适用于每个人。

**作者注：** 过度使用静态方法违背了面向对象编程的原则。因此，只有在合理的情况下才将函数设为静态。

## 类方法

现在我在 `Color` 类中引入一个类方法。这是 Python 编程中的一个特殊包含项。请注意本部分中的以下几点：

*   方法定义前使用装饰器 `@classmethod`。

*   同样，方法定义中没有 `self` 参数。

*   类方法也可以在不创建类对象的情况下调用。你使用类名来调用类方法。

*   现在的问题是：类方法与静态方法有何不同？类方法必须将对类对象的引用作为第一个参数，通常用 `cls` 表示，而静态方法可以完全没有参数。

让我们看一个类方法：

```
@classmethod
def class_method(cls):
    print("类方法被调用。")
    print("你可以在不创建实例的情况下调用我。")
    print(f"我最喜欢的颜色是：{cls.fav_color}")
```

注意点

[PEP 8 – Python 代码风格指南 | peps.python.org](https://peps.python.org/pep-0008/%2523function-and-method-arguments) 建议如下：

*   始终使用 `self` 作为实例方法的第一个参数。

*   始终使用 `cls` 作为类方法的第一个参数。

### 如何使用？

如果 `Color` 类包含此类方法，以下代码段可以这样调用该方法：

```
Color.class_method()
```

并产生以下输出：

```
The class method is called.
You can call me without creating an instance.
My favorite color is: Green
```

**作者注：** 我按照惯例选择了参数名“`cls`”。如果你使用其他名称，同样可以工作，但专家不推荐这样做。

#### 问答环节

**QA1.2 从之前的输出来看，除了语法上的差异，我无法区分类方法、静态方法和实例方法之间的区别。你能解释一下吗？**

假设 `Color` 类包含一个实例方法、一个静态方法和一个类方法，如下所示：

```
class Color:
    fav_color = "Green"
    def __init__(self, color):
        self.fav_color = color
    def instance_method(self):
        print("The instance method is called.")
        print(f"My favorite color is: {self.fav_color}")
        print("-"*15)
    @staticmethod
    def static_method():
        print("The static method is called.")
        print("You can call me without creating an instance.")
        print(f"My favorite color is: {Color.fav_color}")
        print("-"*15)
    @classmethod
    def class_method(cls):
        print("The class method is called.")
        print("You can call me without creating an instance.")
        print(f"My favorite color is: {cls.fav_color}")
        print("-" * 15)
```

让我通过 `Color` 类的一个实例设置一个新颜色，并如下调用这些方法：

```
# Creating an object from the Color class
favorite_color = Color("Blue")
# Calling the instance method
favorite_color.instance_method()
# Calling the static method
Color.static_method()
# Calling the class method
Color.class_method()
```

毫无疑问，你会看到以下输出：

```
The instance method is called.
My favorite color is: Blue

The static method is called.
You can call me without creating an instance.
My favorite color is: Green

The class method is called.
You can call me without creating an instance.
My favorite color is: Green
```

请注意，当你使用实例方法时，颜色“`Blue`”被反映出来。但静态方法或类方法并没有改变“`Green`”颜色（类级变量 `fav_color` 的值）。这是因为类方法和静态方法都绑定到类，而不是对象。希望这一点很清楚，你可以看到类方法（或静态方法）与实例方法的区别。

**作者注：** 你可以从 Apress 网站下载 `app1_d03_investigating methods.py` 来执行此程序。

让我们做更多的分析。这次，我把 `Color` 类简化了。它有一个类变量 `color`、一个实例方法 `display` 和一个类方法 `update_color`。该类如下所示：

```python
class Color:
    color = "Green"
    def display(self):
        print(f"My favorite color is: {self.color}")
    @classmethod
    def update_color(cls, newcolor):
        cls.color = newcolor
        print(f"The default color is updated to {newcolor}.")
```

现在让我们执行以下代码：

```python
print(f"The current default is: {Color.color}")
# making an instance of the Color class
color1= Color()
color1.display()
color1.update_color("Blue")
color1.display()
print(f"The current default is: {Color.color}")
```

执行上述代码段后，你应该看到以下输出：

```
The current default is: Green
My favorite color is: Green
The default color is updated to Blue.
My favorite color is: Blue
The current default is: Blue
```

注意输出的第一行和最后一行。你可以看到类变量（`color`）的默认值已从 `Green` 更新为 `Blue`。

现在，移除 `Color` 类中 `update_color` 方法的 `@classmethod` 装饰器，并再次执行之前的代码。这次，你将看到以下输出（注意粗体部分的变化）：

```
The current default is: Green
My favorite color is: Green
The default color is updated to Blue.
My favorite color is: Blue
The current default is: Green
```

请注意，尽管 `Color` 类的一个实例更改了其默认颜色，但类变量的值保持不变。

你可以看到类方法可以访问类属性并修改它们。相反，由于静态方法没有像 `cls` 这样的隐式第一个参数，它无法修改类级变量。静态方法也不接受 `self` 参数。因此，你可以将静态方法用作不需要实例数据或类级数据的工具方法。

最后，尽管实例方法可以访问属性并修改它们，但这些更改是特定于实例的。因此，如果你需要修改类级数据，必须选择类方法。

**作者注：** 你可以从 Apress 网站下载 `app1_d04_investigation_continued.py` 来执行我们刚刚讨论的程序。

在结束这个讨论之前，我想让你注意以下来自 [内置函数 – Python 3.​13.​3 文档](https://docs.python.org/3/library/functions.html%2523classmethod) 的陈述：

> 类方法可以在类上调用（例如 `C.f()`），也可以在实例上调用（例如 `C().f()`）。除了其类之外，实例被忽略。如果为派生类调用类方法，则派生类对象将作为隐含的第一个参数传递。

当你在处理继承时，这是一条有用的信息。为了说明，让我们考虑以下程序，其中我使用对象调用不同的方法。（我知道使用对象调用类方法和静态方法可能看起来不寻常。但为了讨论，让我们这样做。）

```python
class Parent:
    def instance_method(self):
        print(f"The instance method is called.{self}")
    @staticmethod
    def static_method():
        print("The static method is called.")
    @classmethod
    def class_method(cls):
        print(f"The class method is called.{cls}")

class Child(Parent):
    """ This is a Child class."""
    pass

# Creating an object from the Parent class
sample_object = Parent()
sample_object.instance_method()
# Parent.static_method()
sample_object.static_method() # Also ok
# Parent.class_method()
sample_object.class_method() # Also ok

print("*"*20)

# Using the Child class object now,
sample_object = Child()
sample_object.instance_method()
# Child.static_method()
sample_object.static_method() # Also ok
# Child.class_method()
sample_object.class_method() # Also ok
```

**作者注：** 你可以从 Apress 网站下载 `app1_d05_class_method_contd.py` 来执行此程序。

以下是我电脑上的示例输出：

```
The instance method is called.
The static method is called.
The class method is called.
********************
The instance method is called.
The static method is called.
The class method is called.
```

通过查看这个输出，你可以判断是 `Parent` 类对象调用了类方法，还是派生类对象调用了它。当你制作高级应用程序时，你会发现这种机制很有用。但静态方法不会提供任何此类信息。这是类方法和静态方法之间的另一个重要区别。

最后，从这个输出中，你可以看到在幕后：

*   `sample_object.instance_method()` 的调用将代码转换为 `instance_method(sample_object)`。

*   `sample_object.static_method()` 的调用转换为 `static_method()`。这意味着函数调用中没有添加额外的参数。

*   `sample_object.class_method()` 的调用转换为 `class_method(type(cls))`。

#### 结论

类方法和静态方法都绑定到类，而不是对象。你不需要使用类名来调用实例方法。然而，通常你会使用类名来调用类方法或静态方法。