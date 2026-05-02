# 序列化对象
with open("class_instance.pkl", "wb") as f:
pickle.dump(obj, f)
"""输出：
Initialized with value: 10
"""
```

在上面的代码中，`obj` 实例被序列化并存储。此对象可以像以下代码片段中那样被反序列化：

```
