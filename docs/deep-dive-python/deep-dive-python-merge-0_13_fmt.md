# 13. Itertools

在前一章中，我们探讨了生成器和迭代器，了解了它们如何帮助我们编写懒加载、内存高效的代码。

Python 的 `itertools` 模块是一组快速、内存高效的工具集合，用于处理迭代器。此模块有助于创建用于高效循环的迭代器，并提供用于处理迭代器的标准库工具。在本章中，我们将探讨 `itertools` 提供的各种函数，了解它们的用例，并查看它们在现实世界场景中的应用示例。

## count

`itertools.count` 用于创建无限迭代器。它默认生成从零开始的连续整数。它还接受 `start` 和 `step` 参数来控制结果行为。由于它生成无限迭代器，因此控制流应手动跳出。

以下来自 `youtube-dl` 的代码片段使用 `count()` 来生成无限迭代器：

```python
# 文件：youtube_dl/extractor/googlesearch.py
def _get_n_results(self, query, n):
    """获取查询的指定数量结果"""
    entries = []
    res = {
        '_type': 'playlist',
        'id': query,
        'title': query,
    }
    for pagenum in itertools.count():
        webpage = self._download_webpage(
            'http://www.google.com/search',
            'gvsearch:' + query,
            note='下载结果页面 %s' % (pagenum + 1),
            query={
                'tbm': 'vid',
                'q': query,
                'start': pagenum * 10,
                'hl': 'en',
            })
        ...
        if (len(entries) >= n) or not re.search(r'id="pnnext"', webpage):
            res['entries'] = entries[:n]
            return res
```

在代码片段中，`itertools.count()` 在 for 循环中使用，以生成 Google 搜索查询的页面编号。每次迭代都会下载一个新的网页，从第一页开始（`pagenum + 1`）。循环无限进行，直到达到所需的结果数量（`n`）或没有更多页面可以获取（通过抓取网页内容中不存在 "pnnext" 来确定）。当这种情况发生时，循环会跳出，函数返回结果。

## cycle

`itertools` 模块中的 `cycle()` 函数返回一个迭代器，它以无限循环的方式产生我们提供的可迭代对象中的元素。当可迭代对象耗尽时，`cycle()` 从头开始。

以下来自 twisted 的示例使用 cycle 为表格内容分配交替类：

```python
# 文件：src/twisted/web/static.py
class DirectoryLister(resource.Resource):
    ...
    def _buildTableContent(self, elements):
        """
        使用 C{self.linePattern} 构建表格内容，并给元素分配奇数和偶数类。
        """
        tableContent = []
        rowClasses = itertools.cycle(["odd", "even"])
        for element, rowClass in zip(elements, rowClasses):
            element["class"] = rowClass
            tableContent.append(self.linePattern % element)
        return tableContent

    def render(self, request):
        """
        渲染 C{self.path} 的内容列表。
        """
        request.setHeader(b"content-type", b"text/html; charset=utf-8")
        ...
        dirs, files = self._getFilesAndDirectories(directory)
        tableContent = "".join(self._buildTableContent(dirs + files))
        ...
        done = self.template % {"header": header, "tableContent": tableContent}
        done = done.encode("utf8")
        return done
```

在代码中，`cycle()` 函数被赋予一个包含两个元素的可迭代对象 `["odd", "even"]`。它将返回一个迭代器，无限地产生“odd”、“even”、“odd”、“even”等。这用于使用交替类样式化表格的行。然后使用 `zip()` 函数将 `elements` 中的每个元素与 `rowClasses` 中的一个类配对。这将导致每个元素交替出现“odd”和“even”类。

## repeat

`itertools.repeat()` 函数用于创建每次访问时都产生相同值的迭代器。它接受两个参数：

1.  需要重复的 `object`。
2.  一个可选参数，表示对象应重复的次数。除非提供此可选参数，否则它将无限期地返回对象。

以下来自 label studio 的代码片段使用 repeat 生成用于 SQL 查询的字符串占位符：

```python
# 文件：label_studio/core/bulk_update_utils.py
def bulk_update(
    objs,
    meta=None,
    update_fields=None,
    exclude_fields=None,
    using="default",
    batch_size=None,
    pk_field="pk",
):
    ...
    if pk_field == "pk":
        pk_field = meta.get_field(meta.pk.name)
    else:
        pk_field = meta.get_field(pk_field)
    connection = connections[using]
    query = UpdateQuery(meta.model)
    compiler = query.get_compiler(connection=connection)
    ...
    lenpks = 0
    for objs_batch in grouper(objs, batch_size):
        pks = []
        parameters = defaultdict(list)
        placeholders = defaultdict(list)
        for obj in objs_batch:
            pk_value, _ = _as_sql(obj, pk_field, query, compiler, connection)
            pks.append(pk_value)
            ...
        parameters = flatten(parameters.values(), types=list)
        parameters.extend(pks)
        n_pks = len(pks)
        del pks
        ...
        in_clause = '"{pk_column}" in ({pks})'.format(
            pk_column=pk_field.column,
            pks=", ".join(itertools.repeat("%s", n_pks)),
        )  # --> (1) 使用 repeat()
        sql = "UPDATE {dbtable} SET {values} WHERE {in_clause}".format(  # nosec
            dbtable=dbtable,
            values=values,
            in_clause=in_clause,
        )
        del values
        lenpks += n_pks
        connection.cursor().execute(sql, parameters)
    return lenpks
```

如注释（1）所示，`itertools.repeat()` 函数在此代码中使用，以生成用于 SQL 查询参数的占位符序列。在此处，`itertools.repeat("%s", n_pks)` 用于创建重复 `n_pks` 次的占位符字符串（`%s`）。然后，此字符串用于 SQL 查询的 `in_clause` 中，以匹配要更新的对象的键（`pks`）。在执行查询时，每个 `%s` 将被替换为实际的键值。

以下是如何在此上下文中使用 `itertools.repeat()` 的简化示例：

```python
import itertools

# 假设我们有 3 个主键
n_pks = 3

# 创建重复 n_pks 次的占位符字符串
placeholders = ", ".join(itertools.repeat("%s", n_pks))
print(placeholders) # 输出：%s, %s, %s
```

在 SQL 查询中，这将如下所示使用：

```sql
UPDATE table SET values WHERE pk_column IN (%s, %s, %s)
```

在执行查询时，每个 `%s` 将被替换为实际的主键值。

来自 `itertools` 模块的 `count`、`cycle` 和 `repeat` 是可以用于创建无限迭代器的函数。

### 产品

`product(*iterables, repeat=1)` 函数返回输入可迭代对象的笛卡尔积。它与嵌套循环等价。例如，`product(A, B)` 返回的结果与 `((x,y) for x in A for y in B)` 相同。

以下是从 Apache Airflow 中提取的代码片段，它使用 `product` 来创建文件名变体：

```python
# 文件：airflow/dev/check_files.py
def expand_name_variations(files):
    return sorted(base + suffix for base, suffix in itertools.product(files, ["", ".asc", ".sha512"]))

def check_upgrade_check(files: list[str], version: str):
    print(f"Checking upgrade_check for version {version}:\n")
    version = strip_rc_suffix(version)
    expected_files = expand_name_variations([
        f"apache-airflow-upgrade-check-{version}-bin.tar.gz",
        f"apache-airflow-upgrade-check-{version}-source.tar.gz",
        f"apache_airflow_upgrade_check-{version}-py2.py3-none-any.whl",
    ])
    return check_all_files(expected_files=expected_files, actual_files=files)
```

在这种情况下，它用于生成所有可能的文件名和后缀的组合。`itertools.product(files, ["", ".asc", ".sha512"])` 将生成一个元组列表，其中每个元组的第一个元素来自 `files` 列表中的文件名，第二个元素来自列表 `["", ".asc", ".sha512"]` 中的后缀。然后，它在一个列表推导式中使用，以创建具有每个可能后缀的新文件名列表。这导致产生如下文件名变体：

*   `filename`
*   `filename.asc`
*   `filename.sha512`

`.asc` 和 `.sha512` 文件是签名文件，可以用于验证原始文件的一致性。

应该记住，`product` 完全消耗输入可迭代对象，在内存中保留值池以生成积。因此，它仅适用于有限输入。

## 排列

`permutations(iterable, r=None)` 函数返回输入可迭代对象中元素的连续 `r` 长度排列。排列按字典序顺序输出。因此，如果输入可迭代对象已排序，则排列元组将按排序顺序生成。

以下是从 `google-research/summae/model.py` 文件中提取的代码示例，它使用 `itertools.permutations` 来生成所有可能的排列：

```python
# 文件：google-research/summae/model.py
def create_perm_label_table(num_s_per_p):
    """创建排列-标签查找表。
    例如，如果 num_s_per_p 是 3，将创建一个键为所有可能排列的字符串的表：{'012', '021', '102', '120', '201', '210'}，值是每个排列的唯一 ID：{0, 1, 2, 3, 4, 5}。
    Args:
        num_s_per_p: 每段句子数，应为 int
    Returns:
        一个查找表，给定一个排列返回一个唯一的类 ID。
    """
    assert isinstance(num_s_per_p, int), type(num_s_per_p)
    perms = list(itertools.permutations(list(range(num_s_per_p))))
    # 例如，当 num_s_per_p = 3 时，perms 如下所示：
    # [(0, 1, 2), (0, 2, 1), (1, 0, 2), (1, 2, 0), (2, 0, 1), (2, 1, 0)].
    perms_as_str = []
    for perm in perms:
        perms_as_str.append("".join(str(n) for n in perm))
    # perms_as_str = ['012', '021', '102', '120', '201', '210'].
    num_s_per_p_factorial = math.factorial(num_s_per_p)  # 6
    # 此表将每个 perms_as_str 中的字符串映射到 0 ~ 5 的唯一 ID。
    return tf.lookup.StaticHashTable(
        tf.lookup.KeyValueTensorInitializer(
            tf.convert_to_tensor(perms_as_str), tf.range(num_s_per_p_factorial)
        ),
        -1,
    )
```

在此代码中，`itertools.permutations` 函数用于生成从 0 到 `num_s_per_p - 1` 的整数列表的所有可能的排列。这里，它如下所示使用：

```python
perms = list(itertools.permutations(list(range(num_s_per_p)))):
```

这一行生成了从 0 到 `num_s_per_p - 1` 的整数列表的所有可能的排列。例如，如果 `num_s_per_p` 是 3，它生成列表 `[(0, 1, 2), (0, 2, 1), (1, 0, 2), (1, 2, 0), (2, 0, 1), (2, 1, 0)]`。使用 `list()` 创建所有排列的完整列表可能会快速耗尽内存，特别是对于大型输入大小，因此更安全地以懒惰方式迭代生成器。

## 组合

`combinations(iterable, r)` 函数返回输入可迭代对象中元素的 `r` 长度子序列。组合按字典序顺序输出。因此，如果输入可迭代对象已排序，则组合元组将按排序顺序生成。

以下是从 `*salt*` 中提取的代码片段，它展示了 `combinations` 的用法：

```python
# 文件：salt/utils/schedule.py
class Schedule:
    def eval(self, now=None):
        """
        评估并执行计划
        """
        ...
        for job, data in schedule.items():
            ...
            # 用于在检测无效选项组合时的快速查找。
            schedule_keys = set(data.keys())
            time_elements = ("seconds", "minutes", "hours", "days")
            scheduling_elements = ("when", "cron", "once")
            invalid_sched_combos = [
                set(i) for i in itertools.combinations(scheduling_elements, 2)
            ]
            if any(i <= schedule_keys for i in invalid_sched_combos):
                log.error(
                    'Unable to use "%s" options together. Ignoring.',
                    '", "'.join(scheduling_elements),
                )
                continue
            ...
            ...
```

在这里，`invalid_sched_combos` 将具有值 `[{'when', 'cron'}, {'when', 'once'}, {'cron', 'once'}]`。这些组合用于检查 `schedule_keys` 集合中是否存在任何无效的调度选项组合。如果找到任何无效组合（即，如果无效组合的任何成员是 `schedule_keys` 的子集），则记录错误消息，并继续到下一个作业。

`itertools` 还包含 `combinations_with_replacement(iterable, r)` 函数，其行为类似于 `combinations`，但允许单个元素重复一次以上。

函数 `product`、`permutations`、`combinations` 和 `combinations_with_replacement` 可用于创建组合迭代器。

从下一节开始，我们将要访问的 `itertools` 函数是那些在 shortest 输入序列上终止的迭代器生成器。

## 累积

`itertools.accumulate` 函数创建一个迭代器，返回累积的结果。默认情况下，它返回累积的总和。它还可以使用其他二进制函数来累积结果。

函数签名如下：

```python
def itertools.accumulate(iterable[, function=operator.add, *, initial=None])
```

`function` 参数可以提供以自定义累积行为。例如，可以将其设置为 `max()` 以获取运行最大值。

如果提供了 `initial` 参数，累积过程将从该值开始。

以下是从 `*aiohttp*` 的示例展示了 `accumulate()` 的用法：

```python
# 文件：aiohttp/cookiejar.py
class CookieJar(AbstractCookieJar):
    def filter_cookies(self, request_url: URL = URL()) -> "BaseCookie[str]":
        """根据其属性返回此 jar 的 cookie。"""
        ...
        if is_ip_address(hostname):
            if not self._unsafe:
                return filtered
            domains: Iterable[str] = (hostname,)
        else:
            # 获取可能匹配 cookie 的所有子域名（例如 "foo.bar.com", "bar.com", "com"）
            domains = itertools.accumulate(
                reversed(hostname.split(".")), lambda x, y: f"{y}.{x}"
            )  # --> (1)

        # 获取可能匹配 cookie 的所有路径前缀（例如 "", "/foo", "/foo/bar"）
        paths = itertools.accumulate(
            request_url.path.split("/"), lambda x, y: f"{x}/{y}"
        )  # --> (2)

        # 创建每个 (域名，路径) 对的组合。
        pairs = itertools.product(domains, paths)

        # 点 2：https://www.rfc-editor.org/rfc/rfc6265.html#section-5.4
        cookies = itertools.chain.from_iterable(
            self._cookies[p].values() for p in pairs
        )
        path_len = len(request_url.path)
        for cookie in cookies:
            name = cookie.key
            domain = cookie["domain"]
            if (domain, name) in self._host_only_cookies:
                if domain != hostname:
                    continue

            # 跳过当 cookie 有尾部斜杠但请求没有的边缘情况。
            if len(cookie["path"]) > path_len:
                continue
            if is_not_secure and cookie["secure"]:
                continue

            # 使用 Morsel 是至关重要的，这样就可以保留基于 cookie 版本的 coded_value
            mrsl_val = cast("Morsel[str]", cookie.get(cookie.key, Morsel()))
            mrsl_val.set(cookie.key, cookie.value, cookie.coded_value)
            filtered[name] = mrsl_val
        return filtered
```

在这段代码（注释 `(1)` 和 `(2)`）中，`itertools.accumulate` 用于生成所有可能匹配 cookie 的子域名和路径前缀。

对于域名，`itertools.accumulate` 与通过 “.” 分割的反向主机名以及一个 lambda 函数一起使用，该函数在元素之间使用 “.” 连接元素。这会生成所有可能匹配 cookie 的子域名。例如，如果主机名是 `foo.bar.com`，该函数将生成 `com`，`bar.com` 和 `foo.bar.com`。

同样，对于路径，`itertools.accumulate` 与通过 “/” 分割的请求 URL 路径以及一个 lambda 函数一起使用，该函数在元素之间使用 “/” 连接元素。这会生成所有可能匹配 cookie 的路径前缀。例如，如果路径是 `/foo/bar`，该函数将生成 `/foo` 和 `/foo/bar`。

然后使用这些累积结果来创建每个 (域名，路径) 对的组合，这些组合用于过滤 cookie。

## 批处理

`itertools` 中的 `batched` 函数用于将可迭代对象中的项目分组为固定大小的批次或块。该函数以懒惰的方式消耗输入可迭代对象，并在当前批次满或可迭代对象耗尽时立即产生结果。

以下是从 `*CPython 的*` `concurrent.futures` 模块中的示例，它使用了 `batched` 函数：

```python
# 文件：Lib/concurrent/futures/process.py
class ProcessPoolExecutor(_base.Executor):
    def map(self, fn, *iterables, timeout=None, chunksize=1):
        """返回与 map(fn, iter) 等效的迭代器。"""
        if chunksize < 1:
            raise ValueError("chunksize must be >= 1")
        ...
        results = super().map(partial(_process_chunk, fn),
                              itertools.batched(zip(*iterables), chunksize),
                              timeout=timeout)
        return _chain_from_iterable_of_lists(results)
```

在这里，`zip(*iterables)` 用于将输入可迭代对象组合成一个可迭代对象，其中每个项目都是一个包含来自每个输入可迭代对象的一个项目的元组。

然后 `batched` 函数接受这个组合的可迭代对象和 `chunksize` 作为输入，并返回一个迭代器，该迭代器以 `chunksize` 的大小产生组合可迭代对象中的项目。这些块随后被传递给父类 `_base.Executor` 的 `map` 函数，以及要应用于每个块的函数 `fn`。

这种对 `batched` 的使用允许对大型可迭代对象进行有效的并行处理，因为数据可以被分成可管理的块，这些块可以独立处理。

## 连接

`itertools` 模块中的 `chain` 函数用于将多个可迭代对象连接成一个单独的可迭代对象。它有效地从多个输入序列创建一个单一序列，允许我们像处理一个序列一样遍历它们。

以下是从 `*bridgy*` 的示例展示了 `chain` 的用法：

```python
# 文件：bridgy/cron.py
@app.route("/cron/replace_poll_tasks")
def replace_poll_tasks():
    """查找缺少其投票任务的来源并添加新的任务。"""
    queries = [
        cls.query(
            Source.features == "listen",
            Source.status == "enabled",
            Source.last_poll_attempt < util.now() - timedelta(days=2),
        )
        for cls in models.sources.values()
        if cls.AUTO_POLL
    ]
    for source in itertools.chain(*queries):
        age = util.now() - source.last_poll_attempt
        logger.info(
            f"{source.bridgy_url()} 最后一次轮询 {age} 天前。添加新的轮询任务。"
        )
        util.add_poll_task(source)
    return ""
```

在提供的代码中，`itertools.chain(*queries)` 用于遍历 `queries` 列表中的所有查询。`queries` 列表是通过遍历 `models.sources` 中的所有值创建的。对于每个将 `AUTO_POLL` 设置为 True 的源类 (`cls`)，创建一个查询。这个查询查找具有功能 “listen”、已启用并且在过去两天内没有尝试轮询的来源。结果是包含可能满足这些条件的多个源对象的查询列表。使用 `*` 运算符将此查询列表解包，然后传递给 `chain`。

`Itertools` 还提供了一个 `chain.from_iterable()`，它是 `chain()` 的一个替代构造函数。虽然 `chain` 接受多个可迭代对象作为单独的参数，但 `chain.from_iterable` 接受一个包含可迭代对象的可迭代对象。这种差异允许 `chain.from_iterable` 处理动态列表的可迭代对象。

## 压缩

`compress` 函数会从可迭代对象中选择性地过滤元素。它接受两个可迭代对象作为参数：

1.  要过滤的数据
2.  一个布尔值的可迭代对象 `selector`

只有当数据可迭代对象中的对应选择器为 `True` 时，其元素才包含在输出中。这可以用于选择性地过滤元素或应用掩码。

以下是从 `*alphamissense*` 的示例中展示的 `compress` 的一个示例用法：

```python
# 文件：alphamissense/data/parsers.py
def remove_empty_columns_from_stockholm_msa(stockholm_msa: str) -> str:
    """从 Stockholm MSA 中删除空列（仅包含破折号）。"""
    processed_lines = {}
    unprocessed_lines = {}
    for i, line in enumerate(stockholm_msa.splitlines()):
        if line.startswith("#=GC RF"):
            ...
            mask = []
            for j in range(len(first_alignment)):
                for _, unprocessed_line in unprocessed_lines.items():
                    prefix, _, alignment = unprocessed_line.rpartition(" ")
                    if alignment[j] != "-":
                        mask.append(True)
                        break
                else:  # 每行都包含破折号 - 空列。
                    mask.append(False)

            # 为处理添加掩码的参考注释。
            unprocessed_lines[reference_annotation_i] = reference_annotation_line
            if not any(mask):  # 所有列都是空的。为块输出空行。
                for line_index in unprocessed_lines:
                    processed_lines[line_index] = ""
            else:
                for line_index, unprocessed_line in unprocessed_lines.items():
                    prefix, _, alignment = unprocessed_line.rpartition(" ")
                    masked_alignment = "".join(
                        itertools.compress(alignment, mask)
                    )  # (1)
                    processed_lines[line_index] = f"{prefix} {masked_alignment}"
            ...
```

在代码中，`itertools.compress` 用于从特定文本格式中的序列表中删除空列。`mask` 列表是一个布尔掩码，其中每个位置对应于对齐中的列。如果一个列不为空（即，它至少包含一个非破折号字符），则 `mask` 列表中对应的位置为 `True`；否则，为 `False`。

带有 `itertools.compress` 的行（标记为 `(1)`）使用此 `mask` 来过滤对齐字符串。它只保留 `mask` 为 `True` 的位置处的字符，从而有效地删除空列。

## dropwhile

`itertools` 中的 `dropwhile` 函数接受两个参数：一个 `predicate` 和一个 `iterable`。它会在指定的 `predicate` 为真时从 `iterable` 的开始处删除元素。一旦 `predicate` 变为假，则返回其余元素，而不再进一步检查 `predicate`。

以下是从库 `*skorch*` 中的片段说明了 `dropwhile` 的用法：

```python
# 文件：skorch/_version.py
def _cmpkey(epoch, release, pre, post, dev, local):
    ...
    # 当我们比较一个发布版本时，我们希望将其与所有尾部零进行比较。因此，我们将列表反转，删除所有现在成为前导零的零，直到我们遇到非零的元素，然后取其余的，将其重新反转回正确的顺序，并将其转换为元组，用作排序键。
    release = tuple(
        reversed(
            list(
                itertools.dropwhile(
                    lambda x: x == 0,
                    reversed(release),
                )
            )
        )
    )
    ...
```

在代码中，`itertools.dropwhile` 用于从反转的发布版本号列表中删除前导零。lambda 函数 `lambda x: x == 0` 是检查元素是否为零的谓词。`itertools.dropwhile` 函数在反转列表中删除元素，直到它们为零。一旦遇到非零元素，它就停止删除，并返回其后的所有元素。然后列表被反转回正确的顺序，并转换为元组以获取正确的版本号进行比较。

## filterfalse

`filterfalse` 函数是内置的 `filter` 函数的逆函数。类似于 `dropwhile`，它接受两个参数，一个 `predicate` 和一个 `iterable`。它返回满足指定 `predicate` 为假的可迭代对象中的元素。这对于排除满足特定条件的元素非常有用。

以下是从 CPython 中的片段展示了 `filterfalse` 的用法示例：

```python
# 文件：cpython/Lib/importlib/resources/_common.py
def _infer_caller():
    """
    遍历堆栈并找到第一个不在当前模块中的调用者的帧。
    """
    def is_this_file(frame_info):
        return frame_info.filename == __file__
    def is_wrapper(frame_info):
        return frame_info.function == "wrapper"
    not_this_file = itertools.filterfalse(is_this_file, inspect.stack())

    # 也排除 'wrapper'，因为调用堆栈中的 singledispatch
    callers = itertools.filterfalse(is_wrapper, not_this_file)
    return next(callers).frame
```

在代码片段中，`filterfalse` 被使用两次。

第一次使用 `filterfalse` 在以下行：

```python
not_this_file = itertools.filterfalse(is_this_file, inspect.stack())
```

在这里，`filterfalse` 用于过滤掉调用堆栈中不是来自当前文件的帧。`is_this_file` 函数检查帧的文件名是否与当前文件的文件名 (`__file__`) 相同。如果是，`filterfalse` 过滤掉它，因为这些帧返回 `True`，而 `filterfalse` 只保留函数返回 `False` 的元素。

第二次使用 `filterfalse` 用于过滤掉之前结果 (`not_this_file`) 中不是来自名为“wrapper”的函数的帧。最终结果 `callers` 是一个迭代器，遍历调用堆栈中的帧，这些帧既不是来自当前文件也不是来自名为“wrapper”的函数。然后 `next(callers).frame` 行返回第一个这样的调用者的帧。

## groupby

`itertools.groupby` 函数根据相同的键值将可迭代对象中的元素分组。它返回键和元素组，这使得根据公共属性对数据进行分类或聚合非常有用。它接受两个参数：`iterable` 和 `key`。`key` 参数是可选的。如果没有指定或为 `None`，则使用身份函数。

```python
# 文件：plugincompat/web.py
def get_latest_versions(names_and_versions):
    """
    从给定的 (name, version) 列表中返回一个 (name, version) 迭代器，但只返回包的最新版本。
    """
    names_and_versions = sorted((name, parse(version)) for (name, version) in names_and_versions)
    for name, grouped_versions in itertools.groupby(names_and_versions, key=lambda x: x[0]):
        name, loose_version = list(grouped_versions)[-1]
        yield name, str(loose_version)
```

在这段代码中，提供的键函数是 `lambda x: x[0]`，这意味着元素根据每个元组的第一个元素（包名）进行分组。

代码的工作原理如下：

1.  `names_and_versions` 列表被排序。`parse` 函数应用于每个元组的版本部分，将版本字符串转换为可以正确排序的格式。

2.  排序后的列表然后使用 `itertools.groupby` 按包名进行分组。这会产生一个元组的迭代器，其中第一个元素是包名，第二个元素是该包的所有 (name, version) 元组的迭代器。

3.  对于每个组，`list(grouped_versions)[-1]` 用于获取组中的最后一个 (name, version) 元组。由于列表在分组之前已排序，这将是最高的版本号元组。

4.  函数随后产生包名和版本字符串的表示。这意味着该函数是一个生成器，每次迭代时都会返回一个新的 (name, version) 元组，直到返回原始列表中每个包的最新版本。

## islice

`islice` 函数允许对可迭代对象进行切片。它与内置的 `slice`（在序列上工作）类似，但适用于可迭代对象。它返回由索引范围（起始、停止和步长）指定的可迭代对象中的选定元素。这对于处理不支持直接索引或切片的可迭代对象（如生成器或迭代器）非常有用，可以有效地访问数据的具体部分。

其签名与 `slice` 类似，如下所示：

```python
def islice(iterable, stop)
def islice(iterable, start, stop[, step])
```

它可以与可迭代对象一起使用，并

1.  一个 `stop` 值

2.  `start` 和 `stop`，可选的 `step`

参数的使用如下：

*   从可迭代对象中跳过元素，直到达到 `start`。

*   如果 `stop` 被指定为 `None`，则迭代继续，直到迭代器耗尽。否则，它停止在指定的位置。

*   如果 `step` 是 `None`，则步长默认为 1。使用大于 1 的步长会导致跳过项目。

以下 Apache Spark 中的代码使用 `islice` 从迭代器生成元素批次：

```python
# 文件：python/pyspark/shuffle.py
class ExternalSorter:
    def __init__(self, memory_limit, serializer=None):
        self.memory_limit = memory_limit
        self.local_dirs = _get_local_dirs("sort")
        self.serializer = _compressed_serializer(serializer)
        ...
    def sorted(self, iterator, key=None, reverse=False):
        """
        对迭代器中的元素进行排序，当内存超过限制时进行外部排序。
        """
        global MemoryBytesSpilled, DiskBytesSpilled
        batch, limit = 100, self._next_limit()
        chunks, current_chunk = [], []
        iterator = iter(iterator)
        while True:

            # 在批次中挑选元素
            chunk = list(itertools.islice(iterator, batch))
            current_chunk.extend(chunk)
            if len(chunk) < batch:
                break
            used_memory = get_used_memory()
            ...
```

在这段代码中，`islice(iterator, batch)` 用于从 `iterator` 获取下一个 `batch` 数量的项目。这在一个循环中完成，直到迭代器中剩余的项目数量少于 `batch`，此时循环中断。

## pairwise

`itertools.pairwise` 从可迭代对象生成连续元素对。例如，`list(pairwise([1, 2, 3, 4]))` 将生成 `[(1, 2), (2, 3), (3, 4)]`。

以下来自 *cloudnetpy* 的示例说明了 `pairwise` 的用法：

```python
# 文件：cloudnetpy/instruments/vaisala.py
def split_string(string: str, indices: list) -> list:
    """在索引之间分割字符串。
    注意
    可以跳过字符串开头和结尾的字符，但不能跳过中间的字符。
    示例
    >>> s = 'abcde'
    >>> indices = [1, 2, 4]
    >>> split_string(s, indices)
    ['b', 'cd']
    """
    return [string[n:m] for n, m in itertools.pairwise(indices)]
```

在上面的 `split_string` 函数中，如果字符串参数是 `'abcde'` 且索引参数是 `[1, 2, 4]`，`itertools.pairwise(indices)` 将产生对 `(1, 2)` 和 `(2, 4)`。然后字符串在这些索引对之间被切片，产生子字符串 `'b'` 和 `'cd'`。

## starmap

`starmap` 将函数应用于从可迭代对象中的元组解包的参数。它与内置的 `map` 函数有些类似。`map` 函数适用于接受单个参数的函数，而 `starmap` 将函数应用于可迭代对象中的元组解包的参数。

例如，`list(starmap(math.pow, [(2, 3), (3, 2), (10, 3)]))` 将产生输出 `[8.0, 9.0, 1000.0]`。

以下代码片段说明了 `starmap` 的用法：

```python
# 文件：pyomo/core/base/piecewise.py
def _characterize_function(name, tol, f_rule, model, points, *index):
    """
    生成一系列范围值并检查凸性/凹性。假设域点按递增顺序排序。
    """
    points = [value(_p) for _p in points]
    ...
    values = [value(_p) for _p in values]
    step = False
    try:
        slopes = [
            (values[i] - values[i - 1]) / (points[i] - points[i - 1])
            for i in range(1, len(points))
        ]
    except ZeroDivisionError:

        # 我们有一个阶梯函数
        step = True
        slopes = [
            (
                (None)
                if (points[i] == points[i - 1])
                else ((values[i] - values[i - 1]) / (points[i] - points[i - 1]))
            )
            for i in range(1, len(points))
        ]

    # TODO: 当两个连续线段的斜率几乎相等时发出警告，这可能是由于用户错误，可能会引起求解器问题。

    #       *** 这已经在下面做了，但可能有一个更正确的方法通过 Pyomo 发送此警告。

    #       *** This is already done below but there is probably a more correct way

    #           to send this warning through Pyomo
    if not all(
        itertools.starmap(
            lambda x1, x2: (
                (True) if ((x1 is None) or (x2 is None)) else (abs(x1 - x2) > tol)
            ),
            zip(slopes, itertools.islice(slopes, 1, None)),
        )
    ):
        msg = (
            "**警告：分段组件 '%s[%s]' 检测到连续分段段的斜率在 "
            + str(tol)
            + " 以内。有关如何禁用此警告的信息，请参阅分段帮助文档。"
        )
        if index == ():
            index = None
        print(msg % (name, flatten_tuple(index)))
        ...
```

在上面的代码中，`itertools.starmap` 用于将 lambda 函数应用于每个连续斜率的对。lambda 函数检查斜率是否为 `None` 或斜率之间的绝对差是否大于容差值 `tol`。

`zip(slopes, itertools.islice(slopes, 1, None))` 生成连续斜率的对。`itertools.islice(slopes, 1, None)` 用于创建一个新的可迭代对象，它从 `slopes` 的第二个元素开始，有效地将原始 `slopes` 可迭代对象向右移动一个位置。

`all` 函数检查由 `itertools.starmap` 返回的可迭代对象的所有元素是否为 `True`。如果任何一对斜率不满足条件，`all` 将返回 `False` 并打印一条警告消息。

## takewhile

`itertools.takewhile` 创建一个可迭代对象，只要条件为真，就返回另一个可迭代对象中的元素。

例如，`list(takewhile(lambda x: x < 5, [1, 2, 3, 5, 1, 2]))` 将给出 `[1, 2, 3]`。

以下来自 *ibis* 库的代码片段说明了 `takewhile` 的用法：

```python
# 文件：ibis/util.py
def append_admonition(
    func: Callable, *, msg: str, body: str = "", kind: str = "warning"
) -> str:
    """将 `kind` 警告与 `msg` 添加到 `func` 的文档字符串中。”
    """
    if docstr := func.__doc__:
        preamble, *rest = docstr.split("\n\n", maxsplit=1)

        # 计算前导空格并将它们添加到弃用警告中，以便文档字符串正确解析
        leading_spaces = " " * sum(
            1 for _ in itertools.takewhile(str.isspace, rest[0] if rest else [])
        )
        lines = [f"::: {{.callout-{kind}}}", f"## {msg}", ":::"]
        admonition_doc = textwrap.indent("\n".join(lines), leading_spaces)
        if body:
            rest = [indent(body, spaces=len(leading_spaces) + 4), *rest]
        docstr = "\n\n".join([preamble, admonition_doc, *rest])
        ...
    return docstr
```

在这种情况下，可调用谓词是 `str.isspace`，它检查字符串是否只包含空白。可迭代对象是 `rest[0] if rest else []`，如果存在，则是其余文档字符串的第一段，否则是一个空列表。`itertools.takewhile(str.isspace, rest[0] if rest else [])` 将返回一个迭代器，它产生其余文档字符串第一段的起始空白。

`sum(1 for _ in ...)` 部分然后计算此迭代器中的元素数量，即起始空白的数量。这个计数用于创建一个空格字符串（`" " * count`），该字符串用于缩进文档字符串中的警告，以便它与其余文档字符串正确对齐。

## tee

`itertools.tee` 将单个可迭代对象拆分为多个独立的迭代器。它通常在我们需要多次遍历同一个可迭代对象而不重新评估它时使用。

它的签名如下：

```
itertools.tee(iterable, n=2)
```

`n` 是从可迭代对象生成的独立迭代器的数量。

例如，`a, b = tee([1, 2, 3]); list(a), list(b)` 在控制台中将返回 `([1, 2, 3], [1, 2, 3])`。

以下是从 *oppia* 库中 `tee` 使用的示例：

```
# 文件：oppia/core/utils.py
def partition(
    iterable: Iterable[T],
    predicate: Callable[..., bool] = bool,
    enumerated: bool = False
) -> Tuple[
    Iterable[Union[T, Tuple[int, T]]],
    Iterable[Union[T, Tuple[int, T]]]]:
    """根据谓词返回两个生成器，将可迭代对象分割。
    注意：谓词对每个项目最多调用一次。
    示例：
        is_even = lambda n: (n % 2) == 0
        evens, odds = partition([10, 8, 1, 5, 6, 4, 3, 7], is_even)
        assert list(evens) == [10, 8, 6, 4]
        assert list(odds) == [1, 5, 3, 7]
    参数：
        iterable: 可迭代对象。任何类型的可迭代对象。
        predicate: 可调用对象。一个接受项目并返回 True 或 False 的函数。
        enumerated: 布尔值。分区是否应包括它们的原始索引。
    返回：
        tuple(iterable, iterable)。两个不同的生成器。第一个生成器将包含通过谓词的值。第二个将包含未通过谓词的值。如果枚举为 True，则生成器将产生 (索引，项目) 对。否则，生成器将单独产生项目。
    """
    if enumerated:
        new_iterable: Iterable[Union[T, Tuple[int, T]]] = enumerate(
            iterable)
        old_predicate = predicate
        predicate = lambda pair: old_predicate(pair[1])
    else:
        new_iterable = iterable

    # 在同一个可迭代对象上创建两个不同的生成器。内存高效。
    true_part, false_part = itertools.tee(
        (i, predicate(i)) for i in new_iterable)
    return (
        (i for i, predicate_is_true in true_part if predicate_is_true),
        (i for i, predicate_is_true in false_part if not predicate_is_true))
```

在 `partition()` 函数中，`tee()` 函数用于根据谓词函数将可迭代对象拆分为两部分。`true_part` 迭代器将包含谓词函数返回 True 的值，而 `false_part` 迭代器将包含谓词函数返回 False 的值。这是通过使用生成器表达式来过滤 `true_part` 和 `false_part` 迭代器，基于谓词函数的结果来实现的。

## zip_longest

`zip_longest` 用于将多个可迭代对象中的元素组合起来，用指定的填充值填充缺失的值。`zip_longest` 与 `zip` 函数类似，因为它将多个可迭代对象中的元素组合成元组。但它在最长的可迭代对象耗尽后继续进行，用指定的填充值填充较短的迭代对象。

例如，`list(zip_longest('AB', '1234', fillvalue='-'))` 将输出 `[('A', '1'), ('B', '2'), ('-', '3'), ('-', '4')]`。

以下是从 *salt* 中 `itertools.zip_longest` 使用的示例：

```
# 文件：salt/key.py
class KeyCLI:
    """
    管理密钥 CLI 操作
    """
    def __init__(self, opts):
        self.opts = opts
        self.client = salt.wheel.WheelClient(opts)
        self.key = Key

        # 为无主模式实例化密钥对象
        if not opts.get("eauth"):
            self.key = self.key(opts)
            self.auth = None
        ...
    def _get_args_kwargs(self, fun, args=None):
        argspec = salt.utils.args.get_function_argspec(fun)
        if args is None:
            args = []
        if argspec.args:

            # 以相反的顺序迭代，以确保我们得到正确位置参数的默认值。
            for arg, default in itertools.zip_longest(
                reversed(argspec.args), reversed(argspec.defaults or ())
            ):
                args.append(self.opts.get(arg, default))

            # 将 args 反转，以确保它们处于正确的顺序
            args = args[::-1]
        if argspec.keywords is None:
            kwargs = {}
        else:
            args, kwargs = salt.minion.load_args_and_kwargs(fun, args)
        return args, kwargs
```

在这段代码中，`zip_longest` 用于以相反的顺序迭代 `argspec.args` 和 `argspec.defaults`。`argspec.args` 是函数 `fun` 所接受的参数名称列表，而 `argspec.defaults` 是这些参数的默认值列表。

`zip_longest` 函数将每个参数名称与其对应的默认值配对。如果函数的参数名称多于默认值（这是常见的，因为并非所有函数参数都有默认值），`zip_longest` 将额外的参数名称与 `None` 配对。

## 结论

`itertools` 模块提供了一系列用于处理迭代器的工具。它将帮助我们通过创建和操作迭代器的快速、内存高效的工具来优化我们的代码。在本章中，我们探讨了各种 `itertools` 函数，每个函数都旨在处理特定任务并增强循环和数据处理的性能。通过使用像 `count()`、`cycle()` 和 `repeat()` 这样的函数，我们可以生成无限序列。像 `chain()`、`compress()` 和 `filterfalse()` 这样的工具使我们能够轻松地组合和过滤迭代器，而 `product()`、`permutations()` 和 `combinations()` 则使我们能够执行组合运算。此外，像 `accumulate()`、`groupby()` 和 `tee()` 这样的高级函数提供了强大的方法来聚合、分组和复制迭代器，以处理复杂的数据转换。