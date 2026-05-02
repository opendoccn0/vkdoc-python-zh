# 文件：ray/python/ray/autoscaler/_private/cluster_dump.py
def create_archive_for_remote_nodes(
archive: Archive, remote_nodes: Sequence[Node], parameters: GetParameters
):
"""创建一个存档，结合来自远程节点的数据。
这将并行化从远程节点获取数据的调用。
"""
if not archive.is_open:
archive.open()
with ThreadPoolExecutor(max_workers=MAX_PARALLEL_SSH_WORKERS) as executor:
for remote_node in remote_nodes:
executor.submit(
create_and_add_remote_data_to_local_archive,
archive=archive,
remote_node=remote_node,
parameters=parameters,
)
return archive
```

程序流程仅在所有提交的任务完成后才退出 ThreadPoolExecutor 的上下文管理器。如果我们不关心在线程中执行的函数的返回值（或它们引发的异常），我们可以忽略 future 对象，如上述示例所示。

ThreadPoolExecutor 还有一个 `map` 方法，其结构与内置的 map 函数类似。它接受一个函数和一个可迭代对象作为其参数，并返回一个迭代器。该函数将单独并行调用每个可迭代对象成员。

以下是从 `black` 中的示例，它利用执行器的 `map` 方法来加载 PyPI 上的顶级 Python 包：

```
