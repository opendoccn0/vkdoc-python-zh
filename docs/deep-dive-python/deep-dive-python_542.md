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
