# 10. 元类

在前一章中，我们探讨了 Python 的装饰器——允许我们以干净和可重用的方式修改或增强其他函数或类行为的函数。

在本章中，我们将重点转向元编程——一种强大的技术，允许我们编写可以操纵或生成其他代码的代码。Python 的动态性和内省功能使得元编程特别易于访问和表达。其核心是元类，它允许我们控制类本身的创建和行为。虽然类是对象的蓝图，但元类是类的蓝图。

我们将深入了解元类的工作原理、何时使用它们以及它们如何帮助我们拦截类创建、强制执行编码模式和在高级用例中动态修改行为。

## 类创建过程

当我们定义一个 Python 类时，类创建过程遵循一系列特定的步骤。这些步骤如下：

1.  MRO 条目被解析：确定方法解析顺序（MRO）。这确定了 Python 将按何种顺序在类层次结构中搜索方法。我们已经在第 7 章关于类的章节中讨论了 MRO。
2.  确定适当的元类：在 Python 中，每个类都有一个与其关联的元类。此步骤确定类的适当元类。我们将在接下来的章节中详细探讨此过程。
3.  准备类命名空间：类有一个命名空间字典（参见第 7 章节中“命名空间字典”部分），它存储类属性和方法。此步骤允许自定义命名空间的初始化方式。
4.  执行类主体：类定义中的代码被执行。这包括方法定义、类变量以及任何其他语句。这些被添加到之前步骤中创建的命名空间中。
5.  创建类对象：在此步骤中，通过调用适当的元类方法最终创建类。

我们将在接下来的章节中详细探讨元类在此过程中的作用。

## Python 中的 `type`

`type` 内置函数可以用一个或三个参数调用。

### 使用单个参数调用

当 `type` 用单个参数调用时，它揭示传递给参数的对象的类型。它最常用于此目的。

以下代码片段说明了这种用法：

```python
x = 42
print(type(x))  # <class 'int'>
y = 3.14
print(type(y))  # <class 'float'>
s = "Hello, World!"
print(type(s))  # <class 'str'>
my_list = [1, 2, 3]
print(type(my_list))  # <class 'list'>
def my_function():
    pass
print(type(my_function))  # <class 'function'>
class MyClass:
    pass
obj = MyClass()
print(type(obj))  # <class '__main__.MyClass'>
```

### 使用三个参数调用

当使用三个参数调用时，`type()` 的签名如下：

```python
type(name, bases, dict)
```

它接受以下参数：

1.  `name`：一个字符串，指定正在创建的类的名称。
2.  `bases`：一个元组，包含新类将继承的基类。如果没有基类，可以使用空元组。
3.  `dict`：一个包含属性名称及其对应值的字典。这些将成为新类的属性和方法。

这种三个参数形式的 `type()` 允许我们在运行时动态创建新类。它与使用 `class` 语句等效，但允许对类创建进行更多程序性控制。

下面的代码片段展示了这种用法：

```python
def initializer(self, val):
    self.attribute2 = val

class Parent:
    pass

C = type("C", (Parent,), {"__init__": initializer, "attribute1": 1})
print(f"{issubclass(C, Parent)=}")
obj = C(10)
print(f"{obj.attribute1=}")
print(f"{obj.attribute2=}")
"""输出:
issubclass(C, Parent)=True
obj.attribute1=1
obj.attribute2=10
"""
```

在这个例子中，使用 `type()` 创建了一个名为 `C` 的类。创建的类将与以下定义等效：

```python
class C(Parent):
    attribute1 = 1
    def __init__(self, val):
        self.attribute2 = val
```

以下是从 Django 中获取的动态创建类的开源示例：

```python
# 文件：django/contrib/admin/options.py
class ModelAdmin(BaseModelAdmin):
    def get_form(self, request, obj=None, change=False, **kwargs):
        """
        返回用于 admin 添加视图的 Form 类。这由 add_view 和 change_view 使用。
        """
        ...
        # 删除已声明的只读字段。
        new_attrs = dict.fromkeys(
            f for f in readonly_fields if f in self.form.declared_fields
        )
        form = type(self.form.__name__, (self.form,), new_attrs)
        defaults = {
            "form": form,
            "fields": fields,
            "exclude": exclude,
            "formfield_callback": partial(self.formfield_for_dbfield, request=request),
            **kwargs,
        }
```

在这段代码中，使用三个参数形式的 `type()` 动态创建了一个新的表单类。我们这样做是为了通过删除 `readonly_fields` 中的某些字段来修改现有的表单类 (`self.form`)。这个新表单类是通过以下方式创建的：

1.  使用与原始表单相同的名称 (`self.form.__name__`)。
2.  从原始表单类继承 (`(self.form,)`)。
3.  提供一个包含新属性的新属性字典 (`new_attrs`)。`new_attrs` 字典包含同时存在于 `readonly_fields` 和 `self.form.declared_fields` 中的字段键，其值设置为 `None`。

通过这种方式使用 `type()`，我们能够在不修改原始类本身的情况下，即时创建原始表单类的修改版本。

## 定义元类

在 Python 中，我们经常说“万物皆对象”。不仅我们创建的实例是对象，类本身也是对象。更进一步，我们可以这样说：对象是类的实例，而类是元类的实例。

对象是类的实例，而类本身是元类的实例。这种层次结构允许我们通过元类自定义类创建的行为。以下是一个简单的示例来说明：

```python
class MyClass:
    pass

my_instance = MyClass()
print(type(my_instance))  # 输出: <class '__main__.MyClass'>
print(type(MyClass))  # 输出: <class 'type'>
```

在这个例子中，`my_instance` 是 `MyClass` 的实例，而 `MyClass` 是默认元类 `type` 的实例。

默认情况下，Python 使用 `type` 作为所有类的元类。这意味着当我们定义一个新类时，它自动成为 `type` 的实例，除非我们指定其他情况。

### 元方法

当我们使用元类时，了解它们的特殊方法（也称为元方法）的调用顺序很重要。让我们探索主要元方法和它们的调用顺序：

1.  `__prepare__`：这是第一个调用的方法。我们使用它来为正在创建的类设置一个自定义命名空间。如果我们不定义此方法，Python 默认使用常规字典。
2.  `__new__`：在 `__prepare__` 之后，Python 调用 `__new__`。此方法负责创建并返回新的类对象。我们可以使用它来在创建类之前对其进行修改。
3.  `__init__`：一旦通过 `__new__` 创建了类，Python 就会调用 `__init__` 来初始化它。我们使用此方法对新建的类进行任何最终的调整。

让我们看看一个简单的示例来说明这个顺序：

```python
class CustomMetaclass(type):
    def __prepare__(name, bases, **kwargs):
        print("1. 准备...")
        return {"injected_attribute": "value"}

    def __new__(cls, name, bases, namespace, **kwargs):
        print("2. 创建...")
        print(f"{name=} {bases=} {namespace=}")
        return super().__new__(cls, name, bases, namespace)

    def __init__(self, name, bases, namespace, **kwargs):
        print("3. 初始化...")
        super().__init__(name, bases, namespace)

class Parent:
    pass

class Child(Parent, metaclass=CustomMetaclass):
    pass

print(f"{Child.injected_attribute=}")
obj = Child()
print(f"{obj.injected_attribute=}")
```

当我们运行此代码时，我们将看到以下输出：

```
1. 准备...
2. 创建...
name='Child' bases=(<class '__main__.Parent'>,) namespace={'injected_attribute': 'value', '__module__': '__main__', '__qualname__': 'Child'}
3. 初始化...
Child.injected_attribute='value'
obj.injected_attribute='value'
```

这个输出显示了这些元方法的调用顺序。我们并不总是需要实现所有这些方法。我们可以根据我们想要通过元类实现什么来选择定义哪些方法。理解这个调用顺序有助于我们创建更强大、更灵活的元类，使我们能够根据我们的需求自定义 Python 的类创建过程。

### 定义自定义元类

通过定义元类，我们可以在类创建过程中进行干预，自动修改类属性，强制约束或注册类。

定义自定义元类的步骤：

1.  继承自 `type`：元类通常继承自 `type`，这是 Python 中的基元类。
2.  重写元类方法：最常重写的方法是 `__new__` 和 `__init__`。`__new__` 方法用于定制类创建，而 `__init__` 可以用于额外的初始化。
3.  应用元类：在定义类时使用 `metaclass` 关键字来指定应该使用自定义元类来创建它。

以下示例展示了自定义元类的定义和使用：

```python
class LoggingMeta(type):
    def __new__(cls, name, bases, attrs):
        # 向类中添加一个日志方法
        attrs["log"] = lambda self, msg: print(f"{name}: {msg}")
        # 记录类创建
        print(f"Creating class: {name}")
        # 调用原始 type.__new__ 来创建类
        return super().__new__(cls, name, bases, attrs)

class MyClass(metaclass=LoggingMeta):
    def __init__(self, value):
        self.value = value
    def display(self):
        self.log(f"Displaying value: {self.value}")

# 使用
obj = MyClass(42)
obj.display()
"""输出：
Creating class: MyClass
MyClass: Displaying value: 42
"""
```

在这个示例中：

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

```python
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

```python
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
Parent's metaclass: <class '__main__.Meta'>
Child's metaclass: <class '__main__.Meta'>
GrandChild's metaclass: <class '__main__.Meta'>
This method is from the metaclass!
42
```

尽管 `Child` 和 `GrandChild` 没有直接指定元类，但它们受到 `Meta` 的影响，因为它们从 `Parent` 继承，而 `Parent` 使用了 `Meta`。如输出所示，所有三个类都是使用 `Meta` 创建的，并且它们都可以访问 `custom_method` 和重写的 `__len__` 方法。

## 元类确定顺序

在 Python 中，当创建类时，语言遵循特定的优先级顺序来确定用于类的元类。这个过程称为元类解析，发生在类创建时。

首先，Python 检查是否在类定义中显式指定了元类，使用类定义中的 `metaclass` 关键字参数。如果存在，则使用此元类。

如果没有指定显式元类，Python 然后查看正在定义的类的基类。它按列表中列出的顺序检查每个基类，并使用找到的第一个元类。如果一个基类指定了元类，则该元类用于新类。

如果在基类中没有找到元类，Python 默认使用 `type` 作为元类。这就是为什么 `type` 被称为 Python 中的默认元类。

需要注意的是，如果有多个基类具有不同的元类，Python 将尝试创建一个继承自所有它们的派生元类。如果这不可能，将引发 `TypeError`。

## 元类使用模式

在本节中，我们将探讨常见的元类使用模式和示例，包括开源库代码示例。

### 注册

元类可用于实现自动注册模式。这可以在我们需要跟踪子类或实例以供以后使用的情况下使用，例如在插件系统、命令处理器或类似架构中。

以下 Pandas 的示例说明了这种用法：

```python
# 文件：pandas/tseries/holiday.py
holiday_calendars = {}
def register(cls) -> None:
    try:
        name = cls.name
    except AttributeError:
        name = cls.__name__
    holiday_calendars[name] = cls
class HolidayCalendarMetaClass(type):
    def __new__(cls, clsname: str, bases, attrs):
        calendar_class = super().__new__(cls, clsname, bases, attrs)
        register(calendar_class)
        return calendar_class
class AbstractHolidayCalendar(metaclass=HolidayCalendarMetaClass):
    """
    创建遵循某些规则的假期的抽象接口。
    """
    rules: list[Holiday] = []
    start_date = Timestamp(datetime(1970, 1, 1))
    end_date = Timestamp(datetime(2200, 12, 31))
    _cache = None
    ...
```

在这段代码中，元类被用来在定义时自动注册假日日历类。

首先，定义了一个继承自 `type` 的 `HolidayCalendarMetaClass`。这是一个自定义元类。

在这个元类的 `__new__` 方法中，类像往常一样使用 `super().__new__()` 创建，但随后调用 `register()` 函数将新创建的类添加到 `holiday_calendars` 字典中。

`AbstractHolidayCalendar` 类使用 `metaclass=HolidayCalendarMetaClass` 定义。这意味着当 Python 创建这个类（以及任何从它继承的类）时，它将使用自定义元类。

因此，每当定义一个新的继承自 `AbstractHolidayCalendar` 的日历类时，`HolidayCalendarMetaClass.__new__` 方法将被调用，这将自动注册新类。

`register` 函数尝试使用类的 `name` 属性，如果存在的话。否则，它回退到使用类名本身。然后，这个名称被用作 `holiday_calendars` 字典中的键。

这种元类方法允许自动注册日历类，而无需在每个子类定义中显式调用注册调用。

### 验证或强制执行

元类可用于对类强制/验证约束，例如限制实例化、强制/验证/类型检查类属性、限制方法或属性定义。

以下 Trio 的片段定义了一个防止正常实例化的元类：

```python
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

```python
# 文件：python/pyspark/sql/types.py
class DataTypeSingleton(type):
    """DataType 的元类"""
    _instances: ClassVar[Dict[Type["DataTypeSingleton"], "DataTypeSingleton"]] = {}
    def __call__(cls: Type[T]) -> T:
        if cls not in cls._instances:  # type: ignore[attr-defined]
            cls._instances[cls] = super(  # type: ignore[misc, attr-defined]
                DataTypeSingleton, cls
            ).__call__()
        return cls._instances[cls]  # type: ignore[attr-defined]
class NullType(DataType, metaclass=DataTypeSingleton):
    """Null 类型。
    表示 None 的数据类型，用于无法推断的类型。
    """
    @classmethod
    def typeName(cls) -> str:
        return "void"
```

在这里，`DataTypeSingleton` 元类被定义以确保每个数据类型类只有一个实例，实现了单例模式。当类使用 `DataTypeSingleton` 作为其元类时，元类的 `__call__` 方法在实例创建时被调用。此方法检查类在 `_instances` 字典中是否已存在。如果不存在，则使用超类 `__call__` 方法创建新实例并将其存储在字典中。如果实例已存在，则返回该实例而不是创建新实例。`NullType` 类是使用此单例元类的数据类型的一个示例。通过在类定义中指定 `metaclass=DataTypeSingleton`，`NullType` 确保将始终创建其自身的单个实例。这种方法允许 PySpark 在整个应用程序中维护每个数据类型的单个、一致的实例。

### 修改实例特性

元类可用于修改对象的行为或提供额外的功能。在 Django 的 ORM 的以下代码片段中，元类被用来修改特定类的实例检查行为：

```python
# 文件：django/db/models/query.py
class InstanceCheckMeta(type):
    def __instancecheck__(self, instance):
        return isinstance(instance, QuerySet) and instance.query.is_empty()
class EmptyQuerySet(metaclass=InstanceCheckMeta):
    """
    检查查询集是否为空的标记类。
    isinstance(qs.none(), EmptyQuerySet) -> True
    """
    def __init__(self, *args, **kwargs):
        raise TypeError("EmptyQuerySet can't be instantiated")
```

该代码由一个元类 `InstanceCheckMeta` 和使用此元类的 `EmptyQuerySet` 组成。

元类定义（`InstanceCheckMeta`）：
`InstanceCheckMeta` 类是一个元类，它覆盖了 `__instancecheck__` 方法。这个特殊方法在调用 `isinstance()` 时被调用，以确定一个对象是否是某个类的实例。
`InstanceCheckMeta` 中 `__instancecheck__` 的自定义实现检查给定的 `instance` 是否既是 `QuerySet` 又有一个空查询（`instance.query.is_empty()`）。这允许进行更细致的实例检查，而不仅仅是简单的类继承。

使用元类的类（`EmptyQuerySet`）：
`EmptyQuerySet` 是一个使用 `InstanceCheckMeta` 作为其元类的类。这意味着任何对 `EmptyQuerySet` 的实例检查都将使用 `InstanceCheckMeta.__instancecheck__` 中定义的逻辑。
`EmptyQuerySet` 类被设计为标记类，用于识别空查询集，特别是那些通过查询集的 `.none()` 方法返回的查询集。
`EmptyQuerySet` 的 `__init__` 方法引发 `TypeError`，表示此类不能直接实例化。它的目的是仅用于实例检查。

这种设置允许开发人员使用 `isinstance(qs.none(), EmptyQuerySet)` 来确定查询集是否实际上为空。

### 在 Enum 中的使用

元类在 Python 标准库的多个地方被使用，例如在 `abc` 模块和定义枚举时。以下是从 CPython 源代码中摘录的片段，展示了如何使用元类 `EnumType` 在 Python 中实现 `Enum` 类型：

```python
# 文件：cpython/Lib/enum.py
class EnumType(type):
    """
    Enum 的元类
    """
    @classmethod
    def __prepare__(metacls, cls, bases, **kwds):
        # 检查之前的枚举成员是否存在
        metacls._check_for_existing_members_(cls, bases)
        # 创建命名空间字典
        enum_dict = EnumDict()
        enum_dict._cls_name = cls
        ...
        return enum_dict

    def __new__(
        metacls, cls, bases, classdict, *, boundary=None, _simple=False, **kwds
    ):
        # 枚举类一旦定义了枚举项就是最终的；如果它有一个继承的 __new__ 方法（除非定义了一个新的 __new__），则不能与其他类型（int、float 等）混合。
        if _simple:
            return super().__new__(metacls, cls, bases, classdict, **kwds)
        # 移除任何在 _ignore_ 中列出的键
        classdict.setdefault("_ignore_", []).append("_ignore_")
        ignore = classdict["_ignore_"]
        for key in ignore:
            classdict.pop(key, None)
        # 获取成员名称
        member_names = classdict._member_names
        # 检查非法的枚举名称（其他任何名称？）
        invalid_names = set(member_names) & {"mro", ""}
        if invalid_names:
            raise ValueError(
                "无效的枚举成员名称 %s"
                % (",".join(repr(n) for n in invalid_names))
            )
        # 成员的数据类型和控制的 Enum 类
        member_type, first_enum = metacls._get_mixins_(cls, bases)
        __new__, save_new, use_args = metacls._find_new_(
            classdict,
            member_type,
            first_enum,
        )
        classdict["_new_member_"] = __new__
        classdict["_use_args_"] = use_args
        ...
        return enum_class

    def __bool__(cls):
        """
        类/类型应该始终为 True。
        """
        return True

    def __call__(
        cls,
        value,
        names=_not_given,
        *values,
        module=None,
        qualname=None,
        type=None,
        start=1,
        boundary=None,
    ):
        """
        要么返回现有的成员，要么创建一个新的枚举类。
        此方法用于当枚举类被赋予一个值以匹配枚举成员（例如 Color(3)）时，以及用于功能 API（例如 Color = Enum('Color', names='RED GREEN BLUE')）。
        """
        if cls._member_map_:
            # 如果存在成员，进行简单的值查找
            if names is not _not_given:
                value = (value, names) + values
                return cls.__new__(cls, value)
        # 否则，功能 API：我们正在创建一个新的 Enum 类型
        if names is _not_given and type is None:
            # 没有主体？没有数据类型？可能是错误的使用
            raise TypeError(
                f"{cls} 没有成员；如果您想创建一个新的空枚举，请指定 `names=()`"
            )
        return cls._create_(
            class_name=value,
            names=None if names is _not_given else names,
            module=module,
            qualname=qualname,
            type=type,
            start=start,
            boundary=boundary,
        )

    def __contains__(cls, value):
        """如果 `value` 在 `cls` 中，则返回 True。
        `value` 在 `cls` 中如果：
        1) `value` 是 `cls` 的成员之一，或
        2) `value` 是 `cls` 的成员之一的值。
        """
        if isinstance(value, cls):
            return True
        try:
            return value in cls._value2member_map_
        except TypeError:
            return value in cls._unhashable_values_

    def __getitem__(cls, name):
        """
        返回匹配 `name` 的成员。
        """
        return cls._member_map_[name]

    def __iter__(cls):
        """
        以定义顺序返回成员。
        """
        return (cls._member_map_[name] for name in cls._member_names_)

    def __len__(cls):
        """
        返回成员的数量（没有别名）。
        """
        return len(cls._member_names_)
    ...
```

在定义中，我们可以看到以下方法的用法：

1.  `__prepare__` 方法：

    在类创建之前调用此方法来设置类命名空间。它创建一个特殊的 `EnumDict` 来存储枚举成员，并执行一些初始检查。

2.  `__new__` 方法：

    大多数枚举创建逻辑都发生在这里。它处理类定义，设置枚举成员，并创建最终的类对象。它处理诸如
    *   移除忽略的属性
    *   验证枚举成员名称
    *   设置枚举的内部结构

3.  元类定义了几个特殊方法，如 `__bool__`、`__call__`、`__contains__`、`__getitem__` 等。这些方法定义了枚举类的行为，而不是其实例的行为。

4.  `__call__` 方法：

    元类中的 `__call__` 方法允许自定义实例创建逻辑。这用于返回现有的枚举成员或创建新的枚举类（在功能 API 中）。例如，`red = Color('RED')` 这样的用法会调用 `EnumType.__call__`。

使用元类，枚举类型如下定义：

```python
class Enum(metaclass=EnumType):
    """
    创建一组名称/值对。
    """
    def __new__(cls, value):
        # 所有枚举实例实际上都是在类构造期间创建的，而不调用此方法；此方法由元类的 __call__ 调用（即 Color(3)），以及由 pickle 调用
        if type(value) is cls:
            # 对于类似 Color(Color.RED) 的查找
            return value
        # 通过值搜索匹配的枚举成员
        # 看看它是否在反向映射中（对于可哈希的值）
        try:
            return cls._value2member_map_[value]
        except KeyError:
            # 未找到，无需进行长 O(n) 搜索
            pass
        except TypeError:
            # 未找到，现在进行长搜索 -- O(n) 行为
            for name, values in cls._unhashable_values_map_.items():
                if value in values:
                    return cls[name]
        # 仍然未找到 -- 验证成员是否存在，以防有人错误地到达这里（例如通过 super 尝试覆盖 __new__）
        if not cls._member_map_:
            if getattr(cls, "_%s__in_progress" % cls.__name__, False):
                raise TypeError(
                    "不要使用 `super().__new__`; 直接调用适当的 __new__"
                ) from None
            raise TypeError("%r 没有定义成员" % cls)
        # 仍然未找到 -- 尝试 _missing_ 钩子
        try:
            exc = None
            result = cls._missing_(value)
        except Exception as e:
            exc = e
            result = None
        try:
            if isinstance(result, cls):
                return result
        ...
        finally:
            # 确保所有可能包含异常的变量都被销毁
            exc = None
            ve_exc = None

    def __init__(self, *args, **kwds):
        pass
    ...
    @classmethod
    def _missing_(cls, value):
        return None

    @property
    def name(self):
        """枚举成员的名称。"""
        return self._name_

    @property
    def value(self):
        """枚举成员的值。"""
        return self._value_
```

`Enum` 类使用 `EnumType` 作为其元类。这意味着使用 `Enum` 定义的每个枚举类都继承了 `EnumType` 强加的行为和约束。`Enum` 类提供了处理成员创建和缺失值的方法，如 `__new__` 和 `_missing_`。其他特殊方法从元类传递到枚举类，例如 `__len__`、`__getitem__` 等。

使用元类定义 `Enum` 的原因如下：

*   虽然 `Enum` 被定义为类，但用户通常不直接实例化它来定义枚举；它是被继承的。因此，每当遇到类定义时，都需要对其进行验证/注册。元类提供了所需的机制来控制类创建过程。
*   元类允许执行特定于枚举的约束，例如确保没有重复的名称或值，并且不使用非法名称。这有助于维护枚举类的完整性和可靠性。

## 元类替代方案

### PEP 487

标题为“简化类创建自定义”的 PEP 487 提出了简化类创建的自定义替代方案，这些方案之前只能通过元类来实现。

PEP 从以下介绍开始：

*   目前，自定义类创建需要使用自定义元类。这个自定义元类在整个类的生命周期中持续存在，从而可能产生虚假的元类冲突。
*   本 PEP 提议通过类体中的新 `__init_subclass__` 钩子和初始化属性的新钩子来支持广泛的自定义场景。
*   新机制应该比实现自定义元类更容易理解和使用，因此应该提供一种更温和的介绍 Python 元类机制全部功能的方法。

与元类相比，PEP 487 的方法通常更容易实现和理解。我们不需要直接处理类创建过程的复杂性。它是在 Python 3.6 中引入的，提供了 `__init_subclass__` 方法来在定义时修改子类行为，以及 `__set_name__` 方法来自定义描述符命名。

以下是从 Apache Superset 中摘录的 `__init_subclass__` 双下划线的使用示例，用于注册类：

```python
# 文件：superset/reports/notifications/base.py
class BaseNotification:  # pylint: disable=too-few-public-methods
    """
    为所有通知提供基础，并为扩展未来实现创建一个简单的插件系统。
    子类实现将自动注册，并应识别通知类型
    """
    plugins: list[type["BaseNotification"]] = []
    type: Optional[ReportRecipientType] = None
    """
    子类设置其通知类型，例如：`type = "email"`，此字符串将由 ReportRecipients.type 用于映射到正确的实现
    """
    def __init_subclass__(cls, *args: Any, **kwargs: Any) -> None:
        super().__init_subclass__(*args, **kwargs)
        cls.plugins.append(cls)
```

在这段代码中，`__init_subclass__` 方法用于实现通知的简单插件系统。它的工作原理如下：

1.  `BaseNotification` 类定义了一个类变量 `plugins`，它是一个空列表。
2.  每当创建 `BaseNotification` 的新子类时，都会自动调用 `__init_subclass__` 方法。
3.  在 `__init_subclass__` 内部，新的子类（`cls`）被追加到 `plugins` 列表中。
4.  这允许 `BaseNotification` 类跟踪其所有子类，而无需显式注册。

这可以在代码中如下使用：

```python
class EmailNotification(BaseNotification):
    type = ReportRecipientType.EMAIL
    def send(self, recipient, message):
        # 发送电子邮件的实现
        print(f"Sending email to {recipient}: {message}")

class SlackNotification(BaseNotification):
    type = ReportRecipientType.SLACK
    def send(self, recipient, message):
        # 发送 Slack 消息的实现
        print(f"Sending Slack message to {recipient}: {message}")
```

现在，`BaseNotification.plugins` 将自动包含 `[EmailNotification, SlackNotification]`。

以下是从 CPython 提供的 `__init_subclass__` 的另一个示例：

```python
# 文件：cpython/Lib/typing.py
class _Final:
    """用于禁止子类化的混入类。"""
    __slots__ = ("__weakref__",)
    def __init_subclass__(cls, /, *args, **kwds):
        if "_root" not in kwds:
            raise TypeError("Cannot subclass special typing classes")
```

在这段代码片段中，`__init_subclass__` 方法被用作防止某些特殊类型类子类化的机制。以下是其使用方法的分解：

1.  `_Final` 类被定义为可以用于禁止子类化的混入类。
2.  在此类中覆盖了 `__init_subclass__` 方法。每当创建 `_Final` 的子类时，都会自动调用此方法。
3.  方法检查关键字参数 `"_root"` 是否存在于 `kwds` 字典中。此参数由类型模块内部使用，以允许某些子类。
4.  如果 `"_root"` 不在 `kwds` 中，则方法会引发带有消息 “Cannot subclass special typing classes” 的 `TypeError`。
5.  这实际上阻止了任何外部代码从继承自 `_Final` 的类中子类化，除非它们以某种方式知道并提供了 `_root` 关键字参数。

在这里使用 `__init_subclass__` 是一种干净且直接的方式来强制执行子类化限制。它允许类型模块以比使用元类更明确、更易于管理的方式创建旨在最终（不可子类化）的类。

### 类装饰器

Python 中的类装饰器提供了一种在类定义时修改或增强其行为的方法。它们通过在类声明上方使用“@”符号来应用，可以用来添加方法、更改属性或改变类的整体功能。与元类不同，类装饰器在其影响上更为局部化，并且不会自动将更改传播到子类。对于许多用例，它们为元类提供了一个更简单的替代方案，允许开发人员在不影响整个层次结构的情况下，钩入特定类的对象创建过程。

以下是一个 Django 中类装饰器函数的示例，它修改类以使它们与 Django 的 HTML 转义系统兼容：

```
# 文件：django/utils/html.py
def html_safe(klass):
    """
    一个装饰器，用于定义 __html__ 方法。这有助于非 Django 模板检测那些 __str__ 方法返回 SafeString 的类。
    """
    if "__html__" in klass.__dict__:
        raise ValueError(
            "不能将 @html_safe 应用到 %s，因为它已经定义了 __html__()." % klass.__name__
        )
    if "__str__" not in klass.__dict__:
        raise ValueError(
            "不能将 @html_safe 应用到 %s，因为它没有定义 __str__()." % klass.__name__
        )
    klass_str = klass.__str__
    klass.__str__ = lambda self: mark_safe(klass_str(self))
    klass.__html__ = lambda self: str(self)
    return klass
```

该装饰器执行以下操作：

1.  检查类是否已经有一个 `__html__` 方法。如果有，则抛出 `ValueError`，因为装饰器不能应用于已经定义此方法的类。
2.  检查类是否有一个 `__str__` 方法。如果没有，则抛出 `ValueError`，因为装饰器需要一个 `__str__` 方法才能工作。
3.  如果两个检查都通过，则存储类的原始 `__str__` 方法。
4.  然后用一个新的 lambda 函数替换类的 `__str__` 方法。这个新函数调用原始的 `__str__` 方法，并用 Django 的 `mark_safe()` 函数将其结果包装，该函数将字符串标记为安全的 HTML 渲染，无需转义。
5.  为类添加一个新的 `__html__` 方法，它简单地返回 `str(self)` 的结果。
6.  最后，返回修改后的类。

要将此应用于类，我们需要使用以下装饰器装饰所有要修改的类：

1.  `在` `Media` `类中的使用`

    ```
    # 文件：django/forms/widgets.py
    @html_safe
    class Media:
        def __init__(self, media=None, css=None, js=None):
            if media is not None:
                css = getattr(media, "css", {})
                js = getattr(media, "js", [])
            else:
                ...
        def __repr__(self):
            return "Media(css=%r, js=%r)" % (self._css, self._js)
        def __str__(self):
            return self.render()
        ...
    ```

2.  `在` `BoundWidget` `类中的使用`

    ```
    # 文件：django/forms/boundfield.py
    @html_safe
    class BoundWidget:
        """
        一个用于迭代的容器类，这对于具有选择项的小部件很有用。
        """
        def __init__(self, parent_widget, data, renderer):
            self.parent_widget = parent_widget
            self.data = data
            self.renderer = renderer
        def __str__(self):
            return self.tag(wrap_label=True)
            ...
    ```

此装饰器的目的是使非 Django 模板更容易识别返回安全 HTML 字符串的类。当模板系统遇到具有 `__html__` 方法的对象时，它知道可以安全地渲染对象的字符串表示形式，而无需额外的转义。

## 结论

> *元类比 99%的用户应该关心的魔法更深。如果你想知道你是否需要它们，你不需要（真正需要它们的人会确信他们需要，而不需要解释为什么）。*
> 
> —Tim Peters

在我们对元类的探索中，我们看到了它们如何允许我们自定义类创建过程，提供钩子来修改在定义类时的行为和属性。元类沿着类层次结构传播，使我们能够在一系列相关类上应用一致的修改。这使得它们成为在需要干预类创建过程本身的情况下的一种强大工具。

然而，元类本质上是复杂的，正如 Tim Peters 著名地指出，“元类比 99%的用户应该关心的魔法更深。”对于许多用例，我们现在有更简单、更易于访问的替代方案。PEP 487 引入了像 `__init_subclass__` 和 `__set_name__` 这样的功能，允许我们无需元类的复杂性就能实现许多相同的目标。同样，类装饰器提供了一种灵活的方式来以干净和模块化的方式增强类功能。通过利用这些替代方案，我们通常可以以更大的简单性和清晰性实现预期的结果。这使我们能够专注于构建可维护和健壮的系统，而不会陷入元类的复杂性。对于大多数开发人员来说，这些工具提供了一种更易于接近的方式来实现高级类行为，确保我们的代码既强大又易于理解。