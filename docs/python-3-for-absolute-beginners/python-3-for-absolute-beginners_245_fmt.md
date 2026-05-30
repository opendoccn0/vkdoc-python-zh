# 检查玩家是否有武器

```python
available_weapons = [item for item in self.inventory
                     if issubclass(type(item), Weapon)]

available_weapons.append(Weapon('拳头', 0, 20, 50))
self.weapon = available_weapons[0]
```