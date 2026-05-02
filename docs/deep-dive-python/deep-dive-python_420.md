# 文件：youtube_dl/utils.py
class locked_file(object):
def __init__(self, filename, mode, encoding=None):
assert mode in ['r', 'a', 'w']
self.f = io.open(filename, mode, encoding=encoding)
self.mode = mode
def __enter__(self):
exclusive = self.mode != 'r'
try:
_lock_file(self.f, exclusive)
except IOError:
self.f.close()
raise
return self
def __exit__(self, etype, value, traceback):
try:
_unlock_file(self.f)
finally:
self.f.close()
def __iter__(self):
return iter(self.f)
def write(self, *args):
return self.f.write(*args)
def read(self, *args):
return self.f.read(*args)
```

`__init__` 方法使用给定的文件名、模式和编码打开一个文件。模式必须是 'r'、'a' 或 'w'（读取、追加或写入）。打开的文件存储在 `self.f` 中。`__enter__` 方法在进入上下文（即 "with" 语句之后的代码块）时被调用。如果模式不是 'r'（读取），它将尝试锁定文件以进行独占访问。如果发生 IOError（例如，如果文件无法锁定），它将关闭文件并重新引发异常。`__exit__` 方法在退出上下文时被调用。它尝试解锁文件，然后关闭它，无论解锁是否成功。

此上下文管理器可以像内置的 `open()` 一样使用，后者通常用于打开文件。

```
with locked_file('example.txt', 'w') as f:
f.write('Hello, world!')
```

## 上下文管理器基类

`contextlib` 模块提供了抽象上下文管理器基类——`AbstractContextManager` 和 `AbstractAsyncContextManager`。

`AbstractContextManager` 是实现 `object.__enter__()` 和 `object.__exit__()` 的类的抽象基类。`__enter__()` 的默认实现返回 self，而 `__exit__()` 的默认返回值是 `None`。`AbstractAsyncContextManager` 用于实现 `object.__aenter__()` 和 `object.__aexit__()` 的类，具有类似的默认值。

以下是从 *PyMongo* 中的示例，它定义了一个通过实现 `AbstractContextManager` 基类来管理超时的上下文管理器：

```
