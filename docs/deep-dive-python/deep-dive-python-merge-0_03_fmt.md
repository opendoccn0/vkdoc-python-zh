# 3. 集合和字典

在上一章中，我们讨论了元组，它们是不可变的、有序的集合，通常用于分组相关数据。我们看到了元组在可变性和返回多个值的功能方面的不同。在理解序列和不可变性的基础上，我们现在将注意力转向两种更多的集合类型：字典和集合。

在 Python 中，字典和集合是基本的数据结构，用于以与序列显著不同的方式存储和操作集合。字典通常称为“`dict`”，是无序的键-值对集合，其中每个键是唯一的，映射到特定的值。字典特别适用于快速查找、灵活的数据建模和动态更新。

另一方面，集合是无序的唯一元素集合。它们非常适合检查成员资格、消除重复项以及根据集合理论执行操作，如并集、交集和差集。

在本章中，我们将深入了解字典和集合的核心行为，探索它们支持的运算，并学习在实际的 Python 程序中有效地使用它们的实用技术。

## Python 中的集合

集合是唯一元素的无序集合。集合是可变的，但集合中的元素应该是可哈希的。这意味着集合成员应该是不可变的。

`基本初始化`：

集合可以使用集合构造函数或使用花括号和逗号分隔的元素来初始化。

```python
# 使用花括号
fruits = {"apple", "banana", "cherry"}

# 使用 set() 构造函数
numbers = set([1, 2, 3, 4, 5])
print(f"{numbers=}")
print(f"{fruits=}")
"""输出:
numbers={1, 2, 3, 4, 5}
fruits={'cherry', 'apple', 'banana'}
"""
```

`添加和删除元素`：

可以使用 `add` 方法向集合中添加成员。对于删除元素

1.  `remove` 方法从集合中删除一个元素，如果找不到元素则引发 `KeyError`。

2.  `discard` 方法如果存在则删除一个元素；否则不引发错误。

    ```python
    fruits = {"cherry", "apple", "banana"}
    fruits.add("orange")
    fruits.remove("banana")  # 如果找不到则引发 KeyError
    fruits.discard("grape")  # 如果找不到则不引发错误
    print(f"{fruits=}")
    # 输出: fruits={'cherry', 'apple', 'orange'}
    ```

`检查成员资格`：

与其他容器数据类型类似，可以使用 `in` 关键字来检查集合成员资格。

```python
fruits = {"cherry", "apple", "banana"}
print("apple" in fruits)  # True
print("other" in fruits)  # False
```

`基本集合运算`：

集合支持基本的数学集合运算，如并集、交集和集合差。

```python
set1 = {1, 2, 3}
set2 = {3, 4, 5}

# 并集
union_set = set1 | set2
print(f"并集: {union_set}")

# 输出: {1, 2, 3, 4, 5}

# 交集
intersection_set = set1 & set2
print(f"交集: {intersection_set}")

# 输出: {3}

# 差集
difference_set = set1 - set2
print(f"差集: {difference_set}")

# 输出: {1, 2}
```

集合的关键特性如下：

*   集合允许快速成员资格测试。
*   集合支持数学集合运算。
*   集合不包含重复元素。每个元素只出现一次。

```python
example_set = set()
example_set.add(1)
example_set.add(2)
example_set.add(1)
print(example_set)  # 输出: {1, 2}
```

由于这个特性，集合通常用于从列表中删除重复项。

```python
example_list = [1, 3, 2, 1]
print(set(example_list))

# 输出: {1, 2, 3}
```

## Python 中的字典

Python 中的字典，称为“`dict`”，是键值对的集合。字典中的每个键应该是可哈希的，并映射到特定的值。字典在数据检索、插入和删除操作中非常高效。

`字典初始化`：

我们可以使用花括号 `{}` 和冒号分隔的键值对来创建字典，或者使用 `dict()` 函数。

```python
# 使用花括号创建字典
person = {"name": "Alice", "age": 30, "city": "New York"}
print(person)

# 输出: {'name': 'Alice', 'age': 30, 'city': 'New York'}

# 使用 dict() 函数创建字典
person = dict(name="Alice", age=30, city="New York")
print(person)

# 输出: {'name': 'Alice', 'age': 30, 'city': 'New York'}
```

`访问值`：

我们可以使用方括号 `[]` 或 `get()` 方法来访问与特定键关联的值。

```python
person = {"name": "Alice", "age": 30, "city": "New York"}

# 使用方括号
print(person["name"]) # 输出: Alice

# 使用 get() 方法
print(person.get("age")) # 输出: 30
```

`添加和更新键值对`：

我们可以使用方括号 `[]` 来添加新的键值对或更新现有键的值。

```python
person = {"name": "Alice", "age": 30, "city": "New York"}

# 添加新的键值对
person["email"] = "alice@example.com"
print(person)

# 输出: {'name': 'Alice', 'age': 30, 'city': 'New York', 'email': 'alice@example.com'}

# 更新现有键的值
person["age"] = 31
print(person)

# 输出: {'name': 'Alice', 'age': 31, 'city': 'New York', 'email': 'alice@example.com'}
```

`删除键值对`：

我们可以使用 `del` 语句或 `pop()` 方法来删除键值对。

```python
person = {"name": "Alice", "age": 30, "city": "New York", "email": "alice@example.com"}

# 使用 del 语句
del person["city"]
print(person)  # 输出: {'name': 'Alice', 'age': 31, 'email': 'alice@example.com'}

# 使用 pop() 方法
email = person.pop("email")
print(email)

# 输出: alice@example.com
print(person)

# 输出: {'name': 'Alice', 'age': 31}
```

`检查键`：

我们可以使用 `in` 关键字来检查键是否存在于字典中。

```python
person = {"name": "Alice", "age": 30}
print("name" in person)  # 输出: True
print("city" in person)  # 输出: False
```

`遍历字典`：

我们可以使用循环遍历字典的键、值或键值对。

```python
person = {"name": "Alice", "age": 30}

# 遍历键
for key in person:
    print(key)
""" 输出:
name
age
"""

# 遍历值
for value in person.values():
    print(value)
""" 输出:
Alice
30
"""

# 遍历键值对
for key, value in person.items():
    print(key, value)
""" 输出:
name Alice
age 30
"""
```

`字典方法`：

字典包含用于各种操作的有用方法：

*   `keys()`：返回所有键的视图对象

    ```python
    person = {"name": "Alice", "age": 30}
    print(person.keys())
    # 输出: dict_keys(['name', 'age'])
    ```

*   `values()`：返回所有值的视图对象

    ```python
    person = {"name": "Alice", "age": 30}
    print(person.values())
    # 输出: dict_values(['Alice', 30])
    ```

*   `items()`：返回所有键值对的视图对象

    ```python
    person = {"name": "Alice", "age": 30}
    print(person.items())
    # 输出: dict_items([('name', 'Alice'), ('age', 30)])
    ```

*   `clear()`：从字典中删除所有键值对

    ```python
    person = {"name": "Alice", "age": 30}
    person.clear()
    print(person)
    # 输出: {}
    ```

## 列表推导

列表推导提供了一种简洁的方法来在 Python 中创建字典和集合。列表推导可以使代码更易于阅读和高效，通过将创建和填充这些数据结构合并为单行可读的代码。

### 字典推导

字典推导允许我们在单行代码中创建字典。其语法与列表推导类似，但使用花括号 `{}` 和冒号来分隔键和值。

`基本语法`：

```python
{key: value for item in iterable}
```

`示例`：

1.  从元组列表创建字典：

    ```python
    pairs = [("name", "Alice"), ("age", 30), ("city", "New York")]
    person = {key: value for key, value in pairs}
    print(person)  # 输出: {'name': 'Alice', 'age': 30, 'city': 'New York'}
    ```

2.  创建包含数字平方的字典：

    ```python
    squares = {x: x**2 for x in range(1, 6)}
    print(squares)
    # 输出: {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
    ```

3.  过滤项：

    ```python
    original = {"a": 1, "b": 2, "c": 3, "d": 4}
    filtered = {k: v for k, v in original.items() if v % 2 == 0}
    print(filtered)  # 输出: {'b': 2, 'd': 4}
    ```

### 集合推导式

集合推导式允许我们在一行代码中创建集合。其语法与字典推导式类似，但它包含一个表达式，该表达式生成单个集合元素，而不是键值对。

`基本语法`:

```python
{表达式 for 元素 in 可迭代对象}
```

`示例`:

1.  创建一个平方数的集合：

    ```python
    squares = {x**2 for x in range(1, 6)}
    print(squares)
    # 输出: {1, 4, 9, 16, 25}
    ```

2.  从包含重复元素的列表中创建一个集合：

    ```python
    numbers = [1, 2, 2, 3, 4, 4, 5]
    unique_numbers = {x for x in numbers}
    print(unique_numbers)
    # 输出: {1, 2, 3, 4, 5}
    ```

    通常，使用 `set(numbers)` 可以更轻松地完成去重。

3.  在集合推导式中过滤元素：

    ```python
    original = [1, 2, 3, 4, 5, 6]
    evens = {x for x in original if x % 2 == 0}
    print(evens)
    # 输出: {2, 4, 6}
    ```

通过使用字典和集合推导式，我们可以编写更简洁、更易读的代码，使创建和高效操作这些数据结构变得更加容易。

## 哈希性

哈希性是 Python 中的一个基本概念，它决定了对象是否可以用作字典中的键或集合中的元素。如果一个对象在其生命周期内具有一个保持不变的哈希值，并且可以与其他对象进行比较，则认为该对象是可哈希的。可哈希对象必须实现 `__hash__()` 和 `__eq__()` 方法。

集合和字典基于哈希性的概念：

*   `集合`：集合使用哈希值快速确定元素是否存在，确保每个元素都是唯一的。
*   `字典`：字典使用哈希值高效地存储和检索键值对。

### 集合中的哈希性

集合元素必须是可哈希的。这意味着当尝试将不可哈希的元素添加到集合中时，应该引发错误。

```python
valid_set = {1, "a", (1, 2)}  # 有效
invalid_set = {[1, 2], {3, 4}}  # TypeError: unhashable type: 'list'
```

集合可以包含字符串、元组等可哈希成员。添加可变元素将导致 `TypeError`。

### 字典中的哈希性

字典键必须是可哈希的。与集合元素类似，只有可哈希/不可变对象才能作为字典键。

```python
valid_dict = {1: "one", "two": 2, (3, 4): "tuple"}  # 有效
invalid_dict = {[1, 2]: "list"}  # TypeError: unhashable type: 'list'
```

### 哈希冲突

当两个不同的对象具有相同的哈希值时，会发生哈希冲突。在字典中，如果它们被认为是相等的，这可能导致一个键替换另一个键。

例如，整数 `1` 和布尔值 `True` 都具有相同的哈希值。

```python
print(hash(1))  # 输出: 1
print(hash(True))  # 输出: 1
```

当这些用作字典键时，它们都被认为是相等的，用于存储和检索字典成员。

```python
example_dict = {1: "one", True: "true"}
print(example_dict)  # 输出: {1: 'true'}
```

在这种情况下，键 `1` 提供的值被 `True` 替换，因为这两个键具有相同的哈希值。

```python
print(example_dict[1])  # 输出: 'true'
print(example_dict[True])  # 输出: 'true'
```

由于字典值是根据键的哈希值映射的，因此 `1` 和 `True` 都可以用来获取相应的值。

### 自定义可哈希对象

我们可以通过实现 `__hash__()` 和 `__eq__()` 方法来创建自定义对象，并定义它们的哈希行为。这将允许我们使用自定义类的实例作为字典的键或集合的元素。

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    def __hash__(self):
        return hash((self.name, self.age))
    def __eq__(self, other):
        if not isinstance(other, Person):
            return False
        return self.name == other.name and self.age == other.age
    def __repr__(self):
        return f"Person({self.name}, {self.age})"

person1 = Person("Alice", 30)
person2 = Person("Bob", 25)
employee_dict = {person1: "Employee 1", person2: "Employee 2"}
print(employee_dict[Person("Alice", 30)])

# 输出: Employee 1
example_set = {person1, person2}
print(example_set)

# 输出: {Person(Bob, 25), Person(Alice, 30)}
```

我们已经为 `Person` 类定义了一个自定义的哈希方法。当使用此类对象作为集合元素或字典键时，将使用此自定义哈希函数。

## 更多集合操作

除了基本操作外，Python 集合还提供了一系列高级方法和操作，允许进行更复杂的操作和查询。这些操作可以帮助我们执行诸如查找子集、超集和对称差集等任务，以及使用新元素更新集合。

### 对称差集

我们可以使用 `symmetric_difference()` 方法或 `^` 运算符来查找存在于任一集合中但不在两个集合中的元素。

```python
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}
sym_diff = set1 ^ set2  # {1, 2, 5, 6}
```

### 子集和超集检查

`子集`：我们可以使用 `issubset()` 方法检查一个集合是否是另一个集合的子集。如果一个集合 `Set1` 的所有元素也都在 `Set2` 中，则称 `Set1` 是 `Set2` 的子集。

`超集`：我们可以使用 `issuperset()` 方法检查一个集合是否是另一个集合的超集。如果一个集合 `Set1` 包含 `Set2` 的所有元素，则称 `Set1` 是 `Set2` 的超集。

```
set1 = {1, 2}
set2 = {1, 2, 3, 4}
is_subset = set1.issubset(set2)  # True
is_superset = set2.issuperset(set1)  # True
```

### 不相交集合检查

`isdisjoint()` 方法返回 true，如果集合与作为方法调用参数传递的另一个集合没有共同元素。

```
set1 = {1, 2}
set2 = {3, 4}
are_disjoint = set1.isdisjoint(set2)  # True
```

### 清空集合

我们可以使用 `clear()` 方法从集合中删除所有元素。

```
my_set = {1, 2, 3}
my_set.clear()
print(my_set)  # 输出: set()
```

### pop 方法

集合的 `pop()` 方法从集合中删除并返回一个随机元素。

```
my_set = {1, 2, 3}
element = my_set.pop()  # 删除并返回一个随机元素
print(f"{element} was removed")  # 1 was removed
print(my_set)  # {2, 3}
element = my_set.pop()
print(f"{element} was removed")  # 2 was removed
print(my_set)  # {3}
```

### 更新方法

集合上的更新方法可用于原地更新集合。大多数这些方法接受任意数量的可迭代对象作为参数，并根据提供的可迭代对象成员执行指定的操作来更新集合。

#### update 方法

集合上的 `update()` 方法接受多个可迭代对象，并更新集合，将所有其他集合中的元素添加到集合中。

```
set1 = {1, 2, 3}
set1.update([3, 4], {5, 6})
print(set1)  # {1, 2, 3, 4, 5, 6}
```

`update()` 调用等同于 `set |= other`。

#### 交集更新

`intersection_update()` 方法仅保留两个集合中都存在的元素。

```
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}
set1.intersection_update(set2)
print(set1)  # {3, 4}
```

交集更新等同于 `set &= other`。

#### 差集更新

`difference_update()` 方法通过删除在另一个集合中找到的元素来更新集合。

```
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}
set1.difference_update(set2)
print(set1)  # {1, 2}
```

差集更新等同于 `set -= other`。

#### 对称差集更新

`symmetric_difference_update()` 方法通过将仅存在于任一集合中的元素更新到集合中。它仅接受单个可迭代对象作为参数。

```
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}
set1.symmetric_difference_update(set2)
print(set1)  # {1, 2, 5, 6}
```

此操作等同于 `set ^= other`。

### 更多字典操作

除了基本操作外，Python 字典还提供了一系列高级方法和功能，允许进行更复杂的操作和查询。这些高级操作可以帮助我们执行诸如设置默认值、合并字典和操作字典视图对象等任务。

#### `setdefault()` 方法

`setdefault()` 方法如果键存在于字典中，则返回该键的值。如果不存在，则使用指定的默认值插入键并返回它。

```
person = {
    "name": "Alice",
    "age": 30,
}

# 使用 setdefault() 获取现有键的值
print(person.setdefault("name", "Unknown"))  # 输出: Alice

# 使用 setdefault() 插入具有默认值的新键
print(person.setdefault("city", "New York"))  # 输出: New York
print(person)  # 输出: {'name': 'Alice', 'age': 30, 'city': 'New York'}
```

在上面的代码片段中，键 `city` 是使用 `setdefault()` 方法设置的。键 `name` 已经存在于字典中。因此，它被检索并返回。

#### `popitem()` 方法

`popitem()` 方法移除并返回字典中最后插入的键值对。此方法对于实现 LIFO（后进先出）顺序很有用。

```
person = {
    "name": "Alice",
    "age": 30,
    "city": "New York",
}

# 使用 popitem() 移除最后一个键值对
last_item = person.popitem()
print(last_item)  # 输出: ('city', 'New York')
print(person)  # 输出: {'name': 'Alice', 'age': 30}
```

#### `update()` 方法

`update()` 方法使用来自另一个字典或键值对可迭代对象的元素更新字典。

```
person = {"name": "Alice", "age": 30}
person.update({"email": "alice@example.com", "age": 31})
print(person)
# 输出: {'name': 'Alice', 'age': 31, 'email': 'alice@example.com'}
```

#### `fromkeys()` 方法

`fromkeys()` 类方法在 `dict` 类上创建一个新的字典，其键来自一个可迭代对象，值设置为指定的默认值。

```
keys = ["name", "age", "city"]
example_dict = dict.fromkeys(keys, "Unknown")
print(example_dict)
# 输出: {'name': 'Unknown', 'age': 'Unknown', 'city': 'Unknown'}
```

#### 字典视图对象

字典视图对象提供对字典条目的动态视图，这意味着当字典发生变化时，视图会反映这些变化。

有三种类型的视图对象——键、值和项：

*   `keys()`：返回所有键的视图对象

    ```
    person = {"name": "Alice", "age": 30}
    keys_view = person.keys()
    print(keys_view)
    # 输出: dict_keys(['name', 'age'])
    ```

*   `values()`：返回所有值的视图对象

    ```
    values_view = person.values()
    print(values_view)
    # 输出: dict_values(['Alice', 30])
    ```

*   `items()`：返回所有键值对的视图对象

    ```
    items_view = person.items()
    print(items_view)
    # 输出: dict_items([('name', 'Alice'), ('age', 30)])
    ```

这些视图对象是动态的，并反映对字典所做的更改。

```
person["city"] = "New York"
print(keys_view)
# 输出: dict_keys(['name', 'age', 'city'])
print(values_view)
# 输出: dict_values(['Alice', 30, 'New York'])
print(items_view)
# 输出: dict_items([('name', 'Alice'), ('age', 30), ('city', 'New York')])
```

在这里，向字典添加 `city` 键的变化反映在所有字典视图对象中。

#### 字典打包和解包

在 Python 中，处理接受可变数量关键字参数的函数时，通常会使用字典打包和解包。

##### 将 `**kwargs` 打包到字典中

我们还可以使用函数定义中的 `**kwargs` 语法将关键字参数打包到字典中。这允许函数接受任意数量的关键字参数。

```
def print_info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

# 使用关键字参数调用函数
print_info(name="Bob", age=25, city="Los Angeles", profession="Engineer")
# 输出:
# name: Bob
# age: 25
# city: Los Angeles
# profession: Engineer
```

在这个例子中，`print_info()` 可以接受任意数量的关键字参数。在函数参数中使用 `**kwargs` 将使传递的参数打包到一个名为 `kwargs` 的字典中。

##### 字典解包

我们可以使用 `**` 操作符将字典传递给函数作为关键字参数，这被称为字典解包。

```
def greet(name, city, age):
    print(f"Hello, my name is {name}, I'm {age} years old and I live in {city}.")

# 包含参数的字典
person_info = {"name": "Alice", "age": 30, "city": "New York"}

# 解包字典以作为关键字参数传递
greet(**person_info)
# 输出:
# Hello, my name is Alice, I'm 30 years old and I live in New York.
```

在这个例子中，`person_info` 字典用于将参数传递给 `greet()` 函数。注意，在这里，字典键和函数参数是相同的。这是解包在调用使用关键字参数的函数时必须满足的条件。

下面的代码片段来自 `FastAPI`，展示了实际的字典解包示例：

```
# 文件: fastapi/utils.py
def create_response_field(
    name: str,
    type_: Type[Any],
    class_validators: Optional[Dict[str, Validator]] = None,
    default: Optional[Any] = Undefined,
    required: Union[bool, UndefinedType] = Undefined,
    model_config: Type[BaseConfig] = BaseConfig,
    field_info: Optional[FieldInfo] = None,
    alias: Optional[str] = None,
    mode: Literal["validation", "serialization"] = "validation",
) -> ModelField:
    """
    创建一个新的响应字段。如果类型无效，则引发异常。
    """
    class_validators = class_validators or {}
    if PYDANTIC_V2:
        field_info = field_info or FieldInfo(
            annotation=type_, default=default, alias=alias
        )
    else:
        field_info = field_info or FieldInfo()
    kwargs = {"name": name, "field_info": field_info}
    if PYDANTIC_V2:
        kwargs.update({"mode": mode})
    else:
        kwargs.update(
            {
                "type_": type_,
                "class_validators": class_validators,
                "default": default,
                "required": required,
                "model_config": model_config,
                "alias": alias,
            }
        )
    try:
        return ModelField(**kwargs)  # type: ignore[arg-type]
    except (RuntimeError, PydanticSchemaGenerationError):
        raise fastapi.exceptions.FastAPIError(
            "Invalid args for response field! Hint: "
            f"check that {type_} is a valid Pydantic field type. "
            "If you are using a return type annotation that is not a valid Pydantic "
            "field (e.g. Union[Response, dict, None]) you can disable generating the "
            "response model from the type annotation with the path operation decorator "
            "parameter response_model=None. Read more: "
            "https://fastapi.tiangolo.com/tutorial/response-model/"
        ) from None
```

在这个例子中，创建了一个 `kwargs` 字典并填充了各种参数。这个字典的内容取决于代码是在 Pydantic v2 还是更早的版本上运行。根据 Pydantic 版本和其他条件，不同的参数集包含在 `kwargs` 字典中。

在 `ModelField(**kwargs)` 中的 `**kwargs` 语法将 `kwargs` 字典解包为 `ModelField` 构造函数的关键字参数。通过使用字典解包，代码可以处理不同的 Pydantic 版本，而无需进行单独的函数调用或复杂的 if-else 结构。

##### 字典合并和解包

Python 3.5（根据 PEP 448）引入了一种使用 `**` 解包操作符合并字典的新方法。这允许在组合字典时编写更简洁、更易读的代码。

```
dict1 = {"a": 1, "b": 2}
dict2 = {"c": 3, "d": 4}
merged = {**dict1, **dict2, "e": 5}
print(merged)
# 输出: {'a': 1, 'b': 2, 'c': 3, 'd': 4, 'e': 5}
```

在代码片段中，使用 `**` 字典解包操作符创建合并的字典，通过结合两个字典（`dict1` 和 `dict2`）来创建。

### 集合变体：frozenset

在 Python 中，`frozenset` 是集合的一个不可变版本。它是一个内置类，用于创建一个不可更改的唯一元素集合。一旦创建，`frozenset` 就不能被修改。我们无法添加或删除元素。

与常规集合不同，`frozenset` 是可哈希的。这意味着它们可以用作字典键或作为其他集合的元素。可以使用 `frozenset()` 构造函数创建 `frozenset`。

以下是从 Django 中摘录的代码片段，其中使用 `frozenset` 来定义一组固定的格式设置：

```
# 文件：django/utils/formats.py
FORMAT_SETTINGS = frozenset(
    [
        "DECIMAL_SEPARATOR",
        "THOUSAND_SEPARATOR",
        "NUMBER_GROUPING",
        "FIRST_DAY_OF_WEEK",
        "MONTH_DAY_FORMAT",
        "TIME_FORMAT",
        "DATE_FORMAT",
        "DATETIME_FORMAT",
        "SHORT_DATE_FORMAT",
        "SHORT_DATETIME_FORMAT",
        "YEAR_MONTH_FORMAT",
        "DATE_INPUT_FORMATS",
        "TIME_INPUT_FORMATS",
        "DATETIME_INPUT_FORMATS",
    ]
)
```

使用 `frozenset` 确保了 `FORMAT_SETTINGS` 集合不会被意外修改。

## 字典：变体

Python 标准库包含了许多用于各种操作的专门字典类。在接下来的几节中，我们将探讨其中的一些。

# Python collections模块常用类详解

## collections.defaultdict

`defaultdict` 是 `Python` 的 `dict` 的一个子类，它自动处理缺失的键。当访问一个不存在的键时，它会调用一个工厂函数来为该键创建一个默认值，而不是引发 `KeyError`。这种行为简化了涉及数据累积或分组的代码场景。

`defaultdict` 的签名如下：
```
class collections.defaultdict(default_factory=None, /[, ...])
```
`default_factory` 是一个可调用的对象，当找不到键时返回默认值。如果没有提供，`defaultdict` 对于缺失的键的行为就像一个常规字典。

以下是从 `Django` 中摘录的代码片段，展示了 `defaultdict` 的用法：
```
# 文件：django/utils/cache.py
def patch_cache_control(response, **kwargs):
    """
    通过添加所有关键字参数来修补 Cache-Control 标头。
    转换如下：
    * 所有关键字参数名称都转换为小写，下划线转换为连字符。
    * 如果参数的值为 True（确切地是 True，而不仅仅是真值），则只添加参数名称到标头中。
    * 所有其他参数都添加其值，在应用 str() 之后。
    """
    def dictitem(s):
        t = s.split("=", 1)
        if len(t) > 1:
            return (t[0].lower(), t[1])
        else:
            return (t[0].lower(), True)
    ...
    cc = defaultdict(set)
    if response.get("Cache-Control"):
        for field in cc_delim_re.split(response.headers["Cache-Control"]):
            directive, value = dictitem(field)
            if directive == "no-cache":
                # no-cache 支持多个字段名称。
                cc[directive].add(value)
            else:
                cc[directive] = value
```
在这里，`defaultdict` 用于简化处理 `Cache-Control` 指令。

*   `cc = defaultdict(set)` 创建了一个字典，它会自动为新键初始化一个空集合。当访问一个不存在的键时，而不是引发 `KeyError`，它会为该键创建一个新的空集合。
*   对于“no-cache”指令，它允许多个值轻松添加到集合中。它消除了首先检查键是否存在的需求。

以下是从 *homeassistant* 中摘录的代码，其中使用 `defaultdict` 来高效跟踪和累积不同集成设置的耗时：
```
# 文件：homeassistant/bootstrap.py
class _WatchPendingSetups:
    """定期记录和调度待处理的设置。"""
    def _async_watch(self) -> None:
        """定期记录待处理的设置。"""
        now = monotonic()
        self._duration_count += SLOW_STARTUP_CHECK_INTERVAL
        remaining_with_setup_started: defaultdict[str, float] = defaultdict(float)
        for integration_group, start_time in self._setup_started.items():
            domain, _ = integration_group
            remaining_with_setup_started[domain] += now - start_time
        if remaining_with_setup_started:
            _LOGGER.debug("Integration remaining: %s", remaining_with_setup_started)
        elif waiting_tasks := self._hass._active_tasks:  # noqa: SLF001
            _LOGGER.debug("Waiting on tasks: %s", waiting_tasks)
        self._async_dispatch(remaining_with_setup_started)
    ...
```
在这段代码中

*   `remaining_with_setup_started = defaultdict(float)` 创建了一个字典，它会自动为新键初始化 `0.0`（因为 `float()` 的调用返回 `0.0`）。
*   `remaining_with_setup_started[domain] += now - start_time` 将经过的时间添加到每个域的总时间中，而无需首先检查该域是否存在于字典中。

## collections.OrderedDict

`OrderedDict` 字典子类会记住键插入的顺序。它结合了字典的功能和保持键顺序的能力。它还包含一个专门的方法 `move_to_end`，可以将键移动到字典的左侧或右侧。

请注意，从 `Python 3.7` 开始，内置的 `dict` 类型默认会保留插入顺序。`collections.OrderedDict` 最初是在 `Python 2.7` 和 `3.1` 中引入的，用于提供一个“记住键插入顺序的字典”，而当时的常规 `dict` 并不保证这一点。在现代 `Python` 中，`OrderedDict` 与常规 `dict` 的主要区别在于，`OrderedDict` 允许我们使用 `.move_to_end()` 显式地重新排序键，而 `dict` 则不能。

以下是从 *godot* 中摘录的代码示例，展示了 `OrderedDict` 的用法：
```
# 文件：godot/SConstruct
modules_enabled = OrderedDict()
env.module_dependencies = {}
env.module_icons_paths = []
env.doc_class_path = platform_doc_class_path
for name, path in modules_detected.items():
    sys.path.insert(0, path)
    env.current_module = name
    import config
    if config.can_build(env, env["platform"]):
        # 如果缺少必需的依赖项，则禁用它。
        if not env.module_check_dependencies(name):
            continue
        ...
        modules_enabled[name] = path
    sys.path.remove(path)
    sys.modules.pop("config")
env.module_list = modules_enabled
...
def sort_module_list(env):
    deps = {
        k: v[0] + list(filter(lambda x: x in env.module_list, v[1]))
        for k, v in env.module_dependencies.items()
    }
    frontier = list(env.module_list.keys())
    explored = []
    while len(frontier):
        cur = frontier.pop()
        deps_list = deps[cur] if cur in deps else []
        if len(deps_list) and any([d not in explored for d in deps_list]):
            # 将在探索其依赖项之后探索。
            frontier.insert(0, cur)
            continue
        explored.append(cur)
    for k in explored:
        env.module_list.move_to_end(k)
```
在这段代码中，`OrderedDict` 用于管理启用模块的列表，同时保持它们的顺序。以下是具体步骤：

1.  `modules_enabled = OrderedDict()` 创建了一个空的 `OrderedDict`，用于存储启用模块。
2.  当模块被处理并启用时，它们按检测和验证的顺序添加到 `modules_enabled` 中。
3.  `modules_enabled` 中的每个条目都使用模块名称作为键，其路径作为值。`OrderedDict` 保持这些条目插入的顺序。
4.  在 `sort_module_list` 函数中，调用 `move_to_end` 方法（`env.module_list.move_to_end(k)`）根据依赖项重新排序模块。
5.  `OrderedDict` 允许一致的迭代顺序，这对于按特定顺序处理模块非常重要。字典的有序性质对于依赖项排序算法至关重要，确保模块按正确顺序处理。

## collections.Counter

`Counter` 是一个用于计数可哈希对象的字典子类。它是一个集合，其中元素存储为字典键，其计数存储为字典值。

以下是从 `Hugging Face transformers` 库中的代码片段，展示了 `Counter` 的用法：
```
# 文件：transformers/scripts/check_tokenizers.py
from collections import Counter
def check_details(line, spm_ids, tok_ids, slow, fast):
    # 编码可以相同，结果 AAA -> A + AA vs AA + A
    # 我们可以检查我们是否使用了相同数量的标记。
    for i, (spm_id, tok_id) in enumerate(zip(spm_ids, tok_ids)):
        if spm_id != tok_id:
            break
    first = i
    for i, (spm_id, tok_id) in enumerate(zip(reversed(spm_ids), reversed(tok_ids))):
        if spm_id != tok_id:
            break
    last = len(spm_ids) - i
    ...
    if last - first > 5:
        # 我们可能有两个单独的问题，尝试将分离的标记分成更小的问题
        spms = Counter(spm_ids[first:last])
        toks = Counter(tok_ids[first:last])
        removable_tokens = {spm_ for (spm_, si) in spms.items() if toks.get(spm_, 0) == si}
        min_width = 3
        ...
```
在这段代码中，`Counter` 用于高效地比较两种不同标记化结果中标记的频率：

*   `spms = Counter(spm_ids[first:last])` 和 `toks = Counter(tok_ids[first:last])` 为不匹配部分的标记创建频率字典。
*   这些 `Counter` 用于识别在两种标记化中出现相同频率的标记：
    ```
    removable_tokens = {spm_ for (spm_, si) in spms.items() if toks.get(spm_, 0) == si}
    ```
    在这里使用 `Counter` 对象简化了计数和比较标记频率的过程，使得识别两种标记化中共同的标记或仅在一个中出现的标记变得容易。

以下是从同一库 *transformers* 中的 `Counter` 对象的另一个用法示例：
```
# 文件：transformers/utils/get_ci_error_statistics.py
from collections import Counter
def reduce_by_error(logs, error_filter=None):
    """计数每个错误"""
    counter = Counter()
    counter.update([x[1] for x in logs])
    counts = counter.most_common()
    r = {}
    for error, count in counts:
        if error_filter is None or error not in error_filter:
            r[error] = {
                "count": count,
                "failed_tests": [(x[2], x[0]) for x in logs if x[1] == error],
            }
    r = dict(sorted(r.items(), key=lambda item: item[1]["count"], reverse=True))
    return r
```
在这段代码中，创建了一个空的 `Counter` 对象来存储错误频率。

*   语句 `counter.update([x[1] for x in logs])` 计算每种错误类型的出现次数。它假设每个日志条目中的 `x[1]` 包含错误类型。
*   语句 `counts = counter.most_common()` 返回一个按计数降序排序的 (错误，计数) 元组列表。
*   然后代码遍历这些计数以创建一个详细的错误字典，包括它们的计数和相关的失败测试。

## collections.ChainMap

`ChainMap` 是一个类，它提供了将多个映射链接在一起以创建单个可更新视图的能力。映射存储在一个列表中，查找按顺序遍历它们。它与正常字典的并集不同，因为 `ChainMap` 是一个动态视图，而并集创建一个静态的新字典。

以下是从 *streamlit* 中的代码片段，展示了 `ChainMap` 的用法：
```
# 文件：lib/streamlit/connections/sql_connection.py
from collections import ChainMap
class SQLConnection(BaseConnection["Engine"]):
    """使用 SQLAlchemy Engine 连接到 SQL 数据库。使用 ``st.connection("", type="sql")`` 初始化"""
    def _connect(self, autocommit: bool = False, **kwargs) -> Engine:
        import sqlalchemy
        kwargs = deepcopy(kwargs)
        conn_param_kwargs = extract_from_dict(_ALL_CONNECTION_PARAMS, kwargs)
        conn_params = ChainMap(conn_param_kwargs, self._secrets.to_dict())  # (1)
        if not len(conn_params):
            raise StreamlitAPIException(
                "缺少 SQL 数据库连接配置。 "
                "你是否忘记了在 `secrets.toml` 中设置此配置或作为 `st.connection` 的参数？"
            )
        if "url" in conn_params:
            url = sqlalchemy.engine.make_url(conn_params["url"])
        else:
            for p in _REQUIRED_CONNECTION_PARAMS:
                if p not in conn_params:
                    raise StreamlitAPIException(f"缺少 SQL 数据库连接参数：{p}")
            drivername = conn_params["dialect"] + (
                f"+{conn_params['driver']}" if "driver" in conn_params else ""
            )
            url = sqlalchemy.engine.URL.create(
                drivername=drivername,
                username=conn_params["username"],
                password=conn_params.get("password"),
                host=conn_params["host"],
                port=int(conn_params["port"]) if "port" in conn_params else None,
                database=conn_params.get("database"),
                query=conn_params["query"] if "query" in conn_params else None,
            )
        create_engine_kwargs = ChainMap(
            kwargs, self._secrets.get("create_engine_kwargs", {})
        )  # (2)
        eng = sqlalchemy.create_engine(url, **create_engine_kwargs)
        ...
```
在这段代码中，`ChainMap` 被两次使用来以特定的优先级顺序组合多个字典：

1.  *在注释标记的行* `(1)`：
    `conn_params = ChainMap(conn_param_kwargs, self._secrets.to_dict())` 创建了一个优先考虑 `conn_param_kwargs` 的视图。它允许首先在显式提供的 `kwargs` 中查找连接参数，然后在未找到时回退到 `secrets`。
2.  *在标记为* `(2)` 的行：
    `create_engine_kwargs = ChainMap(kwargs, self._secrets.get("create_engine_kwargs", {}))` 将额外的 `kwargs` 与特定于引擎的秘密结合起来，优先考虑显式提供的 `kwargs`。

## 自定义字典类

在本节中，我们将探讨创建自定义字典或类似字典类的方法。

## 从内置的`dict`

直接从 Python 的内置`dict`类继承是构建自定义字典类的最简单方法。它提供了所有标准字典功能，允许我们根据需要覆盖或扩展特定方法。这种方法适用于对字典行为进行微小修改。

以下是从 Django 中的代码片段，`CountsDict`继承自内置的`dict`类：

```python
# 文件：django/utils/html.py
class CountsDict(dict):
    def __init__(self, *args, word, **kwargs):
        super().__init__(*args, **kwargs)
        self.word = word

    def __missing__(self, key):
        self[key] = self.word.count(key)
        return self[key]
```

通过继承自`dict`，`CountsDict`自动获得所有标准字典功能。

*   `__init__`方法被覆盖以接受一个额外的“word”参数，该参数被存储为实例属性。
*   关键定制，在这种情况下，是在`__missing__`双下划线中完成的，当字典中找不到键时调用它。在这里，它用于自动计算并存储单词中字符的计数。
*   字典在键被访问时填充计数。

## 从可变映射

为了获得更多的控制和灵活性，我们可以通过从`collections.abc.MutableMapping`继承来创建一个自定义字典类。从这个抽象基类继承需要实现所有抽象方法（`__getitem__`、`__setitem__`、`__delitem__`、`__iter__`和`__len__`）。这种方法提供了更多对底层数据结构和行为的灵活性和控制，但需要更多的实现工作。

从`typing.MutableMapping`继承与从内置的`collections.abc.MutableMapping`继承是等价的。从类型模块版本继承将提供更好的类型提示和静态类型检查支持。

以下是从*protobuf*的片段，展示了通过从`MutableMapping`继承创建的类似字典的自定义映射类：

```python
# 文件：python/google/protobuf/internal/containers.py
from typing import MutableMapping, TypeVar

_K = TypeVar('_K')
_V = TypeVar('_V')

class ScalarMap(MutableMapping[_K, _V]):
    """一个简单的、类型检查的、类似字典的容器，用于存储重复的标量。"""

    # 禁止对其他属性的赋值。
    __slots__ = [
        "_key_checker",
        "_value_checker",
        "_values",
        "_message_listener",
        "_entry_descriptor",
    ]

    def __init__(
        self,
        message_listener: Any,
        key_checker: Any,
        value_checker: Any,
        entry_descriptor: Any,
    ) -> None:
        """
        参数：
        message_listener：一个 MessageListener 实现。
            当 ScalarMap 被修改时，它将调用此对象的 Modified() 方法。
        key_checker：一个 type_checkers.ValueChecker 实例，用于在此容器中插入键时运行。
        value_checker：一个 type_checkers.ValueChecker 实例，用于在此容器中插入值时运行。
        entry_descriptor：映射条目的 MessageDescriptor：键和值。
        """
        self._message_listener = message_listener
        self._key_checker = key_checker
        self._value_checker = value_checker
        self._entry_descriptor = entry_descriptor
        self._values = {}

    def __getitem__(self, key: _K) -> _V:
        try:
            return self._values[key]
        except KeyError:
            key = self._key_checker.CheckValue(key)
            val = self._value_checker.DefaultValue()
            self._values[key] = val
            return val

    def __contains__(self, item: _K) -> bool:
        # 我们检查键的类型以匹配 API 的强类型风格。
        # 这也使得匹配 C++ 实现的行为更容易。
        self._key_checker.CheckValue(item)
        return item in self._values

    @overload
    def get(self, key: _K) -> Optional[_V]:
        ...

    @overload
    def get(self, key: _K, default: _T) -> Union[_V, _T]:
        ...

    # 我们需要显式地覆盖此方法，因为我们的 defaultdict-like 行为
    # 将使默认实现（来自我们的基类）始终插入键。
    def get(self, key, default=None):
        if key in self:
            return self[key]
        else:
            return default

    def __setitem__(self, key: _K, value: _V) -> _T:
        checked_key = self._key_checker.CheckValue(key)
        checked_value = self._value_checker.CheckValue(value)
        self._values[checked_key] = checked_value
        self._message_listener.Modified()

    def __delitem__(self, key: _K) -> None:
        del self._values[key]
        self._message_listener.Modified()

    def MergeFrom(self, other: "ScalarMap[_K, _V]") -> None:
        self._values.update(other._values)
        self._message_listener.Modified()

    # 这是在抽象基类中定义的，但我们可以做得更便宜。
    def clear(self) -> None:
        self._values.clear()
        self._message_listener.Modified()
    ...
```

在这里，实现了所需的抽象方法，以及`get()`、`clear()`等自定义实现。使用`MutableMapping`作为基类允许自定义底层数据结构（在这种情况下是`_values`属性）。此外，`ScalarMap`在这里被定义为槽类，以提高效率。

## 从`UserDict`

`collections.UserDict`类提供了一个围绕内置字典的包装器，使得创建自定义字典类更加容易。通过从`UserDict`继承，我们可以避免直接从`dict`继承，而是使用内部字典属性（`data`）。这种方法简化了扩展字典行为的过程，允许轻松自定义特定行为，同时保持大多数标准字典功能。

以下是从 Apache Spark 的片段，展示了通过从`UserDict`继承定义的自定义字典类：

```python
# 文件：spark/python/pyspark/sql/datasource.py
from collections import UserDict

class CaseInsensitiveDict(UserDict):
    """
    一个不区分大小写的字符串键到值的映射。
    这用于 Python 数据源选项，以确保一致的不区分大小写。
    """
    def __init__(self, *args: Any, **kwargs: Any) -> None:
        super().__init__(*args, **kwargs)
        self.update(*args, **kwargs)

    def __setitem__(self, key: str, value: Any) -> None:
        super().__setitem__(key.lower(), value)

    def __getitem__(self, key: str) -> Any:
        return super().__getitem__(key.lower())

    def __delitem__(self, key: str) -> None:
        super().__delitem__(key.lower())

    def __contains__(self, key: object) -> bool:
        if isinstance(key, str):
            return super().__contains__(key.lower())
        return False

    def update(self, *args: Any, **kwargs: Any) -> None:
        for k, v in dict(*args, **kwargs).items():
            self[k] = v

    def copy(self) -> "CaseInsensitiveDict":
        return type(self)(self)
```

在这段代码中，`CaseInsensitiveDict`通过从`collections.UserDict`继承来创建一个具有不区分大小写键处理的自定义字典类。该类覆盖了键字典方法以实现不区分大小写的功能。所有键在执行操作之前都首先转换为小写。

## 自定义集合类：可变集合

从`MutableSet`派生的自定义集合类允许我们创建具有定制行为的专用集合对象。`collections.abc.MutableSet`抽象基类为在 Python 中实现自定义集合类型提供了一个基础。实现类必须定义`__contains__`、`__iter__`、`__len__`、`add`和`discard`抽象方法。

以下是从*sympy*的片段，展示了通过从`MutableSet`继承定义的自定义`OrderedSet`：

```python
# 文件：sympy/core/containers.py
from collections.abc import MutableSet

class OrderedSet(MutableSet):
    def __init__(self, iterable=None):
        if iterable:
            self.map = OrderedDict((item, None) for item in iterable)
        else:
            self.map = OrderedDict()

    def __len__(self):
        return len(self.map)

    def __contains__(self, key):
        return key in self.map

    def add(self, key):
        self.map[key] = None

    def discard(self, key):
        self.map.pop(key)

    def pop(self, last=True):
        return self.map.popitem(last=last)[0]

    def __iter__(self):
        yield from self.map.keys()

    def __repr__(self):
        if not self.map:
            return "%s()" % (self.__class__.__name__,)
        return "%s(%r)" % (self.__class__.__name__, list(self.map.keys()))

    def intersection(self, other):
        return self.__class__([val for val in self if val in other])

    def difference(self, other):
        return self.__class__([val for val in self if val not in other])

    def update(self, iterable):
        for val in iterable:
            self.add(val)
```

`OrderedSet`对象通过使用`OrderedDict`作为底层数据结构（`.map`属性）来维护插入顺序，这不是 Python 内置集合的特性。从`MutableSet`继承确保`OrderedSet`的行为类似于标准的 Python 集合，使其与期望集合对象代码兼容。

## 类型化集合和字典

Python 的`typing`模块提供了一种指定字典和集合中元素类型的方法，这有助于提高代码的可读性和类型检查。

### 输入字典

为了指定字典中键和值的类型，我们可以使用带有下标符号的内置`dict`类型。`[]`内的第一个成员表示键类型，第二个表示值类型。类型模块还有一个名为“Dict”的类，可以用来注释字典，但自 Python 3.9 以来已被弃用。

*示例*:

```python
# 字典，键为字符串，值为整数
scores: dict[str, int] = {"Alice": 95, "Bob": 87}

# 字典，键和值可以是任何类型
mixed_dict: dict[Any, Any] = {1: "one", "two": 2, (3, 4): [5, 6]}
```

我们还可以使用更复杂的数据类型，例如具有元组键或嵌套字典的字典：

```python
nested_dict: dict[str, dict[str, int]] = {
    "Alice": {"math": 95, "science": 92},
    "Bob": {"math": 87, "science": 89},
}

# 一个具有元组键和字符串值的字典
coordinates: dict[tuple[int, int], str] = {
    (0, 0): "Origin",
    (1, 2): "Point A",
    (3, 4): "Point B",
}
```

### 输入集合

为了指定集合中元素的类型，我们可以使用内置的`set`并使用下标符号指定集合元素类型。

*示例*:

```python
# 整数集合
int_set: set[int] = {1, 2, 3, 4, 5}

# 字符串集合
str_set: set[str] = {"apple", "banana", "cherry"}
```

元组集合可以注释为

```python
points: set[tuple[int, int]] = {(0, 0), (1, 2), (3, 4)}
```

# 输入 TypedDict

`typing.TypedDict`，自 Python 3.8 以来引入，是一个特殊的类型提示类，允许我们定义具有一组固定键的字典，每个键都与一个特定的值类型相关联。它是类型模块的一部分，提供了一种在 Python 中创建更严格类型字典的方法。在需要处理具有预定结构的字典的情况下非常有用，例如配置对象、API 响应或数据传输对象。

下面的代码片段使用其构造函数定义了一个名为 `Record` 的 `TypedDict`：

```python
from typing import TypedDict
from datetime import timedelta
Record = TypedDict("Record", {"count": int, "total": timedelta})
timer: dict[str, Record] = {}
def add_record(
timer: dict[str, Record], key: str, count: int, total: timedelta
) -> None:
timer[key] = {"count": count, "total": total}
def get_record(timer: dict[str, Record], key: str) -> Record:
return timer[key]

# 添加记录
add_record(timer, "task1", 5, timedelta(hours=2))
add_record(timer, "task2", 3, timedelta(hours=1, minutes=30))

# 获取并打印记录
record1 = get_record(timer, "task1")
record2 = get_record(timer, "task2")
```

在这段代码中：

*   `timer: dict[str, Record] = {}` 初始化了一个空的字典 `timer`，其中键是字符串，值是 `Record` 类型。
*   代码片段通过了静态类型检查。
*   当在 `timer` 字典中引入新键时，类型检查将失败。
*   例如：
    ```python
    timer[key] = {"count": count, "total": total}
    ```
    如果添加了新的键以及“count”和“total”，但没有更新 `Record` `TypedDict`，静态类型检查器将将其标记为错误。

`TypedDicts` 也可以使用继承来定义。`Record` `TypedDict` 也可以如下使用继承来定义：

```python
from typing import TypedDict
from datetime import timedelta
class Record(TypedDict):
count: int
total: timedelta
```

下面的代码来自 `homeassistant`，展示了 `TypedDicts` 的用法：

```python
# 文件：homeassistant/core.py
from typing import TypedDict, NotRequired, Any
from .const import (
COMPRESSED_STATE_ATTRIBUTES,
COMPRESSED_STATE_CONTEXT,
COMPRESSED_STATE_LAST_CHANGED,
COMPRESSED_STATE_LAST_UPDATED,
COMPRESSED_STATE_STATE
)
class CompressedState(TypedDict):
"""状态压缩字典。"""
s: str  # COMPRESSED_STATE_STATE
a: ReadOnlyDict[str, Any]  # COMPRESSED_STATE_ATTRIBUTES
c: str | dict[str, Any]  # COMPRESSED_STATE_CONTEXT
lc: float  # COMPRESSED_STATE_LAST_CHANGED
lu: NotRequired[float]  # COMPRESSED_STATE_LAST_UPDATED
class State:
"""表示状态机中状态的对象。"""
...
@cached_property
def as_compressed_state(self) -> CompressedState:
"""为添加构建状态压缩字典。
如果 lu (last_updated) 与 (lc) last_changed 匹配，则省略 lu (last_updated)。
如果上下文只包含一个 id，则将 c (context) 作为字符串发送。
"""
state_context = self.context
if state_context.parent_id is None and state_context.user_id is None:
context: dict[str, Any] | str = state_context.id
else:
# _as_dict 是标记为受保护的
# 以避免此模块外部的调用者
# 错误地误用它。
context = state_context._as_dict  # noqa: SLF001
compressed_state: CompressedState = {
COMPRESSED_STATE_STATE: self.state,
COMPRESSED_STATE_ATTRIBUTES: self.attributes,
COMPRESSED_STATE_CONTEXT: context,
COMPRESSED_STATE_LAST_CHANGED: self.last_changed_timestamp,
}
if self.last_changed != self.last_updated:
compressed_state[
COMPRESSED_STATE_LAST_UPDATED
] = self.last_updated_timestamp
return compressed_state
```

在这段代码中，`TypedDict` 用于定义一个名为 `CompressedState` 的结构化字典类型。

*   `TypedDict` 中的每个键都与一个特定的类型相关联：
    *   “s” (state) 是一个字符串。
    *   “a” (attributes) 是一个字符串键到 `Any` 值的只读字典。
    *   “c” (context) 可以是一个字符串或一个字典。
    *   “lc” (last changed) 是一个浮点数。
    *   “lu” (last updated) 是一个可选的浮点数。
*   “lu” 字段被标记为 `NotRequired`，表示它可以从字典中省略。
*   这种 `TypedDict` 的定义允许静态类型检查器验证 `CompressedState` 字典在代码中的正确使用。
*   在 `as_compressed_state` 方法中，`CompressedState` 被用作返回类型注释，确保该方法返回一个符合定义结构的字典。

在当前上下文中使用 `TypedDict` 为压缩状态字典的结构提供了一个清晰、可强制执行的约定。它提高了代码的可读性，通过静态类型检查帮助早期捕获错误，并改善了开发者的体验。

# 结论

在本章中，我们探讨了 Python 中字典和集合的强大且多功能的数据结构。我们涵盖了广泛的主题，包括：

1.  字典和集合的基本操作和方法
2.  高级操作，如字典合并、视图对象和集合操作
3.  可哈希性的概念及其在这些数据结构中的重要性
4.  创建自定义字典和集合类
5.  `frozenset`、`defaultdict` 和 `OrderedDict` 等字典和集合变体
6.  为提高代码清晰度和可靠性而类型化 `dict` 和 `set` 对象

在编写代码时，我们应该根据数据存储、检索和修改需求选择最合适的数据结构。

当需求是以下情况时，我们应该使用字典：

*   **键值对**：我们需要将唯一的键与特定的值关联起来。
    *   示例：存储用户信息，其中用户 ID 是键，用户详细信息是值。
*   **通过键快速查找**：我们需要根据唯一的键快速检索值。
    *   示例：通过用户名查找用户的电子邮件地址。
*   **动态数据**：我们需要经常添加、更新或删除键值对。
    *   示例：管理最近访问的数据缓存。
*   **复杂数据结构**：我们需要存储更复杂的数据结构，例如嵌套字典。
    *   示例：存储应用程序的配置设置。

当需求是以下情况时，我们应该使用集合：

*   **唯一性**：我们需要存储唯一元素并自动处理重复项。
    *   示例：存储一组唯一的电子邮件地址。
*   **成员测试**：我们需要经常检查元素是否存在于集合中。
    *   示例：检查产品是否在用户的愿望清单中。
*   **集合操作**：我们需要执行数学集合操作，如并集、交集和差集。
    *   示例：找出两个购物车中的共同项目。
*   **无序集合**：元素的顺序不重要。
    *   示例：存储一组唯一的标签。