# 检查玩家是否有护甲

```python
available_armour = [item for item in self.inventory
                    if issubclass(type(item), Armour)]
available_armour.append(Armour('无', 0, 0, 50))
self.armour = available_armour[0]
else:
```