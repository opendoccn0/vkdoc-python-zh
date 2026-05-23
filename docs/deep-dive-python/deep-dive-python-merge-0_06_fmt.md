# 6. 函数和 Functools

在上一章中，我们探讨了 Python 如何使用异常和跟踪信息处理错误，帮助我们编写更安全、更可预测的代码。

现在，我们将重点转向函数——任何 Python 程序的核心构建块。函数允许我们将复杂逻辑分解成更小、可重用的部分，使我们的代码更容易理解和维护。在本章中，我们将探讨 Python 函数的工作原理，从定义到调用，并涵盖函数行为，如默认参数、闭包和变量作用域。我们还将深入了解 `functools` 模块，它提供了增强、包装和更有效地操作函数的工具。

## 位置参数和关键字参数

在调用函数时，可以通过位置参数或关键字参数传递参数。关键字参数允许我们通过显式指定参数名称来传递参数，而不管它们在函数定义中的顺序如何。这可以提高代码的可读性。我们可以限制参数传递为仅位置或仅关键字。

### 仅位置参数

仅位置参数通过在函数定义中所有位置参数之后放置一个 `/` 符号来指定。在 `/` 之前的参数必须按位置提供。

```python
def greet(name, /, greeting):
    return f"{greeting}, {name}!"
print(greet("Alice", greeting="Hello"))
```

在这个函数中，参数 `name` 必须按位置提供，而参数 `greeting` 可以按位置或关键字提供。

这些参数应用于以下情况：

*   参数的含义从上下文中很清楚，参数名称不会增加代码的可读性价值。
*   函数参数的名称仅用于内部。

### 仅关键字参数

仅关键字参数通过在函数参数中使用 `*` 符号来指定，这强制任何跟在它后面的参数都必须作为关键字参数提供。

```python
def greet(*, name, greeting):
    return f"{greeting}, {name}!"
print(greet(name="Alice", greeting="Hello"))
```

在这里，`name` 和 `greeting` 都必须按名称指定，并且不能作为位置参数传递。

这些参数应用于以下情况：

*   函数复杂且具有大量参数；因此，可读性是一个问题。
*   函数执行关键的业务逻辑操作，最好让调用者明确知道他们正在传递的参数，以避免混淆。

## Python 中的参数传递模型

Python 使用名为“按赋值传递”或“按对象引用传递”的模型进行参数传递。

### 传递不可变对象

当一个不可变对象（如整数、浮点数、元组或字符串）传递给函数时，该函数内部对该对象所做的任何更改都不会影响函数外部的原始对象。

```python
def modify(x):
    x = 15
    print("Inside modify():", x)
a = 10
modify(a)
print("Outside modify():", a)
""" 输出：
Inside modify(): 15
Outside modify(): 10
"""
```

外部作用域中的变量 `a` 保持不变。

### 传递可变对象

当传递一个可变对象（如列表、字典或集合）时，函数接收对该同一对象的引用。

```python
def modify(lst):
    lst.append(4)
    print("Inside modify():", lst)
my_list = [1, 2, 3]
modify(my_list)
print("Outside modify():", my_list)
""" 输出：
Inside modify(): [1, 2, 3, 4]
Outside modify(): [1, 2, 3, 4]
"""
```

在此例中，函数内部对 `my_list` 的更改也影响了函数外部的 `my_list`。

Python 中传递参数的行为与该语言中正常赋值语句的行为一致（因此称为按值传递）。

## 参数解包和解包

参数解包允许函数从序列（如列表或元组）或字典中动态接收参数。

### 参数解包

我们可以使用 `*` 操作符将序列（如列表或元组）解包为函数的位置参数。

```python
def add(a, b, c):
    return a + b + c
numbers = [1, 2, 3]
print(add(*numbers))  # 输出：6
```

在此示例中，列表 `numbers` 被解包到函数 `add` 中。列表的每个元素对应于函数的一个参数。

`**` 操作符允许我们将字典解包为函数的关键字参数。键必须与函数的参数名称匹配。

```python
def describe_pet(name, species):
    print(f"{name} is a {species}.")
pet_info = {"name": "Baxter", "species": "dog"}
describe_pet(**pet_info)

# 输出：Baxter is a dog.
```

在此，`pet_info` 是一个字典，其键与 `describe_pet` 函数的参数名称相对应。

我们还可以在单个函数调用中将 `*` 和 `**` 结合起来，同时解包位置和关键字参数。

```python
def greet(name, punctuation, greeting):
    print(f"{greeting}, {name}{punctuation}")
args = ["Alice"]
kwargs = {"greeting": "Hello", "punctuation": "!"}
greet(*args, **kwargs)

# 输出：Hello, Alice!
```

此示例演示了如何解包列表和字典以将参数传递给函数。

### 参数打包

参数打包可以在函数定义中使用，以接受任意数量的位置或关键字参数。

*   `*args` 将传递给函数的所有位置参数收集到一个元组中。
*   `**kwargs` 将传递给函数的所有关键字参数收集到一个字典中。

```python
def do_something(*args, **kwargs):
    print("Positional arguments:", args)
    print("Keyword arguments:", kwargs)
# 使用混合位置和关键字参数调用函数
do_something(1, 2, "three", first="apple", second="banana")
""" 输出：
Positional arguments: (1, 2, 'three')
Keyword arguments: {'first': 'apple', 'second': 'banana'}
"""
```

参数打包在以下情况下很有用：

*   输入的数量可以根据情况而变化。在这种情况下，可以使用可变长度的参数，而不是使用重载来简化。
*   函数充当包装器，并将参数传递给包装的函数。

此外，在面向对象编程中，`**kwargs` 可以在构造函数中使用，以动态设置对象的属性。

## 递归

编程中的递归是一种技术，其中函数在其执行过程中调用自身。它通常用于解决可以分解为相同类型更简单、更小的问题的问题。Python 支持递归，但递归深度有限制，以防止堆栈溢出错误。

以下用于计算数字阶乘的递归示例对较小的数字有效，但当达到递归限制时会导致错误：

```python
def factorial(n):
    if n == 0:
        return 1
    else:
        return n * factorial(n - 1)
print(factorial(5)) # 输出：120
print(factorial(3000))
""" 堆栈跟踪
...
File "...\recursion.py", line 5, in factorial
    return n * factorial(n - 1)
           ^^^^^^^^^^^^^^^^^^^^
[Previous line repeated 996 more times]
RecursionError: maximum recursion depth exceeded
"""
```

当递归深度超过限制时，会引发 `RecursionError`。

要手动覆盖默认限制，`sys` 模块提供了 `setrecursionlimit(limit)` 函数，将最大递归深度设置为 `limit`，它必须是一个正整数。

## 默认参数

默认参数允许函数以比其定义接受的参数更少的参数调用。缺失的参数值将用定义的默认值替换。

默认值仅在函数定义时评估和分配一次，而不是每次调用函数时。由于这个原因，将可变对象用作默认参数可能会导致令人困惑的错误。如果将列表或字典等可变对象用作默认参数，并且在函数执行期间对其进行修改，则默认值将永久更改。未来的函数调用将引用修改后的值。

以下代码片段说明了使用可变默认值会导致令人困惑的行为的情况：

```python
def append_to(element, my_list=[]):
    my_list.append(element)
    return my_list
print(append_to(1))  # 输出：[1]
print(append_to(2))  # 输出：[1, 2]
```

在第一次调用 `append_to` 函数后，`my_list` 已变为 `[1]`，后续对该函数的调用将使用 `my_list` 的新值作为默认值。

在这种情况下，应使用非可变值，如 `None`。以下示例展示了正确的做法：

```python
def append_to(element, my_list=None):
    if my_list is None:
        my_list = []
    my_list.append(element)
    return my_list
print(append_to(1))  # 输出：[1]
print(append_to(2))  # 输出：[2]
```

## 嵌套函数/闭包

Python 中的嵌套函数是在其他函数内部定义的函数。它们通常用于组织目的，将特定逻辑封装在另一个函数中。嵌套函数可以访问封装函数作用域中的变量。当嵌套函数记住封装作用域中的值，即使该作用域已执行完毕时，这被称为“闭包”。

装饰器利用闭包来实现其功能。这将在第 9 章节中更详细地探讨。

### 非局部关键字

`nonlocal` 关键字最常用于嵌套函数中，当我们需要修改外部函数中定义的变量时。它与全局关键字类似，允许修改外部作用域中定义的变量。

以下来自 `sentry` 的代码，用于将依赖树写入文件，使用了 `nonlocal` 关键字来修改嵌套函数内部的 `indentation` 变量：

```python
# 文件：src/sentry/_importchecker.py
def emit_ascii_tree(filename):
    dependencies: dict[str, set[str]] = {}
    for from_name, to_name in observations:
        dependencies.setdefault(from_name, set()).add(to_name)
    indentation = 0
    def _write_dep(f: IO[str], name: str, seen: dict[str, int]) -> None:
        nonlocal indentation  # (1) 变量 `indentation` 被声明为非局部
        marker = f"{indentation:02}"
        children = dependencies.get(name) or set()
        if name in seen:
            count = seen[name]
            seen[name] = count + 1
            f.write(f"{'  ' * indentation}-{marker} {name} ({count})\n")
            return
        seen[name] = 1
        f.write(f"{'  ' * indentation}-{marker} {name}:\n")
        indentation += 1
        for child in sorted(children):
            _write_dep(f, child, seen=seen) # (3)
        indentation -= 1
    seen: dict[str, int] = {}
    with open(filename, "w") as f:
        for name in import_order:
            _write_dep(f, name, seen=seen) # (2)
        top_n = sorted(seen.items(), key=lambda x: x[1], reverse=True)
        f.write("\nTop dependencies:\n")
        for name, count in top_n[:30]:
            f.write(f"  - {name}: {count}\n")
```

在上面的代码中，`nonlocal` 关键字用于声明变量 `indentation` 不是 `_write_dep` 函数的局部变量。因此，当在 `_write_dep` 内部修改 `indentation` 时，该更改也会反映在外部函数 `emit_ascii_tree` 中。

这里使用 `nonlocal` 的目的是在多次递归调用 `_write_dep` 之间维护 `indentation` 的状态。在注释 `# (2)` 中可以看到，`_write_dep` 函数在循环中被多次调用。每次调用 `_write_dep` 都可以在递归调用子依赖之前增加缩进（如注释 `# (3)` 所示），或者在所有子依赖处理完毕后减少缩进，确保输出文件具有正确缩进的模块依赖树结构。如果不使用 `nonlocal`，则当前处理的缩进值会在 `_write_dep` 函数的生命周期结束后丢失，即每次单独执行后。

## 高阶函数

高阶函数是指接受一个或多个函数作为其参数或返回一个函数作为其结果的函数。在 Python 中，内置的 `map` 和 `filter` 函数就是高阶函数的例子。

### map

内置 `map` 的签名如下：

*   `map(*function*, *iterable*, *iterables*)`

`map` 接受一个函数和一个可迭代对象作为其参数，并返回一个迭代器，该迭代器将函数应用于可迭代对象的每个成员，产生结果。

```python
# 文件：pysnooper/pycompat.py
def timedelta_parse(s):
    hours, minutes, seconds, microseconds = map(int, s.replace(".", ":").split(":"))
```

上面的代码使用 `map` 将包含 `timedelta` 值的字符串输入转换为小时、分钟、秒和微秒的整数。如果接收到的字符串输入为 `05:01:23.023`，则使用 `replace` 和 `split` 方法将其转换为 `[05, 01, 23, 03]`。然后，`map` 函数将 `int()` 应用到每个元素上，返回一个迭代器，逐个产生列表成员转换为 `int` 的结果。

`map` 还接受在上述两个参数之后任意数量的可迭代对象作为参数。在这种情况下，这些可迭代对象的成员作为函数参数逐个传递。

```python
def multiply(x, y):
    return x * y
list1 = [1, 2, 3, 4]
list2 = [10, 20, 30, 40]

# 使用两个可迭代对象进行 map
result = map(multiply, list1, list2)
print(list(result))  # 输出：[10, 40, 90, 160]
```

`map` 操作的结果产生一个迭代器，依次产生 1*10（`list1` 和 `list2` 的第一个成员）作为第一个成员，然后是 2*20，3*30，等等。

### filter

`filter` 的签名如下：

*   `filter(*function*, *iterable*)`

与 `map` 类似，`filter` 接受一个函数和一个可迭代对象作为其参数。它从可迭代对象中构造一个迭代器，对于函数返回 `True` 的元素。它用于从可迭代对象中过滤元素。

在以下来自 `Pyspider` 库的代码中，`filter()` 函数用于从 `map()` 函数的结果中过滤掉 `None` 值：

```python
# 文件：pyspider/database/mongodb/taskdb.py
def status_count(self, project):
    if project not in self.projects:
        self._list_project()
    if project not in self.projects:
        return {}
    collection_name = self._collection_name(project)
    ...
    def _count_for_status(collection, status):
        total = collection.find({"status": status}).count()
        return {"total": total, "_id": status} if total else None
    c = self.database[collection_name]
    ret = filter(
        lambda x: x,
        map(
            lambda s: _count_for_status(c, s), [self.ACTIVE, self.SUCCESS, self.FAILED]
        ),
    )
    ...
```

`map()` 函数将 `_count_for_status(c, s)` 函数应用于列表 `[self.ACTIVE, self.SUCCESS, self.FAILED]` 中的每个元素。如果某个状态的总计数为零，则该函数返回 `None`。

`filter()` 函数与 `lambda` 函数 `lambda x: x` 一起使用。这过滤掉了 `map()` 函数中的任何 `None` 结果，只留下 `ret` 迭代器中状态计数不为零的计数。

## 函数内省

函数内省允许我们在运行时检查函数的各种属性。内省对于调试、构建开发工具和实现动态功能很有用。

### 访问函数签名

Python 中的 `inspect` 模块提供了一些工具来检查活动对象，包括函数。`inspect.signature()` 函数返回一个 `Signature` 对象，其中包含有关函数参数的信息。

```python
import inspect
def sample_function(x, y=2, *, z=3):
    pass
sig = inspect.signature(sample_function)
print(sig)

# 输出：(x, y=2, *, z=3)
for name, param in sig.parameters.items():
    print(f"{name}: {param.kind}, default={param.default}")

# 输出：
# x: POSITIONAL_OR_KEYWORD, default=
# y: POSITIONAL_OR_KEYWORD, default=2
# z: KEYWORD_ONLY, default=3
```

上面的代码片段使用签名对象动态获取有关 `sample_function` 参数的信息。

### 访问注解

参数类型和返回类型注解可以通过函数的 `__annotations__` 属性访问，它是一个字典，其中键是参数名称，值是注解。

```python
def annotated_function(x: int, y: str = "default") -> bool:
    return True
print(annotated_function.__annotations__)

# 输出：{'x': , 'y': , 'return': }
```

可以看到，函数的返回类型被添加到注解字典的 `return` 键中。

### 函数属性和文档字符串

每个函数都携带一组属性，可以提供有关其属性的信息。以下列出了一些属性：

*   `__name__`：函数的名称
*   `__qualname__`：一个有资格的名称，用于显示函数的作用域
*   `__module__`：定义函数的模块的名称
*   `__doc__`：包含函数的文档字符串，它作为函数体中的第一个未分配字符串编写

```python
def outer_function():
    def my_function():
        """这是一个简单的函数。"""
        pass
    print(my_function.__name__)  # 输出：'my_function'
    print(my_function.__qualname__)  # 输出：'outer_function..my_function'
    print(my_function.__module__)  # 输出：'__main__'
    print(my_function.__doc__)  # 输出：'这是一个简单的函数。'
outer_function()
```

## functools 模块

Python 中的 `functools` 模块是一组作用于或返回其他函数的高阶函数。在接下来的章节中，我们将探讨一些 `functools` 成员。

### partial

`functools` 模块中的 `partial` 函数允许我们冻结一个函数的一定数量的参数，并生成一个具有较少参数的新函数。

以下来自 `setuptools` 的代码使用 `partial` 从 `os.path.relpath` 创建了一个新的函数 `make_rel`：

```python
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

`os.path.relpath` 的签名如下：

*   `os.path.relpath(path, start=os.curdir)`

在给定的代码中，`functools.partial(os.path.relpath, start=dir)` 用于创建一个名为 `make_rel` 的新函数，该函数的行为类似于 `os.path.relpath` 函数，但 `start` 参数已预先设置为 `dir`。

当 `make_rel` 用一个文件调用时（例如，`make_rel(files[0])`），它返回从指定起始目录（即 `dir`）到文件的相对文件路径。

以下来自 `textual` 的代码使用 `partial` 将参数绑定到一个名为 `_animate` 的方法，以便它可以作为回调函数传递：

```python
# 文件：src/textual/_animator.py
class Animator:
    """一个对象，用于在一段时间内管理给定属性的更新。"""
    def animate(
        self,
        obj: object,
        attribute: str,
        value: Any,
        *,
        final_value: object = ...,
        duration: float | None = None,
        speed: float | None = None,
        easing: EasingFunction | str = DEFAULT_EASING,
        delay: float = 0.0,
        on_complete: CallbackType | None = None,
        level: AnimationLevel = "full",
    ) -> None:
        """将属性动画化到新值。
        参数：
            obj: 包含属性的对象。
            attribute: 属性的名称。
            value: 属性的目标值。
            final_value: 最终值，或省略号（...）表示与 `value` 相同。
            duration: 动画持续时间，或 `None` 表示使用速度。
            speed: 动画速度。
            easing: 缓动函数。
            delay: 延迟动画开始的时间（秒）。
            on_complete: 动画完成后运行的回调。
            level: 动画发生的最低级别（包含）。
        """
        animate_callback = partial(
            self._animate,
            obj,
            attribute,
            value,
            final_value=final_value,
            duration=duration,
            speed=speed,
            easing=easing,
            on_complete=on_complete,
            level=level,
        )
        if delay:
            self._complete_event.clear()
            self._scheduled[(id(obj), attribute)] = self.app.set_timer(
                delay, animate_callback
            )
        else:
            animate_callback()
```

在提供的代码中，`partial` 用于从 `self._animate` 方法创建一个新的函数 `animate_callback`。对于新函数，`obj`、`attribute`、`value`、`final_value`、`duration`、`speed`、`easing`、`on_complete` 和 `level` 参数是固定的。当调用 `animate_callback` 时，它不需要任何参数，因为它们已经由 `partial` 提供。

新创建的函数用作定时器的回调。当定时器到期时，它调用函数而不传递任何参数。通过使用 `partial`，必要的参数提前提供。

### partialmethod

`functools` 模块中的 `partialmethod` 允许我们通过冻结现有方法定义的参数来创建新方法。它与 `partial` 不同，因为 `partialmethod` 的输出设计为用作方法定义，而不是直接可调用的。

以下来自 `aim`（一个实验跟踪库）的示例使用 `partialmethod` 从现有函数 `_log_message` 定义新方法：

```python
# 文件：aim/sdk/run.py
class BasicRun(BaseRun, StructuredRunMixin):
    ...

    # 日志 API
    def _log_message(self, level: int, msg: str, **params):
        frame_info = getframeinfo(currentframe().f_back)
        logger_info = (frame_info.filename, frame_info.lineno)
        self.track(
            LogRecord(msg, level, logger_info=logger_info, **params),
            name="__log_records",
        )
        block = level > logging.WARNING
        self._checkins.check_in(flag_name="new_logs", block=block)
    log_error = partialmethod(_log_message, logging.ERROR)
    log_warning = partialmethod(_log_message, logging.WARNING)
    log_info = partialmethod(_log_message, logging.INFO)
    log_debug = partialmethod(_log_message, logging.DEBUG)
```

在这里，`partialmethod` 用于定义如 `log_error` 之类的函数，其中第一个参数（`level`）被固定为提供的 `logging.ERROR` 级别。

### lru_cache

`lru_cache` 是一个内存缓存装饰器，用于缓存昂贵的函数调用。当同一个参数多次调用耗时或 I/O 密集型函数时，它可以用来加速操作。

最大缓存大小可以通过 `maxsize` 参数传递。"LRU" 代表最近最少使用，表示当缓存满时，缓存策略会首先移除最少访问的项。

以下是从 `Wagtail` 的片段中，`lru_cache` 用于缓存 `get_content_languages` 和 `get_supported_content_language_variant` 函数的结果：

```python
# 文件：wagtail/coreutils.py
@functools.lru_cache(maxsize=None)
def get_content_languages():
    """
    将 settings.WAGTAIL_CONTENT_LANGUAGES 缓存到一个字典中，以便通过键轻松查找。
    """
    content_languages = getattr(settings, "WAGTAIL_CONTENT_LANGUAGES", None)
    languages = dict(settings.LANGUAGES)
    if content_languages is None:
        # 默认为基于 LANGUAGE_CODE 的单个语言
        default_language_code = get_supported_language_variant(settings.LANGUAGE_CODE)
        ...
    # 检查每个内容语言是否在 LANGUAGES 中
    for language_code, name in content_languages:
        if language_code not in languages:
            raise ImproperlyConfigured(
                "The language {} is specified in WAGTAIL_CONTENT_LANGUAGES but not LANGUAGES. "
                "WAGTAIL_CONTENT_LANGUAGES 必须是 LANGUAGES 的子集。".format(
                    language_code
                )
            )
    return dict(content_languages)

@functools.lru_cache(maxsize=1000)
def get_supported_content_language_variant(lang_code, strict=False):
    """
    返回在支持的语言中列出的语言代码，可能选择一个更通用的变体。如果没有找到，则引发 LookupError。
    如果 `strict` 为 False（默认值），当找不到语言代码及其通用变体时，将查找特定国家的变体。
    lru_cache 应该有一个最大大小以防止内存耗尽攻击，因为提供的语言代码来自用户的 HTTP 请求。另请参阅。
    """
    if lang_code:
        # 如果 'fr-ca' 不受支持，则尝试特殊的回退或仅语言 'fr'。
        possible_lang_codes = [lang_code]
        try:
            possible_lang_codes.extend(LANG_INFO[lang_code]["fallback"])
        except KeyError:
            pass
        generic_lang_code = lang_code.split("-")[0]
        possible_lang_codes.append(generic_lang_code)
        supported_lang_codes = get_content_languages()
        for code in possible_lang_codes:
            if code in supported_lang_codes and check_for_language(code):
                return code
        if not strict:
            # 如果 fr-fr 不受支持，则尝试 fr-ca。
            for supported_code in supported_lang_codes:
                if supported_code.startswith(generic_lang_code + "-"):
                    return supported_code
    raise LookupError(lang_code)
```

在 `get_content_languages` 函数中，`maxsize` 设置为 `None`。由于该函数不接受任何参数，因此缓存中最多只有一个条目，因为不可能有参数组合。

在 `get_supported_content_language_variant` 函数中，`lru_cache` 用于缓存语言变体数据，并在多个用户提供相同语言代码请求支持的语言变体时重用结果。在这里，`maxsize` 设置为 1000 以防止内存耗尽攻击。这是因为该函数处理的语言代码来自用户端的 HTTP 请求，攻击者可能会发送大量唯一语言代码，试图耗尽服务器的内存。

当使用 `lru_cache` 时，应注意以下几点：

*   传递给函数的位置参数和关键字参数应该是可哈希的，以便缓存可以工作，因为使用字典来存储缓存的输出。
*   应谨慎选择 `max_size`，以防止缓存过大时系统内存过载。
*   缓存可能将不同的参数模式视为不同的。`f(a=0, b=1)` 和 `f(b=1, a=0)` 在关键字参数顺序上不同，可能有两个单独的缓存条目。

`functools` 模块还有一个简单的 `cache()` 函数，其行为与 `lru_cache(max_size=None)` 相当。

## Python函数相关功能

### cached_property

`cached_property` 装饰器是在 Python 3.8 中作为 `functools` 模块的一部分引入的。它用于创建属性（从类的类方法），其值只计算一次，然后缓存以供后续使用。

这种缓存方法对于需要昂贵计算任务或数据检索操作的属性很有用，当访问时，这种计算只需要对每个对象实例执行一次。

以下是从 `mkdocs` 的片段中，`cached_property` 用于缓存其一些属性方法：

```python
# 文件：mkdocs/structure/files.py
class File:
    """
    一个 MkDocs 文件对象。
    """
    src_dir: str | None
    """源文件起源的顶级目录的 OS 路径。假设为 *docs_dir*；对于生成的文件不填充。"""
    dest_dir: str
    """文件应复制到的目标目录（顶级 site_dir）的 OS 路径。"""
    def _get_url(self, use_directory_urls: bool | None = None) -> str:
        """软弃用，不要使用。"""
        url = self.dest_uri
        dirname, filename = posixpath.split(url)
        if use_directory_urls is None:
            use_directory_urls = self.use_directory_urls
        if use_directory_urls and filename == "index.html":
            url = (dirname or ".") + "/"
            return urlquote(url)
    url = cached_property(_get_url)
    """目标文件相对于目标目录的 URI 作为字符串。"""
    @cached_property
    def abs_src_path(self) -> str | None:
        """
        源文件的绝对具体路径。在 Windows 上将使用反斜杠。
        注意：不要使用此路径来读取文件，请首选 `content_bytes`/`content_string`。
        """
        if self.src_dir is None:
            return None
        return os.path.normpath(os.path.join(self.src_dir, self.src_uri))
    @cached_property
    def abs_dest_path(self) -> str:
        """
        目标文件的绝对具体路径。在 Windows 上将使用反斜杠。"""
        return os.path.normpath(os.path.join(self.dest_dir, self.dest_uri))
```

在该片段中，`url`、`abs_src_path` 和 `abs_dest_path` 是缓存的属性。这是因为，按照设计，用于这些属性计算的属性在 `File` 对象中不期望会改变。因此，使用 `cached_property` 将有助于避免每次访问属性时都进行计算过程。

### total_ordering

当我们需要在自定义类上支持比较相关（相等检查、排序等）操作时，我们可能需要实现类的丰富比较运算符。`total_ordering` 装饰器简化了类中排序方法的实现。它提供了一种方法，通过仅定义两个方法（`__eq__` 方法和另一个方法，如 `__lt__`、`__le__`、`__gt__` 或 `__ge__`）来定义所有比较操作。这避免了需要显式定义每个比较方法。

以下是从 `quay` 的示例中，`DataType` 类只定义了两个比较方法 `__eq__` 和 `__lt__`：

```python
# 文件：quay/data/registry_model/datatype.py
def datatype(name, static_fields):
    """
    定义一个将表示数据库中的行的基类，以抽象形式。
    """
    @total_ordering
    class DataType(object):
        __name__ = name
        def __init__(self, **kwargs):
            self._db_id = kwargs.pop("db_id", None)
            self._inputs = kwargs.pop("inputs", None)
            self._fields = kwargs
            for name in static_fields:
                assert name in self._fields, "Missing field %s" % name
        def __eq__(self, other):
            return self._db_id == other._db_id
        def __lt__(self, other):
            return self._db_id < other._db_id
        ...
    return DataType
```

`DataType` 类使用 `total_ordering` 装饰器装饰，装饰器将提供其余的比较方法。

### reduce

`functools`模块中的`reduce`函数允许我们将特定的函数应用于可迭代对象中的所有项，以将其缩减为单个值。

`reduce`具有以下语法：

*   `reduce(function, iterable[, initializer])`

`reduce`通过每次从`iterable`中取出两个项目并应用`function`来工作，然后使用结果与`iterable`中的下一个项目一起，重复此过程，直到所有项目都已处理。

如果存在可选的`initializer`，则将其放置在`iterable`的项目之前进行计算。

在以下来自`redash`的片段中，`reduce`函数用于检查用户是否具有所有必需的权限：

```python
# 文件：redash/models/users.py
from functools import reduce
class PermissionsCheckMixin(object):
    def has_permission(self, permission):
        return self.has_permissions((permission,))
    def has_permissions(self, permissions):
        has_permissions = reduce(
            lambda a, b: a and b,
            [permission in self.permissions for permission in permissions],
            True,
        )
        return has_permissions
```

要传递给`reduce`的可迭代对象是通过使用列表推导式创建的，生成一个布尔值列表。每个布尔值指示特定权限是否包含在`self.permissions`中。

`reduce`应用一个 lambda 函数（`lambda a, b: a and b`），在每个元素对之间执行逻辑与操作。这确保了最终结果仅在列表中的所有项目都是`True`时为`True`。使用`initializer`值`True`来启动缩减过程。这是因为如果`permissions`为空，缩减的结果在逻辑上应该是`True`（即，不需要权限意味着不需要检查权限）。

### singledispatch

`singledispatch`装饰器允许我们在 Python 中实现函数重载。它允许我们定义根据接收到的第一个参数的类型而表现不同的函数。

当一个函数被`@singledispatch`装饰时，它被转换为一个通用函数。这个基本函数处理默认情况。然后我们可以通过使用通用函数的`register()`方法添加其他情况，将其他类型与其他函数关联起来。

以下来自`OpenMetaData`的片段使用`singledispatch`来为不同类型的数据库连接初始化 SSL：

```python
# 文件：OpenMetaData/ingestion/src/metadata/utils/ssl_manager.py
from functools import singledispatch
@singledispatch
def check_ssl_and_init(_):
    return None
@check_ssl_and_init.register(MysqlConnection)
@check_ssl_and_init.register(DorisConnection)
def _(connection):
    service_connection = cast(Union[MysqlConnection, DorisConnection], connection)
    ssl: Optional[verifySSLConfig.SslConfig] = service_connection.sslConfig
    if ssl and (
        ssl.__root__.caCertificate or ssl.__root__.sslCertificate or ssl.__root__.sslKey
    ):
        return SSLManager(
            ca=ssl.__root__.caCertificate,
            cert=ssl.__root__.sslCertificate,
            key=ssl.__root__.sslKey,
        )
    return None
@check_ssl_and_init.register(PostgresConnection)
@check_ssl_and_init.register(RedshiftConnection)
@check_ssl_and_init.register(GreenplumConnection)
def _(connection):
    connection = cast(
        Union[PostgresConnection, RedshiftConnection, GreenplumConnection],
        connection,
    )
    if connection.sslMode:
        return SSLManager(
            ca=connection.sslConfig.__root__.caCertificate
            if connection.sslConfig
            else None
        )
    return None
```

在这里，通用函数是`check_ssl_and_init`。根据第一个参数（表示数据库连接类）定义了两个变体。由于不同的数据库类有不同的存储 SSL 属性的方式，这里的重载有助于将类似连接类分组在一起，并根据连接类类型调用`check_ssl_and_init`。

对于类型注解的函数，我们可以省略在`register`装饰器中指定第一个参数的类型，并且它将从这个注解中推断出来。

### singledispatchmethod

`@singledispatchmethod`装饰器，自 Python 3.8 引入，扩展了`@singledispatch`的功能，使其适用于类方法。

以下来自`OpenMetaData`的示例使用`singledispatchmethod`根据`self`之后的下一个参数（在这种情况下为`connection`）重载函数：

```python
# 文件：OpenMetaData/ingestion/src/metadata/utils/ssl_manager.py
class SSLManager:
    "SSL Manager to manage SSL certificates for service connections"
    ...
    @singledispatchmethod
    def setup_ssl(self, connection):
        raise NotImplementedError(f"Connection {type(connection)} type not supported")
    @setup_ssl.register(MysqlConnection)
    @setup_ssl.register(DorisConnection)
    def _(self, connection):
        # Use the temporary file paths for SSL configuration
        connection = cast(Union[MysqlConnection, DorisConnection], connection)
        connection.connectionArguments = (
            connection.connectionArguments or init_empty_connection_arguments()
        )
        ssl_args = connection.connectionArguments.__root__.get("ssl", {})
        if connection.sslConfig.__root__.caCertificate:
            ssl_args["ssl_ca"] = self.ca_file_path
        if connection.sslConfig.__root__.sslCertificate:
            ssl_args["ssl_cert"] = self.cert_file_path
        if connection.sslConfig.__root__.sslKey:
            ssl_args["ssl_key"] = self.key_file_path
        connection.connectionArguments.__root__["ssl"] = ssl_args
        return connection
    @setup_ssl.register(QlikSenseConnection)
    def _(self, connection):
        return {
            "ca_certs": self.ca_file_path,
            "certfile": self.cert_file_path,
            "keyfile": self.key_file_path,
            "check_hostname": connection.validateHostName,
        }
    @setup_ssl.register(KafkaConnection)
    def _(self, connection):
        connection = cast(KafkaConnection, connection)
        connection.schemaRegistryConfig["ssl.ca.location"] = self.ca_file_path
        connection.schemaRegistryConfig["ssl.key.location"] = self.key_file_path
        connection.schemaRegistryConfig[
            "ssl.certificate.location"
        ] = self.cert_file_path
        return connection
```

在这种情况下，`SSLManager`类的`setup_ssl`方法被重写。与`singledispatch`的示例类似，分派基于`connection`参数，该参数接收用于 SSL 设置的数据库连接类。

## 结论

在本章中，我们探讨了与 Python 函数相关的各种功能/概念。我们探讨了高阶函数、嵌套函数和函数内省、参数打包和解包等概念。我们还了解了`functools`模块提供的某些有用的高阶函数。

此外，在接下来的章节中，我们将看到更多与函数密切相关的内容。

1.  第9章：装饰器是 Python 中（通常）特殊的函数，可以修改其他函数或方法的行为。
2.  第12章：涵盖生成器：生成器是使用`yield`语句创建可迭代的特殊状态函数。