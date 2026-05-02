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
