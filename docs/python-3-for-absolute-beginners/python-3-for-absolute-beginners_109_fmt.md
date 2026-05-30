# 这是一个全局变量。

`players = []`

```python
def roll(sides, dice = 1):
    """骰子投掷模拟器

    sides: 骰子的面数
    dice: 要投掷的骰子数量（默认为 1）

    返回一个介于 dice 和 dice * sides 之间的随机数，
    结果倾向于平均值。
    """
    result = 0
    for rolls in range(1,dice):
        result += random.randint(1,sides)
    return result

def ziply(seq=None):
    """从序列创建匹配矩阵

    接受一个参数 seq，该参数应为长度大于 1 的序列
    返回一个元组的元组 - 匹配对。
    """
    opponents = list(seq[:])
    opponents.reverse()
    matches = [(actor, target) for actor in seq
               for target in opponents
               if target != actor]
    return tuple(matches)

def join_with_and(sequence):
    """用逗号和 'and' 连接列表中的最后两项

    接受一个序列并返回一个句子。
    """
    if len(sequence) > 1:
        last_item = sequence[-1]
        sentence = ", ".join(sequence[:-1])
        sentence = sentence + " and " + last_item
    elif sequence < 1:
        sentence = "whole lot of nothing"
    else:
        sentence = sequence[0]
    return sentence

def fix_gender(gender, phrase):
    """将单词 'them' 替换为特定性别的代词

    接受两个参数：
    gender - 一个字符串，可以是 'male'、'female' 或其他。
    phrase - 要修改的字符串。

    返回一个字符串，其中非特定性别的代词被替换为特定性别的代词。
    """
    if gender == 'female':
        sentence = phrase.replace('themself','herself')
    elif gender == 'male':
        sentence = phrase.replace('themself','himself')
    else:
        sentence = phrase.replace('themself','itself')
    return sentence

def generate_rpc():
    """角色扮演角色生成器

    不接受参数
    返回一个新的角色属性字典
    """
    print()
    print("新角色")
    print()
```