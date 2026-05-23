# 12. 生成器和迭代器

在前一章中，我们探讨了 Python 的类型系统以及使用类型提示如何使我们的代码更具预测性、可维护性和自文档化。

在编程的世界里，我们经常处理数据集合。无论是数字列表、姓名集合还是事件序列，我们都需要高效的方式来处理和操作这些集合。这就是迭代概念发挥作用的地方。迭代允许我们逐个遍历集合中的元素，依次处理每个项目。

为了完全理解这些概念，我们需要区分可迭代和迭代器。可迭代是指任何能够一次返回其成员的 Python 对象，允许它在 `for` 循环中被遍历。然而，可迭代并不是执行迭代的地方；这就是迭代器的用武之地。迭代器是一个对象，它实际上在可迭代对象上执行迭代，按需消耗其元素。

迭代的一个关键优势是延迟评估。使用延迟评估，我们不需要预先生成序列的所有元素。相反，我们可以在需要时生成它们。这种方法可以带来显著的性能提升，尤其是在处理大型数据集或无限序列时。

在本章中，我们还将探讨基于迭代概念的两个强大工具：生成器和迭代器。

## 迭代器

正如我们将看到的，迭代器提供了一种标准化的方式来遍历序列，无论是有限的还是无限的。

### 迭代器协议

迭代器协议是 Python 中的一个基本概念，它定义了如何遍历项目集合。它是一组规则，对象必须遵循才能被认为是迭代器。

迭代器协议是一组对象必须实现的方法，以使其可迭代。具体来说，它涉及两个关键方法：`__iter__()` 和 `__next__()`。

*   `__iter__()`: 此方法应返回迭代器对象本身。它由 `iter()` 函数调用一次以获取迭代器对象。

*   `__next__()`: 此方法应返回序列中的下一个项目。当没有更多项目返回时，它应引发 `StopIteration` 异常。

通过实现这两个方法，我们创建了可以在 `for` 循环、列表推导式和其他期望可迭代对象的构造中使用的对象。迭代器协议的美丽之处在于它提供了一个统一的迭代接口，无论底层数据结构如何。

此协议允许延迟评估，这意味着仅在需要时生成一个项目。这可以在处理大型数据集或无限序列时带来显著的内存节省。

以下是一个自定义迭代器的简单示例：

```
class CountDown:
    def __init__(self, start):
        self.current = start
    def __iter__(self):
        return self
    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        else:
            self.current -= 1
            return self.current
countdown = CountDown(5)
for number in countdown:
    print(number)
```

在这个例子中，`CountDown` 是一个简单的迭代器，它从给定的数字开始倒计时。`__iter__()` 方法返回迭代器对象本身，而 `__next__()` 方法递减当前值，直到它达到零，此时它引发 `StopIteration` 异常。

以下是从 PaddleNLP 的代码片段中，`BaseDocumentStore` 类实现了迭代器协议，以允许遍历其文档：

```
# 文件：PaddleNLP/legacy/pipelines/pipelines/document_stores/base.py
class BaseDocumentStore(BaseComponent):
    """
    实现文档存储的基础类。
    """
    index: Optional[str]
    label_index: Optional[str]
    similarity: Optional[str]
    duplicate_documents_options: tuple = ("skip", "overwrite", "fail")
    ids_iterator = None
    def __iter__(self):
        if not self.ids_iterator:
            self.ids_iterator = [x.id for x in self.get_all_documents()]
        return self
    def __next__(self):
        if len(self.ids_iterator) == 0:
            raise StopIteration
        curr_id = self.ids_iterator[0]
        ret = self.get_document_by_id(curr_id)
        self.ids_iterator = self.ids_iterator[1:]
        return ret
```

在这段代码中，`__iter__()` 检查 `ids_iterator` 是否为 `None`。如果是，它使用从 `get_all_documents()` 方法获得的文档 ID 初始化 `ids_iterator` 属性。`__next__()` 方法首先检查 `ids_iterator` 是否为空。如果为空，它引发 `StopIteration` 以表示迭代完成。如果 `ids_iterator` 中仍有 ID，它检索第一个 ID（`curr_id`），使用它通过 `get_document_by_id(curr_id)` 获取相应的文档，然后从 `ids_iterator` 中删除此 ID。

这种定义允许 `BaseDocumentStore` 在循环中使用，以遍历所有文档，逐个通过 ID 获取每个文档。这对于按顺序处理或访问文档而不需要一次性将它们全部加载到内存中非常有用。

`ids_iterator` 可以进一步改进。它目前在每个迭代上执行切片操作，这可能在较长的列表或大规模操作中效率低下。为了改进实现，我们可以使用生成器表达式来构建 `ids_iterator`，这样可以避免切片并避免每次都需要创建新列表。

### next() 和 __iter__ 方法

在 Python 中，`next()` 和 `iter()` 函数，以及它们对应的双下划线方法 `__next__()` 和 `__iter__()`，是迭代器协议的支柱。让我们详细探讨每个这些，并看看它们如何协同工作以创建和使用迭代器。

#### iter() 函数和 __iter__() 双下划线方法

`iter()` 函数用于从可迭代对象中获取迭代器。当我们对对象调用 `iter()` 时，Python 会查找对象的 `__iter__()` 方法。此方法应返回一个迭代器对象。

`__iter__()` 方法有两个主要用途：

1.  对于可迭代对象，它返回一个迭代器。

2.  对于迭代器对象，它返回迭代器本身（通常是 `return self`）。

这种设计允许我们使用相同的对象作为可迭代和迭代器，这是 Python 中的一种常见模式。

#### next() 函数和 __next__() 魔法方法

一旦我们有了迭代器，我们就使用 `next()` 函数来检索序列中的下一个项目。`next()` 函数调用迭代器的 `__next__()` 方法，该方法负责：

1. 返回序列中的下一个项目
2. 跟踪迭代的当前状态
3. 当没有更多项目时引发 `StopIteration` 异常

`StopIteration` 异常是迭代器协议的关键部分。它表示迭代已完成，允许循环和其他构造知道何时停止。

以下是这些方法在实际中如何协同工作的示例：

1. 当我们开始迭代（例如，在 `for` 循环中）时，Python 在对象上调用 `iter()`，这会调用 `__iter__()` 以获取迭代器。

2. 然后，Python 反复调用此迭代器的 `next()`，这会调用 `__next__()` 以获取每个项目。

3. 这会一直持续到 `__next__()` 引发 `StopIteration` 异常，表示序列的结束。

这种机制允许 Python 以统一的方式处理各种类型的序列，甚至无限生成器。这是我们在 `for` 循环、列表推导式和其他可迭代上下文中使用的干净、一致语法的实现。

以下是一个说明这些概念的示例：

```
class Range:
    def __init__(self, start, end):
        self.current = start
        self.end = end
    def __iter__(self):
        return self
    def __next__(self):
        if self.current >= self.end:
            raise StopIteration
        current = self.current
        self.current += 1
        return current
my_range = Range(1, 4)
iterator = iter(my_range)
print(next(iterator))  # 输出: 1
print(next(iterator))  # 输出: 2
print(next(iterator))  # 输出: 3
next(iterator)  # 引发以下异常
"""
Traceback (most recent call last):
File "...\iterator.py", line 23, in 
next(iterator)
File "...\iterator.py", line 11, in __next__
raise StopIteration
StopIteration
"""
```

在这个例子中，`Range` 是一个模仿简单范围函数的迭代器。`iter()` 函数用于从 `my_range` 获取迭代器，`next()` 用于获取每个后续值，直到引发 `StopIteration` 异常。

以下是从 *pgcli* 库中 `iter()` 和 `next()` 使用的一个示例：

```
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

*   `iter()` 函数被用来将字符串输出转换为行的迭代器。当 `formatted` 被检测为字符串时，它首先使用 `splitlines()` 将其拆分为行，然后 `iter()` 将此行列表转换为迭代器。这种转换确保了输出可以以统一的方式处理，无论它最初是字符串还是已经以可迭代格式存在。

*   在创建迭代器之后，`next()` 函数被用来从迭代器中提取并存储第一行。通过调用 `next(formatted)`，代码从迭代器中检索第一项（在这种情况下，第一行），同时将其从序列中移除。这种操作允许对第一行进行单独的处理或处理。

#### 使用 iter() 将函数转换为迭代器

虽然通常与列表或字符串等可迭代对象一起使用，但 `iter()` 也可以与函数一起使用来创建自定义迭代器。

当与函数一起使用时，`iter()` 接受两个参数：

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

*   `get_number()` 函数提示用户输入一个数字或“stop”以结束输入。

*   `iter()` 函数创建一个迭代器，当从 `get_number()` 返回“stop”时停止。

*   `for` 循环遍历迭代器返回的每个值，将其转换为浮点数并添加到 `total_sum`。

*   最后，当迭代器因输入“stop”而耗尽时，打印所有输入数字的总和。

### 异步迭代器

异步迭代器与常规迭代器类似，但它们是为异步代码设计的。它们允许我们迭代可能不会立即可用数据，例如来自网络流或数据库游标的项。关键区别在于异步迭代器使用协程来获取下一个项目，可能在等待数据时释放控制。

#### 异步迭代器协议

与常规迭代器遵循迭代器协议一样，异步迭代器遵循异步迭代器协议。此协议涉及两个主要方法：

1. `__aiter__()`: 此方法返回异步迭代器对象本身。它不是协程，并且与常规 `__iter__()` 方法类似。

2. `__anext__()`: 这是一个协程方法，它返回序列中的下一个项目。当序列耗尽时，它引发 `StopAsyncIteration` 异常。

这些方法允许异步迭代器无缝集成到 Python 的异步功能中。

异步迭代器在处理异步数据源的场景中特别有用。一些常见用例包括

*   从 Web API 流式传输数据
*   逐行读取大文件而不会阻塞
*   从消息队列处理项
*   迭代异步数据库查询的结果

在这些情况下，异步迭代器允许我们随着数据的可用而处理数据，而不会使整个应用程序停滞。

以下是从 *aiohttp* 中定义的异步迭代器类的代码片段：

```
# 文件: aiohttp/streams.py
class AsyncStreamIterator(Generic[_T]):
    __slots__ = ("read_func",)
    def __init__(self, read_func: Callable[[], Awaitable[_T]]) -> None:
        self.read_func = read_func
    def __aiter__(self) -> "AsyncStreamIterator[_T]":
        return self
    async def __anext__(self) -> _T:
        try:
            rv = await self.read_func()
        except EofStream:
            raise StopAsyncIteration
        if rv == b"":
            raise StopAsyncIteration
        return rv
```

此代码定义了一个异步迭代器类 `AsyncStreamIterator`，它旨在与异步流一起使用。以下是它的用法：

*   *初始化*：该类使用 `read_func` 初始化，这是一个返回可等待的调用。此函数应执行一些异步操作以从流中读取数据。

*   *迭代*：`__aiter__` 方法返回迭代器对象本身，这是迭代器的一个标准模式。

*   *获取下一个项目*：`__anext__` 方法是实现异步迭代逻辑的地方。它使用 `await` 来调用 `read_func`，该函数应返回从流中读取的下一个数据块。

*   *处理流的结束*：如果 `read_func` 引发 `EofStream` 异常或返回空字节字符串（`b""`），则迭代停止，通过引发 `StopAsyncIteration`。这表示没有更多的项目可以迭代。

Python 提供了 `async for` 循环来与异步迭代器一起使用。这个特殊的循环可以在异步上下文中（如异步函数）使用，以迭代异步迭代器。以下是其基本结构：

```
async for item in async_iterable:
    # 处理 item
```

`async for` 循环自动处理 `__anext__()` 方法的等待和 `StopAsyncIteration` 异常，这使得异步迭代器易于处理。

### 生成器

生成器提供了一种简洁的方式来创建迭代器，允许我们使用函数定义序列。

# 生成器与迭代器

迭代器，正如我们之前讨论的，是实现了迭代协议的对象，具有 `__iter__()` 和 `__next__()` 方法。它们允许我们遍历一系列项目，但需要我们显式地维护迭代状态。

另一方面，生成器是一种特殊的迭代器，它使用函数定义。生成器的关键特性包括：

1.  **简单性**：生成器使用带有 `yield` 关键字的函数创建。这使得它们比完整的迭代器类更容易编写。
2.  **状态管理**：生成器自动管理其状态。当调用生成器函数时，它返回一个生成器对象，该对象记得在调用之间它停在了哪里。
3.  **延迟评估**：与迭代器一样，生成器按需生成值，这对于大型或无限序列来说内存效率更高。
4.  **可读性**：与复杂的迭代器类相比，生成器函数通常会导致更易于阅读和维护的代码。
5.  **双向通信**：生成器允许通过 `send()` 方法进行双向通信，我们将在后面讨论。

以下是一个简单的比较：

**迭代器（作为一个类）**：

```python
class CountUp:
    def __init__(self, start, end):
        self.current = start
        self.end = end

    def __iter__(self):
        return self

    def __next__(self):
        if self.current > self.end:
            raise StopIteration
        else:
            self.current += 1
            return self.current - 1
```

**生成器（作为一个函数）**：

```python
def count_up(start, end):
    current = start
    while current <= end:
        yield current
        current += 1
```

正如我们所见，生成器版本更简洁，更容易一眼看出。它用更少的代码实现了相同的结果，并且没有显式地管理迭代状态。

生成器在需要处理数据序列的场景中表现出色，尤其是当这些序列很大或甚至无限时。它们提供了一种干净、高效的方法来按需生成数据，使它们成为 Python 程序员工具箱中的宝贵工具。

# Yield 和 Yield From

`yield` 关键字及其扩展 `yield from` 是在 Python 中使用生成器的基石。它们提供了创建生成器和委派给子生成器的强大机制。

## Yield

`yield` 关键字将普通函数转换为生成器函数。当函数包含 `yield` 时，它成为在调用时返回生成器对象的生成器函数。

关于 `yield` 的关键点：

1.  **状态保留**：当生成器函数产生一个值时，它暂停其执行，保留其状态。当再次调用时，它从上次停止的地方继续。
2.  **延迟评估**：值一次生成一个，仅在请求时生成，这对于大型序列来说内存效率更高。
3.  `yield` 允许创建无限序列，因为值是按需产生的。

以下是一个在生成器中使用 `yield` 的示例：

```python
def number_generator(upto):
    print(f"Starting generator with {upto=}")
    for i in range(upto):
        print(f"Yielding {i}")
        yield i
        print(f"Continuing after Yielding {i}")

gen = number_generator(10)
print(f"First yielded value: {next(gen)}")
print(f"Second yielded value: {next(gen)}")
print(f"Third yielded value: {next(gen)}")
```

在这个生成器中，每次调用 `next()` 都会产生从提供的参数到下一个数字的下一个数字。

这会产生以下输出：

```
Starting generator with upto=10
Yielding 0
First yielded value: 0
Continuing after Yielding 0
Yielding 1
Second yielded value: 1
Continuing after Yielding 1
Yielding 2
Third yielded value: 2
```

我们可以看到，当调用 `next()` 时，执行从代码中的 `yield` 语句处恢复。

输出中缺少 `Continuing after Yielding 3`，因为打印消息的语句在 `yield` 使用下面，并且只有在后续的 `next()` 调用中才会执行。

## Yield From

`yield from` 是 `yield` 的扩展，允许生成器将部分操作委派给另一个生成器。它对于创建复合生成器和简化嵌套结构的处理非常有用。

关于 `yield from` 的关键点：

1.  **委派**：它将值的生成委派给另一个生成器或可迭代对象。
2.  **简化**：它简化了从子生成器产生所有值的过程。
3.  **双向通信**：它允许调用者和子生成器之间进行双向通信。

以下是一个 `yield from` 的示例：

```python
def chain(*iterables):
    for it in iterables:
        yield from it
```

这个生成器将多个可迭代对象连接在一起。`yield from` 语句负责遍历每个可迭代对象并产生其值。

另一个常见用例是简化嵌套结构：

```python
def flatten(nested_list):
    for item in nested_list:
        if isinstance(item, list):
            yield from flatten(item)
        else:
            yield item
```

这个生成器递归地简化嵌套列表结构，使用 `yield from` 将嵌套列表的递归调用委派出去。

以下代码片段显示了如何使用 `yield` 和 `yield from` 定义 `_BatchLoader` 类的 `__iter__` 双下划线作为生成器函数：

```python
# 文件：src/deepsparse/transformers/loaders.py
class _BatchLoader(ABC):
    # 所有批处理加载器的基类
    def __init__(self, data_file: str, batch_size: int = 1):
        self.data_file = data_file
        self.batch_size = batch_size
        self.header = None

    @abstractmethod
    def _get_reader(self, filename) -> List[Dict[str, str]]:
        raise NotImplementedError

    def add_to_batch(
        self,
        input_sample: Dict[str, Any],
        batch: Optional[Dict[str, List[Any]]],
    ) -> Dict[str, List[Any]]:
        """
        将字典类型输入添加到批次
        """
        if not batch:
            self.header = list(input_sample.keys())
            batch = {key: [input_sample[key]] for key in self.header}
        else:
            for key in self.header:
                batch[key].append(input_sample[key])
        return batch

    def pad_last_batch(self, batch):
        """
        用最后添加的值填充批次
        """
        if self.header and 0 < len(batch[self.header[0]]) < self.batch_size:
            last_sample = {key: batch[key][-1] for key in self.header}
            while len(batch[self.header[0]]) < self.batch_size:
                batch = self.add_to_batch(last_sample, batch)
        return batch

    def __iter__(self) -> Iterator[Optional[Dict[str, Any]]]:
        # 注意：json 文件应每行包含一个 json 对象
        batch = None
        with open(self.data_file) as _input_file:
            for _input in self._get_reader(_input_file):
                batch = self.add_to_batch(_input, batch)
                if len(batch[self.header[0]]) == self.batch_size:
                    yield batch
                    batch = {key: [] for key in batch}
        yield from self.pad_last_batch(batch)
```

在这段代码中，`__iter__` 方法将 `_BatchLoader` 类转换为可迭代对象。它被实现为一个生成器函数。

`__iter__` 方法执行以下操作：

*   该方法使用 `self._get_reader(_input_file)` 逐个读取输入。
*   它使用 `self.add_to_batch()` 将输入累积到批次中。
*   当批次达到指定大小时，它向调用者产生批次，并开始一个新的空批次。
*   `yield from` 语句用于在 `__iter__` 的末尾处理最后一个可能不完整的批次。
*   `pad_last_batch` 是一个生成器，如果需要，它会产生填充的最后批次。
*   `yield from` 将产生委派给 `pad_last_batch`，将其输出集成到主生成器的流中。

```python
yield from self.pad_last_batch(batch)
```

# 异步生成器

异步生成器结合了生成器和异步编程的概念。它们允许我们创建异步代码，可以在一段时间内产生一系列值，这使得它们非常适合处理异步数据流。异步生成器使用 `async def` 语法和 `yield` 关键字定义。它们允许异步迭代，这意味着我们可以在 `async for` 循环中使用它们。它们是在 Python 3.6 中通过 PEP 525 引入的。

*   与常规生成器类似，异步生成器按需产生值，但处于异步环境中。
*   异步生成器自动实现异步迭代器协议。

以下是一个异步生成器的简单示例：

```python
import asyncio

async def countdown(n):
    while n > 0:
        yield n
        n -= 1
        await asyncio.sleep(1)  # 模拟异步操作

async def main():
    async for value in countdown(5):
        print(value)

asyncio.run(main())
```

在这个例子中，`countdown` 是一个异步生成器，从 `n` 生成到 1 的数字，每次产生值之间有一个一秒的延迟。

异步生成器和异步迭代器之间的关系类似于常规生成器和迭代器之间的关系。异步生成器自动实现异步迭代器协议，这使得它们在没有手动实现 `__aiter__()` 和 `__anext__()` 方法的情况下创建异步迭代器变得方便。

对于消费异步生成器，我们可以使用异步 for 循环，就像我们使用异步迭代器时看到的那样。以下是如何使用异步 for 循环的基本示例：

```python
async def process_data():
    async for item in async_generator():
        await process_item(item)
```

在这个例子中，`async_generator()` 可以是一个异步生成器或任何实现异步迭代器协议的对象。循环将等待每个项目异步产生后再进行处理。

异步 for 循环还可以与异步推导式一起使用，提供一种简洁的方法从异步数据源创建列表、集合或字典：

```python
results = [result async for result in async_generator() if await is_valid(result)]
```

### 生成器方法：`send()`、`throw()` 和 `close()`

Python 中的生成器不仅用于产生值；它们还通过 `send()`、`throw()` 和 `close()` 等方法支持高级控制流。这些方法允许与生成器进行双向通信，并提供影响其执行的方式。

#### `send()`

`send()` 方法允许我们将一个值发送到生成器，该值成为当前 `yield` 表达式的结果。`send()` 的第一次调用通常应该是 `send(None)` 以启动生成器。

*示例*:

```
def echo_generator():
    while True:
        received = yield
        print(f"Received: {received}")

gen = echo_generator()
next(gen)  # 启动生成器
gen.send("Hello")  # 输出: Received: Hello
gen.send("World")  # 输出: Received: World
```

以下是从 *pyglossary* 中展示的可以接受 `send()` 调用的生成器示例：

```
# 文件: pyglossary/plugins/sql.py
class Writer:
    def write(self) -> "Generator[None, EntryType, None]":
        newline = self._newline
        fileObj = self._file
        def fixStr(word: str) -> str:
            return word.replace("'", "''").replace("\r", "").replace("\n", newline)
        _id = 1
        while True:
            entry = yield
            if entry is None:
                break
            if entry.isData():
                # FIXME
                continue
            words = entry.l_word
            word = fixStr(words[0])
            defi = fixStr(entry.defi)
            fileObj.write(
                f"INSERT INTO word VALUES({_id}, '{word}', '{defi}');\n",
            )
            ...
        if self._transaction:
            fileObj.write("END TRANSACTION;\n")
```

`write` 方法被定义为生成器函数，如 `yield` 语句和返回类型提示 `Generator[None, EntryType, None]` 所示。这意味着它产生 `None`，接收 `EntryType` 对象，并返回 `None`。

*   当这个生成器第一次被调用时（例如，`writer = Writer().write()`），它将运行到第一个 `yield` 语句。
*   在这一点上，它准备好接收第一个条目。
*   调用者可以使用 `send()` 将条目传递到生成器：
*   每个 `send()` 调用都会从生成器上次产生的地方恢复，用发送的值替换 `yield` 表达式。
*   在 `while True` 循环中，`entry = yield` 接收从外部发送的条目。
*   生成器处理这个条目并将其写入 SQL 文件。处理完毕后，它再次产生（当它重新进入循环体时），准备好接收下一个条目。
*   要表示条目的结束，调用者发送 `None`。

```
writer.send(some_entry)
```

#### `throw()`

`throw()` 方法允许我们在生成器暂停的点注入一个异常。

*   `throw()` 的关键点：
    1.  它在生成器暂停的点引发异常。
    2.  生成器可以捕获并处理异常或让它传播。

*示例*:

```
def number_generator():
    try:
        yield 1
        yield 2
        yield 3
    except ValueError:
        yield 'Error occurred'

gen = number_generator()
print(next(gen))  # 输出: 1
print(gen.throw(ValueError("Custom error")))  # 输出: Error occurred
```

#### `close()`

`close()` 方法用于终止生成器。

*`close()` 的关键点*：

1.  一旦调用 `close()`，生成器应执行任何清理操作，然后引发 `GeneratorExit` 或返回。
2.  在 `close()` 之后，对 `next()` 或 `send()` 的进一步调用将引发 `StopIteration`。

*示例*：

```
def cleanup_generator():
    try:
        yield 1
        yield 2
        yield 3
    finally:
        print("Generator is being closed")

gen = cleanup_generator()
print(next(gen))  # 输出: 1
gen.close()  # 输出: Generator is being closed
```

以下代码展示了 CPython 中在 `_GeneratorContextManager` 定义中使用 `close` 和 `throw`：

```
# 文件: CPython/Lib/contextlib.py
class _GeneratorContextManager(
    _GeneratorContextManagerBase,
    AbstractContextManager,
    ContextDecorator,
):
    """Helper for @contextmanager decorator."""
    ...
    def __exit__(self, typ, value, traceback):
        if typ is None:
            try:
                next(self.gen)
            except StopIteration:
                return False
            else:
                try:
                    raise RuntimeError("generator didn't stop")
                finally:
                    self.gen.close()
        else:
            if value is None:
                # 需要强制实例化，以便我们可以可靠地
                # 判断是否收到相同的异常
                value = typ()
            try:
                self.gen.throw(value)
            except StopIteration as exc:
                # 如果抛出的异常不是传递给 throw() 的相同异常，
                # 则抑制 StopIteration。这防止了在 "with" 语句内部
                # 抛出的 StopIteration 被抑制。
                return exc is not value
            ...
            try:
                raise RuntimeError("generator didn't stop after throw()")
            finally:
                self.gen.close()
```

在 `_GeneratorContextManager` 类中，`__exit__` 方法管理生成器在退出上下文时的行为（即，当 `with` 语句下的代码块完成时）。如果上下文管理器因异常而退出，`typ`、`value` 和 `traceback` 将包含异常类型、值和跟踪信息。

1.  *`throw()` 的用法*：
    `throw()` 方法用于在生成器暂停的点（即，在最后一个 `yield` 语句处）注入异常。
    *   当在 `with` 块中抛出异常（`typ`、`value`、`traceback`）时，将使用异常值调用 `throw()` 方法。
    *   这允许生成器捕获异常并决定如何内部处理它。
    *   如果生成器处理了异常并引发 `StopIteration`，则可以使用此方法抑制异常在上下文管理器外部传播。

2.  *`close()` 的用法*：
    `close()` 方法用于最终化生成器。它在生成器内部引发 `GeneratorExit` 异常，以便它执行任何必要的清理。在此代码中，`close()` 在两种情况下被调用：
    1.  如果生成器在 `next()` 调用后应停止，但没有停止，表明存在逻辑错误，`close()` 确保生成器被正确最终化（代码中的 `if` 块内的用法）。
    2.  如果向生成器抛出异常，并且它没有正确处理它（即，它没有停止），则使用 `close()` 确保生成器干净地退出（代码中的 `else` 块内的用法）。

### 生成器推导式

生成器推导式是创建 Python 中生成器的一种简洁方式。它们与列表推导式类似，但生成的是生成器对象而不是列表。这使得它们在处理大型数据集或不需要一次性获取所有值时内存效率更高。

*生成器推导式的关键点*：

1.  *语法*：它们使用圆括号 `()` 而不是列表推导式使用的方括号 `[]`。
2.  *延迟评估*：它们按需生成值，而不是一次性生成所有值。
3.  *内存效率*：它们非常适合处理大型数据集，因为它们不会在内存中存储所有值。
4.  *一次性使用*：与列表不同，生成器推导式只能迭代一次。

生成器推导式的基本语法如下：

```
(expression for item in iterable if condition)
```

以下是一个比较列表推导式和生成器推导式的简单示例：

```
# 列表推导式
squares_list = [x**2 for x in range(10)]

# 生成器推导式
squares_gen = (x**2 for x in range(10))
```

`squares_list` 立即创建并存储所有平方值在内存中，而 `squares_gen` 创建一个生成器对象，它将按需生成平方值。

生成器推导式在以下场景中很有用：

1.  我们正在处理大型数据集，并希望节省内存。
2.  我们只需要迭代序列一次。
3.  我们将结果传递给一个将迭代它的函数。

我们应该记住，生成器在迭代后会被耗尽：

```
squares_gen = (x**2 for x in range(3))
for sqr in squares_gen:
    print(sqr)

# 这不会打印任何内容
for sqr in squares_gen:
    print(sqr)
```

上面的代码将打印 0、1 和 4 一次，第二个 `for` 循环的体将不会执行，因为生成器已被耗尽。

生成器推导式也可以直接在函数调用中使用：

```
sum(x**2 for x in range(1000000))
```

这计算了平方和，而没有创建包含所有平方值的中间列表。

以下来自 *ml-agents* 库的代码使用生成器推导式创建样本批次：

```
# 文件: ml-agents/mlagents/trainers/buffer.py
class AgentBuffer(MutableMapping):
    def sample_mini_batch(
        self, batch_size: int, sequence_length: int = 1
    ) -> "AgentBuffer":
        """
        从随机起始点和结束点创建一个迷你批次。
        :param batch_size: 要提取的元素数量。
        :param sequence_length: 要采样的序列长度。
        要采样的序列数量将是 batch_size/sequence_length。
        """
        num_seq_to_sample = batch_size // sequence_length
        mini_batch = AgentBuffer()
        buff_len = self.num_experiences
        num_sequences_in_buffer = buff_len // sequence_length
        start_idxes = (
            np.random.randint(num_sequences_in_buffer, size=num_seq_to_sample)
            * sequence_length
        )  # 采样随机序列起始点
        for key in self:
            buffer_field = self[key]
            mb_list = (buffer_field[i : i + sequence_length] for i in start_idxes)
            # 查看如何从列表的列表中创建列表的对比方法：
            # https://stackoverflow.com/questions/952914/how-to-make-a-flat-list-out-of-list-of-lists
            mini_batch[key].set(list(itertools.chain.from_iterable(mb_list)))
        return mini_batch
```

在代码中，`AgentBuffer` 类的 `sample_mini_batch` 方法如下使用生成器推导式：

```
mb_list = (buffer_field[i : i + sequence_length] for i in start_idxes)
```

生成器推导式用于创建从 `buffer_field` 的切片的可迭代序列。每个切片对应于从 `start_idxes` 中指定的索引开始的序列，长度为 `sequence_length` 个元素。

*   `buffer_field[i : i + sequence_length]` 从 `buffer_field` 中提取从索引 `i` 开始并持续 `sequence_length` 个元素的子列表。
*   `for i in start_idxes` 遍历 `start_idxes` 数组中的每个起始索引，该数组包含在缓冲区中随机选择的序列的起始点。

生成器推导式直接用作 `itertools.chain.from_iterable` 的参数。这种组合允许高效地展平序列，而无需在内存中创建整个序列列表。

### 结论

在本章中，我们探讨了 Python 中的迭代世界。我们学习了迭代器、生成器及其异步版本。这些工具帮助我们更有效地处理数据，尤其是在处理大量信息时。我们看到了生成器如何简化创建迭代器的过程，以及异步迭代器如何帮助我们处理异步到达的数据。我们还探讨了像 `yield from` 和生成器方法等高级特性，这些特性让我们能够更好地控制代码的运行方式。

在选择这些迭代工具时，请考虑以下指南：

1.  当你需要动态创建一系列值而不将它们全部存储在内存中时，请使用生成器。它们非常适合大型数据集或无限序列。
2.  当你需要更多控制迭代过程或实现自定义可迭代对象时，请选择迭代器。
3.  对于简单的一行生成器表达式，请选择生成器推导式。对于大型数据集，它们比列表推导式更节省内存。当你需要创建并存储完整的列表在内存中时，请使用列表推导式，特别是对于较小的数据集或需要多次使用结果的情况。
4.  当处理异步数据源或需要产生异步值的场景时，请实现异步生成器。

通过为每种情况选择合适的工具，我们可以编写更高效、可读性和可维护的代码。生成器和迭代器允许我们以懒加载、内存高效的方式处理数据，而它们的异步对应物则使我们能够优雅地处理异步数据流。