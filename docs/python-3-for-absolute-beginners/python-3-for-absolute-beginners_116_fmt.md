# 输出角色卡

`fancy_line = "<~~==|#|==~~++**\@/**++~~==|#|==~~>"`

`print()`

`print(fancy_line)`

`print("\t", profile['Name'])`

`print("\t", profile['Race'], profile['Gender'])`

`print("\t", profile['Desc'])`

`print(fancy_line)`

`print()`

`print("\tMuscle: ", profile['Muscle'], "\tlife: ", profile['life'])`

`print("\tBrainz: ", profile['Brainz'], "\tmagic: ", profile['magic'])`

`print("\tSpeed: ", profile['Speed'], "\tprotection: ", profile['prot'])`

`print("\tCharm: ", profile['Charm'], "\tgold: ", profile['gold'])`

`print()`

`return profile`

`def buy_equipment():`

```
"""购买一件装备

不接受参数。

此函数会就地修改当前角色属性字典。

它返回一个值为 True 或 False 的结果，

旨在控制购物循环。

"""
```