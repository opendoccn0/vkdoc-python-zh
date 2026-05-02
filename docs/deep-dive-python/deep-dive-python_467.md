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
