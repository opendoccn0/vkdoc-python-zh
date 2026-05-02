# 从 CSV 文件读取
with open("example.csv", "r") as file:
reader = csv.reader(file)
for row in reader:
print(row)
"""输出：
['Name', 'Age', 'City']
['Alice', '30', 'New York']
['Bob', '25', 'Los Angeles']
['Charlie', '35', 'Chicago']
"""
```

在代码片段中，我们将`data`列表中的 CSV 写入文件，并使用`reader()`函数从文件中检索数据。

### `DictReader`和`DictWriter`类

`csv.DictReader`类将 CSV 文件读取到字典格式。CSV 文件中的每一行都读取为一个字典（或 Python 3.8 之前的`OrderedDict`），其中键来自 CSV 文件的第一行（标题）。这使得通过列名而不是索引访问数据变得容易，这可以提高代码的可读性并减少错误。

`csv.DictWriter`类从字典格式将数据写入 CSV 文件。它接受一个字段名列表（键）并将列表中的每个字典作为 CSV 文件中的一行写入。这对于我们拥有存储在字典中的数据并且希望以结构化方式将其写入 CSV 文件的情况特别有用。

以下是从 localstack 中摘录的代码片段，说明了如何使用字典读取器和写入器对象：




```
