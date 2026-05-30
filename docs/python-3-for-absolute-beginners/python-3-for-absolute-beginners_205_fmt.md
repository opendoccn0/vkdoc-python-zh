# TODO: 使用 `string.format()` 重写角色表输出

```python
#fancy_line = "<~~==|#|==~~++**\@/**++~~==|#|==~~>"

#print()

#print(fancy_line)

#print("\t", profile['Name'])

#print("\t", profile['Race'], profile['Gender'])

#print("\t", profile['Desc'])

#print(fancy_line)

#print()

#print("\tMuscle: ", profile['Muscle'], "\tlife: ", profile['life'])

#print("\tBrainz: ", profile['Brainz'], "\tmagic: ", profile['magic']) 154

Download at WoweBook.Com

第 7 章 ■ 文本处理

#print("\tSpeed: ", profile['Speed'], "\tprotection: ", profile['prot'])

#print("\tCharm: ", profile['Charm'], "\tgold: ", profile['gold'])

#print()

###

rpcharacter_sheet = """

<~~==|#|==~~++**\@/**++~~==|#|==~~>

{Name!s}

{Race!s}, {Gender!s}

{Desc!s}

<~~==|#|==~~++**\@/**++~~==|#|==~~>

Muscle: {Muscle: <2} life: {life: <3}

Brainz: {Brainz: <2} magic: {magic: <3}

Speed: {Speed: <2} protection: {prot: <3}

Charm: {Charm: <2} gold: {gold: >7}

""".format(**profile)

print(rpcharacter_sheet)

return profile
```

通过使用关键字参数收集运算符（`**`），`profile` 字典被解包到 `string.format()` 中，并且各项通过各自的关键字而非位置索引来引用。我将十二次 `print()` 函数调用减少为一次，现在只需处理单个格式字符串即可进一步编辑。如你所见，这段代码更易于阅读和理解。测试完成后，我删除了清单 7-5 中以注释标记的旧代码。

我想对从第 217 行开始的代码块做类似的处理，如清单 7-6 所示。

**清单 7-6.** 库存列表格式化器