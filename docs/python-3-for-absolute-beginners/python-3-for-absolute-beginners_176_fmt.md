# 用于存储文件命名空间变量的字典

```python
spellbook = {'version':0.0,
             'status':"",
             'date':"33-13-2023",
             'maintainer':"",
             'author':"",
             'credits':""}
```

## 第 7 章 ■ 文本处理

### `get_file()` 函数

```python
def get_file():
    filename = input('Python script to be checked:-> ')
    if filename_format.match(filename):
        print("Looks like a Python file. [OK]")
    else:
        print("This file does not have a .py extension.")
        filename = ''
    return filename
```

### `format_info()` 函数

```python
def format_info(app):
    author_s = """
    Author: {0!s}
    Maintainer: {1!s}
    Credits: {2!s}
    """.format(app['author'], app['maintainer'], app['credits'])
    app_s = """
    File: {0!s}
    Version: {1!s} - {2!s}
    Last Modified: {3!s}
    """.format(app['file'], app['version'], app['status'], app['date'])
    out_str = """
    #===(*)===# 应用程序详情 #===(*)===#
    {0}
    #===(*)===# 作者 #===(*)===#
    {1}
    #===(*)===#===(*)===#===(*)===#
    """.format(app_s, author_s)
    return out_str
```