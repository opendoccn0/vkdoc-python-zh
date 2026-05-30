# 结束当前序列，开始新序列

**如果** `len(当前子序列)` >= `len(最长子序列)`:

    `最长子序列` = `当前子序列`

    `当前子序列` = []

    `上一个值` = `当前值`

    `当前子序列.append(当前值)`

第 5 章 基本数据结构：列表、集合和字典 **等长子序列的处理过程** 在检查最长序列时，你可以使用 `>` 或 `>=` 进行比较。如果存在两个或更多长度相同的序列，使用 `>` 时，第一个序列会被作为结果；使用 `>=` 时，则总是取最后一个。

**替代优化算法** 有时创建临时数据结构可能不太理想，例如当子序列可能变得非常大时。在这种情况下，最好只确定各自的索引边界。作为最后一步，再提取出相应的部分。

```python
def find_longest_growing_sequence_optimized(values):
    # 如果 len(values) == 0:
    #     返回 values
    最长序列 = (0, 0)
    当前起始 = 0
    当前结束 = 0
    # 对于 当前结束 在 range(1, len(values)):
    #     # 边界变化
    #     如果 values[当前结束] < values[当前结束 - 1]:
    #         如果 当前结束 - 当前起始 > len(最长序列):
    #             最长序列 = (当前起始, 当前结束)
    #         当前起始 = 当前结束
    # 如果 当前结束 - 当前起始 > len(最长序列):
    #     最长序列 = (当前起始, 当前结束)
    # 返回 values[最长序列[0] : 最长序列[1]]
```

**验证**

使用引言中的值序列，将计算结果与你的预期进行比较：

```python
@pytest.mark.parametrize("values, expected",
[([7, 2, 7, 1, 2, 5, 7, 1], [1, 2, 5, 7]),
([7, 2, 7, 1, 2, 3, 8, 1, 2, 3, 4, 5],
[1, 2, 3, 4, 5]),
([1, 1, 2, 2, 2, 3, 3, 3, 3],
[1, 1, 2, 2, 2, 3, 3, 3, 3]),
([], [])])
def test_find_longest_growing_sequence(values, expected):
    result = find_longest_growing_sequence(values)
    assert result == expected
```

## 5.3.7 解决方案 7：格式良好的括号（★★✩✩✩）

编写函数 `check_parentheses(braces_input)`，检查括号序列是否在每种情况下都正确嵌套。该函数应接受任何圆括号、方括号和花括号，但不接受其他字符。

**示例**

| 输入 | 结果 | 注释 |
| :--- | :--- | :--- |
| `"(( ))"` | `true` | |
| `"({[ ]})"` | `true` | |
| `"((( ))"` | `False` | 括号数量为奇数 |
| `"((a)"` | `False` | 错误字符，非括号 |
| `"((])"` | `False` | 括号不匹配 |

**算法** 从前向后遍历字符串。如果当前字符是左括号（即 `(`、`[` 或 `{` 之一），将其存入栈中。如果是右括号，则尝试将其与最后一个左括号匹配。如果还没有左括号，或者括号类型不匹配，则返回 `False`。如果匹配，则读取下一个字符。

如果是左括号，则按前述步骤处理。如果是右括号，则从栈中取出顶部元素，并与刚读取的字符进行比较。检查括号类型是否匹配，即 `()`、`[]` 和 `{}`。让我们看一下输入 `(()]` 的流程：

| 输入 | 当前字符 | 栈 | 注释 |
| :--- | :--- | :--- | :--- |
| `(()]` | 开始 | | |
| `(()]` | `(` | `(` | 存储 |
| `(()]` | `(` | `((` | 存储 |
| `[()]` | `)` | `(` | 匹配 |
| `(()]` | `]` | `(` | 不匹配 |

该实现使用栈并执行上述检查和操作：

```python
def check_parentheses(braces_input):
    # 奇数长度不可能是格式良好的括号
    if len(braces_input) % 2 != 0:
        return False
    左括号栈 = Stack()
    for char in braces_input:
        if is_opening_parenthesis(char):
            左括号栈.push(char)
        elif is_closing_parenthesis(char):
            if 左括号栈.is_empty():
                # 在左括号之前出现右括号
                return False
            最后一个左括号 = 左括号栈.pop()
            if not is_matching_parenthesis_pair(最后一个左括号, char):
                # 括号类型不匹配
                return False
        else:
            # 无效字符
            return False
    return 左括号栈.is_empty()
```

第 5 章 基本数据结构：列表、集合和字典 再次建议提取辅助函数，例如 `is_opening_parenthesis()`，以便能够在更高的抽象层次上实现实际算法，从而使代码更清晰。最后，让我们仔细看看这三个辅助函数——对于右括号，这里有一个优雅的 Python 变体，使用 `in` 检查字符列表，而不是使用 `or` 和 `==` 逐个字符检查：

```python
def is_opening_parenthesis(ch):
    return ch == '(' or ch == '[' or ch == '{'

def is_closing_parenthesis(ch):
    return ch in [")", "]", "}"]

def is_matching_parenthesis_pair(opening, closing):
    return (opening == '(' and closing == ')') or \
           (opening == '[' and closing == ']') or \
           (opening == '{' and closing == '}')
```

检查括号对是否匹配也可以使用包含左右括号的元组列表来更优雅地编写：