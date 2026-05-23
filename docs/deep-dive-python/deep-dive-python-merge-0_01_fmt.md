# 1. 列表

`list` 是一个可变序列，可以存储异构数据。在 Python 中，列表是基本的和特殊的；Python 有其创建列表的专用语法糖——列表推导式，我们将在详细探讨。

Python 中 `list` 类的一个有趣方面是其命名约定。尽管它是一个类，但其命名采用小写，遵循与函数更常见的模式。这种命名风格与其他基本 Python 类（如 `tuple` 和 `str`）保持一致，符合 Python 内置的一般约定，这些内置通常采用小写。这种跨内置类型的连续小写命名强调了 Python 对简单性和可读性的重视。

## 初始化空列表

我们可以使用方括号 (`[]`) 或调用 `list()` 构造函数来初始化空列表。在这些方法中，使用方括号语法更快。

基准测试初始化空列表所需的时间：

*   `dis` 模块生成的输出提供了 Python 字节码指令的可读表示。

```python
import timeit
import dis

# 使用方括号
time1 = timeit.timeit("[]", number=1000000)

# 使用 list() 构造函数
time2 = timeit.timeit("list()", number=1000000)
print("使用 []:", time1)  # 输出: 使用 []: 0.013635800000000003
print("使用 list():", time2)  # 输出: 使用 list(): 0.0319226
dis.dis("[]")
"""
1           0 BUILD_LIST               0
2 RETURN_VALUE
"""
dis.dis("list()")
"""
1           0 LOAD_NAME                0 (list)
2 CALL_FUNCTION            0
4 RETURN_VALUE
"""
```

在这里，我们可以看到每个初始化语句的反汇编代码。

可以看出，方括号语法更优化，无需加载和调用 `list` 构造函数。这证明了其更高的性能。尽管创建空列表时较慢，但 `list()` 构造函数在从可迭代对象使用 `list(iterable)` 构造列表时很有用。

## 索引

由于列表索引从 0 开始，对于名为 `lst` 的列表，`lst[0]` 将返回列表的第一个成员。要从列表的末尾获取元素，我们通常使用负索引。`lst[-1]` 返回列表的最后一个元素。

*   *索引* `0`：返回第一个元素
*   *索引* `-1`：返回列表末尾的第一个元素
*   如果在这种情况下需要一致的行为，我们可以使用按位非 (`~`) 运算符进行索引。
*   *索引* `0`：返回第一个元素
*   *索引* `~0`：返回列表末尾的第一个元素
*   *索引* `1`：返回第二个元素
*   *索引* `~1`：返回列表末尾的第二个元素

```python
numbers = [1, 2, 3, 4, 5]
print(numbers[0])  # 输出: 1
print(numbers[~0])  # 输出: 5
print(numbers[-1])  # 输出: 5
print(numbers[-0])  # 输出: 1
print(numbers[-2] == numbers[~1])  # 输出: True
```

## 切片

对一个列表进行切片操作会返回其成员的一个子集，该子集符合切片标准。切片操作可以接受 `start`、`stop` 和 `step` 索引值作为其参数。

*来自 Python 文档*：

*   从索引 `i` 到 `j` 的 `s` 的切片定义为具有索引 `k` 的项目序列，其中 `i <= k < j`。如果 `i` 或 `j` 大于 `len(s)`，则使用 `len(s)`。如果 `i` 被省略或为 `None`，则使用 `0`。如果 `j` 被省略或为 `None`，则使用 `len(s)`。如果 `i` 大于或等于 `j`，则切片为空。
*   从索引 `i` 到 `j` 且步长为 `k` 的 `s` 的切片定义为具有索引 `x = i + n*k` 的项目序列，其中 `0 <= n < (j-i)/k`。换句话说，索引是 `i`、`i+k`、`i+2*k`、`i+3*k` 等等，直到达到 `j`（但不包括 `j`）。当 `k` 为正时，如果 `i` 和 `j` 大于 `len(s)`，则将它们减少到 `len(s)`。当 `k` 为负时，如果 `i` 和 `j` 大于 `len(s) - 1`，则将它们减少到 `len(s) - 1`。如果 `i` 和 `j` 被省略或为 `None`，它们成为“结束”值（结束取决于 `k` 的符号）。注意，`k` 不能为零。如果 `k` 为 `None`，则将其视为 `1`。

以下是一些使用下标符号进行列表切片的示例：

```python
numbers = [0, 1, 2, 3, 4, 5, 6]
numbers_copy = numbers[:]  # 创建整个列表的副本
print(numbers_copy)  # 输出: [0, 1, 2, 3, 4, 5, 6]
natural_numbers = numbers[1:]
print(natural_numbers)  # 输出: [1, 2, 3, 4, 5, 6]

# 停止索引可以安全地溢出
natural_numbers = numbers[1:100]
print(natural_numbers)  # 输出: [1, 2, 3, 4, 5, 6]

# 指定停止时，停止索引处的元素将被排除。
natural_numbers_upto_5 = numbers[1:6]
print(natural_numbers_upto_5)  # 输出: [1, 2, 3, 4, 5]
odd_numbers = numbers[1::2]
print(odd_numbers)  # 输出: [1, 3, 5]
reversed_numbers = numbers[::-1]
print(reversed_numbers)  # 输出: [6, 5, 4, 3, 2, 1, 0]
reversed_even_numbers = numbers[-1::-2]
print(reversed_even_numbers)  # 输出: [6, 4, 2, 0]
reversed_even_numbers = numbers[~0::-2]  # 索引 -1（如上所述）和 ~0 是等效的
print(reversed_even_numbers)  # 输出: [6, 4, 2, 0]
```

切片操作适用于序列。除了可变序列列表之外，所有切片操作都适用于不可变序列，包括元组和字符串。一般而言，切片可以扩展到任何实现了 `__getitem__`（用于使用切片语法检索元素）和 `__setitem__`（用于使用切片语法修改元素）魔术方法的 Python 类。

如果我们需要创建动态切片，我们可以传递起始、停止和步长变量值，但在需要省略这些值时，事情可能会变得复杂。切片列表的下标语法不接受 `None`。

对于动态应用，我们可以利用内置的 `slice` 函数（实际上它是一个类）。以下是 `slice` 的类型注解。可以看出，`slice` 可以接受单个参数（`stop`）或三个参数（`start`、`stop` 和可选的 `step`）。

```python
# 文件：typeshed/stdlib/builtins.pyi
class slice:
    @overload
    def __new__(cls, __stop: Any) -> Self:
        ...
    @overload
    def __new__(cls, __start: Any, __stop: Any, __step: Any = ...) -> Self:
        ...
```

*来自 Python 文档*：

*   切片通常是一个包含序列一部分的对象。切片是通过使用下标符号 `[]` 创建的，当给出多个数字时，在数字之间使用冒号，例如 `variable_name[1:3:5]`。下标符号使用 `slice` 对象内部。

以下是一个使用内置的 `slice` 和其等效的下标符号进行切片的示例：

```python
numbers = [0, 1, 2, 3, 4, 5, 6]
s = slice(~0, None, -2)
print(numbers[~0::-2] == numbers[s])

# 输出: True
```

### 动态切片

我们可以创建切片对象并在动态用例中传递它们。在接下来的部分中，我们将看到一些在开源项目中使用切片对象的示例。

#### 来自 scikit-learn 的示例

scikit-learn，一个流行的机器学习库，动态生成切片以将序列分割成批次。

```python
# 文件：scikit-learn/sklearn/utils/__init__.py
def gen_batches(n, batch_size, *, min_batch_size=0):
    """生成器，用于创建包含 `batch_size` 个元素的切片，从 0 到 `n`。
    当 `batch_size` 不能整除 `n` 时，最后一个切片可能包含少于 `batch_size` 个元素。
    Yields
    ------
    `batch_size` 个元素的切片
    """
    start = 0
    for _ in range(int(n // batch_size)):
        end = start + batch_size
        if end + min_batch_size > n:
            continue
        yield slice(start, end)
        start = end
    if start < n:
        yield slice(start, n)
```

该代码创建了一个生成器，它逐个返回与每个批次对应的切片。

以下是在 scikit-learn 测试中看到的使用情况：

```python
# 文件：scikit-learn/sklearn/utils/tests/test_extmath.py
def test_incremental_weighted_mean_and_variance(
    mean, var, weight_loc, weight_scale, rng
):
    # 正确性和数值稳定性的测试
    def _assert(X, sample_weight, expected_mean, expected_var):
        n = X.shape[0]
        for chunk_size in [1, n // 10 + 1, n // 4 + 1, n // 2 + 1, n]:
            last_mean, last_weight_sum, last_var = 0, 0, 0
            for batch in gen_batches(n, chunk_size):
                last_mean, last_var, last_weight_sum = _incremental_mean_and_var(
                    X[batch],
                    last_mean,
                    last_var,
                    last_weight_sum,
                    sample_weight=sample_weight[batch],
                )
            assert_allclose(last_mean, expected_mean)
```

循环变量 `batch` 是一个切片对象，表达式 `X[batch]` 将对序列 `X` 进行切片。

#### IPython 摘录

IPython 是一个交互式 Python 命令行界面。它使用切片功能根据命令行界面（CLI）提供的参数从输入文件中选择行。

```python
# 文件：ipython/IPython/core/magics/code.py

# 匹配，例如：8-10 1:5 :10 3-
range_re = re.compile(r"""
    (?P<start>\d+)?
    ((?P<sep>[\-:])
     (?P<end>\d+)?)?
    $""", re.VERBOSE)
def extract_code_ranges(ranges_str):
    """将 %%load 的范围字符串转换为 2-元组 (start, stop)，以便作为按行分割的内容的切片使用。
    示例
    ----
    list(extract_input_ranges("5-10 2"))
    [(4, 10), (1, 2)]
    """
    for range_str in ranges_str.split():
        rmatch = range_re.match(range_str)
        if not rmatch:
            continue
        sep = rmatch.group("sep")
        start = rmatch.group("start")
        end = rmatch.group("end")
        if sep == '-':
            start = int(start) - 1 if start else None
            end = int(end) if end else None
        elif sep == ':':
            start = int(start) - 1 if start else None
            end = int(end) - 1 if end else None
        else:
            end = int(start)
            start = int(start) - 1
        yield (start, end)

@magics_class
class CodeMagics(Magics):
    """与代码管理相关的魔术（加载、保存、编辑等）。"""

    @line_magic
    def load(self, arg_s):
        """将代码加载到当前前端。
        ...
        选项：
          -r : 指定从源加载的行或行范围。
               范围可以指定为 x-y（x..y）或 Python 风格的 x:y（x..(y-1)）。x 和 y 的两个限制都可以留空（分别表示文件的开始和结束）。
        ...
        """
        opts, args = self.parse_options(arg_s, 'yns:r:')
        search_ns = 'n' in opts
        contents = self.shell.find_user_code(args, search_ns=search_ns)
        ...
        if 'r' in opts:
            ranges = opts['r'].replace(',', ' ')
            lines = contents.split('\n')
            slices = extract_code_ranges(ranges)
            contents = [lines[slice(*slc)] for slc in slices]  # <-- 使用元组解包调用 slice
            contents = '\n'.join(strip_initial_indent(chain.from_iterable(contents)))
        ...
        contents = "# %load {}\n".format(arg_s) + contents
        self.shell.set_next_input(contents, replace=True)
```

`CodeMagics` 类的 `load` 方法加载输入文件的内容，如果命令中指定了范围（r）参数，则文件内容按行分割并保存到名为 `lines` 的列表中。变量 `slices` 是一个生成器对象，它返回与要选择的起始和结束行号相对应的元组。

### 完整切片

完整切片（例如，`numbers[:]` 或 `numbers[::]`）返回整个列表的副本。可以使用 `slice(None)` 通过“切片”函数获取完整切片。

#### Pandas 示例

以下是一个从 Pandas 库创建完整切片的示例：

```python
# 文件：pandas/pandas/core/arrays/arrow/array.py
class ArrowExtensionArray(
    OpsMixin,
    ExtensionArraySupportsAnyAll,
    ArrowStringArrayMixin,
    BaseStringArrayMethods,
):
    """
    由 PyArrow ChunkedArray 支持的 Pandas ExtensionArray。
    """
    _pa_array: pa.ChunkedArray
    _dtype: ArrowDtype

    def __getitem__(self, item: PositionalIndexer):
        item = check_array_indexer(self, item)
        ...
        if item is Ellipsis:
            item = slice(None)  # <-- 完整切片
        if is_scalar(item) and not is_integer(item):
            # 例如："foo" 或 2.5
            # 异常信息复制自 numpy
            raise IndexError(
                r"只有整数、切片（`:`）、省略号（`...`）、numpy.newaxis（`None`）和整数或布尔数组是有效的索引"
            )
        if isinstance(item, slice):
            if item.start == item.stop:
                pass
            elif (
                item.stop is not None
                and item.stop < -len(self)
                and item.step is not None
                and item.step < 0
            ):
                item = slice(item.start, None, item.step)
        value = self._pa_array[item]
        ...
```

在上述示例中，类 `ArrowExtensionArray` 将实际的数组数据存储在属性 `_pa_array` 中。表达式 `array[...]` 将导致调用 `ArrowExtensionArray` 的 `__getitem__` 方法，其中省略号（`...`）作为 `item` 参数的值。由于满足 `item is Ellipsis` 的条件，`item` 被重新赋值为 `slice(None)`。

最后，变量 `value` 被计算为 `value = self._pa_array[item]`。这样，该语句可以支持正常的切片和完整切片。

考虑以下示例：

```python
array: ArrowExtensionArray # 假设 array 是 ArrowExtensionArray 的实例
array[...] # 将返回数组的副本
array[0:3] # 将返回切片
```

## 列表推导式

列表推导式是 Python 创建列表对象的语法糖。在以下示例中，我们将看到一些列表推导式的实际应用。

### 带条件过滤

1.  以下来自 PyTorch 的代码使用列表推导式创建缺失依赖项的列表：

    ```python
    # 文件：pytorch/torch/hub.py
    def _check_module_exists(name):
        import importlib.util
        return importlib.util.find_spec(name) is not None

    def _check_dependencies(m):
        dependencies = _load_attr_from_module(m, VAR_DEPENDENCY)
        if dependencies is not None:
            missing_deps = [pkg for pkg in dependencies if not _check_module_exists(pkg)]
            if len(missing_deps):
                raise RuntimeError(f"Missing dependencies: {', '.join(missing_deps)}")
    ```

    `missing_deps` 列表基于对 `_check_module_exists` 函数的调用进行填充。

2.  homeassistant 库利用推导式构建子代码的字符串化列表：

    ```python
    # 文件：core/homeassistant/components/onvif/util.py
    def extract_subcodes_as_strings(subcodes: Any) -> list[str]:
        """将 ONVIF 子代码字符串化。"""
        if isinstance(subcodes, list):
            return [code.text if hasattr(code, "text") else str(code) for code in subcodes]
        return [str(subcodes)]
    ```

    如果子代码具有 `text` 属性，则优先使用 `str(code)`。

3.  Beets，一个音频库管理器，在其 `move_items` 函数中使用列表推导式：

    ```python
    # 文件：beets/ui/commands.py
    def move_items(lib, dest, query, copy, album, pretend, confirm=False, export=False):
        """将项目移动或复制到新的基本目录，由 dest 给出。如果 dest 为 None，则使用库的基本目录，使命令“合并”文件。
        """
        items, albums = _do_query(lib, query, album, False)
        objs = albums if album else items
        num_objs = len(objs)
        # 过滤掉不需要移动的文件。
        def isitemmoved(item):
            return item.path != item.destination(basedir=dest)
        def isalbummoved(album):
            return any(isitemmoved(i) for i in album.items())
        objs = [o for o in objs if (isalbummoved if album else isitemmoved)(o)]
        num_unmoved = num_objs - len(objs)  # 不需要移动的对象数量
        ...
    ```

    该代码的工作方式如下：

    *   根据 `album` 参数，变量 `objs` 初始包含专辑或单个歌曲（项目）的列表。

    *   表达式 `(isalbummoved if album else isitemmoved)` 根据标志 `album` 动态选择函数。对于专辑，选择 `isalbummoved`；对于单个项目，选择 `isitemmoved`。

    *   列表推导式遍历 `objs`，将选定的函数应用于每个对象。它仅保留那些函数识别为需要移动的对象。

### 使用元组解包

Django 在其 `BaseForm` 类中使用元组解包与理解。

```python
# 文件：django/forms/boundfield.py
class BoundField(RenderableFieldMixin):
    "A Field plus data"
    def _has_changed(self):
        field = self.field
        ...
        return field.has_changed(initial_value, self.data)

# 文件：django/forms/forms.py
class BaseForm(RenderableFormMixin):
    def _bound_items(self):
        """产生 (name, bf) 对，其中 bf 是 BoundField 对象。"""
        for name in self.fields:
            yield name, self[name]

    @cached_property
    def changed_data(self):
        return [name for name, bf in self._bound_items() if bf._has_changed()]
```

`self._bound_items()` 的返回值解包到 `name` 和 `bf` 变量中，并使用理解返回具有更改的绑定字段的名称列表。

### 嵌套理解

scikit-learn 使用列表理解来计算 `max_time` 和 `max_inertia` 值。

```python
# 文件：scikit-learn/benchmarks/bench_plot_fastkmeans.py
def compute_bench(samples_range, features_range):
    results = defaultdict(lambda: [])
    ...
    for n_samples in samples_range:
        for n_features in features_range:
            ...
            kmeans = KMeans(init="k-means++", n_clusters=10).fit(data)
            ...
            delta = time() - tstart
            results["kmeans_speed"].append(delta)
            results["kmeans_quality"].append(kmeans.inertia_)

            mbkmeans = MiniBatchKMeans(
                init="k-means++", n_clusters=10, batch_size=chunk
            )
            ...
            delta = time() - tstart
            results["MiniBatchKMeans Speed"].append(delta)
            results["MiniBatchKMeans Quality"].append(mbkmeans.inertia_)

if __name__ == "__main__":
    ...
    samples_range = np.linspace(50, 150, 5).astype(int)
    features_range = np.linspace(150, 50000, 5).astype(int)
    chunks = np.linspace(500, 10000, 15).astype(int)
    results = compute_bench(samples_range, features_range)
    results_2 = compute_bench_2(chunks)
    max_time = max(
        [max(i) for i in [t for (label, t) in results.items() if "speed" in label]]
    )
    max_inertia = max(
        [max(i) for i in [t for (label, t) in results.items() if "speed" not in label]]
    )
    ...
```

以 `max_time` 计算为例

1.  内部列表理解 `[t for (label, t) in results.items() if "speed" in label]` 遍历 `results.items()`（这是结果字典中的键值对）。它将每个项解包到 `label` 和 `t` 中，如果标签包含字符串 `speed`，则将 `t` 包含在列表中。请注意，循环变量 `t` 持有一个列表，我们现在有一个列表的列表。

2.  外部列表理解 `[max(i) for i in [...]]` 然后遍历内部理解产生的列表。对于每个子列表 `i`，它使用 `max(i)` 找到最大值。然后将此列表传递给内置的 `max` 函数以返回最大成员。

### 嵌套循环

当处理集合的集合（例如，列表的列表或自定义对象的列表）时，列表理解中的嵌套循环可以显着简化代码，如下所示：

```python
# 文件：llama.cpp/convert.py
@dataclass
class ModelPlus:
    model: LazyModel
    paths: list[Path]  # Where this was read from.
    format: Literal["ggml", "torch", "safetensors", "none"]
    vocab: Vocab | None  # For GGML models (which have vocab built in), the vocab.
    ...

def merge_multifile_models(models_plus: list[ModelPlus]) -> ModelPlus:
    formats = set(mp.format for mp in models_plus)
    assert len(formats) == 1, "different formats?"
    format = formats.pop()
    paths = [path for mp in models_plus for path in mp.paths]  # <--
    ...
```

`ModelPlus` 是一个数据类，它在其 `paths` 属性中存储路径列表。

在这里，列表理解用于从 `ModelPlus` 对象的列表中展开这些路径。上面的代码片段创建了一个包含所有 `ModelPlus` 对象中所有路径的单个、组合列表。这是数据处理中的一种常见模式，其中我们需要将结构化格式中的数据聚合或转换成更简单、扁平的结构，以便进一步处理或分析。

### 多维列表

Python 的列表理解不仅限于简单的单维情况。它们可以扩展到创建多维列表。

以下是从 wttr.in（一个面向控制台的天气应用程序）的一个示例，它将屏幕缓冲区中的数据转换为二维（2D）数组：

```python
# 文件：wttr.in/lib/fmt/png.py
def render_ansi(text, options=None):
    """在 PNG 文件中渲染 `text`（终端序列），注意传递的命令行 `options`。
    返回：文件内容
    """
    screen = pyte.screens.Screen(COLS, ROWS)
    screen.set_mode(pyte.modes.LNM)
    stream = pyte.Stream(screen)
    ...
    buf = sorted(screen.buffer.items(), key=lambda x: x[0])
    buf = [[x[1] for x in sorted(line[1].items(), key=lambda x: x[0])] for line in buf]
    ...
```

该代码片段将 `buf`，一个表示屏幕缓冲区的字典，其中每个键值对对应于屏幕上的一个行。每行的值是另一个字典，其中每个键值对代表字符位置及其本身。为了清晰起见，下面给出了缓冲区属性的类型注解：

*   *外部理解*：
    *   `for line in buf`：这遍历 `buf` 中的每个项。每个 `line` 是一个包含两个元素的元组，其中 `line[0]` 是行号，`line[1]` 是该行的字符字典。

    *   这个外部循环形成了新列表的第一维，代表屏幕的每一行。

*   *内部理解*：
    *   `[x[1] for x in sorted(line[1].items(), key=lambda x: x[0])]`：这是嵌套在外部理解中的，并作用于 `line[1]`，这是特定行的字符字典。

    *   `sorted(line[1].items(), key=lambda x: x[0])`：这根据键（即字符位置）对字符字典的项（键值对）进行排序，确保字符按正确顺序处理。

    *   `[x[1] for x in ...]`：这个列表理解从排序后的元组的第二个元素（即字符本身）中提取每个排序后的元组的第二个元素。

*   *结果*：最终的 `buf` 是一个二维列表。`buf` 中的每个子列表代表屏幕的一行，每个子列表中的每个元素是该行中的一个字符，按正确顺序排列。

```python
screen.buffer: Dict[int, StaticDefaultDict[int, Char]]
```

### 复制列表

在 Python 中，变量赋值语句用于将名称（变量）绑定到值。考虑以下示例：

```python
original_list = [1, 2, 3]
new_list = original_list
new_list[1] = 10
print(f"{new_list=}")  # 输出：new_list=[1, 10, 3]
print(f"{original_list=}")  # 输出：original_list=[1, 10, 3]
```

语句 `new_list = original_list` 并没有创建原始列表的副本。它只是创建了一个新的名称，指向现有的值。

在 CPython 中，`id()` 函数返回对象的内存地址。如果两个不同的对象返回相同的 `id` 值，则它们都指向内存中的同一位置，一个的变化会反映在另一个名称中。

```python
original_list = [1, 2, 3]
new_list = original_list
print(id(original_list))  # 输出：2462103902016
print(id(new_list))  # 输出：2462103902016
```

可以看到，`original_list` 和 `new_list` 都指向内存中的同一位置。

这种行为与函数参数传递类似。Python 使用称为“按对象引用传递”的机制进行函数调用。因此，当参数传递时，函数参数获取相同的对象引用。

```python
def prepend_and_print_list(input_list):
    input_list[0] = 0
    print(f"{input_list=}")  # 输出：input_list=[0, 6, 7]
    print(f"{id(input_list)=}")  # 输出：id(input_list)=2280139985088

numbers = [5, 6, 7]
prepend_and_print_list(numbers)
print(f"{numbers=}")  # 输出：input_list=[0, 6, 7]
print(f"{id(numbers)=}")  # 输出：id(numbers)=2280139985088
```

我们必须格外小心，在将可变对象分配给新名称并将它们传递给函数时，以防止意外的修改。

### 浅拷贝

来自 Python 文档：Python 中的赋值语句不会复制对象；它们在目标和对象之间创建绑定。对于可变或包含可变项的集合，有时需要复制，以便可以更改一个副本而不更改另一个副本。

可以使用从 `copy` 模块导入的 `copy()` 函数创建浅拷贝：

```python
import copy

def prepend_and_print_list(input_list):
    input_list[0] = 0
    print(f"{input_list=}")  # 输出：input_list=[0, 2, 3]
    print(f"{id(input_list)=}")  # 输出：id(input_list)=2105927466432

original_list = [1, 2, 3]
new_list = copy.copy(original_list)
print(f"{id(original_list)=}")  # 输出：id(original_list)=2105927466176
print(f"{id(new_list)=}")  # 输出：id(new_list)=2105927471296
new_list[1] = 10
print(f"{new_list=}")  # 输出：new_list=[1, 10, 3]
print(f"{original_list=}")  # 输出：original_list=[1, 2, 3]
prepend_and_print_list(copy.copy(original_list))
print(f"{original_list=}")  # 输出：original_list=[1, 2, 3]
```

在上面的示例中，原始列表的副本被分配给 `new_list`，另一个副本被创建并传递给 `prepend_and_print_list()` 函数。可以看出，`original_list`、`new_list` 和 `input_list` 都占用不同的内存位置，一个的变化不会影响另一个。

但是有一个问题：

```python
import copy

original_list = [1, [1, 2, 3], {"key": "value"}]
copy_list = copy.copy(original_list)
copy_list.append(10)
copy_list[0] = 0
print(f"{copy_list=}")
# 输出：copy_list=[0, [1, 2, 3], {'key': 'value'}, 10]
print(f"{original_list=}")
# 输出：original_list=[1, [1, 2, 3], {'key': 'value'}]

copy_list[1].append(100)
copy_list[2]["key"] = "new_value"
print(f"{copy_list=}")
# 输出：copy_list=[0, [1, 2, 3, 100], {'key': 'new_value'}, 10]
print(f"{original_list=}")
# 输出：original_list=[1, [1, 2, 3, 100], {'key': 'new_value'}]
```

`copy.copy()` 创建浅拷贝。在列表的情况下，`copy()` 创建一个新的列表，并用原始列表中存在的子对象的引用填充它。

这在上面的示例中与可变列表成员的问题有关。复制的列表的可变成员的变化会影响原始列表的成员。

下面的代码片段解释了这种行为：

```python
import copy

original_list = [1, [1, 2, 3], {"key": "value"}]
copy_list = copy.copy(original_list)
print(f"{id(copy_list)=}")
# 输出：id(copy_list)=1968377371200
print(f"{id(original_list)=}")
# 输出：id(original_list)=1968377363456
print(f"{id(copy_list[1])=}")
# 输出：id(copy_list[1])=1968377369408
print(f"{id(original_list[1])=}")
# 输出：id(original_list[1])=1968377369408
```

正如预期的那样，`copy_list` 和 `original_list` 指向内存中的不同地址。但是，两个列表索引 1 的成员持有相同的引用。

### 深拷贝

当需要递归地复制列表及其成员时，需要深拷贝。

上面提到的浅拷贝问题在使用 `copy.deepcopy()` 时不存在：

```python
import copy

original_list = [1, [1, 2, 3], {"key": ["value1", "value2"]}]
copy_list = copy.deepcopy(original_list)
print(f"{id(copy_list[1])=}")
# 输出：id(copy_list[1])=2853180478528
print(f"{id(original_list[1])=}")
# 输出：id(original_list[1])=2853180473152
print(f"{id(copy_list[2]['key'])=}")
# 输出：id(copy_list[2]['key'])=2853180471872
print(f"{id(original_list[2]['key'])=}")
# 输出：id(original_list[2]['key'])=2853180472320
```

可以看出，当使用 `deepcopy()` 函数时，每个列表成员都被复制，这归因于它们不同的 `id` 值。

需要注意的点：

- 对于具有不可变成员的列表，浅拷贝和深拷贝的行为相同。
- 除了列表之外，类似的赋值和复制行为也适用于其他可变对象，包括字典和集合。

## 列表排序

列表具有一个 `sort()` 方法，该方法就地修改列表（不返回任何内容）。要返回列表的排序副本而不修改原始列表，可以调用内置的 `sorted()` 函数。`sorted()` 函数可以应用于其他可迭代对象，而不仅仅是列表。

以下是来自 Python typeshed 库中 `sort()` 和 `sorted()` 函数的类型注解：

```python
# 文件：typeshed/stdlib/builtins.pyi
@overload
def sorted(
    __iterable: Iterable[SupportsRichComparisonT],
    *,
    key: None = None,
    reverse: bool = False
) -> list[SupportsRichComparisonT]:
    ...
@overload
def sorted(
    __iterable: Iterable[_T],
    *,
    key: Callable[[_T], SupportsRichComparison],
    reverse: bool = False
) -> list[_T]:
    ...
class list(MutableSequence[_T]):
    @overload
    def sort(
        self: list[SupportsRichComparisonT], *, key: None = None, reverse: bool = False
    ) -> None:
        ...
    @overload
    def sort(
        self, *, key: Callable[[_T], SupportsRichComparison], reverse: bool = False
    ) -> None:
        ...
```

`sort()` 和 `sorted()` 都接受一个可选的 `key` 函数参数，如果提供，则用于从每个列表元素中提取比较键。

来自 Python 文档：

`key` 指定一个接受一个参数的函数，用于从每个列表元素中提取比较键（例如，`key=str.lower`）。为列表中的每个项目计算一次键，然后在整个排序过程中使用该键。

Lambda 函数可以用作排序操作中的键函数。Lambda 允许我们指定一个简单的表达式，该表达式确定排序标准。这种方法适用于快速、内联的排序逻辑，定义单独的函数可能过于冗长。

来自 “youtube-dl” 库的代码片段说明了 Lambda 的用法：

```python
# 文件：youtube_dl/youtube_dl/YoutubeDL.py
class YoutubeDL(object):
    def process_video_result(self, info_dict, download=True):
        ...
        thumbnails = info_dict.get("thumbnails")
        ...
        if thumbnails:
            thumbnails.sort(
                key=lambda t: (
                    t.get("preference") if t.get("preference") is not None else -1,
                    t.get("width") if t.get("width") is not None else -1,
                    t.get("height") if t.get("height") is not None else -1,
                    t.get("id") if t.get("id") is not None else "",
                    t.get("url"),
                )
            )
        ...
```

这个特定的示例根据多个标准对缩略图列表进行排序，优先考虑偏好、宽度、高度、`id` 和 `url`，按此顺序。

### 内置键函数

Python 提供了各种标准库函数，可以用作排序键。接下来的部分将介绍使用这些函数进行排序操作的示例。

#### The attrgetter Function

`operator` 模块中的 `attrgetter()` 函数在排序操作中作为排序键非常有用，尤其是在我们需要根据一个或多个属性对对象进行排序时。

`attrgetter()` 创建了一个可调用的函数，用于从其操作数中获取指定的属性。下面是一个展示相同功能的示例片段：

```python
from operator import attrgetter

class Vehicle:
    def __init__(self, make, model, year):
        self.make = make
        self.model = model
        self.year = year

vehicle = Vehicle("Manufacturer X", "Model Y", 2022)
make_getter = attrgetter('make')
print(make_getter(vehicle))  # 输出: Manufacturer X

make_and_model_getter = attrgetter('make', 'model')
print(type(make_and_model_getter))  # 输出: <class 'operator.attrgetter'>
print(make_and_model_getter(vehicle))  # 输出: ('Manufacturer X', 'Model Y')
```

以下是从 AWS X-Ray SDK for Python 的示例中看到 `attrgetter()` 的实际应用，Python 是 AWS 分布式跟踪解决方案的接口：

```python
# 文件: aws-xray-sdk-python/aws_xray_sdk/core/sampling/rule_cache.py
class RuleCache:
    """
    缓存由 `TargetPoller` 和 `RulePoller` 检索的采样规则和配额。如果它过期，则不会返回任何内容。
    """
    def __init__(self):
        self._last_updated = None
        self._rules = []
        self._lock = threading.Lock()

    def get_matched_rule(self, sampling_req, now):
        return matched_rule

    def load_rules(self, rules):
        # 记录旧规则以供稍后合并。
        with self._lock:
            self._load_rules(rules)

    def _load_rules(self, rules):
        oldRules = {}
        for rule in self.rules:
            oldRules[rule.name] = rule
        # 更新缓存中的规则。
        self.rules = rules
        # 将状态信息传输到刷新后的规则。
        for rule in self.rules:
            old = oldRules.get(rule.name, None)
            if old:
                rule.merge(old)
        # 缓存应根据优先级维护规则的顺序。如果优先级相同，则按名称字母顺序排序，因为规则名称是唯一的。
        self.rules.sort(key=attrgetter("priority", "name"))
```

`attrgetter("priority", "name")` 键指示 Python 首先按 `priority` 属性对 `rules` 列表进行排序，然后在优先级相同的情况下，按 `name` 属性排序。

# Python排序与操作符函数

## The itemgetter Function

`operator`模块中的`itemgetter`函数是一个简洁高效的工具，用于从集合中检索特定项。`itemgetter`非常适合我们需要从序列（如列表、元组或字典）中通过键访问项的情况。

如上所述，`attrgetter`动态地从对象中获取属性（类似于使用点表示法），而`itemgetter`使用下标（`[]`）表示法获取项。

以下是在 Wagtail CMS 源代码中看到的`itemgetter`的示例用法：

```python
# 文件: wagtail/wagtail/admin/forms/account.py
def _get_time_zone_choices():
    time_zones = [
        (tz, str(l18n.tz_fullnames.get(tz, tz)))
        for tz in get_available_admin_time_zones()
    ]
    time_zones.sort(key=itemgetter(1))
    return BLANK_CHOICE_DASH + time_zones
```

在示例中，`itemgetter(1)`用于根据每个元组的第二个元素（表示时区名称）对`time_zones`列表进行排序。

`itemgetter`函数还可以用于根据特定键值对列表中的字典进行排序，因为字典也使用下标表示法来获取具有键的项。

## The methodcaller Function

来自 Python 的`operator`模块的`methodcaller`函数返回一个可调用的函数，可以调用对象上的方法。此函数特别适用于我们需要在一系列对象上调用相同的方法并使用返回值作为排序键的场景。

以下示例调用字符串的`strip`方法，并使用去除空白的字符串作为排序键：

```python
from operator import methodcaller

# 带有前后空格的字符串列表
fruits = ["apple", "banana", " cherry", "  date", "fig"]
fruits.sort()
print(fruits)  # 输出: ['  date', ' cherry', 'apple', 'banana', 'fig']
fruits.sort(key=methodcaller('strip'))
print(fruits)  # 输出: ['apple', 'banana', ' cherry', '  date', 'fig']
```

请注意，在这种情况下，原始列表项不会被修改。仅使用方法调用的结果来计算排序键的键值。

## The cmp_to_key Function

“与返回绝对值的排序键函数不同，比较函数计算两个输入的相对顺序。”

在 Python 2 中，排序函数（如`sorted()`和`.sort()`）有一个`cmp`参数，允许指定比较函数。此比较函数`cmp`接受两个参数，并返回一个负数表示小于，零表示相等，一个正数表示大于。

在 Python 3 中，排序的`cmp`参数被删除。如果我们有一个比较函数（它接受两个参数并返回它们的比较结果），则可以使用`functools`模块中的`cmp_to_key`函数将其转换为排序键。

以下是从 pretty_midi（一个 MIDI 处理库）的示例中看到`cmp_to_key`的使用：

```python
# 文件: pretty_midi/pretty_midi.py
class PrettyMIDI(object):
    """一个用于 MIDI 数据的容器，易于操作格式。"""
    ...
    def write(self, filename):
        """将 MIDI 数据写入到.mid 文件中。"""
    def event_compare(event1, event2):
        """比较两个事件以进行排序。
        事件按时间戳升序排序。具有相同时间戳的事件按事件类型排序。某些事件按其他值排序。例如，Note On 事件按音高然后是速度排序，确保 Note Off（速度为 0 的 Note On）永远不会跟随具有相同音高的 Note On。
        参数
        event1, event2 : mido.Message
        要比较的两个事件。
        """
        secondary_sort = {
            "set_tempo": lambda e: (1 * 256 * 256),
            "time_signature": lambda e: (2 * 256 * 256),
            "key_signature": lambda e: (3 * 256 * 256),
            "lyrics": lambda e: (4 * 256 * 256),
            "text_events": lambda e: (5 * 256 * 256),
            "program_change": lambda e: (6 * 256 * 256),
            "pitchwheel": lambda e: ((7 * 256 * 256) + e.pitch),
            "control_change": lambda e: (
                (8 * 256 * 256) + (e.control * 256) + e.value
            ),
            "note_off": lambda e: ((9 * 256 * 256) + (e.note * 256)),
            "note_on": lambda e: ((10 * 256 * 256) + (e.note * 256) + e.velocity),
            "end_of_track": lambda e: (11 * 256 * 256),
        }
        # 如果事件具有相同的时间戳，并且两个事件都具有在二级排序字典中出现的类型，则使用字典确定它们的顺序。
        if (
            event1.time == event2.time
            and event1.type in secondary_sort
            and event2.type in secondary_sort
        ):
            return (secondary_sort[event1.type] -
                    secondary_sort[event2.type])
        # 否则，只需返回它们时间戳的差异。
        return event1.time - event2.time
    # 创建包含时间信息的轨道 0
    timing_track = mido.MidiTrack()
    ...  # 处理时间轨道的代码
    # 对（绝对时间戳）事件进行排序。
    timing_track.sort(key=functools.cmp_to_key(event_compare))
    ...
```

`event_compare`函数提供了对 MIDI 事件进行特定比较的逻辑，确保它们按时间戳和类型正确排序，以及某些事件类型的其他标准。然后，使用`functools.cmp_to_key`将此比较函数转换为键函数。这对于我们已经有定义的比较函数很有用，因为它消除了创建一个额外的函数来定义排序键的需要。

## 排序的稳定性

Python 的排序保证是稳定的。这意味着在排序后，相等元素的相对顺序保持不变。如果两个元素具有相同的键值，`sort` 方法以及 `sorted` 内置函数保证在排序输出中保留它们的原始顺序。

这在执行同一数据的多重排序时很有用。以下代码片段执行了两个排序阶段，以根据学生的分数和错误答案的数量对学生进行排名。如果两名学生的分数相同，错误答案数量较少的学生将排在前面：

```python
# 用于平分的代码。如果两名学生的分数相同，
# 错误答案数量较少的学生将获得更好的排名
# 包含 (学生姓名，错误答案数，分数) 的元组列表
students = [
    ("Alice", 25, 90),
    ("Bob", 30, 85),
    ("Carol", 35, 90),
    ("David", 30, 80),
    ("Eve", 25, 85),
]

# 按错误答案数（升序）排序
students.sort(key=lambda x: (x[1]))
print(students)  # 输出：
# [('Alice', 25, 90), ('Eve', 25, 85), ('Bob', 30, 85), ('David', 30, 80), ('Carol', 35, 90)]

# 按分数（降序）排序
students.sort(key=lambda x: (x[2]), reverse=True)
print(students)  # 输出：
# [('Alice', 25, 90), ('Carol', 35, 90), ('Eve', 25, 85), ('Bob', 30, 85), ('David', 30, 80)]

# 两个步骤的排序可以简化为一个步骤：
# students.sort(key=lambda x: (-x[2], x[1]))
```

在上面的示例中，在第二个排序阶段（按分数排序）之后，尽管 Alice 和 Carol 的分数相同，但由于保持了相等键值的先前列表顺序，Alice 排在第一位。

## 自定义列表类

有时，我们需要自定义列表或类似列表的类，这些类根据我们的需求修改或扩展列表的一些功能。主要有三种方法来实现这一点：

1.  从 `list` 继承以创建自定义列表类
2.  从 `UserList` 继承——一个用于简化列表定制的专用类
3.  使用 `MutableSequence` 抽象基类（ABC）来构建类似列表的类

我们将逐一介绍它们及其现实世界的示例。

## 从列表类继承

### SQLAlchemy

SQLAlchemy 是一个流行的 Python ORM，用于连接各种 SQL 数据库（DB）。`OrderingList` 作为 SQLAlchemy 扩展模块的一部分存在，这些扩展模块用于扩展核心 ORM 功能，通常针对特定功能进行定制。它用于实现关系的自动排序（例如，外键）。一旦我们查看其实施和用法示例，这将会更清晰。

SQLAlchemy 的 `OrderingList` 通过从 `typing.List` 继承来创建。

- 对于创建自定义列表类，从 `typing.List` 继承与从内置的 `list` 继承等效。

现在让我们看看源代码。源文件包括一个名为 `ordering_list` 的函数，它作为一个工厂来生成 `OrderingList` 对象：

```python
# 文件：sqlalchemy/lib/sqlalchemy/ext/orderinglist.py
def ordering_list(
    attr: str,
    count_from: Optional[int] = None,
    ordering_func: Optional[OrderingFunc] = None,
    reorder_on_append: bool = False,
) -> Callable[[], OrderingList]:
    """为在映射定义中使用 :class:`OrderingList` 工厂函数准备。
    返回一个适合用作 Mapper 关系的 ``collection_class`` 选项的对象。
    其他参数传递给 :class:`.OrderingList` 构造函数。
    """
    kw = _unsugar_count_from(
        count_from=count_from,
        ordering_func=ordering_func,
        reorder_on_append=reorder_on_append,
    )
    return lambda: OrderingList(attr, **kw)
...
class OrderingList(List[_T]):
    """一个管理其子项位置信息的自定义列表。
    The :class:`.OrderingList` 对象通常使用 :func:`.ordering_list` 工厂函数设置，
    与 :func:`_orm.relationship` 函数一起使用。
    """
    ordering_attr: str
    ordering_func: OrderingFunc
    reorder_on_append: bool
    def __init__(
        self,
        ordering_attr: Optional[str] = None,
        ordering_func: Optional[OrderingFunc] = None,
        reorder_on_append: bool = False,
    ):
        """一个管理其子项位置信息的自定义列表。
        ``OrderingList`` 是一个 ``collection_class`` 列表实现，它将 Python 列表中的位置与映射对象上的位置属性同步。
        """
        self.ordering_attr = ordering_attr
        if ordering_func is None:
            ordering_func = count_from_0
        self.ordering_func = ordering_func
        self.reorder_on_append = reorder_on_append

        # 更复杂的序列化方案（多列，例如）可以通过
        # 子类化和重新实现这两个方法来实现。
    def _get_order_value(self, entity):
        return getattr(entity, self.ordering_attr)
    def _set_order_value(self, entity, value):
        setattr(entity, self.ordering_attr, value)
    def reorder(self) -> None:
        """同步整个集合的排序。
        遍历列表并确保每个对象都设置了准确的排序信息。
        ...
        """
        for index, entity in enumerate(self):
            self._order_entity(index, entity, True)

    # As of 0.5, _reorder is no longer semi-private
    _reorder = reorder
    def _order_entity(self, index, entity, reorder=True):
        have = self._get_order_value(entity)

        # 如果 reorder 为 False，则不要打扰现有的排序
        if have is not None and not reorder:
            return
        should_be = self.ordering_func(index, self)
        if have != should_be:
            self._set_order_value(entity, should_be)
    def append(self, entity):
        super().append(entity)
        self._order_entity(len(self) - 1, entity, self.reorder_on_append)
...
    def insert(self, index, entity):
        super().insert(index, entity)
        self._reorder()
    def __delitem__(self, index):
        super().__delitem__(index)
        self._reorder()
```

`OrderingList` 可以用于自动跟踪相关（例如，外键）列表中成员的插入顺序，并在数据库中保留顺序。

可以看出，`__init__` 双下划线被覆盖以获取一些额外的输入。我们可以看到 `_get_order_value` 和 `_reorder` 方法，这些方法将有助于成员的排序。标准列表方法，如 `insert`，被覆盖，并在每次插入操作上调用 `_reorder`。

考虑一个博客应用程序，其中每个博客帖子都与多个图像相关联，需要对这些图像进行排序。我们感兴趣的是按特定顺序显示图像。

以下使用 `OrderingList` 的代码可以用于相同的目的：

```python
class BlogPost(Base):
    __tablename__ = 'blog_post'
    id = Column(Integer, primary_key=True)
    title = Column(String)

    # 画廊中的图像是有序的
    images = relationship("Image", order_by="Image.position",
                          collection_class=ordering_list('position'))
class Image(Base):
    __tablename__ = 'image'
    id = Column(Integer, primary_key=True)
    blog_post_id = Column(Integer, ForeignKey('blog_post.id'))
    url = Column(String)
    position = Column(Integer)  # 这决定了图像画廊中的顺序

# 创建一个博客帖子
post = BlogPost(title="My Travel Adventures")

# 按特定顺序添加图像
post.images.append(Image(url="path/to/image1.jpg"))
post.images.append(Image(url="path/to/image2.jpg"))
post.images.insert(1, Image(url="path/to/image3.jpg"))  # 这将是第二张图像

# 图像将自动按其位置排序
for image in post.images:
    print(image.position, image.url)

# 输出：
# 0 path/to/image1.jpg
# 1 path/to/image3.jpg
# 2 path/to/image2.jpg
```

我们可以看到，尽管我们没有明确指定每个图像的位置属性，但它由 `OrderingList` 自动管理。

### 从 UserList 继承

- `Python 文档 (collections.UserList)`：这个类作为列表对象的包装器。它是您自己的类似列表类的有用基类，这些类可以从中继承并覆盖现有方法或添加新方法。通过这种方式，可以为列表添加新行为。这个类的需求部分被直接从 `list` 子类化的能力所取代；然而，这个类可能更容易使用，因为底层列表可以作为属性访问。

`UserList` 提供了一个 `data` 属性，当在子类上执行操作时，该属性将被修改。这使得在不使用 `super` 类调用的情况下操作数据变得更加容易。

让我们考虑一个例子：

```python
from collections import UserList
class FixedSizeList(UserList):
    def append(self, item):
        del self.data[0]
        self.data.append(item)
l = FixedSizeList((1, 2, 3, 4))
print(l)  # 输出: [1, 2, 3, 4]
l.append(5)
print(l)  # 输出: [2, 3, 4, 5]
l.append(6)
print(l)  # 输出: [3, 4, 5, 6]
# 注意，上面使用的示例是不完整的，因为其他方法如 insert 也可以修改列表大小。
```

`UserList` 在 `data` 属性下存储其成员，为修改各种列表操作提供了更简单的访问方式。

#### Androguard

当只需要扩展列表功能而不进行任何修改时，`UserList` 工作得最好。以下示例来自 Androguard，这是一个帮助逆向工程 Android 应用的库。在示例中，`FilterSet` 类继承自 `UserList`：

```python
# 文件：androguard/androguard/ui/filter.py
class FilterSet(UserList[_T]):
    def passes(self, interface=None, method=None, call_type=None):
        """如果集合中的所有过滤器都通过，则返回 True，否则返回 False。"""
        return all([f.passes(interface, method, call_type) for f in self.data])
```

`FilterSet` 对象的行为类似于正常列表，唯一的区别是有一个返回所有添加到此自定义类的过滤器都通过时为真的 `passes` 方法。它调用所有列表成员的 `passes` 方法，如果所有成员都是真值，则返回真。为此，实现遍历 `self.data` 成员，即底层列表成员。

# OpenMMLab mmrazor

## `Candidates` 类

```python
# 文件：mmrazor/mmrazor/structures/subnet/candidate.py
class Candidates(UserList):
    """样本候选者的数据结构。格式是 Union[Dict[str, Dict], List[Dict[str, Dict]]]。
    """
    _indicators = ('score', 'flops', 'params', 'latency')
    def __init__(self, initdata: Optional[_format_input] = None):
        self.data = []
        if initdata is not None:
            initdata = self._format(initdata)
            if isinstance(initdata, list):
                self.data = initdata
            else:
                self.data.append(initdata)
    def _format(self, data: _format_input) -> _format_return:
        """将 [Dict, ...] 转换为 Union[Dict[str, Dict], List[Dict[str, Dict]]]。
        Args:
        data: 支持四种类型的输入：
        1\. Dict：仅包含网络信息。
        2\. List[Dict]：多个候选者仅包含网络信息。
        3\. Dict[str, Dict]：网络信息和相应的资源。
        4\. List[Dict[str, Dict]]：多个候选者信息。
        Returns:
        Union[Dict[str, Dict], UserList[Dict[str, Dict]]]：包含网络信息和每个候选者对应的 Score | FLOPs | Params | Latency 结果的字典或字典列表。
        """
        def _format_item(
            cond: Union[Dict, Dict[str, Dict]]) -> Dict[str, Dict]:
            """将 Dict 转换为 Dict[str, Dict]。"""
            if isinstance(list(cond.values())[0], dict):
                for value in list(cond.values()):
                    for key in list(self._indicators):
                        value.setdefault(key, 0.)
                return cond
            else:
                return {str(cond): {}.fromkeys(self._indicators, -1)}
        if isinstance(data, UserList):
            return [_format_item(i) for i in data.data]
        elif isinstance(data, list):
            return [_format_item(i) for i in data]
        else:
            return _format_item(data)
    def append(self, item: _format_input) -> None:
        """追加操作。””
        item = self._format(item)
        if isinstance(item, list):
            self.data = self.data + item
        else:
            self.data.append(item)
    def insert(self, i: int, item: _format_input) -> None:
        """插入操作。””
        item = self._format(item)
        self.data.insert(i, item)
    def extend(self, other: Any) -> None:
        """扩展操作。””
        other = self._format(other)
        if isinstance(other, list):
            self.data.extend(other)
        else:
            self.data.extend([other])
    def set_score(self, i: int, score: float) -> None:
        """通过索引将分数设置为指定的子网。””
        self.set_resource(i, score, 'score')
    def set_resource(self,
        i: int,
        resources: float,
        key_indicator: str = 'flops') -> None:
        """通过索引将资源设置为指定的子网。””
        assert key_indicator in ['score', 'flops', 'params', 'latency']
        for _, value in self.data[i].items():
            value[key_indicator] = resources
    @property
    def scores(self) -> List[float]:
        """候选者的分数。””
        return [
            round(value.get('score', 0.), 2) for item in self.data
            for _, value in item.items()
        ]
```

在这个例子中，在将每个成员添加到列表之前，每个 `Candidates` 列表成员都使用 `_format` 方法进行了格式化。我们可以看到 `append`、`insert` 和 `extend` 被覆盖，以便在将列表项添加到 `data` 属性之前对其进行格式化。这样做是为了将每个输入项与其资源值和分数关联起来。

以下代码片段展示了在 `Candidates` 对象上执行的示例操作：

```python
candidates = Candidates()
subnet_1 = {'1': 'choice1', '2': 'choice2'}
candidates.append(subnet_1)
print(candidates)

# 输出: [{"{'1': 'choice1', '2': 'choice2'}": {'score': -1, 'flops': -1, 'params': -1, 'latency': -1}}]
candidates.set_resource(0, 49.9, 'flops')
candidates.set_score(0, 100.)
print(candidates)

# 输出: [{"{'1': 'choice1', '2': 'choice2'}": {'score': 100.0, 'flops': 49.9, 'params': -1, 'latency': -1}}]
subnet_2 = {'choice_3': 'layer_3', 'choice_4': 'layer_4'}
candidates.append(subnet_2)
print(candidates.scores)  # 输出: [100.0, -1]
print(candidates)

# 输出 [{"{'1': 'choice1', '2': 'choice2'}": {'score': 100.0, 'flops': 49.9, 'params': -1, 'latency': -1}},
# {"{'choice_3': 'layer_3', 'choice_4': 'layer_4'}": {'score': -1, 'flops': -1, 'params': -1, 'latency': -1}}]
```

## 从 `collections.abc` 模块的 `MutableSequence`

在 Python 中，列表完全符合序列协议，特别是 `collections` 模块中定义的 `MutableSequence` 协议。

为了使一个类符合序列协议，它应该允许索引、迭代、切片、长度计算以及其他由序列协议指定的方法。`MutableSequence` 要求在其具体实现中定义 `__getitem__`、`__setitem__`、`__delitem__` 和 `__len__` 魔术方法以及 `insert` 方法。

可以通过从 `typing.MutableSequence` 或 `collections.abc.MutableSequence` 继承来创建自定义类：

```python
# 文件：robotframework/src/robot/model/itemlist.py
from typing import MutableSequence
class ItemList(MutableSequence[T]):
"""特定类型项的列表。
可以使用`:meth:`create`方法创建新项，并使用常见的列表方法如`:meth:`append`或`:meth:`insert`添加现有项。
"""
__slots__ = ["_item_class", "_common_attrs", "_items"]
def __init__(
self,
item_class: Type[T],
common_attrs: "dict[str, Any]|None" = None,
items: "Iterable[T|DataDict]" = (),
):
self._item_class = item_class
self._common_attrs = common_attrs
self._items: "list[T]" = []
if items:
self.extend(items)
def append(self, item: "T|DataDict") -> T:
item = self._check_type_and_set_attrs(item)
self._items.append(item)
return item
def _check_type_and_set_attrs(self, item: "T|DataDict") -> T:
if not isinstance(item, self._item_class):
if isinstance(item, dict):
item = self._item_from_dict(item)
else:
raise TypeError(
f"Only {type_name(self._item_class)} objects "
f"accepted, got {type_name(item)}."
)
if self._common_attrs:
for attr, value in self._common_attrs.items():
setattr(item, attr, value)
return item
def extend(self, items: "Iterable[T|DataDict]"):
self._items.extend(self._check_type_and_set_attrs(i) for i in items)
def insert(self, index: int, item: "T|DataDict"):
item = self._check_type_and_set_attrs(item)
self._items.insert(index, item)
def __delitem__(self, index: "int|slice"):
del self._items[index]
def __contains__(self, item: object) -> bool:
return item in self._items
def __len__(self) -> int:
return len(self._items)
def __getitem__(self, index):
if isinstance(index, slice):
return self._create_new_from(self._items[index])
return self._items[index]
def __setitem__(self, index, item):
if isinstance(index, slice):
self._items[index] = [self._check_type_and_set_attrs(i) for i in item]
else:
self._items[index] = self._check_type_and_set_attrs(item)
...
```

在选择 `MutableSequence` 时，我们需要从头实现抽象方法，这使我们能够完全控制源代码。

在上面的示例中，对于每个插入和修改相关的操作，都会对列表成员的预处理和验证（强制同质性）进行额外的调用。

## 选择 `list`、`UserList` 和 `MutableSequence`

*   直接从 `list` 继承推荐用于性能关键的应用。然而，这伴随着维护成本。`list` 类并非为继承而设计，其底层代码可能在多个双下划线方法中重复。如果你选择此选项，需要进行彻底的测试以确保一致性。例如，如果子类中添加了验证，验证逻辑应复制到其方法中，如 `append`、`insert` 和 `__setitem__`，以确保一致的行为。

*   `UserList` 是在内置的 `list` 不可继承时引入的。它作为一个方便的包装器，通过在单独的 `data` 属性中公开底层列表来简化自定义过程。这是三者中最简单的一种选择，应该优先用于添加一些额外的方法或进行轻微的修改。

*   使用 `MutableSequence` 可能是实现起来最具挑战性的选项，因为它需要从头实现多个抽象方法。使用纯 Python 代码覆盖 `abc.MutableSequence` 的性能不会像内置列表那样好，因为后者在性能上进行了大量优化。然而，如果需要完全控制自定义序列的实现，这是首选选项。

## 结论

列表是 Python 中用于存储可变序列的基本数据结构。它们灵活且多功能，适用于异构数据，并附带许多有用的方法，如 `append`、`insert`、`pop`、`sort` 等。Python 的切片和推导式提供了强大的工作流程，用于创建以及修改列表。

虽然列表由于其动态性和能够存储混合数据类型而适用于各种应用，但它们可能并不总是最有效率的选项。例如，`array.array()` 更适合存储大量统一数据类型的序列，提供更好的性能和内存效率。同样，`collections` 模块中的 `deque` 对于需要从两端快速追加和弹出队列数据结构的情况是最优的。如果不需要可变性，可以使用不可变的序列 `tuple`。

总之，在选择这些序列类型时，必须考虑成员的数据类型、性能约束和定制需求。列表对于通用用途来说是一个很好的平衡点，但元组、数组和双端队列在某些特定用例中表现出色。