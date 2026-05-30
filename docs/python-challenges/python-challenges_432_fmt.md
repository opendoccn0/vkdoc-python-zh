# 可调换至前面

`return "".join(char_values)`

## 验证

为了检查功能，你使用两个字符串，它们分别由字母 A 和 B 或 A、B 和 C 的混排序列组成：

```python
def test_partition2():
    assert partition2(list("ABAABBBAAABBBA")) == "AAAAAAABBBBBBB"

def test_partition3():
    assert partition3(list("ABACCBBCAACCBBA")) == "AAAAABBBBBCCCCC"
```

## 9.4.3 解法 3：二分查找（★★✩✩✩）

### 解法 3a：递归二分查找（★★✩✩✩）

编写递归函数 `binary_search(values, search_for)`，该函数在已排序列表中执行对目标值的搜索。

### 示例

**输入**

| 搜索值 | 结果 |
| :--- | :--- |
| `[1, 2, 3, 4, 5, 7, 8, 9]` 5 | `true` |
| `[1, 2, 3, 4, 5, 7, 8, 9]` 6 | `False` |

### 算法

将列表分成两半。确定中间的值，并判断需要在上半部分还是下半部分继续搜索。这可以根据给定的排序顺序轻松确定。

第 9 章 搜索与排序

*中间值* == *搜索值* ⇒ 找到，结束

*中间值* < *搜索值* ⇒ 在下半部分继续搜索 *中间值* > *搜索值* ⇒ 在上半部分继续搜索 Python 的实现严格遵循上述描述。和往常一样，要特别注意列表或数组的边界，避免犯粗心的错误。

```python
def binary_search(sorted_values, search_for):
    mid_pos = len(sorted_values) // 2
```