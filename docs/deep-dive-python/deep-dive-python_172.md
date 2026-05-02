# 使用
obj = MyClass(42)
obj.display()
"""输出：
Creating class: MyClass
MyClass: Displaying value: 42
"""
```

在这个示例中

1.  我们将 `LoggingMeta` 定义为我们自定义的元类，继承自 `type`。

2.  我们重写了 `__new__` 方法，该方法在创建新类时被调用。此方法接收类名、其基类和属性字典。

3.  在 `__new__` 中，我们向类中添加了一个 `log` 方法，并打印有关类创建的消息。

4.  我们使用 `super().__new__()` 来调用 `type` 的原始类创建方法。

5.  我们使用 `metaclass` 关键字参数将我们的元类应用于 `MyClass`。

6.  当我们创建 `MyClass` 的实例并调用其方法时，我们可以看到元类的影响：
    *   当类被定义时，会打印出“Creating class: MyClass”消息。

    *   `display` 方法可以使用由元类添加的 `log` 方法。

此示例演示了元类如何向类及其实例添加功能，以及在类创建期间执行操作。

### 方法传播

在元类中定义的方法确实可以传播到使用它的类。这允许元类以标准继承方式无法实现的方式将功能注入到类中。例如，考虑以下示例，其中我们定义了一个元类 `Meta`，它有一个自定义方法 `hello` 和一个重写的 `__instancecheck__` 方法：

```
class Meta(type):
def hello(cls):
return "Hello from the metaclass!"
def __instancecheck__(self, instance):
return True
class MyClass(metaclass=Meta):
pass
print(MyClass.hello())  # 输出：Hello from the metaclass!
print(isinstance([1, 2, 3], MyClass))  # 输出：True
```

在这个示例中，`MyClass` 从其元类 `Meta` 继承了 `hello` 方法，允许我们调用 `MyClass.hello()` 并获得预期的输出。此外，`Meta` 中的重写 `__instancecheck__` 方法导致 `isinstance([1, 2, 3], MyClass)` 返回 `True`，展示了元类如何自定义类层次结构中的实例检查。

需要注意的是，以这种方式传播的方法是类方法，而不是实例方法。

### 继承行为

元类可以是一个强大的工具，用于包装整个类层次结构，允许我们在继承的多个级别上应用一致的行为。当使用自定义元类构建类时，其子类自动继承其父类的元类，除非明确指定否则。这意味着元类的影响扩展到整个层次结构。

在下面的示例中，我们定义了一个元类 `Meta`，它有一个打印每次创建类时消息的 `__new__` 方法。它还包括一个自定义方法 `custom_method` 和一个重写的 `__len__` 方法。然后我们创建了一个类层次结构，包括 Parent、Child 和 GrandChild，其中只有 Parent 直接使用 Meta 元类：

```
class Meta(type):
def __new__(cls, name, bases, dct):
print(f"Creating class {name} with Meta")
return super().__new__(cls, name, bases, dct)
def custom_method(cls):
return "This method is from the metaclass!"
def __len__(self):
return 42
class Parent(metaclass=Meta):
pass
class Child(Parent):
pass
class GrandChild(Child):
pass
parent_instance = Parent()
child_instance = Child()
grandchild_instance = GrandChild()
print(f"Parent's metaclass: {type(Parent)}")
print(f"Child's metaclass: {type(Child)}")
print(f"GrandChild's metaclass: {type(GrandChild)}")
print(GrandChild.custom_method())
print(len(GrandChild))
```

代码产生以下输出：

```
Creating class Parent with Meta
Creating class Child with Meta
Creating class GrandChild with Meta
Parent's metaclass: 
Child's metaclass: 
GrandChild's metaclass: 
This method is from the metaclass!

```

尽管 `Child` 和 `GrandChild` 没有直接指定元类，但它们受到 `Meta` 的影响，因为它们从 `Parent` 继承，而 `Parent` 使用了 `Meta`。如输出所示，所有三个类都是使用 `Meta` 创建的，并且它们都可以访问 `custom_method` 和重写的 `__len__` 方法。

## 元类确定顺序

在 Python 中，当创建类时，语言遵循特定的优先级顺序来确定用于类的元类。这个过程称为元类解析，发生在类创建时。

*   首先，Python 检查是否在类定义中显式指定了元类，使用类定义中的 `metaclass` 关键字参数。如果存在，则使用此元类。

*   如果没有指定显式元类，Python 然后查看正在定义的类的基类。它按列表中列出的顺序检查每个基类，并使用找到的第一个元类。如果一个基类指定了元类，则该元类用于新类。

*   如果在基类中没有找到元类，Python 默认使用 `type` 作为元类。这就是为什么 `type` 被称为 Python 中的默认元类。

需要注意的是，如果有多个基类具有不同的元类，Python 将尝试创建一个继承自所有它们的派生元类。如果这不可能，将引发 `TypeError`。

## 元类使用模式

在本节中，我们将探讨常见的元类使用模式和示例，包括开源库代码示例。



### 注册

元类可用于实现自动注册模式。这可以在我们需要跟踪子类或实例以供以后使用的情况下使用，例如在插件系统、命令处理器或类似架构中。

以下 Pandas 的示例说明了这种用法：

```
