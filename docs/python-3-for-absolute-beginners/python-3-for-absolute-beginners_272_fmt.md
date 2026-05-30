# 确保所有列表项都是字符串格式。

```python
sequence = [str(item) for item in sequence]

if len(sequence) > 1:
    last_item = sequence[-1]
    sentence = ", ".join(sequence[:-1])
    sentence = sentence + " and " + last_item
elif len(sequence) < 1:
    sentence = "一无所有"
else:
    sentence = sequence[0]
return sentence
```

## 第 9 章 ■ 类

```python
def roll(sides, dice = 1):
    """骰子投掷模拟器

    sides: 骰子的面数
    dice: 要投掷的骰子数量（默认为 1）

    返回一个介于 dice 和 dice * sides 之间的随机数，结果偏向平均值。
    """
    result = 0
    for rolls in range(1,dice):
        result += random.randint(1,sides)
    return result
```

```python
def ziply(seq=None):
    """从序列创建对战矩阵

    接受一个参数 seq，该参数应为长度大于 1 的序列
    返回一个元组的元组 - 对战列表。
    """
    opponents = list(seq[:])
    opponents.reverse()
    matches = [(actor, target) for target in opponents
               for actor in seq
               if target != actor]
    random.shuffle(matches)
    return tuple(matches)
```

```python
def fix_gender(gender, phrase):
    """将单词 'them' 替换为特定性别的代词 接受两个参数：

    gender - 一个字符串，可以是 'male'、'female' 或其他。
    phrase - 要修改的字符串。

    返回一个字符串，其中非特定性别的代词被替换为特定性别的代词。
    """
    if gender == 'female':
        phrase = phrase.replace('them','her')
        phrase = phrase.replace('their','her')
        phrase = phrase.replace('themself','herself')
    elif gender == 'male':
        phrase = phrase.replace('them','him')
        phrase = phrase.replace('their','his')
        phrase = phrase.replace('themself','himself')
    else:
        phrase = phrase.replace('them','it')
        phrase = phrase.replace('their','its')
        phrase = phrase.replace('themself','itself')
    return phrase
```

```python
def write_out(players):
    """保存玩家

    将玩家统计数据写入文件。"""
    print("正在保存角色表")
    data_file = open('rpcharacters.rpg', 'w')
    lines = []
    for player in players:
        lines.append(repr(player) + '\n')
    data_file.writelines(lines)
    data_file.close
    return
```

```python
def read_in():
    """打开玩家

    从文件读取玩家统计数据。"""
    print("正在读取数据")
    data_file = open('rpcharacters.rpg')
    for line in data_file:
        player = eval(line)
        players.append(player)
    data_file.close()
    trace("数据:", players)
    return
```