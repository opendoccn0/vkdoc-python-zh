# print("POP: " + stack.pop())

这将产生以下输出：

PEEK: second

POP: second

POP: first

ISEMPTY: true

**5.3.3 解法 3：列表反转（**★★✩✩✩**）**

**解法 3a：列表反转（**★✩✩✩✩**）**

编写函数 `reverse(values)`，该函数返回原始列表元素的逆序——当然，不能调用列表的 `reverse()` 函数。

第 5 章 基本数据结构：列表、集合与字典 **示例**

**输入**

**结果**

[1, 2, 3, 4]

[4, 3, 2, 1]

[“a”, “BB”, “CCC”, “DDDD”]

[“DDDD”, “CCC”, “BB”, “a”]

**算法** 一个简单的解决方案是从后向前遍历列表，并将当前元素添加到一个结果列表中。这可以通过基于索引的方式实现，如下所示：

**def** reverse(values):

    result = []

    **for** i **in** range(len(values) - 1, -1, -1):

        result.**append(values[i])**

    **return** result

**Python 快捷方式** 使用列表推导式，整个代码可以写得更短、更简洁。第一个变体仍然基于上述实现，而第二个变体则依赖于使用 `reversed()` 的反向迭代器：

**def** reverse_with_comprehension(values):

    **return** [values[i] **for** i **in** range(len(values) - 1, -1, -1)]

**def** reverse_with_comprehension_nicer(values):

    **return** [value **for** value **in** reversed(values)]

将 `list()` 与 `reversed()` 结合使用甚至更短、更优雅：

**def** reverse_with_list_nicer(values):

    **return** list(reversed(values))

实际上，使用切片技术，整个操作可以简洁地写成如下形式，结果同样是一个包含原始内容逆序的新列表：

reversed = values[::-1]

第 5 章 基本数据结构：列表、集合与字典 **解法 3b：原地列表反转（**★★✩✩✩**）**

如果你想实现原地反转顺序，以便在处理非常大的数据集时达到内存最优，那么有什么不同？此时应该给出什么条件？

**算法** 基于索引访问，从开头和结尾向中间推进，交换元素：

**def** reverse_inplace(original):

    left = 0

    right = len(original) - 1

    # **从左侧和右侧运行，根据它们的位置交换元素**

    **while** left < right:

        left_elem = original[left]

        right_elem = original[right]

        # **交换**

        original[left] = right_elem

        original[right] = left_elem

        left += 1

        right -= 1

    **return** original

**Python 快捷方式** 请记住，在实际项目中，应使用标准功能 `reverse()`，它执行原地操作：

values.reverse()

**解法 3c：无高性能索引访问的列表反转（**★★✩✩✩**）**

现在假设没有高性能的随机索引访问可用。如果你想反转顺序，而任何基于位置的访问都需要 *O*( *n* ) 时间，因此整个反转过程需要 *O*( *n*² ) 时间，会发生什么？如何避免这种情况？

**提示** 使用栈。

第 5 章 基本数据结构：列表、集合与字典 **算法** 在没有高性能的基于索引的访问可用，但你仍需以 *O*( *n* ) 的时间复杂度反转顺序的情况下，栈就派上了用场——就像其他各种算法一样，包括这个。你从前向后遍历列表，每次将当前元素压入栈中。然后，你迭代地从栈中弹出顶部元素，并将其添加到一个结果列表中，直到栈为空。

**def** list_reverse_with_stack(values):

    # **从前向后遍历列表并填充栈**

    all_values = Stack()

    **for** element **in** values:

        all_values.push(element)

    # **清空栈并填充结果列表**

    result = []

    **while not** all_values.is_empty():

        result.append(all_values.pop())

    **return** result

**验证**

让我们用示例中的输入值进行实验，并调用你之前创建的函数——在配套项目中，所有变体当然都会被测试：

**def** list_reverse_inputs_and_expected():

    **return** [([1, 2, 3, 4], [4, 3, 2, 1]),

            (["A", "BB", "CCC", "DDDD"], ["DDDD", "CCC", "BB", "A"])]

@pytest.mark.parametrize("inputs, expected",

                         list_reverse_inputs_and_expected())

**def** test_reverse(inputs, expected):

    result = reverse(inputs)

    **assert** result == expected

@pytest.mark.parametrize("inputs, expected",

                         list_reverse_inputs_and_expected())

第 5 章 基本数据结构：列表、集合与字典 **def** test_reverse_inplace(inputs, expected):

    modifiable_inputs = list(inputs)

    reverse_inplace(modifiable_inputs)

    **assert** modifiable_inputs == expected

**5.3.4 解法 4：移除重复项（**★★✩✩✩**）**

你需要从一个列表中移除重复的条目。约束条件是必须保留原始顺序。编写函数 `remove_duplicates(values)`。

**示例**

**输入**

**结果**

[1, 1, 2, 3, 4, 1, 2, 3]

[1, 2, 3, 4]

[7, 5, 3, 5, 1]

[7, 5, 3, 1]

[1, 1, 1, 1]

[1]

**算法** 从前向后遍历列表，并逐步用一个集合来填充列表中包含的条目。对于列表中的每个元素，检查它是否已经包含在已找到条目的集合中。如果没有，则将其加入集合，并同时添加到结果中。否则，检查下一个元素。

**def** remove_duplicates(values):

    result = []

    already_found_numbers = set()

    **for** elem **in** values:

        **if** elem **not in** already_found_numbers:

            already_found_numbers.add(elem)

            result.append(elem)

    **return** result

第 5 章 基本数据结构：列表、集合与字典 **优化算法** 在实现过程中，你可能会想到通过将元素重新填充到一个集合中来简单地删除重复项。这可行，但可能会打乱元素的顺序。一种解决方法是使用字典。调用 `fromkeys()` 会基于传入的列表创建一个字典，并自动移除重复的键。

此外，自 Python 3.6 起，插入顺序得以保留。有了这个知识，实现移除重复项就变得轻而易举了。

list_with_duplicates = ["a", "b", "a", "c", "d", "c", "d"]

