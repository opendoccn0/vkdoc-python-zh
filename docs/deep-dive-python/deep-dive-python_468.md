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
