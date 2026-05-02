# {'attr': list[int]}
```

Beartype 是一个运行时类型检查器，它提供了一个装饰器，可以用来装饰需要类型检查的函数或方法。

你可能认为，如果提供了错误的参数，它们仍然会导致运行时错误，所以为什么还要使用运行时类型检查器？以 beartype 为例，它将检查装饰的函数在调用时是否接收了正确的参数类型。如果没有，它将引发错误，并且不会运行函数体。

这可以用于处理我们不可信的数据/输入时，例如，当编写依赖于外部 API 数据的程序或接受用户数据作为输入的库。

让我们从一个例子开始：

```
import time
def scream(text: str):
print('doing a sensitive operation\n')
time.sleep(1)
print(text.upper())
scream(10)
"""
doing a sensitive operation
Traceback (most recent call last):
File "...", line 9, in 
scream(10)
File "...", line 7, in scream
print(text.upper())
^^^^^^^^^^
AttributeError: 'int' object has no attribute 'upper'
″″″
```

上面的函数在函数体最后一行运行时返回错误，该行期望一个字符串参数。

现在添加 beartype：

```
from beartype import beartype
import time
@beartype
def scream(text: str):
print('doing a sensitive operation\n')
time.sleep(1)
print(text.upper())
scream(10)
"""
Traceback (most recent call last):
File "...", line 11, in 
scream(10)
File "", line 21, in scream
beartype.roar.BeartypeCallHintParamViolation: Function __main__.scream() parameter text=10 violates type hint , as int 10 not instance of str.
"""
```

当添加 beartype 时，当参数的类型检查失败时，函数体中的任何行都不会运行。

### Nebuly

Nebuly 是一个用于使 AI 模型更好的工具包。Nebuly 使用 beartype 进行运行时类型检查：

```
