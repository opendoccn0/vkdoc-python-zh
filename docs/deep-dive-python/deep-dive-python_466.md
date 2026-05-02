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
