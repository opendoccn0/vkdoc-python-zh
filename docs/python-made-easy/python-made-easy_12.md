# 8. Python 模块与包

## 模块与导入

在 Python 中，模块是包含 Python 代码的文件夹或文件。通常，一个模块包含特定功能的代码。一个例子是 `math` 模块，它包含用于数学运算的函数。可以使用 `import` 语句将模块导入到另一个文件中，这是 Python 中最常见的操作之一。

自 Python 3.3 起，有两种类型的包：较新的命名空间包和较旧的常规包。不过，较新并不意味着更好。这只是创建包的不同方式。只要你只编写小型包，两者之间的差异可以忽略不计。

有三种创建包的方式：

*   在 `__init__.py` 文件中包含 import 语句的常规包
*   带有空 `__init__.py` 文件的常规包
*   命名空间包

创建哪种类型的包由你决定。可能带有空 `__init__.py` 文件的常规包是最佳选择，但这取决于你想要实现的目标。最终重要的是代码易于阅读和维护。在大多数情况下，这三种选项之间的差异很小。如果你不编写大型库，很可能现在不想纠结于这些细节。你可以跳过本节，稍后再回来看。

### 常规包

在常规包中，所有文件都存储在一个目录中。此外，它必须包含一个名为 `__init__.py` 的文件。这个文件可以为空，但必须存在。`__init__.py` 文件用于初始化包。它包含在导入包时执行的代码。理论上，它可以包含你能想到的任何代码，但最常见的用途是通过列出供用户使用的函数和类来定义包的公共接口。

常规包的文件夹结构如下：

![目录结构示意图，显示一个名为 "my_package" 的 Python 包，包含文件：`__init__.py`、`math_utils.py` 和 `string_utils.py`。包外有一个名为 `main.py` 的文件。](img/656566_1_En_8_Figaao_HTML.gif)

为简单起见，我们假设 `math_utils.py` 和 `string_utils.py` 文件只包含供用户使用的函数。

![代码片段显示两个 Python 函数。第一个函数 `add(a, b)` 位于 `math_utils.py` 中，打印 `a` 和 `b` 的和。第二个函数 `get_first_character(s)` 位于 `string_utils.py` 中，打印字符串 `s` 的第一个字符。](img/656566_1_En_8_Figaap_HTML.gif)

`my_package/__init__.py` 文件可以如下所示：

![代码片段显示名为 `__init__.py` 的文件中的 Python import 语句，该文件位于名为 `my_package` 的包内。代码从名为 `math_utils` 的模块导入 `add` 函数，并从名为 `string_utils` 的模块导入 `get_first_character` 函数。](img/656566_1_En_8_Figaaq_HTML.gif)

现在，你可以使用以下代码从另一个文件中导入包中的函数：

![代码片段显示导入名为 "my_package" 的包以及两个函数调用。第一个函数 `add(1, 2)` 返回输出 3。第二个函数 `get_first_character("Hello")` 返回输出 "H"。](img/656566_1_En_8_Figaar_HTML.gif)

或者，你可以直接从包中导入函数：

![代码片段显示从名为 `my_package` 的模块导入两个函数 `add` 和 `get_first_character`。调用函数 `add(1, 2)`，输出结果为 `3`。调用函数 `get_first_character("Hello")`，输出结果为 `"H"`。](img/656566_1_En_8_Figaas_HTML.gif)

如果 `my_package/__init__.py` 文件为空，你可以直接从包中导入函数；但是，代码会变得稍微冗长一些。

![代码片段显示 Python import 语句和函数调用。第一行从 `my_package` 中的 `math_utils` 导入 `add` 函数。第二行从同一包中的 `string_utils` 导入 `get_first_character`。函数调用 `add(1, 2)` 输出 `3`，`get_first_character("Hello")` 输出 `"H"`。](img/656566_1_En_8_Figaat_HTML.gif)



### 命名空间包

命名空间包可以拆分成多个同名文件，但这些文件位于不同的文件夹中。

假设我们有以下文件夹结构：

![展示了一个名为“my_project”的项目目录结构。它包含两个子目录：“math/utils”（内含 math_utils.py）和“string/utils”（内含 string_utils.py）。主目录中还包含一个名为“main.py”的文件。](img/656566_1_En_8_Figaau_HTML.gif)

模块的代码如下：

![代码片段展示了两个 Python 函数。第一个函数位于“my_project/math/utils/math_utils.py”中，名为`add`，接受两个参数`a`和`b`，并打印它们的和。第二个函数位于“my_project/string/utils/string_utils.py”中，名为`get_first_character`，接受一个字符串`s`，并打印其第一个字符。](img/656566_1_En_8_Figaav_HTML.gif)

然后，你可以通过以下方式从命名空间包中导入函数：

![Python 代码片段展示了导入`sys`模块，并将目录`/my_project/string`和`/my_project/math`添加到系统路径中。它从`utils`模块中导入了`math_utils`和`string_utils`。代码调用了`math_utils.add(2, 3)`，注释表明输出为 5；以及`string_utils.get_first_character("hello")`，注释表明输出为'h'。](img/656566_1_En_8_Figaaw_HTML.gif)

“这有什么意义呢？”你可能会问。关键在于，你可以拥有多个同名但内容不同的包。如果你想拥有一个包的不同版本，或者想要多个同名的包，这会非常有用。只需切换路径即可。此外，你可以将一个包拆分成多个文件夹，这在代码量很大时非常有用。你只需将叶子文件夹命名为相同的名称，用户就无法区分其中的差别。

## 使用 Pip 安装包

你经常需要从互联网上获取包。这时就需要用到 pip。pip 是 Python 的包管理器，在安装 Python 时会默认安装。你需要打开命令行并运行 ![文本显示命令：“pip install numpy”，字体为灰色，通常用于安装 Python 的 NumPy 库。](img/656566_1_En_8_Figaan_HTML.gif) 来安装 NumPy 库，例如。

如果你运行使用了 NumPy 的代码，但没有安装 NumPy，你会收到一条错误消息：

![一张 Python 错误消息的截图。回溯信息显示模块'numpy'出现了“ModuleNotFoundError”。错误发生在文件“use_numpy.py”中，该文件位于目录“/home/marco/python made easy”的第 1 行，代码尝试导入'numpy'。](img/656566_1_En_8_Figaax_HTML.gif)

和往常一样，当你遇到错误消息时，向你最喜欢的 AI 工具寻求帮助。它几乎肯定能告诉你需要安装哪个包。

## 虚拟环境

虚拟环境是一个自包含的目录，其中包含特定 Python 版本的 Python 安装以及一些额外的包。你可以使用以下命令创建一个虚拟环境（简称“venv”）：

![一个命令行界面，显示创建 Python 虚拟环境的命令。命令是：`$ python -m venv venv`。](img/656566_1_En_8_Figaay_HTML.gif)

如果你位于包含 venv 文件夹的目录中，可以使用以下命令激活虚拟环境：

![激活 Python 虚拟环境的命令行指令。第一个命令适用于 Linux：`$ source venv/bin/activate`。第二个命令适用于 Windows：`$ venv\Scripts\activate`。](img/656566_1_En_8_Figaaz_HTML.gif)

一旦进入激活的 venv，你会在命令行中看到额外的文本“(venv)”。

![终端窗口截图，显示命令提示符。提示符表明虚拟环境已激活，用户为“marco”，设备名为“notebook”。当前目录是“python made easy/code”。](img/656566_1_En_8_Figaaaa_HTML.gif)

如果你位于包含 venv 文件夹的目录中，可以使用以下命令停用虚拟环境：

![我无法直接查看或分析图像。不过，如果你向我描述该图，我可以根据你的描述帮助确定其类别。](img/656566_1_En_8_Figaaab_HTML.gif)

虚拟环境对于保持不同项目中使用的包相互隔离非常有帮助。如果你的项目需要同一个包的不同版本，这一点尤其重要。如果没有 pip，尝试安装同一个包的不同版本会遇到严重问题。

当然，安装所有包会占用你计算机上的大量空间。但除非你有很多项目，否则这通常不是问题。特别是对于你不经常使用的项目，你可以直接删除虚拟环境，并在需要时创建一个新的。使用 `requirements.txt` 文件来记录项目所需的包。然后，你可以通过以下命令一次性安装它们：

![命令行界面显示命令：`pip install -r requirements.txt`。此命令用于安装 `requirements.txt` 文件中列出的 Python 包。](img/656566_1_En_8_Figaaac_HTML.gif)

如果你碰巧处理一个没有 `requirements.txt` 文件的项目，但你已经安装了所有包，你可以通过以下命令创建 `requirements.txt` 文件：

![命令行截图显示命令：`pip freeze > requirements.txt`。此命令用于生成已安装的 Python 包及其版本的列表，并将输出保存到名为 `requirements.txt` 的文件中。](img/656566_1_En_8_Figaaad_HTML.gif)

如果你很可能不再需要这个 venv，你可以通过删除其所在的文件夹来删除它。所有 venv 数据都存储在这个文件夹中，因此删除它将会完全删除 venv。

![图片显示了一个命令行代码片段：`rm -rf venv`。此命令用于基于 Unix 的系统，递归且强制地删除名为“venv”的目录，该目录通常用于 Python 项目中的虚拟环境。](img/656566_1_En_8_Figaaae_HTML.gif)

