# 不建议手动编辑。
[metadata]
groups = ["default"]
strategy = ["inherit_metadata"]
lock_version = "4.5.0"
content_hash = "sha256:18ae299931cbf788151c0ca0553315b61b22f5a01443a26471fe89e196127a7c"
[[metadata.targets]]
requires_python = "==3.11.*"
[[package]]
name = "certifi"
version = "2024.8.30"
requires_python = ">=3.6"
summary = "提供 Mozilla 的 CA Bundle 的 Python 包。"
groups = ["default"]
files = [
{file = "certifi-2024.8.30-py3-none-any.whl", hash = "sha256:922820b53db7a7257ffbda3f597266d435245903d80737e34f8a45ff3e3230d8"},
{file = "certifi-2024.8.30.tar.gz", hash = "sha256:bec941d2aa8195e248a60b31ff9f0558284cf01a52591ceda73ea9afffd69fd9"},
]
...
[[package]]
name = "requests"
version = "2.32.3"
requires_python = ">=3.8"
summary = "面向人类的 Python HTTP 库。"
groups = ["default"]
dependencies = [
"certifi>=2017.4.17",
"charset-normalizer=2",
"idna=2.5",
"urllib3=1.21.1",
]
files = [
{file = "requests-2.32.3-py3-none-any.whl", hash = "sha256:70761cfe03c773ceb22aa2f671b4757976145175cdfca038c02654d061d6dcc6"},
{file = "requests-2.32.3.tar.gz", hash = "sha256:55365417734eb18255590a9ff9eb97e9e1da868d4ccd6402399eaf68af20a760"},
]
[[package]]
name = "urllib3"
version = "2.2.3"
requires_python = ">=3.8"
summary = "具有线程安全连接池、文件上传等功能的 HTTP 库。"
groups = ["default"]
files = [
{file = "urllib3-2.2.3-py3-none-any.whl", hash = "sha256:ca899ca043dcb1bafa3e262d73aa25c465bfb49e0bd9dd5d59f1d0acba2f8fac"},
{file = "urllib3-2.2.3.tar.gz", hash = "sha256:e7d814a81dad81e6caf2ec9fdedb284ecc9c73076b62654547cc64ccdcae26e9"},
]
```



```
version = 1
requires-python = ">=3.11"
[[package]]
name = "certifi"
version = "2024.8.30"
source = { registry = "https://pypi.org/simple" }
sdist = { url = "https://files.pythonhosted.org/packages/b0/ee/9b19140fe824b367c04c5e1b369942dd754c4c5462d5674002f75c4dedc1/certifi-2024.8.30.tar.gz", hash = "sha256:bec941d2aa8195e248a60b31ff9f0558284cf01a52591ceda73ea9afffd69fd9", size = 168507 }
wheels = [
{ url = "https://files.pythonhosted.org/packages/12/90/3c9ff0512038035f59d279fddeb79f5f1eccd8859f06d6163c58798b9487/certifi-2024.8.30-py3-none-any.whl", hash = "sha256:922820b53db7a7257ffbda3f597266d435245903d80737e34f8a45ff3e3230d8", size = 167321 },
]
...
[[package]]
name = "idna"
version = "3.10"
source = { registry = "https://pypi.org/simple" }
sdist = { url = "https://files.pythonhosted.org/packages/f1/70/7703c29685631f5a7590aa73f1f1d3fa9a380e654b86af429e0934a32f7d/idna-3.10.tar.gz", hash = "sha256:12f65c9b470abda6dc35cf8e63cc574b1c52b11df2c86030af0ac09b01b13ea9", size = 190490 }
wheels = [
{ url = "https://files.pythonhosted.org/packages/76/c6/c88e154df9c4e1a2a66ccf0005a88dfb2650c1dffb6f5ce603dfbd452ce3/idna-3.10-py3-none-any.whl", hash = "sha256:946d195a0d259cbba61165e88e65941f16e9b36ea6ddb97f00452bae8b1287d3", size = 70442 },
]
[[package]]
name = "requests"
version = "2.32.3"
source = { registry = "https://pypi.org/simple" }
dependencies = [
{ name = "certifi" },
{ name = "charset-normalizer" },
{ name = "idna" },
{ name = "urllib3" },
]
sdist = { url = "https://files.pythonhosted.org/packages/63/70/2bf7780ad2d390a8d301ad0b550f1581eadbd9a20f896afe06353c2a2913/requests-2.32.3.tar.gz", hash = "sha256:55365417734eb18255590a9ff9eb97e9e1da868d4ccd6402399eaf68af20a760", size = 131218 }
wheels = [
{ url = "https://files.pythonhosted.org/packages/f9/9b/335f9764261e915ed497fcdeb11df5dfd6f7bf257d4a6a2a686d80da4d54/requests-2.32.3-py3-none-any.whl", hash = "sha256:70761cfe03c773ceb22aa2f671b4757976145175cdfca038c02654d061d6dcc6", size = 64928 },
]
[[package]]
name = "urllib3"
version = "2.2.3"
source = { registry = "https://pypi.org/simple" }
sdist = { url = "https://files.pythonhosted.org/packages/ed/63/22ba4ebfe7430b76388e7cd448d5478814d3032121827c12a2cc287e2260/urllib3-2.2.3.tar.gz", hash = "sha256:e7d814a81dad81e6caf2ec9fdedb284ecc9c73076b62654547cc64ccdcae26e9", size = 300677 }
wheels = [
{ url = "https://files.pythonhosted.org/packages/ce/d9/5f4c13cecde62396b0d3fe530a50ccea91e7dfc1ccf0e09c228841bb5ba8/urllib3-2.2.3-py3-none-any.whl", hash = "sha256:ca899ca043dcb1bafa3e262d73aa25c465bfb49e0bd9dd5d59f1d0acba2f8fac", size = 126338 },
]
[[package]]
name = "uv-demo"
version = "0.1.0"
source = { virtual = "." }
dependencies = [
{ name = "requests" },
]
[package.metadata]
requires-dist = [{ name = "requests", specifier = ">=2.32.3" }]
```
它也可以使用以下命令作为`pip-tools`的替代品：

*   `uv pip compile`：将需求编译到锁文件中。

*   `uv pip sync`：将环境与锁文件同步。

来自*Jurigged*的工作流程文件展示了在 CI 环境中使用`uv`的方法：

```
name: Python 包
on:
push:
branches: [ master ]
pull_request:
branches: [ master ]
jobs:
lint:
runs-on: ubuntu-latest
strategy:
matrix:
python-version: ['3.12']
steps:
- name: 检出代码
uses: actions/checkout@v3
- name: 设置 uv
uses: hynek/setup-cached-uv@v2
with:
cache-dependency-path: uv.lock
- name: 锁定 Python 版本
run: uv python pin ${{ matrix.python-version }}
- name: 代码检查
run: uvx ruff check
- name: 检查格式
run: uvx ruff format --check
test:
runs-on: ubuntu-latest
strategy:
matrix:
settings:
- python: '3.9'
coverage: false
- python: '3.10'
coverage: false
- python: '3.11'
coverage: false
- python: '3.12'
coverage: true
steps:
- name: 检出代码
uses: actions/checkout@v3
- name: 设置 uv
uses: hynek/setup-cached-uv@v2
with:
cache-dependency-path: uv.lock
- name: 锁定 Python 版本
run: uv python pin ${{ matrix.settings.python }}
- name: 同步依赖项
run: uv sync --all-extras
- name: 使用 pytest 测试
if: ${{ !matrix.settings.coverage }}
run: uv run pytest tests/
- name: 使用 pytest 和覆盖率测试
if: ${{ matrix.settings.coverage }}
run: uv run pytest --cov=src --cov-report term-missing tests/
- name: 验证覆盖率
if: ${{ matrix.settings.coverage }}
run: uv run coverage report | tail -1 | egrep "TOTAL +[0-9]+ +0 +100%"
```
在文件中

*   `uv python pin <version>`：为环境设置特定的 Python 版本

*   `uvx ruff check`：使用 Ruff 进行代码检查（`uv run ruff check`的缩写）

*   `uvx ruff format`：使用 Ruff 检查代码格式

*   `uv sync --all-extras`：安装所有依赖项，包括来自锁文件的可选额外依赖项

*   `uv run pytest`：在 uv 环境中执行 pytest

*   `uv run coverage`：在 uv 环境中运行覆盖率命令

虽然像 Pipenv 和 pip-tools 这样的工具很好地完成了它们的目的，但`uv`为 Python 项目管理提供了一个有吸引力的替代方案。它在包安装和依赖项解析方面的显著性能改进，以及直观的命令接口，使其在构建时间重要的项目中非常有价值。
```



## 依赖冲突

当不同的包需要同一依赖的不同版本时，就会发生依赖冲突。这些冲突可能导致我们的项目出现问题，引发错误和意外行为。

要深入了解依赖问题，我们可以利用 `pipdeptree` 库。这是一个帮助我们可视化项目依赖树的工具。它提供了所有依赖及其版本的清晰概述，使得识别和解决冲突变得更加容易。

`pipdeptree` 的*主要功能*：

1.  以树形格式显示依赖项

2.  突出显示冲突依赖项

3.  可以生成 JSON 格式的输出以供进一步处理

4.  可以使用 Graphviz 将依赖项可视化为真实图表

以下是使用 pipdeptree 的方法：

```
# 安装 pipdeptree
pip install pipdeptree
# 显示依赖树
pipdeptree
# 仅显示冲突依赖项
pipdeptree --warn silence
# 生成 JSON 输出
pipdeptree --json-tree
```

以下要求在安装时可能会生成冲突：

```
flask==3.0.3
jinja2==2.11.3
```

`pip` 成功安装了这两个包，并警告依赖项存在冲突。

可以使用 `pip check` 命令来检测依赖冲突，它会产生以下输出 `flask 3.0.3 需要 Jinja2>=3.1.2，但你安装的是 jinja2 2.11.3`。

在相同的环境中运行 `pipdeptree` 会生成以下输出，它更为详细：

```
Warning!!! 可能存在冲突的依赖项：
* Flask==3.0.3
- Jinja2 [所需版本：>=3.1.2，已安装版本：2.11.3]

Flask==3.0.3
├── blinker [所需版本：>=1.6.2，已安装版本：1.8.2]
├── click [所需版本：>=8.1.3，已安装版本：8.1.7]
│   └── colorama [所需版本：任何，已安装版本：0.4.6]
├── itsdangerous [所需版本：>=2.1.2，已安装版本：2.2.0]
├── Jinja2 [所需版本：>=3.1.2，已安装版本：2.11.3]
│   └── MarkupSafe [所需版本：>=0.23，已安装版本：3.0.2]
└── Werkzeug [所需版本：>=3.0.0，已安装版本：3.1.1]
└── MarkupSafe [所需版本：>=2.1.1，已安装版本：3.0.2]
pipdeptree==2.23.4
├── packaging [所需版本：>=24.1，已安装版本：24.1]
└── pip [所需版本：>=24.2，已安装版本：24.3.1]
setuptools==65.5.0
```

Pipenv 也提供了一条命令来检测冲突。运行 `pipenv graph --json` 会生成以下输出：

```
[
{
"package": {
"key": "flask",
"package_name": "Flask",
"installed_version": "3.0.3"
},
"dependencies": [
{
"key": "blinker",
"package_name": "blinker",
"installed_version": "1.8.2",
"required_version": ">=1.6.2"
},
{
"key": "click",
"package_name": "click",
"installed_version": "8.1.7",
"required_version": ">=8.1.3"
},
{
"key": "itsdangerous",
"package_name": "itsdangerous",
"installed_version": "2.2.0",
"required_version": ">=2.1.2"
},
{
"key": "jinja2",
"package_name": "Jinja2",
"installed_version": "2.11.3",
"required_version": ">=3.1.2"
},
{
"key": "werkzeug",
"package_name": "Werkzeug",
"installed_version": "3.1.1",
"required_version": ">=3.0.0"
}
]
},
...
]
```

通过使用 `pipdeptree`、`pip check` 等工具，我们可以更容易地识别和解决依赖冲突，确保我们的项目保持稳定和可预测。

## 依赖管理中的安全性

在管理依赖时，安全性应始终放在首位。恶意行为者经常针对包生态系统，Python 的流行使其成为一个有吸引力的目标。让我们探讨一些关键的安全问题以及如何减轻它们。

### 拼写欺骗攻击

拼写欺骗是一种攻击方式，恶意行为者发布与流行包非常相似的包，希望开发者由于拼写错误而意外安装它们，例如：

*   `requests`（合法）与 `reqeusts`（潜在的拼写欺骗）

*   `beautifulsoup`（合法）与 `beautifulsoup4`（合法）与 `beautifulsoup5`（潜在的拼写欺骗）

为了防止拼写欺骗：

1.  在安装前仔细检查包名。

2.  使用要求文件或锁定文件来指定确切的包名。

3.  考虑使用 `safety` 等工具来检查已知恶意包。

### 供应链攻击

供应链攻击发生在攻击者破坏合法包或其分发渠道时。这可能发生在包维护者的账户被黑或镜像站点被破坏的情况下。为了减轻供应链攻击：

1.  在要求文件中使用包哈希。

2.  定期更新依赖项以获取安全补丁。

3.  为关键项目使用私有 PyPI 镜像。

4.  考虑使用 `pip-audit` 等工具来检查依赖项中的已知漏洞。

### 依赖项审计

在本节中，我们将探讨一些工具和技术来审计和确保我们的依赖项。

#### Pip-audit

由 Python 包管理权威机构（PyPA）维护的 `pip-audit` 工具，扫描 Python 环境和要求文件以查找已知漏洞。它利用 Python 包管理顾问数据库（PyPI Advisor）来识别已安装包中的安全问题，是一个官方、社区支持的依赖项安全扫描解决方案。

```
# 安装 pip-audit
pip install pip-audit
# 审计你的依赖项
pip-audit
```

要检查命令，我们可以安装 Django 的旧版本（`pip install django==4.1`）并运行 `pip-audit`。它会产生如下结果：

```
在 1 个包中发现了 9 个已知漏洞
名称   版本 ID                  修复版本
------ ------- ------------------- -------------------
django 4.1     PYSEC-2022-304      3.2.16,4.0.8,4.1.2
django 4.1     PYSEC-2023-13       3.2.18,4.0.10,4.1.7
django 4.1     PYSEC-2023-12       3.2.17,4.0.9,4.1.6
django 4.1     PYSEC-2023-61       3.2.19,4.1.9,4.2.1
django 4.1     PYSEC-2023-100      3.2.20,4.1.10,4.2.3
django 4.1     PYSEC-2023-222      3.2.23,4.1.13,4.2.7
django 4.1     PYSEC-2023-225      3.2.21,4.1.11,4.2.5
django 4.1     PYSEC-2023-226      3.2.22,4.1.12,4.2.6
django 4.1     GHSA-rrqc-c2jx-6jgv 4.2.16,5.0.9,5.1.1
```

我们可以使用 `pip-audit` 在 CI 环境中或作为 pre-commit 钩子，以确保我们的依赖项经常进行检查。

#### Safety

由 PyUp.io 提供的 `safety` 包是一个安全工具，它将已安装的依赖项与已知漏洞的全面数据库进行比对。它提供免费社区数据库和包含额外安全公告的商业数据库。

初始设置需要注册使用命令，该软件包还附带额外的专有功能。

```
# 安装 safety
pip install safety
# 检查已安装包中的已知安全问题
safety scan
```

在具有过时 Django 版本的环境中运行 `safety scan` 命令会产生以下输出：

```
检测到依赖项漏洞：
requirements.txt：
django==4.1 [发现 19 个漏洞，包括 1 个严重漏洞]
将 django==4.1 更新到 django==4.2.16 以修复 19 个漏洞，包括 1 个严重漏洞
没有已知漏洞的 django 版本：5.1.3, 5.1.2, 5.1.1, 5.0.9
了解更多：https://data.safetycli.com/p/pypi/django/eda/?from=4.1&to=4.2.16
```



#### 哈希校验模式以保障依赖项安全

Pip 的哈希校验模式允许我们验证我们安装的包是否被篡改。通过在我们的需求文件中包含哈希值，我们确保 pip 只会安装与这些哈希值完全匹配的包。这项安全措施通过验证每个包的完整性来保护免受供应链攻击和中间人攻击，确保您安装的内容与包维护者发布的完全一致。

在使用 pip 时，可以在 requirements.txt 中指定哈希值，`pip install`在安装前会验证它们。

以下是一个包含哈希值的需求示例：

```
django==4.1 --hash=sha256:031ccb717782f6af83a0063a1957686e87cb4581ea61b47b3e9addf60687989a
```

默认情况下，`uv`、`pipenv`和`pdm`等工具已启用哈希校验。`pip-tools`默认不执行此操作，但向 pip-compile 添加`--generate-hashes`选项会将包哈希添加到生成的 requirements.txt 文件中。

以下是使用`pip-tools`生成和使用哈希的方法：

*   **生成包含哈希的需求文件**：

```
pip install pip-tools
pip-compile --generate-hashes requirements.in
```

*   **requirements.txt 现在将包含哈希**：

```
requests==2.26.0 \
--hash=sha256:b8aa58f8cf793ffd8782d3d8cb19e66ef36f7aba4353eec859e74678b01b07a7 \
--hash=sha256:c6c942b9a55c844f8584d8ba1e481ba4735bfdb0293b76a77eb65f00c3fa77ae
```

*   **使用需求文件安装包**：

```
pip install -r requirements.txt
```

Pip 现在将检查每个下载的包的哈希值与提供的哈希值是否匹配，如果存在不匹配，将拒绝安装。

通过实施这些安全措施，我们显著降低了通过依赖项引入漏洞或恶意代码的风险。请记住，依赖项管理中的安全性是一个持续的过程，需要警觉性和定期维护。

## 结论

在本章中，我们探讨了 Python 依赖项管理的关键方面，强调了其在维护稳定、安全和可维护的项目中的重要性。我们看到了虚拟环境如何为我们的项目提供隔离空间，使我们能够为不同的应用程序维护不同的依赖项集。此外，使用像`pyenv`这样的工具，我们可以轻松地在不同版本之间切换，从而确保兼容性并减少冲突，这使得管理不同的 Python 版本变得无缝。

我们还探讨了确定构建的概念，强调了在实现一致和可靠的项目构建中版本锁定的重要性。通过锁定依赖项版本，我们确保每次运行项目时都使用相同的库集，从而最大限度地减少意外行为，简化调试和测试。版本限定符还允许我们定义依赖项的可接受版本范围，在稳定性和灵活性之间提供平衡。我们探讨了包括`pip-tools`、`pipenv`、`pdm`和`uv`在内的各种工具，每个工具都提供独特的功能来增强我们的依赖项管理流程。通过利用这些工具和技术，我们可以有效地管理依赖项，确保我们的项目保持健壮、安全且易于维护。

