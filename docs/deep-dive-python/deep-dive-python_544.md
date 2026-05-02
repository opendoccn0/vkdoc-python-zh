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

要更新包，可以使用 `pdm update` 命令。可以使用 `pdm remove` 命令删除包。

PDM 通过其依赖项分组功能支持将依赖项组织到逻辑组中。我们可以在 `pyproject.toml` 中定义单独的组，如 "dev" 或 "test"，这使得管理不同开发阶段的依赖项集合变得更容易。可以按组选择性地安装依赖项，这有助于保持开发环境精简且针对特定目的。

考虑以下 `pyproject.toml` 文件：

```
[project]
dependencies = ["requests"]  # 生产依赖项
[project.optional-dependencies]
extra1 = ["flask"]           # 可选依赖项组 1
extra2 = ["django"]          # 可选依赖项组 2
[dependency-groups]
dev1 = ["pytest"]            # 开发依赖项组 1
dev2 = ["mkdocs"]            # 开发依赖项组 2
```

以下命令安装了依赖项，如所示：

*   `pdm install`：安装锁定文件中锁定的所有组

*   `pdm install -G extra1`：安装生产依赖项、开发依赖项和“extra1”可选组

*   `pdm install -G dev1`：安装生产依赖项和仅“dev1”开发组

*   `pdm install --prod`：仅安装生产依赖项

以下来自 *xiaomusic* 的 dockerfile 展示了在构建应用程序时使用 PDM 的示例：

```
FROM hanxi/xiaomusic:builder AS builder
ENV DEBIAN_FRONTEND=noninteractive
RUN pip install -U pdm
ENV PDM_CHECK_UPDATE=false
WORKDIR /app
COPY pyproject.toml README.md .
COPY xiaomusic/ ./xiaomusic/
COPY plugins/ ./plugins/
COPY xiaomusic.py .
RUN pdm install --prod --no-editable
FROM hanxi/xiaomusic:runtime
WORKDIR /app
COPY --from=builder /app/.venv /app/.venv
COPY --from=builder /app/xiaomusic/ ./xiaomusic/
COPY --from=builder /app/plugins/ ./plugins/
COPY --from=builder /app/xiaomusic.py .
ENV XIAOMUSIC_HOSTNAME=192.168.2.5
ENV XIAOMUSIC_PORT=8090
VOLUME /app/conf
VOLUME /app/music
EXPOSE 8090
ENV TZ=Asia/Shanghai
ENV PATH=/app/.venv/bin:$PATH
ENTRYPOINT [".venv/bin/python3","xiaomusic.py"]
```

在 dockerfile 中，命令 `pdm install --prod --no-editable` 以非可编辑模式仅安装生产依赖项（不包括开发依赖项），这使得它非常适合不需要开发工具的部署环境。

### **uv**

`uv` 是一个相对较新的、极快的用 Rust 编写的 Python 包安装器和解析器。它旨在通过提供相同的功能以及最小更改来替换大多数当前的依赖项管理工具，通过 Rust 提供的良好速度提升。它也可以用作 pip 的替代品，提供显著的速度提升。

`uv` 可以使用官方 uv 网站上提供的安装程序（[`https://docs.astral.sh/uv/getting-started/installation/`](https://docs.astral.sh/uv/getting-started/installation/)）或通过 pip (`pip install uv`) 全局安装。

*uv 的关键特性*：

*   极快的包安装和解析

*   与现有的 requirements.txt 和 pyproject.toml 文件兼容

*   可以生成锁定文件以实现确定性构建

以下命令显示了 `uv` 作为 `pip` 替代品的用法：

```
