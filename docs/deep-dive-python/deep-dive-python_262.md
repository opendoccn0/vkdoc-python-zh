# 处理 item
```

`async for`循环自动处理`__anext__()`方法的等待和`StopAsyncIteration`异常，这使得异步迭代器易于处理。

### 生成器

生成器提供了一种简洁的方式来创建迭代器，允许我们使用函数定义序列。



### 生成器与迭代器

迭代器，正如我们之前讨论的，是实现了迭代协议的对象，具有 `__iter__()` 和 `__next__()` 方法。它们允许我们遍历一系列项目，但需要我们显式地维护迭代状态。

另一方面，生成器是一种特殊的迭代器，它使用函数定义。生成器的关键特性包括：

1.  *简单性*：生成器使用带有 `yield` 关键字的函数创建。这使得它们比完整的迭代器类更容易编写。

2.  *状态管理*：生成器自动管理其状态。当调用生成器函数时，它返回一个生成器对象，该对象记得在调用之间它停在了哪里。

3.  *延迟评估*：与迭代器一样，生成器按需生成值，这对于大型或无限序列来说内存效率更高。

4.  *可读性*：与复杂的迭代器类相比，生成器函数通常会导致更易于阅读和维护的代码。

5.  *双向通信*：生成器允许通过 `send()` 方法进行双向通信，我们将在后面讨论。

以下是一个简单的比较：

*迭代器（作为一个类）*：

```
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

*生成器（作为一个函数）*：

```
def count_up(start, end):
current = start
while current <= end:
yield current
current += 1
```

正如我们所见，生成器版本更简洁，更容易一眼看出。它用更少的代码实现了相同的结果，并且没有显式地管理迭代状态。

生成器在需要处理数据序列的场景中表现出色，尤其是当这些序列很大或甚至无限时。它们提供了一种干净、高效的方法来按需生成数据，使它们成为 Python 程序员工具箱中的宝贵工具。

### Yield 和 Yield From

`yield` 关键字及其扩展 `yield from` 是在 Python 中使用生成器的基石。它们提供了创建生成器和委派给子生成器的强大机制。

#### Yield

`yield` 关键字将普通函数转换为生成器函数。当函数包含 `yield` 时，它成为在调用时返回生成器对象的生成器函数。

关于 `yield` 的关键点：

1.  *状态保留*：当生成器函数产生一个值时，它暂停其执行，保留其状态。当再次调用时，它从上次停止的地方继续。

2.  *延迟评估*：值一次生成一个，仅在请求时生成，这对于大型序列来说内存效率更高。

3.  `yield` 允许创建无限序列，因为值是按需产生的。

以下是一个在生成器中使用 `yield` 的示例：

```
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

#### Yield From

`yield from` 是 `yield` 的扩展，允许生成器将部分操作委派给另一个生成器。它对于创建复合生成器和简化嵌套结构的处理非常有用。

关于 `yield from` 的关键点：

1.  *委派*：它将值的生成委派给另一个生成器或可迭代对象。

2.  *简化*：它简化了从子生成器产生所有值的过程。

3.  *双向通信*：它允许调用者和子生成器之间进行双向通信。

以下是一个 `yield from` 的示例：

```
def chain(*iterables):
for it in iterables:
yield from it
```

这个生成器将多个可迭代对象连接在一起。`yield from` 语句负责遍历每个可迭代对象并产生其值。

另一个常见用例是简化嵌套结构：

```
def flatten(nested_list):
for item in nested_list:
if isinstance(item, list):
yield from flatten(item)
else:
yield item
```

这个生成器递归地简化嵌套列表结构，使用 `yield from` 将嵌套列表的递归调用委派出去。

以下代码片段显示了如何使用 `yield` 和 `yield from` 定义 `_BatchLoader` 类的 `__iter__` 双下划线作为生成器函数：

```
