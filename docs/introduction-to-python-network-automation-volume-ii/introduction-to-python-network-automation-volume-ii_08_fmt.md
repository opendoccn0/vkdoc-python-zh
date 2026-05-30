# 8. 升级多台 Cisco IOS 路由器

本章探讨了如何升级多台 Cisco IOS 路由器，并通过真实场景的视角深入研究了 Python 网络自动化。首先，我们审视了面向对象编程（OOP）在网络领域的应用，接着讨论了主动补丁管理策略以及强化网络安全的零信任方法。本章引导读者通过动手实践，在后续章节中利用 Cisco Catalyst 8000v IOS XE 软件创建用于 IOS 升级任务的虚拟路由器。内容涵盖软件的下载、在 VMware Workstation 上的安装，以及对 Cisco 设备升级 IOS（XE/XR）复杂过程的详细讨论。此外，还概述了 Cisco IOS 升级过程中不可或缺的任务。本章最后以一个全面的总结收尾，概括了整章的关键知识点和见解。

![](img/563130_2_En_8_Figa_HTML.jpg)

一系列标记为 1 到 5 的方框。一个盘成箭头形状的蛇形图标位于 4 的上方。

## 赋能 Python 网络自动化：揭示 OOP 与真实场景

在本章中，你需要理解一些概念和主题，以便为接下来的三章做好准备。我希望你最初对 Python 网络自动化之旅的热情没有在途中消退太多。如果你觉得前面的章节很有趣，那太棒了。然而，你很可能遇到了一些障碍和需要进一步关注的领域。每一章都旨在赋予你新的 IT 技能。准备好迎接本书中最激动人心的四章吧！通过本书，你已经掌握了各种 IT 系统管理技能，现在你来到了这里。Python 和许多其他流行的编程语言一样，属于面向对象编程语言。我特意将面向对象编程（OOP）的讨论留到现在，因为我知道深入探讨它对于 Python 初学者来说可能显得令人生畏。在本章中，我提供了一个实际示例，演示了 OOP 如何在真实工作场景中应用，让你能立即将 OOP 概念与你的工作联系起来。之后，你将探索如何在脚本中使用用户 ID 和密码输入来实现基本流程控制。在许多场景中，可能没有安全的密码库，你经常会发现自己需要编写交互式代码，要求用户在你开发的应用程序中输入他们的用户 ID 和密码。本章包含了一个关于为什么 IOS 升级对于保护企业网络至关重要的有意义的讨论。作为最后一项任务，你将在 VMware Workstation 上安装并配置两台 Cisco Catalyst 8000v 路由器，为第 9 章和第 10 章的 IOS 升级工具开发做好准备。最后，但对接下来的三章至关重要的一点是，在本章末尾，你将深入讨论 Cisco 互联网操作系统（IOS）升级的手动流程以及将其编写成 Python 代码行的策略。值得一提的是，自 90 年代初以来，Cisco 已确立自己作为企业网络标准的首选地位。在我们的课程中，我们使用 Cisco IOS 升级作为案例研究来教授升级流程，但其底层概念普遍适用于其他网络供应商。

### 将 OOP 概念应用于你的网络

到目前为止，我还没有讨论过 Python 中的面向对象编程（OOP）。即使对 OOP 了解不多，你的 Python 脚本也能正常运行。然而，中高级 Python 用户在优化脚本时，常常强调 Python 是一种 OOP 语言。因此，你必须充分利用 OOP 概念。与另一种流行的 OOP 语言 Java 一样，你需要了解四个基本概念：封装、抽象、继承和多态。OOP 旨在更好地绑定数据，从而消除大量重复，使相同的代码可以在同一程序或应用中重复使用。

让我们快速了解基础知识，然后通过一个使用路由器和交换机的 OOP 示例，来看看 OOP 的实际应用。我会将理论部分尽量精简，并直接进入实践示例，以帮助你更好地理解 OOP 概念。

*   **面向对象编程**：从 OOP 的角度来看，一切都被视为对象。C 语言被称为面向过程的编程语言，因为它基于按功能顺序运行的进程来执行。另一方面，在 OOP 中，对象之间相互关联并连接起来以运行程序。OOP 将任何事物都视为对象，并认为它们通过某种关系相互连接。

*   **对象**：顾名思义，OOP 中的对象就是一个事物。例如，一个人或一个机器人可以被视为一个对象，一本书或一台路由器也是一个对象。因为同一型号的路由器（或交换机）外观相同，所以每台路由器都可以被称为一个对象。如果你掉落一把螺丝刀并在其中一台路由器上留下凹痕，这并不会在其他路由器上造成凹痕。具有相似特征或特性的对象属于同一对象组，这意味着它们可以被分组。在同一公共组中，相同对象之间的某些特征相同或相似。尽管每个人都是独一无二的，但根据 Python OOP 概念，人类也可以被视为对象。

*   **类**：人们通常拥有几乎相同的属性，例如两只眼睛、一个鼻子、一张嘴、手、脚以及其他身体部位。书籍也具有相同的属性，例如书名、作者、出版商和出版日期。来自不同供应商的交换机仍然具有相似的属性，例如交换机型号、序列号、机架单元尺寸和以太网端口。类由对象（例如人、书籍和交换机）共有的公共属性集合来定义。

*   **抽象**：此概念指的是仅向用户展示必要的属性，并隐藏不必要的对象。例如，类中的一个复杂函数向用户隐藏（抽象）了详细信息，这样用户就可以在抽象的基础上实现逻辑，而无需理解实际函数，甚至无需考虑该类的所有隐藏复杂性。

*   **封装**：此概念指的是将数据以及操作数据的方法绑定到一个单元中的思想。同样，类是封装的一个绝佳示例，因为类内部的对象保持其状态私有且不可直接访问。相反，对象的状态是通过调用一系列公共函数的方法来访问的。

*   **多态**：此过程涉及以多种方式使用单个运算符，在服务于不同用例的同时保持单一形式。一个贴切的类比是笔：尽管被归为同一类别，但笔根据其预期用途而有显著差异。例如，有些笔用于记笔记，而另一些则擅长绘画和艺术创作。类似的原理也适用于网络设备。存在各种各样的网络设备，每种设备都旨在实现不同的功能。路由器处理路由，交换机管理交换，防火墙加强安全措施，光纤通道交换机专用于存储区域网络（SAN）连接，这样的例子不胜枚举。尽管它们角色各异，但都被归类为网络设备。

*   **继承**：这是从现有类创建新类的过程。想想父母与孩子以及孩子与父母的关系；如果你出生在一个家庭，你的父母是你的亲生父母，那么你和你的兄弟姐妹作为孩子，会继承父母双方的特征。如果你创建一个新类，它派生自并与现有类相关联，那么新类将继承旧类的特征。

现在，基本的 OOP 理论已经介绍完毕，你可以使用路由器和交换机的示例来编写类，并更好地理解 OOP 风格的编码。随着你的应用程序变得越来越复杂，OOP 在绑定数据方面的强大功能将真正显现出来。让我们看一个真实的例子。要完成此任务，请打开 Python 解释器，并跟随解释器中的内容进行阅读和操作。

| **#** | **任务** |
| --- | --- |
| ① | 打开你的 Python 解释器，跟着输入命令。你将构建路由器和交换机的类，它们共享相似的属性，但在功能或特性上有所不同。在此示例中使用继承，你可以将 `def init` 方法合并或迁移到父类中。在 `Router` 和 `Switch` 类中，你会注意到序列号、主机名、管理 IP 地址、型号和设备类型等属性。`init` 是一个保留方法，在 OOP 中被称为构造函数，用于初始化类的属性。类中的 `self` 一词表示类的实例，允许访问其属性和方法。它将属性与提供的参数绑定，类似于 Java 中的 `@` 语法，为类、方法和变量添加了一个独特的属性。 |

```python
class Router:
    def __init__(self, serialnumber, hostname, ipaddress, modelnumber, devicetype):
        self.serialnumber = serialnumber  # 12 位十六进制数
        self.hostname = hostname
        self.ipaddress = ipaddress  # 格式 1.0.0.X - 254.254.254.XXX
        self.modelnumber = modelnumber
        self.devicetype = devicetype
    def process(self):
        print("数据包路由")

class Switch:
    def __init__(self, serialnumber, hostname, ipaddress, modelnumber, devicetype):
        self.serialnumber = serialnumber  # 12 位十六进制数
        self.hostname = hostname
        self.ipaddress = ipaddress  # 格式 1.0.0.X - 254.254.254.XXX
        self.modelnumber = modelnumber
        self.devicetype = devicetype
    def process(self):
        print("数据包交换")
```

`Router` 和 `Switch` 类处理数据包处理；一个执行数据包路由，另一个执行数据包交换。`process` 函数封装了它们各自的功能。恭喜，你已经成功为网络设备建立了你的第一个类！

## ② 跟着输入命令。首先创建一个名为 `Devices` 的父类，类似于步骤 1 中介绍的 `Router` 和 `Switch` 类。`Devices` 类镜像了 `Router` 和 `Switch` 类的属性，因此请相应地复制 `Devices` 类。此外，添加一个名为 `show` 的新函数，用于在调用时显示信息。

```python
class Devices:
    def __init__(self, serialnumber, hostname, ipaddress, modelnumber, devicetype):
        self.serialnumber = serialnumber  # 12 位十六进制数
        self.hostname = hostname
        self.ipaddress = ipaddress  # 格式 1.0.0.X - 254.254.254.XXX
        self.modelnumber = modelnumber
        self.devicetype = devicetype

    def show(self):
        # 显示所有属性
        print(f"{self.serialnumber},{self.hostname},{self.ipaddress},{self.modelnumber},{self.devicetype}")
```

## ③ 现在创建三个类：`Router`、`Switch` 和 `Firewall`。确保每个设备类型类都继承自 `Devices` 类。通过继承父类 `Devices`，所有三个类都获得了它们共享的属性。注意这种方法如何简化你的代码；你在父类中建立了一组属性，这些属性统一应用于子类。

```python
class Router(Devices):
    def process(self):
        print("数据包路由")

class Switch(Devices):
    def process(self):
        print("数据包交换")

class Firewall(Devices):
    def process(self):
        print("数据包过滤")
```

## ④ 接下来，创建三个变量——每个子类一个——如下所示：

```python
rt1 = Switch("001122AABBCC", "RT01", "1.1.1.1", "C4431-K9", "RT")
sw1 = Router("001122DDEEFF", "SW02", "2.2.2.2", "WS-3850-48T", "SW")
fw1 = Firewall("003344ABCDEF", "FW02", "3.3.3.3", "PA-5280", "FW")
```

## ⑤ 在你的 Python 解释器中，执行以下命令以检索设备信息。从父类 `Devices` 继承的 `show()` 方法将自动显示详细信息。虽然此示例在解释器中展示，但你也可以将其集成到你的代码中，或下载 `oop1.py` 并作为脚本运行。恭喜，你已经完成了 OOP 类继承的学习。

```python
>>> rt1.show()
001122AABBCC,RT01,1.1.1.1,C4431-K9,RT
>>> sw1.show()
001122DDEEFF,SW02,2.2.2.2,WS-3850-48T,SW
>>> fw1.show()
003344ABCDEF,FW02,3.3.3.3,PA-5280,FW
```

这些命令将展示每种设备类型——`Router`、`Switch` 和 `Firewall`——的详细信息，反映了从 `Devices` 类继承的属性。

## ⑥ 现在，你将通过构建分层类来加深对 OOP 的理解，这些类可应用于现实场景。以下示例展示了一个分层结构，从顶层类 `Pynetauto_co` 开始，代表你的公司。接下来是一个名为 `Cisco` 的子类，代表你公司网络设备的供应商。在层次结构的下方，你有 `Devices` 类，而在 `Devices` 内部嵌套了两个子类——`Router` 和 `Switch`。这种继承结构类似于瀑布，自上而下组织。在文本编辑器（如 Notepad 或 Nano）中，创建或修改 `oop_task1.py` 脚本，如下所示：

```python
class Pynetauto_co:
    "Cisco, HP, Juniper, Arista 的父类"
    def __init__(self, companyname):
        self.companyname = companyname

    def PrintInfo_P1(self):
        print("Pynetauto 公司")

class Cisco(Pynetauto_co):
    "Switch, Router 和 Firewall 的父类"
    def __init__(self, vendor):
        self.Vendor = vendor

    def PrintInfo_P2(self):
        print("Cisco")

class Devices(Cisco):
    "Switch, Router 和 Firewall 的父类"
    def __init__(self, serialnumber, hostname, ipaddress, modelnumber, devicetype):
        self.serialnumber = serialnumber  # 12 位十六进制数
        self.hostname = hostname
        self.ipaddress = ipaddress  # 格式 1.0.0.X - 254.254.254.XXX
        self.modelnumber = modelnumber
        self.devicetype = devicetype

    def show(self):
        print(f"{self.serialnumber},{self.hostname},{self.ipaddress},\
{self.modelnumber},{self.devicetype}")

class Router(Devices):
    def process(self):
        print("数据包交换")

class Switch(Devices):
    def process(self):
        print("数据包路由")

rt3 = Router("000111222222", "RT03", "2.2.2.2", "C4351/K9", "RT")
sw3 = Switch("000111222111", "SW03", "1.1.1.1", "WS-3850-48T", "SW")

rt3.PrintInfo_P1()
rt3.PrintInfo_P2()
rt3.show()

sw3.PrintInfo_P1()
sw3.PrintInfo_P2()
sw3.show()
```

## ⑦ 在 Python 中运行此脚本将产生以下输出：

```
Pynetauto 公司
Cisco
000111222222,RT03,2.2.2.2,C4351/K9,RT
Pynetauto 公司
Cisco
000111222111,SW03,1.1.1.1,WS-3850-48T,SW
```

此输出展示了分层类的结构及其属性。将脚本保存为 `oop_task1.py` 并在 Python 中执行，以观察继承结构和输出。

OOP 提供了整合数据和简化代码的框架，提供了一种清晰有序的方法。当面对许多共享共同属性的对象时，OOP 成为一个有价值的工具，使你免于单独定义每个对象的属性。此外，在数据框或 SQL 结构中进行数据操作的场景中，OOP 的结构被证明有助于在 Python 脚本中高效地管理和处理数据。现在，让我们快速进入下一个主题。

## 管理流程控制与用户输入：UID、密码及信息收集

本节将深入探讨一个实用且引人入胜的方面。在编写 Python 应用程序时——无论是交互式还是非交互式——控制用户输入变得至关重要。确保用户输入与脚本的预期完全一致，能让你掌控脚本的执行流程。例如，提示用户输入是或否会带来四种可能的情况：输入 `yes` 或 `y`、输入 `no` 或 `n`、输入指定选项以外的内容，甚至不提供任何输入。将正则表达式引入用户输入，可以让你缩小可接受信息的范围，并拒绝任何不匹配的变量值。虽然接下来的示例将演示这一技巧，但让我们先从对“是/否”用户输入场景的有趣探索开始。稍后，你将完善这个脚本，探索它如何显著改变 Python 脚本的流程，以及改进如何提升一个简单的脚本。最初的脚本侧重于使用“是/否”脚本创建一个用户名和密码输入应用程序。

| **#** | **任务** |
| --- | --- |

### 示例一：基础 `if ~ else` 语句

以下是一个使用 `if ~ else` 语句的简单“是/否”用户输入示例。创建一个名为 `yes_or_no1.py` 的新 Python 脚本并运行它。这个脚本存在一些缺陷，但您将改进这个最初的输入脚本，使其在您的实际 Python 应用程序中发挥作用。在您的服务器上创建一个单独的目录，并创建您的第一个脚本，如下所示：

```bash
jdoe@u22s1:~$ mkdir ch8_user_input && cd ch8_user_input
jdoe@u22s1:~/ch8_user_input$ nano yes_or_no1.py
jdoe@u22s1:~/ch8_user_input$ cat yes_or_no1.py
```

```python
def yes_or_no():  # 创建名为 yes_or_no 的函数
    yes_or_no = input("Enter yes or no : ")  # 请求用户输入
    yes_or_no = yes_or_no.lower()  # 将所有输入字符转换为小写
    if yes_or_no == "yes":  # 如果答案是 'yes'，则执行以下操作
        print("Oh Yes!")
    else:  # 如果答案是 'no' 或其他输入，则执行以下操作
        print("Oh No!")

yes_or_no()  # 运行函数
```

运行上述脚本并提供输入后，每个响应的输出应如下所示。这段 Python 代码非常基础。思考一下您可以在哪些方面改进这个脚本。

```bash
jdoe@u22s1:~/ch8_user_input$ python yes_or_no1.py
Enter yes or no : Yes
Oh Yes!
jdoe@u22s1:~/ch8_user_input$ python yes_or_no1.py
Enter yes or no : no
Oh No!
jdoe@u22s1:~/ch8_user_input$ python yes_or_no1.py
Enter yes or no : maybe
Oh No!
```

### 示例二：改进输入处理

第一个示例存在以下缺陷：
a. 没有考虑用户的缩写响应，例如用 `y` 表示 `yes`，用 `n` 表示 `no`。
b. 无响应和错误响应被视为相同响应。

现在您将纠正上述问题，看看能否迭代这段简单的代码并使其变得更好。将您的代码文件命名为 `yes_or_no2.py`。

```bash
jdoe@u22s1:~/ch8_user_input$ nano yes_or_no2.py
```

```python
def yes_or_no():
    yes_or_no = input("Enter yes or no : ")
    yes_or_no = yes_or_no.lower()
    if yes_or_no == "yes" or yes_or_no == "y":  # 接受缩写响应
        print("Oh Yes!")
    elif yes_or_no == "no" or yes_or_no == "n":  # 接受缩写响应
        print("Oh No!")
    else:  # 对于任何其他响应，打印以下语句
        print("You have not entered the correct response.")

yes_or_no()
```

预期的输出示例如下所示，但您仍然可以进一步改进：

```bash
jdoe@u22s1:~/ch8_user_input$ python yes_or_no2.py
Enter yes or no : y
Oh Yes!
jdoe@u22s1:~/ch8_user_input$ python yes_or_no2.py
Enter yes or no : no
Oh No!
jdoe@u22s1:~/ch8_user_input$ python yes_or_no2.py
Enter yes or no : maybe
You have not entered the correct response.
```

### 示例三：使用循环验证输入

为了将响应限制为“是”或“否”，并持续提示用户，直到获得其中一个有效响应，您必须控制脚本的流程。如何实现这一点？脚本的哪一部分需要修改以确保得到“是”或“否”的响应？有多种方法可以实现这一点，在 Python 编码中，没有绝对的正确或错误答案——只有最佳建议。下一个示例有助于实现此目标。

在接下来的示例中，使用了一个简单的预期答案列表。脚本仅在收到这些预定义值之一作为响应时才会继续。持续提示用户直到收到正确响应，传达了期望“是”或“否”响应的意图。

```bash
jdoe@u22s1:~/ch8_user_input$ nano yes_or_no3.py
```

```python
def yes_or_no():
    yes_or_no = input("Enter yes or no : ")
    yes_or_no = yes_or_no.lower()
    expected_response = ['yes', 'y', 'no', 'n']  # 预期的响应
    while yes_or_no not in expected_response:  # 持续提示，直到给出 'yes' 或 'no' 响应
        yes_or_no = input("Expecting yes or no : ")
    if yes_or_no == "yes" or yes_or_no == "y":  # 'yes' 或 'y' 的操作
        print("Oh Yes!")
    else:  # 'no' 或 'n' 的操作
        print("Oh No!")

yes_or_no()
```

预期的输出应类似于以下内容，并且响应需要满足条件才能退出 `while` 循环。否则，将反复提示用户输入正确的响应。这展示了一种有前景的方法，但您可以在哪里应用这段代码？下一个示例将探讨一个真实场景及其实际实现。

```bash
jdoe@u22s1:~/ch8_user_input$ python yes_or_no3.py
Enter yes or no : Y
Oh Yes!
jdoe@u22s1:~/ch8_user_input$ python yes_or_no3.py
Enter yes or no : NO
Oh No!
jdoe@u22s1:~/ch8_user_input$ python yes_or_no3.py
Enter yes or no : maybe
Expecting yes or no : maybe
Expecting yes or no : yes
Oh Yes!
```

### 示例四：收集网络管理员凭据

以下脚本收集两组网络管理员 ID 和密码。首先，获取第一位管理员的凭据，然后询问第二位管理员的凭据是否相同。如果回答是 `yes` 或 `y`，则用户 ID 和密码相同。如果回答是 `no` 或 `n`，则收集第二组用户 ID 和密码。

```bash
jdoe@u22s1:~/ch8_user_input$ nano yes_or_no4.py
```

```python
from getpass import getpass

def get_credentials():
    # 提示输入并返回 username1 和 password1
    username1 = input("Enter Network Admin1 ID: ")  # 请求输入用户名 1
    password1 = getpass("Enter Network Admin1 PWD: ")  # 请求输入密码 1
    print("Username1 :", username1, "Password1 :", password1)  # 打印用户名和密码

    # 提示输入 username2 和 password2
    yes_or_no = input("Network Admin2 credentials same as Network Admin1 credentials? (Yes/No): ").lower()  # 询问网络管理员 2 的凭据是否与管理员 1 相同
```


|   | `expected_response = ['yes', 'y', 'no', 'n']` `# 期望这四个响应中的任何一个`
`while yes_or_no not in expected_response:` `# 持续提示，直到给出 'yes' 或 'no' 响应`
`yes_or_no = input("Expecting yes or no : ")`
`if yes_or_no == "yes" or yes_or_no == "y":` `# 如果是 'yes' 或 'y'，凭据与管理员 1 相同`
`username2 = username1`
`password2 = password1`
`print("Username2 :", username2, "Password2: ", password2)` `# 打印用户名和密码`
`else:` `# 如果是 'no' 或 'n'，请求输入管理员 2 的用户名和密码`
`username2 = input("Enter Network Admin2 ID : ")`
`password2 = getpass("Enter Network Admin2 Password : ")`
`print("Username2 :", username2, "Password2 :", password2)` `# 打印用户名和密码`
`get_credentials()`

运行脚本以测试用户 ID 和密码收集脚本。预期的输出应类似于以下输出。您认为您可以迭代这个脚本并改进它吗？让我们看看最后一个示例。

```
jdoe@u22s1:~/ch8_user_input$ python yes_or_no4.py
Enter Network Admin1 ID: hugh
Enter Network Admin1 PWD: ***********
Username1 : john Password1 : password1
Network Admin2 credentials same as Network Admin1 credentials? (Yes/No): yes
Username2 : john Password2: password1
jdoe@u22s1:~/ch8_user_input$ python yes_or_no4.py
Enter Network Admin1 ID: hugh
Enter Network Admin1 PWD: *************
Username1 : hugh Password1 : password1
Network Admin2 credentials same as Network Admin1 credentials? (Yes/No): no
Enter Network Admin2 ID : john
Enter Network Admin2 Password : ***************
Username2 : john Password2 : password777
```

| ⑤ | 在这个“是/否”示例的最终迭代中，包含了一个密码验证功能，以确保用户第一次输入的密码与第二次输入的密码匹配。利用 `getpass` 库中的 `getpass` 模块可以在输入时隐藏密码。添加此密码验证功能可最大限度地降低输入错误密码的可能性。

```
jdoe@u22s1:~/ch8_user_input$ nano yes_or_no5.py
from getpass import getpass

def get_credentials():
    # 提示输入并返回 username1 和 password1
    username1 = input("Enter Network Admin1 ID: ")  # 请求输入用户名 1
    password1 = None  # 将 password1 设置为 None（初始值为 None）
    while not password1:  # 直到给出 password1
        password1 = getpass("Enter Network Admin1 PWD : ")  # 获取 password1
        password1_verify = getpass("Confirm Network Admin1 PWD : ")  # 请求验证
        if password1 != password1_verify:  # 如果 password1 和验证密码不匹配
            print("Passwords do not match. Please try again.")  # 打印此信息
            password1 = None  # 将密码设置为 None 并再次请求输入 password1
    print("Username1 :", username1, "Password1 :", password1)  # 打印用户名和密码

    # 提示输入 username2 和 password2
    yes_or_no = input("Network Admin2 credentials same as Network Admin1 credentials? (Yes/No): ").lower()  # 询问网络管理员 2 的凭据是否与管理员 1 相同
    expected_response = ['yes', 'y', 'no', 'n']  # 期望这四个响应中的任何一个
    while yes_or_no not in expected_response:  # 持续提示，直到给出 'yes' 或 'no' 响应
        yes_or_no = input("Expecting yes or no : ")
    if yes_or_no == "yes" or yes_or_no == "y":  # 如果是 'yes' 或 'y'，凭据与管理员 1 相同
        username2 = username1
        password2 = password1
        print("Username2 :", username2, "Password2 :", password2)  # 打印用户名和密码
    else:  # 如果是 'no' 或 'n'，请求输入管理员 2 的用户名和密码
        username2 = input("Enter Network Admin2 ID: ")  # 请求输入用户名 2
        password2 = None  # 解释同上
        while not password2:  # 解释同上
            password2 = getpass("Enter Network Admin2 PWD : ")  # 解释同上
            password2_verify = getpass("Confirm Network Admin2 PWD : ")
            if password2 != password2_verify:  # 解释同上
                print("Passwords do not match. Please try again.")
                password2 = None  # 解释同上
        print("Username2 :", username2, "Password2 :", password2)  # 打印用户名和密码

get_credentials()
```



您可以理解改进原始代码的迭代过程。一旦您对代码质量感到满意，可以选择将其保存到您的代码仓库并进行文档记录。或者，您可以将其分享给您的团队或在线社区。实际上，Python 编码并不总是充满乐趣；在您的编码工作中，精确性至关重要。通常，您需要多次优化和迭代您的代码。从一个基本脚本开始，然后通过迭代逐步完善它。以下是预期的输出：
```
jdoe@u22s1:~/ch8_user_input$ python yes_or_no5.py
Enter Network Admin1 ID: hugh
Enter Network Admin1 PWD : *************
Confirm Network Admin1 PWD : *************
# 输入了错误的密码
Passwords do not match. Please try again.
Enter Network Admin1 PWD : ***************
Confirm Network Admin1 PWD : ***************
# 输入了正确的密码
Username1 : hugh Password1 : password123
Network Admin2 credentials same as Network Admin1 credentials? (Yes/No): yes
Username2 : hugh Password2 : password123
jdoe@u22s1:~/ch8_user_input$ python yes_or_no5.py
Enter Network Admin1 ID: john
Enter Network Admin1 PWD : ***************
Confirm Network Admin1 PWD : ***************
Username1 : john Password1 : password777
Network Admin2 credentials same as Network Admin1 credentials? (Yes/No): no
Enter Network Admin2 ID: bill
Enter Network Admin2 PWD : ***************
Confirm Network Admin2 PWD : ***************
Username2 : bill Password2 : password888
```

你已完成了一个涉及编写基础 Python 应用程序的练习，并通过迭代引入新功能和想法来增强代码。初始代码很少是完美的；即使是最简单的 Python 程序，也需要时间和想象力来完善。现在，你将准备迎接最终实验，并通过探索实际的 IOS 升级任务和流程，为开发一个 IOS 升级应用程序制定策略。

### 主动补丁管理与零信任：塑造网络安全

过去十年间，安全领域经历了重大演变，从一个紧迫的问题转变为预计未来会愈演愈烈的担忧。由云计算、SD-WAN、边缘计算、零信任安全、无服务器框架和微服务（面向服务架构）等进步驱动的 IP 服务连接复杂性，已将企业安全的重要性提升到了前所未有的高度。为了保护企业网络免受外部和内部威胁，零信任安全模型应运而生，它倡导网络和安全工程师采取一种细致入微、不轻信任何事物的方法。在使用企业级技术的中大型组织中，网络基础设施严重依赖于边缘设备，这些设备与来自行业领先供应商（如 Palo Alto PAN-OS、Fortinet FortiGate 和 Cisco Firepower）的强大防火墙协同工作。这些防火墙无缝地促进用户跨不同地理位置和上下文连接到各种 IP 服务。黑客入侵企业和政府网络的事件变得越来越频繁，导致网络和安全工程师在假设安全漏洞持续存在的情况下开展工作。这种认识推动了零信任安全协议在各行各业的广泛采用。

自零信任安全概念提出以来，主动操作系统补丁管理已成为核心焦点，成为众多首席技术官、网络运营经理和企业主不可否认的优先事项。这种高度的关注凸显了主动操作系统升级在当今动态 IT 环境中的关键作用。其主要目标是主动降低与漏洞和网络攻击相关的风险，确保采取主动姿态，并避免不必要的媒体关注、声誉受损和尴尬局面。十年前，网络工程师主要是在通用漏洞披露（CVE）公布后，被动地应对平台中的漏洞。如今，各组织在使用不同供应商产品进行主动补丁管理方面处于不同阶段。有些组织可能仍在与缺乏支持和更新的生命周期结束系统作斗争，而另一些组织则拥有尖端技术，并使其操作系统与补丁管理计划保持精确一致。这些差异通常源于支持每个组织 IT 基础设施的团队所采用的不同方法和能力。

由 CVE 计划整理的 CVE 数据库，汇集了来自不同来源的信息，确保全面覆盖系统和应用程序中的漏洞。每个 CVE 条目都是针对影响服务、软件或平台的已识别漏洞的唯一标识符，网络供应商和企业都严重依赖它来获取公开可用的安全信息。近年来，企业已转向主动措施，拥抱零信任安全和主动补丁管理策略。升级关键企业网络设备（无论是硬件形式还是虚拟形式）的操作系统，现在已成为网络工程师的一项基本职责。

## 路由器 IOS 升级实验准备

在 GNS3 上使用旧版 IOS 或 IOSvL3 镜像进行 IOS 升级的一个问题是其对重新加载的支持有限，与硬件或受支持虚拟环境上的真实 IOS 软件相比，这是一个缺点。为了应对 IOS 升级场景，有两种选择：获取真实硬件，或在虚拟环境中找到合适的虚拟 IOS XE 镜像进行升级。虽然我在本书中承诺无需昂贵的供应商硬件即可进行模拟和实践，但升级 Cisco IOS 确实需要真实硬件或在类似生产环境中受支持的虚拟 IOS XE 镜像。

这里值得注意旧版 Cisco IOS 与新版 Cisco IOS XE 软件之间的区别。Cisco IOS 是一个单体系统，而 IOS XE 是基于 Linux 内核的模块化版本，两者都用于管理 Cisco 网络设备。IOS XE 提供了增强的功能——模块化、更高的弹性以及对 SDN 功能的支持。

虚拟化的 Cisco 路由器和交换机缺乏物理组件，如主板、端口、电源和冷却风扇，它们作为逻辑部分运行。尽管 IOSvL2 交换机模拟了某些交换方面，但它们缺乏对 LAN 交换的完整 ASCII 支持。虽然 IOSvL3 路由器提供了许多用于测试路由概念的功能，但它不支持真实的 IOS XE 升级。

要在没有实际硬件的情况下使用 Python 脚本模拟 IOS/IOS XE 升级，利用虚拟边缘路由器 Cisco Catalyst 8000v 是你能获得的最接近真实场景的选择，因为这些设备用于生产边缘网络。在第一版中，使用了两个 Cisco CSR 1000v 云路由器。该设备现已达到生命周期终点（EoL），因此，在本版中，使用 Cisco Catalyst 8000v 进行 IOS 升级应用程序开发。为了练习 IOS XE 升级，你需要两个具有不同文件扩展名类型（`.ova` 和 `.bin`）的不同版本，稍后将对此进行说明。

不幸的是，该软件是 Cisco 专有的，作者或出版商无法公开分享。你必须通过推荐渠道获取软件进行练习。或者，如果无法获得 Catalyst 8000v IOSXE 镜像，你仍然可以使用较旧的 CSR 1000v IOS-XE，甚至可以考虑在 eBay 上以每个 20 美元的价格购买两台过时的 Cisco 2621XM/2651XM 路由器来模拟路由器升级。我还建议刚入门的网络工程师在购买路由器的同时购买四台较旧的交换机用于学习。

即使时代变了，使用实际硬件可以学习到当今培训课程中无法教授的、基础设施管理的各个方面。虽然大多数网络工程师需要接触 OSI 模型 L5 到 L7 层的技术，但传统网络工程师的优势确实在于他们对 OSI 模型 L1 到 L4 层的专业知识。即使在云计算时代，物理连接仍然至关重要。如果你在 2024 年是一名网络学生或工程师，你必须涵盖所有 OSI 层的技术，并投入时间学习 L7 层，就像你正在通过本书所做的那样。让我们顺应当前趋势，与开发者一起变得更具竞争力，不要有“但是”或“如果”。

### Cisco Catalyst 8000v IOS XE 软件与下载

为准备本实验，您需要下载一组 Cisco Catalyst 8000v IOS XE 文件。请密切关注并记录这组文件中包含的不同文件扩展名，以备最终实验使用。首先，要创建虚拟机（路由器），您需要扩展名为 `.ova` 的文件，具体来说是用于路由器安装的 VMware ESXi7.0/8.0 虚拟机模板。要练习 IOS 升级，您需要最新的 IOS XE 文件，其扩展名为 `.bin`。本书中使用的示例文件的详细信息见表 8-1。您的软件版本无需与此处推荐的版本完全一致，只要一个文件是 `.ova` 格式，另一个文件是 `.bin` 格式且具有更高的 IOS XE 版本号即可。

表 8-1

本章使用的 Catalyst 8000v IOS XE 文件

| 项目 | 起始 IOS XE 详情 | 目标 IOS XE 详情 |
| --- | --- | --- |


| 版本（序列） | Bengaluru-17.6.3a | Bengaluru-17.6.5a |
| --- | --- | --- |
| 文件名 | `c8000v-universalk9.17.06.03a.ova` | `c8000v-universalk9.17.06.05a.bin` |
| 发布日期 | 2022 年 4 月 18 日 | 2023 年 10 月 28 日 |
| 最低内存 | DRAM 4096 Flash 8192 | DRAM 4096 Flash 8192 |
| 文件大小 | 844.25 MB | 770.79 MB |
| MD5 值 | 09b8f40158f79b793690bad8a534ad0e | 13f0161a50210f2f21618fc59c5f5343 |

您可能已经注意到，苛刻的最低内存和闪存大小要求使得在 GNS3 环境中运行 Cisco 8000v Edge 路由器颇具挑战性。因此，您将把这些路由器作为虚拟机安装在 VMware Workstation 17 Pro 上，设置两台 8000v 虚拟机。网络自动化的优势在于其能够跨多个设备或应用程序运行。因此，您将在 VMware Workstation 上创建两台虚拟 Catalyst 8000v 路由器虚拟机，总共消耗 8GB 内存。与重启仿真受限的 GNS3 设置不同，您将导入 `.ova` 文件并在 VMware Workstation 17 Pro 上创建两台 Cisco IOS XE 路由器。这样，您就可以通过在同一 IOS XE 序列内过渡到最新的 `.bin` 文件来模拟 IOS 升级。虽然此实验设置不会广泛测试路由概念，但它足以模拟 IOS 升级，并有助于开发用于端到端 IOS 升级场景的功能性 Python 应用程序。

如果您拥有有效的 Cisco 服务合同并有权访问正确的 Cisco 软件，请登录下载实验练习所需的文件（见图 8-1）。这些文件不必完全匹配。如果您更倾向于为 Catalyst 8000v 选择其他 IOS XE 序列，请下载本实验所需的文件。

![img/563130_2_En_8_Fig1_HTML.jpg](img/563130_2_En_8_Fig1_HTML.jpg)

一个网页界面的截图，列出了可供下载的各种软件版本。每个条目都包含文件信息、发布日期和大小。

图 8-1

从 Cisco 软件下载站点下载的 Catalyst 8000v IOS XE

### 在 VMware Workstation 上安装 Cisco Catalyst 8000v

在 VMware Workstation 17 上安装 Catalyst 8000v 与您之前安装 GNS3 VM 的 `.ova` 文件并无不同。但这次，您将创建两台虚拟机，而不是一台。此外，对于本实验，您可以完全关闭 GNS3，但仍需保持 Python 服务器 `u22s1` 处于开机状态，以便进行登录和连接测试。一旦您构建好虚拟路由器，您将使用最简配置对两台路由器进行配置，然后继续进行 IOS 升级应用程序的开发（见图 8-2）。

![img/563130_2_En_8_Fig2_HTML.jpg](img/563130_2_En_8_Fig2_HTML.jpg)

一个实验设置的网络拓扑图，包含一台运行 Windows 11 的主机 PC，连接到互联网和一个 VMware 虚拟化网络。该网络包括以太网连接、NAT 设备以及 V M net 8 网段内的两台虚拟机 c 8 k v 01 和 c 8 k v 02。

图 8-2

第 8 章实验设备

现在，请按照以下任务安装 `c8kv01` 和 `c8kv02` 虚拟路由器。Catalyst 8000v 的安装过程非常简单。

| **#** | **任务** |
| --- | --- |
| ① | 要创建虚拟机，首先打开 VMware Workstation 的主窗口，选择“文件” ➤ “打开”。然后进入 `Downloads` 文件夹，选择 `c8000v-universalk9.17.06.03a.ova` 文件（见图 8-3）。![img/563130_2_En_8_Fig3_HTML.jpg](img/563130_2_En_8_Fig3_HTML.jpg)VMware Workstation 界面截图，显示一个“打开”对话框，其中 `Downloads` 文件夹中高亮显示了 Catalyst 8000v 的 `c8000v-universalk9.17.06.03a.ova` 文件。图 8-3VMware Workstation，选择 Catalyst 8000v .ova 文件 |
| ② | 对于第一个虚拟路由器，将此设备命名为 `c8kv01`。创建第二个虚拟路由器时，只需将路由器名称的最后一位数字改为 `2`，即 `c8kv02`。见图 8-4。![img/563130_2_En_8_Fig4_HTML.jpg](img/563130_2_En_8_Fig4_HTML.jpg)VMware Workstation 17 上“导入虚拟机”界面的截图。一个对话框显示了为新虚拟机输入的名称 `c8kv01` 和存储路径。图 8-4c8kv01，为新路由器命名 |
| ③ | 将“部署选项”设置保留为“小型”，然后点击“下一步”按钮。见图 8-5。![img/563130_2_En_8_Fig5_HTML.jpg](img/563130_2_En_8_Fig5_HTML.jpg)VMware Workstation 17 的“导入虚拟机”界面中“部署选项”部分的截图，包含不同大小的选项。底部有一个“选项描述”字段，详细说明了所选选项所需的硬件配置文件。图 8-5c8kv01，部署选项 |
| ④ | 要导入虚拟路由器，您需要填写以下属性。在图形用户界面上配置这些属性与通过命令行界面配置这些设置是相同的。只需点击“导入”按钮即可创建您的第一个虚拟路由器（见图 8-6）。![img/563130_2_En_8_Fig6_HTML.jpg](img/563130_2_En_8_Fig6_HTML.jpg)VMware Workstation 17 中“导入虚拟机”对话框的截图，包含用于配置虚拟路由器的字段：路由器名称、登录用户名、域名、控制台密码和网络设置。该对话框有“帮助”、“返回”和“导入”按钮。图 8-6c8kv01，导入虚拟机属性 |
| ⑤ | 让路由器完成其安装过程，等待大约五到七分钟，直到它完成整个安装流程。您可能需要等待三到五分钟，以便虚拟机导入到工作站。给予足够的时间，路由器导入将完成，如下所示。导入完成后，立即登录并检查接口状态（见图 8-7）。![img/563130_2_En_8_Fig7_HTML.jpg](img/563130_2_En_8_Fig7_HTML.jpg)命令行界面截图，指示安装过程已完成。已输入命令 `show ip interface brief`，提供了网络接口列表，包含 IP 地址、状态和协议等详细信息。图 8-7c8kv01，安装完成，运行 `show ip interface brief` 命令 |
| ⑥ | 选中虚拟机 `c8kv01` 后，从主菜单进入“虚拟机”菜单，选择“设置…”选项（见图 8-8）。或者，您可以右键单击 `c8kv01` 虚拟机，进入相同的“设置”窗口。![img/563130_2_En_8_Fig8_HTML.jpg](img/563130_2_En_8_Fig8_HTML.jpg)打开的 VMware Workstation 17 应用程序截图，主窗口标题为 `c8kv01 - VMware Workstation`，并有一个显示系统日志和状态消息的命令提示符窗口。图 8-8c8kv01，打开“设置…” |
| ⑦ | 在“硬件”下，将“网络适配器”配置从“桥接模式（自动）”更改为“NAT 模式：用于共享主机的 IP 地址”（见图 8-9）。![img/563130_2_En_8_Fig9_HTML.jpg](img/563130_2_En_8_Fig9_HTML.jpg)虚拟机配置界面中“网络适配器”设置窗口的截图。选中的选项“NAT 模式：用于共享主机的 IP 地址”表明网络适配器设置为网络地址转换模式。图 8-9c8kv01，将网络适配器（`GigabitEthernet1`）更改为 NAT 模式 |
| ⑧ | 与所有其他 Cisco 路由器一样，这些接口处于管理性 down/down 状态。在启用接口之前，您将快速为 `GigabitEthernet1` 接口分配正确的 IP 地址 `192.168.127.111/24`。因为您的 IOS 升级工具开发只需要一个接口，所以您不必配置其他接口。`c8kv01>` `en` `c8kv01#` `config terminal` `c8kv01(config)#` `interface GigabitEthernet1` `c8kv01(config-if)#` `ip address 192.168.127.111 255.255.255.0` `c8kv01(config-if)#` `no shut` `c8kv01(config)#` `enable secret cisco123` `# 对于 IOS 文件上传很重要` `c8kv01(config-if)#` `end` |
| ⑨ | 现在重复步骤 1-7 来创建 `c8kv02`。您可以通过复制 `c8kv01` 来简单地创建另一个虚拟机，但您将只创建一个全新的虚拟机，因为创建一个新的虚拟路由器只需要几分钟。 |

| ⑩ | 请注意，一旦您创建了第二个虚拟路由器 `c8kv02`，您应该将 `GigabitEthernet1` 接口配置为 `192.168.127.222/24`。`c8kv02>` `en` `c8kv02#` `config terminal` `c8kv02(config)#` `interface GigabitEthernet1` `c8kv02(config-if)#` `ip address 192.168.127.222 255.255.255.0` `c8kv02(config-if)#` `no shut` `c8kv02(config)#` `enable secret cisco123` `# 对于 IOS 文件上传很重要` `c8kv02(config-if)#` `end` |

| ⑪ | 在您的 Windows 主机上，打开 PuTTY SSH 客户端并登录到 `c8kv01` (`192.168.127.111`) 和 `c8kv02` (`192.168.127.222`)。当出现 PuTTY 安全警报提示时，请务必点击“是”按钮以接受设备的主机密钥（见图 8-10）。![](img/563130_2_En_8_Fig10_HTML.jpg)PuTTY 安全警报对话框的截图，警告可能存在安全漏洞。该警告指出主机密钥与 PuTTY 为该服务器缓存的不匹配，并提供了 IP 地址以及不匹配的可能原因。图 8-10 接受 PuTTY 安全警报另外，别忘了向 `u22s11` 服务器以及路由器之间发送一些 ICMP 命令来测试连通性（见图 8-11）。![](img/563130_2_En_8_Fig11_HTML.jpg)两个打开的 PuTTY 窗口的截图，显示了一个用于远程服务器访问的终端模拟器应用程序。两个窗口都显示用户名和密码的登录提示，表明正在尝试使用 IP 地址 `192.168.1.100` 连接到服务器。图 8-11 `c8kv01` 和 `c8kv02`，首次 PuTTY 登录 |

| ⑫ | 为了完成基本配置，您现在将检查域名并为安全密钥交换创建 RSA 密钥。同时，禁用 VTY 线路的超时设置以停止 SSH 会话超时；此功能仅用于实验室环境。通过运行 `write memory` 保存配置。`c8kv01#` `show run &#124; in ip domain` `ip domain name pynetauto.local` `c8kv01#` `conf t` `Enter configuration commands, one per line.  End with CNTL/Z.` `c8kv01(config)#` `crypto key generate rsa` `The name for the keys will be: c8kv01.pynetauto.local` `Choose the size of the key modulus in the range of 512 to 4096 for your` `General Purpose Keys. Choosing a key modulus greater than 512 may take` `a few minutes.` |

|   | How many bits in the modulus [2048]: `2048` `% Generating 2048 bit RSA keys, keys will be non-exportable...` `[OK] (elapsed time was 1 seconds)` `c8kv01(config)#` `line vty 0 15` `c8kv01(config-line)#` `exec-timeout 0` `c8kv01(config-line)#` `end` `c8kv01#` `write memory` `Building configuration...` `[OK]` |

| ⑬ | 在 `c8kv02` 上重复相同的任务。`c8kv02#` `show run &#124; in ip domain` `ip domain name pynetauto.local` `c8kv02#` `conf t` `Enter configuration commands, one per line.  End with CNTL/Z.` `c8kv02(config)#` `crypto key generate rsa` `The name for the keys will be: c8kv02.pynetauto.local` `Choose the size of the key modulus in the range of 512 to 4096 for your` `General Purpose Keys. Choosing a key modulus greater than 512 may take` `a few minutes.` `How many bits in the modulus [2048]:` `2048` `% Generating 2048 bit RSA keys, keys will be non-exportable...` `[OK] (elapsed time was 1 seconds)` `c8kv02(config)#` `line vty 0 15` `c8kv02(config-line)#` `exec-timeout 0` `c8kv02(config-line)#` `end` `c8kv02#` `write memory` `Building configuration...` `[OK]` |

| ⑭ | 当您对基本配置满意后，为第一个虚拟路由器拍摄快照，如图 8-12 所示。![](img/563130_2_En_8_Fig12_HTML.jpg)VMware Workstation 17 应用程序的截图，显示多个标签页。`c8kv01` 虚拟机被选中并显示为正在运行。一个上下文菜单已打开，包含“电源”、“快照”和“设置”等选项。图 8-12 `c8kv01`，拍摄快照 |

| ⑮ | 第一个路由器的快照拍摄完成后，在第二个虚拟路由器 `c8kv02` 上重复此过程。这些快照是必需的，并且在 IOS 升级应用程序开发过程中会派上用场。拥有最后一个已知良好配置的快照为您的实验室增加了灵活性。 |

| ⑯ | 一旦您安装好两个 Catalyst 8000v 路由器（`c8kv01` 和 `c8kv02`），您就可以进入开发阶段了（见图 8-13）。![](img/563130_2_En_8_Fig13_HTML.jpg)打开的 VMware Workstation 应用程序截图，显示一个虚拟机列表。`c8kv02` 被选中或正在使用中，突出显示了在单个物理机器上同时运行的多个操作系统。图 8-13 `c8kv01` 和 `c8kv02` 已启动并运行 |

您现已安装两台 Cisco Catalyst 8000v 路由器，用于 IOS 升级应用开发。下一节将介绍升级 Cisco IOS 设备的流程。

## Cisco 设备上如何升级 IOS（IOS XE/XR）

在 Cisco 路由器和交换机上升级 Cisco IOS（IOS/IOS XE/IOS-XR）并非易事，尤其是在大量关键业务应用穿越网络时——无论是工作时间还是非工作时间。即使系统和 DevOps 工程师下班，企业路由器和交换机也必须确保终端用户的无缝 IP 连接，并为系统备份提供不间断的 IP 服务，尤其是在需要安全交易且不能中断服务的在线业务中。企业网络设备几乎全年无休地运行，每周 7 天、每天 24 小时不间断。正因如此，企业和知名公司在采购网络设备时，优先选择思科等老牌厂商。任何服务中断，即使问题出在公司邮件、云服务或系统备份上，也常常会归咎于 IP 网关设备（路由器）。

在遵循 ITIL 的组织中，执行 IOS 升级需要通过变更控制流程，应对大量繁琐的审批手续。升级 IOS 设备的原因多种多样，包括处理过时的 IOS 版本、修复漏洞、遵循 Cisco TAC 建议，或履行第三方协议中规定的义务。IOS 升级承诺通常应作为支持合同（内部或外部）的一部分，并且是网络补丁管理实践的核心组成部分。一般规则是，最新的 IOS 版本通常内置了对常见安全威胁的防护，减少了攻击者的可乘之机。然而，必须指出的是，如果设备连接到网络，则无法保证完全防护；只有隔离的实验室或未通电的设备才能提供绝对安全。这是零信任安全的基本要义，对网络工程师而言并非新鲜事。对于某些组织来说，操作系统打补丁是一项资源密集且关键的任务。由于资源限制，许多组织选择将操作系统补丁管理外包给大型托管服务提供商（MSP），这些提供商专门从事此类任务并配备合适的工具。

### Cisco IOS 升级涉及的任务

本节将深入探讨经验丰富的网络工程师如何将 Cisco IOS 从旧版本升级到最新版本。IOS 升级过程包含一组预定义的任务，但不同工程师在预检查和后检查方面存在差异。通常，该过程相对标准化，需要细致入微的关注，并在非工作时间进行调度，以防止重大中断。在某些环境中，Cisco IOS 升级仅限于午夜之后进行，极端情况下变更窗口非常狭窄。这些变更往往发生在非正常时段，导致资深网络工程师睡眠紊乱，并可能影响长期关系。正如第一部分书籍第 1 章所述，这种关系上的限制也与工程师的思维方式有关——他们倾向于认为自己总是合乎逻辑且正确的，通常对听取他人的意见或论点不感兴趣。无论如何，让我们探讨一下工程师在 Cisco 路由器或交换机上执行 IOS 升级时必须遵循的通用 IOS 升级工作流程。图 8-14 概述了跨多个常见平台的典型 Cisco IOS 升级工作流程。

![](img/563130_2_En_8_Fig14_HTML.jpg)

该流程图详细说明了升级 Cisco 互联网操作系统（IOS）的步骤，包括决策点、操作以及基于连接检查和 MD5 值匹配等条件的不同路径。

图 8-14

通用 Cisco IOS 升级工作流程

如图 8-14 所示，Cisco IOS 升级过程复杂且劳动密集。当处理多个设备时，此过程会迅速变得重复。解决方案是什么？为何不将这些任务自动化，为工程师减负？在接下来两章的最终实验中，您将学习编写小型 Python 模块，以替代图 8-14 中所示的大部分任务。

让我们将图 8-14 分解为三个核心阶段和几个线性步骤。这种分解将更清晰地展示需要转换为 Python 代码的任务。在此，您必须同时扮演应用开发者和网络工程师的角色。表 8-2 提供了手动任务驱动的 Cisco IOS 升级过程的分解，尽管不同代际和平台之间可能存在差异。但总体而言，基本原则几乎相同。

表 8-2

IOS 升级任务分解

| 阶段 1：预检查 |
| --- |
| 1. 检查服务器与网络设备之间的网络连通性。 |
| 2. 收集用户的登录凭据，并将用户输入存储为变量。 |
| 3. 将新 IOS 的 MD5 值作为变量进行验证。将用户的 MD5 值与服务器检查的 MD5 值进行比较。 |
| 4. 将 Cisco 设备上的闪存大小作为变量进行检查。为用户提供选项，删除 `flash:/` 上的旧 IOS 文件，或浏览 Cisco 交换机上的目录并移除过时的 IOS 文件。 |
| 5. 创建运行配置的备份。 |
| **阶段 2：IOS 上传及上传前检查** |
| 6. 将新 IOS 文件从文件服务器上传到路由器的闪存。 |
| 7. 检查 Cisco 设备闪存上新 IOS 的 MD5 值。将服务器的 MD5 值与交换机的 MD5 值进行比较。 |
| 8. 向用户提供结果审查。如有必要，为用户提供推迟设备重新加载的选项。 |
| 9. 重新加载前的任务：更改启动系统并将当前运行配置保存到启动配置。在本地/TFTP/FTP 存储上备份运行配置，并根据需要捕获任何关键信息。 |
| **阶段 3：重新加载及升级后检查** |
| 10. 设备重新加载期间：验证设备是否在网络中。 |
| 11. 重新加载后（设备重新上线）：登录设备，并使用升级前后的配置进行升级后验证。可选地，在升级完成后向工程师发送电子邮件通知。 |

你已经了解了前面概述的手动 IOS 升级流程，但你能将每个步骤转换为 Python 代码吗？从哪里开始，开发如此高级的 IOS 升级生产应用程序是否可行？与当今市场上其他工具的产品相比，许多任务（以及工程师的逻辑思维）需要被转换为代码行（一个程序）。基础设施即代码（IaC）通过配置脚本自动化设置和管理，通过将工程师的愿景转换为代码或模板，确保一致、可重复的任务。接下来，请查看图 8-15，这是我根据表 8-2 和图 8-14 的演绎，将它们分解为可以自动化的任务。

![](img/563130_2_En_8_Fig15_HTML.jpg)

一个用于自动化 Cisco IOS/IOS XE 升级流程的流程图，概述了从获取凭据到完成升级的步骤，包括设备信息检索、MD5 验证、空间检查、配置备份、启动语句更新以及升级后验证。

图 8-15

Cisco IOS/IOS XE 自动化升级建议工作流程示例

图 8-15 直接反映了表 8-2 中概述的任务，并带有相应的编号。在进入下一章之前，彻底检查它是至关重要的。第 9 章和第 10 章将每个升级步骤分解为更小的 Python 代码片段或模块。这些代码片段将在接下来的两章中演变为独立的工具。随后，在第 11 章中，您将把它们合并到一个统一的工具（应用程序）中，以无缝地替代从开始到结束的 Cisco IOS 升级任务，包括预检查、IOS 升级和后检查过程。

### 总结

在本章中，您踏上了一段全面的旅程，揭示了升级多个 Cisco IOS 路由器的复杂性，同时在真实的实际场景中深入研究了 Python 网络自动化领域。本章首先解释了面向对象编程（OOP）概念及其在网络中的契合点，为理解其在网络架构和运营中的关键作用奠定了坚实的基础。它深入探讨了主动补丁管理策略，并强调了零信任方法论的重要性，这对于加强企业基础设施中的网络安全至关重要。在本章中，您探索了手动 IOS 升级流程，并审视了 Python 应用程序的开发路径，以用功能代码替代手动任务，这与基础设施即代码（IaC）的概念相一致。此过程中的每个任务都被有条不紊地剖析，有助于全面理解其复杂的工作原理。本章强调了 IOS 升级在增强关键网络设备的可靠性和安全性方面的关键性质，突出了其作为网络团队关键绩效指标不可或缺的作用，对企业的网络基础设施成功至关重要。此外，它还强调了具备编码能力的网络工程师的必要性，因为他们具有独特的优势，能够将复杂的网络任务转换为可操作的代码行。虽然人工智能可能会发展并潜在地取代某些任务，但经验丰富且知识渊博的网络工程师在启动和开发人工智能平台方面的不可或缺性仍然是无可辩驳的。在接下来的两章中，您将开始开发针对您的 IOS 升级任务量身定制的应用程序，将本章讨论的概念转换为用于自动化的代码行。