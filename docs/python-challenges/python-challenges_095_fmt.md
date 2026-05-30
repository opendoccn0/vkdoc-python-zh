# 递归下降

`candidates.update(__calc_permutations_mini_opt_helper(new_remaining, new_prefix))`

**返回** `candidates`

## 第 3 章 递归

让我对优化稍作评论。在我的 iMac（i7 4Ghz）上，调用 `calc_permutations("abcdefghij")` 方法大约需要 7 到 8 秒，而 `calc_permutations_mini_opt("abcdefghij")` 仅需约 4 到 5 秒即可完成——这是由于调用次数非常庞大，因此较小的优化也可能值得。

然而，如果在输入中增加一个字符，开销会急剧增长至约 111 秒，而优化版本则增至约 85 秒。

这种运行时间的增长当然是绝对不可取的。在阅读了第 7 章中更高级的递归技术后，你可能会想重新审视排列的计算，并尝试借助记忆化进行改进。不过，这将牺牲所需的内存。

### Python 捷径

有趣的是，Python 在 `itertools` 模块中提供了现成的功能。其结果略显笨拙，因为排列被表示为单个字符的序列。要得到你期望的结果表示形式，只需使用 `join()` 合并结果元组中的值即可。同样，其性能优于优化版本。使用“abcdefghij”调用大约需要 3 秒；增加一个字符后，大约需要 50 秒。

```python
import itertools

def calc_permutations_built_in(text):
    result_tuples = list(itertools.permutations(text))
    return {"".join(tuple) for tuple in result_tuples}
```

### 验证

使用以下输入进行测试，这些输入展示了正确的操作：

```python
def input_and_expected():
    return [("A", {"A"}),
            ("AA", {"AA"}),
            ("AB", {"AB", "BA"}),
            ("ABC", {"ABC", "BAC", "ACB", "CAB", "CBA", "BCA"}),
            ("AAC", {"AAC", "ACA", "CAA"})]
```

```python
@pytest.mark.parametrize("input, expected", input_and_expected())
def test_calc_permutations(input, expected):
    assert calc_permutations(input) == expected

@pytest.mark.parametrize("input, expected", input_and_expected())
def test_calc_permutations_mini_opt(input, expected):
    assert calc_permutations_mini_opt(input) == expected

@pytest.mark.parametrize("input, expected", input_and_expected())
def test_calc_permutations_built_in(input, expected):
    assert calc_permutations_built_in(input) == expected
```

## 3.3.12 解法 12：统计子串（★★✩✩✩）

编写函数 `count_substrings(text, value_to_find)`，统计给定子串出现的所有次数。其中，当找到一个模式时，它应被*消耗*掉，因此不能再用于后续匹配。如下表最后一个案例所示。

请自行实现整个功能，不要依赖标准的 `count()` 方法。

### 示例

| 输入 | 搜索词 | 结果 |
| :--- | :--- | :--- |
| “xhixhix” | “x” | “xhixhix” |
| “hi” | “mic” | “mic” |
| “haha” | “ho” | “xxxxyz” |
| “xx” | “xx” | |

### 算法

首先，检查源文本和搜索字符串的前几个字符是否匹配。如果匹配，则增加计数并继续搜索。

如果不匹配，则将源文本去掉第一个字符。如前所述，递归地继续该过程。终止条件是给定输入的长度小于搜索文本的长度。这表明不可能存在任何匹配。

```python
def count_substrings(text, value_to_find):
```