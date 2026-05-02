# 文件：yt_dlp/YoutubeDL.py
def _handle_extraction_exceptions(func):
@functools.wraps(func)
def wrapper(self, *args, **kwargs):
while True:
try:
return func(self, *args, **kwargs)
except (DownloadCancelled, LazyList.IndexError, PagedList.IndexError):
raise
except ReExtractInfo as e:
if e.expected:
self.to_screen(f'{e}; 重新提取数据')
else:
self.to_stderr('\r')
self.report_warning(f'{e}; 重新提取数据')
continue
except GeoRestrictedError as e:
msg = e.msg
if e.countries:
msg += '\n 此视频可在 {} 中观看。'.format(', '.join(
map(ISO3166Utils.short2full, e.countries)))
msg += '\n 您可能需要使用 VPN 或代理服务器（使用--proxy）来绕过限制。'
self.report_error(msg)
except ExtractorError as e:  # 我们多少预期的错误
self.report_error(str(e), e.format_traceback())
except Exception as e:
if self.params.get('ignoreerrors'):
self.report_error(str(e), tb=encode_compat_str(traceback.format_exc()))
else:
raise
break
return wrapper
```

这里的装饰器确保捕获并适当地处理特定异常，例如在特定错误上重新提取数据、报告地理限制和记录意外错误。以这种方式，异常处理被集中化，并且可以在负责下载和提取数据的函数之间重用。

## 结论

装饰器是 Python 中的一个强大工具。这些是 Python 语法糖的一种形式，它利用闭包以干净和可读的方式扩展函数或类的行为。通过将额外任务从主逻辑中分离出来，它们帮助我们编写更干净、可重用的代码。在本章中，我们探讨了定义装饰器的各种方法，包括装饰类、创建带参数的装饰器、将装饰器应用于异步函数以及使用类作为装饰器。我们还讨论了缓存、验证、注册和计时等实际用例。通过理解和利用这些技术，我们可以显著提高 Python 代码的功能性和可维护性。

# 10. 元类

在前一章中，我们探讨了 Python 的装饰器——允许我们以干净和可重用的方式修改或增强其他函数或类行为的函数。

在本章中，我们将重点转向元编程——一种强大的技术，允许我们编写可以操纵或生成其他代码的代码。Python 的动态性和内省功能使得元编程特别易于访问和表达。其核心是 *元类*，它允许我们控制类本身的创建和行为。虽然类是对象的蓝图，但元类是类的蓝图。

我们将深入了解元类的工作原理、何时使用它们以及它们如何帮助我们拦截类创建、强制执行编码模式和在高级用例中动态修改行为。

## 类创建过程

当我们定义一个 Python 类时，类创建过程遵循一系列特定的步骤。这些步骤如下：

1.  *MRO 条目被解析*：确定方法解析顺序（MRO）。这确定了 Python 将按何种顺序在类层次结构中搜索方法。我们已经在第 7 章关于类的章节中讨论了 MRO。

2.  *确定适当的元类*：在 Python 中，每个类都有一个与其关联的元类。此步骤确定类的适当元类。我们将在接下来的章节中详细探讨此过程。

3.  *准备类命名空间*：类有一个命名空间字典（参见第 7 章节中“命名空间字典”部分），它存储类属性和方法。此步骤允许自定义命名空间的初始化方式。

4.  *执行类主体*：类定义中的代码被执行。这包括方法定义、类变量以及任何其他语句。这些被添加到之前步骤中创建的命名空间中。

5.  *创建类对象*：在此步骤中，通过调用适当的元类方法最终创建类。

我们将在接下来的章节中详细探讨元类在此过程中的作用。

## Python 中的`type`

`type` 内置函数可以用一个或三个参数调用。

### 使用单个参数调用

当`type`用单个参数调用时，它揭示传递给参数的对象的类型。它最常用于此目的。

以下代码片段说明了这种用法：

```
x = 42
print(type(x))  # 
y = 3.14
print(type(y))  # 
s = "Hello, World!"
print(type(s))  # 
my_list = [1, 2, 3]
print(type(my_list))  # 
def my_function():
pass
print(type(my_function))  # 
class MyClass:
pass
obj = MyClass()
print(type(obj))  # 
```



### 使用三个参数调用

当使用三个参数调用时，`type()` 的签名如下：

```
type(name, bases, dict)
```

它接受以下参数：

1.  `name`：一个字符串，指定正在创建的类的名称。

2.  `bases`：一个元组，包含新类将继承的基类。如果没有基类，可以使用空元组。

3.  `dict`：一个包含属性名称及其对应值的字典。这些将成为新类的属性和方法。

这种三个参数形式的 `type()` 允许我们在运行时动态创建新类。它与使用 `class` 语句等效，但允许对类创建进行更多程序性控制。

下面的代码片段展示了这种用法：

```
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

```
class C(Parent):
attribute1 = 1
def __init__(self, val):
self.attribute2 = val
```

以下是从 Django 中获取的动态创建类的开源示例：

```
