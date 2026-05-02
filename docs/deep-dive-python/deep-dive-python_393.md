# 计算服务的汇总
all_count = len(responses[service_name].values())
implemented_count = len(
[
r
for r in responses[service_name].values()
if not map_to_notimplemented(r)
]
)
implemented_percentage = implemented_count / all_count
aggregated_w.writerow(
{
"service": response["service"],
"implemented_count": implemented_count,
"full_count": all_count,
"percentage": f"{implemented_percentage * 100:.1f}",
}
)
time_end = time.perf_counter_ns()
delta = timedelta(microseconds=(time_end - time_start) / 1000.0)
c.print(f"\n\n 完成。\n 完成总时间：{delta}")
def calculate_percentages():
aggregate = {}
implemented_aggregate = {}
aggregate_list = []
with open("./output-notimplemented.csv", "r") as fd:
reader = csv.DictReader(fd, fieldnames=["service", "operation", "implemented"])
for line in reader:
if line["implemented"] == "implemented":
continue
aggregate.setdefault(line["service"], {}).setdefault(
line["operation"], line
)
for service in aggregate.keys():
vals = aggregate[service].values()
all_count = len(vals)
implemented_count = len([v for v in vals if v["implemented"] == "True"])
implemented_aggregate[service] = implemented_count / all_count
aggregate_list.append(
{
"service": service,
"count": all_count,
"implemented": implemented_count,
"percentage": implemented_count / all_count,
}
)
aggregate_list.sort(key=lambda k: k["percentage"])
with open("implementation_coverage_aggregated.csv", "w") as csv_fd:
writer = csv.DictWriter(
csv_fd, fieldnames=["service", "percentage", "implemented", "count"]
)
writer.writeheader()
for agg in aggregate_list:
agg["percentage"] = f"{agg['percentage'] * 100:.1f}"
writer.writerow(agg)
```
`csv.DictWriter` *用法*:

1.  *打开文件进行写入*:
    *   代码打开两个 CSV 文件进行写入：一个用于详细信息（`implementation_coverage_full.csv`），另一个用于汇总信息（`implementation_coverage_aggregated.csv`）。

2.  *创建* `DictWriter` *对象*:
    *   使用`csv.DictWriter`创建每个文件的写入对象（`full_w`和`aggregated_w`）。这些对象使用文件对象和定义 CSV 结构的字段名列表进行初始化。

3.  *写入标题*:
    *   在两个写入对象上调用`writeheader`方法，将标题行写入每个 CSV 文件。这确保 CSV 文件的第一行包含列名。

4.  *写入行*:
    *   使用`writerow`方法将单个行写入 CSV 文件。对于`full_w`，它写入每个服务操作的详细信息，包括是否实现。对于`aggregated_w`，它写入每个服务的汇总统计数据，例如实现操作的计数和实现百分比。

`csv.DictReader` *用法*:

1.  *打开文件进行读取*:
    *   代码打开一个 CSV 文件（`output-notimplemented.csv`）进行读取。

2.  *创建* `DictReader` *对象*:
    *   使用`csv.DictReader`创建一个读取对象（`reader`），该对象将 CSV 文件读取到字典中。CSV 文件中的每一行都解释为具有由`fieldnames`参数指定的键的字典。

3.  *读取行*:
    *   代码使用 for 循环遍历 CSV 文件中的每一行。处理每一行并将其存储在`aggregate`字典中。循环检查“implemented”字段是否设置为“implemented”，并跳过此类行。对于其他行，它按服务和操作组织数据。



### CSV 方言和嗅探器

CSV 方言是 CSV 格式的变体，它定义了特定的格式参数，例如分隔符、引号字符和行终止符。`csv`模块支持不同的 CSV 方言，这些方言是预定义的参数集。该模块包含一些内置方言，我们也可以使用`csv.register_dialect`函数定义自己的自定义方言。这种灵活性使我们能够处理各种 CSV 格式，而无需每次都手动指定所有参数。

`csv.Sniffer`类用于自动检测 CSV 文件的格式。它可以通过检查文件的样本来推断分隔符、引号字符和其他格式细节。`Sniffer`类还提供了一个方法来确定给定的文件是否有标题行。这在处理格式未知或不一致的 CSV 文件时特别有用，因为它允许我们以编程方式适应不同的 CSV 结构。

以下代码片段显示了如何使用`Sniffer`来检测 CSV 方言：

```
