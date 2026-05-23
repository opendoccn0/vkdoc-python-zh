
# 19. Abstract Base Classes

In the previous chapter, we explored context managers and the `contextlib` module, learning how to manage resources like files and network connections efficiently using the `with` statement.

In this chapter, we dive into abstract base classes (ABCs)—a powerful tool in object-oriented programming that lets us define common interfaces for related classes. ABCs help enforce consistency by ensuring that all subclasses implement specific methods, making our codebase easier to maintain and reason about.

Python’s `abc` module gives us everything we need to define abstract classes, including the `ABC` base class and decorators for declaring abstract methods. By using ABCs, we can define method signatures that must be implemented by concrete subclasses, and Python will enforce this contract at runtime. This becomes especially useful in larger projects where multiple classes are expected to follow the same structure or behavior.

Throughout this chapter, we’ll see how to define and work with abstract base classes, understand where they fit in Python’s class system, and explore real-world use cases where they shine.

## `abc.ABC` and `abc.ABCMeta`

In the `abc` module, we have two primary ways to create abstract base classes: `abc.ABC` and `abc.ABCMeta`. While both serve the same purpose, they differ in how we use them to define our abstract base classes.

### The `abc.ABC` Class

`abc.ABC` is a helper class that we can use to create an abstract base class simply by inheriting from it. This is the more modern and recommended approach, introduced in Python 3.4.

Here’s a simple example:

```python
from abc import ABC, abstractmethod
class MyAbstractClass(ABC):
    @abstractmethod
    def my_abstract_method(self):
        pass
```

### `abc.ABCMeta` Meta-class

`abc.ABCMeta` is a metaclass that we can use to create an abstract base class. This method is the original approach, though a bit verbose, but still effective:

```python
from abc import ABCMeta, abstractmethod
class MyAbstractClass(metaclass=ABCMeta):
    @abstractmethod
    def my_abstract_method(self):
        pass
```

Both methods achieve the same result: they create an abstract base class that cannot be instantiated directly and require its concrete subclasses to implement all abstract methods. The key difference between the two methods lies in how we specify our class as an abstract base class. Using `abc.ABC`, we simply inherit from it. Using `abc.ABCMeta`, we specify it as a metaclass. In practice, both methods lead to the same outcome: they create an abstract base class that prevents instantiation and ensures that concrete subclasses implement all abstract methods. Due to simplicity and readability, the `abc.ABC` method is generally preferred. This is a shortcut that internally uses `ABCMeta` as its metaclass, providing the same functionality in a more concise syntax. However, `abc.ABCMeta` may still be useful in more complex scenarios, especially when dealing with custom metaclasses or needing more control over the class creation process. Regardless of the method chosen, the behavior of the abstract base class remains unchanged. Both methods prevent the instantiation of the abstract class and ensure that all abstract methods are implemented by concrete subclasses.

Here is an actual example using the metaclass method from the library *plumbum*:

```python
# File: plumbum/colorlib/styles.py
class Style(metaclass=ABCMeta):
    """This class allows direct invocation of color changes to write to stdout, ``[]`` calls to wrap colors (or ``.wrap`` method), and can be called within a with statement.
    """
    __slots__ = ("attributes", "fg", "bg", "isreset", "__weakref__")
    color_class = Color
    """The color class to use. Never hardcode ``Color`` calls when writing Style methods."""
    # These must be defined by subclasses
    # pylint: disable-next=declare-non-slot
    attribute_names: ClassVar[dict[str, str] | dict[str, int]]
    ...
    @abstractmethod
    def __str__(self):
        """Basic styles do not implement __str__. This is one of the methods required by subclasses.”
        """
```

To improve efficiency, the `Style` class is defined as a slot class. Using a metaclass instead of inheritance ensures that the slots of the `Style` class are not modified by the parent class. However, in Python 3.13, the current implementation of the `ABC` class is also slotized, so there is no significant impact on using the inheritance method to mark `Style` as an abstract base class.

## ABC Method Decorators

The `abc` module provides decorators that we can use to define abstract methods in abstract base classes. These decorators help us specify which methods must be implemented by concrete subclasses.

### `@abstractmethod` Decorator

The `@abstractmethod` decorator is the most commonly used decorator in abstract base classes. It marks a method as abstract, meaning that any concrete subclass must implement this method.

If these abstract methods are not implemented, the subclass cannot be instantiated, thus maintaining consistency and integrity between different implementations.

```python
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

When trying to instantiate a subclass that does not implement all abstract methods, Python will raise a `TypeError`. Running the above code snippet will result in an error as shown below:

```
Traceback (most recent call last):
File ".../abstractmethod.py", line 15, in 
child_obj = Child()
^^^^^^^
TypeError: Can't instantiate abstract class Child with abstract method say_hello
```

The `Child` class lacks an implementation of the `say_hello()` abstract method, resulting in an error. Note that an error is raised only when attempting to instantiate the subclass.

When all abstract methods are implemented, the code works as expected:

```python
from abc import ABC, abstractmethod
class Parent(ABC):
    @abstractmethod
    def say_hello(self):
        pass
class Child(Parent):
    def say_hello(self):
        print("Hi")
child_obj = Child()
child_obj.say_hello()  # Output: Hi
```

The `Parent` class is abstract and cannot be instantiated. If we try to create an instance of this class, a `TypeError` will be raised:

```python
parent_obj = Parent()
"""
Traceback (most recent call last):
File ".../abstractmethod.py", line 18, in 
parent_obj = Parent()
^^^^^^^^
TypeError: Can't instantiate abstract class Parent with abstract method say_hello
"""
```

Here is an example of using the `@abstractmethod` decorator from the library *Serve*, which is used to optimize and extend PyTorch models in production:

```python
# File: serve/benchmarks/utils/benchmarks.py
from abc import ABC, abstractmethod
class Benchmark(ABC):
    def __init__(self, execution_params):
        self.execution_params = execution_params
        self.warm_up_lines = 0
        if is_workflow(self.execution_params["url"]):
            self.execution_params["inference_model_url"] = "wfpredict/benchmark"
    @abstractmethod
    def warm_up():
        raise NotImplementedError
    @abstractmethod
    def run():
        raise NotImplementedError
    ...
```

The `Benchmark` class is an abstract base class with `warm_up()` and `run()` abstract methods. Below is a code snippet showing the `LocustBenchmark` class from the library, which implements the abstract class:

```python
class LocustBenchmark(Benchmark):
    def __init__(self, execution_params):
        self.locust_benchmark_file = Path(__file__).parent / "locust_benchmark.py"
        super().__init__(execution_params)
    def warm_up(self):
        locust_cmd = (
            f"locust  -H {self.execution_params['inference_url']} --locustfile {self.locust_benchmark_file} "
            f"--headless --reset-stats -u {self.execution_params['concurrency']} -r {self.execution_params['concurrency']} -i {self.execution_params['requests']//10} "
            f"--input {self.execution_params['tmp_dir']}/benchmark/input --content-type  {self.execution_params['content_type']} "
            f"--model-url {self.execution_params['inference_model_url']} "
        )
        click.secho("\n\nExecuting warm-up ...", fg="green")
        execute(locust_cmd, wait=True)
        self.warm_up_lines = sum(1 for _ in open(self.execution_params["metric_log"]))
    def run(self):
        locust_cmd = (
            f"locust  -H {self.execution_params['inference_url']} --locustfile {self.locust_benchmark_file} "
            f"--headless --reset-stats -u {self.execution_params['concurrency']} -r {self.execution_params['concurrency']} -i {self.execution_params['requests']} "
            f"--input {self.execution_params['tmp_dir']}/benchmark/input --content-type  {self.execution_params['content_type']} "
            f"--model-url {self.execution_params['inference_model_url']} "
            f"--json > {self.execution_params['result_file']}"
        )
        click.secho("\n\nExecuting inference performance tests ...", fg="green")
        execute(locust_cmd, wait=True)
```

In the code, we can see that the `LocustBenchmark` class defines `warm_up()` and `run()` abstract methods. The ABC `Benchmark` serves as a blueprint to define specific benchmark classes.



### 装饰类方法

`@abstractclassmethod` 装饰器之前被用来定义抽象类方法，结合了 `@classmethod` 和 `@abstractmethod` 的功能。然而，自从 Python 3.3 以来，这个装饰器已经被弃用。在现代 Python（3.3 及以后版本）中，推荐的方法是同时使用 `@classmethod` 和 `@abstractmethod` 装饰器。这种组合实现了与已弃用的 `@abstractclassmethod` 装饰器相同的功能。

当我们需要定义一个在类本身上操作而不是在类的实例上操作的抽象方法时，这种组合非常有用。具体的子类必须将此方法实现为类方法。这种用法将确保子类提供自己的类方法实现，保持一致的接口。

以下是从 *causalml* 库中的示例，展示了抽象类方法的定义：

```python
# 文件：causalml/inference/meta/base.py
from abc import ABCMeta, abstractmethod
class BaseLearner(metaclass=ABCMeta):
    @classmethod
    @abstractmethod
    def fit(self, X, treatment, y, p=None):
        pass

    @classmethod
    @abstractmethod
    def predict(
        self, X, treatment=None, y=None, p=None, return_components=False, verbose=True
    ):
        pass
```

`BaseLearner` 抽象类将 `fit()` 和 `predict()` 定义为抽象类方法。

注意

库中的原始实现使用了已弃用的 `@abstractclassmethod` 装饰器。这仍然可以工作，因为它尚未从 Python 中移除，但建议使用 `@classmethod` 和 `@abstractmethod` 的组合来防止未来的破坏。

该类由 `BaseDRLearner` 类实现：

```python
# 文件：causalml/inference/meta/drlearner.py
class BaseDRLearner(BaseLearner):
    """DR-学习者回归类的一个父类。
    DR-学习者使用机器学习模型估计处理效应。
    有关 DR-学习器的详细信息，请参阅 Kennedy (2020)。”
    def __init__(
        self,
        learner=None,
        control_outcome_learner=None,
        treatment_outcome_learner=None,
        treatment_effect_learner=None,
        ate_alpha=0.05,
        control_name=0,
    ):
        ...
    def fit(self, X, treatment, y, p=None, seed=None):
        """拟合推理模型。”
        X, treatment, y = convert_pd_to_np(X, treatment, y)
        check_treatment_vector(treatment, self.control_name)
        self.t_groups = np.unique(treatment[treatment != self.control_name])
        self.t_groups.sort()
        self._classes = {group: i for i, group in enumerate(self.t_groups)}
        ...
    def predict(
        self, X, treatment=None, y=None, p=None, return_components=False, verbose=True
    ):
        """预测处理效应。”
        X, treatment, y = convert_pd_to_np(X, treatment, y)
        te = np.zeros((X.shape[0], self.t_groups.shape[0]))
        yhat_cs = {}
        yhat_ts = {}
        for i, group in enumerate(self.t_groups):
            ...
        if not return_components:
            return te
        else:
            return te, yhat_cs, yhat_ts
    ```
    
我们可以看到 `fit()` 和 `predict()` 方法是由 `BaseDRLearner` 具体类实现的。

注意，实现将方法 `fit()` 和 `predict()` 定义为常规实例方法，而不是类方法。Python 不强制要求子类中的实现也是类方法。这意味着子类可以将方法实现为实例方法或类方法，Python 仍然会认为抽象方法要求得到满足。

### 装饰静态方法

在 Python 3.3 及以后的现代 Python 中，定义抽象静态方法的推荐方法是同时使用 `@staticmethod` 和 `@abstractmethod` 装饰器。类似于 `@abstractclassmethod`，Python 有 `@abstractstaticmethod` 装饰器来定义抽象静态方法，但自 Python 3.3 以来已被弃用。

当我们需要定义一个没有访问类或实例但仍必须由具体子类实现的抽象静态方法时，我们使用此装饰器组合。以下是从 *ludwig* 库中的 ABC 示例，这是一个用于构建自定义 LLM 和 AI 模型的低代码框架：

```python
# 文件：ludwig/features/base_feature.py
from abc import ABC, abstractstaticmethod, abstractmethod
class BaseFeatureMixin(ABC):
    """特征混入的父类。
    特征混入支持输入和输出特征之间的预处理功能。
    """
    @staticmethod
    @abstractmethod
    def type() -> str:
        """返回此混入支持的特性类型。”

    @staticmethod
    @abstractmethod
    def cast_column(column: DataFrame, backend) -> DataFrame:
        """返回给定特性的数据集列的副本，可能经过类型转换。
        参数：
        column：值的 Pandas 列。
        backend：用于特性数据处理的后端。
        """
        raise NotImplementedError
    ...
```

`type()` 和 `cast_column()` 被定义为抽象静态方法。

这个类由 `BinaryFeatureMixin` 类实现：

```python
# 文件：ludwig/features/binary_feature.py
class BinaryFeatureMixin(BaseFeatureMixin):
    @staticmethod
    def type():
        return BINARY

    @staticmethod
    def cast_column(column, backend):
        """将对象类型的列转换为 bool。
        当给定对象类型的列时，未经检查的转换为 bool 将所有非空单元格转换为 True。我们直接检查列的值并手动确定要使用的最佳数据类型。
        """
        values = backend.df_engine.compute(column.drop_duplicates())
        if strings_utils.values_are_pandas_numbers(values):
            # 如果是数字，转换为 float 以便转换为 bool
            column = column.astype(float).astype(bool)
        ...
        return column
```

`type()` 和 `cast_column()` 都由这个具体类按照抽象基类的要求实现为静态方法。类似于抽象类方法，Python 不强制要求子类中的实现也是静态方法。这个装饰器更像是一个对开发者的指导。

### 装饰属性方法

在 Python 的早期版本中，`@abstractproperty` 装饰器被用来定义抽象属性，但它已被弃用。现代的方法是使用 `@property` 和 `@abstractmethod` 的组合。这种方法允许我们定义抽象属性，子类必须实现它，确保不同类之间属性接口的一致性。

以下是从 *plumbum* 库中的示例，它定义了基类 `Path` 中的多个抽象属性：

```python
# 文件：plumbum/path/base.py
from abc import ABC, abstractmethod
class Path(str, ABC):
    """文件系统路径的抽象。
    这个类是抽象的，有两个实现：:class:`LocalPath ` 和
    :class:`RemotePath `。
    """
    CASE_SENSITIVE = True
    @property
    @abstractmethod
    def name(self) -> str:
        """此路径的基本名称组件。”

    @property
    @abstractmethod
    def stem(self) -> str:
        """没有扩展名的名称，或路径的最后一个组件。”

    @property
    @abstractmethod
    def dirname(self: _PathImpl) -> _PathImpl:
        """此路径的 dirname 组件。”
    ...
```

这些在下面的具体 `LocalPath` 实现中定义：

```python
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

```python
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

```python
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

    # 将 Boat 注册为 Vehicle 的虚拟子类
    Vehicle.register(Boat)
    boat = Boat()
    print(isinstance(boat, Vehicle))  # 输出: True
```

在上面的代码中，类 `Boat` 被注册为 ABC `Vehicle` 的虚拟子类。我们可以看到 `Boat` 没有从任何类继承，但仍然通过了 ABC `Vehicle` 的实例检查。

此方法对于实例检查很有用，但 Python 不强制执行虚拟子类中的抽象方法实现。当使用 `.register()` 时，确保所有必需的方法都得到适当实现是开发者的责任。

我们可以从库 *plumbum* 中看到一个真实世界的例子：

```
# 文件: plumbum/cli/progress.py
from __future__ import annotations
import datetime
import sys
import warnings
from abc import ABC, abstractmethod
from plumbum.cli.termsize import get_terminal_size

class ProgressBase(ABC):
    """Base class for progress bars. Customize for types of progress bars."""
    ...
    def __len__(self):
        return self.length

    def __iter__(self):
        self.start()
        return self

    @abstractmethod
    def start(self):
        """This should initialize the progress bar and the iterator"""
        self.iter = iter(self.iterator)
        self.value = -1 if self.body else 0
        self._start_time = datetime.datetime.now()

    @abstractmethod
    def display(self):
        """Called to update the progress bar"""

    @abstractmethod
    def done(self):
        """Is called when the iterator is done."""

# 文件: plumbum/cli/progress.py (continued)
class Progress(ProgressBase):
    def start(self):
        super().start()
        self.display()

    def done(self):
        self.value = self.length
        self.display()
        if self.clear and not self.has_output:
            sys.stdout.write("\r" + len(str(self)) * " " + "\r")
        else:
            sys.stdout.write("\n")
        sys.stdout.flush()

    def __str__(self):
        width = get_terminal_size(default=(0, 0))[0]
        if self.length == 0:
            self.width = 0
        return "0/0 complete"

    percent = max(self.value, 0) / self.length
    ending = " " + (
        self.str_time_remaining()
        if self.timer
        else f"{self.value} of {self.length} complete"
    )
    if width - len(ending) < 10 or self.has_output:
        self.width = 0
    if self.timer:
        return f"{percent:.0%} complete: {self.str_time_remaining()}"
    return f"{percent:.0%} complete"

    def display(self):
        disptxt = str(self)
        if self.width == 0 or self.has_output:
            sys.stdout.write(disptxt + "\n")
        else:
            sys.stdout.write("\r")
            sys.stdout.write(disptxt)
            sys.stdout.flush()

class ProgressIPy(ProgressBase):  # pragma: no cover
    HTMLBOX = '{0}'
    def __init__(self, *args, **kargs):
        # Ipython gives warnings when using widgets about the API potentially changing
        with warnings.catch_warnings():
            warnings.simplefilter("ignore")
            try:
                from ipywidgets import HTML, HBox, IntProgress
            except ImportError:  # Support IPython < 4.0
                from IPython.html.widgets import HTML, HBox, IntProgress
            super().__init__(*args, **kargs)
            self.prog = IntProgress(max=self.length)
            self._label = HTML()
            self._box = HBox((self.prog, self._label))
    def start(self):
        from IPython.display import display
        display(self._box)
        super().start()
        ...
    def display(self):
        pass
    def done(self):
        if self.clear:
            self._box.close()

class ProgressAuto(ProgressBase):
    """Automatically selects the best progress bar (IPython HTML or text). Does not work with qtconsole
    (as that is correctly identified as identical to notebook, since the kernel is the same); it will still
    iterate, but no graphical indication will be displayed.
    """
    def __new__(cls, *args, **kargs):
        """Uses the generator trick that if a cls instance is returned, the __init__ method is not called."""
        try:  # pragma: no cover
            __IPYTHON__  # noqa: B018
            try:
                from traitlets import TraitError
            except ImportError:  # Support for IPython < 4.0
                from IPython.utils.traitlets import TraitError
            try:
                return ProgressIPy(*args, **kargs)
            except TraitError:
                raise NameError() from None
            except (NameError, ImportError):
                return Progress(*args, **kargs)
        ProgressAuto.register(ProgressIPy)
        ProgressAuto.register(Progress)

在这段代码中，`ProgressAuto` 被设计为自动选择最佳的进度条实现。通过将 `ProgressIPy` 和 `Progress` 注册到 `ProgressAuto`，这些类被视为 `ProgressAuto` 的子类，即使它们没有直接从它继承。这意味着 `issubclass(ProgressIPy, ProgressAuto)` 和 `issubclass(Progress, ProgressAuto)` 将返回 `True`，并且 `ProgressIPy` 和 `Progress` 的实例将被识别为 `ProgressAuto` 的实例。

由于 `ProgressIPy` 和 `Progress` 是虚拟子类，系统允许在 `ProgressAuto` 类型下将这些类互换使用。这可以在类型检查或根据执行环境（例如，是否在 IPython 环境或标准终端中运行）动态选择适当的进度条实现时很有用。

### `__subclasshook__()` 方法

`__subclasshook__()` 方法提供了一种自定义 ABC 子类检查的方式。这个类方法由 `issubclass()` 调用，以确定一个类是否被认为是 ABC 的子类。

通过实现 `__subclasshook__()`，我们可以定义我们自己的标准来决定我们的 ABC 的子类。当我们想根据类的结构（鸭子类型）而不是显式继承来将类视为子类时，这可能很有用。

这个双下划线方法也影响了使用 `isinstance()` 函数的实例检查。以下是 `__subclasshook__` 与 `isinstance()` 的工作方式：

*   当调用 `isinstance(obj, Class)` 时，Python 首先检查 `obj` 的类型是否是 `Class` 的直接子类。如果是，`isinstance()` 返回 `True`。

*   如果直接子类检查失败，并且如果 `Class` 有一个实现了 `__subclasscheck__` 的元类，Python 将调用 `Class.__subclasscheck__(type(obj))`。

*   `__subclasscheck__` 然后调用 `Class.__subclasshook__(type(obj))`。

*   如果调用返回 `True`，则 `isinstance()` 返回 `True`。

以下是一个 `__subclasshook__` 作用的示例：

```
from abc import ABC
class MyABC(ABC):
    @classmethod
    def __subclasshook__(cls, subclass):
        return hasattr(subclass, "my_method") and callable(subclass.my_method)
class One:
    def name(self):
        print("One")
class Two:
    def name(self):
        print("Two")
    def my_method(self):
        print("Method called")
print(issubclass(One, MyABC))  # 输出: False
print(issubclass(Two, MyABC))  # 输出: True
obj = Two()
print(isinstance(obj, MyABC))  # 输出: True
```

在这段代码中，`MyABC` 抽象基类定义了 `__subclasshook__` 双下划线方法。它仅在子类中存在名为 `my_method` 的可调用属性时返回 `True`。类 `Two` 定义了 `my_method()`，因此当调用 `issubclass(Two, MyABC)` 时返回 `True`。

以下是一个在 *Rich* 库中 `__subclasshook__()` 用法的示例：

```
# 文件：rich/abc.py
from abc import ABC
class RichRenderable(ABC):
    """一个用于 Rich 渲染器的抽象基类。
    注意，不需要扩展此类，预期用途是检查对象是否支持 Rich 渲染器协议。例如：
    if isinstance(my_object, RichRenderable):
        console.print(my_object)
    """
@classmethod
def __subclasshook__(cls, other: type) -> bool:
    """检查此类是否支持 Rich 渲染协议。”
return hasattr(other, "__rich_console__") or hasattr(other, "__rich__")
```

在这段代码中，`RichRenderable` 类中的 `__subclasshook__` 方法允许 `RichRenderable` 作为“Rich 渲染器协议”的接口，而不需要显式继承。`__subclasshook__` 方法检查一个类是否具有 `__rich_console__` 或 `__rich__` 属性。如果一个类具有这些属性之一，则认为它实现了“Rich 渲染器协议”。这种方法允许开发人员通过实现特定方法轻松地将对象集成到 Rich 的渲染系统中，而无需更改它们的类继承结构。

以下是从库 *aesara* 的示例：

```
# 文件：aesara/graph/type.py
class HasDataType(ABC):
    """一个具有 :attr:`dtype` 属性的类型混合器。”
dtype: str
@classmethod
def __subclasshook__(cls, C):
    if cls is HasDataType:
        if any("dtype" in B.__dict__ for B in C.__mro__):
            return True
        return NotImplemented
```

在 `HasDataType` 类中，`__subclasshook__` 方法用于确定一个类是否可以根据 `dtype` 属性的存在被视为 `HasDataType` 的子类。这允许 `HasDataType` 作为混合器接口，而无需显式继承。具有 `dtype` 属性的类可以被视为实现了此接口，即使它们没有显式地从 `HasDataType` 继承。

## **collections.abc** 模块

在接下来的章节中，我们将探讨一些来自 collections 模块的 ABC。Python 的 `collections.abc` 模块提供了一组抽象基类，这些基类定义了集合的常见接口。这些 ABC 作为创建自定义集合类型的蓝图，确保它们遵循预期的接口和行为。在之前的章节中，我们已经探讨了创建自定义列表（第 1 章）和字典（第 3 章）类。

`collections.abc` 模块包括许多有用的 ABC，例如 `Sequence`、`Mapping`、`Set`、`MutableSequence`、`MutableMapping`、`MutableSet` 等。这些 ABC 为不同类型的集合提供标准接口，使得创建与内置类型行为一致的定制集合类变得更容易。现在，我们将查看 `collections.ABC` 提供的一些 ABC，这些 ABC 可以帮助我们定义更专业的集合类型。



### `collections.abc.MutableSequence`

`MutableSequence` 抽象基类定义了可变序列类型的接口，例如列表。它提供了一组必须由任何声称是可变序列的类实现的方法，确保该类支持诸如项目赋值、删除和追加元素等操作。

当我们创建一个自定义的可变序列类型时，从 `MutableSequence` 继承确保我们的类实现了可变序列所需的所有必要方法。这使得我们的自定义类与内置的可变序列（如列表）的行为相似。

以下示例展示了通过从抽象的 `MutableSequence` 类继承定义的自定义类：

```python
# 文件：colour/io/luts/sequence.py
from __future__ import annotations
import re
from collections.abc import MutableSequence
from copy import deepcopy
from colour.hints import (
Any,
ArrayLike,
List,
NDArrayFloat,
ProtocolLUTSequenceItem,
Sequence,
)
from colour.utilities import as_float_array, attest, is_iterable
class LUTSequence(MutableSequence):
    """
    定义 *LUT* 序列的基类，即一系列 *LUT*、*LUT* 操作符或实现
    :class:`colour.hints.ProtocolLUTSequenceItem` 协议的对象。
    """
    def __init__(self, *args: ProtocolLUTSequenceItem) -> None:
        self._sequence: List[ProtocolLUTSequenceItem] = []
        self.sequence = args

    @property
    def sequence(self) -> List[ProtocolLUTSequenceItem]:
        return self._sequence

    @sequence.setter
    def sequence(self, value: Sequence[ProtocolLUTSequenceItem]):
        """**self.sequence** 属性的设置器。”
        for item in value:
            attest(
                isinstance(item, ProtocolLUTSequenceItem),
                '"value" 项必须实现 "ProtocolLUTSequenceItem" 协议！'
            )
        self._sequence = list(value)

    def __getitem__(self, index: int | slice) -> Any:
        return self._sequence[index]

    def __setitem__(self, index: int | slice, value: Any):
        for item in value if is_iterable(value) else [value]:
            attest(
                isinstance(item, ProtocolLUTSequenceItem),
                '"value" 项必须实现 "ProtocolLUTSequenceItem" 协议！'
            )
        self._sequence[index] = value

    def __delitem__(self, index: int | slice):
        del self._sequence[index]

    def __len__(self) -> int:
        return len(self._sequence)

    def __str__(self) -> str:
        ...

    def __eq__(self, other) -> bool:
        if not isinstance(other, LUTSequence):
            return False
        if len(self) != len(other):
            return False
        return all(self[i] == other[i] for i in range(len(self)))

    def __ne__(self, other) -> bool:
        return not (self == other)

    def insert(self, index: int, value: ProtocolLUTSequenceItem):
        attest(
            isinstance(value, ProtocolLUTSequenceItem),
            '"value" 项必须实现 "ProtocolLUTSequenceItem" 协议！'
        )
        self._sequence.insert(index, value)

    def apply(self, RGB: ArrayLike, **kwargs: Any) -> NDArrayFloat:
        RGB = as_float_array(RGB)
        RGB_o = RGB
        for operator in self:
            RGB_o = operator.apply(RGB_o, **kwargs.get(operator.__class__.__name__, {}))
        return RGB_o

    def copy(self) -> LUTSequence:
        return deepcopy(self)
```

`MutableSequence` 抽象基类要求实现以下方法：

1. `__getitem__(self, index)`

2. `__setitem__(self, index, value)`

3. `__delitem__(self, index)`

4. `__len__(self)`

5. `insert(self, index, value)`

具体的类 `LUTSequence` 实现了所有这些：

1. `__getitem__(self, index: int | slice) -> Any`：

   此方法实现以允许对序列进行索引和切片。它直接访问内部的 `_sequence` 列表。

   ```python
       def __getitem__(self, index: int | slice) -> Any:
           return self._sequence[index]
   ```

2. `__setitem__(self, index: int | slice, value: Any)`：

   此方法允许通过索引或切片设置序列中的项目。它包括类型检查以确保添加的项实现了 `ProtocolLUTSequenceItem` 协议。

3. `__delitem__(self, index: int | slice)`：

   此方法允许通过索引或切片从序列中删除项目。

4. `__len__(self) -> int`：

   此方法返回序列的长度。

   ```python
       def __len__(self) -> int:
           return len(self._sequence)
   ```

5. `insert(self, index: int, value: ProtocolLUTSequenceItem)`：

   此方法在序列的指定索引处插入一个项。它还包括对插入项的类型检查。

通过实现这五个方法，`LUTSequence` 满足了 `MutableSequence` 抽象基类的要求。这使得 `LUTSequence` 可以像可变序列一样行为，支持索引、切片、项目赋值、删除和插入等操作。

### `collections.abc.Iterable`

`Iterable` 抽象基类代表任何能够一次返回其成员的对象。在 Python 中，如果一个对象实现了 `__iter__()` 方法，则该对象是可迭代的。通过从 `Iterable` 继承，我们表明我们的类可以在 for 循环、列表推导式和其他期望迭代的环境中使用。

以下是在 *deepsparse* 库中的 `Iterable` 实现示例：

```python
# 文件：src/deepsparse/benchmark/results.py
from typing import Iterable
class BenchmarkResults(Iterable):
    """
    一批批推理运行的基准结果
    """
    def __init__(self):
        self._results = []  # type: List[BatchBenchmarkResult]

    def __len__(self) -> int:
        return len(self._results)

    def __getitem__(self, index: int) -> BatchBenchmarkResult:
        return self._results[index]

    def __iter__(self) -> Iterator[BatchBenchmarkResult]:
        for result in self._results:
            yield result

    @property
    def results(self) -> List[BatchBenchmarkResult]:
        """
        返回记录的批结果列表
        """
        return self._results
```

在代码中，`BenchmarkResults` 类实现了 `Iterable` 接口。定义的 `__iter__` 返回一个遍历存储在 `_results` 列表中的 `BatchBenchmarkResult` 对象的迭代器。

### `collections.abc.Iterator`

`Iterator` 抽象基类通过添加 `__next__()` 方法在 `Iterable` 接口的基础上进行了扩展。迭代器不仅支持迭代，还跟踪遍历过程中的当前位置。这使得迭代器在每次调用 `__next__()` 时返回序列中的下一个元素，直到引发 `StopIteration` 异常。

以下是从 *detect_secret*s 库中实现的迭代器类 `BidirectionalIterator` 的片段：

```python
# 文件：detect_secrets/audit/iterator.py
from collections.abc import Iterator
class BidirectionalIterator(Iterator):
    def __init__(self, collection: Sequence):
        self.collection = collection
        self.index = -1  # 开始于 -1，因为索引在获取结果之前增加
        self.step_back_once = False

    def __next__(self) -> Any:
        if self.step_back_once:
            self.index -= 1
            self.step_back_once = False
        else:
            self.index += 1
        if self.index >= len(self.collection):
            raise StopIteration
        return self.collection[self.index]

    def step_back_on_next_iteration(self) -> None:
        self.step_back_once = True

    def can_step_back(self) -> bool:
        return self.index > 0

    def __iter__(self) -> 'BidirectionalIterator':
        return self
```

`BidirectionalIterator` 中的 `__next__` 方法实现了一种独特的双向迭代机制。它使用基于索引的方法，允许在集合中向前和向后移动。该方法检查 `step_back_once` 标志以确定是否递减或递增索引，在需要时启用反向迭代。然后它检索并返回当前索引处的项，如果索引超出范围则引发 `StopIteration`。`__iter__` 方法简单地返回 `self`，使该对象本身可迭代，并允许它在 for 循环和其他迭代上下文中使用。

### `collections.abc.Coroutine`

`Coroutine` ABC 定义了协程对象的接口，用于异步编程。协程必须实现 `__await__()` 方法，使其能够与 `await` 表达式以及其他接口方法（如 `send()`、`throw()` 和 `close()`）一起使用。

虽然我们通常不会直接子类化 `Coroutine`（因为协程通常使用 `async def` 创建），但在处理 Python 中的异步编程时，理解这个 ABC 可能很有帮助。

以下代码来自 *xmanager*，展示了 `WorkUnitCompletedAwaitable`，它是 `Coroutine` ABC 的具体实现：

```python
# 文件：xmanager/xm/core.py
from typing import Any, Callable, Coroutine
class WorkUnitCompletedAwaitable(Coroutine):
    """工作单元完成事件的等待者。
    """
    def __init__(self, work_unit: "WorkUnit", awaitable: Callable[[], Any]) -> None:
        self.work_unit = work_unit
        self._awaitable = awaitable
        self._wait_coro = self._wait()

    async def _wait(self) -> "WorkUnit":
        # 协程必须在异步函数内部创建，以避免
        # "协程 ... 未被等待" 运行时警告。
        await self._awaitable()
        return self.work_unit

    def __await__(self) -> Generator[Any, None, "WorkUnit"]:
        return self._wait_coro.__await__()

    def send(self, value: Any) -> Any:
        return self._wait_coro.send(value)

    def throw(self, typ, val=None, tb=None) -> Any:
        return self._wait_coro.throw(typ, val, tb)

    def close(self) -> None:
        self._wait_coro.close()
```

在 `WorkUnitCompletedAwaitable` 类中，实现了 `Coroutine` 抽象基类（ABC），以提供处理工作单元完成事件的定制协程行为。这个实现的核心理念在于 `_wait` 协程方法，它封装了实际的等待逻辑，并在完成时返回工作单元。

`__await__` 双下方法是这个类可等待的关键，它返回内部 `_wait` 协程的 `__await__`。这使得对象可以在异步上下文中使用 `await` 关键字。`send`、`throw` 和 `close` 方法被实现为对内部 `_wait` 协程相应方法的透传调用。这些方法是正确协程行为所必需的：`send` 允许将值发送到协程中，`throw` 允许异常传播，而 `close` 提供了一种提前终止协程的机制。

## 结论

在本章中，我们探讨了 Python 中的抽象基类（ABCs），这是一个强大的功能，允许我们定义抽象接口并在具体子类中强制执行。

我们首先介绍了 ABCs 的概念及其通过 `abc` 模块的实施。我们检查了创建 ABCs 的两种主要方式：使用 `abc.ABC` 和 `abc.ABCMeta`。然后，我们深入研究了 `abc` 模块提供的各种方法装饰器，这些装饰器帮助我们定义抽象方法和属性。我们还探讨了 ABCs 的子类化，包括使用 `isinstance()` 和 `issubclass()`、多重继承、通过 `register()` 方法实现的虚拟子类，以及使用 `__subclasshook__()` 自定义子类关系。最后，我们查看了一些由 `collections.ABC` 模块提供的常见 ABCs。

### 何时使用抽象基类

在决定是否使用抽象基类时，考虑项目的上下文很重要。ABCs 在涉及多个开发者的复杂系统中很有用，因为它们强制执行严格的接口并防止不完整的子类的实例化。然而，在较小的项目或灵活性比严格结构更重要的场合，ABCs 可能会引入不必要的复杂性。在这种情况下，可能更实际的是依赖于更简单的继承或组合模式。

ABCs 在以下场景中很有用：

1. 当为多个相关类定义公共接口时
2. 当我们希望确保子类实现某些方法时
3. 在大型项目或库中，维护一致的 API 至关重要
4. 当我们需要为其他开发者提供清晰的合同时

### 何时避免使用抽象基类

虽然 ABCs 很强大，但它们并不总是最佳解决方案：

1. 在小型、简单的程序中，其中增加的复杂性是不合理的
2. 当灵活性比刚性结构更重要时
3. 如果我们正在使用鸭子类型并且不需要严格的方法强制执行

### ABCs 与协议的比较

我们在第 11 章节中讨论了协议。将 ABCs 与协议进行比较是值得的，这是 Python 中用于定义接口的另一个功能：

1. ABCs 使用继承并在运行时进行检查，而协议使用结构化子类型，并且可以使用类型检查器进行静态检查。
2. ABCs 可以防止不完整实现的实例化，而协议更灵活，但在运行时不强制执行实现。
3. ABCs 可以使用 `register()` 为虚拟子类提供支持，而协议自动将任何匹配的类视为子类型。

当我们需要运行时检查和方法强制执行时，我们必须选择 ABCs，而当我们想要更多灵活性和静态类型检查时，我们更喜欢协议。
