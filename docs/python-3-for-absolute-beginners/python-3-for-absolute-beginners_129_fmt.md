# 检查玩家是否有护甲

`armour_stats = [stock[item] for item in profile['inventory'] if item in armour_types]`

如果`armour_stats`：

`profile['armour'] = armour_stats[0]`

否则：

`profile['armour'] = (0,0,50)`

Download at WoweBook.Com

第 6 章 ■ 函数

`print(profile['Name'], "现在已准备好战斗。")`