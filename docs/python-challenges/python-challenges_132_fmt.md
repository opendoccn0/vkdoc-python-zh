# 最后再处理

`waiting_persons.enqueue("Michael again")`

`next_person = waiting_persons.dequeue()`

`print("Processing " + next_person)`

这个小型示例程序应产生以下输出：

```
Processing Marcello
Processing Michael
Processing Karthi
Processing Michael again
```

## 5.3 解决方案

### 5.3.1 解决方案 1：公共元素（★★✩✩✩）

找出两个列表 `A` 和 `B` 的公共元素，并以集合形式返回。分别实现使用和不使用 Python 集合中匹配函数的版本。编写你自己的函数 `find_common(values1, values2)`，其功能类似于 Python 的 `intersection()` 函数。

**第 5 章 基本数据结构：列表、集合和字典 示例**

| 输入 A | 输入 B | 结果 |
| :--- | :--- | :--- |
| `[1, 2, 4, 7, 8]` | `[2, 3, 7, 9]` | `{2, 7}` |
| `[1, 2, 7, 4, 7, 8]` | `[7, 7, 3, 2, 9]` | `{2, 7}` |
| `[2, 4, 6, 8]` | `[1, 3, 5, 7, 9]` | `∅ = set()` |

**算法** 使用字典，并管理一个计数器来标记元素是否存在于列表 1 或列表 2 中。

首先遍历列表 1 中的所有元素，并在字典中将值设为 1。

然后遍历第二个列表的所有元素。如果字典中已存在该值的条目，则增加计数器。这样，同时存在于两个列表中的元素的值都会变为 2，如果出现多次，值会更高。另一方面，仅存在于列表 2 中的元素永远不会被存储。最后，只保留那些数值大于或等于 2 的条目。

```python
def find_common(values1, values2):
    results = {}
    populate_from_collection1(values1, results)
    mark_if_also_in_second(values2, results)
    return remove_all_just_in_first(results)

def populate_from_collection1(values1, results):
    for elem1 in values1:
        results[elem1] = 1

def mark_if_also_in_second(values2, results):
    for elem2 in values2:
        if elem2 in results:
            results[elem2] += 1

def remove_all_just_in_first(results):
    final_result = set()
    for key, value in results.items():
        if value >= 2:
            final_result.add(key)
    return final_result
```

**第 5 章 基本数据结构：列表、集合和字典 Python 快捷方式** 借助集合推导式，最后一个函数可以写成一行：

```python
def remove_all_just_in_first(results):
    return {key for key, value in results.items() if value >= 2}
```

尽管有了这个改进，但看起来还是太复杂了。如何能做得更好呢？

**优化算法** 实际上，这个问题可以更简洁、更易懂地解决。检查第一个集合中的所有元素是否包含在第二个集合中。如果是，则将这些值包含在结果集中。

```python
def find_common_short(values1, values2):
    results = set()
    for elem1 in values1:
        if elem1 in values2:
            results.add(elem1)
    return results
```

**Python 快捷方式** 借助集合推导式，这变成了一行代码：

```python
def find_common_short_comprehension(values1, values2):
    return {elem1 for elem1 in values1 if elem1 in values2}
```

**内置 Python 快捷方式** 对于你自己的项目，请使用内置功能 `intersection()`：

```python
def find_common_build_in(values1, values2):
    return set(values1).intersection(values2)
```

**验证**

通过以下单元测试来测试实现：

```python
def inputs_and_expected():
    return [([1, 2, 4, 7, 8], [2, 3, 7, 9], {2, 7}),
            ([1, 2, 7, 4, 7, 8], [7, 7, 3, 2, 9], {2, 7}),
            ([2, 4, 6, 8], [1, 3, 5, 7, 9], set())]

@pytest.mark.parametrize("values1, values2, expected",
                         inputs_and_expected())
def test_find_common(values1, values2, expected):
    result = find_common(values1, values2)
    assert result == expected

@pytest.mark.parametrize("values1, values2, expected",
                         inputs_and_expected())
def test_find_common(values1, values2, expected):
    result = find_common_short(values1, values2)
    assert result == expected
```

### 5.3.2 解决方案 2：自定义栈（★★✩✩✩）

定义栈的基本需求，并基于这些需求使用列表实现 `Stack` 类。

**算法** 可以自己实现一个栈，使用列表作为数据存储，但不提供对其的外部直接访问。用户只能通过以下典型的栈方法进行访问：

1.  `push(element)` 在顶部添加一个元素。
2.  `pop()` 取出并移除顶部元素。
3.  `peek()` 查看顶部元素。
4.  `is_empty()` 检查栈是否为空。

每次调用 `push()` 都会在列表末尾添加一个元素。通过这种方式来模拟栈。在访问顶部元素时，会事先检查栈是否为空，如果为空则抛出 `StackIsEmptyException` 异常。否则，返回顶部元素。

```python
class Stack:
    def __init__(self):
        self.__values = []

    def push(self, elem):
        self.__values.append(elem)

    def pop(self):
        if self.is_empty():
            raise StackIsEmptyException()
        return self.__values.pop()

    def peek(self):
        if self.is_empty():
            raise StackIsEmptyException()
        return self.__values[-1]

    def is_empty(self):
        return len(self.__values) == 0

class StackIsEmptyException(Exception):
    pass
```

也许更易理解的做法是在列表开头添加元素并从那里取出。然而，这在性能上是不利的。为什么呢？因为这将导致列表内部数据的不断复制。

此外，有人可能会说，Python 在线文档 3 描述了如何将列表用作栈。即使可行，其接口也不限于上述方法。

在我的书 *Der Weg zum Java-Profi* [Ind20] 中，我详细讨论了这可能带来的问题。

**提示：可见性/可访问性**

虽然像 Java 或 C++ 这样的语言拥有***可见性***来控制并保护对私有类组件的访问，但在 Python 中这是不可能的。不过，有两种变体使用 `_` 和 `__` 来实现类似的效果。这是怎么回事呢？

• 如果名称以 `_` 开头，按照约定，单下划线意味着该方法或属性被视为私有的，是类的实现细节。然而，Python 并不强制执行这一点。特别是，它不会阻止访问。相反，你必须依赖其他程序员遵守这一约定。

[`docs.python.org/3/tutorial/datastructures.html`](https://docs.python.org/3/tutorial/datastructures.html)

## 第 5 章 基本数据结构：列表、集合和字典

• 双下划线 (`__`) 标记一个内部方法。当用于属性时，该属性对于其他类来说，在其名称下将不再对外可见。

对于方法也是如此。

### 验证

你通过一个预定义的流程来验证刚刚实现的栈是否正常工作。首先，插入两个元素。然后使用 `peek()` 查看顶部元素。

之后，使用 `pop()` 移除元素两次。正如预期，它们以与插入顺序相反的顺序被提供。最后，检查栈是否为空。因为栈是空的，随后对顶部元素的检查应该抛出 `StackIsEmptyException` 异常——这里仅以注释形式展示。

```python
def main():
    stack = Stack()
    stack.push("first")
    stack.push("second")
    print("PEEK: " + stack.peek())
    print("POP: " + stack.pop())
    print("POP: " + stack.pop())
    print("ISEMPTY: " + str(stack.is_empty()))
```