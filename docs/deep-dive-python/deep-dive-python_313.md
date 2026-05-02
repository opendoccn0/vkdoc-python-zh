# 文件：ibis/util.py
def append_admonition(
func: Callable, *, msg: str, body: str = "", kind: str = "warning"
) -> str:
"""将 `kind` 警告与 `msg` 添加到 `func` 的文档字符串中。”
"""
if docstr := func.__doc__:
preamble, *rest = docstr.split("\n\n", maxsplit=1)
