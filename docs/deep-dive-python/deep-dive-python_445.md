# File: airflow/utils/process_utils.py
@contextmanager
def patch_environ(new_env_variables: dict[str, str]) -> Generator[None, None, None]:
"""
Set environment variables in context.
After leaving the context, it restores its original state.
:param new_env_variables: Environment variables to set
"""
current_env_state = {key: os.environ.get(key) for key in new_env_variables}
os.environ.update(new_env_variables)
try:
yield
finally:
for key, old_value in current_env_state.items():
if old_value is None:
if key in os.environ:
del os.environ[key]
else:
os.environ[key] = old_value
```

## Conclusion

In this chapter, we’ve taken a comprehensive journey through the `contextlib` module and the world of context managers in Python. We explored various built-in context managers like `open` for file handling and `threading.Lock` for synchronization, which help manage resources efficiently. We also delved into different methods for defining custom context managers, from the traditional class-based approach with `__enter__` and `__exit__` methods to the more concise `@contextmanager` decorator. We touched on advanced tools like `ExitStack` and `AsyncExitStack` for dynamic resource management and the `ContextDecorator` class, which allows context managers to be used as decorators, enhancing code modularity and reusability. Throughout this chapter, we’ve seen how context managers can simplify resource management, making our code cleaner, more readable, and more reliable by ensuring proper resource cleanup even in the face of errors.

# 19. Abstract Base Classes

In the previous chapter, we explored context managers and the `contextlib` module, learning how to manage resources like files and network connections efficiently using the `with` statement.

In this chapter, we dive into abstract base classes (ABCs)—a powerful tool in object-oriented programming that lets us define common interfaces for related classes. ABCs help enforce consistency by ensuring that all subclasses implement specific methods, making our codebase easier to maintain and reason about.

Python’s `abc` module gives us everything we need to define abstract classes, including the `ABC` base class and decorators for declaring abstract methods. By using ABCs, we can define method signatures that must be implemented by concrete subclasses, and Python will enforce this contract at runtime. This becomes especially useful in larger projects where multiple classes are expected to follow the same structure or behavior.

Throughout this chapter, we’ll see how to define and work with abstract base classes, understand where they fit in Python’s class system, and explore real-world use cases where they shine.

## `abc.ABC` and `abc.ABCMeta`

In the `abc` module, we have two primary ways to create abstract base classes: `abc.ABC` and `abc.ABCMeta`. While both serve the same purpose, they differ in how we use them to define our abstract base classes.

### The `abc.ABC` Class

`abc.ABC` is a helper class that we can use to create an abstract base class simply by inheriting from it. This is the more modern and recommended approach, introduced in Python 3.4.

Here’s a simple example:

```
from abc import ABC, abstractmethod
class MyAbstractClass(ABC):
@abstractmethod
def my_abstract_method(self):
pass
```



### `abc.ABCMeta` 元类

`abc.ABCMeta` 是一个元类，我们可以用它来创建一个抽象基类。这种方法是原始方法，尽管稍微有点冗长，但仍然有效：

```
from abc import ABCMeta, abstractmethod
class MyAbstractClass(metaclass=ABCMeta):
    @abstractmethod
    def my_abstract_method(self):
        pass
```

这两种方法之间的关键区别在于我们如何指定我们的类是一个抽象基类。使用 `abc.ABC`，我们只需从它继承。使用 `abc.ABCMeta`，我们将其指定为元类。在实践中，这两种方法都达到了相同的结果：它们创建了一个不能直接实例化的抽象基类，并要求其具体子类实现所有抽象方法。

由于简单性和可读性，`abc.ABC` 方法通常更受欢迎。这是一个快捷方式，它内部使用 `ABCMeta` 作为其元类，以更简洁的语法提供相同的功能。然而，`abc.ABCMeta` 在更复杂的场景中仍然可能很有用，尤其是当我们已经处理自定义元类或需要更多控制类创建过程时。无论我们选择哪种方法，我们的抽象基类的行为都保持不变。两种方法都将防止抽象类的实例化，并确保具体子类实现所有抽象方法。

以下是从库 *plumbum* 中使用元类方法的实际示例：

```
