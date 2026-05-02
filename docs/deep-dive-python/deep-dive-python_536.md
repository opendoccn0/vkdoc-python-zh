# 以避免多次重新运行所有任务
fail-fast: false
matrix:
operatingSystem:
[ubuntu-20.04, ubuntu-latest, macos-latest, windows-latest]
pythonVersion: ["3.8", "3.9", "3.10", "3.11"]
runs-on: ${{ matrix.operatingSystem }}
steps:
- uses: actions/checkout@v4
- name: 设置 Python ${{ matrix.pythonVersion }}
uses: actions/setup-python@v5
with:
python-version: ${{ matrix.pythonVersion }}
- if: ${{ matrix.pythonVersion == '3.8' || matrix.pythonVersion == '3.9' || matrix.pythonVersion == '3.10' || matrix.pythonVersion == '3.11' }}
name: 为 python gte 3.8 设置工具
run: |
python -m pip install --upgrade pip
pip install --upgrade setuptools
pip install --upgrade "pip-tools<=7.1.0"
- name: Pip 编译
run: |
pip-compile requirements-dev.txt -o requirements-dev-comp.txt
cat requirements-dev-comp.txt
working-directory: rai_core_flask
- name: 上传需求
uses: actions/upload-artifact@v3
with:
name: requirements-dev-comp.txt
path: rai_core_flask/requirements-dev-comp.txt
- name: 安装依赖项
run: |
pip-sync requirements-dev-comp.txt
working-directory: rai_core_flask
- name: 安装软件包
run: |
pip install -v -e .
working-directory: rai_core_flask
- name: 运行测试
run: |
pytest -s -v --durations=10 --doctest-modules --junitxml=junit/test-results.xml --cov=rai_core_flask --cov-report=xml --cov-report=html
working-directory: rai_core_flask
...
```

在此，工作流程使用 `pip-tools`：

1.  为不同的 Python 版本（3.8-3.11）生成精确的依赖项。

2.  在多个操作系统上测试软件包。

3.  确保构建和测试的可重复性。



### **pipenv**

`pipenv` 是一个结合了 `pip` 和 `virtualenv` 的工具，提供了一种无缝管理依赖和虚拟环境的方法。它简化了创建和管理虚拟环境的过程，并自动生成 `Pipfile` 和 `Pipfile.lock` 以锁定依赖。

*Pipenv 的关键特性*：

1.  自动虚拟环境管理

2.  依赖解析和锁文件生成 (`Pipfile.lock`)

3.  安全漏洞检查 (`pipenv check` 命令)

```
    # 安装 Pipenv
    pip install pipenv
    # 初始化新项目
    pipenv --python 3.9
    # 安装包
    pipenv install requests
    # 激活 Pipenv shell
    pipenv shell
    # 在虚拟环境中运行脚本
    pipenv run python my_script.py
    ```

Pipenv 的 `Pipfile` 和 `Pipfile.lock` 提供了一种比传统的 `requirements.txt` 文件更现代和全面的依赖管理方法。

以下是一个使用 `pipenv` 安装包的示例：

```
(3.11venv) > pipenv install requests
通知：
Pipenv 发现自己在虚拟环境中运行，因此它将自动使用该环境，而不是为任何项目创建自己的环境。您可以将
PIPENV_IGNORE_VIRTUALENVS=1 设置为强制 pipenv 忽略该环境并创建自己的环境。
您可以将 PIPENV_VERBOSITY=-1 设置为抑制此警告。
为该项目创建 Pipfile...
未找到 Pipfile.lock，正在创建...
锁定 [packages] 依赖...
锁定 [dev-packages] 依赖...
更新 Pipfile.lock (ed6d5d614626ae28e274e453164affb26694755170ccab3aa5866f093d51d3e4)!
要激活此项目的虚拟环境，请运行 pipenv shell。
或者，使用 pipenv run 在虚拟环境中运行命令。
安装 requests...
安装成功
要激活此项目的虚拟环境，请运行 pipenv shell。
或者，使用 pipenv run 在虚拟环境中运行命令。
从 Pipfile.lock (51d3e4) 安装依赖...
所有依赖都已更新！
在依赖中升级 requests...
构建需求...
解析依赖...
成功！
```

`pipenv` 可以在不存在时创建虚拟环境。它还可以安装 `requirements.txt` 文件中的依赖，将它们转换为 `Pipfile`，并输出 `Pipfile.lock` 文件。

上面的输出将生成一个 `Pipfile`，如下所示：

```
[[source]]
url = "https://pypi.org/simple"
verify_ssl = true
name = "pypi"
[packages]
requests = "*"
[dev-packages]
[requires]
python_version = "3.11"
```

运行 `pipenv install` 将生成一个 `Pipfile.lock`，其中包含当前环境中安装的确切要求版本。

以下是安装 `requests` 库时生成的 `Pipfile.lock`：

```
{
"_meta": {
"hash": {
"sha256": "ff88c6939e3090788e917cfdecf1af872168b83c8803457853061495493b5a71"
},
"pipfile-spec": 6,
"requires": {
"python_version": "3.11"
},
"sources": [
{
"name": "pypi",
"url": "https://pypi.org/simple",
"verify_ssl": true
}
]
},
"default": {
"certifi": {
"hashes": [
sha256:922820b53db7a7257ffbda3f597266d435245903d80737e34f8a45ff3e3230d8,
sha256:bec941d2aa8195e248a60b31ff9f0558284cf01a52591ceda73ea9afffd69fd9
],
"markers": "python_version >= '3.6'",
"version": "==2024.8.30"
},
...
"requests": {
"hashes": [
"sha256:55365417734eb18255590a9ff9eb97e9e1da868d4ccd6402399eaf68af20a760",
"sha256:70761cfe03c773ceb22aa2f671b4757976145175cdfca038c02654d061d6dcc6"
],
"index": "pypi",
"markers": "python_version >= '3.8'",
"version": "==2.32.3"
},
"urllib3": {
"hashes": [
"sha256:ca899ca043dcb1bafa3e262d73aa25c465bfb49e0bd9dd5d59f1d0acba2f8fac",
"sha256:e7d814a81dad81e6caf2ec9fdedb284ecc9c73076b62654547cc64ccdcae26e9"
],
"markers": "python_version >= '3.8'",
"version": "==2.2.3"
}
},
"develop": {}
}
```

为了复制相同的环境，应使用 `pipenv sync` 命令。它将在执行环境中安装锁文件中指定的相同要求版本。

以下是来自 JQ 的一个工作流程文件，JQ 是一个命令行 JSON 处理库，展示了在 CI/CD 环境中 Pipenv 的使用：

```
