# z: KEYWORD_ONLY, default=3
```

上面的代码片段使用签名对象动态获取有关 `sample_function` 参数的信息。

### 访问注解

参数类型和返回类型注解可以通过函数的 `__annotations__` 属性访问，它是一个字典，其中键是参数名称，值是注解。

```
def annotated_function(x: int, y: str = "default") -> bool:
return True
print(annotated_function.__annotations__)
