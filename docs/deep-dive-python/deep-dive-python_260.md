# 文件: pgcli/main.py
def format_status(cur, status):
...
formatted = formatter.format_output(cur, headers, **output_kwargs)
if isinstance(formatted, str):
formatted = iter(formatted.splitlines())
first_line = next(formatted)
formatted = itertools.chain([first_line], formatted)
```

在这段代码中

*   `iter()`函数被用来将字符串输出转换为行的迭代器。当`formatted`被检测为字符串时，它首先使用`splitlines()`将其拆分为行，然后`iter()`将此行列表转换为迭代器。这种转换确保了输出可以以统一的方式处理，无论它最初是字符串还是已经以可迭代格式存在。

*   在创建迭代器之后，`next()`函数被用来从迭代器中提取并存储第一行。通过调用`next(formatted)`，代码从迭代器中检索第一项（在这种情况下，第一行），同时将其从序列中移除。这种操作允许对第一行进行单独的处理或处理。

#### 使用 iter()将函数转换为迭代器

虽然通常与列表或字符串等可迭代对象一起使用，但`iter()`也可以与函数一起使用来创建自定义迭代器。

当与函数一起使用时，`iter()`接受两个参数：

1. 一个返回序列中下一个值的函数
2. 当函数返回此哨兵值时，表示迭代结束的哨兵值

以下是其使用示例：

```
def get_number():
    return input("Enter a number (or 'stop' to end): ")
number_iterator = iter(get_number, "stop")
total_sum = 0
for value in number_iterator:
    number = float(value)
    total_sum += number
print(f"The total sum of the numbers entered is: {total_sum}")
```

在这个例子中

*   `get_number()`函数提示用户输入一个数字或“stop”以结束输入。

*   `iter()`函数创建一个迭代器，当从`get_number()`返回“stop”时停止。

*   `for`循环遍历迭代器返回的每个值，将其转换为浮点数并添加到`total_sum`。

*   最后，当迭代器因输入“stop”而耗尽时，打印所有输入数字的总和。

### 异步迭代器

异步迭代器与常规迭代器类似，但它们是为异步代码设计的。它们允许我们迭代可能不会立即可用数据，例如来自网络流或数据库游标的项。关键区别在于异步迭代器使用协程来获取下一个项目，可能在等待数据时释放控制。

#### 异步迭代器协议

与常规迭代器遵循迭代器协议一样，异步迭代器遵循异步迭代器协议。此协议涉及两个主要方法：

1. `__aiter__()`: 此方法返回异步迭代器对象本身。它不是协程，并且与常规`__iter__()`方法类似。

2. `__anext__()`: 这是一个协程方法，它返回序列中的下一个项目。当序列耗尽时，它引发`StopAsyncIteration`异常。

这些方法允许异步迭代器无缝集成到 Python 的异步功能中。

异步迭代器在处理异步数据源的场景中特别有用。一些常见用例包括

*   从 Web API 流式传输数据
*   逐行读取大文件而不会阻塞
*   从消息队列处理项
*   迭代异步数据库查询的结果

在这些情况下，异步迭代器允许我们随着数据的可用而处理数据，而不会使整个应用程序停滞。

以下是从*aiohttp*中定义的异步迭代器类的代码片段：

```
