# 文件：setuptools/_distutils/filelist.py
def findall(dir=os.curdir):
"""
在'dir'下查找所有文件并返回完整文件名列表。
除非 dir 是'.'，否则返回带有 dir 前缀的完整文件名。
"""
files = _find_all_simple(dir)
if dir == os.curdir:
make_rel = functools.partial(os.path.relpath, start=dir)
files = map(make_rel, files)
return list(files)
```

`os.path.relpath`的签名如下：

*   os.path.relpath(*path*, *start=os.curdir*)

在给定的代码中，`functools.partial(os.path.relpath, start=dir)`用于创建一个名为`make_rel`的新函数，该函数的行为类似于`os.path.relpath`函数，但`start`参数已预先设置为`dir`。

当`make_rel`用一个文件调用时（例如，`make_rel(files[0]`），它返回从指定起始目录（即`dir`）到文件的相对文件路径。

以下来自`textual`的代码使用`partial`将参数绑定到一个名为`_animate`的方法，以便它可以作为回调函数传递：

```
