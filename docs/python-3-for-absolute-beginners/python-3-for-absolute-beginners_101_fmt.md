# 打印伤害报告

下载于 WoweBook.Com

第 5 章 ■ 使用列表

```python
damage_type = int(7 * damage/dam_max)

if damage_type > 7:
    damage_type = 7

if trace:
    print("\t\t\t 伤害#", damage_type)

change_type = int(5 * damage/life_left)

if change_type > 7:
    change_type = 7

if trace:
    print("\t\t\t\t 变化#", change_type)

print("造成", damage_report[damage_type], \
      "和", life_changing[change_type])
```