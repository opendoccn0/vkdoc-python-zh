# 18. 打包和分发你的程序

一旦你的程序准备发布，在分发之前，你可能想要正确地打包它。如果它只包含一个 `.py` 文件，这可能不是什么大问题。然而，如果你要处理非程序员用户，即使将简单的 Python 库放在正确的位置或调整 `PYTHONPATH` 也可能超出他们的处理范围。用户通常希望简单地双击安装程序，遵循一些安装向导，然后让你的程序准备好运行。

越来越多的 Python 程序员也已经习惯了类似的便利性，尽管接口稍微低级一些。与其手动将代码塞入压缩归档文件，现在他们可以从一系列 *打包工具* 中选择。这些工具使分享和安装不仅限于简单的脚本，还包括更大的库甚至二进制应用程序变得容易。

## 包和打包

Python 的一个巨大优势是它非常灵活，能够适应不同级别上的许多用途。Python 代码根据其使用方式采取不同的形式，并以不同的方式构建。因此，打包和分发方法差异极大也就不足为奇了。为了使事情更清晰，我们专门用整个章节来讨论这个主题。虽然一些具体内容可能已经在之前的章节中熟悉，但在这里重新讨论是因为它们像拼图中的碎片一样适合更大的画面。

正如第 10 章所述，Python 的 *包* 实质上是一组组织在目录层次结构中的 Python 模块，以及一个名为 `__init__py` 的特殊文件。除了模块之外，包还可以包含数据文件、配置文件以及你想要放入其中的任何内容。这种类型的包有时被称为 *导入包*，以区别于所谓的 *分发包*。分发包是一个包含与导入包相同内容的存档文件，但可以分发。*打包* 实质上是从导入包创建分发包的行为。

注意

令人困惑的是，导入包和分发包通常都简单地称为 *包*，因此你可能需要依赖上下文来理解正在讨论的内容。

分发包需要自包含。这意味着它们通常将包括代码本身之外的元数据，例如版本号。打包工具旨在以标准方式帮助处理此类元数据，以及收集、可能编译和压缩你的文件。我们通常将分发包分为两大类。

*   如果你的包仅包含纯 Python 代码（只有 `.py` 文件），那么我们正在谈论一个 *源* 分发包（sdist）。这些是包含所有代码并按文件夹结构组织的 `.tar.gz` 归档。

*   如果你还有需要编译的非 Python 代码，那么你需要一个 *二进制* 分发包（bdist），它可能以多种格式压缩和分发，其中 wheel 格式（`.whl`）是 Python 标准。其他选项包括 Windows 的 MSI（Microsoft 安装程序）、Linux 的 RPM（Red Hat 软件包管理器）和 macOS 的 DMG（磁盘镜像）。

图 18-1 显示了不同级别的打包，从单个模块到源分发包，再到二进制分发包。一般建议如果可能的话，提供源和二进制分发（参见 Python 打包用户指南，[`https://packaging.python.org/en/latest/overview/`](https://packaging.python.org/en/latest/overview/))）。

![](img/118156_4_En_18_Fig1_HTML.jpg)

Python 库的打包级别块图。一个包含几个 Python 模块和文件夹的二进制分发包的外部块存在。

图 18-1

Python 库的不同打包级别



## setuptools

Python 社区中最常见的打包工具可能是 `setuptools`，它在一段时间内已经取代了较老的 `distutils` 模块，保留了其许多功能，但对其进行了扩展和简化。要使用它，你需要在你的项目中添加一个名为 `setup.py` 的文件。该文件应包含你的包所需的所有元数据，使用 `setup` 函数表达。最重要的信息是名称、版本、作者，以及可能还有对包的描述以及依赖项列表。列表 18-1 和 18-2 代表了一个使用 `setuptools` 打包的最小化示例项目。将此代码保存为 `hello_world.py` 和 `setup.py`，在一个名为 `greetings` 的目录中——与提供给 setup 的名称相同。⁴³

```
from setuptools import setup
setup(
name='greetings',
version='1.0.0',
description='一个简单的 Hello World！',
author='Fabio Nelli',
install_requires=[],
)
```

列表 18-2
包配置文件（setup.py）

```
def greet():
print('Hello, World!')
```

列表 18-1
源代码（hello_world.py）

要获取有关 `setup` 函数及其参数的更多信息，请参阅官方文档([`https://setuptools.pypa.io`](https://setuptools.pypa.io))。

现在，为了实际创建我们的发行版包，我们可以安装 `setuptools` 的最新版本，并直接运行带有适当参数的 `setup.py` 脚本。然而，一种更现代的方法是使用命令行工具 `build`。

```
$ pip install build
```

现在你已准备好开始创建实际的发行版包。让我们从一个源发行版包开始，运行以下命令：

```
$ python -m build --sdist
```

这将生成一个名为 `dist` 的新目录，其中包含压缩的源存档 `greetings-1.0.0.tar.gz`，如图 18-2 所示。

![](img/118156_4_En_18_Fig2_HTML.jpg)

终端窗口生成源发行版包目录。它构建源包并检查问候信息。底部的一条信息显示，成功构建了 greetings dot t a r dot g z。

图 18-2

使用 setuptools 生成源包（sdist）

同样，你可以创建一个二进制发行版包。这次，在同一个目录中，运行以下命令：

```
$ python -m build --wheel
```

这将也会生成 `dist` 目录（如果尚未创建），在用 `--sdist` 创建的文件旁边，它将添加二进制发行版 `greetings-1.0.0-py3-none-any.whl`，如图 18-3 所示。

![](img/118156_4_En_18_Fig3_HTML.jpg)

终端窗口生成二进制发行版包。它使用 wheel 格式构建包。底部的一条信息显示，成功构建了 greetings file name dot w h l。

图 18-3

使用 setuptools 生成二进制发行版包（bdist）

使用 `setup.py` 文件有点像是 distutils 时代的遗留物。如今，建议使用一个（非 Python）配置文件。有几个选项，但最好的可能是使用一个名为 `pyproject.toml` 的 TOML 文件。你可以在列表 18-3 中找到一个简单的示例。（再次，对于更多解释，请参阅 `setuptools` 网站，[`https://setuptools.pypa.io`](https://setuptools.pypa.io)。有关 TOML 文件格式的更多信息，请参阅[`https://toml.io`](https://toml.io)。）

```
[build-system]
requires = ["setuptools"]
build-backend = "setuptools.build_meta"
[project]
name = "greetings"
authors = [
{name = "Fabio Nelli", email = "meccanismo.complesso@gmail.com"},
]
description = "我的包描述"
requires-python = ">=3.7"
version = "1.0.0"
```

列表 18-3
setuptools 的配置文件（pyproject.toml）

如果你删除你的 `setup.py` 文件并使用此配置文件重新运行之前的命令，你应该会得到相同的发行版包。



## Flit

Flit 是一个打包工具，旨在进一步简化创建、分发和安装纯 Python 包的过程。这个工具被设计得非常简单和轻量级，并且比之前的工具基于更清晰和更直接的约定。Flit 使用 `pyproject.toml` 配置文件，就像 `setuptools` 一样。然而，一个主要的区别是 Flit 不支持构建步骤。不过，它添加了几个功能，可以简化处理纯 Python 包的过程，所以如果你有这样的包，它非常值得一看。首先你需要安装它，就像其他任何包一样：

```
$ pip install flit
```

安装完成后，我们设置目录的文件和目录。首先，我们创建项目目录本身；我们可以简单地称之为 `greetings`，但这不是关键。在里面我们创建另一个目录，这将成为我们的实际导入包，包含所有源代码（以及这次的一个 `__init__.py` 文件）。这次我们真的必须使用包的名字：`greetings`。一旦完成，在项目目录级别，我们在终端中运行以下命令：

```
$ flit init
```

首先，你会被问及是否要保留（如果已存在）或创建或覆盖 `pyproject.toml` 配置文件。如果你要创建文件，你需要回答一系列关于你的包的问题，如图 18-4 所示。然后这些信息将被添加到配置文件中。

![](img/118156_4_En_18_Fig4_HTML.jpg)

终端窗口生成一个配置文件，模块名为 `greetings`。给出了主页 URL。底部的一条信息是，写入 py project dot t o m l。

图 18-4

使用 `flit` 生成配置文件

完成之后，你将在同一项目目录中有一个新的 `pyproject.toml` 文件（见列表 18-4），以及一个与包选择的许可证相对应的 `LICENSE` 文件。

```
[build-system]
requires = ["flit_core >=3.2,<4"]
build-backend = "flit_core.buildapi"
[project]
name = "greetings"
authors = [{name = "Fabio Nelli", email = "meccanismo.complesso@gmail.com"}]
license = {file = "LICENSE"}
classifiers = ["License :: OSI Approved :: MIT License"]
dynamic = ["version", "description"]
[project.urls]
home = https://meccanismocomplesso.org
列表 18-4
由 flit 创建的包配置文件（pyproject.toml）
```

Flit 自动检测项目依赖项并将它们添加到配置文件中。这不仅使管理依赖项变得容易，还减少了出错的可能性。

如配置文件所示，而不是提供版本和描述，这些已被列为 `dynamic` 字段的一部分。这意味着这些值将从代码本身获取。描述是从包文档字符串中获取的，版本是从 `__init__.py` 文件中的全局 `__version__` 变量中获取的。将此文件添加到 `greetings` 包目录中，内容如列表 18-5 所示。

```
"""
这是问候包，Python 世界中最简单的包！
"""
__version__ = "1.0.0"
列表 18-5
包描述文件（__init__.py）
```

如果你想包含一些实际的代码，例如，可以将列表 18-1 中的代码再次保存到一个名为 `hello_world.py` 的文件中，这次在 `greetings` 包目录中。最后，你应该有图 18-5 所示的目录结构。

![](img/118156_4_En_18_Fig5_HTML.jpg)

项目目录结构的截图。左侧描绘了一个名为 greetings 的文件夹。一个右箭头指向文件夹中的 Python 文件。

图 18-5

使用 flit 的项目目录结构

现在一切准备就绪，可以创建分发包——与之前相同的格式。命令

```
$ flit build --format sdist
```

将创建一个名为 `greetings-1.0.0.tar.gz` 的源分发包，而

```
$ flit build --format wheel
```

将为你提供一个名为 `greetings-1.0.0-py2.py3-none-any.whl` 的二进制分发包。

现在，最后的亮点：Flit 允许你轻松地将包上传到 Python 包索引 PyPI！假设你有一个账户（你可以在 `https://pypi.org` 注册），只需以下命令：

```
$ flit publish
```

实际上，你可以使用 publish 命令而不创建包，这将被自动处理。所以你真正需要的就是 `flit init` 和 `flit publish`！

```
PyPI, pip 和 twine
```

Python 包索引 PyPI ([`https://pypi.org`](https://pypi.org)) 是标准在线仓库，提供可立即使用的 Python 包。当我们使用 `pip` 安装包时，实际上发生的事情是它从 PyPI 获取它们，然后再本地安装。有关更多信息，请参阅 `https://pip.pypa.io`。正如我们所见，Flit 可以用来打包和上传你的代码到 PyPI，但如果你更愿意使用其他工具进行打包，例如 `setuptools`，你可以使用像 Twine 这样的工具单独执行上传和发布。

```
$ pip install twine
$ twine upload dist/*
```

## 创建独立应用程序

编程的目的是通常是为了开发应用程序。⁴⁴ 到目前为止，我们只看了创建源代码的分发包，以库的形式，供其他开发者使用。然而，也可以为非开发者最终用户创建应用程序。我们可以设置这些应用程序，使它们完全独立于系统上现有的 Python 资源。这使我们免于担心当前安装的 Python 版本和已安装包的冲突。

有许多工具可以将 Python 程序转换为原生可执行文件。通常，这涉及到将 Python 解释器、源代码和所有依赖项嵌入到一个单独的可执行文件中。这种方法通常被称为 *冻结*。两个常用的工具，分别用于 Windows 和 macOS，是 `py2exe` 和 `py2app`。为了说明这个过程，我们将使用 `py2exe`，它是 `setuptools` 的扩展。

提示

这些工具可以用来创建具有图形用户界面的独立应用程序，如第 12 章所述。

从一个空目录开始，创建一个名为 `hello.py` 的文件，里面包含你想要执行的任何代码——例如打印“Hello, world！”然后创建一个新的 `setup.py` 文件，如列表 18-6 所示。

```
from distutils.core import setup
import py2exe
setup(console=['hello.py'])
列表 18-6
为 py2exe 创建的新设置文件
```

从同一目录运行此脚本如下：

```
$ python setup.py py2exe
```

这将创建一个控制台应用程序（称为 `hello.exe`），并在 `dist` 子目录中创建几个其他文件。你可以从命令行运行它，或者双击它，如图 18-6 所示。

![](img/118156_4_En_18_Fig6_HTML.jpg)

项目目录窗口的截图，库文件夹位于顶部。右侧的窗口包含一个文本，内容为“Hello World”。

图 18-6

从目录中点击文件执行 hello.exe

有关 `py2exe` 的工作原理以及如何更高级地使用它的更多信息，请访问 `py2exe` 网站 ([`http://www.py2exe.org`](http://www.py2exe.org))。py2app 扩展也可以以类似的方式使用。有关更多信息，请参阅其文档 ([`http://py2app.readthedocs.io`](http://py2app.readthedocs.io))。



## 虚拟环境和依赖管理

虚拟环境的概念可能比打包更相关于包的**安装**，但在可重复性、清晰分离和依赖管理方面有很多用途和好处。背后的动机是，你可能希望或需要为不同的项目使用不同版本的各种包——以及 Python 本身。而不是将所有内容都放在一个单一的、全局的环境中，你可以使用几个虚拟环境，它们模拟相同的行为，但允许你在它们之间切换。这些环境彼此完全隔离，因此你可以在每个环境中安装你需要的内容，而不用担心其他环境。使用虚拟环境是所有 Python 项目的最佳实践。

要在 Python 中创建虚拟环境，你可以使用`venv`模块，该模块从 3.3 版本开始包含在 Python 标准库中：

```
$ python -m venv myenv
```

此命令创建一个名为`myenv`的目录，其中包含 Python 和标准库的独立副本.^(⁴⁵)使用的 Python 版本将是执行 shell 命令时使用的版本，在这种情况下将是系统上的默认版本。如果你想使用不同版本的 Python，你可以在设置时简单地使用它。例如，假设你想使用安装在`/usr/bin/python3.8`的 Python 3.8，你可以使用以下命令代替：

```
$ /usr/bin/python3.8 -m venv myenv
```

你可以安装任意版本的 Python。在包管理器中，你只需指定你想要的版本号。例如，在 Linux 上，你会使用`sudo apt-get install python3.8`，而在 macOS 上使用 Homebrew，你可以使用`brew install python@3.8`。你还可以在 Python 下载页面上找到特定版本的下载（[`https://python.org/downloads`](https://python.org/downloads)`)`。

提示

用于管理虚拟环境的更强大的工具是`virtualenv`，你可以使用`pip`来安装。它允许你使用`-p`命令行开关指定你想要的 Python 版本。还有一个非常有用的`pipenv`，它将`pip`和`virtualenv`的许多功能结合到一个工具中。

环境目录还包含一个激活脚本，用于激活虚拟环境。在 Windows 上，你会使用这个：

```
$ myenv\Scripts\activate.bat
```

在 macOS 和 Linux 上，脚本位于`bin`子目录中。

```
$ source myenv/bin/activate
```

如果你不是使用`bash`，你可能需要添加一个与你的 shell 对应的文件后缀。例如，如果你使用的是 Fish shell，你应该使用`activate.fish`脚本。

激活后，shell 提示符将更改以反映当前活动的虚拟环境。

```
(myenv) $
```

一旦你的虚拟环境处于活动状态，你就可以使用`pip`命令安装项目特定的依赖项。例如：

```
(myenv) $ pip install matplotlib
```

这将仅在当前虚拟环境中安装库，确保它不会影响其他项目或系统。

一旦你完成项目的开发工作，你可以使用以下命令来停用虚拟环境：

```
(myenv) $ deactivate
```

这将使 shell 提示符返回到虚拟环境激活之前的状态。

还有一些工具将打包、安装与虚拟环境的管理结合起来。其中一个这样的工具是`pipenv`([`https://pipenv.pypa.io`](https://pipenv.pypa.io))，它基本上将`pip`与虚拟环境工具`virtualenv`结合起来。

虽然`pipenv`使用简单直观，但另一个以稍微更一致的方式处理这些事情的工具是`poetry`([`https://python-poetry.org`](https://python-poetry.org))。其卖点之一是它允许你使用`pyproject.toml`文件来指定依赖项（就像我们在 Flit 中看到的那样），而`pipenv`则使用一个单独的文件。使用`poetry`指定依赖项的示例在列表 18-7 中给出。版本指定符形成了一个用于指示哪些版本可接受的小型语言。例如，`³.8`表示“从 3.8 开始的任何版本”，而`==2.25.1`表示“正好是 2.25.1 版本。”^(⁴⁶)

```
[tool.poetry]
name = "project-name"
version = "0.1.0"
description = "project description"
authors = ["Fabio Nelli "]
[build-system]
requires = ["poetry-core>=1.0.0"]
build-backend = "poetry.core.masonry.api"
[tool.poetry.dependencies]
python = "³.8"
numpy = "¹.16"
requests = "==2.25.1"
Listing 18-7
Poetry 的示例配置文件（pyproject.toml）
```

与`setuptools`和`flit`等工具不同，`poetry`会自动为你项目管理虚拟环境。当你运行`poetry install`时，它会创建一个隔离的虚拟环境，安装所有依赖项，并在`poetry.lock`文件中记录库的确切版本。这确保了你的开发环境是一致的且可重复的。

Poetry 提供了一系列内置命令来简化你的开发周期。一些常见的命令包括以下内容：

*   `poetry install`：安装项目依赖项

*   `poetry update`：将依赖项更新到最新兼容版本

*   `poetry run`：在虚拟环境中执行命令

*   `poetry build`：创建项目的发行包

*   `poetry publish`：将你的包提交到 Python 包索引，PyPI

如果你对使用 Poetry 感兴趣，你应该查看官方文档([`https://python-poetry.org/docs`](https://python-poetry.org/docs))。还有一个专门的社区，他们可能会很乐意帮助你解决你可能遇到的问题。

## 总结

最后，你现在知道如何创建带有花哨 GUI 安装程序的闪亮的、专业的软件——或者如何自动化生成那些宝贵的`.tar.gz`文件。以下是涵盖的具体概念的总结：

*   **Setuptools**：一个库，允许你编写安装脚本，通常称为`setup.py`。这些脚本可以用于编译和安装，也可以用于构建发行包。

*   **Flit**：一个用于打包和分发 Python 源代码包的命令行工具。

*   **可执行二进制文件**：`setuptools`的`py2exe`扩展可以用来从你的 Python 程序创建可执行 Windows 二进制文件。除了几个额外的文件（可以方便地使用安装程序安装）之外，这些`.exe`文件可以在不单独安装 Python 解释器的情况下运行。`py2app`扩展为 macOS 提供类似的功能。

*   **虚拟环境**：这些允许你在隔离的环境中安装包并使用指定的 Python 版本运行你的代码，独立于其他虚拟环境。

*   **Pipenv 和 Poetry**：两个帮助处理打包和依赖管理的工具，具有内置的虚拟环境支持。

### 本章新功能

| 功能 | 描述 |
| --- | --- |
| `setuptools.setup(...)` | 使用你的`setup.py`脚本中的关键字参数配置 Setuptools |

### 接下来是什么？

这就是技术部分的结束——或者说，差不多结束了。在下一章，你将了解一些编程方法和哲学，然后是项目和活动。享受吧！

脚注 1   2   3   4



