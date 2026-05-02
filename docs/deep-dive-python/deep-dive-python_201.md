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

1. 检查类是否已经有一个 `__html__` 方法。如果有，则抛出 `ValueError`，因为装饰器不能应用于已经定义此方法的类。

2. 检查类是否有一个 `__str__` 方法。如果没有，则抛出 `ValueError`，因为装饰器需要一个 `__str__` 方法才能工作。

3. 如果两个检查都通过，则存储类的原始 `__str__` 方法。

4. 然后用一个新的 lambda 函数替换类的 `__str__` 方法。这个新函数调用原始的 `__str__` 方法，并用 Django 的 `mark_safe()` 函数将其结果包装，该函数将字符串标记为安全的 HTML 渲染，无需转义。

5. 为类添加一个新的 `__html__` 方法，它简单地返回 `str(self)` 的结果。

6. 最后，返回修改后的类。

要将此应用于类，我们需要使用以下装饰器装饰所有要修改的类：

1. *在* `Media` *类中的使用*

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

2. *在* `BoundWidget` *类中的使用*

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

此装饰器的目的是使非 Django 模板更容易识别返回安全 HTML 字符串的类。当模板系统遇到具有 __**html__** 方法的对象时，它知道可以安全地渲染对象的字符串表示形式，而无需额外的转义。

## 结论

> *元类比 99%的用户应该关心的魔法更深。如果你想知道你是否需要它们，你不需要（真正需要它们的人会确信他们需要，而不需要解释为什么）。*
> 
> —Tim Peters

在我们对元类的探索中，我们看到了它们如何允许我们自定义类创建过程，提供钩子来修改在定义类时的行为和属性。元类沿着类层次结构传播，使我们能够在一系列相关类上应用一致的修改。这使得它们成为在需要干预类创建过程本身的情况下的一种强大工具。

然而，元类本质上是复杂的，正如 Tim Peters 著名地指出，“元类比 99%的用户应该关心的魔法更深。”对于许多用例，我们现在有更简单、更易于访问的替代方案。PEP 487 引入了像 `__init_subclass__` 和 `__set_name__` 这样的功能，允许我们无需元类的复杂性就能实现许多相同的目标。同样，类装饰器提供了一种灵活的方式来以干净和模块化的方式增强类功能。通过利用这些替代方案，我们通常可以以更大的简单性和清晰性实现预期的结果。这使我们能够专注于构建可维护和健壮的系统，而不会陷入元类的复杂性。对于大多数开发人员来说，这些工具提供了一种更易于接近的方式来实现高级类行为，确保我们的代码既强大又易于理解。

# 11. 类型注解

在上一章中，我们探讨了元类，并看到了它们如何让我们在深度级别自定义类创建和行为——实际上给了我们控制 Python 对象模型本身的能力。

Python 是一种动态类型语言。类型仅在运行时分配；一个变量可以在运行时改变其类型。但是，在某些情况下，显式指定类型可能是有益的，类似于 C 或 Java 这样的语言。

类型注解或类型提示可以用来表示函数/方法的变量、参数和返回值的类型。类型注解只是我们理解的提示，Python 解释器不会检查这些。

> *类型注解是在 Python 3.5 中引入的（PEP 483 和 484）。*

*从 PEP 484，该 PEP 正式化了类型注解*：

> 此 PEP 旨在提供类型注解的标准语法，使 Python 代码更容易进行静态分析、重构，以及在可能的情况下进行运行时类型检查和（在某些情况下）利用类型信息进行代码生成。

如前所述，类型注解对于在开发过程中早期发现错误、在运行时检查类型等非常有用。在接下来的章节中，我们将看到类型提示用于各种目的的案例。

## 类型检查

```
