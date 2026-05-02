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
