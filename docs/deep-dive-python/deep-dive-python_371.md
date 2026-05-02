# 反序列化对象
with open("class.pkl", "rb") as f:
loaded_obj = pickle.load(f)
print(loaded_obj.value)  # 输出：10
print(hasattr(loaded_obj, "attr"))  # 输出：False
```

在这个示例中，类 `MyClass` 被序列化和反序列化。请注意，类属性 `attr` 没有从 pickle 文件中恢复。在反序列化后，属性似乎丢失了。这是预期的，因为第二个文件中定义的 `MyClass` 没有包含该属性。此外，如果我们尝试在对象反序列化的地方完全省略 `MyClass` 的定义，这将导致错误。

我们可以看到，如果类在序列化和反序列化操作期间的定义发生变化，序列化和反序列化类对象可能会出现意外的行为。

##### 类构造函数行为

当类实例被反序列化时，其 `__init__()` 方法通常不会被调用。相反，创建一个未初始化的实例，然后从 pickle 文件中恢复其属性。

```
