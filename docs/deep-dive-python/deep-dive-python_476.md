# 用于可维护的 CLI
"click>=8.0,=0.18.0",
...
]
readme = "README.md"
license = { file = "LICENSE" }
requires-python = ">=3.9"
classifiers = [
"操作系统 :: 独立操作系统",
"许可 :: OSI 批准 :: Apache 软件许可证",
...
]
[project.scripts]
marimo = "marimo._cli.cli:main"
[project.urls]
homepage = "https://github.com/marimo-team/marimo"
[project.optional-dependencies]
sql = [
"duckdb>=1.0.0",
"polars[pyarrow]>=1.9.0",
"sqlglot>=23.4"
]
[tool.hatch]
installer = "uv"
[tool.hatch.build.hooks.custom]
path = "build_hook.py"
[tool.hatch.version]
path = "marimo/__init__.py"
[tool.hatch.build.targets.sdist]
include = ["/marimo"]
artifacts = ["marimo/_static/", "marimo/_lsp/", "third_party.txt", "third_party_licenses.txt"]
exclude = ["marimo/_smoke_tests"]
force-include = { "build_hook.py" = "build_hook.py" }
[tool.hatch.build.targets.wheel]
include = ["/marimo"]
artifacts = ["marimo/_static/", "marimo/_lsp/", "third_party.txt", "third_party_licenses.txt"]
exclude = ["marimo/_smoke_tests"]
force-include = { "build_hook.py" = "build_hook.py" }
[tool.hatch.envs.test]
extra-dependencies = [
"hypothesis~=6.102.1",
