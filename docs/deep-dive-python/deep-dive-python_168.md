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

```
class MyClass:
pass
my_instance = MyClass()
print(type(my_instance))  # 输出: 
print(type(MyClass))  # 输出: 
```

在这个例子中，`my_instance` 是 `MyClass` 的实例，而 `MyClass` 是默认元类 `type` 的实例。

默认情况下，Python 使用 `type` 作为所有类的元类。这意味着当我们定义一个新类时，它自动成为 `type` 的实例，除非我们指定其他情况。

### 元方法

当我们使用元类时，了解它们的特殊方法（也称为元方法）的调用顺序很重要。让我们探索主要元方法和它们的调用顺序：

1.  `__prepare__` *(准备)*：这是第一个调用的方法。我们使用它来为正在创建的类设置一个自定义命名空间。如果我们不定义此方法，Python 默认使用常规字典。

2.  `__new__` *(新)*：在 `__prepare__` 之后，Python 调用 `__new__`。此方法负责创建并返回新的类对象。我们可以使用它来在创建类之前对其进行修改。

3.  `__init__` *(初始化)*：一旦通过 `__new__` 创建了类，Python 就会调用 `__init__` 来初始化它。我们使用此方法对新建的类进行任何最终的调整。

让我们看看一个简单的示例来说明这个顺序：

```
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
name='Child' bases=(,) namespace={'injected_attribute': 'value', '__module__': '__main__', '__qualname__': 'Child'}
3. 初始化...
Child.injected_attribute='value'
obj.injected_attribute='value'
```

这个输出显示了这些元方法的调用顺序。我们并不总是需要实现所有这些方法。我们可以根据我们想要通过元类实现什么来选择定义哪些方法。理解这个调用顺序有助于我们创建更强大、更灵活的元类，使我们能够根据我们的需求自定义 Python 的类创建过程。



### 定义自定义元类

通过定义元类，我们可以在类创建过程中进行干预，自动修改类属性，强制约束或注册类。

*定义自定义元类的步骤*：

1.  *继承自* `type`：元类通常继承自 `type`，这是 Python 中的基元类。

2.  *重写元类方法*：最常重写的方法是 `__new__` 和 `__init__`。`__new__` 方法用于定制类创建，而 `__init__` 可以用于额外的初始化。

3.  *应用元类*：在定义类时使用 `metaclass` 关键字来指定应该使用自定义元类来创建它。

以下示例展示了自定义元类的定义和使用：

```
class LoggingMeta(type):
def __new__(cls, name, bases, attrs):
