# 文件：plumbum/path/local.py
class LocalPath(Path):
"""实现本地机路径的类。”
CASE_SENSITIVE = not IS_WIN32
@property
def name(self):
return os.path.basename(str(self))
@property
def dirname(self):
return LocalPath(os.path.dirname(str(self)))
@property
def stem(self):
return self.name.rsplit(os.path.extsep)[0]
...
```

属性方法 `name`、`dirname` 和 `stem` 由具体 `LocalPath` 类根据 `Path` ABC 的规范定义。

注意，类似于静态和类抽象方法，Python 不验证或强制实施 `@property` 装饰器在实现中的使用。这取决于开发者是否选择在具体类中将方法实现为属性。

## 子类化 ABCs



### 使用 `isinstance()` 和 `issubclass()` 与 ABC

ABC 与 Python 内置的 `isinstance()` 和 `issubclass()` 函数无缝集成。这些函数不仅与 ABC 的直接子类一起工作，还与虚拟子类（我们将在稍后讨论）一起工作。

```
from abc import ABC, abstractmethod
class MyABC(ABC):
@abstractmethod
def my_method(self):
pass
class ConcreteClass(MyABC):
def my_method(self):
return "Implemented!"
obj = ConcreteClass()
print(isinstance(obj, MyABC))  # 输出: True
print(issubclass(ConcreteClass, MyABC))  # 输出: True
```

这种行为允许我们在类型检查中使用 ABC，并确保对象遵循预期的接口。

### 使用 ABC 的多重继承

Python 对多重继承的支持也扩展到了 ABC。我们可以创建从多个 ABC 继承的类，结合它们的抽象方法：

```
from abc import ABC, abstractmethod
class MyABC(ABC):
@abstractmethod
def my_method(self):
pass
class AnotherABC(ABC):
@abstractmethod
def another_method(self):
pass
class ConcreteClass(MyABC, AnotherABC):
def my_method(self):
return "First method"
def another_method(self):
return "Second method"
obj = ConcreteClass()
print(isinstance(obj, MyABC))  # Output: True
print(isinstance(obj, AnotherABC))  # Output: True
print(issubclass(ConcreteClass, MyABC))  # Output: True
print(issubclass(ConcreteClass, AnotherABC))  # Output: True
```

当使用 ABC 的多重继承时，我们必须实现所有父 ABC 的所有抽象方法来创建一个具体类。在上面的代码片段中，`ConcreteClass` 应该实现 `my_method()` 和 `another_method()`，以便它可以成功实例化。

### **register()** 方法：注册虚拟子类

ABC 的 `register()` 方法允许我们将一个类注册为 ABC 的虚拟子类。这意味着该类被视为 ABC 的子类，即使它没有显式地从它继承。这在我们需要将现有类修改为被视为 ABC 的子类而不修改其继承时非常有用。

```
from abc import ABC, abstractmethod
class Vehicle(ABC):
@abstractmethod
def drive(self):
pass
class Boat:
def drive(self):
return "Sailing"
