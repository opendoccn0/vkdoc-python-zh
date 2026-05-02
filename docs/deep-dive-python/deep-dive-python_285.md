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

```
