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

在这段代码中，`__iter__()`检查`ids_iterator`是否为`None`。如果是，它使用从`get_all_documents()`方法获得的文档 ID 初始化`ids_iterator`属性。`__next__()`方法首先检查`ids_iterator`是否为空。如果为空，它引发`StopIteration`以表示迭代完成。如果`ids_iterator`中仍有 ID，它检索第一个 ID（`curr_id`），使用它通过`get_document_by_id(curr_id)`获取相应的文档，然后从`ids_iterator`中删除此 ID。

这种定义允许`BaseDocumentStore`在循环中使用，以遍历所有文档，逐个通过 ID 获取每个文档。这对于按顺序处理或访问文档而不需要一次性将它们全部加载到内存中非常有用。

“ids_iterator”可以进一步改进。它目前在每个迭代上执行切片操作，这可能在较长的列表或大规模操作中效率低下。为了改进实现，我们可以使用生成器表达式来构建“ids_iterator”，这样可以避免切片并避免每次都需要创建新列表。

### next() 和 **__iter__** 方法

在 Python 中，`next()`和`iter()`函数，以及它们对应的双下划线方法`__next__()`和`__iter__()`，是迭代器协议的支柱。让我们详细探讨每个这些，并看看它们如何协同工作以创建和使用迭代器。

#### **iter()** 函数和 **__iter__**() 双下划线方法

`iter()`函数用于从可迭代对象中获取迭代器。当我们对对象调用`iter()`时，Python 会查找对象的`__iter__()`方法。此方法应返回一个迭代器对象。

`__iter__()`方法有两个主要用途：

1.  对于可迭代对象，它返回一个迭代器。

2.  对于迭代器对象，它返回迭代器本身（通常是`return self`）。

这种设计允许我们使用相同的对象作为可迭代和迭代器，这是 Python 中的一种常见模式。



#### 下一个()函数和 __next__()魔法方法

一旦我们有了迭代器，我们就使用`next()`函数来检索序列中的下一个项目。`next()`函数调用迭代器的`__next__()`方法，该方法负责：

1. 返回序列中的下一个项目
2. 跟踪迭代的当前状态
3. 当没有更多项目时引发`StopIteration`异常

`StopIteration`异常是迭代器协议的关键部分。它表示迭代已完成，允许循环和其他构造知道何时停止。

以下是这些方法在实际中如何协同工作的示例：

1. 当我们开始迭代（例如，在 for 循环中）时，Python 在对象上调用`iter()`，这会调用`__iter__()`以获取迭代器。

2. 然后，Python 反复调用此迭代器的`next()`，这会调用`__next__()`以获取每个项目。

3. 这会一直持续到`__next__()`引发`StopIteration`异常，表示序列的结束。

这种机制允许 Python 以统一的方式处理各种类型的序列，甚至无限生成器。这是我们在 for 循环、列表推导式和其他可迭代上下文中使用的干净、一致语法的实现。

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

在这个例子中，`Range`是一个模仿简单范围函数的迭代器。`iter()`函数用于从`my_range`获取迭代器，`next()`用于获取每个后续值，直到引发`StopIteration`异常。

以下是从*pgcli*库中`iter()`和`next()`使用的一个示例：

```
