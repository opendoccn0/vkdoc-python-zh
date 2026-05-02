# 文件：cpython/Lib/typing.py
class _Final:
"""用于禁止子类化的混入类。”
__slots__ = ("__weakref__",)
def __init_subclass__(cls, /, *args, **kwds):
if "_root" not in kwds:
raise TypeError("Cannot subclass special typing classes")
```

在这段代码片段中，`__init_subclass__`方法被用作防止某些特殊类型类子类化的机制。以下是其使用方法的分解：

1.  `_Final`类被定义为可以用于禁止子类化的混入类。

2.  在此类中覆盖了`__init_subclass__`方法。每当创建`_Final`的子类时，都会自动调用此方法。

3.  方法检查关键字参数`"_root"`是否存在于`kwds`字典中。此参数由类型模块内部使用，以允许某些子类。

4.  如果`"_root"`不在`kwds`中，则方法会引发带有消息“Cannot subclass special typing classes”的`TypeError`。

5.  这实际上阻止了任何外部代码从继承自`_Final`的类中子类化，除非它们以某种方式知道并提供了`_root`关键字参数。

在这里使用`__init_subclass__`是一种干净且直接的方式来强制执行子类化限制。它允许类型模块以比使用元类更明确、更易于管理的方式创建旨在最终（不可子类化）的类。



### 类装饰器

Python 中的类装饰器提供了一种在类定义时修改或增强其行为的方法。它们通过在类声明上方使用“@”符号来应用，可以用来添加方法、更改属性或改变类的整体功能。与元类不同，类装饰器在其影响上更为局部化，并且不会自动将更改传播到子类。对于许多用例，它们为元类提供了一个更简单的替代方案，允许开发人员在不影响整个层次结构的情况下，钩入特定类的对象创建过程。

以下是一个 Django 中类装饰器函数的示例，它修改类以使它们与 Django 的 HTML 转义系统兼容：

```
