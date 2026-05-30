# 递归终止

```python
if (remaining_value < 1):
    return False
```

第 3 章 递归

```python
last_digit = remaining_value % 10
new_current = current_value * 10 + last_digit
new_remaining = remaining_value // 10
print("last_digit: %d, new_current: %d, new_remaining: %d" %
      (last_digit, new_current, new_remaining))
return __is_number_palindrome_rec_helper(original_number, new_current, new_remaining)
```

对于数值 121 的调用过程可以说明如下：

`__is_number_palindrome_rec_helper(121, 0, 121) =>`
last_digit: 1, new_current: 1, new_remaining: 12

`__is_number_palindrome_rec_helper(121, 1, 12) =>`
last_digit: 2, new_current: 12, new_remaining: 1

`__is_number_palindrome_rec_helper(121, 12, 1) =>`
last_digit: 1, new_current: 121, new_remaining: 0

`__is_number_palindrome_rec_helper(121, 121, 0)`
True

当然，了解整个流程如何处理非回文数（例如 123）也很有趣：

`__is_number_palindrome_rec_helper(123, 0, 123) =>`
last_digit: 3, new_current: 3, new_remaining: 12

`__is_number_palindrome_rec_helper(123, 3, 12) =>`
last_digit: 2, new_current: 32, new_remaining: 1

`__is_number_palindrome_rec_helper(123, 32, 1) =>`
last_digit: 1, new_current: 321, new_remaining: 0

`__is_number_palindrome_rec_helper(123, 321, 0)`
False

第 3 章 递归

## 验证

为了测试，请使用以下输入，它们展示了正确的运行结果：

```python
@pytest.mark.parametrize("number, expected",
                         [(7, True), (13, False), (171, True),
                          (47742, False), (123321, True),
                          (1234554321, True)])
def test_is_number_palindrome(number, expected):
    assert is_number_palindrome(number) == expected
```

## 3.3.11 解法 11：排列（★★★✩✩）

计算以字符串形式给出的字母序列的所有排列；即这些字母的所有可能组合。在函数 `calc_permutations(text)` 中实现此计算。同时考虑重复字母的情况，但不要使用 `itertools` 模块中的标准 Python 功能。

### 示例

| 输入 | 结果 |
| :--- | :--- |
| "a" | "a" |
| "aa" | "aa" |
| "aB" | "aB", "Ba" |
| "aBC" | "aBC", "BaC", "aCB", "CaB", "CBa", "BCa" |
| "aaC" | "aaC", "aCa", "Caa" |

### 算法

计算给定字符串所有排列的最佳方法是查看递归定义，然后实现它：

第 3 章 递归

你会认识到，对于单个字符，其排列就是该字符本身。对于多个字符，排列的计算方法是：先找出不含该字符的剩余字符串的排列，然后再将它们与这个字符适当地组合起来——稍后会详细说明。原始问题从长度为 *n* 的字符串简化为 *n* 个长度为 *n −* 1 的字符串问题。因此，对于字符串 ABC，你可以得到如图 3-4 所示的解。

```
perm(A B C)
A+perm(B C)
B+perm(A C)
C+perm(A B)
B+perm(C) C+perm(B) A+perm(C) C+perm(A) A+perm(B) B+perm(A)
A B C
A C B
B A C
B C A
C A B
C B A
```

***图 3-4.** 计算 ABC 的排列*

有了这个认识，实现起来会容易得多，你可以将以下步骤转换为 Python 代码。

• 选择并提取第 i 个字符。

• 构建剩余字符串并计算其排列。

• 将结果重新组合在一起。

实现如下：

```python
def calc_permutations(text):
```