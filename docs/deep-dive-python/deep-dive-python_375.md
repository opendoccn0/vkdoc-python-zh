# 反序列化对象
with open("class_instance.pkl", "rb") as f:
loaded_obj = pickle.load(f)
print(loaded_obj.value)
"""输出：

"""
```

在上面的代码中，从 pickle 文件中加载的存储对象，并打印 `.value` 属性。请注意，`__init__` 构造函数没有被运行。实例以未初始化的状态创建，然后从 pickle 文件中恢复其属性。

##### 序列化函数限制

函数，无论是内置的还是用户定义的，也通过其完全限定名称进行序列化。这意味着只存储函数名及其所属的模块和类名。函数的代码及其任何属性都不进行序列化。因此，定义模块必须在反序列化环境中可导入，并且模块必须包含指定的函数。

```
import pickle
def my_function(x):
return x * x
