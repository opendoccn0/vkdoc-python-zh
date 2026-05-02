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
