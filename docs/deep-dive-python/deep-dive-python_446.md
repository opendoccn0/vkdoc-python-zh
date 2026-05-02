# 文件：plumbum/colorlib/styles.py
class Style(metaclass=ABCMeta):
    """这个类允许直接调用颜色变化以写入 stdout，``[]`` 调用来包装颜色（或 ``.wrap`` 方法），并且可以在 with 语句中调用。
    """
    __slots__ = ("attributes", "fg", "bg", "isreset", "__weakref__")
    color_class = Color
    """要使用的颜色类。在编写 Style 方法时，永远不要硬编码 ``Color`` 调用。"""
    # 这些必须由子类定义
    # pylint: disable-next=declare-non-slot
    attribute_names: ClassVar[dict[str, str] | dict[str, int]]
    ...
    @abstractmethod
    def __str__(self):
        """基本样式不实现 __str__ 表示。这是子类所需的方法之一。”
        """
```

为了提高效率，`Style` 类被定义为槽类。使用元类而不是继承确保类 `Style` 的槽不被父类修改。然而，Python 3.13 中 `ABC` 类的当前实现也是槽化的，因此在这种情况下使用继承方法将 `Style` 标记为抽象基类不会产生任何重大影响。

## ABC 方法装饰器

`abc` 模块提供了装饰器，我们可以使用它们在抽象基类中定义抽象方法。这些装饰器帮助我们指定哪些方法必须由具体子类实现。

### `@abstractmethod` 装饰器

`@abstractmethod` 装饰器是抽象基类中最常用的装饰器。它将一个方法标记为抽象的，这意味着任何具体子类都必须实现此方法。

如果不实现这些抽象方法，子类将无法实例化，从而在不同实现之间保持一致性和完整性。

```
from abc import ABC, abstractmethod
class Parent(ABC):
    @abstractmethod
    def say_hello(self):
        pass
class Child(Parent):
    def say_hi(self):
        print("Hi")
child_obj = Child()
```

当我们尝试实例化一个没有实现所有抽象方法的子类时，Python 将引发 `TypeError`。运行上面的代码片段将引发错误，如下所示：

```
Traceback (most recent call last):
File ".../abstractmethod.py", line 15, in 
child_obj = Child()
^^^^^^^
TypeError: Can't instantiate abstract class Child with abstract method say_hello
```

类 `Child` 缺少 `say_hello()` 抽象方法的实现，导致错误。请注意，只有在尝试实例化子类时才会引发错误。

当实现所有抽象方法时，代码按预期工作：

```
from abc import ABC, abstractmethod
class Parent(ABC):
    @abstractmethod
    def say_hello(self):
        pass
class Child(Parent):
    def say_hello(self):
        print("Hi")
child_obj = Child()
child_obj.say_hello()  # 输出：Hi
```

类 `Parent` 是抽象的，不能实例化。如果我们尝试为该类创建实例，将引发 `TypeError`：

```
parent_obj = Parent()
"""
Traceback (most recent call last):
File ".../abstractmethod.py", line 18, in 
parent_obj = Parent()
^^^^^^^^
TypeError: Can't instantiate abstract class Parent with abstract method say_hello
"""
```

以下是从库 *Serve* 中使用 `@abstractmethod` 的示例，该库用于在生产中优化和扩展 PyTorch 模型：

```
