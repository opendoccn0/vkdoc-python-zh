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

#### throw()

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



#### close()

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
