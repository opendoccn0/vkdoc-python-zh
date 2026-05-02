# 反序列化函数
with open("function.pkl", "rb") as f:
loaded_function = pickle.load(f)
print(loaded_function(5))  # 输出：10
```

在这个示例中，函数 `my_function` 被序列化和反序列化。函数的代码没有存储在 pickle 文件中；只存储了其名称及其所属的模块。反序列化环境中的模块必须可导入，以便正确恢复函数。在这种情况下，在反序列化之前重新定义函数，并在运行时使用最新的定义。

#### 序列化有状态对象

当在 Python 中处理有状态对象时，`__setstate__()` 和 `__getstate__()` 方法允许我们定义如何保存和恢复对象的状态，这在序列化和反序列化这些对象时非常有用。

##### `__getstate__()` 方法

当对象被序列化时，会调用 `__getstate__()` 方法。它应该返回一个表示对象状态的字典。此字典可以包括需要保存的任何属性。

##### `__setstate__()` 方法

当对象被反序列化时，会调用 `__setstate__()` 方法。它用于定义从 pickle 重新创建保存对象的操作。

以下是一个演示如何使用这些方法的示例：

```
import pickle
class MyClass:
def __init__(self, name, age):
self.name = name
self.age = age
self._secret = "This is a secret attribute"
def __getstate__(self):
