# 2. 元组

上一章介绍了列表，它是用于存储同质数据的可变序列。元组是不可变序列。这意味着，像列表一样，它们支持使用整数索引进行项访问。它们也支持成员检查、迭代和长度检查，因为所有序列都是集合的超集。

它们可以存储异构数据，通常用于此目的。以下是一个内置的`enumerate`函数的示例。它返回一个迭代器，从输入可迭代对象生成包含项的索引和项的元组：

```python
colors = ["red", "green", "blue"]
print(list(enumerate(colors)))

# 输出：[(0, 'red'), (1, 'green'), (2, 'blue')]
```

在本章中，我们将探讨各种元组操作和用法示例。

## 初始化元组

元组可以通过指定逗号分隔的成员值或使用`tuple`构造函数从可迭代对象初始化。括号（`()`）可以用于初始化空元组。可选地，括号可以用于包装元组成员，以增强可读性。

```python
empty = ()
print(type(empty))  # 输出：<class 'tuple'>
numbers = tuple(range(10))  # 从可迭代对象创建元组
print(numbers)  # 输出：(0, 1, 2, 3, 4, 5, 6, 7, 8, 9)
student_data = 1, "John", "PhD", 2024
print(type(student_data))  # 输出：<class 'tuple'>
print(student_data == 1, "John", "PhD", 2024)  # 输出：False John PhD 2024

# 上述表达式中的元组应该用括号括起来才能得到预期的行为。
print(student_data == (1, "John", "PhD", 2024))  # 输出：True
singleton = (1)
print(type(singleton))  # 输出：<class 'int'>

# 括号也用于表示表达式的优先级。

# 这使得单元素元组成为一个特殊情况，并且它们应该有一个尾随逗号。
singleton = (1,)  # 等价于 singleton = 1,
print(type(singleton))  # 输出：<class 'tuple'>
```

注意单元素元组所需的特殊语法。单元素元组可以创建为`1,`或`(1,)`。Python 默认将逗号分隔的值视为元组，这简化了诸如从函数返回多个值等用例。

## 不可变性

元组是不可变的，当尝试修改时将引发错误。

```python
card_pack = (3, 5, 7)
card_pack[1] = 10

# 错误输出：

#   File "...\mutate.py", line 3, in <module>

#     card_pack[1] = 10

#     ~~~~~~~~~^^^

# TypeError: 'tuple' object does not support item assignment
```

元组为其成员存储一个引用，并不创建副本。在处理容器类型作为元组成员时，这一点应该牢记在心。

```python
guest_list = ["G1", "G2"]  # 客人列表（ID）
menu_items = ["M3", "M7", "M6"]  # 菜单项目列表（ID）
party_plan = (guest_list, menu_items)
print(f"{party_plan=}")  # 输出：party_plan=(['G1', 'G2'], ['M3', 'M7', 'M6'])
guest_list.clear()
print(f"{party_plan=}")  # 输出：party_plan=([], ['M3', 'M7', 'M6'])
print(f"{id(party_plan[0])=}")  # id(party_plan[0])=2917449798848
print(f"{id(guest_list)=}")  # id(guest_list)=2917449798848
```

对`guest_list`的更改也会反映在`party_plan`元组上。可以看出，`guest_list`和`party_plan[0]`都指向内存中的同一位置，因为它们返回的`id`值相同。

## 列表与元组

元组和列表在支持索引、切片和迭代方面相似。然而，它们之间的主要区别在于元组是不可变的，这意味着其值在初始化后不能更改，这使得它们非常适合在初始化后不应修改值序列的使用场景。

*来自 Python 文档*：

*   尽管元组可能看起来与列表相似，但它们通常用于不同的场景和目的。元组是不可变的，通常包含一个异构元素序列，这些元素通过解包（参见本节后面的内容）或索引（或甚至通过属性，在命名元组的情况下）访问。列表是可变的，其元素通常是同质的，并且通过遍历列表访问。

与列表相比，元组的初始化速度更快。对于数据访问，它们都有可比较的访问时间。

```python
import sys
import timeit
tuple_inst_time = timeit.timeit("x=(1,2,3,4,5)", number=1000000)
list_inst_time = timeit.timeit("y=[1,2,3,4,5]", number=1000000)
print("Tuple Instantiation Time:", tuple_inst_time)
print("List Instantiation Time:", list_inst_time)

# 输出：

# Tuple Instantiation Time: 0.008451200000000006

# List Instantiation Time: 0.034034
```

此外，元组在内存中占用的空间更少。

```python
my_list = [i for i in range(100)]
my_tuple = tuple(i for i in range(100))
print("List memory usage:", sys.getsizeof(my_list))
print("Tuple memory usage:", sys.getsizeof(my_tuple))

# 输出：

# List memory usage: 920

# Tuple memory usage: 840
```

列表占用更多内存，因为它们为了使追加操作更高效而进行了过度分配。

总结来说，当数据完整性、性能和可哈希性是优先考虑的因素时，应选择元组。我们将在本章后面关于哈希性的部分看到更多内容，其中我们将使用元组作为字典键。

*   元组支持与列表类似的切片操作和索引。有关各种切片操作的示例，请参阅第 1 章中的“切片”部分（列表切片）。

## 元组打包和解包

### 元组打包

元组打包是 Python 的一个特性，它将多个值打包到一个元组中。它在函数返回多个值的返回语句中很常见。

```python
def function(*args):
    print(f"{type(args)=}")
    return 1, True
result = function(1, 2, 3)
print(f"{type(result)=}")

# 输出：

# type(args)=<class 'tuple'>

# type(result)=<class 'tuple'>
```

可以向函数提供任意数量的位置参数，这些参数将被打包到`args`元组中。

这种用法在包装函数中很常见，例如装饰器，其中中间件将向包装函数提供参数。下面的代码片段来自 CPython 的`functools`模块：

```python
# 文件：CPython/Lib/functools.py
def _lru_cache_wrapper(user_function, maxsize, typed, _CacheInfo):

    # 所有 lru 缓存实例共享的常量：
    sentinel = object()          # 用于指示缓存未命中时的唯一对象
    make_key = _make_key         # 从函数参数构建键
    PREV, NEXT, KEY, RESULT = 0, 1, 2, 3   # 链接字段的名称
    cache = {}
    hits = misses = 0
    ...
    if maxsize == 0:
        def wrapper(*args, **kwds):

            # 不进行缓存 - 只更新统计信息
            nonlocal misses
            misses += 1
            result = user_function(*args, **kwds)
            return result
        ...
```

这是一个用于`lru_cache`的包装函数，由`functools`模块提供，它调用装饰的/包装的函数，并在返回之前在缓存中更新调用结果。

### 元组解包

元组解包允许我们以可读和方便的方式将每个元组成员分配给单独的变量。

#### 可变长度赋值

以下来自 Pyglet 的示例展示了如何解包`color`元组：

```python
# 文件：pyglet/text/__init__.py
class DocumentLabel(layout.TextLayout):
    @property
    def color(self):
        """文本颜色。
        颜色是一个 RGBA 组件的 4 元组，每个组件的范围是[0, 255]。
        :type: (int, int, int, int)
        """
        return self.document.get_style("color")

    @color.setter
    def color(self, color):
        r, g, b, *a = color
        color = r, g, b, a[0] if a else 255
        self.document.set_style(0, len(self.document.text), {"color": color})
```

`color`元组可能包含三个或四个元素。表示透明度/不透明度的第四个元素可以省略。

在所有情况下，变量`r`、`g`和`b`都将获取相应的颜色值。

*   如果元组中存在 alpha 元素，`a`将是一个包含 alpha 值的单元素列表。
*   如果元组只有三个元素，`a`将变成一个空列表。

```python
r, g, b, *a = (255, 255, 255)
print(a)  # 输出：[]
r, g, b, *a = (255, 255, 255, 0)
print(a)  # 输出：[0]
r, g, b, *a = (255, 255, 255, 0, 100)
print(a)  # 输出：[0, 100]
```

该示例展示了可变长度赋值。在这里，元组元素被解包，元组元素的总数可以变化。

这可以扩展到其他用例，例如获取元组的最后一个成员或第一个和最后一个成员，如下所示：

```python
data = (1, 2, 3, 4, 5)
*_, last = data
print(last)  # 输出：5
first, *_, last = data
print(first, last)  # 输出：1 5
first, second, *_, last = data
print(first, second, last)  # 输出：1 2 5
```

这种方式，解包允许我们从元组中解包所需的成员。

#### 循环中的解包

以下来自`node`运行时的代码片段展示了元组解包及其作为循环变量的用法：

```python
# 文件：node/tools/install.py
def package_files(action, name, bins):
    target_path = 'lib/node_modules/' + name + '/'
    ...
    root = 'deps/' + name
    for dirname, subdirs, basenames in os.walk(root, topdown=True):
        subdirs[:] = [subdir for subdir in subdirs if subdir != 'test']
        paths = [os.path.join(dirname, basename) for basename in basenames]
        ...
```

`os.walk`函数返回一个三成员元组（`dirpath`、`dirnames`、`filenames`）。这个元组在每个迭代中解包到`dirname`、`subdirs`和`basenames`变量中。

#### 忽略值

按照惯例，下划线用于在代码中表示忽略的值。虽然它们是有效的变量名，并且像任何其他变量一样存储分配的值，但下划线也用于元组解包中，以表示忽略的值。

以下 Flask 代码使用下划线`_`忽略分区元素值：

```python
# 文件：src/flask/app.py
def run(
    self,
    host: str | None = None,
    port: int | None = None,
    debug: bool | None = None,
    load_dotenv: bool = True,
    **options: t.Any,
) -> None:
    ...
    server_name = self.config.get("SERVER_NAME")
    sn_host, _, sn_port = server_name.partition(":")
    ...
```

这种模式通常与字符串的`partition`方法一起使用，该方法返回三个元素的元组作为其输出。

```python
server_name = "localhost:5000"
print(server_name.partition(":"))  # 输出：('localhost', ':', '5000')
server_name = "localhost"
print(server_name.partition(":"))  # 输出：('localhost', '', '')
server_name = ""
print(server_name.partition(":"))  # 输出：('', '', '')
server_name = "localhost:5000:invalid"
print(server_name.partition(":"))  # 输出：('localhost', ':', '5000:invalid')
```

在 Flask 的示例中，服务器主机名和端口号从分区元组中解包，分隔符（`:`）被忽略。

*   解包不仅限于元组。虽然解包通常与元组一起使用，但它可以推广到任何可迭代对象。

## 比较和排序

元组按字典序逐元素比较。当发现两个元素相等时，比较继续到下一个元素，直到找到不等式。

由于这个特性，它们在各种比较操作中非常有用。

### 版本检查

示例 1: TensorFlow

```
# 文件：tensorflow/python/types/core.py
import sys
if sys.version_info >= (3, 8):
    from typing import Protocol
    from typing import runtime_checkable
else:
    from typing_extensions import Protocol
    from typing_extensions import runtime_checkable
```

`Protocol` 类和 `runtime_checkable` 装饰器是从 Python 3.8 开始添加到 `typing` 模块的。对于早期版本，它们应从 `typing_extensions` 库导入。

`sys.version_info` 返回一个包含版本号五个组件的元组：主要版本、次要版本、微版本、发布级别和序列（对应于 Python 2.0 的版本 `info` 值为 `(2, 0, 0, 'final', 0)`）。此元组与元组 `(3, 8)` 进行比较，以从正确的源导入 `Protocol` 和 `runtime_checkable`。

示例 2: Django

```
# 文件：django/db/backends/mysql/features.py
class DatabaseFeatures(BaseDatabaseFeatures):
    @cached_property
    def has_select_for_update_skip_locked(self):
        if self.connection.mysql_is_mariadb:
            return self.connection.mysql_version >= (10, 6)
        return True

    @cached_property
    def supports_explain_analyze(self):
        return self.connection.mysql_is_mariadb or self.connection.mysql_version >= (
            8,
            0,
            18,
        )
```

Django 使用类似的版本检查来确定基于连接的数据库版本支持的特性。

### 作为排序键

比较行为使元组适合用作排序键。

```
# 文件：tensorflow/python/tools/api/generator/create_python_api.py
def get_canonical_import(import_set):
    """从一组可能的符号来源中获取单个导入。
    一个符号可能来自多个地方，因为它正在导入和重新导出。为了简化 API 变更，我们始终为相同的模块使用相同的导入，并根据优先级和字母顺序进行偏好。
    参数：
        import_set: (set) 提供相同符号的导入。这是一个形式为 (导入，优先级) 的元组集合。我们希望选择具有最高优先级的导入。
    """

    # 这里我们按优先级（较高的优先级）排序，然后按导入字符串字母顺序排序。
    import_list = sorted(
        import_set,
        key=lambda imp_and_priority: (-imp_and_priority[1], imp_and_priority[0]),
    )
    return import_list[0][0]
```

`import_set` 参数是一个形式为 `(导入, 优先级)` 的元组集合。TensorFlow 中的上述代码片段使用元组在键 lambda 函数中排序导入，根据优先级（降序）然后按名称排序。

### 排序元组

由于元组是不可变的，因此没有元组的就地排序解决方案。应使用内置的 `sorted` 函数对元组进行排序。`sorted` 返回一个列表，其中包含按顺序从元组中排序的值。

```
# 文件：mars/tensor/merge/concatenate.py
def _norm_axis(axis):
    if isinstance(axis, int):
        return axis, True
    if isinstance(axis, Iterable):
        axis = sorted(tuple(axis))
        if len(axis) == 1:
            return axis[0], True
    return axis, False
...
```

在需要排序元组的情况下，`sorted` 的返回值应显式地使用 `tuple` 构造函数转换为元组。

## 元组作为字典键

元组的不可变性质使其可哈希。它们可以很容易地用作字典键。

```
landmark_map = {}

# GPS 坐标作为元组 (纬度, 经度)
coordinates_key = (27.1751, 78.0421)
coordinates_key_hash = hash(coordinates_key)
print(f"{coordinates_key_hash=}")  # 输出：coordinates_key_hash=-6404387799400299302
landmark_map[coordinates_key] = "泰姬陵"
```

`coordinates_key` 元组可以用作 `landmark_map` 字典的键。

但是，具有可变成员的元组的情况不同。

```
student_club_membership_status = {}
student_info = ("Alex", ["Chess Club", "Science Club"])
try:
    student_club_membership_status[student_info] = "Active Member"
except TypeError as e:
    print(f"{e=}")  # 输出：e=TypeError("不可哈希的类型：'list'")
```

为了使元组可哈希，其成员也应该是可哈希的。具有可变成员的元组用作字典键时会导致错误。

以下 Django 的示例显示了使用元组作为缓存键的缓存实现：

```
# 文件：django/utils/formats.py

# _format_cache 是从 (格式类型，语言) 到格式字符串的映射。
# 通过使用缓存，可以避免重复运行 get_format_modules。
_format_cache = {}

def get_format(format_type, lang=None, use_l10n=None):
    """
    对于特定的格式类型，返回当前语言（区域设置）的格式。默认为设置中的格式。
    format_type 是格式的名称，例如 'DATE_FORMAT'。
    """
    ...
    format_type = str(format_type)  # format_type 可能是延迟的。
    cache_key = (format_type, lang)
    try:
        return _format_cache[cache_key]
    except KeyError:
        pass

    # 请求的 format_type 尚未缓存。
    ...
    val = None
    if use_l10n:
        for module in get_format_modules(lang):
            val = getattr(module, format_type, None)
            if val is not None:
                break
    ...
    _format_cache[cache_key] = val
    return val
```

当调用 `get_format` 函数时，它最初检查字典 `_format_cache` 是否存在与请求的 `cache_key` 对应的成员，其中 `cache_key` 是元组 `(format_type, lang)`。如果找不到键，则计算 `format_type` 值，将其添加到缓存中，并返回。

## namedtuple (collections.namedtuple)

元组通常用于存储异构数据。在某些情况下，通过名称访问属性会更方便。`collections` 模块中的 `namedtuple` 可以在这种情况下使用。

`namedtuple` 的签名如下：

```
collections.namedtuple(typename, field_names, *, rename=False, defaults=None, module=None)
```

如果将 `rename` 参数设置为 `True`，任何无效的字段名称都将自动替换为位置名称。`defaults` 参数可以设置为 `None` 或默认值的可迭代对象。需要注意的是，具有默认值的字段必须位于任何没有默认值的字段之后。这是因为默认值应用于最右侧的参数。

Python 的 `dis` 模块包含一个名为 `Positions` 的 `namedtuple`：

```
# 文件：cpython/Lib/dis.py
Positions = collections.namedtuple(
    'Positions',
    [
        'lineno',
        'end_lineno',
        'col_offset',
        'end_col_offset',
    ],
    defaults=[None] * 4
)
```

此 `namedtuple` 被填充并添加到由 `inspect` 模块返回的帧信息中的 `positions` 属性：

```
import inspect

def get_frame_info():
    frame = inspect.currentframe()
    return inspect.getframeinfo(frame)

current_frame_info = get_frame_info()
position = current_frame_info.positions
print(f"行号: {position.lineno}")
print(f"结束行号: {position[1]}")
print(f"列偏移: {position.col_offset}")
print(f"结束列偏移: {position[3]}")

# 行号: 6
# 结束行号: 7
# 列偏移: 12
# 结束列偏移: 31
```

如上例所示，`namedtuple` 属性可以通过命名属性以及索引访问。在上面的代码片段中，`position` `namedtuple` 存储了 `inspect.getframeinfo` 函数调用中的位置（行号、列偏移）。

### typing.NamedTuple

`typing.NamedTuple` 是 `namedtuple` 的类型注解版本。其定义遵循继承模型。

```
from typing import NamedTuple

class Product(NamedTuple):
    name: str
    category: str
    price: float = 0.0  # 默认价格
    stock: int = 0      # 默认可用库存
```

上述 `collections.namedtuple` 的等效定义如下：

```
from collections import namedtuple
Product = namedtuple('Product', 'name category price stock', defaults=[0.0, 0])
```

以下示例来自神经网络智能库，展示了如何使用 `NamedTuple` 存储算法元数据：

```
# 文件：nni/tools/package_utils/common.py
from typing import NamedTuple
from typing_extensions import Literal

class AlgoMeta(NamedTuple):
    name: str
    alias: str | None
    class_name: str | None
    accept_class_args: bool
    class_args: dict | None
    validator_class_name: str | None
    algo_type: Literal["tuner", "assessor"]
    is_advisor: bool
    is_builtin: bool
    nni_version: str | None

    @staticmethod
    def load(
        meta: dict, algo_type: Literal["tuner", "assessor", "advisor"] | None = None
    ) -> AlgoMeta:
        if algo_type is None:
            algo_type = meta["algoType"]  # type: ignore
        return AlgoMeta(
            name=meta["builtinName"],
            alias=meta.get("alias"),
            class_name=meta["className"],
            accept_class_args=meta.get("acceptClassArgs", True),
            class_args=meta.get("classArgs"),
            validator_class_name=meta.get("classArgsValidator"),
            algo_type=("assessor" if algo_type == "assessor" else "tuner"),
            is_advisor=meta.get("isAdvisor", algo_type == "advisor"),
            is_builtin=(meta.get("source") == "nni"),
            nni_version=meta.get("nniVersion"),
        )
```

此 `NamedTuple` 用于以下示例，从配置文件加载算法并返回其元数据：

```
# 文件：nni/tools/package_utils/config_manager.py
def _load_config_file(path):
    with open(path, encoding="utf_8") as f:
        config = yaml.safe_load(f)
    algos = []
    for algo_type in ["tuner", "assessor", "advisor"]:
        for algo in config.get(algo_type + "s", []):
            algos.append(AlgoMeta.load(algo, algo_type))  # type: ignore
    return algos
```

在此处使用 `NamedTuple` 可确保在运行时不会修改存储在 `algo` 列表中的 `AlgoMeta` 对象。

从上述示例中明显可以看出，`NamedTuple` 可能看起来与数据类相似。尽管外观相似，但数据类与命名元组相比是可变的，更可定制（以及更重），这使得数据类在与其他程序部分传递数据时更加稳定。

## 结论

元组是 Python 中一个基本的数据结构，以其不可变性而闻名。它们可以像列表一样索引和迭代，但与列表不同，因为它们的不可变性。这种不可变性使得元组成为存储必须保持恒定数据的可靠选择，确保在程序的不同部分传递数据时的稳定性和一致性。元组的不可变性允许它们可哈希，因此适合用作字典中的键。

此外，元组支持比较操作，这对于数据排序和组织任务是有利的。在 Python 中比较元组时，是按元素逐个比较的，这对于结构化数据比较特别有效。

Python 通过命名元组进一步扩展了元组的实用性，命名元组提供了更清晰、更易于阅读的代码，尤其是在元组包含许多元素或具有复杂结构的情况下。命名元组允许通过名称访问元素，从而降低了出错的可能性，并提高了代码的可维护性。