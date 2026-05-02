# 重新打开货架文件以检索数据
with shelve.open("my_shelve.db") as db:
print(db["key3"])  # 输出: {'nested_key': 'nested_value'}
print(db["key1"])  # 输出: value1
```

`shelve` 模块通过处理文件处理、键对象的序列化和存储来简化序列化过程。`shelve` 模块允许通过键存储多个对象，一旦存储，它就允许通过键进行任意访问。

以下是一个开源示例，来自直方图库的片段说明了 `shelve` 的使用：

```
