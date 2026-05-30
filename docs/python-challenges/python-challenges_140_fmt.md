# 奇数长度无法构成格式良好的括号

```python
if len(braces_input) % 2 != 0:
    return CheckResult.ODD_LENGTH

opening_parentheses = Stack()

for current_char in braces_input:
    if is_opening_parenthesis(current_char):
        opening_parentheses.push(current_char)
    elif is_closing_parenthesis(current_char):
        if opening_parentheses.is_empty():
            return CheckResult.CLOSING_BEFORE_OPENING
        last_opening_parens = opening_parentheses.pop()
        if not is_matching_parenthesis_pair(last_opening_parens, current_char):
            return CheckResult.MISMATCHING_PARENTHESIS
    else:
        return CheckResult.INVALID_CHAR

if opening_parentheses.is_empty():
    return CheckResult.OK

return CheckResult.REMAINING_OPENING
```

## 验证

使用枚举不仅提高了应用程序源代码的可读性，还增加了单元测试的清晰度和简洁性。像往常一样，使用入门示例中的值来查看你刚刚实现的功能的实际效果：

```python
@pytest.mark.parametrize("values",
                         [("()"), ("()[]{}"), ("[((()[]{}))]")])
def test_check_parentheses_v2(values):
    result = check_parentheses_v2(values)
    assert result == CheckResult.OK

@pytest.mark.parametrize("values, expected",
                         [("(()", CheckResult.ODD_LENGTH),
                          ("((})", CheckResult.MISMATCHING_PARENTHESIS),
                          ("(()}", CheckResult.MISMATCHING_PARENTHESIS),
                          (")()(", CheckResult.CLOSING_BEFORE_OPENING),
                          ("()((", CheckResult.REMAINING_OPENING),
                          ("()A(", CheckResult.INVALID_CHAR)])
def test_check_parentheses_v2_errors(values, expected):
    result = check_parentheses_v2(values)
    assert result == expected
```

# 第 5 章 基本数据结构：列表、集合和字典

## 5.3.8 解法 8：杨辉三角（★★★✩✩）

编写函数 `pascal(n)`，该函数以嵌套列表的形式计算杨辉三角。如你所知，每一新行都由前一行生成。如果前一行包含两个以上元素，则将两个值相加，其和构成新行的值。在每种情况下，都会在开头和结尾附加一个 1。

### 示例

对于数值 5，期望的表示形式如下：

```
[1]
[1, 1]
[1, 2, 1]
[1, 3, 3, 1]
[1, 4, 6, 4, 1]
```

### 算法

各行的确定是递归完成的。对于第一行，生成一个包含值 1 的单元素列表。对于所有其他行，你通过调用辅助函数 `calc_line(previous_line)` 基于前一行计算值，然后将中间结果添加到总结果中。可能会有点令人困惑的是，调用是基于 1 的，但列表索引当然是基于 0 的。

```python
def pascal(n):
    result = []
    __pascal_helper(n, result)
    return result

def __pascal_helper(n, results):
    if n == 1:
```