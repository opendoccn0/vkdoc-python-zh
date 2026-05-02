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
