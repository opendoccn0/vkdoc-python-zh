# 输出：Baxter is a dog.
```

在此，`pet_info` 是一个字典，其键与 `describe_pet` 函数的参数名称相对应。

我们还可以在单个函数调用中将 `*` 和 `**` 结合起来，同时解包位置和关键字参数。

```
def greet(name, punctuation, greeting):
    print(f"{greeting}, {name}{punctuation}")
args = ["Alice"]
kwargs = {"greeting": "Hello", "punctuation": "!"}
greet(*args, **kwargs)
