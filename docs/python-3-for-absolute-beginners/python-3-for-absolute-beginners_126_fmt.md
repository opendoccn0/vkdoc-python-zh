# 检查玩家是否有武器

`weapon_stats = [stock[item] for item in profile['inventory'] if item not in armour_types]`

`if len(weapon_stats) == 1:`

`profile['weapon'] = weapon_stats[0]`

`elif len(weapon_stats) < 1:`

`profile['weapon'] = (0,20,50)`

`else:`

`weapon = input("请选择你的武器：")`