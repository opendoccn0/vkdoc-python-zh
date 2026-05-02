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

```
yield from self.pad_last_batch(batch)
```



### 异步生成器

异步生成器结合了生成器和异步编程的概念。它们允许我们创建异步代码，可以在一段时间内产生一系列值，这使得它们非常适合处理异步数据流。异步生成器使用 `async def` 语法和 `yield` 关键字定义。它们允许异步迭代，这意味着我们可以在 `async for` 循环中使用它们。它们是在 Python 3.6 中通过 PEP 525 引入的。

*   与常规生成器类似，异步生成器按需产生值，但处于异步环境中。

*   异步生成器自动实现异步迭代器协议。

以下是一个异步生成器的简单示例：

```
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

```
async def process_data():
async for item in async_generator():
await process_item(item)
```

在这个例子中，`async_generator()` 可以是一个异步生成器或任何实现异步迭代器协议的对象。循环将等待每个项目异步产生后再进行处理。

异步 for 循环还可以与异步推导式一起使用，提供一种简洁的方法从异步数据源创建列表、集合或字典：

```
results = [result async for result in async_generator() if await is_valid(result)]
```

### 生成器方法：**send()**, **throw()**, 和 **close**()

Python 中的生成器不仅用于产生值；它们还通过 `send()`、`throw()` 和 `close()` 等方法支持高级控制流。这些方法允许与生成器进行双向通信，并提供影响其执行的方式。

#### send()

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
