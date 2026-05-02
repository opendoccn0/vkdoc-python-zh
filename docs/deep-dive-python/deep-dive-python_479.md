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
