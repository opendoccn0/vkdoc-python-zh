# 反序列化数据
with open("data.pkl", "rb") as f:
loaded_data = pickle.load(f)
print(loaded_data)
"""
{
"integer": 42,
"float": 3.14,
"string": "hello",
"list": [1, 2, 3],
"dict": {"key": "value"},
}
"""
```

*示例 2*：**序列化用户定义的类对象**

```
import pickle
class MyClass:
def __init__(self, value):
self.value = value
obj = MyClass(10)
