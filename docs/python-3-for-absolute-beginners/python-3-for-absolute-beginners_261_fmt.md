# 打印伤害报告

`size = len(damage_report) - 1`

`damage_type = int(size * damage / self._dam_max)`

`if damage_type > size:`

`damage_type = size`

`elif damage_type < 0:`

Download at WoweBook.Com

第 9 章 ■ 类

`damage_type = 0`

`size = len(life_changing) - 1`

`change_type = int(size * damage / life_left)`

`if change_type > size:`

`change_type = size`

`elif change_type < 0:`

`change_type = 0`

`outstring = ' '.join(["用他们的", attacker['weapon'].name.lower(), \`

`"造成", \`

`damage_report[damage_type], \`

`"并且", \`

`life_changing[change_type]])`

`output = fix_gender(attacker.gender, outstring)`

`print(output)`

```
trace("""vel[{0}] :: hit[{1}] :: dam[{2}/{3}] :: type[#{4}] :: change[#{5}]

""".format(velocity, strike_msg, damage, potential_damage, damage_type, \ change_type))
```