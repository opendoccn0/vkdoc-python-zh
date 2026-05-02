# 过滤器

**def** collect_all_v3(values, condition):

**return** list(filter(condition, values))

**检查实现**

让我们尝试一下这些功能的一些实现。首先，测试 remove_all() 的三个变体来删除条目 Mike。最后，collect_all() 应保留所有值为 Mike 的条目。

>>> names = ["Tim", "Tom", "Mike", "Mike", "Mike"]

... remove_all_inplace(names, "Mike")

... **print**(names)

['Tim', 'Tom']

>>> **print**(remove_all_v2(["Tim", "Tom", "Mike", "Mike", "Mike"], "Mike"))

['Tim', 'Tom']

>>> **print**(remove_all_fast(["Tim", "Tom", "Mike", "Mike", "Mike"], "Mike"))

['Tim', 'Tom']

第 5 章 基本数据结构：列表、集合和字典

>>> names = ["Tim", "Tom", "Mike", "Mike", "Mike"]

... **print**(collect_all(names, **lambda** value: value == "Mike"))

['Mike', 'Mike', 'Mike']

**5.1.3 集合**

现在让我们探索集合。数学概念表明它们不包含重复项。

因此，集合形成一种无序的数据结构，不包含重复项，但也不提供索引访问。相反，存在一些集合操作，例如包含性测试以及并集、交集、差集和对称差集的计算。1 此外，还有以下操作：

• **add(element)** 向集合中添加一个元素（如果该元素尚不存在）。

• **update(elements)** 将列表或元组中的元素插入到集合中（如果原始集合中尚不存在这些元素）。

• **remove(element)/discard(element)** 从集合中删除该元素。如果该元素不存在，remove() 会引发 KeyError。而使用 discard() 时，不存在的情况将被忽略，不会发生任何操作。

• **pop()** 从集合中移除第一个元素（如同迭代返回它们的顺序）。

• **clear()** 删除集合中的所有元素。

• **copy()** 返回集合的（浅）副本。2

**示例**

作为集合的示例，首先用花括号定义一个颜色集合（更准确地说，是颜色名称）。然后添加另一个集合，再添加单个元素。

color_set = {"RED", "GREEN", "BLUE"}

color_set.update(["YELLOW", "ORANGE"])

color_set.add("GOLD")

**print**(color_set)

1 包含在 A 或 B 中，但不同时属于两个集合的所有元素。

2 列表也有此功能，但复制数据时切片通常是更好的选择。

第 5 章 基本数据结构：列表、集合和字典 这将产生以下输出（表明插入顺序在集合中不会被保留）：

{'RED', 'BLUE', 'YELLOW', 'GOLD', 'GREEN', 'ORANGE'}

最后，定义两个包含数字的集合，并计算典型的集合操作，如并集、交集和差集：

number_set1 = {1, 2, 3, 4, 5, 6, 7, 8}

number_set2 = {2, 3, 5, 7, 9, 11, 13}

**print**("并集: %s\n 交集: %s\n 差集 1-2: %s\n 对称差集: %s" %

((number_set1 | number_set2), (number_set1 & number_set2),

(number_set1 - number_set2), (number_set1 ^ number_set2)))

这将产生以下输出：

并集: {1, 2, 3, 4, 5, 6, 7, 8, 9, 11, 13}

交集: {2, 3, 5, 7}

差集 1-2: {8, 1, 4, 6}

对称差集: {1, 4, 6, 8, 9, 11, 13}

**5.1.4 键值映射（字典）**

现在让我们转向从键到值的映射。它们也被称为***字典***或***查找表***；其他术语分别是关联数组和哈希表。无论名称如何，其基本思想是为一个唯一的键分配一个值。一个直观的例子是电话簿，其中姓名映射到电话号码。按姓名（键）搜索通常会很快返回一个电话号码（值）。如果没有从电话号码到姓名的反向映射，那么根据电话号码查找姓名就会变得相当费力。

字典存储键值对，并提供以下函数和操作（以及其他）：

• **dictionary[key] = value** 将一个映射（从键到值）作为条目添加到该字典中。如果给定键已存储了值，则该值会被新值覆盖。



• **update(other_dictionary)** 将传入字典中的所有条目插入到当前字典中。这会覆盖已存在条目的值，其方式与简单赋值类似。

第 5 章 基本数据结构：列表、集合与字典

• **items()** 生成一个列表，其中包含字典中所有键值对，以元组形式呈现。
• **keys()/values()** 返回一个列表，包含字典中存储的所有键或值。
• **get(key, default_value)** 获取键 key 对应的关联值。如果该键不存在条目，则返回默认值 default_value。如果调用时未指定默认值，则返回 None。
• **pop(key)** 从字典中删除一个条目（键及其关联值）。返回该键 key 对应的值。如果该键没有存储条目，则会引发 KeyError。
• **clear()** 移除字典中的所有条目。

遗憾的是，并没有像 `contains_key()` 或 `contains_value()` 这样的函数来检查字典中是否存储了特定的键或值。不过，你可以通过使用 `in` 进行查询来轻松实现此功能，如下例所示。

**示例**

同样，你可以通过一个示例来了解一些可能性。为此，你定义一个字典，初始包含一些姓名和年龄。然后添加一个值以及多个值。为了检查，你打印出字典、它的键、它的值以及它的条目。最后，你检查这些结果中是否存在特定值。

```python
mapping = {"Micha" : 49, "Peter": 42, "Tom": 27}
mapping["NEW"] = 42
mapping.update({"Jim" : 37, "John": 55})
print(mapping)
print(mapping.items())
print(mapping.keys())
print(mapping.values())

# "检查键是否存在"
print("contains key Micha?", "Micha" in mapping)
print("Micha values:", mapping.pop("Micha"))
print("contains key Micha?", "Micha" in mapping.keys())
```

第 5 章 基本数据结构：列表、集合与字典

```python
# "检查值是否存在"
print("contains value 55?", 55 in mapping.values())
```

这将产生以下输出：

```
{'Micha': 49, 'Peter': 42, 'Tom': 27, 'NEW': 42, 'Jim': 37, 'John': 55}
dict_items([('Micha', 49), ('Peter', 42), ('Tom', 27), ('NEW', 42), ('Jim', 37), ('John', 55)])
dict_keys(['Micha', 'Peter', 'Tom', 'NEW', 'Jim', 'John'])
dict_values([49, 42, 27, 42, 37, 55])
contains key Micha? True
Micha values: 49
contains key Micha? False
contains value 55? True
```

**示例：通用方式过滤字典元素**

有时，你想找出所有值满足特定条件的键值映射。这可以通过一种通用且优雅的方式编程，以便后续重用，如下所示：

```python
def filter_dict(input_dict, key_value_condition):
    filtered_dict = dict()
    for key, value in input_dict.items():
        if key_value_condition((key, value)):
            filtered_dict[key] = value
    return filtered_dict

def filter_by_value(input_dict, value_condition):
    filtered_result = filter_dict(input_dict,
                                  lambda item: value_condition(item[1]))
    return filtered_result
```

你可以使用更通用的函数（该函数接收键和值的过滤器），也可以使用专门为值过滤设计的特定函数。

第 5 章 基本数据结构：列表、集合与字典

让我们定义一个城市到（近似）人口数量的映射，以及一个针对人口在 20 万到 70 万之间的大城市的过滤条件，来看看实际效果。最后一个调用展示了如果只对键感兴趣，提取它们是多么容易。

```python
cities_sizes = {"Cologne": 1_000_000, "Kiel": 250_000, "Bremen": 550_000,
                "Zurich": 400_000, "Oldenburg": 170_000}
print(filter_dict(cities_sizes, lambda item: 200_000 <= item[1] <= 700_000))
filtered_cities = filter_by_value(cities_sizes,
                                  lambda size: 200_000 <= size <= 700_000)
print(filtered_cities)
print(set(filtered_cities.keys()))
```

这将产生以下输出：

```
{'Kiel': 250000, 'Bremen': 550000, 'Zurich': 400000}
{'Kiel': 250000, 'Bremen': 550000, 'Zurich': 400000}
{'Bremen', 'Zurich', 'Kiel'}
```

**5.1.5 栈：后进先出数据结构**

接下来，我将介绍栈这种数据结构。它并非 Python 的直接组成部分，但在各种使用场景中都非常实用，并且可以轻松实现。

栈类似于一叠纸或一个文件盘，你将东西放在堆叠的顶部，并且只能从顶部取走东西。此外，还可以查看顶部元素。除此之外，它还能提供大小信息，或者至少能检查是否有元素存在。由此形成了构成 API 的以下方法：
1. **push(element)** 在顶部添加一个元素。
2. **pop()** 取出并移除顶部元素。
3. **peek()** 查看顶部元素。
4. **is_empty()** 检查栈是否为空。

第 5 章 基本数据结构：列表、集合与字典

这四种方法足以让栈在实践中和算法中用于各种任务，例如，当需要反转序列时。这种特性在计算机科学中用术语 LIFO（后进先出）来描述。有时也被称为 FCFS（先来先服务）。

练习 2 要求你自行实现一个栈。

**示例**

在完成练习 2 之后，你可以将一些元素放入栈中，查看顶部元素，再从顶部取出元素，最后检查栈是否如预期那样为空：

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

这将提供以下输出：

```
PEEK: second
POP: second
POP: first
ISEMPTY: true
```

**5.1.6 队列：先进先出数据结构**

在结束对基本数据结构的介绍之前，我想谈谈队列。



它们同样不属于 Python 的内置部分。与栈类似，队列通常非常有用，并且也很容易实现。

队列类似于收银台前排起的队伍。人们排队等候，先到的人先被服务，这在计算机科学中被称为 FIFO，即先进先出。

**第 5 章 基本数据结构：列表、集合和字典** 通常，只有少数操作（如添加和移除元素）能从队列中受益。此外，还可以查看队列开头的元素。除此之外，它还能提供大小信息，或者至少能检查队列中是否有元素。由此形成了构成 API 的以下方法：

1.  **enqueue(element)** 将一个元素添加到队列的末尾。
2.  **dequeue()** 移除并返回队列开头的元素。
3.  **peek()** 查看队列开头的元素。
4.  **is_empty()** 检查队列是否为空。

这四种方法足以在实际任务和算法中创建队列，例如，当你打算将递归算法转换为迭代算法时。

**实现**

方法名称反映了前面描述的概念。为此，实现将其元素存储在一个列表中，并在末尾插入元素。通过使用 `pop(0)` 或更短的 `pop()` 来提供最前面的元素。

**class** Queue:

**def** __init__(self):

self.values = []

**def** enqueue(self, elem):

self.values.append(elem)

**def** dequeue(self):

**if** self.is_empty():

**raise** QueueIsEmptyException()

**return** self.values.pop(0);

**def** peek(self):

**if** (self.is_empty()):

**raise** QueueIsEmptyException()

**return** self.values[0]

**第 5 章 基本数据结构：列表、集合和字典** **def** is_empty(self):

**return** len(self.values) == 0

**class** QueueIsEmptyException(Exception):

**pass**

**示例**

为了理解其工作原理，你可以向队列中插入一些元素，然后只要有元素就处理它们。特别地，针对条目 Michael 进行了重新处理。

**def** main():

waiting_persons = Queue()

waiting_persons.enqueue("Marcello")

waiting_persons.enqueue("Michael")

waiting_persons.enqueue("Karthi")

**while not** waiting_persons.is_empty():

**if** waiting_persons.peek() == "Michael":

