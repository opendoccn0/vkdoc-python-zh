# 使用元组表示法的替代变体

`def` `is_matching_parenthesis_pair(opening, closing):`

    `返回` `(opening, closing)` `在` `[('(', ')'), ('[', ']'), ('{', '}')]`

**验证**

使用引言中的值来观察你刚刚实现的功能：

```python
@pytest.mark.parametrize("values, expected",

[("()", True), ("()[]{}", True),

("[((()[]{}))]", True),

("(()", False), ("((})", False),

("(()}", False), (")()(", False),

("()((", False), ("()A(", False)])

def test_check_parentheses(values, expected):

    result = check_parentheses(values)

    assert result == expected
```

第 5 章 基本数据结构：列表、集合和字典 让我们再次审视检查的实现和返回值。代码中有多处注释说明为什么返回 `True` 或 `False`。使用合适的枚举作为返回值来表达这一点，会不会更直观？现在让我们在附加题中看看这一点。

**附加题**

扩展解决方案，使其能够清晰地分配错误原因。从以下枚举开始：

`从` `enum` `导入` `Enum`, `auto`

`类` `CheckResult(Enum):`

    `OK` = `auto()`

    `ODD_LENGTH` = `auto()`

    `CLOSING_BEFORE_OPENING` = `auto()`

    `MISMATCHING_PARENTHESIS` = `auto()`

    `INVALID_CHAR` = `auto()`

    `REMAINING_OPENING` = `auto()`

通过使用枚举，可以更清晰地传达可能的错误原因。此外，你可以省略源代码中关于返回值的注释，因为枚举值已经充分描述了它们。

`def` `check_parentheses_v2(braces_input):`