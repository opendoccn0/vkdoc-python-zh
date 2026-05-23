# 21. 依赖管理

在前一章中，我们探讨了 Python 打包——如何准备我们的代码以便分发，以便其他人可以轻松安装和使用它。

在此基础上，本章重点介绍 *依赖管理*——处理项目所依赖的外部库和包的过程。这些依赖项在添加功能和提高开发速度方面发挥着关键作用，而无需重新发明轮子。

尽管其重要性不言而喻，但依赖管理往往是在出现问题后才被考虑。管理不善可能导致版本冲突、安全漏洞以及跨环境的不确定行为。另一方面，适当的依赖管理使我们的项目保持稳定、安全且易于维护。

但管理依赖项并不总是那么简单。我们经常面临以下挑战：

*   跟踪多个包版本

*   解决不兼容包之间的冲突

*   确保与特定 Python 版本的兼容性

*   保持开发和生产环境之间的一致性

在本章中，我们将深入探讨 Python 的依赖管理生态系统。我们将介绍虚拟环境、版本指定符、确定性构建以及使依赖管理更具预测性和减少痛苦的工具。

## 虚拟环境

虚拟环境对于为每个项目创建隔离环境至关重要。这种隔离确保了一个项目的依赖项不会干扰另一个项目的依赖项，从而防止版本冲突并保持干净的开发环境。它们允许我们在不影响系统范围内的 Python 安装或其他项目的情况下，为单个项目创建隔离的空间，并安装和管理依赖项。

虚拟环境通过在单独的目录中创建 Python 解释器和其核心库的副本来实现。当我们激活虚拟环境时，它会调整我们的系统路径以使用这个隔离的 Python 安装。

让我们看看如何使用 Python 内置的 `venv` 模块创建和使用虚拟环境：

```

# 创建一个新的虚拟环境
python -m venv myproject_env

# 激活虚拟环境

# 在 Windows 上：
myproject_env\Scripts\activate

# 在 macOS 和 Linux 上：
source myproject_env/bin/activate

# 提示符将更改以指示活动环境
(myproject_env) $

# 根据需要安装包
pip install package_name

# 完成后取消激活虚拟环境
deactivate
```

在处理项目时，在安装依赖项之前应创建并激活一个新的独立虚拟环境。

## 管理 Python 版本

随着 Python 的发展，新的版本会发布，其中包含新的功能、改进和有时是破坏性的更改。当需要维护使用不同 Python 版本的项目、想要在各个 Python 版本上测试我们的代码或正在将项目从旧版本迁移到新版本时，管理多个 Python 版本变得至关重要。

从 `python.org` 获取的默认 Python 安装程序保证可以独立安装，而不会干扰现有的 Python 版本。然后，我们可以通过从系统安装的任何 Python 版本中选择基本解释器来创建虚拟环境。

此外，还有一些像 `pyenv` 这样的工具可以帮助我们管理多个 Python 版本。它允许我们轻松安装和切换多个 Python 版本。

以下是 `pyenv` 几个命令的简要概述：

```

# 安装特定的 Python 版本
pyenv install 3.13.0

# 设置全局 Python 版本
pyenv global 3.12.1

# 为特定项目设置本地 Python 版本
cd myproject
pyenv local 3.12.5

# 检查当前 Python 版本
pyenv version

# 列出所有可用的 Python 版本
pyenv versions
```

我们可以将 `pyenv` 与虚拟环境集成，以创建强大的工作流程：

1.  使用 `pyenv` 为我们的项目安装和选择所需的 Python 版本。

2.  使用该特定 Python 版本创建虚拟环境。

3.  激活虚拟环境并安装项目依赖项。

## 确定性构建

确定性构建确保我们的项目每次构建和运行的方式都相同，无论环境如何。这种一致性对于可靠性至关重要，并减少了生产环境中的意外行为。

在 Python 项目的上下文中，确定性构建意味着给定相同的源代码和依赖项，我们可以每次都重新创建完全相同的环境和构建输出。这种一致性对于几个原因至关重要：

1.  *可重现性*：任何人都可以精确地重新创建开发环境，正如预期的那样。

2.  *调试*：当我们确切知道我们正在使用的依赖项版本时，更容易追踪和修复问题。

3.  *协作*：团队成员可以在相同的环境中工作，从而减少系统特定问题。

4.  *部署*：我们可以确保我们的生产环境与开发和测试环境相匹配。

然而，实现真正的确定性构建可能具有挑战性。依赖项可能有它们自己的依赖项（称为传递依赖项），如果没有适当的管理，这些可能会导致不一致性。一些包可能没有为其依赖项指定确切的版本，从而导致潜在的变异性。

在接下来的部分中，我们将探讨一些避免跨环境潜在依赖项问题的技术。

### 依赖指定符

依赖指定符允许我们定义项目可以使用哪些版本的包。通过在需求中指定版本范围，我们可以在确保兼容性的同时，仍然允许更新有一定的灵活性。依赖指定符遵循最初在 PEP 440 中设定的指南。目前，该标准由 Python 打包权威机构（PyPA）维护，并在 Python 打包用户指南中在线提供（[`https://packaging.python.org/en/latest/specifications/dependency-specifiers/`](https://packaging.python.org/en/latest/specifications/dependency-specifiers/))。这种标准化确保所有 Python 打包工具对版本号和约束的解释是一致的。

让我们分析一些常见的版本指定符格式：

1.  *精确版本*：`==X.Y.Z`
    *   *示例*：`==3.7.2`（仅接受版本 3.7.2）

2.  *大于或等于*：`>=X.Y.Z`
    *   *示例*：`>=2.1.0`（接受 2.1.0、2.1.1、2.2.0、3.0.0 等）

3.  *小于*：`<X.Y.Z`
    *   *示例*：`<4.0.0`（接受 3.9.9、3.8.0、2.0.0 等，但不包括 4.0.0 或更新的版本）

4.  *兼容版本*：`~=X.Y.Z`
    *   *示例*：`~=2.2.3`（接受 2.2.3、2.2.4 和 2.2.10，但不接受 2.3.0 或 3.0.0）

    *   `~=2.2`（接受 2.3、2.4 和 2.10，但不接受 3.0 或 3.0.1）

5.  *版本排除*：`!=X.Y.Z`
    *   *示例*：`!=1.3.5`（接受除 1.3.5 之外的所有版本）

我们还可以将这些指定符组合起来以实现更精确的控制：

```
requests>=2.20.0,<3.0.0
```

这意味着“使用从 2.20.0 到但不包括 3.0.0 的任何 requests 版本。”

以下是一些使用版本指定符的最佳实践：

1.  *尽可能具体*：如果项目与特定版本兼容，通常最安全的是将其锁定到该精确版本。

2.  *使用范围以增加灵活性*：当您对兼容性有信心时（例如，在遵循语义版本化的库中），使用范围以允许进行小版本更新和错误修复。

3.  *避免过于宽泛的指定符*：仅使用`>=`而没有上限可能导致意外的破坏性更改。

4.  *考虑语义版本化*：许多项目遵循语义版本化（MAJOR.MINOR.PATCH）。在这种情况下，`~=2.1.0`将允许补丁（2.1.1、2.1.2 等），但不允许小版本或大版本更新。

5.  *定期更新*：定期审查和更新依赖项，以从错误修复和安全补丁中受益。

6.  *彻底测试*：更改版本指定符时，始终彻底测试项目以确保兼容性。

### 锁定依赖项

版本锁定对于实现真正确定性的构建是必要的。版本锁定包括依赖项的确切版本（包括传递依赖项）。通过锁定版本，我们可以确保每次构建项目时都使用相同的版本。这防止了由于更新或依赖项更改而引起的不期望的问题。像`pip freeze`这样的工具帮助我们生成包含固定版本的`requirements.txt`文件，确保跨环境的一致性。

*   `pip freeze > requirements.txt`：生成包含当前环境包版本的`requirements.txt`文件

*   `pip install -r requirements.txt`：从`requirements.txt`文件安装包（指定了确切版本），确保使用相同的版本

其他工具，如 Pipenv 或 Poetry，使用锁定文件来实现确定性构建。锁定文件是项目所有直接和传递依赖项的详细记录，包括它们的精确版本。像 Poetry、Pipenv 和 pip-tools 这样的工具生成这些锁定文件，通常具有`poetry.lock`、`Pipfile.lock`或`requirements.lock`等名称。

使用锁定文件的好处包括

1.  *精确复制*：每个依赖项都锁定到特定版本。

2.  *安装更快*：解析器不需要每次都计算依赖项。

3.  *防止冲突*：锁定文件可以早期捕获并防止依赖项冲突。

4.  *可审计性*：更容易审查和跟踪依赖项随时间的变化。

我们将在接下来的章节中探讨这些工具。

## 工具

有各种工具可以帮助我们有效地管理依赖项。在这里，我们将探讨一些最受欢迎的工具及其关键特性。

### `pip`

`pip`是 Python 的默认包管理器，允许我们轻松安装、更新和管理包。从 Python 3.4 开始，`pip`是 Python 标准安装的一部分。

让我们看看一些基本的 pip 命令：

```

# 安装一个包
pip install package_name

# 安装特定版本
pip install package_name==1.2.3

# 升级一个包
pip install --upgrade package_name

# 卸载一个包
pip uninstall package_name

# 列出已安装的包
pip list

# 显示包的详细信息
pip show package_name

# 从需求文件安装包
pip install -r requirements.txt
```

当我们使用 pip 安装包时，它会通过一个称为依赖项解析的过程。以下是它是如何工作的：

1.  Pip 读取包的元数据以确定其依赖项。

2.  然后检查这些依赖项是否已经安装。

3.  如果没有，它尝试找到与这些依赖项兼容的版本，以及与我们要安装的包兼容。

4.  此过程递归地对所有依赖项及其子依赖项进行。

5.  一旦 pip 确定了一组满足所有要求的包，它就会继续安装。

此过程有时可能导致冲突，尤其是在具有许多依赖项的复杂项目中。这就是`pip check`命令派上用场的地方：

```
pip check
```

此命令验证所有已安装的包是否具有兼容的依赖项。如果有任何问题，它将报告这些问题，帮助我们识别和解决冲突。

作为默认包管理器，`pip`非常受欢迎。然而，它缺少像自动生成锁定文件这样的功能。

如果我们需要手动将当前安装的包复制到另一个环境，我们可以使用 pip freeze 生成一个冻结的 requirements.txt 文件。`pip freeze`给我们提供了当前环境中安装的精确版本的需求。我们可以使用`pip freeze > requirements.txt`将其写入文件以生成带版本的需求，例如：

```
pip install flask
pip install django
pip freeze > requirements.txt
pip check # 未发现损坏的需求。
```

生成的需求文件将包含如下所示的精确版本指定符：

```
asgiref==3.8.1
blinker==1.8.2
click==8.1.7
colorama==0.4.6
Django==5.1.2
Flask==3.0.3
itsdangerous==2.2.0
Jinja2==3.1.4
MarkupSafe==3.0.2
sqlparse==0.5.1
tzdata==2024.2
Werkzeug==3.1.1
```

我们可以使用此需求文件在新的环境中安装完全相同的依赖项。这种方法通常用于较小的项目，以创建确定性构建。

### **pip-tools**

pip-tools 是一组命令行工具，它扩展了 pip 的功能，主要专注于生成和管理需求文件。它特别适用于创建确定性的构建。

*pip-tools 的关键命令*：

1.  *pip-compile*：`pip-compile` 命令允许您从在 `pyproject.toml`、`setup.cfg`、`setup.py` 或 `requirements.in` 中指定的依赖项编译 `requirements.txt` 文件。

2.  *pip-sync*：确保虚拟环境与 `requirements.txt` 中指定的内容完全匹配。此命令安装编译的需求文件中指定的必要软件包。

以下是使用 pip-tools 的方法：

```

# 安装 pip-tools
pip install pip-tools

# 创建一个包含顶级依赖项的 requirements.in 文件
echo "requests" > requirements.in

# 编译 requirements.txt 文件
pip-compile requirements.in

# 将您的环境与编译后的需求同步
pip-sync requirements.txt
```

pip-tools 有助于弥合 pip 的简单性与更稳健的依赖项管理需求之间的差距。

以下是一个 `requirements.in` 文件示例：

```
flask
requests
```

当使用 `pip-compile` 编译时，它将生成以下 `requirements.txt` 文件：

```

#

# 此文件由 pip-compile 使用 Python 3.11 自动生成

# 通过以下命令：

#

#    pip-compile

#
blinker==1.8.2

# via flask
certifi==2024.8.30

# via requests
charset-normalizer==3.4.0

# via requests
click==8.1.7

# via flask
colorama==0.4.6

# via click
flask==3.0.3

# via -r requirements.in
idna==3.10

# via requests
itsdangerous==2.2.0

# via flask
jinja2==3.1.4

# via flask
markupsafe==3.0.2

# via

#   jinja2

#   werkzeug
requests==2.32.3

# via -r requirements.in
urllib3==2.2.3

# via requests
werkzeug==3.1.1

# via flask
```

编译后的需求指定了我们的依赖项和传递依赖项的确切版本。这将帮助我们创建确定性的环境。

要删除软件包，我们可以从 `requirements.in` 文件中删除相同的条目，然后再次运行 `pip-compile`。当想要升级软件包版本时，可以使用 `pip-compile --upgrade`，这将切换到软件包的最新稳定版本。

以下是从 Microsoft 的 responsible-ai-toolbox 库中提取的 GitHub 动作工作流程文件，展示了在 CI/CD 环境中使用 pip-tools 的用法：

```
name: CI rai_core_flask
on:
push:
branches: [main]
jobs:
ci-rai-core-flask:
strategy:

# 在一个任务失败时继续运行剩余的矩阵任务

# 以避免多次重新运行所有任务
fail-fast: false
matrix:
operatingSystem:
[ubuntu-20.04, ubuntu-latest, macos-latest, windows-latest]
pythonVersion: ["3.8", "3.9", "3.10", "3.11"]
runs-on: ${{ matrix.operatingSystem }}
steps:
- uses: actions/checkout@v4
- name: 设置 Python ${{ matrix.pythonVersion }}
uses: actions/setup-python@v5
with:
python-version: ${{ matrix.pythonVersion }}
- if: ${{ matrix.pythonVersion == '3.8' || matrix.pythonVersion == '3.9' || matrix.pythonVersion == '3.10' || matrix.pythonVersion == '3.11' }}
name: 为 python gte 3.8 设置工具
run: |
python -m pip install --upgrade pip
pip install --upgrade setuptools
pip install --upgrade "pip-tools<=7.1.0"
- name: Pip 编译
run: |
pip-compile requirements-dev.txt -o requirements-dev-comp.txt
cat requirements-dev-comp.txt
working-directory: rai_core_flask
- name: 上传需求
uses: actions/upload-artifact@v3
with:
name: requirements-dev-comp.txt
path: rai_core_flask/requirements-dev-comp.txt
- name: 安装依赖项
run: |
pip-sync requirements-dev-comp.txt
working-directory: rai_core_flask
- name: 安装软件包
run: |
pip install -v -e .
working-directory: rai_core_flask
- name: 运行测试
run: |
pytest -s -v --durations=10 --doctest-modules --junitxml=junit/test-results.xml --cov=rai_core_flask --cov-report=xml --cov-report=html
working-directory: rai_core_flask
...
```

在此，工作流程使用 `pip-tools`：

1.  为不同的 Python 版本（3.8-3.11）生成精确的依赖项。

2.  在多个操作系统上测试软件包。

3.  确保构建和测试的可重复性。

### **pipenv**

`pipenv` 是一个结合了 `pip` 和 `virtualenv` 的工具，提供了一种无缝管理依赖和虚拟环境的方法。它简化了创建和管理虚拟环境的过程，并自动生成 `Pipfile` 和 `Pipfile.lock` 以锁定依赖。

*Pipenv 的关键特性*：

1.  自动虚拟环境管理

2.  依赖解析和锁文件生成 (`Pipfile.lock`)

3.  安全漏洞检查 (`pipenv check` 命令)

```
    # 安装 Pipenv
    pip install pipenv
    # 初始化新项目
    pipenv --python 3.9
    # 安装包
    pipenv install requests
    # 激活 Pipenv shell
    pipenv shell
    # 在虚拟环境中运行脚本
    pipenv run python my_script.py
    ```

Pipenv 的 `Pipfile` 和 `Pipfile.lock` 提供了一种比传统的 `requirements.txt` 文件更现代和全面的依赖管理方法。

以下是一个使用 `pipenv` 安装包的示例：

```
(3.11venv) > pipenv install requests
通知：
Pipenv 发现自己在虚拟环境中运行，因此它将自动使用该环境，而不是为任何项目创建自己的环境。您可以将
PIPENV_IGNORE_VIRTUALENVS=1 设置为强制 pipenv 忽略该环境并创建自己的环境。
您可以将 PIPENV_VERBOSITY=-1 设置为抑制此警告。
为该项目创建 Pipfile...
未找到 Pipfile.lock，正在创建...
锁定 [packages] 依赖...
锁定 [dev-packages] 依赖...
更新 Pipfile.lock (ed6d5d614626ae28e274e453164affb26694755170ccab3aa5866f093d51d3e4)!
要激活此项目的虚拟环境，请运行 pipenv shell。
或者，使用 pipenv run 在虚拟环境中运行命令。
安装 requests...
安装成功
要激活此项目的虚拟环境，请运行 pipenv shell。
或者，使用 pipenv run 在虚拟环境中运行命令。
从 Pipfile.lock (51d3e4) 安装依赖...
所有依赖都已更新！
在依赖中升级 requests...
构建需求...
解析依赖...
成功！
```

`pipenv` 可以在不存在时创建虚拟环境。它还可以安装 `requirements.txt` 文件中的依赖，将它们转换为 `Pipfile`，并输出 `Pipfile.lock` 文件。

上面的输出将生成一个 `Pipfile`，如下所示：

```
[[source]]
url = "https://pypi.org/simple"
verify_ssl = true
name = "pypi"
[packages]
requests = "*"
[dev-packages]
[requires]
python_version = "3.11"
```

运行 `pipenv install` 将生成一个 `Pipfile.lock`，其中包含当前环境中安装的确切要求版本。

以下是安装 `requests` 库时生成的 `Pipfile.lock`：

```
{
"_meta": {
"hash": {
"sha256": "ff88c6939e3090788e917cfdecf1af872168b83c8803457853061495493b5a71"
},
"pipfile-spec": 6,
"requires": {
"python_version": "3.11"
},
"sources": [
{
"name": "pypi",
"url": "https://pypi.org/simple",
"verify_ssl": true
}
]
},
"default": {
"certifi": {
"hashes": [
sha256:922820b53db7a7257ffbda3f597266d435245903d80737e34f8a45ff3e3230d8,
sha256:bec941d2aa8195e248a60b31ff9f0558284cf01a52591ceda73ea9afffd69fd9
],
"markers": "python_version >= '3.6'",
"version": "==2024.8.30"
},
...
"requests": {
"hashes": [
"sha256:55365417734eb18255590a9ff9eb97e9e1da868d4ccd6402399eaf68af20a760",
"sha256:70761cfe03c773ceb22aa2f671b4757976145175cdfca038c02654d061d6dcc6"
],
"index": "pypi",
"markers": "python_version >= '3.8'",
"version": "==2.32.3"
},
"urllib3": {
"hashes": [
"sha256:ca899ca043dcb1bafa3e262d73aa25c465bfb49e0bd9dd5d59f1d0acba2f8fac",
"sha256:e7d814a81dad81e6caf2ec9fdedb284ecc9c73076b62654547cc64ccdcae26e9"
],
"markers": "python_version >= '3.8'",
"version": "==2.2.3"
}
},
"develop": {}
}
```

为了复制相同的环境，应使用 `pipenv sync` 命令。它将在执行环境中安装锁文件中指定的相同要求版本。

以下是来自 JQ 的一个工作流程文件，JQ 是一个命令行 JSON 处理库，展示了在 CI/CD 环境中 Pipenv 的使用：

```

# 文件：jq/.github/workflows/website.yml
name: 更新网站
on:
push:
branches:
- master
paths:
- 'docs/**'
concurrency: website
permissions:
contents: write
jobs:
website:
runs-on: ubuntu-latest
steps:
- name: 检出代码
uses: actions/checkout@v4
with:
fetch-depth: 0
- name: 设置 Python
uses: actions/setup-python@v5
with:
python-version: '3.11'
cache: pipenv
- name: 安装 pipenv
run: pip install pipenv
- name: 安装依赖
run: pipenv sync
working-directory: docs
- name: 更新网站
run: scripts/update-website
- name: 提交更改
run: |
if ! git diff --quiet; then
git add --all
git config user.name 'github-actions[bot]'
git config user.email 'github-actions[bot]@users.noreply.github.com'
git commit -m '更新网站'
git push origin gh-pages
fi
```

在此，`pipenv` 使用 `sync` 命令来复制推送的环境依赖。

### `pdm`

`PDM` 是一款提供现代且易于管理依赖项和项目的工具。

*PDM 的关键特性*：

*   支持 PEP 621 项目元数据 (pyproject.toml)

*   生成锁定文件以实现确定性构建

*   支持虚拟环境管理

*PDM 基本用法*：

```

# 安装 PDM
pip install pdm

# 初始化新项目
pdm init

# 添加依赖项
pdm add requests

# 安装依赖项
pdm install

# 运行脚本
pdm run python my_script.py
```

`pdm init` 命令通过交互式向导初始化项目。它允许用户从系统中的不同 Python 版本中选择。该命令通过创建 `pyproject.toml` 文件、src 目录、测试目录、readme 文件等来自举项目。它可以用于构建软件包以及管理常规应用程序。

以下是 `pdm-init` 生成的 `pyproject.toml`：

```
[project]
name = "pdm-project"
version = "0.1.0"
description = "PDM 软件包的默认模板"
authors = [
{name = "Adarsh D", email = "adarshdevamritham@gmail.com"},
]
dependencies = ["requests>=2.32.3"]
requires-python = "==3.11.*"
readme = "README.md"
license = {text = "MIT"}
[tool.pdm]
distribution = false
```

安装 requests 库会生成以下 `pdm.lock` 文件。

```

# 此文件由 PDM 自动生成。

# 不建议手动编辑。
[metadata]
groups = ["default"]
strategy = ["inherit_metadata"]
lock_version = "4.5.0"
content_hash = "sha256:18ae299931cbf788151c0ca0553315b61b22f5a01443a26471fe89e196127a7c"
[[metadata.targets]]
requires_python = "==3.11.*"
[[package]]
name = "certifi"
version = "2024.8.30"
requires_python = ">=3.6"
summary = "提供 Mozilla 的 CA Bundle 的 Python 包。"
groups = ["default"]
files = [
{file = "certifi-2024.8.30-py3-none-any.whl", hash = "sha256:922820b53db7a7257ffbda3f597266d435245903d80737e34f8a45ff3e3230d8"},
{file = "certifi-2024.8.30.tar.gz", hash = "sha256:bec941d2aa8195e248a60b31ff9f0558284cf01a52591ceda73ea9afffd69fd9"},
]
...
[[package]]
name = "requests"
version = "2.32.3"
requires_python = ">=3.8"
summary = "面向人类的 Python HTTP 库。"
groups = ["default"]
dependencies = [
"certifi>=2017.4.17",
"charset-normalizer=2",
"idna=2.5",
"urllib3=1.21.1",
]
files = [
{file = "requests-2.32.3-py3-none-any.whl", hash = "sha256:70761cfe03c773ceb22aa2f671b4757976145175cdfca038c02654d061d6dcc6"},
{file = "requests-2.32.3.tar.gz", hash = "sha256:55365417734eb18255590a9ff9eb97e9e1da868d4ccd6402399eaf68af20a760"},
]
[[package]]
name = "urllib3"
version = "2.2.3"
requires_python = ">=3.8"
summary = "具有线程安全连接池、文件上传等功能的 HTTP 库。"
groups = ["default"]
files = [
{file = "urllib3-2.2.3-py3-none-any.whl", hash = "sha256:ca899ca043dcb1bafa3e262d73aa25c465bfb49e0bd9dd5d59f1d0acba2f8fac"},
{file = "urllib3-2.2.3.tar.gz", hash = "sha256:e7d814a81dad81e6caf2ec9fdedb284ecc9c73076b62654547cc64ccdcae26e9"},
]
```

要更新包，可以使用 `pdm update` 命令。可以使用 `pdm remove` 命令删除包。

PDM 通过其依赖项分组功能支持将依赖项组织到逻辑组中。我们可以在 `pyproject.toml` 中定义单独的组，如 "dev" 或 "test"，这使得管理不同开发阶段的依赖项集合变得更容易。可以按组选择性地安装依赖项，这有助于保持开发环境精简且针对特定目的。

考虑以下 `pyproject.toml` 文件：

```
[project]
dependencies = ["requests"]  # 生产依赖项
[project.optional-dependencies]
extra1 = ["flask"]           # 可选依赖项组 1
extra2 = ["django"]          # 可选依赖项组 2
[dependency-groups]
dev1 = ["pytest"]            # 开发依赖项组 1
dev2 = ["mkdocs"]            # 开发依赖项组 2
```

以下命令安装了依赖项，如所示：

*   `pdm install`：安装锁定文件中锁定的所有组

*   `pdm install -G extra1`：安装生产依赖项、开发依赖项和“extra1”可选组

*   `pdm install -G dev1`：安装生产依赖项和仅“dev1”开发组

*   `pdm install --prod`：仅安装生产依赖项

以下来自 *xiaomusic* 的 dockerfile 展示了在构建应用程序时使用 PDM 的示例：

```
FROM hanxi/xiaomusic:builder AS builder
ENV DEBIAN_FRONTEND=noninteractive
RUN pip install -U pdm
ENV PDM_CHECK_UPDATE=false
WORKDIR /app
COPY pyproject.toml README.md .
COPY xiaomusic/ ./xiaomusic/
COPY plugins/ ./plugins/
COPY xiaomusic.py .
RUN pdm install --prod --no-editable
FROM hanxi/xiaomusic:runtime
WORKDIR /app
COPY --from=builder /app/.venv /app/.venv
COPY --from=builder /app/xiaomusic/ ./xiaomusic/
COPY --from=builder /app/plugins/ ./plugins/
COPY --from=builder /app/xiaomusic.py .
ENV XIAOMUSIC_HOSTNAME=192.168.2.5
ENV XIAOMUSIC_PORT=8090
VOLUME /app/conf
VOLUME /app/music
EXPOSE 8090
ENV TZ=Asia/Shanghai
ENV PATH=/app/.venv/bin:$PATH
ENTRYPOINT [".venv/bin/python3","xiaomusic.py"]
```

在 dockerfile 中，命令 `pdm install --prod --no-editable` 以非可编辑模式仅安装生产依赖项（不包括开发依赖项），这使得它非常适合不需要开发工具的部署环境。

### **uv**

`uv` 是一个相对较新的、极快的用 Rust 编写的 Python 包安装器和解析器。它旨在通过提供相同的功能以及最小更改来替换大多数当前的依赖项管理工具，通过 Rust 提供的良好速度提升。它也可以用作 pip 的替代品，提供显著的速度提升。

`uv` 可以使用官方 uv 网站上提供的安装程序（[`https://docs.astral.sh/uv/getting-started/installation/`](https://docs.astral.sh/uv/getting-started/installation/)）或通过 pip (`pip install uv`) 全局安装。

*uv 的关键特性*：

*   极快的包安装和解析

*   与现有的 requirements.txt 和 pyproject.toml 文件兼容

*   可以生成锁定文件以实现确定性构建

以下命令显示了 `uv` 作为 `pip` 替代品的用法：

```

# 安装 uv
pip install uv

# 安装包
uv pip install requests

# 从 requirements.txt 安装
uv pip install -r requirements.txt

# 生成锁定文件
uv pip compile requirements.txt -o requirements.lock
```

当使用 `uv pip` 而不是 `pip` 时，速度提升通常非常显著，通常快几倍。速度提升来自 `uv pip` 的并行依赖项解析、并发下载和缓存，以及其基于 Rust 的实现，该实现更有效地处理包安装。`uv` 的速度可以显着提高工作流程效率，特别是对于具有许多依赖项的项目。

除了作为 pip 替代品之外，`uv` 还提供了一套全面的 Python 环境管理、依赖项处理和软件包分发的工具。

它可以

*   安装 Python。

*   生成 pyproject.toml 文件。

*   管理依赖项。

*   生成锁定文件。

*   构建和发布软件包。

以下是其他 `uv` 命令：

```

# 安装 Python 并创建虚拟环境
uv python 3.11.5
uv venv

# 初始化项目并管理依赖项
uv init                     # 生成 pyproject.toml
uv add fastapi              # 添加包
uv add pytest --dev         # 添加开发依赖项
uv remove requests          # 删除包
uv lock                     # 生成锁定文件
uv sync                     # 从锁定文件安装
```

以下是安装 requests 库后生成的 `uv.lock` 文件：

```

# 此文件由 PDM 自动生成。

# 不建议手动编辑。
[metadata]
groups = ["default"]
strategy = ["inherit_metadata"]
lock_version = "4.5.0"
content_hash = "sha256:18ae299931cbf788151c0ca0553315b61b22f5a01443a26471fe89e196127a7c"
[[metadata.targets]]
requires_python = "==3.11.*"
[[package]]
name = "certifi"
version = "2024.8.30"
requires_python = ">=3.6"
summary = "提供 Mozilla 的 CA Bundle 的 Python 包。"
groups = ["default"]
files = [
{file = "certifi-2024.8.30-py3-none-any.whl", hash = "sha256:922820b53db7a7257ffbda3f597266d435245903d80737e34f8a45ff3e3230d8"},
{file = "certifi-2024.8.30.tar.gz", hash = "sha256:bec941d2aa8195e248a60b31ff9f0558284cf01a52591ceda73ea9afffd69fd9"},
]
...
[[package]]
name = "requests"
version = "2.32.3"
requires_python = ">=3.8"
summary = "面向人类的 Python HTTP 库。"
groups = ["default"]
dependencies = [
"certifi>=2017.4.17",
"charset-normalizer=2",
"idna=2.5",
"urllib3=1.21.1",
]
files = [
{file = "requests-2.32.3-py3-none-any.whl", hash = "sha256:70761cfe03c773ceb22aa2f671b4757976145175cdfca038c02654d061d6dcc6"},
{file = "requests-2.32.3.tar.gz", hash = "sha256:55365417734eb18255590a9ff9eb97e9e1da868d4ccd6402399eaf68af20a760"},
]
[[package]]
name = "urllib3"
version = "2.2.3"
requires_python = ">=3.8"
summary = "具有线程安全连接池、文件上传等功能的 HTTP 库。"
groups = ["default"]
files = [
{file = "urllib3-2.2.3-py3-none-any.whl", hash = "sha256:ca899ca043dcb1bafa3e262d73aa25c465bfb49e0bd9dd5d59f1d0acba2f8fac"},
{file = "urllib3-2.2.3.tar.gz", hash = "sha256:e7d814a81dad81e6caf2ec9fdedb284ecc9c73076b62654547cc64ccdcae26e9"},
]
```

```
version = 1
requires-python = ">=3.11"
[[package]]
name = "certifi"
version = "2024.8.30"
source = { registry = "https://pypi.org/simple" }
sdist = { url = "https://files.pythonhosted.org/packages/b0/ee/9b19140fe824b367c04c5e1b369942dd754c4c5462d5674002f75c4dedc1/certifi-2024.8.30.tar.gz", hash = "sha256:bec941d2aa8195e248a60b31ff9f0558284cf01a52591ceda73ea9afffd69fd9", size = 168507 }
wheels = [
{ url = "https://files.pythonhosted.org/packages/12/90/3c9ff0512038035f59d279fddeb79f5f1eccd8859f06d6163c58798b9487/certifi-2024.8.30-py3-none-any.whl", hash = "sha256:922820b53db7a7257ffbda3f597266d435245903d80737e34f8a45ff3e3230d8", size = 167321 },
]
...
[[package]]
name = "idna"
version = "3.10"
source = { registry = "https://pypi.org/simple" }
sdist = { url = "https://files.pythonhosted.org/packages/f1/70/7703c29685631f5a7590aa73f1f1d3fa9a380e654b86af429e0934a32f7d/idna-3.10.tar.gz", hash = "sha256:12f65c9b470abda6dc35cf8e63cc574b1c52b11df2c86030af0ac09b01b13ea9", size = 190490 }
wheels = [
{ url = "https://files.pythonhosted.org/packages/76/c6/c88e154df9c4e1a2a66ccf0005a88dfb2650c1dffb6f5ce603dfbd452ce3/idna-3.10-py3-none-any.whl", hash = "sha256:946d195a0d259cbba61165e88e65941f16e9b36ea6ddb97f00452bae8b1287d3", size = 70442 },
]
[[package]]
name = "requests"
version = "2.32.3"
source = { registry = "https://pypi.org/simple" }
dependencies = [
{ name = "certifi" },
{ name = "charset-normalizer" },
{ name = "idna" },
{ name = "urllib3" },
]
sdist = { url = "https://files.pythonhosted.org/packages/63/70/2bf7780ad2d390a8d301ad0b550f1581eadbd9a20f896afe06353c2a2913/requests-2.32.3.tar.gz", hash = "sha256:55365417734eb18255590a9ff9eb97e9e1da868d4ccd6402399eaf68af20a760", size = 131218 }
wheels = [
{ url = "https://files.pythonhosted.org/packages/f9/9b/335f9764261e915ed497fcdeb11df5dfd6f7bf257d4a6a2a686d80da4d54/requests-2.32.3-py3-none-any.whl", hash = "sha256:70761cfe03c773ceb22aa2f671b4757976145175cdfca038c02654d061d6dcc6", size = 64928 },
]
[[package]]
name = "urllib3"
version = "2.2.3"
source = { registry = "https://pypi.org/simple" }
sdist = { url = "https://files.pythonhosted.org/packages/ed/63/22ba4ebfe7430b76388e7cd448d5478814d3032121827c12a2cc287e2260/urllib3-2.2.3.tar.gz", hash = "sha256:e7d814a81dad81e6caf2ec9fdedb284ecc9c73076b62654547cc64ccdcae26e9", size = 300677 }
wheels = [
{ url = "https://files.pythonhosted.org/packages/ce/d9/5f4c13cecde62396b0d3fe530a50ccea91e7dfc1ccf0e09c228841bb5ba8/urllib3-2.2.3-py3-none-any.whl", hash = "sha256:ca899ca043dcb1bafa3e262d73aa25c465bfb49e0bd9dd5d59f1d0acba2f8fac", size = 126338 },
]
[[package]]
name = "uv-demo"
version = "0.1.0"
source = { virtual = "." }
dependencies = [
{ name = "requests" },
]
[package.metadata]
requires-dist = [{ name = "requests", specifier = ">=2.32.3" }]
```
它也可以使用以下命令作为`pip-tools`的替代品：

*   `uv pip compile`：将需求编译到锁文件中。

*   `uv pip sync`：将环境与锁文件同步。

来自*Jurigged*的工作流程文件展示了在 CI 环境中使用`uv`的方法：

```
name: Python 包
on:
push:
branches: [ master ]
pull_request:
branches: [ master ]
jobs:
lint:
runs-on: ubuntu-latest
strategy:
matrix:
python-version: ['3.12']
steps:
- name: 检出代码
uses: actions/checkout@v3
- name: 设置 uv
uses: hynek/setup-cached-uv@v2
with:
cache-dependency-path: uv.lock
- name: 锁定 Python 版本
run: uv python pin ${{ matrix.python-version }}
- name: 代码检查
run: uvx ruff check
- name: 检查格式
run: uvx ruff format --check
test:
runs-on: ubuntu-latest
strategy:
matrix:
settings:
- python: '3.9'
coverage: false
- python: '3.10'
coverage: false
- python: '3.11'
coverage: false
- python: '3.12'
coverage: true
steps:
- name: 检出代码
uses: actions/checkout@v3
- name: 设置 uv
uses: hynek/setup-cached-uv@v2
with:
cache-dependency-path: uv.lock
- name: 锁定 Python 版本
run: uv python pin ${{ matrix.settings.python }}
- name: 同步依赖项
run: uv sync --all-extras
- name: 使用 pytest 测试
if: ${{ !matrix.settings.coverage }}
run: uv run pytest tests/
- name: 使用 pytest 和覆盖率测试
if: ${{ matrix.settings.coverage }}
run: uv run pytest --cov=src --cov-report term-missing tests/
- name: 验证覆盖率
if: ${{ matrix.settings.coverage }}
run: uv run coverage report | tail -1 | egrep "TOTAL +[0-9]+ +0 +100%"
```
在文件中

*   `uv python pin <version>`：为环境设置特定的 Python 版本

*   `uvx ruff check`：使用 Ruff 进行代码检查（`uv run ruff check`的缩写）

*   `uvx ruff format`：使用 Ruff 检查代码格式

*   `uv sync --all-extras`：安装所有依赖项，包括来自锁文件的可选额外依赖项

*   `uv run pytest`：在 uv 环境中执行 pytest

*   `uv run coverage`：在 uv 环境中运行覆盖率命令

虽然像 Pipenv 和 pip-tools 这样的工具很好地完成了它们的目的，但`uv`为 Python 项目管理提供了一个有吸引力的替代方案。它在包安装和依赖项解析方面的显著性能改进，以及直观的命令接口，使其在构建时间重要的项目中非常有价值。
```

## 依赖冲突

当不同的包需要同一依赖的不同版本时，就会发生依赖冲突。这些冲突可能导致我们的项目出现问题，引发错误和意外行为。

要深入了解依赖问题，我们可以利用 `pipdeptree` 库。这是一个帮助我们可视化项目依赖树的工具。它提供了所有依赖及其版本的清晰概述，使得识别和解决冲突变得更加容易。

`pipdeptree` 的*主要功能*：

1.  以树形格式显示依赖项

2.  突出显示冲突依赖项

3.  可以生成 JSON 格式的输出以供进一步处理

4.  可以使用 Graphviz 将依赖项可视化为真实图表

以下是使用 pipdeptree 的方法：

```

# 安装 pipdeptree
pip install pipdeptree

# 显示依赖树
pipdeptree

# 仅显示冲突依赖项
pipdeptree --warn silence

# 生成 JSON 输出
pipdeptree --json-tree
```

以下要求在安装时可能会生成冲突：

```
flask==3.0.3
jinja2==2.11.3
```

`pip` 成功安装了这两个包，并警告依赖项存在冲突。

可以使用 `pip check` 命令来检测依赖冲突，它会产生以下输出 `flask 3.0.3 需要 Jinja2>=3.1.2，但你安装的是 jinja2 2.11.3`。

在相同的环境中运行 `pipdeptree` 会生成以下输出，它更为详细：

```
Warning!!! 可能存在冲突的依赖项：
* Flask==3.0.3
- Jinja2 [所需版本：>=3.1.2，已安装版本：2.11.3]

Flask==3.0.3
├── blinker [所需版本：>=1.6.2，已安装版本：1.8.2]
├── click [所需版本：>=8.1.3，已安装版本：8.1.7]
│   └── colorama [所需版本：任何，已安装版本：0.4.6]
├── itsdangerous [所需版本：>=2.1.2，已安装版本：2.2.0]
├── Jinja2 [所需版本：>=3.1.2，已安装版本：2.11.3]
│   └── MarkupSafe [所需版本：>=0.23，已安装版本：3.0.2]
└── Werkzeug [所需版本：>=3.0.0，已安装版本：3.1.1]
└── MarkupSafe [所需版本：>=2.1.1，已安装版本：3.0.2]
pipdeptree==2.23.4
├── packaging [所需版本：>=24.1，已安装版本：24.1]
└── pip [所需版本：>=24.2，已安装版本：24.3.1]
setuptools==65.5.0
```

Pipenv 也提供了一条命令来检测冲突。运行 `pipenv graph --json` 会生成以下输出：

```
[
{
"package": {
"key": "flask",
"package_name": "Flask",
"installed_version": "3.0.3"
},
"dependencies": [
{
"key": "blinker",
"package_name": "blinker",
"installed_version": "1.8.2",
"required_version": ">=1.6.2"
},
{
"key": "click",
"package_name": "click",
"installed_version": "8.1.7",
"required_version": ">=8.1.3"
},
{
"key": "itsdangerous",
"package_name": "itsdangerous",
"installed_version": "2.2.0",
"required_version": ">=2.1.2"
},
{
"key": "jinja2",
"package_name": "Jinja2",
"installed_version": "2.11.3",
"required_version": ">=3.1.2"
},
{
"key": "werkzeug",
"package_name": "Werkzeug",
"installed_version": "3.1.1",
"required_version": ">=3.0.0"
}
]
},
...
]
```

通过使用 `pipdeptree`、`pip check` 等工具，我们可以更容易地识别和解决依赖冲突，确保我们的项目保持稳定和可预测。

## 依赖管理中的安全性

在管理依赖时，安全性应始终放在首位。恶意行为者经常针对包生态系统，Python 的流行使其成为一个有吸引力的目标。让我们探讨一些关键的安全问题以及如何减轻它们。

### 拼写欺骗攻击

拼写欺骗是一种攻击方式，恶意行为者发布与流行包非常相似的包，希望开发者由于拼写错误而意外安装它们，例如：

*   `requests`（合法）与 `reqeusts`（潜在的拼写欺骗）

*   `beautifulsoup`（合法）与 `beautifulsoup4`（合法）与 `beautifulsoup5`（潜在的拼写欺骗）

为了防止拼写欺骗：

1.  在安装前仔细检查包名。

2.  使用要求文件或锁定文件来指定确切的包名。

3.  考虑使用 `safety` 等工具来检查已知恶意包。

### 供应链攻击

供应链攻击发生在攻击者破坏合法包或其分发渠道时。这可能发生在包维护者的账户被黑或镜像站点被破坏的情况下。为了减轻供应链攻击：

1.  在要求文件中使用包哈希。

2.  定期更新依赖项以获取安全补丁。

3.  为关键项目使用私有 PyPI 镜像。

4.  考虑使用 `pip-audit` 等工具来检查依赖项中的已知漏洞。

### 依赖项审计

在本节中，我们将探讨一些工具和技术来审计和确保我们的依赖项。

#### Pip-audit

由 Python 包管理权威机构（PyPA）维护的 `pip-audit` 工具，扫描 Python 环境和要求文件以查找已知漏洞。它利用 Python 包管理顾问数据库（PyPI Advisor）来识别已安装包中的安全问题，是一个官方、社区支持的依赖项安全扫描解决方案。

```

# 安装 pip-audit
pip install pip-audit

# 审计你的依赖项
pip-audit
```

要检查命令，我们可以安装 Django 的旧版本（`pip install django==4.1`）并运行 `pip-audit`。它会产生如下结果：

```
在 1 个包中发现了 9 个已知漏洞
名称   版本 ID                  修复版本
------ ------- ------------------- -------------------
django 4.1     PYSEC-2022-304      3.2.16,4.0.8,4.1.2
django 4.1     PYSEC-2023-13       3.2.18,4.0.10,4.1.7
django 4.1     PYSEC-2023-12       3.2.17,4.0.9,4.1.6
django 4.1     PYSEC-2023-61       3.2.19,4.1.9,4.2.1
django 4.1     PYSEC-2023-100      3.2.20,4.1.10,4.2.3
django 4.1     PYSEC-2023-222      3.2.23,4.1.13,4.2.7
django 4.1     PYSEC-2023-225      3.2.21,4.1.11,4.2.5
django 4.1     PYSEC-2023-226      3.2.22,4.1.12,4.2.6
django 4.1     GHSA-rrqc-c2jx-6jgv 4.2.16,5.0.9,5.1.1
```

我们可以使用 `pip-audit` 在 CI 环境中或作为 pre-commit 钩子，以确保我们的依赖项经常进行检查。

#### Safety

由 PyUp.io 提供的 `safety` 包是一个安全工具，它将已安装的依赖项与已知漏洞的全面数据库进行比对。它提供免费社区数据库和包含额外安全公告的商业数据库。

初始设置需要注册使用命令，该软件包还附带额外的专有功能。

```

# 安装 safety
pip install safety

# 检查已安装包中的已知安全问题
safety scan
```

在具有过时 Django 版本的环境中运行 `safety scan` 命令会产生以下输出：

```
检测到依赖项漏洞：
requirements.txt：
django==4.1 [发现 19 个漏洞，包括 1 个严重漏洞]
将 django==4.1 更新到 django==4.2.16 以修复 19 个漏洞，包括 1 个严重漏洞
没有已知漏洞的 django 版本：5.1.3, 5.1.2, 5.1.1, 5.0.9
了解更多：https://data.safetycli.com/p/pypi/django/eda/?from=4.1&to=4.2.16
```

#### 哈希校验模式以保障依赖项安全

Pip 的哈希校验模式允许我们验证我们安装的包是否被篡改。通过在我们的需求文件中包含哈希值，我们确保 pip 只会安装与这些哈希值完全匹配的包。这项安全措施通过验证每个包的完整性来保护免受供应链攻击和中间人攻击，确保您安装的内容与包维护者发布的完全一致。

在使用 pip 时，可以在 requirements.txt 中指定哈希值，`pip install`在安装前会验证它们。

以下是一个包含哈希值的需求示例：

```
django==4.1 --hash=sha256:031ccb717782f6af83a0063a1957686e87cb4581ea61b47b3e9addf60687989a
```

默认情况下，`uv`、`pipenv`和`pdm`等工具已启用哈希校验。`pip-tools`默认不执行此操作，但向 pip-compile 添加`--generate-hashes`选项会将包哈希添加到生成的 requirements.txt 文件中。

以下是使用`pip-tools`生成和使用哈希的方法：

*   **生成包含哈希的需求文件**：

```
pip install pip-tools
pip-compile --generate-hashes requirements.in
```

*   **requirements.txt 现在将包含哈希**：

```
requests==2.26.0 \
--hash=sha256:b8aa58f8cf793ffd8782d3d8cb19e66ef36f7aba4353eec859e74678b01b07a7 \
--hash=sha256:c6c942b9a55c844f8584d8ba1e481ba4735bfdb0293b76a77eb65f00c3fa77ae
```

*   **使用需求文件安装包**：

```
pip install -r requirements.txt
```

Pip 现在将检查每个下载的包的哈希值与提供的哈希值是否匹配，如果存在不匹配，将拒绝安装。

通过实施这些安全措施，我们显著降低了通过依赖项引入漏洞或恶意代码的风险。请记住，依赖项管理中的安全性是一个持续的过程，需要警觉性和定期维护。

## 结论

在本章中，我们探讨了 Python 依赖项管理的关键方面，强调了其在维护稳定、安全和可维护的项目中的重要性。我们看到了虚拟环境如何为我们的项目提供隔离空间，使我们能够为不同的应用程序维护不同的依赖项集。此外，使用像`pyenv`这样的工具，我们可以轻松地在不同版本之间切换，从而确保兼容性并减少冲突，这使得管理不同的 Python 版本变得无缝。

我们还探讨了确定构建的概念，强调了在实现一致和可靠的项目构建中版本锁定的重要性。通过锁定依赖项版本，我们确保每次运行项目时都使用相同的库集，从而最大限度地减少意外行为，简化调试和测试。版本限定符还允许我们定义依赖项的可接受版本范围，在稳定性和灵活性之间提供平衡。我们探讨了包括`pip-tools`、`pipenv`、`pdm`和`uv`在内的各种工具，每个工具都提供独特的功能来增强我们的依赖项管理流程。通过利用这些工具和技术，我们可以有效地管理依赖项，确保我们的项目保持健壮、安全且易于维护。

# 索引

## A

*   ABCs
    *   参见抽象基类（ABCs）
*   AbstractAsyncContextManager594
*   抽象基类（ABCs）
    *   abc.ABC 类 612
    *   abc.ABCMeta 类 612，613
    *   collections.abc 模块 634–643
    *   装饰器 614–624
    *   定义 611
    *   与协议*的对比 644
    *   场景 644
    *   解决方案 644
    *   子类化 624–634
*   AbstractContextManager593
*   AccessMixin256
*   Androguard37
*   Apache Spark100
*   参数传递模型 186–191
*   参数解包 188，189
*   ArrowExtensionArray 类 11
*   @asynccontextmanager596–598
*   AsyncExitStack603–605
*   异步生成器 394，395
*   异步编程
    *   async 和 await 关键字 506
    *   asyncio.run()508
    *   优点 507
    *   并发模式 519–523
    *   并发网络请求 508–510
    *   上下文切换 507
    *   上下文变量 517–519
    *   协程 507，508
    *   定义 505
    *   信号量 513，514
    *   错误处理 523–526
    *   事件循环和协作多任务 505，506
    *   I/O 密集型*与*CPU 密集型 506
    *   局限性 528
    *   锁 512，513
    *   条件 515，516
    *   事件 514，515
*   asyncio.create_task()510，511
*   异步迭代器
    *   异步代码 386
    *   协议 386–388
*   AsyncStreamIterator387
*   Attrgetter 函数 25，26
*   审计依赖项
    *   哈希校验模式 741，742
    *   pip-audit739，740
    *   安全性 740
*   AuthenticationError158
*   授权 253
*   __await__ 魔术方法 643

## B

*   BaseDeleteView 类 233
*   BaseDocumentStore 类 381
*   BaseDRLearner 类 618
*   BaseException143, 146
*   BaseItemExporter248
*   BaseLearner 抽象类 618
*   BaseRotatingHandler124
*   Beartype365
*   BinaryFeatureMixin 类 622
*   Bound_downloader 函数 450
*   BoundedSemaphore498
*   内置异常 142
    *   层次 144, 146
*   Bump2version694

## C

*   日历版本控制（CalVer）693
*   可调用对象 269, 270
*   捕获 BaseException147
*   原因属性 153
*   CalVer
    *   参见日历版本控制（CalVer）
*   ChainMap93–95
*   变更日志生成 690
*   checkout_commit 函数 596
*   CI/CD
    *   参见持续集成/持续部署（CI/CD）
*   类装饰器 350–353
*   分类器 681
*   类方法 213, 214
*   Clear()方法 77
*   CLI
    *   参见命令行界面（CLI）
*   Clone 方法 598
*   close()方法 398, 400, 401
*   闭包 192–193, 285
*   基于云的私有包注册表 681
*   cmp_to_key 函数 28, 30
*   协作 710
*   Collections.abc 模块
    *   协程 642, 643
    *   定义 634
    *   可迭代 639, 640
    *   迭代器 640, 641
    *   可变序列 635–639
*   命令行界面（CLI）7, 656
*   逗号分隔值（CSV）
    *   定义 572
    *   语法和嗅探器 578–581
    *   DictReader()和 DictWriter()类 573–578
    *   reader()和 writer()函数 572, 573
*   组合 253
*   列表推导式
    *   字典 71
    *   生成器 401–404
    *   列表 11–18
    *   集合 72, 73
*   全面测试 690, 696
*   CompressedState107
*   并发 439
*   并发模式
    *   扇出/扇入 520
    *   生产者-消费者 521, 522
    *   工作池 522, 523
*   条件执行 318, 319
*   条件过滤 11–13
*   Conn 方法 461
*   __contains__ 方法 272
*   Context 属性 153
*   contextlib.ExitStack()600–605
*   contextlib 模块 589
*   contextlib.suppress
    *   关闭 606, 607
    *   OSError 异常 606
    *   redirect_stdout607, 608
    *   用法 605
*   管理上下文 309–311
*   @contextmanager 装饰器 595, 596
*   管理上下文
    *   基类 592–598
    *   contextlib.suppress605–608
    *   装饰器 599–605
    *   dunder591, 592
    *   资源 589
    *   标准库 589–591
    *   用例
        *   补丁 609
        *   计时器 608
*   上下文切换 507
*   上下文变量
    *   创建和使用 517, 518
    *   默认值和令牌管理 519
    *   需求 517
    *   和任务层次结构 518, 519
    *   任务本地存储 517
*   持续集成/持续部署（CI/CD）
    *   优点 687, 688
    *   定义 687
    *   改进和最佳实践 690, 691
    *   GitHub 发布事件 688
    *   集成安全性 703
    *   工作流程 689
*   协作式多任务 505, 506
*   __copy__ 方法 276
*   复制列表 18–22
*   协程 507, 508, 515
*   Counter91–93
*   CountsDict96
*   CPU 密集型任务 473
*   CSV
    *   参见逗号分隔值（CSV）
*   自定义异常 148
*   自定义处理程序 128, 129
*   自定义迭代器 380
*   自定义列表
    *   可变序列 41–44
    *   要求 31, 32
    *   SQLAlchemy32–36
    *   UserList36–41
*   CustomUnpickler 类 552

## D

*   守护关键字 442, 443, 477
*   数据类
    *   定义 229
    *   字段 232
    *   冻结 231
    *   后初始化方法 232, 233
    *   原因 230
    *   __repr__ 方法 230
*   数据报处理器 124
*   数据序列化
    *   内置工具 531
    *   CSV572–581
    *   定义 531
    *   JSON532–545
    *   marshalling570
    *   pickle545–563
    *   shelve 模块 563–570
    *   XML581–587
*   数据共享 478–484
*   DataTypeSingleton 元类 338
*   死锁 460
*   调试 710
*   装饰类 299–302
*   装饰器
    *   @abstractmethod614–617
    *   带参数 293–296
    *   asyncio 支持 306–308
    *   类 302–306, 350–353
    *   类方法 617–620
    *   闭包 192
    *  上下文管理 309–311
    *  上下文管理器 599, 600
    *   函数 296
    *   嵌套 290–293
    *   只带可选参数 296–298
    *   实用 288–290
    *   属性方法 622–624
    *   require_permission295
    *   静态方法 620–622
    *   语法糖 286, 287
    *   用例
        *   缓存 311, 312
        *   条件执行 318, 319
        *   异常处理 320, 321
        *   记录 319, 320
        *   注册 313–316
        *   定时 312, 313
        *   验证 316–318
    *   包装函数 51
*   __deepcopy__ 方法 277
*   深拷贝 22
*   默认参数 191
*   DefaultDialect 类 241
*   Defaultdict86–88
*   默认值 519
*   委托 253
*   依赖管理 662
    *   挑战 707
    *   冲突 735–738
    *   定义 707
    *   确定性构建 709, 710
    *   锁定 712
    *   Python 版本 708, 709
    *   安全 738–742
    *   指定者 710, 711
    *   工具
        *   PDM724–728
        *   pip713–715
        *   pipenv719–724
        *   pip-tools715–719
        *   uv729–735
    *   虚拟环境 707, 708
*   依赖解析 713
*   部署 710
*   内置 dict 类 95, 96
*   DictConfig112, 114
*   字典
    *   访问值 68
    *   检查键 70
    *   推导式 71
    *   自定义类 95–101
    *   定义 65
    *   可哈希性 74
    *   初始化 68
    *   迭代 70
    *   键值对 68, 69
    *   合并 84
    *   方法 71
    *   命名空间 216, 217
    *   操作 79–81
    *   打包 82
    *   需求 108
    *   类型 103
    *   解包 82–84
    *   变体 86–95
    *   视图对象 80, 81
*   字典键 58, 60
*   Difference_update() 方法 78
*   并查集 76
*   Distutils649, 651
*   Django56, 86
*   docs 目录 678
*   Doctests699
*   DOM
    *   参见文档对象模型 (DOM)
*   文档对象模型 (DOM)582
*   Dropwhile 函数 422, 423
*   双下划线方法 591
    *   加法和减法操作 263, 264
    *   属性访问 273, 275
    *   可调用对象 269, 270
    *   转换为数字 267, 268
    *   复制对象 276, 278
    *   定义 261
    *   等于检查和比较 264–267
    *   功能 283
    *   可哈希性和哈希计算 270, 271
    *   __init__ 方法 261
    *   实例和子类 278–282
    *   长度计算 268, 269
    *   成员检查和项目访问 272, 273
    *   缺失键 276
    *   对象行为 282
    *   设置属性 275, 276
    *   str 和 repr261–263

## E

*   EAFP
    *   简单请求宽恕比请求许可更容易（EAFP）
*   简单请求宽恕比请求许可更容易（EAFP）182
*   Egg 文件 648
*   Else 块 150, 151
*   空列表
    *   索引 2, 3
    *   语法 1
*   EmptyQuerySet 类 339
*   Enum340–347
*   使用 tox 进行环境测试 699–701
*   环境变量 691
*   错误处理
    *   asyncio.CancelledError525, 526
    *   最佳实践 526
    *   异常 524, 525
    *   try/except 块 523, 524
*   event_compare 函数 30
*   事件循环 505, 506
*   多个 except 块 149
*   带有异常元组的 except 块 149
*   捕获异常 147
*   异常
    *   基类和层次 143–146
    *   链接 152–155
    *   自定义类 161–168
    *   处理 146–152, 159–161, 320, 321
    *   继承 147
    *   多进程 161
    *   在 Python 中 141, 142
    *   raise155–158
    *   重新抛出 147
    *   sys 模块 178–182
    *   在任务中 524, 525
    *   线程 158
    *   跟踪 141–143, 169–178
    *   用法 144
    *   零成本 182, 183

## F

*   FastAPI517
*   FileConfig114, 115
*   FileHandler123
*   文件处理 589
*   FileNotFoundError142
*   Filterfalse 函数 423, 424
*   过滤器 131–133
*   Finally 块 151, 152
*   findCaller 方法 171
*   先进先出（FIFO）482
*   Flit653–656
*   flit 安装命令 653
*   flit 发布命令 653
*   格式化程序 121–123
*   Fromkeys() 方法 80
*   Frozenset85, 86
*   函数体 362, 363
*   函数内省
    *   注释 197
    *   属性和文档字符串 197
    *   签名 196, 197
*   Functools 模块
    *   cached_property204, 206
    *   lru_cache202, 204
    *   部分函数 198–201
    *   partialmethod201
    *   reduce 函数 207, 208
    *   singledispatch208, 210
    *   @singledispatchmethod210, 212
    *   total_ordering206, 207
*   Functools.wraps287, 288
*   函数包装器装饰器 306, 308

## G

*   GeneratorExit146
*   生成器
    *   异步 394, 395
    *   生成器表达式 401–404
    *   与迭代器的比较 388–390
    *   方法 396–401
    *   yield 关键字 390, 391
    *   yield from 关键字 391–394
*   __getattr__ 方法 227, 229, 274
*   __getattribute__ 方法 227, 228, 273
*   get_format 函数 60
*   __getitem__ 方法 272
*   getLogger121
*   __getstate__() 方法 560
*   Getter 方法 217
*   GIL
    *   参见全局解释器锁（GIL）
*   全局解释器锁（GIL）439–441, 472, 473, 502, 505
*   greet() 函数 83

## H

*   处理器流程 138
*   处理器 123–129
*   哈希性 270, 271
    *   冲突 74, 75
    *   概念 73
    *   自定义对象 75
    *   字典 74
    *   对象 73
    *   集合 74
*   哈希计算 270, 271
*   网格 662–665
*   网格发布命令 663
*   辅助函数 672
*   高阶函数
    *   过滤器 195, 196
    *   映射 194, 195
*   HolidayCalendarMetaClass335
*   HTTP 异常 165
*   HTTP 处理器 124
*   HTTP 内部服务器错误异常 156

## I

*   幂等性 691
*   忽略值 54, 55
*   不可变性 48, 49, 63
*   IndexError142
*   继承 105
    *   行为 332–334
    *   类 258
    *   复杂性 253
    *   定义 233
    *   MRO246, 248
    *   内置对象 252
    *   Python 中的继承 233–246
    *   内置 super248–251
*   __init__.py 文件
    *   最佳实践 674, 675
    *   示例 674
    *   目的
        *   清晰性和明确性 673
        *   隐式命名空间包和 673
        *   命名空间管理和定义 672
        *   包初始化和设置 671
        *   包特定功能 673
    *   结构 673
*   内部理解 18
*   inspect.signature()函数 196
*   __instancecheck__ 方法 278, 280, 331
*   InstanceCheckMeta 类 339
*   集成测试 698
*   内部模块 672
*   进程间通信 (IPC)472, 478–484
*   Intersection_update()方法 78
*   IPC
    *   参见进程间通信 (IPC)
*   isdisjoint()方法 76
*   isinstance()函数 278, 624
*   隔离 473
*   issubclass()函数 280, 624
*   Itemgetter 函数 26, 27
*   iter()函数 382, 385, 386
*   __iter__()方法 382
*   迭代 379
    *   优点 379
    *   概念 379
    *   指南 404, 405
        *   参见迭代器
*   迭代器
    *   异步 386–388
    *   iter()函数 382, 385, 386
    *   __iter___()魔术方法 382
    *   next()函数 383, 385
    *   __next__()魔术方法 383, 385
    *   协议 380–382
*   Itertools
    *   累加 417–419
    *   批处理函数 419
    *   链接函数 420, 421
    *   组合 415, 416
    *   压缩函数 421, 422
    *   计数 407, 408
    *   循环 408, 409
    *   dropwhile 函数 422, 423
    *   filterfalse 函数 423, 424
    *   groupby425, 426
    *   islice426, 427
    *   pairwise427, 428
    *   排列 414, 415
    *   乘积 412, 413
    *   重复 410–412
    *   starmap428–430

## J

*   JavaScript 对象表示法 (JSON)
    *   定义 532
    *   JSONDecoder 类 543–545
    *   json.dumps()532–535, 539
    *   JSONEncoder 类 540–543
    *   json.loads()536–539
*   Job 装饰器 305
*   JobIdLoggerAdapter134
*   JSON
    *   参见 JavaScript 对象表示法 (JSON)

## K

*   KeepAliveThread 类 453, 455
*   KeyboardInterrupt146
*   KeyError142
*   关键字参数 186
*   **kwargs 语法 82, 84

## L

*   Lambda 函数 24
*   LBYL
    *   参见“先检查后执行”（LBYL）
*   最少使用（LRU）202
*   列表
    *   生成式 11–18
    *   复制 18–22
    *   自定义类 31–44
    *   空列表
        *   参见“空列表”
    *   性能关键应用 44
    *   切片 3–11
    *   排序 22–31
    *   与元组 49, 50 的比较
*   锁 458, 459, 497, 512, 513
*   LocsEncoder 类 541
*   LocustBenchmark 类 616
*   Log_context 函数 311
*   LoggerAdapter133–135
*   Logger flow137
*   LoggerMessageFilter132
*   Logger propagation138
*   Loggers120, 121
*   Logging319, 320
    *   组件 139, 140
    *   配置 111–115
    *   定义 111
    *   流程 137–138
    *   级别 115–119
    *   库 139
    *   传播 135, 137
*   Logging.basicConfig111, 112
*   Logging.error 与 logging.exception119
*   Logging.Logger 类 120
*   LogRecord130, 131
*   日志轮转 126–128
*   先检查后执行（LBYL）182
*   循环
    *   解包 53, 54
*   LRU
    *   参见“最少使用（LRU）”

## M

*   map() 函数 486
*   Marshal 模块 570
*   MemoryHandler124
*   MessageDecoder 类 544
*   消息传递
    *   通过管道 481, 482
    *   队列 482, 483
*   元类
    *   替代方案 347–353
    *   创建过程 323, 324
    *   自定义 329–331
    *   定义 327
    *   继承行为 332–334
    *   方法传播 331, 332
    *   方法 328, 329
    *   解析 333
    *   Python 中的类型
        *   单参数 324
        *   三参数 325–327
    *   使用模式
        *   枚举 340–347
        *   实例创建 337, 338
        *   实例特性 338, 339
        *   注册 334–336
        *   验证/强制 336, 337
*   元方法 328, 329
*   元编程 323
*   Methodcaller 函数 27, 28
*   方法解析顺序（MRO）246, 248, 323
*   混合 253–258
*   MRO
    *   参见“方法解析顺序（MRO）”
*   多核处理器 473
*   多维列表 16, 18
*   多级继承 237–246
*   多重异常块 147
*   多重继承 233–237, 625
    *   super()250, 251
*   多重锁获取 460
*   多进程 527
    *   检查进程信息 478
    *   自定义进程 476, 477
    *   守护进程 477
    *   定义 471
    *   GIL472, 473
    *   IPC 和数据共享 478–484
    *   join()475, 476
    *   Process 类 474, 475
    *   进程与线程 471, 472
    *   start() 方法 475
    *   使用 473, 474
*   多线程 437, 527
    *   挑战 469
    *   I/O 密集型任务 471
        *   参见“线程”
*   可变映射 96, 97, 99
*   可变序列 41–44
*   可变集合 101, 102
*   Mypy356
*   MySQLDialect244, 246

## N

*   Namedtuple60–63
*   NameError142
*   Name mangling221–224
*   Namespace dictionary216, 217
*   Nebuly366, 367
*   Nested comprehensions14, 15
*   Nested functions192–193, 285
*   Nested lock acquisition460
*   Nested loops16
*   Nesting decorators290–293
*   next() function383, 385
*   NitpickFileIgnorer class131
*   Nonlocal keyword192, 193
*   NoPublicConstructor metaclass337
*   NTEventLogHandler124
*   NullHandler123

## O

*   Object-oriented programming258
*   OpenMMLab mmrazor38–41
*   Optional dependencies
    *   bloated installations683
    *   defined682
    *   dependency conflicts683
    *   features682
    *   installing packages with extras685, 686
    *   pyproject.toml683, 684
    *   unnecessary overhead683
*   OrderedDict89–91
*   OrderedSet102
*   OrderingList32, 35
*   os.walk function54
*   Outer comprehension17
*   Outer function296
*   OverflowBarier281
*   Override class600

## P

*   打包
    *   最佳实践
        *   CI/CD687–691
        *   代码组织、清晰度和可维护性 675–678
        *   `__init__.py` 文件 671–675
        *   可选依赖项 682–687
        *   私有 Python 包 678–682
        *   测试 696–702
        *   版本管理 691–695
    *   目录结构 675
    *   历史 648–651
    *   PyPI647
    *   安全性 702–705
    *   工具 651–671
*   并行计算 473
*   并行性 439
*   按值赋值 186, 188
*   按对象引用赋值 19, 186
*   传递不可变对象 187
*   传递可变对象 187
*   PEP 487347–350, 353
*   PermissionRequiredMixin256
*   排列 414, 415
*   持久性 531
    *   参见数据序列化
*   可序列化性 554–556
*   Pickle 模块 556
    *   定义 545
    *   函数
        *   loads()547–550
        *   pickle.dumps546
    *   与 JSON 的比较
        *   人类可读性 561
        *   互操作性 561
        *   性能 562, 563
        *   安全性 562
        *   类型支持 562
    *   Pickler 和 Unpickler 类 550–554
    *   安全问题 545, 546
        *   参见序列化
*   序列化 545, 550
    *   类限制 556, 557
    *   构造函数行为 558, 559
    *   函数限制 559
    *   有状态对象 560, 561
*   pip-compile715
*   pipdeptree 库 735
*   pip-sync715
*   Poetry656–662
*   Pop 方法 77
*   Popitem() 方法 79
*   位置参数 185, 186
*   实用装饰器 288–290
*   带前缀的日志适配器 133
*   预发布检查 690
*   print_exc() 函数 174
*   私有属性 220, 221
*   私有 Python 包
    *   托管选项 679–681
    *   目的 678, 679
    *   pyproject.toml681, 682
*   私有仓库 679, 704
*   进程与线程 471, 472
*   ProcessPoolExecutor161, 488, 489
*   进程池
    *   apply_async()486
    *   concurrent.futures.ProcessPoolExecutor487, 489
    *   定义 484
    *   处理结果和异常 489
    *   map_async()486
    *   multiprocessing.Pool 类 485, 486
*   ProgressAuto 类型 631
*   传播 135, 137
*   属性 217, 218, 220
*   基于属性的测试 699
*   协议 357–359
*   Pydantic 模型 367–372
*   pyenv 命令 709
*   PyPA
    *   参见 Python 打包权威机构 (PyPA)
*   PyPI
    *   参见 Python 包索引 (PyPI)
*   pyproject.toml 文件 650–652, 657, 681–684, 727
*   Python 包索引 (PyPI)647
*   Python 打包权威机构 (PyPA)710, 739

## Q

*   QueueHandler124

## R

*   Ratio_resolve 函数 358
*   递归 190, 191
*   register() 方法 626–631
*   可重现性 710
*   请求上下文参数 361
*   丰富的可渲染协议 634
*   RLock460, 461, 497
*   回滚策略 690
*   RotatingFileHandler126, 127
*   运行时类型检查 364–366

## S

*   密码管理 691
*   安全
    *   使用安全审计依赖 702，703
    *   最佳实践 703，704
    *   扫描 690
    *   漏洞 704，705
*   自托管 PyPI 服务器 680
*   语义发布 694
*   语义版本控制 (SemVer)690，692，693
*   信号量 462，463，498，513，514
*   send() 方法 396–398
*   SerializationError281
*   Setdefault() 方法 79
*   __setitem__ 方法 272
*   集合
    *   特征 67
    *   生成器 72，73
    *   自定义类 101，102
    *   定义 65
    *   可哈希性 74
    *   操作 76–78
    *   在 Python 中
        *   添加和删除元素 66
        *   检查成员资格 66
        *   初始化 65
        *   操作 67
    *   要求 109
    *   理论 65
    *   类型 103
    *   变体 85，86
*   __setstate__() 方法 560，561
*   setup.cfg 方法 651
*   setup.py 方法 651
*   Setuptools651，652
*   浅拷贝 19–21
*   共享内存
    *   隔离效应 479
    *   multiprocessing.Value 和 multiprocessing.Array479–481
*   共享对象 483，484
*   共享状态 *与* 消息传递 502
*   Shelve 模块
    *   定义 563
    *   功能 563，564
    *   方法 564
    *   对象方法 565–569
    *   与 pickle 的比较
        *   优点 569，570
        *   缺点 570
*   简单邮件传输协议 (SMTP)124
*   单个 except 块 148，149
*   切片
    *   定义 3
    *   定义 5
    *   动态切片
        *   IPython7，9
        *   scikit-learn5，7
    *   完整切片
        *   Pandas9，11
    *   符号 3
    *   Python 文档 3
    *   序列 4
*   带槽的类 224–226
*   SMTPHandler124，125
*   SocketHandler124
*   排序
    *   注释 23
    *   定义 22
    *   键函数 24
    *   lambda 表达式 24–30
    *   稳定性 30，31
    *   元组 57
*   排序键 56，57
*   源分布 (sdist)652
*   SQLAlchemy32–36，237
*   SQLAlchemy ORM372
*   sqlite3 模块 590
*   SQLite 数据库连接管理 590
*   SQLModel372–375
*   src 布局 676，677
*   Starlette517
*   Starmap428–430
*   启动方法 215，216
    *   代码设置 495，496
    *   定义 491
    *   fork492
    *   forkserver492，493
    *   平台依赖 493，494
    *   spawn491
*   静态安全分析 703
*   静态类型检查 360–364
*   StopIteration 异常 381，383，384，640
*   StreamHandler125，126
*   Strip 方法 27
*   结构子类型 357
*   __subclasscheck__ 方法 280，281
*   __subclasshook__() 方法 632–634
*   子集 76
*   超集 76
*   供应链攻击 739
*   Suppress_context 属性 154
*   Suppress_logs 函数 133
*   对称差集() 方法 76
*   对称差集更新() 方法 78
*   同步
    *   屏障 500
    *   条件 499
    *  上下文管理器 501
    *   事件 498
    *   锁和 RLocks497
    *   multiprocessing496，497
    *   原语 512–516
    *   信号量 498
    *   共享锁 501
    *   共享状态 *与* 消息传递 502
    *   工具 496
*   sys.excepthook180，182
*   sys.exc_info()178，180
*   SysLogHandler124
*   SystemExit146

## T

*   takewhile430, 431
    *   tee432, 433
    *   zip_longest433–435
*   任务取消 511, 512, 525
*   任务层次 518, 519
*   TensorFlow55
*   TestPyPI647
*   测试目录 677
*   ThreadPoolExecutor159–161, 447–451
*   线程池 590
*   线程 158
    *   概念 437
    *   条件等待 466–469
    *   创建 437–439
    *   自定义类 453–455
    *   守护线程 442, 443
    *   死锁 460
    *   事件信号 463–466
    *   异常处理 451–453
    *   影响 439–441
    *   本地数据 443–445
    *   锁 458, 459
    *   池和执行器 490
    *   进程 *与*.471, 472
    *   竞态条件 456, 457
    *   RLock460, 461
    *   安全性 456–457
    *   信号量 462, 463
    *   Timer 类 445, 447
*   ThreadSafeDatabaseMetadata445
*   线程安全 590
*   throw()方法 398, 400
*   定时文件处理器 126–128
*   定时轮转文件处理器 127, 128
*   令牌化 92
*   令牌管理 519
*   traceback.extract_stack169
*   traceback.format_exc174, 175
*   traceback.format_exception_only 函数 175–178
*   traceback.format_stack169
*   traceback.print_exc171, 174
*   traceback.print_stack169–171
*   追踪回溯 141–143, 169–178
*   Transformers92
*   传递依赖 710
*   try 块 146–152
*   Try/except 块 523, 524
*   元组
    *   比较和排序 55–58
    *   字典键 58, 60
    *   enumerate 函数 47
    *   不可变性 48, 49
    *   初始化 47, 48
    *   *与* 列表 49, 50
    *   namedtuple60–63
    *   打包 50, 51
    *   解包 52–55
*   元组解包 13, 14
*   Twine667–671
*   类型检查 355
    *   运行时 364–366
    *   静态 360–364
*   TypedDict104–107
*   TypeError142
*   类型变量 (typevars)359, 360
*   类型提示
    *   注释 355, 377
    *   字典 103
    *   提示 355
    *   库 367–375
    *   集合 103
    *   错误查找 355
    *   模板 376, 377
    *   变量 356–360
        *   参见也参见类型检查
*   typing.NamedTuple61, 63
*   拉丁化攻击 738

## U

*   单元测试 697
*   反序列化 545
*   Update()方法 77, 80
*   urllib3361–364
*   UserDict100, 101
*   UserList44
    *   Androguard37
    *   定义 36
    *   示例 37
    *   OpenMMLab mmrazor38–41
*   工具函数 215

## V

*   Validate_model 函数 369
*   ValueError142
*   可变长度赋值 52, 53
*   版本检查 55, 56
*   版本管理 690
    *   替代版本控制方案 693
    *   优点 691, 692
    *   增量场景 693
    *   定义 691
    *   SemVer692, 693
    *   工具 694, 695
*   VersionTransformation 类 267
*   视图对象 80, 81
*   虚拟环境 657, 703, 707, 708

## W

*   WatchedFileHandler124
*   Wheel distribution652
*   Wheel format649, 650
*   Worker functions489
*   Worker pool522, 523
*   Wrapper function296

## X

*   XML
    *   xml.dom582
    *   xml.etree.ElementTree (etree)581–587
    *   xml.sax582
*   XML external entity (XXE)582
*   XXE
    *   SeeXML external entity (XXE)

## Y

*   yank command669
*   Yield keyword390, 391
*   Yield from keyword391–394

## Z

*   Zero-cost exceptions182, 183
*   ZeroDivisionError142
*   Zero versioning (ZeroVer)693
