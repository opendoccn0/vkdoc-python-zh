# @decorate_with_memo_shorter

```python
def edit_distance(str1, str2):
    return __edit_distance_helper(str1.lower(), str2.lower(),
                                  len(str1) - 1, len(str2) - 1)
```

```python
@decorate_with_memo_shorter
def __edit_distance_helper(str1, str2, pos1, pos2):
    ....
```

## 第 7 章 高级递归

让我们回顾一下：通过带有辅助函数的结构完成了初始参数化。对于所有对 `edit_distance_helper()` 的调用，两个输入 `str1` 和 `str2` 保持不变。变化在于位置。因此，在手动实现中，字典中的键仅由位置组成。然而，通用变体无法区分这一点，因此使用由所有四个参数值组成的键。

### 7.4.3 解决方案 3：最长公共子序列

（★★★✩✩）

前面的练习是关于需要多少次修改才能将两个给定的字符串互相转换。另一个有趣的问题是找出两个字符串中按相同顺序出现的最长公共（但不一定连续）的字母序列。编写函数 `lcs(str1, str2)` 从后向前递归处理字符串。当存在两个长度相同的部分时，使用第二个。

**示例**

| 输入 1 | 输入 2 | 结果 |
| :--- | :--- | :--- |
| “aBCe” | “ZaCeF” | “aCe” |
| “aBCXY” | “XYaCB” | “aB” |
| “aBCMiXChXaeL” | “MiChaeL” | “MiChaeL” |
| “sunday-Morning” | “saturday-night-party” | “suday-ig” |

**算法** 你从后向前移动。如果字符匹配，则将该字符包含在结果中。如果字符不同，则需要递归地对缩短一个字符后的字符串重复检查。

```python
def lcs(str1, str2):
    return __lcs_helper(str1, str2, len(str1) - 1, len(str2) - 1)
```

```python
def __lcs_helper(str1, str2, pos1, pos2):
```