# 特殊命名

`point_names = {0: "Love", 1: "Fifteen", 2: "Thirty", 3: "Forty"}`

`return point_names[score1] + " " + point_names[score2]`

只剩下最后一个细节，即生成优势或胜利的提示文本：

```python
def generate_info(score1, score2, player1_name, player2_name):
    score_difference = abs(score1 - score2)
    player_name = player1_name if (score1 > score2) else player2_name
    if score1 == score2:
        return "Deuce"
    if score_difference == 1:
        return "Advantage " + player_name
    if score_difference == 2:
        return "Game " + player_name
    raise ValueError("Unexpected difference: " + score_difference)
```

## 验证

让我们用一个虚构的比赛来测试网球计分功能：

```python
@pytest.mark.parametrize("score, expected",
    [("1:0", "Fifteen Love"),
     ("2:2", "Thirty Thirty"),
     ("2:3", "Thirty Forty"),
     ("3:3", "Deuce"),
     ("4:3", "Advantage Micha"),
     ("4:4", "Deuce"),
     ("5:4", "Advantage Micha"),
     ("6:4", "Game Micha")])
def test_tennis_score_hard_win(score, expected):
    assert tennis_score(score, "Micha", "Tim") == expected
```

你应该添加更多虚构的比赛序列，以全面覆盖险胜和完胜的边界情况：

```python
@pytest.mark.parametrize("score, expected",
    [("1:0", "Fifteen Love"),
     ("2:2", "Thirty Thirty"),
     ("3:2", "Forty Thirty"),
     ("4:2", "Game Micha")])
def test_tennis_score_normal_win(score, expected):
    assert tennis_score(score, "Micha", "Tim") == expected

@pytest.mark.parametrize("score, expected",
    [("1:0", "Fifteen Love"),
     ("2:0", "Thirty Love"),
     ("3:0", "Forty Love"),
     ("4:0", "Game Micha")])
def test_tennis_score_straight_win(score, expected):
    assert tennis_score(score, "Micha", "Tim") == expected
```

## 4.3.14 解决方案 14：版本号（★★✩✩✩）

编写函数 `compare_versions(version1, version2)`，使其能够比较格式为 `MAJOR.MINOR.PATCH` 的版本号，其中 `PATCH` 部分是可选的。返回值应以字符 `<`、`=` 和 `>` 的形式表示。

### 示例

| 版本 1 | 版本 2 | 结果 |
| :--- | :--- | :--- |
| 1.11.17 | 2.3.5 | < |
| 2.1 | 2.1.3 | < |
| 2.3.5 | 2.4 | < |
| 3.1 | 2.4 | > |
| 3.3 | 3.2.9 | > |
| 7.2.71 | 7.2.71 | = |

### 算法

通过调用 `split()` 将文本形式的版本号分割成包含版本号组件的列表。遍历这些组件，并使用 `int()` 将其转换为版本号。然后，使用一个单独的函数 `compare()` 从 `MAJOR` 开始，必要时再到 `MINOR` 和 `PATCH`，进行成对比较。如果一个输入的值比另一个多，那么多出的最后一个数字不会被使用，除非版本号在该组件之前都匹配，例如 `3.1` 和 `3.1.7` 的情况。

```python
def compare_versions(version1, version2):
    v1_numbers = version1.split(".")
    v2_numbers = version2.split(".")
    pos = 0
    compare_result = "="
    while pos < len(v1_numbers) and pos < len(v2_numbers) and compare_result == "=":
        current_v1 = int(v1_numbers[pos])
        current_v2 = int(v2_numbers[pos])
        compare_result = compare(current_v1, current_v2)
        pos += 1
```