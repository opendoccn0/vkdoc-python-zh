# 支持的 Python 版本（仅用于显示/搜索，不用于安装强制执行）
"Programming Language :: Python :: 3",
"Programming Language :: Python :: 3.6",
"Programming Language :: Python :: 3.7",
"Programming Language :: Python :: 3.8",
"Programming Language :: Python :: 3.9",
]
```

#### 类别的作用

*   *分类和发现*：类别帮助用户在浏览或搜索时在 PyPI 上找到包。例如，寻找“构建工具”或与“Python 3.9”兼容的包的人可以使用类别来过滤他们的搜索。

*   *元数据，不是安装强制执行*：重要的是要知道，虽然我们可以将支持的 Python 版本作为类别列出，但这仅用于 PyPI 上的信息目的。类别*不*阻止用户在不受支持的 Python 版本上安装包。

有一个特定的类别旨在防止意外将包上传到 PyPI：

```
"Private :: Do Not Upload"
```

如果我们在这个项目的配置中包含这个类别，PyPI 将*始终拒绝*任何上传包的尝试。这是一种简单的方法，确保为私有用途设计的包不会意外地公开在 PyPI 上。

### 使用“Extras”的可选依赖项

可选依赖项允许包开发者提供扩展功能，而无需强制用户安装他们可能不需要的依赖项。这种方法使包更轻量级，减少了安装开销，并使用户能够选择他们需要的功能。“Extras”是 Python 打包中用于定义和管理这些可选依赖项的机制。

考虑一个提供一系列功能的 Python 包，其中一些功能依赖于外部库，这些库对于包的核心功能不是必需的。例如，一个数据分析库可能具有数据操作的核心功能，但也提供可选功能，如

*   *PDF 报告生成*：这可能依赖于`reportlab`或`PyPDF2`等库。

*   *高级绘图*：这可能依赖于`matplotlib`或`seaborn`等库。

*   *与特定数据库的集成*：支持某些数据库可能需要特定数据库的驱动程序，如`psycopg2`用于 PostgreSQL 或`mysqlclient`用于 MySQL。

如果这些依赖项是强制性的，那么安装基本包的每个用户都必须安装所有这些额外的库，即使他们只需要核心数据操作功能，而不需要例如 PDF 报告生成。这将导致

*   *膨胀的安装*：用户将安装他们不使用的库，增加磁盘空间使用，并可能减慢安装过程。

*   *依赖项冲突*：引入更多依赖项会增加与用户环境中其他包的版本冲突的风险。

*   *不必要的开销*：对于资源有限或特定部署环境的使用者，最小化依赖项通常至关重要。

可选依赖项，通过“extras”管理，通过允许包开发者将这些额外的依赖项声明为可选功能来解决这些问题。然后，用户可以选择安装他们需要的 extras，保持他们的环境干净和高效。

### 在 `pyproject.toml` 中定义 Extras

使用`pyproject.toml`等现代 Python 打包工具，如 Poetry、Flit 和 PDM，可选依赖项在`pyproject.toml`文件的`[project.optional-dependencies]`部分中定义。

```
[project]
name = "mypackage"
version = "1.0.0"
dependencies = [
"core-dependency>=1.0",
