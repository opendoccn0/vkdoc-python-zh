# `print("Hello".rindex("x"))` # => ValueError: substring not found  

遗憾的是，列表并没有类似的方法。不过，你可以使用名为 `last_index_of()` 的函数轻松自行实现，该函数源自 Java，在我看来更易于理解。如果未找到元素，则返回值为 -1。

```python
def last_index_of(values, search_for):
    for pos in range(len(values) - 1, -1, -1):
        if values[pos] == search_for:
            return pos
    return -1

print(last_index_of([1, 2, 3, 2, 4, 2, 5, 2], 2)) # => 7
```

## 9.1.3 二分查找

一种暴力的搜索方式是遍历所有元素，直到找到目标元素或到达数据集末尾，如下所示：

```python
def find(values, search_for):
    for i, current_value in enumerate(values):
        if current_value == search_for:
            return i
    return -1
```

上述搜索方法也是如此。即使不直接可见，它们都会迭代地查看数据结构中的所有元素，直到找到目标。它们都导致线性运行时间。相比之下，有一种高效的搜索方法叫做***二分查找***，它提供对数级别的运行时间。但有一个前提条件：***二分查找要求数据已排序***。如果你必须先显式地对数据进行排序，那么相对于线性搜索的优势就几乎不存在了，尤其是在数据集较小的情况下。

然而，对于较大规模的数据，二分查找的对数运行时间明显优于线性搜索。这种低运行时间是通过算法在每一步将待处理部分对半分割，然后在合适的块中继续搜索来实现的。图 9-1 展示了基本原理过程，其中丢弃的部分以灰色标记。

```
binary_search(7)
= 搜索范围
2 3 5 7 11 13 步骤 1
2 3 5 7 11 13 步骤 2
2 3 5 7 11 13 步骤 3
返回: 3
2 3 5 7 11 13 步骤 4
```

***图 9-1.** 二分查找的示意图*

在图中，第一步中箭头指向元素之间——根据 `binary_search()` 的实现方式，如果元素数量为偶数，则使用紧邻中心左侧或右侧的元素进行比较。

## 9.2 排序入门

在本节中，我将介绍一些排序算法，这些算法是后续练习的基础。

### 9.2.1 插入排序

插入排序最好通过整理手中一副牌来理解。通常，你从左侧开始，然后拿起右侧的下一张牌，将其恰当地插入到已排序的左侧部分中，这通常会导致一些牌向右移动。

按照此过程，你可以跳过第一张牌（因为它自身已排序），并从第二张牌开始。让我们以数字序列 4, 2, 7, 9, 1 为例来看一下。为此，每个待排序的新元素都会被标记出来。左侧已排序的部分与右侧未排序的部分用 || 分隔。

```
4 || ➁ 7 9 1
2 4 || ➆ 9 1
2 4 7 || ➈ 1
2 4 7 9 || ➀
1 2 4 7 9
```

在示例中，你从值 2 开始。对于每个数字，你需要确定正确的插入位置。有两种方法可以实现，如下所述。

#### 确定插入位置

从当前位置开始，只要比较的值更大，就向左移动。或者，你也可以从头开始，只要比较的值更小，就向右移动一个位置。

```python
def find_insert_pos_from_current(values, current_pos):
    insert_pos = current_pos
    while insert_pos > 0 and values[insert_pos - 1] > values[current_pos]:
        insert_pos -= 1
    return insert_pos

def find_insert_pos_from_start(values, current_pos):
    insert_pos = 0
    while insert_pos < current_pos and values[insert_pos] < values[current_pos]:
        insert_pos += 1
    return insert_pos
```

#### 提示：稳定排序

当对相同值的元素进行排序时，保持它们在集合中的原始顺序被称为***稳定排序***。这通常是一种更可取的行为，因为它可以防止与元素关联的数据出现顺序错乱。

对于这个例子，`find_insert_pos_from_current()` 会产生稳定排序，但第二种方法不会。然而，如果你将 `<` 替换为 `<=`，那么得到的排序算法也会变得稳定：

```python
while insert_pos < current_pos and \
      values[insert_pos] <= values[current_pos]:
```

这是因为最新找到的相同值元素总是被放置在所有相同值元素之后。

#### 插入排序的实现

在为一个值确定了正确的插入位置后，所有值（直到当前考虑的值）都需要向右移动一个位置。最后，将该值插入到确定的位置。

```python
def insertion_sort(values):
    for current_pos in range(1, len(numbers)):
        current_val = numbers[current_pos]
        insert_pos = find_insert_pos_from_current(values, current_pos)
        move_right(values, current_pos, insert_pos)
        numbers[insert_pos] = current_val

def move_right(values, current_pos, insert_pos):
    move_pos = current_pos
    while move_pos > insert_pos:
        values[move_pos] = values[move_pos - 1]
        move_pos -= 1
```

这段代码展示了一个易于理解的实现，它侧重于可理解性而非速度。实际上，可以巧妙地将某些操作结合起来，从而避免多次运行。稍后，在练习 4 中，你将处理这个优化问题。

让我们在命令行中测试一下这个实现：

```python
>>> values = [ 4, 2, 7, 9, 1 ]
>>> insertion_sort(values)
>>> print(values)
[1, 2, 4, 7, 9]
```

### 9.2.2 选择排序

选择排序是另一种直观的排序方法。它有两种变体，一种基于最小值，另一种基于最大值。在最小值版本中，待排序的值从前向后遍历。在每一步中，从尚未排序的部分中确定最小值。通过将其与当前元素交换，将其向前移动。这导致已排序区域从前端增长，而剩余未排序部分缩小。对于基于最大值的版本，待排序的数据从后向前处理。相应的最大值被放置在末尾，因此已排序区域从后端增长。

为了更好地理解，让我们针对一小部分值重现这个过程。为此，相应的当前最小值或最大值会被特别标记。已排序部分与未排序部分用 || 分隔。你可以很容易地观察到已排序部分是如何增长的。

```
最小值 最大值
-> <-
|| 4 2 7 9 ➀ 4 2 7 ➈ 1 ||
1: 1 || ➁ 7 9 4 4 2 ➆ 1 || 9
2: 1 2 || 7 9 ➃ ➃ 2 1 || 7 9
3: 1 2 4 || 9 ➆ 1 ➁ || 4 7 9
4: 1 2 4 7 || 9 1 || 2 4 7 9
```

关于最小值的版本实现如下：

```python
def selection_sort_min(values):
    for i in range(len(values) - 1):
        min_idx = i
```