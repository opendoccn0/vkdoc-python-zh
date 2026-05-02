# 文件：ruff/scripts/check_ecosystem.py
class Repository(NamedTuple):
"""一个位于特定引用的 GitHub 仓库。”
org: str
repo: str
ref: str | None
select: str = ""
ignore: str = ""
exclude: str = ""
