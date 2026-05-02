# 文件: plumbum/cli/progress.py
from __future__ import annotations
import datetime
import sys
import warnings
from abc import ABC, abstractmethod
from plumbum.cli.termsize import get_terminal_size
class ProgressBase(ABC):
"""Base class for progress bars. Customize for types of progress bars."""
...
def __len__(self):
return self.length
def __iter__(self):
self.start()
return self
@abstractmethod
def start(self):
"""This should initialize the progress bar and the iterator"""
self.iter = iter(self.iterator)
self.value = -1 if self.body else 0
self._start_time = datetime.datetime.now()
def __next__(self):
try:
rval = next(self.iter)
self.increment()
except StopIteration:
self.done()
raise
return rval
@value.setter
def value(self, val):
self._value = val
@abstractmethod
def display(self):
"""Called to update the progress bar"""
@abstractmethod
def done(self):
"""Is called when the iterator is done."""
```

我们有两个类实现了这个 ABC：

1.  `Progress`

```
    class Progress(ProgressBase):
    def start(self):
    super().start()
    self.display()
    def done(self):
    self.value = self.length
    self.display()
    if self.clear and not self.has_output:
    sys.stdout.write("\r" + len(str(self)) * " " + "\r")
    else:
    sys.stdout.write("\n")
    sys.stdout.flush()
    def __str__(self):
    width = get_terminal_size(default=(0, 0))[0]
    if self.length == 0:
    self.width = 0
    return "0/0 complete"
    percent = max(self.value, 0) / self.length
    ending = " " + (
    self.str_time_remaining()
    if self.timer
    else f"{self.value} of {self.length} complete"
    )
    if width - len(ending) < 10 or self.has_output:
    self.width = 0
    if self.timer:
    return f"{percent:.0%} complete: {self.str_time_remaining()}"
    return f"{percent:.0%} complete"
    self.width = width - len(ending) - 2 - 1
    nstars = int(percent * self.width)
    pbar = "[" + "*" * nstars + " " * (self.width - nstars) + "]" + ending
    str_percent = f" {percent:.0%} "
    return (
    pbar[: self.width // 2 - 2]
    + str_percent
    + pbar[self.width // 2 + len(str_percent) - 2 :]
    )
    def display(self):
    disptxt = str(self)
    if self.width == 0 or self.has_output:
    sys.stdout.write(disptxt + "\n")
    else:
    sys.stdout.write("\r")
    sys.stdout.write(disptxt)
    sys.stdout.flush()
    ```

2.  `ProgressIPy`

```
    class ProgressIPy(ProgressBase):  # pragma: no cover
    HTMLBOX = '{0}'
    def __init__(self, *args, **kargs):
    # Ipython gives warnings when using widgets about the API potentially changing
    with warnings.catch_warnings():
    warnings.simplefilter("ignore")
    try:
    from ipywidgets import HTML, HBox, IntProgress
    except ImportError:  # Support IPython < 4.0
    from IPython.html.widgets import HTML, HBox, IntProgress
    super().__init__(*args, **kargs)
    self.prog = IntProgress(max=self.length)
    self._label = HTML()
    self._box = HBox((self.prog, self._label))
    def start(self):
    from IPython.display import display
    display(self._box)
    super().start()
    ...
    def display(self):
    pass
    def done(self):
    if self.clear:
    self._box.close()
    ```

最后，我们有 `ProgressAuto`，它调用基类 `ABC` 提供的注册方法：

```
class ProgressAuto(ProgressBase):
"""Automatically selects the best progress bar (IPython HTML or text). Does not work with qtconsole
(as that is correctly identified as identical to notebook, since the kernel is the same); it will still
iterate, but no graphical indication will be displayed.
"""
def __new__(cls, *args, **kargs):
"""Uses the generator trick that if a cls instance is returned, the __init__ method is not called."""
try:  # pragma: no cover
__IPYTHON__  # noqa: B018
try:
from traitlets import TraitError
except ImportError:  # Support for IPython < 4.0
from IPython.utils.traitlets import TraitError
try:
return ProgressIPy(*args, **kargs)
except TraitError:
raise NameError() from None
except (NameError, ImportError):
return Progress(*args, **kargs)
ProgressAuto.register(ProgressIPy)
ProgressAuto.register(Progress)
```

在这段代码中，`ProgressAuto` 被设计为自动选择最佳的进度条实现。通过将 `ProgressIPy` 和 `Progress` 注册到 `ProgressAuto`，这些类被视为 `ProgressAuto` 的子类，即使它们没有直接从它继承。这意味着 `issubclass(ProgressIPy, ProgressAuto)` 和 `issubclass(Progress, ProgressAuto)` 将返回 `True`，并且 `ProgressIPy` 和 `Progress` 的实例将被识别为 `ProgressAuto` 的实例。

由于 `ProgressIPy` 和 `Progress` 是虚拟子类，系统允许在 `ProgressAuto` 类型下将这些类互换使用。这可以在类型检查或根据执行环境（例如，是否在 IPython 环境或标准终端中运行）动态选择适当的进度条实现时很有用。



### `__subclasshook__()` 方法

`__subclasshook__()` 方法提供了一种自定义 ABC 子类检查的方式。这个类方法由 `issubclass()` 调用，以确定一个类是否被认为是 ABC 的子类。

通过实现 `__subclasshook__()`，我们可以定义我们自己的标准来决定我们的 ABC 的子类。当我们想根据类的结构（鸭子类型）而不是显式继承来将类视为子类时，这可能很有用。

这个双下划线方法也影响了使用 `isinstance()` 函数的实例检查。以下是 `__subclasshook__` 与 `isinstance()` 的工作方式：

*   当调用 `isinstance(obj, Class)` 时，Python 首先检查 `obj` 的类型是否是 `Class` 的直接子类。如果是，`isinstance()` 返回 `True`。

*   如果直接子类检查失败，并且如果 `Class` 有一个实现了 `__subclasscheck__` 的元类，Python 将调用 `Class.__subclasscheck__(type(obj))`。

*   `__subclasscheck__` 然后调用 `Class.__subclasshook__(type(obj))`。

*   如果调用返回 `True`，则 `isinstance()` 返回 `True`。

以下是一个 `__subclasshook__` 作用的示例：

```
from abc import ABC
class MyABC(ABC):
@classmethod
def __subclasshook__(cls, subclass):
    return hasattr(subclass, "my_method") and callable(subclass.my_method)
class One:
    def name(self):
        print("One")
class Two:
    def name(self):
        print("Two")
    def my_method(self):
        print("Method called")
print(issubclass(One, MyABC))  # 输出: False
print(issubclass(Two, MyABC))  # 输出: True
obj = Two()
print(isinstance(obj, MyABC))  # 输出: True
```

在这段代码中，`MyABC` 抽象基类定义了 `__subclasshook__` 双下划线方法。它仅在子类中存在名为 `my_method` 的可调用属性时返回 `True`。类 `Two` 定义了 `my_method()`，因此当调用 `issubclass(Two, MyABC)` 时返回 `True`。

以下是一个在 *Rich* 库中 `__subclasshook__()` 用法的示例：

```
