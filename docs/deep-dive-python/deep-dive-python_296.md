# 文件：bridgy/cron.py
@app.route("/cron/replace_poll_tasks")
def replace_poll_tasks():
"""查找缺少其投票任务的来源并添加新的任务。””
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
f"{source.bridgy_url()} 最后一次轮询 {age} 天前。添加新的轮询任务。””
)
util.add_poll_task(source)
return ""
```

在提供的代码中，`itertools.chain(*queries)` 用于遍历 `queries` 列表中的所有查询。`queries` 列表是通过遍历 `models.sources` 中的所有值创建的。对于每个将 `AUTO_POLL` 设置为 True 的源类 (`cls`)，创建一个查询。这个查询查找具有功能 “listen”、已启用并且在过去两天内没有尝试轮询的来源。结果是包含可能满足这些条件的多个源对象的查询列表。使用 `*` 运算符将此查询列表解包，然后传递给 `chain`。

Itertools 还提供了一个 `chain.from_iterable()`，它是 `chain()` 的一个替代构造函数。虽然 `chain` 接受多个可迭代对象作为单独的参数，但 `chain.from_iterable` 接受一个包含可迭代对象的可迭代对象。这种差异允许 `chain.from_iterable` 处理动态列表的可迭代对象。



## 压缩

`compress` 函数会从可迭代对象中选择性地过滤元素。它接受两个可迭代对象作为参数：

1. 要过滤的数据

2. 一个布尔值的可迭代对象 `selector`

只有当数据可迭代对象中的对应选择器为 `True` 时，其元素才包含在输出中。这可以用于选择性地过滤元素或应用掩码。

以下是从 *alphamissense* 的示例中展示的 `compress` 的一个示例用法：

```
