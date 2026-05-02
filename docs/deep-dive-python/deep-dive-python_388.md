# 文件：histogram/benchmark/run_benchmarks.py
"""
此脚本在库的先前版本上运行基准测试，以跟踪性能的变化。
"""
import subprocess as subp
import shelve
import json
import argparse
def get_commits():
commits = []
comments = {}
for line in (
subp.check_output(("git", "log", "--oneline")).decode("ascii").split("\n")
):
if line:
ispace = line.index(" ")
hash = line[:ispace]
commits.append(hash)
comments[hash] = line[ispace + 1 :]
commits = commits[::-1]
return commits, comments
def run(results, comments, hash, update):
if not update and hash in results:
return
...
print(hash, "run")
s = subp.check_output(
("./histogram_filling", "--benchmark_format=json", "--benchmark_filter=normal")
)
d = json.loads(s)
if update and hash in results and results[hash] is not None:
d2 = results[hash]
for i, (b, b2) in enumerate(zip(d["benchmarks"], d2["benchmarks"])):
d["benchmarks"][i] = b if b["cpu_time"] < b2["cpu_time"] else b2
results[hash] = d
for benchmark in d["benchmarks"]:
print(benchmark["name"], min(benchmark["real_time"], benchmark["cpu_time"]))
def main():
commits, comments = get_commits()
parser = argparse.ArgumentParser(
description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter
)
parser.add_argument(
"first",
type=str,
default="begin",
help="range 范围内的第一个提交，允许特殊值 `begin`",
)
parser.add_argument(
"last",
type=str,
default="end",
help="range 范围内的最后一个提交，允许特殊值 `end`",
)
parser.add_argument("-f", action="store_true", help="覆盖先前结果")
args = parser.parse_args()
if args.first == "begin":
args.first = commits[0]
if args.last == "end":
args.last = commits[-1]
with shelve.open("benchmark_results") as results:
a = commits.index(args.first)
b = commits.index(args.last)
if args.f:
for hash in commits[a : b + 1]:
del results[hash]
run(results, comments, args.first, False)
run(results, comments, args.last, False)
...
if __name__ == "__main__":
main()
```

从代码中可以看出：

*   脚本使用 `shelve.open("benchmark_results")` 打开名为 `"benchmark_results"` 的货架文件。此文件作为基准测试结果的持久存储。

*   `with` 语句确保在操作完成后正确关闭货架，这对于数据完整性和资源管理非常重要。

*   在 `run` 函数中，结果存储在货架中：

```
results[hash] = d
```

在这里，`hash` 是提交哈希，`d` 是包含基准测试结果的字典。此行使用提交哈希作为键将结果存储在货架中。

*   当脚本运行时，它首先检查给定提交哈希的结果是否已存在于货架中。如果存在并且未设置 `-f`（强制更新）标志，则跳过对该提交运行基准测试。

*   这有助于避免重复的基准测试运行，并通过重用先前存储的结果来加快处理速度。

*   如果设置了 `-f` 标志，则脚本将删除指定提交范围内的现有结果。这确保了基准测试将被重新运行，并且结果将被更新。

### `shelve` 与 `pickle` 的比较

尽管 `shelve` 和 `pickle` 模块在 Python 中都提供了序列化和反序列化 Python 对象的机制，但它们服务于不同的目的，并且具有不同的优点和差异。`shelve` 在内部使用 `pickle` 来处理对象的序列化。

以下是使用 `shelve` 而不是 `pickle` 的关键优点：

1.  *字典-like 接口*:
    *   *Shelve*: 类似于字典，允许使用键轻松存储和检索对象

    *   *Pickle*: 序列化整个对象或集合，需要完整数据加载以进行访问

2.  *持久存储*:
    *   *Shelve*: 自动处理文件存储，允许高效访问和修改单个条目

    *   *Pickle*: 需要手动文件处理进行序列化和反序列化

3.  *易于使用*:
    *   *Shelve*: 通过熟悉的字典 API 简化对象管理，减少样板代码

    *   *Pickle*: 需要更多代码进行文件操作，并且不支持直接访问单个对象

4.  *选择性访问*:
    *   *Shelve*: 允许检索、更新或删除特定条目，而不会影响其他条目

    *   *Pickle*: 需要加载整个数据集才能访问或修改任何部分

#### `shelve` 与 `pickle` 之间的差异

尽管它们有相似之处，但 `shelve` 和 `pickle` 之间有一些重要的差异：

1.  *数据访问*:
    *   *Shelve*: 支持使用键随机访问单个对象

    *   *Pickle*: 提供顺序访问，需要完整数据加载

2.  *存储格式*:
    *   *Shelve*: 使用键-值格式进行存储

    *   *Pickle*: 将对象序列化为字节流

3.  *使用场景*:
    *   *Shelve*: 对于频繁访问单个对象的持久存储（例如，配置、缓存）的理想选择

    *   *Pickle*: 对于序列化整个对象或集合（特别是用于网络传输或复杂数据结构）的最佳选择



## 元帅

Python 中的`marshal`模块用于序列化和反序列化 Python 对象。它主要用于编写和读取 Python 模块的“伪编译”代码，该代码由 Python 解释器用于存储编译后的字节码。`marshal`模块比其他序列化模块（如`pickle`）快得多，但它存在显著的限制和风险。

以下是`marshal`模块中的函数：

*   `marshal.dump(value, file)`: 将`value`的序列化表示写入打开的文件对象`file`

*   `marshal.load(file)`: 从打开的文件对象`file`中读取对象的序列化表示，并重建该对象

*   `marshal.dumps(value)`: 返回`value`的序列化表示作为字节对象

*   `marshal.loads(bytes)`: 反序列化字节对象并重建原始对象

`marshal`模块并不打算成为一个通用序列化模块。由于以下原因，它不推荐用于常规数据序列化或持久化用例：

1.  *对象支持有限*：`marshal`模块仅支持 Python 内置类型的一个子集。它不处理用户定义的类或更复杂的数据结构，这使得它不如`pickle`或`json`等其他序列化模块灵活。

2.  *缺乏向后兼容性*：`marshal`使用的序列化格式在不同 Python 版本之间可能不稳定。这意味着使用一个 Python 版本序列化的数据可能无法用另一个版本反序列化，从而导致潜在的兼容性问题。

3.  `marshal`的主要用例是 Python 解释器内部的，特别是用于读取和写入编译后的字节码。它不打算用于通用序列化任务，并且用于此类目的可能会导致意外的行为和维护挑战。

## CSV

Python 中的`csv`模块提供了从 CSV（逗号分隔值）文件中读取和写入的功能，CSV 文件通常用于以纯文本格式存储表格数据。CSV 文件中的每一行对应于表中的一行，每一行中的字段由逗号或其他分隔符分隔。

### `reader()`和`writer()`函数

`csv.reader`函数用于从 CSV 文件中读取数据。它接受一个可迭代对象（通常是文件对象）并返回一个对象，该对象遍历给定 CSV 文件中的行。每一行作为字符串列表返回。

`csv.writer`函数用于将数据写入 CSV 文件。它接受一个文件对象并返回一个写入对象，该对象将用户数据转换为在给定文件对象上定义的分隔字符串。`writerow`方法一次写入一行，而`writerows`方法可以一次写入多行。

以下示例展示了如何使用这些方法将数据写入和读取 CSV 文件：

```
import csv
data = [
["Name", "Age", "City"],
["Alice", "30", "New York"],
["Bob", "25", "Los Angeles"],
["Charlie", "35", "Chicago"],
]
