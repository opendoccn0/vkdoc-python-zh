# 文件：src/trio/_util.py
@final  # No subclassing of NoPublicConstructor itself.
class NoPublicConstructor(ABCMeta):
    """确保私有构造函数的元类。
    如果一个类像这样使用此元类：
    @final
    class SomeClass(metaclass=NoPublicConstructor):
        pass
    元类将确保没有实例可以被初始化。这应该始终与 @final 一起使用。
    如果尝试实例化你的类（SomeClass()），将抛出 TypeError。在类的实现中使用 _create() 代替。
    抛出
    - 如果创建实例，则抛出 TypeError。
    """
    def __call__(cls, *args: object, **kwargs: object) -> None:
        raise TypeError(
            f"{cls.__module__}.{cls.__qualname__} has no public constructor"
        )
    def _create(cls: type[T], *args: object, **kwargs: object) -> T:
        return super().__call__(*args, **kwargs)  # type: ignore
```

`NoPublicConstructor` 元类通过在尝试正常创建实例时引发 `TypeError` 来防止类的直接实例化。相反，实例必须使用 `_create` 方法创建，该方法旨在供内部使用。

### 修改实例创建

元类可用于挂钩到类的实例创建过程。在以下 PySpark 代码中，元类被用来修改某些数据类型的实例创建过程：

```
