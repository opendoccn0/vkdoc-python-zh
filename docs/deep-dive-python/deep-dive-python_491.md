# 安装文档依赖项（使用'docs'额外功能）
pip install mypackage[docs]
```

当我们安装带有额外功能的包时，`pip`将解析并安装核心依赖以及为所选额外功能指定的依赖。

以下是具有多个额外功能定义的 Flask 框架的`pyproject.toml`文件：

```
[project]
name = "Flask"
version = "3.2.0.dev"
description = "一个用于构建复杂 Web 应用的简单框架。"
readme = "README.md"
license = {file = "LICENSE.txt"}
maintainers = [{name = "Pallets", email = "contact@palletsprojects.com"}]
classifiers = [
"Development Status :: 5 - Production/Stable",
"Environment :: Web Environment",
"Framework :: Flask",
...
]
requires-python = ">=3.9"
dependencies = [
"Werkzeug>=3.1",
"Jinja2>=3.1.2",
"itsdangerous>=2.2",
"click>=8.1.3",
"blinker>=1.9",
"importlib-metadata>=3.6; python_version =3.2"],
dotenv = ["python-dotenv"]
[project.scripts]
flask = "flask.cli:main"
[build-system]
requires = ["flit_core<4"]
build-backend = "flit_core.buildapi"
...
```

从`pyproject.toml`文件中可以看到，Flask 带有`async`和`dotenv`作为额外功能。

通过有效地使用可选依赖和额外功能，我们可以创建更用户友好、高效且易于维护的 Python 包，以满足更广泛的用例和用户需求。

### 使用 CI/CD 自动化包部署

自动化 Python 包的部署过程对于高效的软件开发和发布管理至关重要。持续集成（CI）和持续部署（CD）管道简化了从代码提交到包发布的旅程，确保了一致性，减少了人工错误，并加速了新功能和更新的交付。

为 Python 包实施 CI/CD 提供了许多好处：

*   *提高效率和速度*：自动化显著减少了在测试、构建和发布包中涉及的手动工作量。这加快了发布周期，允许更频繁的更新和更快地将新功能和错误修复提供给用户。

*   *提高一致性和可靠性*：自动管道确保每个包发布都遵循预定义的相同步骤，最大限度地减少了人为错误和不一致性。这导致更可靠和可预测的发布。

*   *早期发现问题*：CI 管道在代码更改时自动运行测试。这允许早期发现错误和集成问题，防止问题进一步传播到开发生命周期中。

*   *提高代码质量*：通过在 CI 管道中自动运行 linters、代码格式化和静态分析工具，我们可以强制执行代码质量标准并保持一致的代码库。

*   *加快反馈循环*：自动测试和部署为开发人员提供了关于其更改影响的快速反馈。这种快速反馈循环对于迭代开发和持续改进至关重要。

*   *简化回滚*：如果新版本存在问题，自动部署系统通常可以方便地快速回滚到先前版本，最小化停机时间和对用户的影响。

*   *降低风险*：自动化减少了与手动部署相关的风险，如配置错误、遗漏步骤或不一致的环境。

### 示例：GitHub Action 工作流程用于 PyPI 发布

以下是用于自动 PyPI 发布的 GitHub action 工作流程。该管道在触发存储库的 GitHub 发布事件时启动：

```
name: 发布到 PyPI # 工作流程名称
on: # 工作流程触发的条件
release: # 触发 GitHub 发布事件
types: [created] # 仅在创建新发布时触发
jobs: # 定义要执行的工作
deploy: # 工作名称：deploy
runs-on: ubuntu-latest # 在 Ubuntu 最新运行器上运行工作
steps: # 工作中的步骤
- uses: actions/checkout@v2 # 步骤：检出代码
