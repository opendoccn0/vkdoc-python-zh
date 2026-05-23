# 20. 打包

在上一章中，我们探讨了抽象基类以及它们如何帮助我们定义和强制执行代码中的接口。

现在，我们将注意力转向打包——这是使我们的 Python 项目可重用和可共享的必要步骤。打包使我们能够分发我们的代码，以便其他人可以轻松安装和使用它。它还使我们能够利用 Python 社区构建的库，帮助我们避免重复造轮子。

在本章中，我们将介绍 Python 打包的核心概念。我们将查看打包如何演变，检查今天可用的工具，并概述创建和发布 Python 包的最佳实践。无论您是在构建库、CLI 工具还是应用程序，理解打包都是使您的工作更易于访问和维护的关键步骤。

## PyPI

PyPI，即 Python 包索引，是 Python 包的中央在线存储库。它是来自世界各地 Python 开发者共享其包的地方，使它们对每个人来说都易于访问。

PyPI 的主要目的是使发现、下载和安装 Python 包变得简单。它托管了一个庞大的包集合，涵盖了从 Web 开发和数据科学到系统管理等多个功能。我们可以在 PyPI 网站上直接搜索包，或使用 `pip` 等命令行工具来查找和安装它们。

为了测试目的，PyPI 还提供了 **TestPyPI**。TestPyPI 是 PyPI 的一个单独实例，允许开发者在不影响主 PyPI 存储库的情况下上传和测试他们的包。这在尝试打包和发布过程，确保一切按预期工作之前，在主 PyPI 上公开包之前，被认为是一种最佳实践。

## 历史

当我们探索 Python 打包的历史时，我们将看到它是如何演变以满足 Python 社区的不断增长的需求。

在 Python 的早期，打包代码是一项具有挑战性的任务。开发者通常必须手动管理他们的代码和依赖项，导致不一致性和在分发方面的困难。随着 Python 社区的增长和项目的复杂性增加，对标准化方法的必要性变得明显。这种必要性为开发工具和标准铺平了道路，这些工具和标准将简化打包过程。

### 蛋文件

Python 打包的第一次重大进步之一是**蛋文件**的引入。蛋文件是早期尝试为 Python 创建标准打包格式的尝试。它们被设计成将 Python 项目打包成一个单一、易于分发的存档。蛋文件旨在通过将 Python 项目及其元数据打包在一起，使代码共享更容易，从而简化 Python 包及其依赖项的分发和安装。

历史上，为了创建一个蛋文件，我们可能会使用与蛋文件一起开发的 `setuptools` 库。创建蛋文件分布的基本命令可能看起来像这样，从包含 `setup.py` 的项目根目录运行：

```
python setup.py bdist_egg
```

这个命令会在 `dist` 目录中生成一个蛋文件。要安装一个蛋文件，我们可以使用与蛋文件相关的工具 `easy_install`：

```
easy_install mypackage.egg
```

然而，蛋文件有其局限性。它们在不同平台之间并不总是保持一致，并且没有解决与依赖项管理相关的所有问题。例如，它们与所有 Python 工具都不兼容，并且可能难以管理。随着 Python 生态系统的演变，需要一个更灵活和健壮的打包格式，这最终导致了蛋文件在更先进解决方案的青睐下逐渐衰落。

### Distutils

**Distutils**（分布工具）是标准化 Python 打包的重要一步。作为一个标准库模块引入，Distutils 为打包 Python 项目提供了一个框架，使其更容易分发和安装。它提供了构建和安装包、管理依赖项以及创建分发存档等功能。

使用 Distutils，我们通常会编写一个 `setup.py` 文件来描述包。要使用 Distutils 构建 source 分发，我们会运行：

```
python setup.py sdist
```

这个命令会在 `dist` 目录中创建一个源分发（例如，一个 `.tar.gz` 文件）。要从 Distutils 创建的源分发安装包，我们会导航到包含 `setup.py` 的目录，并运行：

```
python setup.py install
```

尽管 Distutils 有其贡献，但它也有其不足之处。它缺乏现代 Python 开发所需的一些功能，例如轻松指定开发依赖项。随着 Python 的持续发展，它最终在 Python 3.12 中被移除，为更现代的工具让路。

### Wheel

**Wheel** 格式是打包历史上的一个重要里程碑。在 PEP 427 中引入，wheel 已经成为分发 Python 包的标准，提供了比以前格式众多的优势。

Wheel，具有 `.whl` 扩展名，实际上是包含 Python 包所需所有文件的 ZIP 文件。它们被设计得比以前的分发格式更高效和可靠，解决了我们在蛋文件和源分发中遇到的一些问题。

要构建一个 wheel 文件，我们通常会使用 `setuptools` 或 `wheel` 包本身。假设我们有一个 `setup.py` 文件，我们可以使用以下命令创建一个 wheel：

```
python setup.py bdist_wheel
```

这个命令将在 `dist` 目录中生成一个 `.whl` 文件。要安装 wheel 文件，我们使用 `pip`：

```
pip install mypackage-1.0-py3-none-any.whl
```

或者，更常见的是，`pip` 在从 PyPI 或本地目录安装时自动处理 wheel：

```
pip install mypackage
```

`pip` 如果可用，会优先选择 wheel，使安装过程更快。

Wheels 显著改善了 Python 包安装过程。它们消除了我们以前从源编译包时遇到的问题，尤其是在没有适当构建工具的平台上的问题。对于纯 Python 包，wheels 确保安装过程就像将文件复制到正确的位置一样简单。

### pyproject.toml

**pyproject.toml** 文件由 PEP 518 引入，并由 PEP 621 进一步定义。`pyproject.toml` 代表了在标准化和简化 Python 项目配置方面迈出的重大一步。

`pyproject.toml` 已经成为现代 Python 打包的一个核心组件，作为一个配置文件，它促进了 Python 项目的构建和打包。它提供了一种标准化的方式来定义构建系统要求和项目元数据，允许各种工具无缝交互。现代构建工具使用它来构建包。

例如，要从具有 `pyproject.toml` 文件的项目构建源分发和 wheel，我们可以使用 `build` 工具：

```

# 安装 `build` 工具
pip install build

# 使用工具构建包
python -m build
```

这个命令将读取 `pyproject.toml` 文件以确定构建后端并构建分发。

同样，`pip` 在安装包时使用 `pyproject.toml` 来管理构建需求：

```
pip install .
```

当我们使用 `pip` 安装项目并且存在 `pyproject.toml` 时，`pip` 将使用它来处理构建过程，确保一致和标准化的构建环境。

通过使用 `pyproject.toml`，我们解决了以前 `setup.py` 和 `setup.cfg` 方法的一些局限性。它是一个静态的声明性文件，消除了与执行 `setup.py` 相关的安全问题。它提供了一个单一、标准化的项目配置位置。其格式（TOML）比以前使用的 Python 代码和 INI 风格配置更易读且更不易出错。

展望未来，`pyproject.toml` 有望成为 Python 项目配置的标准。随着更多工具采用并支持它，我们可以期待在 Python 生态系统看到一个更统一和简化的打包体验。

## 工具

在本节中，我们探讨了可用于打包 Python 项目的几个工具。每个工具都提供独特的功能，以满足打包和项目管理不同方面的需求。

### Setuptools

Setuptools 是 Python 打包生态系统中的基础工具。它显著扩展了较老 Distutils 的功能，提供了一种更丰富、更灵活的方法来打包 Python 项目。多年来，Setuptools 一直是开发者创建和分发 Python 包的首选工具，并且至今仍然非常相关。

Setuptools 还提供了强大的机制来**自定义构建过程**。通过 `setup.py` 脚本，我们可以精细控制包的构建、安装和分发方式。此脚本允许我们指定包元数据、声明依赖项、包含数据文件，甚至定义自定义安装程序。

以下是我们在 Setuptools 中常用的一些主要命令：

```

# 安装 setuptools
pip install setuptools
```

要创建**源分发**（sdist），这是一个包含项目源代码的存档，我们可以运行

```
python setup.py sdist
```

此命令将项目打包成源存档（如 `.tar.gz` 文件），可以在各种系统上分发和构建。

要创建**wheel 分发**，这是首选的二进制分发格式，我们可以使用

```
python setup.py bdist_wheel
```

此命令构建一个 wheel 文件（`.whl`），通常比源分发安装更快、更可靠，特别是对于包含编译扩展的包。

Setuptools 可以使用传统的 `setup.cfg` 文件或现代的 `pyproject.toml` 文件进行配置。虽然 `setup.cfg` 提供了一种声明式的方式来指定包选项，但 `pyproject.toml` 正在成为 Python 项目构建系统配置的标准。

以下是一个配置 Setuptools 作为构建后端的 `pyproject.toml` 文件的基本示例：

```
[build-system]
requires = ["setuptools"]
build-backend = "setuptools.build_meta"
[project]
name = "my_package_example"
version = "0.1.0"
description = "A simple example package using Setuptools"
authors = [{ name = "Your Name", email = "you@example.com" }]
```

在这个 `pyproject.toml` 中，我们指定 Setuptools 是构建后端，并定义了一些基本的项目元数据，如名称、版本、描述和作者。

Setuptools 特别适合需要在其构建过程中进行高度自定义或具有复杂包结构的项目。它的灵活性和在 Python 社区中的广泛采用使其成为打包 Python 项目的强大工具。

### Flit

Flit 是一个轻量级工具，旨在用于构建和发布 Python 包。它强调简单性和易用性，使其成为小型项目或新接触打包的用户的绝佳选择。

Flit 的一个关键设计原则是**最小化配置**。它大量依赖于 `pyproject.toml` 文件来处理项目元数据和构建说明，在大多数情况下减少了单独的 `setup.py` 或 `setup.cfg` 文件的需求。这种声明式方法简化了项目设置，并使打包配置更容易理解和维护。

以下是我们可以使用 Flit 的**主要命令**：

```

# 安装 flit
pip install flit
```

要使用 Flit 初始化新项目，我们可以使用 `flit init` 命令。此命令将引导我们创建一个包含基本项目元数据的 `pyproject.toml` 文件：

```
flit init
```

要构建包的分发（包括源分发和 wheel 分发），我们使用 `flit build` 命令：

```
flit build
```

此命令在 `dist` 目录中生成分发文件，准备好上传到 PyPI 或其他包索引。

要将包发布到 PyPI，Flit 提供了 `flit publish` 命令。此命令安全地上传包分发到 PyPI：

```
flit publish
```

Flit 还支持本地安装以供开发使用。要为本地开发安装包，我们可以使用 `flit install` 命令：

```
flit install
```

此命令以适合开发的方式安装包，类似于使用 Setuptools 的 `pip install -e .`。

Flit 主要通过 `pyproject.toml` 文件进行配置。以下是一个 Flit 管理项目的 `pyproject.toml` 文件的基本示例：

```
[build-system]
requires = ["flit_core >=3.2,=3.8"]
```

在这个 `pyproject.toml` 中，我们指定 `flit_core` 作为构建后端，并定义了一些基本的项目元数据，如名称、作者、版本和 Python 要求。Flit 使用这些信息来构建和打包项目。

以下是一个使用 Flit 进行包构建的 Django-ninja 项目的 `pyproject.toml` 文件：

```
[build-system]
requires = ["flit_core >=2,=3.1", "pydantic >=2.0,=3.7"]
[tool.flit.metadata.urls]
Documentation = "https://django-ninja.dev"
Repository = "https://github.com/vitalik/django-ninja"
[tool.flit.metadata.requires-extra]
test = [
"pytest",
"pytest-cov",
"pytest-django",
"pytest-asyncio",
"psycopg2-binary",
"mypy==1.7.1",
"ruff==0.5.7",
"django-stubs",
]
doc = ["mkdocs", "mkdocs-material", "markdown-include", "mkdocstrings"]
dev = ["pre-commit"]
...
```

在工作流程文件（GitHub actions）中，使用 `flit publish` 命令将构建的包发布到 PyPI。

```
name: Publish
on:
release:
types: [published]
workflow_dispatch:
jobs:
publish:
runs-on: ubuntu-latest
steps:
- uses: actions/checkout@v3
- name: Set up Python
uses: actions/setup-python@v5
- name: Install Flit
run: pip install flit
- name: Install Dependencies
run: flit install --symlink
- name: Publish
env:

# FLIT_USERNAME: ${{ secrets.FLIT_USERNAME }}

# FLIT_PASSWORD: ${{ secrets.FLIT_PASSWORD }}
FLIT_USERNAME: __token__
FLIT_PASSWORD: ${{ secrets.PYPI_TOKEN }}
run: flit publish
```

Flit 非常适合简单、纯 Python 项目，其中需要易用性和最小配置。如果项目主要是 Python 代码，没有复杂的构建步骤或平台特定的扩展，Flit 可以提供非常高效和直接的打包体验。

### 诗歌

诗歌是依赖管理和打包的综合性工具。它提供了一个统一的接口来管理依赖项、虚拟环境和发布包，使其成为现代 Python 项目的热门选择。诗歌的突出特性之一是其复杂的依赖项解析。它采用了一个强大的算法来解析复杂的依赖树，确保兼容性并防止冲突。诗歌还自动生成一个锁文件（`poetry.lock`），精确记录所有依赖项的版本，包括传递依赖项。这个锁文件对于实现确定性构建至关重要，确保项目上的每个人都在使用确切的依赖项版本。

诗歌的命令行界面（CLI）设计得直观且用户友好，使得添加依赖项、构建包和发布到 PyPI 等常见任务变得简单直接。

以下是我们将使用诗歌的一些主要命令：

```

# 安装诗歌
pipx install poetry
```

要**创建一个新的项目**，诗歌提供了`poetry new`命令。此命令使用基本结构和`pyproject.toml`文件来构建一个新的项目目录：

```
poetry new my-poetry-project
cd my-poetry-project
```

要**在现有项目中初始化诗歌**，我们可以使用`poetry init`命令。此命令交互式地引导我们创建`pyproject.toml`文件：

```
poetry init
```

要**向项目中添加依赖项**，我们使用`poetry add`命令。诗歌会自动更新`pyproject.toml`文件并解析依赖项：

```
poetry add requests
```

要根据`pyproject.toml`和`poetry.lock`文件安装依赖项，我们使用`poetry install`命令。此命令还会在不存在时创建虚拟环境：

```
poetry install
```

要**激活由诗歌管理的虚拟环境**，我们可以使用`poetry shell`命令。此命令在项目的虚拟环境中打开一个新的 shell 会话：

```
poetry shell
```

要**在诗歌环境中运行 Python 脚本或命令**而不激活 shell，我们可以使用`poetry run`：

```
poetry run python my_script.py
```

要**构建包的分发版**（包括源分发版和 wheel），我们使用`poetry build`命令：

```
poetry build
```

要**将包发布到 PyPI**，诗歌提供了`poetry publish`命令。此命令简化了发布过程，处理元数据和上传：

```
poetry publish
```

诗歌使用`pyproject.toml`文件进行配置，但在`[tool.poetry]`部分下有自己的特定结构。以下是一个用于诗歌管理的项目的`pyproject.toml`文件的基本示例：

```
[tool.poetry]
name = "my-poetry-package"
version = "0.1.0"
description = "由诗歌管理的示例包"
authors = ["您的名字"]
readme = "README.md"
license = "MIT"
[tool.poetry.dependencies]
python = "³.8"
requests = "².28"
[tool.poetry.dev-dependencies]
pytest = "⁷.0"
[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"
```

在这个`pyproject.toml`中，我们定义了项目元数据、在`[tool.poetry.dependencies]`下的依赖项，以及在`[tool.poetry.dev-dependencies]`下的开发依赖项。诗歌使用这些信息来管理项目。

下面的`pyproject.toml`文件来自 Skyplane，这是一个云数据迁移工具，它使用诗歌进行打包：

```
[tool.poetry]
name = "skyplane"
packages = [{ include = "skyplane" }]
version = "0.3.2"
description = "Skyplane 在云区域和提供商之间高效传输数据。"
authors = ["Skyplane 作者"]
license = "Apache-2.0"
homepage = "https://skyplane.org/"
repository = "https://github.com/skyplane-project/skyplane"
documentation = "https://skyplane.org/"
readme = "README.md"
include = ["skyplane/data/*"]
[tool.poetry.dependencies]
python = ">=3.7.1,=1.16.0"
cachetools = ">=4.1.0"
cryptography = ">=1.4.0"
pandas = ">=1.0.0"
paramiko = ">=2.7.2"
questionary = ">=1.8.0"
requests = ">=2.23.0"
rich = ">=9.0.0"
sshtunnel = ">=0.3.0"
typer = ">=0.4.0"
...
[tool.poetry.extras]
aws = ["boto3"]
azure = ["azure-identity", "azure-mgmt-authorization", "azure-mgmt-compute", "azure-mgmt-network", "azure-mgmt-resource", "azure-mgmt-storage", "azure-mgmt-quota", "azure-mgmt-subscription", "azure-storage-blob"]
gcp = ["google-api-python-client", "google-auth", "google-cloud-compute", "google-cloud-storage"]
ibm = ["ibm-cloud-sdk-core", "ibm-cos-sdk", "ibm-vpc"]
scp = ["boto3"]
all = ["boto3", "azure-identity", "azure-mgmt-authorization", "azure-mgmt-compute", "azure-mgmt-network", "azure-mgmt-resource", "azure-mgmt-storage", "azure-mgmt-subscription", "azure-storage-blob", "google-api-python-client", "google-auth", "google-cloud-compute", "google-cloud-storage", "ibm-cloud-sdk-core", "ibm-cos-sdk", "ibm-vpc"]
gateway = ["flask", "lz4", "pynacl", "pyopenssl", "werkzeug"]
solver = ["cvxpy", "graphviz", "matplotlib", "numpy"]
[tool.poetry.dev-dependencies]
pytest = ">=6.0.0"
pytest-cov = ">=2.10.0"
pytest-xdist = ">=2.0.0"
black = "²³.1.0"
[build-system]
requires = ["setuptools", "poetry-core>=1.2.0"]
build-backend = "poetry.core.masonry.api"
[tool.poetry.scripts]
skylark = "skyplane.cli.cli:app"
skyplane = "skyplane.cli.cli:app"
```

以下是为库提供的流程文件，它首先在每次 GitHub 发布后发布库到测试 PyPI：

```

# 文件：.github/workflows/poetry-publish.yml
name: poetry-publish
on:
release:
types: [published]
workflow_dispatch:
jobs:
publish-test-pypi:
runs-on: ubuntu-latest
steps:
- uses: actions/checkout@v1
- name: 设置 Python 3.8
uses: actions/setup-python@v4
with:
python-version: 3.8
- name: 安装诗歌
run: curl -sSL https://install.python-poetry.org | python3 - --version 1.5.1
- name: 缓存诗歌虚拟环境
uses: actions/cache@v1
id: cache
with:
path: ~/.virtualenvs
key: poetry-${{ hashFiles('**/poetry.lock') }}-${{ hashFiles('pyproject.toml') }}
restore-keys: |
poetry-${{ hashFiles('**/poetry.lock') }}-${{ hashFiles('pyproject.toml') }}
- name: 设置诗歌配置
run: |
poetry config virtualenvs.in-project false
poetry config virtualenvs.path ~/.virtualenvs
poetry config repositories.test-pypi https://test.pypi.org/legacy/
poetry config pypi-token.test-pypi ${{ secrets.TEST_PYPI_API_TOKEN }}
- name: 安装依赖项
run: |
poetry install -E gateway -E solver -E aws -E azure -E gcp
poetry run pip install -r requirements-dev.txt
- name: 构建包
run: |
export SKYPLANEVERSION=`poetry version | awk 'END {print $NF}'`
echo "gateway_version = '$SKYPLANEVERSION'" > skyplane/gateway_version.py
poetry build
- name: 发布包（干运行）
run: poetry publish -r test-pypi --dry-run
- name: 发布包
run: poetry publish -r test-pypi
publish-pypi-dev:
...
publish-pypi:
...
```

诗歌非常适合那些**依赖项管理**是主要关注点的项目，以及那些欣赏**全面、一站式**Python 项目管理工具的开发者。它对易用性、强大的依赖项解析和简化工作流程的关注使其成为现代 Python 开发的流行选择。

### 孵化器

孵化器是一个用于管理 Python 项目的现代工具，提供环境管理、打包和版本控制的功能。它旨在简化开发工作流程，为开发者提供无缝的体验。

此外，孵化器还提供了自动版本控制的功能，这在管理项目发布时可以节省大量时间。其可扩展的插件系统允许对核心功能进行定制和扩展，以适应各种项目需求。

以下是我们将使用孵化器的**主要命令**：

```

# 安装孵化器
pipx install hatch
```

要**创建一个新的项目**，孵化器提供了 `hatch new` 命令。此命令设置一个新的项目目录，包含基本结构和必要的配置文件：

```
hatch new my-hatch-project
cd my-hatch-project
```

要**在孵化器管理的环境中运行命令**，我们使用 `hatch run` 命令。这对于在项目的隔离环境中执行测试、脚本或其他命令非常有用：

```
hatch run python my_script.py
```

或者这特别适用于运行测试：

```
hatch run test
```

要**构建包的分发版本**（包括源分发和 wheel），我们使用 `hatch build` 命令：

```
hatch build
```

要**将包发布到 PyPI**，孵化器提供了 `hatch publish` 命令，简化了发布过程：

```
hatch publish
```

孵化器还提供了直接管理环境的命令。要**创建一个新的环境**，我们可以使用 `hatch env create`：

```
hatch env create
```

孵化器依赖于 `pyproject.toml` 文件进行项目配置。以下是一个为孵化器管理的项目的基本 `pyproject.toml` 文件示例：

```
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
[project]
name = "my-hatch-package"
version = "0.1.0"
```

在这个 `pyproject.toml` 中，`hatchling` 被指定为构建后端，并定义了基本的项目元数据。孵化器使用此文件来管理项目的构建过程和其他配置。

Marimo，一个 Python 笔记本库，使用孵化器进行打包。其 `pyproject.toml` 如下所示：

```
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
[project]
name = "marimo"
description = "一个用于制作响应式笔记本和应用程序的库"
dynamic = ["version"]

# 我们尽量减少依赖，以避免与用户环境冲突；添加每个依赖都需要有充分的理由。

# 依赖项应具有较低的界限，应尽可能宽松。
dependencies = [

# 用于可维护的 CLI
"click>=8.0,=0.18.0",
...
]
readme = "README.md"
license = { file = "LICENSE" }
requires-python = ">=3.9"
classifiers = [
"操作系统 :: 独立操作系统",
"许可 :: OSI 批准 :: Apache 软件许可证",
...
]
[project.scripts]
marimo = "marimo._cli.cli:main"
[project.urls]
homepage = "https://github.com/marimo-team/marimo"
[project.optional-dependencies]
sql = [
"duckdb>=1.0.0",
"polars[pyarrow]>=1.9.0",
"sqlglot>=23.4"
]
[tool.hatch]
installer = "uv"
[tool.hatch.build.hooks.custom]
path = "build_hook.py"
[tool.hatch.version]
path = "marimo/__init__.py"
[tool.hatch.build.targets.sdist]
include = ["/marimo"]
artifacts = ["marimo/_static/", "marimo/_lsp/", "third_party.txt", "third_party_licenses.txt"]
exclude = ["marimo/_smoke_tests"]
force-include = { "build_hook.py" = "build_hook.py" }
[tool.hatch.build.targets.wheel]
include = ["/marimo"]
artifacts = ["marimo/_static/", "marimo/_lsp/", "third_party.txt", "third_party_licenses.txt"]
exclude = ["marimo/_smoke_tests"]
force-include = { "build_hook.py" = "build_hook.py" }
[tool.hatch.envs.test]
extra-dependencies = [
"hypothesis~=6.102.1",

# 用于服务器测试
"httpx~=0.27.0",
"matplotlib~=3.9.2",
"pytest~=8.3.4",
"pytest-timeout~=2.3.1",
"pytest-codecov~=0.6.1",
"pytest-asyncio~=0.25.2",
]
[[tool.hatch.envs.test.matrix]]
python = ["3.9", "3.10", "3.11", "3.12"]
...
```

GitHub 动作文件使用孵化器的构建和发布命令来构建和上传包到 PyPI：

```

# 文件：.github/workflows/release-marimo-base.yml
name: 发布 marimo-base 版本

# 在标签推送时发布 marimo-base 的新版本
on:
push:
tags:
- '[0-9]+.[0-9]+.[0-9]+'
workflow_dispatch: {}
env:
TURBO_TOKEN: ${{ secrets.TURBO_TOKEN }}
TURBO_TEAM: marimo
REGISTRY: ghcr.io
IMAGE_NAME: marimo-team/marimo
jobs:
publish_release:
name: 发布版本
runs-on: ubuntu-latest
defaults:
run:
shell: bash
steps:
- name: 取消之前的运行
uses: styfle/cancel-workflow-action@0.12.1
- name: 检出代码库
uses: actions/checkout@v4
- name: 安装孵化器
uses: pypa/hatch@install
- name: 将 pyproject.toml 适配为构建 marimo-base
run: ./scripts/modify_pyproject_for_marimo_base.sh
- name: 构建 marimo-base
run: hatch build --clean
- name: 验证 wheel 文件小于 2mb
run: ./scripts/validate_base_wheel_size.sh
- name: 上传到 PyPI
env:
HATCH_INDEX_USER: ${{ secrets.PYPI_USER }}
HATCH_INDEX_AUTH: ${{ secrets.PYPI_MARIMO_BASE_PASSWORD }}
run: hatch publish
- name: 上传到 TestPyPI
env:
HATCH_INDEX_USER: ${{ secrets.TEST_PYPI_USER }}
HATCH_INDEX_AUTH: ${{ secrets.TEST_PYPI_MARIMO_BASE_PASSWORD }}
run: hatch publish --repo test
```

孵化器特别适合那些寻找**现代、功能丰富的工具**的开发者，该工具可以随着项目复杂性的增长而发展。其可扩展性和全面的功能集使其成为管理各种大小和类型的 Python 项目的有力竞争者。

### Twine

Twine 是一个用于在 PyPI 上发布 Python 包的工具。它是上传分发包的推荐工具，因为它提供了一种安全且简单的方式与包索引进行交互。

Twine 不是一个完整的包管理工具，类似于我们之前讨论的那些。它的主要用途是将已构建的包发布到 PyPI。

以下是 Twine 的 **一些关键特性**：

*   *安全上传*：Twine 对与 PyPI 的所有通信强制执行 HTTPS，保护免受中间人攻击，并确保安全地传输凭据。

*   *分发格式支持*：它支持上传源分发 (`sdist`) 和 wheel 文件 (`.whl`)，使我们能够在打包项目时具有灵活性。

*   *预上传检查*：Twine 包含一个 `check` 命令，可以帮助我们在上传之前验证分发文件，捕捉包元数据或结构中的常见错误。

*   *TestPyPI 支持*：它允许我们轻松上传到 TestPyPI，这是 PyPI 的一个单独实例，用于测试包上传，而不会影响实时 PyPI 索引。

以下是我们将与 Twine 一起使用的 **一些主要命令**：

```

# 安装 twine
pip install twine
```

在上传之前，始终使用 `check` 命令 **检查分发文件** 是一个好习惯：

```
twine check dist/*
```

此命令将验证包元数据和 README 格式，帮助我们捕捉在发布之前可能存在的问题。

要将 **包上传到 TestPyPI 进行测试**，我们会使用带有 `--repository-url` 选项的 `upload` 命令：

```
twine upload --repository-url https://test.pypi.org/legacy/ dist/*
```

此命令将 `dist` 目录中的所有文件上传到 TestPyPI。

一旦你对包有信心，并准备好 **将包发布到主 PyPI 仓库**，我们可以使用不带 `--repository-url` 选项的 `upload` 命令：

```
twine upload dist/*
```

Twine 还支持提供 PyPI 凭据的不同方法。我们可以 **直接在命令中提供凭据**，尽管出于安全原因通常不建议这样做：

```
twine upload -u pypi_username -p pypi_password dist/*
```

一种更安全的方法是使用 **.pypirc** **配置文件** 或环境变量进行身份验证。Twine 将自动在这些位置查找凭据。

要查看 **Twine 将上传哪些文件而实际上不进行上传**，我们可以使用 `--dry-run` 选项：

```
twine upload --dry-run dist/*
```

这在使用更改 PyPI 之前验证上传过程时很有用。

如果我们需要 **从 PyPI 删除特定版本的包**（yank），Twine 提供了 `yank` 命令：

```
twine yank my-package==1.0.0
```

*使用 Twine 的最佳实践*：

*   *首先在 TestPyPI 上测试*：在发布到主 PyPI 之前，将包上传到 TestPyPI 以确保一切按预期工作。

*   *安全地管理 PyPI 凭据*：避免在脚本或命令行中硬编码凭据。使用环境变量或具有适当权限的 `.pypirc` 文件。

*   *在上传之前使用* `twine check` *：验证分发文件以尽早捕捉错误。

以下 GitHub 动作文件展示了 Allure-Python（pytest 插件）的使用 Twine：

```
name: release allure python
run-name: 发布 ${{ github.ref_name }} 由 ${{ github.actor }}
on:
release:
types: [published]
jobs:
deploy:
runs-on: ubuntu-latest
steps:
- uses: actions/checkout@v4
- name: 设置 Python
uses: actions/setup-python@v5
with:
python-version: '3.x'
- name: 安装依赖项
run: |
python -m pip install --upgrade pip
pip install setuptools wheel twine
- name: 构建 和 发布
env:
TWINE_USERNAME: ${{ secrets.PYPI_USERNAME }}
TWINE_PASSWORD: ${{ secrets.PYPI_PASSWORD }}
run: |
pushd allure-python-commons-test
python setup.py sdist bdist_wheel
twine upload dist/*
popd
pushd allure-python-commons
python setup.py sdist bdist_wheel
twine upload dist/*
popd
pushd allure-behave
python setup.py sdist bdist_wheel
twine upload dist/*
popd
pushd allure-nose2
python setup.py sdist bdist_wheel
twine upload dist/*
popd
pushd allure-pytest
python setup.py sdist bdist_wheel
twine upload dist/*
popd
pushd allure-pytest-bdd
python setup.py sdist bdist_wheel
twine upload dist/*
popd
pushd allure-robotframework
python setup.py sdist bdist_wheel
twine upload dist/*
popd
```

在此，包使用 Setuptools 构建，并使用 Twine 推送到 PyPI。

## 最佳实践

在本节中，我们深入探讨打包 Python 项目的最佳实践，重点关注组织、安全和高效管理，以确保高质量、可维护和可分发的代码。

### **__init__.py** 文件在 Python 包中的使用

在目录中存在 `__init__.py` 文件会向 Python 发出信号，指示该目录应被视为一个包，从而允许模块化代码组织和命名空间管理。

`__init__.py` 在 Python 包中扮演着几个关键角色：

*   *包初始化和设置*：`__init__.py` 最基本的作用是作为包的初始化器。当包在 Python 会话中首次导入时，其 `__init__.py` 文件中的代码将被执行。这为执行包正确运行所需的设置任务提供了机会。常见的初始化任务包括
    *   设置包级别的日志配置。例如，我们可能需要配置一个用于包中所有模块的日志记录器。

    *   初始化在整个包中可访问的包级别变量或常量。

    *   加载包依赖的配置文件或环境变量。

    *   执行对所需依赖项或环境条件的检查。

*   *命名空间管理和定义*：`__init__.py` 在定义包的命名空间方面发挥着至关重要的作用。它控制当导入包本身时直接可用的名称。这是通过几种机制实现的：
    *   *选择性导入*：我们可以从包的模块中导入特定的模块、子包或对象（如类、函数或变量）到 `__init__.py` 文件中。这些导入的名称随后成为包命名空间下直接可访问的。

    *   例如，如果 `mypackage.module1` 包含一个名为 `ClassA` 的类，在 `__init__.py` 中导入它，如 `from .module1 import ClassA`，则允许用户将其作为 `mypackage.ClassA` 而不是更冗长的 `mypackage.module1.ClassA` 访问。这可以显著提高包对最终用户的可用性和可读性。

    *   *定义* `__all__`：在 `__init__.py` 中定义的 `__all__` 列表是一个强大的工具，用于控制当用户使用 `from package import *` 进行通配符导入时导出的名称。通过在 `__all__` 中列出特定名称，我们明确定义了使用通配符导入时的包的公共接口。这对于维护干净和可预测的 API 至关重要，因为它防止了内部模块或辅助函数意外地通过通配符导入暴露给用户。通常认为在 `__init__.py` 中定义 `__all__` 是一种良好的做法，以清晰地记录和控制包的公共 API。

*   *隐式命名空间包和 `__init__.py` 的作用*：自 Python 3.3 以来，引入了隐式命名空间包，技术上允许目录被视为包，即使没有 `__init__.py` 文件，尤其是在它们分布在 `sys.path` 的多个位置时。然而，即使在隐式命名空间包中，包括一个 `__init__.py` 文件（即使它是空的），也仍然强烈推荐，原因如下：
    *   *清晰和明确*：`__init__.py` 的存在明确地将目录标记为 Python 包。这使得阅读项目结构的人立即清楚该目录旨在成为包，从而提高了代码的可读性和可维护性。

    *   *启用包特定功能*：如果我们需要添加包级别的初始化代码、定义 `__all__` 或执行选择性导入以塑造包的命名空间，我们需要一个 `__init__.py` 文件。从一开始就使用一个空的 `__init__.py` 提供了一个占位符，并使得在包演变过程中添加这些功能变得更加容易，而无需对包的结构进行更改。

### 示例：**__init__.py** 的实际应用

考虑一个名为 `mypackage` 的包，其结构如下：

```
mypackage/
__init__.py
module1.py
module2.py
subpackage/
__init__.py
module3.py
```

`mypackage/__init__.py` 文件可能包含以下内容

```

# mypackage/__init__.py
from .module1 import ClassA
from .module2 import function_b
__all__ = ['ClassA', 'function_b']
import logging
logging.basicConfig(level=logging.INFO)
logging.info("mypackage initialized")
```

在这个例子中

*   `from .module1 import ClassA` 和 `from .module2 import function_b` 使得 `ClassA` 和 `function_b` 作为 `mypackage.ClassA` 和 `mypackage.function_b` 直接可访问。

*   `__all__ = ['ClassA', 'function_b']` 指定如果用户执行 `from mypackage import *`，则只导入 `ClassA` 和 `function_b`。

*   日志配置和 `logging.info` 语句展示了当首次导入 `mypackage` 时运行的包级别初始化代码。

### `__init__.py` 的最佳实践

*   *保持简洁*：虽然 `__init__.py` 可以包含初始化代码和命名空间定义，但通常最好保持它相对简洁。复杂的逻辑通常更适合放在专门的模块中。过于复杂的 `__init__.py` 文件可能会减慢包导入时间，并使包结构更难以理解。

*   *明确定义* `__all__`：如果我们打算控制包的公共 API，我们应该始终在 `__init__.py` 中定义 `__all__`。这使它明确哪些名称是打算供公共使用的，并有助于防止意外暴露包的内部部分。

*   *使用相对导入*：当在 `__init__.py` 中导入包内的模块或子包时，使用相对导入（例如，`from .module1 import ...`，`from .subpackage import ...`）。相对导入对包安装位置的更改更稳健，通常被认为是包内的最佳实践。

*   *考虑一个空的* `__init__.py`：如果包不需要初始化代码，并且我们不是通过选择性导入或 `__all__` 明确塑造命名空间，一个空的 `__init__.py` 是完全可以接受的，并且通常推荐用于清晰度，特别是对于简单的包。它明确地将目录标记为包，而不添加不必要的代码。

通过有效地利用 `__init__.py`，我们可以创建结构良好、易于使用和维护的 Python 包。

### 代码组织：构建清晰和可维护的包结构

有效地组织 Python 包与编写干净的代码一样重要。一个经过深思熟虑的目录结构和一致的命名约定可以显著提高包的可读性、可维护性和可扩展性。

一个逻辑和一致的目录结构为开发者提供了导航代码库、定位特定模块和理解包整体架构的路线图。另一方面，结构不佳的包可能会导致混淆、开发时间增加以及引入更多错误的可能性。

在设计包的目录结构时，请考虑以下方面：

*   *模块的逻辑分组*：根据功能或领域将代码组织到目录和子目录中。这种关注点的分离原则应指导我们的目录设计。例如，如果我们正在开发一个图像处理包，我们可能会为与图像加载、过滤、特征检测和格式转换相关的模块设置子目录。这种逻辑分离使得查找和使用包的特定部分变得更加容易。

例如，在一个电子商务包中，我们可能会这样组织目录：

```
    ecommerce_package/
    ├── __init__.py
    ├── catalog/         # 与产品目录管理相关的模块
    │   ├── __init__.py
    │   ├── products.py
    │   └── categories.py
    ├── orders/          # 用于订单处理和管理的模块
    │   ├── __init__.py
    │   ├── orders.py
    │   └── payments.py
    ├── users/           # 与用户账户和配置文件相关的模块
    │   ├── __init__.py
    │   ├── accounts.py
    │   └── profiles.py
    └── utils/           # 在整个包中使用的实用模块
    ├── __init__.py
    └── helpers.py
    ```

*   *`src` 布局——源代码的最佳实践*：结构化 Python 包时，使用 `src` 布局是一个高度推荐的做法。在这种结构中，我们将实际的包源代码放置在项目顶层的 `src` 目录中。这种方法提供了几个优点，尤其是在开发测试期间防止与导入相关的问题。

```
    my_package/
    ├── src/
    │   └── my_package/  # 实际的包源代码位于此处
    │       ├── __init__.py
    │       ├── module1.py
    │       └── module2.py
    ├── tests/           # 测试被单独保留
    ├── docs/            # 文档文件
    ├── pyproject.toml   # 构建系统配置
    └── README.md        # 项目描述
    ```

*   `src` 布局的*优势*：
    *   *避免顶层导入混淆*：当包代码直接位于项目根目录时，我们有时会遇到导入问题，尤其是在从项目目录中运行脚本时。Python 可能会将项目根目录添加到 `sys.path` 中，如果包名称与其他已安装的包或标准库模块冲突，可能会导致潜在冲突。`src` 布局通过明确将源代码与项目的根目录分开来避免这种情况。在开发过程中，我们通常会向 `PYTHONPATH` 添加 `src` 目录或使用自动处理此操作的开发工具，确保包被正确导入为 `my_package` 而不是项目根目录中的模块。

    *   *清晰分离关注点*：`src` 布局将源代码与项目相关的其他文件（如文档、测试和构建配置）在视觉上进行分离，使项目结构更清晰、更容易理解。

    *   *提高可测试性*：使用 `src` 布局，可以更轻松地配置测试环境，专门针对 `src` 目录中的源代码进行测试，确保测试针对的是包的正确版本。

    *   *为测试和文档保留专用目录*：将测试和文档保留在单独的顶级目录中（分别命名为 `tests` 和 `docs`），是一种标准和高度推荐的做法。
        *   `tests` 目录：所有与测试相关的文件都应位于 `tests` 目录中。这种分离使得查找和运行测试变得容易，并保持测试代码不会弄乱源代码目录。在 `tests` 目录中，我们应在一定程度上反映源包的结构。例如，如果我们有 `my_package/module1.py`，相应的测试可能在 `tests/test_module1.py` 中。使用一致的命名约定（例如，以 `test_` 前缀或 `_test` 后缀）对测试文件进行命名，对于测试发现工具也是有益的。

        *   `docs` 目录：将所有文档文件放置在 `docs` 目录中。这通常包括项目的 API 文档（通常使用像 Sphinx 这样的工具生成），教程以及任何其他文档。使用像 Sphinx 这样的文档生成器是一种常见的做法，它可以从 `docs` 目录中的 reStructuredText 或 Markdown 文件生成格式良好的 HTML 或 PDF 文档。

大多数流行的包都遵循这些代码组织最佳实践。例如，Flask 将 `src/flask` 作为包文件的根。Django 将包文件放在 `/django` 目录中。这两个库在其项目根目录中都有其他文件夹，如 `docs`、`tests`、`examples` 等，这些都是支持组件，而不是核心功能。

通过遵循这些代码组织原则，我们可以创建不仅功能强大，而且易于导航、理解和维护的 Python 包。

### 管理用于内部使用的私有 Python 包

私有 Python 包对于需要在不使其公开可访问的情况下内部共享代码的组织至关重要。这些包促进了代码重用、标准化内部工具，并确保专有代码保持安全。与 PyPI 上可用的公共包不同，私有包需要仔细考虑托管、访问控制和分发机制。

私有包在组织内部发挥着几个关键作用：

*   *安全代码共享*：使用私有包的主要原因是安全地在组织内部共享代码。这对于不应向公众公开的专有算法、内部库或工具至关重要。

*   *代码重用和一致性*：私有包促进了组织内部不同项目之间的代码重用。通过打包常见功能，团队可以避免重复开发工作，并确保某些任务执行的一致性。这导致更高效的开发周期，并降低不一致性和错误的风险。

*   *内部工具的标准化*：组织经常开发对运营至关重要的内部工具和库。将这些工具打包为私有包确保它们易于分发、版本化和在不同团队和项目之间的一致使用。这种标准化简化了维护和更新。

*   *内部项目的依赖关系管理*：与公共包管理外部依赖关系一样，私有包有助于管理内部项目的依赖关系。通过将大型内部系统分解为更小的、可打包的组件，我们可以创建一个更模块化和可维护的架构。

*   *合规性和监管要求*：在某些行业中，监管合规性要求某些代码和数据处理过程必须严格内部化。私有包通过确保敏感代码不会意外暴露来帮助组织满足这些要求。

### 私有包的托管选项

选择合适的托管解决方案对于有效管理私有包至关重要。有多种选项可供选择，每种选项都有自己的特性和权衡：

*   *私有仓库（例如，GitHub、GitLab、Bitbucket）*：使用 GitHub、GitLab 或 Bitbucket 等平台提供的私有仓库是一种简单的方法，特别是如果组织已经使用这些平台进行版本控制。

    *   *优点*：如果我们已经使用这些平台，则设置起来很容易。利用仓库平台的现有访问控制机制。版本控制是内置的。

    *   *缺点*：主要设计用于源代码，并非专门用于包分发。安装通常涉及直接访问仓库，这可能不适合所有部署场景。需要用户有权访问仓库。

要使用`pip`从私有仓库直接安装包，我们可以使用以下格式，在 URL 中嵌入凭据（请谨慎使用并考虑安全影响）：

```
pip install git+https://:@github.com//.git#egg=
```

为了提高安全性，尤其是在 CI/CD 管道中，请考虑使用访问令牌或部署密钥而不是直接在 URL 中直接使用密码。

*   *自托管 PyPI 服务器（例如，Artifactory、devpi）*：对于更专业的包管理解决方案，可以考虑设置自托管的 PyPI 服务器。Artifactory 和 devpi 等工具旨在管理二进制工件，包括 Python 包。

    *   *优点*：专门设计用于包托管和分发。提供细粒度的访问控制、包版本控制和搜索功能，通常包括缓存和代理公共 PyPI 的功能。可以与 CI/CD 管道集成以实现自动包发布。

    *   *缺点*：需要设置和维护服务器基础设施。与使用私有仓库相比，初始配置可能更复杂。根据所选方案，可能产生额外的成本。

要从自托管的 PyPI 服务器安装包，我们通常会配置`pip`以使用服务器的索引 URL。这可以通过使用 pip 的`--index-url`选项来完成：

*   *基于云的私有包注册表*：几个云服务提供商提供托管的私有包注册表服务，可以简化私有包仓库的设置和维护。例如，Azure Artifacts、AWS CodeArtifact 和 Google Artifact Registry。

    *   *优点*：托管服务减少了运营开销。与云提供商生态系统集成良好。通常提供可扩展性、安全性和合规性功能。

    *   *缺点*：可能产生云服务成本。供应商锁定可能需要考虑。

```
pip install --index-url http:///simple 
```

### **pyproject.toml** 和私有包

#### 类别和特殊的“Private :: Do Not Upload”类别

类别就像我们添加到 Python 项目元数据的标签。它们有助于在 PyPI 等包索引中对项目进行分类。想想看，它们就像描述项目不同方面的标签，使人们更容易找到和理解包的内容。

我们可以在项目的配置文件中指定类别，例如`setup.cfg`或`pyproject.toml`。以下是一个类别列表的示例：

```
classifiers = [

# 项目成熟度级别
"Development Status :: 4 - Beta",

# 项目的预期用户
"Intended Audience :: Developers",
"Topic :: Software Development :: Build Tools",

# 支持的 Python 版本（仅用于显示/搜索，不用于安装强制执行）
"Programming Language :: Python :: 3",
"Programming Language :: Python :: 3.6",
"Programming Language :: Python :: 3.7",
"Programming Language :: Python :: 3.8",
"Programming Language :: Python :: 3.9",
]
```

#### 类别的作用

*   *分类和发现*：类别帮助用户在浏览或搜索时在 PyPI 上找到包。例如，寻找“构建工具”或与“Python 3.9”兼容的包的人可以使用类别来过滤他们的搜索。

*   *元数据，不是安装强制执行*：重要的是要知道，虽然我们可以将支持的 Python 版本作为类别列出，但这仅用于 PyPI 上的信息目的。类别*不*阻止用户在不受支持的 Python 版本上安装包。

有一个特定的类别旨在防止意外将包上传到 PyPI：

```
"Private :: Do Not Upload"
```

如果我们在这个项目的配置中包含这个类别，PyPI 将*始终拒绝*任何上传包的尝试。这是一种简单的方法，确保为私有用途设计的包不会意外地公开在 PyPI 上。

### 使用“Extras”的可选依赖项

可选依赖项允许包开发者提供扩展功能，而无需强制用户安装他们可能不需要的依赖项。这种方法使包更轻量级，减少了安装开销，并使用户能够选择他们需要的功能。“Extras”是 Python 打包中用于定义和管理这些可选依赖项的机制。

考虑一个提供一系列功能的 Python 包，其中一些功能依赖于外部库，这些库对于包的核心功能不是必需的。例如，一个数据分析库可能具有数据操作的核心功能，但也提供可选功能，如

*   *PDF 报告生成*：这可能依赖于`reportlab`或`PyPDF2`等库。

*   *高级绘图*：这可能依赖于`matplotlib`或`seaborn`等库。

*   *与特定数据库的集成*：支持某些数据库可能需要特定数据库的驱动程序，如`psycopg2`用于 PostgreSQL 或`mysqlclient`用于 MySQL。

如果这些依赖项是强制性的，那么安装基本包的每个用户都必须安装所有这些额外的库，即使他们只需要核心数据操作功能，而不需要例如 PDF 报告生成。这将导致

*   *膨胀的安装*：用户将安装他们不使用的库，增加磁盘空间使用，并可能减慢安装过程。

*   *依赖项冲突*：引入更多依赖项会增加与用户环境中其他包的版本冲突的风险。

*   *不必要的开销*：对于资源有限或特定部署环境的使用者，最小化依赖项通常至关重要。

可选依赖项，通过“extras”管理，通过允许包开发者将这些额外的依赖项声明为可选功能来解决这些问题。然后，用户可以选择安装他们需要的 extras，保持他们的环境干净和高效。

### 在 `pyproject.toml` 中定义 Extras

使用`pyproject.toml`等现代 Python 打包工具，如 Poetry、Flit 和 PDM，可选依赖项在`pyproject.toml`文件的`[project.optional-dependencies]`部分中定义。

```
[project]
name = "mypackage"
version = "1.0.0"
dependencies = [
"core-dependency>=1.0",

# ... 其他核心依赖项
]
[project.optional-dependencies]
pdf = [
"reportlab>=3.5",
"PyPDF2>=1.4"
]
plot = [
"matplotlib>=3.0",
"seaborn>=0.10"
]
database-postgres = [
"psycopg2-binary>=2.8"
]
database-mysql = [
"mysqlclient>=1.4"
]
dev = [
"pytest>=6.0",
"flake8>=3.8",
"tox>=3.20"
]
docs = [
"sphinx>=3.0",
"sphinx-rtd-theme>=0.5"
]
```

结构与使用`setup.py`时的`extras_require`类似。Extra 名称定义为`[project.optional-dependencies]`下的键，值是依赖项列表。请注意，在`pyproject.toml`中，extra 名称应使用连字符而不是下划线（例如，`database-postgres`而不是`database_postgres`）。

### 使用额外功能安装包

用户可以使用`pip`通过在包名后附加方括号内的额外名称来安装具有特定额外功能的包。可以指定多个额外功能，用逗号分隔。

```

# 仅安装基本包（核心依赖）
pip install mypackage

# 安装带有'pdf'额外功能的包
pip install mypackage[pdf]

# 安装带有'pdf'和'plot'额外功能的包
pip install mypackage[pdf,plot]

# 安装所有定义的额外功能
pip install mypackage[all]

# 安装开发依赖项（使用'dev'额外功能）
pip install mypackage[dev]

# 安装文档依赖项（使用'docs'额外功能）
pip install mypackage[docs]
```

当我们安装带有额外功能的包时，`pip`将解析并安装核心依赖以及为所选额外功能指定的依赖。

以下是具有多个额外功能定义的 Flask 框架的`pyproject.toml`文件：

```
[project]
name = "Flask"
version = "3.2.0.dev"
description = "一个用于构建复杂 Web 应用的简单框架。"
readme = "README.md"
license = {file = "LICENSE.txt"}
maintainers = [{name = "Pallets", email = "contact@palletsprojects.com"}]
classifiers = [
"Development Status :: 5 - Production/Stable",
"Environment :: Web Environment",
"Framework :: Flask",
...
]
requires-python = ">=3.9"
dependencies = [
"Werkzeug>=3.1",
"Jinja2>=3.1.2",
"itsdangerous>=2.2",
"click>=8.1.3",
"blinker>=1.9",
"importlib-metadata>=3.6; python_version =3.2"],
dotenv = ["python-dotenv"]
[project.scripts]
flask = "flask.cli:main"
[build-system]
requires = ["flit_core<4"]
build-backend = "flit_core.buildapi"
...
```

从`pyproject.toml`文件中可以看到，Flask 带有`async`和`dotenv`作为额外功能。

通过有效地使用可选依赖和额外功能，我们可以创建更用户友好、高效且易于维护的 Python 包，以满足更广泛的用例和用户需求。

### 使用 CI/CD 自动化包部署

自动化 Python 包的部署过程对于高效的软件开发和发布管理至关重要。持续集成（CI）和持续部署（CD）管道简化了从代码提交到包发布的旅程，确保了一致性，减少了人工错误，并加速了新功能和更新的交付。

为 Python 包实施 CI/CD 提供了许多好处：

*   *提高效率和速度*：自动化显著减少了在测试、构建和发布包中涉及的手动工作量。这加快了发布周期，允许更频繁的更新和更快地将新功能和错误修复提供给用户。

*   *提高一致性和可靠性*：自动管道确保每个包发布都遵循预定义的相同步骤，最大限度地减少了人为错误和不一致性。这导致更可靠和可预测的发布。

*   *早期发现问题*：CI 管道在代码更改时自动运行测试。这允许早期发现错误和集成问题，防止问题进一步传播到开发生命周期中。

*   *提高代码质量*：通过在 CI 管道中自动运行 linters、代码格式化和静态分析工具，我们可以强制执行代码质量标准并保持一致的代码库。

*   *加快反馈循环*：自动测试和部署为开发人员提供了关于其更改影响的快速反馈。这种快速反馈循环对于迭代开发和持续改进至关重要。

*   *简化回滚*：如果新版本存在问题，自动部署系统通常可以方便地快速回滚到先前版本，最小化停机时间和对用户的影响。

*   *降低风险*：自动化减少了与手动部署相关的风险，如配置错误、遗漏步骤或不一致的环境。

### 示例：GitHub Action 工作流程用于 PyPI 发布

以下是用于自动 PyPI 发布的 GitHub action 工作流程。该管道在触发存储库的 GitHub 发布事件时启动：

```
name: 发布到 PyPI # 工作流程名称
on: # 工作流程触发的条件
release: # 触发 GitHub 发布事件
types: [created] # 仅在创建新发布时触发
jobs: # 定义要执行的工作
deploy: # 工作名称：deploy
runs-on: ubuntu-latest # 在 Ubuntu 最新运行器上运行工作
steps: # 工作中的步骤
- uses: actions/checkout@v2 # 步骤：检出代码

# 使用 'actions/checkout@v2' 动作检出存储库代码
- name: 设置 Python # 步骤：设置 Python 环境
uses: actions/setup-python@v2 # 使用 'actions/setup-python@v2' 动作
with: # 'actions/setup-python@v2' 的配置
python-version: '3.x' # 设置 Python 3.x
- name: 安装依赖项 # 步骤：安装构建依赖项
run: | # 运行 shell 命令
python -m pip install --upgrade pip # 升级 pip
pip install build # 安装用于构建分发的 'build' 包
- name: 构建包 # 步骤：构建分发包
run: python -m build # 运行 'python -m build' 以创建 wheel 和 sdist 文件
- name: 发布包 # 步骤：发布到 PyPI
uses: pypa/gh-action-pypi-publish@27b31702a0e7fc50959f5ad993c78deac1bdfc29 # 使用 'pypa/gh-action-pypi-publish' 动作
with: # 'pypa/gh-action-pypi-publish' 的配置
user: __token__ # PyPI 的登录名（使用 API 令牌时始终为 '__token__'）
password: ${{ secrets.PYPI_API_TOKEN }} # 密码：GitHub secrets 中的 PyPI API 令牌
```

*此工作流程的关键方面*：

*   *触发*：当在 GitHub 中创建新发布时，将触发工作流程。这是将包发布与 GitHub 发布相关联的常见做法。

*   *检出代码*：`actions/checkout@v2`动作从存储库检出代码，使其可用于工作流程。

*   *设置 Python*：`actions/setup-python@v2`动作在运行器上设置 Python 环境，确保 Python 可用于后续步骤。

*   *安装依赖项*：它升级`pip`并安装`build`包，这对于构建 Python 分发包是必要的。

*   *构建包*：`python -m build`命令使用`build`包在`dist/`目录中创建 wheel（`.whl`）和源分发（`.tar.gz`）文件。

*   *发布包*：使用`pypa/gh-action-pypi-publish`动作安全地将构建的包发布到 PyPI。
    *   *身份验证*：它使用存储在 GitHub secrets（`PYPI_API_TOKEN`）中的 PyPI API 令牌。**永远不要直接在工作流程文件中硬编码 API 令牌或密码。**GitHub secrets 提供了一种安全的方式来存储敏感信息。我们需要创建一个 PyPI API 令牌并将其存储为 GitHub 存储库设置中的秘密。

*   *用户名*：当使用 API 令牌进行 PyPI 身份验证时，`user`设置为`__token__`。

*CI/CD 管道的*改进和最佳实践*：

*   *全面测试*：扩展测试阶段以包括各种类型的测试（单元、集成、doctests），测试不同的 Python 版本，如果需要跨平台兼容性，则在不同的操作系统上测试。使用`tox`等工具自动化跨多个环境的测试。

*   *语义版本控制（SemVer）和版本管理*：实施基于语义版本控制原则和提交历史自动确定下一个包版本的策略。`semantic-release`等工具可以帮助自动化版本提升和发布说明生成。

*   *生成变更日志*：根据提交消息自动生成变更日志，为用户提供清晰的发布说明。

*   *预发布检查*：添加预发布检查阶段，例如在继续实际发布之前，验证所有测试是否通过、是否满足代码质量指标以及文档是否成功构建。 

*   *回滚策略*：在新的发布版本引入关键问题时，定义一个回滚策略。这可能涉及自动回滚到软件包注册表中的上一个版本，或者为用户提供降级说明。

*   *安全扫描*：将安全扫描工具集成到持续集成/持续部署（CI/CD）管道中，以检测依赖项或软件包代码中的潜在漏洞。

*   *监控和警报*：为 CI/CD 管道设置监控和警报，以便在构建失败、部署问题或其他异常情况下通知。

*   *环境变量和密钥管理*：使用 CI/CD 平台提供的环境变量和密钥管理系统来安全地处理敏感信息，如 API 令牌、密码和凭证。避免在管道配置中硬编码这些值。

*   *幂等性*：确保部署脚本和流程是幂等的，这意味着它们可以多次运行而不会产生意外的副作用。这对于可靠性和在失败情况下的恢复至关重要。

除了 GitHub 动作之外，大多数托管 Git 解决方案和云平台都提供自己的 CI/CD 机制，可以用于自动化 Python 软件包的测试、构建和发布。通过实施强大的 CI/CD 管道，我们可以显著提高 Python 软件包发布的效率、可靠性和质量，从而实现更快的发布和更好的用户体验。

### 版本管理

有效的版本管理至关重要，特别是对于打算分发和重用的软件包。一个定义良好的版本方案向用户传达了每个发布中更改的性质和范围，确保了兼容性、促进了更新，并培养了用户对软件包的信任。

版本管理为 Python 软件包提供了几个关键好处：

*   *兼容性沟通*：版本号清楚地表明了新版本中引入的更改类型。用户可以快速了解更新是微小的错误修复、新功能添加，还是需要代码调整的潜在破坏性更改。

*   *依赖管理*：版本管理对于依赖管理至关重要。当一个软件包依赖于另一个软件包时，版本约束确保了兼容性。例如，一个软件包可能指定它需要`mypackage >= 1.2.0, < 2.0.0`，这意味着与 1.2.0 及以上版本兼容，但不与 2.0.0 或更高版本兼容，因为可能存在破坏性更改。

*   *发布跟踪和历史记录*：版本号提供了软件包发布的清晰历史记录。用户可以轻松跟踪随时间的变化，参考特定版本，并了解软件包的演变。

*   *可重复性*：版本管理确保了可重复性。通过在项目需求中指定确切的软件包版本，开发人员可以重新创建一致的环境，并避免由意外的更新引起的问题。

### 语义版本控制

语义版本控制（SemVer）是一个广泛采用的版本控制方案，它使用一个三部分版本号：**MAJOR.MINOR.PATCH**。它提供了一种清晰和标准化的方式来传达每个发布中的更改类型。

*   *主要版本（X 在 X.Y.Z 中）*：当我们进行**不兼容的 API 更改**时，增加主要版本。这表明新版本与先前的主要版本不向后兼容。升级到新主要版本的用户应预计可能需要修改代码以适应 API 更改。主要更改的例子包括
    *   删除或重命名公共函数、类或模块

    *   以破坏现有使用方式更改函数或方法期望的输入或输出格式

    *   重大架构更改，从根本上改变软件包的使用方式

*   *次要版本（Y 在 X.Y.Z 中）*：当我们以向后兼容的方式添加**功能**时，增加次要版本。这意味着新功能被引入，而不会破坏现有的 API 合约。用户可以升级到新的次要版本，而无需更改代码，并且可以选择利用新功能。次要更改的例子包括
    *   向公共 API 添加新的函数、类或模块

    *   引入新的功能，扩展软件包的功能而不改变现有功能

    *   向现有函数或方法添加新的可选参数

*   *补丁版本（Z 在 X.Y.Z 中）*：当我们进行**向后兼容的错误修复**时，增加补丁版本。补丁版本旨在纠正问题，而不引入新功能或破坏现有功能。用户可以安全地升级到新的补丁版本，以利用错误修复而无需承担代码破坏的风险。补丁更改的例子包括
    *   修复导致不正确行为或崩溃的错误

    *   提高性能而不更改 API

    *   更新文档或注释

    *   解决不影响 API 的安全漏洞

*   *版本升级的示例场景*：

*   *函数中的错误修复*：版本从 1.2.3 更改为 1.2.4（补丁增量）。

*   *添加一个非破坏性新功能*：版本从 1.2.3 更改为 1.3.0（次要增量）。

*   *删除已弃用的函数*：版本从 1.3.0 更改为 2.0.0（主要增量）。

*   *预发布版本*：语义版本控制还定义了预发布版本的约定（例如，alpha、beta、发布候选）。这些通常通过在版本号后附加一个连字符和预发布标识符来表示，例如`1.0.0-alpha.1`、`1.0.0-beta`和`1.0.0-rc.2`。预发布版本表明发布尚不稳定，可能包含错误或 API 更改。

### 替代版本控制方案

虽然语义版本控制被广泛推荐，但在某些特定环境中（如**零版本控制（ZeroVer）**或**日历版本控制（CalVer）**）可能适合其他版本控制方案。

### 自动版本管理工具

手动管理版本号可能会出错且繁琐。以下是一些可以自动化版本升级和发布管理的工具：

*   `bump2version`: `bump2version` 是一个流行的 Python 工具，专门用于自动化项目中的版本号更新。它可以
    *   更新项目文件中的版本字符串（例如，`setup.py`、`pyproject.toml`、`__version__` 变量）。

    *   将版本更改提交到版本控制。

    *   为发布创建标签。

    *   支持各种版本控制方案，包括 SemVer。

    *   通过 `.bumpversion.cfg` 文件进行配置。

*   使用 `bump2version` 的示例：

*   `semantic-release`: `semantic-release` 是一个更全面的工具，它基于语义提交消息自动化整个发布过程。它可以
    *   分析提交消息以确定版本升级的类型（主要、次要、补丁）。

    *   自动升级版本号。

    *   根据提交消息生成变更日志。

    *   将发布发布到包注册表。

    *   创建 GitHub 发布和标签。

```
bump2version patch      # 增加补丁版本（例如，1.2.3 -> 1.2.4）
bump2version minor      # 增加次要版本（例如，1.2.3 -> 1.3.0）
bump2version major      # 增加主要版本（例如，1.2.3 -> 2.0.0）
bump2version release    # 删除预发布后缀（例如，1.0.0-beta -> 1.0.0）
bump2version --dry-run  # 测试版本升级而不进行更改
```

`semantic-release` 强制执行特定的提交消息格式（例如，使用 `feat:`、`fix:`、`BREAKING CHANGE:` 等前缀）以确定适当的版本增量。

以下是一个使用 semantic-release 工具的开放源代码发布操作的示例：

```

# .github/workflows/semantic-release-python.yml
name: Semantic Release
on:
push:
branches:
- master
jobs:
release:
runs-on: ubuntu-latest
concurrency: release
steps:
- uses: actions/checkout@v2
with:
fetch-depth: 0
- name: Python Semantic Release
uses: relekang/python-semantic-release@master
with:
github_token: ${{ secrets.GH_TOKEN }}
repository_username: __token__
repository_password: ${{ secrets.PYPI_TOKEN }}
```

当主分支收到推送时，此工作流程将根据提交消息进行版本升级。例如，带有消息 `fix: bug in profile API` 的提交将导致新补丁版本的发布。

### 测试软件包

测试不仅是一个可选步骤，而且是 Python 打包过程的一个基本部分。严格的测试确保软件包按预期工作，没有关键错误，并为用户提供稳定可靠的经验。

全面的测试为 Python 软件包提供了许多好处：

*   *错误检测和预防*：测试有助于在开发周期早期识别和消除错误，在它们到达用户之前。这减少了在生产环境中出现意外错误、崩溃或错误行为的可能性。

*   *确保功能*：测试验证软件包的功能和功能是否按设计工作，并满足预期要求。这确保软件包向用户交付其承诺的价值。

*   *预防回归*：随着我们开发和修改软件包，测试充当安全网，防止回归。它们确保新更改不会意外地破坏现有功能。

*   *代码质量和可维护性*：编写测试鼓励更好的代码设计和模块化。可测试的代码通常更干净、更有组织，更容易维护。测试还充当活文档，说明软件包的不同部分如何预期工作。

*   *发布信心*：彻底的测试增强了软件包发布的信心。当我们知道软件包经过良好测试时，我们可以更有信心地发布新版本，并减少向用户引入问题的风险。

*   *促进协作*：全面的测试套件使团队更容易协作开发软件包。测试提供了对软件包行为的共同理解，并有助于防止多个开发者贡献时出现的集成问题。

*   *支持重构和演变*：测试使安全重构和代码改进成为可能。我们可以自信地对代码库进行更改，知道测试将迅速揭示是否存在任何现有功能损坏。

### Python 包的测试类型

一个健壮的测试策略通常涉及不同层次和类型的测试：

*   *单元测试*：单元测试是良好测试策略的基础。它们专注于在隔离状态下测试单个代码单元。一个“单元”通常是一个函数、方法或类。单元测试的目的是验证每个单元是否正确执行其预期任务，而与其他包的部分无关。
    *   *单元测试的好处*：
        *   *定位错误*：单元测试通过将错误隔离到特定的代码单元中，有助于快速识别错误的来源。

*   *快速反馈*：单元测试通常运行得很快，在开发过程中提供快速反馈。

*   *详细验证*：它们允许对特定代码行为和边缘情况进行详细验证。

*   *代码设计改进*：编写单元测试通常会导致设计更好、更模块化、更易于测试的代码。

*   *工具和框架*：Python 为单元测试提供了出色的测试框架，主要包括
        *   `unittest` *(内置)*：Python 的内置单元测试框架提供了一种使用测试用例和测试套件组织测试的结构化方式。

*   `pytest` *(外部)*：一个流行且强大的第三方测试框架。`pytest` 以其简洁性、测试的可发现性、丰富的插件生态系统和出色的错误报告而闻名。它通常因其更简洁的语法和高级功能而受到青睐。

*   *示例（使用 `pytest`）*：

```
        # mypackage/math_utils.py
        def add(a, b):
        """相加两个数字."""
        return a + b
        # tests/test_math_utils.py
        from mypackage.math_utils import add
        def test_add_positive_numbers():
        assert add(2, 3) == 5
        def test_add_negative_numbers():
        assert add(-2, -3) == -5
        def test_add_mixed_numbers():
        assert add(5, -2) == 3
        def test_add_zero():
        assert add(0, 7) == 7
        ```

*   *集成测试*：集成测试超越了单元测试，以验证包中不同组件或模块之间的交互。它们确保这些组件作为一个整体正确地协同工作。集成测试对于捕捉由于包的不同部分集成方式而产生的问题至关重要。
    *   *集成测试的好处*：
        *   *验证组件交互*：集成测试确保包的不同部分能够正确地通信和协作。

*   *检测接口问题*：它们可以揭示模块之间接口的问题、数据流问题以及对组件行为的错误假设。

*   *测试复杂场景*：集成测试可以模拟更真实的使用案例和涉及多个组件协同工作的复杂工作流程。

*   *示例（概念性）*：如果包涉及数据处理和存储，集成测试可能会验证数据处理模块是否正确地与数据存储模块交互，以按预期保存和检索数据。这将涉及测试这些模块之间的数据流，并确保集成点工作正常。

*   *Doctests*：Doctests 是直接嵌入到 Python 代码 docstrings 中的测试。这是一种简单的方式来测试文档中的代码示例，并确保示例不仅正确，而且是最新的。Doctests 对于验证基本功能并提供可执行文档非常有用。
    *   *示例*：

```
        def multiply(a, b):
        """相乘两个数字。
        >>> multiply(3, 4)

>>> multiply(-1, 5)

"""
        return a * b
        ```

Python 的 `doctest` 模块可以运行这些测试，并验证输出是否与 docstring 中预期的输出匹配。

*   *基于属性的测试*：基于属性的测试（例如，使用 `hypothesis`）是一种高级测试技术，其中我们定义代码应满足的属性，而不是为特定的输入值编写测试。测试框架随后自动生成许多不同的输入，并检查属性是否为真。这可以揭示传统基于示例的测试可能遗漏的边缘情况和意外行为。

### 使用 **tox** 进行环境测试

`tox` 是一个强大的工具，用于自动化跨多个 Python 环境的测试。它允许我们定义具有特定 Python 版本和依赖项的不同测试环境，并在每个环境中运行测试。这对于确保包在不同 Python 版本和用户可能使用的依赖项配置下正确工作至关重要。

*   *使用 `tox` 的好处*：
    *   *跨 Python 版本测试*：轻松测试包与多个 Python 版本（例如，Python 3.6、3.7、3.8、3.9 等）的兼容性，以确保兼容性。

    *   *隔离环境*：`tox` 为每个测试运行创建隔离的虚拟环境，防止依赖项冲突并确保干净的测试环境。

    *   *自动测试执行*：自动化设置测试环境、安装依赖项、运行测试和报告结果的过程。

    *   *可自定义环境*：我们可以在 `tox.ini` 配置文件中定义具有特定依赖项和配置的自定义测试环境。

    *   *与 CI/CD 集成*：`tox` 通常用于 CI/CD 管道中，作为构建和发布过程的一部分来自动化测试。

*   `tox.ini` *配置*：项目根目录中的 `tox.ini` 文件定义了 `tox` 的测试环境和配置。

    ```
    # tox.ini
    [tox]
    envlist = py39, py310, py311 # 要测试的环境列表（Python 版本）
    [testenv]
    deps =
    pytest # 所有环境的测试依赖项
    pytest-cov # 示例：代码覆盖率插件
    commands =
    pytest --cov=mypackage --cov-report=term-missing {posargs} # 测试命令
    ```

    *`tox.ini` 的解释*：
    *   `[tox]`：用于一般 `tox` 设置的节
        *   `envlist = py39, py310, py311`：定义要创建和测试的环境列表。在这里，它指定了 Python 3.9、3.10 和 3.11。`tox` 将在系统 PATH 中查找名为 `python3.9`、`python3.10` 和 `python3.11` 的解释器。

    *   `[testenv]`：适用于所有环境的测试环境设置节，除非被覆盖
        *   `deps = pytest\n pytest-cov`：指定要安装在每个测试环境中的依赖项。在这里，它安装了 `pytest` 和 `pytest-cov`（pytest 的代码覆盖率插件）。依赖项按行列出。

        *   `commands = pytest --cov=mypackage --cov-report=term-missing {posargs}`：定义在每个测试环境中运行的命令。
            *   `pytest`：运行 `pytest` 测试运行器

            *   `--cov=mypackage`：启用 `mypackage` 包的代码覆盖率测量

            *   `--cov-report=term-missing`：配置代码覆盖率以在终端中报告缺失的行

            *   `{posargs}`：允许从命令行传递额外的参数到测试命令（例如，`tox -- -k test_specific_feature`）

*   *使用 `tox` 运行测试*：要使用 `tox` 运行测试，只需在终端导航到项目根目录（`tox.ini` 所在的位置）并运行命令

```
tox
```

`tox` 将然后

1.  为 `envlist` 中列出的每个环境创建虚拟环境（例如，`py39`、`py310`、`py311`）。

2.  为每个环境安装 `deps` 中指定的依赖项。

3.  在每个环境中执行 `commands` 中指定的命令。

4.  报告每个环境的测试结果。

    我们还可以为特定环境运行测试：

```
tox -e py39 # 仅在 'py39' 环境中运行测试
```

## 安全考虑

安全是 Python 打包的一个关键方面。确保包的安全性可以保护用户免受潜在漏洞的侵害，并维护 Python 生态系统的完整性。本节详细介绍了 Python 包开发人员必须考虑的基本安全考虑和实践。

### 使用安全审计依赖项

定期审计项目的依赖项以查找已知的安全漏洞是一种积极的防御性安全措施。`safety` 是为此目的专门设计的工具。

*   *安装 safety*：`safety` 可以通过 `pip` 轻松安装：

*   *检查漏洞*：要检查项目的依赖项是否存在漏洞，请导航到项目目录（其中包含 `requirements.txt` 或 `pyproject.toml`），然后运行

```
pip install safety
```

```
safety check
```

`safety` 将扫描依赖项与已知漏洞的数据库进行对比，并报告发现的任何漏洞，包括严重程度和修复建议。我们还可以直接指定一个需求文件：

*   *将 safety 集成到 CI/CD 中*：为了进行持续的安全监控，将 `safety` 检查集成到 CI/CD 管道中。这确保了每个构建和发布都会自动检查依赖项漏洞，使我们能够在开发周期的早期阶段发现和解决这些问题。

```
safety check -r requirements.txt
```

### 安全打包的最佳实践

除了特定的工具之外，采用一般最佳实践对于维护安全的 Python 包至关重要。

1.  *保持构建工具和依赖项更新*：定期更新打包和构建工具（如 `setuptools`、`pip`、`build`、`twine`）和项目依赖项。过时的工具和依赖项可能包含已知漏洞，这些漏洞可能被利用。

2.  *使用虚拟环境*：始终在隔离的虚拟环境中开发和构建包。这种做法可以防止项目依赖项与系统级包之间的冲突，并有助于确保可重复构建。

3.  *对依赖项保持谨慎*：仔细评估项目中包含的每个依赖项。仅添加真正必要的依赖项，并优先选择维护良好、信誉良好的包。要小心，不要仅仅因为方便而包含依赖项；每个依赖项都引入了潜在的安全风险。

4.  *定期更新和修补依赖项*：建立定期审查和更新项目依赖项的流程。了解我们使用的库的安全更新和补丁，并迅速应用这些更新以最小化漏洞窗口。

5.  *利用静态安全分析工具如* `bandit`：将静态安全分析工具（如 `bandit`）纳入开发工作流程。`bandit` 扫描 Python 代码以查找常见的安全漏洞，例如注入漏洞、硬编码凭据等。

    ```
    pip install bandit
    bandit -r ./src
    ```

    对包源代码运行 `bandit` 帮助在它们进入打包发布之前识别潜在的安全问题。

6.  *为* *私有仓库* *实施适当的访问控制*：如果我们使用私有包仓库，我们必须确保我们实施了强大的访问控制。仅允许授权用户访问，并使用强大的身份验证机制来保护私有包免受未经授权的访问和分发。

7.  *注意包内容*：在发布之前仔细审查包的内容。避免在分发包中包含敏感信息、不必要的文件或开发工件。仅包含对包功能至关重要的代码和资源。

### 处理安全漏洞

尽管尽了最大努力，但包中仍可能发现安全漏洞。制定处理这些漏洞的计划对于负责任的包维护至关重要。

1.  *快速准备修复方案*：一旦报告或发现安全漏洞，就优先准备修复方案。这可能涉及修补有漏洞的代码、更新依赖项或实施其他必要的安全措施。

2.  *发布包含修复方案的新版本*：发布包含安全修复方案的新版本的包。遵循语义版本控制来清楚地传达发布的性质（例如，针对安全修复的补丁发布）。

3.  *考虑从 PyPI 中撤回受影响的版本*：如果漏洞严重且可能对用户构成重大风险，请考虑从 PyPI 中撤回受影响的版本。撤回将删除发布，使其从公共可见性中消失，防止安装有漏洞的版本。

    ```
    pip install twine
    twine yank mypackage==1.0.0
    ```

    请谨慎使用 `twine yank` 命令，因为它可能会干扰依赖于已撤回版本的用户。在撤回发布前后与用户群进行清晰沟通。

4.  *与用户进行清晰沟通*：当发现并解决安全漏洞时，应与用户进行清晰和透明的沟通。提供有关漏洞、其潜在影响、修复版本以及用户应采取的更新步骤的详细信息。使用发布说明、安全通告和社区论坛等渠道传播此信息。

通过勤奋地实施这些安全考虑和实践，我们可以显著提高我们 Python 包的安全状况，保护用户，并为更安全、更值得信赖的 Python 生态系统做出贡献。

## 结论

在本章中，我们探讨了 Python 打包的领域，了解了它在 Python 项目的开发和分发中的关键作用。我们首先探讨了历史背景，早期在打包方面的挑战导致了工具和标准的开发，这些工具和标准塑造了现代打包生态系统。通过研究从 egg 文件到多才多艺的 Wheel 格式以及 `pyproject.toml` 文件的引入，我们看到了 Python 打包是如何成熟为一个强大且高效的流程的。这些进步为开发者提供了强大的工具和方法，以确保他们的项目组织良好、易于分发和维护。

在结束时，强调遵守打包的最佳实践和安全考虑的重要性至关重要。一个打包良好的 Python 项目不仅简化了用户的安装过程，还确保了代码的安全和可靠。通过利用 Setuptools、Poetry 等工具以及实施语义版本控制、测试和依赖项审计等实践，我们可以创建经得起时间考验的包。

