# 存储的值是否与当前字符串匹配？

`assigned_value = placeholder_to_value_map[(pattern_char)]`

如果非 `assigned_value == value`:

返回 `False`

返回 `True`

在代码中，在实际检查之前，你仍然需要显式验证空输入的特殊情况，因为 `"".split(" ")` 会得到一个长度为 1 的列表。

## 验证

对于测试，请使用以下输入，它们展示了正确的功能：

```python
@pytest.mark.parametrize("pattern, input, expected",
                         [("x", "", False),
                          ("", "x", False)])
def test_matches_pattern_special_cases(pattern, input, expected):
    assert matches_pattern(pattern, input) == expected

@pytest.mark.parametrize("pattern, input, expected",
                         [("xyyx", "tim mike mike tim", True),
                          ("xyyx", "time mike tom tim", False),
                          ("xyxx", "tim mike mike tim", False),
                          ("xxxx", "tim tim tim tim", True)])
def test_matches_pattern(pattern, input, expected):
    assert matches_pattern(pattern, input) == expected
```

## 第 4 章 字符串

### 4.3.13 解法 13：网球计分（★★★✩✩）

编写函数 `tennis_score(score, player1_name, player2_name)`，该函数根据两位选手 PL1 和 PL2 的文本比分，以熟悉的风格播报比分，例如“Fifteen Love”、“Deuce”或“Advantage Player X”。比分以 `<PL1 points>:<PL2 points>` 的格式给出。

以下计数规则适用于网球比赛中的一局：

• 当一名选手达到四分或更多分，并且至少领先两分时，该局获胜（Game `<PlayerX>`）。

• 零分到三分分别命名为 Love、Fifteen、Thirty 和 Forty。

• 如果至少三分且比分持平，则称为 Deuce。

• 如果至少三分且分差为一分，则对于多得一分的选手称为 Advantage `<PlayerX>`。

### 示例

**输入**

| 比分 | 结果 |
| :--- | :--- |
| `"1:0"`, `"Micha"`, `"tim"` | `"Fifteen Love"` |
| `"2:2"`, `"Micha"`, `"tim"` | `"thirty thirty"` |
| `"2:3"`, `"Micha"`, `"tim"` | `"thirty Forty"` |
| `"3:3"`, `"Micha"`, `"tim"` | `"Deuce"` |
| `"4:3"`, `"Micha"`, `"tim"` | `"advantage Micha"` |
| `"4:4"`, `"Micha"`, `"tim"` | `"Deuce"` |
| `"5:4"`, `"Micha"`, `"tim"` | `"advantage Micha"` |
| `"6:4"`, `"Micha"`, `"tim"` | `"game Micha"` |

### 算法

在这种情况下，这是一个两步算法：

1. 首先，应从文本表示中获取两个整数值形式的比分。

2. 然后，你的任务是根据这些值生成相应的文本比分名称。

在解析比分时，你可以依赖标准功能，例如 `split()` 和 `int()`。此外，为了实现可复用的功能，加入某些安全检查是合理的。首先，两个值都应为正数。之后，需要测试比分的具体情况。先达到四分的选手赢得比赛，但前提是他们至少领先两分。如果两位选手都有三分或更多分，那么分差必须小于三分。否则，这在网球中不是有效状态。你将解析和检查的功能提取到函数 `extract_points(score)` 中。

```python
def extract_points(score):
    values = score.strip().split(":")
    if len(values) != 2:
        raise ValueError("非法格式 -- 比分不符合" +
                         "格式 <points>:<points>，例如 7:6")
    score1 = int(values[0])
    score2 = int(values[1])
```